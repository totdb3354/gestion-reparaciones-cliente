# Ventas · Simulador fase 2 · Entrega 2 («crear y editar») — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Con `ventas.simulador.escribir` encendido, logística crea pedidos de venta en el ERP («+ Nuevo pedido», «SKU × n») y edita
los suyos (añadir, quitar, cambiar complementos, cancelar); el ERP crea, inserta, borra y cambia las filas en «Registro actividad»
con una marca oculta en cada fila suya, con el turno de Order id de los scripts y sin escribir nunca en una fila equivocada.

**Architecture:** Igual que la entrega 1 (spec §3): las líneas de móvil siguen siendo `Pedido_fila` (canal `SIMULADOR`, reservan al
momento de crearse) y lo nuevo vive en `ventas`. Las filas de la hoja que crea el ERP se guardan en `Venta_fila` (una por fila: móvil
con su `ID_FILA`, o complemento con su cantidad), que es la **cola de estructura** (crear, borrar, cambiar G/H), separada de la cola
de celdas de la entrega 1 (`Venta_linea`: L, M, R). Cada fila del ERP lleva una **marca oculta** de Sheets (developer metadata
`erp-vfila=<ID_VFILA>`) que viaja con la fila; el escritor localiza las filas del ERP por su marca, nunca por número de fila guardado.
En cada pasada del volcador: primero la estructura (un `batchUpdate` por pedido, de abajo arriba), relectura y comprobación, y
después las celdas con la tabla recién leída.

**Tech Stack:** Java 17 + Spring Boot (JdbcTemplate, MariaDB, READ COMMITTED), API REST de Google Sheets v4 por HTTP (cuenta de
servicio de `nsys.drive.credenciales`, alcance `spreadsheets`), JUnit 5 + Mockito. Web: React + TypeScript, TanStack Query,
openapi-fetch, Vitest + Testing Library + msw.

**Spec:** `docs/superpowers/specs/2026-12-14-ventas-simulador-registro-design.md` (§2 decisiones 8-12, §5 tabla «Crear pedido /
Añadir línea / Quitar línea», §6 formulario y menú ⋮, §7 fallos «Marca perdida», «Otro script inserta filas», «Choque de Order id»).
Plan anterior: `2026-12-14-ventas-simulador-entrega1.md` (sus convenciones valen aquí).

## Global Constraints

- Ramas `dev_ventas_simulador` en servidor y web (worktrees `Documents/wt/servidor-ventas-simulador` y
  `Documents/wt/web-ventas-simulador`); la raíz, `docs_ventas_simulador_fase2`. Commits **sin** línea `Co-Authored-By`. Nada de
  merge a `main`, push ni tags sin el OK de Imad. A `main` no va nada hasta tener las tres entregas (un solo corte).
- Interruptor `ventas.simulador.escribir` (`false` por defecto). Apagado: **ningún** cambio respecto a la 1.5.5 (todo lo nuevo
  responde 409 `MSG_APAGADA` = «La fase 2 del Simulador está apagada», y no se lee ni escribe ninguna marca).
- Marca oculta: developer metadata con `metadataKey` = `erp-vfila`, `metadataValue` = el `ID_VFILA` en decimal, `visibility` =
  `PROJECT`, `location.dimensionRange` = `{sheetId, dimension: ROWS, startIndex: fila-1, endIndex: fila}`.
- El ERP solo crea, borra o cambia filas **de pedidos con `ORIGEN = 'ERP'`**, sin facturar (`FACTURADO_EN` nulo) y, para borrar o
  cambiar, de líneas **sin OK** (ni `OK_ERP` ni `OK_HOJA`). En el resto de pedidos sigue como la entrega 1 (L, M, R).
- Columnas que escribe el ERP en una fila nueva: las de `HojaEstructura.COLUMNAS_FILA_NUEVA`, fijadas en la **Task 0** (propuesta:
  A Order id, B línea de facturación y C forma de pago copiadas del último pedido del cliente en la ventana leída, D fecha de hoy como
  fecha de verdad `d/m/yyyy`, F cliente, G SKU, H cantidad). **Nunca** E (fecha de factura), I/J/K (precio e IVA, los pone el motor),
  L/M/R al crear, ni de la N en adelante.
- Al cambiar una fila: solo G y H. Al renumerar un pedido: solo A de sus filas marcadas.
- Inserciones y borrados de un mismo `batchUpdate` van **ordenados por fila de mayor a menor**, para que cada índice siga valiendo.
- Cada operación de estructura se decide con la hoja **recién leída en la misma pasada** (dentro de `CerrojoSimulador`) y se
  comprueba releyendo después; si no cuadra, no se da por hecha (spec §7).
- Nunca se registra en el log un id de hoja, un cliente ni un IMEI: solo clases de excepción, ids del ERP y cantidades.
- Móvil = `SincroSimulador.esMovil(sku)`; complemento = `SincroVentas.esComplemento(sku)` (`GLS24`, `GLS72`, `12M10`,
  `BoxIphoneSmall`, o empieza por `GLS`). Cualquier otro SKU se rechaza al crear o editar (400).
- Un SKU de móvil que el maestro no conoce para el canal `SIMULADOR` (`AceptaSku.para(Canal.SIMULADOR, sku) == null`) se rechaza
  (400 «El maestro no conoce el SKU X»): si no, nunca reservaría.
- «SKU × n»: un móvil × n = n líneas (n filas con H = 1); un complemento × n = **una** fila con H = n. 1 ≤ n ≤ 50.
- Migración aditiva nueva (`sql/migracion-ventas-simulador-e2.sql`, `IF NOT EXISTS`), copiada igual en `crear_bd.sql`, con su test.
- Rol `LOGISTICA` (`@PreAuthorize("hasRole('LOGISTICA')")`, ya en la clase del controlador).
- Textos de la web en español de España con «comillas latinas»; datos de tests inventados («Cliente Uno SL»); sin IMEIs reales en el
  repo (los E2E los piden por entorno).
- Regla del móvil: nada de anchos fijos sin `max-md:`; el formulario es un `Dialog` (ya a pantalla completa por debajo de 768 px);
  prueba visual de escritorio a 0 píxeles de diferencia en las vistas que ya existían.
- Sin número de versión: se pone al programar el corte.

## Decisiones al planificar (21/12, sobre la spec)

1. **Cola de estructura en `Venta_fila`** (spec §8 decía `Venta_volcado`): una fila por fila de la hoja creada por el ERP, con su
   estado deseado. Idempotente como `Venta_linea`: el volcador siempre lleva la hoja al último estado deseado.
2. **Marca oculta solo en las filas que crea el ERP.** Las filas de otros pedidos se siguen localizando por huella (entrega 1). Para
   las filas del ERP, el plan de celdas (`PlanVolcado`) y la lectura usan la marca cuando la hay.
3. **Pedido nuevo: filas insertadas debajo de la última fila con datos** (`insertDimension` + `updateCells` + marca en el mismo
   `batchUpdate`), no `appendCells`: así la marca se crea en la misma petición. Si otro script escribe a la vez, `insertDimension`
   desplaza su fila: no se pisa nada.
4. **Línea añadida a un pedido ya en la hoja:** antes de su primera fila de complemento (`esComplemento`), o detrás de su última fila.
   Después se comprueba que la fila de encima o la de debajo es del mismo pedido; si no, se borra y se reintenta.
5. **Order id:** al crear, `max(mayor Order id numérico de la última lectura, mayor ORDER_ID numérico de Venta_pedido) + 1`. Al
   escribir, si ese número aparece en la columna A en filas sin marca del ERP, se pasa al siguiente libre **antes** de escribir; si
   aparece después (choque en el mismo segundo), se renumeran las filas propias. En los dos casos el pedido guarda
   `NUMERO_CAMBIADO_DE` y la web avisa «Número cambiado de 6606 a 6607».
6. **El lector no cierra filas del ERP que aún no están en la hoja** (`Venta_fila` en `CREAR`) y empareja las filas con marca
   directamente con su `ID_FILA`.
7. **Editar** = añadir líneas, quitar líneas sin OK y cambiar SKU o cantidad **de complementos**. El SKU de un móvil no se cambia: se
   quita y se añade otro (así la reserva se suelta y se vuelve a pedir por el camino de siempre). **Cliente y fecha fijos** tras crear.
8. **Quitar una línea** que aún no está en la hoja (`CREAR`): se borra en el ERP sin tocar la hoja. Si ya está: pasa a `BORRAR` y el
   volcador borra la fila. En los dos casos la `Pedido_fila` del móvil se cierra (`cerrarSimulador`) y su reserva la suelta la pasada.
9. **Cancelar pedido** = quitar todas sus líneas sin OK; si no queda ninguna, el pedido pasa a `CANCELADO_EN` y deja de verse.
10. **Catálogo del formulario:** sugerencias = SKUs del canal `SIMULADOR` vistos en `Pedido_fila` en los últimos 180 días + los
    complementos; la validación de verdad la hace el servidor al guardar (decisión de arriba). Clientes = `Venta_pedido.CLIENTE`
    distintos, sin los excluidos; se puede escribir uno nuevo.

## Estructura de ficheros

**Servidor** (`J` = `src/main/java/com/reparaciones/servidor`, `T` = `src/test/java/com/reparaciones/servidor`):

| Fichero | Qué hace |
|---|---|
| `sql/migracion-ventas-simulador-e2.sql` (nuevo) | Tabla `Venta_fila`; columnas nuevas de `Venta_pedido` |
| `sql/crear_bd.sql` | Lo mismo |
| `J/ventas/VentaFila.java` (nuevo) | Record de una fila de `Venta_fila` + enum `EstadoFila` |
| `J/ventas/VentasDAO.java` | SQL de `Venta_fila` y del alta, renumeración y cancelación de pedidos |
| `J/ventas/HojaEstructura.java` (nuevo) | Cliente de Sheets: buscar marcas y aplicar operaciones de estructura |
| `J/ventas/OpHoja.java` (nuevo) | Operaciones de estructura (sealed: `Insertar`, `Borrar`, `Cambiar`, `Renumerar`) |
| `J/ventas/PlanEstructura.java` (nuevo, puro) | Decide qué operaciones hacer y comprueba el resultado |
| `J/ventas/Volcador.java` | Fase de estructura antes de la de celdas; celdas de filas del ERP por marca |
| `J/ventas/PlanVolcado.java` | Acepta el mapa `idFila → fila` de las marcas |
| `J/pedidos/ParticipanteSimulador.java` | `filasMarcadas(...)` y `protegidas()` |
| `J/pedidos/SincroSimulador.java` | Paso 0 (marcadas) y protección de las filas `CREAR` |
| `J/pedidos/LecturaSimulador.java` | Pasa marcas y protegidas al plan |
| `J/ventas/SincroVentas.java` | Implementa lo nuevo del participante; guarda el mayor Order id leído; adopta G/H de las filas del ERP |
| `J/ventas/AltaPedidos.java` (nuevo) | Crear, editar, quitar línea y cancelar (transaccional) |
| `J/ventas/VentasSimuladorController.java` | Endpoints nuevos y vistas ampliadas |
| `J/ventas/PeticionPedidoVenta.java`, `LineaPedidoVenta.java`, `CatalogoVentas.java` (nuevos) | Cuerpos y respuestas |

**Web** (`src/modules/telefonos/pedidos/simulador/`):

| Fichero | Qué hace |
|---|---|
| `api.ts` | Hooks nuevos (crear, editar, quitar línea, cancelar, catálogo, clientes) |
| `formularioVenta.ts` (nuevo, puro) | Líneas del formulario, validación y cuerpo de la petición |
| `TablaLineasVenta.tsx` (nuevo) | Tabla SKU × cantidad con ✕ y «+ Añadir línea» |
| `PedidoVentaDialog.tsx` (nuevo) | «Nuevo pedido» / «Editar pedido N» sobre `DialogoPedidoBase` |
| `VistaSimulador.tsx`, `CabeceraPedidoVenta.tsx`, `LineasPedidoVenta.tsx` | Botón, menú ⋮, ✕ por línea, estado «por crear», aviso de número |

---

## Task 0: Puerta — cómo es una fila del Registro (lo hace el controlador, no un subagente)

**Files:** ninguno del código; `Apuntes/preprod/ventas-simulador-entrega2-preprod.md` (privado) para anotar el resultado.

- [ ] **Step 1:** Traer `origin/main` a `dev_ventas_simulador` en servidor y web (`git merge --no-ff origin/main -m "merge: main en
  dev_ventas_simulador (al dia con la <versión de main en ese momento, p. ej. 1.17.0>)"`), `npm install` en la web, y pasar las dos suites. Debe quedar como antes (servidor
  verde; web verde salvo el fallo conocido de `PedidosFiltros` «menos de 2 caracteres»).
- [ ] **Step 2:** Con el informe de Claude web sobre la copia (prompt del 21/12: columnas A-Z de pedidos tecleados a mano y del
  marketplace, fórmulas, `ARRAYFORMULA`, validaciones, protegidos, filtros, última fila, `onChange`), fijar en este plan:
  - `COLUMNAS_FILA_NUEVA` (Task 3) si difieren de la propuesta;
  - si alguna columna de la fila lleva **fórmula por fila** que el motor necesite: entonces la Task 3 añade al `batchUpdate` un
    `copyPaste` (`pasteType: PASTE_FORMULA`) de esas columnas desde la fila de encima; si no, nada;
  - si hay **rangos protegidos** o un `onChange` que reaccione a insertar filas: parar y decidir con Imad antes de seguir.
- [ ] **Step 3:** Commit del plan corregido en la raíz (`docs_ventas_simulador_fase2`).

---

## Tareas del servidor

### Task 1: Migración (`Venta_fila` y columnas nuevas de `Venta_pedido`)

**Files:**
- Create: `sql/migracion-ventas-simulador-e2.sql`
- Modify: `sql/crear_bd.sql` (bloque «Ventas · Simulador fase 2»)
- Test: `T/ventas/DdlVentasE2Test.java` (nuevo; mismo estilo que `DdlVentasTest`, sin tocar ese)

**Interfaces:**
- Produces: tabla `Venta_fila` y columnas `Venta_pedido.CREADO_USU`, `NUMERO_CAMBIADO_DE`, `CANCELADO_EN` (las usan las Tasks 2-8).

- [ ] **Step 1: Test que falla** — `DdlVentasE2Test`:
  - `laTablaVentaFilaEsIgualEnLaMigracionYEnCrearBd()`: con los mismos `junto()` y `crear(sql, tabla)` de `DdlVentasTest` (copiarlos
    como métodos privados; no extraer a una clase común), `crear(migracion, "Venta_fila")` == `crear(crearBd, "Venta_fila")`.
  - `lasColumnasNuevasDeVentaPedidoEstanEnLasDos()`: la migración tiene `ALTER TABLE Venta_pedido ADD COLUMN IF NOT EXISTS CREADO_USU`,
    `... NUMERO_CAMBIADO_DE`, `... CANCELADO_EN`; y `crear(crearBd, "Venta_pedido")` contiene `CREADO_USU INT NULL`,
    `NUMERO_CAMBIADO_DE VARCHAR(30) NULL`, `CANCELADO_EN DATETIME NULL`.
  - `laMigracionSoloAnade()`: sin `DROP`, `DELETE FROM`, `TRUNCATE`, `MODIFY` (excluir «ON DELETE»).
- [ ] **Step 2:** `mvn -q -o test -Dtest=DdlVentasE2Test` → FAIL (no existe el fichero).
- [ ] **Step 3: Migración**

```sql
-- Ventas · Simulador fase 2, entrega 2 (crear y editar). Aditiva. Orden: migración, después el servidor y después la web.
CREATE TABLE IF NOT EXISTS Venta_fila (
    ID_VFILA        INT AUTO_INCREMENT PRIMARY KEY,
    ID_VENTA        INT NOT NULL,
    ID_FILA         INT NULL,                         -- móvil: su Pedido_fila; complemento: NULL
    SKU             VARCHAR(60) NOT NULL,
    CANTIDAD        INT NOT NULL DEFAULT 1,
    ORDEN           INT NOT NULL,                     -- posición deseada dentro del pedido (1 = primera)
    ESTADO          VARCHAR(10) NOT NULL,             -- CREAR, EN_HOJA, BORRAR, BORRADA
    SKU_HOJA        VARCHAR(60) NULL,                 -- último G visto o escrito por el ERP
    CANTIDAD_HOJA   INT NULL,                         -- último H visto o escrito por el ERP
    PENDIENTE_DESDE DATETIME NULL,                    -- no nulo = falta llevarla a la hoja
    INTENTOS        INT NOT NULL DEFAULT 0,
    ULTIMO_INTENTO  DATETIME NULL,
    ULTIMO_ERROR    VARCHAR(200) NULL,
    CONFLICTO_EN    DATETIME NULL,
    CONFLICTO_HOJA  VARCHAR(60) NULL,
    CONFLICTO_COL   CHAR(1) NULL,                     -- G o H
    CREADO_EN       DATETIME NOT NULL,
    CREADO_USU      INT NULL,
    UNIQUE KEY uk_venta_fila_fila (ID_FILA),
    KEY idx_venta_fila_venta (ID_VENTA),
    KEY idx_venta_fila_pendiente (PENDIENTE_DESDE),
    CONSTRAINT fk_venta_fila_venta FOREIGN KEY (ID_VENTA) REFERENCES Venta_pedido (ID_VENTA),
    CONSTRAINT fk_venta_fila_fila FOREIGN KEY (ID_FILA) REFERENCES Pedido_fila (ID_FILA) ON DELETE SET NULL,
    CONSTRAINT fk_venta_fila_usu FOREIGN KEY (CREADO_USU) REFERENCES Usuario (ID_USU) ON DELETE SET NULL
);

ALTER TABLE Venta_pedido ADD COLUMN IF NOT EXISTS CREADO_USU INT NULL;
ALTER TABLE Venta_pedido ADD COLUMN IF NOT EXISTS NUMERO_CAMBIADO_DE VARCHAR(30) NULL;
ALTER TABLE Venta_pedido ADD COLUMN IF NOT EXISTS CANCELADO_EN DATETIME NULL;
```

  En `crear_bd.sql`: la misma `CREATE TABLE` detrás de `Venta_complemento`, y las tres columnas dentro del `CREATE TABLE Venta_pedido`
  (antes de `VISTO_EN`). Comprobar el nombre real de la clave de `Usuario` en `crear_bd.sql` (`ID_USU`) y usar el mismo que
  `Venta_pedido.EN_ESPERA_USU`.
- [ ] **Step 4:** `mvn -q -o test -Dtest='DdlVentasE2Test,DdlVentasTest'` → PASS (el de la entrega 1 no cambia: compara
  `Venta_pedido` de la migración vieja con `crear_bd`; si falla porque `crear_bd` ya tiene las columnas nuevas, ajustar **solo** ese
  test para que compare quitando esas tres líneas, y decirlo en el informe).
- [ ] **Step 5: Commit** `feat(ventas): tabla Venta_fila y columnas de alta de pedidos (entrega 2)`.

### Task 2: `VentaFila` y `VentasDAO` (estructura y alta)

**Files:**
- Create: `J/ventas/VentaFila.java`
- Modify: `J/ventas/VentasDAO.java`
- Test: `T/ventas/VentasDAOTest.java` (añadir; mismo estilo: `JdbcTemplate` simulado, `verify(jdbc).update(startsWith(...), eq(...))`)

**Interfaces — Produces:**

```java
package com.reparaciones.servidor.ventas;

/** Una fila de «Registro actividad» que crea y gobierna el ERP (tabla Venta_fila). */
public record VentaFila(int idVFila, int idVenta, String orderId, Integer idFila, String sku, int cantidad, int orden,
                        EstadoFila estado, String skuHoja, Integer cantidadHoja, LocalDateTime pendienteDesde, int intentos,
                        LocalDateTime conflictoEn) {
    public enum EstadoFila { CREAR, EN_HOJA, BORRAR, BORRADA }
    public boolean pendiente() { return pendienteDesde != null; }
    public boolean esMovil() { return idFila != null; }
}
```

Métodos nuevos de `VentasDAO` (todos los que escriben, `@Transactional(isolation = READ_COMMITTED)`):

| Firma | Qué hace |
|---|---|
| `int crearPedidoErp(String orderId, String cliente, LocalDate fecha, Integer idUsu, LocalDateTime ahora)` | `INSERT Venta_pedido` con `ORIGEN='ERP'`, `CREADO_USU`, `VISTO_EN=ahora`; devuelve `ID_VENTA` (`KeyHolder`) |
| `int crearFila(int idVenta, Integer idFila, String sku, int cantidad, int orden, Integer idUsu, LocalDateTime ahora)` | `INSERT Venta_fila` con `ESTADO='CREAR'`, `PENDIENTE_DESDE=ahora`; devuelve `ID_VFILA` |
| `List<VentaFila> filasDeVenta(int idVenta)` | Todas, por `ORDEN, ID_VFILA` (join a `Venta_pedido` para `ORDER_ID`) |
| `List<VentaFila> estructuraPendiente(int tope, LocalDateTime ahora)` | `PENDIENTE_DESDE` no nulo, sin conflicto, `INTENTOS < MAX_INTENTOS`, espera cumplida (mismas reglas que `pendientes`), por `ID_VENTA, ORDEN` |
| `Set<Integer> filasPorCrear()` | `ID_FILA` de `Venta_fila` en `CREAR` (no nulos) |
| `Map<Integer, Integer> idFilaDeVFila(Collection<Integer> idsVFila)` | `ID_VFILA → ID_FILA` (solo móviles) |
| `void enHoja(int idVFila, String sku, int cantidad)` | `ESTADO='EN_HOJA'`, `SKU_HOJA`, `CANTIDAD_HOJA`, `PENDIENTE_DESDE=NULL`, `INTENTOS=0`, `ULTIMO_ERROR=NULL` **solo si** `SKU`/`CANTIDAD` siguen siendo esos (`<=>`) |
| `void borrada(int idVFila)` | `ESTADO='BORRADA'`, `PENDIENTE_DESDE=NULL` |
| `void quererBorrar(int idVFila, LocalDateTime ahora)` | `ESTADO='BORRAR'`, `PENDIENTE_DESDE=COALESCE(PENDIENTE_DESDE, ahora)`, `INTENTOS=0` |
| `void quererCambiar(int idVFila, String sku, int cantidad, LocalDateTime ahora)` | `SKU`, `CANTIDAD`, `PENDIENTE_DESDE=COALESCE(...)`, `INTENTOS=0` |
| `void borrarFila(int idVFila)` | `DELETE FROM Venta_fila` (solo si `ESTADO='CREAR'`) |
| `void adoptarHoja(int idVFila, String skuHoja, Integer cantidadHoja)` | `SKU`, `SKU_HOJA`, `CANTIDAD`, `CANTIDAD_HOJA` = lo de la hoja (fila sin cambio pendiente que alguien tocó a mano) |
| `void falloFila(int idVFila, String error, LocalDateTime ahora)` | Igual que `fallo` de `Venta_linea` (intentos + espera creciente) |
| `void conflictoFila(int idVFila, String columna, String valorHoja, LocalDateTime ahora)` | Solo si `CONFLICTO_EN IS NULL` |
| `void renumerar(int idVenta, String nuevo, String anterior)` | `Venta_pedido.ORDER_ID=nuevo`, `NUMERO_CAMBIADO_DE=COALESCE(NUMERO_CAMBIADO_DE, anterior)`; `Pedido_fila.PEDIDO=nuevo` de sus filas (`WHERE ID_FILA IN (SELECT ID_FILA FROM Venta_linea WHERE ID_VENTA=?)`) |
| `void cancelar(int idVenta, LocalDateTime ahora)` | `CANCELADO_EN=ahora` |
| `OptionalInt mayorOrderIdNumerico()` | `MAX(CAST(ORDER_ID AS UNSIGNED))` de los `ORDER_ID` solo con cifras (`REGEXP '^[0-9]+$'`) |
| `Optional<Integer> idVentaDe(String orderId)` | Por `ORDER_ID` |
| `List<String> clientes(Collection<String> excluidos)` | `DISTINCT CLIENTE` de `Venta_pedido`, ordenados, sin los excluidos (comparar en Java con `AjustesVentas` normalizado) |
| `List<String> skusRecientes(LocalDate desde)` | `DISTINCT SKU` de `Pedido_fila` con `CANAL='SIMULADOR'` y `FECHA >= desde`, ordenados |

Además: `SQL_ABIERTOS` (y `pedido(...)`) excluyen `CANCELADO_EN IS NOT NULL`; `PedidoAbierto` gana `numeroCambiadoDe` y
`cancelado`.

- [ ] **Step 1: Tests que fallan** (uno por método; ejemplos de lo que se comprueba):
  - `crearPedidoErpGuardaOrigenErpYDevuelveElId`: `jdbc.update(PreparedStatementCreator, KeyHolder)` con la SQL que empieza por
    `INSERT INTO Venta_pedido` y contiene `'ERP'`; el id del `KeyHolder` simulado vuelve.
  - `enHojaSoloSiElSkuYLaCantidadSiguenSiendoEsos`: la SQL contiene `SKU <=> ?` y `CANTIDAD <=> ?`.
  - `estructuraPendienteUsaLasMismasEsperasQuePendientes`: la SQL contiene `INTENTOS < ?` con `MAX_INTENTOS` y la misma expresión de
    espera que `pendientes` (extraer esa expresión a una constante común si hoy está repetida).
  - `renumerarCambiaPedidoYPedidoFila`: dos `update`, el segundo sobre `Pedido_fila`.
  - `losAbiertosNoTraenLosCancelados`: la SQL de `abiertos` contiene `CANCELADO_EN IS NULL`.
  - `mayorOrderIdNumericoIgnoraLosNoNumericos`: la SQL contiene `REGEXP '^[0-9]+$'`.
- [ ] **Step 2:** `mvn -q -o test -Dtest=VentasDAOTest` → FAIL.
- [ ] **Step 3:** Implementar `VentaFila` y los métodos (`RowMapper` privado `FILA`).
- [ ] **Step 4:** `mvn -q -o test -Dtest=VentasDAOTest` → PASS.
- [ ] **Step 5: Commit** `feat(ventas): Venta_fila en VentasDAO (alta, estructura, renumerar, cancelar)`.

### Task 3: `OpHoja` y `HojaEstructura` (marcas y operaciones de estructura en Sheets)

**Files:**
- Create: `J/ventas/OpHoja.java`, `J/ventas/HojaEstructura.java`
- Test: `T/ventas/HojaEstructuraTest.java` (estilo `HojaEscrituraTest`: `HttpClient` simulado, cuerpo leído con `cuerpo(HttpRequest)`)

**Interfaces — Produces:**

```java
/** Una operación de estructura en «Registro actividad». Filas 1-based (1 = cabecera). */
public sealed interface OpHoja {
    /** Fila más alta que toca (para ordenar de mayor a menor). */
    int fila();
    record Insertar(int fila, List<FilaNueva> filas) implements OpHoja {}   // las nuevas ocupan fila, fila+1, ...
    record Borrar(int fila) implements OpHoja {}
    record Cambiar(int fila, String sku, int cantidad) implements OpHoja {}  // G y H
    record Renumerar(int fila, String orderId) implements OpHoja {}           // A
    /** Lo que se escribe en una fila nueva (columnas de COLUMNAS_FILA_NUEVA) y su marca. */
    record FilaNueva(int idVFila, String orderId, String lineaFact, String formaPago, LocalDate fecha, String cliente,
                     String sku, int cantidad) {}
}
```

```java
@Component
public class HojaEstructura {
    static final String CLAVE_MARCA = "erp-vfila";
    /** Columna (0-based) de cada dato de una fila nueva. Fijado en la Task 0. */
    static final Map<String, Integer> COLUMNAS_FILA_NUEVA = Map.of("A", 0, "B", 1, "C", 2, "D", 3, "F", 5, "G", 6, "H", 7);
    static final String FORMATO_FECHA = "d/m/yyyy";

    /** ID_VFILA → fila (1-based) de las marcas del ERP en la pestaña {@code idPestana}. Una sola petición
     *  POST {hoja}/developerMetadata:search con dataFilters[0].developerMetadataLookup.metadataKey = CLAVE_MARCA; descarta las de
     *  otras pestañas y los valores que no son un número. */
    public Map<Integer, Integer> marcas(String hoja, int idPestana) throws IOException, InterruptedException;

    /** Un solo batchUpdate con las operaciones ordenadas por fila() de mayor a menor. Insertar = insertDimension
     *  (inheritFromBefore: true) + updateCells de las columnas de COLUMNAS_FILA_NUEVA (fecha como numberValue de serie con
     *  numberFormat DATE FORMATO_FECHA; cantidad como numberValue; texto como stringValue; B y C vacías → no se escriben) +
     *  createDeveloperMetadata por fila. Borrar = deleteDimension. Cambiar = updateCells G (stringValue) y H (numberValue).
     *  Renumerar = updateCells A (numberValue si son solo cifras, si no stringValue). Lanza IOException con el código HTTP. */
    public void aplicar(String hoja, int idPestana, List<OpHoja> ops) throws IOException, InterruptedException;
}
```

Comparte con `HojaEscritura` el token, el `HttpClient` y `pedir(...)`: **mover** `pedir`, `codificar`, `ProveedorToken` y
`cuentaDeServicio` a una clase de paquete `ClienteSheetsEscritura` (sin cambiar su comportamiento) y que las dos la usen; los tests
de `HojaEscritura` deben seguir pasando sin cambios.

- [ ] **Step 1: Tests que fallan:**
  - `lasMarcasSalenDeUnaSolaBusquedaYSoloDeEstaPestana`: respuesta simulada con tres `matchedDeveloperMetadata` (sheetId 77 fila
    startIndex 9 valor "12"; sheetId 77 startIndex 3 valor "15"; sheetId 99 valor "20") → `{12=10, 15=4}`; la petición es
    `POST .../hoja-secreta/developerMetadata:search` y su cuerpo
    `{"dataFilters":[{"developerMetadataLookup":{"metadataKey":"erp-vfila"}}]}`.
  - `unValorDeMarcaQueNoEsNumeroSeIgnora`.
  - `insertarVaConInsertDimensionCeldasYMarcaEnUnaPeticion`: `aplicar(h, 77, List.of(new Insertar(120, List.of(fila(5), fila(6)))))`
    → `requests[0].insertDimension.range = {sheetId:77, dimension:"ROWS", startIndex:119, endIndex:121}` con
    `inheritFromBefore:true`; después `updateCells` de las filas 120 y 121 (A numberValue 6606, D numberValue 46377 con
    `numberFormat {type:"DATE", pattern:"d/m/yyyy"}`, F stringValue cliente, G stringValue SKU, H numberValue 1) y dos
    `createDeveloperMetadata` con `metadataKey "erp-vfila"`, `metadataValue "5"` y `"6"`, `visibility "PROJECT"` y
    `location.dimensionRange {sheetId:77, dimension:"ROWS", startIndex:119, endIndex:120}` / `120..121`.
  - `lasOperacionesVanDeMayorAMenorFila`: `aplicar` con `Borrar(50)`, `Insertar(200, ...)`, `Cambiar(120, ...)` → el orden en
    `requests` es la de 200, después 120, después 50.
  - `borrarEsDeleteDimensionDeUnaFila` (`startIndex 49, endIndex 50`).
  - `cambiarEscribeSoloGyH` (`startColumnIndex 6..8`, `fields "userEnteredValue"`).
  - `renumerarEscribeLaA`.
  - `sinPermisoLanzaIOExceptionCon403SinElIdDeLaHoja` (mismo patrón que `HojaEscrituraTest`).
  - `sinOperacionesNoHacePeticion`.
- [ ] **Step 2:** `mvn -q -o test -Dtest='HojaEstructuraTest,HojaEscrituraTest'` → FAIL (no compila).
- [ ] **Step 3:** Implementar (`ObjectMapper` como en `HojaEscritura`; fecha con `HojaEscritura.serialSheets`-equivalente para
  `LocalDate`: días desde 1899-12-30).
- [ ] **Step 4:** `mvn -q -o test -Dtest='HojaEstructuraTest,HojaEscrituraTest'` → PASS.
- [ ] **Step 5: Commit** `feat(ventas): HojaEstructura (marcas ocultas e insertar, borrar y cambiar filas)`.

### Task 4: `PlanEstructura` (puro): qué hacer con cada fila del ERP y comprobarlo

**Files:**
- Create: `J/ventas/PlanEstructura.java`
- Test: `T/ventas/PlanEstructuraTest.java` (puro; fixtures `tabla(...)`/`fila(...)` estáticos de `PlanVolcadoTest`, ampliando
  `fila` con B, C, D, F, G, H si hace falta en un helper nuevo `filaCompleta(n, orderId, b, c, cliente, sku, cantidad)`)

**Interfaces:**
- Consumes: `VentaFila` (Task 2), `OpHoja` (Task 3), `TablaHoja` (pedidos), `SincroVentas.esComplemento` (hacerlo `static` público si
  no lo es).
- Produces:

```java
public final class PlanEstructura {
    public enum Motivo { INSERTAR, BORRAR, CAMBIAR, YA_ESTA, YA_NO_ESTA, ADOPTAR, CONFLICTO, ESPERAR, NO_ENCONTRADA }
    /** Lo decidido para una VentaFila: la operación (si hay), y para CONFLICTO la columna y el valor de la hoja. */
    public record Paso(VentaFila fila, Motivo motivo, OpHoja op, String columna, String valorHoja) {}
    /** Si el Order id del pedido está ocupado en la hoja por filas sin marca del ERP: el número libre siguiente. */
    public record Renumeracion(int idVenta, String anterior, String nuevo) {}
    public record Plan(List<Paso> pasos, List<Renumeracion> renumerar) {
        public List<OpHoja> ops() { /* las op no nulas de pasos + Renumerar de las filas marcadas de cada renumeración */ }
    }

    /** {@code pendientes}: filas con PENDIENTE_DESDE (cualquier estado); {@code delPedido}: TODAS las VentaFila de los pedidos de los
     *  pendientes (para saber qué filas suyas están ya en la hoja); {@code marcas}: ID_VFILA → fila; {@code cabeceras}: idVenta →
     *  (orderId, cliente, fecha). */
    public static Plan de(List<VentaFila> pendientes, List<VentaFila> delPedido, Map<Integer, Integer> marcas, TablaHoja t,
                          Map<Integer, CabeceraAlta> cabeceras);
    public record CabeceraAlta(String orderId, String cliente, LocalDate fecha) {}

    /** Tras aplicar y releer: ids de VentaFila insertadas que han quedado fuera de su pedido (ni la fila de encima ni la de debajo
     *  tienen su Order id, y no es el pedido entero recién creado) → se borrarán y se reintentarán. */
    public static List<Integer> malColocadas(List<VentaFila> insertadas, List<VentaFila> delPedido, Map<Integer, Integer> marcas,
                                             TablaHoja t);

    /** Tras aplicar y releer: pedidos cuyo Order id tiene en la hoja filas SIN marca del ERP (choque en el mismo momento).
     *  El orderId de cada VentaFila es el actual (releer de la base tras renumerar). */
    public static List<Renumeracion> choques(List<VentaFila> filas, Map<Integer, Integer> marcas, TablaHoja t);
}
```

**Reglas** (cada una es un test; la tabla tiene la ventana leída; «última fila con datos» = la mayor `Fila.numero()` con alguna
celda no vacía):

1. `CREAR`, con marca → `YA_ESTA` (sin op; el volcador la pasa a `EN_HOJA`).
2. `CREAR` sin marca y **ninguna** fila del pedido con marca (pedido nuevo) → todas las `CREAR` del pedido juntas en **un**
   `Insertar(últimaConDatos + 1, filas en orden ORDEN)`; B y C = las de la última fila (mayor número) de la tabla cuyo cliente (F)
   es el del pedido (comparación sin mayúsculas ni espacios), o vacías si no hay.
3. Lo mismo, pero el Order id ya está en la columna A en filas sin marca → `Renumeracion(idVenta, anterior, nuevo)` con
   `nuevo = max(mayor A numérica de la tabla, anterior) + 1`, y las filas nuevas se escriben con `nuevo`.
4. `CREAR` sin marca y el pedido **ya** tiene filas marcadas → `Insertar` antes de la primera fila marcada del pedido que sea
   complemento; si no hay, detrás de la última fila marcada del pedido. Varias `CREAR` del mismo pedido van en el mismo `Insertar`.
5. `BORRAR` con marca y la fila sigue siendo suya (A == orderId y G == `skuHoja`, sin mayúsculas) → `Borrar(fila)`.
6. `BORRAR` con marca pero G o A cambiados a mano → `CONFLICTO` (columna G o A, valor de la hoja).
7. `BORRAR` sin marca → `YA_NO_ESTA` (el volcador la pasa a `BORRADA`).
8. `EN_HOJA` pendiente (SKU o cantidad deseados ≠ `skuHoja`/`cantidadHoja`) con marca y G/H como los vio el ERP → `Cambiar`.
9. Lo mismo con G o H cambiados a mano → `CONFLICTO` (G o H).
10. `EN_HOJA` con marca, sin cambio pendiente, y G/H distintos de `skuHoja`/`cantidadHoja` → `ADOPTAR` (la hoja manda si el ERP no
    quería nada).
11. `EN_HOJA` pendiente sin marca → `NO_ENCONTRADA` (marca perdida: spec §7; el volcador lo apunta como fallo, no escribe).
12. Una fila marcada fuera de la ventana leída (marca con fila < primera fila de la tabla) → `ESPERAR` (no se toca; el pedido es muy
    viejo para la ventana).
13. `malColocadas`: insertada en la fila 120 de un pedido con filas en 100-119 → nada; insertada en 120 con 119 de otro pedido y
    121 de otro pedido → `[id]`; pedido nuevo entero (todas sus filas son nuevas y contiguas) → nada.
14. `choques`: pedido 6606 con filas marcadas 200-201 y una fila sin marca 150 con A = 6606 → `Renumeracion(.., "6606", "6607")`
    si 6607 no aparece en A (si aparece, el siguiente libre).

- [ ] **Step 1:** Escribir los 14 tests (uno por regla) → `mvn -q -o test -Dtest=PlanEstructuraTest` → FAIL.
- [ ] **Step 2:** Implementar `PlanEstructura` (sin base de datos ni HTTP).
- [ ] **Step 3:** `mvn -q -o test -Dtest=PlanEstructuraTest` → PASS (14).
- [ ] **Step 4: Commit** `feat(ventas): PlanEstructura (crear, insertar, borrar y cambiar filas del ERP, Order id)`.

### Task 5: Volcador con fase de estructura; celdas de las filas del ERP por su marca

**Files:**
- Modify: `J/ventas/Volcador.java`, `J/ventas/PlanVolcado.java`
- Test: `T/ventas/VolcadorTest.java`, `T/ventas/PlanVolcadoTest.java`

**Interfaces:**
- Consumes: `VentasDAO` (Task 2), `HojaEstructura` (Task 3), `PlanEstructura` (Task 4).
- `PlanVolcado.de(List<EstadoLinea> pendientes, TablaHoja t, String ahoraTexto, Map<Integer, Integer> filaDeIdFila)` (nueva
  sobrecarga; la de tres argumentos llama a esta con `Map.of()`): si `filaDeIdFila` tiene la línea, se usa esa fila (comprobando
  que A y G siguen siendo del pedido y SKU de la línea; si no, `NO_ENCONTRADA`) en vez de la huella.

**Pasada nueva** (`pasadaConCerrojo`, dentro del cerrojo como hoy):
1. `estructura = dao.estructuraPendiente(TOPE, ahora)`; `celdas = dao.pendientes(TOPE, ahora)`. Si las dos vacías → `bien`.
2. `idPestana`; `t = leer()`; comprobaciones de columnas de hoy; `marcas = hojaEstructura.marcas(hoja, idPestana)`.
3. Si hay `estructura`: `plan = PlanEstructura.de(...)`; aplicar las `Renumeracion` en la base (`dao.renumerar`) **antes** de
   escribir; `hojaEstructura.aplicar(hoja, idPestana, plan.ops())` (una petición; un fallo de Google es `Parada` como hoy; un 4xx de
   contenido → `falloFila` en todas las filas del plan); releer `t` y `marcas`; `malColocadas` → `Borrar` de esas filas en otra
   petición y `falloFila(id, MSG_MAL_COLOCADA)` (siguen en `CREAR`); `choques` → `dao.renumerar` + `aplicar(Renumerar...)`;
   apuntar `YA_ESTA`/insertadas confirmadas → `enHoja`, `YA_NO_ESTA`/borradas confirmadas → `borrada`, `ADOPTAR` →
   `adoptarHoja`, `CONFLICTO` → `conflictoFila`, `NO_ENCONTRADA` → `falloFila(MSG_MARCA_PERDIDA)`.
4. Celdas: como hoy, pero con `PlanVolcado.de(celdas, t, ahoraTexto, filaDeIdFila)` donde
   `filaDeIdFila = dao.idFilaDeVFila(marcas.keySet())` cruzado con `marcas` (la tabla y las marcas son las **releídas** si hubo
   estructura).
- Mensajes nuevos (constantes): `MSG_MAL_COLOCADA = "La fila nueva no quedó junto a su pedido: se reintenta"`,
  `MSG_MARCA_PERDIDA = "No se encuentra la marca de esta fila en el Simulador (¿copiada o movida a mano?)"`.

- [ ] **Step 1: Tests que fallan** (`VolcadorTest`, con `HojaEstructura` simulada):
  - `unPedidoNuevoSeInsertaDebajoDeLaUltimaFilaYQuedaEnHoja`: dos `CREAR` sin marcas; primera lectura sin el pedido; `aplicar` con un
    `Insertar` en `ultima+1`; segunda lectura y marcas con las dos → `verify(dao).enHoja(id1, sku, 1)` y `enHoja(id2, ...)`.
  - `siElOrderIdYaEstaEnLaHojaSeRenumeraAntesDeEscribir`: `verify(dao).renumerar(idVenta, "6607", "6606")` antes de `aplicar`
    (`InOrder`).
  - `unaFilaMalColocadaSeBorraYQuedaParaReintentar`.
  - `unChoqueDespuesDeEscribirRenumeraLasFilasPropias`.
  - `lasCeldasDeUnaFilaDelErpSeEscribenEnLaFilaDeSuMarca` (la huella diría otra fila; la marca manda).
  - `sinNadaPendienteNoLeeLaHojaNiLasMarcas` (`verifyNoInteractions(sheets, hojaEstructura)`).
  - `unFalloDeGoogleEnLaEstructuraParaElVolcadorSinContarIntentos` (`Parada` como hoy).
  - `PlanVolcadoTest`: `conMarcaUsaLaFilaDeLaMarca`, `conMarcaPeroOtroPedidoEnEsaFilaEsNoEncontrada`.
- [ ] **Step 2:** `mvn -q -o test -Dtest='VolcadorTest,PlanVolcadoTest'` → FAIL.
- [ ] **Step 3:** Implementar.
- [ ] **Step 4:** `mvn -q -o test -Dtest='VolcadorTest,PlanVolcadoTest,HojaEscrituraTest'` → PASS.
- [ ] **Step 5: Commit** `feat(ventas): el volcador crea, inserta, borra y cambia filas del ERP antes de escribir celdas`.

### Task 6: La lectura respeta las filas del ERP (marcadas y por crear)

**Files:**
- Modify: `J/pedidos/ParticipanteSimulador.java`, `J/pedidos/SincroSimulador.java`, `J/pedidos/LecturaSimulador.java`,
  `J/ventas/SincroVentas.java`
- Test: `T/pedidos/SincroSimuladorTest.java`, `T/pedidos/LecturaSimuladorTest.java` (si existe; si no, el test que hoy cubre
  `leerYAplicar`), `T/ventas/SincroVentasTest.java`

**Interfaces — Produces:**

```java
// ParticipanteSimulador (con implementación en NINGUNO: Map.of() y Set.of())
/** Fila de la hoja → ID_FILA de las filas de móvil con marca del ERP (vacío con la fase 2 apagada o si falla la búsqueda). */
Map<Integer, Integer> filasMarcadas(TablaHoja tabla);
/** ID_FILA de las líneas del ERP que aún no están en la hoja: no se emparejan ni se cierran. */
Set<Integer> protegidas();
```

`SincroSimulador.de(...)`: nueva sobrecarga con `Map<Integer, Integer> marcadas, Set<Integer> protegidas` al final; la actual llama
a la nueva con `Map.of(), Set.of()` (los tests de hoy no cambian).
- **Paso 0** (antes del paso A): cada línea de la hoja cuya fila está en `marcadas` se empareja con ese `ID_FILA` si existe entre
  `existentes` del mismo pedido; esas líneas y filas salen de los pasos A, B y C.
- Las filas de `protegidas` no van a `sinLinea`, ni al paso 4, ni cuentan para `desaparecidas`.
- `SincroVentas`: `filasMarcadas` = `hojaEscritura`/`hojaEstructura.marcas(...)` (con el `idPestana`, cacheado por pasada) cruzado con
  `dao.idFilaDeVFila`; `protegidas` = `dao.filasPorCrear()`; en `despuesDeAplicar`, guarda `ultimoMayorOrderId` (mayor A numérica de
  la tabla; `volatile OptionalInt`, getter público para la Task 7).
- `LecturaSimulador.leerYAplicar`: llama a `filasMarcadas(t)` y `protegidas()` dentro de la exclusiva y los pasa a `de(...)`.

- [ ] **Step 1: Tests que fallan:**
  - `SincroSimuladorTest.unaFilaConMarcaSeEmparejaConSuIdAunqueLaHuellaDigaOtra` (dos líneas del mismo SKU en orden cambiado).
  - `SincroSimuladorTest.unaFilaProtegidaNoSeCierraAunqueNoEsteEnLaHoja` (dos lecturas seguidas sin ella → no está en `cerrar`).
  - `SincroSimuladorTest.sinMarcasNiProtegidasTodoIgualQueAntes` (mismo plan que la sobrecarga vieja).
  - `SincroVentasTest.protegidasSonLasPorCrear`, `filasMarcadasCruzaMarcasConIdFila`, `guardaElMayorOrderIdNumericoLeido`.
  - `LecturaSimulador`: con la fase 2 apagada no llama a `filasMarcadas` ni a `protegidas`.
- [ ] **Step 2:** `mvn -q -o test -Dtest='SincroSimuladorTest,SincroVentasTest,LecturaSimulador*Test'` → FAIL.
- [ ] **Step 3:** Implementar.
- [ ] **Step 4:** Mismos tests → PASS.
- [ ] **Step 5: Commit** `feat(ventas): la lectura empareja por marca y no cierra las filas del ERP por crear`.

### Task 7: `AltaPedidos` (crear, editar, quitar línea, cancelar)

**Files:**
- Create: `J/ventas/AltaPedidos.java`, `J/ventas/LineaPedidoVenta.java`
- Test: `T/ventas/AltaPedidosTest.java` (DAO, `FilasDAO`, `NsysDAO` y `SincroVentas` simulados; `Clock` fijo)

**Interfaces — Produces:**

```java
/** Una línea del formulario: idVFila nulo = nueva. */
public record LineaPedidoVenta(Integer idVFila, String sku, Integer cantidad) {}

@Service
public class AltaPedidos {
    /** Crea el pedido (ORIGEN ERP, fecha de hoy en Madrid), sus Pedido_fila (móviles, POSICION 1..n, ORIGEN y CANAL SIMULADOR,
     *  PLATAFORMA = cliente), sus Venta_linea y sus Venta_fila en CREAR (móviles primero en el orden del formulario, complementos
     *  al final). Order id = max(sincroVentas.ultimoMayorOrderId(), dao.mayorOrderIdNumerico()) + 1. Devuelve el orderId. */
    @Transactional public String crear(String cliente, List<LineaPedidoVenta> lineas, Integer idUsu);
    /** Aplica la lista deseada a un pedido del ERP sin facturar: las que no vienen se quitan (solo sin OK), las nuevas se crean,
     *  los complementos con SKU o cantidad distintos se cambian. Un móvil existente con SKU o cantidad distintos → 400. */
    @Transactional public void editar(String orderId, List<LineaPedidoVenta> lineas, Integer idUsu);
    /** Quita una línea sin OK: CREAR → borrarFila; EN_HOJA → quererBorrar. Si es un móvil, cerrarSimulador de su Pedido_fila. */
    @Transactional public void quitar(String orderId, int idVFila, Integer idUsu);
    /** Quita todas las líneas sin OK; si no queda ninguna, dao.cancelar. */
    @Transactional public void cancelar(String orderId, Integer idUsu);
}
```

Mensajes (400 salvo indicación; `ResponseStatusException`):
`MSG_CLIENTE = "Falta el cliente"`, `MSG_CLIENTE_EXCLUIDO = "Los pedidos de ese cliente llegan solos de su hoja"`,
`MSG_SIN_LINEAS = "Añade al menos una línea"`, `MSG_CANTIDAD = "La cantidad va de 1 a 50"`,
`MSG_SKU_DESCONOCIDO = "El SKU %s no es un móvil ni un complemento"`, `MSG_SKU_MAESTRO = "El maestro no conoce el SKU %s"`,
`MSG_NO_ERP = "Solo se editan los pedidos creados en el ERP"` (409), `MSG_FACTURADO` (el de hoy, 409),
`MSG_CON_OK = "Esa línea ya tiene el OK: no se quita"` (409),
`MSG_MOVIL_FIJO = "Para cambiar el SKU de un móvil, quítalo y añade otro"`.

- [ ] **Step 1: Tests que fallan** (cada uno comprueba las llamadas al DAO):
  - `crearUnMovilPorDosYUnaGlsHaceDosPedidoFilaYTresVentaFila` (móvil × 2 → `FilasDAO.insertar` con POSICION 1 y 2; complemento × 1
    → `crearFila(.., null, "GLS24", 1, 3, ..)`).
  - `crearUnComplementoPorTresEsUnaFilaConCantidadTres`.
  - `elOrderIdEsElMayorDeLaHojaODeLaBaseMasUno` (hoja 6605, base 6603 → 6606; hoja vacía, base 6603 → 6604).
  - `unSkuQueElMaestroNoConoceSeRechaza`, `unSkuQueNoEsMovilNiComplementoSeRechaza`, `unClienteExcluidoSeRechaza`,
    `cantidadFueraDeRangoSeRechaza`, `sinLineasSeRechaza`.
  - `editarQuitaLaQueNoVieneAñadeLaNuevaYCambiaElComplemento`.
  - `editarUnPedidoQueNoEsDelErpEs409`, `editarUnPedidoFacturadoEs409`, `quitarUnaLineaConOkEs409`,
    `cambiarElSkuDeUnMovilEs400`.
  - `quitarUnaPorCrearLaBorraSinTocarLaHoja` / `quitarUnaEnHojaLaDejaEnBorrar`; las dos cierran la `Pedido_fila` del móvil.
  - `cancelarQuitaLasSinOkYSiNoQuedaNingunaCancelaElPedido`; `cancelarConUnaConOkNoCancelaElPedido`.
- [ ] **Step 2:** `mvn -q -o test -Dtest=AltaPedidosTest` → FAIL.
- [ ] **Step 3:** Implementar. Para los ids nuevos de `Pedido_fila` usar el mismo camino que la lectura: `filasDao.insertar(...)` y
  después `filasDao.deSimulador(List.of(orderId))` indexado por `pedido#posicion`. `Venta_linea` de cada móvil con
  `dao.guardarLinea(idVenta, new LineaLeida(idFila, sku, ordenSku, null, null), null, false)`.
- [ ] **Step 4:** `mvn -q -o test -Dtest=AltaPedidosTest` → PASS.
- [ ] **Step 5: Commit** `feat(ventas): AltaPedidos (crear, editar, quitar línea y cancelar pedidos del ERP)`.

### Task 8: API y vistas

**Files:**
- Modify: `J/ventas/VentasSimuladorController.java`, `PedidoVentaVista.java`, `LineaVentaVista.java`, `ComplementoVista.java`
- Create: `J/ventas/PeticionPedidoVenta.java` (`record PeticionPedidoVenta(String cliente, List<LineaPedidoVenta> lineas)`),
  `J/ventas/CatalogoVentas.java` (`record CatalogoVentas(List<String> moviles, List<String> complementos, List<String> clientes)`)
- Test: `T/ventas/VentasSimuladorControllerTest.java`; `OpenApiContractTest` (si compara el contrato, regenerar como se hace hoy)

**Endpoints** (todos con `exigirFase2()` e idempotencia `ventas-<op>` como los de hoy; devuelven `PedidoVentaVista` salvo el catálogo):

| Método y ruta | Cuerpo | Llama a |
|---|---|---|
| `GET /catalogo` | — | `CatalogoVentas(dao.skusRecientes(hoy-180), complementos fijos, dao.clientes(excluidos))` |
| `POST /pedidos` | `PeticionPedidoVenta` | `alta.crear` → vista del nuevo |
| `PUT /pedidos/{orderId}/lineas` | `PeticionPedidoVenta` (cliente ignorado) | `alta.editar` |
| `DELETE /pedidos/{orderId}/lineas/{idVFila}` | — | `alta.quitar` |
| `POST /pedidos/{orderId}/cancelar` | — | `alta.cancelar` (devuelve la vista o 204 si ya no se ve) |

Vistas ampliadas: `PedidoVentaVista` + `editable` (`ORIGEN='ERP'` y sin facturar ni cancelar) + `numeroCambiadoDe`;
`LineaVentaVista` + `idVFila` (nulo si no es del ERP) + `porCrear` (estado `CREAR`) + `porBorrar` (estado `BORRAR`);
`ComplementoVista` + `idVFila` + `porCrear`. Los complementos de un pedido del ERP que están en `CREAR` salen también (aún no los
trae la lectura).

- [ ] **Step 1: Tests que fallan:** uno por endpoint (llama al servicio con lo recibido, 409 apagado, idempotencia con
  `RegistroIdempotencia` simulado); `laVistaDeUnPedidoDelErpEsEditableYLlevaIdVFila`; `unComplementoPorCrearSaleEnLaVista`;
  `elCatalogoTraeMovilesComplementosYClientesSinExcluidos`.
- [ ] **Step 2:** `mvn -q -o test -Dtest=VentasSimuladorControllerTest` → FAIL.
- [ ] **Step 3:** Implementar.
- [ ] **Step 4:** `mvn -o test` (suite completa, incluye el arranque y el contrato OpenAPI) → PASS. Guardar el `openapi.json` que
  genera el arranque donde lo espera la web (mismo camino que en la entrega 1: `scripts/fetch-openapi.mjs` o copia del fichero).
- [ ] **Step 5: Commit** `feat(ventas): endpoints para crear, editar, quitar líneas, cancelar y catálogo`.

---

## Tareas de la web

### Task 9: Tipos y hooks

**Files:**
- Modify: `api/openapi.json`, `src/shared/api/schema.d.ts` (`npm run api:types:offline`), `src/shared/api/client.ts` (alias
  `CatalogoVentas`, `LineaPedidoVenta`, `PeticionPedidoVenta`), `src/modules/telefonos/pedidos/simulador/api.ts`
- Test: `src/modules/telefonos/pedidos/simulador/api.test.tsx`

**Interfaces — Produces** (patrón `useEscritura` de `api.ts`: clave de idempotencia por operación, `hecha` tras el éxito, invalida
`CLAVE_VENTAS` y `CLAVE_FILAS`):
- `useCatalogoVentas()` → `GET /api/ventas/simulador/catalogo` (`staleTime` 5 min).
- `useCrearPedidoVenta()` → `mutate({ cliente, lineas })`, operación `crear-pedido`.
- `useEditarPedidoVenta()` → `mutate({ orderId, lineas })`, operación `editar-pedido:${orderId}`.
- `useQuitarLineaVenta()` → `mutate({ orderId, idVFila })`, operación `quitar-linea:${idVFila}`.
- `useCancelarPedidoVenta()` → `mutate({ orderId })`, operación `cancelar-pedido:${orderId}`.

- [ ] **Step 1:** Tests que fallan en `api.test.tsx` (uno por hook: ruta, método, cuerpo y cabecera `Idempotency-Key`).
- [ ] **Step 2:** `VITEST_MAX_WORKERS=3 npx vitest run src/modules/telefonos/pedidos/simulador/api.test.tsx` → FAIL.
- [ ] **Step 3:** Implementar. **Step 4:** → PASS; `npx tsc -b` sin errores.
- [ ] **Step 5: Commit** `feat(ventas): tipos y hooks para crear y editar pedidos de venta`.

### Task 10: Formulario «Nuevo / Editar pedido»

**Prerrequisito:** prototipo HTML del formulario (`docs/superpowers/specs/assets/2026-12-21-ventas-simulador-formulario-prototipo.html`,
hecho por el controlador con Playwright, con escritorio y móvil) **aprobado por Imad**.

**Files:**
- Create: `formularioVenta.ts`, `formularioVenta.test.ts`, `TablaLineasVenta.tsx`, `PedidoVentaDialog.tsx`,
  `PedidoVentaDialog.test.tsx` (en `src/modules/telefonos/pedidos/simulador/`)

**Interfaces — Produces:**

```ts
// formularioVenta.ts (puro)
export type LineaFormulario = { id: number; idVFila: number | null; sku: string; cantidad: string; esMovilFijo: boolean }
export const MSG_SIN_CLIENTE = 'Falta el cliente.'
export const MSG_SIN_LINEAS = 'Añade al menos una línea.'
export function validarPedidoVenta(cliente: string, lineas: LineaFormulario[]): string | null
// «Línea n: falta el SKU.», «Línea n: la cantidad va de 1 a 50.»
export function lineasDePedido(p: PedidoVentaVista): LineaFormulario[]   // editar: móviles (esMovilFijo) + complementos
export function cuerpoPedido(cliente: string, lineas: LineaFormulario[]): PeticionPedidoVenta

// PedidoVentaDialog.tsx
export function PedidoVentaDialog(props: { pedido?: PedidoVentaVista; onCerrar: () => void }): JSX.Element
```

- Sobre `DialogoPedidoBase` (título «Nuevo pedido de venta» o «Editar pedido 6606»; `textoConfirmar` «Crear pedido» o «Guardar»).
- Cliente: `<input list>` con `catalogo.clientes` (texto libre), desactivado al editar. Fecha de hoy (solo lectura). Texto fijo
  «Línea de facturación y forma de pago: las pone la hoja».
- `TablaLineasVenta`: columnas «SKU» (`<input list>` con `moviles` + `complementos`), «Cant.» y ✕ (`aria-label` «Quitar línea n»);
  «+ Añadir línea». Un móvil ya existente (`esMovilFijo`) sale con SKU y cantidad de solo lectura (puede quitarse si no tiene OK).
  Tabla `table-fixed` con anchos en porcentaje, dentro de `overflow-x-auto`.
- Errores del servidor en el `role="alert"` de `DialogoPedidoBase`; el diálogo no se cierra si falla.

- [ ] **Step 1:** Tests que fallan: `formularioVenta.test.ts` (validación, `cuerpoPedido` con un móvil × 2 y una GLS24 × 1,
  `lineasDePedido` marca los móviles como fijos); `PedidoVentaDialog.test.tsx` (con `renderConRouter`): crear manda
  `POST /api/ventas/simulador/pedidos` con `{ cliente, lineas: [{ idVFila: null, sku, cantidad }] }` y `Idempotency-Key`; sin cliente
  enseña «Falta el cliente.» y no llama; editar manda `PUT .../pedidos/6606/lineas` sin la línea quitada; un 400 del servidor se ve
  en el aviso y el diálogo sigue abierto.
- [ ] **Step 2:** `VITEST_MAX_WORKERS=3 npx vitest run src/modules/telefonos/pedidos/simulador/` → FAIL.
- [ ] **Step 3:** Implementar. **Step 4:** → PASS; `npx tsc -b`; `npx eslint src/modules/telefonos/pedidos/simulador`.
- [ ] **Step 5: Commit** `feat(ventas): formulario Nuevo / Editar pedido de venta`.

### Task 11: Botón, menú ⋮, ✕ por línea y avisos en la vista de bloques

**Files:**
- Modify: `VistaSimulador.tsx`, `CabeceraPedidoVenta.tsx`, `LineasPedidoVenta.tsx`, `bloques.ts`
- Test: `VistaSimulador.test.tsx`, `bloques.test.ts`; fixture nueva `P6606` (ERP, `editable: true`) en
  `src/modules/telefonos/test/datosSimulador.ts`

Comportamiento:
- Barra: botón «+ Nuevo pedido» (solo con `estado.escribir`) que abre `PedidoVentaDialog`.
- Menú ⋮ con `pedido.editable`: «Editar…» (abre el diálogo con el pedido) y «Cancelar pedido…» (`ConfirmDialog`: título «Cancelar
  el pedido 6606», descripción «Se quitan de la hoja las líneas sin OK. Las que ya tienen OK se quedan.», acción «Cancelar pedido»).
- ✕ en la última columna de las líneas con `idVFila` y sin OK de un pedido `editable` (`aria-label` «Quitar SKU del pedido»), con
  `ConfirmDialog` («Quitar la línea», acción «Quitar»); también en las filas de complemento con `idVFila`.
- Estado de línea: `porCrear` → etiqueta «⏳ por crear en la hoja»; `porBorrar` → «⏳ por quitar de la hoja».
- Cabecera: con `numeroCambiadoDe` → etiqueta ámbar «Número cambiado de 6606 a 6607» (`max-md:hidden` como el resto de chips, y el
  texto completo en el `title`).
- `bloques.ts`: `editable(p)` (lo manda el servidor; helper solo para leerlo) y que `pendientes(p)` no cuente las líneas `porBorrar`.

- [ ] **Step 1:** Tests que fallan (`VistaSimulador.test.tsx`): el botón abre el diálogo; sin `escribir` no hay botón; «Editar…» y
  «Cancelar pedido…» solo en `P6606`; cancelar manda `POST .../pedidos/6606/cancelar`; el ✕ manda `DELETE .../lineas/<idVFila>`
  tras confirmar; una línea con OK no tiene ✕; «por crear en la hoja» y «Número cambiado de 6606 a 6607» se ven.
- [ ] **Step 2:** → FAIL. **Step 3:** Implementar. **Step 4:** → PASS; suite de la web completa
  (`VITEST_MAX_WORKERS=3 npx vitest run`: solo el fallo conocido de `PedidosFiltros`); `npx tsc -b`; `npx eslint .`.
- [ ] **Step 5:** Prueba visual de escritorio (regla del móvil): las capturas de referencia de Pedidos › Simulador a 1280, 1366 y 1920
  sin la fase 2 deben dar 0 píxeles de diferencia; con la fase 2, capturas nuevas para el guion.
- [ ] **Step 6: Commit** `feat(ventas): nuevo pedido, editar, cancelar y quitar líneas desde la vista de bloques`.

### Task 12: Guion de preprod, E2E y documentación

**Files:**
- Create: `Apuntes/preprod/ventas-simulador-entrega2-preprod.md` (privado, fuera del repo)
- Modify: `tests/e2e/ventas-simulador.spec.ts` (web): casos E1-E8; `docs/superpowers/specs/2026-12-14-ventas-simulador-registro-design.md`
  (raíz): §8 con `Venta_fila` y las decisiones de este plan

Casos de preprod (sobre la **misma copia** del Simulador de preprod (su id, en Apuntes), con la cuenta del ERP como Editor):

| # | Caso | Esperado |
|---|---|---|
| E1 | Nuevo pedido: cliente de prueba, `i15Proesim256AzulA` × 2 y GLS24 × 1 | 3 filas nuevas al final con A = siguiente Order id, B/C del último pedido del cliente, D hoy (fecha de verdad), F, G, H; reservas en las dos líneas al momento; tras la lectura, sin «Cambiada en el Simulador» |
| E2 | Marca: Claude web mueve a mano una fila **de otro pedido** encima del nuevo | El ERP sigue escribiendo L/M en la fila correcta (por la marca) |
| E3 | Editar: añadir `i16256BlancoA` × 1 | Fila insertada antes de la GLS24 del pedido |
| E4 | Quitar una línea sin OK (✕) | Fila borrada de la hoja; la `Pedido_fila` cerrada y su reserva suelta |
| E5 | Cambiar la GLS24 × 1 por GLS72 × 2 | G y H cambiados en su fila |
| E6 | Choque de Order id: Claude web escribe a mano una fila con el número que va a usar el ERP justo antes de crear | «Número cambiado de N a N+1» y las filas del ERP con N+1 |
| E7 | Cancelar un pedido con una línea con OK | Se borran las demás; la del OK se queda; el pedido sigue |
| E8 | Interruptor apagado | Sin botón ni menú; todo lo nuevo da 409 |

- [ ] **Step 1:** Escribir el guion (P0 copia lista, P1 estado, P2 despliegue desde la rama, casos E1-E8, medidas: tiempo de la
  búsqueda de marcas por pasada, errores SQL, cola vacía; PF vuelta a `main`) con el mismo formato que el de la entrega 1.
- [ ] **Step 2:** Casos E1, E3, E4, E5, E7 y E8 en el E2E (datos por API, limpieza al final; los IMEIs por entorno).
- [ ] **Step 3:** Spec §8 al día. **Step 4: Commit** (web y raíz por separado).

---

## Revisión del plan contra la spec

| Spec | Dónde |
|---|---|
| §2.8 los creados en el ERP se editan enteros | Tasks 7, 8, 10, 11 (con la decisión 7: cliente y fecha fijos, SKU de móvil por quitar y añadir) |
| §2.10 «SKU × n» | Task 7 (`crear`), Task 10 |
| §2.11 marcas ocultas con respaldo por huella | Tasks 3, 5, 6 (respaldo: las filas sin marca siguen por huella) |
| §2.12 turno del Order id con comprobación | Tasks 4 (reglas 3 y 14), 5 |
| §5 crear pedido (al final, B y C del último pedido del cliente) | Task 4 regla 2, Task 3 |
| §5 añadir línea antes de la GLS | Task 4 regla 4 y 13 |
| §5 quitar línea / cambiar SKU o cantidad, solo sin OK y sin facturar | Tasks 4 (5-9), 7 |
| §6 «+ Nuevo pedido», Editar…, Cancelar pedido…, ✕ | Tasks 10, 11 |
| §7 marca perdida, otro script a la vez, choque de Order id, facturado mientras se edita | Tasks 4, 5, 7 |
| §8 datos | Task 1 (con la decisión 1) |
| §10 pruebas: hoja falsa, revisión por tarea, preprod con la copia, E2E | Tasks 1-11 (tests), Task 12 |
