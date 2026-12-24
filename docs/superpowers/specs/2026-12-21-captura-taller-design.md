# Captura en el taller: pantalla rota en glass (sin número)

> **SUSTITUIDA el 23/12/2026** por [`2026-12-23-pantalla-rota-etiqueta-design.md`](2026-12-23-pantalla-rota-etiqueta-design.md):
> la marca pasa a ser una etiqueta del IMEI que se pone desde el menú de la asignación, no una línea del formulario de glass.
> Esta versión llegó a preprod (22/12) pero no a producción.

Fecha: 21/12/2026 · Estadísticas, subproyecto 2 de 7 (ver [`2026-12-15-estadisticas-base-design.md`](2026-12-15-estadisticas-base-design.md)).
Ramas: `docs_captura_taller` en la raíz (worktree `wt/docs-captura-taller`); `dev_captura_taller` en servidor y web (sin crear).
Número: se reserva en `Apuntes/versiones.md` al programarla.
Prototipo aprobado: [`assets/2026-12-21-captura-taller-prototipo.html`](assets/2026-12-21-captura-taller-prototipo.html).

## Por qué

Para medir la rotura de pantallas (subproyecto 3, «Calidad») hay que saber **quién rompió cada pantalla**. Hoy el ERP solo lo
puede adivinar: lee «rota en glass» o «he roto la pantalla» en el texto libre de «Otras acciones», y si nadie lo escribe, no se sabe.

Quien lo ve de verdad es el técnico de glass: tiene la pantalla en la mano y sabe si se ha roto en su trabajo o si ya le llegó
rota al abrir el teléfono. Este paso le da **una forma de decirlo con un clic**. Solo se empieza a guardar el dato. Las tasas de
rotura y la pestaña «Calidad» llegan en el subproyecto 3.

| Decisión (Imad, 21/12) | |
|---|---|
| Qué se captura | Solo **cómo se rompió la pantalla**, en el formulario de glass: «Rota en glass» o «Rota al abrir» |
| Quién lo marca | El técnico de glass, que es quien ve si la rompió él o si se la entregaron rota |
| Obligatorio | No. Se puede terminar el glass sin tocarlo |
| «Rota en glass» | Se carga a quien hace ese glass |
| «Rota al abrir» | Se carga al **técnico que le entregó el teléfono** (la firma de la entrega a glass) |
| Formulario de reparación | No cambia. Los técnicos de reparación no ven nada nuevo |
| Aspecto | El del prototipo: «Pantalla rota» y dos botones, sin textos de ayuda ni «(opcional)», color azul como el resto del formulario |

**Descartado en el brainstorming (21/12):**

- **Motivo del cambio de pantalla** en la fila «Pantalla» del formulario de reparación (rota en el taller / llegó rota /
  estética / vuelve de cliente): Imad prefiere que lo diga quien hace el glass.
- **Estado «pendiente de pantalla»** (lista o etiqueta de teléfonos rotos aún sin pantalla nueva): no hace falta. Cuando se
  rompe una pantalla, se le pone otra, y si algún día hiciera falta, el ERP lo puede sacar de las reparaciones de pantalla de ese IMEI.
- **«Otro» elegido de una lista** en vez de texto libre: el 17/12, en la Carga por puntos, Imad decidió que el «otro» se lea
  del texto con palabras clave y sin desplegable. Se mantiene.

## Lo que ve el técnico de glass

En el **formulario de glass** (el que se abre desde Pendientes › Glass), entre las filas de piezas (Glass, Marco) y «Otras
acciones», una línea nueva:

```
Pantalla rota   [ Rota en glass ]  [ Rota al abrir ]
```

- Sin marcar, los dos botones son blancos con borde gris y letra azul, como el resto del formulario.
- Un clic marca uno: se pone azul oscuro (`azul-medio`) con letra blanca y una «×». Marcar el otro cambia la marca.
- Otro clic en el marcado, o en su «×», lo quita.
- No sale ningún texto de ayuda ni a quién se carga. Eso lo sabe el ERP.
- La marca se envía con **«Terminar asignación»**. Si antes se guardaron filas sueltas («✓ Guardar fila»), no pasa nada: la
  marca va con «Terminar» igualmente, aunque ya no queden filas por guardar.
- Al abrir el formulario, la línea **parte de la marca ya guardada** en la asignación (si «Terminar» solo mandó agotados y
  la asignación sigue abierta, o si falló después de guardar la marca). «Terminar» la manda **solo si cambió** respecto a
  la guardada, también para quitarla (`null`).
- La marca entra en el **borrador** del formulario, como lo demás: si se cierra sin terminar y se vuelve a abrir, sigue marcada.

**Al editar un glass desde Historial**, la línea sale con lo que se marcó y se puede cambiar o quitar. Se guarda con el
«Guardar» de la edición.

**En el móvil:** la misma línea, dentro del formulario de una columna, con «Pantalla rota» encima y los dos botones al
50 % del ancho y 44 px de alto (como los de «+ Nueva» / «↺ Reutilizada» del móvil). Va con la variante `movil` del componente
dentro de `VistaMovilFormulario` (el árbol aparte del móvil), sin anchos fijos; el escritorio no cambia en nada más.

## A quién se carga

Se decide **al guardar** y queda fijo:

| Marca | Se carga a |
|---|---|
| Rota en glass | El técnico de la asignación de glass (`AG.ID_TEC`) |
| Rota al abrir | Quien firmó la entrega a glass (`AG.ENTREGADO_POR`). Si la llegada la marcó el propio técnico de glass (porque lo abrió él), es él |
| Rota al abrir, sin entrega registrada | A nadie (`NULL`): en «Calidad» se verá como «sin entrega» |

Se fija al guardar porque, después de cerrar el glass, la rotura no debe cambiar de dueño sin que nadie la toque. Al editar
desde Historial se vuelve a calcular con la misma regla.

## Servidor

### Base de datos

La marca se guarda en la **asignación de glass** (la fila `AG…` de `Reparacion`). Es la única fila que hay una vez por cada
trabajo de glass: las `G…` son una por pieza y pueden ser varias o ninguna. Además, la `AG` ya lleva la firma de la entrega
(`ENTREGADO_POR`) y sigue en la tabla después de cerrarse (con `FECHA_FIN`).

```sql
ALTER TABLE Reparacion
    ADD COLUMN PANTALLA_ROTA     ENUM('GLASS','ABRIR') NULL AFTER ID_REP_ABRIR,
    ADD COLUMN PANTALLA_ROTA_TEC INT                   NULL AFTER PANTALLA_ROTA,
    ADD CONSTRAINT fk_rep_pantalla_rota_tec FOREIGN KEY (PANTALLA_ROTA_TEC) REFERENCES Tecnico (ID_TEC);
```

- Solo se rellenan en filas `AG…`. En las demás quedan siempre a `NULL`.
- `sql/migracion-captura-taller.sql`: vista previa (las dos columnas no existen), migración, comprobación. Es aditiva: el
  servidor anterior no las lee, así que la vuelta atrás es solo volver al código anterior (el `DROP` de las columnas va
  comentado en la cabecera). **No es idempotente** (el `ALTER` falla si ya está hecha) y el `ADD CONSTRAINT … FOREIGN KEY`
  puede copiar la tabla y bloquear la escritura en `Reparacion` unos segundos: se cronometra en preprod y se aplica sin
  actividad.
- `sql/crear_bd.sql` y `docs/schema.md` del servidor, al día.

### API

La marca va por **llamadas propias**, no dentro de `completa` ni del `PUT` de la edición: así se guarda también cuando
«Terminar» no llama a `completa` (solo agotados) y no toca las claves de idempotencia de esas escrituras. Poner un valor es
idempotente por sí mismo: un reintento deja lo mismo.

- `PATCH /api/reparaciones/asignaciones/{idRep}/pantalla-rota`, cuerpo `{ "pantallaRota": "GLASS" | "ABRIR" | null }`:
  la usa «Terminar asignación» del formulario de glass, **antes** de los agotados y de `completa`, solo si la marca cambió
  respecto a la guardada (`null` incluido: quitarla). Solo asignaciones `AG…` (otra cosa: **422**); 404 si no existe; mismas
  reglas de propiedad que `completa` (`PropiedadAsignacion.exigirTrabajoPropio` + `tecnicoEfectivo`). Responde **204**.
- `GET /api/reparaciones/asignaciones/{idRep}/pantalla-rota` (TECNICO o LOGISTICA, mismas reglas que el `PATCH` de la
  asignación): `{ pantallaRota, editable: true, idTecCargado }`. El formulario de glass parte de ella al abrir.
- `GET /api/reparaciones/{idRep}/pantalla-rota` (LOGISTICA, como la edición) de una fila `G…`: `{ pantallaRota, editable,
  idTecCargado }`. Sin su `AG` (datos antiguos): `{ null, false, null }`. Con una fila que no es `G…`: **422**.
- `PATCH /api/reparaciones/{idRep}/pantalla-rota` (LOGISTICA) de una fila `G…`: guarda la marca en su `AG` y recalcula a
  quién se carga. 422 si no es `G…` o no tiene `AG`. Responde **204**. La usa «Guardar cambios» de la edición, al final y solo
  si la marca cambió.
- **La `AG` de una fila `G`:** la asignación de glass del mismo IMEI y el mismo técnico que **empezó antes de que la `G` se
  terminara** (`AG.FECHA_ASIG <= G.FECHA_FIN`) y con la primera `FECHA_FIN` igual o posterior a la de la `G` (las filas `G`
  se guardan antes que el cierre de su `AG`, o a la vez); si no hay ninguna cerrada así, la que sigue abierta (asignación que
  espera una pieza solicitada). La cota de `FECHA_ASIG` hace que una `G` sin `AG` propia (añadida desde la edición, guardada
  antes de una reasignación, o antigua) no se enganche a una `AG` posterior: sale «no editable».
- `Log_Actividad`: `PANTALLA_ROTA` con «ID_REP, IMEI, antes → después» cada vez que la marca cambia.
- `api_contract` y `OpenApiContractTest` al día.

### Estadísticas y Carga por puntos

**No cambian en este paso.** La marca no da ni quita puntos: lo que hoy hace el ERP con el texto «rota en glass» de «Otras
acciones» (no contarlo como trabajo) sigue igual, y lo escrito se sigue leyendo. El subproyecto 3 leerá la marca y el texto.

Se avisa a la sesión de la Carga por puntos de que la marca existe, porque está reescribiendo cómo se lee el «otro».

## Web

- Componente nuevo `PantallaRota` en `src/modules/taller/formulario/`, entre las filas y `OtrasAcciones`, solo en modo
  `glass` y en `editar` cuando la `G` tiene su `AG` (`editable`).
- El estado del formulario (`estado.ts`) gana `pantallaRota: 'GLASS' | 'ABRIR' | null` con su acción `MARCAR_PANTALLA_ROTA`
  (un clic en el marcado lo quita). Entra en `hayCambiosSinGuardar` y en el borrador.
- `cargarNuevo`: en glass pide además, en silencio, `GET /asignaciones/{id}/pantalla-rota` (si falla, sin marca, como
  antes); la marca guardada es la de partida (`pantallaRota` y `pantallaRotaOriginal`). El borrador, si trae marca, gana.
- `useGuardado`: «Terminar asignación» llama al `PATCH` de la asignación antes de los agotados y de `completa` si la marca
  cambió respecto a la guardada (`null` incluido); con éxito, `PANTALLA_ROTA_GUARDADA` la deja como guardada, así un
  reintento tras un fallo de `completa` no repite el `PATCH`. «Guardar cambios» llama al `PATCH` de la `G` al final (si la
  marca cambió).
- `cargarEditar`: de una fila `G…`, pide además `GET /{idRep}/pantalla-rota` en el mismo `Promise.all` (en silencio: si
  falla, la línea no sale).
- Móvil: la variante `movil` del componente dentro de `VistaMovilFormulario` (árbol aparte), sin anchos fijos.
- Accesibilidad: los dos botones van en un `role="group"` con nombre «Pantalla rota» (`aria-labelledby`), sin cambio visual.
- `shared/api/schema.d.ts` regenerado.

## Despliegue

Orden: **migración → servidor → web**. La web nueva con el servidor viejo falla: el `PATCH` da 404/405 y «Terminar» falla a
quien marcó (el `GET` de la asignación falla en silencio). El servidor nuevo con la web vieja funciona (la marca no se pide).

## Fuera

- La pestaña «Calidad», las tasas de rotura y la regla «pantalla puesta por una rotura propia = 0 puntos» (subproyecto 3).
- Marcar la rotura desde el formulario de reparación o desde la lista de asignaciones.
- Que el técnico al que se le carga «Rota al abrir» lo vea o lo discuta (la idea del botón «esta rotura no es mía» va con la
  ficha del técnico, subproyecto 6).
- Cambiar los datos antiguos: lo escrito antes en «Otras acciones» se queda como texto.

## Pruebas

- **Servidor:** la regla de a quién se carga (en glass; al abrir con entrega de otro; al abrir con llegada propia; al abrir sin
  entrega); el `PATCH` de la asignación (propia, ajena, no `AG`, inexistente, quitar, sin ficha de técnico); el `GET` de la
  asignación (propia, ajena, no `AG`, inexistente); el `GET` y el `PATCH` de una `G` (con su `AG` cerrada, con la `AG`
  abierta, sin `AG`, fila que no es `G`); la cota de `FECHA_ASIG`; el log; contrato.
- **Web (Vitest):** marcar, cambiar, quitar con el mismo botón y con la «×»; la línea no sale en el formulario de reparación
  ni en la edición de una `R` ni de una `G` sin `AG`; borrador; la llamada en «Terminar» (también con solo agotados) y en la
  edición (solo si cambió); un cambio de la marca enseña «Guardar cambios» y pregunta al salir; en glass, la línea parte de
  la marca guardada, quitarla manda `null`, sin tocarla no hay `PATCH` y un reintento tras fallar `completa` no lo repite.
- **Escritorio:** la prueba visual de siempre a 0 px de diferencia (el formulario de glass no está entre las capturas; el de
  reparación no cambia).
- **Preprod (E2E, datos por API y limpieza):** glass con la llegada registrada por el propio técnico → «Rota al abrir» → la
  `AG` con `ABRIR` y él como cargado; editar desde Historial a «Rota en glass» → el técnico de glass; quitarla → `NULL`. Una
  `G` guardada desde la edición (sin asignación) con una glass posterior del mismo técnico e IMEI → no editable. Captura del
  móvil a 390 px sin desplazamiento lateral.
