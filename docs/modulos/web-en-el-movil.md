# La web en el móvil

Desde la **1.6.0** la web se puede usar en el móvil. Se adapta **por fases**: la fase 0 deja la base común (menú, ventanas,
paneles flotantes) y después se adapta una pantalla por versión. En el ordenador no cambia nada.

## Cómo se decide qué se ve

```mermaid
flowchart TD
    A[Ancho de la pantalla] -->|768 px o más| B[Escritorio: columna lateral, ventanas centradas, panel de carga arrastrable]
    A -->|menos de 768 px| C[Móvil]
    C --> D[Barra con ☰ → menú lateral con los grupos de la columna]
    C --> E[Ventanas a pantalla completa, con la ✕ fija arriba a la derecha]
    C --> F[Paneles flotantes al ancho de la pantalla, sin arrastrar]
    C --> G{¿Pantalla adaptada?}
    G -->|sí| H[Su vista del móvil: filtros, tarjetas…]
    G -->|todavía no| I[Se desplaza de lado dentro de la página]
```

## Decisiones

| Decisión | Por qué |
|---|---|
| Frontera en 768 px (`md` de Tailwind) | Los ordenadores del taller, también los de menos resolución, están por encima |
| La vista del móvil depende del **ancho** (< 768 px), no del aparato (decisión del 14/12) | Una ventana de escritorio a media pantalla o con zoom alto también recibe la vista del móvil. «Solo pantalla estrecha y táctil» se ofreció y no se eligió |
| Solo clases `max-md:` y elementos `md:hidden` | El CSS del escritorio no se toca: no puede cambiar |
| Enfoque C: clases para lo común y vistas propias solo para las tablas pesadas | Sin duplicar código salvo donde una tabla no se puede usar en el móvil |
| El menú reutiliza `GrupoLateral` de la columna | Lo que cambie en la columna cambia en el menú |
| En el móvil el panel de carga y su pastilla no se arrastran (y no se guarda posición) | Van fijos abajo a todo el ancho; arrastrar con el dedo estorba. En el móvil quedan por debajo de las ventanas, para no tapar sus botones (en el escritorio, por encima) |
| En el móvil el panel de carga empieza **minimizado** (1.17.1, 21/12) | Abierto tapa media pantalla. Solo cuando el navegador no tiene nada guardado: lo que cada uno elija se respeta. Minimizado y no cerrado: la pastilla sigue enseñando la carga y un toque lo abre |
| Prueba visual de escritorio con 0 píxeles de diferencia, en cada versión | Garantía de que el ordenador no cambia; las capturas, fuera del repo |
| Asignaciones: el técnico **a la vista** en la tarjeta (un toque abre la hoja de técnicos) y el tipo dentro del «⋯» (21/12) | Reasignar es lo que más se hace en esa pantalla; cambiar el tipo, poco |
| Asignaciones: las escrituras (reasignar, cambiar tipo, urgente, chasis, todas con «Deshacer») en hooks comunes que usan la tabla y las tarjetas | El móvil hace exactamente lo mismo que el escritorio, sin copiar lógica |
| «Asignar trabajos» **por pasos** en el móvil: lista → detalle de un IMEI a pantalla completa → «Asignar →» → el siguiente rojo (21/12) | En una pantalla estrecha no caben la lista y el detalle a la vez. La lógica (el reductor) no cambia: el paso se deduce de su estado |
| En un detalle de «Asignar trabajos», el gesto de atrás vuelve a la lista sin preguntar; en la lista, pregunta «Descartar» como siempre | Atrás en un detalle es «volver», no «salir»; se aprovecha el bloqueo que ya tenía la ventana (`GuardiaAtras`) |

## Regla para cada versión

1. Lo que use los componentes comunes (menú, ventanas) ya sirve en el móvil.
2. Pantallas no adaptadas: no se puede empeorar; nada de anchos fijos nuevos sin su `max-md:`.
3. Pantallas adaptadas y nuevas: cada spec lleva su línea «En el móvil: …».
4. La prueba visual de escritorio se pasa en cada versión.

## Pantallas adaptadas

| Pantalla | Versión |
|---|---|
| Pendientes de los técnicos (Reparaciones, Glass, Pulidos): tarjetas, hoja «⋯» (`HojaAcciones`), barra de Pulidos | 1.9.0 |
| Formulario de reparación (Añadir y Editar): lista de componentes que se abren (`LineaComponente`), cabecera y zona de guardar fijas, opciones de los combos a 44 px | 1.14.0 |
| Stock de teléfonos (Móviles por pasos con la hoja «Filtros», Por pasar a NSYS y Qué revisar en tarjetas) y el detalle del IMEI (ficha en columna, trabajos en tarjetas con «⋯») | 1.16.0 |
| Pedidos de teléfonos: tarjetas, hoja «Filtros», detalle de la fila a pantalla completa con el IMEI (`?fila=`) | 1.17.0 |
| Común: fechas «Desde» / «Hasta» (`RangoFechas`) a 16 px y 44 px en el detalle del IMEI, Historial, Pulidos, Compras y Logs; panel de carga minimizado de entrada | 1.17.1 |
| Estadísticas › Carga por puntos (pestañas en desplegable, tablas con la columna del técnico fija), ventana del reloj ⏱ con el calendario de días que no viene, fila «Ausente» del panel (ver [rendimiento-y-carga.md](rendimiento-y-carga.md)) | 1.18.0 |
| Asignaciones (taller): tarjetas con el técnico a la vista, hoja de técnicos con su % de carga, hoja «⋯», hoja «Filtros»; «Asignar trabajos» por pasos y «Técnicos de glass» a tamaño de dedo. Cierra la fase 1 | 1.19.0 (en producción el 28/12) |
| Asignaciones: la hoja de técnicos pone abajo, tras «No vienen hoy», a los que no vienen hoy (atenuados, «Ausente» en vez del %), como el panel de carga; tocarlos reasigna igual, con «Deshacer» | 1.19.1 (en producción el 28/12) |
| Panel de carga: el reloj de cada fila («Salida de hoy», RENDIMIENTO y ADMIN) a 44 px, y su ventana «Salida de …» a pantalla completa, con los combos y «Solo hoy» / «Hasta el…» a 44 px. La burbuja de la fila es solo del escritorio (ver [rendimiento-y-carga.md](rendimiento-y-carga.md) §2.8 y §2.9) | 1.20.0 (en producción el 28/12) |
| Controles a tamaño de dedo: el desplegable de casillas (`MultiSelect`) y los filtros de Pendientes y Pulidos, y la ✕ de todas las ventanas a 44 px; «Editar descripción de solicitud» y «Cambiar contraseña», con cabecera fija y su propia ✕; la contraseña, a 16 px | 1.20.2 (en producción el 30/12) |
| Progreso del técnico en la cabecera (botón de 44 px entre el logotipo y el usuario, detalle en una hoja desde abajo) (ver [rendimiento-y-carga.md](rendimiento-y-carga.md) §2.10 y §9) | 1.21.0 |
| Formulario de reparación: la barra del técnico en la línea del IMEI, antes de la ✕, sin la racha; el IMEI va entero y la barra cede, hasta dejar solo el porcentaje. El aviso de la celebración sale por encima de «Terminar asignación» | 1.21.0 |

### «Asignar trabajos» por pasos (Asignaciones)

```mermaid
flowchart TD
    L[Lista: escanear o pegar IMEIs] -->|meter un IMEI| D[Detalle del IMEI a pantalla completa]
    L -->|tocar una fila| D
    D -->|«Asignar →» en un rojo| S{¿Queda otro rojo?}
    S -->|sí| D
    S -->|no| L
    D -->|«Guardar cambios» en un verde| L
    D -->|«← Lista» o gesto de atrás| L
    L -->|gesto de atrás| P[Pregunta «Descartar»]
    L -->|«Asignar N»| F[Se crean las asignaciones]
```

Pulido es distinto: escanear **no** abre el detalle (en pulido se escanea de seguido); tocar una fila lo abre y «← Lista»
o el gesto de atrás vuelven a la lista.

## Dónde está

- Menú: `src/app/shell/MenuMovil.tsx` (y `GrupoLateral` en `SubNav.tsx`).
- Ventanas: `src/shared/ui/dialog.tsx` (la ✕ fija arriba a la derecha: `max-md:fixed`, de 44 px desde la
  1.20.2; al abrir queda un zoom de 200 ms, que
  `max-md:zoom-in-100` no llega a anular). El título de una ventana nueva deja hueco a la derecha para ella (`max-md:pr-12`).
  Tres ventanas llevan la suya: `FormularioReparacion`, `DialogoDescripcionSolicitud` y `CambiarPasswordDialog`. `DialogContent`
  es una rejilla y ahí un `sticky` solo se pega dentro de su fila: para fijar una cabecera, `max-md:flex max-md:flex-col`.
- Frontera en JavaScript: `src/shared/lib/movil.ts` (`esMovil()` y, desde la 1.9.0, el hook `useEsMovil()`, que vuelve a
  pintar al girar el móvil: la pantalla pinta la tabla o las tarjetas, nunca las dos).
- Hoja de acciones desde abajo (el «⋯» de las tarjetas): `src/shared/ui/HojaAcciones.tsx` (1.9.0).
- Barras fijas abajo: llevan `data-barra-inferior`; con una en pantalla, la pastilla «Carga» sube encima (`PanelCarga.tsx`).
- API falsa para las pruebas locales: `tests/local/apiFalsa.ts` (con sesión de técnico o supertécnico y pendientes
  inventados en `tests/local/pendientesFalsos.ts`).
- Pruebas: `tests/local/movil-base.spec.ts` y `tests/local/movil-pendientes.spec.ts` (móvil, 390×844; el desborde se mide
  en `main`) y `tests/local/escritorio-intacto.spec.ts` (escritorio: 87 capturas en la 1.17.0, 29 por ancho, y 99 desde la 1.19.0; lo de la
  1.6.0 más las pestañas de Pendientes con filas y Pulidos como supertécnico, el formulario de reparación abierto, Stock de
  teléfonos con datos en sus tres vistas, el detalle de un IMEI y Pedidos de teléfonos con datos). Las capturas de referencia están fuera del
  repo, en la carpeta que indica `ESCRITORIO_REF`.
- Formulario de reparación (1.14.0; se hizo como 1.12.0, se renumeró a 1.13.0 el 17/12 y a 1.14.0 el 19/12, cuando la 1.13.0 fue el color de la cuenta): `VistaMovilFormulario` y `LineaComponente` (`src/modules/taller/formulario/`; el estado de qué líneas están abiertas es `lineasAbiertas` y la marca/clase por estado de la fila, `presentacionFila`, se comparte con la tabla del escritorio); `ComboNavy` con la opción `grande` (en el móvil el botón y las filas de la lista a 44 px); prueba `tests/local/movil-formulario.spec.ts` y, en `escritorio-intacto.spec.ts`, el formulario abierto y con una pieza elegida.
- Stock de teléfonos (1.16.0): `MovilesMovil` (Móviles por pasos: modelos → capacidad, pestañas y tabla color × grado con el
  color fijo a la izquierda), `TarjetaMovil` (un IMEI), `HojaFiltros` (los filtros en una hoja desde abajo) y `TarjetaFila`
  (`Columna<T>`, `TarjetaFila`, `ListaFilas`: las tablas de Por pasar a NSYS y de Qué revisar en tarjetas, a partir de las
  mismas columnas) en `src/modules/telefonos/stock/`; las celdas e interruptores compartidos con el escritorio en
  `CeldasStock.tsx` e `InterruptoresStock.tsx`. Detalle del IMEI: `TrabajosMovil` y `opcionesHistorial` (las opciones del
  «⋯», las mismas que el menú del escritorio) en `src/modules/taller/`. Prueba `tests/local/movil-stock.spec.ts` (datos
  inventados en `tests/local/stockFalso.ts`). Los campos de texto de las ventanas de descartar, «Pegar varios» e incidencia
  van a 16 px en el móvil (si no, el iPhone hace zoom).
- Pedidos de teléfonos (1.17.0): `PedidosMovil` (lista o detalle según `?fila=`; abrir una fila apila una entrada en el
  historial, así el gesto de atrás vuelve a la lista), `ListaPedidosMovil` (tarjetas que empiezan por el final; con más de
  200 filas, `UMBRAL_TARJETAS`, se pintan en ventana con TanStack Virtual), `TarjetaPedido`, `HojaFiltrosPedidos` y
  `DetallePedidoMovil` / `CampoImeiMovil` (el IMEI, «Ahora» y «Reservado», recomendados, «Guardar igual», «Siguiente sin IMEI
  →» y los botones del panel) en `src/modules/telefonos/pedidos/`. La lógica del campo del IMEI se comparte con la celda del
  escritorio en `useCampoImei.ts`; los textos de los fallos de guardado en el móvil, en `textosMovil.ts`. La hoja desde abajo
  común es `src/shared/ui/HojaInferior.tsx` (también la usa la hoja «Filtros» de Stock). Prueba `tests/local/movil-pedidos.spec.ts`
  (datos inventados en `tests/local/pedidosFalsos.ts`).
- Asignaciones: `AsignacionesMovil`, `TarjetaAsignacion`, `HojaTecnicos`, `HojaFiltrosAsignaciones` y `opcionesHoja.ts` (las
  opciones del «⋯», también la pantalla rota de la 1.18.3) en `src/modules/taller/asignaciones/movil/`; las escrituras con
  «Deshacer», comunes con la tabla, en `escriturasConDeshacer.ts`. La etiqueta lila «P.rota …» sale en la tarjeta con los
  demás avisos (`BadgesEstadoPendiente`) y la casilla «Pantalla rota» de los filtros, en la hoja «Filtros». La hoja «Filtros» congela el sondeo de la tabla mientras se ve, como cualquier ventana abierta.
  «Asignar trabajos»: `usePasoMovil`, `PanelRicoMovil` y `PanelPulidoMovil` en `modal/movil/`, y el detalle del pulido
  (`DetallePulido`) compartido con el escritorio. El buscador de cliente (`CampoAutocompletar`) tiene en el móvil filas de
  44 px. Pruebas `tests/local/movil-asignaciones.spec.ts` (datos inventados en `tests/local/asignacionesFalsas.ts`) y, en
  `escritorio-intacto.spec.ts`, la lista de Asignaciones con filas, «Asignar trabajos» (reparación y pulido) y «Técnicos de
  glass»: 99 capturas, 33 por ancho, con las referencias en `capturas-escritorio/v1.18.4` (hechas desde `main` 1.18.4 con los
  `tests/local` de la rama). La de «Asignar trabajos» deja la ventana arriba antes de capturar: el foco vuelve al campo de
  escaneo y, según cuándo llegue, la desplazaba 14 px.
- Progreso del técnico (1.21.0): `ProgresoCabecera` y `DetalleProgreso` en `src/modules/taller/progreso/`. Prueba `tests/local/progreso-visual.spec.ts`: la cabecera sigue midiendo 64 px y nada se
  monta encima de nada a 390 px. En el formulario es `ProgresoFormulario`, dentro de `CabeceraFormulario`; el aviso, `shared/ui/AvisoBreve`,
  cuelga de `body`.
- API falsa: lo del armazón responde datos vacíos válidos y lo de cada pantalla 404; `esperarCarga` acepta los diálogos «Error».
- Specs: `docs/superpowers/specs/2026-12-14-movil-fase0-design.md` (1.6.0),
  `docs/superpowers/specs/2026-12-15-movil-pendientes-design.md` (1.9.0),
  `docs/superpowers/specs/2026-12-15-movil-formulario-design.md` (1.14.0),
  `docs/superpowers/specs/2026-12-17-movil-stock-telefonos-design.md` (1.16.0),
  `docs/superpowers/specs/2026-12-19-movil-pedidos-design.md` (1.17.0),
  `docs/superpowers/specs/2026-12-21-movil-asignaciones-design.md` (1.19.0),
  `docs/superpowers/specs/2026-12-28-movil-hoja-tecnicos-ausentes-design.md` (1.19.1),
  `docs/superpowers/specs/2026-12-28-movil-controles-design.md` (1.20.2) y
  `docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md` (1.21.0).

## Huecos conocidos y pruebas en preproducción

- El móvil girado (844×390) pasa de los 768 px y ve el escritorio: «Cambiar contraseña» sale cortada y la ✕ del formulario se
  va de la pantalla.
- Quedan tres `<select>` nativos en hojas del móvil: «Periodo» y «Ordenar el SKU» en Pedidos y «Ordenar por» en Stock. Miden 44 px.
- Tres ventanas se salen de lado a 390 px desde antes de la 1.20.2: «Nuevo pedido» y «Editar pedido» (componentes) y «Piezas que vende».
- Los campos de la entrada y del cambio obligatorio de contraseña siguen a 13 px: el iPhone hace zoom al enfocarlos.
- A 320 px de ancho, la ✕ roza 2 px en tres ventanas; a 360 px, en ninguna.
- Panel de notificaciones con pestañas de alto fijo: mirarlo apaisado.
- Con un móvil en preproducción: ventana con el panel de carga abierto y minimizado; notificaciones apaisado; rastro del IMEI y
  aviso breve; `FormularioReparacion` desplazado; barra superior con «NSYS sin datos».
- Descargar el Excel de Qué revisar (1.16.0) en un iPhone real.
- Asignaciones: mirar con un móvil real la barra fija de «Asignar N» (que no asome contenido por debajo, también con el
  teclado abierto) y el gesto de atrás en un detalle de «Asignar trabajos» (las pruebas lo cubren, pero el navegador real es
  el que manda). **Límite conocido (aceptado 22/12):** si Asignaciones es la primera página de la pestaña (marcador o icono
  en la pantalla de inicio), atrás sale de la web y se pierden los IMEIs escaneados, como ya pasaba en el escritorio.
- Asignaciones (1.19.1): la hoja de técnicos separa a los que no vienen hoy. Probado en preproducción el 28/12 con un técnico
  marcado como ausente por la API: reasignar a él y deshacer. Si el técnico actual de una tarjeta ya no está activo (asignación
  vieja), la hoja no lo enseña en la lista; ya pasaba en la 1.19.0.
- El buscador de cliente común (`CampoAutocompletar`) también cambia en el móvil en «Nuevo pedido» y en Logs (campo y filas
  a 44 px, letra a 16 px): echarles un vistazo a 390 px.
- Progreso del técnico: a 390 px, quien es técnico y de logística lleva además la campana y puede tener «NSYS sin datos» (que se queda en su
  punto). Con muy poco sitio se oculta la barra y queda el porcentaje. Mirarlo con un móvil real, también dentro del
  formulario de reparación y con un IMEI largo en la línea.
