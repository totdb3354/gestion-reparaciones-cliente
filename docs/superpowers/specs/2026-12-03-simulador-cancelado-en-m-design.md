# 1.3.0 — Simulador: «cancelado» en la columna M es como si la línea no estuviera

Fecha: 03/12/2026 · Rama: `dev_simulador_cancelado_m` (servidor y raíz; la web solo sube el número).
Decidido con Imad el 03/12, después de que el equipo de B2B montara su script de cancelaciones.

## Por qué

Cuando Geekmarket quita un teléfono de un pedido abierto, el script de B2B ya no solo tacha la línea en «Registro actividad»: ahora
escribe además **«cancelado» en la columna M** («Rectifica a factura (si procede)», donde suelen poner OK cuando el teléfono se
envió). Reglas del script:
- Si la M ya tiene OK, no escribe y avisa en la hoja («YA TENÍA OK: revisar si ya se envió»).
- Si la M tiene otro texto, lo sustituye por «cancelado» y guarda el texto anterior en una nota de la celda.
- Si la M está vacía o ya pone «cancelado», escribe «cancelado».

Hoy el ERP solo lee la L (cabecera «IMEI»), así que no se entera: la línea sigue pendiente y su teléfono sigue reservado (con al-bot,
en «Pedidos realizados»). Además, con el tiempo esas líneas se borran de la hoja.

**Decisión:** una línea con cancelación en la M **cuenta como si ya no estuviera en la hoja**. Así el ERP hace hoy lo mismo que hará
cuando la borren, y al borrarla no pasa nada más.

## Qué hace el ERP

**Lectura.** «Registro actividad» suma una columna **opcional**, «Rectifica a factura (si procede)». Se busca sin distinguir saltos
de línea ni espacios repetidos en la cabecera (se compara con los espacios en blanco juntados en uno). Si la columna no está, todo
sigue como hoy y no sale ningún aviso.

**Qué es cancelación en la M:** solo lo que **empieza por «cancel»** (cancelado, cancelada…), sin distinguir mayúsculas ni tildes
(`SincroSimulador.esCancelacionEnM`). Es lo que escribe el script de B2B. «OK», vacía o cualquier otro texto: la M no dice nada y la
línea se trata como hoy. **«NO», «No procede» o «anulado» no cuentan en la M**, aunque sí en la L. Lo decidió Imad el 04/12, tras
la revisión final: la M es «Rectifica a factura (si procede)», y un «NO» ahí quiere decir «no hay que rectificar la factura».

**Una línea con la M cancelada se ignora al comparar, sea lo que sea su L** (vacía, texto, cancelación o IMEI). Su pedido sigue
contando como presente en la hoja: si ese pedido tiene más líneas, se emparejan como siempre; si todas sus líneas están canceladas
en la M, el pedido no se da por «ya no sale», sino por presente sin líneas, de modo que sus filas cerradas también se miran.
La ventana de lectura (primera fila leída, pedido cortado, fecha más antigua) y la lista de pedidos cuyas filas se piden a la base
se calculan con **todas** las líneas, también las canceladas en la M. Un pedido nuevo con todas sus líneas canceladas no entra.

Lo que pasa con cada fila del ERP es lo que ya pasa cuando una línea desaparece:

| La fila del ERP | Resultado |
|---|---|
| Pendiente, con reserva o sin ella | Se cierra sin IMEI: «Ya no está en el Simulador» (oculta por defecto desde la 1.2.0). Su reserva se suelta como `CANCELADA` y, si el bot la había pasado a «Pedidos realizados», el bot la devuelve. |
| Cerrada con IMEI | Se le quita el IMEI (sigue cerrada) y se apunta. El bot cuenta el teléfono como salido de su fila y lo devuelve si fue él quien lo descontó; si no, se queda donde está, como hoy al borrar una línea. |
| Cerrada sin IMEI | Nada; ya está así. |

**Dos lecturas seguidas.** Como al borrar una línea, cerrar una pendiente o quitar el IMEI solo se aplica si la línea también estaba
cancelada en la lectura buena anterior. Hay unos 5-10 minutos de margen: una cancelación puesta por error y quitada enseguida no
suelta nada.

**Vuelta atrás en la hoja.** Si alguien borra el «cancelado» de la M **antes de la segunda lectura**, no ha pasado nada. **Después**,
la línea vuelve a contar como presente, igual que una línea borrada que se vuelve a pegar. Las filas cerradas sin IMEI no se
emparejan (`SincroSimulador`, paso 3), así que la línea entra como **fila nueva** detrás de las del pedido: pendiente (y se puede
volver a reservar), o cerrada con su IMEI si la L lo tiene. La fila vieja queda como «Ya no está en el Simulador». No se añade nada
nuevo para esto.

**Sin cambios:**
- La L se lee como hoy: un IMEI cierra la línea, una cancelación la marca CANCELADO, cualquier otro texto la deja pendiente.
- El OK de la M no se lee ni se usa.
- No cambian la web, el bot ni la regla de devoluciones. Solo cambia qué líneas cuentan como presentes en la hoja.

## Límites conocidos

- **Lo que ya está escrito en la hoja.** El script de B2B ya escribía «cancelado» en la M antes de esta versión. Al desplegar, todas
  esas líneas dentro de lo leído se aplican de golpe en la segunda lectura. Hay que contarlas antes, en el guion de producción.
- **Una marca puesta a mano no frena la M.** Una fila con una marca manual también se cierra si su M está cancelada, igual que al
  borrar la línea. La cancelación por la L, en cambio, respeta esas marcas.
- **Si la cabecera de la M no coincide** (renombrada, con otra tilde…), la M no se lee y no sale ningún aviso. El log del servidor
  dice, al arrancar y cada vez que cambia, si la columna se encontró.

- **Pedido con dos líneas del mismo SKU.** Las líneas se identifican por pedido, SKU y orden entre las de ese pedido y SKU. Si se
  cancela en la M una de dos líneas pendientes con el mismo SKU, puede cerrarse la fila del ERP de la otra. El resultado es el
  mismo: una reserva suelta y una viva. Las cerradas con IMEI no tienen este problema, porque antes se emparejan por su IMEI.
- **Teléfono asignado a mano.** Si un teléfono se tecleó en la L sin que el bot lo descontara (no venía de una reserva), el bot no
  lo devuelve. Queda la fila cerrada sin IMEI y el apunte en su historial. Es lo mismo que pasa hoy al borrar una línea.
- **El bot y el Panel.** Al devolver, el bot del PC del stock no devuelve un teléfono que ve vendido en el Panel de Control
  (`VENDIDO_PANEL`). Hay que ver en preprod qué hace con un teléfono del Simulador cuya línea sigue en la hoja con la M cancelada.

## Pruebas

**Servidor (unitarias, `SincroSimuladorTest`):**
- Pendiente con la M cancelada en dos lecturas → se cierra sin IMEI. Con una sola lectura → nada.
- Cerrada con IMEI y la M cancelada → `quitarImei`. Con la L con IMEI y la M vacía, «OK» u otro texto → como hoy.
- Pedido con todas sus líneas canceladas en la M → sus filas se cierran o pierden el IMEI (no se toma por un pedido cortado o
  fuera de la ventana).
- Dos líneas del mismo SKU, una cancelada en la M → se cierra una fila y la otra sigue.
- La M vuelve a vacía después de aplicarse → entra una fila nueva (pendiente, o cerrada con el IMEI de la L) y la vieja no se toca.
- La M cancelada en una línea de un pedido nuevo (todas canceladas) → no entra.

**Lectura (`LecturaSimuladorTest` o el de `ClienteSheets`):**
- Cabecera de la M con salto de línea o espacios dobles → se encuentra.
- Hoja sin la M → se lee como hoy.

**Preprod (guion aparte):** líneas reales con el «cancelado» puesto en la M de la copia de la hoja de preprod:
- una pendiente con reserva;
- una cerrada con IMEI que el bot había descontado;
- un pedido con todas sus líneas canceladas.

Ver las dos lecturas, el «Ya no está en el Simulador» y lo que hace el bot en su vuelta.

## Versión

**1.3.0** (el servidor cambia lo que hace con la hoja). La web solo sube el número, porque toda versión que va a producción lo sube.
Sin migración ni ajustes nuevos.
