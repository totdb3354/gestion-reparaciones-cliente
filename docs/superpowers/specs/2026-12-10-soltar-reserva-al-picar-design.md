# Soltar la reserva al picar el IMEI en otra fila (1.5.2)

Fecha: 10/12/2026 · Ramas: `dev_reserva_al_picar` en servidor y web; `docs_reserva_al_picar` en la raíz.
Decidido con Imad el 10/12: «si el humano tiene la última palabra, que se quite del reservado al momento».

## Por qué

Hoy, si el IMEI X está **reservado** en la fila A y una persona lo **pica a mano** en la fila B:

| Momento | Hoy |
|---|---|
| Al picar en B | Se guarda sin aviso: el control de duplicados (`FilasDAO.SQL_DUPLICADO`) solo mira IMEIs puestos, no reservados |
| Hasta la siguiente pasada (≤ 5 min) | A sale en **rojo**, `MAL · EN_OTRA_FILA` (`VistaFilas`), aunque nadie tenga que hacer nada |
| En la pasada (`Reservas.pasada`) | A suelta la reserva: `RESERVA_QUITADA — PUESTO_EN_OTRA`, sin usuario; si sigue esperando, la pasada le reserva otro |

El resultado ya es el correcto (la persona manda); solo sobra la espera y el rojo de A durante esos minutos.

## La regla

Cuando una persona pone a mano el IMEI X en la fila B desde la celda de Pedidos (`PUT /api/pedidos/filas/{id}/imei`) y el
guardado sale bien (`PUESTO`), **en ese mismo momento** se suelta la reserva de X en cualquier otra fila A que:

- tenga `IMEI_RESERVADO` = X,
- esté **viva** (`CERRADA_EN` nula), **sin marca** y **sin IMEI** puesto,
- sea de ShippyPro o del Simulador (las únicas que reservan).

Y solo si B, con X ya guardado, está **viva y no cancelada** (un móvil picado en una fila cancelada no sale en ese pedido).

Las filas A que no cumplen (cerradas, con marca) **no se tocan aquí**: la pasada les da su motivo de siempre (`ENVIADA_SIN_IMEI`,
`CON_ETIQUETA`, `CANCELADA`, `MARCADA`…), que el bot lee de forma distinta.

## Qué se apunta

El mismo apunte que hoy hace la pasada, para que el bot lo lea igual: `RESERVA_QUITADA`, `IMEI_ANTERIOR` = X, `DETALLE` =
`PUESTO_EN_OTRA`. La única diferencia: lleva el **usuario** que picó (hoy va sin usuario). El bot solo usa el usuario para
enseñarlo (`BotDAO.Apunte.quien`); `PUESTO_EN_OTRA` no es una salida (`BotDAO.Apunte.salida`, `MOTIVOS_RESERVA_SALIDA`), así
que X **no se devuelve** a su caja: sale en el pedido de B. Da igual si el bot ya había descontado X por la reserva de A o no:
la lista de vendidos va por IMEI y X sigue en ella, ahora por B.

## Qué pasa con A después

Queda «esperando teléfono». La **siguiente pasada** le reserva otro (o la apunta «sin stock»). No se reparte al momento
(decidido con Imad: opción a).

## Cómo

- **`FilasDAO.soltarReservasPorPuesto(idFilaPuesta, imei, idUsu, ahora)`**, nuevo, `@Transactional(READ_COMMITTED)`:
  1. Lee los ids de las filas A con una consulta (`IMEI_RESERVADO = ?`, `ID_FILA <> ?`, viva, sin marca, sin IMEI, y B viva, no
     cancelada y con ese IMEI).
  2. Para cada una, la bloquea (`SQL_FILA_RESERVA_BLOQUEADA`) y vuelve a comprobar con el bloqueo puesto (reserva = X por
     `NsysDAO.claveCruce`, viva, sin marca, sin IMEI). Si sigue, borra la reserva y apunta. Devuelve cuántas soltó.
  - La parte común con `soltarReserva` (quitar + apuntar) pasa a un método privado con usuario; `soltarReserva` sigue igual
    por fuera (sin usuario).
- **`FilasController.ponerImei`**: tras `PUESTO` y con IMEI no vacío, llama a `soltarReservasPorPuesto`. Es una
  **transacción aparte**, después de guardar B: si fallara, el IMEI de B ya está guardado, se registra el error en el log y
  la petición responde bien igual; la pasada lo arregla como hoy. No va en la misma transacción que el guardado para no
  bloquear dos filas a la vez (dos personas picando IMEIs cruzados podrían bloquearse).
- **Web:** nada de la pantalla cambia. Tras guardar el IMEI ya recarga la lista de filas, así que A sale sin reserva al
  momento. Solo sube el número a **1.5.2** (`package.json`).

## Fuera

- Los IMEI que llegan por otras vías (hoja del Simulador, libro de Amazon, carga del histórico, traspaso): siguen esperando a la
  pasada.
- Avisar en B de que X estaba reservado en otra fila: no (la persona manda; el rastro de A lo cuenta).
- Reservar otro móvil a A al momento: no (opción b, descartada).

## Pruebas

- **`ReservaDAOTest`** (servidor, JDBC simulado):
  - suelta la reserva de la fila A con `PUESTO_EN_OTRA` y el usuario;
  - no toca una A que, con el bloqueo, ya tiene IMEI, otra reserva, está cerrada o tiene marca;
  - sin filas A no escribe nada;
  - la consulta excluye la propia B y exige B viva y no cancelada;
  - va en READ COMMITTED.
- **`FilasControllerTest`**: llama a soltar solo con `PUESTO` e IMEI no vacío (no al quitar el IMEI, no con `CAMBIADA`, no con
  duplicado); si soltar falla, la respuesta es la fila igualmente.
- **Preprod, con datos reales** (sin integración no se da por buena): esperar a que la pasada reserve un móvil a una fila A, picar
  ese IMEI en otra fila B y ver que A queda sin reserva **al instante**, con el apunte «RESERVA_QUITADA — PUESTO_EN_OTRA» y el
  usuario, que la siguiente pasada le reserva otro, y que el móvil **no** sale en la lista de devoluciones del bot. Después,
  deshacer (quitar el IMEI de B). Y un caso en contra: picar el reservado en una fila B **cancelada** y ver que A **no** se suelta
  al momento (lo hará la pasada, como antes). Es la única prueba real de la consulta: los tests del servidor simulan la base de
  datos.
