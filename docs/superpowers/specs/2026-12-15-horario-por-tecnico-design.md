# Horario por técnico (jornada reducida, con fechas de vigencia)

Fecha: 15/12/2026 · Versión: **1.11.0** (reservada en `Apuntes/versiones.md`) · Ramas: `docs_horario_tecnico` en la raíz;
`dev_horario_tecnico` en el servidor y la web.
Decidido con Imad el 15/12. Prototipo: [assets/2026-12-15-horario-por-tecnico-prototipo.html](assets/2026-12-15-horario-por-tecnico-prototipo.html).

> **Estado (16/12):** en la **1.11.1** se quitó «Copiar el lunes a los demás días que trabaja» (Imad, en las pruebas de
> preprod: ponía las 18:00 a todos y no sirve). La referencia viva es `docs/modulos/usuarios-y-roles.md`.

## Por qué

Hay técnicos con **jornada reducida por su puesto** (el caso de hoy: de lunes a viernes, de 8:30 a 14:30). La carga de trabajo
usa una sola jornada para todos: `CargaTecnicos.JORNADA_HORAS` en el servidor (9 / 9 / 8 / 8 / 6 h, sábado y domingo sin
jornada). Con ella, alguien de 6 h sale en el panel de carga como si tuviera la de 9 h el lunes, es decir, con un % más bajo
del real. Y el **reparto automático de glass** (`PrediccionGlass`), que da la glass al de menos carga en «fracción de jornada
de 9 h» igual para todos, le daría tantas como a uno de jornada completa. Si algún día se hace asignación automática de otros
trabajos, tiene que repartir según la capacidad de cada uno.

Además, las **Estadísticas** (las prepara otra sesión) recalculan periodos pasados: referencia de 6 meses y evolución por mes.
Si solo se guardara el horario de hoy, cambiarle el horario a alguien cambiaría sus «puntos por jornada» y su «en jornada /
fuera de horario» de meses atrás. El programa externo de Calidad del taller ya guarda horarios reducidos **con fechas**. Casos
reales: un técnico tuvo media jornada los miércoles hasta el 1 de noviembre de 2026, y dos están al 75 % desde el 1 de
septiembre (`Apuntes/calidad-taller-migracion-analisis.md` §6).

## Decisiones (Imad, 15/12)

| Tema | Decisión |
|---|---|
| Forma del horario | **Por día de la semana**: para cada día, si trabaja, con entrada y salida. Se repite cada semana (sin calendario de días sueltos) |
| Vigencia | **Con fechas**: cada horario es un **periodo** que vale **desde** un día hasta el día antes del siguiente periodo. Nada se pisa: lo pasado se queda como estaba |
| Quién lo pone | **El administrador, en Gestión › Usuarios** (botón de reloj en los técnicos) |
| Sin periodos | Usa el **horario del taller**: los de jornada completa no tienen que rellenar nada |
| Comida | **Se mantiene la media hora**: horas del día = salida − entrada, y si pasa de 6 h se restan 30 min. Es lo que ya da 9 / 9 / 8 / 8 / 6 (los máximos de reparaciones se midieron sobre el día de 9 h de trabajo) |
| Estadísticas | Usarán el horario que **cada** técnico tenía **cada día** para decidir «en jornada» / «fuera de horario». **No se hacen en esta versión**: las lleva la sesión de Estadísticas con esta tabla («ya veremos cómo están», Imad) |

## Horario del taller y horas del día

- El horario del taller sigue **en el código** y pasa a tener **una sola fuente**: entrada 8:30 todos los días laborables y la
  salida de `Jornada.SALIDA` (L–M 18:00, X–J 17:00, V 14:30). Sábado y domingo no se trabaja.
- `CargaTecnicos.JORNADA_HORAS` **desaparece**: las horas salen del horario con la regla de la comida. Del taller salen
  exactamente 9 / 9 / 8 / 8 / 6, así que para quien no tiene periodos **nada cambia**.
- Regla: `horas(entrada, salida) = (salida − entrada) − (salida − entrada > 6 h ? 30 min : 0)`. Ejemplos: 8:30–18:00 → 9 h;
  8:30–17:00 → 8 h; 8:30–14:30 → 6 h (6 h justas no restan comida); 8:00–15:00 → 6,5 h; 8:30–13:00 → 4,5 h.

## Periodos

- Un técnico tiene **cero o más periodos**, cada uno con su fecha **desde** (única por técnico) y su contenido: **horario
  propio** (los días que trabaja, con entrada y salida) o **como el taller**.
- El horario de un técnico **en una fecha** es el del periodo con el «desde» más reciente que no pase de esa fecha. Si no hay
  ninguno (técnico sin periodos, o fecha anterior al primero), el del taller.
- **El «hasta» no se guarda**: un periodo acaba el día antes de que empiece el siguiente. Así no puede haber huecos ni solapes.
- Para volver al horario del taller se crea un periodo «como el taller» (no se borra el anterior: es historia).
- Guardar con un «desde» que ya existe **sustituye** ese periodo (es la forma de corregir uno mal puesto). Borrar un periodo
  hace que el anterior siga valiendo hasta el siguiente.
- Se puede poner un «desde» pasado (para meter lo que ya pasó) o futuro (un cambio que se sabe de antemano).

## Base de datos

Migración nueva `sql/migracion-horario-tecnico.sql` (solo añade) y lo mismo en `sql/crear_bd.sql`:

```sql
CREATE TABLE Horario_Periodo (
    ID_PERIODO INT     NOT NULL AUTO_INCREMENT,
    ID_TEC     INT     NOT NULL,
    DESDE      DATE    NOT NULL,
    TALLER     BOOLEAN NOT NULL,          -- TRUE = como el taller (sin filas en Horario_Dia)
    PRIMARY KEY (ID_PERIODO),
    CONSTRAINT UQ_HORARIO_PERIODO UNIQUE (ID_TEC, DESDE),
    CONSTRAINT FK_HORARIO_PERIODO_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);

CREATE TABLE Horario_Dia (
    ID_PERIODO INT     NOT NULL,
    DIA_SEMANA TINYINT NOT NULL,          -- 1 = lunes … 7 = domingo (DayOfWeek.getValue())
    ENTRADA    TIME    NOT NULL,
    SALIDA     TIME    NOT NULL,
    PRIMARY KEY (ID_PERIODO, DIA_SEMANA),
    CONSTRAINT FK_HORARIO_DIA_PERIODO FOREIGN KEY (ID_PERIODO) REFERENCES Horario_Periodo (ID_PERIODO) ON DELETE CASCADE,
    CONSTRAINT CK_HORARIO_DIA CHECK (DIA_SEMANA BETWEEN 1 AND 7),
    CONSTRAINT CK_HORARIO_FRANJA CHECK (SALIDA > ENTRADA)
);
```

- Al desplegar las dos tablas nacen vacías: todos con el horario del taller.
- Un periodo propio tiene al menos un día (lo asegura el servidor al guardar); uno «como el taller» no tiene días.
- Vuelta atrás: `DROP TABLE Horario_Dia; DROP TABLE Horario_Periodo;` (con el servidor anterior ya puesto).

## Servidor

### Lo puro

- **`util/Horario`** (nuevo): `record Franja(LocalTime entrada, LocalTime salida)` y `record Horario(Map<DayOfWeek, Franja>
  dias, boolean propio)`, con `horasDe(DayOfWeek)` (0 si no trabaja), `horasSemana()`, `franjaDe(DayOfWeek)` (para las
  Estadísticas) y `static double horas(Franja)` (la regla de la comida). `Horario.TALLER` se construye desde `Jornada.ENTRADA` y
  `Jornada.SALIDA`: es la única fuente del horario del taller. `HORAS_SEMANA_TALLER = TALLER.horasSemana()` (40).
- **`util/Periodos`** (nuevo, puro): dada la lista de periodos de un técnico, `Horario en(LocalDate fecha)` (la regla de arriba)
  y el «hasta» de cada periodo para pintarlo (el día antes del siguiente, o ninguno).
- **`CargaTecnicos.calcularDia`** recibe, en vez del día común, una función `idTec → horas de hoy` (`ToDoubleFunction<Integer>`).
  El factor `9 / horas` y `sinJornada` (horas = 0) pasan a ser **de cada técnico**. Los máximos (8 chasis, 17 glass, 20
  normales por 9 h), el reparto hecho/pendiente y la «por cerrar» no cambian. Se quita `JORNADA_HORAS`.
- **`PrediccionGlass.elegir`** recibe una función `idTec → horas de la semana` (con el horario vigente hoy). La clave de cada
  candidato pasa a ser `carga9h × HORAS_SEMANA_TALLER / horasSemana(t)`: con el horario del taller el factor es 1 y **elige
  exactamente igual que hoy** (también en fin de semana, porque no depende del día). Con 30 h la carga cuenta 4/3. Empate,
  alfabético (como hoy). Un periodo propio con 0 h a la semana no puede existir (se rechaza al guardar).

### Datos

- **`HorarioDAO`** (nuevo):
  - `Map<Integer, Horario> vigentes(LocalDate fecha)`: el horario de cada técnico con periodos en esa fecha (una consulta; los
    que no salen, taller). Es lo que usan la carga y el reparto de glass, con la fecha de hoy en Madrid.
  - `List<Periodo> periodos(int idTec)`: los de un técnico, para el diálogo (y para las Estadísticas: con todos los periodos se
    resuelve cualquier fecha sin una consulta por día).
  - `void guardar(int idTec, LocalDate desde, Map<DayOfWeek, Franja> dias /* null = taller */)`: inserta o sustituye el periodo
    de ese «desde» (borra sus días y los vuelve a meter), en una transacción.
  - `boolean borrar(int idTec, LocalDate desde)`.
- **`ReparacionController.getCargaTecnicos`** y **`GlassController.predecir`** leen `vigentes(hoy)` una vez por petición y
  pasan las funciones de horas (sin entrada → taller). `filas(...)` deja de calcular `sinJornada` con el día común: lo toma de
  cada `DiaTecnico`. Un técnico sin asignaciones sale con ceros y su propio `sinJornada`.
- **`FilaCarga`** (respuesta de `/api/reparaciones/carga-tecnicos`) gana dos campos, solo añadidos: `horasHoy` (número) y
  `horarioPropio` (booleano: el vigente hoy es un periodo propio). La web vieja los ignora.

### API (Gestión › Usuarios, ya solo para administradores: `@PreAuthorize("hasRole('ADMIN')")` del controlador)

- **`UsuarioVista`** (la lista de `GET /api/usuarios`) gana dos campos planos, `horarioDesde` y `horarioDias`: los dos `null`
  si hoy usa el del taller o no es técnico; si no, el `desde` y los `dias: [{ dia: 1..7, entrada: "08:30", salida: "14:30" }]`
  del periodo vigente hoy. Con eso la web pinta la etiqueta sin otra petición. (Planos y no un objeto `horario` porque en
  OpenAPI 3.0 una referencia `$ref` no puede ser `nullable`.)
- **`GET /api/usuarios/{idUsu}/horario`**: los periodos del técnico, del más nuevo al más viejo, cada uno con `desde`, `hasta`
  (calculado, `null` en el último), `taller` y `dias`. Lista vacía si no tiene.
- **`PUT /api/usuarios/{idUsu}/horario/{desde}`** (`desde` = `yyyy-MM-dd`), cuerpo `{ taller: true }` o `{ taller: false,
  dias: [{ dia, entrada, salida }] }`: crea o sustituye el periodo de ese día. Sin Idempotency-Key, como «Cambiar roles»: repetir
  la petición deja lo mismo (la clave es el «desde»). Responde la lista de periodos actualizada.
- **`DELETE /api/usuarios/{idUsu}/horario/{desde}`**: borra ese periodo (404 si no existe).
- Errores: 404 si el usuario no existe; 409 si no tiene ficha de técnico (`ID_TEC` nulo) o no tiene el rol Técnico (solo al
  guardar; leer y borrar se permiten). 422 si: la fecha no es válida; un periodo propio sin días; un día repetido o fuera de
  1..7; una hora que no es `HH:mm`; la salida no es posterior a la entrada. Mensajes en castellano, como los demás de la
  página.
- Log `CAMBIAR_HORARIO` al guardar y `BORRAR_HORARIO` al borrar, en texto: «Técnico 3, desde el 01/09/2026: L–V 8:30–14:30
  (antes: como el taller)» / «Técnico 3: borrado el periodo desde el 01/09/2026 (L–V 8:30–14:30)».
- Quitar el rol Técnico **no** borra los periodos (la ficha de técnico se queda, igual que su historial); si vuelve a ser
  técnico, recupera los suyos.

## Web

### Gestión › Usuarios

- **`columnas.tsx`**: en Acciones, un botón **Horario** (icono `Clock` de lucide, 18 px, como `UserCog`) detrás de «Cambiar
  roles», **solo en usuarios con rol Técnico**; en los demás queda el hueco para que los iconos no bailen. La columna de acciones
  pasa de 110 a 160 px, y los botones no se encogen (en el móvil, 140 px los aplastaba en las filas de técnico).
- Debajo del nombre, si **hoy** tiene horario propio, una etiqueta pequeña verde azulada con el reloj: **«L–V 8:30–14:30»** si
  todos los días que trabaja son seguidos y con la misma franja; si no, **«Horario propio · 24 h»**. El `title` dice desde
  cuándo y las horas de la semana.
- **`HorarioDialog.tsx`** (nuevo, como `CambiarRolesDialog`): título «Horario de Fulano», subtítulo «usuario · se usa para su
  carga de trabajo, el reparto automático de glass y las estadísticas». Pide `GET …/horario` al abrir. Dos partes:
  - **Editor** («Nuevo periodo» o «Editando el periodo desde el dd/mm/aaaa»):
    - **Desde** (`<input type="date">`, hoy por defecto) y al lado qué pasará: «El horario de antes vale hasta el 14/12/2026»
      o, si ese día ya tiene periodo, «Guardar sustituye este periodo».
    - **Como el taller** / **Horario propio**. Con «Como el taller», una nota con el horario del taller (40 h a la semana) y que
      cambia con él.
    - Con «Horario propio»: 7 filas (lunes a domingo) con casilla **trabaja**, **entrada** y **salida** (`<input type="time">`,
      pasos de 15 min) y las horas del día a la derecha; **«Copiar el lunes a los demás días que trabaja»**; el total «Semana:
      30 h · taller 40 h»; y la nota de la media hora de comida.
    - El editor arranca con el horario vigente hoy. Al marcar un día que no se trabajaba, sale con la franja del taller de ese
      día (8:30–14:30 en fin de semana).
    - **Guardar periodo** apagado si hay un error (dicho en rojo: «Pon desde qué día vale», «Marca al menos un día de trabajo,
      o elige “Como el taller”», «La salida tiene que ser posterior a la entrada: Martes») o si no cambia nada («Es el mismo
      horario que ya tiene ese día» / «No has cambiado nada»). Un error del servidor sale en la misma línea roja.
    - «Nuevo periodo» (solo mientras se edita uno) vuelve al editor vacío.
  - **Periodos**, del más nuevo al más viejo: «Desde el 01/09/2026 en adelante» / «Desde el 01/06/2026 hasta el 31/10/2026»,
    con la marca **hoy** en el vigente (fondo verde claro) o **futuro**, y debajo el contenido agrupado por franjas («L–M
    8:30–18:00 · X 8:30–13:00 · J 8:30–17:00 · V 8:30–14:30 · 36,5 h/semana» o «Como el taller · 40 h/semana»). Botones
    **Editar** (lo carga en el editor) y **Borrar** (pide confirmar con un segundo clic: «¿Borrar?»). Sin periodos: «Ninguno:
    usa el horario del taller desde siempre».
  - Abajo, **Cerrar**. Cada guardado o borrado se aplica al momento (no hay un «Guardar» general).
  - Al guardar o borrar se recarga `CLAVE_USUARIOS` (que incluye los periodos del diálogo, `['usuarios', 'horario', idUsu]`). La
    carga de técnicos ya se vuelve a pedir tras cualquier escritura (regla general de `queryClient.ts`).
- **`horario.ts`** (nuevo, puro): `horasDia`, `horasSemana`, `etiquetaHorario`, `resumenDias`, `HORARIO_TALLER` (copia en la web
  del horario del taller, solo para pintar el editor; el que manda es el del servidor) y la validación.
- **`api.ts`**: `usePeriodosHorario(idUsu)`, `useGuardarPeriodo()` y `useBorrarPeriodo()`, como `useCambiarRoles()` (silencian
  el diálogo global, recargan si salen bien).

### Asignaciones › Carga de técnicos

- El cálculo ya viene del servidor: sin cambios en barras, colores ni orden.
- **`FilaTecnico.tsx`**: si `horarioPropio`, el tooltip añade la línea «Jornada de hoy: 6 h (horario propio)». Si `sinJornada`
  y `horarioPropio`, el texto pequeño dice **«no trabaja hoy»** en vez de «sin jornada hoy».
- La lista «Técnicos a asignar» del modal usa los mismos % del servidor: no cambia.

**En el móvil:** el diálogo de horario ocupa toda la pantalla (como las demás ventanas por debajo de 768 px desde la 1.6.0); en
cada día, el nombre y las horas van en una línea y la entrada y la salida debajo; en cada periodo, los botones bajan debajo del
texto. Sin anchos fijos. La tabla de Usuarios se desplaza en horizontal como hoy. El panel de carga no cambia.

### Versión

`package.json` de la web a **1.11.0** (la web enseña el número en producción). El servidor no lleva número en el `pom.xml`: se
marca con el tag `v1.11.0`.

## Pruebas

- **Servidor, puras:**
  - `HorarioTest`: la regla de la comida (9 / 8 / 6 / 6,5 / 4,5 h y las 6 h justas); `TALLER` da 9/9/8/8/6/0/0 y 40 h a la
    semana, y coincide con `Jornada.SALIDA`.
  - `PeriodosTest`: sin periodos → taller; fecha antes del primero → taller; en el día «desde» ya vale el nuevo y el día antes el
    viejo; un periodo «como el taller» corta uno propio; el «hasta» de cada uno.
  - `CargaTecnicosTest`: los de siempre pasan con la función del taller (mismos números); un técnico de 6 h el lunes con el
    mismo trabajo sale con 9/6 del % del de 9 h; con su día libre, `sinJornada` y 0 %, mientras los demás tienen su %.
  - `PrediccionGlassTest`: los de siempre pasan con el taller; con la misma carga en fracción de 9 h, gana el de 40 h frente al
    de 30 h; el de 30 h gana si su carga es menor de 3/4 de la del otro.
- **Servidor, API y DAO:** `GET`, `PUT` (crear, sustituir, taller, cada 422, 409 sin técnico, 403 sin ADMIN, log) y `DELETE`
  (404, log) de `…/horario`; `vigentes(fecha)` con varios técnicos y periodos; `GET /api/usuarios` con `horarioDesde` y `horarioDias`;
  `carga-tecnicos` con `horasHoy` y `horarioPropio`. `OpenApiContractTest` con el contrato nuevo y `schema.d.ts` regenerado en
  la web.
- **Web (Vitest):** `horario.test.ts` (horas, etiqueta seguidos / no seguidos, resumen por franjas, validación);
  `HorarioDialog.test.tsx` (editor nuevo con el vigente, «sustituye» al elegir una fecha con periodo, copiar el lunes, día
  marcado con la franja del taller, Guardar apagado sin cambios y con error, cuerpo y URL enviados, Editar carga el periodo,
  Borrar con doble clic); `columnas.test.tsx` (reloj y etiqueta solo en técnicos con horario propio hoy); `FilaTecnico` («no
  trabaja hoy» y la línea de jornada en el tooltip).
- **Preprod:** E2E `horario-tecnico.spec.ts` con datos por API y limpieza, sobre el técnico de prueba de
  siempre (`E2E_TEC_PRUEBA`, no crea usuarios): mira el letrero de PREPRODUCCIÓN antes de escribir nada, le asigna trabajo,
  le pone L–V 8:30–14:30 desde hoy y comprueba que su % en el panel es 9/6 del de antes (o «no trabaja hoy» si el día de la
  prueba no tiene franja) y la etiqueta en Usuarios; se salta si ese técnico ya tiene periodos; al final borra el periodo y la
  asignación. El periodo pasado y la lista de periodos quedan en las pruebas del diálogo y del servidor. Prueba visual de escritorio: solo debe cambiar Usuarios (columna de acciones).

## Despliegue

Orden: migración SQL (crear las dos tablas) → servidor → web. Corte de segundos, solo añade y la vuelta atrás es simple: se
puede subir en horario. Tras subir, todos siguen con el horario del taller y la carga no cambia.

**Datos iniciales (paso del guion de producción, con Imad):** meter desde la pantalla los horarios reales, con sus fechas:
la persona de L–V 8:30–14:30 (¿desde qué día?), el técnico de media jornada los miércoles hasta el 1 de noviembre de 2026, y
los dos al 75 % desde el 1 de septiembre de 2026. El programa externo guarda esos casos como un **factor** (0,75); aquí hace
falta su entrada y salida de cada día, que tiene que dar Imad.

## Fuera de alcance

- **Estadísticas** («en jornada» y puntos por jornada con el horario de cada uno en cada fecha): las hace la sesión de
  Estadísticas con `HorarioDAO.periodos` y `Periodos.en(fecha)`. `Jornada.enJornada` no se toca aquí.
- Calendario de días sueltos (vacaciones, cambios de una semana) y pausas que no sean la media hora de comida.
- Cambiar el horario del taller desde la aplicación (sigue en el código; si cambia, cambia para todo el pasado de quien no
  tiene periodo propio, como hoy).
- Topes de reparaciones por técnico (que uno haga más o menos por hora que otro): sigue apuntado para más adelante.
- El cliente JavaFX (retirado).
