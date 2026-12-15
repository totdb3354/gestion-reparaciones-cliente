# Horario por técnico (jornada reducida)

Fecha: 15/12/2026 · Versión: **1.9.0** (reservada en `Apuntes/versiones.md`) · Ramas: `docs_horario_tecnico` en la raíz;
`dev_horario_tecnico` en el servidor y la web.
Decidido con Imad el 15/12. Prototipo: [assets/2026-12-15-horario-por-tecnico-prototipo.html](assets/2026-12-15-horario-por-tecnico-prototipo.html).

## Por qué

Hay técnicos con **jornada reducida por su puesto** (el caso de hoy: de lunes a viernes, de 8:30 a 14:30). La carga de trabajo
usa una sola jornada para todos: `CargaTecnicos.JORNADA_HORAS` en el servidor (9 / 9 / 8 / 8 / 6 h, sábado y domingo sin
jornada). Con ella, alguien de 6 h sale en el panel de carga como si tuviera la de 9 h el lunes, es decir, con un % más bajo
del real. Y el **reparto automático de glass** (`PrediccionGlass`), que da la glass al de menos carga en «fracción de jornada
de 9 h» igual para todos, le daría tantas como a uno de jornada completa. Además, si algún día se hace asignación automática de
otros trabajos, tiene que repartir según la capacidad de cada uno.

## Decisiones (Imad, 15/12)

| Tema | Decisión |
|---|---|
| Forma del horario | **Por día de la semana**: para cada día, si trabaja, con entrada y salida. Mismo horario cada semana (sin calendario) |
| Quién lo pone | **El administrador, en Gestión › Usuarios** (botón de reloj en los técnicos) |
| Sin horario propio | Usa el **horario del taller**: los de jornada completa no tienen que rellenar nada |
| Comida | **Se mantiene la media hora**: horas del día = salida − entrada, y si pasa de 6 h se restan 30 min. Es lo que ya da 9 / 9 / 8 / 8 / 6 (los máximos de reparaciones se midieron sobre el día de 9 h de trabajo) |
| Estadísticas | Usarán el horario de **cada** técnico para decidir «en jornada» / «fuera de horario». **No se hacen en esta versión**: las lleva otra sesión (avisada el 15/12) cuando exista la tabla |

## Horario del taller y horas del día

- El horario del taller sigue **en el código** y pasa a tener **una sola fuente**: entrada 8:30 todos los días laborables y la
  salida de `Jornada.SALIDA` (L–M 18:00, X–J 17:00, V 14:30). Sábado y domingo no se trabaja.
- `CargaTecnicos.JORNADA_HORAS` **desaparece**: las horas salen del horario con la regla de la comida. Del taller salen
  exactamente 9 / 9 / 8 / 8 / 6, así que para quien no tiene horario propio **nada cambia**.
- Regla: `horas(entrada, salida) = (salida − entrada) − (salida − entrada > 6 h ? 30 min : 0)`. Ejemplos: 8:30–18:00 → 9 h;
  8:30–17:00 → 8 h; 8:30–14:30 → 6 h (6 h justas no restan comida); 8:00–15:00 → 6,5 h.

## Base de datos

Migración nueva `sql/migracion-horario-tecnico.sql` (solo añade) y lo mismo en `sql/crear_bd.sql`:

```sql
CREATE TABLE Horario_Tecnico (
    ID_TEC     INT     NOT NULL,
    DIA_SEMANA TINYINT NOT NULL,          -- 1 = lunes … 7 = domingo (DayOfWeek.getValue())
    ENTRADA    TIME    NOT NULL,
    SALIDA     TIME    NOT NULL,
    PRIMARY KEY (ID_TEC, DIA_SEMANA),
    CONSTRAINT FK_HORARIO_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE,
    CONSTRAINT CK_HORARIO_DIA CHECK (DIA_SEMANA BETWEEN 1 AND 7),
    CONSTRAINT CK_HORARIO_FRANJA CHECK (SALIDA > ENTRADA)
);
```

- **Sin filas** para un técnico → horario del taller (así quedan todos al desplegar).
- **Con filas** → ese es su horario; los días sin fila **no trabaja**.
- «Como el taller» = borrar sus filas.
- La vuelta atrás de la migración es `DROP TABLE Horario_Tecnico` (con el servidor anterior ya puesto).

## Servidor

### Lo puro

- **`util/Horario`** (nuevo): `record Franja(LocalTime entrada, LocalTime salida)`, `record Horario(Map<DayOfWeek, Franja> dias,
  boolean propio)`, con `horasDe(DayOfWeek)` (0 si no trabaja), `horasSemana()` y `static double horas(Franja)` (la regla de la
  comida). `Horario.TALLER` se construye desde `Jornada.ENTRADA` y `Jornada.SALIDA`: es la única fuente del horario del taller.
  `HORAS_SEMANA_TALLER = TALLER.horasSemana()` (40).
- **`CargaTecnicos.calcularDia`** recibe, en vez del día común, una función `idTec → horas de hoy` (`ToDoubleFunction<Integer>`).
  El factor `9 / horas` y `sinJornada` (horas = 0) pasan a ser **de cada técnico**. Los máximos (8 chasis, 17 glass, 20
  normales por 9 h), el reparto hecho/pendiente y la «por cerrar» no cambian. Se quita `JORNADA_HORAS`.
- **`PrediccionGlass.elegir`** recibe una función `idTec → horas de la semana`. La clave de cada candidato pasa a ser
  `carga9h × HORAS_SEMANA_TALLER / horasSemana(t)`: con el horario del taller el factor es 1 y **elige exactamente igual que
  hoy** (también en fin de semana, porque no depende del día). Con 30 h la carga cuenta 4/3. Empate, alfabético (como hoy). Un
  técnico con 0 h a la semana no puede existir (se rechaza al guardar).

### Datos

- **`HorarioDAO`** (nuevo): `Map<Integer, Horario> propios()` (una sola consulta, todos los técnicos con filas),
  `Horario de(int idTec)` (propio o `TALLER`) y `void guardar(int idTec, Map<DayOfWeek, Franja> dias)` / `borrar(int idTec)`.
  `guardar` borra e inserta en una transacción.
- **`ReparacionController.getCargaTecnicos`** y **`GlassController.predecir`** leen `propios()` una vez por petición y pasan
  las funciones de horas (sin fila → taller). `filas(...)` deja de calcular `sinJornada` con el día común: lo toma de cada
  `DiaTecnico`. Un técnico sin asignaciones sale con ceros y su propio `sinJornada`.
- **`FilaCarga`** (respuesta de `/api/reparaciones/carga-tecnicos`) gana dos campos, solo añadidos: `horasHoy` (número) y
  `horarioPropio` (booleano). La web vieja los ignora.

### API (Gestión › Usuarios, ya solo para administradores: `@PreAuthorize("hasRole('ADMIN')")` del controlador)

- **`UsuarioVista`** (la lista de `GET /api/usuarios`) gana `horario`: `null` si usa el del taller o no es técnico; si no, la
  lista de días que trabaja `[{ dia: 1..7, entrada: "08:30", salida: "14:30" }]`. Con eso la web pinta la etiqueta y abre el
  diálogo sin otra petición (no hace falta un `GET …/horario` aparte).
- **`PUT /api/usuarios/{idUsu}/horario`**, cuerpo `{ taller: true }` o `{ taller: false, dias: [{ dia, entrada, salida }] }`.
  Con Idempotency-Key, como el resto de escrituras de la página.
  - 404 si el usuario no existe; 409 si no tiene ficha de técnico (`ID_TEC` nulo) o no tiene el rol Técnico.
  - 422 si: no hay ningún día; un día repetido o fuera de 1..7; una hora que no es `HH:mm`; la salida no es posterior a la
    entrada. Mensajes en castellano, como los demás de la página.
  - Log `CAMBIAR_HORARIO` con el antes y el después en texto («Técnico 3: como el taller → L–V 8:30–14:30»).
- Quitar el rol Técnico **no** borra el horario (la ficha de técnico se queda, igual que su historial); si vuelve a ser
  técnico, recupera el suyo.

## Web

### Gestión › Usuarios

- **`columnas.tsx`**: en Acciones, un botón **Horario** (icono `Clock` de lucide, 18 px, como `UserCog`) detrás de «Cambiar
  roles», **solo en usuarios con rol Técnico**; en los demás queda el hueco para que los iconos no bailen. La columna de acciones
  pasa de 110 a 140 px.
- Debajo del nombre, si tiene horario propio, una etiqueta pequeña verde azulada con el reloj: **«L–V 8:30–14:30»** si todos
  los días que trabaja son seguidos y con la misma franja; si no, **«Horario propio · 24 h»**. El `title` dice las horas de la
  semana.
- **`HorarioDialog.tsx`** (nuevo, como `CambiarRolesDialog`): título «Horario de Fulano», subtítulo «usuario · se usa para su
  carga de trabajo y el reparto automático de glass».
  - Dos botones arriba: **Como el taller** / **Horario propio**. Con «Como el taller», una nota con el horario del taller
    (40 h a la semana) y que cambia con él.
  - Con «Horario propio»: 7 filas (lunes a domingo) con casilla **trabaja**, **entrada** y **salida** (`<input type="time">`,
    pasos de 15 min) y las horas del día a la derecha. Al pasar a «Horario propio» desde el taller sale relleno con el del
    taller; al marcar un día que no se trabajaba, sale con la franja del taller de ese día (o 8:30–14:30 en fin de semana).
  - **«Copiar el lunes a los demás días que trabaja»** y el total «Semana: 30 h · taller 40 h».
  - Nota: «Las horas del día son salida − entrada; si pasan de 6 h se resta media hora de comida».
  - **Guardar** apagado si no hay cambios o hay un error, y el error dicho en rojo: «Marca al menos un día de trabajo, o elige
    “Como el taller”» / «La salida tiene que ser posterior a la entrada: Martes». Un error del servidor sale en la misma línea.
  - Al guardar se recargan `CLAVE_USUARIOS` y `CLAVE_CARGA_TECNICOS` (`shared/api/cargaTecnicos.ts`), para que el panel lo
    refleje.
- **`horario.ts`** (nuevo, puro): `horasDia`, `horasSemana`, `etiquetaHorario`, `HORARIO_TALLER` (copia en la web del horario
  del taller, solo para pintar el diálogo; el que manda es el del servidor) y la validación.
- **`api.ts`**: `useCambiarHorario()` como `useCambiarRoles()` (silencia el diálogo global, recarga si sale bien).

### Asignaciones › Carga de técnicos

- El cálculo ya viene del servidor: sin cambios en barras, colores ni orden.
- **`FilaTecnico.tsx`**: si `horarioPropio`, el tooltip añade una línea «Jornada de hoy: 6 h (horario propio)». Si
  `sinJornada` por su horario (no el fin de semana del taller), el texto pequeño dice **«no trabaja hoy»** en vez de «sin
  jornada hoy».
- La lista «Técnicos a asignar» del modal usa los mismos % del servidor: no cambia.

**En el móvil:** el diálogo de horario ocupa toda la pantalla (como las demás ventanas por debajo de 768 px desde la 1.6.0); en
cada día, el nombre y las horas van en una línea y la entrada y la salida debajo, sin anchos fijos. La tabla de Usuarios se
desplaza en horizontal como hoy. El panel de carga no cambia.

### Versión

`package.json` de la web y `pom.xml` del servidor a **1.9.0** (la web enseña el número en producción).

## Pruebas

- **Servidor, puras:**
  - `HorarioTest`: la regla de la comida (9 / 8 / 6 / 6,5 h y las 6 h justas), `TALLER` da 9/9/8/8/6/0/0 y 40 h a la semana,
    y coincide con `Jornada.SALIDA`.
  - `CargaTecnicosTest`: los de siempre pasan con la función del taller (mismos números); un técnico de 6 h el lunes con el
    mismo trabajo sale con 9/6 del % del de 9 h; con su día libre, `sinJornada` y 0 %, mientras los demás tienen su %.
  - `PrediccionGlassTest`: los de siempre pasan con el taller; con la misma carga en fracción de 9 h, gana el de 40 h frente al
    de 30 h; el de 30 h gana si su carga es menor de 3/4 de la del otro.
- **Servidor, API:** `PUT …/horario` (propio, taller que borra, cada 422, 409 sin técnico, 403 sin ADMIN, log); `GET
  /api/usuarios` con `horario`; `carga-tecnicos` con `horasHoy` y `horarioPropio`. `OpenApiContractTest` con el contrato nuevo
  y `schema.d.ts` regenerado en la web.
- **Web (Vitest):** `horario.test.ts` (horas, etiqueta seguidos / no seguidos, validación); `HorarioDialog.test.tsx` (cambiar
  entre las dos opciones, copiar el lunes, día marcado sale con la franja del taller, Guardar apagado sin cambios y con error,
  cuerpo enviado); `columnas.test.tsx` (reloj y etiqueta solo en técnicos); `FilaTecnico` («no trabaja hoy» y la línea de
  jornada en el tooltip).
- **Preprod:** E2E `horario-tecnico.spec.ts` con datos por API y limpieza: crea un técnico de prueba, le asigna trabajo, le pone
  L–V 8:30–14:30 y comprueba que su % en el panel es 9/6 del de antes (o «no trabaja hoy» si el día de la prueba no tiene
  franja); al final borra la asignación y el usuario. Prueba visual de escritorio: solo debe cambiar Usuarios (columna de
  acciones).

## Despliegue

Orden: migración SQL (crear la tabla) → servidor → web. Corte de segundos, solo añade y la vuelta atrás es simple: se puede
subir en horario. Tras subir, todos siguen con el horario del taller y la carga no cambia; la persona de jornada reducida
cuenta distinto cuando el administrador le pone su horario (paso del guion de producción, con Imad).

## Fuera de alcance

- **Estadísticas** («en jornada» con el horario de cada uno): las hace la sesión de Estadísticas leyendo `Horario_Tecnico`.
  `Jornada.enJornada` no se toca aquí.
- **Historial de horarios** (qué horario tenía alguien en una fecha pasada): hoy un cambio de horario vale para todo. Si las
  Estadísticas lo necesitan, se añade entonces.
- Calendario de días sueltos (vacaciones, cambios de una semana) y pausas que no sean la media hora de comida.
- Cambiar el horario del taller desde la aplicación (sigue en el código).
- Topes de reparaciones por técnico (que uno haga más o menos por hora que otro): sigue apuntado para más adelante.
- El cliente JavaFX (retirado).
