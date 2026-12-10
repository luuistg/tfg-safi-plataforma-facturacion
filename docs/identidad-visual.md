# Identidad visual de SAFI

Documento vivo. Recoge las decisiones de diseño ya tomadas en el mockup (`SAFI - Mockup de la aplicación`) para que los valores de color, tipografía, espaciado, radios y bloques sean siempre los mismos al implementar el frontend (React, PWA). Si una pantalla contradice este documento, se corrige la pantalla o se cambia este documento de forma explícita, nunca a medias.

## 1. Principios

- **Sobrio y de oficina.** La herramienta se usa muchas horas: contraste suave, sin decoración innecesaria.
- **Capas claras.** Fondo (barra y lienzo), hoja (contenido principal) y tarjetas (bloques dentro de la hoja). Cada capa se distingue por color y sombra, no por bordes gruesos.
- **Cuadrado y firme.** Tarjetas, controles y etiquetas tienen esquinas poco redondeadas. Solo el avatar, el botón del asistente y el buscador de cabecera son redondos.
- **Un color de acción.** El teal de marca es el único color de acción. El rojo queda reservado para importes vencidos o errores.

## 2. Color

Paleta 60/30/10 aplicada así: el 60 % es crema claro (lienzo y barra), el 30 % es blanco hueso (hoja) con tarjetas blancas, y el 10 % es teal (acciones, marca y estado activo).

| Rol | Valor | Uso |
|---|---|---|
| Lienzo / barra de navegación | `#F6F3EC` | Fondo general y barra lateral |
| Hoja y cabecera | `#FCFBF8` | Hoja de contenido, cabecera superior y chat |
| Tarjeta | `#FFFFFF` | Bloques dentro de la hoja, campos de texto |
| Borde suave | `#E5E7EB` | Separadores, bordes de tarjeta y tablas |
| Borde de control | `#D1D5DB` | Bordes de botones secundarios y campos |
| Texto principal | `#1F2328` | Títulos y datos |
| Texto secundario | `#4B5563` | Iconos y elementos de navegación inactivos |
| Texto terciario | `#6B7280` | Subtítulos, metadatos, cabeceras de tabla |
| Teal (marca, acción) | `#3F6B67` | Botón principal, logo, enlaces, elemento activo |
| Teal suave | `#E3EDEC` | Fondo de etiquetas de estado "Facturación" y similares, avatar |
| Estado pendiente | fondo `#F3E9D2`, texto `#6B5B3E` | Factura o cobro pendiente |
| Estado vencido | fondo `#FBE7EA`, texto `#C81E36` | Cobro vencido, importe pendiente en rojo |
| Estado borrador | fondo `#E5E7EB`, texto `#374151` | Factura en borrador |

Reglas:
- El teal `#3F6B67` sobre blanco tiene un contraste de aproximadamente 5,8:1 y cumple WCAG AA para texto. El teal claro `#5F8C89` con texto blanco no cumple (≈3,75:1), así que no se usa con texto blanco.
- El rojo `#C81E36` no se usa como fondo de botones. Solo marca importes vencidos o errores.
- No aparecen más colores de acento. Los estados usan solo los tres pares de la tabla.

## 3. Tipografía

- **Familia:** Manrope (Google Fonts) para todo, con `system-ui` como respaldo.
- **Pesos:** 400 (texto), 500 (datos secundarios), 600 (etiquetas, títulos de bloque, elemento activo), 700 (títulos de página, importes grandes).
- **Escala:**

| Uso | Tamaño | Peso | Notas |
|---|---|---|---|
| Título de página (h1) | 24 px | 700 | `letter-spacing: -0.01em` |
| Importe destacado (KPI) | 20–22 px | 700 | En tarjetas de indicadores |
| Título de bloque | 15 px | 600 | Encima del contenido de cada tarjeta |
| Texto de cuerpo | 14 px | 400 | Tablas, formularios, listas |
| Etiqueta, metadatos | 13 px | 400 | Subtítulos, rótulos de campo |
| Estado, cabecera de tabla | 12 px | 600 | La cabecera de tabla va en mayúsculas con `letter-spacing: 0.04em` |

## 4. Espaciado y tamaños

Base de 4 px. Los valores son fijos en el mockup y se usan así en la implementación.

| Elemento | Valor |
|---|---|
| Ventana de escritorio de referencia | 1280 × 900 px |
| Captura móvil de referencia | 390 × 844 px |
| Cabecera superior | alto 56 px, padding horizontal 16 px, borde inferior `#E5E7EB` |
| Logo | 30 × 30 px, radio 9 px |
| Buscador de cabecera | 460 px de ancho, padding 9 px 16 px, radio 999 px (pastilla) |
| Iconos de cabecera | 36 × 36 px, radio 10 px |
| Avatar de usuario | 32 × 32 px, redondo |
| Barra lateral (contraída) | 64 px de ancho |
| Barra lateral (expandida) | 208 px de ancho |
| Barra lateral: padding | 20 px arriba, 10 px a los lados |
| Elemento de navegación | padding 9 px 12 px, hueco 12 px entre icono y texto, radio 4 px |
| Icono de navegación | 18 × 18 px, trazo 2 px |
| Hoja de contenido | margen 12 px a derecha, sin margen inferior, radio 16 px arriba y 0 abajo |
| Padding de la hoja | 28 px vertical, 36 px horizontal |
| Hueco entre bloques de la hoja | 18 px |
| Tarjeta | padding 18 px, radio 4 px, sin borde |
| Huecos dentro de tarjeta | 6 px entre líneas de datos, 12 px entre bloques, 9 px de padding vertical en filas |
| Botón principal | padding 9 px 16 px, radio 4 px, texto 14 px 600 |
| Botón secundario | padding 9 px 14 px, radio 4 px, borde `#D1D5DB`, fondo blanco |
| Campo de texto | padding 9 px 12–14 px, radio 4 px, borde `#D1D5DB` |
| Etiqueta de estado | padding 3 px 10 px, radio 2 px, texto 12 px |
| Filtro (chip) | padding 6 px 12 px, radio 4 px, texto 13 px |
| Botón flotante del asistente | 44 × 44 px, redondo, abajo a la derecha, 16 px de separación |
| Panel del asistente | 340 × 440 px, radio 4 px, abajo a la derecha, 72 px sobre el borde inferior |

## 5. Radios

Un único criterio: cuadrado con poco redondeo, un paso más firme que en la versión anterior.

- **4 px:** tarjetas, botones, campos de texto, elementos de navegación, filtros, paneles del asistente.
- **2 px:** etiquetas de estado.
- **16 px (solo arriba):** hoja de contenido.
- **Redondo:** avatar y botón flotante del asistente.
- **Pastilla (999 px):** solo el buscador de cabecera.

No se mezclan radios distintos en un mismo bloque. Las burbujas del chat usan 14 px con una esquina de 4 px, que es la excepción de conversación.

## 6. Sombras y superficies

- **Hoja:** `0 1px 2px rgba(16,24,40,.06), 0 8px 24px rgba(16,24,40,.08)`. Es la única superficie elevada de la pantalla.
- **Elemento activo de la barra lateral:** `0 1px 2px rgba(16,24,40,.06)`, con fondo `#FCFBF8`.
- **Botón flotante del asistente:** `0 6px 18px rgba(63,107,103,.35)`.
- **Panel del asistente:** `0 12px 32px rgba(16,24,40,.18)`.
- Las tarjetas dentro de la hoja no llevan sombra: se separan del fondo por color.

## 7. Estructura de la pantalla de escritorio

De arriba abajo:

1. **Cabecera superior** (56 px): logo, buscador centrado, ayuda, ajustes y avatar.
2. **Fila principal**, a la izquierda la barra lateral y a la derecha la columna de contenido.
3. **Columna de contenido:** migas de pan (si la sección tiene niveles) y la hoja.
4. **Capas flotantes:** botón del asistente abajo a la derecha y su panel cuando está abierto.

### Barra lateral

- Iconos de trazo y etiquetas de texto. Orden fijo: Panel, Clientes, Facturas, Documentos, Informes.
- Elemento activo: fondo de hoja, sombra suave y texto teal en 600.
- Por defecto está contraída (64 px) y solo muestra iconos. El botón de contraer/expandir va en la parte inferior, pegado al borde.
- Al expandirse (208 px) se muestran las etiquetas. La hoja se estrecha: la barra empuja el contenido, no se superpone.
- No hay barra lateral secundaria. Las subsecciones se resuelven dentro de la propia hoja.

### Migas de pan

- Van encima de la hoja, fuera de ella, con 16 px arriba y 10 px abajo, alineadas a la izquierda.
- Texto 13 px. Los niveles anteriores son enlaces en teal 600; el nivel actual va en texto principal 600 y sin enlace.
- Separador: `›` en `#9CA3AF`.
- El Panel no tiene migas, porque es la raíz de la navegación.
- Cada sección empieza su propia ruta:
  - Clientes: `Clientes`
  - Ficha de cliente: `Clientes › [Nombre del cliente]`
  - Nueva factura: `Clientes › [Cliente] › Nueva factura (borrador)`

### Hoja

- Fondo `#FCFBF8`, esquinas superiores redondeadas (16 px), pegada al borde inferior de la pantalla, sin margen inferior.
- Contenido con scroll vertical si no cabe. La hoja nunca se corta por abajo.

## 8. Elementos de la vista de detalle

Cuadros de contenido, más cuadrados que en el resto de pantallas:

- **Cabecera de ficha:** título (h1), subtítulo con identificador fiscal y dirección en 14 px `#6B7280`, y acciones a la derecha (botón secundario "Editar", botón principal "Nueva factura").
- **Pestañas** (Resumen, Facturas, Documentos, Notas): texto 14 px, la activa en teal 600 con línea inferior de 2 px teal. Separador inferior `#E5E7EB`.
- **Columna principal** (flexible): bloques apilados con hueco de 16 px. Cada bloque es una tarjeta blanca con radio 4 px.
- **Columna lateral** (290 px fijos): bloques de indicadores y actividad, con el mismo radio y padding.
- **Filas de datos:** separadas por línea `#E5E7EB`, con 9 px de padding vertical. El importe pendiente vencido va en `#C81E36`.

## 9. Componentes

- **Botón principal:** fondo `#3F6B67`, texto blanco 600, radio 4 px.
- **Botón secundario:** fondo blanco, borde `#D1D5DB`, texto `#1F2328`, radio 4 px.
- **Enlace de acción** dentro de fila: texto teal 600, con flecha `→`.
- **Etiqueta de estado:** radio 2 px, 12 px, colores de la tabla de estados.
- **Chip de filtro:** radio 4 px, activo en teal con texto blanco, inactivo con borde `#D1D5DB`.
- **Campo de búsqueda de página:** radio 4 px, borde `#D1D5DB`, 320 px de ancho en listados.
- **Asistente:** botón flotante teal redondo; panel con cabecera de 52 px, mensajes (burbuja del usuario en teal con texto blanco; burbuja del asistente en `#F6F3EC`), y el campo de texto con botón "Enviar" en la base. Las respuestas del asistente citan la fuente (número de factura, por ejemplo) en texto 12 px `#6B7280`.

## 10. Iconos

- Estilo de trazo: `stroke-width` 2, extremos y uniones redondeados, sin relleno.
- Tamaño: 18 px en navegación y botones de cabecera, 22 px en el botón flotante del asistente.
- Color: `currentColor`, heredado del contexto.
- Conjunto: trazos sencillos tipo Feather. Si se cambia de conjunto, se actualiza esta sección entera.

## 11. Pendiente de decidir

- Pantalla móvil (captura de facturas): aplicar la misma paleta, tipografía y radios, pero sin barra lateral. Decidir si el asistente también aparece en móvil.
- Estados vacíos, de carga y de error: no están diseñados todavía.
- Modo oscuro: fuera del alcance del TFG salvo que se pida explícitamente.
- Contraste de los estados pendiente y vencido: revisar con medición formal antes de la entrega.

## Historial de decisiones

| Fecha | Decisión |
|---|---|
| 2026-12-06 | Paleta 60/30/10 con crema `#F6F3EC`, blanco hueso `#FCFBF8` y teal `#3F6B67`. El rojo queda para importes vencidos. |
| 2026-12-06 | Tipografía Manrope. Se descartó Plus Jakarta Sans e Inter. |
| 2026-12-06 | Barra lateral con iconos y etiquetas, contraída por defecto y empujando el contenido. Sin barra secundaria. |
| 2026-12-06 | Migas de pan encima de la hoja, sin nivel "Panel", que es la raíz. |
| 2026-12-06 | Radios cuadrados: 6 px en tarjetas y controles, 4 px en etiquetas. Solo el avatar y el botón del asistente son redondos. |
| 2026-12-07 | Radios un paso más firmes: 4 px en tarjetas y controles, 2 px en etiquetas. La hoja mantiene 16 px arriba. |
| 2026-12-06 | Asistente flotante abajo a la derecha, 44 px, con panel de 340 × 440 px. |
