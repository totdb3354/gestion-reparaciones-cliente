# Móvil, fase 1: Pendientes de los técnicos en el móvil

Fecha: 15/12/2026 · Versión: **1.9.0** (reservada en `Apuntes/versiones.md`; la 1.7.0 y la 1.8.0 son de otras sesiones) ·
Ramas: `dev_movil_pendientes` en la web; `docs_movil_pendientes` en la raíz. Decidido el 15/12 (opción **B**).
Prototipo aprobado: [assets/2026-12-15-movil-pendientes-prototipo.html](assets/2026-12-15-movil-pendientes-prototipo.html).
Base: [2026-12-14-movil-fase0-design.md](2026-12-14-movil-fase0-design.md) (1.6.0, en producción) y su regla de trabajo.

## Por qué

Los técnicos tienen que poder trabajar **todo** desde el móvil: ver sus pendientes, hacer las acciones rápidas y reparar. Es
demasiado para una versión, así que se parte (decidido el 15/12):

| Versión | Qué |
|---|---|
| **1.9.0 (esta)** | Lista de Pendientes (Reparaciones, Glass, Pulidos) en tarjetas, filtros y acciones |
| siguiente | Formulario de reparación en el móvil (cada fila de componente como tarjeta, cabecera, «Otras acciones», Guardar) |
| después | Stock de teléfonos, Pedidos y Asignaciones, una versión cada una |

Hoy, en el móvil, Pendientes es la tabla de escritorio (10 columnas) desplazándose de lado, y las acciones solo están en el menú
del clic derecho.

## Opciones que se miraron (prototipo)

| Opción | Qué era | Decisión |
|---|---|---|
| A · Tocar la tarjeta | Una hoja desde abajo con todas las acciones, también «Añadir reparación» | Descartada: la acción más usada queda a dos toques |
| **B · Botón y «⋯»** | «Añadir reparación» en la tarjeta, a un toque; el resto en «⋯» (la misma hoja) | **Elegida** |

## Cómo se elige la vista

- Hook nuevo **`useEsMovil()`** en `src/shared/lib/movil.ts` (junto a `CONSULTA_MOVIL` y `esMovil()` de la 1.6.0): lee
  `window.matchMedia(CONSULTA_MOVIL)` con `useSyncExternalStore` y se actualiza al cambiar el ancho. Sin `matchMedia` (jsdom),
  `false`.
- Por debajo de 768 px la pantalla pinta **tarjetas**; por encima, la **tabla de siempre**. Se pinta **una de las dos**, no las dos
  con una escondida por CSS: el escritorio no tiene ni un elemento de más y las pruebas unitarias actuales (jsdom = escritorio)
  no cambian.
- Al girar el móvil o cambiar el ancho, la vista cambia sola. La selección de pulidos y los filtros se conservan (viven en el estado
  de la página y en los stores, no en la tabla).

## Qué se ve en el móvil

### Cabecera y filtros (clases `max-md:` sobre lo que ya hay)

- Menos margen: la página pasa de `p-10` a `max-md:p-3`.
- Las pestañas **Reparaciones (n) · Glass (n) · Pulidos (n)** (`TogglePill`) a todo el ancho, repartidas a partes iguales.
- Título algo más pequeño, con la píldora del contador al lado.
- Filtros: el **IMEI a todo el ancho** (`FiltroImei`, hoy `w-[160px]`); debajo, **Tipo** (solo en Reparaciones y Glass) y
  **Limpiar** en la misma línea. En Pulidos, debajo del IMEI: **Limpiar** y **Seleccionar todo**.
- «Actualizado hace…» (`EtiquetaActualizado`) sigue debajo de la lista.

### Tarjeta de Reparaciones y Glass (`TarjetaPendiente`)

De arriba abajo, como en el prototipo:

1. **Tipo** (`BadgeTipo`), **Id** (`idRep`) y, a la derecha, la **fecha de asignación** (`fechaAsig`, mismo formato que la tabla).
2. **IMEI grande**, con la mini-píldora «Glass: X» o «Rep: X» cuando la lleva (la misma lógica que `CeldaImeiPendiente`).
3. **Modelo** completo (`descripcionTrabajo`).
4. «Asignó: `nombreTecnicoAsigna`» y, si hay, «· Cliente: `cliente`».
5. El **comentario** de la asignación (`comentarioAsignacion`) completo, en una caja gris, si lo hay.
6. Los **estados** (`badgesEstado`: Urgente, Por cerrar, entrega del glass, Incidencia, Solicitud / En camino / Recibido, Normal),
   con las mismas etiquetas y colores que la tabla.
7. Abajo: el botón **«Añadir reparación»** o **«Añadir glass»** (abre el mismo formulario, la misma ruta hija que hoy) y el botón
   **«⋯»** («Más acciones»). En un glass bloqueado (`ocultarAnadirGlass`) no sale «Añadir glass»: solo «⋯».

El borde izquierdo de color es el mismo que el de la fila: naranja si hay solicitud de pieza (`esSolicitud > 0`), rojo si es
incidencia, sin color si no.

### Hoja de acciones («⋯»)

Componente común nuevo **`HojaAcciones`** (`src/shared/ui/HojaAcciones.tsx`), una hoja que sube desde abajo (`Dialog` de Radix,
solo se usa en el móvil): cabecera con el IMEI y «Id · modelo», una lista de opciones grandes (al menos 48 px de alto) y
«Cancelar». Se cierra al elegir, al tocar fuera, con Escape o con «Cancelar». Las pantallas siguientes la reutilizan.

Opciones de una tarjeta de Reparaciones o Glass, en este orden y con la misma regla que el menú de clic derecho de hoy:

| Opción | Cuándo sale |
|---|---|
| Copiar IMEI | Siempre |
| Marcar por cerrar / Quitar por cerrar | Misma condición que hoy: pestaña Reparaciones y `tipoDe(idRep) === 'REPARACION'` |
| La opción de entrega del glass (`opcionMenuEntrega`) | Cuando hoy sale en el menú |
| Marcar que llegó | `mostrarMarcarLlegada` |
| Deshacer la llegada (`opcionDeshacerLlegada`) | Cuando hoy sale en el menú |
| Borrar asignación | Solo supertécnico (`LOGISTICA`), en rojo; pide la misma confirmación de hoy |

Para que el menú del escritorio y la hoja del móvil no se separen nunca, las opciones salen de **una función común nueva**,
`opcionesPendiente(rep, glass, idTec)`, que usan los dos: `MenuPendiente` (clic derecho, escritorio) y la hoja (móvil). «Copiar
IMEI» y «Borrar» son propias de la hoja (en el escritorio están en «Copiar celda» y en la papelera).

### Pulidos

- Cada tarjeta (`TarjetaPulido`): tipo, Id, fecha, IMEI grande, modelo, «Asignó», cliente y comentario, como las demás, sin
  estados ni «Añadir». A la derecha, una **casilla**: tocar la tarjeta la marca y la desmarca (la tarjeta marcada se ve en azul
  claro). Un **«⋯»** con «Copiar IMEI» y, para el supertécnico, «Borrar asignación».
- Barra fija abajo: **«Completar seleccionados (n)»**, desactivada con 0 o mientras se guarda, con la misma confirmación de hoy. Con el panel de carga abierto (supertécnico), el panel queda encima de la barra: se minimiza.
- «Seleccionar todo» junto a los filtros.

### Lo que no cambia

- El escritorio entero (tabla, menú de clic derecho, papelera, CSV, selección de fila).
- El formulario de reparación: «Añadir reparación» abre el mismo de hoy (en el móvil, a pantalla completa y desplazándose de lado
  hasta su versión).
- La exportación a CSV, los contadores de las pestañas, los sondeos y los datos: solo cambia cómo se pinta.

## Pruebas

- **Unitarias (Vitest):** `opcionesPendiente` (cada opción en su caso: reparación normal, chasis, glass con y sin entrega, llegada,
  supertécnico); `TarjetaPendiente` y `TarjetaPulido` (lo que enseñan, el borde, el botón según `ocultarAnadirGlass`);
  `HojaAcciones` (abre, elige, cierra); `useEsMovil` (con `matchMedia` falso y sin él); `PendientesPage` y
  `PulidosPendientesPage` con `useEsMovil` a `true` (pinta tarjetas y no la tabla; las acciones llaman a lo mismo que el menú).
  Las pruebas de escritorio de hoy, **sin cambios**.
- **Móvil (Playwright, `tests/local/movil-pendientes.spec.ts`, 390×844):** con la API falsa y **pendientes inventados** (una opción
  nueva de `prepararApiFalsa` para servir filas de asignaciones de reparación, glass y pulidos con una sesión de técnico con
  `idTec`): se ven tarjetas y no la tabla; «Añadir reparación» abre el formulario; «⋯» abre la hoja con sus opciones; «Marcar por
  cerrar» manda la petición; en Pulidos, marcar dos y «Completar seleccionados (2)» pide confirmación; la página no se desborda.
- **Escritorio (prueba visual):** antes de tocar nada, **nueva referencia desde la `v1.6.0`**, añadiendo a
  `escritorio-intacto.spec.ts` las tres pestañas de Pendientes **con filas inventadas** (sesión de técnico con `idTec`). Así la
  prueba tiene por fin pantallas con tabla llena (el hueco apuntado en la 1.6.0). La rama tiene que dar 0 píxeles de diferencia.

## En el móvil

Esta versión es justo eso: la regla 3 (cada cambio pensado también para el móvil) se cumple con el diseño de arriba.

## Proceso

1. Prototipo aprobado (15/12), copiado en `assets/`.
2. Plan; rama `dev_movil_pendientes`; referencia visual desde `v1.6.0` antes de tocar la web.
3. `npm run check`, pruebas del móvil y prueba visual de escritorio a 0 píxeles.
4. Preproducción con turno en `Apuntes/versiones.md` y prueba con un móvil de verdad (un técnico con pendientes reales).
5. Producción; sube el número de la web a 1.9.0 (o el siguiente libre si cambia el orden).
