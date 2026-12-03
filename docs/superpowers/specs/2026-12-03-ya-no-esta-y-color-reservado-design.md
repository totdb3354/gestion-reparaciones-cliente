# 1.2.0 — Pedidos sin las filas que ya no están, y el color de RESERVADO según su aviso

Fecha: 03/12/2026 · Ramas: `dev_stock_reservados_de_pedido` (web y raíz; ya lleva el cambio 1.1.1) y la misma en el servidor.
Decidido con Imad el 03/12 tras ver la 1.1.0 en preprod. Sigue a [2026-12-02-reservados-ayudas-design.md](2026-12-02-reservados-ayudas-design.md).

La 1.1.1 (sin publicar) ya hace que en Stock la etiqueta «RESERVADO», la raya azul y «Ver reservados» sean solo para los reservados
que el bot pasó a «Pedidos realizados» (`DE_PEDIDO`). Esta versión la incluye: se publica todo como **1.2.0** (toca el servidor).

## Parte A · Pedidos y Simulador: ocultar lo que ya no está (solo web)

**Qué es «ya no está»** (`yaNoEsta(f)`): estado de pantalla `NO_PENDIENTE`, salvo las del Simulador con IMEI. Es decir:
- Pedidos: «Ya no está en ShippyPro» (todas las `NO_PENDIENTE` de ShippyPro).
- Simulador: «Ya no está en el Simulador» (`NO_PENDIENTE` sin IMEI). Las «IMEI en el Simulador» (con IMEI) **no** se ocultan: son
  líneas terminadas bien.
- Nada más: canceladas, enviadas, histórico, etc. se ven como hoy.

**Comportamiento:**
- Interruptor **«Ver las que ya no están (N)»** en la barra de filtros de Pedidos (las dos vistas), apagado por defecto. N = cuántas
  «ya no está» hay en lo que se ve (periodo, o los de fuera con «Ver»). Sin ninguna, el interruptor no sale.
- **Apagado:** esas filas no salen en la tabla **ni en ningún contador** (filas, pendientes, sin IMEI, reservadas, sin stock, no
  cuadran, sale hoy, con retraso), ni en los filtros de columna, ni en el CSV.
- **Encendido:** salen y todo se recalcula con ellas.
- **Buscando** (2 o más caracteres en «Buscar en todo el historial»): salen siempre, con el interruptor como esté.
- El interruptor vive en el estado de la página (`verYaNoEsta`), como `verFuera`; «Quitar filtros» no lo toca. Entra en la clave de
  la vista fija (al cambiarlo, la vista se rehace).
- Ayuda de Pedidos: una línea que lo explica.

## Parte B · Stock: el color de RESERVADO según el aviso de la reserva

**Servidor:**
- `ReservaMovil` gana `aviso` (nulo si no hay nada que decir): record nuevo `nsys.AvisoReserva(nivel, motivo, sim, na, ms, dato)`,
  los mismos datos que la celda de Pedidos (`FilaVista.nivel/motivo` y `DetalleAviso` sin `trabajos`: los trabajos ya van en
  `MovilStock.trabajos`).
- Se calcula con el mismo código que Pedidos: `ReservasParaStock` toma las filas vivas sin IMEI y con reserva y pide sus vistas a
  `VistaFilas` (método nuevo `vistasDe(List<FilaPedido>)`, que hoy es el privado `vistas`). Una sola carga de NSYS por petición.
- `aviso` es nulo si la vista no trae nivel; si trae `OK` sin motivo y sin sim/na/ms, también nulo (azul).

**Web** (solo para los reservados `DE_PEDIDO`, como manda la 1.1.1):
- El tono de la etiqueta es el más fuerte de las piezas del aviso (las de `partesAviso` de Pedidos, con `trabajos` del móvil):
  **rojo** (otro móvil o no se vende), **naranja** (no cuadra y lo arregla el taller; también la SIM), **ámbar** (N/A, MS, técnico);
  sin piezas, **azul** como hoy. Mismos colores de texto y fondo suave que la celda de Pedidos (`TONO_PARTE`/`FONDO`).
- `title`: el de hoy y, debajo, las frases de `lineasAviso` («grado n/a: NSYS no le da grado», …).
- Para reutilizar `partesAviso`, `lineasAviso`, `textoMotivo`, `textoMotivoCorto` y `esRoja`, pasan a aceptar solo lo que usan:
  `Pick<FilaVista, 'nivel' | 'motivo' | 'detalle' | 'skuMovil'>` (una `FilaVista` sigue valiendo).

## Para después (cada uno con su spec)

- Simulador: líneas tachadas cuando el cliente B2B edita su pedido y quita una línea (revisar el cambio nuevo).
- «Qué revisar»: lista de los n/a en stock para revisarlos.

## Pruebas

- Web Pedidos: `filas.test.ts` (`yaNoEsta`: ShippyPro NO_PENDIENTE sí; Simulador sin IMEI sí, con IMEI no; pendiente/enviada/cancelada
  no); `PedidosPage` (apagado: no salen ni cuentan; encendido: salen y cuentan; buscando: salen; sin ninguna, no hay interruptor);
  vista Simulador igual.
- Servidor: `ReservasParaStockTest` (la reserva trae el aviso de su fila: n/a → `na`; sin aviso → nulo);
  `StockTelefonosControllerTest` (el JSON trae `reserva.aviso`); `mvn test` completo (contrato).
- Web Stock: `columnas.test.tsx` (tono ámbar con na, naranja con MAL de taller, rojo con motivo rojo, azul sin aviso; el title lleva
  las frases).
- Preprod: guion con fila de prueba (como la 1.1.0) y Playwright.

## Versión

**1.2.0** (servidor y web). CHANGELOG: la entrada 1.1.1 (sin publicar) se funde en la 1.2.0.
