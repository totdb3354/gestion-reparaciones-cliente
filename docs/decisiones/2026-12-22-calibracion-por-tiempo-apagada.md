# La calibración por tiempo de la tabla de puntos por fila se apaga: la tabla se queda en la v7 y se cambia a mano

Fecha: 22/12/2026 · Versión: la de la carga por puntos (1.18.0, aún sin producción) · Módulo:
[rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§5 y §6.1) · Spec:
[2026-12-17-carga-por-puntos-design.md](../superpowers/specs/2026-12-17-carga-por-puntos-design.md) (§10.1) · Decisión
anterior: [2026-12-17-carga-por-puntos.md](2026-12-17-carga-por-puntos.md)

## Contexto

- El diseño del 17/12 copiaba la calibración del programa externo: **el día 1 de cada mes**, para cada tarea que se mide por
  tiempo (batería, chasis, pantalla, cámara, tapa, puerto de carga, Face ID, digitalizador, otro y pulido), los minutos entre un
  teléfono y el siguiente del mismo técnico, solo en teléfonos con esa única tarea; mediana por técnico y mediana de las
  medianas, sin los técnicos que anotan en tanda; puntos = minutos / 15. Lo hacía sola la tarea de cada hora, también en la
  primera hora tras desplegar.
- Ya en preprod (22/12) se sacaron abrir y cerrar: un «abrir» suelto media el ritmo de la línea, no lo que cuesta abrir.

## Lo que se midió (datos reales de producción, 22/12)

Sin nombres ni cifras de la empresa: solo proporciones.

- **Casi todos los técnicos apuntan en tandas.** Terminan varios teléfonos y los registran seguidos, así que el hueco entre un
  teléfono y el siguiente mide **cuándo apuntan**, no lo que cuesta la tarea.
- **Quitar a quien anota en tanda no lo arregla:** la medida se queda en muy pocas personas y sale de su forma de trabajar.
- **Los valores salían mal donde se podían comprobar:** «otro» salía a **1,60** (la v7 lo deja en 0,75 a propósito, porque es lo
  más fácil de inflar), más del doble; «abrir» salía **como una batería** (la v7, 0,375 frente a 1).
- La **v7** se hizo a mano con el taller y lleva meses en uso en la 1.15.0 y en el programa externo: sus proporciones entre
  tareas son la referencia que se tiene.

## Decisión (Imad, 22/12)

- **La tarea de cada hora ya no calibra** la tabla de puntos por fila ni apunta `CALIBRACION_MES`.
- **La tabla se queda en la v7** (o en lo que el admin haya puesto) y **solo se cambia a mano**, desde «Puntos por fila».
- **La igualación de glass, marco y láser sigue automática**, una vez al mes (§10.3 del spec), y ya no espera a la calibración.
- **Solo glass, marco y láser tienen valor del ERP** (`IgualacionGlass.calculaElErp`). Las demás filas (batería, chasis,
  pantalla, otro, pulido…) pasan a ser como las reglas: se cambian sin marca «a mano», sin «×» y sin valor del ERP al que volver.
- **El código de la calibración se queda, sin uso** (`CalibracionFilas`, `RendimientoService.calibrar()`, sus pruebas): sirve
  para comparar con la medida nueva.

## Alternativa que se estudia aparte: «días mezclados»

En vez de medir huecos entre teléfonos, se usa lo que sí es fiable: **cuánto trabaja cada técnico cada día y qué hizo**.

- **Cada día de cada técnico es una ecuación:** minutos de su horario ese día = Σ (unidades de cada tarea × minutos de esa
  tarea). Las incógnitas son los minutos de cada tarea.
- **Se resuelven cientos de días a la vez** (mínimos cuadrados). Los días mezclados, que en la calibración no servían, son aquí
  los que separan unas tareas de otras. Da igual cuándo se apunte: solo cuenta el total del día.
- **Primera prueba:** batería, chasis, pulido, otro y glass + marco salen a **±10-20 %** de las proporciones de la v7. Es decir,
  la medida nueva **confirma la v7** en lo que se puede medir, y no da el salto de «otro» ni el de «abrir».
- Si se adopta, será un cambio propio (con su spec y su decisión), no parte de esta versión.

```mermaid
flowchart LR
    A[Horario del día de cada técnico] --> E[Una ecuación por técnico y día]
    B[Unidades de cada tarea ese día] --> E
    E --> S[Cientos de días: mínimos cuadrados]
    S --> M[Minutos por tarea]
    M --> C{¿Cuadra con la v7?}
    C -->|±10-20 %| V[Se queda la v7, a mano]
```

## Consecuencias

- **El arranque cambia menos.** La primera hora tras desplegar solo iguala glass, marco y láser y calcula niveles y
  objetivos: «otro» ya no sube solo. La coincidencia de la 1.15.0 con el programa externo se sigue perdiendo por la igualación
  y el equipo único (decisión del 21/12).
- **La migración** solo marca `A_MANO` en glass, marco y láser (lo que el admin cambió desde la 1.15.0). Las demás claves se
  quedan con su valor, sin marca: nada las recalcula.
- **En la pestaña «Puntos por fila»** la columna «Medido» dice «a mano» en las filas que no calcula el ERP y «igualado: …» en
  glass, marco y láser. Solo estas tres tienen «×» y el valor del ERP al lado.
- **El `PUT /api/valores-dificultad` antiguo** solo marca «a mano» glass, marco y láser; las demás claves las cambia sin marca.
- **Preprod:** si la tarea ya calibró allí antes de este cambio, la tabla tiene valores medidos y marcas «a mano» en claves que
  ya no calcula el ERP. Hay que devolverla a la v7 (vuelta atrás y migrar otra vez, o a mano) antes de la prueba con datos
  reales. Producción no se ve afectada: la versión aún no ha salido.
- **Límite:** la tabla deja de seguir solos los cambios del taller (otra forma de trabajar, piezas nuevas). Hasta que llegue la
  medida por días mezclados, se revisa a mano.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Seguir calibrando por huecos y fijar a mano lo que salga mal | Cada mes habría que vigilar y corregir varias filas; si se olvida, los niveles y objetivos de todos se mueven con una medida que no es buena |
| Calibrar solo con los técnicos que no anotan en tanda | Son muy pocos: la tabla de todos saldría del ritmo de una o dos personas |
| Apagar también la igualación de glass | La igualación compara días completos, no huecos entre teléfonos, así que no tiene este problema; sin ella, glass y reparación no se pueden comparar en un solo equipo (decisión del 18/12) |
| Quitar el código de la calibración | Sirve para comparar con la medida por días mezclados; sin uso no molesta |
