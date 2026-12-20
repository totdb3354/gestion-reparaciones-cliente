# Móvil, fase 1: Stock de teléfonos (y el detalle del IMEI) en el móvil

Fecha: 17/12/2026 · Versión: **1.16.0** (decidida al final como 1.15.0; renumerada el 19/12, cuando la 1.13.0 fue el color de la cuenta y el formulario pasó a 1.14.0) ·
Ramas: `dev_movil_stock` en la web (sale de `dev_movil_formulario`, la 1.12.0); `docs_movil_stock` en la raíz (sale de
`docs_movil_formulario`). Decidido el 17/12: **las tres vistas**, **Móviles por pasos**, **todo en tarjetas** (con las descargas)
y **el detalle del IMEI** dentro. Prototipo aprobado:
[assets/2026-12-17-movil-stock-telefonos-prototipo.html](assets/2026-12-17-movil-stock-telefonos-prototipo.html).
Base: [2026-12-14-movil-fase0-design.md](2026-12-14-movil-fase0-design.md) (1.6.0),
[2026-12-15-movil-pendientes-design.md](2026-12-15-movil-pendientes-design.md) (1.9.0, `useEsMovil`, `HojaAcciones`) y
[2026-12-15-movil-formulario-design.md](2026-12-15-movil-formulario-design.md) (1.12.0, `ComboNavy grande`).

## Por qué

Tercera pantalla de la fase 1 del móvil (orden: Pendientes → formulario → **Stock de teléfonos** → Pedidos → Asignaciones). Hoy
Stock de teléfonos ocupa la ventana con una columna de 270 px, una tabla color × grado y una tabla de móviles de 9 columnas: en
un móvil no se puede usar. Se quiere poder **consultar el stock, abrir un IMEI y hacer lo de NSYS** desde el móvil.

## Opciones que se miraron

| Pregunta | Opciones | Decisión |
|---|---|---|
| Qué se adapta | Solo consultar (Móviles) · las tres vistas · solo el buscador | **Las tres vistas** (Imad) |
| Cómo se llega a los móviles de un modelo | **Por pasos** (lista de modelos → pantalla del modelo) · todo en una página con un desplegable de modelo | **Por pasos**: se ve la lista con capacidades y reparto, como la columna lateral |
| Por pasar a NSYS y Qué revisar | **Todo, en tarjetas** (con descargas) · todo menos descargas · solo mirar | **Todo, en tarjetas**: el Excel va a Descargas del móvil |
| El detalle del IMEI (adonde lleva casi todo) | **Sí, solo el detalle** · como hoy | **Sí, solo el detalle**; la lista de Reparaciones › IMEIs va en otra versión |

## Cómo se elige la vista

- `useEsMovil()` (1.9.0). Por debajo de 768 px cada parte pinta **su vista del móvil**; por encima, la de siempre. Se pinta una de
  las dos, no las dos: el escritorio no tiene ni un elemento de más.
- **No cambia la lógica.** Los datos (`useStockTelefonos`, `usePorPasarTarjetas`, `listaRevisar`/`listaSubir`), los cálculos
  (`modelosLista`, `pestanasCapacidad`, `pestanasSim`, `pasa`, `ordenarTabla`, `pendientes`…), las mutaciones (Hecho, Deshacer,
  Ignorar, Descartar, Revisado, descargas) y el estado de la página (`estadoStockTelefonos`) son los mismos. La vista del móvil
  recibe lo mismo que la tabla y llama a lo mismo.
- El estado vive en el store de la página (como hoy): volver del detalle de un IMEI deja el móvil **en el mismo paso, modelo,
  pestañas y filtros**. Lo único nuevo en el store es el paso de «Móviles» en el móvil (`pasoMovil: 'modelos' | 'modelo'`), que el
  escritorio no lee.
- Al girar el móvil o cambiar el ancho, la vista cambia sola sin perder nada.

## Qué se ve en el móvil

La página no ocupa la ventana fija (`h-[calc(100vh-…)]`) en el móvil: se desplaza entera, con `p-3` en vez de `p-10`, y **nada se
sale de lado**.

### Cabecera común

- «Stock de teléfonos», la píldora «N móviles en stock» y la de NSYS, en las líneas que hagan falta.
- Las tres vistas en un selector **a todo el ancho**, tres botones iguales de 44 px con su número debajo («(14)», «(9)»).
- La banda de NSYS (`BandaNsys`) como hoy.
- El buscador de IMEI **a todo el ancho**, letra de **16 px**, y «Pegar varios» al lado (abre `ComprobarImeis`, a pantalla
  completa desde la 1.6.0). En «Qué revisar» la misma caja busca también palabras, como hoy.
- Los dos interruptores («Ver también lo que no cuenta como stock» y «Ver reservados (n)») en una caja, uno por línea, 44 px de
  alto cada uno. Solo en el paso **Modelos**; dentro de un modelo van al principio de la hoja «Filtros» (sección «Mostrar»), para
  que la tabla y los móviles se vean antes.

### Móviles · paso 1: Modelos

- El buscador de modelo o SKU (`BuscadorModelo`) a todo el ancho, letra de 16 px.
- `ListaModelos` a todo el ancho, con `max-md:`: cada modelo con su nombre, «+N res.», el total, sus capacidades como botones de al
  menos 44 × 36 px y la barra de reparto listos / taller / revisión debajo, con su leyenda.
- Tocar el modelo abre «Todas»; tocar una capacidad abre esa pestaña. Las dos cosas llaman a `abrirModelo` de hoy y además pasan a
  `pasoMovil: 'modelo'`.

### Móviles · paso 2: un modelo

- «← Modelos» (44 px; vuelve a `pasoMovil: 'modelos'` sin tocar lo elegido), el nombre del modelo y «N móviles».
- Las pestañas de capacidad (`PestanasCapacidad`) y el selector de SIM (`SelectorSim`) en filas que **se deslizan de lado**, con
  botones de 40-44 px.
- La pastilla del SKU (si se llegó por un SKU) y «Quitar filtros (n)».
- La tabla color × grado (`MatrizColorGrado`) dentro de una caja que se desliza de lado, con la **columna del color fija** y
  casillas de **44 × 44 px**. Tocar una casilla, un color o un grado hace lo mismo que un clic hoy (`pulsarCasilla`,
  `pulsarColor`, `pulsarGrado`: solo esa casilla; volver a tocarla lo quita). En el móvil no hay Ctrl: para juntar varios colores o
  grados están los chips de la hoja «Filtros».
- «Filtros (n)» abre una **hoja desde abajo** con: «Mostrar» (los dos interruptores), Color, Grado, Batería, Ubicación y Técnico
  como chips tocables con su número (las mismas opciones y cuentas que `FiltrosMoviles`), «Ordenar por» (el orden de siempre, Días,
  IMEI, Ubicación, sobre `ordenMoviles`) y al pie «Quitar filtros» y «Ver N móviles» (cierra).
- Los móviles en **tarjetas** (`TarjetaMovil`, nuevo), en el orden de la tabla: el IMEI grande en monoespaciada con la capacidad
  (si la pestaña es «Todas»), color, la píldora del grado (`PildoraGrado`), la ubicación, el SKU, «Quién lo tiene» (`CeldaQuien`) y
  los días. Borde azul y «Reservado» los reservados; en gris lo que no cuenta, como la fila. Tocar la tarjeta abre el IMEI.
- El pie de siempre (`PIE`) debajo.

### Por pasar a NSYS

- Las cinco tarjetas (`TarjetasNsys`) en una fila que **se desliza de lado**, cada una de ~150 px con su número y su botón (los de
  hoy: «⬇ Descargar plantilla (n)», «⬇ Descargar cajas (n)», «Copiar lista (n)», «Ver»), botones de al menos 36 px dentro de la
  tarjeta, que se toca entera.
- La ayuda y las pastillas de aviso, partidas en líneas.
- Cada lista pasa a **tarjetas**, una por fila, con lo mismo que las columnas de hoy: el IMEI (tocable, abre el detalle) con su
  línea ámbar de vuelta; debajo cada dato con su nombre de columna («Modelo: …», «Color: Azul → Medianoche», «En NSYS hoy: …»,
  «Caja: …», «Poner en NSYS: …», «Por qué: …», «Desde: …»); y abajo los botones de hoy (`CeldaHecho`: «✓ Hecho», «Deshacer»,
  «Ignorar», «Descartar…»; en «Revisar a mano» «✓ Revisado» y «Corregir…»; en «Fuera de su caja» «Copiar IMEIs (n)» por caja) a
  **44 px**. Las marcadas, en gris como hoy.
- «✓ Marcar todo (n)» encima de la lista, a todo el ancho.
- «Descartados (n)» e «Ignorados (n)» plegables como hoy, con sus filas también en tarjetas.
- Para no repetir las columnas, cada lista da sus celdas **una vez** (nombre de la columna + contenido) y la tabla y la tarjeta las
  pintan (`<td>` en la tabla, «nombre: contenido» en la tarjeta). El HTML de la tabla de escritorio queda igual.
- Las descargas usan `elegirDestino` de hoy: sin «Guardar como» en el móvil, es la **descarga clásica** (el Excel va a Descargas o
  a Archivos). Se comprueba en un iPhone en preprod.

### Qué revisar

- Las dos tarjetas («Revisar sin grado», «Subir B a A») una al lado de la otra, a medio ancho.
- La ayuda, «⬇ Descargar Excel (n)» y «Ordenar: …» (un desplegable con las columnas que hoy ordenan, sobre el mismo
  `queRevisar.orden`), a todo el ancho.
- Cada grupo (modelo-color de hoy) en una **tarjeta** con su descripción, su línea de datos (caja, días…) y su número. Tocarla la
  elige (lo mismo que hoy) y **abre debajo sus móviles** (lo que hoy sale en el panel de la derecha, `Panel`), cada uno una línea de
  44 px que abre el IMEI. Volver a tocar la elegida la cierra en el móvil.
- El aviso para lectores de pantalla (`anuncio-panel`) y el pie, como hoy.

### Detalle del IMEI (`/reparaciones/imeis/:imei`)

Solo el detalle; la lista de Reparaciones › IMEIs sigue sin adaptar.

- «← Volver» (44 px, al mismo sitio que hoy: el stock o la lista de IMEIs) y «N trabajos». El título «Agrupado por IMEI» no sale en
  el móvil.
- La ficha de NSYS (`FichaMovil`) en columna: el IMEI grande; modelo y color; grado, batería y SKU; ubicación, revisión, estado,
  lote y días; «Por pasar a NSYS: …» si toca. «Corregir color, grado o batería…» y «Ver rastro (n)» **a todo el ancho**, 44 px. El
  rastro (`PanelRastro`) ya va a pantalla completa en el móvil.
- Los filtros del detalle (`BarraFiltrosImeis modo="detalle"`) apilados a todo el ancho.
- Los trabajos en **tarjetas** (`TarjetaTrabajo`, nueva) con el borde de 8 px de incidencia como la fila: tipo (`BadgeTipo`), Id y
  fechas; componentes; reparador y quién asignó; cliente; estado e incidencia; observaciones completas; «Anterior: R…» tocable (lleva
  a esa tarjeta, como hoy `onIrA`). Los ajenos al filtro de técnico, atenuados como hoy.
- En cada tarjeta, «⋯» (44 px) abre una **hoja desde abajo** (`HojaAcciones` de la 1.9.0) con las **mismas opciones que el clic
  derecho** de hoy (`MenuHistorial`): Editar (si se puede), Borrar, Corregir cliente (si toca), Añadir incidencia / Cancelar
  incidencia (si toca) y «Copiar Id» (en el móvil no hay celda: se copia el Id). Las opciones salen de **una lista común** que
  usan el menú y la hoja (como `opcionesPendiente` en la 1.9.0); el menú de escritorio no cambia.
- «Editar» abre el formulario, adaptado al móvil desde la 1.12.0. Las ventanas de borrar, incidencia y corregir cliente son las de
  hoy, a pantalla completa desde la 1.6.0.

### Letra y toques

- Campos de texto a **16 px** en el móvil (buscador de IMEI, de modelo, de «Qué revisar», campos de las ventanas de descartar).
- Todos los botones del móvil, al menos **44 px** de alto (los de dentro de las tarjetas de arriba de «Por pasar», 36 px: la
  tarjeta entera se toca).

## Lo que no cambia

- El escritorio entero de Stock de teléfonos y del detalle del IMEI: columna, tablas, anchos, menús, ventanas.
- Los datos, el servidor, las rutas, las mutaciones y sus avisos, los Excel que se descargan y lo que se copia.
- La lista de Reparaciones › IMEIs (otra versión).

## Pruebas

- **Unitarias (Vitest):**
  - `TarjetaMovil`: los datos de la fila, reservado y lo que no cuenta; tocar abre el IMEI.
  - `StockTelefonosPage` con `simularMovil()`: pinta el paso Modelos (no la tabla); tocar un modelo o una capacidad pasa al paso 2
    con lo mismo que `abrirModelo`; «← Modelos» vuelve sin perder lo elegido; la hoja «Filtros» cambia los mismos filtros que
    `FiltrosMoviles`; una casilla de la matriz filtra; las tarjetas salen en el orden de la tabla.
  - Por pasar: cada lista en tarjetas con los mismos datos y botones (Hecho, Deshacer, Ignorar, Descartar, Revisado, Copiar IMEIs)
    que llaman a lo mismo que la tabla; las celdas comunes dan el mismo HTML en la tabla (las pruebas de hoy, sin cambios).
  - Qué revisar: los grupos en tarjetas; tocar elige y abre sus móviles; volver a tocar cierra; «Ordenar» usa el mismo orden.
  - Detalle del IMEI: ficha en columna, trabajos en tarjetas, «⋯» abre la hoja con las mismas opciones que `MenuHistorial` para
    cada caso (editable, incidencia abierta, cliente corregible); la lista común da las mismas opciones al menú de escritorio.
  - Las pruebas de escritorio de hoy, **sin cambios**.
- **Móvil (Playwright, `tests/local/movil-stock.spec.ts`, 390×844, API falsa):** `apiFalsa.ts` sirve un stock (dos modelos, varias
  capacidades, colores y grados, un reservado, uno que no cuenta), las tarjetas de «Por pasar» con filas en cada lista, y el
  detalle de un IMEI con trabajos. Modelos → modelo → hoja «Filtros» → tarjeta → detalle → «← Volver» vuelve al mismo modelo;
  «Por pasar»: «✓ Hecho» manda la petición; «Qué revisar»: abrir un grupo; detalle: «⋯» abre la hoja; **nada se desborda** en
  ninguna; buscadores a 16 px; botones de 44 px.
- **Escritorio (prueba visual):** antes de tocar nada, **referencia nueva desde la rama de la 1.12.0** (`c3c934d`, o desde `main`
  si la 1.12.0 ya está), añadiendo a `escritorio-intacto.spec.ts` Stock de teléfonos con datos en las tres vistas (Móviles con un
  modelo y filtros, «Por pasar» con la lista de color, «Qué revisar» con un grupo elegido) y el detalle de un IMEI con ficha y
  trabajos, a los tres anchos. La rama tiene que dar 0 píxeles de diferencia.

## En el móvil

Esta versión es justo eso: la regla 3 se cumple con el diseño de arriba.

## Proceso

1. Prototipo aprobado (17/12), copiado en `assets/`.
2. Plan; rama `dev_movil_stock` desde `dev_movil_formulario` (`c3c934d`); si la 1.12.0 llega a `main` antes, se trae `main`.
   Referencia visual nueva antes de tocar la web.
3. `npm run check`, pruebas del móvil y prueba visual de escritorio a 0 píxeles.
4. Preproducción con turno en `Apuntes/versiones.md`: E2E de escritorio de Stock de teléfonos y del detalle del IMEI, y prueba en un
   móvil de verdad (las tres vistas, abrir un IMEI y volver, una descarga a Descargas). Las acciones de «Por pasar» que escriben se
   prueban con datos de prueba creados por la API y borrados al acabar, o se hacen y se deshacen («Hecho» → «Deshacer»).
5. Producción; el número de la web sube al que toque.
