# Captura en el taller (pantalla rota en glass) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que el técnico de glass pueda marcar, opcionalmente, «Rota en glass» o «Rota al abrir» en el formulario de glass, y
que el ERP guarde en la asignación de glass la marca y a quién se carga.

**Architecture:** dos columnas nuevas en `Reparacion` (solo en filas `AG…`), tres rutas propias (un `PATCH` de la asignación
para «Terminar», un `GET` y un `PATCH` de una fila `G…` para la edición) y, en la web, un campo más en el estado del formulario
con su componente `PantallaRota`, en escritorio y en móvil. Estadísticas y Carga por puntos no cambian.

**Tech Stack:** Spring Boot 3.3 / Java 17 / JdbcTemplate / MariaDB; React 19 + TypeScript, TanStack Query, openapi-fetch,
Tailwind v4, Vitest + MSW, Playwright.

**Spec:** [`docs/superpowers/specs/2026-12-21-captura-taller-design.md`](../specs/2026-12-21-captura-taller-design.md).
Prototipo aprobado: [`assets/2026-12-21-captura-taller-prototipo.html`](../specs/assets/2026-12-21-captura-taller-prototipo.html).

## Global Constraints

- Ramas: `dev_captura_taller` en servidor y web (worktrees `C:\Users\dev\Documents\wt\servidor-captura-taller` y
  `C:\Users\dev\Documents\wt\web-captura-taller`, desde `origin/main`); docs en `docs_captura_taller` (worktree
  `C:\Users\dev\Documents\wt\docs-captura-taller`). **Sin merge, push, tags ni número de versión sin el OK de Imad.**
- Commits **sin** `Co-Authored-By`.
- Valores de la marca: exactamente `GLASS` y `ABRIR` (`ENUM('GLASS','ABRIR')`, `NULL` = sin marca).
- A quién se carga: `GLASS` → `AG.ID_TEC`; `ABRIR` → `AG.ENTREGADO_POR` (`NULL` si no hay entrega). Se fija al guardar.
- Textos de la pantalla, exactos: etiqueta «Pantalla rota»; botones «Rota en glass» y «Rota al abrir». Sin «(opcional)» y sin
  ningún texto de ayuda.
- Colores: sin marcar `bg-superficie`, borde `border-gris-borde`, letra `text-azul-medio`; marcado `bg-azul-medio`
  `text-superficie` con «×». Nada de rojo.
- Móvil: ningún ancho fijo sin `max-md:`; botones de 44 px de alto al 50 %. El escritorio de las demás pantallas, a 0 px de diferencia.
- El formulario de **reparación** no cambia: la línea solo sale en modo `glass` y en la edición de una `G…` con su `AG`.
- Maven: `export JAVA_HOME=/c/Users/dev/tools/jdk-17; export PATH=/c/Users/dev/tools/apache-maven-3.9.16/bin:$JAVA_HOME/bin:$PATH`.
- Vitest en este PC: `VITEST_MAX_WORKERS=3`. `PedidosFiltros` es un fallo conocido de antes.
- Nunca E2E contra producción. Los repos son públicos: sin nombres de técnicos ni datos de la empresa.

---

### Task 0: Ramas y worktrees

**Files:** ninguno.

- [ ] **Step 1: Crear los worktrees**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q origin
git worktree add -b dev_captura_taller ../../wt/servidor-captura-taller origin/main && git -C ../../wt/servidor-captura-taller branch --unset-upstream
cd ../gestion-reparaciones-web && git fetch -q origin
git worktree add -b dev_captura_taller ../../wt/web-captura-taller origin/main && git -C ../../wt/web-captura-taller branch --unset-upstream
cd ../../wt/web-captura-taller && npm ci
```

Expected: los dos worktrees en `dev_captura_taller`, sin upstream (así un `push` no puede ir a `main` por error).

---

### Task 1: Servidor — columnas, tipo y consultas del DAO

**Files:**
- Create: `sql/migracion-captura-taller.sql`
- Create: `src/main/java/com/reparaciones/servidor/model/PantallaRota.java`
- Modify: `sql/crear_bd.sql` (tabla `Reparacion`, tras `ID_REP_ABRIR`)
- Modify: `src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java` (junto a `getIdTecDeAsignacion`)
- Modify: `docs/schema.md`
- Test: `src/test/java/com/reparaciones/servidor/dao/ReparacionDAOPantallaRotaTest.java`

**Interfaces:**
- Produces: `enum PantallaRota { GLASS, ABRIR }` (paquete `model`);
  `record ReparacionDAO.MarcaPantallaRota(PantallaRota pantallaRota, Integer idTecCargado)`;
  `int ReparacionDAO.marcarPantallaRota(String idAg, PantallaRota marca)` (filas tocadas);
  `Optional<MarcaPantallaRota> ReparacionDAO.getPantallaRota(String idAg)`;
  `Optional<String> ReparacionDAO.getAsignacionGlassDe(String idRepG)`.

- [ ] **Step 1: Escribir las pruebas (fallan: no compila)**

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.model.PantallaRota;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.*;

/** Marca «Pantalla rota» de una asignación de glass (spec 2026-12-21-captura-taller). */
class ReparacionDAOPantallaRotaTest {

    private static ReparacionDAO dao(JdbcTemplate jdbc) {
        return new ReparacionDAO(jdbc, mock(BorradorDAO.class), mock(MovimientoDAO.class));
    }

    @Test void marcarCargaEnGlassAlTecnicoYAlAbrirAQuienEntrego() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        when(jdbc.update(any(String.class), any(), any(), any())).thenReturn(1);
        assertEquals(1, dao(jdbc).marcarPantallaRota("AG20261221_1", PantallaRota.ABRIR));
        ArgumentCaptor<String> sql = ArgumentCaptor.forClass(String.class);
        verify(jdbc).update(sql.capture(), eq("ABRIR"), eq("ABRIR"), eq("AG20261221_1"));
        String q = sql.getValue();
        assertTrue(q.contains("PANTALLA_ROTA = ?"), q);
        assertTrue(q.contains("PANTALLA_ROTA_TEC = CASE ? WHEN 'GLASS' THEN ID_TEC WHEN 'ABRIR' THEN ENTREGADO_POR ELSE NULL END"), q);
        assertTrue(q.contains("UPDATED_AT = UPDATED_AT"), "no mueve la marca de tiempo de la asignación");
        assertTrue(q.endsWith("WHERE ID_REP = ? AND ID_REP LIKE 'AG%'"), q);
    }

    @Test void quitarLaMarcaPoneLasDosColumnasANulo() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        dao(jdbc).marcarPantallaRota("AG20261221_1", null);
        verify(jdbc).update(any(String.class), eq((Object) null), eq((Object) null), eq("AG20261221_1"));
    }

    @SuppressWarnings("unchecked")
    @Test void leerLaMarcaSoloDeUnaAsignacionDeGlass() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        when(jdbc.query(any(String.class), any(RowMapper.class), eq("AG20261221_1"))).thenReturn(List.of());
        assertTrue(dao(jdbc).getPantallaRota("AG20261221_1").isEmpty());
        ArgumentCaptor<String> sql = ArgumentCaptor.forClass(String.class);
        verify(jdbc).query(sql.capture(), any(RowMapper.class), eq("AG20261221_1"));
        assertEquals("SELECT PANTALLA_ROTA, PANTALLA_ROTA_TEC FROM Reparacion WHERE ID_REP = ? AND ID_REP LIKE 'AG%'", sql.getValue());
    }

    @SuppressWarnings("unchecked")
    @Test void laAsignacionDeUnaGEsLaPrimeraQueCierraDespuesYSiNoLaAbierta() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        when(jdbc.query(any(String.class), any(RowMapper.class), eq("G20261221_4"))).thenReturn(List.of("AG20261221_1"));
        assertEquals("AG20261221_1", dao(jdbc).getAsignacionGlassDe("G20261221_4").orElseThrow());
        ArgumentCaptor<String> sql = ArgumentCaptor.forClass(String.class);
        verify(jdbc).query(sql.capture(), any(RowMapper.class), eq("G20261221_4"));
        String q = sql.getValue();
        assertTrue(q.contains("ag.IMEI = g.IMEI AND ag.ID_TEC = g.ID_TEC AND ag.ID_REP LIKE 'AG%'"), q);
        assertTrue(q.contains("g.ID_REP = ? AND g.ID_REP LIKE 'G%'"), q);
        assertTrue(q.contains("(ag.FECHA_FIN IS NULL OR ag.FECHA_FIN >= g.FECHA_FIN)"), q);
        assertTrue(q.endsWith("ORDER BY ag.FECHA_FIN IS NULL, ag.FECHA_FIN ASC, ag.ID_REP ASC LIMIT 1"), q);
    }
}
```

- [ ] **Step 2: Ver que falla**

Run: `mvn -q test -Dtest=ReparacionDAOPantallaRotaTest` (en `wt/servidor-captura-taller`, con las variables de Maven de arriba)
Expected: COMPILATION ERROR (`PantallaRota` y los métodos no existen).

- [ ] **Step 3: El tipo**

`src/main/java/com/reparaciones/servidor/model/PantallaRota.java`:

```java
package com.reparaciones.servidor.model;

/** Cómo se rompió la pantalla, según el técnico de glass (spec 2026-12-21-captura-taller). Se guarda en la asignación de
 *  glass (Reparacion.PANTALLA_ROTA de la fila AG…). GLASS se carga a quien hace el glass; ABRIR, a quien se lo entregó. */
public enum PantallaRota { GLASS, ABRIR }
```

- [ ] **Step 4: Las consultas del DAO**

En `ReparacionDAO.java`, justo después de `getIdTecDeAsignacion`, con el import `com.reparaciones.servidor.model.PantallaRota`
(y `io.swagger.v3.oas.annotations.media.Schema` si no está ya):

```java
    /** Marca «Pantalla rota» de una asignación de glass y a quién se carga (spec 2026-12-21-captura-taller). */
    public record MarcaPantallaRota(@Schema(nullable = true) PantallaRota pantallaRota,
                                    @Schema(nullable = true) Integer idTecCargado) {}

    /** Pone (o quita, con null) la marca en una asignación de glass y fija a quién se carga: GLASS → el técnico de la
     *  asignación; ABRIR → quien firmó la entrega (NULL si no hay). No mueve UPDATED_AT. Devuelve las filas tocadas
     *  (0 si el id no es una AG… existente). */
    public int marcarPantallaRota(String idAg, PantallaRota marca) {
        String valor = marca == null ? null : marca.name();
        return jdbc.update(
                "UPDATE Reparacion SET PANTALLA_ROTA = ?," +
                " PANTALLA_ROTA_TEC = CASE ? WHEN 'GLASS' THEN ID_TEC WHEN 'ABRIR' THEN ENTREGADO_POR ELSE NULL END," +
                " UPDATED_AT = UPDATED_AT WHERE ID_REP = ? AND ID_REP LIKE 'AG%'",
                valor, valor, idAg);
    }

    /** La marca de una asignación de glass; vacío si el id no es una AG… existente. */
    public Optional<MarcaPantallaRota> getPantallaRota(String idAg) {
        List<MarcaPantallaRota> r = jdbc.query(
                "SELECT PANTALLA_ROTA, PANTALLA_ROTA_TEC FROM Reparacion WHERE ID_REP = ? AND ID_REP LIKE 'AG%'",
                (rs, row) -> {
                    String v = rs.getString("PANTALLA_ROTA");
                    int tec = rs.getInt("PANTALLA_ROTA_TEC");
                    return new MarcaPantallaRota(v == null ? null : PantallaRota.valueOf(v), rs.wasNull() ? null : tec);
                },
                idAg);
        return r.stream().findFirst();
    }

    /** La asignación de glass de una fila G…: la del mismo IMEI y técnico con la primera FECHA_FIN igual o posterior a la de
     *  la G (las G se guardan antes que el cierre de su AG, o a la vez); si no hay ninguna cerrada así, la que sigue abierta.
     *  Vacío si la G no existe o no se encuentra (datos antiguos). */
    public Optional<String> getAsignacionGlassDe(String idRepG) {
        List<String> r = jdbc.query(
                "SELECT ag.ID_REP FROM Reparacion g" +
                " JOIN Reparacion ag ON ag.IMEI = g.IMEI AND ag.ID_TEC = g.ID_TEC AND ag.ID_REP LIKE 'AG%'" +
                " WHERE g.ID_REP = ? AND g.ID_REP LIKE 'G%'" +
                " AND (ag.FECHA_FIN IS NULL OR ag.FECHA_FIN >= g.FECHA_FIN)" +
                " ORDER BY ag.FECHA_FIN IS NULL, ag.FECHA_FIN ASC, ag.ID_REP ASC LIMIT 1",
                (rs, row) -> rs.getString(1), idRepG);
        return r.stream().findFirst();
    }
```

- [ ] **Step 5: Ver que pasa**

Run: `mvn -q test -Dtest=ReparacionDAOPantallaRotaTest`
Expected: `Tests run: 4, Failures: 0`.

- [ ] **Step 6: Migración, `crear_bd.sql` y `schema.md`**

`sql/migracion-captura-taller.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-captura-taller.sql — marca «Pantalla rota» del formulario de glass (spec 2026-12-21-captura-taller).
-- Aditiva: el servidor anterior no lee estas columnas, así que volver atrás es solo volver al código anterior.
-- 1) Vista previa. 2) Migración. 3) Comprobación.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT COUNT(*) AS YA_HAY_PANTALLA_ROTA FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = 'gestion_reparaciones' AND TABLE_NAME = 'Reparacion'
   AND COLUMN_NAME IN ('PANTALLA_ROTA', 'PANTALLA_ROTA_TEC');                     -- 0

-- 2) Migración ────────────────────────────────────────────────────────────────
ALTER TABLE Reparacion
    ADD COLUMN PANTALLA_ROTA     ENUM('GLASS','ABRIR') NULL
        COMMENT 'Solo filas AG: cómo se rompió la pantalla según el técnico de glass (2026-12-21)' AFTER ID_REP_ABRIR,
    ADD COLUMN PANTALLA_ROTA_TEC INT NULL
        COMMENT 'Solo filas AG: a quién se carga la rotura, fijado al guardar' AFTER PANTALLA_ROTA,
    ADD CONSTRAINT fk_rep_pantalla_rota_tec FOREIGN KEY (PANTALLA_ROTA_TEC) REFERENCES Tecnico (ID_TEC);

-- 3) Comprobación ─────────────────────────────────────────────────────────────
SELECT COLUMN_NAME, COLUMN_TYPE, IS_NULLABLE FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = 'gestion_reparaciones' AND TABLE_NAME = 'Reparacion'
   AND COLUMN_NAME IN ('PANTALLA_ROTA', 'PANTALLA_ROTA_TEC');                     -- 2 filas, YES
SELECT COUNT(*) AS CON_MARCA FROM Reparacion WHERE PANTALLA_ROTA IS NOT NULL;     -- 0
```

En `sql/crear_bd.sql`, tabla `Reparacion`, después de la línea de `ID_REP_ABRIR`:

```sql
    PANTALLA_ROTA        ENUM('GLASS','ABRIR') NULL COMMENT 'Solo filas AG: cómo se rompió la pantalla según el técnico de glass (2026-12-21)',
    PANTALLA_ROTA_TEC    INT          NULL COMMENT 'Solo filas AG: a quién se carga la rotura, fijado al guardar',
```

y, junto a `fk_rep_entregado_por`:

```sql
    CONSTRAINT fk_rep_pantalla_rota_tec FOREIGN KEY (PANTALLA_ROTA_TEC) REFERENCES Tecnico (ID_TEC),
```

En `docs/schema.md`, en la sección de `Reparacion` (donde se describen `ENTREGADO_AT`/`ENTREGADO_POR`), añadir:

```markdown
- `PANTALLA_ROTA` (`GLASS`/`ABRIR`, NULL) y `PANTALLA_ROTA_TEC` (FK `Tecnico`, NULL): solo en filas `AG…`. La marca «Pantalla
  rota» del formulario de glass y a quién se carga (`GLASS` → `ID_TEC`; `ABRIR` → `ENTREGADO_POR`), fijado al guardar
  (spec raíz 2026-12-21-captura-taller; `sql/migracion-captura-taller.sql`).
```

- [ ] **Step 7: Commit**

```bash
git add sql/migracion-captura-taller.sql sql/crear_bd.sql docs/schema.md \
  src/main/java/com/reparaciones/servidor/model/PantallaRota.java \
  src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java \
  src/test/java/com/reparaciones/servidor/dao/ReparacionDAOPantallaRotaTest.java
git commit -m "feat(glass): columnas PANTALLA_ROTA y consultas de la marca de pantalla rota"
```

---

### Task 2: Servidor — las tres rutas, el log y el contrato

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` (rutas tras `deshacerLlegadaGlass`;
  records en «request records»)
- Modify: `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java`
- Modify: `docs/api_contract.md`
- Test: `src/test/java/com/reparaciones/servidor/controller/ReparacionControllerPantallaRotaTest.java`

**Interfaces:**
- Consumes (Task 1): `PantallaRota`, `ReparacionDAO.MarcaPantallaRota`, `marcarPantallaRota`, `getPantallaRota`,
  `getAsignacionGlassDe`; ya existentes: `ReparacionDAO.getIdTecDeAsignacion(String)`, `getImeiByIdRep(String)`,
  `PropiedadAsignacion.exigirTrabajoPropio/tecnicoEfectivo`, `LogDAO.insertar(int, String, String)`.
- Produces (rutas para la web):
  - `PATCH /api/reparaciones/asignaciones/{idRep}/pantalla-rota` cuerpo `PantallaRotaRequest { pantallaRota: GLASS|ABRIR|null }` → 204.
  - `GET /api/reparaciones/{idRep}/pantalla-rota` → `PantallaRotaVista { pantallaRota: GLASS|ABRIR|null, editable: boolean, idTecCargado: number|null }`.
  - `PATCH /api/reparaciones/{idRep}/pantalla-rota` cuerpo `PantallaRotaRequest` → 204.

- [ ] **Step 1: Escribir las pruebas (fallan: no compila)**

```java
package com.reparaciones.servidor.controller;

import com.reparaciones.servidor.dao.*;
import com.reparaciones.servidor.idempotencia.RegistroIdempotencia;
import com.reparaciones.servidor.model.PantallaRota;
import com.reparaciones.servidor.nsys.DescripcionMovil;
import com.reparaciones.servidor.nsys.TallerReparaciones;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.service.CargaAsignacionesService;
import com.reparaciones.servidor.service.EntregaGlassService;
import com.reparaciones.servidor.service.GuardadoReparacion;
import org.junit.jupiter.api.Test;
import org.springframework.web.server.ResponseStatusException;

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

/** «Pantalla rota» del formulario de glass (spec 2026-12-21-captura-taller). */
class ReparacionControllerPantallaRotaTest {

    private final ReparacionDAO dao = mock(ReparacionDAO.class);
    private final LogDAO logDao = mock(LogDAO.class);
    private final ReparacionController ctl = new ReparacionController(
            dao, mock(ReparacionComponenteDAO.class), logDao, mock(BorradorDAO.class), mock(ComponenteDAO.class),
            mock(TecnicoDAO.class), new RegistroIdempotencia(),
            mock(CargaAsignacionesService.class), mock(EntregaGlassService.class),
            new GuardadoReparacion(dao, mock(TallerReparaciones.class)), mock(DescripcionMovil.class));
    private final UsuarioPrincipal tecnico = new UsuarioPrincipal(42, "tecnico_j", "x", "TECNICO", 7);
    private final UsuarioPrincipal logistica = new UsuarioPrincipal(5, "super", "x", "SUPERTECNICO", 3);

    private int statusDe(Runnable r) {
        return assertThrows(ResponseStatusException.class, r::run).getStatusCode().value();
    }

    private static ReparacionController.PantallaRotaRequest req(PantallaRota p) {
        return new ReparacionController.PantallaRotaRequest(p);
    }

    // ── PATCH de la asignación («Terminar asignación») ──

    @Test void laAsignacionPropiaGuardaLaMarcaYLaApuntaEnElLog() {
        when(dao.getIdTecDeAsignacion("AG20261221_1")).thenReturn(7);
        when(dao.getPantallaRota("AG20261221_1")).thenReturn(Optional.of(new ReparacionDAO.MarcaPantallaRota(null, null)));
        when(dao.getImeiByIdRep("AG20261221_1")).thenReturn("351111112222333");
        ctl.marcarPantallaRotaAsignacion("AG20261221_1", req(PantallaRota.ABRIR), tecnico);
        verify(dao).marcarPantallaRota("AG20261221_1", PantallaRota.ABRIR);
        verify(logDao).insertar(42, "PANTALLA_ROTA",
                "ID_REP: AG20261221_1, ASIGNACION: AG20261221_1, IMEI: 351111112222333, sin marca → rota al abrir");
    }

    @Test void siLaMarcaNoCambiaNoSeApuntaEnElLog() {
        when(dao.getIdTecDeAsignacion("AG20261221_1")).thenReturn(7);
        when(dao.getPantallaRota("AG20261221_1"))
                .thenReturn(Optional.of(new ReparacionDAO.MarcaPantallaRota(PantallaRota.GLASS, 7)));
        ctl.marcarPantallaRotaAsignacion("AG20261221_1", req(PantallaRota.GLASS), tecnico);
        verify(dao).marcarPantallaRota("AG20261221_1", PantallaRota.GLASS);
        verifyNoInteractions(logDao);
    }

    @Test void laAsignacionDeOtroEs403YNoEscribe() {
        when(dao.getIdTecDeAsignacion("AG20261221_1")).thenReturn(99);
        assertEquals(403, statusDe(() -> ctl.marcarPantallaRotaAsignacion("AG20261221_1", req(PantallaRota.GLASS), tecnico)));
        verify(dao, never()).marcarPantallaRota(anyString(), any());
    }

    @Test void soloAsignacionesDeGlassYQueExistan() {
        assertEquals(422, statusDe(() -> ctl.marcarPantallaRotaAsignacion("A20261221_1", req(PantallaRota.GLASS), tecnico)));
        when(dao.getIdTecDeAsignacion("AG20261221_9")).thenReturn(null);
        assertEquals(404, statusDe(() -> ctl.marcarPantallaRotaAsignacion("AG20261221_9", req(PantallaRota.GLASS), tecnico)));
        verify(dao, never()).marcarPantallaRota(anyString(), any());
    }

    // ── GET y PATCH de una G… (edición desde Historial) ──

    @Test void leerLaMarcaDeUnaGConSuAsignacion() {
        when(dao.getAsignacionGlassDe("G20261221_4")).thenReturn(Optional.of("AG20261221_1"));
        when(dao.getPantallaRota("AG20261221_1"))
                .thenReturn(Optional.of(new ReparacionDAO.MarcaPantallaRota(PantallaRota.ABRIR, 12)));
        assertEquals(new ReparacionController.PantallaRotaVista(PantallaRota.ABRIR, true, 12), ctl.getPantallaRota("G20261221_4"));
    }

    @Test void unaGSinAsignacionNoEsEditable() {
        when(dao.getAsignacionGlassDe("G20261221_4")).thenReturn(Optional.empty());
        assertEquals(new ReparacionController.PantallaRotaVista(null, false, null), ctl.getPantallaRota("G20261221_4"));
    }

    @Test void soloFilasG() {
        assertEquals(422, statusDe(() -> ctl.getPantallaRota("R20261221_4")));
        assertEquals(422, statusDe(() -> ctl.editarPantallaRota("AG20261221_1", req(null), logistica)));
    }

    @Test void editarUnaGGuardaEnSuAsignacion() {
        when(dao.getAsignacionGlassDe("G20261221_4")).thenReturn(Optional.of("AG20261221_1"));
        when(dao.getPantallaRota("AG20261221_1"))
                .thenReturn(Optional.of(new ReparacionDAO.MarcaPantallaRota(PantallaRota.ABRIR, 12)));
        when(dao.getImeiByIdRep("AG20261221_1")).thenReturn("351111112222333");
        ctl.editarPantallaRota("G20261221_4", req(null), logistica);
        verify(dao).marcarPantallaRota("AG20261221_1", null);
        verify(logDao).insertar(5, "PANTALLA_ROTA",
                "ID_REP: G20261221_4, ASIGNACION: AG20261221_1, IMEI: 351111112222333, rota al abrir → sin marca");
    }

    @Test void editarUnaGSinAsignacionEs422() {
        when(dao.getAsignacionGlassDe("G20261221_4")).thenReturn(Optional.empty());
        assertEquals(422, statusDe(() -> ctl.editarPantallaRota("G20261221_4", req(PantallaRota.GLASS), logistica)));
        verify(dao, never()).marcarPantallaRota(anyString(), any());
        verify(logDao, never()).insertar(anyInt(), anyString(), anyString());
    }
}
```

(`any()` es `org.mockito.ArgumentMatchers.any`: añadir `import static org.mockito.ArgumentMatchers.any;`.)

- [ ] **Step 2: Ver que falla**

Run: `mvn -q test -Dtest=ReparacionControllerPantallaRotaTest`
Expected: COMPILATION ERROR (los records y los métodos no existen).

- [ ] **Step 3: Las rutas**

En `ReparacionController.java`, import `com.reparaciones.servidor.model.PantallaRota`. En «request records», tras `EntregaGlassRequest`:

```java
    record PantallaRotaRequest(@Schema(nullable = true) PantallaRota pantallaRota) {}   // package-private: lo construye el test
    /** Marca de un glass terminado para la edición: editable = se encontró su asignación de glass. */
    public record PantallaRotaVista(@Schema(nullable = true) PantallaRota pantallaRota, boolean editable,
                                    @Schema(nullable = true) Integer idTecCargado) {}
```

Después de `deshacerLlegadaGlass` (y antes de `detalleAbrir`):

```java
    /** «Pantalla rota» de una asignación de glass, desde «Terminar asignación» (spec 2026-12-21-captura-taller): la llama la
     *  web ANTES de los agotados y de `completa`, solo con marca. Mismas reglas de propiedad que `completa`. Idempotente. */
    @PreAuthorize("hasAnyRole('TECNICO','LOGISTICA')")
    @PatchMapping("/asignaciones/{idRep}/pantalla-rota")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void marcarPantallaRotaAsignacion(@PathVariable String idRep, @RequestBody PantallaRotaRequest req,
                                             @AuthenticationPrincipal UsuarioPrincipal principal) {
        if (idRep == null || !idRep.startsWith("AG")) {
            throw new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY, "Solo aplica a asignaciones de glass");
        }
        PropiedadAsignacion.exigirTrabajoPropio(principal);
        Integer dueno = dao.getIdTecDeAsignacion(idRep);
        if (dueno == null) throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Recurso no encontrado: " + idRep);
        PropiedadAsignacion.tecnicoEfectivo(principal, dueno);
        cambiarPantallaRota(idRep, idRep, req.pantallaRota(), principal);
    }

    /** Marca de un glass terminado (G…), para la edición desde Historial. Sin su asignación (datos antiguos): no editable. */
    @PreAuthorize("hasRole('LOGISTICA')")
    @GetMapping("/{idRep}/pantalla-rota")
    public PantallaRotaVista getPantallaRota(@PathVariable String idRep) {
        exigirGlassTerminado(idRep);
        return dao.getAsignacionGlassDe(idRep)
                .flatMap(dao::getPantallaRota)
                .map(m -> new PantallaRotaVista(m.pantallaRota(), true, m.idTecCargado()))
                .orElse(new PantallaRotaVista(null, false, null));
    }

    /** Cambia la marca de un glass terminado (G…) en su asignación, desde «Guardar cambios» de la edición. */
    @PreAuthorize("hasRole('LOGISTICA')")
    @PatchMapping("/{idRep}/pantalla-rota")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void editarPantallaRota(@PathVariable String idRep, @RequestBody PantallaRotaRequest req,
                                   @AuthenticationPrincipal UsuarioPrincipal principal) {
        exigirGlassTerminado(idRep);
        String idAg = dao.getAsignacionGlassDe(idRep).orElseThrow(() -> new ResponseStatusException(
                HttpStatus.UNPROCESSABLE_ENTITY, "Este glass no tiene su asignación: no se puede marcar la pantalla rota"));
        cambiarPantallaRota(idRep, idAg, req.pantallaRota(), principal);
    }

    private static void exigirGlassTerminado(String idRep) {
        if (idRep == null || !idRep.startsWith("G")) {
            throw new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY, "Solo aplica a glass terminados");
        }
    }

    /** Guarda la marca en la AG y apunta en el log solo si cambia. */
    private void cambiarPantallaRota(String idRep, String idAg, PantallaRota nueva, UsuarioPrincipal principal) {
        PantallaRota antes = dao.getPantallaRota(idAg).map(ReparacionDAO.MarcaPantallaRota::pantallaRota).orElse(null);
        dao.marcarPantallaRota(idAg, nueva);
        if (antes != nueva) {
            logDao.insertar(principal.getIdUsu(), "PANTALLA_ROTA", "ID_REP: " + idRep + ", ASIGNACION: " + idAg
                    + ", IMEI: " + dao.getImeiByIdRep(idAg) + ", " + textoPantallaRota(antes) + " → " + textoPantallaRota(nueva));
        }
    }

    private static String textoPantallaRota(PantallaRota p) {
        if (p == null) return "sin marca";
        return p == PantallaRota.GLASS ? "rota en glass" : "rota al abrir";
    }
```

- [ ] **Step 4: Ver que pasa**

Run: `mvn -q test -Dtest=ReparacionControllerPantallaRotaTest`
Expected: `Tests run: 9, Failures: 0`.

- [ ] **Step 5: Contrato**

En `OpenApiContractTest.java`, después de `elContratoPublicaLasEstadisticas`:

```java
    /** Captura en el taller: «Pantalla rota» del formulario de glass (spec 2026-12-21). */
    @Test void elContratoPublicaLaPantallaRota() throws Exception {
        String token = jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", "ADMIN", null));
        var res = mvc.perform(get("/v3/api-docs").header("Authorization", "Bearer " + token)).andReturn().getResponse();
        assertEquals(200, res.getStatus());
        JsonNode doc = JSON.readTree(res.getContentAsString());
        JsonNode paths = doc.get("paths");
        JsonNode esquemas = doc.path("components").path("schemas");
        assertTrue(paths.path("/api/reparaciones/asignaciones/{idRep}/pantalla-rota").has("patch"), "falta PATCH de la asignación");
        assertTrue(paths.path("/api/reparaciones/{idRep}/pantalla-rota").has("get"), "falta GET …/pantalla-rota");
        assertTrue(paths.path("/api/reparaciones/{idRep}/pantalla-rota").has("patch"), "falta PATCH …/pantalla-rota");
        assertNullable(esquemas, "PantallaRotaRequest", "pantallaRota");
        assertNullable(esquemas, "PantallaRotaVista", "pantallaRota", "idTecCargado");
        assertNoNullable(esquemas, "PantallaRotaVista", "editable");
    }
```

En `docs/api_contract.md`, después de la línea de «Cambiar el tipo (1.7.0)»:

```markdown
- Pantalla rota (captura en el taller, spec raíz 2026-12-21): `PATCH /api/reparaciones/asignaciones/{idRep}/pantalla-rota`
  (dueño de la asignación, como `completa`), cuerpo `{ pantallaRota: GLASS | ABRIR | null }` → 204; solo `AG…` (422), 404 si
  no existe. `GET /api/reparaciones/{idRep}/pantalla-rota` (LOGISTICA) de una `G…` → `{ pantallaRota, editable, idTecCargado }`
  (sin su asignación: `null, false, null`); `PATCH` en la misma ruta (LOGISTICA) la cambia en su asignación → 204 (422 sin
  asignación o si no es `G…`). Se guarda en la `AG`: `GLASS` se carga a su técnico, `ABRIR` a quien firmó la entrega. Sin
  `Idempotency-Key`: poner un valor es idempotente. Log `PANTALLA_ROTA` solo si cambia.
```

- [ ] **Step 6: Suite entera**

Run: `mvn -q test`
Expected: todo en verde (la suite incluye `OpenApiContractTest`, que arranca el contexto).

- [ ] **Step 7: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/controller/ReparacionController.java \
  src/test/java/com/reparaciones/servidor/controller/ReparacionControllerPantallaRotaTest.java \
  src/test/java/com/reparaciones/servidor/OpenApiContractTest.java docs/api_contract.md
git commit -m "feat(glass): rutas de la marca de pantalla rota (asignacion y edicion) con log y contrato"
```

---

### Task 3: Web — tipos, API, estado y borrador

**Files:**
- Modify: `src/shared/api/schema.d.ts` (regenerado), `src/shared/api/client.ts` (exportar los tipos nuevos)
- Modify: `src/modules/taller/formulario/estado.ts`
- Modify: `src/modules/taller/formulario/borrador.ts`
- Modify: `src/modules/taller/formulario/api.ts`
- Test: `src/modules/taller/formulario/estado.pantallaRota.test.ts`, `src/modules/taller/formulario/borrador.test.ts` (añadir casos)

**Interfaces:**
- Consumes (Task 2): las tres rutas y los esquemas `PantallaRotaRequest` y `PantallaRotaVista`.
- Produces:
  - `export type PantallaRota = 'GLASS' | 'ABRIR'` (en `estado.ts`).
  - `EstadoFormulario` gana `pantallaRota: PantallaRota | null`, `pantallaRotaOriginal: PantallaRota | null`, `pantallaRotaVisible: boolean`.
  - `DatosEditar` gana `pantallaRota?: PantallaRotaVista` (sin el campo = no editable).
  - Acción `{ tipo: 'MARCAR_PANTALLA_ROTA'; valor: PantallaRota }` (mismo valor = quitar).
  - `pantallaRotaAlTerminar(e: EstadoFormulario): PantallaRota | null`.
  - `PlanGuardarCambios` gana `pantallaRota: { valor: PantallaRota | null } | null` (null = no cambió).
  - `BorradorContenido` gana `pantallaRota?: PantallaRota`.
  - Hooks `useMarcarPantallaRotaAsignacion()` (`{ idAsignacion, valor }`) y `useEditarPantallaRota()` (`{ idRep, valor }`).

- [ ] **Step 1: Regenerar los tipos**

Con el servidor de la Task 2 arrancado en local (o copiando su `target/openapi.json` a `api/openapi.json`):

```bash
cp ../servidor-captura-taller/target/openapi.json api/openapi.json && npm run api:types:offline
```

En `src/shared/api/client.ts`, junto a los demás alias de esquemas, añadir:

```ts
export type PantallaRotaRequest = components['schemas']['PantallaRotaRequest']
export type PantallaRotaVista = components['schemas']['PantallaRotaVista']
```

Run: `npx tsc --noEmit` → sin errores.

- [ ] **Step 2: Escribir las pruebas del estado (fallan)**

`src/modules/taller/formulario/estado.pantallaRota.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { agrupados, detalleEdicion } from '../test/fabrica'
import { estadoInicial, hayCambiosSinGuardar, pantallaRotaAlTerminar, planGuardarCambios, reducir, type DatosEditar, type DatosNuevo } from './estado'

const nuevo = (modo: 'nuevo' | 'glass'): DatosNuevo => ({
  modo, idAsignacion: modo === 'glass' ? 'AG20261221_1' : 'A20261221_1', imei: '355400000000222', agrupados: agrupados(),
  solicitudes: [], incidencia: null, modeloTelefono: '13',
})
const editar = (idRep: string, pantallaRota?: DatosEditar['pantallaRota']): DatosEditar => ({
  modo: 'editar', idRep, detalle: detalleEdicion(), agrupados: agrupados(), yaReparados: [], accionesYaReparadas: [], pantallaRota,
})

describe('Pantalla rota · estado', () => {
  it('solo es visible en glass y en la edición de una G con su asignación', () => {
    expect(estadoInicial(nuevo('glass')).pantallaRotaVisible).toBe(true)
    expect(estadoInicial(nuevo('nuevo')).pantallaRotaVisible).toBe(false)
    expect(estadoInicial(editar('G20261221_4', { pantallaRota: 'ABRIR', editable: true, idTecCargado: 12 })).pantallaRotaVisible).toBe(true)
    expect(estadoInicial(editar('G20261221_4', { pantallaRota: null, editable: false, idTecCargado: null })).pantallaRotaVisible).toBe(false)
    expect(estadoInicial(editar('R20261221_4')).pantallaRotaVisible).toBe(false)
  })

  it('marcar, cambiar y quitar con el mismo botón; sube revision', () => {
    const e0 = estadoInicial(nuevo('glass'))
    const e1 = reducir(e0, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'GLASS' })
    expect(e1.pantallaRota).toBe('GLASS')
    expect(e1.revision).toBe(e0.revision + 1)
    const e2 = reducir(e1, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' })
    expect(e2.pantallaRota).toBe('ABRIR')
    expect(reducir(e2, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' }).pantallaRota).toBeNull()
  })

  it('no se puede marcar donde no es visible ni mientras se guarda', () => {
    const rep = estadoInicial(nuevo('nuevo'))
    expect(reducir(rep, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'GLASS' })).toBe(rep)
    const g = estadoInicial(nuevo('glass'))
    const guardando = { ...g, guardado: { ...g.guardado, enCurso: true } }
    expect(reducir(guardando, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'GLASS' })).toBe(guardando)
  })

  it('«Terminar» solo lleva marca en glass y si hay una', () => {
    const g = estadoInicial(nuevo('glass'))
    expect(pantallaRotaAlTerminar(g)).toBeNull()
    expect(pantallaRotaAlTerminar(reducir(g, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' }))).toBe('ABRIR')
  })

  it('en la edición, cambiar la marca es un cambio: enseña «Guardar cambios», pregunta al salir y va en el plan', () => {
    const e0 = estadoInicial(editar('G20261221_4', { pantallaRota: 'ABRIR', editable: true, idTecCargado: 12 }))
    expect(e0.pantallaRota).toBe('ABRIR')
    expect(hayCambiosSinGuardar(e0)).toBe(false)
    expect(planGuardarCambios(e0).pantallaRota).toBeNull()
    const e1 = reducir(e0, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' }) // quitar
    expect(hayCambiosSinGuardar(e1)).toBe(true)
    expect(planGuardarCambios(e1).pantallaRota).toEqual({ valor: null })
    const e2 = reducir(e1, { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' }) // vuelve a la original
    expect(hayCambiosSinGuardar(e2)).toBe(false)
  })
})
```

En `src/modules/taller/formulario/borrador.test.ts`, añadir (con los imports que ya use el fichero; `estadoInicial`,
`reducir` de `./estado` y `agrupados` de `../test/fabrica` si faltan):

```ts
describe('borrador · pantalla rota', () => {
  const glass = () => estadoInicial({
    modo: 'glass', idAsignacion: 'AG20261221_1', imei: '355400000000222', agrupados: agrupados(), solicitudes: [],
    incidencia: null, modeloTelefono: '13',
  })

  it('una marca sola ya es borrador, y se recupera al abrir', () => {
    const marcado = reducir(glass(), { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'GLASS' })
    const json = serializar(marcado)
    expect(json).not.toBeNull()
    const leido = leerBorrador(json)
    expect(leido?.pantallaRota).toBe('GLASS')
    expect(aplicarBorrador(glass(), leido!).pantallaRota).toBe('GLASS')
  })

  it('un valor que no es GLASS ni ABRIR se ignora', () => {
    expect(leerBorrador('{"filas":[],"otros":[],"pantallaRota":"OTRA"}')).toBeNull()
  })
})
```

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/formulario/estado.pantallaRota.test.ts src/modules/taller/formulario/borrador.test.ts`
Expected: FAIL (`pantallaRotaAlTerminar` no existe, `pantallaRota` undefined).

- [ ] **Step 3: El estado**

En `estado.ts`:

1. Import del tipo: añadir `type PantallaRotaVista` al import de `@/shared/api/client`.
2. Tras `export type Categoria = 'R' | 'G'`:

```ts
/** Marca «Pantalla rota» del formulario de glass (spec 2026-12-21-captura-taller). */
export type PantallaRota = 'GLASS' | 'ABRIR'
```

3. En `EstadoFormulario`, tras `glassAbiertaEnImei: boolean`:

```ts
  /** «Pantalla rota» (spec 2026-12-21-captura-taller): solo en glass y en la edición de una G… con su asignación. */
  pantallaRota: PantallaRota | null
  /** La de partida en edición (null en nuevo y glass): un cambio respecto a ella es un cambio sin guardar. */
  pantallaRotaOriginal: PantallaRota | null
  pantallaRotaVisible: boolean
```

4. En `DatosEditar`, tras `accionesYaReparadas: string[]`:

```ts
  /** Marca del glass editado (solo G…); sin el campo o con `editable: false`, la línea no sale. */
  pantallaRota?: PantallaRotaVista
```

5. En `AccionFormulario`, tras `| { tipo: 'DESBLOQUEAR_BORRADAS'; idsExistentes: string[] }`:

```ts
  | { tipo: 'MARCAR_PANTALLA_ROTA'; valor: PantallaRota } // el mismo valor que ya está la quita
```

6. En `estadoBase`, tras `glassAbiertaEnImei: false,`:

```ts
    pantallaRota: null,
    pantallaRotaOriginal: null,
    pantallaRotaVisible: d.modo === 'glass',
```

7. En `inicialEditar`, en el objeto que devuelve, tras `siguienteIdAccion: otros.length + 1,`:

```ts
    pantallaRota: glass && datos.pantallaRota?.editable ? (datos.pantallaRota.pantallaRota ?? null) : null,
    pantallaRotaOriginal: glass && datos.pantallaRota?.editable ? (datos.pantallaRota.pantallaRota ?? null) : null,
    pantallaRotaVisible: glass && datos.pantallaRota?.editable === true,
```

8. En `reducir`, antes de `default:`:

```ts
    case 'MARCAR_PANTALLA_ROTA':
      if (!estado.pantallaRotaVisible || estado.guardado.enCurso) return estado
      return { ...estado, pantallaRota: estado.pantallaRota === accion.valor ? null : accion.valor, revision: estado.revision + 1 }
```

9. En `zonaVisibleEnEdicion`, dentro del `return (...)`, añadir como primer término:

```ts
    (e.pantallaRotaVisible && e.pantallaRota !== e.pantallaRotaOriginal) ||
```

10. Tras `planTerminar`:

```ts
/** Lo que «Terminar asignación» manda a PATCH …/asignaciones/{id}/pantalla-rota antes de los agotados y de `completa`:
 *  solo en glass y solo si hay marca (sin marca no se llama). */
export function pantallaRotaAlTerminar(e: EstadoFormulario): PantallaRota | null {
  return e.modo === 'glass' && e.pantallaRotaVisible ? e.pantallaRota : null
}
```

11. En `PlanGuardarCambios`, añadir `pantallaRota: { valor: PantallaRota | null } | null // paso 4: PATCH …/{idRep}/pantalla-rota`;
    en la salida temprana de `planGuardarCambios` (`if (e.modo !== 'editar' || edicion === null) return {…}`) añadir
    `pantallaRota: null`, y en el objeto final que devuelve añadir:

```ts
    pantallaRota: e.pantallaRotaVisible && e.pantallaRota !== e.pantallaRotaOriginal ? { valor: e.pantallaRota } : null,
```

- [ ] **Step 4: El borrador**

En `borrador.ts`:

```ts
// import: añadir `type PantallaRota` al import de './estado'
export type BorradorContenido = { modelo?: string; filas: BorradorFila[]; otros: BorradorAccion[]; pantallaRota?: PantallaRota }
```

En `capturar`, añadir al objeto: `pantallaRota: e.pantallaRota ?? undefined,`

`borradorVacio`:

```ts
/** Vacío = sin filas, sin acciones y sin marca de pantalla rota; el modelo solo no cuenta (se autorrellena al abrir). */
export function borradorVacio(b: BorradorContenido): boolean {
  return b.filas.length === 0 && b.otros.length === 0 && b.pantallaRota === undefined
}
```

En `leerBorrador`, en el objeto `b`, añadir:

```ts
    pantallaRota: crudo.pantallaRota === 'GLASS' || crudo.pantallaRota === 'ABRIR' ? crudo.pantallaRota : undefined,
```

En `aplicarBorrador`, en el objeto que se pasa a `enlazarAlAbrir`, añadir:

```ts
    pantallaRota: b.pantallaRota !== undefined && estado.pantallaRotaVisible ? b.pantallaRota : estado.pantallaRota,
```

- [ ] **Step 5: API**

En `api.ts`, import de `PantallaRotaVista` desde `@/shared/api/client` y de `type PantallaRota` desde `./estado`. En
`cargarEditar`, sustituir el `return` final por:

```ts
  // Solo glass: la marca «Pantalla rota» de su asignación, en silencio (si falla, la línea no sale).
  const pantallaRota: PantallaRotaVista | undefined = categoria === 'G'
    ? await api.GET('/api/reparaciones/{idRep}/pantalla-rota', { params: { path: { idRep } } }).then((r) => r.data).catch(() => undefined)
    : undefined
  return { modo: 'editar', idRep, detalle, agrupados, yaReparados, accionesYaReparadas, pantallaRota }
```

Tras `useEditarReparacion`:

```ts
/** «Pantalla rota» de la asignación de glass, desde «Terminar asignación» (antes de agotados y `completa`). Idempotente. */
export function useMarcarPantallaRotaAsignacion(): UseMutationResult<void, unknown, { idAsignacion: string; valor: PantallaRota | null }> {
  return useMutation<void, unknown, { idAsignacion: string; valor: PantallaRota | null }>({
    mutationFn: async ({ idAsignacion, valor }) => {
      await api.PATCH('/api/reparaciones/asignaciones/{idRep}/pantalla-rota', { params: { path: { idRep: idAsignacion } }, body: { pantallaRota: valor } })
    },
    meta: { silenciarError: true },
  })
}

/** «Pantalla rota» de un glass terminado (G…), desde «Guardar cambios» de la edición. Idempotente. */
export function useEditarPantallaRota(): UseMutationResult<void, unknown, { idRep: string; valor: PantallaRota | null }> {
  return useMutation<void, unknown, { idRep: string; valor: PantallaRota | null }>({
    mutationFn: async ({ idRep, valor }) => {
      await api.PATCH('/api/reparaciones/{idRep}/pantalla-rota', { params: { path: { idRep } }, body: { pantallaRota: valor } })
    },
    meta: { silenciarError: true },
  })
}
```

- [ ] **Step 6: Ver que pasa y que no se rompe nada**

Run: `npx tsc --noEmit && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/formulario`
Expected: las pruebas nuevas en verde; las de siempre siguen en verde. Si alguna prueba construye un `EstadoFormulario` o un
`PlanGuardarCambios` a mano y `tsc` se queja, añadirle los campos nuevos con sus valores neutros (`pantallaRota: null`,
`pantallaRotaOriginal: null`, `pantallaRotaVisible: false`).

- [ ] **Step 7: Commit**

```bash
git add src/shared/api/schema.d.ts src/shared/api/client.ts api/openapi.json src/modules/taller/formulario/estado.ts \
  src/modules/taller/formulario/borrador.ts src/modules/taller/formulario/api.ts \
  src/modules/taller/formulario/estado.pantallaRota.test.ts src/modules/taller/formulario/borrador.test.ts
git commit -m "feat(glass): estado, borrador y llamadas de la marca de pantalla rota"
```

(Si `api/openapi.json` no se versiona en este repo, quitarlo del `git add`.)

---

### Task 4: Web — la línea «Pantalla rota» y su guardado

**Files:**
- Create: `src/modules/taller/formulario/PantallaRota.tsx`
- Modify: `src/modules/taller/formulario/FormularioReparacion.tsx` (antes de `<OtrasAcciones …/>`)
- Modify: `src/modules/taller/formulario/VistaMovilFormulario.tsx` (antes de `<OtrasAcciones …/>`)
- Modify: `src/modules/taller/formulario/useGuardado.ts`
- Modify: `src/modules/taller/formulario/test/handlers.ts`
- Test: `src/modules/taller/formulario/PantallaRota.test.tsx`, `src/modules/taller/formulario/FormularioReparacion.test.tsx` (añadir casos)

**Interfaces:**
- Consumes (Task 3): `PantallaRota`, acción `MARCAR_PANTALLA_ROTA`, `pantallaRotaAlTerminar`, `PlanGuardarCambios.pantallaRota`,
  `useMarcarPantallaRotaAsignacion`, `useEditarPantallaRota`.
- Produces: componente `PantallaRota({ estado, dispatch, movil? })` con `data-testid="pantalla-rota"`; botones con nombre
  accesible «Rota en glass» y «Rota al abrir» y `aria-pressed`.

- [ ] **Step 1: Handlers de prueba**

En `test/handlers.ts`, `EscenarioFormulario` gana `pantallaRota?: { pantallaRota: 'GLASS' | 'ABRIR' | null; editable: boolean; idTecCargado: number | null }`.
En `construir`, en las lecturas (antes de `detalle-edicion`):

```ts
    http.get('*/api/reparaciones/:idRep/pantalla-rota', () =>
      HttpResponse.json(escenario.pantallaRota ?? { pantallaRota: null, editable: false, idTecCargado: null })),
```

y en las escrituras, **antes** de `http.put('*/api/reparaciones/:idRep', …)`:

```ts
    http.patch('*/api/reparaciones/asignaciones/:idRep/pantalla-rota', async ({ request }) => {
      await anotar(request)
      return new HttpResponse(null, { status: 204 })
    }),
    http.patch('*/api/reparaciones/:idRep/pantalla-rota', async ({ request }) => {
      await anotar(request)
      return new HttpResponse(null, { status: 204 })
    }),
```

- [ ] **Step 2: Pruebas del componente y del guardado (fallan)**

`src/modules/taller/formulario/PantallaRota.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { agrupados } from '../test/fabrica'
import { estadoInicial, reducir } from './estado'
import { PantallaRota } from './PantallaRota'

const glass = () => estadoInicial({
  modo: 'glass', idAsignacion: 'AG20261221_1', imei: '355400000000222', agrupados: agrupados(), solicitudes: [],
  incidencia: null, modeloTelefono: '13',
})

describe('PantallaRota', () => {
  it('«Pantalla rota» y dos botones sin marcar, sin «(opcional)» ni textos de ayuda', () => {
    render(<PantallaRota estado={glass()} dispatch={vi.fn()} />)
    const zona = screen.getByTestId('pantalla-rota')
    expect(zona).toHaveTextContent(/^Pantalla rotaRota en glassRota al abrir$/)
    expect(screen.getByRole('button', { name: 'Rota en glass' })).toHaveAttribute('aria-pressed', 'false')
    expect(screen.getByRole('button', { name: 'Rota al abrir' })).toHaveAttribute('aria-pressed', 'false')
  })

  it('un clic despacha la marca; el marcado sale pulsado con «×» y otro clic lo quita', async () => {
    const dispatch = vi.fn()
    const marcado = reducir(glass(), { tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' })
    render(<PantallaRota estado={marcado} dispatch={dispatch} />)
    const abrir = screen.getByRole('button', { name: 'Rota al abrir' })
    expect(abrir).toHaveAttribute('aria-pressed', 'true')
    expect(abrir).toHaveTextContent('×')
    await userEvent.click(abrir)
    expect(dispatch).toHaveBeenCalledWith({ tipo: 'MARCAR_PANTALLA_ROTA', valor: 'ABRIR' })
  })

  it('no se pinta fuera de glass', () => {
    const rep = estadoInicial({
      modo: 'nuevo', idAsignacion: 'A20261221_1', imei: '355400000000111', agrupados: agrupados(), solicitudes: [],
      incidencia: null, modeloTelefono: '13',
    })
    render(<PantallaRota estado={rep} dispatch={vi.fn()} />)
    expect(screen.queryByTestId('pantalla-rota')).not.toBeInTheDocument()
  })
})
```

En `FormularioReparacion.test.tsx`, dentro de `describe('FormularioReparacion — variante glass', …)`, añadir:

```tsx
  it('«Terminar» con «Rota al abrir» llama al PATCH de la asignación ANTES de completa', async () => {
    const { llamadas } = abrirGlass()
    await screen.findByTestId('fila-g')
    await userEvent.click(screen.getByRole('button', { name: 'Rota al abrir' }))
    const terminar = within(screen.getByTestId('zona-guardar')).getByRole('button')
    await userEvent.click(terminar)
    await userEvent.click(terminar)
    await waitFor(() => expect(escrituras(llamadas).map((l) => `${l.metodo} ${l.ruta}`)).toEqual([
      'PATCH /api/reparaciones/asignaciones/AG20260916_2/pantalla-rota',
      'POST /api/reparaciones/completa',
    ]))
    expect(escrituras(llamadas)[0].cuerpo).toEqual({ pantallaRota: 'ABRIR' })
  })

  it('sin marca, «Terminar» no llama al PATCH', async () => {
    const { llamadas } = abrirGlass()
    await screen.findByTestId('fila-g')
    const terminar = within(screen.getByTestId('zona-guardar')).getByRole('button')
    await userEvent.click(terminar)
    await userEvent.click(terminar)
    await waitFor(() => expect(escrituras(llamadas).map((l) => l.ruta)).toEqual(['/api/reparaciones/completa']))
  })
```

Y fuera, en el `describe` del formulario de reparación (el de `abrir()`), un caso:

```tsx
  it('el formulario de reparación no tiene «Pantalla rota»', async () => {
    abrir({ modeloTelefono: '13' })
    await screen.findByTestId('fila-bat')
    expect(screen.queryByTestId('pantalla-rota')).not.toBeInTheDocument()
  })
```

Para la edición, en el mismo fichero (usa `abrirEditar(escenario, idRep)` y `botonZona()`, que ya existen), un `describe` nuevo
tras `describe('FormularioReparacion — modo edición', …)`:

```tsx
describe('FormularioReparacion — edición de un glass: pantalla rota', () => {
  it('quitar la marca enseña «Guardar cambios» y manda el PATCH de la G con null', async () => {
    const { llamadas } = abrirEditar({ pantallaRota: { pantallaRota: 'GLASS', editable: true, idTecCargado: 7 } }, 'G20260916_5')
    const glass = await screen.findByRole('button', { name: 'Rota en glass' })
    expect(glass).toHaveAttribute('aria-pressed', 'true')
    expect(screen.queryByTestId('zona-guardar')).not.toBeInTheDocument()
    await userEvent.click(glass)
    await userEvent.click(botonZona())
    await userEvent.click(botonZona())
    await waitFor(() => expect(escrituras(llamadas).map((l) => `${l.metodo} ${l.ruta}`)).toEqual([
      'PATCH /api/reparaciones/G20260916_5/pantalla-rota',
    ]))
    expect(escrituras(llamadas)[0].cuerpo).toEqual({ pantallaRota: null })
  })

  it('un glass sin su asignación no enseña la línea', async () => {
    abrirEditar({ pantallaRota: { pantallaRota: null, editable: false, idTecCargado: null } }, 'G20260916_5')
    expect(await screen.findByRole('dialog', { name: 'Editar reparación — G20260916_5' })).toBeInTheDocument()
    await waitFor(() => expect(screen.queryByTestId('pantalla-rota')).not.toBeInTheDocument())
  })

  it('editar una reparación (R…) no pide la marca ni enseña la línea', async () => {
    const { llamadas } = abrirEditar()
    expect(await screen.findByRole('dialog', { name: 'Editar reparación — R20260916_5' })).toBeInTheDocument()
    expect(screen.queryByTestId('pantalla-rota')).not.toBeInTheDocument()
    expect(llamadas.some((l) => l.ruta.endsWith('/pantalla-rota'))).toBe(false)
  })
})
```

(Si el título del diálogo de un glass en edición no es «Editar reparación — G…», copiar el que use la prueba de edición de
glass que ya exista en el fichero; si `llamadas` solo registra escrituras, quitar la última comprobación del tercer caso: la
cubre `cargarEditar`, que solo pide la marca con `categoria === 'G'`.)

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/formulario`
Expected: FAIL (no existe `PantallaRota.tsx`, no hay PATCH).

- [ ] **Step 3: El componente**

`src/modules/taller/formulario/PantallaRota.tsx`:

```tsx
import type { Dispatch } from 'react'
import { cn } from '@/shared/lib/utils'
import type { AccionFormulario, EstadoFormulario, PantallaRota as Marca } from './estado'

type Props = { estado: EstadoFormulario; dispatch: Dispatch<AccionFormulario>; movil?: boolean }

const OPCIONES: { valor: Marca; texto: string }[] = [
  { valor: 'GLASS', texto: 'Rota en glass' },
  { valor: 'ABRIR', texto: 'Rota al abrir' },
]

/** «Pantalla rota» del formulario de glass (spec 2026-12-21-captura-taller): opcional, un clic marca, otro clic (o la «×»)
 *  quita. Sin textos de ayuda: a quién se carga lo decide el servidor. Solo en glass y en la edición de una G… con su
 *  asignación (`pantallaRotaVisible`). */
export function PantallaRota({ estado, dispatch, movil = false }: Props) {
  if (!estado.pantallaRotaVisible) return null
  const inerte = estado.guardado.enCurso
  return (
    <div data-testid="pantalla-rota"
      className={cn('flex items-center gap-3 border-b border-fila-sep bg-superficie px-3.5 py-2.5', movil && 'flex-col items-stretch gap-1.5')}>
      <span className={cn('text-[12px] font-bold whitespace-nowrap text-azul-gris', movil && 'text-[11.5px]')}>Pantalla rota</span>
      <div className={cn('flex gap-1.5', movil && 'grid grid-cols-2 gap-2')}>
        {OPCIONES.map(({ valor, texto }) => {
          const marcado = estado.pantallaRota === valor
          return (
            <button key={valor} type="button" aria-pressed={marcado} disabled={inerte}
              onClick={() => dispatch({ tipo: 'MARCAR_PANTALLA_ROTA', valor })}
              className={cn(
                'cursor-pointer border font-semibold disabled:cursor-default disabled:opacity-50',
                movil ? 'h-11 rounded-md text-[13.5px]' : 'h-[30px] rounded-[15px] px-3.5 text-[12px]',
                marcado ? 'border-azul-medio bg-azul-medio text-superficie' : 'border-gris-borde bg-superficie text-azul-medio hover:border-azul-medio',
              )}>
              {texto}
              {marcado && !movil && <span aria-hidden="true" className="ml-1.5 font-normal">×</span>}
            </button>
          )
        })}
      </div>
    </div>
  )
}
```

Nota: en móvil la «×» no sale (como en el prototipo aprobado); el primer test del componente usa el escritorio. Si el
nombre accesible del botón marcado incluye la «×» y el `getByRole({ name: 'Rota al abrir' })` falla, el `aria-hidden` ya lo
evita; no cambiar los textos.

- [ ] **Step 4: Pintarlo en escritorio y en móvil**

En `FormularioReparacion.tsx`, import `{ PantallaRota } from './PantallaRota'` y, justo antes de
`<OtrasAcciones estado={estado} dispatch={dispatch} onGuardarAccion={guardado.guardarAccion} />`:

```tsx
            <PantallaRota estado={estado} dispatch={dispatch} />
```

En `VistaMovilFormulario.tsx`, mismo import y, justo antes de `<OtrasAcciones …/>`:

```tsx
        <PantallaRota estado={estado} dispatch={dispatch} movil />
```

- [ ] **Step 5: El guardado**

En `useGuardado.ts`, import `useEditarPantallaRota, useMarcarPantallaRotaAsignacion` de `./api` y `pantallaRotaAlTerminar`
de `./estado`. En el cuerpo del hook, tras `const editarMut = useEditarReparacion()`:

```ts
  const marcarPantallaMut = useMarcarPantallaRotaAsignacion()
  const editarPantallaMut = useEditarPantallaRota()
```

En `terminar`, justo después de `dispatch({ tipo: 'INICIO_GUARDADO' })`:

```ts
    // «Pantalla rota» (spec 2026-12-21): primero, para que se guarde aunque luego `completa` no se llame (solo agotados).
    const marca = pantallaRotaAlTerminar(estado)
    if (marca !== null) {
      try {
        await marcarPantallaMut.mutateAsync({ idAsignacion, valor: marca })
      } catch (e) {
        dispatch({ tipo: 'FALLO_GUARDADO' })
        avisar(e, `No se pudo guardar la pantalla rota: ${mensajeDeError(e)}`)
        return
      }
    }
```

En `guardarCambios`, dentro del `try`, tras la línea de `plan.completaAcciones`:

```ts
      if (plan.pantallaRota) await editarPantallaMut.mutateAsync({ idRep, valor: plan.pantallaRota.valor })
```

- [ ] **Step 6: Ver que pasa**

Run: `npx tsc --noEmit && npx eslint src/modules/taller/formulario && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/formulario`
Expected: todo en verde, eslint sin errores.

- [ ] **Step 7: Suite entera y escritorio**

Run: `VITEST_MAX_WORKERS=3 npx vitest run` → solo `PedidosFiltros` (conocido) puede fallar.
Run: la prueba visual de escritorio local contra la referencia de `main` (`C:\Users\dev\Documents\capturas-escritorio\`,
la carpeta más reciente sacada de `main` con la versión en curso; si no la hay, sacarla de `origin/main` como en las versiones
anteriores) → 0 px de diferencia en todas (el formulario de glass no está entre las capturas; el de reparación no cambia).

- [ ] **Step 8: Commit**

```bash
git add src/modules/taller/formulario/PantallaRota.tsx src/modules/taller/formulario/PantallaRota.test.tsx \
  src/modules/taller/formulario/FormularioReparacion.tsx src/modules/taller/formulario/VistaMovilFormulario.tsx \
  src/modules/taller/formulario/useGuardado.ts src/modules/taller/formulario/test/handlers.ts \
  src/modules/taller/formulario/FormularioReparacion.test.tsx
git commit -m "feat(glass): linea «Pantalla rota» en el formulario de glass (escritorio y movil) y su guardado"
```

---

### Task 5: E2E de preprod, CHANGELOG y documentación

**Files:**
- Create: `tests/e2e/pantalla-rota.spec.ts` (web)
- Modify: `CHANGELOG.md` (web, «Sin publicar»)
- Modify (raíz, worktree `docs-captura-taller`): `docs/modulos/estadisticas.md` (§11, fila del subproyecto 2),
  `docs/modulos/` del formulario de glass si existe (buscar con `grep -ril "entrega a glass" docs/modulos`), spec («Estado»)

**Interfaces:**
- Consumes: las rutas de la Task 2 y la línea de la Task 4.

- [ ] **Step 1: E2E (solo contra preprod, con datos por API y limpieza)**

`tests/e2e/pantalla-rota.spec.ts`. Copiar **literalmente** de `tests/e2e/abrir-glass.spec.ts` (mismo `main`): los imports,
`test.describe.configure({ mode: 'serial' })`, `type RespuestaLote`, `let api`, `imeiSintetico`, `MODELOS`, `modeloDeSku`,
`beforeAll`, `modeloConOtro` y `entrar`. Cambiar `let creada` por una lista (`const creados: { imei: string; idGlass: string }[] = []`)
y escribir el resto así:

```ts
/**
 * «Pantalla rota» del formulario de glass (spec raíz 2026-12-21-captura-taller). ESCRIBE: con E2E_USER crea por la API Glass de
 * IMEIs sintéticos para TEC_USER; el técnico marca «Rota al abrir» y termina; luego, por la API y como supertécnico, se lee
 * desde la G…, se cambia y se quita. afterAll borra todo lo que cuelga de cada IMEI.
 */

/** Una Glass (sin Reparación) de un IMEI sintético para el técnico con la sesión abierta en `page`. */
async function crearGlass(page: Page): Promise<{ imei: string; idGlass: string; idTec: number }> {
  expect(api, 'sesión de API del supertécnico (beforeAll)').not.toBeNull()
  const idTec = await page.evaluate(() => (JSON.parse(localStorage.getItem('fsgr.sesion') ?? '{}') as { idTec?: number }).idTec)
  expect(typeof idTec, 'idTec del técnico en la sesión').toBe('number')
  const imei = imeiSintetico()
  const modelo = await modeloConOtro()
  const r = await api!.ctx.post('/api/asignaciones/lote', {
    headers: { ...api!.headers, 'Idempotency-Key': `e2e-pantalla-rota-${imei}` },
    data: {
      telefonos: [{ imei, modelo, idCli: null, clienteExplicito: false }],
      asignaciones: [{ imei, categoria: 'G', idTec, comentario: 'e2e pantalla rota', esChasis: false }],
    },
  })
  expect(r.status(), 'POST /api/asignaciones/lote').toBe(200)
  const gla = ((await r.json()) as RespuestaLote).creadas.find((c) => c.categoria === 'G')
  if (!gla) throw new Error(`El lote no creó la Glass del IMEI de prueba ${imei}`)
  creados.push({ imei, idGlass: gla.idRep })
  test.info().annotations.push({ type: 'e2e-creado', description: `${gla.idRep} / IMEI ${imei} / modelo ${modelo}` })
  return { imei, idGlass: gla.idRep, idTec: idTec as number }
}

const leerMarca = async (idRep: string) => {
  const r = await api!.ctx.get(`/api/reparaciones/${idRep}/pantalla-rota`, { headers: api!.headers })
  expect(r.status(), `GET /api/reparaciones/${idRep}/pantalla-rota`).toBe(200)
  return (await r.json()) as { pantallaRota: string | null; editable: boolean; idTecCargado: number | null }
}

const cambiarMarca = async (idRep: string, pantallaRota: 'GLASS' | 'ABRIR' | null) => {
  const r = await api!.ctx.patch(`/api/reparaciones/${idRep}/pantalla-rota`, { headers: api!.headers, data: { pantallaRota } })
  expect(r.status(), `PATCH /api/reparaciones/${idRep}/pantalla-rota ${pantallaRota}`).toBe(204)
}

/** Abre el formulario de su glass desde la pestaña Glass y añade una fila de glass. */
async function abrirFormularioGlass(page: Page, imei: string) {
  await page.goto('/reparaciones/pendientes/glass')
  await page.getByRole('row').filter({ hasText: imei }).getByRole('button', { name: 'Añadir reparación' }).click()
  const formulario = page.getByRole('dialog', { name: /— IMEI / })
  await expect(formulario.getByTestId('pantalla-rota')).toBeVisible()
  return formulario
}

test('marcar «Rota al abrir» al terminar; desde la edición se cambia y se quita', async ({ page }) => {
  credenciales('E2E_USER', 'E2E_PASS')
  const { usuario, clave } = credenciales('TEC_USER', 'TEC_PASS')
  await entrar(page, usuario, clave)
  const { imei, idGlass, idTec } = await crearGlass(page)

  const formulario = await abrirFormularioGlass(page, imei)
  await formulario.getByRole('button', { name: 'Rota al abrir' }).click()
  await expect(formulario.getByRole('button', { name: 'Rota al abrir' })).toHaveAttribute('aria-pressed', 'true')
  const terminar = formulario.getByTestId('zona-guardar').getByRole('button')
  await terminar.click()
  await terminar.click()
  await expect(formulario).toBeHidden()

  // La AG queda cerrada; su G… se busca por IMEI. Sin fila de glass no hay G: entonces se lee la AG por el histórico del IMEI.
  const hist = await api!.ctx.get(`/api/reparaciones/imei/${imei}`, { headers: api!.headers })
  expect(hist.status(), 'GET /api/reparaciones/imei').toBe(200)
  const g = ((await hist.json()) as { idRep: string }[]).find((r) => r.idRep.startsWith('G'))
  test.skip(!g, `Terminar sin filas de glass no crea G… (${idGlass}): la marca solo se comprueba con una G`)
  expect(await leerMarca(g!.idRep)).toEqual({ pantallaRota: 'ABRIR', editable: true, idTecCargado: null }) // sin entrega

  await cambiarMarca(g!.idRep, 'GLASS')
  expect(await leerMarca(g!.idRep)).toEqual({ pantallaRota: 'GLASS', editable: true, idTecCargado: idTec })
  await cambiarMarca(g!.idRep, null)
  expect(await leerMarca(g!.idRep)).toEqual({ pantallaRota: null, editable: true, idTecCargado: null })
})

test('móvil a 390 px: «Pantalla rota» sin desplazamiento lateral', async ({ browser }, testInfo) => {
  credenciales('E2E_USER', 'E2E_PASS')
  const { usuario, clave } = credenciales('TEC_USER', 'TEC_PASS')
  const ctx = await browser.newContext({ baseURL: testInfo.project.use.baseURL, viewport: { width: 390, height: 844 } })
  const page = await ctx.newPage()
  try {
    await entrar(page, usuario, clave)
    const { imei } = await crearGlass(page)
    const formulario = await abrirFormularioGlass(page, imei)
    await formulario.getByRole('button', { name: 'Rota en glass' }).click()
    expect(await page.evaluate(() => document.documentElement.scrollWidth), 'sin desplazamiento lateral').toBeLessThanOrEqual(390)
    await page.screenshot({ path: testInfo.outputPath('pantalla-rota-390.png'), fullPage: true })
    await formulario.getByRole('button', { name: 'Cerrar formulario' }).click()
  } finally {
    await ctx.close()
  }
})
```

**Antes de escribirlo, comprobar en la app** (preprod o local): (a) cómo se añade una fila de glass en el formulario y si
«Terminar asignación» sin filas crea una G… — si no la crea, añadir en el primer test, antes de marcar, la fila de glass con
los mismos clics que use el E2E de glass que ya exista (`grep -l "fila-g" tests/e2e`) y quitar el `test.skip`; (b) el nombre
del botón de la fila en la pestaña Glass y el título del diálogo (`abrir-glass.spec.ts` usa «Añadir reparación» y
`/^Nueva reparación — IMEI /` para la reparación normal).

`afterAll`: el de `abrir-glass.spec.ts` recorriendo `creados` (para cada uno: `DELETE /api/reparaciones/asignaciones/{idGlass}`
si sigue abierta, `DELETE` de cada reparación del IMEI y `DELETE /api/telefonos/{imei}`).

Se ejecuta **solo** contra preprod en el turno de la versión (`E2E_BASE_URL` de `~/.env.e2e`), nunca en producción.

Run (en el turno de preprod): `npx playwright test tests/e2e/pantalla-rota.spec.ts`
Expected: 2 passed; el IMEI sintético borrado en `afterAll`.

- [ ] **Step 2: CHANGELOG de la web**

En `CHANGELOG.md`, bajo `## [Sin publicar]` (crear la cabecera si no está):

```markdown
### Añadido
- Formulario de glass: línea «Pantalla rota» con «Rota en glass» y «Rota al abrir», opcional. Se guarda en la asignación
  de glass al terminar y se puede cambiar al editar ese glass desde Historial. «Rota al abrir» se carga a quien entregó el
  teléfono a glass. El formulario de reparación no cambia.
```

- [ ] **Step 3: Documentación del módulo (raíz)**

En `docs/modulos/estadisticas.md`, §11 «Lo que viene», fila 2: cambiar «Qué añade» por
«Hecho en rama: «Pantalla rota» (Rota en glass / Rota al abrir) en el formulario de glass; se guarda en la asignación de glass.
Descartados: motivo en la fila Pantalla, «pendiente de pantalla», «otro» de una lista (spec 2026-12-21-captura-taller)».
Si hay doc de módulo del taller/formulario de glass, añadir un párrafo «Pantalla rota» con lo mismo y un enlace al spec.
En el spec, añadir arriba una línea «Estado: en rama (servidor `<sha>`, web `<sha>`), sin número».

- [ ] **Step 4: Commits**

```bash
# web
git add tests/e2e/pantalla-rota.spec.ts CHANGELOG.md && git commit -m "test(e2e): pantalla rota en glass; CHANGELOG"
# raíz (wt/docs-captura-taller)
git add docs && git commit -m "docs(estadisticas): subproyecto 2 en rama; doc de modulo"
```

- [ ] **Step 5: Revisión final y aviso**

- Revisión final de toda la rama (servidor + web) contra el spec.
- Avisar a la sesión de la **Carga por puntos** de que existe la marca (`Reparacion.PANTALLA_ROTA`/`PANTALLA_ROTA_TEC` en filas
  `AG…`) y de que no cambia puntos.
- Apuntar en `Apuntes/versiones.md` los commits y pedir a Imad número y turno de preprod. **Sin merge, push ni tags sin su OK.**
