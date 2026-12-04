# Grado ID: solo con ID — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** Que a un pedido que pide grado ID solo se le reserve (o acepte) un ID, que un ID solo vaya a un pedido de ID, y que lo que no cumpla la regla se suelte y salga en rojo (validable).

**Architecture:** Servidor Spring (`gestion-reparaciones-servidor`) y web React/TS (`gestion-reparaciones-web`), submódulos del repo raíz. Una regla pura y compartida (`GradoId.es` + `Aceptacion.pideId`) que usan la reserva (`Reparto.puestoWeb`), la pasada que suelta reservas (`Reservas.motivoParaSoltar`) y la comparación de la celda (`EstadoUnidad`, de la que salen también el aviso, la etiqueta RESERVADO y la lista de propuestos). La web solo añade el motivo nuevo `GRADO_ID` (rojo, validable) y sus textos.

**Tech Stack:** Java 17 + Maven (Bash), Spring Boot, JUnit 5 + Mockito; React + Vitest (PowerShell).

**Spec:** [docs/superpowers/specs/2026-12-04-grado-id-solo-con-id-design.md](../specs/2026-12-04-grado-id-solo-con-id-design.md)

## Global Constraints

- Regla: **ID solo con ID**. Un pedido «pide ID» si alguno de los productos que acepta su SKU es de grado ID (`Aceptacion.aceptaGrado("ID")`). Un móvil «es ID» si su grado que vale, sin batería y sin «Ms» delante, es «ID» sin mirar mayúsculas.
- Amazon no cambia: un ID ahí sigue siendo `GRADO_NO_VENDIBLE` y nunca se reserva.
- Motivo de soltar: el que ya existe, `Reservas.NO_VENDIBLE`. Motivo nuevo de la celda: `GRADO_ID`, **rojo** y **validable** («Validar SKU»).
- Textos exactos: corto «pedido de ID: es {dato}» / «es ID: el pedido no es de ID»; largo «el pedido es de grado ID y el móvil no ({dato}){: es SKU}» / «el móvil es ID y el pedido no es de grado ID{: es SKU}».
- Ramas: `dev_grado_id` en servidor y web, en worktrees nuevos desde `main` (`C:/Users/dev/Documents/wt/servidor-grado-id`, `C:/Users/dev/Documents/wt/web-grado-id`); raíz en el worktree ya creado `C:/Users/dev/Documents/wt/docs-grado-id` (rama `docs_grado_id`). **No tocar** el checkout principal `C:/Users/dev/Documents/ProgramaReparaciones` (otra sesión trabaja en `dev_simulador_cancelado_m`).
- Commits sin `Co-Authored-By`. `git add` con rutas concretas. Nada de merge, push, tags ni preprod sin confirmación del usuario.
- Maven desde **Bash**. Vitest/npm desde **PowerShell con `C:` mayúscula** (`Set-Location "C:\Users\dev\Documents\wt\web-grado-id"`); con `c:` o `/c/` falla con «failed to find the runner».
- Fallo preexistente conocido en la web: `PedidosFiltros.test.tsx` › «con menos de 2 caracteres no hay búsqueda aunque pase la espera».
- Datos de tests inventados (repos públicos). Textos de la UI en español, exactos como en este plan.

---

### Task 0: Worktrees

- [x] **Step 1: Crear los worktrees** (Bash):

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q && git worktree add -b dev_grado_id ../../wt/servidor-grado-id main
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q && git worktree add -b dev_grado_id ../../wt/web-grado-id main
```

Expected: `Preparing worktree (new branch 'dev_grado_id')` dos veces.

- [x] **Step 2: Dependencias de la web** (PowerShell): `Set-Location "C:\Users\dev\Documents\wt\web-grado-id"; npm ci`
- [x] **Step 3: Línea base** — servidor (Bash): `cd /c/Users/dev/Documents/wt/servidor-grado-id && mvn -q test`; web (PowerShell): `npx vitest run`. Expected: verde (salvo el preexistente de la web). Si algo más falla, parar y avisar.

---

### Task 1: Servidor · regla del ID y reserva automática

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/GradoId.java`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Aceptacion.java` (método `pideId`)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Reparto.java:170-199` (`puestoWeb`)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/RepartoTest.java`

**Interfaces:**
- Produces: `static boolean GradoId.es(String grado)` (paquete `pedidos`, package-private); `static final String GradoId.ID = "ID"`; `public boolean Aceptacion.pideId()`.

- [x] **Step 1: Tests que fallan** en `RepartoTest`.

Cambiar `idNunca` (hoy espera null para un ID en un pedido de ID) por:

```java
    @Test void idNuncaEnAmazonNiEnUnPedidoWebQueNoEsDeId() {
        MovilNsys id = movil("001", "Azul", "ID", D1);
        assertNull(puestoAmazon(AMZ_AZUL_A, "ES", id));
        assertNull(puestoWeb(ac(false, "Azul", "A"), id));
        assertEquals(1, puestoWeb(ac(false, "Azul", "ID"), id), "a un pedido de ID, sí (04/12)");
        assertNull(puestoAmazon(AMZ_AZUL_A, "ES", movil("002", "Azul", "MsID", D1)));
        assertEquals(Arrays.asList((String) null), imeis(de(amazonN(1, AMZ_AZUL_A), List.of(id))));
    }
```

Y añadir, detrás de `idEnDevolucionOSinCajaNoSeReserva`:

```java
    // ── 04/12: a un pedido de ID, solo un ID exacto; si no, en blanco ──

    @Test void pedidoDeIdSoloConUnIdExacto() {
        Aceptacion webId = ac(false, "Azul", "ID");
        assertEquals(1, puestoWeb(webId, movil("001", "Azul", "ID", D1)));
        assertNull(puestoWeb(webId, movil("002", "Rojo", "ID", D1)), "ID de otro color: en blanco");
        assertNull(puestoWeb(webId, movil("003", true, "Azul", "ID", LISTOS, D1)), "ID eSIM para un pedido físico: en blanco");
        assertNull(puestoWeb(webId, movil("004", false, "Azul", "ID", DEVOLUCION, D1)), "ID en Devolución: en blanco");
        assertNull(puestoWeb(webId, movil("005", "Azul", "MsID", D1)), "un Ms, nunca");
        List<Reparto.Resultado> r = de(List.of(fila(1, Canal.DISTRIBUIDORES, "ES", HOY, webId)),
                List.of(movil("006", "Azul", "n/a", D1), movil("007", "Azul", "ID", D2)));
        assertEquals(List.of("007"), imeis(r));
        assertEquals(List.of(1), puestos(r));
    }

    @Test void pedidoDeIdNuncaConOtroGradoNiConUnNa() {
        Aceptacion webId = ac(false, "Azul", "ID");
        for (String grado : List.of("n/a", "A", "A100", "B", "C"))
            assertNull(puestoWeb(webId, movil("001", "Azul", grado, D1)), grado);
        assertNull(puestoWeb(webId, movil("002", "Rojo", "n/a", D1)), "ni un n/a de otro color (antes, puesto 7)");
        assertNull(puestoWeb(webId, movil("003", false, "Azul", "A", SIN_CAJA, D1)), "ni un A sin caja (N/A por la caja)");
        List<Reparto.Resultado> r = de(List.of(fila(1, Canal.DISTRIBUIDORES, "ES", HOY, webId)),
                List.of(movil("004", "Azul", "n/a", D1), movil("005", "Azul", "A", D1)));
        assertEquals(Arrays.asList((String) null), imeis(r), "sin ID: en blanco");
    }
```

- [x] **Step 2: Ver que fallan:** `cd /c/Users/dev/Documents/wt/servidor-grado-id && mvn -q test -Dtest=RepartoTest`. Expected: FAIL en las tres (esperado 1, era null; y los n/a dan 4/7).

- [x] **Step 3: Implementación.**

`GradoId.java`:

```java
package com.reparaciones.servidor.pedidos;

import com.reparaciones.servidor.nsys.Normalizacion;

/** Grado ID (04/12, spec «Grado ID: solo con ID»): cuenta como stock, pero solo se vende a quien compró grado ID por la web. Un
 *  pedido de ID solo acepta un ID y un ID solo va a un pedido de ID. */
final class GradoId {

    static final String ID = "ID";

    private GradoId() {}

    /** ¿Es un ID? El grado que vale, sin el «Ms» delante, sin la batería y sin mirar mayúsculas («id», «MsID»). */
    static boolean es(String grado) {
        if (grado == null) return false;
        String g = grado.strip();
        if (g.length() >= 2 && g.substring(0, 2).equalsIgnoreCase("Ms")) g = g.substring(2);
        return Normalizacion.gradoSinBateria(g).strip().equalsIgnoreCase(ID);
    }
}
```

`Aceptacion.java`, detrás de `aceptaGrado`:

```java
    /** 04/12: ¿pide grado ID? Basta con que acepte un producto de grado ID: a ese pedido solo se le da un ID. */
    public boolean pideId() {
        return aceptaGrado(GradoId.ID);
    }
```

`Reparto.puestoWeb` (el privado): sustituir las líneas `Grado g = grado(m, v);` y `if (g.id() || g.ms() || m.esEsim() != pide.esEsim()) return null;` por:

```java
        Grado g = grado(m, v);
        if (ac.pideId()) {
            // 04/12: a un pedido de ID solo un ID exacto (puesto 1); si no hay, en blanco. Nunca un n/a, un Ms ni otro grado.
            if (!g.id() || g.ms() || m.esEsim() != pide.esEsim()) return null;
            boolean exacto = igualDato(v.color(), pide.color()) && !g.naPorCaja() && aceptaSku(ac, v);
            return conTrabajo(exacto ? 1 : null, conTrabajo, ac, v);
        }
        if (g.id() || g.ms() || m.esEsim() != pide.esEsim()) return null;
```

Y en el javadoc de `puestoWeb` (línea ~170), añadir al final: «Un pedido que pide ID (04/12): solo el puesto 1 con un ID; ningún otro.»

- [x] **Step 4: Ver que pasan:** `mvn -q test -Dtest=RepartoTest`. Expected: PASS.
- [x] **Step 5: Commit** (servidor):

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/GradoId.java src/main/java/com/reparaciones/servidor/pedidos/Aceptacion.java src/main/java/com/reparaciones/servidor/pedidos/Reparto.java src/test/java/com/reparaciones/servidor/pedidos/RepartoTest.java
git commit -m "feat(pedidos): a un pedido de ID solo se le reserva un ID; si no hay, en blanco"
```

---

### Task 2: Servidor · celda roja `GRADO_ID` (y lista de propuestos), validable

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/EstadoUnidad.java:39-74` (`comparar`)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/AvisoImei.java:16-18` (`MOTIVOS_SKU`)
- Modify (solo comentarios que enumeran los motivos de SKU): `CambioImei.java:14`, `FilaVista.java:20`, `FilasController.java:215` (añadir `GRADO_ID` tras `GRADO_NO_VENDIBLE`)
- Test: `EstadoUnidadTest.java`, `RecomendadorTest.java`, `AvisoImeiTest.java`, `ValidacionControllerTest.java`

**Interfaces:**
- Consumes: `GradoId.es(String)`, `Aceptacion.pideId()` (Task 1).
- Produces: `EstadoUnidad.Resultado("NO_CUADRA", "GRADO_ID", sim, false, false, dato)` con `dato` = el grado del móvil tal cual («A100», «ID»), o «n/a» si NSYS no le da grado. `AvisoImei.MOTIVOS_SKU` contiene `"GRADO_ID"`.

- [x] **Step 1: Tests que fallan.**

`EstadoUnidadTest`: en `losCasosDeLaSpecEnSuOrden`, cambiar la aserción del ID en la web por:

```java
        assertEquals(new EstadoUnidad.Resultado("NO_CUADRA", "GRADO_ID", null, false, false, "ID"),
                de(WEB_A, movil("13", "ID"), vale("Azul", "ID", null, null), NINGUNO, Canal.DISTRIBUIDORES),
                "un ID solo va a un pedido de ID (04/12)");
```

y añadir:

```java
    private static final Aceptacion WEB_ID = new AceptaSku(List.of(
            AceptaSkuTest.producto("Azul", "ID", "i13128AzulID", null, null, null))).para(Canal.DISTRIBUIDORES, "i13128AzulID");

    @Test void idSoloConId() {
        assertEquals(new EstadoUnidad.Resultado("CUADRA", null),
                de(WEB_ID, movil("13", "ID"), vale("Azul", "ID", "i13128AzulID", null), NINGUNO, Canal.DISTRIBUIDORES));
        for (String g : List.of("A", "A100", "B", "C", "MsA"))
            assertEquals(r("NO_CUADRA", "GRADO_ID", null, false, false, g),
                    de(WEB_ID, movil("13", g), vale("Azul", g, null, null), NINGUNO, Canal.DISTRIBUIDORES), g);
        assertEquals(r("NO_CUADRA", "GRADO_ID", null, false, false, "n/a"),
                de(WEB_ID, movil("13", "n/a"), vale("Azul", "n/a", null, null), NINGUNO, Canal.DISTRIBUIDORES),
                "un n/a en un pedido de ID es rojo, no el aviso de n/a");
        assertEquals(r("NO_CUADRA", "GRADO_NO_VENDIBLE", null, false, false, "ID"),
                de(AMAZON_A, movil("13", "ID"), vale("Azul", "ID", null, null), NINGUNO, Canal.AMAZON), "Amazon, como siempre");
        TrabajoAbierto glass = new TrabajoAbierto("GLASS", "Técnico 1", LocalDateTime.of(2026, 11, 1, 9, 0), null);
        assertEquals(r("NO_CUADRA", "GRADO_ID", null, false, false, "A"),
                de(WEB_ID, movil("13", "A"), vale("Azul", "A", null, null), List.of(glass), Canal.DISTRIBUIDORES),
                "con un técnico también");
    }
```

`RecomendadorTest`:

```java
    @Test void unPedidoDeIdSoloProponeIdYUnoSinIdNuncaUnId() {
        Aceptacion webId = new AceptaSku(List.of(AceptaSkuTest.producto("Azul", "ID", "i13128AzulID", null, null, null)))
                .para(Canal.DISTRIBUIDORES, "i13128AzulID");
        List<MovilNsys> stock = List.of(movil("350000000000061", "ID", D1), movil("350000000000062", "A", D1),
                movil("350000000000063", "n/a", D1));
        assertEquals(List.of("350000000000061"), imeis(de(webId, Canal.DISTRIBUIDORES, stock, SIN_TRABAJOS, NADIE)));
        assertFalse(imeis(de(WEB_A, Canal.DISTRIBUIDORES, stock, SIN_TRABAJOS, NADIE)).contains("350000000000061"));
    }
```

`AvisoImeiTest.losMotivosDeSkuNuevosSeValidan`: añadir `"GRADO_ID"` a la lista. `ValidacionControllerTest.validarCadaMotivoDeSkuLlamaAlDaoConElImeiVistoElMotivoElUsuarioYLaHora`: añadir `"GRADO_ID"` al array.

- [x] **Step 2: Ver que fallan:** `mvn -q test -Dtest='EstadoUnidadTest,RecomendadorTest,AvisoImeiTest,ValidacionControllerTest'`. Expected: FAIL (NECESITA_TALLER en vez de GRADO_ID; el recomendador propone A y n/a; GRADO_ID no es de SKU; 409).

- [x] **Step 3: Implementación.**

`EstadoUnidad.comparar`, justo después del `return` de `GRADO_NO_VENDIBLE`:

```java
        // 04/12: ID solo con ID. A un pedido de ID solo un ID, y un ID solo a un pedido de ID (en Amazon ya es GRADO_NO_VENDIBLE).
        if (GradoId.es(original) != ac.pideId())
            return new Resultado("NO_CUADRA", "GRADO_ID", sim, false, false, SkuNa.esNa(v.grade()) ? "n/a" : original);
```

`AvisoImei.MOTIVOS_SKU`:

```java
    public static final java.util.Set<String> MOTIVOS_SKU = java.util.Set.of("MODELO", "CAPACIDAD", "COLOR", "GRADO", "COLOR_O_GRADO",
            "GRADO_NO_VENDIBLE", "GRADO_ID", "SKU_DESCONOCIDO");
```

Comentarios de `CambioImei`, `FilaVista` y `FilasController`: en la enumeración «… GRADO_NO_VENDIBLE o SKU_DESCONOCIDO», poner «… GRADO_NO_VENDIBLE, GRADO_ID o SKU_DESCONOCIDO».

- [x] **Step 4: Ver que pasan:** el mismo comando. Expected: PASS. Después `mvn -q test` entero (otros tests que comparen avisos de un ID en la web pueden necesitar el motivo nuevo: adaptarlos a `GRADO_ID` y anotarlo en el informe).
- [x] **Step 5: Commit:**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/EstadoUnidad.java src/main/java/com/reparaciones/servidor/pedidos/AvisoImei.java src/main/java/com/reparaciones/servidor/pedidos/CambioImei.java src/main/java/com/reparaciones/servidor/pedidos/FilaVista.java src/main/java/com/reparaciones/servidor/pedidos/FilasController.java src/test/java/com/reparaciones/servidor/pedidos/EstadoUnidadTest.java src/test/java/com/reparaciones/servidor/pedidos/RecomendadorTest.java src/test/java/com/reparaciones/servidor/pedidos/AvisoImeiTest.java src/test/java/com/reparaciones/servidor/pedidos/ValidacionControllerTest.java
git commit -m "feat(pedidos): GRADO_ID en rojo y validable; la lista de propuestos respeta ID solo con ID"
```

---

### Task 3: Servidor · soltar la reserva que no cumple la regla

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Reservas.java` (paso 2 de `pasada`, líneas ~124-145; `motivoParaSoltar`, líneas ~193-224; javadoc de `NO_VENDIBLE`, línea ~54)
- Test: `ReservasTest.java`; `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/bot/ReglaDevolucionesTest.java`

**Interfaces:**
- Consumes: `GradoId.es`, `Aceptacion.pideId` (Task 1).
- Produces: `static String Reservas.motivoParaSoltar(FilaPedido f, MovilNsys movil, Function<MovilNsys, LoQueVale.Valor> vale, boolean puesto, boolean alBot, boolean simuladorAlBot, Boolean pideId)`; las sobrecargas de 5 y 6 argumentos siguen y pasan `pideId = null`.

- [x] **Step 1: Tests que fallan.**

`ReservasTest` (junto a `enStockConUnGradoQueNoSeVendeSeSueltaComoNoVendible`):

```java
    private static MovilNsys conGrado(String imei, String grado, EstadoMovil estado, String location) {
        return new MovilNsys(imei, "BT-1", "Apple iPhone 13 128GB", grado, "Available", location, "Proveedor", null, null,
                SKU, "13", "13", "128GB", "Azul", grado, false, null, null, estado, null, null);
    }

    @Test void unReservadoQuePasaAIdEnUnPedidoQueNoEsDeIdSeSueltaComoNoVendible() {
        filas(reservada(1, IMEI_1));
        reservados(conGrado(IMEI_1, "ID", EstadoMovil.STOCK, LISTOS));
        stock();
        reservas.pasada(AHORA);
        verify(dao).soltarReserva(eq(1), anyString(), eq(Reservas.NO_VENDIBLE), eq(AHORA));
    }

    @Test void conAlBotUnReservadoEnPedidosRealizadosQuePasaAIdTambienSeSuelta() {
        when(dao.reservadosAlBot()).thenReturn(true);
        filas(reservada(1, IMEI_1));
        reservados(conGrado(IMEI_1, "ID", EstadoMovil.DE_PEDIDO, "Pedidos realizados"));
        stock();
        reservas.pasada(AHORA);
        verify(dao).soltarReserva(eq(1), anyString(), eq(Reservas.NO_VENDIBLE), eq(AHORA));
    }

    @Test void enUnPedidoDeIdElIdSigueYSiDejaDeSerIdSeSuelta() {
        when(nsys.productosPorSkuDeCanal(any())).thenReturn(List.of(new ProductoMaestro("clave-azul-id", "13", "13", "128GB", "Azul",
                "ID", SKU, null, "i13128Azul", false)));
        filas(reservada(1, IMEI_1), reservada(2, IMEI_2));
        reservados(conGrado(IMEI_1, "ID", EstadoMovil.STOCK, LISTOS), conGrado(IMEI_2, "A", EstadoMovil.STOCK, LISTOS));
        stock();
        reservas.pasada(AHORA);
        verify(dao, never()).soltarReserva(eq(1), any(), any(), any());
        verify(dao).soltarReserva(eq(2), anyString(), eq(Reservas.NO_VENDIBLE), eq(AHORA));
    }

    @Test void conUnSkuQueElMaestroNoConoceNoSeSueltaPorElId() {
        when(nsys.productosPorSkuDeCanal(any())).thenReturn(List.of());
        filas(reservada(1, IMEI_1));
        reservados(conGrado(IMEI_1, "ID", EstadoMovil.STOCK, LISTOS));
        stock();
        reservas.pasada(AHORA);
        verify(dao, never()).soltarReserva(eq(1), any(), any(), any());
    }
```

`ReglaDevolucionesTest` (detrás de `gradoQueNoSeVende`), para dejar escrito que el ID vuelve a su caja:

```java
    @Test void unIdSoltadoComoNoVendibleVuelveASuCajaDeAntes() {
        Datos b = base();
        Salida soltada = new Salida(30001, SALIO, "el ERP", ReglaDevoluciones.SALIDA_RESERVA);
        Veredicto v = evaluar(new Datos(b.imei(), b.pasos(), soltada, b.puestos(), b.estadoEspejo(), b.cajaEspejo(), "ID",
                b.entradaPedidos(), b.trabajos(), b.filas(), b.vueltas()));
        assertEquals(Tipo.DEVOLVER, v.tipo());
        assertEquals("CAJA LISTOS", v.destino());
    }
```

- [x] **Step 2: Ver que fallan:** `mvn -q test -Dtest='ReservasTest,ReglaDevolucionesTest'`. Expected: FAIL las tres primeras de `ReservasTest` (no se suelta); `conUnSkuQue…` y la de `ReglaDevolucionesTest` ya pasan (documentan lo que no debe cambiar).

- [x] **Step 3: Implementación** en `Reservas`.

En `pasada`, paso 2, dentro de `if (!conReserva.isEmpty()) {`, antes del `for (FilaPedido f : conReserva)` que calcula el motivo:

```java
            // 04/12: lo que pide cada fila con reserva, para soltar un ID que no toca (o el móvil de un pedido de ID que ya no lo es).
            Set<String> skusReservadas = new LinkedHashSet<>();
            for (FilaPedido f : conReserva) if (f.sku() != null) skusReservadas.add(f.sku());
            AceptaSku aceptaReservadas = new AceptaSku(skusReservadas.isEmpty() ? List.of()
                    : nsysDao.productosPorSkuDeCanal(AceptaSku.conVariantes(skusReservadas)));
```

y en ese `for`, cambiar el cálculo del motivo por:

```java
                String clave = NsysDAO.claveCruce(f.imeiReservado());
                Aceptacion ac = f.canal() == null ? null : aceptaReservadas.para(f.canal(), f.sku());
                String motivo = !simuladorActivo && delSimulador(f) ? SIMULADOR_APAGADO
                        : motivoParaSoltar(f, moviles.get(clave), vale, puestos.containsKey(clave), dao.reservadosAlBot(),
                        dao.simuladorAlBot(), ac == null ? null : ac.pideId());
```

`motivoParaSoltar`: la de 6 argumentos pasa a delegar, y el cuerpo actual se mueve a una de 7:

```java
    static String motivoParaSoltar(FilaPedido f, MovilNsys movil, Function<MovilNsys, LoQueVale.Valor> vale, boolean puesto,
                                   boolean alBot, boolean simuladorAlBot) {
        return motivoParaSoltar(f, movil, vale, puesto, alBot, simuladorAlBot, null);
    }

    /** Como la de 6 argumentos; {@code pideId} (04/12): si el pedido pide grado ID, o null si no se sabe (SKU que el maestro no
     *  conoce): entonces no se suelta por el ID. ID solo con ID: se suelta como {@link #NO_VENDIBLE} un ID reservado para un pedido
     *  que no es de ID y el móvil de un pedido de ID que ya no es ID. */
    static String motivoParaSoltar(FilaPedido f, MovilNsys movil, Function<MovilNsys, LoQueVale.Valor> vale, boolean puesto,
                                   boolean alBot, boolean simuladorAlBot, Boolean pideId) {
        if (f.cerradaEn() != null && f.envioFecha() != null) return ENVIADA_SIN_IMEI;
        // Como la regla de la 0.9.47: «Cancelar móvil» antes que «ya no está»; con etiqueta impresa, el movil pudo salir.
        if (Marca.CANCELADO.name().equals(f.marca())) return f.impresaEn() != null ? CON_ETIQUETA : CANCELADA;
        if (f.cerradaEn() != null) return delSimulador(f) ? CANCELADA : YA_NO_ESTA;
        if (f.marca() != null) return f.impresaEn() != null ? CON_ETIQUETA : MARCADA;
        if (movil == null) return NO_DISPONIBLE;
        if (CAJAS_REVISAR.contains(Normalizacion.caja(movil.location()))) return NO_ENCONTRADO;
        String grado = grado(movil, vale);
        EstadoMovil estado = movil.estado() == null ? null : movil.estado().conGrado(grado);
        if (estado == EstadoMovil.DE_PEDIDO && !(alBot && (!delSimulador(f) || simuladorAlBot))) return EN_PEDIDOS_REALIZADOS;
        // 1.1.0: F, FD o RMA no se venden; tambien «de pedido» (con al-bot, el descuento del bot no cambia el grado).
        boolean vivo = movil.estado() == EstadoMovil.STOCK || movil.estado() == EstadoMovil.DE_PEDIDO;
        if (vivo && grado != null && EstadoMovil.NO_VENDIBLES.contains(grado.strip().toUpperCase(java.util.Locale.ROOT))) return NO_VENDIBLE;
        // 04/12: ID solo con ID.
        if (vivo && pideId != null && GradoId.es(grado) != pideId) return NO_VENDIBLE;
        if (estado != EstadoMovil.STOCK && estado != EstadoMovil.DE_PEDIDO) return NO_DISPONIBLE;
        if (puesto) return PUESTO_EN_OTRA;
        return null;
    }
```

Es el cuerpo de hoy (líneas 208-223) sin cambios, con una sola línea nueva, la del ID.

Javadoc de `NO_VENDIBLE`: añadir «04/12: también un ID que no va con su pedido (ID solo con ID): la regla de devoluciones lo devuelve a su caja».

Imports que pueden faltar en `Reservas`: `java.util.LinkedHashSet` (ya se usa), `java.util.Set` (ya se usa).

- [x] **Step 4: Ver que pasan:** `mvn -q test -Dtest='ReservasTest,ReglaDevolucionesTest'` y después `mvn -q test`. Expected: PASS.
- [x] **Step 5: Commit:**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/Reservas.java src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java src/test/java/com/reparaciones/servidor/bot/ReglaDevolucionesTest.java
git commit -m "feat(pedidos): se suelta la reserva de un ID que no va con su pedido (NO_VENDIBLE) y el bot lo devuelve"
```

---

### Task 4: Web · motivo `GRADO_ID`

**Files:**
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/filas.ts` (`MOTIVOS_ROJOS` :36, `textoMotivoCorto` :50-71, `textoMotivo` :90-109, `MOTIVOS_SKU` :127)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/AyudaPedidos.tsx:50` (ejemplos del rojo)
- Test: `filas.test.ts`, `PedidosValidar.test.tsx`

**Interfaces:**
- Consumes: el servidor manda `motivo: 'GRADO_ID'` con `detalle.dato` = grado del móvil (Task 2).

- [x] **Step 1: Tests que fallan.**

`filas.test.ts`, en el `it.each` de `partesAviso`, dos filas más:

```ts
    ['GRADO_ID', 'A100', 'pedido de ID: es A100', 'rojo'],
    ['GRADO_ID', 'ID', 'es ID: el pedido no es de ID', 'rojo'],
```

y un caso nuevo dentro de `describe('partesAviso'…)`:

```ts
  it('GRADO_ID: la frase dice hacia dónde no cuadra (04/12)', () => {
    expect(lineasAviso(fila({ imei: IMEI, nivel: 'MAL', motivo: 'GRADO_ID', skuMovil: 'i13128AzulA', detalle: d({ dato: 'A' }) })))
      .toEqual(['el pedido es de grado ID y el móvil no (A): es i13128AzulA'])
    expect(lineasAviso(fila({ imei: IMEI, nivel: 'MAL', motivo: 'GRADO_ID', skuMovil: 'i13128AzulID', detalle: d({ dato: 'ID' }) })))
      .toEqual(['el móvil es ID y el pedido no es de grado ID: es i13128AzulID'])
    expect(claseCelda(fila({ imei: IMEI, nivel: 'MAL', motivo: 'GRADO_ID', detalle: d({ dato: 'n/a' }) }))).toBe('rojo')
  })
```

`PedidosValidar.test.tsx`, en «puedeValidar solo con los … motivos de SKU»: añadir `'GRADO_ID'` al primer array.

- [x] **Step 2: Ver que fallan** (PowerShell): `Set-Location "C:\Users\dev\Documents\wt\web-grado-id"; npx vitest run src/modules/telefonos/pedidos/filas.test.ts src/modules/telefonos/pedidos/PedidosValidar.test.tsx`. Expected: FAIL («revisar» en vez del texto; tono naranja; puedeValidar false).

- [x] **Step 3: Implementación** en `filas.ts`.

```ts
/** Los motivos «otro móvil o no se vende» (0.9.46.2) y «ID solo con ID» (04/12): en rojo; el resto de lo que no cuadra lo arregla el
 *  taller (naranja). */
export const MOTIVOS_ROJOS = ['NO_EN_NSYS', 'EN_OTRA_FILA', 'SKU_DESCONOCIDO', 'MODELO', 'CAPACIDAD', 'GRADO_NO_VENDIBLE', 'GRADO_ID']

/** GRADO_ID (04/12): el dato es el grado del móvil. Si es ID, el pedido no es de ID; si no, el pedido es de ID y el móvil no. */
const esMovilId = (dato: string | null | undefined): boolean => /^(ms)?id$/i.test((dato ?? '').trim())
```

En `textoMotivoCorto`, tras `case 'GRADO_NO_VENDIBLE'`:

```ts
    case 'GRADO_ID': return esMovilId(dato) ? 'es ID: el pedido no es de ID' : `pedido de ID: es ${dato ?? 'otro grado'}`
```

En `textoMotivo`, tras `case 'GRADO_NO_VENDIBLE'`:

```ts
    case 'GRADO_ID': return esMovilId(f.detalle?.dato) ? `el móvil es ID y el pedido no es de grado ID${es}` : `el pedido es de grado ID y el móvil no${dato}${es}`
```

`MOTIVOS_SKU`:

```ts
export const MOTIVOS_SKU = ['MODELO', 'CAPACIDAD', 'COLOR', 'GRADO', 'COLOR_O_GRADO', 'GRADO_NO_VENDIBLE', 'GRADO_ID', 'SKU_DESCONOCIDO']
```

`AyudaPedidos.tsx:50`: en la lista de ejemplos del rojo, tras «no se vende: F», añadir «pedido de ID: es A». La línea queda: `IMEI en rojo: es otro móvil o no se puede vender («modelo: 14», «capacidad: 256GB», «no se vende: F», «pedido de ID: es A», «no está en NSYS», «en otro pedido»). Cuenta en «no cuadran».`

- [x] **Step 4: Ver que pasan:** el mismo comando y después `npx vitest run src/modules/telefonos`. Expected: PASS (si un test de la ayuda compara la línea entera, actualizarlo con el texto de arriba).
- [x] **Step 5: Commit** (web):

```bash
git add src/modules/telefonos/pedidos/filas.ts src/modules/telefonos/pedidos/AyudaPedidos.tsx src/modules/telefonos/pedidos/filas.test.ts src/modules/telefonos/pedidos/PedidosValidar.test.tsx
git commit -m "feat(pedidos): aviso GRADO_ID en rojo y validable (ID solo con ID)"
```

(Añadir también el test de la ayuda si hubo que tocarlo.)

---

### Task 5: Versión, docs y comprobación completa

**Files:** `gestion-reparaciones-web/package.json`, `package-lock.json`, `CHANGELOG.md`; raíz `docs/modulos/pedidos.md` (en el worktree `docs-grado-id`) y este plan.

- [x] **Step 1: Número.** Mirar la versión de `main` de la web: `git -C /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web show main:package.json | grep '"version"'`. Si es **1.3.0**, esta es **1.3.1**; si es **1.2.1**, esta es **1.2.2**. (Llamémosla V.)
- [x] **Step 2:** PowerShell en `web-grado-id`: `npm version V --no-git-tag-version`.
- [x] **Step 3: CHANGELOG** (web), entrada nueva arriba: `## [V] - 2026-12-04 — Grado ID: solo con ID`, con tres puntos: a un pedido de ID solo se le reserva un ID (si no hay, en blanco; nunca un n/a ni otro grado); la reserva de un ID que no va con su pedido se suelta y el bot lo devuelve a su caja; aviso rojo «pedido de ID: es A» / «es ID: el pedido no es de ID», validable, y la lista de propuestos solo ofrece lo que corresponde.
- [x] **Step 4: `docs/modulos/pedidos.md`** (raíz, worktree `docs-grado-id`): un párrafo «Grado ID» en la parte de reservas (la regla en dos frases) y una fila en la tabla de versiones encima de la de 1.2.1 (o de la 1.3.0): `| V | Grado ID solo con ID: a un pedido de ID solo un ID (si no, en blanco); se suelta la reserva de un ID que no va con su pedido (NO_VENDIBLE, el bot lo devuelve); aviso rojo GRADO_ID, validable |`. Sin datos de la empresa.
- [x] **Step 5: Comprobación completa:** servidor `mvn -q test` (Bash); web `npm run check` (PowerShell). Solo puede fallar el preexistente conocido.
- [x] **Step 6: Commits:** web `chore: version V (grado ID solo con ID)`; raíz `docs: V, grado ID solo con ID` (con este plan marcado).
- [x] **Step 7: Parar.** Merge, push, tags, gitlinks y preprod los confirma el usuario. En preprod (guion aparte): un pedido de ID de prueba con un SKU `…ID` real, con un ID en stock y sin él; y un reservado al que se le cambia el grado a ID.
