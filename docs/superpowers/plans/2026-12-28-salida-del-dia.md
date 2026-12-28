# «Sale hoy a las…» en el panel de carga — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que RENDIMIENTO y ADMIN puedan marcar desde el panel de carga «sale hoy a las…» (solo hoy o hasta un día) para un
técnico, y que el 100 % de su barra de hoy use esas horas, sin tocar rendimiento ni estadísticas.

**Architecture:**
- **Servidor:**
  - tabla nueva `Salida_dia`, con migración aditiva;
  - pieza pura `administracion/Salidas`: horas con la salida, qué días se marcan, texto del Log y lo que viaja por la API;
  - lectura y escritura en `AusenciaDAO`, que ya está simulado en 43 clases de prueba, así que ninguna espera a la base;
  - `CargaAsignacionesService.Estado` lleva las salidas de hoy y da `horasHoy`/`salidaHoy`, que usa solo la carga del panel;
  - `SalidaDiaController` nuevo en `/api/tecnicos/{idTec}/salidas`.
- **Web:**
  - lógica pura `panel/salida.ts`;
  - consultas en `asignaciones/api.ts`;
  - ventana `panel/SalidaDiaDialog.tsx`;
  - reloj y etiqueta en `FilaTecnico`;
  - el estado de la ventana en `PanelCarga`.

**Tech Stack:**
- Servidor: Java 17, Spring Boot 3.3, JdbcTemplate, MariaDB; JUnit 5, Mockito, MockMvc, springdoc.
- Web: React 19, TypeScript, TanStack Query, openapi-fetch, Tailwind; Vitest, Testing Library, msw; Playwright.

**Spec:** `docs/superpowers/specs/2026-12-28-salida-del-dia-design.md` (repo raíz, rama `docs_salida_dia`). Manda el spec:
si algo de aquí lo contradice, se para y se pregunta. Prototipo aprobado:
`docs/superpowers/specs/assets/2026-12-28-salida-del-dia-prototipo.html`.

**Rutas** (abreviadas en el plan):
- **S** = `C:/Users/dev/Documents/wt/servidor-salida-dia`: servidor, rama `dev_salida_dia` desde `origin/main` (1.18.4/1.19.0, `4e6d1e6`).
- **W** = `C:/Users/dev/Documents/wt/web-salida-dia`: web, rama `dev_salida_dia` desde `origin/main` (1.19.0, `d303080`).
- **D** = `C:/Users/dev/Documents/wt/docs-salida-dia`: repo raíz, rama `docs_salida_dia`.
- Java: `S/src/main/java/com/reparaciones/servidor/…` (abreviado `…/servidor/`) y `S/src/test/java/com/reparaciones/servidor/…`.

**Orden:** 0 → 1-4 (servidor) → 5-7 (web) → 8 (E2E y prueba visual) → 9 (docs). Cada tarea deja sus pruebas en verde.

## Global Constraints

- The repos are PUBLIC. No person names, technician IDs, IPs or company data in code, tests, commits or docs. Tests use
  «Técnico A», «Técnico B»… Private results only in `C:\Users\dev\Documents\Apuntes`.
- Commits have no Co-Authored-By line. Never push, merge or tag (pushing `dev_*` branches is allowed after a private-data
  check; `docs_*` and `main` need the IT lead's explicit OK).
- Every request stays under 15 s; that limit is never raised.
- Do not run full test suites on this PC: only the tests of what the task touches (the commands in each task). CI runs the
  full suite. Vitest on Windows with `VITEST_MAX_WORKERS=3`.
- Shell: Bash (Git Bash). Maven and JDK on PATH; run Maven from the server worktree root.
- Server style: Spanish identifiers and Javadoc; pure logic classes without Spring; JdbcTemplate DAOs; follow the existing code.
- Web: ERP components only (no native `<select>`; `ComboNavy` for the two pickers); no fixed widths without `max-md:`;
  desktop visual test at 0 px except the three `carga-abierta-*` captures (the panel with an ADMIN session shows the clock).
- E2E only in preprod, with data created through the API and cleaned up. Never in production.
- **D1:** the marked hours change ONLY the load panel of today: not jornadas, nivel, racha, objetivo, Estadísticas,
  calibration, glass igualación, nor the automatic glass assignment. Saving never rebuilds a month.
- Valores exactos del spec: salida en punto o y media, entre 06:00 y 21:00; «hasta» de hoy a hoy + 31 días; horas =
  salida − entrada − 30 min si pasa de 6 h; día laborable = lunes a viernes, no festivo (`CalendarioLaboral`), con franja
  en su horario de esa fecha y sin ausencia; salida igual a su salida normal = no se guarda (borra la fila si la había);
  salida no posterior a la entrada de ese día = no se marca (va a `saltados`); ausente gana; tipo de Log `SALIDA_DIA`;
  roles `ADMIN` y `RENDIMIENTO` (403 para el resto); 404 si el técnico no existe o no está activo; 422 con mensaje en
  castellano sin escribir nada.

---

### Task 0: Worktrees y punto de partida

**Files:** ninguno.

- [ ] **Step 1: Crear las ramas desde `origin/main`**

```bash
cd C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q origin && git worktree add C:/Users/dev/Documents/wt/servidor-salida-dia -b dev_salida_dia origin/main
cd C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q origin && git worktree add C:/Users/dev/Documents/wt/web-salida-dia -b dev_salida_dia origin/main
cd C:/Users/dev/Documents/wt/web-salida-dia && npm ci
```

- [ ] **Step 2: Las pruebas que se van a tocar pasan antes de empezar**

```bash
cd C:/Users/dev/Documents/wt/servidor-salida-dia && mvn -q test -Dtest='AusenciaControllerTest,AusenciaDAOTest,CargaTecnicosControllerTest,OpenApiContractTest'
cd C:/Users/dev/Documents/wt/web-salida-dia && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/panel
```
Expected: todo en verde. Si algo falla ya en `main`, se para y se avisa.

---

### Task 1: Servidor — tabla `Salida_dia`, pieza pura `Salidas` y el comentario de la vuelta atrás

**Files:**
- Create: `S/sql/migracion-salida-dia.sql`
- Modify: `S/sql/crear_bd.sql` (justo después del bloque `CREATE TABLE Ausencia`)
- Modify: `S/sql/vuelta-atras-objetivo-racha.sql` (solo la cabecera de comentarios)
- Create: `…/servidor/administracion/Salidas.java`
- Test: `S/src/test/java/com/reparaciones/servidor/administracion/SalidasTest.java`

**Interfaces:**
- Produces (todo `public` en `com.reparaciones.servidor.administracion.Salidas`):
  - `DateTimeFormatter HM` (`"HH:mm"`); `LocalTime PRIMERA = 06:00`, `ULTIMA = 21:00`; `int MAX_DIAS = 31`;
  - `record Marca(LocalTime salida, String por)`: `por` es el nombre de quien la marcó, o null;
  - `record DiaLab(LocalDate fecha, LocalTime entrada, LocalTime salidaNormal)`;
  - `record Salto(LocalDate fecha, LocalTime entrada)`;
  - `record Plan(List<LocalDate> poner, List<LocalDate> quitar, List<Salto> saltados)` con `boolean vacio()`;
  - `static LocalTime queVale(Horario h, DayOfWeek dia, LocalTime salida)`;
  - `static double horas(Horario h, DayOfWeek dia, LocalTime salida)`;
  - `static List<DiaLab> laborables(Periodos periodos, Set<LocalDate> festivos, Set<LocalDate> ausencias, LocalDate desde, LocalDate hasta)`;
  - `static Plan planear(List<DiaLab> dias, LocalTime salida, Map<LocalDate, LocalTime> ya)`;
  - `static LocalTime leerSalida(String texto)`: valida y lanza 422;
  - `static String textoLog(String nombre, LocalTime salida, List<LocalDate> puestos, List<LocalDate> quitados)`;
  - API: `record Dia(LocalDate fecha, String entrada, String salidaNormal)`,
    `record Marcada(LocalDate fecha, String salida, String por)`, `record Saltado(LocalDate fecha, String entrada)`,
    `record Vista(LocalDate hoy, String entradaHoy, String salidaNormalHoy, List<Dia> dias, List<Marcada> marcadas, List<Saltado> saltados)`,
    `record Cambio(String salida, LocalDate hasta, List<LocalDate> quitar)`.

- [ ] **Step 1: La migración y `crear_bd.sql`**

`S/sql/migracion-salida-dia.sql`:

```sql
-- 1.20.0 · «Sale hoy a las…» (spec 2026-12-28-salida-del-dia). Solo añade: una tabla vacía.
-- Sin filas, el panel de carga usa el horario de cada técnico (como hasta ahora).
-- Vuelta atrás (con el servidor anterior ya puesto): DROP TABLE Salida_dia;
-- Se lanza ANTES de arrancar el servidor nuevo (si no, la carga del panel sale con un warn y sin salidas).

CREATE TABLE IF NOT EXISTS Salida_dia (
    ID_TEC     INT      NOT NULL,
    FECHA      DATE     NOT NULL,
    SALIDA     TIME     NOT NULL,
    CREADO_POR INT      NULL,                              -- ID_USU de quien lo marcó
    CREADO_AT  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_salida_dia_fecha (FECHA),
    CONSTRAINT FK_SALIDA_DIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
```

En `S/sql/crear_bd.sql`, justo después del `CREATE TABLE Ausencia (…);`:

```sql

-- Salida de un día distinta de la de su horario («Sale hoy a las…», 1.20.0). Solo la lee el panel de carga de hoy.
CREATE TABLE Salida_dia (
    ID_TEC     INT      NOT NULL,
    FECHA      DATE     NOT NULL,
    SALIDA     TIME     NOT NULL,
    CREADO_POR INT      NULL,                              -- ID_USU de quien lo marcó
    CREADO_AT  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_salida_dia_fecha (FECHA),
    CONSTRAINT FK_SALIDA_DIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
```

- [ ] **Step 2: La cabecera de `vuelta-atras-objetivo-racha.sql` (spec §8)**

Sustituir las dos primeras líneas de la cabecera:

```sql
-- vuelta-atras-objetivo-racha.sql — deshace sql/migracion-objetivo-racha.sql. Las columnas nuevas se quedan (la 1.18.2 no
-- las lee). El mes en curso se borra para que la 1.18.2 lo rehaga con su regla.
```

por:

```sql
-- vuelta-atras-objetivo-racha.sql — deshace sql/migracion-objetivo-racha.sql. Las columnas nuevas se quedan (la 1.18.3, o
-- la versión anterior a la 1.18.4 que haya, no las lee). El mes en curso se borra para que esa versión lo rehaga con su regla.
-- Si OBJ_PESO_MEJOR ya no está en 25 (se cambió en Objetivos), el UPDATE no lo toca: se queda el valor que se eligió.
```

y en el paso `c)` de «ORDEN OBLIGATORIO», «Arrancar la 1.18.2» pasa a «Arrancar la versión anterior». **No se cambia
ninguna sentencia SQL.**

- [ ] **Step 3: Las pruebas de `Salidas` (fallan: la clase no existe)**

`S/src/test/java/com/reparaciones/servidor/administracion/SalidasTest.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import org.junit.jupiter.api.Test;
import org.springframework.web.server.ResponseStatusException;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.EnumMap;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;

/** «Sale hoy a las…» (spec 2026-12-28-salida-del-dia §4 y §5): horas, días que se marcan y texto del Log. */
class SalidasTest {

    static final LocalDate LUNES = LocalDate.of(2026, 12, 28);
    static LocalTime t(String hm) { return LocalTime.parse(hm); }

    /** De lunes a viernes de 8:30 a 14:30 (6 h); el miércoles de 15:00 a 21:00. */
    static Horario reducida() {
        Map<DayOfWeek, Horario.Franja> m = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : List.of(DayOfWeek.MONDAY, DayOfWeek.TUESDAY, DayOfWeek.THURSDAY, DayOfWeek.FRIDAY))
            m.put(d, new Horario.Franja(t("08:30"), t("14:30")));
        m.put(DayOfWeek.WEDNESDAY, new Horario.Franja(t("15:00"), t("21:00")));
        return new Horario(m, true);
    }

    @Test void conSalidaLasHorasSalenDeSuEntradaYLaSalidaConLaComida() {
        Horario h = reducida();
        assertEquals(6.0, Salidas.horas(h, DayOfWeek.MONDAY, null), 1e-9);
        assertEquals(9.0, Salidas.horas(h, DayOfWeek.MONDAY, t("18:00")), 1e-9);    // 9,5 h − 30 min
        assertEquals(8.0, Salidas.horas(h, DayOfWeek.MONDAY, t("17:00")), 1e-9);
        assertEquals(4.0, Salidas.horas(h, DayOfWeek.MONDAY, t("12:30")), 1e-9);    // se va antes: sin comida
        assertEquals(6.0, Salidas.horas(h, DayOfWeek.MONDAY, t("14:30")), 1e-9);
    }

    @Test void unaSalidaQueNoEsPosteriorALaEntradaNoVale() {
        Horario h = reducida();
        assertNull(Salidas.queVale(h, DayOfWeek.WEDNESDAY, t("13:00")));
        assertNull(Salidas.queVale(h, DayOfWeek.WEDNESDAY, t("15:00")));
        assertEquals(6.0, Salidas.horas(h, DayOfWeek.WEDNESDAY, t("13:00")), 1e-9);   // valen las de su horario
        assertNull(Salidas.queVale(h, DayOfWeek.SATURDAY, t("18:00")));               // sin franja
        assertEquals(0.0, Salidas.horas(h, DayOfWeek.SATURDAY, t("18:00")), 1e-9);
        assertEquals(t("18:00"), Salidas.queVale(h, DayOfWeek.MONDAY, t("18:00")));
    }

    @Test void laborablesSaltaFinDeSemanaFestivoAusenciaYDiasSinFranja() {
        Periodos p = new Periodos(List.of(new Periodos.Periodo(LocalDate.of(2026, 1, 1), reducida())));
        Set<LocalDate> festivos = Set.of(LocalDate.of(2027, 1, 1));
        Set<LocalDate> ausencias = Set.of(LocalDate.of(2026, 12, 31));
        List<Salidas.DiaLab> d = Salidas.laborables(p, festivos, ausencias, LUNES, LocalDate.of(2027, 1, 4));
        assertEquals(List.of(LocalDate.of(2026, 12, 28), LocalDate.of(2026, 12, 29), LocalDate.of(2026, 12, 30), LocalDate.of(2027, 1, 4)),
                d.stream().map(Salidas.DiaLab::fecha).toList());
        assertEquals(t("15:00"), d.get(2).entrada());
        assertEquals(t("21:00"), d.get(2).salidaNormal());
    }

    @Test void planearPoneSustituyeBorraLaNormalYSaltaLaQueNoCuadra() {
        List<Salidas.DiaLab> dias = List.of(
                new Salidas.DiaLab(LocalDate.of(2026, 12, 28), t("08:30"), t("14:30")),
                new Salidas.DiaLab(LocalDate.of(2026, 12, 29), t("08:30"), t("14:30")),
                new Salidas.DiaLab(LocalDate.of(2026, 12, 30), t("15:00"), t("21:00")));
        Map<LocalDate, LocalTime> ya = Map.of(LocalDate.of(2026, 12, 29), t("13:00"));

        Salidas.Plan p = Salidas.planear(dias, t("13:00"), ya);
        assertEquals(List.of(LocalDate.of(2026, 12, 28)), p.poner());                 // el 29 ya está a las 13:00
        assertEquals(List.of(), p.quitar());
        assertEquals(List.of(new Salidas.Salto(LocalDate.of(2026, 12, 30), t("15:00"))), p.saltados());

        Salidas.Plan normal = Salidas.planear(dias.subList(0, 2), t("14:30"), ya);
        assertEquals(List.of(), normal.poner());
        assertEquals(List.of(LocalDate.of(2026, 12, 29)), normal.quitar());           // vuelve a su salida normal

        assertTrue(Salidas.planear(dias.subList(1, 2), t("13:00"), ya).vacio());
    }

    @Test void leerSalidaSoloEnPuntoOYMediaDe6A21() {
        assertEquals(t("18:00"), Salidas.leerSalida("18:00"));
        assertEquals(t("06:00"), Salidas.leerSalida("06:00"));
        assertEquals(t("21:00"), Salidas.leerSalida("21:00"));
        for (String mal : List.of("18:15", "5:30", "05:30", "21:30", "8:00", "abc", ""))
            assertEquals(422, assertThrows(ResponseStatusException.class, () -> Salidas.leerSalida(mal)).getStatusCode().value(), mal);
    }

    @Test void textoDelLog() {
        assertEquals("Salida de Técnico A: 18:00 el 28/12, 29/12 (2 días)",
                Salidas.textoLog("Técnico A", t("18:00"), List.of(LocalDate.of(2026, 12, 29), LocalDate.of(2026, 12, 28)), List.of()));
        assertEquals("Salida de Técnico A: 18:00 el 28/12 (1 día); quitada el 30/12",
                Salidas.textoLog("Técnico A", t("18:00"), List.of(LocalDate.of(2026, 12, 28)), List.of(LocalDate.of(2026, 12, 30))));
        assertEquals("Salida de Técnico A: quitada el 29/12",
                Salidas.textoLog("Técnico A", null, List.of(), List.of(LocalDate.of(2026, 12, 29))));
    }
}
```

- [ ] **Step 4: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest=SalidasTest`
Expected: FAIL de compilación (`Salidas` no existe).

- [ ] **Step 5: `Salidas.java`**

`…/servidor/administracion/Salidas.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.controller.ValidacionUsuarios;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import io.swagger.v3.oas.annotations.media.Schema;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * «Sale hoy a las…» (spec 2026-12-28-salida-del-dia): la salida de un día distinta de la de su horario, para que el panel de
 * carga de hoy vaya sobre las horas de verdad. Solo la usa el panel (D1): ni jornadas, ni nivel, ni estadísticas. Puro.
 */
public final class Salidas {

    private Salidas() {}

    public static final DateTimeFormatter HM = DateTimeFormatter.ofPattern("HH:mm");
    static final DateTimeFormatter DM = DateTimeFormatter.ofPattern("dd/MM");
    public static final LocalTime PRIMERA = LocalTime.of(6, 0), ULTIMA = LocalTime.of(21, 0);
    /** Hasta cuántos días después de hoy se puede marcar con «Hasta el…». */
    public static final int MAX_DIAS = 31;
    private static final Pattern EN_PUNTO_O_Y_MEDIA = Pattern.compile("([01]\\d|2[0-3]):(00|30)");
    static final String MSG_SALIDA = "La salida va en punto o y media, de 6:00 a 21:00.";

    /** Una salida guardada: la hora y el nombre de quien la marcó (null si esa persona ya no existe). */
    public record Marca(LocalTime salida, String por) {}

    /** Un día laborable del técnico con la entrada y la salida de su horario. */
    public record DiaLab(LocalDate fecha, LocalTime entrada, LocalTime salidaNormal) {}

    /** Un día del rango que no se marca porque la salida no es posterior a su entrada. */
    public record Salto(LocalDate fecha, LocalTime entrada) {}

    /** Lo que hace un «Guardar»: días a poner (o sustituir), días que vuelven a su salida normal y días saltados. */
    public record Plan(List<LocalDate> poner, List<LocalDate> quitar, List<Salto> saltados) {
        public boolean vacio() { return poner.isEmpty() && quitar.isEmpty(); }
    }

    /** La salida si vale ese día: hay franja y es posterior a la entrada. null si no (spec §4). */
    public static LocalTime queVale(Horario h, DayOfWeek dia, LocalTime salida) {
        if (salida == null) return null;
        Horario.Franja f = h.franjaDe(dia);
        return f != null && salida.isAfter(f.entrada()) ? salida : null;
    }

    /** Horas del día con la salida (si vale), con la misma regla de la comida que el horario; si no, las de su horario. */
    public static double horas(Horario h, DayOfWeek dia, LocalTime salida) {
        LocalTime s = queVale(h, dia, salida);
        return s == null ? h.horasDe(dia) : Horario.horas(new Horario.Franja(h.franjaDe(dia).entrada(), s));
    }

    /** Días laborables del técnico de {@code desde} a {@code hasta} (los dos incluidos): de lunes a viernes, no festivo, con
     *  franja en su horario de esa fecha y sin ausencia. */
    public static List<DiaLab> laborables(Periodos periodos, Set<LocalDate> festivos, Set<LocalDate> ausencias,
                                          LocalDate desde, LocalDate hasta) {
        List<DiaLab> out = new ArrayList<>();
        for (LocalDate d = desde; !d.isAfter(hasta); d = d.plusDays(1)) {
            if (!CalendarioLaboral.esLaborable(d, festivos) || ausencias.contains(d)) continue;
            Horario.Franja f = periodos.en(d).franjaDe(d.getDayOfWeek());
            if (f != null) out.add(new DiaLab(d, f.entrada(), f.salida()));
        }
        return out;
    }

    /** Marcar «sale a las {@code salida}» en esos días, con lo que ya hay ({@code ya}, fecha → salida guardada): su salida
     *  normal no se guarda (borra la que hubiera), una salida no posterior a la entrada se salta, y lo que ya está igual no
     *  se toca. */
    public static Plan planear(List<DiaLab> dias, LocalTime salida, Map<LocalDate, LocalTime> ya) {
        List<LocalDate> poner = new ArrayList<>(), quitar = new ArrayList<>();
        List<Salto> saltados = new ArrayList<>();
        for (DiaLab d : dias) {
            LocalTime actual = ya.get(d.fecha());
            if (salida.equals(d.salidaNormal())) {
                if (actual != null) quitar.add(d.fecha());
                continue;
            }
            if (!salida.isAfter(d.entrada())) {
                saltados.add(new Salto(d.fecha(), d.entrada()));
                continue;
            }
            if (!salida.equals(actual)) poner.add(d.fecha());
        }
        return new Plan(poner, quitar, saltados);
    }

    /** «18:00» → 18:00. 422 si no va en punto o y media, o queda fuera de 6:00-21:00. */
    public static LocalTime leerSalida(String texto) {
        if (texto == null || !EN_PUNTO_O_Y_MEDIA.matcher(texto).matches()) throw ValidacionUsuarios.regla(MSG_SALIDA);
        LocalTime s = LocalTime.parse(texto);
        if (s.isBefore(PRIMERA) || s.isAfter(ULTIMA)) throw ValidacionUsuarios.regla(MSG_SALIDA);
        return s;
    }

    /** «Salida de Técnico A: 18:00 el 28/12, 29/12 (2 días); quitada el 30/12». */
    public static String textoLog(String nombre, LocalTime salida, List<LocalDate> puestos, List<LocalDate> quitados) {
        StringJoiner j = new StringJoiner("; ", "Salida de " + nombre + ": ", "");
        if (!puestos.isEmpty())
            j.add(salida.format(HM) + " el " + fechas(puestos) + " (" + puestos.size() + (puestos.size() == 1 ? " día)" : " días)"));
        if (!quitados.isEmpty()) j.add("quitada el " + fechas(quitados));
        return j.toString();
    }

    private static String fechas(List<LocalDate> dias) {
        return dias.stream().sorted().map(d -> d.format(DM)).collect(Collectors.joining(", "));
    }

    // ── Lo que viaja por la API (spec §5) ────────────────────────────────────────────────────────────────────────────

    /** Un día laborable para el «Hasta el…» de la ventana. */
    public record Dia(LocalDate fecha, String entrada, String salidaNormal) {}

    /** Un día marcado de hoy en adelante. */
    public record Marcada(LocalDate fecha, String salida, @Schema(nullable = true) String por) {}

    /** Un día del último «Guardar» que no se marcó porque entra a esa hora o después. */
    public record Saltado(LocalDate fecha, String entrada) {}

    /** Lo que pinta la ventana. entradaHoy y salidaNormalHoy, null si hoy no tiene franja; saltados, vacío salvo en la
     *  respuesta de un PUT que marca. */
    public record Vista(LocalDate hoy, @Schema(nullable = true) String entradaHoy, @Schema(nullable = true) String salidaNormalHoy,
                        List<Dia> dias, List<Marcada> marcadas, List<Saltado> saltados) {}

    /** Cuerpo del PUT: o {@code salida} (con {@code hasta}, o sin él para solo hoy), o {@code quitar}. */
    public record Cambio(@Schema(nullable = true) String salida, @Schema(nullable = true) LocalDate hasta,
                         @Schema(nullable = true) List<LocalDate> quitar) {}
}
```

- [ ] **Step 6: Comprobar que pasa**

Run: `cd S && mvn -q test -Dtest=SalidasTest`
Expected: PASS (6 pruebas).

- [ ] **Step 7: Commit**

```bash
cd S && git add sql/migracion-salida-dia.sql sql/crear_bd.sql sql/vuelta-atras-objetivo-racha.sql src/main/java/com/reparaciones/servidor/administracion/Salidas.java src/test/java/com/reparaciones/servidor/administracion/SalidasTest.java
git commit -m "feat(carga): tabla Salida_dia y pieza pura Salidas (horas con la salida del día, días que se marcan, Log); la vuelta atrás de la 1.18.4 ya no habla de la 1.18.2"
```

---

### Task 2: Servidor — leer y escribir salidas en `AusenciaDAO`

Van en `AusenciaDAO` y no en un DAO nuevo a propósito: `CargaAsignacionesService` ya depende de él y 43 clases de prueba lo
simulan con `@MockBean`. Un DAO nuevo obligaría a simularlo en todas; si no, cada una esperaría a la base al cargar el panel.
Un `AusenciaDAO` simulado devuelve mapas vacíos: «sin salidas».

**Files:**
- Modify: `…/servidor/dao/AusenciaDAO.java`
- Test: `S/src/test/java/com/reparaciones/servidor/dao/SalidasDAOTest.java`

**Interfaces:**
- Consumes: `Salidas.Marca` (Task 1).
- Produces (en `AusenciaDAO`):
  - `Map<Integer, Salidas.Marca> salidasEl(LocalDate dia)`;
  - `Map<LocalDate, Salidas.Marca> salidasDe(int idTec, LocalDate desde, LocalDate hasta)`, ordenado por fecha;
  - `@Transactional void cambiarSalidas(int idTec, Collection<LocalDate> poner, LocalTime salida, Collection<LocalDate> quitar, int idUsu)`.

- [ ] **Step 1: Las pruebas (fallan: los métodos no existen)**

`S/src/test/java/com/reparaciones/servidor/dao/SalidasDAOTest.java`:

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.administracion.Salidas;
import org.junit.jupiter.api.Test;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowCallbackHandler;

import java.sql.Date;
import java.sql.ResultSet;
import java.sql.Time;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** Salida_dia en AusenciaDAO (spec 2026-12-28-salida-del-dia §3). */
class SalidasDAOTest {

    private static ResultSet fila(int idTec, LocalDate fecha, String salida, String nombre) throws Exception {
        ResultSet rs = mock(ResultSet.class);
        when(rs.getInt("ID_TEC")).thenReturn(idTec);
        when(rs.getDate("FECHA")).thenReturn(Date.valueOf(fecha));
        when(rs.getTime("SALIDA")).thenReturn(Time.valueOf(LocalTime.parse(salida)));
        when(rs.getString("NOMBRE")).thenReturn(nombre);
        return rs;
    }

    @Test void salidasElDevuelveLaDeCadaTecnicoConQuienLaMarco() throws Exception {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        LocalDate hoy = LocalDate.of(2026, 12, 28);
        ResultSet a = fila(21, hoy, "18:00", "Responsable"), b = fila(22, hoy, "12:30", null);
        doAnswer(inv -> {
            RowCallbackHandler h = inv.getArgument(1);
            h.processRow(a);
            h.processRow(b);
            return null;
        }).when(jdbc).query(contains("FROM Salida_dia"), any(RowCallbackHandler.class), eq(Date.valueOf(hoy)));

        Map<Integer, Salidas.Marca> m = new AusenciaDAO(jdbc).salidasEl(hoy);
        assertEquals(new Salidas.Marca(LocalTime.of(18, 0), "Responsable"), m.get(21));
        assertEquals(new Salidas.Marca(LocalTime.of(12, 30), null), m.get(22));
    }

    @Test void salidasDeVanPorFecha() throws Exception {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        LocalDate d1 = LocalDate.of(2026, 12, 29), d2 = LocalDate.of(2026, 12, 28);
        ResultSet a = fila(21, d1, "18:00", "R"), b = fila(21, d2, "17:00", "R");
        doAnswer(inv -> {
            RowCallbackHandler h = inv.getArgument(1);
            h.processRow(a);
            h.processRow(b);
            return null;
        }).when(jdbc).query(contains("s.ID_TEC = ?"), any(RowCallbackHandler.class), eq(21), any(), any());

        Map<LocalDate, Salidas.Marca> m = new AusenciaDAO(jdbc).salidasDe(21, d2, d1);
        assertEquals(List.of(d2, d1), List.copyOf(m.keySet()));
    }

    @Test void cambiarSalidasSustituyeYBorra() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        LocalDate d1 = LocalDate.of(2026, 12, 28), d2 = LocalDate.of(2026, 12, 29);
        new AusenciaDAO(jdbc).cambiarSalidas(21, List.of(d1), LocalTime.of(18, 0), List.of(d2), 7);
        verify(jdbc).update(contains("ON DUPLICATE KEY UPDATE"), eq(21), eq(Date.valueOf(d1)), eq(Time.valueOf(LocalTime.of(18, 0))), eq(7));
        verify(jdbc).update(contains("DELETE FROM Salida_dia"), eq(21), eq(Date.valueOf(d2)));
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest=SalidasDAOTest`
Expected: FAIL de compilación (`salidasEl` no existe).

- [ ] **Step 3: Los métodos en `AusenciaDAO`**

Añadir los imports `com.reparaciones.servidor.administracion.Salidas`, `java.sql.ResultSet`, `java.sql.SQLException` y
`java.sql.Time` (los de `java.time.*` y `java.util.*` ya están). Cambiar el Javadoc de la clase a:

```java
/** Tabla Ausencia: días enteros que no viene un técnico (spec 2026-12-17-carga-por-puntos §17). Y tabla Salida_dia: la
 *  salida de un día distinta de la de su horario (spec 2026-12-28-salida-del-dia; van aquí porque la carga del panel ya
 *  depende de este DAO). */
```

Y antes de `nombre(int idTec)`:

```java
    // ── Salida_dia («Sale hoy a las…», spec 2026-12-28-salida-del-dia) ─────────────────────────────────────────────

    static final String SQL_SALIDAS = "SELECT s.ID_TEC, s.FECHA, s.SALIDA, u.NOMBRE FROM Salida_dia s"
            + " LEFT JOIN Usuario u ON u.ID_USU = s.CREADO_POR";

    private static Salidas.Marca marca(ResultSet rs) throws SQLException {
        return new Salidas.Marca(rs.getTime("SALIDA").toLocalTime(), rs.getString("NOMBRE"));
    }

    /** Salidas marcadas para ese día, por técnico. */
    public Map<Integer, Salidas.Marca> salidasEl(LocalDate dia) {
        Map<Integer, Salidas.Marca> out = new HashMap<>();
        jdbc.query(SQL_SALIDAS + " WHERE s.FECHA = ?", rs -> { out.put(rs.getInt("ID_TEC"), marca(rs)); }, Date.valueOf(dia));
        return out;
    }

    /** Salidas marcadas de un técnico en el rango (los dos días incluidos), por fecha. */
    public Map<LocalDate, Salidas.Marca> salidasDe(int idTec, LocalDate desde, LocalDate hasta) {
        Map<LocalDate, Salidas.Marca> out = new TreeMap<>();
        jdbc.query(SQL_SALIDAS + " WHERE s.ID_TEC = ? AND s.FECHA BETWEEN ? AND ?",
                rs -> { out.put(rs.getDate("FECHA").toLocalDate(), marca(rs)); }, idTec, Date.valueOf(desde), Date.valueOf(hasta));
        return out;
    }

    /** Pone (o sustituye) la salida en esos días y borra la de los otros, todo o nada. */
    @Transactional
    public void cambiarSalidas(int idTec, Collection<LocalDate> poner, LocalTime salida, Collection<LocalDate> quitar, int idUsu) {
        for (LocalDate d : poner)
            jdbc.update("INSERT INTO Salida_dia (ID_TEC, FECHA, SALIDA, CREADO_POR) VALUES (?, ?, ?, ?)"
                    + " ON DUPLICATE KEY UPDATE SALIDA = VALUES(SALIDA), CREADO_POR = VALUES(CREADO_POR), CREADO_AT = CURRENT_TIMESTAMP",
                    idTec, Date.valueOf(d), Time.valueOf(salida), idUsu);
        for (LocalDate d : quitar)
            jdbc.update("DELETE FROM Salida_dia WHERE ID_TEC = ? AND FECHA = ?", idTec, Date.valueOf(d));
    }
```

- [ ] **Step 4: Comprobar que pasa**

Run: `cd S && mvn -q test -Dtest='SalidasDAOTest,AusenciaDAOTest'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
cd S && git add src/main/java/com/reparaciones/servidor/dao/AusenciaDAO.java src/test/java/com/reparaciones/servidor/dao/SalidasDAOTest.java
git commit -m "feat(carga): leer y escribir Salida_dia en AusenciaDAO"
```

---

### Task 3: Servidor — el panel de carga usa las horas con la salida de hoy

**Files:**
- Modify: `…/servidor/service/CargaAsignacionesService.java`
- Modify: `…/servidor/model/CargaTecnicosRespuesta.java`
- Modify: `…/servidor/controller/ReparacionController.java` (`getCargaTecnicos` y `filas`)
- Test: `S/src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java`

**Interfaces:**
- Consumes: `Salidas.Marca`, `Salidas.queVale`, `Salidas.horas`, `Salidas.HM` (Task 1); `AusenciaDAO.salidasEl` (Task 2).
- Produces:
  - `CargaAsignacionesService.Estado` con un 6.º campo, `Map<Integer, Salidas.Marca> salidas`;
  - `Salidas.Marca salidaHoy(int idTec, DayOfWeek dia)`;
  - `double horasHoy(int idTec, DayOfWeek dia)`;
  - `FilaCarga` con dos campos al final, `@Schema(nullable = true) String salidaHoy` y `@Schema(nullable = true) String salidaHoyPor`.

- [ ] **Step 1: Las pruebas en `CargaTecnicosControllerTest` (fallan)**

Añadir al final de la clase (los imports que faltan: `java.time.LocalTime`, `java.util.EnumMap`, `java.util.Map`,
`java.util.Set`, `com.reparaciones.servidor.administracion.Salidas`, `com.reparaciones.servidor.util.Horario`,
`static org.mockito.ArgumentMatchers.eq`):

```java
    /** 1.20.0: T2 trabaja de 8:30 a 14:30 TODOS los días; hoy sale a las 18:00 → 9 h hoy, y su % va sobre 9 h. */
    private void t2DeOchoYMediaADosYMedia() {
        mockearTecnicosActivos();
        Map<DayOfWeek, Horario.Franja> todos = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : DayOfWeek.values()) todos.put(d, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        when(horarioDao.vigentes(any())).thenReturn(Map.of(2, new Horario(todos, true)));
        when(dao.getAsignaciones(null)).thenReturn(List.of(asig("A_1", 2, "CLI")));
        when(dao.getAsignacionesCompletadasHoy(any(Timestamp.class))).thenReturn(List.of());
    }

    @Test void conSalidaDeHoyLasHorasSonLasDeEsaSalida() throws Exception {
        t2DeOchoYMediaADosYMedia();
        when(ausenciaDao.salidasEl(any())).thenReturn(Map.of(2, new Salidas.Marca(LocalTime.of(18, 0), "Responsable")));

        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[1].idTec").value(2))
                .andExpect(jsonPath("$.total[1].horasHoy").value(9.0))
                .andExpect(jsonPath("$.total[1].salidaHoy").value("18:00"))
                .andExpect(jsonPath("$.total[1].salidaHoyPor").value("Responsable"))
                .andExpect(jsonPath("$.pedidos[1].salidaHoy").value("18:00"))
                .andExpect(jsonPath("$.total[1].pctPendiente", closeTo(5.0 * 9 / 9, 1e-6)))
                .andExpect(jsonPath("$.total[0].salidaHoy", nullValue()));
    }

    @Test void unaSalidaQueNoEsPosteriorALaEntradaSeIgnora() throws Exception {
        t2DeOchoYMediaADosYMedia();
        when(ausenciaDao.salidasEl(any())).thenReturn(Map.of(2, new Salidas.Marca(LocalTime.of(8, 0), "Responsable")));

        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[1].horasHoy").value(6.0))
                .andExpect(jsonPath("$.total[1].salidaHoy", nullValue()))
                .andExpect(jsonPath("$.total[1].salidaHoyPor", nullValue()));
    }

    @Test void siHoyNoVieneLaSalidaNoCuenta() throws Exception {
        t2DeOchoYMediaADosYMedia();
        when(ausenciaDao.ausentesEl(any())).thenReturn(Set.of(2));
        when(ausenciaDao.salidasEl(any())).thenReturn(Map.of(2, new Salidas.Marca(LocalTime.of(18, 0), "Responsable")));

        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[1].ausente").value(true))
                .andExpect(jsonPath("$.total[1].horasHoy").value(6.0))
                .andExpect(jsonPath("$.total[1].salidaHoy", nullValue()));
    }

    @Test void siFallaLaConsultaDeSalidasSeSigueConElHorario() throws Exception {
        t2DeOchoYMediaADosYMedia();
        when(ausenciaDao.salidasEl(any())).thenThrow(new RuntimeException("sin base"));

        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[1].horasHoy").value(6.0));
    }
```

Nota para quien implementa: si la prueba de `pctPendiente` de `cadaTecnicoLlevaSusHorasDeHoy` usa `5.0 * 9 / 6`, aquí
con 9 h el factor es `5.0 * 9 / 9`. Compruébalo con esa prueba (es el mismo `asig` y la misma fórmula de antes de puntos,
porque `rendimiento` simulado devuelve null).

- [ ] **Step 2: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest=CargaTecnicosControllerTest`
Expected: FAIL (compila: `salidasEl` ya existe tras la Task 2; las pruebas nuevas fallan en `jsonPath`: no hay
`salidaHoy` y `horasHoy` sigue en 6.0).

- [ ] **Step 3: `Estado` con las salidas**

En `CargaAsignacionesService.java` (imports `com.reparaciones.servidor.administracion.Salidas`, `java.time.DayOfWeek`):

```java
    /** Abiertas (las tres categorías) + completadas hoy; cerradasHoy vacío si esa consulta falla. inicioHoy: el corte
     *  de las completadas hoy en la zona de la JVM, para saber qué «por cerrar» se marcó hoy (spec 2026-11-16 §2).
     *  horarios: el de hoy de cada técnico con periodos (1.11.0); vacío si esa consulta falla (todos con el del taller).
     *  ausentes: quién no viene hoy (spec §17); vacío si esa consulta falla. salidas: la salida marcada hoy de cada uno
     *  («Sale hoy a las…», 1.20.0); vacío si esa consulta falla. Solo las usa la carga del panel ({@link #horasHoy}); la
     *  glass automática sigue con {@link #horarioDe} (D1). */
    public record Estado(List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy, LocalDateTime inicioHoy,
                         Map<Integer, Horario> horarios, Set<Integer> ausentes, Map<Integer, Salidas.Marca> salidas) {
        public Horario horarioDe(int idTec) {
            return horarios.getOrDefault(idTec, Horario.TALLER);
        }

        /** La salida marcada hoy si vale (spec 2026-12-28 §4): no es ausente y es posterior a su entrada de hoy. null si no. */
        public Salidas.Marca salidaHoy(int idTec, DayOfWeek dia) {
            Salidas.Marca m = salidas.get(idTec);
            if (m == null || ausentes.contains(idTec)) return null;
            return Salidas.queVale(horarioDe(idTec), dia, m.salida()) == null ? null : m;
        }

        /** Horas de hoy para el panel de carga: con la salida marcada si vale; si no, las de su horario. */
        public double horasHoy(int idTec, DayOfWeek dia) {
            Salidas.Marca m = salidaHoy(idTec, dia);
            return Salidas.horas(horarioDe(idTec), dia, m == null ? null : m.salida());
        }
    }
```

Y en `cargar()`, después del bloque de `ausentes`:

```java
        Map<Integer, Salidas.Marca> salidas;
        try {
            salidas = ausenciaDao.salidasEl(LocalDate.now(Jornada.MADRID));
        } catch (RuntimeException e) {
            // degradación deliberada: sin las salidas del día, el panel va con el horario de cada uno
            log.warn("AusenciaDAO.salidasEl() falló; la carga sale con el horario de cada uno", e);
            salidas = Map.of();
        }
        return new Estado(abiertas, cerradasHoy, corte.toLocalDateTime(), horarios, ausentes, salidas);
```

(sustituye al `return new Estado(…)` de antes).

- [ ] **Step 4: Los dos campos de `FilaCarga`**

En `CargaTecnicosRespuesta.java`, al final del Javadoc de `FilaCarga` añadir « salidaHoy: la salida marcada hoy que vale
(«18:00»), con salidaHoyPor = quién la marcó; null sin salida (spec 2026-12-28-salida-del-dia §4.1). horasHoy ya va con esa
salida.» y al final de los componentes:

```java
                            boolean ausente,
                            @Schema(nullable = true) String salidaHoy,
                            @Schema(nullable = true) String salidaHoyPor) {}
```

- [ ] **Step 5: `ReparacionController`**

Import `com.reparaciones.servidor.administracion.Salidas`. En `getCargaTecnicos`:

```java
        java.util.function.ToDoubleFunction<Integer> horasHoy = id -> estado.horasHoy(id, dia);
```

En `filas(…)`, dentro del `map`:

```java
                    var horario = estado.horarioDe(t.getIdTec());
                    double horas = estado.horasHoy(t.getIdTec(), dia);
                    Salidas.Marca salida = estado.salidaHoy(t.getIdTec(), dia);
```

y el `new CargaTecnicosRespuesta.FilaCarga(…)` termina en:

```java
                            conPuntos ? (nivel == null || nivel.usaMediana()) : null, ausente,
                            salida == null ? null : salida.salida().format(Salidas.HM),
                            salida == null ? null : salida.por());
```

`GlassController` **no se toca** (sigue con `estado.horarioDe(id).horasSemana()`).

- [ ] **Step 6: Comprobar que pasa**

Run: `cd S && mvn -q test -Dtest='CargaTecnicosControllerTest,CargaTecnicosHorarioTest,CargaTecnicosTest,OpenApiContractTest'`
Expected: PASS. `grep -c '"salidaHoy"' target/openapi.json` → 1 o más.

- [ ] **Step 7: Commit**

```bash
cd S && git add src/main/java/com/reparaciones/servidor/service/CargaAsignacionesService.java src/main/java/com/reparaciones/servidor/model/CargaTecnicosRespuesta.java src/main/java/com/reparaciones/servidor/controller/ReparacionController.java src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java
git commit -m "feat(carga): el panel de carga va sobre las horas con la salida de hoy (salidaHoy y salidaHoyPor en la fila)"
```

---

### Task 4: Servidor — `SalidaDiaController` (`GET` y `PUT /api/tecnicos/{idTec}/salidas`)

**Files:**
- Create: `…/servidor/administracion/SalidaDiaController.java`
- Test: `S/src/test/java/com/reparaciones/servidor/administracion/SalidaDiaControllerTest.java`

**Interfaces:**
- Consumes:
  - de la Task 1, `Salidas.*`;
  - de la Task 2, `AusenciaDAO.salidasDe`, `cambiarSalidas` y `deTecnico`, que ya existía;
  - ya existentes: `TecnicoDAO.getAllActivos()`, `HorarioDAO.periodos(int)`, `CalendarioLaboral.festivos()`,
    `LogDAO.insertar(int, String, String)`, `RendimientoService.hoy()` y `ValidacionUsuarios.regla(String)`.
- Produces:
  - `GET /api/tecnicos/{idTec}/salidas` devuelve `Salidas.Vista`;
  - `PUT /api/tecnicos/{idTec}/salidas` recibe `Salidas.Cambio` y devuelve `Salidas.Vista`, con `saltados` relleno al marcar;
  - los dos solo para `ADMIN` y `RENDIMIENTO`.

- [ ] **Step 1: Las pruebas (fallan: el controlador no existe)**

`S/src/test/java/com/reparaciones/servidor/administracion/SalidaDiaControllerTest.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.rendimiento.RendimientoService;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.*;

import static org.hamcrest.Matchers.hasSize;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.put;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/** /api/tecnicos/{idTec}/salidas (spec 2026-12-28-salida-del-dia §5): ADMIN y RENDIMIENTO; vista, marcar, quitar, reglas y Log. */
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
class SalidaDiaControllerTest {

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;
    @MockBean TecnicoDAO tecnicoDao;
    @MockBean HorarioDAO horarioDao;
    @MockBean AusenciaDAO ausenciaDao;
    @MockBean CalendarioLaboral calendario;
    @MockBean LogDAO logDao;
    @MockBean RendimientoService rendimiento;

    static final LocalDate HOY = LocalDate.of(2026, 12, 28);   // lunes
    static LocalTime t(String hm) { return LocalTime.parse(hm); }

    private String token(Set<Rol> roles) {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", roles, null, 0));
    }
    private String rendimiento() { return token(Set.of(Rol.RENDIMIENTO)); }

    /** Técnico 21: de lunes a viernes de 8:30 a 14:30; el miércoles de 15:00 a 21:00. Festivo el 01/01; no viene el 31/12. */
    @BeforeEach void montar() {
        when(rendimiento.hoy()).thenReturn(HOY);
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(new Tecnico(21, "Técnico A", true, false)));
        when(calendario.festivos()).thenReturn(Set.of(LocalDate.of(2027, 1, 1)));
        Map<DayOfWeek, Horario.Franja> m = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : List.of(DayOfWeek.MONDAY, DayOfWeek.TUESDAY, DayOfWeek.THURSDAY, DayOfWeek.FRIDAY))
            m.put(d, new Horario.Franja(t("08:30"), t("14:30")));
        m.put(DayOfWeek.WEDNESDAY, new Horario.Franja(t("15:00"), t("21:00")));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of(new Periodos.Periodo(LocalDate.of(2026, 1, 1), new Horario(m, true)))));
        when(ausenciaDao.deTecnico(eq(21), any(), any())).thenReturn(new TreeSet<>(Set.of(LocalDate.of(2026, 12, 31))));
    }

    @Test void tecnicoYLogisticaNoEntran() throws Exception {
        for (String tk : List.of(token(Set.of(Rol.TECNICO)), token(Set.of(Rol.LOGISTICA)))) {
            mvc.perform(get("/api/tecnicos/21/salidas").header("Authorization", tk)).andExpect(status().isForbidden());
            mvc.perform(put("/api/tecnicos/21/salidas").header("Authorization", tk).contentType(MediaType.APPLICATION_JSON)
                    .content("{\"salida\":\"18:00\"}")).andExpect(status().isForbidden());
        }
        verifyNoInteractions(logDao);
        verify(ausenciaDao, never()).cambiarSalidas(anyInt(), any(), any(), any(), anyInt());
    }

    @Test void adminTambienEntra() throws Exception {
        mvc.perform(get("/api/tecnicos/21/salidas").header("Authorization", token(Set.of(Rol.ADMIN)))).andExpect(status().isOk());
    }

    @Test void tecnicoQueNoExisteEs404() throws Exception {
        mvc.perform(get("/api/tecnicos/99/salidas").header("Authorization", rendimiento())).andExpect(status().isNotFound());
    }

    @Test void laVistaTraeSuFranjaDeHoySusDiasYLasMarcadas() throws Exception {
        when(ausenciaDao.salidasDe(eq(21), any(), any())).thenReturn(new TreeMap<>(Map.of(
                HOY, new Salidas.Marca(t("18:00"), "Responsable"))));
        mvc.perform(get("/api/tecnicos/21/salidas").header("Authorization", rendimiento()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.hoy").value("2026-12-28"))
                .andExpect(jsonPath("$.entradaHoy").value("08:30"))
                .andExpect(jsonPath("$.salidaNormalHoy").value("14:30"))
                .andExpect(jsonPath("$.dias[0].fecha").value("2026-12-28"))
                .andExpect(jsonPath("$.dias[2].fecha").value("2026-12-30"))
                .andExpect(jsonPath("$.dias[2].entrada").value("15:00"))
                .andExpect(jsonPath("$.dias[3].fecha").value("2027-01-04"))   // sin el 31/12 (no viene), el 01/01 ni el finde
                .andExpect(jsonPath("$.marcadas[0].salida").value("18:00"))
                .andExpect(jsonPath("$.marcadas[0].por").value("Responsable"))
                .andExpect(jsonPath("$.saltados", hasSize(0)));
    }

    @Test void marcarHastaUnDiaPoneLosLaborablesSaltaLosQueNoCuadranYDejaLog() throws Exception {
        mvc.perform(put("/api/tecnicos/21/salidas").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                        .content("{\"salida\":\"13:00\",\"hasta\":\"2027-01-04\"}"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.saltados[0].fecha").value("2026-12-30"))
                .andExpect(jsonPath("$.saltados[0].entrada").value("15:00"));
        verify(ausenciaDao).cambiarSalidas(21,
                List.of(LocalDate.of(2026, 12, 28), LocalDate.of(2026, 12, 29), LocalDate.of(2027, 1, 4)), t("13:00"), List.of(), 1);
        verify(logDao).insertar(1, "SALIDA_DIA", "Salida de Técnico A: 13:00 el 28/12, 29/12, 04/01 (3 días)");
    }

    @Test void sinHastaEsSoloHoyYSuSalidaNormalBorraLaDeHoy() throws Exception {
        when(ausenciaDao.salidasDe(eq(21), any(), any())).thenReturn(new TreeMap<>(Map.of(HOY, new Salidas.Marca(t("18:00"), "R"))));
        mvc.perform(put("/api/tecnicos/21/salidas").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                .content("{\"salida\":\"14:30\"}")).andExpect(status().isOk());
        verify(ausenciaDao).cambiarSalidas(21, List.of(), t("14:30"), List.of(HOY), 1);
        verify(logDao).insertar(1, "SALIDA_DIA", "Salida de Técnico A: quitada el 28/12");
    }

    @Test void sinCambiosNoEscribeNiDejaLog() throws Exception {
        mvc.perform(put("/api/tecnicos/21/salidas").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                .content("{\"salida\":\"14:30\"}")).andExpect(status().isOk());
        verify(ausenciaDao, never()).cambiarSalidas(anyInt(), any(), any(), any(), anyInt());
        verifyNoInteractions(logDao);
    }

    @Test void quitarSoloBorraLosQueEstan() throws Exception {
        when(ausenciaDao.salidasDe(eq(21), any(), any())).thenReturn(new TreeMap<>(Map.of(
                LocalDate.of(2026, 12, 29), new Salidas.Marca(t("18:00"), "R"))));
        mvc.perform(put("/api/tecnicos/21/salidas").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                .content("{\"quitar\":[\"2026-12-29\",\"2026-12-30\"]}")).andExpect(status().isOk());
        verify(ausenciaDao).cambiarSalidas(21, List.of(), null, List.of(LocalDate.of(2026, 12, 29)), 1);
        verify(logDao).insertar(1, "SALIDA_DIA", "Salida de Técnico A: quitada el 29/12");
    }

    @Test void reglasDel422SinEscribir() throws Exception {
        for (String cuerpo : List.of(
                "{}",                                                   // ni salida ni quitar
                "{\"salida\":\"18:00\",\"quitar\":[\"2026-12-29\"]}",  // las dos cosas
                "{\"salida\":\"18:15\"}",                               // no en punto ni y media
                "{\"salida\":\"21:30\"}",                               // pasa de las 21:00
                "{\"salida\":\"18:00\",\"hasta\":\"2026-12-27\"}",     // antes de hoy
                "{\"salida\":\"18:00\",\"hasta\":\"2027-01-29\"}",     // más de 31 días
                "{\"quitar\":[\"2026-12-27\"]}",                       // un día pasado
                "{\"quitar\":[null]}")) {
            mvc.perform(put("/api/tecnicos/21/salidas").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                    .content(cuerpo)).andExpect(status().isUnprocessableEntity());
        }
        verify(ausenciaDao, never()).cambiarSalidas(anyInt(), any(), any(), any(), anyInt());
        verifyNoInteractions(logDao);
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest=SalidaDiaControllerTest`
Expected: FAIL (404 en todas las rutas: el controlador no existe).

- [ ] **Step 3: `SalidaDiaController.java`**

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.controller.ValidacionUsuarios;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.rendimiento.RendimientoService;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDate;
import java.time.LocalTime;
import java.util.*;

/**
 * «Sale hoy a las…» desde el reloj del panel de carga (spec 2026-12-28-salida-del-dia §5). ADMIN y RENDIMIENTO. El GET trae
 * lo que pinta la ventana; el PUT marca una salida (solo hoy o hasta un día) o quita días, solo lo que cambia, con su Log
 * ({@code SALIDA_DIA}). No rehace ningún mes: solo cambia la carga del panel (D1).
 */
@RestController
@RequestMapping("/api/tecnicos/{idTec}/salidas")
@PreAuthorize("hasAnyRole('ADMIN','RENDIMIENTO')")
public class SalidaDiaController {

    static final String MSG_NO_TECNICO = "No existe ese técnico o no está activo.";

    private final TecnicoDAO tecnicoDao;
    private final HorarioDAO horarioDao;
    private final AusenciaDAO ausenciaDao;
    private final CalendarioLaboral calendario;
    private final LogDAO logDao;
    private final RendimientoService rendimiento;

    public SalidaDiaController(TecnicoDAO tecnicoDao, HorarioDAO horarioDao, AusenciaDAO ausenciaDao,
                               CalendarioLaboral calendario, LogDAO logDao, RendimientoService rendimiento) {
        this.tecnicoDao = tecnicoDao;
        this.horarioDao = horarioDao;
        this.ausenciaDao = ausenciaDao;
        this.calendario = calendario;
        this.logDao = logDao;
        this.rendimiento = rendimiento;
    }

    @GetMapping
    @ApiResponses({ @ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "404", content = @Content) })
    public Salidas.Vista leer(@PathVariable int idTec) {
        exigir(idTec);
        return vista(idTec, List.of());
    }

    @PutMapping
    @ApiResponses({ @ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "404", content = @Content),
            @ApiResponse(responseCode = "422", content = @Content) })
    public Salidas.Vista cambiar(@PathVariable int idTec, @RequestBody Salidas.Cambio c,
                                 @AuthenticationPrincipal UsuarioPrincipal principal) {
        Tecnico t = exigir(idTec);
        LocalDate hoy = rendimiento.hoy();
        boolean conSalida = c.salida() != null;
        boolean conQuitar = c.quitar() != null && !c.quitar().isEmpty();
        if (!conSalida && !conQuitar) throw regla("Falta la salida o los días a quitar.");
        if (conSalida && conQuitar) throw regla("O una salida o días a quitar, no las dos cosas.");
        if (conQuitar) return quitar(t, c.quitar(), hoy, principal.getIdUsu());

        LocalTime salida = Salidas.leerSalida(c.salida());
        LocalDate fin = c.hasta() == null ? hoy : c.hasta();
        if (fin.isBefore(hoy) || fin.isAfter(hoy.plusDays(Salidas.MAX_DIAS)))
            throw regla("«Hasta» tiene que ser de hoy a " + Salidas.MAX_DIAS + " días.");
        List<Salidas.DiaLab> dias = Salidas.laborables(horarioDao.periodos(idTec), calendario.festivos(),
                ausenciaDao.deTecnico(idTec, hoy, fin), hoy, fin);
        Map<LocalDate, LocalTime> ya = new HashMap<>();
        ausenciaDao.salidasDe(idTec, hoy, fin).forEach((d, m) -> ya.put(d, m.salida()));
        Salidas.Plan p = Salidas.planear(dias, salida, ya);
        if (!p.vacio()) {
            ausenciaDao.cambiarSalidas(idTec, p.poner(), salida, p.quitar(), principal.getIdUsu());
            logDao.insertar(principal.getIdUsu(), "SALIDA_DIA", Salidas.textoLog(t.getNombre(), salida, p.poner(), p.quitar()));
        }
        return vista(idTec, p.saltados());
    }

    private Salidas.Vista quitar(Tecnico t, List<LocalDate> dias, LocalDate hoy, int idUsu) {
        // ArrayList y no List.of(): contains(null) en una lista inmutable lanza NullPointerException (un 500).
        List<LocalDate> pedidos = new ArrayList<>(dias);
        if (pedidos.contains(null)) throw regla("Falta una fecha.");
        if (pedidos.stream().anyMatch(d -> d.isBefore(hoy))) throw regla("Solo se pueden quitar días de hoy en adelante.");
        List<LocalDate> orden = pedidos.stream().distinct().sorted().toList();
        Map<LocalDate, Salidas.Marca> ya = ausenciaDao.salidasDe(t.getIdTec(), orden.get(0), orden.get(orden.size() - 1));
        List<LocalDate> quitados = orden.stream().filter(ya::containsKey).toList();
        if (!quitados.isEmpty()) {
            ausenciaDao.cambiarSalidas(t.getIdTec(), List.of(), null, quitados, idUsu);
            logDao.insertar(idUsu, "SALIDA_DIA", Salidas.textoLog(t.getNombre(), null, List.of(), quitados));
        }
        return vista(t.getIdTec(), List.of());
    }

    private Salidas.Vista vista(int idTec, List<Salidas.Salto> saltados) {
        LocalDate hoy = rendimiento.hoy(), fin = hoy.plusDays(Salidas.MAX_DIAS);
        Periodos periodos = horarioDao.periodos(idTec);
        Horario.Franja f = periodos.en(hoy).franjaDe(hoy.getDayOfWeek());
        List<Salidas.Dia> dias = Salidas.laborables(periodos, calendario.festivos(), ausenciaDao.deTecnico(idTec, hoy, fin), hoy, fin)
                .stream().map(d -> new Salidas.Dia(d.fecha(), d.entrada().format(Salidas.HM), d.salidaNormal().format(Salidas.HM))).toList();
        List<Salidas.Marcada> marcadas = ausenciaDao.salidasDe(idTec, hoy, hoy.plusYears(1)).entrySet().stream()
                .map(e -> new Salidas.Marcada(e.getKey(), e.getValue().salida().format(Salidas.HM), e.getValue().por())).toList();
        List<Salidas.Saltado> salt = saltados.stream()
                .map(s -> new Salidas.Saltado(s.fecha(), s.entrada().format(Salidas.HM))).toList();
        return new Salidas.Vista(hoy, f == null ? null : f.entrada().format(Salidas.HM),
                f == null ? null : f.salida().format(Salidas.HM), dias, marcadas, salt);
    }

    /** 404 si no es un técnico activo. */
    private Tecnico exigir(int idTec) {
        return tecnicoDao.getAllActivos().stream().filter(t -> t.getIdTec() == idTec).findFirst()
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, MSG_NO_TECNICO));
    }

    private static ResponseStatusException regla(String mensaje) {
        return ValidacionUsuarios.regla(mensaje);
    }
}
```

Nota: el `{"quitar":[null]}` de las reglas llega con `conQuitar = true` (la lista no está vacía) y cae en «Falta una
fecha.». Si el `"{}"` llegara con `quitar = []` en vez de null, también es «Falta la salida…» (lista vacía = no quitar).

- [ ] **Step 4: Comprobar que pasa**

Run: `cd S && mvn -q test -Dtest='SalidaDiaControllerTest,SalidasTest,OpenApiContractTest'`
Expected: PASS. `grep -o '"/api/tecnicos/{idTec}/salidas"' target/openapi.json | head -1` sale.

- [ ] **Step 5: Datos privados y commit**

```bash
cd S && git diff origin/main --stat && git diff origin/main | grep -n -i -E -f C:/Users/dev/Documents/Apuntes/patrones-privados.txt | head
git add src/main/java/com/reparaciones/servidor/administracion/SalidaDiaController.java src/test/java/com/reparaciones/servidor/administracion/SalidaDiaControllerTest.java
git commit -m "feat(carga): GET y PUT /api/tecnicos/{idTec}/salidas (marcar solo hoy o hasta un día, quitar, Log SALIDA_DIA)"
```

El `grep` no debe sacar nada nuevo de esta rama.

---

### Task 5: Web — tipos, lógica pura `salida.ts` y consultas

**Files:**
- Modify: `W/api/openapi.json`, `W/src/shared/api/schema.d.ts` (regenerados)
- Modify: `W/src/shared/api/client.ts` (tipos nuevos)
- Create: `W/src/modules/taller/asignaciones/panel/salida.ts`
- Test: `W/src/modules/taller/asignaciones/panel/salida.test.ts`
- Modify: `W/src/modules/taller/asignaciones/api.ts`
- Modify: `W/src/modules/taller/test/fabrica.ts` (`filaCarga` con `salidaHoy: null, salidaHoyPor: null`)

**Interfaces:**
- Consumes: el OpenAPI del servidor (Tasks 3 y 4).
- Produces:
  - tipos en `client.ts`: `VistaSalidas`, `CambioSalidas`, `DiaSalida` y `MarcadaSalida`;
  - en `salida.ts`:
    - `aMin(h)`, `aHHMM(m)`, `horaCorta(h)`, `horas(entrada, salida)`, `formatearHoras(h)`;
    - `fechaCorta(iso)` y `fechaLarga(iso)`;
    - `opcionesHora(entrada, salidaNormal): OpcionCombo[]` y `ULTIMA_SALIDA`;
    - `type Plan`, `planear(v, salida, hasta)`, `hastaPorDefecto(v)` y `lineasResumen(p, salida)`;
  - en `api.ts`: `claveSalidas(idTec)`, `useSalidas(idTec)` y `useCambiarSalidas()`.

- [ ] **Step 1: Regenerar los tipos**

```bash
cd C:/Users/dev/Documents/wt/servidor-salida-dia && mvn -q test -Dtest=OpenApiContractTest
cp C:/Users/dev/Documents/wt/servidor-salida-dia/target/openapi.json C:/Users/dev/Documents/wt/web-salida-dia/api/openapi.json
cd C:/Users/dev/Documents/wt/web-salida-dia && npm run api:types:offline && grep -n "salidaHoy\|SalidasVista\|SalidasCambio" src/shared/api/schema.d.ts | head && git diff --stat
```
Expected: en el diff, solo `api/openapi.json` y `src/shared/api/schema.d.ts`; aparecen `salidaHoy` y los esquemas
`SalidasVista`, `SalidasCambio`, `SalidasDia`, `SalidasMarcada`, `SalidasSaltado` (springdoc nombra los records anidados
como `Externo` + `Interno`, igual que `AusenciasCalendario`). Si el nombre sale distinto, usar el que salga en el paso 2.

- [ ] **Step 2: Los tipos en `client.ts`**

Después de `export type CambioAusencias = …`:

```ts
export type VistaSalidas = components['schemas']['SalidasVista']
export type CambioSalidas = components['schemas']['SalidasCambio']
export type DiaSalida = components['schemas']['SalidasDia']
export type MarcadaSalida = components['schemas']['SalidasMarcada']
```

Y en `W/src/modules/taller/test/fabrica.ts`, en el objeto por defecto de `filaCarga`, añadir `salidaHoy: null, salidaHoyPor: null`
(antes de `...parcial`).

- [ ] **Step 3: Las pruebas de `salida.ts` (fallan)**

`W/src/modules/taller/asignaciones/panel/salida.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import type { VistaSalidas } from '@/shared/api/client'
import { fechaLarga, formatearHoras, hastaPorDefecto, horas, lineasResumen, opcionesHora, planear } from './salida'

// Lunes 28/12/2026. De lunes a viernes de 8:30 a 14:30; el miércoles de 15:00 a 21:00; no viene el 31/12; festivo el 01/01.
const VISTA: VistaSalidas = {
  hoy: '2026-12-28',
  entradaHoy: '08:30',
  salidaNormalHoy: '14:30',
  dias: [
    { fecha: '2026-12-28', entrada: '08:30', salidaNormal: '14:30' },
    { fecha: '2026-12-29', entrada: '08:30', salidaNormal: '14:30' },
    { fecha: '2026-12-30', entrada: '15:00', salidaNormal: '21:00' },
    { fecha: '2027-01-04', entrada: '08:30', salidaNormal: '14:30' },
    { fecha: '2027-01-05', entrada: '08:30', salidaNormal: '14:30' },
  ],
  marcadas: [{ fecha: '2026-12-29', salida: '18:00', por: 'Responsable' }],
  saltados: [],
}

describe('salida del día', () => {
  it('horas con la media hora de comida si pasa de 6 h', () => {
    expect(horas('08:30', '18:00')).toBe(9)
    expect(horas('08:30', '14:30')).toBe(6)
    expect(horas('08:30', '12:30')).toBe(4)
    expect(formatearHoras(4.5)).toBe('4,5')
    expect(formatearHoras(9)).toBe('9')
  })

  it('opciones cada 30 min desde la entrada + 30 hasta las 21:00, con su salida marcada', () => {
    const o = opcionesHora('08:30', '14:30')
    expect(o[0]).toMatchObject({ valor: '09:00', etiqueta: '9:00' })
    expect(o.at(-1)).toMatchObject({ valor: '21:00', etiqueta: '21:00' })
    expect(o).toHaveLength(24)
    expect(o.find((x) => x.valor === '14:30')?.etiqueta).toBe('14:30 · su salida')
    expect(o.find((x) => x.valor === '18:00')?.etiqueta).toBe('18:00 · 9 h')
  })

  it('solo hoy: pone hoy; su salida normal no pone nada', () => {
    expect(planear(VISTA, '18:00', null)).toEqual({ poner: ['2026-12-28'], quitar: [], saltados: [] })
    expect(planear(VISTA, '14:30', null)).toEqual({ poner: [], quitar: [], saltados: [] })
  })

  it('hasta un día: salta lo que no cuadra, no repite lo que ya está y la normal quita lo marcado', () => {
    expect(planear(VISTA, '13:00', '2027-01-04')).toEqual({
      poner: ['2026-12-28', '2026-12-29', '2027-01-04'], quitar: [], saltados: [{ fecha: '2026-12-30', entrada: '15:00' }],
    })
    expect(planear(VISTA, '18:00', '2026-12-29').poner).toEqual(['2026-12-28'])
    expect(planear(VISTA, '14:30', '2026-12-29')).toEqual({ poner: [], quitar: ['2026-12-29'], saltados: [] })
  })

  it('«Hasta el…» viene en el último laborable de esta semana', () => {
    expect(hastaPorDefecto(VISTA)).toBe('2026-12-30')
    expect(hastaPorDefecto({ ...VISTA, dias: VISTA.dias.slice(0, 1) })).toBeNull()
    expect(hastaPorDefecto({ ...VISTA, dias: [VISTA.dias[0], VISTA.dias[3]] })).toBe('2027-01-04')
  })

  it('resumen y fechas', () => {
    expect(fechaLarga('2026-12-30')).toBe('mié 30/12')
    expect(lineasResumen(planear(VISTA, '13:00', '2027-01-04'), '13:00')).toEqual([
      'Se marcarán 3 días hasta las 13:00: 28/12, 29/12, 04/01.',
      'No se marca el 30/12: entra a las 15:00.',
    ])
    expect(lineasResumen(planear(VISTA, '14:30', '2026-12-29'), '14:30')).toEqual(['Vuelve a su salida normal: 29/12.'])
    expect(lineasResumen(planear(VISTA, '14:30', null), '14:30')).toEqual(['No cambia nada.'])
  })
})
```

- [ ] **Step 4: Comprobar que falla**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/panel/salida.test.ts`
Expected: FAIL (no existe `./salida`).

- [ ] **Step 5: `salida.ts`**

```ts
import type { VistaSalidas } from '@/shared/api/client'
import type { OpcionCombo } from '@/shared/ui/ComboNavy'

/** «Sale hoy a las…» (spec 2026-12-28-salida-del-dia §6): lo puro de la ventana. Las reglas son las del servidor
 *  (Salidas.planear); aquí solo sirven para el resumen antes de guardar. El servidor manda. */

export const ULTIMA_SALIDA = '21:00'

export const aMin = (h: string) => Number(h.slice(0, 2)) * 60 + Number(h.slice(3, 5))
export const aHHMM = (m: number) => `${String(Math.floor(m / 60)).padStart(2, '0')}:${String(m % 60).padStart(2, '0')}`
/** «08:30» → «8:30», como el resto del panel. */
export const horaCorta = (h: string) => `${Number(h.slice(0, 2))}:${h.slice(3, 5)}`

/** Horas de una franja con la regla del horario: salida − entrada, menos 30 min si pasa de 6 h. */
export function horas(entrada: string, salida: string): number {
  let d = aMin(salida) - aMin(entrada)
  if (d > 360) d -= 30
  return d / 60
}

export const formatearHoras = (h: number) => (Number.isInteger(h) ? `${h}` : h.toFixed(1).replace('.', ','))

export const fechaCorta = (iso: string) => `${iso.slice(8, 10)}/${iso.slice(5, 7)}`
const DIAS = ['dom', 'lun', 'mar', 'mié', 'jue', 'vie', 'sáb']
export const fechaLarga = (iso: string) => `${DIAS[new Date(`${iso}T12:00:00`).getDay()]} ${fechaCorta(iso)}`

/** Opciones del combo «Sale a las»: cada 30 min desde la entrada + 30 hasta las 21:00, con las horas que salen. */
export function opcionesHora(entrada: string, salidaNormal: string): OpcionCombo[] {
  const out: OpcionCombo[] = []
  for (let m = aMin(entrada) + 30; m <= aMin(ULTIMA_SALIDA); m += 30) {
    const valor = aHHMM(m)
    const nota = valor === salidaNormal ? 'su salida' : `${formatearHoras(horas(entrada, valor))} h`
    out.push({ valor, etiqueta: `${horaCorta(valor)} · ${nota}`, etiquetaBoton: horaCorta(valor) })
  }
  return out
}

export type Plan = { poner: string[]; quitar: string[]; saltados: { fecha: string; entrada: string }[] }

/** Lo que haría «Guardar» (hasta = null: solo hoy), con las mismas reglas que el servidor. */
export function planear(v: VistaSalidas, salida: string, hasta: string | null): Plan {
  const ya = new Map(v.marcadas.map((m) => [m.fecha, m.salida]))
  const dias = v.dias.filter((d) => (hasta === null ? d.fecha === v.hoy : d.fecha >= v.hoy && d.fecha <= hasta))
  const plan: Plan = { poner: [], quitar: [], saltados: [] }
  for (const d of dias) {
    const actual = ya.get(d.fecha)
    if (salida === d.salidaNormal) {
      if (actual) plan.quitar.push(d.fecha)
    } else if (aMin(salida) <= aMin(d.entrada)) {
      plan.saltados.push({ fecha: d.fecha, entrada: d.entrada })
    } else if (actual !== salida) {
      plan.poner.push(d.fecha)
    }
  }
  return plan
}

/** «Hasta el…» de partida: su último día laborable de esta semana (hasta el domingo), sin hoy; si no hay, el último de la
 *  lista; null si no tiene ningún día después de hoy. */
export function hastaPorDefecto(v: VistaSalidas): string | null {
  const despues = v.dias.map((d) => d.fecha).filter((f) => f > v.hoy)
  if (despues.length === 0) return null
  const hoy = new Date(`${v.hoy}T12:00:00`)
  const domingo = new Date(hoy)
  domingo.setDate(hoy.getDate() + ((7 - hoy.getDay()) % 7))
  const fin = `${domingo.getFullYear()}-${String(domingo.getMonth() + 1).padStart(2, '0')}-${String(domingo.getDate()).padStart(2, '0')}`
  const semana = despues.filter((f) => f <= fin)
  return semana.at(-1) ?? despues.at(-1)!
}

/** Líneas del resumen de la ventana. */
export function lineasResumen(p: Plan, salida: string): string[] {
  const out: string[] = []
  const n = p.poner.length
  if (n) out.push(`Se marcará${n > 1 ? 'n' : ''} ${n} día${n > 1 ? 's' : ''} hasta las ${horaCorta(salida)}: ${p.poner.map(fechaCorta).join(', ')}.`)
  if (p.quitar.length) out.push(`Vuelve${p.quitar.length > 1 ? 'n' : ''} a su salida normal: ${p.quitar.map(fechaCorta).join(', ')}.`)
  if (!n && !p.quitar.length) out.push('No cambia nada.')
  for (const s of p.saltados) out.push(`No se marca el ${fechaCorta(s.fecha)}: entra a las ${horaCorta(s.entrada)}.`)
  return out
}
```

- [ ] **Step 6: Las consultas en `asignaciones/api.ts`**

Añadir `type CambioSalidas, type VistaSalidas` al import de `@/shared/api/client`, y al final:

```ts
/** «Sale hoy a las…» (spec 2026-12-28-salida-del-dia §5): lo que pinta la ventana del reloj. ADMIN y RENDIMIENTO. */
export const claveSalidas = (idTec: number) => ['salidas', idTec] as const

export function useSalidas(idTec: number) {
  return useQuery({
    queryKey: claveSalidas(idTec),
    queryFn: async (): Promise<VistaSalidas> =>
      (await api.GET('/api/tecnicos/{idTec}/salidas', { params: { path: { idTec } } })).data!,
    meta: { silenciarError: true },
  })
}

/** Marcar o quitar. Sin Idempotency-Key: repetirlo deja lo mismo. La respuesta es la vista nueva (con los saltados), que
 *  pasa a la caché de la ventana; la carga del panel se vuelve a pedir (la barra se recalcula al momento). */
export function useCambiarSalidas() {
  const qc = useQueryClient()
  return useMutation({
    mutationFn: async ({ idTec, cuerpo }: { idTec: number; cuerpo: CambioSalidas }): Promise<VistaSalidas> =>
      (await api.PUT('/api/tecnicos/{idTec}/salidas', { params: { path: { idTec } }, body: cuerpo })).data!,
    meta: { silenciarError: true },
    onSuccess: (vista, { idTec }) => {
      qc.setQueryData(claveSalidas(idTec), vista)
      void qc.invalidateQueries({ queryKey: CLAVE_CARGA_TECNICOS })
    },
  })
}
```

- [ ] **Step 7: Comprobar que pasa y que compila**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/panel/salida.test.ts && npx tsc -b --noEmit`
Expected: PASS y `tsc` sin errores (si `tsc -b --noEmit` no vale con la config, `npx tsc -p tsconfig.app.json --noEmit`).

- [ ] **Step 8: Commit**

```bash
cd W && git add api/openapi.json src/shared/api/schema.d.ts src/shared/api/client.ts src/modules/taller/asignaciones/panel/salida.ts src/modules/taller/asignaciones/panel/salida.test.ts src/modules/taller/asignaciones/api.ts src/modules/taller/test/fabrica.ts
git commit -m "feat(carga): tipos de la salida del día, lógica pura de la ventana y sus consultas"
```

---

### Task 6: Web — la ventana `SalidaDiaDialog`

**Files:**
- Create: `W/src/modules/taller/asignaciones/panel/SalidaDiaDialog.tsx`
- Test: `W/src/modules/taller/asignaciones/panel/SalidaDiaDialog.test.tsx`

**Interfaces:**
- Consumes: Task 5 (`useSalidas`, `useCambiarSalidas`, `salida.ts`); `Dialog…` de `@/shared/ui/dialog`; `ComboNavy`;
  `ConfirmDialog`; `avisar` de `@/shared/ui/avisos`; `mensajeInline` de `@/modules/gestion/usuarios/errores`.
- Produces: `export function SalidaDiaDialog({ idTec, nombre, onCerrar, onGuardado }: { idTec: number; nombre: string; onCerrar: () => void; onGuardado: () => void })`.

- [ ] **Step 1: Las pruebas (fallan)**

`W/src/modules/taller/asignaciones/panel/SalidaDiaDialog.test.tsx`:

```tsx
import { screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { describe, expect, it, vi } from 'vitest'
import type { VistaSalidas } from '@/shared/api/client'
import { renderConProviders, SESION_RENDIMIENTO } from '@/test/render'
import { server } from '@/test/server'
import { SalidaDiaDialog } from './SalidaDiaDialog'

const VISTA: VistaSalidas = {
  hoy: '2026-12-28', entradaHoy: '08:30', salidaNormalHoy: '14:30',
  dias: [
    { fecha: '2026-12-28', entrada: '08:30', salidaNormal: '14:30' },
    { fecha: '2026-12-29', entrada: '08:30', salidaNormal: '14:30' },
    { fecha: '2026-12-30', entrada: '15:00', salidaNormal: '21:00' },
    { fecha: '2027-01-04', entrada: '08:30', salidaNormal: '14:30' },
  ],
  marcadas: [],
  saltados: [],
}

function servir(vista: VistaSalidas = VISTA) {
  const puts: unknown[] = []
  server.use(
    http.get('*/api/tecnicos/21/salidas', () => HttpResponse.json(vista)),
    http.put('*/api/tecnicos/21/salidas', async ({ request }) => {
      puts.push(await request.json())
      return HttpResponse.json({ ...vista, marcadas: [{ fecha: '2026-12-28', salida: '18:00', por: 'Responsable' }] })
    }),
  )
  return puts
}

const montar = (props: Partial<Parameters<typeof SalidaDiaDialog>[0]> = {}) =>
  renderConProviders(<SalidaDiaDialog idTec={21} nombre="Técnico A" onCerrar={vi.fn()} onGuardado={vi.fn()} {...props} />, { sesion: SESION_RENDIMIENTO })

describe('SalidaDiaDialog', () => {
  it('enseña su franja de hoy y viene puesta su salida normal: «Sin cambios»', async () => {
    servir()
    montar()
    expect(await screen.findByRole('dialog', { name: 'Salida de Técnico A' })).toBeInTheDocument()
    expect(screen.getByText(/Hoy entra a las 8:30 y sale a las 14:30/)).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Sale a las' })).toHaveTextContent('14:30')
    expect(screen.getByText('= 6 h hoy (normal: 6 h)')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Sin cambios' })).toBeDisabled()
    expect(screen.getByText('No tiene días marcados.')).toBeInTheDocument()
  })

  it('elegir 18:00 y guardar manda solo hoy, avisa y llama a onGuardado', async () => {
    const puts = servir()
    const onGuardado = vi.fn()
    montar({ onGuardado })
    await userEvent.click(await screen.findByRole('button', { name: 'Sale a las' }))
    await userEvent.click(screen.getByRole('option', { name: /^18:00/ }))
    expect(screen.getByText('Se marcará 1 día hasta las 18:00: 28/12.')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Guardar' }))
    await waitFor(() => expect(puts).toEqual([{ salida: '18:00' }]))
    expect(onGuardado).toHaveBeenCalled()
  })

  it('«Hasta el…» con sus días y el resumen de lo que se salta', async () => {
    const puts = servir()
    montar()
    await userEvent.click(await screen.findByRole('button', { name: 'Sale a las' }))
    await userEvent.click(screen.getByRole('option', { name: /^13:00/ }))
    await userEvent.click(screen.getByRole('button', { name: 'Hasta el…' }))
    expect(screen.getByRole('button', { name: 'Hasta el día' })).toHaveTextContent('mié 30/12')
    await userEvent.click(screen.getByRole('button', { name: 'Hasta el día' }))
    await userEvent.click(screen.getByRole('option', { name: 'lun 04/01' }))
    expect(screen.getByText('Se marcarán 3 días hasta las 13:00: 28/12, 29/12, 04/01.')).toBeInTheDocument()
    expect(screen.getByText('No se marca el 30/12: entra a las 15:00.')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Guardar' }))
    await waitFor(() => expect(puts).toEqual([{ salida: '13:00', hasta: '2027-01-04' }]))
  })

  it('quitar uno y quitar todos (con confirmación)', async () => {
    const puts = servir({ ...VISTA, marcadas: [
      { fecha: '2026-12-28', salida: '18:00', por: 'Responsable' },
      { fecha: '2026-12-29', salida: '18:00', por: 'Responsable' },
    ] })
    montar()
    await userEvent.click(await screen.findByRole('button', { name: 'Quitar el 29/12' }))
    await waitFor(() => expect(puts).toEqual([{ quitar: ['2026-12-29'] }]))
    await userEvent.click(screen.getByRole('button', { name: 'Quitar todos' }))
    const conf = await screen.findByRole('alertdialog')
    await userEvent.click(within(conf).getByRole('button', { name: 'Quitar todos' }))
    await waitFor(() => expect(puts.at(-1)).toEqual({ quitar: ['2026-12-28'] }))
  })

  it('un 422 sale en línea y la ventana no se cierra', async () => {
    servir()
    server.use(http.put('*/api/tecnicos/21/salidas', () =>
      HttpResponse.json({ message: 'La salida va en punto o y media, de 6:00 a 21:00.' }, { status: 422 })))
    const onCerrar = vi.fn()
    montar({ onCerrar })
    await userEvent.click(await screen.findByRole('button', { name: 'Sale a las' }))
    await userEvent.click(screen.getByRole('option', { name: /^18:00/ }))
    await userEvent.click(screen.getByRole('button', { name: 'Guardar' }))
    expect(await screen.findByText('La salida va en punto o y media, de 6:00 a 21:00.')).toBeInTheDocument()
    expect(onCerrar).not.toHaveBeenCalled()
  })
})
```

Nota: el segundo «Quitar todos» va dentro del `ConfirmDialog` (`role="alertdialog"`). Si `ConfirmDialog` no usa ese rol,
mira `ConfirmDialog.test.tsx` y busca el diálogo de confirmación como lo hace ese test. Si el 422 de msw no llega como
`ReglaNegocioError` con ese cuerpo, mira cómo lo simula `DiasNoViene.test.tsx` (mismo `mensajeInline`).

- [ ] **Step 2: Comprobar que falla**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/panel/SalidaDiaDialog.test.tsx`
Expected: FAIL (no existe el componente).

- [ ] **Step 3: `SalidaDiaDialog.tsx`**

```tsx
import { useState } from 'react'
import { mensajeInline } from '@/modules/gestion/usuarios/errores'
import { cn } from '@/shared/lib/utils'
import { avisar } from '@/shared/ui/avisos'
import { Button } from '@/shared/ui/button'
import { ComboNavy } from '@/shared/ui/ComboNavy'
import { ConfirmDialog } from '@/shared/ui/ConfirmDialog'
import { Dialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle } from '@/shared/ui/dialog'
import { useCambiarSalidas, useSalidas } from '../api'
import { fechaCorta, fechaLarga, formatearHoras, hastaPorDefecto, horaCorta, horas, lineasResumen, opcionesHora, planear } from './salida'

const MSG_ERROR = 'No se pudo guardar la salida.'

type Props = { idTec: number; nombre: string; onCerrar: () => void; onGuardado: () => void }

/**
 * «Sale hoy a las…» (spec 2026-12-28-salida-del-dia §6.2, prototipo aprobado el 28/12): hora de salida, solo hoy o hasta un
 * día, resumen antes de guardar y los días marcados con su ✕. Solo cambia la carga del panel. `z-[60]`: con una ventana
 * abierta el panel sube a z-[55] en el escritorio y taparía su lado derecho.
 */
export function SalidaDiaDialog({ idTec, nombre, onCerrar, onGuardado }: Props) {
  const consulta = useSalidas(idTec)
  return (
    <Dialog open onOpenChange={(o) => { if (!o) onCerrar() }}>
      <DialogContent className="z-[60] max-h-[calc(100vh-24px)] max-w-[min(520px,calc(100%-2rem))] gap-3.5 overflow-y-auto p-6 max-md:h-dvh max-md:max-h-none max-md:w-screen max-md:max-w-none max-md:rounded-none max-md:p-4">
        <DialogHeader>
          <DialogTitle className="text-[16px] font-bold text-azul-medio">Salida de {nombre}</DialogTitle>
          <DialogDescription className="text-[12px] text-azul-gris">
            {consulta.data?.entradaHoy && consulta.data.salidaNormalHoy
              ? `Hoy entra a las ${horaCorta(consulta.data.entradaHoy)} y sale a las ${horaCorta(consulta.data.salidaNormalHoy)}. Solo cambia su carga del panel; no toca su rendimiento ni las estadísticas.`
              : 'Solo cambia su carga del panel; no toca su rendimiento ni las estadísticas.'}
          </DialogDescription>
        </DialogHeader>
        {consulta.isError && <p className="text-[12.5px] text-error">No se pudieron cargar sus horas de hoy.</p>}
        {consulta.data && consulta.data.entradaHoy && consulta.data.salidaNormalHoy && (
          <Cuerpo idTec={idTec} vista={consulta.data} entrada={consulta.data.entradaHoy} normal={consulta.data.salidaNormalHoy}
            onCerrar={onCerrar} onGuardado={onGuardado} />
        )}
      </DialogContent>
    </Dialog>
  )
}

function Cuerpo({ idTec, vista, entrada, normal, onCerrar, onGuardado }: {
  idTec: number; vista: NonNullable<ReturnType<typeof useSalidas>['data']>; entrada: string; normal: string
  onCerrar: () => void; onGuardado: () => void
}) {
  const marcadaHoy = vista.marcadas.find((m) => m.fecha === vista.hoy)?.salida
  const [salida, setSalida] = useState(marcadaHoy ?? normal)
  const [modo, setModo] = useState<'hoy' | 'hasta'>('hoy')
  const porDefecto = hastaPorDefecto(vista)
  const [hasta, setHasta] = useState<string | null>(porDefecto)
  const [error, setError] = useState<string | null>(null)
  const [confirmar, setConfirmar] = useState(false)
  const cambiar = useCambiarSalidas()

  const plan = planear(vista, salida, modo === 'hoy' ? null : hasta)
  const sinCambios = plan.poner.length === 0 && plan.quitar.length === 0
  const diasHasta = vista.dias.filter((d) => d.fecha > vista.hoy).map((d) => ({ valor: d.fecha, etiqueta: fechaLarga(d.fecha) }))

  function enviar(cuerpo: { salida?: string; hasta?: string; quitar?: string[] }, aviso: string, cerrar: boolean) {
    setError(null)
    cambiar.mutate({ idTec, cuerpo }, {
      onSuccess: () => {
        avisar({ texto: aviso, tipo: 'ok' })
        onGuardado()
        if (cerrar) onCerrar()
      },
      onError: (e) => setError(mensajeInline(e, MSG_ERROR, [404, 422])),
    })
  }

  function guardar() {
    const cuerpo = modo === 'hasta' && hasta ? { salida, hasta } : { salida }
    const aviso = plan.poner.length
      ? `Guardado: hasta las ${horaCorta(salida)} el ${plan.poner.map(fechaCorta).join(', ')}`
      : 'Guardado: vuelve a su salida normal'
    enviar(cuerpo, aviso, true)
  }

  return (
    <>
      <div className="flex flex-wrap items-center gap-2.5">
        <span className="w-[92px] font-bold text-azul-medio max-md:w-full">Sale a las</span>
        <div className="w-[150px] max-md:w-full">
          <ComboNavy aria-label="Sale a las" ancho="full" valor={salida} opciones={opcionesHora(entrada, normal)}
            onChange={setSalida} textoVacio="—" />
        </div>
        <span className="text-[12px] text-azul-gris">
          = {formatearHoras(horas(entrada, salida))} h hoy (normal: {formatearHoras(horas(entrada, normal))} h)
        </span>
      </div>
      <div className="flex flex-wrap items-center gap-2.5">
        <span className="w-[92px] font-bold text-azul-medio max-md:w-full">Para</span>
        <div role="group" aria-label="Para" className="inline-flex overflow-hidden rounded border border-azul-gris max-md:flex max-md:w-full">
          {([['Solo hoy', 'hoy'], ['Hasta el…', 'hasta']] as const).map(([texto, m]) => (
            <button key={m} type="button" aria-pressed={modo === m} disabled={m === 'hasta' && !porDefecto} onClick={() => setModo(m)}
              className={cn('px-3.5 py-1.5 text-[13px] font-semibold max-md:flex-1 disabled:opacity-45',
                modo === m ? 'bg-azul-noche text-white' : 'bg-white text-azul-medio')}>
              {texto}
            </button>
          ))}
        </div>
        {modo === 'hasta' && (
          <div className="w-[150px] max-md:w-full">
            <ComboNavy aria-label="Hasta el día" ancho="full" valor={hasta} opciones={diasHasta} onChange={setHasta} textoVacio="—" />
          </div>
        )}
      </div>
      <div className="rounded-lg bg-fondo-gestion px-3 py-2 text-[12.5px] text-azul-medio">
        {lineasResumen(plan, salida).map((l) => (
          <p key={l} className={l.startsWith('No se marca') ? 'text-carga-media-texto' : undefined}>{l}</p>
        ))}
      </div>
      {error && <p role="alert" className="rounded-lg bg-[#fdecea] px-3 py-2 text-[12.5px] text-error">{error}</p>}
      <section aria-label="Días marcados" className="flex flex-col gap-1.5">
        <h4 className="text-[12.5px] font-bold text-azul-medio">Días marcados</h4>
        {vista.marcadas.length === 0 ? (
          <span className="text-[12px] text-texto-sub italic">No tiene días marcados.</span>
        ) : (
          <>
            <ul className="flex flex-col overflow-hidden rounded-lg border border-borde-input">
              {vista.marcadas.map((m) => (
                <li key={m.fecha} className="flex items-center gap-2.5 border-t border-borde-input py-1.5 pr-2 pl-3 text-[12.5px] first:border-t-0">
                  <b className="w-[78px] text-azul-medio">{m.fecha === vista.hoy ? 'hoy' : fechaLarga(m.fecha)}</b>
                  <span className="font-bold text-azul-medio">hasta {horaCorta(m.salida)}</span>
                  <span className="ml-auto text-[11.5px] text-azul-gris">{m.por ?? ''}</span>
                  <button type="button" aria-label={`Quitar el ${fechaCorta(m.fecha)}`} title={`Quitar el ${fechaCorta(m.fecha)}`}
                    onClick={() => enviar({ quitar: [m.fecha] }, `Quitado: ${fechaCorta(m.fecha)}`, false)}
                    className="size-7 rounded text-azul-gris hover:bg-[#fdecea] hover:text-error max-md:size-11">✕</button>
                </li>
              ))}
            </ul>
            <button type="button" onClick={() => setConfirmar(true)} className="self-start text-[12px] text-error underline">
              Quitar todos
            </button>
          </>
        )}
      </section>
      <DialogFooter className="gap-2.5">
        <Button variant="outline" onClick={onCerrar}>Cancelar</Button>
        <Button onClick={guardar} disabled={sinCambios || cambiar.isPending}>{sinCambios ? 'Sin cambios' : 'Guardar'}</Button>
      </DialogFooter>
      <ConfirmDialog
        abierto={confirmar}
        titulo="¿Quitar todos los días marcados?"
        mensaje={`${vista.marcadas.length} día${vista.marcadas.length > 1 ? 's' : ''}: ${vista.marcadas.map((m) => fechaCorta(m.fecha)).join(', ')}. Su panel vuelve a su horario esos días.`}
        textoConfirmar="Quitar todos"
        onConfirmar={() => {
          setConfirmar(false)
          enviar({ quitar: vista.marcadas.map((m) => m.fecha) }, 'Quitados todos los días marcados', false)
        }}
        onCancelar={() => setConfirmar(false)}
      />
    </>
  )
}
```

**Antes de dar por buena esta parte, comprobar las props reales de tres componentes:**
- `ConfirmDialog`: mirar cómo lo usa `HorarioDialog.tsx` (sus líneas 83-91), con los nombres `abierto`, `titulo`,
  `mensaje`, `textoConfirmar`, `onConfirmar` y `onCancelar`. Si son otros, usar los de verdad.
- `Button`: comprobar en `HorarioDialog.tsx` el nombre de la variante secundaria.
- Los tonos `text-error`, `bg-fondo-gestion` y `text-carga-media-texto`: tienen que existir ya en el CSS del ERP (búscalos
  con grep en `src/`).

Los anchos `w-[92px]`, `w-[150px]` y `w-[78px]` llevan su `max-md:`, menos el de la fecha de la lista: ese cabe a 360 px.

- [ ] **Step 4: Comprobar que pasa**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/panel/SalidaDiaDialog.test.tsx src/modules/taller/asignaciones/panel/salida.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
cd W && git add src/modules/taller/asignaciones/panel/SalidaDiaDialog.tsx src/modules/taller/asignaciones/panel/SalidaDiaDialog.test.tsx
git commit -m "feat(carga): ventana «Salida de …» (hora, solo hoy o hasta un día, resumen, días marcados)"
```

---

### Task 7: Web — reloj y etiqueta en la fila del panel

**Files:**
- Modify: `W/src/modules/taller/asignaciones/carga.ts` (`lineaJornada`)
- Modify: `W/src/modules/taller/asignaciones/carga.test.ts`
- Modify: `W/src/modules/taller/asignaciones/panel/FilaTecnico.tsx`
- Modify: `W/src/modules/taller/asignaciones/panel/FilaTecnico.test.tsx`
- Modify: `W/src/modules/taller/asignaciones/panel/PanelCarga.tsx` (`Ventana`)
- Modify: `W/src/modules/taller/asignaciones/panel/PanelCarga.test.tsx`
- Modify: `W/package.json` y `W/package-lock.json` (versión `1.20.0`)

**Interfaces:**
- Consumes: `SalidaDiaDialog` (Task 6); `FilaCarga.salidaHoy` y `salidaHoyPor` (Task 5).
- Produces: la prop nueva `onSalida?: () => void` de `FilaTecnico`.

- [ ] **Step 1: Las pruebas (fallan)**

En `carga.test.ts`, junto a las de `lineaJornada`:

```ts
  it('con salida marcada, la jornada dice hasta qué hora y quién (también con el horario del taller)', () => {
    expect(lineaJornada(filaCarga({ horarioPropio: true, horasHoy: 9, salidaHoy: '18:00', salidaHoyPor: 'Responsable' })))
      .toBe('Jornada de hoy: 9 h (sale a las 18:00, marcado por Responsable)')
    expect(lineaJornada(filaCarga({ horarioPropio: false, horasHoy: 4, salidaHoy: '12:30', salidaHoyPor: null })))
      .toBe('Jornada de hoy: 4 h (sale a las 12:30)')
  })
```

En `FilaTecnico.test.tsx`:

```tsx
  it('con onSalida sale el reloj aparte; pulsar la fila sigue eligiendo y el reloj no', async () => {
    const onElegir = vi.fn(), onSalida = vi.fn()
    render(<FilaTecnico fila={filaCarga({ nombre: 'Técnico 2' })} alcance="total" onElegir={onElegir} onSalida={onSalida} />)
    await userEvent.click(screen.getByRole('button', { name: 'Salida de hoy de Técnico 2' }))
    expect(onSalida).toHaveBeenCalledTimes(1)
    expect(onElegir).not.toHaveBeenCalled()
    await userEvent.click(screen.getByText('Técnico 2'))
    expect(onElegir).toHaveBeenCalledTimes(1)
  })

  it('sin reloj si no viene o no trabaja hoy, aunque haya onSalida', () => {
    const { rerender } = render(<FilaTecnico fila={filaCarga({ ausente: true })} alcance="total" onSalida={vi.fn()} />)
    expect(screen.queryByRole('button', { name: /Salida de hoy/ })).toBeNull()
    rerender(<FilaTecnico fila={filaCarga({ sinJornada: true, horasHoy: 0 })} alcance="total" onSalida={vi.fn()} />)
    expect(screen.queryByRole('button', { name: /Salida de hoy/ })).toBeNull()
  })

  it('con salida de hoy, «hasta 18:00» bajo el nombre (también sin onSalida)', () => {
    render(<FilaTecnico fila={filaCarga({ nombre: 'Técnico 2', salidaHoy: '18:00', salidaHoyPor: 'Responsable' })} alcance="total" />)
    expect(screen.getByText('hasta 18:00')).toBeInTheDocument()
  })
```

(imports `userEvent` y `vi` si faltan).

En `PanelCarga.test.tsx`:

```tsx
describe('salida del día', () => {
  it('RENDIMIENTO ve el reloj y abre la ventana; LOGÍSTICA no', async () => {
    servirCarga()
    server.use(http.get('*/api/tecnicos/1/salidas', () => HttpResponse.json({
      hoy: '2026-12-28', entradaHoy: '08:30', salidaNormalHoy: '14:30',
      dias: [{ fecha: '2026-12-28', entrada: '08:30', salidaNormal: '14:30' }], marcadas: [], saltados: [],
    })))
    abrirPanelCarga()
    montar(SESION_RENDIMIENTO)
    await userEvent.click(await screen.findByRole('button', { name: 'Salida de hoy de Técnico A' }))
    expect(await screen.findByRole('dialog', { name: 'Salida de Técnico A' })).toBeInTheDocument()
  })

  it('LOGÍSTICA no tiene reloj', async () => {
    servirCarga()
    abrirPanelCarga()
    montar(SESION_SUPER)
    await within(await screen.findByRole('region', { name: 'Carga de técnicos' })).findByText('Técnico A')
    expect(screen.queryByRole('button', { name: /Salida de hoy/ })).toBeNull()
  })
})
```

(Si `abrirPanelCarga()` y el `afterEach` del fichero ya dejan el panel abierto o cerrado de otra forma, seguir el patrón de
las pruebas de arriba del mismo fichero para abrirlo.)

- [ ] **Step 2: Comprobar que falla**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/carga.test.ts src/modules/taller/asignaciones/panel`
Expected: FAIL en las pruebas nuevas.

- [ ] **Step 3: `lineaJornada` en `carga.ts`**

```ts
/** Línea del tooltip con la jornada de hoy: con salida marcada (1.20.0), hasta qué hora y quién; si no, solo con horario
 *  propio y jornada (1.11.0): explica por qué su % es otro. */
export function lineaJornada(f: FilaCarga): string | null {
  if (f.sinJornada || f.horasHoy <= 0) return null
  const horas = Number.isInteger(f.horasHoy) ? `${f.horasHoy}` : f.horasHoy.toFixed(1).replace('.', ',')
  if (f.salidaHoy) {
    const hora = `${Number(f.salidaHoy.slice(0, 2))}:${f.salidaHoy.slice(3, 5)}`
    return `Jornada de hoy: ${horas} h (sale a las ${hora}${f.salidaHoyPor ? `, marcado por ${f.salidaHoyPor}` : ''})`
  }
  if (!f.horarioPropio) return null
  return `Jornada de hoy: ${horas} h (horario propio)`
}
```

- [ ] **Step 4: `FilaTecnico.tsx`**

- Firma: `export function FilaTecnico({ fila, alcance, onElegir, onSalida }: { fila: FilaCarga; alcance: Alcance; onElegir?: () => void; onSalida?: () => void })`.
- El nombre, sin cambiar nada cuando no hay salida (el escritorio de LOGÍSTICA sigue a 0 px):

```tsx
  const hasta = fila.salidaHoy && !fila.ausente
    ? `hasta ${Number(fila.salidaHoy.slice(0, 2))}:${fila.salidaHoy.slice(3, 5)}` : null
  const nombre = hasta ? (
    <span className="flex w-[100px] shrink-0 flex-col">
      <span className="truncate text-[13px] font-bold text-azul-medio">{fila.nombre}</span>
      <span className="text-[10.5px] font-bold whitespace-nowrap text-azul-noche">{hasta}</span>
    </span>
  ) : <span className="w-[100px] shrink-0 truncate text-[13px] font-bold text-azul-medio">{fila.nombre}</span>
```

- El reloj, fuera del botón de la fila (`Clock` de `lucide-react`):

```tsx
  const conReloj = onSalida && !fila.ausente && !fila.sinJornada
  const reloj = conReloj ? (
    <button
      type="button"
      onClick={onSalida}
      aria-label={`Salida de hoy de ${fila.nombre}`}
      title="Salida de hoy"
      className={cn('inline-flex size-6 shrink-0 cursor-pointer items-center justify-center rounded border border-transparent text-azul-gris hover:border-pill-borde hover:bg-seleccion-suave max-md:size-11',
        fila.salidaHoy && 'bg-seleccion-suave text-azul-noche')}
    >
      <Clock aria-hidden className="size-[15px]" />
    </button>
  ) : onSalida ? <span aria-hidden className="w-6 shrink-0 max-md:w-11" /> : null
```

- Lo que devuelve: si `onSalida` es `undefined`, **exactamente lo de antes** (el `div` o el `button`). Con `onSalida`,
  envolver:

```tsx
  const filaBase = /* el <div> o <button> de antes, sin cambios */
  if (!onSalida) return filaBase
  return (
    <div className="flex w-full items-center gap-1">
      <div className="min-w-0 flex-1">{filaBase}</div>
      {reloj}
    </div>
  )
```

(Refactor mínimo: guardar el `div` o el `button` de antes en `filaBase` con el mismo `if (!onElegir)`.)

- [ ] **Step 5: `PanelCarga.tsx` (`Ventana`)**

```tsx
  // Salida del día (1.20.0): solo RENDIMIENTO (y ADMIN, que lo lleva) ve el reloj y abre la ventana.
  const puedeSalida = tiene(sesion, 'RENDIMIENTO')
  const [salidaDe, setSalidaDe] = useState<{ idTec: number; nombre: string } | null>(null)
```

En `fila`, a `FilaTecnico` se le pasa además
`onSalida={puedeSalida ? () => setSalidaDe({ idTec: f.idTec, nombre: f.nombre }) : undefined}`. Antes de cerrar el
`</section>`:

```tsx
      {salidaDe && (
        <SalidaDiaDialog
          idTec={salidaDe.idTec}
          nombre={salidaDe.nombre}
          onCerrar={() => setSalidaDe(null)}
          // Descongela el panel (spec §6.2): el ratón sigue «encima» desde que pulsó el reloj y la barra nueva no se pintaría.
          onGuardado={() => onPointerLeave()}
        />
      )}
```

Importar `SalidaDiaDialog`. Si al ejecutar se ve que la ventana dentro de la `section` hereda el `onMouseDown` que evita el
foco (no se puede escribir ni elegir en los combos), no se arregla tocando la `section`: se mueve el
`{salidaDe && …}` fuera de ella, con un fragmento en el `return` de `Ventana`.

- [ ] **Step 6: La versión**

```bash
cd W && npm version 1.20.0 --no-git-tag-version && git diff package.json | grep version
```

- [ ] **Step 7: Comprobar que pasa y que compila**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones && npx tsc -p tsconfig.app.json --noEmit && npx eslint src/modules/taller/asignaciones`
Expected: PASS, sin errores de tipos ni de lint.

- [ ] **Step 8: Commit**

```bash
cd W && git add package.json package-lock.json src/modules/taller/asignaciones
git commit -m "feat(carga): reloj «Salida de hoy» y etiqueta «hasta 18:00» en el panel de carga; versión 1.20.0"
```

---

### Task 8: E2E de preprod y prueba visual

**Files:**
- Create: `W/tests/e2e/salida-dia.spec.ts`
- Create (fuera del repo): las capturas en `C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/salida-dia/`

**Interfaces:**
- Consumes: `GET` y `PUT /api/tecnicos/{idTec}/salidas`, `GET /api/reparaciones/carga-tecnicos`, y las variables de entorno
  E2E de siempre: `ADMIN_USER`, `ADMIN_PASS` y `E2E_TEC_PRUEBA`, que es el `idTec` del técnico de prueba.

- [ ] **Step 1: La E2E (solo se escribe aquí; se corre en preprod en el turno de la versión)**

`W/tests/e2e/salida-dia.spec.ts`:

```ts
import { expect, test, type APIRequestContext } from '@playwright/test'
import { entrar } from './entrar.ts'

/**
 * «Sale hoy a las…» (1.20.0, spec 2026-12-28-salida-del-dia). Solo contra PREPRODUCCIÓN (letrero). ESCRIBE: con ADMIN_USER
 * marca una salida de hoy para E2E_TEC_PRUEBA y comprueba que horasHoy y salidaHoy de su fila de la carga cambian; luego un
 * rango y quitarlo. afterAll quita lo que haya marcado. Se salta si hoy no trabaja o si ya tenía algo marcado (no se toca
 * lo que no es suyo).
 */
test.describe.configure({ mode: 'serial' })
test.use({ storageState: { cookies: [], origins: [] } })

const LETRERO_PRE = 'PREPRODUCCIÓN · datos de prueba'
type Vista = { hoy: string; entradaHoy: string | null; salidaNormalHoy: string | null; dias: { fecha: string }[]; marcadas: { fecha: string; salida: string }[] }
let adm: { ctx: APIRequestContext; headers: Record<string, string> } | null = null
const idTec = Number(process.env.E2E_TEC_PRUEBA)
const marcados = new Set<string>()

const aMin = (h: string) => Number(h.slice(0, 2)) * 60 + Number(h.slice(3, 5))
const horas = (e: string, s: string) => { let d = aMin(s) - aMin(e); if (d > 360) d -= 30; return d / 60 }

test.beforeAll(async ({ playwright, browser }, testInfo) => {
  const baseURL = testInfo.project.use.baseURL as string
  test.skip(!process.env.ADMIN_USER || !process.env.ADMIN_PASS || !idTec, 'Faltan ADMIN_USER, ADMIN_PASS o E2E_TEC_PRUEBA')
  const nav = await browser.newContext({ baseURL, storageState: { cookies: [], origins: [] } })
  try {
    const pag = await nav.newPage()
    await entrar(pag, process.env.ADMIN_USER!, process.env.ADMIN_PASS!)
    expect(await pag.getByText(LETRERO_PRE).isVisible(), `solo corre contra PREPRODUCCIÓN (letrero «${LETRERO_PRE}»)`).toBe(true)
  } finally {
    await nav.close()
  }
  const ctx = await playwright.request.newContext({ baseURL })
  const login = await ctx.post('/api/auth/login', { data: { usuario: process.env.ADMIN_USER, password: process.env.ADMIN_PASS } })
  expect(login.status()).toBe(200)
  adm = { ctx, headers: { Authorization: `Bearer ${((await login.json()) as { token: string }).token}` } }
})

test.afterAll(async () => {
  try {
    if (adm && marcados.size) {
      const r = await adm.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm.headers, data: { quitar: [...marcados] } })
      expect.soft(r.status(), 'limpieza: quitar lo marcado').toBe(200)
    }
  } finally {
    await adm?.ctx.dispose()
  }
})

async function vista(): Promise<Vista> {
  const r = await adm!.ctx.get(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers })
  expect(r.status()).toBe(200)
  return (await r.json()) as Vista
}

async function fila(): Promise<{ horasHoy: number; salidaHoy: string | null }> {
  const r = await adm!.ctx.get('/api/reparaciones/carga-tecnicos', { headers: adm!.headers })
  expect(r.status()).toBe(200)
  const total = ((await r.json()) as { total: { idTec: number; horasHoy: number; salidaHoy: string | null }[] }).total
  return total.find((f) => f.idTec === idTec)!
}

test('marcar hoy cambia sus horas del panel y quitarlo las devuelve', async () => {
  const v = await vista()
  test.skip(!v.entradaHoy || !v.salidaNormalHoy, 'Hoy no trabaja: no hay nada que probar')
  test.skip(v.marcadas.length > 0, 'Ya tiene salidas marcadas: no se tocan')
  const salida = v.salidaNormalHoy === '20:00' ? '19:00' : '20:00'
  const antes = await fila()
  const r = await adm!.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers, data: { salida } })
  expect(r.status()).toBe(200)
  marcados.add(v.hoy)
  const despues = await fila()
  expect(despues.salidaHoy).toBe(salida)
  expect(despues.horasHoy).toBeCloseTo(horas(v.entradaHoy!, salida), 5)
  const q = await adm!.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers, data: { quitar: [v.hoy] } })
  expect(q.status()).toBe(200)
  marcados.delete(v.hoy)
  expect((await fila()).horasHoy).toBeCloseTo(antes.horasHoy, 5)
})

test('un rango se marca en sus días y se quita entero', async () => {
  const v = await vista()
  test.skip(v.dias.length < 2 || v.marcadas.length > 0, 'Sin dos días laborables o con salidas marcadas')
  const hasta = v.dias[Math.min(2, v.dias.length - 1)].fecha
  const r = await adm!.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers, data: { salida: '20:00', hasta } })
  expect(r.status()).toBe(200)
  const tras = (await r.json()) as Vista
  tras.marcadas.forEach((m) => marcados.add(m.fecha))
  expect(tras.marcadas.length).toBeGreaterThan(0)
  const q = await adm!.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers, data: { quitar: [...marcados] } })
  expect(q.status()).toBe(200)
  expect(((await q.json()) as Vista).marcadas).toEqual([])
  marcados.clear()
})
```

Comprobar que compila: `cd W && npx tsc --noEmit -p tsconfig.node.json` o `npx playwright test --list tests/e2e/salida-dia.spec.ts`
(sale la lista de 2 pruebas sin ejecutarlas).

- [ ] **Step 2: Prueba visual con Playwright local (escritorio y móvil)**

Con la API falsa de `tests/local` (sesión admin, panel abierto), sacar capturas del panel con el reloj, de la ventana a
1280 px y de la ventana a 390 px, y mirarlas:
- el panel no tapa la ✕ de la ventana a 1280 px;
- en el móvil, la ventana ocupa la pantalla entera, los combos van a todo el ancho y el reloj mide 44 px.

Si `tests/local/apiFalsa.ts` no sirve `/api/tecnicos/*/salidas`, añadir ahí una respuesta fija (técnico inventado,
mismos datos que `SalidaDiaDialog.test.tsx`). Las capturas van al scratchpad, nunca al repo.

- [ ] **Step 3: Prueba de escritorio a 0 px**

```bash
cd C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q origin && git worktree add ../../wt/ref-escritorio-v1190 v1.19.0
cd C:/Users/dev/Documents/wt/ref-escritorio-v1190 && npm ci && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.19.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
cd C:/Users/dev/Documents/wt/web-salida-dia && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.19.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```
(Si `C:/Users/dev/Documents/capturas-escritorio/v1.19.0` ya existe, saltar los dos primeros comandos.)
Expected: todo a 0 px **menos** `carga-abierta-1280/1366/1920`: son el panel con sesión ADMIN y cambian a propósito por
el reloj. Abrir los tres diffs y comprobar que lo único distinto es la columna del reloj y el ancho de las barras.
Apuntar el resultado en el informe de la tarea.

- [ ] **Step 4: Commit**

```bash
cd W && git add tests/e2e/salida-dia.spec.ts tests/local
git commit -m "test(carga): E2E de preprod de la salida del día y respuesta falsa para la prueba visual"
```

---

### Task 9: Documentación (raíz)

**Files:**
- Modify: `D/docs/modulos/rendimiento-y-carga.md`
- Create: `D/docs/decisiones/2026-12-28-salida-del-dia.md`
- Modify: `D/docs/superpowers/specs/2026-12-28-salida-del-dia-design.md` (estado)

- [ ] **Step 1: Apartado «Salida del día» en el módulo**

Al final del apartado del panel de carga de `docs/modulos/rendimiento-y-carga.md` (búscalo con `grep -n "## " docs/modulos/rendimiento-y-carga.md`):

````markdown
### Salida del día («Sale hoy a las…», 1.20.0)

RENDIMIENTO y ADMIN pueden decir desde el reloj de la fila del panel que un técnico sale hoy (o hasta un día) a otra hora:
horas extra o irse antes. **Solo cambia la carga del panel de hoy**: ni jornadas, ni nivel, ni objetivo, ni estadísticas,
ni el reparto automático de glass. Tabla `Salida_dia` (una fila por técnico y día); API `/api/tecnicos/{idTec}/salidas`;
Log `SALIDA_DIA`. Spec `docs/superpowers/specs/2026-12-28-salida-del-dia-design.md`.

```mermaid
flowchart LR
  H[Horario del técnico<br/>entrada y salida de hoy] --> V{¿Salida marcada hoy?}
  S[(Salida_dia)] --> V
  V -- no --> HN[Horas de su horario]
  V -- sí --> A{¿Hoy no viene?}
  A -- sí --> HN
  A -- no --> E{¿Salida posterior<br/>a su entrada?}
  E -- no --> HN
  E -- sí --> HS[Horas = salida − entrada<br/>− 30 min si pasa de 6 h]
  HN --> C[100 % de hoy = objetivo × horas ÷ 8]
  HS --> C
  C --> P[Barra del panel de carga]
```

Vuelta atrás: volver a la versión anterior del servidor y de la web; la tabla puede quedarse (nadie más la lee) o
`DROP TABLE Salida_dia`.
````

- [ ] **Step 2: Registro de decisión**

`docs/decisiones/2026-12-28-salida-del-dia.md` (con el formato de las otras de esa carpeta: mira una antes):

```markdown
# Salida del día: solo el panel de carga — 28/12/2026

**Contexto.** Hay técnicos con jornada reducida que por temporadas se quedan horas extra, a veces sabiéndolo el mismo día.
El 100 % del panel de carga va sobre las horas de su horario, así que su barra salía llena antes de tiempo.

**Decisión.** Una salida del día («Sale hoy a las…», solo hoy o hasta un día) que marcan RENDIMIENTO y ADMIN desde el
panel, y que **solo** cambia las horas de hoy del panel de carga. No cuenta como jornada ni toca nivel, objetivo,
estadísticas ni el reparto automático de glass.

**Alternativas descartadas.**
- Contar las horas extra en las jornadas: el rendimiento sería más justo por hora, pero cambia las estadísticas del equipo y
  el responsable de IT quiere una ayuda visual para repartir, no otra medida.
- Un periodo de horario de un día: el horario lo leen Rendimiento y Estadísticas.
- Guardarlo solo en memoria: se perdería al reiniciar y no quedaría quién lo marcó.

**Consecuencia aceptada.** Lo que se repara en horas extra sigue contando como puntos de su jornada normal; mientras haga
horas extra, su nivel saldrá algo más alto. Si molesta, se mira con datos en otra versión.
```

- [ ] **Step 3: Estado del spec y commit**

En el spec, `- **Estado:** diseño y prototipo aprobados (28/12); falta el plan.` pasa a
`- **Estado:** diseño, prototipo y plan aprobados (28/12); en código.`

```bash
cd D && git add docs/modulos/rendimiento-y-carga.md docs/decisiones/2026-12-28-salida-del-dia.md docs/superpowers/specs/2026-12-28-salida-del-dia-design.md
git commit -m "docs(carga): salida del día en el módulo de rendimiento y carga, con su decisión"
```

---

## Después del plan (fuera de las tareas, con el responsable de IT)

1. Revisión final de las dos ramas.
2. Subir las ramas `dev_salida_dia`: se puede tras el grep de datos privados.
3. Preprod, con turno en `Apuntes/versiones.md`:
   - migración `sql/migracion-salida-dia.sql` **antes** del servidor nuevo;
   - la E2E `salida-dia.spec.ts`;
   - una prueba a mano con un técnico de prueba.
4. Merge, tags `v1.20.0` y producción, cada paso con su OK. Si la 1.19.1 sale antes, poner `main` al día en la rama web
   antes del merge; `package.json` puede chocar.
