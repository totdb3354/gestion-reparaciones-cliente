# Una reserva cambia sola a un móvil de puesto mejor (1.8.0): plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** En la pasada de reservas (cada 5 min), después de reservar las filas que esperan, una fila con reserva cambia su
reservado por un móvil libre de un **puesto estrictamente mejor**. El de antes se suelta como `MEJOR_PUESTO` y el bot lo devuelve
a su caja.

**Architecture:** Servidor Spring (`gestion-reparaciones-servidor`) y web React/TS (`gestion-reparaciones-web`), repos anidados en el
repo raíz.
- **Servidor:**
  - `Reparto.Fila` gana un tope de puesto: con tope, solo acepta candidatos de un puesto menor.
  - `Reparto.puestoDelPorque` lee el «Puesto N» de un porqué.
  - `FilasDAO.puestosReservados` da el puesto con el que se reservó cada fila (del último apunte `RESERVADO` de su reservado).
  - `FilasDAO.mejorarReserva` hace el cambio con la fila bloqueada.
  - `Reservas.pasada` gana un paso 4, con el interruptor `pedidos.reserva.mejorar`.
  - `BotDAO` cuenta `MEJOR_PUESTO` como salida de reserva.
- **Web:** el texto del historial, una frase de la ayuda, el CHANGELOG y el número 1.8.0.
- **Raíz:** doc del módulo Pedidos.
- **Apuntes:** guiones de preprod y producción.

**Tech Stack:** Java 17 + Maven (Bash), Spring Boot 3.3, JUnit 5 + Mockito; Vitest + npm (PowerShell).

**Spec:** [docs/superpowers/specs/2026-12-15-mejorar-reserva-design.md](../specs/2026-12-15-mejorar-reserva-design.md)

## Global Constraints

- **Qué es mejor:** solo un **puesto** estrictamente menor (tabla 4.1 de Amazon, 4.2 de la web). Ni caja, ni grado, ni antigüedad
  dentro del mismo puesto.
- **Orden:** primero el paso 3 (filas sin reserva); el paso 4 (mejoras) solo coge lo que sobra. Una mejora **nunca** coge el
  reservado de otra fila, lo picado, lo retenido ni lo reservado en el paso 3 de la misma pasada.
- **Filas que pueden mejorar:** las que el paso 2 **no** soltó, que cumplen `Reservas.espera(f)` (de ShippyPro o del Simulador
  encendido, viva, sin marca, sin IMEI, con canal) y cuyo SKU conoce el maestro. Nunca una enviada que espera al picado (1.5.3).
- **El puesto de la reserva** se lee del porqué del último apunte `RESERVADO` de la fila **con el IMEI reservado de hoy**. Sin ese
  apunte o sin «Puesto N» al principio: no se mejora. Puesto 1: no se mejora. **No** se recalcula con NSYS.
- **Nombres:** motivo `Reservas.MEJOR_PUESTO = "MEJOR_PUESTO"`; `Reparto.Fila.puestoTope` (`Integer`, null = sin tope);
  `static Integer Reparto.puestoDelPorque(String)`; `Map<Integer, Integer> FilasDAO.puestosReservados(Map<Integer, String>)`;
  `boolean FilasDAO.mejorarReserva(int idFila, String imeiViejo, String imeiNuevo, String porque, LocalDateTime ahora)`;
  `Reservas.Resumen(reservadas, soltadas, sinStock, mejoradas)` con un constructor de 3 argumentos (`mejoradas = 0`).
- **Porqué nuevo:** el del reparto + ` (antes puesto N)`: `Puesto 1 · Caja · Listos · A (antes puesto 3)`.
- **Apuntes:** `RESERVA_QUITADA` (IMEI_ANTERIOR = viejo, DETALLE = `MEJOR_PUESTO`), luego `RESERVADO` (IMEI_NUEVO = nuevo, DETALLE =
  porqué), los dos sin usuario y con la misma hora, en una sola transacción con la fila bloqueada.
- **Bot:** `MEJOR_PUESTO` en `BotDAO.MOTIVOS_RESERVA_SALIDA` y en `BotDAO.ES_SALIDA`. **No** en `FilasDAO.SQL_RESERVAS_QUE_SALIERON`
  (el móvil no salió).
- **Interruptor:** `pedidos.reserva.mejorar` (`PEDIDOS_RESERVA_MEJORAR`), por defecto `true`. Con `false`, la pasada es la de antes
  y ni siquiera consulta los puestos.
- **Versión 1.8.0**, reservada en `C:/Users/dev/Documents/Apuntes/versiones.md`. La web sube `package.json` a `1.8.0`; el servidor
  no lleva número en el código (solo el tag).
- **En el móvil:** sin cambios de diseño (una línea más del historial y de la ayuda). Nada de anchos fijos nuevos.
- **Ramas y worktrees:** `dev_mejorar_reserva` en servidor y web, en worktrees nuevos desde `origin/main`:
  `C:/Users/dev/Documents/wt/servidor-mejorar-reserva` y `C:/Users/dev/Documents/wt/web-mejorar-reserva`. La raíz usa el
  worktree ya creado `C:/Users/dev/Documents/wt/docs-mejorar-reserva` (rama `docs_mejorar_reserva`). **No tocar** el checkout
  principal `C:/Users/dev/Documents/ProgramaReparaciones` (está en la rama de otra sesión) ni ramas de otras sesiones.
- **Git:** commits **sin** `Co-Authored-By`; `git add` con rutas concretas. Nada de merge, push, tags, preprod ni producción sin
  confirmación de Imad.
- **Herramientas:** Maven desde **Bash**. npm desde **PowerShell con `C:` mayúscula**.
- **Datos:** de tests inventados (los repos son públicos). Los IMEI, pedidos y nombres reales van solo en `Apuntes`.

---

### Task 0: Worktrees y línea base

- [ ] **Step 1: Crear los worktrees** (Bash):

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q && git worktree add -b dev_mejorar_reserva ../../wt/servidor-mejorar-reserva origin/main && git -C ../../wt/servidor-mejorar-reserva branch --unset-upstream
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q && git worktree add -b dev_mejorar_reserva ../../wt/web-mejorar-reserva origin/main && git -C ../../wt/web-mejorar-reserva branch --unset-upstream
```

Expected: `Preparing worktree (new branch 'dev_mejorar_reserva')` dos veces.

- [ ] **Step 2: Línea base del servidor** (Bash): `cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva && mvn -q test`
Expected: `BUILD SUCCESS` (incluye `OpenApiContractTest`, que levanta el contexto de Spring). Si algo falla, parar y avisar.

- [ ] **Step 3: Línea base de la web** (PowerShell): `Set-Location "C:\Users\dev\Documents\wt\web-mejorar-reserva"; npm ci; npx vitest run src/modules/telefonos/pedidos`
Expected: todos en verde salvo, si sale, el fallo ya conocido de `PedidosFiltros` («<2 caracteres»). Anotar el número.

---

### Task 1: Servidor · `Reparto` con tope de puesto y `puestoDelPorque`

**Files:**
- Modify: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/main/java/com/reparaciones/servidor/pedidos/Reparto.java`
- Test: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/test/java/com/reparaciones/servidor/pedidos/RepartoTest.java`

**Interfaces:**
- Produces: `record Reparto.Fila(int id, Canal canal, String pais, LocalDate fechaPedido, Aceptacion aceptacion, Integer puestoTope)`,
  con el constructor de 5 argumentos (tope null) que ya usan el paso 3 y los tests; `static Integer Reparto.puestoDelPorque(String porque)`.

- [ ] **Step 1: Tests que fallan.** Al final de `RepartoTest` (antes de la última `}`), añadir:

```java
    // ── 1.8.0: mejorar una reserva (tope de puesto) ──

    private static Reparto.Fila conTope(Reparto.Fila f, int tope) {
        return new Reparto.Fila(f.id(), f.canal(), f.pais(), f.fechaPedido(), f.aceptacion(), tope);
    }

    @Test void conTopeSoloAceptaUnPuestoEstrictamenteMejor() {
        Reparto.Fila web = fila(1, Canal.DISTRIBUIDORES, "ES", HOY, ac(false, "Azul", "A"));
        MovilNsys exacto = movil("001", "Azul", "A", D1);      // puesto 1
        MovilNsys cOtroColor = movil("002", "Negro", "C", D1); // puesto 3 (pedido A, C de otro color)
        List<Reparto.Resultado> r = de(List.of(conTope(web, 3)), List.of(exacto, cOtroColor));
        assertEquals(List.of("001"), imeis(r));
        assertEquals(List.of(1), puestos(r));
        assertEquals(Arrays.asList((String) null), imeis(de(List.of(conTope(web, 3)), List.of(cOtroColor))), "el mismo puesto no mejora");
        assertEquals(Arrays.asList((String) null), imeis(de(List.of(conTope(web, 1)), List.of(exacto))), "con el 1 no hay nada mejor");
    }

    @Test void unMovilQueNoMejoraAUnaFilaSigueLibreParaLaSiguiente() {
        Aceptacion webA = ac(false, "Azul", "A");
        // La 1 va antes (pedido más antiguo) pero ya tiene un exacto (tope 1): el exacto libre no la mejora y se lo lleva la 2.
        Reparto.Fila primera = conTope(fila(1, Canal.DISTRIBUIDORES, "ES", HOY.minusDays(1), webA), 1);
        Reparto.Fila segunda = conTope(fila(2, Canal.DISTRIBUIDORES, "ES", HOY, webA), 3);
        List<Reparto.Resultado> r = de(List.of(primera, segunda), List.of(movil("001", "Azul", "A", D1)));
        assertEquals(Arrays.asList(null, "001"), imeis(r));
    }

    @Test void sinTopeTodoComoAntes() {
        Reparto.Fila web = fila(1, Canal.DISTRIBUIDORES, "ES", HOY, ac(false, "Azul", "A"));
        assertNull(web.puestoTope());
        assertEquals(List.of(3), puestos(de(List.of(web), List.of(movil("002", "Negro", "C", D1)))));
    }

    @Test void elPuestoSaleDelPrincipioDelPorque() {
        assertEquals(Integer.valueOf(3), Reparto.puestoDelPorque("Puesto 3 · Caja · Pulir · C"));
        assertEquals(Integer.valueOf(1), Reparto.puestoDelPorque("Puesto 1 · Caja · Listos · A (antes puesto 3)"));
        assertEquals(Integer.valueOf(7), Reparto.puestoDelPorque(" Puesto 7 · En revisión · N/A "));
        assertNull(Reparto.puestoDelPorque(null));
        assertNull(Reparto.puestoDelPorque(""));
        assertNull(Reparto.puestoDelPorque("Puesto · Caja · Listos"));
        assertNull(Reparto.puestoDelPorque("Reservado a mano, antes Puesto 2 · Caja"));
    }
```

- [ ] **Step 2: Ver que fallan** (Bash): `cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva && mvn -q test -Dtest=RepartoTest`
Expected: error de compilación (`puestoTope`, constructor de 6 argumentos y `puestoDelPorque` no existen).

- [ ] **Step 3: Implementar.** En `Reparto.java`:

1. Imports: añadir `import java.util.regex.Matcher;` y `import java.util.regex.Pattern;` junto a los de `java.util`.
2. En el Javadoc de la clase, sustituir `Una reserva no cambia de fila: aquí solo entran las filas que esperan. Es puro.` por
   `Una reserva no pasa a otra fila: entran las filas que esperan y, desde la 1.8.0, las que pueden mejorar su reserva, con su
   puesto como tope (solo un puesto mejor). Es puro.`
3. Sustituir el record `Fila`:

```java
    /** Una fila que espera teléfono. {@code puestoTope} (1.8.0): para mejorar una reserva, el puesto que ya tiene; solo vale un
     *  candidato de un puesto menor. Null: sin tope (una fila que espera). */
    public record Fila(int id, Canal canal, String pais, LocalDate fechaPedido, Aceptacion aceptacion, Integer puestoTope) {
        public Fila(int id, Canal canal, String pais, LocalDate fechaPedido, Aceptacion aceptacion) {
            this(id, canal, pais, fechaPedido, aceptacion, null);
        }
    }
```

4. En `de(...)`, dentro del bucle de elegibles, sustituir:

```java
                Candidato c = candidato(f, pide, e);
                if (c != null && (mejor == null || ORDEN_CANDIDATOS.compare(c, mejor) < 0)) {
```

por:

```java
                Candidato c = candidato(f, pide, e);
                // 1.8.0: con tope, solo un puesto estrictamente mejor. Se descarta antes de comparar: un móvil que no mejora a esta
                // fila no queda «usado» y sigue libre para la siguiente.
                if (c != null && f.puestoTope() != null && c.puesto() >= f.puestoTope()) continue;
                if (c != null && (mejor == null || ORDEN_CANDIDATOS.compare(c, mejor) < 0)) {
```

5. Detrás del método `porque(...)`, añadir:

```java
    private static final Pattern PUESTO_DEL_PORQUE = Pattern.compile("^Puesto (\\d+) ·");

    /** 1.8.0: el puesto de un porqué de {@link #porque} («Puesto 3 · Caja · Pulir · C» → 3); null si no empieza por «Puesto N ·». */
    static Integer puestoDelPorque(String porque) {
        if (porque == null) return null;
        Matcher m = PUESTO_DEL_PORQUE.matcher(porque.strip());
        return m.find() ? Integer.valueOf(m.group(1)) : null;
    }
```

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=RepartoTest`
Expected: `BUILD SUCCESS`; los tests antiguos de `RepartoTest` siguen en verde.

- [ ] **Step 5: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva
git add src/main/java/com/reparaciones/servidor/pedidos/Reparto.java src/test/java/com/reparaciones/servidor/pedidos/RepartoTest.java
git commit -m "feat(pedidos): el reparto acepta un tope de puesto (para mejorar una reserva) y lee el puesto de un porque"
```

---

### Task 2: Servidor · `FilasDAO.puestosReservados` y `FilasDAO.mejorarReserva`

**Files:**
- Modify: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java`
- Modify: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/main/java/com/reparaciones/servidor/pedidos/Reservas.java` (solo la constante)
- Test: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/test/java/com/reparaciones/servidor/pedidos/ReservaDAOTest.java`

**Interfaces:**
- Consumes: `Reparto.puestoDelPorque(String)` (Task 1).
- Produces: `public static final String Reservas.MEJOR_PUESTO = "MEJOR_PUESTO"`;
  `public Map<Integer, Integer> FilasDAO.puestosReservados(Map<Integer, String> reservadoPorFila)`;
  `public boolean FilasDAO.mejorarReserva(int idFila, String imeiViejo, String imeiNuevo, String porque, LocalDateTime ahora)`;
  `static final String FilasDAO.SQL_RESERVADO_DE_FILAS`.

- [ ] **Step 1: La constante.** En `Reservas.java`, detrás de la constante `SIN_PICAR` y su Javadoc, añadir:

```java
    /** 1.8.0: la reserva cambia a un movil libre de un puesto mejor (paso 4 de la pasada). El de antes no salio: para el bot es una
     *  salida de reserva y lo devuelve a su caja. */
    public static final String MEJOR_PUESTO = "MEJOR_PUESTO";
```

- [ ] **Step 2: Tests que fallan.** En `ReservaDAOTest`:
  - Añadir el import `import java.util.LinkedHashMap;` y `import java.util.Map;`.
  - Detrás de `private static final String IMEI_2 = …;`, añadir `private static final String IMEI_3 = "350000000000003";`.
  - Antes de la sección `// ---------------------------------------------------------------- resolverReservaPuesta`, añadir:

```java
    // ---------------------------------------------------------------- puestosReservados (1.8.0)

    private static final String RESERVADO_DE_FILAS = "SELECT ID_FILA, IMEI_NUEVO, DETALLE FROM Pedido_fila_cambio WHERE TIPO = 'RESERVADO'"
            + " AND ID_FILA IN (?, ?) ORDER BY ID_CAMBIO";

    /** Lo que da la consulta para las filas 5 y 6, en orden de ID_CAMBIO: cada apunte es {idFila, IMEI_NUEVO, DETALLE}. */
    private void apuntesReservado(Object[]... apuntes) {
        when(jdbc.query(eq(RESERVADO_DE_FILAS), any(RowMapper.class), eq(5), eq(6))).thenAnswer(inv -> {
            List<Object> r = new ArrayList<>();
            for (Object[] a : apuntes) {
                ResultSet rs = mock(ResultSet.class);
                when(rs.getInt("ID_FILA")).thenReturn((Integer) a[0]);
                when(rs.getString("IMEI_NUEVO")).thenReturn((String) a[1]);
                when(rs.getString("DETALLE")).thenReturn((String) a[2]);
                r.add(inv.<RowMapper<Object>>getArgument(1).mapRow(rs, 0));
            }
            return r;
        });
    }

    /** Las filas 6 y 5 (desordenadas a proposito: la consulta va por id) con sus reservados de hoy. */
    private static Map<Integer, String> reservadosDeHoy() {
        Map<Integer, String> m = new LinkedHashMap<>();
        m.put(6, IMEI_2);
        m.put(5, IMEI_1);
        return m;
    }

    @Test void puestosReservadosDaElPuestoDelUltimoReservadoDelImeiDeHoy() {
        apuntesReservado(
                new Object[] {5, IMEI_3, "Puesto 1 · Caja · Listos · A"},        // una reserva anterior de otro IMEI: no cuenta
                new Object[] {5, IMEI_1, "Puesto 3 · Caja · Pulir · C"},
                new Object[] {6, " " + IMEI_2 + " ", "Puesto 2 · Caja · Listos · B"}); // por clave de cruce
        assertEquals(Map.of(5, 3, 6, 2), dao.puestosReservados(reservadosDeHoy()));
    }

    @Test void puestosReservadosElUltimoApunteManda() {
        apuntesReservado(
                new Object[] {5, IMEI_1, "Puesto 3 · Caja · Pulir · C"},
                new Object[] {5, IMEI_1, "Puesto 1 · Caja · Listos · A (antes puesto 3)"},
                new Object[] {6, IMEI_2, "Puesto 2 · Caja · Listos · B"},
                new Object[] {6, IMEI_2, "sin puesto"});
        assertEquals(Map.of(5, 1), dao.puestosReservados(reservadosDeHoy()));
    }

    @Test void puestosReservadosSinPuestoLegibleOSinImeiNoCuenta() {
        apuntesReservado(new Object[] {5, IMEI_1, null}, new Object[] {6, null, "Puesto 2 · Caja · Listos · B"});
        assertEquals(Map.of(), dao.puestosReservados(reservadosDeHoy()));
    }

    @Test void puestosReservadosSinFilasNoConsulta() {
        assertEquals(Map.of(), dao.puestosReservados(Map.of()));
        verifyNoInteractions(jdbc);
    }

    // ---------------------------------------------------------------- mejorarReserva (1.8.0)

    private static final String PORQUE_MEJOR = "Puesto 1 · Caja · Listos · A (antes puesto 3)";

    @Test void mejorarApuntaLaQuitadaPoneElNuevoYApuntaElReservado() {
        bloqueada("SHIPPYPRO", null, null, null, IMEI_1, null);
        assertTrue(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        var orden = inOrder(jdbc);
        orden.verify(jdbc).query(eq(BLOQUEO), any(RowMapper.class), eq(5));
        orden.verify(jdbc).update(APUNTE, 5, null, T, IMEI_1, null, CambioImei.RESERVA_QUITADA, "MEJOR_PUESTO");
        orden.verify(jdbc).update(RESERVAR, IMEI_2, T, 5);
        orden.verify(jdbc).update(APUNTE, 5, null, T, null, IMEI_2, CambioImei.RESERVADO, PORQUE_MEJOR);
    }

    @Test void mejorarTambienEnUnaFilaDelSimuladorConLosImeiRecortados() {
        bloqueada("SIMULADOR", "", null, null, IMEI_1, null);
        assertTrue(dao.mejorarReserva(5, " " + IMEI_1 + " ", " " + IMEI_2 + " ", PORQUE_MEJOR, AHORA));
        verify(jdbc).update(RESERVAR, IMEI_2, T, 5);
        verify(jdbc).update(APUNTE, 5, null, T, null, IMEI_2, CambioImei.RESERVADO, PORQUE_MEJOR);
    }

    @Test void mejorarNoHaceNadaSiConElBloqueoLaFilaYaNoEsComoSeVio() {
        bloqueada("SHIPPYPRO", null, null, null, IMEI_3, null);          // su reserva ya es otra
        assertFalse(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        bloqueada("SHIPPYPRO", null, null, null, null, null);            // ya no tiene reserva
        assertFalse(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        bloqueada("SHIPPYPRO", IMEI_3, null, null, IMEI_1, null);        // alguien pico a la vez
        assertFalse(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        bloqueada("SHIPPYPRO", null, "EN_REVISION", null, IMEI_1, null); // con marca
        assertFalse(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        bloqueada("SHIPPYPRO", null, null, AHORA, IMEI_1, null);         // cerrada
        assertFalse(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        bloqueada("HISTORICO", null, null, null, IMEI_1, null);          // ni de ShippyPro ni del Simulador
        assertFalse(dao.mejorarReserva(5, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA));
        assertFalse(dao.mejorarReserva(6, IMEI_1, IMEI_2, PORQUE_MEJOR, AHORA)); // no existe
        noEscribe();
    }

    @Test void mejorarNoAdmiteUnNuevoVacioOQueNoCabe() {
        bloqueada("SHIPPYPRO", null, null, null, IMEI_1, null);
        assertFalse(dao.mejorarReserva(5, IMEI_1, " ", PORQUE_MEJOR, AHORA));
        assertFalse(dao.mejorarReserva(5, IMEI_1, null, PORQUE_MEJOR, AHORA));
        assertFalse(dao.mejorarReserva(5, IMEI_1, "1".repeat(FilasDAO.ANCHO_RESERVADO + 1), PORQUE_MEJOR, AHORA));
        assertFalse(dao.mejorarReserva(5, null, IMEI_2, PORQUE_MEJOR, AHORA));
        noEscribe();
    }

    @Test void mejorarVaEnReadCommitted() throws Exception {
        var m = FilasDAO.class.getMethod("mejorarReserva", int.class, String.class, String.class, String.class, LocalDateTime.class);
        var t = m.getAnnotation(org.springframework.transaction.annotation.Transactional.class);
        assertNotNull(t);
        assertEquals(org.springframework.transaction.annotation.Isolation.READ_COMMITTED, t.isolation());
    }
```

- [ ] **Step 3: Ver que fallan** (Bash): `cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva && mvn -q test -Dtest=ReservaDAOTest`
Expected: error de compilación (`puestosReservados` y `mejorarReserva` no existen).

- [ ] **Step 4: Implementar.** En `FilasDAO.java`:

1. Import: añadir `import java.util.HashMap;` (los demás ya están).
2. Detrás de `SQL_RESERVADAS_POR_PUESTO`, añadir:

```java
    /** 1.8.0: los apuntes RESERVADO de las filas {@code (%s)}, del mas antiguo al mas reciente (el ultimo manda). */
    static final String SQL_RESERVADO_DE_FILAS = "SELECT ID_FILA, IMEI_NUEVO, DETALLE FROM Pedido_fila_cambio WHERE TIPO = 'RESERVADO'"
            + " AND ID_FILA IN (%s) ORDER BY ID_CAMBIO";
```

3. En el record `BloqueadaReserva`, detrás de `esperando()`, añadir:

```java
        /** 1.8.0: viva, de ShippyPro o del Simulador, sin marca, sin IMEI y con reserva: la que puede cambiar a un puesto mejor. */
        boolean mejorable() {
            return ("SHIPPYPRO".equals(origen) || SincroSimulador.ORIGEN.equals(origen)) && cerradaEn == null && marca == null && sinImei() && reservado != null;
        }
```

4. Detrás del método `reservar(...)`, añadir:

```java
    /** 1.8.0: cambia la reserva de la fila de {@code imeiViejo} a {@code imeiNuevo} (un movil de un puesto mejor; lo decide
     *  {@link Reservas}). Solo si, con la fila bloqueada, sigue viva, de ShippyPro o del Simulador, sin marca, sin IMEI y con
     *  {@code imeiViejo} reservado (por {@link NsysDAO#claveCruce}), y el nuevo cabe en la columna. En una transaccion: apunta
     *  RESERVA_QUITADA del viejo con {@link Reservas#MEJOR_PUESTO}, pone el nuevo en IMEI_RESERVADO y RESERVADA_EN, y apunta RESERVADO
     *  con el porque. Sin usuario: lo hace la pasada. true si cambio. */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public boolean mejorarReserva(int idFila, String imeiViejo, String imeiNuevo, String porque, LocalDateTime ahora) {
        String nuevo = imeiNuevo == null ? "" : imeiNuevo.strip();
        if (imeiViejo == null || nuevo.isEmpty() || nuevo.length() > ANCHO_RESERVADO) return false;
        Optional<BloqueadaReserva> f = bloquearParaReserva(idFila);
        if (f.isEmpty() || !f.get().mejorable()) return false;
        if (!NsysDAO.claveCruce(f.get().reservado()).equals(NsysDAO.claveCruce(imeiViejo))) return false;
        Timestamp t = Timestamp.valueOf(ahora);
        jdbc.update(SQL_CAMBIO_RESERVA, idFila, null, t, f.get().reservado(), null, CambioImei.RESERVA_QUITADA, Reservas.MEJOR_PUESTO);
        jdbc.update(SQL_RESERVAR, nuevo, t, idFila);
        jdbc.update(SQL_CAMBIO_RESERVA, idFila, null, t, null, nuevo, CambioImei.RESERVADO, AnchosNsys.corta(porque, ANCHO_DETALLE));
        return true;
    }

    /** 1.8.0: el puesto con el que se reservo cada fila de {@code reservadoPorFila} (id → IMEI reservado de hoy): el «Puesto N» del
     *  porque de su ultimo apunte RESERVADO con ese IMEI (por {@link NsysDAO#claveCruce}). No salen las filas sin ese apunte ni
     *  aquellas cuyo ultimo apunte no empieza por «Puesto N». Sin filas, no consulta. */
    public Map<Integer, Integer> puestosReservados(Map<Integer, String> reservadoPorFila) {
        Map<Integer, Integer> r = new HashMap<>();
        if (reservadoPorFila.isEmpty()) return r;
        record Apunte(int idFila, String imei, String detalle) {}
        List<Integer> ids = new ArrayList<>(new TreeSet<>(reservadoPorFila.keySet()));
        List<Apunte> apuntes = jdbc.query(String.format(SQL_RESERVADO_DE_FILAS, marcas(ids.size())),
                (rs, n) -> new Apunte(rs.getInt("ID_FILA"), rs.getString("IMEI_NUEVO"), rs.getString("DETALLE")), ids.toArray());
        for (Apunte a : apuntes) {
            String reservado = reservadoPorFila.get(a.idFila());
            if (reservado == null || a.imei() == null || !NsysDAO.claveCruce(a.imei()).equals(NsysDAO.claveCruce(reservado))) continue;
            Integer puesto = Reparto.puestoDelPorque(a.detalle());
            if (puesto == null) r.remove(a.idFila());
            else r.put(a.idFila(), puesto);
        }
        return r;
    }
```

- [ ] **Step 5: Ver que pasan** (Bash): `mvn -q test -Dtest=ReservaDAOTest,RepartoTest`
Expected: `BUILD SUCCESS`.

- [ ] **Step 6: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva
git add src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java src/main/java/com/reparaciones/servidor/pedidos/Reservas.java src/test/java/com/reparaciones/servidor/pedidos/ReservaDAOTest.java
git commit -m "feat(pedidos): el DAO cambia una reserva a un puesto mejor (MEJOR_PUESTO) y da el puesto con el que se reservo cada fila"
```

---

### Task 3: Servidor · paso 4 de la pasada e interruptor

**Files:**
- Modify: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/main/java/com/reparaciones/servidor/pedidos/Reservas.java`
- Test: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java`

**Interfaces:**
- Consumes: `Reparto.Fila` con tope (Task 1); `FilasDAO.puestosReservados`, `FilasDAO.mejorarReserva`, `Reservas.MEJOR_PUESTO` (Task 2).
- Produces: `record Reservas.Resumen(int reservadas, int soltadas, int sinStock, int mejoradas)` con constructor de 3 argumentos;
  constructor `Reservas(FilasDAO, NsysDAO, TallerNsys, boolean simuladorActivo, CalendarioLaboral calendario, boolean mejorar)`
  (`@Autowired`, `mejorar` = `${pedidos.reserva.mejorar:true}`).

- [ ] **Step 1: Tests que fallan.** En `ReservasTest`, al final de la clase (antes de la última `}`), añadir:

```java
    // ---------------------------------------------------------------- 4. mejorar (1.8.0)

    /** Un iPhone 13 128GB en Listos del color y grado que se diga (SKU «i13128» + color + grado). */
    private static MovilNsys deColor(String imei, String color, String grado) {
        return new MovilNsys(imei, "BT-1", "Apple iPhone 13 128GB", grado, "Available", LISTOS, "Proveedor", LocalDate.of(2026, 9, 1),
                null, "i13128" + color + grado, "13", "13", "128GB", color, grado, false, null, null, EstadoMovil.STOCK, null, null);
    }

    /** El puesto con el que se reservó cada fila (lo que da el DAO). */
    private void puestosReservados(Map<Integer, Integer> p) {
        when(dao.puestosReservados(any())).thenReturn(p);
    }

    private void mejorarFunciona() {
        when(dao.mejorarReserva(anyInt(), anyString(), anyString(), anyString(), any())).thenReturn(true);
    }

    @Test void unaReservaDePuesto3CambiaAUnExactoLibre() {
        filas(reservada(1, IMEI_1));
        reservados(deColor(IMEI_1, "Negro", "C"));                 // pedido Azul A: un C de otro color es el puesto 3
        stock(deColor(IMEI_1, "Negro", "C"), enStock(IMEI_2));
        puestosReservados(Map.of(1, 3));
        mejorarFunciona();
        Reservas.Resumen r = reservas.pasada(AHORA);
        verify(dao).puestosReservados(Map.of(1, IMEI_1));
        verify(dao).mejorarReserva(1, IMEI_1, IMEI_2, "Puesto 1 · Caja · Listos · A (antes puesto 3)", AHORA);
        verify(dao, never()).soltarReserva(anyInt(), any(), any(), any());
        assertEquals(new Reservas.Resumen(0, 0, 0, 1), r);
    }

    @Test void lasFilasSinReservaVanPrimero() {
        filas(reservada(1, IMEI_1), esperando(2));
        reservados(deColor(IMEI_1, "Negro", "C"));
        stock(enStock(IMEI_2));
        puestosReservados(Map.of(1, 3));
        mejorarFunciona();
        reservas.pasada(AHORA);
        verify(dao).reservar(2, IMEI_2, "Puesto 1 · Caja · Listos · A", AHORA);
        verify(dao, never()).mejorarReserva(anyInt(), any(), any(), any(), any());
    }

    @Test void unaReservaDePuesto1NoSeTocaNiSeLeeElStock() {
        filas(reservada(1, IMEI_1));
        reservados(enStock(IMEI_1));
        stock(enStock(IMEI_1), enStock(IMEI_2));
        puestosReservados(Map.of(1, 1));
        reservas.pasada(AHORA);
        verify(dao, never()).mejorarReserva(anyInt(), any(), any(), any(), any());
        verify(nsys, never()).enEmpresa();
    }

    @Test void sinPuestoConocidoNoSeMejora() {
        filas(reservada(1, IMEI_1));
        reservados(deColor(IMEI_1, "Negro", "C"));
        stock(enStock(IMEI_2));
        puestosReservados(Map.of());
        reservas.pasada(AHORA);
        verify(dao, never()).mejorarReserva(anyInt(), any(), any(), any(), any());
        verify(nsys, never()).enEmpresa();
    }

    @Test void unaFilaEnviadaQueEsperaAlPicadoNoSeMejoraNiSePreguntaSuPuesto() {
        filas(fila(1, null, null, AHORA.minusHours(1), AHORA.minusHours(1), IMEI_1, null));
        reservados(deColor(IMEI_1, "Negro", "C"));
        stock(enStock(IMEI_2));
        puestosReservados(Map.of(1, 3));
        reservas.pasada(AHORA);
        verify(dao, never()).soltarReserva(anyInt(), any(), any(), any());
        verify(dao, never()).puestosReservados(any());
        verify(dao, never()).mejorarReserva(anyInt(), any(), any(), any(), any());
    }

    @Test void elReservadoDeOtraFilaNoEsCandidato() {
        filas(reservada(1, IMEI_1), reservada(2, IMEI_2));
        reservados(deColor(IMEI_1, "Negro", "C"), enStock(IMEI_2));
        stock(deColor(IMEI_1, "Negro", "C"), enStock(IMEI_2));
        puestosReservados(Map.of(1, 3, 2, 1));
        mejorarFunciona();
        reservas.pasada(AHORA);
        verify(dao, never()).mejorarReserva(anyInt(), any(), any(), any(), any());
    }

    @Test void dosReservasNoSeLlevanElMismoMovil() {
        filas(reservada(1, IMEI_1), reservada(2, IMEI_3));
        reservados(deColor(IMEI_1, "Negro", "C"), deColor(IMEI_3, "Negro", "C"));
        stock(enStock(IMEI_2));
        puestosReservados(Map.of(1, 3, 2, 3));
        mejorarFunciona();
        assertEquals(1, reservas.pasada(AHORA).mejoradas());
        verify(dao).mejorarReserva(eq(1), eq(IMEI_1), eq(IMEI_2), anyString(), eq(AHORA));
        verify(dao, never()).mejorarReserva(eq(2), any(), any(), any(), any());
    }

    @Test void unaMejoraQueElDaoNoHaceNoCuenta() {
        filas(reservada(1, IMEI_1));
        reservados(deColor(IMEI_1, "Negro", "C"));
        stock(enStock(IMEI_2));
        puestosReservados(Map.of(1, 3));
        // mejorarReserva da false (lo que devuelve el mock por defecto): alguien picó o cerró la fila a la vez.
        assertEquals(new Reservas.Resumen(0, 0, 0, 0), reservas.pasada(AHORA));
    }

    @Test void conElInterruptorApagadoNoSeMejoraNada() {
        Reservas sinMejorar = new Reservas(dao, nsys, taller, true, null, false);
        filas(reservada(1, IMEI_1));
        reservados(deColor(IMEI_1, "Negro", "C"));
        stock(enStock(IMEI_2));
        puestosReservados(Map.of(1, 3));
        mejorarFunciona();
        sinMejorar.pasada(AHORA);
        verify(dao, never()).puestosReservados(any());
        verify(dao, never()).mejorarReserva(anyInt(), any(), any(), any(), any());
    }

    @Test void mejorPuestoNoVetaElMovilComoLoQueSalio() {
        assertFalse(FilasDAO.SQL_RESERVAS_QUE_SALIERON.contains(Reservas.MEJOR_PUESTO));
    }
```

- [ ] **Step 2: Ver que fallan** (Bash): `cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva && mvn -q test -Dtest=ReservasTest`
Expected: error de compilación (`Resumen` de 4 argumentos, `mejoradas()` y el constructor de 6 argumentos no existen).

- [ ] **Step 3: Implementar en `Reservas.java`.**

1. Imports: añadir `import com.reparaciones.servidor.nsys.TrabajoAbierto;` y `import java.util.LinkedHashMap;`.
2. Javadoc de la clase: sustituir `3) reparte ({@link Reparto}) un telefono a las filas que esperan y apunta «sin stock» a las que se quedan sin.` por
   `3) reparte ({@link Reparto}) un telefono a las filas que esperan y apunta «sin stock» a las que se quedan sin; 4) (1.8.0, con
   {@code pedidos.reserva.mejorar}) cambia una reserva que sigue valiendo a un movil libre de un puesto mejor ({@link #MEJOR_PUESTO}).`
3. Sustituir el record `Resumen`:

```java
    /** Lo que hizo una pasada: filas reservadas, reservas soltadas, filas que esperan sin telefono que cumpla los criterios y (1.8.0)
     *  reservas cambiadas a un puesto mejor. */
    public record Resumen(int reservadas, int soltadas, int sinStock, int mejoradas) {
        public Resumen(int reservadas, int soltadas, int sinStock) {
            this(reservadas, soltadas, sinStock, 0);
        }
    }
```

4. Detrás del campo `calendario`, añadir:

```java
    /** 1.8.0: {@code pedidos.reserva.mejorar}: la pasada cambia una reserva a un movil libre de un puesto mejor (paso 4). */
    private final boolean mejorar;
```

5. Sustituir el constructor `@Autowired` actual (el de 5 argumentos) por estos dos:

```java
    /** Para las pruebas: con la mejora de reservas encendida. */
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller, boolean simuladorActivo, CalendarioLaboral calendario) {
        this(dao, nsysDao, taller, simuladorActivo, calendario, true);
    }

    @Autowired
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller,
                    @Value("${pedidos.simulador.activo:false}") boolean simuladorActivo, CalendarioLaboral calendario,
                    @Value("${pedidos.reserva.mejorar:true}") boolean mejorar) {
        this.dao = dao;
        this.nsysDao = nsysDao;
        this.taller = taller;
        this.simuladorActivo = simuladorActivo;
        this.calendario = calendario;
        this.mejorar = mejorar;
    }
```

6. En `pasada`, paso 2: detrás de `List<FilaPedido> esperando = new ArrayList<>();` añadir
   `List<Mantenida> mantenidas = new ArrayList<>();`, y sustituir:

```java
                if (motivo == null) {
                    retenidos.add(clave);
                    continue;
                }
```

por:

```java
                if (motivo == null) {
                    retenidos.add(clave);
                    mantenidas.add(new Mantenida(f, ac));
                    continue;
                }
```

7. En `pasada`, sustituir todo desde `        // 3. Reservar las que esperan (con canal y SKU que el maestro conoce).` hasta `        return resumen;` (incluido) por:

```java
        // 3. Reservar las que esperan (con canal y SKU que el maestro conoce).
        int reservadas = 0;
        int sinStock = 0;
        Bolsa bolsa = new Bolsa(puestos.keySet(), retenidos, resueltos, ahora);
        if (!esperando.isEmpty()) {
            Set<String> skus = new LinkedHashSet<>();
            for (FilaPedido f : esperando) if (f.sku() != null) skus.add(f.sku());
            AceptaSku acepta = new AceptaSku(skus.isEmpty() ? List.of() : nsysDao.productosPorSkuDeCanal(AceptaSku.conVariantes(skus)));
            Map<Integer, FilaPedido> porId = new HashMap<>();
            List<Reparto.Fila> paraReparto = new ArrayList<>();
            for (FilaPedido f : esperando) {
                Aceptacion ac = acepta.para(f.canal(), f.sku());
                if (ac == null) continue;
                porId.put(f.id(), f);
                paraReparto.add(new Reparto.Fila(f.id(), f.canal(), f.pais(), fechaPedido(f), ac));
            }
            if (!paraReparto.isEmpty()) {
                if (vale == null) vale = taller.valedorDeTodos();
                for (Reparto.Resultado r : Reparto.de(paraReparto, bolsa.stock(), vale, bolsa.trabajos(), bolsa.ocupados())) {
                    if (r.imei() != null) {
                        // 1.8.0: lo que se reserva aqui ya no esta libre para mejorar otra reserva en el paso 4.
                        bolsa.ocupados().add(NsysDAO.claveCruce(r.imei()));
                        if (dao.reservar(r.idFila(), r.imei(), r.porque(), ahora)) reservadas++;
                        continue;
                    }
                    sinStock++;
                    if (porId.get(r.idFila()).sinStockEn() == null) dao.apuntarSinStock(r.idFila(), ahora);
                }
            }
        }

        // 4. 1.8.0: cambiar a un puesto mejor las reservas que siguen valiendo, con lo que sobra del paso 3.
        int mejoradas = mejorar && !mantenidas.isEmpty() ? mejorar(mantenidas, bolsa, vale, ahora) : 0;

        Resumen resumen = new Resumen(reservadas, soltadas, sinStock, mejoradas);
        // Cada 5 minutos: a INFO solo si hizo algo.
        String texto = "Pedidos: reservas de IMEI: {} reservadas, {} soltadas, {} sin stock, {} resueltas al poner el IMEI, {} mejoradas";
        if (reservadas > 0 || soltadas > 0 || resueltas > 0 || mejoradas > 0)
            log.info(texto, reservadas, soltadas, sinStock, resueltas, mejoradas);
        else log.debug(texto, reservadas, soltadas, sinStock, resueltas, mejoradas);
        return resumen;
```

8. Detrás del método `pasada`, añadir:

```java
    /** Una reserva que siguio valiendo en el paso 2, con lo que acepta su pedido (null si el maestro no conoce su SKU). */
    private record Mantenida(FilaPedido fila, Aceptacion aceptacion) {}

    /** 1.8.0, paso 4: las reservas que siguen valiendo, de filas que esperarian telefono ({@link #espera}) y con un puesto mayor que 1
     *  (el de su apunte RESERVADO: {@link FilasDAO#puestosReservados}), cambian al mejor movil libre de un puesto estrictamente menor
     *  ({@link Reparto} con tope), en el orden de siempre. La bolsa es la del paso 3 sin lo que este reservo. Devuelve cuantas cambio. */
    private int mejorar(List<Mantenida> mantenidas, Bolsa bolsa, Function<MovilNsys, LoQueVale.Valor> vale, LocalDateTime ahora) {
        Map<Integer, String> reservadoPorFila = new LinkedHashMap<>();
        for (Mantenida m : mantenidas)
            if (m.aceptacion() != null && espera(m.fila())) reservadoPorFila.put(m.fila().id(), m.fila().imeiReservado());
        if (reservadoPorFila.isEmpty()) return 0;
        Map<Integer, Integer> puestoDe = dao.puestosReservados(reservadoPorFila);
        Map<Integer, FilaPedido> porId = new HashMap<>();
        List<Reparto.Fila> paraMejorar = new ArrayList<>();
        for (Mantenida m : mantenidas) {
            FilaPedido f = m.fila();
            Integer puesto = reservadoPorFila.containsKey(f.id()) ? puestoDe.get(f.id()) : null;
            if (puesto == null || puesto <= 1) continue;
            porId.put(f.id(), f);
            paraMejorar.add(new Reparto.Fila(f.id(), f.canal(), f.pais(), fechaPedido(f), m.aceptacion(), puesto));
        }
        if (paraMejorar.isEmpty()) return 0;
        int mejoradas = 0;
        for (Reparto.Resultado r : Reparto.de(paraMejorar, bolsa.stock(), vale, bolsa.trabajos(), bolsa.ocupados())) {
            if (r.imei() == null) continue;
            FilaPedido f = porId.get(r.idFila());
            bolsa.ocupados().add(NsysDAO.claveCruce(r.imei()));
            String porque = r.porque() + " (antes puesto " + puestoDe.get(f.id()) + ")";
            if (dao.mejorarReserva(f.id(), f.imeiReservado(), r.imei(), porque, ahora)) mejoradas++;
        }
        return mejoradas;
    }

    private static LocalDate fechaPedido(FilaPedido f) {
        return f.fechaCompra() != null ? f.fechaCompra() : f.fecha();
    }

    /** Lo que se reparte en los pasos 3 y 4: se lee una sola vez y solo si algun paso lo necesita. {@link #ocupados} son las claves de
     *  cruce que no se pueden reservar: puestas en una fila, reservadas que siguen valiendo, resueltas en esta pasada y lo que pudo
     *  salir con un pedido ({@link #DIAS_SALIDOS} dias); los pasos 3 y 4 le añaden lo que reservan. */
    private final class Bolsa {
        private final Set<String> puestos;
        private final Set<String> retenidos;
        private final Set<String> resueltos;
        private final LocalDateTime ahora;
        private Set<String> ocupados;
        private List<MovilNsys> stock;
        private Map<String, List<TrabajoAbierto>> trabajos;

        Bolsa(Set<String> puestos, Set<String> retenidos, Set<String> resueltos, LocalDateTime ahora) {
            this.puestos = puestos;
            this.retenidos = retenidos;
            this.resueltos = resueltos;
            this.ahora = ahora;
        }

        Set<String> ocupados() {
            if (ocupados == null) {
                ocupados = new HashSet<>(puestos);
                ocupados.addAll(retenidos);
                ocupados.addAll(resueltos);
                // Lo que pudo salir con la etiqueta o esta en «Pedidos realizados» sin al-bot: fuera de la bolsa unos dias (revision 0.9.48).
                for (String imei : dao.reservasQueSalieron(ahora.minusDays(DIAS_SALIDOS))) ocupados.add(NsysDAO.claveCruce(imei));
            }
            return ocupados;
        }

        List<MovilNsys> stock() {
            if (stock == null) {
                stock = new ArrayList<>();
                for (MovilNsys m : nsysDao.enEmpresa())
                    if (m.imeiSn() != null && m.imeiSn().strip().length() <= FilasDAO.ANCHO_RESERVADO) stock.add(m);
            }
            return stock;
        }

        Map<String, List<TrabajoAbierto>> trabajos() {
            if (trabajos == null) trabajos = nsysDao.trabajosAbiertos();
            return trabajos;
        }
    }
```

> Nota: `Bolsa` es una clase interna **no** estática a propósito: usa `dao` y `nsysDao` de `Reservas`. Si `MovilNsys`, `Function`,
> `LoQueVale` o `Aceptacion` dieran error de import, ya están importados en `Reservas.java`; `Aceptacion` está en el mismo paquete.

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=ReservasTest,ReservaDAOTest,RepartoTest`
Expected: `BUILD SUCCESS`. Los tests antiguos (`new Reservas.Resumen(1, 0, 0)` etc.) siguen pasando gracias al constructor de 3
argumentos; `sinFilasQueEsperanNoSeLeeElStock` sigue en verde porque la bolsa no lee nada si ningún paso la usa.

- [ ] **Step 5: Suite completa** (Bash): `mvn -q test`
Expected: `BUILD SUCCESS`, incluido `OpenApiContractTest` (comprueba que Spring elige el constructor `@Autowired` de 6 argumentos).

- [ ] **Step 6: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva
git add src/main/java/com/reparaciones/servidor/pedidos/Reservas.java src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java
git commit -m "feat(pedidos): 1.8.0, la pasada cambia una reserva a un movil libre de un puesto mejor (las filas sin reserva van primero; interruptor pedidos.reserva.mejorar)"
```

---

### Task 4: Servidor · el bot devuelve lo soltado como `MEJOR_PUESTO`, y `deployment.md`

**Files:**
- Modify: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/main/java/com/reparaciones/servidor/bot/BotDAO.java` (~líneas 50-83)
- Modify: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/docs/deployment.md` (detrás de la línea de `PEDIDOS_RESERVA_AL_BOT`)
- Test: `C:/Users/dev/Documents/wt/servidor-mejorar-reserva/src/test/java/com/reparaciones/servidor/bot/BotDAOTest.java`

**Interfaces:**
- Consumes: `Reservas.MEJOR_PUESTO` (Task 2).

- [ ] **Step 1: Tests que fallan.** En `BotDAOTest`:
  1. En el test que comprueba `SQL_CANDIDATOS` (~línea 61), sustituir `'NO_VENDIBLE', 'SIN_PICAR', 'YA_NO_ESTA', 'EN_PEDIDOS_REALIZADOS'`
     por `'NO_VENDIBLE', 'SIN_PICAR', 'MEJOR_PUESTO', 'YA_NO_ESTA', 'EN_PEDIDOS_REALIZADOS'`, y en su comentario de encima,
     `sin picar;` por `sin picar o, desde la 1.8.0, cambiada a un puesto mejor;`.
  2. Al final de la clase, añadir:

```java
    /** 1.8.0: la pasada cambia la reserva a un movil de un puesto mejor (MEJOR_PUESTO): el de antes no salio y se devuelve. */
    @Test void soltarPorMejorPuestoEsUnaSalidaDeReserva() {
        String mejor = com.reparaciones.servidor.pedidos.Reservas.MEJOR_PUESTO;
        assertTrue(BotDAO.ES_SALIDA.contains(mejor));
        assertTrue(BotDAO.SQL_ULTIMA_SALIDA.contains(mejor));
        assertTrue(BotDAO.SQL_CANDIDATOS.contains(mejor));
        BotDAO.Apunte apunte = new BotDAO.Apunte(11, LocalDateTime.of(2026, 12, 15, 9, 0), "350000000000001", null, "RESERVA_QUITADA", mejor, null);
        assertEquals(new ReglaDevoluciones.Salida(11, apunte.fecha(), "el ERP", ReglaDevoluciones.SALIDA_RESERVA), apunte.salida("350000000000001"));
        // El nuevo reservado (RESERVADO) cuenta como puesto, no como salida.
        BotDAO.Apunte nuevo = new BotDAO.Apunte(11, LocalDateTime.of(2026, 12, 15, 9, 0), null, "350000000000002", "RESERVADO", "Puesto 1 · Caja · Listos · A (antes puesto 3)", null);
        assertNull(nuevo.salida("350000000000002"));
        assertTrue(nuevo.puesto("350000000000002"));
    }
```

> El record `BotDAO.Apunte` va como `(idFila, fecha, imeiAnterior, imeiNuevo, tipo, detalle, usuario)`, igual que en el test de
> `SIN_PICAR`; `puesto(imei)` es true con `tipo = RESERVADO` e `imeiNuevo = imei`.

- [ ] **Step 2: Ver que fallan** (Bash): `cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva && mvn -q test -Dtest=BotDAOTest`
Expected: FAIL en los dos tests (`MEJOR_PUESTO` no está en `ES_SALIDA`).

- [ ] **Step 3: Implementar.** En `BotDAO.java`:
  1. `MOTIVOS_RESERVA_SALIDA`: sustituir `Reservas.NO_VENDIBLE, Reservas.SIN_PICAR);` por `Reservas.NO_VENDIBLE, Reservas.SIN_PICAR, Reservas.MEJOR_PUESTO);`.
     En su Javadoc, al final, añadir: `MEJOR_PUESTO (1.8.0) si: la reserva cambio a un movil de un puesto mejor y el de antes no salio.`
  2. `ES_SALIDA`: sustituir `+ Reservas.SIN_PICAR + "', '" + Reservas.YA_NO_ESTA` por `+ Reservas.SIN_PICAR + "', '" + Reservas.MEJOR_PUESTO + "', '" + Reservas.YA_NO_ESTA`.
  3. Javadoc de `Apunte.salida`: sustituir `(con NO_VENDIBLE, 1.1.0, y SIN_PICAR, 1.5.3)` por `(con NO_VENDIBLE, 1.1.0, SIN_PICAR, 1.5.3, y MEJOR_PUESTO, 1.8.0)`.

- [ ] **Step 4: `deployment.md`.** Detrás del párrafo de `PEDIDOS_RESERVA_AL_BOT`, añadir:

```markdown
- `PEDIDOS_RESERVA_MEJORAR` (ajuste `pedidos.reserva.mejorar`, por defecto `true`; 1.8.0): en cada pasada de reservas, después de reservar las filas que esperan, una reserva que sigue valiendo cambia a un móvil libre de un **puesto mejor** (el puesto con el que se reservó sale del porqué de su apunte `RESERVADO`). El de antes se suelta como `RESERVA_QUITADA — MEJOR_PUESTO` y, si el bot lo había descontado, sale en `GET /api/bot/devoluciones` como `RESERVA_LIBERADA`. Nunca coge el reservado de otra fila ni toca una fila enviada que espera al picado. Sin migración. Vuelta atrás sin desplegar otra versión: `PEDIDOS_RESERVA_MEJORAR=false` en el compose y reiniciar el servidor; las reservas ya cambiadas se quedan como están. La primera pasada tras encenderlo puede cambiar muchas reservas a la vez (y el bot moverá otros tantos móviles): medirlo antes en preprod.
```

- [ ] **Step 5: Ver que pasan** (Bash): `mvn -q test -Dtest=BotDAOTest,ReglaDevolucionesTest`
Expected: `BUILD SUCCESS`.

- [ ] **Step 6: Suite completa** (Bash): `mvn -q test`
Expected: `BUILD SUCCESS`.

- [ ] **Step 7: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/servidor-mejorar-reserva
git add src/main/java/com/reparaciones/servidor/bot/BotDAO.java src/test/java/com/reparaciones/servidor/bot/BotDAOTest.java docs/deployment.md
git commit -m "feat(bot): una reserva cambiada a un puesto mejor (MEJOR_PUESTO) es salida de reserva: el bot devuelve el de antes"
```

---

### Task 5: Web · historial, ayuda, CHANGELOG y número 1.8.0

**Files:**
- Modify: `C:/Users/dev/Documents/wt/web-mejorar-reserva/src/modules/telefonos/pedidos/historial.ts` (~línea 66)
- Modify: `C:/Users/dev/Documents/wt/web-mejorar-reserva/src/modules/telefonos/pedidos/AyudaPedidos.tsx` (~línea 103)
- Modify: `C:/Users/dev/Documents/wt/web-mejorar-reserva/CHANGELOG.md`, `C:/Users/dev/Documents/wt/web-mejorar-reserva/package.json`
- Test: `C:/Users/dev/Documents/wt/web-mejorar-reserva/src/modules/telefonos/pedidos/historial.test.ts`, `C:/Users/dev/Documents/wt/web-mejorar-reserva/src/modules/telefonos/pedidos/PedidosAyuda.test.tsx`

- [ ] **Step 1: Tests que fallan.**
  1. En `historial.test.ts`, en el test `'RESERVA_QUITADA: según el motivo'`, detrás de la línea de `q('SIN_PICAR')`, añadir:

```ts
    expect(q('MEJOR_PUESTO')).toMatchObject({ etiqueta: 'Reserva quitada', tono: 'aviso', texto: `${A}: entró un móvil de un puesto mejor; vuelve a stock` })
```

  2. En `PedidosAyuda.test.tsx`, en el test `'explica qué es una reserva y cómo confirmarla'`, detrás de la línea de `/pica ese IMEI/`, añadir:

```ts
    expect(within(ayuda).getByText(/encaja mejor \(un puesto mejor\), la reserva cambia sola/)).toBeInTheDocument()
```

- [ ] **Step 2: Ver que fallan** (PowerShell): `Set-Location "C:\Users\dev\Documents\wt\web-mejorar-reserva"; npx vitest run src/modules/telefonos/pedidos/historial.test.ts src/modules/telefonos/pedidos/PedidosAyuda.test.tsx`
Expected: 2 fallos (el texto de `MEJOR_PUESTO` sale como «ya no está disponible»; la frase de la ayuda no existe).

- [ ] **Step 3: Implementar.**
  1. `historial.ts`: detrás de `case 'SIN_PICAR': …`, añadir:

```ts
        case 'MEJOR_PUESTO': return quitada(`${imei}: entró un móvil de un puesto mejor; vuelve a stock`)
```

  2. `AyudaPedidos.tsx`, en la `Linea` de «IMEI tenue: reservado», sustituir `Se quita sola si el pedido se cancela, el teléfono ya no está disponible o su grado pasa a F, FD o RMA.`
     por `Se quita sola si el pedido se cancela, el teléfono ya no está disponible o su grado pasa a F, FD o RMA. Si entra un móvil que encaja mejor (un puesto mejor), la reserva cambia sola al nuevo y el de antes vuelve a stock; las filas sin reserva van primero.`
  3. `package.json`: `"version": "1.6.0"` → `"version": "1.8.0"`. (Si al mergear `main` ya trae la 1.7.0, se queda la 1.8.0.)
  4. `CHANGELOG.md`: detrás de la línea `El formato sigue [Keep a Changelog]…` y su línea en blanco, añadir:

```markdown
## [1.8.0] - 2026-12-15 — Pedidos: una reserva cambia sola a un móvil que encaja mejor

- Si un pedido se reservó con un móvil que encaja peor (por ejemplo, un C de otro color) y después queda libre uno de un **puesto
  mejor** (por ejemplo, el SKU exacto), la reserva cambia sola al nuevo en la pasada siguiente (cada 5 minutos). El de antes vuelve
  a stock: si el bot lo había descontado, lo devuelve a su caja.
- Solo cuenta el puesto, no la caja ni el grado dentro del mismo puesto. Las filas sin reserva van primero: una mejora solo coge lo
  que sobra, y nunca el móvil reservado en otra fila.
- El historial de la fila lo cuenta: «Reserva quitada: entró un móvil de un puesto mejor; vuelve a stock» y la reserva nueva con su
  puesto («Puesto 1 · … (antes puesto 3)»).
- Si logística coge el de antes y lo pica, manda el picado, como siempre.

```

- [ ] **Step 4: Ver que pasan** (PowerShell): `npx vitest run src/modules/telefonos/pedidos`
Expected: todo en verde salvo, si sale, el fallo ya conocido de `PedidosFiltros` (el mismo número que en la línea base).

- [ ] **Step 5: Tipos y lint** (PowerShell): `npm run typecheck; npm run lint`
Expected: sin errores.

- [ ] **Step 6: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/web-mejorar-reserva
git add src/modules/telefonos/pedidos/historial.ts src/modules/telefonos/pedidos/historial.test.ts src/modules/telefonos/pedidos/AyudaPedidos.tsx src/modules/telefonos/pedidos/PedidosAyuda.test.tsx package.json CHANGELOG.md
git commit -m "feat(pedidos): 1.8.0, el historial y la ayuda cuentan que una reserva cambia sola a un puesto mejor"
```

---

### Task 6: Raíz · doc del módulo Pedidos

**Files:**
- Modify: `C:/Users/dev/Documents/wt/docs-mejorar-reserva/docs/modulos/pedidos.md`: §2.4 (~líneas 97-110), tabla de versiones de §2.4 (~línea 279), §5 «Qué pide devolver el ERP» (~línea 471), §7 (tabla de ajustes, ~línea 520) y §9 (~línea 562).

- [ ] **Step 1: §2.4, la entradilla.** Sustituir `Al final de cada lectura de ShippyPro (cada 5 minutos), en tres pasos:` por `Al final de cada lectura de ShippyPro (cada 5 minutos), en cuatro pasos:`.

- [ ] **Step 2: §2.4, paso 4.** Detrás del punto 3 (el que acaba en `el móvil solo vale si es exactamente el SKU del pedido.`), añadir:

```markdown
4. **Mejora** (desde la 1.8.0) las reservas que siguen valiendo: si sobra un móvil libre de un **puesto mejor** que el de la
   reserva, la reserva cambia a él. El de antes se suelta como `MEJOR_PUESTO` («entró un móvil de un puesto mejor; vuelve a
   stock») y el bot lo devuelve. Solo cuenta el puesto, nunca la caja ni el grado dentro del mismo puesto. Va después del paso 3:
   las filas sin reserva cogen primero. Nunca coge el reservado de otra fila, ni toca una fila enviada que espera al picado.
```

- [ ] **Step 3: §2.4, párrafo y diagrama.** Detrás del diagrama `stateDiagram-v2` de la 1.5.3 (el que acaba en `SinPicar --> [*]` y su cierre de bloque), añadir:

````markdown

**Una reserva cambia sola a un puesto mejor (desde la 1.8.0).** Antes de la 1.8.0 una reserva no se movía mientras valiera: si un
pedido se reservaba con un C de otro color (puesto 3 de la web) porque no había otra cosa, y después entraba el SKU exacto
(puesto 1), el pedido se quedaba con el C. Desde la 1.8.0, la pasada lo cambia.

- **El puesto de la reserva** es el del porqué de su apunte `RESERVADO` («Puesto 3 · …»). No se recalcula con NSYS: con el bot
  descontando los reservados, el móvil está en «Pedidos realizados» y ya no se sabe si venía sin caja o de Devolución (que cuentan
  como N/A y bajan de puesto). Sin ese apunte, la reserva no se mejora.
- **Orden:** como en el paso 3 (canal y fecha del pedido). Un móvil solo mejora a una fila; si no la mejora, queda libre para la
  siguiente.
- **Logística coge el de antes:** si lo pica, manda el picado (1.5.2): la reserva nueva queda sustituida y el bot devuelve el nuevo.
- **Interruptor:** `PEDIDOS_RESERVA_MEJORAR` (§7). Apagado, la pasada es la de antes.

```mermaid
sequenceDiagram
    participant P as Pasada (cada 5 min)
    participant F as Fila con reserva (puesto 3)
    participant B as Bot de NSYS
    P->>P: paso 3: las filas sin reserva cogen primero
    P->>F: paso 4: sobra un móvil de puesto 1
    P->>F: RESERVA_QUITADA — MEJOR_PUESTO (el de antes)
    P->>F: RESERVADO «Puesto 1 · … (antes puesto 3)»
    B->>B: devuelve el de antes a su caja (RESERVA_LIBERADA)
    B->>B: descuenta el nuevo
```
````

- [ ] **Step 4: Tabla de versiones de §2.4.** Detrás de la fila `| 1.5.3 | … |`, añadir:

```markdown
| 1.8.0 | Una reserva que sigue valiendo cambia sola a un móvil libre de un puesto mejor (después de las filas sin reserva). El de antes se suelta como `MEJOR_PUESTO` y el bot lo devuelve. Interruptor `PEDIDOS_RESERVA_MEJORAR` |
```

- [ ] **Step 5: §5.** En «Qué pide devolver el ERP», sustituir `no vendible o, desde la 1.5.3, sin picar en 2 días laborables— o sustituida)` por `no vendible, desde la 1.5.3 sin picar en 2 días laborables o, desde la 1.8.0, cambiada a un puesto mejor— o sustituida)`.

- [ ] **Step 6: §7.** En la tabla de ajustes, detrás de la fila de `PEDIDOS_RESERVA_AL_BOT`, añadir:

```markdown
| `PEDIDOS_RESERVA_MEJORAR` | `false`: la pasada deja de cambiar reservas a un puesto mejor (§2.4, paso 4). Por defecto encendido (1.8.0) |
```

- [ ] **Step 7: §9.** Sustituir `` `2026-12-14-reserva-enviada-sin-imei-design` (1.5.3) y, para después, `` por `` `2026-12-14-reserva-enviada-sin-imei-design` (1.5.3), `2026-12-15-mejorar-reserva-design` (1.8.0) y, para después, ``.

- [ ] **Step 8: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/docs-mejorar-reserva
git add docs/modulos/pedidos.md
git commit -m "docs(pedidos): 1.8.0 en el doc del modulo (una reserva cambia sola a un puesto mejor, MEJOR_PUESTO, Mermaid)"
```

---

### Task 7: Guion de preproducción `Apuntes/preprod/v180-preprod.md`

Se escribe cuando el código esté revisado (Task 9, paso 1) y antes de pedir el turno de preprod. Va en
`C:/Users/dev/Documents/Apuntes/preprod/` (privado, no es un repo).

**Files:**
- Create: `C:/Users/dev/Documents/Apuntes/preprod/v180-preprod.md`

- [ ] **Step 1: Escribirlo** con el formato de `preprod/v153-preprod.md` (bloques para pegar por `ssh preprod`). Cada bloque empieza
  comprobando que **no** es producción (`if [ ! -x /usr/local/sbin/backup-erp.sh ]`) y con `hostname`. Builds en primer plano y
  avisando de que tardan 1-4 minutos sin salida. Nada de `docker exec -i` sin heredoc. Bloques:
  - **PP0 — antes de desplegar (solo lectura):** cuántas reservas vivas hay por puesto, sobre la copia de producción:

```sql
SELECT SUBSTRING_INDEX(c.DETALLE, ' · ', 1) AS puesto, COUNT(*) AS reservas
FROM Pedido_fila f
JOIN Pedido_fila_cambio c ON c.ID_FILA = f.ID_FILA AND c.TIPO = 'RESERVADO' AND c.IMEI_NUEVO = f.IMEI_RESERVADO
WHERE f.IMEI_RESERVADO IS NOT NULL AND f.CERRADA_EN IS NULL AND f.MARCA IS NULL AND (f.IMEI IS NULL OR f.IMEI = '')
  AND NOT EXISTS (SELECT 1 FROM Pedido_fila_cambio c2 WHERE c2.ID_FILA = c.ID_FILA AND c2.TIPO = 'RESERVADO' AND c2.ID_CAMBIO > c.ID_CAMBIO)
GROUP BY puesto ORDER BY puesto;
```

    Es el techo de lo que puede cambiar la primera pasada (solo cambian las que tengan un móvil mejor libre).
  - **PP1 — desplegar:** ramas `dev_mejorar_reserva` de servidor y web. Antes, comprobar en qué rama está cada clon y no tocar la
    de otra sesión. Build y `Started App`. **Sin** `PEDIDOS_RESERVA_MEJORAR` en el compose (vale el `true` por defecto).
  - **PP2 — la primera pasada:** esperar a la primera pasada (≤ 5 min) y contar:

```sql
SELECT COUNT(*) AS mejoradas FROM Pedido_fila_cambio WHERE TIPO = 'RESERVA_QUITADA' AND DETALLE = 'MEJOR_PUESTO';
SELECT q.ID_FILA, q.FECHA, q.IMEI_ANTERIOR AS antes, n.IMEI_NUEVO AS ahora, n.DETALLE
FROM Pedido_fila_cambio q
JOIN Pedido_fila_cambio n ON n.ID_FILA = q.ID_FILA AND n.FECHA = q.FECHA AND n.TIPO = 'RESERVADO'
WHERE q.TIPO = 'RESERVA_QUITADA' AND q.DETALLE = 'MEJOR_PUESTO' ORDER BY q.FECHA DESC LIMIT 30;
```

    Y en el log: `docker logs <servidor> --since 10m | grep "mejoradas"`.
  - **PP3 — mirar 3-5 casos a mano** en la web de preprod (historial de la fila y Stock de teléfonos): el puesto de antes y el de
    ahora, el de antes de verdad peor, el nuevo del mismo modelo y capacidad, y que no estaba reservado en otra fila. Con la clave
    del bot de preprod, `GET /api/bot/devoluciones`: los de antes que el bot había descontado (`DESCONTADO OK`) salen como
    `RESERVA_LIBERADA` con su caja; ningún nuevo sale.
  - **PP4 — segunda pasada:** que no vuelva a cambiar las mismas filas (ni vaivén): el recuento de PP2 solo sube si ha entrado
    stock nuevo.
  - **PP5 — interruptor:** `PEDIDOS_RESERVA_MEJORAR=false` en el compose de preprod, reiniciar, y ver que en la pasada siguiente no
    hay ningún `MEJOR_PUESTO` nuevo. Quitar la línea y reiniciar otra vez.
  - **PP6 — turno:** dejar preprod en la rama y marcar «Libre» en `Apuntes/versiones.md`, con el número de PP2 apuntado (sirve para
    elegir la hora de producción).

- [ ] **Step 2:** Enseñárselo a Imad antes de usarlo.

---

### Task 8: Guion de producción `Apuntes/prod-v180.md`

Se escribe tras el OK de preprod. Va en `C:/Users/dev/Documents/Apuntes/` (privado).

**Files:**
- Create: `C:/Users/dev/Documents/Apuntes/prod-v180.md`

- [ ] **Step 1: Escribirlo** con el formato de `prod-v153.md`: cabecera con los commits de `main`, lo que cambia para la gente y la
  vuelta atrás. **Hora:** con el número de PP2. Si son pocas (≲ 20), en horario: es aditivo, el corte son segundos y la vuelta atrás
  es simple. Si son muchas, fuera del picado, para que logística no vea cambiar muchas reservas a la vez. Cada bloque va dentro de
  `if [ -x /usr/local/sbin/backup-erp.sh ]; then … else echo "ESTO NO PARECE PRODUCCIÓN: no se ha hecho nada"; fi`, con `hostname`. Bloques:
  - **P0 — antes (solo lectura):** el recuento por puesto de PP0, para comparar.
  - **P1 — copia y despliegue:** `backup-erp.sh`, `pull --ff-only` de servidor y web con las guardas de rama y árbol limpio,
    build en primer plano (avisar: 1-4 minutos sin salida).
  - **P2 — primera pasada:** los SELECT de PP2 y el log.
  - **P3 — el bot (≤ 30 min después):** `Bot_movimiento` con `DEVUELTO OK` para los de antes que estaban descontados, y que han salido
    de «Pedidos realizados» en `Nsys_movil`.
  - **Vuelta atrás rápida:** `PEDIDOS_RESERVA_MEJORAR=false` en el compose y reiniciar el servidor (las ya cambiadas se quedan).
    **Completa:** `reset --hard` a los commits de la línea «ANTES» y build.

- [ ] **Step 2:** Enseñárselo a Imad antes de usarlo.

---

### Task 9: Cierre (con Imad, sin hacerlo solo)

- [ ] **Step 1:** Revisión del diff de servidor y web (`superpowers:requesting-code-review`). Puntos a mirar a propósito: que
  `MEJOR_PUESTO` esté en `ES_SALIDA` y en `MOTIVOS_RESERVA_SALIDA` y **no** en `SQL_RESERVAS_QUE_SALIERON`; que el paso 4 no lea el
  stock cuando nada puede mejorar; que el orden de las llamadas del paso 3 no haya cambiado nada visible.
- [ ] **Step 2:** Preguntar a Imad antes de mergear con `--no-ff` a `main` en servidor, web y raíz, de los tags `v1.8.0`, del push y
  de los gitlinks de la raíz. Antes de mergear: `git fetch` y mirar `Apuntes/versiones.md` por si otra sesión ha cogido el número
  o la 1.7.0 ya está en `main` (conflicto solo en `package.json` y `CHANGELOG.md`: se quedan las dos entradas y la 1.8.0).
- [ ] **Step 3:** Preprod con el guion de la Task 7, pidiendo turno en `Apuntes/versiones.md`.
- [ ] **Step 4:** Producción con el guion de la Task 8, con el número 1.8.0 visible en la web. Actualizar `Apuntes/versiones.md` y
  la memoria `project_v180_mejorar_reserva`.
