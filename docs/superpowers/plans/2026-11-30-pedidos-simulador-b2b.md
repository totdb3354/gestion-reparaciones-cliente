# Pedidos · Fase 1 del Simulador (parte de hoy: lectura, reserva y vista) — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** El ERP lee las líneas del cliente B2B del Simulador, les reserva un IMEI con las reglas de las webs y las enseña en una vista
«Simulador» de «Pedidos». Logística sigue tecleando el IMEI en el Simulador y el ERP lo recoge.

**Architecture:**
- Las líneas van en `Pedido_fila` con `ORIGEN = 'SIMULADOR'` y `CANAL = 'SIMULADOR'`, así se reutilizan la reserva (`Reservas` y
  `Reparto`), la celda, el historial y la tabla de la web.
- Un planificador puro (`SincroSimulador`) compara cada lectura del Sheet con lo que ya hay. Un componente
  (`LecturaSimulador`) lo ejecuta dentro de la vuelta de `LecturaFilas`, justo antes de la pasada de reservas.
- La web añade el selector «Pedidos | Simulador (n)» y pide la lista con `vista=simulador`.

**Tech Stack:** Spring Boot 3.3 (Java 17, JdbcTemplate, MariaDB), React + TanStack Query + Vitest (web), API de Google Sheets v4
(solo lectura).

**Spec:** `docs/superpowers/specs/2026-11-30-pedidos-simulador-b2b-design.md`. Prototipo:
`docs/superpowers/specs/assets/2026-11-30-pedidos-simulador-b2b-prototipo.html`.

## Global Constraints

- **Hoy no se escribe nada en el Simulador.** La escritura de la columna L y el picado en el ERP son la parte de mañana (otro plan).
  Las líneas del Simulador son **no editables** en el ERP.
- Las líneas del Simulador **no salen** en la vista «Pedidos». Tampoco entran en etiquetas, envíos, «falta enviar», el libro de
  Amazon, `/vendidos`, el plugin web, los sincronizados ni el traspaso. Las consultas que ya filtran por `ORIGEN = 'SHIPPYPRO'`
  se quedan como están.
- Reglas de reserva = las de las webs (`Reparto.puestoWeb`). Prioridad: AMAZON y AMAZON_STOCKROOM 1, DISTRIBUIDORES 2,
  **SIMULADOR 3**, PARTICULARES 4, BACKIPHONE 5.
- `Canal.SIMULADOR.esWeb()` es **false** y `esAmazon()` es **false**.
- **Identidad de una línea:** Order id + SKU + su orden entre las líneas del mismo pedido y SKU, en el orden del Sheet. **Nunca** el
  número de fila. En el ERP: PEDIDO = Order id; POSICION = un contador del pedido (1, 2, 3…) que da el ERP al insertar. La clave
  única `(CANAL, PEDIDO, POSICION)` ya existe.
- **Entra un pedido** cuando tiene al menos una línea de móvil con la L vacía, del cliente del ajuste y con fecha de los últimos 14
  días. Entonces entran **todas** sus líneas de móvil: las que ya tienen IMEI, cerradas con él. Así el orden de las líneas cuadra
  siempre.
- **Línea de móvil:** su SKU cumple `^i(\d|air)` sin distinguir mayúsculas, el mismo criterio que el script del marketplace B2B.
  GLS24, 12M10 y las cajas no entran.
- **Texto en la L** (`strip`, en minúsculas, sin tildes). Se traduce a las marcas que ya existen en «Pedidos», con
  `MARCA_NOTA = 'Simulador: <texto original>'`:
  - «cancelar», «cancelado», «cancelada» o «no» → `MARCA = 'CANCELADO'`: no cuenta como pendiente y la reserva se suelta;
  - cualquier otro texto que no sea un IMEI de 15 cifras, también «rev» (el móvil elegido se está revisando) → `MARCA = 'EN_REVISION'`:
    pendiente y sin reserva;
  - si la L vuelve a quedar vacía, se quita la marca (y vuelve a reservar). Si pasa a ser un IMEI, la línea se cierra con él.
  
  Solo se toca una marca cuya nota empieza por `Simulador: `. Hoy las líneas del Simulador no se pueden editar en el ERP, así que
  no hay otras.
- Ajustes, todos con valor por defecto, sin tocar `application.properties`:
  - `pedidos.simulador.activo` (`false`);
  - `pedidos.simulador.hoja` (vacío);
  - `pedidos.simulador.pestana` (`Registro actividad`);
  - `pedidos.simulador.cliente` (vacío);
  - `pedidos.simulador.dias-entrada` (`14`);
  - `pedidos.simulador.filas` (`5000`).
- No hay migración: `ORIGEN VARCHAR(10)` y `CANAL VARCHAR(20)` admiten `SIMULADOR`. Solo se actualizan los `COMMENT` del DDL de
  referencia.
- Ningún nombre de cliente, id de hoja ni dato real en el código, los tests ni `docs/`: los repos son públicos (van en Apuntes).
- Versión de la web: **0.9.51** (0.9.50 es la de los avisos en directo, de otra sesión). Si al cerrar ya hay otra 0.9.51 en
  main, la siguiente libre.
- Commits sin `Co-Authored-By`. Ramas `dev_pedidos_simulador` en servidor y web, desde `main` actualizado (`git fetch` antes).
- Servidor: `mvn -q test` pasa entero, incluido `OpenApiContractTest`, antes de cerrar. Web: `npm run check`.

---

### Task 1: Canal SIMULADOR, aceptación del maestro y prioridad en el reparto

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Canal.java:12-13`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/AceptaSku.java:38-43`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Reparto.java:104-125`
- Modify: cualquier otro `switch` sobre `Canal` que el compilador marque como no exhaustivo (en cada uno, `SIMULADOR` se comporta como `DISTRIBUIDORES` salvo que el `switch` sea de ShippyPro, que no la ve nunca: lanzar `IllegalArgumentException`)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/CanalTest.java`, `AceptaSkuTest.java`, `RepartoTest.java`

**Interfaces:**
- Produces: `Canal.SIMULADOR` (etiqueta «Simulador»), con `esWeb() == false` y `esAmazon() == false`. `AceptaSku.para(Canal.SIMULADOR, sku)` usa la columna de SKU web («nuestro»). `Reparto` reparte las filas SIMULADOR con `puestoWeb` y las ordena con rango 3.

- [ ] **Step 1: Tests que fallan**

En `CanalTest`:
```java
@Test void simuladorNoEsWebNiAmazonYNoSaleDelAjusteDeShippyPro() {
    assertEquals("Simulador", Canal.SIMULADOR.etiqueta());
    assertFalse(Canal.SIMULADOR.esWeb());
    assertFalse(Canal.SIMULADOR.esAmazon());
    assertNull(Canal.deHistorico("SIMULADOR"));
}
```
En `AceptaSkuTest`, copiando cómo construyen ya un `ProductoMaestro` los tests del archivo (mismo helper):
```java
@Test void simuladorAceptaComoDistribuidores() {
    AceptaSku a = new AceptaSku(List.of(productoConSkuWeb("i15256AzulA")));   // el helper que ya usa el archivo
    assertNotNull(a.para(Canal.SIMULADOR, "i15256AzulA"));
    assertEquals(a.para(Canal.DISTRIBUIDORES, "i15256AzulA").productos(), a.para(Canal.SIMULADOR, "i15256AzulA").productos());
}
```
En `RepartoTest` (con los helpers del archivo para crear filas y móviles; dos filas que piden el mismo SKU y un solo móvil):
```java
@Test void distribuidoresGanaAlSimuladorYElSimuladorAParticulares() {
    // tres filas del mismo SKU y fecha (DISTRIBUIDORES, SIMULADOR, PARTICULARES) y dos móviles que valen
    // → reservan DISTRIBUIDORES y SIMULADOR; PARTICULARES sin stock
}
@Test void elSimuladorUsaLasReglasDeLasWebsNuncaOtroFormato() {
    // fila SIMULADOR que pide i15esim256NegroA; único móvil i15256NegroA (SIM física) → sin reserva
}
```
Escribe los dos con los mismos helpers que usan `webBoCSoloConPedidoAoA100DelMismoColorYFormato` y el test de prioridad de canales que ya existe en `RepartoTest`. Cambia solo el canal y lo que se comprueba.

- [ ] **Step 2: Comprobar que fallan**

Run: `cd gestion-reparaciones-servidor && mvn -q test -Dtest=CanalTest,AceptaSkuTest,RepartoTest`
Expected: falla la compilación con «cannot find symbol: SIMULADOR».

- [ ] **Step 3: Implementación**

`Canal.java`:
```java
AMAZON("Amazon"), AMAZON_STOCKROOM("Amazon Stockroom"), DISTRIBUIDORES("Distribuidores"), PARTICULARES("Particulares"),
BACKIPHONE("BackiPhone"),
/** Ventas directas del Simulador de movimientos (fase 1: pedidos del cliente B2B). No es web ni Amazon: no pasa por ShippyPro. */
SIMULADOR("Simulador");
```
`AceptaSku.para`:
```java
case DISTRIBUIDORES, SIMULADOR -> nuestro;
```
`Reparto.rangoCanal`:
```java
return switch (c) {
    case AMAZON, AMAZON_STOCKROOM -> 1;
    case DISTRIBUIDORES -> 2;
    case SIMULADOR -> 3;
    case PARTICULARES -> 4;
    case BACKIPHONE -> 5;
};
```
Cambia también el comentario §2 de `ORDEN_FILAS` («… → Distribuidores → Simulador → Particulares → BACKIPHONE»). `candidato` ya
manda a `puestoWeb` todo lo que no es Amazon: no se toca.

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test -Dtest=CanalTest,AceptaSkuTest,RepartoTest`
Expected: PASS. Después `mvn -q test` entero: PASS. Si algún test de otro sitio contaba los valores de `Canal`, ajústalo.

- [ ] **Step 5: Commit**

```bash
git add -A src && git commit -m "feat(pedidos): canal Simulador (reglas de las webs, detras de Distribuidores)"
```

---

### Task 2: Leer las últimas filas de una pestaña (`ClienteSheets.leerUltimas`)

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/ClienteSheets.java` (método nuevo junto a `leerTodo`)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ClienteSheetsTest.java`

**Interfaces:**
- Produces: `public TablaHoja leerUltimas(String hoja, String pestana, FormatoHoja formato, int cuantas) throws IOException, InterruptedException`. Devuelve las filas `max(2, total - cuantas + 1) .. total` (números de fila reales del Sheet), de la A a la última columna que hace falta, en trozos de `FILAS_POR_PETICION`. Lanza `FormatoHojaException` como `leerTodo`.

- [ ] **Step 1: Test que falla** (en `ClienteSheetsTest`, con sus helpers `respuesta`, `filasDe` y `rangos`)

```java
@Test void leerUltimasPideSoloLasUltimasFilasConSuNumeroReal() throws Exception {
    FormatoHoja f = new FormatoHoja(List.of("Order id", "Fecha", "Cliente", "SKU", "IMEI"), List.of());
    String cab = "{\"values\":[[\"Order id\",\"Linea facturación\",\"Forma de pago\",\"Fecha\",\"Fecha factura\",\"Cliente\",\"SKU\","
            + "\"Cantidad\",\"Precio total\",\"Precio\",\"IVA\",\"IMEI\"]]}";
    doReturn(respuesta(cab), respuesta(filasDe("Registro actividad", 100)),
            respuesta("{\"values\":[[6572,\"X\",\"T\",46356,\"\",\"Cliente\",\"i15256AzulA\",1,454,454,\"\",\"\"]]}"))
            .when(http).sendAsync(any(HttpRequest.class), any());

    TablaHoja t = sheets.leerUltimas("hoja-1", "Registro actividad", f, 10);

    assertEquals(List.of(91), t.filas().stream().map(TablaHoja.Fila::numero).toList());
    List<String> r = rangos();
    assertTrue(r.get(2).endsWith("/values/'Registro actividad'!A91:L100"), r.get(2));
}

@Test void leerUltimasConMenosFilasQueLasPedidasEmpiezaEnLaDos() throws Exception {
    FormatoHoja f = new FormatoHoja(List.of("SKU"), List.of());
    doReturn(respuesta("{\"values\":[[\"SKU\"]]}"), respuesta(filasDe("P", 3)), respuesta("{\"values\":[[\"a\"],[\"b\"]]}"))
            .when(http).sendAsync(any(HttpRequest.class), any());
    assertEquals(List.of(2, 3), sheets.leerUltimas("h", "P", f, 5000).filas().stream().map(TablaHoja.Fila::numero).toList());
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=ClienteSheetsTest`
Expected: falla la compilación: «cannot find symbol: method leerUltimas».

- [ ] **Step 3: Implementación**

Refactoriza `leerTodo` en un método privado `leerDesde(hoja, pestana, formato, int primera)`, con todo el cuerpo actual de
`leerTodo` y el bucle empezando en `primera` en vez de en `2`. Después:
```java
public TablaHoja leerTodo(String hoja, String pestana, FormatoHoja formato) throws IOException, InterruptedException {
    return leer(hoja, pestana, formato, Integer.MAX_VALUE);
}

/** Las últimas {@code cuantas} filas de datos de la pestaña (la 1 es la cabecera), con su número real de fila. Para hojas muy
 *  largas en las que solo interesa lo reciente (el Simulador pasa de 60.000 filas). */
public TablaHoja leerUltimas(String hoja, String pestana, FormatoHoja formato, int cuantas) throws IOException, InterruptedException {
    return leer(hoja, pestana, formato, cuantas);
}
```
En `leer`, la primera fila de datos es `Math.max(2, total - cuantas + 1)`. Con `Integer.MAX_VALUE`, `total - cuantas + 1` sale
negativo, así que el resultado es `2` igual que antes. Cuidado con el desbordamiento: calcula en `long` o compara antes de restar.

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test -Dtest=ClienteSheetsTest`
Expected: PASS, también los tests que ya había de `leerTodo`.

- [ ] **Step 5: Commit**

```bash
git add -A src && git commit -m "feat(pedidos): ClienteSheets.leerUltimas para leer solo lo reciente de una pestana"
```

---

### Task 3: Planificador puro `SincroSimulador`

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/SincroSimulador.java`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/SincroSimuladorTest.java`

**Interfaces:**
- Consumes: `FilaPedido` (record ya existente; constructor corto de 14 argumentos `(id, fecha, plataforma, sku, imei, pedido, fechaCompra, origen, canal, posicion, cerradaEn, envioFecha, transportista, seguimiento)` para crear filas nuevas, el mismo que usa `SincroShippyPro`), `Canal.SIMULADOR`.
- Produces:
```java
public final class SincroSimulador {
    public static final String ORIGEN = "SIMULADOR";
    public static final String PREFIJO_NOTA = "Simulador: ";
    /** Una línea del Registro actividad, ya leída (fila real del Sheet solo para los mensajes). */
    public record Linea(int fila, String orderId, LocalDate fecha, String cliente, String sku, String imeiOTexto) {}
    public record Cierre(int idFila, String imei) {}          // imei null = la línea ya no está o cambió
    public record Nota(int idFila, String marca, String nota) {}  // marca CANCELADO o EN_REVISION; marca y nota null = quitar la marca
    public record Correccion(int idFila, String imei) {}      // fila cerrada: imei nuevo de la L, o null = reabrir sin IMEI
    public record Plan(List<FilaPedido> insertar, List<Cierre> cerrar, List<Nota> notas, List<Correccion> corregir) {}
    public static boolean esMovil(String sku);
    public static boolean esImei(String texto);               // 15 cifras exactas
    public static boolean esCancelacion(String texto);        // cancelar / cancelado / cancelada / no (sin mayúsculas ni tildes)
    /** existentes: TODAS las filas SIMULADOR (vivas y cerradas) de los pedidos que salen en {@code lineas} más las vivas de cualquier pedido. */
    public static Plan de(List<Linea> lineas, List<FilaPedido> existentes, String cliente, LocalDate hoy, int diasEntrada);
}
```

Reglas de `de`. Son las de las Global Constraints, en este orden:
1. Se queda con las líneas del cliente (`strip`, sin distinguir mayúsculas), de móvil y con `orderId` no vacío. Las agrupa por
   `orderId` y, dentro, por SKU (`strip`), en el orden de la lista, que es el del Sheet.
2. **Pedido nuevo** (ninguna fila existente con ese `pedido`): entra si alguna de sus líneas tiene la L vacía y
   `fecha >= hoy - diasEntrada`. Entonces se insertan **todas** sus líneas de móvil:
   - PLATAFORMA = cliente tal como viene; SKU; PEDIDO = orderId;
   - FECHA = la fecha de la línea, o `hoy` si no la tiene; FECHA_COMPRA = la fecha de la línea;
   - ORIGEN `SIMULADOR`, CANAL `SIMULADOR`;
   - POSICION 1, 2, 3… en el orden del Sheet;
   - IMEI = el de la L si `esImei`, si no null.
   
   Las que ya tienen IMEI van en `insertar` con su IMEI puesto. `LecturaSimulador` las cierra justo después de insertarlas (Task 5).
   El plan no las repite en `cerrar`.
3. **Pedido que ya existe:** para cada SKU se emparejan las líneas del Sheet y las filas del ERP de ese pedido y SKU, por orden. Las
   del ERP van ordenadas por POSICION. Para cada pareja con la fila del ERP **viva**:
   - L con IMEI (`esImei`) → `Cierre(id, imei)`;
   - L vacía, con la fila marcada con una nota que empieza por `PREFIJO_NOTA` → `Nota(id, null, null)`; si no, nada;
   - L de cancelación (`esCancelacion`) → `Nota(id, "CANCELADO", PREFIJO_NOTA + texto)`;
   - cualquier otro texto → `Nota(id, "EN_REVISION", PREFIJO_NOTA + texto)`.
   
   En las dos últimas no se crea la `Nota` si la fila ya tiene esa misma `marca` y `marcaNota`.

   **Manda el Simulador también después de cerrar** (usuario, 30/11). Para cada pareja con la fila del ERP **cerrada con IMEI**:
   - si la L tiene otro IMEI válido → `Correccion(id, imeiNuevo)`;
   - si la L está vacía → `Correccion(id, null)`: la fila se reabre sin IMEI y vuelve a esperar reserva;
   - si la L tiene texto → nada, porque la fila ya no está pendiente.
   
   Las filas del ERP **vivas** que se quedan sin pareja → `Cierre(id, null)`. Las líneas del Sheet sobrantes de un pedido que ya
   existe (alguien añadió una línea más) → se insertan con POSICION = máx. de POSICION del pedido + 1, + 2… y la misma regla de
   IMEI.
4. Las filas vivas de un pedido que no sale en `lineas` → `Cierre(id, null)`. Con 5.000 filas, eso solo pasa si se borró el pedido
   entero.

- [ ] **Step 1: Tests que fallan** (todos en `SincroSimuladorTest`; helper `linea(fila, oid, sku, imei)` con fecha `HOY` y cliente `"Cli"`, y `viva(id, oid, sku, pos)` / `cerrada(id, oid, sku, pos, imei)` que construyen `FilaPedido` SIMULADOR)

```java
static final LocalDate HOY = LocalDate.of(2026, 11, 30);

@Test void pedidoNuevoEntraEnteroConSuOrdenYSoloLineasDeMovil() {
    var p = SincroSimulador.de(List.of(linea(10, "6572", "i15256AzulA", ""), linea(11, "6572", "i15256AzulA", "356001112223331"),
            linea(12, "6572", "GLS24", "")), List.of(), "cli", HOY, 14);
    assertEquals(List.of(1, 2), p.insertar().stream().map(FilaPedido::posicion).toList());
    assertNull(p.insertar().get(0).imei());
    assertEquals("356001112223331", p.insertar().get(1).imei());
    assertTrue(p.cerrar().isEmpty(), "las nuevas con IMEI las cierra LecturaSimulador al insertarlas");
}
@Test void pedidoSinNingunaLineaVaciaOAntiguoNoEntra() {
    assertTrue(SincroSimulador.de(List.of(linea(10, "1", "i15256AzulA", "356001112223331")), List.of(), "Cli", HOY, 14).insertar().isEmpty());
    var vieja = new SincroSimulador.Linea(10, "2", HOY.minusDays(15), "Cli", "i15256AzulA", "");
    assertTrue(SincroSimulador.de(List.of(vieja), List.of(), "Cli", HOY, 14).insertar().isEmpty());
}
@Test void otroClienteNoEntra() {
    assertTrue(SincroSimulador.de(List.of(new SincroSimulador.Linea(10, "3", HOY, "Otro", "i15256AzulA", "")), List.of(), "Cli", HOY, 14)
            .insertar().isEmpty());
}
@Test void imeiTecleadoEnElSimuladorCierraLaFilaConEseImei() {
    var p = SincroSimulador.de(List.of(linea(20, "6572", "i15256AzulA", "356001112223331")), List.of(viva(7, "6572", "i15256AzulA", 1)), "Cli", HOY, 14);
    assertEquals(List.of(new SincroSimulador.Cierre(7, "356001112223331")), p.cerrar());
}
@Test void unaLineaBorradaArribaNoDescuadraLasDeDebajo() {
    // ERP: AzulA pos1 (id 1), AzulA pos2 (id 2), RosaA pos3 (id 3). En el Sheet se borra la 1.ª AzulA: queda AzulA, RosaA.
    var p = SincroSimulador.de(List.of(linea(30, "6572", "i15256AzulA", ""), linea(31, "6572", "i15256RosaA", "")),
            List.of(viva(1, "6572", "i15256AzulA", 1), viva(2, "6572", "i15256AzulA", 2), viva(3, "6572", "i15256RosaA", 3)), "Cli", HOY, 14);
    assertEquals(List.of(new SincroSimulador.Cierre(2, null)), p.cerrar());   // sobra la 2.ª AzulA; RosaA sigue emparejada
    assertTrue(p.insertar().isEmpty());
}
@Test void notaEnLaLEsUnaMarcaYSeQuitaAlVaciarse() {
    var conNota = SincroSimulador.de(List.of(linea(40, "6572", "i15256AzulA", "Otro color")), List.of(viva(9, "6572", "i15256AzulA", 1)), "Cli", HOY, 14);
    assertEquals(List.of(new SincroSimulador.Nota(9, "EN_REVISION", "Simulador: Otro color")), conNota.notas());
    FilaPedido marcada = conMarca(viva(9, "6572", "i15256AzulA", 1), "EN_REVISION", "Simulador: Otro color");
    assertTrue(SincroSimulador.de(List.of(linea(40, "6572", "i15256AzulA", "Otro color")), List.of(marcada), "Cli", HOY, 14).notas().isEmpty());
    assertEquals(List.of(new SincroSimulador.Nota(9, null, null)),
            SincroSimulador.de(List.of(linea(40, "6572", "i15256AzulA", "")), List.of(marcada), "Cli", HOY, 14).notas());
}
@Test void pedidoEnteroBorradoCierraSusVivas() {
    assertEquals(List.of(new SincroSimulador.Cierre(5, null)),
            SincroSimulador.de(List.of(), List.of(viva(5, "6500", "i15256AzulA", 1)), "Cli", HOY, 14).cerrar());
}
@Test void lineaAnadidaAUnPedidoQueYaExisteEntraDetras() {
    var p = SincroSimulador.de(List.of(linea(50, "6572", "i15256AzulA", ""), linea(51, "6572", "i15256AzulA", "")),
            List.of(viva(1, "6572", "i15256AzulA", 1), cerrada(2, "6572", "i14128AzulA", 2, "356001112223349")), "Cli", HOY, 14);
    assertEquals(List.of(3), p.insertar().stream().map(FilaPedido::posicion).toList());
}
@Test void cancelarEsLaMarcaCanceladoYRevEsEnRevision() {
    var p = SincroSimulador.de(List.of(linea(60, "6572", "i15256AzulA", "Cancelar"), linea(61, "6572", "i15256RosaA", "rev")),
            List.of(viva(1, "6572", "i15256AzulA", 1), viva(2, "6572", "i15256RosaA", 2)), "Cli", HOY, 14);
    assertEquals(List.of(new SincroSimulador.Nota(1, "CANCELADO", "Simulador: Cancelar"),
            new SincroSimulador.Nota(2, "EN_REVISION", "Simulador: rev")), p.notas());
    assertTrue(p.cerrar().isEmpty());
    assertTrue(SincroSimulador.esCancelacion(" NO "));
    assertFalse(SincroSimulador.esCancelacion("Otro color"));
}
@Test void elSimuladorMandaTambienSobreUnaFilaYaCerrada() {
    var cambiado = SincroSimulador.de(List.of(linea(70, "6572", "i15256AzulA", "356001112223380")),
            List.of(cerrada(4, "6572", "i15256AzulA", 1, "356001112223372")), "Cli", HOY, 14);
    assertEquals(List.of(new SincroSimulador.Correccion(4, "356001112223380")), cambiado.corregir());
    var vaciado = SincroSimulador.de(List.of(linea(70, "6572", "i15256AzulA", "")),
            List.of(cerrada(4, "6572", "i15256AzulA", 1, "356001112223372")), "Cli", HOY, 14);
    assertEquals(List.of(new SincroSimulador.Correccion(4, null)), vaciado.corregir());
    var igual = SincroSimulador.de(List.of(linea(70, "6572", "i15256AzulA", "356001112223372")),
            List.of(cerrada(4, "6572", "i15256AzulA", 1, "356001112223372")), "Cli", HOY, 14);
    assertTrue(igual.corregir().isEmpty());
}
@Test void esImeiSolo15Cifras() {
    assertTrue(SincroSimulador.esImei("356001112223331"));
    assertFalse(SincroSimulador.esImei("35938853083255"));
    assertFalse(SincroSimulador.esImei("Ofrecer A-"));
}
```
`conMarca` crea la fila con `marca` y `marcaNota` usando el constructor largo de `FilaPedido`, el de 23 argumentos «sin asociar»
que sale en `FilaPedido.java:72-79`.

- [ ] **Step 2: Comprobar que fallan**

Run: `mvn -q test -Dtest=SincroSimuladorTest`
Expected: falla la compilación: «cannot find symbol: class SincroSimulador».

- [ ] **Step 3: Implementación**

Escribe `SincroSimulador` siguiendo las reglas 1 a 4. `esMovil`: `sku != null && sku.strip().matches("(?i)^i(\\d|air).*")`.
`esImei`: `texto != null && texto.strip().matches("\\d{15}")`. El texto de la L llega con `strip()`. Un IMEI numérico del Sheet
llega ya como texto de cifras (lo convierte `LecturaSimulador`).

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test -Dtest=SincroSimuladorTest`
Expected: PASS (11 tests).

- [ ] **Step 5: Commit**

```bash
git add -A src && git commit -m "feat(pedidos): SincroSimulador, plan puro de altas, cierres y notas desde el Registro actividad"
```

---

### Task 4: Consultas del DAO para el Simulador y reservas que lo incluyen

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Reservas.java:202-204`
- Modify: `gestion-reparaciones-servidor/sql/migracion-pedidos-tabla.sql:65-66` (solo los `COMMENT`)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/FilasDAOTest.java`, `ReservasTest.java`

**Interfaces:**
- Produces (en `FilasDAO`):
```java
public List<FilaPedido> deSimulador(Collection<String> pedidos);                  // todas las SIMULADOR de esos pedidos + todas las vivas SIMULADOR
public void cerrarSimulador(int idFila, String imei, LocalDateTime ahora);        // imei null: solo cierra; con imei: lo pone (apunte TIPO IMEI sin usuario) y cierra
public void corregirSimulador(int idFila, String imei, LocalDateTime ahora);       // fila SIMULADOR cerrada: imei nuevo (UPDATE IMEI + apunte TIPO IMEI sin usuario, IMEI_ANTERIOR el viejo) o null = reabrir (CERRADA_EN NULL, IMEI NULL, apunte)
public void quitarImeiSimulador(int idFila, LocalDateTime ahora);                 // fila SIMULADOR cerrada cuya línea desapareció del Sheet: IMEI = NULL (sigue cerrada) + apunte TIPO IMEI sin usuario, IMEI_ANTERIOR el que tenía
public void notaSimulador(int idFila, String marca, String nota, LocalDateTime ahora); // marca null: quita MARCA/MARCA_NOTA; si no, MARCA=marca (CANCELADO o EN_REVISION), MARCA_NOTA=nota, MARCA_EN=ahora
public List<FilaPedido> delPeriodo(LocalDate desde, LocalDate hasta, boolean simulador);
public List<FilaPedido> buscar(String texto, int tope, boolean simulador);
```
  Las firmas viejas `delPeriodo(desde, hasta)` y `buscar(texto, tope)` delegan con `simulador = false`.
- `SQL_CON_RESERVA_O_ESPERANDO` y `SQL_SHIPPYPRO_CON_IMEI_DESDE` pasan a `ORIGEN IN ('SHIPPYPRO', 'SIMULADOR')`, así una línea del
  Simulador con IMEI cuenta como «ya puesto» y no se reserva a nadie. `Reservas.espera` acepta los dos orígenes.

- [ ] **Step 1: Tests que fallan** (`FilasDAOTest` usa un `JdbcTemplate` simulado: comprueba el SQL y los argumentos, como los tests que ya tiene)

```java
@Test void laVistaPedidosNoTraeLasDelSimuladorYLaDelSimuladorSoloEsas() {
    dao.delPeriodo(LocalDate.of(2026, 11, 1), LocalDate.of(2026, 11, 30), false);
    dao.delPeriodo(LocalDate.of(2026, 11, 1), LocalDate.of(2026, 11, 30), true);
    // captura el SQL de las dos llamadas a jdbc.query(...)
    // 1.ª contiene "ORIGEN <> 'SIMULADOR'"; 2.ª contiene "ORIGEN = 'SIMULADOR'"
}
@Test void buscarTambienSeparaLasVistas() { /* igual con buscar(texto, 500, false/true) */ }
@Test void lasReservasYLosYaPuestosIncluyenElSimulador() {
    assertTrue(FilasDAO.SQL_CON_RESERVA_O_ESPERANDO.contains("ORIGEN IN ('SHIPPYPRO', 'SIMULADOR')"));
    assertTrue(FilasDAO.SQL_SHIPPYPRO_CON_IMEI_DESDE.contains("ORIGEN IN ('SHIPPYPRO', 'SIMULADOR')"));
}
@Test void lasDeShippyProSiguenSinVerElSimulador() {
    for (String sql : List.of(FilasDAO.SQL_VIVAS_SHIPPYPRO, FilasDAO.SQL_VENDIDOS, FilasDAO.SQL_VENDIDOS_RESERVADOS, FilasDAO.SQL_POR_BUSCAR))
        assertFalse(sql.contains("SIMULADOR"), sql);
}
@Test void cerrarSimuladorConImeiPoneElImeiApuntaYCierra() {
    dao.cerrarSimulador(7, "356001112223331", LocalDateTime.of(2026, 11, 30, 13, 0));
    // verifica jdbc.update con un UPDATE ... SET IMEI = ?, CERRADA_EN = ? WHERE ID_FILA = ? AND ORIGEN = 'SIMULADOR' AND CERRADA_EN IS NULL
    // y el INSERT del apunte (SQL_CAMBIO) con IMEI_ANTERIOR null e IMEI_NUEVO el nuevo, ID_USU null
}
@Test void corregirSimuladorCambiaElImeiOReabreYApunta() { /* UPDATE ... SET IMEI = ? ... WHERE ID_FILA = ? AND ORIGEN = 'SIMULADOR' AND CERRADA_EN IS NOT NULL; con null: SET IMEI = NULL, CERRADA_EN = NULL; y el apunte con IMEI_ANTERIOR el viejo */ }
@Test void quitarImeiSimuladorDejaLaFilaCerradaSinImeiYApunta() { /* UPDATE ... SET IMEI = NULL WHERE ID_FILA = ? AND ORIGEN = 'SIMULADOR' AND CERRADA_EN IS NOT NULL, y el apunte con IMEI_ANTERIOR el que tenía */ }
@Test void notaSimuladorPoneYQuitaLaMarca() { /* UPDATE ... MARCA = ?, MARCA_NOTA = ? (CANCELADO o EN_REVISION) / MARCA = NULL, MARCA_NOTA = NULL ... AND ORIGEN = 'SIMULADOR' */ }
```
En `ReservasTest`, añade una fila viva `ORIGEN "SIMULADOR"`, `CANAL SIMULADOR`, sin IMEI ni marca, al caso base que ya reserva
una fila de ShippyPro. Comprueba que también se reserva con `dao.reservar`. Una fila SIMULADOR con marca no se reserva.

- [ ] **Step 2: Comprobar que fallan**

Run: `mvn -q test -Dtest=FilasDAOTest,ReservasTest`
Expected: FAIL (métodos inexistentes o SQL sin el origen).

- [ ] **Step 3: Implementación**

```java
static final String SQL_DEL_PERIODO = SQL_FILAS + " WHERE ORIGEN %s 'SIMULADOR' AND ((FECHA BETWEEN ? AND ?) OR CERRADA_EN IS NULL)"
        + " ORDER BY FECHA, ID_FILA";
```
y lo mismo en `SQL_BUSCAR`: `WHERE ORIGEN %s 'SIMULADOR' AND (<la condición de ahora entre paréntesis>)`. Rellena `%s` con
`String.format(sql, simulador ? "=" : "<>")`. Si algún test viejo de `FilasDAOTest` compara el SQL literal, ajústalo.
```java
static final String SQL_SIMULADOR_DE_PEDIDOS = SQL_FILAS + " WHERE ORIGEN = 'SIMULADOR' AND (CERRADA_EN IS NULL OR PEDIDO IN (%s))"
        + " ORDER BY PEDIDO, POSICION";
static final String SQL_VIVAS_SIMULADOR = SQL_FILAS + " WHERE ORIGEN = 'SIMULADOR' AND CERRADA_EN IS NULL ORDER BY PEDIDO, POSICION";
static final String SQL_CERRAR_SIMULADOR = "UPDATE Pedido_fila SET IMEI = COALESCE(?, IMEI), CERRADA_EN = ?"
        + " WHERE ID_FILA = ? AND ORIGEN = 'SIMULADOR' AND CERRADA_EN IS NULL";
static final String SQL_NOTA_SIMULADOR = "UPDATE Pedido_fila SET MARCA = ?, MARCA_NOTA = ?, MARCA_EN = ?, MARCA_USU = NULL"
        + " WHERE ID_FILA = ? AND ORIGEN = 'SIMULADOR' AND CERRADA_EN IS NULL";
```
En `deSimulador`, sin pedidos usa `SQL_VIVAS_SIMULADOR`; con pedidos, en tandas de `TANDA` como `deShippyPro`, quitando
duplicados por id. `cerrarSimulador` con IMEI hace el UPDATE y, si actualizó 1 fila, añade el apunte con `SQL_CAMBIO`
`(idFila, null, ahora, null, imei)`. Corta el IMEI con `AnchosNsys.corta(imei, AnchosPedidos.IMEI)`. `notaSimulador` apunta
`TIPO 'MARCA'` o `'MARCA_QUITADA'` con `SQL_CAMBIO_RESERVA`, igual que las marcas manuales (mira cómo lo hace el método de marcas
del DAO y copia el `DETALLE`).

`Reservas.espera`:
```java
return ("SHIPPYPRO".equals(f.origen()) || SincroSimulador.ORIGEN.equals(f.origen()))
        && f.viva() && f.marca() == null && !conImei(f) && f.canal() != null;
```
En `migracion-pedidos-tabla.sql` cambia solo los `COMMENT`: ORIGEN «SHIPPYPRO, HISTORICO o SIMULADOR»; CANAL «…, BACKIPHONE o
SIMULADOR».

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test -Dtest=FilasDAOTest,ReservasTest` y después `mvn -q test`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A src sql && git commit -m "feat(pedidos): consultas del Simulador; la reserva y los ya puestos lo incluyen; la vista Pedidos no"
```

---

### Task 5: `LecturaSimulador` en la vuelta de lectura

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/LecturaSimulador.java`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/LecturaFilas.java` (constructor `@Autowired` con `LecturaSimulador simulador`; constructores de prueba con `null`; en `vuelta()`, **antes** del bloque `if (reservas != null)` de la línea 194)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/LecturaSimuladorTest.java`, `LecturaFilasTest.java`

**Interfaces:**
- Consumes: `ClienteSheets.leerUltimas` (Task 2), `SincroSimulador.de` (Task 3), `FilasDAO.deSimulador/insertar/cerrarSimulador/notaSimulador` (Task 4).
- Produces:
```java
@Component
public class LecturaSimulador {
    static final String AVISO = "No se pudo leer el Simulador";
    static final FormatoHoja FORMATO = new FormatoHoja(List.of("Order id", "Fecha", "Cliente", "SKU", "IMEI"), List.of());
    public LecturaSimulador(ClienteSheets sheets, FilasDAO dao,
            @Value("${pedidos.simulador.activo:false}") boolean activo, @Value("${pedidos.simulador.hoja:}") String hoja,
            @Value("${pedidos.simulador.pestana:Registro actividad}") String pestana, @Value("${pedidos.simulador.cliente:}") String cliente,
            @Value("${pedidos.simulador.dias-entrada:14}") int diasEntrada, @Value("${pedidos.simulador.filas:5000}") int filas);
    /** Lee, planifica y aplica. Devuelve null si fue bien o está apagada; el texto del aviso si falló (la vuelta sigue). */
    public String pasada(LocalDateTime ahora);
}
```

Comportamiento de `pasada`:
- Apagada, o con `hoja` o `cliente` vacíos → `null` y no hace nada (el log de arranque lo dice una vez con `log.info`).
- `leerUltimas`; de cada fila de `TablaHoja` saca una `Linea`:
  - `fila` = número real;
  - `orderId` = `TablaHoja.texto` de «Order id». Un número entero (6572.0) se pasa a «6572» sin decimales;
  - `fecha` = `TablaHoja.fecha(...)` → `toLocalDate()`, o null;
  - `cliente` y `sku` con `texto`;
  - `imeiOTexto`: si la celda es un número, `asLong()` en texto; si no, `texto` o «».
- `SincroSimulador.de(lineas, dao.deSimulador(pedidosDeLasLineas), cliente, ahora.toLocalDate(), diasEntrada)`.
- Aplica el plan en este orden:
  1. `dao.insertar(plan.insertar())`;
  2. tras insertar, relee `dao.deSimulador(pedidosInsertados)` y, para cada insertada (por pedido + posición): si trae IMEI,
     `cerrarSimulador(id, imei, ahora)`; si trae marca (CANCELADO o EN_REVISION, con su nota «Simulador: …»),
     `notaSimulador(id, marca, nota, ahora)`, porque `SQL_INSERTAR` no escribe las columnas de marca;
  3. **primero** `quitarImeiSimulador` y `corregirSimulador` (pasos 5 y 6), **después** los `Cierre`: así un IMEI que se movió de
     línea se suelta antes de ponerlo en otra. Antes de poner un IMEI (Cierre, Corrección o insertada), si ese IMEI ya está en otra
     fila SIMULADOR viva o cerrada de la base, no se pone: `log.warn` y aviso «IMEI repetido en el Simulador» (sin el IMEI en el log);
  4. `cerrarSimulador(c.idFila(), c.imei(), ahora)` para todos los `Cierre` del plan;
  5. `notaSimulador(n.idFila(), n.marca(), n.nota(), ahora)` para las notas (último);
  5. `corregirSimulador(c.idFila(), c.imei(), ahora)` para las correcciones;
  6. `quitarImeiSimulador(id, ahora)` para cada id de `plan.quitarImei()`.

  (Revisión de la Task 3: el `Plan` lleva una quinta lista, `quitarImei`. El emparejamiento va primero por IMEI exacto y después por
  orden; las filas cerradas sin IMEI no se emparejan; al cerrar una fila con marca del Simulador también llega `Nota(id, null, null)`.)
- Si `ClienteSheets` o `FormatoHojaException` fallan → `log.warn` solo con la clase de la excepción y devuelve `AVISO`. Si el plan
  da `RuntimeException` → lo mismo.

En `LecturaFilas.vuelta()`, justo antes de la pasada de reservas:
```java
if (simulador != null) {
    String aviso = simulador.pasada(LocalDateTime.now(clock));
    if (aviso != null) avisos.add(aviso);
}
```
Así el aviso sale en la píldora de fuentes con los demás. Si ShippyPro falla antes, la vuelta termina sin leer el Simulador. Es lo
mismo que pasa hoy con las reservas, y está aceptado para la fase 1.

- [ ] **Step 1: Tests que fallan** (`LecturaSimuladorTest`, con `ClienteSheets` y `FilasDAO` simulados)

```java
@Test void apagadaNoLeeNada() {
    new LecturaSimulador(sheets, dao, false, "h", "Registro actividad", "Cli", 14, 5000).pasada(AHORA);
    verifyNoInteractions(sheets, dao);
}
@Test void insertaElPedidoNuevoYCierraConSuImeiLaLineaQueYaLoTenia() throws Exception {
    // leerUltimas devuelve 2 filas del pedido 6572: una vacía y otra con 356001112223331 (número en la celda)
    // deSimulador: 1.ª vez vacío; 2.ª vez (tras insertar) las dos filas con id 11 (pos 1) y 12 (pos 2)
    // verifica: insertar 2 filas; cerrarSimulador(12, "356001112223331", AHORA)
}
@Test void siElSheetFallaDevuelveElAvisoYNoTocaLaBase() throws Exception {
    when(sheets.leerUltimas(any(), any(), any(), anyInt())).thenThrow(new IOException("x"));
    assertEquals(LecturaSimulador.AVISO, new LecturaSimulador(sheets, dao, true, "h", "Registro actividad", "Cli", 14, 5000).pasada(AHORA));
    verify(dao, never()).insertar(any());
}
```
En `LecturaFilasTest`: un test que, con un `LecturaSimulador` simulado que devuelve el aviso, comprueba que la lectura se guarda
`OK` con ese aviso en el mensaje y que la pasada de reservas se hace **después**. Usa `InOrder`, como se verifica ya el orden de
otras llamadas en ese archivo.

- [ ] **Step 2: Comprobar que fallan**

Run: `mvn -q test -Dtest=LecturaSimuladorTest,LecturaFilasTest`
Expected: falla la compilación.

- [ ] **Step 3: Implementación** (como arriba)

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test -Dtest=LecturaSimuladorTest,LecturaFilasTest` y después `mvn -q test`, incluido `OpenApiContractTest`.
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A src && git commit -m "feat(pedidos): lectura del Simulador en la vuelta, antes de las reservas (apagada por defecto)"
```

---

### Task 6: API: `vista=simulador` y líneas del Simulador no editables

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilasController.java:71-79` y las comprobaciones de `HISTORICO` de las líneas 90, 111, 146, 182 y 219
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/VistaFilas.java:74-85` y `:207-208`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/FilasControllerTest.java`, `VistaFilasTest.java` (o donde estén los tests de `VistaFilas`), `controller/RolesPedidosTest.java`

**Interfaces:**
- Produces:
  - `GET /api/pedidos/filas?vista=simulador` (parámetro opcional `vista`: `pedidos`, por defecto, o `simulador`; cualquier otro valor → 400);
  - `VistaFilas.filas(desde, hasta, buscar, boolean simulador)`, con la firma vieja delegando en `false`;
  - `FilaVista.editable == false` en las filas `ORIGEN SIMULADOR`;
  - los endpoints que cambian una fila (IMEI, marca, falta enviar, cancelar, validar) responden **409** «Esta línea es del Simulador: el IMEI se teclea allí» si la fila es del Simulador;
  - `recomendados` funciona igual que en una fila de ShippyPro, solo para leer.

- [ ] **Step 1: Tests que fallan**

```java
// FilasControllerTest
@Test void laVistaSimuladorPideSoloEsasFilas() { /* GET con vista=simulador → vista.filas(..., true) */ }
@Test void unaVistaDesconocidaEs400() { /* vista=otra → 400 */ }
@Test void ponerImeiEnUnaLineaDelSimuladorEs409() { /* fila con origen SIMULADOR → 409 con el texto */ }
// VistaFilasTest
@Test void lasDelSimuladorNoSonEditables() { /* FilaPedido ORIGEN SIMULADOR → FilaVista.editable() == false */ }
// RolesPedidosTest: el TECNICO sigue sin ver /api/pedidos/filas (403) también con vista=simulador
```
Escríbelos con el mismo esqueleto (MockMvc o llamada directa) que los tests vecinos de esos archivos.

- [ ] **Step 2: Comprobar que fallan**

Run: `mvn -q test -Dtest=FilasControllerTest,VistaFilasTest,RolesPedidosTest`
Expected: FAIL.

- [ ] **Step 3: Implementación**

En el controlador:
```java
@RequestParam(required = false, defaultValue = "pedidos") String vista
...
boolean simulador = switch (vista) {
    case "pedidos" -> false;
    case "simulador" -> true;
    default -> throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "vista: pedidos o simulador");
};
return vista.filas(desde, hasta, texto, simulador);   // renombra el campo vista→vistaFilas si choca con el parámetro
```
En cada endpoint que hoy rechaza el `HISTORICO`, añade antes:
```java
if (SincroSimulador.ORIGEN.equals(fila.origen()))
    throw new ResponseStatusException(HttpStatus.CONFLICT, MSG_SIMULADOR);
```
con `static final String MSG_SIMULADOR = "Esta línea es del Simulador: el IMEI se teclea allí";`. En `VistaFilas`, `editable` =
`!HISTORICO.equals(estado) && !SincroSimulador.ORIGEN.equals(f.origen())`, y `filas` pasa `simulador` a `dao.delPeriodo` y
`dao.buscar`.

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test` (entero, incluido `OpenApiContractTest`; deja `target/openapi.json`)
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A src && git commit -m "feat(pedidos): vista=simulador en la lista; las lineas del Simulador son de solo lectura"
```

---

### Task 7: Web: selector «Pedidos | Simulador (n)» y vista de solo lectura

**Files:**
- Modify: `gestion-reparaciones-web/api/openapi.json` (copia de `gestion-reparaciones-servidor/target/openapi.json`) y `src/shared/api/schema.d.ts` (`npm run api:types:offline`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/api.ts:205-218` (`useFilas` con `vista`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/estado.ts` (campo `vista: 'pedidos' | 'simulador'`, por defecto `'pedidos'`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/PedidosPage.tsx:47` y la cabecera (líneas 146-160)
- Modify: `gestion-reparaciones-web/package.json` (`"version": "0.9.51"`) y la novedad de la versión, donde se apuntan las de las demás versiones (busca `0.9.49` en `src` y `docs` para encontrar el sitio)
- Test: `gestion-reparaciones-web/src/modules/telefonos/pedidos/PedidosSimulador.test.tsx` (nuevo)

**Interfaces:**
- Consumes: `GET /api/pedidos/filas` con `vista` (Task 6), `FilaVista.editable` y `canal = 'SIMULADOR'`.
- Produces:
  - `useFilas({ desde, hasta, buscar?, vista? })`; `vista` va en la query y en la `queryKey`, y solo se manda si es `'simulador'`;
  - un hook `useLineasSimulador()` que pide la vista simulador con el mismo periodo para el número del selector, contando las
    `estado === 'PENDIENTE'` sin `imei`.

- [ ] **Step 1: Test que falla** (`PedidosSimulador.test.tsx`, con el arnés de `PedidosPage.test.tsx`: mismo `render`, mismos mocks de `api.GET`)

```tsx
it('el selector cambia a la vista del Simulador con su número y pide vista=simulador', async () => {
  // api.GET('/api/pedidos/filas') devuelve 1 fila AMZ para la query sin vista y 2 filas SIMULADOR (1 pendiente sin IMEI) para vista=simulador
  renderPedidos()
  expect(await screen.findByRole('button', { name: /Simulador \(1\)/ })).toBeInTheDocument()
  expect(screen.getByRole('button', { name: 'Pedidos' })).toHaveAttribute('aria-pressed', 'true')
  await userEvent.click(screen.getByRole('button', { name: /Simulador/ }))
  expect(await screen.findAllByText('6572')).toHaveLength(2)
  expect(screen.queryByText('402-8812231-1102')).not.toBeInTheDocument()
})
it('en la vista del Simulador la celda no se abre (filas no editables)', async () => {
  // fila SIMULADOR con editable false: pulsar la celda de IMEI no muestra el campo de texto
})
```

- [ ] **Step 2: Comprobar que falla**

Run: `cd gestion-reparaciones-web && npx vitest run src/modules/telefonos/pedidos/PedidosSimulador.test.tsx`
Expected: FAIL (no existe el selector).

- [ ] **Step 3: Implementación**

- Tipos: `cp ../gestion-reparaciones-servidor/target/openapi.json api/openapi.json && npm run api:types:offline`.
- `useFilas`: `const query = { desde: p.desde, hasta: p.hasta, buscar: …, vista: p.vista === 'simulador' ? 'simulador' : undefined }`.
- `PedidosPage`: `useFilas(buscando ? { ...todo, buscar, vista: e.vista } : { desde, hasta, vista: e.vista })`. En la cabecera, a la
  derecha (`ml-auto`, delante de `DescargarBuscar`), el selector con el **mismo marcado y clases** que
  `StockTelefonosPage.tsx:91-102`. El número va en un `<span>` con `text-taller-text`, que pasa a `text-superficie` si está pulsado.
  Al cambiar de vista: `setE((s) => ({ ...s, vista: v, filaElegida: null, filaAqui: null }))` y `setPulsoVista((n) => n + 1)`.
- Nada más: la tabla, los contadores, los filtros y el panel son los mismos componentes. Con `editable: false`, la celda y el panel
  ya no dejan editar.

- [ ] **Step 4: Comprobar que pasa**

Run: `npx vitest run src/modules/telefonos/pedidos` y después `npm run check`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(pedidos): vista Simulador con selector Pedidos | Simulador (0.9.51)"
```

---

### Task 8: Despliegue en preprod con la copia de pruebas y guion de producción

**Files:**
- Create: `C:\Users\dev\Documents\Apuntes\simulador-integracion\preprod-v0951.md` (privado: ids reales, cliente, cuentas)
- Modify: `gestion-reparaciones-servidor/docs/deployment.md` (los ajustes nuevos, sin valores reales)

- [ ] **Step 1:** En `deployment.md`, apunta los seis ajustes `pedidos.simulador.*` con su valor por defecto. Explica que hacen falta
  `nsys.drive.credenciales` y la hoja compartida como **Lector** con esa cuenta. Para hoy basta Lector; Editor hará falta mañana.
- [ ] **Step 2:** Guion de preprod en Apuntes, siguiendo `feedback_guion_comprobar_maquina` (cada bloque `ssh` con `hostname`;
  Claude no hace SSH). Pasos:
  1. compartir «Simulador movimientos (PRUEBA Lambreta)» con la cuenta del ERP;
  2. variables `PEDIDOS_SIMULADOR_ACTIVO=true`, `PEDIDOS_SIMULADOR_HOJA=<id de la copia>`, `PEDIDOS_SIMULADOR_CLIENTE=<cliente>`;
  3. build en primer plano;
  4. comprobaciones.
- [ ] **Step 3: E2E en preprod** (`feedback_e2e_en_vez_de_pruebas_a_mano`): en la copia de pruebas se añade a mano un pedido del
  cliente con 4 líneas (3 de móvil con la L vacía y GLS24), con un Order id que no exista. Se espera la vuelta (≤ 5 min) y se
  comprueba:
  1. «Pedidos» no lo enseña; «Simulador (3)» sí, con 3 filas, reservas en tenue y la celda no editable;
  2. se teclea en la copia el IMEI reservado de una línea → en la siguiente vuelta, «del Simulador» y cerrada. El número baja a 2;
  3. «Otro color» en la L de otra → marca En revisión con la nota y sin reserva;
  4. se borra la tercera línea → se cierra y su reserva se libera;
  5. al acabar se borran las filas de prueba de la copia y se apaga el ajuste en preprod si hace falta.
- [ ] **Step 4:** Guion de producción (en Apuntes, mismo formato que `prod-v0948.md`):
  1. compartir el Simulador real como Lector;
  2. variables con el id real;
  3. `backup-erp.sh`;
  4. subir 0.9.51 (sin migración, corte despreciable → en horario según `feedback_despliegue_en_horario`);
  5. comprobar con el pedido del día.
  
  Vuelta atrás: `PEDIDOS_SIMULADOR_ACTIVO=false` y reiniciar.
- [ ] **Step 5:** Merge `--no-ff` y tags **solo con el OK del responsable de producto** (`feedback_merge_confirmacion`). Gitlinks en la raíz.

---

## Self-review

- **Cobertura de la spec:**
  - §4 lectura → Tasks 2 y 5;
  - §5 estados → Tasks 3 y 4 (nota como marca, línea borrada, 14 días solo para entrar, pedido entero);
  - §7 reserva y prioridad → Tasks 1 y 4;
  - §8 pantalla → Tasks 6 y 7;
  - §9 ajustes y vuelta atrás → Tasks 5 y 8;
  - §10 pruebas → cada task + Task 8.
  
  §6 (picar y escribir en la L) es **la parte de mañana**: queda fuera de este plan a propósito, igual que su permiso de Editor.
- **Diferencia consciente con la spec:** la spec dice «si la línea desaparece después de tener IMEI, se cierra con aviso». En este
  plan una línea con IMEI ya está cerrada (se cierra al ver el IMEI) y no se vuelve a mirar. El aviso de «borrada tras picar»
  llega con la escritura de mañana, cuando el IMEI lo pone el ERP.
- **Tipos:**
  - `SincroSimulador.Linea/Cierre/Nota/Plan` y `ORIGEN` se usan con el mismo nombre en las Tasks 3, 4, 5 y 6;
  - `FilasDAO.deSimulador/cerrarSimulador/notaSimulador` (Task 4) son los que consume la Task 5;
  - `VistaFilas.filas(…, boolean simulador)` (Task 6) es el que llama el controlador;
  - en la web, `vista: 'pedidos' | 'simulador'` va igual en `estado.ts`, `useFilas` y `PedidosPage`.
