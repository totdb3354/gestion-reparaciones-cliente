# Móvil, fase 1: Pedidos de teléfonos en el móvil

Fecha: 19/12/2026 · Versión: **sin número** (se decide al final, como las anteriores; reserva en `Apuntes/versiones.md`) ·
Ramas: `dev_movil_pedidos` en la web (sale de `dev_movil_stock`, la 1.15.0, que lleva dentro la 1.13.0); `docs_movil_pedidos` en
la raíz (sale de `docs_movil_stock`).

Antes: [2026-12-14-movil-fase0-design.md](2026-12-14-movil-fase0-design.md) (1.6.0, base común),
[2026-12-15-movil-pendientes-design.md](2026-12-15-movil-pendientes-design.md) (1.9.0),
[2026-12-15-movil-formulario-design.md](2026-12-15-movil-formulario-design.md) (1.13.0) y
[2026-12-17-movil-stock-telefonos-design.md](2026-12-17-movil-stock-telefonos-design.md) (1.15.0, hoja «Filtros»).

## Por qué

Pedidos (`/telefonos/pedidos`) es la cuarta pantalla de la fase 1. Hoy en el móvil se desplaza de lado: la tabla tiene
`min-w-[925px]`, los filtros están en las cabeceras, el panel «Detalle del pedido» va a la derecha y la celda del IMEI está
pensada para la pistola. Se quiere poder hacer **todo** lo de la pantalla desde el móvil, también poner el IMEI.

## Decisiones (Imad, 18-19/12)

| Pregunta | Elegido | Descartado |
|---|---|---|
| Qué se hace en el móvil | **Todo** lo del ordenador, también poner el IMEI | Solo mirar y marcar |
| Cámara para leer el código | **No en esta versión** (19/12). Se estudió `barcode-detector` (lector nativo en Android, ZXing en WebAssembly en el iPhone, servido desde nuestro nginx); queda para otra versión si se pide | Leer con la cámara ahora |
| Por dónde se empieza | **Primero la fila**: buscar o filtrar, tocar la tarjeta, poner el IMEI | Leer primero y que la web busque la fila (regla nueva) |
| Cómo se ve la lista | **Una tarjeta por fila**, en el orden de la tabla | Agrupada por pedido |
| Prototipo | **Sin prototipo** (Imad: «podemos seguir más rápido») | — |

## Cómo se elige la vista

Igual que en las pantallas ya adaptadas: `useEsMovil()` (< 768 px). `PedidosPage` pinta **o** la vista del móvil **o** lo de hoy
(barra, `TablaFilas` y `PanelFila` a la derecha), nunca las dos. En el ordenador no cambia nada.

Los datos y el estado son los mismos: `useFilas`, `useLineasSimulador`, `estadoPedidos` y toda la cuenta que hoy hace
`PedidosPage` (periodo, búsqueda, separar por periodo, «ya no está», vista fija, contadores, orden SKU). Esa cuenta se queda en
`PedidosPage` (o en un hook suyo) y se pasa ya hecha a las dos vistas: la vista del móvil no repite ninguna regla.

## Qué se ve en el móvil

### Cabecera

Fija arriba al bajar (`sticky`):
- «Pedidos» y, a la derecha, **«Filtros (n)»** (n = filtros puestos; abre la hoja).
- El buscador «Buscar en todo el historial…» a todo el ancho, **16 px**, la misma búsqueda (mínimo 2 caracteres, espera de 300 ms).
- Los **contadores** (filas, pendientes, sin IMEI, reservadas, sin stock, salen hoy, con retraso, no cuadran) en una fila que se
  desliza de lado, cada uno de **44 px** de alto; al tocarlo, lo mismo que en el ordenador (`filtrosDeContador` + rehacer la vista
  fija).
- Debajo, en líneas que se parten: las **etiquetas de los filtros puestos** con su ✕ (las mismas de `etiquetasDe`, con «Pendientes
  fuera del periodo»), el aviso «Pendientes fuera del periodo · Ver», «Hay más de 500 resultados…», «Buscando…» y el **aviso del
  IMEI** (`avisoImei`) con su ✕, a todo el ancho y sin recortar el texto.
- La ayuda (`AyudaPedidos`), `DescargarBuscar`, `PildoraAsociacion` y `PildoraFuentes` en una fila bajo el título, que se parte si
  no cabe. El aviso «Tabla grande… Control+F» no sale en el móvil.

### Hoja «Filtros»

Desde abajo, como la de Stock (`HojaFiltros` de la 1.15.0 si encaja; si no, una igual). Todo lo que en el ordenador está en la
barra y en las cabeceras:
- **Periodo** (`FiltroFechas`, con el rango de fechas a 16 px).
- **Vista** Pedidos / Simulador (solo si sale el selector, `verSelector`).
- **Plataforma**, **SKU** (lista con buscador), **Enviado** (con sus recuentos) y el **IMEI** (sin IMEI, no cuadran, marcas, sin
  asociar). Las opciones son las mismas que las de los filtros de las cabeceras (mismos datos y textos).
- **Orden del SKU** (el de la cabecera: por fecha, modelo antiguo → nuevo, nuevo → antiguo).
- **«Ver las que ya no están (n)»** (interruptor de 44 px), si hoy sale.
- Abajo, fijos: «Quitar filtros» y **«Ver n filas»** (cierra la hoja).

Los filtros se aplican al tocarlos (como en el ordenador). Lo puesto en el móvil se ve puesto en el ordenador y al revés
(`estadoPedidos`).

### Tarjetas

Una por fila de `vistas` (las filas ya filtradas y ordenadas), en el mismo orden, como `article` con nombre accesible
«Pedido <número> <n/m>»:
- Arriba: **número de pedido** con su «n/m» (`numeros`), la plataforma (tienda) y la fecha; a la derecha, la **etiqueta de
  Enviado** con su color (`EtiquetaEstado`: pendiente, sale hoy, con retraso, enviado…).
- En medio: el **SKU** (monoespaciada).
- Abajo: el **IMEI** como en la celda (`ContenidoImei`: IMEI, reservado tenue, aviso por partes con sus colores, «validado», caja),
  o **«Sin IMEI»** destacado si la fila es editable y no lo tiene. Si la celda estaría en rojo (fallo al guardar o lectura no válida),
  la tarjeta lo dice igual.
- La marca de la fila («En espera de stock», «Falta por enviar») con su color.
- Fondo por estado: el mismo tono que la fila en la tabla (`tonoFila`, `FONDO`).
- Toda la tarjeta es un botón (≥ 44 px) que abre el detalle de esa fila.

Mensajes sin filas: los mismos textos que hoy («No hay pedidos en este periodo.», «Ningún pedido coincide con la búsqueda.», «Ningún
pedido cumple los filtros…», etc.).

**Muchas filas:** por encima de **200 tarjetas** (`UMBRAL_TARJETAS`; una tarjeta pesa más que una fila de la tabla, cuyo umbral es
5.000) se pintan solo las visibles, con `@tanstack/react-virtual` (ya está en el proyecto) sobre el desplazamiento de la lista. El
alto de cada tarjeta se mide (no es fijo).

**Dónde empieza:** como la tabla, **al final** (lo más reciente). Al volver del detalle, en la tarjeta de «la fila en la que estás»
(`filaAqui`).

### Detalle de la fila

Al tocar una tarjeta: `filaAqui = idFila` y la URL pasa a **`?fila=<idFila>`** (una entrada de historial: el gesto de atrás del móvil
vuelve a la lista). Con `?fila=` la vista del móvil pinta el **detalle a pantalla completa** en lugar de la lista (filtros, búsqueda y
periodo siguen en `estadoPedidos`: al volver está igual). `filaElegida` (el panel del escritorio) no se toca. Arriba, fijo:
**«← Pedidos»**, el número de pedido y su «n/m». Al volver, la lista se coloca en la tarjeta de `filaAqui`.

De arriba abajo:

1. **El IMEI** (lo que más se hace):
   - Fila **editable**: el campo `CampoImeiMovil` (ver «El IMEI en el móvil»).
   - Fila del **Simulador** o histórica: el IMEI (o el reservado tenue) como texto, como en la celda. Sin campo.
   - Con IMEI: además, como en el panel, «Es», la caja, el aviso y «SKU validado» con quién y cuándo, y «Validar SKU»
     (`BotonValidarSku`).
2. **El pedido**: los mismos datos que el panel (`PanelFila`): pedido, estado, tienda, plataforma, SKU, fechas, etiqueta generada,
   enviado, transportista y seguimiento.
3. **Los botones del panel**, los mismos componentes: «Falta por enviar» / «Ya ha salido» (`MarcaFalta`), «Cancelar móvil» /
   «Quitar cancelación», la marca (`SeccionMarca`, `EditorMarca`, con la nota a 16 px) y «Previsualizar etiqueta». En el móvil, de
   **44 px** de alto (clases `max-md:`).
4. **El historial** de la fila, al final (sin el alto máximo de 40vh: la página ya desplaza).

Si la fila deja de estar entre las recibidas, se vuelve a la lista (como el panel hoy). «Siguiente sin IMEI →» sustituye la entrada
del historial (atrás vuelve a la lista, no a la fila anterior).

`PanelFila` se parte en piezas (cabecera, «El pedido», botones, «El móvil», historial) que usan el panel del ordenador y el detalle
del móvil. El panel del ordenador sigue pintando lo mismo, en el mismo orden y con las mismas clases.

### El IMEI en el móvil

**Mismas reglas que la celda del ordenador**, con la misma lógica. La de `CampoImei` (guardar con clave de idempotencia, reintento
con la misma clave, 409 por IMEI duplicado en rojo con su texto, 409 por cambio de otra persona con aviso, fallo de red en rojo,
lectura no válida por Luhn o por más de 15 cifras, «Guardar igual», quitar con el campo vacío, espera `QUIETO_MS` con 15 cifras,
sustituir una lectura no válida con `SUSTITUIR_MS`, recomendados) se saca a un hook **`useCampoImei`** que usan `CampoImei` (la
celda, que sigue igual por fuera) y `CampoImeiMovil`. Una regla nueva vale para los dos.

`CampoImeiMovil`:
- El campo: **16 px**, `inputMode="numeric"`, contador «n/15», a todo el ancho, 44 px de alto. Con 15 cifras se comprueba solo tras
  `QUIETO_MS`, como en el ordenador (así sirve una pistola Bluetooth emparejada con el móvil); además, botón **«Guardar»** (el Enter
  de la celda). Vacío y «Guardar» con IMEI puesto: lo quita (como el Enter con el campo vacío).
- **Recomendados**: debajo del campo, botón «Recomendados ▾» (44 px) que despliega la lista **dentro de la página** (no flotante), con
  lo mismo que `ListaRecomendados`: el reservado para este pedido el primero, la caja, el IMEI, «es …» en nivel 3 y el nivel con su
  color; cada uno en su línea de ≥ 44 px, en una o dos líneas de texto. **Tocar uno lo guarda** (como en el ordenador).
- Lectura no válida: el campo en rojo con el texto largo debajo (no en `title`) y, si es por Luhn, «Guardar igual».
- Fallo al guardar: rojo con el texto debajo; «Guardar» reintenta con la misma clave.
- Sustituir un IMEI puesto: como en el ordenador, sin confirmación (se escribe o se elige otro y se guarda).
- Guardando: «guardando…» y el campo de solo lectura.
- **Al guardar bien**: «✓ Guardado» y el botón **«Siguiente sin IMEI →»**, que abre el detalle de la siguiente fila editable sin IMEI
  de `vistas` después de esta (el mismo criterio que el salto de la celda). Si no queda ninguna: «No quedan filas sin IMEI» y
  «← Pedidos». En el móvil **no** se salta solo a la siguiente (en el ordenador sí, por el ritmo de la pistola).
- Los avisos (`avisoImei`) se ven también en el detalle, encima del campo, con su ✕.

### Letra y toques

Campos de texto a 16 px (buscador, IMEI, nota de la marca, buscador del filtro SKU, fechas del rango); botones y opciones de 44 px
o más; nada se sale de lado (se mide en `main`, como en las otras pruebas del móvil).

## Lo que no cambia

- El ordenador: barra, tabla, celda, panel, modo ventana, Control+F, Escape, «↓ Al final» / «Fila seleccionada», todo igual. Prueba
  visual a 0 píxeles.
- El servidor: nada (solo web).
- Pedidos de **almacén** (`/stock/pedidos`, compras de componentes): no es esta pantalla; sigue como está.

## Fuera de esta versión

- Leer el IMEI con la **cámara** (estudiado el 19/12: `barcode-detector`, franja de lectura, 15 cifras + Luhn + dos lecturas iguales,
  apagar la cámara al cerrar, el lector servido desde nuestro nginx). Si se pide, versión aparte.
- «↓ Al final» y «Fila seleccionada» en el móvil (se vuelve a la tarjeta abierta y se desplaza con el dedo).

## Pruebas

- **Escritorio (prueba visual):** antes de tocar `src/`, referencia nueva desde `dev_movil_stock` (`268ea98`, o el `main` que lo
  lleve) añadiendo a `escritorio-intacto.spec.ts` Pedidos **con datos** (API falsa con pedidos inventados): la tabla con filas de
  varios estados, el panel de una fila abierto y la celda del IMEI abierta con los recomendados. Se pasa al final de cada tarea que
  toque `src/`, a 0 píxeles, a 1280, 1366 y 1920.
- **Hook `useCampoImei`:** las pruebas de hoy de la celda y del panel siguen pasando **sin tocarlas** (`TablaFilas.celda`,
  `TablaFilas.salto`, `TablaFilas.abierta`, `PedidosPanel`, `PedidosValidar`, `PedidosMarcas`, `PedidosCancelar`,
  `PedidosParcial`…), más las suyas.
- **Vitest de la vista del móvil** (`simularMovil()`): solo se pinta la vista del móvil; tarjetas con número, n/m, estado, SKU e
  IMEI; contadores; hoja «Filtros» (periodo, plataforma, SKU, Enviado, IMEI, orden, «ya no están», quitar); abrir el detalle;
  guardar un IMEI (bien, Luhn mal + «Guardar igual», 409 duplicado, fallo de red y reintento, quitar), elegir un recomendado;
  «Siguiente sin IMEI» (y sin ninguna); botones del panel en el detalle; volver.
- **Playwright local a 390×844** (`tests/local/movil-pedidos.spec.ts`, API falsa con pedidos inventados): nada se sale de lado en la
  lista ni en el detalle; buscador, campo del IMEI y nota a 16 px; contadores, tarjetas y botones ≥ 44 px; con 2.000 filas solo se
  pintan unas pocas tarjetas y se llega a la última; detalle → guardar → «Siguiente sin IMEI» → «← Pedidos» vuelve a la misma
  tarjeta.
- **Preprod:** E2E de Pedidos en el ordenador (`pedidos*.spec.ts`); P3 en un móvil real con un pedido de prueba creado por la API:
  poner un IMEI a mano, elegir el reservado o un recomendado, sustituirlo, quitarlo, marca con nota, «Falta por enviar», cancelar y
  quitar la cancelación, validar SKU; luego se limpia todo.

## En el móvil

Lo de esta spec: lista en tarjetas con contadores y hoja «Filtros», detalle de la fila a pantalla completa con el IMEI (campo,
recomendados, «Siguiente sin IMEI») y todos los botones del panel. En el ordenador no cambia nada.

## Proceso

1. Spec (este documento), sin prototipo.
2. Plan; rama `dev_movil_pedidos` desde `dev_movil_stock` (`268ea98`); si la 1.13.0 / 1.15.0 u otra cosa llegan a `main` antes, se
   trae `main`.
3. Ejecución con subagentes, revisión por tarea y final.
4. Número al final (hoy el siguiente libre sería 1.16.0; «Color de la cuenta» también puede pedirlo), preprod y producción con OK.
