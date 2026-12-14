# Un pedido que sale sin IMEI espera al IMEI picado (1.5.3)

Fecha: 14/12/2026 · Ramas: `dev_enviada_sin_imei` en servidor y web; `docs_enviada_sin_imei` en la raíz.
Decidido con Imad el 11/12 y el 14/12: «lo que sale es lo que se pica a mano; si el reservado es el bueno, se pica encima ese mismo
IMEI». El libro de ventas de Amazon cuenta como una persona. Tope: **2 días laborables**. Limpieza de lo acumulado: **con el despliegue**.

## Por qué

Hoy, cuando una fila con reserva **sale con envío y sin IMEI picado**, la pasada de reservas (`Reservas.motivoParaSoltar`) suelta la
reserva en la vuelta siguiente (unos minutos después del envío) como `RESERVA_QUITADA — ENVIADA_SIN_IMEI`. Ese motivo parte de una
idea: «logística seguramente mandó el reservado sin teclearlo». En consecuencia:

- el bot **no** lo devuelve a su caja (`ENVIADA_SIN_IMEI` no está en `BotDAO.MOTIVOS_RESERVA_SALIDA`), así que el reservado se queda en
  «Pedidos realizados» de NSYS, fuera de la venta;
- la pasada no lo vuelve a reservar en 30 días (`FilasDAO.SQL_RESERVAS_QUE_SALIERON`, `Reservas.DIAS_SALIDOS`).

En Amazon, el IMEI de lo que salió llega después, con el **libro de ventas** (normalmente a la mañana siguiente). Para entonces la
reserva ya no existe, así que el libro escribe el IMEI en la fila y nadie mira el reservado.

Datos de producción (11/12, desde el 26/11): **65** reservas soltadas como `ENVIADA_SIN_IMEI`. En solo **8**, el IMEI que trajo después
el libro era el reservado. En las otras **57** salió otro móvil. Al repasarlas a mano, **21** reservados seguían atascados en
«Pedidos realizados» sin estar en ningún pedido (se devuelven a su caja a mano desde el 11/12). Otros **6** que parecían
atascados estaban vendidos: se habían picado después en otra fila. La idea de partida es falsa en la gran mayoría de los casos.

## La regla de negocio

Lo que sale en un pedido es **lo que se pica**, a mano en la celda o con el libro de ventas. Un pedido enviado sin nada picado
**no** quiere decir que saliera el reservado: hay que esperar a que se pique.

## Diseño

### 1. La reserva de una fila enviada sin IMEI no se suelta: espera

Para una fila **cerrada con envío** (`CERRADA_EN` y `ENVIO_FECHA` no nulos), **sin IMEI** y **con reserva**, la pasada:

| Situación | Qué hace |
|---|---|
| El reservado está picado en **otra** fila (`puesto`) | Suelta: `PUESTO_EN_OTRA` (como hoy con una fila viva). Salió en ese otro pedido |
| Sin picar y **dentro del tope** | **Nada**: la reserva sigue. El móvil queda apartado (no se reparte a otra fila) |
| Sin picar y **pasado el tope** | Suelta con el motivo nuevo **`SIN_PICAR`**: el reservado no salió; el bot lo devuelve a su caja |
| Con **«falta por enviar»** (`FALTA_ENVIAR_EN`) | **Nada, sin tope**: la fila no ha salido; es una venta en curso, como en `SQL_POR_BUSCAR` y en las devoluciones del bot. Solo `PUESTO_EN_OTRA` la suelta |
| **«Cancelar móvil» con la etiqueta impresa** | `CON_ETIQUETA`, como en cualquier fila: el móvil pudo salir con ella; no se devuelve |

Cuando el libro o una persona pone el IMEI en esa fila, la pasada siguiente lo resuelve con lo que ya existe (paso 1,
`FilasDAO.resolverReservaPuesta`; desde la celda, `ponerImei` lo hace al momento con el usuario):

- el mismo IMEI → `RESERVA_CONFIRMADA` (salió el reservado; el bot no lo toca);
- otro IMEI → `RESERVA_SUSTITUIDA` («Picó otro» y «Vuelve a stock»): salida de reserva, el bot devuelve el reservado a su caja.

Mientras espera, el resto de motivos (marca, no disponible, no vendible, no encontrado) **no** se miran para esta fila: la fila ya
salió y lo único que importa es qué se picó. Al pasar el tope sin IMEI se suelta como `SIN_PICAR` sea cual sea el estado del móvil; las
protecciones de las devoluciones (`ReglaDevoluciones`) deciden si de verdad se mueve (solo si sigue en «Pedidos realizados» desde su
descuento, no está vendiéndose en otra fila y su caja cuenta como stock).

### 2. El tope

**Revisión del 14/12:** el tope cuenta desde lo **último** entre `ENVIO_FECHA` y `CERRADA_EN`, porque ShippyPro puede marcar el
envío días tarde con su fecha de entonces. Si ese día no es laborable (fin de semana o festivo), cuenta desde el siguiente laborable a las
00:00: sábado 01:00 → miércoles 00:00; viernes 23:00 → martes 23:00. Así siempre hay dos días laborables enteros y un envío posterior
nunca tiene el tope antes. En el borde exacto (ahora = tope) se suelta.

**2 días laborables** desde el envío, a la misma hora: `CalendarioLaboral.sumarLaborables(ENVIO_FECHA.toLocalDate(), 2, festivos)` a la
hora de `ENVIO_FECHA`. Lunes 15:25 → miércoles 15:25; viernes 15:25 → martes 15:25; con un festivo en medio, un día más. Pasado ese
momento, la primera pasada (cada 5 minutos) la suelta. Los festivos son los de `Calendario_festivo` (los mismos de la salida de los
pedidos web).

### 3. El motivo nuevo `SIN_PICAR`

- `Reservas.SIN_PICAR = "SIN_PICAR"`: «la fila salió con envío y en 2 días laborables nadie picó el IMEI: el reservado no salió».
- Es una **salida de reserva** para el bot: entra en `BotDAO.MOTIVOS_RESERVA_SALIDA` y en `BotDAO.ES_SALIDA` (la condición SQL de los
  candidatos a devolver y de la última salida). Así el bot lo devuelve a la caja de la que lo sacó, como una reserva cancelada.
- No entra en el veto de 30 días: el móvil vuelve a poder reservarse en cuanto vuelve a stock.
- Historial de la web (`historial.ts`): «Reserva quitada · `<IMEI>`: salió sin picar el IMEI en 2 días laborables; vuelve a stock».

`ENVIADA_SIN_IMEI` **deja de apuntarse**. La constante y el texto del historial se quedan por los apuntes antiguos.

### 4. Fuera del veto de 30 días

`FilasDAO.SQL_RESERVAS_QUE_SALIERON` deja de incluir `ENVIADA_SIN_IMEI`. Siguen `CON_ETIQUETA` y `EN_PEDIDOS_REALIZADOS`. Efecto: los
reservados soltados así en los últimos 30 días (incluidos los 21 que se devolvieron a mano) vuelven a poder reservarse. No hay riesgo
de reservar uno que salió: el reparto solo coge móviles en `STOCK` (`Reparto`, `conGrado(...) != STOCK`), y uno que salió está
«de pedido» o vendido en NSYS.

### 5. Consecuencias de mantener la reserva en una fila cerrada (revisadas en el código)

- **`/api/pedidos/vendidos`** (`FilasDAO.SQL_VENDIDOS_RESERVADOS`) solo lleva reservados de filas **vivas**. Mientras espera, el
  reservado ya no va en la lista. No pasa nada: si el bot ya lo descontó, se queda en «Pedidos realizados» (la lista no lo saca); si no
  le dio tiempo, sigue en stock en NSYS hasta que se resuelva.
- **Otras reservas**: `Reservas.pasada` lo mete en `retenidos` (motivo nulo), así que el reparto no se lo da a otra fila;
  `FilasDAO.reservasVivas` (todas las filas con `IMEI_RESERVADO`) lo quita de los recomendados de las demás.
- **Pedidos (web)**: la fila enviada sigue enseñando el reservado, tenue, con su aviso (`VistaFilas.imeiAviso` ya lo hace con las
  `ENVIADA`). Sigue contando como «enviada sin IMEI», que es lo que hay que arreglar picando.
- **Stock de teléfonos**: `ReservasParaStock` lee `conReservaOEsperando` (incluye cerradas con reserva). El reservado sigue saliendo
  como RESERVADO en «Ver reservados» si el bot ya lo pasó a «Pedidos realizados». Es correcto: está apartado para ese pedido.
- **Libro de ventas** (`AsociacionAmazon`): no mira `IMEI_RESERVADO`. Escribe el IMEI en la fila como hoy y la pasada resuelve la reserva.
- **Devoluciones del bot**: `SQL_CANDIDATOS` excluye un IMEI con reserva en una fila **viva**; la fila cerrada no lo bloquea, pero
  mientras la reserva sigue no hay salida, así que no se devuelve nada.
- **Simulador**: sus líneas no tienen envío (`ENVIO_FECHA` nulo); una línea cerrada sin IMEI se borró de la hoja y se suelta como
  `CANCELADA`. **No cambia.**
- **Webs** (Particulares, Distribuidores, BackiPhone): no hay libro; el IMEI lo pica una persona. Con el tope, una fila web enviada
  sin picar suelta el reservado a los 2 días laborables y el bot lo devuelve. Si de verdad salió el reservado sin picarlo, quedaría en
  stock un móvil que no está. Se acepta porque en las webs siempre se pica antes de enviar (decisión 1 de Imad).
- **Reabrir** una fila (`SQL_REABRIR` borra el envío): vuelve a ser viva y se le aplican las reglas de siempre.
- **Vuelta atrás a la 1.5.2**: la 1.5.2 soltaría en su primera pasada las reservas que estuvieran esperando, como `ENVIADA_SIN_IMEI`
  (lo de hoy). No rompe nada.

## Casos

| Caso | Hoy (1.5.2) | Con la 1.5.3 |
|---|---|---|
| Amazon sale sin picar; al día siguiente el libro trae **otro** IMEI | Reserva soltada al momento; el reservado se queda atascado | Reserva sigue; con el libro, `RESERVA_SUSTITUIDA`; el bot lo devuelve |
| Amazon sale sin picar; el libro trae **el reservado** | Soltada; nadie lo toca (salió) | `RESERVA_CONFIRMADA`; nadie lo toca |
| Sale sin picar y en 2 días laborables nadie pica nada | Soltada; atascado | `SIN_PICAR`; el bot lo devuelve |
| Sale sin picar; el reservado se pica en otro pedido durante la espera | Soltada como `ENVIADA_SIN_IMEI`; vendido en el otro | `PUESTO_EN_OTRA`; vendido en el otro |
| Una persona pica el IMEI en la fila enviada | (la reserva ya no estaba) | `ponerImei` confirma o sustituye al momento, con su usuario |
| Línea del Simulador cerrada sin IMEI | `CANCELADA` | Igual |

## Limpieza de lo acumulado (en el guion de producción)

Lo soltado como `ENVIADA_SIN_IMEI` hasta el despliegue no lo arregla el código nuevo (la reserva ya no existe). Se limpia con un paso
SQL del guion de producción, en dos tiempos:

1. **Solo lectura**: la lista de candidatos. Una reserva soltada como `ENVIADA_SIN_IMEI` cuya fila tiene **ahora otro IMEI** (distinto
   del reservado). Además, el reservado tiene que seguir «de pedido» en «Pedidos realizados» (`Nsys_movil`) y cumplir tres condiciones:
   - **no** estar picado en ninguna fila **después** de soltarse la reserva (por la fecha del apunte `IMEI` que lo puso, no por la
     `FECHA` de la fila: la lección del 11/12);
   - **no** estar reservado en otra fila;
   - **no** tener ya un apunte de limpieza.
   Imad la compara con la tienda antes de seguir.
2. **Apunte**: para cada candidato, un `RESERVA_SUSTITUIDA` en su fila (`IMEI_ANTERIOR` = el reservado, `IMEI_NUEVO` = el IMEI de la
   fila, sin usuario, `DETALLE = 'LIMPIEZA_1_5_3'`, `FECHA` = la hora de Madrid del despliegue, que pone el guion). Desde ahí el bot lo
   devuelve solo en su vuelta siguiente, con todas las protecciones de `ReglaDevoluciones`: si otra fila lo está vendiendo, o salió en
   otra fila enviada, no lo toca.

Es idempotente (no repite un IMEI con apunte de limpieza). Se pasa **otra vez a los 2-3 días**, para los que el libro traiga después del
despliegue. La `FECHA` del despliegue (y no la del picado) garantiza que la salida es posterior al descuento del bot, que es lo que
pide la regla.

### Revisión del 14/12: cómo se aplica la limpieza

- **Lista blanca.** P2 solo lista. P3 recibe los pares (lista, `ID_FILA`, IMEI) que Imad dio por buenos en la tienda y apunta solo
  esos. Antes de apuntar, vuelve a comprobar que cada uno sigue cumpliendo las condiciones **en ese momento**; si no, sale como
  «YA NO CUMPLE» y no se toca. Entre P2 y P3 pasan horas, así que no se recalcula una lista que nadie ha revisado.
- **Lista B** (decisión 2 de Imad): `ENVIADA_SIN_IMEI` sin nada picado, sin «falta por enviar» y con el envío o el cierre (lo último)
  de hace más de 7 días naturales → `RESERVA_QUITADA — SIN_PICAR`. Se excluye si el libro tiene algo «para revisar» de ese pedido.
- **Idempotente entre A y B**: no vuelve a salir ninguna fila con un apunte `LIMPIEZA_1_5_3` o `SIN_PICAR`, ni un reservado con uno de
  esos apuntes posterior a su suelta.
- **Varios lotes en NSYS**: «de pedido» en «Pedidos realizados» se mira en el **lote más reciente** (el orden del ERP:
  `VISTO_PRIMERO`, `RECEIVING_DATE` y `BATCH`, de más reciente a más antiguo).
- **`volver_a`** es la caja de la que lo sacó el bot en su último `DESCONTADO OK` (`Bot_movimiento.ORIGEN_NSYS`): adonde lo devolverá.
- Los bloques de producción que escriben (P3, y P3 de nuevo en P5) hacen la copia (`backup-erp.sh`) al empezar y se paran si falla.

## Fuera

- Un aviso nuevo en la fila mientras espera: no. La fila ya cuenta como «enviada sin IMEI».
- Devolver al momento al salir sin IMEI (sin tope): no. Un libro de un día tarde haría que el bot devolviera y volviera a descontar.
- Una regla permanente en el código para los casos antiguos: no (opción C, descartada; lo hace la limpieza).
- Cambios en el bot: ninguno. Lee los motivos del ERP.

## Pruebas

- **`ReservasTest`** (servidor, simulado):
  - enviada sin IMEI dentro del tope: no se suelta y su móvil no se reparte a otra fila;
  - pasado el tope: `SIN_PICAR`, y el móvil queda libre para reservarse en la misma pasada si vuelve a estar en stock;
  - el tope cuenta días laborables (fin de semana y festivo en medio);
  - reservado picado en otra fila durante la espera: `PUESTO_EN_OTRA`;
  - la fila con el IMEI ya puesto se resuelve como antes (confirmada o sustituida);
  - una marca o un móvil no disponible durante la espera no la sueltan;
  - Simulador cerrado sin IMEI: sigue `CANCELADA`;
  - con «falta por enviar» no se suelta aunque pase el tope (y sí por `PUESTO_EN_OTRA`);
  - «Cancelar móvil» con la etiqueta impresa en una fila enviada: `CON_ETIQUETA`;
  - envío marcado tarde: el tope cuenta desde el cierre;
  - envío en sábado 01:00 y viernes 23:00, festivo el día del envío y el borde exacto del tope.
- **`ReservaDAOTest`/`FilasDAO`**: el veto ya no lleva `ENVIADA_SIN_IMEI`.
- **`BotDAOTest`**: `SIN_PICAR` es salida de reserva (`Apunte.salida`, `ES_SALIDA`, `SQL_ULTIMA_SALIDA`).
- **Web, `historial.test.ts`**: el texto de `SIN_PICAR`; `ENVIADA_SIN_IMEI` sigue con su texto.
- **Preprod, con datos reales** (sin integración no se da por buena):
  1. La limpieza: el SELECT sobre la copia de producción, comparado con la lista del 11/12. Después, el apunte y
     `GET /api/bot/devoluciones` con la clave del bot. El reservado tiene que salir en la lista con su caja y los vendidos no.
  2. Una fila enviada sin IMEI: ver que conserva la reserva tras las pasadas. Si no hay una real a mano, se monta una de prueba por SQL
     sobre la copia y se limpia al final.
  3. Picar otro IMEI en ella: `RESERVA_SUSTITUIDA` y el reservado en la lista de devoluciones.
  4. Una fila de prueba con `ENVIO_FECHA` de hace más de 2 días laborables: `SIN_PICAR` en la pasada siguiente.

## Producción y vuelta atrás

- En horario (corte corto, sin migración de esquema). El paso de limpieza va después de que el backend nuevo esté arriba, con el SELECT
  pegado y revisado antes del apunte. La 1.5.3 se ve en la web.
- **Vuelta atrás**: volver servidor y web a la 1.5.2. Las reservas que estén esperando se soltarán como `ENVIADA_SIN_IMEI` (lo de antes).
  Los apuntes de limpieza se quedan: son historial válido, y lo que el bot ya devolvió está bien devuelto.

## Decisiones tomadas / pendientes de Imad

Tomadas en esta spec (se pueden cambiar antes del plan):

- El tope se cuenta desde lo último entre el envío (`ENVIO_FECHA`) y el cierre (`CERRADA_EN`); con base en día no laborable, desde el
  siguiente laborable a las 00:00 (revisión del 14/12).
- Durante la espera, solo `PUESTO_EN_OTRA` suelta la reserva; marcas, «no disponible» o «no vendible» esperan al tope.
- La limpieza apunta con la hora del despliegue y `DETALLE = 'LIMPIEZA_1_5_3'`.

**Decididas por Imad (14/12):**

1. **Webs sin libro: mismo tope de 2 días laborables.** En las webs el IMEI se pica siempre en el ERP antes de enviar, así que una
   fila web enviada sin IMEI no lleva el reservado. Pasado el tope, `SIN_PICAR` y el bot lo devuelve, igual que en Amazon.
2. **Antiguos que siguen sin IMEI: se limpian en el mismo paso.** Las filas `ENVIADA_SIN_IMEI` de hace más de 2 días laborables que
   siguen sin nada picado reciben un `RESERVA_QUITADA — SIN_PICAR`, y el bot devuelve el reservado. Lleva su propia lista para revisar
   en la tienda, y valen las protecciones de siempre: si está picado en otra fila, no se toca.
