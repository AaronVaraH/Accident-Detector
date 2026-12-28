# Accident-Detector: Sistema Inteligente de Detección de Incidentes Viales

Sistema de visión computacional y análisis cinemático para la detección temprana de incidentes de tráfico (frenados bruscos, colisiones potenciales) y siniestros con fuego o humo en transmisiones de video vial.

## 📑 Contenido

- [Arquitectura y Fases](#arquitectura)
- [Estructura del Proyecto](#estructura)
- [Instalación y Uso](#instalacion)
- [Pruebas Automatizadas](#pruebas)
- [Progressive Web App](#pwa)
- [Configuración](#configuracion)
- [Limitaciones y Seguridad](#limitaciones)
- [API](#api)
- [Despliegue y Documentación](#despliegue)

---

<a id="arquitectura"></a>
## 🚀 Arquitectura y Fases

### Fase 1: Pipeline Visual y Tracking Local (Completada)

- Ingesta de video con OpenCV (`src/stream.py`) y gestor desacoplado (`src/pipeline_manager.py`).
- Detección de vehículos con YOLOv8 (`src/inference.py`).
- Seguimiento persistente con ByteTrack y cálculo de velocidad / desaceleración crítica (`src/kinematics.py`).
- Anotaciones dinámicas con Supervision y HUD táctico (`main.py`, `src/ui_hud.py`).

### Fase 2: Detección de Fuego/Humo, ALPR y Motor de Reglas (Completada)

- Detección de fuego y humo con pesos empaquetados (`models/fire_smoke.pt`, `models/lighter_flame.onnx`) y fallback seguro.
- Motor de reglas con persistencia, decaimiento suave y cooldown anti-duplicados (`src/incident_rules.py`).
- Reconocimiento de placas vehiculares (ALPR) por muestreo de frames, encolado aparte del bucle de video (`src/plate_detector.py`).

### Fase 3: Microservicio de Enriquecimiento Situacional (Completada)

- Servicio REST desacoplado en FastAPI (`services/incident_enrichment_service/`) con autenticación `X-API-Key`.
- Consulta meteorológica vía OpenWeatherMap con fallback automático a Open-Meteo y modo contingencia local.
- Cálculo de dispersión de humo, adherencia del pavimento y generación de tickets CAD-911, consumido desde `src/microservice_client.py`.

### Fase 4: Despacho, Notificaciones y Persistencia en la Nube (Completada, salvo Telegram)

- Despacho de alertas por SMS vía Twilio (`src/dispatcher.py`), iniciado desde el botón **EVALUAR & DESPACHAR CAD-911** o `POST /api/enrichment/dispatch`. El envío por Telegram aún no está implementado.
- Persistencia de expedientes en PostgreSQL (Vercel/Supabase) y de imágenes de evidencia en Vercel Blob o Supabase Storage (`src/database.py`).
- Vista de auditoría de incidentes en `/historial`.

---

<a id="estructura"></a>
## 📁 Estructura del Proyecto

| Ruta | Contenido |
| :--- | :--- |
| `server.py` / `main.py` | Servidor web FastAPI + WebSocket/MJPEG y punto de entrada CLI. |
| `src/` | Pipeline de visión, cinemática, reglas de incidentes, ALPR, cliente de microservicio, base de datos e internacionalización (`ES`/`EN`). |
| `services/incident_enrichment_service/` | Microservicio REST independiente de enriquecimiento meteorológico y despacho CAD-911. |
| `pwa/` | Progressive Web App táctica (layout SPA con barra lateral, HUD en vivo y vista `/historial`). |
| `tests/` | Suite de pruebas unitarias y scripts de diagnóstico. |
| `docs/` | Referencia de la API (`API.md`), bitácora de desarrollo (`DEVELOPMENT_LOG.md`), playbook de despliegue (`DEPLOYMENT.md`) y análisis del producto. |
| `config/` | Configuración de cámaras (`cameras.json`), ajustes (`settings.py`) y esquema SQL (`supabase_schema.sql`). |

---

<a id="instalacion"></a>
## 🛠️ Instalación y Uso (Clean Clone)

> **Requisitos:** Python 3.10 o superior (la imagen Docker usa 3.10 y el CI, 3.12) y conexión a internet en el primer arranque si no tienes `yolov8n.pt`, que no se incluye en el repositorio.

### 1. Clonar e instalar dependencias

```bash
git clone https://github.com/AaronVaraH/Accident-Detector.git
cd Accident-Detector
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configurar variables de entorno

Copia `.env.example` a `.env` y completa tus claves locales (nunca subas `.env` al repositorio):

```bash
# Windows PowerShell:
Copy-Item .env.example .env
# Linux / macOS:
# cp .env.example .env
```

La plantilla viene con valores de producción. Para trabajar en local cambia al menos:

```env
ENVIRONMENT=development
FORCE_HTTPS=false
# Solo si levantas el microservicio en tu equipo (por defecto apunta al desplegado en Render):
ENRICHMENT_SERVICE_URL=http://localhost:8001
```

Deja vacías las claves que no tengas en lugar de conservar los textos de ejemplo (`tu_api_key_aqui`, etc.). Consulta la sección [Configuración](#configuracion).

### 3. Ejecutar el proyecto

#### Servidor Web y Aplicación PWA (Recomendado)

```bash
python server.py
# En otro puerto:
python server.py --port 8080
# Con HTTPS local (certificado autofirmado):
python server.py --ssl
```

Accede en `http://localhost:8000` e instálala con el botón **"INSTALAR PWA"**. La fuente inicial es la cámara del navegador: pulsa **ACTIVAR CAMARA** o sube un video.

> **Cámara de un teléfono en la red local:** necesitas `--ssl`, porque los navegadores solo dan acceso a la cámara en `localhost` o HTTPS. La opción `--ssl` se ignora si `ENVIRONMENT=production`.

#### Microservicio REST de Enriquecimiento y Despacho

```powershell
python -m uvicorn services.incident_enrichment_service.main:app --port 8001 --reload
```

Documentación de endpoints: 👉 **[services/incident_enrichment_service/README.md](services/incident_enrichment_service/README.md)**

#### Pipeline CLI con video de prueba o cámara web

```bash
# Los videos no se versionan; genera primero la muestra sintética:
python tests/generate_test_video.py
python main.py --source tests/video_samples/sample_traffic.mp4
# Con cámara web:
python main.py --source 0
# Sin ventana, guardando el resultado:
python main.py --source tests/video_samples/sample_traffic.mp4 --no-view --output resultado.mp4
```

La muestra dibuja rectángulos, así que sirve para comprobar que el pipeline arranca, no para medir la detección: para eso usa un video real. Si OpenCV no puede abrir la ventana (`requirements.txt` instala la variante *headless*), usa `--no-view`.

Lista completa de opciones: `python main.py --help`.

| Tecla en la ventana | Acción |
| :---: | :--- |
| `Q` | Salir |
| `P` | Pausar |
| `F` | Pantalla completa |
| `L` | Cambiar idioma |

---

<a id="pruebas"></a>
## 🧪 Pruebas Automatizadas (Unit Tests & CI)

El proyecto cuenta con **18 pruebas unitarias** (`pytest`) que cubren casos normales, de borde (*edge cases*) y entradas inválidas:

| Componente | Archivo | Pruebas |
| :--- | :--- | :---: |
| Motor de reglas y cinemática | `tests/test_core_unit.py` | 8 |
| Microservicio REST | `services/incident_enrichment_service/tests/test_microservice.py` | 10 |

Ejecutar las mismas pruebas que el CI desde un clon limpio:

```bash
python -m pytest tests/test_core_unit.py services/incident_enrichment_service/tests/test_microservice.py -v
```

> **Indica siempre las rutas:** el resto de `tests/` incluye scripts de diagnóstico y pruebas de integración que no forman parte del CI y pueden requerir modelos, claves o red.

Las pruebas se ejecutan automáticamente en **GitHub Actions** (`.github/workflows/ci.yml`) en cada `pull_request` y `push` hacia `main`. La rama `main` está protegida y requiere que el check `unit-tests` pase antes de hacer merge.

---

<a id="pwa"></a>
## 📱 Progressive Web App (PWA) Táctica

La PWA incluye:

- **Layout SPA con barra lateral**: Navegación fluida entre monitoreo en vivo y el historial de auditoría (`/historial`), con identidad visual y rutas de favicon dedicadas.
- **Streaming de video MJPEG (hasta ~25 FPS, según el equipo)** con overlays tácticos, encabezados anti-buffering y HUD estilo Cyber-Security.
- **Telemetría WebSocket en tiempo real**: Conteos en vivo, velocidades, estados de alarma y flujo óptico.
- **Enlace de Subida de Smartphone (Uplink)**: Permite usar la cámara de tu propio teléfono móvil como sensor remoto transmitiendo en vivo al pipeline de IA del servidor.
- **Alerta Sonora Táctica**: Reproduce `pwa/alarma.mp3`, con una sirena sintetizada mediante Web Audio API como respaldo, y vibración háptica en dispositivos compatibles.
- **Soporte Multilingüe**: Alternancia instantánea entre Español e Inglés (`ES` / `EN`).
- **Service Worker & Manifest**: Instalable como app nativa en Android, iOS, Windows y macOS con funcionamiento offline de la shell.

---

<a id="configuracion"></a>
## ⚙️ Configuración

### Variables de entorno

Se leen de `.env` en `config/settings.py`. Las credenciales son opcionales para arrancar en local; sin ellas, la función correspondiente se omite o usa un respaldo.

#### Servidor

| Variable | Valor por defecto en el código | Uso |
| :--- | :--- | :--- |
| `ENVIRONMENT` | `development` | `production` activa el modo producción. |
| `FORCE_HTTPS` | `true` en producción, `false` en local | Redirige HTTP a HTTPS detrás de un proxy TLS. |
| `PORT` | `8000` | Puerto de `server.py`. |
| `ENABLE_LOCAL_SSL` | `false` | Equivale a `python server.py --ssl`. |

#### Detección

| Variable | Valor por defecto en el código | Uso |
| :--- | :--- | :--- |
| `DEVICE` | `cpu` | Dispositivo de inferencia. |
| `CONFIDENCE_THRESHOLD` | `0.28` (`0.45` en `.env.example` y Render) | Confianza mínima para vehículos. |
| `DEFAULT_FIRE_CONF` / `DEFAULT_SMOKE_CONF` | `0.32` / `0.14` | Umbrales de fuego y humo del servidor web. La CLI usa `--fire-conf` y `--smoke-conf`. |
| `CONSECUTIVE_FIRE_FRAMES_REQUIRED` | `2` | Frames para confirmar fuego (el servidor web aplica un mínimo de 3). |
| `INCIDENT_COOLDOWN_SECONDS` | `10` | Espera entre alertas para evitar duplicados. |

#### Persistencia

| Variable | Valor por defecto en el código | Uso |
| :--- | :--- | :--- |
| `POSTGRES_URL_NON_POOLING`, `DATABASE_URL` o `POSTGRES_URL` | vacío | PostgreSQL, por ese orden de prioridad. Sin ninguna, el historial vive en memoria y se pierde al reiniciar. |
| `BLOB_READ_WRITE_TOKEN` | vacío | Imágenes de evidencia en Vercel Blob. |
| `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_BUCKET` | vacío, vacío, `incident-evidence` | Supabase Storage, respaldo de Vercel Blob para las imágenes. |

#### Servicios externos

| Variable | Valor por defecto en el código | Uso |
| :--- | :--- | :--- |
| `ROBOFLOW_API_KEY`, `MODEL_ID_PLACAS` | vacío, `vehicle-registration-plates-trudk/2` | Detección de placas. |
| `OPENWEATHER_API_KEY` | vacío | Meteorología. |
| `RAPIDAPI_KEY` | vacío | Ficha técnica del vehículo (`car-api2`). |
| `TWILIO_ACCOUNT_SID`, `TWILIO_FROM_PHONE`, `TWILIO_TO_PHONE` | vacío | Envío de SMS. |
| `TWILIO_API_KEY` + `TWILIO_API_SECRET`, o `TWILIO_AUTH_TOKEN` | vacío | Autenticación con Twilio; si están ambas opciones, se usa la API Key. |
| `ENRICHMENT_SERVICE_URL` | URL del servicio en Render | Dirección del microservicio. |
| `ENRICHMENT_SERVICE_API_KEY` | clave de demostración | Debe coincidir con `SERVICE_API_KEY` del microservicio. |

> `TELEGRAM_*`, `IOU_THRESHOLD`, `MODEL_ID_VEHICULOS` y `MODEL_ID_FUEGO` están definidas, pero la aplicación todavía no las aplica; `MAPS_API_KEY` se carga, pero la geocodificación usa OpenStreetMap.

### Cámaras

`config/cameras.json` define la distancia y las líneas virtuales de calibración. Hoy solo lo lee la CLI (`python main.py --camera camera_01`, con `--show-lines` para dibujar las líneas); el servidor web usa una distancia fija de 15 m.

---

<a id="limitaciones"></a>
## ⚠️ Limitaciones y Seguridad

- **Datos vehiculares simulados:** si no hay una fuente real, la ficha de una placa (marca, modelo e incluso el reporte de robo) se genera a partir de un hash. Incluso con `RAPIDAPI_KEY`, una placa sin VIN conocido se consulta con un VIN de muestra. No uses estos datos para decisiones reales.
- **Tickets CAD-911 de demostración:** el folio se genera localmente; no hay conexión con una central de emergencias.
- **API principal sin autenticación:** salvo `POST /api/v1/incidents/evaluate-and-dispatch`, los endpoints de `server.py` son públicos, incluidos los de control, subida de video y configuración. Restringe el acceso antes de exponer el servidor.
- **Clave de demostración pública:** `titan-secret-key-2026` está en el repositorio. Sustitúyela en ambos servicios en cualquier despliegue real.

---

<a id="api"></a>
## 🔌 API

Referencia de endpoints REST y WebSocket: 👉 **[docs/API.md](docs/API.md)**. Con el servidor en marcha, la documentación interactiva está en `http://localhost:8000/docs`.

---

<a id="despliegue"></a>
## ☁️ Despliegue en la Nube (Render CI/CD) y Documentación

El proyecto cuenta con despliegue automatizado en la nube mediante **Docker** y **Render**:

- Servidor web FastAPI, streaming en vivo y PWA empaquetados en un solo contenedor optimizado.
- Auto-deploy al hacer `git push origin main` (protegido por Pull Requests y CI).
- **Proceso formal de despliegue (Before, Deploy, Verify, Roll back, Record):** 👉 **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)**
- **Guía técnica detallada de Render + Vercel:** 👉 **[DEPLOYMENT.md](DEPLOYMENT.md)**
- **Bitácora de desarrollo (Development Log):** 👉 **[docs/DEVELOPMENT_LOG.md](docs/DEVELOPMENT_LOG.md)**

---

## Prueba del agente

Esta sección la escribió el agente desde Inerpy.

**Última actualización:** 28 de diciembre de 2026
