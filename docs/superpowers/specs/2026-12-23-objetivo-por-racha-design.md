# Objetivo del mes por racha y mejor semana, a un año — diseño

- **Fecha:** 23/12/2026. Diseño hablado y aprobado por partes con el responsable de IT, a partir de dos observaciones de
  dirección sobre la 1.18.2 en producción.
- **Versión:** **1.18.4** (después de la 1.18.2 y la 1.18.3).
- **Estado:** **en producción desde el 28/12/2026** (preprod el 24/12, con el ensayo de la vuelta atrás el 28/12). La
  referencia viva es [`docs/modulos/rendimiento-y-carga.md`](../../modulos/rendimiento-y-carga.md).
- **Parte de:** la carga por puntos (spec [`2026-12-17-carga-por-puntos-design.md`](2026-12-17-carga-por-puntos-design.md)
  §7 y §8). Cambia cómo se calcula el **objetivo del mes** y la ventana del **nivel**; la tabla de puntos, su calibración, la
  igualación de glass y la estimación por asignación no cambian.
- **Prototipo:** [`assets/2026-12-23-objetivo-por-racha-prototipo.html`](assets/2026-12-23-objetivo-por-racha-prototipo.html)
  (aprobado; técnicos y valores inventados).

## 1. Por qué

Con la regla de la 1.18.0 (objetivo = nivel + 10 % × (media del resto − nivel) + 20 % × (mejor del resto − nivel)):

1. **Al mejor del taller no se le pide nada.** Nadie del resto está por encima de él: su objetivo es su nivel.
2. **No hay memoria.** El nivel es una sola media de 6 meses: alguien que ha tenido semanas de 24 puntos y ahora va a 20 se
   mide solo por su media. Dirección quiere que lo que ya demostró que puede hacer tire del objetivo.
3. **Temporada alta.** En Navidad se repara más (hay más pedido) y después se afloja. Con una ventana corta, la punta sale de
   la medida justo cuando bajan, y el objetivo bajaría con ellos.

Premisa del diseño (responsable de IT): **siempre hay trabajo que asignar**. Un bajón es de ritmo, no de falta de trabajo.

Además, hoy hay **dos objetivos distintos** en el ERP: el de la carga por puntos (`Objetivo_mes`) y el de Estadísticas ›
Rendimiento del taller (`Referencias.objetivo`: la mitad del camino hasta la media del resto, o «mantener»). Esta versión deja
**uno solo** (§7).

## 2. Las medidas de cada técnico

Todas en **el último año**: los 12 meses antes del día 1 del mes, sin ir antes del 06/07/2026 (antes el ERP no tiene todas las
reparaciones; hasta julio de 2027 «el último año» es «desde julio»). Con las reglas de siempre (reglas de medición §4): solo
puntos en su horario, sin horas extra, sin los días que no viene; jornada = horas de su horario ese día ÷ 8.

| Medida | Qué es | Para qué |
|---|---|---|
| **Nivel** | puntos ÷ jornadas del año | base del objetivo, los colores, la mediana del taller y el 100 % de quien no tiene objetivo en el panel de carga |
| **Racha** | la mejor media de *N* jornadas seguidas del año (*N* = 20 de partida) | punto de partida del objetivo |
| **Mejor semana** | su semana con más puntos por jornada del año | la referencia del mejor (§3) |

### 2.1 Racha

- La serie de cada técnico son **sus días con jornada** del año, en orden de fecha. Los días sin jornada (fin de semana,
  vacaciones, días que no viene, días sin ningún cierre en horario) **no cortan** la racha: no están en la serie.
- Para cada día de la serie se juntan días seguidos hasta sumar **N jornadas o más**; la media del tramo es sus puntos ÷ sus
  jornadas. La racha es la **mayor** de esas medias. Con días de 6 h (0,75) el tramo tiene más días (unos 27 para 20 jornadas).
- Empate: la más reciente. Se guardan el primer y el último día del tramo («del 06/10 al 12/11»).
- Con menos de N jornadas en el año **no hay racha** (y no hay objetivo, §4).

### 2.2 Mejor semana

- Semanas de calendario de lunes a domingo; cuentan sus días con jornada de esa semana dentro del año.
- Una semana vale si tiene **4 días con jornada o más** (días, no jornadas: una semana entera de 6 h son 3,75 jornadas).
- Su valor: puntos ÷ jornadas de esos días. La mejor semana es la mayor; empate: la más reciente. Se guarda su lunes.
- Se calcula para todos y se ve en pantalla; en la fórmula solo entra la del mejor.

## 3. El equipo: media, mejor y referencia

- **Cuentan en el equipo** los técnicos del grupo **Taller**, activos, con racha y con **60 jornadas o más** en el año
  (`minEquipo`, editable). Quien no llega (nuevos, becarios, prácticas) tiene su objetivo pero no mueve el de los demás.
- **M = media de las rachas** de los que cuentan (todos, él incluido: un solo número para todo el taller).
- **El mejor ★** = el de racha más alta de los que cuentan (empate: más jornadas; luego, el de menor id).
- **Referencia = (S★ + R★) ÷ 2**, y nunca menos que R★ (S★ = mejor semana del mejor; R★ = su racha).
- Si nadie cuenta en el equipo, no hay media ni referencia y el objetivo es la racha.

## 4. El objetivo del mes

> **objetivo = R + p_media × (M − R) + p_ref × (Referencia − R)**, cada paréntesis solo si es positivo

- R = su racha. Pesos de partida: **p_media = 10 %**, **p_ref = 25 %** (editables, §6).
- **Siempre se pide más a quien más hace, y más subida a quien menos hace.** Con p_media + p_ref < 100 % el objetivo crece
  con la racha (pendiente 1 − p_media − p_ref por debajo de la media y 1 − p_ref por encima, siempre > 0). El servidor no
  deja guardar pesos que sumen 100 o más.
- **El mejor también sube:** su paréntesis de la referencia es (S★ − R★) ÷ 2 ≥ 0.
- Una racha por encima de la referencia (solo puede pasar con menos de 60 jornadas) se queda en su racha: no baja.
- **Sin objetivo:** el grupo Apoyo; quien no tiene racha (menos de N jornadas en el año). El nivel propio sigue saliendo con
  cualquier jornada con puntos; sin ninguna, el panel usa la mediana del taller (como hoy).
- El objetivo de día del panel sigue siendo objetivo × horas de hoy ÷ 8.

Ejemplo (valores inventados; media de rachas 17,7; mejor con racha 21,0 y semana 24,0 → referencia 22,5):

| Racha | Hacia la media | Hacia la referencia | Objetivo |
|---|---|---|---|
| 21,0 (el mejor) | 0 | 0,25 × 1,5 = 0,38 | 21,38 |
| 18,0 | 0 | 0,25 × 4,5 = 1,13 | 19,13 |
| 16,0 | 0,1 × 1,7 = 0,17 | 0,25 × 6,5 = 1,63 | 17,80 |
| 14,0 | 0,1 × 3,7 = 0,37 | 0,25 × 8,5 = 2,13 | 16,50 |

```mermaid
flowchart TD
  D[Días con jornada de cada técnico<br/>en el último año] --> N[Nivel = puntos ÷ jornadas]
  D --> R[Racha = mejor media de N jornadas seguidas]
  D --> S[Mejor semana = semana con más puntos por jornada<br/>4 días con jornada o más]
  R --> EQ{Taller, activo y<br/>60 jornadas o más}
  EQ -->|sí| M[Media de rachas]
  EQ -->|sí| B[El mejor: racha más alta]
  B --> REF[Referencia = max de mejor semana + racha entre 2, y racha del mejor]
  S --> REF
  R --> O[Objetivo = R + p_media × M − R + p_ref × Referencia − R<br/>cada parte solo si es positiva]
  M --> O
  REF --> O
  N --> P[Panel de carga: 100 % de hoy]
  O --> P2[Panel: objetivo de hoy · Técnicos · Estadísticas]
```

## 5. Cuándo se calcula y qué se guarda

- Como hoy: el día 1 (tarea de cada hora), y cada vez que se rehace el mes (cambio de la tabla de puntos, de días que no
  viene, de grupo; calibración e igualación). El objetivo queda guardado para todo el mes en `Objetivo_mes`.
- **Al desplegar se rehace el mes en curso** con la regla nueva (los objetivos cambian ese día, no el día 1 siguiente): si
  no, cualquier rehacer a mitad de mes mezclaría reglas. (Decidido por el responsable de IT el 23/12.)
- **La calibración, la igualación de glass y la estimación por asignación siguen con 6 meses** (hoy usan la ventana del
  nivel: se separa la constante).
- `Objetivo_mes`, columnas nuevas (anulables, migración aditiva): `RACHA`, `RACHA_DESDE`, `RACHA_HASTA`, `RACHA_DIAS`,
  `SEMANA`, `SEMANA_DESDE` (lunes), `SEMANA_DIAS`, `REFERENCIA`, `ID_TEC_MEJOR`, `REGLA` (`'RACHA'` en lo calculado con
  esta regla) y los cuatro valores con que se calculó el mes (`P_PESO_MEDIA`, `P_PESO_REF`, `P_RACHA`, `P_MIN_EQUIPO`, §6). `PUNTOS`, `JORNADAS` y `NIVEL` pasan a ser del año; `MEDIA_GRUPO` = media de rachas; `MEJOR_GRUPO` = racha
  del mejor. Los meses ya guardados no se tocan.
- Cómo se rehace el mes al desplegar: la tarea de cada hora rehace el mes si sus filas no tienen `REGLA = 'RACHA'`. Así no
  hay que borrar filas en la migración y el panel de carga sigue teniendo objetivo hasta que se rehace.
- **Vista previa** de la pestaña Objetivos: cambiar N obliga a recalcular las rachas. El servidor guarda en memoria la serie
  de días de cada técnico del último rehacer del mes (es pequeña: un valor por técnico y día); la vista previa la usa y, si no
  está (servidor reiniciado), la rehace leyendo el año.
- **Tiempo:** el rehacer lee el doble de eventos que hoy cuando haya un año de datos, y se lanza también dentro de algunas
  peticiones (guardar la tabla de puntos, un día que no viene, el grupo). Se mide en preprod con la copia de producción. Si
  pasa de unos segundos, esas peticiones lo dejan **apuntado** para la tarea de cada hora (`apuntarRehacer`) en lugar de
  hacerlo en el momento. El límite de 15 s por petición no se sube.

## 6. Pestaña «Objetivos»

Cuatro campos (de partida 10, 25, 20 y 60), con «Descartar» y «Guardar», el diálogo de confirmación y el aviso «Se aplica el
día 1 del mes que viene», como hoy:

| Campo | Clave en `Parametro` | Límites |
|---|---|---|
| Peso de la media de rachas (%) | `OBJ_PESO_MEDIA` (ya existe, 10) | 0-100 |
| Peso de la referencia del mejor (%) | `OBJ_PESO_MEJOR` (ya existe; pasa de 20 a **25** en la migración) | 0-100; con el anterior, menos de 100 |
| Jornadas seguidas de la racha | `OBJ_MIN_OBJETIVO` (ya existe, 20; es también el mínimo para tener objetivo) | 5-120 |
| Jornadas mínimas para contar en el equipo | `OBJ_MIN_EQUIPO` (ya existe, 60) | 1-250 |

- El texto de arriba explica nivel, racha, mejor semana, referencia y la fórmula con los pesos vigentes (prototipo §2).
- La vista previa (al cambiar un valor) enseña por técnico: grupo, nivel, racha, mejor semana, «objetivo de este mes» y
  «objetivo con estos valores».
- Log `OBJETIVOS_RENDIMIENTO` con los nombres nuevos («peso referencia», «jornadas de la racha»).
- **El día 1 de verdad** (decidido por el responsable de IT el 24/12): cada mes guarda en `Objetivo_mes` los cuatro valores
  con que se calculó (`P_PESO_MEDIA`, `P_PESO_REF`, `P_RACHA`, `P_MIN_EQUIPO`). El primer cálculo del mes (el día 1, o el de
  después de desplegar) usa los de `Parametro`; los recálculos del mismo mes (tabla de puntos, días que no viene, grupo,
  calibración, igualación) usan los del mes. Guardar en Objetivos no rehace el mes. Mientras el mes no tiene su primer
  cálculo hecho (desde las 00:00 del día 1 hasta la primera vuelta de la tarea horaria, o tras desplegar), lo que se guarde
  en Objetivos sí entra en ese mes, porque ese primer cálculo lee los valores vigentes. Un mes con filas de la regla nueva
  pero sin los cuatro valores cuenta como no calculado y la tarea horaria lo rehace. La pestaña Técnicos explica el objetivo
  con los valores del mes, así la cuenta siempre cuadra. La vista Técnicos lleva `parametros` (los pesos, las jornadas de la
  racha y el mínimo del equipo del mes; nulo si el mes no los tiene) y su fila «Media del equipo» usa el mínimo del mes. El panel
  de carga calcula la mediana del taller (el respaldo de quien no tiene nivel propio) con el mínimo de jornadas del mes.
  La migración añade **catorce columnas** anulables a `Objetivo_mes` (las diez de la regla y las cuatro `P_`).
- **El 100 % del panel de carga es el objetivo** (decidido por el responsable de IT el 24/12, versión 1.18.4): el 100 % de cada técnico
  es su objetivo del mes escalado a las horas de hoy (objetivo × horas de hoy ÷ 8), no su nivel. Quien no tiene objetivo (el grupo
  Apoyo, o menos jornadas que la racha *N*) conserva su nivel o la mediana del taller. La burbuja del panel dice qué es el 100 %.
  El nivel sigue siendo la base del objetivo y el rojo de Estadísticas.

## 7. Un solo objetivo en todo el ERP

- **Estadísticas › Rendimiento del taller** deja de calcular su objetivo (`Referencias.objetivo`) y lee el del mes en curso de
  `Objetivo_mes`, con su nivel. Los colores: «bueno» si llega al objetivo; «malo» si queda en el 85 % de su nivel o menos
  (como hoy, ahora con el nivel del año). Sin objetivo guardado (Apoyo, sin racha), sin color.
- Pestaña Equipo: «obj. 17,8» sale del objetivo guardado. Datos y método: la tabla de objetivos pasa a nivel, racha y
  objetivo, y su texto explica la regla nueva (desaparece «mantener»).
- Desaparece la segunda regla; la del programa externo («la mitad del camino hasta la media del resto») queda en el historial
  de reglas (reglas de medición §11).

## 8. Pestaña «Técnicos» (Carga por puntos)

- **Columnas nuevas** entre Nivel y Objetivo: **Racha** (con sus fechas debajo, «25/11 – 22/12») y **Mejor semana** (con
  «sem. del 14/12» debajo). El resto de columnas no cambia; los colores siguen comparando con nivel y objetivo.
- **Cabecera del equipo:** «media de rachas 17,7 · mejor: <nombre> (racha 21,0 · mejor semana 24,0) · referencia 22,5».
- **Fila desplegada:** la cuenta del objetivo con sus números («16,0 + 10 % × (17,7 − 16,0) + 25 % × (22,5 − 16,0) = 17,8»);
  para el mejor, primero la referencia («Es el mejor del equipo: referencia = (24,0 + 21,0) ÷ 2 = 22,5»). Debajo, de dónde salen
  racha, mejor semana y nivel (fechas, días, jornadas del año). Sin racha: «Con menos de 20 jornadas aún no tiene racha ni
  objetivo». Por debajo de 60 jornadas, la etiqueta de siempre «35/60 jornadas: aún no cuenta en el equipo».
- **Puntos del mes por tipo, con unidades:** «Chasis 159,5 (50 u.) · Batería 96,0 (101 u.) · …». Las unidades son las tareas de
  ese tipo que dieron puntos en el mes (en su horario, sin los días que no viene): una tapa con un chasis vale 0 y no cuenta;
  una batería con un chasis vale 0,25 y cuenta 1.
- Fila «Media del equipo»: añade la media de rachas; la mejor semana, «—».

## 9. Panel de carga

Sin cambios de forma. «100 % de hoy: … (su media)» pasa a decir «(su media del año)»; «Objetivo de hoy» sale del objetivo
nuevo. El 100 % del panel pasa a ser el objetivo del mes (§6).

## 10. En el móvil

- Las tablas de Técnicos y de la vista previa de Objetivos se desplazan de lado con la columna del técnico fija, como hoy.
- La fila desplegada se ajusta al ancho de la pantalla (su contenido queda fijo a la izquierda y parte las líneas), no se
  corta.
- Los cuatro campos de Objetivos, uno debajo de otro y a todo el ancho (sin anchos fijos fuera de `md:`).
- Prueba visual de escritorio a 0 px contra las capturas de referencia, salvo las pantallas que cambian (Técnicos, Objetivos,
  Datos y método, Equipo).

## 11. Pruebas

- **Servidor (unitarias, `Niveles`/nueva clase pura):** racha con días que no cortan, con días de 0,75, con empate (la más
  reciente), sin N jornadas (sin racha); mejor semana con 3 y 4 días, semana parcial en el borde del año; referencia nunca
  por debajo de R★; el mejor sube; orden (quien tiene más racha, más objetivo) con pesos 10/25 y con 0/99; racha por encima de
  la referencia se queda en su racha; Apoyo sin objetivo; nadie en el equipo → objetivo = racha; año con suelo del 06/07/2026.
- **Servidor (servicio y DAO):** `rehacerMes` guarda las columnas nuevas; calibración, igualación y estimación siguen en 6
  meses; validación de pesos (suma < 100) y de jornadas; la vista previa con N cambiado usa la serie guardada y la rehace si
  falta; Estadísticas lee el objetivo guardado (con y sin fila); unidades por tipo.
- **Web (Vitest):** columnas y fechas de Técnicos; explicación del mejor y de uno normal; unidades en el desglose; los cuatro
  campos, la suma de pesos y la vista previa de Objetivos; Datos y método y Equipo con el objetivo guardado.
- **E2E en preprod** (datos por API y limpieza): Objetivos (cambiar un peso, vista previa, descartar), Técnicos (desplegar y
  ver la cuenta), Estadísticas Equipo con «obj.». En producción, nunca.
- **Con datos reales** (consulta de solo lectura, antes de producción): nivel, racha, mejor semana y objetivo de cada técnico
  con 25 % y con otros pesos, al lado del objetivo de hoy, para decidir el peso con números de verdad.

## 12. Documentación

- `docs/reglas-de-medicion.md` §8 (nivel, racha, mejor semana, referencia y fórmula) y §11 (historial de reglas).
- `docs/modulos/rendimiento-y-carga.md` (§7-§8 y vistas) y el módulo de Estadísticas (objetivo único).
- Decisión `docs/decisiones/2026-12-23-objetivo-por-racha-y-mejor-semana.md`.
- Textos de Estadísticas › Datos y método y CHANGELOG de la web.

## 13. Fuera de esta versión

- Horario para todos los usuarios menos los admin (plan futuro, versión propia).
- Ajuste a mano del objetivo de un técnico (p. ej. tras una baja larga): de momento, el grupo o los días que no viene.
