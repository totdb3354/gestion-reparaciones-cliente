# «Sale hoy a las…»: horas extra o salir antes en el panel de carga — diseño

- **Fecha:** 28/12/2026. Diseño hablado y aprobado por partes con el responsable de IT.
- **Versión:** **1.20.0** (reservada el 28/12; el número final lo fija el orden de salida).
- **Estado:** diseño y prototipo aprobados (28/12); falta el plan.
- **Parte de:** el panel «Carga de técnicos» de Asignaciones (spec
  [`2026-12-17-carga-por-puntos-design.md`](2026-12-17-carga-por-puntos-design.md) §11) y el horario por técnico (spec
  [`2026-12-15-horario-por-tecnico-design.md`](2026-12-15-horario-por-tecnico-design.md)). Es lo contrario de los días que no
  viene (§17 de la carga por puntos): en vez de quitar un día entero, cambia la hora de salida de un día.
- **Prototipo:** [`assets/2026-12-28-salida-del-dia-prototipo.html`](assets/2026-12-28-salida-del-dia-prototipo.html)
  (aprobado el 28/12; técnicos y valores inventados).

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
| D8 | Lo que se haga en horas extra **sigue contando** en sus estadísticas como hasta ahora (las reparaciones están hechas). Se acepta que, mientras haga horas extra, su nivel salga algo más alto, porque esas horas no cuentan como jornada. Si molesta, se mira con datos en otra versión |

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

- `CargaAsignacionesService.Estado` lleva también las salidas de hoy (`Map<Integer, LocalTime>`), leídas en `cargar()` como
  los ausentes. Si la consulta falla, se sigue **sin salidas** (todos con su horario) y queda un `warn` en el log, como con
  los días que no viene.
- En `ReparacionController.getCargaTecnicos`, las horas de hoy de un técnico son:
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
- `salidaHoyPor` (nombre de quien la marcó, o `null`).

`horasHoy` ya viaja y pasa a ser las horas con la salida marcada.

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
  "marcadas": [                    // de hoy en adelante, por fecha
    { "fecha": "2026-12-28", "salida": "18:00", "por": "Nombre" }
  ]
}
```

Un día es laborable para él si es de lunes a viernes, no festivo (`CalendarioLaboral`), tiene franja en su horario de esa
fecha y no está marcado como que no viene.

**`PUT`** con `{ "salida": "18:00", "hasta": "2027-01-04" }` para marcar, o `{ "quitar": ["2026-12-29"] }` para quitar (un
día, varios o todos los marcados). Devuelve lo mismo que el `GET` más `saltados`: los días laborables del rango que no se marcaron
porque la salida no es posterior a su entrada (`{ "fecha": "2026-12-30", "entrada": "15:00" }`). Los no laborables no se
listan: simplemente no entran.

Al marcar, para cada día laborable de hoy a `hasta`:
- si `salida` es su salida normal de ese día → se borra la fila si la había (no se guarda «lo normal»);
- si `salida` no es posterior a la entrada de ese día → no se marca, va a `saltados`;
- si no → se inserta o se sustituye.

Validación (422 con mensaje en castellano, sin escribir nada):
- `idTec` de un técnico activo (404 si no existe);
- `salida` en punto o y media, entre 06:00 y 21:00;
- `hasta` entre hoy y hoy + 31 días; sin `hasta`, solo hoy;
- `quitar`: fechas de hoy en adelante;
- un cuerpo con `salida` y `quitar` a la vez, o sin ninguno, es 422.

Todo el `PUT` va en una transacción. Deja una línea en el Log, tipo `SALIDA_DIA`, con el texto de lo cambiado, por ejemplo
«Salida de Técnico 2: 18:00 el 28/12, 29/12, 30/12 (3 días)» o «Salida de Técnico 2: quitada el 29/12». Si no cambia nada, no
escribe Log.

Sin `Idempotency-Key`, como el `PUT` de los días que no viene: repetirlo deja lo mismo (marcar pone un valor, quitar borra) y
la segunda vez no cambia nada ni escribe Log.

## 6. La ventana «Sale hoy a las…»

### 6.1 En la fila del panel

- Con **RENDIMIENTO o ADMIN**: un botón de reloj (icono `Clock` de lucide, 24 × 24, `aria-label="Salida de hoy de {nombre}"`) a
  la derecha de la fila, **fuera** del botón de la fila (no se anidan botones): pulsar la fila sigue abriendo sus
  asignaciones; el reloj abre la ventana. Si tiene salida marcada hoy, el reloj va en el azul de los botones activos.
- No sale el reloj si hoy no viene (fila «Ausente») ni si hoy no tiene horario (`sinJornada`).
- Con salida marcada hoy, bajo el nombre, en pequeño: **«hasta 18:00»** (o «hasta 12:30»), visible para todo el que ve el
  panel.
- La burbuja de la fila cambia la línea de la jornada: «Jornada de hoy: 9 h (sale a las 18:00, marcado por {nombre})». Sin
  salida marcada, como ahora.

### 6.2 La ventana

Diálogo del ERP (`Dialog`, como `HorarioDialog`), título «Salida de {nombre}», subtítulo «Hoy entra a las 8:30 y sale a las
14:30. Solo cambia su carga del panel; no toca su rendimiento ni las estadísticas.»

- **Sale a las:** `ComboNavy` con horas cada 30 min, desde su entrada de hoy + 30 min hasta las 21:00. Viene puesta la salida
  marcada de hoy o, si no hay, su salida normal. Al lado, en gris, las horas que salen: «= 9 h (normal: 6 h)».
- **Para:** dos opciones con el grupo de dos botones de `HorarioDialog` («Como el taller | Horario propio»): «Solo hoy» |
  «Hasta el…». (No el `TogglePill` de shared, que navega entre rutas.) Con «Hasta el…», un `ComboNavy` con sus días
  laborables de mañana en adelante (lista `dias` del `GET`, sin hoy), con texto «mar 29/12», «mié 30/12»…; viene puesto el
  viernes de esta semana (o el último día laborable de la lista si el viernes no está).
- **Resumen** bajo los controles, antes de guardar: «Se marcarán 4 días: 28/12, 29/12, 30/12, 31/12» y, si hay, «No se marca
  el 02/01: entra a las 15:00».
- **Días marcados** (de hoy en adelante): lista con «lun 28/12 · hasta 18:00 · {quién}» y una ✕ («Quitar el 28/12») en cada
  uno; debajo, **Quitar todos** con confirmación (`ConfirmDialog`). Sin días: «No tiene días marcados.»
- **Guardar** (primario) y **Cancelar**. Guardar con la salida normal y «Solo hoy» quita la de hoy si la había; si no había
  nada, el botón dice «Sin cambios» y está apagado.
- Al guardar o quitar: se invalida la consulta de la carga (la barra se recalcula en el momento) y la de la ventana; un
  `AvisoBreve` «Guardado: hasta las 18:00 el 28/12, 29/12 y 30/12». Los errores, en línea en la ventana, con los textos
  del servidor (422) o el aviso de red de siempre; no se cierra la ventana.

- **Encima del panel:** con una ventana abierta, el panel de carga sube a `z-[55]` en el escritorio (se ve por encima de
  las ventanas); esta ventana va a `z-[60]` (el contenido; el fondo oscuro se queda en z-50, por debajo del panel) para que el panel no tape su lado derecho a 1280 px.
- **Sin congelar:** el panel congela sus datos mientras el ratón está encima; al guardar o quitar, se descongela (como si
  el ratón saliera) para que la barra nueva se pinte en el momento.

**En el móvil:** el reloj va en la fila del panel igual, con zona de toque de 44 px (`max-md:`); la ventana se abre a
pantalla completa como `HorarioDialog` (`max-md:h-dvh max-md:w-screen max-md:rounded-none`), con los combos a todo el ancho.
Ningún ancho fijo nuevo sin su `max-md:`.

## 7. Casos raros

1. **Salida marcada y luego «no viene» ese día:** gana «no viene» (§4). Al quitar la ausencia, la salida vuelve.
2. **Cambio de horario después de marcar:** la salida se queda; se usa la entrada del horario nuevo; si ya no es posterior,
   se ignora (§4).
3. **Se marca con trabajo ya hecho:** el % hecho se recalcula sobre las horas nuevas; si se va antes puede pasar del 100 %, y
   es correcto.
4. **Dos personas a la vez:** gana el último guardado, día a día; las dos quedan en el Log. Las demás pantallas lo ven en su
   siguiente refresco del panel.
5. **Falla la consulta de salidas:** el panel sale con el horario normal (§4) y un `warn` en el log del servidor; la ventana
   enseña el error de siempre.
6. **Medianoche:** al día siguiente vale la salida de ese día, si la hay. No hay que borrar nada.
7. **Técnico borrado:** sus salidas se van con él (`ON DELETE CASCADE`). Un técnico dado de baja (inactivo) no sale en el
   panel; sus salidas futuras se quedan sin usarse.
8. **Sin red al guardar:** el aviso de siempre del ERP; con la transacción, no queda nada a medias.

## 8. También en esta versión

- `sql/vuelta-atras-objetivo-racha.sql`: la cabecera dice que se vuelve a «la 1.18.2»; pasa a «la 1.18.3 (o la versión
  anterior a la 1.18.4 que haya)». Y una línea: «Si `OBJ_PESO_MEJOR` ya no está en 25 (se cambió en Objetivos), el `UPDATE`
  no lo toca: se queda el valor que se eligió». Solo comentarios; no cambia el SQL.

## 9. Pruebas

**Servidor (en el PC solo lo tocado; la suite entera en CI):**
- horas de hoy con y sin salida, con comida (más de 6 h) y sin ella, salida no posterior a la entrada (ignorada), ausente
  gana;
- `PUT`: rango con fin de semana, festivo, día sin franja, día ausente, día con entrada posterior a la salida (`saltados`),
  salida normal (borra), sustituir, quitar uno y quitar todos, validaciones 422, 404;
- permisos: LOGÍSTICA y TÉCNICO → 403 en `GET` y `PUT`; RENDIMIENTO y ADMIN → 200;
- Log: texto y que sin cambios no escribe;
- `getCargaTecnicos`: `horasHoy`, `salidaHoy` y `salidaHoyPor` con salida; Glass y Rendimiento no cambian (su test de
  siempre sigue verde);
- `OpenApiContractTest` con el controlador nuevo.

**Web (Vitest, `VITEST_MAX_WORKERS=3`):**
- `FilaTecnico`: reloj solo con RENDIMIENTO/ADMIN, no en ausente ni sin jornada; etiqueta «hasta 18:00»; burbuja; pulsar la
  fila sigue eligiendo; el reloj no.
- La ventana: opciones de hora, «Hasta el…» con los días de la API, resumen con saltados, guardar, quitar uno, quitar
  todos con confirmación, «Sin cambios», errores en línea.

**Preprod:** E2E con un técnico de prueba creado por la API (horario propio de 6 h), marcar «hasta las 18:00» solo hoy y
comprobar `horasHoy` 9 en `/api/reparaciones/carga-tecnicos`; marcar un rango y quitarlo; limpiar al acabar. Nunca en prod.

**Visual:** Playwright del panel con el reloj y la ventana, escritorio y móvil. La prueba de escritorio a 0 px
(`tests/local/escritorio-intacto.spec.ts`) contra la 1.19.x: cualquier captura que enseñe el panel de carga con un usuario
de RENDIMIENTO cambia a propósito (el reloj); el resto, 0 px.

## 10. Documentación

- `docs/modulos/rendimiento-y-carga.md`: apartado «Salida del día» con el diagrama Mermaid de cómo entran las horas de hoy
  en el panel (horario → salida marcada → ausente → horas de hoy → 100 %).
- Registro de decisión `docs/decisiones/2026-12-28-salida-del-dia.md` (D1 y D8: solo el panel; lo de las horas extra en
  estadísticas se deja como está).

## 11. Fuera de esta versión

- Marcar días sueltos en el futuro (por ejemplo, «solo el jueves que viene») o desde Gestión › Usuarios.
- Cambiar la **entrada** del día (llegar más tarde o antes).
- Contar las horas extra en las jornadas (D8).
