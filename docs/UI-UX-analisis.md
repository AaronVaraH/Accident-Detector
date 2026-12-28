# Análisis UI/UX de la PWA (TITAN Vision)

**Tarea:** AD-7 · **Fecha:** 2026-12-28 · **Base analizada:** `main`

Plan de trabajo derivado: [UI-UX-plan-de-mejora.md](UI-UX-plan-de-mejora.md)

## Alcance y método

- Se revisaron `pwa/index.html`, `pwa/historial.html`, `pwa/app.js`, `pwa/style.css`, `pwa/sw.js` y `pwa/manifest.json`.
- La interfaz se ejecutó en Chromium con un servidor local que imita las rutas de `server.py` y devuelve **datos de prueba**. No se levantó el backend de visión.
- Tamaños probados: 1440×900, 1280×720, 820×1180, 390×844 y 320×640, además de un barrido de anchos entre 320 y 768 px.
- **No se probó:** cámara real, WebSocket de telemetría, audio, instalación en un dispositivo físico, iOS/Safari ni lectores de pantalla.

## Resumen

La base visual es consistente: paleta y tipografías definidas en variables CSS, jerarquía clara en escritorio, el video como protagonista, foco visible en controles y soporte de `prefers-reduced-motion`. Los problemas graves están en **teléfono** y **sin conexión**, que son justo los escenarios que justifican una PWA.

| Severidad | Hallazgos |
|---|---|
| Crítica | 2 |
| Alta | 6 |
| Media | 9 |
| Baja | 4 |

## Arquitectura de pantallas

| Vista | Ruta | Contenido |
|---|---|---|
| Home | `/` | Video, controles de cámara en el pie |
| Enriquecimiento | `/#enriquecimiento` | Consulta de placa/VIN, clima y despacho CAD-911 |
| Historial | `/#historial` | Incidentes, expediente, exportación |
| Historial independiente | `/historial` | Segunda implementación del historial |

La barra lateral concentra navegación, telemetría, entidades, placas y sensibilidad.

## Hallazgos

### Críticos

**C1. En teléfonos de hasta 390 px no se puede abrir el menú.**
La barra superior no se reacomoda: el selector de fuente, las etiquetas `MS` y `BACKLOG`, y los botones de la derecha se enciman. El botón del menú queda debajo del indicador HTTPS y no recibe el toque. Se comprobó en 320, 360 y 390 px; desde 414 px funciona. Sin menú no hay acceso a Enriquecimiento, Historial, telemetría ni sensibilidad. La página además se desborda a lo ancho (502 px en una pantalla de 390).
Causa: `.app-navbar` no tiene reglas responsivas (`style.css`, consultas de 900 y 600 px).

![Barra superior encimada a 390 px](img/uiux/movil-barra-superior.png)

**C2. Sin conexión la aplicación se muestra sin estilos.**
El HTML pide `style.css?v=16` y `app.js?v=16`, pero `sw.js` precachea las rutas sin `?v=16` y `caches.match` distingue la consulta. Con la red cortada, la página carga como HTML plano. El README promete funcionamiento offline de la shell. `/historial` tampoco está en la lista de precarga.

![Pantalla principal sin conexión](img/uiux/sin-conexion.png)

### Altos

**A1. La alerta de emergencia solo se ve en Home.** El banner vive dentro de `#view-home`. En Enriquecimiento o Historial suena la sirena sin indicar qué pasa. Tampoco tiene `role="alert"` ni `aria-live`.

**A2. Acciones con consecuencias sin confirmación.** Un clic despacha la alerta CAD-911. Un clic en la etiqueta de estado avanza `PENDIENTE → EN_ATENCION → RESUELTO → PENDIENTE`: un toque accidental reabre un incidente cerrado y no hay deshacer. La etiqueta no parece un botón.

**A3. No se comunica la pérdida de conexión.** Si cae la telemetría, los contadores conservan el último valor. Varios fallos de red solo se escriben en consola (consulta de placa, expediente en `/historial`, cambio de estado). El indicador de carga se oculta a los 2.2 s haya o no video. Un operador puede creer que está viendo la escena en vivo.

**A4. Elementos clicables que no funcionan con teclado.** Las tarjetas de incidente, la etiqueta de estado y las placas detectadas son `div`/`span` con `onclick`, sin foco ni rol. Las etiquetas «Subir video» y «Analizar foto» ocultan su `input` con `display:none` y no reciben foco. Con la barra lateral colapsada, sus controles invisibles siguen enfocables.

**A5. Tamaños táctiles y de texto pequeños.** En 390 px, los 9 controles visibles de Home miden menos de 44 px en alguna dimensión. En escritorio, Home tiene 38 elementos con texto menor a 12 px; hay tamaños desde 0.62rem (~10 px). El `viewport` además bloquea el zoom (`user-scalable=no`), así que no se puede compensar.

**A6. Contraste insuficiente del texto secundario.** `--text-dim` (`#64748b`) da entre 3.7:1 y 4.2:1 sobre los fondos usados; el mínimo WCAG AA para texto pequeño es 4.5:1. Afecta descripciones, estados vacíos, horas y etiquetas del expediente. `--text-muted` sí cumple (6.8:1 o más).

### Medios

**M1. Traducción ES/EN incompleta.** Al cambiar a EN siguen en español las descripciones, botones (Consultar, Despachar, Actualizar), filtros, estados, expediente, avisos, «2 activas» y las etiquetas sobre el video. `<html lang>` no cambia. `/historial` no tiene selector de idioma.

**M2. Dos historiales distintos.** `index.html#historial` y `historial.html` duplican estructura y lógica con diferencias: solo el segundo lista placas y no comparte barra superior, idioma ni toasts.

**M3. La sensibilidad no se conserva ni se sincroniza.** Al recargar, los controles vuelven a los valores fijos del HTML, que pueden no coincidir con los del servidor. En `/historial` los controles se muestran pero no hacen nada.

**M4. La lista de historial no se actualiza sola.** Cada 5 s se consulta `/api/incidents` para pintar `#incident-timeline`, un elemento que no existe. La vista Historial solo se refresca al entrar, filtrar o pulsar Actualizar. No tiene paginación (límite fijo de 150) y los totales se calculan sobre lo filtrado.

**M5. No hay botón para instalar.** `app.js` busca `#btn-pwa-install`, que no está en el HTML, y además cancela el aviso nativo con `preventDefault()`. El README indica usar «INSTALAR PWA».

**M6. Manifiesto incoherente.** Los accesos directos apuntan a `#stream` y `#phone-camera`, que no existen. `theme_color` es cian en el manifiesto y `#070a11` en el HTML. Los iconos se declaran `any maskable` a la vez. El nombre del manifiesto no coincide con la marca TITAN Vision.

**M7. La barra lateral mezcla niveles.** Navegación, datos en vivo y calibración comparten una columna de 300 px. En móvil todo queda dentro del cajón, por lo que los conteos de fuego y siniestros no se ven junto al video.

**M8. Lenguaje técnico en la interfaz.** «MS: INTEGRADO ACTIVO», «BACKLOG (3)», «ENERGÍA», «IA UPLINK», `EN_ATENCION`, `camera_01`, «POSTGRESQL + BLOB» describen la implementación, no lo que el operador necesita saber.

**M9. Ausencia de datos presentada como dato seguro.** Antes de tener respuesta se muestra «SECO» y «BAJO» en verde; en el expediente los faltantes se rellenan con «CRÍTICO», «Gasolina», «México», «camera_01» o «Pavimento Seco».

### Bajos

- **B1.** Pie casi vacío fuera de Home, que resta altura útil.
- **B2.** Se piden tipografías a Google Fonts; sin red cambian a las del sistema.
- **B3.** Estilos en línea y colores repetidos fuera de las variables (`#00ff88` y `#00ff9d` conviven).
- **B4.** La ubicación se solicita al cargar, sin explicar para qué.

## Historias de usuario relacionadas

- **US-01 (AC-01.4):** pide un recuadro rojo intermitente con «COLISIÓN DETECTADA». El overlay del cliente está oculto durante el uso de cámara; el dibujo del video lo hace el servidor y no se verificó aquí.
- **US-02 (AC-02.2):** la sirena y la vibración existen, pero A1 limita su utilidad. El README dice que la sirena es sintetizada sin archivos; el código usa `alarma.mp3` y sintetiza solo como respaldo.
