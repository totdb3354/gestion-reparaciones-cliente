# Reglas de medición del trabajo del taller (puntos)

**Vigente desde la 1.18.2.** Documento oficial de cómo mide el ERP el trabajo del taller: qué es un punto, cuánto vale cada
tarea, cómo se recalculan los valores cada mes y cómo hay que leer los números. Vale mientras no salga una versión que cambie
alguna de estas reglas; esa versión pone este documento al día y lo apunta en el §11.

Está escrito para quien usa o decide con los puntos, no para programar. El detalle técnico (clases, tablas, API) está en el
módulo [rendimiento-y-carga.md](modulos/rendimiento-y-carga.md); el porqué de cada decisión, en
[decisiones/](decisiones/). Si este documento y el módulo no coinciden, manda el módulo y este se corrige.

Las cifras son de ejemplo.

## 1. Para qué sirven los puntos y para qué no

**Sirven para:**
- repartir la carga del día (panel de carga de Asignaciones);
- ver el ritmo de cada técnico frente a su propio histórico y frente al resto del taller;
- fijar un objetivo mensual a cada técnico del grupo Taller.

**No sirven para:**
- **medir la calidad.** Un objetivo solo de puntos premia la rapidez. No se usa solo, sin mirar la calidad, para premiar o
  penalizar;
- **comparar la línea de glass con la de reparación.** El ERP las iguala cada mes (§6): por definición, un día medio vale lo
  mismo en las dos;
- **comparar cifras de puntos apuntadas fuera del ERP en fechas distintas.** Si la tabla cambió entre medias, la escala no es la
  misma (§9).

## 2. Qué es un punto

**Un punto es lo que cuesta cambiar una batería.** La batería es la referencia y vale siempre 1.

Cada tarea vale lo que tarda comparado con una batería:

> puntos de una tarea = minutos que cuesta ÷ minutos que cuesta una batería

Ejemplo: si una batería cuesta 20 min y un chasis 60 min, el chasis vale 60 ÷ 20 = **3**.

Hasta la 1.18.0 se decía «un punto son 15 minutos de trabajo estándar». Desde la 1.18.2 la unidad es la batería; los minutos
de una batería se miden cada mes y salen en el Log.

## 3. De lo que se anota a los puntos

### 3.1 Cada fila es una tarea

Cada pieza o trabajo que un técnico guarda en una reparación (R), un glass (G) o un pulido (P) es una **fila**. El tipo de
componente dice la tarea: batería, chasis, pantalla, cámara, Face ID, puerto de carga, digitalizador, tapa trasera, glass,
marco o pulido. Las filas «otro» se leen por su texto: abrir, cerrar, láser, cámara, puerto de carga, tapa, pulir… y lo que no
encaja puntúa como «otro». Un «otro» que solo anota una pantalla rota es una nota y vale 0.

La misma pieza en el mismo teléfono, el mismo técnico y el mismo día cuenta una vez; la cantidad no multiplica.

### 3.2 La tabla de puntos

Valores de partida (valoración v7, con el puerto de carga ya en 1,2 desde la 1.18.2). Los vigentes se ven en Estadísticas ›
Carga por puntos › **Puntos**:

| Tarea | Puntos | Quién lo pone |
|---|---|---|
| Batería | 1 | Fijo (es la referencia) |
| Chasis | 3 | El ERP cada mes (§5) |
| Pantalla | 1,5 | El ERP cada mes |
| Puerto de carga | 1,2 | El ERP cada mes |
| Tapa trasera, Face ID, digitalizador | 1 | El ERP cada mes |
| Cámara | 0,7 | El ERP cada mes |
| Otro, pulido | 0,75 | El ERP cada mes |
| Glass, marco | 0,625 | La igualación cada mes (§6) |
| Láser | 0,25 | La igualación cada mes |
| Abrir, cerrar | 0,375 cada uno | A mano |
| Revisión | según la tabla | A mano |

### 3.3 Reglas de combinación

Una **reparación del técnico** es todo lo que un técnico hace a un mismo teléfono con huecos de 3 días como mucho. En cada una,
en este orden:

1. **Abrir y cerrar** solo puntúan si no hay ningún otro trabajo con puntos ni ninguna pantalla (el láser no cuenta). Como
   mucho 0,75.
2. **Varias tareas principales:** la de más puntos cuenta entera y las demás a la **mitad**. La tapa trasera con un chasis vale
   **0** (cambiar el chasis ya incluye la tapa). La batería con un chasis vale **0,25**.
3. Los **«otro»** suman como mucho **1,5**.
4. Una reparación no pasa de **4** puntos.

Ejemplos: batería + pantalla = 2; chasis + batería = 3,25; chasis + tapa = 3; abrir un día y cerrar al siguiente = 0,75.

Estas reglas se cambian a mano y el ERP no las calcula.

## 4. Qué día cuenta y cuánto

- **Jornada:** un día con trabajo en el horario de cada técnico (Gestión › Usuarios), ponderado por sus horas: 8 h = 1
  jornada; un día de 6 h = 0,75.
- **Hora extra:** lo cerrado en sábado, domingo, festivo, un día que su horario no trabaja, o más de 15 min después de su
  salida. Cuenta en lo hecho hoy y en lo que genera el taller, **no** en el nivel ni en las medidas.
- **Días que no viene** (marcados en el reloj ⏱ de Gestión › Usuarios): no son jornada y no entran en ninguna medida.
- **Grupo:** cada técnico es **Taller** o **Apoyo** (columna «Grupo» de Gestión › Usuarios, solo el admin). El apoyo no tiene
  nivel propio ni objetivo y no entra en las medidas.

## 5. La calibración mensual de la tabla

El día 1 de cada mes el ERP vuelve a medir cuánto cuesta cada tarea. No usa el tiempo entre teléfonos (la mayoría anota en
tandas), sino **días completos**:

> en un día, los minutos de su horario = la suma de lo que hizo × lo que cuesta cada cosa ÷ la velocidad del técnico

Cada día de cada técnico es una ecuación; con cientos de días se despejan los minutos de cada tarea. La velocidad de cada
técnico entra en la cuenta (la media es 1), así que un técnico rápido no abarata sus tareas habituales.

**Qué días entran:**
- los de los técnicos del grupo Taller, activos o no, en los **6 meses** anteriores;
- con horario ese día, sin festivos, sin días que no vino y sin días de glass;
- sin las horas extra;
- quitando el 5 % de los días con menos puntos por hora y el 5 % con más (días raros).

**Cuándo cambia una fila sola** (todas a la vez):

| Condición | Si no se cumple |
|---|---|
| No está puesta a mano | Se mide y se enseña, pero manda el valor a mano |
| Tiene 40 casos o más en los 6 meses | Se queda como estaba («pocos casos») |
| El margen de error es de ±20 % o menos | Se queda como estaba («poco preciso») |
| El valor nuevo se mueve 0,05 o más | Se queda como estaba («igual») |

Sin 200 días válidos o sin 40 baterías, ese mes no se calibra nada.

**Nunca se calibran:** la batería (es la referencia), abrir, cerrar y revisión (a mano), glass, marco y láser (van por la
igualación, §6) y las reglas de combinación.

**Si falla**, queda una línea en el Log, se reintenta cada hora y la igualación espera.

```mermaid
flowchart TD
    A[Día 1 del mes] --> B[Calibración: días de los últimos 6 meses]
    B --> C{Cada fila: ¿a mano, 40 casos,<br/>margen ±20 %, cambio 0,05?}
    C -->|pasa| D[Valor nuevo]
    C -->|no pasa| E[Se queda el de antes]
    D --> F[Igualación de glass con la tabla nueva]
    E --> F
    F --> G[Nivel y objetivo del mes de cada técnico]
    B -->|falla| H[Log; se reintenta en una hora; lo demás espera]
```

## 6. La igualación de glass, marco y láser

El glass casi nunca se mezcla con reparaciones en un mismo día, así que no se puede medir contra la batería. En su lugar, el
ERP **iguala las dos líneas: un día completo de glass vale lo mismo que uno de reparación**.

1. Separa los días de cada técnico en horario laboral (media jornada o más):
   - **día de reparación:** glass, marco y láser son el 10 % de sus puntos o menos;
   - **día de glass:** la línea de glass es el 90 % o más;
   - los mixtos no entran.
2. **R** = puntos por jornada de los días de reparación; **G** = lo mismo en los de glass (con glass, marco y láser a su valor
   v7).
3. **Factor = R ÷ G**, y glass = 0,625 × factor, marco = 0,625 × factor, láser = 0,25 × factor. Siempre sobre la v7, así que no
   se acumula de un mes a otro.

Ejemplo: R = 13,2 y G = 12,0 → factor 1,10 → glass 0,688, láser 0,275.

Con menos de 30 días de cada tipo se quedan los valores de antes. Se hace el mismo día 1, **después** de la calibración.

**Lo que implica:**
- dentro de la línea de glass, quien hace más glass que sus compañeros saca más puntos: comparar personas funciona;
- si toda la línea de glass mejora, el factor baja y no se ve en los puntos. Si mejora la de reparación, el glass sube con
  ella. Para saber si la línea de glass va más rápida, hay que mirar glass por hora, no puntos;
- si la batería se acelera y suben los demás valores, R sube y el glass sube en la misma proporción: las dos líneas siguen
  en la misma escala.

## 7. Valores a mano y vuelta al valor del ERP

En Estadísticas › Carga por puntos › **Puntos**, las dos tablas (Puntos por fila y Estimación por asignación) siguen la misma
regla:

- lo que calcula el ERP se ve **atenuado**;
- al escribir un valor queda **a mano**, en negrita, y el ERP no lo vuelve a tocar;
- el botón **«↺ ERP …»** junto a un valor a mano lo devuelve al valor del ERP (el que dice el botón);
- guardar pide confirmar la lista de cambios, rehace el nivel y el objetivo del mes y queda en el Log.

Batería, abrir, cerrar, revisión y las reglas no tienen valor del ERP: se ven normales y sin botón.

## 8. Lo que se espera de cada técnico

Desde la 1.18.4. Las medidas son del **último año**: los 12 meses antes del día 1
del mes, sin ir antes del 06/07/2026 (antes el ERP no tiene todas las reparaciones; hasta julio de 2027 «el último año» es
«desde julio»), con las reglas del §4 (solo horario laboral, sin horas extra, sin los días que no viene).

- **Nivel:** sus puntos en horario laboral ÷ sus jornadas del año. Es la base del objetivo. El 100 % del panel de carga de hoy es su
  objetivo del mes por las horas de hoy ÷ 8; quien no tiene objetivo usa su nivel, y sin ninguna jornada con puntos, o el apoyo, la
  mediana del taller.
- **Racha:** la mejor media de *N* jornadas seguidas del año (*N* = 20 de partida). La serie son sus días con jornada, en
  orden de fecha: los días sin jornada no cortan la racha. Empate: la más reciente. Con menos de *N* jornadas en el año no hay
  racha y, sin racha, tampoco objetivo.
  En pantalla se llama **«Mejor tramo»**. La «racha» que ven los técnicos es otra: sus días seguidos al 100 %, que no cambian el objetivo.
- **Mejor semana:** su semana de lunes a domingo con más puntos por jornada del año, contando solo semanas con 4 días con
  jornada o más. Empate: la más reciente.
- **Equipo:** cuentan los del grupo Taller, activos, con racha y 60 jornadas o más en el año. Quien no llega tiene su objetivo
  pero no mueve el de los demás.
- **Media de rachas (M):** la media de las rachas de los que cuentan (todos, él incluido).
- **El mejor:** el de racha más alta de los que cuentan (empate: más jornadas; luego, el de menor id).
- **Referencia:** (mejor semana del mejor + racha del mejor) ÷ 2, y nunca menos que la racha del mejor.
- **Objetivo del mes** (solo grupo Taller, con racha):

  > objetivo = R + p_media × (M − R) + p_ref × (referencia − R)

  R es su racha; cada paréntesis solo cuenta si es positivo. Pesos de partida: p_media = 10 %, p_ref = 25 %. Los dos juntos
  deben sumar menos de 100 %, y así el objetivo siempre crece con la racha: se pide más a quien más hace y más subida a quien
  menos hace. El mejor también sube (su parte de la referencia es la mitad de la distancia entre su mejor semana y su racha).
  Una racha por encima de la referencia se queda en su racha: no baja. Si nadie cuenta en el equipo, el objetivo es la racha.
  Los pesos, las jornadas de la racha y el mínimo del equipo se cambian en la pestaña Objetivos y se aplican el día 1
  siguiente. El objetivo de cada día es el del mes × horas de hoy ÷ 8.

  Ejemplo (valores inventados; media de rachas 17,7; el mejor tiene racha 21,0 y mejor semana 24,0, así que la referencia es
  22,5):

  | Técnico | Racha | Hacia la media | Hacia la referencia | Objetivo |
  |---|---|---|---|---|
  | A (el mejor) | 21,0 | 0 | 0,25 × 1,5 = 0,38 | 21,38 |
  | B | 18,0 | 0 | 0,25 × 4,5 = 1,13 | 19,13 |
  | C | 16,0 | 0,1 × 1,7 = 0,17 | 0,25 × 6,5 = 1,63 | 17,80 |
  | D | 14,0 | 0,1 × 3,7 = 0,37 | 0,25 × 8,5 = 2,13 | 16,50 |

  Es un solo objetivo para todo el ERP: el panel de carga, Carga por puntos y Estadísticas leen el mismo (`Objetivo_mes`).
- **Estimación por asignación:** lo que se espera de una asignación abierta mientras no tiene filas. Es la media de las
  asignaciones cerradas de su tipo (normal, con chasis, glass, pulido) en 6 meses (la calibración, la igualación y esta estimación siguen en 6 meses), recalculada cada noche, con 30 o más.

## 9. Cómo se comparan los números en el tiempo

**Los puntos no se guardan en cada reparación.** Cada vez que se mira una estadística, el ERP recalcula todo el histórico con
la tabla vigente. Antes y ahora se miden siempre con la misma regla, y las comparaciones dentro del ERP son justas.

Ejemplo (inventado): el taller trabaja 480 min al día, el 40 % en baterías. Las baterías pasan de 20 a 10 min y lo demás
tarda igual. Con la tabla nueva, un día de hace un año vale 38,4 puntos y uno de hoy 48: **+25 %**, justo lo que se hace de
más. No sale ×2, porque el día viejo también se recalcula.

**Qué sí cambia de escala:**
- **cifras apuntadas fuera del ERP** (informes, hojas, papeles): no se comparan con las de hoy si la tabla cambió;
- **los objetivos de meses pasados:** cada mes guarda el suyo con su tabla y no se recalcula después;
- **umbrales fijos de puntos** («a partir de X puntos…»): si algún día hay premios por puntos, deben ir contra el objetivo del
  mes, que se recalcula, y no contra una cifra fija;
- **lo que vale un punto en minutos:** si la batería se acelera, un punto pasa a ser menos tiempo.

Los cambios son graduales: el nivel es la media de un año y se mueve despacio; la racha recoge enseguida un buen tramo reciente (una mejora real que dure N jornadas seguidas (20 de partida) ya cuenta).

## 10. Dónde queda constancia

| Qué | Dónde |
|---|---|
| Cada calibración: días usados, minutos de una batería, filas que cambian y por qué no cambian las demás | Log, `CALIBRACION_PUNTOS` |
| Cada igualación: R, G, el factor, los días y los valores | Log, `IGUALACION_GLASS` |
| Cambios a mano en la tabla, la estimación o los pesos | Log, `PUNTOS_FILA`, `ESTIMACION_CARGA`, `OBJETIVOS_RENDIMIENTO` |
| Cambios de grupo y días que no viene | Log, `PAPEL_ESTADISTICA`, `AUSENCIA` |
| Nivel y objetivo de cada mes | Estadísticas › Carga por puntos › Técnicos |

## 11. Historial de estas reglas

| Versión | Cambio |
|---|---|
| 1.15.0 | Valoración v7 en el ERP: tabla, reglas de combinación, jornadas por horario y horas extra |
| 1.18.0 | Panel de carga en puntos, nivel y objetivo mensual; un solo equipo Taller/Apoyo; igualación mensual de glass, marco y láser; la tapa con chasis no suma; la calibración por tiempo entre teléfonos, apagada |
| 1.18.2 | Calibración mensual por días completos con la batería como referencia; el puerto de carga pasa de 1,5 a 1,2; la igualación usa la tabla recién calibrada; pestaña **Puntos** con el valor del ERP atenuado y el botón «↺ ERP» |
| Desde la 1.18.4 | Objetivo por racha y mejor semana a un año, un solo objetivo en el ERP. Antes: nivel de 6 meses + 10 % hacia la media del resto + 20 % hacia el mejor del resto (1.18.0) y, en Estadísticas, la mitad del camino hasta la media del resto (1.15.0) |
