# Estado de seguridad: vulnerabilidades (AD-12)

Base analizada: rama `main`. Método: revisión estática del código y de la configuración. **No** se ejecutaron ataques contra ningún despliegue ni un escáner de dependencias, así que los escenarios son los que permite el código, sin prueba en vivo.

## Resumen

Ningún endpoint de `server.py` exige autenticación (excepto `POST /api/v1/incidents/evaluate-and-dispatch`, que usa una clave publicada en el repositorio) y el servidor escucha en `0.0.0.0`. Cualquiera con acceso de red puede leer datos, controlar la cámara y el pipeline, escribir archivos y disparar alertas.

| ID | Severidad | Hallazgo |
|----|-----------|----------|
| V-01 | Crítica | Escritura arbitraria de archivos en la subida de video |
| V-02 | Crítica | Sin autenticación ni autorización |
| V-03 | Crítica | La clave de Supabase puede enviarse a un servidor del atacante |
| V-04 | Alta | XSS almacenado en el panel y el historial |
| V-05 | Alta | Políticas RLS abiertas a cualquier rol |
| V-06 | Alta | Clave API por defecto publicada |
| V-07 | Alta | Envío de alertas/SMS sin control |
| V-08 | Alta | Fuente de video arbitraria (SSRF y lectura de videos locales) |
| V-09 | Alta | Placas y fotografías expuestas |
| V-10 | Media | CORS abierto y WebSockets sin comprobar origen |
| V-11 | Media | Sin límites de tamaño ni de frecuencia |
| V-12 | Media | Errores internos y configuración expuestos |
| V-13 | Media | Confianza en cabeceras del proxy y del cliente |
| V-14 | Media | Contenedor como root, dependencias sin fijar, modelos sin verificar |

## Detalle

### V-01 Escritura arbitraria de archivos (Crítica)
`server.py:493-512`. El nombre llega en la cabecera `x-filename` y se une sin validar (`samples_dir / filename`). Admite `../` y rutas absolutas. Sin autenticación ni límite de tamaño, permite sobrescribir código, plantillas de la PWA o modelos. Un modelo `.pt` se carga con pickle (`src/inference.py`), por lo que puede terminar en ejecución de código.

### V-02 Sin autenticación (Crítica)
`server.py`. Quedan abiertos: video en vivo (`/api/stream`), telemetría y control (`/ws/telemetry`, `/api/control`), inyección de imágenes como si fueran la cámara (`/ws/uplink`, `/api/client-frame`), historial y exportación completa (`/api/backlog*`, `/api/incidents`), alta y cambio de incidentes, registro de vehículos (incluida la marca de robado, `/api/plates/register`) y expedientes (`/api/enrichment/dossier/*`, `/api/v1/*`). Efecto: un tercero puede ver la cámara, falsificar o cerrar siniestros y apagar la detección (pausa o umbrales al máximo).

### V-03 Fuga de la clave de Supabase (Crítica)
`server.py:385-393`, `src/database.py:230-247` y `304-316`. `POST /api/backlog/config` cambia `supabase_url` sin autenticación; con `supabase_key` vacía se conserva la clave del servidor. La siguiente subida por Supabase (cuando no hay Vercel Blob o su subida falla) manda esa clave en `Authorization` a la URL indicada. Con una clave *service role* implica control total del proyecto.

### V-04 XSS almacenado (Alta)
`pwa/app.js` (entidades, placas, bitácora e historial) y `pwa/historial.html`. `title`, `subtitle`, `plate`, `status`, `incident_id` y datos del vehículo se insertan con `innerHTML` y dentro de `onclick`, sin escapar. Se pueden enviar sin autenticación (`POST /api/backlog/incidents`, `PATCH`, `/api/plates/register`), y el script corre en el navegador del operador.

### V-05 RLS abierta (Alta)
`config/supabase_schema.sql`. Las tres políticas son `FOR ALL USING (true) WITH CHECK (true)` sin limitar el rol. Con la clave `anon` de Supabase se puede leer, modificar y borrar incidentes, placas y padrón por la API REST. Aplica solo si ese script se ejecutó en un proyecto Supabase.

### V-06 Clave por defecto publicada (Alta)
`render.yaml`, `config/settings.py`, `src/microservice_client.py`, `services/incident_enrichment_service/config.py`, `.env.example` y varios `.md`. La clave del microservicio está en texto plano en un repositorio público y es el valor por defecto si falta la variable. La comparación además no es de tiempo constante.

### V-07 Alertas sin control (Alta)
`server.py:703-754`, `src/dispatcher.py`. Cualquiera puede generar despachos y SMS de emergencia falsos con texto propio, con coste en Twilio. Solo existe un tiempo de espera entre envíos.

### V-08 Fuente de video arbitraria (Alta)
`/api/control` y `/ws/telemetry` pasan `source` a `cv2.VideoCapture`, que acepta URLs (RTSP/HTTP) y rutas locales. Permite que el servidor consulte la red interna y que un video local acabe en el stream público.

### V-09 Datos personales expuestos (Alta)
Placas, fotografías y ubicación se descargan sin autenticación (`/api/backlog/export`, `/api/plates`). El bucket `incident-evidence` es público y los nombres de archivo son predecibles. No hay plazo de retención ni borrado. En México las placas ligadas a una persona pueden quedar sujetas a la LFPDPPP; conviene una revisión legal.

### V-10 CORS y WebSockets (Media)
`server.py:59-65` y el microservicio: `allow_origins=["*"]` con `allow_credentials=True`. Los WebSockets no validan `Origin`, así que cualquier web abierta por el operador puede controlar el servidor de su red local.

### V-11 Sin límites (Media)
Cuerpos y frames sin tamaño máximo (`/api/upload-video`, `/api/client-frame`, `/api/plates/detect`), `limit` sin tope y sin *rate limiting*. Riesgo de agotar memoria, disco o CPU y de consumir cuotas de APIs externas.

### V-12 Información interna (Media)
`/api/health` y `/api/backlog/status` devuelven `last_error` (puede incluir host y usuario de la base). Las respuestas 400 de `/api/plates/detect` incluyen el texto de la excepción. `/docs` queda público en ambos servicios.

### V-13 Cabeceras (Media)
`forwarded_allow_ips="*"` confía en `X-Forwarded-*` de cualquiera, y la redirección HTTPS usa la cabecera `Host` recibida.

### V-14 Infraestructura (Media)
`Dockerfile` sin `USER` (agrava V-01). `requirements.txt` solo con mínimos, sin archivo de bloqueo ni escaneo en CI. Los modelos versionados se cargan sin comprobar su hash.

## Lo que está bien
- No se encontraron archivos `.env`, `.pem` ni `.key` versionados (solo los `.env.example`).
- `.gitignore` y `.dockerignore` excluyen secretos y certificados.
- Las consultas usan el ORM, sin SQL concatenado.
- El microservicio no devuelve trazas en sus errores 500.
- El service worker no guarda en caché `/api/` ni `/ws/`.

## Sin verificar
Configuración real en Render, Vercel y Supabase; si hay un despliegue público activo; vulnerabilidades conocidas de dependencias; historial de Git más allá de una búsqueda básica.
