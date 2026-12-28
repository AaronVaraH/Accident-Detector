# Plan de mejora UI/UX de la PWA

**Tarea:** AD-7 · Parte de [UI-UX-analisis.md](UI-UX-analisis.md); los códigos (C1, A1…) son los de ese documento.

El orden es por riesgo para el operador. Cada fase puede salir en su propio Pull Request. Tamaño relativo: **S** (cambio localizado), **M** (varios archivos), **L** (reestructura).

## Fase 1. Que funcione en teléfono y sin conexión

| Cambio | Resuelve | Tamaño | Se da por hecho cuando |
|---|---|---|---|
| Barra superior responsiva: fuera etiquetas `MS`/`BACKLOG` y texto HTTPS bajo 600 px (moverlos al cajón); el selector se encoge | C1 | S | A 320, 360 y 390 px el menú responde y no hay desplazamiento horizontal |
| Alinear las URL del service worker con las del HTML (quitar `?v=` o precachearlas igual) y subir `CACHE_NAME`; incluir `/historial` | C2 | S | Con la red cortada, la app conserva estilos e iconos |
| Aviso visible «Sin conexión / datos detenidos» y contadores atenuados | A3 | M | Al apagar el servidor, el aviso aparece en pocos segundos y desaparece al volver |

## Fase 2. Alertas y acciones seguras

| Cambio | Resuelve | Tamaño | Se da por hecho cuando |
|---|---|---|---|
| Sacar el banner de `#view-home` al nivel de la app, con `role="alert"` | A1 | S | La alerta se ve desde cualquier vista |
| Confirmar el despacho CAD-911 con resumen de tipo, placa y ubicación; bloquear el botón mientras envía | A2 | M | Un clic no despacha y un doble clic no duplica |
| Cambio de estado con botón explícito y menú de estados; confirmar al reabrir | A2 | M | El estado solo cambia por elección expresa |
| Mostrar error visible en consulta, expediente y cambio de estado | A3 | S | Ningún fallo queda solo en consola |
| Mostrar «Sin datos» en vez de valores supuestos | M9 | S | No aparece «BAJO», «SECO» ni «CRÍTICO» sin dato real |

## Fase 3. Accesibilidad

| Cambio | Resuelve | Tamaño | Se da por hecho cuando |
|---|---|---|---|
| Usar `button` en tarjetas, estados y placas; `input` de archivo enfocable; barra colapsada con `inert` | A4 | M | Todo el flujo se completa solo con teclado |
| Áreas táctiles de 44 px en móvil, texto mínimo de 12 px y permitir zoom | A5 | M | Se cumple en 390 px |
| Aclarar `--text-dim` hasta al menos 4.5:1 | A6 | S | Medición de contraste en los cuatro fondos |

## Fase 4. Consistencia

| Cambio | Resuelve | Tamaño | Se da por hecho cuando |
|---|---|---|---|
| Un solo historial: llevar las placas a la SPA y redirigir `/historial` a `/#historial` | M2 | M | Existe una sola implementación |
| Traducción completa con claves `data-i18n` y `<html lang>` dinámico | M1 | M | En EN no queda texto en español en la interfaz |
| Leer la sensibilidad del servidor al cargar y agregar «Restablecer» | M3 | M | Los controles reflejan el valor activo |
| Refrescar el historial con la vista abierta y quitar la consulta a `#incident-timeline` | M4 | S | Un incidente nuevo aparece sin pulsar Actualizar |
| Botón «Instalar» real y manifiesto corregido | M5, M6 | S | La instalación se ofrece y los accesos directos abren su vista |

## Fase 5. Reorganización visual

| Cambio | Resuelve | Tamaño | Se da por hecho cuando |
|---|---|---|---|
| Franja de fuego, humo y siniestros junto al video en móvil; sensibilidad en una sección de ajustes | M7 | L | Los conteos críticos se ven sin abrir el menú |
| Renombrar etiquetas técnicas con operadores reales | M8 | S | Un usuario nuevo explica qué significa cada indicador |
| Limpieza de pie, fuentes locales, colores en variables y explicación antes de pedir ubicación | B1–B4 | S | Sin colores sueltos ni fuentes externas |

## Cómo verificar

1. Repetir las capturas en 320, 390, 820 y 1440 px.
2. Cargar, cortar la red y recargar.
3. Recorrer las tres vistas solo con teclado.
4. Probar en un Android y un iPhone reales: cámara, sirena, vibración e instalación (pendiente desde el análisis).
