# La tabla de puntos por fila se calibra cada mes por «días mezclados», con la batería como referencia

Fecha: 22/12/2026 · Versión: sin número, justo después de la 1.18.0 · Módulo:
[rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§5 y §6.1) · Spec:
[2026-12-22-calibracion-dias-mezclados-design.md](../superpowers/specs/2026-12-22-calibracion-dias-mezclados-design.md) ·
Decisión anterior: [2026-12-22-calibracion-por-tiempo-apagada.md](2026-12-22-calibracion-por-tiempo-apagada.md)

## Contexto

- La 1.18.0 sale con la calibración por tiempo **apagada**: el hueco entre teléfonos medía cuándo apunta cada técnico, no lo
  que cuesta la tarea. La tabla se quedaba en la v7 y solo cambiaba a mano.
- El 22/12 se probó con 6 meses de producción una medida por **días mezclados**: cada día de un técnico es una ecuación
  (minutos del día = Σ unidades × minutos de cada tarea) y se resuelven cientos de días a la vez. Confirma la v7 en las tareas
  principales y no depende de cuándo se apunta.

## Decisión (responsable de IT, 22/12)

- **La tarea de cada hora calibra una vez al mes** por días mezclados (ventana del nivel, técnicos del Taller activos o no,
  días sin festivos, ausencias, glass ni horas extra, 5 % recortado por cada lado).
- **Ajuste con velocidad por técnico:** minutos del día = Σ unidades × minutos ÷ velocidad (NNLS para los minutos, mínimos
  cuadrados por técnico para la velocidad, media de velocidades 1).
- **La batería es la referencia y vale 1.** Puntos de una fila = minutos de su tarea ÷ minutos de una batería.
- **Una fila cambia sola solo si** no está a mano, tiene 40 unidades o más, su margen (remuestreo de días, semilla del mes)
  es de ±20 % o menos y se mueve 0,05 o más. Las calibrables: chasis, pantalla, tapa, cámara, puerto de carga, Face ID,
  digitalizador, otro y pulido.
- **Primero la calibración y después la igualación de glass**, el mismo día: glass se iguala con la tabla recién calibrada.
- **Lectura del texto:** puerto de carga y cámara escritos en un «otro» son su tarea (puerto a 1,2); vibrador es un «otro»;
  las faltas de abrir y cerrar se reconocen.

```mermaid
flowchart LR
    D[Días del Taller, 6 meses] --> R[Recorte del 5 % por cada lado]
    R --> A[Ajuste: minutos por tarea y velocidad por técnico]
    A --> B[Cociente con la batería]
    B --> M{¿40 casos, margen ≤ ±20 %,<br/>no a mano, se mueve ≥ 0,05?}
    M -->|sí| V[Valor vigente y del ERP = medido]
    M -->|no| G[Solo se guarda la medida]
```

## Por qué la batería y no minutos fijos

Una referencia en minutos (por ejemplo, 1 punto = 15 min) escondería la mejora del taller: si todos van más rápido, todos los
valores bajarían y los puntos por día no subirían. Con la batería de referencia, la tabla guarda las **proporciones** entre
tareas, y la mejora se ve en los puntos por día. Los minutos se enseñan en «Medido» para vigilarlos.

## Consecuencias

- **Las calibrables vuelven a tener valor del ERP y «×»**, como glass, marco y láser. Lo que alguien cambió a mano con la
  1.18.0 queda «a mano» al migrar, para que la calibración no lo pise.
- **Cada calibración recalcula el histórico** (nivel, objetivo y Estadísticas), como cualquier cambio de la tabla.
- **La columna «Medido»** explica cada fila: la medida, su margen, los casos y si se aplicó.
- **Migración aditiva:** dos columnas (`MEDIDO`, `MARGEN`) y una copia para la vuelta atrás.
- **`CalibracionFilas` (la de los huecos) se borra.**

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Seguir con la tabla v7 a mano | La tabla dejaría de seguir los cambios del taller (otra forma de trabajar, piezas nuevas) |
| Ajuste sin velocidad por técnico | Si una tarea la hacen sobre todo los más rápidos, saldría más barata de lo que es |
| Referencia en minutos fijos | Escondería la mejora del taller (arriba) |
| Aplicar también el par abrir + cerrar medido (~1,25) | Se quedan a mano en 0,375 cada uno: el par solo no se separa bien del resto |
| Un botón para relanzar la calibración | Fuera de alcance: se fuerza en preprod borrando `CALIBRACION_MES` |
