# Progreso de los técnicos (1.21.0) — plan de implementación

> **El código manda.** Este plan es anterior a él y las tareas no se han reescrito: `cargaDeHoy`, la `Llama` suelta y
> `ResultadoDia.neutro()` ya no existen. Cómo funciona, en [rendimiento-y-carga.md](../../modulos/rendimiento-y-carga.md) §2.10.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que cada técnico vea en la cabecera de la web su «% hecho» del panel de carga como una barra de juego, con racha y mejor marca, y que
el responsable vea los días al 100 % de todos; con Historial e IMEIs solo para LOGISTICA.

**Architecture:** una foto por técnico y día (`Progreso_dia`), que guarda el cierre de cada hora. La carga del panel sale de un solo servicio
(`CargaPanelService`), que usan el panel, la barra del técnico y el cierre. La racha se calcula al leer, con dos piezas puras. En la web,
un botón en la cabecera con el fuego en SVG y CSS, y una pestaña nueva en Carga por puntos.

**Tech Stack:**
- Servidor: Java 17, Spring Boot 3.3, JdbcTemplate, MariaDB; JUnit 5, Mockito, MockMvc, springdoc.
- Web: React 19, TypeScript, TanStack Query, openapi-fetch, Radix, Tailwind 4; Vitest, Testing Library, msw; Playwright.

**Spec:** `docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md`. Manda el spec: si algo de aquí lo contradice, se para y se
pregunta. Prototipos aprobados: `docs/superpowers/specs/assets/2026-12-29-progreso-tecnico-prototipo.html` y
`docs/superpowers/specs/assets/2026-12-29-dias-al-100-prototipo.html`.

**Rutas** (abreviadas en el plan):
- **S** = `C:/Users/dev/Documents/wt/servidor-progreso` (rama `dev_progreso_tecnico`, desde `main` 1.20.0).
- **W** = `C:/Users/dev/Documents/wt/web-progreso` (rama `dev_progreso_tecnico`, desde `main` 1.20.0).
- **D** = `C:/Users/dev/Documents/wt/docs-progreso` (repo raíz, rama `docs_progreso_tecnico`).
- **T** = `C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso` (fuera de los repos).

## Global Constraints

- The repos are PUBLIC. No person names, technician IDs, IPs or company data in code, tests, commits or docs. Tests use «Técnico A»,
  «Técnico B»…
- Commits have no Co-Authored-By line. Implementers never push, merge or tag.
- Every request stays under 15 s; that limit is never raised.
- Only the tests of what the task touches run on this PC, always through the queue: `bash T/turno.sh java mvn -q -o test -Dtest='…'` and
  `VITEST_MAX_WORKERS=2 bash T/turno.sh web npx vitest run …`. CI runs the full suites.
- Server style: Spanish identifiers and Javadoc; pure logic without Spring; JdbcTemplate DAOs. New DAO methods go into the existing DAOs.
- Web: ERP components only (no native `<select>`); no new libraries; no fixed widths without `max-md:`; mobile = `max-md` / `useEsMovil`.
- **D1:** the technician's percentage is ALWAYS the panel's «% hecho» (Total scope), same rounding (`Math.round`): 99,5 → 100 counts, 99,49 → 99
  does not. Never the old formula: if the points load fails, 503.
- **D2:** the technician's response never carries points or the objective. No notice on saving says how much the job added.
- **D6:** nothing in the calculation of level, objective, racha of 20 jornadas or calibration changes.
- **D14:** no sentences on screen that define terms or explain rules. Allowed: what happened and what to do.
- «Racha» on screen = only the 100 % days. The best 20 jornadas = «Mejor tramo».

## Qué va en paralelo

| Ola | Tareas a la vez |
|---|---|
| 0 | Contratos (hecha): todas las firmas compilan y lanzan `UnsupportedOperationException` |
| 1 | S1, S2, S3, S4, S5, S6, S7, W1, W2, W4, W5, W6, W7, D1 |
| 2 | W3 (junta W1 y W2), S8 (junta el servidor), E1 (E2E y visual) |
| 3 | Revisión final de los tres repos, arreglos y CI |

Cada tarea de servidor trabaja en su propio worktree (`C:/Users/dev/Documents/wt/progreso-<tarea>`, rama temporal desde `dev_progreso_tecnico`)
y toca solo sus ficheros; al aprobarse se trae a **S** con `cherry-pick`. Las de web comparten **W**, cada una con sus ficheros, y hacen
commit solo de ellos (`git commit -- <rutas>`).

## Task 0: Contratos comunes (hecha)

- [x] Servidor `2355af79`: `FotoDia` (con `redondeado`), `ResultadoDia` (+ `Situacion`, `neutro()`), `RachaDias` (`Dia`, `Tramo`, `Resumen`),
  `HistoricoProgreso`, `CierreDias`, `MiProgreso` (+ `MiProgresoService`, `MiProgresoController`), `Dias100` (+ `Dias100Service` y
  `GET /api/rendimiento/dias-100`), `CargaPanelService`, los métodos nuevos de `RendimientoDAO`, `ReparacionDAO.getAsignacionesAbiertasAl`,
  `RendimientoService.cargaDe(dia, …)` (hecho) y `AvisosTaller.antesDeAvisar`. Las firmas y sus Javadoc son el contrato: no se cambian
  sin avisar.
- [x] Web `dbdf88f`: `api/openapi.json`, `schema.d.ts` y los tipos `MiProgreso`, `DiaProgreso`, `Dias100`, `FilaDias100`,
  `TramoDias100`, `DiaDias100` y `MesDias100` en `shared/api/client.ts`.

## Reparto de ficheros

| Tarea | Qué | Ficheros suyos |
|---|---|---|
| S1 | Tabla, migración y DAO | `sql/migracion-progreso-dia.sql`, `sql/crear_bd.sql`, `docs/schema.md`, `dao/ReparacionDAO.java`, `rendimiento/RendimientoDAO.java` y sus pruebas |
| S2 | Resultado del día, racha e histórico | `rendimiento/{ResultadoDia,RachaDias,HistoricoProgreso,FotoDia}.java` y sus pruebas |
| S3 | La carga en un solo sitio | `service/{CargaPanelService,CargaAsignacionesService}.java`, `controller/ReparacionController.java` (solo la carga), `avisos/AvisosTaller.java` y sus pruebas |
| S4 | Permisos de Historial e IMEIs | `@PreAuthorize` de las cuatro rutas del spec §5.3 en `ReparacionController`, `GlassController` y `PulidoController`; las pruebas que las usaban con un técnico; `docs/autorizacion_endpoints.md` |
| S5 | El cierre de cada día | `rendimiento/{CierreDias,TareaRendimiento}.java` y sus pruebas |
| S6 | Lo del técnico | `rendimiento/{MiProgresoService,MiProgresoController}.java` y sus pruebas |
| S7 | Lo del responsable | `rendimiento/Dias100Service.java` y sus pruebas, con las de `GET /dias-100` |
| S8 | Junta del servidor | `OpenApiContractTest`, `docs/api_contract.md`, `CHANGELOG`, versión; prueba de que panel, técnico y cierre dan lo mismo |
| W1 | Datos y lógica pura | `modules/taller/progreso/{api,tramos,mensajes,recuerdo}.ts` y sus pruebas |
| W2 | El fuego | `modules/taller/progreso/fuego/*` (`BarraFuego`, `LlamaEscalon`, `MiniLlama`, `fuego.css`) y sus pruebas |
| W3 | Cabecera, detalle e integración | `modules/taller/progreso/{ProgresoCabecera,DetalleProgreso}.tsx`, su sitio en el `TopBar` y sus pruebas |
| W4 | Días al 100 %: resumen y desglose | `modules/estadisticas/rendimiento/dias100/{TabDias100,Resumen,Desglose}.tsx`, `dias100.ts`, `dias100.css`, `rendimiento/api.ts` y `RendimientoPage.tsx` |
| W5 | Días al 100 %: calendario | `modules/estadisticas/rendimiento/dias100/{Calendario.tsx,calendario.ts,calendario.css}` y sus pruebas |
| W6 | Menú, entradas y rutas por rol | `modules/taller/rutas.tsx`, `app/router.tsx`, `StockTelefonosPage.tsx`, `formulario/guardadosDudosos.ts` y sus pruebas |
| W7 | «Mejor tramo» | textos de `TabTecnicos`, `TabObjetivos` y `PestanaMetodo` y sus pruebas |
| D1 | Documentación | módulos, decisión y README de docs en **D** |
| E1 | E2E y prueba visual | `tests/e2e/progreso.spec.ts`, `tests/local/progreso-visual.spec.ts`, E2E que cambian y `docs/paridad`; `CHANGELOG` y versión de la web |

## Contratos de la web

```ts
// progreso/tramos.ts — todo con el porcentaje ya redondeado
export type Nivel = 0 | 1 | 2 | 3 | 4 | 5 | 6          // 0 nada, 1 chispa, 2 naranja, 3 roja, 4 magenta, 5 violeta, 6 azul
export function escalonDe(pct: number): number          // -2 (<90), -1 (90-99), 0..10 (cada 5 % desde 100, tope 150)
export function nivelDe(escalon: number): Nivel
export const CORTES_NIVEL: readonly { nivel: Nivel; desde: number }[]   // 100, 110, 120, 130, 150
export function colorPunta(pct: number): string         // rgb(...) de la punta de la barra (CALOR del prototipo)
// progreso/mensajes.ts
export type Mensaje = { texto: string; fino?: string; tipo: 'normal' | 'terminado' | 'record' }
export function mensajeDe(p: MiProgreso, opciones: { vuelta: number }): Mensaje
// progreso/recuerdo.ts — localStorage, por usuario y día
export function leerCelebrado(idUsu: number, fecha: string): Nivel
export function apuntarCelebrado(idUsu: number, fecha: string, nivel: Nivel): void
// progreso/api.ts
export const CLAVE_MI_PROGRESO = ['carga-tecnicos', 'mia'] as const
export function useMiProgreso(): { progreso: MiProgreso | null }        // null: sin datos, 404, oculto o quien no es técnico
// progreso/fuego/BarraFuego.tsx
export function BarraFuego(p: { pct: number; terminado: boolean; tamano: 'cabecera' | 'detalle'; celebrar?: boolean; etiqueta: string; className?: string }): JSX.Element
// progreso/fuego/Llama.tsx (LlamaEscalon, solo la usa BarraFuego) y MiniLlama.tsx
export function LlamaEscalon(p: { escalon: number; className?: string }): JSX.Element | null
export function MiniLlama(p: { nivel?: Nivel; apagada?: boolean; viva?: boolean; className?: string }): JSX.Element
// estadisticas/rendimiento/dias100/Calendario.tsx
export function Calendario(p: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }): JSX.Element
```

---

---

### Task S1: La tabla `Progreso_dia`, su migración y las lecturas y escrituras de los DAO

Se trabaja en el worktree `C:/Users/dev/Documents/wt/progreso-s1` (rama `tmp_progreso_s1`). Todas las rutas son relativas a él y todas
las órdenes se lanzan desde ahí (Git Bash).

**Files:**
- Create: `sql/migracion-progreso-dia.sql`
- Modify: `sql/crear_bd.sql` (líneas 16-18, los `DROP`; 373-377, los `Parametro`; detrás de `Salida_dia`, líneas 941-951)
- Modify: `docs/schema.md` (líneas 53 y 55)
- Modify: `src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java` (líneas 224-233, 258-262 y 1260-1267)
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/RendimientoDAO.java` (líneas 168-182 y 287-313)
- Test (create): `src/test/java/com/reparaciones/servidor/rendimiento/MigracionProgresoDiaTest.java`
- Test (create): `src/test/java/com/reparaciones/servidor/dao/ReparacionDAOAbiertasAlTest.java`
- Test (create): `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTransaccionTest.java`
- Test (modify): `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTest.java` (pruebas nuevas al final de la clase)

**Interfaces:**
- Consumes (ya existen):
  - `record FotoDia(int idTec, LocalDate fecha, int pct, int pctPendiente, boolean conObjetivo, double horas, double puntos, double cien)`
  - `record RendimientoDAO.NivelGuardado(int idTec, String papel, double puntos, double jornadas, double nivel, boolean usaMediana, …)`
- Produces (firmas del contrato, no se cambian):
  - `ReparacionDAO`: `List<ReparacionResumen> getAsignacionesAbiertasAl(java.sql.Timestamp instante)`
  - `RendimientoDAO`:
    - `List<FotoDia> fotos(LocalDate desde, LocalDate hasta)`
    - `LocalDate primeraFoto()`
    - `LocalDate cerradoHasta()`
    - `@Transactional void cerrarDia(LocalDate dia, List<FotoDia> fotos)`
    - `SortedMap<YearMonth, Map<Integer, NivelGuardado>> nivelesEntre(YearMonth desde, YearMonth hasta)`
  - Tabla `Progreso_dia` y parámetro `PROGRESO_CERRADO_HASTA` (INT `yyyyMMdd`, por ejemplo `20261229`).

No hay base de datos en las pruebas: el SQL se prueba como texto y los DAO con un `JdbcTemplate` simulado, como sus vecinas.

- [ ] **Step 1: Escribir la prueba de la migración**

Crear `src/test/java/com/reparaciones/servidor/rendimiento/MigracionProgresoDiaTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import static com.reparaciones.servidor.rendimiento.MigracionCargaPuntosTest.*;
import static org.junit.jupiter.api.Assertions.*;

/** sql/migracion-progreso-dia.sql (spec 2026-12-29-progreso-tecnicos §3). */
class MigracionProgresoDiaTest {

    static final String MIG = "migracion-progreso-dia.sql";
    static final String AYER = "('PROGRESO_CERRADO_HASTA', DATE_FORMAT(CURDATE() - INTERVAL 1 DAY, '%Y%m%d'))";
    static final List<String> COLUMNAS = List.of("ID_TEC INT NOT NULL", "FECHA DATE NOT NULL", "PCT SMALLINT NOT NULL",
            "PCT_PENDIENTE SMALLINT NOT NULL", "CON_OBJETIVO BOOLEAN NOT NULL", "HORAS DECIMAL(4,2) NOT NULL",
            "PUNTOS DECIMAL(7,2) NOT NULL", "CIEN DECIMAL(7,2) NOT NULL",
            "CERRADO_AT DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP");

    private static String tabla(String sql, String crear) {
        Matcher m = Pattern.compile(crear + " Progreso_dia (\\(.*?\\))(?=;|$)").matcher(String.join(";\n", sentencias(sql)));
        assertTrue(m.find(), crear);
        return m.group(1);
    }

    @Test void laVistaPreviaYLaComprobacionNoEscriben() throws Exception {
        for (String marca : List.of("-- 1) Vista previa", "-- 3) Comprobación"))
            for (String s : sentencias(seccion(leer(MIG), marca))) assertFalse(ESCRIBE.matcher(s).find(), s);
    }

    @Test void soloAnadeYSePuedeRepetir() throws Exception {
        List<String> s = sentencias(seccion(leer(MIG), "-- 2) Migración"));
        assertEquals(2, s.size(), s.toString());
        assertTrue(s.get(0).startsWith("CREATE TABLE IF NOT EXISTS Progreso_dia ("), s.get(0));
        assertTrue(s.get(1).startsWith("INSERT IGNORE INTO Parametro (CLAVE, VALOR) VALUES"), s.get(1));
    }

    /** El histórico empieza el día de la migración: lo de antes se da por cerrado, y repetirla no lo mueve (INSERT IGNORE). */
    @Test void daPorCerradoHastaAyer() throws Exception {
        assertTrue(sentencias(seccion(leer(MIG), "-- 2) Migración")).get(1).endsWith(AYER));
        assertTrue(String.join(";\n", sentencias(leer("crear_bd.sql"))).contains(AYER));
    }

    @Test void laTablaEsLaMismaQueEnCrearBd() throws Exception {
        String mig = tabla(leer(MIG), "CREATE TABLE IF NOT EXISTS");
        assertEquals(mig, tabla(leer("crear_bd.sql"), "CREATE TABLE"));
        for (String c : COLUMNAS) assertTrue(mig.contains(c + ","), c);
        assertTrue(mig.contains("PRIMARY KEY (ID_TEC, FECHA)"), mig);
        assertTrue(mig.contains("KEY idx_progreso_dia_fecha (FECHA)"), mig);
        assertTrue(mig.contains("FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE"), mig);
    }

    @Test void crearBdSePuedeRelanzar() throws Exception {
        List<String> s = sentencias(leer("crear_bd.sql"));
        assertTrue(indice(s, "DROP TABLE IF EXISTS Progreso_dia") < indice(s, "DROP TABLE IF EXISTS Tecnico"));
        assertTrue(indice(s, "CREATE TABLE Tecnico (") < indice(s, "CREATE TABLE Progreso_dia ("));
    }

    @Test void soloNombraLaBaseEnElUse() throws Exception {
        for (String s : sentencias(leer(MIG)))
            if (!s.equals("USE gestion_reparaciones")) assertFalse(s.contains("gestion_reparaciones"), s);
    }
}
```

- [ ] **Step 2: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='MigracionProgresoDiaTest'
```

Se espera: FALLA. Las que leen la migración, con `NoSuchFileException: sql\migracion-progreso-dia.sql`; `crearBdSePuedeRelanzar`, con
`no está: DROP TABLE IF EXISTS Progreso_dia`.

- [ ] **Step 3: Escribir la migración**

Crear `sql/migracion-progreso-dia.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-progreso-dia.sql — la foto de cada día de cada técnico (spec 2026-12-29-progreso-tecnicos-design §3) sobre una
-- base que YA TIENE LA 1.20.0. Solo añade: una tabla vacía y un parámetro. Se puede relanzar.
-- Antes de arrancar el servidor nuevo. El histórico empieza el día en que se lanza: lo de antes se da por cerrado.
-- Pasos, en orden: 1) Vista previa: COPIAR SU SALIDA AL GUION. 2) Migración. 3) Comprobación.
-- Vuelta atrás: no hace falta (el servidor anterior no lee ni la tabla ni el parámetro). Si se quieren quitar, con el servidor
-- anterior ya puesto: DROP TABLE Progreso_dia; DELETE FROM Parametro WHERE CLAVE = 'PROGRESO_CERRADO_HASTA';
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
SET SESSION lock_wait_timeout = 10;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT COUNT(*) AS tabla_ya FROM information_schema.TABLES
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Progreso_dia';                        -- 0 la primera vez, 1 si ya está
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE = 'PROGRESO_CERRADO_HASTA';               -- vacío la primera vez

-- 2) Migración ────────────────────────────────────────────────────────────────
CREATE TABLE IF NOT EXISTS Progreso_dia (
    ID_TEC        INT          NOT NULL,
    FECHA         DATE         NOT NULL,
    PCT           SMALLINT     NOT NULL,                   -- «% hecho» del panel, ya redondeado
    PCT_PENDIENTE SMALLINT     NOT NULL,                   -- lo que le quedaba, ya redondeado
    CON_OBJETIVO  BOOLEAN      NOT NULL,                   -- false: medido contra su nivel o la mediana
    HORAS         DECIMAL(4,2) NOT NULL,                   -- las del día, con la salida marcada
    PUNTOS        DECIMAL(7,2) NOT NULL,                   -- internos: nunca viajan a la vista del técnico
    CIEN          DECIMAL(7,2) NOT NULL,                   -- los puntos que eran su 100 % ese día
    CERRADO_AT    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_progreso_dia_fecha (FECHA),
    CONSTRAINT FK_PROGRESO_DIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
INSERT IGNORE INTO Parametro (CLAVE, VALOR) VALUES
    ('PROGRESO_CERRADO_HASTA', DATE_FORMAT(CURDATE() - INTERVAL 1 DAY, '%Y%m%d'));

-- 3) Comprobación (solo lee) ─────────────────────────────────────────────────
SELECT COUNT(*) AS columnas FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Progreso_dia';                        -- 9
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE = 'PROGRESO_CERRADO_HASTA';               -- ayer, como 20261229
SELECT COUNT(*) AS fotos FROM Progreso_dia;                                              -- 0 la primera vez
```

- [ ] **Step 4: Lo mismo en `sql/crear_bd.sql`**

Tres cambios. En los `DROP`, detrás de `DROP TABLE IF EXISTS Salida_dia;` (línea 17):

```sql
DROP TABLE IF EXISTS Progreso_dia;
```

Detrás del `INSERT INTO Parametro` de los `OBJ_…` (el que acaba en `('OBJ_MIN_OBJETIVO', 20);`, línea 377) y de una línea en blanco:

```sql
-- Último día con la foto de «Progreso_dia» hecha (yyyyMMdd): el histórico empieza el día en que se crea la base.
INSERT INTO Parametro (CLAVE, VALOR) VALUES
    ('PROGRESO_CERRADO_HASTA', DATE_FORMAT(CURDATE() - INTERVAL 1 DAY, '%Y%m%d'));
```

Detrás del `CREATE TABLE Salida_dia (…);` y antes del comentario de `Igualacion_glass`:

```sql
-- La foto de cada día de cada técnico: lo que ponía el panel de carga al acabarlo (1.21.0, spec 2026-12-29-progreso-tecnicos §3).
CREATE TABLE Progreso_dia (
    ID_TEC        INT          NOT NULL,
    FECHA         DATE         NOT NULL,
    PCT           SMALLINT     NOT NULL,                   -- «% hecho» del panel, ya redondeado
    PCT_PENDIENTE SMALLINT     NOT NULL,                   -- lo que le quedaba, ya redondeado
    CON_OBJETIVO  BOOLEAN      NOT NULL,                   -- false: medido contra su nivel o la mediana
    HORAS         DECIMAL(4,2) NOT NULL,                   -- las del día, con la salida marcada
    PUNTOS        DECIMAL(7,2) NOT NULL,                   -- internos: nunca viajan a la vista del técnico
    CIEN          DECIMAL(7,2) NOT NULL,                   -- los puntos que eran su 100 % ese día
    CERRADO_AT    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_progreso_dia_fecha (FECHA),
    CONSTRAINT FK_PROGRESO_DIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
```

- [ ] **Step 5: `docs/schema.md`**

Detrás de la línea de `Salida_dia` (línea 53), una línea nueva:

```markdown
- `Progreso_dia` (1.21.0: la foto de cada día de cada técnico, una por técnico y fecha —`PCT` y `PCT_PENDIENTE` como los ponía el panel de carga al acabar el día, ya redondeados; `CON_OBJETIVO`; `HORAS` del día con la salida marcada; `PUNTOS` y `CIEN`, internos—; la escribe el cierre de cada hora y no dice si el día suma o corta la racha: eso se decide al leerla; se borra con su técnico; ver `sql/migracion-progreso-dia.sql`)
```

Detrás de la línea de `Parametro` con las claves `OBJ_…` (línea 55), otra:

```markdown
- `Parametro`: clave `PROGRESO_CERRADO_HASTA` (1.21.0: el último día con su foto en `Progreso_dia`, como `20261229`; sin ella no se cierra ningún día)
```

- [ ] **Step 6: Verla pasar, con las vecinas que leen `crear_bd.sql`**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='Migracion*Test,Ddl*Test,Anchos*Test'
```

Se espera: sin fallos (con `-q` no sale resumen; el código de salida es 0).

- [ ] **Step 7: Commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1
git add sql/migracion-progreso-dia.sql sql/crear_bd.sql docs/schema.md src/test/java/com/reparaciones/servidor/rendimiento/MigracionProgresoDiaTest.java
git commit -m "feat(progreso): tabla Progreso_dia y PROGRESO_CERRADO_HASTA, con migración repetible" -- sql/migracion-progreso-dia.sql sql/crear_bd.sql docs/schema.md src/test/java/com/reparaciones/servidor/rendimiento/MigracionProgresoDiaTest.java
```

- [ ] **Step 8: Escribir la prueba de lo que seguía abierto en un instante**

Crear `src/test/java/com/reparaciones/servidor/dao/ReparacionDAOAbiertasAlTest.java`:

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.Test;
import org.springframework.jdbc.core.JdbcTemplate;

import java.sql.Timestamp;
import java.time.LocalDate;
import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/** Lo que seguía abierto en un instante, para cerrar el día (spec 2026-12-29-progreso-tecnicos §3.1). */
class ReparacionDAOAbiertasAlTest {

    private static final String ABIERTA_AL = "r.FECHA_ASIG < ? AND (r.FECHA_FIN IS NULL OR r.FECHA_FIN >= ?)";
    /** Medianoche de Madrid entre el 29 y el 30/12. */
    private static final Timestamp MEDIANOCHE =
            Timestamp.from(LocalDate.of(2026, 12, 30).atStartOfDay(Jornada.MADRID).toInstant());

    private static ReparacionDAO dao(JdbcTemplate jdbc) {
        return new ReparacionDAO(jdbc, mock(BorradorDAO.class), mock(MovimientoDAO.class));
    }

    /** Argumentos de cada jdbc.query, en orden y con los varargs expandidos: [sql, mapper, p1, p2…]. */
    private static List<List<Object>> consultas(JdbcTemplate jdbc) {
        return mockingDetails(jdbc).getInvocations().stream()
                .filter(i -> i.getMethod().getName().equals("query"))
                .map(i -> Arrays.asList(i.getArguments()))
                .toList();
    }

    @Test void traeLosTresTiposTambienLosPulidos() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        dao(jdbc).getAsignacionesAbiertasAl(MEDIANOCHE);
        List<List<Object>> qs = consultas(jdbc);
        assertEquals(3, qs.size());
        assertTrue(((String) qs.get(0).get(0)).contains(
                "WHERE r.ID_REP LIKE 'A%' AND r.ID_REP NOT LIKE 'AP%' AND r.ID_REP NOT LIKE 'AG%' AND " + ABIERTA_AL));
        assertTrue(((String) qs.get(1).get(0)).contains("WHERE r.ID_REP LIKE 'AG%' AND " + ABIERTA_AL));
        assertTrue(((String) qs.get(2).get(0)).contains("WHERE r.ID_REP LIKE 'AP%' AND " + ABIERTA_AL));
    }

    /** Creadas antes del instante y sin cerrar, o cerradas en él o después: el que se cierra a medianoche en punto ya cuenta
     *  como hecho del día siguiente, así que en este seguía pendiente. */
    @Test void elInstanteVaEnLasDosCondiciones() {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        dao(jdbc).getAsignacionesAbiertasAl(MEDIANOCHE);
        for (List<Object> q : consultas(jdbc)) {
            assertEquals(2, ((String) q.get(0)).chars().filter(c -> c == '?').count(), q.get(0).toString());
            assertEquals(List.of(MEDIANOCHE, MEDIANOCHE), q.subList(2, q.size()));
        }
    }

    /** Salvo esa condición, son las tres consultas del panel: así el cierre mide lo mismo que se veía. */
    @Test void loDemasEsIgualQueEnElPanel() {
        JdbcTemplate panel = mock(JdbcTemplate.class), cierre = mock(JdbcTemplate.class);
        ReparacionDAO p = dao(panel);
        p.getAsignaciones(null);
        p.getAsignacionesGlass(null);
        p.getAsignacionesPulido(null);
        dao(cierre).getAsignacionesAbiertasAl(MEDIANOCHE);
        List<Object> delPanel = consultas(panel).stream().map(q -> q.get(0)).toList();
        List<String> delCierre = consultas(cierre).stream()
                .map(q -> ((String) q.get(0)).replace(ABIERTA_AL, "r.FECHA_FIN IS NULL")).toList();
        assertEquals(delPanel, delCierre);
    }
}
```

- [ ] **Step 9: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='ReparacionDAOAbiertasAlTest'
```

Se espera: las tres FALLAN con `UnsupportedOperationException: Task S1`.

- [ ] **Step 10: Implementar `getAsignacionesAbiertasAl`**

En `ReparacionDAO.java`, los `GROUP BY` de las listas del panel pasan a constantes, para no copiarlos otra vez. El texto SQL de las
listas no cambia, y `getAsignacionesCompletadasHoy` no se toca.

`getAsignaciones` (línea 224) queda así, con su constante delante:

```java
    /** Agrupación y orden de la lista del panel ({@link #ASIGNACION_SELECT}). */
    private static final String GRUPO_ASIGNACION =
            " GROUP BY r.ID_REP, r.IMEI, t.NOMBRE, r.FECHA_ASIG, r.FECHA_FIN," +
            " r.ID_REP_ANTERIOR, r.ID_TEC, r.UPDATED_AT, tel.MODELO, r.COMENTARIO_ASIGNACION, tel.OBSERVACION, tel.UPDATED_AT, r.URGENTE, r.ES_CHASIS, r.POR_CERRAR, r.POR_CERRAR_AT, ta.NOMBRE, cli.NOMBRE, cliTel.NOMBRE ORDER BY r.FECHA_ASIG ASC";

    public List<ReparacionResumen> getAsignaciones(Integer idTecFilter) {
        if (idTecFilter != null) {
            return jdbc.query(ASIGNACION_SELECT + " AND r.ID_TEC = ?" + GRUPO_ASIGNACION, RESUMEN_MAPPER, idTecFilter);
        }
        return jdbc.query(ASIGNACION_SELECT + GRUPO_ASIGNACION, RESUMEN_MAPPER);
    }
```

`getAsignacionesGlass` (línea 1260) queda así, con la suya:

```java
    /** Agrupación y orden de la lista del panel ({@link #GLASS_ASIGNACION_SELECT}). */
    private static final String GRUPO_ASIGNACION_GLASS =
            " GROUP BY r.ID_REP, r.IMEI, t.NOMBRE, r.FECHA_ASIG, r.FECHA_FIN," +
            " r.ID_REP_ANTERIOR, r.ID_TEC, r.UPDATED_AT, tel.MODELO, r.COMENTARIO_ASIGNACION," +
            " tel.OBSERVACION, tel.UPDATED_AT, r.URGENTE, r.ES_CHASIS, r.ENTREGADO_AT, r.ENTREGADO_POR, ta.NOMBRE, cli.NOMBRE, cliTel.NOMBRE ORDER BY r.FECHA_ASIG ASC";

    public List<ReparacionResumen> getAsignacionesGlass(Integer idTecFilter) {
        if (idTecFilter != null)
            return jdbc.query(GLASS_ASIGNACION_SELECT + " AND r.ID_TEC = ?" + GRUPO_ASIGNACION_GLASS, RESUMEN_MAPPER, idTecFilter);
        return jdbc.query(GLASS_ASIGNACION_SELECT + GRUPO_ASIGNACION_GLASS, RESUMEN_MAPPER);
    }
```

Y el método del contrato (línea 258) sustituye entero al que lanza `UnsupportedOperationException`:

```java
    /** Asignaciones de los tres tipos (A, AG y AP) que estaban abiertas en ese instante: creadas antes y sin cerrar o cerradas
     *  después (spec 2026-12-29-progreso-tecnicos §3.1). */
    public List<ReparacionResumen> getAsignacionesAbiertasAl(java.sql.Timestamp instante) {
        List<ReparacionResumen> out = new ArrayList<>(jdbc.query(abiertasAl(ASIGNACION_SELECT) + GRUPO_ASIGNACION,
                RESUMEN_MAPPER, instante, instante));
        out.addAll(jdbc.query(abiertasAl(GLASS_ASIGNACION_SELECT) + GRUPO_ASIGNACION_GLASS, RESUMEN_MAPPER, instante, instante));
        out.addAll(jdbc.query(abiertasAl(ASIGNACION_PULIDO_SELECT) + " ORDER BY r.FECHA_ASIG ASC", RESUMEN_MAPPER, instante, instante));
        return out;
    }

    /** El SELECT de una lista del panel con «abierta en ese instante» en vez de «abierta ahora»: dos parámetros, los dos el instante. */
    private static String abiertasAl(String select) {
        String sql = select.replace("r.FECHA_FIN IS NULL", "r.FECHA_ASIG < ? AND (r.FECHA_FIN IS NULL OR r.FECHA_FIN >= ?)");
        if (sql.equals(select))
            throw new IllegalStateException("Un SELECT de asignaciones cambió: revisar getAsignacionesAbiertasAl");
        return sql;
    }
```

> **Aviso:** la consulta sabe si la asignación estaba abierta en ese instante, pero lo demás de la fila es lo de ahora: a quién está
> asignada y cómo va su solicitud de pieza. Si se reasigna, se borra o llega la pieza entre medianoche y el cierre, cuenta como esté al
> cerrar. No se guarda cómo estaba antes, y el cierre corre en menos de una hora.

- [ ] **Step 11: Verla pasar, con las vecinas del DAO**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='ReparacionDAO*Test'
```

Se espera: sin fallos. `ReparacionDAOClienteLecturaTest`, `ReparacionDAOPorCerrarTest` y `ReparacionDAOEntregaGlassTest` comprueban que las
consultas de siempre y las de «completadas hoy» siguen igual.

- [ ] **Step 12: Commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1
git add src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java src/test/java/com/reparaciones/servidor/dao/ReparacionDAOAbiertasAlTest.java
git commit -m "feat(progreso): asignaciones de los tres tipos que seguían abiertas en un instante" -- src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java src/test/java/com/reparaciones/servidor/dao/ReparacionDAOAbiertasAlTest.java
```

- [ ] **Step 13: Escribir las pruebas de `RendimientoDAO`**

En `RendimientoDAOTest.java`, antes de la llave que cierra la clase (los imports que ya tiene bastan):

```java
    // ── Fotos de cada día (spec 2026-12-29-progreso-tecnicos §3) ──

    static final LocalDate D29 = LocalDate.of(2026, 12, 29);
    static final java.sql.Date SQL29 = java.sql.Date.valueOf(D29);

    @Test void cerrarDiaSustituyeSusFotosYLuegoLoDaPorCerrado() {
        dao.cerrarDia(D29, List.of(new FotoDia(1, D29, 104, 12, true, 8.5, 17.25, 16.58),
                new FotoDia(2, D29, 78, 0, false, 6.0, 9.1, 11.7)));
        InOrder orden = inOrder(jdbc);
        orden.verify(jdbc).update(contains("DELETE FROM Progreso_dia WHERE FECHA = ?"), eq(SQL29));
        orden.verify(jdbc).update(contains("INSERT INTO Progreso_dia (ID_TEC, FECHA, PCT, PCT_PENDIENTE, CON_OBJETIVO, HORAS,"
                + " PUNTOS, CIEN)"), eq(1), eq(SQL29), eq(104), eq(12), eq(true), eq(8.5), eq(17.25), eq(16.58));
        orden.verify(jdbc).update(contains("INSERT INTO Progreso_dia"), eq(2), eq(SQL29), eq(78), eq(0), eq(false), eq(6.0),
                eq(9.1), eq(11.7));
        orden.verify(jdbc).update(contains("VALUES ('PROGRESO_CERRADO_HASTA', ?)"), eq(20261229));
        verifyNoMoreInteractions(jdbc);
    }

    /** Un día sin nadie con horas (un domingo) también se cierra: si no, el cierre se quedaría parado en él. */
    @Test void unDiaSinFotosTambienQuedaCerrado() {
        dao.cerrarDia(LocalDate.of(2026, 12, 27), List.of());
        verify(jdbc).update(contains("DELETE FROM Progreso_dia"), eq(java.sql.Date.valueOf("2026-12-27")));
        verify(jdbc).update(contains("'PROGRESO_CERRADO_HASTA'"), eq(20261227));
        verifyNoMoreInteractions(jdbc);
    }

    @Test void repetirUnDiaViejoNoMueveElParametroHaciaAtras() {
        dao.cerrarDia(D29, List.of());
        verify(jdbc).update(contains("ON DUPLICATE KEY UPDATE VALOR = GREATEST(VALOR, VALUES(VALOR))"), eq(20261229));
    }

    /** Un día de minutos da porcentajes enormes: sin tope no cabrían en SMALLINT y ese día no se cerraría nunca. */
    @Test void unPorcentajeEnormeCabeEnLaColumna() {
        dao.cerrarDia(D29, List.of(new FotoDia(1, D29, 40000, 50000, true, 0.02, 12.0, 0.03)));
        verify(jdbc).update(contains("INSERT INTO Progreso_dia"), eq(1), eq(SQL29), eq(32767), eq(32767), eq(true), eq(0.02),
                eq(12.0), eq(0.03));
    }

    @SuppressWarnings("unchecked")
    @Test void lasFotosVanPorFechaYTecnico() throws Exception {
        var rs = mock(java.sql.ResultSet.class);
        when(rs.getInt("ID_TEC")).thenReturn(4);
        when(rs.getDate("FECHA")).thenReturn(SQL29);
        when(rs.getInt("PCT")).thenReturn(104);
        when(rs.getInt("PCT_PENDIENTE")).thenReturn(12);
        when(rs.getBoolean("CON_OBJETIVO")).thenReturn(true);
        when(rs.getDouble("HORAS")).thenReturn(8.5);
        when(rs.getDouble("PUNTOS")).thenReturn(17.25);
        when(rs.getDouble("CIEN")).thenReturn(16.58);
        when(jdbc.query(argThat((String q) -> q != null && q.contains("FROM Progreso_dia WHERE FECHA BETWEEN ? AND ?")
                        && q.endsWith("ORDER BY FECHA, ID_TEC")), any(RowMapper.class),
                eq(java.sql.Date.valueOf("2026-12-01")), eq(SQL29)))
                .thenAnswer(inv -> List.of(((RowMapper<FotoDia>) inv.getArgument(1)).mapRow(rs, 0)));
        assertEquals(List.of(new FotoDia(4, D29, 104, 12, true, 8.5, 17.25, 16.58)), dao.fotos(LocalDate.of(2026, 12, 1), D29));
    }

    @Test void laPrimeraFotoEsNullSiNoHayNinguna() {
        assertNull(dao.primeraFoto());
        when(jdbc.queryForObject(contains("SELECT MIN(FECHA) FROM Progreso_dia"), eq(java.sql.Date.class))).thenReturn(SQL29);
        assertEquals(D29, dao.primeraFoto());
    }

    @Test void cerradoHastaLeeElDiaDelParametroYEsNullSinLaMigracion() {
        assertNull(dao.cerradoHasta());
        when(jdbc.queryForList(contains("CLAVE = 'PROGRESO_CERRADO_HASTA'"), eq(Integer.class))).thenReturn(List.of(20261229));
        assertEquals(D29, dao.cerradoHasta());
        when(jdbc.queryForList(contains("CLAVE = 'PROGRESO_CERRADO_HASTA'"), eq(Integer.class))).thenReturn(List.of(20270101));
        assertEquals(LocalDate.of(2027, 1, 1), dao.cerradoHasta());
    }

    private static java.sql.ResultSet nivelDe(String mes, int idTec, double objetivo) throws Exception {
        var rs = mock(java.sql.ResultSet.class);
        when(rs.getString("MES")).thenReturn(mes);
        when(rs.getInt("ID_TEC")).thenReturn(idTec);
        when(rs.getString("PAPEL")).thenReturn("TALLER");
        when(rs.getObject("OBJETIVO")).thenReturn(objetivo);
        when(rs.getDouble("OBJETIVO")).thenReturn(objetivo);
        return rs;
    }

    @Test void losNivelesDeVariosMesesVanPorMesYTecnicoEnUnaConsulta() throws Exception {
        var a = nivelDe("2026-11", 1, 16.0);
        var b = nivelDe("2026-12", 1, 17.0);
        var c = nivelDe("2026-12", 2, 18.0);
        doAnswer(inv -> {
            RowCallbackHandler h = inv.getArgument(1);
            h.processRow(a);
            h.processRow(b);
            h.processRow(c);
            return null;
        }).when(jdbc).query(contains("FROM Objetivo_mes WHERE MES BETWEEN ? AND ?"), any(RowCallbackHandler.class),
                eq("2026-11"), eq("2026-12"));
        var m = dao.nivelesEntre(YearMonth.of(2026, 11), DIC);
        assertEquals(List.of(YearMonth.of(2026, 11), DIC), List.copyOf(m.keySet()));
        assertEquals(16.0, m.get(YearMonth.of(2026, 11)).get(1).objetivo());
        assertEquals(17.0, m.get(DIC).get(1).objetivo());
        assertEquals(18.0, m.get(DIC).get(2).objetivo());
    }
```

Y crear `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTransaccionTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.dao.DataAccessResourceFailureException;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DataSourceTransactionManager;
import org.springframework.test.context.junit.jupiter.SpringJUnitConfig;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.annotation.EnableTransactionManagement;

import javax.sql.DataSource;
import java.sql.Connection;
import java.sql.SQLException;
import java.time.LocalDate;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** El cierre de un día es todo o nada (spec 2026-12-29-progreso-tecnicos §3.1): el DAO real detrás del proxy @Transactional,
 *  con DataSource y Connection simulados para ver el commit y el rollback. Sin @Transactional en cerrarDia, falla. */
@SpringJUnitConfig(RendimientoDAOTransaccionTest.Config.class)
class RendimientoDAOTransaccionTest {

    private static final JdbcTemplate jdbc = mock(JdbcTemplate.class);
    private static final LocalDate DIA = LocalDate.of(2026, 12, 29);
    private static final List<FotoDia> FOTOS = List.of(new FotoDia(1, DIA, 104, 12, true, 8.5, 17.25, 16.58));

    @Configuration
    @EnableTransactionManagement
    static class Config {
        @Bean
        DataSource dataSource() {
            return mock(DataSource.class);
        }

        @Bean
        PlatformTransactionManager transactionManager(DataSource dataSource) {
            return new DataSourceTransactionManager(dataSource);
        }

        @Bean
        RendimientoDAO rendimientoDAO() {
            return new RendimientoDAO(jdbc);
        }
    }

    @Autowired RendimientoDAO dao;
    @Autowired DataSource dataSource;

    private Connection connection;

    @BeforeEach
    void resetMocks() throws SQLException {
        reset(dataSource, jdbc);
        connection = mock(Connection.class);
        when(dataSource.getConnection()).thenReturn(connection);
    }

    @Test void siFallaElParametroNoSeQuedanLasFotos() throws SQLException {
        when(jdbc.update(startsWith("INSERT INTO Parametro"), eq(20261229)))
                .thenThrow(new DataAccessResourceFailureException("BD caída"));

        assertThrows(DataAccessResourceFailureException.class, () -> dao.cerrarDia(DIA, FOTOS));

        verify(jdbc).update(startsWith("INSERT INTO Progreso_dia"), eq(1), any(), eq(104), eq(12), eq(true), eq(8.5), eq(17.25),
                eq(16.58));
        verify(connection).rollback();
        verify(connection, never()).commit();
    }

    @Test void elDiaEnteroVaEnUnSoloCommit() throws SQLException {
        dao.cerrarDia(DIA, FOTOS);

        verify(connection).commit();
        verify(connection, never()).rollback();
    }
}
```

- [ ] **Step 14: Verlas fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RendimientoDAOTest,RendimientoDAOTransaccionTest'
```

Se espera: FALLAN las nuevas, con `UnsupportedOperationException: Task S1` (en `siFallaElParametroNoSeQuedanLasFotos`, como «Unexpected
exception type thrown»). Las que ya estaban, pasan.

- [ ] **Step 15: Implementar los métodos de `RendimientoDAO`**

`niveles(mes)` (líneas 168-182) se queda con el mismo SQL, pero sus columnas y la lectura de la fila salen a dos piezas que también usa
`nivelesEntre`. Sustituir el método entero por:

```java
    private static final String COLUMNAS_NIVEL = "ID_TEC, PAPEL, PUNTOS, JORNADAS, NIVEL, USA_MEDIANA, MEDIA_GRUPO, MEJOR_GRUPO,"
            + " OBJETIVO, RACHA, RACHA_DESDE, RACHA_HASTA, RACHA_DIAS, SEMANA, SEMANA_DESDE, SEMANA_DIAS, REFERENCIA, ID_TEC_MEJOR,"
            + " P_PESO_MEDIA, P_PESO_REF, P_RACHA, P_MIN_EQUIPO";

    private static NivelGuardado nivel(java.sql.ResultSet rs) throws java.sql.SQLException {
        return new NivelGuardado(rs.getInt("ID_TEC"),
                rs.getString("PAPEL"), rs.getDouble("PUNTOS"), rs.getDouble("JORNADAS"), rs.getDouble("NIVEL"),
                rs.getBoolean("USA_MEDIANA"), dbl(rs, "MEDIA_GRUPO"), dbl(rs, "MEJOR_GRUPO"), dbl(rs, "OBJETIVO"),
                dbl(rs, "RACHA"), fecha(rs, "RACHA_DESDE"), fecha(rs, "RACHA_HASTA"), entero(rs, "RACHA_DIAS"),
                dbl(rs, "SEMANA"), fecha(rs, "SEMANA_DESDE"), entero(rs, "SEMANA_DIAS"), dbl(rs, "REFERENCIA"),
                entero(rs, "ID_TEC_MEJOR"), dbl(rs, "P_PESO_MEDIA"), dbl(rs, "P_PESO_REF"), entero(rs, "P_RACHA"),
                entero(rs, "P_MIN_EQUIPO"));
    }

    public Map<Integer, NivelGuardado> niveles(YearMonth mes) {
        Map<Integer, NivelGuardado> out = new LinkedHashMap<>();
        jdbc.query("SELECT " + COLUMNAS_NIVEL + " FROM Objetivo_mes WHERE MES = ?",
                (RowCallbackHandler) rs -> out.put(rs.getInt("ID_TEC"), nivel(rs)), mes.toString());
        return out;
    }
```

La sección «Fotos de cada día» (líneas 287-313) sustituye entera a la que lanza `UnsupportedOperationException`:

```java
    // ── Fotos de cada día (spec 2026-12-29-progreso-tecnicos §3) ──────────────

    /** Fotos entre dos días (incluidos), por fecha y técnico. */
    public List<FotoDia> fotos(LocalDate desde, LocalDate hasta) {
        return jdbc.query("SELECT ID_TEC, FECHA, PCT, PCT_PENDIENTE, CON_OBJETIVO, HORAS, PUNTOS, CIEN"
                        + " FROM Progreso_dia WHERE FECHA BETWEEN ? AND ? ORDER BY FECHA, ID_TEC",
                (rs, i) -> new FotoDia(rs.getInt("ID_TEC"), fecha(rs, "FECHA"), rs.getInt("PCT"), rs.getInt("PCT_PENDIENTE"),
                        rs.getBoolean("CON_OBJETIVO"), rs.getDouble("HORAS"), rs.getDouble("PUNTOS"), rs.getDouble("CIEN")),
                fecha(desde), fecha(hasta));
    }

    /** El primer día con alguna foto; null si no hay ninguna. */
    public LocalDate primeraFoto() {
        java.sql.Date d = jdbc.queryForObject("SELECT MIN(FECHA) FROM Progreso_dia", java.sql.Date.class);
        return d == null ? null : d.toLocalDate();
    }

    /** Último día cerrado (parámetro PROGRESO_CERRADO_HASTA); null si falta (sin la migración no se cierra nada). */
    public LocalDate cerradoHasta() {
        List<Integer> l = jdbc.queryForList("SELECT VALOR FROM Parametro WHERE CLAVE = 'PROGRESO_CERRADO_HASTA'", Integer.class);
        if (l.isEmpty()) return null;
        int v = l.get(0);
        return LocalDate.of(v / 10000, v / 100 % 100, v % 100);
    }

    /** Guarda las fotos de un día y lo da por cerrado, todo o nada. Repetirlo sustituye las fotos de ese día. */
    @Transactional
    public void cerrarDia(LocalDate dia, List<FotoDia> fotos) {
        jdbc.update("DELETE FROM Progreso_dia WHERE FECHA = ?", fecha(dia));
        for (FotoDia f : fotos)
            jdbc.update("INSERT INTO Progreso_dia (ID_TEC, FECHA, PCT, PCT_PENDIENTE, CON_OBJETIVO, HORAS, PUNTOS, CIEN)"
                            + " VALUES (?,?,?,?,?,?,?,?)",
                    f.idTec(), fecha(dia), smallint(f.pct()), smallint(f.pctPendiente()), f.conObjetivo(), f.horas(),
                    f.puntos(), f.cien());
        // GREATEST: repetir un día viejo no reabre los de después
        jdbc.update("INSERT INTO Parametro (CLAVE, VALOR) VALUES ('PROGRESO_CERRADO_HASTA', ?)"
                + " ON DUPLICATE KEY UPDATE VALOR = GREATEST(VALOR, VALUES(VALOR))", aaaammdd(dia));
    }

    /** Un día de minutos da porcentajes que no caben en la columna: sin tope, ese día no se cerraría nunca. */
    private static int smallint(int pct) {
        return Math.min(pct, Short.MAX_VALUE);
    }

    private static int aaaammdd(LocalDate dia) {
        return dia.getYear() * 10000 + dia.getMonthValue() * 100 + dia.getDayOfMonth();
    }

    /** Los niveles guardados de cada mes, de {@code desde} a {@code hasta} (incluidos): mes → técnico → nivel, en orden de mes. */
    public SortedMap<YearMonth, Map<Integer, NivelGuardado>> nivelesEntre(YearMonth desde, YearMonth hasta) {
        SortedMap<YearMonth, Map<Integer, NivelGuardado>> out = new TreeMap<>();
        jdbc.query("SELECT MES, " + COLUMNAS_NIVEL + " FROM Objetivo_mes WHERE MES BETWEEN ? AND ? ORDER BY MES, ID_TEC",
                (RowCallbackHandler) rs -> out.computeIfAbsent(YearMonth.parse(rs.getString("MES")), k -> new LinkedHashMap<>())
                        .put(rs.getInt("ID_TEC"), nivel(rs)),
                desde.toString(), hasta.toString());
        return out;
    }
```

- [ ] **Step 16: Verlas pasar, con las vecinas que usan el DAO**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='Rendimiento*Test,Migracion*Test,ReparacionDAO*Test'
```

Se espera: sin fallos.

- [ ] **Step 17: Commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s1
git add src/main/java/com/reparaciones/servidor/rendimiento/RendimientoDAO.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTest.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTransaccionTest.java
git commit -m "feat(progreso): leer y guardar las fotos de cada día, todo o nada, y los niveles de varios meses" -- src/main/java/com/reparaciones/servidor/rendimiento/RendimientoDAO.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTest.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTransaccionTest.java
```

---

### Task S2: El resultado de un día, la racha y el histórico

Se trabaja en el worktree `C:/Users/dev/Documents/wt/progreso-s2` (rama `tmp_progreso_s2`). Todas las rutas son relativas a él y todas
las órdenes se lanzan desde ahí (Git Bash). No depende de S1: `RendimientoDAO` va simulado en las pruebas.

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/ResultadoDia.java` (entero)
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/RachaDias.java` (entero)
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/HistoricoProgreso.java` (entero)
- `src/main/java/com/reparaciones/servidor/rendimiento/FotoDia.java`: `redondeado` ya está hecho; solo le falta su prueba
- Test (create): `src/test/java/com/reparaciones/servidor/rendimiento/FotoDiaTest.java`
- Test (create): `src/test/java/com/reparaciones/servidor/rendimiento/ResultadoDiaTest.java`
- Test (create): `src/test/java/com/reparaciones/servidor/rendimiento/RachaDiasTest.java`
- Test (create): `src/test/java/com/reparaciones/servidor/rendimiento/HistoricoProgresoTest.java`

**Interfaces:**
- Consumes (ya existen):
  - `RendimientoDAO`: `LocalDate primeraFoto()`, `List<FotoDia> fotos(LocalDate desde, LocalDate hasta)`
  - `AusenciaDAO`: `Map<Integer, Set<LocalDate>> entre(LocalDate desde, LocalDate hasta)`, `Set<LocalDate> deTecnico(int idTec, LocalDate desde, LocalDate hasta)`
  - `HorarioDAO`: `Map<Integer, Periodos> todos()`, `Periodos periodos(int idTec)`
  - `CalendarioLaboral`: `Set<LocalDate> festivos()`
  - `Ausencias` (paquete `administracion`): `static Predicate<LocalDate> laborable(Periodos periodos, Set<LocalDate> festivos)`
- Produces (firmas del contrato, no se cambian):
  - `static ResultadoDia ResultadoDia.de(ResultadoDia.Situacion s, FotoDia foto)`
  - `static RachaDias.Resumen RachaDias.de(SortedMap<LocalDate, RachaDias.Dia> dias)`
  - `Map<Integer, SortedMap<LocalDate, RachaDias.Dia>> HistoricoProgreso.todos(LocalDate hasta)`
  - `boolean HistoricoProgreso.laborable(int idTec, LocalDate dia)`

Calendario de las pruebas: el 21/12/2026 y el 28/12/2026 son lunes; el 25/12/2026, viernes y festivo.

- [ ] **Step 1: Escribir las pruebas del redondeo y del resultado del día**

Crear `src/test/java/com/reparaciones/servidor/rendimiento/FotoDiaTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

/** El redondeo del panel (spec 2026-12-29-progreso-tecnicos §3 y D3). */
class FotoDiaTest {

    @Test void redondeaComoElPanel() {
        assertEquals(100, FotoDia.redondeado(99.5));
        assertEquals(99, FotoDia.redondeado(99.49));
        assertEquals(99, FotoDia.redondeado(99.496));     // con dos decimales sería 99,50 y contaría sin haber llegado
        assertEquals(0, FotoDia.redondeado(0));
        assertEquals(152, FotoDia.redondeado(151.7));
    }
}
```

Crear `src/test/java/com/reparaciones/servidor/rendimiento/ResultadoDiaTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.rendimiento.ResultadoDia.Situacion;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;

import static com.reparaciones.servidor.rendimiento.ResultadoDia.*;
import static org.junit.jupiter.api.Assertions.*;

/** Qué hace un día cerrado con la racha (spec 2026-12-29-progreso-tecnicos §4). */
class ResultadoDiaTest {

    static final Situacion NORMAL = new Situacion(false, true, false);

    static FotoDia foto(int pct, int pendiente, boolean conObjetivo) {
        return new FotoDia(1, LocalDate.of(2026, 12, 21), pct, pendiente, conObjetivo, 9, 0, 0);
    }

    @Test void conEl100SumaAunqueLeQuedeTrabajo() {
        assertEquals(SUMA, ResultadoDia.de(NORMAL, foto(100, 40, true)));
        assertEquals(SUMA, ResultadoDia.de(NORMAL, foto(153, 0, true)));
    }

    @Test void sinLlegarCortaSiLeQuedabaTrabajo() {
        assertEquals(CORTA, ResultadoDia.de(NORMAL, foto(99, 1, true)));
        assertEquals(CORTA, ResultadoDia.de(NORMAL, foto(0, 80, true)));
    }

    @Test void sinLlegarPeroConTodoTerminadoNiSumaNiCorta() {
        assertEquals(TERMINADO, ResultadoDia.de(NORMAL, foto(78, 0, true)));
        assertEquals(TERMINADO, ResultadoDia.de(NORMAL, foto(0, 0, true)));     // no tenía nada
    }

    @Test void sinFotoOSinObjetivoEsNeutro() {
        assertEquals(SIN_FOTO, ResultadoDia.de(NORMAL, null));
        assertEquals(SIN_OBJETIVO, ResultadoDia.de(NORMAL, foto(120, 0, false)));
        assertEquals(SIN_OBJETIVO, ResultadoDia.de(NORMAL, foto(40, 60, false)));
    }

    /** Un día que no le tocaba trabajar no cuenta ni para bien ni para mal, tenga la foto que tenga. */
    @Test void elDiaQueNoSeTrabajaVaAntesQueLaFoto() {
        for (FotoDia f : new FotoDia[]{null, foto(120, 0, true), foto(30, 70, true), foto(120, 0, false)}) {
            assertEquals(NO_LABORABLE, ResultadoDia.de(new Situacion(false, false, false), f));
            assertEquals(FESTIVO, ResultadoDia.de(new Situacion(true, true, false), f));
            assertEquals(NO_VINO, ResultadoDia.de(new Situacion(false, true, true), f));
        }
    }

    @Test void siCoincidenVariosMotivosVaPrimeroElHorarioYLuegoElFestivo() {
        assertEquals(NO_LABORABLE, ResultadoDia.de(new Situacion(true, false, true), null));
        assertEquals(FESTIVO, ResultadoDia.de(new Situacion(true, true, true), null));
    }

    @Test void soloSumaYCortaMuevenLaRacha() {
        for (ResultadoDia r : values()) assertEquals(r != SUMA && r != CORTA, r.neutro(), r.name());
    }
}
```

- [ ] **Step 2: Verlas fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='FotoDiaTest,ResultadoDiaTest'
```

Se espera: FALLAN las de `ResultadoDiaTest` que llaman a `de`, con `UnsupportedOperationException: Task S2`. `FotoDiaTest` y
`soloSumaYCortaMuevenLaRacha` pasan ya: `redondeado` y `neutro` venían hechos en los contratos.

- [ ] **Step 3: Implementar `ResultadoDia`**

`ResultadoDia.java` queda así:

```java
package com.reparaciones.servidor.rendimiento;

/** Qué hace un día cerrado con la racha (spec 2026-12-29-progreso-tecnicos §4). Solo SUMA suma y solo CORTA corta; los demás son
 *  neutros y dicen por qué. Puro. */
public enum ResultadoDia {
    SUMA, CORTA, TERMINADO, NO_VINO, FESTIVO, NO_LABORABLE, SIN_OBJETIVO, SIN_FOTO;

    public boolean neutro() {
        return this != SUMA && this != CORTA;
    }

    /** Lo que se sabe hoy de ese día para ese técnico: festivo, con franja en su horario (de lunes a viernes) y si no vino. */
    public record Situacion(boolean festivo, boolean conFranja, boolean ausente) {}

    /** @param foto la del día, o null si no se guardó */
    public static ResultadoDia de(Situacion s, FotoDia foto) {
        if (!s.conFranja()) return NO_LABORABLE;
        if (s.festivo()) return FESTIVO;
        if (s.ausente()) return NO_VINO;
        if (foto == null) return SIN_FOTO;
        if (!foto.conObjetivo()) return SIN_OBJETIVO;
        if (foto.pct() >= 100) return SUMA;
        return foto.pctPendiente() == 0 ? TERMINADO : CORTA;
    }
}
```

- [ ] **Step 4: Verlas pasar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='FotoDiaTest,ResultadoDiaTest'
```

Se espera: sin fallos (con `-q` no sale resumen; el código de salida es 0).

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2
git add src/main/java/com/reparaciones/servidor/rendimiento/ResultadoDia.java src/test/java/com/reparaciones/servidor/rendimiento/ResultadoDiaTest.java src/test/java/com/reparaciones/servidor/rendimiento/FotoDiaTest.java
git commit -m "feat(progreso): qué hace un día cerrado con la racha" -- src/main/java/com/reparaciones/servidor/rendimiento/ResultadoDia.java src/test/java/com/reparaciones/servidor/rendimiento/ResultadoDiaTest.java src/test/java/com/reparaciones/servidor/rendimiento/FotoDiaTest.java
```

- [ ] **Step 6: Escribir la prueba de la racha**

Crear `src/test/java/com/reparaciones/servidor/rendimiento/RachaDiasTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.rendimiento.RachaDias.Dia;
import com.reparaciones.servidor.rendimiento.RachaDias.Tramo;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.util.List;
import java.util.SortedMap;
import java.util.TreeMap;

import static com.reparaciones.servidor.rendimiento.ResultadoDia.*;
import static org.junit.jupiter.api.Assertions.*;

/** Racha de días al 100 % (spec 2026-12-29-progreso-tecnicos §4). El 2026-12-21 es lunes. */
class RachaDiasTest {

    static final LocalDate L = LocalDate.of(2026, 12, 21);

    /** Un día detrás de otro desde el lunes L. */
    static SortedMap<LocalDate, Dia> dias(ResultadoDia... rs) {
        SortedMap<LocalDate, Dia> out = new TreeMap<>();
        for (int i = 0; i < rs.length; i++) {
            Integer pct = switch (rs[i]) {
                case SUMA -> 110;
                case CORTA -> 80 + i;
                case TERMINADO -> 60;
                default -> null;
            };
            out.put(L.plusDays(i), new Dia(rs[i], pct));
        }
        return out;
    }

    @Test void sinDiasNoHayRacha() {
        var r = RachaDias.de(new TreeMap<>());
        assertEquals(List.of(), r.tramos());
        assertNull(r.actual());
        assertNull(r.mejor());
        assertEquals(0, r.diasActual());
        assertEquals(0, r.diasMejor());
    }

    @Test void cuentaLosQueSumanYLosNeutrosNiSumanNiCortan() {
        // de lunes a jueves, festivo, fin de semana y lunes
        var r = RachaDias.de(dias(SUMA, TERMINADO, SUMA, NO_VINO, FESTIVO, NO_LABORABLE, NO_LABORABLE, SUMA));
        assertEquals(new Tramo(L, L.plusDays(7), 3, null, null), r.actual());
        assertEquals(r.actual(), r.mejor());
        assertEquals(List.of(r.actual()), r.tramos());
    }

    @Test void loNeutroDeLosExtremosNoAlargaElTramo() {
        var r = RachaDias.de(dias(SIN_FOTO, SUMA, SUMA, SIN_OBJETIVO, SIN_FOTO));
        assertEquals(new Tramo(L.plusDays(1), L.plusDays(2), 2, null, null), r.actual());
    }

    @Test void elQueCortaCierraElTramoConSuDiaYSuPorcentaje() {
        var r = RachaDias.de(dias(SUMA, SUMA, NO_VINO, CORTA));
        assertNull(r.actual());
        assertEquals(0, r.diasActual());
        assertEquals(List.of(new Tramo(L, L.plusDays(1), 2, L.plusDays(3), 83)), r.tramos());
        assertEquals(2, r.diasMejor());
    }

    @Test void variosCortesSeguidosNoDejanTramosVacios() {
        var r = RachaDias.de(dias(CORTA, CORTA, SUMA, CORTA, CORTA, SUMA));
        assertEquals(List.of(new Tramo(L.plusDays(5), L.plusDays(5), 1, null, null),
                new Tramo(L.plusDays(2), L.plusDays(2), 1, L.plusDays(3), 83)), r.tramos());
    }

    @Test void laMejorEsLaMasLargaYVanDeLaMasRecienteALaMasAntigua() {
        var r = RachaDias.de(dias(SUMA, SUMA, SUMA, CORTA, SUMA, CORTA, SUMA, SUMA));
        assertEquals(List.of(2, 1, 3), r.tramos().stream().map(Tramo::dias).toList());
        assertEquals(L, r.mejor().desde());
        assertEquals(3, r.diasMejor());
        assertEquals(2, r.diasActual());
    }

    @Test void laQueEstaEnCursoPuedeSerLaMejor() {
        var r = RachaDias.de(dias(SUMA, CORTA, SUMA, SUMA));
        assertSame(r.actual(), r.mejor());
    }

    @Test void siEmpatanLaMejorEsLaMasReciente() {
        var r = RachaDias.de(dias(SUMA, SUMA, CORTA, SUMA, SUMA, CORTA));
        assertEquals(L.plusDays(3), r.mejor().desde());
    }

    /** Se marca después que ese día no vino: deja de cortar y los dos tramos pasan a ser uno. */
    @Test void unaAusenciaPuestaDespuesJuntaLaRacha() {
        SortedMap<LocalDate, Dia> d = dias(SUMA, SUMA, CORTA, SUMA);
        assertEquals(1, RachaDias.de(d).diasActual());
        d.put(L.plusDays(2), new Dia(NO_VINO, 82));
        assertEquals(new Tramo(L, L.plusDays(3), 3, null, null), RachaDias.de(d).actual());
    }
}
```

- [ ] **Step 7: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RachaDiasTest'
```

Se espera: FALLAN todas con `UnsupportedOperationException: Task S2`.

- [ ] **Step 8: Implementar `RachaDias`**

`RachaDias.java` queda así:

```java
package com.reparaciones.servidor.rendimiento;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.SortedMap;

/** Racha de días al 100 % (spec 2026-12-29-progreso-tecnicos §4). No es la de las mejores jornadas seguidas ({@link Rachas}, «Mejor
 *  tramo» en la web). Puro. */
public final class RachaDias {

    private RachaDias() {}

    /** Una racha: su primer y su último día que suman, cuántos suman y el día que la cortó con su porcentaje (null si sigue). */
    public record Tramo(LocalDate desde, LocalDate hasta, int dias, LocalDate corte, Integer pctCorte) {}

    /** tramos: de la más reciente a la más antigua. actual: la que sigue abierta, o null si no hay ningún día que sume desde el
     *  último que corta. mejor: la más larga (la más reciente si empatan), o null sin ninguna. */
    public record Resumen(List<Tramo> tramos, Tramo actual, Tramo mejor) {
        public int diasActual() {
            return actual == null ? 0 : actual.dias();
        }

        public int diasMejor() {
            return mejor == null ? 0 : mejor.dias();
        }
    }

    /** Un día cerrado con su resultado y su porcentaje (null sin foto). */
    public record Dia(ResultadoDia resultado, Integer pct) {}

    public static Resumen de(SortedMap<LocalDate, Dia> dias) {
        List<Tramo> tramos = new ArrayList<>();
        LocalDate desde = null, hasta = null;
        int n = 0;
        for (Map.Entry<LocalDate, Dia> e : dias.entrySet()) {
            Dia d = e.getValue();
            if (d.resultado() == ResultadoDia.SUMA) {
                if (n == 0) desde = e.getKey();
                hasta = e.getKey();
                n++;
            } else if (d.resultado() == ResultadoDia.CORTA && n > 0) {
                tramos.add(new Tramo(desde, hasta, n, e.getKey(), d.pct()));
                n = 0;
            }
        }
        Tramo actual = n > 0 ? new Tramo(desde, hasta, n, null, null) : null;
        if (actual != null) tramos.add(actual);
        Collections.reverse(tramos);
        Tramo mejor = null;
        for (Tramo t : tramos) if (mejor == null || t.dias() > mejor.dias()) mejor = t;   // va de reciente a antigua: gana la reciente
        return new Resumen(List.copyOf(tramos), actual, mejor);
    }
}
```

- [ ] **Step 9: Verla pasar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RachaDiasTest'
```

Se espera: sin fallos.

- [ ] **Step 10: Commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2
git add src/main/java/com/reparaciones/servidor/rendimiento/RachaDias.java src/test/java/com/reparaciones/servidor/rendimiento/RachaDiasTest.java
git commit -m "feat(progreso): racha actual, mejor racha y sus tramos" -- src/main/java/com/reparaciones/servidor/rendimiento/RachaDias.java src/test/java/com/reparaciones/servidor/rendimiento/RachaDiasTest.java
```

- [ ] **Step 11: Escribir la prueba del histórico**

Crear `src/test/java/com/reparaciones/servidor/rendimiento/HistoricoProgresoTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.rendimiento.RachaDias.Dia;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.SortedMap;

import static com.reparaciones.servidor.rendimiento.ResultadoDia.*;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/** Las fotos leídas con las ausencias, los festivos y los horarios de ahora (spec 2026-12-29-progreso-tecnicos §4). */
class HistoricoProgresoTest {

    /** Lunes 21/12; el viernes 25 es festivo; el 28 vuelve a ser lunes. */
    static final LocalDate LUN = LocalDate.of(2026, 12, 21), MAR = LUN.plusDays(1), MIE = LUN.plusDays(2), JUE = LUN.plusDays(3),
            VIE = LUN.plusDays(4), SAB = LUN.plusDays(5), DOM = LUN.plusDays(6), LUN2 = LUN.plusDays(7);
    static final int A = 1, B = 2;

    final RendimientoDAO dao = mock(RendimientoDAO.class);
    final AusenciaDAO ausencias = mock(AusenciaDAO.class);
    final HorarioDAO horarios = mock(HorarioDAO.class);
    final CalendarioLaboral calendario = mock(CalendarioLaboral.class);
    final HistoricoProgreso historico = new HistoricoProgreso(dao, ausencias, horarios, calendario);

    static FotoDia foto(int idTec, LocalDate dia, int pct, int pendiente) {
        return new FotoDia(idTec, dia, pct, pendiente, true, 9, 0, 0);
    }

    /** Horario propio de martes y sábado, de 9:00 a 14:00. */
    static Periodos martesYSabado() {
        var f = new Horario.Franja(LocalTime.of(9, 0), LocalTime.of(14, 0));
        return new Periodos(List.of(new Periodos.Periodo(LocalDate.of(2026, 1, 1),
                new Horario(Map.of(DayOfWeek.TUESDAY, f, DayOfWeek.SATURDAY, f), true))));
    }

    @BeforeEach void base() {
        when(calendario.festivos()).thenReturn(Set.of(VIE));
        when(horarios.todos()).thenReturn(Map.of());
        when(horarios.periodos(anyInt())).thenReturn(new Periodos(List.of()));
        when(ausencias.entre(LUN, LUN2)).thenReturn(Map.of());
        when(dao.primeraFoto()).thenReturn(LUN);
    }

    @Test void sinFotosNoHayHistoricoNiMasConsultas() {
        when(dao.primeraFoto()).thenReturn(null);
        assertEquals(Map.of(), historico.todos(LUN2));
        verify(dao, never()).fotos(any(), any());
        verifyNoInteractions(ausencias, horarios, calendario);
    }

    /** El primer día: la primera foto es de después del día que se pide. */
    @Test void hastaAntesDeLaPrimeraFotoVaVacio() {
        assertEquals(Map.of(), historico.todos(LUN.minusDays(1)));
        verify(dao, never()).fotos(any(), any());
    }

    @Test void cadaDiaSaleConSuResultadoYSuPorcentaje() {
        when(dao.fotos(LUN, LUN2)).thenReturn(List.of(foto(A, LUN, 104, 20), foto(A, MAR, 78, 0), foto(A, MIE, 120, 0),
                foto(A, LUN2, 70, 30)));
        when(ausencias.entre(LUN, LUN2)).thenReturn(Map.of(A, Set.of(MIE)));
        SortedMap<LocalDate, Dia> d = historico.todos(LUN2).get(A);
        assertEquals(List.of(LUN, MAR, MIE, JUE, VIE, SAB, DOM, LUN2), List.copyOf(d.keySet()));
        assertEquals(new Dia(SUMA, 104), d.get(LUN));
        assertEquals(new Dia(TERMINADO, 78), d.get(MAR));
        assertEquals(new Dia(NO_VINO, 120), d.get(MIE));            // vino a ratos: con la ausencia puesta, no suma
        assertEquals(new Dia(SIN_FOTO, null), d.get(JUE));
        assertEquals(new Dia(FESTIVO, null), d.get(VIE));
        assertEquals(new Dia(NO_LABORABLE, null), d.get(SAB));
        assertEquals(new Dia(NO_LABORABLE, null), d.get(DOM));
        assertEquals(new Dia(CORTA, 70), d.get(LUN2));
    }

    /** Se quita la ausencia después: el mismo día, con la misma foto, vuelve a contar. */
    @Test void quitarLaAusenciaCambiaElResultadoSinTocarLaFoto() {
        when(dao.fotos(LUN, LUN2)).thenReturn(List.of(foto(A, MIE, 120, 0)));
        when(ausencias.entre(LUN, LUN2)).thenReturn(Map.of(A, Set.of(MIE))).thenReturn(Map.of());
        assertEquals(new Dia(NO_VINO, 120), historico.todos(LUN2).get(A).get(MIE));
        assertEquals(new Dia(SUMA, 120), historico.todos(LUN2).get(A).get(MIE));
    }

    @Test void cadaTecnicoVaConSuHorarioYSusAusencias() {
        when(dao.fotos(LUN, LUN2)).thenReturn(List.of(foto(A, LUN, 100, 0), foto(B, LUN, 100, 0), foto(A, MAR, 100, 0),
                foto(B, MAR, 100, 0), foto(B, SAB, 100, 0)));
        when(horarios.todos()).thenReturn(Map.of(B, martesYSabado()));
        when(ausencias.entre(LUN, LUN2)).thenReturn(Map.of(A, Set.of(MAR)));
        var h = historico.todos(LUN2);
        assertEquals(Set.of(A, B), h.keySet());
        assertEquals(SUMA, h.get(A).get(LUN).resultado());
        assertEquals(NO_VINO, h.get(A).get(MAR).resultado());
        assertEquals(NO_LABORABLE, h.get(B).get(LUN).resultado());   // no trabaja los lunes
        assertEquals(SUMA, h.get(B).get(MAR).resultado());
        assertEquals(NO_LABORABLE, h.get(B).get(SAB).resultado());   // el sábado no cuenta aunque tenga franja
    }

    /** Todos empiezan el primer día del taller, aunque su primera foto sea posterior. */
    @Test void quienEmpiezaDespuesTieneLosDiasDeAntesSinFoto() {
        when(dao.fotos(LUN, LUN2)).thenReturn(List.of(foto(A, LUN, 100, 0), foto(B, MIE, 100, 0)));
        var b = historico.todos(LUN2).get(B);
        assertEquals(LUN, b.firstKey());
        assertEquals(new Dia(SIN_FOTO, null), b.get(LUN));
    }

    /** Quien lo pide añade hoy en vivo a su copia. */
    @Test void losDiasSePuedenCompletarConHoySinTocarLosDeOtraLectura() {
        when(dao.fotos(LUN, LUN2)).thenReturn(List.of(foto(A, LUN2, 100, 0)));
        SortedMap<LocalDate, Dia> d = historico.todos(LUN2).get(A);
        d.put(LUN2.plusDays(1), new Dia(SUMA, 103));
        assertEquals(2, RachaDias.de(d).diasActual());
        assertEquals(LUN2, historico.todos(LUN2).get(A).lastKey());
    }

    @Test void unaSolaConsultaDeCadaCosaParaTodosLosTecnicos() {
        when(dao.fotos(LUN, LUN2)).thenReturn(List.of(foto(A, LUN, 100, 0), foto(B, LUN, 100, 0)));
        historico.todos(LUN2);
        verify(dao).primeraFoto();
        verify(dao).fotos(LUN, LUN2);
        verify(ausencias).entre(LUN, LUN2);
        verify(horarios).todos();
        verify(calendario).festivos();
        verifyNoMoreInteractions(dao, ausencias, horarios, calendario);
    }

    @Test void laborableEsDeLunesAViernesNoFestivoConFranjaYSinAusencia() {
        when(horarios.periodos(B)).thenReturn(martesYSabado());
        when(ausencias.deTecnico(A, MIE, MIE)).thenReturn(Set.of(MIE));
        assertTrue(historico.laborable(A, LUN));
        assertFalse(historico.laborable(A, MIE), "ausente");
        assertFalse(historico.laborable(A, VIE), "festivo");
        assertFalse(historico.laborable(A, SAB), "sábado");
        assertFalse(historico.laborable(B, LUN), "sin franja");
        assertTrue(historico.laborable(B, MAR));
        assertFalse(historico.laborable(B, SAB), "sábado con franja");
    }
}
```

- [ ] **Step 12: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='HistoricoProgresoTest'
```

Se espera: FALLA al compilar las pruebas: `constructor HistoricoProgreso in class … cannot be applied to given types`.

- [ ] **Step 13: Implementar `HistoricoProgreso`**

`HistoricoProgreso.java` queda así:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.administracion.Ausencias;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Periodos;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.SortedMap;
import java.util.TreeMap;
import java.util.function.Predicate;

/** Los días ya cerrados de cada técnico con su resultado (spec 2026-12-29-progreso-tecnicos §4): las fotos leídas con las ausencias,
 *  los festivos y los horarios de ahora. Lo usan la vista del técnico y la del responsable, para que la racha sea la misma. */
@Service
public class HistoricoProgreso {

    /** Quien no tiene periodos va con el horario del taller. */
    private static final Periodos SIN_PERIODOS = new Periodos(List.of());

    private final RendimientoDAO dao;
    private final AusenciaDAO ausenciaDao;
    private final HorarioDAO horarioDao;
    private final CalendarioLaboral calendario;

    public HistoricoProgreso(RendimientoDAO dao, AusenciaDAO ausenciaDao, HorarioDAO horarioDao, CalendarioLaboral calendario) {
        this.dao = dao;
        this.ausenciaDao = ausenciaDao;
        this.horarioDao = horarioDao;
        this.calendario = calendario;
    }

    /** Por técnico con alguna foto, todos los días desde la primera foto del taller hasta {@code hasta} (incluido), en orden. Un día
     *  sin foto sale igual, con su motivo. Vacío si aún no hay ninguna foto. Los días de cada técnico son una copia: quien los pide
     *  puede añadirles hoy. */
    public Map<Integer, SortedMap<LocalDate, RachaDias.Dia>> todos(LocalDate hasta) {
        LocalDate primera = dao.primeraFoto();
        if (primera == null || hasta.isBefore(primera)) return Map.of();
        Map<Integer, Map<LocalDate, FotoDia>> fotos = new HashMap<>();
        for (FotoDia f : dao.fotos(primera, hasta)) fotos.computeIfAbsent(f.idTec(), k -> new HashMap<>()).put(f.fecha(), f);
        Map<Integer, Set<LocalDate>> ausencias = ausenciaDao.entre(primera, hasta);
        Map<Integer, Periodos> horarios = horarioDao.todos();
        Set<LocalDate> festivos = calendario.festivos();
        Map<Integer, SortedMap<LocalDate, RachaDias.Dia>> out = new HashMap<>();
        fotos.forEach((id, suyas) -> {
            // sin festivos: van aparte, para que el motivo sea «festivo» y no «no laborable»
            Predicate<LocalDate> conFranja = Ausencias.laborable(horarios.getOrDefault(id, SIN_PERIODOS), Set.of());
            Set<LocalDate> noVino = ausencias.getOrDefault(id, Set.of());
            SortedMap<LocalDate, RachaDias.Dia> dias = new TreeMap<>();
            for (LocalDate d = primera; !d.isAfter(hasta); d = d.plusDays(1)) {
                FotoDia f = suyas.get(d);
                var s = new ResultadoDia.Situacion(festivos.contains(d), conFranja.test(d), noVino.contains(d));
                dias.put(d, new RachaDias.Dia(ResultadoDia.de(s, f), f == null ? null : f.pct()));
            }
            out.put(id, dias);
        });
        return out;
    }

    /** ¿Ese día es laborable para él? De lunes a viernes, no festivo, con franja en su horario y sin ausencia. */
    public boolean laborable(int idTec, LocalDate dia) {
        return Ausencias.laborable(horarioDao.periodos(idTec), calendario.festivos()).test(dia)
                && ausenciaDao.deTecnico(idTec, dia, dia).isEmpty();
    }
}
```

- [ ] **Step 14: Verla pasar, con todo lo de la tarea**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='HistoricoProgresoTest,RachaDiasTest,ResultadoDiaTest,FotoDiaTest,OpenApiContractTest'
```

Se espera: sin fallos. `OpenApiContractTest` levanta el contexto de Spring: comprueba que el servicio nuevo se crea con sus cuatro
dependencias.

- [ ] **Step 15: Commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s2
git add src/main/java/com/reparaciones/servidor/rendimiento/HistoricoProgreso.java src/test/java/com/reparaciones/servidor/rendimiento/HistoricoProgresoTest.java
git commit -m "feat(progreso): histórico de días con las ausencias, los festivos y los horarios de ahora" -- src/main/java/com/reparaciones/servidor/rendimiento/HistoricoProgreso.java src/test/java/com/reparaciones/servidor/rendimiento/HistoricoProgresoTest.java
```

### Task S3: La carga del panel en un solo sitio

El cálculo que hoy vive en `ReparacionController.getCargaTecnicos` pasa a `CargaPanelService`, sin cambiar la respuesta del panel. El servicio da
además la carga compartida (para la barra del técnico) y la de un día cerrado (para el cierre).

Se trabaja en `C:/Users/dev/Documents/wt/progreso-s3`. Todas las órdenes van desde ahí, con Git Bash:

```bash
cd /c/Users/dev/Documents/wt/progreso-s3
T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso
```

**Files**
- Modify: `src/main/java/com/reparaciones/servidor/avisos/AvisosTaller.java` (imports, campos en 36-39, `antesDeAvisar` y `avisarCambio` en 89-106)
- Modify: `src/main/java/com/reparaciones/servidor/service/CargaAsignacionesService.java` (imports y `cargar()`, 70-122)
- Modify: `src/main/java/com/reparaciones/servidor/service/CargaPanelService.java` (entero: hoy es el contrato vacío)
- Modify: `src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` (imports, constructor 41-80 y carga 142-217). Las
  anotaciones `@PreAuthorize` de `/historial` y `/imei/{imei}/ya-reparados` son de S4: no se tocan.
- Test (Modify): `src/test/java/com/reparaciones/servidor/avisos/AvisosTallerTest.java`
- Test (Create): `src/test/java/com/reparaciones/servidor/service/CargaAsignacionesServiceTest.java`
- Test (Create): `src/test/java/com/reparaciones/servidor/service/CargaPanelServiceTest.java`
- Test (Modify): `src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java` (solo una prueba nueva)
- Test (Modify, solo por el constructor de `ReparacionController`), los nueve de `src/test/java/com/reparaciones/servidor/controller/`:
  `FiltroTecnicoControllersTest`, `IdempotenciaReparacionControllerTest`, `PropiedadAsignacionControllersTest`,
  `ReparacionControllerCambiarTipoTest`, `ReparacionControllerContadoresTest`, `ReparacionControllerCorregirClienteTest`,
  `ReparacionControllerEliminarTest`, `ReparacionControllerEntregaGlassTest`, `ReparacionControllerPantallaRotaTest`

**Interfaces**
- Consumes:
  - `ReparacionDAO.getAsignacionesAbiertasAl(java.sql.Timestamp instante): List<ReparacionResumen>` (la hace S1; aquí va simulada)
  - `RendimientoService.cargaDeHoy(List<Asignacion>, List<Tecnico>, ToDoubleFunction<Integer>): CargaHoy` (ya existe)
  - `RendimientoService.cargaDe(LocalDate, List<Asignacion>, List<Tecnico>, ToDoubleFunction<Integer>): CargaHoy` (ya existe)
  - `HorarioDAO.vigentes(LocalDate)`, `AusenciaDAO.ausentesEl(LocalDate)`, `AusenciaDAO.salidasEl(LocalDate)`, `TecnicoDAO.getAllActivos()`
- Produces:
  - `CargaPanelService.Carga(LocalDate dia, CargaAsignacionesService.Estado estado, List<Tecnico> tecnicos, RendimientoService.CargaHoy puntos)`
  - `Carga deHoy()`, `Carga compartida()`, `Carga deDiaCerrado(LocalDate dia)`, `void olvidar()`,
    `CargaTecnicosRespuesta respuesta(Carga c, boolean verPuntos)`
  - `AvisosTaller.antesDeAvisar(Runnable accion)`
  - Nuevos, solo para `CargaPanelService`: `CargaAsignacionesService.cargar(LocalDate hoy)` y `cargarCerrado(LocalDate dia)`. `cargar()` sigue
    igual (la usa `GlassController`).
  - `CargaPanelService` tiene un segundo constructor público con `Clock` al final, para pruebas con la hora fija.

> **Aviso:** el panel usa `deHoy()` (recién calculada), no `compartida()`. El filtro que avisa de las escrituras no cubre `/api/usuarios/**`
> (ausencias y horarios), `/api/rendimiento/**` ni `/api/valores-dificultad`: con la compartida, el panel enseñaría hasta 10 s lo de antes de
> marcar una ausencia, y hoy no lo hace. La barra del técnico sí puede ir hasta 10 s por detrás en esos cambios.

> **Aviso:** al mover el cálculo, `ReparacionController` deja de usar `TecnicoDAO`, `CargaAsignacionesService` y `RendimientoService`. Salen
> del constructor y entra `CargaPanelService`: por eso cambian los nueve tests que lo construyen a mano. Los de contexto
> (`CargaTecnicosControllerTest`, `PrediccionGlassControllerTest`…) no cambian: sus `@MockBean` siguen llegando, ahora a través del servicio.

- [ ] **Step 1: Pruebas de `antesDeAvisar`**

En `AvisosTallerTest`, detrás de `apagadoNoProgramaNada`:

```java
    @Test void loDeAntesCorreEnCadaCambioYAntesDeProgramarElAviso() {
        List<String> orden = new ArrayList<>();
        when(planificador.schedule(any(Runnable.class), anyLong(), any(TimeUnit.class))).thenAnswer(i -> {
            orden.add("aviso");
            return null;
        });
        AvisosTaller a = avisos(true);
        a.antesDeAvisar(() -> orden.add("olvidar"));
        a.avisarCambio();
        a.avisarCambio();                                        // misma ventana: no hay otro aviso, pero sí que olvidar
        assertEquals(List.of("olvidar", "aviso", "olvidar"), orden);
    }

    @Test void loDeAntesCorreAunqueElCanalEsteApagado() {
        Runnable olvidar = mock(Runnable.class);
        AvisosTaller a = avisos(false);
        a.antesDeAvisar(olvidar);
        a.avisarCambio();
        verify(olvidar).run();
        verifyNoInteractions(planificador);
    }

    @Test void siLoDeAntesLanzaElAvisoSaleIgual() {
        Runnable otra = mock(Runnable.class);
        AvisosTaller a = avisos(true);
        a.antesDeAvisar(() -> { throw new IllegalStateException("raro"); });
        a.antesDeAvisar(otra);
        assertDoesNotThrow(a::avisarCambio);
        verify(otra).run();
        verify(planificador).schedule(any(Runnable.class), eq(AvisosTaller.VENTANA_MS), eq(TimeUnit.MILLISECONDS));
    }
```

- [ ] **Step 2: Verlas fallar**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='AvisosTallerTest'
```

Se espera: las tres nuevas fallan con `UnsupportedOperationException: Task S3`; las demás pasan.

- [ ] **Step 3: `AvisosTaller`**

Imports: añadir `java.util.List` (delante de `java.util.Set`) y `java.util.concurrent.CopyOnWriteArrayList` (detrás de
`java.util.concurrent.ConcurrentHashMap`).

Debajo de `private final Set<SseEmitter> emisores = ConcurrentHashMap.newKeySet();`:

```java
    private final List<Runnable> antes = new CopyOnWriteArrayList<>();
```

`antesDeAvisar` y `avisarCambio` quedan así (el Javadoc de `antesDeAvisar` es el del contrato):

```java
    /** Lo que hay que hacer en cada cambio antes de avisar, esté o no activo el canal (olvidar lo calculado). No debe lanzar. */
    public void antesDeAvisar(Runnable accion) {
        antes.add(accion);
    }

    /** Algo del taller ha cambiado. Desde cualquier hilo, sin bloquear: lo que llegue en {@value #VENTANA_MS} ms sale en un
     *  único aviso. Lo de {@link #antesDeAvisar} corre aquí mismo en cada cambio, también con el canal apagado. */
    public void avisarCambio() {
        for (Runnable accion : antes) {
            try {
                accion.run();
            } catch (RuntimeException ex) {
                log.warn("Falló lo que va antes del aviso del taller", ex);
            }
        }
        if (!activo) return;
        if (pendiente.compareAndSet(false, true)) {
            try {
                planificador.schedule(this::emitir, VENTANA_MS, TimeUnit.MILLISECONDS);
            } catch (RejectedExecutionException ex) {
                // Planificador parado (apagado): corre en el hilo de una petición, nunca debe lanzar.
                pendiente.set(false);
            }
        }
    }
```

- [ ] **Step 4: Verlas pasar y commit**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='AvisosTallerTest,AvisoEscriturasTallerFilterTest,UrgenteAutomaticoJobTest'
```

Se espera: sin fallos (con `-q` no sale nada más que el turno y el registro de las pruebas).

```bash
F="src/main/java/com/reparaciones/servidor/avisos/AvisosTaller.java src/test/java/com/reparaciones/servidor/avisos/AvisosTallerTest.java"
git add $F
git commit -m "feat(avisos): lo que hay que olvidar corre antes de cada aviso, también con el canal apagado" -- $F
```

- [ ] **Step 5: Pruebas de `CargaAsignacionesService`**

Crear `src/test/java/com/reparaciones/servidor/service/CargaAsignacionesServiceTest.java`:

```java
package com.reparaciones.servidor.service;

import com.reparaciones.servidor.administracion.Salidas;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.ReparacionDAO;
import com.reparaciones.servidor.model.ReparacionResumen;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.Test;

import java.sql.Timestamp;
import java.time.DayOfWeek;
import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.argThat;
import static org.mockito.Mockito.*;

/** De qué día se lee cada cosa de la carga: la de hoy y la de un día cerrado (spec 2026-12-29-progreso-tecnicos §3.1). */
class CargaAsignacionesServiceTest {

    static final LocalDate LUNES = LocalDate.of(2026, 12, 28);

    final ReparacionDAO dao = mock(ReparacionDAO.class);
    final HorarioDAO horarioDao = mock(HorarioDAO.class);
    final AusenciaDAO ausenciaDao = mock(AusenciaDAO.class);
    final CargaAsignacionesService s = new CargaAsignacionesService(dao, horarioDao, ausenciaDao);

    private static Timestamp utc(String instante) {
        return Timestamp.from(Instant.parse(instante));
    }

    @Test void conElDiaDadoTodoSaleDeEseDia() {
        CargaAsignacionesService.Estado e = s.cargar(LUNES);
        verify(dao).getAsignacionesCompletadasHoy(utc("2026-12-27T23:00:00Z"));
        verify(horarioDao).vigentes(LUNES);
        verify(ausenciaDao).ausentesEl(LUNES);
        verify(ausenciaDao).salidasEl(LUNES);
        assertEquals(utc("2026-12-27T23:00:00Z").toLocalDateTime(), e.inicioHoy());
    }

    @Test void sinDiaEsElDeHoyEnMadrid() {
        LocalDate antes = LocalDate.now(Jornada.MADRID);
        s.cargar();
        LocalDate despues = LocalDate.now(Jornada.MADRID);
        verify(horarioDao).vigentes(argThat(d -> !d.isBefore(antes) && !d.isAfter(despues)));
    }

    @Test void elDiaCerradoLlevaLoAbiertoAMedianocheYLasHorasDeEseDia() {
        ReparacionResumen abierta = new ReparacionResumen();
        when(dao.getAsignacionesAbiertasAl(utc("2026-12-28T23:00:00Z"))).thenReturn(List.of(abierta));
        when(horarioDao.vigentes(LUNES)).thenReturn(Map.of(2, new Horario(
                Map.of(DayOfWeek.MONDAY, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30))), true)));
        when(ausenciaDao.ausentesEl(LUNES)).thenReturn(Set.of(3));
        when(ausenciaDao.salidasEl(LUNES)).thenReturn(Map.of(2, new Salidas.Marca(LocalTime.of(18, 0), "Responsable")));

        CargaAsignacionesService.Estado e = s.cargarCerrado(LUNES);

        assertEquals(List.of(abierta), e.abiertas());
        assertEquals(List.of(), e.cerradasHoy());
        assertEquals(Set.of(3), e.ausentes());
        assertEquals(utc("2026-12-27T23:00:00Z").toLocalDateTime(), e.inicioHoy());
        assertEquals(9.0, e.horasHoy(2, DayOfWeek.MONDAY), 1e-9);    // de 8:30 a 18:00, con la salida marcada
        assertEquals(9.0, e.horasHoy(1, DayOfWeek.MONDAY), 1e-9);    // el del taller
        verify(dao, never()).getAsignaciones(any());                 // nada de lo que está abierto ahora
    }

    @Test void laMedianocheEsLaDeMadridTambienEnLosCambiosDeHora() {
        for (var caso : Map.of(
                LocalDate.of(2026, 10, 24), "2026-10-24T22:00:00Z",    // aún en verano
                LocalDate.of(2026, 10, 25), "2026-10-25T23:00:00Z",    // el día de 25 horas
                LocalDate.of(2027, 3, 27), "2027-03-27T23:00:00Z",     // aún en invierno
                LocalDate.of(2027, 3, 28), "2027-03-28T22:00:00Z"      // el día de 23 horas
        ).entrySet()) {
            s.cargarCerrado(caso.getKey());
            verify(dao).getAsignacionesAbiertasAl(utc(caso.getValue()));
        }
    }

    /** En vivo, sin salidas el panel sigue con el horario de cada uno; una foto no se guarda con datos a medias. */
    @Test void enVivoDegradaPeroElDiaCerradoLanza() {
        when(ausenciaDao.salidasEl(any())).thenThrow(new IllegalStateException("sin salidas"));
        assertEquals(Map.of(), s.cargar(LUNES).salidas());
        assertThrows(IllegalStateException.class, () -> s.cargarCerrado(LUNES));

        doReturn(Map.of()).when(ausenciaDao).salidasEl(any());
        when(ausenciaDao.ausentesEl(any())).thenThrow(new IllegalStateException("sin ausencias"));
        assertEquals(Set.of(), s.cargar(LUNES).ausentes());
        assertThrows(IllegalStateException.class, () -> s.cargarCerrado(LUNES));

        doReturn(Set.of()).when(ausenciaDao).ausentesEl(any());
        when(horarioDao.vigentes(any())).thenThrow(new IllegalStateException("sin horarios"));
        assertEquals(Map.of(), s.cargar(LUNES).horarios());
        assertThrows(IllegalStateException.class, () -> s.cargarCerrado(LUNES));
    }
}
```

- [ ] **Step 6: Verlas fallar**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaAsignacionesServiceTest'
```

Se espera: no compila (`method cargar … cannot be applied to given types` y `cannot find symbol … cargarCerrado`).

- [ ] **Step 7: `CargaAsignacionesService` con el día como parámetro**

Imports: quitar `com.reparaciones.servidor.job.UrgenteAutomaticoJob`, `java.time.Clock` y `java.time.ZoneId`. Los demás se quedan.

El método `cargar()` entero (desde `public Estado cargar() {` hasta su llave de cierre) se cambia por esto. Las consultas, su orden y sus
degradaciones son las de siempre; solo cambia de dónde sale el día:

```java
    public Estado cargar() {
        return cargar(LocalDate.now(Jornada.MADRID));
    }

    /** La de ese día, que tiene que ser hoy: lo abierto es lo de ahora. Con el día fijado por quien llama, todo sale del mismo
     *  aunque llegue la medianoche. */
    public Estado cargar(LocalDate hoy) {
        // Las TRES categorías, como el JavaFX (PendientesSuperTecnicoController: la lista que pasa a
        // calcularDia es reparaciones + glass + pulido). getAsignaciones() sola trae solo las A… (su SQL
        // excluye AG% y AP%), así que el tramo pendiente de un técnico de glass saldría a cero mientras
        // el tramo hecho sí las cuenta (getAsignacionesCompletadasHoy une A% y AG%). El pulido se pasa
        // aunque calcularDia lo descarte (decisión A5): así el calco es literal y no hay que acordarse
        // de por qué faltaba uno.
        List<ReparacionResumen> abiertas = new ArrayList<>(dao.getAsignaciones(null));
        abiertas.addAll(dao.getAsignacionesGlass(null));
        abiertas.addAll(dao.getAsignacionesPulido(null));
        Timestamp corte = inicio(hoy);
        List<ReparacionResumen> cerradasHoy;
        try {
            cerradasHoy = dao.getAsignacionesCompletadasHoy(corte);
        } catch (RuntimeException e) {
            // degradación deliberada: solo lo abierto. Se registra porque es indistinguible de un día sin
            // trabajo cerrado; ReparacionDAO puede lanzar aquí un IllegalStateException si ASIGNACION_SELECT
            // se desincroniza con getAsignacionesCompletadasHoy.
            log.warn("getAsignacionesCompletadasHoy() falló; la carga degrada a solo lo abierto", e);
            cerradasHoy = List.of();
        }
        Map<Integer, Horario> horarios;
        try {
            horarios = horarioDao.vigentes(hoy);
        } catch (RuntimeException e) {
            // degradación deliberada, como la de arriba: con el horario del taller para todos se sigue pudiendo asignar.
            log.warn("HorarioDAO.vigentes() falló; la carga usa el horario del taller para todos", e);
            horarios = Map.of();
        }
        Set<Integer> ausentes;
        try {
            ausentes = ausenciaDao.ausentesEl(hoy);
        } catch (RuntimeException e) {
            // degradación deliberada: sin los días que no viene, el panel y la glass siguen como antes
            log.warn("AusenciaDAO.ausentesEl() falló; la carga sale sin los días que no viene", e);
            ausentes = Set.of();
        }
        Map<Integer, Salidas.Marca> salidas;
        try {
            salidas = ausenciaDao.salidasEl(hoy);
        } catch (RuntimeException e) {
            // degradación deliberada: sin las salidas del día, el panel va con el horario de cada uno
            log.warn("AusenciaDAO.salidasEl() falló; la carga sale con el horario de cada uno", e);
            salidas = Map.of();
        }
        return new Estado(abiertas, cerradasHoy, corte.toLocalDateTime(), horarios, ausentes, salidas);
    }

    /** La de un día ya acabado (spec 2026-12-29-progreso-tecnicos §3.1): lo que seguía abierto a medianoche y los horarios, las
     *  ausencias y las salidas de ese día. Aquí no se degrada: si algo falla, lanza y ese día no se cierra. cerradasHoy va
     *  vacío: solo lo usan la fórmula de antes y el desglose del panel. */
    public Estado cargarCerrado(LocalDate dia) {
        return new Estado(dao.getAsignacionesAbiertasAl(inicio(dia.plusDays(1))), List.of(), inicio(dia).toLocalDateTime(),
                horarioDao.vigentes(dia), ausenciaDao.ausentesEl(dia), ausenciaDao.salidasEl(dia));
    }

    /** Inicio de un día de Madrid, como instante (la base y la JVM del contenedor van en UTC). */
    private static Timestamp inicio(LocalDate dia) {
        return Timestamp.from(dia.atStartOfDay(Jornada.MADRID).toInstant());
    }
```

- [ ] **Step 8: Verlas pasar y commit**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaAsignacionesServiceTest,CargaTecnicosControllerTest,PrediccionGlassControllerTest'
```

Se espera: sin fallos. Las dos últimas, sin tocarlas: son la prueba de que lo de hoy no cambia.

```bash
F="src/main/java/com/reparaciones/servidor/service/CargaAsignacionesService.java src/test/java/com/reparaciones/servidor/service/CargaAsignacionesServiceTest.java"
git add $F
git commit -m "feat(carga): las asignaciones, horas, ausencias y salidas de un día ya cerrado" -- $F
```

- [ ] **Step 9: Pruebas de `CargaPanelService`: hoy, día cerrado y respuesta**

Crear `src/test/java/com/reparaciones/servidor/service/CargaPanelServiceTest.java`:

```java
package com.reparaciones.servidor.service;

import com.reparaciones.servidor.administracion.Salidas;
import com.reparaciones.servidor.avisos.AvisosTaller;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.estadisticas.EstadisticasService;
import com.reparaciones.servidor.estadisticas.FilaTrabajo;
import com.reparaciones.servidor.estadisticas.Valores;
import com.reparaciones.servidor.model.CargaTecnicosRespuesta;
import com.reparaciones.servidor.model.ReparacionResumen;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.rendimiento.CargaPuntos;
import com.reparaciones.servidor.rendimiento.Niveles;
import com.reparaciones.servidor.rendimiento.RendimientoDAO;
import com.reparaciones.servidor.rendimiento.RendimientoService;
import com.reparaciones.servidor.rendimiento.TipoAsignacion;
import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;

import java.time.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.BooleanSupplier;
import java.util.function.ToDoubleFunction;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.ArgumentMatchers.same;
import static org.mockito.Mockito.*;

/** La carga del panel en un solo sitio (spec 2026-12-29-progreso-tecnicos §5.1). Hoy = lunes 28/12/2026. */
class CargaPanelServiceTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 28);
    static final List<Tecnico> TECNICOS = List.of(new Tecnico(1, "Técnico A", true, false),
            new Tecnico(2, "Técnico B", true, false));

    /** Reloj que se mueve a mano. */
    private static final class Reloj extends Clock {
        private volatile Instant ahora;

        Reloj(LocalDateTime madrid) { ahora = madrid.atZone(Jornada.MADRID).toInstant(); }

        void poner(LocalDateTime madrid) { ahora = madrid.atZone(Jornada.MADRID).toInstant(); }

        void pasan(Duration d) { ahora = ahora.plus(d); }

        @Override public ZoneId getZone() { return Jornada.MADRID; }
        @Override public Clock withZone(ZoneId zona) { return this; }
        @Override public Instant instant() { return ahora; }
    }

    final CargaAsignacionesService asignaciones = mock(CargaAsignacionesService.class);
    final TecnicoDAO tecnicoDao = mock(TecnicoDAO.class);
    final RendimientoService rendimiento = mock(RendimientoService.class);
    /** De verdad, con el canal apagado: así se ve que olvidar va enganchado a cada cambio. */
    final AvisosTaller avisos = new AvisosTaller(false);
    final Reloj reloj = new Reloj(HOY.atTime(10, 0));
    final ExecutorService hilos = Executors.newCachedThreadPool(r -> {
        Thread t = new Thread(r);
        t.setDaemon(true);
        return t;
    });
    CargaPanelService s;

    @BeforeEach void montar() {
        s = new CargaPanelService(asignaciones, tecnicoDao, rendimiento, avisos, reloj);
        when(asignaciones.cargar(any())).thenAnswer(i -> estado(Set.of(), Map.of()));
        when(tecnicoDao.getAllActivos()).thenReturn(TECNICOS);
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenReturn(puntos());
    }

    @AfterEach void parar() {
        hilos.shutdownNow();
    }

    private static CargaAsignacionesService.Estado estado(Set<Integer> ausentes, Map<Integer, Salidas.Marca> salidas) {
        return new CargaAsignacionesService.Estado(List.of(), List.of(), HOY.atStartOfDay(), Map.of(), ausentes, salidas);
    }

    private static RendimientoService.CargaHoy puntos() {
        var a = new CargaPuntos.Fila(1, 9.0, 3.0, 18.0, 50.0, 16.6667, List.of());
        var b = new CargaPuntos.Fila(2, 4.0, 2.0, 16.0, 25.0, 12.5, List.of());
        var nivelB = new RendimientoDAO.NivelGuardado(2, "TALLER", 800, 50, 14.0, false, null, null, 14.5);
        return new RendimientoService.CargaHoy(Map.of(1, a, 2, b), Map.of(1, a, 2, b), Map.of(2, nivelB), Map.of(2, 16.0));
    }

    private static Salidas.Marca salida(int hora) {
        return new Salidas.Marca(LocalTime.of(hora, 0), "Responsable");
    }

    /** Una asignación abierta a medianoche; con cierre, la que se cerró a la mañana siguiente. */
    private static ReparacionResumen asig(String idRep, int idTec, LocalDateTime asignada, LocalDateTime cierre) {
        return new ReparacionResumen(idRep, "000000000000001", null, asignada, cierre, null, null,
                false, false, null, null, idTec, 0, null, null, null, 0, false, null, null, null);
    }

    // ── La de hoy ──

    @Test void deHoyPideTodoDelMismoDiaYConLasHorasDeHoy() {
        when(asignaciones.cargar(HOY)).thenReturn(estado(Set.of(), Map.of(2, salida(20))));
        CargaPanelService.Carga c = s.deHoy();
        assertEquals(HOY, c.dia());
        assertSame(TECNICOS, c.tecnicos());
        assertEquals(50.0, c.puntos().total().get(1).pctHecho(), 1e-9);
        ArgumentCaptor<ToDoubleFunction<Integer>> horas = ArgumentCaptor.captor();
        verify(rendimiento).cargaDeHoy(any(), same(TECNICOS), horas.capture());
        assertEquals(9.0, horas.getValue().applyAsDouble(1), 1e-9);
        assertEquals(11.0, horas.getValue().applyAsDouble(2), 1e-9);    // de 8:30 a 20:00, menos la comida
    }

    @Test void siFallanLosPuntosDeHoyVanANullYNoLanza() {
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenThrow(new IllegalStateException("sin niveles"));
        assertNull(s.deHoy().puntos());
    }

    // ── La de un día cerrado ──

    @Test void deDiaCerradoUsaLoDeEseDia() {
        LocalDate viernes = LocalDate.of(2026, 12, 25);
        when(asignaciones.cargarCerrado(viernes)).thenReturn(estado(Set.of(1), Map.of(2, salida(18))));
        when(rendimiento.cargaDe(eq(viernes), any(), any(), any())).thenReturn(puntos());
        CargaPanelService.Carga c = s.deDiaCerrado(viernes);
        assertEquals(viernes, c.dia());
        assertEquals(Set.of(1), c.estado().ausentes());
        assertNotNull(c.puntos());
        ArgumentCaptor<ToDoubleFunction<Integer>> horas = ArgumentCaptor.captor();
        verify(rendimiento).cargaDe(eq(viernes), any(), same(TECNICOS), horas.capture());
        assertEquals(6.0, horas.getValue().applyAsDouble(1), 1e-9);     // un viernes del taller; ausente, pero con sus horas
        assertEquals(9.0, horas.getValue().applyAsDouble(2), 1e-9);     // ese viernes salió a las 18:00
        verify(asignaciones, never()).cargar(any());
        verify(rendimiento, never()).cargaDeHoy(any(), any(), any());
    }

    @Test void deDiaCerradoLanzaSiAlgoFalla() {
        when(asignaciones.cargarCerrado(any())).thenReturn(estado(Set.of(), Map.of()));
        when(rendimiento.cargaDe(any(), any(), any(), any())).thenThrow(new IllegalStateException("sin niveles"));
        assertThrows(IllegalStateException.class, () -> s.deDiaCerrado(HOY.minusDays(1)));
        when(asignaciones.cargarCerrado(any())).thenThrow(new IllegalStateException("sin base"));
        assertThrows(IllegalStateException.class, () -> s.deDiaCerrado(HOY.minusDays(1)));
    }

    /** Con el RendimientoService de verdad: el 30/11 se mide con el objetivo de noviembre, aunque se cierre en diciembre. */
    @Test void elDiaCerradoSeMideConElObjetivoDeSuMesYConLoQueQuedabaAMedianoche() {
        LocalDate dia = LocalDate.of(2026, 11, 30);                     // lunes: 9 h
        RendimientoDAO rdao = mock(RendimientoDAO.class);
        DificultadPuntosDAO puntosDao = mock(DificultadPuntosDAO.class);
        when(puntosDao.getValores()).thenReturn(Valores.v7().mapa());
        when(rdao.parametros()).thenReturn(Niveles.Parametros.porDefecto());
        when(rdao.niveles(YearMonth.of(2026, 11))).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "TALLER", 800, 50, 9.0, false, null, null, 10.0),
                2, new RendimientoDAO.NivelGuardado(2, "TALLER", 800, 50, 8.0, false, null, null, null)));
        when(rdao.niveles(YearMonth.of(2026, 12))).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "TALLER", 800, 50, 19.0, false, null, null, 20.0)));
        when(rdao.estimacionVigente()).thenReturn(Map.of(TipoAsignacion.NORMAL, 1.14, TipoAsignacion.PULIDO, 0.5));
        when(rdao.filas(dia.minusDays(14), dia)).thenReturn(List.of(new RendimientoDAO.Fila(
                new FilaTrabajo("R9", 1, "350000000000001", dia.atTime(9, 30), "bati13", null), false)));
        when(asignaciones.cargarCerrado(dia)).thenReturn(new CargaAsignacionesService.Estado(List.of(
                asig("A_1", 1, dia.atTime(9, 0), dia.plusDays(1).atTime(9, 0)),
                asig("AP_2", 1, dia.atTime(9, 0), null)),
                List.of(), dia.atStartOfDay(), Map.of(), Set.of(), Map.of()));
        var deVerdad = new RendimientoService(rdao, puntosDao, mock(HorarioDAO.class), mock(CalendarioLaboral.class), tecnicoDao,
                mock(LogDAO.class), mock(AusenciaDAO.class), mock(EstadisticasService.class));

        var c = new CargaPanelService(asignaciones, tecnicoDao, deVerdad, avisos, reloj).deDiaCerrado(dia);

        CargaPuntos.Fila a = c.puntos().total().get(1);
        assertEquals(10.0 * 9 / 8, a.cien(), 1e-9);                     // el objetivo de noviembre, no el de diciembre
        assertEquals(1.0, a.hecho(), 1e-9);
        assertEquals(1.14 + 0.5, a.pendiente(), 1e-9);                  // la que se cerró por la mañana y el pulido
        assertTrue(c.puntos().objetivoDia().containsKey(1));
        assertFalse(c.puntos().objetivoDia().containsKey(2));
    }

    // ── La respuesta del panel ──

    @Test void laRespuestaPoneElAusenteACeroYLosPuntosSoloAQuienPuedeVerlos() {
        var c = new CargaPanelService.Carga(HOY, estado(Set.of(1), Map.of(2, salida(20))), TECNICOS, puntos());

        CargaTecnicosRespuesta.FilaCarga a = s.respuesta(c, true).total().get(0), b = s.respuesta(c, true).total().get(1);
        assertTrue(a.ausente());
        assertEquals(0, a.pctHecho(), 1e-9);
        assertNull(a.puntosHecho());
        assertEquals(25.0, b.pctHecho(), 1e-9);
        assertEquals(4.0, b.puntosHecho(), 1e-9);
        assertEquals(16.0, b.objetivoDia(), 1e-9);
        assertEquals(false, b.usaMediana());
        assertEquals(11.0, b.horasHoy(), 1e-9);
        assertEquals("20:00", b.salidaHoy());
        assertEquals("Responsable", b.salidaHoyPor());

        CargaTecnicosRespuesta.FilaCarga sinPuntos = s.respuesta(c, false).pedidos().get(1);
        assertEquals(25.0, sinPuntos.pctHecho(), 1e-9);
        assertNull(sinPuntos.puntosHecho());
        assertNull(sinPuntos.objetivoDia());
        assertNull(sinPuntos.usaMediana());
    }
}
```

Los imports de `java.util.concurrent.*`, `AtomicInteger` y `BooleanSupplier` los usan las pruebas del paso 12.

- [ ] **Step 10: Verlas fallar**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaPanelServiceTest'
```

Se espera: no compila (`constructor CargaPanelService … cannot be applied to given types`).

- [ ] **Step 11: `CargaPanelService`: hoy, día cerrado y respuesta**

El fichero entero queda así. `compartida()` y `olvidar()` siguen como en el contrato hasta el paso 14:

```java
package com.reparaciones.servidor.service;

import com.reparaciones.servidor.administracion.Salidas;
import com.reparaciones.servidor.avisos.AvisosTaller;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.model.CargaTecnicosRespuesta;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.rendimiento.Asignacion;
import com.reparaciones.servidor.rendimiento.CargaPuntos;
import com.reparaciones.servidor.rendimiento.RendimientoService;
import com.reparaciones.servidor.util.Jornada;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.time.Clock;
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.List;
import java.util.Map;
import java.util.function.ToDoubleFunction;

/** La carga del panel, calculada en un solo sitio para el panel, la barra del técnico y el cierre del día (spec
 *  2026-12-29-progreso-tecnicos §5.1): así las tres cifras son siempre la misma. */
@Service
public class CargaPanelService {

    private static final Logger log = LoggerFactory.getLogger(CargaPanelService.class);

    /** Los datos de un día para todos los técnicos activos. puntos: null si la carga en puntos falló. Las horas del día de
     *  cada uno, con su salida marcada, salen de {@code estado.horasHoy(idTec, dia.getDayOfWeek())}. */
    public record Carga(LocalDate dia, CargaAsignacionesService.Estado estado, List<Tecnico> tecnicos,
                        RendimientoService.CargaHoy puntos) {}

    private final CargaAsignacionesService asignaciones;
    private final TecnicoDAO tecnicoDao;
    private final RendimientoService rendimiento;
    private final Clock clock;

    @Autowired
    public CargaPanelService(CargaAsignacionesService asignaciones, TecnicoDAO tecnicoDao, RendimientoService rendimiento,
                             AvisosTaller avisos) {
        this(asignaciones, tecnicoDao, rendimiento, avisos, Clock.system(Jornada.MADRID));
    }

    /** Con el reloj dado, para las pruebas. */
    public CargaPanelService(CargaAsignacionesService asignaciones, TecnicoDAO tecnicoDao, RendimientoService rendimiento,
                             AvisosTaller avisos, Clock clock) {
        this.asignaciones = asignaciones;
        this.tecnicoDao = tecnicoDao;
        this.rendimiento = rendimiento;
        this.clock = clock;
        avisos.antesDeAvisar(this::olvidar);
    }

    private LocalDate hoy() {
        return LocalDate.now(clock.withZone(Jornada.MADRID));
    }

    /** La de hoy, recién calculada. No lanza si fallan los puntos: van a null, como siempre en el panel. */
    public Carga deHoy() {
        LocalDate dia = hoy();
        CargaAsignacionesService.Estado estado = asignaciones.cargar(dia);
        List<Tecnico> tecnicos = tecnicoDao.getAllActivos();
        RendimientoService.CargaHoy puntos = null;
        try {
            puntos = rendimiento.cargaDeHoy(abiertas(estado), tecnicos, horas(estado, dia.getDayOfWeek()));
        } catch (RuntimeException e) {
            // degradación deliberada: con la fórmula de antes se sigue pudiendo asignar (spec 2026-12-17 §11.4)
            log.warn("La carga en puntos falló; se usa la de antes", e);
        }
        return new Carga(dia, estado, tecnicos, puntos);
    }

    /** La de hoy, compartida: vale hasta la siguiente escritura del taller y 10 s como mucho. */
    public Carga compartida() {
        throw new UnsupportedOperationException("Task S3");
    }

    /** La de un día ya acabado, con lo que seguía abierto a medianoche. Si los puntos no se pueden calcular, lanza. */
    public Carga deDiaCerrado(LocalDate dia) {
        CargaAsignacionesService.Estado estado = asignaciones.cargarCerrado(dia);
        List<Tecnico> tecnicos = tecnicoDao.getAllActivos();
        return new Carga(dia, estado, tecnicos,
                rendimiento.cargaDe(dia, abiertas(estado), tecnicos, horas(estado, dia.getDayOfWeek())));
    }

    /** Olvida la compartida. Se llama en cada escritura del taller, antes del aviso en directo. */
    public void olvidar() {
        throw new UnsupportedOperationException("Task S3");
    }

    private static List<Asignacion> abiertas(CargaAsignacionesService.Estado estado) {
        return estado.abiertas().stream().map(RendimientoService::asignacion).toList();
    }

    private static ToDoubleFunction<Integer> horas(CargaAsignacionesService.Estado estado, DayOfWeek dia) {
        return id -> estado.horasHoy(id, dia);
    }

    /** La respuesta de {@code GET /api/reparaciones/carga-tecnicos}. */
    public CargaTecnicosRespuesta respuesta(Carga c, boolean verPuntos) {
        return new CargaTecnicosRespuesta(filas(c, true, verPuntos), filas(c, false, verPuntos));
    }

    /** Una fila por técnico ACTIVO, con ceros para quien no tenga asignaciones, cada una con sus horas de hoy (1.11.0). El
     *  desglose por tipo de asignación (lo pendiente de la burbuja) sale siempre de las asignaciones; lo hecho hoy por pieza
     *  o tarea, de la carga en puntos (null si falló, spec 2026-12-28-salida-del-dia §8.2); los % salen de los puntos si los
     *  hay. */
    private static List<CargaTecnicosRespuesta.FilaCarga> filas(Carga c, boolean soloPedidos, boolean verPuntos) {
        CargaAsignacionesService.Estado estado = c.estado();
        DayOfWeek dia = c.dia().getDayOfWeek();
        RendimientoService.CargaHoy puntos = c.puntos();
        Map<Integer, CargaPuntos.Fila> enPuntos = puntos == null ? null : soloPedidos ? puntos.pedidos() : puntos.total();
        Map<Integer, CargaTecnicos.DiaTecnico> mapa = CargaTecnicos.calcularDia(estado.abiertas(), estado.cerradasHoy(),
                horas(estado, dia), soloPedidos, estado.inicioHoy());
        CargaTecnicos.Desglose vacio = new CargaTecnicos.Desglose(0, 0, 0, 0, 0, 0);
        return c.tecnicos().stream()
                .map(t -> {
                    var horario = estado.horarioDe(t.getIdTec());
                    double horas = estado.horasHoy(t.getIdTec(), dia);
                    Salidas.Marca salida = estado.salidaHoy(t.getIdTec(), dia);
                    CargaTecnicos.DiaTecnico dt = mapa.getOrDefault(t.getIdTec(),
                            new CargaTecnicos.DiaTecnico(0, 0, vacio, vacio, horas <= 0));
                    CargaPuntos.Fila p = enPuntos == null ? null : enPuntos.get(t.getIdTec());
                    double pctHecho = p == null ? dt.pctHecho() : p.pctHecho();
                    double pctPendiente = p == null ? dt.pctPendiente() : p.pctPendiente();
                    boolean ausente = estado.ausentes().contains(t.getIdTec());
                    boolean conPuntos = verPuntos && p != null && !ausente;
                    var nivel = conPuntos ? puntos.niveles().get(t.getIdTec()) : null;
                    return new CargaTecnicosRespuesta.FilaCarga(
                            t.getIdTec(), t.getNombre(), ausente ? 0 : pctHecho, ausente ? 0 : pctPendiente,
                            dto(dt.hecho()), dto(dt.pendiente()), dt.sinJornada(), horas, horario.propio(),
                            conPuntos ? p.hecho() : null, conPuntos ? p.pendiente() : null, conPuntos ? p.cien() : null,
                            conPuntos ? puntos.objetivoDia().get(t.getIdTec()) : null,
                            conPuntos ? (nivel == null || nivel.usaMediana()) : null, ausente,
                            salida == null ? null : salida.salida().format(Salidas.HM),
                            salida == null ? null : salida.por(),
                            // para todos los roles: son recuentos, no puntos (D9); null si la carga en puntos falló (D12)
                            p == null ? null : p.tareas());
                })
                .toList();
    }

    private static CargaTecnicosRespuesta.DesgloseDto dto(CargaTecnicos.Desglose d) {
        return new CargaTecnicosRespuesta.DesgloseDto(
                d.normales(), d.chasis(), d.porCerrar(), d.glass(), d.enEsperaPieza());
    }
}
```

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaPanelServiceTest'
```

Se espera: las seis pasan. Commit:

```bash
F="src/main/java/com/reparaciones/servidor/service/CargaPanelService.java src/test/java/com/reparaciones/servidor/service/CargaPanelServiceTest.java"
git add $F
git commit -m "feat(carga): la carga de hoy, la de un día cerrado y la respuesta del panel, en un servicio" -- $F
```

- [ ] **Step 12: Pruebas de la compartida**

En `CargaPanelServiceTest`, antes de la llave final:

```java

    // ── La compartida ──

    private static void esperarA(BooleanSupplier condicion) throws InterruptedException {
        long inicio = System.nanoTime();
        while (!condicion.getAsBoolean()) {
            if (System.nanoTime() - inicio > TimeUnit.SECONDS.toNanos(5)) fail("No ha llegado en 5 s");
            Thread.sleep(5);
        }
    }

    /** n hilos haciendo lo mismo, ya parados esperando. */
    private static List<Thread> parados(int n, Runnable accion) throws InterruptedException {
        List<Thread> out = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            Thread t = new Thread(accion);
            t.setDaemon(true);
            t.start();
            out.add(t);
        }
        esperarA(() -> out.stream().allMatch(t -> t.getState() == Thread.State.WAITING));
        return out;
    }

    @Test void laCompartidaValeDiezSegundosComoMucho() {
        CargaPanelService.Carga primera = s.compartida();
        reloj.pasan(Duration.ofMillis(9_999));
        assertSame(primera, s.compartida());
        reloj.pasan(Duration.ofMillis(1));
        assertNotSame(primera, s.compartida());
        verify(asignaciones, times(2)).cargar(HOY);
    }

    @Test void variosALaVezHacenUnSoloCalculo() throws Exception {
        CountDownLatch seguir = new CountDownLatch(1);
        when(asignaciones.cargar(any())).thenAnswer(i -> {
            seguir.await();
            return estado(Set.of(), Map.of());
        });
        List<CargaPanelService.Carga> vistas = Collections.synchronizedList(new ArrayList<>());
        List<Thread> lanzados = parados(6, () -> vistas.add(s.compartida()));
        seguir.countDown();
        for (Thread t : lanzados) t.join(5_000);
        assertEquals(6, vistas.size());
        for (CargaPanelService.Carga c : vistas) assertSame(vistas.get(0), c);
        verify(asignaciones, times(1)).cargar(any());
    }

    @Test void unaEscrituraDelTallerLaOlvidaAunqueElCanalEsteApagado() {
        CargaPanelService.Carga primera = s.compartida();
        avisos.avisarCambio();
        assertNotSame(primera, s.compartida());
    }

    @Test void unCalculoEmpezadoAntesDeUnaEscrituraNiSeQuedaNiLoRecibeQuienLlegaDespues() throws Exception {
        CountDownLatch dentro = new CountDownLatch(1), seguir = new CountDownLatch(1);
        AtomicInteger veces = new AtomicInteger();
        when(asignaciones.cargar(any())).thenAnswer(i -> {
            if (veces.getAndIncrement() > 0) return estado(Set.of(1), Map.of());    // lo de después de la escritura
            dentro.countDown();
            seguir.await();
            return estado(Set.of(), Map.of());
        });
        CompletableFuture<CargaPanelService.Carga> vieja = CompletableFuture.supplyAsync(s::compartida, hilos);
        assertTrue(dentro.await(5, TimeUnit.SECONDS));
        avisos.avisarCambio();
        // en otro hilo y con límite: si esperase a la vieja, la prueba no acabaría nunca
        CargaPanelService.Carga nueva = CompletableFuture.supplyAsync(s::compartida, hilos).get(5, TimeUnit.SECONDS);
        assertEquals(Set.of(1), nueva.estado().ausentes());
        seguir.countDown();
        assertEquals(Set.of(), vieja.get(5, TimeUnit.SECONDS).estado().ausentes());
        assertSame(nueva, s.compartida());                               // la vieja, al acabar, no pisa la nueva
    }

    @Test void alCambiarElDiaNoVale() {
        reloj.poner(HOY.atTime(23, 59, 57));
        assertEquals(HOY, s.compartida().dia());
        reloj.pasan(Duration.ofSeconds(4));
        assertEquals(HOY.plusDays(1), s.compartida().dia());
        verify(asignaciones).cargar(HOY.plusDays(1));
    }

    @Test void sinPuntosNoSeQuedaYLaSiguienteLoIntentaOtraVez() {
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenThrow(new IllegalStateException("sin base")).thenReturn(puntos());
        assertNull(s.compartida().puntos());
        assertNotNull(s.compartida().puntos());
    }

    @Test void siElCalculoLanzaLanzaParaTodosYLaSiguienteLoIntentaOtraVez() throws Exception {
        CountDownLatch seguir = new CountDownLatch(1);
        AtomicInteger veces = new AtomicInteger();
        when(asignaciones.cargar(any())).thenAnswer(i -> {
            if (veces.getAndIncrement() > 0) return estado(Set.of(), Map.of());
            seguir.await();
            throw new IllegalStateException("sin base");
        });
        List<RuntimeException> fallos = Collections.synchronizedList(new ArrayList<>());
        List<Thread> lanzados = parados(3, () -> {
            try {
                s.compartida();
            } catch (RuntimeException e) {
                fallos.add(e);
            }
        });
        seguir.countDown();
        for (Thread t : lanzados) t.join(5_000);
        assertEquals(3, fallos.size());
        for (RuntimeException e : fallos) assertInstanceOf(IllegalStateException.class, e);    // el fallo de verdad, sin envolver
        assertNotNull(s.compartida());
        verify(asignaciones, times(2)).cargar(any());
    }
```

- [ ] **Step 13: Verlas fallar**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaPanelServiceTest'
```

Se espera: fallan las siete nuevas (`UnsupportedOperationException: Task S3`, o «No ha llegado en 5 s» en las que esperan hilos); las seis de
antes pasan.

- [ ] **Step 14: `compartida()` y `olvidar()`**

En `CargaPanelService`, imports nuevos (detrás de `java.util.Map`):

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.atomic.AtomicReference;
```

Debajo del record `Carga`:

```java
    /** Lo más que se comparte una carga, contado desde que empezó a calcularse. */
    static final long VIDA_MS = 10_000;

    /** Un cálculo compartido, en marcha o acabado. desde: cuándo empezó, en ms del reloj. */
    private record Calculo(LocalDate dia, long desde, CompletableFuture<Carga> resultado) {}

    /** El que se comparte ahora. Se apunta al empezar, nunca al acabar: uno que se olvida a medias ya no puede volver. */
    private final AtomicReference<Calculo> compartido = new AtomicReference<>();
```

`compartida()` y `olvidar()` se cambian por:

```java
    /** La de hoy, compartida: vale hasta la siguiente escritura del taller y 10 s como mucho. Quien llega con un cálculo en
     *  marcha lo espera; quien llega después de {@link #olvidar()} no, porque ese empezó antes de la escritura. Una que falla
     *  o sale sin puntos no se guarda. Es la misma para todos: no se modifica. */
    public Carga compartida() {
        while (true) {
            Calculo c = compartido.get();
            if (c != null && vale(c)) return esperar(c);
            Calculo nuevo = new Calculo(hoy(), clock.millis(), new CompletableFuture<>());
            if (compartido.compareAndSet(c, nuevo)) return calcular(nuevo);
        }
    }

    private boolean vale(Calculo c) {
        long edad = clock.millis() - c.desde();
        return edad >= 0 && edad < VIDA_MS && c.dia().equals(hoy());
    }

    private Carga calcular(Calculo c) {
        try {
            Carga carga = deHoy();
            if (carga.puntos() == null) compartido.compareAndSet(c, null);
            c.resultado().complete(carga);
            return carga;
        } catch (Throwable e) {
            // también un Error: si no, quien espera se quedaría esperando
            compartido.compareAndSet(c, null);
            c.resultado().completeExceptionally(e);
            throw e;
        }
    }

    private static Carga esperar(Calculo c) {
        try {
            return c.resultado().join();
        } catch (CompletionException e) {
            if (e.getCause() instanceof RuntimeException causa) throw causa;
            throw e;
        }
    }

    /** Olvida la compartida. Se llama en cada escritura del taller, antes del aviso en directo. */
    public void olvidar() {
        compartido.set(null);
    }
```

La «generación» es el propio objeto `Calculo`: `compareAndSet` compara por identidad, y como se apunta al empezar, `olvidar()` basta para que un
cálculo viejo no se quede.

- [ ] **Step 15: Verlas pasar y commit**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaPanelServiceTest,AvisosTallerTest'
```

Se espera: sin fallos.

```bash
F="src/main/java/com/reparaciones/servidor/service/CargaPanelService.java src/test/java/com/reparaciones/servidor/service/CargaPanelServiceTest.java"
git add $F
git commit -m "feat(carga): la carga compartida, un solo cálculo a la vez y olvidada en cada escritura del taller" -- $F
```

- [ ] **Step 16: Prueba de que el panel no usa la compartida**

En `CargaTecnicosControllerTest`, detrás de `adminTambienPuedeConsultarla`. Sus demás pruebas no se tocan: son la garantía de que la
respuesta no cambia.

```java
    /** El panel calcula en cada petición, como siempre: lo que se comparte es solo la barra del técnico (1.21.0). */
    @Test void cadaPeticionDelPanelSeCalculaDeNuevo() throws Exception {
        mockearTecnicosActivos();
        for (int i = 0; i < 2; i++)
            mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico())).andExpect(status().isOk());
        verify(dao, org.mockito.Mockito.times(2)).getAsignaciones(null);
    }
```

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaTecnicosControllerTest'
```

Se espera: pasa ya, con el controlador de antes. Es una red para el cambio siguiente.

- [ ] **Step 17: `ReparacionController` usa el servicio**

Imports: quitar

```java
import com.reparaciones.servidor.administracion.Salidas;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.rendimiento.CargaPuntos;
import com.reparaciones.servidor.rendimiento.RendimientoService;
import com.reparaciones.servidor.service.CargaAsignacionesService;
import com.reparaciones.servidor.service.CargaTecnicos;
import java.time.DayOfWeek;
```

y poner `import com.reparaciones.servidor.service.CargaPanelService;` donde estaba el de `CargaAsignacionesService`. `UrgenteAutomaticoJob`,
`Timestamp`, `Clock` y `ZoneId` se quedan: los usa `cutoffInicioDeHoyMadrid()`, que sigue en el controlador para
`/asignaciones/completadas-hoy`.

Campos y constructor (de `private final ReparacionDAO         dao;` a la llave del constructor):

```java
    private final ReparacionDAO         dao;
    private final ReparacionComponenteDAO rcDao;
    private final LogDAO                logDao;
    private final com.reparaciones.servidor.dao.BorradorDAO borradorDao;
    private final ComponenteDAO         componenteDao;
    private final RegistroIdempotencia  idempotencia;
    private final CargaPanelService     cargaPanel;
    private final EntregaGlassService entregaGlass;
    private final GuardadoReparacion guardado;
    /** 0.9.21: la capacidad y el color de NSYS en el historial y las asignaciones. */
    private final DescripcionMovil descripcion;
    private final PantallaRotaService pantallaRotaService;

    public ReparacionController(ReparacionDAO dao, ReparacionComponenteDAO rcDao, LogDAO logDao,
                                com.reparaciones.servidor.dao.BorradorDAO borradorDao, ComponenteDAO componenteDao,
                                RegistroIdempotencia idempotencia, CargaPanelService cargaPanel,
                                EntregaGlassService entregaGlass, GuardadoReparacion guardado,
                                DescripcionMovil descripcion, PantallaRotaService pantallaRotaService) {
        this.dao         = dao;
        this.rcDao       = rcDao;
        this.logDao      = logDao;
        this.borradorDao = borradorDao;
        this.componenteDao = componenteDao;
        this.idempotencia = idempotencia;
        this.cargaPanel  = cargaPanel;
        this.entregaGlass = entregaGlass;
        this.guardado = guardado;
        this.descripcion = descripcion;
        this.pantallaRotaService = pantallaRotaService;
    }
```

El campo `log` también desaparece: solo lo usaba la carga.

La carga: desde el Javadoc `/** Carga diaria por técnico, en los dos alcances…` hasta el final del método `filas` queda en:

```java
    /**
     * Carga diaria por técnico, en los dos alcances (spec 3a §5). La calcula {@link CargaPanelService}, en cada petición: la
     * misma cuenta que la barra de cada técnico y el cierre del día.
     */
    @PreAuthorize("hasAnyRole('LOGISTICA','RENDIMIENTO')")
    @GetMapping("/carga-tecnicos")
    public CargaTecnicosRespuesta getCargaTecnicos(@AuthenticationPrincipal UsuarioPrincipal principal) {
        return cargaPanel.respuesta(cargaPanel.deHoy(), principal != null && principal.tiene(Rol.RENDIMIENTO));
    }
```

`cutoffInicioDeHoyMadrid()`, que va justo detrás, se deja. El método siguiente, `private static CargaTecnicosRespuesta.DesgloseDto dto(…)`, se
borra.

Comprobar que no queda nada suelto (tiene que salir vacío):

```bash
grep -nE "tecnicoDao|TecnicoDAO|RendimientoService|CargaPuntos|CargaTecnicos\.|CargaAsignaciones|Salidas|DayOfWeek|slf4j|\blog\.(warn|info|error)" \
  src/main/java/com/reparaciones/servidor/controller/ReparacionController.java
```

- [ ] **Step 18: Los nueve tests que construyen el controlador a mano**

El `-b` de `sed` respeta los finales de línea CRLF:

```bash
cd src/test/java/com/reparaciones/servidor/controller
N="FiltroTecnicoControllersTest IdempotenciaReparacionControllerTest PropiedadAsignacionControllersTest \
ReparacionControllerCambiarTipoTest ReparacionControllerContadoresTest ReparacionControllerCorregirClienteTest \
ReparacionControllerEliminarTest ReparacionControllerEntregaGlassTest ReparacionControllerPantallaRotaTest"
for n in $N; do
  sed -b -i \
    -e 's/mock(TecnicoDAO\.class), new RegistroIdempotencia()/new RegistroIdempotencia()/' \
    -e 's/mock(CargaAsignacionesService\.class), \(mock(EntregaGlassService\.class)\|servicio\),/mock(CargaPanelService.class), \1,/' \
    -e 's/, mock(com\.reparaciones\.servidor\.rendimiento\.RendimientoService\.class),/,/' $n.java
  # FiltroTecnico sigue usando CargaAsignacionesService en su GlassController: ahí el import se añade; en los demás se cambia
  if [ $n = FiltroTecnicoControllersTest ]; then
    sed -b -i 's/^\(import com\.reparaciones\.servidor\.service\.\)CargaAsignacionesService;\(\r\?\)$/&\n\1CargaPanelService;\2/' $n.java
  else
    sed -b -i 's/^import com\.reparaciones\.servidor\.service\.CargaAsignacionesService;/import com.reparaciones.servidor.service.CargaPanelService;/' $n.java
  fi
done
sed -b -i '/^import com\.reparaciones\.servidor\.dao\.TecnicoDAO;/d' IdempotenciaReparacionControllerTest.java
cd - >/dev/null
git diff --stat -- src/test
```

Se espera: los nueve ficheros con unas pocas líneas cambiadas cada uno (y `CargaTecnicosControllerTest`, del paso 16). La construcción queda, por
ejemplo en `ReparacionControllerEntregaGlassTest`:

```java
            dao, mock(ReparacionComponenteDAO.class), logDao, mock(BorradorDAO.class), mock(ComponenteDAO.class),
            new RegistroIdempotencia(),
            mock(CargaPanelService.class), servicio, new GuardadoReparacion(…), mock(DescripcionMovil.class),
            mock(com.reparaciones.servidor.service.PantallaRotaService.class));
```

- [ ] **Step 19: Verlo pasar y commit**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CargaTecnicosControllerTest,PrediccionGlassControllerTest,CargaPanelServiceTest,CargaAsignacionesServiceTest,AvisosTallerTest,FiltroTecnicoControllersTest,IdempotenciaReparacionControllerTest,PropiedadAsignacionControllersTest,ReparacionController*Test'
```

Se espera: sin fallos. `CargaTecnicosControllerTest` levanta el contexto entero: prueba también que Spring sabe crear `CargaPanelService`.

```bash
C=src/test/java/com/reparaciones/servidor/controller
F="src/main/java/com/reparaciones/servidor/controller/ReparacionController.java $C/CargaTecnicosControllerTest.java
$C/FiltroTecnicoControllersTest.java $C/IdempotenciaReparacionControllerTest.java $C/PropiedadAsignacionControllersTest.java
$C/ReparacionControllerCambiarTipoTest.java $C/ReparacionControllerContadoresTest.java $C/ReparacionControllerCorregirClienteTest.java
$C/ReparacionControllerEliminarTest.java $C/ReparacionControllerEntregaGlassTest.java $C/ReparacionControllerPantallaRotaTest.java"
git add $F
git commit -m "refactor(carga): el panel pide su carga a CargaPanelService, con la misma respuesta" -- $F
git status --short
```

Se espera: el árbol limpio.

---

### Task S4: Los historiales y «lo ya reparado» de un IMEI piden LOGISTICA

Se trabaja en el worktree `C:/Users/dev/Documents/wt/progreso-s4` (rama `tmp_progreso_s4`, desde `dev_progreso_tecnico`). Todas las rutas son
relativas a él y todas las órdenes se lanzan desde ahí (Git Bash).

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` (líneas 126 y 270: solo la anotación; el constructor y la carga son de S3)
- Modify: `src/main/java/com/reparaciones/servidor/controller/GlassController.java` (línea 62)
- Modify: `src/main/java/com/reparaciones/servidor/controller/PulidoController.java` (línea 53)
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/RendimientoService.java` (líneas 882 y 892: solo dos textos)
- Modify: `docs/autorizacion_endpoints.md` (línea 35, la regla del `?tecnico=` y la tabla «Dónde están los tests»)
- Test (modify): `src/test/java/com/reparaciones/servidor/controller/RolesRutasDeUnRolTest.java` (dos pruebas nuevas)
- Test (modify): `src/test/java/com/reparaciones/servidor/security/JwtAuthFilterTest.java` (líneas 60, 66, 72, 79, 85 y 97)
- Test (modify): `src/test/java/com/reparaciones/servidor/security/JwtAuthFilterEstadoTest.java` (líneas 61, 67, 76, 87, 99, 134 y 163)
- Test (modify): `src/test/java/com/reparaciones/servidor/nsys/DescripcionMovilRutasTest.java`
- Test (modify): `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java` (línea 96)
- Test (modify): `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoCambiosTest.java` (línea 191)

> **Aviso:** `RendimientoService.java` y sus dos pruebas no están en el reparto de S4. Van aquí porque el spec §9 cambia también los mensajes
> de validación, y uno de ellos sale del servidor. Son dos cadenas: ni la API, ni la base, ni el cálculo cambian. Ninguna otra tarea los toca
> en esas líneas.

**Interfaces:**
- Consumes (ya existen):
  - `com.reparaciones.servidor.security.Rol` (`TECNICO, LOGISTICA, ADMIN, RENDIMIENTO`)
  - `UsuarioPrincipal(int idUsu, String nombreUsuario, String password, String rolAntiguo, Integer idTec)`
  - `UsuarioPrincipal(int idUsu, String nombreUsuario, String password, Set<Rol> marcados, Integer idTec, int versionRoles)`
  - `JwtUtil.generateToken(UsuarioPrincipal)`
  - `ReparacionDAO`: `getHistorial(Integer)`, `getHistorialGlass(Integer)`, `getHistorialPulido(Integer)`, `getIdComsYaReparados(String, String)`
- Produces: `403` sin LOGISTICA en `GET /api/reparaciones/historial`, `GET /api/glass/historial`, `GET /api/pulidos/historial` y
  `GET /api/reparaciones/imei/{imei}/ya-reparados`. Sin cambios de firma ni de respuesta.

Datos que hacen falta: los roles efectivos salen de `RolesEfectivos`: ADMIN incluye LOGISTICA y RENDIMIENTO, así que
`hasRole('LOGISTICA')` deja pasar al ADMIN. `FiltroTecnico.efectivo(...)` se queda como está en los historiales (defensa por si se quita la
anotación), y por eso `FiltroTecnicoControllersTest`, que llama a los métodos directamente, no cambia.

- [ ] **Step 1: La prueba de roles que falla**

En `RolesRutasDeUnRolTest.java`, añade estos imports:

```java
import com.reparaciones.servidor.security.Rol;

import java.util.List;
import java.util.Set;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
```

Debajo de `admin()`, este ayudante:

```java
    /** Usuario con esos roles marcados (los efectivos los calcula el principal). */
    private String con(Integer idTec, Rol... roles) {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(9, "usuario_prueba", "", Set.of(roles), idTec, 0));
    }
```

Y al final de la clase:

```java
    /** 1.21.0 (spec progreso-tecnicos §5.3): los historiales y lo ya reparado de un IMEI son de LOGISTICA; el ADMIN la incluye. */
    @Test void losHistorialesYLoYaReparadoSonDeLogistica() throws Exception {
        List<String> rutas = List.of("/api/reparaciones/historial", "/api/glass/historial", "/api/pulidos/historial",
                "/api/reparaciones/imei/355400000000111/ya-reparados?excluir=R20260928_1");
        List<String> sin = List.of(tecnico(), con(null, Rol.RENDIMIENTO), con(4, Rol.TECNICO, Rol.RENDIMIENTO));
        for (String ruta : rutas)
            for (String token : sin)
                mvc.perform(get(ruta).header("Authorization", token)).andExpect(status().isForbidden());
        verify(reparacionDao, never()).getHistorial(any());
        verify(reparacionDao, never()).getHistorialGlass(any());
        verify(reparacionDao, never()).getHistorialPulido(any());
        verify(reparacionDao, never()).getIdComsYaReparados(any(), any());

        for (String ruta : rutas)
            for (String token : List.of(con(null, Rol.LOGISTICA), supertecnico(), admin()))
                mvc.perform(get(ruta).header("Authorization", token)).andExpect(status().isOk());
    }

    /** Lo que el formulario del técnico pregunta de un IMEI sigue abierto. */
    @Test void lasDemasConsultasDelImeiSiguenAbiertasAlTecnico() throws Exception {
        for (String fin : List.of("", "/acciones", "/incidencia-activa", "/asignaciones-activas"))
            mvc.perform(get("/api/reparaciones/imei/355400000000111" + fin).header("Authorization", tecnico()))
               .andExpect(status().isOk());
    }
```

- [ ] **Step 2: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s4 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RolesRutasDeUnRolTest'
```

Se espera: falla `losHistorialesYLoYaReparadoSonDeLogistica` con `Status expected:<403> but was:<200>`. La otra prueba nueva y las de antes pasan.

- [ ] **Step 3: Anotar las cuatro rutas**

Los tres controladores ya importan `PreAuthorize`. En cada sitio se añade una sola línea encima del `@GetMapping`.

`ReparacionController.java`, línea 126:

```java
    @PreAuthorize("hasRole('LOGISTICA')")
    @GetMapping("/historial")
    public List<ReparacionResumen> getHistorial(
```

`ReparacionController.java`, línea 270:

```java
    @PreAuthorize("hasRole('LOGISTICA')")
    @GetMapping("/imei/{imei}/ya-reparados")
    public Set<Integer> getIdComsYaReparados(@PathVariable String imei,
```

`GlassController.java`, línea 62:

```java
    @PreAuthorize("hasRole('LOGISTICA')")
    @GetMapping("/historial")
    public List<ReparacionResumen> getHistorial(@RequestParam(required = false) Integer tecnico,
```

`PulidoController.java`, línea 53:

```java
    @PreAuthorize("hasRole('LOGISTICA')")
    @GetMapping("/historial")
    public List<ReparacionResumen> getHistorial(
```

- [ ] **Step 4: La prueba nueva pasa y caen las que usaban el historial con un técnico**

```bash
cd C:/Users/dev/Documents/wt/progreso-s4 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RolesRutasDeUnRolTest,JwtAuthFilterTest,JwtAuthFilterEstadoTest,DescripcionMovilRutasTest'
```

Se espera: `RolesRutasDeUnRolTest` en verde. Fallan, con `403` donde esperaban `200`, las de `JwtAuthFilterTest` y `JwtAuthFilterEstadoTest` que
comprueban que un técnico pasa, y las tres de `DescripcionMovilRutasTest`.

- [ ] **Step 5: Las pruebas del filtro pasan a una ruta abierta al técnico**

`/api/reparaciones/asignaciones` está abierta al técnico, pasa por el mismo `FiltroTecnico` y usa el mismo `ReparacionDAO` simulado. Cambian los 13
usos, **también los que esperan 401 o 403**: con `/historial`, los de la contraseña temporal darían 403 por falta de LOGISTICA y ya no probarían
nada.

```bash
cd C:/Users/dev/Documents/wt/progreso-s4 && sed -b -i 's#/api/reparaciones/historial#/api/reparaciones/asignaciones#g' src/test/java/com/reparaciones/servidor/security/JwtAuthFilterTest.java src/test/java/com/reparaciones/servidor/security/JwtAuthFilterEstadoTest.java
grep -c '/api/reparaciones/asignaciones"' src/test/java/com/reparaciones/servidor/security/JwtAuthFilterTest.java src/test/java/com/reparaciones/servidor/security/JwtAuthFilterEstadoTest.java
git diff --stat
```

Se espera: 6 y 7 líneas, y en el `diff --stat` solo esas 13 líneas de las dos pruebas (más lo de los pasos anteriores).

- [ ] **Step 6: Las seis listas con capacidad y color, cada una con quien la puede leer**

En `DescripcionMovilRutasTest.java`:

1. Imports nuevos:

```java
import com.reparaciones.servidor.security.Rol;

import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Set;
```

2. El Javadoc de la clase:

```java
/** Las seis listas del taller llevan la capacidad y el color de NSYS (spec 0.9.21 «Descripción completa donde pone «Modelo»»
 *  §2.3): las asignaciones, también para el técnico; los historiales, para LOGISTICA (1.21.0). Cadena de seguridad real,
 *  DescripcionMovil y TallerNsys de verdad y los DAO mockeados (sin base de datos). */
```

3. La constante `RUTAS` se sustituye por:

```java
    private static final List<String> DEL_TECNICO = List.of("/api/reparaciones/asignaciones", "/api/glass/asignaciones",
            "/api/pulidos/asignaciones");
    private static final List<String> DE_LOGISTICA = List.of("/api/reparaciones/historial", "/api/glass/historial",
            "/api/pulidos/historial");
```

4. Debajo de `tecnico()`:

```java
    private String logistica() {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(7, "usuario_logistica", "", Set.of(Rol.LOGISTICA), null, 0));
    }

    /** Las seis listas, cada una con el token de quien la puede leer. */
    private Map<String, String> tokenPorRuta() {
        Map<String, String> m = new LinkedHashMap<>();
        DEL_TECNICO.forEach(r -> m.put(r, tecnico()));
        DE_LOGISTICA.forEach(r -> m.put(r, logistica()));
        return m;
    }
```

5. En `espejoYTaller()`, las tres líneas de los historiales pasan de `4` a `null` (con LOGISTICA y sin `?tecnico=` no hay filtro):

```java
        when(dao.getHistorial(null)).thenAnswer(i -> lista());
```
```java
        when(dao.getHistorialGlass(null)).thenAnswer(i -> lista());
```
```java
        when(dao.getHistorialPulido(null)).thenAnswer(i -> lista());
```

6. Las tres pruebas quedan así:

```java
    @Test void lasSeisListasLlevanLaCapacidadYElColorQueVale() throws Exception {
        for (Map.Entry<String, String> e : tokenPorRuta().entrySet()) {
            mvc.perform(get(e.getKey()).header("Authorization", e.getValue()))
                    .andExpect(status().isOk())
                    .andExpect(jsonPath("$[0].modelo").value("13"))
                    .andExpect(jsonPath("$[0].capacidad").value("128GB"))
                    .andExpect(jsonPath("$[0].color").value("Rojo"))
                    .andExpect(jsonPath("$[1].capacidad").value(nullValue()))
                    .andExpect(jsonPath("$[1].color").value(nullValue()));
        }
        verify(nsys, times(6)).porImeis(any());
        verify(tallerDao, times(6)).vigentes();
    }

    /** 0.9.24: las seis listas dicen si el móvil es eSIM; un cliente externo, no. */
    @Test void lasSeisListasDicenSiEsEsim() throws Exception {
        when(nsys.porImeis(any())).thenReturn(List.of(esim(IMEI, "Azul", "B")));
        for (Map.Entry<String, String> e : tokenPorRuta().entrySet()) {
            mvc.perform(get(e.getKey()).header("Authorization", e.getValue()))
                    .andExpect(status().isOk())
                    .andExpect(jsonPath("$[0].esEsim").value(true))
                    .andExpect(jsonPath("$[0].capacidad").value("128GB"))
                    .andExpect(jsonPath("$[1].esEsim").value(false));
        }
    }

    @Test void siElEspejoFallaLaListaSaleIgualSinCapacidadNiColor() throws Exception {
        when(nsys.porImeis(any())).thenThrow(new DataAccessResourceFailureException("sin conexión"));
        mvc.perform(get("/api/reparaciones/asignaciones").header("Authorization", tecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].idRep").value("A20261022_1"))
                .andExpect(jsonPath("$[0].modelo").value("13"))
                .andExpect(jsonPath("$[0].capacidad").value(nullValue()))
                .andExpect(jsonPath("$[0].color").value(nullValue()));
    }
```

- [ ] **Step 7: Verlas pasar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s4 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RolesRutasDeUnRolTest,JwtAuthFilterTest,JwtAuthFilterEstadoTest,DescripcionMovilRutasTest,FiltroTecnicoControllersTest,EquivalenciaAutorizacionTest'
```

Se espera: todo en verde. (`EquivalenciaAutorizacionTest` compara con la instantánea de la 1.3.1, que solo tiene métodos ya anotados entonces: estos
cuatro no están y no la rompen.)

- [ ] **Step 8: La documentación de permisos**

En `docs/autorizacion_endpoints.md`:

1. Línea 35 (viñeta «Lecturas (GET)»): busca `Las listas del taller se acotan además por técnico con `FiltroTecnico`.` y pon delante, en la misma línea:

```markdown
Los tres historiales (`GET /api/reparaciones/historial`, `GET /api/glass/historial`, `GET /api/pulidos/historial`) y lo ya reparado de un IMEI (`GET /api/reparaciones/imei/{imei}/ya-reparados`) los lee LOGISTICA desde la 1.21.0; sin ella, `403` (antes el TECNICO leía los suyos). Las demás consultas de un IMEI siguen abiertas al TECNICO: las usa su formulario.
```

2. En «Regla del `?tecnico=`», detrás de la viñeta **Contadores**, una más (el párrafo de la línea 50 se queda como está):

```markdown
- **Historiales**: desde la 1.21.0 exigen LOGISTICA antes de llegar a esta regla, así que en la práctica el caso del TECNICO solo se da en las tres listas de asignaciones y en los contadores. La regla se queda puesta en los historiales como segunda barrera.
```

3. En la tabla «Dónde están los tests», debajo de la fila «Regla del `?tecnico=`»:

```markdown
| Roles de los tres historiales y de lo ya reparado de un IMEI (LOGISTICA; 403 a TECNICO y RENDIMIENTO), y consultas del IMEI abiertas al TECNICO | `controller/RolesRutasDeUnRolTest` |
```

- [ ] **Step 9: Commit de los permisos**

```bash
cd C:/Users/dev/Documents/wt/progreso-s4
F="src/main/java/com/reparaciones/servidor/controller/ReparacionController.java src/main/java/com/reparaciones/servidor/controller/GlassController.java src/main/java/com/reparaciones/servidor/controller/PulidoController.java src/test/java/com/reparaciones/servidor/controller/RolesRutasDeUnRolTest.java src/test/java/com/reparaciones/servidor/security/JwtAuthFilterTest.java src/test/java/com/reparaciones/servidor/security/JwtAuthFilterEstadoTest.java src/test/java/com/reparaciones/servidor/nsys/DescripcionMovilRutasTest.java docs/autorizacion_endpoints.md"
git add $F && git commit -m "feat(permisos): los historiales y lo ya reparado de un IMEI piden LOGISTICA" -- $F
```

- [ ] **Step 10: Los textos de «mejor tramo» que salen del servidor: las pruebas, primero**

`RendimientoServiceTest.java`, línea 96:

```java
        assertEquals("Las jornadas del mejor tramo van de 5 a 120.", r.getReason());
```

`RendimientoCambiosTest.java`, línea 191:

```java
                "peso referencia: 25 -> 30, mínimo equipo: 60 -> 90, jornadas del mejor tramo: 20 -> 40");
```

```bash
cd C:/Users/dev/Documents/wt/progreso-s4 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RendimientoServiceTest,RendimientoCambiosTest'
```

Se espera: fallan `losPesosJuntosTienenQueSumarMenosDeCien` y `objetivosSeGuardanYSeValidan`, porque el servidor aún dice «de la racha».

- [ ] **Step 11: Cambiar los dos textos**

`RendimientoService.java`, línea 882:

```java
        if (o.minObjetivo() < 5 || o.minObjetivo() > 120) throw regla("Las jornadas del mejor tramo van de 5 a 120.");
```

`RendimientoService.java`, línea 892 (el detalle que se ve en Gestión › Logs; los registros antiguos se quedan como están):

```java
        String[] nombres = {"peso media", "peso referencia", "mínimo equipo", "jornadas del mejor tramo"};
```

- [ ] **Step 12: Verlas pasar y commit**

```bash
cd C:/Users/dev/Documents/wt/progreso-s4 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='RendimientoServiceTest,RendimientoCambiosTest'
```

Se espera: todo en verde.

```bash
cd C:/Users/dev/Documents/wt/progreso-s4
F="src/main/java/com/reparaciones/servidor/rendimiento/RendimientoService.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoCambiosTest.java"
git add $F && git commit -m "feat(rendimiento): los mensajes dicen «mejor tramo» en vez de «racha»" -- $F
```

---

### Task S5: El cierre de cada día

La tarea de cada hora guarda, antes que nada, la foto de los días que falten hasta ayer: una fila por técnico del grupo Taller con horas ese
día.

Se trabaja en `C:/Users/dev/Documents/wt/progreso-s5`. Todas las órdenes van desde ahí, con Git Bash:

```bash
cd /c/Users/dev/Documents/wt/progreso-s5
T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso
```

**Files**
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/CierreDias.java` (entero: hoy es el contrato vacío)
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/TareaRendimiento.java` (entero, 24 líneas)
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/CierreDiasTest.java`
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/TareaRendimientoTest.java`

**Interfaces**
- Consumes (en esta rama son contratos vacíos; en las pruebas van simulados):
  - `CargaPanelService.deDiaCerrado(LocalDate dia): Carga` (S3): lanza si algo no se puede calcular; `puntos()` nunca es null
  - `CargaPanelService.Carga(LocalDate dia, CargaAsignacionesService.Estado estado, List<Tecnico> tecnicos, RendimientoService.CargaHoy puntos)`
  - `RendimientoDAO.cerradoHasta(): LocalDate` (S1): null si falta el parámetro
  - `RendimientoDAO.cerrarDia(LocalDate dia, List<FotoDia> fotos): void` (S1): `@Transactional`, las fotos y el parámetro a la vez
  - Ya hechos: `CargaAsignacionesService.Estado.horasHoy(int, DayOfWeek)`, `RendimientoService.hoy()`, `RendimientoService.equipo(): Set<Integer>`
    (visible en el paquete: técnicos activos del grupo Taller), `RendimientoService.tareaHoraria()`, `FotoDia.redondeado(double): int`
- Produces:
  - `CierreDias.cerrarPendientes(): void`, que nunca lanza una `RuntimeException`
  - `TareaRendimiento(CierreDias cierre, RendimientoService servicio)`: ninguna prueba de hoy la construye a mano

- [ ] **Step 1: Pruebas del cierre**

Crear `src/test/java/com/reparaciones/servidor/rendimiento/CierreDiasTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import ch.qos.logback.classic.spi.ILoggingEvent;
import ch.qos.logback.core.read.ListAppender;
import com.reparaciones.servidor.administracion.Salidas;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.service.CargaAsignacionesService;
import com.reparaciones.servidor.service.CargaPanelService;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InOrder;
import org.slf4j.LoggerFactory;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyList;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.*;

/** El cierre de cada día (spec 2026-12-29-progreso-tecnicos §3 y §3.1). Hoy = miércoles 16/12/2026; ayer, martes 15. */
class CierreDiasTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16), LUNES = LocalDate.of(2026, 12, 14), MARTES = LocalDate.of(2026, 12, 15);
    static final Tecnico A = new Tecnico(1, "Técnico A", true, false), B = new Tecnico(2, "Técnico B", true, false),
            C = new Tecnico(3, "Técnico C", true, false);

    final RendimientoDAO dao = mock(RendimientoDAO.class);
    final CargaPanelService cargas = mock(CargaPanelService.class);
    final RendimientoService rendimiento = mock(RendimientoService.class);
    final CierreDias cierre = new CierreDias(dao, cargas, rendimiento);

    @BeforeEach void montar() {
        when(rendimiento.hoy()).thenReturn(HOY);
        when(rendimiento.equipo()).thenReturn(Set.of(1, 2, 3));
        // cualquier día: el Técnico A con 9 puntos hechos de 18, y nada pendiente
        when(cargas.deDiaCerrado(any())).thenAnswer(i -> carga(i.getArgument(0), estado(Map.of(), Set.of(), Map.of()),
                List.of(A), Set.of(1), fila(1, 9, 18, 50, 0)));
    }

    private static CargaAsignacionesService.Estado estado(Map<Integer, Horario> horarios, Set<Integer> ausentes,
                                                          Map<Integer, Salidas.Marca> salidas) {
        return new CargaAsignacionesService.Estado(List.of(), List.of(), MARTES.atStartOfDay(), horarios, ausentes, salidas);
    }

    private static CargaPuntos.Fila fila(int id, double hecho, double cien, double pctHecho, double pctPendiente) {
        return new CargaPuntos.Fila(id, hecho, pctPendiente * cien / 100, cien, pctHecho, pctPendiente, List.of());
    }

    private static CargaPanelService.Carga carga(LocalDate dia, CargaAsignacionesService.Estado estado, List<Tecnico> tecnicos,
                                                 Set<Integer> conObjetivo, CargaPuntos.Fila... filas) {
        Map<Integer, CargaPuntos.Fila> total = new HashMap<>();
        for (CargaPuntos.Fila f : filas) total.put(f.idTec(), f);
        Map<Integer, Double> objetivo = new HashMap<>();
        for (Integer id : conObjetivo) objetivo.put(id, 18.0);
        // el alcance Pedidos va vacío a propósito: la foto sale del Total
        return new CargaPanelService.Carga(dia, estado, tecnicos,
                new RendimientoService.CargaHoy(total, Map.of(), Map.of(), objetivo));
    }

    /** Las líneas que deja CierreDias en el registro del servidor mientras cierra. */
    private List<String> registroAlCerrar() {
        var logger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger(CierreDias.class);
        ListAppender<ILoggingEvent> lineas = new ListAppender<>();
        lineas.start();
        logger.addAppender(lineas);
        try {
            cierre.cerrarPendientes();
        } finally {
            logger.detachAppender(lineas);
        }
        return lineas.list.stream().map(e -> e.getLevel() + " " + e.getFormattedMessage()).toList();
    }

    // ── Qué se guarda ──

    @Test void guardaLoDelPanelRedondeadoComoElPanel() {
        when(dao.cerradoHasta()).thenReturn(LUNES);
        doReturn(carga(MARTES, estado(Map.of(), Set.of(), Map.of(2, new Salidas.Marca(LocalTime.of(20, 0), "Responsable"))),
                List.of(A, B, C), Set.of(1, 2),
                fila(1, 17.91, 18, 99.5, 0.49), fila(2, 21.89, 22, 99.49, 0.5), fila(3, 6, 15, 40, 60)))
                .when(cargas).deDiaCerrado(MARTES);
        cierre.cerrarPendientes();
        verify(dao).cerrarDia(MARTES, List.of(
                new FotoDia(1, MARTES, 100, 0, true, 9.0, 17.91, 18),      // 99,5 es 100
                new FotoDia(2, MARTES, 99, 1, true, 11.0, 21.89, 22),      // 99,49 es 99; 11 h con su salida marcada
                new FotoDia(3, MARTES, 40, 60, false, 9.0, 6, 15)));       // sin objetivo: contra su nivel o la mediana
    }

    @Test void soloLosDelTallerConHorasEseDia() {
        when(dao.cerradoHasta()).thenReturn(LUNES);
        when(rendimiento.equipo()).thenReturn(Set.of(1, 3));               // el 2 es de Apoyo
        Horario soloLunes = new Horario(Map.of(DayOfWeek.MONDAY, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30))), true);
        doReturn(carga(MARTES, estado(Map.of(3, soloLunes), Set.of(), Map.of()), List.of(A, B, C), Set.of(1, 2, 3),
                fila(1, 9, 18, 50, 0), fila(2, 9, 18, 50, 0), fila(3, 0, 0, 0, 0))).when(cargas).deDiaCerrado(MARTES);
        cierre.cerrarPendientes();
        verify(dao).cerrarDia(MARTES, List.of(new FotoDia(1, MARTES, 50, 0, true, 9.0, 9, 18)));
    }

    /** El panel enseña al ausente a cero; la foto guarda lo que hizo, por si después se le quita la ausencia. */
    @Test void elAusenteSeGuardaConLoQueHizo() {
        when(dao.cerradoHasta()).thenReturn(LUNES);
        doReturn(carga(MARTES, estado(Map.of(), Set.of(1), Map.of()), List.of(A), Set.of(1), fila(1, 7.2, 18, 40, 25)))
                .when(cargas).deDiaCerrado(MARTES);
        cierre.cerrarPendientes();
        verify(dao).cerrarDia(MARTES, List.of(new FotoDia(1, MARTES, 40, 25, true, 9.0, 7.2, 18)));
    }

    // ── Qué días ──

    @Test void cierraLosQueFaltanDelMasAntiguoAlMasNuevoTambienElFinDeSemana() {
        LocalDate viernes = LocalDate.of(2026, 12, 11);
        when(dao.cerradoHasta()).thenReturn(viernes);
        cierre.cerrarPendientes();
        InOrder orden = inOrder(dao);
        orden.verify(dao).cerrarDia(viernes.plusDays(1), List.of());       // sábado: sin horas, pero queda cerrado
        orden.verify(dao).cerrarDia(viernes.plusDays(2), List.of());
        orden.verify(dao).cerrarDia(LUNES, List.of(new FotoDia(1, LUNES, 50, 0, true, 9.0, 9, 18)));
        orden.verify(dao).cerrarDia(MARTES, List.of(new FotoDia(1, MARTES, 50, 0, true, 9.0, 9, 18)));
        verify(dao, times(4)).cerrarDia(any(), anyList());                 // hoy no
    }

    @Test void conMasDeSieteDiasCierraLosSieteUltimosYAvisa() {
        when(dao.cerradoHasta()).thenReturn(LocalDate.of(2026, 12, 5));
        List<String> lineas = registroAlCerrar();
        verify(cargas, never()).deDiaCerrado(LocalDate.of(2026, 12, 8));
        InOrder orden = inOrder(dao);
        for (LocalDate d = LocalDate.of(2026, 12, 9); !d.isAfter(MARTES); d = d.plusDays(1))
            orden.verify(dao).cerrarDia(eq(d), anyList());
        verify(dao, times(7)).cerrarDia(any(), anyList());
        assertEquals("WARN Progreso: los días del 2026-12-06 al 2026-12-08 se quedan sin foto (solo se cierran los 7 últimos)",
                lineas.get(0));
    }

    @Test void conSieteDiasJustosLosCierraTodosSinAvisar() {
        when(dao.cerradoHasta()).thenReturn(LocalDate.of(2026, 12, 8));
        List<String> lineas = registroAlCerrar();
        verify(dao, times(7)).cerrarDia(any(), anyList());
        assertTrue(lineas.stream().noneMatch(l -> l.startsWith("WARN")), lineas::toString);
    }

    @Test void conAyerCerradoNoHaceNada() {
        when(dao.cerradoHasta()).thenReturn(MARTES);
        cierre.cerrarPendientes();
        verifyNoInteractions(cargas);
        verify(dao, never()).cerrarDia(any(), any());
    }

    @Test void sinElParametroNoCierraNada() {
        when(dao.cerradoHasta()).thenReturn(null);
        List<String> lineas = registroAlCerrar();
        verifyNoInteractions(cargas);
        verify(dao, never()).cerrarDia(any(), any());
        assertEquals(1, lineas.size());
    }

    // ── Si algo falla ──

    @Test void siUnDiaNoSePuedeCalcularNoSigueConLosSiguientesYLoReintenta() {
        when(dao.cerradoHasta()).thenReturn(LocalDate.of(2026, 12, 12));
        doThrow(new IllegalStateException("sin niveles")).when(cargas).deDiaCerrado(LUNES);
        List<String> lineas = registroAlCerrar();
        verify(dao).cerrarDia(eq(LocalDate.of(2026, 12, 13)), anyList());  // el de antes queda hecho
        verify(dao, times(1)).cerrarDia(any(), anyList());
        verify(cargas, never()).deDiaCerrado(MARTES);                      // si se cerrase, el lunes se quedaría sin foto
        assertTrue(lineas.stream().anyMatch(l -> l.startsWith("WARN") && l.contains("2026-12-14")), lineas::toString);

        // a la hora siguiente, desde donde se quedó
        when(dao.cerradoHasta()).thenReturn(LocalDate.of(2026, 12, 13));
        doReturn(carga(LUNES, estado(Map.of(), Set.of(), Map.of()), List.of(A), Set.of(1), fila(1, 9, 18, 50, 0)))
                .when(cargas).deDiaCerrado(LUNES);
        cierre.cerrarPendientes();
        verify(dao).cerrarDia(eq(LUNES), anyList());
        verify(dao).cerrarDia(eq(MARTES), anyList());
    }

    @Test void siUnDiaNoSePuedeGuardarTampocoSigue() {
        when(dao.cerradoHasta()).thenReturn(LocalDate.of(2026, 12, 13));
        doThrow(new IllegalStateException("sin base")).when(dao).cerrarDia(eq(LUNES), any());
        assertDoesNotThrow(cierre::cerrarPendientes);
        verify(dao, never()).cerrarDia(eq(MARTES), any());
    }

    @Test void nuncaLanzaAunqueNoSePuedaLeerHastaDondeEstaCerrado() {
        when(dao.cerradoHasta()).thenThrow(new IllegalStateException("sin base"));
        assertDoesNotThrow(cierre::cerrarPendientes);
        verifyNoInteractions(cargas);
    }
}
```

- [ ] **Step 2: Verlas fallar**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CierreDiasTest'
```

Se espera: no compila (`constructor CierreDias … cannot be applied to given types`).

- [ ] **Step 3: `CierreDias`**

El fichero entero:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.service.CargaPanelService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

/** El cierre de cada día (spec 2026-12-29-progreso-tecnicos §3.1): la foto de los días que falten hasta ayer. Lo llama la tarea de cada hora antes que nada. */
@Service
public class CierreDias {

    private static final Logger log = LoggerFactory.getLogger(CierreDias.class);

    /** Si el servidor estuvo parado más tiempo, los días anteriores se quedan sin foto: ni suman ni rompen. */
    static final int MAX_DIAS = 7;

    private final RendimientoDAO dao;
    private final CargaPanelService cargas;
    private final RendimientoService rendimiento;

    public CierreDias(RendimientoDAO dao, CargaPanelService cargas, RendimientoService rendimiento) {
        this.dao = dao;
        this.cargas = cargas;
        this.rendimiento = rendimiento;
    }

    /** Cierra los días que falten, del más antiguo al más nuevo. No lanza: si algo falla, queda un warn y se reintenta a la hora. */
    public void cerrarPendientes() {
        LocalDate dia = null;
        try {
            LocalDate ayer = rendimiento.hoy().minusDays(1);
            LocalDate cerradoHasta = dao.cerradoHasta();
            if (cerradoHasta == null) {
                log.warn("Progreso: falta el parámetro PROGRESO_CERRADO_HASTA (¿sin la migración?); no se cierra ningún día");
                return;
            }
            dia = cerradoHasta.plusDays(1);
            LocalDate primero = ayer.minusDays(MAX_DIAS - 1);
            if (dia.isBefore(primero)) {
                log.warn("Progreso: los días del {} al {} se quedan sin foto (solo se cierran los {} últimos)", dia,
                        primero.minusDays(1), MAX_DIAS);
                dia = primero;
            }
            // si uno falla no se sigue: el parámetro pasaría de largo y ese día se quedaría sin foto
            for (; !dia.isAfter(ayer); dia = dia.plusDays(1)) cerrar(dia);
        } catch (RuntimeException e) {
            log.warn("Progreso: no se pudo cerrar el día {}; se reintenta en una hora", dia, e);
        }
    }

    /** La foto de un día: los técnicos activos del grupo Taller con horas ese día, también los ausentes con lo que hicieran. Las
     *  filas y el parámetro van en la misma transacción ({@link RendimientoDAO#cerrarDia}). */
    private void cerrar(LocalDate dia) {
        CargaPanelService.Carga carga = cargas.deDiaCerrado(dia);
        RendimientoService.CargaHoy puntos = carga.puntos();
        Set<Integer> taller = rendimiento.equipo();
        List<FotoDia> fotos = new ArrayList<>();
        for (Tecnico t : carga.tecnicos()) {
            int id = t.getIdTec();
            double horas = carga.estado().horasHoy(id, dia.getDayOfWeek());
            if (horas <= 0 || !taller.contains(id)) continue;
            CargaPuntos.Fila f = puntos.total().get(id);
            fotos.add(new FotoDia(id, dia, FotoDia.redondeado(f.pctHecho()), FotoDia.redondeado(f.pctPendiente()),
                    puntos.objetivoDia().containsKey(id), horas, f.hecho(), f.cien()));
        }
        dao.cerrarDia(dia, fotos);
        log.info("Progreso: día {} cerrado con {} técnicos", dia, fotos.size());
    }
}
```

- [ ] **Step 4: Verlas pasar y commit**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='CierreDiasTest'
```

Se espera: sin fallos (los `WARN` del registro son de las propias pruebas).

```bash
F="src/main/java/com/reparaciones/servidor/rendimiento/CierreDias.java src/test/java/com/reparaciones/servidor/rendimiento/CierreDiasTest.java"
git add $F
git commit -m "feat(progreso): el cierre de cada día guarda la foto de los técnicos del taller" -- $F
```

- [ ] **Step 5: Pruebas de la tarea**

Crear `src/test/java/com/reparaciones/servidor/rendimiento/TareaRendimientoTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import org.junit.jupiter.api.Test;
import org.mockito.InOrder;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

/** El orden de la tarea de cada hora (spec 2026-12-29-progreso-tecnicos §3.1). */
class TareaRendimientoTest {

    final CierreDias cierre = mock(CierreDias.class);
    final RendimientoService servicio = mock(RendimientoService.class);
    final TareaRendimiento tarea = new TareaRendimiento(cierre, servicio);

    /** El día 1, el último del mes se cierra antes de que la calibración y la igualación cambien la tabla de puntos. */
    @Test void primeroCierraLosDiasYLuegoVaLoDelMes() {
        tarea.ejecutar();
        InOrder orden = inOrder(cierre, servicio);
        orden.verify(cierre).cerrarPendientes();
        orden.verify(servicio).tareaHoraria();
        orden.verifyNoMoreInteractions();
    }

    /** cerrarPendientes no debe lanzar; si aun así lo hace, el taller no se queda sin los objetivos del mes. */
    @Test void loDelMesSigueAunqueElCierreFalle() {
        doThrow(new IllegalStateException("raro")).when(cierre).cerrarPendientes();
        assertThrows(IllegalStateException.class, tarea::ejecutar);
        verify(servicio).tareaHoraria();
    }
}
```

- [ ] **Step 6: Verlas fallar**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='TareaRendimientoTest'
```

Se espera: no compila (`constructor TareaRendimiento … cannot be applied to given types`).

- [ ] **Step 7: `TareaRendimiento`**

El fichero entero:

```java
package com.reparaciones.servidor.rendimiento;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

/** Cada hora: el cierre de los días que falten (spec 2026-12-29-progreso-tecnicos §3.1), la base del mes (igualación de glass,
 *  nivel y objetivo) si falta, y la estimación del día si falta (spec §4). El cierre va antes que nada: el día 1 hay que cerrar el
 *  último del mes con la tabla de puntos de ese mes. La primera vuelta, tres minutos después de arrancar: tras desplegar deja la
 *  base inicial sola. */
@Component
@ConditionalOnProperty(name = "rendimiento.tarea.activa", havingValue = "true", matchIfMissing = true)
public class TareaRendimiento {

    private final CierreDias cierre;
    private final RendimientoService servicio;

    public TareaRendimiento(CierreDias cierre, RendimientoService servicio) {
        this.cierre = cierre;
        this.servicio = servicio;
    }

    @Scheduled(initialDelay = 180_000, fixedDelay = 3_600_000)
    public void ejecutar() {
        try {
            cierre.cerrarPendientes();
        } finally {
            servicio.tareaHoraria();   // pase lo que pase con el cierre: sin ella el taller se queda sin objetivos del mes
        }
    }
}
```

- [ ] **Step 8: Verlas pasar y commit**

```bash
bash $T/turno.sh java mvn -q -o test -Dtest='TareaRendimientoTest,CierreDiasTest,RendimientoServiceTest'
```

Se espera: sin fallos. `RendimientoServiceTest` va por `laTareaSePuedeApagarConLaPropiedad`, que mira la anotación de `TareaRendimiento`.

```bash
F="src/main/java/com/reparaciones/servidor/rendimiento/TareaRendimiento.java src/test/java/com/reparaciones/servidor/rendimiento/TareaRendimientoTest.java"
git add $F
git commit -m "feat(progreso): la tarea de cada hora cierra los días antes de lo del mes" -- $F
git status --short
```

Se espera: el árbol limpio.

### Task S6: Lo del técnico (`GET /api/mi-progreso`)

Spec §5.1, §4 («Hoy») y §10. Se programa a la vez que S1-S5: en las pruebas, `CargaPanelService`, `HistoricoProgreso` y `RendimientoDAO` van
simulados, y `RachaDias.de` (de S2, aún sin hacer) también, con `mockStatic` (Mockito 5.11 lo trae de serie, sin tocar el `pom.xml`).

Worktree: `C:/Users/dev/Documents/wt/progreso-s6`.

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/MiProgresoService.java` (entero)
- `src/main/java/com/reparaciones/servidor/rendimiento/MiProgresoController.java`: ya está completo en el contrato; no se toca, solo se prueba
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoServiceTest.java`
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoControllerTest.java`

**Interfaces:**
- Consumes:
  - `CargaPanelService.compartida(): CargaPanelService.Carga(LocalDate dia, CargaAsignacionesService.Estado estado, List<Tecnico> tecnicos, RendimientoService.CargaHoy puntos)`; `puntos` es null si la carga en puntos falló.
  - `RendimientoService.CargaHoy(Map<Integer, CargaPuntos.Fila> total, Map<Integer, CargaPuntos.Fila> pedidos, Map<Integer, RendimientoDAO.NivelGuardado> niveles, Map<Integer, Double> objetivoDia)`; `objetivoDia` solo tiene a quien tiene objetivo.
  - `CargaPuntos.Fila(int idTec, double hecho, double pendiente, double cien, double pctHecho, double pctPendiente, List<TareaHecha> tareas)`
  - `CargaAsignacionesService.Estado.ausentes(): Set<Integer>` y `horasHoy(int idTec, DayOfWeek dia): double`
  - `HistoricoProgreso.todos(LocalDate hasta): Map<Integer, SortedMap<LocalDate, RachaDias.Dia>>` y `laborable(int idTec, LocalDate dia): boolean`
  - `RachaDias.de(SortedMap<LocalDate, RachaDias.Dia>): RachaDias.Resumen` (`diasActual()`, `diasMejor()`); con un mapa vacío, un resumen sin rachas
  - `RendimientoDAO.papeles(): Map<Integer, String>` y `FotoDia.redondeado(double): int`
- Produces: `MiProgresoService.de(int idTec): MiProgreso`, con
  `MiProgreso(LocalDate fecha, boolean visible, boolean mide, Integer pct, boolean terminado, boolean conObjetivo, int racha, int mejor, boolean esRecord, List<Dia> dias)`

**Reglas que fija esta tarea:**
- La fecha es la de la carga (`Carga.dia()`), no otro reloj: el porcentaje y la fecha no pueden ser de días distintos.
- Orden: no activo o Apoyo → oculto (aunque los puntos fallen); después, `puntos` null → 503.
- Hoy solo puede sumar: la racha de hoy es la de los días cerrados, más uno si hoy suma.
- El histórico se lee una vez por cada carga compartida: todos los técnicos conectados preguntan a la vez tras cada escritura. Vale lo mismo que
  la carga (hasta la siguiente escritura, 10 s como mucho).

- [ ] **Step 1: Comprobar que el worktree trae el contrato vigente**

```bash
cd C:/Users/dev/Documents/wt/progreso-s6 && git log --oneline -2 && grep -c "Salida" src/main/java/com/reparaciones/servidor/rendimiento/MiProgreso.java
```

Esperado: `0` (el campo `salida` se quitó del contrato). Si sale otro número, parar y avisar al coordinador: `MiProgreso.java` no es de esta tarea.

- [ ] **Step 2: Escribir la prueba del servicio**

`src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoServiceTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.model.CargaTecnicosRespuesta.TareaHecha;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.rendimiento.MiProgreso.Resultado;
import com.reparaciones.servidor.service.CargaAsignacionesService;
import com.reparaciones.servidor.service.CargaPanelService;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.MockedStatic;
import org.springframework.web.server.ResponseStatusException;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

/** Lo que ve el técnico de su día (spec 2026-12-29-progreso-tecnicos §5.1). Hoy = miércoles 16/12/2026. La carga, el histórico y la
 *  racha van simulados: cada pieza tiene sus pruebas y MismaCifraTest las junta. */
class MiProgresoServiceTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16), AYER = LocalDate.of(2026, 12, 15);

    final CargaPanelService panel = mock(CargaPanelService.class);
    final HistoricoProgreso historico = mock(HistoricoProgreso.class);
    final RendimientoDAO dao = mock(RendimientoDAO.class);
    final MiProgresoService s = new MiProgresoService(panel, historico, dao);

    @BeforeEach void montar() {
        when(dao.papeles()).thenReturn(Map.of(1, "TALLER", 2, "APOYO"));
        when(historico.todos(AYER)).thenReturn(Map.of());
        when(historico.laborable(1, HOY)).thenReturn(true);
    }

    private static CargaPuntos.Fila fila(double pctHecho, double pctPendiente) {
        return new CargaPuntos.Fila(1, pctHecho / 10, pctPendiente / 10, 10, pctHecho, pctPendiente,
                pctHecho > 0 ? List.of(new TareaHecha("Batería", 1, null)) : List.of());
    }

    private static CargaPanelService.Carga carga(CargaPuntos.Fila fila, boolean conObjetivo, Set<Integer> ausentes,
                                                 Map<Integer, Horario> horarios) {
        var estado = new CargaAsignacionesService.Estado(List.of(), List.of(), HOY.atStartOfDay(), horarios, ausentes, Map.of());
        var puntos = fila == null ? null : new RendimientoService.CargaHoy(Map.of(1, fila), Map.of(), Map.of(),
                conObjetivo ? Map.of(1, 10.0) : Map.of());
        return new CargaPanelService.Carga(HOY, estado, List.of(new Tecnico(1, "Técnico A", true, false),
                new Tecnico(2, "Técnico B", true, false)), puntos);
    }

    private void hoyLleva(double pctHecho, double pctPendiente) {
        when(panel.compartida()).thenReturn(carga(fila(pctHecho, pctPendiente), true, Set.of(), Map.of()));
    }

    /** Racha de los días cerrados: la que sigue abierta y la mejor (0 = no hay). */
    private static RachaDias.Resumen cerrados(int actual, int mejor) {
        return new RachaDias.Resumen(List.of(), tramo(actual), tramo(mejor));
    }

    private static RachaDias.Tramo tramo(int dias) {
        return dias == 0 ? null : new RachaDias.Tramo(AYER.minusDays(dias), AYER, dias, null, null);
    }

    private MiProgreso pedir(int idTec, RachaDias.Resumen resumen) {
        try (MockedStatic<RachaDias> racha = mockStatic(RachaDias.class)) {
            racha.when(() -> RachaDias.de(any())).thenReturn(resumen);
            return s.de(idTec);
        }
    }

    // ── El porcentaje ──

    @Test void elPorcentajeEsElHechoDelPanelRedondeado() {
        hoyLleva(91.6, 20);
        MiProgreso p = pedir(1, cerrados(0, 0));
        assertEquals(HOY, p.fecha());
        assertTrue(p.visible());
        assertTrue(p.mide());
        assertEquals(92, p.pct());
        assertTrue(p.conObjetivo());
        assertFalse(p.terminado());
    }

    @Test void noventaYNueveYMedioSumaYUnPocoMenosNo() {
        hoyLleva(99.5, 20);
        MiProgreso si = pedir(1, cerrados(4, 12));
        assertEquals(100, si.pct());
        assertEquals(5, si.racha());
        hoyLleva(99.49, 20);
        MiProgreso no = pedir(1, cerrados(4, 12));
        assertEquals(99, no.pct());
        assertEquals(4, no.racha());
    }

    @Test void sinPuntosResponde503() {
        when(panel.compartida()).thenReturn(carga(null, true, Set.of(), Map.of()));
        var e = assertThrows(ResponseStatusException.class, () -> s.de(1));
        assertEquals(503, e.getStatusCode().value());
        assertEquals("No se puede calcular tu progreso ahora.", e.getReason());
    }

    // ── Quién lo ve ──

    @Test void apoyoNoVeNadaNiAunqueFallenLosPuntos() {
        hoyLleva(50, 0);
        assertEquals(MiProgreso.oculto(HOY), s.de(2));
        when(panel.compartida()).thenReturn(carga(null, true, Set.of(), Map.of()));
        assertEquals(MiProgreso.oculto(HOY), s.de(2));
        verifyNoInteractions(historico);
    }

    @Test void quienNoEstaActivoNoVeNada() {
        hoyLleva(50, 0);
        assertEquals(MiProgreso.oculto(HOY), s.de(9));
    }

    // ── Días sin medida ──

    @Test void siHoyNoVieneNoMideYSoloSeVeLaRacha() {
        when(panel.compartida()).thenReturn(carga(fila(120, 0), true, Set.of(1), Map.of()));
        MiProgreso p = pedir(1, cerrados(3, 12));
        assertTrue(p.visible());
        assertFalse(p.mide());
        assertNull(p.pct());
        assertFalse(p.terminado());
        assertEquals(3, p.racha());
        assertEquals(12, p.mejor());
        assertFalse(p.esRecord());
    }

    @Test void sinHorasHoyNoMide() {
        Horario soloLunes = new Horario(Map.of(DayOfWeek.MONDAY,
                new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30))), true);
        when(panel.compartida()).thenReturn(carga(fila(0, 0), true, Set.of(), Map.of(1, soloLunes)));
        MiProgreso p = pedir(1, cerrados(3, 12));
        assertFalse(p.mide());
        assertNull(p.pct());
        assertEquals(3, p.racha());
    }

    // ── Todo terminado ──

    @Test void terminadoPideAlgoHechoMenosDeCienYNadaPendiente() {
        hoyLleva(82, 0.4);                                   // 0,4 se ve 0
        assertTrue(pedir(1, cerrados(3, 12)).terminado());
        hoyLleva(82, 0.5);                                   // 0,5 se ve 1
        assertFalse(pedir(1, cerrados(3, 12)).terminado());
        hoyLleva(0, 0);                                      // no ha hecho nada
        assertFalse(pedir(1, cerrados(3, 12)).terminado());
        hoyLleva(100, 0);                                    // con el 100 % manda la llama
        assertFalse(pedir(1, cerrados(3, 12)).terminado());
    }

    // ── La racha con hoy ──

    @Test void hoySumaYEstrenaMejorRacha() {
        hoyLleva(104, 20);
        MiProgreso p = pedir(1, cerrados(12, 12));
        assertEquals(13, p.racha());
        assertEquals(13, p.mejor());
        assertTrue(p.esRecord());
    }

    @Test void igualarLaMejorRachaNoEsRecord() {
        hoyLleva(104, 20);
        MiProgreso p = pedir(1, cerrados(11, 12));
        assertEquals(12, p.racha());
        assertEquals(12, p.mejor());
        assertFalse(p.esRecord());
    }

    @Test void conMenosDeCienLaRachaNoSeRompeHoy() {
        hoyLleva(20, 60);
        MiProgreso p = pedir(1, cerrados(4, 12));
        assertEquals(4, p.racha());
        assertEquals(12, p.mejor());
        assertFalse(p.esRecord());
    }

    @Test void siHoyNoEsLaborableLaBarraFuncionaYLaRachaNoSeMueve() {
        when(historico.laborable(1, HOY)).thenReturn(false);     // festivo, y ha venido
        hoyLleva(130, 0);
        MiProgreso p = pedir(1, cerrados(4, 12));
        assertTrue(p.mide());
        assertEquals(130, p.pct());
        assertEquals(4, p.racha());
        assertFalse(p.esRecord());
    }

    @Test void sinObjetivoVeLaBarraPeroHoyNoSuma() {
        when(panel.compartida()).thenReturn(carga(fila(115, 0), false, Set.of(), Map.of()));
        MiProgreso p = pedir(1, cerrados(0, 0));
        assertEquals(115, p.pct());
        assertFalse(p.conObjetivo());
        assertEquals(0, p.racha());
        assertEquals(0, p.mejor());
        assertFalse(p.esRecord());
    }

    // ── Los días anteriores ──

    @Test void losNueveDiasAnterioresDelMasAntiguoAlMasNuevoSinHoy() {
        SortedMap<LocalDate, RachaDias.Dia> suyos = new TreeMap<>();
        suyos.put(LocalDate.of(2026, 12, 6), new RachaDias.Dia(ResultadoDia.SUMA, 140));       // hace diez: no sale
        suyos.put(LocalDate.of(2026, 12, 11), new RachaDias.Dia(ResultadoDia.CORTA, 60));
        suyos.put(LocalDate.of(2026, 12, 12), new RachaDias.Dia(ResultadoDia.NO_LABORABLE, null));
        suyos.put(LocalDate.of(2026, 12, 14), new RachaDias.Dia(ResultadoDia.TERMINADO, 80));
        suyos.put(AYER, new RachaDias.Dia(ResultadoDia.SUMA, 101));
        when(historico.todos(AYER)).thenReturn(Map.of(1, suyos));
        hoyLleva(20, 60);
        List<MiProgreso.Dia> dias = pedir(1, cerrados(1, 1)).dias();
        assertEquals(9, dias.size());
        assertEquals(LocalDate.of(2026, 12, 7), dias.get(0).fecha());
        assertEquals(AYER, dias.get(8).fecha());
        assertEquals(List.of(Resultado.NEUTRO, Resultado.NEUTRO, Resultado.NEUTRO, Resultado.NEUTRO, Resultado.CORTA,
                Resultado.NEUTRO, Resultado.NEUTRO, Resultado.NEUTRO, Resultado.SUMA),
                dias.stream().map(MiProgreso.Dia::resultado).toList());
    }

    @Test void sinNingunaFotoLosNueveSalenNeutros() {
        hoyLleva(20, 60);
        List<MiProgreso.Dia> dias = pedir(1, cerrados(0, 0)).dias();
        assertEquals(9, dias.size());
        assertTrue(dias.stream().allMatch(d -> d.resultado() == Resultado.NEUTRO));
    }

    // ── Coste ──

    @Test void elHistoricoSeLeeUnaVezPorCargaCompartida() {
        hoyLleva(20, 60);
        pedir(1, cerrados(0, 0));
        pedir(1, cerrados(0, 0));
        verify(historico, times(1)).todos(AYER);
        hoyLleva(30, 50);                                    // otra carga: ha habido una escritura
        pedir(1, cerrados(0, 0));
        verify(historico, times(2)).todos(AYER);
    }
}
```

- [ ] **Step 3: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s6 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='MiProgresoServiceTest'
```

Esperado: no compila, `constructor MiProgresoService in class … cannot be applied to given types`.

- [ ] **Step 4: Escribir el servicio**

`src/main/java/com/reparaciones/servidor/rendimiento/MiProgresoService.java`, entero:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Papel;
import com.reparaciones.servidor.service.CargaPanelService;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDate;
import java.util.*;

/** Lo que ve cada técnico de su día (spec 2026-12-29-progreso-tecnicos §5.1): el «% hecho» del panel de carga, con su mismo cálculo y su
 *  mismo redondeo, y su racha. Nunca puntos ni la cifra del objetivo. */
@Service
public class MiProgresoService {

    /** Días anteriores a hoy que lleva el detalle. */
    static final int DIAS_ANTERIORES = 9;

    private final CargaPanelService panel;
    private final HistoricoProgreso historico;
    private final RendimientoDAO dao;

    /** El histórico leído con una carga. Tras cada escritura preguntan todos los técnicos a la vez: se lee una vez por carga
     *  compartida y vale lo mismo que ella. */
    private record Cerrados(CargaPanelService.Carga carga, Map<Integer, SortedMap<LocalDate, RachaDias.Dia>> dias) {}

    private volatile Cerrados cerrados;

    public MiProgresoService(CargaPanelService panel, HistoricoProgreso historico, RendimientoDAO dao) {
        this.panel = panel;
        this.historico = historico;
        this.dao = dao;
    }

    /** @throws org.springframework.web.server.ResponseStatusException 503 si la carga en puntos no se puede calcular. */
    public MiProgreso de(int idTec) {
        CargaPanelService.Carga c = panel.compartida();
        LocalDate hoy = c.dia();
        boolean activo = c.tecnicos().stream().anyMatch(t -> t.getIdTec() == idTec);
        if (!activo || !Papel.de(dao.papeles().get(idTec)).cuentaEnEquipo()) return MiProgreso.oculto(hoy);
        if (c.puntos() == null)   // sin la fórmula antigua: daría un salto en la barra sin motivo
            throw new ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE, "No se puede calcular tu progreso ahora.");

        CargaPuntos.Fila f = c.puntos().total().get(idTec);
        boolean mide = f != null && !c.estado().ausentes().contains(idTec) && c.estado().horasHoy(idTec, hoy.getDayOfWeek()) > 0;
        boolean conObjetivo = c.puntos().objetivoDia().containsKey(idTec);
        Integer pct = mide ? FotoDia.redondeado(f.pctHecho()) : null;
        boolean terminado = mide && !f.tareas().isEmpty() && pct < 100 && FotoDia.redondeado(f.pctPendiente()) == 0;

        SortedMap<LocalDate, RachaDias.Dia> suyos = cerrados(c).getOrDefault(idTec, Collections.emptySortedMap());
        RachaDias.Resumen r = RachaDias.de(suyos);
        // hoy solo puede sumar: hasta que acabe el día no rompe nada (§4)
        boolean suma = mide && conObjetivo && pct >= 100 && historico.laborable(idTec, hoy);
        int racha = r.diasActual() + (suma ? 1 : 0);
        return new MiProgreso(hoy, true, mide, pct, terminado, conObjetivo, racha, Math.max(r.diasMejor(), racha),
                suma && racha > r.diasMejor(), anteriores(suyos, hoy));
    }

    private Map<Integer, SortedMap<LocalDate, RachaDias.Dia>> cerrados(CargaPanelService.Carga c) {
        Cerrados x = cerrados;
        if (x == null || x.carga() != c) {
            x = new Cerrados(c, historico.todos(c.dia().minusDays(1)));
            cerrados = x;
        }
        return x.dias();
    }

    /** Los nueve días anteriores a hoy, del más antiguo al más nuevo. Uno que el histórico no tiene es neutro. */
    private static List<MiProgreso.Dia> anteriores(SortedMap<LocalDate, RachaDias.Dia> suyos, LocalDate hoy) {
        List<MiProgreso.Dia> out = new ArrayList<>();
        for (int i = DIAS_ANTERIORES; i >= 1; i--) {
            LocalDate d = hoy.minusDays(i);
            RachaDias.Dia x = suyos.get(d);
            out.add(new MiProgreso.Dia(d, x == null ? MiProgreso.Resultado.NEUTRO : resultado(x.resultado())));
        }
        return out;
    }

    private static MiProgreso.Resultado resultado(ResultadoDia r) {
        return switch (r) {
            case SUMA -> MiProgreso.Resultado.SUMA;
            case CORTA -> MiProgreso.Resultado.CORTA;
            default -> MiProgreso.Resultado.NEUTRO;
        };
    }
}
```

- [ ] **Step 5: Verla pasar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s6 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='MiProgresoServiceTest'
```

Esperado: 16 pruebas en verde.

- [ ] **Step 6: Commit del servicio**

```bash
cd C:/Users/dev/Documents/wt/progreso-s6 && git add src/main/java/com/reparaciones/servidor/rendimiento/MiProgresoService.java src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoServiceTest.java && git commit -m "feat(progreso): el día de cada técnico, con el % hecho del panel y su racha" -- src/main/java/com/reparaciones/servidor/rendimiento/MiProgresoService.java src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoServiceTest.java
```

- [ ] **Step 7: Escribir la prueba de la ruta**

El controlador ya viene hecho en el contrato, así que esta prueba debe pasar a la primera: fija los permisos y que la respuesta no lleva nada de
más. `src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoControllerTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.PropiedadAsignacion;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.context.annotation.Import;
import org.springframework.http.HttpStatus;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDate;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/** GET /api/mi-progreso con la cadena de seguridad real: solo el rol TECNICO con su ficha, y siempre lo suyo. */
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
class MiProgresoControllerTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16);

    /** Días que no viene (carga por puntos): sin él, lo que lo use esperaría 30 s a la base. */
    @MockBean AusenciaDAO ausenciaDao;
    @MockBean MiProgresoService servicio;

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;

    private String token(Set<Rol> roles, Integer idTec) {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(8, "usuario_u", "", roles, idTec, 0));
    }

    private static MiProgreso ejemplo() {
        return new MiProgreso(HOY, true, true, 92, false, true, 4, 12, false,
                List.of(new MiProgreso.Dia(HOY.minusDays(1), MiProgreso.Resultado.SUMA)));
    }

    @Test void cadaTecnicoRecibeLoSuyo() throws Exception {
        when(servicio.de(4)).thenReturn(ejemplo());
        // aunque mande otro técnico en la dirección, cuenta el del token
        mvc.perform(get("/api/mi-progreso?idTec=5&tecnico=5").header("Authorization", token(Set.of(Rol.TECNICO), 4)))
                .andExpect(status().isOk());
        verify(servicio).de(4);
        verifyNoMoreInteractions(servicio);
    }

    @Test void unTecnicoQueTambienEsDeLogisticaLoVe() throws Exception {
        when(servicio.de(4)).thenReturn(ejemplo());
        mvc.perform(get("/api/mi-progreso").header("Authorization", token(Set.of(Rol.TECNICO, Rol.LOGISTICA), 4)))
                .andExpect(status().isOk());
    }

    @Test void sinElRolTecnicoOSinFichaEs403() throws Exception {
        for (Rol rol : List.of(Rol.LOGISTICA, Rol.RENDIMIENTO, Rol.ADMIN))
            mvc.perform(get("/api/mi-progreso").header("Authorization", token(Set.of(rol), 4))).andExpect(status().isForbidden());
        var res = mvc.perform(get("/api/mi-progreso").header("Authorization", token(Set.of(Rol.TECNICO), null)))
                .andExpect(status().isForbidden()).andReturn().getResponse();
        assertEquals(PropiedadAsignacion.MSG_NO_ES_TUYA, res.getErrorMessage());
        mvc.perform(get("/api/mi-progreso")).andExpect(status().isForbidden());
        verify(servicio, never()).de(anyInt());
    }

    /** D2: ni puntos ni la cifra del objetivo. Un campo nuevo en la respuesta tiene que pasar por aquí. */
    @Test void laRespuestaSoloLlevaPorcentajesYRacha() throws Exception {
        when(servicio.de(4)).thenReturn(ejemplo());
        String cuerpo = mvc.perform(get("/api/mi-progreso").header("Authorization", token(Set.of(Rol.TECNICO), 4)))
                .andExpect(status().isOk()).andReturn().getResponse().getContentAsString();
        JsonNode json = new ObjectMapper().readTree(cuerpo);
        assertEquals(Set.of("fecha", "visible", "mide", "pct", "terminado", "conObjetivo", "racha", "mejor", "esRecord", "dias"),
                claves(json));
        assertEquals(Set.of("fecha", "resultado"), claves(json.path("dias").path(0)));
        assertEquals("2026-12-16", json.path("fecha").asText());
        assertEquals(92, json.path("pct").asInt());
        assertEquals("SUMA", json.path("dias").path(0).path("resultado").asText());
    }

    @Test void siLosPuntosFallanEs503ConSuMensaje() throws Exception {
        when(servicio.de(4)).thenThrow(new ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE,
                "No se puede calcular tu progreso ahora."));
        var res = mvc.perform(get("/api/mi-progreso").header("Authorization", token(Set.of(Rol.TECNICO), 4)))
                .andExpect(status().isServiceUnavailable()).andReturn().getResponse();
        assertEquals("No se puede calcular tu progreso ahora.", res.getErrorMessage());
    }

    private static Set<String> claves(JsonNode n) {
        Set<String> out = new HashSet<>();
        n.fieldNames().forEachRemaining(out::add);
        return out;
    }
}
```

- [ ] **Step 8: Pasarla**

```bash
cd C:/Users/dev/Documents/wt/progreso-s6 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='MiProgresoServiceTest,MiProgresoControllerTest'
```

Esperado: 21 pruebas en verde.

- [ ] **Step 9: Commit de la prueba de la ruta**

```bash
cd C:/Users/dev/Documents/wt/progreso-s6 && git add src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoControllerTest.java && git commit -m "test(progreso): mi-progreso solo da lo propio, sin puntos ni objetivo" -- src/test/java/com/reparaciones/servidor/rendimiento/MiProgresoControllerTest.java
```

---

### Task S7: Lo del responsable (`GET /api/rendimiento/dias-100`)

Spec §5.2 y §7. Se programa a la vez que S1-S5: `HistoricoProgreso` y `RendimientoDAO` van simulados y `RachaDias.de` también (`mockStatic`).

Worktree: `C:/Users/dev/Documents/wt/progreso-s7`.

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/rendimiento/Dias100Service.java` (entero)
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/Dias100ServiceTest.java`
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/Dias100ControllerTest.java`

La ruta ya está en `RendimientoController.dias100` (contrato); no se toca.

**Interfaces:**
- Consumes:
  - `HistoricoProgreso.todos(LocalDate hasta): Map<Integer, SortedMap<LocalDate, RachaDias.Dia>>`; `RachaDias.Dia(ResultadoDia resultado, Integer pct)`, con `pct` null si ese día no hay foto
  - `RachaDias.de(SortedMap<LocalDate, RachaDias.Dia>): RachaDias.Resumen(List<Tramo> tramos, Tramo actual, Tramo mejor)`; `RachaDias.Tramo(LocalDate desde, LocalDate hasta, int dias, LocalDate corte, Integer pctCorte)`
  - `RendimientoDAO.primeraFoto(): LocalDate`, `papeles(): Map<Integer, String>`, `parametros(): Niveles.Parametros`, `parametrosDe(Collection<NivelGuardado>): Optional<Niveles.Parametros>` (estático) y `nivelesEntre(YearMonth desde, YearMonth hasta): SortedMap<YearMonth, Map<Integer, NivelGuardado>>`
  - `TecnicoDAO.getAllActivos(): List<Tecnico>` y `CalendarioLaboral.festivos(): Set<LocalDate>`
- Produces: `Dias100Service.vista(YearMonth mes): Dias100` (el contrato, sin cambios)

**Reglas que fija esta tarea:**
- «Este mes» y «mes anterior» son siempre los de hoy; `mes` solo cambia `mes`, `festivos` y `dias`.
- Día medido: con foto, con objetivo, laborable y sin ausencia, es decir, `SUMA`, `CORTA` o `TERMINADO`. La media y el mejor día salen solo de
  esos. El mejor día es el de todo el histórico y, si empatan, el más reciente (como el prototipo).
- `dias` lleva los días del mes pedido desde la primera foto de ese técnico hasta ayer, sin sábados ni domingos: la web los pinta por la fecha.
  Un día de lunes a viernes sin franja en su horario sí va, como `NO_LABORABLE`.
- `meses`: solo los que tienen mejor tramo y objetivo guardados.

> **Aviso:** en el prototipo, un día de poca carga (`TERMINADO`) no entra en «7 de 18» ni en la media. El spec (§5.2) y el Javadoc de
> `Dias100.Cuenta` dicen que los días medidos son los laborables con foto, no ausente y con objetivo, y eso lo incluye. Manda el spec.

> **Aviso:** `jornadas` sale de `Objetivo_mes`, como en la pestaña Técnicos: se calcula el día 1, así que «lleva 12 de 20» no sube durante el mes.

- [ ] **Step 1: Escribir la prueba del servicio**

`src/test/java/com/reparaciones/servidor/rendimiento/Dias100ServiceTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.MockedStatic;
import org.springframework.web.server.ResponseStatusException;

import java.time.Clock;
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

/** La pestaña «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §5.2 y §7). Hoy = miércoles 16/12/2026. */
class Dias100ServiceTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16), AYER = LocalDate.of(2026, 12, 15);
    static final YearMonth DIC = YearMonth.of(2026, 12), NOV = YearMonth.of(2026, 11), OCT = YearMonth.of(2026, 10);
    static final RachaDias.Resumen SIN_RACHAS = new RachaDias.Resumen(List.of(), null, null);

    final HistoricoProgreso historico = mock(HistoricoProgreso.class);
    final RendimientoDAO dao = mock(RendimientoDAO.class);
    final TecnicoDAO tecnicoDao = mock(TecnicoDAO.class);
    final CalendarioLaboral calendario = mock(CalendarioLaboral.class);
    final Clock reloj = Clock.fixed(HOY.atTime(10, 0).atZone(Jornada.MADRID).toInstant(), Jornada.MADRID);
    final Dias100Service s = new Dias100Service(historico, dao, tecnicoDao, calendario, reloj);

    @BeforeEach void montar() {
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(new Tecnico(1, "Técnico A", true, false)));
        when(dao.papeles()).thenReturn(Map.of(1, "TALLER"));
        when(dao.primeraFoto()).thenReturn(nov(2));
        when(dao.parametros()).thenReturn(Niveles.Parametros.porDefecto());
        nivelesDe(new TreeMap<>());
        when(calendario.festivos()).thenReturn(Set.of(dic(25), dic(8), nov(9)));
        when(historico.todos(AYER)).thenReturn(Map.of());
    }

    private static LocalDate dic(int d) { return LocalDate.of(2026, 12, d); }

    private static LocalDate nov(int d) { return LocalDate.of(2026, 11, d); }

    private static RachaDias.Dia dia(ResultadoDia r, Integer pct) { return new RachaDias.Dia(r, pct); }

    private void nivelesDe(SortedMap<YearMonth, Map<Integer, RendimientoDAO.NivelGuardado>> meses) {
        when(dao.nivelesEntre(YearMonth.of(2026, 7), DIC)).thenReturn(meses);
    }

    private void nivelDeDiciembre(RendimientoDAO.NivelGuardado n) {
        SortedMap<YearMonth, Map<Integer, RendimientoDAO.NivelGuardado>> meses = new TreeMap<>();
        meses.put(DIC, Map.of(1, n));
        nivelesDe(meses);
    }

    /** Histórico del Técnico A: empieza el martes 24/11 (el taller, el 02/11). */
    private static SortedMap<LocalDate, RachaDias.Dia> historicoA() {
        SortedMap<LocalDate, RachaDias.Dia> m = new TreeMap<>();
        m.put(nov(2), dia(ResultadoDia.SIN_FOTO, null));
        m.put(nov(9), dia(ResultadoDia.FESTIVO, null));
        m.put(nov(24), dia(ResultadoDia.SUMA, 130));
        m.put(nov(25), dia(ResultadoDia.SIN_FOTO, null));
        m.put(nov(27), dia(ResultadoDia.NO_LABORABLE, null));       // viernes sin franja en su horario
        m.put(nov(28), dia(ResultadoDia.NO_LABORABLE, null));       // sábado
        m.put(nov(29), dia(ResultadoDia.NO_LABORABLE, 150));        // domingo con foto
        m.put(nov(30), dia(ResultadoDia.CORTA, 50));
        m.put(dic(1), dia(ResultadoDia.SUMA, 130));
        m.put(dic(2), dia(ResultadoDia.CORTA, 80));
        m.put(dic(3), dia(ResultadoDia.TERMINADO, 91));
        m.put(dic(4), dia(ResultadoDia.NO_VINO, 0));
        m.put(dic(7), dia(ResultadoDia.SIN_OBJETIVO, 160));
        m.put(dic(8), dia(ResultadoDia.FESTIVO, null));
        m.put(dic(9), dia(ResultadoDia.SUMA, 101));
        return m;
    }

    private Dias100 pedir(YearMonth mes, RachaDias.Resumen resumen) {
        try (MockedStatic<RachaDias> racha = mockStatic(RachaDias.class)) {
            racha.when(() -> RachaDias.de(any())).thenReturn(resumen);
            return s.vista(mes);
        }
    }

    private static RendimientoDAO.NivelGuardado nivel(double jornadas, Double objetivo, Double tramo, LocalDate desde, LocalDate hasta,
                                                      Integer jornadasTramo) {
        Double peso = jornadasTramo == null ? null : 10.0;
        return new RendimientoDAO.NivelGuardado(1, "TALLER", 100, jornadas, 15.0, false, null, null, objetivo, tramo, desde, hasta,
                tramo == null ? null : 20, null, null, null, null, null, peso, peso, jornadasTramo, jornadasTramo == null ? null : 60);
    }

    // ── Cabecera y mes ──

    @Test void sinMesEsElActualYLlevaSusFestivosEnOrden() {
        Dias100 v = pedir(null, SIN_RACHAS);
        assertEquals(HOY, v.hoy());
        assertEquals(nov(2), v.desde());
        assertEquals("2026-12", v.mes());
        assertEquals("2026-12", v.mesActual());
        assertEquals(20, v.jornadasTramo());
        assertEquals(List.of(dic(8), dic(25)), v.festivos());
    }

    @Test void hoyNoEntraEnNingunaCuenta() {
        pedir(null, SIN_RACHAS);
        verify(historico).todos(AYER);
        verifyNoMoreInteractions(historico);
    }

    @Test void unMesFuturoOAnteriorAlPrimerDiaGuardadoEs422() {
        var futuro = assertThrows(ResponseStatusException.class, () -> s.vista(YearMonth.of(2027, 1)));
        assertEquals(422, futuro.getStatusCode().value());
        assertEquals("Ese mes todavía no ha llegado.", futuro.getReason());
        var antes = assertThrows(ResponseStatusException.class, () -> s.vista(OCT));
        assertEquals(422, antes.getStatusCode().value());
        assertEquals("No hay datos de ese mes.", antes.getReason());
        assertDoesNotThrow(() -> pedir(NOV, SIN_RACHAS));
    }

    @Test void elPrimerDiaSoloValeElMesActualYSalenTodosVacios() {
        when(dao.primeraFoto()).thenReturn(null);
        Dias100 v = pedir(DIC, SIN_RACHAS);
        assertNull(v.desde());
        Dias100.FilaTecnico f = v.tecnicos().get(0);
        assertEquals("Técnico A", f.nombre());
        assertNull(f.racha());
        assertNull(f.mejorRacha());
        assertNull(f.ultimoCorte());
        assertEquals(new Dias100.Cuenta(0, 0), f.esteMes());
        assertEquals(new Dias100.Cuenta(0, 0), f.mesAnterior());
        assertNull(f.mediaMes());
        assertNull(f.mejorDia());
        assertEquals(List.of(), f.rachas());
        assertEquals(List.of(), f.dias());
        assertThrows(ResponseStatusException.class, () -> s.vista(NOV));
    }

    @Test void lasJornadasDelTramoSonLasDelMesSiLasTiene() {
        nivelDeDiciembre(nivel(70, 16.0, 15.5, nov(2), nov(27), 25));
        assertEquals(25, pedir(null, SIN_RACHAS).jornadasTramo());
    }

    // ── Quién sale ──

    @Test void soloLosActivosDelTallerYPorNombre() {
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(new Tecnico(3, "Técnico C", true, false),
                new Tecnico(2, "Técnico B", true, false), new Tecnico(1, "Técnico Á", true, false)));
        when(dao.papeles()).thenReturn(Map.of(1, "TALLER", 2, "APOYO", 7, "TALLER"));   // 3 sin grupo guardado: Taller; 7, no activo
        when(historico.todos(AYER)).thenReturn(Map.of(7, historicoA()));
        assertEquals(List.of(1, 3), pedir(null, SIN_RACHAS).tecnicos().stream().map(Dias100.FilaTecnico::idTec).toList());
    }

    // ── Cuentas ──

    @Test void cuentaLosDiasMedidosDeEsteMesYDelAnterior() {
        when(historico.todos(AYER)).thenReturn(Map.of(1, historicoA()));
        Dias100.FilaTecnico f = pedir(null, SIN_RACHAS).tecnicos().get(0);
        assertEquals(new Dias100.Cuenta(2, 4), f.esteMes());                 // sin NO_VINO, SIN_OBJETIVO ni FESTIVO
        assertEquals(new Dias100.Cuenta(1, 2), f.mesAnterior());             // sin el domingo con foto
        assertEquals(101, f.mediaMes());                                     // (130 + 80 + 91 + 101) / 4 = 100,5
        assertEquals(new Dias100.DiaPct(dic(1), 130), f.mejorDia());         // empata con el 24/11: el más reciente
        assertEquals(dic(2), f.ultimoCorte());
    }

    @Test void lasCuentasSonLasDeHoyAunqueSePidaOtroMes() {
        when(historico.todos(AYER)).thenReturn(Map.of(1, historicoA()));
        Dias100 v = pedir(NOV, SIN_RACHAS);
        assertEquals("2026-11", v.mes());
        assertEquals("2026-12", v.mesActual());
        assertEquals(List.of(nov(9)), v.festivos());
        assertEquals(new Dias100.Cuenta(2, 4), v.tecnicos().get(0).esteMes());
        assertEquals(new Dias100.Cuenta(1, 2), v.tecnicos().get(0).mesAnterior());
    }

    // ── Rachas ──

    @Test void lasRachasVanConLoQueCortoCadaUna() {
        when(historico.todos(AYER)).thenReturn(Map.of(1, historicoA()));
        var abierta = new RachaDias.Tramo(dic(9), dic(9), 1, null, null);
        var larga = new RachaDias.Tramo(nov(24), dic(1), 2, dic(2), 80);
        Dias100.FilaTecnico f = pedir(null, new RachaDias.Resumen(List.of(abierta, larga), abierta, larga)).tecnicos().get(0);
        var a = new Dias100.Tramo(dic(9), dic(9), 1, null, null);
        var l = new Dias100.Tramo(nov(24), dic(1), 2, dic(2), 80);
        assertEquals(a, f.racha());
        assertEquals(l, f.mejorRacha());
        assertEquals(List.of(a, l), f.rachas());
    }

    // ── Mejor tramo y objetivo ──

    @Test void mejorTramoYObjetivoDeCadaMesGuardado() {
        LocalDate d1 = LocalDate.of(2026, 9, 1), d2 = LocalDate.of(2026, 9, 28);
        SortedMap<YearMonth, Map<Integer, RendimientoDAO.NivelGuardado>> meses = new TreeMap<>();
        meses.put(YearMonth.of(2026, 9), Map.of(1, nivel(18, null, null, null, null, 20)));     // sin 20 jornadas
        meses.put(OCT, Map.of(1, nivel(40, 16.5, null, null, null, null)));                     // de antes de guardar el tramo
        meses.put(NOV, Map.of(1, nivel(60, 17.1, 16.0, d1, d2, 20)));
        meses.put(DIC, Map.of(1, nivel(81.5, 17.4, 16.4, d1, d2, 20)));
        nivelesDe(meses);
        Dias100.FilaTecnico f = pedir(null, SIN_RACHAS).tecnicos().get(0);
        assertEquals(List.of(new Dias100.Mes("2026-11", 16.0, d1, d2, 17.1), new Dias100.Mes("2026-12", 16.4, d1, d2, 17.4)), f.meses());
        assertTrue(f.conObjetivo());
        assertEquals(81.5, f.jornadas(), 1e-9);
    }

    @Test void sinObjetivoEsteMesDiceLasJornadasQueLleva() {
        nivelDeDiciembre(nivel(12, null, null, null, null, 20));
        Dias100.FilaTecnico f = pedir(null, SIN_RACHAS).tecnicos().get(0);
        assertFalse(f.conObjetivo());
        assertEquals(12, f.jornadas(), 1e-9);
        assertEquals(List.of(), f.meses());
    }

    // ── El calendario ──

    @Test void losDiasDelMesPedidoConSuMotivo() {
        when(historico.todos(AYER)).thenReturn(Map.of(1, historicoA()));
        assertEquals(List.of(
                new Dias100.Dia(dic(1), ResultadoDia.SUMA, 130),
                new Dias100.Dia(dic(2), ResultadoDia.CORTA, 80),
                new Dias100.Dia(dic(3), ResultadoDia.TERMINADO, 91),
                new Dias100.Dia(dic(4), ResultadoDia.NO_VINO, 0),
                new Dias100.Dia(dic(7), ResultadoDia.SIN_OBJETIVO, 160),
                new Dias100.Dia(dic(8), ResultadoDia.FESTIVO, null),
                new Dias100.Dia(dic(9), ResultadoDia.SUMA, 101)), pedir(DIC, SIN_RACHAS).tecnicos().get(0).dias());
    }

    @Test void elCalendarioEmpiezaEnSuPrimeraFotoYNoLlevaFinesDeSemana() {
        when(historico.todos(AYER)).thenReturn(Map.of(1, historicoA()));
        assertEquals(List.of(
                new Dias100.Dia(nov(24), ResultadoDia.SUMA, 130),
                new Dias100.Dia(nov(25), ResultadoDia.SIN_FOTO, null),
                new Dias100.Dia(nov(27), ResultadoDia.NO_LABORABLE, null),
                new Dias100.Dia(nov(30), ResultadoDia.CORTA, 50)), pedir(NOV, SIN_RACHAS).tecnicos().get(0).dias());
    }
}
```

- [ ] **Step 2: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s7 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='Dias100ServiceTest'
```

Esperado: no compila, `constructor Dias100Service in class … cannot be applied to given types`.

- [ ] **Step 3: Escribir el servicio**

`src/main/java/com/reparaciones/servidor/rendimiento/Dias100Service.java`, entero:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.estadisticas.Papel;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Jornada;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

import java.text.Collator;
import java.time.Clock;
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.*;

/** La pestaña «Días al 100 %» del responsable (spec 2026-12-29-progreso-tecnicos §5.2). Hoy no entra en ninguna cuenta: sale mañana,
 *  con el día cerrado. */
@Service
public class Dias100Service {

    /** Los días medidos (§5.2): laborables, con foto, con objetivo y sin ausencia. */
    private static final Set<ResultadoDia> MEDIDOS = EnumSet.of(ResultadoDia.SUMA, ResultadoDia.CORTA, ResultadoDia.TERMINADO);

    private final HistoricoProgreso historico;
    private final RendimientoDAO dao;
    private final TecnicoDAO tecnicoDao;
    private final CalendarioLaboral calendario;
    private final Clock clock;

    @Autowired
    public Dias100Service(HistoricoProgreso historico, RendimientoDAO dao, TecnicoDAO tecnicoDao, CalendarioLaboral calendario) {
        this(historico, dao, tecnicoDao, calendario, Clock.system(Jornada.MADRID));
    }

    Dias100Service(HistoricoProgreso historico, RendimientoDAO dao, TecnicoDAO tecnicoDao, CalendarioLaboral calendario, Clock clock) {
        this.historico = historico;
        this.dao = dao;
        this.tecnicoDao = tecnicoDao;
        this.calendario = calendario;
        this.clock = clock;
    }

    /** @param mes el del calendario; null = el actual
     *  @throws org.springframework.web.server.ResponseStatusException 422 si es futuro o anterior al primer día guardado. */
    public Dias100 vista(YearMonth mes) {
        LocalDate hoy = LocalDate.now(clock.withZone(Jornada.MADRID));
        YearMonth actual = YearMonth.from(hoy);
        YearMonth pedido = mes == null ? actual : mes;
        LocalDate desde = dao.primeraFoto();
        if (pedido.isAfter(actual)) throw regla("Ese mes todavía no ha llegado.");
        if (pedido.isBefore(desde == null ? actual : YearMonth.from(desde))) throw regla("No hay datos de ese mes.");

        Map<Integer, SortedMap<LocalDate, RachaDias.Dia>> dias = historico.todos(hoy.minusDays(1));
        SortedMap<YearMonth, Map<Integer, RendimientoDAO.NivelGuardado>> niveles =
                dao.nivelesEntre(YearMonth.from(Niveles.SUELO), actual);
        Map<Integer, RendimientoDAO.NivelGuardado> nivelesDelMes = niveles.getOrDefault(actual, Map.of());
        Niveles.Parametros p = RendimientoDAO.parametrosDe(nivelesDelMes.values()).orElseGet(dao::parametros);

        Map<Integer, String> papeles = dao.papeles();
        List<Dias100.FilaTecnico> filas = new ArrayList<>();
        for (Tecnico t : tecnicoDao.getAllActivos())
            if (Papel.de(papeles.get(t.getIdTec())).cuentaEnEquipo())
                filas.add(fila(t, dias.getOrDefault(t.getIdTec(), Collections.emptySortedMap()), niveles, actual, pedido));
        filas.sort(Comparator.comparing(Dias100.FilaTecnico::nombre, Collator.getInstance(new Locale("es"))));

        List<LocalDate> festivos = calendario.festivos().stream().filter(d -> YearMonth.from(d).equals(pedido)).sorted().toList();
        return new Dias100(hoy, desde, pedido.toString(), actual.toString(), (int) Math.round(p.minObjetivo()), festivos, filas);
    }

    private static Dias100.FilaTecnico fila(Tecnico t, SortedMap<LocalDate, RachaDias.Dia> dias,
                                            SortedMap<YearMonth, Map<Integer, RendimientoDAO.NivelGuardado>> niveles,
                                            YearMonth actual, YearMonth pedido) {
        int id = t.getIdTec();
        RendimientoDAO.NivelGuardado n = niveles.getOrDefault(actual, Map.of()).get(id);
        RachaDias.Resumen r = RachaDias.de(dias);
        LocalDate ultimoCorte = null;
        Dias100.DiaPct mejorDia = null;
        for (Map.Entry<LocalDate, RachaDias.Dia> e : dias.entrySet()) {
            RachaDias.Dia d = e.getValue();
            if (d.resultado() == ResultadoDia.CORTA) ultimoCorte = e.getKey();
            if (medido(d) && (mejorDia == null || d.pct() >= mejorDia.pct())) mejorDia = new Dias100.DiaPct(e.getKey(), d.pct());
        }
        List<RachaDias.Dia> esteMes = medidos(dias, actual);
        OptionalDouble media = esteMes.stream().mapToInt(RachaDias.Dia::pct).average();
        return new Dias100.FilaTecnico(id, t.getNombre(), n != null && n.objetivo() != null, n == null ? 0 : n.jornadas(),
                tramo(r.actual()), ultimoCorte, tramo(r.mejor()), cuenta(esteMes), cuenta(medidos(dias, actual.minusMonths(1))),
                media.isPresent() ? FotoDia.redondeado(media.getAsDouble()) : null, mejorDia,
                r.tramos().stream().map(Dias100Service::tramo).toList(), meses(id, niveles), diasDe(dias, pedido));
    }

    private static boolean medido(RachaDias.Dia d) {
        return d.pct() != null && MEDIDOS.contains(d.resultado());
    }

    private static List<RachaDias.Dia> medidos(SortedMap<LocalDate, RachaDias.Dia> dias, YearMonth mes) {
        return delMes(dias, mes).values().stream().filter(Dias100Service::medido).toList();
    }

    private static SortedMap<LocalDate, RachaDias.Dia> delMes(SortedMap<LocalDate, RachaDias.Dia> dias, YearMonth mes) {
        return dias.subMap(mes.atDay(1), mes.plusMonths(1).atDay(1));
    }

    private static Dias100.Cuenta cuenta(List<RachaDias.Dia> medidos) {
        return new Dias100.Cuenta((int) medidos.stream().filter(d -> d.resultado() == ResultadoDia.SUMA).count(), medidos.size());
    }

    private static Dias100.Tramo tramo(RachaDias.Tramo t) {
        return t == null ? null : new Dias100.Tramo(t.desde(), t.hasta(), t.dias(), t.corte(), t.pctCorte());
    }

    /** El mejor tramo y el objetivo guardados cada mes. Los meses sin alguno de los dos (pocas jornadas, o filas de antes de guardar el
     *  tramo) no salen. */
    private static List<Dias100.Mes> meses(int idTec, SortedMap<YearMonth, Map<Integer, RendimientoDAO.NivelGuardado>> niveles) {
        List<Dias100.Mes> out = new ArrayList<>();
        niveles.forEach((mes, m) -> {
            RendimientoDAO.NivelGuardado n = m.get(idTec);
            if (n == null || n.objetivo() == null || n.racha() == null || n.rachaDesde() == null || n.rachaHasta() == null) return;
            out.add(new Dias100.Mes(mes.toString(), n.racha(), n.rachaDesde(), n.rachaHasta(), n.objetivo()));
        });
        return out;
    }

    /** Los días del mes desde su primera foto (antes no había nada que medirle) y sin fines de semana, que la web pinta por la fecha. */
    private static List<Dias100.Dia> diasDe(SortedMap<LocalDate, RachaDias.Dia> dias, YearMonth mes) {
        Optional<LocalDate> primera = dias.entrySet().stream().filter(e -> e.getValue().pct() != null).map(Map.Entry::getKey).findFirst();
        if (primera.isEmpty()) return List.of();
        List<Dias100.Dia> out = new ArrayList<>();
        delMes(dias, mes).forEach((dia, d) -> {
            boolean finDeSemana = dia.getDayOfWeek() == DayOfWeek.SATURDAY || dia.getDayOfWeek() == DayOfWeek.SUNDAY;
            if (!dia.isBefore(primera.get()) && !finDeSemana) out.add(new Dias100.Dia(dia, d.resultado(), d.pct()));
        });
        return out;
    }

    private static ResponseStatusException regla(String msg) {
        return new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY, msg);
    }
}
```

- [ ] **Step 4: Verla pasar**

```bash
cd C:/Users/dev/Documents/wt/progreso-s7 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='Dias100ServiceTest'
```

Esperado: 13 pruebas en verde.

- [ ] **Step 5: Commit del servicio**

```bash
cd C:/Users/dev/Documents/wt/progreso-s7 && git add src/main/java/com/reparaciones/servidor/rendimiento/Dias100Service.java src/test/java/com/reparaciones/servidor/rendimiento/Dias100ServiceTest.java && git commit -m "feat(progreso): días al 100 % por técnico, con sus rachas y su mejor tramo de cada mes" -- src/main/java/com/reparaciones/servidor/rendimiento/Dias100Service.java src/test/java/com/reparaciones/servidor/rendimiento/Dias100ServiceTest.java
```

- [ ] **Step 6: Escribir la prueba de la ruta**

La ruta ya está en el contrato, así que debe pasar a la primera. `src/test/java/com/reparaciones/servidor/rendimiento/Dias100ControllerTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.context.annotation.Import;
import org.springframework.http.HttpStatus;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDate;
import java.time.YearMonth;
import java.util.List;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/** GET /api/rendimiento/dias-100 con la cadena de seguridad real: solo RENDIMIENTO (y el ADMIN, que lo incluye). */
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
class Dias100ControllerTest {

    private static final String RUTA = "/api/rendimiento/dias-100";
    private static final LocalDate HOY = LocalDate.of(2026, 12, 16), AYER = LocalDate.of(2026, 12, 15);

    /** Días que no viene (carga por puntos): sin él, lo que lo use esperaría 30 s a la base. */
    @MockBean AusenciaDAO ausenciaDao;
    @MockBean Dias100Service servicio;

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;

    private String token(Rol rol, Integer idTec) {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(9, "usuario_u", "", Set.of(rol), idTec, 0));
    }

    private static Dias100 ejemplo(String mes) {
        var racha = new Dias100.Tramo(AYER, AYER, 1, null, null);
        var fila = new Dias100.FilaTecnico(1, "Técnico A", true, 81.5, racha, null, racha, new Dias100.Cuenta(1, 1),
                new Dias100.Cuenta(0, 0), 104, new Dias100.DiaPct(AYER, 104), List.of(racha),
                List.of(new Dias100.Mes("2026-12", 16.4, AYER.minusDays(30), AYER, 17.4)),
                List.of(new Dias100.Dia(AYER, ResultadoDia.SUMA, 104)));
        return new Dias100(HOY, AYER, mes, "2026-12", 20, List.of(), List.of(fila));
    }

    @Test void soloRendimientoYAdmin() throws Exception {
        when(servicio.vista(null)).thenReturn(ejemplo("2026-12"));
        mvc.perform(get(RUTA).header("Authorization", token(Rol.TECNICO, 4))).andExpect(status().isForbidden());
        mvc.perform(get(RUTA).header("Authorization", token(Rol.LOGISTICA, null))).andExpect(status().isForbidden());
        verifyNoInteractions(servicio);
        mvc.perform(get(RUTA).header("Authorization", token(Rol.ADMIN, null))).andExpect(status().isOk());
        mvc.perform(get(RUTA).header("Authorization", token(Rol.RENDIMIENTO, null))).andExpect(status().isOk())
                .andExpect(jsonPath("$.mes").value("2026-12"))
                .andExpect(jsonPath("$.desde").value("2026-12-15"))
                .andExpect(jsonPath("$.tecnicos[0].racha.dias").value(1))
                .andExpect(jsonPath("$.tecnicos[0].esteMes.al100").value(1))
                .andExpect(jsonPath("$.tecnicos[0].dias[0].resultado").value("SUMA"))
                .andExpect(jsonPath("$.tecnicos[0].dias[0].pct").value(104));
    }

    @Test void elMesVaEnLaDireccion() throws Exception {
        when(servicio.vista(YearMonth.of(2026, 11))).thenReturn(ejemplo("2026-11"));
        mvc.perform(get(RUTA + "?mes=2026-11").header("Authorization", token(Rol.RENDIMIENTO, null)))
                .andExpect(status().isOk()).andExpect(jsonPath("$.mes").value("2026-11"));
        mvc.perform(get(RUTA + "?mes=noviembre").header("Authorization", token(Rol.RENDIMIENTO, null)))
                .andExpect(status().isBadRequest());
    }

    @Test void unMesSinDatosEs422ConSuMensaje() throws Exception {
        when(servicio.vista(YearMonth.of(2025, 1))).thenThrow(new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY,
                "No hay datos de ese mes."));
        var res = mvc.perform(get(RUTA + "?mes=2025-01").header("Authorization", token(Rol.RENDIMIENTO, null)))
                .andExpect(status().isUnprocessableEntity()).andReturn().getResponse();
        assertEquals("No hay datos de ese mes.", res.getErrorMessage());
    }
}
```

- [ ] **Step 7: Pasarla, con la del controlador de siempre**

```bash
cd C:/Users/dev/Documents/wt/progreso-s7 && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='Dias100ServiceTest,Dias100ControllerTest,RendimientoControllerTest'
```

Esperado: todo en verde (13 + 3 nuevas, y las 4 de `RendimientoControllerTest`).

- [ ] **Step 8: Commit de la prueba de la ruta**

```bash
cd C:/Users/dev/Documents/wt/progreso-s7 && git add src/test/java/com/reparaciones/servidor/rendimiento/Dias100ControllerTest.java && git commit -m "test(progreso): dias-100 solo para RENDIMIENTO, con su mes y su 422" -- src/test/java/com/reparaciones/servidor/rendimiento/Dias100ControllerTest.java
```

---

### Task S8: Junta del servidor

Va en la ola 2, con S1-S7 ya traídas a `C:/Users/dev/Documents/wt/servidor-progreso` (rama `dev_progreso_tecnico`), y se hace allí.

**Files:**
- Test (Create): `src/test/java/com/reparaciones/servidor/rendimiento/MismaCifraTest.java`
- Test (Modify): `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java` (una prueba nueva detrás de `elContratoPublicaElHorario`)
- Modify: `docs/api_contract.md` (las listas del taller, líneas 19-24, y «Carga por puntos y rendimiento», línea 402)

> **Aviso:** el reparto pide aquí `CHANGELOG` y versión, pero el servidor no tiene ninguno de los dos: no hay `CHANGELOG.md`, el `pom.xml` lleva
> `1.0-SNAPSHOT` desde el principio y el número va en el tag. El `CHANGELOG.md` del repo raíz es el del cliente de escritorio (acaba en la 0.16.2).
> No se crea ni se cambia nada: el número visible y las novedades van en la web (E1).

**Interfaces:**
- Consumes: todo lo de S1-S7, con las piezas reales: `CargaPanelService`, `RendimientoService`, `HistoricoProgreso`, `RachaDias`, `MiProgresoService`,
  `Dias100Service` y `CierreDias.cerrarPendientes()`. Solo van simulados los DAO y el calendario.
- Produces: `target/openapi.json`, para comparar con `api/openapi.json` de la web.

- [ ] **Step 1: Comprobar que están todas las piezas**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && git status --short && git log --oneline -20 && grep -rn 'UnsupportedOperationException("Task' src/main/java
```

Esperado: árbol limpio y ningún `UnsupportedOperationException("Task …")`. Si queda alguno, falta traer esa tarea: parar y avisar.

- [ ] **Step 2: Escribir la prueba de que las tres cifras son la misma**

Levanta Spring con los DAO simulados, para no depender de los constructores de las otras tareas. Los datos no dependen del día en que corre: todos
trabajan los siete días y el mismo trabajo se sirve en el último día que se pida (hoy para el panel, ayer para el cierre).

`src/test/java/com/reparaciones/servidor/rendimiento/MismaCifraTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.administracion.Salidas;
import com.reparaciones.servidor.dao.AusenciaDAO;
import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.ReparacionDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.estadisticas.FilaTrabajo;
import com.reparaciones.servidor.estadisticas.Valores;
import com.reparaciones.servidor.model.ReparacionResumen;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import com.reparaciones.servidor.service.CargaPanelService;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Jornada;
import com.reparaciones.servidor.util.Periodos;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.context.annotation.Import;
import org.springframework.mock.web.MockHttpServletResponse;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;

/**
 * El panel de carga, la barra del técnico y la foto del cierre dan la misma cifra (spec 2026-12-29-progreso-tecnicos §5.1 y §11), con
 * todas las piezas reales y solo los DAO simulados. Seis técnicos de 8:30 a 14:30 (6 h) todos los días:
 * 1 normal, con trabajo pendiente; 2 con la salida a las 18:00 (9 h); 3 sin objetivo; 4 hoy no viene; 5 sin fila en Objetivo_mes (va contra
 * la mediana); 6 en el 99,6 %, que se ve 100.
 */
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
class MismaCifraTest {

    /** Baterías (1 punto cada una) que cierra cada técnico en el día. */
    private static final Map<Integer, Integer> BATERIAS = new TreeMap<>(Map.of(1, 6, 2, 9, 3, 3, 5, 3, 6, 12));
    private static final List<Integer> MEDIDOS = List.of(1, 2, 3, 5, 6);
    /** Con este objetivo, 12 puntos en 6 h son el 99,6 %. */
    private static final double OBJETIVO_99_6 = 12 / 0.996 * 8 / 6;

    @MockBean ReparacionDAO reparacionDao;
    @MockBean TecnicoDAO tecnicoDao;
    @MockBean HorarioDAO horarioDao;
    @MockBean AusenciaDAO ausenciaDao;
    @MockBean RendimientoDAO dao;
    @MockBean DificultadPuntosDAO puntosDao;
    @MockBean LogDAO logDao;
    @MockBean CalendarioLaboral calendario;

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;
    @Autowired CargaPanelService panel;
    @Autowired CierreDias cierre;

    private final LocalDate hoy = LocalDate.now(Jornada.MADRID), ayer = hoy.minusDays(1);

    @BeforeEach void montar() {
        panel.olvidar();   // la carga compartida es de toda la aplicación: cada prueba empieza sin la de la anterior
        List<Tecnico> tecnicos = new ArrayList<>();
        Map<Integer, String> papeles = new HashMap<>();
        Map<Integer, Horario> vigentes = new HashMap<>();
        Map<Integer, Periodos> periodos = new HashMap<>();
        Horario seisHoras = todosLosDias(LocalTime.of(8, 30), LocalTime.of(14, 30));
        for (int id = 1; id <= 6; id++) {
            tecnicos.add(new Tecnico(id, "Técnico " + "ABCDEF".charAt(id - 1), true, false));
            papeles.put(id, "TALLER");
            vigentes.put(id, seisHoras);
            periodos.put(id, new Periodos(List.of(new Periodos.Periodo(LocalDate.of(2026, 1, 1), seisHoras))));
        }
        when(tecnicoDao.getAllActivos()).thenReturn(tecnicos);
        when(dao.papeles()).thenReturn(papeles);
        when(horarioDao.vigentes(any())).thenReturn(vigentes);
        when(horarioDao.todos()).thenReturn(periodos);
        when(calendario.festivos()).thenReturn(Set.of());
        when(ausenciaDao.ausentesEl(any())).thenReturn(Set.of(4));
        when(ausenciaDao.salidasEl(any())).thenReturn(Map.of(2, new Salidas.Marca(LocalTime.of(18, 0), "Responsable")));
        when(puntosDao.getValores()).thenReturn(Valores.v7().mapa());
        when(dao.parametros()).thenReturn(Niveles.Parametros.porDefecto());
        when(dao.estimacionVigente()).thenReturn(Map.of(TipoAsignacion.NORMAL, 1.5));
        when(dao.niveles(any())).thenReturn(Map.of(
                1, nivel(1, 16, 17.0), 2, nivel(2, 16, 16.0), 3, nivel(3, 10, null), 4, nivel(4, 16, 17.0),
                6, nivel(6, 16, OBJETIVO_99_6)));
        when(dao.filas(any(), any())).thenAnswer(i -> trabajoDe(i.getArgument(1)));
        List<ReparacionResumen> abiertas = List.of(new ReparacionResumen("A_1", "350000000009999", null, null, null, null, null,
                false, false, null, null, 1, 0, null, null, null, 0, false, null, null, null));
        when(reparacionDao.getAsignaciones(any())).thenReturn(abiertas);
        when(reparacionDao.getAsignacionesAbiertasAl(any())).thenReturn(abiertas);
    }

    private static Horario todosLosDias(LocalTime entrada, LocalTime salida) {
        Map<DayOfWeek, Horario.Franja> dias = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : DayOfWeek.values()) dias.put(d, new Horario.Franja(entrada, salida));
        return new Horario(dias, true);
    }

    private static RendimientoDAO.NivelGuardado nivel(int idTec, double nivel, Double objetivo) {
        return new RendimientoDAO.NivelGuardado(idTec, "TALLER", nivel * 50, 50, nivel, false, null, null, objetivo);
    }

    private static List<RendimientoDAO.Fila> trabajoDe(LocalDate dia) {
        List<RendimientoDAO.Fila> out = new ArrayList<>();
        BATERIAS.forEach((id, cuantas) -> {
            for (int i = 0; i < cuantas; i++)
                out.add(new RendimientoDAO.Fila(new FilaTrabajo("R" + id + "_" + i, id, Long.toString(350000000000000L + id * 100 + i),
                        dia.atTime(9, 0).plusMinutes(10L * i), "bati13", null), false));
        });
        return out;
    }

    private MockHttpServletResponse pedir(String ruta, Set<Rol> roles, Integer idTec) throws Exception {
        String token = "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(20, "usuario_u", "", roles, idTec, 0));
        return mvc.perform(get(ruta).header("Authorization", token)).andReturn().getResponse();
    }

    private JsonNode json(String ruta, Set<Rol> roles, Integer idTec) throws Exception {
        MockHttpServletResponse r = pedir(ruta, roles, idTec);
        assertEquals(200, r.getStatus(), ruta);
        return new ObjectMapper().readTree(r.getContentAsByteArray());
    }

    private JsonNode miProgreso(int idTec) throws Exception {
        return json("/api/mi-progreso", Set.of(Rol.TECNICO), idTec);
    }

    private static JsonNode porTecnico(JsonNode lista, int idTec) {
        for (JsonNode n : lista) if (n.path("idTec").asInt() == idTec) return n;
        return fail("Falta el técnico " + idTec);
    }

    private JsonNode filaDelPanel(int idTec) throws Exception {
        return porTecnico(json("/api/reparaciones/carga-tecnicos", Set.of(Rol.RENDIMIENTO), null).path("total"), idTec);
    }

    private static int redondeado(JsonNode fila, String campo) {
        return (int) Math.round(fila.path(campo).asDouble());
    }

    @Test void elPanelYElTecnicoDanLaMismaCifra() throws Exception {
        Map<Integer, Integer> esperado = Map.of(1, 47, 2, 50, 3, 40, 5, 25, 6, 100);
        for (int id : MEDIDOS) {
            int delPanel = redondeado(filaDelPanel(id), "pctHecho");
            JsonNode suyo = miProgreso(id);
            assertEquals(esperado.get(id).intValue(), delPanel, "panel, técnico " + id);
            assertEquals(delPanel, suyo.path("pct").asInt(), "barra, técnico " + id);
            assertTrue(suyo.path("mide").asBoolean());
            assertEquals(id != 3 && id != 5, suyo.path("conObjetivo").asBoolean(), "objetivo, técnico " + id);
            assertEquals(id != 1 && id != 6, suyo.path("terminado").asBoolean(), "terminado, técnico " + id);
        }
    }

    @Test void quienNoVieneHoyNoTienePorcentajeEnNinguno() throws Exception {
        JsonNode fila = filaDelPanel(4);
        assertTrue(fila.path("ausente").asBoolean());
        assertEquals(0, fila.path("pctHecho").asDouble(), 1e-9);
        JsonNode suyo = miProgreso(4);
        assertTrue(suyo.path("visible").asBoolean());
        assertFalse(suyo.path("mide").asBoolean());
        assertTrue(suyo.path("pct").isNull());
    }

    /** D1: si en el panel baja al marcar que sale más tarde, también le baja a él. */
    @Test void alMarcarUnaSalidaCambianLosDos() throws Exception {
        when(ausenciaDao.salidasEl(any())).thenReturn(Map.of());
        assertEquals(75, redondeado(filaDelPanel(2), "pctHecho"));
        assertEquals(75, miProgreso(2).path("pct").asInt());
        when(ausenciaDao.salidasEl(any())).thenReturn(Map.of(2, new Salidas.Marca(LocalTime.of(18, 0), "Responsable")));
        panel.olvidar();   // lo hace el aviso de cada escritura del taller
        assertEquals(50, redondeado(filaDelPanel(2), "pctHecho"));
        assertEquals(50, miProgreso(2).path("pct").asInt());
    }

    @SuppressWarnings("unchecked")
    @Test void laFotoDelCierreEsLoQueEnsenabaElPanel() throws Exception {
        when(dao.cerradoHasta()).thenReturn(ayer.minusDays(1));
        cierre.cerrarPendientes();
        ArgumentCaptor<List<FotoDia>> fotos = ArgumentCaptor.forClass(List.class);
        verify(dao).cerrarDia(eq(ayer), fotos.capture());
        for (int id : MEDIDOS) {
            FotoDia foto = fotos.getValue().stream().filter(f -> f.idTec() == id).findFirst().orElseThrow();
            JsonNode fila = filaDelPanel(id);
            assertEquals(ayer, foto.fecha());
            assertEquals(redondeado(fila, "pctHecho"), foto.pct(), "hecho, técnico " + id);
            assertEquals(redondeado(fila, "pctPendiente"), foto.pctPendiente(), "pendiente, técnico " + id);
            assertEquals(id != 3 && id != 5, foto.conObjetivo(), "objetivo, técnico " + id);
            assertEquals(fila.path("horasHoy").asDouble(), foto.horas(), 1e-9, "horas, técnico " + id);
        }
    }

    @Test void siLosPuntosFallanElPanelSigueYElTecnicoRecibe503() throws Exception {
        when(dao.niveles(any())).thenReturn(Map.of());   // ni niveles ni mediana: no hay carga en puntos
        assertTrue(filaDelPanel(1).path("puntosHecho").isNull());
        assertEquals(503, pedir("/api/mi-progreso", Set.of(Rol.TECNICO), 1).getStatus());
    }

    /** La racha del técnico es la del responsable, más el día de hoy si ya suma. */
    @Test void laRachaEsLaMismaEnLasDosVistas() throws Exception {
        List<LocalDate> laborables = new ArrayList<>();
        for (LocalDate d = ayer; laborables.size() < 5; d = d.minusDays(1)) if (d.getDayOfWeek().getValue() <= 5) laborables.add(0, d);
        List<FotoDia> guardadas = new ArrayList<>();
        for (int i = 0; i < 5; i++)
            for (int id : List.of(1, 6))   // el primero corta; los otros cuatro suman
                guardadas.add(new FotoDia(id, laborables.get(i), i == 0 ? 80 : 100 + i, i == 0 ? 20 : 0, true, 6, 10, 10));
        when(dao.primeraFoto()).thenReturn(laborables.get(0));
        when(dao.fotos(any(), any())).thenAnswer(inv -> {
            LocalDate desde = inv.getArgument(0), hasta = inv.getArgument(1);
            return guardadas.stream().filter(f -> !f.fecha().isBefore(desde) && !f.fecha().isAfter(hasta)).toList();
        });
        JsonNode tecnicos = json("/api/rendimiento/dias-100", Set.of(Rol.RENDIMIENTO), null).path("tecnicos");
        for (int id : List.of(1, 6)) {
            assertEquals(4, porTecnico(tecnicos, id).path("racha").path("dias").asInt());
            assertEquals(4, porTecnico(tecnicos, id).path("mejorRacha").path("dias").asInt());
        }
        assertEquals(4, miProgreso(1).path("racha").asInt());                       // hoy va por el 47 %
        boolean laborable = hoy.getDayOfWeek().getValue() <= 5;                      // en fin de semana la racha no se mueve
        JsonNode sexto = miProgreso(6);
        assertEquals(laborable ? 5 : 4, sexto.path("racha").asInt());
        assertEquals(laborable, sexto.path("esRecord").asBoolean());
    }
}
```

- [ ] **Step 3: Pasarla**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='MismaCifraTest'
```

Esperado: 6 pruebas en verde a la primera, porque el código ya está. Si una cifra no cuadra, el fallo está en la tarea que la calcula (S3 el panel,
S5 el cierre, S6 el técnico, S7 el responsable): no se cambia la prueba para que pase; se avisa con las dos cifras. Si lo que falta es un dato
simulado (un método de un DAO que S3 o S5 usan y aquí no está), se añade a `montar()`.

Para comprobar que la prueba sirve: cambiar un momento `OBJETIVO_99_6` a `12 / 0.994 * 8 / 6`, ver fallar `elPanelYElTecnicoDanLaMismaCifra` con
«expected: <100> but was: <99>» y dejarlo como estaba.

- [ ] **Step 4: Commit de la prueba**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && git add src/test/java/com/reparaciones/servidor/rendimiento/MismaCifraTest.java && git commit -m "test(progreso): el panel, el técnico y la foto del cierre dan la misma cifra" -- src/test/java/com/reparaciones/servidor/rendimiento/MismaCifraTest.java
```

- [ ] **Step 5: Fijar el contrato en `OpenApiContractTest`**

Añadir detrás del método `elContratoPublicaElHorario` (antes del Javadoc `/** 1.15.0: Estadísticas, subproyecto 1. */`):

```java
    /** 1.21.0 (spec 2026-12-29-progreso-tecnicos §5): el progreso del técnico y los días al 100 % del responsable. */
    @Test void elContratoPublicaElProgreso() throws Exception {
        String token = jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", "ADMIN", null));
        var res = mvc.perform(get("/v3/api-docs").header("Authorization", "Bearer " + token)).andReturn().getResponse();
        assertEquals(200, res.getStatus());
        JsonNode doc = JSON.readTree(res.getContentAsString());
        JsonNode paths = doc.get("paths");
        JsonNode esquemas = doc.path("components").path("schemas");

        // Lo del técnico: sin parámetros (siempre lo suyo) y solo porcentajes (D2).
        assertCodigos(paths, "/api/mi-progreso", "get", "200", "403", "503");
        assertTrue(paths.path("/api/mi-progreso").path("get").path("parameters").isMissingNode(), "mi-progreso no tiene parámetros");
        assertTrue(refDeLaRespuesta(paths, "/api/mi-progreso", "get", "200").endsWith("/MiProgreso"));
        assertEquals(Set.of("fecha", "visible", "mide", "pct", "terminado", "conObjetivo", "racha", "mejor", "esRecord", "dias"),
                Set.copyOf(nombres(esquemas.path("MiProgreso").path("properties"))), "ni puntos ni la cifra del objetivo");
        assertNullable(esquemas, "MiProgreso", "pct");
        assertNoNullable(esquemas, "MiProgreso", "fecha", "visible", "mide", "terminado", "conObjetivo", "racha", "mejor", "esRecord", "dias");
        assertNoNullable(esquemas, "MiProgresoDia", "fecha", "resultado");
        assertEquals(List.of("SUMA", "CORTA", "NEUTRO"), valoresDe(esquemas.path("MiProgresoDia").path("properties").path("resultado")));

        // Lo del responsable.
        assertCodigos(paths, "/api/rendimiento/dias-100", "get", "200", "422");
        assertFalse(parametro(paths, "/api/rendimiento/dias-100", "get", "mes").path("required").asBoolean(true), "mes es opcional");
        assertTrue(refDeLaRespuesta(paths, "/api/rendimiento/dias-100", "get", "200").endsWith("/Dias100"));
        assertNullable(esquemas, "Dias100", "desde");
        assertNoNullable(esquemas, "Dias100", "hoy", "mes", "mesActual", "jornadasTramo", "festivos", "tecnicos");
        // racha, mejorRacha y mejorDia pueden ser null, pero son una $ref: la web lo pone en su tipo (client.ts).
        assertNullable(esquemas, "Dias100FilaTecnico", "ultimoCorte", "mediaMes");
        assertNoNullable(esquemas, "Dias100FilaTecnico", "idTec", "nombre", "conObjetivo", "jornadas", "esteMes", "mesAnterior", "rachas",
                "meses", "dias");
        assertFalse(esquemas.path("Dias100Tramo").has("nullable"), "Tramo no es nullable como componente: es el elemento de rachas");
        assertNullable(esquemas, "Dias100Tramo", "corte", "pctCorte");
        assertNoNullable(esquemas, "Dias100Tramo", "desde", "hasta", "dias");
        assertNoNullable(esquemas, "Dias100Cuenta", "al100", "medidos");
        assertNoNullable(esquemas, "Dias100DiaPct", "fecha", "pct");
        assertNoNullable(esquemas, "Dias100Mes", "mes", "mejorTramo", "desde", "hasta", "objetivo");
        assertNoNullable(esquemas, "Dias100Dia", "fecha", "resultado");
        assertNullable(esquemas, "Dias100Dia", "pct");
        assertEquals(List.of("SUMA", "CORTA", "TERMINADO", "NO_VINO", "FESTIVO", "NO_LABORABLE", "SIN_OBJETIVO", "SIN_FOTO"),
                valoresDe(esquemas.path("Dias100Dia").path("properties").path("resultado")));
    }
```

`Set`, `List`, `nombres`, `parametro`, `valoresDe`, `assertCodigos`, `assertNullable`, `assertNoNullable` y `refDeLaRespuesta` ya están en la clase.

- [ ] **Step 6: Pasarla y dejar `target/openapi.json`**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='OpenApiContractTest'
```

Esperado: todo en verde. Si falla solo «Tramo no es nullable como componente», swagger-core ha resuelto los esquemas en otro orden: parar y avisar,
porque el arreglo (`RendimientoOpenApiConfig.REFERENCIAS_NULABLES`) cambia el contrato publicado.

- [ ] **Step 7: Comparar con el contrato que usa la web**

```bash
cd C:/Users/dev/Documents/wt && node -e '
const orden = (x) => Array.isArray(x) ? x.map(orden) : x && typeof x === "object" ? Object.fromEntries(Object.keys(x).sort().map((k) => [k, orden(x[k])])) : x;
const [s, w] = ["servidor-progreso/target/openapi.json", "web-progreso/api/openapi.json"].map((f) => JSON.parse(require("fs").readFileSync(f, "utf8")));
const dif = [];
for (const [que, a, b] of [["ruta", s.paths, w.paths], ["esquema", s.components.schemas, w.components.schemas]])
  for (const k of new Set([...Object.keys(a), ...Object.keys(b)]))
    if (JSON.stringify(orden(a[k])) !== JSON.stringify(orden(b[k]))) dif.push(que + " " + k);
console.log(dif.length ? dif.join("\n") : "igual");'
```

Esperado: `igual`. Si salen diferencias, van al informe con sus nombres: `api/openapi.json` y los tipos de la web no son de esta tarea.

- [ ] **Step 8: Documentar las rutas en `docs/api_contract.md`**

En «Carga por puntos y rendimiento», detrás del punto de `GET /api/rendimiento/ritmo` (termina en «sirve para comparar con el programa externo.») y
antes del de `PUT /api/usuarios/{idUsu}/papel-estadistica`, insertar:

```markdown
- `GET /api/rendimiento/dias-100?mes=AAAA-MM` (1.21.0; solo RENDIMIENTO): los días al 100 % de cada técnico activo del grupo Taller,
  por nombre. Sin `mes`, el actual. `422` «Ese mes todavía no ha llegado.» o «No hay datos de ese mes.» (anterior al primer día
  guardado); `400` si no es un mes. Hoy no entra en ninguna cuenta: sale mañana, con el día cerrado.
  - `{ hoy, desde, mes, mesActual, jornadasTramo, festivos, tecnicos }`. `desde` = el primer día guardado (`null` si aún no hay
    ninguno); `jornadasTramo` = las que hacen falta para tener mejor tramo y objetivo; `festivos` = los del mes pedido.
  - De cada técnico: `racha` (la que sigue abierta) y `mejorRacha`, `null` si no hay; `ultimoCorte`; `rachas`, de la más reciente a
    la más antigua (`{ desde, hasta, dias, corte, pctCorte }`, con `corte` y `pctCorte` a `null` si sigue); `esteMes` y
    `mesAnterior` (`{ al100, medidos }`), `mediaMes` y `mejorDia`, `null` sin días medidos. Estas cuentas son siempre las de hoy: `mes`
    solo cambia `festivos` y `dias`.
  - Días medidos: laborables para él, con foto, con objetivo y sin ausencia. También cuentan los que acabó sin llegar al 100 %
    por no tener más trabajo.
  - `meses` = su mejor tramo y su objetivo guardados cada mes (`{ mes, mejorTramo, desde, hasta, objetivo }`); `conObjetivo` y
    `jornadas`, los de este mes, que se calculan el día 1.
  - `dias` = los del mes pedido, desde su primera foto y sin fines de semana: `{ fecha, resultado, pct }`, con `pct` a `null` sin
    foto. `resultado`: `SUMA`, `CORTA` y, sin sumar ni cortar, `TERMINADO`, `NO_VINO`, `FESTIVO`, `NO_LABORABLE` (no trabaja ese
    día según su horario), `SIN_OBJETIVO` y `SIN_FOTO`. Se decide al leer, con las ausencias, los festivos y los horarios de
    ahora: marcar que un día pasado no vino arregla su racha.
- `GET /api/mi-progreso` (1.21.0; rol TECNICO con ficha de técnico; `403` para los demás): el día del técnico del token. No tiene
  parámetros. `{ fecha, visible, mide, pct, terminado, conObjetivo, racha, mejor, esRecord, dias }`.
  - `pct` es el «% hecho» del panel de carga en el alcance Total, con su mismo cálculo y redondeado (99,5 es 100). `null` si `mide`
    es `false`: hoy no viene o no tiene horas. No lleva puntos ni la cifra del objetivo.
  - `visible: false` para el grupo Apoyo y para quien no está activo: lo demás va vacío. `terminado`: ha hecho algo hoy, no llega al
    100 % y no le queda nada pendiente (lo que espera pieza no cuenta). `conObjetivo: false`: va contra su nivel o la mediana.
  - `racha` y `mejor` son días seguidos al 100 %; ya incluyen hoy si hoy suma. `esRecord`: hoy estrena su mejor racha. `dias` = los
    nueve días anteriores a hoy, del más antiguo al más nuevo, con `SUMA`, `CORTA` o `NEUTRO`.
  - `503` «No se puede calcular tu progreso ahora.» si falla la carga en puntos: aquí no se vuelve a los porcentajes de antes.
  - La carga se comparte entre todos: vale hasta la siguiente escritura del taller y 10 s como mucho.
```

En las listas del taller (línea 19), detrás del punto de `?tecnico=` (termina en «Detalle en `docs/autorizacion_endpoints.md`.»), insertar:

```markdown
- Desde la 1.21.0 piden LOGISTICA (el ADMIN la incluye; un TECNICO recibe `403`): `GET /api/reparaciones/historial`,
  `GET /api/glass/historial`, `GET /api/pulidos/historial` y `GET /api/reparaciones/imei/{imei}/ya-reparados`. Las demás consultas por
  IMEI siguen abiertas al técnico.
```

- [ ] **Step 9: Comprobar los permisos en el código y en su documento**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && grep -n "mi-progreso\|dias-100\|ya-reparados\|historial" docs/autorizacion_endpoints.md; grep -rn -B3 '"/historial"\|ya-reparados"' src/main/java/com/reparaciones/servidor/controller
```

Esperado: el documento nombra `mi-progreso`, `dias-100` y las cuatro rutas, y las cuatro piden `LOGISTICA` en su `@PreAuthorize`. El documento
es de S4: si le falta algo, decirlo en el informe.

- [ ] **Step 10: Commit del contrato y su documento**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && git add docs/api_contract.md src/test/java/com/reparaciones/servidor/OpenApiContractTest.java && git commit -m "docs(progreso): mi-progreso y dias-100 en el contrato de la API" -- docs/api_contract.md src/test/java/com/reparaciones/servidor/OpenApiContractTest.java
```

- [ ] **Step 11: Pasar juntas las pruebas de lo tocado en el servidor**

```bash
cd C:/Users/dev/Documents/wt/servidor-progreso && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh java mvn -q -o test -Dtest='com.reparaciones.servidor.rendimiento.*Test,com.reparaciones.servidor.avisos.*Test,CargaTecnicosControllerTest,PrediccionGlassControllerTest,OpenApiContractTest,EquivalenciaAutorizacionTest'
```

Esperado: todo en verde. Puede pasar de 2 minutos: lanzarla en segundo plano o con el tope de tiempo de la herramienta al máximo. La suite entera,
en CI.

### Task W1: Datos y lógica pura del progreso (`api`, `tramos`, `mensajes`, `recuerdo`)

**Files** (rutas desde `C:/Users/dev/Documents/wt/web-progreso`, la **W** del índice):
- Create: `src/modules/taller/progreso/tramos.ts`
- Create: `src/modules/taller/progreso/mensajes.ts`
- Create: `src/modules/taller/progreso/recuerdo.ts`
- Create: `src/modules/taller/progreso/api.ts`
- Test: `src/modules/taller/progreso/tramos.test.ts`, `mensajes.test.ts`, `recuerdo.test.ts`, `api.test.tsx` (misma carpeta)
- Test (datos inventados, los usa también W3): `src/modules/taller/progreso/test/fabrica.ts`

**Interfaces**
- Consumes: `MiProgreso` y `DiaProgreso` de `@/shared/api/client` (sin `salida`); `CLAVE_CARGA_TECNICOS` = `['carga-tecnicos']` de
  `@/shared/api/cargaTecnicos`; `useIntervaloRefrescoTaller(activo, conectadoMs)` e `INTERVALO_CARGA_MS` de `@/shared/api/refresco`;
  `useSession()` y `tiene(sesion, 'TECNICO')`.
- Produces (contrato del índice):
  ```ts
  export type Nivel = 0 | 1 | 2 | 3 | 4 | 5 | 6
  export function escalonDe(pct: number): number
  export function nivelDe(escalon: number): Nivel
  export const CORTES_NIVEL: readonly { nivel: Nivel; desde: number }[]
  export function colorPunta(pct: number): string
  export type Mensaje = { texto: string; fino?: string; tipo: 'normal' | 'terminado' | 'record' }
  export function mensajeDe(p: MiProgreso, opciones: { vuelta: number }): Mensaje
  export function leerCelebrado(idUsu: number, fecha: string): Nivel
  export function apuntarCelebrado(idUsu: number, fecha: string, nivel: Nivel): void
  export const CLAVE_MI_PROGRESO = ['carga-tecnicos', 'mia'] as const
  export function useMiProgreso(): { progreso: MiProgreso | null }
  ```
  Además, para W3, en `mensajes.ts`: `dias(n: number): string` («1 día», «4 días», con espacio duro) y
  `etiquetaDe(p: MiProgreso): string` (el texto para lectores de pantalla).

**Lo que hay que saber**
- **Errores callados.** `QueryCache.onError` (`src/shared/api/queryClient.ts`) sale en la primera línea con `meta.silenciarError === true`:
  ni un 404 ni un 503 abren el diálogo. `meta.sinCapa === true` evita la capa de carga del marco (`AppLayout.tsx`). Es la misma `meta` que
  `useCargaTecnicos`.
- **El banner no lo gobierna `meta`,** sino `client.ts`: un 503 lo enciende si llega **sin** JSON `{message}`. El servidor contesta con
  `{message}` (`server.error.include-message=always`), así que `clasificar` da `ReglaNegocioError`: sin banner y sin reintento. Las
  pruebas usan ese cuerpo.
- **Se recarga sola:** `invalidateQueries({ queryKey: ['carga-tecnicos'] })` alcanza `['carga-tecnicos', 'mia']` por prefijo, tanto tras
  cualquier escritura (`queryClient.ts`) como con los avisos en directo (`AvisosTaller.tsx`). No se añade nada.
- Al cambiar de usuario, `SessionProvider` vacía la caché (`qc.clear()`): la clave no necesita el usuario.
- El porcentaje llega ya redondeado del servidor. Aquí no se redondea.

Abreviatura de las órdenes, desde **W**: `T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso`.

- [ ] **Step 1: prueba de los tramos (falla)**

Crear `src/modules/taller/progreso/tramos.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { CORTES_NIVEL, colorPunta, escalonDe, nivelDe } from './tramos'

const nivelCon = (pct: number) => nivelDe(escalonDe(pct))

describe('tramos del progreso (spec 2026-12-29 §6.3)', () => {
  it('escalón: nada, chispa y, desde el 100 %, uno cada 5 % con tope en el 150 %', () => {
    expect([0, 89, 90, 99].map(escalonDe)).toEqual([-2, -2, -1, -1])
    expect([100, 104, 105, 109, 110, 145, 149, 150, 230].map(escalonDe)).toEqual([0, 0, 1, 1, 2, 9, 9, 10, 10])
  })
  it('nivel: cambia de color al 100, 110, 120, 130 y 150', () => {
    expect([0, 89, 90, 99].map(nivelCon)).toEqual([0, 0, 1, 1])
    expect([100, 109, 110, 119, 120, 129, 130, 149, 150, 300].map(nivelCon)).toEqual([2, 2, 3, 3, 4, 4, 5, 5, 6, 6])
  })
  it('los cortes que enseña el detalle', () => {
    expect(CORTES_NIVEL.map((c) => c.desde)).toEqual([100, 110, 120, 130, 150])
    expect(CORTES_NIVEL.map((c) => c.nivel)).toEqual([2, 3, 4, 5, 6])
  })
  it('color de la punta: el del degradado en su sitio, y no pasa de los extremos', () => {
    expect(colorPunta(0)).toBe('rgb(62,124,201)')
    expect(colorPunta(15)).toBe('rgb(85,124,208)')
    expect(colorPunta(70)).toBe('rgb(245,138,75)')
    expect(colorPunta(100)).toBe('rgb(255,138,18)')
    expect(colorPunta(140)).toBe('rgb(255,138,18)')
    expect(colorPunta(-5)).toBe('rgb(62,124,201)')
  })
})
```

- [ ] **Step 2: verla fallar**

```bash
cd /c/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso/tramos.test.ts
```
Se espera: falla con «Failed to resolve import "./tramos"».

- [ ] **Step 3: `tramos.ts`**

```ts
/** Tramos del progreso del técnico (spec 2026-12-29-progreso-tecnicos §6.3). Todo con el porcentaje ya redondeado, el que se ve. */

/** 0 nada, 1 chispa, 2 naranja, 3 roja, 4 magenta, 5 violeta, 6 azul. */
export type Nivel = 0 | 1 | 2 | 3 | 4 | 5 | 6

/** Desde qué porcentaje cambia de color la llama. */
export const CORTES_NIVEL: readonly { nivel: Nivel; desde: number }[] = [
  { nivel: 2, desde: 100 },
  { nivel: 3, desde: 110 },
  { nivel: 4, desde: 120 },
  { nivel: 5, desde: 130 },
  { nivel: 6, desde: 150 },
]

/** -2 sin nada, -1 chispa (90-99 %) y, desde el 100 %, de 0 a 10: uno cada 5 %, con tope en el 150 %. El tamaño de la llama va con el escalón. */
export function escalonDe(pct: number): number {
  if (pct < 90) return -2
  if (pct < 100) return -1
  return Math.min(10, Math.floor((pct - 100) / 5))
}

export function nivelDe(escalon: number): Nivel {
  if (escalon < -1) return 0
  if (escalon < 0) return 1
  const pct = 100 + escalon * 5
  return CORTES_NIVEL.reduce<Nivel>((nivel, corte) => (pct >= corte.desde ? corte.nivel : nivel), 2)
}

/** [porcentaje, r, g, b]: los colores del degradado de la barra. */
const CALOR: readonly (readonly [number, number, number, number])[] = [
  [0, 62, 124, 201], [30, 107, 123, 214], [52, 200, 118, 154], [70, 245, 138, 75], [86, 255, 165, 31], [100, 255, 138, 18],
]

/** Color de la punta de la barra: el del degradado en ese sitio. */
export function colorPunta(pct: number): string {
  const p = Math.max(0, Math.min(100, pct))
  const j = Math.max(1, CALOR.findIndex((c) => c[0] >= p))
  const a = CALOR[j - 1]
  const b = CALOR[j]
  const k = (p - a[0]) / (b[0] - a[0])
  const canal = (i: 1 | 2 | 3) => Math.round(a[i] + (b[i] - a[i]) * k)
  return `rgb(${canal(1)},${canal(2)},${canal(3)})`
}
```

- [ ] **Step 4: verla pasar y commit**

La orden del Step 2: 4 pruebas en verde.

```bash
git add src/modules/taller/progreso/tramos.ts src/modules/taller/progreso/tramos.test.ts
git commit -m "feat(progreso): tramos, niveles y color de la barra del técnico" -- src/modules/taller/progreso/tramos.ts src/modules/taller/progreso/tramos.test.ts
```

- [ ] **Step 5: datos inventados y prueba de los mensajes (falla)**

Crear `src/modules/taller/progreso/test/fabrica.ts`:

```ts
import type { DiaProgreso, MiProgreso } from '@/shared/api/client'

const RESULTADO = { S: 'SUMA', C: 'CORTA', N: 'NEUTRO' } as const

/** Los nueve días anteriores al martes 29/12/2026 (del domingo 20 al lunes 28), una letra por día: S suma, C corta, N neutro. */
export function diasDe(letras: string): DiaProgreso[] {
  return [...letras].map((l, i) => ({ fecha: `2026-12-${20 + i}`, resultado: RESULTADO[l as keyof typeof RESULTADO] }))
}

/** Un día normal: 64 %, racha de 4 días y mejor marca de 12. */
export function progreso(p: Partial<MiProgreso> = {}): MiProgreso {
  return {
    fecha: '2026-12-29', visible: true, mide: true, pct: 64, terminado: false, conObjetivo: true,
    racha: 4, mejor: 12, esRecord: false, dias: diasDe('NCSSSNNNS'), ...p,
  }
}
```

Crear `src/modules/taller/progreso/mensajes.test.ts` (los espacios duros van como `\u00a0`):

```ts
import { describe, expect, it } from 'vitest'
import { dias, etiquetaDe, mensajeDe } from './mensajes'
import { progreso } from './test/fabrica'

const texto = (pct: number, vuelta = 0) => mensajeDe(progreso({ pct }), { vuelta }).texto

describe('mensajeDe (spec 2026-12-29 §6.4)', () => {
  it('uno por tramo', () => {
    expect(texto(0)).toBe('Todo listo para empezar.')
    expect(texto(1)).toBe('El día va en marcha.')
    expect(texto(49)).toBe('El día va en marcha.')
    expect(texto(50)).toBe('Buen ritmo.')
    expect(texto(89)).toBe('Buen ritmo.')
    expect(texto(90)).toBe('Ya salta la chispa.')
    expect(texto(99)).toBe('Ya salta la chispa.')
    expect(texto(100)).toBe('Objetivo de hoy, hecho. Buen trabajo.')
    expect(texto(105)).toBe('Por encima de tu objetivo. Muy bien.')
    expect(texto(110)).toBe('Muy por encima de tu objetivo.')
    expect(texto(120)).toBe('Muy buen día, y se nota.')
    expect(texto(130)).toBe('Un día de los grandes.')
    expect(texto(150)).toBe('Llama azul, la más alta. Enhorabuena.')
  })
  it('con la misma vuelta no cambia; con otra, el siguiente del tramo, y vuelve a empezar', () => {
    expect([0, 1, 2, 3].map((v) => texto(92, v))).toEqual(['Ya salta la chispa.', 'Estás muy cerca.', 'Ya casi está.', 'Ya salta la chispa.'])
    expect(mensajeDe(progreso({ pct: 92 }), { vuelta: 0 })).toEqual({ texto: 'Ya salta la chispa.', tipo: 'normal' })
  })
  it('sin objetivo, en ningún tramo se habla del objetivo', () => {
    for (const pct of [0, 1, 50, 90, 100, 105, 110, 120, 130, 150]) {
      for (let vuelta = 0; vuelta < 6; vuelta++) {
        const m = mensajeDe(progreso({ pct, conObjetivo: false, racha: 0, mejor: 0 }), { vuelta })
        expect(m.texto).not.toBe('')
        expect(m.texto).not.toMatch(/objetivo/i)
        expect(m.fino).toBeUndefined()
      }
    }
  })
  it('todo terminado sin llegar al 100 %: solo eso, sin hablar de la racha', () => {
    expect(mensajeDe(progreso({ pct: 82, terminado: true }), { vuelta: 3 })).toEqual({ texto: 'Todo lo de hoy, terminado.', tipo: 'terminado' })
  })
  it('mejor racha: el mensaje del tramo y la marca nueva', () => {
    expect(mensajeDe(progreso({ pct: 101, racha: 13, mejor: 13, esRecord: true }), { vuelta: 1 }))
      .toEqual({ texto: 'Día completo. Bien hecho.', fino: 'Nueva mejor racha: 13\u00a0días.', tipo: 'record' })
    expect(mensajeDe(progreso({ pct: 101, racha: 1, mejor: 1, esRecord: true }), { vuelta: 0 }).fino).toBe('Nueva mejor racha: 1\u00a0día.')
  })
  it('la racha rota no tiene mensaje: sale el del tramo', () => {
    expect(mensajeDe(progreso({ pct: 0, racha: 0 }), { vuelta: 0 })).toEqual({ texto: 'Todo listo para empezar.', tipo: 'normal' })
  })
})

describe('textos sueltos', () => {
  it('dias: singular solo con uno', () => {
    expect([0, 1, 2].map(dias)).toEqual(['0\u00a0días', '1\u00a0día', '2\u00a0días'])
  })
  it('etiquetaDe: lo que leen los lectores de pantalla', () => {
    expect(etiquetaDe(progreso({ pct: 92 }))).toBe('92 % de tu objetivo de hoy. Racha de 4 días')
    expect(etiquetaDe(progreso({ pct: 100, racha: 1 }))).toBe('100 % de tu objetivo de hoy. Racha de 1 día')
    expect(etiquetaDe(progreso({ pct: 64, conObjetivo: false, racha: 0 }))).toBe('64 %')
    expect(etiquetaDe(progreso({ pct: null, mide: false }))).toBe('Racha de 4 días')
  })
})
```

- [ ] **Step 6: verla fallar**

```bash
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso/mensajes.test.ts
```
Se espera: «Failed to resolve import "./mensajes"».

- [ ] **Step 7: `mensajes.ts`**

```ts
import type { MiProgreso } from '@/shared/api/client'

/** `fino`: la segunda parte, con menos peso. */
export type Mensaje = { texto: string; fino?: string; tipo: 'normal' | 'terminado' | 'record' }

const NB = '\u00a0'

/** Por tramo del porcentaje, del más alto al más bajo. En cada uno hay al menos un texto que no habla del objetivo (para quien aún no lo tiene). */
const TRAMOS: readonly { desde: number; textos: readonly string[] }[] = [
  { desde: 150, textos: ['Llama azul, la más alta. Enhorabuena.', 'Llama azul. Un día para recordar.', 'No hay llama más alta que esta.'] },
  { desde: 130, textos: ['Un día de los grandes.', 'Un trabajo excelente el de hoy.'] },
  { desde: 120, textos: ['Muy buen día, y se nota.', 'Hoy todo está saliendo.'] },
  { desde: 110, textos: ['Muy por encima de tu objetivo.', 'Gran ritmo el de hoy.'] },
  { desde: 105, textos: ['Por encima de tu objetivo. Muy bien.', 'La llama crece: buen trabajo.'] },
  { desde: 100, textos: ['Objetivo de hoy, hecho. Buen trabajo.', 'Día completo. Bien hecho.', 'Ahí está: tu objetivo de hoy.'] },
  { desde: 90, textos: ['Ya salta la chispa.', 'Estás muy cerca.', 'Ya casi está.'] },
  { desde: 50, textos: ['Buen ritmo.', 'Más de la mitad, hecha.', 'El día va tomando forma.'] },
  { desde: 1, textos: ['El día va en marcha.', 'Una menos en la lista.', 'Paso a paso.'] },
  { desde: 0, textos: ['Todo listo para empezar.', 'Buenos días. Tu barra empieza aquí.'] },
]

/** «1 día», «4 días», con espacio duro para que no se parta. */
export function dias(n: number): string {
  return `${n}${NB}${n === 1 ? 'día' : 'días'}`
}

/** El mensaje del momento (spec §6.4). `vuelta` elige el texto dentro del tramo: quien llama la sube al guardar, no en cada refresco. */
export function mensajeDe(p: MiProgreso, { vuelta }: { vuelta: number }): Mensaje {
  if (p.terminado) return { texto: 'Todo lo de hoy, terminado.', tipo: 'terminado' }
  const pct = p.pct ?? 0
  const tramo = TRAMOS.find((t) => pct >= t.desde) ?? TRAMOS[TRAMOS.length - 1]
  const textos = p.conObjetivo ? tramo.textos : tramo.textos.filter((t) => !t.toLowerCase().includes('objetivo'))
  const texto = textos[vuelta % textos.length]
  return p.esRecord ? { texto, fino: `Nueva mejor racha: ${dias(p.racha)}.`, tipo: 'record' } : { texto, tipo: 'normal' }
}

/** Texto para lectores de pantalla: «92 % de tu objetivo de hoy. Racha de 4 días». Sin objetivo, solo el porcentaje. */
export function etiquetaDe(p: MiProgreso): string {
  const partes: string[] = []
  if (p.pct !== null) partes.push(p.conObjetivo ? `${p.pct} % de tu objetivo de hoy` : `${p.pct} %`)
  if (p.conObjetivo) partes.push(`Racha de ${p.racha} ${p.racha === 1 ? 'día' : 'días'}`)
  return partes.join('. ')
}
```

- [ ] **Step 8: verla pasar y commit**

La orden del Step 6: 8 pruebas en verde.

```bash
git add src/modules/taller/progreso/mensajes.ts src/modules/taller/progreso/mensajes.test.ts src/modules/taller/progreso/test/fabrica.ts
git commit -m "feat(progreso): mensajes del día del técnico" -- src/modules/taller/progreso/mensajes.ts src/modules/taller/progreso/mensajes.test.ts src/modules/taller/progreso/test/fabrica.ts
```

- [ ] **Step 9: prueba de lo celebrado (falla)**

Crear `src/modules/taller/progreso/recuerdo.test.ts` (`src/test/setup.ts` ya vacía `localStorage` tras cada prueba):

```ts
import { afterEach, describe, expect, it, vi } from 'vitest'
import { apuntarCelebrado, leerCelebrado } from './recuerdo'

const HOY = '2026-12-29'

afterEach(() => vi.restoreAllMocks())

describe('lo celebrado hoy, por usuario (spec 2026-12-29 §6.4)', () => {
  it('sin nada guardado, 0', () => {
    expect(leerCelebrado(8, HOY)).toBe(0)
  })
  it('se recuerda el nivel más alto: bajar y volver a subir no lo borra', () => {
    apuntarCelebrado(8, HOY, 3)
    apuntarCelebrado(8, HOY, 2)
    expect(leerCelebrado(8, HOY)).toBe(3)
    apuntarCelebrado(8, HOY, 5)
    expect(leerCelebrado(8, HOY)).toBe(5)
  })
  it('es de cada usuario (los PCs del taller se comparten) y de cada día', () => {
    apuntarCelebrado(8, HOY, 4)
    expect(leerCelebrado(9, HOY)).toBe(0)
    expect(leerCelebrado(8, '2026-12-30')).toBe(0)
    apuntarCelebrado(8, '2026-12-30', 2)
    expect(leerCelebrado(8, '2026-12-30')).toBe(2)
    expect(localStorage).toHaveLength(1)
  })
  it.each(['{', 'null', '7', '{"fecha":"2026-12-29"}', '{"fecha":"2026-12-29","celebrado":9}', '{"fecha":"2026-12-29","celebrado":"3"}'])('guardado sin forma válida (%s): 0', (crudo) => {
    localStorage.setItem('fsgr.progreso.8', crudo)
    expect(leerCelebrado(8, HOY)).toBe(0)
  })
  it('con el almacenamiento bloqueado no revienta', () => {
    vi.spyOn(Storage.prototype, 'getItem').mockImplementation(() => { throw new Error('bloqueado') })
    vi.spyOn(Storage.prototype, 'setItem').mockImplementation(() => { throw new Error('bloqueado') })
    expect(() => apuntarCelebrado(8, HOY, 2)).not.toThrow()
    expect(leerCelebrado(8, HOY)).toBe(0)
  })
})
```

- [ ] **Step 10: verla fallar**

```bash
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso/recuerdo.test.ts
```
Se espera: «Failed to resolve import "./recuerdo"».

- [ ] **Step 11: `recuerdo.ts`**

```ts
import type { Nivel } from './tramos'

/** Lo ya celebrado hoy, en el navegador (spec 2026-12-29-progreso-tecnicos §6.4). Una clave por usuario que se pisa al cambiar el día. */
const clave = (idUsu: number) => `fsgr.progreso.${idUsu}`

const esNivel = (n: unknown): n is Nivel => typeof n === 'number' && Number.isInteger(n) && n >= 0 && n <= 6

/** El nivel más alto celebrado ese día; 0 si no hay nada o no se puede leer. */
export function leerCelebrado(idUsu: number, fecha: string): Nivel {
  try {
    const guardado = JSON.parse(localStorage.getItem(clave(idUsu)) ?? 'null') as { fecha?: unknown; celebrado?: unknown } | null
    return guardado?.fecha === fecha && esNivel(guardado.celebrado) ? guardado.celebrado : 0
  } catch {
    return 0
  }
}

/** Solo sube. */
export function apuntarCelebrado(idUsu: number, fecha: string, nivel: Nivel): void {
  if (nivel <= leerCelebrado(idUsu, fecha)) return
  try {
    localStorage.setItem(clave(idUsu), JSON.stringify({ fecha, celebrado: nivel }))
  } catch {
    // sin almacenamiento: se puede volver a celebrar al recargar
  }
}
```

- [ ] **Step 12: verla pasar y commit**

La orden del Step 10: 10 pruebas en verde.

```bash
git add src/modules/taller/progreso/recuerdo.ts src/modules/taller/progreso/recuerdo.test.ts
git commit -m "feat(progreso): recordar lo celebrado hoy por usuario" -- src/modules/taller/progreso/recuerdo.ts src/modules/taller/progreso/recuerdo.test.ts
```

- [ ] **Step 13: prueba de la consulta (falla)**

Crear `src/modules/taller/progreso/api.test.tsx`:

```tsx
import { act, screen, waitFor } from '@testing-library/react'
import { HttpResponse, http } from 'msw'
import { describe, expect, it, vi } from 'vitest'
import type { MiProgreso } from '@/shared/api/client'
import { CLAVE_CARGA_TECNICOS } from '@/shared/api/cargaTecnicos'
import { estaConectado } from '@/shared/api/conexion'
import { INTERVALO_CARGA_MS } from '@/shared/api/refresco'
import type { Sesion } from '@/shared/session/storage'
import { renderConProviders, SESION_ADMIN, SESION_RENDIMIENTO, SESION_SUPER, SESION_TEC } from '@/test/render'
import { server } from '@/test/server'
import { CLAVE_MI_PROGRESO, useMiProgreso } from './api'
import { progreso } from './test/fabrica'

function Sonda() {
  const { progreso: p } = useMiProgreso()
  return <p>{p ? `pct ${p.pct}` : 'nada'}</p>
}
const abrir = (sesion: Sesion) => renderConProviders(<Sonda />, { sesion })

/** Cuenta las peticiones y contesta lo que haya en `respuesta` en ese momento. */
function servir(inicial: MiProgreso | { status: number }) {
  const s = { n: 0, respuesta: inicial }
  server.use(http.get('*/api/mi-progreso', () => {
    s.n++
    return 'status' in s.respuesta
      ? HttpResponse.json({ message: 'Fallo de prueba' }, { status: s.respuesta.status })
      : HttpResponse.json(s.respuesta)
  }))
  return s
}

describe('useMiProgreso (spec 2026-12-29 §6.5)', () => {
  it.each([['técnico', SESION_TEC], ['técnico que además es de logística', SESION_SUPER]])('%s: lo pide y lo entrega', async (_n, sesion) => {
    servir(progreso({ pct: 92 }))
    abrir(sesion)
    expect(await screen.findByText('pct 92')).toBeInTheDocument()
  })

  it.each([
    ['admin', SESION_ADMIN],
    ['solo Rendimiento', SESION_RENDIMIENTO],
    ['TECNICO sin ficha', { ...SESION_TEC, idTec: null }],
  ])('%s: ni lo pide', async (_n, sesion) => {
    const s = servir(progreso())
    abrir(sesion)
    await new Promise((r) => setTimeout(r, 50))
    expect(s.n).toBe(0)
    expect(screen.getByText('nada')).toBeInTheDocument()
  })

  it('oculto (Apoyo): nada', async () => {
    const s = servir(progreso({ visible: false, mide: false, pct: null }))
    const { queryClient } = abrir(SESION_TEC)
    await waitFor(() => expect(queryClient.getQueryData(CLAVE_MI_PROGRESO)).toBeDefined())
    expect(s.n).toBe(1)
    expect(screen.getByText('nada')).toBeInTheDocument()
  })

  it.each([404, 503])('si la primera carga da %i: nada, sin diálogo y sin banner', async (status) => {
    servir({ status })
    const { queryClient } = abrir(SESION_TEC)
    await waitFor(() => expect(queryClient.getQueryState(CLAVE_MI_PROGRESO)?.status).toBe('error'))
    expect(screen.getByText('nada')).toBeInTheDocument()
    expect(screen.queryByRole('dialog')).not.toBeInTheDocument()
    expect(estaConectado()).toBe(true)
  })

  it('se vuelve a pedir con la regla del panel (tras cualquier escritura) y, si entonces falla, se queda lo último', async () => {
    const s = servir(progreso({ pct: 64 }))
    const { queryClient } = abrir(SESION_TEC)
    await screen.findByText('pct 64')
    s.respuesta = progreso({ pct: 71 })
    await act(() => queryClient.invalidateQueries({ queryKey: CLAVE_CARGA_TECNICOS }))
    expect(await screen.findByText('pct 71')).toBeInTheDocument()
    s.respuesta = { status: 503 }
    await act(() => queryClient.invalidateQueries({ queryKey: CLAVE_CARGA_TECNICOS }))
    await waitFor(() => expect(queryClient.getQueryState(CLAVE_MI_PROGRESO)?.status).toBe('error'))
    expect(screen.getByText('pct 71')).toBeInTheDocument()
    expect(screen.queryByRole('dialog')).not.toBeInTheDocument()
    expect(estaConectado()).toBe(true)
  })

  it('de respaldo, cada 30 s; y no enciende la capa de carga', async () => {
    vi.useFakeTimers({ shouldAdvanceTime: true })
    try {
      const s = servir(progreso())
      const { queryClient } = abrir(SESION_TEC)
      await waitFor(() => expect(s.n).toBe(1))
      expect(queryClient.getQueryCache().find({ queryKey: CLAVE_MI_PROGRESO })?.meta).toEqual({ silenciarError: true, sinCapa: true })
      await screen.findByText('pct 64')
      await act(async () => { await vi.advanceTimersByTimeAsync(INTERVALO_CARGA_MS) })
      await waitFor(() => expect(s.n).toBe(2))
    } finally {
      vi.useRealTimers()
    }
  })
})
```

- [ ] **Step 14: verla fallar**

```bash
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso/api.test.tsx
```
Se espera: «Failed to resolve import "./api"».

- [ ] **Step 15: `api.ts`**

```ts
import { useQuery } from '@tanstack/react-query'
import { CLAVE_CARGA_TECNICOS } from '@/shared/api/cargaTecnicos'
import { api, type MiProgreso } from '@/shared/api/client'
import { INTERVALO_CARGA_MS, useIntervaloRefrescoTaller } from '@/shared/api/refresco'
import { tiene } from '@/shared/session/roles'
import { useSession } from '@/shared/session/SessionProvider'

/** Cuelga de la clave de la carga a propósito: lo que recarga el panel (cualquier escritura, los avisos en directo) recarga también esto. */
export const CLAVE_MI_PROGRESO = [...CLAVE_CARGA_TECNICOS, 'mia'] as const

/** El progreso de hoy del técnico de la sesión (spec 2026-12-29-progreso-tecnicos §6.5). Solo lo pide quien tiene TECNICO y su ficha.
 *  Un fallo no avisa de nada: se queda lo último o, sin datos, `null` y no se pinta (404: servidor anterior; 503: sin carga en puntos). */
export function useMiProgreso(): { progreso: MiProgreso | null } {
  const { sesion } = useSession()
  const esTecnico = tiene(sesion, 'TECNICO') && sesion?.idTec != null
  const intervalo = useIntervaloRefrescoTaller(esTecnico, INTERVALO_CARGA_MS)
  const { data } = useQuery({
    queryKey: CLAVE_MI_PROGRESO,
    queryFn: async (): Promise<MiProgreso | null> => (await api.GET('/api/mi-progreso')).data ?? null,
    enabled: esTecnico,
    refetchInterval: intervalo,
    meta: { silenciarError: true, sinCapa: true },
  })
  return { progreso: esTecnico && data?.visible ? data : null }
}
```

- [ ] **Step 16: verla pasar, tipos y lint**

```bash
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso/api.test.tsx src/modules/taller/progreso/tramos.test.ts src/modules/taller/progreso/mensajes.test.ts src/modules/taller/progreso/recuerdo.test.ts
bash $T/turno.sh web npx tsc -b
npx eslint src/modules/taller/progreso
```
Se espera: los cuatro ficheros en verde (en `api.test.tsx`, 10 pruebas) y nada de `tsc` ni de `eslint` en los ficheros de esta tarea. Si `tsc`
señala ficheros de otra tarea en curso, se dice en el informe y no se tocan.

- [ ] **Step 17: commit**

```bash
git add src/modules/taller/progreso/api.ts src/modules/taller/progreso/api.test.tsx
git commit -m "feat(progreso): consulta del progreso del técnico, callada si falla" -- src/modules/taller/progreso/api.ts src/modules/taller/progreso/api.test.tsx
```

---

### Task W2: El fuego (`BarraFuego`, `LlamaEscalon`, `MiniLlama` y `fuego.css`)

**Files** (rutas desde `C:/Users/dev/Documents/wt/web-progreso`, la **W** del índice; todos en `src/modules/taller/progreso/fuego/`):
- Create: `movimiento.ts` (cuenta del número, recorrido de niveles, ritmo del pulso, golpe y celebración), `piezas.tsx` (los dibujos del fuego),
  `fuego.css`, `MiniLlama.tsx`, `Llama.tsx`, `BarraFuego.tsx`
- Test: `movimiento.test.ts`, `fuego.css.test.ts`, `MiniLlama.test.tsx`, `Llama.test.tsx`, `BarraFuego.test.tsx`

No se toca nada más. `tramos.ts` es de W1: se importa, no se crea.

**Interfaces**
- Consumes:
  ```ts
  // ../tramos (W1)
  type Nivel = 0 | 1 | 2 | 3 | 4 | 5 | 6
  escalonDe(pct: number): number      // -2 (<90), -1 (90-99), 0..10
  nivelDe(escalon: number): Nivel
  colorPunta(pct: number): string     // rgb(...)
  // el ERP
  sinMovimiento(): boolean            // @/shared/ui/Deslizante
  cn(...)                             // @/shared/lib/utils
  ```
- Produces (contrato del índice):
  ```ts
  BarraFuego(p: { pct: number; terminado: boolean; tamano: 'cabecera' | 'detalle'; celebrar?: boolean; etiqueta: string; className?: string }): JSX.Element
  LlamaEscalon(p: { escalon: number; className?: string }): JSX.Element | null   // en Llama.tsx; solo la usa BarraFuego
  MiniLlama(p: { nivel?: Nivel; apagada?: boolean; viva?: boolean; className?: string }): JSX.Element
  ```

**Lo que hay que saber**
- **La llama va dentro de `BarraFuego`, en los dos tamaños.** En la cabecera arde a la derecha de la barra; en el detalle, encima y a la
  derecha. Quien la usa no pinta la llama aparte. Los pasos 7 a 9 traen además una `Llama` suelta y sus pruebas: se quitó al terminar, solo
  queda `LlamaEscalon`.
- **`className` manda en el ancho.** El elemento de fuera mide lo que la barra (96 px en la cabecera, todo el ancho en el detalle). El sitio de la
  chispa (10 px) y el de la llama (32 px) son su `margin-right`, así que lo de al lado se aparta solo. `MiniLlama` mide 26×34 si es `viva` y 17×22 si no;
  también lo cambia su `className`. `fuego.css` va fuera de las capas de Tailwind: una utilidad como `w-4` no le gana, una regla de CSS más
  específica sí.
- **El texto:** el nombre del `progressbar` es siempre «Tu progreso de hoy» y `etiqueta` va en `aria-valuetext`, como en el prototipo.
- **`celebrar`** se mira al cambiar `pct`. Quien lo usa puede apuntar la celebración y quitarlo enseguida: no la corta.
- **Cambio de día:** con otra `key` se monta de nuevo y entra desde cero.
- **El pulso:** la ola, el bulto, el latido y el golpe de la llama comparten ritmo y empiezan a la vez (`acompasar`), así que la llama late cuando
  llega la ola. No se tocan las animaciones en pausa: ponerles hora las echaría a andar.
- `StrictMode` monta dos veces en desarrollo: la entrada tiene que salir igual. Hay prueba.
- En jsdom no hay `Element.animate`, `getAnimations` ni maquetación. Se prueban estructura, clases, nivel, aria y relojes; la fluidez se mide en E1.

> **Aviso:** dos cosas cambian a propósito respecto al prototipo. En la cabecera la llama mide 28 px y crece menos por escalón: con los 36 px
> del prototipo, la azul se cortaba con el borde de arriba, porque la cabecera mide 64 px. Y la llama late al llegar la ola en los dos tamaños,
> como pide el spec §6.3; en el prototipo solo latía la de la franja, que ya no existe.

- [ ] **Step 1: esperar a `tramos.ts`**

W1 se programa a la vez y lo crea en su primer paso.

```bash
cd C:/Users/dev/Documents/wt/web-progreso && for i in $(seq 1 55); do [ -f src/modules/taller/progreso/tramos.ts ] && break; sleep 10; done; grep -n "export" src/modules/taller/progreso/tramos.ts
```

Se espera ver `Nivel`, `escalonDe`, `nivelDe`, `CORTES_NIVEL` y `colorPunta`. Si no está, repetir la orden; no crearlo.

- [ ] **Step 2: pruebas del movimiento y del CSS (fallan)**

`src/modules/taller/progreso/fuego/movimiento.test.ts`:

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { acompasar, contar, recorrer, type Fiesta } from './movimiento'

const reducir = () => vi.stubGlobal('matchMedia', (q: string) => ({ matches: q.includes('reduce'), media: q, addEventListener() {}, removeEventListener() {}, addListener() {}, removeListener() {}, onchange: null, dispatchEvent: () => false }))

beforeEach(() => { vi.useFakeTimers() })
afterEach(() => { vi.useRealTimers(); vi.unstubAllGlobals() })

describe('contar', () => {
  it('va de un número a otro sin repetir ninguno y acaba justo', () => {
    const vistos: number[] = []
    contar(60, 73, 900, (n) => vistos.push(n))
    vi.advanceTimersByTime(1000)
    expect(vistos[0]).toBe(60)
    expect(vistos.at(-1)).toBe(73)
    expect(vistos).toEqual([...new Set(vistos)].sort((a, b) => a - b))
    expect(vi.getTimerCount()).toBe(0)
  })

  it('se puede parar a medias', () => {
    const vistos: number[] = []
    const parar = contar(0, 90, 1300, (n) => vistos.push(n))
    vi.advanceTimersByTime(200)
    parar()
    const hasta = vistos.length
    vi.advanceTimersByTime(2000)
    expect(vistos).toHaveLength(hasta)
    expect(vi.getTimerCount()).toBe(0)
  })

  it('con «reducir movimiento», directo', () => {
    reducir()
    const vistos: number[] = []
    contar(0, 90, 1300, (n) => vistos.push(n))
    expect(vistos).toEqual([90])
  })
})

describe('recorrer', () => {
  const lanzar = (desde: number, meta: number, espera = 0) => {
    const pasos: [number, Fiesta][] = []
    const parar = recorrer(desde, meta, espera, (e, f) => pasos.push([e, f]))
    return { pasos, parar }
  }

  it('sube los escalones uno a uno en medio segundo como mucho, y celebra los cambios de color y el final', () => {
    const { pasos } = lanzar(-1, 4)
    expect(pasos).toEqual([[0, 'chica']])
    vi.advanceTimersByTime(500)
    expect(pasos).toEqual([[0, 'chica'], [1, null], [2, 'chica'], [3, null], [4, 'grande']])
    const largo = lanzar(-2, 10)
    vi.advanceTimersByTime(500)
    expect(largo.pasos.at(-1)).toEqual([10, 'grande'])
  })

  it('desde el 100 % el final es una celebración chica; al bajar, directo y sin celebrar', () => {
    expect(lanzar(1, 2).pasos).toEqual([[2, 'chica']])
    expect(lanzar(7, 1, 260).pasos).toEqual([[1, null]])
    expect(lanzar(3, -2, 260).pasos).toEqual([[-2, null]])
  })

  it('espera a que llegue la barra y se puede parar', () => {
    const { pasos, parar } = lanzar(-1, 0, 260)
    vi.advanceTimersByTime(259)
    expect(pasos).toEqual([])
    parar()
    vi.advanceTimersByTime(1000)
    expect(pasos).toEqual([])
    expect(vi.getTimerCount()).toBe(0)
  })
})

describe('acompasar', () => {
  it('pone en hora solo el pulso que está en marcha', () => {
    const hecha = (animationName: string, playState = 'running') => ({ animationName, playState, startTime: 700 })
    const ola = hecha('fuego-ola'), recibe = hecha('fuego-recibe'), vaiven = hecha('fuego-vaiven'), parada = hecha('fuego-bulto', 'paused')
    const raiz = Object.assign(document.createElement('div'), { getAnimations: () => [ola, recibe, vaiven, parada] as unknown as Animation[] })
    acompasar(raiz)
    vi.advanceTimersByTime(50)
    expect([ola, recibe, vaiven, parada].map((a) => a.startTime)).toEqual([0, 0, 700, 700])
  })
})
```

`src/modules/taller/progreso/fuego/fuego.css.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
// `css: false` en vitest deja vacío el CSS importado: se lee del disco (vitest corre desde la raíz del proyecto).
// @ts-expect-error la app no incluye los tipos de node; solo este test lee un fichero
import { readFileSync } from 'node:fs'

const css: string = (readFileSync('src/modules/taller/progreso/fuego/fuego.css', 'utf-8') as string).replace(/\/\*[\s\S]*?\*\//g, '')
const nombres = (r: RegExp) => [...css.matchAll(r)].map((m) => m[1])

describe('fuego.css', () => {
  it('clases, variables y animaciones, todas con su prefijo', () => {
    expect(nombres(/\.([a-z][\w-]*)/gi).filter((n) => !/^fuego(-|$)/.test(n))).toEqual([])
    expect(nombres(/--([\w-]+)/g).filter((n) => !n.startsWith('fuego-'))).toEqual([])
    expect(nombres(/@keyframes ([\w-]+)/g).filter((n) => !n.startsWith('fuego-'))).toEqual([])
  })

  it('las animaciones solo mueven transform, scale y opacity', () => {
    const fotogramas = css.split('@keyframes').slice(1).map((t) => t.slice(0, t.search(/\n\}/))).join('')
    expect(new Set([...fotogramas.matchAll(/^\s+([a-z-]+):/gm)].map((m) => m[1]))).toEqual(new Set(['transform', 'opacity', 'scale']))
  })

  it('el ritmo del pulso de cada tramo es el del spec', () => {
    expect(nombres(/--fuego-ritmo: ([\d.]+s)/g)).toEqual(['3.2s', '2.7s', '2.5s', '2.3s', '2.1s', '1.95s', '1.8s'])
  })

  it('quieto con «reducir movimiento» y con la pestaña oculta', () => {
    expect(css).toMatch(/prefers-reduced-motion: reduce[\s\S]*animation: none !important;\s*transition: none !important/)
    expect(css).toMatch(/\[data-oculta\] \*[\s\S]*animation-play-state: paused !important/)
  })
})
```

- [ ] **Step 3: verlas fallar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/progreso/fuego/movimiento.test.ts src/modules/taller/progreso/fuego/fuego.css.test.ts
```

Se espera: FAIL en los dos ficheros; no existen `./movimiento` ni `fuego.css`.

- [ ] **Step 4: `movimiento.ts` y `fuego.css`**

`src/modules/taller/progreso/fuego/movimiento.ts`:

```ts
import { useCallback, useEffect, useRef, useState, useSyncExternalStore } from 'react'
import { sinMovimiento } from '@/shared/ui/Deslizante'
import { nivelDe } from '../tramos'

/** Cómo llega la barra a su sitio: duración, curva y espera antes de encender (primero el tirón, luego prende). Al subir se pasa un
 *  poco y vuelve. */
export const MODOS = {
  entrar: { ms: 1300, curva: 'cubic-bezier(.3,.55,.25,1)', espera: 1050 },
  guardar: { ms: 900, curva: 'cubic-bezier(.3,1.75,.45,1)', espera: 260 },
  normal: { ms: 650, curva: 'cubic-bezier(.3,.9,.3,1)', espera: 120 },
} as const

/** Cuenta de `de` a `a` en `ms`, frenando al final, y llama a `poner` con cada entero nuevo. Devuelve cómo pararla. Sin movimiento, directo. */
export function contar(de: number, a: number, ms: number, poner: (n: number) => void): () => void {
  if (de === a || sinMovimiento()) {
    poner(a)
    return () => {}
  }
  const inicio = performance.now()
  let marco = 0
  let puesto: number | null = null
  const paso = (t: number) => {
    const k = Math.min(1, Math.max(0, (t - inicio) / ms))
    const n = Math.round(de + (a - de) * (1 - (1 - k) ** 2.2))
    if (n !== puesto) {
      puesto = n
      poner(n)
    }
    if (k < 1) marco = requestAnimationFrame(paso)
  }
  paso(inicio)
  return () => cancelAnimationFrame(marco)
}

export type Fiesta = 'grande' | 'chica' | null

/** Va del escalón `desde` a `meta`. Al subir varios los recorre uno a uno, para que la llama crezca y pase por sus colores: medio
 *  segundo como mucho. Al bajar, o sin movimiento, directo. Devuelve cómo pararlo. */
export function recorrer(desde: number, meta: number, espera: number, alPaso: (escalon: number, fiesta: Fiesta) => void): () => void {
  const saltos = meta - desde
  const final: Fiesta = desde < 0 ? 'grande' : 'chica'
  const ritmo = Math.min(150, 500 / saltos)
  let reloj = 0
  let visto = desde
  const avanzar = () => {
    const escalon = Math.max(0, visto + 1)
    const color = nivelDe(escalon) !== nivelDe(visto)
    visto = escalon
    alPaso(escalon, escalon === meta ? final : color ? 'chica' : null)
    if (escalon < meta) reloj = window.setTimeout(avanzar, ritmo)
  }
  const salir = () => {
    if (meta < 0 || saltos <= 1 || sinMovimiento()) alPaso(meta, meta >= 0 && saltos > 0 ? final : null)
    else avanzar()
  }
  if (saltos > 0 && espera > 0 && !sinMovimiento()) reloj = window.setTimeout(salir, espera)
  else salir()
  return () => window.clearTimeout(reloj)
}

/** El escalón que se ve y cómo llevarlo a otro. `fiesta` va en el paso que hay que celebrar, solo si se pidió al llamar a `ir`. */
export function useRecorrido(inicial: () => number) {
  const [paso, setPaso] = useState<{ escalon: number; fiesta: Fiesta }>(() => ({ escalon: inicial(), fiesta: null }))
  const visto = useRef(paso.escalon)
  const parar = useRef<(() => void) | null>(null)
  // Celebración pedida y aún sin dar: si llega otro dato durante la espera, no se pierde.
  const pendiente = useRef(false)
  const ir = useCallback((meta: number, espera: number, celebra: boolean) => {
    parar.current?.()
    if (meta === visto.current) {
      pendiente.current = false
      return
    }
    pendiente.current = meta >= 0 && (celebra || pendiente.current)
    parar.current = recorrer(visto.current, meta, espera, (escalon, fiesta) => {
      visto.current = escalon
      setPaso({ escalon, fiesta: pendiente.current ? fiesta : null })
      if (escalon === meta) pendiente.current = false
    })
  }, [])
  useEffect(() => () => parar.current?.(), [])
  return [paso, ir] as const
}

const alCambiarPestana = (f: () => void) => {
  document.addEventListener('visibilitychange', f)
  return () => document.removeEventListener('visibilitychange', f)
}

/** ¿Está oculta la pestaña? Con ella oculta no se mueve nada. */
export const usePestanaOculta = () => useSyncExternalStore(alCambiarPestana, () => document.hidden)

const PULSO = new Set(['fuego-ola', 'fuego-bulto', 'fuego-cabeza', 'fuego-anhelo', 'fuego-latido', 'fuego-recibe'])

/** Pone en hora la ola y el latido de la chispa o la llama: empiezan a la vez, y la llama late justo cuando le llega la ola. Las paradas
 *  no se tocan: ponerles hora las echaría a andar y dejarían de obedecer al CSS. */
export function acompasar(raiz: HTMLElement): () => void {
  const marco = requestAnimationFrame(() => {
    if (typeof raiz.getAnimations !== 'function') return // jsdom
    for (const a of raiz.getAnimations({ subtree: true })) {
      if (PULSO.has((a as CSSAnimation).animationName) && a.playState !== 'paused') a.startTime = 0
    }
  })
  return () => cancelAnimationFrame(marco)
}

const puedeAnimar = (raiz: HTMLElement) => typeof raiz.animate === 'function' && !sinMovimiento()

/** El golpe de subir: destello en la punta, y la barra se infla y vuelve. */
export function golpear(raiz: HTMLElement) {
  if (!puedeAnimar(raiz)) return
  raiz.querySelector('.fuego-fogonazo')?.animate(
    [{ opacity: 0, transform: 'scale(.25)' }, { opacity: 0.95, transform: 'scale(.9)', offset: 0.25 }, { opacity: 0, transform: 'scale(1.5)' }],
    { duration: 650, easing: 'ease-out' },
  )
  raiz.querySelector('.fuego-pista')?.animate(
    [{ transform: 'scaleY(1)' }, { transform: 'scaleY(1.4)', offset: 0.22 }, { transform: 'scaleY(.84)', offset: 0.55 }, { transform: 'scaleY(1.08)', offset: 0.78 }, { transform: 'scaleY(1)' }],
    { duration: 700, easing: 'ease-out' },
  )
}

/** La celebración: la llama se agacha, salta y suelta un puñado de ascuas. La grande (al llegar al 100 %), además, con un destello por
 *  la barra. En la cabecera va recogida, para no salirse. Menos de 1,3 s, y las ascuas se quitan solas. */
export function celebracion(raiz: HTMLElement, grande: boolean) {
  if (!puedeAnimar(raiz)) return
  const llama = raiz.querySelector<HTMLElement>('.fuego-llama')
  if (llama) {
    const cabecera = raiz.classList.contains('fuego-cabecera')
    const salto = cabecera ? (grande ? 'scale(1.1,1.2)' : 'scale(1.05,1.1)') : grande ? 'scale(1.12,1.38)' : 'scale(1.06,1.24)'
    llama.animate(
      [{ transform: 'scale(1,1)' }, { transform: 'scale(1.12,.86)', offset: 0.16 }, { transform: salto, offset: 0.42 }, { transform: 'scale(.97,.93)', offset: 0.72 }, { transform: 'scale(1,1)' }],
      { duration: grande ? 950 : 650, easing: 'ease-out' },
    )
    const cuantas = grande ? (cabecera ? 9 : 18) : 7
    const radio = cabecera ? 22 : 46
    for (let i = 0; i < cuantas; i++) {
      const ascua = document.createElement('i')
      const t = 2 + Math.random() * (cabecera ? 1.5 : 3.5)
      ascua.className = 'fuego-ascua'
      ascua.style.cssText = `width:${t}px;height:${t}px;background:var(${i % 3 ? '--fuego-l1' : '--fuego-m2'})`
      llama.append(ascua)
      const angulo = -Math.PI * (0.12 + (0.76 * (i + Math.random() * 0.6)) / cuantas)
      const d = radio * (0.7 + Math.random() * 0.7)
      const x = Math.cos(angulo) * d * (cabecera ? 0.8 : 1.35)
      const y = Math.sin(angulo) * d
      ascua.animate(
        [{ transform: 'translate(0,0) scale(.4)', opacity: 0 }, { opacity: 1, offset: 0.15 }, { transform: `translate(${x * 0.85}px,${y}px) scale(1.1)`, opacity: 1, offset: 0.55 }, { transform: `translate(${x}px,${y * 0.72}px) scale(.2)`, opacity: 0 }],
        { duration: 800 + Math.random() * 250, delay: 200, easing: 'cubic-bezier(.15,.7,.4,1)', fill: 'both' },
      ).onfinish = () => ascua.remove()
    }
  }
  if (grande) {
    raiz.querySelector('.fuego-brillo')?.animate(
      [{ transform: 'translateX(-100%)', opacity: 1 }, { transform: 'translateX(290%)', opacity: 1 }],
      { duration: 750, delay: 150, easing: 'ease-in-out' },
    )
  }
}
```

`src/modules/taller/progreso/fuego/fuego.css`:

```css
/* El fuego del progreso del técnico (prototipo aprobado: docs/superpowers/specs/assets/2026-12-29-progreso-tecnico-prototipo.html).
   Todo lo que se repite usa solo transform, scale y opacity. Los colores son propios: no son los de los avisos ni los del panel de carga.
   Quien lo usa pone el ancho de la barra o el tamaño de MiniLlama con su clase. */
.fuego {
  --fuego-l1: #ffa51f;
  --fuego-l2: #f26a0c;
  --fuego-m1: #ffd24a;
  --fuego-m2: #ffb020;
  --fuego-n1: #fffbe6;
  --fuego-n2: #ffe98f;
  --fuego-halo: 255, 150, 30;
  --fuego-verde: #4caf50;
  --fuego-verde-claro: #7cc480;
  --fuego-vel: 1;
  /* el pulso: ritmo, fuerza de la luz, de la ola y del bulto, y golpe del latido */
  --fuego-ritmo: 3.2s;
  --fuego-fuerza: 0.3;
  --fuego-ola: 0.32;
  --fuego-bulto: 0.12;
  --fuego-golpe: 1;
  --fuego-luz: #fff;
}
.fuego[data-nivel='1'] {
  --fuego-ritmo: 2.7s;
  --fuego-fuerza: 0.45;
  --fuego-ola: 0.4;
  --fuego-bulto: 0.25;
  --fuego-golpe: 1.12;
  --fuego-luz: #ffe7ae;
}
.fuego[data-nivel='2'] {
  --fuego-ritmo: 2.5s;
  --fuego-ola: 0.5;
  --fuego-bulto: 0.25;
  --fuego-golpe: 1.05;
  --fuego-luz: var(--fuego-n2);
}
.fuego[data-nivel='3'] {
  --fuego-l1: #ff7a1a;
  --fuego-l2: #de2a08;
  --fuego-m1: #ffb62e;
  --fuego-m2: #ff8a1c;
  --fuego-n1: #fff7d6;
  --fuego-n2: #ffdd7a;
  --fuego-halo: 255, 90, 20;
  --fuego-vel: 0.92;
  --fuego-ritmo: 2.3s;
  --fuego-ola: 0.44;
  --fuego-bulto: 0.3;
  --fuego-golpe: 1.06;
  --fuego-luz: var(--fuego-m1);
}
.fuego[data-nivel='4'] {
  --fuego-l1: #ff4668;
  --fuego-l2: #b80d4c;
  --fuego-m1: #ff9470;
  --fuego-m2: #ff5f6b;
  --fuego-n1: #fff3e0;
  --fuego-n2: #ffc99a;
  --fuego-halo: 235, 30, 90;
  --fuego-vel: 0.85;
  --fuego-ritmo: 2.1s;
  --fuego-ola: 0.48;
  --fuego-bulto: 0.34;
  --fuego-golpe: 1.07;
  --fuego-luz: var(--fuego-m1);
}
.fuego[data-nivel='5'] {
  --fuego-l1: #b44bf2;
  --fuego-l2: #6216be;
  --fuego-m1: #ee9bff;
  --fuego-m2: #cb62f7;
  --fuego-n1: #fff5ff;
  --fuego-n2: #f8cbff;
  --fuego-halo: 150, 60, 240;
  --fuego-vel: 0.79;
  --fuego-ritmo: 1.95s;
  --fuego-ola: 0.52;
  --fuego-bulto: 0.38;
  --fuego-golpe: 1.08;
  --fuego-luz: var(--fuego-m1);
}
.fuego[data-nivel='6'] {
  --fuego-l1: #1f9bff;
  --fuego-l2: #1238c9;
  --fuego-m1: #7fe3ff;
  --fuego-m2: #33b5ff;
  --fuego-n1: #fff;
  --fuego-n2: #c8f6ff;
  --fuego-halo: 30, 130, 255;
  --fuego-vel: 0.72;
  --fuego-ritmo: 1.8s;
  --fuego-ola: 0.56;
  --fuego-bulto: 0.42;
  --fuego-golpe: 1.09;
  --fuego-luz: var(--fuego-m1);
}

/* ── La barra ── */
.fuego-marco {
  --fuego-p: 0;
  --fuego-dur: 0.9s;
  --fuego-curva: linear;
  --fuego-tip: #3e7cc9;
  --fuego-pista: #e8eaf0;
  --fuego-pista-sombra: inset 0 1px 2px rgba(0, 18, 50, 0.14);
  --fuego-latido-d: 56px;
  --fuego-anhelo-w: 34px;
  --fuego-chispa-d: 46px;
  --fuego-fogonazo-d: 64px;
  --fuego-bulto-alto: 12px;
  --fuego-bulto-w: 104px;
  position: relative;
  display: block;
  height: 18px;
}
/* sobre el azul noche y en 9 px: pista clara, y la luz recogida para no pisar lo de al lado */
.fuego-cabecera {
  --fuego-pista: rgba(255, 255, 255, 0.22);
  --fuego-pista-sombra: none;
  --fuego-latido-d: 28px;
  --fuego-anhelo-w: 18px;
  --fuego-chispa-d: 32px;
  --fuego-fogonazo-d: 36px;
  --fuego-bulto-alto: 6px;
  --fuego-bulto-w: 44px;
  flex: none;
  width: 96px;
  height: 9px;
  transition: margin-right 0.3s;
}
/* el sitio de la chispa y el de la llama, fuera del ancho de la barra: lo de al lado se aparta */
.fuego-cabecera[data-nivel='1'] {
  margin-right: 10px;
}
.fuego-cabecera[data-encendida] {
  margin-right: 32px;
}
.fuego-barra {
  position: absolute;
  inset: 0;
}
.fuego-pista {
  position: absolute;
  inset: 0;
  border-radius: 9px;
  background: var(--fuego-pista);
  overflow: hidden;
  box-shadow: var(--fuego-pista-sombra);
}
/* sobra un 12 % por la izquierda: así el estirón no deja ver el fondo */
.fuego-lleno {
  position: absolute;
  inset: 0 0 0 -12%;
  border-radius: 9px;
  overflow: hidden;
  background: #3e7cc9;
  transform: translateX(calc((var(--fuego-p) - 100) * 1% / 1.12));
  transition: transform var(--fuego-dur) var(--fuego-curva);
}
/* el color va pegado a la pista, no a lo lleno: la punta siempre tiene el calor de su sitio (los mismos de colorPunta) */
.fuego-color {
  position: absolute;
  inset: 0 0 0 calc(12% / 1.12);
  transform: translateX(calc((100 - var(--fuego-p)) * 1%));
  transition: transform var(--fuego-dur) var(--fuego-curva);
  background: linear-gradient(90deg, #3e7cc9, #6b7bd6 30%, #c8769a 52%, #f58a4b 70%, #ffa51f 86%, #ff8a12);
}
.fuego-nivelc {
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.5s;
  background: linear-gradient(90deg, var(--fuego-l2), var(--fuego-l1) 72%, var(--fuego-m1));
}
.fuego-marco[data-encendida] .fuego-nivelc {
  opacity: 1;
}
.fuego-marco[data-terminado] .fuego-lleno {
  background: var(--fuego-verde-claro);
}
.fuego-marco[data-terminado] .fuego-color {
  background: linear-gradient(90deg, var(--fuego-verde-claro), var(--fuego-verde));
}
.fuego-marco[data-terminado] :is(.fuego-viaja, .fuego-bulto) {
  --fuego-tip: var(--fuego-verde) !important; /* gana al color que pone el guion en la punta */
}

/* ── El pulso: una ola recorre lo lleno hacia la derecha y, al llegar, la chispa o la llama la recibe y late ── */
.fuego-flujo {
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
  width: calc(var(--fuego-p) * 1% / 1.12);
  border-radius: 9px;
  overflow: hidden;
}
.fuego-rizo {
  position: absolute;
  inset: 0 -12px 0 -52px;
  opacity: 0.2;
  background: repeating-linear-gradient(90deg, rgba(255, 255, 255, 0) 0 8px, rgba(255, 255, 255, 0.5) 24px, rgba(255, 255, 255, 0) 32px 40px);
  animation: fuego-rizo calc(var(--fuego-ritmo) * 0.5) linear infinite;
}
.fuego-ola {
  position: absolute;
  inset: 0;
  opacity: 0;
  background: linear-gradient(90deg, transparent 66%, var(--fuego-luz) 91%, var(--fuego-luz) 94%, transparent);
  animation: fuego-ola var(--fuego-ritmo) cubic-bezier(0.45, 0.08, 0.85, 0.7) infinite;
}
.fuego-brillo {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  width: 35%;
  opacity: 0;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.95), transparent);
}
.fuego-viaja {
  position: absolute;
  inset: 0;
  transform: translateX(calc(var(--fuego-p) * 1%));
  transition: transform var(--fuego-dur) var(--fuego-curva);
  pointer-events: none;
}
.fuego-cabeza {
  position: absolute;
  left: -26px;
  width: 26px;
  top: 0;
  bottom: 0;
  border-radius: 9px;
  background: linear-gradient(90deg, rgba(255, 255, 255, 0), #fff);
  transform-origin: 100% 50%;
  opacity: 0.5;
  animation: fuego-cabeza var(--fuego-ritmo) ease-out infinite;
}
.fuego-anhelo {
  position: absolute;
  left: -2px;
  width: var(--fuego-anhelo-w);
  top: 0;
  bottom: 0;
  background: linear-gradient(90deg, #fff, var(--fuego-tip) 22%, transparent);
  transform-origin: 0 50%;
  opacity: 0;
  animation: fuego-anhelo var(--fuego-ritmo) ease-out infinite;
}
.fuego-riel {
  position: absolute;
  inset: 0 -26px;
  overflow-x: clip;
  pointer-events: none;
}
.fuego-riel > .fuego-viaja {
  left: 26px;
  right: 26px;
}
.fuego-latido {
  position: absolute;
  left: calc(var(--fuego-latido-d) / -2);
  top: 50%;
  width: var(--fuego-latido-d);
  height: var(--fuego-latido-d);
  margin-top: calc(var(--fuego-latido-d) / -2);
  border-radius: 50%;
  background: radial-gradient(closest-side, var(--fuego-tip), transparent);
  opacity: 0.3;
  animation: fuego-latido var(--fuego-ritmo) ease-out infinite;
}
/* el mismo pulso visto por fuera: un bulto de luz detrás de la barra, que acompaña a la ola */
.fuego-bulto {
  position: absolute;
  left: 0;
  top: calc(var(--fuego-bulto-alto) * -1);
  bottom: calc(var(--fuego-bulto-alto) * -1);
  width: calc(var(--fuego-p) * 1%);
  opacity: 0;
  pointer-events: none;
  animation: fuego-bulto var(--fuego-ritmo) cubic-bezier(0.45, 0.08, 0.85, 0.7) infinite;
}
.fuego-bulto::after {
  content: '';
  position: absolute;
  top: 0;
  bottom: 0;
  left: 93%;
  width: var(--fuego-bulto-w);
  margin-left: calc(var(--fuego-bulto-w) * -0.54);
  background: radial-gradient(closest-side, var(--fuego-tip) 20%, transparent);
}
.fuego-marco[data-encendida] .fuego-bulto::after {
  background: radial-gradient(closest-side, var(--fuego-l1) 20%, transparent);
}
.fuego-fogonazo {
  position: absolute;
  left: calc(var(--fuego-fogonazo-d) / -2);
  top: 50%;
  width: var(--fuego-fogonazo-d);
  height: var(--fuego-fogonazo-d);
  margin-top: calc(var(--fuego-fogonazo-d) / -2);
  border-radius: 50%;
  opacity: 0;
  background: radial-gradient(closest-side, #fff 12%, var(--fuego-m1) 38%, transparent);
}
.fuego-marco[data-encendida] :is(.fuego-latido, .fuego-cabeza, .fuego-anhelo) {
  visibility: hidden;
  animation: none;
}

/* ── La chispa (90-99 %) ── */
.fuego-chispa {
  position: absolute;
  width: var(--fuego-chispa-d);
  height: var(--fuego-chispa-d);
  left: calc(var(--fuego-chispa-d) / -2);
  top: 50%;
  margin-top: calc(var(--fuego-chispa-d) / -2);
  opacity: 0;
  transform: scale(0.3);
  transition:
    opacity 0.25s,
    transform 0.35s;
  background: radial-gradient(closest-side, rgba(255, 190, 70, 0.8), rgba(255, 154, 31, 0.3) 50%, transparent);
}
.fuego-marco[data-nivel='1'] .fuego-chispa {
  opacity: 1;
  transform: none;
  animation: fuego-recibe var(--fuego-ritmo) ease-out infinite;
}
.fuego-estrella {
  position: absolute;
  inset: 17%;
  width: 66%;
  height: 66%;
}
.fuego-estrella-fuera {
  fill: #f58a07;
}
.fuego-estrella-dentro {
  fill: #fff6d0;
}
.fuego-marco[data-nivel='1'] .fuego-estrella {
  animation: fuego-titila 0.9s ease-in-out infinite;
}
.fuego-brizna {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 4px;
  height: 4px;
  margin: -2px;
  border-radius: 50%;
  background: #f07a0a;
  opacity: 0;
}
.fuego-cabecera .fuego-brizna {
  width: 3px;
  height: 3px;
  background: #ffb347;
}
.fuego-marco[data-nivel='1'] .fuego-brizna {
  animation: fuego-salta 0.95s ease-out var(--fuego-d) infinite;
}

/* ── La llama. Unas lenguas fijas que se cimbrean y otras que nacen en la base, suben, se afilan y se deshacen ── */
.fuego-llama {
  --fuego-esc: calc(0.72 + 0.028 * var(--fuego-escalon));
  --fuego-estira: calc(1 + 0.015 * var(--fuego-escalon));
  --fuego-vuelo: 74px;
  position: absolute;
  width: var(--fuego-llama, 84px);
  height: calc(var(--fuego-llama, 84px) * 1.3);
  pointer-events: none;
  transform-origin: 50% 97%;
}
.fuego-llama[data-encendida] {
  animation: fuego-recibe var(--fuego-ritmo) ease-out infinite;
}
/* En el detalle arde encima de la barra, a la derecha. */
.fuego-hueco {
  position: absolute;
  right: 34px;
  bottom: calc(100% - 4px);
  width: var(--fuego-llama, 84px);
  height: 0;
}
.fuego-hueco > .fuego-llama {
  left: 0;
  bottom: 0;
}
/* En la cabecera, a la derecha de la barra. Crece menos por escalón: así, ni en la azul se corta con el borde de arriba (la cabecera
   mide 64 px). */
.fuego-cabecera {
  --fuego-llama: 28px;
}
.fuego-cabecera .fuego-hueco {
  left: calc(100% + 4px);
  right: auto;
  top: 50%;
  bottom: auto;
}
.fuego-cabecera .fuego-llama {
  --fuego-esc: calc(0.88 + 0.012 * var(--fuego-escalon));
  --fuego-estira: calc(1 + 0.006 * var(--fuego-escalon));
  --fuego-vuelo: 30px;
  bottom: -19px;
}
.fuego-crece {
  position: absolute;
  inset: 0;
  transform-origin: 50% 97%;
  transform: scale(0);
  opacity: 0;
  transition:
    transform 0.55s cubic-bezier(0.3, 1.7, 0.5, 1),
    opacity 0.2s;
}
.fuego-llama[data-encendida] .fuego-crece {
  transform: scale(var(--fuego-esc), calc(var(--fuego-esc) * var(--fuego-estira)));
  opacity: 1;
}
.fuego-llama[data-encendida][data-prende] .fuego-crece {
  animation:
    fuego-prende 0.55s cubic-bezier(0.3, 1.7, 0.5, 1),
    fuego-asoma 0.2s;
}
.fuego-pz {
  position: absolute;
  inset: 0;
  display: block;
  width: 100%;
  height: 100%;
  overflow: visible;
}
.fuego-s-l1 {
  stop-color: var(--fuego-l1);
}
.fuego-s-l2 {
  stop-color: var(--fuego-l2);
}
.fuego-s-m1 {
  stop-color: var(--fuego-m1);
}
.fuego-s-m2 {
  stop-color: var(--fuego-m2);
}
.fuego-s-n1 {
  stop-color: var(--fuego-n1);
}
.fuego-s-n2 {
  stop-color: var(--fuego-n2);
}
.fuego-tinta-corona {
  fill: #59c8ff;
}
.fuego-aura {
  position: absolute;
  left: -60%;
  right: -60%;
  top: -22%;
  bottom: -24%;
  background: radial-gradient(closest-side, rgba(var(--fuego-halo), 0.5), rgba(var(--fuego-halo), 0.17) 55%, rgba(var(--fuego-halo), 0));
}
.fuego-cabecera .fuego-aura {
  left: -35%;
  right: -35%;
}
.fuego-fija,
.fuego-mece {
  transform-origin: var(--fuego-o, 50% 95%);
}
.fuego-sube {
  transform-origin: 50% 88%;
  opacity: 0;
}
.fuego-brasa {
  position: absolute;
  left: var(--fuego-bx);
  bottom: 34%;
  width: var(--fuego-t, 4px);
  height: var(--fuego-t, 4px);
  border-radius: 50%;
  background: var(--fuego-m2);
  opacity: 0;
}
.fuego-cabecera .fuego-brasa {
  width: 2px;
  height: 2px;
}
.fuego-corona,
.fuego-destello {
  opacity: 0;
}
.fuego-destello {
  transform-origin: var(--fuego-o);
  fill: #4db4ff;
}
.fuego-ascua {
  position: absolute;
  left: 50%;
  bottom: 30%;
  border-radius: 50%;
}
:is(.fuego-llama[data-encendida], .fuego-viva) .fuego-aura {
  animation: fuego-respira calc(2.7s * var(--fuego-vel)) ease-in-out infinite;
}
:is(.fuego-llama[data-encendida], .fuego-viva) .fuego-mece {
  animation: fuego-vaiven calc(var(--fuego-a) * var(--fuego-vel)) ease-in-out var(--fuego-d, 0s) infinite;
}
:is(.fuego-llama[data-encendida], .fuego-viva) .fuego-fija {
  animation: fuego-estira calc(var(--fuego-b) * var(--fuego-vel)) ease-in-out var(--fuego-d, 0s) infinite;
}
:is(.fuego-llama[data-encendida], .fuego-viva) .fuego-sube {
  animation: fuego-sube calc(var(--fuego-a) * var(--fuego-vel)) cubic-bezier(0.35, 0.1, 0.6, 0.9) var(--fuego-d, 0s) infinite;
}
:is(.fuego-llama[data-encendida], .fuego-viva) .fuego-brasa {
  animation: fuego-brasa calc(var(--fuego-a) * var(--fuego-vel)) ease-out var(--fuego-d, 0s) infinite;
}
/* cada nivel suma piezas; la corona y los destellos, solo la azul */
.fuego-llama[data-nivel='2'] :is(.fuego-n3, .fuego-n4),
.fuego-llama[data-nivel='3'] .fuego-n4,
.fuego-llama:not([data-nivel='6']) :is(.fuego-corona, .fuego-destello) {
  display: none;
}
.fuego-llama[data-nivel='6'] .fuego-corona {
  opacity: 0.36;
}
.fuego-llama[data-nivel='6'] .fuego-destello {
  animation: fuego-destella var(--fuego-a) ease-in-out var(--fuego-d) infinite;
}
/* ── La llama pequeña ── */
.fuego-viva {
  --fuego-vel: 1.05;
  --fuego-vuelo: 24px;
  --fuego-l1: #ff9a1c;
  --fuego-l2: #ee5a08;
  position: relative;
  display: inline-block;
  flex: none;
  width: 26px;
  height: 34px;
}
.fuego-viva[data-apagada] {
  --fuego-l1: #c6ccd6;
  --fuego-l2: #b7bfcb;
  --fuego-m1: #e4e8ee;
  --fuego-m2: #dce1e8;
  --fuego-n1: #f1f3f6;
  --fuego-n2: #edf0f4;
}
.fuego-viva[data-apagada] * {
  animation: none !important;
}
.fuego-mini {
  display: inline-block;
  flex: none;
  width: 17px;
  height: 22px;
}
.fuego-mini-fuera {
  fill: #f26a0c;
}
.fuego-mini-dentro {
  fill: #ffd24a;
}
.fuego-mini[data-nivel='3'] .fuego-mini-fuera {
  fill: #de2a08;
}
.fuego-mini[data-nivel='3'] .fuego-mini-dentro {
  fill: #ffb62e;
}
.fuego-mini[data-nivel='4'] .fuego-mini-fuera {
  fill: #c41250;
}
.fuego-mini[data-nivel='4'] .fuego-mini-dentro {
  fill: #ff9470;
}
.fuego-mini[data-nivel='5'] .fuego-mini-fuera {
  fill: #7a22d0;
}
.fuego-mini[data-nivel='5'] .fuego-mini-dentro {
  fill: #ee9bff;
}
.fuego-mini[data-nivel='6'] .fuego-mini-fuera {
  fill: #1650e0;
}
.fuego-mini[data-nivel='6'] .fuego-mini-dentro {
  fill: #7fe3ff;
}
.fuego-mini[data-apagada] .fuego-mini-fuera {
  fill: #bfc6d1;
}
.fuego-mini[data-apagada] .fuego-mini-dentro {
  fill: #e4e8ee;
}

/* ── Movimientos ── */
@keyframes fuego-rizo {
  from {
    transform: skewX(-24deg) translateX(0);
  }
  to {
    transform: skewX(-24deg) translateX(40px);
  }
}
@keyframes fuego-ola {
  0% {
    transform: translateX(-96%);
    opacity: 0;
  }
  14%,
  92% {
    opacity: var(--fuego-ola);
  }
  100% {
    transform: translateX(3%);
    opacity: 0;
  }
}
@keyframes fuego-bulto {
  0% {
    transform: translateX(-96%);
    opacity: 0;
  }
  14% {
    opacity: 0;
  }
  30%,
  94% {
    opacity: var(--fuego-bulto);
  }
  100% {
    transform: translateX(3%);
    opacity: 0;
  }
}
@keyframes fuego-recibe {
  0%,
  100% {
    scale: var(--fuego-golpe);
  }
  34%,
  88% {
    scale: 1;
  }
}
@keyframes fuego-cabeza {
  0%,
  100% {
    transform: scaleX(1);
    opacity: var(--fuego-fuerza);
  }
  40%,
  88% {
    transform: scaleX(0.6);
    opacity: calc(0.4 * var(--fuego-fuerza));
  }
}
@keyframes fuego-anhelo {
  0%,
  100% {
    transform: translateX(0) scaleX(0.2);
    opacity: var(--fuego-fuerza);
  }
  16% {
    transform: translateX(0) scaleX(1);
    opacity: calc(0.9 * var(--fuego-fuerza));
  }
  42% {
    transform: translateX(12px) scaleX(0.9);
    opacity: 0;
  }
  97% {
    transform: translateX(0) scaleX(0.1);
    opacity: 0;
  }
}
@keyframes fuego-latido {
  0%,
  100% {
    transform: translateX(3px) scale(1.15);
    opacity: var(--fuego-fuerza);
  }
  38% {
    transform: translateX(0) scale(0.8);
    opacity: calc(0.35 * var(--fuego-fuerza));
  }
  88% {
    transform: translateX(-2px) scale(0.66);
    opacity: calc(0.25 * var(--fuego-fuerza));
  }
}
@keyframes fuego-titila {
  0%,
  100% {
    transform: scale(1) rotate(0);
  }
  30% {
    transform: scale(0.72) rotate(12deg);
  }
  55% {
    transform: scale(1.15) rotate(-6deg);
  }
  75% {
    transform: scale(0.85) rotate(4deg);
  }
}
@keyframes fuego-salta {
  0% {
    opacity: 0;
    transform: translate(0, 0) scale(1);
  }
  15% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: translate(var(--fuego-x), var(--fuego-y)) scale(0.3);
  }
}
@keyframes fuego-prende {
  from {
    transform: scale(0);
  }
}
@keyframes fuego-asoma {
  from {
    opacity: 0;
  }
}
@keyframes fuego-vaiven {
  0%,
  100% {
    transform: skewX(0) translateX(0);
  }
  17% {
    transform: skewX(calc(var(--fuego-k) * -1deg)) translateX(2%);
  }
  33% {
    transform: skewX(calc(var(--fuego-k) * -0.25deg)) translateX(0);
  }
  49% {
    transform: skewX(calc(var(--fuego-k) * 0.85deg)) translateX(-2%);
  }
  64% {
    transform: skewX(calc(var(--fuego-k) * 0.1deg)) translateX(0);
  }
  81% {
    transform: skewX(calc(var(--fuego-k) * 1.15deg)) translateX(-3%);
  }
}
@keyframes fuego-estira {
  0%,
  100% {
    transform: scale(1, 1);
  }
  19% {
    transform: scale(0.94, calc(1 + var(--fuego-e)));
  }
  37% {
    transform: scale(1.05, calc(1 - var(--fuego-e) * 0.75));
  }
  58% {
    transform: scale(0.9, calc(1 + var(--fuego-e) * 1.35));
  }
  77% {
    transform: scale(1.04, calc(1 - var(--fuego-e) * 0.5));
  }
}
@keyframes fuego-sube {
  0% {
    opacity: 0;
    transform: translate(var(--fuego-x), 3%) skewX(0) scale(0.7, 0.5);
  }
  18% {
    opacity: 1;
  }
  45% {
    transform: translate(calc(var(--fuego-x) * 0.6), -12%) skewX(var(--fuego-g)) scale(0.62, 1.02);
  }
  70% {
    opacity: 0.95;
  }
  100% {
    opacity: 0;
    transform: translate(calc(var(--fuego-x) * -0.25), -66%) skewX(calc(var(--fuego-g) * -1)) scale(0.12, 0.62);
  }
}
@keyframes fuego-brasa {
  0% {
    opacity: 0;
    transform: translate(0, 0) scale(1);
  }
  10% {
    opacity: 1;
  }
  45% {
    transform: translate(calc(var(--fuego-x) * -0.5), calc(var(--fuego-vuelo) * -0.4)) scale(1);
  }
  75% {
    opacity: 0.9;
  }
  100% {
    opacity: 0;
    transform: translate(var(--fuego-x), calc(var(--fuego-vuelo) * -1)) scale(0.35);
  }
}
@keyframes fuego-respira {
  0%,
  100% {
    transform: scale(0.92);
    opacity: 0.72;
  }
  38% {
    transform: scale(1.1);
    opacity: 1;
  }
  62% {
    transform: scale(1);
    opacity: 0.82;
  }
  80% {
    transform: scale(1.06);
    opacity: 0.95;
  }
}
@keyframes fuego-destella {
  0%,
  100% {
    opacity: 0;
    transform: scale(0.4);
  }
  50% {
    opacity: 1;
    transform: scale(1);
  }
}

/* Con la pestaña oculta, en pausa. Con «reducir movimiento», todo quieto y la llama en su postura base. */
.fuego[data-oculta],
.fuego[data-oculta] *,
.fuego[data-oculta] *::after {
  animation-play-state: paused !important;
}
@media (prefers-reduced-motion: reduce) {
  .fuego,
  .fuego *,
  .fuego *::after {
    animation: none !important;
    transition: none !important;
  }
}
```

- [ ] **Step 5: verlas pasar**

La misma orden del Step 3. Se espera: PASS, 11 pruebas.

- [ ] **Step 6: commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && git add src/modules/taller/progreso/fuego/movimiento.ts src/modules/taller/progreso/fuego/movimiento.test.ts src/modules/taller/progreso/fuego/fuego.css src/modules/taller/progreso/fuego/fuego.css.test.ts && git commit -m "feat(progreso): movimiento y estilos del fuego" -- src/modules/taller/progreso/fuego/movimiento.ts src/modules/taller/progreso/fuego/movimiento.test.ts src/modules/taller/progreso/fuego/fuego.css src/modules/taller/progreso/fuego/fuego.css.test.ts
```

- [ ] **Step 7: pruebas de `MiniLlama` y `Llama` (fallan)**

`src/modules/taller/progreso/fuego/MiniLlama.test.tsx`:

```tsx
import { render } from '@testing-library/react'
import { describe, expect, it } from 'vitest'
import { MiniLlama } from './MiniLlama'

describe('MiniLlama', () => {
  it('quieta: el dibujo de dos trazos con su nivel, naranja si no se dice otro', () => {
    const { container, rerender } = render(<MiniLlama className="mt-1" />)
    const dibujo = () => container.querySelector('svg.fuego-mini')!
    expect(dibujo()).toHaveAttribute('data-nivel', '2')
    expect(dibujo()).toHaveClass('mt-1')
    expect(dibujo()).toHaveAttribute('aria-hidden', 'true')
    expect(dibujo().querySelectorAll('path')).toHaveLength(2)
    rerender(<MiniLlama nivel={6} />)
    expect(dibujo()).toHaveAttribute('data-nivel', '6')
    expect(dibujo()).not.toHaveAttribute('data-apagada')
    rerender(<MiniLlama nivel={6} apagada />)
    expect(dibujo()).toHaveAttribute('data-apagada')
  })

  it('viva: el fuego por piezas, con sus degradados propios aunque haya varias', () => {
    const { container } = render(<><MiniLlama viva /><MiniLlama viva apagada /></>)
    const [viva, apagada] = Array.from(container.querySelectorAll('.fuego-viva'))
    expect(viva).toHaveAttribute('aria-hidden', 'true')
    expect(viva).not.toHaveAttribute('data-apagada')
    expect(apagada).toHaveAttribute('data-apagada')
    expect(viva.querySelectorAll('.fuego-fija')).toHaveLength(3)
    expect(viva.querySelectorAll('.fuego-sube')).toHaveLength(2)
    const ids = Array.from(container.querySelectorAll('linearGradient')).map((g) => g.id)
    expect(ids).toHaveLength(6)
    expect(new Set(ids).size).toBe(6)
    const tintas = Array.from(viva.querySelectorAll('path')).map((p) => p.getAttribute('fill')!.slice(5, -1))
    expect(tintas.every((t) => ids.slice(0, 3).includes(t))).toBe(true)
  })
})
```

`src/modules/taller/progreso/fuego/Llama.test.tsx`:

```tsx
import { act, render } from '@testing-library/react'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { Llama } from './Llama'

const avanzar = (ms: number) => act(() => { vi.advanceTimersByTime(ms) })

beforeEach(() => { vi.useFakeTimers() })
afterEach(() => { vi.useRealTimers() })

describe('Llama', () => {
  it('sin llegar al 100 % no pinta nada', () => {
    const { container } = render(<Llama escalon={-1} />)
    expect(container).toBeEmptyDOMElement()
  })

  it('encendida: decorativa, con su nivel, su escalón y todas sus piezas', () => {
    const { container } = render(<Llama escalon={4} className="right-2" />)
    const llama = container.querySelector<HTMLElement>('.fuego-llama')!
    expect(llama).toHaveAttribute('aria-hidden', 'true')
    expect(llama).toHaveAttribute('data-nivel', '4')
    expect(llama).toHaveAttribute('data-encendida')
    expect(llama).not.toHaveAttribute('data-prende') // ya estaba encendida al montarse
    expect(llama).toHaveClass('right-2')
    expect(llama.style.getPropertyValue('--fuego-escalon')).toBe('4')
    expect(llama.querySelectorAll('.fuego-fija')).toHaveLength(8)
    expect(llama.querySelectorAll('.fuego-sube')).toHaveLength(6)
    expect(llama.querySelectorAll('.fuego-destello')).toHaveLength(3)
  })

  it('prende al llegar al 100 %, y al perderlo se apaga y se quita', () => {
    const { container, rerender } = render(<Llama escalon={-1} />)
    rerender(<Llama escalon={0} />)
    avanzar(260)
    expect(container.querySelector('.fuego-llama')).toHaveAttribute('data-prende')
    rerender(<Llama escalon={-2} />)
    expect(container.querySelector('.fuego-llama')).not.toHaveAttribute('data-encendida')
    avanzar(550)
    expect(container).toBeEmptyDOMElement()
  })

  it('al desmontarse no deja relojes en marcha', () => {
    const { rerender, unmount } = render(<Llama escalon={-1} />)
    rerender(<Llama escalon={6} />)
    expect(vi.getTimerCount()).toBeGreaterThan(0)
    unmount()
    expect(vi.getTimerCount()).toBe(0)
  })
})
```

- [ ] **Step 8: verlas fallar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/progreso/fuego/MiniLlama.test.tsx src/modules/taller/progreso/fuego/Llama.test.tsx
```

Se espera: FAIL; no existen `./MiniLlama` ni `./Llama`.

- [ ] **Step 9: los dibujos, `MiniLlama` y `Llama`**

`src/modules/taller/progreso/fuego/piezas.tsx`:

```tsx
import { memo, useId, type CSSProperties } from 'react'

type Vars = CSSProperties & Record<`--${string}`, string>
type Tinta = 'o' | 'm' | 'n' | 'corona'

/** Siluetas de las piezas, en un lienzo de 100×130 con la base abajo. */
const SILUETAS = {
  cuerpo: 'M50 34C62 50 91 62 92 90C93 113 74 126 50 126C26 126 7 113 8 90C9 66 38 54 50 34Z',
  centro: 'M53 1C54 24 78 38 80 66C82 88 68 100 50 100C31 100 22 86 25 64C28 43 50 30 53 1Z',
  izq: 'M16 42C17 60 34 70 38 90C40 108 10 112 8 90C7 74 15 60 16 42Z',
  der: 'M87 50C86 66 72 74 66 91C63 108 92 110 92 90C93 77 88 65 87 50Z',
  lengua: 'M52 26C56 50 74 64 74 88C74 108 63 118 50 118C37 118 26 108 27 90C28 68 46 54 52 26Z',
  medio: 'M50 56C58 69 79 77 80 97C81 113 66 122 50 122C34 122 20 113 21 97C22 79 43 70 50 56Z',
  medioAlta: 'M55 32C54 50 70 61 71 80C71 94 61 101 50 101C38 101 31 92 33 78C36 60 54 52 55 32Z',
  nucleo: 'M51 68C54 81 67 87 68 101C69 113 61 120 50 120C39 120 32 113 33 101C34 88 49 82 51 68Z',
  corona: 'M52-15C55 14 86 26 90 56C95 53 98 48 99 42C105 60 108 76 105 94C101 118 78 129 50 129C22 129-1 118-5 94C-8 76 3 62 5 40C8 50 12 57 17 60C20 34 48 18 52-15Z',
}
type Forma = keyof typeof SILUETAS

function Degradado({ id, y1, y2, desde, hasta }: { id: string; y1: number; y2: number; desde: string; hasta: string }) {
  return (
    <linearGradient id={id} gradientUnits="userSpaceOnUse" x1="50" x2="50" y1={y1} y2={y2}>
      <stop offset=".12" className={desde} />
      <stop offset=".92" className={hasta} />
    </linearGradient>
  )
}

function Degradados({ id }: { id: string }) {
  return (
    <svg className="fuego-pz">
      <defs>
        <Degradado id={`${id}o`} y1={126} y2={6} desde="fuego-s-l1" hasta="fuego-s-l2" />
        <Degradado id={`${id}m`} y1={122} y2={40} desde="fuego-s-m1" hasta="fuego-s-m2" />
        <Degradado id={`${id}n`} y1={120} y2={70} desde="fuego-s-n1" hasta="fuego-s-n2" />
      </defs>
    </svg>
  )
}

function Pieza({ id, forma, tinta, clase = '', style }: { id: string; forma: Forma; tinta: Tinta; clase?: string; style?: Vars }) {
  return (
    <svg className={`fuego-pz ${clase}`} viewBox="0 0 100 130" style={style}>
      <path d={SILUETAS[forma]} {...(tinta === 'corona' ? { className: 'fuego-tinta-corona' } : { fill: `url(#${id}${tinta})` })} />
    </svg>
  )
}

/** Lengua fija que se cimbrea. El estirón va en el <span> y el vaivén en su <svg>: juntos en un mismo elemento, el navegador los
 *  pasa al hilo principal y gasta cien veces más. */
function Fija({ id, forma, tinta, a, b, vaiven, estiron, d = 0, origen = '50% 95%', clase = '' }: {
  id: string; forma: Forma; tinta: Tinta; a: number; b: number; vaiven: number; estiron: number; d?: number; origen?: string; clase?: string
}) {
  const style: Vars = { '--fuego-a': `${a}s`, '--fuego-b': `${b}s`, '--fuego-k': `${vaiven}`, '--fuego-e': `${estiron}`, '--fuego-d': `${d}s`, '--fuego-o': origen }
  return (
    <span className={`fuego-pz fuego-fija ${clase}`} style={style}>
      <Pieza id={id} forma={forma} tinta={tinta} clase="fuego-mece" />
    </span>
  )
}

/** Lengua que nace en la base, sube, se afila y se deshace. */
function Sube({ id, tinta, a, x, giro, d, clase = '' }: { id: string; tinta: Tinta; a: number; x: number; giro: number; d: number; clase?: string }) {
  return <Pieza id={id} forma="lengua" tinta={tinta} clase={`fuego-sube ${clase}`} style={{ '--fuego-a': `${a}s`, '--fuego-x': `${x}%`, '--fuego-g': `${giro}deg`, '--fuego-d': `${d}s` }} />
}

function Brasa({ x, t, a, dx, d, clase = '' }: { x: number; t: number; a: number; dx: number; d: number; clase?: string }) {
  const style: Vars = { '--fuego-bx': `${x}%`, '--fuego-t': `${t}px`, '--fuego-a': `${a}s`, '--fuego-x': `${dx}px`, '--fuego-d': `${d}s` }
  return <i className={`fuego-brasa ${clase}`} style={style} />
}

function Destello({ x, y, q, a, d }: { x: number; y: number; q: number; a: number; d: number }) {
  const r = q * 0.14
  return (
    <svg className="fuego-pz fuego-destello" viewBox="0 0 100 130" style={{ '--fuego-a': `${a}s`, '--fuego-d': `${d}s`, '--fuego-o': `${x}% ${y / 1.3}%` } as Vars}>
      <path d={`M${x} ${y - q}Q${x + r} ${y - r} ${x + q} ${y}Q${x + r} ${y + r} ${x} ${y + q}Q${x - r} ${y + r} ${x - q} ${y}Q${x - r} ${y - r} ${x} ${y - q}Z`} />
    </svg>
  )
}

/** Id propio para los degradados: con varias llamas en la página, cada una usa los suyos. */
const useIdFuego = () => `fuego-${useId().replace(/[^\w-]/g, '')}`

/** Las piezas de la llama. Cada una es su propia capa, para que el navegador las mueva sin repintar; las duraciones son todas
 *  distintas a propósito, y así el conjunto no se repite a la vista. `fuego-n3` y `fuego-n4` salen desde ese nivel. */
export const PiezasLlama = memo(function PiezasLlama() {
  const id = useIdFuego()
  return (
    <>
      <span className="fuego-aura" />
      <Degradados id={id} />
      <Fija id={id} forma="corona" tinta="corona" a={2.1} b={1.47} vaiven={8} estiron={0.1} d={-0.6} origen="50% 97%" clase="fuego-corona" />
      <Destello x={-4} y={34} q={7} a={2.3} d={0} />
      <Destello x={104} y={24} q={9} a={2.9} d={-0.7} />
      <Destello x={97} y={-8} q={6} a={2.6} d={-1.6} />
      <Sube id={id} tinta="o" a={1.31} x={-15} giro={-14} d={0} />
      <Sube id={id} tinta="o" a={1.63} x={14} giro={15} d={-0.55} />
      <Sube id={id} tinta="o" a={1.13} x={3} giro={-10} d={-0.8} clase="fuego-n3" />
      <Sube id={id} tinta="o" a={1.47} x={-6} giro={13} d={-1.15} clase="fuego-n4" />
      <Fija id={id} forma="izq" tinta="o" a={1.57} b={0.93} vaiven={15} estiron={0.24} d={-0.3} origen="22% 78%" />
      <Fija id={id} forma="der" tinta="o" a={1.39} b={1.07} vaiven={14} estiron={0.26} d={-0.7} origen="78% 78%" />
      <Fija id={id} forma="cuerpo" tinta="o" a={2.3} b={1.29} vaiven={4} estiron={0.06} />
      <Fija id={id} forma="centro" tinta="o" a={1.87} b={1.17} vaiven={13} estiron={0.16} d={-0.4} origen="50% 77%" />
      <Sube id={id} tinta="m" a={1.09} x={8} giro={12} d={-0.2} />
      <Sube id={id} tinta="m" a={1.37} x={-9} giro={-12} d={-0.9} clase="fuego-n4" />
      <Fija id={id} forma="medioAlta" tinta="m" a={1.43} b={0.91} vaiven={12} estiron={0.2} d={-0.6} origen="50% 78%" />
      <Fija id={id} forma="medio" tinta="m" a={1.77} b={1.21} vaiven={5} estiron={0.08} />
      <Fija id={id} forma="nucleo" tinta="n" a={1.23} b={0.83} vaiven={8} estiron={0.15} />
      <Brasa x={30} t={4} a={1.9} dx={-13} d={0} />
      <Brasa x={64} t={3} a={1.53} dx={12} d={-0.7} />
      <Brasa x={48} t={3.5} a={2.17} dx={8} d={-1.4} clase="fuego-n3" />
    </>
  )
})

/** El mismo fuego en pequeño, para la racha. */
export const PiezasMini = memo(function PiezasMini() {
  const id = useIdFuego()
  return (
    <>
      <Degradados id={id} />
      <Sube id={id} tinta="o" a={1.27} x={-9} giro={-10} d={-0.3} />
      <Sube id={id} tinta="o" a={1.61} x={10} giro={12} d={-1} />
      <Pieza id={id} forma="cuerpo" tinta="o" />
      <Fija id={id} forma="centro" tinta="o" a={1.73} b={1.09} vaiven={12} estiron={0.17} d={-0.5} origen="50% 76%" />
      <Fija id={id} forma="medioAlta" tinta="m" a={1.37} b={0.97} vaiven={11} estiron={0.18} d={-0.8} origen="50% 78%" />
      <Pieza id={id} forma="medio" tinta="m" />
      <Fija id={id} forma="nucleo" tinta="n" a={1.21} b={0.89} vaiven={7} estiron={0.14} />
      <Brasa x={56} t={2} a={1.7} dx={5} d={-0.6} />
    </>
  )
})
```

`src/modules/taller/progreso/fuego/MiniLlama.tsx`:

```tsx
import { cn } from '@/shared/lib/utils'
import type { Nivel } from '../tramos'
import { usePestanaOculta } from './movimiento'
import { PiezasMini } from './piezas'
import './fuego.css'

const FUERA = 'M52 3C54 25 76 38 80 62C83 59 85 56 86 52C89 64 94 74 92 90C90 113 73 126 50 126C27 126 9 113 8 90C7 74 16 63 18 46C20 54 24 60 28 62C31 42 50 30 52 3Z'
const DENTRO = 'M53 54C55 68 73 76 74 96C75 113 64 121 50 121C36 121 26 112 27 97C28 80 51 73 53 54Z'

/** Llama pequeña y decorativa. `viva`: la de la racha, que arde y es siempre naranja (gris y quieta si está `apagada`). Sin `viva`: el
 *  dibujo quieto de los días y de los cinco niveles. El tamaño lo cambia `className`. */
export function MiniLlama({ nivel = 2, apagada = false, viva = false, className }: { nivel?: Nivel; apagada?: boolean; viva?: boolean; className?: string }) {
  const oculta = usePestanaOculta()
  const apagado = apagada ? '' : undefined
  if (viva) {
    return (
      <span className={cn('fuego fuego-viva', className)} data-apagada={apagado} data-oculta={oculta ? '' : undefined} aria-hidden="true">
        <PiezasMini />
      </span>
    )
  }
  return (
    <svg className={cn('fuego-mini', className)} viewBox="4 0 92 128" data-nivel={nivel} data-apagada={apagado} aria-hidden="true">
      <path className="fuego-mini-fuera" d={FUERA} />
      <path className="fuego-mini-dentro" d={DENTRO} />
    </svg>
  )
}
```

`src/modules/taller/progreso/fuego/Llama.tsx`:

```tsx
import { useEffect, useLayoutEffect, useState, type CSSProperties } from 'react'
import { cn } from '@/shared/lib/utils'
import { nivelDe } from '../tramos'
import { MODOS, useRecorrido, usePestanaOculta } from './movimiento'
import { PiezasLlama } from './piezas'
import './fuego.css'

/** Lo que tarda en apagarse (la transición de `.fuego-crece`). */
const MS_APAGAR = 550

/** La llama en un escalón ya decidido. Al encenderse estando montada, prende; al apagarse, encoge y se desmonta. */
export function LlamaEscalon({ escalon, className }: { escalon: number; className?: string }) {
  const encendida = escalon >= 0
  const oculta = usePestanaOculta()
  const [estado, setEstado] = useState({ montada: encendida, prende: false })
  if (encendida && !estado.montada) setEstado({ montada: true, prende: true })
  useEffect(() => {
    if (encendida || !estado.montada) return
    const reloj = window.setTimeout(() => setEstado({ montada: false, prende: false }), MS_APAGAR)
    return () => window.clearTimeout(reloj)
  }, [encendida, estado.montada])
  if (!encendida && !estado.montada) return null
  return (
    <span
      className={cn('fuego fuego-llama', className)}
      data-nivel={nivelDe(escalon)}
      data-encendida={encendida ? '' : undefined}
      data-prende={estado.prende ? '' : undefined}
      data-oculta={oculta ? '' : undefined}
      style={{ '--fuego-escalon': `${Math.max(0, escalon)}` } as CSSProperties}
      aria-hidden="true"
    >
      <span className="fuego-crece">
        <PiezasLlama />
      </span>
    </span>
  )
}

/** La llama suelta, para el detalle. Va en `position: absolute`: el sitio lo pone quien la usa. Sin escalón (< 0) no pinta nada. */
export function Llama({ escalon, className }: { escalon: number; className?: string }) {
  const [paso, ir] = useRecorrido(() => escalon)
  useLayoutEffect(() => ir(escalon, MODOS.guardar.espera, false), [escalon, ir])
  return <LlamaEscalon escalon={paso.escalon} className={className} />
}
```

- [ ] **Step 10: verlas pasar**

La misma orden del Step 8. Se espera: PASS, 6 pruebas.

- [ ] **Step 11: commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && git add src/modules/taller/progreso/fuego/piezas.tsx src/modules/taller/progreso/fuego/MiniLlama.tsx src/modules/taller/progreso/fuego/MiniLlama.test.tsx src/modules/taller/progreso/fuego/Llama.tsx src/modules/taller/progreso/fuego/Llama.test.tsx && git commit -m "feat(progreso): la llama y su versión pequeña" -- src/modules/taller/progreso/fuego/piezas.tsx src/modules/taller/progreso/fuego/MiniLlama.tsx src/modules/taller/progreso/fuego/MiniLlama.test.tsx src/modules/taller/progreso/fuego/Llama.tsx src/modules/taller/progreso/fuego/Llama.test.tsx
```

- [ ] **Step 12: prueba de `BarraFuego` (falla)**

`src/modules/taller/progreso/fuego/BarraFuego.test.tsx`:

```tsx
import { StrictMode, type ComponentProps } from 'react'
import { act, render, screen } from '@testing-library/react'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { colorPunta } from '../tramos'
import { BarraFuego } from './BarraFuego'

type Props = ComponentProps<typeof BarraFuego>
const barra = (p: Partial<Props> = {}) => <BarraFuego pct={64} terminado={false} tamano="cabecera" etiqueta="64 % de tu objetivo de hoy." {...p} />
const marco = () => screen.getByRole('progressbar').parentElement!
const variable = (n: string) => marco().style.getPropertyValue(n)
const llama = () => marco().querySelector('.fuego-llama')
const avanzar = (ms: number) => act(() => { vi.advanceTimersByTime(ms) })
const reducir = () => vi.stubGlobal('matchMedia', (q: string) => ({ matches: q.includes('reduce'), media: q, addEventListener() {}, removeEventListener() {}, addListener() {}, removeListener() {}, onchange: null, dispatchEvent: () => false }))

// jsdom no tiene Element.animate: se apunta sobre qué se llama.
let animados: Element[] = []
let hechas: { onfinish: (() => void) | null }[] = []
const veces = (selector: string) => animados.filter((e) => e.matches(selector)).length

beforeEach(() => {
  vi.useFakeTimers()
  animados = []
  hechas = []
  Object.defineProperty(Element.prototype, 'animate', {
    configurable: true,
    value(this: Element) {
      const hecha = { onfinish: null }
      animados.push(this)
      hechas.push(hecha)
      return hecha
    },
  })
})
afterEach(() => {
  Reflect.deleteProperty(Element.prototype, 'animate')
  vi.useRealTimers()
  vi.unstubAllGlobals()
  vi.restoreAllMocks()
})

describe('BarraFuego', () => {
  it('es un progressbar con su texto, y no pasa de 100', () => {
    const { rerender } = render(barra({ className: 'ml-2' }))
    const p = screen.getByRole('progressbar', { name: 'Tu progreso de hoy' })
    expect(p).toHaveAttribute('aria-valuenow', '64')
    expect(p).toHaveAttribute('aria-valuemin', '0')
    expect(p).toHaveAttribute('aria-valuemax', '100')
    expect(p).toHaveAttribute('aria-valuetext', '64 % de tu objetivo de hoy.')
    expect(marco()).toHaveClass('fuego-cabecera', 'ml-2')
    rerender(barra({ pct: 118 }))
    expect(p).toHaveAttribute('aria-valuenow', '100')
  })

  it.each([false, true])('en la cabecera se llena desde cero y la chispa espera a que llegue (StrictMode: %s)', (estricto) => {
    render(estricto ? <StrictMode>{barra({ pct: 92 })}</StrictMode> : barra({ pct: 92 }))
    expect(variable('--fuego-p')).toBe('92')
    expect(variable('--fuego-dur')).toBe('1300ms')
    expect(marco()).toHaveAttribute('data-nivel', '0')
    avanzar(1050)
    expect(marco()).toHaveAttribute('data-nivel', '1')
    expect(marco().querySelectorAll('.fuego-chispa .fuego-brizna')).toHaveLength(6)
    expect(llama()).toBeNull()
    avanzar(400)
    const punta = marco().querySelector<HTMLElement>('.fuego-viaja')!
    expect(punta.style.getPropertyValue('--fuego-tip').replaceAll(' ', '')).toBe(colorPunta(92).replaceAll(' ', ''))
  })

  it('en el detalle aparece en su sitio, con la llama puesta', () => {
    render(barra({ pct: 125, tamano: 'detalle' }))
    expect(marco()).toHaveClass('fuego-detalle')
    expect(variable('--fuego-dur')).toBe('0ms')
    expect(marco()).toHaveAttribute('data-nivel', '4')
    expect(llama()).toHaveAttribute('data-nivel', '4')
    expect(llama()).not.toHaveAttribute('data-prende')
  })

  it('un salto grande recorre los niveles seguidos', () => {
    const { rerender } = render(barra({ pct: 92 }))
    avanzar(1500)
    rerender(barra({ pct: 118 }))
    const vistos: string[] = []
    avanzar(260)
    vistos.push(marco().dataset.escalon!)
    for (let i = 0; i < 3; i++) {
      avanzar(125)
      vistos.push(marco().dataset.escalon!)
    }
    expect(vistos).toEqual(['0', '1', '2', '3'])
    expect(marco()).toHaveAttribute('data-nivel', '3')
    expect(llama()).toHaveAttribute('data-nivel', '3')
  })

  it('al subir da el estirón y el golpe; con el destino en el 100 %, sin pasarse', () => {
    const { rerender } = render(barra({ pct: 64 }))
    avanzar(1500)
    expect(animados).toEqual([])
    rerender(barra({ pct: 73 }))
    expect(variable('--fuego-dur')).toBe('900ms')
    expect(variable('--fuego-curva')).toBe('cubic-bezier(.3,1.75,.45,1)')
    expect(veces('.fuego-pista')).toBe(1)
    expect(veces('.fuego-fogonazo')).toBe(1)
    rerender(barra({ pct: 104 }))
    expect(variable('--fuego-p')).toBe('100')
    expect(variable('--fuego-curva')).toBe('cubic-bezier(.3,.9,.3,1)')
  })

  it('si pierde el 100 %, baja sin golpe y la llama se apaga en el acto', () => {
    const { rerender } = render(barra({ pct: 104, tamano: 'detalle' }))
    rerender(barra({ pct: 62, tamano: 'detalle' }))
    expect(variable('--fuego-p')).toBe('62')
    expect(variable('--fuego-dur')).toBe('650ms')
    expect(marco()).toHaveAttribute('data-nivel', '0')
    expect(marco()).not.toHaveAttribute('data-encendida')
    expect(animados).toEqual([])
    avanzar(550)
    expect(llama()).toBeNull()
  })

  it('celebra solo si se le pide, aunque se lo quiten durante la espera, y recoge las ascuas', () => {
    const { rerender } = render(barra({ pct: 95 }))
    avanzar(1500)
    rerender(barra({ pct: 103, celebrar: true }))
    rerender(barra({ pct: 103, celebrar: false }))
    avanzar(260)
    expect(veces('.fuego-llama')).toBe(1)
    expect(veces('.fuego-brillo')).toBe(1)
    expect(marco().querySelectorAll('.fuego-ascua')).toHaveLength(9)
    hechas.forEach((h) => h.onfinish?.())
    expect(marco().querySelectorAll('.fuego-ascua')).toHaveLength(0)
    // el siguiente nivel, sin pedirlo, prende sin fiesta
    rerender(barra({ pct: 112 }))
    avanzar(1000)
    expect(marco()).toHaveAttribute('data-nivel', '3')
    expect(veces('.fuego-llama')).toBe(1)
  })

  it('con todo terminado se pone verde', () => {
    const { rerender } = render(barra({ pct: 82 }))
    expect(marco()).not.toHaveAttribute('data-terminado')
    rerender(barra({ pct: 82, terminado: true }))
    expect(marco()).toHaveAttribute('data-terminado')
  })

  it('con «reducir movimiento» va todo directo', () => {
    reducir()
    const { rerender } = render(barra({ pct: 92 }))
    expect(marco()).toHaveAttribute('data-nivel', '1')
    rerender(barra({ pct: 151, celebrar: true }))
    expect(marco()).toHaveAttribute('data-escalon', '10')
    expect(llama()).toHaveAttribute('data-nivel', '6')
    expect(animados).toEqual([])
  })

  it('con la pestaña oculta se para, y al volver sigue', () => {
    const oculta = vi.spyOn(document, 'hidden', 'get').mockReturnValue(false)
    render(barra())
    expect(marco()).not.toHaveAttribute('data-oculta')
    oculta.mockReturnValue(true)
    act(() => { document.dispatchEvent(new Event('visibilitychange')) })
    expect(marco()).toHaveAttribute('data-oculta')
    oculta.mockReturnValue(false)
    act(() => { document.dispatchEvent(new Event('visibilitychange')) })
    expect(marco()).not.toHaveAttribute('data-oculta')
  })

  it('al desmontarse no deja relojes en marcha', () => {
    const { rerender, unmount } = render(barra({ pct: 92 }))
    avanzar(1500)
    rerender(barra({ pct: 118, celebrar: true }))
    expect(vi.getTimerCount()).toBeGreaterThan(0)
    unmount()
    expect(vi.getTimerCount()).toBe(0)
  })
})
```

- [ ] **Step 13: verla fallar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/progreso/fuego/BarraFuego.test.tsx
```

Se espera: FAIL; no existe `./BarraFuego`.

- [ ] **Step 14: `BarraFuego`**

`src/modules/taller/progreso/fuego/BarraFuego.tsx`:

```tsx
import { useEffect, useEffectEvent, useLayoutEffect, useRef, type CSSProperties } from 'react'
import { cn } from '@/shared/lib/utils'
import { sinMovimiento } from '@/shared/ui/Deslizante'
import { colorPunta, escalonDe, nivelDe } from '../tramos'
import { LlamaEscalon } from './Llama'
import { acompasar, celebracion, contar, golpear, MODOS, usePestanaOculta, useRecorrido } from './movimiento'
import './fuego.css'

/** Hacia dónde salta cada brizna de la chispa (px) y cuándo (s). */
const BRIZNAS = [[14, -11, 0], [17, 2, 0.2], [9, 13, 0.42], [-7, -16, 0.6], [3, -18, 0.78], [-9, 13, 0.33]]

function Chispa() {
  return (
    <span className="fuego-chispa" aria-hidden="true">
      {BRIZNAS.map(([x, y, d]) => (
        <i key={d} className="fuego-brizna" style={{ '--fuego-x': `${x}px`, '--fuego-y': `${y}px`, '--fuego-d': `-${d}s` } as CSSProperties} />
      ))}
      <svg className="fuego-estrella" viewBox="-15 -15 30 30">
        <path className="fuego-estrella-fuera" d="M0-14C1.6-4 4-1.6 13 0C4 1.6 1.6 4 0 14C-1.6 4-4 1.6-13 0C-4-1.6-1.6-4 0-14Z" />
        <path className="fuego-estrella-dentro" d="M0-8C1-2.4 2.4-1 7.5 0C2.4 1 1 2.4 0 8C-1 2.4-2.4 1-7.5 0C-2.4-1-1-2.4 0-8Z" />
      </svg>
    </span>
  )
}

function ponerBarra(raiz: HTMLElement, p: number, ms: number, curva: string) {
  raiz.style.setProperty('--fuego-dur', `${ms}ms`)
  raiz.style.setProperty('--fuego-curva', curva)
  raiz.style.setProperty('--fuego-p', `${p}`)
}

/** La barra del día: una mecha que tira hacia delante, echa chispas desde el 90 % y prende al 100 %. `pct` va ya redondeado, y lo lleno
 *  marca siempre ese porcentaje: lo que asoma por delante es solo luz. En la cabecera se llena desde cero al entrar y la llama
 *  va a la derecha; en el detalle aparece en su sitio, con la llama encima. `celebrar` se mira al cambiar `pct`: quien lo usa puede quitarlo después sin cortar la celebración. */
export function BarraFuego({ pct, terminado, tamano, celebrar = false, etiqueta, className }: {
  pct: number; terminado: boolean; tamano: 'cabecera' | 'detalle'; celebrar?: boolean; etiqueta: string; className?: string
}) {
  const raiz = useRef<HTMLSpanElement>(null)
  const anterior = useRef<number | null>(null) // el último `pct`; null al entrar
  const contado = useRef(0) // por dónde va la punta
  const seLlena = tamano === 'cabecera'
  const [paso, ir] = useRecorrido(() => (seLlena && !sinMovimiento() ? -2 : escalonDe(pct)))
  const oculta = usePestanaOculta()
  const celebraAhora = useEffectEvent(() => celebrar)
  const nivel = nivelDe(paso.escalon)

  useLayoutEffect(() => {
    const el = raiz.current
    if (!el) return
    const de = anterior.current
    const entra = de === null && seLlena && !sinMovimiento()
    const sube = de !== null && pct > de
    const modo = entra ? MODOS.entrar : sube ? MODOS.guardar : MODOS.normal
    const lleno = Math.min(100, pct)
    if (entra) {
      ponerBarra(el, 0, 0, 'linear')
      void el.offsetWidth // fija el cero antes de moverla
    }
    // Con el destino en el 100 % no hay estirón: ahí ya no queda sitio para pasarse.
    ponerBarra(el, lleno, de === null && !entra ? 0 : modo.ms, sube && lleno === 100 ? MODOS.normal.curva : modo.curva)
    anterior.current = pct
    ir(escalonDe(pct), modo.espera, celebraAhora())
    if (sube) golpear(el)
    // La punta se calienta por el camino.
    const puntas = el.querySelectorAll<HTMLElement>('.fuego-viaja, .fuego-bulto')
    return contar(entra ? 0 : de === null ? pct : contado.current, pct, modo.ms, (n) => {
      contado.current = n
      const color = colorPunta(Math.min(100, n))
      puntas.forEach((p) => p.style.setProperty('--fuego-tip', color))
    })
  }, [pct, seLlena, ir])
  useLayoutEffect(() => () => { anterior.current = null }, [])

  useEffect(() => {
    if (raiz.current && !oculta) return acompasar(raiz.current)
  }, [nivel, oculta])
  useEffect(() => {
    if (raiz.current && paso.fiesta) celebracion(raiz.current, paso.fiesta === 'grande')
  }, [paso])

  return (
    <span
      ref={raiz}
      className={cn('fuego fuego-marco', `fuego-${tamano}`, className)}
      data-nivel={nivel}
      data-escalon={paso.escalon}
      data-encendida={nivel >= 2 ? '' : undefined}
      data-terminado={terminado ? '' : undefined}
      data-oculta={oculta ? '' : undefined}
    >
      <span
        className="fuego-barra"
        role="progressbar"
        aria-label="Tu progreso de hoy"
        aria-valuemin={0}
        aria-valuemax={100}
        aria-valuenow={Math.min(100, pct)}
        aria-valuetext={etiqueta}
      >
        <span className="fuego-bulto" />
        <span className="fuego-pista">
          <span className="fuego-lleno">
            <span className="fuego-color" />
            <span className="fuego-nivelc" />
            <span className="fuego-flujo">
              <span className="fuego-rizo" />
              <span className="fuego-ola" />
            </span>
          </span>
          <span className="fuego-viaja">
            <span className="fuego-anhelo" />
            <span className="fuego-cabeza" />
          </span>
          <span className="fuego-brillo" />
        </span>
        <span className="fuego-riel">
          <span className="fuego-viaja">
            <span className="fuego-latido" />
            <span className="fuego-fogonazo" />
            <Chispa />
          </span>
        </span>
      </span>
      <span className="fuego-hueco">
        <LlamaEscalon escalon={paso.escalon} />
      </span>
    </span>
  )
}
```

- [ ] **Step 15: verla pasar, con el resto de la carpeta**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/progreso/fuego
```

Se espera: PASS, 5 ficheros y 29 pruebas, sin avisos de `act` ni de React.

- [ ] **Step 16: lint y tipos**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx eslint src/modules/taller/progreso/fuego && bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx tsc -b 2>&1 | grep "progreso/fuego"
```

Se espera: ESLint sin salida y ninguna línea de `progreso/fuego` en los tipos (`grep` acaba en 1 y está bien). Los errores de otras carpetas son de tareas
en marcha: no se tocan.

- [ ] **Step 17: commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && git add src/modules/taller/progreso/fuego/BarraFuego.tsx src/modules/taller/progreso/fuego/BarraFuego.test.tsx && git commit -m "feat(progreso): la barra del día con su pulso, la chispa y la llama" -- src/modules/taller/progreso/fuego/BarraFuego.tsx src/modules/taller/progreso/fuego/BarraFuego.test.tsx
```

### Task W3: El progreso en la cabecera, su detalle y la integración

Empieza cuando W1 y W2 estén en la rama: usa `mensajes`, `recuerdo`, `tramos`, `api`, `BarraFuego` y `MiniLlama`.

**Files** (rutas desde **W**):
- Create: `src/modules/taller/progreso/ProgresoCabecera.tsx` (el botón de la cabecera, el panel o la hoja, y la celebración)
- Create: `src/modules/taller/progreso/DetalleProgreso.tsx` (lo de dentro del panel o la hoja)
- Create: `src/modules/taller/progreso/Porcentaje.tsx` (el número que cuenta con la barra)
- Create: `src/modules/taller/progreso/progreso.css`
- Modify: `src/app/shell/TopBar.tsx:1-32`
- Modify: `src/test/server.ts:44` (respuesta por defecto de `/api/mi-progreso`, para todas las pruebas que montan el marco)
- Test: `src/modules/taller/progreso/ProgresoCabecera.test.tsx`, `DetalleProgreso.test.tsx`, `Porcentaje.test.tsx`; `src/app/shell/TopBar.test.tsx` (se añade un `describe`)

Mis pendientes no se toca.

**Interfaces**
- Consumes:
  ```ts
  useMiProgreso(): { progreso: MiProgreso | null }
  mensajeDe(p, { vuelta }): Mensaje            // 'normal' | 'terminado' | 'record'
  dias(n): string; etiquetaDe(p): string
  leerCelebrado(idUsu, fecha): Nivel; apuntarCelebrado(idUsu, fecha, nivel): void
  escalonDe(pct); nivelDe(escalon); CORTES_NIVEL
  BarraFuego({ pct, terminado, tamano: 'cabecera' | 'detalle', celebrar?, etiqueta, className? })
  MiniLlama({ nivel?, apagada?, viva?, className? })
  contar(de, a, ms, poner): () => void; MODOS.{entrar,guardar,normal}.ms       // ./fuego/movimiento (W2)
  avisar({ texto, tipo: 'ok' }), onAviso(oyente)       // @/shared/ui/avisos
  ```
- Produces: `ProgresoCabecera(): JSX.Element | null`, sin propiedades. Lo monta `TopBar`.

**Lo que hay que saber**
- **Sitio:** en `TopBar`, entre `<IndicadorNsys />` y `<Campana />`: queda a la izquierda de la campana y del usuario.
- **El botón va debajo del dibujo.** Un `progressbar` dentro de un `<button>` no lo ven los lectores de pantalla. Por eso el botón
  ocupa todo el fondo y el dibujo va encima con `pointer-events: none`.
- **La celebración** se decide al llegar un dato con otro porcentaje, no en cada pintado. Se apunta el nivel más alto. «Todo terminado» se
  apunta como nivel 1, que nadie más usa: la chispa no se celebra. El récord llega siempre con el 100 %, así que va en ese mismo aviso.
- `AvisoBreveHost` ya es `role="status"`: el aviso es también el anuncio para lectores de pantalla (§6.3). No hace falta otra región viva.
- **Cambio de día:** la fecha va en la `key`. Todo se monta de nuevo, la barra entra desde cero y no se anima la bajada.
- **Móvil:** la hoja es un `Dialog` de Radix con el marco de `HojaInferior`. Lleva su propio `Trigger` para que el foco vuelva al botón al
  cerrar (`HojaInferior` no lo tiene y lo pierde).
- **La llama va dentro de `BarraFuego`** en los dos tamaños, y su sitio es el `margin-right` de la barra: aquí no se pinta `Llama` aparte.
  `fuego.css` va fuera de las capas de Tailwind, así que el ancho y las llamitas se cambian con reglas de dos clases (`.pc-dentro .pc-barra`).
- **El número va con la barra:** cuenta con el mismo `contar` y los mismos tiempos. En la cabecera, desde cero al entrar; en el detalle sale ya
  en su sitio, como su barra.
- En jsdom no hay `matchMedia` y `sinMovimiento()` da `false`: el número contaría. Las pruebas que no van de eso ponen «reducir movimiento».

- [ ] **Step 1: respuesta por defecto en las pruebas**

El marco pasa a pedir `/api/mi-progreso` con cualquier sesión de técnico, y `onUnhandledRequest: 'error'` haría fallar pruebas que no van de
esto. En `src/test/server.ts`, justo después de la línea de `*/api/reparaciones/carga-tecnicos`:

```ts
  // 1.21.0: la cabecera pide el progreso del técnico en todas las vistas. Por defecto, 404 (servidor anterior): no se pinta nada.
  http.get('*/api/mi-progreso', () => HttpResponse.json({ message: 'No encontrado' }, { status: 404 })),
```

- [ ] **Step 2: prueba del número (falla)**

Crear `src/modules/taller/progreso/Porcentaje.test.tsx`:

```tsx
import { act, render, screen } from '@testing-library/react'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { Porcentaje } from './Porcentaje'

const numero = () => screen.getByTestId('progreso-pct')
const avanzar = (ms: number) => act(() => { vi.advanceTimersByTime(ms) })

beforeEach(() => { vi.useFakeTimers() })
afterEach(() => {
  vi.useRealTimers()
  vi.unstubAllGlobals()
})

describe('Porcentaje', () => {
  it('en la cabecera cuenta desde cero y, al cambiar, desde donde estaba', () => {
    const { rerender } = render(<Porcentaje pct={64} desdeCero />)
    expect(numero()).toHaveTextContent(/^0 %$/)
    avanzar(1500)
    expect(numero()).toHaveTextContent(/^64 %$/)
    rerender(<Porcentaje pct={71} desdeCero />)
    expect(numero()).toHaveTextContent(/^64 %$/)
    avanzar(1000)
    expect(numero()).toHaveTextContent(/^71 %$/)
  })
  it('en el detalle sale en su sitio, y no lo leen los lectores de pantalla (lo dice la barra)', () => {
    render(<Porcentaje pct={64} />)
    expect(numero()).toHaveTextContent(/^64 %$/)
    expect(numero()).toHaveAttribute('aria-hidden', 'true')
  })
  it('con «reducir movimiento», directo', () => {
    vi.stubGlobal('matchMedia', (q: string) => ({ matches: q.includes('reduce') }))
    const { rerender } = render(<Porcentaje pct={64} desdeCero />)
    expect(numero()).toHaveTextContent(/^64 %$/)
    rerender(<Porcentaje pct={30} desdeCero />)
    expect(numero()).toHaveTextContent(/^30 %$/)
  })
})
```

Verla fallar:

```bash
cd /c/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso/Porcentaje.test.tsx
```
(`T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso`.) Se espera: «Failed to resolve import "./Porcentaje"».

- [ ] **Step 3: `Porcentaje.tsx`**

```tsx
import { useEffect, useRef, useState } from 'react'
import { cn } from '@/shared/lib/utils'
import { sinMovimiento } from '@/shared/ui/Deslizante'
import { contar, MODOS } from './fuego/movimiento'

/** El porcentaje en número. Cuenta a la vez que se mueve la barra; con `desdeCero`, también al entrar. Decorativo: el dato lo lee la barra. */
export function Porcentaje({ pct, desdeCero = false, className }: { pct: number; desdeCero?: boolean; className?: string }) {
  const [visto, setVisto] = useState(() => (desdeCero && !sinMovimiento() ? 0 : pct))
  const contado = useRef(visto) // por dónde va
  const anterior = useRef<number | null>(null) // el último `pct`; null al entrar
  useEffect(() => {
    if (contado.current === pct) {
      anterior.current = pct
      return
    }
    const entra = anterior.current === null || anterior.current === pct // igual: StrictMode repite la entrada
    const modo = entra ? MODOS.entrar : pct > contado.current ? MODOS.guardar : MODOS.normal
    anterior.current = pct
    return contar(contado.current, pct, modo.ms, (n) => {
      contado.current = n
      setVisto(n)
    })
  }, [pct])
  return (
    <span aria-hidden="true" data-testid="progreso-pct" className={cn('pc-pct', className)}>
      {visto}
      <small>{'\u00a0%'}</small>
    </span>
  )
}
```

La orden del Step 2: 3 pruebas en verde.

- [ ] **Step 4: prueba del detalle (falla)**

Crear `src/modules/taller/progreso/DetalleProgreso.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import { describe, expect, it } from 'vitest'
import type { MiProgreso } from '@/shared/api/client'
import { DetalleProgreso } from './DetalleProgreso'
import { mensajeDe } from './mensajes'
import { diasDe, progreso } from './test/fabrica'

const abrir = (p: MiProgreso) => render(<DetalleProgreso progreso={p} mensaje={mensajeDe(p, { vuelta: 0 })} />)
const lista = (nombre: string) => within(screen.getByRole('list', { name: nombre })).getAllByRole('listitem').map((li) => li.textContent?.replace(/\u00a0/g, ' '))

describe('DetalleProgreso (spec 2026-12-29 §6.2)', () => {
  it('porcentaje, barra con su texto, mensaje, racha y mejor marca; por debajo del 100 % no hay llamas', () => {
    abrir(progreso({ pct: 92 }))
    expect(screen.getByTestId('progreso-pct')).toHaveTextContent('92 %')
    expect(screen.getByRole('progressbar')).toHaveAttribute('aria-valuetext', '92 % de tu objetivo de hoy. Racha de 4 días')
    expect(screen.getByText('Ya salta la chispa.')).toBeInTheDocument()
    expect(screen.queryByRole('list', { name: 'Llamas de hoy' })).not.toBeInTheDocument()
    expect(screen.getByTestId('progreso-racha')).toHaveTextContent('Racha4 días')
    expect(screen.getByTestId('progreso-mejor')).toHaveTextContent('Tu mejor racha12 días')
  })
  it('desde el 100 %, las cinco llamas, encendidas las conseguidas', () => {
    abrir(progreso({ pct: 121 }))
    expect(lista('Llamas de hoy')).toEqual(['100 %: encendida', '110 %: encendida', '120 %: encendida', '130 %: apagada', '150 %: apagada'])
  })
  it('los diez últimos días, sin decir el porcentaje de los pasados', () => {
    abrir(progreso({ pct: 64, dias: diasDe('NCSSSNNNS') }))
    expect(lista('Últimos diez días')).toEqual([
      'D 20: no cuenta', 'L 21: sin llegar al 100 %', 'M 22: al 100 %', 'X 23: al 100 %', 'J 24: al 100 %',
      'V 25: no cuenta', 'S 26: no cuenta', 'D 27: no cuenta', 'L 28: al 100 %', 'Hoy: en marcha',
    ])
  })
  it('hoy: al 100 % cuando llega, y no cuenta si no se mide', () => {
    const { unmount } = abrir(progreso({ pct: 100 }))
    expect(lista('Últimos diez días').at(-1)).toBe('Hoy: al 100 %')
    unmount()
    abrir(progreso({ pct: null, mide: false }))
    expect(lista('Últimos diez días').at(-1)).toBe('Hoy: no cuenta')
    expect(screen.queryByRole('progressbar')).not.toBeInTheDocument()
    expect(screen.queryByText('Todo listo para empezar.')).not.toBeInTheDocument()
  })
  it('mejor racha y todo terminado', () => {
    const { unmount } = abrir(progreso({ pct: 100, racha: 13, mejor: 13, esRecord: true }))
    expect(screen.getByTestId('progreso-mensaje')).toHaveTextContent('Objetivo de hoy, hecho. Buen trabajo. Nueva mejor racha: 13 días.')
    expect(screen.getByTestId('progreso-mejor')).toHaveTextContent('Nueva mejor racha13 días')
    unmount()
    abrir(progreso({ pct: 82, terminado: true }))
    expect(screen.getByTestId('progreso-mensaje')).toHaveTextContent('✓Todo lo de hoy, terminado.')
  })
  it('sin objetivo: barra y mensaje, sin racha ni días', () => {
    abrir(progreso({ pct: 64, conObjetivo: false, racha: 0, mejor: 0 }))
    expect(screen.getByRole('progressbar')).toHaveAttribute('aria-valuetext', '64 %')
    expect(screen.queryByText(/racha/i)).not.toBeInTheDocument()
    expect(screen.queryByRole('list')).not.toBeInTheDocument()
  })
})
```

Verla fallar: la orden del Step 2 con `src/modules/taller/progreso/DetalleProgreso.test.tsx` («Failed to resolve import "./DetalleProgreso"»).

- [ ] **Step 5: `DetalleProgreso.tsx`**

```tsx
import type { DiaProgreso, MiProgreso } from '@/shared/api/client'
import { BarraFuego } from './fuego/BarraFuego'
import { MiniLlama } from './fuego/MiniLlama'
import { dias, etiquetaDe, type Mensaje } from './mensajes'
import { Porcentaje } from './Porcentaje'
import { CORTES_NIVEL, escalonDe, nivelDe } from './tramos'

const NB = '\u00a0'
const LETRAS = ['D', 'L', 'M', 'X', 'J', 'V', 'S']
const LEIDO = { SUMA: 'al 100 %', CORTA: 'sin llegar al 100 %', NEUTRO: 'no cuenta' } as const

function Dia({ dia }: { dia: DiaProgreso }) {
  const letra = LETRAS[new Date(`${dia.fecha}T00:00:00Z`).getUTCDay()]
  return (
    <li>
      <span aria-hidden="true" className="pc-marca">
        {dia.resultado === 'SUMA' ? <MiniLlama className="pc-mini" /> : <i className={dia.resultado === 'CORTA' ? 'pc-corta' : 'pc-neutro'} />}
      </span>
      {`${letra}${NB}${Number(dia.fecha.slice(8))}`}
      <span className="sr-only">: {LEIDO[dia.resultado]}</span>
    </li>
  )
}

/** Hoy no tiene resultado todavía: solo puede sumar (spec §4). */
function Hoy({ pct }: { pct: number | null }) {
  const suma = pct !== null && pct >= 100
  return (
    <li className="pc-hoy">
      <span aria-hidden="true" className="pc-marca">
        {suma ? <MiniLlama viva className="pc-mini" /> : <i className={pct === null ? 'pc-neutro' : 'pc-corta'} />}
      </span>
      Hoy
      <span className="sr-only">: {suma ? 'al 100 %' : pct === null ? 'no cuenta' : 'en marcha'}</span>
    </li>
  )
}

/** El detalle del progreso (spec 2026-12-29-progreso-tecnicos §6.2): lo de dentro del panel (escritorio) o de la hoja (móvil). */
export function DetalleProgreso({ progreso: p, mensaje }: { progreso: MiProgreso; mensaje: Mensaje }) {
  const nivel = p.pct === null ? 0 : nivelDe(escalonDe(p.pct))
  return (
    <div className="pc-detalle">
      {p.pct !== null && (
        <>
          <Porcentaje pct={p.pct} className="pc-grande" />
          <BarraFuego pct={p.pct} terminado={p.terminado} tamano="detalle" etiqueta={etiquetaDe(p)} />
          <p data-testid="progreso-mensaje" className="pc-mensaje">
            {mensaje.tipo === 'terminado' && <span aria-hidden="true" className="pc-hecho">✓</span>}
            {mensaje.texto}
            {mensaje.fino && <span className="pc-fino"> {mensaje.fino}</span>}
          </p>
          {nivel >= 2 && (
            <ul aria-label="Llamas de hoy" className="pc-seccion pc-niveles">
              {CORTES_NIVEL.map((c) => (
                <li key={c.nivel} className={nivel >= c.nivel ? 'pc-ya' : undefined}>
                  <MiniLlama nivel={c.nivel} apagada={nivel < c.nivel} className="pc-mini" />
                  {`${c.desde}${NB}%`}
                  <span className="sr-only">: {nivel >= c.nivel ? 'encendida' : 'apagada'}</span>
                </li>
              ))}
            </ul>
          )}
        </>
      )}
      {p.conObjetivo && (
        <div className="pc-seccion">
          <div className="pc-rachas">
            <div data-testid="progreso-racha" className="pc-racha">
              <MiniLlama viva apagada={p.racha === 0} className="pc-mini" />
              <p><span>Racha</span><b>{dias(p.racha)}</b></p>
            </div>
            <p data-testid="progreso-mejor" className="pc-mejor"><span>{p.esRecord ? 'Nueva mejor racha' : 'Tu mejor racha'}</span><b>{dias(p.mejor)}</b></p>
          </div>
          <ul aria-label="Últimos diez días" className="pc-dias">
            {p.dias.map((d) => <Dia key={d.fecha} dia={d} />)}
            <Hoy pct={p.pct} />
          </ul>
        </div>
      )}
    </div>
  )
}
```

La orden del Step 4: 6 pruebas en verde. Commit:

```bash
git add src/test/server.ts src/modules/taller/progreso/Porcentaje.tsx src/modules/taller/progreso/Porcentaje.test.tsx src/modules/taller/progreso/DetalleProgreso.tsx src/modules/taller/progreso/DetalleProgreso.test.tsx
git commit -m "feat(progreso): detalle del progreso del técnico" -- src/test/server.ts src/modules/taller/progreso/Porcentaje.tsx src/modules/taller/progreso/Porcentaje.test.tsx src/modules/taller/progreso/DetalleProgreso.tsx src/modules/taller/progreso/DetalleProgreso.test.tsx
```

- [ ] **Step 6: prueba de la cabecera (falla)**

Crear `src/modules/taller/progreso/ProgresoCabecera.test.tsx`. `BarraFuego` se sustituye por un doble que enseña lo que recibe: aquí se prueba
cuándo se celebra, no cómo se dibuja.

```tsx
import { act, screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import type { MiProgreso } from '@/shared/api/client'
import { onAviso } from '@/shared/ui/avisos'
import { simularMovil } from '@/test/movil'
import { renderConProviders, SESION_TEC } from '@/test/render'
import { server } from '@/test/server'
import { CLAVE_MI_PROGRESO } from './api'
import { ProgresoCabecera } from './ProgresoCabecera'
import { progreso } from './test/fabrica'

vi.mock('./fuego/BarraFuego', () => ({
  BarraFuego: (p: { pct: number; terminado: boolean; tamano: string; celebrar?: boolean; etiqueta: string }) => (
    <div role="progressbar" aria-valuetext={p.etiqueta} data-pct={p.pct} data-terminado={p.terminado} data-tamano={p.tamano} data-celebrar={p.celebrar === true} />
  ),
}))

let avisos: string[] = []
let baja = () => {}
beforeEach(() => {
  // «Reducir movimiento»: el número sale directo. Sin `addEventListener`, `useEsMovil` no podría suscribirse.
  vi.stubGlobal('matchMedia', (q: string) => ({ matches: q.includes('reduce'), addEventListener() {}, removeEventListener() {} }))
  avisos = []
  baja = onAviso((a) => { avisos.push(a.texto) })
})
afterEach(() => {
  baja()
  vi.unstubAllGlobals()
})

/** Deja que TanStack avise a la vista del dato ya guardado en la caché, y que corran los efectos. */
const asentar = () => act(() => new Promise<void>((r) => { setTimeout(r, 5) }))

async function abrir(inicial: MiProgreso) {
  let actual = inicial
  server.use(http.get('*/api/mi-progreso', () => HttpResponse.json(actual)))
  const vista = renderConProviders(<ProgresoCabecera />, { sesion: SESION_TEC })
  await waitFor(() => expect(vista.queryClient.getQueryData(CLAVE_MI_PROGRESO)).toBeDefined())
  await asentar()
  return {
    ...vista,
    /** Llega otro dato, como tras guardar un trabajo. */
    async llega(p: MiProgreso) {
      actual = p
      await act(() => vista.queryClient.invalidateQueries({ queryKey: CLAVE_MI_PROGRESO }))
      await waitFor(() => expect(vista.queryClient.getQueryData(CLAVE_MI_PROGRESO)).toEqual(p))
      await asentar()
    },
  }
}
const barra = () => screen.getByRole('progressbar')
const boton = () => screen.getByRole('button', { name: /^Tu progreso de hoy/ })

describe('ProgresoCabecera (spec 2026-12-29 §6.1)', () => {
  it('un botón con el porcentaje, la barra y la racha', async () => {
    await abrir(progreso({ pct: 92 }))
    expect(boton()).toHaveAccessibleName('Tu progreso de hoy. 92 % de tu objetivo de hoy. Racha de 4 días')
    expect(screen.getByTestId('progreso-pct')).toHaveTextContent('92 %')
    expect(barra()).toHaveAttribute('data-pct', '92')
    expect(barra()).toHaveAttribute('data-tamano', 'cabecera')
    expect(screen.getByTestId('racha-cabecera')).toHaveTextContent('4')
    expect(avisos).toEqual([])
  })
  it('sin objetivo: la barra, sin racha', async () => {
    await abrir(progreso({ pct: 64, conObjetivo: false, racha: 0, mejor: 0 }))
    expect(boton()).toHaveAccessibleName('Tu progreso de hoy. 64 %')
    expect(barra()).toBeInTheDocument()
    expect(screen.queryByTestId('racha-cabecera')).not.toBeInTheDocument()
  })
  it('si hoy no se mide, solo la racha; y si tampoco tiene objetivo, nada', async () => {
    const { unmount } = await abrir(progreso({ mide: false, pct: null }))
    expect(boton()).toHaveAccessibleName('Tu progreso de hoy. Racha de 4 días')
    expect(screen.queryByRole('progressbar')).not.toBeInTheDocument()
    unmount()
    await abrir(progreso({ mide: false, pct: null, conObjetivo: false, racha: 0, mejor: 0 }))
    expect(screen.queryByRole('button')).not.toBeInTheDocument()
  })
  it('404 (servidor anterior): nada', async () => {
    const { queryClient } = renderConProviders(<ProgresoCabecera />, { sesion: SESION_TEC })
    await waitFor(() => expect(queryClient.getQueryState(CLAVE_MI_PROGRESO)?.status).toBe('error'))
    expect(screen.queryByRole('button')).not.toBeInTheDocument()
  })
})

describe('el detalle', () => {
  it('escritorio: panel con su título; al cerrar, el foco vuelve al botón', async () => {
    await abrir(progreso({ pct: 64 }))
    await userEvent.click(boton())
    const panel = await screen.findByRole('dialog', { name: 'Tu progreso de hoy' })
    expect(within(panel).getByText('Buen ritmo.')).toBeInTheDocument()
    await userEvent.click(within(panel).getByRole('button', { name: 'Cerrar' }))
    await waitFor(() => expect(screen.queryByRole('dialog')).not.toBeInTheDocument())
    expect(boton()).toHaveFocus()
  })
  it('móvil: hoja desde abajo; al cerrar, el foco vuelve al botón', async () => {
    simularMovil()
    await abrir(progreso({ pct: 64 }))
    await userEvent.click(boton())
    const hoja = await screen.findByRole('dialog', { name: 'Tu progreso de hoy' })
    expect(hoja).toHaveClass('bottom-0', 'rounded-t-2xl')
    expect(document.querySelector('[data-slot="dialog-overlay"]')).toBeInTheDocument()
    await userEvent.click(within(hoja).getByRole('button', { name: 'Cerrar' }))
    await waitFor(() => expect(screen.queryByRole('dialog')).not.toBeInTheDocument())
    expect(boton()).toHaveFocus()
  })
  it('el mensaje cambia al guardar, no en cada refresco; y no sale cuánto suma', async () => {
    const { llega } = await abrir(progreso({ pct: 55 }))
    await userEvent.click(boton())
    const mensaje = () => screen.getByTestId('progreso-mensaje')
    expect(mensaje()).toHaveTextContent('Buen ritmo.')
    await llega(progreso({ pct: 55, mejor: 15 }))
    expect(mensaje()).toHaveTextContent('Buen ritmo.')
    await llega(progreso({ pct: 62 }))
    expect(mensaje()).toHaveTextContent('Más de la mitad, hecha.')
    await llega(progreso({ pct: 58 }))
    expect(mensaje()).toHaveTextContent('Más de la mitad, hecha.')
    expect(document.body.textContent).not.toMatch(/\+\s*\d|(^|\D)7\s*%/)
    expect(avisos).toEqual([])
  })
})

describe('la celebración (spec §6.4): una vez por nivel y día', () => {
  it('al llegar al 100 %, al cambiar de color, y ni en los refrescos ni al recuperarlo', async () => {
    const { llega } = await abrir(progreso({ pct: 92 }))
    expect(barra()).toHaveAttribute('data-celebrar', 'false')
    await llega(progreso({ pct: 101, racha: 5 }))
    expect(barra()).toHaveAttribute('data-celebrar', 'true')
    expect(avisos).toEqual(['Día completo. Bien hecho.'])
    await llega(progreso({ pct: 104, racha: 5 }))
    expect(barra()).toHaveAttribute('data-celebrar', 'false')
    await llega(progreso({ pct: 97 }))
    await llega(progreso({ pct: 103, racha: 5 }))
    expect(barra()).toHaveAttribute('data-celebrar', 'false')
    expect(avisos).toHaveLength(1)
    await llega(progreso({ pct: 121, racha: 5 }))
    expect(barra()).toHaveAttribute('data-celebrar', 'true')
    expect(avisos).toHaveLength(2)
    expect(avisos.join(' ')).not.toMatch(/\d/)
  })
  it('al recargar con el 110 % ya celebrado no se repite; otro usuario sí celebra lo suyo', async () => {
    const primera = await abrir(progreso({ pct: 112, racha: 5 }))
    expect(avisos).toHaveLength(1)
    primera.unmount()
    const segunda = await abrir(progreso({ pct: 112, racha: 5 }))
    expect(barra()).toHaveAttribute('data-celebrar', 'false')
    expect(avisos).toHaveLength(1)
    segunda.unmount()
    server.use(http.get('*/api/mi-progreso', () => HttpResponse.json(progreso({ pct: 112 }))))
    renderConProviders(<ProgresoCabecera />, { sesion: { ...SESION_TEC, idUsu: 88 } })
    await waitFor(() => expect(avisos).toHaveLength(2))
  })
  it('con récord, en el mismo aviso', async () => {
    const { llega } = await abrir(progreso({ pct: 92, racha: 12 }))
    await llega(progreso({ pct: 100, racha: 13, mejor: 13, esRecord: true }))
    expect(avisos).toEqual(['Día completo. Bien hecho. Nueva mejor racha: 13\u00a0días.'])
  })
  it('al terminar todo sin llegar al 100 %, una vez; y el 100 % de después también se celebra', async () => {
    const { llega } = await abrir(progreso({ pct: 82 }))
    await llega(progreso({ pct: 82, terminado: true }))
    expect(barra()).toHaveAttribute('data-terminado', 'true')
    expect(avisos).toEqual(['Todo lo de hoy, terminado.'])
    await llega(progreso({ pct: 82 }))
    await llega(progreso({ pct: 86, terminado: true }))
    expect(avisos).toHaveLength(1)
    await llega(progreso({ pct: 100, racha: 5 }))
    expect(avisos).toHaveLength(2)
  })
  it('la chispa no se celebra, y si baja no se avisa', async () => {
    const { llega } = await abrir(progreso({ pct: 84 }))
    await llega(progreso({ pct: 95 }))
    await llega(progreso({ pct: 62 }))
    expect(barra()).toHaveAttribute('data-pct', '62')
    expect(avisos).toEqual([])
  })
})

describe('cambio de día', () => {
  it('se empieza de cero: la barra se monta de nuevo; con otro dato del mismo día, es la misma', async () => {
    const { llega } = await abrir(progreso({ pct: 112, racha: 5 }))
    const deAyer = barra()
    await llega(progreso({ pct: 114, racha: 5 }))
    expect(barra()).toBe(deAyer)
    await llega(progreso({ fecha: '2026-12-30', pct: 0, racha: 5 }))
    expect(barra()).not.toBe(deAyer)
    expect(barra()).toHaveAttribute('data-pct', '0')
    await llega(progreso({ fecha: '2026-12-30', pct: 110, racha: 6 }))
    expect(avisos).toHaveLength(2)
  })
})
```

Verla fallar: la orden del Step 2 con `src/modules/taller/progreso/ProgresoCabecera.test.tsx` («Failed to resolve import "./ProgresoCabecera"»).

- [ ] **Step 7: `ProgresoCabecera.tsx`**

```tsx
import { X } from 'lucide-react'
import { Dialog as DialogPrimitive } from 'radix-ui'
import { useEffect, useState } from 'react'
import type { MiProgreso } from '@/shared/api/client'
import { useEsMovil } from '@/shared/lib/movil'
import { useSession } from '@/shared/session/SessionProvider'
import { avisar } from '@/shared/ui/avisos'
import { Popover, PopoverContent, PopoverTrigger } from '@/shared/ui/popover'
import { useMiProgreso } from './api'
import { DetalleProgreso } from './DetalleProgreso'
import { BarraFuego } from './fuego/BarraFuego'
import { MiniLlama } from './fuego/MiniLlama'
import { etiquetaDe, mensajeDe } from './mensajes'
import { Porcentaje } from './Porcentaje'
import { apuntarCelebrado, leerCelebrado } from './recuerdo'
import { escalonDe, nivelDe, type Nivel } from './tramos'
import './progreso.css'

const TITULO = 'Tu progreso de hoy'

/** «Todo terminado» se apunta como nivel 1: la chispa, que tiene ese nivel, no se celebra. */
const NIVEL_TERMINADO: Nivel = 1

/** El nivel que toca celebrar con este dato; 0 si ninguno o si ya se celebró hoy. */
function porCelebrar(idUsu: number, p: MiProgreso): Nivel {
  const nivel = p.terminado ? NIVEL_TERMINADO : nivelDe(escalonDe(p.pct ?? 0))
  if (nivel < 2 && !p.terminado) return 0
  return nivel > leerCelebrado(idUsu, p.fecha) ? nivel : 0
}

/** El progreso de hoy del técnico, en la cabecera de la web (spec 2026-12-29-progreso-tecnicos §6). Sin datos no pinta nada. La fecha va en la
 *  clave: al cambiar el día se empieza de cero, sin animar la bajada. */
export function ProgresoCabecera() {
  const { sesion } = useSession()
  const { progreso } = useMiProgreso()
  if (!sesion || !progreso || (progreso.pct === null && !progreso.conObjetivo)) return null
  return <Indicador key={`${sesion.idUsu}-${progreso.fecha}`} idUsu={sesion.idUsu} progreso={progreso} />
}

function Indicador({ idUsu, progreso: p }: { idUsu: number; progreso: MiProgreso }) {
  const movil = useEsMovil()
  const [abierto, setAbierto] = useState(false)
  // Lo último que se vio. Solo cambia con el porcentaje o al terminar todo: un refresco igual ni cambia el mensaje ni celebra.
  const [visto, setVisto] = useState(() => ({ pct: p.pct, terminado: p.terminado, vuelta: 0, celebrar: porCelebrar(idUsu, p) }))
  if (visto.pct !== p.pct || visto.terminado !== p.terminado) {
    const sube = (p.pct ?? 0) > (visto.pct ?? 0)
    setVisto({ pct: p.pct, terminado: p.terminado, vuelta: visto.vuelta + (sube ? 1 : 0), celebrar: porCelebrar(idUsu, p) })
  }
  const mensaje = mensajeDe(p, { vuelta: visto.vuelta })
  const aviso = mensaje.fino ? `${mensaje.texto} ${mensaje.fino}` : mensaje.texto
  useEffect(() => {
    if (visto.celebrar <= leerCelebrado(idUsu, p.fecha)) return
    apuntarCelebrado(idUsu, p.fecha, visto.celebrar)
    avisar({ texto: aviso, tipo: 'ok' })
  }, [visto, idUsu, p.fecha, aviso])

  const etiqueta = etiquetaDe(p)
  const boton = { className: 'pc-boton', 'aria-label': `${TITULO}. ${etiqueta}` }
  const detalle = <DetalleProgreso progreso={p} mensaje={mensaje} />
  return (
    <div className="progreso-cabecera">
      <div className="pc-indicador">
        {movil ? (
          <DialogPrimitive.Root open={abierto} onOpenChange={setAbierto}>
            <DialogPrimitive.Trigger {...boton} />
            <DialogPrimitive.Portal>
              <DialogPrimitive.Overlay data-slot="dialog-overlay" className="fixed inset-0 z-50 bg-black/45" />
              <DialogPrimitive.Content
                aria-describedby={undefined}
                className="fixed inset-x-0 bottom-0 z-50 max-h-[85dvh] overflow-x-hidden overflow-y-auto rounded-t-2xl bg-superficie px-[18px] pt-2 pb-[18px] shadow-lg"
              >
                <div aria-hidden className="mx-auto mb-1.5 h-1.5 w-10 rounded-full bg-pill-borde" />
                <div className="-mr-2 flex items-center justify-between">
                  <DialogPrimitive.Title className="text-[15px] font-bold text-azul-noche">{TITULO}</DialogPrimitive.Title>
                  <DialogPrimitive.Close aria-label="Cerrar" className="flex size-11 cursor-pointer items-center justify-center rounded-lg text-azul-gris">
                    <X aria-hidden className="size-5" />
                  </DialogPrimitive.Close>
                </div>
                {detalle}
              </DialogPrimitive.Content>
            </DialogPrimitive.Portal>
          </DialogPrimitive.Root>
        ) : (
          <Popover open={abierto} onOpenChange={setAbierto}>
            <PopoverTrigger {...boton} />
            <PopoverContent
              aria-label={TITULO}
              align="end"
              sideOffset={8}
              collisionPadding={12}
              className="w-[368px] rounded-xl border-fila-sep bg-superficie px-[18px] pt-4 pb-3.5 text-azul-medio shadow-lg"
            >
              <div className="-mt-1 -mr-2 flex items-center justify-between">
                <h2 className="text-[14px] font-bold text-azul-noche">{TITULO}</h2>
                <button type="button" aria-label="Cerrar" onClick={() => setAbierto(false)} className="flex size-8 cursor-pointer items-center justify-center rounded-lg text-azul-gris hover:bg-pill-bg">
                  <X aria-hidden className="size-4" />
                </button>
              </div>
              {detalle}
            </PopoverContent>
          </Popover>
        )}
        {/* Encima del botón y sin recibir clics: así la barra sigue siendo un `progressbar` para los lectores de pantalla. */}
        <div className="pc-dentro">
          {p.pct !== null && (
            <>
              <Porcentaje pct={p.pct} desdeCero />
              <BarraFuego pct={p.pct} terminado={p.terminado} tamano="cabecera" celebrar={visto.celebrar > 0} etiqueta={etiqueta} className="pc-barra" />
              {p.terminado && <span aria-hidden="true" className="pc-hecho">✓</span>}
            </>
          )}
          {p.conObjetivo && (
            <span aria-hidden="true" data-testid="racha-cabecera" className="pc-racha-cabecera">
              <MiniLlama viva apagada={p.racha === 0} className="pc-mini" />
              {p.racha}
            </span>
          )}
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 8: `progreso.css`**

Medidas del prototipo (`.indic`, `.detalle`, `.d-*`, `.dias`, `.niveles`). Los colores, con los del ERP; los del fuego, el alto y el ancho normal de la
barra (96 px) son de `fuego.css`.

```css
/* El progreso del técnico en la cabecera y su detalle (spec 2026-12-29-progreso-tecnicos §6.1 y §6.2). El fuego va en fuego/fuego.css. */

/* ── El botón de la cabecera ── */
.progreso-cabecera { flex: none; }
.pc-indicador { position: relative; height: 44px; }
.pc-boton { position: absolute; inset: 0; border: 1px solid rgb(255 255 255 / 0.2); border-radius: 24px; background: rgb(255 255 255 / 0.07); cursor: pointer; }
.pc-boton:hover, .pc-boton[data-state='open'] { background: rgb(255 255 255 / 0.15); }
.pc-dentro { position: relative; display: flex; align-items: center; gap: 10px; height: 100%; padding: 0 14px; color: var(--color-crema); pointer-events: none; }
.pc-pct { white-space: nowrap; font-size: 15px; font-weight: 800; font-variant-numeric: tabular-nums; }
.pc-pct small { font-size: 0.58em; font-weight: 700; }
.pc-hecho { display: inline-flex; flex: none; align-items: center; justify-content: center; width: 18px; height: 18px; border-radius: 50%; background: var(--color-recibido-text); color: var(--color-superficie); font-size: 11px; }
.pc-racha-cabecera { display: flex; flex: none; align-items: center; gap: 5px; font-size: 13px; font-weight: 800; }
.pc-racha-cabecera:not(:first-child) { padding-left: 10px; border-left: 1px solid rgb(255 255 255 / 0.22); }
.pc-racha-cabecera .pc-mini { width: 16px; height: 21px; }

/* Con poco sitio, «NSYS sin datos» se queda en su punto. El texto sigue ahí para los lectores de pantalla. */
@media (width < 68.75rem) {
  header:has(.progreso-cabecera) a[href='/telefonos/stock'] { gap: 0; padding: 10px; font-size: 0; }
}

/* Móvil: ocupa lo que dejan los demás y la barra cede. La consulta es sobre ese hueco, no sobre la pantalla: con campana hay menos. */
@media (width < 48rem) {
  .progreso-cabecera { display: flex; flex: 1000 1 0; justify-content: flex-end; min-width: 0; container: progreso / inline-size; }
  .pc-indicador { min-width: 0; }
  .pc-dentro { gap: 8px; padding: 0 11px; }
  .pc-dentro .pc-barra { flex: 0 1 54px; width: 54px; min-width: 0; }
  .pc-racha-cabecera:not(:first-child) { padding-left: 8px; }
}
@container progreso (width < 200px) {
  .pc-dentro { gap: 6px; padding: 0 8px; }
}
@container progreso (width < 160px) {
  .pc-dentro .pc-barra { display: none; }
}

/* ── El detalle ── */
.pc-detalle { color: var(--color-azul-medio); font-size: 13.5px; }
.pc-detalle ul { margin: 0; padding: 0; list-style: none; }
.pc-pct.pc-grande { display: block; margin: 4px 0 10px; color: var(--color-azul-noche); font-size: 44px; line-height: 1; letter-spacing: -0.02em; }
.pc-mensaje { margin-top: 10px; font-weight: 700; line-height: 1.35; }
.pc-mensaje .pc-hecho { width: 16px; height: 16px; margin-right: 5px; font-size: 10px; vertical-align: 1px; }
.pc-fino { font-weight: 400; color: var(--color-azul-gris); }
.pc-detalle .pc-seccion { margin-top: 14px; padding-top: 12px; border-top: 1px solid var(--color-carga-pista); }
.pc-detalle .pc-seccion:first-child { margin-top: 4px; }

.pc-niveles { display: grid; grid-template-columns: repeat(5, 1fr); align-items: end; text-align: center; font-size: 11px; font-weight: 700; color: var(--color-azul-gris); }
.pc-niveles .pc-ya { color: var(--color-azul-noche); }
.pc-niveles .pc-mini { display: block; margin: 0 auto 3px; }
.pc-niveles li:nth-child(1) .pc-mini { width: 17px; height: 24px; }
.pc-niveles li:nth-child(2) .pc-mini { width: 20px; height: 28px; }
.pc-niveles li:nth-child(3) .pc-mini { width: 23px; height: 32px; }
.pc-niveles li:nth-child(4) .pc-mini { width: 26px; height: 36px; }
.pc-niveles li:nth-child(5) .pc-mini { width: 29px; height: 40px; }

.pc-rachas { display: flex; align-items: center; justify-content: space-between; }
.pc-rachas p { margin: 0; line-height: 1.4; }
.pc-rachas p > span { display: block; font-size: 11.5px; color: var(--color-azul-gris); }
.pc-rachas b { font-size: 17px; color: var(--color-azul-noche); }
.pc-racha { display: flex; align-items: center; gap: 9px; }
.pc-racha .pc-mini { width: 28px; height: 36px; }
.pc-mejor { text-align: right; }
.pc-rachas .pc-mejor b { font-size: 14px; }

.pc-detalle .pc-dias { display: grid; grid-template-columns: repeat(10, 1fr); margin-top: 12px; text-align: center; font-size: 10.5px; color: var(--color-azul-gris); }
.pc-marca { display: flex; align-items: center; justify-content: center; height: 26px; }
.pc-marca .pc-mini { width: 17px; height: 22px; }
.pc-corta { width: 13px; height: 13px; border: 2px solid var(--color-texto-suave); border-radius: 50%; }
.pc-neutro { width: 10px; height: 2px; background: var(--color-pill-borde); }
.pc-hoy { font-weight: 800; color: var(--color-azul-noche); }
.pc-hoy .pc-mini { width: 20px; height: 26px; }
.pc-hoy .pc-corta { border-style: dashed; border-color: var(--color-texto-accion); }
```

- [ ] **Step 9: verla pasar y commit**

La orden del Step 6: 13 pruebas en verde.

```bash
git add src/modules/taller/progreso/ProgresoCabecera.tsx src/modules/taller/progreso/ProgresoCabecera.test.tsx src/modules/taller/progreso/progreso.css
git commit -m "feat(progreso): botón de la cabecera con el progreso del día" -- src/modules/taller/progreso/ProgresoCabecera.tsx src/modules/taller/progreso/ProgresoCabecera.test.tsx src/modules/taller/progreso/progreso.css
```

- [ ] **Step 10: prueba de la barra superior (falla)**

Al final de `src/app/shell/TopBar.test.tsx`, y en sus imports `import { progreso } from '@/modules/taller/progreso/test/fabrica'`:

```tsx
describe('el progreso del técnico en la barra superior (1.21.0, spec 2026-12-29 §6.1)', () => {
  const NOMBRE = /^Tu progreso de hoy\. 64 % de tu objetivo de hoy/
  const antesQue = (a: HTMLElement, b: HTMLElement) => Boolean(a.compareDocumentPosition(b) & Node.DOCUMENT_POSITION_FOLLOWING)

  it('técnico: a la izquierda de su nombre, en cualquier pantalla', async () => {
    server.use(http.get('*/api/mi-progreso', () => HttpResponse.json(progreso())))
    renderConProviders(<AppLayout />, { sesion: SESION_TEC, ruta: '/stock' })
    const boton = await within(screen.getByRole('banner')).findByRole('button', { name: NOMBRE })
    expect(antesQue(boton, screen.getByRole('button', { name: /Hola, tecnico_n/ }))).toBe(true)
  })
  it('técnico que además es de logística: a la izquierda de la campana', async () => {
    server.use(...handlersNotificaciones(), http.get('*/api/mi-progreso', () => HttpResponse.json(progreso())))
    renderConProviders(<AppLayout />, { sesion: SESION_SUPER })
    const boton = await screen.findByRole('button', { name: NOMBRE })
    expect(antesQue(boton, screen.getByRole('button', { name: 'Notificaciones' }))).toBe(true)
  })
  it('el admin ni lo pide ni lo ve; con un servidor anterior (404) la barra queda como antes y sin avisos', async () => {
    let pedidas = 0
    server.use(...handlersNotificaciones(), http.get('*/api/mi-progreso', () => { pedidas++; return HttpResponse.json({ message: 'no' }, { status: 404 }) }))
    const { unmount } = renderConProviders(<AppLayout />, { sesion: SESION_ADMIN })
    await screen.findByRole('button', { name: 'Notificaciones' })
    expect(pedidas).toBe(0)
    unmount()
    localStorage.clear()
    renderConProviders(<AppLayout />, { sesion: SESION_TEC })
    await waitFor(() => expect(pedidas).toBe(1))
    expect(screen.queryByRole('button', { name: /^Tu progreso/ })).not.toBeInTheDocument()
    expect(screen.queryByRole('dialog')).not.toBeInTheDocument()
  })
})
```

Verla fallar: la orden del Step 2 con `src/app/shell/TopBar.test.tsx`. Se espera: fallan las tres nuevas (no hay botón, y nadie pide
`mi-progreso`); las de antes, en verde.

- [ ] **Step 11: `TopBar.tsx`**

Import nuevo, tras el de `Campana`:

```tsx
import { ProgresoCabecera } from '@/modules/taller/progreso/ProgresoCabecera'
```

Y el componente entero (cambian el comentario, la clase `group/barra`, las dos `<span>` del título y la línea de `<ProgresoCabecera />`):

```tsx
/** Barra superior navy de 64 px (calco de la navbar de MainView.fxml): logo, título con la versión, campana y usuario. Desde
 *  la 0.9.14 (spec «Navegación por grupos») ya no lleva los botones de sección: toda la navegación va en la columna.
 *  Desde la 0.9.18, el aviso «NSYS sin datos» para el supertécnico y el admin.
 *  1.6.0: en el móvil (< 768 px), el ☰ de `MenuMovil` y menos margen; en el escritorio, igual que antes.
 *  1.21.0: el progreso del técnico. Solo cuando se ve, el título le hace sitio: en el móvil se quita «FSGR:» y, si no cabe todo, es el
 *  título el que pasa a dos líneas. */
export function TopBar() {
  return (
    <header className="group/barra flex h-navbar items-center gap-2.5 bg-azul-noche px-5 max-md:gap-1.5 max-md:px-3">
      <MenuMovil />
      <NavLink to="/" className="rounded-lg px-2 py-1.5 hover:bg-white/8">
        <img src="/logoNavBar.png" alt="Inicio" className="h-[38px] max-md:h-[30px]" />
      </NavLink>
      <span className="text-[13px] font-bold text-crema max-md:group-has-[.progreso-cabecera]/barra:hidden">FSGR:</span>
      <span className="hidden text-[13px] text-crema group-has-[.progreso-cabecera]/barra:shrink-[9999] group-has-[.progreso-cabecera]/barra:leading-tight md:inline">Gestión de Stock y Reparaciones V.{APP_VERSION}</span>
      <div className="flex-1" />
      <IndicadorNsys />
      <ProgresoCabecera />
      <Campana />
      <UserMenu />
    </header>
  )
}
```

- [ ] **Step 12: verlo pasar todo, tipos y lint**

```bash
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/taller/progreso src/app/shell/TopBar.test.tsx src/app/shell/AppLayout.test.tsx src/app/shell/MenuMovil.test.tsx src/modules/taller/pendientes/PendientesPage.test.tsx
bash $T/turno.sh web npx tsc -b
npx eslint src/modules/taller/progreso src/app/shell/TopBar.tsx src/app/shell/TopBar.test.tsx src/test/server.ts
```
Se espera: todo en verde. Si falla otra prueba que monta el marco, se mira si contaba peticiones o botones de la barra; no se cambia el valor
por defecto de `server.ts` para taparlo.

- [ ] **Step 13: commit**

```bash
git add src/app/shell/TopBar.tsx src/app/shell/TopBar.test.tsx
git commit -m "feat(progreso): el progreso del técnico en la barra superior" -- src/app/shell/TopBar.tsx src/app/shell/TopBar.test.tsx
```

**Para la prueba visual (E1).** `css: false` en Vitest: lo de abajo solo se ve en un navegador, con `prepararApiFalsa` y una respuesta propia de
`/api/mi-progreso` (sin ella da 404 y no se pinta).
- 1600, 1100 y 800 px, técnico y supertécnico: la cabecera mide 64 px, el nombre del usuario sigue en una línea y nada se sale por la derecha.
- 390 px, técnico (hueco de unos 212 px) y supertécnico con campana (unos 172 px), con «100 %» y racha de dos cifras: sin desplazamiento
  lateral del documento; el botón mide 44 px de alto. Lo mismo con «NSYS sin datos».
- La llama no se corta ni arriba (borde de la ventana) ni en la hoja del móvil.
- Con campana y «NSYS sin datos» a 390 px (hueco de unos 138 px) la barra se esconde a propósito y quedan el porcentaje y la racha.
- Sin el botón (admin, o 404), la cabecera queda a 0 px de la 1.20.

### Task W4: Pestaña «Días al 100 %»: resumen, desglose y primer día

Trabaja en **W** = `C:/Users/dev/Documents/wt/web-progreso`. **T** = `C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso`.
Spec: `C:/Users/dev/Documents/wt/docs-progreso/docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md` (§5.2 y §7). Prototipo:
`C:/Users/dev/Documents/wt/docs-progreso/docs/superpowers/specs/assets/2026-12-29-dias-al-100-prototipo.html`.

W5 hace a la vez `dias100/Calendario.tsx`. Aquí solo se usa por su firma y en las pruebas va simulado. No toques sus ficheros
(`Calendario.tsx`, `mesCalendario.ts`, `calendario.css`).

> **Aviso:** `Calendario.tsx` ya existe (vacío) en la rama; W5 lo rellena a la vez.

**Files:**
- Create: `src/modules/estadisticas/rendimiento/dias100/dias100.ts`
- Create: `src/modules/estadisticas/rendimiento/dias100/dias100.css`
- Create: `src/modules/estadisticas/rendimiento/dias100/Desglose.tsx`
- Create: `src/modules/estadisticas/rendimiento/dias100/Resumen.tsx`
- Create: `src/modules/estadisticas/rendimiento/dias100/TabDias100.tsx`
- Modify: `src/modules/estadisticas/rendimiento/api.ts` (líneas 1-2 y detrás de la 27)
- Modify: `src/modules/estadisticas/rendimiento/RendimientoPage.tsx` (líneas 1-13, 21-28, 36 y 71-75)
- Test: `src/modules/estadisticas/rendimiento/dias100/test/datos100.ts` (datos inventados), `dias100/dias100.test.ts`,
  `dias100/Desglose.test.tsx`, `dias100/Resumen.test.tsx`, `dias100/TabDias100.test.tsx`; Modify `rendimiento/RendimientoPage.test.tsx`

**Interfaces:**
- Consumes:
  - `GET /api/rendimiento/dias-100?mes=2026-12` (sin `mes`, el actual).
  - De `@/shared/api/client`: `Dias100`, `FilaDias100`, `TramoDias100`, `MesDias100`.
  - De `dias100/Calendario.tsx` (W5): `export function Calendario(p: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }): JSX.Element`
  - `CabeceraOrden`, `ariaOrden` (`@/shared/ui/CabeceraOrden`), `ComboNavy` (`@/shared/ui/ComboNavy`), `Popover*` (`@/shared/ui/popover`),
    `useEsMovil` (`@/shared/lib/movil`), `fmt` (`rendimiento/formato.ts`), `mayus` (`estadisticas/formato.ts`).
- Produces:
  - `api.ts`: `useDias100(mes: string | null, opciones?: { enabled?: boolean })`
  - `TabDias100(): JSX.Element`, en `/estadisticas/rendimiento?pestana=dias-100`.

> **Aviso:** textos del prototipo que NO van, por D14 (sin frases que expliquen la pantalla): el recuadro «El histórico empieza a contar
> hoy…», «Empieza a contar cuando tenga objetivo…», «El objetivo se calcula el día 1…», «La más reciente, arriba» y «Es el primer mes que se
> calcula…». Quedan los que dicen lo que ha pasado.

> **Aviso:** el selector de pestaña del móvil que ya hay en `RendimientoPage` es un `<select>` nativo. Se deja: lo usa
> `tests/local/carga-puntos-visual.spec.ts:477` con `selectOption`. La pestaña nueva entra sola en él. El de «Ordenar por», que es nuevo, es un
> `ComboNavy`.

- [ ] **Step 1: Datos de prueba y prueba de la lógica pura (falla)**

Crea `src/modules/estadisticas/rendimiento/dias100/test/datos100.ts`:

```ts
import type { Dias100, FilaDias100 } from '@/shared/api/client'

/** Datos inventados de «Días al 100 %»: hoy es martes 29/12/2026 y hay fotos desde el 16/11. */

/** Con la racha en curso, que además es su récord, y tres meses de mejor tramo. */
export const TECNICO_A: FilaDias100 = {
  idTec: 1, nombre: 'Técnico A', conObjetivo: true, jornadas: 150,
  racha: { desde: '2026-12-18', hasta: '2026-12-28', dias: 6, corte: null, pctCorte: null },
  ultimoCorte: '2026-12-17',
  mejorRacha: { desde: '2026-12-18', hasta: '2026-12-28', dias: 6, corte: null, pctCorte: null },
  esteMes: { al100: 14, medidos: 18 }, mesAnterior: { al100: 5, medidos: 11 }, mediaMes: 106, mejorDia: { fecha: '2026-12-22', pct: 131 },
  rachas: [
    { desde: '2026-12-18', hasta: '2026-12-28', dias: 6, corte: null, pctCorte: null },
    { desde: '2026-12-14', hasta: '2026-12-16', dias: 3, corte: '2026-12-17', pctCorte: 87 },
    { desde: '2026-12-02', hasta: '2026-12-02', dias: 1, corte: '2026-12-03', pctCorte: 71 },
  ],
  meses: [
    { mes: '2026-10', mejorTramo: 17.2, desde: '2026-08-24', hasta: '2026-09-21', objetivo: 18.4 },
    { mes: '2026-11', mejorTramo: 17.8, desde: '2026-10-06', hasta: '2026-10-30', objetivo: 18.7 },
    { mes: '2026-12', mejorTramo: 17.8, desde: '2026-10-06', hasta: '2026-10-30', objetivo: 18.9 },
  ],
  dias: [{ fecha: '2026-12-28', resultado: 'SUMA', pct: 118 }],
}

/** Sin racha en curso y con un solo mes de mejor tramo. */
export const TECNICO_B: FilaDias100 = {
  idTec: 2, nombre: 'Técnico B', conObjetivo: true, jornadas: 34,
  racha: null, ultimoCorte: '2026-12-28',
  mejorRacha: { desde: '2026-11-17', hasta: '2026-11-20', dias: 4, corte: '2026-11-23', pctCorte: 64 },
  esteMes: { al100: 3, medidos: 18 }, mesAnterior: { al100: 7, medidos: 11 }, mediaMes: 88, mejorDia: { fecha: '2026-11-19', pct: 118 },
  rachas: [
    { desde: '2026-12-10', hasta: '2026-12-10', dias: 1, corte: '2026-12-11', pctCorte: 92 },
    { desde: '2026-11-17', hasta: '2026-11-20', dias: 4, corte: '2026-11-23', pctCorte: 64 },
  ],
  meses: [{ mes: '2026-12', mejorTramo: 14.9, desde: '2026-11-02', hasta: '2026-11-27', objetivo: 15.6 }],
  dias: [{ fecha: '2026-12-28', resultado: 'CORTA', pct: 82 }],
}

/** Sin objetivo todavía: nada medido. */
export const TECNICO_C: FilaDias100 = {
  idTec: 3, nombre: 'Técnico C', conObjetivo: false, jornadas: 11.6,
  racha: null, ultimoCorte: null, mejorRacha: null,
  esteMes: { al100: 0, medidos: 0 }, mesAnterior: { al100: 0, medidos: 0 }, mediaMes: null, mejorDia: null,
  rachas: [], meses: [], dias: [{ fecha: '2026-12-28', resultado: 'SIN_OBJETIVO', pct: null }],
}

/** Desordenados a propósito: la pantalla los pone de la A a la Z. */
export const DATOS_100: Dias100 = {
  hoy: '2026-12-29', desde: '2026-11-16', mes: '2026-12', mesActual: '2026-12', jornadasTramo: 20,
  festivos: ['2026-12-08', '2026-12-25'], tecnicos: [TECNICO_B, TECNICO_C, TECNICO_A],
}

const sinFotos = (t: FilaDias100): FilaDias100 => ({
  ...t, racha: null, ultimoCorte: null, mejorRacha: null, esteMes: { al100: 0, medidos: 0 }, mesAnterior: { al100: 0, medidos: 0 },
  mediaMes: null, mejorDia: null, rachas: [], dias: [],
})

/** El día de la instalación: sin fotos, pero con el mejor tramo ya calculado. */
export const PRIMER_DIA: Dias100 = { ...DATOS_100, desde: null, tecnicos: DATOS_100.tecnicos.map(sinFotos) }
```

Crea `src/modules/estadisticas/rendimiento/dias100/dias100.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import type { MesDias100 } from '@/shared/api/client'
import {
  columnas, conDatos, dias, dm, dma, escala, lecturaTramo, masDias, mesAnteriorA, nombreMes, ordenar, siguienteOrden, subtituloAnterior,
  subtituloMes, textoCorte, textoRacha,
} from './dias100'
import { DATOS_100, PRIMER_DIA, TECNICO_A, TECNICO_B, TECNICO_C } from './test/datos100'

const meses = (...tramos: number[]): MesDias100[] =>
  tramos.map((mejorTramo, i) => ({ mes: `2026-${String(13 - tramos.length + i).padStart(2, '0')}`, mejorTramo, desde: '2026-08-03', hasta: '2026-08-28', objetivo: mejorTramo + 1 }))

describe('Días al 100 %: fechas y textos', () => {
  it('fechas cortas, meses y cambio de año', () => {
    expect(dm('2026-12-05')).toBe('05/12')
    expect(dma('2026-12-05')).toBe('05/12/2026')
    expect(nombreMes('2026-12')).toBe('diciembre')
    expect(masDias('2027-01-01', -1)).toBe('2026-12-31')
    expect(mesAnteriorA('2027-01')).toBe('2026-12')
    expect(dias(1)).toBe('1 día')
    expect(dias(0)).toBe('0 días')
  })
  it('debajo de cada mes, hasta dónde llega', () => {
    expect(subtituloMes(DATOS_100)).toBe('hasta el 28/12')
    expect(subtituloMes({ ...DATOS_100, hoy: '2027-01-01', mes: '2027-01', mesActual: '2027-01' })).toBe('empieza hoy')
    expect(subtituloMes(PRIMER_DIA)).toBe('empieza hoy')
    expect(subtituloAnterior(DATOS_100)).toBe('desde el 16/11')
    expect(subtituloAnterior({ ...DATOS_100, desde: '2026-10-05' })).toBe('mes completo')
    expect(subtituloAnterior({ ...DATOS_100, desde: '2026-12-03' })).toBe('sin histórico')
    expect(subtituloAnterior(PRIMER_DIA)).toBe('sin histórico')
  })
  it('debajo de la racha: desde cuándo, cuándo acabó la última o que no hay', () => {
    expect(textoRacha(TECNICO_A)).toBe('desde el 18/12')
    expect(textoRacha(TECNICO_B)).toBe('acabó el 10/12')
    expect(textoRacha(TECNICO_C)).toBe('sin rachas aún')
  })
  it('qué cortó cada racha', () => {
    expect(textoCorte(TECNICO_A.rachas[0])).toBe('Sigue en curso')
    expect(textoCorte(TECNICO_A.rachas[1])).toBe('El 17/12 se quedó en el 87 % y tenía trabajo')
  })
})

describe('Días al 100 %: ordenar', () => {
  const cols = columnas(DATOS_100)
  const nombres = (orden: Parameters<typeof ordenar>[2]) => ordenar(DATOS_100.tecnicos, cols, orden).map((t) => t.nombre.slice(-1)).join('')
  it('las columnas llevan el nombre de los meses', () => {
    expect(cols.map((c) => c.titulo)).toEqual(['Técnico', 'Actual', 'Récord', 'Diciembre', 'Noviembre', 'Media de diciembre', 'Mejor día'])
  })
  it('sin orden, de la A a la Z; quien no tiene datos, siempre al final', () => {
    expect(nombres(null)).toBe('ABC')
    expect(nombres({ col: 'racha', dir: 'asc' })).toBe('BAC')
    expect(nombres({ col: 'racha', dir: 'desc' })).toBe('ABC')
    expect(nombres({ col: 'anterior', dir: 'desc' })).toBe('BAC')
    expect(nombres({ col: 'nombre', dir: 'desc' })).toBe('CBA')
  })
  it('cada clic: de menor a mayor, de mayor a menor y sin orden; otra columna empieza de nuevo', () => {
    expect(siguienteOrden(null, 'mes')).toEqual({ col: 'mes', dir: 'asc' })
    expect(siguienteOrden({ col: 'mes', dir: 'asc' }, 'mes')).toEqual({ col: 'mes', dir: 'desc' })
    expect(siguienteOrden({ col: 'mes', dir: 'desc' }, 'mes')).toBeNull()
    expect(siguienteOrden({ col: 'mes', dir: 'desc' }, 'media')).toEqual({ col: 'media', dir: 'asc' })
  })
  it('sin nada medido no hay datos', () => {
    expect([TECNICO_A, TECNICO_B, TECNICO_C].map(conDatos)).toEqual([true, true, false])
  })
})

describe('Días al 100 %: mejor tramo', () => {
  it('lo que ha hecho mes a mes', () => {
    expect(lecturaTramo(TECNICO_A.meses)).toBe('Ha subido 0,6 puntos desde octubre; la última subida, en noviembre.')
    expect(lecturaTramo(meses(16, 17.8, 17.8, 17.8))).toBe('No cambia desde octubre: lleva 3 meses en 17,8.')
    expect(lecturaTramo(meses(18, 17))).toBe('Ha bajado 1,0 puntos desde noviembre.')
    expect(lecturaTramo(meses(16, 18, 17))).toBe('Ha subido 1,0 puntos desde octubre.')
    expect(lecturaTramo(meses(17, 17))).toBe('Sigue en 17,0 desde noviembre.')
    expect(lecturaTramo(meses(17, 18, 17))).toBe('Vuelve a 17,0, como en octubre.')
  })
  it('con un solo mes no hay nada que comparar', () => {
    expect(lecturaTramo(TECNICO_B.meses)).toBeNull()
  })
  it('la escala deja aire y marcas redondas', () => {
    const e = escala(TECNICO_A.meses)
    expect(e.marcas).toEqual([16, 18, 20])
    expect(e.y(18)).toBe(50)
    expect(e.y(20)).toBe(0)
  })
})
```

- [ ] **Step 2: Ver que falla**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/dias100.test.ts
```

Se espera: FAIL, no se puede resolver `./dias100`.

- [ ] **Step 3: La lógica pura**

Crea `src/modules/estadisticas/rendimiento/dias100/dias100.ts`:

```ts
import type { Dias100, FilaDias100, MesDias100, TramoDias100 } from '@/shared/api/client'
import { mayus } from '../../formato'
import { fmt } from '../formato'

/** «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §7): textos, orden y escala, sin React. Las fechas son «2026-12-28» y los meses
 *  «2026-12»; se calculan en UTC para no cambiar de día. */

const MES = new Intl.DateTimeFormat('es-ES', { month: 'long', timeZone: 'UTC' })
const utc = (iso: string) => new Date(`${iso}T00:00:00Z`)

export const dm = (iso: string) => `${iso.slice(8, 10)}/${iso.slice(5, 7)}`
export const dma = (iso: string) => `${dm(iso)}/${iso.slice(0, 4)}`
const mesDe = (iso: string) => iso.slice(0, 7)
export const nombreMes = (mes: string) => MES.format(utc(`${mes}-01`))
export function masDias(iso: string, n: number): string {
  const f = utc(iso)
  f.setUTCDate(f.getUTCDate() + n)
  return f.toISOString().slice(0, 10)
}
export const mesAnteriorA = (mes: string) => mesDe(masDias(`${mes}-01`, -1))
export const dias = (n: number) => `${n} ${n === 1 ? 'día' : 'días'}`

/** ¿Tiene ya algún día medido? */
export const conDatos = (t: FilaDias100) => t.mejorDia !== null || t.rachas.length > 0 || t.esteMes.medidos > 0 || t.mesAnterior.medidos > 0

export function subtituloMes(d: Dias100): string {
  const ayer = masDias(d.hoy, -1)
  return d.desde !== null && d.desde <= ayer && mesDe(ayer) === d.mesActual ? `hasta el ${dm(ayer)}` : 'empieza hoy'
}

export function subtituloAnterior(d: Dias100): string {
  const mes = mesAnteriorA(d.mesActual)
  if (d.desde === null || mesDe(d.desde) > mes) return 'sin histórico'
  return mesDe(d.desde) === mes && !d.desde.endsWith('-01') ? `desde el ${dm(d.desde)}` : 'mes completo'
}

export function textoRacha(t: FilaDias100): string {
  if (t.racha) return `desde el ${dm(t.racha.desde)}`
  return t.rachas.length > 0 ? `acabó el ${dm(t.rachas[0].hasta)}` : 'sin rachas aún'
}

export const fechasTramo = (r: { desde: string; hasta: string }) => (r.desde === r.hasta ? dm(r.desde) : `${dm(r.desde)} – ${dm(r.hasta)}`)

export function textoCorte(r: TramoDias100): string {
  if (r.corte === null) return 'Sigue en curso'
  return r.pctCorte === null ? `Se cortó el ${dm(r.corte)}` : `El ${dm(r.corte)} se quedó en el ${r.pctCorte} % y tenía trabajo`
}

export const esRecord = (r: TramoDias100, t: FilaDias100) => t.mejorRacha !== null && r.desde === t.mejorRacha.desde

// ── orden de la tabla ──

export type IdColumna = 'nombre' | 'racha' | 'record' | 'mes' | 'anterior' | 'media' | 'mejor'
export type Orden = { col: IdColumna; dir: 'asc' | 'desc' } | null
/** `largo`: el nombre completo, para el «Ordenar por» y las fichas del móvil. */
export type Columna = { id: IdColumna; titulo: string; largo: string; debajo?: string; valor: (t: FilaDias100) => string | number | null }

const proporcion = (c: { al100: number; medidos: number }) => (c.medidos > 0 ? c.al100 / c.medidos : null)

export function columnas(d: Dias100): Columna[] {
  const este = nombreMes(d.mesActual), anterior = nombreMes(mesAnteriorA(d.mesActual))
  return [
    { id: 'nombre', titulo: 'Técnico', largo: 'Técnico', valor: (t) => t.nombre },
    { id: 'racha', titulo: 'Actual', largo: 'Racha actual', valor: (t) => (conDatos(t) ? (t.racha?.dias ?? 0) : null) },
    { id: 'record', titulo: 'Récord', largo: 'Récord', valor: (t) => t.mejorRacha?.dias ?? null },
    { id: 'mes', titulo: mayus(este), largo: `Días al 100 % en ${este}`, debajo: subtituloMes(d), valor: (t) => proporcion(t.esteMes) },
    { id: 'anterior', titulo: mayus(anterior), largo: `Días al 100 % en ${anterior}`, debajo: subtituloAnterior(d), valor: (t) => proporcion(t.mesAnterior) },
    { id: 'media', titulo: `Media de ${este}`, largo: `Media de ${este}`, valor: (t) => t.mediaMes },
    { id: 'mejor', titulo: 'Mejor día', largo: 'Mejor día', valor: (t) => t.mejorDia?.pct ?? null },
  ]
}

/** De menor a mayor, de mayor a menor y otra vez de la A a la Z. */
export function siguienteOrden(orden: Orden, col: IdColumna): Orden {
  if (orden?.col !== col) return { col, dir: 'asc' }
  return orden.dir === 'asc' ? { col, dir: 'desc' } : null
}

/** Sin orden, por nombre; los empates, también. Quien no tiene dato va siempre al final. */
export function ordenar(tecnicos: readonly FilaDias100[], cols: readonly Columna[], orden: Orden): FilaDias100[] {
  const lista = [...tecnicos].sort((a, b) => a.nombre.localeCompare(b.nombre, 'es'))
  if (orden === null) return lista
  const col = cols.find((c) => c.id === orden.col)
  if (!col) return lista
  const signo = orden.dir === 'asc' ? 1 : -1
  return lista.sort((a, b) => {
    const x = col.valor(a), y = col.valor(b)
    if (x === null || y === null) return Number(x === null) - Number(y === null)
    return signo * (typeof x === 'number' && typeof y === 'number' ? x - y : String(x).localeCompare(String(y), 'es'))
  })
}

// ── mejor tramo mes a mes ──

const decima = (n: number) => Math.round(n * 10) / 10

/** Qué ha hecho su mejor tramo en los meses que se ven (de más viejo a más nuevo); null con uno solo. */
export function lecturaTramo(ms: readonly MesDias100[]): string | null {
  const v = ms.map((m) => decima(m.mejorTramo)), n = v.length
  if (n < 2) return null
  let i = n - 1
  while (i > 0 && v[i - 1] === v[i]) i--
  const primero = nombreMes(ms[0].mes), ultimo = v[n - 1], cambio = decima(ultimo - v[0])
  if (n - i >= 3) return `No cambia desde ${nombreMes(ms[i].mes)}: lleva ${n - i} meses en ${fmt(ultimo)}.`
  if (cambio > 0) return `Ha subido ${fmt(cambio)} puntos desde ${primero}${v[i] > v[i - 1] ? `; la última subida, en ${nombreMes(ms[i].mes)}` : ''}.`
  if (cambio < 0) return `Ha bajado ${fmt(-cambio)} puntos desde ${primero}.`
  return i === 0 ? `Sigue en ${fmt(ultimo)} desde ${primero}.` : `Vuelve a ${fmt(ultimo)}, como en ${primero}.`
}

/** Escala del dibujo: enteros, 4 puntos de alto como poco y una marca justo en medio. `y`: la altura en %, con 0 arriba. */
export function escala(ms: readonly MesDias100[]): { marcas: number[]; y: (v: number) => number } {
  const valores = ms.flatMap((m) => [m.mejorTramo, m.objetivo])
  let min = Math.floor(Math.min(...valores) - 0.5), max = Math.ceil(Math.max(...valores) + 0.5)
  while (max - min < 4) { if ((max - min) % 2) max++; else min-- }
  if ((max - min) % 2) max++
  const mitad = (max - min) / 2, paso = mitad > 3 ? mitad : 2
  const marcas: number[] = []
  for (let k = min; k <= max; k += paso) marcas.push(k)
  return { marcas, y: (v) => (100 * (max - v)) / (max - min) }
}
```

- [ ] **Step 4: Ver que pasa**

La orden del Step 2. Se espera: PASS, 11 pruebas.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/dias100.ts src/modules/estadisticas/rendimiento/dias100/dias100.test.ts src/modules/estadisticas/rendimiento/dias100/test/datos100.ts
git commit -m "feat(rendimiento): textos, orden y escala de «Días al 100 %»" -- src/modules/estadisticas/rendimiento/dias100/dias100.ts src/modules/estadisticas/rendimiento/dias100/dias100.test.ts src/modules/estadisticas/rendimiento/dias100/test/datos100.ts
```

- [ ] **Step 6: Prueba del desglose (falla)**

Crea `src/modules/estadisticas/rendimiento/dias100/Desglose.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it } from 'vitest'
import type { FilaDias100 } from '@/shared/api/client'
import { Desglose } from './Desglose'
import { DATOS_100, PRIMER_DIA, TECNICO_A, TECNICO_B, TECNICO_C } from './test/datos100'

const pintar = (t: FilaDias100) => render(<Desglose t={t} datos={DATOS_100} />)
const filas = (tabla: HTMLElement) => within(tabla).getAllByRole('row').slice(1).map((f) => within(f).getAllByRole('cell').map((c) => c.textContent))

describe('desglose de un técnico', () => {
  it('sus rachas con lo que cortó cada una; la que está en curso puede ser el récord', () => {
    pintar(TECNICO_A)
    expect(screen.getByText('3 desde el 16/11/2026, 1 de un solo día')).toBeInTheDocument()
    expect(filas(screen.getByRole('table', { name: 'Rachas de Técnico A' }))).toEqual([
      ['18/12 – 28/12', '6', 'Sigue en curso récord'],
      ['14/12 – 16/12', '3', 'El 17/12 se quedó en el 87 % y tenía trabajo'],
      ['02/12', '1', 'El 03/12 se quedó en el 71 % y tenía trabajo'],
    ])
  })
  it('con muchas rachas enseña seis y un botón para verlas todas', async () => {
    const user = userEvent.setup()
    const rachas = Array.from({ length: 8 }, (_, i) => {
      const dia = `2026-12-${String(20 - 2 * i).padStart(2, '0')}`
      return { desde: dia, hasta: dia, dias: 1, corte: '2026-12-21', pctCorte: 80 }
    })
    pintar({ ...TECNICO_A, rachas })
    const tabla = screen.getByRole('table', { name: 'Rachas de Técnico A' })
    expect(filas(tabla)).toHaveLength(6)
    await user.click(screen.getByRole('button', { name: 'Ver las 8' }))
    expect(filas(tabla)).toHaveLength(8)
    await user.click(screen.getByRole('button', { name: 'Ver solo las 6 últimas' }))
    expect(filas(tabla)).toHaveLength(6)
  })
  it('mejor tramo y objetivo mes a mes, con las fechas al pasar por el mes y con el teclado', async () => {
    const user = userEvent.setup()
    pintar(TECNICO_A)
    expect(screen.getByText('Ha subido 0,6 puntos desde octubre; la última subida, en noviembre.')).toBeInTheDocument()
    const tabla = screen.getByRole('table', { name: 'Mejor tramo y objetivo de Técnico A por mes' })
    expect(within(tabla).getAllByRole('columnheader').map((c) => c.textContent)).toEqual(['oct', 'nov', 'dic'])
    expect(within(within(tabla).getByRole('row', { name: /^Mejor tramo/ })).getAllByRole('cell').map((c) => c.textContent)).toEqual(['17,2', '17,8', '17,8'])
    expect(within(within(tabla).getByRole('row', { name: /^Objetivo/ })).getAllByRole('cell').map((c) => c.textContent)).toEqual(['18,4', '18,7', '18,9'])
    const octubre = screen.getByRole('button', { name: 'Octubre: mejor tramo 17,2, del 24/08 al 21/09; objetivo 18,4' })
    await user.hover(octubre)
    expect(screen.getByRole('tooltip')).toHaveTextContent('Octubre17,2 mejor tramoDel 24/08 al 21/09Objetivo de octubre: 18,4')
    await user.unhover(octubre)
    expect(screen.queryByRole('tooltip')).not.toBeInTheDocument()
    await user.tab()
    expect(octubre).toHaveFocus()
    expect(screen.getByRole('tooltip')).toHaveTextContent('17,2 mejor tramo')
    await user.keyboard('{Escape}')
    expect(screen.queryByRole('tooltip')).not.toBeInTheDocument()
  })
  it('con un solo mes, la tabla y sus fechas, sin dibujo', () => {
    pintar(TECNICO_B)
    expect(screen.getByRole('table', { name: 'Mejor tramo y objetivo de Técnico B por mes' })).toBeInTheDocument()
    expect(screen.getByText('Del 02/11 al 27/11')).toBeInTheDocument()
    expect(screen.queryByRole('button', { name: /mejor tramo/ })).not.toBeInTheDocument()
  })
  it('sin objetivo: sin rachas y las jornadas enteras que lleva', () => {
    pintar(TECNICO_C)
    expect(screen.getByText('Sin rachas aún')).toBeInTheDocument()
    expect(screen.getByText('Aún no tiene objetivo: lleva 11 de las 20 jornadas que hacen falta.')).toBeInTheDocument()
    expect(screen.getByRole('img', { name: '11 de 20 jornadas' })).toBeInTheDocument()
  })
  it('el primer día no hay rachas, pero el mejor tramo sí sale', () => {
    render(<Desglose t={PRIMER_DIA.tecnicos[2]} datos={PRIMER_DIA} />)
    expect(screen.getByText('Sin rachas aún')).toBeInTheDocument()
    expect(screen.getByRole('table', { name: 'Mejor tramo y objetivo de Técnico A por mes' })).toBeInTheDocument()
  })
})
```

- [ ] **Step 7: Ver que falla**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/Desglose.test.tsx
```

Se espera: FAIL, no se puede resolver `./Desglose`.

- [ ] **Step 8: Estilos y desglose**

Crea `src/modules/estadisticas/rendimiento/dias100/dias100.css`:

```css
/* «Días al 100 %» (prototipo 2026-12-29-dias-al-100-prototipo.html): la llamita, la marca de récord y el dibujo del mejor tramo.
   Solo dentro de `.d100`. Los colores del calendario están en calendario.css. */
.d100 {
  --d100-fuego: #e65100;
  --d100-fuego-dentro: #f6c453;
  --d100-llama-apagada: #7d8798;
  --d100-record-bg: #fff3e0;
  --d100-record-text: #a33a00;
  --d100-tramo: #1565c0;
  --d100-objetivo: #586376;
  --d100-rejilla: #e3e6eb;
}
.d100-llama {
  width: 16px;
  height: 18px;
  flex: none;
  fill: none;
  stroke: var(--d100-llama-apagada);
  stroke-width: 1.6;
}
.d100-llama-viva {
  fill: var(--d100-fuego);
  stroke: none;
}
.d100-llama-viva path + path {
  fill: var(--d100-fuego-dentro);
}
.d100-record {
  display: inline-block;
  border-radius: 8px;
  padding: 1px 8px;
  background: var(--d100-record-bg);
  color: var(--d100-record-text);
  font-size: 10.5px;
  font-weight: 700;
  white-space: nowrap;
}

/* Mejor tramo mes a mes: la tabla de debajo es a la vez el eje y la leyenda, con sus columnas alineadas con el dibujo. */
.d100-evo {
  --d100-lab: 92px;
  margin-top: 10px;
}
.d100-lienzo {
  position: relative;
  height: 136px;
  margin-left: var(--d100-lab);
  max-width: calc(var(--d100-n) * 96px);
}
.d100-lienzo svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
}
.d100-lienzo .d100-marca {
  position: absolute;
  right: calc(100% + 8px);
  transform: translateY(-50%);
  font-size: 11px;
  font-variant-numeric: tabular-nums;
}
.d100-linea-rejilla {
  stroke: var(--d100-rejilla);
}
.d100-linea-tramo {
  stroke: var(--d100-tramo);
  stroke-width: 2;
  stroke-linecap: round;
}
.d100-linea-objetivo {
  stroke: var(--d100-objetivo);
  stroke-width: 1.5;
  stroke-dasharray: 6 4;
}
.d100-punto {
  fill: var(--d100-tramo);
  stroke: #fff;
  stroke-width: 2;
}
.d100-zonas {
  position: absolute;
  inset: 0;
  display: flex;
}
.d100-zonas button {
  flex: 1;
  border-radius: 4px;
}
.d100-zonas button:hover,
.d100-zonas button:focus-visible {
  background: color-mix(in srgb, var(--d100-tramo) 8%, transparent);
}
.d100-evo table {
  table-layout: fixed;
  width: calc(var(--d100-lab) + var(--d100-n) * 96px);
  max-width: 100%;
  margin-top: 4px;
  border-collapse: collapse;
}
.d100-evo th,
.d100-evo td {
  padding: 3px 0;
  text-align: center;
  font-size: 12px;
  font-weight: 400;
  font-variant-numeric: tabular-nums;
}
.d100-evo thead th,
.d100-evo tbody th {
  font-size: 11px;
}
.d100-evo tbody th,
.d100-evo thead td {
  width: var(--d100-lab);
  text-align: left;
}
.d100-muestra {
  display: inline-block;
  width: 14px;
  margin-right: 5px;
  vertical-align: middle;
  border-top: 2px solid var(--d100-tramo);
}
.d100-muestra-objetivo {
  border-top: 2px dashed var(--d100-objetivo);
}
.d100-avance {
  height: 8px;
  max-width: 260px;
  margin-top: 8px;
  overflow: hidden;
  border-radius: 4px;
  background: var(--color-carga-pista);
}
.d100-avance span {
  display: block;
  height: 100%;
  background: var(--d100-tramo);
}
@media (width < 48rem) {
  .d100-evo {
    --d100-lab: 86px;
  }
}
```

Crea `src/modules/estadisticas/rendimiento/dias100/Desglose.tsx`:

```tsx
import { useState, type CSSProperties } from 'react'
import type { Dias100, FilaDias100, MesDias100 } from '@/shared/api/client'
import { useEsMovil } from '@/shared/lib/movil'
import { Popover, PopoverAnchor, PopoverContent } from '@/shared/ui/popover'
import { mayus } from '../../formato'
import { fmt } from '../formato'
import { dma, dm, escala, esRecord, fechasTramo, lecturaTramo, nombreMes, textoCorte } from './dias100'

/** Rachas que se ven sin pulsar «Ver las N». */
const RACHAS_VISIBLES = 6
/** Meses que caben sin que se pisen las cifras. */
const MESES_VISIBLES = 12
const MESES_VISIBLES_MOVIL = 6

const CAJA = 'min-w-0 rounded-[10px] bg-superficie px-3.5 py-3 text-azul-medio max-md:px-2.5'
const TITULO = 'text-[13px] font-bold'
const CELDA = 'px-2 py-1.5 text-left align-top text-[12px]'

function CajaRachas({ t, desde }: { t: FilaDias100; desde: string | null }) {
  const [todas, setTodas] = useState(false)
  const n = t.rachas.length
  if (n === 0) {
    return (
      <section className={CAJA}>
        <h3 className={TITULO}>Rachas</h3>
        <p className="mt-0.5 text-[12px] text-azul-gris">Sin rachas aún</p>
      </section>
    )
  }
  const deUnDia = t.rachas.filter((r) => r.dias === 1).length
  return (
    <section className={CAJA}>
      <h3 className={TITULO}>Rachas</h3>
      {desde !== null && <p className="mt-0.5 text-[12px] text-azul-gris">{`${n} desde el ${dma(desde)}${deUnDia > 0 ? `, ${deUnDia} de un solo día` : ''}`}</p>}
      <table aria-label={`Rachas de ${t.nombre}`} className="mt-2 w-full border-collapse">
        <thead>
          <tr className="text-[11px] text-azul-gris">
            <th scope="col" className="py-1 pr-2 text-left font-semibold">Del – al</th>
            <th scope="col" className="px-2 py-1 text-right font-semibold">Días</th>
            <th scope="col" className="px-2 py-1 text-left font-semibold">Qué la cortó</th>
          </tr>
        </thead>
        <tbody>
          {(todas ? t.rachas : t.rachas.slice(0, RACHAS_VISIBLES)).map((r) => (
            <tr key={r.desde} className="border-t border-borde-input">
              <td className={`${CELDA} pl-0 whitespace-nowrap tabular-nums`}>{fechasTramo(r)}</td>
              <td className={`${CELDA} text-right font-semibold tabular-nums`}>{r.dias}</td>
              <td className={CELDA}>{textoCorte(r)}{esRecord(r, t) && <>{' '}<span className="d100-record">récord</span></>}</td>
            </tr>
          ))}
        </tbody>
      </table>
      {n > RACHAS_VISIBLES && (
        <button type="button" onClick={() => setTodas((v) => !v)} className="mt-2 text-[12px] font-semibold text-texto-accion underline underline-offset-2 max-md:min-h-11">
          {todas ? `Ver solo las ${RACHAS_VISIBLES} últimas` : `Ver las ${n}`}
        </button>
      )}
    </section>
  )
}

/** Un mes del dibujo: al pasar, enfocar o tocar, de qué fechas es su mejor tramo. */
function Zona({ m }: { m: MesDias100 }) {
  const [abierta, setAbierta] = useState(false)
  const mes = nombreMes(m.mes)
  return (
    <Popover open={abierta} onOpenChange={setAbierta}>
      <PopoverAnchor asChild>
        <button
          type="button"
          data-zona
          aria-label={`${mayus(mes)}: mejor tramo ${fmt(m.mejorTramo)}, del ${dm(m.desde)} al ${dm(m.hasta)}; objetivo ${fmt(m.objetivo)}`}
          onMouseEnter={() => setAbierta(true)}
          onMouseLeave={() => setAbierta(false)}
          onFocus={() => setAbierta(true)}
          onBlur={() => setAbierta(false)}
        />
      </PopoverAnchor>
      {abierta && (
        <PopoverContent
          role="tooltip"
          collisionPadding={8}
          onOpenAutoFocus={(e) => e.preventDefault()}
          onCloseAutoFocus={(e) => e.preventDefault()}
          onFocusOutside={(e) => e.preventDefault()}
          onPointerDownOutside={(e) => { if ((e.target as HTMLElement).closest('[data-zona]')) e.preventDefault() }}
          className="pointer-events-none w-max max-w-[280px] rounded-lg border-borde-input px-3 py-2.5 text-[12px] text-azul-medio [[data-radix-popper-content-wrapper]:has(>&)]:pointer-events-none"
        >
          <p className="text-[11px] text-azul-gris">{mayus(mes)}</p>
          <p className="text-[18px] leading-snug font-bold text-azul-noche">{fmt(m.mejorTramo)} <span className="text-[12px] font-normal text-azul-gris">mejor tramo</span></p>
          <p>{`Del ${dm(m.desde)} al ${dm(m.hasta)}`}</p>
          <p className="mt-1.5 border-t border-borde-input pt-1.5 font-semibold">{`Objetivo de ${mes}: ${fmt(m.objetivo)}`}</p>
        </PopoverContent>
      )}
    </Popover>
  )
}

function Dibujo({ meses }: { meses: MesDias100[] }) {
  const { marcas, y } = escala(meses)
  const x = (i: number) => `${(100 * (i + 0.5)) / meses.length}%`
  const alto = (v: number) => `${y(v)}%`
  const linea = (valor: (m: MesDias100) => number, clase: string) => meses.slice(1).map((m, i) => (
    <line key={m.mes} className={clase} x1={x(i)} y1={alto(valor(meses[i]))} x2={x(i + 1)} y2={alto(valor(m))} />
  ))
  return (
    <div className="d100-lienzo">
      {marcas.map((k) => <span key={k} aria-hidden="true" className="d100-marca text-azul-gris" style={{ top: alto(k) }}>{k}</span>)}
      <svg aria-hidden="true">
        {marcas.map((k) => <line key={k} className="d100-linea-rejilla" x1="0" x2="100%" y1={alto(k)} y2={alto(k)} />)}
        {linea((m) => m.objetivo, 'd100-linea-objetivo')}
        {linea((m) => m.mejorTramo, 'd100-linea-tramo')}
        {meses.map((m, i) => <circle key={m.mes} className="d100-punto" cx={x(i)} cy={alto(m.mejorTramo)} r="4.5" />)}
      </svg>
      <div className="d100-zonas">{meses.map((m) => <Zona key={m.mes} m={m} />)}</div>
    </div>
  )
}

function SinObjetivo({ jornadas, hacenFalta }: { jornadas: number; hacenFalta: number }) {
  // Enteras: con 19,6 aún no tiene las 20.
  const lleva = Math.min(Math.floor(jornadas), hacenFalta)
  return (
    <>
      <p className="mt-0.5 text-[12px]">
        {lleva < hacenFalta
          ? `Aún no tiene objetivo: lleva ${lleva} de las ${hacenFalta} jornadas que hacen falta.`
          : `Aún no tiene objetivo. Ya lleva las ${hacenFalta} jornadas que hacen falta.`}
      </p>
      <div role="img" aria-label={`${lleva} de ${hacenFalta} jornadas`} className="d100-avance">
        <span style={{ width: `${(100 * lleva) / hacenFalta}%` }} />
      </div>
    </>
  )
}

function CajaTramo({ t, jornadasTramo }: { t: FilaDias100; jornadasTramo: number }) {
  const movil = useEsMovil()
  const meses = [...t.meses].sort((a, b) => a.mes.localeCompare(b.mes)).slice(movil ? -MESES_VISIBLES_MOVIL : -MESES_VISIBLES)
  if (meses.length === 0) {
    return (
      <section className={CAJA}>
        <h3 className={TITULO}>Mejor tramo y objetivo</h3>
        {t.conObjetivo ? <p className="mt-0.5 text-[12px] text-azul-gris">Sin datos todavía</p> : <SinObjetivo jornadas={t.jornadas} hacenFalta={jornadasTramo} />}
      </section>
    )
  }
  const lectura = lecturaTramo(meses)
  return (
    <section className={CAJA}>
      <h3 className={TITULO}>Mejor tramo y objetivo, mes a mes</h3>
      <p className="mt-0.5 text-[12px]">{lectura ?? `Del ${dm(meses[0].desde)} al ${dm(meses[0].hasta)}`}</p>
      <div className="d100-evo" style={{ '--d100-n': meses.length } as CSSProperties}>
        {meses.length > 1 && <Dibujo meses={meses} />}
        <table aria-label={`Mejor tramo y objetivo de ${t.nombre} por mes`}>
          <thead>
            <tr className="text-azul-gris">
              <td />
              {meses.map((m) => <th key={m.mes} scope="col">{nombreMes(m.mes).slice(0, 3)}</th>)}
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row"><span aria-hidden="true" className="d100-muestra" />Mejor tramo</th>
              {meses.map((m) => <td key={m.mes}>{fmt(m.mejorTramo)}</td>)}
            </tr>
            <tr>
              <th scope="row"><span aria-hidden="true" className="d100-muestra d100-muestra-objetivo" />Objetivo</th>
              {meses.map((m) => <td key={m.mes}>{fmt(m.objetivo)}</td>)}
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  )
}

/** Lo que sale al desplegar un técnico (spec 2026-12-29-progreso-tecnicos §7): sus rachas y su mejor tramo mes a mes. */
export function Desglose({ t, datos }: { t: FilaDias100; datos: Dias100 }) {
  return (
    <div className="grid grid-cols-1 items-start gap-3 whitespace-normal max-md:gap-2 xl:grid-cols-2">
      <CajaRachas t={t} desde={datos.desde} />
      <CajaTramo t={t} jornadasTramo={datos.jornadasTramo} />
    </div>
  )
}
```

- [ ] **Step 9: Ver que pasa**

La orden del Step 7. Se espera: PASS, 6 pruebas.

- [ ] **Step 10: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/Desglose.tsx src/modules/estadisticas/rendimiento/dias100/Desglose.test.tsx src/modules/estadisticas/rendimiento/dias100/dias100.css
git commit -m "feat(rendimiento): desglose de cada técnico, rachas y mejor tramo mes a mes" -- src/modules/estadisticas/rendimiento/dias100/Desglose.tsx src/modules/estadisticas/rendimiento/dias100/Desglose.test.tsx src/modules/estadisticas/rendimiento/dias100/dias100.css
```

- [ ] **Step 11: Prueba del resumen (falla)**

Crea `src/modules/estadisticas/rendimiento/dias100/Resumen.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { afterEach, describe, expect, it, vi } from 'vitest'
import { Resumen } from './Resumen'
import { DATOS_100, PRIMER_DIA } from './test/datos100'

const boton = (nombre: string) => screen.getByRole('button', { name: nombre })
const celdas = (nombre: string) => within(boton(nombre).closest('tr')!).getAllByRole('cell').map((c) => c.textContent)
/** Los técnicos, en el orden de la pantalla (los botones que despliegan). */
const orden = () => screen.getAllByRole('button', { expanded: false }).map((b) => b.textContent?.slice(-1)).join('')

describe('resumen por técnico', () => {
  it('racha, récord, días al 100 %, media y mejor día', () => {
    render(<Resumen datos={DATOS_100} />)
    expect(screen.getByRole('table', { name: 'Resumen por técnico' })).toBeInTheDocument()
    expect(celdas('Técnico A')).toEqual(['▶Técnico A', '6 díasdesde el 18/12', '6 díasen curso', '14 de 1878 %', '5 de 1145 %', '106 %', '131 %22/12'])
    expect(celdas('Técnico B')).toEqual(['▶Técnico B', '0 díasacabó el 10/12', '4 días17/11 – 20/11', '3 de 1817 %', '7 de 1164 %', '88 %', '118 %19/11'])
    expect(celdas('Técnico C')).toEqual(['▶Técnico Csin objetivo todavía', '—', '—', '—', '—', '—', '—'])
    expect(screen.queryByText('Se llenará a partir de mañana')).not.toBeInTheDocument()
  })
  it('las cabeceras, en grupos y con lo que abarca cada mes', () => {
    render(<Resumen datos={DATOS_100} />)
    expect(screen.getAllByRole('columnheader').map((c) => c.textContent)).toEqual([
      'Racha', 'Días al 100 %', 'Porcentaje del día',
      'Técnico', 'Actual', 'Récord', 'Diciembrehasta el 28/12', 'Noviembredesde el 16/11', 'Media de diciembre', 'Mejor día',
    ])
  })
  it('se ordena por cada columna: de menor a mayor, de mayor a menor y otra vez de la A a la Z', async () => {
    const user = userEvent.setup()
    render(<Resumen datos={DATOS_100} />)
    expect(orden()).toBe('ABC')
    const actual = boton('Actual')
    expect(actual.closest('th')).not.toHaveAttribute('aria-sort')
    await user.click(actual)
    expect(actual.closest('th')).toHaveAttribute('aria-sort', 'ascending')
    expect(orden()).toBe('BAC')
    await user.click(actual)
    expect(actual.closest('th')).toHaveAttribute('aria-sort', 'descending')
    expect(orden()).toBe('ABC')
    await user.click(actual)
    expect(actual.closest('th')).not.toHaveAttribute('aria-sort')
    expect(orden()).toBe('ABC')
  })
  it('al desplegar, con el teclado también, salen sus rachas y su mejor tramo; vale más de uno a la vez', async () => {
    const user = userEvent.setup()
    render(<Resumen datos={DATOS_100} />)
    boton('Técnico A').focus()
    await user.keyboard('{Enter}')
    expect(boton('Técnico A')).toHaveAttribute('aria-expanded', 'true')
    expect(screen.getByRole('table', { name: 'Rachas de Técnico A' })).toBeInTheDocument()
    await user.click(boton('Técnico B'))
    expect(screen.getByRole('table', { name: 'Rachas de Técnico B' })).toBeInTheDocument()
    await user.click(boton('Técnico A'))
    expect(screen.queryByRole('table', { name: 'Rachas de Técnico A' })).not.toBeInTheDocument()
  })
  it('el primer día', () => {
    render(<Resumen datos={PRIMER_DIA} />)
    expect(screen.getByText('Se llenará a partir de mañana')).toBeInTheDocument()
    expect(celdas('Técnico A')).toEqual(['▶Técnico A', '—', '—', '—', '—', '—', '—'])
    expect(screen.getByRole('columnheader', { name: /^Diciembre/ })).toHaveTextContent('empieza hoy')
    expect(screen.getByRole('columnheader', { name: /^Noviembre/ })).toHaveTextContent('sin histórico')
  })
})

describe('resumen en el móvil', () => {
  afterEach(() => vi.unstubAllGlobals())
  const movil = () => vi.stubGlobal('matchMedia', (q: string) => ({ matches: q === '(width < 48rem)', media: q, addEventListener() {}, removeEventListener() {}, addListener() {}, removeListener() {}, onchange: null, dispatchEvent: () => false }))

  it('una tarjeta por técnico, sin tabla', async () => {
    movil()
    const user = userEvent.setup()
    render(<Resumen datos={DATOS_100} />)
    expect(screen.queryByRole('table')).not.toBeInTheDocument()
    const a = screen.getByRole('article', { name: 'Técnico A' })
    expect(within(a).getAllByRole('term').map((d) => d.textContent)).toEqual([
      'Racha actual', 'Récord', 'Días al 100 % en diciembre', 'Días al 100 % en noviembre', 'Media de diciembre', 'Mejor día',
    ])
    expect(within(a).getAllByRole('definition')[2]).toHaveTextContent('14 de 18 78 %')
    // Sin nada medido, solo el nombre y por qué.
    const c = screen.getByRole('article', { name: 'Técnico C' })
    expect(within(c).queryAllByRole('term')).toHaveLength(0)
    expect(within(c).getByText('sin objetivo todavía')).toBeInTheDocument()
    await user.click(within(a).getByRole('button', { name: 'Técnico A' }))
    expect(within(a).getByRole('table', { name: 'Rachas de Técnico A' })).toBeInTheDocument()
  })
  it('se ordena con «Ordenar por»', async () => {
    movil()
    const user = userEvent.setup()
    render(<Resumen datos={DATOS_100} />)
    const nombres = () => screen.getAllByRole('article').map((x) => x.getAttribute('aria-label')?.slice(-1)).join('')
    expect(nombres()).toBe('ABC')
    await user.click(screen.getByRole('combobox', { name: 'Ordenar por' }))
    await user.click(screen.getByRole('button', { name: 'Días al 100 % en noviembre, de más a menos' }))
    expect(nombres()).toBe('BAC')
    await user.click(screen.getByRole('combobox', { name: 'Ordenar por' }))
    await user.click(screen.getByRole('button', { name: 'Técnico, de la A a la Z' }))
    expect(nombres()).toBe('ABC')
  })
})
```

- [ ] **Step 12: Ver que falla**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/Resumen.test.tsx
```

Se espera: FAIL, no se puede resolver `./Resumen`.

- [ ] **Step 13: El resumen**

Crea `src/modules/estadisticas/rendimiento/dias100/Resumen.tsx`:

```tsx
import { Fragment, useState } from 'react'
import type { Dias100, FilaDias100 } from '@/shared/api/client'
import { useEsMovil } from '@/shared/lib/movil'
import { ariaOrden, CabeceraOrden } from '@/shared/ui/CabeceraOrden'
import { ComboNavy } from '@/shared/ui/ComboNavy'
import { Desglose } from './Desglose'
import { columnas, conDatos, dias, dm, fechasTramo, ordenar, siguienteOrden, textoRacha, type Columna, type IdColumna, type Orden } from './dias100'

const CELDA = 'px-3 py-2 text-right align-top text-[13px] whitespace-nowrap tabular-nums text-azul-medio'

/** La llamita de la racha: encendida si está en curso; si no, solo el contorno. */
function Llamita({ viva }: { viva: boolean }) {
  return (
    <svg viewBox="0 0 24 24" aria-hidden="true" className={viva ? 'd100-llama d100-llama-viva' : 'd100-llama'}>
      <path d="M12 1.5c.6 4 6.8 7 6.8 13.2A6.8 6.8 0 0 1 12 22a6.8 6.8 0 0 1-6.8-7.3c0-2.6 1.3-4.3 2.4-5.6.2 1.6.9 2.6 1.9 3C9.3 8.3 10 4.5 12 1.5Z" />
      {viva && <path d="M12.2 12c.4 2.2 3 3.2 3 6a3.2 3.2 0 0 1-6.4 0c0-2.4 2.6-3.2 3.4-6Z" />}
    </svg>
  )
}

/** Lo que enseña cada columna de un técnico: la cifra y, debajo, su detalle. Null: sin dato. */
type Cifra = { dato: string; debajo?: string; llama?: boolean } | null

const cuenta = (c: { al100: number; medidos: number }): Cifra =>
  c.medidos > 0 ? { dato: `${c.al100} de ${c.medidos}`, debajo: `${Math.round((100 * c.al100) / c.medidos)} %` } : null

function cifra(t: FilaDias100, id: IdColumna): Cifra {
  switch (id) {
    case 'nombre': return null
    case 'racha': return conDatos(t) ? { dato: dias(t.racha?.dias ?? 0), debajo: textoRacha(t), llama: t.racha !== null } : null
    case 'record': return t.mejorRacha && { dato: dias(t.mejorRacha.dias), debajo: t.mejorRacha.corte === null ? 'en curso' : fechasTramo(t.mejorRacha) }
    case 'mes': return cuenta(t.esteMes)
    case 'anterior': return cuenta(t.mesAnterior)
    case 'media': return t.mediaMes === null ? null : { dato: `${t.mediaMes} %` }
    case 'mejor': return t.mejorDia && { dato: `${t.mejorDia.pct} %`, debajo: dm(t.mejorDia.fecha) }
  }
}

function Dato({ c }: { c: NonNullable<Cifra> }) {
  if (c.llama === undefined) return <span className="font-semibold">{c.dato}</span>
  return <span className="inline-flex items-center gap-1 font-semibold"><Llamita viva={c.llama} />{c.dato}</span>
}

type PropsVista = { datos: Dias100; cols: Columna[]; filas: FilaDias100[]; orden: Orden; abiertos: ReadonlySet<number>; onAbrir: (idTec: number) => void; onOrden: (o: Orden) => void }

function Tabla({ datos, cols, filas, orden, abiertos, onAbrir, onOrden }: PropsVista) {
  const grupo = (titulo: string) => (
    <th scope="colgroup" colSpan={2} className="px-3 pb-1 text-center text-[11px] font-semibold text-azul-medio">
      <span className="block border-b border-borde-input pb-1">{titulo}</span>
    </th>
  )
  return (
    <div className="overflow-x-auto">
      <table aria-label="Resumen por técnico" className="w-full border-collapse">
        <thead>
          <tr>
            <td className="sticky left-0 bg-superficie" />
            {grupo('Racha')}
            {grupo('Días al 100 %')}
            {grupo('Porcentaje del día')}
          </tr>
          <tr>
            {cols.map((c) => {
              const dir = orden?.col === c.id ? orden.dir : null
              const siguiente = siguienteOrden(orden, c.id)
              return (
                <th key={c.id} scope="col" aria-sort={ariaOrden(dir)}
                  className={`px-3 py-1.5 align-bottom text-[11px] font-semibold whitespace-nowrap text-azul-gris ${c.id === 'nombre' ? 'sticky left-0 bg-superficie text-left' : 'text-right'}`}>
                  <CabeceraOrden direccion={dir} siguiente={siguiente?.dir ?? null} nombre={c.largo} onClick={() => onOrden(siguiente)}>{c.titulo}</CabeceraOrden>
                  {c.debajo && <span className="block font-normal">{c.debajo}</span>}
                </th>
              )
            })}
          </tr>
        </thead>
        <tbody>
          {filas.map((t) => {
            const abierto = abiertos.has(t.idTec)
            return (
              <Fragment key={t.idTec}>
                <tr className="border-t border-borde-input">
                  <td className="sticky left-0 bg-superficie px-3 py-2 text-left align-top">
                    <button type="button" aria-expanded={abierto} onClick={() => onAbrir(t.idTec)} className="text-left text-[13px] font-semibold whitespace-nowrap text-azul-medio">
                      <span aria-hidden="true" className="inline-block w-4 text-[11px]">{abierto ? '▼' : '▶'}</span>{t.nombre}
                    </button>
                    {!t.conObjetivo && <span className="block text-[11px] text-azul-gris">sin objetivo todavía</span>}
                  </td>
                  {cols.slice(1).map((c) => {
                    const v = cifra(t, c.id)
                    return (
                      <td key={c.id} className={CELDA}>
                        {v ? <Dato c={v} /> : <span className="text-azul-gris">—</span>}
                        {v?.debajo && <span className="block text-[11px] text-azul-gris">{v.debajo}</span>}
                      </td>
                    )
                  })}
                </tr>
                {abierto && (
                  <tr className="border-t border-borde-input bg-fondo-gestion">
                    <td colSpan={cols.length} className="px-4 pt-3 pb-4"><Desglose t={t} datos={datos} /></td>
                  </tr>
                )}
              </Fragment>
            )
          })}
        </tbody>
      </table>
    </div>
  )
}

function Tarjetas({ datos, cols, filas, orden, abiertos, onAbrir, onOrden }: PropsVista) {
  return (
    <>
      <div className="mb-2 flex items-center gap-2 text-[13px] text-azul-medio">
        <span aria-hidden="true" className="shrink-0">Ordenar por</span>
        <div className="min-w-0 flex-1">
          <ComboNavy
            aria-label="Ordenar por"
            ancho="full"
            grande
            textoVacio="Técnico"
            valor={orden?.col ?? 'nombre'}
            opciones={cols.map((c) => ({ valor: c.id, etiqueta: c.id === 'nombre' ? 'Técnico, de la A a la Z' : `${c.largo}, de más a menos`, etiquetaBoton: c.largo }))}
            onChange={(v) => onOrden(v === 'nombre' ? null : { col: v as IdColumna, dir: 'desc' })}
          />
        </div>
      </div>
      {filas.map((t) => {
        const abierto = abiertos.has(t.idTec)
        return (
          <article key={t.idTec} aria-label={t.nombre} className="border-t border-borde-input py-2 text-azul-medio">
            <button type="button" aria-expanded={abierto} onClick={() => onAbrir(t.idTec)} className="flex min-h-11 w-full items-center text-left text-[14px] font-semibold">
              <span aria-hidden="true" className="w-5 shrink-0 text-[11px]">{abierto ? '▼' : '▶'}</span>{t.nombre}
            </button>
            {!t.conObjetivo && <p className="text-[11px] text-azul-gris">sin objetivo todavía</p>}
            {conDatos(t) && (
              <dl className="grid grid-cols-2 gap-x-3 gap-y-2 pb-1">
                {cols.slice(1).map((c) => {
                  const v = cifra(t, c.id)
                  return (
                    <div key={c.id} className="min-w-0">
                      <dt className="text-[11px] text-azul-gris">{c.largo}</dt>
                      <dd className="text-[13px] tabular-nums">
                        {v ? <Dato c={v} /> : '—'}
                        {v?.debajo && <span className="text-[11px] text-azul-gris">{' '}{v.debajo}</span>}
                      </dd>
                    </div>
                  )
                })}
              </dl>
            )}
            {abierto && <div className="mt-1 rounded-[10px] bg-fondo-gestion p-2"><Desglose t={t} datos={datos} /></div>}
          </article>
        )
      })}
    </>
  )
}

/** Resumen por técnico de «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §7): tabla que se ordena por cada columna y se despliega; en
 *  el móvil, una tarjeta por técnico. */
export function Resumen({ datos }: { datos: Dias100 }) {
  const movil = useEsMovil()
  const [orden, setOrden] = useState<Orden>(null)
  const [abiertos, setAbiertos] = useState<ReadonlySet<number>>(new Set())
  const cols = columnas(datos)
  const alternar = (idTec: number) => setAbiertos((antes) => {
    const nuevo = new Set(antes)
    if (!nuevo.delete(idTec)) nuevo.add(idTec)
    return nuevo
  })
  const vista: PropsVista = { datos, cols, filas: ordenar(datos.tecnicos, cols, orden), orden, abiertos, onAbrir: alternar, onOrden: setOrden }
  return (
    <section className="rounded-xl bg-superficie p-3 shadow-sm md:p-4">
      <div className="mb-2 flex flex-wrap items-baseline gap-x-3">
        <h2 className="text-[14px] font-bold text-azul-medio">Resumen por técnico</h2>
        {datos.desde === null && <span className="text-[12px] text-azul-gris">Se llenará a partir de mañana</span>}
      </div>
      {movil ? <Tarjetas {...vista} /> : <Tabla {...vista} />}
    </section>
  )
}
```

- [ ] **Step 14: Ver que pasa**

La orden del Step 12. Se espera: PASS, 7 pruebas.

- [ ] **Step 15: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/Resumen.tsx src/modules/estadisticas/rendimiento/dias100/Resumen.test.tsx
git commit -m "feat(rendimiento): resumen por técnico de «Días al 100 %», con tarjetas en el móvil" -- src/modules/estadisticas/rendimiento/dias100/Resumen.tsx src/modules/estadisticas/rendimiento/dias100/Resumen.test.tsx
```

- [ ] **Step 16: Pruebas de la pestaña y de la página (fallan)**

Crea `src/modules/estadisticas/rendimiento/dias100/TabDias100.test.tsx`:

```tsx
import { fireEvent, screen, waitFor } from '@testing-library/react'
import { HttpResponse, http } from 'msw'
import { beforeEach, describe, expect, it, vi } from 'vitest'
import type { Dias100 } from '@/shared/api/client'
import { renderConProviders, SESION_RENDIMIENTO } from '@/test/render'
import { server } from '@/test/server'
import { TabDias100 } from './TabDias100'
import { DATOS_100 } from './test/datos100'

// El calendario tiene sus pruebas: aquí solo importa qué recibe y qué pide.
vi.mock('./Calendario', () => ({
  Calendario: ({ datos, onMes, cargando }: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }) => (
    <div data-testid="calendario" data-mes={datos.mes} data-cargando={cargando}>
      <button type="button" onClick={() => onMes('2026-11')}>ir a noviembre</button>
      <button type="button" onClick={() => onMes('2026-12')}>ir a diciembre</button>
    </div>
  ),
}))

let pedidos: (string | null)[]
const servir = (mesMalo?: string) => http.get('*/api/rendimiento/dias-100', ({ request }) => {
  const mes = new URL(request.url).searchParams.get('mes')
  pedidos.push(mes)
  if (mes !== null && mes === mesMalo) return HttpResponse.json({ mensaje: 'Mes fuera del histórico.' }, { status: 422 })
  return HttpResponse.json({ ...DATOS_100, mes: mes ?? DATOS_100.mesActual })
})

describe('pestaña Días al 100 %', () => {
  beforeEach(() => { pedidos = [] })

  it('pide el mes actual sin decir cuál y pinta el resumen y el calendario', async () => {
    server.use(servir())
    renderConProviders(<TabDias100 />, { sesion: SESION_RENDIMIENTO })
    expect(screen.getByText('Cargando…')).toBeInTheDocument()
    expect(await screen.findByRole('table', { name: 'Resumen por técnico' })).toBeInTheDocument()
    expect(screen.getByTestId('calendario')).toHaveAttribute('data-mes', '2026-12')
    expect(screen.getByTestId('calendario')).toHaveAttribute('data-cargando', 'false')
    expect(pedidos).toEqual([null])
  })
  it('cambiar de mes solo cambia el calendario, que mientras tanto enseña el que había', async () => {
    server.use(servir())
    renderConProviders(<TabDias100 />, { sesion: SESION_RENDIMIENTO })
    fireEvent.click(await screen.findByText('ir a noviembre'))
    expect(screen.getByTestId('calendario')).toHaveAttribute('data-cargando', 'true')
    expect(screen.getByTestId('calendario')).toHaveAttribute('data-mes', '2026-12')
    await waitFor(() => expect(screen.getByTestId('calendario')).toHaveAttribute('data-mes', '2026-11'))
    expect(screen.getByTestId('calendario')).toHaveAttribute('data-cargando', 'false')
    expect(screen.getByRole('table', { name: 'Resumen por técnico' })).toBeInTheDocument()
    expect(pedidos).toEqual([null, '2026-11'])
    fireEvent.click(screen.getByText('ir a diciembre'))
    await waitFor(() => expect(screen.getByTestId('calendario')).toHaveAttribute('data-mes', '2026-12'))
    expect(pedidos).not.toContain('2026-12')
  })
  it('si un mes falla, se queda el actual y se puede volver a pedir', async () => {
    server.use(servir('2026-11'))
    renderConProviders(<TabDias100 />, { sesion: SESION_RENDIMIENTO })
    fireEvent.click(await screen.findByText('ir a noviembre'))
    await waitFor(() => expect(screen.getByTestId('calendario')).toHaveAttribute('data-cargando', 'false'))
    expect(screen.getByTestId('calendario')).toHaveAttribute('data-mes', '2026-12')
    server.use(servir())
    fireEvent.click(screen.getByText('ir a noviembre'))
    await waitFor(() => expect(screen.getByTestId('calendario')).toHaveAttribute('data-mes', '2026-11'))
    expect(pedidos).toEqual([null, '2026-11', '2026-11'])
  })
  it('si no se puede cargar, lo dice', async () => {
    server.use(http.get('*/api/rendimiento/dias-100', () => HttpResponse.json({ mensaje: 'fallo' }, { status: 500 })))
    renderConProviders(<TabDias100 />, { sesion: SESION_RENDIMIENTO })
    expect(await screen.findByText('No se pudieron cargar los días al 100 %.')).toBeInTheDocument()
  })
})
```

En `src/modules/estadisticas/rendimiento/RendimientoPage.test.tsx`, cuatro cambios:

1. Detrás de `import { RendimientoPage } from './RendimientoPage'`:

```tsx
import { DATOS_100, PRIMER_DIA } from './dias100/test/datos100'

// El calendario tiene sus propias pruebas.
vi.mock('./dias100/Calendario', () => ({ Calendario: () => null }))
```

2. Dentro del `server.use(` del `beforeEach`, como primera línea:

```tsx
      http.get('*/api/rendimiento/dias-100', () => HttpResponse.json(DATOS_100)),
```

3. En la primera prueba, el título y la lista de pestañas:

```tsx
  it('cuatro pestañas; «Técnicos» por defecto y la elegida en la URL', async () => {
```

```tsx
    expect(tabs.map((t) => t.textContent)).toEqual(['Técnicos', 'Días al 100 %', 'Puntos', 'Objetivos'])
```

4. Antes de `it('el botón «Carga técnicos» abre el panel flotante'…`, dos pruebas:

```tsx
  it('«Días al 100 %»: su pestaña y hasta qué día llegan los datos', async () => {
    const user = userEvent.setup()
    renderConProviders(<RendimientoPage />, { sesion: SESION_RENDIMIENTO, ruta: '/estadisticas/rendimiento' })
    await user.click(screen.getByRole('tab', { name: 'Días al 100 %' }))
    expect(screen.getByRole('tab', { name: 'Días al 100 %' })).toHaveAttribute('aria-selected', 'true')
    expect(await screen.findByRole('table', { name: 'Resumen por técnico' })).toBeInTheDocument()
    expect(screen.getByText('Datos hasta ayer, 28/12')).toBeInTheDocument()
  })
  it('«Días al 100 %» el día que empieza el histórico', async () => {
    server.use(http.get('*/api/rendimiento/dias-100', () => HttpResponse.json(PRIMER_DIA)))
    renderConProviders(<RendimientoPage />, { sesion: SESION_RENDIMIENTO, ruta: '/estadisticas/rendimiento?pestana=dias-100', patron: '/estadisticas/rendimiento' })
    expect(await screen.findByText('Hoy, 29/12/2026, es el primer día')).toBeInTheDocument()
    expect(screen.getByText('Se llenará a partir de mañana')).toBeInTheDocument()
  })
```

- [ ] **Step 17: Ver que fallan**

W5 crea `Calendario.tsx` en su primer paso. Sin ese fichero, Vite no resuelve el import ni con el simulado: espera a que exista.

```bash
cd C:/Users/dev/Documents/wt/web-progreso
until [ -f src/modules/estadisticas/rendimiento/dias100/Calendario.tsx ]; do sleep 5; done
VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/TabDias100.test.tsx src/modules/estadisticas/rendimiento/RendimientoPage.test.tsx
```

Se espera: FAIL. `TabDias100.test.tsx` no resuelve `./TabDias100`; en `RendimientoPage.test.tsx` fallan las cuatro pestañas y las dos nuevas.

- [ ] **Step 18: La consulta, la pestaña y la página**

En `src/modules/estadisticas/rendimiento/api.ts`, cambia las dos primeras líneas por:

```ts
import { keepPreviousData, useMutation, useQuery, useQueryClient } from '@tanstack/react-query'
import { api, type CambioValor, type Calculo, type Dias100, type FilaEstimacionVista, type ObjetivosRendimiento, type PreviaObjetivo, type TablaPuntos, type VistaTecnicos } from '@/shared/api/client'
```

y añade detrás de `useEstimacion`:

```ts
/** «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §5.2). `mes`: el del calendario («2026-11»); null = el actual. Mientras llega otro mes
 *  se queda el que había. */
export function useDias100(mes: string | null, { enabled = true }: { enabled?: boolean } = {}) {
  return useQuery({
    queryKey: [...CLAVE_RENDIMIENTO, 'dias-100', mes],
    enabled,
    placeholderData: keepPreviousData,
    queryFn: () => leer<Dias100>(api.GET('/api/rendimiento/dias-100', { params: { query: mes === null ? {} : { mes } } })),
  })
}
```

Crea `src/modules/estadisticas/rendimiento/dias100/TabDias100.tsx`:

```tsx
import { useState } from 'react'
import { useDias100 } from '../api'
import { Calendario } from './Calendario'
import { Resumen } from './Resumen'
import './dias100.css'

/** Pestaña «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §7). El resumen sale siempre de la consulta del mes actual; el calendario,
 *  del mes elegido: si ese falla, el resumen sigue y el calendario vuelve al actual. */
export function TabDias100() {
  const [mes, setMes] = useState<string | null>(null)
  const actual = useDias100(null)
  const elegido = useDias100(mes)
  if (!actual.data) {
    return actual.isError
      ? <p role="alert" className="text-[13px] text-texto-error">No se pudieron cargar los días al 100 %.</p>
      : <p className="text-[13px] text-azul-gris">Cargando…</p>
  }
  const { mesActual } = actual.data
  const elegir = (m: string) => {
    // El mismo mes solo se vuelve a elegir si falló.
    if (m === mes) void elegido.refetch()
    else setMes(m === mesActual ? null : m)
  }
  return (
    <div className="d100 flex flex-col gap-4">
      <Resumen datos={actual.data} />
      <Calendario datos={elegido.data ?? actual.data} onMes={elegir} cargando={elegido.isPlaceholderData} />
    </div>
  )
}
```

En `src/modules/estadisticas/rendimiento/RendimientoPage.tsx`:

1. Imports y pestañas (líneas 1-13):

```tsx
import { useSearchParams } from 'react-router'
import { abrirPanelCarga } from '@/shared/lib/panelCarga'
import { useDias100, useVistaTecnicos } from './api'
import { dma, masDias } from './dias100/dias100'
import { TabDias100 } from './dias100/TabDias100'
import { TabObjetivos } from './TabObjetivos'
import { TabPuntos } from './TabPuntos'
import { TabTecnicos } from './TabTecnicos'

const PESTANAS = [
  { id: 'tecnicos', etiqueta: 'Técnicos' },
  { id: 'dias-100', etiqueta: 'Días al 100 %' },
  { id: 'puntos', etiqueta: 'Puntos' },
  { id: 'objetivos', etiqueta: 'Objetivos' },
] as const
type IdPestana = (typeof PESTANAS)[number]['id']
```

2. En el comentario de `RendimientoPage` (línea 21), «tres pestañas» pasa a «cuatro pestañas».

3. Detrás de `const vista = useVistaTecnicos()`:

```tsx
  const dias = useDias100(null, { enabled: actual === 'dias-100' }).data
```

4. Detrás de la línea del `<p>` de «Datos hasta ayer» de Técnicos (línea 36):

```tsx
            {actual === 'dias-100' && dias && (
              <p className="text-[12px] text-azul-gris">
                {dias.desde === null ? `Hoy, ${dma(dias.hoy)}, es el primer día` : `Datos hasta ayer, ${diaMes(masDias(dias.hoy, -1))}`}
              </p>
            )}
```

5. En el `<section>`, entre `TabTecnicos` y `TabPuntos`:

```tsx
        {actual === 'dias-100' && <TabDias100 />}
```

- [ ] **Step 19: Ver que pasa**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
T=C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/dias100.test.ts src/modules/estadisticas/rendimiento/dias100/Desglose.test.tsx src/modules/estadisticas/rendimiento/dias100/Resumen.test.tsx src/modules/estadisticas/rendimiento/dias100/TabDias100.test.tsx src/modules/estadisticas/rendimiento/RendimientoPage.test.tsx
bash $T/turno.sh web npx tsc -p tsconfig.app.json --noEmit > $T/tsc-w4.txt 2>&1; tail -3 $T/tsc-w4.txt; grep -E "estadisticas/rendimiento/" $T/tsc-w4.txt
npx eslint src/modules/estadisticas/rendimiento
```

Se espera: PASS en los cinco ficheros. `tsc`: ningún error en `estadisticas/rendimiento/` (puede haberlos en ficheros de otras tareas a medias).
`eslint`: sin errores.

- [ ] **Step 20: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/TabDias100.tsx src/modules/estadisticas/rendimiento/dias100/TabDias100.test.tsx src/modules/estadisticas/rendimiento/api.ts src/modules/estadisticas/rendimiento/RendimientoPage.tsx src/modules/estadisticas/rendimiento/RendimientoPage.test.tsx
git commit -m "feat(rendimiento): pestaña «Días al 100 %» en Carga por puntos" -- src/modules/estadisticas/rendimiento/dias100/TabDias100.tsx src/modules/estadisticas/rendimiento/dias100/TabDias100.test.tsx src/modules/estadisticas/rendimiento/api.ts src/modules/estadisticas/rendimiento/RendimientoPage.tsx src/modules/estadisticas/rendimiento/RendimientoPage.test.tsx
```

---

### Task W5: «Días al 100 %»: el calendario

Trabaja en **W** = `C:/Users/dev/Documents/wt/web-progreso`. **T** = `C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso`.
Spec: `C:/Users/dev/Documents/wt/docs-progreso/docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md` (§4, §5.2 y §7). Prototipo:
`C:/Users/dev/Documents/wt/docs-progreso/docs/superpowers/specs/assets/2026-12-29-dias-al-100-prototipo.html` (la tarjeta «Calendario»).

W4 hace a la vez el resto de la pestaña y usa este componente por su firma. No importes nada de `dias100/dias100.ts` ni de `dias100.css`: son
suyos y pueden no existir todavía.

**Files:**
- Create: `src/modules/estadisticas/rendimiento/dias100/Calendario.tsx`
- Create: `src/modules/estadisticas/rendimiento/dias100/mesCalendario.ts`
- Create: `src/modules/estadisticas/rendimiento/dias100/calendario.css`
- Test: `src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts`, `src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx`

> **Aviso:** la lógica va en `mesCalendario.ts`, no en `calendario.ts`: en Windows chocaría con `Calendario.tsx`. Se importan sin extensión.

**Interfaces:**
- Consumes: `Dias100`, `FilaDias100`, `DiaDias100` de `@/shared/api/client`; `diaSemana` (0 = domingo), `fechaLarga` («martes 22 de diciembre») y
  `mayus` de `modules/estadisticas/formato.ts`; `Popover`, `PopoverAnchor` y `PopoverContent` de `@/shared/ui/popover`; `cn` de `@/shared/lib/utils`.
- Produces: `export function Calendario(p: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }): JSX.Element`. `datos.mes` es el
  mes que pinta; `onMes` recibe el mes pedido («2026-11»; para volver al actual, `datos.mesActual`); `cargando`: `datos` es aún el mes de antes.

> **Aviso:** la burbuja del prototipo dice los puntos del día, el objetivo y el nombre del festivo. El contrato no los trae: aquí sale el
> porcentaje, lo que pasó y lo que hizo con la racha. Tampoco van «Se cuenta mañana, con el día cerrado.» ni «Desliza el calendario…» (D14).

> **Aviso:** el total de la derecha cuenta como «Días medidos» del spec §5.2 (laborables con foto, sin ausencia y con objetivo), así que los
> días terminados con poca carga entran en el «de N». En el prototipo no entraban. Así cuadra con el resumen, que viene del servidor.

- [x] **Step 1: El componente vacío, para que W4 pueda importarlo** (hecho por el coordinador; empieza por el Step 2)

Crea `src/modules/estadisticas/rendimiento/dias100/Calendario.tsx`:

```tsx
import type { Dias100 } from '@/shared/api/client'

export function Calendario({ datos }: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }) {
  return <section aria-label="Calendario" data-mes={datos.mes} />
}
```

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/Calendario.tsx
git commit -m "feat(rendimiento): hueco del calendario de «Días al 100 %»" -- src/modules/estadisticas/rendimiento/dias100/Calendario.tsx
```

- [ ] **Step 2: Prueba de la lógica pura (falla)**

Crea `src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import type { Dias100, DiaDias100, FilaDias100 } from '@/shared/api/client'
import { casilla, cuenta, diaDe, diasDelMes, etiqueta, explicacion, mesMas, mover, raya, tramoPct, van } from './mesCalendario'

const dia = (fecha: string, resultado: DiaDias100['resultado'], pct: number | null = null): DiaDias100 => ({ fecha, resultado, pct })
const tecnico = (cambios: Partial<FilaDias100>): FilaDias100 => ({
  idTec: 1, nombre: 'Técnico A', conObjetivo: true, jornadas: 100, racha: null, ultimoCorte: null, mejorRacha: null,
  esteMes: { al100: 0, medidos: 0 }, mesAnterior: { al100: 0, medidos: 0 }, mediaMes: null, mejorDia: null, rachas: [], meses: [], dias: [], ...cambios,
})
/** Una racha que viene de noviembre y se corta el 3, y otra en curso desde el 22. */
const A = tecnico({
  rachas: [
    { desde: '2026-12-22', hasta: '2026-12-28', dias: 4, corte: null, pctCorte: null },
    { desde: '2026-11-26', hasta: '2026-12-02', dias: 5, corte: '2026-12-03', pctCorte: 87 },
  ],
  dias: [
    dia('2026-12-01', 'SUMA', 104), dia('2026-12-02', 'SUMA', 121), dia('2026-12-03', 'CORTA', 87), dia('2026-12-04', 'TERMINADO', 78),
    dia('2026-12-07', 'CORTA', 64), dia('2026-12-08', 'FESTIVO'), dia('2026-12-09', 'NO_VINO'), dia('2026-12-22', 'SUMA', 107),
    dia('2026-12-23', 'SUMA', 155), dia('2026-12-24', 'SUMA', 100), dia('2026-12-25', 'FESTIVO'), dia('2026-12-28', 'SUMA', 118),
  ],
})
const DATOS: Dias100 = {
  hoy: '2026-12-29', desde: '2026-11-16', mes: '2026-12', mesActual: '2026-12', jornadasTramo: 20, festivos: ['2026-12-08', '2026-12-25'], tecnicos: [A],
}
const explica = (iso: string, t = A, d = DATOS) => explicacion(t, iso, diaDe(d, t, iso)!)

describe('calendario: el mes', () => {
  it('los días del mes, también en febrero, y el paso de un año a otro', () => {
    expect(diasDelMes('2026-12')).toHaveLength(31)
    expect(diasDelMes('2027-02').at(-1)).toBe('2027-02-28')
    expect(diasDelMes('2028-02').at(-1)).toBe('2028-02-29')
    expect(mesMas('2026-12', 1)).toBe('2027-01')
    expect(mesMas('2027-01', -1)).toBe('2026-12')
  })
  it('qué días enseñan algo: ni los futuros, ni los de antes del histórico, ni un hoy de fin de semana o festivo', () => {
    expect(diaDe(DATOS, A, '2026-12-28')).toEqual(dia('2026-12-28', 'SUMA', 118))
    expect(diaDe(DATOS, A, '2026-12-29')).toBe('hoy')
    expect(diaDe(DATOS, A, '2026-12-30')).toBeNull()
    expect(diaDe(DATOS, A, '2026-12-10')).toBeNull()
    expect(diaDe({ ...DATOS, desde: '2026-12-03' }, A, '2026-12-02')).toBeNull()
    expect(diaDe({ ...DATOS, desde: null }, A, '2026-12-28')).toBeNull()
    expect(diaDe({ ...DATOS, hoy: '2026-12-26' }, A, '2026-12-26')).toBeNull()
    expect(diaDe({ ...DATOS, hoy: '2026-12-25' }, A, '2026-12-25')).toBeNull()
  })
  it('días al 100 % y medidos: los terminados cuentan como medidos', () => {
    expect(cuenta(A)).toEqual({ al100: 6, medidos: 9 })
    expect(cuenta(tecnico({}))).toEqual({ al100: 0, medidos: 0 })
  })
})

describe('calendario: cada cuadro', () => {
  it.each([[0, 't0'], [69, 't0'], [70, 't70'], [89, 't70'], [90, 't90'], [99, 't90'], [100, 't100'], [119, 't100'], [120, 't120'], [149, 't120'], [150, 't150']])('%i %% → %s', (pct, clase) => {
    expect(tramoPct(pct)).toBe(clase)
  })
  it('el resultado manda sobre el porcentaje', () => {
    expect(casilla(dia('2026-12-03', 'CORTA', 87))).toEqual({ clase: 't70', texto: '87' })
    expect(casilla(dia('2026-12-04', 'TERMINADO', 78))).toEqual({ clase: 'terminado', texto: '✓78' })
    expect(casilla(dia('2026-12-09', 'NO_VINO', 40))).toEqual({ clase: 'ausencia', texto: '–' })
    expect(casilla(dia('2026-12-08', 'FESTIVO'))).toEqual({ clase: 'festivo', texto: 'F' })
    expect(casilla(dia('2026-12-09', 'SIN_OBJETIVO', 60))).toEqual({ clase: 'sinobjetivo', texto: '○' })
    expect(casilla(dia('2026-12-09', 'SIN_FOTO'))).toEqual({ clase: 'sinfoto', texto: '·' })
    expect(casilla(dia('2026-12-09', 'NO_LABORABLE'))).toEqual({ clase: 'nolaborable', texto: '' })
    expect(casilla('hoy')).toEqual({ clase: 'hoy', texto: 'hoy' })
  })
  it('la raya de las rachas de dos días o más, con sus puntas', () => {
    expect(raya(A, '2026-12-22')).toEqual({ inicio: true, fin: false })
    expect(raya(A, '2026-12-26')).toEqual({ inicio: false, fin: false })
    expect(raya(A, '2026-12-28')).toEqual({ inicio: false, fin: true })
    expect(raya(A, '2026-12-01')).toEqual({ inicio: false, fin: false })
    expect(raya(A, '2026-12-03')).toBeNull()
    const suelta = tecnico({ rachas: [{ desde: '2026-12-22', hasta: '2026-12-22', dias: 1, corte: null, pctCorte: null }] })
    expect(raya(suelta, '2026-12-22')).toBeNull()
  })
})

describe('calendario: qué pasó ese día', () => {
  it('cuántos van de la racha, aunque venga del mes anterior', () => {
    expect(van(A, '2026-12-01')).toBe(4)
    expect(van(A, '2026-12-02')).toBe(5)
    expect(van(A, '2026-12-22')).toBe(1)
    expect(van(A, '2026-12-28')).toBe(4)
  })
  it('si la racha empieza antes del mes y acaba después, no se sabe por cuál va', () => {
    const larga = tecnico({ rachas: [{ desde: '2026-11-26', hasta: '2027-01-08', dias: 28, corte: null, pctCorte: null }], dias: [dia('2026-12-22', 'SUMA', 107)] })
    expect(van(larga, '2026-12-22')).toBeNull()
    expect(explica('2026-12-22', larga).racha).toBe('Suma a la racha')
  })
  it('textos de cada resultado', () => {
    expect(explica('2026-12-03')).toEqual({ fecha: 'Jueves 3 de diciembre', cifra: '87 %', sub: 'de su objetivo', detalle: 'Le quedaba trabajo', racha: 'Corta una racha de 5 días' })
    expect(explica('2026-12-07').racha).toBe('No había racha que cortar')
    expect(explica('2026-12-22').racha).toBe('Empieza una racha')
    expect(explica('2026-12-23').racha).toBe('Suma a la racha: van 2 días')
    expect(explica('2026-12-04')).toEqual({ fecha: 'Viernes 4 de diciembre', cifra: '78 %', sub: 'de su objetivo', detalle: 'Tenía poca carga y la terminó toda', racha: 'Ni suma ni rompe la racha' })
    expect(explica('2026-12-08').cifra).toBe('Festivo')
    expect(explica('2026-12-09').cifra).toBe('No vino')
    expect(explica('2026-12-29')).toEqual({ fecha: 'Martes 29 de diciembre', cifra: 'En curso', sub: '', detalle: '', racha: '' })
    expect(explicacion(A, '2026-12-26', dia('2026-12-26', 'NO_LABORABLE')).cifra).toBe('Fin de semana')
    expect(explicacion(A, '2026-12-10', dia('2026-12-10', 'NO_LABORABLE')).cifra).toBe('No trabaja')
    expect(explicacion(A, '2026-12-10', dia('2026-12-10', 'SIN_OBJETIVO', 60))).toMatchObject({ cifra: 'Sin objetivo', racha: 'Todavía no cuenta' })
    expect(explicacion(A, '2026-12-10', dia('2026-12-10', 'SIN_FOTO')).cifra).toBe('Sin datos')
  })
  it('lo mismo, seguido, para el lector de pantalla', () => {
    expect(etiqueta('Técnico A', explica('2026-12-03'))).toBe('Técnico A, Jueves 3 de diciembre: 87 % de su objetivo. Le quedaba trabajo. Corta una racha de 5 días')
    expect(etiqueta('Técnico A', explica('2026-12-29'))).toBe('Técnico A, Martes 29 de diciembre: En curso')
  })
})

describe('calendario: moverse con las teclas', () => {
  const FILAS = [{ idTec: 1, isos: ['2026-12-01', '2026-12-02', '2026-12-04'] }, { idTec: 2, isos: [] }, { idTec: 3, isos: ['2026-12-02', '2026-12-04'] }]
  const desde = (idTec: number, d: string, tecla: string) => mover(FILAS, { idTec, iso: `2026-12-${d}` }, tecla)
  it('por la fila salta los días vacíos y por la columna, a quien no tiene ese día', () => {
    expect(desde(1, '02', 'ArrowRight')).toEqual({ idTec: 1, iso: '2026-12-04' })
    expect(desde(1, '02', 'ArrowLeft')).toEqual({ idTec: 1, iso: '2026-12-01' })
    expect(desde(1, '02', 'Home')).toEqual({ idTec: 1, iso: '2026-12-01' })
    expect(desde(1, '02', 'End')).toEqual({ idTec: 1, iso: '2026-12-04' })
    expect(desde(1, '02', 'ArrowDown')).toEqual({ idTec: 3, iso: '2026-12-02' })
    expect(desde(3, '02', 'ArrowUp')).toEqual({ idTec: 1, iso: '2026-12-02' })
  })
  it('en el borde no se mueve', () => {
    expect(desde(1, '01', 'ArrowLeft')).toBeNull()
    expect(desde(1, '04', 'ArrowRight')).toBeNull()
    expect(desde(1, '01', 'ArrowDown')).toBeNull()
    expect(desde(1, '01', 'ArrowUp')).toBeNull()
  })
})
```

- [ ] **Step 3: Ver que falla**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts
```

Se espera: FAIL, no se puede resolver `./mesCalendario`.

- [ ] **Step 4: La lógica pura**

Crea `src/modules/estadisticas/rendimiento/dias100/mesCalendario.ts`:

```ts
import type { Dias100, DiaDias100, FilaDias100 } from '@/shared/api/client'
import { diaSemana, fechaLarga, mayus } from '../../formato'

/** El calendario de «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §7), sin React. Fechas «2026-12-28», meses «2026-12». */

const MES = new Intl.DateTimeFormat('es-ES', { month: 'long', timeZone: 'UTC' })
export const nombreMes = (mes: string) => MES.format(new Date(`${mes}-01T00:00:00Z`))

export function mesMas(mes: string, n: number): string {
  const [a, m] = mes.split('-').map(Number)
  return new Date(Date.UTC(a, m - 1 + n, 1)).toISOString().slice(0, 7)
}

export function diasDelMes(mes: string): string[] {
  const [a, m] = mes.split('-').map(Number)
  const ultimo = new Date(Date.UTC(a, m, 0)).getUTCDate()
  return Array.from({ length: ultimo }, (_, i) => `${mes}-${String(i + 1).padStart(2, '0')}`)
}

export const esFinde = (iso: string) => diaSemana(iso) === 0 || diaSemana(iso) === 6
export const letraDia = (iso: string) => 'DLMXJVS'[diaSemana(iso)]

/** Lo que enseña un técnico un día: su resultado, «hoy» o nada (futuro, antes del histórico, sin dato). */
export type DiaVisto = DiaDias100 | 'hoy'
export function diaDe(datos: Dias100, t: FilaDias100, iso: string): DiaVisto | null {
  if (iso === datos.hoy) return esFinde(iso) || datos.festivos.includes(iso) ? null : 'hoy'
  if (iso > datos.hoy || datos.desde === null || iso < datos.desde) return null
  return t.dias.find((d) => d.fecha === iso) ?? null
}

/** Días al 100 % y días medidos del mes que se ve: la misma cuenta que la del servidor para el resumen. */
export function cuenta(t: FilaDias100): { al100: number; medidos: number } {
  const al100 = t.dias.filter((d) => d.resultado === 'SUMA').length
  return { al100, medidos: al100 + t.dias.filter((d) => d.resultado === 'CORTA' || d.resultado === 'TERMINADO').length }
}

export function tramoPct(pct: number): string {
  return pct < 70 ? 't0' : pct < 90 ? 't70' : pct < 100 ? 't90' : pct < 120 ? 't100' : pct < 150 ? 't120' : 't150'
}

/** El color (clase de calendario.css) y el texto del cuadro. */
export function casilla(d: DiaVisto): { clase: string; texto: string } {
  if (d === 'hoy') return { clase: 'hoy', texto: 'hoy' }
  switch (d.resultado) {
    case 'SUMA':
    case 'CORTA': return { clase: tramoPct(d.pct ?? 0), texto: String(d.pct ?? 0) }
    case 'TERMINADO': return { clase: 'terminado', texto: `✓${d.pct ?? 0}` }
    case 'NO_VINO': return { clase: 'ausencia', texto: '–' }
    case 'FESTIVO': return { clase: 'festivo', texto: 'F' }
    case 'SIN_OBJETIVO': return { clase: 'sinobjetivo', texto: '○' }
    case 'SIN_FOTO': return { clase: 'sinfoto', texto: '·' }
    case 'NO_LABORABLE': return { clase: 'nolaborable', texto: '' }
  }
}

const rachaEn = (t: FilaDias100, iso: string) => t.rachas.find((r) => iso >= r.desde && iso <= r.hasta)

/** La raya de debajo: solo las rachas de dos días o más. Pasa por encima de los días que ni suman ni rompen. */
export function raya(t: FilaDias100, iso: string): { inicio: boolean; fin: boolean } | null {
  const r = rachaEn(t, iso)
  return r && r.dias > 1 ? { inicio: iso === r.desde, fin: iso === r.hasta } : null
}

/** Por qué día de la racha iba. Solo se tienen los días de un mes: se cuenta desde su principio o desde su final, el que caiga en él;
 *  null si no cae ninguno. */
export function van(t: FilaDias100, iso: string): number | null {
  const r = rachaEn(t, iso)
  if (!r) return null
  const mes = iso.slice(0, 7)
  const suman = t.dias.filter((d) => d.resultado === 'SUMA' && d.fecha >= r.desde && d.fecha <= r.hasta)
  if (r.desde.startsWith(mes)) return suman.filter((d) => d.fecha <= iso).length
  if (r.hasta.startsWith(mes)) return r.dias - suman.filter((d) => d.fecha > iso).length
  return null
}

const dias = (n: number) => `${n} ${n === 1 ? 'día' : 'días'}`

/** Lo que dice la burbuja de un día. */
export type Explicacion = { fecha: string; cifra: string; sub: string; detalle: string; racha: string }
export function explicacion(t: FilaDias100, iso: string, d: DiaVisto): Explicacion {
  const fecha = mayus(fechaLarga(iso))
  const neutro = (cifra: string, racha = 'Ni suma ni rompe la racha'): Explicacion => ({ fecha, cifra, sub: '', detalle: '', racha })
  if (d === 'hoy') return neutro('En curso', '')
  const medido = (detalle: string, racha: string): Explicacion => ({ fecha, cifra: `${d.pct ?? 0} %`, sub: 'de su objetivo', detalle, racha })
  switch (d.resultado) {
    case 'SUMA': {
      const n = van(t, iso)
      return medido('', n === 1 ? 'Empieza una racha' : n === null ? 'Suma a la racha' : `Suma a la racha: van ${dias(n)}`)
    }
    case 'CORTA': {
      const cortada = t.rachas.find((r) => r.corte === iso)
      return medido('Le quedaba trabajo', cortada ? `Corta una racha de ${dias(cortada.dias)}` : 'No había racha que cortar')
    }
    case 'TERMINADO': return medido('Tenía poca carga y la terminó toda', 'Ni suma ni rompe la racha')
    case 'NO_VINO': return neutro('No vino')
    case 'FESTIVO': return neutro('Festivo')
    case 'NO_LABORABLE': return neutro(esFinde(iso) ? 'Fin de semana' : 'No trabaja')
    case 'SIN_OBJETIVO': return neutro('Sin objetivo', 'Todavía no cuenta')
    case 'SIN_FOTO': return neutro('Sin datos')
  }
}

/** Lo de la burbuja, seguido, como nombre del cuadro para el lector de pantalla. */
export function etiqueta(nombre: string, e: Explicacion): string {
  return [`${nombre}, ${e.fecha}: ${e.cifra}${e.sub && ` ${e.sub}`}`, e.detalle, e.racha].filter(Boolean).join('. ')
}

// ── teclado ──

export type Celda = { idTec: number; iso: string }
/** Por técnico, en el orden de la pantalla, los días que enseñan algo. */
export type FilaRejilla = { idTec: number; isos: string[] }
export const TECLAS: ReadonlySet<string> = new Set(['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown', 'Home', 'End'])

export const mismaCelda = (a: Celda | null, b: Celda | null) => a !== null && b !== null && a.idTec === b.idTec && a.iso === b.iso
/** La celda, si sigue en lo que se ve; si no, null (cambió el mes o la lista). */
export const vigente = (filas: readonly FilaRejilla[], c: Celda | null) =>
  c !== null && filas.some((f) => f.idTec === c.idTec && f.isos.includes(c.iso)) ? c : null

/** Dónde entra el tabulador: donde se quedó o, si no, el último día del primero que tenga alguno. */
export function parada(filas: readonly FilaRejilla[], ultima: Celda | null): Celda | null {
  const sigue = vigente(filas, ultima)
  if (sigue) return sigue
  const fila = filas.find((f) => f.isos.length > 0)
  return fila ? { idTec: fila.idTec, iso: fila.isos[fila.isos.length - 1] } : null
}

/** A qué celda lleva la tecla; null si no hay más por ese lado. */
export function mover(filas: readonly FilaRejilla[], de: Celda, tecla: string): Celda | null {
  const j = filas.findIndex((f) => f.idTec === de.idTec)
  if (j < 0) return null
  const { isos } = filas[j]
  const i = isos.indexOf(de.iso)
  const enFila = (k: number): Celda | null => (k >= 0 && k < isos.length ? { idTec: de.idTec, iso: isos[k] } : null)
  const enColumna = (paso: 1 | -1): Celda | null => {
    for (let k = j + paso; k >= 0 && k < filas.length; k += paso) {
      if (filas[k].isos.includes(de.iso)) return { idTec: filas[k].idTec, iso: de.iso }
    }
    return null
  }
  switch (tecla) {
    case 'ArrowLeft': return enFila(i - 1)
    case 'ArrowRight': return enFila(i + 1)
    case 'Home': return enFila(0)
    case 'End': return enFila(isos.length - 1)
    case 'ArrowUp': return enColumna(-1)
    case 'ArrowDown': return enColumna(1)
    default: return null
  }
}
```

- [ ] **Step 5: Ver que pasa**

La orden del Step 3. Se espera: PASS en todas.

- [ ] **Step 6: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/mesCalendario.ts src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts
git commit -m "feat(rendimiento): lógica del calendario de «Días al 100 %»" -- src/modules/estadisticas/rendimiento/dias100/mesCalendario.ts src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts
```

- [ ] **Step 7: Prueba del componente (falla)**

Crea `src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import type { Dias100, DiaDias100, FilaDias100 } from '@/shared/api/client'
import { Calendario } from './Calendario'

const dia = (fecha: string, resultado: DiaDias100['resultado'], pct: number | null = null): DiaDias100 => ({ fecha, resultado, pct })
const tecnico = (idTec: number, nombre: string, cambios: Partial<FilaDias100>): FilaDias100 => ({
  idTec, nombre, conObjetivo: true, jornadas: 100, racha: null, ultimoCorte: null, mejorRacha: null,
  esteMes: { al100: 0, medidos: 0 }, mesAnterior: { al100: 0, medidos: 0 }, mediaMes: null, mejorDia: null, rachas: [], meses: [], dias: [], ...cambios,
})
const DATOS: Dias100 = {
  hoy: '2026-12-29', desde: '2026-11-16', mes: '2026-12', mesActual: '2026-12', jornadasTramo: 20, festivos: ['2026-12-08', '2026-12-25'],
  tecnicos: [
    tecnico(2, 'Técnico B', {
      rachas: [{ desde: '2026-12-23', hasta: '2026-12-23', dias: 1, corte: '2026-12-24', pctCorte: 82 }],
      dias: [dia('2026-12-22', 'CORTA', 95), dia('2026-12-23', 'SUMA', 110), dia('2026-12-24', 'CORTA', 82)],
    }),
    tecnico(1, 'Técnico A', {
      rachas: [{ desde: '2026-12-22', hasta: '2026-12-28', dias: 4, corte: null, pctCorte: null }],
      dias: [
        dia('2026-12-04', 'TERMINADO', 78), dia('2026-12-22', 'SUMA', 107), dia('2026-12-23', 'SUMA', 155), dia('2026-12-24', 'SUMA', 100),
        dia('2026-12-25', 'FESTIVO'), dia('2026-12-28', 'SUMA', 118),
      ],
    }),
  ],
}
const pintar = (datos = DATOS, cargando = false) => {
  const onMes = vi.fn()
  render(<Calendario datos={datos} onMes={onMes} cargando={cargando} />)
  return onMes
}
const celda = (nombre: string, fecha: string) => screen.getByRole('gridcell', { name: new RegExp(`^${nombre}, ${fecha} de `) })
/** Los cuadros de una fila: el del día N es el N-1; el último, el total. */
const cuadros = (nombre: string) => within(screen.getByRole('rowheader', { name: new RegExp(`^${nombre}`) }).closest('tr')!).getAllByRole('gridcell')

describe('calendario de «Días al 100 %»', () => {
  it('una fila por técnico, de la A a la Z, con un cuadro por día y su total', () => {
    pintar()
    expect(screen.getByRole('grid', { name: 'Calendario de diciembre' })).toBeInTheDocument()
    expect(screen.getAllByRole('rowheader').map((c) => c.textContent?.slice(0, 9))).toEqual(['Técnico A', 'Técnico B'])
    const a = cuadros('Técnico A')
    expect(a).toHaveLength(32)
    expect(a[21]).toHaveTextContent('107')
    expect(a[21].firstElementChild).toHaveClass('cal100-c', 't100')
    expect(a[3]).toHaveTextContent('✓78')
    expect(a[28]).toHaveTextContent('hoy')
    expect(a[29]).toBeEmptyDOMElement()
    expect(a[31]).toHaveTextContent('4 de 5')
    expect(cuadros('Técnico B')[31]).toHaveTextContent('1 de 3')
  })
  it('subraya las rachas de dos días o más, también por el fin de semana', () => {
    pintar()
    const a = cuadros('Técnico A')
    expect(a[21]).toHaveClass('cal100-raya', 'cal100-raya-ini')
    expect(a[25]).toHaveClass('cal100-raya', 'cal100-finde')
    expect(a[27]).toHaveClass('cal100-raya', 'cal100-raya-fin')
    expect(cuadros('Técnico B')[22]).not.toHaveClass('cal100-raya')
  })
  it('las cabeceras dicen el día y si es festivo', () => {
    pintar()
    expect(screen.getByRole('columnheader', { name: 'martes 29' })).toBeInTheDocument()
    expect(screen.getByRole('columnheader', { name: 'viernes 25, festivo' })).toBeInTheDocument()
  })
  it('al pasar por un día, su burbuja; al salir, se va', async () => {
    const user = userEvent.setup()
    pintar()
    await user.hover(celda('Técnico A', 'Miércoles 23'))
    const burbuja = screen.getByRole('tooltip')
    expect(burbuja).toHaveTextContent('Técnico A · Miércoles 23 de diciembre')
    expect(burbuja).toHaveTextContent('155 % de su objetivo')
    expect(burbuja).toHaveTextContent('Suma a la racha: van 2 días')
    await user.unhover(celda('Técnico A', 'Miércoles 23'))
    expect(screen.queryByRole('tooltip')).not.toBeInTheDocument()
  })
  it('con el teclado: una sola parada, flechas, Inicio y Fin, y Escape cierra la burbuja', async () => {
    const user = userEvent.setup()
    pintar()
    expect(screen.getAllByRole('gridcell').filter((c) => c.getAttribute('tabindex') === '0')).toEqual([celda('Técnico A', 'Martes 29')])
    await user.tab()
    await user.tab()
    expect(celda('Técnico A', 'Martes 29')).toHaveFocus()
    expect(screen.getByRole('tooltip')).toHaveTextContent('En curso')
    await user.keyboard('{ArrowLeft}')
    expect(celda('Técnico A', 'Lunes 28')).toHaveFocus()
    await user.keyboard('{ArrowLeft}{ArrowLeft}')
    expect(celda('Técnico A', 'Jueves 24')).toHaveFocus()
    await user.keyboard('{ArrowDown}')
    expect(celda('Técnico B', 'Jueves 24')).toHaveFocus()
    expect(screen.getByRole('tooltip')).toHaveTextContent('Corta una racha de 1 día')
    expect(celda('Técnico B', 'Jueves 24')).toHaveAttribute('tabindex', '0')
    expect(celda('Técnico A', 'Martes 29')).toHaveAttribute('tabindex', '-1')
    await user.keyboard('{Escape}')
    expect(screen.queryByRole('tooltip')).not.toBeInTheDocument()
    await user.keyboard('{Home}')
    expect(celda('Técnico B', 'Martes 22')).toHaveFocus()
    expect(screen.getByRole('tooltip')).toHaveTextContent('No había racha que cortar')
    await user.keyboard('{End}')
    expect(celda('Técnico B', 'Martes 29')).toHaveFocus()
  })
  it('tocar un día lo deja elegido con su burbuja', async () => {
    const user = userEvent.setup()
    pintar()
    await user.click(celda('Técnico A', 'Viernes 4'))
    expect(celda('Técnico A', 'Viernes 4')).toHaveFocus()
    expect(screen.getByRole('tooltip')).toHaveTextContent('Tenía poca carga y la terminó toda.')
  })
  it('la leyenda; «sin objetivo», «sin datos» y «no trabaja», solo si salen', () => {
    pintar()
    for (const t of ['No llegó y le quedaba trabajo: corta la racha', 'Llegó al 100 %: suma', 'Ni suma ni rompe', 'poca carga, hecha', 'de 2 días o más']) {
      expect(screen.getByText(t)).toBeInTheDocument()
    }
    expect(screen.queryByText('sin objetivo')).not.toBeInTheDocument()
    expect(screen.queryByText('sin datos')).not.toBeInTheDocument()
    expect(screen.queryByText('no trabaja')).not.toBeInTheDocument()
  })
})

describe('calendario: cambiar de mes', () => {
  it('en el mes actual solo se puede ir hacia atrás', async () => {
    const user = userEvent.setup()
    const onMes = pintar()
    expect(screen.getByText('Diciembre de 2026')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Mes siguiente' })).toBeDisabled()
    expect(screen.queryByRole('button', { name: 'Mes actual' })).not.toBeInTheDocument()
    await user.click(screen.getByRole('button', { name: 'Mes anterior' }))
    expect(onMes).toHaveBeenCalledExactlyOnceWith('2026-11')
  })
  it('en el primer mes con datos no hay más atrás, y se vuelve de uno en uno o al actual', async () => {
    const user = userEvent.setup()
    const onMes = pintar({ ...DATOS, mes: '2026-11', festivos: [], tecnicos: [tecnico(4, 'Técnico D', { dias: [dia('2026-11-17', 'SIN_OBJETIVO')] })] })
    expect(screen.getByText('Desde el 16/11')).toBeInTheDocument()
    expect(screen.getByText('sin objetivo')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Mes anterior' })).toBeDisabled()
    await user.click(screen.getByRole('button', { name: 'Mes siguiente' }))
    await user.click(screen.getByRole('button', { name: 'Mes actual' }))
    expect(onMes.mock.calls).toEqual([['2026-12'], ['2026-12']])
  })
  it('mientras llega otro mes no se pide otra vez', async () => {
    const user = userEvent.setup()
    const onMes = pintar(DATOS, true)
    expect(screen.getByRole('grid')).toHaveAttribute('aria-busy', 'true')
    await user.click(screen.getByRole('button', { name: 'Mes anterior' }))
    expect(onMes).not.toHaveBeenCalled()
  })
  it('un mes sin días medidos: los totales con guion y nada donde pararse', () => {
    pintar({ ...DATOS, mes: '2026-11', festivos: [], tecnicos: DATOS.tecnicos.map((t) => ({ ...t, dias: [] })) })
    const a = cuadros('Técnico A')
    expect(a).toHaveLength(31)
    expect(a[30]).toHaveTextContent('—')
    expect(screen.getAllByRole('gridcell').some((c) => c.hasAttribute('tabindex'))).toBe(false)
  })
  it('el primer día: solo «hoy», sin otros meses', () => {
    pintar({ ...DATOS, desde: null, tecnicos: DATOS.tecnicos.map((t) => ({ ...t, rachas: [], dias: [] })) })
    expect(screen.getAllByText('hoy')).toHaveLength(2)
    expect(screen.getByRole('button', { name: 'Mes anterior' })).toBeDisabled()
    expect(screen.getByRole('button', { name: 'Mes siguiente' })).toBeDisabled()
  })
})
```

- [ ] **Step 8: Ver que falla**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx
```

Se espera: FAIL en todas (el componente aún no pinta la cuadrícula).

- [ ] **Step 9: Estilos**

Crea `src/modules/estadisticas/rendimiento/dias100/calendario.css`:

```css
/* Calendario de «Días al 100 %» (prototipo 2026-12-29-dias-al-100-prototipo.html). Solo dentro de `.cal100`.
   Tramos: una sola escala de claro a oscuro que cambia de tono justo en el 100 %. */
.cal100 {
  --cal100-t0: #fcefd0;
  --cal100-t70: #f8dca0;
  --cal100-t90: #f2c76b;
  --cal100-t100: #52a46c;
  --cal100-t120: #2b7a4b;
  --cal100-t150: #0e4a2c;
  --cal100-racha: #e65100;
  --cal100-apagado: #7d8798;
  --cal100-trama: #d5dae3;
}

/* El calendario se desplaza en su caja, con el nombre fijo; la página no se mueve de lado. */
.cal100-marco {
  overflow-x: auto;
  scroll-padding-left: 120px;
}
.cal100-tabla {
  width: 100%;
  min-width: 1000px;
  table-layout: fixed;
  border-collapse: separate;
  border-spacing: 0;
}
.cal100-col-nombre {
  width: 104px;
}
.cal100-col-finde {
  width: 15px;
}
.cal100-col-total {
  width: 84px;
}
.cal100-tabla thead th {
  padding: 0 0 4px;
  text-align: center;
  font-size: 11px;
  font-weight: 600;
  line-height: 1.25;
}
.cal100-tabla .cal100-fijo {
  position: sticky;
  left: 0;
  z-index: 2;
  padding-right: 8px;
  background: var(--color-superficie);
  text-align: left;
}
.cal100-tabla tbody th,
.cal100-tabla tbody td {
  border-top: 1px solid var(--color-borde-input);
}
.cal100-tabla tbody td {
  position: relative;
  height: 42px;
  padding: 0;
  vertical-align: top;
}
.cal100-tabla td.cal100-total {
  vertical-align: middle;
}
.cal100-finde {
  background: var(--color-fila-maestro-bg);
}

.cal100-c {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 30px;
  margin: 3px 1px 0;
  border-radius: 4px;
  color: var(--color-azul-noche);
  font-size: 11px;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.01em;
}
.cal100-c.t0 {
  background: var(--cal100-t0);
}
.cal100-c.t70 {
  background: var(--cal100-t70);
}
.cal100-c.t90 {
  background: var(--cal100-t90);
}
.cal100-c.t100 {
  background: var(--cal100-t100);
  font-weight: 700;
}
.cal100-c.t120 {
  background: var(--cal100-t120);
  color: var(--color-superficie);
  font-weight: 700;
}
.cal100-c.t150 {
  background: var(--cal100-t150);
  color: var(--color-superficie);
  font-weight: 700;
}
.cal100-c.terminado {
  border: 1.5px solid var(--color-azul-medio);
  background: var(--color-superficie);
  font-size: 10px;
}
.cal100-c.ausencia {
  border: 1px dashed var(--cal100-apagado);
  color: var(--color-azul-gris);
}
.cal100-c.festivo {
  background: repeating-linear-gradient(135deg, var(--cal100-trama) 0 3px, var(--color-superficie) 3px 6px);
}
.cal100-c.nolaborable {
  background: var(--color-fila-maestro-bg);
}
.cal100-c.sinobjetivo,
.cal100-c.sinfoto {
  color: var(--color-azul-gris);
  font-size: 13px;
  font-weight: 400;
}
.cal100-c.hoy {
  border: 1px solid var(--color-azul-medio);
  font-size: 10px;
  font-weight: 700;
}

/* Las rachas, subrayadas de un cuadro a otro. */
.cal100-tabla td.cal100-raya::after {
  content: '';
  position: absolute;
  right: 0;
  bottom: 3px;
  left: 0;
  height: 4px;
  background: var(--cal100-racha);
}
.cal100-tabla td.cal100-raya-ini::after {
  left: 3px;
  border-radius: 2px 0 0 2px;
}
.cal100-tabla td.cal100-raya-fin::after {
  right: 3px;
  border-radius: 0 2px 2px 0;
}

.cal100-tabla td:focus {
  outline: none;
}
.cal100-tabla td[data-celda]:hover .cal100-c,
.cal100-tabla td[data-celda]:focus .cal100-c {
  box-shadow: 0 0 0 2px var(--color-azul-noche);
}

.cal100-leyenda .cal100-c {
  width: 25px;
  height: 20px;
  margin: 0;
  font-size: 10px;
}
.cal100-rayita {
  width: 26px;
  height: 4px;
  border-radius: 2px;
  background: var(--cal100-racha);
}

@media (width < 48rem) {
  .cal100-marco {
    scroll-padding-left: 90px;
  }
  .cal100-tabla {
    width: max-content;
    min-width: 0;
  }
  .cal100-col-nombre {
    width: 84px;
  }
  .cal100-col-dia {
    width: 36px;
  }
  .cal100-col-finde {
    width: 16px;
  }
  .cal100-col-total,
  .cal100-total {
    display: none;
  }
  .cal100-tabla .cal100-fijo {
    box-shadow: 1px 0 0 var(--color-borde-input);
  }
}
@media (forced-colors: active) {
  .cal100-c {
    border: 1px solid;
  }
  .cal100-tabla td:focus .cal100-c {
    outline: 2px solid;
  }
}
```

- [ ] **Step 10: El componente**

Reemplaza entero `src/modules/estadisticas/rendimiento/dias100/Calendario.tsx`:

```tsx
import { useLayoutEffect, useRef, useState, type KeyboardEvent, type ReactNode } from 'react'
import { ChevronLeft, ChevronRight } from 'lucide-react'
import type { Dias100, FilaDias100 } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { Popover, PopoverAnchor, PopoverContent } from '@/shared/ui/popover'
import { fechaLarga, mayus } from '../../formato'
import {
  casilla, cuenta, diaDe, diasDelMes, esFinde, etiqueta, explicacion, letraDia, mesMas, mismaCelda, mover, nombreMes, parada, raya, TECLAS, vigente, type Celda,
} from './mesCalendario'
import './calendario.css'

const BOTON = 'inline-flex items-center justify-center rounded-lg border border-borde-input bg-superficie text-[12px] font-semibold text-azul-medio hover:bg-fondo-gestion disabled:cursor-default disabled:text-texto-suave disabled:hover:bg-superficie'

const selector = (c: Celda) => `[data-celda="${c.idTec}|${c.iso}"]`
const total = (t: FilaDias100) => {
  const { al100, medidos } = cuenta(t)
  return medidos > 0 ? `${al100} de ${medidos}` : '—'
}

function Muestra({ clase, texto, children }: { clase: string; texto: string; children: string }) {
  return (
    <span className="inline-flex items-center gap-1.5 whitespace-nowrap">
      <span aria-hidden="true" className={`cal100-c ${clase}`}>{texto}</span>
      <span>{children}</span>
    </span>
  )
}

function Grupo({ titulo, children }: { titulo: string; children: ReactNode }) {
  return (
    <div>
      <dt className="mb-1 text-[11px] font-bold text-azul-gris">{titulo}</dt>
      <dd className="flex flex-wrap items-center gap-x-2 gap-y-1">{children}</dd>
    </div>
  )
}

/** Lo que no sale todos los meses (sin objetivo, sin datos, no trabaja) solo está en la leyenda si está en el calendario. */
function Leyenda({ tecnicos }: { tecnicos: FilaDias100[] }) {
  const vistos = tecnicos.flatMap((t) => t.dias)
  const hay = (resultado: string) => vistos.some((d) => d.resultado === resultado && !esFinde(d.fecha))
  return (
    <dl className="cal100-leyenda mb-3 flex flex-wrap gap-x-4 gap-y-2 text-[11.5px] text-azul-medio max-md:flex-col max-md:gap-2.5">
      <Grupo titulo="No llegó y le quedaba trabajo: corta la racha">
        <Muestra clase="t0" texto="64">menos de 70</Muestra>
        <Muestra clase="t70" texto="82">70-89</Muestra>
        <Muestra clase="t90" texto="95">90-99</Muestra>
      </Grupo>
      <Grupo titulo="Llegó al 100 %: suma">
        <Muestra clase="t100" texto="107">100-119</Muestra>
        <Muestra clase="t120" texto="131">120-149</Muestra>
        <Muestra clase="t150" texto="158">150 o más</Muestra>
      </Grupo>
      <Grupo titulo="Ni suma ni rompe">
        <Muestra clase="terminado" texto="✓78">poca carga, hecha</Muestra>
        <Muestra clase="ausencia" texto="–">no vino</Muestra>
        <Muestra clase="festivo" texto="F">festivo</Muestra>
        <Muestra clase="nolaborable" texto="">fin de semana</Muestra>
        {hay('NO_LABORABLE') && <Muestra clase="nolaborable" texto="">no trabaja</Muestra>}
        {hay('SIN_OBJETIVO') && <Muestra clase="sinobjetivo" texto="○">sin objetivo</Muestra>}
        {hay('SIN_FOTO') && <Muestra clase="sinfoto" texto="·">sin datos</Muestra>}
      </Grupo>
      <Grupo titulo="Racha">
        <span aria-hidden="true" className="cal100-rayita" />
        <span>de 2 días o más</span>
      </Grupo>
    </dl>
  )
}

/** Calendario de «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §7): un cuadro por técnico y día, con las rachas subrayadas. Se entra
 *  con el tabulador una sola vez y se recorre con las flechas; la burbuja sale al pasar, al enfocar y al tocar. En el móvil se desplaza
 *  en su caja, con el nombre fijo. */
export function Calendario({ datos, onMes, cargando }: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }) {
  const { mes, mesActual, hoy, desde } = datos
  const marco = useRef<HTMLDivElement>(null)
  const tabla = useRef<HTMLTableElement>(null)
  const anterior = useRef<HTMLButtonElement>(null)
  const ancla = useRef<HTMLElement | null>(null)
  const [ultima, setUltima] = useState<Celda | null>(null)
  const [foco, setFoco] = useState<Celda | null>(null)
  const [raton, setRaton] = useState<Celda | null>(null)

  const isos = diasDelMes(mes)
  const tecnicos = [...datos.tecnicos].sort((a, b) => a.nombre.localeCompare(b.nombre, 'es'))
  const rejilla = tecnicos.map((t) => ({ idTec: t.idTec, isos: isos.filter((iso) => diaDe(datos, t, iso) !== null) }))
  const entrada = parada(rejilla, ultima)
  // Manda el ratón; al salir, vuelve la del día elegido con el teclado.
  const abierta = vigente(rejilla, raton) ?? vigente(rejilla, foco)
  const deAbierta = abierta && tecnicos.find((t) => t.idTec === abierta.idTec)
  const diaAbierto = abierta && deAbierta ? diaDe(datos, deAbierta, abierta.iso) : null
  const burbuja = abierta && deAbierta && diaAbierto ? { nombre: deAbierta.nombre, ...explicacion(deAbierta, abierta.iso, diaAbierto) } : null

  // La burbuja se ancla al día abierto; al cerrarse se deja el último.
  useLayoutEffect(() => {
    const el = abierta && tabla.current?.querySelector<HTMLElement>(selector(abierta))
    if (el) ancla.current = el
  })
  // Si no cabe entero, el mes actual se abre con hoy a la vista y los demás, por el día 1.
  useLayoutEffect(() => {
    const caja = marco.current
    if (!caja) return
    const th = caja.querySelector<HTMLElement>('th[data-hoy]')
    caja.scrollLeft = th ? Math.max(0, th.offsetLeft + th.offsetWidth - caja.clientWidth + 4) : 0
  }, [mes])

  const cerrar = () => { setRaton(null); setFoco(null) }
  const ir = (m: string) => { if (!cargando) onMes(m) }
  const alPulsar = (e: KeyboardEvent, c: Celda) => {
    if (!TECLAS.has(e.key) || e.ctrlKey || e.altKey || e.metaKey) return
    e.preventDefault()
    const a = mover(rejilla, c, e.key)
    if (a) tabla.current?.querySelector<HTMLElement>(selector(a))?.focus()
  }

  const celda = (t: FilaDias100, iso: string) => {
    const d = diaDe(datos, t, iso)
    const r = raya(t, iso)
    const clase = cn(esFinde(iso) && 'cal100-finde', r && 'cal100-raya', r?.inicio && 'cal100-raya-ini', r?.fin && 'cal100-raya-fin')
    if (d === null) return <td key={iso} role="gridcell" className={clase} />
    const c: Celda = { idTec: t.idTec, iso }
    const cuadro = casilla(d)
    return (
      <td
        key={iso}
        role="gridcell"
        className={clase}
        data-celda={`${t.idTec}|${iso}`}
        tabIndex={mismaCelda(c, entrada) ? 0 : -1}
        aria-label={etiqueta(t.nombre, explicacion(t, iso, d))}
        onMouseEnter={() => setRaton(c)}
        onMouseLeave={() => setRaton(null)}
        onFocus={() => { setUltima(c); setFoco(c); setRaton(null) }}
        onBlur={() => setFoco(null)}
        onKeyDown={(e) => alPulsar(e, c)}
      >
        <div className={`cal100-c ${cuadro.clase}`}>{cuadro.texto}</div>
      </td>
    )
  }

  const primerMes = desde === null ? mesActual : desde.slice(0, 7)
  return (
    <section className="cal100 rounded-xl bg-superficie p-3 text-azul-medio shadow-sm md:p-4">
      <div className="mb-2.5 flex flex-wrap items-center justify-between gap-x-4 gap-y-2">
        <div className="flex flex-wrap items-baseline gap-x-3">
          <h2 className="text-[14px] font-bold">Calendario</h2>
          {desde !== null && mes === primerMes && <span className="text-[12px] text-azul-gris">{`Desde el ${desde.slice(8)}/${desde.slice(5, 7)}`}</span>}
        </div>
        <div className="flex items-center gap-2 max-md:w-full max-md:justify-between">
          {mes !== mesActual && (
            // El botón desaparece al volver: el foco pasa a la flecha para no perderse.
            <button type="button" onClick={() => { ir(mesActual); anterior.current?.focus() }} className={cn(BOTON, 'h-8 px-3 max-md:h-11')}>Mes actual</button>
          )}
          <button ref={anterior} type="button" aria-label="Mes anterior" disabled={mes <= primerMes} onClick={() => ir(mesMas(mes, -1))} className={cn(BOTON, 'size-8 max-md:size-11')}>
            <ChevronLeft aria-hidden className="size-4" />
          </button>
          <span aria-live="polite" className="text-center text-[13px] font-bold md:min-w-[150px]">{`${mayus(nombreMes(mes))} de ${mes.slice(0, 4)}`}</span>
          <button type="button" aria-label="Mes siguiente" disabled={mes >= mesActual} onClick={() => ir(mesMas(mes, 1))} className={cn(BOTON, 'size-8 max-md:size-11')}>
            <ChevronRight aria-hidden className="size-4" />
          </button>
        </div>
      </div>
      <Leyenda tecnicos={tecnicos} />
      <div ref={marco} className="cal100-marco">
        <table ref={tabla} role="grid" aria-label={`Calendario de ${nombreMes(mes)}`} aria-busy={cargando} className={cn('cal100-tabla', cargando && 'opacity-60')}>
          <colgroup>
            <col className="cal100-col-nombre" />
            {isos.map((iso) => <col key={iso} className={esFinde(iso) ? 'cal100-col-finde' : 'cal100-col-dia'} />)}
            <col className="cal100-col-total" />
          </colgroup>
          <thead>
            <tr className="text-azul-gris">
              <th scope="col" className="cal100-fijo">Técnico</th>
              {isos.map((iso) => (
                <th
                  key={iso}
                  scope="col"
                  data-hoy={iso === hoy ? '' : undefined}
                  aria-label={`${fechaLarga(iso).split(' de ')[0]}${datos.festivos.includes(iso) ? ', festivo' : ''}`}
                  className={cn(esFinde(iso) && 'cal100-finde', iso === hoy && 'text-azul-noche')}
                >
                  <span className="block text-[10px] font-normal">{letraDia(iso)}</span>
                  {Number(iso.slice(8))}
                </th>
              ))}
              <th scope="col" className="cal100-total"><span className="block text-right">Al 100 %</span></th>
            </tr>
          </thead>
          <tbody>
            {tecnicos.map((t) => (
              <tr key={t.idTec}>
                <th scope="row" className="cal100-fijo align-middle text-[13px] font-semibold">
                  {t.nombre}
                  <span className="block text-[11px] font-normal text-azul-gris md:hidden">{total(t)}</span>
                </th>
                {isos.map((iso) => celda(t, iso))}
                <td role="gridcell" className="cal100-total text-right text-[13px] font-semibold whitespace-nowrap tabular-nums">{total(t)}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
      <Popover open={burbuja !== null} onOpenChange={(v) => { if (!v) cerrar() }}>
        <PopoverAnchor virtualRef={ancla} />
        {burbuja && (
          // Sin puntero, también en la caja de Radix que la envuelve: taparía los días de debajo.
          <PopoverContent
            role="tooltip"
            sideOffset={6}
            collisionPadding={8}
            onOpenAutoFocus={(e) => e.preventDefault()}
            onCloseAutoFocus={(e) => e.preventDefault()}
            onFocusOutside={(e) => e.preventDefault()}
            onPointerDownOutside={(e) => { if (tabla.current?.contains(e.target as Node)) e.preventDefault() }}
            className="pointer-events-none w-max max-w-[280px] rounded-lg border-borde-input px-3 py-2.5 text-[12px] leading-snug text-azul-medio [[data-radix-popper-content-wrapper]:has(>&)]:pointer-events-none"
          >
            <p className="text-[11px] text-azul-gris">{`${burbuja.nombre} · ${burbuja.fecha}`}</p>
            <p className="text-[18px] font-bold text-azul-noche">{burbuja.cifra}{burbuja.sub && <span className="text-[12px] font-normal text-azul-gris">{` ${burbuja.sub}`}</span>}</p>
            {burbuja.detalle && <p>{`${burbuja.detalle}.`}</p>}
            {burbuja.racha && <p className="mt-1.5 border-t border-borde-input pt-1.5 font-semibold">{burbuja.racha}</p>}
          </PopoverContent>
        )}
      </Popover>
    </section>
  )
}
```

- [ ] **Step 11: Ver que pasa**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
T=C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso
VITEST_MAX_WORKERS=2 bash $T/turno.sh web npx vitest run src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx
bash $T/turno.sh web npx tsc -p tsconfig.app.json --noEmit > $T/tsc-w5.txt 2>&1; tail -3 $T/tsc-w5.txt; grep -iE "dias100/calendario" $T/tsc-w5.txt
npx eslint src/modules/estadisticas/rendimiento/dias100/Calendario.tsx src/modules/estadisticas/rendimiento/dias100/mesCalendario.ts src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx src/modules/estadisticas/rendimiento/dias100/mesCalendario.test.ts
```

Se espera: PASS en los dos ficheros; `tsc` sin errores en `dias100/calendario*` (puede haberlos en ficheros de otras tareas a medias); `eslint` sin
errores.

- [ ] **Step 12: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
git add src/modules/estadisticas/rendimiento/dias100/Calendario.tsx src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx src/modules/estadisticas/rendimiento/dias100/calendario.css
git commit -m "feat(rendimiento): calendario de «Días al 100 %», con teclado y desplazamiento propio en el móvil" -- src/modules/estadisticas/rendimiento/dias100/Calendario.tsx src/modules/estadisticas/rendimiento/dias100/Calendario.test.tsx src/modules/estadisticas/rendimiento/dias100/calendario.css
```

### Task W6: Historial e IMEIs solo con LOGISTICA: menú, entradas y rutas

Se trabaja en `C:/Users/dev/Documents/wt/web-progreso` (**W**, compartido: solo se tocan y se guardan los ficheros de esta lista). Rutas
relativas a él; órdenes desde ahí (Git Bash).

**Files:**
- Modify: `src/modules/taller/rutas.tsx` (entero)
- Modify: `src/app/router.tsx` (líneas 1, 22, 33, 44-82 y la última)
- Modify: `src/app/shell/navegacion.ts` (Javadoc y último `return`)
- Modify: `src/modules/telefonos/stock/StockTelefonosPage.tsx` (imports y línea 105)
- Modify: `src/modules/taller/formulario/guardadosDudosos.ts` (líneas 58-61)
- Modify: `src/modules/taller/formulario/useGuardado.ts` (imports y líneas 38, 76, 148 y 158)
- Test (create): `src/app/router.test.tsx`
- Test (modify): `src/modules/taller/rutas.test.tsx` (entero), `src/app/shell/navegacion.test.ts`, `src/app/shell/SubNav.test.tsx`,
  `src/app/shell/MenuMovil.test.tsx`, `src/modules/telefonos/stock/StockTelefonosPage.test.tsx`,
  `src/modules/taller/formulario/guardadosDudosos.test.ts`, `src/modules/taller/formulario/useGuardado.test.tsx`

> **Aviso:** `app/shell/navegacion.ts` y `formulario/useGuardado.ts` no están en el reparto de W6, pero hacen falta. Sin el primero, a quien solo
> tiene RENDIMIENTO le queda la cabecera «Reparaciones» sin nada debajo. El segundo es quien llama a `textoCambiosNoGuardados` y conoce la sesión.

> **Aviso:** Stock de teléfonos ya es entero de LOGISTICA (`modules/telefonos/rutas.tsx`, `RequiereAccesoTelefonos`, y en el servidor
> `StockTelefonosController`), así que nadie sin LOGISTICA llega a esa fila. Se hace lo que pide el spec §8 (sin LOGISTICA, `abrir` no hace
> nada) porque no rompe nada y protege si algún día se abre la página.

> **Aviso (30/12):** los pasos de `StockTelefonosPage` no se hacen: esa pantalla ya es solo de LOGISTICA.

**Interfaces:**
- Consumes (ya existen): `tiene(sesion, rol): boolean` de `@/shared/session/roles`; `useSession()` de `@/shared/session/SessionProvider`;
  `useAlerta().mostrarError(msg)`; `MSG_SIN_PERMISOS` de `@/shared/api/errors` («No tienes permisos para realizar esta acción.»);
  `renderConRouter(rutas, { sesion, ruta })` y `renderConProviders(...)` de `@/test/render`.
- Produces:
  - `src/app/router.tsx`: `export const rutas: RouteObject[]` y `export const router` (igual que antes).
  - `textoCambiosNoGuardados(nombres: string[], conLogistica: boolean): string`.
  - Desaparece `RequiereSupertecnico` (la guarda de fuera ya cubre las rutas de editar). `RequiereSupertecnicoOAdmin` no cambia de nombre ni de
    comportamiento.

- [ ] **Step 1: Las pruebas de las rutas del taller**

Sustituye `src/modules/taller/rutas.test.tsx` entero por:

```tsx
import { render, screen } from '@testing-library/react'
import { QueryClientProvider } from '@tanstack/react-query'
import { MemoryRouter, Route, Routes } from 'react-router'
import { describe, expect, it } from 'vitest'
import { ClipboardList, History, Smartphone, Wrench } from 'lucide-react'
import { crearQueryClient } from '@/shared/api/queryClient'
import { SessionProvider } from '@/shared/session/SessionProvider'
import { guardarSesion, type Sesion } from '@/shared/session/storage'
import { renderConProviders, renderConRouter, SESION_ADMIN, SESION_RENDIMIENTO, SESION_SUPER, SESION_TEC, SESION_TEC_RENDIMIENTO } from '@/test/render'
import { enlacesReparaciones, InicioReparaciones, RequiereSupertecnicoOAdmin, RequiereTecnico } from './rutas'

const con = (roles: string[], idTec: number | null): Sesion => ({ idUsu: 9, nombreUsuario: 'persona', rol: 'TECNICO', roles, idTec, token: 'jwt', passwordTemporal: false })

const destinos = (
  <>
    <Route path="/reparaciones/historial" element={<p>HISTORIAL</p>} />
    <Route path="/reparaciones/asignaciones" element={<p>ASIGNACIONES</p>} />
    <Route path="/estadisticas/rendimiento" element={<p>CARGA POR PUNTOS</p>} />
    <Route path="/stock" element={<p>STOCK</p>} />
  </>
)

/** RequiereTecnico es una ruta de layout (envuelve con <Outlet/>, como en router.tsx): la ruta protegida tiene que ser hija
 *  suya de verdad, y renderConProviders solo añade hermanas. */
function montarRequiereTecnico(sesion: Sesion) {
  guardarSesion(sesion)
  const qc = crearQueryClient({ retry: false })
  return render(
    <QueryClientProvider client={qc}>
      <SessionProvider>
        <MemoryRouter initialEntries={['/reparaciones/pendientes']}>
          <Routes>
            <Route element={<RequiereTecnico />}>
              <Route path="/reparaciones/pendientes" element={<p>PROTEGIDO</p>} />
            </Route>
            {destinos}
          </Routes>
        </MemoryRouter>
      </SessionProvider>
    </QueryClientProvider>,
  )
}

/** Entrada por rol (spec 2026-12-29-progreso-tecnicos §8). */
const ENTRADAS: [string, Sesion, string][] = [
  ['ADMIN', SESION_ADMIN, 'HISTORIAL'],
  ['ADMIN + TECNICO', con(['TECNICO', 'LOGISTICA', 'ADMIN', 'RENDIMIENTO'], 5), 'HISTORIAL'],
  ['TECNICO + LOGISTICA', SESION_SUPER, 'ASIGNACIONES'],
  ['LOGISTICA', con(['LOGISTICA'], null), 'ASIGNACIONES'],
  ['TECNICO', SESION_TEC, 'PENDIENTES'],
  ['TECNICO + RENDIMIENTO', SESION_TEC_RENDIMIENTO, 'PENDIENTES'],
  ['RENDIMIENTO', SESION_RENDIMIENTO, 'CARGA POR PUNTOS'],
  ['TECNICO sin ficha', con(['TECNICO'], null), 'STOCK'],
  ['sin roles', con([], null), 'STOCK'],
]

describe('rutas del taller', () => {
  it.each(ENTRADAS)('/reparaciones con %s entra en su pantalla', (_rol, sesion, destino) => {
    renderConProviders(<InicioReparaciones />, {
      sesion, ruta: '/reparaciones',
      rutas: <>{destinos}<Route path="/reparaciones/pendientes" element={<p>PENDIENTES</p>} /></>,
    })
    expect(screen.getByText(destino)).toBeInTheDocument()
  })

  it.each(ENTRADAS)('Mis pendientes con %s: pasa quien tiene técnico y ficha; el resto va a su entrada', (_rol, sesion, destino) => {
    montarRequiereTecnico(sesion)
    const pasa = (sesion.roles ?? [sesion.rol]).some((r) => r === 'TECNICO' || r === 'SUPERTECNICO') && sesion.idTec !== null
    expect(screen.getByText(pasa ? 'PROTEGIDO' : destino)).toBeInTheDocument()
  })

  it('enlaces de la columna por rol: Historial e IMEIs solo con LOGISTICA (1.21.0)', () => {
    expect(enlacesReparaciones(SESION_TEC).map((e) => e.label)).toEqual(['Pendientes'])
    expect(enlacesReparaciones(SESION_TEC_RENDIMIENTO).map((e) => e.label)).toEqual(['Pendientes'])
    expect(enlacesReparaciones(SESION_RENDIMIENTO)).toEqual([])
    expect(enlacesReparaciones(SESION_SUPER).map((e) => e.label)).toEqual(['Asignaciones', 'Pendientes', 'Historial', 'IMEIs'])
    expect(enlacesReparaciones(SESION_ADMIN).map((e) => e.label)).toEqual(['Asignaciones', 'Historial', 'IMEIs'])
    expect(enlacesReparaciones(SESION_TEC)[0].badge).toBe('pendientes')
    // 1.4.0: el badge de Asignaciones es de LOGISTICA, que el ADMIN incluye (antes era solo del supertécnico).
    expect(enlacesReparaciones(SESION_SUPER)[0].badge).toBe('asignaciones')
    expect(enlacesReparaciones(SESION_ADMIN)[0].badge).toBe('asignaciones')
  })

  it('cada enlace de la columna lleva su icono (0.9.10)', () => {
    expect(enlacesReparaciones(SESION_SUPER).map((e) => e.icono)).toEqual([ClipboardList, Wrench, History, Smartphone])
    expect(enlacesReparaciones(SESION_TEC).map((e) => e.icono)).toEqual([Wrench])
    expect(enlacesReparaciones(SESION_ADMIN)[0].icono).toBe(ClipboardList)
  })

  it('RequiereSupertecnicoOAdmin: pasan supertécnico y admin; el TECNICO por URL recibe el aviso y sale a /reparaciones', async () => {
    const rutas = [
      { element: <RequiereSupertecnicoOAdmin />, children: [{ path: '/reparaciones/asignaciones', element: <p>ASIGNACIONES</p> }] },
      { path: '/reparaciones', element: <p>INICIO POR ROL</p> },
    ]
    const tec = renderConRouter(rutas, { sesion: SESION_TEC, ruta: '/reparaciones/asignaciones' })
    expect(await screen.findByRole('dialog', { name: 'Error' })).toHaveTextContent('No tienes permisos para realizar esta acción.')
    expect(tec.router.state.location.pathname).toBe('/reparaciones')
    expect(screen.queryByText('ASIGNACIONES')).not.toBeInTheDocument()
    tec.unmount()

    const superTec = renderConRouter(rutas, { sesion: SESION_SUPER, ruta: '/reparaciones/asignaciones' })
    expect(await screen.findByText('ASIGNACIONES')).toBeInTheDocument()
    expect(screen.queryByRole('dialog', { name: 'Error' })).not.toBeInTheDocument()
    superTec.unmount()

    renderConRouter(rutas, { sesion: SESION_ADMIN, ruta: '/reparaciones/asignaciones' })
    expect(await screen.findByText('ASIGNACIONES')).toBeInTheDocument()
    expect(screen.queryByRole('dialog', { name: 'Error' })).not.toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Verlas fallar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/rutas.test.tsx
```

Se espera: fallan las entradas de RENDIMIENTO, «TECNICO sin ficha» y «sin roles» (hoy van a Historial), LOGISTICA sola en Mis pendientes, y las dos
pruebas de los enlaces.

- [ ] **Step 3: `src/modules/taller/rutas.tsx`**

Sustituye el fichero entero por:

```tsx
import { useEffect } from 'react'
import { ClipboardList, History, Smartphone, Wrench } from 'lucide-react'
import { Navigate, Outlet } from 'react-router'
import { MSG_SIN_PERMISOS } from '@/shared/api/errors'
import { useSession } from '@/shared/session/SessionProvider'
import { tiene } from '@/shared/session/roles'
import type { Sesion } from '@/shared/session/storage'
import { useAlerta } from '@/shared/ui/AlertaProvider'
import type { Enlace } from '@/shared/lib/enlaces'

export type EnlaceTaller = Enlace

/** Columna lateral de Reparaciones: Asignaciones · Pendientes · Historial · IMEIs. Con LOGISTICA (que el ADMIN incluye),
 *  Asignaciones, Historial e IMEIs (estos dos, solo con ella desde la 1.21.0); con TECNICO y su ficha, Pendientes. */
// eslint-disable-next-line react-refresh/only-export-components -- la función vive con las rutas que la usan, patrón del proyecto
export function enlacesReparaciones(sesion: Sesion | null): EnlaceTaller[] {
  const enlaces: EnlaceTaller[] = []
  const logistica = tiene(sesion, 'LOGISTICA')
  if (logistica) enlaces.push({ to: '/reparaciones/asignaciones', label: 'Asignaciones', icono: ClipboardList, badge: 'asignaciones' })
  if (tiene(sesion, 'TECNICO') && sesion?.idTec != null) enlaces.push({ to: '/reparaciones/pendientes', label: 'Pendientes', icono: Wrench, badge: 'pendientes' })
  if (logistica) enlaces.push({ to: '/reparaciones/historial', label: 'Historial', icono: History }, { to: '/reparaciones/imeis', label: 'IMEIs', icono: Smartphone })
  return enlaces
}

/** A dónde entra cada uno (spec 2026-12-29-progreso-tecnicos §8): ADMIN, Historial; LOGISTICA, Asignaciones; TECNICO con ficha,
 *  Mis pendientes; RENDIMIENTO, Carga por puntos; cualquier otro, Stock. Cada destino lo tiene que poder abrir quien llega a
 *  él: si no, su guarda lo devolvería aquí y sería una vuelta en bucle (lo comprueba app/router.test.tsx). */
function rutaInicio(sesion: Sesion | null): string {
  if (tiene(sesion, 'LOGISTICA')) return tiene(sesion, 'ADMIN') ? '/reparaciones/historial' : '/reparaciones/asignaciones'
  if (tiene(sesion, 'TECNICO') && sesion?.idTec != null) return '/reparaciones/pendientes'
  if (tiene(sesion, 'RENDIMIENTO')) return '/estadisticas/rendimiento'
  return '/stock'
}

/** Entrada por rol al pulsar "Reparaciones" y tras el login. */
export function InicioReparaciones() {
  const { sesion } = useSession()
  return <Navigate to={rutaInicio(sesion)} replace />
}

/** Pendientes exige el rol TECNICO y su ficha en sesión: sin ellos (el ADMIN, logística) cada uno va a su entrada. */
export function RequiereTecnico() {
  const { sesion } = useSession()
  if (!tiene(sesion, 'TECNICO') || sesion?.idTec == null) return <Navigate to={rutaInicio(sesion)} replace />
  return <Outlet />
}

/** Asignaciones y, desde la 1.21.0, Historial e IMEIs (con sus formularios de editar): solo con LOGISTICA, que el ADMIN
 *  incluye; el servidor pide lo mismo. Sin ella no salen en el lateral, así que solo se llega por URL: aviso genérico y a
 *  /reparaciones, que ya reparte por rol. */
export function RequiereSupertecnicoOAdmin() {
  const { sesion } = useSession()
  const { mostrarError } = useAlerta()
  const permitido = tiene(sesion, 'LOGISTICA')
  useEffect(() => {
    if (!permitido) mostrarError(MSG_SIN_PERMISOS)
  }, [permitido, mostrarError])
  if (!permitido) return <Navigate to="/reparaciones" replace />
  return <Outlet />
}
```

- [ ] **Step 4: Verlas pasar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/rutas.test.tsx
```

Se espera: todo en verde. (`app/router.tsx` no compila hasta el paso 7: todavía importa `RequiereSupertecnico`. No se guarda nada aún.)

- [ ] **Step 5: La prueba del árbol real: guardas y ninguna vuelta en bucle**

Crea `src/app/router.test.tsx`:

```tsx
import { act, screen, waitFor } from '@testing-library/react'
import { isValidElement } from 'react'
import { Navigate, Outlet, type RouteObject } from 'react-router'
import { describe, expect, it } from 'vitest'
import { RedirigirPedidosOtros } from '@/modules/almacen/pedidos/PedidosPage'
import { RequiereAccesoPedidos } from '@/modules/almacen/rutas'
import { EntradaEstadisticas, RequiereAdminEstadisticas, RequiereRendimiento } from '@/modules/estadisticas/rutas'
import { RequiereAdmin, RequiereAdminORendimiento } from '@/modules/gestion/rutas'
import { InicioReparaciones, RequiereSupertecnicoOAdmin, RequiereTecnico } from '@/modules/taller/rutas'
import { RequiereAccesoTelefonos } from '@/modules/telefonos/rutas'
import type { Sesion } from '@/shared/session/storage'
import { renderConRouter, SESION_TEC } from '@/test/render'
import { rutas } from './router'
import { RequireSesion } from './session/RequireSesion'

/** Lo que decide a dónde se va: se deja de verdad. Todo lo demás (páginas y marco) se cambia por un texto. */
const GUARDAS = new Set<unknown>([
  Navigate, RequireSesion, InicioReparaciones, RequiereTecnico, RequiereSupertecnicoOAdmin, RequiereAccesoPedidos, RedirigirPedidosOtros,
  RequiereAccesoTelefonos, RequiereRendimiento, EntradaEstadisticas, RequiereAdminEstadisticas, RequiereAdminORendimiento, RequiereAdmin,
])

const sinPaginas = (rs: RouteObject[]): RouteObject[] => rs.map((r) => ({
  path: r.path,
  element: isValidElement(r.element) && GUARDAS.has(r.element.type) ? r.element : <><p>PÁGINA</p><Outlet /></>,
  children: r.children ? sinPaginas(r.children) : undefined,
}))
const ARBOL = sinPaginas(rutas)

const con = (roles: string[], idTec: number | null): Sesion => ({ idUsu: 9, nombreUsuario: 'persona', rol: 'TECNICO', roles, idTec, token: 'jwt', passwordTemporal: false })

const TOPE = 20

/** Entra por `ruta` y devuelve dónde se queda; `null` si no para. Con más de TOPE saltos se corta el router: un bucle de
 *  redirecciones no debe colgar la prueba. */
async function dondeAcaba(sesion: Sesion, ruta: string): Promise<string | null> {
  const { router, unmount } = renderConRouter(ARBOL, { sesion, ruta })
  let saltos = 0
  router.subscribe(() => {
    saltos += 1
    if (saltos > TOPE) router.dispose()
  })
  let clave = ''
  let quietas = 0
  for (let i = 0; i < TOPE && quietas < 2; i++) {
    await act(async () => { await new Promise((ok) => setTimeout(ok, 0)) })
    quietas = router.state.location.key === clave ? quietas + 1 : 0
    clave = router.state.location.key
  }
  const final = quietas === 2 && saltos <= TOPE ? router.state.location.pathname : null
  unmount()
  return final
}

const ROLES = ['TECNICO', 'LOGISTICA', 'ADMIN', 'RENDIMIENTO']
/** Los 16 conjuntos de roles, con ficha de técnico y sin ella (también los que el servidor no manda, como ADMIN sin LOGISTICA). */
const SESIONES = Array.from({ length: 16 }, (_, n) => ROLES.filter((_r, i) => n & (1 << i)))
  .flatMap((roles) => [null, 5].map((idTec) => ({ roles, idTec, nombre: `${roles.join(' + ') || 'sin roles'}${idTec === null ? ', sin ficha' : ''}` })))

const ENTRADAS = [
  '/', '/reparaciones', '/reparaciones/asignaciones', '/reparaciones/pendientes', '/reparaciones/historial',
  '/reparaciones/historial/glass/editar/G20260912_1', '/reparaciones/historial/pulidos', '/reparaciones/imeis',
  '/reparaciones/imeis/350000000000001', '/stock/pedidos', '/telefonos/stock', '/estadisticas', '/gestion/usuarios', '/no-existe',
]
const DE_LOGISTICA = /^\/reparaciones\/(historial|imeis|asignaciones)/

describe('árbol de rutas', () => {
  it.each(SESIONES)('$nombre: ninguna entrada da vueltas en bucle, y sin LOGISTICA nunca acaba en Historial, IMEIs o Asignaciones', async ({ roles, idTec }) => {
    for (const ruta of ENTRADAS) {
      const final = await dondeAcaba(con(roles, idTec), ruta)
      expect(final, `${ruta} da vueltas`).not.toBeNull()
      expect(['/', '/reparaciones'], ruta).not.toContain(final)
      if (!roles.includes('LOGISTICA')) expect(final, ruta).not.toMatch(DE_LOGISTICA)
    }
  }, 30_000)

  it.each([
    ['ADMIN', con(['LOGISTICA', 'ADMIN', 'RENDIMIENTO'], null), '/reparaciones/historial'],
    ['ADMIN + TECNICO', con(['TECNICO', 'LOGISTICA', 'ADMIN', 'RENDIMIENTO'], 5), '/reparaciones/historial'],
    ['LOGISTICA', con(['LOGISTICA'], null), '/reparaciones/asignaciones'],
    ['TECNICO + LOGISTICA', con(['TECNICO', 'LOGISTICA'], 5), '/reparaciones/asignaciones'],
    ['TECNICO', con(['TECNICO'], 5), '/reparaciones/pendientes'],
    ['TECNICO + RENDIMIENTO', con(['TECNICO', 'RENDIMIENTO'], 5), '/reparaciones/pendientes'],
    ['RENDIMIENTO', con(['RENDIMIENTO'], null), '/estadisticas/rendimiento'],
    ['sin roles', con([], null), '/stock'],
  ] as [string, Sesion, string][])('%s entra en su pantalla', async (_rol, sesion, destino) => {
    expect(await dondeAcaba(sesion, '/')).toBe(destino)
  })

  it.each([
    '/reparaciones/historial', '/reparaciones/historial/editar/R20260916_5', '/reparaciones/historial/glass', '/reparaciones/historial/pulidos',
    '/reparaciones/imeis', '/reparaciones/imeis/350000000000001', '/reparaciones/imeis/350000000000001/editar/R20260916_5',
  ])('el técnico que entra por %s recibe el aviso de permisos y vuelve a Mis pendientes', async (ruta) => {
    const { router } = renderConRouter(ARBOL, { sesion: SESION_TEC, ruta })
    expect(await screen.findByRole('dialog', { name: 'Error' })).toHaveTextContent('No tienes permisos para realizar esta acción.')
    await waitFor(() => expect(router.state.location.pathname).toBe('/reparaciones/pendientes'))
  })

  it('con LOGISTICA se abren Historial, IMEIs y sus formularios de editar', async () => {
    const sesion = con(['LOGISTICA'], null)
    for (const ruta of [
      '/reparaciones/historial', '/reparaciones/historial/editar/R20260916_5', '/reparaciones/historial/glass/editar/G20260912_1',
      '/reparaciones/historial/pulidos', '/reparaciones/imeis', '/reparaciones/imeis/350000000000001/editar/R20260916_5',
    ]) expect(await dondeAcaba(sesion, ruta)).toBe(ruta)
  })
})
```

- [ ] **Step 6: Verla fallar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/app/router.test.tsx
```

Se espera: falla el fichero entero: `router.tsx` no exporta `rutas` y usa un `RequiereSupertecnico` que ya no existe.

- [ ] **Step 7: `src/app/router.tsx`**

Línea 1:

```tsx
import { createBrowserRouter, Navigate, type RouteObject } from 'react-router'
```

La línea de `@/modules/taller/rutas`:

```tsx
import { InicioReparaciones, RequiereSupertecnicoOAdmin, RequiereTecnico } from '@/modules/taller/rutas'
```

`export const router = createBrowserRouter([` pasa a:

```tsx
/** El árbol, aparte del router, para probar sus guardas (router.test.tsx). */
export const rutas: RouteObject[] = [
```

y el cierre del fichero, `])`, a:

```tsx
]

export const router = createBrowserRouter(rutas)
```

El bloque de `/reparaciones/asignaciones` (el primer `RequiereSupertecnicoOAdmin`) pasa a:

```tsx
          {
            // Asignaciones y, desde la 1.21.0, Historial e IMEIs con sus formularios de editar: solo con LOGISTICA.
            element: <RequiereSupertecnicoOAdmin />,
            children: [
              { path: '/reparaciones/asignaciones', element: <AsignacionesPage /> },
              {
                path: '/reparaciones/historial',
                element: <HistorialPage tipo="REPARACION" />,
                children: [{ path: 'editar/:idRep', element: <FormularioEditarRuta origen="historial" /> }],
              },
              {
                path: '/reparaciones/historial/glass',
                element: <HistorialPage tipo="GLASS" />,
                children: [{ path: 'editar/:idRep', element: <FormularioEditarRuta origen="historial-glass" /> }],
              },
              { path: '/reparaciones/historial/pulidos', element: <HistorialPulidosPage /> },
              { path: '/reparaciones/imeis', element: <ImeisPage /> },
              {
                path: '/reparaciones/imeis/:imei',
                element: <ImeiDetallePage />,
                children: [{ path: 'editar/:idRep', element: <FormularioEditarRuta origen="imei" /> }],
              },
            ],
          },
```

Y se borran, detrás del bloque de `RequiereTecnico` y antes de `{ path: '/stock', … }`, las cinco entradas sueltas que ahora están dentro:
`/reparaciones/historial`, `/reparaciones/historial/glass`, `/reparaciones/historial/pulidos`, `/reparaciones/imeis` y `/reparaciones/imeis/:imei`.

- [ ] **Step 8: Verla pasar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/app/router.test.tsx src/modules/taller/rutas.test.tsx
```

Se espera: todo en verde. Comprobación de que la prueba del bucle muerde: cambia un momento el último `return '/stock'` de `rutaInicio` por
`return '/reparaciones/historial'`; «sin roles, sin ficha» tiene que fallar con «da vueltas» y no quedarse colgada. Deshazlo.

- [ ] **Step 9: El menú: las pruebas, primero**

`src/app/shell/navegacion.test.ts`:

- Línea 11: `['reparaciones', 'Reparaciones', ['Pendientes']],`
- En la prueba de Estadísticas, su última comprobación:

```ts
    // 1.21.0: sin LOGISTICA ni TECNICO, el grupo Reparaciones se queda sin pestañas y no sale.
    expect(gruposNav(SESION_RENDIMIENTO).map((g) => g.id)).toEqual(['stock', 'estadisticas', 'clientes', 'gestion'])
```

- En «sin sesión: sin Gestión y sin números»:

```ts
    expect(grupos.map((g) => g.id)).toEqual(['stock', 'clientes'])
```

`src/app/shell/SubNav.test.tsx`:

- En «en cualquier ruta salen todos los grupos del rol…»:

```tsx
    expect(columna().getAllByRole('link').map((l) => l.textContent)).toEqual(['Pendientes', 'Stock actual', 'Listado'])
```

- En «en Reparaciones pinta los enlaces del rol y el badge…», la línea del enlace «IMEIs» pasa a:

```tsx
    expect(screen.queryByRole('link', { name: 'Historial' })).not.toBeInTheDocument()
    expect(screen.queryByRole('link', { name: 'IMEIs' })).not.toBeInTheDocument()
```

- En «el badge no se pinta a cero» (sesión de supertécnico), detrás de la comprobación del `href` de Asignaciones:

```tsx
    expect(screen.getByRole('link', { name: 'IMEIs' })).toHaveAttribute('href', '/reparaciones/imeis')
```

- En «plegada: sin cabeceras, todos los iconos…» (sin sesión):

```tsx
    expect(within(nav).getAllByRole('link').map((l) => l.getAttribute('aria-label'))).toEqual(['Stock · Stock actual', 'Clientes · Listado'])
    expect(nav.querySelectorAll('div[aria-hidden="true"].h-px')).toHaveLength(1)
```

- En «abierta, el número sigue detrás del nombre, como antes», la ruta pasa de `'/reparaciones/historial'` a `'/clientes'`:

```tsx
    renderConProviders(<SubNav />, { sesion: SESION_TEC, ruta: '/clientes' })
```

`src/app/shell/MenuMovil.test.tsx`:

- En «el ☰ abre el menú…»:

```tsx
    expect(menu().getAllByRole('link').map((l) => l.textContent)).toEqual(['Pendientes', 'Stock actual', 'Listado'])
```

- En «los grupos plegados son la misma preferencia…», el clic en Reparaciones y lo que comprueba (con «Historial» ya no probaría nada):

```tsx
    expect(menu().getByRole('link', { name: /Pendientes/ })).toBeInTheDocument()
    await userEvent.click(menu().getByRole('button', { name: /^Reparaciones/ }))
    expect(menu().queryByRole('link', { name: /Pendientes/ })).toBeNull()
```

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/app/shell/navegacion.test.ts src/app/shell/SubNav.test.tsx src/app/shell/MenuMovil.test.tsx
```

Se espera: fallan solo las que miran los grupos sin pestañas (RENDIMIENTO y «sin sesión» en `navegacion.test.ts`, y el número de líneas de
«plegada» en `SubNav.test.tsx`). Las demás ya pasan por el paso 3.

- [ ] **Step 10: `src/app/shell/navegacion.ts`: un grupo sin pestañas no sale**

El último `return grupos` de `gruposNav` pasa a:

```ts
  // 1.21.0: Reparaciones se queda sin pestañas para quien no es ni técnico ni logística; una cabecera sola no sale.
  return grupos.filter((g) => g.enlaces.length > 0)
```

Repite la orden del paso 9. Se espera: todo en verde.

- [ ] **Step 11: Stock de teléfonos: la prueba, primero**

En `src/modules/telefonos/stock/StockTelefonosPage.test.tsx`, el import de `@/test/render` y el ayudante `abrir`:

```tsx
import { renderConProviders, SESION_SUPER, SESION_TEC } from '@/test/render'
```

```tsx
const abrir = (sesion = SESION_SUPER) => renderConProviders(<StockTelefonosPage />, {
  sesion, ruta: '/telefonos/stock',
  rutas: <Route path="/reparaciones/imeis/:imei" element={<DetalleFalso />} />,
})
```

Y detrás de «el IMEI de una fila abre el detalle diciendo que viene del stock»:

```tsx
  it('sin LOGISTICA ni la fila ni su IMEI abren el detalle (1.21.0)', async () => {
    const user = userEvent.setup()
    abrir(SESION_TEC)
    await user.click(await screen.findByRole('button', { name: 'Abrir 350000000000005' }))
    await user.dblClick(filas()[0])
    expect(screen.queryByText(/^Detalle del IMEI/)).not.toBeInTheDocument()
    expect(screen.getByRole('heading', { name: 'Stock de teléfonos' })).toBeInTheDocument()
  })
```

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/telefonos/stock/StockTelefonosPage.test.tsx
```

Se espera: falla la nueva (se abre el detalle).

- [ ] **Step 12: `StockTelefonosPage.tsx`**

Imports (con los demás de `@/shared`):

```tsx
import { useSession } from '@/shared/session/SessionProvider'
import { tiene } from '@/shared/session/roles'
```

La línea de `const abrir = useCallback(…)` pasa a:

```tsx
  // 1.21.0: el detalle del IMEI es de LOGISTICA; sin ella no se abre.
  const conLogistica = tiene(useSession().sesion, 'LOGISTICA')
  const abrir = useCallback((imeiSn: string) => {
    if (conLogistica) navigate(`/reparaciones/imeis/${encodeURIComponent(imeiSn)}`, { state: { desde: '/telefonos/stock' } })
  }, [navigate, conLogistica])
```

Repite la orden del paso 11. Se espera: todo en verde.

- [ ] **Step 13: El aviso del formulario: las pruebas, primero**

En `src/modules/taller/formulario/guardadosDudosos.test.ts`, añade `textoCambiosNoGuardados` al import de `./guardadosDudosos`:

```ts
import { accionEnvioGuardado, cambioTrasElFallo, clasificarFallo, textoCambiosNoGuardados, textoReenvioFallido, type EnvioFila } from './guardadosDudosos'
```

y, detrás de la prueba «el aviso distingue el rechazo de lo que sigue en duda»:

```ts
  it('lo cambiado después del fallo se corrige en el historial con LOGISTICA; sin ella, lo hace logística (1.21.0)', () => {
    const comun = 'Ya consta guardado con los datos del primer intento: «Batería», «Cámara».\nLo que cambiaste después no se ha guardado. '
    expect(textoCambiosNoGuardados(['«Batería»', '«Cámara»'], true)).toBe(`${comun}Si hay que corregirlo, se hace desde el historial.`)
    expect(textoCambiosNoGuardados(['«Batería»', '«Cámara»'], false)).toBe(`${comun}Si hay que corregirlo, díselo a logística.`)
  })
```

En `src/modules/taller/formulario/useGuardado.test.tsx`, en las dos pruebas «fila cambiada tras el fallo…» (con `SESION_TEC`), justo detrás de cada
`expect(await screen.findByText(/Ya consta guardado con los datos del primer intento: «Batería»/)).toBeInTheDocument()`:

```tsx
    expect(screen.getByText(/Si hay que corregirlo, díselo a logística\./)).toBeInTheDocument()
    expect(screen.queryByText(/desde el historial/)).not.toBeInTheDocument()
```

Y detrás de la segunda de esas pruebas («…tampoco la escribe dos veces»), dentro del mismo `describe`:

```tsx
  it('con LOGISTICA, el aviso de lo cambiado tras el fallo sigue mandando al historial', async () => {
    filasConRespuestaPerdida()
    renderConProviders(<ArnesAccion onGuardado={() => {}} />, { sesion: SESION_SUPER })
    await pulsar('sumar')
    await pulsar('guardar fila')
    await pulsar('guardar fila')
    await aceptar()
    await pulsar('sumar')
    await pulsar('guardar fila')
    await pulsar('guardar fila')
    expect(await screen.findByText(/Si hay que corregirlo, se hace desde el historial\./)).toBeInTheDocument()
  })
```

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/taller/formulario/guardadosDudosos.test.ts src/modules/taller/formulario/useGuardado.test.tsx
```

Se espera: fallan la nueva de `guardadosDudosos` y las dos de «fila cambiada tras el fallo». La de LOGISTICA ya pasa.

- [ ] **Step 14: `guardadosDudosos.ts` y `useGuardado.ts`**

`guardadosDudosos.ts`, la función entera:

```ts
/** Quien no tiene LOGISTICA no entra en el historial (1.21.0): se le manda a logística. */
export function textoCambiosNoGuardados(nombres: string[], conLogistica: boolean): string {
  const corregir = conLogistica ? 'Si hay que corregirlo, se hace desde el historial.' : 'Si hay que corregirlo, díselo a logística.'
  return `Ya consta guardado con los datos del primer intento: ${nombres.join(', ')}.\nLo que cambiaste después no se ha guardado. ${corregir}`
}
```

`useGuardado.ts`:

- Import, debajo del de `SessionProvider`:

```ts
import { tiene } from '@/shared/session/roles'
```

- Debajo de `const idTecSesion = sesion?.idTec ?? 0`:

```ts
  const conLogistica = tiene(sesion, 'LOGISTICA')
```

- Las tres llamadas:

```ts
    if (cambiada) mostrarError(textoCambiosNoGuardados([envio.nombre], conLogistica))
```
```ts
        const avisos = cambiadas.length > 0 ? [textoCambiosNoGuardados(cambiadas, conLogistica)] : []
```
```ts
    mostrarError(`${textoCambiosNoGuardados(cambiadas, conLogistica)}\n\nLa asignación no se ha terminado: revísala y vuelve a terminar.`)
```

Repite la orden del paso 13. Se espera: todo en verde.

- [ ] **Step 15: Todo lo de la tarea, tipos y lint**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/app src/modules/taller/rutas.test.tsx src/modules/taller/formulario src/modules/telefonos/stock/StockTelefonosPage.test.tsx
bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx tsc -b
npx eslint src/app/router.tsx src/app/router.test.tsx src/app/shell/navegacion.ts src/modules/taller/rutas.tsx src/modules/taller/rutas.test.tsx src/modules/taller/formulario/guardadosDudosos.ts src/modules/taller/formulario/useGuardado.ts src/modules/telefonos/stock/StockTelefonosPage.tsx
```

Se espera: pruebas en verde y ni un error de tipos ni de lint en estos ficheros. Si `tsc` señala ficheros de otra tarea de web a medio hacer, no se
tocan: se dice en el informe.

- [ ] **Step 16: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
F="src/app/router.tsx src/app/router.test.tsx src/app/shell/navegacion.ts src/app/shell/navegacion.test.ts src/app/shell/SubNav.test.tsx src/app/shell/MenuMovil.test.tsx src/modules/taller/rutas.tsx src/modules/taller/rutas.test.tsx src/modules/taller/formulario/guardadosDudosos.ts src/modules/taller/formulario/guardadosDudosos.test.ts src/modules/taller/formulario/useGuardado.ts src/modules/taller/formulario/useGuardado.test.tsx src/modules/telefonos/stock/StockTelefonosPage.tsx src/modules/telefonos/stock/StockTelefonosPage.test.tsx"
git add $F && git commit -m "feat(permisos): Historial e IMEIs solo con LOGISTICA y entrada por rol sin bucles" -- $F
```

---

### Task W7: «Mejor tramo» en vez de «racha» para las mejores jornadas

Se trabaja en `C:/Users/dev/Documents/wt/web-progreso` (**W**, compartido: solo se tocan y se guardan los ficheros de esta lista). Rutas
relativas a él; órdenes desde ahí (Git Bash). En pantalla, «racha» queda solo para los días seguidos al 100 %.

**Files:**
- Modify: `src/modules/estadisticas/rendimiento/TabTecnicos.tsx` (líneas 6, 43, 49, 54, 55, 60, 62, 142, 143 y 144)
- Modify: `src/modules/estadisticas/rendimiento/TabObjetivos.tsx` (líneas 13, 15, 34, 89, 91, 94 y 127)
- Modify: `src/modules/estadisticas/PestanaMetodo.tsx` (líneas 46 y 47)
- Test (create): `src/modules/estadisticas/mejorTramo.test.ts`
- Test (modify): `src/modules/estadisticas/rendimiento/TabTecnicos.test.tsx`, `src/modules/estadisticas/rendimiento/TabObjetivos.test.tsx`,
  `src/modules/estadisticas/PestanaMetodo.test.tsx`

**Interfaces:**
- Consumes: los campos de la API tal cual (`racha`, `rachaDesde`, `rachaHasta`, `rachaDias`). **No cambian de nombre**, ni la API, ni el cálculo.
- Produces: solo textos. El error de los límites dice lo mismo que el del servidor (tarea S4): «Las jornadas del mejor tramo van de 5 a 120.»

- [ ] **Step 1: Las pruebas con los textos nuevos**

Crea `src/modules/estadisticas/mejorTramo.test.ts`:

```ts
import { describe, expect, it } from 'vitest'

/** 1.21.0 (spec progreso-tecnicos §9): en estas pantallas «racha» pasa a «mejor tramo»; «racha» queda para los días al 100 %.
 *  Los campos de la API se siguen llamando `racha…` y los comentarios nombran el spec antiguo: no cuentan. */
const fuentes = import.meta.glob(
  ['./rendimiento/TabTecnicos.tsx', './rendimiento/TabObjetivos.tsx', './PestanaMetodo.tsx'],
  { query: '?raw', import: 'default', eager: true },
) as Record<string, string>

const sinCodigo = (t: string) => t.replace(/\/\*[\s\S]*?\*\//g, '').replace(/\/\/.*/g, '').replace(/\.racha\w*/g, '')

describe('«mejor tramo»', () => {
  it('se revisan los tres ficheros', () => {
    expect(Object.keys(fuentes)).toHaveLength(3)
  })

  it.each(Object.keys(fuentes))('%s no enseña «racha»', (f) => {
    expect(sinCodigo(fuentes[f]).match(/.{0,40}racha.{0,20}/gi)).toBeNull()
  })
})
```

`TabTecnicos.test.tsx`:

- `TEXTO_CABECERA`:

```tsx
const TEXTO_CABECERA = 'media de los mejores tramos 17,7 · mejor: Técnico A (mejor tramo 21,0 · mejor semana 24,0) · referencia 22,5'
```

- «columnas Racha y Mejor semana con sus fechas»: el título pasa a `'columnas Mejor tramo y Mejor semana con sus fechas'` y la cabecera a:

```tsx
    expect(within(tabla).getByRole('columnheader', { name: 'Mejor tramo' })).toBeInTheDocument()
```

- «si el mejor ya no está entre las filas…»:

```tsx
    expect(await screen.findByText('media de los mejores tramos 17,7 · mejor: 21,0 · mejor semana 24,0 · referencia 22,5')).toBeInTheDocument()
```

- «al pulsar un técnico, la cuenta de su objetivo con racha, media y referencia…»: el título dice «con mejor tramo, media y referencia», y:

```tsx
    expect(screen.getByText(/Mejor tramo: 20 jornadas seguidas del 06\/10 al 12\/11/)).toBeInTheDocument()
```

- «el mejor ve primero de dónde sale la referencia»:

```tsx
    expect(screen.getByText('Es el mejor del equipo: referencia = (mejor semana 24,0 + mejor tramo 21,0) ÷ 2 = 22,5')).toBeInTheDocument()
```

- El `it.each` siguiente: el caso pasa a `'con la mejor semana por debajo del mejor tramo'`, el título a `'el mejor %s: la referencia es su mejor tramo'`, y:

```tsx
    expect(screen.getByText('Es el mejor del equipo: referencia = su mejor tramo (21,0)')).toBeInTheDocument()
```

- «sin racha: aún no tiene racha ni objetivo» pasa a titularse `'sin mejor tramo: aún no tiene mejor tramo ni objetivo'`, y:

```tsx
    expect(screen.getByText('Con menos de 20 jornadas aún no tiene mejor tramo ni objetivo')).toBeInTheDocument()
```

- «la explicación usa los valores con que se calculó el mes…»:

```tsx
    expect(screen.getByText(/Mejor tramo: 20 jornadas seguidas del 06\/10 al 12\/11/)).toBeInTheDocument()
```
```tsx
    expect(screen.getByText('Con menos de 20 jornadas aún no tiene mejor tramo ni objetivo')).toBeInTheDocument()
```

- «un mes sin valores guardados explica con los de Objetivos»:

```tsx
    expect(screen.getByText(/Mejor tramo: 25 jornadas seguidas del 06\/10 al 12\/11/)).toBeInTheDocument()
```
```tsx
    expect(screen.getByText('Con menos de 25 jornadas aún no tiene mejor tramo ni objetivo')).toBeInTheDocument()
```

- Una prueba nueva detrás de «el mejor ve primero de dónde sale la referencia», para el caso sin nada que sumar:

```tsx
  it('si ni la media ni la referencia lo superan, su objetivo es su mejor tramo', async () => {
    server.use(http.get('*/api/rendimiento/tecnicos', () => HttpResponse.json({ ...VISTA, referencia: 21.0 })))
    const user = userEvent.setup()
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    await user.click(await screen.findByRole('button', { name: /Técnico A/ }))
    expect(screen.getByText('Su objetivo es su mejor tramo: 21,4')).toBeInTheDocument()
  })
```

`TabObjetivos.test.tsx`:

- «cuatro campos con los nombres nuevos…»:

```tsx
    expect(await screen.findByLabelText('Peso de la media de los mejores tramos (%)')).toHaveValue('10')
```
```tsx
    expect(screen.getByLabelText('Jornadas seguidas del mejor tramo')).toHaveValue('20')
```
```tsx
    expect(screen.getByText('objetivo = mejor tramo + 10 % × (media de los mejores tramos − mejor tramo) + 25 % × (referencia − mejor tramo), cada parte solo si es positiva')).toBeInTheDocument()
```

- «la vista previa enseña racha y mejor semana» pasa a titularse `'la vista previa enseña mejor tramo y mejor semana'`, y:

```tsx
    expect(within(tabla).getByRole('columnheader', { name: 'Mejor tramo' })).toBeInTheDocument()
```

- Una prueba nueva detrás de «los dos pesos juntos tienen que sumar menos de 100»:

```tsx
  it('las jornadas del mejor tramo van de 5 a 120, con el mismo texto que el servidor', async () => {
    server.use(http.get('*/api/rendimiento/objetivos', () => HttpResponse.json(GUARDADOS)))
    const user = userEvent.setup()
    renderConProviders(<TabObjetivos />, { sesion: SESION_RENDIMIENTO })
    const campo = await screen.findByLabelText('Jornadas seguidas del mejor tramo')
    await user.clear(campo)
    await user.type(campo, '4')
    expect(screen.getByRole('alert')).toHaveTextContent('Las jornadas del mejor tramo van de 5 a 120.')
    expect(screen.getByRole('button', { name: 'Guardar' })).toBeDisabled()
  })
```

`PestanaMetodo.test.tsx`:

- «la tabla de objetivos enseña nivel, racha y objetivo, sin «mantener»»: el título dice «nivel, mejor tramo y objetivo», y:

```tsx
    for (const c of ['Nivel del año', 'Mejor tramo', 'Objetivo de puntos/jornada']) expect(within(t).getByRole('columnheader', { name: c })).toBeInTheDocument()
```

- «la nota de objetivos no da un número fijo de jornadas…»:

```tsx
    expect(nota).toHaveTextContent('((su mejor semana + su mejor tramo) ÷ 2, o su mejor tramo si no tiene semana válida o su semana queda por debajo)')
```

- «un solo grupo Taller…»:

```tsx
      'TécnicoNivel del añoMejor tramoObjetivo de puntos/jornada', 'Taller', 'Técnico A15,016,017,8', 'Técnico Nsin datos suficientes',
```

- [ ] **Step 2: Verlas fallar**

```bash
cd C:/Users/dev/Documents/wt/web-progreso && VITEST_MAX_WORKERS=2 bash C:/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso/turno.sh web npx vitest run src/modules/estadisticas/mejorTramo.test.ts src/modules/estadisticas/rendimiento/TabTecnicos.test.tsx src/modules/estadisticas/rendimiento/TabObjetivos.test.tsx src/modules/estadisticas/PestanaMetodo.test.tsx
```

Se espera: `mejorTramo.test.ts` falla en los tres ficheros enseñando los trozos con «racha», y fallan las pruebas cambiadas de las tres pantallas.

- [ ] **Step 3: `TabTecnicos.tsx`**

Línea 6:

```tsx
const CABECERAS = ['Técnico', 'Nivel', 'Mejor tramo', 'Mejor semana', 'Objetivo', 'Este mes', 'Mes anterior', 'Esta semana', 'Semana anterior', 'Horas extra']
```

Línea 43 (comentario):

```tsx
/** Cómo sale el objetivo del técnico (spec §8): su mejor tramo (`racha` en la API), más una parte de lo que la media y la referencia lo superan. */
```

Línea 49:

```tsx
    lineas.push({ texto: `Con menos de ${obj.minObjetivo} jornadas aún no tiene mejor tramo ni objetivo` })
```

Líneas 54 y 55:

```tsx
        ? `Es el mejor del equipo: referencia = (mejor semana ${fmt(v.semanaMejor)} + mejor tramo ${fmt(v.mejor)}) ÷ 2 = ${fmt(v.referencia)}`
        : `Es el mejor del equipo: referencia = su mejor tramo (${fmt(v.referencia)})` })
```

Línea 60:

```tsx
    lineas.push({ cuenta: true, texto: terminos.length === 0 ? `Su objetivo es su mejor tramo: ${fmt(f.objetivo)}` : `${[fmt(f.racha), ...terminos].join(' + ')} = ${fmt(f.objetivo)}` })
```

Línea 62:

```tsx
    lineas.push({ texto: `Mejor tramo: ${obj.minObjetivo} jornadas seguidas del ${dm(f.rachaDesde)} al ${dm(f.rachaHasta)} (${f.rachaDias} días)${semana} · Nivel: ${fmt(f.nivel)} en ${fmt(f.jornadas, 0)} jornadas del año` })
```

Líneas 142 a 144:

```tsx
  const partes = [`media de los mejores tramos ${fmt(v.media)}`]
  if (mejor) partes.push(`mejor: ${mejor.nombre} (mejor tramo ${fmt(v.mejor)} · mejor semana ${fmt(v.semanaMejor)})`)
  else if (v.mejor != null) partes.push(`mejor: ${fmt(v.mejor)} · mejor semana ${fmt(v.semanaMejor)}`)
```

- [ ] **Step 4: `TabObjetivos.tsx`**

Líneas 13 y 15:

```tsx
  { id: 'pesoMedia', etiqueta: 'Peso de la media de los mejores tramos (%)', corto: 'Peso de la media de los mejores tramos' },
```
```tsx
  { id: 'minObjetivo', etiqueta: 'Jornadas seguidas del mejor tramo', corto: 'Jornadas seguidas del mejor tramo' },
```

Línea 34:

```tsx
  if (!(v.minObjetivo >= 5 && v.minObjetivo <= 120)) return { valores: null, error: 'Las jornadas del mejor tramo van de 5 a 120.' }
```

Línea 89:

```tsx
          <li><b>Mejor tramo</b>: {`su mejor media de ${num(data.minObjetivo)} jornadas seguidas del año (los días que no trabaja no la cortan). Con menos de ${num(data.minObjetivo)} jornadas no tiene mejor tramo ni objetivo.`}</li>
```

Línea 91:

```tsx
          <li><b>Referencia</b> = (mejor semana del mejor + mejor tramo del mejor) ÷ 2, o su mejor tramo si no tiene semana válida o su semana queda por debajo. El mejor es el que tiene el mejor tramo más alto entre los que cuentan en el equipo.</li>
```

Línea 94:

```tsx
          {`objetivo = mejor tramo + ${num(data.pesoMedia)} % × (media de los mejores tramos − mejor tramo) + ${num(data.pesoMejor)} % × (referencia − mejor tramo), cada parte solo si es positiva`}
```

Línea 127:

```tsx
                  <th className={TH}>Mejor tramo</th>
```

- [ ] **Step 5: `PestanaMetodo.tsx`**

Líneas 46 y 47:

```tsx
      <Nota>Un solo objetivo en todo el ERP: el del mes de Carga por puntos. Sale de su mejor tramo (sus mejores N jornadas seguidas del último año: las que fija Carga por puntos › Objetivos, 20 de partida), un paso hacia la media de los mejores tramos del equipo y otro hacia la referencia del mejor ((su mejor semana + su mejor tramo) ÷ 2, o su mejor tramo si no tiene semana válida o su semana queda por debajo). Se calcula el día 1 de cada mes con los valores de Objetivos de ese día, que quedan guardados para todo el mes: si el mes se rehace (por ejemplo, al cambiar la tabla de puntos) usa esos mismos valores, y lo que se guarde en Objetivos cuenta desde el día 1 del mes siguiente. El apoyo no tiene objetivo de ritmo.</Nota>
      <Tabla etiqueta="Objetivos de cada técnico" cabeceras={['Técnico', 'Nivel del año', 'Mejor tramo', 'Objetivo de puntos/jornada']}>
```

- [ ] **Step 6: Verlas pasar**

Repite la orden del paso 2. Se espera: todo en verde. Después:

```bash
cd C:/Users/dev/Documents/wt/web-progreso && npx eslint src/modules/estadisticas/mejorTramo.test.ts src/modules/estadisticas/rendimiento/TabTecnicos.tsx src/modules/estadisticas/rendimiento/TabObjetivos.tsx src/modules/estadisticas/PestanaMetodo.tsx
git diff --stat -- src/modules/estadisticas
```

Se espera: sin errores, y en el `diff` solo textos (ningún campo de la API renombrado).

- [ ] **Step 7: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
F="src/modules/estadisticas/mejorTramo.test.ts src/modules/estadisticas/rendimiento/TabTecnicos.tsx src/modules/estadisticas/rendimiento/TabTecnicos.test.tsx src/modules/estadisticas/rendimiento/TabObjetivos.tsx src/modules/estadisticas/rendimiento/TabObjetivos.test.tsx src/modules/estadisticas/PestanaMetodo.tsx src/modules/estadisticas/PestanaMetodo.test.tsx"
git add $F && git commit -m "feat(rendimiento): las mejores jornadas seguidas se llaman «mejor tramo»" -- $F
```

### Task D1: Documentación en el repo raíz

Trabaja en **D** = `C:/Users/dev/Documents/wt/docs-progreso` (rama `docs_progreso_tecnico`). Solo documentación: no hay prueba que falle
antes, pero sí comprobaciones al final. Los módulos cuentan **cómo funciona**, no la historia. Sin nombres de personas, IDs ni cifras reales.

**Files:**
- Create: `docs/decisiones/2026-12-29-progreso-tecnicos.md`
- Modify: `docs/modulos/rendimiento-y-carga.md` (§1 líneas 35-36, §2.6, §2.10 nueva tras §2.9, §3, §5, §7, §8, §9, §10, §11, §12)
- Modify: `docs/modulos/usuarios-y-roles.md` (tabla de roles, «Menú según los roles», pantalla de entrada, §5)
- Modify: `docs/modulos/taller-imeis.md` (tras la primera frase y «Qué mirar si algo falla»)
- Modify: `docs/modulos/web-listas-y-refresco.md` (§2, al final, y §3 «No llevan aviso»)
- Modify: `docs/modulos/web-en-el-movil.md` («Pantallas adaptadas», «Dónde está», «Huecos conocidos»)
- Modify: `docs/modulos/estadisticas.md` (líneas 151-153 y 357), `docs/reglas-de-medicion.md` (línea 187), `docs/README.md` (líneas 23-28)

**Interfaces:**
- Consumes: spec `docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md`; nombres del contrato: `CargaPanelService`
  (`deHoy()`, `compartida()`, `deDiaCerrado(LocalDate)`, `olvidar()`), `CierreDias.cerrarPendientes()`, `ResultadoDia`, `RachaDias`,
  `HistoricoProgreso`, `FotoDia`, `MiProgresoService`, `Dias100Service`; tabla `Progreso_dia`; parámetro `PROGRESO_CERRADO_HASTA`.
- Produces: el ancla «§2.10» de `rendimiento-y-carga.md`, que citan los demás módulos.

> **Aviso:** `estadisticas.md` y `reglas-de-medicion.md` no están en el spec §12. Se tocan solo para que «racha» no signifique dos cosas:
> una frase en cada uno.

- [ ] **Step 1: La decisión**

Crear `docs/decisiones/2026-12-29-progreso-tecnicos.md`:

````markdown
# El técnico ve la misma cifra que el panel, y cada día se guarda al cerrarlo

Fecha: 29/12/2026 · Versión: 1.21.0 · Módulo: [rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§2.10) · Spec:
[2026-12-29-progreso-tecnicos-design.md](../superpowers/specs/2026-12-29-progreso-tecnicos-design.md) · Decisión anterior:
[2026-12-28-salida-del-dia.md](2026-12-28-salida-del-dia.md)

## Contexto

- El técnico solo ve su lista de pendientes. Cómo va su día lo ve quien reparte, en la barra verde del panel de carga.
- El responsable no puede saber cuántos días llegó cada uno al 100 %: el panel solo enseña hoy.
- Un día pasado no se puede volver a calcular. No se guarda qué tenía pendiente cada uno, y lo hecho cambia si cambian la tabla de
  puntos o el horario.

## Decisión

- **Una sola cifra.** La barra del técnico es el «% hecho» del panel (alcance Total), con su mismo redondeo. El panel, la barra y el
  cierre del día sacan la carga de `CargaPanelService`.
- **Solo porcentajes.** La respuesta del técnico no lleva puntos ni la cifra de su objetivo.
- **Una foto por técnico y día** (`Progreso_dia`), que guarda la tarea de cada hora al cerrar el día. La fila dice qué pasó; si suma o
  corta se decide al leer.
- **Racha:** días laborables seguidos al 100 %. Un día con todo terminado, o que no se trabaja, ni suma ni corta.
- **Va en la cabecera de la web**, en todas las pantallas, y el detalle se abre al pulsarla.
- **Historial e IMEIs, solo con LOGISTICA**, en la web y en el servidor.
- **«Racha» es solo la de días.** La mejor media de 20 jornadas se llama «Mejor tramo» en pantalla.

```mermaid
flowchart LR
  C[CargaPanelService] --> P[Panel de carga]
  C --> B[Barra del técnico]
  C --> X[Cierre del día] --> F[(Progreso_dia)]
  F --> R[Racha y mejor racha]
  A[(Ausencias, festivos<br/>y horarios de ahora)] --> R
  R --> B
  R --> D[Días al 100 %]
```

## Por qué

- **Si las dos cifras pudieran ser distintas, habría que explicar cuál vale.** Con un solo cálculo no hay discusión, aunque la barra baje
  cuando el panel baja (por ejemplo, al marcar que sale más tarde).
- **Decidir al leer arregla el pasado solo:** si mañana se marca que ayer no vino, su racha se corrige sin rehacer nada.
- **Un día terminado sin llegar al 100 % no corta** porque el técnico no decide cuánto se le asigna.
- **En la cabecera** se ve desde cualquier pantalla y Mis pendientes no pierde sitio.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Una cifra propia para el técnico (sin las bajadas) | Diría algo distinto del panel |
| Recalcular los días pasados al leer | Faltan los datos de ese día y el resultado cambiaría con la tabla de puntos |
| Guardar en la fila si suma o corta | Marcar después una ausencia obligaría a rehacer filas |
| Usar la fórmula antigua si fallan los puntos | La barra saltaría sin motivo. Se responde 503 y la web deja lo que tenía |
| Una franja en Mis pendientes | Quita sitio a la lista y solo se ve allí |
| Decir al guardar cuánto suma cada trabajo | Enseñaría los puntos por la puerta de atrás |
| Rellenar rachas de antes de la instalación | No hay datos fiables |

## Consecuencias

- El histórico empieza el día que se instala la migración.
- Cada escritura del taller hace que los técnicos conectados pidan su progreso. El cálculo se comparte entre todos: vale hasta la siguiente
  escritura y 10 s como mucho.
- Si el servidor está parado más de 7 días, los más antiguos se quedan sin foto: ni suman ni cortan.
- Un trabajo de varios días guardado de golpe cuenta el día en que se guarda.
- Quien solo tiene TECNICO o RENDIMIENTO deja de ver Historial e IMEIs. Lo que haya que corregir se le dice a logística.

## Cómo volver atrás

Poner la versión anterior del servidor y de la web: no leen `Progreso_dia` ni `PROGRESO_CERRADO_HASTA`, y Historial e IMEIs vuelven a
abrirse. La tabla puede quedarse o borrarse después con `DROP TABLE Progreso_dia`, junto con el parámetro; al borrarla se pierden las
rachas. Si se deja y se vuelve a la 1.21.0, el cierre recupera como mucho los 7 últimos días.
````

- [ ] **Step 2: `rendimiento-y-carga.md`, «racha» y «mejor tramo»**

En la tabla del §1, sustituir las filas «El 100 %» y «El objetivo»:

```markdown
| **El 100 %** | Su objetivo del mes escalado a sus horas de hoy (objetivo × horas de hoy ÷ 8). Sin objetivo (apoyo, o menos jornadas que el mejor tramo), su nivel o la mediana del taller |
| **El objetivo** | Su mejor tramo (la mejor media de 20 jornadas seguidas del año) más una parte de lo que le falta para la media de los mejores tramos y para la referencia del mejor. Se fija el día 1 |
```

y añadir, detrás de la fila «La vista»:

```markdown
| **El progreso** | Lo que ve cada técnico en la cabecera de la web: su «% hecho» del panel y su racha de días al 100 % (§2.10) |
```

En el §2.6, justo antes de la tabla «Medida | Qué es», añadir:

```markdown
**Dos palabras distintas.** La «racha» de este apartado es la mejor media de *N* jornadas seguidas. En pantalla se llama **«Mejor tramo»**;
el código, la base y la API siguen con `racha` (`RACHA`, `P_RACHA`). En pantalla, «racha» es solo la de días seguidos al 100 % (§2.10).
```

- [ ] **Step 3: `rendimiento-y-carga.md`, §2.10 nueva**

Detrás del último párrafo del §2.9 («**Si la carga en puntos falla** (§2.7), `hechoPorTarea` va a `null`…») y antes de «## 3. Quién ve qué»:

````markdown
### 2.10 El progreso del técnico: la foto de cada día y la racha (1.21.0)

Cada técnico del grupo Taller ve en la cabecera de la web su **«% hecho»** del panel (alcance Total) y su **racha**: los días laborables
seguidos al 100 % de su objetivo. El responsable ve los días de todos en la pestaña «Días al 100 %» (§9). Spec:
[2026-12-29-progreso-tecnicos-design.md](../superpowers/specs/2026-12-29-progreso-tecnicos-design.md); el porqué, en la
[decisión del 29/12](../decisiones/2026-12-29-progreso-tecnicos.md).

```mermaid
flowchart LR
  E[Eventos, asignaciones,<br/>horas y objetivo] --> C[CargaPanelService]
  C -->|deHoy| P[Panel de carga]
  C -->|compartida| M[MiProgresoService]
  C -->|deDiaCerrado| X[CierreDias]
  X --> F[(Progreso_dia)]
  F --> H[HistoricoProgreso<br/>+ ResultadoDia]
  A[(Ausencias, festivos<br/>y horarios de ahora)] --> H
  H --> R[RachaDias]
  R --> M
  R --> D[Dias100Service]
  M --> B[Cabecera del técnico]
  D --> T[Pestaña «Días al 100 %»]
```

**La misma cifra que el panel.** El panel, la barra y el cierre calculan la carga en `CargaPanelService` y redondean igual (`Math.round`):
99,5 se ve 100 % y cuenta; 99,49 se ve 99 % y no. Si en el panel baja (sale más tarde, se borra un trabajo), en la barra también.

- **Compartida:** el cálculo es para todos los técnicos a la vez. Vale hasta la siguiente escritura del taller y 10 s como mucho. Se olvida
  **antes** de avisar en directo, para que la petición que provoca el aviso no lea lo viejo.
- **Si la carga en puntos falla**, `GET /api/mi-progreso` responde 503. Aquí no se usa la fórmula de respaldo del §2.7.
- **Nunca salen puntos ni la cifra del objetivo** hacia el técnico, tampoco en la respuesta del servidor.

**La foto** (`Progreso_dia`). Una fila por técnico activo del grupo Taller con horas ese día, también si estaba ausente: los dos porcentajes
ya redondeados, si tenía objetivo, sus horas, sus puntos y los que eran su 100 %. La escribe `CierreDias` al principio de la tarea de cada
hora (§5):

- cierra los días que falten entre `PROGRESO_CERRADO_HASTA` y ayer, del más antiguo al más nuevo, cada uno en su transacción;
- usa los eventos, las horas (con su salida marcada) y el objetivo **del mes de ese día**;
- lo pendiente son las asignaciones de los tres tipos que a medianoche seguían abiertas, aunque se cerraran después;
- cierra como mucho los 7 últimos días. Los anteriores se quedan sin fila y sale un aviso en el log;
- si los puntos no se pueden calcular, el día no se cierra y se reintenta a la hora.

**El resultado de un día** se decide al leer (`ResultadoDia`), con las ausencias, los festivos y los horarios de ese momento. Marcar hoy que
ayer no vino arregla su racha sin rehacer nada.

```mermaid
flowchart TD
  A[Día cerrado] --> B{¿Laborable para él y no ausente?}
  B -->|no| N[Ni suma ni corta]
  B -->|sí| C{¿Hay foto y tenía objetivo?}
  C -->|no| N
  C -->|sí| D{¿100 % o más?}
  D -->|sí| S[Suma un día]
  D -->|no| E{¿Le quedaba trabajo?}
  E -->|no| N
  E -->|sí| R[Corta la racha]
```

- **Racha actual** (`RachaDias`): los días que suman desde el último que corta. **Mejor racha:** la más larga del histórico, contando la que
  está en curso.
- **Hoy** se calcula en vivo y solo puede sumar: con el 100 %, la racha enseña un día más; si no, la que traía. Nunca se corta antes de
  acabar el día.
- **Sin objetivo** (técnico nuevo): ve la barra contra su nivel o la mediana, como en el panel, y no ve la racha.
- **Hoy no viene o no tiene horario:** sin porcentaje, solo la racha.
- **Apoyo:** no ve nada y no tiene foto.
- Lo que está en espera de pieza no cuenta como pendiente, igual que en el panel.

````

- [ ] **Step 4: `rendimiento-y-carga.md`, quién ve qué y la tarea**

En la tabla del §3, detrás de la fila «Panel de carga (porcentajes)»:

```markdown
| Su progreso en la cabecera: su «% hecho» y su racha (§2.10); el apoyo, no | ✓ (solo lo suyo) | | |
```

y detrás de «Estadísticas › Carga por puntos (y editar tablas y pesos)»:

```markdown
| La pestaña «Días al 100 %», con los días de todos (§9) | | | ✓ |
```

En el diagrama del §5, añadir el participante y el primer paso (lo demás no cambia):

```text
    participant T as TareaRendimiento (cada hora)
    participant X as CierreDias
    participant S as RendimientoService
    participant D as Base
    T->>X: cerrarPendientes()
    X->>D: por cada día sin cerrar hasta ayer (7 como mucho): fotos y PROGRESO_CERRADO_HASTA, en una transacción
    T->>S: tareaHoraria()
```

Detrás de la viñeta «Cada paso va por separado…»:

```markdown
- **El cierre de los días va el primero** (§2.10): el día 1 hay que guardar el último día del mes antes de que la calibración y la igualación
  cambien la tabla de puntos. Si falla, queda un aviso en el log, el resto de la tarea sigue y se reintenta en una hora; si pasa un día 1,
  ese día puede cerrarse con la tabla nueva y variar un poco.
```

- [ ] **Step 5: `rendimiento-y-carga.md`, base, API, web, síntomas, pruebas y límites**

§7, en la tabla, detrás de `Salida_dia`:

```markdown
| `Progreso_dia` (1.21.0) | Técnico y fecha (clave): `PCT` y `PCT_PENDIENTE` ya redondeados, `CON_OBJETIVO`, `HORAS`, `PUNTOS`, `CIEN` y `CERRADO_AT`; índice por fecha. Se borra con su técnico |
| `Parametro` `PROGRESO_CERRADO_HASTA` (1.21.0) | El último día cerrado (`yyyyMMdd`) |
```

y al final del §7, detrás del párrafo «**Salida del día** (1.20.0…»:

```markdown
**Progreso de los técnicos** (1.21.0; `sql/migracion-progreso-dia.sql`, aditiva y repetible): crea `Progreso_dia`, vacía, y apunta ayer en
`PROGRESO_CERRADO_HASTA`: el histórico empieza el día de la migración. Va **antes** del servidor nuevo. Vuelta atrás: la versión anterior del
servidor y de la web, que no leen ni la tabla ni el parámetro. Pueden quedarse o borrarse; al borrar la tabla se pierden las rachas.
```

§8, detrás de `PUT /api/tecnicos/{idTec}/salidas`:

```markdown
| `GET /api/mi-progreso` (1.21.0) | TECNICO con ficha | Lo suyo, sin parámetros: `fecha`, `visible` (falso para el apoyo), `mide` (falso si hoy no viene o no tiene horas), `pct`, `terminado`, `conObjetivo`, `racha`, `mejor`, `esRecord` y `dias` (los 9 anteriores a hoy: `SUMA`, `CORTA` o `NEUTRO`). Sin puntos ni objetivo. 503 si la carga en puntos falla |
```

y detrás de `GET /api/rendimiento/tecnicos`:

```markdown
| `GET /api/rendimiento/dias-100?mes=2026-12` (1.21.0) | RENDIMIENTO | Pestaña «Días al 100 %»: por técnico activo de Taller, racha actual, mejor racha, días al 100 % y medidos del mes y del anterior, media, mejor día, sus rachas con lo que cortó cada una, su mejor tramo y objetivo por mes, y los días del mes pedido. Sin `mes`, el actual. 422 si es futuro o anterior al primer día guardado |
```

§9, cambios en «Estadísticas › Carga por puntos»: «Tres pestañas:» pasa a «Cuatro pestañas:»; en la 1, «**racha** con sus fechas» → «**mejor
tramo** con sus fechas», «añade la media de rachas» → «añade la media de los mejores tramos», «media de rachas · mejor (racha y mejor semana)
· referencia» → «media de mejores tramos · mejor (mejor tramo y mejor semana) · referencia» y «de dónde salen racha, mejor semana y nivel» →
«de dónde salen mejor tramo, mejor semana y nivel»; «Puntos» pasa a ser la 3 y «Objetivos» la 4, y en esta «peso de la media de rachas» → «peso
de la media de los mejores tramos», «jornadas seguidas de la racha» → «jornadas seguidas del mejor tramo» y «nivel, racha, mejor semana» →
«nivel, mejor tramo, mejor semana». Entre la 1 y la nueva 3:

```markdown
  2. **Días al 100 %** (1.21.0, `dias100/`): el **resumen por técnico** (racha actual y récord; días al 100 % de este mes y del anterior,
     «7 de 18»; media del mes y mejor día), que se ordena por cada columna; al desplegar una fila salen sus rachas, con el día y el
     porcentaje que cortó cada una, y su mejor tramo y su objetivo mes a mes. Debajo, el **calendario** del mes, con los meses anteriores: un
     cuadro por técnico y día con su porcentaje. Hoy no entra hasta que se cierra. El primer día, el resumen dice «Se llenará a partir de
     mañana». Los días medidos son los laborables con foto, con objetivo y sin ausencia.
```

Y una viñeta nueva al principio de la lista del §9:

```markdown
- **Progreso del técnico** (`src/modules/taller/progreso/`, 1.21.0): en la cabecera, a la izquierda del usuario (y de la campana), un botón con
  el porcentaje, la barra, la llama del día y la racha. Al pulsarlo se abre el detalle: el mensaje, las cinco llamas (solo desde el 100 %), la
  racha, la mejor racha y los últimos diez días. Lo ve quien tiene TECNICO y ficha, también si además es de logística. La chispa sale al 90 %;
  la llama, al 100 %; crece cada 5 % hasta el 150 % y cambia de color al 110, 120, 130 y 150 %. El relleno marca siempre el porcentaje real:
  lo que se mueve por encima es luz. Al llegar al 100 %, cambiar de color, hacer récord o terminarlo todo sale un aviso breve, una vez por
  nivel y día (se guarda en el navegador, por usuario), sin decir cuánto sumó el trabajo. Con la pestaña oculta o con «reducir movimiento»
  en el sistema, todo quieto. Con un servidor anterior (404) o si falla la primera carga, la cabecera se queda como antes.
```

En la viñeta «**En el móvil:**» del §9, añadir al final:

```markdown
  El botón del progreso mide 44 px, con la barra más corta, y su detalle es una hoja desde abajo. En «Días al 100 %», una tarjeta por técnico y
  el calendario con su propio desplazamiento y el nombre fijo.
```

§10, filas nuevas al final de la tabla:

```markdown
| Un técnico no ve su progreso en la cabecera | Que tenga el rol TECNICO y sea del grupo Taller (el apoyo no lo ve). Si no le sale a nadie: la carga en puntos falla (503, §2.7) o el servidor es anterior a la 1.21.0 (404) |
| La barra y el panel no coinciden | El panel tiene que estar en «Total», no en «Pedidos». Si aun así no cuadran, esperar al siguiente refresco: el cálculo compartido dura 10 s como mucho |
| A alguien se le ha cortado la racha y no debería | Ese día en el calendario de «Días al 100 %»: su porcentaje y si le quedaba trabajo. Si no vino, marcarlo en §4: se arregla solo |
| Un día sale sin foto | El log del servidor de esa noche (el cierre se reintenta cada hora) y `PROGRESO_CERRADO_HASTA`. Tras más de 7 días parado, los más antiguos no se recuperan |
| «Días al 100 %» no enseña hoy | Es lo esperado: sale al cerrar el día, en la primera hora del siguiente |
```

§11, viñeta nueva detrás de «**Web, salida del día y burbuja (1.20.0)**…»:

```markdown
- **Progreso de los técnicos (1.21.0):** en el servidor, `rendimiento/{ResultadoDia,RachaDias,HistoricoProgreso,CierreDias,MiProgreso*,
  Dias100*}Test`, los permisos por rol y que el panel, la barra y el cierre dan lo mismo. En la web, `modules/taller/progreso/` y
  `modules/estadisticas/rendimiento/dias100/`. Visual (local): `tests/local/progreso-visual.spec.ts`, las dos vistas a 1600, 1440, 1100, 800 y
  390 px, todos los tramos, que la llama no se corta, sin movimiento y la fluidez con la CPU 4 veces más lenta. Preproducción:
  `tests/e2e/progreso.spec.ts`; que la foto de ayer cuadra con el panel se mira a mano al día siguiente.
```

En esa misma sección, «las tres pestañas y el menú con un solo enlace activo» → «las cuatro pestañas y el menú con un solo enlace activo».

§12, al final:

```markdown
- La racha no mira la calidad ni las incidencias, y no hay rachas de antes de instalar la 1.21.0.
- Entre medianoche y el cierre (menos de una hora), ayer todavía no tiene foto y no cuenta.
- Un trabajo de varios días guardado de golpe cuenta entero el día en que se guarda.
```

- [ ] **Step 6: `usuarios-y-roles.md`**

Fila TÉCNICO de la tabla de roles: «Reparar: «Pendientes», trabajo propio, solicitar piezas» → «Reparar: «Pendientes», trabajo propio, solicitar
piezas y su progreso del día en la cabecera (1.21.0)». Fila LOGÍSTICA: «Gestionar: asignar y corregir trabajos,» → «Gestionar: asignar y corregir
trabajos, Historial e IMEIs (desde la 1.21.0, solo con este rol),».

En «Menú según los roles»:

```markdown
| Reparaciones › Historial, IMEIs | | ✓ | | ✓ |
```

Sustituir el párrafo «**Pantalla de entrada del taller:** …» por:

````markdown
**Historial e IMEIs, solo con LOGÍSTICA** (1.21.0). Sin el rol no salen en el menú; por la dirección sale «No tienes permisos para realizar esta
acción.» y se vuelve a la entrada. Stock de teléfonos ya era solo de LOGISTICA. El servidor responde 403 en
`GET /api/{reparaciones,glass,pulidos}/historial` y en `GET /api/reparaciones/imei/{imei}/ya-reparados`; las demás consultas por IMEI siguen
abiertas al técnico, porque las usa el formulario.

**Pantalla de entrada:**

```mermaid
flowchart TD
  E[Entra en la web] --> A{¿ADMIN?}
  A -->|sí| H[Historial]
  A -->|no| L{¿LOGÍSTICA?}
  L -->|sí| S[Asignaciones]
  L -->|no| T{¿TÉCNICO con ficha?}
  T -->|sí| P[Mis pendientes]
  T -->|no| R{¿RENDIMIENTO?}
  R -->|sí| C[Carga por puntos]
  R -->|no| K[Stock]
```
````

En el §5, fila nueva detrás de «Alguien no ve una pestaña que debería»:

```markdown
| Un técnico ya no ve Historial ni IMEIs | Es lo esperado desde la 1.21.0. Si tiene que consultarlos, darle LOGÍSTICA (da también lo demás de ese rol) |
```

- [ ] **Step 7: `taller-imeis.md`, `web-listas-y-refresco.md`**

`taller-imeis.md`, detrás de la primera frase:

```markdown
Solo con **LOGÍSTICA** (el ADMIN la incluye) desde la 1.21.0, igual que Historial: sin el rol no está en el menú y el servidor responde 403
([usuarios-y-roles.md](usuarios-y-roles.md) §1).
```

y en «Qué mirar si algo falla»:

```markdown
- «No tienes permisos para realizar esta acción.» al abrirla: a esa persona le falta LOGÍSTICA.
```

`web-listas-y-refresco.md`, al final del §2 (antes de «## 3. La etiqueta del pie»):

```markdown
**El progreso del técnico es la excepción** (1.21.0; clave `['carga-tecnicos', 'mia']`). Se vuelve a pedir cuando el panel de carga: tras
cualquier escritura, con los avisos en directo y, de respaldo, cada 30 s. Pero no es una lista que alguien haya abierto, así que **si falla no
abre ningún diálogo**: con datos, se queda lo último que tenía; sin ellos (404 de un servidor anterior, 503 si fallan los puntos), la cabecera
no enseña nada.
```

y en «**No llevan aviso:**», añadir «el progreso del técnico en la cabecera,» delante de «la campana».

- [ ] **Step 8: `web-en-el-movil.md`, `estadisticas.md`, `reglas-de-medicion.md`, `README.md`**

`web-en-el-movil.md`, última fila de «Pantallas adaptadas»:

```markdown
| Progreso del técnico en la cabecera (botón de 44 px entre el logotipo y el usuario, detalle en una hoja desde abajo) y Carga por puntos › «Días al 100 %» (tarjeta por técnico, calendario con su propio desplazamiento) (ver [rendimiento-y-carga.md](rendimiento-y-carga.md) §2.10 y §9) | 1.21.0 |
```

En «Dónde está», detrás de la viñeta de Asignaciones:

```markdown
- Progreso del técnico (1.21.0): `ProgresoCabecera` y `DetalleProgreso` en `src/modules/taller/progreso/`; «Días al 100 %», en
  `src/modules/estadisticas/rendimiento/dias100/`. Prueba `tests/local/progreso-visual.spec.ts`: la cabecera sigue midiendo 64 px y nada se
  monta encima de nada a 390 px.
```

En la lista de Specs, añadir `docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md` (1.21.0). En «Huecos conocidos»:

```markdown
- Progreso del técnico: a 390 px, quien es técnico y de logística lleva además la campana y puede tener «NSYS sin datos». Mirarlo con un móvil
  real.
```

`estadisticas.md`: en la línea 151, «con su nivel (racha, mejor semana,» → «con su nivel (mejor tramo, mejor semana,»; en la 152, «media de
rachas» → «media de los mejores tramos»; en la 153, «quien no tiene racha» → «quien no tiene mejor tramo»; en la 357, «no tiene racha (menos de
20 jornadas» → «no tiene mejor tramo (menos de 20 jornadas».

`reglas-de-medicion.md`, detrás de la viñeta «- **Racha:** …» (líneas 187-189):

```markdown
  En pantalla se llama **«Mejor tramo»**. La «racha» que ven los técnicos es otra: sus días seguidos al 100 %, que no cambian el objetivo.
```

`README.md`, las tres entradas:

```markdown
   - [modulos/taller-imeis.md](modulos/taller-imeis.md): Reparaciones › IMEIs (maestro por IMEI, recuento de trabajos y
     componentes usados en la celda «Trabajos», 1.10.0; solo con LOGÍSTICA desde la 1.21.0).
   - [modulos/usuarios-y-roles.md](modulos/usuarios-y-roles.md): roles que se suman (Técnico, Logística, Rendimiento, Admin), qué ve
     cada uno y por dónde entra, y Gestión › Usuarios (1.4.0), con el horario de cada técnico (1.11.0).
   - [modulos/rendimiento-y-carga.md](modulos/rendimiento-y-carga.md): el panel de carga en puntos (valoración v7), el 100 %
     y el objetivo de cada técnico, Estadísticas › Carga por puntos, los días que no viene y el progreso de cada técnico (la barra
     de la cabecera, la foto de cada día y la racha, 1.21.0).
```

- [ ] **Step 9: Comprobar**

```bash
cd C:/Users/dev/Documents/wt/docs-progreso
grep -n "### 2.10" docs/modulos/rendimiento-y-carga.md                    # una línea, entre §2.9 y §3
grep -c '```' docs/modulos/rendimiento-y-carga.md docs/modulos/usuarios-y-roles.md docs/decisiones/2026-12-29-progreso-tecnicos.md   # pares
sed -n '/^## 9\. En la web/,/^## 10\./p' docs/modulos/rendimiento-y-carga.md | grep -n -i racha   # solo la racha de días
ls docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md docs/decisiones/2026-12-28-salida-del-dia.md
git diff --stat
```

Ver los diagramas en la vista previa de Markdown: ninguno debe dar error.

- [ ] **Step 10: Commit**

```bash
cd C:/Users/dev/Documents/wt/docs-progreso
git add docs/decisiones/2026-12-29-progreso-tecnicos.md docs/modulos/rendimiento-y-carga.md docs/modulos/usuarios-y-roles.md docs/modulos/taller-imeis.md docs/modulos/web-listas-y-refresco.md docs/modulos/web-en-el-movil.md docs/modulos/estadisticas.md docs/reglas-de-medicion.md docs/README.md
git commit -m "docs(progreso): la foto del día, la racha y quién ve Historial e IMEIs (1.21.0)" -- docs/decisiones/2026-12-29-progreso-tecnicos.md docs/modulos/rendimiento-y-carga.md docs/modulos/usuarios-y-roles.md docs/modulos/taller-imeis.md docs/modulos/web-listas-y-refresco.md docs/modulos/web-en-el-movil.md docs/modulos/estadisticas.md docs/reglas-de-medicion.md docs/README.md
```

- [ ] **Step 11: Repaso con el código junto (ola 3)**

D1 se escribe a la vez que el código. Con S8 y W3 aprobadas, contrastar con el código los nombres de clases y pruebas del §2.10 y del §11, los
10 s del cálculo compartido y los 7 días del cierre. Si algo cambió, corregirlo en otro commit de los mismos ficheros.

---

### Task E1: E2E de preprod, prueba visual, paridad y versión 1.21.0 de la web

Trabaja en **W** = `C:/Users/dev/Documents/wt/web-progreso` (rama `dev_progreso_tecnico`), con W1-W7 ya en la rama. Las E2E **no se lanzan en esta
tarea**: solo corren contra preproducción, después del despliegue. Aquí se comprueban con tipos y lint. **Nunca en producción.**

**Files:**
- Create: `tests/local/progreso-visual.spec.ts`
- Create: `tests/e2e/progreso.spec.ts`
- Modify: `tests/local/carga-puntos-visual.spec.ts:455-465` («Mejor tramo»)
- Modify: `tests/e2e/taller.spec.ts:8-54`
- Modify: `tests/e2e/carga-puntos.spec.ts:353-414`
- Modify: `docs/paridad/{historial,imeis,pendientes,shell,formulario}.md`
- Modify: `.env.e2e.example`, `README.md:36-37`, `CHANGELOG.md:7`, `package.json:4`, `package-lock.json:3,9`

**Interfaces:**
- Consumes (servidor): `GET /api/mi-progreso`, `GET /api/rendimiento/dias-100?mes=`, `GET /api/reparaciones/carga-tecnicos` (`total[].pctHecho`),
  `GET`/`PUT /api/tecnicos/{idTec}/salidas`.
- Consumes (web, W3): `.progreso-cabecera` en el `TopBar`; botón y ventana «Tu progreso de hoy»; `data-testid` `progreso-pct`,
  `progreso-mensaje`, `progreso-racha`, `progreso-mejor` y `racha-cabecera`; listas «Llamas de hoy» y «Últimos diez días».
- Consumes (pruebas): `prepararApiFalsa(page, opciones)` y `esperarCarga(page)` de `tests/local/apiFalsa.ts`; `credenciales(varU, varC)` y
  `entrar(page, usuario, clave)` de `tests/e2e/`.
- Produces: nada que use otra tarea.

**Qué E2E y pruebas locales tocan Historial o IMEIs con el técnico**

| Prueba | Qué pasa |
|---|---|
| `tests/e2e/taller.spec.ts` | **Cambia:** el técnico recorría Pendientes → Historial → IMEIs. El recorrido pasa al supertécnico |
| `tests/e2e/roles.spec.ts` | No cambia: sus personas tienen LOGISTICA y siguen viendo Historial e IMEIs |
| `tests/e2e/gestion.spec.ts:24,48` | No cambia: admite cualquiera de las tres entradas y el técnico creado entra en Pendientes |
| `cliente-historial`, `imeis-componentes`, `esim-descripcion`, `columna-lateral`, `formulario` (Editar), `stock-telefonos` | No cambian: entran con el supertécnico o el admin |
| `abrir-glass`, `pulidos`, `pantalla-rota`, `panel-carga`, `roles-stock` | No cambian: el técnico solo pisa Pendientes o Stock |
| `tests/local/*` con sesión de técnico | Ninguna entra en Historial ni en IMEIs |

**Capturas de `escritorio-intacto` que cambian a propósito** (contra la 1.20.0, a 1280, 1366 y 1920):

| Capturas | Por qué |
|---|---|
| `pendientes-reparaciones`, `pendientes-glass`, `pendientes-pulidos`, `formulario-nuevo`, `formulario-eleccion` (15) | Sesión de técnico sin LOGISTICA: la columna pierde «Historial» e «IMEIs». El contenido, 0 px |
| Todas las demás, también las de supertécnico (`pendientes-super`, `pendientes-pulidos-super`, `asignaciones-filas`, `asignar-trabajos`, `asignar-pulido`, `tecnicos-glass`) | **0 px** |

La cabecera nueva no sale en `escritorio-intacto`: su API falsa responde 404 a `/api/mi-progreso` y ahí la cabecera tiene que quedarse como antes.
Se mira en `progreso-visual`. De `carga-puntos-visual` cambian `cp-rendimiento-*` (pestaña nueva y «Mejor tramo»).

> **Aviso:** los textos «Mejor tramo» y los nombres de las tablas son los de W4, W5 y W7. La clase de la llama (`.fuego-llama`) es una
> suposición: el contrato no la fija y W2 no estaba escrita. Se corrige en `NOMBRES` con lo que salga en el Step 1.

- [ ] **Step 1: Comprobar los nombres reales**

```bash
cd C:/Users/dev/Documents/wt/web-progreso
grep -n "className\|data-testid" src/modules/taller/progreso/fuego/BarraFuego.tsx src/modules/taller/progreso/fuego/Llama.tsx
grep -n "Mejor tramo\|mejor tramo\|mejores tramos" src/modules/estadisticas/rendimiento/TabTecnicos.tsx src/modules/estadisticas/rendimiento/TabObjetivos.tsx
grep -rn "aria-label\|etiqueta:" src/modules/estadisticas/rendimiento/RendimientoPage.tsx src/modules/estadisticas/rendimiento/dias100/*.tsx
```

Con eso se ajusta el bloque `NOMBRES` del Step 2 (la clase de la llama es lo único que no fija el contrato) y nada más.

- [ ] **Step 2: La prueba visual**

Crear `tests/local/progreso-visual.spec.ts`:

```ts
import { expect, test, type Locator, type Page } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'
import { PENDIENTES } from './pendientesFalsos'

// El progreso del técnico en la cabecera y «Días al 100 %» (spec 2026-12-29-progreso-tecnicos §6, §7 y §11), con la API falsa y datos inventados.
// Solo local: `npx playwright test -c playwright.local.config.ts progreso-visual`.
//  - Siempre: lo que no depende de una captura (la cabecera no crece ni se monta nada, la llama no se corta, sin desbordes, movimiento).
//  - Con ESCRITORIO_REF (carpeta fuera del repo): además compara capturas (`--update-snapshots` las crea; la primera vez se miran a ojo contra los
//    prototipos). El grupo «igual que en la 1.20.0» necesita sus referencias sacadas de esa versión.

const CON_CAPTURAS = Boolean(process.env.ESCRITORIO_REF)

/** Lo que podría llamarse de otra forma en el código, junto para corregirlo en un solo sitio. */
const NOMBRES = {
  llama: '.fuego-llama',
  pestana: /^Días al 100\s%$/,
  resumen: 'Resumen por técnico',
  calendario: /^Calendario de diciembre/,
}

const ANCHOS = [
  { ancho: 1600, alto: 900 }, { ancho: 1440, alto: 900 }, { ancho: 1100, alto: 800 }, { ancho: 800, alto: 900 }, { ancho: 390, alto: 844 },
] as const

// ── El técnico ────────────────────────────────────────────────────────────────────────────────────────────────────────────

type Resultado = 'SUMA' | 'CORTA' | 'NEUTRO'
type Progreso = {
  fecha: string; visible: boolean; mide: boolean; pct: number | null; terminado: boolean; conObjetivo: boolean
  racha: number; mejor: number; esRecord: boolean; dias: { fecha: string; resultado: Resultado }[]
}

/** Los nueve días anteriores al 14/12 (la HORA_FIJA de la API falsa), del más antiguo al más nuevo: S suma, C corta, N ni una cosa ni la otra. */
const dias = (patron: string) =>
  [...patron].map((c, i) => ({ fecha: `2026-12-${String(5 + i).padStart(2, '0')}`, resultado: ({ S: 'SUMA', C: 'CORTA', N: 'NEUTRO' } as const)[c as 'S' | 'C' | 'N'] }))

/** Un día normal: racha de 4 hasta ayer, y uno más si hoy ya va al 100 %. */
const progreso = (pct: number | null, extra: Partial<Progreso> = {}): Progreso => ({
  fecha: '2026-12-14', visible: true, mide: pct !== null, pct, terminado: false, conObjetivo: true,
  racha: 4 + ((pct ?? 0) >= 100 ? 1 : 0), mejor: 12, esRecord: false, dias: dias('NNSNSSSNN'), ...extra,
})

const TRAMOS = [0, 40, 89, 90, 99, 100, 105, 110, 120, 130, 150, 170]

const CASOS: { nombre: string; p: Progreso; mensaje: string | null }[] = [
  { nombre: 'terminado', p: progreso(71, { terminado: true }), mensaje: 'Todo lo de hoy, terminado.' },
  { nombre: 'record', p: progreso(104, { racha: 13, mejor: 13, esRecord: true }), mensaje: 'Nueva mejor racha: 13 días.' },
  { nombre: 'racha-rota', p: progreso(40, { racha: 0, dias: dias('NNSNSSCNN') }), mensaje: null },
  { nombre: 'sin-objetivo', p: progreso(64, { conObjetivo: false, racha: 0, mejor: 0, dias: dias('NNNNNNNNN') }), mensaje: null },
  { nombre: 'no-viene', p: progreso(null), mensaje: null },
]

/** Lo que no puede salir nunca (spec §6.4 y D14). */
const PROHIBIDO = /Hoy empieza una racha|racha sigue|La marca a batir|Hoy sales a las|Entendido|hacen falta más días|puntos/i

/** Sesión y respuesta de `/api/mi-progreso`, que se puede cambiar a mitad de la prueba. Un número es un código de error. */
async function preparar(page: Page, primera: Progreso | number, opciones: Parameters<typeof prepararApiFalsa>[1] = {}) {
  let respuesta = primera
  await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES, ...opciones })
  await page.route('**/api/mi-progreso', (route) =>
    typeof respuesta === 'number' ? route.fulfill({ status: respuesta, json: {} }) : route.fulfill({ json: respuesta }))
  return { poner: (r: Progreso | number) => { respuesta = r } }
}

const cabecera = (page: Page) => page.locator('header').first()
const indicador = (page: Page) => cabecera(page).locator('.progreso-cabecera')
const boton = (page: Page) => indicador(page).getByRole('button', { name: /^Tu progreso de hoy/ })
const detalle = (page: Page) => page.getByRole('dialog', { name: 'Tu progreso de hoy' })
const aviso = (page: Page) => page.getByTestId('aviso-breve')

/** Al volver a la pestaña, la web vuelve a pedir lo que enseña. */
const refrescar = (page: Page) => page.evaluate(() => window.dispatchEvent(new Event('visibilitychange')))

/** La barra ha llegado a su sitio y el aviso de la celebración, si salió, ya se ha ido. */
async function asentar(page: Page) {
  await page.waitForTimeout(1_800)
  await expect(aviso(page)).toHaveCount(0, { timeout: 10_000 })
}

async function abrir(page: Page, ruta = '/reparaciones/pendientes') {
  await page.goto(ruta)
  await esperarCarga(page)
}

/** Mide 64 px, nada se sale y ninguno de sus elementos se monta en otro. */
async function cabeceraSana(page: Page) {
  const m = await cabecera(page).evaluate((h) => {
    const c = h.getBoundingClientRect()
    const hijos = [...h.children].map((e) => e.getBoundingClientRect()).filter((r) => r.width > 1 && r.height > 0)
      .map((r) => ({ izq: r.left, der: r.right, arr: r.top, aba: r.bottom })).sort((a, b) => a.izq - b.izq)
    return { alto: c.height, arriba: c.top, visible: window.innerWidth, documento: document.documentElement.scrollWidth, hijos }
  })
  expect(m.alto, 'la cabecera no cambia de alto').toBe(64)
  expect(m.arriba).toBe(0)
  expect(m.documento, 'la página no se desborda de lado').toBeLessThanOrEqual(m.visible)
  m.hijos.forEach((r, i) => {
    expect(r.izq, `elemento ${i} de la cabecera, por la izquierda`).toBeGreaterThanOrEqual(0)
    expect(r.der, `elemento ${i} de la cabecera, por la derecha`).toBeLessThanOrEqual(m.visible)
    expect(r.arr, `elemento ${i} de la cabecera, por arriba`).toBeGreaterThanOrEqual(0)
    expect(r.aba, `elemento ${i} de la cabecera, por abajo`).toBeLessThanOrEqual(64)
    if (i > 0) expect(r.izq, `el elemento ${i} tapa al anterior`).toBeGreaterThanOrEqual(m.hijos[i - 1].der - 0.5)
  })
}

/** El dibujo de la llama, entero: dentro de la ventana y de todo antepasado que recorte. Se miden sus formas que se ven, no su caja. */
async function llamaEntera(llama: Locator) {
  await expect(llama).toBeVisible()
  const r = await llama.evaluate((el) => {
    const seVe = (e: Element) => {
      let op = 1
      for (let x: Element | null = e; x && x !== el.parentElement; x = x.parentElement) {
        const s = getComputedStyle(x)
        if (s.display === 'none') return false
        op *= Number(s.opacity)
      }
      return op > 0.05
    }
    const cajas = [...el.querySelectorAll('path, circle, ellipse')].filter(seVe).map((e) => e.getBoundingClientRect()).filter((c) => c.width > 0 && c.height > 0)
    const u = { izq: Math.min(...cajas.map((c) => c.left)), der: Math.max(...cajas.map((c) => c.right)), arr: Math.min(...cajas.map((c) => c.top)), aba: Math.max(...cajas.map((c) => c.bottom)) }
    const recortes: string[] = []
    for (let p = el.parentElement; p && p !== document.body; p = p.parentElement) {
      const s = getComputedStyle(p)
      if (s.overflowX === 'visible' && s.overflowY === 'visible' && s.clipPath === 'none') continue
      const c = p.getBoundingClientRect()
      if (c.left > u.izq + 0.5 || c.right < u.der - 0.5 || c.top > u.arr + 0.5 || c.bottom < u.aba - 0.5) recortes.push(p.className)
    }
    return { formas: cajas.length, ...u, recortes, ancho: window.innerWidth }
  })
  expect(r.formas, 'la llama tiene formas que se ven').toBeGreaterThan(0)
  expect(r.arr, 'la llama no se corta por arriba').toBeGreaterThanOrEqual(-0.5)
  expect(r.izq).toBeGreaterThanOrEqual(-0.5)
  expect(r.der).toBeLessThanOrEqual(r.ancho + 0.5)
  expect(r.recortes, 'ningún contenedor recorta la llama').toEqual([])
}

async function abrirDetalle(page: Page) {
  await boton(page).click()
  await expect(detalle(page)).toBeVisible()
  // Entra con una animación: se espera a que esté en su sitio.
  await page.waitForTimeout(400)
  const c = (await detalle(page).boundingBox())!
  const { width, height } = page.viewportSize()!
  expect(c.x).toBeGreaterThanOrEqual(0)
  expect(c.x + c.width).toBeLessThanOrEqual(width)
  expect(c.y + c.height).toBeLessThanOrEqual(height)
  if (width < 768) {
    expect(c.x, 'en el móvil, una hoja a todo el ancho').toBe(0)
    expect(c.width).toBe(width)
  } else {
    const b = (await boton(page).boundingBox())!
    expect(c.y, 'el panel no tapa el botón').toBeGreaterThanOrEqual(b.y + b.height)
  }
  expect(await detalle(page).evaluate((d) => d.scrollWidth - d.clientWidth), 'el detalle no se desborda de lado').toBeLessThanOrEqual(0)
  await expect(detalle(page)).not.toContainText(PROHIBIDO)
}

async function captura(cosa: Page | Locator, nombre: string) {
  if (!CON_CAPTURAS) return
  await expect(cosa as Locator).toHaveScreenshot(nombre, { maxDiffPixels: 0, animations: 'disabled', timeout: 20_000 })
}

/** Animaciones sin fin que se están moviendo en la cabecera: cuánto dura cada una y qué propiedades cambia. */
const animaciones = (page: Page) =>
  cabecera(page).evaluate((h) => h.getAnimations({ subtree: true })
    .filter((a) => a.playState === 'running' && a.effect?.getComputedTiming().iterations === Infinity)
    .map((a) => ({
      ms: Math.round(Number(a.effect!.getComputedTiming().duration)),
      propiedades: [...new Set((a.effect as KeyframeEffect).getKeyframes().flatMap((k) => Object.keys(k)))]
        .filter((k) => !['offset', 'computedOffset', 'easing', 'composite'].includes(k)),
    })))

for (const { ancho, alto } of ANCHOS) {
  const movil = ancho < 768
  test.describe(`progreso del técnico a ${ancho} px`, () => {
    test.use({ viewport: { width: ancho, height: alto }, hasTouch: movil })

    test('todos los tramos: la cabecera no crece, nada se tapa y la llama no se corta', async ({ page }) => {
      test.setTimeout(300_000)
      // Sin movimiento, la llama está en su postura base: la medida y la captura salen siempre igual.
      await page.emulateMedia({ reducedMotion: 'reduce' })
      const { poner } = await preparar(page, progreso(0))
      for (const pct of TRAMOS) {
        poner(progreso(pct))
        await abrir(page)
        await expect(boton(page)).toHaveAccessibleName(new RegExp(`^Tu progreso de hoy\\. ${pct}\\s%`))
        await expect(indicador(page).getByTestId('progreso-pct')).toHaveText(new RegExp(`^${pct}\\s%$`))
        await asentar(page)
        expect((await boton(page).boundingBox())!.height).toBe(44)
        await cabeceraSana(page)
        if (pct >= 100) await llamaEntera(indicador(page).locator(NOMBRES.llama).first())
        await captura(cabecera(page), `progreso-cabecera-${pct}-${ancho}.png`)
        await abrirDetalle(page)
        await expect(detalle(page).getByRole('list', { name: 'Llamas de hoy' })).toHaveCount(pct >= 100 ? 1 : 0)
        await expect(detalle(page).getByRole('list', { name: 'Últimos diez días' }).getByRole('listitem')).toHaveCount(10)
        if (pct >= 100) await llamaEntera(detalle(page).locator(NOMBRES.llama).first())
        await captura(detalle(page), `progreso-detalle-${pct}-${ancho}.png`)
        await page.keyboard.press('Escape')
        await expect(detalle(page)).toHaveCount(0)
        await expect(boton(page), 'el foco vuelve al botón').toBeFocused()
      }
    })

    for (const { nombre, p, mensaje } of CASOS) {
      test(`caso «${nombre}»`, async ({ page }) => {
        await page.emulateMedia({ reducedMotion: 'reduce' })
        await preparar(page, p)
        await abrir(page)
        await expect(boton(page)).toBeVisible()
        await asentar(page)
        await cabeceraSana(page)
        await expect(indicador(page).getByRole('progressbar')).toHaveCount(p.pct === null ? 0 : 1)
        await expect(indicador(page).getByTestId('racha-cabecera')).toHaveCount(p.conObjetivo ? 1 : 0)
        await captura(cabecera(page), `progreso-cabecera-${nombre}-${ancho}.png`)
        await abrirDetalle(page)
        if (mensaje) await expect(detalle(page).getByTestId('progreso-mensaje')).toContainText(mensaje)
        if (!p.conObjetivo) await expect(detalle(page)).not.toContainText(/objetivo|racha/i)
        await captura(detalle(page), `progreso-detalle-${nombre}-${ancho}.png`)
      })
    }

    test('el caso más apretado: técnico y logística, con campana, «NSYS sin datos», 170 % y racha de dos cifras', async ({ page }) => {
      await page.emulateMedia({ reducedMotion: 'reduce' })
      await preparar(page, progreso(170, { racha: 13, mejor: 13, esRecord: true }), { sesion: 'super', nsys: 'SIN_DATOS' })
      await abrir(page)
      await expect(boton(page)).toBeVisible()
      await asentar(page)
      await expect(cabecera(page).getByRole('link', { name: 'NSYS sin datos' })).toBeVisible()
      await cabeceraSana(page)
      if (!movil) {
        const nombre = (await cabecera(page).getByText('Hola, super_demo').boundingBox())!
        expect(nombre.height, 'el nombre del usuario sigue en una línea').toBeLessThanOrEqual(20)
      }
      await captura(cabecera(page), `progreso-cabecera-apretada-${ancho}.png`)
    })

    test('en otra pantalla (Stock) también está', async ({ page }) => {
      await page.emulateMedia({ reducedMotion: 'reduce' })
      await preparar(page, progreso(92))
      await abrir(page, '/stock')
      await expect(boton(page)).toBeVisible()
      await cabeceraSana(page)
    })

    test('Mis pendientes: su contenido es el mismo con y sin progreso, a 0 px', async ({ page }) => {
      await page.emulateMedia({ reducedMotion: 'reduce' })
      const { poner } = await preparar(page, 404)
      await abrir(page)
      await expect(indicador(page)).toHaveCount(0)
      await cabeceraSana(page)
      const sin = await page.locator('main').screenshot({ animations: 'disabled' })
      poner(progreso(92))
      await abrir(page)
      await expect(boton(page)).toBeVisible()
      await asentar(page)
      const con = await page.locator('main').screenshot({ animations: 'disabled' })
      expect(con.equals(sin), 'el contenido de Mis pendientes no cambia').toBe(true)
    })
  })
}

test.describe('el movimiento', () => {
  test.use({ viewport: { width: 1440, height: 900 } })

  test('el ritmo del pulso es el de su tramo y solo se mueve lo que no recoloca la página', async ({ page }) => {
    test.setTimeout(180_000)
    const { poner } = await preparar(page, progreso(40))
    for (const [pct, ms] of [[40, 3200], [92, 2700], [100, 2500], [110, 2300], [120, 2100], [130, 1950], [150, 1800]] as const) {
      poner(progreso(pct))
      await abrir(page)
      await expect(boton(page)).toBeVisible()
      await asentar(page)
      const a = await animaciones(page)
      expect(a.map((x) => x.ms), `el pulso al ${pct} %`).toContain(ms)
      expect([...new Set(a.flatMap((x) => x.propiedades))].filter((p) => !['transform', 'scale', 'opacity'].includes(p))).toEqual([])
    }
  })

  test('con «reducir movimiento» o con la pestaña oculta, todo quieto', async ({ page }) => {
    await preparar(page, progreso(150))
    await abrir(page)
    await expect(boton(page)).toBeVisible()
    await asentar(page)
    expect((await animaciones(page)).length).toBeGreaterThan(0)
    await page.evaluate(() => {
      Object.defineProperty(document, 'hidden', { configurable: true, get: () => true })
      Object.defineProperty(document, 'visibilityState', { configurable: true, get: () => 'hidden' })
      document.dispatchEvent(new Event('visibilitychange', { bubbles: true }))
    })
    await expect.poll(async () => (await animaciones(page)).length, 'pestaña oculta').toBe(0)

    await page.emulateMedia({ reducedMotion: 'reduce' })
    await abrir(page) // la recarga devuelve la pestaña a visible
    await expect(boton(page)).toBeVisible()
    await asentar(page)
    expect((await animaciones(page)).length, 'reducir movimiento').toBe(0)
  })

  test('la llama en movimiento tampoco se corta', async ({ page }) => {
    await preparar(page, progreso(150))
    await abrir(page)
    await expect(boton(page)).toBeVisible()
    await asentar(page)
    const llama = indicador(page).locator(NOMBRES.llama).first()
    await expect(llama).toBeVisible()
    // Las brasas suben y se deshacen: lo que no puede salirse de la cabecera es el botón ni agrandarla.
    for (let i = 0; i < 20; i++) {
      await cabeceraSana(page)
      await page.waitForTimeout(100)
    }
  })

  test('sube, celebra una vez y baja con el panel, sin decir cuánto sumó', async ({ page }) => {
    const { poner } = await preparar(page, progreso(92))
    await abrir(page)
    await expect(boton(page)).toHaveAccessibleName(/92\s%/)
    await expect(aviso(page)).toHaveCount(0)

    poner(progreso(104))
    await refrescar(page)
    await expect(boton(page)).toHaveAccessibleName(/104\s%/)
    await expect(aviso(page)).toBeVisible()
    await expect(aviso(page)).not.toContainText(/punto|\+\s?\d|12\s%/i)
    await asentar(page)

    // Baja como el panel (sale más tarde): la llama se apaga y no se avisa de nada.
    poner(progreso(62))
    await refrescar(page)
    await expect(boton(page)).toHaveAccessibleName(/62\s%/)
    await page.waitForTimeout(1_500)
    await expect(aviso(page)).toHaveCount(0)

    // Lo recupera: se enciende otra vez sin repetir la celebración. Tampoco al volver a entrar.
    poner(progreso(104))
    await refrescar(page)
    await expect(boton(page)).toHaveAccessibleName(/104\s%/)
    await page.waitForTimeout(1_500)
    await expect(aviso(page)).toHaveCount(0)
    await abrir(page)
    await expect(boton(page)).toBeVisible()
    await page.waitForTimeout(1_500)
    await expect(aviso(page)).toHaveCount(0)
  })

  for (const respuesta of [404, 503, progreso(null, { visible: false, conObjetivo: false, racha: 0, mejor: 0, dias: [] })]) {
    test(`sin nada que enseñar (${typeof respuesta === 'number' ? respuesta : 'Apoyo'}): la cabecera, como antes y sin diálogo`, async ({ page }) => {
      await preparar(page, respuesta)
      await page.goto('/reparaciones/pendientes')
      await expect(page.getByRole('row').nth(1)).toBeVisible()
      await page.waitForTimeout(2_500) // el reintento de un 503 va 1 s después
      await expect(indicador(page)).toHaveCount(0)
      await expect(page.getByRole('dialog').filter({ hasText: 'Sin conexión' })).toHaveCount(0)
      await cabeceraSana(page)
    })
  }
})

// ── Fluidez con la CPU 4 veces más lenta ──────────────────────────────────────────────────────────────────────────────────

type VentanaConNativo = { rafNativo: typeof requestAnimationFrame }

/** Lo que pasa entre un fotograma y el siguiente durante `ms`. */
const fotogramas = (page: Page, ms: number) =>
  page.evaluate((ms) => new Promise<number[]>((listo) => {
    const raf = (window as unknown as VentanaConNativo).rafNativo
    const huecos: number[] = []
    let inicio = 0
    let antes = 0
    const paso = (t: number) => {
      if (inicio === 0) inicio = t
      else huecos.push(t - antes)
      antes = t
      if (t - inicio < ms) raf(paso)
      else listo(huecos)
    }
    raf(paso)
  }), ms)

for (const { ancho, alto } of [{ ancho: 1440, alto: 900 }, { ancho: 390, alto: 844 }]) {
  test(`fluidez a ${ancho} px con la CPU 4 veces más lenta: el fuego no añade tirones`, async ({ page }) => {
    await page.setViewportSize({ width: ancho, height: alto })
    // La API falsa fija el reloj y con él sustituye requestAnimationFrame por un temporizador. Se guarda el de verdad antes: los guiones de
    // inicio del contexto corren en orden y este tiene que ir el primero.
    await page.context().addInitScript(() => {
      (window as unknown as VentanaConNativo).rafNativo = window.requestAnimationFrame.bind(window)
    })
    const { poner } = await preparar(page, 404)
    const cdp = await page.context().newCDPSession(page)
    await cdp.send('Performance.enable')
    const contador = async (nombre: string) => (await cdp.send('Performance.getMetrics')).metrics.find((m) => m.name === nombre)!.value

    const medir = async () => {
      await asentar(page)
      await cdp.send('Emulation.setCPUThrottlingRate', { rate: 4 })
      const [recolocar, tarea] = [await contador('LayoutCount'), await contador('TaskDuration')]
      const huecos = await fotogramas(page, 5_000)
      const r = {
        recolocaciones: (await contador('LayoutCount')) - recolocar,
        ocupada: ((await contador('TaskDuration')) - tarea) / 5,
        largos: huecos.filter((h) => h > 34).length / huecos.length,
        p95: [...huecos].sort((a, b) => a - b)[Math.floor(huecos.length * 0.95)],
      }
      await cdp.send('Emulation.setCPUThrottlingRate', { rate: 1 })
      return r
    }

    await abrir(page)
    const sin = await medir()
    poner(progreso(150)) // la llama azul, la que más piezas mueve
    await abrir(page)
    await expect(boton(page)).toBeVisible()
    const con = await medir()

    const texto = (r: typeof sin) => `p95 ${r.p95.toFixed(1)} ms, ${(100 * r.largos).toFixed(1)} % de fotogramas largos, hilo ocupado ${(100 * r.ocupada).toFixed(0)} %, ${r.recolocaciones} recolocaciones`
    console.log(`fluidez ${ancho} px · sin fuego: ${texto(sin)} · con fuego: ${texto(con)}`)
    expect(con.recolocaciones, 'el pulso no recoloca la página').toBeLessThanOrEqual(sin.recolocaciones + 5)
    expect(con.largos, 'fotogramas de más de 34 ms').toBeLessThanOrEqual(sin.largos + 0.05)
    expect(con.p95).toBeLessThanOrEqual(Math.max(34, sin.p95 * 1.2))
  })
}

// ── Mis pendientes, igual que en la 1.20.0 ────────────────────────────────────────────────────────────────────────────────

test.describe('igual que en la 1.20.0', () => {
  test.skip(!CON_CAPTURAS, 'Sin ESCRITORIO_REF no hay con qué comparar')
  for (const { ancho, alto } of ANCHOS) {
    for (const [ruta, nombre] of [['/reparaciones/pendientes', 'reparaciones'], ['/reparaciones/pendientes/glass', 'glass'], ['/reparaciones/pendientes/pulidos', 'pulidos']] as const) {
      test(`contenido de Mis pendientes (${nombre}) a ${ancho} px`, async ({ page }) => {
        await page.setViewportSize({ width: ancho, height: alto })
        await page.emulateMedia({ reducedMotion: 'reduce' })
        await preparar(page, progreso(92))
        await abrir(page, ruta)
        await asentar(page)
        await captura(page.locator('main'), `pendientes-main-${nombre}-${ancho}.png`)
      })
    }
  }
})

// ── El responsable: «Días al 100 %» ───────────────────────────────────────────────────────────────────────────────────────

type ResultadoDia = 'SUMA' | 'CORTA' | 'TERMINADO' | 'NO_VINO' | 'FESTIVO' | 'SIN_OBJETIVO' | 'SIN_FOTO'
const dia = (fecha: string, resultado: ResultadoDia, pct: number | null = null) => ({ fecha, resultado, pct })
const tramo = (desde: string, hasta: string, n: number, corte: string | null = null, pctCorte: number | null = null) => ({ desde, hasta, dias: n, corte, pctCorte })
const mesTramo = (mes: string, mejorTramo: number, objetivo: number) => ({ mes, mejorTramo, desde: `${mes}-02`, hasta: `${mes}-27`, objetivo })
const MESES = [mesTramo('2026-10', 13.1, 14.2), mesTramo('2026-11', 14, 15.1), mesTramo('2026-12', 14.6, 15.8)]

const fila = (idTec: number, nombre: string, extra: Record<string, unknown> = {}) => ({
  idTec, nombre, conObjetivo: true, jornadas: 96, racha: null, ultimoCorte: null, mejorRacha: null, esteMes: { al100: 0, medidos: 0 },
  mesAnterior: { al100: 0, medidos: 0 }, mediaMes: null, mejorDia: null, rachas: [], meses: MESES, dias: [], ...extra,
})

const RACHAS_B = [
  tramo('2026-12-09', '2026-12-10', 2, '2026-12-11', 72), tramo('2026-12-02', '2026-12-02', 1, '2026-12-03', 88), tramo('2026-11-24', '2026-11-27', 4, '2026-11-30', 95),
  tramo('2026-11-18', '2026-11-19', 2, '2026-11-20', 61), tramo('2026-11-12', '2026-11-16', 3, '2026-11-17', 84), tramo('2026-11-10', '2026-11-10', 1, '2026-11-11', 79),
  tramo('2026-11-05', '2026-11-06', 2, '2026-11-09', 90), tramo('2026-11-02', '2026-11-03', 2, '2026-11-04', 66),
]
const DIAS_100 = {
  hoy: '2026-12-14', desde: '2026-11-02', mes: '2026-12', mesActual: '2026-12', jornadasTramo: 20, festivos: ['2026-12-08', '2026-12-25'],
  tecnicos: [
    fila(1, 'Técnico A', {
      racha: tramo('2026-12-02', '2026-12-11', 7), mejorRacha: tramo('2026-12-02', '2026-12-11', 7), ultimoCorte: '2026-12-01',
      esteMes: { al100: 7, medidos: 8 }, mesAnterior: { al100: 12, medidos: 21 }, mediaMes: 112, mejorDia: { fecha: '2026-12-10', pct: 153 },
      rachas: [tramo('2026-12-02', '2026-12-11', 7), tramo('2026-11-26', '2026-11-30', 3, '2026-12-01', 93)],
      dias: [dia('2026-12-01', 'CORTA', 93), dia('2026-12-02', 'SUMA', 101), dia('2026-12-03', 'SUMA', 108), dia('2026-12-04', 'SUMA', 112), dia('2026-12-07', 'SUMA', 124),
        dia('2026-12-08', 'FESTIVO'), dia('2026-12-09', 'SUMA', 131), dia('2026-12-10', 'SUMA', 153), dia('2026-12-11', 'SUMA', 100)],
    }),
    fila(2, 'Técnico B', {
      mejorRacha: RACHAS_B[2], ultimoCorte: '2026-12-11', esteMes: { al100: 3, medidos: 7 }, mesAnterior: { al100: 14, medidos: 20 }, mediaMes: 91,
      mejorDia: { fecha: '2026-12-09', pct: 109 }, rachas: RACHAS_B,
      dias: [dia('2026-12-01', 'TERMINADO', 82), dia('2026-12-02', 'SUMA', 103), dia('2026-12-03', 'CORTA', 88), dia('2026-12-04', 'NO_VINO'), dia('2026-12-07', 'CORTA', 64),
        dia('2026-12-08', 'FESTIVO'), dia('2026-12-09', 'SUMA', 109), dia('2026-12-10', 'SUMA', 104), dia('2026-12-11', 'CORTA', 72)],
    }),
    fila(4, 'Técnico C', {
      conObjetivo: false, jornadas: 12, meses: [],
      dias: [dia('2026-12-09', 'SIN_OBJETIVO', 58), dia('2026-12-10', 'SIN_OBJETIVO', 71), dia('2026-12-11', 'SIN_FOTO')],
    }),
  ],
}
const PRIMER_DIA = {
  ...DIAS_100, desde: null, tecnicos: DIAS_100.tecnicos.map((t) => fila(t.idTec as number, t.nombre as string, { conObjetivo: t.conObjetivo, jornadas: t.jornadas, meses: t.meses })),
}

/** «Carga por puntos» › «Días al 100 %» como ADMIN. Devuelve los meses que se han pedido. */
async function abrirDias100(page: Page, datos: typeof DIAS_100 | typeof PRIMER_DIA, movil: boolean) {
  const meses: (string | null)[] = []
  await prepararApiFalsa(page)
  await page.route((u) => u.pathname === '/api/rendimiento/dias-100', (route) => {
    const mes = new URL(route.request().url()).searchParams.get('mes')
    meses.push(mes)
    const otro = mes !== null && mes !== datos.mes
    return route.fulfill({ json: otro ? { ...datos, mes, festivos: [], tecnicos: datos.tecnicos.map((t) => ({ ...t, dias: [] })) } : datos })
  })
  await abrir(page, '/estadisticas/rendimiento')
  if (movil) {
    await page.getByRole('combobox', { name: 'Pestaña' }).selectOption('dias-100')
  } else {
    await expect(page.getByRole('tab')).toHaveText(['Técnicos', 'Días al 100 %', 'Puntos', 'Objetivos'])
    await page.getByRole('tab', { name: NOMBRES.pestana }).click()
  }
  await expect(page.getByRole('grid', { name: NOMBRES.calendario })).toBeVisible()
  return meses
}

/** Ni la página ni `main` se desplazan de lado: las tablas anchas lo hacen dentro de su marco. */
async function sinDesborde(page: Page) {
  const r = await page.evaluate(() => {
    const m = document.querySelector('main')!
    return { pagina: document.documentElement.scrollWidth - window.innerWidth, main: m.scrollWidth - m.clientWidth }
  })
  expect(r.pagina, 'la página no se desborda de lado').toBeLessThanOrEqual(0)
  expect(r.main, 'el contenido no se desborda de lado').toBeLessThanOrEqual(0)
}

for (const { ancho, alto } of ANCHOS) {
  const movil = ancho < 768
  test.describe(`«Días al 100 %» a ${ancho} px`, () => {
    test.use({ viewport: { width: ancho, height: alto }, hasTouch: movil })

    test('resumen, desglose y calendario, sin desbordes', async ({ page }) => {
      await page.emulateMedia({ reducedMotion: 'reduce' })
      const meses = await abrirDias100(page, DIAS_100, movil)
      await expect(page.getByRole('heading', { name: NOMBRES.resumen })).toBeVisible()
      if (!movil) await expect(page.getByRole('table', { name: NOMBRES.resumen })).toBeVisible()
      await sinDesborde(page)
      await captura(page.locator('main'), `dias100-${ancho}.png`)

      // Se despliega quien más rachas tiene.
      const abrirB = page.getByRole('button', { name: /Técnico B/ }).first()
      await abrirB.click()
      await expect(abrirB).toHaveAttribute('aria-expanded', 'true')
      await expect(page.getByRole('table', { name: 'Rachas de Técnico B' })).toContainText(/72\s%/)
      await sinDesborde(page)
      await captura(page.locator('main'), `dias100-desglose-${ancho}.png`)
      await abrirB.click()

      // El nombre no se mueve al desplazar el calendario.
      const calendario = page.getByRole('grid', { name: NOMBRES.calendario })
      const nombre = calendario.getByRole('rowheader', { name: /Técnico A/ })
      await nombre.scrollIntoViewIfNeeded()
      const antes = (await nombre.boundingBox())!.x
      const seMueve = await calendario.evaluate((t) => {
        let e: HTMLElement | null = t.parentElement
        while (e && !['auto', 'scroll'].includes(getComputedStyle(e).overflowX)) e = e.parentElement
        if (!e || e.tagName === 'MAIN') return false
        e.scrollLeft = e.scrollLeft > 0 ? 0 : 200
        return e.scrollWidth > e.clientWidth
      })
      if (movil) expect(seMueve, 'el calendario se desplaza en su propio marco').toBe(true)
      expect(Math.abs((await nombre.boundingBox())!.x - antes), 'el nombre se queda fijo').toBeLessThanOrEqual(1)

      await page.getByRole('button', { name: 'Mes anterior' }).click()
      await expect.poll(() => meses).toContain('2026-11')
      await expect(page.getByRole('grid', { name: /^Calendario de noviembre/ })).toBeVisible()
      await sinDesborde(page)
    })

    test('el primer día', async ({ page }) => {
      await page.emulateMedia({ reducedMotion: 'reduce' })
      await abrirDias100(page, PRIMER_DIA, movil)
      await expect(page.getByText('Se llenará a partir de mañana')).toBeVisible()
      await expect(page.getByText(/undefined|NaN|null/)).toHaveCount(0)
      await sinDesborde(page)
      await captura(page.locator('main'), `dias100-primer-dia-${ancho}.png`)
    })
  })
}
```

- [ ] **Step 3: Lanzarla sin capturas y arreglar lo que salga**

Antes, comprobar que nadie sirve ya en el 5199 (`curl -sI http://localhost:5199`): la configuración reutiliza lo que haya y probaría una
compilación vieja. Si lo hay y no es tuyo, no se para: se avisa al coordinador. En cada orden de esta tarea,
`T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso`.

```bash
cd C:/Users/dev/Documents/wt/web-progreso
bash $T/turno.sh web npx playwright test -c playwright.local.config.ts progreso-visual
```

Se espera: todo en verde salvo el grupo «igual que en la 1.20.0», que se salta. Aquí no hay un fallo «previo»: la prueba llega después del código,
así que **un rojo es un defecto de W2-W5 o un nombre de `NOMBRES`**. Si es de la pantalla, no se afloja la prueba: se avisa al coordinador con la
captura y la medida. Los topes de la fluidez son de partida, sin medir todavía: apuntar en el informe la línea «fluidez …» de cada ancho.

Para ver que la prueba sabe fallar, poner un momento `className="flex h-[70px] …` en el `<header>` de `TopBar.tsx`, lanzar
`… progreso-visual -g "en otra pantalla"`, ver «la cabecera no cambia de alto» en rojo y deshacerlo con `git checkout -- src/app/shell/TopBar.tsx`.

- [ ] **Step 4: Las capturas**

Las de la 1.21.0, una vez, y se miran una a una contra los dos prototipos. `REF` es la carpeta de capturas de este PC, fuera del repo:

```bash
T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso
REF=C:/Users/dev/Documents/capturas-escritorio
ESCRITORIO_REF=$REF/v1.21.0 bash $T/turno.sh web npx playwright test -c playwright.local.config.ts progreso-visual -g "progreso del técnico|Días al 100" --update-snapshots
ESCRITORIO_REF=$REF/v1.21.0 bash $T/turno.sh web npx playwright test -c playwright.local.config.ts progreso-visual -g "progreso del técnico|Días al 100"
```

La segunda, a 0 px: las capturas salen siempre igual.

Mis pendientes contra la 1.20.0. Las referencias se sacan de esa versión, con esta prueba copiada encima (el
servidor del 5199 lo levanta y lo para cada orden, así que cada una sirve su propia compilación):

```bash
T=/c/Users/dev/AppData/Local/Temp/claude/s/961353774802/scratchpad/sdd-progreso
REF=C:/Users/dev/Documents/capturas-escritorio
cd C:/Users/dev/Documents/wt/web-progreso
git worktree add C:/Users/dev/Documents/wt/ref-web-1200 v1.20.0
cp tests/local/progreso-visual.spec.ts C:/Users/dev/Documents/wt/ref-web-1200/tests/local/
cd C:/Users/dev/Documents/wt/ref-web-1200 && npm ci
ESCRITORIO_REF=$REF/v1.20.0 bash $T/turno.sh web npx playwright test -c playwright.local.config.ts progreso-visual -g "igual que en la 1.20.0" --update-snapshots
cd C:/Users/dev/Documents/wt/web-progreso
ESCRITORIO_REF=$REF/v1.20.0 bash $T/turno.sh web npx playwright test -c playwright.local.config.ts progreso-visual -g "igual que en la 1.20.0"
ESCRITORIO_REF=$REF/v1.20.0 bash $T/turno.sh web npx playwright test -c playwright.local.config.ts escritorio-intacto
git worktree remove --force C:/Users/dev/Documents/wt/ref-web-1200
```

Se espera: Mis pendientes, 0 px. En `escritorio-intacto` fallan **solo** las 15 de la tabla de arriba y, al mirar sus diferencias, solo está la
columna lateral. No se actualizan las referencias de `v1.20.0`.

- [ ] **Step 5: `carga-puntos-visual.spec.ts`**

En «Estadísticas › Rendimiento › Técnicos», sustituir desde el comentario «Se despliega un técnico…» hasta el cierre del `if (movil)`:

```ts
      // Se despliega un técnico para que salga su explicación del mejor tramo.
      await page.getByRole('button', { name: /Técnico 2/ }).first().click()
      // La fila desplegada parte sus líneas al ancho de la pantalla (spec §10): no empuja la página de lado.
      // Las jornadas del mejor tramo salen de los valores del mes (`parametros`).
      const mejorTramo = page.getByText(/^Mejor tramo: 20 jornadas seguidas del /)
      await expect(mejorTramo).toBeVisible()
      // «Racha» es solo la de días al 100 % (1.21.0).
      await expect(page.getByRole('table', { name: 'Equipo' })).not.toContainText(/racha/i)
      if (movil) {
        await sinDesbordeLateral(page)
        const caja = await mejorTramo.locator('..').boundingBox()
        expect(caja!.x + caja!.width, 'la explicación cabe en la pantalla').toBeLessThanOrEqual(390)
      }
```

El selector de pestaña del móvil no cambia: W4 deja el que había y `selectOption(id)` sigue valiendo.

```bash
bash $T/turno.sh web npx playwright test -c playwright.local.config.ts carga-puntos-visual estadisticas movil-pendientes movil-base
```

Se espera: en verde.

- [ ] **Step 6: Commit de lo local**

```bash
npx eslint tests/local/progreso-visual.spec.ts tests/local/carga-puntos-visual.spec.ts
git add tests/local/progreso-visual.spec.ts tests/local/carga-puntos-visual.spec.ts
git commit -m "test(progreso): prueba visual de la cabecera y de «Días al 100 %», con la fluidez" -- tests/local/progreso-visual.spec.ts tests/local/carga-puntos-visual.spec.ts
```

- [ ] **Step 7: La E2E de esta versión**

Crear `tests/e2e/progreso.spec.ts`:

```ts
import { expect, test, type APIRequestContext, type APIResponse, type Page } from '@playwright/test'
import { credenciales } from './credenciales.ts'
import { entrar } from './entrar.ts'

/**
 * Progreso de los técnicos (1.21.0, spec 2026-12-29-progreso-tecnicos §11). Solo contra PREPRODUCCIÓN (letrero): nunca contra producción.
 * ESCRIBE, con datos creados por la API y borrados al acabar:
 *  - asigna a E2E_TEC_PRUEBA un teléfono de prueba (IMEI sintético) y le guarda una batería (consume una unidad de un SKU con stock, que
 *    vuelve al borrar la reparación): la barra del técnico y el panel dan lo mismo;
 *  - marca que hoy sale más tarde y lo quita: las dos bajan y vuelven.
 * TEC_USER tiene que ser el usuario de E2E_TEC_PRUEBA. Se salta lo que no se puede probar (hoy no trabaja, es del Apoyo, ya tiene salidas
 * marcadas, TEC_USER tiene LOGISTICA) y no toca lo que no es suyo. afterAll quita la salida y borra reparaciones, asignación y teléfono.
 * Que la foto de ayer cuadra con lo que ponía el panel se mira a mano al día siguiente.
 */
test.describe.configure({ mode: 'serial' })

const LETRERO_PRE = 'PREPRODUCCIÓN · datos de prueba'
const SIN_PERMISOS = 'No tienes permisos para realizar esta acción.'

type Sesion = { ctx: APIRequestContext; headers: Record<string, string>; idTec: number | null; roles: string[] }
type FilaCarga = { idTec: number; pctHecho: number; sinJornada: boolean; ausente: boolean }
type MiProgreso = {
  fecha: string; visible: boolean; mide: boolean; pct: number | null; terminado: boolean; conObjetivo: boolean
  racha: number; mejor: number; esRecord: boolean; dias: { fecha: string; resultado: string }[]
}
type Salidas = { hoy: string; dias: { fecha: string; entrada: string; salidaNormal: string }[]; marcadas: { fecha: string }[] }

let tec: Sesion | null = null
let adm: Sesion | null = null
/** Lo que hay que deshacer en afterAll. */
let telefono: { imei: string; idAsignacion: string | null; reparaciones: string[] } | null = null
let salidaMarcada: { idTec: number; dia: string } | null = null

/** IMEI sintético de 15 dígitos con su dígito de control Luhn. */
function imeiSintetico(): string {
  const cuerpo = `000000${String(Date.now()).slice(-8)}`
  let suma = 0
  for (let i = 0; i < cuerpo.length; i++) {
    let d = Number(cuerpo[cuerpo.length - 1 - i])
    if (i % 2 === 0) {
      d *= 2
      if (d > 9) d -= 9
    }
    suma += d
  }
  return `${cuerpo}${(10 - (suma % 10)) % 10}`
}

/** Login por la API. El nginx limita los inicios de sesión (503 o 429): espera y repite. */
async function sesion(ctx: APIRequestContext, usuario: string, password: string): Promise<Sesion> {
  let login: APIResponse
  for (let intento = 0; ; intento++) {
    login = await ctx.post('/api/auth/login', { data: { usuario, password } })
    if (![429, 503].includes(login.status()) || intento === 4) break
    await new Promise((r) => setTimeout(r, 13_000))
  }
  expect(login.status(), `POST /api/auth/login (${usuario})`).toBe(200)
  const { token, idTec, roles } = (await login.json()) as { token: string; idTec: number | null; roles?: string[] }
  return { ctx, headers: { Authorization: `Bearer ${token}` }, idTec, roles: roles ?? [] }
}

async function leer<T>(s: Sesion, ruta: string): Promise<T> {
  const r = await s.ctx.get(ruta, { headers: s.headers })
  expect(r.status(), `GET ${ruta}`).toBe(200)
  return (await r.json()) as T
}
const estado = async (s: Sesion, ruta: string) => (await s.ctx.get(ruta, { headers: s.headers })).status()

const cargaDe = async (idTec: number): Promise<FilaCarga> => {
  const fila = (await leer<{ total: FilaCarga[] }>(adm!, '/api/reparaciones/carga-tecnicos')).total.find((f) => f.idTec === idTec)
  if (!fila) throw new Error(`El técnico ${idTec} no sale en la carga`)
  return fila
}

/** Lo que ve el técnico y lo que ve quien reparte, cuando ya coinciden. Se reintenta: entre una lectura y otra puede escribir alguien. */
async function lasDos(idTec: number): Promise<{ mio: MiProgreso; panel: FilaCarga }> {
  let par: { mio: MiProgreso; panel: FilaCarga } | null = null
  await expect(async () => {
    const panel = await cargaDe(idTec)
    const mio = await leer<MiProgreso>(tec!, '/api/mi-progreso')
    par = { mio, panel }
    if (mio.visible) expect(mio.pct, 'la barra del técnico = el «% hecho» del panel').toBe(panel.ausente || panel.sinJornada ? null : Math.round(panel.pctHecho))
  }).toPass({ timeout: 30_000, intervals: [500, 2_000, 5_000] })
  return par!
}

const progresoDe = (page: Page) => page.locator('header').first().getByRole('button', { name: /^Tu progreso de hoy/ })

test.beforeAll(async ({ playwright, browser }, testInfo) => {
  test.setTimeout(180_000)
  if (!process.env.ADMIN_USER || !process.env.ADMIN_PASS || !process.env.TEC_USER || !process.env.TEC_PASS) return // los tests se saltan con credenciales()
  const baseURL = testInfo.project.use.baseURL as string
  // Antes de escribir NADA: el letrero de PREPRODUCCIÓN, con el login del administrador.
  const nav = await browser.newContext({ baseURL, storageState: { cookies: [], origins: [] } })
  try {
    const pag = await nav.newPage()
    await entrar(pag, process.env.ADMIN_USER, process.env.ADMIN_PASS)
    expect(await pag.getByText(LETRERO_PRE).isVisible(), `solo corre contra PREPRODUCCIÓN (letrero «${LETRERO_PRE}»)`).toBe(true)
    // El ADMIN no es técnico: en su cabecera no hay progreso.
    await expect(progresoDe(pag)).toHaveCount(0)
  } finally {
    await nav.close()
  }
  adm = await sesion(await playwright.request.newContext({ baseURL }), process.env.ADMIN_USER, process.env.ADMIN_PASS)
  tec = await sesion(await playwright.request.newContext({ baseURL }), process.env.TEC_USER, process.env.TEC_PASS)
})

test.afterAll(async () => {
  try {
    if (!adm) return
    const headers = adm.headers
    if (salidaMarcada) {
      const r = await adm.ctx.put(`/api/tecnicos/${salidaMarcada.idTec}/salidas`, { headers, data: { quitar: [salidaMarcada.dia] } })
      expect.soft(r.status(), 'limpieza: quitar la salida de hoy').toBe(200)
    }
    if (!telefono) return
    const { imei, idAsignacion, reparaciones } = telefono
    const motivo = { motivo: 'Limpieza del smoke e2e' }
    // Lo que haya del IMEI en la tabla más lo que ya sabíamos, por si la lectura falla. Primero las reparaciones (devuelven su unidad).
    const r = await adm.ctx.get(`/api/reparaciones/imei/${imei}`, { headers })
    const leidas = r.ok() ? ((await r.json()) as { idRep: string }[]).map((x) => x.idRep) : []
    const ids = [...new Set([...leidas, ...reparaciones, ...(idAsignacion ? [idAsignacion] : [])])]
    const esAsignacion = (id: string) => id.startsWith('A') && !id.startsWith('AP')
    for (const id of [...ids.filter((x) => !esAsignacion(x)), ...ids.filter(esAsignacion)]) {
      const ruta = esAsignacion(id) ? `/api/reparaciones/asignaciones/${id}` : `/api/reparaciones/${id}`
      expect.soft([204, 404], `limpieza DELETE ${ruta}`).toContain((await adm.ctx.delete(ruta, { headers, data: motivo })).status())
    }
    expect.soft([204, 404], 'limpieza DELETE del teléfono').toContain((await adm.ctx.delete(`/api/telefonos/${imei}`, { headers })).status())
  } finally {
    await tec?.ctx.dispose()
    await adm?.ctx.dispose()
  }
})

/** El id del técnico de prueba, después de comprobar que TEC_USER es él. */
async function tecnicoDePrueba(): Promise<number> {
  credenciales('ADMIN_USER', 'ADMIN_PASS')
  credenciales('TEC_USER', 'TEC_PASS')
  const nombre = process.env.E2E_TEC_PRUEBA
  test.skip(!nombre, 'Falta E2E_TEC_PRUEBA')
  const idTec = (await leer<{ idTec: number; nombre: string }[]>(adm!, '/api/tecnicos/activos')).find((t) => t.nombre === nombre)?.idTec
  if (!idTec) throw new Error(`No hay un técnico activo llamado «${nombre}» (E2E_TEC_PRUEBA)`)
  test.skip(tec!.idTec !== idTec, `TEC_USER no es el usuario de E2E_TEC_PRUEBA («${nombre}»)`)
  return idTec
}

test('guardar un trabajo: la barra del técnico y el panel dan lo mismo, y la cabecera se pone al día sola', async ({ page }) => {
  test.setTimeout(180_000)
  const idTec = await tecnicoDePrueba()
  const antes = await lasDos(idTec)
  test.skip(!antes.mio.visible, 'El técnico de prueba es del Apoyo: no tiene progreso')
  test.skip(!antes.mio.mide, 'Hoy no trabaja o está marcado como que no viene')
  // Nada más que lo del contrato: ni puntos ni objetivo.
  expect(Object.keys(antes.mio).sort()).toEqual(['conObjetivo', 'dias', 'esRecord', 'fecha', 'mejor', 'mide', 'pct', 'racha', 'terminado', 'visible'])
  expect(antes.mio.dias).toHaveLength(9)

  const agrupados = await leer<Record<string, { idCom: number; stock: number; activo: boolean; idComMaster: number | null }[]>>(adm!, '/api/componentes/agrupados')
  const sku = Object.entries(agrupados).filter(([prefijo]) => prefijo.toLowerCase().startsWith('bat')).flatMap(([, skus]) => skus)
    .find((c) => c.activo && c.stock >= 1 && c.idComMaster === null)
  test.skip(!sku, 'No hay ningún SKU de batería activo con stock')

  const { usuario, clave } = credenciales('TEC_USER', 'TEC_PASS')
  await entrar(page, usuario, clave)
  await expect(progresoDe(page)).toHaveAccessibleName(new RegExp(`^Tu progreso de hoy\\. ${antes.mio.pct}\\s%`))

  const imei = imeiSintetico()
  telefono = { imei, idAsignacion: null, reparaciones: [] } // desde ya: si algo cae, afterAll borra por IMEI
  const lote = await adm!.ctx.post('/api/asignaciones/lote', {
    headers: { ...adm!.headers, 'Idempotency-Key': `e2e-progreso-${imei}` },
    data: {
      telefonos: [{ imei, modelo: '13', idCli: null, clienteExplicito: false }],
      asignaciones: [{ imei, categoria: 'R', idTec, comentario: 'e2e progreso', esChasis: false }],
    },
  })
  expect(lote.status(), 'POST /api/asignaciones/lote').toBe(200)
  const creada = ((await lote.json()) as { creadas: { idRep: string; imei: string }[] }).creadas.find((c) => c.imei === imei)
  if (!creada) throw new Error('El lote no creó la asignación')
  telefono.idAsignacion = creada.idRep

  const fila = { idCom: sku!.idCom, cantidad: 1, reutilizado: false, observacion: null, prefijo: null, esSolicitud: false, descripcionSolicitud: null, estadoSolicitud: null, enCamino: false }
  const guardar = await tec!.ctx.post(`/api/reparaciones/${creada.idRep}/filas`, {
    headers: { ...tec!.headers, 'Idempotency-Key': `e2e-progreso-fila-${imei}` },
    data: { filas: [fila], imei, idTec, idRepAnterior: null },
  })
  expect(guardar.status(), 'POST de la fila').toBe(201)
  const { value } = (await guardar.json()) as { value: string | null }
  if (value) telefono.reparaciones.push(value)

  const despues = await lasDos(idTec)
  expect(despues.panel.pctHecho, 'una batería sube el panel').toBeGreaterThan(antes.panel.pctHecho)
  expect(despues.mio.pct!).toBeGreaterThanOrEqual(antes.mio.pct!)
  // Sin recargar: con el aviso en directo, al momento; de respaldo, cada 30 s.
  await expect(progresoDe(page)).toHaveAccessibleName(new RegExp(`^Tu progreso de hoy\\. ${despues.mio.pct}\\s%`), { timeout: 45_000 })
})

test('marcar que sale más tarde baja las dos, y quitarlo las devuelve', async () => {
  test.setTimeout(120_000)
  const idTec = await tecnicoDePrueba()
  const antes = await lasDos(idTec)
  test.skip(!antes.mio.visible || !antes.mio.mide, 'Es del Apoyo o hoy no trabaja')
  test.skip(antes.panel.pctHecho === 0, 'Hoy no ha guardado nada: no hay de dónde bajar')
  const v = await leer<Salidas>(adm!, `/api/tecnicos/${idTec}/salidas`)
  const hoy = v.dias.find((d) => d.fecha === v.hoy)
  test.skip(!hoy, 'Hoy no se puede marcar la salida')
  test.skip(v.marcadas.length > 0, 'Ya tiene salidas marcadas: no se tocan')
  const salida = ['20:45', '20:15', '19:45'].find((s) => s > hoy!.salidaNormal)
  test.skip(!salida, 'Su horario de hoy no deja sitio a una salida más tarde')

  salidaMarcada = { idTec, dia: v.hoy } // antes del PUT: quitar un día sin marcar no hace nada
  const poner = await adm!.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers, data: { salida } })
  expect(poner.status(), 'PUT de la salida').toBe(200)
  const conSalida = await lasDos(idTec)
  expect(conSalida.panel.pctHecho, 'con más horas, el panel baja').toBeLessThan(antes.panel.pctHecho)
  expect(conSalida.mio.pct!).toBeLessThanOrEqual(antes.mio.pct!)

  const quitar = await adm!.ctx.put(`/api/tecnicos/${idTec}/salidas`, { headers: adm!.headers, data: { quitar: [v.hoy] } })
  expect(quitar.status(), 'PUT de quitarla').toBe(200)
  salidaMarcada = null
  const final = await lasDos(idTec)
  expect(final.panel.pctHecho).toBeCloseTo(antes.panel.pctHecho, 5)
  expect(final.mio.pct).toBe(antes.mio.pct)
})

test('sin LOGISTICA: ni Historial ni IMEIs, en el menú, por la dirección ni por la API', async ({ page }) => {
  test.setTimeout(120_000)
  const { usuario, clave } = credenciales('TEC_USER', 'TEC_PASS')
  credenciales('ADMIN_USER', 'ADMIN_PASS')
  test.skip(tec!.roles.some((r) => r === 'LOGISTICA' || r === 'ADMIN'), 'TEC_USER tiene LOGISTICA: hace falta un técnico sin ese rol')
  const imei = imeiSintetico()
  for (const ruta of ['/api/reparaciones/historial', '/api/glass/historial', '/api/pulidos/historial', `/api/reparaciones/imei/${imei}/ya-reparados`])
    expect(await estado(tec!, ruta), `técnico: ${ruta}`).toBe(403)
  // Lo que usa el formulario sigue abierto.
  expect(await estado(tec!, `/api/reparaciones/imei/${imei}/incidencia-activa`)).toBe(200)
  for (const ruta of ['/api/reparaciones/historial', '/api/glass/historial', '/api/pulidos/historial']) expect(await estado(adm!, ruta), `admin: ${ruta}`).toBe(200)

  await entrar(page, usuario, clave)
  await expect(page).toHaveURL(/\/reparaciones\/pendientes$/)
  const columna = page.getByRole('navigation', { name: 'Sub-navegación' })
  await expect(columna.getByRole('link', { name: /^Pendientes/ })).toBeVisible()
  await expect(columna.getByRole('link', { name: 'Historial', exact: true })).toHaveCount(0)
  await expect(columna.getByRole('link', { name: 'IMEIs', exact: true })).toHaveCount(0)
  for (const ruta of ['/reparaciones/historial', '/reparaciones/historial/glass', '/reparaciones/historial/pulidos', '/reparaciones/imeis', `/reparaciones/imeis/${imei}`]) {
    await page.goto(ruta)
    await expect(page.getByRole('dialog', { name: 'Error' }), ruta).toContainText(SIN_PERMISOS)
    await expect(page, `${ruta}: vuelve a su entrada`).toHaveURL(/\/reparaciones\/pendientes$/)
  }
})

test('quién puede pedir qué, y cuánto tarda (solo lee)', async () => {
  credenciales('ADMIN_USER', 'ADMIN_PASS')
  credenciales('TEC_USER', 'TEC_PASS')
  expect(await estado(adm!, '/api/mi-progreso'), 'el ADMIN no es técnico').toBe(403)
  if (!tec!.roles.includes('RENDIMIENTO')) expect(await estado(tec!, '/api/rendimiento/dias-100'), 'técnico: los días de todos').toBe(403)

  const vista = await leer<{ hoy: string; mes: string; mesActual: string; tecnicos: { nombre: string; esteMes: { al100: number; medidos: number }; dias: { fecha: string }[] }[] }>(adm!, '/api/rendimiento/dias-100')
  expect(vista.mes).toBe(vista.mesActual)
  for (const t of vista.tecnicos) {
    expect(t.esteMes.al100, `${t.nombre}: al 100 % ≤ medidos`).toBeLessThanOrEqual(t.esteMes.medidos)
    expect(t.dias.every((d) => d.fecha < vista.hoy), `${t.nombre}: hoy no entra hasta que se cierra`).toBe(true)
  }
  expect(await estado(adm!, '/api/rendimiento/dias-100?mes=2099-01'), 'un mes futuro').toBe(422)

  const ms: number[] = []
  for (let i = 0; i < 5; i++) {
    const t0 = Date.now()
    await leer(tec!, '/api/mi-progreso')
    ms.push(Date.now() - t0)
  }
  test.info().annotations.push({ type: 'mi-progreso', description: `${ms.join(', ')} ms` })
  console.log(`GET /api/mi-progreso: ${ms.join(', ')} ms`)
  expect(Math.max(...ms), 'muy por debajo del límite de 15 s').toBeLessThan(5_000)
})
```

- [ ] **Step 8: `taller.spec.ts`**

Sustituir la primera prueba (líneas 8-54, desde el comentario «Recorrido del técnico por el taller…») por estas dos; `filasDeDatos` y la última
prueba no cambian:

```ts
/** Entrada del técnico: Pendientes con filas. Historial e IMEIs son de LOGISTICA desde la 1.21.0 (`progreso.spec.ts`). Solo lectura. */
test('técnico: entra en sus pendientes', async ({ page }) => {
  const { usuario, clave } = credenciales('TEC_USER', 'TEC_PASS')
  await page.goto('/login')
  await page.getByPlaceholder('Usuario').fill(usuario)
  await page.getByPlaceholder('Contraseña').fill(clave)
  await page.getByRole('button', { name: 'Iniciar Sesión' }).click()
  await expect(page.getByText('FSGR:')).toBeVisible()

  // Pendientes, con el toggle Reparaciones activo y al menos una fila de datos
  await expect(page).toHaveURL(/\/reparaciones\/pendientes$/)
  await expect(page.getByRole('heading', { name: 'Mis asignaciones pendientes' })).toBeVisible()
  await expect(page.getByRole('link', { name: /^Reparaciones \(/ })).toHaveAttribute('aria-current', 'page')
  await expect(filasDeDatos(page).first()).toBeVisible()
})

/** Recorrido del supertécnico: Historial → IMEIs → detalle → volver. Solo lectura. */
test('supertécnico: historial, IMEIs y detalle', async ({ page }) => {
  const { usuario, clave } = credenciales('E2E_USER', 'E2E_PASS')
  await page.goto('/login')
  await page.getByPlaceholder('Usuario').fill(usuario)
  await page.getByPlaceholder('Contraseña').fill(clave)
  await page.getByRole('button', { name: 'Iniciar Sesión' }).click()
  await expect(page).toHaveURL(/\/reparaciones\/asignaciones$/)

  await page.getByRole('link', { name: 'Historial', exact: true }).click()
  await expect(page.getByRole('heading', { name: 'Historial de reparaciones' })).toBeVisible()
  await expect(page.getByText(/^Actualizado [0-9][0-9]:[0-9][0-9]$/)).toBeVisible()

  // El maestro une los tres historiales y se reordena cada vez que llega uno: antes de leer la primera fila se esperan las
  // respuestas de glass y pulidos (el de reparaciones ya se pidió en el Historial) y a que el contador deje de cambiar.
  const esHistorial = (ruta: string) => page.waitForResponse((r) => new URL(r.url()).pathname === ruta && r.ok())
  const historialesCargados = Promise.all([esHistorial('/api/glass/historial'), esHistorial('/api/pulidos/historial')])
  await page.getByRole('link', { name: 'IMEIs', exact: true }).click()
  await expect(page.getByRole('heading', { name: 'Agrupado por IMEI' })).toBeVisible()
  await historialesCargados
  const contador = page.getByText(/^[0-9]+ IMEIs?$/)
  let contadorAnterior = ''
  await expect(async () => {
    const actual = (await contador.textContent()) ?? ''
    const estable = actual === contadorAnterior
    contadorAnterior = actual
    expect(estable).toBe(true)
  }).toPass({ intervals: [500] })
  const primera = filasDeDatos(page).first()
  await expect(primera).toBeVisible()
  const imei = (await primera.getByRole('cell').first().innerText()).trim().split(/\s/)[0]
  // Aun así, el botón se busca por su nombre en toda la página y no dentro de esa fila (un sondeo podría reordenarla).
  await page.getByRole('button', { name: `Ver trabajos de ${imei}` }).click()
  await expect(page).toHaveURL(new RegExp(`/reparaciones/imeis/${imei}$`))
  await expect(page.getByText(`IMEI: ${imei}`)).toBeVisible()

  await page.getByRole('button', { name: '← Volver' }).click()
  // El título "Agrupado por IMEI" también se ve en el detalle: la vuelta al maestro se comprueba por la URL.
  await expect(page).toHaveURL(/\/reparaciones\/imeis$/)
  await expect(page.getByRole('heading', { name: 'Agrupado por IMEI' })).toBeVisible()
  await expect(page.getByRole('row', { name: new RegExp(imei) })).toHaveAttribute('aria-selected', 'true')
})
```

- [ ] **Step 9: `carga-puntos.spec.ts`**

En la última prueba, en este orden:

- El título `'la vista: tres pestañas'` → `'la vista: cuatro pestañas'`.
- El comentario «Regla por racha…» → `// Mejor tramo y Mejor semana entre el Nivel y el Objetivo. «Racha» es solo la de días al 100 % (1.21.0).`
- En las cabeceras de «Equipo» y en las de la vista previa, `'Racha'` → `'Mejor tramo'`.
- Las cuatro líneas de la expresión de la explicación que cambian:

```ts
    String.raw`Con menos de \d+ jornadas aún no tiene mejor tramo ni objetivo`,
    String.raw`Es el mejor del equipo: referencia = (\(mejor semana ${N} \+ mejor tramo ${N}\) ÷ 2 = ${N}|su mejor tramo \(${N}\))`,
    `Su objetivo es su mejor tramo: ${N}`,
```

- La línea de las jornadas y, detrás, la comprobación de que no queda ninguna «racha»:

```ts
    await expect(explicacion.getByText(/^Mejor tramo: /)).toHaveText(new RegExp(String.raw`^Mejor tramo: \d+ jornadas seguidas del \d{2}/\d{2} al \d{2}/\d{2} \(\d+ días\)`))
  await expect(equipo).not.toContainText(/racha/i)
```

- Las pestañas, con la nueva abierta (solo lee):

```ts
  await expect(page.getByRole('tab')).toHaveText(['Técnicos', 'Días al 100 %', 'Puntos', 'Objetivos'])
  await page.getByRole('tab', { name: /^Días al 100\s%$/ }).click()
  await expect(page.getByRole('table', { name: 'Resumen por técnico' })).toBeVisible()
  await expect(page.getByRole('grid', { name: /^Calendario de / })).toBeVisible()
  await expect(page.getByRole('main')).not.toContainText(/undefined|NaN|null/)
```

- Los campos de Objetivos:

```ts
  // Los cuatro campos de la regla del mejor tramo.
  for (const campo of ['Peso de la media de los mejores tramos (%)', 'Peso de la referencia del mejor (%)', 'Jornadas seguidas del mejor tramo', 'Jornadas mínimas para contar en el equipo'])
    await expect(page.getByRole('textbox', { name: campo, exact: true })).toBeVisible()
```

En los comentarios de esa prueba, «sin racha» → «sin mejor tramo» y «con racha, además la línea «Racha: N jornadas…»» → «con él, además la línea «Mejor
tramo: N jornadas…»».

- [ ] **Step 10: Tipos, lint y commit de las E2E**

```bash
bash $T/turno.sh web npx tsc -b
npx eslint tests/e2e/progreso.spec.ts tests/e2e/taller.spec.ts tests/e2e/carga-puntos.spec.ts
npx playwright test --list progreso taller carga-puntos
git add tests/e2e/progreso.spec.ts tests/e2e/taller.spec.ts tests/e2e/carga-puntos.spec.ts
git commit -m "test(e2e): progreso del técnico; Historial e IMEIs, con el supertécnico" -- tests/e2e/progreso.spec.ts tests/e2e/taller.spec.ts tests/e2e/carga-puntos.spec.ts
```

Se espera: sin errores y la lista con las 4 pruebas de `progreso.spec.ts`. No se lanza ninguna.

- [ ] **Step 11: Fichas de paridad**

`docs/paridad/historial.md`, en «Diferencias deliberadas respecto al JavaFX», al final:

```markdown
- **Diferencia deliberada (1.21.0):** solo con LOGISTICA (el ADMIN la incluye). El técnico ya no tiene Historial: ni en la columna, ni por la dirección (aviso «No tienes permisos para realizar esta acción.» y vuelta a su entrada), ni por la API (403). Lo que esta ficha dice de la vista del TECNICO («Mis reparaciones») queda como referencia del JavaFX (spec raíz `docs/superpowers/specs/2026-12-29-progreso-tecnicos-design.md` §8).
```

y en la línea 16, detrás de «Roles: los tres.»: « **1.21.0:** solo con LOGISTICA.»

`docs/paridad/imeis.md`, línea 16, detrás de «Roles: los tres.»: « **1.21.0:** solo con LOGISTICA.» En la 18, al final: « **1.21.0:** el TECNICO ya no
entra; el servidor responde 403 a los tres historiales.» Al final del fichero:

```markdown
## 1.21.0 — Solo con LOGISTICA (diferencia deliberada)

Como el Historial: sin LOGISTICA no está en la columna y por la dirección sale el aviso de permisos y se vuelve a la entrada. Pruebas:
`rutas.test.tsx` y `tests/e2e/progreso.spec.ts`.
```

`docs/paridad/pendientes.md`, línea 16, al final: « **1.21.0:** quien no es técnico va a su propia entrada (LOGISTICA, Asignaciones; solo RENDIMIENTO, Carga
por puntos; cualquier otro, Stock). La pantalla no cambia: el progreso del día va en la cabecera (ficha `shell.md`).»

`docs/paridad/shell.md`, línea 7, al final: « **1.21.0:** ADMIN → Historial; LOGISTICA → Asignaciones; TECNICO con ficha → Pendientes; solo RENDIMIENTO →
Carga por puntos; cualquier otro → Stock.» Y detrás de la viñeta del botón de usuario:

```markdown
- **Diferencia deliberada (1.21.0), sin equivalente en el JavaFX:** a la izquierda de la campana y del usuario, el progreso del técnico: su «% hecho» del panel de carga, la barra con su llama y la racha de días al 100 %. Al pulsarlo se abre el detalle (en el móvil, una hoja desde abajo). Lo ve quien tiene TECNICO y ficha. La barra sigue midiendo 64 px; con un servidor anterior queda como antes. En el móvil, «FSGR:» se quita solo cuando el progreso se ve (`TopBar.test.tsx`, `tests/local/progreso-visual.spec.ts`).
```

`docs/paridad/formulario.md`, detrás de la viñeta de la línea 13:

```markdown
- **1.21.0:** el aviso de un guardado que ya constaba termina en «Si hay que corregirlo, díselo a logística.» para quien no tiene LOGISTICA; con ella sigue diciendo «se hace desde el historial».
```

- [ ] **Step 12: README y variables**

`README.md`, líneas 36-37, la frase de `taller.spec.ts`:

```markdown
`clientes.spec.ts` crea y borra un cliente de prueba llamado `E2E <timestamp>`. `taller.spec.ts` necesita además `TEC_USER`/`TEC_PASS`
(un técnico con pendientes) y es de solo lectura: el técnico entra en Pendientes y el supertécnico recorre Historial, IMEIs y un detalle.
```

(la frase siguiente, «`formulario.spec.ts` **escribe**…», no cambia). Delante de «Sin credenciales (o sin `E2E_IMEI_PRUEBA`…»:

```markdown
`progreso.spec.ts` también **escribe** (solo en preproducción: se niega a seguir sin el letrero): con `ADMIN_USER` asigna un IMEI sintético a
`E2E_TEC_PRUEBA`, `TEC_USER` (que tiene que ser su usuario) le guarda una batería, y comprueba que la barra del técnico y el panel de carga dan
lo mismo; marca que hoy sale más tarde y lo quita; y comprueba que un técnico sin LOGISTICA no entra en Historial ni en IMEIs. Al final quita la
salida y borra las reparaciones (la unidad vuelve al stock), la asignación y el teléfono.
```

`.env.e2e.example`, al final:

```bash
# progreso.spec.ts ESCRIBE (1.21.0, solo PREPRODUCCION: se niega a correr sin el letrero PREPRODUCCION): con ADMIN_USER asigna un IMEI sintético
# a E2E_TEC_PRUEBA y TEC_USER (tiene que ser su usuario) le guarda una batería; compara su barra con el panel, marca una salida de hoy más
# tarde y la quita. Al final lo borra todo. Para la prueba de permisos, TEC_USER no puede tener LOGISTICA (si la tiene, esa se salta).
```

- [ ] **Step 13: Versión y CHANGELOG**

```bash
npm version 1.21.0 --no-git-tag-version
git diff --stat package.json package-lock.json      # 1 y 2 líneas cambiadas
```

`CHANGELOG.md`, encima de `## [1.20.0]`:

```markdown
## [1.21.0] - Sin publicar — El progreso de cada técnico y «Días al 100 %»

- **Tu progreso de hoy.** Cada técnico ve en la cabecera, en todas las pantallas, su «% hecho» del panel de carga como una barra, con una
  chispa desde el 90 %, una llama desde el 100 % (crece y cambia de color hasta el 150 %) y su racha de días al 100 %. Al pulsarla se abre el
  detalle con la mejor racha y los últimos diez días. Es la misma cifra que ve quien reparte: si el panel baja, la barra también. Solo
  porcentajes, sin puntos. El apoyo no la ve.
- **Días al 100 %.** Pestaña nueva en Carga por puntos (RENDIMIENTO y ADMIN): la racha, el récord y los días al 100 % de cada técnico, sus
  rachas con lo que cortó cada una, y el calendario del mes. El histórico empieza el día que se instala.
- **Historial e IMEIs, solo con LOGISTICA.** Quien no la tiene no los ve en el menú y por la dirección recibe el aviso de permisos. Quien solo
  tiene RENDIMIENTO entra en Carga por puntos.
- **«Mejor tramo».** Es el nombre nuevo de la «racha» de las mejores jornadas seguidas en Carga por puntos y en Datos y método. El cálculo no
  cambia.
- En el móvil, el progreso va entre el logotipo y el usuario y su detalle es una hoja desde abajo; en «Días al 100 %», una tarjeta por técnico y
  el calendario con el nombre fijo.
- Necesita el servidor 1.21.0 y su migración (`sql/migracion-progreso-dia.sql`).
```

- [ ] **Step 14: Commit**

```bash
git add docs/paridad/historial.md docs/paridad/imeis.md docs/paridad/pendientes.md docs/paridad/shell.md docs/paridad/formulario.md README.md .env.e2e.example CHANGELOG.md package.json package-lock.json
git commit -m "docs(progreso): paridad, E2E y changelog; versión 1.21.0" -- docs/paridad/historial.md docs/paridad/imeis.md docs/paridad/pendientes.md docs/paridad/shell.md docs/paridad/formulario.md README.md .env.e2e.example CHANGELOG.md package.json package-lock.json
```

**En preproducción, tras el despliegue** (lo lanza quien despliega, no esta tarea):

1. `npx playwright test progreso taller carga-puntos roles salida-dia`, con las variables de `.env.e2e.example`. Apuntar los ms de `mi-progreso`.
2. En un PC del taller, con la sesión de un técnico: el pulso va fino, y con varios técnicos conectados al guardar un trabajo.
3. Por la tarde, apuntar el «% hecho» (en «Total») de tres técnicos al acabar el día. A la mañana siguiente, el calendario de «Días al 100 %» tiene
   que decir lo mismo.
