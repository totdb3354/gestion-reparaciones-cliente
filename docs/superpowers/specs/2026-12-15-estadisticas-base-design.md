# Estadísticas del taller, subproyecto 1: la base (Hoy/Ayer, Equipo, Productividad, Datos y método)

| | |
|---|---|
| **Fecha** | 15/12/2026 |
| **Estado** | **Hecho y probado en preproducción (19/12/2026).** La referencia viva es el módulo [`modulos/estadisticas.md`](../../modulos/estadisticas.md); la decisión de la foto, [`decisiones/2026-12-15-estadisticas-foto-en-memoria.md`](../../decisiones/2026-12-15-estadisticas-foto-en-memoria.md). Cambios después de este documento: el aspecto pasó a ser el del dashboard del programa externo (prototipo [assets/2026-12-19-estadisticas-aspecto-html-prototipo.html](assets/2026-12-19-estadisticas-aspecto-html-prototipo.html), 19/12) y en el móvil las pestañas se deslizan de lado en vez de ir en un desplegable; el día sin acabar no entra en el rendimiento del día ni en la calibración; quien está inactivo no se espera pero su historial cuenta |
| **Versión** | **1.15.0** (reservada en `Apuntes/versiones.md`; antes 1.12.0, 1.13.0 y 1.14.0, renumerada). Va **después de la 1.10.0** (horario por técnico), de la que depende |
| **Ramas** | `docs_estadisticas_base` (raíz). Las de código las crea el plan |
| **Prototipo** | [assets/2026-12-15-estadisticas-base-prototipo.html](assets/2026-12-15-estadisticas-base-prototipo.html), comprobado con Playwright a 1280 y 390 px (sin errores ni desplazamiento lateral). Pendiente de aprobación |
| **Referencia** | El programa externo «Calidad del taller» v10 (24-nov-2026). Copia sin datos en `Apuntes/calidad-taller-programa-v10/`. Análisis y cifras en `Apuntes/calidad-taller-migracion-analisis.md` |

**En el móvil:**
- todo se lee a 390 px sin desplazar la página de lado;
- las pestañas pasan a un desplegable;
- las tarjetas van una debajo de otra;
- las tablas anchas se desplazan dentro de su marco;
- los gráficos ocupan todo el ancho.

La vista de escritorio de las pantallas que ya existen no cambia, salvo la columna nueva de Gestión › Usuarios.

## 1. Por qué

Las estadísticas de verdad del taller no están en el ERP:
- Las calcula un programa externo en Python que corre en un PC del taller. Cada noche se baja el historial del ERP por la API con un usuario administrador, lo junta con las exportaciones de NSYS y publica en la unidad compartida un HTML cifrado con una sola contraseña.
- Es mucho más completo que lo que tiene el ERP: puntos medidos con tiempos reales (valoración v7), reglas para juntar tareas en un mismo teléfono, jornada ponderada de 8 h, horas extra, grupos de comparación, objetivos, rotura, reincidencia, revisiones de entrada y proveedores.

Lo que tiene el ERP:
- En la web, Estadísticas es un sitio reservado (`PendienteDeMigrar`).
- El cálculo de puntos (`PuntosCalculo`, `/api/reparaciones/estadisticas/puntos`) usa una tabla de valores antigua y suma pieza a pieza.
- Ese endpoint **no comprueba el rol**: cualquier usuario recibe las filas de todos los técnicos.
- Solo lo usa el cliente JavaFX, que está retirado.

Objetivo: llevar al ERP todo lo que hace el programa externo, **lo más parecido posible a él**, aprovechando lo que el ERP tiene y el script no:
- datos al momento;
- usuarios y permisos comprobados en el servidor;
- datos recogidos ordenados desde el origen;
- una sola fuente.

## 2. El programa completo, por subproyectos

Este documento es el **subproyecto 1**. Los demás tendrán su propio spec, plan y versión.

| # | Subproyecto | Pestañas o efecto |
|---|---|---|
| **1** | **Base**: datos maestros, valoración v7, jornadas, horas extra, foto en memoria | **Hoy/Ayer, Equipo, Productividad, Datos y método** (sin rotura) |
| 2 | Captura en el taller: motivo del cambio de pantalla, «rota en glass», estado «pendiente de pantalla», «otro» elegido de una lista | Datos limpios para el 3 |
| 3 | Calidad: atribución de pantallas rotas y reincidencia; regla «pantalla rota por uno mismo = 0» | **Calidad**; rotura en Equipo y Hoy/Ayer |
| 4 | Revisiones NSYS (export History) dentro del ERP; revisiones de los técnicos en sus puntos | **Lo que llega** |
| 5 | Proveedores (`Nsys_evento` para el «listo»; incidencias del espejo de la 1.6.0 de incidencias en vez de la hoja de Google) | **Proveedores** |
| 6 | Ficha del técnico, con permisos en el servidor y registro de accesos. Antes, consulta laboral y de protección de datos | **Ficha** |
| 7 | Apagar el programa externo, su tarea programada y los Apps Script | Una sola fuente |

## 3. Decisiones

| # | Decisión |
|---|---|
| D1 | **Lo más parecido posible al programa externo.** Sus reglas (`calidad/cargar.py`, `calidad/modelo.py`, `calidad/indicadores.py`, `config/config.yaml`) y su dashboard (`herramienta/plantilla.html`) son la especificación. Cualquier diferencia está listada en §11 |
| D2 | **Solo datos del ERP**, desde el **11/06/2026** (primer cierre en el ERP). No se importa la hoja de Salidas anterior; se verá más adelante |
| D3 | **Solo ADMIN** ve las cuatro pestañas, comprobado en el servidor. TECNICO y LOGISTICA reciben 403 |
| D4 | **Papel en estadísticas** por técnico: REPARACION / CRISTAL / POSVENTA / APOYO / NO_CUENTA. Sustituye a `ES_ESTADISTICA`. Sin historial: un cambio vale también para lo ya calculado |
| D5 | **Valoración v7 entera y editable por ADMIN**: valores y parámetros de combinación. Cada cambio queda en el Log y recalcula todo el histórico |
| D6 | **Cálculo al pedirlo, en memoria, con caché** (opción A). Sin tablas de resultados |
| D7 | La jornada y las horas extra usan el **horario de cada técnico** (`Horario_Periodo`, 1.10.0). Es la única diferencia con el script en este tema, decidida con la 1.10.0 |
| D8 | Los festivos salen de **`Calendario_festivo`**, la tabla que ya usa Pedidos |
| D9 | Se retiran `/api/reparaciones/estadisticas/puntos`, `PuntosCalculo` y los endpoints de excluir/incluir de estadísticas |
| D10 | El programa externo **sigue funcionando** hasta el subproyecto 7, como referencia de las cifras |

## 4. Alcance del subproyecto 1

### 4.1 Periodos

Como el programa externo (`indicadores.periodos`):

| Tipo | Definición |
|---|---|
| Día | Los 10 últimos días con trabajo (`dias_recientes`), más **hoy en vivo** |
| Últimos 7 días | Los 7 días naturales que acaban hoy |
| Semana | De lunes a domingo (ISO). La semana en curso llega hasta hoy y sale «(en curso)» |
| Bloque de 2 semanas | La semana en curso y la anterior, y hacia atrás de dos en dos |
| Mes | Mes natural; el mes en curso, hasta hoy |
| 6 meses | Las últimas 26 semanas, con la en curso |

«Últimos 7 días» y «6 meses» acaban siempre hoy: no llevan el aviso «está en curso».

Hacia atrás no se pasa del 11/06/2026. Un periodo que empieza antes sale marcado «incompleto: el ERP empieza el 11/06/2026».

### 4.2 Pestaña Hoy/Ayer

Es el módulo «Ayer» del programa externo, más «Hoy» en vivo:
1. **Título** con el día y cuánto hace («hoy», «ayer», «hace 3 días»). Si después del último día con trabajo hubo festivos o días laborables sin trabajo, se dice.
2. **Avisos:** los controles en REVISAR (§5.10).
3. **Dos tarjetas** (la de pantallas rotas llega con el subproyecto 3):
   - **teléfonos reparados**: en total, y debajo cuántos en horario normal y cuántos en horas extra;
   - **puntos por jornada**: solo horario normal, con las horas extra aparte y la dificultad.

   Las dos se comparan con la media del **mismo día de la semana de las 8 semanas anteriores** (`semanas_dia_tipo`), sin contar festivos, y dicen con cuántos días se compara.
   - Un sábado o un domingo solo tiene horas extra: sus tarjetas son los teléfonos en horas extra y los puntos por hora extra, frente a los mismos días anteriores en que hubo horas extra.
   - **Hoy** se compara con los mismos días de la semana **contando solo hasta la misma hora** («los 7 martes anteriores hasta las 12:40»). Un día a medias no se compara con días enteros.
   - Las jornadas de hoy son la parte de la jornada que ya ha pasado (`Jornadas.fraccionHasta`), no la jornada entera.
4. **Quién hizo qué:**
   - por técnico: teléfonos (y entre paréntesis los de horas extra), puntos de horario normal (y entre paréntesis los de horas extra), puntos por jornada, su media en los mismos días de la semana y sus horas extra;
   - el apoyo al final, sin comparar;
   - debajo, quién no tiene trabajo ese día (técnicos con papel REPARACION, CRISTAL o POSVENTA cuyo horario trabaja ese día).

### 4.3 Pestaña Equipo

1. **Tarjetas del taller** (rotura y repite pieza llegan con el subproyecto 3):
   - teléfonos reparados en total, con horario normal, horas extra y apoyo debajo;
   - puntos por jornada en horario normal, frente al periodo anterior y a 6 meses.
2. **Lo más destacable**, solo las reglas de ritmo (§5.9).
3. **Una tabla por grupo:** «Línea de cristal» y «Reparación», que incluye la posventa. Cada técnico con:
   - teléfonos (horas extra entre paréntesis);
   - puntos por jornada con su **objetivo** debajo;
   - tendencia de 8 semanas;
   - si cumple el objetivo.

   Cada grupo termina en «Todo el grupo». El apoyo va al final, sin comparar.
4. **Evolución por técnico**, plegada: puntos por jornada por 8 semanas, 6 bloques o 7 meses.

**Colores:**
- **verde** si cumple su objetivo;
- **rojo** si sus puntos por jornada del periodo están un 15 % o más por debajo de sus 6 meses;
- sin color entre los dos;
- la posventa y el apoyo, sin color.

### 4.4 Pestaña Productividad

1. **Tarjetas:** teléfonos por jornada, puntos por jornada, puntos por teléfono (dificultad) y horas extra.
2. **Por técnico:** teléfonos, jornadas, teléfonos y puntos por jornada, puntos por teléfono, y sus puntos por jornada de 6 meses.
3. **De dónde salen los puntos de cada técnico:** barras apiladas por tipo de trabajo, con la media de cada grupo. La suma de los tramos es igual a los puntos por jornada. Tipos: chasis, batería, cristal, pantalla, otras piezas, tareas con comentario, pulido, abrir y cerrar (el láser se ve a 0 si vale 0).
4. **Horas extra por técnico:** horas, teléfonos, puntos, puntos por hora extra y por hora normal.
5. **Rendimiento a lo largo del día** (§5.8).
6. **Evolución del ritmo:** puntos y teléfonos por jornada, con la dificultad.

### 4.5 Pestaña Datos y método

1. **De dónde salen los datos:**
   - «ERP, desde el 11/06/2026, calculado a las HH:MM»;
   - días de lunes a viernes sin trabajo que no son festivo.
2. **Controles** (§5.10): primero los REVISAR, luego los OK.
3. **Objetivos de cada técnico:** sus 6 meses, la media del resto de su grupo y el objetivo («mantener» si ya está igual o mejor).
4. **Valores de puntos y de combinación**, editables (§7.2). Sustituye al ⚙ Valores del JavaFX.
5. **Calibración de los puntos** (§5.7).
5b. **Cómo anota cada técnico** (`anotacion`, 6 meses, grupo de reparación, solo trabajos R):
   - piezas por teléfono y día;
   - % de teléfonos-día con alguna tarea en un «otro» con texto;
   - % con lavado de cámara, y lavados frente a los esperados por sus modelos (la tasa de lavado de cada modelo en el taller);
   - abrir y cerrar por cada 100 reparaciones;
   - % de «otro» sin comentario.

   En rojo, 1,5 veces la media del grupo o más. Separa las diferencias de trabajo de las diferencias de anotación. La columna «tareas escritas en la columna de pieza» del script no existe en el ERP, porque las piezas son códigos.
6. **Festivos:** los del periodo mostrado y los próximos, para comprobarlos. Se mantienen donde ya se mantienen para Pedidos.
7. **Glosario:** los textos del programa externo, con lo que aún no existe quitado.

### 4.6 Gestión › Usuarios

Columna y desplegable **«Papel en estadísticas»** en cada usuario con rol TECNICO. Sustituye a la casilla de excluir de estadísticas. El cambio queda en el Log (`PAPEL_ESTADISTICA`, con el antes y el después).

## 5. Reglas

Todas siguen el programa externo salvo lo que se dice. Entre paréntesis, la función de referencia.

### 5.1 Datos de partida

- Trabajos `Reparacion` con `FECHA_FIN` no nulo desde el 11/06/2026, de los tipos **R** (reparación), **G** (glass) y **P** (pulido).
- Para R y G, sus filas de `Reparacion_componente` con `ES_SOLICITUD = 0`, con `Componente.TIPO` y `OBSERVACIONES`.
- Cada fila de pieza es un **evento**: fecha y hora del cierre en hora de Madrid, IMEI, técnico, tarea y puntos.
- **IMEI válido:** 14 o 15 dígitos. Los demás se descartan y salen en los controles (`limpiar_eventos`).

### 5.2 De pieza a tarea (`_tarea_pieza`, `_categoria_otro`, `leer_taller`)

| Prefijo de `TIPO` (en minúsculas) | Tarea |
|---|---|
| `otro…` | Lo dice el texto (abajo) |
| `bat` | Batería |
| `cha` | Chasis |
| `lcd` (también los acabados en `ic`) | Pantalla |
| `cam`, `flexcam` | Cámara |
| `face` | Face ID |
| `carg` | Puerto de carga |
| `dg` | Digitalizador |
| `tapa` | Tapa trasera |
| `mc` (en G) | Cristal (marco) |
| `g` seguido de `i` o `ix` (en G) | Cristal (glass) |
| Trabajo P | Pulido |
| Cualquier otro | Otro |

**El texto de un «otro»** (las observaciones, sin tildes y en minúsculas). La primera regla que encaja decide:
- vacío → «sin comentario»;
- «abrir» y «cerrar» → abrir+cerrar;
- «abrir» → abrir; «cerrar» → cerrar;
- «laser» → láser;
- «lav» o «limp» → lavado/limpieza;
- «alt» → altavoz;
- «boton» → botonera;
- «puerto» o «carga» → puerto de carga (otro);
- «tapa» → tapa trasera;
- «calib» → calibrar batería;
- «lente» → lente de cámara;
- «flex» → flex;
- «sensor» o «prox» → sensor;
- «mic» → micrófono;
- «pulir» → pulir;
- si no, «otro: <texto>».

La regla del script de partir el texto con «+» entre varias piezas «otro» de una misma fila no hace falta: en el ERP cada pieza es una fila con su propia observación.

**Un «otro» que solo anota una pantalla rota** (el texto habla de «pantalla» o «lcd» y dice «rota», «he roto» o «rota por mí», y no encaja en ninguna tarea) **no es trabajo**: no puntúa ni cuenta como teléfono (`anotacion_rotura`). Las anotaciones se guardan en la foto para el subproyecto 3.

**«Otro» en un trabajo G** (`laser_en_refurbish`):
- si el texto da láser, abrir, cerrar o abrir+cerrar, es esa tarea;
- si no, es «otro refurbish»: 0 puntos, pero el teléfono cuenta como trabajado.

**«Pulir» en un R:** vale como pulido, salvo que ese teléfono tenga un P ese mismo día; entonces no se cuenta.

**Duplicados:** la misma batería, chasis, pantalla o cristal, en el mismo teléfono, del mismo técnico y el mismo día, cuenta una vez.

**Trabajos cerrados sin ninguna pieza:** no generan eventos (0 puntos y no cuentan como teléfono). Salen en los controles.

### 5.3 Reparaciones (`reparaciones`)

- **Reparación de un técnico:** todo lo que hace a un IMEI con un hueco de `union_dias` = 3 días como máximo entre un día y el siguiente.
- **Reparación del teléfono:** igual, pero sin mirar el técnico. Es la que cuenta como «teléfono» para el taller y los grupos.

### 5.4 Puntos (`puntos_y_jornadas`, `combinar_tareas`)

Valores (claves de `Dificultad_puntos`, §7.1):

| Tarea | Puntos |
|---|---|
| batería | 1 |
| chasis | 3 |
| pantalla | 1,5 |
| glass | 0,625 |
| marco | 0,625 |
| puerto de carga | 1,5 |
| cámara | 0,7 |
| Face ID | 1 |
| digitalizador | 1 |
| tapa trasera | 1 |
| otro | 0,75 |
| pulido | 0,75 |
| láser | 0,25 |
| abrir / cerrar | 0,375 cada uno |
| revisión | 0,2 (sin uso hasta el subproyecto 4) |

En orden:
1. **Sin puntos de entrada:** abrir, cerrar, abrir+cerrar y otro refurbish. Abrir y cerrar se pagan en el paso 2.
2. **Abrir y cerrar:**
   - valen 0,375 cada uno (abrir+cerrar, 0,75) **solo si en esa reparación del técnico no hay ningún otro evento con puntos ni ninguna pantalla**; el láser no cuenta como otro trabajo;
   - máximo de 0,75 por reparación.
3. **Combinación, por reparación del técnico:**
   - **Principales:** chasis, batería, pantalla, puerto de carga, cámara, Face ID, digitalizador y tapa trasera.
   - Si hay varias principales con puntos, la de más valor cuenta entera y las demás × `comb_segunda` (0,5). La batería o la tapa trasera con un chasis valen `comb_bateria_chasis` (0,25).
   - Los «otro» con puntos (las tareas que no son principales, ni abrir/cerrar, pulido, cristal, láser, otro refurbish, «sin comentario» ni anotaciones) suman como máximo `comb_tope_otro` (1,5); si pasan, se reducen en proporción.
   - El total de la reparación no pasa de `comb_tope_telefono` (4); si pasa, todas las líneas se reducen en proporción.
   - Se ajusta línea a línea, para que el desglose por tipo cuadre con el total.
4. La regla «pantalla que pone el mismo técnico al que se le carga la rotura = 0» **no se aplica** hasta el subproyecto 3.

### 5.5 Jornada y horas extra (`es_extra`, `horas_del_dia`, `estimar_horas_extra`)

El horario de un técnico en un día sale de `Periodos.en(fecha)` (1.10.0). Sin periodo, el del taller.

- **Hora extra:**
  - un cierre en sábado o domingo, en un festivo de `Calendario_festivo` o en un día que su horario no trabaja;
  - o **después de su salida + 15 min**.

  Un cierre antes de la entrada es horario normal, como en el script. Ejemplo: con un horario de 8:30 a 14:30, un cierre a las 16:00 es hora extra y uno a las 8:10 es normal.
- **Jornadas de un técnico en un día** = horas de su horario ese día ÷ 8 (`Horario.horasDe`: salida − entrada, menos 30 min si pasa de 6 h).
  - Solo cuentan los días con algún cierre en horario normal.
  - Ejemplos: lunes del taller, 1,125; viernes, 0,75; un día reducido de 6 h, 0,75.
- **Horas extra estimadas** por técnico y día:
  - entre semana, desde su salida hasta su último cierre en horas extra;
  - en fin de semana, festivo o día que no trabaja, desde las 8:30 (o su primer cierre, si es antes) hasta el último;
  - como mínimo 0,25 h.
- **La calidad cuenta todo el trabajo**, pero el ritmo (teléfonos, puntos y jornadas «por jornada») solo el de horario normal.

### 5.6 Indicadores (`kpi`)

Por **ámbito** (cada técnico, cada grupo como si fuera un técnico, el taller y el apoyo) y por **periodo**:

| Indicador | Definición |
|---|---|
| teléfonos | Reparaciones distintas con algún evento en horario normal (taller y grupos: reparaciones del teléfono) |
| teléfonos solo en extra | Reparaciones con eventos solo en horas extra |
| teléfonos en total | teléfonos + teléfonos solo en extra |
| jornadas | Suma de las jornadas (§5.5). El apoyo no suma jornadas |
| puntos | Puntos en horario normal (§5.4) |
| teléfonos por jornada | teléfonos / jornadas |
| puntos por teléfono | puntos / teléfonos (dificultad) |
| puntos por jornada | puntos / jornadas |
| horas extra, puntos en extra, teléfonos en extra | §5.5 |
| días trabajados | Días con trabajo en horario normal. En el taller, los días laborables con trabajo |

- Los **grupos** (Línea de cristal = CRISTAL; Reparación = REPARACION + POSVENTA) se calculan sobre su total. La **posventa** no entra en las medias de ritmo del grupo.
- **Mínimo de volumen** para dar una cifra de ritmo y para colores (`referencias.volumen_minimo_mejor`), en jornadas: día 0,5 · últimos 7 días 2 · semana 2 · 2 semanas 4 · mes 8 · 6 meses 20. Por debajo se ve un guion, nunca 0.
- **Festivos:** un periodo con festivo, o en curso, lleva aviso. Teléfonos y puntos se comparan también **por día laborable** si el número de días laborables no coincide con el del periodo anterior.

### 5.7 Calibración (`calibracion_puntos`)

Últimas 13 semanas, horario normal, solo trabajos R:
- **Minutos entre teléfonos:** por técnico y día, cada teléfono con su primer cierre y su combinación de tareas (Batería, Chasis, Pantalla, otro, solo abrir, Pulido, Batería+Pantalla, Batería+Chasis, Batería+otro, Tapa trasera, Batería+Tapa trasera).
- Fuera:
  - los técnicos con más del 40 % de sus teléfonos a 2 min o menos del anterior (anotan en tanda);
  - los huecos de más de 90 min;
  - las medianas por técnico con menos de 8 casos o por debajo de 8 min.
- **Medido** = mediana de las medianas por técnico (con 2 técnicos como mínimo).
- **Estándar** = puntos × 15 min.
- **Desviación** = medido / estándar − 1. En rojo si pasa del 20 %.
- **Cristal:** cristales por día de 8 h de la Línea de cristal, frente a la referencia de 12.
- La revisión llega con el subproyecto 4.

### 5.8 Rendimiento a lo largo del día (`ritmo_del_dia`)

Últimas 8 semanas, de lunes a jueves, horario normal:
- **Puntos por media hora:** los puntos de cada teléfono (o de cada tanda cerrada en el mismo minuto) se reparten por el tiempo desde el cierre anterior del técnico. El primero del día cuenta desde su entrada.
- **Presencia:** su horario del día menos la comida.
- **Comida:** el hueco más largo entre cierres de 12:30 a 16:30, si dura 30 min o más; se toman 30 min centrados en él. Si no hay hueco, de 14:00 a 14:30.
- **Solo jornadas completas:** primer cierre antes de las 10:00 y alguno en la última hora y cuarto de su horario.
- **Resultados:**
  - mañana (hasta las 14:00), mediodía (14:00-15:00) y tarde (desde las 15:00), y «tarde frente a mañana», por técnico y para el taller, también mes a mes;
  - la última hora de los lunes y martes (puntos por hora de 17:00 a 18:00 y de 17:30 a 18:00, hora mediana del último cierre, % de días sin cierres desde las 17:00 y las 17:30).
- **Con horario propio:** las franjas se cortan en su entrada y su salida. Quien sale antes de las 15:00 no tiene «tarde» ni «tarde frente a mañana» (guion y «sin tarde»), y no entra en la tarde del taller.
- **No fiable**, en gris con el motivo: más del 60 % de sus teléfonos cerrados en el mismo minuto que el anterior, o menos de 8 jornadas completas. El taller suma solo a los fiables.

### 5.9 Referencias, objetivos y «lo más destacable» (`referencias`, `objetivos`)

- **Media del grupo:** el grupo calculado como un solo técnico, en el mismo periodo.
- **Objetivo de puntos por jornada** (regla «mitad», sobre 6 meses):
  - si el técnico está por debajo de la media del **resto** de su grupo (sin él y sin la posventa), su objetivo es la mitad del camino entre su nivel y esa media;
  - si está igual o mejor, «mantener» su nivel.
  - Sin objetivo: posventa, apoyo, y quien tiene menos de 20 jornadas en 6 meses.
- **Lo más destacable** (Equipo, hasta 7 frases, primero lo más grave):
  - ritmo un 15 % o más por debajo de sus 6 meses, con 3 jornadas o más en el periodo;
  - ritmo un 15 % o más por encima de sus 6 meses (mejora).

  Ni la posventa ni el apoyo. Las frases de rotura y repite pieza llegan con el subproyecto 3.

### 5.10 Controles (`controles.ejecutar`, `controles.calendario`)

Los que ya tiene el programa externo y tienen sentido con datos del ERP. «Última semana» son los 7 días que acaban hoy.

| Control | REVISAR cuando | Detalle |
|---|---|---|
| Piezas sin IMEI válido (pantalla, batería, chasis) | 2 % o más | Hasta 10 IMEI |
| Líneas duplicadas quitadas | Nunca (informativo) | Número |
| Técnicos con muchos menos días de lo normal en la última semana | Algún técnico (con papel distinto de APOYO y NO_CUENTA) con una mediana de 3 días por semana o más en las 8 semanas anteriores que en la última tiene la mitad o menos | «nombre: N días (lo normal, M). ¿Vacaciones, baja o trabajo sin cerrar? Sus cifras de la semana no son comparables» |
| «Otro» sin comentario en la última semana | 5 o más | Los técnicos con más |
| «Otro» en glass que no es láser, abrir ni cerrar, en la última semana | Nunca (informativo) | Número |
| Teléfonos abiertos sin ningún movimiento posterior (15 a 180 días) | 10 o más | IMEI y días (último trabajo = solo abrir, láser u otro refurbish) |
| Apoyo con trabajo en las últimas 2 semanas | Nunca (informativo) | Teléfonos por persona |
| Técnicos con NO_CUENTA que cierran trabajos en las últimas 2 semanas | Alguno | Nombre y líneas. Sustituye a «técnicos del ERP que no salen en el informe» |
| Trabajos cerrados sin piezas en la última semana | Nunca (informativo) | Número. Nuevo: en la hoja no existía |
| Días laborables sin trabajo que no son festivo (8 semanas) | Alguno | Las fechas |
| Trabajo en festivo | Nunca (informativo, como en el programa externo: allí solo avisaba de un festivo «por confirmar», y en el ERP no los hay) | Fecha, teléfonos y técnicos. «En un festivo, todo cuenta como horas extra» |
| Festivos del año siguiente | Nunca (informativo, desde octubre) | Cuántos hay en `Calendario_festivo`; si no hay, de dónde sacarlos |

**Al estar todo en el ERP** se quitan: «nombres de técnico desconocidos» (hay IDs), «líneas con fecha posterior al corte» (los cierres son del servidor) y «festivos por confirmar» (D8). Los de revisiones y pantallas llegan con los subproyectos 3 y 4.

## 6. Arquitectura

```mermaid
flowchart LR
  subgraph BD[(MariaDB)]
    R[Reparacion + Reparacion_componente + Componente]
    T[Tecnico.PAPEL_ESTADISTICA]
    H[Horario_Periodo / Horario_Dia · 1.10.0]
    F[Calendario_festivo]
    V[Dificultad_puntos]
  end
  BD --> DAO[EstadisticasDAO]
  DAO --> S[EstadisticasService<br/>foto en memoria<br/>5 min o al cambiar algo]
  S --> L[Lógica pura:<br/>Tareas · Reparaciones · Puntos · Jornadas<br/>Periodos · Indicadores · Referencias<br/>RitmoDelDia · Calibracion · Controles]
  S --> API[/api/estadisticas/*<br/>solo ADMIN/]
  API --> WEB[Web: /estadisticas<br/>Hoy/Ayer · Equipo · Productividad · Datos y método]
```

### 6.1 Servidor (paquete `estadisticas`)

- **`EstadisticasDAO`:**
  - una consulta de los eventos (§5.1), por el índice de `FECHA_FIN`;
  - técnicos con su papel; festivos; valores de `Dificultad_puntos`;
  - los horarios de todos los técnicos (`HorarioDAO.periodos`).
- **Lógica pura** (sin Spring, un fichero por regla y su prueba): `Tareas`, `Reparaciones`, `Puntos`, `Jornadas`, `Periodos`, `Indicadores`, `Referencias`, `RitmoDelDia`, `Calibracion` y `Controles`.
- **`EstadisticasService`:**
  - calcula una **foto** inmutable con todo lo de §5 para todos los periodos;
  - la guarda en memoria con la hora del cálculo;
  - la rehace si tiene más de 5 minutos, o al momento si cambia un valor de puntos, el papel de un técnico, un festivo, un horario o los técnicos (alta, roles, activar, desactivar, eliminar). Cada controlador que los cambia avisa a `EstadisticasService.invalidar()` **después de confirmar la escritura** (fuera de la transacción), para que la foto nueva no lea lo de antes;
  - si rehacerla falla, la foto sigue marcada como caducada y la siguiente petición lo vuelve a intentar;
  - si llegan dos peticiones a la vez, se calcula una sola vez.
- **Endpoints**, todos `@PreAuthorize("hasRole('ADMIN')")`, con gzip:

| GET | Devuelve |
|---|---|
| `/api/estadisticas/periodos` | Periodos disponibles por tipo, con «con festivo», «en curso» e «incompleto» |
| `/api/estadisticas/dia?fecha=` | Pestaña Hoy/Ayer (sin `fecha`: hoy) |
| `/api/estadisticas/equipo?periodo=` | Pestaña Equipo |
| `/api/estadisticas/productividad?periodo=` | Pestaña Productividad |
| `/api/estadisticas/metodo` | Pestaña Datos y método |

  Cada respuesta lleva `calculadoA` (la hora de la foto).
- **Contrato:** los esquemas se llaman `EstPeriodos`, `EstPeriodo`, `EstDia`, `EstEquipo`, `EstProductividad`, `EstMetodo`, `EstGrupo`, `EstFilaTecnico`, `EstObjetivo`, `EstSerie`, `KpiEstadisticas`… (`@Schema(name)`). springdoc pone `nullable` en el esquema y no en el campo, así que `EstadisticasOpenApiConfig` lo quita de los esquemas y marca solo los campos de `Vistas.REFERENCIAS_NULABLES` (`referencia` y `objetivo` del técnico, `anterior` y `tallerAnterior`, `objetivo` de Datos y método); si la lista nombra algo que no existe, el servidor no arranca. Los huecos de las series (`EstSerie.valores`) son `null`, nunca 0.
- **Valores:** `GET/PUT /api/valores-dificultad` (ya existe, ADMIN) acepta las claves nuevas, valida de 0 a 99,99, compara y guarda a **tres decimales** (HALF_UP; menos de 0,001 de diferencia es «sin cambio»), escribe todo o nada, deja el antes y el después en `Log_Actividad` e invalida la foto. La web redondea igual antes de enviar.
- **Papel:** `PUT /api/usuarios/{idUsu}/papel-estadistica` (ADMIN, en el `UsuariosController` de Gestión › Usuarios, que trabaja por `idUsu`), con Log, e invalida la foto. Sustituye a `/api/usuarios/tecnicos/{idTec}/excluir-estadisticas` e `/incluir-estadisticas`. `UsuarioVista.esEstadistica` pasa a `papelEstadistica`, que es `null` si la persona no tiene el rol Técnico (el PUT da 422 en ese caso).

### 6.2 Rendimiento

- Hoy hay unas 28.000 filas de trabajos, con unas 5.000 más al mes.
- **Criterio:** con dos años de datos simulados (unas 150.000 reparaciones), la foto se calcula en **menos de 3 s** y cada petición, con la foto ya hecha, en **menos de 300 ms** (límite de 15 s por petición).
- Medido (16/12/2026, PC de desarrollo): foto y memorias en frío 1,9-2,4 s; en caliente ~0,7 s. Para llegar, la foto indexa los eventos por técnico y día, y al abrir Método o Productividad sus piezas se calculan a la vez en un ejecutor propio pequeño. En una VM de 1-2 núcleos la primera carga puede acercarse a los 3 s: se mide en preproducción.
- Si un día no se cumple, se pasa a guardar una tabla de hechos cada noche (opción C), sin cambiar la API.

## 7. Base de datos (`sql/migracion-estadisticas-base.sql`, aditiva)

Vista previa, migración y comprobación, como las demás migraciones.

### 7.1 `Dificultad_puntos`

- Se actualizan a la v7: chasis 3, pantalla 1,5, glass 0,625, marco 0,625, otro 0,75, pulido 0,75, abrir 0,375 y cerrar 0,375. Batería, cámara y tapa siguen igual.
- Claves nuevas: `laser` 0,25, `revision` 0,2, `puerto_carga` 1,5, `face_id` 1, `digitalizador` 1, `comb_segunda` 0,5, `comb_bateria_chasis` 0,25, `comb_tope_otro` 1,5, `comb_tope_telefono` 4 y `union_dias` 3.
- **`PUNTOS` pasa de `DECIMAL(4,2)` a `DECIMAL(5,3)`**: con dos decimales, 0,625 y 0,375 se guardarían como 0,63 y 0,38. La pantalla de valores y el Log admiten tres decimales.
- La vista previa enseña los valores actuales de producción, que pueden ser distintos de la semilla: quedan en el Log de la migración para volver atrás.

### 7.2 `Tecnico.PAPEL_ESTADISTICA`

- `ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION'`.
- Relleno inicial: `ES_ESTADISTICA = 0` → NO_CUENTA; si no, `ES_GLASS = 1` → CRISTAL; si no, REPARACION.
- Posventa y apoyo se ponen a mano en Gestión › Usuarios después de desplegar (la lista está en el análisis de Apuntes).
- `ES_ESTADISTICA` se queda sin uso, para poder volver atrás. Se borra en una versión posterior.

### 7.3 `Calendario_festivo`

Se añaden los festivos de Madrid capital desde el 11/06/2026 que faltan:

| Fecha | Festivo |
|---|---|
| 2026-08-15 | Asunción (sábado: no cambia nada, pero queda registrado) |
| 2026-10-12 | Fiesta Nacional |
| 2026-11-02 | Todos los Santos, trasladado |
| 2026-11-09 | La Almudena |

El **07/12/2026** ya está en la tabla (traslado de la Constitución, Comunidad de Madrid) y **se queda** (decisión de Imad, 15/12). Lo que el taller trabajó ese día cuenta como horas extra. La vista previa comprueba qué hay ya de 2026.

### 7.4 Vuelta atrás

- Restaurar los valores de `Dificultad_puntos` guardados en la vista previa.
- `PAPEL_ESTADISTICA` y los festivos nuevos no molestan a la versión anterior.

## 8. Lo que se retira

- `GET /api/reparaciones/estadisticas/puntos`, `ReparacionDAO.getEstadisticasPuntos`, `PuntosCalculo` y `PuntoEstadisticaPuntos`, con sus pruebas.
- `PATCH …/excluir-estadisticas` e `…/incluir-estadisticas`.
- `Jornada.enJornada` y sus márgenes: no los usaba nadie más, se borran.
- `Tecnico.esEstadistica` sale del modelo y de `GET /api/tecnicos`. La columna `ES_ESTADISTICA` se queda en la tabla, sin uso, para poder volver atrás.

## 9. Web

### 9.1 Módulo `src/modules/estadisticas`

- Rutas `/estadisticas/dia`, `/estadisticas/equipo`, `/estadisticas/productividad` y `/estadisticas/metodo`. `/estadisticas` abre `dia`.
- El periodo elegido (`?periodo=`) y el día (`?fecha=`) van en la dirección y se conservan al cambiar de pestaña.
- El menú «Estadísticas › Rendimiento» solo sale con rol ADMIN. Las rutas lo comprueban también: sin ADMIN, el aviso genérico «No tienes permisos para realizar esta acción.» y vuelta a Reparaciones, como el resto de módulos.
- Datos con `@tanstack/react-query` y `openapi-fetch` (tipos de `schema.d.ts`) y gráficos con `recharts`. Las tablas son `table` del módulo (`piezas.tsx`) y no `DataTable`, porque llevan filas de grupo y de total.
- Cada pestaña enseña su propio error con «Reintentar» (sus consultas no abren el aviso general) y «Cargando…» solo si cambia el periodo o el día: al cambiar la agrupación de la evolución, el resto de la pestaña se queda.

### 9.2 Lo más parecido al programa externo

- Mismas tarjetas, tablas, frases, glosario y reglas de color que `herramienta/plantilla.html`, con los componentes y estilos del ERP.
- Pulsar un técnico lo resalta en Equipo (la ficha llega con el subproyecto 6).
- Pulsar un IMEI abre su historial en el ERP.

### 9.3 Estados

| Estado | Qué se ve |
|---|---|
| Cargando | La capa de carga del ERP |
| Error | Qué falla y «reintentar» |
| Técnico sin trabajo en el periodo | Aviso; sus 6 meses siguen visibles |
| Menos del mínimo de volumen | Guion, nunca 0 |
| Sin objetivo | Tarjeta sin fila de objetivo y sin color |
| Periodo con festivo, en curso o incompleto | Aviso encima de las tarjetas y comparación por día laborable |
| Hoy | «Hasta las HH:MM» y la hora de la foto |

### 9.4 Prototipo

Antes del plan: un HTML con datos de ejemplo y el aspecto del ERP, con las cuatro pestañas, comprobado con Playwright a 1280 y a 390 px. Va en `docs/superpowers/specs/assets/2026-12-15-estadisticas-base-prototipo.html`.

## 10. Pruebas

### 10.1 Unitarias (JUnit, lógica pura)

- **Combinación:**
  - batería + pantalla = 2;
  - chasis + batería = 3,25;
  - batería + lavado = 1,75;
  - chasis + pantalla + lavado + altavoz + botonera = 4;
  - abrir el lunes y cerrar el martes con una batería = 1 (abrir y cerrar no se pagan);
  - abrir + cerrar solos = 0,75;
  - abrir + láser = 0,375 + 0,25.
- **Tareas:** los ejemplos de §5.2, el «+» con varias piezas «otro», el «otro» que solo anota una pantalla rota, el «otro» de G con «maq laser», el «pulir» con P el mismo día y los duplicados.
- **Jornadas:**
  - lunes 1,125, viernes 0,75;
  - horario de 8:30 a 14:30: cierre a las 16:00 = extra, a las 8:10 = normal;
  - festivo = extra;
  - día que su horario no trabaja = extra;
  - horas extra estimadas en un sábado con primer cierre a las 8:00.
- **Periodos:** semana ISO en curso, bloques de dos en dos, mes en curso, 26 semanas, periodo «incompleto» antes del 11/06/2026.
- **Objetivos:** por debajo de la media del resto → la mitad del camino; por encima → mantener; posventa y menos de 20 jornadas → sin objetivo.
- **Calibración y ritmo del día:** casos pequeños con tandas, comida detectada y sin hueco.
- **Rendimiento:** la foto con 150.000 reparaciones simuladas en menos de 3 s.

### 10.2 Servidor

- 403 para TECNICO y LOGISTICA en los cinco endpoints, y en el PATCH del papel y el PUT de valores.
- Un cambio de valor invalida la foto.
- El contrato OpenAPI (`OpenApiContractTest`) con los endpoints nuevos y sin los retirados.

### 10.3 Comparación con el programa externo (la prueba principal)

- Se lanza el programa externo en este PC con la misma copia del ERP y se compara su `kpi.csv` con lo que devuelve el ERP: **por técnico, grupo y taller, por semana**, desde la del 13/07/2026 (la primera entera en el ERP para reparaciones).
- Campos: teléfonos, teléfonos solo en extra, jornadas, puntos (sin revisiones), teléfonos por jornada, puntos por jornada y horas extra.
- **Tienen que coincidir exactamente**, salvo las diferencias de §11, que el script de comparación lista una a una con su motivo.
- Con el mismo script se comprueba el criterio 13 de `HERRAMIENTA.md` (últimos 7 días del 28-oct al 3-nov de 2026, con el lunes festivo). Las cifras esperadas están en el análisis de Apuntes.

### 10.4 Preproducción

- **E2E de Playwright** con datos creados por API y limpieza después:
  - las cuatro pestañas;
  - un técnico cambiado de papel;
  - un valor de puntos cambiado y el recálculo;
  - el 403 con un usuario TECNICO.
- Después, **revisión con datos reales** de la copia de producción, al lado del dashboard del programa externo.

## 11. Diferencias aceptadas con el programa externo

| Diferencia | Por qué | Hasta |
|---|---|---|
| Horario de cada técnico en vez del del taller con factor | Decidido con la 1.10.0 | Siempre |
| Datos desde el 11/06/2026 (6 meses de referencia y objetivos distintos mientras el script tenga datos anteriores) | D2 | Hasta que los 6 meses del script sean todos del ERP (enero de 2027: el script usa la hoja hasta el 6-jul para las reparaciones) |
| Sin revisiones NSYS en los puntos | Subproyecto 4 | Subproyecto 4 |
| La pantalla puesta por una rotura propia puntúa | Subproyecto 3 | Subproyecto 3 |
| Festivos de `Calendario_festivo` (sin «por confirmar»). El 07/12/2026 es festivo: lo trabajado ese día es hora extra (en el script, día normal) | D8 y decisión de Imad (15/12) | Siempre |
| Lo que cierra un técnico con papel NO_CUENTA no entra en nada (en el script, un técnico fuera de `informe` y de `apoyo` sí entra en el total del taller) | D4 | Siempre |
| «Hoy» en vivo | Ventaja del ERP | Siempre |

## 12. Fuera de alcance

- Rotura, reincidencia, revisiones de entrada, proveedores y ficha del técnico (subproyectos 3 a 6).
- Importar la hoja de Salidas anterior al ERP.
- Editar festivos desde Estadísticas.
- Historial del papel de cada técnico.
- Coste en euros de las roturas.
