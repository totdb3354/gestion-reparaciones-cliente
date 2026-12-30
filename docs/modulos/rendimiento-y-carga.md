# Módulo «Rendimiento y carga» (panel de carga en puntos y Estadísticas › Carga por puntos)

Este documento cuenta el módulo tal como está en la rama de la **carga por puntos** (diciembre de 2026; el número de versión
se pone al salir). El porqué de cada decisión está en el spec
[`superpowers/specs/2026-12-17-carga-por-puntos-design.md`](../superpowers/specs/2026-12-17-carga-por-puntos-design.md) y en
la decisión [`decisiones/2026-12-17-carga-por-puntos.md`](../decisiones/2026-12-17-carga-por-puntos.md). Si el spec y este
documento no coinciden, manda este.

Los nombres y las cifras de este documento son de ejemplo («Técnico 1», «12,0 puntos»).

**Junto a la 1.15.0.** Las Estadísticas de la 1.15.0 (Estadísticas › Rendimiento del taller; ver
[estadisticas.md](estadisticas.md)) usan **el mismo grupo** (Taller o Apoyo) y **la misma tabla de puntos, ya igualada**: lo
que cambia aquí cambia allí. Las dos pantallas están en el menú: **Estadísticas › Rendimiento** (la de la 1.15.0, solo ADMIN,
`/estadisticas/dia`…) y **Estadísticas › Carga por puntos** (la de este módulo, RENDIMIENTO, `/estadisticas/rendimiento`);
solo una sale activa. Por qué siguen siendo dos, y cuándo se juntan:
[decisión del 21/12](../decisiones/2026-12-21-estadisticas-un-solo-equipo.md).

**La primera hora tras el despliegue.** La tarea de cada hora hace la base inicial sola: **calibra** la tabla de puntos por
fila con los días mezclados de los últimos 6 meses (§6.1), iguala glass, marco y láser con la tabla recién calibrada (§6.2)
y calcula el nivel y el objetivo de cada técnico (§5). Las cifras de las dos pantallas cambian en esa hora por la
calibración, la igualación y el equipo único, y la coincidencia de la 1.15.0 con el programa externo (1 493 de 1 510) se
pierde. Se aceptó así (responsable de IT, 21/12 y 22/12). Lo puesto a mano manda y no se pisa: quien quiera conservar un
valor lo **fija a mano** nada más desplegar. El Log guarda los valores de antes y de después (`CALIBRACION_PUNTOS`,
`IGUALACION_GLASS`).

## 1. Qué es

El panel de carga de Asignaciones medía **asignaciones** (cada una, una fracción fija de la jornada). Ahora mide **trabajo en
puntos**, con la valoración **v7** que el taller ya usaba en su programa externo de calidad:

| Pieza | Qué es |
|---|---|
| **La verde** | Los puntos exactos de las filas hechas hoy por el técnico |
| **La de arriba** | La verde más lo que se espera que quede de sus asignaciones abiertas (la estimación de su tipo menos lo ya hecho en cada una) |
| **El 100 %** | Su objetivo del mes escalado a sus horas de hoy (objetivo × horas de hoy ÷ 8). Sin objetivo (apoyo, o menos jornadas que el mejor tramo), su nivel o la mediana del taller |
| **El objetivo** | Su mejor tramo (la mejor media de 20 jornadas seguidas del año) más una parte de lo que le falta para la media de los mejores tramos y para la referencia del mejor. Se fija el día 1 |
| **La vista** | Estadísticas › Carga por puntos: el equipo, las tablas de puntos y estimación, y los pesos del objetivo |
| **El progreso** | Lo que ve cada técnico en la cabecera de la web: su «% hecho» del panel y su racha de días al 100 % (§2.10) |

El cálculo está todo en el **servidor**. Los puntos solo salen hacia quien tiene el rol **RENDIMIENTO** (el ADMIN lo tiene
siempre). Logística sigue viendo el panel solo en porcentajes, que ahora salen de los puntos.

```mermaid
flowchart LR
    F[Filas cerradas<br/>R, G y P] --> T[Tareas<br/>fila → tarea]
    T --> R[Reparaciones del técnico<br/>hueco de 3 días]
    TP[(Dificultad_puntos<br/>ERP o a mano)] --> P
    R --> P[Puntos por línea<br/>valores y reglas v7]
    H[(Horario de cada técnico<br/>y festivos)] --> J
    AU[(Ausencia<br/>días que no viene)] --> J
    P --> J[Jornadas<br/>horario laboral u hora extra]
    J --> N[Nivel y objetivo<br/>del mes]
    N --> OM[(Objetivo_mes)]
    P --> V[Verde de hoy]
    A[Asignaciones abiertas] --> Q[Lo que queda]
    TE[(Carga_estimacion<br/>ERP o a mano)] --> Q
    P --> Q
    OM --> C[Carga de hoy<br/>% y puntos]
    V --> C
    Q --> C
    AU --> C
    H -->|horas de hoy| C
    SD[(Salida_dia<br/>salida de hoy)] --> C
    C --> PC[Panel de carga]
    OM --> VR[Estadísticas › Carga por puntos]
    J --> VR
```

## 2. De dónde sale cada número

Código: el motor v7 está en el paquete `estadisticas` (`Tareas`, `Reparaciones`, `Puntos`, `Jornadas`, todo lógica pura, sin
Spring) y lo de esta versión en `rendimiento` (`Niveles`, `CalibracionDias`, `Nnls`, `IgualacionGlass`, `Estimaciones`,
`CargaPuntos`, puros; `RendimientoDAO`, `RendimientoService`, `TareaRendimiento` y `RendimientoController`).

### 2.1 De fila a tarea (`Tareas`)

Una **fila** es una línea de `Reparacion_componente` (sin las solicitudes) de un trabajo R o G cerrado, o un pulido P cerrado.
La tarea sale del prefijo de `Componente.TIPO`:

| Prefijo | Tarea | Prefijo | Tarea |
|---|---|---|---|
| `bat` | Batería | `carg` | Puerto de carga |
| `cha` | Chasis | `dg` | Digitalizador |
| `lcd` (y los acabados en `ic`) | Pantalla | `tapa` | Tapa trasera |
| `cam`, `flexcam` | Cámara | `mc` (en G) | Marco |
| `face` | Face ID | `g` + `i`/`ix` (en G) | Glass |
| `otro…` | Según el texto | trabajo P | Pulido |

Un **«otro»** se lee por su observación (sin tildes y en minúsculas; gana la primera regla que encaja): «abrir» y «cerrar»
(también con faltas: «abri», «cerar», «cerrrar», siempre al principio de palabra), «laser», lavado, **cámara** («camara» o
«cam frontal», sin «lente»: es la tarea Cámara), altavoz, botonera, **puerto de carga** («puerto» o «carga», salvo «puerto
sim» y «puerto esim»: es la tarea Puerto de carga), tapa, calibrar batería, lente, flex, sensor, micrófono, «pulir» y
**vibrador** («vibr…», «taptic»). Todo lo que no es abrir, cerrar, láser, cámara, puerto de carga, tapa ni pulir puntúa como
«otro». Un «otro» que solo anota una pantalla rota es una **nota** (0 puntos); en un trabajo G, un «otro» que no es láser,
abrir ni cerrar vale 0 («otro refurbish»). La misma pieza en el mismo teléfono, técnico y día cuenta una vez; la cantidad no
multiplica. Las reglas de texto están en el código: cambiarlas es una versión.

### 2.2 Valores y reglas (`Puntos`)

Valores de partida (v7; la migración solo añade los que falten y nunca pisa los que ya hay). Desde el despliegue los calcula el ERP (§6) y se pueden fijar a mano:

| Tarea | Puntos | Tarea | Puntos |
|---|---|---|---|
| Chasis | 3 | Glass / Marco | 0,625 cada uno |
| Pantalla / Puerto de carga | 1,5 | Pulido / Otro | 0,75 |
| Batería / Tapa / Face ID / Digitalizador | 1 | Abrir / Cerrar | 0,375 cada uno |
| Cámara | 0,7 | Láser | 0,25 |

Las tareas de la primera columna (y la cámara) son **principales**. Una **reparación del técnico** es todo lo que hace un técnico
a un IMEI con un hueco de 3 días como mucho (`union_dias`). En cada una, en este orden:

1. **Abrir y cerrar** puntúan solo si no hay ningún otro trabajo con puntos ni ninguna pantalla (el láser no cuenta). Como
   mucho 0,75.
2. **Principales:** la **tapa trasera con un chasis no suma** (0: cambiar el chasis ya incluye la tapa, desde el 22/12); la de
   más puntos, entera; las demás al **50 %** (`comb_segunda`). Batería con un chasis, **0,25** (`comb_bateria_chasis`).
3. Los **«otro»** suman como mucho **1,5** (`comb_tope_otro`); si pasan, se reducen en proporción.
4. Una reparación no pasa de **4** (`comb_tope_telefono`); si pasa, todas sus líneas se reducen en proporción.
5. Se ajusta **línea a línea**: cada línea conserva su día.

Ejemplos: batería + pantalla = 2; chasis + batería = 3,25; chasis + tapa = 3; abrir el lunes y cerrar el martes = 0,75, un teléfono.

### 2.3 La verde

> verde de hoy = suma de los puntos de sus líneas de hoy (también las de horas extra)

Las reparaciones se calculan mirando 3 días atrás. Con el alcance «Pedidos», solo las líneas de teléfonos con cliente.

### 2.4 La de arriba (`CargaPuntos`, `Estimaciones`)

> lo que queda de una asignación abierta = máx(estimación de su tipo − lo hecho en ella, 0)
>
> de arriba = verde de hoy + lo que queda de todas sus asignaciones abiertas (también las de días anteriores)

- **Tipos y estimación de partida:** reparación normal 1,14 · con chasis 3,38 · glass 1,43 · pulido 0,75.
- **Lo hecho en ella:** los puntos de las líneas del mismo técnico, IMEI y clase (R, G o P) desde su `FECHA_ASIG` (hasta 60 s
  después del cierre, porque «Terminar asignación» guarda y cierra a la vez).
- **En espera de pieza:** 0. **«Por cerrar»** no cambia nada.
- **Al cerrarla** deja de tener estimación: solo cuenta lo hecho.

Ejemplo, una normal estimada en 1,14: asignada → arriba 1,14 y verde 0; guarda una batería → verde 1 y arriba 1,14; guarda
una pantalla → verde 2 y arriba 2; cierra → las dos en 2.

### 2.5 El 100 % de cada técnico (`Niveles`)

> nivel = puntos en horario laboral / jornadas en horario laboral, en el último año antes del día 1 del mes
>
> 100 % de hoy = objetivo del mes × horas laborales de hoy / 8 (sin objetivo: nivel o mediana del taller, en lugar del objetivo)

- **Ventana (desde la 1.18.4):** los 12 meses anteriores al día 1 (**un año**),
  **nunca antes del 06/07/2026** (`Niveles.SUELO`: antes el ERP no tenía todas las reparaciones). Hasta julio de 2027 la
  ventana es «desde julio». **Dos ventanas:** el nivel, el mejor tramo y la mejor semana usan el año; la calibración (§6.1), la
  igualación de glass (§6.2) y la estimación por asignación (§6.3) **siguen en 6 meses** (constantes separadas).
- **Jornada:** un día con trabajo en horario laboral, ponderado por sus horas (un lunes de 9 h son 1,125 jornadas). Los días
  sin trabajo no cuentan. **Horario laboral:** el de cada técnico (Gestión › Usuarios) con 15 min de margen después de la
  salida. Fuera de él, sábados, domingos y festivos (`Calendario_festivo`) es **hora extra**: cuenta en la verde y en lo que
  genera el taller, no en el nivel.
- **Un día que no viene** (§4) no es jornada, y lo que tenga ese día no entra en su nivel.
- **Técnico nuevo:** su nivel es lo suyo desde la primera jornada. Solo sin ninguna jornada con puntos usa la **mediana del
  taller**: la de los niveles del equipo con 60 jornadas o más (`OBJ_MIN_EQUIPO`); si nadie llega, la de todos los del
  equipo con nivel propio. El apoyo no entra.
- **Apoyo:** no tiene nivel ni objetivo; su 100 % es la mediana del taller.
- **Desde la 1.18.4 el 100 % es el objetivo:** quien asigna llena a cada uno hasta lo que se espera de él (un solo objetivo en el ERP). El nivel
  sigue siendo la base del objetivo y el rojo de Estadísticas. Quien no tiene objetivo (apoyo, menos jornadas que las *N* del mejor tramo) conserva su
  nivel o la mediana. Con la misma carga el porcentaje sale algo más bajo que con el nivel, y se asigna un poco más. La burbuja lo dice.
- **Inactivos:** salen de todo desde el siguiente cálculo; lo que hicieron sigue en la línea «Taller».
- **Las horas de hoy** son las de su horario o, si tiene una salida marcada para hoy, las que salen de ella (§2.8).
- Sin jornada hoy: «—». Las barras saturan al 100 %; la cifra sigue.

### 2.6 El objetivo del mes

Desde la 1.18.4. Se calcula el día 1 (y al rehacer el mes), con las medidas del
último año de cada técnico, solo para el grupo Taller. Las reglas de medición, con el mismo ejemplo, están en
[reglas-de-medicion.md](../reglas-de-medicion.md) §8; el porqué, en la decisión
[2026-12-23](../decisiones/2026-12-23-objetivo-por-racha-y-mejor-semana.md).

En el código, la base y la API el mejor tramo sigue llamándose `racha` (`Rachas`, `RACHA`, `P_RACHA`); en la pantalla es **«Mejor tramo»**.

| Medida | Qué es |
|---|---|
| **Nivel** | puntos ÷ jornadas del año: base del objetivo, los colores, la mediana del taller y el 100 % del panel de quien no tiene objetivo |
| **Mejor tramo** | la mejor media de *N* jornadas seguidas del año (`OBJ_MIN_OBJETIVO`, 20 de partida). Los días sin jornada no cortan el tramo. Empate: el más reciente. Con menos de *N* jornadas, no hay mejor tramo ni objetivo |
| **Mejor semana** | su semana de lunes a domingo con más puntos por jornada, con 4 días con jornada o más (`MIN_DIAS_SEMANA`). Empate: la más reciente |

> objetivo = R + p_media × (M − R) + p_ref × (referencia − R), cada paréntesis solo si es positivo
>
> objetivo del día = objetivo × horas laborales de hoy / 8

- **R** = su mejor tramo. **M** = media de los mejores tramos de los que cuentan en el equipo (él incluido). **El mejor** = el del
  tramo más alto de los que cuentan (empate: más jornadas; luego, el de menor id). **Referencia** = (mejor semana del mejor +
  mejor tramo del mejor) ÷ 2, y nunca menos que el mejor tramo del mejor.
- **Cuentan en el equipo:** grupo Taller, activos, con mejor tramo y `OBJ_MIN_EQUIPO` jornadas o más (60). Quien no llega tiene su
  objetivo pero no mueve el de los demás. Si nadie cuenta, no hay media ni referencia y el objetivo es el mejor tramo.
- **Pesos:** `OBJ_PESO_MEDIA` 10 % y `OBJ_PESO_MEJOR` 25 % (cada uno de 0 a 100, y juntos menos de 100: el servidor no deja
  guardar otra cosa). Así el objetivo **siempre crece con el mejor tramo**: se pide más a quien más hace y más subida a quien menos
  hace. El mejor también sube (su parte de la referencia es (mejor semana − mejor tramo) ÷ 2 ≥ 0). Un tramo por encima de la
  referencia (solo con menos de 60 jornadas) se queda en su mejor tramo: no baja.
- **Sin objetivo:** el apoyo y quien no tiene mejor tramo. Su nivel propio sigue saliendo con cualquier jornada con puntos; sin
  ninguna, el panel usa la mediana del taller.

Ejemplo (valores inventados; media de mejores tramos 17,7; el mejor tiene mejor tramo 21,0 y mejor semana 24,0 → referencia 22,5):

| Técnico | Mejor tramo | Hacia la media | Hacia la referencia | Objetivo |
|---|---|---|---|---|
| A (el mejor) | 21,0 | 0 | 0,25 × 1,5 = 0,38 | 21,38 |
| B | 18,0 | 0 | 0,25 × 4,5 = 1,13 | 19,13 |
| C | 16,0 | 0,1 × 1,7 = 0,17 | 0,25 × 6,5 = 1,63 | 17,80 |
| D | 14,0 | 0,1 × 3,7 = 0,37 | 0,25 × 8,5 = 2,13 | 16,50 |

```mermaid
flowchart TD
  D[Días con jornada de cada técnico<br/>en el último año] --> N[Nivel = puntos ÷ jornadas]
  D --> R[Mejor tramo = mejor media de N jornadas seguidas]
  D --> S[Mejor semana = semana con más puntos por jornada<br/>4 días con jornada o más]
  R --> EQ{Taller, activo y<br/>60 jornadas o más}
  EQ -->|sí| M[Media de mejores tramos]
  EQ -->|sí| B[El mejor: tramo más alto]
  B --> REF[Referencia = max de mejor semana + mejor tramo entre 2, y mejor tramo del mejor]
  S --> REF
  R --> O[Objetivo = R + p_media × M − R + p_ref × Referencia − R<br/>cada parte solo si es positiva]
  M --> O
  REF --> O
  PAR[Valores del mes<br/>guardados en Objetivo_mes] --> O
  G[Guardar en Objetivos] -.->|solo Parametro: no rehace el mes| PAR2[Parametro<br/>para el próximo mes]
  N -->|sin objetivo| P[Panel de carga: 100 % de hoy]
  O -->|objetivo × horas de hoy ÷ 8| P
  O --> P2[Técnicos · Estadísticas]
```

- **Un solo objetivo en el ERP:** Estadísticas › Rendimiento del taller ya no calcula el suyo («la mitad del camino hasta la
  media del resto» o «mantener»): lee el del mes en curso de `Objetivo_mes` (ver [estadisticas.md](estadisticas.md)).
- **Al desplegar se rehace el mes en curso** con la regla nueva: la tarea de cada hora rehace el mes si sus filas no tienen
  `REGLA = 'RACHA'`. Los meses ya guardados no se tocan.
- **Vista previa de Objetivos:** cambiar *N* obliga a recalcular los mejores tramos. El servidor guarda en memoria la serie de días de
  cada técnico del último rehacer; la vista previa la usa y, si no está (servidor reiniciado), la rehace leyendo el año.
- **Tiempo:** el rehacer lee el doble de eventos que con 6 meses. Se mide en preprod con la copia de producción; si pasa de
  unos segundos, las peticiones que lo lanzan (guardar la tabla de puntos, un día que no viene, el grupo) lo dejan apuntado
  para la tarea de cada hora (`apuntarRehacer`). El límite de 15 s por petición no se sube.

Un objetivo solo de puntos premia la rapidez: no debe usarse solo, sin mirar la calidad, para premiar o penalizar.

### 2.7 Si el cálculo en puntos falla

`GET /api/reparaciones/carga-tecnicos` sigue respondiendo con los **porcentajes de antes** (fracciones de 9 h, los topes de
`CargaTecnicos`) y sin puntos. Pasa si falla una consulta o si aún no hay niveles del mes ni mediana (el primer arranque,
hasta la primera vuelta de la tarea de cada hora). Se apunta un aviso en el log del servidor.

### 2.8 Salida del día («Sale hoy a las…», 1.20.0)

RENDIMIENTO y ADMIN pueden decir, desde el reloj de la fila del panel, que un técnico sale hoy (o cada día hasta una fecha) a
otra hora: se queda más o se va antes. Spec:
[2026-12-28-salida-del-dia-design.md](../superpowers/specs/2026-12-28-salida-del-dia-design.md); el porqué, en la
[decisión del 28/12](../decisiones/2026-12-28-salida-del-dia.md).

> horas de hoy = salida marcada − entrada de su horario, menos 30 min de comida si pasa de 6 h

```mermaid
flowchart LR
  H["Horario del técnico:<br/>entrada y salida de hoy"] --> V{"¿Salida marcada hoy?"}
  S[("Salida_dia")] --> V
  V -->|no| HN["Horas de su horario"]
  V -->|sí| A{"¿Hoy no viene?"}
  A -->|sí| HN
  A -->|no| E{"¿Es posterior<br/>a su entrada de hoy?"}
  E -->|no| HN
  E -->|sí| HS["Horas = salida − entrada<br/>(− 30 min si pasa de 6 h)"]
  HN --> C["100 % de hoy = objetivo × horas ÷ 8"]
  HS --> C
  C --> P["Barras y % del panel de carga"]
```

Ejemplo: entra a las 8:30, su salida normal es a las 14:30 y su objetivo son 18 puntos. Con su horario son 6 h y su 100 % de hoy
son 13,5 puntos; con «sale a las 18:00», 9 h y 20,25 puntos.

**Solo cambia el panel de hoy.** Es una ayuda para repartir a ojo, no otra medida: las jornadas, el nivel, el mejor tramo, el objetivo
del mes, las Estadísticas, la calibración, la igualación y el reparto automático de glass siguen leyendo el horario. Guardar no
rehace ningún mes. Por eso:

- lo que cierre más de 15 min después de su salida **normal** sigue siendo hora extra (§2.5), aunque tenga la salida marcada:
  cuenta en la verde y en lo que genera el taller, no en su nivel, su mejor tramo ni su objetivo;
- si se va antes, ese día sigue valiendo en su nivel las horas de su horario. Un día entero que no viene se marca en §4.

**Reglas al marcar** (`Salidas`, lógica pura; la ventana las repite solo para el resumen de antes de guardar):

- **Hora:** la API la acepta en cuartos de hora, de 6:00 a 21:00. El desplegable ofrece solo en punto y y media, desde la primera
  que deja al menos 30 min tras la entrada, más su salida normal y la ya marcada hoy si no caen en ellas (entra a las 8:15 → 9:00,
  9:30…, con 14:15 en su sitio). Su salida normal de hoy vale siempre, aunque no cumpla la regla de la API (el horario admite
  cualquier hora); con «Hasta el…», solo si todos los días del rango salen a esa hora: si no, 422.
- **Días:** solo hoy, o desde hoy hasta una fecha (como mucho, hoy + 31 días). La API da por hoy un `hasta` vacío, pero la ventana
  manda siempre la fecha, también con «Solo hoy»: si en el servidor ya es otro día, 422 en vez de marcar uno que no se ha visto.
  Entran sus días laborables: de lunes a viernes, sin festivos, con franja en su horario de esa fecha y sin la marca de que no viene. «Hasta el…» viene en su último día laborable de
  esta semana; si no le queda ninguno (los viernes), en el último de la siguiente; si tampoco, en el próximo que tenga.
- **Su salida normal no se guarda:** marcarla borra la fila de ese día, si la había.
- **Una salida que no es posterior a la entrada** de un día no se marca. Ese día vuelve en `saltados` y, si ya tenía otra salida
  marcada, la conserva.
- **Todo el `PUT` es una transacción:** las salidas y su línea del Log se guardan juntas o no se guarda nada. Va en READ
  COMMITTED porque lee antes de escribir: con el aislamiento por defecto, MariaDB daría el error 1020 si dos personas cambian la
  misma fila a la vez. Las filas se escriben por fecha, para que dos guardados a la vez no se bloqueen entre ellos. Si no cambia
  nada, no hay Log.
- **Aviso en directo:** al guardar, los paneles de las demás pantallas vuelven a pedir la carga (`AvisoEscriturasTallerFilter`, como
  cualquier escritura de `/api/tecnicos`).

**Al leerla:** si hoy está marcado como que no viene, gana «Ausente»; si le cambiaron el horario y la salida ya no es posterior a su
entrada, se ignora. En los dos casos la fila sigue guardada y vuelve a valer si se deshace el cambio. Si falla la consulta, el
panel sale con el horario de cada uno y queda un aviso en el log del servidor.

### 2.9 La burbuja de la fila (1.20.0)

Al pasar el ratón por una fila del panel sale, a su izquierda (o donde quepa), el Tooltip del ERP (como el de «Trabajos» en IMEIs)
en lugar del `title` del navegador. También sale al llegar a la fila con el teclado, pero no con el foco que devuelve una ventana al
cerrarse (`soloConTeclado`, en `shared/ui/tooltip`). No coge el puntero: con el panel a la izquierda sale encima del reloj y se
llevaría su clic. La pinta `panel/BurbujaFila.tsx`. De arriba abajo:

- **Cabecera:** el nombre y el alcance del panel con sus dos %: «Total 65 % · 37 % hecho» o «Pedidos …».
- **Hecho hoy:** lo que ha guardado hoy, una línea por pieza o tarea: «3 Batería», «4 Chasis», «1 Otro · altavoz». Sin nada, «nada
  todavía».
- **Pendiente:** sus asignaciones abiertas por tipo: «2 normales», «1 en espera de pieza». Sin nada, «nada asignado».
- **La jornada de hoy**, si tiene horario propio o salida marcada («9 h (sale a las 18:00, marcado por …)»), y los puntos, solo con
  RENDIMIENTO.
- **«Click: ver sus asignaciones»**, si la fila se pulsa (LOGÍSTICA).

Quien hoy no viene o no trabaja lleva la burbuja sin las dos secciones; la del ausente dice además que el reparto automático de
glass no le da nada y que se le puede asignar a mano. «Pedidos | Total» cambia lo que cuentan las dos.

**De dónde sale «Hecho hoy».** De los mismos eventos que los puntos de hoy (`CargaPuntos.calcular`, que los agrupa con
`HechoPorTarea`; campo `hechoPorTarea` de la fila), en la misma pasada y sin consultas nuevas. En «Pedidos», solo los
IMEI con cliente. Antes contaba asignaciones cerradas, que a quien reparte no le dicen qué se ha hecho.

**Cada evento cuenta 1**, dé los puntos que dé:

- abrir y cerrar guardados en dos filas son «2 Abrir y cerrar»; en una sola fila, 1;
- una fila con cantidad 2 cuenta 1, como en los puntos;
- lo que da 0 puntos (abrir y cerrar junto a otro trabajo, la tapa con un chasis) también cuenta: el trabajo está hecho;
- lo que no es un evento no sale ni aquí ni en los puntos: un trabajo sin piezas, una fila que solo anota una pantalla rota, un
  IMEI no válido, la misma batería, chasis, pantalla, glass o marco repetida en el mismo teléfono y día, o un «pulir» de un
  teléfono que ese día ya tiene un pulido.

| Línea (siempre en este orden) | Tareas de `estadisticas/Tarea` |
|---|---|
| Batería · Chasis · Pantalla · Puerto de carga · Cámara · Face ID · Digitalizador · Tapa · Glass · Marco | la suya |
| Pulido | `PULIDO`, `PULIR` |
| Láser | `LASER` |
| Abrir y cerrar | `ABRIR`, `CERRAR`, `ABRIR_CERRAR` |
| Otro | `OTRO`, `SIN_COMENTARIO`, `OTRO_REFURBISH` |

El orden es fijo para que las líneas no bailen entre refrescos. «Otro» lleva detrás los detalles que el ERP reconoce, por orden
alfabético («3 Otro · altavoz, lavado/limpieza»), nunca el texto libre. Una tapa escrita a mano en un «otro» sale en «Otro», no en
«Tapa».

**Si la carga en puntos falla** (§2.7), `hechoPorTarea` va a `null` y «Hecho hoy» dice «no se pudo contar ahora»; «Pendiente» sale
igual, porque viene de las asignaciones.

### 2.10 El progreso del técnico: la foto de cada día y la racha (1.21.0)

Cada técnico del grupo Taller ve en la cabecera de la web (y en la del formulario de reparación, §9) su **«% hecho»** del panel (alcance Total) y su **racha**: los días laborables
seguidos al 100 % de su objetivo. El responsable ve los días de todos en la pestaña «Días al 100 %» (§9). Spec:
[2026-12-29-progreso-tecnicos-design.md](../superpowers/specs/2026-12-29-progreso-tecnicos-design.md); el porqué, en la
[decisión del 29/12](../decisiones/2026-12-29-progreso-tecnicos.md).

```mermaid
flowchart LR
  E[Eventos, asignaciones,<br/>horas y objetivo] --> C[CargaPanelService]
  C -->|deHoy| P[Panel de carga]
  C -->|compartida| M[MiProgresoService]
  C -->|deDiaCerrado| X[CierreDias]
  X --> F[(Progreso_dia)]
  F --> H[HistoricoProgreso<br/>+ ResultadoDia]
  A[(Ausencias, festivos<br/>y horarios de ahora)] --> H
  H --> R[RachaDias]
  R --> M
  R --> D[Dias100Service]
  M --> B[Barra del técnico<br/>cabecera de la web o del formulario]
  D --> T[Pestaña «Días al 100 %»]
```

**La misma cifra que el panel.** El panel, la barra y el cierre calculan la carga en `CargaPanelService` y redondean igual (`Math.round`):
99,5 se ve 100 % y cuenta; 99,49 se ve 99 % y no. Si en el panel baja (sale más tarde, se borra un trabajo), en la barra también.

- **Compartida:** el cálculo es para todos los técnicos a la vez y dura hasta 10 s; el panel, en cambio, calcula en cada petición. La olvida
  cada cambio que avisa en directo, **antes** de avisar, para que la petición que provoca el aviso no lea lo viejo: las escrituras del taller
  (reparaciones, glass, pulidos, asignaciones, solicitudes, teléfonos, técnicos), la tarea del urgente y, además, las del horario, los días
  que no viene, el grupo, los puntos por fila, la estimación y los valores de dificultad. Recibir piezas y cambiar stock no avisan: solo
  afectan a lo pendiente y a «terminado».
- **Si la carga en puntos falla**, `GET /api/mi-progreso` responde 503. Aquí no se usa la fórmula de respaldo del §2.7.
- **Nunca salen puntos ni la cifra del objetivo** hacia el técnico, tampoco en la respuesta del servidor.

**La foto** (`Progreso_dia`). Una fila por técnico activo del grupo Taller con horas ese día, también si estaba ausente: los dos porcentajes
ya redondeados, si tenía objetivo, sus horas, sus puntos y los que eran su 100 %. La escribe `CierreDias` al principio de la tarea de cada
hora (§5):

- cierra los días que falten entre `PROGRESO_CERRADO_HASTA` y ayer, del más antiguo al más nuevo, cada uno en su transacción;
- usa los eventos, las horas (con su salida marcada) y el objetivo **del mes de ese día**;
- lo pendiente son las asignaciones de los tres tipos creadas antes de medianoche que a esa hora seguían abiertas, aunque se cerraran
  después. Se leen **como estén al cerrar el día**: una reasignada cuenta para quien la tenga entonces, una cuya pieza ya ha llegado deja
  de estar en espera y una borrada no cuenta;
- cierra como mucho los 7 últimos días. Los anteriores se quedan sin fila y sale un aviso en el log;
- si un día no se puede cerrar (por ejemplo, porque fallan los puntos), tampoco se cierran los siguientes, y se reintenta a la hora.

**El resultado de un día** se decide al leer (`ResultadoDia`), con las ausencias, los festivos y los horarios de ese momento. Marcar hoy que
ayer no vino arregla su racha sin rehacer nada.

```mermaid
flowchart TD
  A[Día cerrado] --> B{¿Laborable para él y no ausente?}
  B -->|no| N[Ni suma ni corta]
  B -->|sí| C{¿Hay foto y tenía objetivo?}
  C -->|no| N
  C -->|sí| D{¿100 % o más?}
  D -->|sí| S[Suma un día]
  D -->|no| E{¿Le quedaba trabajo?}
  E -->|no| N
  E -->|sí| R[Corta la racha]
```

- **Racha actual** (`RachaDias`): los días que suman desde el último que corta. **Mejor racha:** la más larga del histórico, contando la que
  está en curso.
- **Hoy** se calcula en vivo y solo puede sumar: con el 100 %, objetivo y el día laborable para él, la racha enseña un día más; si no, la
  que traía. Nunca se corta antes de acabar el día.
- **Sin objetivo** (técnico nuevo): ve la barra contra su nivel o la mediana, como en el panel, y no ve la racha.
- **Hoy no viene o no tiene horario:** sin porcentaje, solo la racha.
- **Apoyo:** no ve nada y no tiene foto.
- Lo que está en espera de pieza no cuenta como pendiente, igual que en el panel.

## 3. Quién ve qué

| | TECNICO | LOGISTICA | RENDIMIENTO / ADMIN |
|---|:-:|:-:|:-:|
| Panel de carga (porcentajes) | | ✓ | ✓ (aunque no tenga LOGISTICA) |
| Su progreso en la cabecera: su «% hecho» y su racha (§2.10); el apoyo, no | ✓ (solo lo suyo) | | |
| Puntos en el panel (hecho / 100 %, objetivo del día) | | | ✓ |
| La etiqueta «hasta 18:00» y la burbuja de la fila, sin los puntos (§2.8 y §2.9) | | ✓ | ✓ |
| El reloj de la fila: marcar y quitar la salida del día (§2.8) | | | ✓ |
| Estadísticas › Carga por puntos (y editar tablas y pesos) | | | ✓ |
| La pestaña «Días al 100 %», con los días de todos (§9) | | | ✓ |
| Gestión › Usuarios: la lista y el reloj ⏱ (horario y días que no viene) | | | ✓ |
| Gestión › Usuarios: roles, grupo, altas, activar, borrar, contraseñas | | | solo ADMIN |

- **RENDIMIENTO** es un rol más de `Usuario_Rol`. Se da en Gestión › Usuarios. Desde el 22/12/2026 **se puede dar también a un técnico**
  (antes eran incompatibles): quien tiene los dos ve los puntos como cualquier RENDIMIENTO y conserva todo lo del técnico. Un técnico sin
  RENDIMIENTO sigue sin verlos. `RolesEfectivos` se lo da siempre al ADMIN, igual que LOGISTICA.
- El servidor no manda los campos de puntos a quien no tiene RENDIMIENTO: no basta con ocultarlos.

### Grupo del técnico: Taller o Apoyo

`Tecnico.PAPEL_ESTADISTICA` (`TALLER` o `APOYO`). Todos empiezan en Taller; el apoyo se marca a mano en la columna «Grupo» de
Gestión › Usuarios, **solo el ADMIN**: es el único control. El cambio va al Log (`PAPEL_ESTADISTICA`), avisa a la foto de las
Estadísticas y rehace el mes. Al desplegar se convierten los papeles de la 1.15.0: `REPARACION` y `CRISTAL` → `TALLER`;
`APOYO`, `NO_CUENTA` y `POSVENTA` → `APOYO`.

| Grupo | Su 100 % | Media, mejor y mediana | Objetivo | Lo que genera el taller |
|---|---|---|---|---|
| Taller | su objetivo (sin él, su nivel) | sí, con 60 jornadas o más | sí, con 20 o más | sí |
| Apoyo | mediana del taller | no | no | sí, aparte |

No hay grupos de reparación y de cristal: todos se comparan juntos, con la escala de glass igualada cada mes (§6.2).

## 4. Días que no viene

```mermaid
flowchart LR
    M[ADMIN o RENDIMIENTO<br/>⏱ › Días que no viene] -->|PUT marcar / quitar| A[(Ausencia)]
    F[Formulario: guardar con su asignación,<br/>✓ Guardar fila o Completar pulidos] -->|misma transacción, solo hoy| Q[Quita la marca de hoy<br/>y lo apunta en el Log]
    Q --> A
    A --> P[Panel: «Ausente», abajo]
    A --> G[Glass automática: no le da nada]
    A --> N[Nivel: no es jornada]
    A -->|día pasado| R[Rehace el mes]
```

- **Dónde:** Gestión › Usuarios › ⏱ › «📅 Días que no viene». Días enteros, sin motivo. Se marcan y quitan día a día y se
  guardan con «Guardar»; «Descartar» deshace lo no guardado. Hacia delante y hacia atrás (hasta un año).
- **«Hoy no viene»** marca hoy y guarda al momento.
- **Bloqueados:** festivos, fines de semana y días sin franja en su horario de esa fecha. El servidor responde 422 («El 25/12 es
  festivo.», «El 20/12 no trabaja según su horario.»).
- **Un día con trabajo no se marca:** «Ya ha registrado una reparación el 18/12 a las 9:15: ese día sí vino.». Cuenta lo
  registrado por él desde el formulario (`AusenciaDAO.trabajados`), con el mismo criterio que la quita automática: una
  corrección de Logística o una edición no cuentan.
- **Se quita sola:** si se registra desde el formulario un trabajo a su nombre en el día marcado de **hoy**, la marca se borra
  en la misma transacción y va al Log: «quitó que Técnico 1 no viene el 18/12: ha registrado una reparación a las 10:42»
  (firmado por ERP). Editar una reparación o corregirla desde Logística no la quita.
- **Efectos:** el panel lo pone abajo, bajo «No vienen hoy», con «Ausente» y sin barras ni % (para todos los roles); la glass
  automática no le da nada (se le puede asignar a mano); no es jornada para su nivel; lo que tenga ese día cuenta en lo que
  genera el taller.
- **Log:** `AUSENCIA` con quién, el técnico y los días marcados y quitados, en tramos («del 22/12 al 05/01 (9 días)»).
- Marcar o quitar un **día pasado** rehace el mes (cambian sus jornadas). Si ese recálculo falla, lo marcado queda guardado,
  el mes queda apuntado como pendiente y lo rehace la siguiente tarea de cada hora (§5).
- Fuera de alcance: medios días (cuentan como jornada entera) y el motivo.

## 5. Las tareas automáticas

Una sola tarea, **`TareaRendimiento`, cada hora** (la primera, tres minutos después de arrancar), hace lo que falte. Así no
depende de que el servidor esté encendido a una hora fija, y al desplegar deja la base inicial sola. Se apaga con
`rendimiento.tarea.activa=false` (las pruebas la apagan).

```mermaid
sequenceDiagram
    participant T as TareaRendimiento (cada hora)
    participant X as CierreDias
    participant S as RendimientoService
    participant D as Base
    T->>X: cerrarPendientes()
    X->>D: por cada día sin cerrar hasta ayer (7 como mucho): fotos y PROGRESO_CERRADO_HASTA, en una transacción
    T->>S: tareaHoraria()
    alt sin calibración este mes (despliegue o día 1)
        S->>D: días mezclados (6 meses) → MEDIDO, MARGEN, MINUTOS, CASOS y, además, PUNTOS y PUNTOS_ERP de las que pasan → CALIBRACION_MES
    end
    alt mes calibrado y sin igualación
        S->>D: R y G (6 meses) → glass, marco y láser = v7 × R/G (sin tocar lo puesto a mano) → Igualacion_glass
    end
    alt sin niveles del mes, la tabla acaba de cambiar o el mes quedó pendiente
        S->>D: nivel, mejor tramo, mejor semana y objetivo de cada técnico, en el último año (sin los días que no viene) → Objetivo_mes
    end
    S->>D: ¿estimación calculada hoy?
    alt no
        S->>D: media de 6 meses por tipo → Carga_estimacion (sin tocar lo puesto a mano)
    end
```

- Cada paso va por separado: si uno falla, se apunta en el log del servidor, los demás siguen y se reintenta en una hora.
- **El cierre de los días va el primero** (§2.10): el día 1 hay que guardar el último día del mes antes de que la calibración y la igualación
  cambien la tabla de puntos. Si falla, queda un aviso en el log, el resto de la tarea sigue y se reintenta en una hora; si pasa un día 1,
  ese día puede cerrarse con la tabla nueva y variar un poco.
- **La calibración, una vez al mes y la primera:** si `Parametro CALIBRACION_MES` no es el mes en curso, calibra (§6.1) y lo
  apunta al terminar. Si falla, no se apunta y se reintenta en una hora; mientras, la igualación espera, para medir siempre
  con la tabla calibrada. Siempre que lo intenta, avisa a la foto de las Estadísticas y rehace el mes.
- **La igualación, una vez al mes:** si el mes en curso no tiene fila en `Igualacion_glass`, detrás de la calibración. Va fuera de
  «si no hay niveles»: si algo rehízo el mes el día 1 antes que la tarea, se hace igual. Si escribe (aunque falle a medias),
  avisa a la foto de las Estadísticas y rehace el mes; si falla, se reintenta en una hora.
- **Mes pendiente.** Si un recálculo del mes falla (el de la propia tarea, el de un día pasado que no vino, el de un cambio de
  grupo o el de guardar la tabla de puntos), el mes queda apuntado como pendiente y se vacía la caché de la vista. La
  siguiente tarea de cada hora lo rehace; si vuelve a fallar, sigue apuntado. El apunte vive en memoria: si el servidor se
  reinicia se pierde, y el día 1 se rehace todo igual.
- **Otras cosas rehacen el mes en curso** (nivel y objetivo): guardar la tabla de puntos, cambiar el grupo de un técnico y
  marcar o quitar un día pasado que no vino. Cambiar los valores de la pestaña Objetivos no lo rehace: se aplican el día 1
  siguiente. Cada mes guarda los cuatro valores con que se calculó (`P_PESO_MEDIA`, `P_PESO_REF`, `P_RACHA`, `P_MIN_EQUIPO`)
  y los recálculos del mismo mes usan esos, no los de `Parametro`; el primer cálculo del mes (el día 1, o el de después de
  desplegar) toma los de `Parametro`. La pestaña Técnicos explica el objetivo con los valores del mes (la vista lleva
  `parametros`, o nulo si el mes no los tiene) y su fila «Media del equipo» usa el mínimo del mes. El panel de carga calcula la
  mediana del taller, su respaldo para quien no tiene nivel propio, con ese mismo mínimo del mes.
  Cambiar la estimación no rehace nada.
- El `PUT /api/valores-dificultad` antiguo (ADMIN, la web ya no lo usa) guarda en su propia transacción READ COMMITTED
  (`ValoresDificultadService.guardar`) y rehace el mes **después del commit, fuera de toda transacción**: dentro bloqueaba las
  filas mientras leía 6 meses, podía dar el error 1020 de MariaDB y la vista podía guardar datos sin confirmar.
- El día 1 la tarea lee 6 meses dos veces (calibración e igualación), el año del nivel y del mejor tramo, y otros 6 meses la estimación. La calibración se
  midió con la copia de producción (objetivo: menos de 30 s); el total, medirlo en preprod.

## 6. Las tablas: valor del ERP o puesto a mano

Las dos tablas van juntas en la pestaña **Puntos** (desde la 1.18.2): el valor del ERP se ve **atenuado**; el puesto a mano,
**en negrita** con el botón **«↺ ERP …»** (con el valor del ERP), que lo devuelve al del ERP. Lo puesto a mano manda y el ERP no
lo toca. Guardar pide confirmar con la lista de cambios. En la de puntos por fila **el ERP calcula las calibrables** (§6.1) y
glass, marco y láser (§6.2); batería (la referencia), abrir, cerrar, revisión y las reglas se cambian a mano: salen normales y
sin botón. Las reglas para quien usa los puntos, sin código: [reglas-de-medicion.md](../reglas-de-medicion.md).

### 6.1 Puntos por fila (`Dificultad_puntos`) y calibración por días mezclados (`CalibracionDias`)

`PUNTOS` es siempre el vigente; `PUNTOS_ERP`, el último cálculo; `A_MANO`, si manda el puesto a mano; `MEDIDO`, `MARGEN`,
`MINUTOS`, `CASOS` y `CALCULADO_AT`, la última medida. Tres decimales.

**Cada mes, la tarea de cada hora calibra la tabla** (spec 2026-12-22;
[decisión](../decisiones/2026-12-22-calibracion-por-dias-mezclados.md)):

- **Días:** los de los técnicos del grupo Taller, activos o no, en la ventana de la tabla (6 meses, desde el suelo; el nivel usa un año), con
  horario ese día, sin festivos, sin días que no vino y sin días de glass. Minutos del día = horas de su horario × 60; lo
  anotado como hora extra no entra. Se quita el 5 % de días con menos y el 5 % con más puntos v7 por hora.
- **Unidades:** cada evento que no es extra es una unidad de su tarea (sin reglas de combinación). Otro + sin comentario van
  juntos; pulido + pulir; glass + marco; abrir + cerrar cuenta 1 en cada una. Lo que tiene menos de 40 unidades va a una
  columna común («pocas») que no da valor.
- **Ajuste:** minutos del día = Σ unidades × minutos de cada tarea ÷ velocidad del técnico. Se alterna NNLS
  (`Nnls`, Lawson–Hanson sobre la matriz de Gram) para los minutos y mínimos cuadrados por técnico para la velocidad, con la
  media de velocidades en 1.
- **Puntos:** minutos de la tarea ÷ minutos de una batería × valor de la batería (1), con dos decimales. La batería es la
  referencia y no cambia.
- **Margen:** 200 remuestreos de días con la semilla del mes (año × 100 + mes); mitad del intervalo del 5 % al 95 %, en %.
- **Con menos de 200 días o menos de 40 baterías** no se calibra ese mes (va al Log y no se toca nada).

| Fila calibrable (chasis, pantalla, tapa, cámara, puerto de carga, Face ID, digitalizador, otro, pulido) | Vigente | Del ERP |
|---|---|---|
| Menos de 40 unidades | igual | igual |
| Margen de más de ±20 % | igual | igual |
| Puesta a mano | igual | = medido |
| Se mueve menos de 0,05 | igual | igual |
| Se mueve 0,05 o más | = medido | = medido |

La medida se guarda siempre. Log: `CALIBRACION_PUNTOS` («Calibración por días mezclados: 288 días, batería 20,0 min. chasis
3,0 → 3,3; pantalla: margen; otro: a mano»). Glass, marco y láser los lleva la igualación (§6.2); abrir y cerrar (0,375
cada uno), la revisión y las reglas, a mano, sin botón «↺ ERP».

```mermaid
flowchart TD
    A[Día 1: tarea de cada hora] --> B{¿CALIBRACION_MES = este mes?}
    B -->|no| C[Calibración: días mezclados → medida de cada fila]
    C --> D[Aplica las que pasan; guarda la medida; Log]
    D --> E[Apunta CALIBRACION_MES]
    C -->|falla| X[Se reintenta en una hora; la igualación espera]
    B -->|sí| F{¿Igualación este mes?}
    E --> F
    F -->|no| G[Igualación de glass con la tabla calibrada]
    F -->|sí| H
    G --> H[Aviso a la foto de Estadísticas y rehacer el mes]
```

El servidor arma un texto **«Medido»** por fila (`GET /api/rendimiento/puntos-fila`, campo `medido`). Desde la 1.18.2 la pestaña
**no lo enseña** (solo Tarea y Puntos; decisión del 23/12); el motivo de cada fila queda en el Log `CALIBRACION_PUNTOS`. Los
textos:
- batería: «referencia · 1 punto = 20,5 min · 3.175 casos»;
- calibrable aplicada: «medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01»;
- calibrable igual: «… · igual»;
- poco precisa: «medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica»;
- con pocos casos: «pocos casos (12; hacen falta 40)»;
- a mano: «medido 0,92 · ±12 % · manda el valor a mano»;
- antes de la primera calibración: «se mide el día 1 con los días de trabajo»;
- glass, marco y láser: lo de la igualación;
- abrir, cerrar y revisión: «a mano».

Al guardar se rehace el mes. Log: `PUNTOS_FILA`, con la clave, el antes y el después.

**Antes (hasta el 22/12):** la calibración por huecos entre teléfonos (`CalibracionFilas`) medía cuándo apuntan los técnicos
y no lo que cuesta cada tarea; se apagó
([decisión](../decisiones/2026-12-22-calibracion-por-tiempo-apagada.md)) y su código se borró con esta versión.

### 6.2 Igualación de glass, marco y láser (`IgualacionGlass`)

Un día completo vale lo mismo en todas las líneas. La de glass trabaja en tandas y no se mide por tiempo: se iguala con la de
reparación, una vez al mes, en la ventana de la tabla (6 meses) y con los técnicos del grupo Taller:

- **Día de reparación:** un día de un técnico en horario laboral, de 0,5 jornadas o más, con el 10 % o menos de sus puntos en
  glass, marco o láser. **Día de glass:** igual, con el 90 % o más en la línea de glass (glass, marco, láser y lo que acompaña
  a un trabajo G). Los mixtos no entran en la medida. Los días que no viene, tampoco.

> R = puntos / jornadas de los días de reparación (con la tabla vigente salvo glass, marco y láser, que van en v7; en los
> días de reparación casi no pesan)
>
> G = lo mismo en los días de glass, con glass, marco y láser en su v7
>
> glass = 0,625 × R/G · marco = 0,625 × R/G · láser = 0,25 × R/G (tres decimales, siempre sobre la v7)

- Con menos de 30 días de cada tipo se quedan los valores de antes.
- La medida de cada mes se guarda en `Igualacion_glass` y el texto «Medido» de esas tres dice «igualado: día de glass 12,0 →
  día de reparación 13,2 (factor 1,10; 150 y 300 días)» (o «se iguala el día 1 con la línea de reparación» si aún no hay).
- Log: `IGUALACION_GLASS` con R, G, el factor, los días y las claves que cambian.
- **Límite:** iguala líneas, no personas. Si toda la línea de glass fuera más lenta, no se vería. `GET
  /api/rendimiento/escala-glass` enseña R y G de cualquier rango (con la v7 o con la tabla vigente) para vigilarlo.

### 6.3 Estimación por asignación (`Carga_estimacion`)

Cada noche (la primera vuelta de cada día): media de los puntos hechos en las asignaciones **cerradas** de cada tipo en los
últimos 6 meses (desde el suelo), sin las que se cerraron sin ningún punto. Con menos de 30, se queda el último valor, con dos
decimales. Cambiarla a mano solo cambia lo que queda de las abiertas. Log: `ESTIMACION_CARGA`.

### 6.4 Pesos y mínimos del objetivo (`Parametro`)

Desde la 1.18.4:

| Clave | De partida | Límites | Qué es |
|---|---|---|---|
| `OBJ_PESO_MEDIA` | 10 | 0-100 | Peso de la media de los mejores tramos |
| `OBJ_PESO_MEJOR` | 25 (pasa de 20 en la migración) | 0-100; con el anterior, menos de 100 | Peso de la referencia del mejor |
| `OBJ_MIN_OBJETIVO` | 20 | 5-120 | Jornadas seguidas del mejor tramo; también el mínimo para tener objetivo |
| `OBJ_MIN_EQUIPO` | 60 | 1-250 | Jornadas mínimas para contar en el equipo |

La pestaña enseña la vista previa de los objetivos que saldrían (`POST /objetivos/previa`, no guarda): por técnico, grupo,
nivel, mejor tramo, mejor semana, «objetivo de este mes» y «objetivo con estos valores». Log: `OBJETIVOS_RENDIMIENTO`.

## 7. Base de datos

Migración `sql/migracion-carga-puntos.sql` (servidor), sobre una base que **ya tiene la 1.15.0**. **No es aditiva**: convierte
el papel de cada técnico y cambia el tipo de una columna. **Va antes del servidor** (el guardado del formulario escribe en
`Ausencia`, y la 1.15.0 no entiende el papel convertido) y se lanza entera y en una sola sesión, con el servidor parado.
**En producción va fuera de horario**: el corte se estima en 40-60 s (guion de preprod: se mide allí).

```mermaid
flowchart TD
  A[Vista previa<br/>papeles, valores y claves que faltan] --> B[Copias Tecnico_papel_antes y<br/>Dificultad_puntos_antes, sin IF NOT EXISTS]
  B -->|ya existen| P[Se para sin tocar nada]
  B --> C[ENUM a seis valores → UPDATE → TALLER, APOYO]
  C --> D[Columnas nuevas de Dificultad_puntos<br/>+ INSERT IGNORE de las claves que falten]
  D --> E[A_MANO a lo que el admin cambió<br/>desde la 1.15.0]
  E --> F[Tablas nuevas, parámetros OBJ_*]
  F --> G[Comprobación]
```

- **Las copias van primero** y sin `IF NOT EXISTS`: si ya existen, la migración se para en la primera sentencia (ya se migró,
  o falta acabar una vuelta atrás).
- **Papel:** el ENUM pasa por seis valores (con `TALLER`), se convierte con un `UPDATE` (REPARACION/CRISTAL → TALLER;
  APOYO/NO_CUENTA/POSVENTA → APOYO) y queda `ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'`.
- **Nunca se pisa `Dificultad_puntos.PUNTOS`.** Solo `INSERT IGNORE` de las claves que falten. Lo que el admin cambió desde la
  1.15.0 (ni la v7 ni el último valor del ERP) en las claves que calcula el ERP (desde el 22/12, solo glass, marco y láser)
  queda marcado `A_MANO`, para que la primera igualación no lo pise. Las demás claves se quedan con su valor, sin marca.
- Sin festivos (los trae la 1.15.0). El esquema, solo en el `USE` (`DATABASE()` en `information_schema`).
- **Vuelta atrás:** `sql/vuelta-atras-carga-puntos.sql`, **antes de arrancar el servidor anterior**: devuelve los cinco papeles
  desde la copia, los `PUNTOS` de la copia, `A_MANO` a 0 y lo del ERP a `NULL`, y borra la marca de calibración
  (`CALIBRACION_MES`) y las filas de `Igualacion_glass`. Las tablas nuevas se quedan (no molestan). Las copias se renombran a
  `*_devuelto`, para poder volver a migrar. Lo que cambió desde el despliegue se pierde.
- **Quien tiene solo RENDIMIENTO se queda sin roles:** la vuelta atrás borra todas las filas `RENDIMIENTO` de `Usuario_Rol` y deja el ENUM con tres valores. Antes de lanzarla, se lista quién tiene RENDIMIENTO (la vista previa del script enseña a quien lo tiene como único rol) y se le da otro rol o se le desactiva desde la web; después, a quien lo necesite se le devuelven sus roles a mano.
- **Comprobación:** `sql/comprobar-carga-puntos.sql` (solo lee), en cualquier momento.
- **Si se para a medias:** la cabecera del script dice qué hacer según dónde (entre las dos copias, o después de ellas con
  `Tecnico` bloqueada). El primer paso tras las copias es `ALTER TABLE Usuario_Rol` (añade `RENDIMIENTO`).

| Tabla | Qué |
|---|---|
| `Usuario_Rol.ROL` | Añade `RENDIMIENTO` al final del ENUM |
| `Dificultad_puntos` | Columnas nuevas `PUNTOS_ERP`, `A_MANO`, `MINUTOS`, `CASOS`, `CALCULADO_AT`. El tipo `DECIMAL(5,3)` y las 21 claves ya los trae la 1.15.0: la migración solo añade (`INSERT IGNORE`) las que falten con su v7 y **nunca pisa `PUNTOS`**; lo que el admin cambió desde la 1.15.0 en las claves que calcula el ERP queda `A_MANO` |
| `Tecnico.PAPEL_ESTADISTICA` | `ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'` |
| `Carga_estimacion` | Una fila por tipo (`NORMAL`, `CHASIS`, `GLASS`, `PULIDO`) con vigente, ERP, a mano, casos y fecha |
| `Objetivo_mes` | Por mes y técnico: grupo, puntos y jornadas **del año**, nivel, si usa la mediana, `MEDIA_GRUPO` (media de mejores tramos), `MEJOR_GRUPO` (mejor tramo del mejor), objetivo y, desde la 1.18.4, las columnas nuevas (anulables, migración aditiva): `RACHA`, `RACHA_DESDE`, `RACHA_HASTA`, `RACHA_DIAS`, `SEMANA`, `SEMANA_DESDE` (lunes), `SEMANA_DIAS`, `REFERENCIA`, `ID_TEC_MEJOR`, `REGLA` (`'RACHA'` en lo calculado con la regla nueva) y los valores con que se calculó el mes (`P_PESO_MEDIA`, `P_PESO_REF`, `P_RACHA`, `P_MIN_EQUIPO`): catorce columnas nuevas en total. Los meses ya guardados no se tocan |
| `Igualacion_glass` | Por mes: R, G, días de cada tipo y factor (nulo con pocos días) |
| `Ausencia` | Técnico y fecha (clave), quién la marcó y cuándo; índice por fecha |
| `Salida_dia` (1.20.0) | Técnico y fecha (clave), `SALIDA`, quién la marcó y cuándo; índice por fecha. Volver a marcar un día sustituye su fila. Las de días pasados se quedan como historial: nadie las lee |
| `Progreso_dia` (1.21.0) | Técnico y fecha (clave): `PCT` y `PCT_PENDIENTE` ya redondeados, `CON_OBJETIVO`, `HORAS`, `PUNTOS`, `CIEN` y `CERRADO_AT`; índice por fecha. Se borra con su técnico |
| `Parametro` `PROGRESO_CERRADO_HASTA` (1.21.0) | El último día cerrado (`yyyyMMdd`) |
| `Parametro` | Las cuatro `OBJ_*` |
| `Tecnico_papel_antes`, `Dificultad_puntos_antes` | Las copias de la vuelta atrás (se renombran a `*_devuelto` al volver) |

**Calibración por días mezclados** (`sql/migracion-calibracion-dias.sql`, aditiva, antes del servidor):
- copia `Dificultad_puntos_antes_cal`, que se llena una sola vez;
- columnas `MEDIDO DECIMAL(5,3)` y `MARGEN DECIMAL(5,1)`;
- puerto de carga de 1,5 a 1,2 si seguía en la v7; si no, se queda con su valor y pasa a mano;
- las calibrables en su v7, con valor del ERP; las cambiadas con la 1.18.0, a mano;
- se borran los minutos y casos de la calibración por tiempo.

Se puede relanzar mientras el servidor nuevo no haya calibrado. Vuelta atrás: `sql/vuelta-atras-calibracion-dias.sql`,
con el servidor nuevo parado. Devuelve todas las filas desde la copia, borra `CALIBRACION_MES`, quita las dos columnas y
renombra la copia a `Dificultad_puntos_cal_devuelta`. En preprod, la primera calibración se fuerza borrando
`CALIBRACION_MES`.

**Objetivo por mejor tramo** (1.18.4, en producción desde el 28/12/2026; `sql/migracion-objetivo-racha.sql`, aditiva y
repetible, con el servidor parado): las catorce columnas anulables de `Objetivo_mes` y `OBJ_PESO_MEJOR` de 20 a 25 (solo si
valía 20). El servidor nuevo rehace el mes en curso en la primera vuelta de su tarea de cada hora (~3 min después de arrancar);
en producción tardó menos de un segundo y el corte fue de unos 20 s. Vuelta atrás: `sql/vuelta-atras-objetivo-racha.sql`, con
el servidor nuevo parado: borra las filas del mes en curso (la versión anterior las rehace con su regla) y devuelve
`OBJ_PESO_MEJOR` a 20; las columnas se quedan (la versión anterior no las lee). Ensayada en preprod.

**Salida del día** (1.20.0, en producción desde el 28/12/2026, con un corte de unos 8 s; `sql/migracion-salida-dia.sql`, aditiva y repetible): crea `Salida_dia`, vacía. Va **antes** del
servidor nuevo; sin la tabla, el panel sale con el horario de cada uno y un aviso en el log, y la ventana del reloj da error.
Vuelta atrás: la versión anterior del servidor y de la web. La tabla puede quedarse (la versión anterior no la lee) o borrarse
después con `DROP TABLE Salida_dia`; al borrarla se pierden las salidas marcadas.

**Progreso de los técnicos** (1.21.0; `sql/migracion-progreso-dia.sql`, aditiva y repetible): crea `Progreso_dia`, vacía, y apunta ayer en
`PROGRESO_CERRADO_HASTA`: el histórico empieza el día de la migración. Va **antes** del servidor nuevo y **no se lanza entre las 00:00 y las
02:00 de Madrid**: la base va en UTC, donde todavía es el día anterior, y apuntaría anteayer. El servidor y la web van en el mismo corte.
Vuelta atrás: la versión anterior **de los dos a la vez**, que no leen ni la tabla ni el parámetro. Pueden quedarse o borrarse; al borrar la
tabla se pierden las rachas.

## 8. La API

| Método y ruta | Quién | Qué |
|---|---|---|
| `GET /api/reparaciones/carga-tecnicos` | LOGISTICA, RENDIMIENTO | Los % (ya en puntos) y el desglose de siempre. Con RENDIMIENTO, además `puntosHecho`, `puntosPendiente`, `puntosCien`, `objetivoDia` y `usaMediana` (nulos para los demás y para el ausente). Para todos: `ausente` y, desde la 1.20.0, `salidaHoy` y `salidaHoyPor` (la salida marcada que vale hoy y quién la marcó, o nulos; el segundo también si esa persona ya no existe; `horasHoy` ya va con ella) y `hechoPorTarea` (lista de `{tarea, cantidad, detalle}`; vacía si hoy no ha guardado nada, nula si no se pudo contar) |
| `GET /api/tecnicos/{idTec}/salidas` | ADMIN, RENDIMIENTO | Lo que pinta la ventana del reloj: `hoy`, `entradaHoy` y `salidaNormalHoy` (nulas si hoy no tiene franja), `dias` (sus días laborables hasta hoy + 31), `marcadas` (de hoy en adelante) y `saltados` (aquí, siempre vacío). 404 si el técnico no existe o no está activo |
| `PUT /api/tecnicos/{idTec}/salidas` | ADMIN, RENDIMIENTO | `{salida, hasta}` para marcar (sin `hasta`, solo hoy) o `{quitar: [fechas]}`; las dos cosas a la vez o ninguna, 422. Responde lo mismo que el GET, con los `saltados` al marcar. 404 (como el GET) o 422 con el motivo, sin escribir nada. Log `SALIDA_DIA`. Sin `Idempotency-Key`: repetirlo deja lo mismo |
| `GET /api/mi-progreso` (1.21.0) | TECNICO con ficha | Lo suyo, sin parámetros: `fecha`, `visible` (falso para el apoyo), `mide` (falso si hoy no viene o no tiene horas), `pct`, `terminado`, `conObjetivo`, `racha`, `mejor`, `esRecord` y `dias` (los 9 anteriores a hoy: `SUMA`, `CORTA` o `NEUTRO`). Sin puntos ni objetivo. 503 si la carga en puntos falla |
| `GET /api/rendimiento/tecnicos` | RENDIMIENTO | Pestaña Técnicos: línea «Taller», lo que genera el taller, la tabla del equipo (con mejor tramo y mejor semana) con su fila «Media del equipo», la cabecera del equipo (media de mejores tramos, el mejor, referencia), el apoyo y `parametros` (los valores del mes, o nulo) |
| `GET /api/rendimiento/dias-100?mes=2026-12` (1.21.0) | RENDIMIENTO | Pestaña «Días al 100 %»: por técnico activo de Taller, racha actual, mejor racha, días al 100 % y medidos de este mes y del anterior, media de este mes, mejor día, sus rachas con lo que cortó cada una, su mejor tramo y objetivo por mes, y los días del mes pedido (lo único que cambia con `mes`). Sin `mes`, el actual. 422 si es futuro o anterior al primer día guardado |
| `GET` / `PUT /api/rendimiento/puntos-fila` | RENDIMIENTO | Tabla, reglas y registro de cambios (el registro trae también `EDITAR_PUNTOS`, los cambios hechos desde «Datos y método» de la 1.15.0). El PUT lleva `[{clave, puntos}]`; `puntos: null` quita lo puesto a mano. 204 o 422 |
| `GET` / `PUT /api/rendimiento/estimacion` | RENDIMIENTO | Lo mismo con la estimación (`clave` = el tipo) |
| `GET` / `PUT /api/rendimiento/objetivos` | RENDIMIENTO | Pesos, jornadas del mejor tramo y mínimo del equipo (el PUT rechaza pesos que sumen 100 o más) |
| `POST /api/rendimiento/objetivos/previa` | RENDIMIENTO | Objetivos que saldrían con otros pesos, jornadas del mejor tramo y mínimos (no guarda; usa la serie guardada del último rehacer) |
| `POST /api/rendimiento/calculadora` | RENDIMIENTO | Puntos de un teléfono con las claves pulsadas, línea a línea |
| `GET /api/rendimiento/ritmo?desde&hasta&v7` | RENDIMIENTO | Puntos y jornadas de cada técnico en un rango de hasta 400 días (también de quien ya no está), para comparar con el programa externo |
| `GET /api/rendimiento/escala-glass?desde&hasta&v7` | RENDIMIENTO | R, G, sus días y el factor de un rango |
| `PUT /api/usuarios/{idUsu}/papel-estadistica` | ADMIN | `{papel: "TALLER" \| "APOYO"}`; rehace el mes |
| `GET /api/usuarios` | ADMIN, RENDIMIENTO | La lista; cada técnico con `papelEstadistica`, `ausenteHoy` y el próximo tramo (`ausenciaDesde`, `ausenciaHasta`) |
| `GET` / `PUT` / `DELETE /api/usuarios/{idUsu}/horario…` | ADMIN, RENDIMIENTO | El horario de la 1.11.0 |
| `GET /api/usuarios/{idUsu}/ausencias?desde&hasta` | ADMIN, RENDIMIENTO | Para el calendario (rango de hasta 62 días): días marcados, días con trabajo (hora de la primera línea), festivos, días sin horario, tramos desde 90 días atrás y cuántos quedan de hoy en adelante |
| `PUT /api/usuarios/{idUsu}/ausencias` | ADMIN, RENDIMIENTO | `{marcar: [fechas], quitar: [fechas]}`. 204; 409 si no es técnico; 422 con el motivo (festivo, sin horario, ese día sí vino, más de un año) |

`/api/rendimiento/**` responde 403 a TECNICO y a LOGISTICA. El endpoint antiguo `GET /api/reparaciones/estadisticas/puntos`
y `PuntosCalculo` se han quitado. `CargaTecnicos` (fracciones de 9 h) queda para la glass automática y para el caso de fallo.
Contrato completo: `gestion-reparaciones-servidor/docs/api_contract.md`.

## 9. En la web

- **Progreso del técnico** (`src/modules/taller/progreso/`, 1.21.0): en la cabecera, a la izquierda del usuario (y de la campana), un botón con
  el porcentaje, la barra, la llama del día y la racha. Al pulsarlo se abre el detalle: el mensaje, las cinco llamas (solo desde el 100 %), la
  racha, la mejor racha y los últimos diez días. Lo ve quien tiene TECNICO y ficha, también si además es de logística. La chispa sale al 90 %;
  la llama, al 100 %; crece cada 5 % hasta el 150 % y cambia de color al 110, 120, 130 y 150 %. El relleno marca siempre el porcentaje real:
  lo que se mueve por encima es luz. Al llegar al 100 %, cambiar de color o terminarlo todo sale un aviso breve (un récord se dice en
  ese mismo aviso), una vez por nivel y día (se guarda en el navegador, por usuario), sin decir cuánto sumó el trabajo. Con la pestaña oculta
  no se apunta como celebrado: el aviso sale al volver, si otra pestaña no lo ha dado ya. Con la pestaña oculta o con «reducir movimiento»
  en el sistema, todo quieto. Con un servidor anterior (404) o si falla la primera carga, la cabecera se queda como antes. Con poco sitio
  (menos de 1 100 px), «NSYS sin datos» se queda en su punto.
- **La barra en el formulario de reparación** (reparación y glass; 1.21.0). El formulario se abre casi a pantalla completa y tapa la cabecera
  de la web, y es donde está el técnico cuando la barra sube: el mismo botón, con el mismo detalle, sale en la cabecera del formulario.
  - **Dónde:** en el escritorio, a la izquierda de «Filtrar por modelo», sobre azul noche; crece hacia el hueco libre, sin mover el
    desplegable ni la ✕, y la llama es algo menor. En el móvil, en la línea del IMEI, antes de la ✕: porcentaje, barra y llama, sin la racha
    (está en el detalle). El foco inicial de la ventana sigue yendo al mismo control que antes.
  - **Qué sube:** cada fila o acción guardada cuenta al momento, y «Terminar asignación» guarda las que faltan. Suma lo que vale cada trabajo
    (§2.2), sin decir cuánto.
  - **Una sola a la vista:** con el formulario abierto, la de la cabecera de la web no se ve (guarda su sitio) ni celebra; hay una barra y un
    solo aviso. Al pasar de un sitio a otro aparece en su cifra, sin contar desde cero.
  - **Al terminar:** mientras se guarda, lo que llegue espera a que se cierre el formulario, para verlo subir y celebrarse en la cabecera de
    la web. Si terminar falla, se ve en el formulario.
  - **Cuándo no sale:** al editar una reparación hecha (es una corrección, no trabajo del día) ni sin progreso que enseñar; el formulario queda
    como antes.
  - **Recarga:** no tiene código propio. La da la regla general de `queryClient.ts`, que tras cada escritura vuelve a pedir `carga-tecnicos`, de
    la que cuelga el progreso. También pide si el guardado falla: la cifra no cambia.

```mermaid
sequenceDiagram
    participant F as Formulario
    participant Q as queryClient
    participant S as Servidor
    participant C as Cabecera de la web
    F->>S: guardar fila o acción
    S->>S: olvida la carga compartida y avisa
    Q->>S: onSettled: GET /api/mi-progreso
    S-->>F: la barra del formulario sube y, si toca, celebra
    F->>S: «Terminar asignación» (filas que faltan)
    Q->>S: onSettled: GET /api/mi-progreso
    alt terminar va bien
        F->>C: se cierra el formulario
        S-->>C: la barra sube y, si toca, celebra
    else falla
        S-->>F: lo que llegue se ve en el formulario
    end
```

- **El aviso breve** (`shared/ui/AvisoBreve`, el de toda la web) cuelga de `body`, así que una ventana abierta ya no lo oculta al lector de
  pantalla, que además lo anuncia. Con la barra en el formulario se puede cerrar tocándolo sin cerrar la ventana ni el detalle y, en el móvil,
  sale por encima de «Terminar asignación».
- **Las animaciones sin fin del fuego** se escriben en `fuego.css`, pero las mueve `relanzar()` (`fuego/movimiento.ts`) con
  `element.animate`, y apaga las de CSS. Motivo: React escucha `animationiteration` en la raíz, y cada vuelta de una animación CSS despertaba
  el hilo principal aunque no pasara nada. **Al tocar `fuego/`:** no mezclar en un mismo elemento una animación finita y una sin fin, porque se
  apagan las dos.
- **Panel de carga** (`src/modules/taller/asignaciones/panel/`): sin RENDIMIENTO, igual que antes. Con RENDIMIENTO, bajo el
  «✓ %» verde, en gris pequeño, «10,8 / 17,5» (hecho / su 100 % de hoy), y la columna de cifras pasa de 58 a 96 px. La burbuja
  de la fila (§2.9) añade lo hecho y lo pendiente en puntos y su 100 %, con de dónde sale (su objetivo de hoy, su nivel o la mediana del taller).
  Quien no viene hoy va abajo, bajo «No vienen hoy», atenuado, con «Ausente».
- **Salida del día** (§2.8): con RENDIMIENTO o ADMIN, un reloj a la derecha de cada fila (azul si hoy hay salida marcada; no sale
  en quien hoy no viene o no trabaja) abre la ventana «Salida de …»: la hora, «Solo hoy» o «Hasta el…», el resumen de lo que se
  marcará y la lista de días marcados, para quitarlos uno a uno o todos. «Guardar» solo manda lo que se ha elegido o se
  veía al elegir, aunque otra persona cambie algo con la ventana abierta: en «Solo hoy», sin elegir una hora no hay nada que guardar
  («Sin cambios», apagado), y al quitar cualquier día vuelve a «Solo hoy», también si falla. «Quitar todos» quita los días que
  enseñaba la confirmación. Al guardar sale el aviso de siempre; lo quitado se dice dentro de la ventana, junto a «Días marcados»,
  porque con ella abierta un clic en el aviso pasaría a lo que hay debajo. Desde 8 fechas, los textos las resumen («23 días
  laborables, del 28/12 al 28/01»). Mientras guarda no se cierra. Si hoy no se puede marcar, lo dice. Mientras está abierta, el panel
  se queda en su capa normal, detrás del fondo oscuro (con otras ventanas sube por encima); al abrirla, el foco va a la ventana; al cerrarla, vuelve al reloj pulsado (al campo de la otra ventana, si había una abierta), o al
  botón de minimizar si ya no está. Tras guardar o quitar, el panel no se congela
  con el ratón encima hasta pintar la primera carga pedida después: la barra nueva sale en el momento. Bajo el nombre
  sale «hasta 18:00», para todos los que ven el panel.
- **Estadísticas › Carga por puntos** (`src/modules/estadisticas/rendimiento/`, ruta `/estadisticas/rendimiento`, solo
  RENDIMIENTO; la de la 1.15.0 es «Rendimiento», solo ADMIN, en `/estadisticas`). La página se titula «Carga por puntos» como
  el menú. Cuatro pestañas:
  1. **Técnicos:** la línea «Taller» (puntos del equipo por día laborable, sin horas extra ni apoyo, este mes frente al anterior
     y esta semana frente a la anterior), lo que genera el taller («… puntos · + … de horas extra · + … de apoyo»), la tabla
     «Equipo» (nivel, **mejor tramo** con sus fechas, **mejor semana** con su lunes, objetivo, este mes, mes anterior, esta semana,
     semana anterior y horas extra; verde si llega al objetivo, ámbar si supera su nivel, rojo si no) con la fila «Media del
     equipo» (añade la media de los mejores tramos; la mejor semana, «—»), y la sección «Apoyo». La cabecera del equipo dice «media de
     mejores tramos · mejor (mejor tramo y mejor semana) · referencia». La fila desplegada enseña la cuenta del objetivo con sus números
     (para el mejor, primero la referencia), de dónde salen mejor tramo, mejor semana y nivel, y los puntos del mes por tipo con sus
     unidades («Chasis 159,5 (50 u.) · Batería 96,0 (101 u.) · …»; las unidades son las tareas de ese tipo que dieron puntos en el mes, en su horario y sin los días que no viene: una tarea que vale 0, como la tapa con un chasis, ni suma ni cuenta). Datos hasta ayer, con caché
     hasta medianoche o hasta que cambie algo que mueve los niveles o los objetivos.
  2. **Días al 100 %** (1.21.0, `dias100/`): el **resumen por técnico** (racha actual y récord; días al 100 % de este mes y del anterior,
     «7 de 18»; media del mes y mejor día), que se ordena por cada columna; al desplegar una fila salen sus rachas, con el día y el
     porcentaje que cortó cada una, y su mejor tramo y su objetivo mes a mes. Debajo, el **calendario** del mes, con los meses anteriores: un
     cuadro por técnico y día con su porcentaje. Hoy no entra hasta que se cierra. El primer día, el resumen dice «Se llenará a partir de
     mañana». Los días medidos son los laborables con foto, con objetivo y sin ausencia.
  3. **Puntos** (desde la 1.18.2 junta las que eran «Puntos por fila» y «Estimación por asignación»; `?pestana=estimacion`
     abre esta): a la izquierda «Puntos por fila» solo con **Tarea y Puntos** (§6.1) y a la derecha «Estimación por asignación»
     con cuántas asignaciones hay detrás de cada media (§6.3); en el móvil, una debajo de otra. Debajo, las reglas, la
     calculadora y el registro de cambios.
  4. **Objetivos:** cuatro campos (peso de la media de los mejores tramos, peso de la referencia del mejor, jornadas seguidas del mejor tramo y jornadas mínimas para contar en el equipo), con «Descartar» y «Guardar», el texto que explica nivel, mejor tramo, mejor semana, referencia y la fórmula con los pesos vigentes, y la vista previa. Se aplica el día 1 del mes que viene.
- **Gestión › Usuarios:** casilla **Rendimiento** (compatible con Técnico desde el 22/12) y la columna **Grupo** (Taller o Apoyo), con el
  desplegable solo para el ADMIN; «Cambiar roles» ya no lleva el grupo. Quien tiene RENDIMIENTO sin ser ADMIN ve la misma tabla, pero en Acciones solo el reloj ⏱, y el menú le enseña
  Usuarios (no Logs). Bajo el nombre del técnico, la etiqueta del horario propio (con un tooltip con cada día y el total de la
  semana frente a las 40 h del taller) y «No viene hoy» o «No viene 22/12 – 05/01». La ventana del reloj tiene dos hojas:
  «⏱ Horario» y «📅 Días que no viene» (calendario mensual con los días marcados, los bloqueados rayados, la hora de la primera
  línea en los días con trabajo y la lista de días marcados).
- **En el móvil:** el panel va abajo a todo el ancho y sin la cifra en puntos ni la burbuja de la fila; el reloj de la fila se toca
  en 44 px y su ventana ocupa toda la pantalla; en Rendimiento las pestañas son un desplegable,
  las tablas se desplazan dentro de su marco con la columna del técnico fija y la calculadora va debajo de las reglas; la
  ventana del reloj ocupa toda la pantalla y el calendario se adapta al ancho; el tooltip del horario se abre al tocar.
  El botón del progreso mide 44 px, con la barra más corta, y su detalle es una hoja desde abajo. En «Días al 100 %», una tarjeta por técnico y
  el calendario con su propio desplazamiento y el nombre fijo.

## 10. Qué mirar cuando algo falla

| Síntoma | Qué mirar |
|---|---|
| El panel no enseña puntos a quien debería | Que tenga RENDIMIENTO (y haya vuelto a entrar tras el cambio de roles). Si nadie los ve: el log del servidor («La carga en puntos falló; se usa la de antes») y si `Objetivo_mes` tiene filas del mes |
| Una salida marcada no cambia la barra | Que hoy no esté como «Ausente» y que la salida sea posterior a la entrada de su horario de hoy. Si no se nota en nadie: el log del servidor («AusenciaDAO.salidasEl() falló…») y que exista `Salida_dia` |
| El 100 % de alguien es otro solo hoy | La etiqueta «hasta …» bajo su nombre; quién la marcó, en la burbuja y en el Log `SALIDA_DIA` |
| La ventana dice «Hoy no se puede marcar: …» | Tiene franja hoy, pero es festivo, sábado o domingo, o está marcado como que no viene (§4). «Hasta el…» sirve para los días siguientes |
| La ventana dice «Ese técnico ya no está activo.» | Es un 404: lo han dado de baja o borrado con el panel abierto. Sale al abrirla, al guardar o al quitar |
| Al guardar «Solo hoy» sale «Ya es otro día: vuelve a elegir la hora.» | La ventana estaba abierta desde antes de medianoche: empieza de cero con el día nuevo; volver a elegir |
| «Hecho hoy» dice «no se pudo contar ahora» | Falló la carga en puntos (§2.7): el log del servidor, «La carga en puntos falló; se usa la de antes». Si les pasa a todos y no hay aviso en el log, el servidor es anterior a la 1.20.0 y no manda el campo |
| Al principio de mes no hay niveles nuevos | El Log: `IGUALACION_GLASS` y la fecha de `Objetivo_mes`. La tarea lo reintenta cada hora |
| El 100 % de un técnico parece alto o bajo | Sus jornadas en la vista (pocas jornadas dan un nivel extremo que se ajusta solo), su horario, sus días que no viene y si usa la mediana |
| Glass, marco o láser cambiaron de valor | El `IGUALACION_GLASS` del mes en el Log: R, G, el factor y los días |
| Un valor a mano no se mueve | Es lo esperado: manda hasta que se vuelve al del ERP con «↺ ERP …» |
| No deja marcar un día que no vino | El motivo del 422: festivo, sin horario o «ese día sí vino» (registró trabajo desde el formulario). Para quitar ese trabajo, borrar o corregir la reparación primero |
| La marca de «no viene» desapareció sola | El Log `AUSENCIA` firmado por ERP: registró un trabajo hoy desde el formulario |
| Un ausente recibió glass | Se le asignó a mano, o se marcó después del reparto: lo ya repartido no se mueve |
| Una fila calibrable cambió de valor | El `CALIBRACION_PUNTOS` del mes en el Log: días, minutos de una batería, antes y después |
| Una fila calibrable no se aplica nunca | El `CALIBRACION_PUNTOS` del mes: pocos casos (menos de 40) o poco preciso (margen de más de ±20 %). Es lo esperado: se queda la de antes |
| El día 1 no se igualó glass | La calibración falló (log del servidor): la igualación espera a que se calibre; se reintenta cada hora |
| Un técnico no ve su progreso en la cabecera | Que tenga el rol TECNICO, esté activo y sea del grupo Taller (el apoyo no lo ve). Sin objetivo, un día que no viene o no trabaja tampoco sale nada. Si no le sale a nadie: la carga en puntos falla (503, §2.7) o el servidor es anterior a la 1.21.0 (404) |
| La barra y el panel no coinciden | El panel tiene que estar en «Total», no en «Pedidos». Si aun así no cuadran, volver a la pestaña para que la barra se pida de nuevo: recibir piezas y cambiar stock no avisan y solo cambian lo pendiente y «terminado»; el cálculo compartido dura 10 s como mucho |
| A alguien se le ha cortado la racha y no debería | Ese día en el calendario de «Días al 100 %»: su porcentaje y si le quedaba trabajo. Si no vino, marcarlo en §4: se arregla solo |
| Un día sale sin foto | El log del servidor de esa noche (el cierre se reintenta cada hora) y `PROGRESO_CERRADO_HASTA`; si falta el parámetro (sin la migración), no se cierra ninguno. Tras más de 7 días parado, los más antiguos no se recuperan |
| La barra no sale en el formulario de reparación | Se está editando una reparación hecha, o esa persona no tiene progreso que enseñar (fila de la cabecera, arriba) |
| «Días al 100 %» no enseña hoy | Es lo esperado: sale al cerrar el día, en la primera hora del siguiente |

## 11. Pruebas

- **Servidor, lógica pura:** `estadisticas/{TareasTest,PuntosTest,JornadasTest}` (los casos de la v7, el orden de guardado,
  las horas extra) y `rendimiento/{NivelesTest,CalibracionDiasTest,NnlsTest,IgualacionGlassTest,CargaPuntosTest,MigracionCalibracionDiasTest}` (ventana y suelo,
  mediana, mínimos de 60 y 20, apoyo, inactivos, días que no viene, tandas, pocos casos, factor sobre la v7).
- **Servidor, con Spring y base simulada:** `RendimientoServiceTest`, `RendimientoCambiosTest`, `RendimientoRitmoTest`,
  `RendimientoControllerTest`, `RendimientoDAOTest`, `CargaTecnicosControllerTest` (roles y campos de puntos, el caso de fallo),
  `administracion/{AusenciaControllerTest,AusenciasTest,PapelEstadisticaTest,UsuariosRendimientoTest,HorarioControllerTest}`,
  `dao/AusenciaDAOTest` y el contrato (`OpenApiContractTest`). Toda `@SpringBootTest` lleva `@MockBean AusenciaDAO`: sin él se
  queda 30 s buscando la base.
- **Servidor, salida del día y burbuja (1.20.0):** `administracion/{SalidasTest,SalidaDiaControllerTest}` y `dao/SalidasDAOTest`;
  las horas de hoy y los campos nuevos de la fila, en `CargaTecnicosControllerTest`; que la glass automática no la mira, en
  `PrediccionGlassControllerTest`; el aviso en directo, en `avisos/AvisoEscriturasTallerFilterTest`; los recuentos de
  «Hecho hoy», en `rendimiento/{HechoPorTareaTest,CargaPuntosTest}` y `RendimientoServiceTest`.
- **Web:** `modules/estadisticas/rendimiento/*.test.tsx`, `modules/gestion/usuarios/{DiasNoViene,HorarioDialog,UsuariosPage,
  columnas,ausencias}.test.*`, `modules/taller/asignaciones/{carga.test.ts,panel/*.test.tsx}`, `shared/session/roles.test.ts`
  y el menú (`app/shell/*.test.ts*`).
- **Web, salida del día y burbuja (1.20.0):** en `modules/taller/asignaciones/`, `panel/salida.test.ts` (opciones, días y resumen),
  `panel/SalidaDiaDialog.test.tsx` (la ventana), `panel/{FilaTecnico,PanelCarga}.test.tsx` (reloj, etiqueta, burbuja, capa,
  foco y la carga nueva tras guardar), `carga.test.ts` (los textos de la burbuja) y `api.test.tsx` (la caché al guardar); y
  `shared/ui/ComboNavy.test.tsx` (la lista se abre en la opción elegida, con el foco en ella).
- **Progreso de los técnicos (1.21.0):** en el servidor, `rendimiento/{ResultadoDia,RachaDias,HistoricoProgreso,CierreDias,MiProgreso*,
  Dias100*,FotoDia,MigracionProgresoDia,TareaRendimiento,MismaCifra,CierreConPiezasReales}Test`, `service/CargaPanelServiceTest`,
  `dao/ReparacionDAOAbiertasAlTest`, `controller/RolesRutasDeUnRolTest` (permisos) y `avisos/AvisoEscriturasTallerFilterTest` (qué avisa). `MismaCifraTest` comprueba que el panel, la barra y el
  cierre dan lo mismo. En la web, `modules/taller/progreso/`,
  `modules/estadisticas/rendimiento/dias100/`, `modules/taller/formulario/FormularioReparacion.progreso.test.tsx` y
  `shared/ui/AvisoBreve.test.tsx`. Visual (local): `tests/local/progreso-visual.spec.ts`, las dos vistas a 1600, 1440, 1100, 800 y
  390 px (la barra del formulario, también), todos los tramos, que la llama no se corta, sin movimiento y la fluidez con la CPU 4 veces más lenta. Preproducción:
  `tests/e2e/progreso.spec.ts`, junto con los que tocan los mismos permisos y el mismo panel
  (`npx playwright test progreso.spec taller.spec carga-puntos.spec roles.spec salida-dia.spec`); que la foto de ayer cuadra con el panel
  se mira a mano al día siguiente.
- **Visual (local, API falsa):** `tests/local/escritorio-intacto.spec.ts` (0 px en el escritorio salvo lo que cambia a
  propósito) y `tests/local/carga-puntos-visual.spec.ts` (panel con y sin RENDIMIENTO y con un ausente, Usuarios como ADMIN y
  como RENDIMIENTO, «Cambiar roles» sin selector de grupo, el tooltip, las dos hojas del reloj y las tres pestañas de Rendimiento, a 1280 y a 390 px; desde la 1.20.0, también la burbuja de la fila, el reloj —que recibe el clic aunque la burbuja le salga encima— y la ventana «Salida de …») más `tests/local/estadisticas.spec.ts` (las cuatro pestañas de la 1.15.0 con un solo grupo «Taller», sin desborde a 390 px). La referencia de 0 px es la web de la 1.15.0; las diferencias a propósito son el menú de Estadísticas (dos enlaces, uno activo), «Carga por puntos» como título de nuestra página, la casilla «Rendimiento» y la columna «Grupo» de Usuarios.
- **Preproducción:** `tests/e2e/carga-puntos.spec.ts` (datos creados por la API y borrados al acabar; nunca contra
  producción): un día que no viene sale «Ausente» y se quita al registrar; roles; la verde sube al guardar una fila y lo
  pendiente vuelve al cerrar; fijar a mano glass y chasis (tienen valor del ERP) y quitarlo; la pestaña Puntos (Tarea y Puntos, estimación al lado, «↺ ERP»); las cuatro pestañas y el menú
  con un solo enlace activo. `tests/e2e/estadisticas.spec.ts` comprueba además (solo lee) que la 1.15.0 tiene un solo equipo,
  «Taller», sin «Línea de cristal», y que subir el pulido recalcula al momento (le devuelve su valor exacto al acabar).
  `tests/e2e/salida-dia.spec.ts` (1.20.0) marca y quita una salida de hoy y un rango al técnico de `E2E_TEC_PRUEBA` (su nombre),
  prueba los 422 de la hora y comprueba, solo leyendo, las líneas de «Hecho hoy»; se salta lo que escribe si ya tenía salidas
  marcadas.
- **Comparación con el programa externo:** un script fuera del repositorio compara, con la misma copia del ERP, los puntos y
  las jornadas por técnico y mes (`/ritmo?v7=true`) y enseña R y G por mes (`/escala-glass`).

## 12. Límites conocidos

- La igualación iguala líneas, no personas (§6.2).
- La primera hora tras el despliegue cambia las cifras de las dos pantallas (arriba) y no hay forma de compararlas con las de
  la 1.15.0 sola.
- Juntar «Rendimiento» y «Carga por puntos» en una pantalla, y abrir `/api/estadisticas/**` al rol RENDIMIENTO, queda para
  después: de momento esas rutas son solo del ADMIN.
- El criterio de «ese día sí vino» tiene huecos raros: un «Abrir» de glass huérfano tras borrar la AG entregada, una
  corrección de Logística con una asignación abierta del mismo móvil y una asignación reasignada. Se miran en preprod con
  datos reales.
- Solo se quita sola la marca del día de hoy; la de un día pasado se quita a mano.
- Un ausente sigue pudiendo recibir asignaciones a mano.
- Medios días que no viene y el motivo: fuera de alcance. Irse antes se puede marcar con la salida del día (§2.8),
  pero solo cambia el panel de hoy: en su nivel el día sigue contando entero.
- La salida del día no cambia la **entrada** ni marca días sueltos del futuro: siempre va desde hoy.
- Quien hoy no viene o no tiene jornada no lleva reloj: sus salidas marcadas para otros días no se ven ni se quitan hasta que
  vuelva a tenerlo.
- Las revisiones de NSYS (0,2) y la pantalla rota por el propio técnico no puntúan todavía.
- La calibración mide proporciones con la batería, no personas: la velocidad de cada técnico se calcula, pero no se enseña.
- «Otro» tiene un solo valor: con los datos de hoy no se distinguen altavoz, botonera, vibrador…
- Las reglas de combinación (50 %, 0,25, topes) no se recalibran.
- No hay botón para relanzar la calibración: se fuerza borrando `CALIBRACION_MES`.
- La racha no mira la calidad ni las incidencias, y no hay rachas de antes de instalar la 1.21.0.
- Entre medianoche y el cierre (menos de una hora), ayer todavía no tiene foto y no cuenta.
- Un trabajo de varios días guardado de golpe cuenta entero el día en que se guarda.
