# Horario por técnico (1.11.0) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que la carga de trabajo y el reparto automático de glass vayan sobre el horario de cada técnico (con periodos con fecha «desde»), que el administrador pone en Gestión › Usuarios.

**Architecture:** en el servidor, dos piezas puras (`util/Horario`, `util/Periodos`) y un `HorarioDAO` sobre dos tablas nuevas. `CargaAsignacionesService` añade los horarios vigentes hoy a su `Estado`, así la carga (`ReparacionController`) y la predicción de glass (`GlassController`) los reciben sin cambiar sus constructores. Un `HorarioController` nuevo (`/api/usuarios/{idUsu}/horario`, solo ADMIN) lee, guarda y borra periodos. En la web, `horario.ts` (puro), tres hooks, `HorarioDialog` y el botón de reloj en la tabla de Usuarios; el panel de carga solo cambia su texto.

**Tech Stack:** Java 17 + Spring Boot 3.3 + JdbcTemplate + MariaDB; JUnit 5 + Mockito + MockMvc. React 19 + TypeScript + TanStack Query/Table + openapi-fetch + Tailwind; Vitest + Testing Library + msw; Playwright para la E2E.

**Spec:** `docs/superpowers/specs/2026-12-15-horario-por-tecnico-design.md` (prototipo en `specs/assets/2026-12-15-horario-por-tecnico-prototipo.html`).

## Global Constraints

- Versión **1.11.0** (reservada en `C:\Users\dev\Documents\Apuntes\versiones.md`). Solo la web lleva el número (`package.json`); el servidor se marca con el tag.
- Horas del día = salida − entrada, **menos 30 min si pasa de 6 h** (6 h justas no restan). Taller: entrada 8:30 y salida de `Jornada.SALIDA` → 9/9/8/8/6/0/0, 40 h a la semana.
- Sin periodos (o fecha anterior al primero) = horario del taller. El «hasta» **no se guarda**: es el día antes del siguiente periodo.
- Con el horario del taller, la carga y la glass automática dan **exactamente** lo mismo que antes (las pruebas que ya hay no cambian de valores).
- Gestión › Usuarios es **solo ADMIN** (`@PreAuthorize("hasRole('ADMIN')")` en la clase).
- Textos en castellano, sin anglicismos; mensajes de error exactos de la tabla de la Task 6.
- Móvil: ningún ancho fijo sin su `max-md:`; cada pantalla se comprueba también a 390 px.
- No se toca `Jornada.enJornada` ni nada de Estadísticas.
- Commits sin `Co-Authored-By` de Claude. No se hace merge, push ni tags sin que Imad lo diga.
- Bash para todo (Maven incluido). Maven y JDK en `C:\Users\dev\tools` (ya en el PATH de Bash).

## Ficheros

**Servidor** (`gestion-reparaciones-servidor`, worktree `C:\Users\dev\Documents\wt\servidor-horario-tecnico`):

| Fichero | Qué |
|---|---|
| `src/main/java/com/reparaciones/servidor/util/Horario.java` | Nuevo. Franjas por día, regla de la comida, `TALLER` |
| `src/main/java/com/reparaciones/servidor/util/Periodos.java` | Nuevo. Periodos de un técnico, horario en una fecha, «hasta» |
| `src/main/java/com/reparaciones/servidor/util/Jornada.java` | Solo el comentario de `SALIDA` (ya no hay `JORNADA_HORAS`) |
| `src/main/java/com/reparaciones/servidor/service/CargaTecnicos.java` | `calcularDia` con horas por técnico; fuera `JORNADA_HORAS` |
| `src/main/java/com/reparaciones/servidor/service/PrediccionGlass.java` | `elegir` con horas semanales por técnico |
| `sql/migracion-horario-tecnico.sql`, `sql/crear_bd.sql` | Tablas `Horario_Periodo` y `Horario_Dia` |
| `src/main/java/com/reparaciones/servidor/dao/HorarioDAO.java` | Nuevo. Leer, guardar y borrar periodos |
| `src/main/java/com/reparaciones/servidor/service/CargaAsignacionesService.java` | `Estado` con los horarios de hoy |
| `src/main/java/com/reparaciones/servidor/model/CargaTecnicosRespuesta.java` | `FilaCarga` + `horasHoy`, `horarioPropio` |
| `src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` | `getCargaTecnicos` y `filas` por técnico |
| `src/main/java/com/reparaciones/servidor/controller/GlassController.java` | `predecir` con horas semanales |
| `src/main/java/com/reparaciones/servidor/administracion/DiaHorario.java`, `PeriodoHorario.java` | Nuevos. DTO de la API |
| `src/main/java/com/reparaciones/servidor/administracion/ValidacionHorario.java` | Nuevo. Validación y textos del log |
| `src/main/java/com/reparaciones/servidor/administracion/HorarioController.java` | Nuevo. GET/PUT/DELETE de periodos |
| `src/main/java/com/reparaciones/servidor/administracion/UsuarioVista.java`, `UsuariosController.java` | `horarioDesde` y `horarioDias` en la lista |

**Web** (`gestion-reparaciones-web`, worktree `C:\Users\dev\Documents\wt\web-horario-tecnico`):

| Fichero | Qué |
|---|---|
| `api/openapi.json`, `src/shared/api/schema.d.ts`, `src/shared/api/client.ts` | Contrato nuevo y tipos `DiaHorario`, `PeriodoHorario` |
| `src/modules/gestion/usuarios/horario.ts` | Nuevo, puro: horas, etiquetas, fechas, validación |
| `src/modules/gestion/usuarios/api.ts` | `usePeriodosHorario`, `useGuardarPeriodo`, `useBorrarPeriodo` |
| `src/modules/gestion/usuarios/HorarioDialog.tsx` | Nuevo. El diálogo |
| `src/modules/gestion/usuarios/columnas.tsx`, `UsuariosPage.tsx` | Reloj, etiqueta y diálogo |
| `src/modules/taller/asignaciones/carga.ts`, `panel/FilaTecnico.tsx` | «no trabaja hoy» y la línea de jornada |
| `package.json`, `tests/e2e/horario-tecnico.spec.ts`, `.env.e2e.example` | Versión y E2E |

---

### Task 0: Ramas y worktrees

**Files:** ninguno (solo git).

- [ ] **Step 1: Mirar el registro de versiones y traer lo último**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor fetch -q && git -C gestion-reparaciones-web fetch -q && git fetch -q
grep -n "^| 1.11.0" /c/Users/dev/Documents/Apuntes/versiones.md
```
Expected: la línea de la 1.11.0 reservada para el horario por técnico. Si otra sesión la tiene, parar y preguntar a Imad.

- [ ] **Step 2: Crear las ramas desde `origin/main` en worktrees**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor worktree add -b dev_horario_tecnico /c/Users/dev/Documents/wt/servidor-horario-tecnico origin/main
git -C gestion-reparaciones-web worktree add -b dev_horario_tecnico /c/Users/dev/Documents/wt/web-horario-tecnico origin/main
cd /c/Users/dev/Documents/wt/web-horario-tecnico && npm ci --silent
```
Expected: dos worktrees nuevos; `npm ci` sin errores.

- [ ] **Step 3: Comprobar que las suites están verdes antes de tocar nada**

```bash
cd /c/Users/dev/Documents/wt/servidor-horario-tecnico && mvn -q test 2>&1 | tail -5
cd /c/Users/dev/Documents/wt/web-horario-tecnico && npm test 2>&1 | tail -5
```
Expected: servidor sin fallos; web sin fallos salvo el preexistente de `PedidosFiltros` («<2 caracteres»), si sigue. Apuntar los números para compararlos al final.

---

### Task 1: `Horario` y `Periodos` (puros)

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/util/Horario.java`
- Create: `src/main/java/com/reparaciones/servidor/util/Periodos.java`
- Modify: `src/main/java/com/reparaciones/servidor/util/Jornada.java` (comentario de `SALIDA`)
- Test: `src/test/java/com/reparaciones/servidor/util/HorarioTest.java`, `src/test/java/com/reparaciones/servidor/util/PeriodosTest.java`

**Interfaces:**
- Produces: `record Horario(Map<DayOfWeek, Horario.Franja> dias, boolean propio)` con `horasDe(DayOfWeek)`, `franjaDe(DayOfWeek)` (null = no trabaja), `horasSemana()`, `static double horas(Franja)`, `static final Horario TALLER`, `static final double HORAS_SEMANA_TALLER`; `record Horario.Franja(LocalTime entrada, LocalTime salida)` (lanza `IllegalArgumentException` si la salida no es posterior).
- Produces: `final class Periodos` con `record Periodo(LocalDate desde, Horario horario)` (un «como el taller» lleva `Horario.TALLER`), `new Periodos(List<Periodo>)`, `List<Periodo> lista()` (por `desde` ascendente), `Optional<Periodo> vigente(LocalDate)`, `Horario en(LocalDate)`, `LocalDate hasta(Periodo)` (null en el último).

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/util/HorarioTest.java`:

```java
package com.reparaciones.servidor.util;

import org.junit.jupiter.api.Test;

import java.time.DayOfWeek;
import java.time.LocalTime;

import static org.junit.jupiter.api.Assertions.*;

/** Horario por técnico (1.11.0): la regla de la comida y el horario del taller como única fuente. */
class HorarioTest {

    private static Horario.Franja f(String entrada, String salida) {
        return new Horario.Franja(LocalTime.parse(entrada), LocalTime.parse(salida));
    }

    @Test void laComidaSoloSeRestaSiElDiaPasaDeSeisHoras() {
        assertEquals(9.0, Horario.horas(f("08:30", "18:00")), 1e-9);
        assertEquals(8.0, Horario.horas(f("08:30", "17:00")), 1e-9);
        assertEquals(6.0, Horario.horas(f("08:30", "14:30")), 1e-9);   // 6 h justas: no resta
        assertEquals(6.5, Horario.horas(f("08:00", "15:00")), 1e-9);
        assertEquals(4.5, Horario.horas(f("08:30", "13:00")), 1e-9);
    }

    @Test void elTallerDaLasHorasDeSiempre() {
        assertEquals(9.0, Horario.TALLER.horasDe(DayOfWeek.MONDAY), 1e-9);
        assertEquals(9.0, Horario.TALLER.horasDe(DayOfWeek.TUESDAY), 1e-9);
        assertEquals(8.0, Horario.TALLER.horasDe(DayOfWeek.WEDNESDAY), 1e-9);
        assertEquals(8.0, Horario.TALLER.horasDe(DayOfWeek.THURSDAY), 1e-9);
        assertEquals(6.0, Horario.TALLER.horasDe(DayOfWeek.FRIDAY), 1e-9);
        assertEquals(0.0, Horario.TALLER.horasDe(DayOfWeek.SATURDAY), 1e-9);
        assertEquals(0.0, Horario.TALLER.horasDe(DayOfWeek.SUNDAY), 1e-9);
        assertEquals(40.0, Horario.TALLER.horasSemana(), 1e-9);
        assertEquals(40.0, Horario.HORAS_SEMANA_TALLER, 1e-9);
        assertFalse(Horario.TALLER.propio());
        assertNull(Horario.TALLER.franjaDe(DayOfWeek.SATURDAY));
    }

    @Test void elTallerSaleDeJornada() {
        assertEquals(Jornada.SALIDA.size(), Horario.TALLER.dias().size());
        Jornada.SALIDA.forEach((dia, salida) ->
                assertEquals(new Horario.Franja(Jornada.ENTRADA, salida), Horario.TALLER.franjaDe(dia)));
    }

    @Test void unaFranjaQueNoAvanzaNoExiste() {
        assertThrows(IllegalArgumentException.class, () -> f("14:30", "08:30"));
        assertThrows(IllegalArgumentException.class, () -> f("08:30", "08:30"));
    }
}
```

`src/test/java/com/reparaciones/servidor/util/PeriodosTest.java`:

```java
package com.reparaciones.servidor.util;

import org.junit.jupiter.api.Test;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.EnumMap;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

/** Periodos con fecha «desde» (1.11.0): el horario en una fecha y el «hasta» deducido. */
class PeriodosTest {

    private static Horario manana() {
        Map<DayOfWeek, Horario.Franja> m = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : List.of(DayOfWeek.MONDAY, DayOfWeek.TUESDAY, DayOfWeek.WEDNESDAY, DayOfWeek.THURSDAY, DayOfWeek.FRIDAY))
            m.put(d, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        return new Horario(m, true);
    }
    private static final LocalDate SEP = LocalDate.of(2026, 9, 1);
    private static final LocalDate NOV = LocalDate.of(2026, 11, 1);

    @Test void sinPeriodosEsElTaller() {
        assertSame(Horario.TALLER, new Periodos(List.of()).en(LocalDate.of(2026, 12, 15)));
    }

    @Test void antesDelPrimeroEsElTallerYElDiaDesdeYaValeElNuevo() {
        Periodos p = new Periodos(List.of(new Periodos.Periodo(SEP, manana())));
        assertSame(Horario.TALLER, p.en(SEP.minusDays(1)));
        assertEquals(30.0, p.en(SEP).horasSemana(), 1e-9);
        assertEquals(30.0, p.en(LocalDate.of(2027, 1, 1)).horasSemana(), 1e-9);
    }

    @Test void unPeriodoComoElTallerCortaUnoPropio() {
        // desordenados a propósito: se ordenan por «desde»
        Periodos p = new Periodos(List.of(new Periodos.Periodo(NOV, Horario.TALLER), new Periodos.Periodo(SEP, manana())));
        assertTrue(p.en(NOV.minusDays(1)).propio());
        assertSame(Horario.TALLER, p.en(NOV));
        assertEquals(SEP, p.vigente(NOV.minusDays(1)).orElseThrow().desde());
        assertTrue(p.vigente(SEP.minusDays(1)).isEmpty());
    }

    @Test void elHastaEsElDiaAntesDelSiguiente() {
        Periodos p = new Periodos(List.of(new Periodos.Periodo(SEP, manana()), new Periodos.Periodo(NOV, Horario.TALLER)));
        assertEquals(LocalDate.of(2026, 10, 31), p.hasta(p.lista().get(0)));
        assertNull(p.hasta(p.lista().get(1)));
    }
}
```

- [ ] **Step 2: Ver que fallan**

Run: `cd /c/Users/dev/Documents/wt/servidor-horario-tecnico && mvn -q test -Dtest='HorarioTest,PeriodosTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existen `Horario` ni `Periodos`).

- [ ] **Step 3: Implementar**

`src/main/java/com/reparaciones/servidor/util/Horario.java`:

```java
package com.reparaciones.servidor.util;

import java.time.DayOfWeek;
import java.time.Duration;
import java.time.LocalTime;
import java.util.EnumMap;
import java.util.Map;
import java.util.Objects;

/**
 * Horario de un técnico (spec 2026-12-15-horario-por-tecnico): para cada día que trabaja, su entrada y su salida. Las
 * horas de un día son salida − entrada, menos media hora de comida si pasa de 6 h; con eso el taller da 9/9/8/8/6, las
 * horas sobre las que se midieron los máximos de la carga. {@link #TALLER} es la única fuente del horario del taller.
 *
 * @param dias   días que trabaja (los que faltan, no trabaja)
 * @param propio {@code true} si es un horario propio del técnico; {@code false} en {@link #TALLER}
 */
public record Horario(Map<DayOfWeek, Franja> dias, boolean propio) {

    /** Entrada y salida de un día. La salida tiene que ser posterior a la entrada. */
    public record Franja(LocalTime entrada, LocalTime salida) {
        public Franja {
            Objects.requireNonNull(entrada, "entrada");
            Objects.requireNonNull(salida, "salida");
            if (!salida.isAfter(entrada)) throw new IllegalArgumentException("La salida tiene que ser posterior a la entrada");
        }
    }

    private static final Duration COMIDA = Duration.ofMinutes(30);
    private static final Duration SIN_COMIDA_HASTA = Duration.ofHours(6);

    public Horario {
        dias = Map.copyOf(dias);
    }

    /** El del taller: entrada {@link Jornada#ENTRADA} y la salida de {@link Jornada#SALIDA}. */
    public static final Horario TALLER = taller();

    /** Horas de la semana del taller (40): la referencia del reparto automático de glass. */
    public static final double HORAS_SEMANA_TALLER = TALLER.horasSemana();

    private static Horario taller() {
        Map<DayOfWeek, Franja> m = new EnumMap<>(DayOfWeek.class);
        Jornada.SALIDA.forEach((dia, salida) -> m.put(dia, new Franja(Jornada.ENTRADA, salida)));
        return new Horario(m, false);
    }

    /** Horas de trabajo de una franja: salida − entrada, menos 30 min si pasa de 6 h. */
    public static double horas(Franja f) {
        Duration d = Duration.between(f.entrada(), f.salida());
        if (d.compareTo(SIN_COMIDA_HASTA) > 0) d = d.minus(COMIDA);
        return d.toMinutes() / 60.0;
    }

    /** Horas de ese día; 0 si no trabaja. */
    public double horasDe(DayOfWeek dia) {
        Franja f = dias.get(dia);
        return f == null ? 0 : horas(f);
    }

    /** Franja de ese día, o {@code null} si no trabaja (para las Estadísticas: «en jornada»). */
    public Franja franjaDe(DayOfWeek dia) {
        return dias.get(dia);
    }

    public double horasSemana() {
        return dias.values().stream().mapToDouble(Horario::horas).sum();
    }
}
```

`src/main/java/com/reparaciones/servidor/util/Periodos.java`:

```java
package com.reparaciones.servidor.util;

import java.time.LocalDate;
import java.util.Comparator;
import java.util.List;
import java.util.Optional;

/**
 * Periodos de horario de un técnico (spec 2026-12-15-horario-por-tecnico): cada uno vale desde su fecha hasta el día
 * antes del siguiente. El «hasta» no se guarda, así que no puede haber huecos ni solapes. Sin periodo en una fecha
 * (ninguno, o la fecha es anterior al primero), el horario del taller.
 */
public final class Periodos {

    /** Un periodo: desde qué día y qué horario. «Como el taller» lleva {@link Horario#TALLER}. */
    public record Periodo(LocalDate desde, Horario horario) {}

    private final List<Periodo> ordenados;

    public Periodos(List<Periodo> periodos) {
        this.ordenados = periodos.stream().sorted(Comparator.comparing(Periodo::desde)).toList();
    }

    /** Por «desde», del más viejo al más nuevo. */
    public List<Periodo> lista() {
        return ordenados;
    }

    /** El periodo que vale en esa fecha: el de «desde» más reciente que no la pase. */
    public Optional<Periodo> vigente(LocalDate fecha) {
        Periodo out = null;
        for (Periodo p : ordenados) {
            if (p.desde().isAfter(fecha)) break;
            out = p;
        }
        return Optional.ofNullable(out);
    }

    /** El horario en esa fecha; el del taller si no hay periodo. */
    public Horario en(LocalDate fecha) {
        return vigente(fecha).map(Periodo::horario).orElse(Horario.TALLER);
    }

    /** Último día del periodo (el día antes del siguiente), o {@code null} si es el último. */
    public LocalDate hasta(Periodo p) {
        int i = ordenados.indexOf(p);
        return i >= 0 && i + 1 < ordenados.size() ? ordenados.get(i + 1).desde().minusDays(1) : null;
    }
}
```

En `Jornada.java`, cambiar la última frase del Javadoc de `SALIDA`:

```java
    /**
     * Salida por día de semana (dato del usuario, 2026-09-08). Sábado y domingo ausentes = sin
     * jornada. Con la entrada de las 8:30 forman el horario del taller, {@link Horario#TALLER}, del que
     * salen las horas de la carga (9 / 9 / 8 / 8 / 6, con media hora de comida si el día pasa de 6 h).
     */
```

- [ ] **Step 4: Ver que pasan**

Run: `mvn -q test -Dtest='HorarioTest,PeriodosTest,JornadaTest' 2>&1 | tail -15`
Expected: BUILD SUCCESS, 0 fallos.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/util src/test/java/com/reparaciones/servidor/util
git commit -m "feat(horario): Horario y Periodos, el horario de un tecnico en una fecha con la media hora de comida (1.11.0)"
```

---

### Task 2: `CargaTecnicos` con horas por técnico

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/service/CargaTecnicos.java:55-60` (fuera `JORNADA_HORAS`), `:104-143` (`calcularDia`)
- Modify: `src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java:109` (usa `JORNADA_HORAS`)
- Test: `src/test/java/com/reparaciones/servidor/service/CargaTecnicosHorarioTest.java`

**Interfaces:**
- Consumes: `Horario.TALLER.horasDe(DayOfWeek)` (Task 1).
- Produces: `CargaTecnicos.calcularDia(List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy, ToDoubleFunction<Integer> horasHoy, boolean soloPedidos, LocalDateTime inicioHoy)`. Las sobrecargas con `DayOfWeek dia` se quedan y llaman a esta con `id -> Horario.TALLER.horasDe(dia)`. `DiaTecnico.sinJornada()` pasa a ser de cada técnico (sus horas de hoy = 0).

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/service/CargaTecnicosHorarioTest.java`:

```java
package com.reparaciones.servidor.service;

import com.reparaciones.servidor.model.ReparacionResumen;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;

import java.time.DayOfWeek;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** Carga con el horario de cada técnico (1.11.0): el % va sobre SUS horas de hoy. */
class CargaTecnicosHorarioTest {

    private static ReparacionResumen asig(String idRep, int idTec) {
        ReparacionResumen r = new ReparacionResumen(idRep, "000000000000001", null, null, null, null, null,
                false, false, null, null, idTec, 0, null, null, null, 0, false, null, null, null);
        r.setCliente("CLI");
        return r;
    }

    @Test void unTecnicoDeSeisHorasLlevaNueveSextosDelPorcentaje() {
        List<ReparacionResumen> abiertas = List.of(asig("A_1", 1), asig("A_2", 2));
        var mapa = CargaTecnicos.calcularDia(abiertas, List.of(), id -> id == 2 ? 6.0 : 9.0, false, null);
        assertEquals(5.0, mapa.get(1).pctPendiente(), 1e-9);            // una normal = 1/20 de 9 h
        assertEquals(5.0 * 9 / 6, mapa.get(2).pctPendiente(), 1e-9);
        assertFalse(mapa.get(2).sinJornada());
    }

    @Test void elDiaQueNoTrabajaNoTienePorcentajeYLosDemasSi() {
        List<ReparacionResumen> abiertas = List.of(asig("A_1", 1), asig("A_2", 2));
        var mapa = CargaTecnicos.calcularDia(abiertas, List.of(), id -> id == 2 ? 0.0 : 8.0, false, null);
        assertTrue(mapa.get(2).sinJornada());
        assertEquals(0.0, mapa.get(2).pctTotal(), 1e-9);
        assertEquals(1, mapa.get(2).pendiente().normales());              // el recuento se queda
        assertFalse(mapa.get(1).sinJornada());
        assertEquals(5.0 * 9 / 8, mapa.get(1).pctPendiente(), 1e-9);
    }

    @Test void conElHorarioDelTallerTodoSigueIgualCadaDia() {
        List<ReparacionResumen> abiertas = List.of(asig("A_1", 1), asig("AG_1", 1), asig("A_2", 2));
        for (DayOfWeek dia : DayOfWeek.values()) {
            var antes = CargaTecnicos.calcularDia(abiertas, List.of(), dia, false, null);
            var ahora = CargaTecnicos.calcularDia(abiertas, List.of(), id -> Horario.TALLER.horasDe(dia), false, null);
            assertEquals(antes, ahora, dia.toString());
        }
    }
}
```

- [ ] **Step 2: Ver que fallan**

Run: `mvn -q test -Dtest=CargaTecnicosHorarioTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no hay `calcularDia` con `ToDoubleFunction`).

- [ ] **Step 3: Implementar**

En `CargaTecnicos.java`:
1. Borrar la constante `JORNADA_HORAS` y su Javadoc (líneas 55-60).
2. Añadir los imports `com.reparaciones.servidor.util.Horario` y `java.util.function.ToDoubleFunction`.
3. Sustituir la sobrecarga de 5 parámetros con `DayOfWeek` (la que empieza en `public static java.util.Map<Integer, DiaTecnico> calcularDia(` con `@param inicioHoy`) por estas dos:

```java
    /** Con el horario del taller para todos (el cálculo de antes de la 1.11.0). */
    public static java.util.Map<Integer, DiaTecnico> calcularDia(
            List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy,
            java.time.DayOfWeek dia, boolean soloPedidos, LocalDateTime inicioHoy) {
        return calcularDia(abiertas, cerradasHoy, id -> Horario.TALLER.horasDe(dia), soloPedidos, inicioHoy);
    }

    /**
     * @param horasHoy  horas de jornada de hoy de cada técnico (spec 2026-12-15-horario-por-tecnico): el % de cada uno va
     *                  sobre las suyas; con 0, {@code sinJornada} y sin porcentaje
     * @param inicioHoy inicio de hoy en Madrid, en la zona de la JVM (el mismo corte que las completadas hoy)
     */
    public static java.util.Map<Integer, DiaTecnico> calcularDia(
            List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy,
            ToDoubleFunction<Integer> horasHoy, boolean soloPedidos, LocalDateTime inicioHoy) {
        java.util.Map<Integer, double[]> acum = new java.util.HashMap<>();      // [hecho, pendiente]
        java.util.Map<Integer, Desglose[]> desg = new java.util.HashMap<>();    // [hecho, pendiente]
        java.util.function.BiConsumer<ReparacionResumen, Boolean> suma = (r, esAbierta) -> {
            if (TipoTrabajo.desde(r.getIdRep()) == TipoTrabajo.PULIDO) return;
            if (soloPedidos && (r.getCliente() == null || r.getCliente().isEmpty())) return;
            double[] p = reparto(r, esAbierta, soloPedidos, inicioHoy);
            double[] a = acum.computeIfAbsent(r.getIdTec(), k -> new double[2]);
            Desglose[] d = desg.computeIfAbsent(r.getIdTec(),
                    k -> new Desglose[]{ new Desglose(0,0,0,0,0,0), new Desglose(0,0,0,0,0,0) });
            if (esAbierta) {
                // Una «por cerrar» marcada hoy y abierta cuenta en los dos tramos (spec 2026-11-16 §2, desglose).
                if (p[0] > 0) { a[0] += p[0]; d[0] = sumarDesglose(d[0], r, false, p[0]); }
                a[1] += p[1];
                d[1] = sumarDesglose(d[1], r, true, p[1]);
            } else {
                a[0] += p[0];
                d[0] = sumarDesglose(d[0], r, false, p[0]);
            }
        };
        cerradasHoy.forEach(r -> suma.accept(r, false));
        abiertas.forEach(r -> suma.accept(r, true));
        java.util.Map<Integer, DiaTecnico> out = new java.util.HashMap<>();
        acum.forEach((idTec, a) -> {
            double horas = horasHoy.applyAsDouble(idTec);
            boolean sinJornada = horas <= 0;
            double factor = sinJornada ? 0 : 9.0 / horas;   // pct del día = fracción9h × 9/horas × 100
            out.put(idTec, new DiaTecnico(a[0] * factor * 100, a[1] * factor * 100,
                    desg.get(idTec)[0], desg.get(idTec)[1], sinJornada));
        });
        return out;
    }
```

4. Ajustar el Javadoc de la clase: «escalado a las horas reales del día» → «escalado a las horas de jornada de hoy de cada técnico (su horario o el del taller)».

En `CargaTecnicosControllerTest.java`, línea 109, cambiar:

```java
        boolean sinJornadaHoy = CargaTecnicos.JORNADA_HORAS.getOrDefault(dia, 0) == 0;
```
por:
```java
        boolean sinJornadaHoy = com.reparaciones.servidor.util.Horario.TALLER.horasDe(dia) == 0;
```

- [ ] **Step 4: Ver que pasan (también las de siempre)**

Run: `mvn -q test -Dtest='CargaTecnicos*Test,PrediccionGlass*Test' 2>&1 | tail -15`
Expected: BUILD SUCCESS. (`CargaTecnicosControllerTest` y `PrediccionGlassControllerTest` aún no tocan horarios.)

Run: `grep -rn "JORNADA_HORAS" src/ | grep -v "^src/main/java/com/reparaciones/servidor/util/Jornada.java"`
Expected: nada.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/service/CargaTecnicos.java src/test/java/com/reparaciones/servidor
git commit -m "feat(carga): el porcentaje de cada tecnico va sobre sus horas de hoy; fuera JORNADA_HORAS (1.11.0)"
```

---

### Task 3: `PrediccionGlass` con horas semanales

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/service/PrediccionGlass.java:56-78`
- Test: `src/test/java/com/reparaciones/servidor/service/PrediccionGlassHorarioTest.java`

**Interfaces:**
- Consumes: `Horario.HORAS_SEMANA_TALLER` (Task 1).
- Produces: `PrediccionGlass.elegir(List<Tecnico>, List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy, List<VerdeEnModal>, String imei, boolean conCliente, LocalDateTime inicioHoy, ToDoubleFunction<Integer> horasSemana)`. La de 7 parámetros llama a esta con `id -> Horario.HORAS_SEMANA_TALLER`.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/service/PrediccionGlassHorarioTest.java`:

```java
package com.reparaciones.servidor.service;

import com.reparaciones.servidor.model.ReparacionResumen;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

/** Glass automática con el horario de cada técnico (1.11.0): la carga cuenta en proporción a sus horas de la semana. */
class PrediccionGlassHorarioTest {

    private static final String IMEI_GLASS = "000000000000009";
    private static final Tecnico ANA = new Tecnico(1, "Ana", true, true, true);
    private static final Tecnico BEA = new Tecnico(2, "Bea", true, true, true);

    private static ReparacionResumen normal(String idRep, int idTec) {
        return new ReparacionResumen(idRep, "000000000000001", null, null, null, null, null,
                false, false, null, null, idTec, 0, null, null, null, 0, false, null, null, null);
    }

    private static Tecnico elegir(List<ReparacionResumen> abiertas, double horasAna, double horasBea) {
        return PrediccionGlass.elegir(List.of(ANA, BEA), abiertas, List.of(), List.of(), IMEI_GLASS, false, null,
                id -> id == 1 ? horasAna : horasBea);
    }

    @Test void conLaMismaCargaGanaQuienTieneMasHoras() {
        List<ReparacionResumen> abiertas = List.of(normal("A_1", 1), normal("A_2", 2));
        assertEquals("Bea", elegir(abiertas, 30, 40).getNombre());   // por alfabeto sería Ana
    }

    @Test void conMenosDeTresCuartosDeLaCargaGanaLaDeTreintaHoras() {
        List<ReparacionResumen> abiertas = List.of(normal("A_1", 1), normal("A_2", 2), normal("A_3", 2));
        assertEquals("Ana", elegir(abiertas, 30, 40).getNombre());   // 1/20 × 40/30 < 2/20
    }

    @Test void conElHorarioDelTallerEligeComoAntes() {
        List<ReparacionResumen> abiertas = List.of(normal("A_1", 1), normal("A_2", 2), normal("A_3", 1));
        Tecnico antes = PrediccionGlass.elegir(List.of(ANA, BEA), abiertas, List.of(), List.of(), IMEI_GLASS, false, null);
        Tecnico ahora = elegir(abiertas, Horario.HORAS_SEMANA_TALLER, Horario.HORAS_SEMANA_TALLER);
        assertEquals(antes.getNombre(), ahora.getNombre());
        assertEquals("Bea", ahora.getNombre());
    }
}
```

- [ ] **Step 2: Ver que fallan**

Run: `mvn -q test -Dtest=PrediccionGlassHorarioTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no hay `elegir` con 8 parámetros).

- [ ] **Step 3: Implementar**

En `PrediccionGlass.java`: añadir los imports `com.reparaciones.servidor.util.Horario` y `java.util.function.ToDoubleFunction`; sustituir la `elegir` de 7 parámetros (la que hace el bucle) por:

```java
    /** Con el horario del taller para todos (el reparto de antes de la 1.11.0). */
    public static Tecnico elegir(List<Tecnico> tecnicos, List<ReparacionResumen> abiertas,
                                 List<ReparacionResumen> cerradasHoy, List<VerdeEnModal> verdesModal,
                                 String imei, boolean conCliente, LocalDateTime inicioHoy) {
        return elegir(tecnicos, abiertas, cerradasHoy, verdesModal, imei, conCliente, inicioHoy,
                id -> Horario.HORAS_SEMANA_TALLER);
    }

    /**
     * @param horasSemana horas de la semana de cada técnico con su horario vigente hoy (spec 2026-12-15-horario-por-tecnico):
     *                    la carga se multiplica por 40 / sus horas, así que con el horario del taller el reparto no cambia y
     *                    alguien de 30 h cuenta con 4/3 de su carga. Un técnico con 0 h no es candidato.
     */
    public static Tecnico elegir(List<Tecnico> tecnicos, List<ReparacionResumen> abiertas,
                                 List<ReparacionResumen> cerradasHoy, List<VerdeEnModal> verdesModal,
                                 String imei, boolean conCliente, LocalDateTime inicioHoy,
                                 ToDoubleFunction<Integer> horasSemana) {
        Set<Integer> ocupados = new HashSet<>();
        for (ReparacionResumen r : abiertas)
            if (imei.equals(r.getImei()) && TipoTrabajo.desde(r.getIdRep()) == TipoTrabajo.GLASS) ocupados.add(r.getIdTec());
        for (VerdeEnModal g : verdesModal)
            if (g.tipo() == TipoTrabajo.GLASS && imei.equals(g.imei())) ocupados.add(g.idTec());

        Tecnico mejor = null;
        long mejorClave = Long.MAX_VALUE;
        for (Tecnico t : tecnicos) {
            if (!t.isActivo() || !t.isEsGlass() || ocupados.contains(t.getIdTec())) continue;
            double horas = horasSemana.applyAsDouble(t.getIdTec());
            if (horas <= 0) continue;
            double relativa = carga(t.getIdTec(), abiertas, cerradasHoy, verdesModal, conCliente, inicioHoy)
                    * Horario.HORAS_SEMANA_TALLER / horas;
            // Redondeo a 1e-9 para que dos sumas iguales en distinto orden empaten de verdad (y el orden sea transitivo).
            long clave = Math.round(relativa * 1e9);
            if (mejor == null || clave < mejorClave
                    || (clave == mejorClave && t.getNombre().compareToIgnoreCase(mejor.getNombre()) < 0)) {
                mejor = t;
                mejorClave = clave;
            }
        }
        return mejor;
    }
```

Añadir al Javadoc de la clase, al final del párrafo: «Desde la 1.11.0 la carga de cada candidato se pondera por sus horas de la semana (×40/horas).»

- [ ] **Step 4: Ver que pasan (también las de siempre)**

Run: `mvn -q test -Dtest='PrediccionGlass*Test' 2>&1 | tail -15`
Expected: BUILD SUCCESS.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/service/PrediccionGlass.java src/test/java/com/reparaciones/servidor/service/PrediccionGlassHorarioTest.java
git commit -m "feat(glass): la glass automatica pondera la carga por las horas de la semana de cada tecnico (1.11.0)"
```

---

### Task 4: Tablas y `HorarioDAO`

**Files:**
- Create: `sql/migracion-horario-tecnico.sql`
- Modify: `sql/crear_bd.sql` (justo después de `CREATE TABLE Tecnico (...);`, línea ~80)
- Create: `src/main/java/com/reparaciones/servidor/dao/HorarioDAO.java`
- Test: `src/test/java/com/reparaciones/servidor/dao/HorarioDAOTest.java`

**Interfaces:**
- Consumes: `Horario`, `Horario.Franja`, `Periodos`, `Periodos.Periodo` (Task 1).
- Produces (`HorarioDAO`, `@Repository`, constructor `HorarioDAO(JdbcTemplate)`):
  - `Map<Integer, Periodos> todos()` — los periodos de cada técnico que tiene alguno.
  - `Periodos periodos(int idTec)` — vacío si no tiene.
  - `Map<Integer, Horario> vigentes(LocalDate fecha)` — horario en esa fecha de cada técnico con periodos.
  - `void guardar(int idTec, LocalDate desde, Map<DayOfWeek, Horario.Franja> dias)` — `dias == null` = como el taller; sustituye el de ese «desde».
  - `boolean borrar(int idTec, LocalDate desde)`.
  - `static Map<Integer, Periodos> agrupar(List<HorarioDAO.Fila> filas)` (package-private, puro) y `record Fila(int idPeriodo, int idTec, LocalDate desde, boolean taller, Integer dia, LocalTime entrada, LocalTime salida)`.

- [ ] **Step 1: Escribir la migración y el `crear_bd.sql`**

`sql/migracion-horario-tecnico.sql`:

```sql
-- 1.11.0 · Horario por técnico (spec 2026-12-15-horario-por-tecnico). Solo añade: dos tablas vacías.
-- Sin periodos, cada técnico usa el horario del taller (como hasta ahora).
-- Vuelta atrás (con el servidor anterior ya puesto): DROP TABLE Horario_Dia; DROP TABLE Horario_Periodo;

CREATE TABLE IF NOT EXISTS Horario_Periodo (
    ID_PERIODO INT     NOT NULL AUTO_INCREMENT,
    ID_TEC     INT     NOT NULL,
    DESDE      DATE    NOT NULL,
    TALLER     BOOLEAN NOT NULL,          -- TRUE = como el taller (sin filas en Horario_Dia)
    PRIMARY KEY (ID_PERIODO),
    CONSTRAINT UQ_HORARIO_PERIODO UNIQUE (ID_TEC, DESDE),
    CONSTRAINT FK_HORARIO_PERIODO_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS Horario_Dia (
    ID_PERIODO INT     NOT NULL,
    DIA_SEMANA TINYINT NOT NULL,          -- 1 = lunes … 7 = domingo (DayOfWeek.getValue())
    ENTRADA    TIME    NOT NULL,
    SALIDA     TIME    NOT NULL,
    PRIMARY KEY (ID_PERIODO, DIA_SEMANA),
    CONSTRAINT FK_HORARIO_DIA_PERIODO FOREIGN KEY (ID_PERIODO) REFERENCES Horario_Periodo (ID_PERIODO) ON DELETE CASCADE,
    CONSTRAINT CK_HORARIO_DIA CHECK (DIA_SEMANA BETWEEN 1 AND 7),
    CONSTRAINT CK_HORARIO_FRANJA CHECK (SALIDA > ENTRADA)
);
```

En `sql/crear_bd.sql`, justo después del `);` que cierra `CREATE TABLE Tecnico`, pegar las dos `CREATE TABLE` de arriba (sin `IF NOT EXISTS`, como el resto del fichero) precedidas de la línea `-- Horario por técnico (1.11.0): periodos con fecha «desde»; sin periodos, el del taller.`

- [ ] **Step 2: Escribir las pruebas del DAO**

`src/test/java/com/reparaciones/servidor/dao/HorarioDAOTest.java`:

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import org.junit.jupiter.api.Test;
import org.mockito.InOrder;
import org.springframework.jdbc.core.JdbcTemplate;

import java.sql.Date;
import java.sql.Time;
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** HorarioDAO (1.11.0): agrupar las filas del JOIN en periodos, y guardar sustituyendo el de ese «desde». */
class HorarioDAOTest {

    private final JdbcTemplate jdbc = mock(JdbcTemplate.class);
    private final HorarioDAO dao = new HorarioDAO(jdbc);
    private static final LocalDate SEP = LocalDate.of(2026, 9, 1);
    private static final LocalDate NOV = LocalDate.of(2026, 11, 1);
    private static final LocalTime E = LocalTime.of(8, 30), S = LocalTime.of(14, 30);

    @Test void agruparJuntaLosDiasDeCadaPeriodoYElTallerVaSinDias() {
        var filas = List.of(
                new HorarioDAO.Fila(10, 4, SEP, false, 1, E, S),
                new HorarioDAO.Fila(10, 4, SEP, false, 2, E, S),
                new HorarioDAO.Fila(11, 4, NOV, true, null, null, null),
                new HorarioDAO.Fila(12, 7, SEP, false, 3, E, LocalTime.of(13, 0)));
        Map<Integer, Periodos> m = HorarioDAO.agrupar(filas);
        assertEquals(2, m.size());
        Periodos p4 = m.get(4);
        assertEquals(2, p4.lista().size());
        assertTrue(p4.en(SEP).propio());
        assertEquals(12.0, p4.en(SEP).horasSemana(), 1e-9);
        assertSame(Horario.TALLER, p4.en(NOV));
        assertEquals(4.5, m.get(7).en(SEP).horasDe(DayOfWeek.WEDNESDAY), 1e-9);
    }

    @Test void guardarBorraElDeEseDiaInsertaElPeriodoYSusDias() {
        when(jdbc.queryForObject(contains("SELECT ID_PERIODO"), eq(Integer.class), eq(4), eq(Date.valueOf(SEP)))).thenReturn(33);
        dao.guardar(4, SEP, Map.of(DayOfWeek.MONDAY, new Horario.Franja(E, S)));
        InOrder orden = inOrder(jdbc);
        orden.verify(jdbc).update(contains("DELETE FROM Horario_Periodo"), eq(4), eq(Date.valueOf(SEP)));
        orden.verify(jdbc).update(contains("INSERT INTO Horario_Periodo"), eq(4), eq(Date.valueOf(SEP)), eq(false));
        orden.verify(jdbc).update(contains("INSERT INTO Horario_Dia"), eq(33), eq(1), eq(Time.valueOf(E)), eq(Time.valueOf(S)));
    }

    @Test void guardarComoElTallerNoMeteDias() {
        dao.guardar(4, NOV, null);
        verify(jdbc).update(contains("DELETE FROM Horario_Periodo"), eq(4), eq(Date.valueOf(NOV)));
        verify(jdbc).update(contains("INSERT INTO Horario_Periodo"), eq(4), eq(Date.valueOf(NOV)), eq(true));
        verifyNoMoreInteractions(jdbc);   // ni busca el ID ni mete días
    }

    @Test void borrarDiceSiHabiaAlgo() {
        when(jdbc.update(contains("DELETE FROM Horario_Periodo"), eq(4), eq(Date.valueOf(SEP)))).thenReturn(1);
        assertTrue(dao.borrar(4, SEP));
        assertFalse(dao.borrar(4, NOV));
    }
}
```

- [ ] **Step 3: Ver que fallan**

Run: `mvn -q test -Dtest=HorarioDAOTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existe `HorarioDAO`).

- [ ] **Step 4: Implementar**

`src/main/java/com/reparaciones/servidor/dao/HorarioDAO.java`:

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.sql.Date;
import java.sql.Time;
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.ArrayList;
import java.util.EnumMap;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * Periodos de horario de los técnicos (spec 2026-12-15-horario-por-tecnico): {@code Horario_Periodo} (desde qué día, y si
 * es «como el taller») y {@code Horario_Dia} (entrada y salida de cada día que trabaja). Las tablas son pequeñas (unos
 * pocos periodos por técnico): se leen enteras.
 */
@Repository
public class HorarioDAO {

    /** Una fila del JOIN: los campos del día son nulos en un periodo «como el taller». */
    record Fila(int idPeriodo, int idTec, LocalDate desde, boolean taller, Integer dia, LocalTime entrada, LocalTime salida) {}

    private static final String SELECT = """
            SELECT p.ID_PERIODO, p.ID_TEC, p.DESDE, p.TALLER, d.DIA_SEMANA, d.ENTRADA, d.SALIDA
            FROM Horario_Periodo p
            LEFT JOIN Horario_Dia d ON d.ID_PERIODO = p.ID_PERIODO
            """;

    private static final RowMapper<Fila> FILA = (rs, i) -> {
        int dia = rs.getInt("DIA_SEMANA");
        Integer diaONulo = rs.wasNull() ? null : dia;
        Time entrada = rs.getTime("ENTRADA");
        Time salida = rs.getTime("SALIDA");
        return new Fila(rs.getInt("ID_PERIODO"), rs.getInt("ID_TEC"), rs.getDate("DESDE").toLocalDate(),
                rs.getBoolean("TALLER"), diaONulo,
                entrada == null ? null : entrada.toLocalTime(), salida == null ? null : salida.toLocalTime());
    };

    private final JdbcTemplate jdbc;

    public HorarioDAO(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    /** Los periodos de cada técnico que tiene alguno. */
    public Map<Integer, Periodos> todos() {
        return agrupar(jdbc.query(SELECT + " ORDER BY p.ID_TEC, p.DESDE, d.DIA_SEMANA", FILA));
    }

    /** Los de un técnico (vacío si no tiene). */
    public Periodos periodos(int idTec) {
        return agrupar(jdbc.query(SELECT + " WHERE p.ID_TEC = ? ORDER BY p.DESDE, d.DIA_SEMANA", FILA, idTec))
                .getOrDefault(idTec, new Periodos(List.of()));
    }

    /** El horario en esa fecha de cada técnico con periodos (los que faltan: el del taller). */
    public Map<Integer, Horario> vigentes(LocalDate fecha) {
        Map<Integer, Horario> out = new HashMap<>();
        todos().forEach((idTec, p) -> out.put(idTec, p.en(fecha)));
        return out;
    }

    /** Crea o sustituye el periodo de ese «desde». {@code dias == null}: como el taller. */
    @Transactional
    public void guardar(int idTec, LocalDate desde, Map<DayOfWeek, Horario.Franja> dias) {
        Date fecha = Date.valueOf(desde);
        jdbc.update("DELETE FROM Horario_Periodo WHERE ID_TEC = ? AND DESDE = ?", idTec, fecha);   // sus días, en cascada
        jdbc.update("INSERT INTO Horario_Periodo (ID_TEC, DESDE, TALLER) VALUES (?, ?, ?)", idTec, fecha, dias == null);
        if (dias == null) return;
        Integer idPeriodo = jdbc.queryForObject(
                "SELECT ID_PERIODO FROM Horario_Periodo WHERE ID_TEC = ? AND DESDE = ?", Integer.class, idTec, fecha);
        for (var e : new EnumMap<>(dias).entrySet()) {
            jdbc.update("INSERT INTO Horario_Dia (ID_PERIODO, DIA_SEMANA, ENTRADA, SALIDA) VALUES (?, ?, ?, ?)",
                    idPeriodo, e.getKey().getValue(), Time.valueOf(e.getValue().entrada()), Time.valueOf(e.getValue().salida()));
        }
    }

    /** {@code true} si había un periodo con ese «desde». */
    public boolean borrar(int idTec, LocalDate desde) {
        return jdbc.update("DELETE FROM Horario_Periodo WHERE ID_TEC = ? AND DESDE = ?", idTec, Date.valueOf(desde)) > 0;
    }

    /** Filas del JOIN → periodos por técnico. Puro (se prueba sin base de datos). */
    static Map<Integer, Periodos> agrupar(List<Fila> filas) {
        Map<Integer, Fila> cabeceras = new LinkedHashMap<>();
        Map<Integer, Map<DayOfWeek, Horario.Franja>> dias = new HashMap<>();
        for (Fila f : filas) {
            cabeceras.putIfAbsent(f.idPeriodo(), f);
            if (f.dia() != null) {
                dias.computeIfAbsent(f.idPeriodo(), k -> new EnumMap<>(DayOfWeek.class))
                        .put(DayOfWeek.of(f.dia()), new Horario.Franja(f.entrada(), f.salida()));
            }
        }
        Map<Integer, List<Periodos.Periodo>> porTecnico = new LinkedHashMap<>();
        cabeceras.forEach((idPeriodo, c) -> {
            Horario h = c.taller() ? Horario.TALLER : new Horario(dias.getOrDefault(idPeriodo, Map.of()), true);
            porTecnico.computeIfAbsent(c.idTec(), k -> new ArrayList<>()).add(new Periodos.Periodo(c.desde(), h));
        });
        Map<Integer, Periodos> out = new LinkedHashMap<>();
        porTecnico.forEach((idTec, lista) -> out.put(idTec, new Periodos(lista)));
        return out;
    }
}
```

- [ ] **Step 5: Ver que pasan**

Run: `mvn -q test -Dtest=HorarioDAOTest 2>&1 | tail -15`
Expected: BUILD SUCCESS.

- [ ] **Step 6: Probar la migración contra la base local (si está levantada)**

Run: `mysql -u root -p reparaciones < sql/migracion-horario-tecnico.sql && mysql -u root -p reparaciones -e "SHOW CREATE TABLE Horario_Dia\G" | head -12`
Expected: las dos tablas creadas. Si no hay MariaDB local, saltar este paso y dejarlo para preprod (Task 12).

- [ ] **Step 7: Commit**

```bash
git add sql/migracion-horario-tecnico.sql sql/crear_bd.sql src/main/java/com/reparaciones/servidor/dao/HorarioDAO.java src/test/java/com/reparaciones/servidor/dao/HorarioDAOTest.java
git commit -m "feat(horario): tablas Horario_Periodo y Horario_Dia y HorarioDAO (1.11.0)"
```

---

### Task 5: La carga y la predicción de glass leen los horarios

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/service/CargaAsignacionesService.java`
- Modify: `src/main/java/com/reparaciones/servidor/model/CargaTecnicosRespuesta.java`
- Modify: `src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` (`getCargaTecnicos` y `filas`, líneas ~140-170)
- Modify: `src/main/java/com/reparaciones/servidor/controller/GlassController.java` (`predecir`, línea ~102)
- Test: `src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java`, `src/test/java/com/reparaciones/servidor/controller/PrediccionGlassControllerTest.java`

**Interfaces:**
- Consumes: `HorarioDAO.vigentes(LocalDate)` (Task 4), `CargaTecnicos.calcularDia(..., ToDoubleFunction<Integer>, ...)` (Task 2), `PrediccionGlass.elegir(..., ToDoubleFunction<Integer>)` (Task 3), `Horario` y `Jornada.MADRID`.
- Produces: `CargaAsignacionesService.Estado(List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy, LocalDateTime inicioHoy, Map<Integer, Horario> horarios)` con `Horario horarioDe(int idTec)` (el del taller si no está). `FilaCarga(..., boolean sinJornada, double horasHoy, boolean horarioPropio)`.

- [ ] **Step 1: Escribir las pruebas**

En **los dos** tests (`CargaTecnicosControllerTest` y `PrediccionGlassControllerTest`), junto a los otros `@MockBean`:

```java
    @MockBean com.reparaciones.servidor.dao.HorarioDAO horarioDao;
```

(Mockito devuelve un mapa vacío en `vigentes`: todos con el horario del taller, así que las pruebas que ya hay no cambian.)

Añadir a `CargaTecnicosControllerTest`:

```java
    /** 1.11.0: T2 trabaja de 8:30 a 14:30 TODOS los días (así la prueba no depende del día en que corre): 6 h hoy, horario
     *  propio, y su % va sobre 6 h. T1 sigue con el del taller. */
    @Test void cadaTecnicoLlevaSusHorasDeHoy() throws Exception {
        mockearTecnicosActivos();
        java.util.Map<java.time.DayOfWeek, com.reparaciones.servidor.util.Horario.Franja> todos = new java.util.EnumMap<>(java.time.DayOfWeek.class);
        for (java.time.DayOfWeek d : java.time.DayOfWeek.values())
            todos.put(d, new com.reparaciones.servidor.util.Horario.Franja(java.time.LocalTime.of(8, 30), java.time.LocalTime.of(14, 30)));
        when(horarioDao.vigentes(any())).thenReturn(java.util.Map.of(2, new com.reparaciones.servidor.util.Horario(todos, true)));
        when(dao.getAsignaciones(null)).thenReturn(List.of(asig("A_1", 2, "CLI")));
        when(dao.getAsignacionesCompletadasHoy(any(Timestamp.class))).thenReturn(List.of());
        double horasT1 = com.reparaciones.servidor.util.Horario.TALLER.horasDe(CargaTecnicos.diaDeHoy());

        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[1].idTec").value(2))
                .andExpect(jsonPath("$.total[1].horasHoy").value(6.0))
                .andExpect(jsonPath("$.total[1].horarioPropio").value(true))
                .andExpect(jsonPath("$.total[1].sinJornada").value(false))
                .andExpect(jsonPath("$.total[1].pctPendiente", closeTo(5.0 * 9 / 6, 1e-6)))
                .andExpect(jsonPath("$.total[0].horasHoy").value(horasT1))
                .andExpect(jsonPath("$.total[0].horarioPropio").value(false))
                .andExpect(jsonPath("$.total[0].sinJornada").value(horasT1 == 0));
    }
```

Añadir a `PrediccionGlassControllerTest` (adaptar los nombres del helper de asignación y de los técnicos a los que ya usa el fichero; aquí `asig(idRep, idTec, cliente)` y técnicos con `esGlass = true`):

```java
    /** 1.11.0: con la misma carga, la glass va a quien tiene más horas a la semana aunque el alfabeto diga otra cosa. */
    @Test void laGlassVaAQuienTieneMasHorasConLaMismaCarga() throws Exception {
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(
                new Tecnico(1, "Ana", true, true, true), new Tecnico(2, "Bea", true, true, true)));
        java.util.Map<java.time.DayOfWeek, com.reparaciones.servidor.util.Horario.Franja> manana = new java.util.EnumMap<>(java.time.DayOfWeek.class);
        for (java.time.DayOfWeek d : java.util.List.of(java.time.DayOfWeek.MONDAY, java.time.DayOfWeek.TUESDAY,
                java.time.DayOfWeek.WEDNESDAY, java.time.DayOfWeek.THURSDAY, java.time.DayOfWeek.FRIDAY))
            manana.put(d, new com.reparaciones.servidor.util.Horario.Franja(java.time.LocalTime.of(8, 30), java.time.LocalTime.of(14, 30)));
        when(horarioDao.vigentes(any())).thenReturn(java.util.Map.of(1, new com.reparaciones.servidor.util.Horario(manana, true)));
        when(dao.getAsignaciones(null)).thenReturn(List.of(asig("A_1", 1, null), asig("A_2", 2, null)));
        when(dao.getAsignacionesCompletadasHoy(any(Timestamp.class))).thenReturn(List.of());

        mvc.perform(post("/api/glass/prediccion").header("Authorization", supertecnico())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"imei\":\"000000000000009\",\"conCliente\":false,\"verdes\":[]}"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.idTec").value(2));
    }
```

Si el fichero no tiene ya `asig`, `supertecnico()`, `post` o `MediaType`, copiarlos de `CargaTecnicosControllerTest` (helper `asig` y token) y añadir los imports `org.springframework.http.MediaType` y `static ...MockMvcRequestBuilders.post`.

- [ ] **Step 2: Ver que fallan**

Run: `mvn -q test -Dtest='CargaTecnicosControllerTest,PrediccionGlassControllerTest' 2>&1 | tail -20`
Expected: FAIL en las dos pruebas nuevas (`horasHoy` no existe; la glass va a Ana).

- [ ] **Step 3: Implementar**

`CargaAsignacionesService.java`: inyectar `HorarioDAO` y añadir los horarios al `Estado`:

```java
    private final ReparacionDAO dao;
    private final HorarioDAO horarioDao;

    public CargaAsignacionesService(ReparacionDAO dao, HorarioDAO horarioDao) {
        this.dao = dao;
        this.horarioDao = horarioDao;
    }

    /** Abiertas (las tres categorías) + completadas hoy; cerradasHoy vacío si esa consulta falla. inicioHoy: el corte
     *  de las completadas hoy en la zona de la JVM, para saber qué «por cerrar» se marcó hoy (spec 2026-11-16 §2).
     *  horarios: el de hoy de cada técnico con periodos (1.11.0); vacío si esa consulta falla (todos con el del taller). */
    public record Estado(List<ReparacionResumen> abiertas, List<ReparacionResumen> cerradasHoy, LocalDateTime inicioHoy,
                         Map<Integer, Horario> horarios) {
        public Horario horarioDe(int idTec) {
            return horarios.getOrDefault(idTec, Horario.TALLER);
        }
    }
```

y al final de `cargar()`:

```java
        Map<Integer, Horario> horarios;
        try {
            horarios = horarioDao.vigentes(LocalDate.now(Jornada.MADRID));
        } catch (RuntimeException e) {
            // degradación deliberada, como la de arriba: con el horario del taller para todos se sigue pudiendo asignar.
            log.warn("HorarioDAO.vigentes() falló; la carga usa el horario del taller para todos", e);
            horarios = Map.of();
        }
        return new Estado(abiertas, cerradasHoy, corte.toLocalDateTime(), horarios);
```

Imports: `com.reparaciones.servidor.dao.HorarioDAO`, `com.reparaciones.servidor.util.Horario`, `com.reparaciones.servidor.util.Jornada`, `java.time.LocalDate`, `java.util.Map`. Actualizar el Javadoc de la clase: «…y los horarios de hoy de los técnicos (1.11.0)».

`CargaTecnicosRespuesta.java`:

```java
    /** Una fila: el técnico y sus porcentajes del día ya escalados a SU jornada de hoy. horasHoy: esas horas (0 = no
     *  trabaja hoy); horarioPropio: si hoy tiene un horario propio en vez del del taller (1.11.0). */
    public record FilaCarga(int idTec, String nombre, double pctHecho, double pctPendiente,
                            DesgloseDto hecho, DesgloseDto pendiente, boolean sinJornada,
                            double horasHoy, boolean horarioPropio) {}
```

`ReparacionController.java`: en `getCargaTecnicos()` sustituir las dos llamadas a `filas(...)`:

```java
        CargaAsignacionesService.Estado estado = cargaAsignaciones.cargar();
        List<ReparacionResumen> abiertas = estado.abiertas();
        List<ReparacionResumen> cerradasHoy = estado.cerradasHoy();
        DayOfWeek dia = CargaTecnicos.diaDeHoy();
        List<Tecnico> tecnicos = tecnicoDao.getAllActivos();
        java.util.function.ToDoubleFunction<Integer> horasHoy = id -> estado.horarioDe(id).horasDe(dia);
        return new CargaTecnicosRespuesta(
                filas(CargaTecnicos.calcularDia(abiertas, cerradasHoy, horasHoy, true, estado.inicioHoy()), estado, dia, tecnicos),
                filas(CargaTecnicos.calcularDia(abiertas, cerradasHoy, horasHoy, false, estado.inicioHoy()), estado, dia, tecnicos));
```

y `filas(...)`:

```java
    /** Una fila por técnico ACTIVO, con ceros para quien no aparezca en el mapa, cada una con sus horas de hoy (1.11.0). */
    private List<CargaTecnicosRespuesta.FilaCarga> filas(Map<Integer, CargaTecnicos.DiaTecnico> mapa,
                                                          CargaAsignacionesService.Estado estado,
                                                          DayOfWeek dia, List<Tecnico> tecnicos) {
        CargaTecnicos.Desglose vacio = new CargaTecnicos.Desglose(0, 0, 0, 0, 0, 0);
        return tecnicos.stream()
                .map(t -> {
                    var horario = estado.horarioDe(t.getIdTec());
                    double horas = horario.horasDe(dia);
                    CargaTecnicos.DiaTecnico dt = mapa.getOrDefault(t.getIdTec(),
                            new CargaTecnicos.DiaTecnico(0, 0, vacio, vacio, horas <= 0));
                    return new CargaTecnicosRespuesta.FilaCarga(
                            t.getIdTec(), t.getNombre(), dt.pctHecho(), dt.pctPendiente(),
                            dto(dt.hecho()), dto(dt.pendiente()), dt.sinJornada(), horas, horario.propio());
                })
                .toList();
    }
```

`GlassController.predecir`: pasar las horas de la semana:

```java
        Tecnico t = PrediccionGlass.elegir(tecnicoDao.getAllActivos(), estado.abiertas(), estado.cerradasHoy(), verdes,
                req.imei(), req.conCliente(), estado.inicioHoy(), id -> estado.horarioDe(id).horasSemana());
```

Si algún test construye `CargaAsignacionesService.Estado` o `new CargaAsignacionesService(...)` a mano, añadirle `Map.of()` / `mock(HorarioDAO.class)`:

Run: `grep -rn "new CargaAsignacionesService\|CargaAsignacionesService.Estado(" src/test`
Expected: nada, o arreglarlo así.

- [ ] **Step 4: Ver que pasan, y la suite entera**

Run: `mvn -q test -Dtest='CargaTecnicosControllerTest,PrediccionGlassControllerTest' 2>&1 | tail -15`
Expected: BUILD SUCCESS.

Run: `mvn -q test 2>&1 | tail -8`
Expected: BUILD SUCCESS, sin fallos (si alguna prueba de contexto llama a la carga sin `@MockBean HorarioDAO`, la degradación la deja con el taller; si tarda más de 30 s, añadirle el `@MockBean`).

- [ ] **Step 5: Commit**

```bash
git add src/main/java src/test/java
git commit -m "feat(carga): la carga y la glass automatica leen el horario vigente hoy de cada tecnico; FilaCarga con horasHoy y horarioPropio (1.11.0)"
```

---

### Task 6: API del horario en Gestión › Usuarios

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/administracion/DiaHorario.java`
- Create: `src/main/java/com/reparaciones/servidor/administracion/PeriodoHorario.java`
- Create: `src/main/java/com/reparaciones/servidor/administracion/ValidacionHorario.java`
- Create: `src/main/java/com/reparaciones/servidor/administracion/HorarioController.java`
- Modify: `src/main/java/com/reparaciones/servidor/administracion/UsuarioVista.java`, `UsuariosDAO.java:48-51`, `UsuariosController.java` (constructor y `listar`)
- Modify: `src/test/java/com/reparaciones/servidor/administracion/UsuariosControllerTest.java:53` (constructor), `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java`
- Test: `src/test/java/com/reparaciones/servidor/administracion/ValidacionHorarioTest.java`, `src/test/java/com/reparaciones/servidor/administracion/HorarioControllerTest.java`

**Interfaces:**
- Consumes: `HorarioDAO` (Task 4), `Horario`, `Periodos` (Task 1), `UsuariosDAO.estado(int)` → `Optional<UsuariosDAO.Estado(int idUsu, String nombre, Set<Rol> marcados, boolean activo, Integer idTec)>`, `LogDAO.insertar(int, String, String)`, `ValidacionUsuarios.regla(String)` (422).
- Produces (JSON):
  - `DiaHorario { dia: 1..7, entrada: "HH:mm", salida: "HH:mm" }`
  - `PeriodoHorario { desde: "yyyy-MM-dd", hasta: "yyyy-MM-dd" | null, taller: boolean, dias: DiaHorario[] }`
  - `UsuarioVista` + `horarioDesde: "yyyy-MM-dd" | null`, `horarioDias: DiaHorario[] | null` (el periodo propio vigente hoy; null si hoy usa el del taller o no es técnico).
  - `GET /api/usuarios/{idUsu}/horario` → `PeriodoHorario[]` (del más nuevo al más viejo).
  - `PUT /api/usuarios/{idUsu}/horario/{desde}` cuerpo `{ taller: boolean, dias: DiaHorario[] | null }` → `PeriodoHorario[]`.
  - `DELETE /api/usuarios/{idUsu}/horario/{desde}` → 204.

Mensajes (exactos):

| Constante | Texto | Código |
|---|---|---|
| `MSG_FECHA` | `Fecha no válida: usa aaaa-mm-dd.` | 422 |
| `MSG_SIN_DIAS` | `Marca al menos un día de trabajo, o elige «Como el taller».` | 422 |
| `MSG_DIA` | `Día de la semana no válido.` | 422 |
| `MSG_DIA_REPETIDO` | `Hay un día repetido.` | 422 |
| `MSG_HORA` | `Hora no válida: usa HH:mm.` | 422 |
| (salida ≤ entrada) | `La salida tiene que ser posterior a la entrada: Martes.` | 422 |
| `MSG_NO_TECNICO` | `Solo los técnicos tienen horario.` | 409 |
| `MSG_SIN_PERIODO` | `Ese periodo ya no existe.` | 404 |
| (usuario) | `UsuariosController.MSG_NO_ENCONTRADO` | 404 |

- [ ] **Step 1: Escribir las pruebas de la validación (puras)**

`src/test/java/com/reparaciones/servidor/administracion/ValidacionHorarioTest.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;
import org.springframework.web.server.ResponseStatusException;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class ValidacionHorarioTest {

    private static String rechazo(Runnable r) {
        ResponseStatusException e = assertThrows(ResponseStatusException.class, r::run);
        assertEquals(422, e.getStatusCode().value());
        return e.getReason();
    }

    @Test void diasValidos() {
        Map<DayOfWeek, Horario.Franja> m = ValidacionHorario.dias(List.of(new DiaHorario(1, "08:30", "14:30"), new DiaHorario(5, "08:30", "14:30")));
        assertEquals(2, m.size());
        assertEquals(LocalTime.of(14, 30), m.get(DayOfWeek.FRIDAY).salida());
    }

    @Test void cadaRechazoConSuMensaje() {
        assertEquals(ValidacionHorario.MSG_SIN_DIAS, rechazo(() -> ValidacionHorario.dias(List.of())));
        assertEquals(ValidacionHorario.MSG_SIN_DIAS, rechazo(() -> ValidacionHorario.dias(null)));
        assertEquals(ValidacionHorario.MSG_DIA, rechazo(() -> ValidacionHorario.dias(List.of(new DiaHorario(8, "08:30", "14:30")))));
        assertEquals(ValidacionHorario.MSG_DIA_REPETIDO, rechazo(() -> ValidacionHorario.dias(List.of(
                new DiaHorario(1, "08:30", "14:30"), new DiaHorario(1, "09:00", "14:30")))));
        assertEquals(ValidacionHorario.MSG_HORA, rechazo(() -> ValidacionHorario.dias(List.of(new DiaHorario(1, "8:30", "14:30")))));
        assertEquals(ValidacionHorario.MSG_HORA, rechazo(() -> ValidacionHorario.dias(List.of(new DiaHorario(1, "25:00", "26:00")))));
        assertEquals("La salida tiene que ser posterior a la entrada: Martes.",
                rechazo(() -> ValidacionHorario.dias(List.of(new DiaHorario(2, "14:30", "08:30")))));
        assertEquals(ValidacionHorario.MSG_FECHA, rechazo(() -> ValidacionHorario.fecha("15/12/2026")));
        assertEquals(LocalDate.of(2026, 12, 15), ValidacionHorario.fecha("2026-12-15"));
    }

    @Test void textoDelLog() {
        assertEquals("como el taller", ValidacionHorario.texto(Horario.TALLER));
        Map<DayOfWeek, Horario.Franja> m = new java.util.EnumMap<>(DayOfWeek.class);
        for (int d = 1; d <= 5; d++) m.put(DayOfWeek.of(d), new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        assertEquals("L–V 8:30–14:30", ValidacionHorario.texto(new Horario(m, true)));
        m.put(DayOfWeek.WEDNESDAY, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(13, 0)));
        assertEquals("L–M 8:30–14:30 · X 8:30–13:00 · J–V 8:30–14:30", ValidacionHorario.texto(new Horario(m, true)));
    }
}
```

- [ ] **Step 2: Escribir las pruebas del controlador**

`src/test/java/com/reparaciones/servidor/administracion/HorarioControllerTest.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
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
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;

import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/** /api/usuarios/{idUsu}/horario (1.11.0): solo ADMIN; leer, guardar (crear o sustituir) y borrar periodos, con su log. */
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
class HorarioControllerTest {

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;
    @MockBean UsuariosDAO usuariosDao;
    @MockBean HorarioDAO horarioDao;
    @MockBean LogDAO logDao;

    private static final LocalDate SEP = LocalDate.of(2026, 9, 1);
    private static final String CUERPO_MANANA = """
            {"taller":false,"dias":[{"dia":1,"entrada":"08:30","salida":"14:30"},{"dia":2,"entrada":"08:30","salida":"14:30"}]}""";

    private String token(Set<Rol> roles) {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", roles, null, 0));
    }
    private String admin() { return token(Set.of(Rol.ADMIN)); }

    private void tecnico(int idUsu, Integer idTec, Set<Rol> roles) {
        when(usuariosDao.estado(idUsu)).thenReturn(Optional.of(new UsuariosDAO.Estado(idUsu, "Técnico 3", roles, true, idTec)));
    }
    private static Horario manana() {
        Map<DayOfWeek, Horario.Franja> m = new java.util.EnumMap<>(DayOfWeek.class);
        for (int d = 1; d <= 5; d++) m.put(DayOfWeek.of(d), new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        return new Horario(m, true);
    }

    @Test void sinAdminEs403YNoTocaNada() throws Exception {
        for (String t : List.of(token(Set.of(Rol.TECNICO)), token(Set.of(Rol.LOGISTICA)), token(Set.of(Rol.TECNICO, Rol.LOGISTICA)))) {
            mvc.perform(get("/api/usuarios/5/horario").header("Authorization", t)).andExpect(status().isForbidden());
            mvc.perform(put("/api/usuarios/5/horario/2026-09-01").header("Authorization", t)
                    .contentType(MediaType.APPLICATION_JSON).content(CUERPO_MANANA)).andExpect(status().isForbidden());
            mvc.perform(delete("/api/usuarios/5/horario/2026-09-01").header("Authorization", t)).andExpect(status().isForbidden());
        }
        verifyNoInteractions(horarioDao, logDao);
    }

    @Test void leeLosPeriodosDelMasNuevoAlMasViejoConSuHasta() throws Exception {
        tecnico(5, 21, Set.of(Rol.TECNICO));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of(
                new Periodos.Periodo(SEP, manana()), new Periodos.Periodo(LocalDate.of(2026, 11, 1), Horario.TALLER))));
        mvc.perform(get("/api/usuarios/5/horario").header("Authorization", admin()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(2))
                .andExpect(jsonPath("$[0].desde").value("2026-11-01"))
                .andExpect(jsonPath("$[0].hasta").value(org.hamcrest.Matchers.nullValue()))
                .andExpect(jsonPath("$[0].taller").value(true))
                .andExpect(jsonPath("$[0].dias.length()").value(0))
                .andExpect(jsonPath("$[1].desde").value("2026-09-01"))
                .andExpect(jsonPath("$[1].hasta").value("2026-10-31"))
                .andExpect(jsonPath("$[1].dias[0].dia").value(1))
                .andExpect(jsonPath("$[1].dias[0].entrada").value("08:30"))
                .andExpect(jsonPath("$[1].dias[0].salida").value("14:30"));
    }

    @Test void sinFichaDeTecnicoLeeUnaListaVacia() throws Exception {
        tecnico(6, null, Set.of(Rol.LOGISTICA));
        mvc.perform(get("/api/usuarios/6/horario").header("Authorization", admin()))
                .andExpect(status().isOk()).andExpect(jsonPath("$.length()").value(0));
        verifyNoInteractions(horarioDao);
    }

    @Test void guardaUnPeriodoPropioYLoApuntaEnElLog() throws Exception {
        tecnico(5, 21, Set.of(Rol.TECNICO));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of()));
        mvc.perform(put("/api/usuarios/5/horario/2026-09-01").header("Authorization", admin())
                        .contentType(MediaType.APPLICATION_JSON).content(CUERPO_MANANA))
                .andExpect(status().isOk());
        verify(horarioDao).guardar(eq(21), eq(SEP), argThat(m -> m.size() == 2 && m.containsKey(DayOfWeek.TUESDAY)));
        verify(logDao).insertar(1, "CAMBIAR_HORARIO", "Técnico 3, desde el 01/09/2026: L–M 8:30–14:30 (antes: como el taller)");
    }

    @Test void comoElTallerGuardaSinDias() throws Exception {
        tecnico(5, 21, Set.of(Rol.TECNICO));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of(new Periodos.Periodo(SEP, manana()))));
        mvc.perform(put("/api/usuarios/5/horario/2026-11-01").header("Authorization", admin())
                        .contentType(MediaType.APPLICATION_JSON).content("{\"taller\":true,\"dias\":null}"))
                .andExpect(status().isOk());
        verify(horarioDao).guardar(21, LocalDate.of(2026, 11, 1), null);
        verify(logDao).insertar(1, "CAMBIAR_HORARIO", "Técnico 3, desde el 01/11/2026: como el taller (antes: L–V 8:30–14:30)");
    }

    @Test void losRechazos() throws Exception {
        tecnico(5, 21, Set.of(Rol.TECNICO));
        mvc.perform(put("/api/usuarios/5/horario/2026-13-01").header("Authorization", admin())
                .contentType(MediaType.APPLICATION_JSON).content(CUERPO_MANANA)).andExpect(status().isUnprocessableEntity());
        mvc.perform(put("/api/usuarios/5/horario/2026-09-01").header("Authorization", admin())
                .contentType(MediaType.APPLICATION_JSON).content("{\"taller\":false,\"dias\":[]}")).andExpect(status().isUnprocessableEntity());
        when(usuariosDao.estado(9)).thenReturn(Optional.empty());
        mvc.perform(put("/api/usuarios/9/horario/2026-09-01").header("Authorization", admin())
                .contentType(MediaType.APPLICATION_JSON).content(CUERPO_MANANA)).andExpect(status().isNotFound());
        tecnico(6, null, Set.of(Rol.LOGISTICA));
        mvc.perform(put("/api/usuarios/6/horario/2026-09-01").header("Authorization", admin())
                .contentType(MediaType.APPLICATION_JSON).content(CUERPO_MANANA)).andExpect(status().isConflict());
        tecnico(7, 23, Set.of(Rol.LOGISTICA));   // ficha de técnico pero ya sin el rol
        mvc.perform(put("/api/usuarios/7/horario/2026-09-01").header("Authorization", admin())
                .contentType(MediaType.APPLICATION_JSON).content(CUERPO_MANANA)).andExpect(status().isConflict());
        verify(horarioDao, never()).guardar(anyInt(), any(), any());
        verifyNoInteractions(logDao);
    }

    @Test void borraUnPeriodoYSiNoExisteEs404() throws Exception {
        tecnico(5, 21, Set.of(Rol.TECNICO));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of(new Periodos.Periodo(SEP, manana()))));
        when(horarioDao.borrar(21, SEP)).thenReturn(true);
        mvc.perform(delete("/api/usuarios/5/horario/2026-09-01").header("Authorization", admin())).andExpect(status().isNoContent());
        verify(logDao).insertar(1, "BORRAR_HORARIO", "Técnico 3: borrado el periodo desde el 01/09/2026 (L–V 8:30–14:30)");
        mvc.perform(delete("/api/usuarios/5/horario/2026-10-01").header("Authorization", admin())).andExpect(status().isNotFound());
    }
}
```

- [ ] **Step 3: Ver que fallan**

Run: `mvn -q test -Dtest='ValidacionHorarioTest,HorarioControllerTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 4: Implementar los DTO y la validación**

`DiaHorario.java`:

```java
package com.reparaciones.servidor.administracion;

/** Un día de un horario propio (1.11.0): 1 = lunes … 7 = domingo, horas en "HH:mm". */
public record DiaHorario(int dia, String entrada, String salida) {}
```

`PeriodoHorario.java`:

```java
package com.reparaciones.servidor.administracion;

import io.swagger.v3.oas.annotations.media.Schema;

import java.time.LocalDate;
import java.util.List;

/** Un periodo de horario de un técnico (1.11.0): desde qué día, hasta cuándo (deducido; null en el último), si es «como
 *  el taller» y, si no, sus días. */
public record PeriodoHorario(LocalDate desde, @Schema(nullable = true) LocalDate hasta, boolean taller, List<DiaHorario> dias) {}
```

`ValidacionHorario.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.controller.ValidacionUsuarios;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.EnumMap;
import java.util.List;
import java.util.Map;

/** Validación del horario de Gestión › Usuarios (1.11.0) y sus textos (API y log). Puro. */
final class ValidacionHorario {

    private ValidacionHorario() {}

    static final String MSG_FECHA = "Fecha no válida: usa aaaa-mm-dd.";
    static final String MSG_SIN_DIAS = "Marca al menos un día de trabajo, o elige «Como el taller».";
    static final String MSG_DIA = "Día de la semana no válido.";
    static final String MSG_DIA_REPETIDO = "Hay un día repetido.";
    static final String MSG_HORA = "Hora no válida: usa HH:mm.";
    static final String MSG_NO_TECNICO = "Solo los técnicos tienen horario.";
    static final String MSG_SIN_PERIODO = "Ese periodo ya no existe.";

    private static final String[] NOMBRES = {"Lunes", "Martes", "Miércoles", "Jueves", "Viernes", "Sábado", "Domingo"};
    private static final String[] CORTOS = {"L", "M", "X", "J", "V", "S", "D"};
    private static final DateTimeFormatter HH_MM = DateTimeFormatter.ofPattern("HH:mm");
    private static final DateTimeFormatter H_MM = DateTimeFormatter.ofPattern("H:mm");
    static final DateTimeFormatter DD_MM_AAAA = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    static LocalDate fecha(String texto) {
        try {
            return LocalDate.parse(texto);
        } catch (DateTimeParseException | NullPointerException e) {
            throw ValidacionUsuarios.regla(MSG_FECHA);
        }
    }

    static Map<DayOfWeek, Horario.Franja> dias(List<DiaHorario> dias) {
        if (dias == null || dias.isEmpty()) throw ValidacionUsuarios.regla(MSG_SIN_DIAS);
        Map<DayOfWeek, Horario.Franja> m = new EnumMap<>(DayOfWeek.class);
        for (DiaHorario d : dias) {
            if (d == null || d.dia() < 1 || d.dia() > 7) throw ValidacionUsuarios.regla(MSG_DIA);
            DayOfWeek dia = DayOfWeek.of(d.dia());
            if (m.containsKey(dia)) throw ValidacionUsuarios.regla(MSG_DIA_REPETIDO);
            LocalTime entrada = hora(d.entrada());
            LocalTime salida = hora(d.salida());
            if (!salida.isAfter(entrada))
                throw ValidacionUsuarios.regla("La salida tiene que ser posterior a la entrada: " + NOMBRES[d.dia() - 1] + ".");
            m.put(dia, new Horario.Franja(entrada, salida));
        }
        return m;
    }

    private static LocalTime hora(String texto) {
        if (texto == null || !texto.matches("\\d{2}:\\d{2}")) throw ValidacionUsuarios.regla(MSG_HORA);
        try {
            return LocalTime.parse(texto, HH_MM);
        } catch (DateTimeParseException e) {
            throw ValidacionUsuarios.regla(MSG_HORA);
        }
    }

    /** Días de un horario para la API, de lunes a domingo; vacío en el del taller. */
    static List<DiaHorario> diasDe(Horario h) {
        if (!h.propio()) return List.of();
        List<DiaHorario> out = new ArrayList<>();
        new EnumMap<>(h.dias()).forEach((dia, f) ->
                out.add(new DiaHorario(dia.getValue(), f.entrada().format(HH_MM), f.salida().format(HH_MM))));
        return out;
    }

    /** Los periodos para la API, del más nuevo al más viejo. */
    static List<PeriodoHorario> lista(Periodos periodos) {
        List<PeriodoHorario> out = new ArrayList<>();
        for (Periodos.Periodo p : periodos.lista())
            out.add(0, new PeriodoHorario(p.desde(), periodos.hasta(p), !p.horario().propio(), diasDe(p.horario())));
        return out;
    }

    /** «como el taller» o los días agrupados por franjas seguidas: «L–M 8:30–14:30 · X 8:30–13:00 · J–V 8:30–14:30». */
    static String texto(Horario h) {
        if (!h.propio()) return "como el taller";
        List<String> grupos = new ArrayList<>();
        int ini = -1;
        Horario.Franja actual = null;
        for (int i = 0; i <= 7; i++) {
            Horario.Franja f = i < 7 ? h.franjaDe(DayOfWeek.of(i + 1)) : null;
            if (actual != null && (f == null || !f.equals(actual))) {
                String rango = ini == i - 1 ? CORTOS[ini] : CORTOS[ini] + "–" + CORTOS[i - 1];
                grupos.add(rango + " " + actual.entrada().format(H_MM) + "–" + actual.salida().format(H_MM));
                actual = null;
            }
            if (f != null && actual == null) { actual = f; ini = i; }
        }
        return String.join(" · ", grupos);
    }
}
```

- [ ] **Step 5: Implementar el controlador**

`HorarioController.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.List;
import java.util.Map;

/**
 * Horario de un técnico en Gestión › Usuarios (spec 2026-12-15-horario-por-tecnico). Solo ADMIN. Periodos con fecha
 * «desde»: guardar con un «desde» que ya existe lo sustituye (por eso no lleva clave de reintento: repetir deja lo mismo).
 * Cada cambio queda en el registro de actividad.
 */
@RestController
@RequestMapping("/api/usuarios/{idUsu}/horario")
@PreAuthorize("hasRole('ADMIN')")
public class HorarioController {

    /** Cuerpo del PUT: {@code taller = true} = como el taller (los días se ignoran). */
    public record GuardarPeriodoRequest(boolean taller, @Schema(nullable = true) List<DiaHorario> dias) {}

    private final UsuariosDAO usuariosDao;
    private final HorarioDAO horarioDao;
    private final LogDAO logDao;

    public HorarioController(UsuariosDAO usuariosDao, HorarioDAO horarioDao, LogDAO logDao) {
        this.usuariosDao = usuariosDao;
        this.horarioDao = horarioDao;
        this.logDao = logDao;
    }

    @GetMapping
    @ApiResponses({
        @ApiResponse(responseCode = "200"),
        @ApiResponse(responseCode = "404", content = @Content)
    })
    public List<PeriodoHorario> leer(@PathVariable int idUsu) {
        UsuariosDAO.Estado e = exigir(idUsu);
        return e.idTec() == null ? List.of() : ValidacionHorario.lista(horarioDao.periodos(e.idTec()));
    }

    @PutMapping("/{desde}")
    @ApiResponses({
        @ApiResponse(responseCode = "200"),
        @ApiResponse(responseCode = "404", content = @Content),
        @ApiResponse(responseCode = "409", content = @Content),
        @ApiResponse(responseCode = "422", content = @Content)
    })
    public List<PeriodoHorario> guardar(@PathVariable int idUsu, @PathVariable String desde,
                                        @RequestBody GuardarPeriodoRequest req,
                                        @AuthenticationPrincipal UsuarioPrincipal principal) {
        LocalDate fecha = ValidacionHorario.fecha(desde);
        Map<DayOfWeek, Horario.Franja> dias = req.taller() ? null : ValidacionHorario.dias(req.dias());
        UsuariosDAO.Estado e = exigir(idUsu);
        if (e.idTec() == null || !e.marcados().contains(Rol.TECNICO))
            throw new ResponseStatusException(HttpStatus.CONFLICT, ValidacionHorario.MSG_NO_TECNICO);
        Horario antes = horarioDao.periodos(e.idTec()).en(fecha);
        horarioDao.guardar(e.idTec(), fecha, dias);
        Horario nuevo = dias == null ? Horario.TALLER : new Horario(dias, true);
        logDao.insertar(principal.getIdUsu(), "CAMBIAR_HORARIO", e.nombre() + ", desde el " + fecha.format(ValidacionHorario.DD_MM_AAAA)
                + ": " + ValidacionHorario.texto(nuevo) + " (antes: " + ValidacionHorario.texto(antes) + ")");
        return ValidacionHorario.lista(horarioDao.periodos(e.idTec()));
    }

    @DeleteMapping("/{desde}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({
        @ApiResponse(responseCode = "204", content = @Content),
        @ApiResponse(responseCode = "404", content = @Content),
        @ApiResponse(responseCode = "422", content = @Content)
    })
    public void borrar(@PathVariable int idUsu, @PathVariable String desde,
                       @AuthenticationPrincipal UsuarioPrincipal principal) {
        LocalDate fecha = ValidacionHorario.fecha(desde);
        UsuariosDAO.Estado e = exigir(idUsu);
        if (e.idTec() == null) throw new ResponseStatusException(HttpStatus.NOT_FOUND, ValidacionHorario.MSG_SIN_PERIODO);
        Periodos periodos = horarioDao.periodos(e.idTec());
        Periodos.Periodo borrado = periodos.lista().stream().filter(p -> p.desde().equals(fecha)).findFirst()
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, ValidacionHorario.MSG_SIN_PERIODO));
        if (!horarioDao.borrar(e.idTec(), fecha))
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, ValidacionHorario.MSG_SIN_PERIODO);
        logDao.insertar(principal.getIdUsu(), "BORRAR_HORARIO", e.nombre() + ": borrado el periodo desde el "
                + fecha.format(ValidacionHorario.DD_MM_AAAA) + " (" + ValidacionHorario.texto(borrado.horario()) + ")");
    }

    private UsuariosDAO.Estado exigir(int idUsu) {
        return usuariosDao.estado(idUsu)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, UsuariosController.MSG_NO_ENCONTRADO));
    }
}
```

- [ ] **Step 6: El horario de hoy en la lista de usuarios**

`UsuarioVista.java`:

```java
/** Una persona en Gestión › Usuarios (1.4.0): sus roles marcados (ADMIN sin la LOGISTICA que incluye) y, si tiene ficha
 *  de técnico, sus marcas de glass y estadísticas. Desde la 1.11.0, si hoy tiene un horario propio, desde cuándo y sus
 *  días (dos campos sueltos y no un objeto: un $ref no puede ser nulo en el contrato OpenAPI 3.0). */
public record UsuarioVista(int idUsu, String nombre, String nombreUsuario, List<String> roles, boolean activo,
                           @Schema(nullable = true) Integer idTec,
                           @Schema(nullable = true) Boolean esGlass,
                           @Schema(nullable = true) Boolean esEstadistica,
                           @Schema(nullable = true) java.time.LocalDate horarioDesde,
                           @Schema(nullable = true) List<DiaHorario> horarioDias) {

    /** La misma persona con su horario propio vigente hoy. */
    public UsuarioVista conHorario(java.time.LocalDate desde, List<DiaHorario> dias) {
        return new UsuarioVista(idUsu, nombre, nombreUsuario, roles, activo, idTec, esGlass, esEstadistica, desde, dias);
    }
}
```

`UsuariosDAO.listar()`: añadir `, null, null` al final del `new UsuarioVista(...)`.

`UsuariosController`: añadir `HorarioDAO horarioDao` como último parámetro del constructor (campo `private final HorarioDAO horarioDao;`) y cambiar `listar()`:

```java
    @GetMapping
    public List<UsuarioVista> listar() {
        Map<Integer, com.reparaciones.servidor.util.Periodos> periodos = horarioDao.todos();
        java.time.LocalDate hoy = java.time.LocalDate.now(com.reparaciones.servidor.util.Jornada.MADRID);
        return dao.listar().stream().map(u -> {
            if (u.idTec() == null || !periodos.containsKey(u.idTec())) return u;
            return periodos.get(u.idTec()).vigente(hoy)
                    .filter(p -> p.horario().propio())
                    .map(p -> u.conHorario(p.desde(), ValidacionHorario.diasDe(p.horario())))
                    .orElse(u);
        }).toList();
    }
```

`UsuariosControllerTest.java:53`: pasar también un `mock(HorarioDAO.class)` (crear el campo `private final HorarioDAO horarioDao = mock(HorarioDAO.class);` junto a los otros mocks):

```java
            new UsuariosController(dao, usuarioDao, reparacionDao, logDao, idempotencia, estado, encoder, horarioDao);
```

Y en `RolesUsuariosTest` (lista como admin) añadir `@MockBean com.reparaciones.servidor.dao.HorarioDAO horarioDao;` para que `listar` no vaya a la base.

- [ ] **Step 7: El contrato OpenAPI**

En `OpenApiContractTest`, en una prueba nueva junto a las demás (mismo patrón que `elContratoPublicaLosOtrosEnBloques`):

```java
    /** 1.11.0: horario por técnico. */
    @Test void elContratoPublicaElHorario() throws Exception {
        String token = jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", "ADMIN", null));
        var res = mvc.perform(get("/v3/api-docs").header("Authorization", "Bearer " + token)).andReturn().getResponse();
        assertEquals(200, res.getStatus());
        JsonNode doc = JSON.readTree(res.getContentAsString());
        JsonNode paths = doc.get("paths");
        JsonNode esquemas = doc.path("components").path("schemas");

        assertTrue(paths.path("/api/usuarios/{idUsu}/horario").has("get"), "falta GET …/horario");
        assertTrue(paths.path("/api/usuarios/{idUsu}/horario/{desde}").has("put"), "falta PUT …/horario/{desde}");
        assertTrue(paths.path("/api/usuarios/{idUsu}/horario/{desde}").has("delete"), "falta DELETE …/horario/{desde}");
        assertNullable(esquemas, "UsuarioVista", "horarioDesde", "horarioDias");
        assertNullable(esquemas, "PeriodoHorario", "hasta");
        assertNoNullable(esquemas, "PeriodoHorario", "desde", "taller", "dias");
        assertNoNullable(esquemas, "CargaTecnicosRespuestaFilaCarga", "horasHoy", "horarioPropio");
    }
```

- [ ] **Step 8: Ver que pasan, y la suite entera**

Run: `mvn -q test -Dtest='ValidacionHorarioTest,HorarioControllerTest,RolesUsuariosTest,UsuariosControllerTest,OpenApiContractTest' 2>&1 | tail -15`
Expected: BUILD SUCCESS. Si `assertNullable` falla para `horarioDias` (lista de `$ref`), mirar cómo publica springdoc las listas nulas en `target/openapi.json` y ajustar la anotación a `@ArraySchema(schema = @Schema(implementation = DiaHorario.class), arraySchema = @Schema(nullable = true))`.

Run: `mvn -q test 2>&1 | tail -8`
Expected: BUILD SUCCESS.

- [ ] **Step 9: Commit**

```bash
git add src/main/java src/test/java
git commit -m "feat(usuarios): GET/PUT/DELETE del horario de un tecnico por periodos y su horario de hoy en la lista (1.11.0)"
```

---

### Task 7: Web — contrato, tipos y `horario.ts`

**Files:**
- Modify: `api/openapi.json`, `src/shared/api/schema.d.ts` (generados), `src/shared/api/client.ts`
- Modify (fixtures que el `typecheck` marque): `src/modules/taller/test/fabrica.ts:145`, `tests/local/apiFalsa.ts:16`, `src/modules/gestion/api.test.tsx:13-14`, `src/modules/gestion/logs/LogsPage.test.tsx:23`, `src/modules/gestion/usuarios/UsuariosPage.test.tsx:13-14`, `src/modules/gestion/usuarios/validacion.test.ts:9-10`, `src/modules/gestion/usuarios/columnas.test.tsx:9-10`
- Create: `src/modules/gestion/usuarios/horario.ts`
- Test: `src/modules/gestion/usuarios/horario.test.ts`

**Interfaces:**
- Consumes: el contrato de las Tasks 5 y 6.
- Produces (tipos en `client.ts`): `DiaHorario`, `PeriodoHorario`. Produces (`horario.ts`):
  - `type Franja = { entrada: string; salida: string }`, `type DiasEditor = (Franja | null)[]` (7, índice 0 = lunes)
  - `NOMBRES_DIA`, `CORTO_DIA`, `HORARIO_TALLER: DiasEditor`, `HORAS_SEMANA_TALLER = 40`
  - `horasDia(f: Franja | null): number`, `horasSemana(d: DiasEditor): number`, `fmtHoras(h: number): string` («6 h», «6,5 h»)
  - `fmtFecha(iso: string): string` («01/09/2026»), `diaAntes(iso: string): string`, `hoyIso(): string`
  - `diasDeApi(dias: DiaHorario[] | null | undefined): DiasEditor`, `diasParaApi(d: DiasEditor): DiaHorario[]`
  - `resumenDias(d: DiasEditor): string`, `etiquetaHorario(d: DiasEditor): string`
  - `periodoEn(periodos: PeriodoHorario[], fecha: string): PeriodoHorario | null`
  - `errorHorario(e: { desde: string; propio: boolean; dias: DiasEditor }): string | null`

- [ ] **Step 1: Regenerar el contrato y los tipos**

```bash
cd /c/Users/dev/Documents/wt/servidor-horario-tecnico && mvn -q test -Dtest=OpenApiContractTest
cp target/openapi.json /c/Users/dev/Documents/wt/web-horario-tecnico/api/openapi.json
cd /c/Users/dev/Documents/wt/web-horario-tecnico && npm run api:types:offline
grep -n "horarioDias\|horasHoy\|PeriodoHorario: {" src/shared/api/schema.d.ts | head
```
Expected: los tres aparecen en `schema.d.ts`.

En `src/shared/api/client.ts`, junto a `UsuarioVista`:

```ts
export type DiaHorario = components['schemas']['DiaHorario']
export type PeriodoHorario = components['schemas']['PeriodoHorario']
```

- [ ] **Step 2: Arreglar los fixtures**

Run: `npm run typecheck 2>&1 | grep -E "error TS" | head -20`
Expected: errores de propiedades que faltan en los fixtures listados arriba. En cada `UsuarioVista` de prueba añadir `horarioDesde: null, horarioDias: null`; en cada `FilaCarga` de prueba añadir `horasHoy: 9, horarioPropio: false`. Volver a correr hasta que no quede ninguno.

- [ ] **Step 3: Escribir las pruebas de `horario.ts`**

`src/modules/gestion/usuarios/horario.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import type { PeriodoHorario } from '@/shared/api/client'
import {
  HORARIO_TALLER, diaAntes, diasDeApi, diasParaApi, errorHorario, etiquetaHorario, fmtFecha, fmtHoras, horasDia, horasSemana,
  periodoEn, resumenDias, type DiasEditor,
} from './horario'

const M = { entrada: '08:30', salida: '14:30' }
const MANANA: DiasEditor = [M, M, M, M, M, null, null]

describe('horario (1.11.0)', () => {
  it('horas del día: salida − entrada, y media hora menos si pasa de 6 h', () => {
    expect(horasDia({ entrada: '08:30', salida: '18:00' })).toBe(9)
    expect(horasDia({ entrada: '08:30', salida: '17:00' })).toBe(8)
    expect(horasDia({ entrada: '08:30', salida: '14:30' })).toBe(6)
    expect(horasDia({ entrada: '08:00', salida: '15:00' })).toBe(6.5)
    expect(horasDia({ entrada: '14:30', salida: '08:30' })).toBe(0)
    expect(horasDia(null)).toBe(0)
    expect(horasSemana(HORARIO_TALLER)).toBe(40)
    expect(horasSemana(MANANA)).toBe(30)
    expect(fmtHoras(6)).toBe('6 h')
    expect(fmtHoras(36.5)).toBe('36,5 h')
  })
  it('etiqueta: días seguidos con la misma franja → «L–V 8:30–14:30»; si no, horas de la semana', () => {
    expect(etiquetaHorario(MANANA)).toBe('L–V 8:30–14:30')
    expect(etiquetaHorario([null, null, M, null, null, null, null])).toBe('X 8:30–14:30')
    expect(etiquetaHorario([M, null, M, null, null, null, null])).toBe('Horario propio · 12 h')
  })
  it('resumen por franjas seguidas', () => {
    const X = { entrada: '08:30', salida: '13:00' }
    expect(resumenDias([M, M, X, M, M, null, null])).toBe('L–M 8:30–14:30 · X 8:30–13:00 · J–V 8:30–14:30')
  })
  it('fechas', () => {
    expect(fmtFecha('2026-09-01')).toBe('01/09/2026')
    expect(diaAntes('2026-11-01')).toBe('2026-10-31')
    expect(diaAntes('2027-01-01')).toBe('2026-12-31')
  })
  it('de la API y a la API', () => {
    const api = [{ dia: 1, entrada: '08:30', salida: '14:30' }, { dia: 5, entrada: '08:30', salida: '14:30' }]
    const d = diasDeApi(api)
    expect(d).toEqual([M, null, null, null, M, null, null])
    expect(diasParaApi(d)).toEqual(api)
    expect(diasDeApi(null)).toEqual([null, null, null, null, null, null, null])
  })
  it('el periodo de una fecha: el de «desde» más reciente que no la pase', () => {
    const ps: PeriodoHorario[] = [
      { desde: '2026-11-01', hasta: null, taller: true, dias: [] },
      { desde: '2026-09-01', hasta: '2026-10-31', taller: false, dias: [] },
    ]
    expect(periodoEn(ps, '2026-08-31')).toBeNull()
    expect(periodoEn(ps, '2026-09-01')?.desde).toBe('2026-09-01')
    expect(periodoEn(ps, '2026-12-15')?.desde).toBe('2026-11-01')
  })
  it('errores del editor', () => {
    expect(errorHorario({ desde: '', propio: false, dias: HORARIO_TALLER })).toBe('Pon desde qué día vale.')
    expect(errorHorario({ desde: '2026-12-15', propio: false, dias: [] })).toBeNull()
    expect(errorHorario({ desde: '2026-12-15', propio: true, dias: [null, null, null, null, null, null, null] }))
      .toBe('Marca al menos un día de trabajo, o elige «Como el taller».')
    expect(errorHorario({ desde: '2026-12-15', propio: true, dias: [M, { entrada: '14:30', salida: '08:00' }, null, null, null, null, null] }))
      .toBe('La salida tiene que ser posterior a la entrada: Martes.')
    expect(errorHorario({ desde: '2026-12-15', propio: true, dias: MANANA })).toBeNull()
  })
})
```

- [ ] **Step 4: Ver que fallan**

Run: `npx vitest run src/modules/gestion/usuarios/horario.test.ts`
Expected: FAIL (no existe `./horario`).

- [ ] **Step 5: Implementar `horario.ts`**

```ts
import type { DiaHorario, PeriodoHorario } from '@/shared/api/client'

/**
 * Horario por técnico (1.11.0, spec 2026-12-15-horario-por-tecnico): lo puro del diálogo de Usuarios. Las horas de un día
 * son salida − entrada, menos media hora de comida si pasa de 6 h (la misma regla que el servidor, que es quien manda).
 */
export type Franja = { entrada: string; salida: string }
/** Los 7 días, índice 0 = lunes; null = no trabaja. */
export type DiasEditor = (Franja | null)[]

export const NOMBRES_DIA = ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado', 'Domingo'] as const
export const CORTO_DIA = ['L', 'M', 'X', 'J', 'V', 'S', 'D'] as const
/** Copia del horario del taller para pintar el editor (la fuente es Horario.TALLER del servidor). */
export const HORARIO_TALLER: DiasEditor = [
  { entrada: '08:30', salida: '18:00' }, { entrada: '08:30', salida: '18:00' },
  { entrada: '08:30', salida: '17:00' }, { entrada: '08:30', salida: '17:00' },
  { entrada: '08:30', salida: '14:30' }, null, null,
]
export const HORAS_SEMANA_TALLER = 40
/** Franja con la que sale un día de fin de semana al marcarlo. */
export const FRANJA_FIN_DE_SEMANA: Franja = { entrada: '08:30', salida: '14:30' }

const aMin = (hhmm: string) => {
  const [h, m] = hhmm.split(':').map(Number)
  return h * 60 + m
}

export function horasDia(f: Franja | null): number {
  if (!f) return 0
  const span = aMin(f.salida) - aMin(f.entrada)
  if (span <= 0) return 0
  return (span > 360 ? span - 30 : span) / 60
}

export const horasSemana = (d: DiasEditor) => d.reduce((s, f) => s + horasDia(f), 0)

export const fmtHoras = (h: number) => `${Number.isInteger(h) ? h : h.toFixed(1).replace('.', ',')} h`
const fmtHora = (hhmm: string) => hhmm.replace(/^0/, '')

export function fmtFecha(iso: string): string {
  const [a, m, d] = iso.split('-')
  return `${d}/${m}/${a}`
}

export function diaAntes(iso: string): string {
  const f = new Date(`${iso}T00:00:00Z`)
  f.setUTCDate(f.getUTCDate() - 1)
  return f.toISOString().slice(0, 10)
}

/** Hoy en la hora del navegador (el del taller), como «aaaa-mm-dd». */
export function hoyIso(): string {
  const f = new Date()
  return `${f.getFullYear()}-${String(f.getMonth() + 1).padStart(2, '0')}-${String(f.getDate()).padStart(2, '0')}`
}

export function diasDeApi(dias: DiaHorario[] | null | undefined): DiasEditor {
  const out: DiasEditor = [null, null, null, null, null, null, null]
  for (const d of dias ?? []) out[d.dia - 1] = { entrada: d.entrada, salida: d.salida }
  return out
}

export function diasParaApi(d: DiasEditor): DiaHorario[] {
  return d.flatMap((f, i) => (f ? [{ dia: i + 1, entrada: f.entrada, salida: f.salida }] : []))
}

/** Días agrupados por franjas seguidas: «L–M 8:30–18:00 · X 8:30–13:00 · J 8:30–17:00 · V 8:30–14:30». */
export function resumenDias(d: DiasEditor): string {
  const grupos: { ini: number; fin: number; f: Franja }[] = []
  d.forEach((f, i) => {
    if (!f) return
    const g = grupos[grupos.length - 1]
    if (g && g.fin === i - 1 && g.f.entrada === f.entrada && g.f.salida === f.salida) g.fin = i
    else grupos.push({ ini: i, fin: i, f })
  })
  return grupos
    .map((g) => `${g.ini === g.fin ? CORTO_DIA[g.ini] : `${CORTO_DIA[g.ini]}–${CORTO_DIA[g.fin]}`} ${fmtHora(g.f.entrada)}–${fmtHora(g.f.salida)}`)
    .join(' · ')
}

/** Etiqueta de la tabla: si todos los días que trabaja son seguidos y con la misma franja, el resumen; si no, las horas. */
export function etiquetaHorario(d: DiasEditor): string {
  const resumen = resumenDias(d)
  return resumen.includes(' · ') ? `Horario propio · ${fmtHoras(horasSemana(d))}` : resumen
}

/** El periodo que vale en esa fecha (la lista viene del más nuevo al más viejo, pero no hace falta que lo esté). */
export function periodoEn(periodos: PeriodoHorario[], fecha: string): PeriodoHorario | null {
  return periodos.filter((p) => p.desde <= fecha).sort((a, b) => b.desde.localeCompare(a.desde))[0] ?? null
}

export function errorHorario({ desde, propio, dias }: { desde: string; propio: boolean; dias: DiasEditor }): string | null {
  if (!desde) return 'Pon desde qué día vale.'
  if (!propio) return null
  if (dias.every((f) => f === null)) return 'Marca al menos un día de trabajo, o elige «Como el taller».'
  const mal = dias.flatMap((f, i) => (f && aMin(f.salida) <= aMin(f.entrada) ? [NOMBRES_DIA[i]] : []))
  if (mal.length > 0) return `La salida tiene que ser posterior a la entrada: ${mal.join(', ')}.`
  return null
}
```

- [ ] **Step 6: Ver que pasan, y el typecheck**

Run: `npx vitest run src/modules/gestion/usuarios/horario.test.ts && npm run typecheck`
Expected: PASS y sin errores de tipos.

- [ ] **Step 7: Commit**

```bash
git add api/openapi.json src/shared/api tests/local src/modules
git commit -m "feat(usuarios): contrato del horario por tecnico y horario.ts (horas, etiquetas, fechas, validacion) (1.11.0)"
```

---

### Task 8: Web — hooks de la API

**Files:**
- Modify: `src/modules/gestion/usuarios/api.ts`
- Test: `src/modules/gestion/usuarios/api.test.tsx`

**Interfaces:**
- Consumes: `api` de `@/shared/api/client`, `CLAVE_USUARIOS` de `../api`, `useRecargaUsuarios` (ya en `api.ts`), tipos de la Task 7.
- Produces:
  - `claveHorario(idUsu: number)` = `['usuarios', 'horario', idUsu]`
  - `usePeriodosHorario(idUsu: number): UseQueryResult<PeriodoHorario[]>`
  - `useGuardarPeriodo(): UseMutationResult<PeriodoHorario[], Error, { idUsu: number; desde: string; taller: boolean; dias: DiaHorario[] | null }>`
  - `useBorrarPeriodo(): UseMutationResult<void, Error, { idUsu: number; desde: string }>`

- [ ] **Step 1: Escribir las pruebas** (añadir al `describe` de `api.test.tsx`; usa sus `registrar`, `envoltorio`, `caducadas` y `RECARGADAS`; importar `useGuardarPeriodo`, `useBorrarPeriodo`, `usePeriodosHorario` de `./api` y `waitFor` de `@testing-library/react`)

```tsx
  it('usePeriodosHorario: GET /api/usuarios/{idUsu}/horario', async () => {
    const peticiones = registrar('*/api/usuarios/5/horario', () => HttpResponse.json([{ desde: '2026-09-01', hasta: null, taller: false, dias: [] }]))
    const { wrapper } = envoltorio()
    const { result } = renderHook(() => usePeriodosHorario(5), { wrapper })
    await waitFor(() => expect(result.current.isSuccess).toBe(true))
    expect(result.current.data?.[0].desde).toBe('2026-09-01')
    expect(peticiones.map((p) => `${p.metodo} ${p.ruta}`)).toEqual(['GET /api/usuarios/5/horario'])
  })
  it('useGuardarPeriodo: PUT …/horario/{desde} con { taller, dias } y recarga usuarios y técnicos', async () => {
    const peticiones = registrar('*/api/usuarios/5/horario/2026-09-01', () => HttpResponse.json([]))
    const { qc, wrapper } = envoltorio()
    const { result } = renderHook(() => useGuardarPeriodo(), { wrapper })
    await result.current.mutateAsync({ idUsu: 5, desde: '2026-09-01', taller: false, dias: [{ dia: 1, entrada: '08:30', salida: '14:30' }] })
    expect(peticiones).toEqual([{
      metodo: 'PUT', ruta: '/api/usuarios/5/horario/2026-09-01', query: '', clave: undefined,
      cuerpo: { taller: false, dias: [{ dia: 1, entrada: '08:30', salida: '14:30' }] },
    }])
    expect(caducadas(qc)).toEqual(RECARGADAS)
  })
  it('useBorrarPeriodo: DELETE …/horario/{desde} y recarga', async () => {
    const peticiones = registrar('*/api/usuarios/5/horario/2026-09-01')
    const { qc, wrapper } = envoltorio()
    const { result } = renderHook(() => useBorrarPeriodo(), { wrapper })
    await result.current.mutateAsync({ idUsu: 5, desde: '2026-09-01' })
    expect(peticiones.map((p) => `${p.metodo} ${p.ruta}`)).toEqual(['DELETE /api/usuarios/5/horario/2026-09-01'])
    expect(caducadas(qc)).toEqual(RECARGADAS)
  })
```

- [ ] **Step 2: Ver que fallan**

Run: `npx vitest run src/modules/gestion/usuarios/api.test.tsx`
Expected: FAIL (no existen los hooks).

- [ ] **Step 3: Implementar** (en `api.ts`; añadir `useQuery`, `UseQueryResult` al import de react-query y `DiaHorario`, `PeriodoHorario` al de `client`)

```ts
/** Periodos del horario de un técnico (1.11.0). Cuelga de CLAVE_USUARIOS: cualquier escritura de la página la recarga. */
export const claveHorario = (idUsu: number) => [...CLAVE_USUARIOS, 'horario', idUsu] as const

export function usePeriodosHorario(idUsu: number): UseQueryResult<PeriodoHorario[]> {
  return useQuery({
    queryKey: claveHorario(idUsu),
    queryFn: async () => {
      const { data } = await api.GET('/api/usuarios/{idUsu}/horario', { params: { path: { idUsu } } })
      return data ?? []
    },
    meta: { silenciarError: true },
  })
}

type GuardarPeriodo = { idUsu: number; desde: string; taller: boolean; dias: DiaHorario[] | null }

/** Crea o sustituye el periodo de ese «desde». Sin Idempotency-Key: repetirlo deja lo mismo. */
export function useGuardarPeriodo(): UseMutationResult<PeriodoHorario[], Error, GuardarPeriodo> {
  const recargar = useRecargaUsuarios()
  return useMutation({
    mutationFn: async ({ idUsu, desde, taller, dias }: GuardarPeriodo) => {
      const { data } = await api.PUT('/api/usuarios/{idUsu}/horario/{desde}', {
        params: { path: { idUsu, desde } }, body: { taller, dias },
      })
      return data ?? []
    },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}

export function useBorrarPeriodo(): UseMutationResult<void, Error, { idUsu: number; desde: string }> {
  const recargar = useRecargaUsuarios()
  return useMutation({
    mutationFn: async ({ idUsu, desde }: { idUsu: number; desde: string }) => {
      await api.DELETE('/api/usuarios/{idUsu}/horario/{desde}', { params: { path: { idUsu, desde } } })
    },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}
```

- [ ] **Step 4: Ver que pasan**

Run: `npx vitest run src/modules/gestion/usuarios/api.test.tsx && npm run typecheck`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/modules/gestion/usuarios/api.ts src/modules/gestion/usuarios/api.test.tsx
git commit -m "feat(usuarios): hooks para leer, guardar y borrar periodos de horario (1.11.0)"
```

---

### Task 9: Web — `HorarioDialog`

**Files:**
- Create: `src/modules/gestion/usuarios/HorarioDialog.tsx`
- Test: `src/modules/gestion/usuarios/HorarioDialog.test.tsx`

**Interfaces:**
- Consumes: hooks de la Task 8; `horario.ts` (Task 7); `mensajeInline` de `./errores`; `Dialog*` de `@/shared/ui/dialog`; `Button` de `@/shared/ui/button`.
- Produces: `HorarioDialog({ usuario: UsuarioVista | null; onCerrar: () => void; hoy?: string })` (`hoy` solo para las pruebas; por defecto `hoyIso()`).

Comportamiento (calco del prototipo):
- Título «Horario de {nombre}», descripción «{nombreUsuario} · se usa para su carga de trabajo, el reparto automático de glass y las estadísticas».
- **Editor**: arranca con `desde = hoy` y el horario de hoy de la fila (`horarioDias` → propio; null → taller). Encabezado «Nuevo periodo» o «Editando el periodo desde el dd/mm/aaaa» (si `desde` coincide con un periodo). Al lado de «Desde»: «El horario de antes vale hasta el dd/mm/aaaa.» o «Guardar sustituye este periodo.».
- Botones `aria-pressed` «Como el taller» / «Horario propio». Con taller: la nota «Horario del taller: L–M 8:30–18:00 (9 h), X–J 8:30–17:00 (8 h), V 8:30–14:30 (6 h). 40 h a la semana. Si el taller cambia de horario, este técnico cambia con él.».
- Con propio: 7 filas `role="group"` con casilla «Trabaja el lunes» (etiqueta accesible), entradas `type="time"` `step={900}` con etiquetas «Entrada del lunes» / «Salida del lunes», y las horas («6 h», «—» si la salida no es posterior). Marcar un día lo rellena con `HORARIO_TALLER[i] ?? FRANJA_FIN_DE_SEMANA`. «Copiar el lunes a los demás días que trabaja» (apagado si el lunes no trabaja). «Semana: 30 h · taller 40 h». Nota «Las horas del día son salida − entrada; si pasan de 6 h se resta media hora de comida.».
- **Guardar periodo** apagado con error (`errorHorario`, en rojo `role="alert"`) o sin cambios: «Es el mismo horario que ya tiene ese día.» (nuevo) / «No has cambiado nada.» (editando), en gris. El error del servidor: `mensajeInline(e, 'No se pudo guardar el horario.', [404, 409, 422])` en la línea roja. Al guardar bien, el editor vuelve a «Nuevo periodo» con el horario de hoy.
- «Nuevo periodo» (solo editando) vuelve al editor nuevo.
- **Periodos** (de `usePeriodosHorario`): «Desde el dd/mm/aaaa en adelante» / «… hasta el dd/mm/aaaa», marca «hoy» (el de `periodoEn(periodos, hoy)`) o «futuro» (`desde > hoy`), contenido `resumenDias(...) · N h/semana` o «Como el taller · 40 h/semana». Botones «Editar» y «Borrar» con `aria-label` «Editar el periodo desde el dd/mm/aaaa» / «Borrar el periodo desde el dd/mm/aaaa»; Borrar pide un segundo clic (el texto pasa a «¿Borrar?»). Sin periodos: «Ninguno: usa el horario del taller desde siempre.»
- Pie: «Cerrar».
- Móvil: filas de día `grid grid-cols-[110px_1fr_56px] max-md:grid-cols-[1fr_auto]`, entradas `max-md:col-span-2 max-md:row-start-2`, horas `max-md:col-start-2 max-md:row-start-1`; botones de cada periodo `max-md:col-span-2`. `DialogContent` con `max-w-[min(560px,calc(100%-2rem))]` (por debajo de 768 px ya ocupa la pantalla desde la 1.6.0).

- [ ] **Step 1: Escribir las pruebas**

`src/modules/gestion/usuarios/HorarioDialog.test.tsx`:

```tsx
import { QueryClientProvider } from '@tanstack/react-query'
import { fireEvent, render, screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import type { PeriodoHorario, UsuarioVista } from '@/shared/api/client'
import { crearQueryClient } from '@/shared/api/queryClient'
import { server } from '@/test/server'
import { HorarioDialog } from './HorarioDialog'

const HOY = '2026-12-15'
const MANANA = [1, 2, 3, 4, 5].map((dia) => ({ dia, entrada: '08:30', salida: '14:30' }))
const base: UsuarioVista = {
  idUsu: 5, nombre: 'Técnico 3', nombreUsuario: 'tec3', roles: ['TECNICO'], activo: true, idTec: 21, esGlass: false,
  esEstadistica: true, horarioDesde: null, horarioDias: null,
}

function montar(usuario: UsuarioVista, periodos: PeriodoHorario[]) {
  const puts: { ruta: string; cuerpo: unknown }[] = []
  const deletes: string[] = []
  server.use(
    http.get('*/api/usuarios/5/horario', () => HttpResponse.json(periodos)),
    http.put('*/api/usuarios/5/horario/:desde', async ({ request }) => {
      puts.push({ ruta: new URL(request.url).pathname, cuerpo: await request.json() })
      return HttpResponse.json(periodos)
    }),
    http.delete('*/api/usuarios/5/horario/:desde', ({ request }) => {
      deletes.push(new URL(request.url).pathname)
      return new HttpResponse(null, { status: 204 })
    }),
  )
  const qc = crearQueryClient({ retry: false })
  render(<QueryClientProvider client={qc}><HorarioDialog usuario={usuario} onCerrar={() => {}} hoy={HOY} /></QueryClientProvider>)
  return { puts, deletes }
}

describe('HorarioDialog (1.11.0)', () => {
  it('un técnico con el del taller: editor nuevo desde hoy, sin cambios no deja guardar', async () => {
    montar(base, [])
    expect(screen.getByRole('heading', { name: 'Horario de Técnico 3' })).toBeInTheDocument()
    expect(screen.getByLabelText('Desde')).toHaveValue(HOY)
    expect(screen.getByText('El horario de antes vale hasta el 14/12/2026.')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Como el taller' })).toHaveAttribute('aria-pressed', 'true')
    expect(screen.getByRole('button', { name: 'Guardar periodo' })).toBeDisabled()
    expect(screen.getByText('Es el mismo horario que ya tiene ese día.')).toBeInTheDocument()
    expect(await screen.findByText('Ninguno: usa el horario del taller desde siempre.')).toBeInTheDocument()
  })

  it('horario propio: copia el lunes, quita el viernes y guarda con PUT …/{desde}', async () => {
    const { puts } = montar(base, [])
    await userEvent.click(screen.getByRole('button', { name: 'Horario propio' }))
    expect(screen.getByLabelText('Salida del lunes')).toHaveValue('18:00')   // sale con el del taller
    fireEvent.change(screen.getByLabelText('Salida del lunes'), { target: { value: '14:30' } })
    await userEvent.click(screen.getByRole('button', { name: 'Copiar el lunes a los demás días que trabaja' }))
    await userEvent.click(screen.getByLabelText('Trabaja el viernes'))
    expect(screen.getByText(/Semana:/)).toHaveTextContent('Semana: 24 h · taller 40 h')
    await userEvent.click(screen.getByRole('button', { name: 'Guardar periodo' }))
    await waitFor(() => expect(puts).toHaveLength(1))
    expect(puts[0]).toEqual({
      ruta: '/api/usuarios/5/horario/2026-12-15',
      cuerpo: { taller: false, dias: MANANA.slice(0, 4) },
    })
  })

  it('marcar un día de fin de semana lo rellena con 8:30–14:30; salida antes que entrada no deja guardar', async () => {
    montar(base, [])
    await userEvent.click(screen.getByRole('button', { name: 'Horario propio' }))
    await userEvent.click(screen.getByLabelText('Trabaja el sábado'))
    expect(screen.getByLabelText('Entrada del sábado')).toHaveValue('08:30')
    expect(screen.getByLabelText('Salida del sábado')).toHaveValue('14:30')
    fireEvent.change(screen.getByLabelText('Salida del martes'), { target: { value: '08:00' } })
    expect(screen.getByRole('alert')).toHaveTextContent('La salida tiene que ser posterior a la entrada: Martes.')
    expect(screen.getByRole('button', { name: 'Guardar periodo' })).toBeDisabled()
  })

  it('lista los periodos con su «hasta», marca el de hoy, y Editar lo carga para sustituirlo', async () => {
    montar({ ...base, horarioDesde: '2026-09-01', horarioDias: MANANA }, [
      { desde: '2026-09-01', hasta: null, taller: false, dias: MANANA },
      { desde: '2026-06-01', hasta: '2026-08-31', taller: true, dias: [] },
    ])
    const vigente = await screen.findByText('Desde el 01/09/2026 en adelante')
    expect(within(vigente.closest('li')!).getByText('hoy')).toBeInTheDocument()
    expect(screen.getByText('Desde el 01/06/2026 hasta el 31/08/2026')).toBeInTheDocument()
    expect(screen.getByText('L–V 8:30–14:30 · 30 h/semana')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Editar el periodo desde el 01/09/2026' }))
    expect(screen.getByText('Editando el periodo desde el 01/09/2026')).toBeInTheDocument()
    expect(screen.getByText('Guardar sustituye este periodo.')).toBeInTheDocument()
    expect(screen.getByText('No has cambiado nada.')).toBeInTheDocument()
  })

  it('Borrar pide un segundo clic y entonces hace DELETE', async () => {
    const { deletes } = montar(base, [{ desde: '2026-09-01', hasta: null, taller: false, dias: MANANA }])
    const borrar = await screen.findByRole('button', { name: 'Borrar el periodo desde el 01/09/2026' })
    await userEvent.click(borrar)
    expect(borrar).toHaveTextContent('¿Borrar?')
    expect(deletes).toHaveLength(0)
    await userEvent.click(borrar)
    await waitFor(() => expect(deletes).toEqual(['/api/usuarios/5/horario/2026-09-01']))
  })
})
```

- [ ] **Step 2: Ver que fallan**

Run: `npx vitest run src/modules/gestion/usuarios/HorarioDialog.test.tsx`
Expected: FAIL (no existe `./HorarioDialog`).

- [ ] **Step 3: Implementar**

`src/modules/gestion/usuarios/HorarioDialog.tsx`:

```tsx
import { useState } from 'react'
import type { PeriodoHorario, UsuarioVista } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { Button } from '@/shared/ui/button'
import { Dialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle } from '@/shared/ui/dialog'
import { useBorrarPeriodo, useGuardarPeriodo, usePeriodosHorario } from './api'
import { mensajeInline } from './errores'
import {
  FRANJA_FIN_DE_SEMANA, HORARIO_TALLER, HORAS_SEMANA_TALLER, NOMBRES_DIA, diaAntes, diasDeApi, diasParaApi, errorHorario,
  fmtFecha, fmtHoras, horasDia, horasSemana, hoyIso, periodoEn, resumenDias, type DiasEditor,
} from './horario'

const MSG_ERROR_HORARIO = 'No se pudo guardar el horario.'
const NOTA_TALLER = 'Horario del taller: L–M 8:30–18:00 (9 h), X–J 8:30–17:00 (8 h), V 8:30–14:30 (6 h). 40 h a la semana. Si el taller cambia de horario, este técnico cambia con él.'
const NOTA_COMIDA = 'Las horas del día son salida − entrada; si pasan de 6 h se resta media hora de comida.'
const BOTON_SEC = 'h-auto rounded border-azul-gris bg-crema px-4 py-2 text-[12px] text-azul-gris shadow-none hover:bg-crema hover:text-azul-gris'
const BOTON_PRI = 'h-auto rounded bg-azul-noche px-5 py-2 text-[12px] font-bold text-crema hover:bg-azul-noche-hover disabled:opacity-50'

type Props = { usuario: UsuarioVista | null; onCerrar: () => void; hoy?: string }
type Editor = { desde: string; propio: boolean; dias: DiasEditor }

/** Horario de un técnico (1.11.0, prototipo aprobado el 15/12): arriba el editor de un periodo («desde» + como el taller o
 *  horario propio), abajo los periodos con Editar y Borrar. Cada guardado o borrado se aplica al momento. */
export function HorarioDialog({ usuario, onCerrar, hoy }: Props) {
  return (
    <Dialog open={usuario !== null} onOpenChange={(o) => { if (!o) onCerrar() }}>
      {usuario !== null && <Contenido key={usuario.idUsu} usuario={usuario} onCerrar={onCerrar} hoy={hoy ?? hoyIso()} />}
    </Dialog>
  )
}

const copia = (d: DiasEditor): DiasEditor => d.map((f) => (f ? { ...f } : null))
const diasDePeriodo = (p: PeriodoHorario | null): DiasEditor | null => (p && !p.taller ? diasDeApi(p.dias) : null)

function Contenido({ usuario, onCerrar, hoy }: { usuario: UsuarioVista; onCerrar: () => void; hoy: string }) {
  const nuevo = (): Editor => {
    const propios = usuario.horarioDias ? diasDeApi(usuario.horarioDias) : null
    return { desde: hoy, propio: propios !== null, dias: copia(propios ?? HORARIO_TALLER) }
  }
  const [ed, setEd] = useState<Editor>(nuevo)
  const [aBorrar, setABorrar] = useState<string | null>(null)
  const [errorServidor, setErrorServidor] = useState<string | null>(null)
  const consulta = usePeriodosHorario(usuario.idUsu)
  const guardar = useGuardarPeriodo()
  const borrar = useBorrarPeriodo()
  const periodos = consulta.data ?? []

  const existente = periodos.find((p) => p.desde === ed.desde) ?? null
  const error = errorHorario(ed)
  const comparar = existente ?? (ed.desde ? periodoEn(periodos, diaAntes(ed.desde)) : null)
  const igual = error === null && JSON.stringify(ed.propio ? diasParaApi(ed.dias) : null)
    === JSON.stringify(diasDePeriodo(comparar) ? diasParaApi(diasDePeriodo(comparar)!) : null)
  const aviso = igual ? (existente ? 'No has cambiado nada.' : 'Es el mismo horario que ya tiene ese día.') : null

  function cambiar(cambio: Partial<Editor>) {
    setErrorServidor(null)
    setEd((e) => ({ ...e, ...cambio }))
  }
  function cambiarDia(i: number, f: DiasEditor[number]) {
    cambiar({ dias: ed.dias.map((d, k) => (k === i ? f : d)) })
  }
  function editar(p: PeriodoHorario) {
    setABorrar(null)
    cambiar({ desde: p.desde, propio: !p.taller, dias: copia(diasDePeriodo(p) ?? HORARIO_TALLER) })
  }
  function onGuardar() {
    setErrorServidor(null)
    guardar.mutate(
      { idUsu: usuario.idUsu, desde: ed.desde, taller: !ed.propio, dias: ed.propio ? diasParaApi(ed.dias) : null },
      {
        onSuccess: () => { setABorrar(null); setEd(nuevo()) },
        onError: (e) => setErrorServidor(mensajeInline(e, MSG_ERROR_HORARIO, [404, 409, 422])),
      },
    )
  }
  function onBorrar(p: PeriodoHorario) {
    if (aBorrar !== p.desde) { setABorrar(p.desde); return }
    setABorrar(null)
    borrar.mutate({ idUsu: usuario.idUsu, desde: p.desde }, {
      onSuccess: () => { if (ed.desde === p.desde) setEd(nuevo()) },
      onError: (e) => setErrorServidor(mensajeInline(e, MSG_ERROR_HORARIO, [404])),
    })
  }

  const vigente = periodoEn(periodos, hoy)
  const ordenados = [...periodos].sort((a, b) => b.desde.localeCompare(a.desde))
  const lineaRoja = error ?? errorServidor

  return (
    <DialogContent className="max-w-[min(560px,calc(100%-2rem))] gap-3.5 p-6">
      <DialogHeader>
        <DialogTitle className="text-[16px] font-bold text-azul-medio">{`Horario de ${usuario.nombre}`}</DialogTitle>
        <DialogDescription className="text-[12px] text-azul-gris">
          {`${usuario.nombreUsuario} · se usa para su carga de trabajo, el reparto automático de glass y las estadísticas`}
        </DialogDescription>
      </DialogHeader>

      <section aria-label="Editor del periodo" className="flex flex-col gap-2.5 rounded-lg border border-borde-input p-3">
        <h4 className="text-[12px] font-bold uppercase tracking-wide text-azul-gris">
          {existente ? `Editando el periodo desde el ${fmtFecha(existente.desde)}` : 'Nuevo periodo'}
        </h4>
        <div className="flex flex-wrap items-center gap-2.5">
          <label htmlFor="horario-desde" className="font-bold text-azul-medio">Desde</label>
          <input id="horario-desde" type="date" value={ed.desde} onChange={(e) => cambiar({ desde: e.target.value })}
            className="h-8 rounded border border-borde-input px-2 text-[13px]" />
          <span className="text-[12px] text-azul-gris">
            {!ed.desde ? '' : existente ? 'Guardar sustituye este periodo.' : `El horario de antes vale hasta el ${fmtFecha(diaAntes(ed.desde))}.`}
          </span>
        </div>
        <div role="group" aria-label="Tipo de horario" className="inline-flex self-start overflow-hidden rounded border border-azul-gris">
          {([['Como el taller', false], ['Horario propio', true]] as const).map(([texto, propio]) => (
            <button key={texto} type="button" aria-pressed={ed.propio === propio} onClick={() => cambiar({ propio })}
              className={cn('px-3.5 py-1.5 text-[13px] font-semibold', ed.propio === propio ? 'bg-azul-noche text-white' : 'bg-white text-azul-medio')}>
              {texto}
            </button>
          ))}
        </div>
        {!ed.propio && <p className="rounded-lg bg-fondo-gestion p-2.5 text-[12px] text-azul-gris">{NOTA_TALLER}</p>}
        {ed.propio && (
          <>
            <div role="group" aria-label="Días de la semana" className="flex flex-col overflow-hidden rounded-lg border border-borde-input">
              {ed.dias.map((f, i) => {
                const nombre = NOMBRES_DIA[i].toLowerCase()
                const malo = f !== null && horasDia(f) === 0
                return (
                  <div key={i} className={cn('grid grid-cols-[110px_1fr_56px] items-center gap-2.5 border-t border-borde-input px-3 py-1.5 first:border-t-0 max-md:grid-cols-[1fr_auto]', !f && 'bg-fondo-gestion')}>
                    <label className="inline-flex items-center gap-2 font-semibold">
                      <input type="checkbox" checked={f !== null} aria-label={`Trabaja el ${nombre}`}
                        onChange={(e) => cambiarDia(i, e.target.checked ? { ...(HORARIO_TALLER[i] ?? FRANJA_FIN_DE_SEMANA) } : null)} />
                      {NOMBRES_DIA[i]}
                    </label>
                    {f ? (
                      <span className="flex flex-wrap items-center gap-1.5 max-md:col-span-2 max-md:row-start-2">
                        <input type="time" step={900} value={f.entrada} aria-label={`Entrada del ${nombre}`}
                          onChange={(e) => cambiarDia(i, { ...f, entrada: e.target.value || f.entrada })}
                          className="h-[30px] rounded border border-borde-input px-1.5 text-[13px]" />
                        a
                        <input type="time" step={900} value={f.salida} aria-label={`Salida del ${nombre}`}
                          onChange={(e) => cambiarDia(i, { ...f, salida: e.target.value || f.salida })}
                          className={cn('h-[30px] rounded border px-1.5 text-[13px]', malo ? 'border-texto-error bg-red-50' : 'border-borde-input')} />
                      </span>
                    ) : (
                      <span className="text-[12px] text-azul-gris max-md:col-span-2 max-md:row-start-2">No trabaja</span>
                    )}
                    <span className="text-right font-bold text-azul-medio max-md:col-start-2 max-md:row-start-1">
                      {f ? (malo ? '—' : fmtHoras(horasDia(f))) : '0 h'}
                    </span>
                  </div>
                )
              })}
            </div>
            <div className="flex flex-wrap items-center justify-between gap-2.5">
              <Button variant="outline" className={BOTON_SEC} disabled={ed.dias[0] === null}
                onClick={() => cambiar({ dias: ed.dias.map((d, i) => (i === 0 || d === null ? d : { ...ed.dias[0]! })) })}>
                Copiar el lunes a los demás días que trabaja
              </Button>
              <span className="text-[12px] text-azul-gris">
                Semana: <b className="text-[13px] text-azul-medio">{fmtHoras(horasSemana(ed.dias))}</b>{` · taller ${HORAS_SEMANA_TALLER} h`}
              </span>
            </div>
            <p className="rounded-lg bg-fondo-gestion p-2.5 text-[12px] text-azul-gris">{NOTA_COMIDA}</p>
          </>
        )}
        <p role="alert" className="min-h-4 text-[12px] font-semibold text-texto-error">{lineaRoja ?? ''}</p>
        <div className="flex flex-wrap items-center justify-end gap-2.5">
          <span className="mr-auto text-[12px] text-azul-gris">{lineaRoja ? '' : (aviso ?? '')}</span>
          {existente && <Button variant="outline" className={BOTON_SEC} onClick={() => { setABorrar(null); setEd(nuevo()) }}>Nuevo periodo</Button>}
          <Button className={BOTON_PRI} disabled={error !== null || igual || guardar.isPending} onClick={onGuardar}>Guardar periodo</Button>
        </div>
      </section>

      <h4 className="text-[12px] font-bold uppercase tracking-wide text-azul-gris">Periodos</h4>
      {ordenados.length === 0 ? (
        <p className="text-[12px] text-azul-gris">{consulta.isPending ? 'Cargando…' : 'Ninguno: usa el horario del taller desde siempre.'}</p>
      ) : (
        <ul className="flex flex-col overflow-hidden rounded-lg border border-borde-input">
          {ordenados.map((p) => {
            const esHoy = vigente?.desde === p.desde
            const fecha = fmtFecha(p.desde)
            const dias = diasDePeriodo(p)
            return (
              <li key={p.desde} className={cn('grid grid-cols-[1fr_auto] items-center gap-x-2.5 gap-y-1 border-t border-borde-input px-3 py-2 first:border-t-0', esHoy && 'bg-emerald-50', p.desde === ed.desde && 'outline-2 -outline-offset-2 outline-teal-700')}>
                <span className="font-bold text-azul-medio">
                  {`Desde el ${fecha} ${p.hasta ? `hasta el ${fmtFecha(p.hasta)}` : 'en adelante'}`}
                  {esHoy && <span className="ml-1.5 rounded-full bg-teal-100 px-1.5 text-[10.5px] text-teal-700">hoy</span>}
                  {p.desde > hoy && <span className="ml-1.5 rounded-full bg-pill-aviso-bg px-1.5 text-[10.5px] text-pill-aviso-text">futuro</span>}
                </span>
                <span className="col-start-1 text-[12px] text-azul-gris">
                  {dias ? `${resumenDias(dias)} · ${fmtHoras(horasSemana(dias))}/semana` : `Como el taller · ${HORAS_SEMANA_TALLER} h/semana`}
                </span>
                <span className="col-start-2 row-span-2 row-start-1 flex gap-1.5 max-md:col-span-2 max-md:col-start-1 max-md:row-span-1 max-md:row-start-3">
                  <Button variant="outline" className={cn(BOTON_SEC, 'px-2.5 py-1')} aria-label={`Editar el periodo desde el ${fecha}`} onClick={() => editar(p)}>Editar</Button>
                  <Button variant="outline" aria-label={`Borrar el periodo desde el ${fecha}`} onClick={() => onBorrar(p)}
                    className={cn('h-auto rounded px-2.5 py-1 text-[12px] shadow-none', aBorrar === p.desde ? 'bg-texto-error text-white hover:bg-texto-error' : 'border-red-200 bg-white text-texto-error hover:bg-white')}>
                    {aBorrar === p.desde ? '¿Borrar?' : 'Borrar'}
                  </Button>
                </span>
              </li>
            )
          })}
        </ul>
      )}

      <DialogFooter className="gap-2.5">
        <Button variant="outline" className={BOTON_SEC} onClick={onCerrar}>Cerrar</Button>
      </DialogFooter>
    </DialogContent>
  )
}
```

Nota: si alguna clase de color (`border-borde-input`, `bg-fondo-gestion`, `text-texto-error`, `bg-pill-aviso-bg`, `text-pill-aviso-text`, `bg-azul-noche`) no existe en `src/index.css`, usar la equivalente que use `CambiarRolesDialog.tsx` o `ListaTecnicos.tsx` (son de ahí).

- [ ] **Step 4: Ver que pasan**

Run: `npx vitest run src/modules/gestion/usuarios/HorarioDialog.test.tsx && npm run typecheck && npx eslint src/modules/gestion/usuarios`
Expected: PASS, sin errores de tipos ni de lint.

- [ ] **Step 5: Commit**

```bash
git add src/modules/gestion/usuarios/HorarioDialog.tsx src/modules/gestion/usuarios/HorarioDialog.test.tsx
git commit -m "feat(usuarios): dialogo de horario con periodos (editor, lista, editar y borrar) (1.11.0)"
```

---

### Task 10: Web — reloj y etiqueta en la tabla de Usuarios

**Files:**
- Modify: `src/modules/gestion/usuarios/columnas.tsx`, `src/modules/gestion/usuarios/UsuariosPage.tsx`, `src/modules/gestion/usuarios/textos.ts`
- Test: `src/modules/gestion/usuarios/columnas.test.tsx`, `src/modules/gestion/usuarios/UsuariosPage.test.tsx`

**Interfaces:**
- Consumes: `HorarioDialog` (Task 9), `etiquetaHorario`, `diasDeApi`, `fmtFecha`, `fmtHoras`, `horasSemana` (Task 7).
- Produces: `columnasUsuarios({ onCambiarRoles, onHorario, onToggle, onEliminar, onRestablecer })` con `onHorario: (u: UsuarioVista) => void`; `ANCHOS_USUARIOS.acciones = 140`; `TOOLTIP_HORARIO = 'Horario'` en `textos.ts`.

- [ ] **Step 1: Escribir las pruebas**

En `columnas.test.tsx`: pasar `onHorario` en `montar` (y en la llamada de la prueba de `ajuste`); hacer que «Persona A» tenga horario propio (`horarioDesde: '2026-09-01', horarioDias: [1, 2, 3, 4, 5].map((dia) => ({ dia, entrada: '08:30', salida: '14:30' }))`) y añadir una persona de solo Logística `{ idUsu: 13, nombre: 'Persona C', nombreUsuario: 'usuario-c', roles: ['LOGISTICA'], activo: true, idTec: null, esGlass: null, esEstadistica: null, horarioDesde: null, horarioDias: null }`. Ajustar a 3 filas las pruebas que cuentan filas o celdas. Añadir:

```tsx
  it('reloj «Horario» solo en técnicos, y la etiqueta de su horario propio debajo del nombre', async () => {
    const { onHorario } = montar()
    expect(within(fila('Persona A')).getByText('L–V 8:30–14:30')).toBeInTheDocument()
    expect(within(fila('Persona A')).getByTitle('Horario propio desde el 01/09/2026: 30 h a la semana')).toBeInTheDocument()
    expect(within(fila('Persona B')).queryByText(/8:30/)).toBeNull()
    expect(within(fila('Persona C')).queryByRole('button', { name: 'Horario' })).toBeNull()
    await userEvent.click(within(fila('Persona B')).getByRole('button', { name: 'Horario' }))
    expect(onHorario).toHaveBeenCalledWith(expect.objectContaining({ idUsu: 12 }))
  })
```

(Si `fila()` busca la fila por su nombre accesible empezando por el nombre, la etiqueta debajo no lo rompe: el nombre sigue siendo lo primero.)

En `UsuariosPage.test.tsx` añadir (con el mismo `server.use` de la lista que ya usa el fichero, y un handler `http.get('*/api/usuarios/11/horario', () => HttpResponse.json([]))`):

```tsx
  it('el reloj abre el diálogo de horario de esa persona', async () => {
    // … montar la página como en las otras pruebas del fichero …
    await userEvent.click(within(await screen.findByRole('row', { name: /^Persona A/ })).getByRole('button', { name: 'Horario' }))
    expect(await screen.findByRole('heading', { name: 'Horario de Persona A' })).toBeInTheDocument()
  })
```

- [ ] **Step 2: Ver que fallan**

Run: `npx vitest run src/modules/gestion/usuarios/columnas.test.tsx src/modules/gestion/usuarios/UsuariosPage.test.tsx`
Expected: FAIL (no hay reloj ni etiqueta).

- [ ] **Step 3: Implementar**

`textos.ts`: `export const TOOLTIP_HORARIO = 'Horario'`.

`columnas.tsx`:
- `ANCHOS_USUARIOS.acciones` → `140`.
- `Acciones` gana `onHorario: (u: UsuarioVista) => void`; importar `Clock` de `lucide-react`, `TOOLTIP_HORARIO`, y de `./horario` `diasDeApi`, `etiquetaHorario`, `fmtFecha`, `fmtHoras`, `horasSemana`.
- Columna `nombre`:

```tsx
    {
      id: 'nombre', header: 'Nombre', size: ANCHOS_USUARIOS.nombre, accessorFn: (u) => u.nombre,
      cell: ({ row }) => {
        const u = row.original
        if (!u.horarioDias || !u.horarioDesde) return u.nombre
        const dias = diasDeApi(u.horarioDias)
        return (
          <span className="flex flex-col items-start gap-0.5">
            <span>{u.nombre}</span>
            <span title={`Horario propio desde el ${fmtFecha(u.horarioDesde)}: ${fmtHoras(horasSemana(dias)).replace(' h', ' h a la semana')}`}
              className="inline-flex items-center gap-1 rounded-full bg-teal-100 px-2 text-[10.5px] font-bold whitespace-nowrap text-teal-700">
              <Clock aria-hidden className="size-[11px]" />{etiquetaHorario(dias)}
            </span>
          </span>
        )
      },
    },
```

- En la celda de acciones, justo después del botón de `UserCog`:

```tsx
            {u.roles.includes('TECNICO') ? (
              <button type="button" aria-label={TOOLTIP_HORARIO} title={TOOLTIP_HORARIO} onClick={() => onHorario(u)} className="cursor-pointer px-1.5 py-1">
                <Clock aria-hidden className="size-[18px] text-azul-gris" />
              </button>
            ) : (
              <span aria-hidden className="inline-block w-[30px]" />
            )}
```

`UsuariosPage.tsx`: `const [aHorario, setAHorario] = useState<UsuarioVista | null>(null)`; en `columnasUsuarios({...})` añadir `onHorario: (u) => { setError(null); setAHorario(u) },`; junto a `<CambiarRolesDialog …/>` montar `<HorarioDialog usuario={aHorario} onCerrar={() => setAHorario(null)} />` (importarlo de `./HorarioDialog`).

- [ ] **Step 4: Ver que pasan**

Run: `npx vitest run src/modules/gestion && npm run typecheck && npx eslint src/modules/gestion`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/modules/gestion/usuarios
git commit -m "feat(usuarios): boton de horario en los tecnicos y etiqueta con su horario propio de hoy (1.11.0)"
```

---

### Task 11: Web — el panel de carga dice «no trabaja hoy» y la jornada

**Files:**
- Modify: `src/modules/taller/asignaciones/carga.ts`, `src/modules/taller/asignaciones/panel/FilaTecnico.tsx`
- Test: `src/modules/taller/asignaciones/carga.test.ts`, `src/modules/taller/asignaciones/panel/FilaTecnico.test.tsx` (crear si no existe)

**Interfaces:**
- Consumes: `FilaCarga.horasHoy`, `FilaCarga.horarioPropio` (Task 7); `filaCarga(parcial)` de `src/modules/taller/test/fabrica.ts`.
- Produces: en `carga.ts`, `lineaJornada(f: FilaCarga): string | null` y `textoSinJornada(f: FilaCarga): string`.

- [ ] **Step 1: Escribir las pruebas**

En `carga.test.ts` (importar `lineaJornada`, `textoSinJornada`):

```ts
describe('jornada propia en el panel (1.11.0)', () => {
  it('la línea de jornada solo sale con horario propio y jornada hoy', () => {
    expect(lineaJornada(filaCarga({ horarioPropio: true, horasHoy: 6 }))).toBe('Jornada de hoy: 6 h (horario propio)')
    expect(lineaJornada(filaCarga({ horarioPropio: true, horasHoy: 6.5 }))).toBe('Jornada de hoy: 6,5 h (horario propio)')
    expect(lineaJornada(filaCarga({ horarioPropio: false, horasHoy: 9 }))).toBeNull()
    expect(lineaJornada(filaCarga({ horarioPropio: true, horasHoy: 0, sinJornada: true }))).toBeNull()
  })
  it('sin jornada: «no trabaja hoy» con horario propio; «sin jornada hoy» con el del taller', () => {
    expect(textoSinJornada(filaCarga({ sinJornada: true, horarioPropio: true, horasHoy: 0 }))).toBe('no trabaja hoy')
    expect(textoSinJornada(filaCarga({ sinJornada: true, horarioPropio: false, horasHoy: 0 }))).toBe('sin jornada hoy')
  })
})
```

`panel/FilaTecnico.test.tsx` (si ya existe, añadir las dos pruebas a su `describe`):

```tsx
import { render, screen } from '@testing-library/react'
import { describe, expect, it } from 'vitest'
import { filaCarga } from '../../test/fabrica'
import { FilaTecnico } from './FilaTecnico'

describe('FilaTecnico con horario propio (1.11.0)', () => {
  it('el tooltip añade la jornada de hoy', () => {
    render(<FilaTecnico fila={filaCarga({ nombre: 'Técnico 3', horarioPropio: true, horasHoy: 6 })} alcance="total" onElegir={() => {}} />)
    expect(screen.getByRole('button').getAttribute('title')).toContain('Jornada de hoy: 6 h (horario propio)')
  })
  it('el día que no trabaja dice «no trabaja hoy»', () => {
    render(<FilaTecnico fila={filaCarga({ sinJornada: true, horarioPropio: true, horasHoy: 0 })} alcance="total" onElegir={() => {}} />)
    expect(screen.getByText('no trabaja hoy')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Ver que fallan**

Run: `npx vitest run src/modules/taller/asignaciones/carga.test.ts src/modules/taller/asignaciones/panel/FilaTecnico.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Implementar**

En `carga.ts`:

```ts
/** Línea del tooltip con la jornada de hoy, solo con horario propio y jornada (1.11.0): explica por qué su % es otro. */
export function lineaJornada(f: FilaCarga): string | null {
  if (!f.horarioPropio || f.sinJornada || f.horasHoy <= 0) return null
  const horas = Number.isInteger(f.horasHoy) ? `${f.horasHoy}` : f.horasHoy.toFixed(1).replace('.', ',')
  return `Jornada de hoy: ${horas} h (horario propio)`
}

/** Texto pequeño sin jornada: con horario propio es que esa persona libra hoy; con el del taller, que el taller no abre. */
export function textoSinJornada(f: FilaCarga): string {
  return f.horarioPropio ? 'no trabaja hoy' : 'sin jornada hoy'
}
```

En `FilaTecnico.tsx`: importar `lineaJornada` y `textoSinJornada`; el `title` pasa a

```tsx
      title={[textoDesglose(fila, alcance), lineaJornada(fila), PISTA_CLICK].filter(Boolean).join('\n')}
```

y `<span className="text-[9px] text-texto-sub">sin jornada hoy</span>` pasa a `<span className="text-[9px] text-texto-sub">{textoSinJornada(fila)}</span>`.

- [ ] **Step 4: Ver que pasan, y la suite entera de la web**

Run: `npx vitest run src/modules/taller/asignaciones && npm run check 2>&1 | tail -8`
Expected: PASS; en la suite entera, como mucho el fallo preexistente de `PedidosFiltros`.

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/asignaciones
git commit -m "feat(carga): el panel dice «no trabaja hoy» y la jornada de hoy de quien tiene horario propio (1.11.0)"
```

---

### Task 12: Versión, E2E y prueba visual

**Files:**
- Modify: `package.json` (`"version": "1.11.0"`), `.env.e2e.example`
- Create: `tests/e2e/horario-tecnico.spec.ts`

**Interfaces:**
- Consumes: `POST /api/asignaciones/lote`, `GET /api/tecnicos/activos`, `GET /api/reparaciones/carga-tecnicos`, `GET /api/usuarios`, `GET|PUT|DELETE /api/usuarios/{idUsu}/horario…`, `DELETE /api/reparaciones/asignaciones/{idRep}`, `DELETE /api/telefonos/{imei}`.

- [ ] **Step 1: Versión**

En `package.json`: `"version": "1.11.0"`. Run: `npm run typecheck` (sin errores).

- [ ] **Step 2: Escribir la E2E**

`tests/e2e/horario-tecnico.spec.ts`:

```ts
import { expect, test, type APIRequestContext } from '@playwright/test'
import { credenciales } from './credenciales.ts'

/**
 * Horario por técnico (1.11.0, spec 2026-12-15-horario-por-tecnico). Solo contra PREPRODUCCIÓN (letrero). ESCRIBE: con
 * E2E_USER crea por la API una asignación de Reparación de un IMEI sintético para E2E_TEC_PRUEBA; con ADMIN_USER le pone a
 * ese técnico un periodo de 8:30 a 14:30 TODOS los días desde hoy (así no depende del día en que se corre) y comprueba que
 * su % en la carga pasa a ir sobre 6 h, y que el diálogo de Usuarios lo enseña. afterAll borra el periodo, la asignación y
 * el teléfono. Si el técnico ya tiene un periodo con fecha de hoy, se salta (no se toca lo que no es suyo).
 */
test.describe.configure({ mode: 'serial' })
test.use({ storageState: { cookies: [], origins: [] } })

const LETRERO_PRE = 'PREPRODUCCIÓN · datos de prueba'
type Sesion = { ctx: APIRequestContext; headers: Record<string, string> }
type Fila = { idTec: number; nombre: string; pctPendiente: number; pctHecho: number; horasHoy: number; horarioPropio: boolean; sinJornada: boolean }

let tec: Sesion | null = null
let adm: Sesion | null = null
let creada: { imei: string; idRep: string } | null = null
let periodo: { idUsu: number; desde: string } | null = null

const hoyIso = () => {
  const f = new Date()
  return `${f.getFullYear()}-${String(f.getMonth() + 1).padStart(2, '0')}-${String(f.getDate()).padStart(2, '0')}`
}
const fmtFecha = (iso: string) => iso.split('-').reverse().join('/')

async function sesion(playwright: typeof import('@playwright/test'), baseURL: string, usuario: string, password: string): Promise<Sesion> {
  const ctx = await playwright.request.newContext({ baseURL })
  const login = await ctx.post('/api/auth/login', { data: { usuario, password } })
  expect(login.status(), `POST /api/auth/login (${usuario})`).toBe(200)
  const { token } = (await login.json()) as { token: string }
  return { ctx, headers: { Authorization: `Bearer ${token}` } }
}

test.beforeAll(async ({ playwright }, testInfo) => {
  const baseURL = testInfo.project.use.baseURL as string
  if (process.env.E2E_USER && process.env.E2E_PASS) tec = await sesion(playwright, baseURL, process.env.E2E_USER, process.env.E2E_PASS)
  if (process.env.ADMIN_USER && process.env.ADMIN_PASS) adm = await sesion(playwright, baseURL, process.env.ADMIN_USER, process.env.ADMIN_PASS)
})

test.afterAll(async () => {
  try {
    if (adm && periodo) {
      const r = await adm.ctx.delete(`/api/usuarios/${periodo.idUsu}/horario/${periodo.desde}`, { headers: adm.headers })
      expect.soft([204, 404], 'limpieza DELETE del periodo').toContain(r.status())
    }
    if (tec && creada) {
      const ruta = `/api/reparaciones/asignaciones/${creada.idRep}`
      if ((await tec.ctx.get(ruta, { headers: tec.headers })).ok()) {
        const r = await tec.ctx.delete(ruta, { headers: tec.headers, data: { motivo: 'Limpieza del smoke e2e' } })
        expect.soft(r.status(), `limpieza DELETE ${ruta}`).toBe(204)
      }
      const t = await tec.ctx.delete(`/api/telefonos/${creada.imei}`, { headers: tec.headers })
      expect.soft([204, 404], 'limpieza DELETE del teléfono').toContain(t.status())
    }
  } finally {
    await tec?.ctx.dispose()
    await adm?.ctx.dispose()
  }
})

async function filaDe(idTec: number): Promise<Fila> {
  const r = await tec!.ctx.get('/api/reparaciones/carga-tecnicos', { headers: tec!.headers })
  expect(r.status(), 'GET /api/reparaciones/carga-tecnicos').toBe(200)
  const fila = ((await r.json()) as { total: Fila[] }).total.find((f) => f.idTec === idTec)
  if (!fila) throw new Error(`El técnico ${idTec} no sale en la carga`)
  return fila
}

test('un horario de 6 h cambia el % de la carga y sale en el diálogo de Usuarios', async ({ page }) => {
  credenciales('E2E_USER', 'E2E_PASS')
  const admin = credenciales('ADMIN_USER', 'ADMIN_PASS')
  const nombreTec = process.env.E2E_TEC_PRUEBA
  test.skip(!nombreTec, 'Falta E2E_TEC_PRUEBA')
  const hoy = hoyIso()

  // El técnico y su usuario.
  const activos = (await (await tec!.ctx.get('/api/tecnicos/activos', { headers: tec!.headers })).json()) as { idTec: number; nombre: string }[]
  const idTec = activos.find((t) => t.nombre === nombreTec)?.idTec
  if (!idTec) throw new Error(`No hay un técnico activo llamado «${nombreTec}»`)
  const usuarios = (await (await adm!.ctx.get('/api/usuarios', { headers: adm!.headers })).json()) as { idUsu: number; idTec: number | null }[]
  const idUsu = usuarios.find((u) => u.idTec === idTec)?.idUsu
  if (!idUsu) throw new Error(`El técnico ${idTec} no tiene usuario`)
  const antes = (await (await adm!.ctx.get(`/api/usuarios/${idUsu}/horario`, { headers: adm!.headers })).json()) as { desde: string }[]
  test.skip(antes.some((p) => p.desde === hoy), 'El técnico ya tiene un periodo con fecha de hoy: no se toca')

  // Una asignación para que tenga carga.
  const imei = `000000${String(Date.now()).slice(-9)}`
  const lote = await tec!.ctx.post('/api/asignaciones/lote', {
    headers: { ...tec!.headers, 'Idempotency-Key': `e2e-horario-${imei}` },
    data: { telefonos: [{ imei, modelo: '13', idCli: null, clienteExplicito: false }],
            asignaciones: [{ imei, categoria: 'R', idTec, comentario: 'e2e horario por técnico', esChasis: false }] },
  })
  expect(lote.status(), 'POST /api/asignaciones/lote').toBe(200)
  const rep = ((await lote.json()) as { creadas: { idRep: string; imei: string; categoria: string }[] }).creadas.find((c) => c.imei === imei)
  if (!rep) throw new Error('El lote no creó la asignación')
  creada = { imei, idRep: rep.idRep }

  const sinHorario = await filaDe(idTec)
  expect(sinHorario.horarioPropio).toBe(false)

  // 8:30–14:30 todos los días, desde hoy.
  const dias = [1, 2, 3, 4, 5, 6, 7].map((dia) => ({ dia, entrada: '08:30', salida: '14:30' }))
  const put = await adm!.ctx.put(`/api/usuarios/${idUsu}/horario/${hoy}`, { headers: adm!.headers, data: { taller: false, dias } })
  expect(put.status(), 'PUT del periodo').toBe(200)
  periodo = { idUsu, desde: hoy }

  const conHorario = await filaDe(idTec)
  expect(conHorario.horasHoy).toBe(6)
  expect(conHorario.horarioPropio).toBe(true)
  expect(conHorario.sinJornada).toBe(false)
  const total = (f: Fila) => f.pctHecho + f.pctPendiente
  if (sinHorario.horasHoy > 0) expect(total(conHorario)).toBeCloseTo(total(sinHorario) * sinHorario.horasHoy / 6, 1)
  else expect(total(conHorario)).toBeGreaterThan(0)

  // La pantalla de Usuarios.
  await page.goto('/login')
  await page.getByPlaceholder('Usuario').fill(admin.usuario)
  await page.getByPlaceholder('Contraseña').fill(admin.clave)
  await page.getByRole('button', { name: 'Iniciar Sesión' }).click()
  await expect(page.getByText('FSGR:')).toBeVisible()
  expect(await page.getByText(LETRERO_PRE).isVisible(), `solo corre contra PREPRODUCCIÓN («${LETRERO_PRE}»)`).toBe(true)
  await page.goto('/gestion/usuarios')
  const filaUsuario = page.getByRole('row', { name: new RegExp(`^${nombreTec}`) })
  await expect(filaUsuario.getByText('L–D 8:30–14:30')).toBeVisible()
  await filaUsuario.getByRole('button', { name: 'Horario' }).click()
  await expect(page.getByRole('heading', { name: `Horario de ${nombreTec}` })).toBeVisible()
  await expect(page.getByText(`Desde el ${fmtFecha(hoy)} en adelante`)).toBeVisible()
})
```

En `.env.e2e.example`, tras el bloque de `panel-carga.spec.ts`, añadir:

```
# horario-tecnico.spec.ts ESCRIBE (1.11.0): con E2E_USER crea una asignación de un IMEI sintético para E2E_TEC_PRUEBA y con
# ADMIN_USER le pone un periodo de horario 8:30-14:30 desde hoy; comprueba la carga y el diálogo de Usuarios y lo borra todo.
# Se salta si ese técnico ya tiene un periodo con fecha de hoy. Solo contra preproducción.
```

- [ ] **Step 3: Lint de la E2E**

Run: `npx eslint tests/e2e/horario-tecnico.spec.ts && npx tsc --noEmit -p tests 2>/dev/null || npx playwright test --list tests/e2e/horario-tecnico.spec.ts`
Expected: sin errores; la prueba aparece en la lista. (Se corre de verdad en preprod, con su turno, en el guion de preprod: no forma parte de este plan.)

- [ ] **Step 4: Prueba visual de escritorio y de móvil**

Con el servidor y la web en local (o contra preprod cuando toque), mirar con Playwright:
- Gestión › Usuarios a 1280, 1366 y 1920 px: solo cambia la columna de acciones (reloj) y, en quien tenga horario propio, la etiqueta.
- El diálogo a 1366 px y a 390 px: a 390 ocupa la pantalla, cada día en dos líneas, sin desbordar en horizontal.
- El panel de carga: sin cambios visibles salvo el texto «no trabaja hoy» y la línea del tooltip.

Seguir el procedimiento de la prueba visual de la 1.6.0 (`docs/superpowers/specs/2026-12-14-movil-fase0-design.md`) para renovar las referencias de Usuarios.

- [ ] **Step 5: Suites completas y commit**

```bash
cd /c/Users/dev/Documents/wt/servidor-horario-tecnico && mvn -q test 2>&1 | tail -5
cd /c/Users/dev/Documents/wt/web-horario-tecnico && npm run check 2>&1 | tail -8
git add package.json .env.e2e.example tests/e2e/horario-tecnico.spec.ts
git commit -m "chore: 1.11.0 (horario por tecnico) y su E2E de preproduccion"
```
Expected: servidor verde; web verde salvo el preexistente de `PedidosFiltros`.

- [ ] **Step 6: Apuntar el estado**

En `C:\Users\dev\Documents\Apuntes\versiones.md`, la línea de la 1.11.0: «**En rama (fecha)**: servidor `<sha>`, web `<sha>`, sin subir. Falta: revisión, merge, turno de preprod (migración + E2E `horario-tecnico.spec.ts`) y datos iniciales con Imad». Sin merge, push ni tags: eso lo decide Imad.

---

## Después del plan (no son tareas de código)

- **Guion de preprod** (`Apuntes/preprod/v1110-preprod.md`): migración SQL → servidor → web; E2E `horario-tecnico.spec.ts`; mirar a mano el diálogo en el PC y en el móvil.
- **Guion de producción** (`Apuntes/prod-v1110.md`): copia (`backup-erp.sh`), migración, servidor, web; **datos iniciales con Imad** (la persona de 8:30 a 14:30 y desde cuándo; el de media jornada los miércoles hasta el 01/11/2026; los dos al 75 % desde el 01/09/2026, con su entrada y salida).
- Documentación de módulo + Mermaid + decisión, como cada versión hecha.
