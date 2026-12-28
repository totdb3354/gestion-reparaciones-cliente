# El objetivo del mes sale de la racha y la mejor semana, a un año, y es uno solo en el ERP

Fecha: 23/12/2026 · Versión: 1.18.4 (después de la 1.18.2 y la 1.18.3), **en producción desde el 28/12/2026** · Módulos:
[rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§2.5, §2.6 y §6.4), [estadisticas.md](../modulos/estadisticas.md) ·
Reglas: [reglas-de-medicion.md](../reglas-de-medicion.md) §8 · Spec:
[2026-12-23-objetivo-por-racha-design.md](../superpowers/specs/2026-12-23-objetivo-por-racha-design.md) · Decisión anterior:
[2026-12-17-carga-por-puntos.md](2026-12-17-carga-por-puntos.md)

## Contexto

Con la regla de la 1.18.0 (objetivo = nivel + 10 % hacia la media del resto + 20 % hacia el mejor del resto):

- **Al mejor del taller no se le pide nada:** nadie del resto está por encima de él y su objetivo es su nivel.
- **No hay memoria.** El nivel es una media de 6 meses: quien ha tenido semanas altas y ahora va más lento se mide solo por su
  media. Dirección quiere que lo que ya demostró que puede hacer tire del objetivo.
- **Temporada alta.** En Navidad se repara más y después se afloja; con una ventana corta, la punta sale de la medida justo
  cuando bajan, y el objetivo bajaría con ellos.
- **Hay dos objetivos distintos** en el ERP: el de la carga por puntos (`Objetivo_mes`) y el de Estadísticas (la mitad del
  camino hasta la media del resto, o «mantener»).

Premisa (responsable de IT, 23/12): **siempre hay trabajo que asignar**. Un bajón es de ritmo, no de falta de trabajo.

## Opciones

| Opción | Qué es | Qué hace con el objetivo |
|---|---|---|
| A. Objetivo = racha | Cada técnico se mide por su mejor media de 20 jornadas seguidas del año | El objetivo es la racha; nadie pasa de su mejor tramo |
| B. Un paso hacia la racha | El nivel avanza un trozo hacia la racha | El objetivo parte del nivel (la media del año) y avanza un paso hacia la racha |
| C. Lo de hoy + un trozo hacia la racha | Nivel + 10 % hacia la media + 20 % hacia el mejor + parte de la racha | Conserva la regla de la 1.18.0 (hacia la media y hacia el mejor del resto) y le suma un trozo hacia la racha |
| **Elegida: racha + media + referencia del mejor** | objetivo = R + p_media × (M − R) + p_ref × (referencia − R), cada paréntesis solo si es positivo | Parte de la racha de cada uno, le suma un trozo hacia la media de rachas y otro hacia la referencia del mejor (mejor semana y racha), y al mejor también le sube |

## Decisión

- **Las medidas son del último año** (12 meses antes del día 1, desde el 06/07/2026 como pronto): **nivel** (puntos ÷
  jornadas), **racha** (mejor media de *N* jornadas seguidas, *N* = 20) y **mejor semana** (semana de lunes a domingo con más
  puntos por jornada, con 4 días con jornada o más). Los días sin jornada no cortan la racha.
- **Equipo:** Taller, activos, con racha y 60 jornadas o más. **M** = media de sus rachas; **el mejor** = la racha más alta;
  **referencia** = (mejor semana del mejor + su racha) ÷ 2, nunca menos que su racha.
- **Objetivo** = R + p_media × (M − R) + p_ref × (referencia − R). Pesos de partida 10 % y 25 % (el de la referencia pasa de
  20 a 25), editables, y juntos **menos de 100 %**: así el objetivo crece con la racha.
- **Un solo objetivo en el ERP:** Estadísticas deja de calcular el suyo y lee `Objetivo_mes`. La regla vieja de Estadísticas
  queda en el historial de reglas.
- **La calibración, la igualación de glass y la estimación por asignación siguen en 6 meses:** se separa la constante de la
  ventana del nivel (que pasa a un año).
- **Al desplegar se rehace el mes en curso** con la regla nueva (la tarea de cada hora lo hace si las filas no tienen
  `REGLA = 'RACHA'`); si no, cualquier rehacer a mitad de mes mezclaría reglas.

```mermaid
flowchart LR
    D[Días con jornada, último año] --> R[Racha]
    D --> S[Mejor semana]
    R --> EQ[Equipo: Taller, activo, 60 jornadas o más]
    EQ --> M[Media de rachas]
    EQ --> B[El mejor]
    B --> REF[Referencia = max de mejor semana + racha entre 2, y racha]
    S --> REF
    R --> O[Objetivo del mes]
    M --> O
    REF --> O
    O --> OM[(Objetivo_mes)]
    OM --> P[Panel de carga]
    OM --> T[Técnicos]
    OM --> E[Estadísticas]
```

## Por qué

- **Se pide más a quien más hace, y más subida a quien menos hace.** Con los pesos sumando menos de 100 %, la pendiente es
  siempre positiva: ningún técnico queda con un objetivo menor que el de otro con menos racha, porque los dos pesos suman menos de 100 %.
- **El mejor también sube:** su parte de la referencia es la mitad de la distancia entre su mejor semana y su racha, nunca
  negativa.
- **Un año aguanta la temporada alta:** la punta de Navidad sigue en la medida hasta el año siguiente.
- **La racha es de jornadas, no de calendario:** vacaciones, fines de semana y días que no viene no la cortan, y los días de
  menos horas pesan menos.
- **Uno solo porque dos números para lo mismo se discuten:** el técnico ve el mismo objetivo en el panel, en Técnicos y en
  Estadísticas.

## Consecuencias

- **El objetivo casi solo sube durante un año.** La racha es la mejor tanda del año: solo baja cuando esa tanda sale de la
  ventana, y un mal mes no la baja. Un ajuste a mano del objetivo (p. ej. tras una baja larga) queda fuera de esta versión; de
  momento, el grupo o los días que no viene.
- **Premisa «siempre hay trabajo que asignar»** (responsable de IT): un bajón es de ritmo, no de falta de trabajo; el diseño
  se apoya en ella.
- **Hasta julio de 2027 «el último año» es «desde julio»** (antes el ERP no tiene todas las reparaciones): las rachas se
  miden sobre menos meses.
- **Migración aditiva:** diez columnas anulables en `Objetivo_mes` (`RACHA`, `RACHA_DESDE`, `RACHA_HASTA`, `RACHA_DIAS`,
  `SEMANA`, `SEMANA_DESDE`, `SEMANA_DIAS`, `REFERENCIA`, `ID_TEC_MEJOR`, `REGLA`); `PUNTOS`, `JORNADAS` y `NIVEL` pasan a ser
  del año. Los meses ya guardados no se tocan.
- **Tiempo:** el rehacer lee el doble de eventos. Se mide en preprod; si pasa de unos segundos, las peticiones lo dejan
  apuntado para la tarea de cada hora. El límite de 15 s por petición no se sube.
- **Pestaña Objetivos:** cuatro campos (pesos, jornadas de la racha y mínimo del equipo). Técnicos gana las columnas Racha y
  Mejor semana y la cuenta del objetivo en la fila desplegada.
- Un objetivo solo de puntos premia la rapidez: no debe usarse solo, sin mirar la calidad, para premiar o penalizar.

## Día 1 de verdad (24/12)

Los valores de la pestaña Objetivos (pesos, jornadas de la racha, mínimo del equipo) debían aplicarse «el día 1»; pero cualquier
recálculo a mitad de mes (tabla de puntos, días que no viene, grupo) los habría leído de `Parametro` y movido los objetivos.

| Opción | Qué hace |
|---|---|
| Aplicar en el siguiente recálculo | Lo guardado entra en cuanto algo rehace el mes: los objetivos se mueven a mitad de mes y la explicación de Técnicos puede no cuadrar |
| **Elegida: congelar por mes** | Cada mes guarda en `Objetivo_mes` los cuatro valores con que se calculó (`P_PESO_MEDIA`, `P_PESO_REF`, `P_RACHA`, `P_MIN_EQUIPO`); los recálculos del mes los reutilizan y guardar en Objetivos no rehace el mes |

Por qué: la explicación siempre suma (se lee con los valores del mes) y un cambio no mueve los objetivos a mitad de mes. El primer
cálculo del mes (el día 1, o el de después de desplegar) toma los de `Parametro`. La vista Técnicos lleva `parametros`, su fila
«Media del equipo» usa el mínimo del mes y el panel de carga calcula la mediana del taller con ese mismo mínimo.

## El 100 % del panel es el objetivo (24/12)

En el panel de carga («Carga de técnicos»), el 100 % de cada técnico era su nivel (la media del año). Quien asigna llena a cada uno hasta
lo que se espera de él, y eso es el objetivo.

| Opción | Qué hace |
|---|---|
| Seguir con el nivel | El panel y el objetivo del resto del ERP miden contra denominadores distintos para la misma persona |
| **Elegida: el objetivo del mes** | 100 % = objetivo × horas de hoy ÷ 8. Sin objetivo (apoyo, menos jornadas que la racha), su nivel o la mediana del taller |

Por qué: un solo objetivo en el ERP; el porcentaje del panel significa «cuánto de lo esperado de él lleva». Efecto: con la misma carga el
porcentaje sale algo más bajo y se asigna un poco más. El nivel sigue siendo la base del objetivo y el rojo de Estadísticas. La burbuja
del panel dice qué es el 100 %. Entra en la versión 1.18.4.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Pesos que sumen 100 % o más | El objetivo dejaría de crecer con la racha: alguien con menos racha podría tener más objetivo |
| Mantener la ventana de 6 meses | La punta de temporada sale de la medida justo cuando se afloja |
| Ajuste a mano del objetivo de un técnico | Fuera de esta versión; de momento, el grupo o los días que no viene |
| Dejar el objetivo propio de Estadísticas | Dos objetivos distintos para la misma persona |
