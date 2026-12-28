# Plan de corrección de seguridad (AD-13)

Los ID remiten a `SEGURIDAD-vulnerabilidades.md`. Tamaño: S (horas), M (1-2 días), L (más).

## Fase 0: de inmediato

1. Si hay un despliegue público, restringirlo (acceso privado o por IP, o suspenderlo) hasta terminar la fase 1.
2. Rotar `SERVICE_API_KEY`. Si hubo exposición, rotar también las claves de Supabase, Vercel Blob, Twilio y las demás APIs.

## Fase 1: críticas

| ID | Corrección | Comprobación | Tamaño |
|----|------------|--------------|--------|
| V-01 | Ignorar el nombre del cliente y generar uno (`uuid4` + extensión permitida: mp4, avi, mov); verificar que `target_path.resolve()` quede dentro de `samples_dir`; escribir por bloques con tamaño máximo; validar que OpenCV lo abra | `x-filename: ../../server.py` no escribe fuera; un archivo grande responde 413 | S |
| V-02 | Dependencia de autenticación aplicada por defecto a todas las rutas y WebSockets, con sesión (cookie `HttpOnly`, `Secure`, `SameSite=Strict`) o token; roles `viewer` y `operator`; públicos solo los estáticos y `/api/health` reducido | Prueba que recorra las rutas y exija 401 sin credencial | L |
| V-03 | Eliminar `/api/backlog/config`; configurar solo por variables de entorno | La ruta responde 404 | S |

## Fase 2: altas

| ID | Corrección | Comprobación | Tamaño |
|----|------------|--------------|--------|
| V-04 | Construir el DOM con `textContent` y `addEventListener`; validar en Pydantic (longitudes, `Literal` para `status` y `severity`, formato de placa); añadir `Content-Security-Policy` | Un título con `<img onerror>` se muestra como texto | M |
| V-05 | Borrar las políticas `USING (true)`; dejar RLS activa sin políticas para `anon` (el backend entra por conexión directa o *service role*) | La API REST con la clave `anon` no devuelve filas | S |
| V-06 | Quitar el valor por defecto en código y documentación; fallar al arrancar si falta; `sync: false` en `render.yaml`; comparar con `secrets.compare_digest` | Sin la variable el servicio no arranca | S |
| V-07 | Exigir rol `operator`, límite por usuario y por hora, separar la simulación del envío real | Sin sesión responde 401; la simulación no envía SMS | S |
| V-08 | Aceptar solo fuentes de una lista (cámaras de `config/cameras.json`, `client_cam`, videos subidos por su identificador) | Una URL o ruta externa responde 400 | S |
| V-09 | Bucket privado con URLs firmadas de vida corta; nombres aleatorios; retención y borrado; enmascarar placas para `viewer`; aviso de privacidad | Una URL de evidencia caducada no abre | M |

## Fase 3: medias

| ID | Corrección | Tamaño |
|----|------------|--------|
| V-10 | Lista de orígenes por variable de entorno; validar `Origin` en los WebSockets | S |
| V-11 | Tamaño máximo por ruta, tope a `limit` y *rate limiting* (por ejemplo `slowapi`) | M |
| V-12 | No devolver `last_error` ni excepciones; desactivar `/docs` en producción | S |
| V-13 | Limitar `forwarded_allow_ips` al proxy y validar `Host` con `TrustedHostMiddleware` | S |
| V-14 | Usuario sin privilegios en ambos Dockerfile; bloquear versiones; `pip-audit` y Dependabot en CI; verificar el hash de los modelos | M |

## Orden sugerido de entregas
1. V-01, V-03 y V-06 (cambios pequeños que cierran lo más grave).
2. V-02, que incluye adaptar la PWA.
3. V-04, V-05, V-07 y V-08.
4. V-09 a V-14.

Cada entrega debe añadir su comprobación como prueba en CI.
