# Soltar la reserva al picar el IMEI en otra fila (1.5.2) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que al poner a mano en la fila B un IMEI reservado en otra fila A, la reserva de A se suelte en ese momento (`RESERVA_QUITADA — PUESTO_EN_OTRA`, con el usuario), sin esperar a la pasada de 5 minutos.

**Architecture:** Servidor Spring (`gestion-reparaciones-servidor`) y web React/TS (`gestion-reparaciones-web`), repos anidados en el repo raíz. Un método nuevo del DAO, `FilasDAO.soltarReservasPorPuesto`, en su propia transacción READ COMMITTED, que reutiliza el soltar de la pasada (sacado a un método privado con usuario). `FilasController.ponerImei` lo llama tras un guardado `PUESTO`; si falla, se registra y la respuesta sale igual (la pasada lo arregla). La web no cambia de comportamiento: tras guardar ya recarga la lista de filas. Solo sube su número a 1.5.2.

**Tech Stack:** Java 17 + Maven (Bash), Spring Boot 3.3, JUnit 5 + Mockito; npm (PowerShell).

**Spec:** [docs/superpowers/specs/2026-12-10-soltar-reserva-al-picar-design.md](../specs/2026-12-10-soltar-reserva-al-picar-design.md)

## Global Constraints

- Se sueltan solo las filas A con `IMEI_RESERVADO` = X, `ID_FILA` ≠ B, vivas (`CERRADA_EN` nula), sin marca y sin IMEI; y solo si B está viva, no cancelada (`MARCA` ≠ `CANCELADO`) y tiene X. Con el bloqueo puesto se vuelve a comprobar (reserva = X por `NsysDAO.claveCruce`, viva, sin marca, sin IMEI).
- Apunte: `TIPO = RESERVA_QUITADA`, `IMEI_ANTERIOR` = el reservado, `IMEI_NUEVO` nulo, `DETALLE = Reservas.PUESTO_EN_OTRA` (texto exacto `PUESTO_EN_OTRA`), `ID_USU` = quien picó.
- Transacción aparte, después del guardado de B; un fallo se registra (`log.warn`) y no cambia la respuesta.
- A no recibe otro móvil al momento: lo hace la pasada siguiente. Las otras vías de IMEI (Simulador, libro de Amazon, histórico, traspaso) no cambian.
- Versión **1.5.2** (reservada en `C:/Users/dev/Documents/Apuntes/versiones.md`). La web sube `package.json` a `1.5.2`.
- Ramas: `dev_reserva_al_picar` en servidor y web, en worktrees nuevos desde `main`: `C:/Users/dev/Documents/wt/servidor-reserva-al-picar` y `C:/Users/dev/Documents/wt/web-reserva-al-picar`. Raíz: worktree ya creado `C:/Users/dev/Documents/wt/docs-reserva-al-picar` (rama `docs_reserva_al_picar`). **No tocar** el checkout principal `C:/Users/dev/Documents/ProgramaReparaciones` ni las ramas de otras sesiones.
- Commits **sin** `Co-Authored-By`. `git add` con rutas concretas. Nada de merge, push, tags ni preprod sin confirmación de Imad.
- Maven desde **Bash**. npm desde **PowerShell con `C:` mayúscula** (`Set-Location "C:\Users\dev\Documents\wt\web-reserva-al-picar"`).
- Datos de tests inventados (repos públicos).

---

### Task 0: Worktrees y línea base

- [ ] **Step 1: Crear los worktrees** (Bash):

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q && git worktree add -b dev_reserva_al_picar ../../wt/servidor-reserva-al-picar origin/main
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q && git worktree add -b dev_reserva_al_picar ../../wt/web-reserva-al-picar origin/main
```

Expected: `Preparing worktree (new branch 'dev_reserva_al_picar')` dos veces.

- [ ] **Step 2: Línea base del servidor** (Bash): `cd /c/Users/dev/Documents/wt/servidor-reserva-al-picar && mvn -q test`
Expected: `BUILD SUCCESS` (sin fallos). Si algo falla, parar y avisar.

---

### Task 1: Servidor · `FilasDAO.soltarReservasPorPuesto`

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java` (constantes junto a `SQL_CAMBIO_RESERVA`, ~línea 193; `soltarReserva`, ~líneas 862-875)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ReservaDAOTest.java`

**Interfaces:**
- Produces: `public int FilasDAO.soltarReservasPorPuesto(int idFilaPuesta, String imei, Integer idUsu, LocalDateTime ahora)` — `@Transactional(isolation = Isolation.READ_COMMITTED)`; devuelve cuántas reservas soltó; IMEI nulo o en blanco → 0 sin consultar. Constante `static final String FilasDAO.SQL_RESERVADAS_POR_PUESTO`.
- `soltarReserva(int, String, String, LocalDateTime)` no cambia por fuera.

- [ ] **Step 1: Tests que fallan.** En `ReservaDAOTest`, detrás del último test de `soltarReserva` (`soltarReservaComparaElReservadoPorClaveDeCruce`), añadir:

```java
    // ---------------------------------------------------------------- soltarReservasPorPuesto (1.5.2)

    private static final String RESERVADAS_POR_PUESTO = "SELECT ID_FILA FROM Pedido_fila WHERE IMEI_RESERVADO = ? AND ID_FILA <> ?"
            + " AND CERRADA_EN IS NULL AND MARCA IS NULL AND (IMEI IS NULL OR IMEI = '')"
            + " AND EXISTS (SELECT 1 FROM Pedido_fila b WHERE b.ID_FILA = ? AND b.IMEI = ? AND b.CERRADA_EN IS NULL"
            + " AND (b.MARCA IS NULL OR b.MARCA <> 'CANCELADO')) ORDER BY ID_FILA";

    /** La consulta, con IMEI_1 puesto a mano en la fila 9, da estas filas con la reserva. */
    private void reservadoEn(Integer... ids) {
        when(jdbc.queryForList(RESERVADAS_POR_PUESTO, Integer.class, IMEI_1, 9, 9, IMEI_1)).thenReturn(List.of(ids));
    }

    @Test void soltarPorPuestoSueltaLaReservaDeLaOtraFilaComoPuestoEnOtraConElUsuario() {
        reservadoEn(5);
        bloqueada("SHIPPYPRO", null, null, null, IMEI_1, null);
        assertEquals(1, dao.soltarReservasPorPuesto(9, IMEI_1, 7, AHORA));
        var orden = inOrder(jdbc);
        orden.verify(jdbc).query(eq(BLOQUEO), any(RowMapper.class), eq(5));
        orden.verify(jdbc).update(QUITAR, 5);
        orden.verify(jdbc).update(APUNTE, 5, 7, T, IMEI_1, null, CambioImei.RESERVA_QUITADA, "PUESTO_EN_OTRA");
    }

    @Test void soltarPorPuestoTambienSueltaUnaFilaDelSimuladorYRecortaElImei() {
        reservadoEn(5);
        bloqueada("SIMULADOR", "", null, null, IMEI_1, null);
        assertEquals(1, dao.soltarReservasPorPuesto(9, " " + IMEI_1 + " ", 7, AHORA));
        verify(jdbc).update(QUITAR, 5);
    }

    @Test void soltarPorPuestoNoTocaUnaFilaQueConElBloqueoYaNoCumple() {
        reservadoEn(5);
        bloqueada("SHIPPYPRO", IMEI_2, null, null, IMEI_1, null);           // ya tiene IMEI
        assertEquals(0, dao.soltarReservasPorPuesto(9, IMEI_1, 7, AHORA));
        bloqueada("SHIPPYPRO", null, null, null, IMEI_2, null);             // su reserva ya es otra
        assertEquals(0, dao.soltarReservasPorPuesto(9, IMEI_1, 7, AHORA));
        bloqueada("SHIPPYPRO", null, null, AHORA, IMEI_1, null);            // cerrada: la suelta la pasada con su motivo
        assertEquals(0, dao.soltarReservasPorPuesto(9, IMEI_1, 7, AHORA));
        bloqueada("SHIPPYPRO", null, "EN_REVISION", null, IMEI_1, null);    // con marca: igual
        assertEquals(0, dao.soltarReservasPorPuesto(9, IMEI_1, 7, AHORA));
        noEscribe();
    }

    @Test void soltarPorPuestoSinOtrasFilasOSinImeiNoEscribe() {
        reservadoEn();
        assertEquals(0, dao.soltarReservasPorPuesto(9, IMEI_1, 7, AHORA));
        assertEquals(0, dao.soltarReservasPorPuesto(9, "  ", 7, AHORA));
        assertEquals(0, dao.soltarReservasPorPuesto(9, null, 7, AHORA));
        noEscribe();
    }

    @Test void soltarPorPuestoVaEnReadCommitted() throws Exception {
        var m = FilasDAO.class.getMethod("soltarReservasPorPuesto", int.class, String.class, Integer.class, LocalDateTime.class);
        var t = m.getAnnotation(org.springframework.transaction.annotation.Transactional.class);
        assertNotNull(t);
        assertEquals(org.springframework.transaction.annotation.Isolation.READ_COMMITTED, t.isolation());
    }
```

- [ ] **Step 2: Ver que fallan** (Bash): `cd /c/Users/dev/Documents/wt/servidor-reserva-al-picar && mvn -q test -Dtest=ReservaDAOTest`
Expected: error de compilación `cannot find symbol ... soltarReservasPorPuesto`.

- [ ] **Step 3: Implementar.** En `FilasDAO`, debajo de `SQL_CAMBIO_RESERVA` (la constante de dos líneas que acaba en `" VALUES (?, ?, ?, ?, ?, ?, ?)";`), añadir:

```java
    /** 1.5.2: las otras filas que tienen reservado el IMEI que una persona acaba de poner a mano en la fila {@code ?}: vivas, sin
     *  marca y sin IMEI. Solo si esa fila sigue viva, sin cancelar y con ese IMEI (en una cancelada, el movil no sale en ese pedido). */
    static final String SQL_RESERVADAS_POR_PUESTO = "SELECT ID_FILA FROM Pedido_fila WHERE IMEI_RESERVADO = ? AND ID_FILA <> ?"
            + " AND CERRADA_EN IS NULL AND MARCA IS NULL AND (IMEI IS NULL OR IMEI = '')"
            + " AND EXISTS (SELECT 1 FROM Pedido_fila b WHERE b.ID_FILA = ? AND b.IMEI = ? AND b.CERRADA_EN IS NULL"
            + " AND (b.MARCA IS NULL OR b.MARCA <> 'CANCELADO')) ORDER BY ID_FILA";
```

Sustituir el cuerpo de `soltarReserva` (deja igual su javadoc y su anotación) y añadir detrás el método nuevo y el privado:

```java
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void soltarReserva(int idFila, String imeiEsperado, String motivo, LocalDateTime ahora) {
        Optional<BloqueadaReserva> f = bloquearParaReserva(idFila);
        if (f.isPresent()) soltar(idFila, f.get(), imeiEsperado, motivo, null, ahora);
    }

    /** 1.5.2: una persona acaba de poner a mano {@code imei} en la fila {@code idFilaPuesta}: suelta ya la reserva de ese IMEI en
     *  las otras filas (las de {@link #SQL_RESERVADAS_POR_PUESTO}) como {@link Reservas#PUESTO_EN_OTRA}, con su usuario, sin esperar a
     *  la pasada. Cada fila se bloquea y se vuelve a mirar: si ya no esta viva, tiene marca, tiene IMEI o su reserva es otra, no se
     *  toca (las cerradas y las marcadas las suelta la pasada con su motivo). Devuelve cuantas solto; IMEI nulo o en blanco: 0. */
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public int soltarReservasPorPuesto(int idFilaPuesta, String imei, Integer idUsu, LocalDateTime ahora) {
        String limpio = imei == null ? "" : imei.strip();
        if (limpio.isEmpty()) return 0;
        int soltadas = 0;
        for (Integer id : jdbc.queryForList(SQL_RESERVADAS_POR_PUESTO, Integer.class, limpio, idFilaPuesta, idFilaPuesta, limpio)) {
            Optional<BloqueadaReserva> f = bloquearParaReserva(id);
            if (f.isEmpty() || f.get().cerradaEn() != null || f.get().marca() != null) continue;
            if (soltar(id, f.get(), limpio, Reservas.PUESTO_EN_OTRA, idUsu, ahora)) soltadas++;
        }
        return soltadas;
    }

    /** Sin bloqueo propio (lo pone quien llama): si la fila tiene reservado {@code imeiEsperado} (por {@link NsysDAO#claveCruce}) y no
     *  tiene IMEI, borra la reserva y apunta RESERVA_QUITADA con {@code motivo} y {@code idUsu} (nulo: la pasada). true si la solto. */
    private boolean soltar(int idFila, BloqueadaReserva f, String imeiEsperado, String motivo, Integer idUsu, LocalDateTime ahora) {
        if (f.reservado() == null || !f.sinImei()) return false;
        if (!NsysDAO.claveCruce(f.reservado()).equals(NsysDAO.claveCruce(imeiEsperado))) return false;
        jdbc.update(SQL_QUITAR_RESERVA, idFila);
        jdbc.update(SQL_CAMBIO_RESERVA, idFila, idUsu, Timestamp.valueOf(ahora), f.reservado(), null, CambioImei.RESERVA_QUITADA,
                motivo);
        return true;
    }
```

(`Optional`, `Timestamp`, `NsysDAO`, `CambioImei` y `Reservas` ya se usan en `FilasDAO`, que está en el mismo paquete que `Reservas`: no hacen falta imports nuevos.)

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=ReservaDAOTest`
Expected: `BUILD SUCCESS`; también los tests de `soltarReserva` que ya había (el apunte sin usuario sigue con `null`).

- [ ] **Step 5: Commit**

```bash
cd /c/Users/dev/Documents/wt/servidor-reserva-al-picar
git add src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java src/test/java/com/reparaciones/servidor/pedidos/ReservaDAOTest.java
git commit -m "feat(pedidos): soltarReservasPorPuesto suelta la reserva de un IMEI puesto a mano en otra fila (PUESTO_EN_OTRA, con usuario)"
```

---

### Task 2: Servidor · `FilasController.ponerImei` suelta al momento

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilasController.java` (imports, campo `log`, `ponerImei` ~líneas 123-137, método privado nuevo)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/FilasControllerTest.java`

**Interfaces:**
- Consumes: `FilasDAO.soltarReservasPorPuesto(int idFilaPuesta, String imei, Integer idUsu, LocalDateTime ahora)` (Task 1).

- [ ] **Step 1: Tests que fallan.** En `FilasControllerTest`, detrás de `reintentoConLaMismaClaveYElMismoImeiAnteriorNoVuelveAEscribir`, añadir:

```java
    // 1.5.2: la persona manda; la reserva de ese IMEI en otra fila se suelta al momento.

    @Test void ponerUnImeiSueltaAlMomentoSuReservaEnOtrasFilasConElUsuarioYDevuelveLaFila() {
        when(dao.porId(5)).thenReturn(Optional.of(fila("SHIPPYPRO", null)));
        when(dao.ponerImei(5, IMEI, null, 7, AHORA)).thenReturn(FilasDAO.Resultado.PUESTO);
        FilaVista v = vistaDe(IMEI);
        when(vista.fila(5)).thenReturn(Optional.of(v));
        assertSame(v, controller.ponerImei(5, new PeticionImei(IMEI, null), super_, null));
        var orden = inOrder(dao, vista);
        orden.verify(dao).ponerImei(5, IMEI, null, 7, AHORA);
        orden.verify(dao).soltarReservasPorPuesto(5, IMEI, 7, AHORA);
        orden.verify(vista).fila(5);
    }

    @Test void quitarElImeiNoSueltaReservas() {
        when(dao.porId(5)).thenReturn(Optional.of(fila("SHIPPYPRO", null)));
        when(dao.ponerImei(5, null, null, 7, AHORA)).thenReturn(FilasDAO.Resultado.PUESTO);
        when(vista.fila(5)).thenReturn(Optional.of(vistaDe(null)));
        controller.ponerImei(5, new PeticionImei("  ", null), super_, null);
        verify(dao, never()).soltarReservasPorPuesto(anyInt(), any(), any(), any());
    }

    @Test void sinGuardarElImeiNoSeSueltanReservas() {
        when(dao.porId(5)).thenReturn(Optional.of(fila("SHIPPYPRO", null)));
        when(dao.ponerImei(5, IMEI, "", 7, AHORA)).thenReturn(FilasDAO.Resultado.CAMBIADA);
        assertEquals(409, estado(() -> controller.ponerImei(5, new PeticionImei(IMEI, ""), super_, null)));
        when(dao.ponerImei(5, IMEI, null, 7, AHORA)).thenThrow(
                new ImeiDuplicadoException("0099-1110004-0000004", LocalDate.of(2026, 11, 17), Canal.AMAZON, false));
        assertEquals(409, estado(() -> controller.ponerImei(5, new PeticionImei(IMEI, null), super_, null)));
        verify(dao, never()).soltarReservasPorPuesto(anyInt(), any(), any(), any());
    }

    @Test void siSoltarLaReservaFallaElImeiQuedaPuestoYSeDevuelveLaFila() {
        when(dao.porId(5)).thenReturn(Optional.of(fila("SHIPPYPRO", null)));
        when(dao.ponerImei(5, IMEI, null, 7, AHORA)).thenReturn(FilasDAO.Resultado.PUESTO);
        when(dao.soltarReservasPorPuesto(5, IMEI, 7, AHORA)).thenThrow(new org.springframework.dao.CannotAcquireLockException("bloqueo"));
        FilaVista v = vistaDe(IMEI);
        when(vista.fila(5)).thenReturn(Optional.of(v));
        assertSame(v, controller.ponerImei(5, new PeticionImei(IMEI, null), super_, null));
    }
```

(`inOrder`, `assertSame`, `never`, `anyInt`, `any` llegan por los `import static` de Mockito y JUnit que ya tiene el fichero; si `inOrder` o `assertSame` no estuvieran, añadir `import static org.mockito.Mockito.inOrder;` y `import static org.junit.jupiter.api.Assertions.assertSame;`.)

- [ ] **Step 2: Ver que fallan** (Bash): `mvn -q test -Dtest=FilasControllerTest`
Expected: FAIL solo en `ponerUnImeiSueltaAlMomento…` (`Wanted but not invoked: dao.soltarReservasPorPuesto(5, …)`). Los otros tres pasan ya (hoy no se llama nunca a soltar); quedan como guarda para después del cambio.

- [ ] **Step 3: Implementar.** En `FilasController`:

Imports (junto a los demás):

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
```

Campo, primera línea dentro de la clase (antes de `MIN_BUSCAR`):

```java
    private static final Logger log = LoggerFactory.getLogger(FilasController.class);
```

En `ponerImei`, cambiar

```java
            return vistaFilas.fila(id).orElseThrow(() -> noExiste(id));
        });
    }
```

(el de `ponerImei`, justo tras el bloque `if (r != FilasDAO.Resultado.PUESTO) { … }`) por

```java
            if (imei != null) soltarReservasPorPuesto(id, imei, principal.getIdUsu());
            return vistaFilas.fila(id).orElseThrow(() -> noExiste(id));
        });
    }

    /** 1.5.2: la persona manda. El IMEI que acaba de poner deja de estar reservado en otras filas al momento, en una transaccion
     *  aparte; si falla, el IMEI ya esta guardado y la pasada de reservas lo suelta como hasta ahora. */
    private void soltarReservasPorPuesto(int id, String imei, Integer idUsu) {
        try {
            int n = dao.soltarReservasPorPuesto(id, imei, idUsu, LocalDateTime.now(clock));
            if (n > 0) log.info("Pedidos: IMEI {} puesto a mano en la fila {}: {} reserva(s) soltada(s) en otras filas", imei, id, n);
        } catch (RuntimeException e) {
            log.warn("Pedidos: no se pudo soltar al momento la reserva del IMEI {} puesto en la fila {}; la suelta la pasada", imei, id, e);
        }
    }
```

(Si `principal.getIdUsu()` devuelve `int`, el autoboxing a `Integer` es directo.)

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=FilasControllerTest,ReservaDAOTest`
Expected: `BUILD SUCCESS`.

- [ ] **Step 5: Suite completa** (Bash): `mvn -q test`
Expected: `BUILD SUCCESS` (incluye `OpenApiContractTest`, que arranca el contexto: el endpoint no cambia de contrato).

- [ ] **Step 6: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/FilasController.java src/test/java/com/reparaciones/servidor/pedidos/FilasControllerTest.java
git commit -m "feat(pedidos): al poner a mano un IMEI se suelta al momento su reserva en otras filas (1.5.2)"
```

---

### Task 3: Web · número 1.5.2

**Files:**
- Modify: `gestion-reparaciones-web/package.json` (`"version": "1.5.1"` → `"1.5.2"`), `gestion-reparaciones-web/package-lock.json` (las dos `version` de la raíz)

- [ ] **Step 1: Subir el número** (PowerShell):

```powershell
Set-Location "C:\Users\dev\Documents\wt\web-reserva-al-picar"; npm version 1.5.2 --no-git-tag-version
```

Expected: imprime `v1.5.2`.

- [ ] **Step 2: Comprobar** (PowerShell): `git diff --stat`
Expected: solo `package.json` y `package-lock.json`, una línea de versión en el primero y dos en el segundo.

- [ ] **Step 3: Commit** (PowerShell):

```powershell
git add package.json package-lock.json; git commit -m "chore: 1.5.2 (picar a mano un IMEI reservado en otra fila suelta esa reserva al momento)"
```

---

### Task 4: Raíz · doc del módulo Pedidos

**Files:**
- Modify: `C:/Users/dev/Documents/wt/docs-reserva-al-picar/docs/modulos/pedidos.md` (§2.4, tras el punto 3 de la pasada, ~línea 109)

- [ ] **Step 1: Añadir** detrás del párrafo que acaba en «el móvil solo vale si es exactamente el SKU del pedido.» (punto 3 de §2.4):

````markdown

**Picar a mano un IMEI reservado en otra fila (desde la 1.5.2).** La persona manda. Si se pone en la fila B, desde la celda, un IMEI
que la fila A tiene reservado, la reserva de A se suelta **en el mismo momento**, sin esperar a la pasada: «Reserva quitada» con el
motivo `PUESTO_EN_OTRA` y el usuario que picó. Antes de la 1.5.2 lo hacía la pasada (hasta 5 minutos después) y, mientras tanto, A
salía en rojo («en otra fila»). Solo se sueltan así las filas A vivas, sin marca y sin IMEI, y solo si B está viva y sin cancelar;
las demás las suelta la pasada con su motivo. A no recibe otro móvil al momento: se lo da la pasada siguiente. El bot no devuelve el
móvil a su caja (sale en el pedido de B). Los IMEI que llegan por la hoja del Simulador o el libro de Amazon siguen esperando a la
pasada.

```mermaid
sequenceDiagram
    actor P as Persona
    participant C as FilasController
    participant D as FilasDAO
    participant R as Pasada (cada 5 min)
    P->>C: PUT /filas/B/imei (X)
    C->>D: ponerImei(B, X) — transacción 1
    D-->>C: PUESTO
    C->>D: soltarReservasPorPuesto(B, X, usuario) — transacción 2
    D-->>C: A: RESERVA_QUITADA · PUESTO_EN_OTRA
    C-->>P: fila B (la web recarga la lista: A ya sin reserva)
    R->>D: reparte: A recibe otro móvil o «sin stock»
```
````

- [ ] **Step 2: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/docs-reserva-al-picar
git add docs/modulos/pedidos.md
git commit -m "docs(pedidos): 1.5.2 en el doc del módulo (soltar la reserva al picar, Mermaid)"
```

---

### Task 5: Cierre (con Imad, sin hacerlo solo)

- [ ] **Step 1:** Revisión del diff de servidor y web (`superpowers:requesting-code-review`).
- [ ] **Step 2:** Preguntar a Imad antes de: merge `--no-ff` a `main` en servidor, web y raíz; tags `v1.5.2`; push; gitlinks en la raíz. Antes de mergear, `git fetch` y mirar `Apuntes/versiones.md` por si otra sesión ha cogido el número.
- [ ] **Step 3:** Preprod (pedir turno en `Apuntes/versiones.md`): guion `preprod/v152-preprod.md` con la prueba con datos reales de la spec (§Pruebas): esperar una reserva de la pasada en A, picar ese IMEI en B, ver A sin reserva al instante con «Reserva quitada — PUESTO_EN_OTRA» y el usuario, la pasada siguiente le reserva otro, y el móvil no sale en la lista de devoluciones del bot. Deshacer al final (quitar el IMEI de B).
- [ ] **Step 4:** Producción en horario (corte corto, aditivo, vuelta atrás = volver a la 1.5.1), con el número 1.5.2 visible en la web. Actualizar `Apuntes/versiones.md` y la memoria.
