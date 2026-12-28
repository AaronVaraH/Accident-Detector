# Referencia de la API — Servidor Principal

Endpoints que expone `server.py` (por defecto en `http://localhost:8000`). Los esquemas completos de las rutas REST están en `/docs` con el servidor en marcha. Para el microservicio independiente, consulta [su README](../services/incident_enrichment_service/README.md).

> **Autenticación:** solo `POST /api/v1/incidents/evaluate-and-dispatch` exige `X-API-Key`. El resto de rutas son públicas.

## Video, telemetría y control

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/stream` | Video anotado en MJPEG. |
| `GET` | `/api/status` | Última telemetría del pipeline. |
| `POST` | `/api/control` | Cambia `source`, `lang` (`es`/`en`), `paused`, `vehicle_conf`, `fire_conf` o `smoke_conf`. Todos los campos son opcionales. |
| `POST` | `/api/client-frame` | Recibe un frame JPEG/PNG en el cuerpo; alternativa HTTP a `/ws/uplink`. |
| `POST` | `/api/upload-video` | Recibe un video en el cuerpo (nombre en la cabecera `X-Filename`) y lo usa como fuente. |
| `WS` | `/ws/telemetry` | Envía telemetría cada 100 ms y acepta órdenes de control. |
| `WS` | `/ws/uplink` | Recibe frames binarios de la cámara del navegador o teléfono. |

Órdenes que acepta `/ws/telemetry`, en JSON:

```json
{"action": "set_source", "source": "client_cam"}
{"action": "set_lang", "lang": "en"}
{"action": "set_pause", "paused": true}
{"action": "set_sensitivity", "vehicle_conf": 0.4, "fire_conf": 0.32, "smoke_conf": 0.14}
```

## Salud y HTTPS

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Estado del servicio, el pipeline y la base de datos. |
| `GET` | `/api/camera/validate` | Indica si la conexión permite usar la cámara (contexto seguro). |
| `GET` | `/api/ssl/cert.pem` | Descarga el certificado público autofirmado local. |

## Incidentes y backlog

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/incidents` | Lista de incidentes (`limit`, 50 por defecto). |
| `GET` | `/api/backlog` | Incidentes, placas y estado de la base de datos. Filtros: `limit`, `status`, `incident_type`, `sync`. |
| `GET` | `/api/backlog/status` | Estado de la conexión y del almacenamiento. |
| `POST` | `/api/backlog/config` | Cambia en caliente `supabase_url`, `supabase_key` y `bucket_name`. |
| `POST` | `/api/backlog/incidents` | Registra un incidente manualmente (`201`). |
| `PATCH` | `/api/backlog/incidents/{incident_id}` | Actualiza `status` y `notes` (`404` si no existe). |
| `GET` | `/api/backlog/export` | Descarga el backlog. `format=csv` (por defecto) o `json`; `target` (`incidents` por defecto) elige el contenido del CSV. |

## Placas y vehículos

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/plates` | Placas detectadas recientemente (`limit`, 50 por defecto). |
| `GET` | `/api/plates/active` | Placas de los vehículos en escena. |
| `GET` | `/api/plates/{plate}` | Ficha por placa o VIN. |
| `POST` | `/api/plates/lookup` | Igual que la anterior, con `plate` o `query` en JSON. |
| `POST` | `/api/plates/register` | Registra o actualiza un vehículo. |
| `POST` | `/api/plates/detect` | Detecta placas en una imagen (binaria o `image_base64` en JSON). |

Las fichas pueden ser simuladas: revisa el campo `source` y las [limitaciones](../README.md#limitaciones) descritas en el README.

## Enriquecimiento y despacho

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/enrichment/weather` | Meteorología (`lat` y `lon` opcionales). |
| `GET` | `/api/enrichment/location` | Geocodificación inversa (`lat` y `lon` opcionales). |
| `GET` | `/api/enrichment/hazards` | Riesgos ambientales (`lat`, `lon`, `has_fire`). |
| `GET` | `/api/enrichment/context` | Clima, ubicación, riesgos y placas recientes en una respuesta. |
| `GET` | `/api/enrichment/dossier/{incident_id}` | Expediente de un incidente (`404` si no existe). |
| `POST` | `/api/enrichment/dispatch` | Genera el expediente, lo guarda en el backlog y **envía un SMS real** si Twilio está configurado. |

```bash
curl -X POST http://localhost:8000/api/enrichment/dispatch \
  -H "Content-Type: application/json" \
  -d '{"incident_type": "colision_critica", "plate": "ABC-1234"}'
```

El servidor también monta las rutas del microservicio:

| Método | Ruta | Autenticación |
| :--- | :--- | :--- |
| `POST` | `/api/v1/incidents/evaluate-and-dispatch` | `X-API-Key` |
| `GET` | `/api/v1/incidents/{incident_id}/dossier` | No |
| `GET` | `/api/v1/environmental-hazards` | No |

## Páginas

| Ruta | Descripción |
| :--- | :--- |
| `/` | Panel de la PWA. |
| `/historial` | Historial de incidentes, expedientes y placas. |
| `/docs` | Documentación interactiva (Swagger UI). |
