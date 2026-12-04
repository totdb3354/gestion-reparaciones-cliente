# Grado ID: solo con ID

Fecha: 04/12/2026 · Ramas: `dev_grado_id` en servidor y web; `docs_grado_id` en la raíz.
Decidido con Imad el 04/12, a raíz del IMEI 354768889075556 (grado ID, reservado para un pedido de Amazon).

## Por qué

El grado **ID** cuenta como stock, pero **solo se vende a quien compró grado ID por la web**. El maestro tiene 1101 productos de
grado ID (`CALIDAD_DETALLE = ID`): SKU web `…ID` (`i11128NegroID`), particulares `…IDP`, ninguno de Amazon.

Hoy el ERP no aplica esa regla:

| Caso | Hoy | Problema |
|---|---|---|
| Pedido web que pide ID | La reserva descarta los ID (`Reparto.puestoWeb`), pero los puestos 4 y 7 le dan **un n/a** | Al cliente de ID le puede llegar un móvil que acabe siendo A: **se pierde dinero** |
| Reservado que **pasa a ID** después | La reserva sigue: solo se suelta por F, FD o RMA (`Reservas.motivoParaSoltar`) | Un ID reservado para Amazon o para un pedido web que no es de ID (le pasó al 354768889075556 durante 3 h) |
| Se pone a mano un A, B o C en un pedido de ID | Celda **naranja** («grado: A»), como si lo arreglara el taller | No se ve que es un error |
| Se pone a mano un n/a en un pedido de ID | Celda **amarilla** («N/A») | Parece casi bien |
| Se pone a mano un ID en un pedido web que no es de ID | Celda **naranja** («grado: ID») | El taller no puede convertir un ID en otro grado |
| Lista de móviles propuestos para un pedido de ID | Propone n/a y móviles de otro grado | Invita al error |

A 04/12 no ha habido ningún pedido con un SKU de grado ID desde el corte del 21/11: el fallo no ha costado dinero todavía, pero salta
con el primero.

## La regla

**ID solo con ID**, en los dos sentidos:
- Un pedido que **pide ID** solo acepta un móvil de grado ID. Si no hay ninguno que encaje, la fila se queda **en blanco** («sin
  stock»). Nunca un n/a, un Ms ni otro grado en su lugar.
- Un móvil de grado ID solo va a un pedido que pide ID. Amazon, nunca (ya era así).

**Un pedido pide ID** si alguno de los productos que acepta su SKU (`Aceptacion.aceptaGrado("ID")`) es de grado ID. Basta con uno,
para no arriesgar dinero si algún SKU aceptara ID y otro grado a la vez.

**Un móvil es ID** si su grado que vale (`LoQueVale`, lo del taller si lo hay; si no, NSYS) sin la batería es «ID».

## Qué cambia

### 1. Reserva automática (`Reparto`)

- **Pedido web que pide ID:** solo el puesto 1. Un móvil de grado ID, con el SKU que acepta el pedido, del mismo color y del mismo
  formato (SIM física o eSIM), y en una caja (no en Devolución ni sin caja, igual que hoy el puesto 1 de cualquier grado). Con un
  trabajo del taller abierto, lo de siempre: solo si su SKU está entre los aceptados. Ningún otro puesto: si no hay, en blanco.
- **Pedido web que no pide ID:** como hoy (los ID quedan fuera).
- **Amazon:** sin cambios (los ID quedan fuera).

### 2. Soltar la reserva (`Reservas`)

Se suelta la reserva de una fila cuando el móvil reservado **deja de cumplir la regla**: es ID y el pedido no pide ID, o el pedido
pide ID y el móvil ya no es ID. Motivo: **`NO_VENDIBLE`** (el de F, FD y RMA desde la 1.1.0), porque el bot ya lo trata como salida
de reserva y lo devuelve a su caja si lo había descontado. La regla de devoluciones solo deja «sin destino» los F, FD y RMA: un ID
vuelve a su caja de antes, que es lo que se quiere (cuenta como stock).

Para eso la pasada necesita la aceptación del SKU también de las filas con reserva, no solo de las que esperan: se lee el maestro
para los SKU de las dos. Si el SKU no está en el maestro, no se suelta por este motivo.

### 3. Celda del IMEI y lista de propuestos (`EstadoUnidad`)

Motivo nuevo **`GRADO_ID`**, en **rojo** como los de «otro móvil o no se vende»:

| Se pone (o se reserva) | Pedido | Resultado |
|---|---|---|
| ID | Pide ID | Como hoy (cuadra si el SKU lo acepta) |
| A, B, C, Ms o n/a | Pide ID | `NO_CUADRA` / `GRADO_ID`: «pedido de ID: es A» (n/a: «pedido de ID: es n/a») |
| ID | Web, no pide ID | `NO_CUADRA` / `GRADO_ID`: «es ID: el pedido no es de ID» |
| ID | Amazon | Como hoy: `GRADO_NO_VENDIBLE` |

La comprobación va justo después de modelo y capacidad, antes de la del n/a. Como la lista de propuestos (`Recomendador`) no ofrece
nada que salga `NO_CUADRA`, deja de proponer n/a y otros grados a un pedido de ID, y móviles ID a uno que no lo es, sin tocarla.

**Se puede validar** con «Validar SKU», como `GRADO_NO_VENDIBLE` (decidido con Imad el 04/12): por si alguna vez se decide a propósito
dar otro móvil a un cliente de ID (p. ej., sin ningún ID en stock). La validación vale solo para ese IMEI, como siempre.

- Servidor: `GRADO_ID` entra en `AvisoImei.MOTIVOS_SKU` (si no, «Validar SKU» da 409). Se actualizan los comentarios que enumeran
  los motivos de SKU (`CambioImei`, `FilaVista`, `FilasController`). El libro de ventas (`ComprobadorLibro`) solo mira Amazon, donde
  `GRADO_ID` no sale nunca (un ID en Amazon es `GRADO_NO_VENDIBLE` y ningún SKU de Amazon pide ID): no se toca.
- Web (`filas.ts`): `GRADO_ID` entra en `MOTIVOS_ROJOS` y en `MOTIVOS_SKU`, con sus textos corto y largo. La etiqueta RESERVADO de
  Stock de teléfonos usa el mismo aviso: sale roja sin más cambios.

**Sin cambios:** Stock de teléfonos (el ID sigue contando como stock), el bot, la regla de devoluciones, Amazon.

## Fuera de esta versión

- **Bot que no devuelve (segundo fallo del 04/12).** Si un reservado sale de «Pedidos realizados» y el bot lo vuelve a descontar
  entre dos lecturas de NSYS, el ERP no ve esa entrada y, al soltar la reserva, `ReglaDevoluciones` no lo devuelve ni avisa
  (comprobación de ±30 min de `entradaPedidos`). Va en una versión aparte, con una pasada de prueba de la lista de devoluciones con
  datos reales en preprod antes de encenderla.
- **Los móviles atascados del 04/12** (4 por ese fallo, 3 con grado F y 2 por mirar) se recolocan a mano en NSYS.

## Pruebas

**Servidor:**
- `RepartoTest`: pedido de ID con un ID exacto → puesto 1; con un ID de otro color, en Devolución o de otro formato → en blanco; con
  un n/a del mismo color y un A exacto de color → en blanco (no 4 ni 7); pedido que no pide ID con un ID → en blanco o el siguiente
  que encaje; Amazon con un ID → como hoy.
- `ReservasTest`: reservado que pasa a ID en un pedido de Amazon o web sin ID → `NO_VENDIBLE`; reservado ID que deja de ser ID en
  un pedido de ID → `NO_VENDIBLE`; ID en pedido de ID → sigue; SKU desconocido → no se suelta por esto.
- `EstadoUnidadTest`: las cuatro filas de la tabla del punto 3, y que un n/a en pedido de ID da `GRADO_ID` y no el aviso de n/a.
- `RecomendadorTest`: un pedido de ID solo propone ID; uno web sin ID no propone ID.
- `DevolucionesTest` / `ReglaDevolucionesTest`: una salida `NO_VENDIBLE` de un ID se devuelve a su caja (no «sin destino»).

- `ValidacionControllerTest`: validar una fila con `GRADO_ID` → OK (no 409); la celda queda validada para ese IMEI.

**Web:** `filas.test.ts`: `GRADO_ID` en rojo, con sus textos, y con «Validar SKU».

**Preprod:** un pedido de ID de prueba (SKU `…ID` real) con un ID en stock y sin él; un reservado al que se le cambia el grado a ID.

## Versión

**1.3.1** si sale después de la 1.3.0 (Simulador); **1.2.2** si sale antes. Arregla la reserva y el aviso de un caso que ya existía.
Sin migración ni ajustes nuevos. La web sube el número.
