# Módulo «Estadísticas › Rendimiento del taller»

Desde la versión **1.15.0** el ERP calcula el rendimiento del taller: teléfonos reparados, puntos por jornada, horas extra,
objetivos y controles de los datos. Lo hace con las mismas reglas que el programa externo «Calidad del taller» (valoración
v7), que hasta ahora lo calculaba fuera del ERP cada noche. Este documento cuenta el módulo tal como lo deja la versión de la **carga por
puntos** (que absorbe la 1.15.0, subproyecto 1 de 7: un solo equipo, Taller y Apoyo, con la escala de glass igualada; el
número se pone al salir). El porqué de cada decisión está en el spec
[`superpowers/specs/2026-12-15-estadisticas-base-design.md`](../superpowers/specs/2026-12-15-estadisticas-base-design.md)
y en las decisiones [foto en memoria](../decisiones/2026-12-15-estadisticas-foto-en-memoria.md) y
[un solo equipo](../decisiones/2026-12-21-estadisticas-un-solo-equipo.md).

Los nombres de este documento son de ejemplo («Técnico 1»). Las cifras de los ejemplos son las de la valoración v7.

## 1. Quién lo ve y qué enseña

**Solo el ADMIN** (decisión de Imad, 21/12: abrirlo al rol RENDIMIENTO llegará cuando esta pantalla y la de
[«Carga por puntos»](rendimiento-y-carga.md) se junten en una). El menú «Estadísticas › Rendimiento» solo sale con ese rol, las rutas lo comprueban (sin él, el aviso
«No tienes permisos para realizar esta acción.») y el servidor devuelve **403** a cualquier otro rol. Enseña el rendimiento
de cada persona, por eso no lo ve nadie más.

Datos: **solo los del ERP, desde el 11/06/2026** (el primer cierre en el ERP). Un periodo que empieza antes sale marcado
«incompleto».

| Pestaña | Ruta | Qué enseña |
|---|---|---|
| **Hoy / Ayer** | `/estadisticas/dia?fecha=` | Un día: teléfonos y puntos por jornada frente al mismo día de la semana de las 8 semanas anteriores, quién hizo qué y quién no tiene trabajo. **Hoy va en vivo** y se compara con esos días solo hasta la misma hora |
| **Equipo** | `/estadisticas/equipo?periodo=` | Tarjetas del taller, «lo más destacable», una tabla por grupo con el objetivo de cada técnico y su tendencia de 8 semanas, y la evolución por técnico |
| **Productividad** | `/estadisticas/productividad?periodo=` | Teléfonos y puntos por jornada, dificultad, de dónde salen los puntos (barras por tipo de trabajo), horas extra, rendimiento a lo largo del día y evolución del ritmo |
| **Datos y método** | `/estadisticas/metodo` | De dónde salen los datos, los controles («REVISAR» / «OK»), objetivos, **valores de puntos editables**, calibración, cómo anota cada técnico, festivos y glosario |

`/estadisticas` abre Hoy / Ayer. El periodo y el día van en la dirección y se conservan al cambiar de pestaña.

**Periodos:** los 10 últimos días con trabajo más hoy; últimos 7 días; semana (lunes a domingo); bloque de 2 semanas; mes;
6 meses (26 semanas). Los que no han acabado salen «(en curso)»; los que tienen un festivo, «con festivo», y entonces se
comparan también por día laborable.

**Colores** (Equipo): verde si cumple su objetivo; rojo si sus puntos por jornada están un 15 % o más por debajo de su nivel
(desde la 1.18.4: el del último año; antes, el de sus 6 meses); sin color entre los dos, y siempre sin color el apoyo. Por debajo del mínimo de volumen (en jornadas:
día 0,5, 7 días 2, semana 2, 2 semanas 4, mes 8, 6 meses 20) la cifra es un guion, nunca 0.

### Aspecto

La página tiene el aspecto del dashboard del programa externo (prototipo aprobado el 19/12/2026,
[`specs/assets/2026-12-19-estadisticas-aspecto-html-prototipo.html`](../superpowers/specs/assets/2026-12-19-estadisticas-aspecto-html-prototipo.html)):
fondo de papel, letra Archivo (incluida en la web, sin pedirla a internet), tarjetas con borde a la izquierda, pestañas
subrayadas y el periodo fijo arriba. Todo va dentro de la clase `.est` (`estadisticas.css`): **el resto del ERP no cambia**.
Si hay controles en «REVISAR», cada pestaña lo dice en una línea («Hay 2 datos a revisar…») con un botón a Datos y método.

**En el móvil:** las pestañas se deslizan de lado, las tarjetas van una debajo de otra, las tablas anchas se desplazan
dentro de su marco y nada desplaza la página de lado (comprobado a 390 px).

## 2. De dónde salen los datos

```mermaid
flowchart LR
  subgraph BD["MariaDB"]
    R[Reparacion + Reparacion_componente + Componente<br/>cerradas desde el 11/06/2026]
    T[Tecnico.PAPEL_ESTADISTICA]
    H[Horario_Periodo / Horario_Dia]
    F[Calendario_festivo]
    V[Dificultad_puntos]
  end
  BD --> DAO[EstadisticasDAO]
  DAO --> S[EstadisticasService<br/>foto en memoria]
  S --> L[Reglas en Java, sin Spring:<br/>Tareas · Reparaciones · Puntos · Jornadas<br/>Indicadores · Referencias · RitmoDelDia<br/>Calibracion · Controles]
  S --> API[/api/estadisticas/*<br/>solo ADMIN/]
  API --> WEB[Web: /estadisticas]
```

Cada **evento** es una fila de pieza de un trabajo cerrado (`FECHA_FIN` no nulo) de tipo R (reparación), G (glass) o P
(pulido), con `ES_SOLICITUD = 0`: fecha y hora del cierre (hora de Madrid), IMEI, técnico, tarea y puntos. Un IMEI que no
tiene 14 o 15 dígitos se descarta y sale en los controles. Un trabajo cerrado sin piezas no puntúa ni cuenta como teléfono.

### Pantalla rota (captura del subproyecto 2)

Para saber qué pantallas se ponen por una rotura propia, el taller captura una **etiqueta del IMEI** («en glass» o «al abrir»)
con a quién se carga la rotura. Cuando el técnico guarda una reparación del IMEI con una pieza `lcd…` (nueva o reutilizada), la
marca pasa a cerrada con esa reparación y la hora: esa fila es la que alimentará la pestaña Calidad (subproyecto 3: pantallas
rotas y reincidencia). Aún no puntúa ni se enseña en Estadísticas. Flujo, reglas y diagrama en
[Asignaciones › Pantalla rota](taller-asignaciones.md#4d-pantalla-rota-etiqueta-del-imei-1181).

**Decisión (23/12).** Etiqueta del IMEI y no línea del formulario de glass: la marca debe sobrevivir a que logística borre la
asignación de glass y verla quien repara.

## 3. Reglas

Siguen al programa externo; las diferencias están en el §8. El detalle, con los ejemplos, en el spec §5.

### 3.1 De pieza a tarea

El prefijo de `Componente.TIPO` dice la tarea: `bat` batería, `cha` chasis, `lcd` pantalla, `cam` cámara, `face` Face ID,
`carg` puerto de carga, `dg` digitalizador, `tapa` tapa trasera, `mc` y `g…` cristal (en G), el trabajo P pulido. Una pieza
«otro…» la decide su texto (abrir, cerrar, láser, lavado, altavoz, botonera…; vacío = «sin comentario»). Un «otro» que solo
anota una pantalla rota no es trabajo. La misma batería, chasis, pantalla o cristal en el mismo teléfono, técnico y día
cuenta una vez.

### 3.2 Reparaciones

Una **reparación** es todo lo que se le hace a un IMEI con huecos de 3 días como máximo (`union_dias`). La del técnico mira
solo lo suyo; la del teléfono, lo de todos. «Teléfonos» del taller y de los grupos son reparaciones del teléfono.

### 3.3 Puntos y combinación

| Tarea | Puntos | Tarea | Puntos |
|---|---|---|---|
| chasis | 3 | glass, marco | 0,625 |
| pantalla, puerto de carga | 1,5 | otro, pulido | 0,75 |
| batería, Face ID, digitalizador, tapa | 1 | abrir, cerrar | 0,375 |
| cámara | 0,7 | láser | 0,25 |

Por reparación del técnico:
1. **Abrir y cerrar** solo se pagan si no hay otro trabajo con puntos ni pantalla (máximo 0,75).
2. **Varias principales:** la tapa trasera con un chasis no suma (0; desde la 1.18.0, porque cambiar el chasis ya incluye la
   tapa); la de más valor entera y las demás × 0,5 (`comb_segunda`); batería con chasis, 0,25 (`comb_bateria_chasis`).
3. Los «otro» suman como mucho 1,5 (`comb_tope_otro`) y la reparación entera como mucho 4 (`comb_tope_telefono`), reduciendo
   en proporción línea a línea, para que el desglose por tipo cuadre con el total.

Ejemplos: batería + pantalla = 2; chasis + batería = 3,25; chasis + tapa = 3; abrir + cerrar solos = 0,75.

Todos los valores están en `Dificultad_puntos` y el admin los cambia en Datos y método: **cambiar uno recalcula todo el
histórico** al momento.

### 3.4 Jornadas y horas extra

Salen del **horario de cada técnico** ([usuarios-y-roles.md](usuarios-y-roles.md), 1.11.0; sin horario propio, el del
taller) y de `Calendario_festivo`.

- **Hora extra:** cierre en sábado, domingo, festivo o un día que su horario no trabaja, o **más de 15 min después de su
  salida**. Un cierre antes de la entrada es horario normal.
- **Jornadas de un día** = horas de su horario ÷ 8 (lunes del taller 1,125; viernes 0,75), solo los días con algún cierre en
  horario normal.
- **Horas extra estimadas:** desde su salida (o las 8:30 en días sin horario) hasta su último cierre en extra; mínimo 0,25 h.
- El **ritmo** («por jornada») cuenta solo el horario normal; las horas extra van aparte.

### 3.5 Equipo y apoyo

Cada técnico tiene un **grupo** (`Tecnico.PAPEL_ESTADISTICA`), que el ADMIN cambia en la columna «Grupo» de Gestión › Usuarios
([usuarios-y-roles.md](usuarios-y-roles.md)). Todos empiezan en Taller:

| Grupo | Qué es | Objetivo y colores | Notas |
|---|---|---|---|
| `TALLER` | El equipo: ritmo, objetivo y colores | Sí | Entra en las jornadas, las medias y la mediana |
| `APOYO` | Quien repara de vez en cuando | No | Cuenta en los teléfonos del taller, no en jornadas, medias ni objetivo; va al final, sin comparar |

No hay una línea de cristal aparte: **glass, marco y láser se igualan cada mes con la reparación** (la tarea de cada hora, el
día 1; [rendimiento-y-carga.md](rendimiento-y-carga.md) §6.2) y la foto puntúa con esa tabla. Así
un día completo vale lo mismo en la línea de glass y en la de reparación, y quien hace las dos cosas se compara con todo el
taller.

- **Objetivo** de puntos por jornada: desde la 1.18.4 es **el mismo que el de la
  carga por puntos**. Estadísticas no lo calcula: lee el del mes en curso de `Objetivo_mes`, con su nivel (mejor tramo, mejor semana,
  media de los mejores tramos y referencia del mejor: [rendimiento-y-carga.md](rendimiento-y-carga.md) §2.6). Los colores: «bueno» si
  llega al objetivo; «malo» si queda en el 85 % de su nivel o menos. Sin objetivo guardado (apoyo, o quien no tiene mejor tramo: con
  menos de *N* jornadas en el año, 20 de partida y se cambia en Objetivos), sin objetivo ni color. Desaparece «mantener». Antes de esa versión (1.15.0 a 1.18.2) era «la mitad del
  camino hasta la media del resto»; queda en el historial de reglas
  ([reglas-de-medicion.md](../reglas-de-medicion.md) §11).
- **Lo más destacable:** ritmo un 15 % o más por debajo (o por encima) de sus 6 meses, con 3 jornadas o más en el periodo.
- **Quien está inactivo** no se espera (no sale como «sin trabajo», ni en objetivos, ni en el control de días), pero su
  historial cuenta.
- **Conversión del 21/12** (la migración de la carga por puntos, sobre la base de la 1.15.0): `REPARACION` y `CRISTAL` →
  `TALLER`; `APOYO`, `NO_CUENTA` y `POSVENTA` → `APOYO`. Después Imad cambia a mano a quien haga falta. La posventa volverá
  cuando el ERP tenga las revisiones.

### 3.6 Rendimiento a lo largo del día y calibración

Usan solo **días terminados**: el de hoy no entra hasta que acaba.
- **Rendimiento a lo largo del día** (8 semanas, lunes a jueves): puntos por media hora, mañana / mediodía / tarde, con la
  comida detectada en el hueco más largo de 12:30 a 16:30. Un técnico que cierra muchos teléfonos en el mismo minuto, o con
  menos de 8 jornadas completas, sale «no fiable» y no suma al taller.
- **Calibración** (13 semanas, trabajos R): minutos medidos entre teléfonos frente al estándar (puntos × 15 min); en rojo si
  se desvía más del 20 %. La fila «Cristal (glass + marco)» se mide en los **días de glass de todo el taller**: un día en
  horario laboral, de media jornada o más, con el 90 % o más de sus puntos en la línea de glass (la definición que usa la
  igualación, `DiaDeLinea`). La referencia sigue siendo 12 cristales por día.
- **Cómo anota** cada técnico: entran los del taller con **20 teléfonos R o más** en los 6 meses, y la media es la «Media del
  taller».

### 3.7 Controles

Avisan de datos que no dejan sacar conclusiones: piezas sin IMEI válido, técnicos con muchos menos días de lo normal en la
última semana, «otro» sin comentario, teléfonos abiertos sin movimiento, días laborables sin trabajo que no son festivo… (el control de «No cuenta» ya no existe) Los que están en «REVISAR» salen primero en Datos y método y en la línea de aviso de cada
pestaña. La tabla completa, con sus umbrales, en el spec §5.10.

## 4. La foto en memoria

Todo se calcula en el servidor, **al pedirlo**, sobre todos los periodos a la vez, y se guarda en memoria como una **foto**
inmutable con su hora (`calculadoA`). Sin tablas de resultados. Por qué: [decisión](../decisiones/2026-12-15-estadisticas-foto-en-memoria.md).

```mermaid
sequenceDiagram
  participant W as Web (admin)
  participant C as EstadisticasController
  participant S as EstadisticasService
  participant D as EstadisticasDAO
  W->>C: GET /api/estadisticas/equipo?periodo=…
  C->>S: foto()
  alt foto vigente (menos de 5 min y sin invalidar)
    S-->>C: la misma foto
  else caducada, invalidada o sin foto
    S->>D: eventos, técnicos, horarios, festivos, valores
    D-->>S: filas
    S->>S: reglas (§3) → foto nueva
    S-->>C: foto nueva
  end
  C-->>W: la pestaña, con calculadoA
```

- **Vale 5 minutos** (`EstadisticasService.VIGENCIA`). La web lo dice en la cabecera: «calculado a las HH:MM, se actualiza
  cada 5 minutos o al cambiar valores, papeles u horarios» (el texto sigue diciendo «papeles»: son los grupos Taller y Apoyo).
- **Se rehace al momento** si cambia algo que la afecta. Lo avisan con `EstadisticasService.invalidar()`, **después de
  confirmar la escritura** (fuera de la transacción, para que la foto nueva no lea lo de antes):
  - `DificultadController` (valores de puntos);
  - `RendimientoService`: al guardar los puntos por fila (también si falla a medias) y la igualación de la tarea de cada
    hora (la calibración por tiempo está apagada desde el 22/12);
  - `UsuariosController` y `UsuarioController` (alta, roles, activar, desactivar, borrar, papel);
  - `HorarioController` (periodos de horario).

  La foto lee `Dificultad_puntos.PUNTOS` tal cual: los valores igualados y los puestos a mano.

  Los festivos no avisan: entran en la foto siguiente, como mucho a los 5 minutos.
- Si dos peticiones llegan a la vez, se calcula **una sola vez**. Si calcular falla, la foto sigue caducada y la siguiente
  petición lo vuelve a intentar.
- Lo que solo necesitan Productividad y Datos y método (rendimiento del día, calibración, anotación) se calcula aparte la
  primera vez que se pide y se guarda dentro de la foto (`Foto.memo`). Unos hilos propios, pocos y fijos
  (`HilosEstadisticas`, de 2 a 4), lo adelantan; si no pueden, lo hace la petición que lo necesita.

**Tiempos** (límite de 15 s por petición, que no se sube):

| Dónde | Foto en frío | Cada pestaña con la foto hecha |
|---|---|---|
| Prueba con 2 años simulados (150 000 reparaciones), `RendimientoEstadisticasTest` | < 3 s | < 300 ms |
| Preproducción, desde el PC (18/12/2026) | 0,3-1,4 s por pestaña | 0,2-1 s |

Si un día no se cumple, el plan es guardar cada noche una tabla de «hechos» y calcular encima solo el día de hoy, sin
cambiar la API.

## 5. API y permisos

Todas `@PreAuthorize("hasRole('ADMIN')")`; el resto de roles recibe 403.

| Ruta | Qué hace |
|---|---|
| `GET /api/estadisticas/periodos` | Periodos disponibles por tipo, con «con festivo», «en curso» e «incompleto» |
| `GET /api/estadisticas/dia?fecha=` | Hoy / Ayer (sin `fecha`, hoy) |
| `GET /api/estadisticas/equipo?periodo=` | Equipo |
| `GET /api/estadisticas/productividad?periodo=` | Productividad |
| `GET /api/estadisticas/metodo` | Datos y método |
| `GET` / `PUT /api/valores-dificultad` | Valores de puntos. Valida de 0 a 99,99, guarda a tres decimales (menos de 0,001 de diferencia es «sin cambio»), todo o nada, con el antes y el después en Logs (`EDITAR_PUNTOS`) |
| `PUT /api/usuarios/{idUsu}/papel-estadistica` | Grupo de un técnico, `TALLER` o `APOYO` (422 con otro valor o sin rol Técnico), en Logs (`PAPEL_ESTADISTICA`) |

Contrato: esquemas `EstPeriodos`, `EstDia`, `EstEquipo`, `EstProductividad`, `EstMetodo`, `KpiEstadisticas`… en
`gestion-reparaciones-servidor/docs/api_contract.md`. Solo son `nullable` los campos de `Vistas.REFERENCIAS_NULABLES`; los
huecos de las series son `null`, nunca 0.

**Se retiró** con la 1.15.0: `GET /api/reparaciones/estadisticas/puntos` (no comprobaba el rol), `PuntosCalculo` y los
`PATCH …/excluir-estadisticas` e `…/incluir-estadisticas`.

## 6. Base de datos

`sql/migracion-estadisticas-base.sql` (1.15.0) y, encima, `sql/migracion-carga-puntos.sql` (convierte el papel y añade las
columnas de la carga por puntos; **no es aditiva**: ver [rendimiento-y-carga.md](rendimiento-y-carga.md) §7). Las dos van antes
que el servidor.

```mermaid
erDiagram
    Tecnico ||--o{ Reparacion : cierra
    Reparacion ||--o{ Reparacion_componente : lleva
    Componente ||--o{ Reparacion_componente : "es"
    Tecnico ||--o{ Horario_Periodo : tiene
    Tecnico {
        int ID_TEC PK
        bool ACTIVO
        bool ES_GLASS
        enum PAPEL_ESTADISTICA "TALLER o APOYO"
        bool ES_ESTADISTICA "sin uso desde la 1.15.0"
    }
    Dificultad_puntos {
        varchar CLAVE PK
        decimal PUNTOS "DECIMAL(5,3), el valor vigente"
        decimal PUNTOS_ERP "último cálculo del ERP"
        bool A_MANO "fijado a mano: manda"
        decimal MINUTOS "medido"
        int CASOS "casos medidos"
        datetime CALCULADO_AT
    }
    Calendario_festivo {
        date FECHA PK
        varchar NOMBRE
    }
```

- `Dificultad_puntos`: `PUNTOS` pasa de `DECIMAL(4,2)` a `DECIMAL(5,3)` (con dos decimales, 0,625 sería 0,63), valores v7 y
  10 claves nuevas (láser, revisión, puerto de carga, Face ID, digitalizador y las cinco de combinación). La migración
  enseña antes los valores de ahora: son los de la vuelta atrás.
- `Tecnico.PAPEL_ESTADISTICA`: la 1.15.0 lo creó con cinco valores; la migración de la carga por puntos lo **convierte** a
  `ENUM('TALLER','APOYO')` (§3.5) y antes guarda lo de antes en las copias `Tecnico_papel_antes` y `Dificultad_puntos_antes`,
  que son la vuelta atrás. A `Dificultad_puntos` se añaden las columnas `PUNTOS_ERP`, `A_MANO`, `MINUTOS`, `CASOS` y `CALCULADO_AT`; lo que el
  admin cambió desde la 1.15.0 en las claves que calcula el ERP queda marcado `A_MANO`. **Nunca se pisa `PUNTOS`.**
- `Calendario_festivo`: los festivos que faltaban desde el 11/06/2026.

**Vuelta atrás de la 1.15.0:** servidor anterior, luego los valores de la vista previa y `DECIMAL(4,2)`. La de la carga por
puntos es `sql/vuelta-atras-carga-puntos.sql`, antes de arrancar el servidor anterior (rendimiento-y-carga.md §7).

## 7. Web

Módulo `src/modules/estadisticas`:

| Fichero | Qué hace |
|---|---|
| `EstadisticasPage.tsx` | Cabecera fija (título, periodo o día, pestañas), pie con el enlace a Datos y método |
| `PestanaDia.tsx`, `PestanaEquipo.tsx`, `PestanaProductividad.tsx`, `PestanaMetodo.tsx` | Una pestaña cada uno |
| `ValoresForm.tsx`, `valores.ts` | Valores de puntos editables (redondea a tres decimales como el servidor) |
| `piezas.tsx` | Tarjetas, tablas con filas de grupo y de total, avisos, desplegables |
| `graficos.tsx`, `curva.ts`, `datosLineas.ts` | Gráficos (recharts) |
| `formato.ts` | Cifras y textos como el programa externo |
| `api.ts`, `rutas.tsx` | Consultas (TanStack Query) y rutas con el permiso de ADMIN |
| `estadisticas.css` | Colores y letra del aspecto, solo dentro de `.est` |

Cada pestaña enseña su propio error con «Reintentar» y «Cargando…» solo al cambiar de periodo o de día.

- **Un grupo «Taller»** en cada pestaña (Equipo, Productividad, Datos y método) y el apoyo aparte, sin la «Línea de cristal».
  Los textos que quedan: la fila de totales de Equipo y Productividad dice «Todo el equipo»; en Datos y método, la columna de
  objetivos sigue llamándose «Resto del grupo» (es el resto del taller) y la media de «Cómo anota» es «Media del taller».
- **Gestión › Usuarios** lleva la columna «Grupo» (Taller o Apoyo), con el desplegable solo para el ADMIN.
- **El menú** de Estadísticas tiene «Rendimiento» (esta pantalla, ADMIN) y «Carga por puntos» (la de
  [rendimiento-y-carga.md](rendimiento-y-carga.md), RENDIMIENTO); solo uno sale activo. `/estadisticas` lleva a Hoy / Ayer al ADMIN
  y a «Carga por puntos» a quien solo tiene RENDIMIENTO.

## 8. Diferencias con el programa externo

| Diferencia | Hasta |
|---|---|
| Horario de cada técnico en vez del del taller con un factor | Siempre |
| Datos desde el 11/06/2026: los 6 meses de referencia difieren mientras el programa externo use datos anteriores. El objetivo es uno solo, el que lee de `Objetivo_mes` | Enero de 2027 |
| Sin revisiones de entrada de NSYS en los puntos | Subproyecto 4 |
| La pantalla puesta por una rotura propia puntúa | Subproyecto 3 |
| Festivos de `Calendario_festivo`; lo trabajado en uno es hora extra | Siempre |
| Un solo equipo: el programa externo separa la línea de cristal; el ERP la mete en el taller con la escala igualada | Siempre |
| Glass, marco y láser valen v7 × el factor del mes, no la v7 | Siempre |
| Desde la primera hora tras el despliegue de la carga por puntos, la igualación cambia glass, marco y láser (las demás filas se quedan: la calibración por tiempo está apagada desde el 22/12, [decisión](../decisiones/2026-12-22-calibracion-por-tiempo-apagada.md)). La comparación de la 1.15.0 (1 493 de 1 510) deja de valer; para comparar, el programa externo y el ERP tienen que usar la misma tabla. Glass, marco o láser se conservan fijándolos a mano (`A_MANO`) | Siempre (decisiones de Imad, 21/12 y 22/12) |
| El apoyo (antes también «no cuenta») cuenta en los teléfonos del taller | Siempre |
| «Hoy» en vivo | Siempre |

Comprobado en preproducción con 20 semanas, **con la 1.15.0 sola**: **1 493 de 1 510 cifras iguales**; las 17 que quedan son
técnicos NO_CUENTA que el programa externo sí cuenta y redondeos de horas extra (segundos frente a minutos). Ningún fallo del
ERP. **Esa coincidencia se pierde en la primera hora tras desplegar la carga por puntos** (tercera fila de arriba): el primer
cálculo automático cambia los valores de la tabla y todas las cifras con ellos. Se aceptó para que arranque solo; quien quiera
conservar un valor lo fija a mano nada más desplegar.

## 9. Qué mirar cuando algo falla

| Síntoma | Qué mirar |
|---|---|
| Un técnico (no admin) ve «No tienes permisos» | Es lo esperado: solo el ADMIN |
| Una cifra no cambia tras cambiar un papel o un valor | La hora «calculado a las…» de la cabecera. Si no se ha movido, el controlador que escribió no llamó a `invalidar()`. Como mucho, 5 minutos |
| Un festivo nuevo no se nota | Los festivos no invalidan la foto: esperar 5 minutos |
| Sale un guion en vez de una cifra | Menos del mínimo de volumen en ese periodo (§1) |
| Un técnico sale «sin objetivo» | Es del apoyo o no tiene mejor tramo (menos de 20 jornadas en el último año): no hay fila de objetivo guardada |
| Un técnico no sale en el taller | Es del apoyo, o no tiene el rol Técnico |
| Una cifra de glass, marco o láser cambió el día 1 | Es la igualación del mes (Log `IGUALACION_GLASS`; R, G y el factor en «Puntos por fila» de Carga por puntos) |
| Cambiaron todas las cifras la primera hora tras el despliegue | Es la igualación de glass, marco y láser y el equipo único (Log `IGUALACION_GLASS`); §8 |
| La primera carga tarda | Es la foto en frío; las siguientes van con la foto hecha. Mirar `RendimientoEstadisticasTest` |
| Cifras distintas del programa externo | El §8. Para el resto, el script de comparación (`comparar.py`, en las notas del equipo) |

## 10. Pruebas

- **Lógica pura** (JUnit, un fichero por regla): tareas, reparaciones, combinación de puntos, jornadas y horas extra,
  periodos, objetivos, calibración, rendimiento del día y controles, con los ejemplos del spec §10.1.
- **Servidor:** 403 para los demás roles en todas las rutas; un cambio de valor o de papel invalida la foto; contrato
  OpenAPI (`OpenApiContractTest`); rendimiento con 150 000 reparaciones simuladas (`RendimientoEstadisticasTest`, que repite
  la medida hasta 3 veces sin aflojar los límites).
- **Web:** Vitest de cada pestaña, del formulario de valores y del menú; Playwright local con API falsa a 1280 y 390 px
  (`tests/local/estadisticas.spec.ts`).
- **Preproducción:** `tests/e2e/estadisticas.spec.ts` (solo contra preproducción): 403 del técnico, las cuatro pestañas,
  cambiar el pulido recalcula, un grupo APOYO saca al técnico del taller; lo deja todo como estaba.

## 11. Lo que viene

| # | Subproyecto | Qué añade |
|---|---|---|
| 2 | Captura en el taller | **En rama (23/12):** «Pantalla rota» como etiqueta del IMEI (en glass / al abrir), que se cierra al guardar una reparación con pieza `lcd…`. Sustituye a la línea del formulario de glass del 21/12 ([spec](../superpowers/specs/2026-12-23-pantalla-rota-etiqueta-design.md)). Descartados: motivo en la fila Pantalla, «pendiente de pantalla», «otro» de una lista |
| 3 | Calidad | Pantallas rotas y reincidencia; pestaña Calidad |
| 4 | Revisiones de NSYS | Revisiones de entrada en los puntos; pestaña «Lo que llega» |
| 5 | Proveedores | Pestaña Proveedores |
| 6 | Ficha del técnico | Con permisos y registro de accesos |
| 7 | Apagar el programa externo | Una sola fuente |

Las reglas pueden cambiar antes de seguir: la idea es revisarlas con estudios de talleres parecidos.
