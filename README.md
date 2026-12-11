# Laboratorio 0614 · Despliegue seguro en capas con Docker Compose

Módulo 0614 Despliegue de Aplicaciones Web (2º DAW) · Autor: Daniel Ortiz Jiménez

Arquitectura de dos capas aisladas: un proxy inverso **Nginx** con HTTPS (único punto expuesto) y un servidor de aplicaciones **Node.js/Express** dentro de una red interna sin salida al host.

## 1. Flujo de red

```text
Cliente
  │  HTTPS (443)   ·   HTTP (80) → 301 → HTTPS
  ▼
Proxy Nginx 1.27 (daw0614_proxy)           ← red frontend_net + backend_net
  │  HTTP interno (proxy_pass http://app:3000)
  ▼
red backend_net (internal: true, sin acceso desde el host)
  ▼
Backend Node 20 + Express (daw0614_app, usuario "node", puerto 3000 NO publicado)
```

- Solo `proxy` publica puertos en el host (80 y 443).
- `app` solo está en `backend_net` (`internal: true`) y no tiene `ports`.
- Nginx arranca cuando el `HEALTHCHECK` de la app indica que está sana (`depends_on: condition: service_healthy`).

## 2. Estructura

```text
lab-0614-despliegue/
├── .gitignore
├── docker-compose.yml
├── README.md
├── app/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── nginx/
│   ├── certs/            (clave y certificado se generan en local; no se versionan)
│   └── conf.d/app.conf
└── logs/nginx/           (app_access.json.log se genera al ejecutar; no se versiona)
```

## 3. Puesta en marcha paso a paso

Requisitos: Docker Desktop (o Docker Engine) con Compose v2, OpenSSL, curl y Git.

**3.1 Generar el certificado TLS autofirmado** (RSA 2048, 365 días, con SAN):

```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/app.daw.local.key \
  -out nginx/certs/app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

`MSYS_NO_PATHCONV=1` solo hace falta en Git Bash de Windows, para que no convierta `/CN=...` en una ruta. La clave privada (`*.key`) está en `.gitignore` y nunca se sube al repositorio.

**3.2 Levantar el entorno:**

```bash
docker compose up -d --build
docker compose ps
```

**3.3 Parar y limpiar:**

```bash
docker compose down
```

Las pruebas usan `curl --resolve`, así que **no hace falta modificar el archivo hosts**.

## 4. Pruebas de verificación

| ID | Prueba | Comando |
|----|--------|---------|
| 1 | Estado y salud de contenedores | `docker compose up -d --build` y `docker compose ps` |
| 2 | Redirección HTTP → HTTPS | `curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health` |
| 3 | TLS, certificado y cabeceras | `curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health` |
| 4 | Cooperación proxy → app | `curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info` |
| 5 | Aislamiento de red y usuario sin privilegios | `curl -I http://127.0.0.1:3000/api/health` y `docker exec daw0614_app whoami` |
| 6 | Registros estructurados JSON | `tail -n 5 logs/nginx/app_access.json.log` |

### Prueba 1 · Estado y salud de contenedores

```text
NAME            IMAGE                     COMMAND                  SERVICE   CREATED         STATUS                   PORTS
daw0614_app     lab-0614-despliegue-app   "docker-entrypoint.s…"   app       6 seconds ago   Up 6 seconds (healthy)   3000/tcp
daw0614_proxy   nginx:1.27-alpine         "/docker-entrypoint.…"   proxy     6 seconds ago   Up Less than a second    0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp
```

**Interpretación:** `daw0614_app` está `healthy`, así que el `HEALTHCHECK` del Dockerfile funciona. El proxy publica solo 80 y 443 (también en IPv6, `[::]`). En `app`, `3000/tcp` aparece sin `->`: el puerto está declarado con `EXPOSE`, pero **no publicado en el host**.

### Prueba 2 · Redirección forzada HTTP → HTTPS

```text
HTTP/1.1 301 Moved Permanently
Server: nginx
Content-Type: text/html
Content-Length: 162
Connection: keep-alive
Location: https://app.daw.local/api/health
```

**Interpretación:** el puerto 80 responde `301` (redirección permanente) con `Location` hacia la misma ruta en HTTPS. `Server: nginx` no muestra la versión porque `server_tokens off` está también en el bloque del puerto 80.

### Prueba 3 · Handshake TLS, certificado y seguridad

El `curl` de Windows (Schannel) no negocia HTTP/2, por lo que esta prueba se ejecutó con un `curl` en un contenedor (`curlimages/curl`) conectado a `frontend_net`:

```bash
docker run --rm --network lab-0614-despliegue_frontend_net curlimages/curl:latest \
  -kIv --connect-to app.daw.local:443:daw0614_proxy:443 https://app.daw.local/api/health
```

Salida relevante:

```text
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / x25519 / RSASSA-PSS
*   subject: CN=app.daw.local; O=DAW; OU=DAW0614
< HTTP/2 200
< server: nginx
< strict-transport-security: max-age=31536000; includeSubDomains
< x-content-type-options: nosniff
< x-frame-options: DENY
```

**Interpretación:** se negocia TLS 1.3 con AES-256-GCM. El sujeto del certificado es `CN=app.daw.local`. La respuesta es `HTTP/2 200`. Las tres cabeceras de seguridad están presentes: HSTS (obliga a usar HTTPS), `nosniff` (impide que el navegador adivine tipos MIME) y `DENY` (evita incrustar la web en un iframe, contra clickjacking). `server: nginx` no muestra versión.

### Prueba 4 · Cooperación Proxy → App

```json
{"modulo":"0614 - Despliegue de Aplicaciones Web","entorno":"Laboratorio Integrador","hostname":"9b5def0e095e","protocolo_recibido":"https","ip_cliente_propagada":"172.22.0.1","headers":{"host":"app.daw.local","x-forwarded-for":"172.22.0.1","x-forwarded-proto":"https"}}
```

**Interpretación:** la app, que solo recibe HTTP interno, sabe que el cliente usó **HTTPS** (`protocolo_recibido: "https"`) gracias a `X-Forwarded-Proto` y a `app.set('trust proxy', 1)`. La IP propagada (`172.22.0.1`) es la puerta de enlace de Docker, porque la petición viene desde el propio equipo a través del NAT de Docker Desktop. En un servidor real aparecería la IP pública del cliente.

### Prueba 5 · Aislamiento de red y usuario sin privilegios

```text
curl: (7) Failed to connect to 127.0.0.1:3000 after 2031 ms: Could not connect to server
node
```

**Interpretación:** el puerto 3000 no está publicado en el host, así que la app no se puede alcanzar sin pasar por Nginx. El proceso dentro del contenedor corre como el usuario `node` y no como `root`.

### Prueba 6 · Registros estructurados en JSON

```json
{"time":"2026-12-11T08:08:47+00:00","remote_addr":"172.22.0.1","request_method":"GET","request_uri":"/api/info","status":200,"body_bytes_sent":270,"request_time":0.003,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"172.21.0.2:3000","upstream_response_time":"0.003","upstream_status":"200"}
{"time":"2026-12-11T08:11:03+00:00","remote_addr":"172.22.0.1","request_method":"HEAD","request_uri":"/api/health","status":301,"body_bytes_sent":0,"request_time":0.000,"http_referrer":"","http_user_agent":"curl/8.21.0","upstream_addr":"","upstream_response_time":"","upstream_status":""}
```

**Interpretación:** cada línea es un JSON válido gracias a `escape=json`, con latencia (`request_time`), backend (`upstream_addr`, `upstream_status`) y estado. En la segunda línea, el `301` tiene `upstream_addr` vacío: Nginx respondió él solo, sin llegar a la app. Este formato se puede ingerir directamente en Loki o ELK.

## 5. Decisiones y mejoras sobre el enunciado

- `server_tokens off` y `access_log` JSON también en el bloque del puerto 80, para que el `301` no revele la versión de Nginx y quede registrado.
- Se ignora también `nginx/certs/*.crt` en `.gitignore`: cada persona genera su par clave/certificado.
- Se omite `version:` en `docker-compose.yml`, que está obsoleto en Compose v2.
- En Git Bash, `MSYS_NO_PATHCONV=1` evita que `-subj "/CN=..."` se convierta en una ruta de Windows.

## 6. Recomendaciones para producción real

- **Certificados:** sustituir el autofirmado por **Let's Encrypt** (certbot) con renovación automática, o una CA corporativa.
- **Secretos:** no guardar claves en el repositorio ni en el compose; usar **Docker Secrets**, **Vault** o el gestor de secretos del proveedor.
- **Logs:** enviar `app_access.json.log` a **Loki** (con Promtail/Alloy) o a **ELK**, con rotación (`logrotate`) y alertas.
- **Endurecimiento extra:** ocultar `X-Powered-By: Express` (`app.disable('x-powered-by')` o `helmet`), añadir `limit_req` contra abusos y una política CSP.
- **Imágenes:** fijar versiones por *digest*, escanearlas (Docker Scout o Trivy) y ejecutar Nginx sin privilegios.
- **Red:** cortafuegos en el host, publicar solo 80 y 443, y mantener el backend siempre en una red `internal`.
