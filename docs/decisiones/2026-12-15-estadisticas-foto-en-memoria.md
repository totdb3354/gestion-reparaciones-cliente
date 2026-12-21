# Las estadísticas se calculan al pedirlas, en memoria, con una foto de 5 minutos

Fecha: 15/12/2026 · Versión: 1.15.0 (Estadísticas, subproyecto 1) · Módulo: [estadisticas.md](../modulos/estadisticas.md) ·
Spec: [2026-12-15-estadisticas-base-design.md](../superpowers/specs/2026-12-15-estadisticas-base-design.md) D6, §6

## Contexto

El rendimiento del taller lo calculaba un programa externo: cada noche se bajaba el historial del ERP, aplicaba la
valoración v7 y publicaba un HTML. Al pasarlo al ERP había que decidir **cuándo** se calcula:

- Las reglas recorren todo el histórico: reparaciones que juntan días distintos, combinación de piezas, jornadas por
  horario de cada técnico, referencias de 6 meses y objetivos.
- Hoy son unas 28 000 filas de trabajos, con unas 5 000 más al mes.
- **Límite de 15 s por petición**, sin excepciones.
- Cambiar un valor de puntos o el papel de un técnico tiene que verse en todo el histórico.

## Opciones

| Opción | Pros | Contras |
|---|---|---|
| **A. Calcular al pedirlo, en el servidor y en memoria, con caché** | Datos al momento («Hoy» en vivo); sin tablas nuevas; un cambio de valores se ve al instante; lo más sencillo | La primera petición paga el cálculo; hay que medir que quepa con holgura en el límite |
| **B. Proceso nocturno que guarda tablas de resultados** (como el programa externo) | Siempre rápido al leer | Datos de ayer; tablas nuevas por técnico, día y periodo; cada cambio de valores obliga a relanzar el proceso |
| **C. Mixta:** tabla nocturna de «hechos» (puntos por técnico, día y reparación) y el día de hoy en vivo encima | Rápido y con hoy al día | Más piezas que A y ninguna ventaja mientras A dé el rendimiento |

## Decisión

**A** (15/12/2026, en el diseño). `EstadisticasService` calcula una **foto** inmutable con todos los periodos y la guarda
en memoria:
- vale **5 minutos**;
- se rehace al momento si alguien llama a `invalidar()` (valores de puntos, papel, horarios, altas y bajas de técnicos),
  siempre **después de confirmar la escritura**;
- dos peticiones a la vez calculan una sola vez;
- si falla, la siguiente petición lo vuelve a intentar.

Criterio de aceptación: con dos años simulados (150 000 reparaciones), la foto en **menos de 3 s** y cada pestaña con la foto
hecha en **menos de 300 ms** (`RendimientoEstadisticasTest`). **Si un día no se cumple, se pasa a C sin cambiar la API ni la
web.**

## Consecuencias

- «Hoy» va en vivo y se compara con los mismos días hasta la misma hora: algo que el programa externo no podía hacer.
- No hay tablas de resultados que mantener ni que migrar: un cambio de reglas es solo código.
- Los cambios que no avisan (los festivos) tardan hasta 5 minutos en verse.
- La foto vive en la memoria de un único servidor. Con varios servidores, cada uno tendría la suya y habría que avisar a
  todos al invalidar.
- Para llegar al criterio, la foto indexa los eventos por técnico y día, y lo que solo usan Productividad y Datos y método se
  calcula aparte la primera vez que se pide, adelantado por unos pocos hilos propios (`HilosEstadisticas`).
- Medido en preproducción (18/12/2026): de 0,3 a 1,4 s por pestaña en frío y de 0,2 a 1 s con la foto hecha. Lejos de 15 s.
