# Mejorar una reserva cuando entra un móvil de puesto mejor (1.8.0)

Fecha: 15/12/2026 · Ramas: `dev_mejorar_reserva` en servidor y web; `docs_mejorar_reserva` en la raíz.
Decidido con Imad el 15/12: «si es necesario, liberar el que ya está, que corresponde a un puesto menor, para poner una nueva
opción que corresponde a un puesto mejor».

## Por qué

Hoy una reserva **no se mueve nunca** mientras siga valiendo (`Reparto`: «una reserva no cambia de fila: aquí solo entran las
filas que esperan»). Si un pedido se reservó con un móvil que encaja peor (p. ej. puesto 3 de la web: un C de otro color)
porque no había otro, y después entra uno que encaja tal cual (puesto 1), el pedido se queda con el de puesto 3 y el bueno
queda libre para otro pedido o para nadie.

## La regla

En cada pasada de reservas (`Reservas.pasada`, cada 5 min), **después** de reservar las filas que esperan, una fila con reserva
cambia su reservado por un móvil libre de un **puesto estrictamente mejor** (número menor en la tabla 4.1 de Amazon o 4.2 de la
web). Solo cuenta el **puesto**: una caja mejor, un grado mejor o un móvil más antiguo dentro del mismo puesto no cambian nada.

| Decisión (Imad, 15/12) | |
|---|---|
| Qué es «mejor» | Solo un puesto mejor (opción A). Ni caja ni grado dentro del mismo puesto |
| Quién lo hace | La pasada, sola (opción A). Sin aviso ni botón |
| Quién va primero | Las filas **sin reserva** («sin stock»). Las mejoras solo cogen lo que sobra |

## Qué filas pueden mejorar

Las que, en la misma pasada:

- tienen reserva y **siguen valiendo** (el paso 2 no las soltó: `motivoParaSoltar` = null);
- **esperarían teléfono** si no tuvieran reserva (`Reservas.espera`): de ShippyPro (o del Simulador con su lectura encendida),
  **vivas** (sin cerrar), **sin marca**, **sin IMEI picado** y con canal;
- tienen un SKU que el maestro conoce (`AceptaSku.para` no nulo), como en el paso 3.

Por tanto **nunca** mejora una fila enviada sin IMEI que espera al picado (1.5.3, «lo que sale es lo que se pica»), ni una con
marca o con «falta por enviar» (todas están cerradas o marcadas).

## El puesto de la reserva

El puesto de la reserva se **lee del porqué** del último apunte `RESERVADO` de la fila cuyo IMEI es el reservado de hoy
(«Puesto 3 · Caja · Pulir · C» → 3). Es el puesto con el que se reservó.

**No se recalcula con NSYS** (cambio sobre el primer borrador del 15/12, al escribir el plan): con al-bot encendido, el bot
descuenta el reservado y NSYS lo pone en «Pedidos realizados». Un móvil sin caja o en Devolución cuenta como N/A y baja de puesto
(en la web, un exacto sin caja es puesto 4), pero en «Pedidos realizados» ya no se sabe de qué caja venía: el recálculo daría un
puesto antes del descuento y otro después, según por dónde fuera el bot. Lo que se pierde (un reservado al que el taller sube el
grado) casi no pasa: el taller casi nunca repara un móvil que no se haya picado a mano en un pedido (Imad, 15/12).

- Sin apunte `RESERVADO` de ese IMEI, o sin «Puesto N» al principio del porqué: la fila **no se mejora**.
- Puesto 1: no hay nada mejor; la fila no entra.
- Consecuencia esperada: una reserva web de un exacto **sin caja o en Devolución** (puesto 4) cambia a un exacto de una caja
  (puesto 1) cuando lo haya. Puede ser buena parte de la primera pasada (ver «Interruptor y primera pasada»).

## El reparto con tope

`Reparto.de` recibe las filas mejorables con un **tope**: solo acepta candidatos de un puesto **menor** que el de su reserva.

- `Reparto.Fila` gana un campo `Integer puestoTope` (null = sin tope, como hoy). Se mantiene el constructor de 5 argumentos
  (sin tope) para el paso 3 y las pruebas existentes.
- Con tope, un candidato de puesto ≥ tope **se descarta antes de compararlo**, para que un móvil que no mejora a una fila no se
  quede «usado» y bloquee a la siguiente.
- Las filas van en el **orden de siempre** (§2: canal, fecha del pedido, id).
- **Bolsa de móviles:** la misma del paso 3 (en la empresa, `STOCK` con su grado), quitando los ocupados del paso 3 **más**:
  los reservados por el paso 3 en esta pasada y todos los reservados que siguen valiendo (`retenidos`, que ya incluye el propio
  reservado de cada fila). Una mejora **nunca** quita la reserva de otra fila (regla de siempre).
- Como el puesto solo puede bajar y el 1 es el mínimo, no hay vaivén entre pasadas.

## Qué se escribe

`FilasDAO.mejorarReserva(idFila, imeiViejo, imeiNuevo, porque, ahora)`, nuevo, `@Transactional(READ_COMMITTED)` y con la fila
bloqueada (`SQL_FILA_RESERVA_BLOQUEADA`), como `reservar` y `soltarReserva`. Solo cambia si, con el bloqueo puesto, la fila
**sigue** viva, de ShippyPro o del Simulador, sin marca, sin IMEI y con `IMEI_RESERVADO` = `imeiViejo` (por
`NsysDAO.claveCruce`); si no (alguien picó o la cerró a la vez), no hace nada y devuelve false. En una sola transacción:

1. Apunta `RESERVA_QUITADA` con `IMEI_ANTERIOR` = viejo y `DETALLE` = **`MEJOR_PUESTO`** (motivo nuevo, `Reservas.MEJOR_PUESTO`).
2. Pone `IMEI_RESERVADO` = nuevo y `RESERVADA_EN` = ahora (`SQL_RESERVAR`).
3. Apunta `RESERVADO` con `IMEI_NUEVO` = nuevo y `DETALLE` = el porqué del reparto con el puesto de antes:
   «Puesto 1 · Caja · Listos · A- (antes puesto 3)» (cortado a `ANCHO_DETALLE`).

Sin usuario, como el resto de la pasada. `Reservas.Resumen` gana `mejoradas`; el log de la pasada lo cuenta y sale a INFO si
hubo alguna.

## El bot

`MEJOR_PUESTO` es una **salida de reserva**: el viejo no salió con el pedido y vuelve a su caja. Se añade a
`BotDAO.MOTIVOS_RESERVA_SALIDA` y a `BotDAO.ES_SALIDA`, así que la lista de devoluciones lo da como `RESERVA_LIBERADA` (igual que
`SIN_PICAR` en la 1.5.3), con las mismas reglas de «sin destino» (grado F/FD/RMA, reparado después). El nuevo se descuenta como
cualquier reservado (`RESERVADO`).

**Este punto es el más delicado:** si falta, el viejo se queda descontado en «Pedidos realizados» sin que nadie lo vea. Lleva
su prueba propia.

Mientras el bot no devuelve el viejo, NSYS lo tiene «de pedido» y no entra en el reparto; cuando vuelve a `STOCK`, la pasada
siguiente lo puede reservar a quien espere.

## Si logística ya cogió el viejo

El picado manda (1.5.2): si pica el viejo en la fila, la reserva nueva queda **sustituida** (`RESERVA_SUSTITUIDA`), el bot
devuelve el nuevo y vuelve a descontar el viejo, que ya no está en ninguna reserva. La UI no enseña conflicto. Coste: un ir y
volver en NSYS.

**Riesgo aceptado (Imad, 15/12, tras la revisión final).** Si logística ya tiene el viejo X en la mano y la reserva pasa a Y,
el bot devuelve X a su caja en NSYS y la pasada puede reservárselo a otro pedido C, cuyo trabajador buscaría un móvil que ya
está empaquetado; se corrige al picar X (Y queda sustituido y la reserva de C se suelta, 1.5.2). Va **en directo**, sin franja
horaria: la reserva solo sirve para que ese móvil no se venda por otro lado, el pedido no tiene por qué salir con ese IMEI
concreto, y es muy raro que un pedido salga sin picar ni traerse del libro de Amazon (que equivale a picarlo).

## Interruptor y primera pasada

- Ajuste `pedidos.reserva.mejorar` (variable `PEDIDOS_RESERVA_MEJORAR`), **encendido** por defecto. Vuelta atrás sin
  desplegar otra versión: ponerlo a `false` en el compose y reiniciar el servidor. Apagado, la pasada hace lo mismo que antes de esta versión.
- La **primera pasada** en producción puede mejorar de golpe todas las reservas que hoy tienen un móvil mejor libre, y el bot
  devolverá y descontará otros tantos. Antes de subir: medirlo en preprod (copia de prod), que hará esa misma primera pasada, y
  con eso decidir la hora de subir (fuera del picado si son muchas).

## Web

- `historial.ts`: `case 'MEJOR_PUESTO'` → «`<IMEI>`: entró un móvil de puesto mejor; vuelve a stock».
- `AyudaPedidos.tsx`: una línea en la parte de la reserva: «Si entra un móvil que encaja mejor (un puesto mejor), la reserva
  cambia sola al nuevo y el de antes vuelve a stock. Las filas sin reserva van primero».
- Número de la web a **1.8.0** (`package.json`). El servidor no lleva número en el código: solo el tag `v1.8.0`.
- **En el móvil:** sin cambios de diseño. Es una línea más del historial y de la ayuda, que ya se adaptan; nada de anchos nuevos.

## Fuera

- Mejorar por caja, grado o antigüedad dentro del mismo puesto (descartado, opción A).
- Avisar o pedir confirmación antes de cambiar (descartado, opción A de la segunda pregunta).
- Quitarle la reserva a otra fila para mejorar una de canal más prioritario: no, nunca.
- Mejorar filas que salieron sin IMEI (1.5.3) o con marca.
- Soltar una reserva cuyo reservado ya no cabe en ningún puesto: queda como hoy.
- Recalcular el puesto de la reserva con NSYS (ver «El puesto de la reserva»).
- El recomendador de la celda no cambia.

## Pruebas

- **`RepartoTest`**: con tope, no acepta un candidato del mismo puesto ni peor; acepta uno mejor; un móvil descartado por el
  tope sigue libre para la fila siguiente; sin tope, todo como hoy.
- **`ReservasTest`** (pasada):
  - una fila con reserva de puesto 3 y un móvil libre de puesto 1 → `mejorarReserva` con el viejo y el nuevo, y `mejoradas` = 1;
  - con reserva de puesto 1 no se llama;
  - una fila sin reserva y una con reserva de puesto 3 quieren el mismo móvil → se lo lleva la sin reserva y la otra no cambia;
  - no mejora una fila enviada sin IMEI (1.5.3), una con marca ni una con IMEI picado;
  - el reservado de otra fila y los reservados en el paso 3 no son candidatos;
  - el puesto de la reserva sale del apunte `RESERVADO`; sin apunte (o sin «Puesto N») no se mejora;
  - con `pedidos.reserva.mejorar = false`, no se llama nunca.
- **`ReservaDAOTest`** (`mejorarReserva`): escribe los dos apuntes y la reserva nueva en orden; no hace nada si, con el bloqueo,
  la fila tiene otro reservado, IMEI, marca o está cerrada; va en READ COMMITTED. (`puestosReservados`): el puesto del último
  `RESERVADO` del IMEI reservado de hoy; uno de otro IMEI o sin «Puesto N» no cuenta.
- **`BotDAOTest` / `ReglaDevolucionesTest`**: un `RESERVA_QUITADA — MEJOR_PUESTO` es salida `SALIDA_RESERVA` y el viejo sale en la
  lista como `RESERVA_LIBERADA`; el nuevo, reservado, no.
- **Web**: el texto del historial para `MEJOR_PUESTO` y la línea de la ayuda (`PedidosAyuda.test.tsx`).
- **Preprod, con datos reales** (sin integración no se da por buena): tras desplegar, contar cuántas reservas cambia la primera
  pasada (`Pedido_fila_cambio` con `DETALLE = 'MEJOR_PUESTO'`) y mirar a mano 3-5 casos: el puesto de antes y el de ahora en el
  historial, el viejo de verdad peor, el nuevo libre y del mismo modelo, y que el viejo sale en la lista de devoluciones del bot
  (`GET /api/bot/devoluciones`) como `RESERVA_LIBERADA`. Con eso se decide la hora de subir a producción.
