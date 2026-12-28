# «Sale hoy a las…»: horas extra o salir antes en el panel de carga — diseño

- **Fecha:** 28/12/2026. Diseño hablado y aprobado por partes con el responsable de IT.
- **Versión:** **1.20.0** (reservada el 28/12; el número final lo fija el orden de salida).
- **Estado:** programado en las ramas `dev_salida_dia` del servidor y de la web, pendiente de preprod. Diseño, prototipo y plan aprobados el 28/12, ampliados el mismo día con la **burbuja nueva
  de la fila del panel** (§8.2, D9-D12: lo hecho hoy por pieza o tarea, con el Tooltip del ERP), con el prototipo al día en
  `a946bad5` (`htmlBurbuja`) y las tareas 10 y 11 del plan.
- **Parte de:** el panel «Carga de técnicos» de Asignaciones (spec
  [`2026-12-17-carga-por-puntos-design.md`](2026-12-17-carga-por-puntos-design.md) §11) y el horario por técnico (spec
  [`2026-12-15-horario-por-tecnico-design.md`](2026-12-15-horario-por-tecnico-design.md)). Es lo contrario de los días que no
  viene (§17 de la carga por puntos): en vez de quitar un día entero, cambia la hora de salida de un día.
- **Prototipo:** [`assets/2026-12-28-salida-del-dia-prototipo.html`](assets/2026-12-28-salida-del-dia-prototipo.html)
  (aprobado el 28/12; técnicos y valores inventados). La burbuja nueva de la fila es su `htmlBurbuja`, con los datos de
  `HECHO` y `PEND`.

## 1. Por qué

El 100 % de cada técnico en el panel de carga sale de las horas de su horario de hoy:
**100 % de hoy = objetivo × horas de hoy ÷ 8** (con el nivel o la mediana del taller si no tiene objetivo; spec 1.18.4 §9).

Hay técnicos con jornada reducida que, por temporadas, se quedan horas extra varios días seguidos, y a veces solo se sabe el
mismo día. Con el horario normal su barra sale llena antes de tiempo y quien reparte no ve cuánto trabajo les cabe de verdad.
Lo mismo al revés: si alguien se va antes (médico, un recado), su barra sale más vacía de lo que es.

Lo que se quiere es **una ayuda visual para repartir a ojo**: que la barra de hoy esté hecha sobre las horas reales del día.

## 2. Decisiones

| # | Decisión |
|---|---|
| D1 | **Solo el panel de carga.** Las horas marcadas cambian la barra de hoy y nada más: ni jornadas, ni nivel, ni racha, ni objetivo, ni estadísticas (del técnico o del equipo), ni el reparto automático de glass. Guardar no rehace ningún mes |
| D2 | Se marca desde el **propio panel**, con un botón de reloj en la fila de cada técnico |
| D3 | Se dice como **«Sale a las…»** (hora de salida). Las horas salen con la regla de siempre: salida − entrada, menos 30 min de comida si pasa de 6 h |
| D4 | Sirve para **quedarse más y para irse antes**: cualquier salida posterior a su entrada |
| D5 | Solo lo marcan **RENDIMIENTO y ADMIN**. La etiqueta «hasta 18:00» de la fila la ve todo el que ve el panel (también LOGÍSTICA) |
| D6 | **Solo hoy** o **hasta un día**: desde hoy hasta esa fecha, sus días laborables (máximo 31 días) |
| D7 | Se guarda en una **tabla nueva** `Salida_dia`, una fila por técnico y día; migración solo aditiva |
| D8 | Lo que se haga en horas extra **sigue contando** como hasta ahora: suma en lo que genera el taller y en la barra verde de hoy, pero no en el nivel, la racha ni el objetivo (lo guardado pasados 15 min de su salida normal ya va aparte, `Jornadas.esExtra`). Si sale antes, su día sigue valiendo las horas de su horario, así que ese día su ritmo baja. Corregido el 28/12: el texto de antes decía que el nivel subiría, y no es así |
| D9 | **La burbuja de la fila cambia** (§8.2): deja de ser el `title` del navegador y pasa a ser el Tooltip del ERP, con el estilo de la de «Trabajos» del maestro de IMEIs. «Hecho hoy» pasa a ser **lo que el técnico ha guardado hoy, contado por pieza o tarea** («3 Batería», «4 Chasis»…), una línea cada una; «Pendiente» sigue por tipo de asignación, una línea cada uno. La ven todos los que ven el panel; los puntos, solo RENDIMIENTO, como ahora. En el móvil no hay burbuja, como ahora |
| D10 | Los recuentos salen de los **mismos eventos que ya lee la carga en puntos de hoy**, en la misma pasada: ninguna consulta nueva. En «Pedidos» cuentan solo los IMEI con cliente, el mismo filtro que los puntos hechos de Pedidos |
| D11 | Etiquetas, agrupación y orden **fijos** (tabla del §8.2): abrir, cerrar y abrir y cerrar van en «Abrir y cerrar»; pulido y «pulir», en «Pulido»; los tres «otro», en «Otro», con detrás los detalles conocidos («Otro · altavoz»), nunca el texto libre. Cada pieza o tarea guardada cuenta 1, dé los puntos que dé |
| D12 | Si la carga en puntos falla (se usa la fórmula de antes), **no hay recuentos**: «Hecho hoy» dice «no se pudo contar ahora» y el panel sigue igual que hoy en ese caso. No se dice «nada todavía», que sería mentira |

## 3. La tabla

```sql
CREATE TABLE IF NOT EXISTS Salida_dia (
    ID_TEC     INT      NOT NULL,
    FECHA      DATE     NOT NULL,
    SALIDA     TIME     NOT NULL,
    CREADO_POR INT      NULL,                              -- ID_USU de quien lo marcó
    CREADO_AT  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_salida_dia_fecha (FECHA),
    CONSTRAINT FK_SALIDA_DIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
```

- Migración `sql/migracion-salida-dia.sql` (solo `CREATE TABLE IF NOT EXISTS`) y la misma tabla en `sql/crear_bd.sql`.
- Volver a marcar un día sustituye la fila (`CREADO_POR` y `CREADO_AT` pasan a ser los del último cambio).
- Los días pasados se quedan en la tabla como historial; nada los lee para calcular.
- Vuelta atrás: volver a la versión anterior del servidor y de la web. La tabla puede quedarse (nadie la lee) o borrarse con
  `DROP TABLE Salida_dia`.

## 4. Las horas de hoy en el panel

- `CargaAsignacionesService.Estado` lleva también las salidas de hoy (`Map<Integer, Salidas.Marca>`: la hora y quién la
  marcó), leídas en `cargar()` con `AusenciaDAO.salidasEl`, como los ausentes. Si la consulta falla, se sigue **sin
  salidas** (todos con su horario) y queda un `warn` en el log, como con los días que no viene.
- En `ReparacionController.getCargaTecnicos`, las horas de hoy de un técnico (`Estado.horasHoy`) son:
  - con salida marcada hoy y franja en su horario de hoy: `Horario.horas(new Franja(entrada de hoy, salida marcada))`;
  - si no: `horario.horasDe(dia)`, como ahora.
- Esas horas entran en todo lo que el panel calcula con las horas de hoy: los % de «Pedidos» y «Total»
  (`CargaTecnicos.calcularDia`), el % hecho y el 100 % en puntos (`RendimientoService.cargaDeHoy`: objetivo, nivel o
  mediana × horas ÷ 8).
- **No** las usa el reparto automático de glass (`GlassController`, horas de la semana), ni nada de Rendimiento o
  Estadísticas (`Jornadas`, `CalibracionDias`, `IgualacionGlass`), que siguen leyendo solo el horario.
- **Ausente gana:** si ese día está marcado como que no viene, la fila sale «Ausente» como ahora y la salida se ignora. Si se
  quita la ausencia, la salida vuelve a valer.
- Si la salida marcada ya no es posterior a la entrada de hoy (le cambiaron el horario después), se ignora y valen las horas
  de su horario.

Ejemplo (técnico que entra a las 8:30, objetivo 18 puntos):

| Sale a las | Horas | 100 % de hoy |
|---|---|---|
| 14:30 (su salida normal) | 6 h | 18 × 6 ÷ 8 = 13,5 puntos |
| 17:00 | 8 h | 18 puntos |
| 18:00 | 9 h | 20,25 puntos |
| 12:30 (se va antes) | 4 h | 9 puntos |

### 4.1 Lo que viaja en la fila del panel

`CargaTecnicosRespuesta.FilaCarga` suma dos campos, que se rellenan igual en los dos alcances:

- `salidaHoy` (`"18:00"` o `null`): la salida marcada que vale hoy (no se manda si se ignora por ausente o por no cuadrar con
  la entrada).
- `salidaHoyPor` (nombre de quien la marcó; `null` sin salida o si esa persona ya no existe).

`horasHoy` ya viaja y pasa a ser las horas con la salida marcada. Detrás de estos dos va un tercero, `hechoPorTarea`, para la
burbuja nueva de la fila (§8.2.3).

## 5. La API

Nueva `SalidaDiaController` en `/api/tecnicos/{idTec}/salidas`, `@PreAuthorize("hasAnyRole('ADMIN','RENDIMIENTO')")`.

**`GET`** → lo que pinta la ventanita:

```json
{
  "hoy": "2026-12-28",
  "entradaHoy": "08:30",          // null si hoy no tiene franja
  "salidaNormalHoy": "14:30",     // null si hoy no tiene franja
  "dias": [                        // sus días laborables de hoy a hoy + 31, para el «Hasta el…»
    { "fecha": "2026-12-28", "entrada": "08:30", "salidaNormal": "14:30" }
  ],
  "marcadas": [                    // de hoy en adelante (hasta un año), por fecha
    { "fecha": "2026-12-28", "salida": "18:00", "por": "Nombre" }   // por: null si esa persona ya no existe
  ],
  "saltados": []                   // vacío salvo en la respuesta de un PUT que marca
}
```

Un día es laborable para él si es de lunes a viernes, no festivo (`CalendarioLaboral`), tiene franja en su horario de esa
fecha y no está marcado como que no viene.

**`PUT`** con `{ "salida": "18:00", "hasta": "2027-01-04" }` para marcar, o `{ "quitar": ["2026-12-29"] }` para quitar (un
día, varios o todos los marcados). Responde lo mismo que el `GET`; al marcar, `saltados` trae los días laborables del rango
que no se marcaron porque la salida no es posterior a su entrada (`{ "fecha": "2026-12-30", "entrada": "15:00" }`). Los no
laborables no se listan: simplemente no entran.

Al marcar, para cada día laborable de hoy a `hasta`:
- si `salida` es su salida normal de ese día → se borra la fila si la había (no se guarda «lo normal»);
- si `salida` no es posterior a la entrada de ese día → no se marca, va a `saltados`;
- si no → se inserta o se sustituye.

Validación (sin escribir nada; todo es 422 menos lo primero):
- `idTec` de un técnico activo; si no, **404** «No existe ese técnico o no está activo.» (también en el `GET`);
- `salida` en cuartos de hora (los mismos pasos que la ventana del horario), de 06:00 a 21:00, las dos incluidas: «La salida va
  en cuartos de hora, de 6:00 a 21:00.»; el combo solo ofrece en punto y y media, más su salida normal y la ya marcada hoy;
- **su salida normal de hoy vale siempre,** aunque no cumpla esa regla (el horario admite cualquier hora): es volver a lo normal.
  Con `hasta`, si otro día laborable del rango sale a otra hora, ahí sería una salida marcada y es 422, con el mismo texto;
- `hasta` entre hoy y hoy + 31 días: `«Hasta» tiene que ser de hoy a 31 días.`; sin `hasta`, solo hoy;
- `quitar`: fechas de hoy en adelante («Solo se pueden quitar días de hoy en adelante.») y ninguna vacía («Falta una fecha.»).
  Un día sin marca se ignora;
- `salida` y `quitar` a la vez: «O una salida o días a quitar, no las dos cosas.»; ninguno de los dos, o `quitar` sin días:
  «Falta la salida o los días a quitar.».

Todo el `PUT` va en una transacción, con su línea del Log, en READ COMMITTED: lee antes de escribir y, con el aislamiento por
defecto, MariaDB daría el error 1020 si otra persona cambia la misma fila a la vez. Las filas se escriben por fecha, mezclando las
que se ponen y las que se borran, para que dos guardados a la vez no se bloqueen entre ellos. Deja una línea en el Log, tipo `SALIDA_DIA`, con el texto de lo cambiado, por ejemplo
«Salida de Técnico 2: 18:00 el 28/12, 29/12, 30/12 (3 días)» o «Salida de Técnico 2: quitada el 29/12». Si no cambia nada, no
escribe Log.

Sin `Idempotency-Key`, como el `PUT` de los días que no viene: repetirlo deja lo mismo (marcar pone un valor, quitar borra) y
la segunda vez no cambia nada ni escribe Log.

Como toda escritura de `/api/tecnicos` que termina bien, avisa en directo (`AvisoEscriturasTallerFilter`): los paneles de las demás
pantallas vuelven a pedir la carga en ese momento.

## 6. La ventana «Sale hoy a las…»

### 6.1 En la fila del panel

- Con **RENDIMIENTO o ADMIN**: un botón de reloj (icono `Clock` de lucide, 24 × 24, `aria-label="Salida de hoy de {nombre}"`) a
  la derecha de la fila, **fuera** del botón de la fila (no se anidan botones): pulsar la fila sigue abriendo sus
  asignaciones; el reloj abre la ventana. Si tiene salida marcada hoy, el reloj va en el azul de los botones activos.
- No sale el reloj si hoy no viene (fila «Ausente») ni si hoy no tiene horario (`sinJornada`): queda su hueco vacío, para que
  las columnas cuadren.
- Con salida marcada hoy, bajo el nombre, en pequeño: **«hasta 18:00»** (o «hasta 12:30»), visible para todo el que ve el
  panel.
- La burbuja de la fila cambia la línea de la jornada: «Jornada de hoy: 9 h (sale a las 18:00, marcado por {nombre})». Sin
  salida marcada, como ahora. (La burbuja entera cambia en esta versión: §8.2.)

### 6.2 La ventana

Diálogo del ERP (`Dialog`, como `HorarioDialog`), título «Salida de {nombre}», subtítulo «Hoy entra a las 8:30 y sale a las
14:30. Solo cambia su carga del panel; no toca su rendimiento ni las estadísticas.»

- **Sale a las:** `ComboNavy` con las horas en punto y y media, desde la primera que llegue a su entrada de hoy + 30 min
  hasta las 21:00, y su salida normal y la ya marcada hoy si no caen en ellas (entra a las 8:15 → 9:00, 9:30…, con 14:15 en su
  sitio). Cada opción lleva sus horas («18:00 · 9 h»; la normal, «14:30 · su salida») y la lista se abre en la elegida. Viene
  puesta la salida marcada de hoy o, si no hay o ya no es posterior a su entrada, su salida normal. El foco de la lista empieza
  también en la elegida, y esta sigue en la lista aunque los datos cambien. Al lado, en gris, las horas que salen: «= 9 h hoy (normal: 6 h)». Volver a la hora que venía puesta es no elegir nada.
- **Para:** dos opciones con el grupo de dos botones de `HorarioDialog` («Como el taller | Horario propio»): «Solo hoy» |
  «Hasta el…». (No el `TogglePill` de shared, que navega entre rutas.) Con «Hasta el…», un `ComboNavy` con sus días
  laborables de mañana en adelante (lista `dias` del `GET`, sin hoy), con texto «mar 29/12», «mié 30/12»…; viene puesto su
  último día laborable de esta semana; si ya no le queda ninguno (los viernes), el último de la semana siguiente; si tampoco, el
  próximo que tenga. Sin ningún día después de hoy, «Hasta el…» está apagado.
- **Resumen** bajo los controles, antes de guardar: «Se marcarán 3 días hasta las 13:00: 28/12, 29/12, 31/12.» y, si hay,
  «Vuelve a su salida normal: 04/01.» y «No se marca el 30/12: entra a las 15:00.». Si no hay nada que hacer, «No cambia nada.»
  Desde 8 fechas no se nombran una a una, ni aquí ni en el aviso, la confirmación o lo quitado: «Se marcarán 23 días
  laborables, del 28/12 al 28/01, hasta las 18:00.» («laborables» solo en lo que se marca o se salta; lo ya marcado puede
  haber pasado a festivo).
- **Días marcados** (de hoy en adelante): lista con «mar 29/12 · hasta 18:00 · {quién}» (el de hoy dice «hoy») y una ✕ («Quitar
  el 29/12») en cada uno; debajo, **Quitar todos** con confirmación (`ConfirmDialog`, «¿Quitar todos los días marcados?»):
  se quitan los días que enseñaba al abrirse, aunque mientras cambie la lista. Sin días: «No tiene días marcados.»
- **Guardar** (primario) y **Cancelar**. Guardar con la salida normal y «Solo hoy» quita la de hoy si la había. Si no hay nada
  que guardar, el botón dice «Sin cambios» y está apagado. Se manda siempre con fecha: con «Solo hoy», `hasta` es el `hoy` del
  `GET`. Así, si en el servidor ya es otro día, responde 422 en vez de marcar un día que no se ha visto,
  y la ventana dice «Ya es otro día: vuelve a elegir la hora.» (si el día nuevo no tiene horario, «No se pudo guardar la salida.»).
- **«Guardar» solo manda lo que se ha elegido o se veía al elegir,** aunque los datos cambien con la ventana abierta (otra persona
  marca o quita):
  - en «Solo hoy», sin elegir una hora no hay cambios, tampoco para quitar una marca de hoy que ya no vale (sale en la lista, con
    su ✕);
  - «Hasta el…» se queda con la hora y el día que se veían al pulsarlo, o con los elegidos después. Si esa hora ya no es la que se
    enseña, vuelve a «Solo hoy». Si el día sale de la lista, vale el último que quede antes, nunca uno posterior; si no queda
    ninguno, «Solo hoy»;
  - una hora elegida que deja de ser posterior a la entrada se olvida; pasada la medianoche, se empieza de cero.
- **Si hoy no se puede marcar** (tiene franja, pero hoy no está en `dias`), lo dice en vez del resumen: «Hoy no se puede marcar: es
  festivo, fin de semana o un día que no viene.» No sale «= … h hoy». Con «Hasta el…» se pueden marcar los días siguientes: el
  resumen va debajo del aviso.
- **Al guardar** se cierra la ventana; al quitar, sigue abierta. Mientras se guarda o se quita no se puede cerrar (ni con Escape, la
  ✕ de la ventana, «Cancelar» o pulsando fuera). La carga se vuelve a pedir (la regla general tras cualquier
  escritura), así que la barra se recalcula en el momento, y la respuesta del `PUT` pasa a ser lo que enseña la ventana.
- **Lo hecho:** al guardar, un `AvisoBreve`: «Guardado: hasta las 18:00 el 28/12, 29/12, 30/12» (con «; vuelve a su salida normal
  el 04/01» si toca) o «Guardado: vuelve a su salida normal». Al quitar se dice dentro de la ventana, junto a «Días marcados»:
  «Quitado: 29/12», «Quitados: 28/12, 29/12», y si está el de hoy, «. Hoy vuelve a su salida normal.»; se va al cambiar algo. No
  es un `AvisoBreve` porque, con la ventana abierta, un clic en el aviso pasa a lo que hay debajo.
- **Errores**, en línea y sin cerrar la ventana: el texto del servidor (422), «Ese técnico ya no está activo.» (404) o «No se pudo
  guardar la salida.» (el resto; sin red sale además el aviso de siempre). El mensaje se va al cambiar la hora, la opción o el
  día. Mientras se guarda o se quita, «Guardar», las ✕ y «Quitar todos» están apagados. Si no se pueden leer sus datos, «No se
  pudieron cargar sus horas de hoy.» (o «Ese técnico ya no está activo.» si es un 404); si hoy no tiene franja, «Hoy no tiene
  horario.». En los dos casos, y mientras carga, hay un botón «Cerrar».
- **Al abrir**, el foco va a la ventana, no a su ✕: un Intro despistado no la cierra. Tab va a lo primero de dentro.

- **Encima del panel:** con una ventana abierta, el panel de carga sube a `z-[55]` en el escritorio (se ve por encima de
  las ventanas). Con **esta** ventana no sube: se queda en su capa normal, detrás del fondo oscuro, para no tapar su lado
  derecho a 1280 px. La ventana va en la capa de todas (`z-50`), así que sus combos y su confirmación salen encima.
- **Al quitar cualquier día** (✕ o «Quitar todos») se vuelve a «Solo hoy»: así «Guardar» no ofrece volver a marcar lo quitado ni
  quitar los demás días. Si se ha quitado el de hoy, la hora vuelve además a su salida normal y el botón dice «Sin cambios»; si
  no, la hora elegida se queda. Igual si el quitado falla: puede haberse quitado y perderse la respuesta.
- **Al cerrar**, el foco vuelve al reloj pulsado o, si se abrió con otra ventana abierta, al campo que lo tenía en ella; si ya
  no está (el técnico pasó a ausente, por ejemplo), va al botón de minimizar el panel.
- **Sin congelar:** el panel congela sus datos mientras el ratón está encima. Tras guardar o quitar no se congela, esté donde esté
  el ratón, hasta pintar la primera carga pedida después de ese guardado; si esa falla, hasta la siguiente que llegue. Una carga
  pedida antes de guardar se descarta.

**En el móvil:** el reloj va en la fila del panel igual, con zona de toque de 44 px (`max-md:`); la ventana se abre a
pantalla completa como `HorarioDialog` (`max-md:h-dvh max-md:w-screen max-md:rounded-none`), con los combos a todo el ancho y,
como «Solo hoy» y «Hasta el…», de 44 px de alto.
Ningún ancho fijo nuevo sin su `max-md:`.

## 7. Casos raros

1. **Salida marcada y luego «no viene» ese día:** gana «no viene» (§4). Al quitar la ausencia, la salida vuelve.
2. **Cambio de horario después de marcar:** la salida se queda; se usa la entrada del horario nuevo; si ya no es posterior,
   se ignora (§4).
3. **Se marca con trabajo ya hecho:** el % hecho se recalcula sobre las horas nuevas; si se va antes puede pasar del 100 %, y
   es correcto.
4. **Dos personas a la vez:** gana el último guardado, día a día; las dos quedan en el Log. Las demás pantallas vuelven a
   pedir la carga con el aviso en directo (§5).
5. **Falla la consulta de salidas:** el panel sale con el horario normal (§4) y un `warn` en el log del servidor; la ventana
   dice «No se pudieron cargar sus horas de hoy.».
6. **Medianoche:** al día siguiente vale la salida de ese día, si la hay. No hay que borrar nada. Con la ventana abierta desde
   antes, guardar «Solo hoy» da 422 («Hasta» ya es ayer); la ventana lo dice y empieza de cero con el día nuevo.
7. **Técnico borrado:** sus salidas se van con él (`ON DELETE CASCADE`). Un técnico dado de baja (inactivo) no sale en el
   panel; sus salidas futuras se quedan sin usarse.
8. **Sin red al guardar:** el aviso de siempre del ERP y, en la ventana, «No se pudo guardar la salida.»;
   con la transacción, no queda nada a medias.

## 8. También en esta versión

### 8.1 La vuelta atrás de la 1.18.4

- `sql/vuelta-atras-objetivo-racha.sql`: la cabecera dice que se vuelve a «la 1.18.2»; pasa a «la 1.18.3 (o la versión
  anterior a la 1.18.4 que haya)». Y una línea: «Si `OBJ_PESO_MEJOR` ya no está en 25 (se cambió en Objetivos), el `UPDATE`
  no lo toca: se queda el valor que se eligió». Solo comentarios; no cambia el SQL.

### 8.2 La burbuja nueva de la fila del panel (lo hecho hoy por pieza o tarea)

Aprobada el 28/12 con el responsable de IT; prototipo al día en `a946bad5` (`htmlBurbuja`, datos `HECHO` y `PEND`).

**Por qué.** Hoy la burbuja de la fila es el `title` del navegador: «Pendiente: 3 normales — Hecho hoy: 2 normales», la
jornada, los puntos y «Click: ver sus asignaciones», en una sola caja de texto. «Hecho hoy» cuenta asignaciones cerradas
hoy, y eso no le dice nada a quien reparte: para saber qué ha hecho cada uno se va al historial. Lo que sirve es lo que ha
guardado hoy, por pieza o tarea.

#### 8.2.1 Qué enseña

De arriba abajo, como el prototipo:

1. **Cabecera**: el nombre a la izquierda, en negrita; a la derecha, más suave, el alcance del panel con sus dos %
   redondeados: «Total 65 % · 37 % hecho» o «Pedidos 50 % · 20 % hecho» (comprometido = hecho + pendiente, como la cifra de
   la fila).
2. **HECHO HOY**: una línea por pieza o tarea, con la cantidad en su propia columna, en negrita y alineada a la derecha, y la
   etiqueta al lado: «3 Batería», «4 Chasis», «1 Otro · altavoz» (el detalle, más suave). Sin nada: «nada todavía». Sin
   recuentos (D12): «no se pudo contar ahora».
3. **PENDIENTE**: una línea por tipo de asignación abierta, con las etiquetas y el orden de siempre (`ETIQUETAS` de
   `carga.ts`: normales, chasis, por cerrar, glass, en espera de pieza), sin ceros: «2 normales», «1 en espera de pieza».
   Sin nada: «nada asignado».
4. Una raya fina y, debajo, la **jornada de hoy** («Jornada de hoy: 9 h (sale a las 18:00, marcado por …)» o «… (horario
   propio)», §6.1) y, **solo con RENDIMIENTO**, las dos líneas de puntos de siempre («Puntos: … hechos + … estimados» y
   «100 % = …»). Si no hay ninguna de esas líneas, no hay raya.
5. **«Click: ver sus asignaciones»**, en pequeño y más suave, solo si la fila se pulsa (LOGÍSTICA).

Variantes:
- **No viene hoy**: cabecera con «no viene hoy»; sin secciones; bajo la raya, «El reparto automático de glass no le da nada
  hoy.» y «Se le puede asignar a mano.» (lo de siempre); la pista del clic si la fila se pulsa.
- **Sin jornada hoy**: cabecera con el mismo texto pequeño de la fila, «no trabaja hoy» (horario propio) o «sin jornada hoy»
  (el del taller); sin secciones ni raya; la pista del clic si la fila se pulsa. (El prototipo pone «hoy no trabaja» en los
  dos casos; se usa el de la fila para que digan lo mismo.)

El conmutador **«Pedidos | Total»** cambia lo que cuentan las dos secciones: cada alcance trae sus recuentos.

#### 8.2.2 Cómo se ve

- El **Tooltip del ERP** (`@/shared/ui/tooltip`, Radix) con el estilo de la burbuja de «Trabajos» del maestro de IMEIs
  (`CeldaTrabajos`): fondo `foreground`, texto claro, 12 px, `max-w-[380px] text-left leading-snug`. Títulos de sección en
  10,5 px, negrita, mayúsculas y más suaves; las líneas con una sangría pequeña.
- **A la izquierda de la fila** (`side="left"`, a 8 px), con la flecha hacia ella; si no cabe, Radix la coloca donde quepa.
- Sale a los **400 ms** (como «Trabajos») y no se queda abierta al pasar el ratón por encima (`disableHoverableContent`).
  Tampoco coge el puntero: con el panel a la izquierda sale encima del reloj y se llevaría su clic.
  Solo se abre con el ratón o con el foco del teclado (el teclado, donde la fila es un botón: con LOGÍSTICA), no con el foco que
  devuelve una ventana al cerrarse: `soloConTeclado`, en `shared/ui/tooltip`, que usa también `CeldaTrabajos`.
- Capa **`z-[56]`**: por encima del panel cuando sube a `z-[55]` con otra ventana abierta. Con «Salida de …» abierta el panel
  queda detrás del fondo oscuro y no hay burbuja.
- La fila **deja de llevar `title`**. El reloj sigue con su `title` «Salida de hoy».
- El panel congela sus datos con el ratón encima (como ahora): la burbuja enseña los mismos datos que la fila.

**En el móvil:** no hay burbuja, como ahora (el `title` del navegador no sale al tocar). Por debajo de 768 px
(`useEsMovil`) la fila se pinta sin Tooltip; tocarla hace lo mismo que ahora (LOGÍSTICA: sus asignaciones). Nada cambia de
ancho.

#### 8.2.3 Los datos

`CargaTecnicosRespuesta.FilaCarga` suma un campo al final, en los dos alcances:

- `hechoPorTarea`: lista de `{ tarea, cantidad, detalle }` (`CargaTecnicosRespuesta.TareaHecha`; `detalle` puede ser `null`),
  ya agrupada y en orden; `[]` si hoy no ha guardado nada (en ese alcance); `null` si no se pudo contar (D12).

De dónde sale (D10):
- De los **eventos que ya lee la carga en puntos de hoy** (`RendimientoService.cargaDeHoy` → `CargaPuntos.calcular`): las
  filas de los trabajos R, G y P **cerrados hoy** por ese técnico, convertidas en piezas y tareas como en Rendimiento
  (`Tareas.eventos`: sin duplicados, un P con varias filas es un pulido, «pulir» pasa a pulido). Se cuentan en la misma
  pasada que suma los puntos de hoy (mismo día, mismos técnicos activos, mismo filtro de alcance). **Ninguna consulta
  nueva**: la petición sigue lejos de los 15 s.
- Cada evento cuenta **1**, dé los puntos que dé: abrir y cerrar junto a otro trabajo, la tapa con un chasis o un «otro» de
  glass también cuentan aunque den 0 puntos (el trabajo está hecho). Lo que Rendimiento no convierte en
  evento tampoco sale aquí: un trabajo guardado sin
  ninguna pieza, una fila que solo anota una pantalla rota o un IMEI no válido.
- **Pedidos**: solo los eventos de IMEI con cliente, con el mismo filtro que los puntos hechos de Pedidos (IMEI con cliente
  en las filas leídas o en una asignación abierta con cliente). Total: todos.
- **Roles**: va a todos los que ven el panel (LOGÍSTICA también): son recuentos, no puntos. Los puntos siguen como ahora: el
  servidor solo los manda con RENDIMIENTO (`puntosHecho` y compañía a `null` para los demás) y la web pinta sus líneas solo
  si vienen.
- Con un servidor anterior, que no manda el campo, la burbuja dice también «no se pudo contar ahora».
- **Si falla** la carga en puntos (hoy: `warn` «La carga en puntos falló; se usa la de antes» y los % con la fórmula de
  antes), `hechoPorTarea` va a `null` en todas las filas (D12). «Pendiente» no depende de esto (sale de las asignaciones).
- El ausente y el que no tiene jornada hoy llevan sus recuentos como cualquiera, pero su burbuja no los enseña (§8.2.1).
- La pastilla (panel minimizado) no cambia.

#### 8.2.4 Etiquetas, agrupación y orden (D11)

Una línea por etiqueta, **en este orden fijo** (no por cantidad, para que las líneas no bailen entre refrescos):

| # | Línea | Tareas de `estadisticas/Tarea` |
|---|---|---|
| 1 | Batería | `BATERIA` |
| 2 | Chasis | `CHASIS` |
| 3 | Pantalla | `PANTALLA` |
| 4 | Puerto de carga | `PUERTO_CARGA` |
| 5 | Cámara | `CAMARA` |
| 6 | Face ID | `FACE_ID` |
| 7 | Digitalizador | `DIGITALIZADOR` |
| 8 | Tapa | `TAPA` |
| 9 | Glass | `GLASS` |
| 10 | Marco | `MARCO` |
| 11 | Pulido | `PULIDO`, `PULIR` |
| 12 | Láser | `LASER` |
| 13 | Abrir y cerrar | `ABRIR`, `CERRAR`, `ABRIR_CERRAR` |
| 14 | Otro | `OTRO`, `SIN_COMENTARIO`, `OTRO_REFURBISH` |

- Las líneas a 0 no salen.
- **«Otro»** lleva detrás, más suave, los **detalles distintos** de sus `OTRO` (los mismos que usan las estadísticas:
  «altavoz», «lavado/limpieza», «botonera»…), por orden alfabético y separados por comas: «3 Otro · altavoz,
  lavado/limpieza». Nunca el texto libre de un «otro» que no se reconoce (`otro: …`) ni «pieza desconocida». Sin ninguno,
  «Otro» a secas.
- Una tarea nueva que se añada a `Tarea` sin línea en la tabla haría fallar su prueba (todas tienen que tener línea).

Ejemplo (alcance Total, prototipo «Técnico 2»):

```
Técnico 2                 Total 98 % · 55 % hecho
HECHO HOY
   3 Batería
   4 Chasis
   2 Pantalla
   1 Glass
   1 Láser
PENDIENTE
   2 normales
   1 chasis
   1 en espera de pieza
─────────────────────────────
Jornada de hoy: 6 h (horario propio)
Puntos: 7,4 hechos + 5,8 estimados
100 % = su objetivo de hoy: 13,5 puntos
```

## 9. Pruebas

Las clases de prueba, por su nombre, en [rendimiento-y-carga.md](../../modulos/rendimiento-y-carga.md) §11.

**Servidor (en el PC solo lo tocado; la suite entera en CI):**
- horas de hoy con y sin salida, con comida (más de 6 h) y sin ella, salida no posterior a la entrada (ignorada), ausente
  gana;
- `PUT`: rango con fin de semana, festivo, día sin franja, día ausente, día con entrada posterior a la salida (`saltados`),
  salida normal (borra), sustituir, quitar uno y quitar todos, validaciones 422, 404;
- permisos: LOGÍSTICA y TÉCNICO → 403 en `GET` y `PUT`; RENDIMIENTO y ADMIN → 200;
- Log: texto y que sin cambios no escribe;
- el `PUT` en una transacción: si falla el Log, no queda la salida; las filas, escritas por fecha;
- su salida normal fuera de los límites: vale para hoy y para los días que salen a esa hora; 422 si otro día del rango sale a otra;
- el aviso en directo al guardar;
- `getCargaTecnicos`: `horasHoy`, `salidaHoy` y `salidaHoyPor` con salida; la glass automática elige al mismo con y sin salida
  marcada; Rendimiento no cambia (sus pruebas de siempre siguen en verde);
- `OpenApiContractTest` con el controlador nuevo.
- Burbuja (§8.2): las etiquetas, la agrupación, el orden y el detalle de «Otro» (pieza pura); que toda `Tarea` tiene línea;
  los recuentos de hoy por técnico y alcance en `CargaPuntos` (ayer no, otro técnico no, Pedidos solo con cliente); de punta
  a punta en `cargaDeHoy` con una fila real («bati13» → «1 Batería»); `getCargaTecnicos`: `hechoPorTarea` en cada alcance
  también para LOGÍSTICA (sin puntos) y `null` si la carga en puntos falla.

**Web (Vitest, `VITEST_MAX_WORKERS=3`):**
- `FilaTecnico`: reloj solo con RENDIMIENTO/ADMIN, no en ausente ni sin jornada; etiqueta «hasta 18:00»; burbuja; pulsar la
  fila sigue eligiendo; el reloj no.
- La ventana: opciones de hora, «Hasta el…» con los días de la API, resumen con saltados, guardar, quitar uno, quitar
  todos con confirmación, «Sin cambios», errores en línea; quitar un día vuelve a «Solo hoy», y si es el de hoy, a su salida normal;
  nada que no se haya elegido, con los datos cambiando debajo; no se cierra mientras guarda; por qué hoy no se puede marcar; lo
  quitado, dicho dentro; un quitado que falla; «Solo hoy» con su fecha y el 422 pasada la medianoche; «Quitar todos» con los días
  que enseñó; el resumen desde 8 fechas; «Cerrar» al cargar y al fallar; el foco al abrir y en la lista de horas.
- El panel: su capa normal con esta ventana abierta, el foco de vuelta al reloj (a la otra ventana, o a minimizar) y, tras
  guardar, la carga nueva pintada aunque el ratón esté encima.
- Burbuja (§8.2): cabecera con el alcance y los dos %; «Hecho hoy» por pieza o tarea con su detalle; «Pendiente» por tipo;
  «nada todavía», «nada asignado» y «no se pudo contar ahora»; ausente y sin jornada; puntos solo si vienen; la pista del
  clic solo con la fila pulsable; la fila sin `title`; el foco de teclado la abre y el que devuelve una ventana, no; no coge el
  puntero; en el móvil no hay burbuja y tocar sigue eligiendo; en el panel, cambiar «Pedidos | Total» cambia lo que cuenta.

**Preprod:** `tests/e2e/salida-dia.spec.ts`, con el técnico de prueba (`E2E_TEC_PRUEBA`, por su nombre): marcar una salida solo hoy
y comprobar `horasHoy` y `salidaHoy` en `/api/reparaciones/carga-tecnicos`, y que vuelven al quitarla; marcar un rango y quitarlo;
los 422 de la hora; limpiar al acabar. Se salta lo que no se pueda probar (hoy no trabaja o ya tenía salidas marcadas). Nunca en
prod. Además, solo leyendo: cada fila de los dos alcances trae `hechoPorTarea` (no `null`), con etiquetas de la tabla del §8.2.4
en su orden y cantidades mayores que 0, y en Pedidos ninguna línea pasa de la de Total.

**Visual** (`tests/local/carga-puntos-visual.spec.ts`): Playwright del panel con el reloj y la ventana, escritorio y móvil.
La burbuja a 1280 px en Pedidos y en Total, con RENDIMIENTO (con puntos) y con LOGÍSTICA (sin puntos, con la pista del clic), a la izquierda de la fila y sin taparse
con el panel; a 390 px, tocar una fila no saca burbuja. La prueba de escritorio a 0 px
(`tests/local/escritorio-intacto.spec.ts`) contra la 1.19.x: cualquier captura que enseñe el panel de carga con un usuario
de RENDIMIENTO cambia a propósito (el reloj); el resto, 0 px. La burbuja nueva no cambia nada sin el ratón encima.

## 10. Documentación

- `docs/modulos/rendimiento-y-carga.md`: apartado «Salida del día» con el diagrama Mermaid de cómo entran las horas de hoy
  en el panel (horario → salida marcada → ausente → horas de hoy → 100 %).
- Registro de decisión `docs/decisiones/2026-12-28-salida-del-dia.md` (D1 y D8: solo el panel; lo de las horas extra en
  estadísticas se deja como está).
- En el apartado siguiente del módulo, «La burbuja de la fila» (§8.2): qué enseña, de dónde salen los recuentos (los eventos de
  la carga en puntos, sin consultas nuevas), la tabla de etiquetas y orden, y qué pasa si la carga en puntos falla. En el
  registro de decisión, una línea con D9-D12.

## 11. Fuera de esta versión

- Marcar días sueltos en el futuro (por ejemplo, «solo el jueves que viene») o desde Gestión › Usuarios.
- Cambiar la **entrada** del día (llegar más tarde o antes).
- Contar las horas extra en las jornadas (D8).
- En la burbuja: contar por teléfono en vez de por pieza o tarea, enseñar los puntos de cada línea o la lista de IMEI de lo
  hecho hoy. Si hace falta, se mira en otra versión.
