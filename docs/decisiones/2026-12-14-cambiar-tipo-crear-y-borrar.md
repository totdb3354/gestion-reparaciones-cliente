# Cambiar el tipo de una asignación: crear y borrar en una transacción, no renombrar la clave

Fecha: 14/12/2026 · Versión 1.7.0 · Módulo: [taller-asignaciones.md](../modulos/taller-asignaciones.md)

## Contexto

Reparación, glass y pulido comparten la tabla `Reparacion`. El tipo **va en el prefijo del ID** (`A…`, `AG…`, `AP…`). Cambiar
el tipo de una asignación abierta es, por tanto, cambiar su clave primaria.

Apuntan a esa clave `Reparacion_borrador` (con `ON DELETE CASCADE`), `Reparacion_componente` (sin cascada) y
`Reparacion.ID_REP_ANTERIOR`. Ninguna tiene `ON UPDATE CASCADE`. Además, la web y el log usan el ID como referencia.

Hasta ahora la única salida era borrar y crear otra: se perdía la fecha de asignación (y con ella el sitio en la cola y en la
carga), el comentario, la urgencia y el borrador.

## Opciones

| Opción | Pros | Contras |
|---|---|---|
| **Renombrar la clave en el sitio** (`UPDATE … SET ID_REP`) | El ID «parece» el mismo | Las claves ajenas no tienen `ON UPDATE CASCADE`. Habría que cambiar el esquema o desactivar comprobaciones. El ID cambia igualmente de prefijo |
| **Que la web borre y cree** con los endpoints de hoy | No toca el servidor | No es atómico: puede quedarse a medias. Pierde la fecha y lo que cuelga |
| **Crear y borrar en el servidor, en una transacción** | Atómico. Conserva fecha y datos. Mueve lo que cuelga. Sin cambios de esquema | El ID cambia |

## Decisión

La tercera: un endpoint nuevo (`PATCH /api/reparaciones/asignaciones/{idRep}/tipo`) que, en una sola transacción y con la fila
vieja bloqueada, crea la del otro tipo con los mismos datos, mueve lo que colgaba y borra la vieja.

## Consecuencias

- **El ID cambia.** La asignación vieja deja de existir. El aviso y el log llevan el ID viejo y el nuevo.
- **Deshacer saca el siguiente ID libre del día.** Es otro cambio de tipo sobre el ID nuevo. Puede ser el mismo de antes si
  la asignación era de hoy y la última del día (`A…_7` → `AG…_3` → Deshacer → `A…_7` otra vez), o uno nuevo si entre medias
  se asignó otra.
- **La fecha de asignación se conserva**, así que no pierde su sitio en la cola ni en la carga.
- **El borrador y `Reparacion_componente` se mueven** al ID nuevo. No se pierde lo que el técnico tenía a medias ni el
  historial de solicitudes.
- **La marca de chasis se copia tal cual y queda dormida en la glass.** No se ve ni cuenta, y vuelve sola si la asignación
  pasa otra vez a reparación. Así el cambio es reversible en los dos sentidos.
- **Hay bloqueos** (por cerrar, solicitud viva, glass entregada, ya hay una del otro tipo, viene de una incidencia) porque
  esos casos romperían datos que cuelgan del ID o de la categoría.
- Sin cambios de esquema: la vuelta atrás es desplegar la versión anterior.
- Si el técnico cierra justo después con el ID viejo, ve el 409 de siempre («La asignación ya fue eliminada, completada o
  reasignada a otro técnico»).
