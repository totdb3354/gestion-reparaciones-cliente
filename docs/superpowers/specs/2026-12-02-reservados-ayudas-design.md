# Reservados: las mismas ayudas que un IMEI picado, «Ver reservados» en Stock y F/FD/RMA sueltan la reserva (1.1.0)

Fecha: 02/12/2026 · Rama: `dev_pedidos_reservados_ayuda` · Prototipo aprobado: [assets/2026-12-02-stock-ver-reservados-prototipo.html](assets/2026-12-02-stock-ver-reservados-prototipo.html)

## Por qué

La reserva de IMEI (0.9.48) aparta un teléfono para cada pedido sin IMEI. Hoy:

1. En **Pedidos**, la celda de una fila reservada solo enseña el IMEI tenue: no dice si es un n/a, si lo tiene un técnico, si es eSIM ni en qué caja está. Con un IMEI picado todo eso sí sale.
2. En **Stock de teléfonos**, un reservado (que el bot ya pasó a «Pedidos realizados» en NSYS) se ve como «NO CUENTA · De pedido», mezclado con los ya picados, y solo con «Ver también lo que no cuenta». Como la mayoría de las veces logística pica otro, el reservado vuelve a stock: conviene verlo y saber para qué pedido está.
3. Con el bot activo (producción), un reservado al que el taller le pone grado **F, FD o RMA** sin moverlo de caja **no suelta la reserva**: la regla «ese grado no se vende» solo se aplica a los móviles en stock, no a los «de pedido».

## Alcance

Tres partes, una versión (**1.1.0**, mejora compatible). Ni migraciones ni cambios en NSYS ni en el bot.

### Parte 1 · Pedidos: el aviso del IMEI reservado

**Servidor** (`VistaFilas`):
- Una fila que **lleva aviso** con IMEI picado sigue igual.
- Una fila sin IMEI picado y con `imeiReservado` calcula el aviso con el **IMEI reservado**: el mismo `AvisoImei.de(...)`, en la misma carga de NSYS, trabajos, «lo que vale» y SKU que ya se hace para las picadas (los reservados se añaden al conjunto de IMEIs de esa carga). Rellena los campos que ya existen: `nivel`, `motivo`, `skuMovil`, `caja`, `detalle`.
- Para `EN_OTRA_FILA` se mira solo si otra fila tiene ese IMEI **picado** (los `puestos` de siempre); la reserva de la propia fila no cuenta.
- La validación de SKU no aplica al reservado (`validadaImei` se compara con el IMEI picado, que no hay): la fila reservada nunca sale «validada».
- El contrato de la API no cambia: los mismos campos, ahora también rellenos en las reservadas. `FilaVista` documenta que, sin IMEI y con reserva, el aviso es del reservado.

**Web** (`filas.ts`, `CeldaImei.tsx`):
- `claseCelda`: sin IMEI y con reserva devuelve la clase del aviso del reservado (`na`, `mal`, `rojo`, `ok`), no `vacia`. Fondo igual que un picado.
- `ContenidoImei`: con reserva, el IMEI sigue **tenue** (`opacity-45`, `data-reservado`, «Reservado:» para lectores de pantalla) y detrás van las **mismas piezas** (`partesAviso`: SIM, modelo/capacidad, N/A, MS, motivo, «reparándose · nombre») y la **caja** si no hay piezas, como en una picada.
- `title`: «Reservado: pica este IMEI para confirmarlo o pon otro» (editable) o «Reservado: este es el IMEI que hay que poner en el Simulador» (Simulador y solo lectura), y debajo las líneas de `lineasAviso` y la caja.
- **No cuenta en «no cuadran»**: `noCuadra` exige IMEI picado (`!!f.imei`). El contador y el filtro «no cuadran» siguen siendo de IMEIs puestos. Las reservadas ya tienen su contador «N reservadas».
- «Validar SKU» (`puedeValidar`) ya exige IMEI picado: no cambia.
- El panel de la fila enseña las líneas del aviso igual que con un picado (usa `lineasAviso`).
- Ayuda de Pedidos (`AyudaPedidos.tsx`): la línea del IMEI tenue añade que lleva las mismas ayudas (n/a, técnico, SIM, caja) que un IMEI picado y que no cuenta en «no cuadran».

### Parte 2 · Stock de teléfonos: «Ver reservados» (ayuda visual)

Un reservado **sigue sin contar como stock**: es solo una ayuda visual. Totales, pestañas de capacidad y barra de reparto no cambian.

**Servidor** (`StockTelefonosController.stock()`):
- `MovilStock` gana un campo `reserva` (nulo si el móvil no está reservado): `{ pedido, cliente, canal, desde }`.
  - `canal`: el de la fila (`AMAZON`, `AMAZON_STOCKROOM`, `DISTRIBUIDORES`, `PARTICULARES`, `BACKIPHONE`, `SIMULADOR`…).
  - `cliente`: en las webs y el Simulador, la `PLATAFORMA` de la fila (ahí se guarda el nombre del cliente que da ShippyPro); en Amazon, nulo.
  - `pedido`: el número de la fila; en Amazon **solo si está asociada** (`ASOCIADA_EN` no nulo), igual que `pedidoVisible` de Pedidos; si no, nulo.
  - `desde`: `RESERVADA_EN`.
- Una consulta nueva en `FilasDAO` (`reservasVivasConPedido`): `ID_FILA, IMEI_RESERVADO, CANAL, PEDIDO, PLATAFORMA, ASOCIADA_EN, RESERVADA_EN` de las filas con `IMEI_RESERVADO` no nulo. Se cruza por `NsysDAO.claveCruce`. Si un IMEI estuviera reservado en dos filas (no debería), gana la reserva más antigua.
- Roles: el endpoint ya es solo de SUPERTECNICO y ADMIN, los mismos que ven Pedidos; el nombre del cliente no llega a nadie nuevo.

**Web** (`StockTelefonosPage.tsx`, `columnas.tsx`, `modelo.ts`, `estado.ts`):
- Interruptor **«Ver reservados (N)»** al lado de «Ver también lo que no cuenta como stock», en azul de reserva (`#1565C0`, el de «reservado para este pedido» de Pedidos). Vive en el estado de la página (`verReservados`, como `verNoCuenta`).
- Píldora azul **«N reservados»** junto a «N móviles en stock»: al pulsarla enciende el interruptor. Sin reservados, no sale.
- Un móvil con `reserva` y que no cuenta (`DE_PEDIDO` por el bot) **solo** se ve con «Ver reservados»; «Ver también lo que no cuenta» ya no lo enseña (así no se mezcla con los «De pedido» picados).
- Un móvil con `reserva` que aún cuenta (`STOCK`: el bot no ha pasado todavía, o sin bot) se ve siempre, como ahora, ~~y también lleva la etiqueta~~. **1.1.1 (03/12, decisión de Imad tras verlo en preprod):** sin etiqueta ni raya: solo son «reservados» en Stock los que ya están en «Pedidos realizados» (`DE_PEDIDO`); uno en stock o en otra caja se ve como cualquier otro, para no confundir.
- Fila reservada: raya azul a la izquierda (`border-l-4`) y fondo azul muy suave; en Ubicación, en lugar de «NO CUENTA · De pedido», la etiqueta **«RESERVADO · {cliente} · {pedido}»**:
  - Web y Simulador: el cliente y el pedido.
  - Amazon: «Amazon» y los últimos 7 caracteres del pedido (`…2222222`); sin asociar, solo «Amazon».
  - Sin cliente en una web: «Web».
- `title` de la etiqueta: «Reservado para el pedido {pedido} de {cliente} ({canal})», «Desde el dd/mm hh:mm», «En NSYS ya sale vendido (el bot), pero aún no se ha picado.» (solo si es `DE_PEDIDO`) y «Si logística pica otro móvil, este vuelve a stock solo.»
- Orden de la tabla: lo que cuenta, luego los reservados, luego lo que no cuenta.
- Lista de modelos: con el interruptor encendido, «+N res.» en azul junto al total del modelo (N = reservados que no cuentan). El total no cambia.
- Pie de la tabla: una frase sobre de dónde salen los reservados.
- «Qué revisar» y «Por pasar a NSYS» no cambian.

### Parte 3 · F, FD o RMA sueltan la reserva también con el bot

`Reservas.motivoParaSoltar`: hoy, con el bot, un reservado en «Pedidos realizados» queda `DE_PEDIDO` y `conGrado` no le aplica. Cambio: un motivo nuevo, **`NO_VENDIBLE`**: si el móvil está `STOCK` o `DE_PEDIDO` (este último solo cuando «de pedido» vale para la reserva, es decir con el bot) y el grado que vale es uno de `EstadoMovil.NO_VENDIBLES` (F, FD, RMA), la reserva se suelta con `NO_VENDIBLE`. Va después de las comprobaciones de marca, cierre, caja de revisar y «en Pedidos realizados» sin bot, y antes de la de «no disponible». La fila busca otro móvil en la misma pasada.

**El bot lo devuelve a su caja** (si en NSYS ya tiene grado F, FD o RMA, o se reparó después del descuento, la regla de devoluciones de siempre lo deja «sin destino» para que una persona lo pase a la caja de su grado; corrección del 03/12 al revisar `ReglaDevoluciones`). `NO_DISPONIBLE` no sirve: el bot no lo devuelve (para él es «se vendió o se dio de baja»). `NO_VENDIBLE` se añade a los motivos de salida de reserva del bot (`BotDAO.MOTIVOS_RESERVA_SALIDA` y `ES_SALIDA`), como `CANCELADA` y `MARCADA`. El bot solo devuelve lo que él descontó y sigue en «Pedidos realizados», así que un `NO_VENDIBLE` de un móvil en stock (sin bot) no le afecta. Con el grado F, FD o RMA, el reparto no lo vuelve a reservar.

Historial de la fila (web): «Reserva quitada · {IMEI}: su grado no se vende (F, FD o RMA)».

## Casos límite

- Reserva soltada entre dos lecturas: la celda vuelve a vacía y el stock pierde la etiqueta en el siguiente sondeo (60 s); no hay estado guardado en la web.
- Reservado que NSYS no conoce (`NO_EN_NSYS`): en Pedidos sale rojo «no está en NSYS» (la pasada de reservas lo soltará en ≤ 5 min); en Stock no sale (no está en el espejo).
- Fila del histórico con reserva: no pasa (solo se reserva en filas vivas); si llegara, sin aviso, como ahora.
- Celda abierta (editando): sin cambios; el campo no enseña el aviso del reservado.

## Pruebas

**Servidor**
- `VistaFilasTest`: fila sin IMEI con reserva de un n/a trae `detalle.na`, la `caja` y nivel `OK`/`AVISO`; con técnico, `detalle.trabajos`; reservado con otro picado en otra fila → `EN_OTRA_FILA`; con IMEI picado, el aviso sigue siendo del picado aunque haya reserva.
- `StockTelefonosControllerTest`: móvil reservado de web trae `reserva` con cliente y pedido; de Amazon sin asociar, sin pedido ni cliente; no reservado, `reserva` nula.
- `ReservasTest`: con el bot, un reservado `DE_PEDIDO` con grado F se suelta como `NO_VENDIBLE`; en stock con RMA, también `NO_VENDIBLE` (antes `NO_DISPONIBLE`); con grado A sigue sin soltarse (el test actual).
- `BotDAOTest`: `NO_VENDIBLE` es una salida de reserva (`SALIDA_RESERVA`) y está en `ES_SALIDA`.
- `historial.test.ts`: el texto de `NO_VENDIBLE`.
- `mvn test` completo (incluye `OpenApiContractTest`).

**Web** (Vitest)
- `filas.test.ts`: `claseCelda` de una reservada n/a es `na`; `noCuadra` de una reservada `MAL` es false; el recuento no la cuenta en «no cuadran».
- `TablaFilas.celda.test.tsx`: la celda reservada enseña el IMEI tenue + «N/A» y «reparándose · …»; el title empieza por «Reservado:».
- `StockTelefonosPage` / `columnas`: «Ver reservados» enseña los reservados con la etiqueta (cliente en web, «Amazon» en Amazon); «Ver también lo que no cuenta» solo no los enseña; los totales no cambian.
- Tipos regenerados del contrato (`MovilStock.reserva`).

**Preprod**: E2E con datos sintéticos por API y limpieza (nunca en producción): una fila web reservada con un n/a → celda amarilla con «N/A» y la etiqueta en Stock con el cliente.

## Fuera de alcance

- Que los reservados cuenten como stock (decidido: no).
- Cambiar el bot o lo que sube a Amazon y webs.
- Filtrar en Pedidos por el aviso del reservado.
