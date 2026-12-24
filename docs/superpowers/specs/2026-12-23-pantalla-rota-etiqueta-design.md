# Pantalla rota como etiqueta del IMEI — diseño

Fecha: 23/12/2026 · Estadísticas, subproyecto 2 de 7. **Sustituye** a la parte de «Pantalla rota» de
[`2026-12-21-captura-taller-design.md`](2026-12-21-captura-taller-design.md) (la línea del formulario de glass). Decidido con
Imad el 23/12, sin prototipo: él prueba el flujo a mano en preprod.

## 1. Por qué

Con la versión del 21/12 el de glass marcaba la pantalla en el formulario y la marca se guardaba en su asignación al terminar.
En la práctica no sirve:

- Si la pantalla está rota, el glass no se hace: el de glass no puede «terminar» con solo la marca.
- Lo normal es que logística **borre** esa asignación de glass, y la marca se iría con ella.
- El técnico de la reparación del mismo IMEI no se entera, y le sale «+ Cerrar» cuando el teléfono vuelve.

## 2. Qué se hace

La pantalla rota es una **etiqueta del IMEI**, como «marcar entregado a glass»:

1. El de glass la pone desde el menú de su asignación de glass: **«Pantalla rota en glass»** o **«Pantalla rota al abrir»**.
2. La etiqueta sale en **todas las asignaciones abiertas del IMEI** (la de glass y la de reparación), en Pendientes, en
   Asignaciones y en el formulario de la reparación. Si aún no hay reparación, la marca espera en el IMEI y sale en la
   siguiente asignación.
3. Logística la ve en Asignaciones (también con el filtro «Pantalla rota») y **borra la asignación de glass** con el
   «Eliminar» de siempre. La marca sigue en el IMEI.
4. El técnico de la reparación ve la etiqueta y pone pantalla nueva. Al guardar una reparación del IMEI con una pieza de
   pantalla, **la marca se cierra sola** y cuenta como rotura (subproyecto 3).
5. Si fue un error, logística quita la marca en cualquier momento.

## 3. Reglas

- **Una marca abierta por IMEI** como mucho. Tipos: `GLASS` («en glass») y `ABRIR` («al abrir»).
- **A quién se carga**, fijado al poner o cambiar la marca, a partir de la AG abierta más antigua del IMEI (la de la
  asignación si es una AG):
  - `GLASS` → el técnico de esa AG (`ID_TEC`);
  - `ABRIR` → quien firmó la entrega a glass de esa AG (`ENTREGADO_POR`);
  - sin AG abierta, o `ABRIR` sin entrega → nadie (`NULL`).
- **Quién la toca** (poner, cambiar, quitar):
  - **técnico**: solo desde **su** asignación de glass abierta (AG cuyo `ID_TEC` es el suyo);
  - **logística y admin**: desde cualquier asignación abierta del IMEI, de reparación (`A…`) o de glass (`AG…`), en cualquier
    momento;
  - pulidos (`AP…`) y asignaciones cerradas: no (422).
- **Cambiar el tipo** recalcula a quién se carga. Poner el mismo tipo que ya tiene no cambia nada ni deja log.
- **Quitar** no borra la fila: pasa a `QUITADA` con quién y cuándo.
- **Cierre**: al guardar una reparación `R…` del IMEI con una pieza cuyo código (`Componente.TIPO`) empieza por `lcd`
  (nueva **o reutilizada**; mayúsculas o minúsculas igual), la marca abierta pasa a `CERRADA` con esa `R…` y la hora. Es lo
  mismo que las estadísticas ya llaman «Pantalla» (`Tareas.dePieza`).
- **Log** (`Log_Actividad`, acción `PANTALLA_ROTA`) en cada cambio, con IMEI, asignación y «antes → después» (`sin marca`,
  `rota en glass`, `rota al abrir`, `cerrada por R…`).

## 4. Datos

Tabla nueva `Pantalla_rota` (una fila por marca; las cerradas y quitadas se quedan como rastro):

| Columna | Tipo | Qué |
|---|---|---|
| `ID_PR` | INT AUTO_INCREMENT PK | |
| `IMEI` | VARCHAR(15) NOT NULL, índice | |
| `TIPO` | ENUM('GLASS','ABRIR') NOT NULL | |
| `ID_TEC_CARGADO` | INT NULL, FK `Tecnico` | a quién se carga |
| `ID_USU_PUESTA` | INT NULL, FK `Usuario` ON DELETE SET NULL | quién la puso o cambió por última vez |
| `PUESTA_AT` | DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP | |
| `ESTADO` | ENUM('ABIERTA','CERRADA','QUITADA') NOT NULL DEFAULT 'ABIERTA' | |
| `ID_REP_CIERRE` | VARCHAR(30) NULL | la `R…` que puso la pantalla |
| `CERRADA_AT` | DATETIME NULL | |
| `ID_USU_QUITADA` | INT NULL, FK `Usuario` ON DELETE SET NULL | |
| `QUITADA_AT` | DATETIME NULL | |
| `IMEI_ABIERTA` | VARCHAR(15) GENERATED ALWAYS AS (IF(ESTADO = 'ABIERTA', IMEI, NULL)) STORED, UNIQUE | garantiza una abierta por IMEI |

Las columnas `PANTALLA_ROTA` y `PANTALLA_ROTA_TEC` de `Reparacion` (versión del 21/12) **se quitan**: nunca llegaron a
producción; en preprod se borran en el P1.

## 5. API

- `PUT /api/reparaciones/asignaciones/{idRep}/pantalla-rota`, cuerpo `{ "tipo": "GLASS" | "ABRIR" | null }` → 204.
  Pone, cambia o quita (`null`) la marca abierta del IMEI de esa asignación, con las reglas de §3. 404 si la asignación
  no existe; 422 si es un pulido o está cerrada; 403 si un técnico no es el dueño de esa AG o no es una AG.
- `ReparacionResumen` lleva `pantallaRota: 'GLASS' | 'ABRIR' | null` (la marca abierta del IMEI) en las listas de
  asignaciones abiertas (reparación y glass), en Pendientes y en `GET /asignaciones/{idRep}`.
- Se quitan las rutas de la versión del 21/12: `GET`/`PATCH /asignaciones/{idRep}/pantalla-rota` y
  `GET`/`PATCH /{idRep}/pantalla-rota`.
- Los avisos en directo existentes de asignaciones se disparan al cambiar la marca, para que las listas se refresquen.

## 6. Pantallas

- **Etiqueta** «P.rota glass» / «P.rota taller» (cambiado en la prueba de preprod, Imad 23/12: antes «Pantalla rota · en
  glass / al abrir» en azul), en **lila suave** (`fila-parcial`): ni el azul de la fila seleccionada ni rojo, junto a las otras etiquetas de la fila o tarjeta («Urgente», «Llegó…»):
  - Pendientes (pestañas Reparaciones y Glass), escritorio y móvil;
  - Asignaciones (escritorio);
  - formulario de la reparación, bajo la cabecera.
- **Menú del técnico de glass** (clic derecho en el escritorio y «⋯» en el móvil, los dos salen de `opcionesPendiente`),
  solo en su asignación de glass:
  - sin marca: «Pantalla rota en glass» y «Pantalla rota al abrir»;
  - con marca: «Cambiar a rota al abrir» (o «… en glass») y «Quitar pantalla rota».
- **Menú de logística** en Asignaciones (`MenuAsignacion`), en reparaciones y glass (no en pulidos): las mismas opciones.
- **Filtro** «Pantalla rota» en la barra de filtros de Asignaciones.
- **Se quitan**: la línea «Pantalla rota» del formulario de glass, su guardado al terminar y su edición desde Historial.
- Los controles son los del ERP (menús contextuales y hoja «⋯» de siempre), sin `<select>` nativos.

**En el móvil:** Pendientes ya usa la hoja «⋯» con `opcionesPendiente`, así que las opciones salen igual; la etiqueta va en
la tarjeta, partiéndose en dos líneas si no cabe, sin anchos fijos (o con `max-md:`). Asignaciones en el móvil llega con la
1.19.0, que recogerá el menú y la etiqueta. El escritorio solo cambia por la etiqueta y las opciones nuevas: la prueba
visual del escritorio compara a 0 px las pantallas sin marca.

## 7. Fuera de alcance

- La pestaña «Calidad», las tasas de rotura y los puntos de una pantalla puesta por una rotura propia (subproyecto 3).
- Quitar «+ Cerrar» cuando hay marca abierta (la etiqueta ya avisa).
- Ver o editar marcas cerradas o quitadas (quedan en la tabla y en el log).

## 8. Pruebas

- Servidor: DAO (poner, cambiar, quitar, una abierta por IMEI, cierre con `lcd…` nueva y reutilizada, nada con otras
  piezas), controlador (permisos de §3, 404/422/403, log solo al cambiar), `ReparacionResumen.pantallaRota` en las listas,
  contrato OpenAPI.
- Web: opciones de menú por caso, etiqueta en tarjeta, fila y formulario, filtro, que la línea del formulario de glass ya
  no exista.
- E2E en preprod (`pantalla-rota.spec.ts` rehecha): el de glass marca desde su menú → la etiqueta sale en la asignación de
  reparación del IMEI → logística cambia y quita → se vuelve a marcar, se guarda una reparación con pantalla y la marca se
  cierra. Datos por la API y limpieza al acabar.
- Imad: el flujo a mano en preprod.

## 9. Versión

Rama `dev_captura_taller` (servidor y web), `docs_captura_taller` (raíz). Número: el siguiente libre al fusionar (la 1.18.2
de la carga va delante; previsiblemente **1.18.3**). Migración aditiva: crear la tabla (en preprod, además, quitar las 2
columnas de la versión del 21/12).
