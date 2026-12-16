# Cambiar el tipo de una asignación: reparación ↔ glass (1.7.0) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que en Asignaciones se pueda pasar una asignación abierta de reparación (`A…`) a glass (`AG…`) y al revés desde un desplegable en la columna Tipo, sin borrarla y crearla otra vez, conservando fecha, técnico, comentario, urgente, chasis y borrador.

**Architecture:** Servidor Spring (`gestion-reparaciones-servidor`) y web React/TS (`gestion-reparaciones-web`), repos anidados en la raíz. El tipo va en el prefijo del ID, así que el servidor, en una transacción, crea la asignación del otro tipo con los mismos datos, le pasa el borrador y las filas de `Reparacion_componente` y borra la vieja (`ReparacionDAO.cambiarTipoAsignacion`). Las reglas de bloqueo son una clase pura (`CambioTipo`). La web pinta la columna Tipo con `ComboNavy` en un aspecto nuevo (`'tipo'`, la píldora del tipo con flecha), calcula el motivo del bloqueo con lo que trae la fila (`motivoNoCambiaTipo`) y escribe con el aviso con «Deshacer» de la página.

**Tech Stack:** Java 17 + Maven (Bash), Spring Boot 3.3, JUnit 5 + Mockito; React 19 + TanStack Query + Vitest + MSW, Playwright para la E2E (npm desde PowerShell).

**Spec:** [docs/superpowers/specs/2026-12-14-cambiar-tipo-asignacion-design.md](../specs/2026-12-14-cambiar-tipo-asignacion-design.md) · prototipo [assets/2026-12-14-cambiar-tipo-asignacion-prototipo.html](../specs/assets/2026-12-14-cambiar-tipo-asignacion-prototipo.html)

## Global Constraints

- Solo asignaciones **abiertas** `A…` (sin `AG`/`AP`) y `AG…`. Nunca pulido. Nunca trabajos cerrados.
- Bloqueos, **en este orden**, con estos textos exactos (servidor y web iguales):
  1. `Está «por cerrar»: el técnico ya lo dio por terminado.`
  2. `Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.` (solicitud = `ES_SOLICITUD = 1` y `ESTADO_SOLICITUD <> 'RECHAZADA'`; en la web, `esSolicitud > 0`)
  3. `La glass ya está entregada.` (solo origen glass: `ENTREGADO_AT` o `ID_REP_ABRIR` no nulos; en la web, `entregadoAt`)
  4. `Este móvil ya tiene una glass abierta.` (origen reparación) / `Este móvil ya tiene una reparación abierta.` (origen glass)
  5. `Viene de una incidencia de <ID_REP_ANTERIOR>: su tipo lo marca el trabajo original.`
- Se conservan `IMEI`, `ID_TEC`, `ID_TEC_ASIGNA`, `FECHA_ASIG` (la original), `COMENTARIO_ASIGNACION`, `URGENTE` y `ES_CHASIS` **tal cual** (en glass queda dormido). Se mueven al ID nuevo `Reparacion_borrador` y `Reparacion_componente`. No se toca el estado del teléfono ni la urgencia de otras filas.
- Otros errores: pulido, cerrada o inexistente → 404 `Recurso no encontrado: <id>`; mismo tipo → 409 `Ya es reparación` / `Ya es glass`; `updatedAt` que no cuadra → 409 `Dato modificado por otro usuario`; tipo nulo o `PULIDO` en el cuerpo → 422 `Tipo no válido`.
- Endpoint `PATCH /api/reparaciones/asignaciones/{idRep}/tipo`, rol `LOGISTICA`, cuerpo `{ tipo, updatedAt }`, respuesta `{ idRep }` con el ID nuevo. Log `CAMBIAR_TIPO_ASIGNACION` con `ID_REP: <viejo> → <nuevo>, IMEI: <imei>, TECNICO: <nombre>` y `, CHASIS: true` si lleva la marca.
- Web: aspecto **píldora del tipo con flecha** (decisión de Imad), aviso `«<viejo> pasada a glass: ahora es <nuevo>»` / `«… pasada a reparación: …»`, Deshacer = otro cambio de tipo. Sin pintado optimista. Pulido y sin `LOGISTICA`: la píldora de siempre.
- Móvil: sin anchos fijos nuevos de CSS. La columna Tipo sube su `size` de 90 a **110** (como Técnico), que es tamaño de columna de TanStack, no CSS.
- Versión **1.7.0** (reservada en `C:/Users/dev/Documents/Apuntes/versiones.md`): `package.json` de la web a `1.7.0`. El servidor no lleva número en el `pom.xml` (`1.0-SNAPSHOT`): solo el tag.
- Ramas: `dev_cambiar_tipo` en servidor y web, en worktrees nuevos desde `origin/main`: `C:/Users/dev/Documents/wt/servidor-cambiar-tipo` y `C:/Users/dev/Documents/wt/web-cambiar-tipo`. Raíz: worktree ya creado `C:/Users/dev/Documents/wt/docs-cambiar-tipo` (rama `docs_cambiar_tipo`). **No tocar** el checkout principal `C:/Users/dev/Documents/ProgramaReparaciones` ni las ramas de otras sesiones.
- La 1.6.0 (móvil, fase 0) aún no está en `main`. Esta rama sale de `main`. Cuando la 1.6.0 entre, se mergea `main` en `dev_cambiar_tipo` y se pasa su prueba visual de escritorio (Task 9).
- Commits **sin** `Co-Authored-By`. `git add` con rutas concretas. Nada de merge, push, tags ni preprod sin confirmación de Imad.
- Maven desde **Bash**. npm desde **PowerShell con `C:` mayúscula** (`Set-Location "C:\Users\dev\Documents\wt\web-cambiar-tipo"`).
- Datos de tests inventados (repos públicos).

---

### Task 0: Worktrees y línea base

- [ ] **Step 1: Crear los worktrees** (Bash):

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q && git worktree add -b dev_cambiar_tipo ../../wt/servidor-cambiar-tipo origin/main
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q && git worktree add -b dev_cambiar_tipo ../../wt/web-cambiar-tipo origin/main
```

Expected: `Preparing worktree (new branch 'dev_cambiar_tipo')` dos veces.

- [ ] **Step 2: Línea base del servidor** (Bash): `cd /c/Users/dev/Documents/wt/servidor-cambiar-tipo && mvn -q test`
Expected: `BUILD SUCCESS`. Si algo falla, parar y avisar.

- [ ] **Step 3: Línea base de la web** (PowerShell):

```powershell
Set-Location "C:\Users\dev\Documents\wt\web-cambiar-tipo"; npm ci; npm run check
```

Expected: lint y typecheck limpios; Vitest con el único fallo preexistente conocido (`PedidosFiltros` «<2 caracteres»). Apuntar el número de tests. Cualquier otro fallo: parar y avisar.

---

### Task 1: Servidor · reglas puras `CambioTipo`

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/service/CambioTipo.java`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/service/CambioTipoTest.java`

**Interfaces:**
- Consumes: `com.reparaciones.servidor.service.TipoTrabajo` (enum `REPARACION, GLASS, PULIDO`; `TipoTrabajo.desde(String)`).
- Produces:
  - `public record CambioTipo.Estado(TipoTrabajo origen, boolean porCerrar, int solicitudesVivas, boolean glassEntregada, String idRepAnterior, boolean otraDelDestinoAbierta)`
  - `public static String CambioTipo.motivo(Estado e)` → `null` si se deja.
  - `public static String CambioTipo.prefijo(TipoTrabajo t)` → `"A"` / `"AG"`; `PULIDO` lanza `IllegalArgumentException`.
  - Constantes `POR_CERRAR`, `SOLICITUD`, `ENTREGADA`, `YA_HAY_GLASS`, `YA_HAY_REPARACION` (los textos de Global Constraints).

- [ ] **Step 1: Test que falla.** Crear `CambioTipoTest.java`:

```java
package com.reparaciones.servidor.service;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

/** 1.7.0: por qué una asignación abierta no puede cambiar de tipo (spec 2026-12-14-cambiar-tipo-asignacion, «La regla»). */
class CambioTipoTest {

    private static CambioTipo.Estado limpia(TipoTrabajo origen) {
        return new CambioTipo.Estado(origen, false, 0, false, null, false);
    }

    @Test void unaLimpiaSeDejaEnLosDosSentidos() {
        assertNull(CambioTipo.motivo(limpia(TipoTrabajo.REPARACION)));
        assertNull(CambioTipo.motivo(limpia(TipoTrabajo.GLASS)));
    }

    @Test void cadaBloqueoConSuTexto() {
        assertEquals("Está «por cerrar»: el técnico ya lo dio por terminado.",
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.REPARACION, true, 0, false, null, false)));
        assertEquals("Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.",
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.REPARACION, false, 2, false, null, false)));
        assertEquals("La glass ya está entregada.",
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.GLASS, false, 0, true, null, false)));
        assertEquals("Este móvil ya tiene una glass abierta.",
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.REPARACION, false, 0, false, null, true)));
        assertEquals("Este móvil ya tiene una reparación abierta.",
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.GLASS, false, 0, false, null, true)));
        assertEquals("Viene de una incidencia de R20261201_3: su tipo lo marca el trabajo original.",
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.REPARACION, false, 0, false, "R20261201_3", false)));
    }

    @Test void laEntregaSoloCuentaEnUnaGlass() {
        assertNull(CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.REPARACION, false, 0, true, null, false)));
    }

    @Test void conVariosGanaElPrimeroDelOrden() {
        assertEquals(CambioTipo.POR_CERRAR,
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.GLASS, true, 1, true, "G20261201_1", true)));
        assertEquals(CambioTipo.SOLICITUD,
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.GLASS, false, 1, true, "G20261201_1", true)));
        assertEquals(CambioTipo.ENTREGADA,
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.GLASS, false, 0, true, "G20261201_1", true)));
        assertEquals(CambioTipo.YA_HAY_REPARACION,
                CambioTipo.motivo(new CambioTipo.Estado(TipoTrabajo.GLASS, false, 0, false, "G20261201_1", true)));
    }

    @Test void prefijoDelIdNuevo() {
        assertEquals("A", CambioTipo.prefijo(TipoTrabajo.REPARACION));
        assertEquals("AG", CambioTipo.prefijo(TipoTrabajo.GLASS));
        assertThrows(IllegalArgumentException.class, () -> CambioTipo.prefijo(TipoTrabajo.PULIDO));
    }
}
```

- [ ] **Step 2: Ver que falla** (Bash): `cd /c/Users/dev/Documents/wt/servidor-cambiar-tipo && mvn -q test -Dtest=CambioTipoTest`
Expected: error de compilación, `cannot find symbol … CambioTipo`.

- [ ] **Step 3: Implementar.** Crear `CambioTipo.java`:

```java
package com.reparaciones.servidor.service;

/**
 * 1.7.0 (spec 2026-12-14-cambiar-tipo-asignacion): por qué una asignación abierta NO puede cambiar de tipo
 * (reparación ↔ glass). Pura, sin BD: el DAO le pasa lo que lee con la fila bloqueada. Mismo orden y mismos textos que
 * {@code motivoNoCambiaTipo} de la web (asignaciones/cambioTipo.ts).
 */
public final class CambioTipo {

    private CambioTipo() {}

    public static final String POR_CERRAR = "Está «por cerrar»: el técnico ya lo dio por terminado.";
    public static final String SOLICITUD = "Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.";
    public static final String ENTREGADA = "La glass ya está entregada.";
    public static final String YA_HAY_GLASS = "Este móvil ya tiene una glass abierta.";
    public static final String YA_HAY_REPARACION = "Este móvil ya tiene una reparación abierta.";

    /**
     * Lo que decide, leído con la fila bloqueada.
     * @param solicitudesVivas filas de Reparacion_componente con ES_SOLICITUD = 1 y no rechazadas
     * @param glassEntregada   ENTREGADO_AT o ID_REP_ABRIR no nulos (solo cuenta si el origen es glass)
     * @param otraDelDestinoAbierta el móvil ya tiene abierta otra asignación del tipo de destino
     */
    public record Estado(TipoTrabajo origen, boolean porCerrar, int solicitudesVivas, boolean glassEntregada,
                         String idRepAnterior, boolean otraDelDestinoAbierta) {}

    /** {@code null} = se deja cambiar. Con varios motivos, gana el primero del orden de la spec. */
    public static String motivo(Estado e) {
        if (e.porCerrar()) return POR_CERRAR;
        if (e.solicitudesVivas() > 0) return SOLICITUD;
        if (e.origen() == TipoTrabajo.GLASS && e.glassEntregada()) return ENTREGADA;
        if (e.otraDelDestinoAbierta()) return e.origen() == TipoTrabajo.REPARACION ? YA_HAY_GLASS : YA_HAY_REPARACION;
        if (e.idRepAnterior() != null)
            return "Viene de una incidencia de " + e.idRepAnterior() + ": su tipo lo marca el trabajo original.";
        return null;
    }

    /** Prefijo del ID de una asignación abierta del tipo dado (el de {@code ReparacionDAO.nextId}). */
    public static String prefijo(TipoTrabajo t) {
        return switch (t) {
            case REPARACION -> "A";
            case GLASS -> "AG";
            case PULIDO -> throw new IllegalArgumentException("Un pulido no cambia de tipo");
        };
    }
}
```

- [ ] **Step 4: Ver que pasa** (Bash): `mvn -q test -Dtest=CambioTipoTest`
Expected: `BUILD SUCCESS`, 5 tests.

- [ ] **Step 5: Commit** (Bash):

```bash
git add src/main/java/com/reparaciones/servidor/service/CambioTipo.java src/test/java/com/reparaciones/servidor/service/CambioTipoTest.java
git commit -m "feat(asignaciones): reglas de cuando una asignacion puede cambiar de tipo (1.7.0)"
```

---

### Task 2: Servidor · `ReparacionDAO.cambiarTipoAsignacion`

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java` (añadir el bloque detrás de `actualizarAsignacion`, ~línea 714; import de `CambioTipo` y `TipoTrabajo`)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/dao/ReparacionDAOCambiarTipoTest.java`

**Interfaces:**
- Consumes: `CambioTipo.Estado`, `CambioTipo.motivo`, `CambioTipo.prefijo` (Task 1); `TipoTrabajo.desde`; el privado `nextId(String)` del DAO.
- Produces:
  - `public record ReparacionDAO.CambioTipoHecho(String idNuevo, String imei, int idTec, boolean esChasis)`
  - `record ReparacionDAO.AsignacionParaCambio(String idRep, String imei, int idTec, Integer idTecAsigna, String idRepAnterior, LocalDateTime fechaAsig, String comentario, boolean urgente, boolean esChasis, boolean porCerrar, boolean entregada, LocalDateTime updatedAt)` (package-private: lo construye el test)
  - `@Transactional public CambioTipoHecho cambiarTipoAsignacion(String idRep, TipoTrabajo destino, LocalDateTime updatedAt)`
  - Constantes package-private `SQL_ASIG_PARA_CAMBIO`, `SQL_SOLICITUDES_VIVAS`, `SQL_GLASS_ABIERTAS_IMEI`, `SQL_REPARACIONES_ABIERTAS_IMEI`, `SQL_INSERTAR_CAMBIO`.

> El proyecto no tiene BD de test: los DAO se prueban con `JdbcTemplate` mockeado (ver `ReparacionDAOEliminarAsignacionTest`). El SQL real se comprueba en preprod (Task 8).

- [ ] **Step 1: Tests que fallan.** Crear `ReparacionDAOCambiarTipoTest.java`:

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.service.TipoTrabajo;
import org.junit.jupiter.api.Test;
import org.mockito.InOrder;
import org.springframework.http.HttpStatus;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.web.server.ResponseStatusException;

import java.sql.Timestamp;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** 1.7.0: cambiar el tipo crea la del otro tipo con los mismos datos, le pasa lo que colgaba y borra la vieja. */
class ReparacionDAOCambiarTipoTest {

    private static final String IMEI = "350000000000011";
    private static final String HOY = LocalDate.now(ZoneId.of("Europe/Madrid")).format(DateTimeFormatter.ofPattern("yyyyMMdd"));
    private static final LocalDateTime FECHA = LocalDateTime.of(2026, 12, 14, 9, 5, 0);
    private static final LocalDateTime UPD = LocalDateTime.of(2026, 12, 14, 9, 30, 0);

    private static ReparacionDAO.AsignacionParaCambio asig(String idRep, boolean chasis) {
        return new ReparacionDAO.AsignacionParaCambio(idRep, IMEI, 4, 3, null, FECHA, "Pantalla rota", true, chasis,
                false, false, UPD);
    }

    private static ReparacionDAO.AsignacionParaCambio con(ReparacionDAO.AsignacionParaCambio a, boolean porCerrar,
                                                          boolean entregada, String anterior) {
        return new ReparacionDAO.AsignacionParaCambio(a.idRep(), a.imei(), a.idTec(), a.idTecAsigna(), anterior,
                a.fechaAsig(), a.comentario(), a.urgente(), a.esChasis(), porCerrar, entregada, a.updatedAt());
    }

    /** JdbcTemplate que devuelve la fila bloqueada, las solicitudes vivas, las del otro tipo abiertas y el siguiente nº del día. */
    @SuppressWarnings("unchecked")
    private static JdbcTemplate jdbc(List<ReparacionDAO.AsignacionParaCambio> filas, int solicitudes, int otras, int siguiente) {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        String id = filas.isEmpty() ? "A" + HOY + "_1" : filas.get(0).idRep();
        when(jdbc.query(eq(ReparacionDAO.SQL_ASIG_PARA_CAMBIO), any(RowMapper.class), eq(id))).thenReturn((List) filas);
        when(jdbc.queryForObject(eq(ReparacionDAO.SQL_SOLICITUDES_VIVAS), eq(Integer.class), eq(id))).thenReturn(solicitudes);
        when(jdbc.queryForObject(eq(ReparacionDAO.SQL_GLASS_ABIERTAS_IMEI), eq(Integer.class), eq(IMEI))).thenReturn(otras);
        when(jdbc.queryForObject(eq(ReparacionDAO.SQL_REPARACIONES_ABIERTAS_IMEI), eq(Integer.class), eq(IMEI))).thenReturn(otras);
        when(jdbc.queryForObject(startsWith("SELECT COALESCE(MAX"), eq(Integer.class), anyString())).thenReturn(siguiente);
        return jdbc;
    }

    private static ReparacionDAO dao(JdbcTemplate jdbc) {
        return new ReparacionDAO(jdbc, mock(BorradorDAO.class), mock(MovimientoDAO.class));
    }

    @Test void reparacionAGlassCopiaLosDatosMueveLoQueCuelgaYBorraLaVieja() {
        String viejo = "A" + HOY + "_1", nuevo = "AG" + HOY + "_4";
        JdbcTemplate jdbc = jdbc(List.of(asig(viejo, true)), 0, 0, 4);

        ReparacionDAO.CambioTipoHecho hecho = dao(jdbc).cambiarTipoAsignacion(viejo, TipoTrabajo.GLASS, UPD);

        assertEquals(new ReparacionDAO.CambioTipoHecho(nuevo, IMEI, 4, true), hecho);
        InOrder orden = inOrder(jdbc);
        // Fecha original, mismo técnico y asignador, comentario, urgente y la marca de chasis tal cual (dormida en la glass).
        orden.verify(jdbc).update(ReparacionDAO.SQL_INSERTAR_CAMBIO, nuevo, IMEI, 4, 3, Timestamp.valueOf(FECHA),
                "Pantalla rota", true, true);
        orden.verify(jdbc).update("UPDATE Reparacion_borrador SET ID_REP = ? WHERE ID_REP = ?", nuevo, viejo);
        orden.verify(jdbc).update("UPDATE Reparacion_componente SET ID_REP = ? WHERE ID_REP = ?", nuevo, viejo);
        orden.verify(jdbc).update("DELETE FROM Reparacion WHERE ID_REP = ?", viejo);
        // El siguiente número se pide con el prefijo de destino.
        verify(jdbc).queryForObject(startsWith("SELECT COALESCE(MAX"), eq(Integer.class), eq("AG" + HOY + "_%"));
        // Busca la glass abierta del móvil, no la reparación.
        verify(jdbc).queryForObject(ReparacionDAO.SQL_GLASS_ABIERTAS_IMEI, Integer.class, IMEI);
        verify(jdbc, never()).queryForObject(eq(ReparacionDAO.SQL_REPARACIONES_ABIERTAS_IMEI), eq(Integer.class), any());
    }

    @Test void glassAReparacionConElPrefijoA() {
        String viejo = "AG" + HOY + "_2", nuevo = "A" + HOY + "_8";
        JdbcTemplate jdbc = jdbc(List.of(asig(viejo, true)), 0, 0, 8);

        ReparacionDAO.CambioTipoHecho hecho = dao(jdbc).cambiarTipoAsignacion(viejo, TipoTrabajo.REPARACION, UPD);

        assertEquals(nuevo, hecho.idNuevo());
        // La marca de chasis vuelve con la reparación: «reversible en ambos sentidos siempre».
        verify(jdbc).update(ReparacionDAO.SQL_INSERTAR_CAMBIO, nuevo, IMEI, 4, 3, Timestamp.valueOf(FECHA),
                "Pantalla rota", true, true);
        verify(jdbc).queryForObject(ReparacionDAO.SQL_REPARACIONES_ABIERTAS_IMEI, Integer.class, IMEI);
    }

    private static void sinEscribir(JdbcTemplate jdbc) {
        verify(jdbc, never()).update(anyString(), any(Object[].class));
    }

    @Test void inexistenteOCerradaEs404() {
        JdbcTemplate jdbc = jdbc(List.of(), 0, 0, 1);
        ResponseStatusException e = assertThrows(ResponseStatusException.class,
                () -> dao(jdbc).cambiarTipoAsignacion("A" + HOY + "_1", TipoTrabajo.GLASS, UPD));
        assertEquals(HttpStatus.NOT_FOUND, e.getStatusCode());
        assertEquals("Recurso no encontrado: A" + HOY + "_1", e.getReason());
        sinEscribir(jdbc);
    }

    @Test void unPulidoEs404() {
        String id = "AP" + HOY + "_1";
        JdbcTemplate jdbc = jdbc(List.of(asig(id, false)), 0, 0, 1);
        ResponseStatusException e = assertThrows(ResponseStatusException.class,
                () -> dao(jdbc).cambiarTipoAsignacion(id, TipoTrabajo.GLASS, UPD));
        assertEquals(HttpStatus.NOT_FOUND, e.getStatusCode());
        sinEscribir(jdbc);
    }

    @Test void alMismoTipoEs409() {
        String id = "AG" + HOY + "_1";
        JdbcTemplate jdbc = jdbc(List.of(asig(id, false)), 0, 0, 1);
        ResponseStatusException e = assertThrows(ResponseStatusException.class,
                () -> dao(jdbc).cambiarTipoAsignacion(id, TipoTrabajo.GLASS, UPD));
        assertEquals(HttpStatus.CONFLICT, e.getStatusCode());
        assertEquals("Ya es glass", e.getReason());
        sinEscribir(jdbc);
    }

    @Test void updatedAtViejoEs409() {
        String id = "A" + HOY + "_1";
        JdbcTemplate jdbc = jdbc(List.of(asig(id, false)), 0, 0, 1);
        ResponseStatusException e = assertThrows(ResponseStatusException.class,
                () -> dao(jdbc).cambiarTipoAsignacion(id, TipoTrabajo.GLASS, UPD.minusMinutes(1)));
        assertEquals(HttpStatus.CONFLICT, e.getStatusCode());
        assertEquals("Dato modificado por otro usuario", e.getReason());
        sinEscribir(jdbc);
    }

    @Test void cadaBloqueoEs409ConSuMotivoYNoEscribe() {
        String a = "A" + HOY + "_1", ag = "AG" + HOY + "_1";
        record Caso(ReparacionDAO.AsignacionParaCambio fila, TipoTrabajo destino, int solicitudes, int otras, String motivo) {}
        List<Caso> casos = List.of(
                new Caso(con(asig(a, false), true, false, null), TipoTrabajo.GLASS, 0, 0,
                        "Está «por cerrar»: el técnico ya lo dio por terminado."),
                new Caso(asig(a, false), TipoTrabajo.GLASS, 1, 0,
                        "Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes."),
                new Caso(con(asig(ag, false), false, true, null), TipoTrabajo.REPARACION, 0, 0, "La glass ya está entregada."),
                new Caso(asig(a, false), TipoTrabajo.GLASS, 0, 1, "Este móvil ya tiene una glass abierta."),
                new Caso(asig(ag, false), TipoTrabajo.REPARACION, 0, 1, "Este móvil ya tiene una reparación abierta."),
                new Caso(con(asig(a, false), false, false, "R20261201_3"), TipoTrabajo.GLASS, 0, 0,
                        "Viene de una incidencia de R20261201_3: su tipo lo marca el trabajo original."));
        for (Caso c : casos) {
            JdbcTemplate jdbc = jdbc(List.of(c.fila()), c.solicitudes(), c.otras(), 9);
            ResponseStatusException e = assertThrows(ResponseStatusException.class,
                    () -> dao(jdbc).cambiarTipoAsignacion(c.fila().idRep(), c.destino(), UPD), c.motivo());
            assertEquals(HttpStatus.CONFLICT, e.getStatusCode(), c.motivo());
            assertEquals(c.motivo(), e.getReason());
            sinEscribir(jdbc);
        }
    }
}
```

- [ ] **Step 2: Ver que fallan** (Bash): `mvn -q test -Dtest=ReparacionDAOCambiarTipoTest`
Expected: error de compilación (`AsignacionParaCambio`, `cambiarTipoAsignacion` no existen).

- [ ] **Step 3: Implementar.** En `ReparacionDAO.java`, añadir los imports:

```java
import com.reparaciones.servidor.service.CambioTipo;
import com.reparaciones.servidor.service.TipoTrabajo;
```

y, justo después del método `actualizarAsignacion` (termina en `borradorDao.eliminar(idRep); … }` ~línea 714), este bloque:

```java
    // ── 1.7.0: cambiar el tipo de una asignación abierta (reparación ↔ glass) ─────────────────────────────────────

    /** Lo que el controlador necesita para el log. */
    public record CambioTipoHecho(String idNuevo, String imei, int idTec, boolean esChasis) {}

    /** La asignación abierta, leída con la fila bloqueada (package-private: lo construye el test). */
    record AsignacionParaCambio(String idRep, String imei, int idTec, Integer idTecAsigna, String idRepAnterior,
                                LocalDateTime fechaAsig, String comentario, boolean urgente, boolean esChasis,
                                boolean porCerrar, boolean entregada, LocalDateTime updatedAt) {}

    static final String SQL_ASIG_PARA_CAMBIO =
            "SELECT ID_REP, IMEI, ID_TEC, ID_TEC_ASIGNA, ID_REP_ANTERIOR, FECHA_ASIG, COMENTARIO_ASIGNACION, URGENTE, ES_CHASIS," +
            " POR_CERRAR, (ENTREGADO_AT IS NOT NULL OR ID_REP_ABRIR IS NOT NULL) AS ENTREGADA, UPDATED_AT" +
            " FROM Reparacion WHERE ID_REP = ? AND FECHA_FIN IS NULL FOR UPDATE";
    static final String SQL_SOLICITUDES_VIVAS =
            "SELECT COUNT(*) FROM Reparacion_componente WHERE ID_REP = ? AND ES_SOLICITUD = 1 AND ESTADO_SOLICITUD <> 'RECHAZADA'";
    static final String SQL_GLASS_ABIERTAS_IMEI =
            "SELECT COUNT(*) FROM Reparacion WHERE IMEI = ? AND ID_REP LIKE 'AG%' AND FECHA_FIN IS NULL";
    static final String SQL_REPARACIONES_ABIERTAS_IMEI =
            "SELECT COUNT(*) FROM Reparacion WHERE IMEI = ? AND ID_REP LIKE 'A%' AND ID_REP NOT LIKE 'AG%'" +
            " AND ID_REP NOT LIKE 'AP%' AND FECHA_FIN IS NULL";
    static final String SQL_INSERTAR_CAMBIO =
            "INSERT INTO Reparacion (ID_REP, IMEI, ID_TEC, ID_TEC_ASIGNA, FECHA_ASIG, COMENTARIO_ASIGNACION, URGENTE, ES_CHASIS)" +
            " VALUES (?,?,?,?,?,?,?,?)";

    private static final RowMapper<AsignacionParaCambio> PARA_CAMBIO_MAPPER = (rs, i) -> new AsignacionParaCambio(
            rs.getString("ID_REP"), rs.getString("IMEI"), rs.getInt("ID_TEC"), (Integer) rs.getObject("ID_TEC_ASIGNA"),
            rs.getString("ID_REP_ANTERIOR"), rs.getTimestamp("FECHA_ASIG").toLocalDateTime(),
            rs.getString("COMENTARIO_ASIGNACION"), rs.getBoolean("URGENTE"), rs.getBoolean("ES_CHASIS"),
            rs.getBoolean("POR_CERRAR"), rs.getBoolean("ENTREGADA"), rs.getTimestamp("UPDATED_AT").toLocalDateTime());

    /**
     * Spec 2026-12-14-cambiar-tipo-asignacion. El tipo va en el prefijo del ID, así que no se renombra la clave (las claves
     * ajenas no tienen ON UPDATE CASCADE): con la fila bloqueada se crea la del otro tipo con los mismos datos (fecha
     * original incluida, y ES_CHASIS tal cual: en una glass no cuenta y vuelve si pasa otra vez a reparación), se le pasan
     * el borrador y las filas de Reparacion_componente (solo quedan rechazadas o servidas: las vivas bloquean) y se borra
     * la vieja. No toca el teléfono ni la urgencia: no es una asignación nueva.
     */
    @Transactional
    public CambioTipoHecho cambiarTipoAsignacion(String idRep, TipoTrabajo destino, LocalDateTime updatedAt) {
        List<AsignacionParaCambio> filas = jdbc.query(SQL_ASIG_PARA_CAMBIO, PARA_CAMBIO_MAPPER, idRep);
        TipoTrabajo origen = TipoTrabajo.desde(idRep);
        if (filas.isEmpty() || !idRep.startsWith("A") || origen == TipoTrabajo.PULIDO) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Recurso no encontrado: " + idRep);
        }
        AsignacionParaCambio a = filas.get(0);
        if (origen == destino) {
            throw new ResponseStatusException(HttpStatus.CONFLICT,
                    destino == TipoTrabajo.GLASS ? "Ya es glass" : "Ya es reparación");
        }
        if (updatedAt == null
                || !a.updatedAt().truncatedTo(ChronoUnit.SECONDS).equals(updatedAt.truncatedTo(ChronoUnit.SECONDS))) {
            throw new ResponseStatusException(HttpStatus.CONFLICT, "Dato modificado por otro usuario");
        }
        Integer solicitudes = jdbc.queryForObject(SQL_SOLICITUDES_VIVAS, Integer.class, idRep);
        Integer otras = jdbc.queryForObject(
                destino == TipoTrabajo.GLASS ? SQL_GLASS_ABIERTAS_IMEI : SQL_REPARACIONES_ABIERTAS_IMEI, Integer.class, a.imei());
        String motivo = CambioTipo.motivo(new CambioTipo.Estado(origen, a.porCerrar(),
                solicitudes == null ? 0 : solicitudes, a.entregada(), a.idRepAnterior(), otras != null && otras > 0));
        if (motivo != null) throw new ResponseStatusException(HttpStatus.CONFLICT, motivo);

        String idNuevo = nextId(CambioTipo.prefijo(destino));
        jdbc.update(SQL_INSERTAR_CAMBIO, idNuevo, a.imei(), a.idTec(), a.idTecAsigna(), Timestamp.valueOf(a.fechaAsig()),
                a.comentario(), a.urgente(), a.esChasis());
        jdbc.update("UPDATE Reparacion_borrador SET ID_REP = ? WHERE ID_REP = ?", idNuevo, idRep);
        jdbc.update("UPDATE Reparacion_componente SET ID_REP = ? WHERE ID_REP = ?", idNuevo, idRep);
        jdbc.update("DELETE FROM Reparacion WHERE ID_REP = ?", idRep);
        return new CambioTipoHecho(idNuevo, a.imei(), a.idTec(), a.esChasis());
    }
```

Si `ReparacionDAO` ya importa otro `TipoTrabajo` (no lo hace en `main` hoy), usar el nombre completo en vez del import.

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=ReparacionDAOCambiarTipoTest,CambioTipoTest`
Expected: `BUILD SUCCESS`.

- [ ] **Step 5: Commit** (Bash):

```bash
git add src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java src/test/java/com/reparaciones/servidor/dao/ReparacionDAOCambiarTipoTest.java
git commit -m "feat(asignaciones): cambiar el tipo crea la del otro tipo con los mismos datos y borra la vieja (1.7.0)"
```

---

### Task 3: Servidor · endpoint, log, roles y contrato

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` (endpoint detrás de `actualizarChasis`, ~línea 357; records al final, junto a `ChasisRequest`, ~línea 743)
- Modify: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/OpenApiContractTest.java` (lista de rutas, ~línea 84)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/controller/ReparacionControllerCambiarTipoTest.java`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/controller/RolesCambiarTipoTest.java`
- Modify: `gestion-reparaciones-servidor/docs/api_contract.md` y `gestion-reparaciones-servidor/docs/autorizacion_endpoints.md` (una línea cada uno, junto a `/asignaciones/{idRep}/chasis`)

**Interfaces:**
- Consumes: `ReparacionDAO.cambiarTipoAsignacion`, `ReparacionDAO.CambioTipoHecho` (Task 2); `ReparacionDAO.getNombreTecnicoById(int)`; `LogDAO.insertar(int, String, String)`.
- Produces: `PATCH /api/reparaciones/asignaciones/{idRep}/tipo`; `record ReparacionController.CambiarTipoRequest(TipoTrabajo tipo, LocalDateTime updatedAt)` y `record ReparacionController.CambiarTipoRespuesta(String idRep)` (package-private). En el contrato OpenAPI se publican como `ReparacionCambiarTipoRequest` / `ReparacionCambiarTipoRespuesta`, y `tipo` como enum `REPARACION | GLASS | PULIDO`.

- [ ] **Step 1: Tests que fallan.** Crear `ReparacionControllerCambiarTipoTest.java`:

```java
package com.reparaciones.servidor.controller;

import com.reparaciones.servidor.dao.*;
import com.reparaciones.servidor.idempotencia.RegistroIdempotencia;
import com.reparaciones.servidor.nsys.DescripcionMovil;
import com.reparaciones.servidor.nsys.TallerReparaciones;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.service.CargaAsignacionesService;
import com.reparaciones.servidor.service.EntregaGlassService;
import com.reparaciones.servidor.service.GuardadoReparacion;
import com.reparaciones.servidor.service.TipoTrabajo;
import org.junit.jupiter.api.Test;
import org.springframework.http.HttpStatus;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDateTime;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/** 1.7.0: el controlador delega en el DAO, devuelve el ID nuevo y deja el log con el viejo y el nuevo. */
class ReparacionControllerCambiarTipoTest {

    private static final LocalDateTime UPD = LocalDateTime.of(2026, 12, 14, 9, 30, 0);
    private final ReparacionDAO dao = mock(ReparacionDAO.class);
    private final LogDAO logDao = mock(LogDAO.class);
    private final ReparacionController ctl = new ReparacionController(
            dao, mock(ReparacionComponenteDAO.class), logDao, mock(BorradorDAO.class), mock(ComponenteDAO.class),
            mock(DificultadPuntosDAO.class), mock(TecnicoDAO.class), new RegistroIdempotencia(),
            mock(CargaAsignacionesService.class), mock(EntregaGlassService.class),
            new GuardadoReparacion(dao, mock(TallerReparaciones.class)), mock(DescripcionMovil.class));
    private final UsuarioPrincipal super7 = new UsuarioPrincipal(7, "super_j", "x", "SUPERTECNICO", 3);

    @Test void cambiaDevuelveElIdNuevoYRegistraConChasis() {
        when(dao.cambiarTipoAsignacion("A20261214_1", TipoTrabajo.GLASS, UPD))
                .thenReturn(new ReparacionDAO.CambioTipoHecho("AG20261214_4", "350000000000011", 4, true));
        when(dao.getNombreTecnicoById(4)).thenReturn("Técnico A");

        var r = ctl.cambiarTipo("A20261214_1", new ReparacionController.CambiarTipoRequest(TipoTrabajo.GLASS, UPD), super7);

        assertEquals("AG20261214_4", r.idRep());
        verify(logDao).insertar(7, "CAMBIAR_TIPO_ASIGNACION",
                "ID_REP: A20261214_1 → AG20261214_4, IMEI: 350000000000011, TECNICO: Técnico A, CHASIS: true");
    }

    @Test void sinChasisElLogNoLoNombra() {
        when(dao.cambiarTipoAsignacion("AG20261214_2", TipoTrabajo.REPARACION, UPD))
                .thenReturn(new ReparacionDAO.CambioTipoHecho("A20261214_8", "350000000000033", 5, false));
        when(dao.getNombreTecnicoById(5)).thenReturn("Técnico B");

        ctl.cambiarTipo("AG20261214_2", new ReparacionController.CambiarTipoRequest(TipoTrabajo.REPARACION, UPD), super7);

        verify(logDao).insertar(7, "CAMBIAR_TIPO_ASIGNACION",
                "ID_REP: AG20261214_2 → A20261214_8, IMEI: 350000000000033, TECNICO: Técnico B");
    }

    @Test void tipoNuloOPulidoEs422SinTocarNada() {
        for (TipoTrabajo malo : new TipoTrabajo[] {null, TipoTrabajo.PULIDO}) {
            ResponseStatusException e = assertThrows(ResponseStatusException.class,
                    () -> ctl.cambiarTipo("A20261214_1", new ReparacionController.CambiarTipoRequest(malo, UPD), super7));
            assertEquals(HttpStatus.UNPROCESSABLE_ENTITY, e.getStatusCode());
            assertEquals("Tipo no válido", e.getReason());
        }
        verifyNoInteractions(dao, logDao);
    }

    @Test void siElDaoDiceQueNoNoHayLog() {
        when(dao.cambiarTipoAsignacion("A20261214_1", TipoTrabajo.GLASS, UPD))
                .thenThrow(new ResponseStatusException(HttpStatus.CONFLICT, "Este móvil ya tiene una glass abierta."));
        ResponseStatusException e = assertThrows(ResponseStatusException.class,
                () -> ctl.cambiarTipo("A20261214_1", new ReparacionController.CambiarTipoRequest(TipoTrabajo.GLASS, UPD), super7));
        assertEquals("Este móvil ya tiene una glass abierta.", e.getReason());
        verifyNoInteractions(logDao);
    }
}
```

Crear `RolesCambiarTipoTest.java` (misma cabecera de contexto que `RolesReparacionFormularioTest`):

```java
package com.reparaciones.servidor.controller;

import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.dao.BorradorDAO;
import com.reparaciones.servidor.dao.ComponenteDAO;
import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.ReparacionComponenteDAO;
import com.reparaciones.servidor.dao.ReparacionDAO;
import com.reparaciones.servidor.nsys.TallerReparaciones;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.service.TipoTrabajo;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.PlatformTransactionManager;

import java.time.LocalDateTime;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;

/** 1.7.0: cambiar el tipo es de LOGISTICA (supertécnico y admin), con la cadena de seguridad real. */
@SpringBootTest
@AutoConfigureMockMvc
@Import(UsuariosOperativosTestConfig.class)
@TestPropertySource(properties = {
        "spring.sql.init.mode=never",
        "spring.datasource.url=jdbc:mariadb://localhost:3306/reparaciones",
        "spring.datasource.hikari.initialization-fail-timeout=-1",
        "jwt.secret=secreto-solo-para-tests-de-32-caracteres-o-mas",
        "jwt.expiration=86400000",
        "springdoc.api-docs.enabled=true"
})
class RolesCambiarTipoTest {

    private static final String CUERPO = "{\"tipo\":\"GLASS\",\"updatedAt\":\"2026-12-14T09:30:00\"}";

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;

    @MockBean ReparacionDAO dao;
    @MockBean ReparacionComponenteDAO rcDao;
    @MockBean LogDAO logDao;
    @MockBean BorradorDAO borradorDao;
    @MockBean ComponenteDAO componenteDao;
    @MockBean DificultadPuntosDAO dificultadDao;
    @MockBean TallerReparaciones taller;
    @MockBean PlatformTransactionManager transactionManager;

    private String tecnico()      { return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(8, "tecnico_n", "", "TECNICO", 4)); }
    private String supertecnico() { return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(7, "tecnico_f", "", "SUPERTECNICO", 3)); }
    private String admin()        { return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", "ADMIN", null)); }

    private int cambiarComo(String autorizacion) throws Exception {
        return mvc.perform(patch("/api/reparaciones/asignaciones/A20261214_1/tipo")
                        .header("Authorization", autorizacion)
                        .contentType(MediaType.APPLICATION_JSON).content(CUERPO))
                .andReturn().getResponse().getStatus();
    }

    private void daoResponde() {
        when(dao.cambiarTipoAsignacion("A20261214_1", TipoTrabajo.GLASS, LocalDateTime.of(2026, 12, 14, 9, 30, 0)))
                .thenReturn(new ReparacionDAO.CambioTipoHecho("AG20261214_4", "350000000000011", 4, false));
    }

    @Test void siendoTecnicoEs403() throws Exception {
        assertEquals(403, cambiarComo(tecnico()));
        verifyNoInteractions(dao);
    }

    @Test void siendoSupertecnicoEs200() throws Exception {
        daoResponde();
        assertEquals(200, cambiarComo(supertecnico()));
    }

    /** 1.4.0: el ADMIN incluye LOGISTICA. */
    @Test void siendoAdminEs200() throws Exception {
        daoResponde();
        assertEquals(200, cambiarComo(admin()));
    }
}
```

En `OpenApiContractTest.elContratoPublicaLosEsquemasDeLaWeb`, añadir la ruta a la lista de `paths`:

```java
                "/api/asignaciones/lote", "/api/reparaciones/asignaciones/{idRep}/tipo")) {
```

(sustituye a la línea que hoy acaba en `"/api/asignaciones/lote")) {`).

- [ ] **Step 2: Ver que fallan** (Bash): `mvn -q test -Dtest=ReparacionControllerCambiarTipoTest,RolesCambiarTipoTest,OpenApiContractTest`
Expected: error de compilación (`cambiarTipo`, `CambiarTipoRequest` no existen).

- [ ] **Step 3: Implementar.** En `ReparacionController.java`, añadir el import `import com.reparaciones.servidor.service.TipoTrabajo;` y, detrás de `actualizarChasis`:

```java
    /** 1.7.0 (spec 2026-12-14-cambiar-tipo-asignacion): pasa una asignación abierta de reparación a glass o al revés.
     *  Devuelve el ID nuevo; las reglas y la escritura son del DAO. */
    @PreAuthorize("hasRole('LOGISTICA')")
    @PatchMapping("/asignaciones/{idRep}/tipo")
    public CambiarTipoRespuesta cambiarTipo(@PathVariable String idRep, @RequestBody CambiarTipoRequest req,
                                            @AuthenticationPrincipal UsuarioPrincipal principal) {
        if (req.tipo() == null || req.tipo() == TipoTrabajo.PULIDO) {
            throw new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY, "Tipo no válido");
        }
        ReparacionDAO.CambioTipoHecho hecho = dao.cambiarTipoAsignacion(idRep, req.tipo(), req.updatedAt());
        logDao.insertar(principal.getIdUsu(), "CAMBIAR_TIPO_ASIGNACION",
                "ID_REP: " + idRep + " → " + hecho.idNuevo() + ", IMEI: " + hecho.imei()
                        + ", TECNICO: " + dao.getNombreTecnicoById(hecho.idTec())
                        + (hecho.esChasis() ? ", CHASIS: true" : ""));
        return new CambiarTipoRespuesta(hecho.idNuevo());
    }
```

Y junto a `private record ChasisRequest(boolean esChasis) {}`:

```java
    record CambiarTipoRequest(TipoTrabajo tipo, LocalDateTime updatedAt) {}   // package-private: lo construye el test
    record CambiarTipoRespuesta(String idRep) {}
```

(`ResponseStatusException` y `HttpStatus` ya están importados en el controlador; si no, añadirlos.)

En `gestion-reparaciones-servidor/docs/api_contract.md`, junto a la fila de `PATCH /api/reparaciones/asignaciones/{idRep}/chasis`, añadir:

```markdown
| PATCH | `/api/reparaciones/asignaciones/{idRep}/tipo` | `{ tipo: REPARACION \| GLASS, updatedAt }` → `{ idRep }` (el ID nuevo). Cambia una asignación abierta de reparación a glass o al revés (1.7.0). 404 pulido/cerrada/inexistente; 409 mismo tipo, dato modificado o bloqueo (por cerrar, solicitud de pieza, glass entregada, ya hay una del otro tipo, viene de incidencia); 422 tipo no válido |
```

y en `docs/autorizacion_endpoints.md`, en el mismo sitio que `/chasis`: `PATCH /api/reparaciones/asignaciones/{idRep}/tipo` → `LOGISTICA`. (Si el formato de esos ficheros es otro, copiar el de la línea de `/chasis`.)

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=ReparacionControllerCambiarTipoTest,RolesCambiarTipoTest,OpenApiContractTest` y después la suite entera `mvn -q test`.
Expected: `BUILD SUCCESS`. La suite completa deja `target/openapi.json` con la ruta nueva.

- [ ] **Step 5: Commit** (Bash):

```bash
git add src/main/java/com/reparaciones/servidor/controller/ReparacionController.java src/test/java/com/reparaciones/servidor/OpenApiContractTest.java src/test/java/com/reparaciones/servidor/controller/ReparacionControllerCambiarTipoTest.java src/test/java/com/reparaciones/servidor/controller/RolesCambiarTipoTest.java docs/api_contract.md docs/autorizacion_endpoints.md
git commit -m "feat(asignaciones): PATCH /asignaciones/{idRep}/tipo con su log CAMBIAR_TIPO_ASIGNACION (1.7.0)"
```

---

### Task 4: Web · contrato y `motivoNoCambiaTipo`

**Files:**
- Modify: `gestion-reparaciones-web/api/openapi.json` (copia de `../servidor-cambiar-tipo/target/openapi.json`), `gestion-reparaciones-web/src/shared/api/schema.d.ts` (`npm run api:types:offline`)
- Create: `gestion-reparaciones-web/src/modules/taller/asignaciones/cambioTipo.ts`
- Test: `gestion-reparaciones-web/src/modules/taller/asignaciones/cambioTipo.test.ts`

**Interfaces:**
- Consumes: `tipoDe` de `./filtros`; `ReparacionResumen` de `@/shared/api/client`; campos `porCerrar`, `esSolicitud` (nº de solicitudes no rechazadas), `entregadoAt`, `glassAbierta`, `normalAbierta`, `idRepAnterior`.
- Produces:
  - `export type TipoCambiable = 'REPARACION' | 'GLASS'`
  - `export function motivoNoCambiaTipo(fila: ReparacionResumen): string | null`
  - `export function puedeCambiarTipo(fila: ReparacionResumen): boolean` (es `A…` o `AG…`, no pulido)
  - `export const ETIQUETA_DESTINO: Record<TipoCambiable, string>` = `{ REPARACION: 'reparación', GLASS: 'glass' }` (para el texto del aviso)

- [ ] **Step 1: Regenerar el contrato** (PowerShell):

```powershell
Set-Location "C:\Users\dev\Documents\wt\web-cambiar-tipo"; Copy-Item "C:\Users\dev\Documents\wt\servidor-cambiar-tipo\target\openapi.json" "api\openapi.json"; npm run api:types:offline
```

Expected: `schema.d.ts` gana `"/api/reparaciones/asignaciones/{idRep}/tipo"` con `patch`, y los esquemas `ReparacionCambiarTipoRequest` (`tipo?: "REPARACION" | "GLASS" | "PULIDO"`, `updatedAt?: string`) y `ReparacionCambiarTipoRespuesta` (`idRep?: string`). Comprobar con `Select-String -Path src\shared\api\schema.d.ts -Pattern "CambiarTipo"`. Si los campos salen sin `?` (obligatorios), mejor; el código de abajo vale igual.

- [ ] **Step 2: Test que falla.** Crear `cambioTipo.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { glass, resumen } from '../test/fabrica'
import { motivoNoCambiaTipo, puedeCambiarTipo } from './cambioTipo'

describe('motivoNoCambiaTipo (1.7.0): mismos textos y orden que el servidor (CambioTipo.java)', () => {
  it('una reparación o una glass limpias se pueden cambiar', () => {
    expect(motivoNoCambiaTipo(resumen({ idRep: 'A20261214_1' }))).toBeNull()
    expect(motivoNoCambiaTipo(resumen({ idRep: 'AG20261214_1' }))).toBeNull()
  })

  it('cada bloqueo con su texto', () => {
    expect(motivoNoCambiaTipo(resumen({ porCerrar: true }))).toBe('Está «por cerrar»: el técnico ya lo dio por terminado.')
    expect(motivoNoCambiaTipo(resumen({ esSolicitud: 1 }))).toBe('Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.')
    expect(motivoNoCambiaTipo(resumen({ idRep: 'AG20261214_1', entregadoAt: '2026-12-14T10:12:00' }))).toBe('La glass ya está entregada.')
    expect(motivoNoCambiaTipo(resumen({ idRep: 'A20261214_1', glassAbierta: true }))).toBe('Este móvil ya tiene una glass abierta.')
    expect(motivoNoCambiaTipo(resumen({ idRep: 'AG20261214_1', normalAbierta: true }))).toBe('Este móvil ya tiene una reparación abierta.')
    expect(motivoNoCambiaTipo(resumen({ idRep: 'A20261214_1', idRepAnterior: 'R20261201_3' })))
      .toBe('Viene de una incidencia de R20261201_3: su tipo lo marca el trabajo original.')
  })

  it('cada derivado solo cuenta en su tipo: la entrega y normalAbierta en la glass, glassAbierta en la reparación', () => {
    expect(motivoNoCambiaTipo(resumen({ idRep: 'A20261214_1', entregadoAt: '2026-12-14T10:12:00' }))).toBeNull()
    expect(motivoNoCambiaTipo(resumen({ idRep: 'A20261214_1', normalAbierta: true }))).toBeNull()
    expect(motivoNoCambiaTipo(resumen({ idRep: 'AG20261214_1', glassAbierta: true }))).toBeNull()
  })

  it('con varios gana el primero del orden', () => {
    expect(motivoNoCambiaTipo(resumen({ idRep: 'AG20261214_1', porCerrar: true, esSolicitud: 2, entregadoAt: '2026-12-14T10:12:00' })))
      .toBe('Está «por cerrar»: el técnico ya lo dio por terminado.')
    expect(motivoNoCambiaTipo(resumen({ idRep: 'AG20261214_1', esSolicitud: 2, entregadoAt: '2026-12-14T10:12:00' })))
      .toBe('Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.')
  })
})

describe('puedeCambiarTipo', () => {
  it('reparación y glass sí; pulido no', () => {
    expect(puedeCambiarTipo(resumen({ idRep: 'A20261214_1' }))).toBe(true)
    expect(puedeCambiarTipo(glass(null))).toBe(true)
    expect(puedeCambiarTipo(resumen({ idRep: 'AP20261214_1' }))).toBe(false)
  })
})
```

(`glass(entregadoAt)` de `fabrica.ts` devuelve una fila `AG20260828_3`.)

- [ ] **Step 3: Ver que falla** (PowerShell): `npx vitest run src/modules/taller/asignaciones/cambioTipo.test.ts`
Expected: FAIL, `Failed to resolve import "./cambioTipo"`.

- [ ] **Step 4: Implementar.** Crear `cambioTipo.ts`:

```ts
import type { ReparacionResumen } from '@/shared/api/client'
import { tipoDe } from './filtros'

/** 1.7.0 (spec 2026-12-14-cambiar-tipo-asignacion): los dos tipos entre los que se cambia. El pulido no entra. */
export type TipoCambiable = 'REPARACION' | 'GLASS'

/** Para el texto del aviso: «A… pasada a glass: ahora es AG…». */
export const ETIQUETA_DESTINO: Record<TipoCambiable, string> = { REPARACION: 'reparación', GLASS: 'glass' }

/** Solo las asignaciones de reparación (A…) y de glass (AG…) tienen desplegable de tipo. */
export function puedeCambiarTipo(fila: ReparacionResumen): boolean {
  return tipoDe(fila.idRep) !== 'PULIDO'
}

/**
 * Por qué esta fila NO puede cambiar de tipo, con lo que ya trae; `null` si puede. Mismo orden y mismos textos que
 * CambioTipo.java del servidor, que lo vuelve a comprobar siempre con la fila bloqueada: esto solo avisa antes.
 * `esSolicitud` es el nº de solicitudes no rechazadas (COUNT del servidor); `glassAbierta`/`normalAbierta`, si el móvil
 * tiene abierta otra del tipo contrario.
 */
export function motivoNoCambiaTipo(fila: ReparacionResumen): string | null {
  const tipo = tipoDe(fila.idRep)
  if (fila.porCerrar) return 'Está «por cerrar»: el técnico ya lo dio por terminado.'
  if (fila.esSolicitud > 0) return 'Tiene una solicitud de pieza pendiente. Resuélvela o recházala antes.'
  if (tipo === 'GLASS' && fila.entregadoAt) return 'La glass ya está entregada.'
  if (tipo === 'REPARACION' && fila.glassAbierta) return 'Este móvil ya tiene una glass abierta.'
  if (tipo === 'GLASS' && fila.normalAbierta) return 'Este móvil ya tiene una reparación abierta.'
  if (fila.idRepAnterior) return `Viene de una incidencia de ${fila.idRepAnterior}: su tipo lo marca el trabajo original.`
  return null
}
```

- [ ] **Step 5: Ver que pasa** (PowerShell): `npx vitest run src/modules/taller/asignaciones/cambioTipo.test.ts`
Expected: PASS, 5 tests.

- [ ] **Step 6: Commit** (Bash, en el worktree de la web):

```bash
cd /c/Users/dev/Documents/wt/web-cambiar-tipo
git add api/openapi.json src/shared/api/schema.d.ts src/modules/taller/asignaciones/cambioTipo.ts src/modules/taller/asignaciones/cambioTipo.test.ts
git commit -m "feat(asignaciones): contrato del cambio de tipo y motivo por el que una fila no puede cambiar (1.7.0)"
```

---

### Task 5: Web · `ComboNavy` con aspecto `'tipo'`, opciones apagadas y pie

**Files:**
- Modify: `gestion-reparaciones-web/src/shared/ui/ComboNavy.tsx`
- Test: `gestion-reparaciones-web/src/shared/ui/ComboNavy.test.tsx`

**Interfaces:**
- Produces (todo opcional, sin cambio para los llamantes de hoy):
  - `OpcionCombo.apagada?: boolean`: la opción se ve en gris, con `disabled`, y no llama a `onChange`.
  - `Props.aspecto?: 'navy' | 'boton' | 'tipo'`: `'tipo'` pinta el disparador como la píldora del tipo (`rounded-[10px]`, 22 px de alto, fondo y texto de la `clase` de la opción elegida) y la flecha en `text-current`.
  - `Props.pie?: string`: una nota en ámbar debajo de la lista (`bg-pill-aviso-bg text-pill-aviso-text`).

- [ ] **Step 1: Tests que fallan.** Añadir al final de `ComboNavy.test.tsx`, dentro del `describe` principal:

```tsx
  it('aspecto «tipo»: la píldora con el fondo y el texto de la opción elegida, sin el navy', () => {
    const TIPOS: OpcionCombo[] = [
      { valor: 'REPARACION', etiqueta: 'Reparación', clase: 'bg-tipo-reparacion-bg text-tipo-reparacion-text' },
      { valor: 'GLASS', etiqueta: 'Glass', clase: 'bg-tipo-glass-bg text-tipo-glass-text' },
    ]
    render(<ComboNavy valor="GLASS" opciones={TIPOS} onChange={vi.fn()} textoVacio="" ancho={96} tamanoTexto={11} aspecto="tipo" aria-label="Tipo de AG1" />)
    const combo = screen.getByRole('combobox', { name: 'Tipo de AG1' })
    expect(combo).toHaveTextContent('Glass')
    expect(combo.className).toContain('bg-tipo-glass-bg')
    expect(combo.className).toContain('rounded-[10px]')
    expect(combo.className).not.toContain('bg-azul-noche')
  })

  it('una opción apagada no se puede elegir y el pie sale debajo de la lista', async () => {
    const alCambiar = vi.fn()
    const opciones: OpcionCombo[] = [{ valor: 'REPARACION', etiqueta: 'Reparación' }, { valor: 'GLASS', etiqueta: 'Glass', apagada: true }]
    render(<ComboNavy valor="REPARACION" opciones={opciones} onChange={alCambiar} textoVacio="" ancho={96} pie="Este móvil ya tiene una glass abierta." aria-label="Tipo de A1" />)
    await userEvent.click(screen.getByRole('combobox', { name: 'Tipo de A1' }))
    const glassBtn = within(screen.getByRole('listbox')).getByRole('button', { name: 'Glass' })
    expect(glassBtn).toBeDisabled()
    expect(glassBtn).toHaveAttribute('aria-disabled', 'true')
    await userEvent.click(glassBtn)
    expect(alCambiar).not.toHaveBeenCalled()
    expect(screen.getByText('Este móvil ya tiene una glass abierta.')).toBeInTheDocument()
  })
```

- [ ] **Step 2: Ver que fallan** (PowerShell): `npx vitest run src/shared/ui/ComboNavy.test.tsx`
Expected: los dos tests nuevos FAIL (typecheck de Vitest no corta: `aspecto="tipo"`, `apagada` y `pie` aún no existen, y la clase y el `disabled` no salen).

- [ ] **Step 3: Implementar** en `ComboNavy.tsx`:

  1. En `OpcionCombo`, detrás de `etiquetaBoton?: string`, añadir y documentar en el comentario de arriba:

```ts
  /** 1.7.0: se ve en gris y no se puede elegir (el motivo va en `pie`). */
  apagada?: boolean
```

  2. En `Props`, cambiar `aspecto?: 'navy' | 'boton'` por:

```ts
  /** Aspecto del disparador: «navy» (el de siempre), «botón» (imita a BotonSecundario) o «tipo» (1.7.0: la píldora del tipo
   *  de trabajo, con el fondo y el texto de la `clase` de la opción elegida, como BadgeTipo, y una flecha). */
  aspecto?: 'navy' | 'boton' | 'tipo'
  /** 1.7.0: nota en ámbar debajo de la lista (p. ej. por qué una opción está apagada). */
  pie?: string
```

  3. En la firma del componente, añadir `pie` a la desestructuración: `…, aspecto = 'navy', pie, 'aria-label': etiquetaAccesible }`, y detrás de `const boton = aspecto === 'boton'`:

```ts
  const tipo = aspecto === 'tipo'
```

  4. En el `className` del `PopoverTrigger`, sustituir el primer argumento de `cn(…)` (el ternario `boton ? … : …`) por:

```tsx
          boton
            ? 'flex h-auto shrink-0 items-center justify-center gap-1 rounded-3xl border border-azul-noche bg-crema px-4 py-2 font-bold text-azul-noche hover:bg-badge-neutro-bg disabled:cursor-default disabled:opacity-50 disabled:hover:bg-crema'
            : tipo
              ? 'flex h-[22px] shrink-0 items-center justify-between gap-1 rounded-[10px] px-2.5 font-bold disabled:cursor-default'
              : 'flex h-[27px] shrink-0 items-center justify-between gap-1 rounded-3xl bg-azul-noche px-3 font-bold hover:bg-azul-noche-hover disabled:cursor-default disabled:opacity-60 disabled:hover:bg-azul-noche',
```

  (el resto del `cn` no cambia: con `tipo`, `!boton && (actual?.clase || 'text-texto-nav-activo')` pone el fondo y el texto del tipo).

  5. En el `ChevronDown`, cambiar su `className` por:

```tsx
className={cn('size-3.5 shrink-0', boton ? 'text-azul-noche' : tipo ? 'text-current' : 'text-texto-nav-activo')}
```

  6. En el `<button>` de cada opción: añadir `disabled={o.apagada}` y `aria-disabled={o.apagada ? 'true' : undefined}`; el `onClick` pasa a:

```tsx
                    onClick={() => {
                      if (o.apagada) return
                      cambiarAbierto(false)
                      if (!activa) onChange(o.valor)
                    }}
```

  y en su `className`, cambiar la rama de la opción no activa por:

```tsx
                      activa
                        ? 'bg-azul-noche text-superficie'
                        : o.apagada
                          ? 'cursor-not-allowed text-texto-sub'
                          : cn('hover:bg-seleccion-suave', o.clase || 'text-azul-noche', o.resaltada && 'ring-2 ring-verde-ok ring-inset'),
```

  7. Detrás del `</ul>` (dentro de `PopoverContent`):

```tsx
        {pie && (
          <p className="mx-1 mb-1 max-w-60 rounded-md bg-pill-aviso-bg px-2 py-1 text-[10.5px] leading-snug font-semibold text-pill-aviso-text">
            {pie}
          </p>
        )}
```

- [ ] **Step 4: Ver que pasan** (PowerShell): `npx vitest run src/shared/ui/ComboNavy.test.tsx`
Expected: PASS (los de antes y los dos nuevos).

- [ ] **Step 5: Commit** (Bash):

```bash
git add src/shared/ui/ComboNavy.tsx src/shared/ui/ComboNavy.test.tsx
git commit -m "feat(ui): ComboNavy con aspecto tipo, opciones apagadas y nota al pie (1.7.0)"
```

---

### Task 6: Web · `useCambiarTipo`, aviso con el ID nuevo y `CeldaTipoConectada`

**Files:**
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/useAccionConDeshacer.tsx` (`texto` puede ser función)
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/useAccionConDeshacer.test.tsx`
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/api.ts` (detrás de `useChasis`)
- Create: `gestion-reparaciones-web/src/modules/taller/asignaciones/CeldaTipoConectada.tsx`
- Test: `gestion-reparaciones-web/src/modules/taller/asignaciones/CeldaTipoConectada.test.tsx`

**Interfaces:**
- Consumes: `motivoNoCambiaTipo`, `puedeCambiarTipo`, `ETIQUETA_DESTINO`, `TipoCambiable` (Task 4); `ComboNavy` con `aspecto="tipo"`, `apagada`, `pie` (Task 5); `TIPO_TRABAJO`, `tipoDe` de `@/shared/lib/tipoTrabajo`; `CLAVE_ASIGNACIONES_TODAS`, `useRecargar` de `./api`; `AccionReversible` de `./useAccionConDeshacer`.
- Produces:
  - `AccionReversible.texto: string | (() => string)` (se evalúa tras `hacer`).
  - `export function useCambiarTipo()` → mutación con `mutateAsync({ fila: ReparacionResumen, tipo: TipoCambiable }): Promise<string>` (el ID nuevo).
  - `export function CeldaTipoConectada({ fila, ejecutar, onInteraccion }: { fila: ReparacionResumen; ejecutar: (accion: AccionReversible) => void; onInteraccion: (abierto: boolean) => void })`.

- [ ] **Step 1: Test que falla del aviso.** Añadir en `useAccionConDeshacer.test.tsx`, dentro del `describe`:

```tsx
  it('1.7.0: el texto puede ser una función, que se lee DESPUÉS de hacer (para nombrar el ID que devuelve el servidor)', async () => {
    let idNuevo = ''
    const a = accion({
      texto: () => `A1 pasada a glass: ahora es ${idNuevo}`,
      hacer: vi.fn().mockImplementation(async () => { idNuevo = 'AG9' }),
    })
    render(<Banco accion={a} />)
    fireEvent.click(screen.getByText('Actuar'))
    expect(await screen.findByText('A1 pasada a glass: ahora es AG9')).toBeInTheDocument()
  })
```

- [ ] **Step 2: Ver que falla** (PowerShell): `npx vitest run src/modules/taller/asignaciones/useAccionConDeshacer.test.tsx`
Expected: el test nuevo FAIL (React no pinta una función como texto).

- [ ] **Step 3: Implementar** en `useAccionConDeshacer.tsx`:
  - En `AccionReversible`, `texto: string` pasa a:

```ts
  /** Lo que ya ha pasado, en pasado y nombrando la fila ("A… marcada como urgente"). Si es una función, se lee cuando
   *  `hacer` ha terminado (1.7.0: el cambio de tipo nombra el ID nuevo, que solo se sabe con la respuesta). */
  texto: string | (() => string)
```

  - En `ejecutar`, la línea `setPendiente({ texto, deshacer, clave: numero })` pasa a:

```ts
        setPendiente({ texto: typeof texto === 'function' ? texto() : texto, deshacer, clave: numero })
```

  (`Pendiente.texto` sigue siendo `string`).

- [ ] **Step 4: Ver que pasa** (PowerShell): `npx vitest run src/modules/taller/asignaciones/useAccionConDeshacer.test.tsx` → PASS.

- [ ] **Step 5: Test que falla de la celda.** Crear `CeldaTipoConectada.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import type { ReparacionResumen } from '@/shared/api/client'
import { server } from '@/test/server'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { resumen } from '../test/fabrica'
import { CeldaTipoConectada } from './CeldaTipoConectada'
import { useAsignacionesTodas } from './api'
import { useAccionConDeshacer } from './useAccionConDeshacer'

type Cuerpo = { tipo: 'REPARACION' | 'GLASS'; updatedAt: string }

/** Servidor de mentira con UNA asignación que cambia de ID en cada cambio de tipo (A→AG→A…), como el real. */
function servidor(inicial: ReparacionResumen) {
  const estado = { fila: inicial, siguiente: 4 }
  const cuerpos: { idRep: string; cuerpo: Cuerpo }[] = []
  const lista = (prefijoGlass: boolean) => () =>
    HttpResponse.json(estado.fila.idRep.startsWith('AG') === prefijoGlass ? [estado.fila] : [])
  server.use(
    http.get('*/api/reparaciones/asignaciones', lista(false)),
    http.get('*/api/glass/asignaciones', lista(true)),
    http.get('*/api/pulidos/asignaciones', () => HttpResponse.json([])),
    http.patch('*/api/reparaciones/asignaciones/:idRep/tipo', async ({ request, params }) => {
      const cuerpo = (await request.json()) as Cuerpo
      cuerpos.push({ idRep: String(params.idRep), cuerpo })
      if (params.idRep !== estado.fila.idRep || cuerpo.updatedAt !== estado.fila.updatedAt) {
        return HttpResponse.json({ message: 'Dato modificado por otro usuario' }, { status: 409 })
      }
      const idNuevo = `${cuerpo.tipo === 'GLASS' ? 'AG' : 'A'}20261214_${estado.siguiente++}`
      estado.fila = { ...estado.fila, idRep: idNuevo, updatedAt: `2026-12-14T09:3${estado.siguiente}:00` }
      return HttpResponse.json({ idRep: idNuevo })
    }),
  )
  return { cuerpos, estado }
}

/** Mini-página: la celda de la ÚNICA fila de la lista (la que haya, con el ID que tenga) y el aviso de la página. */
function Pagina() {
  const { ejecutar, aviso } = useAccionConDeshacer()
  const { data = [] } = useAsignacionesTodas()
  const fila = data[0]
  return (
    <>
      {fila && <CeldaTipoConectada fila={fila} ejecutar={ejecutar} onInteraccion={() => {}} />}
      {aviso}
    </>
  )
}

const FILA = resumen({ idRep: 'A20261214_1', esChasis: true, updatedAt: '2026-12-14T09:30:00' })

describe('CeldaTipoConectada (1.7.0)', () => {
  it('pasa una reparación a glass: manda tipo y updatedAt, el aviso nombra el ID nuevo y la celda ya dice Glass', async () => {
    const { cuerpos } = servidor(FILA)
    renderConProviders(<Pagina />, { sesion: SESION_SUPER })
    await userEvent.click(await screen.findByRole('combobox', { name: 'Tipo de A20261214_1' }))
    await userEvent.click(within(screen.getByRole('listbox')).getByRole('button', { name: 'Glass' }))
    expect(await screen.findByText('A20261214_1 pasada a glass: ahora es AG20261214_4')).toBeInTheDocument()
    expect(cuerpos).toEqual([{ idRep: 'A20261214_1', cuerpo: { tipo: 'GLASS', updatedAt: '2026-12-14T09:30:00' } }])
    expect(await screen.findByRole('combobox', { name: 'Tipo de AG20261214_4' })).toHaveTextContent('Glass')
  })

  it('Deshacer cambia otra vez el tipo sobre el ID nuevo, con su updatedAt de después', async () => {
    const { cuerpos } = servidor(FILA)
    renderConProviders(<Pagina />, { sesion: SESION_SUPER })
    await userEvent.click(await screen.findByRole('combobox', { name: 'Tipo de A20261214_1' }))
    await userEvent.click(within(screen.getByRole('listbox')).getByRole('button', { name: 'Glass' }))
    await screen.findByRole('combobox', { name: 'Tipo de AG20261214_4' })
    await userEvent.click(screen.getByRole('button', { name: 'Deshacer' }))
    expect(await screen.findByRole('combobox', { name: 'Tipo de A20261214_5' })).toHaveTextContent('Reparación')
    expect(cuerpos[1]).toEqual({ idRep: 'AG20261214_4', cuerpo: { tipo: 'REPARACION', updatedAt: '2026-12-14T09:35:00' } })
  })

  it('con motivo, la otra opción sale apagada con el motivo debajo y no se manda nada', async () => {
    const { cuerpos } = servidor(resumen({ idRep: 'A20261214_1', glassAbierta: true }))
    renderConProviders(<Pagina />, { sesion: SESION_SUPER })
    await userEvent.click(await screen.findByRole('combobox', { name: 'Tipo de A20261214_1' }))
    const opcion = within(screen.getByRole('listbox')).getByRole('button', { name: 'Glass' })
    expect(opcion).toBeDisabled()
    expect(screen.getByText('Este móvil ya tiene una glass abierta.')).toBeInTheDocument()
    await userEvent.click(opcion)
    expect(cuerpos).toEqual([])
  })

  it('el chasis sigue debajo en la reparación y no sale en la glass', async () => {
    servidor(FILA)
    renderConProviders(<Pagina />, { sesion: SESION_SUPER })
    await screen.findByRole('combobox', { name: 'Tipo de A20261214_1' })
    expect(screen.getByText('Chasis')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('combobox', { name: 'Tipo de A20261214_1' }))
    await userEvent.click(within(screen.getByRole('listbox')).getByRole('button', { name: 'Glass' }))
    await screen.findByRole('combobox', { name: 'Tipo de AG20261214_4' })
    expect(screen.queryByText('Chasis')).not.toBeInTheDocument()
  })
})
```

- [ ] **Step 6: Ver que falla** (PowerShell): `npx vitest run src/modules/taller/asignaciones/CeldaTipoConectada.test.tsx`
Expected: FAIL, `Failed to resolve import "./CeldaTipoConectada"`.

- [ ] **Step 7: Implementar `useCambiarTipo`.** En `api.ts`, detrás de `useChasis`, añadir (y el import `import type { TipoCambiable } from './cambioTipo'` arriba):

```ts
/** 1.7.0: pasa una asignación abierta de reparación a glass o al revés. Devuelve el ID nuevo (el tipo va en el prefijo,
 *  así que cambia). Sin pintado optimista: con el ID cambiado, la fila "vieja" no tiene en qué convertirse; se espera la
 *  respuesta y se recarga. Los errores (409 con su motivo, 404) los cuenta el manejador global de mutaciones. */
export function useCambiarTipo() {
  const recargar = useRecargar()
  return useMutation({
    mutationFn: async ({ fila, tipo }: { fila: ReparacionResumen; tipo: TipoCambiable }): Promise<string> => {
      const { data } = await api.PATCH('/api/reparaciones/asignaciones/{idRep}/tipo', {
        params: { path: { idRep: fila.idRep } },
        body: { tipo, updatedAt: fila.updatedAt ?? '' },
      })
      return data?.idRep ?? ''
    },
    onSettled: recargar,
  })
}
```

(Si el `body` no tipa porque el contrato marca `tipo` como `"REPARACION" | "GLASS" | "PULIDO"`, `TipoCambiable` encaja igual; si `updatedAt` sale obligatorio y `fila.updatedAt` puede ser `null`, el `?? ''` es el mismo criterio que `guardarAsignacion`.)

- [ ] **Step 8: Implementar la celda.** Crear `CeldaTipoConectada.tsx`:

```tsx
import { useQueryClient } from '@tanstack/react-query'
import type { ReparacionResumen } from '@/shared/api/client'
import { TIPO_TRABAJO, tipoDe } from '@/shared/lib/tipoTrabajo'
import { ComboNavy } from '@/shared/ui/ComboNavy'
import { useAlerta } from '@/shared/ui/AlertaProvider'
import { CLAVE_ASIGNACIONES_TODAS, useCambiarTipo } from './api'
import { ETIQUETA_DESTINO, motivoNoCambiaTipo, type TipoCambiable } from './cambioTipo'
import type { AccionReversible } from './useAccionConDeshacer'

/** Ancho del desplegable: el de la celda Técnico (columna 110 menos el padding de la celda). */
const ANCHO_COMBO = 96
const TIPOS: TipoCambiable[] = ['REPARACION', 'GLASS']

/**
 * 1.7.0 (spec 2026-12-14-cambiar-tipo-asignacion): la columna Tipo de Asignaciones como desplegable con la píldora del
 * tipo (decisión de Imad). Cambia al elegir, con el aviso con «Deshacer» de la página (D2), igual que el técnico. Si la
 * fila no puede cambiar, la otra opción sale apagada y el motivo debajo; el servidor lo vuelve a comprobar.
 * Solo para A… y AG…: el pulido y la solo lectura siguen con BadgeTipo (lo decide columnas.tsx).
 */
export function CeldaTipoConectada({ fila, ejecutar, onInteraccion }: {
  fila: ReparacionResumen
  ejecutar: (accion: AccionReversible) => void
  onInteraccion: (abierto: boolean) => void
}) {
  const cambiar = useCambiarTipo()
  const qc = useQueryClient()
  const { mostrarError } = useAlerta()
  const actual = tipoDe(fila.idRep) as TipoCambiable
  const motivo = motivoNoCambiaTipo(fila)

  function alElegir(destino: TipoCambiable) {
    const origen = actual
    let idNuevo = ''
    ejecutar({
      texto: () => `${fila.idRep} pasada a ${ETIQUETA_DESTINO[destino]}: ahora es ${idNuevo}`,
      hacer: async () => {
        idNuevo = await cambiar.mutateAsync({ fila, tipo: destino })
      },
      deshacer: async () => {
        // La fila nueva, con el updatedAt que le puso el servidor: `fila` es la de antes y su ID ya no existe.
        await qc.refetchQueries({ queryKey: CLAVE_ASIGNACIONES_TODAS })
        const nueva = qc.getQueryData<ReparacionResumen[]>(CLAVE_ASIGNACIONES_TODAS)?.find((f) => f.idRep === idNuevo)
        if (!nueva) {
          mostrarError(`No se ha podido deshacer: ${idNuevo} ya no está en la lista. Recarga la tabla y revísalo a mano.`)
          return
        }
        await cambiar.mutateAsync({ fila: nueva, tipo: origen })
      },
    })
  }

  return (
    <div className="flex flex-col items-start gap-px">
      <ComboNavy
        valor={actual}
        opciones={TIPOS.map((t) => ({
          valor: t,
          etiqueta: TIPO_TRABAJO[t].etiqueta,
          clase: TIPO_TRABAJO[t].clases,
          apagada: t !== actual && motivo !== null,
        }))}
        onChange={(v) => alElegir(v as TipoCambiable)}
        onOpenChange={onInteraccion}
        textoVacio={TIPO_TRABAJO[actual].etiqueta}
        ancho={ANCHO_COMBO}
        tamanoTexto={11}
        aspecto="tipo"
        pie={motivo ?? undefined}
        aria-label={`Tipo de ${fila.idRep}`}
      />
      {fila.esChasis && actual === 'REPARACION' && <span className="text-[10px] text-texto-sub">Chasis</span>}
    </div>
  )
}
```

(Comprobar que `useAlerta` exporta `mostrarError`, como lo usa `CeldaTecnicoConectada`.)

- [ ] **Step 9: Ver que pasan** (PowerShell): `npx vitest run src/modules/taller/asignaciones/CeldaTipoConectada.test.tsx src/modules/taller/asignaciones/useAccionConDeshacer.test.tsx`
Expected: PASS.

- [ ] **Step 10: Commit** (Bash):

```bash
git add src/modules/taller/asignaciones/useAccionConDeshacer.tsx src/modules/taller/asignaciones/useAccionConDeshacer.test.tsx src/modules/taller/asignaciones/api.ts src/modules/taller/asignaciones/CeldaTipoConectada.tsx src/modules/taller/asignaciones/CeldaTipoConectada.test.tsx
git commit -m "feat(asignaciones): desplegable de tipo en la celda con aviso, deshacer y motivo del bloqueo (1.7.0)"
```

---

### Task 7: Web · columna Tipo, CSV, número y suite

**Files:**
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/columnas.tsx:58`
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/columnas.test.tsx` (`DIEZ_PRIMERAS`, ~línea 40, y tests nuevos)
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/csv.ts:41` y `csv.test.ts`
- Modify: `gestion-reparaciones-web/package.json` (`"version": "1.7.0"`), `gestion-reparaciones-web/CHANGELOG.md`

**Interfaces:**
- Consumes: `CeldaTipoConectada` (Task 6), `puedeCambiarTipo` (Task 4), `BadgeTipo`.

- [ ] **Step 1: Tests que fallan.** En `columnas.test.tsx`, cambiar en `DIEZ_PRIMERAS` la fila `['tipo', 'Tipo', 90],` por `['tipo', 'Tipo', 110],` y añadir dentro de `describe('crearColumnas: contenido de las celdas', …)`:

```tsx
  it('1.7.0: con LOGISTICA, reparación y glass llevan el desplegable de tipo; el pulido sigue con su píldora', () => {
    pintar([
      resumen({ idRep: 'A20261214_1' }),
      resumen({ idRep: 'AG20261214_1', imei: '000000000000002' }),
      resumen({ idRep: 'AP20261214_1', imei: '000000000000003' }),
    ], opciones())
    expect(screen.getByRole('combobox', { name: 'Tipo de A20261214_1' })).toHaveTextContent('Reparación')
    expect(screen.getByRole('combobox', { name: 'Tipo de AG20261214_1' })).toHaveTextContent('Glass')
    expect(screen.queryByRole('combobox', { name: 'Tipo de AP20261214_1' })).not.toBeInTheDocument()
    expect(screen.getByText('Pulido')).toBeInTheDocument()
  })

  it('1.7.0: en solo lectura, la píldora sin desplegable', () => {
    pintar([resumen({ idRep: 'A20261214_1' })], opciones({ soloLectura: true }))
    expect(screen.queryByRole('combobox', { name: 'Tipo de A20261214_1' })).not.toBeInTheDocument()
    expect(screen.getByText('Reparación')).toBeInTheDocument()
  })
```

En `csv.test.ts`, añadir (ajustar el import de `resumen` si el fichero no lo trae):

```ts
  it('1.7.0: «Chasis» solo dice Sí en una reparación; una glass con la marca dormida dice No', () => {
    const CHASIS = CABECERAS_ASIGNACIONES.indexOf('Chasis')
    expect(filaAsignacionCsv(resumen({ idRep: 'A20261214_1', esChasis: true }))[CHASIS]).toBe('Sí')
    expect(filaAsignacionCsv(resumen({ idRep: 'AG20261214_1', esChasis: true }))[CHASIS]).toBe('No')
  })
```

- [ ] **Step 2: Ver que fallan** (PowerShell): `npx vitest run src/modules/taller/asignaciones/columnas.test.tsx src/modules/taller/asignaciones/csv.test.ts`
Expected: FAIL en el size de Tipo, en los dos tests de desplegable y en el del CSV.

- [ ] **Step 3: Implementar.** En `columnas.tsx`, añadir los imports:

```ts
import { puedeCambiarTipo } from './cambioTipo'
import { CeldaTipoConectada } from './CeldaTipoConectada'
```

y sustituir la línea de la columna `tipo` por:

```tsx
    // 1.7.0: con LOGISTICA, reparación y glass cambian de tipo desde aquí (desplegable con la píldora del tipo). 110 como
    // Técnico, para que quepa «Reparación ▾»; es el size de la columna, no un ancho de CSS (regla del móvil).
    {
      id: 'tipo', header: 'Tipo', size: 110,
      cell: ({ row }) =>
        !soloLectura && puedeCambiarTipo(row.original) ? (
          <CeldaTipoConectada fila={row.original} ejecutar={ejecutar} onInteraccion={onInteraccion} />
        ) : (
          <BadgeTipo idRep={row.original.idRep} esChasis={row.original.esChasis} />
        ),
    },
```

En `csv.ts`, cambiar `siNo(r.esChasis),` por:

```ts
    // 1.7.0: una glass puede llevar la marca de chasis dormida (de cuando era reparación): no cuenta, no se exporta.
    siNo(r.esChasis && tipoDe(r.idRep) === 'REPARACION'),
```

En `package.json`, `"version": "1.5.5"` → `"version": "1.7.0"`.

En `CHANGELOG.md` de la web, encima de `## [1.5.5]`:

```markdown
## [1.7.0] - 2026-12-XX — Asignaciones: cambiar el tipo de una asignación (reparación ↔ glass)

- En **Asignaciones**, la columna **Tipo** es un desplegable con la píldora del tipo: una reparación pasa a glass, o al revés,
  sin borrarla y crearla otra vez. Conserva la fecha de asignación (y su sitio en la cola y la carga), el técnico, el
  comentario, el urgente y lo que el técnico tuviera a medias. Sale con un ID nuevo (`A…` ↔ `AG…`) y con el aviso con
  «Deshacer» de 8 s.
- La marca de **chasis** se guarda al pasar a glass, donde no cuenta ni se ve, y vuelve al pasarla otra vez a reparación.
- No se deja si está «por cerrar», si tiene una solicitud de pieza, si es una glass ya entregada, si el móvil ya tiene abierta
  una del otro tipo o si viene de una incidencia: la otra opción sale apagada con el motivo debajo.
- El pulido y quien no tiene Logística siguen viendo la píldora de siempre. En el CSV, «Chasis» solo dice «Sí» en las
  reparaciones. Va con el servidor 1.7.0.
```

(La fecha se pone el día que se mergee.)

- [ ] **Step 4: Ver que pasan** (PowerShell): `npx vitest run src/modules/taller/asignaciones/columnas.test.tsx src/modules/taller/asignaciones/csv.test.ts` → PASS.

- [ ] **Step 5: Suite entera** (PowerShell): `npm run check`
Expected: lint y typecheck limpios; Vitest con el mismo único fallo preexistente de la Task 0. Si fallan tests de Asignaciones que buscaban la píldora como texto (`getByText('Reparación')`/`'Glass'` con `soloLectura: false`) o contaban `combobox`, ajustarlos al desplegable nuevo **sin cambiar lo que comprueban**: buscar `getByRole('combobox', { name: 'Tipo de <id>' })` o filtrar por `name: /^Técnico de/`. Apuntar en el commit qué tests se tocaron y por qué.

- [ ] **Step 6: Commit** (Bash):

```bash
git add src/modules/taller/asignaciones/columnas.tsx src/modules/taller/asignaciones/columnas.test.tsx src/modules/taller/asignaciones/csv.ts src/modules/taller/asignaciones/csv.test.ts package.json CHANGELOG.md
git commit -m "feat(asignaciones): la columna Tipo cambia de tipo con su desplegable; CSV de chasis solo en reparacion; version 1.7.0"
```

(Añadir al `git add` los tests ajustados en el Step 5, por su ruta.)

---

### Task 8: E2E de preprod (escrita y probada en local; se corre en preprod con permiso)

**Files:**
- Create: `gestion-reparaciones-web/tests/e2e/cambiar-tipo.spec.ts`

**Interfaces:**
- Consumes: el patrón de `tests/e2e/avisos-deshacer.spec.ts` (letrero de preprod, `pedir`, `limpiar` y móvil sintético `E2E_IMEI_TALLER`, por defecto `350000000009921`); `POST /api/asignaciones/lote`; `PATCH /api/reparaciones/asignaciones/{idRep}/chasis` y `/por-cerrar`; `GET /api/glass/asignaciones`.

- [ ] **Step 1: Escribir la E2E.** Crear `cambiar-tipo.spec.ts` copiando literalmente de `avisos-deshacer.spec.ts` las constantes `LETRERO_PRE`, `IMEI`, `SIN_NADA`, el tipo `Respuesta` y las funciones `entrar`, `pedir` y `limpiar`, y con este cuerpo:

```ts
const MOTIVO = 'E2E 1.7.0: cambiar el tipo'

test.describe('1.7.0: cambiar el tipo de una asignación (reparación ↔ glass)', () => {
  test.describe.configure({ mode: 'serial' })
  let pagina: Page
  let enPreprod = false
  let idAsig: string

  test.beforeAll(async ({ browser }, testInfo) => {
    const { usuario, clave } = credenciales('E2E_USER', 'E2E_PASS')
    pagina = await browser.newPage({ baseURL: testInfo.project.use.baseURL })
    await entrar(pagina, usuario, clave)
    enPreprod = true
    expect((await pedir(pagina, 'GET', `/api/stock-telefonos/${IMEI}`)).estado,
      `falta el móvil sintético ${IMEI} en el espejo de preprod (lo mete el guion)`).toBe(200)
    await limpiar(pagina)
    const idTec = await pagina.evaluate(() => (JSON.parse(localStorage.getItem('fsgr.sesion') ?? '{}') as { idTec?: number }).idTec)
    const lote = await pedir(pagina, 'POST', '/api/asignaciones/lote', {
      telefonos: [{ imei: IMEI, modelo: '13', idCli: null, clienteExplicito: false }],
      asignaciones: [{ imei: IMEI, categoria: 'R', idTec, comentario: MOTIVO, esChasis: true }],
    }, { 'Idempotency-Key': `e2e-cambiar-tipo-${Date.now()}` })
    expect(lote.estado, 'POST /api/asignaciones/lote').toBe(200)
    idAsig = (lote.cuerpo as { creadas: { idRep: string }[] }).creadas[0].idRep
  })

  test.afterAll(async () => {
    try {
      if (pagina && enPreprod) await limpiar(pagina)
    } finally {
      await pagina?.close()
    }
  })

  test('reparación con chasis → glass → reparación: conserva comentario y vuelve con «Chasis»', async () => {
    await pagina.goto('/reparaciones/asignaciones')
    const fila = pagina.getByRole('row').filter({ hasText: idAsig })
    await expect(fila.getByText('Chasis')).toBeVisible()
    await fila.getByRole('combobox', { name: `Tipo de ${idAsig}` }).click()
    await pagina.getByRole('listbox').getByRole('button', { name: 'Glass' }).click()
    const aviso = pagina.getByRole('status')
    await expect(aviso).toContainText(new RegExp(`${escapar(idAsig)} pasada a glass: ahora es AG\\d{8}_\\d+`))
    const idGlass = (await aviso.textContent())!.match(/AG\d{8}_\d+/)![0]

    // En la API de glass, con el comentario de siempre.
    const glass = await pedir(pagina, 'GET', '/api/glass/asignaciones')
    const enGlass = (glass.cuerpo as { idRep: string; comentarioAsignacion: string | null }[]).find((g) => g.idRep === idGlass)
    expect(enGlass?.comentarioAsignacion).toBe(MOTIVO)

    const filaGlass = pagina.getByRole('row').filter({ hasText: idGlass })
    await expect(filaGlass.getByText('Chasis')).toHaveCount(0)
    await filaGlass.getByRole('combobox', { name: `Tipo de ${idGlass}` }).click()
    await pagina.getByRole('listbox').getByRole('button', { name: 'Reparación' }).click()
    await expect(aviso).toContainText(new RegExp(`${escapar(idGlass)} pasada a reparación: ahora es A\\d{8}_\\d+`))
    idAsig = (await aviso.textContent())!.match(/A\d{8}_\d+/)![0]
    await expect(pagina.getByRole('row').filter({ hasText: idAsig }).getByText('Chasis')).toBeVisible()
  })

  test('«por cerrar» bloquea: la opción sale apagada con el motivo y la API da 409', async () => {
    const pc = await pedir(pagina, 'PATCH', `/api/reparaciones/asignaciones/${idAsig}/por-cerrar`, { porCerrar: true })
    expect([200, 204], 'marcar por cerrar').toContain(pc.estado)
    await pagina.goto('/reparaciones/asignaciones')
    await pagina.getByRole('combobox', { name: `Tipo de ${idAsig}` }).click()
    await expect(pagina.getByRole('listbox').getByRole('button', { name: 'Glass' })).toBeDisabled()
    await expect(pagina.getByText('Está «por cerrar»: el técnico ya lo dio por terminado.')).toBeVisible()
    await pagina.keyboard.press('Escape')
    const fila = ((await pedir(pagina, 'GET', '/api/reparaciones/asignaciones')).cuerpo as { idRep: string; updatedAt: string }[])
      .find((f) => f.idRep === idAsig)!
    const r = await pedir(pagina, 'PATCH', `/api/reparaciones/asignaciones/${idAsig}/tipo`, { tipo: 'GLASS', updatedAt: fila.updatedAt })
    expect(r.estado).toBe(409)
  })
})
```

`PATCH /api/reparaciones/asignaciones/{idRep}/por-cerrar` responde 204, solo vale para reparaciones (`A…`) y solo la puede marcar el **dueño** de la asignación: por eso la asignación de prueba es del propio supertécnico `E2E_USER`, y el test la marca cuando ha vuelto a ser reparación.

- [ ] **Step 2: Comprobar que compila** (PowerShell): `npx tsc --noEmit -p tsconfig.json` o `npm run typecheck` (si las E2E están fuera del `tsc -b`, `npx playwright test tests/e2e/cambiar-tipo.spec.ts --list`). Expected: lista los 2 tests sin errores. **No correrla** contra nada que no sea preprod: se niega sola sin el letrero.

- [ ] **Step 3: Commit** (Bash):

```bash
git add tests/e2e/cambiar-tipo.spec.ts
git commit -m "test(e2e): cambiar el tipo de ida y vuelta con chasis y el bloqueo por cerrar, solo en preprod (1.7.0)"
```

---

### Task 9: Documentación, revisión y preparar preprod

**Files:**
- Create: `docs/modulos/taller-asignaciones.md` (raíz, worktree `wt/docs-cambiar-tipo`)
- Create: `docs/decisiones/2026-12-14-cambiar-tipo-crear-y-borrar.md`
- Modify: `docs/README.md` (índice), `docs/superpowers/specs/2026-12-14-cambiar-tipo-asignacion-design.md` (nota de estado)
- Modify (fuera de git): `C:/Users/dev/Documents/Apuntes/versiones.md`

- [ ] **Step 1: Documento del módulo** `docs/modulos/taller-asignaciones.md`, genérico (sin nombres de personas ni de la empresa), con estas secciones:
  1. **Qué es**: Reparaciones › Asignaciones, la lista de trabajos abiertos del taller (reparación, glass y pulido) y quién los gestiona (rol Logística).
  2. **Tipos y prefijos**: tabla `A…` reparación / `AG…` glass / `AP…` pulido abiertos; `R…` / `G…` / `P…` cerrados; la misma tabla `Reparacion`.
  3. **Ciclo de una asignación**, con este diagrama:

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

  4. **Cambiar el tipo (1.7.0)**: qué se conserva, qué se mueve, los cinco bloqueos con sus textos, Deshacer (ID nuevo) y el log `CAMBIAR_TIPO_ASIGNACION`.
  5. **Qué mirar si algo falla**: el log por ID viejo y nuevo; un 409 lleva el motivo; la asignación vieja ya no existe tras el cambio.

  Añadir la entrada en `docs/README.md`, en la lista de `modulos/`:

```markdown
   - [modulos/taller-asignaciones.md](modulos/taller-asignaciones.md): Reparaciones › Asignaciones (tipos y prefijos, ciclo de
     una asignación y cambio de tipo reparación ↔ glass, 1.7.0).
```

- [ ] **Step 2: Ficha de decisión** `docs/decisiones/2026-12-14-cambiar-tipo-crear-y-borrar.md`: contexto (el tipo va en el prefijo del ID), opciones (renombrar la clave en el sitio; que la web borre y cree; crear y borrar en el servidor en una transacción), decisión (la tercera) y consecuencias (el ID cambia, Deshacer da otro ID, el borrador y `Reparacion_componente` se mueven, la marca de chasis queda dormida en la glass). Una página.

- [ ] **Step 3: Nota de estado del spec.** Al principio del spec, debajo de la línea de fecha:

```markdown
> **Estado (plan, 14/12):** los motivos no llevan fecha ni ID (la web no tiene el ID de la otra y `formatear` pasa a hora de
> Madrid); la web mira `esSolicitud > 0` (nº de solicitudes no rechazadas), no `tiposSolicitud`; la columna Tipo pasa de 90 a 110;
> el aviso lleva el ID nuevo con `AccionReversible.texto` como función; la rama sale de `main` y se junta con la 1.6.0 al final.
```

- [ ] **Step 4: Commit de la raíz** (Bash):

```bash
cd /c/Users/dev/Documents/wt/docs-cambiar-tipo
git add docs/modulos/taller-asignaciones.md docs/decisiones/2026-12-14-cambiar-tipo-crear-y-borrar.md docs/README.md docs/superpowers/specs/2026-12-14-cambiar-tipo-asignacion-design.md
git commit -m "docs(asignaciones): modulo del taller con el cambio de tipo, decision y estado del spec (1.7.0)"
```

- [ ] **Step 5: Revisión independiente** del diff de servidor y web (skill `superpowers:requesting-code-review`), aplicar lo que proceda con su test y volver a pasar `mvn -q test` y `npm run check`.

- [ ] **Step 6: Registro.** En `Apuntes/versiones.md`, la línea de la 1.7.0 pasa a «**En rama, hecha (fecha)**» con los commits de servidor, web y raíz, y «Falta: OK de Imad, merge, prueba visual de escritorio con la 1.6.0, preprod (E2E `cambiar-tipo.spec.ts`)».

- [ ] **Step 7: Parar y avisar a Imad.** Merge, tags, push y preprod solo con su OK. Cuando la 1.6.0 esté en `main`: `git merge origin/main` en `dev_cambiar_tipo` de la web, `npm run check` y la prueba visual de escritorio `tests/local/escritorio-intacto.spec.ts`. Debe dar diferencia **solo** en Asignaciones (la columna Tipo): revisar la captura con Imad y renovar la referencia de esa pantalla.
