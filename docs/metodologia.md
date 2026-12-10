# Metodología de trabajo

Este documento describe la metodología con la que se desarrolla SAFI. Está basada en AI-DLC (ciclo de vida de desarrollo impulsado por IA), adaptada a un desarrollo en solitario en el que la IA propone y ejecuta, y el alumno supervisa y decide en los puntos críticos.

## Principios

- **La IA propone, el humano decide.** Las decisiones de alcance, arquitectura y aceptación de cambios quedan registradas con el responsable humano.
- **Especificación primero.** Cada unidad de trabajo parte de criterios de aceptación escritos antes de programar.
- **Trabajo por unidades.** El proyecto se divide en unidades de trabajo con alcance cerrado, dependencias explícitas y criterios comprobables.
- **Trazabilidad.** Cada decisión, prueba y métrica queda registrada para la memoria del TFG.

## Conceptos

- **Unidad de trabajo:** bloque funcional con nombre, alcance, criterios de aceptación y dependencias (por ejemplo, "Clientes").
- **Fases por unidad:** diseñar, construir, revisar y cerrar. Son las etapas por las que pasa cada unidad, no el proyecto completo.
- **Bolt:** ciclo corto de trabajo de horas o de un día dentro de la fase de construcción.
- **Punto de control:** momento en el que la IA se detiene y pide una decisión humana. Se registra en `docs/decisiones.md`.

## Ciclo del proyecto

### 1. Concebir (inicio del proyecto)

Se define el mapa completo de unidades de trabajo. Para cada unidad se escribe su alcance, sus criterios de aceptación y sus dependencias. El mapa se aprueba antes de programar.

### 2. Recorrido de cada unidad

1. **Diseñar.** La IA propone modelo de datos, contratos de API y componentes. El alumno aprueba el diseño antes de codificar. *Punto de control.*
2. **Construir.** Por bolts: primero se escriben las pruebas a partir de los criterios de aceptación y después el código que las cumple.
3. **Revisar.** Se comprueba cada criterio, se revisan los puntos críticos (por ejemplo, el aislamiento entre empresas) y se registran las decisiones. *Punto de control.*
4. **Cerrar.** La unidad se da por terminada cuando sus criterios están cumplidos y sus pruebas pasan. Después se actualiza el mapa con lo aprendido.

### 3. Orden de ejecución

Las unidades se abordan respetando sus dependencias. Una unidad no se cierra mientras tenga criterios pendientes.

## Ejemplo: mapa inicial de unidades

| Unidad | Alcance | Depende de |
|---|---|---|
| U1 Base multiempresa | Modelo de datos, aislamiento por empresa, autenticación | — |
| U2 Roles | Administrador y empleado, permisos | U1 |
| U3 Clientes | Alta, listado, búsqueda y edición de clientes | U1, U2 |
| U4 Facturas | Emisión y numeración de facturas | U3 |
| U5 Verifactu | Registro de facturación, hash encadenado, QR, validación XSD | U4 |
| U6 Captura móvil | PWA y subida de fotos | U1 |
| U7 Extracción Donut | Microservicio FastAPI y precisión por campo | U6 |
| U8 Panel documental | Búsqueda, filtros y revisión de documentos | U7 |

Ejemplo de recorrido de la unidad U3 Clientes:

- **Diseñar:** la IA propone la tabla de clientes con su identificador de empresa y los endpoints de ASP.NET. Punto de control: se aprueba el contrato.
- **Construir:** bolt 1, pruebas de alta y listado; bolt 2, implementación; bolt 3, búsqueda y edición.
- **Revisar:** se verifica que una empresa no puede ver clientes de otra. Punto de control: se registra la decisión sobre el filtro global.
- **Cerrar:** criterios cumplidos, pruebas en verde, mapa actualizado.

## Métricas registradas

Por unidad:
- Criterios de aceptación cumplidos (por ejemplo, 9 de 10).
- Número de pruebas automáticas y porcentaje que pasa.
- Horas por fase: diseñar, construir, revisar y cerrar.
- Propuestas de la IA aceptadas, modificadas o rechazadas.
- Defectos encontrados en revisión y después de cerrar la unidad.

Para el modelo Donut: precisión campo por campo sobre un conjunto de prueba que no se usa para entrenar, comparada con el pipeline OCR clásico.

## Estructura de documentación

- `docs/metodologia.md`: este documento.
- `docs/mapa-unidades.md`: mapa de unidades con criterios de aceptación. *Pendiente.*
- `docs/decisiones.md`: registro de puntos de control, con lo propuesto por la IA, lo decidido y el motivo. *Pendiente.*
- `docs/metricas.md`: registro de tiempos, pruebas y defectos por unidad. *Pendiente.*
