# Objetivo del mes por racha y mejor semana, a un año — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que el objetivo del mes salga de la racha de cada técnico (sus mejores N jornadas seguidas del año) y de la
referencia del mejor ((su mejor semana + su racha) ÷ 2), con el nivel medido a un año, y que sea el único objetivo del ERP
(Carga por puntos, panel de carga y Estadísticas).

**Architecture:**
- **Servidor** (paquete `rendimiento`):
  - pieza pura nueva `Rachas` (días con jornada por técnico, racha, mejor semana);
  - `Niveles` pasa a un año (con la ventana de 6 meses aparte para calibración, igualación y estimación) y su `calcular`
    hace media de rachas, mejor, referencia y objetivo;
  - `RendimientoDAO` guarda las columnas nuevas de `Objetivo_mes` (con `REGLA = 'RACHA'`);
  - `RendimientoService` rehace el mes con la regla nueva (también si el mes se guardó con la vieja), guarda en memoria la
    serie de días para la vista previa, valida los pesos (suma < 100) y da las vistas nuevas (racha, mejor semana, unidades).
- **Estadísticas** (paquete `estadisticas`): deja de calcular su objetivo; la foto lleva los objetivos guardados del mes.
- **Web:** Técnicos (columnas Racha y Mejor semana, cabecera, explicación, unidades), Objetivos (cuatro campos, suma de
  pesos, vista previa con racha y semana), Estadísticas (Datos y método con nivel, racha y objetivo) y el texto de la
  burbuja del panel.
- **Migración aditiva** con vuelta atrás.

**Tech Stack:**
- Servidor: Java 17, Spring Boot 3.3, JdbcTemplate, MariaDB; JUnit 5, Mockito, springdoc.
- Web: React 19, TypeScript, TanStack Query, openapi-fetch, Tailwind; Vitest, Testing Library, msw; Playwright.

**Spec:** `docs/superpowers/specs/2026-12-23-objetivo-por-racha-design.md` (repo raíz, rama `docs_objetivo_racha`). Manda
el spec: si algo de aquí lo contradice, se para y se pregunta. Prototipo aprobado:
`docs/superpowers/specs/assets/2026-12-23-objetivo-por-racha-prototipo.html`.

**Rutas** (abreviadas en el plan):
- **S** = `C:/Users/dev/Documents/wt/servidor-objetivo-racha`: servidor, rama `dev_objetivo_racha` desde `origin/main`.
- **W** = `C:/Users/dev/Documents/wt/web-objetivo-racha`: web, rama `dev_objetivo_racha` desde `origin/main`.
- **D** = `C:/Users/dev/Documents/wt/docs-objetivo-racha`: repo raíz, rama `docs_objetivo_racha`.
- Java: `S/src/main/java/com/reparaciones/servidor/…` y `S/src/test/java/com/reparaciones/servidor/…`.

**Orden:** 0 → 1-7 (servidor) → 8-10 (web) → 11 (docs). Cada tarea deja sus pruebas en verde.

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
- Web: ERP components only (no native `<select>`); no fixed widths without `max-md:`; desktop visual test at 0 px except the
  screens this version changes (Técnicos, Objetivos, Datos y método, Equipo).
- E2E only in preprod, with data created through the API and cleaned up. Never in production.
- Valores exactos del spec: un año = 12 meses antes del día 1, suelo `2026-07-06`; calibración, igualación y estimación
  siguen en 6 meses; racha de N jornadas (`OBJ_MIN_OBJETIVO`, 20 de partida, límites 5-120); semana válida con
  `MIN_DIAS_SEMANA = 4` días con jornada; referencia = max((S★ + R★) ÷ 2, R★); objetivo = R + p_media × (M − R) +
  p_ref × (Ref − R), cada paréntesis solo si es positivo; pesos de partida 10 y 25 (`OBJ_PESO_MEDIA`, `OBJ_PESO_MEJOR`),
  cada uno 0-100 y juntos menos de 100; `OBJ_MIN_EQUIPO` 60 (1-250); M = media de las rachas de los que cuentan (él incluido).

---

### Task 0: Worktrees y punto de partida

**Files:** ninguno.

- [ ] **Step 1: Crear las ramas desde `origin/main`**

```bash
cd C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q origin && git worktree add C:/Users/dev/Documents/wt/servidor-objetivo-racha -b dev_objetivo_racha origin/main
cd C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q origin && git worktree add C:/Users/dev/Documents/wt/web-objetivo-racha -b dev_objetivo_racha origin/main
cd C:/Users/dev/Documents/wt/web-objetivo-racha && npm ci
```

- [ ] **Step 2: Comprobar que las pruebas que se van a tocar pasan antes de empezar**

```bash
cd C:/Users/dev/Documents/wt/servidor-objetivo-racha && mvn -q test -Dtest='NivelesTest,RendimientoServiceTest,RendimientoCambiosTest,RendimientoDAOTest,RendimientoControllerTest,ReferenciasTest,MigracionCalibracionDiasTest'
cd C:/Users/dev/Documents/wt/web-objetivo-racha && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas src/modules/taller/asignaciones/carga.test.ts
```
Expected: todo en verde. Si algo falla ya en `main`, parar y avisar.

---

### Task 1: `Rachas` — días con jornada, racha y mejor semana (pieza pura)

**Files:**
- Create: `S/src/main/java/com/reparaciones/servidor/rendimiento/Rachas.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/RachasTest.java`

**Interfaces:**
- Produces:
  - `Rachas.MIN_DIAS_SEMANA = 4`
  - `record Rachas.Dia(LocalDate dia, double puntos, double jornadas)`
  - `record Rachas.Tramo(double media, LocalDate desde, LocalDate hasta, int dias)`
  - `static Map<Integer, List<Dia>> dias(List<Evento> marcados, Jornadas.Horarios horarios, LocalDate desde, LocalDate hasta, DiasAusente ausente)`
  - `static Optional<Tramo> racha(List<Dia> dias, double n)`
  - `static Optional<Tramo> mejorSemana(List<Dia> dias)`

- [ ] **Step 1: Escribir las pruebas**

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Racha y mejor semana (spec 2026-12-23-objetivo-por-racha §2). 2026-11-02 es lunes. */
class RachasTest {

    static final LocalDate L = LocalDate.of(2026, 11, 2);
    static final Jornadas.Horarios TALLER = (tec, dia) -> Horario.TALLER;

    static Rachas.Dia d(LocalDate dia, double puntos, double jornadas) { return new Rachas.Dia(dia, puntos, jornadas); }

    /** n días de lunes a viernes seguidos desde el lunes L, cada uno con su media y una jornada. */
    static List<Rachas.Dia> laborables(double... medias) {
        List<Rachas.Dia> out = new ArrayList<>();
        LocalDate x = L;
        for (double m : medias) {
            while (x.getDayOfWeek().getValue() > 5) x = x.plusDays(1);
            out.add(d(x, m, 1.0));
            x = x.plusDays(1);
        }
        return out;
    }

    static Evento e(int tec, LocalDateTime cuando, double puntos, boolean extra) {
        return new Evento(tec, "350000000000001", cuando, Tarea.BATERIA, null, "bati13", 'R', null, null, null, extra, puntos);
    }

    @Test void losDiasSonLosQueTienenJornadaConSusPuntosEnHorario() {
        var ev = List.of(e(1, L.atTime(10, 0), 2.0, false), e(1, L.atTime(19, 0), 5.0, true),
                e(1, L.plusDays(2).atTime(11, 0), 3.0, false), e(1, L.plusDays(3).atTime(11, 0), 4.0, false));
        DiasAusente aus = DiasAusente.de(Map.of(1, Set.of(L.plusDays(3))));
        var dias = Rachas.dias(ev, TALLER, L, L.plusDays(6), aus).get(1);
        assertEquals(2, dias.size());                                   // el jueves no viene: fuera
        assertEquals(d(L, 2.0, Horario.TALLER.horasDe(L.getDayOfWeek()) / 8), dias.get(0));   // la hora extra no suma
        assertEquals(L.plusDays(2), dias.get(1).dia());
    }

    @Test void laRachaEsLaMejorMediaDeNJornadasSeguidas() {
        var dias = laborables(10, 10, 20, 20, 20, 10);
        var r = Rachas.racha(dias, 3).orElseThrow();
        assertEquals(20.0, r.media(), 1e-9);
        assertEquals(L.plusDays(2), r.desde());
        assertEquals(L.plusDays(4), r.hasta());
        assertEquals(3, r.dias());
    }

    @Test void losDiasSinJornadaNoCortanLaRacha() {
        // viernes y lunes siguiente son seguidos en la serie: el fin de semana no está
        var dias = List.of(d(L.plusDays(4), 20, 1), d(L.plusDays(7), 20, 1), d(L.plusDays(8), 20, 1), d(L.plusDays(9), 5, 1));
        var r = Rachas.racha(dias, 3).orElseThrow();
        assertEquals(20.0, r.media(), 1e-9);
        assertEquals(L.plusDays(4), r.desde());
        assertEquals(L.plusDays(8), r.hasta());
    }

    @Test void conDiasDeSeisHorasElTramoTieneMasDias() {
        var dias = new ArrayList<Rachas.Dia>();
        for (int i = 0; i < 4; i++) dias.add(d(L.plusDays(i), 15.0 * 0.75, 0.75));     // 4 días = 3 jornadas
        var r = Rachas.racha(dias, 3).orElseThrow();
        assertEquals(4, r.dias());
        assertEquals(15.0, r.media(), 1e-9);
    }

    @Test void enEmpateGanaLaMasReciente() {
        var r = Rachas.racha(laborables(12, 12, 9, 12, 12), 2).orElseThrow();
        assertEquals(L.plusDays(3), r.desde());
    }

    @Test void sinNJornadasNoHayRacha() {
        assertTrue(Rachas.racha(laborables(20, 20), 3).isEmpty());
        assertTrue(Rachas.racha(List.of(), 3).isEmpty());
    }

    @Test void laMejorSemanaNecesitaCuatroDiasConJornada() {
        var dias = new ArrayList<>(laborables(10, 10, 10, 10, 10));              // semana del 02/11: media 10
        dias.add(d(L.plusDays(7), 30, 1));                                        // semana del 09/11: 3 días
        dias.add(d(L.plusDays(8), 30, 1));
        dias.add(d(L.plusDays(9), 30, 1));
        var s = Rachas.mejorSemana(dias).orElseThrow();
        assertEquals(10.0, s.media(), 1e-9);
        assertEquals(L, s.desde());
        assertEquals(5, s.dias());
        dias.add(d(L.plusDays(10), 30, 1));                                       // con el cuarto día ya vale
        assertEquals(L.plusDays(7), Rachas.mejorSemana(dias).orElseThrow().desde());
    }

    @Test void laSemanaCuentaDiasNoJornadas() {
        var dias = new ArrayList<Rachas.Dia>();
        for (int i = 0; i < 5; i++) dias.add(d(L.plusDays(i), 12 * 0.75, 0.75));   // semana entera de 6 h: 3,75 jornadas
        assertEquals(12.0, Rachas.mejorSemana(dias).orElseThrow().media(), 1e-9);
    }

    @Test void sinSemanaValidaNoHayMejorSemana() {
        assertTrue(Rachas.mejorSemana(laborables(20, 20, 20)).isEmpty());
    }
}
```

- [ ] **Step 2: Ver que fallan**

Run: `cd S && mvn -q test -Dtest=RachasTest`
Expected: FAIL de compilación («cannot find symbol: class Rachas»).

- [ ] **Step 3: Escribir `Rachas`**

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.*;

/**
 * Racha y mejor semana de cada técnico (spec 2026-12-23-objetivo-por-racha §2). Puro.
 * La serie de un técnico son sus días con jornada, en orden: los días sin jornada (fin de semana, vacaciones, días que no
 * viene, días sin cierres en su horario) no están, así que no cortan la racha.
 */
public final class Rachas {

    private Rachas() {}

    /** Días con jornada que necesita una semana para contar (§2.2): días, no jornadas (una semana de 6 h son 3,75). */
    public static final int MIN_DIAS_SEMANA = 4;

    /** Un día con jornada: sus puntos en horario y sus jornadas (horas de su horario ese día ÷ 8). */
    public record Dia(LocalDate dia, double puntos, double jornadas) {}

    /** Un tramo: media (puntos ÷ jornadas), primer y último día (en la semana, su lunes y su último día) y días con jornada. */
    public record Tramo(double media, LocalDate desde, LocalDate hasta, int dias) {}

    /** Por técnico, sus días con jornada entre dos días (incluidos), sin los días que no viene, en orden de fecha. */
    public static Map<Integer, List<Dia>> dias(List<Evento> marcados, Jornadas.Horarios horarios, LocalDate desde,
                                                LocalDate hasta, DiasAusente ausente) {
        List<Evento> cuentan = new ArrayList<>();
        Map<Integer, Map<LocalDate, Double>> puntos = new HashMap<>();
        for (Evento e : marcados) {
            if (e.dia().isBefore(desde) || e.dia().isAfter(hasta) || ausente.en(e.idTec(), e.dia())) continue;
            cuentan.add(e);
            if (!e.extra()) puntos.computeIfAbsent(e.idTec(), k -> new HashMap<>()).merge(e.dia(), e.puntos(), Double::sum);
        }
        Map<Integer, List<Dia>> out = new HashMap<>();
        for (Jornadas.DiaJornada d : Jornadas.jornadas(cuentan, horarios)) {
            if (d.jornadas() <= 0) continue;
            double p = puntos.getOrDefault(d.idTec(), Map.of()).getOrDefault(d.dia(), 0.0);
            out.computeIfAbsent(d.idTec(), k -> new ArrayList<>()).add(new Dia(d.dia(), p, d.jornadas()));
        }
        out.values().forEach(l -> l.sort(Comparator.comparing(Dia::dia)));
        return out;
    }

    /** La mejor media de días seguidos que juntan n jornadas o más (§2.1). Empate: la más reciente. Vacío si no llega a n. */
    public static Optional<Tramo> racha(List<Dia> dias, double n) {
        Tramo mejor = null;
        int j = 0;
        double p = 0, jor = 0;
        for (int i = 0; i < dias.size(); i++) {
            while (j < dias.size() && jor < n - 1e-9) {
                p += dias.get(j).puntos();
                jor += dias.get(j).jornadas();
                j++;
            }
            if (jor < n - 1e-9) break;
            double media = p / jor;
            if (mejor == null || media > mejor.media() - 1e-9)
                mejor = new Tramo(media, dias.get(i).dia(), dias.get(j - 1).dia(), j - i);
            p -= dias.get(i).puntos();
            jor -= dias.get(i).jornadas();
        }
        return Optional.ofNullable(mejor);
    }

    /** La semana (de lunes a domingo) con más puntos por jornada y MIN_DIAS_SEMANA días con jornada o más (§2.2).
     *  Empate: la más reciente. Vacío si ninguna vale. */
    public static Optional<Tramo> mejorSemana(List<Dia> dias) {
        Map<LocalDate, List<Dia>> porSemana = new TreeMap<>();
        for (Dia d : dias) porSemana.computeIfAbsent(d.dia().with(DayOfWeek.MONDAY), k -> new ArrayList<>()).add(d);
        Tramo mejor = null;
        for (var en : porSemana.entrySet()) {
            List<Dia> s = en.getValue();
            if (s.size() < MIN_DIAS_SEMANA) continue;
            double p = 0, jor = 0;
            for (Dia d : s) {
                p += d.puntos();
                jor += d.jornadas();
            }
            double media = p / jor;
            if (mejor == null || media > mejor.media() - 1e-9)
                mejor = new Tramo(media, en.getKey(), s.get(s.size() - 1).dia(), s.size());
        }
        return Optional.ofNullable(mejor);
    }
}
```

- [ ] **Step 4: Ver que pasan**

Run: `cd S && mvn -q test -Dtest=RachasTest`
Expected: PASS (9 pruebas). Si `losDiasSonLosQueTienenJornada…` falla por la jornada del lunes, mirar `Horario.TALLER.horasDe`
y ajustar solo la prueba (el código no).

- [ ] **Step 5: Commit**

```bash
cd S && git add src/main/java/com/reparaciones/servidor/rendimiento/Rachas.java src/test/java/com/reparaciones/servidor/rendimiento/RachasTest.java
git commit -m "feat(rendimiento): Rachas, racha de N jornadas seguidas y mejor semana de cada tecnico"
```

---

### Task 2: `Niveles` — un año, y el objetivo por racha y referencia

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/Niveles.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/NivelesTest.java`

**Interfaces:**
- Consumes: `Rachas` (Task 1).
- Produces:
  - `Niveles.MESES = 12`, `Niveles.MESES_TABLA = 6`, `Niveles.desde(YearMonth)` (un año, con suelo), `Niveles.desdeTabla(YearMonth)` (6 meses, con suelo), `Niveles.hasta(YearMonth)` (igual que hoy).
  - `Parametros(double pesoMedia, double pesoMejor, double minEquipo, double minObjetivo)`: mismos nombres; `pesoMejor` = peso de la referencia; `minObjetivo` = jornadas de la racha. `porDefecto()` = `(10, 25, 60, 20)`.
  - `record Nivel(int idTec, Papel papel, double nivel, double jornadas, boolean usaMediana, Double mediaGrupo, Double mejorGrupo, Double objetivo, Rachas.Tramo racha, Rachas.Tramo semana, Double referencia, Integer idMejor)`; `mediaGrupo` = media de rachas; `mejorGrupo` = racha del mejor.
  - `static List<Nivel> calcular(Map<Integer, Ritmo> ritmos, Map<Integer, List<Rachas.Dia>> dias, Map<Integer, Papel> papeles, Parametros p)`.

- [ ] **Step 1: Cambiar las pruebas**

En `NivelesTest`:
- `laVentanaEsDeSeisMesesSinPasarDelSuelo` se sustituye por:

```java
    @Test void laVentanaDelNivelEsDeUnAnoYLaDeLaTablaDeSeisMesesSinPasarDelSuelo() {
        assertEquals(LocalDate.of(2026, 7, 6), Niveles.desde(YearMonth.of(2026, 12)));
        assertEquals(LocalDate.of(2026, 11, 30), Niveles.hasta(YearMonth.of(2026, 12)));
        assertEquals(LocalDate.of(2026, 7, 6), Niveles.desde(YearMonth.of(2027, 3)));
        assertEquals(LocalDate.of(2026, 9, 1), Niveles.desdeTabla(YearMonth.of(2027, 3)));
        assertEquals(LocalDate.of(2026, 9, 1), Niveles.desde(YearMonth.of(2027, 9)));
    }
```

- Las llamadas `Niveles.calcular(rit, pap, P)` pasan a `Niveles.calcular(rit, dias(rit), pap, P)` con este ayudante, que
  da a cada técnico una serie plana con su media (así su racha = su nivel y su mejor semana = su nivel):

```java
    /** Cada técnico con días de una jornada a su media, de lunes a viernes desde el 06/07/2026: racha = semana = nivel. */
    static Map<Integer, List<Rachas.Dia>> dias(Map<Integer, Niveles.Ritmo> rit) {
        Map<Integer, List<Rachas.Dia>> out = new HashMap<>();
        rit.forEach((id, r) -> {
            List<Rachas.Dia> l = new ArrayList<>();
            LocalDate x = LocalDate.of(2026, 7, 6);
            for (int i = 0; i < (int) Math.round(r.jornadas()); i++) {
                while (x.getDayOfWeek().getValue() > 5) x = x.plusDays(1);
                l.add(new Rachas.Dia(x, r.porJornada() == null ? 0 : r.porJornada(), 1.0));
                x = x.plusDays(1);
            }
            out.put(id, l);
        });
        return out;
    }
```

- `objetivoConLaMediaDelRestoYElMejor` se sustituye por las pruebas del ejemplo del spec §4 (rachas 21, 18, 16 y 14 con 80
  jornadas; el mejor con una semana de 24 → referencia 22,5; media de rachas 17,25):

```java
    /** Serie con una racha r y, si semana != null, una semana de 5 días a esa media al final. */
    static List<Rachas.Dia> serie(double r, Double semana, int jornadas) {
        List<Rachas.Dia> l = new ArrayList<>();
        LocalDate x = LocalDate.of(2026, 7, 6);
        for (int i = 0; i < jornadas; i++) {
            while (x.getDayOfWeek().getValue() > 5) x = x.plusDays(1);
            l.add(new Rachas.Dia(x, r, 1.0));
            x = x.plusDays(1);
        }
        if (semana != null) {
            x = x.with(java.time.DayOfWeek.MONDAY).plusWeeks(1);
            for (int i = 0; i < 5; i++) l.add(new Rachas.Dia(x.plusDays(i), semana, 1.0));
        }
        return l;
    }

    @Test void objetivoConLaMediaDeRachasYLaReferenciaDelMejor() {
        Map<Integer, List<Rachas.Dia>> d = Map.of(1, serie(21, 24.0, 80), 2, serie(18, null, 80), 3, serie(16, null, 80),
                4, serie(14, null, 80));
        Map<Integer, Niveles.Ritmo> rit = new HashMap<>();
        d.forEach((id, l) -> rit.put(id, new Niveles.Ritmo(l.stream().mapToDouble(Rachas.Dia::puntos).sum(), l.size(), 0, 0)));
        Map<Integer, Papel> pap = Map.of(1, Papel.TALLER, 2, Papel.TALLER, 3, Papel.TALLER, 4, Papel.TALLER);
        var l = Niveles.calcular(rit, d, pap, P);
        var mejor = de(l, 1);
        // racha del mejor: sus 20 últimas jornadas mezclan 15 días a 21 y la semana a 24 → (15×21 + 5×24) ÷ 20 = 21,75
        assertEquals(21.75, mejor.racha().media(), 1e-9);
        assertEquals(24.0, mejor.semana().media(), 1e-9);
        double media = (21.75 + 18 + 16 + 14) / 4;
        double ref = (24.0 + 21.75) / 2;
        assertEquals(media, mejor.mediaGrupo(), 1e-9);
        assertEquals(21.75, mejor.mejorGrupo(), 1e-9);
        assertEquals(ref, mejor.referencia(), 1e-9);
        assertEquals(1, mejor.idMejor());
        assertEquals(21.75 + 0.25 * (ref - 21.75), mejor.objetivo(), 1e-9);      // el mejor también sube
        var t3 = de(l, 3);
        assertEquals(16 + 0.10 * (media - 16) + 0.25 * (ref - 16), t3.objetivo(), 1e-9);
        var t2 = de(l, 2);
        assertEquals(18 + 0.10 * (media - 18) + 0.25 * (ref - 18), t2.objetivo(), 1e-9);
    }

    @Test void quienHaceMasSiempreTieneMasObjetivo() {
        for (var p : List.of(P, new Niveles.Parametros(0, 99, 60, 20), new Niveles.Parametros(49, 50, 60, 20))) {
            Map<Integer, List<Rachas.Dia>> d = new HashMap<>();
            Map<Integer, Niveles.Ritmo> rit = new HashMap<>();
            Map<Integer, Papel> pap = new HashMap<>();
            double[] rachas = {9, 12.5, 14, 15.5, 17, 20};
            for (int i = 0; i < rachas.length; i++) {
                d.put(i + 1, serie(rachas[i], i == rachas.length - 1 ? 26.0 : null, 80));
                rit.put(i + 1, new Niveles.Ritmo(rachas[i] * 80, 80, 0, 0));
                pap.put(i + 1, Papel.TALLER);
            }
            var l = Niveles.calcular(rit, d, pap, p);
            for (int i = 1; i < rachas.length; i++)
                assertTrue(de(l, i + 1).objetivo() > de(l, i).objetivo(), p + ": " + i);
        }
    }

    @Test void sinSemanaValidaLaReferenciaEsLaRachaDelMejor() {
        // trabaja lunes, martes y miércoles: ninguna semana llega a 4 días, así que no hay mejor semana
        List<Rachas.Dia> l = new ArrayList<>();
        LocalDate lunes = LocalDate.of(2026, 7, 6);
        for (int s = 0; s < 30; s++)
            for (int i = 0; i < 3; i++) l.add(new Rachas.Dia(lunes.plusWeeks(s).plusDays(i), 20, 1.0));
        var n = de(Niveles.calcular(Map.of(1, r(20, 90)), Map.of(1, l), Map.of(1, Papel.TALLER), P), 1);
        assertNull(n.semana());
        assertEquals(20.0, n.referencia(), 1e-9);
        assertEquals(20.0, n.objetivo(), 1e-9);
    }

    @Test void conMenosDeSesentaJornadasTieneObjetivoPeroNoMueveElEquipo() {
        Map<Integer, List<Rachas.Dia>> d = Map.of(1, serie(15, 18.0, 80), 2, serie(23, 30.0, 30));
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, new Niveles.Ritmo(15 * 80 + 18 * 5, 85, 0, 0),
                2, new Niveles.Ritmo(23 * 30 + 30 * 5, 35, 0, 0));
        var l = Niveles.calcular(rit, d, Map.of(1, Papel.TALLER, 2, Papel.TALLER), P);
        var nuevo = de(l, 2);
        assertEquals(1, nuevo.idMejor());                       // el nuevo no es el mejor aunque tenga más racha
        assertNotNull(nuevo.objetivo());
        assertEquals(nuevo.racha().media(), nuevo.objetivo(), 1e-9);   // por encima de la referencia: se queda en su racha
        assertEquals(de(l, 1).racha().media(), de(l, 1).mediaGrupo(), 1e-9);   // la media solo con el que cuenta
    }

    @Test void sinRachaNoHayObjetivoYElApoyoNada() {
        Map<Integer, List<Rachas.Dia>> d = Map.of(1, serie(15, null, 80), 2, serie(14, null, 12), 3, serie(16, null, 80));
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15, 80), 2, r(14, 12), 3, r(16, 80));
        var l = Niveles.calcular(rit, d, Map.of(1, Papel.TALLER, 2, Papel.TALLER, 3, Papel.APOYO), P);
        assertNull(de(l, 2).racha());
        assertNull(de(l, 2).objetivo());
        assertEquals(14.0, de(l, 2).nivel(), 1e-9);              // con nivel propio
        assertNull(de(l, 3).objetivo());
        assertNull(de(l, 3).racha());
        assertTrue(de(l, 3).usaMediana());
    }

    @Test void sinNadieEnElEquipoElObjetivoEsLaRacha() {
        var n = de(Niveles.calcular(Map.of(1, r(15, 30)), Map.of(1, serie(15, 20.0, 30)), Map.of(1, Papel.TALLER), P), 1);
        assertNull(n.mediaGrupo());
        assertNull(n.referencia());
        assertEquals(n.racha().media(), n.objetivo(), 1e-9);
    }

    @Test void losParametrosDePartidaSon10_25_60_20() {
        assertEquals(new Niveles.Parametros(10, 25, 60, 20), Niveles.Parametros.porDefecto());
    }
```

Las pruebas que queden de la regla vieja (por ejemplo «el mejor mantiene su nivel», `conTreintaJornadasNoCuentaParaElEquipoPeroTieneObjetivo`) se adaptan a la regla nueva o se borran si las cubre una de arriba; las de mediana y ritmo no cambian salvo la firma.

- [ ] **Step 2: Ver que fallan**

Run: `cd S && mvn -q test -Dtest=NivelesTest`
Expected: FAIL de compilación (`desdeTabla`, `calcular` con 4 argumentos, `racha()`).

- [ ] **Step 3: Cambiar `Niveles`**

Ventanas y parámetros:

```java
    /** Antes de esta fecha el ERP no tenía todas las reparaciones. */
    public static final LocalDate SUELO = LocalDate.of(2026, 7, 6);
    /** Nivel, racha y mejor semana: el último año (spec 2026-12-23-objetivo-por-racha §2). */
    public static final int MESES = 12;
    /** Calibración, igualación de glass y estimación por asignación: siguen con 6 meses (spec §5). */
    public static final int MESES_TABLA = 6;

    /** pesoMejor = peso de la referencia del mejor; minObjetivo = jornadas seguidas de la racha, que son también el mínimo
     *  para tener objetivo (spec §6). Los nombres se quedan para no cambiar la API ni las claves de Parametro. */
    public record Parametros(double pesoMedia, double pesoMejor, double minEquipo, double minObjetivo) {
        public static Parametros porDefecto() { return new Parametros(10, 25, 60, 20); }
    }

    /** nivel = el suyo, o la mediana del taller si usaMediana. mediaGrupo = media de rachas de los que cuentan en el equipo;
     *  mejorGrupo = racha del mejor; referencia = (mejor semana del mejor + su racha) ÷ 2, nunca menos que su racha. Racha,
     *  semana y objetivo solo en el equipo (Taller). */
    public record Nivel(int idTec, Papel papel, double nivel, double jornadas, boolean usaMediana,
                        Double mediaGrupo, Double mejorGrupo, Double objetivo,
                        Rachas.Tramo racha, Rachas.Tramo semana, Double referencia, Integer idMejor) {}

    public static LocalDate desde(YearMonth mes) { return conSuelo(mes.atDay(1).minusMonths(MESES)); }

    public static LocalDate desdeTabla(YearMonth mes) { return conSuelo(mes.atDay(1).minusMonths(MESES_TABLA)); }

    private static LocalDate conSuelo(LocalDate d) { return d.isBefore(SUELO) ? SUELO : d; }
```

`calcular` nuevo (sustituye al de hoy; `medianaTaller`, `mediana`, `ritmo` y `Propio` no cambian):

```java
    /** Un nivel por técnico de {@code papeles} (los activos), ordenados por id (spec 2026-12-23-objetivo-por-racha §2-§4). */
    public static List<Nivel> calcular(Map<Integer, Ritmo> ritmos, Map<Integer, List<Rachas.Dia>> dias,
                                       Map<Integer, Papel> papeles, Parametros p) {
        Map<Integer, Double> propio = new HashMap<>();
        papeles.forEach((id, papel) -> {
            Ritmo r = ritmos.get(id);
            if (r != null && r.jornadas() > 0 && r.puntos() > 0) propio.put(id, r.puntos() / r.jornadas());   // nivel 0 = sin nivel propio
        });
        List<Propio> propios = new ArrayList<>();
        propio.forEach((id, n) -> propios.add(new Propio(papeles.get(id), n, ritmos.get(id).jornadas())));
        Double med = medianaTaller(propios, p.minEquipo());
        double mediana = med == null ? 0 : med;

        Map<Integer, Rachas.Tramo> racha = new HashMap<>(), semana = new HashMap<>();
        for (var en : papeles.entrySet()) {
            int id = en.getKey();
            if (!en.getValue().cuentaEnEquipo() || !propio.containsKey(id)) continue;
            List<Rachas.Dia> d = dias.getOrDefault(id, List.of());
            Rachas.racha(d, p.minObjetivo()).ifPresent(t -> racha.put(id, t));
            Rachas.mejorSemana(d).ifPresent(t -> semana.put(id, t));
        }
        // Cuentan en el equipo (spec §3): Taller, con racha y minEquipo jornadas o más en el año
        List<Integer> cuentan = racha.keySet().stream().filter(id -> ritmos.get(id).jornadas() >= p.minEquipo()).sorted().toList();
        Double media = cuentan.isEmpty() ? null : cuentan.stream().mapToDouble(id -> racha.get(id).media()).average().orElseThrow();
        Integer idMejor = cuentan.stream().max(Comparator.<Integer>comparingDouble(id -> racha.get(id).media())
                .thenComparingDouble(id -> ritmos.get(id).jornadas())
                .thenComparing(Comparator.<Integer>reverseOrder())).orElse(null);
        Double rMejor = idMejor == null ? null : racha.get(idMejor).media();
        Double ref = null;
        if (idMejor != null) {
            Rachas.Tramo s = semana.get(idMejor);
            ref = s == null ? rMejor : Math.max((s.media() + rMejor) / 2, rMejor);
        }

        List<Nivel> out = new ArrayList<>();
        for (var en : papeles.entrySet()) {
            int id = en.getKey();
            Papel papel = en.getValue();
            double jornadas = ritmos.containsKey(id) ? ritmos.get(id).jornadas() : 0;
            Double n = propio.get(id);
            if (n == null || !papel.cuentaEnEquipo()) {
                out.add(new Nivel(id, papel, mediana, jornadas, true, null, null, null, null, null, null, null));
                continue;
            }
            Rachas.Tramo r = racha.get(id);
            Double obj = null;
            if (r != null) {
                double o = r.media();
                if (media != null && media > r.media()) o += p.pesoMedia() / 100 * (media - r.media());
                if (ref != null && ref > r.media()) o += p.pesoMejor() / 100 * (ref - r.media());
                obj = o;
            }
            out.add(new Nivel(id, papel, n, jornadas, false, media, rMejor, obj, r, semana.get(id), ref, idMejor));
        }
        out.sort(Comparator.comparingInt(Nivel::idTec));
        return out;
    }
```

Actualizar el Javadoc de la clase: «Nivel = puntos en horario laboral / jornadas de 8 h en horario laboral, en el año anterior
al día 1 del mes».

- [ ] **Step 4: Ver que pasan** (la compilación del resto del servidor falla hasta la Task 5: solo esta clase de pruebas)

Run: `cd S && mvn -q test -Dtest=NivelesTest -Dsurefire.failIfNoSpecifiedTests=false`
Expected: si el proyecto no compila por `RendimientoService`/`RendimientoDAO` (usan `calcular` con 3 argumentos y
`Nivel` con 8 campos), hacer en este mismo paso el arreglo mínimo para compilar: en `RendimientoService` pasar
`Map.of()` como `dias` en las dos llamadas a `calcular` (la Task 5 lo hace bien) y en los usos de `Niveles.desde` de
`calibrar` (línea ~174) e `igualarGlass` (~239) cambiar a `Niveles.desdeTabla`, y en `recalcularEstimacion` (~295)
`Niveles.MESES` por `Niveles.MESES_TABLA`. Después: PASS.

- [ ] **Step 5: Comprobar que calibración, igualación y estimación siguen en 6 meses**

Run: `cd S && mvn -q test -Dtest='NivelesTest,RendimientoServiceTest,CalibracionDiasTest,IgualacionGlassTest'`
Expected: PASS salvo las de `RendimientoServiceTest` que comprueban objetivos con la regla vieja (se arreglan en la Task 5;
anotar cuáles fallan en el informe).

- [ ] **Step 6: Commit**

```bash
cd S && git add -A src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor/rendimiento/NivelesTest.java
git commit -m "feat(rendimiento): nivel a un ano y objetivo por racha, media de rachas y referencia del mejor; la tabla sigue con 6 meses"
```

---

### Task 3: Migración aditiva, vuelta atrás y `crear_bd.sql`

**Files:**
- Create: `S/sql/migracion-objetivo-racha.sql`, `S/sql/vuelta-atras-objetivo-racha.sql`
- Modify: `S/sql/crear_bd.sql` (tabla `Objetivo_mes`, ~línea 875)
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/MigracionObjetivoRachaTest.java`

**Interfaces:**
- Produces: columnas de `Objetivo_mes`: `RACHA DECIMAL(5,2)`, `RACHA_DESDE DATE`, `RACHA_HASTA DATE`, `RACHA_DIAS SMALLINT`,
  `SEMANA DECIMAL(5,2)`, `SEMANA_DESDE DATE`, `SEMANA_DIAS TINYINT`, `REFERENCIA DECIMAL(5,2)`, `ID_TEC_MEJOR INT`,
  `REGLA VARCHAR(10)` (todas `NULL`). `OBJ_PESO_MEJOR` de 20 a 25 si sigue en 20.

- [ ] **Step 1: Prueba del texto (como `MigracionCalibracionDiasTest`, reutiliza `leer`, `sentencias`, `seccion`, `ESCRIBE` e `indice` de `MigracionCargaPuntosTest`)**

```java
package com.reparaciones.servidor.rendimiento;

import org.junit.jupiter.api.Test;

import java.util.List;

import static com.reparaciones.servidor.rendimiento.MigracionCargaPuntosTest.*;
import static org.junit.jupiter.api.Assertions.*;

/** sql/migracion-objetivo-racha.sql y su vuelta atrás (spec 2026-12-23-objetivo-por-racha §5 y §6). */
class MigracionObjetivoRachaTest {

    static final String MIG = "migracion-objetivo-racha.sql", VUELTA = "vuelta-atras-objetivo-racha.sql";
    static final List<String> COLUMNAS = List.of("RACHA", "RACHA_DESDE", "RACHA_HASTA", "RACHA_DIAS", "SEMANA", "SEMANA_DESDE",
            "SEMANA_DIAS", "REFERENCIA", "ID_TEC_MEJOR", "REGLA");

    @Test void lasVistasPreviasYLasComprobacionesNoEscriben() throws Exception {
        for (String f : List.of(MIG, VUELTA))
            for (String marca : List.of("-- 1) Vista previa", "-- 3) Comprobación"))
                for (String s : sentencias(seccion(leer(f), marca)))
                    if (!s.startsWith("USE ") && !s.startsWith("SET SESSION")) assertFalse(ESCRIBE.matcher(s).find(), f + ": " + s);
    }

    @Test void esAditivaYSePuedeRelanzar() throws Exception {
        List<String> s = sentencias(seccion(leer(MIG), "-- 2) Migración"));
        String alter = s.get(indice(s, "ALTER TABLE Objetivo_mes"));
        for (String c : COLUMNAS) assertTrue(alter.contains("ADD COLUMN IF NOT EXISTS " + c + " "), c);
        assertFalse(alter.contains("NOT NULL"), alter);
        for (String x : s) assertFalse(x.startsWith("DELETE") || x.startsWith("DROP") || x.startsWith("TRUNCATE"), x);
    }

    @Test void elPesoDeLaReferenciaPasaA25SoloSiSigueEn20() throws Exception {
        List<String> s = sentencias(seccion(leer(MIG), "-- 2) Migración"));
        String upd = s.get(indice(s, "UPDATE Parametro"));
        assertTrue(upd.contains("VALOR = 25") && upd.contains("CLAVE = 'OBJ_PESO_MEJOR'") && upd.contains("VALOR = 20"), upd);
    }

    @Test void laVueltaAtrasDevuelveElPesoYBorraElMesParaQueLaVersionAnteriorLoRehaga() throws Exception {
        List<String> s = sentencias(seccion(leer(VUELTA), "-- 2) Vuelta atrás"));
        assertTrue(s.get(indice(s, "UPDATE Parametro")).contains("VALOR = 20"));
        assertTrue(s.get(indice(s, "DELETE FROM Objetivo_mes")).contains("MES = DATE_FORMAT(CURDATE(), '%Y-%m')"));
    }

    @Test void crearBdTieneLasColumnasNuevas() throws Exception {
        String crear = leer("crear_bd.sql");
        String tabla = crear.substring(crear.indexOf("CREATE TABLE Objetivo_mes"));
        tabla = tabla.substring(0, tabla.indexOf(");"));
        for (String c : COLUMNAS) assertTrue(tabla.contains(c + " "), c);
    }
}
```

Si `leer` de `MigracionCargaPuntosTest` no lee ficheros de `sql/` por nombre, mirar cómo lo hace y usar lo mismo.

- [ ] **Step 2: Ver que fallan**

Run: `cd S && mvn -q test -Dtest=MigracionObjetivoRachaTest`
Expected: FAIL (no existe el fichero).

- [ ] **Step 3: Escribir la migración**

`S/sql/migracion-objetivo-racha.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-objetivo-racha.sql — objetivo del mes por racha y mejor semana, a un año (spec
-- 2026-12-23-objetivo-por-racha-design §5 y §6) sobre una base que YA TIENE LA 1.18.2.
-- Aditiva: diez columnas nuevas en Objetivo_mes y el peso de la referencia de 20 a 25. Se puede relanzar.
-- Antes de arrancar el servidor nuevo: él rehace el mes en curso con la regla nueva en su primera tarea de cada hora
-- (ve que las filas del mes no tienen REGLA = 'RACHA').
-- 1) Vista previa: COPIAR SU SALIDA AL GUION. 2) Migración. 3) Comprobación.
-- Vuelta atrás: sql/vuelta-atras-objetivo-racha.sql.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
SET SESSION lock_wait_timeout = 10;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE LIKE 'OBJ\_%' ORDER BY CLAVE;   -- OBJ_PESO_MEJOR 20 o sin fila
SELECT COUNT(*) AS columnas_ya FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Objetivo_mes' AND COLUMN_NAME IN ('RACHA','REGLA');   -- 0 la primera vez
SELECT MES, PAPEL, COUNT(*) AS tecnicos, MIN(NIVEL) AS nivel_min, MAX(NIVEL) AS nivel_max, MIN(OBJETIVO) AS obj_min,
       MAX(OBJETIVO) AS obj_max, MAX(CALCULADO_AT) AS calculado
  FROM Objetivo_mes WHERE MES = DATE_FORMAT(CURDATE(), '%Y-%m') GROUP BY MES, PAPEL;   -- lo de antes, para el guion

-- 2) Migración ────────────────────────────────────────────────────────────────
ALTER TABLE Objetivo_mes ADD COLUMN IF NOT EXISTS RACHA DECIMAL(5,2) NULL AFTER OBJETIVO,
                         ADD COLUMN IF NOT EXISTS RACHA_DESDE DATE NULL AFTER RACHA,
                         ADD COLUMN IF NOT EXISTS RACHA_HASTA DATE NULL AFTER RACHA_DESDE,
                         ADD COLUMN IF NOT EXISTS RACHA_DIAS SMALLINT NULL AFTER RACHA_HASTA,
                         ADD COLUMN IF NOT EXISTS SEMANA DECIMAL(5,2) NULL AFTER RACHA_DIAS,
                         ADD COLUMN IF NOT EXISTS SEMANA_DESDE DATE NULL AFTER SEMANA,
                         ADD COLUMN IF NOT EXISTS SEMANA_DIAS TINYINT NULL AFTER SEMANA_DESDE,
                         ADD COLUMN IF NOT EXISTS REFERENCIA DECIMAL(5,2) NULL AFTER SEMANA_DIAS,
                         ADD COLUMN IF NOT EXISTS ID_TEC_MEJOR INT NULL AFTER REFERENCIA,
                         ADD COLUMN IF NOT EXISTS REGLA VARCHAR(10) NULL AFTER ID_TEC_MEJOR;

-- El peso de la referencia del mejor arranca en 25 (spec §6); si alguien lo cambió, se queda el suyo.
UPDATE Parametro SET VALOR = 25 WHERE CLAVE = 'OBJ_PESO_MEJOR' AND VALOR = 20;

-- 3) Comprobación (solo lee) ─────────────────────────────────────────────────
SELECT COLUMN_NAME, COLUMN_TYPE, IS_NULLABLE FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Objetivo_mes' ORDER BY ORDINAL_POSITION;
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE LIKE 'OBJ\_%' ORDER BY CLAVE;   -- OBJ_PESO_MEJOR 25 (o sin fila: el servidor usa 25)
```

`S/sql/vuelta-atras-objetivo-racha.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- vuelta-atras-objetivo-racha.sql — deshace sql/migracion-objetivo-racha.sql. Con el servidor ANTERIOR (1.18.2) ya
-- desplegado o a punto de arrancar. Las columnas nuevas se quedan (la 1.18.2 no las lee). El mes en curso se borra para
-- que la 1.18.2 lo rehaga con su regla en su primera tarea de cada hora.
-- 1) Vista previa. 2) Vuelta atrás. 3) Comprobación.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
SET SESSION lock_wait_timeout = 10;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE LIKE 'OBJ\_%' ORDER BY CLAVE;
SELECT MES, COUNT(*) AS filas, SUM(REGLA = 'RACHA') AS con_racha FROM Objetivo_mes
 WHERE MES = DATE_FORMAT(CURDATE(), '%Y-%m') GROUP BY MES;

-- 2) Vuelta atrás ─────────────────────────────────────────────────────────────
UPDATE Parametro SET VALOR = 20 WHERE CLAVE = 'OBJ_PESO_MEJOR' AND VALOR = 25;
DELETE FROM Objetivo_mes WHERE MES = DATE_FORMAT(CURDATE(), '%Y-%m');

-- 3) Comprobación (solo lee) ─────────────────────────────────────────────────
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE LIKE 'OBJ\_%' ORDER BY CLAVE;
SELECT COUNT(*) AS filas_del_mes FROM Objetivo_mes WHERE MES = DATE_FORMAT(CURDATE(), '%Y-%m');   -- 0
```

En `crear_bd.sql`, en `CREATE TABLE Objetivo_mes`, después de `OBJETIVO` y antes de `CALCULADO_AT`, las mismas diez
columnas (sin `IF NOT EXISTS`), y el comentario de encima pasa a «PUNTOS y JORNADAS son los del último año (en horario
laboral); RACHA y SEMANA, sus mejores tramos (spec 2026-12-23-objetivo-por-racha)».

- [ ] **Step 4: Ver que pasan**

Run: `cd S && mvn -q test -Dtest='MigracionObjetivoRachaTest,MigracionCalibracionDiasTest,MigracionCargaPuntosTest'`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
cd S && git add sql/migracion-objetivo-racha.sql sql/vuelta-atras-objetivo-racha.sql sql/crear_bd.sql src/test/java/com/reparaciones/servidor/rendimiento/MigracionObjetivoRachaTest.java
git commit -m "feat(rendimiento): migracion aditiva del objetivo por racha (columnas de Objetivo_mes, peso de la referencia a 25) y su vuelta atras"
```

---

### Task 4: `RendimientoDAO` — guardar y leer las columnas nuevas

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/RendimientoDAO.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTest.java`

**Interfaces:**
- Consumes: `Niveles.Nivel` (Task 2).
- Produces:
  - `record NivelGuardado(int idTec, String papel, double puntos, double jornadas, double nivel, boolean usaMediana, Double mediaGrupo, Double mejorGrupo, Double objetivo, Double racha, LocalDate rachaDesde, LocalDate rachaHasta, Integer rachaDias, Double semana, LocalDate semanaDesde, Integer semanaDias, Double referencia, Integer idMejor)`
  - `boolean hayNivelesConRacha(YearMonth mes)`
  - `guardarNiveles(YearMonth, List<Niveles.Nivel>, Map<Integer, Niveles.Ritmo>)`: misma firma; escribe las columnas nuevas y `REGLA = 'RACHA'`.

- [ ] **Step 1: Pruebas**

En `RendimientoDAOTest`, `guardarNivelesSustituyeLosDelMes` pasa a comprobar el `INSERT` con las columnas nuevas, y se
añaden:

```java
    @Test void guardarNivelesEscribeRachaSemanaReferenciaYLaRegla() {
        var racha = new Rachas.Tramo(18.5, LocalDate.of(2026, 10, 5), LocalDate.of(2026, 10, 30), 20);
        var semana = new Rachas.Tramo(21.0, LocalDate.of(2026, 10, 19), LocalDate.of(2026, 10, 23), 5);
        var n = new Niveles.Nivel(4, Papel.TALLER, 16.2, 140, false, 17.0, 19.0, 18.9, racha, semana, 20.5, 7);
        dao.guardarNiveles(YearMonth.of(2026, 12), List.of(n), Map.of(4, new Niveles.Ritmo(2268, 140, 0, 0)));
        verify(jdbc).update(argThat((String q) -> q.contains("INSERT INTO Objetivo_mes") && q.contains("RACHA_DESDE")
                        && q.contains("ID_TEC_MEJOR") && q.contains("REGLA")),
                eq("2026-12"), eq(4), eq("TALLER"), eq(2268.0), eq(140.0), eq(16.2), eq(false), eq(17.0), eq(19.0), eq(18.9),
                eq(18.5), eq(java.sql.Date.valueOf("2026-10-05")), eq(java.sql.Date.valueOf("2026-10-30")), eq(20),
                eq(21.0), eq(java.sql.Date.valueOf("2026-10-19")), eq(5), eq(20.5), eq(7), eq("RACHA"));
    }

    @Test void hayNivelesConRachaMiraLaRegla() {
        when(jdbc.queryForObject(contains("REGLA = 'RACHA'"), eq(Integer.class), eq("2026-12"))).thenReturn(3);
        assertTrue(dao.hayNivelesConRacha(YearMonth.of(2026, 12)));
    }
```

(Importar `com.reparaciones.servidor.estadisticas.Papel`, `java.time.LocalDate`, `java.time.YearMonth`, `java.util.*` si faltan.)

- [ ] **Step 2: Ver que fallan**

Run: `cd S && mvn -q test -Dtest=RendimientoDAOTest`
Expected: FAIL (compilación o `INSERT` sin columnas nuevas).

- [ ] **Step 3: Cambiar el DAO**

```java
    public record NivelGuardado(int idTec, String papel, double puntos, double jornadas, double nivel, boolean usaMediana,
                                Double mediaGrupo, Double mejorGrupo, Double objetivo,
                                Double racha, LocalDate rachaDesde, LocalDate rachaHasta, Integer rachaDias,
                                Double semana, LocalDate semanaDesde, Integer semanaDias, Double referencia, Integer idMejor) {}

    /** Las filas del mes ya salieron de la regla por racha (spec 2026-12-23-objetivo-por-racha §5). */
    public boolean hayNivelesConRacha(YearMonth mes) {
        Integer n = jdbc.queryForObject("SELECT COUNT(*) FROM Objetivo_mes WHERE MES = ? AND REGLA = 'RACHA'", Integer.class,
                mes.toString());
        return n != null && n > 0;
    }

    private static java.sql.Date fecha(LocalDate d) { return d == null ? null : java.sql.Date.valueOf(d); }

    private static LocalDate fecha(java.sql.ResultSet rs, String col) throws java.sql.SQLException {
        java.sql.Date d = rs.getDate(col);
        return d == null ? null : d.toLocalDate();
    }

    private static Integer entero(java.sql.ResultSet rs, String col) throws java.sql.SQLException {
        Object o = rs.getObject(col);
        return o == null ? null : rs.getInt(col);
    }

    @Transactional
    public void guardarNiveles(YearMonth mes, List<Niveles.Nivel> niveles, Map<Integer, Niveles.Ritmo> ritmos) {
        jdbc.update("DELETE FROM Objetivo_mes WHERE MES = ?", mes.toString());
        for (Niveles.Nivel n : niveles) {
            Niveles.Ritmo r = ritmos.getOrDefault(n.idTec(), new Niveles.Ritmo(0, 0, 0, 0));
            Rachas.Tramo ra = n.racha(), se = n.semana();
            jdbc.update("INSERT INTO Objetivo_mes (MES, ID_TEC, PAPEL, PUNTOS, JORNADAS, NIVEL, USA_MEDIANA, MEDIA_GRUPO,"
                            + " MEJOR_GRUPO, OBJETIVO, RACHA, RACHA_DESDE, RACHA_HASTA, RACHA_DIAS, SEMANA, SEMANA_DESDE,"
                            + " SEMANA_DIAS, REFERENCIA, ID_TEC_MEJOR, REGLA, CALCULADO_AT)"
                            + " VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,NOW())",
                    mes.toString(), n.idTec(), n.papel().name(), r.puntos(), r.jornadas(), n.nivel(), n.usaMediana(),
                    n.mediaGrupo(), n.mejorGrupo(), n.objetivo(),
                    ra == null ? null : ra.media(), ra == null ? null : fecha(ra.desde()), ra == null ? null : fecha(ra.hasta()),
                    ra == null ? null : ra.dias(),
                    se == null ? null : se.media(), se == null ? null : fecha(se.desde()), se == null ? null : se.dias(),
                    n.referencia(), n.idMejor(), "RACHA");
        }
    }

    public Map<Integer, NivelGuardado> niveles(YearMonth mes) {
        Map<Integer, NivelGuardado> out = new LinkedHashMap<>();
        jdbc.query("SELECT ID_TEC, PAPEL, PUNTOS, JORNADAS, NIVEL, USA_MEDIANA, MEDIA_GRUPO, MEJOR_GRUPO, OBJETIVO, RACHA,"
                        + " RACHA_DESDE, RACHA_HASTA, RACHA_DIAS, SEMANA, SEMANA_DESDE, SEMANA_DIAS, REFERENCIA, ID_TEC_MEJOR"
                        + " FROM Objetivo_mes WHERE MES = ?",
                (RowCallbackHandler) rs -> out.put(rs.getInt("ID_TEC"), new NivelGuardado(rs.getInt("ID_TEC"),
                        rs.getString("PAPEL"), rs.getDouble("PUNTOS"), rs.getDouble("JORNADAS"), rs.getDouble("NIVEL"),
                        rs.getBoolean("USA_MEDIANA"), dbl(rs, "MEDIA_GRUPO"), dbl(rs, "MEJOR_GRUPO"), dbl(rs, "OBJETIVO"),
                        dbl(rs, "RACHA"), fecha(rs, "RACHA_DESDE"), fecha(rs, "RACHA_HASTA"), entero(rs, "RACHA_DIAS"),
                        dbl(rs, "SEMANA"), fecha(rs, "SEMANA_DESDE"), entero(rs, "SEMANA_DIAS"), dbl(rs, "REFERENCIA"),
                        entero(rs, "ID_TEC_MEJOR"))),
                mes.toString());
        return out;
    }
```

Los demás usos de `NivelGuardado` (constructores en pruebas y en `RendimientoService`) se completan con `null` en los
campos nuevos donde haga falta para compilar; la Task 5 los usa de verdad.

- [ ] **Step 4: Ver que pasan**

Run: `cd S && mvn -q test -Dtest=RendimientoDAOTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
cd S && git add -A src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor/rendimiento
git commit -m "feat(rendimiento): Objetivo_mes guarda racha, mejor semana, referencia, el mejor y la regla"
```

---

### Task 5: `RendimientoService` — rehacer con la regla nueva, vista previa, validación y vistas

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/RendimientoService.java`
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/VistaTecnicos.java`
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/VistasRendimiento.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java`, `RendimientoCambiosTest.java`, `RendimientoControllerTest.java`, `OpenApiContractTest.java` (si comprueba esquemas)

**Interfaces:**
- Consumes: `Rachas.dias`, `Niveles.calcular(ritmos, dias, papeles, p)`, `Niveles.desde/desdeTabla`, `RendimientoDAO.hayNivelesConRacha`, `NivelGuardado` (Tasks 1-4).
- Produces (API):
  - `VistaTecnicos(LocalDate hasta, Taller taller, Produccion produccion, Double media, Double mejor, Double semanaMejor, Double referencia, Integer idMejor, List<FilaTecnico> filas, Equipo equipo, List<FilaApoyo> apoyo)`: `media` = media de rachas, `mejor` = racha del mejor.
  - `FilaTecnico(…, List<PorCategoria> mesPorCategoria, Double racha, LocalDate rachaDesde, LocalDate rachaHasta, Integer rachaDias, Double semana, LocalDate semanaDesde, Integer semanaDias)` (campos nuevos al final, todos `@Schema(nullable = true)`).
  - `Equipo(Double nivel, Double racha, Double objetivo, …)`: `racha` nuevo después de `nivel`.
  - `PorCategoria(String categoria, double puntos, int unidades)`.
  - `PreviaObjetivo(int idTec, String nombre, String papel, double nivel, boolean usaMediana, Double racha, Double semana, Double objetivoActual, Double objetivoNuevo)`.

- [ ] **Step 1: Pruebas del servicio**

En `RendimientoServiceTest` (mismo montaje; `HOY` = 16/12/2026):

```java
    @Test void conNivelesDeLaReglaViejaLosRehaceConLaNueva() {
        when(dao.hayNiveles(DIC)).thenReturn(true);
        when(dao.hayNivelesConRacha(DIC)).thenReturn(false);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        s.tareaHoraria();
        verify(dao).guardarNiveles(eq(DIC), anyList(), anyMap());
        verify(estadisticas).invalidar();                      // Estadísticas lee el objetivo guardado
    }

    @Test void conNivelesDeLaReglaNuevaNoLosRehace() {
        when(dao.hayNiveles(DIC)).thenReturn(true);
        when(dao.hayNivelesConRacha(DIC)).thenReturn(true);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        s.tareaHoraria();
        verify(dao, never()).guardarNiveles(any(), any(), any());
    }

    @Test void losPesosJuntosTienenQueSumarMenosDeCien() {
        var e = assertThrows(ResponseStatusException.class,
                () -> s.cambiarObjetivos(new VistasRendimiento.Objetivos(40, 60, 60, 20), 1));
        assertEquals("Los dos pesos juntos tienen que sumar menos de 100.", e.getReason());
        var r = assertThrows(ResponseStatusException.class,
                () -> s.previaObjetivos(new VistasRendimiento.Objetivos(10, 25, 60, 4)));
        assertEquals("Las jornadas de la racha van de 5 a 120.", r.getReason());
    }

    @Test void laVistaPreviaConOtraRachaUsaLaSerieDelUltimoRehacerSinVolverALeer() {
        when(dao.hayNiveles(DIC)).thenReturn(false);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        s.tareaHoraria();                                     // rehace: guarda la serie en memoria
        clearInvocations(dao);
        when(dao.niveles(DIC)).thenReturn(Map.of());
        s.previaObjetivos(new VistasRendimiento.Objetivos(10, 25, 60, 15));
        verify(dao, never()).filas(any(), any());
    }

    @Test void elNivelLeeUnAnoYLaCalibracionSeisMeses() {
        // 16/12/2027: el año empieza el 01/12/2026 y la tabla el 01/06/2027 (con 3 días antes por la unión de días)
        Clock otro = Clock.fixed(LocalDate.of(2027, 12, 16).atTime(10, 0).atZone(Jornada.MADRID).toInstant(), Jornada.MADRID);
        s = new RendimientoService(dao, puntosDao, horarioDao, calendario, tecnicoDao, logDao, ausenciaDao, estadisticas, otro);
        when(dao.hayNiveles(any())).thenReturn(false);
        when(dao.calibracionIntentada(any())).thenReturn(false);
        when(dao.estimacionCalculadaEl()).thenReturn(LocalDate.of(2027, 12, 16));
        s.tareaHoraria();
        verify(dao).filas(LocalDate.of(2026, 11, 28), LocalDate.of(2027, 11, 30));
        verify(dao, atLeastOnce()).filas(LocalDate.of(2027, 5, 29), LocalDate.of(2027, 11, 30));
    }
```

(Si el día de antes por la unión de días no es 3, usar el que salga de `Valores.v7().unionDias()`; la prueba de hoy
`sinNivelesDelMesLosCalculaSinCalibrar` usa 3.)

En `RendimientoCambiosTest`, el texto del Log de `cambiarObjetivos` pasa a «peso referencia» y «jornadas de la racha»
(buscar la prueba que comprueba «peso mejor» y «jornadas para tener objetivo» y cambiar los textos esperados).

Prueba de las unidades (en `RendimientoServiceTest`, junto a las de `porCategoria` si las hay):

```java
    @Test void porCategoriaCuentaLasUnidadesQueDieronPuntos() {
        LocalDate d = LocalDate.of(2026, 12, 9);
        var ev = List.of(
                new com.reparaciones.servidor.estadisticas.Evento(1, A, d.atTime(10, 0), com.reparaciones.servidor.estadisticas.Tarea.CHASIS, null, "chasis13", 'R', null, null, null, false, 3.19),
                new com.reparaciones.servidor.estadisticas.Evento(1, A, d.atTime(10, 5), com.reparaciones.servidor.estadisticas.Tarea.BATERIA, null, "bati13", 'R', null, null, null, false, 0.25),
                new com.reparaciones.servidor.estadisticas.Evento(1, A, d.atTime(10, 6), com.reparaciones.servidor.estadisticas.Tarea.TAPA, null, "tapa13", 'R', null, null, null, false, 0.0));
        var l = RendimientoService.porCategoria(ev, 1, d, d, DiasAusente.NINGUNO);
        assertEquals(2, l.size());                                            // la tapa con chasis vale 0: no sale
        assertEquals(1, l.get(0).unidades());
        assertEquals(1, l.stream().filter(c -> c.puntos() == 0.25).findFirst().orElseThrow().unidades());
    }
```

(Si `Tarea.TAPA` tiene otro nombre en el enum, usar el de la tapa trasera.)

- [ ] **Step 2: Ver que fallan**

Run: `cd S && mvn -q test -Dtest='RendimientoServiceTest,RendimientoCambiosTest'`
Expected: FAIL.

- [ ] **Step 3: Cambiar el servicio**

1. **Medidas del año y serie en memoria.** Nuevo record y campo:

```java
    /** Lo medido en el año de un mes: ritmo de cada técnico (nivel) y sus días con jornada (racha y semana). */
    record Medidas(Map<Integer, Niveles.Ritmo> ritmos, Map<Integer, List<Rachas.Dia>> dias) {}

    /** La serie de días del último rehacer, para la vista previa (spec §5); se pierde al reiniciar y se rehace. */
    private volatile Map.Entry<YearMonth, Map<Integer, List<Rachas.Dia>>> serie;

    Medidas medidas(YearMonth mes) {
        LocalDate desde = Niveles.desde(mes), hasta = Niveles.hasta(mes);
        if (hasta.isBefore(desde)) return new Medidas(Map.of(), Map.of());
        Valores v = valores();
        Jornadas.Horarios h = horarios();
        Set<LocalDate> fest = calendario.festivos();
        List<Evento> ev = datos(desde.minusDays(v.unionDias()), hasta, v, h, fest).eventos();
        DiasAusente aus = ausencias(desde, hasta);
        return new Medidas(Niveles.ritmo(ev, h, fest, desde, hasta, aus), Rachas.dias(ev, h, desde, hasta, aus));
    }
```

`rehacerMes` usa `medidas(mes)`, llama a `Niveles.calcular(m.ritmos(), m.dias(), papeles(), dao.parametros())`, guarda
`serie = Map.entry(mes, m.dias())` y, después de `dao.guardarNiveles(...)` e `invalidar()`, llama a
`estadisticas.invalidar()`.

2. **`tareaHoraria`:** la condición de rehacer pasa a
   `if (!hayNiveles || cambioTabla || pendiente || !dao.hayNivelesConRacha(mes))`. Si `hayNivelesConRacha` lanza, se
   trata como `false` (se rehace) y se anota en el log como los demás fallos.

3. **`calibrar` e `igualarGlass`:** `Niveles.desdeTabla(mes)` en lugar de `Niveles.desde(mes)`; `recalcularEstimacion`:
   `Niveles.MESES_TABLA` en lugar de `Niveles.MESES`. Actualizar sus Javadoc («ventana de 6 meses de la tabla»).

4. **Validación** (sustituye a `validar`):

```java
    private static Niveles.Parametros validar(VistasRendimiento.Objetivos o) {
        if (o.pesoMedia() < 0 || o.pesoMedia() > 100 || o.pesoMejor() < 0 || o.pesoMejor() > 100)
            throw regla("Los pesos van de 0 a 100.");
        if (Math.round(o.pesoMedia()) + Math.round(o.pesoMejor()) >= 100)
            throw regla("Los dos pesos juntos tienen que sumar menos de 100.");
        if (o.minObjetivo() < 5 || o.minObjetivo() > 120) throw regla("Las jornadas de la racha van de 5 a 120.");
        if (o.minEquipo() < 1 || o.minEquipo() > 250)
            throw regla("Las jornadas mínimas para contar en el equipo van de 1 a 250.");
        return new Niveles.Parametros(Math.round(o.pesoMedia()), Math.round(o.pesoMejor()), Math.round(o.minEquipo()),
                Math.round(o.minObjetivo()));
    }
```

   En `cambiarObjetivos`, los nombres del Log: `{"peso media", "peso referencia", "mínimo equipo", "jornadas de la racha"}`.

5. **`previaObjetivos`:**

```java
    public List<VistasRendimiento.PreviaObjetivo> previaObjetivos(VistasRendimiento.Objetivos o) {
        Niveles.Parametros p = validar(o);
        YearMonth mes = YearMonth.from(hoy());
        List<Tecnico> activos = tecnicoDao.getAllActivos();
        Set<Integer> idsActivos = activos.stream().map(Tecnico::getIdTec).collect(Collectors.toSet());
        Map<Integer, RendimientoDAO.NivelGuardado> niv = new LinkedHashMap<>(dao.niveles(mes));
        niv.keySet().retainAll(idsActivos);
        var s = serie;
        Map<Integer, List<Rachas.Dia>> dias = s != null && s.getKey().equals(mes) ? s.getValue() : medidas(mes).dias();
        Map<Integer, Niveles.Ritmo> ritmos = new HashMap<>();
        Map<Integer, Papel> papeles = new LinkedHashMap<>();
        niv.forEach((id, n) -> {
            ritmos.put(id, new Niveles.Ritmo(n.puntos(), n.jornadas(), 0, 0));
            papeles.put(id, Papel.de(n.papel()));
        });
        Map<Integer, Niveles.Nivel> nuevos = new HashMap<>();
        for (Niveles.Nivel n : Niveles.calcular(ritmos, dias, papeles, p)) nuevos.put(n.idTec(), n);
        List<VistasRendimiento.PreviaObjetivo> out = new ArrayList<>();
        for (Tecnico t : activos) {
            RendimientoDAO.NivelGuardado n = niv.get(t.getIdTec());
            if (n == null) continue;
            Niveles.Nivel x = nuevos.get(t.getIdTec());
            out.add(new VistasRendimiento.PreviaObjetivo(t.getIdTec(), t.getNombre(), n.papel(), x.nivel(), x.usaMediana(),
                    x.racha() == null ? null : x.racha().media(), x.semana() == null ? null : x.semana().media(),
                    n.objetivo(), x.objetivo()));
        }
        return out;
    }
```

6. **Vistas.** `VistasRendimiento.PreviaObjetivo` con `racha` y `semana` (nullable) antes de `objetivoActual`.
   `VistaTecnicos`: los records de «Interfaces» de arriba. En `vistaTecnicos()`:
   - `media`, `mejor`, `referencia`, `idMejor` salen de la fila guardada del mes de cualquiera del equipo (son iguales en
     todas): `niv.values().stream().filter(n -> n.mediaGrupo() != null).findFirst()`; `semanaMejor` = `semana` de la fila
     guardada de `idMejor`.
   - Cada `FilaTecnico` añade al final `n.racha(), n.rachaDesde(), n.rachaHasta(), n.rachaDias(), n.semana(),
     n.semanaDesde(), n.semanaDias()` (o `null` sin fila).
   - `Equipo` añade `racha` = media de las rachas de `cuentanEnEquipo(filas, p.minEquipo())`.
   - `porCategoria` cuenta también unidades:

```java
    /** Puntos en horario de un técnico por categoría, con cuántas tareas dieron puntos; sin los días que no viene (spec §17),
     *  como «Este mes». Una tarea que vale 0 (la tapa con un chasis) no suma ni cuenta (spec 2026-12-23 §8). */
    static List<VistaTecnicos.PorCategoria> porCategoria(List<Evento> ev, int idTec, LocalDate desde, LocalDate hasta,
                                                         DiasAusente aus) {
        Map<String, double[]> suma = new HashMap<>();
        for (Evento e : ev)
            if (e.idTec() == idTec && !e.extra() && e.puntos() > 0 && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta)
                    && !aus.en(idTec, e.dia())) {
                double[] a = suma.computeIfAbsent(e.tarea().categoria(), k -> new double[2]);
                a[0] += e.puntos();
                a[1]++;
            }
        return suma.entrySet().stream().sorted(Comparator.comparingDouble((Map.Entry<String, double[]> x) -> x.getValue()[0]).reversed())
                .map(x -> new VistaTecnicos.PorCategoria(x.getKey(), Math.round(x.getValue()[0] * 100) / 100.0,
                        (int) x.getValue()[1])).toList();
    }
```

   Actualizar los Javadoc de `VistaTecnicos` y `RendimientoService.rehacerMes` (un año; racha y referencia).

7. **El resto de usos de `Niveles.Nivel`/`NivelGuardado`** (por ejemplo `cargaDeHoy`, que solo usa `nivel()` y
   `objetivo()`) no cambia de lógica.

- [ ] **Step 4: Ver que pasan (y el contrato de la API)**

Run: `cd S && mvn -q test -Dtest='RendimientoServiceTest,RendimientoCambiosTest,RendimientoControllerTest,RendimientoDAOTest,NivelesTest,RachasTest,CargaPuntosTest,OpenApiContractTest'`
Expected: PASS. `target/openapi.json` tiene `VistaTecnicosFilaTecnico` con `racha`, `semana`… y `PorCategoria` con
`unidades`: `grep -o '"unidades"' target/openapi.json | head -1`.

- [ ] **Step 5: Commit**

```bash
cd S && git add -A src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor
git commit -m "feat(rendimiento): el mes se rehace con la regla por racha; vista previa con la serie en memoria, pesos que suman menos de 100 y unidades por tipo"
```

---

### Task 6: Estadísticas usa el objetivo guardado (uno solo en el ERP)

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/estadisticas/Foto.java`, `Referencias.java`, `Vistas.java`, `EstadisticasService.java`, `EstadisticasDAO.java`
- Test: `S/src/test/java/com/reparaciones/servidor/estadisticas/ReferenciasTest.java`, `Fabrica.java` (si construye `Foto`), `EstadisticasServiceTest.java` (si existe)

**Interfaces:**
- Consumes: columnas `NIVEL`, `RACHA`, `OBJETIVO`, `PAPEL` de `Objetivo_mes` (Task 3).
- Produces:
  - `record Referencias.Objetivo(double nivel, double racha, double objetivo)`.
  - `Foto` con un componente nuevo al final: `Map<Integer, Referencias.Objetivo> objetivos`; `Foto.construir(…, Valores v)` (6 argumentos, igual que hoy: objetivos vacíos) y `Foto.construir(…, Valores v, Map<Integer, Referencias.Objetivo> objetivos)`.
  - `EstadisticasDAO.objetivos(YearMonth mes)`: `Map<Integer, Referencias.Objetivo>`.
  - `Vistas.ObjetivoVista(double nivel, double racha, double objetivo)` (sin `resto` ni `mantener`).

- [ ] **Step 1: Pruebas**

`ReferenciasTest`: se borran `elObjetivoEsLaMitadDelCaminoHastaElRestoDeSuGrupo`, `elRestoEsElRestoDelTallerConLosDeGlassDentro`,
`elRestoEsLoQueDanLosIndicadoresDelRestoDelTaller`, `sinVeinteJornadasNoHayObjetivo` y `colorFrenteAlObjetivo`, y se
añaden (con `dosRitmos()`, `A`, `B`, `P` y `AHORA` del mismo fichero; A hace 8 baterías al día y B 16):

```java
    /** dosRitmos con objetivos guardados: A (id 1) nivel 15, objetivo 17,8; B (id 2) nivel 10, objetivo 11; el apoyo
     *  (id 3) con una fila que no debe usarse. */
    static Foto conObjetivos() {
        return dosRitmos().conObjetivos(java.util.Map.of(1, new Referencias.Objetivo(15.0, 16.0, 17.8),
                2, new Referencias.Objetivo(10.0, 10.5, 11.0), 3, new Referencias.Objetivo(5.0, 5.0, 6.0)));
    }

    @Test void elObjetivoEsElGuardadoDelMesYSoloDelEquipo() {
        Foto f = conObjetivos();
        assertEquals(new Referencias.Objetivo(15.0, 16.0, 17.8), Referencias.objetivo(f, 1).orElseThrow());
        assertTrue(Referencias.objetivo(f, 3).isEmpty());             // el apoyo no tiene objetivo de ritmo
        assertTrue(Referencias.objetivo(dosRitmos(), 1).isEmpty());   // sin fila guardada: sin objetivo
    }

    @Test void colorFrenteAlObjetivoYAlNivelGuardados() {
        Foto f = conObjetivos();
        var semana = f.calendario().de(Calendario.Tipo.SEMANA).get(1);
        Kpi kA = Indicadores.kpi(f, Indicadores.tecnico(f, 1), Indicadores.Seleccion.de(semana));
        Kpi kB = Indicadores.kpi(f, Indicadores.tecnico(f, 2), Indicadores.Seleccion.de(semana));
        // B hace el doble que A por jornada: sea cual sea la cifra, B ≥ 11 frente a A ≤ 12,75 se ve con los valores reales
        double a = kA.puntosPorJornada(), b = kB.puntosPorJornada();
        assertEquals(a >= 17.8 ? "bueno" : a <= 0.85 * 15.0 ? "malo" : null, Referencias.color(f, 1, kA, Calendario.Tipo.SEMANA));
        assertEquals(b >= 11.0 ? "bueno" : b <= 0.85 * 10.0 ? "malo" : null, Referencias.color(f, 2, kB, Calendario.Tipo.SEMANA));
        assertNull(Referencias.color(f, 2, kB, Calendario.Tipo.DIA));       // un día, sin colores
        assertNull(Referencias.color(dosRitmos(), 2, kB, Calendario.Tipo.SEMANA));   // sin objetivo, sin color
    }
```

Antes de dar la prueba por buena, imprimir una vez `a` y `b` y comprobar que al menos uno de los dos colores no es
`null` (si los dos salen `null`, cambiar los objetivos de `conObjetivos()` para que A dé «malo» y B «bueno» con las
cifras reales, y fijar los esperados a esas cadenas en vez de las expresiones).

- [ ] **Step 2: Ver que fallan**

Run: `cd S && mvn -q test -Dtest='ReferenciasTest,RendimientoEstadisticasTest,RolesEstadisticasTest'`
Expected: FAIL.

- [ ] **Step 3: Cambiar Estadísticas**

`Referencias`:

```java
    /** El objetivo del mes guardado en Objetivo_mes (spec 2026-12-23-objetivo-por-racha §7): un solo objetivo en el ERP. */
    public record Objetivo(double nivel, double racha, double objetivo) {}

    public static Optional<Objetivo> objetivo(Foto f, int idTec) {
        TecnicoEst t = f.tecnicos().get(idTec);
        if (t == null || !t.papel().cuentaEnEquipo()) return Optional.empty();
        return Optional.ofNullable(f.objetivos().get(idTec));
    }
```

   Se borran `calcularObjetivo` y `claveObjetivo`. `color` no cambia (usa `o.get().objetivo()` y `o.get().nivel()`).

`EstadisticasDAO`:

```java
    /** Objetivos del mes con su nivel y su racha (spec 2026-12-23-objetivo-por-racha §7). Sin objetivo, no sale. */
    public Map<Integer, Referencias.Objetivo> objetivos(YearMonth mes) {
        Map<Integer, Referencias.Objetivo> out = new HashMap<>();
        jdbc.query("SELECT ID_TEC, NIVEL, RACHA, OBJETIVO FROM Objetivo_mes WHERE MES = ? AND OBJETIVO IS NOT NULL"
                        + " AND RACHA IS NOT NULL",
                (RowCallbackHandler) rs -> out.put(rs.getInt("ID_TEC"), new Referencias.Objetivo(rs.getDouble("NIVEL"),
                        rs.getDouble("RACHA"), rs.getDouble("OBJETIVO"))), mes.toString());
        return out;
    }
```

   (Con el `jdbc` y los imports que ya use `EstadisticasDAO`.)

`Foto`: componente `Map<Integer, Referencias.Objetivo> objetivos` al final del record; `construir` de 6 argumentos llama
al de 7 con `Map.of()`; el de 7 lo guarda con `Map.copyOf`; `conObjetivos` devuelve una copia con otros objetivos y la
misma memoria vacía (`new ConcurrentHashMap<>()`, `new AtomicBoolean()`).

`EstadisticasService.foto()`: `Foto.construir(ahora, …, new Valores(...), dao.objetivos(YearMonth.from(ahora)))`. Si
`dao.objetivos` lanza, la foto se construye sin objetivos (`Map.of()`) y se anota `log.warn` (las estadísticas siguen
saliendo, sin colores).

`Vistas`: `ObjetivoVista(double nivel, double racha, double objetivo)`; `ov` = `o.map(x -> new ObjetivoVista(x.nivel(),
x.racha(), x.objetivo()))`; en `empezarPiezas` se quita el bucle que adelantaba `Referencias.objetivo` (ya es una consulta
a un mapa).

- [ ] **Step 4: Ver que pasan**

Run: `cd S && mvn -q test -Dtest='ReferenciasTest,RendimientoEstadisticasTest,RolesEstadisticasTest,HilosEstadisticasTest,EstadisticasServiceTest,OpenApiContractTest'`
Expected: PASS (si alguna de esas clases no existe, quitarla del comando). `grep -c '"mantener"' target/openapi.json` → 0.

- [ ] **Step 5: Commit**

```bash
cd S && git add -A src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor/estadisticas
git commit -m "feat(estadisticas): un solo objetivo en el ERP, el guardado del mes (nivel, racha y objetivo); sin la regla de la mitad del camino"
```

---

### Task 7: Servidor — pasada final de compilación y pruebas de lo tocado

**Files:** ninguno nuevo.

- [ ] **Step 1: Compilar todo y pasar las pruebas de los paquetes tocados**

Run: `cd S && mvn -q test -Dtest='Rachas*Test,Niveles*Test,Rendimiento*Test,Migracion*Test,Referencias*Test,*Estadisticas*Test,CargaPuntosTest,CalibracionDiasTest,IgualacionGlassTest,DificultadControllerTest,AusenciaControllerTest,PapelEstadisticaTest,OpenApiContractTest'`
Expected: PASS. Cualquier fallo de otra prueba que use `Niveles.Nivel`, `NivelGuardado`, `FilaTecnico`, `PorCategoria`,
`Referencias.Objetivo` o `Foto.construir` se arregla aquí (solo la firma o el texto esperado; la lógica no).

- [ ] **Step 2: Buscar restos de la regla vieja**

Run: `cd S && grep -rn "mantener\|claveObjetivo\|resto del grupo\|seis meses" src/main/java/com/reparaciones/servidor/rendimiento src/main/java/com/reparaciones/servidor/estadisticas | grep -v "MESES_TABLA" | head`
Expected: nada que hable del objetivo viejo (los «6 meses» de calibración, igualación y estimación sí se quedan).

- [ ] **Step 3: Commit (si hubo arreglos)**

```bash
cd S && git add -A src && git commit -m "test(rendimiento): firmas de las pruebas al dia con el objetivo por racha"
```

---

### Task 8: Web — tipos de la API y pestaña «Técnicos»

**Files:**
- Modify: `W/api/openapi.json`, `W/src/shared/api/schema.d.ts` (regenerados)
- Modify: `W/src/modules/estadisticas/rendimiento/TabTecnicos.tsx`
- Test: `W/src/modules/estadisticas/rendimiento/TabTecnicos.test.tsx`

**Interfaces:**
- Consumes: `VistaTecnicos` (Task 5): `media`, `mejor`, `semanaMejor`, `referencia`, `idMejor`; `FilaTecnico.racha`, `rachaDesde`, `rachaHasta`, `rachaDias`, `semana`, `semanaDesde`, `semanaDias`; `Equipo.racha`; `PorCategoria.unidades`; `ObjetivosRendimiento` (`pesoMedia`, `pesoMejor`, `minEquipo`, `minObjetivo`).

- [ ] **Step 1: Regenerar los tipos**

```bash
cd C:/Users/dev/Documents/wt/servidor-objetivo-racha && mvn -q test -Dtest=OpenApiContractTest
cp C:/Users/dev/Documents/wt/servidor-objetivo-racha/target/openapi.json C:/Users/dev/Documents/wt/web-objetivo-racha/api/openapi.json
cd C:/Users/dev/Documents/wt/web-objetivo-racha && npm run api:types:offline && grep -n "unidades: number;" src/shared/api/schema.d.ts && git diff --stat
```
Expected: en el diff, solo `api/openapi.json` y `src/shared/api/schema.d.ts`.

- [ ] **Step 2: Pruebas de la pestaña**

En `TabTecnicos.test.tsx`, `VISTA` pasa a la forma nueva (valores inventados del prototipo) y las pruebas:

```tsx
const VISTA: VistaTecnicos = {
  hasta: '2026-12-15',
  taller: { esteMes: 120.5, mesAnterior: 110.2, estaSemana: 118, semanaAnterior: 121 },
  produccion: { puntos: 1240, telefonos: 412, puntosExtra: 96, telefonosExtra: 30, puntosApoyo: 21.5, telefonosApoyo: 9 },
  media: 17.7, mejor: 21.0, semanaMejor: 24.0, referencia: 22.5, idMejor: 3,
  filas: [
    { idTec: 1, nombre: 'Técnico D', nivel: 14.8, jornadas: 168, usaMediana: false, objetivo: 17.8, esteMes: 15.9, mesAnterior: 15.3,
      estaSemana: 16.2, semanaAnterior: null, horasExtraMes: 0, horarioPropio: true, mediaGrupo: 17.7, mejorGrupo: 21.0,
      mesPorCategoria: [{ categoria: 'Batería', puntos: 88, unidades: 92 }, { categoria: 'Chasis', puntos: 63.8, unidades: 20 }],
      racha: 16.0, rachaDesde: '2026-10-06', rachaHasta: '2026-11-12', rachaDias: 27, semana: 18.4, semanaDesde: '2026-10-19', semanaDias: 5 },
    { idTec: 2, nombre: 'Técnico F', nivel: 15.5, jornadas: 12, usaMediana: false, objetivo: null, esteMes: null, mesAnterior: null,
      estaSemana: null, semanaAnterior: null, horasExtraMes: 0, horarioPropio: false, mediaGrupo: 17.7, mejorGrupo: 21.0,
      mesPorCategoria: [], racha: null, rachaDesde: null, rachaHasta: null, rachaDias: null, semana: null, semanaDesde: null, semanaDias: null },
    { idTec: 3, nombre: 'Técnico A', nivel: 19.2, jornadas: 221, usaMediana: false, objetivo: 21.375, esteMes: 21.6, mesAnterior: 20.7,
      estaSemana: 20.1, semanaAnterior: 22.0, horasExtraMes: 3.5, horarioPropio: false, mediaGrupo: 17.7, mejorGrupo: 21.0,
      mesPorCategoria: [], racha: 21.0, rachaDesde: '2026-11-25', rachaHasta: '2026-12-22', rachaDias: 20, semana: 24.0,
      semanaDesde: '2026-12-14', semanaDias: 5 },
  ],
  equipo: { nivel: 16.2, racha: 17.7, objetivo: 19.0, esteMes: 17.3, mesAnterior: 17.0, estaSemana: 17.1, semanaAnterior: 16.4, horasExtraMes: 4.5 },
  apoyo: [],
}
const OBJETIVOS = { pesoMedia: 10, pesoMejor: 25, minEquipo: 60, minObjetivo: 20 }

  it('columnas Racha y Mejor semana con sus fechas, y la cabecera con la media de rachas, el mejor y la referencia', async () => {
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    const tabla = await screen.findByRole('table', { name: 'Equipo' })
    expect(within(tabla).getByRole('columnheader', { name: 'Racha' })).toBeInTheDocument()
    expect(within(tabla).getByRole('columnheader', { name: 'Mejor semana' })).toBeInTheDocument()
    expect(within(tabla).getByText('06/10 – 12/11')).toBeInTheDocument()
    expect(within(tabla).getByText('sem. del 19/10')).toBeInTheDocument()
    expect(screen.getByText('media de rachas 17,7 · mejor: Técnico A (racha 21,0 · mejor semana 24,0) · referencia 22,5')).toBeInTheDocument()
  })
  it('al pulsar un técnico, la cuenta de su objetivo con racha, media y referencia, y los puntos por tipo con unidades', async () => {
    const user = userEvent.setup()
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    await user.click(await screen.findByRole('button', { name: /Técnico D/ }))
    expect(screen.getByText('16,0 + 10 % × (17,7 − 16,0) + 25 % × (22,5 − 16,0) = 17,8')).toBeInTheDocument()
    expect(screen.getByText(/Racha: 20 jornadas seguidas del 06\/10 al 12\/11/)).toBeInTheDocument()
    expect(screen.getByText(/Batería 88,0 \(92 u\.\)/)).toBeInTheDocument()
  })
  it('el mejor ve primero de dónde sale la referencia', async () => {
    const user = userEvent.setup()
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    await user.click(await screen.findByRole('button', { name: /Técnico A/ }))
    expect(screen.getByText('Es el mejor del equipo: referencia = (mejor semana 24,0 + racha 21,0) ÷ 2 = 22,5')).toBeInTheDocument()
    expect(screen.getByText('21,0 + 25 % × (22,5 − 21,0) = 21,4')).toBeInTheDocument()
  })
  it('sin racha: aún no tiene racha ni objetivo', async () => {
    const user = userEvent.setup()
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    await user.click(await screen.findByRole('button', { name: /Técnico F/ }))
    expect(screen.getByText('Con menos de 20 jornadas aún no tiene racha ni objetivo')).toBeInTheDocument()
  })
```

   (El `beforeEach` devuelve `OBJETIVOS` en `*/api/rendimiento/objetivos`. Las pruebas de la regla vieja —«media 16,3 ·
   mejor 18,6», la cuenta con «20 %»— se sustituyen por estas.)

- [ ] **Step 3: Ver que fallan**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/rendimiento/TabTecnicos.test.tsx`
Expected: FAIL.

- [ ] **Step 4: Cambiar `TabTecnicos.tsx`**

- `CABECERAS = ['Técnico', 'Nivel', 'Racha', 'Mejor semana', 'Objetivo', 'Este mes', 'Mes anterior', 'Esta semana', 'Semana anterior', 'Horas extra']`.
- Ayudante de fechas:

```tsx
/** «2026-10-06» → «06/10». */
const dm = (iso: string | null | undefined) => (iso ? `${iso.slice(8, 10)}/${iso.slice(5, 7)}` : '')

function CeldaTramo({ valor, debajo }: { valor: number | null | undefined; debajo: string }) {
  return (
    <td className={CELDA}>
      {fmt(valor)}
      {valor != null && <span className="block text-[10px] text-azul-gris">{debajo}</span>}
    </td>
  )
}
```

- En `FilaTecnico`, después de la celda del nivel:
  `<CeldaTramo valor={f.racha} debajo={`${dm(f.rachaDesde)} – ${dm(f.rachaHasta)}`} />` y
  `<CeldaTramo valor={f.semana} debajo={`sem. del ${dm(f.semanaDesde)}`} />`.
- `FilaEquipo`: después del nivel, `<td className={CELDA}>{fmt(e.racha)}</td><td className={CELDA}>—</td>`.
- Cabecera de `TablaEquipo`:

```tsx
function textoEquipo(v: VistaTecnicos): string | null {
  if (v.media == null) return null
  const mejor = v.filas.find((f) => f.idTec === v.idMejor)
  const partes = [`media de rachas ${fmt(v.media)}`]
  if (mejor) partes.push(`mejor: ${mejor.nombre} (racha ${fmt(v.mejor)} · mejor semana ${fmt(v.semanaMejor)})`)
  if (v.referencia != null) partes.push(`referencia ${fmt(v.referencia)}`)
  return partes.join(' · ')
}
```

  y en el `<span>` de la cabecera, `textoEquipo(v)` en lugar de `media … · mejor …`.
- `Explicacion` (sustituye a la de hoy; `idMejor` y `referencia` llegan por props desde `TablaEquipo`):

```tsx
function Explicacion({ f, obj, v }: { f: FilaTecnicoRendimiento; obj: ObjetivosRendimiento; v: VistaTecnicos }) {
  const lineas: { texto: string; cuenta?: boolean }[] = []
  if (f.usaMediana) {
    lineas.push({ texto: 'Sin jornadas con puntos propias: se usa la mediana del taller' })
  } else if (f.racha == null || f.objetivo == null) {
    lineas.push({ texto: `Con menos de ${obj.minObjetivo} jornadas aún no tiene racha ni objetivo` })
  } else {
    if (f.idTec === v.idMejor && v.referencia != null)
      lineas.push({ cuenta: true, texto: `Es el mejor del equipo: referencia = (mejor semana ${fmt(v.semanaMejor)} + racha ${fmt(v.mejor)}) ÷ 2 = ${fmt(v.referencia)}` })
    const terminos: string[] = []
    if (v.media != null && v.media > f.racha) terminos.push(`${obj.pesoMedia} % × (${fmt(v.media)} − ${fmt(f.racha)})`)
    if (v.referencia != null && v.referencia > f.racha) terminos.push(`${obj.pesoMejor} % × (${fmt(v.referencia)} − ${fmt(f.racha)})`)
    lineas.push({ cuenta: true, texto: terminos.length === 0 ? `Su objetivo es su racha: ${fmt(f.objetivo)}` : `${[fmt(f.racha), ...terminos].join(' + ')} = ${fmt(f.objetivo)}` })
    const semana = f.semana != null ? ` · Mejor semana: ${fmt(f.semana)} la del ${dm(f.semanaDesde)} (${f.semanaDias} días)` : ''
    lineas.push({ texto: `Racha: ${obj.minObjetivo} jornadas seguidas del ${dm(f.rachaDesde)} al ${dm(f.rachaHasta)} (${f.rachaDias} días)${semana} · Nivel: ${fmt(f.nivel)} en ${fmt(f.jornadas, 0)} jornadas del año` })
  }
  if (f.jornadas < obj.minEquipo) lineas.push({ texto: `Hasta ${obj.minEquipo} jornadas no cuenta en la media, el mejor ni la mediana del equipo` })
  return (
    <div className="sticky left-4 flex max-w-[calc(100vw-4rem)] flex-col gap-1">
      {lineas.map((l) => <p key={l.texto} className={`text-[12px] text-azul-medio ${l.cuenta ? 'font-semibold' : ''}`}>{l.texto}</p>)}
      {f.mesPorCategoria.length > 0 && (
        <p className="text-[12px] text-azul-gris">
          Puntos del mes por tipo:{' '}
          {f.mesPorCategoria.map((c, i) => (
            <Fragment key={c.categoria}>
              {i > 0 && ' · '}
              <span>{c.categoria}</span> <span>{fmt(c.puntos)}</span> <span>({c.unidades} u.)</span>
            </Fragment>
          ))}
        </p>
      )}
    </div>
  )
}
```

  (`FilaTecnico` y `TablaEquipo` pasan `v` hasta `Explicacion`. `colSpan={CABECERAS.length}` ya cubre las 10 columnas.)
  Si la prueba de las unidades no encuentra «Batería 88,0 (92 u.)» por estar en `<span>` distintos, buscar con una
  función sobre `textContent` del `<p>`; no cambiar el marcado a una sola cadena si rompe la prueba de «Pantalla» de
  otra pestaña.

- [ ] **Step 5: Ver que pasan**

Run: `cd W && npx tsc -b && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/rendimiento`
Expected: PASS (arreglar las demás pruebas de la carpeta que construyan `VistaTecnicos`/`FilaTecnico` con la forma vieja:
solo los datos de prueba).

- [ ] **Step 6: Commit**

```bash
cd W && git add api/openapi.json src/shared/api/schema.d.ts src/modules/estadisticas/rendimiento
git commit -m "feat(rendimiento): Tecnicos con racha, mejor semana, referencia del mejor y unidades por tipo"
```

---

### Task 9: Web — pestaña «Objetivos»

**Files:**
- Modify: `W/src/modules/estadisticas/rendimiento/TabObjetivos.tsx`
- Test: `W/src/modules/estadisticas/rendimiento/TabObjetivos.test.tsx`

**Interfaces:**
- Consumes: `ObjetivosRendimiento` (mismos campos), `PreviaObjetivo` con `racha` y `semana` (Task 5).

- [ ] **Step 1: Pruebas**

```tsx
  it('cuatro campos con los nombres nuevos y la fórmula con los pesos vigentes', async () => {
    renderConProviders(<TabObjetivos />, { sesion: SESION_RENDIMIENTO })
    expect(await screen.findByLabelText('Peso de la media de rachas (%)')).toHaveValue('10')
    expect(screen.getByLabelText('Peso de la referencia del mejor (%)')).toHaveValue('25')
    expect(screen.getByLabelText('Jornadas seguidas de la racha')).toHaveValue('20')
    expect(screen.getByLabelText('Jornadas mínimas para contar en el equipo')).toHaveValue('60')
    expect(screen.getByText('objetivo = racha + 10 % × (media de rachas − racha) + 25 % × (referencia − racha), cada parte solo si es positiva')).toBeInTheDocument()
  })
  it('los dos pesos juntos tienen que sumar menos de 100', async () => {
    const user = userEvent.setup()
    renderConProviders(<TabObjetivos />, { sesion: SESION_RENDIMIENTO })
    const peso = await screen.findByLabelText('Peso de la referencia del mejor (%)')
    await user.clear(peso)
    await user.type(peso, '90')
    expect(screen.getByRole('alert')).toHaveTextContent('Los dos pesos juntos tienen que sumar menos de 100.')
    expect(screen.getByRole('button', { name: 'Guardar' })).toBeDisabled()
  })
  it('la vista previa enseña racha y mejor semana', async () => {
    server.use(http.post('*/api/rendimiento/objetivos/previa', () => HttpResponse.json([
      { idTec: 1, nombre: 'Técnico D', papel: 'TALLER', nivel: 14.8, usaMediana: false, racha: 16.0, semana: 18.4, objetivoActual: 17.8, objetivoNuevo: 18.12 },
    ])))
    const user = userEvent.setup()
    renderConProviders(<TabObjetivos />, { sesion: SESION_RENDIMIENTO })
    const peso = await screen.findByLabelText('Peso de la referencia del mejor (%)')
    await user.clear(peso)
    await user.type(peso, '30')
    const tabla = await screen.findByRole('table', { name: 'Vista previa de objetivos' })
    expect(within(tabla).getByRole('columnheader', { name: 'Racha' })).toBeInTheDocument()
    expect(within(tabla).getByText('18,4')).toBeInTheDocument()
    expect(within(tabla).getByText('17,8 → 18,1')).toBeInTheDocument()
  })
```

   (El `GET` de objetivos de las pruebas devuelve `{ pesoMedia: 10, pesoMejor: 25, minEquipo: 60, minObjetivo: 20 }`.
   Las pruebas de la regla vieja se adaptan a las etiquetas nuevas.)

- [ ] **Step 2: Ver que fallan**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/rendimiento/TabObjetivos.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Cambiar `TabObjetivos.tsx`**

```tsx
const CAMPOS: { id: Campo; etiqueta: string; corto: string }[] = [
  { id: 'pesoMedia', etiqueta: 'Peso de la media de rachas (%)', corto: 'Peso de la media de rachas' },
  { id: 'pesoMejor', etiqueta: 'Peso de la referencia del mejor (%)', corto: 'Peso de la referencia del mejor' },
  { id: 'minObjetivo', etiqueta: 'Jornadas seguidas de la racha', corto: 'Jornadas seguidas de la racha' },
  { id: 'minEquipo', etiqueta: 'Jornadas mínimas para contar en el equipo', corto: 'Jornadas mínimas para contar en el equipo' },
]

/** Los mismos límites que el servidor (spec 2026-12-23-objetivo-por-racha §6). */
function validar(t: Texto): { valores: ObjetivosRendimiento | null; error: string | null } {
  const v = { pesoMedia: leerNumero(t.pesoMedia), pesoMejor: leerNumero(t.pesoMejor), minEquipo: leerNumero(t.minEquipo), minObjetivo: leerNumero(t.minObjetivo) }
  if (!(v.pesoMedia >= 0 && v.pesoMedia <= 100 && v.pesoMejor >= 0 && v.pesoMejor <= 100)) return { valores: null, error: 'Los pesos van de 0 a 100.' }
  if (Math.round(v.pesoMedia) + Math.round(v.pesoMejor) >= 100) return { valores: null, error: 'Los dos pesos juntos tienen que sumar menos de 100.' }
  if (!(v.minObjetivo >= 5 && v.minObjetivo <= 120)) return { valores: null, error: 'Las jornadas de la racha van de 5 a 120.' }
  if (!(v.minEquipo >= 1 && v.minEquipo <= 250)) return { valores: null, error: 'Las jornadas mínimas para contar en el equipo van de 1 a 250.' }
  return { valores: v, error: null }
}
```

Texto de arriba (sustituye a los tres `<p>` de hoy):

```tsx
        <p>Cada día 1 se calcula el objetivo del mes de cada técnico con lo que ha hecho en el último año (desde el 06/07/2026 mientras no haya un año de datos), solo en su horario:</p>
        <ul className="list-disc pl-5">
          <li><b>Nivel</b>: puntos ÷ jornadas de 8 h del año. Es su 100 % en el panel de carga.</li>
          <li><b>Racha</b>: {`su mejor media de ${num(data.minObjetivo)} jornadas seguidas del año (los días que no trabaja no la cortan). Con menos de ${num(data.minObjetivo)} jornadas no tiene racha ni objetivo.`}</li>
          <li><b>Mejor semana</b>: su semana de lunes a viernes con más puntos por jornada del año, con 4 días trabajados o más.</li>
          <li><b>Referencia</b> = (mejor semana del mejor + racha del mejor) ÷ 2. El mejor es el de racha más alta entre los que cuentan en el equipo.</li>
        </ul>
        <p className="font-semibold">
          {`objetivo = racha + ${num(data.pesoMedia)} % × (media de rachas − racha) + ${num(data.pesoMejor)} % × (referencia − racha), cada parte solo si es positiva`}
        </p>
        <p className="text-azul-gris">
          {`Con ${num(data.minEquipo)} jornadas en el año cuenta en la media, el mejor y la mediana del equipo, así un nuevo no rebaja la media. Los dos pesos juntos, menos de 100: así a quien hace más siempre se le pide más.`}
        </p>
```

Vista previa: cabeceras `['Técnico', 'Grupo', 'Nivel', 'Racha', 'Mejor semana', 'Objetivo de este mes', 'Objetivo con estos valores']`,
con `<td className={TD}>{fmt(f.racha)}</td><td className={TD}>{fmt(f.semana)}</td>` después del nivel.

- [ ] **Step 4: Ver que pasan**

Run: `cd W && npx tsc -b && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/rendimiento`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
cd W && git add src/modules/estadisticas/rendimiento
git commit -m "feat(rendimiento): Objetivos con los cuatro campos de la regla por racha, la suma de pesos y la vista previa con racha y semana"
```

---

### Task 10: Web — Estadísticas (Datos y método, Equipo), burbuja del panel y CHANGELOG

**Files:**
- Modify: `W/src/modules/estadisticas/PestanaMetodo.tsx` (~líneas 45-60), `W/src/modules/taller/asignaciones/carga.ts` (línea del «100 % de hoy»), `W/CHANGELOG.md`
- Test: `W/src/modules/estadisticas/PestanaMetodo.test.tsx`, `W/src/modules/taller/asignaciones/carga.test.ts`, pruebas de `PestanaEquipo` que usen `objetivo.resto`/`mantener`

**Interfaces:**
- Consumes: `ObjetivoVista` de Estadísticas = `{ nivel, racha, objetivo }` (Task 6, tipos regenerados en la Task 8).

- [ ] **Step 1: Pruebas**

`PestanaMetodo.test.tsx`: los datos de prueba de `objetivos` pasan a `{ nivel: 15.0, racha: 16.0, objetivo: 17.8 }` y:

```tsx
  it('la tabla de objetivos enseña nivel, racha y objetivo, sin «mantener»', async () => {
    renderMetodo()                                    // el ayudante que ya usa el fichero
    const t = await screen.findByRole('table', { name: 'Objetivos de cada técnico' })
    for (const c of ['Nivel del año', 'Racha', 'Objetivo de puntos/jornada']) expect(within(t).getByRole('columnheader', { name: c })).toBeInTheDocument()
    expect(within(t).getByText('16,0')).toBeInTheDocument()
    expect(within(t).queryByText(/mantener/)).not.toBeInTheDocument()
  })
```

`carga.test.ts`: la línea esperada `'100 % de hoy: 17,5 (su media)'` pasa a `'100 % de hoy: 17,5 (su media del año)'`.

- [ ] **Step 2: Ver que fallan**

Run: `cd W && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/PestanaMetodo.test.tsx src/modules/taller/asignaciones/carga.test.ts`
Expected: FAIL.

- [ ] **Step 3: Cambiar**

`PestanaMetodo.tsx`, bloque «Objetivos de cada técnico»:

```tsx
      <Titulo>Objetivos de cada técnico</Titulo>
      <Nota>Un solo objetivo en todo el ERP: el del mes de Carga por puntos. Sale de su racha (sus mejores 20 jornadas seguidas del último año), un paso hacia la media de rachas del equipo y otro hacia la referencia del mejor ((su mejor semana + su racha) ÷ 2). Se fija el día 1 de cada mes; el apoyo no tiene objetivo de ritmo.</Nota>
      <Tabla etiqueta="Objetivos de cada técnico" cabeceras={['Técnico', 'Nivel del año', 'Racha', 'Objetivo de puntos/jornada']}>
        {m.objetivos.length > 0 && <FilaGrupo columnas={4}>Taller</FilaGrupo>}
        {m.objetivos.map((o) => (
          <tr key={o.idTec}>
            <Celda>{o.nombre}</Celda>
            {o.objetivo ? (
              <>
                <CeldaNum>{fmt(o.objetivo.nivel)}</CeldaNum><CeldaNum className="text-(--est-slate)">{fmt(o.objetivo.racha)}</CeldaNum>
                <CeldaNum><b>{fmt(o.objetivo.objetivo)}</b></CeldaNum>
              </>
            ) : (
              <td colSpan={3} className="border-b border-(--est-rule) px-2.5 py-2 text-right whitespace-nowrap text-(--est-slate)">{SIN_OBJETIVO}</td>
            )}
          </tr>
        ))}
      </Tabla>
```

Si en el mismo fichero o en `PestanaProductividad.tsx` hay texto sobre «la mitad del camino» o «mantener», cambiarlo
para que remita al objetivo de Carga por puntos (`grep -rn "mantener\|mitad del camino" src/modules/estadisticas`).

`carga.ts`: el texto `(su media)` pasa a `(su media del año)` (solo cuando no usa la mediana; la variante de la mediana no cambia).

`CHANGELOG.md`, sección «Sin publicar»:

```markdown
- Objetivo del mes por racha y mejor semana, medido en el último año: objetivo = racha + 10 % hacia la media de rachas + 25 % hacia la referencia del mejor ((su mejor semana + su racha) ÷ 2). El mejor también tiene algo que subir y a quien hace más siempre se le pide más.
- Un solo objetivo en todo el ERP: Estadísticas (Equipo, Datos y método y los colores) usa el de Carga por puntos.
- Técnicos: columnas Racha y Mejor semana, la referencia del mejor en la cabecera y unidades en los puntos del mes por tipo.
- Objetivos: cuatro campos (peso de la media de rachas, peso de la referencia, jornadas de la racha y jornadas para contar en el equipo).
```

- [ ] **Step 4: Ver que pasan, más lint y tipos**

Run: `cd W && npx tsc -b && npx eslint src/modules/estadisticas src/modules/taller/asignaciones && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas src/modules/taller/asignaciones/carga.test.ts`
Expected: PASS.

- [ ] **Step 5: Prueba visual de escritorio a 0 px (las pantallas que no cambian)**

Con la API falsa de las capturas de referencia (`capturas-escritorio/v1.18.0`, como en versiones anteriores): Asignaciones,
Estadísticas › Productividad y las demás no cambian (0 px); Técnicos, Objetivos, Datos y método y Equipo sí cambian y se
revisan contra el prototipo a 1280 y 390 px. Anotar el resultado en el informe.

- [ ] **Step 6: Commit**

```bash
cd W && git add src/modules/estadisticas src/modules/taller/asignaciones CHANGELOG.md
git commit -m "feat(estadisticas): Datos y metodo con el objetivo unico (nivel, racha y objetivo) y la burbuja del panel con su media del ano"
```

---

### Task 11: Documentación

**Files:**
- Modify: `D/docs/reglas-de-medicion.md` (§8 y §11), `D/docs/modulos/rendimiento-y-carga.md` (§7, §8 y vistas), el módulo de Estadísticas en `D/docs/modulos/` (objetivo único)
- Create: `D/docs/decisiones/2026-12-23-objetivo-por-racha-y-mejor-semana.md`
- Modify: `D/docs/superpowers/specs/2026-12-23-objetivo-por-racha-design.md` (§5: las columnas `RACHA_DIAS` y `REGLA`, que añadió el plan)

- [ ] **Step 1: `reglas-de-medicion.md`**

§8 «Lo que se espera de cada técnico» pasa a: nivel (un año), racha, mejor semana, equipo (60 jornadas), media de rachas,
el mejor, referencia y la fórmula con el ejemplo del spec §4 (valores inventados). §11 «Historial de reglas»: una línea
«Desde la <versión>: objetivo por racha y mejor semana a un año; antes, nivel de 6 meses + 10 % hacia la media del resto +
20 % hacia el mejor del resto (1.18.0) y, en Estadísticas, la mitad del camino hasta la media del resto (1.15.0)». El
número de versión se pone al numerar.

- [ ] **Step 2: Módulo y decisión**

- `rendimiento-y-carga.md`: §7 (ventanas: nivel un año, tabla 6 meses), §8 (objetivo nuevo, Mermaid del spec §4), vistas
  (Técnicos y Objetivos) y la tabla `Objetivo_mes` con las columnas nuevas.
- Módulo de Estadísticas: el objetivo y los colores salen de `Objetivo_mes`.
- Decisión (contexto, opciones —A: objetivo = racha; B: un paso hacia la racha; C: lo de hoy + un trozo hacia la racha;
  elegida: racha + media + referencia del mejor—, por qué, consecuencias: objetivo que casi solo sube durante un año,
  premisa «siempre hay trabajo», un solo objetivo en el ERP).

- [ ] **Step 3: Comprobar que no hay datos privados y commit**

```bash
cd D && grep -rn -i -f "$LISTA_NOMBRES_PRIVADOS" docs/reglas-de-medicion.md docs/modulos docs/decisiones/2026-12-23-objetivo-por-racha-y-mejor-semana.md docs/superpowers/specs/2026-12-23-objetivo-por-racha-design.md
git add docs && git commit -m "docs(rendimiento): reglas de medicion, modulo y decision del objetivo por racha y mejor semana"
```
Expected: el `grep` no encuentra nada (`LISTA_NOMBRES_PRIVADOS` = fichero privado, fuera del repo, con los nombres de personas y de la empresa).

---

## Después del plan (fuera de las tareas, con el responsable de IT)

- Subir `dev_objetivo_racha` (servidor y web) tras comprobar que no hay datos privados; CI verde.
- Número de versión y turno de preprod en `Apuntes/versiones.md`.
- Guion de preprod en `Apuntes/preprod/` (privado): migración, arranque, primer rehacer con la regla nueva (tiempo), la
  tabla de objetivos de antes y de después por técnico con 25 % y con otros pesos (los datos reales para decidir el peso),
  E2E (Objetivos, Técnicos, Estadísticas Equipo) y la vuelta atrás.

## Cambio posterior: el día 1 de verdad

Decidido el 24/12 (no cambia las tareas de arriba). Cada mes guarda en `Objetivo_mes` los cuatro valores con que se calculó
(`P_PESO_MEDIA`, `P_PESO_REF`, `P_RACHA`, `P_MIN_EQUIPO`; la migración pasa a catorce columnas). Los recálculos del mismo mes
los reutilizan, el primer cálculo del mes toma los de `Parametro` y guardar en Objetivos ya no rehace el mes. La vista Técnicos
lleva `parametros` (o nulo), la fila «Media del equipo» y la mediana del panel de carga usan el mínimo del mes. Ver la decisión
y el spec §6.
