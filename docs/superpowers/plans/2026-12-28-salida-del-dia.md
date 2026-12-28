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
  - `SalidaDiaController` nuevo en `/api/tecnicos/{idTec}/salidas`;
  - burbuja nueva (spec §8.2): pieza pura `rendimiento/HechoPorTarea` y `FilaCarga.hechoPorTarea`, contado en la misma pasada
    de `CargaPuntos.calcular` que suma los puntos de hoy (sin consultas nuevas).
- **Web:**
  - lógica pura `panel/salida.ts`;
  - consultas en `asignaciones/api.ts`;
  - ventana `panel/SalidaDiaDialog.tsx`;
  - reloj y etiqueta en `FilaTecnico`;
  - el estado de la ventana en `PanelCarga`;
  - burbuja nueva de la fila: `panel/BurbujaFila.tsx` dentro del Tooltip del ERP (adiós al `title`), con lo puro en `carga.ts`.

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

**Orden:** servidor `0 → 1-4 → 10` y web `5-7 → 11`, a la vez desde que está la Task 4 (la web 5-7 usa el OpenAPI de la
Task 4; la 11 regenera los tipos con el de la 10). Después, `8 → 9`. Cada tarea deja sus pruebas en verde. Las tareas 10 y 11
son la burbuja nueva de la fila (spec §8.2).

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
- Valores exactos del spec: salida en cuartos de hora, entre 06:00 y 21:00 (el combo ofrece en punto y y media, más su salida
  normal; las Tasks 1 y 5 se escribieron antes con «en punto o y media»); «hasta» de hoy a hoy + 31 días; horas =
  salida − entrada − 30 min si pasa de 6 h; día laborable = lunes a viernes, no festivo (`CalendarioLaboral`), con franja
  en su horario de esa fecha y sin ausencia; salida igual a su salida normal = no se guarda (borra la fila si la había);
  salida no posterior a la entrada de ese día = no se marca (va a `saltados`); ausente gana; tipo de Log `SALIDA_DIA`;
  roles `ADMIN` y `RENDIMIENTO` (403 para el resto); 404 si el técnico no existe o no está activo; 422 con mensaje en
  castellano sin escribir nada.
- Valores exactos de la burbuja (spec §8.2): líneas de «Hecho hoy» en este orden fijo y con estas etiquetas: Batería,
  Chasis, Pantalla, Puerto de carga, Cámara, Face ID, Digitalizador, Tapa, Glass, Marco, Pulido (`PULIDO` y `PULIR`), Láser,
  Abrir y cerrar (`ABRIR`, `CERRAR`, `ABRIR_CERRAR`), Otro (`OTRO`, `SIN_COMENTARIO`, `OTRO_REFURBISH`); cada evento cuenta 1;
  detalle de «Otro» = los `detalle` distintos de sus `OTRO`, sin los que empiezan por `otro: ` ni `pieza desconocida`, en
  orden alfabético y unidos con «, »; `hechoPorTarea` = `null` si la carga en puntos falla (nunca `[]` en ese caso); va a
  todos los roles que ven el panel. Textos: «Hecho hoy», «Pendiente», «nada todavía», «nada asignado», «no se pudo contar
  ahora», «Total 65 % · 37 % hecho» / «Pedidos …», «no viene hoy», «Click: ver sus asignaciones» (solo con `onElegir`).
  Tooltip: `side="left"`, `sideOffset={8}`, `delayDuration={400}`, `disableHoverableContent`, `z-[56]`,
  `max-w-[380px] text-left leading-snug`; sin burbuja en el móvil (`useEsMovil`); la fila sin `title`.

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
cd C:/Users/dev/Documents/wt/servidor-salida-dia && mvn -q test -Dtest='AusenciaControllerTest,AusenciaDAOTest,CargaTecnicosControllerTest,CargaPuntosTest,RendimientoServiceTest,OpenApiContractTest'
cd C:/Users/dev/Documents/wt/web-salida-dia && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/panel src/modules/taller/asignaciones/carga.test.ts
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

### Task 10: Servidor — recuentos de hoy por pieza o tarea en `FilaCarga`

Va justo después de la Task 4 (orden `1-4 → 10`) y **sobre los cambios de la Task 3** en `FilaCarga` y en `filas(…)`. Spec
§8.2 y D9-D12: «Hecho hoy» de la burbuja = lo guardado hoy por pieza o tarea, contado con los mismos eventos y en la misma
pasada que los puntos de hoy (`CargaPuntos.calcular`), sin consultas nuevas.

**Files:**
- Modify: `…/servidor/model/CargaTecnicosRespuesta.java` (record `TareaHecha` y campo `hechoPorTarea`)
- Create: `…/servidor/rendimiento/HechoPorTarea.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/HechoPorTareaTest.java`
- Modify: `…/servidor/rendimiento/CargaPuntos.java` (entero: `Fila.tareas` y el recuento en la misma pasada)
- Modify: `S/src/test/java/com/reparaciones/servidor/rendimiento/CargaPuntosTest.java`
- Modify: `S/src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java` (`cargaDeHoyConSuNivelYSusHoras`)
- Modify: `…/servidor/controller/ReparacionController.java` (`filas`)
- Modify: `S/src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java`

**Interfaces:**
- Consumes:
  - de la Task 3, `FilaCarga` con `salidaHoy` y `salidaHoyPor` al final, y `filas(…)` con `salida`;
  - ya existentes: `estadisticas.Evento`, `estadisticas.Tarea`, `CargaPuntos.calcular(…)` (no cambia de firma) y
    `RendimientoService.CargaHoy` (no cambia).
- Produces:
  - `public record CargaTecnicosRespuesta.TareaHecha(String tarea, int cantidad, @Schema(nullable = true) String detalle)`;
  - `FilaCarga` con un campo más al final: `@ArraySchema(arraySchema = @Schema(nullable = true)) List<TareaHecha> hechoPorTarea` (`null` si la carga en
    puntos falló; `[]` si hoy no hay nada en ese alcance);
  - `public static List<CargaTecnicosRespuesta.TareaHecha> HechoPorTarea.lineas(List<Evento> eventos)`, y de paquete
    `Map<Tarea, String> HechoPorTarea.ETIQUETA` y `List<String> HechoPorTarea.ORDEN`;
  - `CargaPuntos.Fila` con un 7.º componente, `List<CargaTecnicosRespuesta.TareaHecha> tareas`, y un constructor de 6
    argumentos que lo deja en `List.of()` (las pruebas de antes compilan sin tocarlas);
  - en el OpenAPI: `hechoPorTarea` en `CargaTecnicosRespuestaFilaCarga` y el esquema `CargaTecnicosRespuestaTareaHecha`.

- [ ] **Step 1: Las pruebas de la pieza pura (fallan: la clase no existe)**

`S/src/test/java/com/reparaciones/servidor/rendimiento/HechoPorTareaTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha;
import org.junit.jupiter.api.Test;

import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** «Hecho hoy» de la burbuja del panel (spec 2026-12-28-salida-del-dia §8.2.4): etiquetas, agrupación, orden y detalle. */
class HechoPorTareaTest {

    static final LocalDateTime HOY = LocalDateTime.of(2026, 12, 28, 10, 0);

    static Evento ev(Tarea t, String detalle) {
        return new Evento(1, "350000000000001", HOY, t, detalle, "x", 'R', null, null, null, false, 0);
    }

    @Test void unaLineaPorPiezaOTareaEnElOrdenFijoNoPorCantidad() {
        var l = HechoPorTarea.lineas(List.of(ev(Tarea.LASER, null), ev(Tarea.CHASIS, null), ev(Tarea.BATERIA, null),
                ev(Tarea.CHASIS, null), ev(Tarea.GLASS, null), ev(Tarea.BATERIA, null), ev(Tarea.BATERIA, null),
                ev(Tarea.CHASIS, null), ev(Tarea.CHASIS, null)));
        assertEquals(List.of(
                new TareaHecha("Batería", 3, null),
                new TareaHecha("Chasis", 4, null),
                new TareaHecha("Glass", 1, null),
                new TareaHecha("Láser", 1, null)), l);
    }

    @Test void abrirYCerrarPulidoYLosTresOtroVanJuntosYCuentanAunqueDenCeroPuntos() {
        var l = HechoPorTarea.lineas(List.of(ev(Tarea.ABRIR, null), ev(Tarea.CERRAR, null), ev(Tarea.ABRIR_CERRAR, null),
                ev(Tarea.PULIDO, null), ev(Tarea.PULIR, null),
                ev(Tarea.OTRO, "altavoz"), ev(Tarea.SIN_COMENTARIO, null), ev(Tarea.OTRO_REFURBISH, null)));
        assertEquals(List.of(
                new TareaHecha("Pulido", 2, null),
                new TareaHecha("Abrir y cerrar", 3, null),
                new TareaHecha("Otro", 3, "altavoz")), l);
    }

    @Test void elDetalleDeOtroSinTextoLibreNiPiezaDesconocidaSinRepetirYEnOrden() {
        var l = HechoPorTarea.lineas(List.of(ev(Tarea.OTRO, "lavado/limpieza"), ev(Tarea.OTRO, "altavoz"),
                ev(Tarea.OTRO, "altavoz"), ev(Tarea.OTRO, "otro: cambio de tornillo"), ev(Tarea.OTRO, "pieza desconocida")));
        assertEquals(List.of(new TareaHecha("Otro", 5, "altavoz, lavado/limpieza")), l);
        assertEquals(List.of(new TareaHecha("Otro", 1, null)), HechoPorTarea.lineas(List.of(ev(Tarea.OTRO, "otro: algo"))));
    }

    @Test void sinEventosNoHayLineas() {
        assertEquals(List.of(), HechoPorTarea.lineas(List.of()));
    }

    @Test void todaTareaTieneEtiquetaYSuEtiquetaEstaEnElOrden() {
        for (Tarea t : Tarea.values()) {
            assertNotNull(HechoPorTarea.ETIQUETA.get(t), t.name());
            assertTrue(HechoPorTarea.ORDEN.contains(HechoPorTarea.ETIQUETA.get(t)), t.name());
        }
        assertEquals(14, HechoPorTarea.ORDEN.size());
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest=HechoPorTareaTest`
Expected: FAIL de compilación (`HechoPorTarea` y `CargaTecnicosRespuesta.TareaHecha` no existen).

- [ ] **Step 3: `TareaHecha` y `HechoPorTarea`**

En `CargaTecnicosRespuesta.java`, después del record `DesgloseDto` (solo el record; el campo de `FilaCarga` va en el paso
11, para que `ReparacionController` siga compilando hasta entonces):

```java

    /** Una línea de «Hecho hoy» de la burbuja del panel (spec 2026-12-28-salida-del-dia §8.2): la pieza o tarea («Batería»),
     *  cuántas se guardaron hoy y, solo en «Otro», los detalles conocidos («altavoz, lavado/limpieza»; null si no hay). */
    public record TareaHecha(String tarea, int cantidad, @Schema(nullable = true) String detalle) {}
```

`…/servidor/rendimiento/HechoPorTarea.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha;

import java.util.*;

/**
 * «Hecho hoy» de la burbuja del panel de carga (spec 2026-12-28-salida-del-dia §8.2.4): lo que un técnico ha guardado hoy,
 * contado por pieza o tarea. Cada evento (una pieza o tarea de un trabajo cerrado, ya sin duplicados, como en Rendimiento)
 * cuenta 1, dé los puntos que dé. Una línea por etiqueta, en un orden fijo (no por cantidad: así no bailan entre refrescos).
 * Puro.
 */
public final class HechoPorTarea {

    private HechoPorTarea() {}

    /** La línea de cada tarea. Abrir, cerrar y abrir y cerrar van juntas; pulido y «pulir» también; los tres «otro», en «Otro». */
    static final Map<Tarea, String> ETIQUETA = new EnumMap<>(Map.ofEntries(
            Map.entry(Tarea.BATERIA, "Batería"),
            Map.entry(Tarea.CHASIS, "Chasis"),
            Map.entry(Tarea.PANTALLA, "Pantalla"),
            Map.entry(Tarea.PUERTO_CARGA, "Puerto de carga"),
            Map.entry(Tarea.CAMARA, "Cámara"),
            Map.entry(Tarea.FACE_ID, "Face ID"),
            Map.entry(Tarea.DIGITALIZADOR, "Digitalizador"),
            Map.entry(Tarea.TAPA, "Tapa"),
            Map.entry(Tarea.GLASS, "Glass"),
            Map.entry(Tarea.MARCO, "Marco"),
            Map.entry(Tarea.PULIDO, "Pulido"),
            Map.entry(Tarea.PULIR, "Pulido"),
            Map.entry(Tarea.LASER, "Láser"),
            Map.entry(Tarea.ABRIR, "Abrir y cerrar"),
            Map.entry(Tarea.CERRAR, "Abrir y cerrar"),
            Map.entry(Tarea.ABRIR_CERRAR, "Abrir y cerrar"),
            Map.entry(Tarea.OTRO, "Otro"),
            Map.entry(Tarea.SIN_COMENTARIO, "Otro"),
            Map.entry(Tarea.OTRO_REFURBISH, "Otro")));

    /** Orden fijo de las líneas: las piezas de una reparación, glass, pulido y las tareas. */
    static final List<String> ORDEN = List.of("Batería", "Chasis", "Pantalla", "Puerto de carga", "Cámara", "Face ID",
            "Digitalizador", "Tapa", "Glass", "Marco", "Pulido", "Láser", "Abrir y cerrar", "Otro");

    private static final String OTRO = "Otro";

    /** Un detalle de «otro» que se enseña: no el texto libre que no se reconoce («otro: …») ni «pieza desconocida». */
    private static boolean seEnsena(String detalle) {
        return detalle != null && !detalle.startsWith("otro: ") && !detalle.equals("pieza desconocida");
    }

    /** Las líneas de los eventos de un técnico, ya filtrados por día y alcance. Sin líneas a 0. */
    public static List<TareaHecha> lineas(List<Evento> eventos) {
        Map<String, Integer> cuantas = new HashMap<>();
        SortedSet<String> detalles = new TreeSet<>();
        for (Evento e : eventos) {
            cuantas.merge(ETIQUETA.get(e.tarea()), 1, Integer::sum);
            if (e.tarea() == Tarea.OTRO && seEnsena(e.detalle())) detalles.add(e.detalle());
        }
        List<TareaHecha> out = new ArrayList<>();
        for (String etiqueta : ORDEN) {
            Integer n = cuantas.get(etiqueta);
            if (n == null) continue;
            String detalle = etiqueta.equals(OTRO) && !detalles.isEmpty() ? String.join(", ", detalles) : null;
            out.add(new TareaHecha(etiqueta, n, detalle));
        }
        return out;
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `cd S && mvn -q test -Dtest=HechoPorTareaTest`
Expected: PASS (5 pruebas).

- [ ] **Step 5: Las pruebas del recuento en la carga de hoy (fallan)**

En `CargaPuntosTest.java`, import `com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha` y, al final de la
clase:

```java
    static Evento t(int tec, String imei, LocalDateTime cuando, Tarea tarea) {
        return new Evento(tec, imei, cuando, tarea, null, "x", 'R', null, null, null, false, 0);
    }

    /** 1.20.0 (spec 2026-12-28-salida-del-dia §8.2.3): lo hecho hoy por pieza o tarea, en la misma pasada que los puntos. */
    @Test void loHechoHoyPorPiezaOTareaPorTecnicoYAlcance() {
        var ev = List.of(
                t(1, A, HOY.atTime(9, 0), Tarea.BATERIA),
                t(1, A, HOY.atTime(9, 5), Tarea.CHASIS),
                t(1, B, HOY.atTime(10, 0), Tarea.BATERIA),
                t(1, C, HOY.minusDays(1).atTime(10, 0), Tarea.PANTALLA),   // ayer: no cuenta
                t(2, A, HOY.atTime(11, 0), Tarea.GLASS),                    // otro técnico
                t(3, A, HOY.atTime(11, 0), Tarea.GLASS));                   // no está en el panel (inactivo)
        var total = CargaPuntos.calcular(HOY, ev, List.of(), EST, Map.of(1, 18.0, 2, 18.0), null);
        assertEquals(List.of(new TareaHecha("Batería", 2, null), new TareaHecha("Chasis", 1, null)), total.get(1).tareas());
        assertEquals(List.of(new TareaHecha("Glass", 1, null)), total.get(2).tareas());
        assertFalse(total.containsKey(3));
        var pedidos = CargaPuntos.calcular(HOY, ev, List.of(), EST, Map.of(1, 18.0, 2, 18.0), Set.of(B)::contains);
        assertEquals(List.of(new TareaHecha("Batería", 1, null)), pedidos.get(1).tareas());   // solo el IMEI con cliente
        assertEquals(List.of(), pedidos.get(2).tareas());
    }

    @Test void laFilaDeSeisArgumentosVaSinRecuentos() {
        assertEquals(List.of(), new CargaPuntos.Fila(1, 0, 0, 18.0, 0, 0).tareas());
    }
```

En `RendimientoServiceTest.java`, import `com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha` y, al final de
`cargaDeHoyConSuNivelYSusHoras` (después de `assertFalse(c.objetivoDia().containsKey(2));`):

```java
        // 1.20.0: de punta a punta, la fila «bati13» de hoy es «1 Batería» en los dos alcances (su IMEI tiene cliente)
        assertEquals(List.of(new TareaHecha("Batería", 1, null)), t1.tareas());
        assertEquals(List.of(new TareaHecha("Batería", 1, null)), c.pedidos().get(1).tareas());
        assertEquals(List.of(), c.total().get(2).tareas());
```

- [ ] **Step 6: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest='CargaPuntosTest,RendimientoServiceTest'`
Expected: FAIL de compilación (`CargaPuntos.Fila` no tiene `tareas()`).

- [ ] **Step 7: `CargaPuntos.java`**

Sustituir el fichero entero por:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha;

import java.time.LocalDate;
import java.util.*;
import java.util.function.Predicate;

/**
 * La carga de hoy en puntos (spec 2026-12-17-carga-por-puntos §5.3 y §6). Verde = puntos de hoy; de arriba = verde + lo que
 * queda de cada asignación abierta (estimación de su tipo menos lo ya hecho en ella, nunca negativo). En la misma pasada, lo
 * hecho hoy por pieza o tarea para la burbuja del panel (spec 2026-12-28-salida-del-dia §8.2): mismos eventos, mismo día,
 * mismos técnicos y mismo alcance que los puntos de hoy. Puro.
 */
public final class CargaPuntos {

    private CargaPuntos() {}

    /** tareas: lo hecho hoy por pieza o tarea en este alcance, agrupado y en orden ({@link HechoPorTarea}). */
    public record Fila(int idTec, double hecho, double pendiente, double cien, double pctHecho, double pctPendiente,
                       List<TareaHecha> tareas) {
        /** Sin recuentos (las pruebas de antes de la 1.20.0). */
        public Fila(int idTec, double hecho, double pendiente, double cien, double pctHecho, double pctPendiente) {
            this(idTec, hecho, pendiente, cien, pctHecho, pctPendiente, List.of());
        }
    }

    /** @param imeiConCliente null = alcance Total; si no, solo cuenta lo de los IMEI con cliente (alcance Pedidos). */
    public static Map<Integer, Fila> calcular(LocalDate hoy, List<Evento> conPuntos, List<Asignacion> abiertas,
                                              Map<TipoAsignacion, Double> estimacion, Map<Integer, Double> cienHoy,
                                              Predicate<String> imeiConCliente) {
        Map<Integer, double[]> acc = new HashMap<>();
        for (Integer id : cienHoy.keySet()) acc.put(id, new double[2]);
        Map<String, List<Evento>> porTecImei = new HashMap<>();
        Map<Integer, List<Evento>> deHoy = new HashMap<>();
        for (Evento e : conPuntos) {
            porTecImei.computeIfAbsent(e.idTec() + "|" + e.imei(), k -> new ArrayList<>()).add(e);
            if (!e.dia().equals(hoy) || !acc.containsKey(e.idTec())) continue;
            if (imeiConCliente != null && !imeiConCliente.test(e.imei())) continue;
            acc.get(e.idTec())[0] += e.puntos();
            deHoy.computeIfAbsent(e.idTec(), k -> new ArrayList<>()).add(e);
        }
        for (Asignacion a : abiertas) {
            if (!acc.containsKey(a.idTec()) || a.enEspera()) continue;
            if (imeiConCliente != null && !a.conCliente()) continue;
            double est = estimacion.getOrDefault(a.tipo(), 0.0);
            double hecho = Estimaciones.hechoEn(a, porTecImei.getOrDefault(a.idTec() + "|" + a.imei(), List.of()));
            acc.get(a.idTec())[1] += Math.max(est - hecho, 0);
        }
        Map<Integer, Fila> out = new LinkedHashMap<>();
        acc.forEach((id, x) -> {
            double cien = cienHoy.get(id);
            double ph = cien > 0 ? x[0] / cien * 100 : 0;
            double pp = cien > 0 ? x[1] / cien * 100 : 0;
            out.put(id, new Fila(id, x[0], x[1], cien, ph, pp, HechoPorTarea.lineas(deHoy.getOrDefault(id, List.of()))));
        });
        return out;
    }
}
```

(Lo único nuevo: el import, el 7.º componente con su constructor de 6, `deHoy` y el último argumento de `new Fila`. Si al
abrirlo el fichero no es el de `origin/main` que se copia aquí, se para y se avisa.)

- [ ] **Step 8: Comprobar que pasa**

Run: `cd S && mvn -q test -Dtest='HechoPorTareaTest,CargaPuntosTest,RendimientoServiceTest'`
Expected: PASS.

- [ ] **Step 9: Las pruebas de la fila del panel (fallan)**

En `CargaTecnicosControllerTest.java`, al final de la clase (nombres completos, como `mockearPuntos`):

```java
    /** 1.20.0 (spec 2026-12-28-salida-del-dia §8.2): lo hecho hoy por pieza o tarea, en cada alcance lo suyo. */
    private void mockearPuntosConTareas() {
        var bat3 = new com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha("Batería", 3, null);
        var cha1 = new com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha("Chasis", 1, null);
        var bat2 = new com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha("Batería", 2, null);
        var total1 = new com.reparaciones.servidor.rendimiento.CargaPuntos.Fila(1, 9.0, 3.0, 18.0, 50.0, 16.6667, List.of(bat3, cha1));
        var pedidos1 = new com.reparaciones.servidor.rendimiento.CargaPuntos.Fila(1, 5.0, 1.0, 18.0, 27.7778, 5.5556, List.of(bat2));
        var fila2 = new com.reparaciones.servidor.rendimiento.CargaPuntos.Fila(2, 0, 0, 16.0, 0, 0, List.of());
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenReturn(new com.reparaciones.servidor.rendimiento.RendimientoService.CargaHoy(
                java.util.Map.of(1, total1, 2, fila2), java.util.Map.of(1, pedidos1, 2, fila2),
                java.util.Map.of(), java.util.Map.of()));
    }

    /** Son recuentos, no puntos: LOGÍSTICA (aquí, el supertécnico) los ve, sin puntos. */
    @Test void logisticaVeLoHechoHoyPorPiezaOTareaDeCadaAlcanceSinPuntos() throws Exception {
        mockearTecnicosActivos();
        when(dao.getAsignaciones(any())).thenReturn(List.of());
        mockearPuntosConTareas();
        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[0].idTec").value(1))
                .andExpect(jsonPath("$.total[0].hechoPorTarea", org.hamcrest.Matchers.hasSize(2)))
                .andExpect(jsonPath("$.total[0].hechoPorTarea[0].tarea").value("Batería"))
                .andExpect(jsonPath("$.total[0].hechoPorTarea[0].cantidad").value(3))
                .andExpect(jsonPath("$.total[0].hechoPorTarea[0].detalle", nullValue()))
                .andExpect(jsonPath("$.total[0].hechoPorTarea[1].tarea").value("Chasis"))
                .andExpect(jsonPath("$.pedidos[0].hechoPorTarea", org.hamcrest.Matchers.hasSize(1)))
                .andExpect(jsonPath("$.pedidos[0].hechoPorTarea[0].cantidad").value(2))
                .andExpect(jsonPath("$.total[1].hechoPorTarea", org.hamcrest.Matchers.hasSize(0)))
                .andExpect(jsonPath("$.total[0].puntosHecho", nullValue()));
    }

    /** D12: si la carga en puntos falla, no hay recuentos (null, no []); lo pendiente sigue saliendo de las asignaciones. */
    @Test void siLosPuntosFallanNoHayRecuentosDeHoy() throws Exception {
        mockearTecnicosActivos();
        when(dao.getAsignaciones(any())).thenReturn(List.of(asig("A1", 1, null)));
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenThrow(new RuntimeException("sin base"));
        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", admin()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[0].hechoPorTarea", nullValue()))
                .andExpect(jsonPath("$.pedidos[0].hechoPorTarea", nullValue()))
                .andExpect(jsonPath("$.total[0].pendiente.normales").value(1));
    }
```

- [ ] **Step 10: Comprobar que falla**

Run: `cd S && mvn -q test -Dtest=CargaTecnicosControllerTest`
Expected: FAIL en las dos pruebas nuevas (`jsonPath`: no hay `hechoPorTarea`); las demás, en verde.

- [ ] **Step 11: El campo en `FilaCarga` y `filas(…)`**

En `CargaTecnicosRespuesta.java`, al final del Javadoc de `FilaCarga` añadir « hechoPorTarea: lo guardado hoy por pieza o
tarea en este alcance, para la burbuja del panel (spec 2026-12-28-salida-del-dia §8.2); va con todos los roles (no son
puntos); [] si hoy no hay nada; null si la carga en puntos falló.» y cerrar los componentes así (los dos de la Task 3 y el
nuevo):

```java
                            boolean ausente,
                            @Schema(nullable = true) String salidaHoy,
                            @Schema(nullable = true) String salidaHoyPor,
                            @ArraySchema(arraySchema = @Schema(nullable = true)) List<TareaHecha> hechoPorTarea) {}
```

Import `io.swagger.v3.oas.annotations.media.ArraySchema`. **No vale `@Schema(nullable = true)` en una lista de records:**
swagger pasa el `nullable` al esquema `TareaHecha`, su tipo en la web sale `{…} | null` y `tsc` falla en la Task 11.

En `ReparacionController.java`, el Javadoc de `filas(…)` pasa a:

```java
    /** Una fila por técnico ACTIVO, con ceros para quien no aparezca en el mapa, cada una con sus horas de hoy (1.11.0). El
     *  desglose por tipo de asignación (lo pendiente de la burbuja) sale siempre de las asignaciones; lo hecho hoy por pieza
     *  o tarea, de la carga en puntos (null si falló, spec 2026-12-28-salida-del-dia §8.2); los % salen de los puntos si los
     *  hay. */
```

y el `new CargaTecnicosRespuesta.FilaCarga(…)` termina en:

```java
                            conPuntos ? (nivel == null || nivel.usaMediana()) : null, ausente,
                            salida == null ? null : salida.salida().format(Salidas.HM),
                            salida == null ? null : salida.por(),
                            // para todos los roles: son recuentos, no puntos (D9); null si la carga en puntos falló (D12)
                            p == null ? null : p.tareas());
```

(`p` es la `CargaPuntos.Fila` del técnico en este alcance, la que ya se usa para los %: `null` cuando `enPuntos` es `null`.)

- [ ] **Step 12: Comprobar que pasa y que el OpenAPI lo lleva**

Run: `cd S && mvn -q test -Dtest='HechoPorTareaTest,CargaPuntosTest,RendimientoServiceTest,CargaTecnicosControllerTest,CargaTecnicosHorarioTest,CargaTecnicosTest,OpenApiContractTest'`
Expected: PASS. `grep -c '"hechoPorTarea"' target/openapi.json` → 1 o más; `grep -c 'CargaTecnicosRespuestaTareaHecha' target/openapi.json` → 1 o más.
En `target/openapi.json`, el esquema `CargaTecnicosRespuestaTareaHecha` no lleva `nullable` propio (solo su `detalle`) y la
propiedad `hechoPorTarea` sí. Dejarlo fijado en `OpenApiContractTest`, con el mismo estilo que sus otras comprobaciones.

- [ ] **Step 13: Datos privados y commit**

```bash
cd S && git add src/main/java/com/reparaciones/servidor/model/CargaTecnicosRespuesta.java src/main/java/com/reparaciones/servidor/rendimiento/HechoPorTarea.java src/main/java/com/reparaciones/servidor/rendimiento/CargaPuntos.java src/main/java/com/reparaciones/servidor/controller/ReparacionController.java src/test/java/com/reparaciones/servidor/rendimiento/HechoPorTareaTest.java src/test/java/com/reparaciones/servidor/rendimiento/CargaPuntosTest.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java
git commit -m "feat(carga): lo hecho hoy por pieza o tarea en la fila del panel (hechoPorTarea, en la misma pasada de la carga en puntos)"
```

Antes del `git add`, el mismo `git grep` de datos privados de la Task 4 (Step 5), con el mismo patrón: no debe sacar nada
nuevo de esta rama.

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
- Consumes: el OpenAPI del servidor con las Tasks 3 y 4 (`hechoPorTarea`, de la Task 10, llega en la Task 11).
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
`hechoPorTarea` no sale todavía: lo trae la Task 11.

- [ ] **Step 2: Los tipos en `client.ts`**

Después de `export type CambioAusencias = …`:

```ts
export type VistaSalidas = components['schemas']['SalidasVista']
export type CambioSalidas = components['schemas']['SalidasCambio']
export type DiaSalida = components['schemas']['SalidasDia']
export type MarcadaSalida = components['schemas']['SalidasMarcada']
```

Y en `W/src/modules/taller/test/fabrica.ts`, en el objeto por defecto de `filaCarga`, añadir
`salidaHoy: null, salidaHoyPor: null` (antes de `...parcial`).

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
    expect(o[0]).toMatchObject({ valor: '09:00', etiqueta: '9:00 · 0,5 h', etiquetaBoton: '9:00' })
    expect(o.at(-1)).toMatchObject({ valor: '21:00', etiqueta: '21:00 · 12 h', etiquetaBoton: '21:00' })
    expect(o).toHaveLength(25)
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

**Cambios del 28/12 al programarla (mandan sobre el código de abajo):** la ventana va sin `z-[60]` (sus combos y su
confirmación, en z-50, quedaban debajo); el panel no sube mientras está abierta (Task 7). Los errores, con una función propia
en el fichero y no con `mensajeInline` de gestión (un módulo no importa de otro y su 404 habla de usuarios). El cuerpo del `PUT`
lleva siempre los tres campos, con `null`. Al quitar la de hoy, la hora vuelve a su salida normal.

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
      HttpResponse.json({ message: 'La salida va en cuartos de hora, de 6:00 a 21:00.' }, { status: 422 })))
    const onCerrar = vi.fn()
    montar({ onCerrar })
    await userEvent.click(await screen.findByRole('button', { name: 'Sale a las' }))
    await userEvent.click(screen.getByRole('option', { name: /^18:00/ }))
    await userEvent.click(screen.getByRole('button', { name: 'Guardar' }))
    expect(await screen.findByText('La salida va en cuartos de hora, de 6:00 a 21:00.')).toBeInTheDocument()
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

En el mismo `describe`, cerrar la ventana sin guardar no deja el panel congelado (la ventana es un portal hijo del panel y
React la cuenta como «dentro»; ver Step 5):

```tsx
  it('pasar por la ventana y cerrarla no deja el panel congelado', async () => {
    servirCarga()
    server.use(http.get('*/api/tecnicos/1/salidas', () => HttpResponse.json({
      hoy: '2026-12-28', entradaHoy: '08:30', salidaNormalHoy: '14:30',
      dias: [{ fecha: '2026-12-28', entrada: '08:30', salidaNormal: '14:30' }], marcadas: [], saltados: [],
    })))
    abrirPanelCarga()
    const { queryClient } = montar(SESION_RENDIMIENTO)
    await userEvent.click(await screen.findByRole('button', { name: 'Salida de hoy de Técnico A' }))
    const ventana = await screen.findByRole('dialog', { name: 'Salida de Técnico A' })
    fireEvent.pointerLeave(panel())
    fireEvent.pointerEnter(ventana)
    await userEvent.keyboard('{Escape}')
    await waitFor(() => expect(screen.queryByRole('dialog')).toBeNull())
    servirCarga(SIGUIENTE)
    await act(() => queryClient.invalidateQueries({ queryKey: CLAVE_CARGA_TECNICOS }))
    await waitFor(() => expect(nombres()).toEqual(['Técnico C', 'Técnico A', 'Técnico B']))
  })
```

(`panel`, `nombres`, `SIGUIENTE` y `CLAVE_CARGA_TECNICOS` ya existen en el fichero.)

Y una prueba que ya existe cambia: «RENDIMIENTO sin LOGISTICA: ve la lista y la fila no es un botón» espera 0 botones en la
lista, y ahora están los relojes. Su comprobación pasa a:

```tsx
expect(within(lista).queryAllByRole('button').filter((b) => !b.getAttribute('aria-label')?.startsWith('Salida de hoy'))).toHaveLength(0)
```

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

En `lineaJornada`, las horas salen con `formatearHoras` de `./panel/salida` (Task 5: exactas en cuartos de hora, «9,25»), no
con la expresión repetida de arriba. Lo mismo con `horaCorta` para la hora de salida, aquí y en la etiqueta «hasta 18:00».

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

**Capa y sitio de la ventana (mandan sobre el código de abajo).** `<SalidaDiaDialog>` va **fuera** de la `<section>`, como
hermana suya en un fragmento (`<>…</>`): dentro, el `onMouseDown` de la `section` quitaría el foco a sus campos. Y mientras
`salidaDe` no es null, la `section` lleva `z-30` en vez de `CAPA`: el panel no sube a z-[55] y no tapa la ventana. Prueba en
`PanelCarga.test.tsx`: con la ventana abierta, la `section` no tiene la clase `[body:has([data-slot=dialog-overlay])_&]:z-[55]`;
cerrada, sí. Y otra: la ventana no está dentro de la `section` en el árbol de React (un `mouseDown` en ella no queda con
`defaultPrevented`).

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

**El ratón «encima», según el DOM.** La ventana (y la burbuja de la Task 11) son portales hijos de la `section`: con
`onPointerEnter`/`onPointerLeave` de React, pasar por ellos cuenta como entrar en el panel y, al cerrarse debajo del ratón, no
llega la salida: el panel se queda congelado y deja de refrescarse. Quitar `onPointerEnter` y `onPointerLeave` del JSX de la
`<section>` de `Ventana` y del `div` de `Pastilla`; en los dos, después de su `useColocarAnclado(…)`, poner
`useRatonEncima(cajaRef, onPointerEnter, onPointerLeave)` (imports `useEffect` y `type RefObject` de `react`):

```tsx
/** Ratón encima según el DOM, no según React: la burbuja y la ventana son portales hijos del panel y React las cuenta como «dentro». */
function useRatonEncima(ref: RefObject<HTMLElement | null>, entrar: () => void, salir: () => void) {
  useEffect(() => {
    const caja = ref.current
    if (!caja) return
    caja.addEventListener('pointerenter', entrar)
    caja.addEventListener('pointerleave', salir)
    return () => { caja.removeEventListener('pointerenter', entrar); caja.removeEventListener('pointerleave', salir) }
  }, [ref, entrar, salir])
}
```

`onGuardado={() => onPointerLeave()}` se queda.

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

### Task 11: Web — burbuja nueva de la fila

Va justo después de la Task 7 (orden `5-7 → 11`) y **sobre sus cambios en `FilaTecnico`** (prop `onSalida`, reloj, etiqueta
«hasta 18:00») y en `lineaJornada`. Spec §8.2 y D9-D12: la burbuja deja de ser el `title` y pasa a ser el Tooltip del ERP,
como la de «Trabajos» en IMEIs, con lo hecho hoy por pieza o tarea (del servidor, Task 10) y lo pendiente por tipo.

**Files:**
- Modify: `W/api/openapi.json`, `W/src/shared/api/schema.d.ts` (regenerados: traen `hechoPorTarea`)
- Modify: `W/src/modules/taller/test/fabrica.ts` (`filaCarga` con `hechoPorTarea: []`)
- Modify: `W/src/shared/api/client.ts` (tipo `TareaHecha`)
- Modify: `W/src/modules/taller/asignaciones/carga.ts`
- Modify: `W/src/modules/taller/asignaciones/carga.test.ts`
- Create: `W/src/modules/taller/asignaciones/panel/BurbujaFila.tsx`
- Modify: `W/src/modules/taller/asignaciones/panel/FilaTecnico.tsx` (entero)
- Modify: `W/src/modules/taller/asignaciones/panel/FilaTecnico.test.tsx` (entero)
- Modify: `W/src/modules/taller/asignaciones/panel/PanelCarga.test.tsx` (la prueba del `title` y la de salir por la burbuja)

**Interfaces:**
- Consumes:
  - de la Task 10, `FilaCarga.hechoPorTarea` (`TareaHecha[] | null`) y el esquema `CargaTecnicosRespuestaTareaHecha`;
  - de la Task 5, `filaCarga` de la fábrica con `salidaHoy: null, salidaHoyPor: null`;
  - de la Task 7, la firma de `FilaTecnico` (`onSalida`), el reloj, «hasta 18:00» y `lineaJornada` con la salida;
  - ya existentes: `Tooltip`, `TooltipContent`, `TooltipProvider`, `TooltipTrigger` de `@/shared/ui/tooltip`; `useEsMovil`
    de `@/shared/lib/movil`; `simularMovil` de `@/test/movil`.
- Produces:
  - en `client.ts`: `export type TareaHecha = components['schemas']['CargaTecnicosRespuestaTareaHecha']`;
  - en `carga.ts`:
    - `lineasPendiente(d: DesgloseCarga): TareaHecha[]`;
    - `cabeceraBurbuja(f: FilaCarga, alcance: Alcance): string`;
    - `lineasPie(f: FilaCarga): string[]` y `LINEAS_AUSENTE: string[]`;
    - fuera `textoTramo`, `textoDesglose` y `TOOLTIP_AUSENTE` (solo los usaba el `title`);
  - `panel/BurbujaFila.tsx`:
    `export function BurbujaFila({ fila, alcance, conPista }: { fila: FilaCarga; alcance: Alcance; conPista: boolean })`;
  - `FilaTecnico` con la misma firma que tras la Task 7.

- [ ] **Step 1: Regenerar los tipos (como en la Task 5)**

```bash
cd C:/Users/dev/Documents/wt/servidor-salida-dia && mvn -q test -Dtest=OpenApiContractTest
cp C:/Users/dev/Documents/wt/servidor-salida-dia/target/openapi.json C:/Users/dev/Documents/wt/web-salida-dia/api/openapi.json
cd C:/Users/dev/Documents/wt/web-salida-dia && npm run api:types:offline && grep -n "hechoPorTarea\|CargaTecnicosRespuestaTareaHecha" src/shared/api/schema.d.ts | head && git diff --stat
```
Expected: en `schema.d.ts`, `hechoPorTarea: components["schemas"]["CargaTecnicosRespuestaTareaHecha"][] | null` y el esquema
con `tarea: string`, `cantidad: number` y `detalle: string | null`, **sin `| null` propio** (si lo lleva, falta el
`@ArraySchema` de la Task 10: se para y se avisa). `git diff --stat` enseña solo `api/openapi.json` y
`src/shared/api/schema.d.ts`. En `W/src/modules/taller/test/fabrica.ts`, `filaCarga` lleva además `hechoPorTarea: []` (antes
de `...parcial`): sin él, `tsc` falla.

- [ ] **Step 2: El tipo en `client.ts`**

Después de `export type DesgloseCarga = …`:

```ts
/** Una línea de «Hecho hoy» de la burbuja del panel (1.20.0, spec 2026-12-28-salida-del-dia §8.2). */
export type TareaHecha = components['schemas']['CargaTecnicosRespuestaTareaHecha']
```

- [ ] **Step 3: Las pruebas de `carga.ts` (fallan)**

En `carga.test.ts`, el import de `./carga` pasa a:

```ts
import { altoMiniBarra, anchoBarra, cabeceraBurbuja, cuantosAlta, formatearPct, formatearPuntos, LINEAS_AUSENTE, lineasPendiente, lineasPie, lineasPuntos, textoPuntos, lineaJornada, nivelCarga, ordenarPorCarga, pctTotal, separarAusentes, textoSinJornada } from './carga'
```

y el bloque `describe('textoTramo y textoDesglose', …)` entero (sus tres `it`) se sustituye por:

```ts
describe('burbuja de la fila (1.20.0)', () => {
  it('pendiente: una línea por tipo, sin ceros, en el orden de siempre', () => {
    expect(lineasPendiente(desglose({ normales: 3, chasis: 1, enEsperaPieza: 2 }))).toEqual([
      { tarea: 'normales', cantidad: 3, detalle: null },
      { tarea: 'chasis', cantidad: 1, detalle: null },
      { tarea: 'en espera de pieza', cantidad: 2, detalle: null },
    ])
    expect(lineasPendiente(desglose({ porCerrar: 4, glass: 5 })).map((l) => l.tarea)).toEqual(['por cerrar', 'glass'])
    expect(lineasPendiente(desglose())).toEqual([])
  })

  it('cabecera: el alcance con sus dos % redondeados, o por qué hoy no hay', () => {
    expect(cabeceraBurbuja(filaCarga({ pctHecho: 37.4, pctPendiente: 27.8 }), 'total')).toBe('Total 65 % · 37 % hecho')
    expect(cabeceraBurbuja(filaCarga({ pctHecho: 20, pctPendiente: 30 }), 'pedidos')).toBe('Pedidos 50 % · 20 % hecho')
    expect(cabeceraBurbuja(filaCarga({ ausente: true }), 'total')).toBe('no viene hoy')
    expect(cabeceraBurbuja(filaCarga({ sinJornada: true, horarioPropio: true, horasHoy: 0 }), 'total')).toBe('no trabaja hoy')
    expect(cabeceraBurbuja(filaCarga({ sinJornada: true, horarioPropio: false, horasHoy: 0 }), 'pedidos')).toBe('sin jornada hoy')
  })

  it('bajo la raya: la jornada y los puntos si vienen; el ausente, lo del reparto de glass; sin jornada, nada', () => {
    expect(lineasPie(filaCarga())).toEqual([])
    expect(lineasPie(filaCarga({ horarioPropio: true, horasHoy: 6 }))).toEqual(['Jornada de hoy: 6 h (horario propio)'])
    expect(lineasPie(filaCarga({ puntosHecho: 10.84, puntosPendiente: 3.1, puntosCien: 19.12, objetivoDia: 19.12, usaMediana: false })))
      .toEqual(['Puntos: 10,8 hechos + 3,1 estimados', '100 % = su objetivo de hoy: 19,1 puntos'])
    expect(lineasPie(filaCarga({ ausente: true }))).toEqual(LINEAS_AUSENTE)
    expect(LINEAS_AUSENTE).toEqual(['El reparto automático de glass no le da nada hoy.', 'Se le puede asignar a mano.'])
    expect(lineasPie(filaCarga({ sinJornada: true, horarioPropio: true, horasHoy: 0, puntosHecho: 0, puntosCien: 0 }))).toEqual([])
  })
})
```

- [ ] **Step 4: Las pruebas de la fila y del panel (fallan)**

`W/src/modules/taller/asignaciones/panel/FilaTecnico.test.tsx`, entero (las tres pruebas de la Task 7 se quedan tal cual; las
que miraban el `title` pasan a mirar la burbuja):

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { afterEach, describe, expect, it, vi } from 'vitest'
import { simularMovil } from '@/test/movil'
import { desglose, filaCarga } from '../../test/fabrica'
import { FilaTecnico } from './FilaTecnico'

/** Pasa el ratón por la fila y devuelve la burbuja. Radix pinta, además de la visible, una copia con role="tooltip" para los
 *  lectores de pantalla, con el mismo texto: se mira esa. */
async function burbuja(nombre = 'Técnico A') {
  await userEvent.hover(screen.getByText(nombre))
  return screen.findByRole('tooltip')
}

afterEach(() => {
  vi.unstubAllGlobals()
})

describe('FilaTecnico con horario propio (1.11.0)', () => {
  it('la burbuja añade la jornada de hoy', async () => {
    render(<FilaTecnico fila={filaCarga({ nombre: 'Técnico 3', horarioPropio: true, horasHoy: 6 })} alcance="total" onElegir={() => {}} />)
    expect(await burbuja('Técnico 3')).toHaveTextContent('Jornada de hoy: 6 h (horario propio)')
  })
  it('el día que no trabaja dice «no trabaja hoy»', () => {
    render(<FilaTecnico fila={filaCarga({ sinJornada: true, horarioPropio: true, horasHoy: 0 })} alcance="total" onElegir={() => {}} />)
    expect(screen.getByText('no trabaja hoy')).toBeInTheDocument()
  })
  it('con puntos: «hechos / 100 %» en gris bajo el ✓, solo en escritorio, y sus líneas en la burbuja', async () => {
    render(<FilaTecnico fila={filaCarga({ pctHecho: 50, puntosHecho: 9, puntosPendiente: 3, puntosCien: 18, usaMediana: false })} alcance="total" onElegir={() => {}} />)
    const t = screen.getByText('9,0 / 18,0')
    expect(t).toHaveClass('max-md:hidden')
    expect(await burbuja()).toHaveTextContent('Puntos: 9,0 hechos + 3,0 estimados')
  })
  it('sin puntos no sale la cifra y la columna sigue en 58 px', () => {
    const { container } = render(<FilaTecnico fila={filaCarga({ pctHecho: 50 })} alcance="total" onElegir={() => {}} />)
    expect(screen.queryByText(/ \/ /)).toBeNull()
    expect(container.querySelector('.w-\\[58px\\]')).not.toBeNull()
  })
  it('sin onElegir la fila no se pulsa (RENDIMIENTO sin LOGISTICA) y la burbuja no dice «Click»', async () => {
    render(<FilaTecnico fila={filaCarga()} alcance="total" />)
    expect(screen.queryByRole('button')).toBeNull()
    const b = await burbuja()
    expect(b).toHaveTextContent('Hecho hoy')
    expect(b).not.toHaveTextContent('Click')
  })
})

describe('salida del día (1.20.0)', () => {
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
})

describe('burbuja de la fila (1.20.0)', () => {
  it('cabecera con el alcance, hecho hoy por pieza o tarea y pendiente por tipo; la fila ya no lleva title', async () => {
    const fila = filaCarga({
      pctHecho: 37, pctPendiente: 28, pendiente: desglose({ normales: 2, enEsperaPieza: 1 }),
      hechoPorTarea: [
        { tarea: 'Batería', cantidad: 3, detalle: null },
        { tarea: 'Chasis', cantidad: 4, detalle: null },
        { tarea: 'Otro', cantidad: 1, detalle: 'altavoz' },
      ],
    })
    render(<FilaTecnico fila={fila} alcance="total" onElegir={() => {}} />)
    expect(screen.getByRole('button')).not.toHaveAttribute('title')
    const b = await burbuja()
    expect(b).toHaveTextContent('Técnico A')
    expect(b).toHaveTextContent('Total 65 % · 37 % hecho')
    expect(b).toHaveTextContent(/Hecho hoy\s*3\s*Batería\s*4\s*Chasis\s*1\s*Otro · altavoz\s*Pendiente\s*2\s*normales\s*1\s*en espera de pieza/)
    expect(b).toHaveTextContent('Click: ver sus asignaciones')
  })

  it('vacíos: «nada todavía» y «nada asignado»; sin recuentos del servidor, «no se pudo contar ahora»', async () => {
    const { unmount } = render(<FilaTecnico fila={filaCarga()} alcance="pedidos" />)
    const vacia = await burbuja()
    expect(vacia).toHaveTextContent('Pedidos 0 % · 0 % hecho')
    expect(vacia).toHaveTextContent('nada todavía')
    expect(vacia).toHaveTextContent('nada asignado')
    unmount()
    render(<FilaTecnico fila={filaCarga({ hechoPorTarea: null })} alcance="total" />)
    expect(await burbuja()).toHaveTextContent('no se pudo contar ahora')
  })

  it('ausente: «no viene hoy» y lo del reparto de glass, sin secciones', async () => {
    render(<FilaTecnico fila={filaCarga({ ausente: true, hechoPorTarea: [{ tarea: 'Batería', cantidad: 1, detalle: null }] })} alcance="total" onElegir={() => {}} />)
    const b = await burbuja()
    expect(b).toHaveTextContent('no viene hoy')
    expect(b).toHaveTextContent('El reparto automático de glass no le da nada hoy.')
    expect(b).toHaveTextContent('Se le puede asignar a mano.')
    expect(b).not.toHaveTextContent('Hecho hoy')
    expect(b).toHaveTextContent('Click: ver sus asignaciones')
  })

  it('sin jornada: lo dice la cabecera, sin secciones', async () => {
    render(<FilaTecnico fila={filaCarga({ sinJornada: true, horarioPropio: true, horasHoy: 0 })} alcance="total" />)
    const b = await burbuja()
    expect(b).toHaveTextContent('no trabaja hoy')
    expect(b).not.toHaveTextContent('Pendiente')
  })

  it('en el móvil no hay burbuja (como antes) y tocar la fila sigue eligiendo', async () => {
    simularMovil()
    const onElegir = vi.fn()
    render(<FilaTecnico fila={filaCarga()} alcance="total" onElegir={onElegir} />)
    const fila = screen.getByRole('button')
    expect(fila).not.toHaveAttribute('title')
    expect(fila).not.toHaveAttribute('data-state')   // sin TooltipTrigger
    await userEvent.click(screen.getByText('Técnico A'))
    expect(onElegir).toHaveBeenCalledTimes(1)
    expect(screen.queryByRole('tooltip')).toBeNull()
  })
})
```

En `PanelCarga.test.tsx`, la prueba

```tsx
  it('el tooltip de la fila lleva el desglose y la pista del clic', async () => {
    servirCarga()
    montar()
    await esperarLista()
    expect(filaDe('Técnico A')).toHaveAttribute('title', 'Pendiente: 3 normales\nClick: ver sus asignaciones')
  })
```

se sustituye por:

```tsx
  it('la burbuja de la fila: lo de su alcance, la pista del clic y sin title (1.20.0)', async () => {
    servirCarga({
      pedidos: [{ ...RESPUESTA.pedidos[0], hechoPorTarea: [{ tarea: 'Batería', cantidad: 2, detalle: null }] }, ...RESPUESTA.pedidos.slice(1)],
      total: [{ ...RESPUESTA.total[0], hechoPorTarea: [{ tarea: 'Batería', cantidad: 3, detalle: null }, { tarea: 'Chasis', cantidad: 4, detalle: null }] }, ...RESPUESTA.total.slice(1)],
    })
    montar()
    await esperarLista()
    expect(filaDe('Técnico A')).not.toHaveAttribute('title')
    await userEvent.hover(filaDe('Técnico A'))
    const enPedidos = await screen.findByRole('tooltip')
    expect(enPedidos).toHaveTextContent('Pedidos 50 % · 20 % hecho')
    expect(enPedidos).toHaveTextContent(/Hecho hoy\s*2\s*Batería\s*Pendiente\s*3\s*normales/)
    expect(enPedidos).toHaveTextContent('Click: ver sus asignaciones')
    await userEvent.unhover(filaDe('Técnico A'))
    await waitFor(() => expect(screen.queryByRole('tooltip')).toBeNull())
    // «Pedidos | Total» cambia lo que cuentan las dos secciones
    await userEvent.click(within(panel()).getByRole('button', { name: 'Total' }))
    await userEvent.hover(filaDe('Técnico A'))
    const enTotal = await screen.findByRole('tooltip')
    expect(enTotal).toHaveTextContent('Total 95 % · 50 % hecho')
    expect(enTotal).toHaveTextContent(/Hecho hoy\s*3\s*Batería\s*4\s*Chasis\s*Pendiente\s*nada asignado/)
  })
```

- [ ] **Step 5: Comprobar que falla**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/carga.test.ts src/modules/taller/asignaciones/panel`
Expected: FAIL (no existen `cabeceraBurbuja`, `lineasPendiente`, `lineasPie` ni `LINEAS_AUSENTE`; la fila sigue con `title`
y sin `role="tooltip"`).

- [ ] **Step 6: `carga.ts`**

El import de tipos pasa a `import type { DesgloseCarga, FilaCarga, TareaHecha } from '@/shared/api/client'`.

`textoTramo` y `textoDesglose` (con sus Javadoc) se sustituyen por:

```ts
/** «Pendiente» de la burbuja (1.20.0, spec 2026-12-28-salida-del-dia §8.2): una línea por tipo de asignación abierta, sin
 *  ceros, en el orden de siempre. Con la forma de las de «Hecho hoy» que manda el servidor, para pintarlas igual. */
export function lineasPendiente(d: DesgloseCarga): TareaHecha[] {
  return ETIQUETAS.filter(([clave]) => d[clave] > 0).map(([clave, etiqueta]) => ({ tarea: etiqueta, cantidad: d[clave], detalle: null }))
}
```

(`ETIQUETAS`, justo encima, no cambia.) Y la última línea del fichero,
`export const TOOLTIP_AUSENTE = 'No viene hoy.\nEl reparto automático de glass no le da nada hoy.\nSe le puede asignar a mano.'`,
se sustituye por:

```ts
/** Hoy no viene (spec §12.1 y §17): lo que su burbuja dice bajo la raya. */
export const LINEAS_AUSENTE = ['El reparto automático de glass no le da nada hoy.', 'Se le puede asignar a mano.']

/** Lo de la derecha de la cabecera de la burbuja (1.20.0): el alcance con sus dos % redondeados («Total 65 % · 37 % hecho»),
 *  o por qué hoy no hay: «no viene hoy», o el texto pequeño de la fila sin jornada. */
export function cabeceraBurbuja(f: FilaCarga, alcance: Alcance): string {
  if (f.ausente) return 'no viene hoy'
  if (f.sinJornada) return textoSinJornada(f)
  return `${alcance === 'pedidos' ? 'Pedidos' : 'Total'} ${Math.round(pctTotal(f))} % · ${Math.round(f.pctHecho)} % hecho`
}

/** Bajo la raya de la burbuja (1.20.0): la jornada de hoy y, solo si el servidor mandó los puntos (RENDIMIENTO), sus dos
 *  líneas. El ausente, lo del reparto de glass; sin jornada, nada. */
export function lineasPie(f: FilaCarga): string[] {
  if (f.ausente) return LINEAS_AUSENTE
  if (f.sinJornada) return []
  const jornada = lineaJornada(f)
  return [...(jornada ? [jornada] : []), ...lineasPuntos(f)]
}
```

- [ ] **Step 7: `BurbujaFila.tsx`**

`W/src/modules/taller/asignaciones/panel/BurbujaFila.tsx`:

```tsx
import { Fragment } from 'react'
import type { FilaCarga, TareaHecha } from '@/shared/api/client'
import { cabeceraBurbuja, lineasPendiente, lineasPie, type Alcance } from '../carga'

/** Pista de la fila pulsable (LOGÍSTICA): pulsarla lleva a sus asignaciones. */
const PISTA_CLICK = 'Click: ver sus asignaciones'

/**
 * Lo de dentro de la burbuja de una fila del panel de carga (1.20.0, spec 2026-12-28-salida-del-dia §8.2, prototipo
 * `htmlBurbuja`): cabecera con el alcance y sus dos %, «Hecho hoy» por pieza o tarea (del servidor), «Pendiente» por tipo de
 * asignación y, bajo una raya, la jornada y los puntos si vienen. El ausente y el que no trabaja hoy, sin secciones. Va
 * dentro del TooltipContent de FilaTecnico, que pone el fondo, el ancho y la flecha.
 */
export function BurbujaFila({ fila, alcance, conPista }: { fila: FilaCarga; alcance: Alcance; conPista: boolean }) {
  const pie = lineasPie(fila)
  const conSecciones = !fila.ausente && !fila.sinJornada
  return (
    <>
      <div className="flex justify-between gap-3.5 font-bold">
        <span>{fila.nombre}</span>
        <span className="font-normal opacity-80">{cabeceraBurbuja(fila, alcance)}</span>
      </div>
      {conSecciones && (
        <>
          <Seccion titulo="Hecho hoy" lineas={fila.hechoPorTarea} vacio="nada todavía" />
          <Seccion titulo="Pendiente" lineas={lineasPendiente(fila.pendiente)} vacio="nada asignado" />
        </>
      )}
      {pie.length > 0 && (
        <div className="mt-1.5 border-t border-background/20 pt-1.5">
          {pie.map((l) => (
            <div key={l} className="opacity-90">{l}</div>
          ))}
        </div>
      )}
      {conPista && <div className="mt-1.5 text-[11px] opacity-60">{PISTA_CLICK}</div>}
    </>
  )
}

/** Un título de sección y sus líneas: la cantidad en su columna, en negrita y a la derecha; al lado, la etiqueta y su
 *  detalle más suave. `lineas` null (o sin el campo, con un servidor de antes): no se pudo contar (D12). */
function Seccion({ titulo, lineas, vacio }: { titulo: string; lineas: TareaHecha[] | null | undefined; vacio: string }) {
  return (
    <>
      <div className="mt-[7px] text-[10.5px] font-bold tracking-[.05em] uppercase opacity-65">{titulo}</div>
      {!lineas ? (
        <div className="pl-1 italic opacity-70">no se pudo contar ahora</div>
      ) : lineas.length === 0 ? (
        <div className="pl-1 italic opacity-70">{vacio}</div>
      ) : (
        <div className="mt-0.5 grid grid-cols-[auto_1fr] gap-x-2 gap-y-px pl-1">
          {lineas.map((l) => (
            <Fragment key={l.tarea}>
              <b className="text-right tabular-nums">{l.cantidad}</b>
              <span>
                {l.tarea}
                {l.detalle && <span className="opacity-70"> · {l.detalle}</span>}
              </span>
            </Fragment>
          ))}
        </div>
      )}
    </>
  )
}
```

- [ ] **Step 8: `FilaTecnico.tsx`**

Sustituir el fichero entero por (lo de la Task 7 se queda igual: el nombre con «hasta …», el reloj y el envoltorio; lo nuevo
es la burbuja y que la fila ya no lleva `title`):

```tsx
import { Clock } from 'lucide-react'
import type { FocusEvent } from 'react'
import type { FilaCarga } from '@/shared/api/client'
import { useEsMovil } from '@/shared/lib/movil'
import { cn } from '@/shared/lib/utils'
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from '@/shared/ui/tooltip'
import { anchoBarra, CLASE_BARRA_NIVEL, CLASE_TEXTO_NIVEL, formatearPct, nivelCarga, pctTotal, textoPuntos, textoSinJornada, type Alcance } from '../carga'
import { BurbujaFila } from './BurbujaFila'

/** Radix abre la burbuja con cualquier foco que no venga de pulsar; el que devuelve una ventana al cerrarse no debe abrirla
 *  (el mismo arreglo que CeldaTrabajos): solo el foco de teclado (:focus-visible). */
function soloConTeclado(e: FocusEvent<HTMLElement>) {
  let teclado: boolean
  try {
    teclado = e.currentTarget.matches(':focus-visible')
  } catch {
    teclado = false
  }
  if (!teclado) e.preventDefault()
}

/**
 * Una fila del panel de carga (spec 3a §11, en el ancho del panel de la 0.9.20): nombre + las dos barras en la misma escala
 * + las cifras, todo dentro de un botón (la fila entera es pulsable y enfocable; sin `onElegir`, un div que no se pulsa).
 * Como la de la ventana de antes, con el nombre en 72 px (antes 110) y las cifras en 58 px (antes 140). El porcentaje va en
 * su propio <span>: así se puede leer solo, sin el punto del alcance. Con RENDIMIENTO, «hechos / 100 %» en gris (spec
 * 2026-12-17 §12.1); en el móvil no sale (§12.4).
 * 1.20.0 (spec 2026-12-28-salida-del-dia): con salida marcada hoy, «hasta 18:00» bajo el nombre; con `onSalida` (RENDIMIENTO
 * y ADMIN), el reloj aparte, fuera del botón. La burbuja es el Tooltip del ERP a la izquierda de la fila (§8.2), no el
 * `title`; en el móvil no hay burbuja, como antes.
 */
export function FilaTecnico({ fila, alcance, onElegir, onSalida }: { fila: FilaCarga; alcance: Alcance; onElegir?: () => void; onSalida?: () => void }) {
  const movil = useEsMovil()
  const total = pctTotal(fila)
  const nivel = nivelCarga(total)
  const puntos = textoPuntos(fila)
  const hasta = fila.salidaHoy && !fila.ausente
    ? `hasta ${Number(fila.salidaHoy.slice(0, 2))}:${fila.salidaHoy.slice(3, 5)}` : null
  const nombre = hasta ? (
    <span className="flex w-[100px] shrink-0 flex-col">
      <span className="truncate text-[13px] font-bold text-azul-medio">{fila.nombre}</span>
      <span className="text-[10.5px] font-bold whitespace-nowrap text-azul-noche">{hasta}</span>
    </span>
  ) : <span className="w-[100px] shrink-0 truncate text-[13px] font-bold text-azul-medio">{fila.nombre}</span>
  // Hoy no viene: sin barras ni cifras, solo la etiqueta, en la misma caja de ancho para que las columnas cuadren.
  const contenidoAusente = (
    <>
      {nombre}
      <span className="flex-1 text-[12px] text-azul-gris italic">No viene hoy</span>
      <span className={cn('flex shrink-0 justify-end', puntos ? 'w-[96px] max-md:w-[58px]' : 'w-[58px]')}>
        <span className="rounded-full bg-[#fde4d3] px-2 text-[10.5px] font-bold whitespace-nowrap text-[#9a3412]">Ausente</span>
      </span>
    </>
  )
  const contenido = fila.ausente ? contenidoAusente : (
    <>
      {nombre}
      {/* Las dos barras comparten carril y escala: cuando la verde alcanza a la de arriba, el día está hecho. */}
      <span className="flex flex-1 flex-col gap-[3px]">
        <span className="block h-[10px] rounded bg-carga-pista">
          <span className={cn('block h-full rounded', CLASE_BARRA_NIVEL[nivel])} style={{ width: `${anchoBarra(total, fila.sinJornada)}%` }} />
        </span>
        <span className="block h-[5px] rounded bg-carga-pista">
          <span className="block h-full rounded bg-verde-ok" style={{ width: `${anchoBarra(fila.pctHecho, fila.sinJornada)}%` }} />
        </span>
      </span>
      <span className={cn('flex shrink-0 flex-col items-end', puntos ? 'w-[96px] max-md:w-[58px]' : 'w-[58px]')}>
        <span className={cn('flex items-center gap-1 text-[12px] font-bold', fila.sinJornada ? 'text-azul-medio' : CLASE_TEXTO_NIVEL[nivel])}>
          <span aria-hidden className={cn('text-[10px]', alcance === 'pedidos' ? 'text-carga-pedidos' : 'text-carga-total')}>●</span>
          {fila.sinJornada ? '—' : <span>{formatearPct(total)}</span>}
        </span>
        {fila.sinJornada ? (
          <span className="text-[9px] text-texto-sub">{textoSinJornada(fila)}</span>
        ) : (
          <span className="text-[10px] font-bold text-recibido-text">✓ {formatearPct(fila.pctHecho)}</span>
        )}
        {!fila.sinJornada && puntos && <span className="text-[10px] text-texto-sub max-md:hidden">{puntos}</span>}
      </span>
    </>
  )
  const atenuada = fila.ausente ? 'opacity-55' : ''
  const filaBase = onElegir ? (
    <button
      type="button"
      onClick={onElegir}
      onFocus={soloConTeclado}
      className={cn('flex w-full cursor-pointer items-center gap-2 rounded px-1 py-1 text-left hover:bg-seleccion-suave', atenuada)}
    >
      {contenido}
    </button>
  ) : (
    <div className={cn('flex w-full items-center gap-2 rounded px-1 py-1 text-left', atenuada)}>{contenido}</div>
  )
  // El provider va en la fila, como en CeldaTrabajos: así la fila vale sola (pruebas) y el panel no necesita uno.
  const conBurbuja = movil ? filaBase : (
    <TooltipProvider delayDuration={400} disableHoverableContent>
      <Tooltip>
        <TooltipTrigger asChild>{filaBase}</TooltipTrigger>
        {/* z-[56]: por encima del panel, que sube a z-[55] con otra ventana abierta. */}
        <TooltipContent side="left" sideOffset={8} collisionPadding={8} className="z-[56] max-w-[380px] py-2 text-left text-[12px] leading-snug">
          <BurbujaFila fila={fila} alcance={alcance} conPista={onElegir !== undefined} />
        </TooltipContent>
      </Tooltip>
    </TooltipProvider>
  )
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
  if (!onSalida) return conBurbuja
  return (
    <div className="flex w-full items-center gap-1">
      <div className="min-w-0 flex-1">{conBurbuja}</div>
      {reloj}
    </div>
  )
}
```

**Antes de dar por buena esta parte:** comparar con el `FilaTecnico.tsx` que dejó la Task 7 (`git diff HEAD --
src/modules/taller/asignaciones/panel/FilaTecnico.tsx`): el diff solo puede tocar los imports, `soloConTeclado`, el Javadoc,
`useEsMovil`, la línea del `title` (fuera), `filaBase` y `conBurbuja`. Si la Task 7 dejó el nombre, el reloj o el envoltorio
con otras clases, se quedan las de la Task 7.

**Salir del panel por encima de la burbuja no lo congela.** Lo resuelve `useRatonEncima` (Task 7); aquí va la prueba que lo
protege, en `PanelCarga.test.tsx`:

```tsx
  it('pasar por la burbuja al salir no deja el panel congelado', async () => {
    servirCarga()
    const { queryClient } = montar()
    await esperarLista()
    await userEvent.hover(filaDe('Técnico A'))
    await screen.findByRole('tooltip')
    fireEvent.pointerLeave(panel())
    fireEvent.pointerEnter(document.querySelector('[data-slot="tooltip-content"]')!)
    servirCarga(SIGUIENTE)
    await act(() => queryClient.invalidateQueries({ queryKey: CLAVE_CARGA_TECNICOS }))
    await waitFor(() => expect(nombres()).toEqual(['Técnico C', 'Técnico A', 'Técnico B']))
  })
```

- [ ] **Step 9: Comprobar que pasa, compila y no queda `title` en la fila**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/carga.test.ts src/modules/taller/asignaciones/panel && npx tsc -p tsconfig.app.json --noEmit && npx eslint src/modules/taller/asignaciones && grep -n "title=" src/modules/taller/asignaciones/panel/FilaTecnico.tsx && grep -rn "textoDesglose\|TOOLTIP_AUSENTE\|textoTramo" src/modules/taller/asignaciones`
Expected: PASS, sin errores de tipos ni de lint; el primer `grep` saca solo el `title="Salida de hoy"` del reloj y el
segundo no saca nada (el `textoDesglose` de `src/modules/taller/lib/grupoImei.ts` es otro y no se toca).

- [ ] **Step 10: Commit**

```bash
cd W && git add api/openapi.json src/shared/api/schema.d.ts src/shared/api/client.ts src/modules/taller/asignaciones
git commit -m "feat(carga): burbuja nueva de la fila del panel con el Tooltip del ERP (hecho hoy por pieza o tarea, pendiente por tipo)"
```

---

### Task 8: E2E de preprod y prueba visual

**Files:**
- Create: `W/tests/e2e/salida-dia.spec.ts`
- Modify: `W/tests/local/carga-puntos-visual.spec.ts` (la burbuja nueva, spec §8.2)
- Create (fuera del repo): las capturas en `C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/salida-dia/`

**Interfaces:**
- Consumes: `GET` y `PUT /api/tecnicos/{idTec}/salidas`, `GET /api/reparaciones/carga-tecnicos` (con `hechoPorTarea` de la
  Task 10), la burbuja de la Task 11, y las variables de entorno E2E de siempre: `ADMIN_USER`, `ADMIN_PASS` y
  `E2E_TEC_PRUEBA`, que es el **nombre** del técnico de prueba, como en el resto de E2E (su `idTec` se busca en la carga).

- [ ] **Step 1: La E2E (solo se escribe aquí; se corre en preprod en el turno de la versión)**

`W/tests/e2e/salida-dia.spec.ts`:

```ts
import { expect, test, type APIRequestContext } from '@playwright/test'
import { entrar } from './entrar.ts'

/**
 * «Sale hoy a las…» (1.20.0, spec 2026-12-28-salida-del-dia). Solo contra PREPRODUCCIÓN (letrero). ESCRIBE: con ADMIN_USER
 * marca una salida de hoy para E2E_TEC_PRUEBA y comprueba que horasHoy y salidaHoy de su fila de la carga cambian; luego un
 * rango y quitarlo. afterAll quita lo que haya marcado. Se salta si hoy no trabaja o si ya tenía algo marcado (no se toca
 * lo que no es suyo). La última prueba solo lee: lo hecho hoy por pieza o tarea de la burbuja (spec §8.2).
 */
test.describe.configure({ mode: 'serial' })
test.use({ storageState: { cookies: [], origins: [] } })

const LETRERO_PRE = 'PREPRODUCCIÓN · datos de prueba'
type Vista = { hoy: string; entradaHoy: string | null; salidaNormalHoy: string | null; dias: { fecha: string }[]; marcadas: { fecha: string; salida: string }[] }
let adm: { ctx: APIRequestContext; headers: Record<string, string> } | null = null
const TECNICO = process.env.E2E_TEC_PRUEBA
let idTec = 0
const marcados = new Set<string>()

const aMin = (h: string) => Number(h.slice(0, 2)) * 60 + Number(h.slice(3, 5))
const horas = (e: string, s: string) => { let d = aMin(s) - aMin(e); if (d > 360) d -= 30; return d / 60 }

test.beforeAll(async ({ playwright, browser }, testInfo) => {
  const baseURL = testInfo.project.use.baseURL as string
  test.skip(!process.env.ADMIN_USER || !process.env.ADMIN_PASS || !TECNICO, 'Faltan ADMIN_USER, ADMIN_PASS o E2E_TEC_PRUEBA')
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
  const carga = await ctx.get('/api/reparaciones/carga-tecnicos', { headers: adm.headers })
  expect(carga.status()).toBe(200)
  // Si el nombre no está, falla: saltarse el fichero entero parecería que todo va bien.
  const suya = ((await carga.json()) as { total: { idTec: number; nombre: string }[] }).total.find((f) => f.nombre === TECNICO)
  expect(suya, 'E2E_TEC_PRUEBA tiene que ser el nombre de un técnico activo').toBeTruthy()
  idTec = suya!.idTec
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

/** Orden fijo de «Hecho hoy» (spec §8.2.4). */
const ORDEN_HECHO = ['Batería', 'Chasis', 'Pantalla', 'Puerto de carga', 'Cámara', 'Face ID', 'Digitalizador', 'Tapa', 'Glass',
  'Marco', 'Pulido', 'Láser', 'Abrir y cerrar', 'Otro']
type Linea = { tarea: string; cantidad: number; detalle: string | null }
type FilaHecho = { idTec: number; hechoPorTarea: Linea[] | null }

test('lo hecho hoy por pieza o tarea: en las dos listas, en orden, y Pedidos nunca pasa de Total (solo lee)', async () => {
  const r = await adm!.ctx.get('/api/reparaciones/carga-tecnicos', { headers: adm!.headers })
  expect(r.status()).toBe(200)
  const c = (await r.json()) as { total: FilaHecho[]; pedidos: FilaHecho[] }
  for (const f of [...c.total, ...c.pedidos]) {
    expect(f.hechoPorTarea, `técnico ${f.idTec}: null solo si la carga en puntos falló (mirar el log del servidor)`).not.toBeNull()
    const pos = f.hechoPorTarea!.map((l) => ORDEN_HECHO.indexOf(l.tarea))
    expect(pos.every((p) => p >= 0), `técnico ${f.idTec}: etiquetas de la tabla`).toBe(true)
    expect(pos, `técnico ${f.idTec}: en el orden fijo`).toEqual([...pos].sort((a, b) => a - b))
    expect(f.hechoPorTarea!.every((l) => l.cantidad > 0)).toBe(true)
  }
  for (const p of c.pedidos) {
    const t = c.total.find((x) => x.idTec === p.idTec)!
    for (const l of p.hechoPorTarea!)
      expect(l.cantidad).toBeLessThanOrEqual(t.hechoPorTarea!.find((x) => x.tarea === l.tarea)?.cantidad ?? 0)
  }
})
```

Comprobar que compila: `cd W && npx tsc --noEmit -p tsconfig.node.json` o `npx playwright test --list tests/e2e/salida-dia.spec.ts`
(sale la lista de 3 pruebas sin ejecutarlas).

- [ ] **Step 2: Prueba visual con Playwright local (escritorio y móvil)**

Con la API falsa de `tests/local` (sesión admin, panel abierto), sacar capturas del panel con el reloj, de la ventana a
1280 px y de la ventana a 390 px, y mirarlas:
- el panel no tapa la ✕ de la ventana a 1280 px;
- en el móvil, la ventana ocupa la pantalla entera, los combos van a todo el ancho y el reloj mide 44 px.

Si `tests/local/apiFalsa.ts` no sirve `/api/tecnicos/*/salidas`, añadir ahí una respuesta fija (técnico inventado,
mismos datos que `SalidaDiaDialog.test.tsx`). Las capturas van al scratchpad, nunca al repo.

**La burbuja nueva (spec §8.2).** En `tests/local/carga-puntos-visual.spec.ts`, la fábrica `filaCarga` lleva además
`salidaHoy: null, salidaHoyPor: null` y lo hecho hoy (inventado; el ausente también lo lleva, pero su burbuja no lo enseña):

```ts
  hechoPorTarea: [
    { tarea: 'Batería', cantidad: 3, detalle: null }, { tarea: 'Chasis', cantidad: 4, detalle: null },
    { tarea: 'Glass', cantidad: 1, detalle: null }, { tarea: 'Otro', cantidad: 1, detalle: 'altavoz' },
  ],
```

y, dentro del `for (const { ancho, alto, movil } of ANCHOS)`, después de «panel de carga sin RENDIMIENTO (logística)»:

```ts
    for (const quien of ['rendimiento', 'logistica'] as const) {
      test(`burbuja de la fila como ${quien} (1.20.0)`, async ({ page }) => {
        await preparar(page, quien, { panel: 'abierto' })
        await page.goto('/stock')
        await esperarCarga(page)
        const panel = page.getByRole('region', { name: 'Carga de técnicos' })
        const lista = panel.getByRole('list', { name: 'Carga por técnico' })
        const nombre = lista.getByText('Técnico A', { exact: true })
        // la fila ya no lleva el title del navegador (el reloj sí, «Salida de hoy»)
        await expect(lista.locator('[title]:not([title="Salida de hoy"])')).toHaveCount(0)
        const burbuja = page.locator('[data-slot="tooltip-content"]')
        if (movil) {
          // en el móvil no hay burbuja, como antes (logística: el toque lleva a Asignaciones)
          await nombre.tap()
          await expect(burbuja).toHaveCount(0)
          return
        }
        await nombre.hover()
        await expect(burbuja).toBeVisible()
        await expect(burbuja).toContainText('Pedidos')
        await expect(burbuja).toContainText('Hecho hoy')
        await expect(burbuja).toContainText('Otro · altavoz')
        if (quien === 'rendimiento') {
          await expect(burbuja).toContainText('Puntos:')
          await expect(burbuja).not.toContainText('Click: ver sus asignaciones')
        } else {
          await expect(burbuja).not.toContainText('Puntos:')
          await expect(burbuja).toContainText('Click: ver sus asignaciones')
        }
        // a la izquierda de la fila, sin taparla
        const caja = (await burbuja.boundingBox())!
        const fila = (await nombre.boundingBox())!
        expect(caja.x + caja.width).toBeLessThanOrEqual(fila.x)
        await captura(page, `cp-burbuja-${quien}-pedidos-${ancho}.png`)
        await page.mouse.move(0, 0)
        await expect(burbuja).toHaveCount(0)
        await panel.getByRole('button', { name: 'Total', exact: true }).click()
        await nombre.hover()
        await expect(burbuja).toContainText('Total')
        await captura(page, `cp-burbuja-${quien}-total-${ancho}.png`)
      })
    }
```

Mirar las capturas de la burbuja contra el prototipo (`htmlBurbuja`): cabecera, las dos secciones con la cantidad en su
columna, la raya, la flecha hacia la fila. Y a mano, una vez, a 1280 px:
- Con la ventana «Salida de …» abierta, el panel queda detrás del fondo oscuro y no tapa la ventana; las listas de los dos combos
  y la confirmación de «Quitar todos» salen encima de ella y se pueden pulsar.
- Con otra ventana abierta (Asignar), el panel sube, la burbuja de una fila sale por encima (`z-[56]` > `z-[55]`), el reloj abre
  «Salida de …» encima de las dos, y al cerrarla la primera sigue abierta con lo que tenía escrito.
- Con una ventana abierta y una burbuja a la vista, Escape no puede cerrar las dos a la vez ni perder lo elegido.
- Con el panel arrastrado a la izquierda de la pantalla, la burbuja sale a la derecha y puede tapar el reloj mientras el ratón
  está en la fila: comprobar que al ir hacia el reloj se quita y se puede pulsar.
- Salir del panel despacio hacia la izquierda, por encima de la burbuja, y esperar al refresco de 30 s: el panel cambia.

- [ ] **Step 3: Prueba de escritorio a 0 px**

```bash
cd C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q origin && git worktree add ../../wt/ref-escritorio-v1190 v1.19.0
cd C:/Users/dev/Documents/wt/ref-escritorio-v1190 && npm ci && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.19.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
cd C:/Users/dev/Documents/wt/web-salida-dia && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.19.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```
(Si `C:/Users/dev/Documents/capturas-escritorio/v1.19.0` ya existe, saltar los dos primeros comandos.)
Expected: todo a 0 px **menos** `carga-abierta-1280/1366/1920`: son el panel con sesión ADMIN y cambian a propósito por
el reloj. Abrir los tres diffs y comprobar que lo único distinto es la columna del reloj y el ancho de las barras.
La burbuja nueva (Task 11) no sale en ninguna captura (no hay ratón encima) y cambiar el `title` por el Tooltip no mueve
nada: si otra captura con el panel cambia, es un fallo de la Task 11. Apuntar el resultado en el informe de la tarea.

- [ ] **Step 4: Commit**

```bash
cd W && git add tests/e2e/salida-dia.spec.ts tests/local
git commit -m "test(carga): E2E de preprod de la salida del día y de lo hecho hoy por pieza o tarea; la burbuja nueva en la prueba visual"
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

### La burbuja de la fila (1.20.0)

Al pasar el ratón por una fila del panel sale la burbuja del ERP (el Tooltip, como la de «Trabajos» en IMEIs), a la
izquierda de la fila; ya no es el `title` del navegador. En el móvil no hay burbuja. De arriba abajo:

- el nombre y, a la derecha, el alcance del panel con sus dos %: «Total 65 % · 37 % hecho» o «Pedidos …»;
- **Hecho hoy**: lo que ha guardado hoy, una línea por pieza o tarea («3 Batería», «4 Chasis», «1 Otro · altavoz»);
- **Pendiente**: sus asignaciones abiertas por tipo («2 normales», «1 en espera de pieza»);
- la jornada de hoy y, solo con RENDIMIENTO, los puntos; «Click: ver sus asignaciones» si la fila se pulsa (LOGÍSTICA).

«Pedidos | Total» cambia lo que cuentan las dos secciones. Los recuentos de «Hecho hoy» salen de los mismos eventos que ya
lee la carga en puntos de hoy (`CargaPuntos.calcular`, campo `hechoPorTarea` de la fila), sin consultas nuevas; en Pedidos,
solo los IMEI con cliente. Cada pieza o tarea cuenta 1, dé los puntos que dé: abrir y cerrar guardados en dos filas son «2
Abrir y cerrar», y en una sola, 1; una fila con cantidad 2 cuenta 1, como en los puntos; una tapa escrita a mano en un «otro»
sale en «Otro». Si la carga en puntos falla, «Hecho hoy» dice
«no se pudo contar ahora» y el panel sigue con la fórmula de antes.

| Línea (en este orden) | Tareas |
|---|---|
| Batería · Chasis · Pantalla · Puerto de carga · Cámara · Face ID · Digitalizador · Tapa · Glass · Marco | la suya |
| Pulido | `PULIDO`, `PULIR` |
| Láser | `LASER` |
| Abrir y cerrar | `ABRIR`, `CERRAR`, `ABRIR_CERRAR` |
| Otro (con los detalles conocidos detrás, nunca el texto libre) | `OTRO`, `SIN_COMENTARIO`, `OTRO_REFURBISH` |

Spec `docs/superpowers/specs/2026-12-28-salida-del-dia-design.md` §8.2.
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

**También en la 1.20.0: la burbuja de la fila del panel.** «Hecho hoy» pasa de asignaciones cerradas a lo guardado hoy por
pieza o tarea, con el Tooltip del ERP en vez del `title`; los recuentos salen de los eventos que ya lee la carga en puntos
(sin consultas nuevas), con etiquetas y orden fijos; si la carga en puntos falla, no se cuentan y se dice. Descartado:
contar asignaciones (no le sirve a quien reparte) y una consulta propia (más carga en cada refresco del panel).
```

- [ ] **Step 3: Estado del spec y commit**

En el spec, el párrafo del estado (de `- **Estado:** diseño, prototipo y plan aprobados (28/12). Ampliado el mismo día…`
a `…las tareas 10 y 11 del plan.`) pasa a una línea:
`- **Estado:** diseño, prototipo y plan aprobados (28/12), con la burbuja nueva de la fila (§8.2); en código.`

```bash
cd D && git add docs/modulos/rendimiento-y-carga.md docs/decisiones/2026-12-28-salida-del-dia.md docs/superpowers/specs/2026-12-28-salida-del-dia-design.md
git commit -m "docs(carga): salida del día y burbuja nueva de la fila en el módulo de rendimiento y carga, con su decisión"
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
