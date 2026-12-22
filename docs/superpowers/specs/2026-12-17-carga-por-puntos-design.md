# Carga de técnicos por puntos, objetivos de mejora y vista de Rendimiento — diseño

| | |
|---|---|
| **Fecha** | 17/12/2026 |
| **Versión** | Número al salir (registro de versiones). Va después de la 1.11.x (horario por técnico) |
| **Estado** | Aprobado en brainstorming con prototipo (17/12); cambios del 18/12 aprobados con su prototipo. **Implementado en rama (20/12)**, sin preprod ni producción. La referencia viva es [`docs/modulos/rendimiento-y-carga.md`](../../modulos/rendimiento-y-carga.md); lo que cambió al implementar, en la nota de abajo |
| **Prototipo** | [`assets/2026-12-17-carga-por-puntos-prototipo.html`](assets/2026-12-17-carga-por-puntos-prototipo.html) y, para horario y ausencias, [`assets/2026-12-18-ausencias-prototipo.html`](assets/2026-12-18-ausencias-prototipo.html) (datos inventados) |
| **Cambios del 18/12** | Un solo equipo con la escala de glass igualada cada mes; grupos Taller y Apoyo; días que no viene (§9.3, §10.3, §17) |
| **Cambios del 21/12** | La rama lleva la 1.15.0 y las Estadísticas pasan también a un solo equipo, Taller y Apoyo, con la tabla igualada; migración sobre la base de la 1.15.0 y vuelta atrás; un solo control del grupo, la columna «Grupo»; `/api/estadisticas/**` sigue solo ADMIN (§9.3, §11.1, §12.2, §12.3, §13, §15) |
| **Cambios del 22/12** | **Calibración por tiempo apagada** (Imad, medida con datos reales): la tabla de puntos por fila se queda en la v7 y se cambia a mano; el ERP solo calcula glass, marco y láser (la igualación). Se estudia aparte una medida por «días mezclados» (§10.1; decisión [`2026-12-22-calibracion-por-tiempo-apagada.md`](../../decisiones/2026-12-22-calibracion-por-tiempo-apagada.md)) |
| **Relación** | Adelanta de la versión de **Estadísticas base** (spec `2026-12-15-estadisticas-base-design.md`, rama `docs_estadisticas_base`) el cálculo de puntos v7, la tabla de valores y el papel del técnico. Esa versión los reutiliza (§13) |

> **Nota de estado (20/12): lo que cambió o se concretó al implementar.**
> - La tarea de cada hora calibra **una vez al mes** mirando si la tabla ya tiene medidas de este mes, no si hay niveles; la
>   igualación va después y solo si se calibró. Si una de las dos cambia la tabla, se rehace el mes. **22/12: la calibración
>   por tiempo se apaga** (§10.1); la igualación va sola, una vez al mes.
> - Tabla nueva `Igualacion_glass` (la medida de cada mes, para la columna «Medido») y ruta nueva
>   `GET /api/rendimiento/escala-glass?desde&hasta&v7` (R y G de un rango, para el script de comparación).
> - `/api/rendimiento/ritmo` incluye a quien ya no está pero trabajó en el rango (§7 manda).
> - «Ese día sí vino» (§17) cuenta solo lo registrado por él **desde el formulario** (con su asignación, «✓ Guardar fila» o
>   «Completar» de pulidos), con el mismo criterio que la quita automática: una corrección de Logística o una edición no
>   cuentan. La quita automática es solo la de **hoy**.
> - Un ausente sigue pudiendo recibir asignaciones a mano; en el panel lleva los % a 0 y sin puntos.
> - El pulido tiene estimación propia en `Carga_estimacion` (0,75 de partida): el «fijo, sin estimación» de D8 queda en que
>   no depende de las piezas. (Hasta el 22/12 se medía también por tiempo; desde entonces, a mano, como el resto, §10.1.)
> - Cambiar los pesos del objetivo no rehace el mes: se aplica el día 1 siguiente (§8).
> - **El orden cambió (Imad, 18/12): la 1.15.0 (Estadísticas base) salió antes** (en producción el 21/12). **Desde el 21/12 la
>   rama la lleva** (merge de `main`) y `sql/migracion-carga-puntos.sql` está escrita para esa base: convierte
>   `REPARACION/CRISTAL/POSVENTA/APOYO/NO_CUENTA` a `TALLER/APOYO`, guarda copias, no pisa valores y tiene vuelta atrás (§11.1,
>   §13). Las Estadísticas de la 1.15.0 usan ya el mismo grupo y la tabla igualada. Pendiente: preprod con ella y juntar las dos
>   pantallas (§13).

## 1. Problema

- El panel de carga mide **asignaciones**, no trabajo. Cada asignación pesa una fracción fija de la jornada (normal 1/20, chasis 1/8,
  glass 1/17, por cerrar 1/12 de su tipo, pulido 0). No ve qué piezas lleva el teléfono: uno con batería pesa igual que uno con
  pantalla, batería y cámara.
- **El 100 % es el mismo para todos.** Los topes se midieron como techo del taller, no como el ritmo de cada técnico.
- **No hay objetivo de mejora.** Nadie ve si un técnico va mejor o peor que su propio nivel ni cuánto le falta para el mejor.
- Los **puntos del ERP** (`Dificultad_puntos`, `PuntosCalculo`) son una tabla antigua que suma pieza a pieza. El taller lleva meses
  midiéndose con otra, la **valoración v7** del programa externo «Calidad del taller» (detalle en Apuntes). Son dos fuentes para lo mismo.
- El endpoint `/api/reparaciones/estadisticas/puntos` no tiene `@PreAuthorize`: cualquier usuario recibe los puntos de todos.

## 2. Decisiones

| # | Decisión |
|---|---|
| D1 | **Barra verde = puntos exactos** de las filas hechas hoy, con la valoración v7 y sus reglas de combinación (§5) |
| D2 | **Barra de arriba = estimación**. Cada asignación abierta vale lo mayor entre la **estimación de su tipo** y lo que ya lleva hecho; al cerrarla, solo lo hecho. Nunca queda por debajo de la verde (§6) |
| D3 | **El 100 % de cada técnico es su propio nivel**: puntos por jornada de 8 h en sus últimos 6 meses, solo en horario laboral, escalado a sus horas de hoy (§7) |
| D4 | **Objetivo mensual**: nivel + 10 % de lo que le falta para la media del resto del equipo + 20 % de lo que le falta para el mejor del equipo. Sin tope. Se fija el día 1 (§8) |
| D5 | **Rol nuevo RENDIMIENTO**. Ve los puntos (vista de Rendimiento y cifras del panel). Se puede dar también a un técnico (desde el 22/12, ver §9.1). El ADMIN lo tiene. Logística solo ve porcentajes (§9) |
| D6 | **Dos tablas que se calculan solas**: la de puntos por fila y la de estimación por asignación. Un valor puesto a mano manda y se queda fijo hasta que se quita; entonces vuelve el del ERP (§10) |
| D7 | Las «otras acciones» se interpretan **por su texto**, con palabras clave. **Sin desplegable** en el formulario |
| D8 | **El pulido cuenta** en la carga: 0,75 fijo, sin estimación |
| D9 | **«Por cerrar» se queda como anotación** (etiqueta, menú, bloqueo del cambio de tipo, CSV) y **no afecta a los puntos** |
| D10 | Todo se calcula en el **servidor**. Los puntos solo salen hacia quien tiene RENDIMIENTO |
| D11 | El reparto automático de glass sigue con su cálculo actual; solo deja fuera a quien no viene ese día (§17) |
| D12 | **Un solo equipo** (Imad, 18/12): hay técnicos que hacen glass y reparación, así que no se separan en grupos Reparación y Cristal. Todos se comparan juntos y, para que sea justo, el ERP **iguala cada mes la escala de glass, marco y láser**: un día completo de glass vale lo mismo que uno de reparación (§10.3) |
| D13 | **Grupos: Taller y Apoyo.** El apoyo es como las horas extra: fuera del rendimiento del equipo, dentro de lo que genera el taller. Se marca a mano; solo el ADMIN lo cambia (§9.3) |
| D14 | **Días que no viene** (Imad, 18/12): días enteros, marcados a mano por ADMIN o RENDIMIENTO en la ventana del horario. Ese día sale como «Ausente» en el panel, no recibe glass automática y no es jornada. Una reparación registrada ese día desde el formulario quita la marca sola (§17) |

## 3. Glosario

- **Fila:** una línea de `Reparacion_componente` (`ES_SOLICITUD = 0`) de un trabajo R o G cerrado, o un trabajo P (pulido) cerrado.
- **Reparación del técnico:** todo lo que hace un técnico a un IMEI con un hueco de 3 días como máximo entre un día y el siguiente.
- **Jornada:** 8 horas de horario laboral. Un lunes de 9 h son 1,125 jornadas; un viernes de 6 h, 0,75.
- **Horario laboral:** el horario de cada técnico de la 1.11.0 (o el del taller), con 15 min de margen después de la salida. Fuera de
  él, y sábados, domingos y festivos (`Calendario_festivo`), son horas extra.
- **Equipo:** los técnicos activos del grupo Taller. Las medias, el mejor y la mediana se calculan entre ellos (§9.3).
- **Apoyo:** técnico que repara de vez en cuando. Lo suyo cuenta en lo que genera el taller, no en su rendimiento (§9.3).
- **Día que no viene:** día entero marcado en la ventana del horario (§17).

## 4. Visión general

```mermaid
flowchart LR
    F[Filas cerradas<br/>R, G, P] --> M[Motor de puntos v7]
    TP[Tabla de puntos por fila<br/>ERP o a mano] --> M
    M --> V[Verde de hoy<br/>por técnico]
    A[Asignaciones abiertas] --> R[Roja: lo que queda]
    TE[Tabla de estimación<br/>ERP o a mano] --> R
    M --> R
    M --> N[Nivel y objetivo<br/>del mes]
    H[Horario por técnico<br/>y festivos] --> N
    H --> C
    N --> C[Carga de hoy<br/>% y puntos]
    V --> C
    R --> C
    C --> P[Panel flotante]
    N --> VR[Vista Rendimiento]
    M --> VR
```

Tareas programadas:

Una sola tarea **cada hora** (la primera, tres minutos después de arrancar) hace lo que falte, así no depende de que el servidor
esté encendido a una hora fija:

| Cuándo | Qué |
|---|---|
| El mes en curso aún no tiene niveles (el día 1, o al desplegar) | Igualación de glass (§10.3; la calibración por tiempo de la tabla de puntos por fila está apagada desde el 22/12, §10.1); nivel y objetivo de cada técnico para el mes |
| La estimación no se ha calculado hoy | Estimación por asignación: media real de 6 meses por tipo |
| Al guardar la tabla de puntos, cambiar el grupo de un técnico o marcar o quitar un día pasado que no vino | Nivel y objetivo del mes en curso, otra vez |

Al desplegar, la primera vuelta deja la base inicial sola.

## 5. Puntos de lo hecho (barra verde)

Son las reglas del programa externo, tal como las recoge el spec de Estadísticas base (§5.2-5.4). Resumen:

### 5.1 De fila a tarea

| Prefijo de `Componente.TIPO` (minúsculas) | Tarea |
|---|---|
| `bat` | Batería |
| `cha` | Chasis |
| `lcd` (también los acabados en `ic`) | Pantalla |
| `cam`, `flexcam` | Cámara |
| `face` | Face ID |
| `carg` | Puerto de carga |
| `dg` | Digitalizador |
| `tapa` | Tapa trasera |
| `mc` (en G) | Marco |
| `g` + `i`/`ix` (en G) | Glass |
| Trabajo P | Pulido |
| `otro…` | Según el texto (abajo) |
| Cualquier otro | Otro |

**Texto de un «otro»**: las reglas del §5.2 del spec de Estadísticas base, **tal cual y en su orden** (observación sin tildes y en
minúsculas; gana la primera que encaja): vacío → sin comentario; «abrir» y «cerrar» → abrir+cerrar; «abrir» → abrir; «cerrar» →
cerrar; «laser» → láser; «lav»/«limp» → lavado; «alt» → altavoz; «boton» → botonera; «puerto»/«carga» → puerto de carga (como
«otro», no como principal); «tapa» → tapa trasera; «calib» → calibrar batería; «lente» → lente de cámara; «flex» → flex;
«sensor»/«prox» → sensor; «mic» → micrófono; «pulir» → pulir; si no, «otro: texto». Todas las que no son abrir, cerrar, láser,
tapa ni pulir puntúan como «otro».

Un «otro» que solo anota una pantalla rota (habla de «pantalla» o «lcd» y dice «rota», «he roto» o «rota por mí», sin otra tarea) es
una **nota**: no es trabajo. En un trabajo G, un «otro» que no es láser, abrir o cerrar es «otro refurbish»: 0 puntos. «Pulir» en un R
cuenta como pulido, salvo que ese teléfono tenga un P ese día. La misma pieza en el mismo teléfono, técnico y día cuenta una vez. La
cantidad no multiplica.

Las reglas de texto están en el código, no en una tabla: cambiarlas es una versión.

### 5.2 Valores y reglas

Valores de partida (v7); desde el despliegue los calcula el ERP (§10):

| Tarea | Puntos | Principal |
|---|---|---|
| Chasis | 3 | sí |
| Pantalla | 1,5 | sí |
| Puerto de carga | 1,5 | sí |
| Batería | 1 | sí |
| Tapa trasera | 1 | sí |
| Face ID / Digitalizador | 1 | sí |
| Cámara | 0,7 | sí |
| Glass / Marco | 0,625 cada uno | no |
| Pulido | 0,75 | no |
| Otro | 0,75 | no |
| Abrir / Cerrar | 0,375 cada uno | no |
| Láser | 0,25 | no |
| Nota | 0 | no |

Por **reparación del técnico**, en este orden:
1. **Abrir y cerrar** puntúan solo si en esa reparación no hay ningún otro trabajo con puntos ni ninguna pantalla (el láser no cuenta
   como otro trabajo). Como mucho 0,75 por reparación.
2. **Principales:** la **tapa trasera con un chasis no suma** (0; añadido el 22/12: cambiar el chasis ya incluye la tapa); la de
   más puntos cuenta entera; las demás al **50 %**. La batería con un chasis vale **0,25**.
   El orden en que se guardan las filas no importa.
3. Los **«otro»** suman como mucho **1,5** por reparación; si pasan, se reducen en proporción.
4. Una reparación no pasa de **4**; si pasa, todas sus líneas se reducen en proporción.
5. Se ajusta **línea a línea**: cada línea conserva su día. Si una batería del lunes pasa a secundaria por una pantalla del martes, el
   lunes queda en 0,5 y el martes suma 1,5.

Con estas reglas, guardar una fila más casi nunca baja el total de una reparación. La única excepción es abrir y cerrar (0,75)
seguidos solo de un glass o un marco (0,625): baja 0,125. Se acepta tal cual, para no apartarse del programa externo.

Quedan **fuera** en esta versión: la pantalla rota por el propio técnico (vale 0 en el programa externo; necesita la atribución de
roturas) y las revisiones en NSYS (0,2 cada una).

### 5.3 Verde de hoy

Verde de un técnico = suma de los puntos de sus líneas de **hoy** (todas, también las de horas extra), con sus reparaciones calculadas
mirando hasta 3 días atrás. Con el alcance «Pedidos», solo las líneas de trabajos con cliente.

## 6. Estimación de lo asignado (barra de arriba)

| Asignación abierta | Estimación de partida |
|---|---|
| Reparación normal | 1,14 |
| Reparación con chasis (`ES_CHASIS`) | 3,38 |
| Glass | 1,43 |
| Pulido | 0,75 |

(Medias reales de jul-dic de 2026 calculadas con el programa externo. Desde el despliegue las calcula el ERP, §10.)

- **Lo que le queda** a una asignación abierta = máx(estimación − lo hecho en ella, 0). Lo hecho en ella son los puntos de las líneas
  del mismo técnico e IMEI desde su `FECHA_ASIG`.
- **En espera de pieza** (solicitud activa no recibida): 0, como ahora.
- **«Por cerrar»** no cambia nada.
- **Roja del día** = verde de hoy + lo que queda de todas sus asignaciones abiertas (también las de días anteriores).
- **Al cerrar** una asignación deja de tener estimación: solo cuenta lo hecho. Editar una reparación cerrada (añadir, borrar o
  cambiar una fila) mueve las dos barras a la vez, en el día de cada línea.

Ejemplo, teléfono normal estimado en 1,14: asignado → roja 1,14, verde 0; guarda batería → verde 1, roja 1,14; guarda pantalla →
verde 2, roja 2 (sube con la verde); cierra → las dos en 2. Si solo hubiera hecho la batería, al cerrar las dos quedan en 1.

## 7. El 100 % de cada técnico

- **Nivel** = puntos en horario laboral / jornadas en horario laboral, en los últimos 6 meses. Es jornada un día con trabajo en
  horario laboral, ponderado por sus horas. Los días sin trabajo (vacaciones, baja, libre) no cuentan.
- **Ventana:** los 6 meses anteriores al cálculo, pero **nunca antes del 06/07/2026**: antes el ERP no tenía todas las reparaciones
  (glass y pulidos están completos desde el 15/06). Hasta el 06/01/2027 la ventana será algo menor.
- Se **fija el día 1 de cada mes** y no se mueve en el mes, salvo que se guarde la tabla de puntos, cambie el grupo de un técnico o
  se marque o quite un día pasado que no vino.
- Los días sin trabajo ya no eran jornada. Un **día que no viene** (§17) tampoco lo es, y lo que tenga ese día (solo puede venir de
  editar reparaciones) no entra en su nivel, aunque sí en lo que genera el taller. Un medio día sigue contando como jornada entera.
- **100 % de hoy** = nivel × horas laborales de hoy / 8 (horario propio de la 1.11.0, con su media hora de comida). Sin jornada hoy:
  «—», como ahora.
- **Técnico nuevo:** su 100 % es **lo suyo desde su primera jornada** (sus puntos entre sus jornadas) y se va ajustando solo. Solo
  sin ninguna jornada con puntos en la ventana usa la **mediana del taller**, igual que el apoyo (decisión de Imad, 17/12).
- **Mediana del taller:** niveles del equipo (grupo Taller) con **60 jornadas o más** (unos 3 meses, el «mínimo para el equipo»);
  el apoyo no entra. Si nadie llega a 60, la del equipo con nivel propio.
- **Apoyo:** no tiene nivel; su 100 % de hoy sale de la mediana del taller.
- **Técnicos inactivos:** salen de todo (panel, vista, equipo, medias, mejor y mediana) desde el siguiente cálculo. Lo que hicieron
  sigue contando en la línea «Taller» y en el ritmo del periodo en que lo hicieron.
- Las barras saturan al 100 %, como ahora; el número sigue.

## 8. Objetivo del mes

Se calcula el día 1 con los niveles de ese día, solo para técnicos del equipo (grupo Taller):

> objetivo = nivel + **10 %** × (media del resto − nivel), si la media es mayor + **20 %** × (mejor − nivel), si el mejor es mayor

- **Mínimo para el equipo: 60 jornadas** (unos 3 meses). Hasta entonces un técnico no entra en la media del resto, ni en el mejor, ni
  en la mediana, ni en la fila «Media del equipo»: así un nuevo no rebaja la media ni una racha corta sube el listón (Imad, 17/12).
- **Media del resto:** media de los niveles del equipo, sin él, de quienes tienen 60 jornadas o más.
- **Mejor:** el nivel más alto del equipo, sin él, entre quienes tienen 60 jornadas o más.
- **Sin tope** de subida (decisión de Imad).
- El mejor del equipo tiene como objetivo mantener su nivel.
- Sin objetivo: el apoyo y quien tiene menos de 20 jornadas (con 20 ya tiene objetivo, comparado con los de 60).
- Los porcentajes (10 y 20) y los mínimos (20 para el objetivo y 60 para el equipo) se cambian en la vista; el cambio se aplica el día 1 siguiente.
- **Objetivo del día** (para el panel) = objetivo × horas laborales de hoy / 8.

Ejemplo (equipo con media del resto 17,6 y mejor 20,2): nivel 15,4 → 15,4 + 0,10 × 2,2 + 0,20 × 4,8 = **16,6**.

**Riesgo conocido:** un objetivo solo de puntos premia la rapidez. Las incidencias por mala reparación y la rotura se tratarán más
adelante. Mientras tanto, el objetivo no debe usarse solo, sin mirar la calidad, para premiar o penalizar.

## 9. Roles y grupo

### 9.1 Rol RENDIMIENTO

- Nuevo valor de `Usuario_Rol.ROL`. Se da en Gestión › Usuarios.
- **Compatible con TECNICO** (cambio del 22/12/2026; antes eran incompatibles: «los técnicos no ven los puntos»). Un técnico puede tener también
  RENDIMIENTO y entonces ve los puntos como cualquier usuario con RENDIMIENTO, y conserva todo lo del técnico (Pendientes, su trabajo).
  Los roles se suman: no se oculta nada por ser también técnico. El técnico sin RENDIMIENTO sigue sin ver los puntos.
- **El ADMIN lo tiene** (hay un solo admin, fuera de Gestión).
- Puede tenerlo alguien con LOGISTICA.

### 9.2 Quién ve qué

| | TECNICO | LOGISTICA | RENDIMIENTO / ADMIN |
|---|---|---|---|
| Panel de carga (porcentajes) | no | sí | sí, aunque no tenga LOGISTICA |
| Puntos en el panel (hecho / 100 %, objetivo del día) | no | no | sí |
| Vista Estadísticas › Rendimiento | no | no | sí |
| Editar tablas y parámetros | no | no | sí |
| Gestión › Usuarios: horario y días que no viene (⏱) | no | no | sí |
| Gestión › Usuarios: roles, grupo, altas, activar, contraseñas | no | no | solo ADMIN |

El servidor no envía los campos de puntos a quien no tiene RENDIMIENTO (no basta con ocultarlos en la web).

### 9.3 Grupo del técnico

- Columna nueva `Tecnico.PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'`. Todos empiezan en Taller; el apoyo se
  marca **a mano** (Imad, 18/12). `ES_ESTADISTICA` hoy solo copia activo/inactivo, así que no aporta nada al relleno.
- **Por qué no hay grupos Reparación y Cristal** (Imad, 18/12): hay técnicos que hacen glass y reparación. Con un grupo fijo por
  persona, sus reparaciones se compararían con la línea de glass o al revés, y se pierde precisión. La causa era que glass, marco y
  láser no tienen la misma escala que las reparaciones; se arregla igualando la escala cada mes (§10.3) y comparando a todos juntos.
- **Apoyo** = alguien que no es técnico a jornada completa y repara de vez en cuando. Se trata **como las horas extra**: no cuenta en
  el rendimiento del equipo (nivel, media, mejor, mediana, objetivo, puntos por jornada) pero sí en lo que genera el taller (teléfonos
  y puntos totales, aparte, §12.2).
- Posventa queda fuera hasta que el ERP tenga las revisiones; «no cuenta» se funde con apoyo (Imad, 18/12).
- El grupo se cambia en la columna **«Grupo» de Gestión › Usuarios, solo el ADMIN**, en los usuarios con TECNICO (Imad, 21/12:
  un solo control; el selector de «Cambiar roles» se quita). El cambio va al Log y rehace el nivel y el objetivo del mes.
- **Conversión del 21/12** (la base de la 1.15.0 trae cinco papeles): `REPARACION` y `CRISTAL` → `TALLER`; `APOYO`, `NO_CUENTA` y
  `POSVENTA` → `APOYO`. Después Imad cambia a mano a quien haga falta.

| Grupo | Panel (su 100 %) | Media, mejor y mediana | Objetivo | Lo que genera el taller |
|---|---|---|---|---|
| Taller | su nivel | sí, con 60 jornadas o más | sí, con 20 jornadas o más | sí |
| Apoyo | mediana del taller | no | no | sí, aparte |

## 10. Las dos tablas: las calcula el ERP, se pueden fijar a mano

Funcionan como la reserva de IMEI de Pedidos: el valor del ERP se ve **tenue**; el puesto a mano, **normal con «×»**. Lo puesto a mano
manda y el ERP no lo toca; con «×» se borra y vuelve el del ERP. Junto a un valor a mano se ve en tenue el del ERP y, si se separan más
de un 15 %, cuánto («±20 %»). **Desde el 22/12, en la de puntos por fila el ERP solo calcula glass, marco y láser** (§10.3): las
demás filas son solo a mano (§10.1).

### 10.1 Tabla de puntos por fila (verde)

> **Después (22/12): la calibración vuelve, por «días mezclados»**, en una versión propia justo detrás de esta. Spec
> [`2026-12-22-calibracion-dias-mezclados-design.md`](2026-12-22-calibracion-dias-mezclados-design.md) y decisión
> [`2026-12-22-calibracion-por-dias-mezclados.md`](../../decisiones/2026-12-22-calibracion-por-dias-mezclados.md). Lo de
> abajo cuenta por qué se apagó la de tiempo.
>
> **22/12: la calibración por tiempo está apagada** (Imad; decisión
> [`2026-12-22-calibracion-por-tiempo-apagada.md`](../../decisiones/2026-12-22-calibracion-por-tiempo-apagada.md)).
> - **Por qué:** medida con los datos reales de producción, salía mal. Casi todos los técnicos apuntan en tandas, así que el
>   hueco entre un teléfono y el siguiente mide cuándo apuntan, no lo que cuesta la tarea: «otro» salía a 1,60 (la v7, 0,75) y
>   «abrir», como una batería. Quitar a quien anota en tanda deja la medida en muy pocas personas.
> - **Ahora:** la tabla se queda en la **v7** y **se cambia a mano**. La tarea de cada hora ya no calibra; solo glass, marco y
>   láser tienen valor del ERP (la igualación, §10.3). Las demás filas no tienen «×» ni valor del ERP; en «Medido» dicen
>   «a mano». La migración solo marca `A_MANO` en glass, marco y láser. El código de la calibración se queda, sin uso.
> - **Lo siguiente, aparte:** una medida por **«días mezclados»**. Cada día de cada técnico es una ecuación (minutos de su
>   horario = Σ unidades de cada tarea × minutos de esa tarea) y se resuelven cientos de días a la vez. En la primera prueba,
>   batería, chasis, pulido, otro y glass + marco salen a ±10-20 % de las proporciones de la v7. Si se adopta, será un cambio
>   propio, con su decisión.
>
> Lo de abajo es el diseño original (17/12), que quedó sin uso.

- **Cálculo del ERP, el día 1 de cada mes** (calibración del programa externo): para cada tarea, minutos entre un teléfono y el
  siguiente del mismo técnico en las últimas 13 semanas, solo teléfonos con esa única tarea principal; mediana por técnico (8 casos o
  más) y mediana de esas medianas; se descartan técnicos que anotan en tanda (más del 40 % de sus teléfonos a 2 min o menos del
  anterior) y medianas por debajo de 8 min. Puntos = minutos / 15, con dos decimales.
- **Con menos de 30 casos** se queda el último valor.
- **No se miden por tiempo:** glass, marco y láser (se igualan, §10.3), revisión (a mano), las reglas (50 %, 0,25, 1,5, 4, 3 días,
  a mano) y **abrir y cerrar** (a mano, 0,375; preprod 22/12: un «abrir» suelto mide el ritmo de la línea, 16,5 min, no lo que
  cuesta abrir). Abrir y cerrar tampoco impiden que un teléfono cuente como de una sola tarea (con otra tarea puntúan 0).
- **Arranque:** automático desde el despliegue (decisión de Imad). Ojo: «otro» se midió en 18 min (1,2) y la v7 lo dejó en 0,75 a
  propósito, porque es lo más fácil de inflar. Si nadie lo fija, subirá.
- **Al guardar** (a mano o con «×») se recalculan el nivel y el objetivo del mes en curso y, con ellos, el panel. El historial no se
  guarda calculado: se calcula al pedirlo (§11.3), así que siempre usa la tabla vigente.
- Cada cambio queda en el Log (`PUNTOS_FILA`: clave, antes, después, a mano o ERP). El recálculo del día 1 también.

### 10.2 Tabla de estimación por asignación (roja)

- **Cálculo del ERP, cada noche:** media de los puntos hechos en las asignaciones cerradas de cada tipo en la ventana del §7.
- Con menos de 30 asignaciones de un tipo, se queda el último valor.
- Cambiarla no recalcula nada: solo cambia lo que queda de las asignaciones abiertas.
- Cada cambio a mano va al Log (`ESTIMACION_CARGA`).

### 10.3 Igualación de glass, marco y láser (el día 1)

El principio de la v7: **un día completo vale lo mismo en todas las líneas**. La línea de glass trabaja en tandas y no se puede medir
por tiempo, así que en vez de medirla se iguala con la de reparación:

- **Día de reparación:** un día de un técnico del equipo, en horario laboral, de 0,5 jornadas o más, con el 10 % o menos de sus
  puntos en glass, marco o láser.
- **Día de glass:** igual, pero con el 90 % o más de sus puntos en glass, marco, láser y lo que acompaña a un trabajo G (abrir,
  cerrar).
- Los días mixtos no entran en la medida, pero puntúan con los valores que salgan: por eso da igual cómo reparta cada uno su día.
- **R** = puntos / jornadas de los días de reparación (con la tabla vigente; hasta el 22/12, «recién calibrada»). **G** = lo mismo en los días de glass, con
  los valores **v7** de glass (0,625), marco (0,625) y láser (0,25). **Factor** = R / G.
- Valores del ERP: glass = 0,625 × factor, marco = 0,625 × factor, láser = 0,25 × factor, con tres decimales. Siempre sobre la v7,
  nunca sobre el mes anterior, para que no se acumule.
- Con menos de 30 días de cada tipo en la ventana, se queda el último valor. Un valor puesto a mano manda, como en el resto (§10).
- En la pestaña «Puntos por fila», la columna «Medido» de esas tres dice «igualado: día de glass 15,1 → día de reparación 16,4
  (factor 1,09; 184 y 412 días)». Va al Log del día 1 con antes y después.
- **Límite conocido:** iguala líneas, no personas. Si toda la línea de glass fuera más lenta, no se vería: es lo que acepta la v7.
  La Tarea de comparación (§14.3) enseña R y G de cada mes para vigilarlo.

## 11. Servidor

### 11.1 Base de datos (`sql/migracion-carga-puntos.sql`)

**Desde el 21/12 va sobre la base de la 1.15.0 y ya no es aditiva:** guarda copias (`Tecnico_papel_antes`,
`Dificultad_puntos_antes`, sin `IF NOT EXISTS`: si existen, se para), convierte el papel (§9.3), **no pisa nunca**
`Dificultad_puntos.PUNTOS` (solo añade las claves que falten y marca `A_MANO` lo que el admin cambió desde la 1.15.0 en las
claves que calcula el ERP) y no toca los festivos. Su vuelta atrás está en `sql/vuelta-atras-carga-puntos.sql` y su
comprobación en `sql/comprobar-carga-puntos.sql`. El resto de la tabla de abajo es lo que añade o cambia.

| Cambio | Detalle |
|---|---|
| `Usuario_Rol.ROL` | Añade `'RENDIMIENTO'` al ENUM. Al final, para no cambiar el orden de los existentes |
| `Dificultad_puntos` | Columnas nuevas: `PUNTOS_ERP DECIMAL(5,3) NULL` (último cálculo; NULL si no se mide), `A_MANO BOOLEAN NOT NULL DEFAULT FALSE`, `MINUTOS DECIMAL(5,1) NULL`, `CASOS INT NULL`, `CALCULADO_AT DATETIME NULL`. `PUNTOS` es siempre el valor vigente. **El tipo `DECIMAL(5,3)` y las 21 claves v7 ya los trae la 1.15.0** (§7.1 de su spec): la migración solo añade con `INSERT IGNORE` las que falten (con su v7), **nunca pisa `PUNTOS`**, y marca `A_MANO` lo que el admin cambió desde la 1.15.0 en las claves que calcula el ERP |
| `Tecnico.PAPEL_ESTADISTICA` | §9.3 |
| `Carga_estimacion` (nueva) | `TIPO ENUM('NORMAL','CHASIS','GLASS','PULIDO')` PK, `PUNTOS DECIMAL(5,3)`, `PUNTOS_ERP DECIMAL(5,3) NULL`, `A_MANO BOOLEAN`, `CASOS INT`, `CALCULADO_AT DATETIME` |
| `Objetivo_mes` (nueva) | `MES CHAR(7)` + `ID_TEC` PK, `PAPEL` (el grupo de ese día), `PUNTOS DECIMAL(8,2)` (de la ventana), `NIVEL DECIMAL(5,2)`, `JORNADAS DECIMAL(6,2)`, `USA_MEDIANA BOOLEAN`, `MEDIA_GRUPO`, `MEJOR_GRUPO DECIMAL(5,2) NULL` (del equipo; se mantienen los nombres), `OBJETIVO DECIMAL(5,2) NULL`, `CALCULADO_AT` |
| `Parametro` | `OBJ_PESO_MEDIA` 10, `OBJ_PESO_MEJOR` 20, `OBJ_MIN_EQUIPO` 60, `OBJ_MIN_OBJETIVO` 20 |
| `Ausencia` (nueva) | `ID_TEC` + `FECHA` PK, `CREADO_POR` (ID_USU), `CREADO_AT`. Índice por `FECHA` (§17) |

Vista previa (valores actuales de `Dificultad_puntos` de producción, que pueden no ser los de la semilla), migración y comprobación,
como las demás. La vuelta atrás ya no es «la versión anterior sin tocar la base» (el servidor de la 1.15.0 no entiende el papel
convertido): es `sql/vuelta-atras-carga-puntos.sql`, antes de arrancar el servidor anterior. Las tablas y columnas nuevas se quedan.
Los valores antiguos salen de `Dificultad_puntos_antes`.

**Quien tiene solo RENDIMIENTO se queda sin roles:** la vuelta atrás borra todas las filas `RENDIMIENTO` de `Usuario_Rol` y deja el ENUM con tres valores. Antes de lanzarla, se lista quién tiene RENDIMIENTO (la vista previa del script enseña a quien lo tiene como único rol) y se le da otro rol o se le desactiva desde la web; después, a quien lo necesite se le devuelven sus roles a mano.

### 11.2 Paquetes (lógica pura, sin Spring)

- `estadisticas`: el motor v7, copiado tal cual del plan de Estadísticas base para que aquella versión lo encuentre hecho:
  `Tareas` (fila → tarea, §5.1), `Reparaciones` y `Puntos` (puntos por línea, §5.2, con la tabla vigente) y `Jornadas` (horario de
  cada técnico por fecha de la 1.11.0 + festivos → horas del día y si una línea es hora extra).
- `rendimiento`: `Niveles` (nivel, jornadas, mediana y objetivo, §7 y §8), `CalibracionFilas` (§10.1; sin uso desde el 22/12 y borrada con la calibración por días mezclados, `CalibracionDias`), `Estimaciones` (§10.2) y
  `CargaPuntos` (verde, lo que queda y 100 % de hoy, §5.3, §6 y §7); junto a ellos, el DAO, el servicio, la tarea de cada hora y el
  controlador.

### 11.3 Rendimiento

- El panel se pide cada 30 s por cada usuario con él abierto. Por eso **nivel y objetivo se leen de `Objetivo_mes`** y la estimación de
  `Carga_estimacion`; en cada petición solo se calculan las líneas de los últimos 14 días (lo hecho en asignaciones abiertas de días anteriores) y las asignaciones abiertas.
- La vista de Rendimiento calcula el mes en curso, el anterior y las dos semanas al pedirla, **hasta ayer**, con caché hasta medianoche
  o hasta que cambie la tabla de puntos. Límite de 15 s por petición; objetivo: menos de 2 s.
- El cálculo del día 1 y el del guardado de la tabla recorren 6 meses en memoria (unas 25.000 filas); objetivo: menos de 5 s.

### 11.4 API

| Método y ruta | Quién | Qué |
|---|---|---|
| `GET /api/reparaciones/carga-tecnicos` | LOGISTICA (como ahora), RENDIMIENTO, ADMIN | Igual que ahora (`pctHecho`, `pctPendiente`, desglose, jornada), con los % ya en puntos. Con RENDIMIENTO, además `puntosHecho`, `puntosPendiente`, `puntosCien`, `objetivoDia` y `usaMediana` (campos sueltos y nulos para los demás: un `$ref` no puede ser nulo en OpenAPI 3.0). Si el cálculo en puntos falla, salen los % de antes |
| `GET /api/rendimiento/tecnicos` | RENDIMIENTO, ADMIN | Pestaña Técnicos (§12.2) |
| `GET`/`PUT /api/rendimiento/puntos-fila` | RENDIMIENTO, ADMIN | Tabla de puntos por fila y reglas. El PUT lleva por clave un valor a mano o «quitar» |
| `GET`/`PUT /api/rendimiento/estimacion` | RENDIMIENTO, ADMIN | Tabla de estimación |
| `GET`/`PUT /api/rendimiento/objetivos` | RENDIMIENTO, ADMIN | Pesos y mínimos |
| `POST /api/rendimiento/objetivos/previa` | RENDIMIENTO, ADMIN | Objetivos que saldrían con otros pesos y mínimos (no guarda) |
| `POST /api/rendimiento/calculadora` | RENDIMIENTO, ADMIN | Puntos de un teléfono con las piezas pulsadas |
| `GET /api/rendimiento/ritmo?desde&hasta&v7` | RENDIMIENTO, ADMIN | Puntos y jornadas de cada técnico en un rango (para comparar con el programa externo, §14.3) |
| `PUT /api/usuarios/{idUsu}/papel-estadistica` | ADMIN | Grupo del técnico: `TALLER` o `APOYO` |
| `GET /api/usuarios` | ADMIN, RENDIMIENTO | La lista de Usuarios (la misma para los dos; el resto de `/api/usuarios/**` sigue siendo solo ADMIN) |
| `GET`/`PUT`/`DELETE /api/usuarios/{idUsu}/horario…` | ADMIN, RENDIMIENTO | El horario de la 1.11.0, ahora también para RENDIMIENTO |
| `GET /api/usuarios/{idUsu}/ausencias?desde&hasta` | ADMIN, RENDIMIENTO | Días que no viene y, para pintar el calendario, días con trabajo (hora de su primera línea), festivos y días sin horario (§17) |
| `PUT /api/usuarios/{idUsu}/ausencias` | ADMIN, RENDIMIENTO | `{marcar: [fechas], quitar: [fechas]}`. 422 si una fecha es festivo, no tiene horario o ese día ya registró reparaciones |

- El modal «Asignar trabajos» usa el mismo `carga-tecnicos`: su % de Pedidos pasa a puntos sin cambiar la pantalla.
- `GET /api/reparaciones/estadisticas/puntos` y `PuntosCalculo` **se retiran** (la web no los usa; comprobarlo en el plan).
- `CargaTecnicos.fraccion9h` y los topes se quedan **solo para `PrediccionGlass`** (D11).

## 12. Web

### 12.1 Panel flotante

- Sin cambios para quien no tiene RENDIMIENTO: dos barras, colores por nivel, «Pedidos / Total», minimizar, arrastrar.
- Con RENDIMIENTO: debajo del «✓ %» verde, en gris pequeño, **«10,8 / 17,5»** (puntos hechos / su 100 % de hoy). La columna de cifras
  pasa de 58 a 96 px.
- Burbuja (con RENDIMIENTO): hecho y pendiente estimado en puntos, su 100 % y de dónde sale (su media o la mediana del taller) y el
  objetivo del día.
- No hay marca del objetivo en la barra: la barra satura al 100 % y el objetivo suele estar por encima.
- **Quien no viene hoy** (para todos los roles): abajo, bajo «No vienen hoy», atenuado, sin barras ni %, con «Ausente». La burbuja
  dice que el reparto automático de glass no le da nada hoy y que se le puede asignar a mano. El servidor lo manda en `ausente`.

### 12.2 Estadísticas › Rendimiento

Grupo «Estadísticas» del menú, solo para RENDIMIENTO y ADMIN (hoy lleva a un «pendiente de migrar»).
Ruta `/estadisticas/rendimiento`. Cuatro pestañas (en el móvil, un desplegable):

1. **Técnicos.** Arriba, la línea **«Taller»**: puntos del equipo por día laborable (sin horas extra ni apoyo), este mes frente al
   anterior y esta semana frente a la anterior; debajo, **lo que genera el taller** este mes: puntos y teléfonos en horario normal,
   más los de horas extra y los del apoyo, aparte («1.240 puntos · + 96 de horas extra · + 21,5 de apoyo»). **Una sola tabla** para
   el equipo, con la media y el mejor arriba. El apoyo va en una sección aparte, «Apoyo», solo con teléfonos y puntos de este mes,
   el anterior, esta semana y la anterior (sin nivel, objetivo ni colores).
   Columnas en puntos por jornada de 8 h: nivel (6 meses), objetivo del mes, este mes, mes anterior, esta semana, semana anterior
   (hasta ayer) y horas extra del mes. Cada cifra en verde si llega al objetivo, ámbar si está por encima de su nivel sin llegar y
   rojo si está por debajo; flecha con la diferencia frente al periodo anterior. Al pulsar un técnico, cómo sale su objetivo y sus
   puntos del mes por tipo. Etiquetas: «usa la mediana» (sin jornadas con puntos), «N/60 jornadas: aún no cuenta en el equipo», «jornada reducida». Al pie de la tabla, la fila
   **«Media del equipo»** con la media de cada columna entre quienes tienen 60 jornadas o más, para ver si mejora el equipo entero
   (pedido de Imad, 17/12).
2. **Puntos por fila.** La tabla (§10.1) con columnas Puntos, Medido («igualado: …» (§10.3) en glass, marco y láser; «a mano» en las demás desde el 22/12; antes, «46 min · 612 casos», «pocos casos» o «no se mide por tiempo»),
   Principal y Cómo la reconoce el ERP; las reglas; una **calculadora** (se pulsan piezas y sale el total con el detalle de cada
   línea); el registro de cambios. Guardar pide confirmar con la lista de cambios y el aviso del recálculo.
3. **Estimación por asignación.** La tabla (§10.2) con el número de asignaciones de cada tipo.
4. **Objetivos.** Pesos y mínimos, con la vista previa de los objetivos que saldrían.

Las pestañas de Estadísticas base (Hoy/Ayer, Equipo, Productividad, Datos y método) **siguen en su pantalla**, «Estadísticas ›
Rendimiento» (solo ADMIN), que desde el 21/12 usa el mismo grupo Taller/Apoyo y la misma tabla igualada. El menú tiene los dos
enlaces y solo uno sale activo; el título de esta página es «Carga por puntos». Queda abierto juntar las dos pantallas y abrir
`/api/estadisticas/**` al rol RENDIMIENTO: **en esta versión esas rutas son solo del ADMIN** (decisión de Imad, 21/12).

### 12.3 Gestión › Usuarios

- Casilla **RENDIMIENTO** junto a TECNICO y LOGISTICA. Se puede marcar junto a TECNICO
  (desde el 22/12 ya no se desactivan entre sí).
- Columna **«Grupo»** (Taller / Apoyo) en la tabla, con desplegable solo para el ADMIN, en los usuarios con TECNICO. Es el único
  control (Imad, 21/12): «Cambiar roles» ya no lleva el grupo. RENDIMIENTO ve el texto. Quien recibe el rol Técnico empieza en Taller.
- **Quien tiene RENDIMIENTO** (sin ser ADMIN) entra en Gestión › Usuarios y ve **la misma tabla** que el ADMIN, pero en Acciones solo
  el reloj ⏱ de cada técnico: no cambia roles ni grupo, ni activa, elimina o restablece contraseñas. El menú le enseña Gestión ›
  Usuarios (no Logs).
- **La ventana del reloj** lleva arriba un interruptor **«⏱ Horario» / «📅 Días que no viene»** (con el número de días marcados de
  hoy en adelante). «Horario» es la ventana de la 1.11.x sin cambios (ya sin «Copiar el lunes»). «Días que no viene» es el
  calendario del §17.
- Bajo el nombre del técnico, junto a la etiqueta del horario propio, sale «No viene hoy» o «No viene 22/12 – 05/01» (el próximo
  tramo).
- **Tooltip de la etiqueta del horario** (ratón, teclado o toque): «Horario propio desde el 01/09/2026», cada día con sus horas
  («Miércoles: 8:30–13:00 · 4,5 h»), los días que no trabaja y el total de la semana frente a las 40 h del taller.

### 12.4 En el móvil

- Panel: abajo a todo el ancho, como ahora; la cifra en puntos no sale (solo los %) para no apretar la fila.
- Rendimiento: pestañas en desplegable; las tablas se desplazan dentro de su marco con la columna del técnico fija; la calculadora y
  las reglas, una debajo de otra.
- Usuarios: las casillas y el grupo, como el resto de la ficha en el móvil. La ventana del reloj ocupa toda la pantalla; el
  calendario se adapta al ancho (siete columnas fluidas). El tooltip del horario se abre al tocar la etiqueta.
- Panel: la fila «Ausente» va abajo, como en escritorio.
- Ningún ancho fijo nuevo sin su `max-md:`. Prueba visual de escritorio a 0 píxeles. Si alguna de sus capturas tiene el panel con
  RENDIMIENTO, la diferencia es a propósito y se renueva esa referencia.

## 13. Relación con Estadísticas base

Esta versión adelanta de aquella: el motor de puntos v7 (§5.2-5.4 de aquel spec), la tabla `Dificultad_puntos` en v7 con tres
decimales y sus claves, y `Tecnico.PAPEL_ESTADISTICA`. Al retomar Estadísticas base hay que:

- quitar de su plan las tareas de esas tres cosas y usar el paquete `puntos`;
- usar la tabla con valor del ERP y valor a mano (§10) en lugar de «editable por ADMIN»;
- mostrar sus pestañas dentro de Estadísticas › Rendimiento y abrirlas al rol RENDIMIENTO, no solo a ADMIN;
- su pestaña «Equipo» y la de «Técnicos» de aquí se solapan: decidir allí si se juntan;
- **los grupos cambian** (18/12): `PAPEL_ESTADISTICA` es solo `TALLER` / `APOYO` y no hay «Línea de cristal» aparte (la escala se
  iguala, §10.3); posventa volverá con las revisiones;
- usar `Ausencia` (§17) para los días que no viene.

**Estado el 21/12.** La 1.15.0 salió antes (en producción el 21/12) y esta versión la trae: **lo de los grupos y la tabla
igualada está hecho** (las Estadísticas usan Taller/Apoyo y la tabla igualada; ver la decisión
[2026-12-21](../../decisiones/2026-12-21-estadisticas-un-solo-equipo.md)). **Sigue abierto** juntar las dos pantallas y abrirlas a
RENDIMIENTO: por decisión de Imad, `/api/estadisticas/**` y las pantallas de la 1.15.0 siguen siendo **solo ADMIN** en esta versión.

Avisar a la sesión de Estadísticas base al aprobar este spec.

## 14. Pruebas

### 14.1 Unitarias (lógica pura)

- `Tareas`: cada prefijo y cada regla de texto, incluidos «otro» en G, «pulir» en R y duplicados.
- `Puntos`: los casos de la v7 (batería + pantalla = 2; chasis + batería = 3,25; batería + lavado = 1,75; chasis + pantalla + 3
  «otro» = 4; batería sola = 1; abrir lunes + cerrar martes = 0,75 y un teléfono; batería y abrir lunes + cerrar martes = 1); orden de
  guardado indiferente; la verde nunca baja al añadir una fila.
- Estimación: lo que queda con 0, una y varias filas; pasarse de la estimación; cerrar; en espera de pieza; «por cerrar» no cambia nada.
- Nivel: ventana con el suelo del 06/07/2026, días sin trabajo, horas extra fuera, jornada reducida, festivos, lo suyo desde la primera jornada, mediana sin jornadas, mínimo de 60 para media, mejor, mediana y fila del equipo, inactivos fuera, apoyo sin nivel, día que no viene.
- Objetivo: la tabla de ejemplos del brainstorming (10 % y 20 %), el mejor con menos de 60 jornadas, el mejor del equipo, apoyo sin
  objetivo, un técnico mixto comparado con todo el equipo.
- Calibración: tandas, menos de 8 min, menos de 30 casos, tareas que no se miden, valor a mano que no se toca.
- Igualación (§10.3): días de reparación, de glass y mixtos; factor sobre la v7 (no se acumula); menos de 30 días; valor a mano.
- Días que no viene: no es jornada; lo editado ese día fuera del nivel; festivo, sin horario y día con reparaciones rechazados; la
  reparación desde el formulario la quita y editar no; panel y reparto de glass sin él.

### 14.2 Servidor

- Roles: TECNICO no recibe la carga; LOGISTICA la recibe sin `puntos`; RENDIMIENTO y ADMIN con `puntos`; `/api/rendimiento/**`
  rechaza a TECNICO y LOGISTICA; TECNICO + RENDIMIENTO se acepta al guardar roles y ve la carga con puntos, Carga por puntos y Gestión › Usuarios.
- Contrato OpenAPI (`OpenApiContractTest`) y `schema.d.ts` de la web al día.

### 14.3 Comparación con el programa externo (la prueba principal)

Script en Apuntes que compara, con la misma copia del ERP, los puntos por técnico y mes y los puntos por jornada del ERP con los del
programa externo. Deben cuadrar salvo las diferencias conocidas (§5.2: rotura propia y revisiones; ventana desde el 06/07/2026).
Como el programa externo usa la v7, se compara con `v7=true`. Al final enseña **R y G por mes** (§10.3) con la v7 y con la tabla del
ERP, para ver cuánto se separaban las dos escalas y comprobar que la igualación las junta.

### 14.4 Web

- Panel: con y sin RENDIMIENTO, alcance Pedidos/Total, sin jornada, mediana.
- Rendimiento: las cuatro pestañas, celdas ERP / a mano / «×», guardar con confirmación, calculadora.
- Usuarios: casillas incompatibles y grupo; RENDIMIENTO ve la tabla con solo ⏱; interruptor Horario / Días que no viene; calendario
  (marcar, quitar, bloqueados, aviso del día con reparaciones, «Hoy no viene»); tooltip del horario.
- Panel: fila «Ausente».
- Prueba visual de escritorio (0 px) y la del móvil.

### 14.5 Preproducción

E2E con datos creados por API y borrados al acabar (nunca en producción): asignar, guardar filas, ver la verde y la de arriba
moverse; cerrar; cambiar un valor a mano y quitarlo; marcar un día que no viene, verlo en el panel, registrar una reparación y ver
que se quita. Y mirar con datos reales: niveles y objetivos de diciembre razonables, el factor de la igualación de glass, panel con
cada rol.

## 15. Despliegue

1. Migración (antes del servidor), **fuera de horario**: no es aditiva y el corte se estima en 40-60 s. Vista previa con los valores
   actuales de `Dificultad_puntos` y el reparto de papeles.
2. Servidor y web.
3. **Base inicial:** calibración, igualación, estimación y niveles y objetivos del mes en curso, una vez. **Cambia las cifras de las
   Estadísticas de la 1.15.0 en la primera hora** y pierde la coincidencia con el programa externo (1 493 de 1 510); se aceptó
   (Imad, 21/12). Quien quiera conservar un valor lo fija a mano nada más desplegar.
4. Con Imad: quién es apoyo (la migración convierte los papeles de la 1.15.0: REPARACION y CRISTAL a Taller; APOYO, NO_CUENTA y POSVENTA a Apoyo) y a quién se da el rol RENDIMIENTO (casilla en Usuarios). «Otro» no se fija a
   mano: se mide como el resto (decisión de Imad, 17/12). Marcar el apoyo rehace el mes; conviene hacerlo nada más desplegar.

## 16. Fuera de alcance

- Incidencias por mala reparación, rotura y reincidencia (más adelante, con la calidad).
- Revisiones en NSYS (0,2) y la regla de la pantalla rota propia.
- Que los técnicos vean su propio progreso.
- Desplegable de acciones en el formulario (D7).
- Pasar el reparto automático de glass a puntos (D11).
- Las pestañas de Estadísticas base (Hoy/Ayer, Equipo, Productividad, Datos y método).
- Comisiones.
- Medios días que no viene y el motivo de la ausencia (Imad, 18/12: solo días enteros, sin motivo).
- Posventa (cuando el ERP tenga las revisiones).

## 17. Días que no viene

- **Quién:** ADMIN y RENDIMIENTO, en Gestión › Usuarios › ⏱ › «Días que no viene» (§12.3). Prototipo:
  `assets/2026-12-18-ausencias-prototipo.html`.
- **Qué:** días enteros, sin motivo (vacaciones, baja, no se presenta). Se marcan y quitan **día a día a mano** (Imad: rara vez pasan
  de 10 días seguidos) y se guardan con «Guardar»; «Descartar» deshace lo no guardado. Hacia delante y hacia atrás.
- **«Hoy no viene»:** marca hoy y lo guarda al momento. Desactivado, con el motivo, si hoy no trabaja según su horario, si ya está
  marcado o si ya registró una reparación hoy.
- **Bloqueados** (rayados, no se pueden marcar): festivos (`Calendario_festivo`), fines de semana y días sin horario según su horario
  de ese día (1.11.x).
- **Un día con reparaciones no se puede marcar:** «Ya ha registrado una reparación el 18/12 a las 9:15: ese día sí vino». El
  calendario enseña en cada día pasado con trabajo la hora de su primera línea.
- **Se quita sola:** si se registra desde el formulario una reparación, glass o pulido a su nombre en un día marcado, la marca de
  ese día se borra en la misma transacción y va al Log («ERP quitó que Técnico 5 no viene el 18/12: ha registrado una reparación a
  las 10:42»). **Editar** una reparación ya hecha no la quita.
- **Efectos ese día:**
  - Panel: abajo, «Ausente», sin barras (§12.1).
  - Reparto automático de glass (`PrediccionGlass`): no le da nada. Sigue siendo técnico de glass y se le puede asignar a mano.
  - Nivel: no es jornada, y lo editado ese día no entra en su nivel (§7). Si es un día pasado, rehace el mes (§4).
  - Lo que genera el taller: lo que tenga ese día cuenta igual.
- **Factor humano:** marcar y quitar se puede hacer cuando sea, tiene efecto en la siguiente actualización del panel y todo va al Log
  (`AUSENCIA`: quién, técnico, días marcados y quitados, agrupados en tramos). Lo que el reparto de glass ya dio a otros mientras
  estaba marcado se queda donde está.
- **Inactivos:** salen de todo como ahora; sus días marcados no importan.
