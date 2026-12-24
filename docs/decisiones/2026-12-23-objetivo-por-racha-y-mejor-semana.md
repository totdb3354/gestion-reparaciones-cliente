# El objetivo del mes sale de la racha y la mejor semana, a un año, y es uno solo en el ERP

Fecha: 23/12/2026 · Versión: la del objetivo por racha (número por asignar), después de la 1.18.2 · Módulos:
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

| Opción | Qué es | Por qué no / por qué sí |
|---|---|---|
| A. Objetivo = racha | Cada técnico se mide por su mejor media de 20 jornadas seguidas del año | Nadie sube más allá de lo suyo: no hay presión hacia el resto ni hacia el mejor |
| B. Un paso hacia la racha | El nivel avanza un trozo hacia la racha | Se queda a medias en lo que se quería: el objetivo sigue partiendo de la media, y el mejor no se mueve |
| C. Lo de hoy + un trozo hacia la racha | Nivel + 10 % hacia la media + 20 % hacia el mejor + parte de la racha | Mezcla dos ideas en una cuenta que no se explica en una línea |
| **Elegida: racha + media + referencia del mejor** | objetivo = R + p_media × (M − R) + p_ref × (referencia − R), cada paréntesis solo si es positivo | Parte de lo demostrado (la racha), acerca a quien menos hace a la media, y todos, también el mejor, tiran hacia la referencia |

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
  ventana del nivel.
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
  siempre positiva: ningún técnico queda con un objetivo menor que el de otro con menos racha.
- **El mejor también sube:** su parte de la referencia es la mitad de la distancia entre su mejor semana y su racha, nunca
  negativa.
- **Un año aguanta la temporada alta:** la punta de Navidad sigue en la medida hasta el año siguiente.
- **La racha es de jornadas, no de calendario:** vacaciones, fines de semana y días que no viene no la cortan, y los días de
  menos horas pesan menos.
- **Uno solo porque dos números para lo mismo se discuten:** el técnico ve el mismo objetivo en el panel, en Técnicos y en
  Estadísticas.

## Consecuencias

- **El objetivo casi solo sube durante un año.** La racha del año solo baja cuando la mejor tanda sale de la ventana; hasta
  entonces el objetivo no baja con un mal mes. Si hay una baja larga o un cambio de puesto, de momento se corrige con el grupo
  o con los días que no viene; un ajuste a mano del objetivo queda fuera de esta versión.
- **Premisa «siempre hay trabajo»:** si un mes falta trabajo, el objetivo no se mueve y el técnico saldrá por debajo sin culpa
  suya. Hay que mirarlo antes de usar el número.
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

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Pesos que sumen 100 % o más | El objetivo dejaría de crecer con la racha: alguien con menos racha podría tener más objetivo |
| Mantener la ventana de 6 meses | La punta de temporada sale de la medida justo cuando se afloja |
| Ajuste a mano del objetivo de un técnico | Fuera de esta versión; de momento, el grupo o los días que no viene |
| Dejar el objetivo propio de Estadísticas | Dos objetivos distintos para la misma persona |
