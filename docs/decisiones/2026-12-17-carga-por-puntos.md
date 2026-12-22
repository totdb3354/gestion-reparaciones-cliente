# Carga de técnicos por puntos: el 100 % de cada uno, un solo equipo con la escala de glass igualada y días que no viene

Fecha: 17/12/2026 (cambios del 18/12 y del 21/12) · Versión: la de la carga por puntos (número al salir) · Módulos:
[rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md), [usuarios-y-roles.md](../modulos/usuarios-y-roles.md),
[taller-asignaciones.md](../modulos/taller-asignaciones.md) · Spec:
[2026-12-17-carga-por-puntos-design.md](../superpowers/specs/2026-12-17-carga-por-puntos-design.md)

## Contexto

- El panel de carga medía **asignaciones**: cada una pesaba una fracción fija de la jornada (normal 1/20, chasis 1/8, glass
  1/17). Un teléfono con una batería pesaba lo mismo que uno con pantalla, batería y cámara.
- **El 100 % era el mismo para todos**: los topes se midieron como techo del taller, no como el ritmo de cada técnico. No había
  objetivo de mejora.
- Los puntos del ERP eran una tabla antigua que sumaba pieza a pieza, mientras el taller se medía desde hacía meses con otra,
  la **valoración v7** de un programa externo. Dos fuentes para lo mismo, y el endpoint de puntos no tenía control de acceso.
- Hay técnicos que hacen glass y reparación en la misma semana, y personas que reparan solo de vez en cuando.

## Decisión

| # | Decisión |
|---|---|
| D1 | La barra verde son los **puntos exactos** de las filas hechas hoy, con la v7 y sus reglas de combinación |
| D2 | La barra de arriba es una **estimación**: cada asignación abierta vale lo mayor entre la estimación de su tipo y lo ya hecho; al cerrarla, solo lo hecho. Nunca por debajo de la verde |
| D3 | El 100 % de cada técnico es **su propio nivel**: puntos por jornada de 8 h en sus últimos 6 meses, en horario laboral, escalado a sus horas de hoy |
| D4 | **Objetivo mensual** = nivel + 10 % de lo que le falta para la media del resto + 20 % de lo que le falta para el mejor. Sin tope. Se fija el día 1 |
| D5 | **Rol nuevo RENDIMIENTO**, que ve los puntos. Al principio incompatible con TECNICO; desde el 22/12 un técnico puede tenerlo también y ve los puntos; el ADMIN lo tiene; Logística solo ve porcentajes |
| D6 | **Dos tablas que se calculan solas** (puntos por fila y estimación por asignación). Lo puesto a mano manda hasta que se quita |
| D7 | Las «otras acciones» se interpretan **por su texto**, sin desplegable en el formulario |
| D8 | **El pulido cuenta** en la carga |
| D9 | **«Por cerrar»** sigue siendo una anotación y no afecta a los puntos |
| D10 | Todo se calcula en el **servidor**; los puntos solo salen hacia quien tiene RENDIMIENTO |
| D11 | El reparto automático de glass sigue con su cálculo; solo deja fuera a quien no viene ese día |
| D12 | **Un solo equipo**, con la escala de glass, marco y láser **igualada cada mes** con la de reparación |
| D13 | **Grupos Taller y Apoyo.** El apoyo es como las horas extra; solo el ADMIN lo cambia |
| D14 | **Días que no viene**: días enteros marcados a mano; ese día sale «Ausente», no recibe glass automática y no es jornada; una reparación registrada ese día desde el formulario quita la marca |

### Si el cálculo en puntos falla, los porcentajes de antes

El panel de carga es la herramienta con la que Logística reparte el trabajo cada pocos minutos. Si el cálculo en puntos falla
(una consulta, o el primer arranque sin niveles del mes ni mediana), el servidor responde con los porcentajes de antes, sin
puntos, y lo apunta en su log. Se prefiere una cifra menos fina a dejar a Logística sin panel. Lo contrario, devolver un
error, pararía el reparto por un fallo que no tiene que ver con él.

### Una tarea cada hora, no a horas fijas

El cálculo del día 1 (calibración, igualación, nivel y objetivo) y la estimación de la noche no van a una hora fija: una sola
tarea pasa **cada hora** (la primera, tres minutos después de arrancar) y hace lo que falte. Si el servidor está apagado o se
reinicia justo a la hora prevista, una tarea a hora fija se pierde hasta el mes siguiente; esta lo recupera en la siguiente
vuelta. Al desplegar deja la base inicial sola, sin pasos a mano. Cada paso va por separado: si uno falla, los demás siguen
y se reintenta en una hora. Lo mismo un recálculo del mes que falla fuera de la tarea (un día pasado que no vino, un cambio de
grupo, guardar la tabla de puntos): queda apuntado en memoria y lo rehace la siguiente vuelta.

### Un solo equipo con la escala de glass igualada, no grupos separados

La primera idea fue separar a los técnicos en grupos fijos (Reparación, Cristal) y compararlos dentro de cada uno. Se
descartó (18/12): **hay técnicos que hacen glass y reparación**, y un grupo fijo por persona compararía sus reparaciones con la
línea de glass o al revés. La causa de fondo era que glass, marco y láser no tienen la misma escala que las reparaciones (la
línea de glass trabaja en tandas y no se puede medir por tiempo). Se arregla en la escala, no en los grupos: el día 1 el ERP
mide lo que da un día de reparación (R) y uno de glass (G) y pone glass, marco y láser en v7 × R/G. Así un día completo vale lo
mismo en las dos líneas, da igual cómo reparta cada uno su día, y todos se comparan juntos.

- R y G se miden con la tabla vigente salvo glass, marco y láser, que van en v7 en los dos. En G es lo que hace que el factor
  no se acumule; en R lo dice el código y no el spec («la tabla recién calibrada»), pero en los días de reparación (10 % o
  menos de glass) casi no pesan y el resultado es el mismo cada vez.
- Siempre sobre la v7, nunca sobre el mes anterior, para que el factor no se acumule.
- Con menos de 30 días de cada tipo, se quedan los valores de antes.
- **Límite conocido:** se igualan **líneas, no personas**. Si toda la línea de glass fuera más lenta, la igualación lo
  escondería. Es lo que ya acepta la v7. Para vigilarlo, R y G de cada mes quedan guardados, salen en la vista y el script de
  comparación los enseña.

### El apoyo, como las horas extra

Quien repara de vez en cuando no trabaja jornadas comparables: su nivel saldría de pocos días y movería la media, el mejor y
la mediana del equipo. Por eso el apoyo se trata como las horas extra: **no cuenta en el rendimiento del equipo** (nivel,
media, mejor, mediana, objetivo) pero **sí en lo que genera el taller**, aparte. Su 100 % en el panel es la mediana del
taller. Se marca a mano y solo el ADMIN lo cambia, porque mueve el objetivo de los demás.

### Días que no viene

Un día de vacaciones o de baja no tiene trabajo y ya no contaba como jornada. Pero el panel lo enseñaba como un técnico libre
y la glass automática le repartía trabajo. Se decide:

- **No es jornada**, y lo que tenga ese día (solo puede venir de editar reparaciones) no entra en su nivel, aunque sí en lo
  que genera el taller.
- **Sale del reparto automático de glass** ese día; a mano se le puede asignar.
- **Se quita sola** si ese día registra trabajo desde el formulario: si ha trabajado, ha venido. Va en la misma transacción
  que el guardado y al Log. Solo la marca de hoy, porque lo que se registra desde el formulario es de ahora; editar no la
  quita.
- Un día con trabajo registrado no se puede marcar.
- **Queda fuera:** medios días (cuentan como jornada entera) y el motivo de la ausencia.

## Consecuencias

- La migración va **antes** que el servidor nuevo: el guardado del formulario escribe en `Ausencia`.
- Al desplegar, **no se pisa ningún valor de `Dificultad_puntos.PUNTOS`**: la migración solo añade (`INSERT IGNORE`) las claves
  v7 que falten. Lo que no coincide con la v7 ni con el último valor del ERP, en las claves que calcula el ERP, se marca
  `A_MANO`; el resto lo calcula el ERP. Las copias de antes van a las tablas `Tecnico_papel_antes` y `Dificultad_puntos_antes`,
  que usa la vuelta atrás (la vista previa de la migración solo lee).
- Esta versión y la de Estadísticas base hacen las mismas tres cosas: el motor v7, la tabla de puntos con tres decimales y el
  grupo del técnico. Al principio esta iba primero y aquella las reutilizaba. El 18/12 se cambió el orden y salió antes
  Estadísticas base (1.15.0, en producción el 21/12). Del código queda **un solo motor** y **un solo grupo**; las dos pantallas
  siguen separadas (permisos distintos) hasta que se junten. Las Estadísticas pasan también a un solo equipo, con la tabla
  igualada: [decisión del 21/12](2026-12-21-estadisticas-un-solo-equipo.md).
- **Conversión de papeles (21/12):** la migración se reescribió sobre la base de la 1.15.0. Sus cinco papeles pasan a
  `TALLER/APOYO`: `REPARACION` y `CRISTAL` → `TALLER`; `APOYO`, `NO_CUENTA` y `POSVENTA` → `APOYO`. Se guardan copias de antes
  y no se pisa ningún valor de `Dificultad_puntos`: lo que el admin cambió desde la 1.15.0 queda «a mano». La migración no es
  aditiva: fuera de horario, con corte de 40-60 s y vuelta atrás en `sql/vuelta-atras-carga-puntos.sql`.
- **La calibración del despliegue (aceptada por Imad el 21/12):** la tarea de cada hora calibra e iguala en la primera hora
  tras desplegar. Eso cambia todas las cifras de Estadísticas y rompe la coincidencia de la 1.15.0 con el programa externo
  (1 493 de 1 510). Se prefirió el arranque automático a fijar la base a mano. Imad fija lo que quiera conservar nada más
  desplegar, y el despliegue guarda los valores de antes y de después. **22/12: la calibración por tiempo se apaga** (medida
  con datos reales, salía mal); la primera hora solo iguala glass, marco y láser. Ver
  [2026-12-22-calibracion-por-tiempo-apagada.md](2026-12-22-calibracion-por-tiempo-apagada.md).
- Los porcentajes del panel cambian para todos (ahora salen de los puntos y del nivel de cada uno). La glass automática no
  cambia, salvo por los días que no viene.
- Un objetivo solo de puntos premia la rapidez: no se usa solo para premiar o penalizar hasta que el ERP tenga la calidad
  (incidencias, roturas).
