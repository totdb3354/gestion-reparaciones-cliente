# 1.3.0 — Simulador: «cancelado» en la columna M — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Una línea de «Registro actividad» con una cancelación en la columna M («Rectifica a factura (si procede)») cuenta para el ERP como si ya no estuviera en la hoja.

**Architecture:** La M se lee como columna opcional en `LecturaSimulador`. Viaja en `SincroSimulador.Linea` como campo nuevo `m`. `SincroSimulador.de` aparta las líneas anuladas en la M al agruparlas, pero deja su pedido como presente: lo demás (emparejar, cerrar sin IMEI, quitar el IMEI, dos lecturas seguidas) es lo que ya existe para una línea borrada. `ClienteSheets` junta los espacios en blanco de las cabeceras para encontrar la M aunque tenga saltos de línea.

**Tech Stack:** Java 17, Spring Boot, JUnit 5 + Mockito (servidor); web React/TS solo para subir el número de versión.

**Spec:** `docs/superpowers/specs/2026-12-03-simulador-cancelado-en-m-design.md`

## Global Constraints

- Cabecera de la M, exacta: `Rectifica a factura (si procede)`. Es **opcional**: sin ella todo sigue como hoy y no hay aviso.
- Cancelación en la M = `SincroSimulador.esCancelacion(m)` (la misma regla que la L). «OK», vacía u otro texto: la M no dice nada.
- Una línea anulada en la M se ignora al emparejar, **sea lo que sea su L**. Su pedido cuenta como presente: no pasa por el paso 4 («pedidos que ya no salen») ni por su ventana de fechas.
- La ventana (primera fila, pedidos cortados, fecha más antigua) y la lista de pedidos que se piden a la base usan **todas** las líneas.
- No cambian: la lectura de la L, la web (salvo el número), el bot ni `ReglaDevoluciones`. Sin migración ni ajustes nuevos.
- Versión **1.3.0**. La web sube `package.json`/`package-lock.json` y el `CHANGELOG.md`. En el servidor no hay número que subir.
- Commits sin `Co-Authored-By`. En la web **no tocar** `src/modules/taller/asignaciones/admin.test.tsx` (cambio sin commitear de otra sesión). Añadir solo ficheros con nombre (`git add <ruta>`), nunca `git add -A` ni `.`.
- Ramas: `dev_simulador_cancelado_m` en servidor, web y raíz (la de la raíz ya existe, con la spec). Ni merge ni push sin el OK de Imad.
- Maven: `/c/Users/dev/tools/apache-maven-3.9.16/bin/mvn` con `JAVA_HOME=/c/Users/dev/tools/jdk-17`, desde Bash.

---

### Task 1: Las cabeceras de la hoja se comparan con los espacios juntados

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/ClienteSheets.java` (método `leer`, bucle de la cabecera, ~línea 101)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ClienteSheetsTest.java`

**Interfaces:**
- Produces: `TablaHoja.columnas()` guarda cada cabecera con sus espacios en blanco (saltos de línea incluidos) juntados en un espacio. Ya venía sin espacios a los lados, por `TablaHoja.texto`.

- [ ] **Step 0: Rama en el servidor**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor
git fetch -q origin && git switch main && git pull -q --ff-only && git switch -c dev_simulador_cancelado_m
```

- [ ] **Step 1: Test que falla** (añadir a `ClienteSheetsTest`, después de `sinLaColumnaOpcionalSeLeeHastaLaUltimaObligatoria`)

```java
    @Test void laCabeceraSeComparaConLosEspaciosYSaltosDeLineaJuntados() throws Exception {
        doReturn(respuesta("{\"values\":[[\"Fecha\",\"Plataforma\",\"SKU\",\"IMEI\",\"Pedido \\n  Amazon\"]]}"),
                respuesta(filasDe("P", 2)), respuesta("{\"values\":[[1,\"AMZ\",\"c\",\"x\",\"405-1\"]]}"))
                .when(http).sendAsync(any(HttpRequest.class), any());

        TablaHoja t = sheets.leerTodo("h", "P", FORMATO);

        assertEquals("405-1", TablaHoja.texto(t.celda(t.filas().get(0), "Pedido Amazon")));
        assertTrue(rangos().get(2).endsWith("!A2:E2"), "la opcional encontrada amplía el rango");
    }
```

- [ ] **Step 2: Comprobar que falla**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor
JAVA_HOME=/c/Users/dev/tools/jdk-17 /c/Users/dev/tools/apache-maven-3.9.16/bin/mvn -q test -Dtest=ClienteSheetsTest
```
Esperado: FAIL en `laCabeceraSeComparaConLosEspaciosYSaltosDeLineaJuntados` (la celda sale null).

- [ ] **Step 3: Implementar** — en `ClienteSheets.leer`, cambiar

```java
                if (nombre != null) columnas.putIfAbsent(nombre, i);
```
por
```java
                // Con los espacios en blanco juntados: una cabecera con salto de línea («Rectifica a factura\n(si procede)») se
                // encuentra por su nombre en una línea.
                if (nombre != null) columnas.putIfAbsent(nombre.replaceAll("\\s+", " "), i);
```

- [ ] **Step 4: Comprobar que pasa**

Mismo comando. Esperado: `ClienteSheetsTest` en verde, con los tests de antes incluidos.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/ClienteSheets.java src/test/java/com/reparaciones/servidor/pedidos/ClienteSheetsTest.java
git commit -q -m "feat(pedidos): las cabeceras de la hoja se comparan con los espacios y saltos de linea juntados (1.3.0)"
```

---

### Task 2: `SincroSimulador` ignora las líneas anuladas en la M (su pedido sigue presente)

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/SincroSimulador.java` (record `Linea` ~línea 35; paso 1 de `de` ~líneas 94-101; javadoc de la clase)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/SincroSimuladorTest.java`

**Interfaces:**
- Produces: `record Linea(int fila, String orderId, LocalDate fecha, String cliente, String sku, String imeiOTexto, String m)`. Lleva un constructor de 6 argumentos (`m = null`) para que el resto del código y los tests no cambien, y `boolean anuladaEnM()`.

- [ ] **Step 1: Tests que fallan** (añadir a `SincroSimuladorTest`; el helper junto a `linea(...)`)

```java
    static SincroSimulador.Linea anulada(int fila, String oid, String sku, String imei) {
        return new SincroSimulador.Linea(fila, oid, HOY, "Cli", sku, imei, "cancelado");
    }

    @Test void laMCanceladaCierraLaVivaComoSiLaLineaNoEstuviera() {
        var p = SincroSimulador.de(List.of(linea(10, "6582", "i15256AzulA", ""), anulada(11, "6582", "i14128NegroA", "")),
                List.of(viva(1, "6582", "i15256AzulA", 1), viva(2, "6582", "i14128NegroA", 2)), "Cli", HOY, 14);
        assertEquals(List.of(new SincroSimulador.Cierre(2, null)), p.cerrar());
        assertTrue(p.notas().isEmpty());
        assertTrue(p.insertar().isEmpty());
    }

    @Test void laMCanceladaQuitaElImeiDeLaCerradaAunqueLaLLoTenga() {
        var p = SincroSimulador.de(List.of(anulada(10, "6582", "i15256AzulA", "356001112223331")),
                List.of(cerrada(1, "6582", "i15256AzulA", 1, "356001112223331")), "Cli", HOY, 14);
        assertEquals(List.of(1), p.quitarImei());
        assertTrue(p.corregir().isEmpty());
        assertTrue(p.insertar().isEmpty());
    }

    @Test void unPedidoConTodasSusLineasCanceladasEnLaMSigueContandoComoPresente() {
        // Ventana: primera fila 9 (pedido 6500 cortado) y fecha más antigua HOY. Si 6582 se diera por ausente, sus filas (de HOY,
        // no posteriores) no se tocarían; como sigue presente, se miran.
        var p = SincroSimulador.de(
                List.of(linea(9, "6500", "i13128AzulA", ""), anulada(10, "6582", "i15256AzulA", "356001112223331"),
                        anulada(11, "6582", "i15256AzulA", "")),
                List.of(viva(5, "6500", "i13128AzulA", 1), cerrada(1, "6582", "i15256AzulA", 1, "356001112223331"),
                        viva(2, "6582", "i15256AzulA", 2)),
                "Cli", HOY, 14, 9, HOY);
        assertEquals(List.of(new SincroSimulador.Cierre(2, null)), p.cerrar());
        assertEquals(List.of(1), p.quitarImei());
    }

    @Test void unPedidoNuevoConTodasSusLineasCanceladasEnLaMNoEntra() {
        assertTrue(SincroSimulador.de(List.of(anulada(10, "6590", "i15256AzulA", "")), List.of(), "Cli", HOY, 14).insertar().isEmpty());
    }

    @Test void deDosLineasDelMismoSkuCanceladaUnaEnLaMSeCierraUnaSolaFila() {
        var p = SincroSimulador.de(List.of(anulada(10, "6388", "i13256BlancoA100", ""), linea(11, "6388", "i13256BlancoA100", "")),
                List.of(viva(1, "6388", "i13256BlancoA100", 1), viva(2, "6388", "i13256BlancoA100", 2)), "Cli", HOY, 14);
        assertEquals(1, p.cerrar().size());
        assertNull(p.cerrar().get(0).imei());
    }

    @Test void laMConOkUOtroTextoNoCambiaNada() {
        var p = SincroSimulador.de(
                List.of(new SincroSimulador.Linea(10, "6582", HOY, "Cli", "i15256AzulA", "356001112223331", "OK"),
                        new SincroSimulador.Linea(11, "6582", HOY, "Cli", "i14128NegroA", "", "rectificar")),
                List.of(cerrada(1, "6582", "i15256AzulA", 1, "356001112223331"), viva(2, "6582", "i14128NegroA", 2)), "Cli", HOY, 14);
        assertTrue(p.cerrar().isEmpty());
        assertTrue(p.quitarImei().isEmpty());
        assertTrue(p.corregir().isEmpty());
        assertTrue(p.insertar().isEmpty());
        assertTrue(p.notas().isEmpty());
    }

    @Test void laMQueVuelveAVaciaTrasAplicarseEntraComoFilaNueva() {
        // La fila 2 ya se cerró sin IMEI por la M; ahora la M está vacía otra vez: las cerradas sin IMEI no se emparejan.
        var p = SincroSimulador.de(List.of(linea(10, "6582", "i15256AzulA", "")),
                List.of(cerrada(2, "6582", "i15256AzulA", 1, null)), "Cli", HOY, 14);
        assertEquals(1, p.insertar().size());
        assertEquals(2, p.insertar().get(0).posicion());
        assertTrue(p.cerrar().isEmpty());
    }

    @Test void anuladaEnMUsaLaMismaReglaQueLaL() {
        assertTrue(new SincroSimulador.Linea(1, "1", HOY, "Cli", "i15", "", "Cancelado").anuladaEnM());
        assertTrue(new SincroSimulador.Linea(1, "1", HOY, "Cli", "i15", "", "no confirmado").anuladaEnM());
        assertFalse(new SincroSimulador.Linea(1, "1", HOY, "Cli", "i15", "", "OK").anuladaEnM());
        assertFalse(new SincroSimulador.Linea(1, "1", HOY, "Cli", "i15", "", null).anuladaEnM());
        assertFalse(linea(1, "1", "i15", "").anuladaEnM());
    }
```

- [ ] **Step 2: Comprobar que fallan**

```bash
JAVA_HOME=/c/Users/dev/tools/jdk-17 /c/Users/dev/tools/apache-maven-3.9.16/bin/mvn -q test -Dtest=SincroSimuladorTest
```
Esperado: error de compilación (no existe el constructor de 7 argumentos ni `anuladaEnM`).

- [ ] **Step 3: Implementar**

En `SincroSimulador`, cambiar el record:
```java
    /** Una linea del Registro actividad, ya leida (fila real del Sheet solo para los mensajes). {@code m}: el texto de la columna
     *  «Rectifica a factura (si procede)» (null si esta vacia o la hoja no la tiene). */
    public record Linea(int fila, String orderId, LocalDate fecha, String cliente, String sku, String imeiOTexto, String m) {
        public Linea(int fila, String orderId, LocalDate fecha, String cliente, String sku, String imeiOTexto) {
            this(fila, orderId, fecha, cliente, sku, imeiOTexto, null);
        }

        /** La M dice cancelado ({@link #esCancelacion}): la linea cuenta como si ya no estuviera en el Sheet (1.3.0). */
        public boolean anuladaEnM() {
            return esCancelacion(m);
        }
    }
```

En `de`, paso 1, cambiar
```java
            porPedido.computeIfAbsent(l.orderId().strip(), k -> new LinkedHashMap<>())
                    .computeIfAbsent(claveSku(l.sku()), k -> new ArrayList<>()).add(l);
```
por
```java
            Map<String, List<Linea>> porSku = porPedido.computeIfAbsent(l.orderId().strip(), k -> new LinkedHashMap<>());
            // Anulada en la M (1.3.0): como si no estuviera, pero su pedido sigue presente (sus filas se miran en el paso 3,
            // no en el 4, que no las tocaria fuera de la ventana de fechas).
            if (l.anuladaEnM()) continue;
            porSku.computeIfAbsent(claveSku(l.sku()), k -> new ArrayList<>()).add(l);
```

En el javadoc de la clase, después de la frase que termina «si traia una marca vieja de texto del Simulador, se le quita.», añadir:
```
 *  Desde la 1.3.0, una linea con una cancelacion en la columna M («Rectifica a factura (si procede)») cuenta como si no estuviera,
 *  sea lo que sea su L; su pedido sigue presente.
```

- [ ] **Step 4: Comprobar que pasan**

Mismo comando. Esperado: `SincroSimuladorTest` en verde, con los tests de antes incluidos.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/SincroSimulador.java src/test/java/com/reparaciones/servidor/pedidos/SincroSimuladorTest.java
git commit -q -m "feat(pedidos): una linea del Simulador cancelada en la columna M cuenta como si no estuviera (1.3.0)"
```

---

### Task 3: `LecturaSimulador` lee la M y la pasa a cada línea

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/LecturaSimulador.java` (`FORMATO` ~línea 35; `linea(...)` ~línea 102)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/LecturaSimuladorTest.java`

**Interfaces:**
- Consumes: `SincroSimulador.Linea` de 7 argumentos (Task 2), cabeceras con espacios juntados (Task 1).
- Produces: `static final String COLUMNA_M = "Rectifica a factura (si procede)"`; `FORMATO` con `COLUMNA_M` como opcional.

- [ ] **Step 1: Tests que fallan** (añadir a `LecturaSimuladorTest`; añadir `import java.util.HashSet;` e `import java.util.Set;`)

```java
    private static TablaHoja hojaConM(TablaHoja.Fila... filas) {
        return new TablaHoja(Map.of("Order id", 0, "Fecha", 1, "Cliente", 2, "SKU", 3, "IMEI", 4, LecturaSimulador.COLUMNA_M, 5),
                List.of(filas));
    }

    @Test void laColumnaMEsOpcional() {
        assertEquals(List.of("Order id", "Fecha", "Cliente", "SKU", "IMEI"), LecturaSimulador.FORMATO.obligatorias());
        assertEquals(List.of("Rectifica a factura (si procede)"), LecturaSimulador.FORMATO.opcionales());
    }

    @Test void unaLineaCanceladaEnLaMSeCierraEnLaSegundaLecturaYSuPedidoSePide() throws Exception {
        when(sheets.leerUltimas(any(), any(), any(), anyInt())).thenReturn(hojaConM(
                fila(2, "6572", "", "Cli", "i13128AzulA", "", "OK"),
                fila(3, "6582", "", "Cli", "i13128AzulA", "", "cancelado")));
        when(dao.deSimulador(any())).thenReturn(List.of(viva(4, "6572", 1), viva(5, "6582", 1)));
        LecturaSimulador l = activa();
        assertNull(l.pasada(AHORA));
        verify(dao, never()).cerrarSimulador(anyInt(), isNull(), any());
        assertNull(l.pasada(AHORA));
        verify(dao).cerrarSimulador(5, null, AHORA);
        verify(dao, never()).cerrarSimulador(eq(4), any(), any());
        verify(dao, atLeastOnce()).deSimulador(argThat(c -> new HashSet<>(c).equals(Set.of("6572", "6582"))));
    }

    @Test void sinLaColumnaMSeLeeComoAntes() throws Exception {
        when(sheets.leerUltimas(any(), any(), any(), anyInt())).thenReturn(hoja(fila(2, "6582", "", "Cli", "i13128AzulA", "")));
        when(dao.deSimulador(any())).thenReturn(List.of(viva(5, "6582", 1)));
        LecturaSimulador l = activa();
        assertNull(l.pasada(AHORA));
        assertNull(l.pasada(AHORA));
        verify(dao, never()).cerrarSimulador(anyInt(), any(), any());
    }
```

- [ ] **Step 2: Comprobar que fallan**

```bash
JAVA_HOME=/c/Users/dev/tools/jdk-17 /c/Users/dev/tools/apache-maven-3.9.16/bin/mvn -q test -Dtest=LecturaSimuladorTest
```
Esperado: error de compilación (`COLUMNA_M` no existe).

- [ ] **Step 3: Implementar**

En `LecturaSimulador`, cambiar
```java
    static final FormatoHoja FORMATO = new FormatoHoja(List.of("Order id", "Fecha", "Cliente", "SKU", "IMEI"), List.of());
```
por
```java
    /** Columna M de «Registro actividad», donde se pone OK al enviar; una cancelacion ahi (el script de B2B escribe «cancelado»
     *  cuando el cliente quita el movil) cuenta como si la linea no estuviera (1.3.0). Opcional. */
    static final String COLUMNA_M = "Rectifica a factura (si procede)";
    static final FormatoHoja FORMATO = new FormatoHoja(List.of("Order id", "Fecha", "Cliente", "SKU", "IMEI"), List.of(COLUMNA_M));
```

En `linea(TablaHoja t, TablaHoja.Fila f)`, cambiar el `return`:
```java
        return new SincroSimulador.Linea(f.numero(), TablaHoja.texto(t.celda(f, "Order id")),
                fecha == null ? null : fecha.toLocalDate(), TablaHoja.texto(t.celda(f, "Cliente")),
                TablaHoja.texto(t.celda(f, "SKU")), imeiTexto, TablaHoja.texto(t.celda(f, COLUMNA_M)));
```

- [ ] **Step 4: Comprobar que pasan, y la suite entera**

```bash
JAVA_HOME=/c/Users/dev/tools/jdk-17 /c/Users/dev/tools/apache-maven-3.9.16/bin/mvn -q test -Dtest=LecturaSimuladorTest
JAVA_HOME=/c/Users/dev/tools/jdk-17 /c/Users/dev/tools/apache-maven-3.9.16/bin/mvn test 2>&1 | grep -E "Tests run:|FAIL|ERROR" | tail -5
```
Esperado: verde. La suite entera con 0 fallos y 0 errores (incluye `OpenApiContractTest`, el arranque de Spring).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/LecturaSimulador.java src/test/java/com/reparaciones/servidor/pedidos/LecturaSimuladorTest.java
git commit -q -m "feat(pedidos): la lectura del Simulador trae la columna M (Rectifica a factura) como opcional (1.3.0)"
```

---

### Task 4: Docs del módulo y número 1.3.0 en la web

**Files:**
- Modify: `docs/modulos/pedidos.md` (raíz, rama `dev_simulador_cancelado_m`): lista del §2.4 (~línea 182), tabla de la L (~líneas 213-220) y tabla de versiones (~línea 197)
- Modify: `gestion-reparaciones-web/package.json`, `gestion-reparaciones-web/package-lock.json` (solo las dos `"version"` de la raíz del proyecto), `gestion-reparaciones-web/CHANGELOG.md`

- [ ] **Step 1: `docs/modulos/pedidos.md`**

En la lista de «Reservas del Simulador y NSYS», después de `- Si la línea se borra de la hoja, la reserva se suelta como «Cancelado» y el bot la devuelve.`, añadir:
```markdown
- Si en la M («Rectifica a factura (si procede)») pone «cancelado», es como si la línea se hubiera borrado (desde la 1.3.0).
```

Después de la fila `| La fila desaparece | … |` de la tabla de la L, añadir:
```markdown
| En la M, «cancel…», «anul…» o «no …» (desde la 1.3.0) | Como si la fila desapareciera, sea lo que sea la L: la pendiente se cierra en la **segunda** lectura («Ya no está en el Simulador») y suelta su reserva; a la cerrada se le quita el IMEI y el bot lo devuelve si lo había descontado él. El OK u otro texto en la M no cambian nada |
```

En la tabla de versiones, encima de la fila `| 1.2.1 | … |`, añadir:
```markdown
| 1.3.0 | Simulador: «cancelado» en la columna M (lo escribe el script de B2B cuando el cliente quita un móvil) cuenta como si la línea no estuviera; la cabecera de la hoja se busca con los espacios y saltos de línea juntados |
```

- [ ] **Step 2: Web 1.3.0**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch -q origin && git switch main && git pull -q --ff-only && git switch -c dev_simulador_cancelado_m
npm version 1.3.0 --no-git-tag-version
git diff --stat
```
Esperado: solo `package.json` y `package-lock.json`, más `admin.test.tsx` como cambio sin commitear de otra sesión, que no se toca.

En `CHANGELOG.md`, encima de `## [1.2.1] …`:
```markdown
## [1.3.0] - 2026-12-04 — Simulador: «cancelado» en la columna M

- Servidor: una línea de «Registro actividad» con «cancelado» (o «anulado», «no …») en la columna M («Rectifica a factura (si
  procede)») cuenta como si se hubiera borrado de la hoja: la pendiente se cierra en la segunda lectura y suelta su reserva, y a la
  cerrada se le quita el IMEI. El script de B2B lo escribe cuando el cliente quita un móvil de un pedido. La web solo sube el número.
```

- [ ] **Step 3: Commits**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git add package.json package-lock.json CHANGELOG.md
git commit -q -m "chore: version 1.3.0 (Simulador: cancelado en la columna M)"
cd /c/Users/dev/Documents/ProgramaReparaciones
git add docs/modulos/pedidos.md
git commit -q -m "docs(pedidos): 1.3.0, cancelado en la columna M del Simulador"
```

---

## Después del plan (fuera de las tareas)

- Revisión final de la rama del servidor. Merge, push y tag `v1.3.0` en servidor y web, más los gitlinks en la raíz: **solo con el OK de Imad**.
- Guion de preprod (`Apuntes/preprod/v130-preprod.md`) con estos casos, usando la copia de la hoja de preprod:
  - una pendiente con reserva y «cancelado» en la M: dos lecturas, luego «Ya no está en el Simulador» y la reserva suelta;
  - una cerrada con IMEI que el bot había descontado: se le quita el IMEI y se ve qué hace el bot (¿`VENDIDO_PANEL` si la línea sigue en la hoja?);
  - un pedido con todas sus líneas canceladas.
- Guion de producción.
- Al acabar, quitar la línea del Simulador de `plan-futuro.md`.
