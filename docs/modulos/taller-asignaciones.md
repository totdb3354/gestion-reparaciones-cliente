# Módulo «Asignaciones» (Reparaciones › Asignaciones)

Este documento cuenta el módulo tal como está en la **1.11.0**: la 1.7.0 añadió el cambio de tipo reparación ↔ glass y la 1.11.0 la carga sobre el horario de cada técnico. El porqué del
cambio de tipo está en el spec `superpowers/specs/2026-12-14-cambiar-tipo-asignacion-design.md` y en la decisión
`decisiones/2026-12-14-cambiar-tipo-crear-y-borrar.md`.

Los nombres de este documento son de ejemplo («Técnico 1»).

## 1. Qué es

La lista de **trabajos abiertos del taller**: reparaciones, glass y pulidos que ya tienen técnico y todavía no se han cerrado.

- La gestiona el rol **Logística** (y el Admin, que lo incluye): asigna, reasigna, cambia comentario, urgencia o técnico,
  cambia el tipo y borra.
- El técnico ve su parte en «Pendientes» y, cuando termina, cierra el trabajo desde allí.
- Sin Logística, la lista es de solo lectura.

## 2. Tipos y prefijos

Reparación, glass y pulido comparten **la misma tabla `Reparacion`**. El tipo no es un campo: **va en el prefijo del ID**.

| Tipo | Abierta | Cerrada |
|---|---|---|
| Reparación | `A…` | `R…` |
| Glass | `AG…` | `G…` |
| Pulido | `AP…` | `P…` |

- Una asignación está **abierta** mientras `FECHA_FIN` es nula. Al cerrarse, el ID cambia de prefijo (`A…` pasa a `R…`).
- Reparación y glass se dan de alta casi igual. La única diferencia de datos es `ES_CHASIS`, que solo cuenta en reparación.
- Como el tipo está en la clave primaria, **cambiar el tipo es cambiar el ID**.

## 3. Ciclo de una asignación

```mermaid
stateDiagram-v2
    [*] --> Reparacion: asignar (A…)
    [*] --> Glass: asignar (AG…)
    Reparacion --> Glass: cambiar tipo (1.7.0)\nID nuevo AG…, misma fecha
    Glass --> Reparacion: cambiar tipo (1.7.0)\nID nuevo A…, chasis vuelve
    Reparacion --> CerradaR: el técnico cierra (R…)
    Glass --> CerradaG: el técnico cierra (G…)
    Reparacion --> [*]: borrar
    Glass --> [*]: borrar
```

El pulido (`AP…`) sigue su propio camino: se asigna, se cierra o se borra, pero **no cambia de tipo**.

## 4. Cambiar el tipo (1.7.0)

En la columna **Tipo**, Logística abre el desplegable de la píldora («Reparación ▾» azul, «Glass ▾» verde) y elige el otro tipo.
El servidor crea la asignación del tipo nuevo, le pasa lo que colgaba de la vieja y borra la vieja, **todo en una transacción**.

### Qué se conserva

| Dato | Qué pasa |
|---|---|
| `IMEI`, técnico, quién asignó, comentario, urgente | Se copian tal cual |
| `FECHA_ASIG` | **La original**: la asignación no pierde su sitio en la cola ni en la carga |
| `ES_CHASIS` | Se copia tal cual. En glass no se ve ni cuenta (queda «dormida») y vuelve sola si pasa otra vez a reparación |
| ID | **Nuevo**: el siguiente libre del día con el prefijo de destino |

### Qué se mueve al ID nuevo

- El **borrador** del técnico (`Reparacion_borrador`): lo que tenga a medias se va con la asignación.
- Las filas de `Reparacion_componente` que queden (solicitudes rechazadas o ya servidas), para no perder el historial.

No cambia: el estado del teléfono, la urgencia de otras asignaciones del móvil ni nada ya cerrado. Lo que el técnico guardó
como terminado desde esa asignación (filas `R…`) sigue siendo reparación.

### Cuándo no se deja

Solo se cambian asignaciones **abiertas** `A…` y `AG…`. Nunca un pulido ni un trabajo cerrado. Estos cinco bloqueos se
comprueban **en este orden** y el primero que salte da un 409 con su motivo. La web los calcula antes con lo que ya trae la
fila y deja la opción apagada con el motivo debajo, en ámbar; el servidor los vuelve a comprobar siempre.

| # | Caso | Texto |
|---|---|---|
| 1 | Está «por cerrar» | Está «por cerrar»: el técnico ya lo dio por terminado. |
| 2 | Tiene solicitud de pieza no rechazada | Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes. |
| 3 | Glass ya entregada (solo origen glass) | La glass ya está entregada. |
| 4 | Ya hay una abierta del tipo de destino para ese móvil | Este móvil ya tiene una glass abierta. / Este móvil ya tiene una reparación abierta. |
| 5 | Viene de una incidencia | Viene de una incidencia de `<ID anterior>`: su tipo lo marca el trabajo original. |

El caso 2 mira `ES_SOLICITUD = 1` y `ESTADO_SOLICITUD <> 'RECHAZADA'` (en la web, `esSolicitud > 0`). El caso 3 mira
`ENTREGADO_AT` o `ID_REP_ABRIR` no nulos. El caso 5 existe porque las incidencias se crean por tipo.

### Quitar una incidencia (papelera, 1.17.2)

La papelera de una asignación que viene de una incidencia quita **esa** incidencia (la de su `ID_REP_ANTERIOR`) y las
asignaciones abiertas que vienen de ella. Las demás asignaciones del mismo móvil no se tocan. Si el técnico la cierra en ese
momento, gana el cierre: la incidencia queda resuelta y en el historial. Si dos asignaciones abiertas vienen de la misma
incidencia, se borran las dos.

### Deshacer

Tras el cambio sale el aviso «`<ID viejo>` pasada a glass: ahora es `<ID nuevo>`» (o «… pasada a reparación: …») con
**Deshacer** durante 8 segundos. Deshacer es **otro cambio de tipo** sobre el ID nuevo: saca el siguiente ID libre del día
de su tipo, con la fecha de hoy. **Puede ser el mismo de antes** si la asignación era de hoy y la última del día (p. ej.
`A…_7` → `AG…_3` → Deshacer → `A…_7` otra vez), o uno nuevo si entre medias se asignó otra (o si la asignación era de otro
día). La fecha de asignación, el chasis, el comentario y el resto sí vuelven a ser los de siempre.

No hay pintado optimista: como el ID cambia, la web espera la respuesta y recarga la lista.

### Un formulario abierto con el ID viejo

Si el técnico tiene abierto el formulario de la asignación cuando le cambian el tipo, ese formulario sigue con el ID viejo:

- **Guardar fila y Terminar** responden 409 «La asignación ya fue eliminada, completada o reasignada a otro técnico». Como el
  ID viejo puede volver a usarse en otra asignación nueva (incluso de otro móvil del mismo técnico), desde la 1.7.0 esas dos
  comprobaciones miran también el **IMEI**: el ID, el técnico y el móvil tienen que cuadrar.
- **El borrador automático** también da ese 409 si el ID ya no existe. Si el ID se ha reutilizado para otra asignación del
  mismo técnico, el borrador podría pisar el de esa otra (el borrador no lleva IMEI). Es un caso raro y solo afecta al borrador.
- **Agotar pieza** no recibe el IMEI y no lo comprueba: en el mismo caso raro, la solicitud de pieza se apuntaría en la otra
  asignación. Riesgo conocido.

Basta con recargar: el trabajo sale con su ID nuevo.

### Ruta y registro

| Ruta (solo LOGÍSTICA) | Qué hace |
|---|---|
| `PATCH /api/reparaciones/asignaciones/{idRep}/tipo` | Cuerpo `{ tipo: "REPARACION" \| "GLASS", updatedAt }`. Respuesta `{ idRep }` con el ID nuevo |

| Error | Cuándo |
|---|---|
| 404 `Recurso no encontrado` | Pulido, cerrada o inexistente |
| 409 `Ya es reparación` / `Ya es glass` | Se pide el tipo que ya tiene |
| 409 `Dato modificado por otro usuario` | `updatedAt` no cuadra |
| 409 con el motivo | Uno de los cinco bloqueos |
| 422 `Tipo no válido` | Tipo nulo o `PULIDO` |

Queda en Logs la acción **`CAMBIAR_TIPO_ASIGNACION`**, con `ID_REP: <viejo> → <nuevo>, IMEI, TECNICO` y, si lleva la marca,
`, CHASIS: true`.

**Otros detalles:** el CSV marca «Sí» en Chasis solo en reparaciones, para que una glass con la marca dormida no salga como
chasis. En el móvil es el mismo desplegable en la celda, en una capa por encima de la tabla; la columna Tipo sube su tamaño de
90 a 110 sin anchos fijos de CSS nuevos.

## 4b. La carga de cada técnico y su horario (1.11.0)

El panel de carga mide el trabajo abierto de cada técnico como fracción de una jornada de 9 h (los topes de 8 reparaciones,
17 glass y 20 pulidos se midieron sobre 9 h netas). Desde la 1.11.0 el % va sobre **las horas de hoy de ese técnico**:

`% = fracción de 9 h × 9 / horas de hoy × 100`

Las horas salen de su horario (Gestión › Usuarios, ver [usuarios-y-roles.md](usuarios-y-roles.md)); sin horario propio, del
taller, y entonces el % es el de siempre. Quien hoy no tiene franja sale como **«no trabaja hoy»**; quien tiene horario
propio lleva en la burbuja de la fila la línea de su jornada de hoy. Desde la 1.20.0, RENDIMIENTO y ADMIN pueden marcar otra salida
para hoy («Sale hoy a las…») y el panel usa esas horas; la glass automática, no
([rendimiento-y-carga.md](rendimiento-y-carga.md) §2.8 y §2.9).

La **glass automática** elige al técnico con menos `carga de 9 h × 40 / sus horas semanales`. Con el horario del taller (40 h)
elige igual que antes; uno con 0 h a la semana no entra.

Los horarios de hoy se leen una vez por petición, junto con las asignaciones abiertas. Si esa lectura falla, todos van con el
horario del taller: la carga no se cae por el horario.

**Desde la carga por puntos** el % del panel ya no sale de esas fracciones sino de los **puntos** (lo hecho hoy y lo que se
espera de lo asignado) sobre el **objetivo del mes de cada técnico** (sin objetivo, su nivel o la mediana); las fracciones de 9 h quedan para la glass automática y para cuando
el cálculo en puntos falla. Quien no viene hoy sale abajo como «Ausente» y la glass automática no le da nada. Todo en
[rendimiento-y-carga.md](rendimiento-y-carga.md).

## 4c. Solicitudes de pieza y pulidos en lote (1.17.2)

- **Qué solicitud enseña la fila** cuando hay varias: primero una pendiente, después una gestionada («Recibido») y solo si no hay
  otra, una rechazada. A igualdad, la más antigua.
- **Completar pulidos en lote** (`POST /api/pulidos/asignaciones/completar-lote`) es solo para técnicos y solo con sus pulidos. Es
  todo o nada: 422 si algún ID no es un pulido, 409 si alguno ya está completado o no existe, 403 si alguno es de otro técnico.
- **Avisos en directo:** guardar el borrador del formulario y calcular la predicción de glass no avisan a los demás.

## 4d. Pantalla rota, etiqueta del IMEI (1.18.1)

La pantalla rota no es una línea del formulario: es una **etiqueta del IMEI**, igual que «marcar entregado a glass». Spec:
[`2026-12-23-pantalla-rota-etiqueta-design.md`](../superpowers/specs/2026-12-23-pantalla-rota-etiqueta-design.md).

```mermaid
flowchart TD
    A[Técnico de glass: menú de su AG] -->|Pantalla rota en glass / al abrir| M[Marca abierta del IMEI]
    L[Logística: cualquier asignación abierta] -->|poner, cambiar o quitar| M
    M --> E[Etiqueta en la AG y en la A del IMEI<br/>Pendientes, Asignaciones, formulario]
    E --> B[Logística borra la AG: la marca sigue en el IMEI]
    B --> R[Técnico de la reparación pone pantalla nueva]
    R -->|guarda una R con pieza lcd…, nueva o reutilizada| C[Marca CERRADA con esa R<br/>cuenta como rotura]
    M -->|error: logística quita la marca| Q[Marca QUITADA]
```

- **Quién:** el técnico solo desde **su** AG abierta; logística y admin desde cualquier `A…` o `AG…` abierta. Pulidos y
  asignaciones cerradas: 422. Ruta `PUT /api/reparaciones/asignaciones/{idRep}/pantalla-rota` con `{tipo}` (`GLASS`, `ABRIR` o
  `null` para quitar).
- **Dónde se ve:** etiqueta lila «P.rota glass» / «P.rota taller» (taller = rota al abrir) en la columna Estado de Pendientes
  (Reparaciones y Glass, tarjeta en el móvil) y de Asignaciones, y en la cabecera del formulario. Asignaciones tiene el filtro
  «Pantalla rota» dentro del desplegable «Estado». El **Rastro del teléfono** (Teléfonos › IMEIs, solo si el IMEI está en NSYS)
  enseña cada marca: puesta (a quién se carga y quién la puso), cerrada con la `R…` y quitada.
- **A quién se carga:** `GLASS` al técnico de la AG; `ABRIR` a quien firmó la entrega a glass; sin AG o sin entrega, a nadie.
- **Datos:** tabla `Pantalla_rota`, una marca abierta por IMEI; las cerradas y quitadas quedan como rastro. Cada cambio deja
  `PANTALLA_ROTA` en el log.

**Decisión (23/12).** El 21/12 la marca iba en el formulario de glass y se guardaba en la asignación de glass al terminar.
No servía: con la pantalla rota el glass no se hace, logística suele borrar esa asignación (y la marca con ella) y el
técnico de la reparación no se enteraba. Por eso es una etiqueta del IMEI, que sobrevive al borrado de la asignación y la ven
todas las asignaciones abiertas.

## 5. Qué mirar si algo falla

| Síntoma | Qué mirar |
|---|---|
| «No se puede cambiar» y no se sabe por qué | El motivo en ámbar bajo la opción apagada; si la petición llegó, el 409 lleva el mismo texto |
| No se encuentra una asignación tras cambiarla | Es normal: **la asignación vieja ya no existe**. Buscar por el ID nuevo, que sale en el aviso |
| Hay que seguir la pista de un cambio | En Logs, `CAMBIAR_TIPO_ASIGNACION`: sale el ID viejo y el nuevo. Un segundo cambio (Deshacer) deja otra línea con el ID nuevo como origen |
| «La asignación ya fue eliminada, completada o reasignada a otro técnico» | El técnico cerró o se cambió justo después con el ID viejo. Recargar la lista y trabajar con el ID nuevo |
| «Dato modificado por otro usuario» | Alguien tocó la fila a la vez. Se recarga sola; repetir el cambio |
| Una glass sale con chasis en otro sitio | La marca queda dormida a propósito; solo cuenta en reparación |

## 6. Pruebas

- Servidor: `ReparacionDAO` con `JdbcTemplate` simulado (ida y vuelta, chasis, borrador y solicitudes rechazadas movidos,
  cada bloqueo, todas las lecturas con `FOR UPDATE`), controlador con roles, el borrador sobre un ID que ya no existe (409) y
  `OpenApiContractTest`. No hay base de datos de pruebas: el SQL real y la concurrencia se prueban en preprod con la E2E.
- Web (Vitest): `motivoNoCambiaTipo`, `CeldaTipoConectada` (con MSW), `columnas`, `csv`.
- Preprod: E2E `cambiar-tipo.spec.ts`, con datos creados por API y limpieza al final.
