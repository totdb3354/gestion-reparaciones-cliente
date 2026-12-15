# Cambiar el tipo de una asignación: reparación ↔ glass (1.7.0)

Fecha: 14/12/2026 · Ramas: `dev_cambiar_tipo` en servidor y web; `docs_cambiar_tipo` en la raíz.
Prototipo aprobado: [`assets/2026-12-14-cambiar-tipo-asignacion-prototipo.html`](assets/2026-12-14-cambiar-tipo-asignacion-prototipo.html).
Decidido con Imad el 14/12.

> **Estado (plan, 14/12):** los motivos no llevan fecha ni ID (la web no tiene el ID de la otra y `formatear` pasa a hora de
> Madrid); la web mira `esSolicitud > 0` (nº de solicitudes no rechazadas), no `tiposSolicitud`; la columna Tipo pasa de 90 a 110;
> el aviso lleva el ID nuevo con `AccionReversible.texto` como función; la rama sale de `main` y se junta con la 1.6.0 al final.

## Por qué

Al asignar, a veces se elige el tipo equivocado: una reparación que era glass, o al revés. Hoy la única salida es borrar la
asignación y crear otra del tipo bueno con el mismo técnico. Así se pierde la fecha de asignación, y con ella el sitio en la
cola y en la carga. También se pierden el comentario, el urgente y lo que el técnico tuviera a medias.

## Cómo está hecho hoy

- Reparación, glass y pulido comparten la tabla `Reparacion`. El tipo **va en el prefijo del ID**: `A…` reparación, `AG…`
  glass y `AP…` pulido. Al cerrarse pasan a `R…`, `G…` y `P…` (`ReparacionDAO.resultPrefix`, `nextId`).
- Las dos altas son casi iguales (`insertarAsignacion` / `insertarAsignacionGlass`). La única diferencia de datos es
  `ES_CHASIS`, que solo cuenta en las reparaciones.
- Cambiar el tipo es, por tanto, **cambiar la clave primaria**, no un campo. Apuntan a ella `Reparacion_borrador`
  (`ON DELETE CASCADE`), `Reparacion_componente` (`fk_rc_reparacion`, sin cascada) y `Reparacion.ID_REP_ANTERIOR`.
  Ninguna tiene `ON UPDATE CASCADE`.

## Enfoque elegido

El servidor, **en una sola transacción**, crea la asignación del otro tipo con los mismos datos, le pasa lo que colgaba de la
vieja y borra la vieja.

Descartados:
- **Renombrar la clave en el sitio** (`UPDATE … SET ID_REP`): las claves ajenas no tienen `ON UPDATE CASCADE`, y la web y el
  log usan el ID como referencia.
- **Que la web borre y cree** con los endpoints de hoy: no es atómico (puede quedarse a medias) y pierde la fecha.

## La regla

Se puede cambiar una asignación **abierta** (`FECHA_FIN` nula) de reparación (`A…`, sin `AG` ni `AP`) a glass, o de glass
(`AG…`) a reparación. **Nunca un pulido.**

**No se deja** (409 con el motivo) en estos casos, comprobados en este orden:

| # | Caso | Cómo se mira | Motivo |
|---|---|---|---|
| 1 | Está «por cerrar» | `POR_CERRAR = TRUE` | «Está «por cerrar»: el técnico ya lo dio por terminado.» |
| 2 | Tiene solicitud de pieza | alguna fila de `Reparacion_componente` con `ES_SOLICITUD = 1` y `ESTADO_SOLICITUD <> 'RECHAZADA'` | «Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.» |
| 3 | Glass ya entregada | `AG…` con `ENTREGADO_AT` o `ID_REP_ABRIR` no nulos | «La glass ya está entregada (dd/MM HH:mm).» |
| 4 | Ya hay una del otro tipo | otra asignación abierta del mismo IMEI con el prefijo de destino (`A` sin `AG`/`AP`, o `AG`) | «Este móvil ya tiene una glass abierta (AG…).» / «… una reparación abierta (A…).» |
| 5 | Viene de una incidencia | `ID_REP_ANTERIOR` no nulo | «Viene de una incidencia de R…/G…: su tipo lo marca el trabajo original.» |

El 5 no salió en el prototipo: se añadió al revisar el diseño. Las incidencias van por tipo: `marcarIncidenciaYAsignar` crea
`AG` desde una `G` y `A` desde una `R`, y `borrarIncidenciaPorImei` busca por categoría. Una reasignación de incidencia con el
tipo cambiado dejaría de encontrarse al borrar la incidencia.

## Qué se conserva

La nueva lleva el **ID nuevo** (`nextId("A")` o `nextId("AG")`, el siguiente libre del día) y copia de la vieja:

- `IMEI`, `ID_TEC`, `ID_TEC_ASIGNA` (quién asignó), `COMENTARIO_ASIGNACION` y `URGENTE`;
- `FECHA_ASIG`: **la original**, para que no pierda su sitio en la cola ni en la carga;
- `ES_CHASIS` **tal cual**. En una glass la marca no se ve ni cuenta: `CargaTecnicos.sumarDesglose` mira antes el tipo,
  `BadgeTipo` la pinta solo en reparación y el menú solo la ofrece en reparación. Se queda «dormida» y vuelve sola si la
  asignación pasa otra vez a reparación. Imad: «el cambio ha de poder ser reversible en ambos sentidos siempre».

Y se **mueven** al ID nuevo (`UPDATE … SET ID_REP = nuevo WHERE ID_REP = viejo`):

- el borrador del modal (`Reparacion_borrador`): lo que el técnico tenga a medias se va con la asignación (Imad: «con borrador
  no [bloquear]»);
- las filas que queden en `Reparacion_componente`: solo pueden ser solicitudes rechazadas o ya servidas (`ES_SOLICITUD = 0`),
  porque las vivas bloquean (caso 2). Se mueven para no perder el historial y porque la clave ajena impide borrar la vieja
  con ellas dentro.

**No cambia:** el estado del teléfono (no es una asignación nueva, así que no hay `resetRevisionAlAsignar`), la urgencia
del resto de asignaciones del móvil ni nada de lo ya cerrado.

Lo que el técnico ya guardó como terminado desde esa asignación (filas `R…` hechas con «guardar fila» mientras sigue abierta)
**sigue siendo reparación**: son trabajos cerrados y no cuelgan de la asignación.

## Servidor

- **`PATCH /api/reparaciones/asignaciones/{idRep}/tipo`**, rol `LOGISTICA`, como el resto de escrituras de Asignaciones.
  - Cuerpo `CambiarTipoAsignacionRequest { tipo: "REPARACION" | "GLASS", updatedAt }`.
  - Respuesta `CambiarTipoAsignacionRespuesta { idRep }` con el ID nuevo.
  - Si se pide el tipo que ya tiene: 409 «Ya es reparación / glass». Pulido, cerrada o inexistente: 404 «Recurso no
    encontrado».
- **`ReparacionDAO.cambiarTipoAsignacion(idRep, tipoDestino, updatedAt)`**, `@Transactional`:
  1. `SELECT … FROM Reparacion WHERE ID_REP = ? AND FECHA_FIN IS NULL FOR UPDATE`. Si no está, o es `AP`: 404.
  2. Si `UPDATED_AT` no cuadra (truncado a segundos, como `actualizarAsignacion`): 409 «Dato modificado por otro usuario».
  3. Los cinco bloqueos, en orden. El primero que salte da el 409 con su motivo.
  4. `nextId(prefijo destino)` y `INSERT` con los campos de «Qué se conserva». `UPDATED_AT` lo pone la base.
  5. Mover `Reparacion_borrador` y `Reparacion_componente` al ID nuevo.
  6. `DELETE FROM Reparacion WHERE ID_REP = viejo`.
  7. Devolver el ID nuevo.
- **Log:** `CAMBIAR_TIPO_ASIGNACION` con `ID_REP: viejo → nuevo, IMEI, TECNICO`, y `, CHASIS: true` si lleva la marca.
- **Concurrencia:** el `FOR UPDATE` sobre la fila vieja y el de `nextId` serializan con `guardarFilaIndividual` (que también
  bloquea la asignación) y con el borrado. Si el técnico cierra justo antes, la fila ya no está abierta: 404. Si la cierra
  justo después, va contra el ID viejo, que ya no existe, y le sale el 409 de hoy, «La asignación ya fue eliminada,
  completada o reasignada a otro técnico».

## Web

- **Columna Tipo** (`asignaciones/columnas.tsx`): pasa a ser `CeldaTipoConectada`, un desplegable con **aspecto de píldora
  del tipo con flecha** (azul «Reparación» y verde «Glass», los colores de `TIPO_TRABAJO`). Con chasis, «Chasis» sigue debajo
  como hoy. Imad eligió la píldora frente al navy del técnico, para seguir leyendo el tipo de un vistazo.
  - `ComboNavy` gana un aspecto `'tipo'` que pinta el disparador con las clases del tipo elegido. La lista, el teclado y el
    `onOpenChange` (que congela el sondeo, D4) son los de siempre.
  - **Pulido:** la píldora de siempre, sin desplegable.
  - **Sin `LOGISTICA` (solo lectura):** la píldora de siempre, igual que el técnico se ve en texto plano.
- **Motivo del bloqueo**, en una función pura `motivoNoCambiaTipo(fila)` (en `asignaciones/`), calculado con lo que ya trae la
  fila: `porCerrar`; `tiposSolicitud` no nulo (el servidor lo rellena con las solicitudes no rechazadas, `TIPOS_SOL`; no vale
  `estadoSolicitud`, que solo trae la primera y pone las rechazadas antes que las gestionadas); `entregadoAt` en una glass; `glassAbierta`
  en una reparación o `normalAbierta` en una glass; `idRepAnterior`. Mismo orden y mismos textos que el servidor. Si hay
  motivo, la otra opción sale **apagada** y el motivo debajo, en ámbar. El servidor lo vuelve a comprobar siempre: la web
  solo avisa antes.
- **Al elegir:** `useCambiarTipo` (en `asignaciones/api.ts`) con el aviso con «Deshacer» de la página
  (`useAccionConDeshacer`, 8 s):
  - texto «A20261214_1 pasada a glass: ahora es AG20261214_4»;
  - **sin pintado optimista**, porque el ID cambia: se espera la respuesta y `onSettled` recarga la lista;
  - **Deshacer** = otro cambio de tipo sobre el ID nuevo: saca el siguiente ID libre del día, que puede ser el mismo de
    antes si la asignación era de hoy y la última del día (`A…_7` → `AG…_3` → Deshacer → `A…_7`), o uno nuevo si entre
    medias se asignó otra. Antes de mandarlo, relee
    la fila nueva de la caché, como `filaParaDeshacer` en `CeldaTecnicoConectada`, para llevar su `updatedAt`. Si no la
    encuentra, avisa en vez de deshacer.
  - Si el servidor dice que no (409 o 404), sale su mensaje en el aviso de error de la página y la lista se recarga.
- **CSV** (`asignaciones/csv.ts`): la columna Chasis dice «Sí» solo en las reparaciones, para que una glass con la marca
  dormida no salga como chasis.
- **Pendientes del técnico:** nada. El trabajo pasa solo de «Reparaciones» a «Glass» (o al revés) en la siguiente recarga.
- **Número:** 1.7.0 en `package.json` y en el `pom.xml` del servidor.

**En el móvil:** es el mismo desplegable en la celda. `ComboNavy` abre la lista en una capa por encima (`Popover`), así que no
se corta dentro de la tabla con scroll horizontal. No añade anchos fijos nuevos: la columna Tipo mantiene su `size` (90) y, si
«Reparación ▾» no cabe, se sube el `size` de la columna, que no es un ancho de CSS. La prueba visual de escritorio
(`tests/local/escritorio-intacto.spec.ts`, que llega con la 1.6.0; esta versión se monta encima) dará diferencia **solo en Asignaciones**, a propósito: se revisa la captura y se
renueva la referencia de esa pantalla.

## Qué no entra

- El cliente JavaFX (retirado el 05/10).
- Cambiar desde o hacia pulido.
- Cambiar el tipo de trabajos ya cerrados (`R…`/`G…`).
- Asegurar el ID de antes al deshacer (sale el siguiente libre del día: a veces coincide, pero no se busca).

## Pruebas

**Servidor** (`ReparacionDAO` con `JdbcTemplate` simulado, controlador con roles; no hay base de datos de pruebas: el SQL
real y la concurrencia se prueban en preprod con la E2E):
- `A` → `AG` y `AG` → `A`: el ID nuevo es el siguiente libre del día y se copian fecha, técnico, quién asignó, comentario,
  urgente y chasis.
- Chasis de ida y vuelta: `A` con chasis → `AG` → `A` vuelve con `ES_CHASIS = TRUE`.
- El borrador y las solicitudes rechazadas pasan al ID nuevo; la vieja no existe.
- Cada bloqueo da 409 con su motivo y no cambia nada (ni ID nuevo, ni borrado, ni log).
- `updatedAt` viejo: 409. Pulido, cerrada o inexistente: 404. Mismo tipo: 409.
- Sin `LOGISTICA`: 403. El log `CAMBIAR_TIPO_ASIGNACION` sale con el viejo y el nuevo.
- `OpenApiContractTest` con el endpoint nuevo, y regenerar `schema.d.ts` en la web.

**Web** (Vitest):
- `motivoNoCambiaTipo`: cada caso, el orden y sin motivo.
- `CeldaTipoConectada`: abre, cambia, apaga la opción con su motivo, aviso y deshacer (con MSW).
- `columnas` / `admin.test.tsx`: pulido y solo lectura con píldora sin desplegable.
- `csv`: glass con chasis dormido → «No».

**Preprod:** E2E con datos creados por API y limpieza al final (nunca en prod). Asignar `A` con chasis → pasar a glass → ver
que sale en Glass del técnico → volver a reparación → «Chasis» de nuevo. Y un caso bloqueado (por cerrar).

## Documentación («hecho»)

- Nuevo `docs/modulos/taller-asignaciones.md`, genérico: tipos y prefijos, ciclo de una asignación y cambio de tipo, con un
  diagrama Mermaid de estados (`A`/`AG` abierta → cambio de tipo → cerrada `R`/`G`).
- Ficha `docs/decisiones/` «Cambiar el tipo = crear y borrar en una transacción, no renombrar la clave».
- CHANGELOG y novedades de la 1.7.0.
