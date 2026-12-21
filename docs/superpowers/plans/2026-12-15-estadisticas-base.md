# Estadísticas, subproyecto 1: la base (1.15.0) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** llevar al ERP las pestañas Hoy/Ayer, Equipo, Productividad y Datos y método del programa externo «Calidad del taller», con sus reglas (valoración v7, combinación de tareas, jornada de 8 h por horario de cada técnico, horas extra), solo para ADMIN.

**Architecture:**
- **Servidor.** Paquete nuevo `estadisticas`:
  - piezas puras (sin Spring), una por regla y cada una con su prueba;
  - un `EstadisticasDAO` que lee los trabajos cerrados desde el 11/06/2026;
  - un `EstadisticasService` que guarda una «foto» en memoria (se rehace a los 5 minutos o al cambiar valores, papeles u horarios);
  - un `EstadisticasController` con cinco GET solo para ADMIN.
- **Web.** Módulo nuevo `src/modules/estadisticas` que pinta lo que devuelve el servidor, como el prototipo aprobado. Gestión › Usuarios gana el desplegable «Papel en estadísticas».
- **Lo que se retira:** el endpoint de puntos antiguo y la casilla de excluir.

**Tech Stack:**
- Servidor: Java 17, Spring Boot 3.3, JdbcTemplate, MariaDB; JUnit 5, Mockito, MockMvc.
- Web: React 19, TypeScript, TanStack Query, openapi-fetch, recharts, Tailwind; Vitest, Testing Library, msw; Playwright.

**Spec:** `docs/superpowers/specs/2026-12-15-estadisticas-base-design.md` (prototipo en `specs/assets/2026-12-15-estadisticas-base-prototipo.html`). **Referencia de las reglas:** el programa externo, copiado sin datos en `C:\Users\dev\Documents\Apuntes\calidad-taller-programa-v10\` (`calidad/cargar.py`, `calidad/modelo.py`, `calidad/indicadores.py`, `calidad/controles.py`, `config/config.yaml`). Ante una duda de regla, manda su código, salvo las diferencias de §11 del spec.

## Global Constraints

- **Versión 1.15.0**, reservada en `C:\Users\dev\Documents\Apuntes\versiones.md`. Solo la web lleva el número (`package.json`); el servidor se marca con el tag.
- **Depende de la 1.10.0** (horario por técnico: `util/Horario`, `util/Periodos`, `dao/HorarioDAO`, `administracion/HorarioController`, `UsuarioVista.horarioDesde/horarioDias`). Las ramas salen de un `main` que ya la tenga. Si no está en `main`, parar y avisar a Imad.
- **Datos desde el 11/06/2026** (`EstadisticasDAO.INICIO`). Nada anterior.
- **Hora de Madrid** para todo: la BD guarda `FECHA_FIN` en UTC (`Jornada.MADRID`).
- **Solo ADMIN**, comprobado en el servidor: `@PreAuthorize("hasRole('ADMIN')")` en la clase del controlador. TECNICO y LOGISTICA reciben 403.
- **Valores v7** (`Dificultad_puntos`, `DECIMAL(5,3)`): bateria 1 · chasis 3 · pantalla 1,5 · glass 0,625 · marco 0,625 · puerto_carga 1,5 · camara 0,7 · face_id 1 · digitalizador 1 · tapa 1 · otro 0,75 · pulido 0,75 · laser 0,25 · abrir 0,375 · cerrar 0,375 · revision 0,2 · comb_segunda 0,5 · comb_bateria_chasis 0,25 · comb_tope_otro 1,5 · comb_tope_telefono 4 · union_dias 3.
- **Jornada:**
  - horas del día de su horario (`Horario.horasDe`) ÷ 8;
  - hora extra = cierre después de su salida + 15 min, o en un día que su horario no trabaja, o en un festivo de `Calendario_festivo`;
  - un cierre antes de la entrada es horario normal.
- **Volumen mínimo** para dar una cifra de ritmo y color, en jornadas: día 0,5 · últimos 7 días 2 · semana 2 · bloque 4 · mes 8 · 6 meses 20. Por debajo, guion, nunca 0.
- **Papeles:** REPARACION / CRISTAL / POSVENTA / APOYO / NO_CUENTA.
  - Grupos de comparación: «Línea de cristal» (CRISTAL) y «Reparación (batería, chasis y posventa)» (REPARACION + POSVENTA).
  - La posventa no entra en el ritmo del grupo.
  - El apoyo cuenta en los teléfonos del taller, no en sus jornadas ni en sus medias.
  - NO_CUENTA no entra en nada.
- **El repo es público:** ni nombres de técnicos ni cifras de la empresa en código, pruebas o documentos. En las pruebas, nombres inventados («Técnico A»).
- **Textos** en castellano, sin anglicismos, los del prototipo y del programa externo.
- **Móvil:** ningún ancho fijo sin su `max-md:`; cada pantalla se comprueba también a 390 px. Fuera de la columna nueva de Usuarios, la prueba visual de escritorio da 0 px de diferencia.
- **Git:**
  - commits sin `Co-Authored-By` de Claude, en español y sin acentos en el asunto;
  - no se hace merge, push ni tags sin que Imad lo diga;
  - antes de cualquier merge, `git fetch` (hay sesiones en paralelo).
- **Shell:** Bash para todo (Maven incluido). Maven y JDK en `C:\Users\dev\tools` (ya en el PATH de Bash). Código con barras invertidas (expresiones regulares): con Write/Edit, nunca con `cat <<EOF` (Bash se come las barras).

## Ficheros

**Servidor** (`gestion-reparaciones-servidor`, worktree `C:\Users\dev\Documents\wt\servidor-estadisticas-base`, rama `dev_estadisticas_base`). Paquete `src/main/java/com/reparaciones/servidor/estadisticas/` (abreviado `est/`):

| Fichero | Qué | Tarea |
|---|---|---|
| `sql/migracion-estadisticas-base.sql`, `sql/crear_bd.sql` | `DECIMAL(5,3)`, valores v7, `PAPEL_ESTADISTICA`, festivos de 2026 | 1 |
| `est/Valores.java`, `est/Tarea.java`, `est/Papel.java`, `est/FilaTrabajo.java`, `est/Evento.java` | Tipos básicos | 2 |
| `est/Tareas.java` | De pieza a tarea, «otro» por su texto, limpieza | 2 |
| `est/Reparaciones.java`, `est/Puntos.java` | Unión de reparaciones, abrir/cerrar, combinación | 3 |
| `est/Jornadas.java` | Hora extra, jornadas del día, horas extra estimadas | 4 |
| `est/Calendario.java` | Periodos: días, 7 días, semanas, bloques, meses, 6 meses | 5 |
| `est/Kpi.java`, `est/Ambito.java`, `est/Foto.java`, `est/Indicadores.java` | Indicadores por ámbito y periodo | 6 |
| `est/Referencias.java`, `est/Composicion.java` | Objetivos, color, destacable, tendencia; de dónde salen los puntos | 7 |
| `est/RitmoDelDia.java`, `est/Calibracion.java`, `est/Anotacion.java` | Ritmo a lo largo del día, calibración, cómo anota | 8 |
| `est/Controles.java` | Controles de los datos | 9 |
| `est/EstadisticasDAO.java`, `est/EstadisticasService.java` | Lectura y foto en memoria | 10 |
| `est/Vistas.java`, `est/EstadisticasController.java` | Respuestas y API | 11 |
| `controller/DificultadController.java`, `administracion/UsuarioVista.java`, `UsuariosDAO.java`, `UsuariosController.java`, `HorarioController.java` | Tres decimales, papel, avisar a la foto | 12 |
| Se borran: `util/PuntosCalculo.java`, `model/PuntoEstadisticaPuntos.java`, `ReparacionDAO.getEstadisticasPuntos`, el GET de `ReparacionController`, excluir/incluir de `UsuarioController` y `UsuarioDAO`, y sus pruebas | Lo que se retira | 12 |

**Web** (`gestion-reparaciones-web`, worktree `C:\Users\dev\Documents\wt\web-estadisticas-base`, rama `dev_estadisticas_base`). Módulo `src/modules/estadisticas/`:

| Fichero | Qué | Tarea |
|---|---|---|
| `api/openapi.json`, `src/shared/api/schema.d.ts`, `src/shared/api/client.ts` | Contrato y tipos | 13 |
| `estadisticas/formato.ts`, `estadisticas/api.ts` | Formato de cifras y textos; hooks | 13 |
| `estadisticas/rutas.tsx`, `estadisticas/EstadisticasPage.tsx`, `estadisticas/piezas.tsx`, `src/app/router.tsx`, `src/app/shell/navegacion.ts` | Página, pestañas, selector, tarjeta y avisos; menú solo ADMIN | 14 |
| `estadisticas/PestanaDia.tsx`, `estadisticas/PestanaEquipo.tsx`, `estadisticas/graficos.tsx` | Hoy/Ayer y Equipo; chispa y líneas | 15 |
| `estadisticas/PestanaProductividad.tsx` | Productividad | 16 |
| `estadisticas/PestanaMetodo.tsx`, `estadisticas/ValoresForm.tsx` | Datos y método con los valores editables | 17 |
| `gestion/usuarios/columnas.tsx`, `gestion/usuarios/api.ts`, `gestion/usuarios/UsuariosPage.tsx`, `gestion/usuarios/textos.ts` | Papel en estadísticas | 18 |
| `package.json`, `tests/e2e/estadisticas.spec.ts`, `.env.e2e.example` | Versión y E2E | 20 |

**Fuera de los repos:** `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar.py` (Tarea 19), la comparación con el programa externo, que lleva nombres.

---

### Task 0: Ramas, worktrees y punto de partida

**Files:** ninguno (solo git).

- [ ] **Step 1: Comprobar el registro de versiones y que la 1.10.0 está en `main`**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor fetch -q && git -C gestion-reparaciones-web fetch -q && git fetch -q
grep -n "^| 1.15.0" /c/Users/dev/Documents/Apuntes/versiones.md
git -C gestion-reparaciones-servidor show origin/main:src/main/java/com/reparaciones/servidor/util/Periodos.java | head -3
git -C gestion-reparaciones-servidor show origin/main:src/main/java/com/reparaciones/servidor/dao/HorarioDAO.java | grep -n "public Map<Integer, Periodos> todos"
git -C gestion-reparaciones-web show origin/main:src/shared/api/client.ts | grep -n "PeriodoHorario"
```
Expected:
- la línea de la 1.15.0 reservada para esta sesión;
- `Periodos.java` existe en `origin/main`;
- `todos()` está en `HorarioDAO`;
- `PeriodoHorario` sale en `client.ts`.

Si algo de la 1.10.0 falta en `main`, **parar** y decírselo a Imad: este plan va encima.

- [ ] **Step 2: Crear las ramas desde `origin/main` en worktrees**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor worktree add -b dev_estadisticas_base /c/Users/dev/Documents/wt/servidor-estadisticas-base origin/main
git -C gestion-reparaciones-web worktree add -b dev_estadisticas_base /c/Users/dev/Documents/wt/web-estadisticas-base origin/main
cd /c/Users/dev/Documents/wt/web-estadisticas-base && npm ci --silent
```
Expected: dos worktrees nuevos; `npm ci` sin errores.

- [ ] **Step 3: Suites verdes antes de tocar nada**

```bash
cd /c/Users/dev/Documents/wt/servidor-estadisticas-base && mvn -q test 2>&1 | tail -5
cd /c/Users/dev/Documents/wt/web-estadisticas-base && npm test 2>&1 | tail -5
```
Expected: servidor sin fallos; web sin fallos (salvo los preexistentes que se apunten aquí). Apuntar los números para compararlos al final.

- [ ] **Step 4: Mirar cómo quedó la 1.10.0 en `main`**

Leer en el worktree del servidor `util/Horario.java`, `util/Periodos.java`, `dao/HorarioDAO.java` y `administracion/HorarioController.java`. Este plan usa:
- `Horario.franjaDe(DayOfWeek)` (null = no trabaja), `Horario.horasDe(DayOfWeek)`, `Horario.propio()`, `Horario.TALLER`;
- `record Horario.Franja(LocalTime entrada, LocalTime salida)`;
- `Periodos.en(LocalDate)`;
- `HorarioDAO.todos() : Map<Integer, Periodos>`.

Si algún nombre cambió al mergear la 1.10.0, usar el de `main` en todo este plan.

---

### Task 1: Migración y `crear_bd.sql`

**Files:**
- Create: `sql/migracion-estadisticas-base.sql`
- Modify: `sql/crear_bd.sql` (tabla `Tecnico` ~línea 73, `Dificultad_puntos` ~línea 267, festivos ~línea 664)

- [ ] **Step 1: Escribir la migración**

`sql/migracion-estadisticas-base.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-estadisticas-base.sql — 1.15.0, Estadísticas subproyecto 1
-- (spec 2026-12-15-estadisticas-base-design §7). Aditiva salvo los valores de puntos: la vista previa los saca antes,
-- para poder volver atrás. Se puede relanzar entera salvo el ALTER ... ADD COLUMN (da error si ya existe la columna).
-- 1) Vista previa: COPIAR SU SALIDA AL GUION (son los valores de vuelta atrás).
-- 2) Migración.
-- 3) Comprobación.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT CLAVE, PUNTOS FROM Dificultad_puntos ORDER BY CLAVE;
SELECT COLUMN_TYPE FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = 'gestion_reparaciones' AND TABLE_NAME = 'Dificultad_puntos' AND COLUMN_NAME = 'PUNTOS';  -- decimal(4,2)
SELECT COUNT(*) AS YA_HAY_PAPEL FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = 'gestion_reparaciones' AND TABLE_NAME = 'Tecnico' AND COLUMN_NAME = 'PAPEL_ESTADISTICA';  -- 0
SELECT ES_ESTADISTICA, ES_GLASS, COUNT(*) AS N FROM Tecnico GROUP BY ES_ESTADISTICA, ES_GLASS;
SELECT FECHA, NOMBRE FROM Calendario_festivo WHERE FECHA BETWEEN '2026-06-11' AND '2026-12-31' ORDER BY FECHA;

-- 2) Migración ────────────────────────────────────────────────────────────────
ALTER TABLE Dificultad_puntos MODIFY PUNTOS DECIMAL(5,3) NOT NULL;

UPDATE Dificultad_puntos SET PUNTOS = CASE CLAVE
    WHEN 'bateria'  THEN 1.000 WHEN 'chasis' THEN 3.000 WHEN 'pantalla' THEN 1.500 WHEN 'glass'  THEN 0.625
    WHEN 'marco'    THEN 0.625 WHEN 'camara' THEN 0.700 WHEN 'tapa'     THEN 1.000 WHEN 'otro'   THEN 0.750
    WHEN 'pulido'   THEN 0.750 WHEN 'abrir'  THEN 0.375 WHEN 'cerrar'   THEN 0.375
    ELSE PUNTOS END;

INSERT INTO Dificultad_puntos (CLAVE, PUNTOS) VALUES
    ('laser', 0.250), ('revision', 0.200), ('puerto_carga', 1.500), ('face_id', 1.000), ('digitalizador', 1.000),
    ('comb_segunda', 0.500), ('comb_bateria_chasis', 0.250), ('comb_tope_otro', 1.500), ('comb_tope_telefono', 4.000),
    ('union_dias', 3.000)
ON DUPLICATE KEY UPDATE PUNTOS = VALUES(PUNTOS);
-- 'tapa' ya existe desde la 0.9.7 (datos-tapa-trasera.sql); si faltara, se añade aquí sin tocar las demás:
INSERT IGNORE INTO Dificultad_puntos (CLAVE, PUNTOS) VALUES ('tapa', 1.000);

ALTER TABLE Tecnico ADD COLUMN PAPEL_ESTADISTICA
    ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION' AFTER ES_GLASS;
UPDATE Tecnico SET PAPEL_ESTADISTICA = CASE
    WHEN ES_ESTADISTICA = 0 THEN 'NO_CUENTA'
    WHEN ES_GLASS = 1       THEN 'CRISTAL'
    ELSE 'REPARACION' END;

-- Festivos de Madrid desde que empieza el ERP (11/06/2026) que faltan; el 07/12/2026 ya está y se queda (Imad, 15/12).
INSERT IGNORE INTO Calendario_festivo (FECHA, NOMBRE, AMBITO) VALUES
    ('2026-08-15', 'Asuncion de la Virgen', 'COMUNIDAD'),
    ('2026-10-12', 'Fiesta Nacional de Espana', 'COMUNIDAD'),
    ('2026-11-02', 'Traslado de Todos los Santos', 'COMUNIDAD'),
    ('2026-11-09', 'La Almudena', 'COMUNIDAD');

-- 3) Comprobación ─────────────────────────────────────────────────────────────
SELECT CLAVE, PUNTOS FROM Dificultad_puntos ORDER BY CLAVE;       -- 21 filas, con los valores v7
SELECT PAPEL_ESTADISTICA, COUNT(*) AS N FROM Tecnico GROUP BY PAPEL_ESTADISTICA;
SELECT FECHA, NOMBRE FROM Calendario_festivo WHERE FECHA BETWEEN '2026-06-11' AND '2026-12-31' ORDER BY FECHA;

-- Vuelta atrás (solo si hace falta): poner a mano los valores de la vista previa y
--   ALTER TABLE Dificultad_puntos MODIFY PUNTOS DECIMAL(4,2) NOT NULL;
-- PAPEL_ESTADISTICA, las claves nuevas y los festivos no molestan a la 1.11.x.
```

- [ ] **Step 2: Llevar lo mismo a `crear_bd.sql`**

- En `CREATE TABLE Tecnico`, después de `ES_GLASS ... ,` añadir:
  ```sql
      PAPEL_ESTADISTICA ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION',
  ```
- En `CREATE TABLE Dificultad_puntos`, `PUNTOS DECIMAL(5,3) NOT NULL`.
- Sustituir su `INSERT` por las 21 claves con los valores de Global Constraints. Añadir `('tapa', 1.00)` si no estaba en el `INSERT` de `crear_bd.sql`.
- En el `INSERT IGNORE INTO Calendario_festivo`, añadir las cuatro filas de 2026 de arriba, por orden de fecha, delante de `('2026-12-07', …)`.

- [ ] **Step 3: Comprobar que el contexto de Spring sigue arrancando**

Run: `cd /c/Users/dev/Documents/wt/servidor-estadisticas-base && mvn -q test -Dtest=OpenApiContractTest 2>&1 | tail -5`
Expected: verde (`crear_bd.sql` no lo usa ninguna prueba, pero el contexto sí arranca).

- [ ] **Step 4: Commit**

```bash
git add sql/migracion-estadisticas-base.sql sql/crear_bd.sql
git commit -m "feat(estadisticas): migracion de la 1.15.0 (puntos v7 con tres decimales, papel en estadisticas, festivos de 2026)"
```

---

### Task 2: Tipos básicos y `Tareas` (de pieza a tarea)

**Files:**
- Create: `est/Valores.java`, `est/Tarea.java`, `est/Papel.java`, `est/FilaTrabajo.java`, `est/Evento.java`, `est/Tareas.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/TareasTest.java`

**Interfaces:**
- Produces:
  - `record Valores(Map<String, Double> mapa)` con `double de(String)`, `int unionDias()`, `static Valores v7()`, `List<String> TAREAS`, `List<String> COMBINACION`.
  - `enum Tarea` (BATERIA, CHASIS, PANTALLA, PUERTO_CARGA, CAMARA, FACE_ID, DIGITALIZADOR, TAPA, GLASS, MARCO, PULIDO, LASER, ABRIR, CERRAR, ABRIR_CERRAR, OTRO, SIN_COMENTARIO, OTRO_REFURBISH, PULIR) con `String categoria()`, `boolean principal()`, `double valorBase(Valores)`, `static List<String> CATEGORIAS`.
  - `enum Papel { REPARACION, CRISTAL, POSVENTA, APOYO, NO_CUENTA }` con `boolean cuentaEnRitmo()` (REPARACION, CRISTAL) y `String grupo()` («cristal», «reparacion» o null).
  - `record FilaTrabajo(String idRep, int idTec, String imei, LocalDateTime cierre, String tipo, String observaciones)` con `char clase()`.
  - `record Evento(int idTec, String imei, LocalDateTime cierre, Tarea tarea, String detalle, String pieza, char clase, String modelo, String repTec, String repTel, boolean extra, double puntos)` con `LocalDate dia()`, `conReparacion(String, String)`, `conExtra(boolean)`, `conPuntos(double)`.
  - `Tareas.eventos(List<FilaTrabajo>) : Tareas.Resultado`, con `record Resultado(List<Evento> eventos, List<FilaTrabajo> imeiNoValido, int duplicadosQuitados, int pulirRepetidos, List<FilaTrabajo> sinPiezas)`. Los eventos salen con `puntos = 0`, `extra = false` y `repTec = repTel = null`: los rellenan las tareas 3 y 4.
  - `Tareas.norm(String)` (minúsculas, sin tildes, sin espacios a los lados) y `Tareas.categoriaOtro(String)`.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/TareasTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** De pieza a tarea (spec §5.2; programa externo calidad/cargar.py leer_taller y limpiar_eventos). */
class TareasTest {

    static final String IMEI = "350000000000001";
    static final LocalDateTime L10 = LocalDateTime.of(2026, 12, 14, 10, 0);

    static FilaTrabajo r(String tipo, String obs) { return new FilaTrabajo("R1", 1, IMEI, L10, tipo, obs); }
    static FilaTrabajo g(String tipo, String obs) { return new FilaTrabajo("G1", 2, IMEI, L10, tipo, obs); }

    static List<Evento> ev(FilaTrabajo... filas) { return Tareas.eventos(List.of(filas)).eventos(); }

    @Test void piezasDeReparacionPorSuPrefijo() {
        var e = ev(r("bati13", null), r("chai13pro", null), r("lcdi13negraic", null), r("camtrasi12", null),
                r("faceidi11", null), r("cargi13", null), r("dgi12", null), r("tapai15negra", null));
        assertEquals(List.of(Tarea.BATERIA, Tarea.CHASIS, Tarea.PANTALLA, Tarea.CAMARA, Tarea.FACE_ID,
                Tarea.PUERTO_CARGA, Tarea.DIGITALIZADOR, Tarea.TAPA), e.stream().map(Evento::tarea).toList());
        assertEquals("i13pro", e.get(1).modelo());
    }

    @Test void elOtroSeLeePorSuTexto() {
        var e = ev(r("otroi13", "Lavado cámara"), r("otroi13", "abrir"), r("otroi13", "abrir y cerrar"),
                r("otroi13", "maq laser"), r("otroi13", "cambio altavoz"), r("otroi13", ""), r("otroi13", "pulir"),
                r("otroi13", "algo raro"));
        assertEquals(List.of(Tarea.OTRO, Tarea.ABRIR, Tarea.ABRIR_CERRAR, Tarea.LASER, Tarea.OTRO, Tarea.SIN_COMENTARIO,
                Tarea.PULIDO, Tarea.OTRO), e.stream().map(Evento::tarea).toList());
        assertEquals("lavado/limpieza", e.get(0).detalle());
        assertEquals("altavoz", e.get(4).detalle());
        assertEquals("otro: algo raro", e.get(7).detalle());
    }

    @Test void unOtroQueSoloAnotaUnaPantallaRotaNoEsTrabajo() {
        assertTrue(ev(r("otroi13", "pantalla rota")).isEmpty());
        assertTrue(ev(r("otroi13", "he roto la pantalla")).isEmpty());
        // si el texto es una tarea, la tarea cuenta aunque hable de la pantalla
        assertEquals(Tarea.ABRIR, ev(r("otroi13", "abrir, pantalla rota")).get(0).tarea());
    }

    @Test void enGlassMarcoYGlassSonCristalYElOtroEsLaserAbrirCerrarORefurbish() {
        var e = ev(g("mci14negra", null), g("gi14negra", null), g("otroi14", "maq laser"), g("otroi14", "cerrar"),
                g("otroi14", null), g("otroi14", "rota pantalla verde"));
        assertEquals(List.of(Tarea.MARCO, Tarea.GLASS, Tarea.LASER, Tarea.CERRAR, Tarea.OTRO_REFURBISH,
                Tarea.OTRO_REFURBISH), e.stream().map(Evento::tarea).toList());
    }

    @Test void elPulidoEsUnTrabajoP() {
        var e = ev(new FilaTrabajo("P1", 3, IMEI, L10, null, null));
        assertEquals(Tarea.PULIDO, e.get(0).tarea());
        assertEquals('P', e.get(0).clase());
    }

    @Test void imeiNoValidoYTrabajosSinPiezasNoSonEventos() {
        var res = Tareas.eventos(List.of(new FilaTrabajo("R1", 1, "1234", L10, "bati13", null),
                new FilaTrabajo("R2", 1, IMEI, L10, null, null)));
        assertTrue(res.eventos().isEmpty());
        assertEquals(1, res.imeiNoValido().size());
        assertEquals(1, res.sinPiezas().size());
    }

    @Test void laMismaPiezaElMismoDiaCuentaUnaVez() {
        var res = Tareas.eventos(List.of(r("bati13", null), new FilaTrabajo("R2", 1, IMEI, L10.plusHours(2), "bati13", null)));
        assertEquals(1, res.eventos().size());
        assertEquals(1, res.duplicadosQuitados());
    }

    @Test void pulirEnUnaReparacionNoCuentaSiEseDiaHayPulido() {
        var res = Tareas.eventos(List.of(r("otroi13", "pulir"), new FilaTrabajo("P1", 3, IMEI, L10, null, null)));
        assertEquals(List.of(Tarea.PULIDO), res.eventos().stream().map(Evento::tarea).toList());
        assertEquals(1, res.pulirRepetidos());
    }

    @Test void piezasDeDosCaracteresOMenosNoCuentan() {
        assertTrue(ev(r("ab", null)).isEmpty());
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `cd /c/Users/dev/Documents/wt/servidor-estadisticas-base && mvn -q test -Dtest=TareasTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existe el paquete `estadisticas`).

- [ ] **Step 3: Escribir los tipos**

`est/Valores.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.List;
import java.util.Map;

/** Lo que vale cada trabajo y los parámetros de la combinación (tabla Dificultad_puntos, valoración v7; spec §5.4). */
public record Valores(Map<String, Double> mapa) {

    public static final List<String> TAREAS = List.of("bateria", "chasis", "pantalla", "glass", "marco", "puerto_carga",
            "camara", "face_id", "digitalizador", "tapa", "otro", "pulido", "laser", "abrir", "cerrar", "revision");
    public static final List<String> COMBINACION = List.of("comb_segunda", "comb_bateria_chasis", "comb_tope_otro",
            "comb_tope_telefono", "union_dias");

    public Valores {
        mapa = Map.copyOf(mapa);
    }

    public double de(String clave) {
        Double v = mapa.get(clave);
        if (v == null) throw new IllegalStateException("Falta la clave «" + clave + "» en Dificultad_puntos");
        return v;
    }

    public int unionDias() {
        return (int) Math.round(de("union_dias"));
    }

    /** Los valores de la migración de la 1.15.0. Para las pruebas. */
    public static Valores v7() {
        return new Valores(Map.ofEntries(
                Map.entry("bateria", 1.0), Map.entry("chasis", 3.0), Map.entry("pantalla", 1.5), Map.entry("glass", 0.625),
                Map.entry("marco", 0.625), Map.entry("puerto_carga", 1.5), Map.entry("camara", 0.7), Map.entry("face_id", 1.0),
                Map.entry("digitalizador", 1.0), Map.entry("tapa", 1.0), Map.entry("otro", 0.75), Map.entry("pulido", 0.75),
                Map.entry("laser", 0.25), Map.entry("abrir", 0.375), Map.entry("cerrar", 0.375), Map.entry("revision", 0.2),
                Map.entry("comb_segunda", 0.5), Map.entry("comb_bateria_chasis", 0.25), Map.entry("comb_tope_otro", 1.5),
                Map.entry("comb_tope_telefono", 4.0), Map.entry("union_dias", 3.0)));
    }
}
```

`est/Tarea.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.List;

/**
 * Las tareas que puntúan o cuentan como trabajo (spec §5.2). La categoría es la de «De dónde salen los puntos»
 * (programa externo, indicadores.categoria): la tapa trasera cae en «Tareas con comentario», como allí.
 */
public enum Tarea {
    BATERIA("bateria", "Batería", true),
    CHASIS("chasis", "Chasis", true),
    PANTALLA("pantalla", "Pantalla", true),
    PUERTO_CARGA("puerto_carga", "Otras piezas", true),
    CAMARA("camara", "Otras piezas", true),
    FACE_ID("face_id", "Otras piezas", true),
    DIGITALIZADOR("digitalizador", "Otras piezas", true),
    TAPA("tapa", "Tareas con comentario", true),
    GLASS("glass", "Cristal", false),
    MARCO("marco", "Cristal", false),
    PULIDO("pulido", "Pulido", false),
    LASER("laser", "Láser", false),
    ABRIR("abrir", "Abrir y cerrar", false),
    CERRAR("cerrar", "Abrir y cerrar", false),
    ABRIR_CERRAR(null, "Abrir y cerrar", false),
    /** «otro» con texto (lavado, altavoz…) o una pieza desconocida: el detalle dice cuál. Tiene tope por reparación. */
    OTRO("otro", "Tareas con comentario", false),
    /** «otro» sin texto: vale como «otro», pero sin tope (como el programa externo). */
    SIN_COMENTARIO("otro", "Tareas con comentario", false),
    /** «otro» de glass que no es láser, abrir ni cerrar: 0 puntos, pero el teléfono cuenta como trabajado. */
    OTRO_REFURBISH(null, "Láser", false),
    /** «pulir» escrito en una reparación: pasa a PULIDO en la limpieza (o se quita si ese día hay un P). */
    PULIR("pulido", "Pulido", false);

    /** Orden de las barras de «De dónde salen los puntos». */
    public static final List<String> CATEGORIAS = List.of("Chasis", "Batería", "Cristal", "Pantalla", "Otras piezas",
            "Tareas con comentario", "Pulido", "Abrir y cerrar", "Láser");

    private final String clave;
    private final String categoria;
    private final boolean principal;

    Tarea(String clave, String categoria, boolean principal) {
        this.clave = clave;
        this.categoria = categoria;
        this.principal = principal;
    }

    public String categoria() { return categoria; }

    /** Las «principales» de la combinación: la de más valor entera y las demás a la mitad. */
    public boolean principal() { return principal; }

    /** Puntos antes de las reglas. Abrir y cerrar empiezan en 0: los paga Puntos si la reparación no tiene otro trabajo. */
    public double valorBase(Valores v) {
        return switch (this) {
            case ABRIR, CERRAR, ABRIR_CERRAR, OTRO_REFURBISH -> 0.0;
            default -> v.de(clave);
        };
    }
}
```

`est/Papel.java`:

```java
package com.reparaciones.servidor.estadisticas;

/** Papel en estadísticas de cada técnico (Tecnico.PAPEL_ESTADISTICA; spec D4). */
public enum Papel {
    REPARACION, CRISTAL, POSVENTA, APOYO, NO_CUENTA;

    /** Tiene objetivo y color de ritmo y entra en las medias de ritmo de su grupo. */
    public boolean cuentaEnRitmo() { return this == REPARACION || this == CRISTAL; }

    /** Grupo de comparación: «cristal», «reparacion» (también la posventa) o null (apoyo, no cuenta). */
    public String grupo() {
        return switch (this) {
            case CRISTAL -> "cristal";
            case REPARACION, POSVENTA -> "reparacion";
            default -> null;
        };
    }
}
```

`est/FilaTrabajo.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDateTime;

/** Una fila de la consulta: una pieza de un trabajo cerrado R, G o P (o el trabajo sin piezas, con tipo null).
 *  {@code cierre} ya en hora de Madrid. */
public record FilaTrabajo(String idRep, int idTec, String imei, LocalDateTime cierre, String tipo, String observaciones) {
    public char clase() { return idRep.charAt(0); }
}
```

`est/Evento.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDate;
import java.time.LocalDateTime;

/** Un trabajo hecho a un teléfono (spec §5.1): lo que cuenta y puntúa. repTec/repTel, extra y puntos los ponen
 *  Reparaciones, Jornadas y Puntos. */
public record Evento(int idTec, String imei, LocalDateTime cierre, Tarea tarea, String detalle, String pieza, char clase,
                     String modelo, String repTec, String repTel, boolean extra, double puntos) {

    public LocalDate dia() { return cierre.toLocalDate(); }

    public Evento conReparacion(String repTec, String repTel) {
        return new Evento(idTec, imei, cierre, tarea, detalle, pieza, clase, modelo, repTec, repTel, extra, puntos);
    }

    public Evento conExtra(boolean extra) {
        return new Evento(idTec, imei, cierre, tarea, detalle, pieza, clase, modelo, repTec, repTel, extra, puntos);
    }

    public Evento conPuntos(double puntos) {
        return new Evento(idTec, imei, cierre, tarea, detalle, pieza, clase, modelo, repTec, repTel, extra, puntos);
    }

    public Evento conTarea(Tarea tarea) {
        return new Evento(idTec, imei, cierre, tarea, detalle, pieza, clase, modelo, repTec, repTel, extra, puntos);
    }
}
```

- [ ] **Step 4: Escribir `Tareas`**

`est/Tareas.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.text.Normalizer;
import java.time.LocalDate;
import java.util.*;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * De las filas del ERP a eventos (spec §5.2). Sigue al programa externo (calidad/cargar.py: _tarea_pieza,
 * _categoria_otro, anotacion_rotura, leer_taller y limpiar_eventos) con una diferencia que no cambia nada: en el ERP
 * cada pieza es una fila con su propia observación, así que la regla del «+» entre varias piezas «otro» no hace falta.
 */
public final class Tareas {

    private Tareas() {}

    public record Resultado(List<Evento> eventos, List<FilaTrabajo> imeiNoValido, int duplicadosQuitados,
                            int pulirRepetidos, List<FilaTrabajo> sinPiezas) {}

    private static final Pattern IMEI = Pattern.compile("^\\d{14,15}$");
    private static final Pattern GLASS = Pattern.compile("^g(i|ix)");
    private static final Pattern CON_MODELO = Pattern.compile("i\\d|ix");
    private static final Pattern MODELO = Pattern.compile("^[a-z]+?(i\\d+(?:pro|plus|mini|e)?(?:max)?|ix(?:s|r)?(?:max)?)");
    private static final Pattern ROTA_GLASS = Pattern.compile("rota\\s+en\\s+(el\\s+)?(glass|cristal)");
    private static final Pattern ROTA_PROPIA = Pattern.compile("\\b(he|hemos)\\s+roto\\b|\\brot[oa]\\s+por\\s+mi\\b");
    private static final Pattern ROTA_PANT = Pattern.compile("pantalla\\s+rota\\b|\\brot[oa]\\s+(la\\s+)?pantalla");
    private static final Set<Tarea> UNA_VEZ = EnumSet.of(Tarea.BATERIA, Tarea.CHASIS, Tarea.PANTALLA, Tarea.GLASS, Tarea.MARCO);

    /** Minúsculas, sin tildes y sin espacios a los lados (programa externo, _norm). */
    public static String norm(String s) {
        if (s == null) return "";
        String x = Normalizer.normalize(s.strip().toLowerCase(Locale.ROOT), Normalizer.Form.NFD);
        return x.replaceAll("\\p{M}", "");
    }

    /** La tarea real de un «otro», por su texto ya normalizado (programa externo, _categoria_otro). */
    public static String categoriaOtro(String c) {
        c = c.replace("maq.laser", "maq. laser").replace("maq laser", "maq. laser");
        if (c.isEmpty()) return "sin comentario";
        if (c.contains("abrir") && c.contains("cerrar")) return "abrir+cerrar";
        if (c.contains("abrir")) return "abrir";
        if (c.contains("cerrar")) return "cerrar";
        if (c.contains("laser")) return "maq. laser";
        if (c.contains("lav") || c.contains("limp")) return "lavado/limpieza";
        String[][] reglas = {{"alt", "altavoz"}, {"boton", "botonera"}, {"puerto", "puerto de carga (otro)"},
                {"carga", "puerto de carga (otro)"}, {"tapa", "tapa trasera"}, {"calib", "calibrar bateria"},
                {"lente", "lente camara"}, {"flex", "flex"}, {"sensor", "sensor"}, {"prox", "sensor"},
                {"mic", "microfono"}, {"pulir", "pulir"}};
        for (String[] r : reglas) if (c.contains(r[0])) return r[1];
        return "otro: " + c.substring(0, Math.min(20, c.length()));
    }

    /** ¿El texto dice que la PANTALLA se ha roto? (programa externo, anotacion_rotura). */
    static boolean anotaPantallaRota(String textoNorm) {
        if (!textoNorm.contains("pantalla") && !textoNorm.contains("lcd")) return false;
        return ROTA_GLASS.matcher(textoNorm).find() || ROTA_PROPIA.matcher(textoNorm).find()
                || ROTA_PANT.matcher(textoNorm).find();
    }

    /** Tarea y detalle de un «otro» de reparación, o null si solo anota una pantalla rota. */
    private static Object[] deOtro(String texto) {
        String cat = categoriaOtro(texto);
        boolean sinTarea = cat.startsWith("otro: ") || cat.equals("sin comentario");
        if (anotaPantallaRota(texto) && sinTarea) return null;
        return switch (cat) {
            case "sin comentario" -> new Object[]{Tarea.SIN_COMENTARIO, null};
            case "abrir" -> new Object[]{Tarea.ABRIR, null};
            case "cerrar" -> new Object[]{Tarea.CERRAR, null};
            case "abrir+cerrar" -> new Object[]{Tarea.ABRIR_CERRAR, null};
            case "maq. laser" -> new Object[]{Tarea.LASER, null};
            case "pulir" -> new Object[]{Tarea.PULIR, null};
            default -> new Object[]{Tarea.OTRO, cat};
        };
    }

    /** Pieza con código (no «otro») → tarea y detalle (programa externo, _tarea_pieza). */
    private static Object[] dePieza(String p) {
        if (p.startsWith("bat")) return new Object[]{Tarea.BATERIA, null};
        if (p.startsWith("cha")) return new Object[]{Tarea.CHASIS, null};
        if (p.startsWith("lcd")) return new Object[]{Tarea.PANTALLA, null};
        if (p.startsWith("cam") || p.startsWith("flexcam")) return new Object[]{Tarea.CAMARA, null};
        if (p.startsWith("face")) return new Object[]{Tarea.FACE_ID, null};
        if (p.startsWith("carg")) return new Object[]{Tarea.PUERTO_CARGA, null};
        if (p.startsWith("dg")) return new Object[]{Tarea.DIGITALIZADOR, null};
        if (p.startsWith("tapa")) return new Object[]{Tarea.TAPA, null};
        // tarea escrita a mano en vez de un código: se lee como un comentario
        if (p.contains(" ") || !CON_MODELO.matcher(p).find()) {
            String cat = categoriaOtro(norm(p));
            return new Object[]{Tarea.OTRO, cat.startsWith("otro: ") ? "pieza desconocida" : cat};
        }
        return new Object[]{Tarea.OTRO, "pieza desconocida"};
    }

    private static String modelo(String pieza) {
        Matcher m = MODELO.matcher(pieza);
        return m.find() ? m.group(1) : null;
    }

    public static Resultado eventos(List<FilaTrabajo> filas) {
        List<Evento> crudos = new ArrayList<>();
        List<FilaTrabajo> malos = new ArrayList<>();
        List<FilaTrabajo> sinPiezas = new ArrayList<>();
        Set<String> pulidosVistos = new HashSet<>();
        for (FilaTrabajo f : filas) {
            String imei = f.imei() == null ? "" : f.imei().strip();
            char clase = f.clase();
            if (clase == 'P') {
                if (!pulidosVistos.add(f.idRep())) continue;        // un P con varias filas es un solo pulido
                if (!IMEI.matcher(imei).matches()) { malos.add(f); continue; }
                crudos.add(new Evento(f.idTec(), imei, f.cierre(), Tarea.PULIDO, null, "pulido", 'P', null, null, null, false, 0));
                continue;
            }
            if (f.tipo() == null) { sinPiezas.add(f); continue; }
            String p = f.tipo().strip().toLowerCase(Locale.ROOT);
            if (p.length() <= 2) continue;
            if (!IMEI.matcher(imei).matches()) { malos.add(f); continue; }
            String texto = norm(f.observaciones());
            Object[] td;
            if (clase == 'G') {
                if (p.startsWith("mc")) td = new Object[]{Tarea.MARCO, null};
                else if (GLASS.matcher(p).find()) td = new Object[]{Tarea.GLASS, null};
                else if (p.startsWith("otro")) {
                    String cat = categoriaOtro(texto);
                    td = switch (cat) {
                        case "maq. laser" -> new Object[]{Tarea.LASER, null};
                        case "abrir" -> new Object[]{Tarea.ABRIR, null};
                        case "cerrar" -> new Object[]{Tarea.CERRAR, null};
                        case "abrir+cerrar" -> new Object[]{Tarea.ABRIR_CERRAR, null};
                        default -> new Object[]{Tarea.OTRO_REFURBISH, null};
                    };
                } else td = dePieza(p);
            } else {
                td = p.startsWith("otro") ? deOtro(texto) : dePieza(p);
                if (td == null) continue;                       // solo anota una pantalla rota
            }
            crudos.add(new Evento(f.idTec(), imei, f.cierre(), (Tarea) td[0], (String) td[1], p, clase, modelo(p),
                    null, null, false, 0));
        }
        return limpiar(crudos, malos, sinPiezas);
    }

    /** Duplicados y «pulir» (programa externo, limpiar_eventos). */
    private static Resultado limpiar(List<Evento> crudos, List<FilaTrabajo> malos, List<FilaTrabajo> sinPiezas) {
        List<Evento> out = new ArrayList<>();
        Set<String> vistos = new HashSet<>();
        int dup = 0;
        for (Evento e : crudos) {
            if (UNA_VEZ.contains(e.tarea())) {
                String k = e.imei() + "|" + e.dia() + "|" + e.idTec() + "|" + e.tarea() + "|" + e.pieza();
                if (!vistos.add(k)) { dup++; continue; }
            }
            out.add(e);
        }
        Set<String> pulidos = new HashSet<>();
        for (Evento e : out) if (e.tarea() == Tarea.PULIDO) pulidos.add(e.imei() + "|" + e.dia());
        List<Evento> fin = new ArrayList<>();
        int pulirRep = 0;
        for (Evento e : out) {
            if (e.tarea() == Tarea.PULIR) {
                if (pulidos.contains(e.imei() + "|" + e.dia())) { pulirRep++; continue; }
                fin.add(e.conTarea(Tarea.PULIDO));
            } else fin.add(e);
        }
        return new Resultado(List.copyOf(fin), List.copyOf(malos), dup, pulirRep, List.copyOf(sinPiezas));
    }

    /** Para pruebas y para el DAO: el día de un cierre. */
    static LocalDate dia(FilaTrabajo f) { return f.cierre().toLocalDate(); }
}
```

- [ ] **Step 5: Comprobar que pasa**

Run: `mvn -q test -Dtest=TareasTest 2>&1 | tail -15`
Expected: verde (9 pruebas). Si `elOtroSeLeePorSuTexto` falla en «Lavado cámara», revisar que `norm` quita la tilde antes de buscar «lav».

- [ ] **Step 6: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor/estadisticas
git commit -m "feat(estadisticas): de pieza a tarea como el programa externo (otro por su texto, duplicados y pulir)"
```

---

### Task 3: `Reparaciones` y `Puntos` (unión, abrir/cerrar, combinación)

**Files:**
- Create: `est/Reparaciones.java`, `est/Puntos.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/PuntosTest.java`

**Interfaces:**
- Consumes: `Evento`, `Tarea`, `Valores` (Tarea 2).
- Produces:
  - `Reparaciones.asignar(List<Evento>, int unionDias) : List<Evento>`, en el mismo orden. `repTec = "idTec|imei|primerDía"`, `repTel = "imei|primerDía"`.
  - `Puntos.calcular(List<Evento> conReparacion, Valores) : List<Evento>`, en el mismo orden, con `puntos` puestos.

- [ ] **Step 1: Escribir las pruebas (los ejemplos de `VALORACION_V7.md`)**

`src/test/java/com/reparaciones/servidor/estadisticas/PuntosTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** Valoración v7 (spec §5.4; programa externo modelo.puntos_y_jornadas, modelo.combinar_tareas; VALORACION_V7.md §3). */
class PuntosTest {

    static final Valores V = Valores.v7();
    static final LocalDateTime LUN = LocalDateTime.of(2026, 12, 14, 10, 0);

    static Evento e(int tec, String imei, LocalDateTime cuando, Tarea t) {
        return new Evento(tec, imei, cuando, t, t == Tarea.OTRO ? "lavado/limpieza" : null, "x", 'R', null, null, null, false, 0);
    }

    static double total(Evento... ev) {
        var conRep = Reparaciones.asignar(List.of(ev), V.unionDias());
        return Puntos.calcular(conRep, V).stream().mapToDouble(Evento::puntos).sum();
    }

    static final String A = "350000000000001";

    @Test void bateriaSola() { assertEquals(1.0, total(e(1, A, LUN, Tarea.BATERIA)), 1e-9); }

    @Test void bateriaYPantallaLaDeMasValorEnteraYLaOtraALaMitad() {
        assertEquals(2.0, total(e(1, A, LUN, Tarea.BATERIA), e(1, A, LUN, Tarea.PANTALLA)), 1e-9);
    }

    @Test void chasisYBateriaSoloSumaUnCuarto() {
        assertEquals(3.25, total(e(1, A, LUN, Tarea.CHASIS), e(1, A, LUN, Tarea.BATERIA)), 1e-9);
    }

    @Test void bateriaYLavado() {
        assertEquals(1.75, total(e(1, A, LUN, Tarea.BATERIA), e(1, A, LUN, Tarea.OTRO)), 1e-9);
    }

    @Test void chasisPantallaYTresOtrosLlegaAlMaximoDeCuatro() {
        assertEquals(4.0, total(e(1, A, LUN, Tarea.CHASIS), e(1, A, LUN, Tarea.PANTALLA), e(1, A, LUN, Tarea.OTRO),
                e(1, A, LUN, Tarea.OTRO), e(1, A, LUN, Tarea.OTRO)), 1e-9);
    }

    @Test void losOtroNoPasanDeUnoYMedio() {
        assertEquals(1.5, total(e(1, A, LUN, Tarea.OTRO), e(1, A, LUN, Tarea.OTRO), e(1, A, LUN, Tarea.OTRO)), 1e-9);
    }

    @Test void abrirYCerrarSolosValenTresCuartos() {
        assertEquals(0.75, total(e(1, A, LUN, Tarea.ABRIR), e(1, A, LUN.plusHours(3), Tarea.CERRAR)), 1e-9);
        assertEquals(0.75, total(e(1, A, LUN, Tarea.ABRIR_CERRAR)), 1e-9);
        assertEquals(0.75, total(e(1, A, LUN, Tarea.ABRIR_CERRAR), e(1, A, LUN, Tarea.ABRIR_CERRAR)), 1e-9);   // máximo
    }

    @Test void abrirHoyYBateriaMananaEsUnaReparacionYLaAperturaNoSePaga() {
        assertEquals(1.0, total(e(1, A, LUN, Tarea.ABRIR), e(1, A, LUN.plusDays(1), Tarea.BATERIA)), 1e-9);
    }

    @Test void elLaserNoAnulaAbrirNiCerrar() {
        assertEquals(0.375 + 0.25, total(e(1, A, LUN, Tarea.ABRIR), e(1, A, LUN, Tarea.LASER)), 1e-9);
    }

    @Test void conPantallaAbrirNoSePaga() {
        assertEquals(1.5, total(e(1, A, LUN, Tarea.ABRIR), e(1, A, LUN, Tarea.PANTALLA)), 1e-9);
    }

    @Test void cadaTecnicoTieneSuReparacion() {
        // dos técnicos en el mismo teléfono: abrir de uno y batería del otro no se juntan
        assertEquals(0.375 + 1.0, total(e(1, A, LUN, Tarea.ABRIR), e(2, A, LUN, Tarea.BATERIA)), 1e-9);
    }

    @Test void masDeTresDiasDeHuecoSonDosReparaciones() {
        var ev = Reparaciones.asignar(List.of(e(1, A, LUN, Tarea.BATERIA), e(1, A, LUN.plusDays(4), Tarea.BATERIA)), 3);
        assertNotEquals(ev.get(0).repTec(), ev.get(1).repTec());
        var ev2 = Reparaciones.asignar(List.of(e(1, A, LUN, Tarea.BATERIA), e(1, A, LUN.plusDays(3), Tarea.BATERIA)), 3);
        assertEquals(ev2.get(0).repTec(), ev2.get(1).repTec());
        assertEquals("1|" + A + "|2026-12-14", ev2.get(1).repTec());
        assertEquals(A + "|2026-12-14", ev2.get(1).repTel());
    }

    @Test void laReparacionDelTelefonoJuntaATodosLosTecnicos() {
        var ev = Reparaciones.asignar(List.of(e(1, A, LUN, Tarea.ABRIR), e(2, A, LUN.plusDays(1), Tarea.GLASS)), 3);
        assertEquals(ev.get(0).repTel(), ev.get(1).repTel());
        assertNotEquals(ev.get(0).repTec(), ev.get(1).repTec());
    }

    @Test void conservaElOrden() {
        List<Evento> ev = new ArrayList<>(List.of(e(2, A, LUN, Tarea.CHASIS), e(1, A, LUN, Tarea.BATERIA)));
        var out = Puntos.calcular(Reparaciones.asignar(ev, 3), V);
        assertEquals(Tarea.CHASIS, out.get(0).tarea());
        assertEquals(3.0, out.get(0).puntos(), 1e-9);
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=PuntosTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existen `Reparaciones` ni `Puntos`).

- [ ] **Step 3: Escribir `Reparaciones` y `Puntos`**

`est/Reparaciones.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.*;
import java.util.function.Function;

/**
 * Una reparación es todo lo que un técnico hace al mismo IMEI con un hueco de {@code unionDias} días como mucho
 * entre un día y el siguiente (spec §5.3; programa externo modelo.reparaciones). La reparación del teléfono es lo
 * mismo sin mirar el técnico: es la que cuenta como «teléfono» en el taller y en los grupos.
 */
public final class Reparaciones {

    private Reparaciones() {}

    public static List<Evento> asignar(List<Evento> eventos, int unionDias) {
        int n = eventos.size();
        String[] porTec = new String[n];
        String[] porTel = new String[n];
        Integer[] orden = new Integer[n];
        for (int i = 0; i < n; i++) orden[i] = i;
        Arrays.sort(orden, Comparator.comparing((Integer i) -> eventos.get(i).idTec())
                .thenComparing(i -> eventos.get(i).imei()).thenComparing(i -> eventos.get(i).cierre()));
        marcar(eventos, orden, porTec, e -> e.idTec() + "|" + e.imei(), unionDias);
        Arrays.sort(orden, Comparator.comparing((Integer i) -> eventos.get(i).imei())
                .thenComparing(i -> eventos.get(i).cierre()));
        marcar(eventos, orden, porTel, Evento::imei, unionDias);
        List<Evento> out = new ArrayList<>(n);
        for (int i = 0; i < n; i++) out.add(eventos.get(i).conReparacion(porTec[i], porTel[i]));
        return out;
    }

    private static void marcar(List<Evento> ev, Integer[] orden, String[] out, Function<Evento, String> grupo, int union) {
        String grupoAnt = null;
        LocalDate diaAnt = null;
        LocalDate inicio = null;
        for (int i : orden) {
            Evento e = ev.get(i);
            String g = grupo.apply(e);
            if (!g.equals(grupoAnt) || ChronoUnit.DAYS.between(diaAnt, e.dia()) > union) inicio = e.dia();
            out[i] = g + "|" + inicio;
            grupoAnt = g;
            diaAnt = e.dia();
        }
    }
}
```

`est/Puntos.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.*;

/**
 * Puntos de cada evento (spec §5.4; programa externo modelo.puntos_y_jornadas y modelo.combinar_tareas), por
 * reparación del técnico:
 * 1. valor de la tarea (abrir, cerrar y «otro refurbish» empiezan en 0);
 * 2. abrir y cerrar se pagan si la reparación no tiene otro trabajo con puntos (el láser no cuenta) ni pantalla, con un
 *    máximo de abrir + cerrar;
 * 3. combinación: la principal de más valor entera y las demás × comb_segunda (la batería o la tapa con chasis,
 *    comb_bateria_chasis); los «otro» hasta comb_tope_otro; el total hasta comb_tope_telefono.
 */
public final class Puntos {

    private Puntos() {}

    private static final Set<Tarea> ABRIR_CERRAR = EnumSet.of(Tarea.ABRIR, Tarea.CERRAR, Tarea.ABRIR_CERRAR);

    public static List<Evento> calcular(List<Evento> eventos, Valores v) {
        int n = eventos.size();
        double[] p = new double[n];
        Map<String, List<Integer>> porRep = new LinkedHashMap<>();
        for (int i = 0; i < n; i++) {
            Evento e = eventos.get(i);
            p[i] = e.tarea().valorBase(v);
            porRep.computeIfAbsent(e.repTec(), k -> new ArrayList<>()).add(i);
        }
        double abrir = v.de("abrir"), cerrar = v.de("cerrar");
        for (List<Integer> idx : porRep.values()) {
            pagarAbrirCerrar(eventos, idx, p, abrir, cerrar);
            combinar(eventos, idx, p, v);
        }
        List<Evento> out = new ArrayList<>(n);
        for (int i = 0; i < n; i++) out.add(eventos.get(i).conPuntos(p[i]));
        return out;
    }

    private static void pagarAbrirCerrar(List<Evento> ev, List<Integer> idx, double[] p, double abrir, double cerrar) {
        boolean otroTrabajo = idx.stream().anyMatch(i -> !ABRIR_CERRAR.contains(ev.get(i).tarea())
                && ev.get(i).tarea() != Tarea.LASER && p[i] > 0);
        boolean pantalla = idx.stream().anyMatch(i -> ev.get(i).tarea() == Tarea.PANTALLA);
        if (otroTrabajo || pantalla) return;
        double suma = 0;
        for (int i : idx) {
            switch (ev.get(i).tarea()) {
                case ABRIR -> p[i] = abrir;
                case CERRAR -> p[i] = cerrar;
                case ABRIR_CERRAR -> p[i] = abrir + cerrar;
                default -> { continue; }
            }
            suma += p[i];
        }
        double tope = abrir + cerrar;
        if (suma > tope) for (int i : idx) if (ABRIR_CERRAR.contains(ev.get(i).tarea())) p[i] = p[i] * tope / suma;
    }

    private static void combinar(List<Evento> ev, List<Integer> idx, double[] p, Valores v) {
        List<Integer> principales = new ArrayList<>(idx.stream()
                .filter(i -> ev.get(i).tarea().principal() && p[i] > 0).toList());
        principales.sort((a, b) -> Double.compare(p[b], p[a]));      // estable: a igual valor, el orden de llegada
        if (principales.size() > 1) {
            Tarea top = ev.get(principales.get(0)).tarea();
            for (int k = 1; k < principales.size(); k++) {
                int i = principales.get(k);
                Tarea t = ev.get(i).tarea();
                p[i] = (top == Tarea.CHASIS && (t == Tarea.BATERIA || t == Tarea.TAPA))
                        ? v.de("comb_bateria_chasis") : p[i] * v.de("comb_segunda");
            }
        }
        double otros = 0;
        for (int i : idx) if (ev.get(i).tarea() == Tarea.OTRO && p[i] > 0) otros += p[i];
        double topeOtro = v.de("comb_tope_otro");
        if (otros > topeOtro) for (int i : idx) if (ev.get(i).tarea() == Tarea.OTRO && p[i] > 0) p[i] = p[i] * topeOtro / otros;
        double total = 0;
        for (int i : idx) total += p[i];
        double tope = v.de("comb_tope_telefono");
        if (total > tope) for (int i : idx) p[i] = p[i] * tope / total;
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest='PuntosTest,TareasTest' 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor/estadisticas
git commit -m "feat(estadisticas): reparaciones de varios dias y valoracion v7 (abrir y cerrar, combinacion y topes)"
```

---

### Task 4: `Jornadas` (hora extra, jornadas, horas extra estimadas)

**Files:**
- Create: `est/Jornadas.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/JornadasTest.java`

**Interfaces:**
- Consumes: `Horario`, `Horario.Franja`, `Periodos` (1.10.0); `Evento` (Tarea 2).
- Produces:
  - `interface Jornadas.Horarios { Horario de(int idTec, LocalDate dia); }` y `static Horarios desde(Map<Integer, Periodos>)`, que da el del taller si el técnico no tiene periodos.
  - `static boolean esExtra(LocalDateTime cierre, Horario h, Set<LocalDate> festivos)`.
  - `static List<Evento> marcar(List<Evento>, Horarios, Set<LocalDate> festivos)`, con `extra` puesto.
  - `record DiaJornada(int idTec, LocalDate dia, double horas)` con `jornadas()` (= horas / 8).
  - `static List<DiaJornada> jornadas(List<Evento> marcados, Horarios)`.
  - `record HorasExtra(int idTec, LocalDate dia, double horas)`.
  - `static List<HorasExtra> horasExtra(List<Evento> marcados, Horarios, Set<LocalDate> festivos)`.
  - `static double fraccionHasta(Horario.Franja, LocalTime corte)`: lo que va de la franja hasta la hora de corte, de 0 a 1 (para «Hoy»).

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/JornadasTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;

import java.time.*;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Jornada de 8 h y horas extra con el horario de cada técnico (spec §5.5; programa externo modelo.es_extra,
 *  horas_del_dia, estimar_horas_extra). 2026-12-14 es lunes, 2026-12-18 viernes, 2026-12-19 sábado. */
class JornadasTest {

    static final LocalDate LUN = LocalDate.of(2026, 12, 14), VIE = LocalDate.of(2026, 12, 18), SAB = LocalDate.of(2026, 12, 19);
    static final Horario MANANA = manana();
    static final Set<LocalDate> SIN_FESTIVOS = Set.of();

    static Horario manana() {
        Map<DayOfWeek, Horario.Franja> m = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : List.of(DayOfWeek.MONDAY, DayOfWeek.TUESDAY, DayOfWeek.WEDNESDAY, DayOfWeek.THURSDAY, DayOfWeek.FRIDAY))
            m.put(d, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        return new Horario(m, true);
    }

    static Evento e(int tec, LocalDateTime cuando) {
        return new Evento(tec, "350000000000001", cuando, Tarea.BATERIA, null, "bati13", 'R', null, null, null, false, 1);
    }

    static final Jornadas.Horarios TALLER_SALVO_2 = (tec, dia) -> tec == 2 ? MANANA : Horario.TALLER;

    @Test void horaExtraConElHorarioDelTaller() {
        assertFalse(Jornadas.esExtra(LUN.atTime(18, 15), Horario.TALLER, SIN_FESTIVOS));
        assertTrue(Jornadas.esExtra(LUN.atTime(18, 16), Horario.TALLER, SIN_FESTIVOS));
        assertFalse(Jornadas.esExtra(LUN.atTime(7, 50), Horario.TALLER, SIN_FESTIVOS));    // antes de la entrada: normal
        assertTrue(Jornadas.esExtra(VIE.atTime(14, 46), Horario.TALLER, SIN_FESTIVOS));
        assertTrue(Jornadas.esExtra(SAB.atTime(10, 0), Horario.TALLER, SIN_FESTIVOS));
        assertTrue(Jornadas.esExtra(LUN.atTime(10, 0), Horario.TALLER, Set.of(LUN)));       // festivo
    }

    @Test void horaExtraConUnHorarioDeMananas() {
        assertTrue(Jornadas.esExtra(LUN.atTime(16, 0), MANANA, SIN_FESTIVOS));
        assertFalse(Jornadas.esExtra(LUN.atTime(8, 10), MANANA, SIN_FESTIVOS));
        assertFalse(Jornadas.esExtra(LUN.atTime(14, 45), MANANA, SIN_FESTIVOS));
    }

    @Test void jornadasDeOchoHorasPorDiaConCierreEnHorario() {
        var ev = Jornadas.marcar(List.of(e(1, LUN.atTime(10, 0)), e(1, VIE.atTime(10, 0)), e(2, LUN.atTime(9, 0)),
                e(1, SAB.atTime(10, 0)), e(2, VIE.atTime(16, 0))), TALLER_SALVO_2, SIN_FESTIVOS);
        var j = Jornadas.jornadas(ev, TALLER_SALVO_2);
        Map<String, Double> m = new HashMap<>();
        for (var d : j) m.put(d.idTec() + "|" + d.dia(), d.jornadas());
        assertEquals(1.125, m.get("1|" + LUN), 1e-9);
        assertEquals(0.75, m.get("1|" + VIE), 1e-9);
        assertEquals(0.75, m.get("2|" + LUN), 1e-9);
        assertFalse(m.containsKey("1|" + SAB));      // solo horas extra: no es jornada
        assertFalse(m.containsKey("2|" + VIE));      // un cierre a las 16:00 con horario de mañanas: hora extra
        assertEquals(3, j.size());
    }

    @Test void horasExtraEstimadasPorElUltimoCierre() {
        var ev = Jornadas.marcar(List.of(e(1, SAB.atTime(8, 0)), e(1, SAB.atTime(12, 0)), e(1, LUN.atTime(19, 0)),
                e(3, LUN.atTime(18, 16))), TALLER_SALVO_2, SIN_FESTIVOS);
        Map<String, Double> m = new HashMap<>();
        for (var h : Jornadas.horasExtra(ev, TALLER_SALVO_2, SIN_FESTIVOS)) m.put(h.idTec() + "|" + h.dia(), h.horas());
        assertEquals(4.0, m.get("1|" + SAB), 1e-9);          // sábado: desde su primer cierre (8:00, antes de las 8:30)
        assertEquals(1.0, m.get("1|" + LUN), 1e-9);          // lunes: desde la salida (18:00)
        assertEquals(0.27, m.get("3|" + LUN), 0.01);         // 16 minutos
        var unSoloMinuto = Jornadas.marcar(List.of(e(1, VIE.atTime(14, 46))), TALLER_SALVO_2, SIN_FESTIVOS);
        assertEquals(0.27, Jornadas.horasExtra(unSoloMinuto, TALLER_SALVO_2, SIN_FESTIVOS).get(0).horas(), 0.01);
        var sabadoTarde = Jornadas.marcar(List.of(e(1, SAB.atTime(8, 40))), TALLER_SALVO_2, SIN_FESTIVOS);
        assertEquals(0.25, Jornadas.horasExtra(sabadoTarde, TALLER_SALVO_2, SIN_FESTIVOS).get(0).horas(), 1e-9);   // mínimo
    }

    @Test void fraccionDeLaFranjaHastaUnaHora() {
        var f = Horario.TALLER.franjaDe(DayOfWeek.MONDAY);       // 8:30 a 18:00
        assertEquals(0.0, Jornadas.fraccionHasta(f, LocalTime.of(8, 0)), 1e-9);
        assertEquals(0.5, Jornadas.fraccionHasta(f, LocalTime.of(13, 15)), 1e-9);
        assertEquals(1.0, Jornadas.fraccionHasta(f, LocalTime.of(20, 0)), 1e-9);
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=JornadasTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existe `Jornadas`).

- [ ] **Step 3: Escribir `Jornadas`**

`est/Jornadas.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;

import java.time.*;
import java.util.*;

/**
 * Jornada y horas extra con el horario de cada técnico (spec §5.5; programa externo modelo.es_extra, horas_del_dia y
 * estimar_horas_extra). Diferencia decidida con la 1.10.0: la salida es la del horario de cada técnico, no la del taller.
 */
public final class Jornadas {

    private Jornadas() {}

    /** Lo cerrado hasta 15 minutos después de la salida es del horario normal (se cierra al acabar). */
    public static final int MARGEN_MIN = 15;
    /** Sábado, domingo, festivo o día que no trabaja: las horas extra se cuentan desde aquí (o desde el primer cierre). */
    public static final LocalTime INICIO_SIN_JORNADA = LocalTime.of(8, 30);
    public static final double HORAS_JORNADA = 8.0;
    public static final double MIN_HORAS_EXTRA = 0.25;

    public interface Horarios {
        Horario de(int idTec, LocalDate dia);
    }

    public static Horarios desde(Map<Integer, Periodos> periodos) {
        return (tec, dia) -> {
            Periodos p = periodos.get(tec);
            return p == null ? Horario.TALLER : p.en(dia);
        };
    }

    public record DiaJornada(int idTec, LocalDate dia, double horas) {
        public double jornadas() { return horas / HORAS_JORNADA; }
    }

    public record HorasExtra(int idTec, LocalDate dia, double horas) {}

    private static int minuto(LocalTime t) { return t.getHour() * 60 + t.getMinute(); }

    public static boolean esExtra(LocalDateTime cierre, Horario h, Set<LocalDate> festivos) {
        if (festivos.contains(cierre.toLocalDate())) return true;
        Horario.Franja f = h.franjaDe(cierre.getDayOfWeek());
        if (f == null) return true;
        return minuto(cierre.toLocalTime()) > minuto(f.salida()) + MARGEN_MIN;
    }

    public static List<Evento> marcar(List<Evento> eventos, Horarios horarios, Set<LocalDate> festivos) {
        List<Evento> out = new ArrayList<>(eventos.size());
        for (Evento e : eventos) out.add(e.conExtra(esExtra(e.cierre(), horarios.de(e.idTec(), e.dia()), festivos)));
        return out;
    }

    /** Un día de un técnico es jornada si tiene algún cierre en horario normal; vale las horas de su horario ese día. */
    public static List<DiaJornada> jornadas(List<Evento> marcados, Horarios horarios) {
        Map<String, DiaJornada> out = new LinkedHashMap<>();
        for (Evento e : marcados) {
            if (e.extra()) continue;
            out.computeIfAbsent(e.idTec() + "|" + e.dia(), k ->
                    new DiaJornada(e.idTec(), e.dia(), horarios.de(e.idTec(), e.dia()).horasDe(e.dia().getDayOfWeek())));
        }
        return List.copyOf(out.values());
    }

    /** Horas extra por técnico y día, por la hora de su último cierre (decisión de dirección en el programa externo). */
    public static List<HorasExtra> horasExtra(List<Evento> marcados, Horarios horarios, Set<LocalDate> festivos) {
        Map<String, int[]> minMax = new LinkedHashMap<>();
        Map<String, Evento> primero = new HashMap<>();
        for (Evento e : marcados) {
            if (!e.extra()) continue;
            String k = e.idTec() + "|" + e.dia();
            int m = minuto(e.cierre().toLocalTime());
            minMax.merge(k, new int[]{m, m}, (a, b) -> new int[]{Math.min(a[0], b[0]), Math.max(a[1], b[1])});
            primero.putIfAbsent(k, e);
        }
        List<HorasExtra> out = new ArrayList<>();
        for (var en : minMax.entrySet()) {
            Evento e = primero.get(en.getKey());
            Horario.Franja f = festivos.contains(e.dia()) ? null
                    : horarios.de(e.idTec(), e.dia()).franjaDe(e.dia().getDayOfWeek());
            int ini = f == null ? Math.min(minuto(INICIO_SIN_JORNADA), en.getValue()[0]) : minuto(f.salida());
            double horas = Math.max((en.getValue()[1] - ini) / 60.0, MIN_HORAS_EXTRA);
            out.add(new HorasExtra(e.idTec(), e.dia(), horas));
        }
        return out;
    }

    /** Parte de la franja que ha pasado a una hora (0 antes de la entrada, 1 desde la salida). Para «Hoy». */
    public static double fraccionHasta(Horario.Franja f, LocalTime corte) {
        int a = minuto(f.entrada()), b = minuto(f.salida()), c = minuto(corte);
        if (c <= a) return 0;
        if (c >= b) return 1;
        return (c - a) / (double) (b - a);
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=JornadasTest 2>&1 | tail -15`
Expected: verde. Si `new Horario(m, true)` no compila, mirar el constructor de `Horario` en `main` (Tarea 0, Step 4) y ajustar `manana()`.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas/Jornadas.java src/test/java/com/reparaciones/servidor/estadisticas/JornadasTest.java
git commit -m "feat(estadisticas): jornada de 8 h y horas extra con el horario de cada tecnico"
```

---

### Task 5: `Calendario` (los periodos)

**Files:**
- Create: `est/Calendario.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/CalendarioTest.java`

**Interfaces:**
- Produces:
  - `Calendario.INICIO = 2026-06-11`;
  - `enum Calendario.Tipo { DIA, ULT7, SEMANA, BLOQUE, MES, ULT6M }`;
  - `record Calendario.Periodo(String id, Tipo tipo, String etiqueta, LocalDate desde, LocalDate hasta, boolean enCurso, boolean incompleto)` con `boolean contiene(LocalDate)`;
  - `new Calendario(LocalDate hoy, Collection<LocalDate> diasConTrabajo)`;
  - métodos: `List<Periodo> de(Tipo)` (del más reciente al más antiguo), `Optional<Periodo> buscar(String id)`, `Optional<Periodo> anterior(Periodo)`, `Periodo seisMeses()`, `List<Periodo> ultimas(Tipo, int n)` (del más antiguo al más reciente, para las evoluciones);
  - `static double minJornadas(Tipo)`;
  - `static String fechaLarga(LocalDate)` («martes 15 de diciembre»).
- Ids: `dia:2026-12-15`, `ult7`, `semana:2026-12-14` (su lunes), `bloque:2026-12-07` (su primer lunes), `mes:2026-12`, `ult6m`.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/CalendarioTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** Periodos como el programa externo (indicadores.periodos), con semanas de lunes a domingo (spec §4.1). */
class CalendarioTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 15);      // martes
    static final Calendario C = new Calendario(HOY, List.of(LocalDate.of(2026, 12, 14), LocalDate.of(2026, 12, 12),
            LocalDate.of(2026, 12, 11), LocalDate.of(2026, 12, 10)));

    @Test void dias() {
        var d = C.de(Calendario.Tipo.DIA);
        assertEquals(List.of("dia:2026-12-15", "dia:2026-12-14", "dia:2026-12-12", "dia:2026-12-11", "dia:2026-12-10"),
                d.stream().map(Calendario.Periodo::id).toList());
        assertEquals("Hoy, martes 15 de diciembre", d.get(0).etiqueta());
        assertTrue(d.get(0).enCurso());
        assertEquals("Lunes 14 de diciembre", d.get(1).etiqueta());
    }

    @Test void ultimos7DiasYSuAnterior() {
        var p = C.buscar("ult7").orElseThrow();
        assertEquals(LocalDate.of(2026, 12, 9), p.desde());
        assertEquals("Últimos 7 días (9-dic a 15-dic)", p.etiqueta());
        var a = C.anterior(p).orElseThrow();
        assertEquals(LocalDate.of(2026, 12, 2), a.desde());
        assertEquals(LocalDate.of(2026, 12, 8), a.hasta());
    }

    @Test void semanasDeLunesADomingoYLaEnCursoHastaHoy() {
        var s = C.de(Calendario.Tipo.SEMANA);
        assertEquals(26, s.size());
        assertEquals("semana:2026-12-14", s.get(0).id());
        assertEquals(HOY, s.get(0).hasta());
        assertTrue(s.get(0).enCurso());
        assertEquals("Semana del 14-dic al 20-dic (en curso)", s.get(0).etiqueta());
        assertEquals(LocalDate.of(2026, 6, 22), s.get(25).desde());
        assertEquals("semana:2026-12-07", C.anterior(s.get(0)).orElseThrow().id());
    }

    @Test void bloquesDeDosSemanas() {
        var b = C.de(Calendario.Tipo.BLOQUE);
        assertEquals("bloque:2026-12-07", b.get(0).id());
        assertEquals(HOY, b.get(0).hasta());
        assertEquals("Bloque del 7-dic al 20-dic (en curso)", b.get(0).etiqueta());
        assertEquals(LocalDate.of(2026, 11, 23), b.get(1).desde());
        assertEquals(LocalDate.of(2026, 12, 6), b.get(1).hasta());
    }

    @Test void mesesDesdeQueEmpiezaElErp() {
        var m = C.de(Calendario.Tipo.MES);
        assertEquals("mes:2026-12", m.get(0).id());
        assertEquals("Diciembre de 2026 (en curso)", m.get(0).etiqueta());
        var junio = m.get(m.size() - 1);
        assertEquals("mes:2026-06", junio.id());
        assertTrue(junio.incompleto());
        assertEquals("Junio de 2026 (incompleto: el ERP empieza el 11/06/2026)", junio.etiqueta());
    }

    @Test void seisMeses() {
        var p = C.seisMeses();
        assertEquals(LocalDate.of(2026, 6, 22), p.desde());
        assertEquals(HOY, p.hasta());
        assertFalse(p.incompleto());
    }

    @Test void ultimasParaLasEvoluciones() {
        var u = C.ultimas(Calendario.Tipo.SEMANA, 8);
        assertEquals(8, u.size());
        assertEquals("semana:2026-12-14", u.get(7).id());
    }

    @Test void volumenMinimo() {
        assertEquals(2, Calendario.minJornadas(Calendario.Tipo.SEMANA), 1e-9);
        assertEquals(20, Calendario.minJornadas(Calendario.Tipo.ULT6M), 1e-9);
        assertEquals(0.5, Calendario.minJornadas(Calendario.Tipo.DIA), 1e-9);
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=CalendarioTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existe `Calendario`).

- [ ] **Step 3: Escribir `Calendario`**

`est/Calendario.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.YearMonth;
import java.time.temporal.TemporalAdjusters;
import java.util.*;

/**
 * Los periodos de las pestañas (spec §4.1; programa externo indicadores.periodos con semanas «iso»): los 10 últimos
 * días con trabajo y hoy, los últimos 7 días, 26 semanas de lunes a domingo, bloques de 2 semanas, los meses desde que
 * empieza el ERP y los 6 meses (26 semanas). Nada antes de INICIO.
 */
public final class Calendario {

    public static final LocalDate INICIO = LocalDate.of(2026, 6, 11);
    public static final int SEMANAS = 26;
    public static final int DIAS_RECIENTES = 10;

    public enum Tipo { DIA, ULT7, SEMANA, BLOQUE, MES, ULT6M }

    public record Periodo(String id, Tipo tipo, String etiqueta, LocalDate desde, LocalDate hasta, boolean enCurso,
                          boolean incompleto) {
        public boolean contiene(LocalDate d) { return !d.isBefore(desde) && !d.isAfter(hasta); }
    }

    private static final String[] DIAS = {"lunes", "martes", "miércoles", "jueves", "viernes", "sábado", "domingo"};
    private static final String[] MESES = {"enero", "febrero", "marzo", "abril", "mayo", "junio", "julio", "agosto",
            "septiembre", "octubre", "noviembre", "diciembre"};

    private final LocalDate hoy;
    private final Map<Tipo, List<Periodo>> porTipo = new EnumMap<>(Tipo.class);

    public Calendario(LocalDate hoy, Collection<LocalDate> diasConTrabajo) {
        this.hoy = hoy;
        porTipo.put(Tipo.DIA, dias(diasConTrabajo));
        porTipo.put(Tipo.ULT7, List.of(new Periodo("ult7", Tipo.ULT7,
                "Últimos 7 días (" + corta(hoy.minusDays(6)) + " a " + corta(hoy) + ")", hoy.minusDays(6), hoy, true, false)));
        porTipo.put(Tipo.SEMANA, semanas());
        porTipo.put(Tipo.BLOQUE, bloques());
        porTipo.put(Tipo.MES, meses());
        LocalDate desde6 = lunes(hoy).minusDays(7L * SEMANAS - 7);
        porTipo.put(Tipo.ULT6M, List.of(new Periodo("ult6m", Tipo.ULT6M, "Últimos 6 meses (26 semanas)", desde6, hoy,
                true, desde6.isBefore(INICIO))));
    }

    public static double minJornadas(Tipo t) {
        return switch (t) {
            case DIA -> 0.5;
            case ULT7, SEMANA -> 2;
            case BLOQUE -> 4;
            case MES -> 8;
            case ULT6M -> 20;
        };
    }

    public static String fechaLarga(LocalDate d) {
        return DIAS[d.getDayOfWeek().getValue() - 1] + " " + d.getDayOfMonth() + " de " + MESES[d.getMonthValue() - 1];
    }

    private static String corta(LocalDate d) { return d.getDayOfMonth() + "-" + MESES[d.getMonthValue() - 1].substring(0, 3); }

    private static String mayus(String s) { return Character.toUpperCase(s.charAt(0)) + s.substring(1); }

    private static LocalDate lunes(LocalDate d) { return d.with(TemporalAdjusters.previousOrSame(DayOfWeek.MONDAY)); }

    private List<Periodo> dias(Collection<LocalDate> conTrabajo) {
        List<Periodo> out = new ArrayList<>();
        out.add(new Periodo("dia:" + hoy, Tipo.DIA, "Hoy, " + fechaLarga(hoy), hoy, hoy, true, false));
        conTrabajo.stream().filter(d -> d.isBefore(hoy) && !d.isBefore(INICIO)).distinct()
                .sorted(Comparator.reverseOrder()).limit(DIAS_RECIENTES)
                .forEach(d -> out.add(new Periodo("dia:" + d, Tipo.DIA, mayus(fechaLarga(d)), d, d, false, false)));
        return out;
    }

    private List<Periodo> semanas() {
        List<Periodo> out = new ArrayList<>();
        LocalDate l = lunes(hoy);
        for (int k = 0; k < SEMANAS; k++, l = l.minusWeeks(1)) {
            LocalDate fin = l.plusDays(6);
            if (fin.isBefore(INICIO)) break;
            boolean enCurso = !fin.isBefore(hoy);
            out.add(new Periodo("semana:" + l, Tipo.SEMANA, "Semana del " + corta(l) + " al " + corta(fin)
                    + (enCurso ? " (en curso)" : ""), l, enCurso ? hoy : fin, enCurso, l.isBefore(INICIO)));
        }
        return out;
    }

    private List<Periodo> bloques() {
        List<Periodo> out = new ArrayList<>();
        LocalDate l = lunes(hoy).minusWeeks(1);
        for (int k = 0; k < SEMANAS / 2; k++, l = l.minusWeeks(2)) {
            LocalDate fin = l.plusDays(13);
            if (fin.isBefore(INICIO)) break;
            boolean enCurso = !fin.isBefore(hoy);
            out.add(new Periodo("bloque:" + l, Tipo.BLOQUE, "Bloque del " + corta(l) + " al " + corta(fin)
                    + (enCurso ? " (en curso)" : ""), l, enCurso ? hoy : fin, enCurso, l.isBefore(INICIO)));
        }
        return out;
    }

    private List<Periodo> meses() {
        List<Periodo> out = new ArrayList<>();
        for (YearMonth m = YearMonth.from(hoy); !m.isBefore(YearMonth.from(INICIO)); m = m.minusMonths(1)) {
            LocalDate desde = m.atDay(1), fin = m.atEndOfMonth();
            boolean enCurso = !fin.isBefore(hoy), incompleto = desde.isBefore(INICIO);
            String et = mayus(MESES[m.getMonthValue() - 1]) + " de " + m.getYear()
                    + (enCurso ? " (en curso)" : incompleto ? " (incompleto: el ERP empieza el 11/06/2026)" : "");
            out.add(new Periodo("mes:" + m, Tipo.MES, et, desde, enCurso ? hoy : fin, enCurso, incompleto));
        }
        return out;
    }

    public List<Periodo> de(Tipo t) { return porTipo.get(t); }

    public Periodo seisMeses() { return porTipo.get(Tipo.ULT6M).get(0); }

    public Optional<Periodo> buscar(String id) {
        return porTipo.values().stream().flatMap(List::stream).filter(p -> p.id().equals(id)).findFirst();
    }

    public Optional<Periodo> anterior(Periodo p) {
        if (p.tipo() == Tipo.ULT7) {
            LocalDate h = p.desde().minusDays(1);
            return Optional.of(new Periodo("ult7a", Tipo.ULT7, "Los 7 días anteriores", h.minusDays(6), h, false, false));
        }
        if (p.tipo() == Tipo.DIA || p.tipo() == Tipo.ULT6M) return Optional.empty();
        List<Periodo> l = porTipo.get(p.tipo());
        int i = l.indexOf(p);
        return i >= 0 && i + 1 < l.size() ? Optional.of(l.get(i + 1)) : Optional.empty();
    }

    /** Los n periodos más recientes de un tipo, del más antiguo al más reciente. */
    public List<Periodo> ultimas(Tipo t, int n) {
        List<Periodo> l = new ArrayList<>(porTipo.get(t).subList(0, Math.min(n, porTipo.get(t).size())));
        Collections.reverse(l);
        return l;
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=CalendarioTest 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas/Calendario.java src/test/java/com/reparaciones/servidor/estadisticas/CalendarioTest.java
git commit -m "feat(estadisticas): periodos (dias, 7 dias, semanas, bloques, meses y 6 meses desde el 11/06/2026)"
```

---

### Task 6: `Foto` e `Indicadores` (cada ámbito en cada periodo)

**Files:**
- Create: `est/TecnicoEst.java`, `est/Ambito.java`, `est/Kpi.java`, `est/Foto.java`, `est/Indicadores.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/Fabrica.java` (ayuda para las pruebas), `src/test/java/com/reparaciones/servidor/estadisticas/IndicadoresTest.java`

**Interfaces:**
- Consumes: Tareas 2 a 5; `Periodos` (1.10.0).
- Produces:
  - `record TecnicoEst(int idTec, String nombre, Papel papel)`.
  - `record Ambito(String id, String nombre, Ambito.Tipo tipo, Set<Integer> tecnicos, String grupo)` con `enum Tipo { TECNICO, APOYO, GRUPO, TALLER }`. `tecnicos == null` = todos.
  - `record Kpi(int telefonos, int telefonosTotal, int telefonosSoloExtra, int telefonosExtra, int telefonosApoyo, double jornadas, double horasOrdinarias, double puntos, double puntosExtra, double horasExtra, int tecnicosConExtra, int diasTrabajados, int diasConTrabajo, int diasConExtra, Double telPorJornada, Double puntosPorTelefono, Double puntosPorJornada, Double puntosPorHora, Double puntosPorHoraExtra, Double pctPuntosExtra)` con `static Kpi VACIO`.
  - `record Foto(LocalDateTime calculadoA, Valores valores, Map<Integer, TecnicoEst> tecnicos, Map<LocalDate, String> festivos, Jornadas.Horarios horarios, Calendario calendario, NavigableMap<LocalDate, List<Evento>> porDia, Tareas.Resultado limpieza, List<FilaTrabajo> deNoCuenta, Map<String, Object> memo)`:
    - `static Foto construir(LocalDateTime ahora, List<FilaTrabajo>, List<TecnicoEst>, Map<LocalDate, String> festivos, Map<Integer, Periodos>, Valores)`;
    - `LocalDate hoy()`, `Papel papel(int)`, `String nombre(int)`;
    - `List<LocalDate> festivosLaborables(LocalDate desde, LocalDate hasta)` (de lunes a viernes), `int laborables(LocalDate desde, LocalDate hasta)`;
    - `<T> T memo(String clave, Supplier<T>)`.
  - `Indicadores`:
    - `record Seleccion(LocalDate desde, LocalDate hasta, Set<LocalDate> dias, LocalTime corte)` con `static de(Calendario.Periodo)` y `static lista(Collection<LocalDate>, LocalTime)`;
    - `static Map<String, String> GRUPOS` (cristal → «Línea de cristal», reparacion → «Reparación (batería, chasis y posventa)»);
    - `static Ambito tecnico(Foto, int)`, `static Ambito grupo(Foto, String)`, `static Ambito taller()`;
    - `static Kpi kpi(Foto, Ambito, Seleccion)`;
    - `static List<Evento> ritmo(Foto, Ambito, Seleccion)`: los eventos de horario normal que cuentan en el ritmo.

Reglas de `kpi` (programa externo, `indicadores.kpi`):
- **Reparación que cuenta como teléfono:** en un técnico o un apoyo, `repTec`; en un grupo o en el taller, `repTel`.
- **Teléfonos:** reparaciones con algún evento en horario normal.
- **Teléfonos en total:** con cualquier evento, también de horas extra.
- **Teléfonos del apoyo:** solo en el taller, los `repTel` de técnicos con papel APOYO.
- **Ritmo** (puntos, jornadas y teléfonos por jornada): eventos de horario normal. En el taller, sin el apoyo. El numerador de teléfonos por jornada son las `repTec` distintas, la suma de las de cada técnico.
- **Puntos en horas extra y horas extra:** todo, también el apoyo.
- **Puntos por hora extra:** solo con 1 h extra o más.
- **«Hoy»:** con `corte`, solo los cierres hasta esa hora, y las jornadas por la parte de su franja que ha pasado (`Jornadas.fraccionHasta`).

- [ ] **Step 1: Escribir la ayuda de las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/Fabrica.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Periodos;

import java.time.*;
import java.util.*;

/** Datos inventados para las pruebas de estadísticas (sin nombres reales). */
final class Fabrica {

    private Fabrica() {}

    static final Valores V = Valores.v7();
    private static long imeis = 0, reps = 0;

    static synchronized String imeiNuevo() { return String.format("35%013d", ++imeis); }

    static synchronized FilaTrabajo fila(char clase, int tec, String imei, LocalDateTime cuando, String tipo, String obs) {
        return new FilaTrabajo(clase + String.valueOf(++reps), tec, imei, cuando, tipo, obs);
    }

    static FilaTrabajo r(int tec, String imei, LocalDateTime cuando, String tipo) { return fila('R', tec, imei, cuando, tipo, null); }

    /** {@code porDia} baterías de teléfonos distintos cada día de lunes a viernes entre dos fechas, desde las 9:00 cada 20 min. */
    static List<FilaTrabajo> baterias(int tec, LocalDate desde, LocalDate hasta, int porDia) {
        List<FilaTrabajo> out = new ArrayList<>();
        for (LocalDate d = desde; !d.isAfter(hasta); d = d.plusDays(1)) {
            if (d.getDayOfWeek().getValue() > 5) continue;
            for (int k = 0; k < porDia; k++) out.add(r(tec, imeiNuevo(), d.atTime(9, 0).plusMinutes(20L * k), "bati13"));
        }
        return out;
    }

    static Foto foto(LocalDateTime ahora, List<TecnicoEst> tecnicos, List<FilaTrabajo> filas) {
        return Foto.construir(ahora, filas, tecnicos, Map.of(), Map.of(), V);
    }

    static Foto foto(LocalDateTime ahora, List<TecnicoEst> tecnicos, List<FilaTrabajo> filas,
                     Map<LocalDate, String> festivos, Map<Integer, Periodos> periodos) {
        return Foto.construir(ahora, filas, tecnicos, festivos, periodos, V);
    }
}
```

- [ ] **Step 2: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/IndicadoresTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.*;
import java.util.List;
import java.util.Set;

import static com.reparaciones.servidor.estadisticas.Fabrica.*;
import static org.junit.jupiter.api.Assertions.*;

/** Indicadores por ámbito y periodo (spec §5.6; programa externo indicadores.kpi). 2026-12-14 es lunes. */
class IndicadoresTest {

    static final LocalDate LUN = LocalDate.of(2026, 12, 14), MAR = LUN.plusDays(1), SAB = LocalDate.of(2026, 12, 12);
    static final LocalDateTime AHORA = MAR.atTime(20, 0);
    static final TecnicoEst A = new TecnicoEst(1, "Técnico A", Papel.REPARACION), B = new TecnicoEst(2, "Técnico B", Papel.REPARACION),
            P = new TecnicoEst(3, "Técnico P", Papel.POSVENTA), Y = new TecnicoEst(4, "Apoyo Y", Papel.APOYO),
            N = new TecnicoEst(5, "Fuera N", Papel.NO_CUENTA), C = new TecnicoEst(6, "Cristal C", Papel.CRISTAL);
    static final List<TecnicoEst> TODOS = List.of(A, B, P, Y, N, C);

    static Indicadores.Seleccion dias(LocalDate desde, LocalDate hasta) { return new Indicadores.Seleccion(desde, hasta, null, null); }

    @Test void unTecnicoCuentaSusReparacionesYSusPuntos() {
        String t1 = imeiNuevo(), t2 = imeiNuevo();
        var f = foto(AHORA, TODOS, List.of(r(1, t1, LUN.atTime(10, 0), "bati13"),
                fila('R', 1, t1, MAR.atTime(10, 0), "otroi13", "lavado"), r(1, t2, LUN.atTime(11, 0), "chai13")));
        Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, 1), dias(LUN, MAR));
        assertEquals(2, k.telefonos());                         // t1 en dos días seguidos es una reparación
        assertEquals(1.0 + 0.75 + 3.0, k.puntos(), 1e-9);
        assertEquals(2.25, k.jornadas(), 1e-9);                  // lunes y martes, 9 h cada uno
        assertEquals(k.puntos() / k.jornadas(), k.puntosPorJornada(), 1e-9);
        assertEquals(2 / 2.25, k.telPorJornada(), 1e-9);
        assertEquals(2, k.diasTrabajados());
    }

    @Test void enElGrupoUnTelefonoQueTocanDosEsUnoPeroCadaUnoSumaSuReparacion() {
        String t = imeiNuevo();
        var f = foto(AHORA, TODOS, List.of(r(1, t, LUN.atTime(10, 0), "bati13"), r(2, t, LUN.atTime(11, 0), "lcdi13")));
        Kpi g = Indicadores.kpi(f, Indicadores.grupo(f, "reparacion"), dias(LUN, LUN));
        assertEquals(1, g.telefonos());
        assertEquals(2.25, g.jornadas(), 1e-9);
        assertEquals(2 / 2.25, g.telPorJornada(), 1e-9);
    }

    @Test void elApoyoCuentaEnLosTelefonosDelTallerPeroNoEnSusJornadasNiEnSusPuntos() {
        var f = foto(AHORA, TODOS, List.of(r(1, imeiNuevo(), LUN.atTime(10, 0), "bati13"), r(4, imeiNuevo(), LUN.atTime(10, 0), "bati13")));
        Kpi t = Indicadores.kpi(f, Indicadores.taller(), dias(LUN, LUN));
        assertEquals(2, t.telefonos());
        assertEquals(1, t.telefonosApoyo());
        assertEquals(1.125, t.jornadas(), 1e-9);
        assertEquals(1.0, t.puntos(), 1e-9);
        Ambito y = Indicadores.tecnico(f, 4);
        assertEquals(Ambito.Tipo.APOYO, y.tipo());
        assertEquals(1, Indicadores.kpi(f, y, dias(LUN, LUN)).telefonos());
    }

    @Test void laPosventaNoEntraEnElRitmoDelGrupoPeroSiEnElTaller() {
        var f = foto(AHORA, TODOS, List.of(r(1, imeiNuevo(), LUN.atTime(10, 0), "bati13"), r(3, imeiNuevo(), LUN.atTime(10, 0), "bati13")));
        Kpi g = Indicadores.kpi(f, Indicadores.grupo(f, "reparacion"), dias(LUN, LUN));
        assertEquals(1, g.telefonos());
        assertEquals(1.125, g.jornadas(), 1e-9);
        Kpi t = Indicadores.kpi(f, Indicadores.taller(), dias(LUN, LUN));
        assertEquals(2, t.telefonos());
        assertEquals(2.25, t.jornadas(), 1e-9);
    }

    @Test void noCuentaNoEntraEnNada() {
        var f = foto(AHORA, TODOS, List.of(r(5, imeiNuevo(), LUN.atTime(10, 0), "bati13")));
        assertEquals(0, Indicadores.kpi(f, Indicadores.taller(), dias(LUN, LUN)).telefonosTotal());
        assertEquals(1, f.deNoCuenta().size());
    }

    @Test void loDeHorasExtraVaAparte() {
        var f = foto(AHORA, TODOS, List.of(r(1, imeiNuevo(), LUN.atTime(10, 0), "bati13"), r(1, imeiNuevo(), SAB.atTime(10, 0), "bati13")));
        Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, 1), dias(SAB, LUN));
        assertEquals(1, k.telefonos());
        assertEquals(2, k.telefonosTotal());
        assertEquals(1, k.telefonosSoloExtra());
        assertEquals(1.5, k.horasExtra(), 1e-9);                // sábado desde las 8:30 hasta las 10:00
        assertEquals(1.0, k.puntosExtra(), 1e-9);
        assertEquals(1 / 1.5, k.puntosPorHoraExtra(), 1e-9);
        assertEquals(1.125, k.jornadas(), 1e-9);
        assertEquals(1, k.diasConExtra());
        assertEquals(2, k.diasConTrabajo());
    }

    @Test void hoyHastaUnaHoraCuentaSoloLoCerradoYLaParteDeJornadaQueHaPasado() {
        var f = foto(AHORA, TODOS, List.of(r(1, imeiNuevo(), MAR.atTime(10, 0), "bati13"), r(1, imeiNuevo(), MAR.atTime(16, 0), "bati13")));
        Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, 1), new Indicadores.Seleccion(MAR, MAR, null, LocalTime.of(12, 0)));
        assertEquals(1, k.telefonos());
        assertEquals(9 * (210.0 / 570) / 8, k.jornadas(), 1e-9);
    }

    @Test void unaListaDeDiasSueltos() {
        var f = foto(AHORA, TODOS, List.of(r(1, imeiNuevo(), LUN.atTime(10, 0), "bati13"),
                r(1, imeiNuevo(), LUN.minusDays(7).atTime(10, 0), "bati13"), r(1, imeiNuevo(), LUN.minusDays(3).atTime(10, 0), "bati13")));
        Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, 1), Indicadores.Seleccion.lista(Set.of(LUN, LUN.minusDays(7)), null));
        assertEquals(2, k.telefonos());
        assertEquals(2, k.diasTrabajados());
        assertEquals(Kpi.VACIO, Indicadores.kpi(f, Indicadores.tecnico(f, 1), Indicadores.Seleccion.lista(Set.of(), null)));
    }

    @Test void festivosYLaborables() {
        var f = foto(AHORA, TODOS, List.of(), java.util.Map.of(LocalDate.of(2026, 12, 8), "Inmaculada"), java.util.Map.of());
        assertEquals(List.of(LocalDate.of(2026, 12, 8)), f.festivosLaborables(LocalDate.of(2026, 12, 7), LocalDate.of(2026, 12, 13)));
        assertEquals(4, f.laborables(LocalDate.of(2026, 12, 7), LocalDate.of(2026, 12, 13)));
    }
}
```

- [ ] **Step 3: Comprobar que falla**

Run: `mvn -q test -Dtest=IndicadoresTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 4: Escribir los tipos y `Foto`**

`est/TecnicoEst.java`:

```java
package com.reparaciones.servidor.estadisticas;

/** Un técnico para las estadísticas: su nombre y su papel (Tecnico.PAPEL_ESTADISTICA). */
public record TecnicoEst(int idTec, String nombre, Papel papel) {}
```

`est/Ambito.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.Set;

/** De quién son unos indicadores: un técnico, un apoyo, un grupo (sin la posventa) o el taller ({@code tecnicos} null). */
public record Ambito(String id, String nombre, Tipo tipo, Set<Integer> tecnicos, String grupo) {
    public enum Tipo { TECNICO, APOYO, GRUPO, TALLER }
}
```

`est/Kpi.java`:

```java
package com.reparaciones.servidor.estadisticas;

/** Indicadores de un ámbito en un periodo (spec §5.6). Sin redondear: la web da el formato. */
public record Kpi(int telefonos, int telefonosTotal, int telefonosSoloExtra, int telefonosExtra, int telefonosApoyo,
                  double jornadas, double horasOrdinarias, double puntos, double puntosExtra, double horasExtra,
                  int tecnicosConExtra, int diasTrabajados, int diasConTrabajo, int diasConExtra,
                  Double telPorJornada, Double puntosPorTelefono, Double puntosPorJornada, Double puntosPorHora,
                  Double puntosPorHoraExtra, Double pctPuntosExtra) {

    public static final Kpi VACIO = new Kpi(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, null, null, null, null, null, null);
}
```

`est/Foto.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Periodos;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Supplier;

/**
 * Todo lo calculado para las estadísticas en un momento (spec §6.1): los eventos ya con reparación, puntos y hora
 * extra, por día. Lo que no depende del periodo (ritmo del día, calibración, controles, objetivos) se guarda en
 * {@code memo} la primera vez que se pide.
 */
public record Foto(LocalDateTime calculadoA, Valores valores, Map<Integer, TecnicoEst> tecnicos, Map<LocalDate, String> festivos,
                   Jornadas.Horarios horarios, Calendario calendario, NavigableMap<LocalDate, List<Evento>> porDia,
                   Tareas.Resultado limpieza, List<FilaTrabajo> deNoCuenta, Map<String, Object> memo) {

    public static Foto construir(LocalDateTime ahora, List<FilaTrabajo> filas, List<TecnicoEst> tecnicos,
                                 Map<LocalDate, String> festivos, Map<Integer, Periodos> periodos, Valores v) {
        Map<Integer, TecnicoEst> tec = new LinkedHashMap<>();
        for (TecnicoEst t : tecnicos) tec.put(t.idTec(), t);
        List<FilaTrabajo> validas = new ArrayList<>(), noCuenta = new ArrayList<>();
        for (FilaTrabajo f : filas) {
            TecnicoEst t = tec.get(f.idTec());
            if (t == null || t.papel() == Papel.NO_CUENTA) noCuenta.add(f);
            else validas.add(f);
        }
        Tareas.Resultado r = Tareas.eventos(validas);
        Jornadas.Horarios h = Jornadas.desde(periodos);
        List<Evento> ev = Jornadas.marcar(Puntos.calcular(Reparaciones.asignar(r.eventos(), v.unionDias()), v), h, festivos.keySet());
        TreeMap<LocalDate, List<Evento>> porDia = new TreeMap<>();
        for (Evento e : ev) porDia.computeIfAbsent(e.dia(), k -> new ArrayList<>()).add(e);
        porDia.replaceAll((k, l) -> List.copyOf(l));
        Calendario cal = new Calendario(ahora.toLocalDate(), porDia.keySet());
        return new Foto(ahora, v, Collections.unmodifiableMap(tec), Map.copyOf(festivos), h, cal,
                Collections.unmodifiableNavigableMap(porDia), r, List.copyOf(noCuenta), new ConcurrentHashMap<>());
    }

    public LocalDate hoy() { return calculadoA.toLocalDate(); }

    public Papel papel(int idTec) {
        TecnicoEst t = tecnicos.get(idTec);
        return t == null ? Papel.NO_CUENTA : t.papel();
    }

    public String nombre(int idTec) {
        TecnicoEst t = tecnicos.get(idTec);
        return t == null ? "técnico " + idTec : t.nombre();
    }

    /** Festivos de lunes a viernes entre dos fechas. */
    public List<LocalDate> festivosLaborables(LocalDate desde, LocalDate hasta) {
        return festivos.keySet().stream().filter(d -> !d.isBefore(desde) && !d.isAfter(hasta)
                && d.getDayOfWeek().getValue() <= 5).sorted().toList();
    }

    /** Días de lunes a viernes que no son festivo. */
    public int laborables(LocalDate desde, LocalDate hasta) {
        int n = 0;
        for (LocalDate d = desde; !d.isAfter(hasta); d = d.plusDays(1))
            if (d.getDayOfWeek() != DayOfWeek.SATURDAY && d.getDayOfWeek() != DayOfWeek.SUNDAY && !festivos.containsKey(d)) n++;
        return n;
    }

    @SuppressWarnings("unchecked")
    public <T> T memo(String clave, Supplier<T> calculo) {
        return (T) memo.computeIfAbsent(clave, k -> calculo.get());
    }
}
```

> `memo.computeIfAbsent` con un cálculo que pide otro `memo` daría `IllegalStateException` (recursión en `ConcurrentHashMap`). Ningún cálculo memorizado de este plan llama a otro memorizado; si hiciera falta, calcular fuera y guardar con `put`.

- [ ] **Step 5: Escribir `Indicadores`**

`est/Indicadores.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Horario;

import java.time.LocalDate;
import java.time.LocalTime;
import java.util.*;
import java.util.stream.Collectors;

/** Indicadores de un ámbito en un periodo (spec §5.6; programa externo indicadores.kpi). */
public final class Indicadores {

    private Indicadores() {}

    public static final Map<String, String> GRUPOS = Map.of(
            "cristal", "Línea de cristal",
            "reparacion", "Reparación (batería, chasis y posventa)");
    /** Orden en que salen los grupos. */
    public static final List<String> ORDEN_GRUPOS = List.of("cristal", "reparacion");

    public record Seleccion(LocalDate desde, LocalDate hasta, Set<LocalDate> dias, LocalTime corte) {
        public static Seleccion de(Calendario.Periodo p) { return new Seleccion(p.desde(), p.hasta(), null, null); }

        public static Seleccion lista(Collection<LocalDate> dias, LocalTime corte) {
            if (dias.isEmpty()) return new Seleccion(Calendario.INICIO, Calendario.INICIO, Set.of(), corte);
            return new Seleccion(Collections.min(dias), Collections.max(dias), Set.copyOf(dias), corte);
        }
    }

    public static Ambito tecnico(Foto f, int idTec) {
        TecnicoEst t = f.tecnicos().get(idTec);
        Papel p = t == null ? Papel.NO_CUENTA : t.papel();
        return new Ambito("tec:" + idTec, f.nombre(idTec), p == Papel.APOYO ? Ambito.Tipo.APOYO : Ambito.Tipo.TECNICO,
                Set.of(idTec), p.grupo());
    }

    /** Un grupo para el ritmo: sin la posventa (programa externo: técnicos del grupo menos excluir_de_ritmo). */
    public static Ambito grupo(Foto f, String grupo) {
        Set<Integer> ids = f.tecnicos().values().stream()
                .filter(t -> grupo.equals(t.papel().grupo()) && t.papel().cuentaEnRitmo())
                .map(TecnicoEst::idTec).collect(Collectors.toUnmodifiableSet());
        return new Ambito("grupo:" + grupo, GRUPOS.get(grupo), Ambito.Tipo.GRUPO, ids, grupo);
    }

    public static Ambito taller() { return new Ambito("TALLER", "Todo el taller", Ambito.Tipo.TALLER, null, null); }

    /** Los eventos del ámbito y la selección, en orden. */
    private static List<Evento> seleccionados(Foto f, Ambito a, Seleccion s) {
        List<Evento> out = new ArrayList<>();
        if (s.desde().isAfter(s.hasta())) return out;
        for (var en : f.porDia().subMap(s.desde(), true, s.hasta(), true).entrySet()) {
            if (s.dias() != null && !s.dias().contains(en.getKey())) continue;
            for (Evento e : en.getValue()) {
                if (a.tecnicos() != null && !a.tecnicos().contains(e.idTec())) continue;
                if (s.corte() != null && e.cierre().toLocalTime().isAfter(s.corte())) continue;
                out.add(e);
            }
        }
        return out;
    }

    /** Los eventos de horario normal que cuentan en el ritmo (en el taller, sin el apoyo). */
    public static List<Evento> ritmo(Foto f, Ambito a, Seleccion s) {
        boolean taller = a.tipo() == Ambito.Tipo.TALLER;
        return seleccionados(f, a, s).stream()
                .filter(e -> !e.extra() && !(taller && f.papel(e.idTec()) == Papel.APOYO)).toList();
    }

    public static Kpi kpi(Foto f, Ambito a, Seleccion s) {
        List<Evento> sel = seleccionados(f, a, s);
        if (sel.isEmpty()) return Kpi.VACIO;
        boolean taller = a.tipo() == Ambito.Tipo.TALLER;
        boolean porTecnico = a.tipo() == Ambito.Tipo.TECNICO || a.tipo() == Ambito.Tipo.APOYO;
        Set<String> tel = new HashSet<>(), total = new HashSet<>(), telX = new HashSet<>(), apoyo = new HashSet<>(), reps = new HashSet<>();
        Set<LocalDate> diasTrabajo = new HashSet<>(), diasExtra = new HashSet<>();
        double pts = 0, ptsX = 0;
        List<Evento> ritmo = new ArrayList<>();
        for (Evento e : sel) {
            boolean esApoyo = f.papel(e.idTec()) == Papel.APOYO;
            String rep = porTecnico ? e.repTec() : e.repTel();
            total.add(rep);
            diasTrabajo.add(e.dia());
            if (taller && esApoyo) apoyo.add(e.repTel());
            if (e.extra()) {
                telX.add(rep);
                diasExtra.add(e.dia());
                ptsX += e.puntos();
                continue;
            }
            tel.add(rep);
            if (taller && esApoyo) continue;
            ritmo.add(e);
            reps.add(e.repTec());
            pts += e.puntos();
        }
        double horasO = 0;
        Set<LocalDate> diasJ = new HashSet<>();
        for (Jornadas.DiaJornada d : Jornadas.jornadas(ritmo, f.horarios())) {
            double h = d.horas();
            if (s.corte() != null) {
                Horario.Franja fr = f.horarios().de(d.idTec(), d.dia()).franjaDe(d.dia().getDayOfWeek());
                h *= fr == null ? 0 : Jornadas.fraccionHasta(fr, s.corte());
            }
            horasO += h;
            diasJ.add(d.dia());
        }
        List<Jornadas.HorasExtra> hx = Jornadas.horasExtra(sel, f.horarios(), f.festivos().keySet());
        double horasX = hx.stream().mapToDouble(Jornadas.HorasExtra::horas).sum();
        int tecX = (int) hx.stream().map(Jornadas.HorasExtra::idTec).distinct().count();
        double jor = horasO / Jornadas.HORAS_JORNADA;
        int imd = reps.size();
        return new Kpi(tel.size(), total.size(), total.size() - tel.size(), telX.size(), apoyo.size(),
                jor, horasO, pts, ptsX, horasX, tecX, diasJ.size(), diasTrabajo.size(), diasExtra.size(),
                jor > 0 ? imd / jor : null,
                imd > 0 ? pts / imd : null,
                jor > 0 ? pts / jor : null,
                horasO > 0 ? pts / horasO : null,
                horasX >= 1 ? ptsX / horasX : null,
                pts + ptsX > 0 ? ptsX / (pts + ptsX) * 100 : null);
    }
}
```

- [ ] **Step 6: Comprobar que pasa**

Run: `mvn -q test -Dtest='IndicadoresTest,CalendarioTest,JornadasTest,PuntosTest,TareasTest' 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 7: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor/estadisticas
git commit -m "feat(estadisticas): foto en memoria e indicadores por tecnico, grupo y taller (apoyo y posventa como el programa externo)"
```

---

### Task 7: `Referencias` (objetivos, color, destacable, tendencia) y `Composicion`

**Files:**
- Create: `est/Referencias.java`, `est/Composicion.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/ReferenciasTest.java`

**Interfaces:**
- Consumes: `Foto`, `Indicadores`, `Kpi`, `Ambito`, `Calendario` (Tarea 6).
- Produces:
  - `Referencias`:
    - `record Objetivo(double nivel, double resto, double objetivo, boolean mantener)` y `record Frase(String tono, String nombre, String texto)` (`tono` = «mal» o «bien»; `nombre` puede ser null);
    - `static Optional<Objetivo> objetivo(Foto, int idTec)`, memorizado en la foto;
    - `static String color(Foto, int idTec, Kpi, Calendario.Tipo)` («bueno», «malo» o null);
    - `static List<Double> tendencia(Foto, Ambito)`: puntos por jornada de las 8 últimas semanas, null sin jornadas;
    - `static List<Frase> destacable(Foto, Calendario.Periodo)`.
  - `Composicion`: `record Barra(String ambitoId, String nombre, boolean media, double total, Map<String, Double> porCategoria)` y `static Barra de(Foto, Ambito, Indicadores.Seleccion, boolean media)`. Las claves de `porCategoria` son `Tarea.CATEGORIAS`, en ese orden.

Reglas:
- **Objetivo** (programa externo, `indicadores.objetivos`, regla «mitad»):
  - solo REPARACION y CRISTAL con 20 jornadas o más en 6 meses;
  - el **resto** son los demás de su grupo con el mismo papel, como si fueran uno;
  - si su nivel está por debajo del resto, el objetivo es la mitad del camino; si no, «mantener».
- **Color** (spec §4.3):
  - nunca en un día;
  - sin objetivo o por debajo del volumen mínimo, nada;
  - «bueno» si llega al objetivo; «malo» si está al 85 % de su nivel de 6 meses o menos.
- **Destacable:**
  - REPARACION y CRISTAL con 3 jornadas o más en el periodo;
  - ±15 % frente a sus 6 meses;
  - primero lo malo (de más a menos), luego lo bueno; como mucho 7;
  - sin nada que decir, la frase «Nadie se aleja…».

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/ReferenciasTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import static com.reparaciones.servidor.estadisticas.Fabrica.*;
import static org.junit.jupiter.api.Assertions.*;

/** Objetivos, color, destacable y de dónde salen los puntos (spec §4.3, §4.4, §5.9). */
class ReferenciasTest {

    static final LocalDateTime AHORA = LocalDateTime.of(2026, 12, 15, 20, 0);
    static final LocalDate DESDE = LocalDate.of(2026, 6, 22), HASTA = LocalDate.of(2026, 12, 15);
    static final TecnicoEst A = new TecnicoEst(1, "Técnico A", Papel.REPARACION), B = new TecnicoEst(2, "Técnico B", Papel.REPARACION),
            P = new TecnicoEst(3, "Técnico P", Papel.POSVENTA);

    /** A hace 8 baterías al día y B 16, los mismos días: A está a la mitad que B. */
    static Foto dosRitmos() {
        List<FilaTrabajo> f = new ArrayList<>(baterias(1, DESDE, HASTA, 8));
        f.addAll(baterias(2, DESDE, HASTA, 16));
        f.addAll(baterias(3, DESDE, HASTA, 2));
        return foto(AHORA, List.of(A, B, P), f);
    }

    @Test void elObjetivoEsLaMitadDelCaminoHastaElRestoDeSuGrupo() {
        Foto f = dosRitmos();
        var a = Referencias.objetivo(f, 1).orElseThrow();
        assertEquals(a.resto(), 2 * a.nivel(), 1e-9);
        assertEquals(1.5 * a.nivel(), a.objetivo(), 1e-9);
        assertFalse(a.mantener());
        var b = Referencias.objetivo(f, 2).orElseThrow();
        assertTrue(b.mantener());
        assertEquals(b.nivel(), b.objetivo(), 1e-9);
        assertTrue(Referencias.objetivo(f, 3).isEmpty());          // la posventa no tiene objetivo de ritmo
    }

    @Test void sinVeinteJornadasNoHayObjetivo() {
        var f = foto(AHORA, List.of(A, B), new ArrayList<>(baterias(1, LocalDate.of(2026, 12, 1), HASTA, 8)) {{
            addAll(baterias(2, LocalDate.of(2026, 12, 1), HASTA, 8)); }});
        assertTrue(Referencias.objetivo(f, 1).isEmpty());
    }

    @Test void colorFrenteAlObjetivo() {
        Foto f = dosRitmos();
        var semana = f.calendario().de(Calendario.Tipo.SEMANA).get(1);
        Kpi kB = Indicadores.kpi(f, Indicadores.tecnico(f, 2), Indicadores.Seleccion.de(semana));
        assertEquals("bueno", Referencias.color(f, 2, kB, Calendario.Tipo.SEMANA));
        Kpi kA = Indicadores.kpi(f, Indicadores.tecnico(f, 1), Indicadores.Seleccion.de(semana));
        assertNull(Referencias.color(f, 1, kA, Calendario.Tipo.SEMANA));   // en su nivel: ni verde ni rojo
        assertNull(Referencias.color(f, 2, kB, Calendario.Tipo.DIA));       // un día, sin colores
    }

    @Test void destacableConUnaSemanaMala() {
        List<FilaTrabajo> filas = new ArrayList<>(baterias(1, DESDE, LocalDate.of(2026, 12, 6), 10));
        filas.addAll(baterias(1, LocalDate.of(2026, 12, 7), LocalDate.of(2026, 12, 13), 5));   // la semana del 7, a la mitad
        filas.addAll(baterias(2, DESDE, HASTA, 10));
        Foto f = foto(AHORA, List.of(A, B), filas);
        var sem = f.calendario().buscar("semana:2026-12-07").orElseThrow();
        var frases = Referencias.destacable(f, sem);
        assertEquals("mal", frases.get(0).tono());
        assertEquals("Técnico A", frases.get(0).nombre());
        assertTrue(frases.get(0).texto().contains("por debajo de sus 6 meses"), frases.get(0).texto());
        var semB = Referencias.destacable(f, f.calendario().buscar("semana:2026-11-30").orElseThrow());
        assertEquals(1, semB.size());
        assertNull(semB.get(0).nombre());
    }

    @Test void tendenciaDeOchoSemanas() {
        var t = Referencias.tendencia(dosRitmos(), Indicadores.tecnico(dosRitmos(), 1));
        assertEquals(8, t.size());
        assertNotNull(t.get(7));
    }

    @Test void deDondeSalenLosPuntosSumaLosPuntosPorJornada() {
        String t = imeiNuevo();
        var lunes = LocalDate.of(2026, 12, 14).atTime(10, 0);
        Foto f = foto(AHORA, List.of(A, B), List.of(r(1, t, lunes, "chai13"), r(1, t, lunes, "bati13"),
                r(1, imeiNuevo(), lunes, "tapai15"), fila('R', 1, imeiNuevo(), lunes, "otroi13", "lavado")));
        var sel = new Indicadores.Seleccion(lunes.toLocalDate(), lunes.toLocalDate(), null, null);
        var barra = Composicion.de(f, Indicadores.tecnico(f, 1), sel, false);
        Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, 1), sel);
        assertEquals(k.puntosPorJornada(), barra.total(), 1e-9);
        assertEquals(3.0 / 1.125, barra.porCategoria().get("Chasis"), 1e-9);
        assertEquals(0.25 / 1.125, barra.porCategoria().get("Batería"), 1e-9);
        assertEquals((1.0 + 0.75) / 1.125, barra.porCategoria().get("Tareas con comentario"), 1e-9);   // tapa y lavado
        assertEquals(Tarea.CATEGORIAS, List.copyOf(barra.porCategoria().keySet()));
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=ReferenciasTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `Referencias` y `Composicion`**

`est/Referencias.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.*;
import java.util.stream.Collectors;

/** Objetivo de cada técnico, color, «Lo más destacable» y tendencia (spec §4.3 y §5.9; programa externo
 *  indicadores.objetivos y la plantilla: colorObj, destacable, tendencia). */
public final class Referencias {

    private Referencias() {}

    static final Locale ES = Locale.forLanguageTag("es-ES");
    public static final double ROJO = 0.85, DESTACA = 0.15;
    public static final double MIN_JORNADAS_DESTACABLE = 3;

    public record Objetivo(double nivel, double resto, double objetivo, boolean mantener) {}

    public record Frase(String tono, String nombre, String texto) {}

    public static Optional<Objetivo> objetivo(Foto f, int idTec) {
        return f.memo("objetivo:" + idTec, () -> calcularObjetivo(f, idTec));
    }

    private static Optional<Objetivo> calcularObjetivo(Foto f, int idTec) {
        TecnicoEst t = f.tecnicos().get(idTec);
        if (t == null || !t.papel().cuentaEnRitmo()) return Optional.empty();
        var seis = Indicadores.Seleccion.de(f.calendario().seisMeses());
        Kpi yo = Indicadores.kpi(f, Indicadores.tecnico(f, idTec), seis);
        if (yo.puntosPorJornada() == null || yo.jornadas() < Calendario.minJornadas(Calendario.Tipo.ULT6M)) return Optional.empty();
        Set<Integer> resto = f.tecnicos().values().stream()
                .filter(x -> x.idTec() != idTec && x.papel() == t.papel())
                .map(TecnicoEst::idTec).collect(Collectors.toSet());
        if (resto.isEmpty()) return Optional.empty();
        Kpi r = Indicadores.kpi(f, new Ambito("resto", "", Ambito.Tipo.GRUPO, resto, t.papel().grupo()), seis);
        if (r.puntosPorJornada() == null) return Optional.empty();
        double nivel = yo.puntosPorJornada(), media = r.puntosPorJornada();
        boolean peor = nivel < media;
        return Optional.of(new Objetivo(nivel, media, peor ? (nivel + media) / 2 : nivel, !peor));
    }

    public static String color(Foto f, int idTec, Kpi k, Calendario.Tipo tipo) {
        if (tipo == Calendario.Tipo.DIA || k.puntosPorJornada() == null || k.jornadas() < Calendario.minJornadas(tipo)) return null;
        Optional<Objetivo> o = objetivo(f, idTec);
        if (o.isEmpty()) return null;
        if (k.puntosPorJornada() >= o.get().objetivo()) return "bueno";
        if (k.puntosPorJornada() <= ROJO * o.get().nivel()) return "malo";
        return null;
    }

    public static List<Double> tendencia(Foto f, Ambito a) {
        List<Double> out = new ArrayList<>();
        for (Calendario.Periodo p : f.calendario().ultimas(Calendario.Tipo.SEMANA, 8)) {
            Kpi k = Indicadores.kpi(f, a, Indicadores.Seleccion.de(p));
            out.add(k.jornadas() > 0 ? k.puntosPorJornada() : null);
        }
        return out;
    }

    public static List<Frase> destacable(Foto f, Calendario.Periodo p) {
        if (p.tipo() == Calendario.Tipo.ULT6M) return List.of();
        record Caso(TecnicoEst t, double r, double ppj, double ppj6) {}
        List<Caso> malos = new ArrayList<>(), buenos = new ArrayList<>();
        var seis = Indicadores.Seleccion.de(f.calendario().seisMeses());
        for (TecnicoEst t : f.tecnicos().values()) {
            if (!t.papel().cuentaEnRitmo()) continue;
            Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), Indicadores.Seleccion.de(p));
            Kpi k6 = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), seis);
            if (k.jornadas() < MIN_JORNADAS_DESTACABLE || k.puntosPorJornada() == null || k6.puntosPorJornada() == null) continue;
            double r = k.puntosPorJornada() / k6.puntosPorJornada() - 1;
            if (r <= -DESTACA) malos.add(new Caso(t, r, k.puntosPorJornada(), k6.puntosPorJornada()));
            else if (r >= DESTACA) buenos.add(new Caso(t, r, k.puntosPorJornada(), k6.puntosPorJornada()));
        }
        malos.sort(Comparator.comparingDouble(Caso::r));
        buenos.sort(Comparator.comparingDouble(Caso::r).reversed());
        List<Frase> out = new ArrayList<>();
        for (Caso c : malos) out.add(new Frase("mal", c.t().nombre(), String.format(ES,
                "%.1f puntos por jornada, un %d %% por debajo de sus 6 meses (%.1f).", c.ppj(), Math.round(-c.r() * 100), c.ppj6())));
        for (Caso c : buenos) out.add(new Frase("bien", c.t().nombre(), String.format(ES,
                "%.1f puntos por jornada, un %d %% por encima de sus 6 meses (%.1f).", c.ppj(), Math.round(c.r() * 100), c.ppj6())));
        if (out.isEmpty()) return List.of(new Frase("bien", null,
                "Nadie se aleja un 15 % o más de su ritmo de los últimos 6 meses en este periodo."));
        return out.subList(0, Math.min(7, out.size()));
    }
}
```

`est/Composicion.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.LinkedHashMap;
import java.util.Map;

/** «De dónde salen los puntos»: puntos por jornada por tipo de trabajo; la suma es los puntos por jornada (spec §4.4;
 *  programa externo indicadores.composicion_puntos). */
public final class Composicion {

    private Composicion() {}

    public record Barra(String ambitoId, String nombre, boolean media, double total, Map<String, Double> porCategoria) {}

    public static Barra de(Foto f, Ambito a, Indicadores.Seleccion s, boolean media) {
        Kpi k = Indicadores.kpi(f, a, s);
        Map<String, Double> m = new LinkedHashMap<>();
        for (String c : Tarea.CATEGORIAS) m.put(c, 0.0);
        if (k.jornadas() <= 0) return new Barra(a.id(), a.nombre(), media, 0, m);
        for (Evento e : Indicadores.ritmo(f, a, s)) m.merge(e.tarea().categoria(), e.puntos() / k.jornadas(), Double::sum);
        double total = m.values().stream().mapToDouble(Double::doubleValue).sum();
        return new Barra(a.id(), a.nombre(), media, total, m);
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=ReferenciasTest 2>&1 | tail -15`
Expected: verde. Si `colorFrenteAlObjetivo` da color a A, comprobar que su semana no sale ≤ 85 % de su nivel. Con la Fabrica, los días de una semana completa rinden igual que la media de 6 meses, salvo la mezcla de lunes y viernes: elegir `get(1)` (la semana anterior a la en curso, completa).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor/estadisticas
git commit -m "feat(estadisticas): objetivo de la mitad del camino, color, lo mas destacable, tendencia y de donde salen los puntos"
```

---

### Task 8: `RitmoDelDia`, `Calibracion` y `Anotacion`

**Files:**
- Create: `est/RitmoDelDia.java`, `est/Calibracion.java`, `est/Anotacion.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/RitmoCalibracionAnotacionTest.java`

**Interfaces:**
- Consumes: `Foto`, `Evento`, `Tarea`, `Indicadores` (Tarea 6); `Horario` (1.10.0).
- Produces:
  - `RitmoDelDia`:
    - records `Franja(String hora, double puntosPorHora, double horasPresencia)`, `Fila(Integer idTec, String nombre, boolean fiable, String motivo, Double manana, Double mediodia, Double tarde, Double tardeFrenteManana, int dias)`, `Mes(String mes, Double manana, Double tarde, Double tardeFrenteManana, int dias)`, `UltimaHora(Integer idTec, String nombre, String ultimaMediana, Double pctSinCierreDesde1700, Double pctSinCierreDesde1730, Double puntosHora1718, Double puntosHora173018, Double frenteManana, int dias)` y `Resultado(List<Franja> curva, Fila taller, List<Fila> tecnicos, List<Mes> meses, UltimaHora ultimaTaller, List<UltimaHora> ultimaTecnicos)`;
    - `static Resultado calcular(Foto)`, memorizado.
  - `Calibracion`: `record Fila(String tarea, double puntos, Double estandarMin, Double medidoMin, Double desviacionPct, String base, boolean porUnidades)` y `static List<Fila> calcular(Foto)`, memorizado.
  - `Anotacion`: `record Fila(String ambitoId, String nombre, boolean media, int telefonos, Double lineasPorTelefono, Double pctTareaComentada, Double pctLavado, Double lavadoFrenteEsperado, Double abrirCerrarPor100, Double pctOtroSinComentario)` y `static List<Fila> calcular(Foto)`, memorizado.

Reglas (programa externo, `indicadores.ritmo_del_dia`, `calibracion_puntos` y `anotacion`):
- **Ritmo:**
  - las últimas 8 semanas, de lunes a jueves, en horario normal; técnicos REPARACION, CRISTAL y POSVENTA;
  - los puntos de cada teléfono (o de lo cerrado en el mismo minuto) se reparten desde el cierre anterior, y el primero del día desde su entrada;
  - la presencia es la franja de su horario menos 30 min de comida si la franja pasa de 6 h. La comida es el hueco más largo entre cierres de 12:30 a 16:30, o 14:00-14:30 si no hay hueco;
  - solo jornadas completas: primer cierre antes de las 10:00 y alguno en su última hora y cuarto;
  - franjas: mañana 8:30-14:00, mediodía 14:00-15:00 y tarde desde las 15:00. Quien sale antes de las 15:00 no tiene tarde;
  - no es fiable con menos de 8 jornadas completas o con más del 60 % de sus teléfonos en el mismo minuto que el anterior. El taller suma solo a los fiables;
  - última hora: lunes y martes con horario del taller (no propio), con cierre antes de las 10:00 y alguno después de las 15:00, y con 4 días como mínimo;
  - mes a mes, el taller, desde el primer día, con 10 días o más.
- **Calibración:**
  - las últimas 13 semanas, solo trabajos R en horario normal;
  - minutos entre un teléfono y el siguiente del mismo técnico (con el primer cierre de cada teléfono), por combinación de tareas;
  - fuera: quien cierra en tanda (más del 40 % a 2 min o menos del anterior), los huecos de más de 90 min y las medianas por técnico con menos de 8 casos o de menos de 8 min;
  - se calcula la mediana de las medianas, con 2 técnicos como mínimo;
  - cristal: cristales por día de 8 h de la línea de cristal, frente a 12.
- **Anotación:**
  - 6 meses, solo trabajos R, técnicos REPARACION y POSVENTA y la media del grupo de reparación (sin la posventa);
  - el lavado esperado es la tasa de lavado de cada modelo en el taller (teléfonos-día con batería o chasis), con 5 lavados esperados como mínimo.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/RitmoCalibracionAnotacionTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Periodos;
import org.junit.jupiter.api.Test;

import java.time.*;
import java.util.*;

import static com.reparaciones.servidor.estadisticas.Fabrica.*;
import static org.junit.jupiter.api.Assertions.*;

/** Ritmo a lo largo del día, calibración y cómo anota (spec §4.4, §4.5, §5.7, §5.8). */
class RitmoCalibracionAnotacionTest {

    static final LocalDateTime AHORA = LocalDateTime.of(2026, 12, 15, 20, 0);
    static final LocalDate DESDE = LocalDate.of(2026, 9, 7);
    static final TecnicoEst A = new TecnicoEst(1, "Técnico A", Papel.REPARACION), B = new TecnicoEst(2, "Técnico B", Papel.REPARACION),
            R = new TecnicoEst(3, "Técnico R", Papel.REPARACION), C = new TecnicoEst(4, "Cristal C", Papel.CRISTAL);

    static Horario manana() {
        Map<DayOfWeek, Horario.Franja> m = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : List.of(DayOfWeek.MONDAY, DayOfWeek.TUESDAY, DayOfWeek.WEDNESDAY, DayOfWeek.THURSDAY, DayOfWeek.FRIDAY))
            m.put(d, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        return new Horario(m, true);
    }

    /** Lunes a jueves: una batería cada {@code cada} minutos desde {@code ini} hasta {@code fin} (miércoles y jueves, una hora
     *  antes); {@code tanda} = de tres en tres en el mismo minuto (2 de cada 3 iguales al anterior: más del 60 %). */
    static List<FilaTrabajo> dias(int tec, LocalTime ini, LocalTime fin, int cada, boolean tanda) {
        List<FilaTrabajo> out = new ArrayList<>();
        for (LocalDate d = DESDE; d.isBefore(AHORA.toLocalDate()); d = d.plusDays(1)) {
            if (d.getDayOfWeek().getValue() > 4) continue;
            LocalTime hastaDia = d.getDayOfWeek().getValue() <= 2 ? fin : fin.minusHours(1);
            for (LocalTime t = ini; !t.isAfter(hastaDia); t = t.plusMinutes(cada)) {
                out.add(r(tec, imeiNuevo(), d.atTime(t), "bati13"));
                if (tanda) {
                    out.add(r(tec, imeiNuevo(), d.atTime(t), "bati13"));
                    out.add(r(tec, imeiNuevo(), d.atTime(t), "bati13"));
                }
            }
        }
        return out;
    }

    static Foto taller() {
        List<FilaTrabajo> f = new ArrayList<>();
        f.addAll(dias(1, LocalTime.of(8, 45), LocalTime.of(17, 45), 20, false));
        f.addAll(dias(2, LocalTime.of(8, 45), LocalTime.of(17, 45), 30, true));
        f.addAll(dias(3, LocalTime.of(8, 45), LocalTime.of(14, 15), 20, false));
        return foto(AHORA, List.of(A, B, R, C), f, Map.of(),
                Map.of(3, new Periodos(List.of(new Periodos.Periodo(LocalDate.of(2026, 1, 1), manana())))));
    }

    @Test void ritmoDelDia() {
        var r = RitmoDelDia.calcular(taller());
        var a = r.tecnicos().stream().filter(x -> x.idTec() == 1).findFirst().orElseThrow();
        assertTrue(a.fiable());
        assertNotNull(a.manana());
        assertNotNull(a.tarde());
        var b = r.tecnicos().stream().filter(x -> x.idTec() == 2).findFirst().orElseThrow();
        assertFalse(b.fiable());
        assertEquals("cierra por tandas", b.motivo());
        var red = r.tecnicos().stream().filter(x -> x.idTec() == 3).findFirst().orElseThrow();
        assertNull(red.tarde());                     // de 8:30 a 14:30: no tiene tarde
        assertNull(red.tardeFrenteManana());
        assertFalse(r.curva().isEmpty());
        assertEquals("08:30", r.curva().get(0).hora());
        assertTrue(r.taller().dias() > 0);
        assertNotNull(r.ultimaTaller().ultimaMediana());
    }

    @Test void calibracionDeLaBateria() {
        var filas = Calibracion.calcular(taller());
        var bat = filas.stream().filter(x -> x.tarea().equals("Batería")).findFirst().orElseThrow();
        assertEquals(15.0, bat.estandarMin(), 1e-9);
        assertEquals(20.0, bat.medidoMin(), 1e-9);    // A y el de mañanas, cada 20 min; B cierra en tanda y no cuenta
        assertEquals(33.3, bat.desviacionPct(), 0.1);
        var chasis = filas.stream().filter(x -> x.tarea().equals("Chasis")).findFirst().orElseThrow();
        assertNull(chasis.medidoMin());
        assertEquals("sin datos suficientes", chasis.base());
    }

    @Test void calibracionDelCristal() {
        List<FilaTrabajo> f = new ArrayList<>();
        for (LocalDate d = LocalDate.of(2026, 10, 7); d.isBefore(AHORA.toLocalDate()); d = d.plusWeeks(1))   // miércoles, 8 h
            for (int k = 0; k < 12; k++) {
                String t = imeiNuevo();
                f.add(fila('G', 4, t, d.atTime(9, 0).plusMinutes(30L * k), "gi14negra", null));
                f.add(fila('G', 4, t, d.atTime(9, 10).plusMinutes(30L * k), "mci14negra", null));
            }
        var cri = Calibracion.calcular(foto(AHORA, List.of(C), f)).stream()
                .filter(x -> x.tarea().startsWith("Cristal")).findFirst().orElseThrow();
        assertEquals(0.0, cri.desviacionPct(), 1e-9);
        assertTrue(cri.porUnidades());
    }

    @Test void comoAnota() {
        List<FilaTrabajo> f = new ArrayList<>();
        for (LocalDate d = LocalDate.of(2026, 12, 1); d.isBefore(AHORA.toLocalDate()); d = d.plusDays(1)) {
            if (d.getDayOfWeek().getValue() > 5) continue;
            String t = imeiNuevo();
            f.add(r(1, t, d.atTime(10, 0), "bati13"));
            f.add(fila('R', 1, t, d.atTime(10, 0), "otroi13", "lavado camara"));
        }
        var filas = Anotacion.calcular(foto(AHORA, List.of(A), f));
        var a = filas.stream().filter(x -> "tec:1".equals(x.ambitoId())).findFirst().orElseThrow();
        assertEquals(2.0, a.lineasPorTelefono(), 1e-9);
        assertEquals(100.0, a.pctLavado(), 1e-9);
        assertEquals(100.0, a.pctTareaComentada(), 1e-9);
        assertEquals(0.0, a.pctOtroSinComentario(), 1e-9);
        assertTrue(filas.stream().anyMatch(Anotacion.Fila::media));
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=RitmoCalibracionAnotacionTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `RitmoDelDia`**

`est/RitmoDelDia.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Horario;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.*;
import java.util.stream.Collectors;

/** Rendimiento a lo largo del día (spec §5.8; programa externo indicadores.ritmo_del_dia), con la franja de cada técnico. */
public final class RitmoDelDia {

    private RitmoDelDia() {}

    public static final int SEMANAS = 8, MIN_DIAS = 8, MIN_DIAS_MES = 10, MIN_DIAS_ULTIMA = 4;
    public static final double MAX_TANDA = 0.6;
    static final int MANANA_A = 8 * 60 + 30, MANANA_B = 14 * 60, MEDIODIA_B = 15 * 60, FIN_DIA = 24 * 60;

    public record Franja(String hora, double puntosPorHora, double horasPresencia) {}
    public record Fila(Integer idTec, String nombre, boolean fiable, String motivo, Double manana, Double mediodia, Double tarde,
                       Double tardeFrenteManana, int dias) {}
    public record Mes(String mes, Double manana, Double tarde, Double tardeFrenteManana, int dias) {}
    public record UltimaHora(Integer idTec, String nombre, String ultimaMediana, Double pctSinCierreDesde1700,
                             Double pctSinCierreDesde1730, Double puntosHora1718, Double puntosHora173018, Double frenteManana, int dias) {}
    public record Resultado(List<Franja> curva, Fila taller, List<Fila> tecnicos, List<Mes> meses, UltimaHora ultimaTaller,
                            List<UltimaHora> ultimaTecnicos) {}

    private record Clave(int idTec, LocalDate dia) {}
    private record Dia(int ini, double[] puntos, double[] trabajo, int ultimo) {}

    private static int minuto(java.time.LocalTime t) { return t.getHour() * 60 + t.getMinute(); }

    public static Resultado calcular(Foto f) {
        return f.memo("ritmo", () -> calcularSinMemo(f));
    }

    private static Resultado calcularSinMemo(Foto f) {
        LocalDate hoy = f.hoy(), desde8 = hoy.minusDays(7L * SEMANAS - 1);
        Set<Integer> tecs = f.tecnicos().values().stream()
                .filter(t -> t.papel() == Papel.REPARACION || t.papel() == Papel.CRISTAL || t.papel() == Papel.POSVENTA)
                .map(TecnicoEst::idTec).collect(Collectors.toSet());
        // primer cierre y puntos de cada teléfono, por técnico y día
        Map<Clave, Map<String, double[]>> tel = new HashMap<>();
        for (List<Evento> l : f.porDia().headMap(hoy, true).values())
            for (Evento e : l) {
                if (e.extra() || !tecs.contains(e.idTec()) || e.dia().getDayOfWeek().getValue() > 4) continue;
                int m = minuto(e.cierre().toLocalTime());
                if (m == 0) continue;
                tel.computeIfAbsent(new Clave(e.idTec(), e.dia()), k -> new HashMap<>())
                        .merge(e.imei(), new double[]{m, e.puntos()}, (a, b) -> new double[]{Math.min(a[0], b[0]), a[1] + b[1]});
            }
        Map<Integer, int[]> tanda = new HashMap<>();                 // {mismo minuto que el anterior, teléfonos}
        Map<Clave, TreeMap<Integer, Double>> porMinuto = new HashMap<>();
        for (var en : tel.entrySet()) {
            List<double[]> l = new ArrayList<>(en.getValue().values());
            l.sort(Comparator.comparingDouble(x -> x[0]));
            int[] c = tanda.computeIfAbsent(en.getKey().idTec(), k -> new int[2]);
            TreeMap<Integer, Double> tm = new TreeMap<>();
            for (int i = 0; i < l.size(); i++) {
                c[1]++;
                if (i > 0 && l.get(i)[0] == l.get(i - 1)[0]) c[0]++;
                tm.merge((int) l.get(i)[0], l.get(i)[1], Double::sum);
            }
            porMinuto.put(en.getKey(), tm);
        }
        Map<Clave, Dia> porDia = new HashMap<>(), ultima = new HashMap<>();
        for (var en : porMinuto.entrySet()) {
            Horario h = f.horarios().de(en.getKey().idTec(), en.getKey().dia());
            DayOfWeek dw = en.getKey().dia().getDayOfWeek();
            Horario.Franja fr = h.franjaDe(dw);
            if (fr == null) continue;
            Dia d = unDia(fr, en.getValue(), null);
            if (d != null) porDia.put(en.getKey(), d);
            if ((dw == DayOfWeek.MONDAY || dw == DayOfWeek.TUESDAY) && !h.propio()) {
                Dia d2 = unDia(fr, en.getValue(), 15 * 60);
                if (d2 != null) ultima.put(en.getKey(), d2);
            }
        }
        Map<Integer, Boolean> fiable = new HashMap<>();
        Map<Integer, String> motivo = new HashMap<>();
        for (int t : tecs) {
            long n = porDia.keySet().stream().filter(k -> k.idTec() == t && !k.dia().isBefore(desde8)).count();
            int[] c = tanda.getOrDefault(t, new int[2]);
            double pct = c[1] == 0 ? 0 : c[0] / (double) c[1];
            fiable.put(t, n >= MIN_DIAS && pct <= MAX_TANDA);
            motivo.put(t, pct > MAX_TANDA ? "cierra por tandas" : "menos de " + MIN_DIAS + " jornadas completas");
        }
        List<Fila> filas = new ArrayList<>();
        List<UltimaHora> ultimas = new ArrayList<>();
        for (int t : tecs.stream().sorted(Comparator.comparing(f::nombre)).toList()) {
            List<Clave> cl = porDia.keySet().stream().filter(k -> k.idTec() == t && !k.dia().isBefore(desde8)).toList();
            if (cl.isEmpty()) continue;
            filas.add(fila(t, f.nombre(t), fiable.get(t), fiable.get(t) ? "" : motivo.get(t), acumular(porDia, cl), cl.size()));
            List<Clave> ul = ultima.keySet().stream().filter(k -> k.idTec() == t && !k.dia().isBefore(desde8)).toList();
            ultimas.add(ultimaHora(t, f.nombre(t), ultima, ul));
        }
        Set<Integer> fiables = tecs.stream().filter(fiable::get).collect(Collectors.toSet());
        List<Clave> clT = porDia.keySet().stream().filter(k -> fiables.contains(k.idTec()) && !k.dia().isBefore(desde8)).toList();
        double[][] acT = acumular(porDia, clT);
        List<Franja> curva = new ArrayList<>();
        for (int s = MANANA_A; s < 18 * 60; s += 30) {
            double h = suma(acT[1], s, s + 30) / 60;
            if (h > 0) curva.add(new Franja(String.format("%02d:%02d", s / 60, s % 60), suma(acT[0], s, s + 30) / h, h));
        }
        Fila taller = fila(null, "Todo el taller", true, "", acT, clT.size());
        List<Mes> meses = new ArrayList<>();
        Map<YearMonth, List<Clave>> porMes = porDia.keySet().stream().filter(k -> fiables.contains(k.idTec()))
                .collect(Collectors.groupingBy(k -> YearMonth.from(k.dia()), TreeMap::new, Collectors.toList()));
        for (var en : porMes.entrySet()) {
            if (en.getValue().size() < MIN_DIAS_MES) continue;
            double[][] ac = acumular(porDia, en.getValue());
            Double m = tasa(ac, MANANA_A, MANANA_B), t = tasa(ac, MEDIODIA_B, FIN_DIA);
            if (m == null || t == null) continue;
            meses.add(new Mes(en.getKey().toString(), m, t, (t / m - 1) * 100, en.getValue().size()));
        }
        List<Clave> ulT = ultima.keySet().stream().filter(k -> !k.dia().isBefore(desde8)).toList();
        return new Resultado(curva, taller, filas, meses, ultimaHora(null, "Todo el taller", ultima, ulT), ultimas);
    }

    static Dia unDia(Horario.Franja fr, TreeMap<Integer, Double> puntos, Integer minimoFin) {
        int ini = minuto(fr.entrada()), fin = minuto(fr.salida());
        List<Integer> ts = new ArrayList<>(puntos.keySet());
        int primero = ts.get(0), ultimo = ts.get(ts.size() - 1);
        if (primero > 10 * 60 || ultimo < (minimoFin == null ? fin - 75 : minimoFin)) return null;
        int largo = fin - ini > 6 * 60 ? 30 : 0;
        double com0 = 14 * 60, com1 = 14 * 60 + largo;
        int mejor = 0;
        for (int i = 0; i + 1 < ts.size(); i++) {
            int a = ts.get(i), b = ts.get(i + 1);
            if (a >= 12 * 60 + 30 && b <= 16 * 60 + 30 && b - a >= largo && b - a > mejor) {
                mejor = b - a;
                double c = a + (b - a - largo) / 2.0;
                com0 = c;
                com1 = c + largo;
            }
        }
        int n = fin - ini;
        double[] trabajo = new double[n];
        Arrays.fill(trabajo, 1);
        int lo = (int) Math.max(com0 - ini, 0), hi = (int) Math.min(com1 - ini, n);
        for (int i = lo; i < hi; i++) trabajo[i] = 0;
        double[] pts = new double[n];
        int prev = ini;
        for (var en : puntos.entrySet()) {
            int t = en.getKey();
            double p = en.getValue();
            int a = Math.max(prev, ini), b = Math.min(Math.max(t, ini + 1), fin);
            if (b <= a) a = Math.max(ini, b - 5);
            double s = 0;
            for (int i = a; i < b; i++) s += trabajo[i - ini];
            for (int i = a; i < b; i++) pts[i - ini] += s == 0 ? p / (b - a) : p * trabajo[i - ini] / s;
            prev = Math.max(prev, t);
        }
        return new Dia(ini, pts, trabajo, ultimo);
    }

    /** {puntos[1440], presencia[1440]} sumando los días dados. */
    private static double[][] acumular(Map<Clave, Dia> porDia, Collection<Clave> claves) {
        double[] pts = new double[FIN_DIA], pres = new double[FIN_DIA];
        for (Clave k : claves) {
            Dia d = porDia.get(k);
            for (int i = 0; i < d.puntos().length; i++) {
                pts[d.ini() + i] += d.puntos()[i];
                pres[d.ini() + i] += d.trabajo()[i];
            }
        }
        return new double[][]{pts, pres};
    }

    private static double suma(double[] v, int a, int b) {
        double s = 0;
        for (int i = a; i < b && i < v.length; i++) s += v[i];
        return s;
    }

    private static Double tasa(double[][] ac, int a, int b) {
        double h = suma(ac[1], a, b) / 60;
        return h > 0 ? suma(ac[0], a, b) / h : null;
    }

    private static Fila fila(Integer idTec, String nombre, boolean fiable, String motivo, double[][] ac, int dias) {
        Double m = tasa(ac, MANANA_A, MANANA_B), md = tasa(ac, MANANA_B, MEDIODIA_B), t = tasa(ac, MEDIODIA_B, FIN_DIA);
        return new Fila(idTec, nombre, fiable, motivo, m, md, t, m != null && t != null && m > 0 ? (t / m - 1) * 100 : null, dias);
    }

    private static UltimaHora ultimaHora(Integer idTec, String nombre, Map<Clave, Dia> ultima, List<Clave> cl) {
        if (cl.size() < MIN_DIAS_ULTIMA) return new UltimaHora(idTec, nombre, null, null, null, null, null, null, cl.size());
        double[] ult = cl.stream().mapToDouble(k -> ultima.get(k).ultimo()).sorted().toArray();
        double med = ult.length % 2 == 1 ? ult[ult.length / 2] : (ult[ult.length / 2 - 1] + ult[ult.length / 2]) / 2;
        String mediana = String.format("%02d:%02d", (int) (med / 60), (int) (med % 60));
        double antes1700 = Arrays.stream(ult).filter(x -> x < 17 * 60).count() * 100.0 / ult.length;
        double antes1730 = Arrays.stream(ult).filter(x -> x < 17 * 60 + 30).count() * 100.0 / ult.length;
        double[][] ac = acumular(ultima, cl);
        Double h1718 = tasa(ac, 17 * 60, 18 * 60), h173018 = tasa(ac, 17 * 60 + 30, 18 * 60), man = tasa(ac, MANANA_A, MANANA_B);
        Double frente = h1718 != null && man != null && man > 0 ? (h1718 / man - 1) * 100 : null;
        return new UltimaHora(idTec, nombre, mediana, antes1700, antes1730, h1718, h173018, frente, cl.size());
    }
}
```

- [ ] **Step 4: Escribir `Calibracion`**

`est/Calibracion.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

/** Calibración de los puntos (spec §5.7; programa externo indicadores.calibracion_puntos). Un punto = 15 min. */
public final class Calibracion {

    private Calibracion() {}

    public static final int SEMANAS = 13, MIN_CASOS = 8, MIN_MEDIANA = 8, MAX_HUECO = 90, MINUTOS_PUNTO = 15;
    public static final double MAX_TANDA_PCT = 40, CRISTALES_POR_DIA = 12;

    public record Fila(String tarea, double puntos, Double estandarMin, Double medidoMin, Double desviacionPct, String base,
                       boolean porUnidades) {}

    private static final Map<Tarea, String> NOMBRES = Map.of(Tarea.BATERIA, "Batería", Tarea.CHASIS, "Chasis",
            Tarea.PANTALLA, "Pantalla", Tarea.CAMARA, "Cámara", Tarea.FACE_ID, "Face ID", Tarea.PUERTO_CARGA, "Puerto de carga",
            Tarea.DIGITALIZADOR, "Digitalizador", Tarea.TAPA, "Tapa trasera");
    private static final Set<Tarea> NO_CUENTAN = EnumSet.of(Tarea.ABRIR, Tarea.CERRAR, Tarea.ABRIR_CERRAR,
            Tarea.SIN_COMENTARIO, Tarea.PULIDO, Tarea.GLASS, Tarea.MARCO, Tarea.LASER, Tarea.OTRO_REFURBISH);

    /** Nombre de la combinación de un teléfono: las principales en orden alfabético, «+otro» si hay otras tareas. */
    static String combo(Set<Tarea> s) {
        List<String> pr = s.stream().filter(Tarea::principal).map(NOMBRES::get).sorted().toList();
        boolean otros = s.stream().anyMatch(t -> !t.principal() && !NO_CUENTAN.contains(t));
        if (!pr.isEmpty()) return String.join("+", pr) + (otros ? "+otro" : "");
        if (otros) return "otro";
        return s.contains(Tarea.PULIDO) ? "Pulido" : "solo abrir";
    }

    public static List<Fila> calcular(Foto f) {
        return f.memo("calibracion", () -> calcularSinMemo(f));
    }

    private static List<Fila> calcularSinMemo(Foto f) {
        LocalDate hoy = f.hoy(), desde = hoy.minusDays(7L * SEMANAS - 1);
        Valores v = f.valores();
        Set<Integer> tecs = f.tecnicos().values().stream().filter(t -> t.papel() != Papel.APOYO && t.papel() != Papel.NO_CUENTA)
                .map(TecnicoEst::idTec).collect(Collectors.toSet());
        // teléfono por técnico y día: primer cierre y tareas
        record Tel(int tec, LocalDate dia, int t, Set<Tarea> tareas) {}
        Map<String, Tel> tels = new LinkedHashMap<>();
        for (List<Evento> l : f.porDia().subMap(desde, false, hoy, true).values())
            for (Evento e : l) {
                if (e.extra() || e.clase() != 'R' || !tecs.contains(e.idTec())) continue;
                int m = e.cierre().getHour() * 60 + e.cierre().getMinute();
                if (m == 0) continue;
                tels.merge(e.idTec() + "|" + e.dia() + "|" + e.imei(), new Tel(e.idTec(), e.dia(), m, EnumSet.of(e.tarea())),
                        (a, b) -> { Set<Tarea> s = EnumSet.copyOf(a.tareas()); s.addAll(b.tareas());
                            return new Tel(a.tec(), a.dia(), Math.min(a.t(), b.t()), s); });
            }
        record Hueco(int tec, String combo, int gap) {}
        List<Hueco> huecos = new ArrayList<>();
        Map<Integer, int[]> tanda = new HashMap<>();
        tels.values().stream().collect(Collectors.groupingBy(x -> x.tec() + "|" + x.dia())).values().forEach(l -> {
            List<Tel> s = new ArrayList<>(l);
            s.sort(Comparator.comparingInt(Tel::t));
            for (int i = 1; i < s.size(); i++) {
                int gap = s.get(i).t() - s.get(i - 1).t();
                int[] c = tanda.computeIfAbsent(s.get(i).tec(), k -> new int[2]);
                c[1]++;
                if (gap <= 2) c[0]++;
                huecos.add(new Hueco(s.get(i).tec(), combo(s.get(i).tareas()), gap));
            }
        });
        Set<Integer> fiables = tanda.entrySet().stream()
                .filter(e -> e.getValue()[0] * 100.0 / e.getValue()[1] <= MAX_TANDA_PCT).map(Map.Entry::getKey).collect(Collectors.toSet());
        Map<String, List<Double>> medianasPorCombo = new HashMap<>();
        huecos.stream().filter(h -> h.gap() > 0 && h.gap() <= MAX_HUECO && fiables.contains(h.tec()))
                .collect(Collectors.groupingBy(h -> h.combo() + "|" + h.tec(), Collectors.mapping(h -> (double) h.gap(), Collectors.toList())))
                .forEach((k, gaps) -> {
                    double med = mediana(gaps);
                    if (gaps.size() >= MIN_CASOS && med >= MIN_MEDIANA)
                        medianasPorCombo.computeIfAbsent(k.substring(0, k.lastIndexOf('|')), x -> new ArrayList<>()).add(med);
                });
        double seg = v.de("comb_segunda");
        LinkedHashMap<String, Double> est = new LinkedHashMap<>();
        est.put("Batería", v.de("bateria"));
        est.put("Chasis", v.de("chasis"));
        est.put("Pantalla", v.de("pantalla"));
        est.put("otro", v.de("otro"));
        est.put("solo abrir", v.de("abrir") + v.de("cerrar"));
        est.put("Pulido", v.de("pulido"));
        est.put("Batería+Pantalla", v.de("pantalla") + v.de("bateria") * seg);
        est.put("Batería+Chasis", v.de("chasis") + v.de("comb_bateria_chasis"));
        est.put("Batería+otro", v.de("bateria") + v.de("otro"));
        est.put("Tapa trasera", v.de("tapa"));
        est.put("Batería+Tapa trasera", Math.max(v.de("bateria"), v.de("tapa")) + Math.min(v.de("bateria"), v.de("tapa")) * seg);
        List<Fila> out = new ArrayList<>();
        est.forEach((c, pts) -> {
            List<Double> meds = medianasPorCombo.get(c);
            double estandar = pts * MINUTOS_PUNTO;
            if (meds != null && meds.size() >= 2) {
                double m = mediana(meds);
                out.add(new Fila(c, pts, estandar, m, (m / estandar - 1) * 100, meds.size() + " técnicos", false));
            } else out.add(new Fila(c, pts, estandar, null, null, "sin datos suficientes", false));
        });
        out.add(cristal(f, desde, hoy));
        return out;
    }

    private static Fila cristal(Foto f, LocalDate desde, LocalDate hoy) {
        double pts = f.valores().de("glass") + f.valores().de("marco");
        Map<String, Set<String>> porDia = new HashMap<>();
        Map<String, double[]> horas = new HashMap<>();
        for (List<Evento> l : f.porDia().subMap(desde, false, hoy, true).values())
            for (Evento e : l) {
                if (e.extra() || f.papel(e.idTec()) != Papel.CRISTAL || (e.tarea() != Tarea.GLASS && e.tarea() != Tarea.MARCO)) continue;
                String k = e.idTec() + "|" + e.dia();
                porDia.computeIfAbsent(k, x -> new HashSet<>()).add(e.imei());
                horas.putIfAbsent(k, new double[]{f.horarios().de(e.idTec(), e.dia()).horasDe(e.dia().getDayOfWeek())});
            }
        List<Double> por8 = new ArrayList<>();
        porDia.forEach((k, imeis) -> { double h = horas.get(k)[0]; if (h > 0) por8.add(imeis.size() / h * 8); });
        if (por8.isEmpty()) return new Fila("Cristal (glass + marco)", pts, pts * MINUTOS_PUNTO, null, null, "sin datos suficientes", true);
        double m = mediana(por8);
        String base = String.format(Referencias.ES, "%d días · %.1f cristales por día de 8 h (referencia %.0f)", por8.size(), m, CRISTALES_POR_DIA);
        return new Fila("Cristal (glass + marco)", pts, pts * MINUTOS_PUNTO, 8 * 60 / m, (CRISTALES_POR_DIA / m - 1) * 100, base, true);
    }

    static double mediana(List<Double> v) {
        double[] s = v.stream().mapToDouble(Double::doubleValue).sorted().toArray();
        return s.length % 2 == 1 ? s[s.length / 2] : (s[s.length / 2 - 1] + s[s.length / 2]) / 2;
    }
}
```

- [ ] **Step 5: Escribir `Anotacion`**

`est/Anotacion.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

/** Cómo anota cada técnico (spec §4.5 punto 5b; programa externo indicadores.anotacion). 6 meses, solo trabajos R. */
public final class Anotacion {

    private Anotacion() {}

    public static final double MIN_LAVADOS_ESPERADOS = 5;

    public record Fila(String ambitoId, String nombre, boolean media, int telefonos, Double lineasPorTelefono,
                       Double pctTareaComentada, Double pctLavado, Double lavadoFrenteEsperado, Double abrirCerrarPor100,
                       Double pctOtroSinComentario) {}

    /** Un teléfono-día con batería o chasis: su modelo y si se le lavó la cámara. */
    private record Td(int tec, String modelo, boolean lav) {}

    private static boolean lavado(Evento e) { return e.tarea() == Tarea.OTRO && "lavado/limpieza".equals(e.detalle()); }

    public static List<Fila> calcular(Foto f) {
        return f.memo("anotacion", () -> calcularSinMemo(f));
    }

    private static List<Fila> calcularSinMemo(Foto f) {
        var p = f.calendario().seisMeses();
        List<Evento> x = new ArrayList<>();
        for (List<Evento> l : f.porDia().subMap(p.desde(), true, p.hasta(), true).values())
            for (Evento e : l) if (e.clase() == 'R') x.add(e);
        // lavado esperado: tasa de lavado de cada modelo en los teléfonos-día con batería o chasis
        Map<String, List<Evento>> porTd = x.stream().collect(Collectors.groupingBy(e -> e.idTec() + "|" + e.dia() + "|" + e.imei()));
        List<Td> tds = new ArrayList<>();
        porTd.values().forEach(l -> {
            if (l.stream().noneMatch(e -> e.tarea() == Tarea.BATERIA || e.tarea() == Tarea.CHASIS)) return;
            String modelo = l.stream().map(Evento::modelo).filter(Objects::nonNull).findFirst().orElse("");
            tds.add(new Td(l.get(0).idTec(), modelo, l.stream().anyMatch(Anotacion::lavado)));
        });
        Map<String, Double> tasaModelo = tds.stream().filter(t -> f.papel(t.tec()) != Papel.APOYO)
                .collect(Collectors.groupingBy(Td::modelo, Collectors.averagingDouble(t -> t.lav() ? 1 : 0)));
        List<Fila> out = new ArrayList<>();
        for (TecnicoEst t : f.tecnicos().values().stream().sorted(Comparator.comparing(TecnicoEst::nombre)).toList()) {
            if (t.papel() != Papel.REPARACION && t.papel() != Papel.POSVENTA) continue;
            Fila fi = fila("tec:" + t.idTec(), t.nombre(), false, Set.of(t.idTec()), x, tds, tasaModelo);
            if (fi != null) out.add(fi);
        }
        Ambito g = Indicadores.grupo(f, "reparacion");
        Fila media = fila(g.id(), "Media del grupo", true, g.tecnicos(), x, tds, tasaModelo);
        if (media != null) out.add(media);
        return out;
    }

    private static Fila fila(String id, String nombre, boolean media, Set<Integer> tecs, List<Evento> x,
                             List<Td> tds, Map<String, Double> tasaModelo) {
        List<Evento> g = x.stream().filter(e -> tecs.contains(e.idTec())).toList();
        if (g.isEmpty()) return null;
        Map<String, List<Evento>> porRep = g.stream().collect(Collectors.groupingBy(Evento::repTec));
        int ntd = porRep.size();
        long conComentada = porRep.values().stream().filter(l -> l.stream().anyMatch(e -> e.tarea().categoria().equals("Tareas con comentario"))).count();
        long conLavado = porRep.values().stream().filter(l -> l.stream().anyMatch(Anotacion::lavado)).count();
        List<Evento> otros = g.stream().filter(e -> e.tarea().categoria().equals("Tareas con comentario")).toList();
        long sinCom = otros.stream().filter(e -> e.tarea() == Tarea.SIN_COMENTARIO
                || (e.tarea() == Tarea.OTRO && "pieza desconocida".equals(e.detalle()))).count();
        long reparaciones = g.stream().filter(e -> e.tarea() == Tarea.BATERIA || e.tarea() == Tarea.CHASIS)
                .map(e -> e.idTec() + "|" + e.dia() + "|" + e.imei()).distinct().count();
        long abrirCerrar = g.stream().filter(e -> e.tarea() == Tarea.ABRIR || e.tarea() == Tarea.CERRAR || e.tarea() == Tarea.ABRIR_CERRAR).count();
        double lav = 0, esperado = 0;
        for (Td t : tds) {
            if (!tecs.contains(t.tec())) continue;
            lav += t.lav() ? 1 : 0;
            esperado += tasaModelo.getOrDefault(t.modelo(), 0.0);
        }
        return new Fila(id, nombre, media, ntd, g.size() / (double) ntd, conComentada * 100.0 / ntd, conLavado * 100.0 / ntd,
                esperado >= MIN_LAVADOS_ESPERADOS ? lav / esperado : null,
                reparaciones > 0 ? abrirCerrar * 100.0 / reparaciones : null,
                otros.isEmpty() ? null : sinCom * 100.0 / otros.size());
    }
}
```

- [ ] **Step 6: Comprobar que pasa**

Run: `mvn -q test -Dtest=RitmoCalibracionAnotacionTest 2>&1 | tail -20`
Expected: verde.
- Si `calibracionDeLaBateria` da una mediana distinta de 20: el técnico de mañanas (3) también cierra cada 20 min y es fiable, y B queda fuera por tandas (hueco de 0 min en 2 de cada 3 teléfonos).
- Si `ritmoDelDia` no encuentra la mediana de la última hora: A cierra hasta las 17:45 los lunes y martes, con horario del taller, así que entra en `ultima`.

- [ ] **Step 7: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor/estadisticas
git commit -m "feat(estadisticas): rendimiento a lo largo del dia, calibracion de los puntos y como anota cada tecnico"
```

---

### Task 9: `Controles`

**Files:**
- Create: `est/Controles.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/ControlesTest.java`

**Interfaces:**
- Consumes: `Foto` (Tarea 6).
- Produces: `record Controles.Control(String estado, String control, String valor, String umbral, String detalle)` (`estado` = «REVISAR» u «OK») y `static List<Control> calcular(Foto)`, memorizado, con los REVISAR primero.

Los controles son los de la tabla del spec §5.10, en ese orden, con una corrección al leer el programa externo: **«Trabajo en festivo» es siempre informativo (OK)**. Allí solo avisa de un festivo «por confirmar», y en el ERP no hay festivos por confirmar (D8). El detalle dice qué se trabajó y que «en un festivo, todo cuenta como horas extra». Se pasa al spec en la Tarea 20.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/estadisticas/ControlesTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;

import static com.reparaciones.servidor.estadisticas.Fabrica.*;
import static org.junit.jupiter.api.Assertions.*;

/** Controles de los datos (spec §5.10; programa externo controles.ejecutar y controles.calendario). */
class ControlesTest {

    static final LocalDateTime AHORA = LocalDateTime.of(2026, 12, 15, 20, 0);
    static final TecnicoEst A = new TecnicoEst(1, "Técnico A", Papel.REPARACION), B = new TecnicoEst(2, "Técnico B", Papel.REPARACION),
            N = new TecnicoEst(5, "Fuera N", Papel.NO_CUENTA);

    static Controles.Control de(List<Controles.Control> c, String empieza) {
        return c.stream().filter(x -> x.control().startsWith(empieza)).findFirst().orElseThrow(() -> new AssertionError(empieza));
    }

    @Test void unTecnicoConMuchosMenosDiasDeLoNormal() {
        List<FilaTrabajo> f = new ArrayList<>(baterias(1, LocalDate.of(2026, 10, 12), LocalDate.of(2026, 12, 15), 5));
        f.addAll(baterias(2, LocalDate.of(2026, 10, 12), LocalDate.of(2026, 12, 7), 5));     // B no trabaja la última semana
        var c = Controles.calcular(foto(AHORA, List.of(A, B), f));
        var x = de(c, "Técnicos con muchos menos días");
        assertEquals("REVISAR", x.estado());
        assertTrue(x.detalle().contains("Técnico B: 0 días (lo normal, 5)"), x.detalle());
        assertEquals("REVISAR", c.get(0).estado());          // los REVISAR primero
    }

    @Test void otroSinComentarioYNoCuenta() {
        List<FilaTrabajo> f = new ArrayList<>();
        for (int i = 0; i < 5; i++) f.add(fila('R', 1, imeiNuevo(), LocalDateTime.of(2026, 12, 14, 10, i), "otroi13", null));
        f.add(r(5, imeiNuevo(), LocalDateTime.of(2026, 12, 14, 10, 0), "bati13"));
        var c = Controles.calcular(foto(AHORA, List.of(A, N), f));
        assertEquals("REVISAR", de(c, "«Otro» sin comentario").estado());
        var nc = de(c, "Técnicos con «No cuenta»");
        assertEquals("REVISAR", nc.estado());
        assertTrue(nc.detalle().contains("Fuera N"));
    }

    @Test void diasLaborablesSinTrabajoYFestivos() {
        List<FilaTrabajo> f = new ArrayList<>(baterias(1, LocalDate.of(2026, 10, 19), LocalDate.of(2026, 12, 15), 3));
        f.removeIf(x -> x.cierre().toLocalDate().equals(LocalDate.of(2026, 12, 9)));            // un miércoles sin nada
        f.add(r(1, imeiNuevo(), LocalDateTime.of(2026, 12, 8, 10, 0), "bati13"));                // trabajo en festivo
        var c = Controles.calcular(foto(AHORA, List.of(A), f, Map.of(LocalDate.of(2026, 12, 8), "Inmaculada Concepcion"), Map.of()));
        var sin = de(c, "Días laborables sin trabajo");
        assertEquals("REVISAR", sin.estado());
        assertTrue(sin.detalle().contains("09-12-2026"), sin.detalle());
        var fes = de(c, "Trabajo en festivo");
        assertEquals("OK", fes.estado());
        assertTrue(fes.detalle().contains("08-12-2026"), fes.detalle());
    }

    @Test void imeiNoValidoYTrabajosSinPiezas() {
        List<FilaTrabajo> f = new ArrayList<>(baterias(1, LocalDate.of(2026, 12, 14), LocalDate.of(2026, 12, 15), 10));
        f.add(r(1, "123", LocalDateTime.of(2026, 12, 14, 12, 0), "bati13"));
        f.add(fila('R', 1, imeiNuevo(), LocalDateTime.of(2026, 12, 14, 12, 0), null, null));
        var c = Controles.calcular(foto(AHORA, List.of(A), f));
        assertEquals("REVISAR", de(c, "Piezas sin IMEI válido").estado());     // 1 de 21 baterías: 4,8 %, pasa del 2 %
        assertEquals("1", de(c, "Trabajos cerrados sin piezas").valor());
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=ControlesTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `Controles`**

`est/Controles.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.stream.Collectors;

/** Controles de los datos (spec §5.10; programa externo controles.ejecutar y controles.calendario). */
public final class Controles {

    private Controles() {}

    public record Control(String estado, String control, String valor, String umbral, String detalle) {}

    static final DateTimeFormatter DMY = DateTimeFormatter.ofPattern("dd-MM-yyyy");
    private static final EnumSet<Tarea> CON_IMEI = EnumSet.of(Tarea.BATERIA, Tarea.CHASIS, Tarea.PANTALLA);

    private static Control fila(String control, Object valor, String umbral, boolean ok, String detalle) {
        return new Control(ok ? "OK" : "REVISAR", control, String.valueOf(valor), umbral, detalle == null ? "" : detalle);
    }

    private static List<Evento> entre(Foto f, LocalDate desde, LocalDate hasta) {
        List<Evento> out = new ArrayList<>();
        f.porDia().subMap(desde, true, hasta, true).values().forEach(out::addAll);
        return out;
    }

    public static List<Control> calcular(Foto f) {
        return f.memo("controles", () -> calcularSinMemo(f));
    }

    private static List<Control> calcularSinMemo(Foto f) {
        LocalDate hoy = f.hoy();
        List<Control> out = new ArrayList<>();
        List<Evento> todos = entre(f, Calendario.INICIO, hoy);
        List<Evento> semana = entre(f, hoy.minusDays(6), hoy);

        // 1. Piezas sin IMEI válido
        List<FilaTrabajo> malos = f.limpieza().imeiNoValido().stream().filter(x -> x.tipo() != null
                && (x.tipo().toLowerCase().startsWith("bat") || x.tipo().toLowerCase().startsWith("cha")
                || x.tipo().toLowerCase().startsWith("lcd"))).toList();
        long buenos = todos.stream().filter(e -> CON_IMEI.contains(e.tarea())).count();
        double pct = malos.size() * 100.0 / Math.max(1, malos.size() + buenos);
        out.add(fila("Piezas sin IMEI válido (pantalla, batería, chasis)", String.format(Referencias.ES, "%.2f %%", pct), "< 2 %",
                pct < 2, malos.stream().map(FilaTrabajo::imei).distinct().limit(10).collect(Collectors.joining(", "))));

        // 2. Duplicados
        out.add(fila("Líneas duplicadas quitadas", f.limpieza().duplicadosQuitados(), "informativo", true, ""));

        // 3. Técnicos con muchos menos días de lo normal en la última semana
        List<String> pocos = new ArrayList<>();
        int habituales = 0;
        for (TecnicoEst t : f.tecnicos().values().stream().sorted(Comparator.comparing(TecnicoEst::nombre)).toList()) {
            if (t.papel() == Papel.APOYO || t.papel() == Papel.NO_CUENTA) continue;
            Map<Long, Set<LocalDate>> porSemana = new HashMap<>();
            for (Evento e : entre(f, hoy.minusDays(62), hoy.minusDays(7)))
                if (e.idTec() == t.idTec())
                    porSemana.computeIfAbsent(java.time.temporal.ChronoUnit.DAYS.between(e.dia(), hoy) / 7, k -> new HashSet<>()).add(e.dia());
            if (porSemana.isEmpty()) continue;
            double normal = Calibracion.mediana(porSemana.values().stream().map(s -> (double) s.size()).toList());
            if (normal < 3) continue;
            habituales++;
            long dias = semana.stream().filter(e -> e.idTec() == t.idTec()).map(Evento::dia).distinct().count();
            if (dias <= normal / 2) pocos.add(String.format(Referencias.ES, "%s: %d días (lo normal, %.0f)", t.nombre(), dias, normal));
        }
        String detPocos = pocos.isEmpty() ? "" : habituales > 0 && pocos.size() >= 0.75 * habituales
                ? "Le pasa a casi todo el taller: ¿vacaciones o faltan datos del ERP?"
                : String.join("; ", pocos) + ". ¿Vacaciones, baja o trabajo sin cerrar? Sus cifras de la semana no son comparables.";
        out.add(fila("Técnicos con muchos menos días de lo normal en la última semana", pocos.size(), "0", pocos.isEmpty(), detPocos));

        // 4. «Otro» sin comentario
        List<Evento> sinCom = semana.stream().filter(e -> e.tarea() == Tarea.SIN_COMENTARIO).toList();
        out.add(fila("«Otro» sin comentario en la última semana", sinCom.size(), "< 5", sinCom.size() < 5,
                sinCom.stream().collect(Collectors.groupingBy(e -> f.nombre(e.idTec()), Collectors.counting())).entrySet().stream()
                        .sorted(Map.Entry.<String, Long>comparingByValue().reversed()).limit(5).map(Map.Entry::getKey)
                        .collect(Collectors.joining(", "))));

        // 5. «Otro» de glass
        out.add(fila("«Otro» en glass que no es láser, abrir ni cerrar (última semana)",
                semana.stream().filter(e -> e.tarea() == Tarea.OTRO_REFURBISH).count(), "informativo", true, ""));

        // 6. Teléfonos abiertos sin movimiento posterior (15 a 180 días)
        Map<String, LocalDate> ultimo = new HashMap<>();
        for (Evento e : todos) ultimo.merge(e.imei(), e.dia(), (a, b) -> a.isAfter(b) ? a : b);
        Map<String, Set<Tarea>> ultimoDia = new HashMap<>();
        for (Evento e : todos) if (e.dia().equals(ultimo.get(e.imei()))) ultimoDia.computeIfAbsent(e.imei(), k -> EnumSet.noneOf(Tarea.class)).add(e.tarea());
        Set<Tarea> soloAbrir = EnumSet.of(Tarea.ABRIR, Tarea.LASER, Tarea.OTRO_REFURBISH);
        List<Map.Entry<String, LocalDate>> parados = ultimo.entrySet().stream().filter(en -> {
            Set<Tarea> s = ultimoDia.get(en.getKey());
            long edad = java.time.temporal.ChronoUnit.DAYS.between(en.getValue(), hoy);
            return soloAbrir.containsAll(s) && s.contains(Tarea.ABRIR) && edad > 14 && edad <= 180;
        }).sorted(Map.Entry.comparingByValue()).toList();
        out.add(fila("Teléfonos abiertos sin ningún movimiento posterior (15 a 180 días)", parados.size(), "< 10", parados.size() < 10,
                parados.stream().limit(30).map(en -> en.getKey() + " (" + java.time.temporal.ChronoUnit.DAYS.between(en.getValue(), hoy) + " d)")
                        .collect(Collectors.joining("; "))));

        // 7. Apoyo
        List<Evento> dosSemanas = entre(f, hoy.minusDays(13), hoy);
        Map<String, Long> apoyo = dosSemanas.stream().filter(e -> f.papel(e.idTec()) == Papel.APOYO)
                .collect(Collectors.groupingBy(e -> f.nombre(e.idTec()), TreeMap::new,
                        Collectors.collectingAndThen(Collectors.mapping(Evento::imei, Collectors.toSet()), s -> (long) s.size())));
        out.add(fila("Apoyo con trabajo en las últimas 2 semanas", apoyo.values().stream().mapToLong(Long::longValue).sum(), "informativo", true,
                apoyo.isEmpty() ? "" : apoyo.entrySet().stream().map(en -> en.getKey() + ": " + en.getValue() + " teléfonos")
                        .collect(Collectors.joining(", ")) + ". Cuentan en los teléfonos del taller, no en sus jornadas ni en sus medias"));

        // 8. No cuenta
        Map<String, Long> nc = f.deNoCuenta().stream().filter(x -> !x.cierre().toLocalDate().isBefore(hoy.minusDays(13)))
                .collect(Collectors.groupingBy(x -> f.nombre(x.idTec()), TreeMap::new, Collectors.counting()));
        out.add(fila("Técnicos con «No cuenta» que cierran trabajos (2 semanas)", nc.size(), "0", nc.isEmpty(),
                nc.isEmpty() ? "" : nc.entrySet().stream().map(en -> en.getKey() + " (" + en.getValue() + " líneas)").collect(Collectors.joining(", "))
                        + ". Su trabajo no cuenta en nada: cambiar su papel en Gestión › Usuarios si es del taller"));

        // 9. Trabajos sin piezas
        out.add(fila("Trabajos cerrados sin piezas en la última semana",
                f.limpieza().sinPiezas().stream().filter(x -> !x.cierre().toLocalDate().isBefore(hoy.minusDays(6))).count(),
                "informativo", true, ""));

        // 10. Días laborables sin trabajo que no son festivo (8 semanas, hasta ayer)
        LocalDate desde8 = hoy.minusWeeks(8).isBefore(Calendario.INICIO) ? Calendario.INICIO : hoy.minusWeeks(8);
        Set<LocalDate> conTrabajo = todos.stream().filter(e -> !e.extra()).map(Evento::dia).collect(Collectors.toSet());
        List<LocalDate> sin = new ArrayList<>();
        for (LocalDate d = desde8; d.isBefore(hoy); d = d.plusDays(1))
            if (d.getDayOfWeek().getValue() <= 5 && !conTrabajo.contains(d) && !f.festivos().containsKey(d)) sin.add(d);
        out.add(fila("Días laborables sin trabajo que no son festivo (8 semanas)", sin.size(), "0", sin.isEmpty(),
                sin.isEmpty() ? "" : sin.stream().map(DMY::format).collect(Collectors.joining(", ")) + ": ¿faltan datos? Si el taller cerró, añadirlo a los festivos"));

        // 11. Trabajo en festivo (informativo: en el ERP no hay festivos por confirmar)
        Map<LocalDate, List<Evento>> enFestivo = entre(f, desde8, hoy).stream().filter(e -> f.festivos().containsKey(e.dia()))
                .collect(Collectors.groupingBy(Evento::dia, TreeMap::new, Collectors.toList()));
        out.add(fila("Trabajo en festivo", enFestivo.values().stream().mapToLong(l -> l.stream().map(Evento::imei).distinct().count()).sum(),
                "informativo", true, enFestivo.isEmpty() ? "" : enFestivo.entrySet().stream().map(en -> DMY.format(en.getKey()) + " ("
                        + f.festivos().get(en.getKey()) + "): " + en.getValue().stream().map(Evento::imei).distinct().count() + " teléfonos, "
                        + en.getValue().stream().map(Evento::idTec).distinct().count() + " técnicos").collect(Collectors.joining("; "))
                        + ". En un festivo, todo cuenta como horas extra"));

        // 12. Festivos del año siguiente (desde octubre)
        if (hoy.getMonthValue() >= 10) {
            int sig = hoy.getYear() + 1;
            long n = f.festivos().keySet().stream().filter(d -> d.getYear() == sig).count();
            out.add(fila("Festivos de " + sig + " en el calendario", n, "informativo", true,
                    n > 0 ? "" : "aún no están: añadirlos a Calendario_festivo (BOE, «fiestas laborales para el año " + sig + "»)"));
        }
        out.sort(Comparator.comparing((Control c) -> !c.estado().equals("REVISAR")));
        return List.copyOf(out);
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=ControlesTest 2>&1 | tail -15`
Expected: verde (con la prueba de IMEI ya escrita con «REVISAR»).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas/Controles.java src/test/java/com/reparaciones/servidor/estadisticas/ControlesTest.java
git commit -m "feat(estadisticas): controles de los datos (dias, otro sin comentario, parados, apoyo, no cuenta, festivos)"
```

---

### Task 10: `EstadisticasDAO` y `EstadisticasService` (la foto en memoria)

**Files:**
- Create: `est/EstadisticasDAO.java`, `est/EstadisticasService.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/EstadisticasServiceTest.java`

**Interfaces:**
- Consumes: `Foto.construir` (Tarea 6); `DificultadPuntosDAO.getValores()`; `HorarioDAO.todos()` (1.10.0); `Jornada.MADRID`, `Jornada.aMadrid`.
- Produces:
  - `@Repository EstadisticasDAO(JdbcTemplate)` con `List<FilaTrabajo> trabajos()`, `List<TecnicoEst> tecnicos()`, `Map<LocalDate, String> festivos()`;
  - `@Service EstadisticasService` con `Foto foto()` y `void invalidar()`. Constructor de Spring `(EstadisticasDAO, DificultadPuntosDAO, HorarioDAO)` y uno de paquete con `Clock` para las pruebas.

- [ ] **Step 1: Escribir la prueba del servicio**

`src/test/java/com/reparaciones/servidor/estadisticas/EstadisticasServiceTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.Test;

import java.time.*;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/** La foto se rehace a los 5 minutos o al invalidarla (spec §6.1). */
class EstadisticasServiceTest {

    static final class Reloj extends Clock {
        Instant ahora;
        Reloj(Instant ahora) { this.ahora = ahora; }
        @Override public ZoneId getZone() { return Jornada.MADRID; }
        @Override public Clock withZone(ZoneId zone) { return this; }
        @Override public Instant instant() { return ahora; }
    }

    @Test void reutilizaLaFotoCincoMinutosYLaRehaceAlInvalidar() {
        EstadisticasDAO dao = mock(EstadisticasDAO.class);
        when(dao.trabajos()).thenReturn(List.of());
        when(dao.tecnicos()).thenReturn(List.of());
        when(dao.festivos()).thenReturn(Map.of());
        DificultadPuntosDAO valores = mock(DificultadPuntosDAO.class);
        when(valores.getValores()).thenReturn(Valores.v7().mapa());
        HorarioDAO horarios = mock(HorarioDAO.class);
        when(horarios.todos()).thenReturn(Map.of());
        Reloj reloj = new Reloj(Instant.parse("2026-12-15T10:00:00Z"));
        EstadisticasService s = new EstadisticasService(dao, valores, horarios, reloj);

        Foto a = s.foto();
        assertSame(a, s.foto());
        assertEquals(LocalDateTime.of(2026, 12, 15, 11, 0), a.calculadoA());      // hora de Madrid
        reloj.ahora = reloj.ahora.plusSeconds(299);
        assertSame(a, s.foto());
        reloj.ahora = reloj.ahora.plusSeconds(2);
        Foto b = s.foto();
        assertNotSame(a, b);
        s.invalidar();
        assertNotSame(b, s.foto());
        verify(dao, times(3)).trabajos();
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=EstadisticasServiceTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir el DAO y el servicio**

`est/EstadisticasDAO.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.util.Jornada;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import java.sql.Timestamp;
import java.time.LocalDate;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/** Lo que leen las estadísticas (spec §5.1): trabajos R, G y P cerrados desde el 11/06/2026, con sus piezas (sin las
 *  solicitudes); los técnicos con su papel y los festivos. La BD guarda FECHA_FIN en UTC: se pasa a Madrid aquí. */
@Repository
public class EstadisticasDAO {

    private final JdbcTemplate jdbc;

    public EstadisticasDAO(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    public List<FilaTrabajo> trabajos() {
        Timestamp desde = Timestamp.from(Calendario.INICIO.atStartOfDay(Jornada.MADRID).toInstant());
        return jdbc.query("""
                SELECT r.ID_REP, r.ID_TEC, r.IMEI, r.FECHA_FIN, c.TIPO, rc.OBSERVACIONES
                FROM Reparacion r
                LEFT JOIN Reparacion_componente rc ON rc.ID_REP = r.ID_REP AND rc.ES_SOLICITUD = 0
                LEFT JOIN Componente c ON rc.ID_COM = c.ID_COM
                WHERE (r.ID_REP LIKE 'R%' OR r.ID_REP LIKE 'G%' OR r.ID_REP LIKE 'P%')
                  AND r.FECHA_FIN IS NOT NULL AND r.FECHA_FIN >= ?
                ORDER BY r.FECHA_FIN, r.ID_REP, rc.ID_RC""",
                (rs, i) -> new FilaTrabajo(rs.getString("ID_REP"), rs.getInt("ID_TEC"), rs.getString("IMEI"),
                        Jornada.aMadrid(rs.getTimestamp("FECHA_FIN")).toLocalDateTime(), rs.getString("TIPO"),
                        rs.getString("OBSERVACIONES")),
                desde);
    }

    public List<TecnicoEst> tecnicos() {
        return jdbc.query("SELECT ID_TEC, NOMBRE, PAPEL_ESTADISTICA FROM Tecnico ORDER BY NOMBRE",
                (rs, i) -> new TecnicoEst(rs.getInt("ID_TEC"), rs.getString("NOMBRE"), Papel.valueOf(rs.getString("PAPEL_ESTADISTICA"))));
    }

    public Map<LocalDate, String> festivos() {
        Map<LocalDate, String> out = new LinkedHashMap<>();
        jdbc.query("SELECT FECHA, NOMBRE FROM Calendario_festivo ORDER BY FECHA",
                rs -> { out.put(rs.getDate("FECHA").toLocalDate(), rs.getString("NOMBRE")); });
        return out;
    }
}
```

`est/EstadisticasService.java`:

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.util.Jornada;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.time.Clock;
import java.time.Duration;
import java.time.LocalDateTime;

/**
 * La foto de las estadísticas en memoria (spec §6.1, opción A): se calcula al pedirla y vale 5 minutos, salvo que algo
 * la invalide antes (valores de puntos, papel de un técnico, horario). Dos peticiones a la vez la calculan una vez.
 */
@Service
public class EstadisticasService {

    static final Duration VIGENCIA = Duration.ofMinutes(5);

    private final EstadisticasDAO dao;
    private final DificultadPuntosDAO valoresDao;
    private final HorarioDAO horarioDao;
    private final Clock clock;
    private volatile Foto foto;
    private volatile boolean invalidada;

    @Autowired
    public EstadisticasService(EstadisticasDAO dao, DificultadPuntosDAO valoresDao, HorarioDAO horarioDao) {
        this(dao, valoresDao, horarioDao, Clock.system(Jornada.MADRID));
    }

    EstadisticasService(EstadisticasDAO dao, DificultadPuntosDAO valoresDao, HorarioDAO horarioDao, Clock clock) {
        this.dao = dao;
        this.valoresDao = valoresDao;
        this.horarioDao = horarioDao;
        this.clock = clock;
    }

    private boolean vale(Foto f) {
        return f != null && !invalidada && Duration.between(f.calculadoA(), LocalDateTime.now(clock)).compareTo(VIGENCIA) < 0;
    }

    public Foto foto() {
        Foto f = foto;
        if (vale(f)) return f;
        synchronized (this) {
            if (vale(foto)) return foto;
            invalidada = false;
            LocalDateTime ahora = LocalDateTime.now(clock);
            foto = Foto.construir(ahora, dao.trabajos(), dao.tecnicos(), dao.festivos(), horarioDao.todos(),
                    new Valores(valoresDao.getValores()));
            return foto;
        }
    }

    /** La próxima petición recalcula. Si llega mientras se calcula, la foto que sale ya se recalculará en la siguiente. */
    public void invalidar() { invalidada = true; }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=EstadisticasServiceTest 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas/EstadisticasDAO.java src/main/java/com/reparaciones/servidor/estadisticas/EstadisticasService.java src/test/java/com/reparaciones/servidor/estadisticas/EstadisticasServiceTest.java
git commit -m "feat(estadisticas): lectura del ERP desde el 11/06/2026 y foto en memoria de 5 minutos"
```

---

### Task 11: `Vistas` y `EstadisticasController` (la API, solo ADMIN)

**Files:**
- Create: `est/Vistas.java`, `est/EstadisticasController.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/VistasTest.java`, `src/test/java/com/reparaciones/servidor/estadisticas/RendimientoEstadisticasTest.java`, `src/test/java/com/reparaciones/servidor/estadisticas/RolesEstadisticasTest.java`
- Modify: `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java` (o donde esté; `grep -rl "class OpenApiContractTest" src/test`)

**Interfaces:**
- Consumes: todo lo anterior.
- Produces (JSON de la API; la web los usa por estos nombres):
  - `Vistas.Periodos(List<PeriodoVista> dias, List<PeriodoVista> otros, String calculadoA)`;
  - `Vistas.PeriodoVista(String id, String tipo, String etiqueta, LocalDate desde, LocalDate hasta, boolean enCurso, boolean incompleto, List<FestivoVista> festivos, int laborables, double minJornadas)`; `FestivoVista(LocalDate fecha, String nombre)`;
  - `Vistas.FilaTec(int idTec, String nombre, String papel, Kpi kpi, Kpi referencia, ObjetivoVista objetivo, String color, Boolean cumple, List<Double> tendencia)`; `ObjetivoVista(double nivel, double resto, double objetivo, boolean mantener)`;
  - `Vistas.GrupoVista(String id, String nombre, List<FilaTec> tecnicos, Kpi total, Kpi referencia, List<Double> tendencia)`;
  - `Vistas.Evolucion(String agrupacion, List<String> etiquetas, List<Serie> series)`; `Serie(String nombre, List<Double> valores)`;
  - `Vistas.Dia(PeriodoVista dia, boolean hoy, String hasta, String calculadoA, int diasReferencia, Kpi taller, Kpi referencia, List<GrupoVista> grupos, List<FilaTec> apoyo, List<String> sinTrabajo, List<FestivoVista> festivosDespues, List<Controles.Control> revisar)`;
  - `Vistas.Equipo(PeriodoVista periodo, PeriodoVista anterior, String calculadoA, Kpi taller, Kpi tallerAnterior, Kpi taller6m, List<Referencias.Frase> destacable, List<GrupoVista> grupos, List<FilaTec> apoyo, Evolucion evolucion, List<Controles.Control> revisar)`;
  - `Vistas.Productividad(PeriodoVista periodo, PeriodoVista anterior, String calculadoA, Kpi taller, Kpi tallerAnterior, Kpi taller6m, List<GrupoVista> grupos, List<Composicion.Barra> composicion, List<FilaHorasExtra> horasExtra, RitmoDelDia.Resultado ritmo, Evolucion evolucionRitmo, List<Controles.Control> revisar)`; `FilaHorasExtra(int idTec, String nombre, boolean apoyo, Kpi kpi)`;
  - `Vistas.Metodo(String calculadoA, LocalDate datosDesde, String ultimoCierre, List<Controles.Control> controles, List<FilaObjetivo> objetivos, List<Calibracion.Fila> calibracion, List<Anotacion.Fila> anotacion, List<FestivoVista> proximosFestivos)`; `FilaObjetivo(int idTec, String nombre, String grupo, String papel, ObjetivoVista objetivo)`.
  - API (`@PreAuthorize("hasRole('ADMIN')")` en la clase):
    - `GET /api/estadisticas/periodos`;
    - `GET /api/estadisticas/dia?fecha=AAAA-MM-DD` (sin fecha: hoy; 404 si no está entre los días);
    - `GET /api/estadisticas/equipo?periodo=…&agrupacion=semana|bloque|mes` (404 periodo desconocido; 400 agrupación desconocida);
    - `GET /api/estadisticas/productividad?periodo=…&agrupacion=…`;
    - `GET /api/estadisticas/metodo`.

Qué lleva cada vista:
- **Día:** el taller ese día y la referencia, los mismos días de la semana de las 8 semanas anteriores (sin festivos). Si es hoy, las dos hasta la hora de la foto.
  - Por grupo, los técnicos que trabajaron, con su referencia.
  - El apoyo que trabajó.
  - `sinTrabajo`: REPARACION, CRISTAL o POSVENTA sin nada ese día, cuyo horario trabaja ese día, si no es festivo.
  - `festivosDespues`: festivos de lunes a viernes entre ese día y hoy.
- **Equipo:**
  - por grupo, todos sus técnicos (también la posventa) con algo en el periodo o en 6 meses: kpi del periodo, referencia de 6 meses, objetivo, color, si cumple y tendencia;
  - el total del grupo (sin la posventa) con su referencia y tendencia;
  - el apoyo con algo en el periodo;
  - evolución por técnico (REPARACION y CRISTAL) de los puntos por jornada.
- **Productividad:**
  - grupos como Equipo, sin tendencia;
  - una barra por técnico REPARACION o CRISTAL con puntos, más la media de cada grupo;
  - horas extra de todos los que tienen (también el apoyo), de más a menos;
  - el ritmo del día;
  - la evolución del taller (puntos y teléfonos por jornada).
- **Método:**
  - todos los controles; objetivos de REPARACION, CRISTAL y POSVENTA (esta, con objetivo null);
  - calibración, anotación, los 14 próximos festivos y el último cierre.

- [ ] **Step 1: Escribir las pruebas de `Vistas`**

`src/test/java/com/reparaciones/servidor/estadisticas/VistasTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import static com.reparaciones.servidor.estadisticas.Fabrica.*;
import static org.junit.jupiter.api.Assertions.*;

/** Lo que devuelve cada pestaña (spec §6.1). */
class VistasTest {

    static final LocalDateTime AHORA = LocalDateTime.of(2026, 12, 15, 12, 40);
    static final TecnicoEst A = new TecnicoEst(1, "Técnico A", Papel.REPARACION), B = new TecnicoEst(2, "Técnico B", Papel.REPARACION),
            P = new TecnicoEst(3, "Técnico P", Papel.POSVENTA), C = new TecnicoEst(4, "Cristal C", Papel.CRISTAL),
            Y = new TecnicoEst(5, "Apoyo Y", Papel.APOYO);

    static Foto foto() {
        List<FilaTrabajo> f = new ArrayList<>();
        f.addAll(baterias(1, LocalDate.of(2026, 6, 22), LocalDate.of(2026, 12, 15), 9));
        f.addAll(baterias(2, LocalDate.of(2026, 6, 22), LocalDate.of(2026, 12, 15), 12));
        f.addAll(baterias(3, LocalDate.of(2026, 6, 22), LocalDate.of(2026, 12, 15), 3));
        f.addAll(baterias(4, LocalDate.of(2026, 6, 22), LocalDate.of(2026, 12, 14), 10));      // C no trabaja hoy
        f.addAll(baterias(5, LocalDate.of(2026, 12, 14), LocalDate.of(2026, 12, 15), 2));
        f.add(r(1, imeiNuevo(), LocalDateTime.of(2026, 12, 12, 10, 0), "bati13"));             // sábado: horas extra
        return Fabrica.foto(AHORA, List.of(A, B, P, C, Y), f);
    }

    @Test void periodos() {
        var p = Vistas.periodos(foto());
        assertEquals("dia:2026-12-15", p.dias().get(0).id());
        assertTrue(p.otros().stream().anyMatch(x -> x.id().equals("ult7")));
        assertEquals("12:40", p.calculadoA());
    }

    @Test void hoyHastaLaHoraDeLaFoto() {
        var d = Vistas.dia(foto(), LocalDate.of(2026, 12, 15)).orElseThrow();
        assertTrue(d.hoy());
        assertEquals("12:40", d.hasta());
        assertTrue(d.sinTrabajo().contains("Cristal C"));
        assertEquals(1, d.apoyo().size());
        assertTrue(d.diasReferencia() > 0);
        assertTrue(Vistas.dia(foto(), LocalDate.of(2026, 12, 13)).isEmpty());      // domingo sin trabajo: no es un día de la lista
    }

    @Test void equipoConObjetivosYPosventaSinObjetivo() {
        var e = Vistas.equipo(foto(), "semana:2026-12-07", "semana").orElseThrow();
        var rep = e.grupos().stream().filter(g -> g.id().equals("grupo:reparacion")).findFirst().orElseThrow();
        var p = rep.tecnicos().stream().filter(t -> t.idTec() == 3).findFirst().orElseThrow();
        assertNull(p.objetivo());
        var a = rep.tecnicos().stream().filter(t -> t.idTec() == 1).findFirst().orElseThrow();
        assertNotNull(a.objetivo());
        assertEquals(8, a.tendencia().size());
        assertEquals("semana:2026-11-30", e.anterior().id());
        assertEquals(8, e.evolucion().etiquetas().size());
        assertTrue(Vistas.equipo(foto(), "semana:1999-01-04", "semana").isEmpty());
    }

    @Test void productividadConBarrasYHorasExtra() {
        var pr = Vistas.productividad(foto(), "semana:2026-12-07", "semana").orElseThrow();
        assertTrue(pr.composicion().stream().anyMatch(Composicion.Barra::media));
        assertTrue(pr.composicion().stream().noneMatch(b -> b.ambitoId().equals("tec:3")));       // la posventa no tiene barra
        var pr2 = Vistas.productividad(foto(), "semana:2026-11-30", "mes").orElseThrow();
        assertEquals("mes", pr2.evolucionRitmo().agrupacion());
        var conExtra = Vistas.productividad(foto(), "ult7", "semana").orElseThrow();
        assertEquals(1, conExtra.horasExtra().size());
    }

    @Test void metodo() {
        var m = Vistas.metodo(foto());
        assertFalse(m.controles().isEmpty());
        assertEquals(4, m.objetivos().size());                 // A, B, P (sin objetivo) y C; el apoyo no
        assertEquals(LocalDate.of(2026, 6, 11), m.datosDesde());
    }
}
```

- [ ] **Step 2: Escribir la prueba de rendimiento**

`src/test/java/com/reparaciones/servidor/estadisticas/RendimientoEstadisticasTest.java`:

```java
package com.reparaciones.servidor.estadisticas;

import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.assertTrue;

/** Criterio de la spec §6.2: con dos años de datos (unas 150.000 piezas), la foto y lo que no depende del periodo en
 *  menos de 3 s, y cada pestaña con la foto hecha en menos de 300 ms. Si falla, pasar a la opción C (tabla de hechos). */
class RendimientoEstadisticasTest {

    @Test void dosAnosDeDatos() {
        LocalDate desde = Calendario.INICIO, hasta = desde.plusYears(2);
        List<TecnicoEst> tecs = new ArrayList<>();
        List<FilaTrabajo> filas = new ArrayList<>();
        for (int t = 1; t <= 12; t++) {
            tecs.add(new TecnicoEst(t, "Técnico " + t, t <= 2 ? Papel.CRISTAL : Papel.REPARACION));
            filas.addAll(Fabrica.baterias(t, desde, hasta, 24));
        }
        assertTrue(filas.size() > 140_000, "filas: " + filas.size());
        LocalDateTime ahora = hasta.atTime(19, 0);

        long t0 = System.nanoTime();
        Foto f = Foto.construir(ahora, filas, tecs, Map.of(), Map.of(), Valores.v7());
        Vistas.metodo(f);                                    // ritmo, calibración, anotación, controles, objetivos
        Vistas.productividad(f, f.calendario().de(Calendario.Tipo.SEMANA).get(1).id(), "semana");
        long foto = (System.nanoTime() - t0) / 1_000_000;
        assertTrue(foto < 3000, "foto y memorias: " + foto + " ms");

        for (String id : List.of("ult7", f.calendario().de(Calendario.Tipo.MES).get(1).id(), "ult6m")) {
            long t1 = System.nanoTime();
            Vistas.equipo(f, id, "semana");
            long ms = (System.nanoTime() - t1) / 1_000_000;
            assertTrue(ms < 300, "equipo " + id + ": " + ms + " ms");
        }
        long t2 = System.nanoTime();
        Vistas.dia(f, f.hoy());
        assertTrue((System.nanoTime() - t2) / 1_000_000 < 300, "día");
    }
}
```

- [ ] **Step 3: Escribir la prueba de roles**

`src/test/java/com/reparaciones/servidor/estadisticas/RolesEstadisticasTest.java`. Las anotaciones de clase son las de `administracion/RolesUsuariosTest.java`, copiadas tal cual. Si su `@Import(UsuariosOperativosTestConfig.class)` no compila desde este paquete por visibilidad, hacer `public` esa clase de configuración de pruebas.

```java
package com.reparaciones.servidor.estadisticas;

import com.reparaciones.servidor.administracion.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.context.annotation.Import;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/** Estadísticas: solo ADMIN, comprobado en el servidor (spec D3). */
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
class RolesEstadisticasTest {

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;
    @MockBean EstadisticasService servicio;

    static final List<String> RUTAS = List.of("/api/estadisticas/periodos", "/api/estadisticas/dia",
            "/api/estadisticas/equipo?periodo=ult7", "/api/estadisticas/productividad?periodo=ult7", "/api/estadisticas/metodo");

    private String token(Set<Rol> roles, Integer idTec) {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(8, "persona", "", roles, idTec, 0));
    }

    @Test void sinAdminEs403() throws Exception {
        for (String t : List.of(token(Set.of(Rol.TECNICO), 4), token(Set.of(Rol.LOGISTICA), null),
                token(Set.of(Rol.TECNICO, Rol.LOGISTICA), 4)))
            for (String r : RUTAS) mvc.perform(get(r).header("Authorization", t)).andExpect(status().isForbidden());
        verifyNoInteractions(servicio);
    }

    @Test void elAdminVeTodo() throws Exception {
        Foto f = Foto.construir(LocalDateTime.of(2026, 12, 15, 12, 0), List.of(), List.of(), Map.of(), Map.of(), Valores.v7());
        when(servicio.foto()).thenReturn(f);
        String admin = token(Set.of(Rol.ADMIN), null);
        for (String r : RUTAS) mvc.perform(get(r).header("Authorization", admin)).andExpect(status().isOk());
        mvc.perform(get("/api/estadisticas/equipo?periodo=nada").header("Authorization", admin)).andExpect(status().isNotFound());
        mvc.perform(get("/api/estadisticas/equipo?periodo=ult7&agrupacion=anio").header("Authorization", admin))
                .andExpect(status().isBadRequest());
    }
}
```

- [ ] **Step 4: Comprobar que fallan**

Run: `mvn -q test -Dtest='VistasTest,RendimientoEstadisticasTest,RolesEstadisticasTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 5: Escribir `Vistas`**

`est/Vistas.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.time.LocalDate;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.function.Function;
import java.util.stream.IntStream;

/** Lo que devuelve cada pestaña (spec §6.1). */
public final class Vistas {

    private Vistas() {}

    static final DateTimeFormatter HM = DateTimeFormatter.ofPattern("HH:mm");
    static final DateTimeFormatter DMYHM = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
    private static final String[] MES3 = {"ene", "feb", "mar", "abr", "may", "jun", "jul", "ago", "sep", "oct", "nov", "dic"};

    public record FestivoVista(LocalDate fecha, String nombre) {}
    public record PeriodoVista(String id, String tipo, String etiqueta, LocalDate desde, LocalDate hasta, boolean enCurso,
                               boolean incompleto, List<FestivoVista> festivos, int laborables, double minJornadas) {}
    public record ObjetivoVista(double nivel, double resto, double objetivo, boolean mantener) {}
    public record FilaTec(int idTec, String nombre, String papel, Kpi kpi, Kpi referencia, ObjetivoVista objetivo, String color,
                          Boolean cumple, List<Double> tendencia) {}
    public record GrupoVista(String id, String nombre, List<FilaTec> tecnicos, Kpi total, Kpi referencia, List<Double> tendencia) {}
    public record Serie(String nombre, List<Double> valores) {}
    public record Evolucion(String agrupacion, List<String> etiquetas, List<Serie> series) {}
    public record Periodos(List<PeriodoVista> dias, List<PeriodoVista> otros, String calculadoA) {}
    public record Dia(PeriodoVista dia, boolean hoy, String hasta, String calculadoA, int diasReferencia, Kpi taller, Kpi referencia,
                      List<GrupoVista> grupos, List<FilaTec> apoyo, List<String> sinTrabajo, List<FestivoVista> festivosDespues,
                      List<Controles.Control> revisar) {}
    public record Equipo(PeriodoVista periodo, PeriodoVista anterior, String calculadoA, Kpi taller, Kpi tallerAnterior, Kpi taller6m,
                         List<Referencias.Frase> destacable, List<GrupoVista> grupos, List<FilaTec> apoyo, Evolucion evolucion,
                         List<Controles.Control> revisar) {}
    public record FilaHorasExtra(int idTec, String nombre, boolean apoyo, Kpi kpi) {}
    public record Productividad(PeriodoVista periodo, PeriodoVista anterior, String calculadoA, Kpi taller, Kpi tallerAnterior,
                                Kpi taller6m, List<GrupoVista> grupos, List<Composicion.Barra> composicion,
                                List<FilaHorasExtra> horasExtra, RitmoDelDia.Resultado ritmo, Evolucion evolucionRitmo,
                                List<Controles.Control> revisar) {}
    public record FilaObjetivo(int idTec, String nombre, String grupo, String papel, ObjetivoVista objetivo) {}
    public record Metodo(String calculadoA, LocalDate datosDesde, String ultimoCierre, List<Controles.Control> controles,
                         List<FilaObjetivo> objetivos, List<Calibracion.Fila> calibracion, List<Anotacion.Fila> anotacion,
                         List<FestivoVista> proximosFestivos) {}

    // ── piezas ───────────────────────────────────────────────────────────────

    private static String hora(Foto f) { return HM.format(f.calculadoA()); }

    private static Indicadores.Seleccion sel(Calendario.Periodo p) { return Indicadores.Seleccion.de(p); }

    private static List<Controles.Control> revisar(Foto f) {
        return Controles.calcular(f).stream().filter(c -> c.estado().equals("REVISAR")).toList();
    }

    public static PeriodoVista vista(Foto f, Calendario.Periodo p) {
        List<FestivoVista> fest = f.festivosLaborables(p.desde(), p.hasta()).stream()
                .map(d -> new FestivoVista(d, f.festivos().get(d))).toList();
        return new PeriodoVista(p.id(), p.tipo().name().toLowerCase(Locale.ROOT), p.etiqueta(), p.desde(), p.hasta(), p.enCurso(),
                p.incompleto(), fest, f.laborables(p.desde(), p.hasta()), Calendario.minJornadas(p.tipo()));
    }

    private static List<TecnicoEst> deGrupo(Foto f, String g) {
        return f.tecnicos().values().stream().filter(t -> g.equals(t.papel().grupo()))
                .sorted(Comparator.comparing(TecnicoEst::nombre)).toList();
    }

    private static List<TecnicoEst> conPapel(Foto f, Papel... papeles) {
        Set<Papel> s = EnumSet.copyOf(Arrays.asList(papeles));
        return f.tecnicos().values().stream().filter(t -> s.contains(t.papel()))
                .sorted(Comparator.comparing(TecnicoEst::nombre)).toList();
    }

    private static ObjetivoVista ov(Optional<Referencias.Objetivo> o) {
        return o.map(x -> new ObjetivoVista(x.nivel(), x.resto(), x.objetivo(), x.mantener())).orElse(null);
    }

    private static FilaTec fila(Foto f, TecnicoEst t, Kpi k, Kpi ref, Calendario.Tipo tipo, boolean conTendencia) {
        Optional<Referencias.Objetivo> o = Referencias.objetivo(f, t.idTec());
        Boolean cumple = o.isEmpty() || k.puntosPorJornada() == null || k.jornadas() < Calendario.minJornadas(tipo)
                ? null : k.puntosPorJornada() >= o.get().objetivo();
        return new FilaTec(t.idTec(), t.nombre(), t.papel().name(), k, ref, ov(o), Referencias.color(f, t.idTec(), k, tipo), cumple,
                conTendencia ? Referencias.tendencia(f, Indicadores.tecnico(f, t.idTec())) : null);
    }

    static Calendario.Tipo tipoDe(String agrupacion) {
        return switch (agrupacion) {
            case "semana" -> Calendario.Tipo.SEMANA;
            case "bloque" -> Calendario.Tipo.BLOQUE;
            case "mes" -> Calendario.Tipo.MES;
            default -> throw new IllegalArgumentException("Agrupación desconocida: " + agrupacion);
        };
    }

    private static String etiquetaCorta(Calendario.Periodo p) {
        LocalDate d = p.desde();
        return p.tipo() == Calendario.Tipo.MES ? MES3[d.getMonthValue() - 1] + " " + d.getYear()
                : d.getDayOfMonth() + "-" + MES3[d.getMonthValue() - 1];
    }

    private static Evolucion evolucion(Foto f, String agrupacion, List<Ambito> ambitos, List<Function<Kpi, Double>> medidas,
                                       List<String> nombres) {
        Calendario.Tipo tipo = tipoDe(agrupacion);
        int n = tipo == Calendario.Tipo.BLOQUE ? 6 : tipo == Calendario.Tipo.MES ? 7 : 8;
        List<Calendario.Periodo> ps = f.calendario().ultimas(tipo, n);
        List<Serie> series = new ArrayList<>();
        for (int i = 0; i < ambitos.size(); i++) {
            Ambito a = ambitos.get(i);
            Function<Kpi, Double> m = medidas.get(Math.min(i, medidas.size() - 1));
            List<Double> v = new ArrayList<>();
            for (Calendario.Periodo p : ps) {
                Kpi k = Indicadores.kpi(f, a, sel(p));
                v.add(k.jornadas() > 0 ? m.apply(k) : null);
            }
            series.add(new Serie(nombres == null ? a.nombre() : nombres.get(i), v));
        }
        return new Evolucion(agrupacion, ps.stream().map(Vistas::etiquetaCorta).toList(), series);
    }

    // ── pestañas ─────────────────────────────────────────────────────────────

    public static Periodos periodos(Foto f) {
        Calendario c = f.calendario();
        List<PeriodoVista> otros = new ArrayList<>();
        for (Calendario.Tipo t : List.of(Calendario.Tipo.ULT7, Calendario.Tipo.SEMANA, Calendario.Tipo.BLOQUE,
                Calendario.Tipo.MES, Calendario.Tipo.ULT6M))
            c.de(t).forEach(p -> otros.add(vista(f, p)));
        return new Periodos(c.de(Calendario.Tipo.DIA).stream().map(p -> vista(f, p)).toList(), otros, hora(f));
    }

    public static Optional<Dia> dia(Foto f, LocalDate fecha) {
        Optional<Calendario.Periodo> p = f.calendario().buscar("dia:" + fecha);
        if (p.isEmpty()) return Optional.empty();
        boolean esHoy = fecha.equals(f.hoy());
        LocalTime corte = esHoy ? f.calculadoA().toLocalTime() : null;
        var s = new Indicadores.Seleccion(fecha, fecha, null, corte);
        List<LocalDate> mismos = IntStream.rangeClosed(1, 8).mapToObj(fecha::minusWeeks)
                .filter(d -> !f.festivos().containsKey(d) && !d.isBefore(Calendario.INICIO)).toList();
        var sRef = Indicadores.Seleccion.lista(mismos, corte);
        Kpi taller = Indicadores.kpi(f, Indicadores.taller(), s), ref = Indicadores.kpi(f, Indicadores.taller(), sRef);
        List<GrupoVista> grupos = new ArrayList<>();
        List<String> sinTrabajo = new ArrayList<>();
        for (String g : Indicadores.ORDEN_GRUPOS) {
            List<FilaTec> filas = new ArrayList<>();
            for (TecnicoEst t : deGrupo(f, g)) {
                Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), s);
                if (k.telefonosTotal() == 0 && k.puntos() == 0) {
                    boolean trabaja = f.horarios().de(t.idTec(), fecha).franjaDe(fecha.getDayOfWeek()) != null;
                    if (trabaja && !f.festivos().containsKey(fecha)) sinTrabajo.add(t.nombre());
                    continue;
                }
                filas.add(fila(f, t, k, Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), sRef), Calendario.Tipo.DIA, false));
            }
            if (!filas.isEmpty()) grupos.add(new GrupoVista("grupo:" + g, Indicadores.GRUPOS.get(g), filas,
                    Indicadores.kpi(f, Indicadores.grupo(f, g), s), Indicadores.kpi(f, Indicadores.grupo(f, g), sRef), null));
        }
        List<FilaTec> apoyo = new ArrayList<>();
        for (TecnicoEst t : conPapel(f, Papel.APOYO)) {
            Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), s);
            if (k.telefonosTotal() > 0) apoyo.add(new FilaTec(t.idTec(), t.nombre(), t.papel().name(), k, null, null, null, null, null));
        }
        List<FestivoVista> despues = f.festivosLaborables(fecha.plusDays(1), f.hoy().minusDays(1)).stream()
                .map(d -> new FestivoVista(d, f.festivos().get(d))).toList();
        return Optional.of(new Dia(vista(f, p.get()), esHoy, esHoy ? HM.format(corte) : null, hora(f), ref.diasTrabajados(),
                taller, ref, grupos, apoyo, sinTrabajo, despues, revisar(f)));
    }

    private static Optional<Calendario.Periodo> periodo(Foto f, String id) {
        return f.calendario().buscar(id).filter(p -> p.tipo() != Calendario.Tipo.DIA);
    }

    private static List<GrupoVista> grupos(Foto f, Calendario.Periodo p, boolean conTendencia) {
        var seis = sel(f.calendario().seisMeses());
        List<GrupoVista> out = new ArrayList<>();
        for (String g : Indicadores.ORDEN_GRUPOS) {
            List<FilaTec> filas = new ArrayList<>();
            for (TecnicoEst t : deGrupo(f, g)) {
                Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), sel(p));
                Kpi k6 = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), seis);
                if (k.telefonosTotal() == 0 && k6.telefonosTotal() == 0) continue;
                filas.add(fila(f, t, k, k6, p.tipo(), conTendencia));
            }
            Ambito ag = Indicadores.grupo(f, g);
            out.add(new GrupoVista(ag.id(), ag.nombre(), filas, Indicadores.kpi(f, ag, sel(p)), Indicadores.kpi(f, ag, seis),
                    conTendencia ? Referencias.tendencia(f, ag) : null));
        }
        return out;
    }

    private static List<FilaTec> apoyo(Foto f, Calendario.Periodo p) {
        List<FilaTec> out = new ArrayList<>();
        for (TecnicoEst t : conPapel(f, Papel.APOYO)) {
            Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), sel(p));
            if (k.telefonosTotal() > 0) out.add(new FilaTec(t.idTec(), t.nombre(), t.papel().name(), k, null, null, null, null, null));
        }
        return out;
    }

    public static Optional<Equipo> equipo(Foto f, String periodoId, String agrupacion) {
        Optional<Calendario.Periodo> op = periodo(f, periodoId);
        if (op.isEmpty()) return Optional.empty();
        Calendario.Periodo p = op.get();
        Optional<Calendario.Periodo> ant = f.calendario().anterior(p);
        List<Ambito> tecs = conPapel(f, Papel.REPARACION, Papel.CRISTAL).stream().map(t -> Indicadores.tecnico(f, t.idTec())).toList();
        return Optional.of(new Equipo(vista(f, p), ant.map(a -> vista(f, a)).orElse(null), hora(f),
                Indicadores.kpi(f, Indicadores.taller(), sel(p)),
                ant.map(a -> Indicadores.kpi(f, Indicadores.taller(), sel(a))).orElse(null),
                Indicadores.kpi(f, Indicadores.taller(), sel(f.calendario().seisMeses())),
                Referencias.destacable(f, p), grupos(f, p, true), apoyo(f, p),
                evolucion(f, agrupacion, tecs, List.of(Kpi::puntosPorJornada), null), revisar(f)));
    }

    public static Optional<Productividad> productividad(Foto f, String periodoId, String agrupacion) {
        Optional<Calendario.Periodo> op = periodo(f, periodoId);
        if (op.isEmpty()) return Optional.empty();
        Calendario.Periodo p = op.get();
        Optional<Calendario.Periodo> ant = f.calendario().anterior(p);
        List<Composicion.Barra> barras = new ArrayList<>();
        for (String g : Indicadores.ORDEN_GRUPOS) {
            for (TecnicoEst t : deGrupo(f, g)) {
                if (!t.papel().cuentaEnRitmo()) continue;
                Composicion.Barra b = Composicion.de(f, Indicadores.tecnico(f, t.idTec()), sel(p), false);
                if (b.total() > 0) barras.add(b);
            }
            barras.add(Composicion.de(f, Indicadores.grupo(f, g), sel(p), true));
        }
        List<FilaHorasExtra> extra = new ArrayList<>();
        for (TecnicoEst t : f.tecnicos().values()) {
            if (t.papel() == Papel.NO_CUENTA) continue;
            Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), sel(p));
            if (k.horasExtra() > 0) extra.add(new FilaHorasExtra(t.idTec(), t.nombre(), t.papel() == Papel.APOYO, k));
        }
        extra.sort(Comparator.comparingDouble((FilaHorasExtra x) -> x.kpi().horasExtra()).reversed());
        Ambito taller = Indicadores.taller();
        return Optional.of(new Productividad(vista(f, p), ant.map(a -> vista(f, a)).orElse(null), hora(f),
                Indicadores.kpi(f, taller, sel(p)), ant.map(a -> Indicadores.kpi(f, taller, sel(a))).orElse(null),
                Indicadores.kpi(f, taller, sel(f.calendario().seisMeses())), grupos(f, p, false), barras, extra,
                RitmoDelDia.calcular(f),
                evolucion(f, agrupacion, List.of(taller, taller), List.of(Kpi::puntosPorJornada, Kpi::telPorJornada),
                        List.of("Puntos por jornada", "Teléfonos por jornada")),
                revisar(f)));
    }

    public static Metodo metodo(Foto f) {
        List<FilaObjetivo> obj = new ArrayList<>();
        for (String g : Indicadores.ORDEN_GRUPOS)
            for (TecnicoEst t : deGrupo(f, g))
                obj.add(new FilaObjetivo(t.idTec(), t.nombre(), g, t.papel().name(), ov(Referencias.objetivo(f, t.idTec()))));
        String ultimo = f.porDia().isEmpty() ? null : f.porDia().lastEntry().getValue().stream()
                .map(Evento::cierre).max(Comparator.naturalOrder()).map(DMYHM::format).orElse(null);
        List<FestivoVista> prox = f.festivos().keySet().stream().filter(d -> d.isAfter(f.hoy())).sorted().limit(14)
                .map(d -> new FestivoVista(d, f.festivos().get(d))).toList();
        return new Metodo(hora(f), Calendario.INICIO, ultimo, Controles.calcular(f), obj, Calibracion.calcular(f),
                Anotacion.calcular(f), prox);
    }
}
```

- [ ] **Step 6: Escribir el controlador**

`est/EstadisticasController.java`:

```java
package com.reparaciones.servidor.estadisticas;

import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDate;

/** Estadísticas › Rendimiento (spec §6.1). Solo ADMIN, comprobado aquí (spec D3). */
@RestController
@RequestMapping("/api/estadisticas")
@PreAuthorize("hasRole('ADMIN')")
public class EstadisticasController {

    static final String MSG_DIA = "Ese día no está entre los últimos días con trabajo.";
    static final String MSG_PERIODO = "Ese periodo no existe.";

    private final EstadisticasService servicio;

    public EstadisticasController(EstadisticasService servicio) { this.servicio = servicio; }

    private static void agrupacionValida(String a) {
        if (!a.equals("semana") && !a.equals("bloque") && !a.equals("mes"))
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Agrupación desconocida: " + a);
    }

    @GetMapping("/periodos")
    public Vistas.Periodos periodos() { return Vistas.periodos(servicio.foto()); }

    @GetMapping("/dia")
    @ApiResponses({@ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "404", content = @Content)})
    public Vistas.Dia dia(@RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fecha) {
        Foto f = servicio.foto();
        return Vistas.dia(f, fecha == null ? f.hoy() : fecha)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, MSG_DIA));
    }

    @GetMapping("/equipo")
    @ApiResponses({@ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "400", content = @Content),
            @ApiResponse(responseCode = "404", content = @Content)})
    public Vistas.Equipo equipo(@RequestParam String periodo, @RequestParam(defaultValue = "semana") String agrupacion) {
        agrupacionValida(agrupacion);
        return Vistas.equipo(servicio.foto(), periodo, agrupacion)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, MSG_PERIODO));
    }

    @GetMapping("/productividad")
    @ApiResponses({@ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "400", content = @Content),
            @ApiResponse(responseCode = "404", content = @Content)})
    public Vistas.Productividad productividad(@RequestParam String periodo, @RequestParam(defaultValue = "semana") String agrupacion) {
        agrupacionValida(agrupacion);
        return Vistas.productividad(servicio.foto(), periodo, agrupacion)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, MSG_PERIODO));
    }

    @GetMapping("/metodo")
    public Vistas.Metodo metodo() { return Vistas.metodo(servicio.foto()); }
}
```

- [ ] **Step 7a: Nombres únicos en el contrato**

Springdoc nombra cada esquema por el nombre corto de la clase, y aquí hay varios repetidos (`Fila`, `Resultado`, `Control`…): chocarían entre sí o con esquemas que ya existen. Poner `@Schema(name = "…")` (`io.swagger.v3.oas.annotations.media.Schema`) en cada record que sale por la API:

| Record | `@Schema(name = …)` |
|---|---|
| `Kpi` | `KpiEstadisticas` |
| `Referencias.Frase` | `FraseDestacable` |
| `Composicion.Barra` | `BarraPuntos` |
| `Controles.Control` | `ControlDatos` |
| `RitmoDelDia.Franja`, `.Fila`, `.Mes`, `.UltimaHora`, `.Resultado` | `FranjaRitmo`, `FilaRitmo`, `MesRitmo`, `UltimaHoraRitmo`, `RitmoDia` |
| `Calibracion.Fila` | `FilaCalibracion` |
| `Anotacion.Fila` | `FilaAnotacion` |
| `Vistas.FestivoVista`, `PeriodoVista`, `ObjetivoVista`, `FilaTec`, `GrupoVista`, `Serie`, `Evolucion` | `EstFestivo`, `EstPeriodo`, `EstObjetivo`, `EstFilaTecnico`, `EstGrupo`, `EstSerie`, `EstEvolucion` |
| `Vistas.Periodos`, `Dia`, `Equipo`, `FilaHorasExtra`, `Productividad`, `FilaObjetivo`, `Metodo` | `EstPeriodos`, `EstDia`, `EstEquipo`, `EstHorasExtra`, `EstProductividad`, `EstFilaObjetivo`, `EstMetodo` |

Los campos que pueden ir a null (`Double` de `Kpi`, `objetivo`, `color`, `cumple`, `tendencia`, `referencia`, `anterior`, `tallerAnterior`, `hasta`, `nombre` de `Frase`, `ultimoCierre`, y los `Double`/`String`/`Integer` de ritmo, calibración y anotación): `@Schema(nullable = true)` en el componente, como hace `UsuarioVista`.

- [ ] **Step 7: El contrato OpenAPI**

En `OpenApiContractTest`, una prueba nueva con el mismo patrón que la de la 1.10.0 (`elContratoPublicaElHorario`). Además de las rutas, comprueba que están los nombres de la tabla anterior (`components.schemas` tiene `EstEquipo`, `KpiEstadisticas`, `FilaRitmo`, `FilaCalibracion` y `FilaAnotacion`):

```java
    /** 1.15.0: Estadísticas, subproyecto 1. */
    @Test void elContratoPublicaLasEstadisticas() throws Exception {
        String token = jwtUtil.generateToken(new UsuarioPrincipal(1, "admin", "", "ADMIN", null));
        var res = mvc.perform(get("/v3/api-docs").header("Authorization", "Bearer " + token)).andReturn().getResponse();
        assertEquals(200, res.getStatus());
        JsonNode paths = JSON.readTree(res.getContentAsString()).get("paths");
        for (String p : List.of("/api/estadisticas/periodos", "/api/estadisticas/dia", "/api/estadisticas/equipo",
                "/api/estadisticas/productividad", "/api/estadisticas/metodo"))
            assertTrue(paths.path(p).has("get"), "falta GET " + p);
        JsonNode esquemas = JSON.readTree(res.getContentAsString()).path("components").path("schemas");
        for (String s : List.of("EstPeriodos", "EstDia", "EstEquipo", "EstProductividad", "EstMetodo", "KpiEstadisticas",
                "FilaRitmo", "FilaCalibracion", "FilaAnotacion", "ControlDatos", "BarraPuntos", "RitmoDia"))
            assertTrue(esquemas.has(s), "falta el esquema " + s);
    }
```

(Si el constructor de `UsuarioPrincipal` de 5 argumentos no existe ya, usar el mismo que use la prueba vecina.)

- [ ] **Step 8: Comprobar que pasa**

Run: `mvn -q test -Dtest='VistasTest,RendimientoEstadisticasTest,RolesEstadisticasTest,OpenApiContractTest' 2>&1 | tail -20`
Expected: verde. Si `RendimientoEstadisticasTest` pasa de los límites, **no subirlos**: mirar qué se recalcula de más (por ejemplo, el kpi de 6 meses de cada técnico se pide en `fila`, `objetivo` y `destacable`; memorizarlo en la foto con la clave `"k6:" + idTec`) y, si aun así no llega, avisar a Imad (opción C de la spec).

- [ ] **Step 9: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/estadisticas src/test/java/com/reparaciones/servidor
git commit -m "feat(estadisticas): API de Estadisticas solo para ADMIN (periodos, dia, equipo, productividad y metodo) con prueba de rendimiento"
```

---

### Task 12: Valores con tres decimales, papel en Usuarios, avisar a la foto y retirar lo viejo

**Files:**
- Modify: `controller/DificultadController.java`, `src/test/.../controller/DificultadControllerTest.java`
- Modify: `administracion/UsuarioVista.java`, `administracion/UsuariosDAO.java`, `administracion/UsuariosController.java` y sus pruebas (`UsuariosControllerTest`, y cualquiera que haga `new UsuarioVista(`)
- Modify: `administracion/HorarioController.java` (1.10.0) y su prueba
- Modify: `controller/UsuarioController.java`, `dao/UsuarioDAO.java`, `controller/ReparacionController.java`, `dao/ReparacionDAO.java`, `util/Jornada.java`, `src/test/resources/autorizacion-1.3.1.txt`, `docs/api_contract.md`
- Delete: `util/PuntosCalculo.java`, `model/PuntoEstadisticaPuntos.java`, `src/test/.../util/PuntosCalculoTest.java`, `src/test/.../dao/ReparacionDAOEstadisticasPuntosTest.java`, `src/test/.../controller/UsuarioControllerExclusionTest.java`
- Test: `src/test/java/com/reparaciones/servidor/administracion/PapelEstadisticaTest.java`, `OpenApiContractTest`

**Interfaces:**
- Consumes: `EstadisticasService.invalidar()`, `Papel` (Tareas 2 y 10).
- Produces:
  - `UsuarioVista.papelEstadistica : String | null`, que sustituye a `esEstadistica`;
  - `PUT /api/usuarios/{idUsu}/papel-estadistica` con cuerpo `{ "papel": "REPARACION" }`: 204, 404 (no existe) o 422 (sin rol Técnico o papel no válido), con Log `PAPEL_ESTADISTICA`;
  - `UsuariosDAO.papel(int idTec) : String` y `UsuariosDAO.cambiarPapel(int idTec, Papel)`.

- [ ] **Step 1: Pruebas que fallan (papel y valores)**

`src/test/java/com/reparaciones/servidor/administracion/PapelEstadisticaTest.java`. Construir el controlador igual que `UsuariosControllerTest` (mismos mocks), más un `mock(EstadisticasService.class)` como último argumento:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.ReparacionDAO;
import com.reparaciones.servidor.dao.UsuarioDAO;
import com.reparaciones.servidor.estadisticas.EstadisticasService;
import com.reparaciones.servidor.estadisticas.Papel;
import com.reparaciones.servidor.idempotencia.RegistroIdempotencia;
import com.reparaciones.servidor.security.EstadoUsuarioService;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.web.server.ResponseStatusException;

import java.util.Optional;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/** Papel en estadísticas desde Gestión › Usuarios (spec §4.6 y §6.1). */
class PapelEstadisticaTest {

    final UsuariosDAO dao = mock(UsuariosDAO.class);
    final LogDAO logDao = mock(LogDAO.class);
    final EstadisticasService est = mock(EstadisticasService.class);
    final UsuariosController ctl = new UsuariosController(dao, mock(UsuarioDAO.class), mock(ReparacionDAO.class), logDao,
            mock(RegistroIdempotencia.class), mock(EstadoUsuarioService.class), mock(PasswordEncoder.class),
            mock(HorarioDAO.class), est);
    final UsuarioPrincipal admin = new UsuarioPrincipal(1, "admin", "", Set.of(Rol.ADMIN), null, 0);

    @Test void cambiaElPapelLoApuntaYAvisaALasEstadisticas() {
        when(dao.estado(11)).thenReturn(Optional.of(new UsuariosDAO.Estado(11, "Persona A", Set.of(Rol.TECNICO), true, 21)));
        when(dao.papel(21)).thenReturn("REPARACION");
        ctl.cambiarPapel(11, new UsuariosController.PapelRequest("POSVENTA"), admin);
        verify(dao).cambiarPapel(21, Papel.POSVENTA);
        verify(est).invalidar();
        verify(logDao).insertar(1, "PAPEL_ESTADISTICA", "ID_USU: 11, NOMBRE: Persona A, ANTES: REPARACION, DESPUES: POSVENTA");
    }

    @Test void sinRolTecnicoOPapelRaroEs422() {
        when(dao.estado(12)).thenReturn(Optional.of(new UsuariosDAO.Estado(12, "Persona B", Set.of(Rol.LOGISTICA), true, null)));
        var e1 = assertThrows(ResponseStatusException.class, () -> ctl.cambiarPapel(12, new UsuariosController.PapelRequest("APOYO"), admin));
        assertEquals(422, e1.getStatusCode().value());
        when(dao.estado(11)).thenReturn(Optional.of(new UsuariosDAO.Estado(11, "Persona A", Set.of(Rol.TECNICO), true, 21)));
        var e2 = assertThrows(ResponseStatusException.class, () -> ctl.cambiarPapel(11, new UsuariosController.PapelRequest("JEFE"), admin));
        assertEquals(422, e2.getStatusCode().value());
        verify(dao, never()).cambiarPapel(anyInt(), any());
    }

    @Test void elMismoPapelNoEscribeNada() {
        when(dao.estado(11)).thenReturn(Optional.of(new UsuariosDAO.Estado(11, "Persona A", Set.of(Rol.TECNICO), true, 21)));
        when(dao.papel(21)).thenReturn("CRISTAL");
        ctl.cambiarPapel(11, new UsuariosController.PapelRequest("CRISTAL"), admin);
        verify(dao, never()).cambiarPapel(anyInt(), any());
        verifyNoInteractions(logDao, est);
    }
}
```

> Si la forma real de `ValidacionUsuarios.regla(…)` devuelve otra excepción que el `RestExceptionHandler` convierte en 422, ajustar los `assertThrows` a esa excepción (mirar `UsuariosControllerTest`, que ya prueba los 422).

En `DificultadControllerTest`:
- el controlador se construye con un tercer argumento `mock(EstadisticasService.class)` (campo `est`);
- añadir:

```java
    @Test void putConservaTresDecimalesYAvisaALasEstadisticas() {
        when(dao.getValores()).thenReturn(Map.of("glass", 0.5));
        when(dao.actualizar("glass", 0.625)).thenReturn(1);
        ctl.actualizarValores(List.of(new ValorDificultad("glass", 0.625)), admin);
        verify(logDao).insertar(eq(1), eq("EDITAR_PUNTOS"), contains("glass: 0,5 -> 0,625"));
        verify(est).invalidar();
    }

    @Test void sinCambiosNoAvisa() {
        when(dao.getValores()).thenReturn(Map.of("glass", 0.625));
        ctl.actualizarValores(List.of(new ValorDificultad("glass", 0.625)), admin);
        verifyNoInteractions(est);
    }
```

Run: `mvn -q test -Dtest='PapelEstadisticaTest,DificultadControllerTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR (constructores y métodos nuevos).

- [ ] **Step 2: Valores con tres decimales**

`DificultadController`:
- constructor `DificultadController(DificultadPuntosDAO dao, LogDAO logDao, EstadisticasService estadisticas)` (campo `private final EstadisticasService estadisticas;`);
- al final de `actualizarValores`, dentro del `if (detalle.length() > 0)`, después del `logDao.insertar(...)`, añadir `estadisticas.invalidar();`;
- en `formatear`, `setScale(3, …)` en vez de `setScale(2, …)` (sigue quitando los ceros de la derecha: «0,625», «0,25», «2,0»);
- comentario de la clase: «Valores de dificultad de las estadísticas (valoración v7, spec 2026-12-15-estadisticas-base §5.4): tareas y parámetros de la combinación, con tres decimales».

- [ ] **Step 3: Papel en Usuarios**

`UsuarioVista.java` (la de la 1.10.0, con `esEstadistica` cambiado):

```java
/** Una persona en Gestión › Usuarios (1.4.0): sus roles marcados (ADMIN sin la LOGISTICA que incluye) y, si tiene ficha
 *  de técnico, su marca de glass y su papel en estadísticas (1.15.0). Desde la 1.10.0, si hoy tiene un horario propio,
 *  desde cuándo y sus días. */
public record UsuarioVista(int idUsu, String nombre, String nombreUsuario, List<String> roles, boolean activo,
                           @Schema(nullable = true) Integer idTec,
                           @Schema(nullable = true) Boolean esGlass,
                           @Schema(nullable = true, allowableValues = {"REPARACION", "CRISTAL", "POSVENTA", "APOYO", "NO_CUENTA"})
                           String papelEstadistica,
                           @Schema(nullable = true) java.time.LocalDate horarioDesde,
                           @Schema(nullable = true) List<DiaHorario> horarioDias) {

    public UsuarioVista conHorario(java.time.LocalDate desde, List<DiaHorario> dias) {
        return new UsuarioVista(idUsu, nombre, nombreUsuario, roles, activo, idTec, esGlass, papelEstadistica, desde, dias);
    }
}
```

`UsuariosDAO`:
- en `SELECT_VISTA`, `t.ES_ESTADISTICA` → `t.PAPEL_ESTADISTICA`;
- en `listar()`, el octavo argumento → `idTec == null ? null : rs.getString("PAPEL_ESTADISTICA")`;
- añadir:

```java
    public String papel(int idTec) {
        return jdbc.queryForObject("SELECT PAPEL_ESTADISTICA FROM Tecnico WHERE ID_TEC = ?", String.class, idTec);
    }

    public void cambiarPapel(int idTec, com.reparaciones.servidor.estadisticas.Papel papel) {
        jdbc.update("UPDATE Tecnico SET PAPEL_ESTADISTICA = ? WHERE ID_TEC = ?", papel.name(), idTec);
    }
```

`UsuariosController`:
- `EstadisticasService estadisticas` como último parámetro del constructor (campo nuevo);
- `public record PapelRequest(String papel) {}` junto a los otros records;
- añadir:

```java
    static final String MSG_PAPEL_SIN_TECNICO = "Solo las personas con el rol Técnico tienen papel en las estadísticas.";
    static final String MSG_PAPEL_NO_VALIDO = "Papel no válido.";

    @PutMapping("/{idUsu}/papel-estadistica")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({
        @ApiResponse(responseCode = "204", content = @Content),
        @ApiResponse(responseCode = "404", content = @Content),
        @ApiResponse(responseCode = "422", content = @Content)
    })
    public void cambiarPapel(@PathVariable int idUsu, @RequestBody PapelRequest req,
                             @AuthenticationPrincipal UsuarioPrincipal principal) {
        UsuariosDAO.Estado e = exigir(idUsu);
        if (e.idTec() == null) throw ValidacionUsuarios.regla(MSG_PAPEL_SIN_TECNICO);
        Papel nuevo;
        try {
            nuevo = Papel.valueOf(req.papel());
        } catch (RuntimeException x) {
            throw ValidacionUsuarios.regla(MSG_PAPEL_NO_VALIDO);
        }
        String antes = dao.papel(e.idTec());
        if (nuevo.name().equals(antes)) return;
        dao.cambiarPapel(e.idTec(), nuevo);
        estadisticas.invalidar();
        logDao.insertar(principal.getIdUsu(), "PAPEL_ESTADISTICA", "ID_USU: " + idUsu + ", NOMBRE: " + e.nombre()
                + ", ANTES: " + antes + ", DESPUES: " + nuevo.name());
    }
```

(con `import com.reparaciones.servidor.estadisticas.EstadisticasService;` y `import com.reparaciones.servidor.estadisticas.Papel;`).

Arreglar los `new UsuarioVista(` y los `new UsuariosController(` de las pruebas: `grep -rn "new UsuarioVista(\|new UsuariosController(" src/test`. En `RolesUsuariosTest` y en las demás `@SpringBootTest` que monten este controlador no hace falta nada: el servicio es un bean.

- [ ] **Step 4: El horario también avisa a la foto**

En `administracion/HorarioController.java` (1.10.0):
- añadir `EstadisticasService estadisticas` como último parámetro del constructor;
- llamar a `estadisticas.invalidar()` después de guardar y después de borrar un periodo (en los dos métodos, justo después de la escritura en `horarioDao`);
- en su prueba, pasar `mock(EstadisticasService.class)` y comprobar en la prueba de guardar que se llama a `invalidar()`.

- [ ] **Step 5: Retirar lo viejo**

1. `ReparacionController`: borrar `getEstadisticasPuntos` y, si el campo `dificultadDao` ya no se usa, el campo y su parámetro del constructor. Arreglar los `new ReparacionController(` de las pruebas: `grep -rn "new ReparacionController(" src/test`.
2. `ReparacionDAO`:
   - borrar `getEstadisticasPuntos` y sus `import` (`PuntosCalculo`, `PuntoEstadisticaPuntos`);
   - si `inicioPeriodo` y `formatearPeriodo` ya no los usa nadie (`grep -rn "inicioPeriodo\|formatearPeriodo" src/main`), borrarlos también.
3. Borrar `util/PuntosCalculo.java`, `model/PuntoEstadisticaPuntos.java`, `PuntosCalculoTest.java` y `ReparacionDAOEstadisticasPuntosTest.java`.
4. `Jornada`: `grep -rn "enJornada\|MARGEN_ENTRADA\|MARGEN_SALIDA" src/main`.
   - Si solo quedan en `Jornada.java`, borrar `enJornada`, `MARGEN_ENTRADA` y `MARGEN_SALIDA`, y sus pruebas en `JornadaTest`.
   - `MADRID`, `ENTRADA`, `SALIDA` y `aMadrid` se quedan (los usan `Horario.TALLER` y `EstadisticasDAO`).
   - Actualizar el comentario de la clase: ya no decide nada de Estadísticas.
5. `UsuarioController` y `UsuarioDAO`: borrar `excluirEstadisticas` e `incluirEstadisticas`. Borrar `UsuarioControllerExclusionTest.java`.
6. `src/test/resources/autorizacion-1.3.1.txt`: borrar las dos líneas de `UsuarioController#excluirEstadisticas` y `#incluirEstadisticas` (las rutas ya no existen; `EquivalenciaAutorizacionTest` fallaría con «ya no existe»).
7. `docs/api_contract.md`:
   - quitar `GET /api/reparaciones/estadisticas/puntos` y los dos PATCH de excluir e incluir;
   - añadir los cinco `GET /api/estadisticas/…` (solo ADMIN) y el `PUT /api/usuarios/{idUsu}/papel-estadistica`;
   - en `GET /api/usuarios`, `papelEstadistica` en vez de `esEstadistica`.

- [ ] **Step 6: Contrato**

En `OpenApiContractTest`, en la prueba de la Tarea 11, añadir:

```java
        assertTrue(paths.path("/api/usuarios/{idUsu}/papel-estadistica").has("put"), "falta PUT …/papel-estadistica");
        assertFalse(paths.has("/api/reparaciones/estadisticas/puntos"), "sigue el endpoint de puntos antiguo");
        assertFalse(paths.has("/api/usuarios/tecnicos/{idTec}/excluir-estadisticas"), "sigue excluir-estadisticas");
        JsonNode vista = JSON.readTree(res.getContentAsString()).path("components").path("schemas").path("UsuarioVista").path("properties");
        assertTrue(vista.has("papelEstadistica"));
        assertFalse(vista.has("esEstadistica"));
```

- [ ] **Step 7: Suite completa**

Run: `mvn -q test 2>&1 | tail -15`
Expected: verde. Comparar el número de pruebas con el de la Tarea 0: suben las nuevas y bajan las borradas.

- [ ] **Step 8: Commit**

```bash
git add -A src docs
git commit -m "feat(estadisticas): valores con tres decimales, papel en estadisticas en Usuarios, la foto se entera de los cambios; fuera el endpoint de puntos antiguo y excluir/incluir"
```

---

### Task 13: Web — contrato, tipos, formato y hooks

Todo lo de la web se hace en `C:\Users\dev\Documents\wt\web-estadisticas-base`. Las rutas de abajo son relativas a esa carpeta.

**Files:**
- Modify: `api/openapi.json`, `src/shared/api/schema.d.ts` (generados), `src/shared/api/client.ts`
- Modify (fixtures que marque el `typecheck`, por `esEstadistica` → `papelEstadistica`): `src/modules/gestion/api.test.tsx`, `src/modules/gestion/logs/LogsPage.test.tsx`, `src/modules/gestion/usuarios/UsuariosPage.test.tsx`, `src/modules/gestion/usuarios/columnas.test.tsx`, `src/modules/gestion/usuarios/validacion.test.ts`, y los que añadiera la 1.10.0
- Create: `src/modules/estadisticas/formato.ts`, `src/modules/estadisticas/api.ts`, `src/modules/estadisticas/test/datos.ts`
- Test: `src/modules/estadisticas/formato.test.ts`

**Interfaces:**
- Consumes: el contrato de las Tareas 11 y 12.
- Produces:
  - tipos en `client.ts`: `KpiEst`, `EstPeriodo`, `EstPeriodos`, `EstFilaTecnico`, `EstGrupo`, `EstEvolucion`, `EstDia`, `EstEquipo`, `EstProductividad`, `EstMetodo`, `ControlDatos`, `BarraPuntos`, `RitmoDia`, `FraseDestacable`, `ValorDificultad`;
  - `formato.ts`: `fmt(v, d=1)`, `fmtPct(v, d=0)` («+33 %», «−27 %»), `ritmo(k, minJornadas, campo='puntosPorJornada', d=1)` (guion por debajo del mínimo), `telefonosConExtra(k)` («34 (5)»), `fechaLarga(iso)` («martes 15 de diciembre»), `mayus(s)`, `diaSemana(iso)`, `losMismos(iso, n, hasta?)`, `haceCuanto(iso, hoyIso)`, `avisoPeriodo(p)`, `NOMBRE_PAPEL: Record<string, string>`;
  - `api.ts`: `CLAVE_ESTADISTICAS`, `type Agrupacion = 'semana' | 'bloque' | 'mes'`, `usePeriodos()`, `useDia(fecha?)`, `useEquipo(periodo, agrupacion)`, `useProductividad(periodo, agrupacion)`, `useMetodo()`, `useValores()`, `useGuardarValores()`;
  - `test/datos.ts`: `kpi(parcial)`, `periodo(parcial)`, `fila(parcial)`.

- [ ] **Step 1: Regenerar el contrato y los tipos**

```bash
cd /c/Users/dev/Documents/wt/servidor-estadisticas-base && mvn -q test -Dtest=OpenApiContractTest
cp target/openapi.json /c/Users/dev/Documents/wt/web-estadisticas-base/api/openapi.json
cd /c/Users/dev/Documents/wt/web-estadisticas-base && npm run api:types:offline
grep -n "EstEquipo: {\|KpiEstadisticas: {\|papelEstadistica" src/shared/api/schema.d.ts | head
```
Expected: salen los tres.

En `src/shared/api/client.ts`, junto a `UsuarioVista`:

```ts
// Estadísticas › Rendimiento (1.15.0)
export type KpiEst = components['schemas']['KpiEstadisticas']
export type EstPeriodo = components['schemas']['EstPeriodo']
export type EstPeriodos = components['schemas']['EstPeriodos']
export type EstFilaTecnico = components['schemas']['EstFilaTecnico']
export type EstGrupo = components['schemas']['EstGrupo']
export type EstEvolucion = components['schemas']['EstEvolucion']
export type EstDia = components['schemas']['EstDia']
export type EstEquipo = components['schemas']['EstEquipo']
export type EstProductividad = components['schemas']['EstProductividad']
export type EstMetodo = components['schemas']['EstMetodo']
export type ControlDatos = components['schemas']['ControlDatos']
export type BarraPuntos = components['schemas']['BarraPuntos']
export type RitmoDia = components['schemas']['RitmoDia']
export type FraseDestacable = components['schemas']['FraseDestacable']
export type ValorDificultad = components['schemas']['ValorDificultad']
```

(Si `ValorDificultad` ya estaba exportado, no repetirlo.)

- [ ] **Step 2: Arreglar los fixtures**

Run: `npm run typecheck 2>&1 | grep -E "error TS" | head -20`
Expected: errores por `esEstadistica`. En cada `UsuarioVista` de prueba, cambiar `esEstadistica: true` → `papelEstadistica: 'REPARACION'` y `esEstadistica: null` → `papelEstadistica: null`. `src/modules/taller/test/fabrica.ts` es un `Tecnico`, no una `UsuarioVista`: no se toca. Volver a correr hasta que no quede ninguno.

- [ ] **Step 3: Pruebas de `formato.ts`**

`src/modules/estadisticas/formato.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { kpi, periodo } from './test/datos'
import { avisoPeriodo, fechaLarga, fmt, fmtPct, haceCuanto, losMismos, ritmo, telefonosConExtra } from './formato'

describe('formato de Estadísticas (1.15.0)', () => {
  it('números en castellano y guion para lo que no hay', () => {
    expect(fmt(15.14)).toBe('15,1')
    expect(fmt(1.5, 2)).toBe('1,50')
    expect(fmt(null)).toBe('–')
    expect(fmt(Number.NaN)).toBe('–')
    expect(fmtPct(33.3)).toBe('+33 %')
    expect(fmtPct(-27)).toBe('−27 %')
  })
  it('el ritmo lleva guion por debajo del volumen mínimo', () => {
    expect(ritmo(kpi({ jornadas: 1.5, puntosPorJornada: 15 }), 2)).toBe('–')
    expect(ritmo(kpi({ jornadas: 2, puntosPorJornada: 15 }), 2)).toBe('15,0')
  })
  it('teléfonos con los de horas extra entre paréntesis', () => {
    expect(telefonosConExtra(kpi({ telefonosTotal: 34, telefonosExtra: 5 }))).toBe('34 (5)')
    expect(telefonosConExtra(kpi({ telefonosTotal: 34, telefonosExtra: 0 }))).toBe('34')
  })
  it('fechas y días de la semana', () => {
    expect(fechaLarga('2026-12-15')).toBe('martes 15 de diciembre')
    expect(losMismos('2026-12-15', 7)).toBe('los 7 martes anteriores')
    expect(losMismos('2026-12-15', 1, '12:40')).toBe('el martes anterior hasta las 12:40')
    expect(haceCuanto('2026-12-14', '2026-12-15')).toBe('ayer')
    expect(haceCuanto('2026-12-11', '2026-12-15')).toBe('hace 4 días')
  })
  it('aviso de festivo, en curso o incompleto', () => {
    expect(avisoPeriodo(periodo({ festivos: [{ fecha: '2026-12-08', nombre: 'Inmaculada Concepcion' }], laborables: 4 })))
      .toBe('Este periodo incluye un festivo (martes 8 de diciembre, Inmaculada Concepcion): 4 días laborables.')
    expect(avisoPeriodo(periodo({ enCurso: true, tipo: 'semana' }))).toBe('Este periodo está en curso.')
    expect(avisoPeriodo(periodo({ enCurso: true, tipo: 'ult6m' }))).toBeNull()
    expect(avisoPeriodo(periodo({}))).toBeNull()
  })
})
```

- [ ] **Step 4: Escribir los datos de prueba, `formato.ts` y `api.ts`**

`src/modules/estadisticas/test/datos.ts`:

```ts
import type { EstFilaTecnico, EstPeriodo, KpiEst } from '@/shared/api/client'

/** Datos inventados para las pruebas de Estadísticas. */
export function kpi(p: Partial<KpiEst> = {}): KpiEst {
  return {
    telefonos: 0, telefonosTotal: 0, telefonosSoloExtra: 0, telefonosExtra: 0, telefonosApoyo: 0, jornadas: 0, horasOrdinarias: 0,
    puntos: 0, puntosExtra: 0, horasExtra: 0, tecnicosConExtra: 0, diasTrabajados: 0, diasConTrabajo: 0, diasConExtra: 0,
    telPorJornada: null, puntosPorTelefono: null, puntosPorJornada: null, puntosPorHora: null, puntosPorHoraExtra: null, pctPuntosExtra: null,
    ...p,
  }
}

export function periodo(p: Partial<EstPeriodo> = {}): EstPeriodo {
  return {
    id: 'semana:2026-12-07', tipo: 'semana', etiqueta: 'Semana del 7-dic al 13-dic', desde: '2026-12-07', hasta: '2026-12-13',
    enCurso: false, incompleto: false, festivos: [], laborables: 5, minJornadas: 2, ...p,
  }
}

export function fila(p: Partial<EstFilaTecnico> = {}): EstFilaTecnico {
  return { idTec: 1, nombre: 'Técnico A', papel: 'REPARACION', kpi: kpi(), referencia: null, objetivo: null, color: null, cumple: null,
    tendencia: null, ...p }
}
```

> Si el `typecheck` dice que algún campo nulo es `undefined` y no `null` en `schema.d.ts`, falta su `@Schema(nullable = true)` en el servidor (Tarea 11, Step 7a): arreglarlo allí y regenerar, no aquí.

`src/modules/estadisticas/formato.ts`:

```ts
import type { EstPeriodo, KpiEst } from '@/shared/api/client'

/** Formato de cifras y textos de Estadísticas (1.15.0): los del programa externo «Calidad del taller». */

export function fmt(v: number | null | undefined, d = 1): string {
  if (v == null || Number.isNaN(v)) return '–'
  return v.toLocaleString('es-ES', { minimumFractionDigits: d, maximumFractionDigits: d })
}

export function fmtPct(v: number | null | undefined, d = 0): string {
  if (v == null || Number.isNaN(v)) return '–'
  const s = fmt(Math.abs(v), d)
  return `${v > 0 ? '+' : v < 0 ? '−' : ''}${s} %`
}

/** Puntos (o teléfonos) por jornada, con guion por debajo del volumen mínimo del periodo (spec §5.6). */
export function ritmo(k: KpiEst | null | undefined, minJornadas: number, campo: 'puntosPorJornada' | 'telPorJornada' = 'puntosPorJornada', d = 1): string {
  if (!k || k.jornadas < minJornadas) return '–'
  return fmt(k[campo], d)
}

export function telefonosConExtra(k: KpiEst | null | undefined): string {
  if (!k) return '–'
  return k.telefonosExtra ? `${fmt(k.telefonosTotal, 0)} (${fmt(k.telefonosExtra, 0)})` : fmt(k.telefonosTotal, 0)
}

export function puntosConExtra(k: KpiEst | null | undefined): string {
  if (!k) return '–'
  return k.puntosExtra ? `${fmt(k.puntos, 0)} (${fmt(k.puntosExtra, 0)})` : fmt(k.puntos, 0)
}

const DIAS = ['domingo', 'lunes', 'martes', 'miércoles', 'jueves', 'viernes', 'sábado']
const DIAS_PL = ['domingos', 'lunes', 'martes', 'miércoles', 'jueves', 'viernes', 'sábados']
const MESES = ['enero', 'febrero', 'marzo', 'abril', 'mayo', 'junio', 'julio', 'agosto', 'septiembre', 'octubre', 'noviembre', 'diciembre']

export const diaSemana = (iso: string) => new Date(`${iso}T12:00:00`).getDay()
export const mayus = (s: string) => s.charAt(0).toUpperCase() + s.slice(1)

export function fechaLarga(iso: string): string {
  const d = new Date(`${iso}T12:00:00`)
  return `${DIAS[d.getDay()]} ${d.getDate()} de ${MESES[d.getMonth()]}`
}

export const diasPlural = (iso: string) => DIAS_PL[diaSemana(iso)]

export function losMismos(iso: string, n: number, hasta?: string | null): string {
  const w = diaSemana(iso)
  const base = n === 1 ? `el ${DIAS[w]} anterior` : `los ${n} ${DIAS_PL[w]} anteriores`
  return hasta ? `${base} hasta las ${hasta}` : base
}

export function haceCuanto(iso: string, hoyIso: string): string {
  const dias = Math.round((new Date(`${hoyIso}T12:00:00`).getTime() - new Date(`${iso}T12:00:00`).getTime()) / 86_400_000)
  return dias <= 0 ? 'hoy' : dias === 1 ? 'ayer' : `hace ${dias} días`
}

/** El aviso de encima de las tarjetas (spec §4.1 y §5.6): festivos, periodo en curso o anterior al ERP. */
export function avisoPeriodo(p: EstPeriodo): string | null {
  const partes: string[] = []
  if (p.festivos.length) {
    const lista = p.festivos.map((f) => `${fechaLarga(f.fecha)}, ${f.nombre}`).join('; ')
    partes.push(`incluye ${p.festivos.length === 1 ? 'un festivo' : `${p.festivos.length} festivos`} (${lista}): ${p.laborables} días laborables`)
  }
  if (p.enCurso && p.tipo !== 'ult6m' && p.tipo !== 'dia') partes.push('está en curso')
  if (p.incompleto) partes.push('empieza antes del 11/06/2026, cuando arranca el ERP')
  return partes.length ? `Este periodo ${partes.join(' y ')}.` : null
}

export const NOMBRE_PAPEL: Record<string, string> = {
  REPARACION: 'Reparación', CRISTAL: 'Línea de cristal', POSVENTA: 'Posventa', APOYO: 'Apoyo', NO_CUENTA: 'No cuenta',
}
```

`src/modules/estadisticas/api.ts`:

```ts
import { keepPreviousData, useMutation, useQuery, useQueryClient } from '@tanstack/react-query'
import { api, type EstDia, type EstEquipo, type EstMetodo, type EstPeriodos, type EstProductividad, type ValorDificultad } from '@/shared/api/client'

/** Prefijo de todo lo de Estadísticas: invalidarlo recarga las pestañas (spec §6.1: el servidor rehace su foto). */
export const CLAVE_ESTADISTICAS = ['estadisticas'] as const
export const CLAVE_VALORES = ['valores-dificultad'] as const
export type Agrupacion = 'semana' | 'bloque' | 'mes'

const CINCO_MIN = 5 * 60_000
const comun = { staleTime: 60_000, refetchInterval: CINCO_MIN, placeholderData: keepPreviousData } as const

function exigir<T>(data: T | undefined): T {
  if (data === undefined) throw new Error('No se pudieron cargar las estadísticas.')
  return data
}

export function usePeriodos() {
  return useQuery<EstPeriodos>({ queryKey: [...CLAVE_ESTADISTICAS, 'periodos'], ...comun,
    queryFn: async () => exigir((await api.GET('/api/estadisticas/periodos')).data) })
}

export function useDia(fecha: string | undefined) {
  return useQuery<EstDia>({ queryKey: [...CLAVE_ESTADISTICAS, 'dia', fecha ?? 'hoy'], ...comun,
    queryFn: async () => exigir((await api.GET('/api/estadisticas/dia', { params: { query: fecha ? { fecha } : {} } })).data) })
}

export function useEquipo(periodo: string, agrupacion: Agrupacion) {
  return useQuery<EstEquipo>({ queryKey: [...CLAVE_ESTADISTICAS, 'equipo', periodo, agrupacion], ...comun,
    queryFn: async () => exigir((await api.GET('/api/estadisticas/equipo', { params: { query: { periodo, agrupacion } } })).data) })
}

export function useProductividad(periodo: string, agrupacion: Agrupacion) {
  return useQuery<EstProductividad>({ queryKey: [...CLAVE_ESTADISTICAS, 'productividad', periodo, agrupacion], ...comun,
    queryFn: async () => exigir((await api.GET('/api/estadisticas/productividad', { params: { query: { periodo, agrupacion } } })).data) })
}

export function useMetodo() {
  return useQuery<EstMetodo>({ queryKey: [...CLAVE_ESTADISTICAS, 'metodo'], ...comun,
    queryFn: async () => exigir((await api.GET('/api/estadisticas/metodo')).data) })
}

export function useValores() {
  return useQuery<ValorDificultad[]>({ queryKey: CLAVE_VALORES, refetchOnWindowFocus: false,
    queryFn: async () => (await api.GET('/api/valores-dificultad')).data ?? [] })
}

/** Guardar los valores: el servidor apunta el cambio en el Log y rehace la foto; aquí se recarga todo. */
export function useGuardarValores() {
  const qc = useQueryClient()
  return useMutation({
    mutationFn: async (valores: ValorDificultad[]) => { await api.PUT('/api/valores-dificultad', { body: valores }) },
    meta: { silenciarError: true },
    onSuccess: () => {
      void qc.invalidateQueries({ queryKey: CLAVE_VALORES })
      void qc.invalidateQueries({ queryKey: CLAVE_ESTADISTICAS })
    },
  })
}
```

> Si `api.GET` del proyecto no lanza con un 4xx/5xx (mirar `src/shared/api/client.ts` y su middleware), `exigir` convierte el `data` vacío en error, que es lo que pinta la página.

- [ ] **Step 5: Comprobar que pasa**

Run: `npm run typecheck && npx vitest run src/modules/estadisticas/formato.test.ts`
Expected: sin errores; 5 pruebas en verde.

- [ ] **Step 6: Commit**

```bash
git add api/openapi.json src/shared/api src/modules/estadisticas src/modules/gestion
git commit -m "feat(estadisticas): contrato de la 1.15.0, formato de cifras y hooks de Estadisticas"
```

---

### Task 14: Web — página, pestañas, selector y menú solo para ADMIN

**Files:**
- Create: `src/modules/estadisticas/rutas.tsx`, `src/modules/estadisticas/EstadisticasPage.tsx`, `src/modules/estadisticas/piezas.tsx`
- Modify: `src/app/router.tsx:99`, `src/app/shell/navegacion.ts`
- Test: `src/modules/estadisticas/EstadisticasPage.test.tsx`; ajustar `src/app/shell/navegacion.test.ts` (y `MenuMovil.test.tsx` y `SubNav.test.tsx` si usan Estadísticas con un técnico)

**Interfaces:**
- Consumes: `usePeriodos`, los tipos y `formato.ts` (Tarea 13).
- Produces:
  - rutas `/estadisticas` → `/estadisticas/dia`, y `/estadisticas/:pestana` (`dia`, `equipo`, `productividad`, `metodo`), solo ADMIN;
  - parámetros de la dirección: `fecha` (Hoy/Ayer), `periodo` (el resto, por defecto `ult7`) y `agrupacion` (`semana`, `bloque` o `mes`);
  - `piezas.tsx`:
    - `Tarjeta({ titulo, grande, cuenta, comparaciones })` con `comparaciones: [string, string][]`;
    - `Aviso({ tono: 'ambar' | 'rojo', children })` y `Revisar({ controles })` (los REVISAR con enlace a Datos y método);
    - `Pill({ children, tono? })`;
    - `Tabla({ cabeceras, children })`, `FilaGrupo({ columnas, children })`, `Celda`, `CeldaNum`;
    - `Nota({ children })`, `Titulo({ children })`, `Vacio({ children })`, `CLASE_COLOR: Record<'bueno' | 'malo', string>`.

- [ ] **Step 1: Escribir las pruebas de la página**

`src/modules/estadisticas/EstadisticasPage.test.tsx`:

```tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { beforeEach, describe, expect, it } from 'vitest'
import { renderConProviders, SESION_ADMIN, SESION_TEC } from '@/test/render'
import { server } from '@/test/server'
import { EstadisticasPage } from './EstadisticasPage'
import { RequiereAdminEstadisticas } from './rutas'
import { periodo } from './test/datos'

const periodos = {
  calculadoA: '12:40',
  dias: [periodo({ id: 'dia:2026-12-15', tipo: 'dia', etiqueta: 'Hoy, martes 15 de diciembre', desde: '2026-12-15', hasta: '2026-12-15', enCurso: true }),
         periodo({ id: 'dia:2026-12-14', tipo: 'dia', etiqueta: 'Lunes 14 de diciembre', desde: '2026-12-14', hasta: '2026-12-14' })],
  otros: [periodo({ id: 'ult7', tipo: 'ult7', etiqueta: 'Últimos 7 días (9-dic a 15-dic)' }),
          periodo({ festivos: [{ fecha: '2026-12-08', nombre: 'Inmaculada Concepcion' }], laborables: 4 })],
}

beforeEach(() => {
  server.use(http.get('*/api/estadisticas/periodos', () => HttpResponse.json(periodos)))
})

const montar = (ruta: string, sesion = SESION_ADMIN) =>
  renderConProviders(<EstadisticasPage />, { sesion, ruta, patron: '/estadisticas/:pestana' })

describe('Estadísticas › Rendimiento (1.15.0)', () => {
  it('cuatro pestañas y el selector de días en Hoy/Ayer', async () => {
    montar('/estadisticas/dia')
    for (const n of ['Hoy / Ayer', 'Equipo', 'Productividad', 'Datos y método']) expect(screen.getByRole('link', { name: n })).toBeInTheDocument()
    const sel = await screen.findByLabelText('Día')
    expect(sel).toHaveDisplayValue('Hoy, martes 15 de diciembre (en vivo)')
  })

  it('en Equipo el selector es de periodos, marca los que tienen festivo y abre en los últimos 7 días', async () => {
    montar('/estadisticas/equipo')
    const sel = await screen.findByLabelText('Periodo')
    expect(sel).toHaveDisplayValue('Últimos 7 días (9-dic a 15-dic)')
    expect(screen.getByRole('option', { name: 'Semana del 7-dic al 13-dic · con festivo' })).toBeInTheDocument()
  })

  it('cambiar de periodo lo deja en la dirección', async () => {
    const { router } = montar('/estadisticas/equipo')
    await userEvent.selectOptions(await screen.findByLabelText('Periodo'), 'semana:2026-12-07')
    expect(router.state.location.search).toContain('periodo=semana%3A2026-12-07')
  })

  it('sin ADMIN no se entra', () => {
    renderConProviders(<RequiereAdminEstadisticas />, { sesion: SESION_TEC, ruta: '/estadisticas/dia' })
    expect(screen.queryByText('Rendimiento del taller')).not.toBeInTheDocument()
  })
})
```

> Mirar en `src/test/render.tsx` cómo se pasa el patrón de ruta (`patron`) y si devuelve el `router`. Si devuelve otra cosa, leer la dirección como lo hagan otras pruebas de páginas con parámetros en la URL (por ejemplo, `PedidosPage.test.tsx`).

En `navegacion.test.ts`, Estadísticas pasa a ser solo del ADMIN:
- el técnico: `[['reparaciones', …], ['stock', …], ['clientes', …]]`;
- el supertécnico y solo LOGISTICA: `['reparaciones', 'stock', 'telefonos', 'clientes']`;
- sin sesión: `['reparaciones', 'stock', 'clientes']`;
- el admin sigue con `estadisticas` delante de `clientes`.

La prueba de iconos usa la sesión de admin y no cambia.

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/estadisticas src/app/shell/navegacion.test.ts`
Expected: fallan (no existen los ficheros; el menú aún enseña Estadísticas a todos).

- [ ] **Step 3: Menú y rutas**

`src/app/shell/navegacion.ts`: sacar Estadísticas de la lista fija y meterlo solo para el admin, en su sitio (antes de Clientes):

```ts
  const grupos: GrupoNav[] = [
    { id: 'reparaciones', titulo: 'Reparaciones', enlaces: enlacesReparaciones(sesion) },
    { id: 'stock', titulo: 'Stock', enlaces: enlacesStock(sesion) },
    { id: 'clientes', titulo: 'Clientes', enlaces: [{ to: '/clientes', label: 'Listado', icono: Users }] },
  ]
  const telefonos = enlacesTelefonos(sesion)
  if (telefonos.length > 0) grupos.splice(2, 0, { id: 'telefonos', titulo: 'Teléfonos', enlaces: telefonos })
  // 1.15.0: Estadísticas › Rendimiento enseña el rendimiento de cada persona: solo para el admin (spec D3).
  if (tiene(sesion, 'ADMIN')) {
    grupos.splice(grupos.length - 1, 0, { id: 'estadisticas', titulo: 'Estadísticas', enlaces: [{ to: '/estadisticas', label: 'Rendimiento', icono: ChartColumn }] })
    grupos.push({ id: 'gestion', … })   // lo que ya había
  }
```

Actualizar el comentario de `gruposNav` («Estadísticas, solo para el admin desde la 1.15.0»).

`src/modules/estadisticas/rutas.tsx` (copia del patrón de `gestion/rutas.tsx`, porque un módulo no importa de otro):

```tsx
import { useEffect } from 'react'
import { Navigate, Outlet } from 'react-router'
import { MSG_SIN_PERMISOS } from '@/shared/api/errors'
import { useSession } from '@/shared/session/SessionProvider'
import { tiene } from '@/shared/session/roles'
import { useAlerta } from '@/shared/ui/AlertaProvider'

/** Estadísticas › Rendimiento (1.15.0): solo ADMIN, como en el servidor. Quien llega por la dirección recibe el aviso
 *  genérico y vuelve a /reparaciones. */
export function RequiereAdminEstadisticas() {
  const { sesion } = useSession()
  const { mostrarError } = useAlerta()
  const permitido = tiene(sesion, 'ADMIN')
  useEffect(() => {
    if (!permitido) mostrarError(MSG_SIN_PERMISOS)
  }, [permitido, mostrarError])
  if (!permitido) return <Navigate to="/reparaciones" replace />
  return <Outlet />
}
```

`src/app/router.tsx`, en lugar de `{ path: '/estadisticas/*', element: <PendienteDeMigrar nombre="Estadísticas" /> },`:

```tsx
          {
            // 1.15.0: Estadísticas › Rendimiento, solo ADMIN (el servidor también lo comprueba).
            element: <RequiereAdminEstadisticas />,
            children: [
              { path: '/estadisticas', element: <Navigate to="/estadisticas/dia" replace /> },
              { path: '/estadisticas/:pestana', element: <EstadisticasPage /> },
            ],
          },
```

Si `PendienteDeMigrar` se queda sin usos, borrar su `import` (y el fichero, si nadie más lo usa: `grep -rn PendienteDeMigrar src`).

- [ ] **Step 4: Piezas comunes**

`src/modules/estadisticas/piezas.tsx`:

```tsx
import type { ReactNode } from 'react'
import { Link } from 'react-router'
import type { ControlDatos } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'

/** Piezas de las pestañas de Estadísticas (1.15.0), con el aspecto del prototipo aprobado. */

export const CLASE_COLOR = { bueno: 'bg-[#d8f0dc] font-bold text-[#2f7d3b]', malo: 'bg-[#fde3e1] font-bold text-[#b42318]' } as const

export function Titulo({ children }: { children: ReactNode }) {
  return <h2 className="mt-3.5 text-sm font-bold text-azul-medio">{children}</h2>
}

export function Nota({ children }: { children: ReactNode }) {
  return <p className="text-xs leading-relaxed text-azul-gris">{children}</p>
}

export function Vacio({ children }: { children: ReactNode }) {
  return <p className="rounded-xl border border-borde-input bg-white p-4 text-sm text-azul-gris">{children}</p>
}

export function Pill({ children, tono = 'gris' }: { children: ReactNode; tono?: 'gris' | 'hoy' | 'rojo' }) {
  const t = { gris: 'bg-[#eef1f6] text-azul-gris', hoy: 'bg-[#d5f3ef] text-[#0f766e]', rojo: 'bg-[#fde3e1] text-[#b42318]' }[tono]
  return <span className={cn('ml-1.5 inline-block rounded-full px-2 py-px align-[1px] text-[10.5px] font-bold whitespace-nowrap', t)}>{children}</span>
}

export function Aviso({ tono = 'ambar', children }: { tono?: 'ambar' | 'rojo'; children: ReactNode }) {
  return (
    <div role="note" className={cn('rounded-lg px-3 py-2 text-[12.5px] leading-relaxed',
      tono === 'rojo' ? 'bg-[#fde3e1] text-[#b42318]' : 'bg-[#fdf3d7] text-[#8a5a00]')}>{children}</div>
  )
}

/** Los controles en REVISAR, con enlace a Datos y método (spec §4.2 punto 2). */
export function Revisar({ controles }: { controles: ControlDatos[] }) {
  if (!controles.length) return null
  return (
    <Aviso tono="rojo">
      <b>Datos a revisar:</b> {controles.map((c) => `${c.control.toLowerCase()}: ${c.detalle}`).join(' · ')}{' '}
      <Link to="/estadisticas/metodo" className="underline">Ver en Datos y método</Link>
    </Aviso>
  )
}

export function Tarjeta({ titulo, grande, cuenta, comparaciones }: { titulo: string; grande: ReactNode; cuenta?: ReactNode; comparaciones: [string, string][] }) {
  return (
    <section aria-label={titulo} className="flex flex-col gap-1.5 rounded-xl border border-borde-input bg-white px-4 py-3.5">
      <h3 className="text-xs font-bold text-azul-gris">{titulo}</h3>
      <div className="flex flex-col text-[26px] font-bold text-azul-medio tabular-nums">
        {grande}
        {cuenta && <small className="mt-0.5 text-[11.5px] font-normal text-azul-gris">{cuenta}</small>}
      </div>
      {comparaciones.length > 0 && (
        <dl className="grid grid-cols-[1fr_auto] gap-x-2.5 gap-y-0.5 border-t border-borde-input pt-1.5 text-xs">
          {comparaciones.map(([k, v]) => (
            <div key={k} className="contents"><dt className="text-azul-gris">{k}</dt><dd className="text-right font-bold tabular-nums">{v}</dd></div>
          ))}
        </dl>
      )}
    </section>
  )
}

export function Tarjetas({ children }: { children: ReactNode }) {
  return <div className="grid grid-cols-[repeat(auto-fit,minmax(220px,1fr))] gap-3 max-md:grid-cols-1">{children}</div>
}

export function Tabla({ cabeceras, children, etiqueta }: { cabeceras: string[]; children: ReactNode; etiqueta?: string }) {
  return (
    <div className="overflow-x-auto rounded-lg">
      <table aria-label={etiqueta} className="w-full border-collapse bg-white text-[13px]">
        <thead>
          <tr>{cabeceras.map((c, i) => (
            <th key={c} scope="col" className={cn('bg-azul-noche px-2.5 py-2 text-xs font-semibold whitespace-nowrap text-white', i === 0 ? 'text-left' : 'text-right')}>{c}</th>
          ))}</tr>
        </thead>
        <tbody>{children}</tbody>
      </table>
    </div>
  )
}

export function FilaGrupo({ columnas, children }: { columnas: number; children: ReactNode }) {
  return <tr><td colSpan={columnas} className="border-t border-borde-input bg-[#eef1f6] px-2.5 py-1.5 text-left font-bold text-azul-medio">{children}</td></tr>
}

export function Celda({ children, className }: { children: ReactNode; className?: string }) {
  return <td className={cn('border-t border-borde-input px-2.5 py-1.5 text-left whitespace-nowrap', className)}>{children}</td>
}

export function CeldaNum({ children, className }: { children: ReactNode; className?: string }) {
  return <td className={cn('border-t border-borde-input px-2.5 py-1.5 text-right whitespace-nowrap tabular-nums', className)}>{children}</td>
}
```

(Si el `cn` del proyecto está en otra ruta, importarlo de donde lo importen los componentes de `src/shared/ui`.)

- [ ] **Step 5: La página**

`src/modules/estadisticas/EstadisticasPage.tsx`:

```tsx
import { Navigate, NavLink, useNavigate, useParams, useSearchParams } from 'react-router'
import { cn } from '@/shared/lib/utils'
import { usePeriodos, type Agrupacion } from './api'
import { PestanaDia } from './PestanaDia'
import { PestanaEquipo } from './PestanaEquipo'
import { PestanaMetodo } from './PestanaMetodo'
import { PestanaProductividad } from './PestanaProductividad'

const PESTANAS = [
  { id: 'dia', nombre: 'Hoy / Ayer' }, { id: 'equipo', nombre: 'Equipo' },
  { id: 'productividad', nombre: 'Productividad' }, { id: 'metodo', nombre: 'Datos y método' },
] as const
type IdPestana = (typeof PESTANAS)[number]['id']
const GRUPOS_PERIODO: [string, string][] = [['ult7', 'Últimos 7 días'], ['semana', 'Semanas'], ['bloque', 'Bloques de 2 semanas'], ['mes', 'Meses'], ['ult6m', '6 meses']]

/** Estadísticas › Rendimiento (1.15.0, spec §4 y §9). El periodo y el día van en la dirección y se conservan al
 *  cambiar de pestaña. Solo ADMIN (RequiereAdminEstadisticas en el router). */
export function EstadisticasPage() {
  const { pestana } = useParams()
  const [params, setParams] = useSearchParams()
  const navigate = useNavigate()
  const periodos = usePeriodos()
  if (!PESTANAS.some((p) => p.id === pestana)) return <Navigate to="/estadisticas/dia" replace />
  const id = pestana as IdPestana
  const fecha = params.get('fecha') ?? undefined
  const periodo = params.get('periodo') ?? 'ult7'
  const agrupacion = (['semana', 'bloque', 'mes'].includes(params.get('agrupacion') ?? '') ? params.get('agrupacion') : 'semana') as Agrupacion
  const poner = (clave: string, valor: string) => setParams((prev) => { const p = new URLSearchParams(prev); p.set(clave, valor); return p })
  const datos = periodos.data

  return (
    <section className="min-h-full bg-fondo-gestion">
      <div className="flex flex-col gap-3.5 px-10 pt-6 pb-1.5 max-md:px-3.5 max-md:pt-3.5">
        <div className="flex items-center gap-3.5">
          <div>
            <h1 className="text-lg font-bold text-azul-medio">Rendimiento del taller</h1>
            <p className="text-xs text-azul-gris">Solo administradores · se calcula con los datos del ERP desde el 11/06/2026</p>
          </div>
        </div>
        <div className="flex flex-wrap items-center gap-3 max-md:flex-col max-md:items-stretch">
          <nav aria-label="Pestañas de Estadísticas" className="inline-flex flex-none gap-0.5 rounded-lg border border-borde-input bg-white p-[3px] max-md:hidden">
            {PESTANAS.map((p) => (
              <NavLink key={p.id} to={{ pathname: `/estadisticas/${p.id}`, search: params.toString() }}
                className={({ isActive }) => cn('rounded-md px-3.5 py-1.5 font-semibold whitespace-nowrap', isActive ? 'bg-azul-noche text-white' : 'text-azul-medio')}>
                {p.nombre}
              </NavLink>
            ))}
          </nav>
          <select aria-label="Pestaña" className="hidden h-8 rounded-lg border border-borde-input bg-white px-2 max-md:block"
            value={id} onChange={(e) => navigate({ pathname: `/estadisticas/${e.target.value}`, search: params.toString() })}>
            {PESTANAS.map((p) => <option key={p.id} value={p.id}>{p.nombre}</option>)}
          </select>
          {id !== 'metodo' && datos && (
            <label className="ml-auto inline-flex items-center gap-2 font-semibold text-azul-gris max-md:ml-0 max-md:flex-col max-md:items-stretch max-md:gap-1">
              <span>{id === 'dia' ? 'Día' : 'Periodo'}</span>
              {id === 'dia' ? (
                <select className="h-8 max-w-full rounded-lg border border-borde-input bg-white px-2" value={fecha ?? datos.dias[0]?.desde}
                  onChange={(e) => poner('fecha', e.target.value)}>
                  {datos.dias.map((d) => <option key={d.id} value={d.desde}>{d.etiqueta}{d.enCurso ? ' (en vivo)' : ''}</option>)}
                </select>
              ) : (
                <select className="h-8 max-w-full rounded-lg border border-borde-input bg-white px-2" value={periodo}
                  onChange={(e) => poner('periodo', e.target.value)}>
                  {GRUPOS_PERIODO.map(([tipo, nombre]) => (
                    <optgroup key={tipo} label={nombre}>
                      {datos.otros.filter((p) => p.tipo === tipo).map((p) => (
                        <option key={p.id} value={p.id}>{p.etiqueta}{p.festivos.length ? ' · con festivo' : ''}</option>
                      ))}
                    </optgroup>
                  ))}
                </select>
              )}
            </label>
          )}
        </div>
        {datos && <p className="text-[11.5px] text-azul-gris">Calculado a las {datos.calculadoA} · se actualiza cada 5 minutos o al cambiar valores, papeles u horarios</p>}
        {periodos.isError && <p role="alert" className="text-sm text-texto-error">No se pudieron cargar las estadísticas. Vuelve a intentarlo en un momento.</p>}
      </div>
      <div className="flex max-w-[1180px] flex-col gap-3 px-10 pt-1.5 pb-12 max-md:px-3.5">
        {id === 'dia' && <PestanaDia fecha={fecha} hoyIso={datos?.dias[0]?.desde} />}
        {id === 'equipo' && <PestanaEquipo periodo={periodo} agrupacion={agrupacion} onAgrupacion={(a) => poner('agrupacion', a)} />}
        {id === 'productividad' && <PestanaProductividad periodo={periodo} agrupacion={agrupacion} onAgrupacion={(a) => poner('agrupacion', a)} />}
        {id === 'metodo' && <PestanaMetodo />}
      </div>
    </section>
  )
}
```

Hasta escribir las cuatro pestañas (Tareas 15 a 17), crear cada `Pestana*.tsx` con un componente mínimo que devuelva `null` y la firma de arriba, para que compile. Las tareas siguientes lo sustituyen.

- [ ] **Step 6: Comprobar que pasa**

Run: `npm run typecheck && npx vitest run src/modules/estadisticas src/app/shell`
Expected: verde. Si `MenuMovil.test.tsx` o `SubNav.test.tsx` fallan porque un técnico ya no ve Estadísticas, cambiar en esas pruebas la ruta `'/estadisticas'` por `'/clientes'`. Usan la ruta solo como «una pestaña cualquiera».

- [ ] **Step 7: Commit**

```bash
git add src/app src/modules/estadisticas
git commit -m "feat(estadisticas): pagina de Rendimiento con pestanas y selector de periodo en la direccion; menu solo para el admin"
```

---

### Task 15: Web — pestañas Hoy/Ayer y Equipo, y gráficos

**Files:**
- Create: `src/modules/estadisticas/graficos.tsx`, `src/modules/estadisticas/PestanaDia.tsx`, `src/modules/estadisticas/PestanaEquipo.tsx`
- Test: `src/modules/estadisticas/PestanaDia.test.tsx`, `src/modules/estadisticas/PestanaEquipo.test.tsx`

**Interfaces:**
- Consumes: `useDia`, `useEquipo`, `formato.ts`, `piezas.tsx`.
- Produces:
  - `Chispa({ valores: (number | null)[] })`;
  - `Lineas({ etiquetas: string[]; series: { nombre: string; valores: (number | null)[] }[]; alto?: number })`, con recharts `LineChart` y `ResponsiveContainer`;
  - `SelectorAgrupacion({ valor, onCambio })`;
  - `PestanaDia({ fecha?: string })` y `PestanaEquipo({ periodo, agrupacion, onAgrupacion })`.

Textos (del prototipo y de `plantilla.html`, `vistaAyer` y `vistaEquipo`):
- **Hoy/Ayer:**
  - título «Martes 15 de diciembre» y la pastilla («hoy, hasta las 12:40», «ayer», «hace 3 días»);
  - el subtítulo «Lo que se hizo ese día en el taller, frente a los martes de las 8 semanas anteriores…» y, si es hoy, «**En vivo:** el día aún no ha terminado…»;
  - las notas de festivos después del día;
  - tarjetas: «Teléfonos reparados» y «Puntos por jornada». Un sábado o domingo sin horario normal: «Teléfonos en horas extra» y «Puntos por hora extra»;
  - tabla «Quién hizo qué ese día» (Técnico · Teléfonos · Puntos · Puntos/jornada · Sus martes · Horas extra) con los grupos, el apoyo y «Todo el taller»;
  - la nota «Sin colores: un solo día dice poco de cada uno…» y «Sin trabajo cerrado ese día: …».
- **Equipo:**
  - aviso de periodo;
  - tarjetas «Teléfonos reparados» (con «por día laborable» si los días laborables no coinciden con los del periodo anterior) y «Puntos por jornada» (periodo anterior y 6 meses);
  - «Lo más destacable»;
  - «Cada técnico, frente a su objetivo» (Técnico · Teléfonos · Puntos/jornada con «obj. X» debajo y su color · Tendencia (8 semanas) · Objetivo: «cumple», «no cumple», «sin objetivo de ritmo», «sin datos suficientes» o «pocas jornadas»), con «Todo el grupo» y el apoyo;
  - la nota de colores;
  - plegable «Evolución por técnico» con el selector Semanas / Bloques / Meses.

- [ ] **Step 1: Escribir las pruebas**

`src/modules/estadisticas/PestanaDia.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import type { EstDia } from '@/shared/api/client'
import { renderConProviders, SESION_ADMIN } from '@/test/render'
import { server } from '@/test/server'
import { PestanaDia } from './PestanaDia'
import { fila, kpi, periodo } from './test/datos'

const dia: EstDia = {
  dia: periodo({ id: 'dia:2026-12-15', tipo: 'dia', desde: '2026-12-15', hasta: '2026-12-15', enCurso: true, minJornadas: 0.5 }),
  hoy: true, hasta: '12:40', calculadoA: '12:40', diasReferencia: 7,
  taller: kpi({ telefonosTotal: 34, telefonos: 33, telefonosApoyo: 1, jornadas: 3.4, puntos: 56, puntosPorJornada: 16.5, telPorJornada: 9.8, puntosPorTelefono: 1.69 }),
  referencia: kpi({ telefonosTotal: 266, diasConTrabajo: 7, jornadas: 23.8, puntosPorJornada: 14.9, telPorJornada: 9.4 }),
  grupos: [{ id: 'grupo:reparacion', nombre: 'Reparación (batería, chasis y posventa)', total: kpi(), referencia: kpi(), tendencia: null,
    tecnicos: [fila({ kpi: kpi({ telefonosTotal: 4, puntos: 10, jornadas: 0.5, puntosPorJornada: 19.1 }), referencia: kpi({ jornadas: 3, puntosPorJornada: 18.8 }) }),
               fila({ idTec: 3, nombre: 'Técnico P', papel: 'POSVENTA', kpi: kpi({ telefonosTotal: 2, jornadas: 0.5, puntosPorJornada: 6 }) })] }],
  apoyo: [fila({ idTec: 5, nombre: 'Apoyo Y', papel: 'APOYO', kpi: kpi({ telefonosTotal: 1, puntos: 1 }) })],
  sinTrabajo: ['Cristal C'], festivosDespues: [], revisar: [],
}

describe('Hoy / Ayer (1.15.0)', () => {
  it('hoy en vivo, comparado hasta la misma hora, con quién hizo qué', async () => {
    server.use(http.get('*/api/estadisticas/dia', () => HttpResponse.json(dia)))
    renderConProviders(<PestanaDia />, { sesion: SESION_ADMIN })
    expect(await screen.findByText('Martes 15 de diciembre')).toBeInTheDocument()
    expect(screen.getByText('hoy, hasta las 12:40')).toBeInTheDocument()
    const tel = screen.getByRole('region', { name: 'Teléfonos reparados' })
    expect(within(tel).getByText('34')).toBeInTheDocument()
    expect(within(tel).getByText('media de los 7 martes anteriores hasta las 12:40')).toBeInTheDocument()
    expect(within(tel).getByText('38')).toBeInTheDocument()                   // 266 / 7
    const tabla = screen.getByRole('table', { name: 'Quién hizo qué ese día' })
    expect(within(tabla).getByText('19,1')).toBeInTheDocument()
    expect(within(within(tabla).getByText('Técnico P').closest('tr')!).getAllByText('–').length).toBeGreaterThan(0)   // posventa: sin ritmo
    expect(within(tabla).getByText('Apoyo Y')).toBeInTheDocument()
    expect(screen.getByText(/Sin trabajo cerrado ese día:/).closest('p')).toHaveTextContent('Cristal C')
  })
})
```

`src/modules/estadisticas/PestanaEquipo.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import type { EstEquipo } from '@/shared/api/client'
import { renderConProviders, SESION_ADMIN } from '@/test/render'
import { server } from '@/test/server'
import { PestanaEquipo } from './PestanaEquipo'
import { fila, kpi, periodo } from './test/datos'

const equipo: EstEquipo = {
  periodo: periodo({ festivos: [{ fecha: '2026-12-08', nombre: 'Inmaculada Concepcion' }], laborables: 4 }),
  anterior: periodo({ id: 'semana:2026-11-30', laborables: 5 }), calculadoA: '12:40',
  taller: kpi({ telefonosTotal: 356, telefonos: 330, telefonosExtra: 26, telefonosApoyo: 5, jornadas: 32, diasTrabajados: 4, puntosPorJornada: 15.1, telPorJornada: 9.7 }),
  tallerAnterior: kpi({ telefonosTotal: 448, diasTrabajados: 5, puntosPorJornada: 15.1 }), taller6m: kpi({ puntosPorJornada: 15 }),
  destacable: [{ tono: 'mal', nombre: 'Técnico A', texto: '12,0 puntos por jornada, un 25 % por debajo de sus 6 meses (16,0).' }],
  grupos: [{ id: 'grupo:reparacion', nombre: 'Reparación (batería, chasis y posventa)', total: kpi({ puntosPorJornada: 16 }), referencia: kpi(), tendencia: [15, 16, null, 16, 15, 16, 17, 16],
    tecnicos: [fila({ kpi: kpi({ telefonosTotal: 40, jornadas: 4, puntosPorJornada: 12 }), objetivo: { nivel: 16, resto: 17, objetivo: 16.5, mantener: false }, color: 'malo', cumple: false, tendencia: [16, 15, 16, 16, 15, 16, 14, 12] }),
               fila({ idTec: 3, nombre: 'Técnico P', papel: 'POSVENTA', kpi: kpi({ telefonosTotal: 20, jornadas: 4, puntosPorJornada: 7 }) })] }],
  apoyo: [], evolucion: { agrupacion: 'semana', etiquetas: ['2-nov', '9-nov'], series: [{ nombre: 'Técnico A', valores: [16, 15] }] }, revisar: [],
}

describe('Equipo (1.15.0)', () => {
  it('avisa del festivo, compara por día laborable y pinta cada técnico frente a su objetivo', async () => {
    server.use(http.get('*/api/estadisticas/equipo', () => HttpResponse.json(equipo)))
    renderConProviders(<PestanaEquipo periodo="semana:2026-12-07" agrupacion="semana" onAgrupacion={() => {}} />, { sesion: SESION_ADMIN })
    expect(await screen.findByText(/Este periodo incluye un festivo/)).toBeInTheDocument()
    const tel = screen.getByRole('region', { name: 'Teléfonos reparados' })
    expect(within(tel).getByText('por día laborable')).toBeInTheDocument()
    expect(within(tel).getByText('89')).toBeInTheDocument()                    // 356 / 4
    expect(within(tel).getByText('90')).toBeInTheDocument()                    // 448 / 5
    expect(screen.getByText('Técnico A', { selector: 'b' })).toBeInTheDocument()   // lo más destacable
    const tabla = screen.getByRole('table', { name: 'Cada técnico, frente a su objetivo' })
    const a = within(tabla).getAllByText('Técnico A')[0].closest('tr')!
    expect(within(a).getByText('obj. 16,5')).toBeInTheDocument()
    expect(within(a).getByText('12,0').closest('td')).toHaveClass('bg-[#fde3e1]')
    expect(within(a).getByText('no cumple')).toBeInTheDocument()
    expect(within(within(tabla).getByText('Técnico P').closest('tr')!).getByText('sin objetivo de ritmo')).toBeInTheDocument()
    expect(within(tabla).getByText('Todo el grupo')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/estadisticas/PestanaDia.test.tsx src/modules/estadisticas/PestanaEquipo.test.tsx`
Expected: FAIL (las pestañas devuelven null).

- [ ] **Step 3: Escribir los gráficos**

`src/modules/estadisticas/graficos.tsx`:

```tsx
import { CartesianGrid, Legend, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from 'recharts'
import type { Agrupacion } from './api'
import { fmt } from './formato'

const COLORES = ['#1d4ed8', '#0f766e', '#a15c07', '#7c3aed', '#be185d', '#475569', '#65a30d', '#0891b2']

/** Puntos por jornada de las 8 últimas semanas en pequeño (tendencia de Equipo). */
export function Chispa({ valores }: { valores: (number | null)[] }) {
  const v = valores.filter((x): x is number => x != null)
  if (v.length < 2) return <span>–</span>
  const mn = Math.min(...v), mx = Math.max(...v), r = mx - mn || 1
  const puntos = valores.map((x, i) => (x == null ? null : `${((i / (valores.length - 1)) * 76 + 2).toFixed(1)},${(20 - ((x - mn) / r) * 16).toFixed(1)}`))
    .filter(Boolean).join(' ')
  return (
    <svg viewBox="0 0 80 22" className="inline-block h-[22px] w-20 align-middle" role="img" aria-label={`Tendencia: ${v.map((x) => fmt(x)).join(', ')}`}>
      <polyline points={puntos} fill="none" stroke="#0f766e" strokeWidth={1.6} />
    </svg>
  )
}

export function Lineas({ etiquetas, series, alto = 220 }: { etiquetas: string[]; series: { nombre: string; valores: (number | null)[] }[]; alto?: number }) {
  const datos = etiquetas.map((e, i) => Object.fromEntries([['etiqueta', e], ...series.map((s) => [s.nombre, s.valores[i] ?? null])]))
  return (
    <div className="rounded-xl border border-borde-input bg-white p-2.5" style={{ height: alto }}>
      <ResponsiveContainer width="100%" height="100%">
        <LineChart data={datos} margin={{ top: 8, right: 12, bottom: 4, left: 0 }}>
          <CartesianGrid stroke="#eef1f6" vertical={false} />
          <XAxis dataKey="etiqueta" tick={{ fontSize: 10, fill: '#6b7a90' }} />
          <YAxis tick={{ fontSize: 10, fill: '#6b7a90' }} width={36} tickFormatter={(v: number) => fmt(v, 1)} />
          <Tooltip formatter={(v: number) => fmt(v, 2)} />
          <Legend wrapperStyle={{ fontSize: 11 }} />
          {series.map((s, i) => (
            <Line key={s.nombre} type="monotone" dataKey={s.nombre} stroke={COLORES[i % COLORES.length]} strokeWidth={2} dot={false} connectNulls isAnimationActive={false} />
          ))}
        </LineChart>
      </ResponsiveContainer>
    </div>
  )
}

export function SelectorAgrupacion({ valor, onCambio }: { valor: Agrupacion; onCambio: (a: Agrupacion) => void }) {
  return (
    <label className="inline-flex items-center gap-2 text-xs font-semibold text-azul-gris">
      Agrupar por
      <select className="h-7 rounded-md border border-borde-input bg-white px-1.5" value={valor} onChange={(e) => onCambio(e.target.value as Agrupacion)}>
        <option value="semana">Semanas</option>
        <option value="bloque">Bloques de 2 semanas</option>
        <option value="mes">Meses</option>
      </select>
    </label>
  )
}
```

- [ ] **Step 4: Escribir `PestanaDia`**

`src/modules/estadisticas/PestanaDia.tsx`:

```tsx
import { useDia } from './api'
import { diasPlural, fechaLarga, fmt, haceCuanto, losMismos, mayus, puntosConExtra, ritmo, telefonosConExtra } from './formato'
import { Celda, CeldaNum, FilaGrupo, Nota, Pill, Revisar, Tabla, Tarjeta, Tarjetas, Titulo, Vacio } from './piezas'

/** Hoy/Ayer (spec §4.2; plantilla del programa externo, vistaAyer). Sin colores: un día dice poco de cada uno. */
export function PestanaDia({ fecha, hoyIso }: { fecha?: string; hoyIso?: string }) {
  const { data: d, isLoading, isError } = useDia(fecha)
  if (isLoading) return <Vacio>Cargando…</Vacio>
  if (isError || !d) return <Vacio>No se pudo cargar este día. Vuelve a intentarlo en un momento.</Vacio>
  const iso = d.dia.desde
  const min = d.dia.minJornadas
  const ref = losMismos(iso, d.diasReferencia, d.hasta)
  const soloExtra = d.taller.jornadas === 0 && d.taller.telefonosExtra > 0
  const telDiaRef = d.referencia.diasConTrabajo ? d.referencia.telefonosTotal / d.referencia.diasConTrabajo : null
  const pill = d.hoy ? `hoy, hasta las ${d.hasta}` : haceCuanto(iso, hoyIso ?? iso)
  const hayExtra = d.grupos.some((g) => g.tecnicos.some((t) => t.kpi.horasExtra > 0)) || d.apoyo.some((t) => t.kpi.horasExtra > 0)

  return (
    <>
      <div className="flex flex-wrap items-center gap-2 text-[17px] font-bold text-azul-medio">
        {mayus(fechaLarga(iso))} <Pill tono={d.hoy ? 'hoy' : 'gris'}>{pill}</Pill>
      </div>
      <Nota>
        Lo que se hizo ese día en el taller, frente a los {diasPlural(iso)} de las 8 semanas anteriores: cada día se compara con los
        suyos, porque no rinden igual (el viernes es de 8:30 a 14:30; el lunes y el martes, hasta las 18:00).
        {d.hoy && <> <b>En vivo:</b> el día aún no ha terminado, así que se compara con los mismos días hasta la misma hora.</>}
      </Nota>
      {d.festivosDespues.map((f) => <Nota key={f.fecha}>{mayus(fechaLarga(f.fecha))}: festivo ({f.nombre}), sin trabajo en el taller.</Nota>)}
      <Revisar controles={d.revisar} />
      <Tarjetas>
        {soloExtra ? (
          <>
            <Tarjeta titulo="Teléfonos en horas extra" grande={fmt(d.taller.telefonosExtra, 0)}
              cuenta={`${fmt(d.taller.horasExtra, 1)} horas extra; ese día no hay horario normal`}
              comparaciones={[[`media de ${losMismos(iso, d.referencia.diasConExtra)} con trabajo`,
                d.referencia.diasConExtra ? fmt(d.referencia.telefonosExtra / d.referencia.diasConExtra, 0) : 'ninguno']]} />
            <Tarjeta titulo="Puntos por hora extra" grande={fmt(d.taller.puntosPorHoraExtra, 2)} cuenta={`${fmt(d.taller.puntosExtra, 0)} puntos`}
              comparaciones={[['mismos días anteriores', fmt(d.referencia.puntosPorHoraExtra, 2)]]} />
          </>
        ) : (
          <>
            <Tarjeta titulo="Teléfonos reparados" grande={fmt(d.taller.telefonosTotal, 0)}
              cuenta={`${fmt(d.taller.telefonos, 0)} en horario normal y ${d.taller.telefonosSoloExtra ? fmt(d.taller.telefonosSoloExtra, 0) : 'ninguno'} en horas extra${d.taller.telefonosApoyo ? `; ${fmt(d.taller.telefonosApoyo, 0)} los reparó el apoyo` : ''}`}
              comparaciones={[[`media de ${ref}`, fmt(telDiaRef, 0)], ['por jornada (horario normal)', ritmo(d.taller, min, 'telPorJornada')],
                [`por jornada, ${ref}`, fmt(d.referencia.telPorJornada)]]} />
            <Tarjeta titulo="Puntos por jornada" grande={ritmo(d.taller, min)}
              cuenta={`${fmt(d.taller.puntos, 0)} puntos en ${fmt(d.taller.jornadas, 1)} jornadas de 8 h, solo horario normal`}
              comparaciones={[[ref, fmt(d.referencia.puntosPorJornada)],
                ['horas extra, aparte', d.taller.puntosExtra ? `${fmt(d.taller.puntosExtra, 0)} puntos en ${fmt(d.taller.horasExtra, 1)} h` : 'no hubo'],
                ['puntos por teléfono (dificultad)', fmt(d.taller.puntosPorTelefono, 2)]]} />
          </>
        )}
      </Tarjetas>
      <Titulo>Quién hizo qué ese día</Titulo>
      <Tabla etiqueta="Quién hizo qué ese día" cabeceras={['Técnico', 'Teléfonos', 'Puntos', 'Puntos/jornada', `Sus ${diasPlural(iso)}`, ...(hayExtra ? ['Horas extra'] : [])]}>
        {d.grupos.map((g) => (
          <FilasGrupo key={g.id} nombre={g.nombre} columnas={hayExtra ? 6 : 5}>
            {g.tecnicos.map((t) => {
              const sinRitmo = t.papel === 'POSVENTA'
              return (
                <tr key={t.idTec}>
                  <Celda>{t.nombre}{sinRitmo && <Pill>posventa</Pill>}</Celda>
                  <CeldaNum>{telefonosConExtra(t.kpi)}</CeldaNum>
                  <CeldaNum>{puntosConExtra(t.kpi)}</CeldaNum>
                  <CeldaNum>{sinRitmo ? '–' : ritmo(t.kpi, min)}</CeldaNum>
                  <CeldaNum className="text-azul-gris">{sinRitmo ? '–' : fmt(t.referencia?.puntosPorJornada)}</CeldaNum>
                  {hayExtra && <CeldaNum>{t.kpi.horasExtra ? `${fmt(t.kpi.horasExtra)} h` : '–'}</CeldaNum>}
                </tr>
              )
            })}
          </FilasGrupo>
        ))}
        {d.apoyo.length > 0 && (
          <FilasGrupo nombre="Apoyo: cuenta en los teléfonos del taller, no en sus medias" columnas={hayExtra ? 6 : 5}>
            {d.apoyo.map((t) => (
              <tr key={t.idTec}>
                <Celda>{t.nombre}<Pill>apoyo</Pill></Celda>
                <CeldaNum>{telefonosConExtra(t.kpi)}</CeldaNum><CeldaNum>{puntosConExtra(t.kpi)}</CeldaNum>
                <CeldaNum>–</CeldaNum><CeldaNum className="text-azul-gris">–</CeldaNum>
                {hayExtra && <CeldaNum>{t.kpi.horasExtra ? `${fmt(t.kpi.horasExtra)} h` : '–'}</CeldaNum>}
              </tr>
            ))}
          </FilasGrupo>
        )}
        <tr className="bg-[#f8fafc] font-bold">
          <Celda>Todo el taller</Celda><CeldaNum>{telefonosConExtra(d.taller)}</CeldaNum><CeldaNum>{puntosConExtra(d.taller)}</CeldaNum>
          <CeldaNum>{ritmo(d.taller, min)}</CeldaNum><CeldaNum>{fmt(d.referencia.puntosPorJornada)}</CeldaNum>
          {hayExtra && <CeldaNum>{d.taller.horasExtra ? `${fmt(d.taller.horasExtra)} h` : '–'}</CeldaNum>}
        </tr>
      </Tabla>
      <Nota>
        Sin colores: un solo día dice poco de cada uno; para comparar, Equipo. Teléfonos: todos los que reparó ese día (entre paréntesis, cuántos
        fueron en horas extra). Puntos: los de horario normal, que son los de los puntos por jornada de 8 h (entre paréntesis, los de horas extra,
        aparte); «sus {diasPlural(iso)}», su media en los {diasPlural(iso)} de las 8 semanas anteriores en que trabajó.
        {d.sinTrabajo.length > 0 && <> <b>Sin trabajo cerrado ese día:</b> {d.sinTrabajo.join(', ')}.</>}
      </Nota>
    </>
  )
}

function FilasGrupo({ nombre, columnas, children }: { nombre: string; columnas: number; children: React.ReactNode }) {
  return (
    <>
      <FilaGrupo columnas={columnas}>{nombre}</FilaGrupo>
      {children}
    </>
  )
}
```

`hoyIso` es el primer día de `usePeriodos().data.dias` (siempre hoy): en `EstadisticasPage`, `<PestanaDia fecha={fecha} hoyIso={datos?.dias[0]?.desde} />`.

- [ ] **Step 5: Escribir `PestanaEquipo`**

`src/modules/estadisticas/PestanaEquipo.tsx`:

```tsx
import { useEquipo, type Agrupacion } from './api'
import { avisoPeriodo, fmt, ritmo, telefonosConExtra } from './formato'
import { Chispa, Lineas, SelectorAgrupacion } from './graficos'
import { Aviso, CLASE_COLOR, Celda, CeldaNum, FilaGrupo, Nota, Pill, Revisar, Tabla, Tarjeta, Tarjetas, Titulo, Vacio } from './piezas'

/** Equipo (spec §4.3; plantilla vistaEquipo): cada técnico frente a su objetivo. */
export function PestanaEquipo({ periodo, agrupacion, onAgrupacion }: { periodo: string; agrupacion: Agrupacion; onAgrupacion: (a: Agrupacion) => void }) {
  const { data: e, isLoading, isError } = useEquipo(periodo, agrupacion)
  if (isLoading) return <Vacio>Cargando…</Vacio>
  if (isError || !e) return <Vacio>No se pudo cargar este periodo. Vuelve a intentarlo en un momento.</Vacio>
  const p = e.periodo, min = p.minJornadas, t = e.taller, ta = e.tallerAnterior
  const dT = t.diasTrabajados, dA = ta?.diasTrabajados ?? 0
  const porDia = ta != null && dT > 0 && dA > 0 && dT !== dA
  const aviso = avisoPeriodo(p)

  return (
    <>
      <div className="text-[17px] font-bold text-azul-medio">Equipo</div>
      <Nota>{p.etiqueta}. El taller entero y cada técnico, frente a su objetivo.</Nota>
      <Revisar controles={e.revisar} />
      {aviso && <Aviso><b>{aviso}</b> Los totales salen más bajos sin que nadie haya trabajado peor; lo que va por jornada no cambia. Los teléfonos se comparan también por día laborable.</Aviso>}
      <Tarjetas>
        <Tarjeta titulo="Teléfonos reparados" grande={fmt(t.telefonosTotal, 0)}
          cuenta={`${fmt(t.telefonos, 0)} en horario normal, ${fmt(t.telefonosSoloExtra, 0)} en horas extra${t.telefonosApoyo ? `; ${fmt(t.telefonosApoyo, 0)} los reparó el apoyo` : ''} · en ${p.laborables} días laborables, ${fmt(t.jornadas, 1)} jornadas de 8 h`}
          comparaciones={[
            ...(ta ? [[`periodo anterior (${dA} días)`, fmt(ta.telefonosTotal, 0)] as [string, string]] : []),
            ...(porDia ? [['por día laborable', fmt(t.telefonosTotal / dT, 0)], ['periodo anterior, por día', fmt(ta!.telefonosTotal / dA, 0)]] as [string, string][] : []),
            ['por jornada (horario normal)', ritmo(t, min, 'telPorJornada')],
          ]} />
        <Tarjeta titulo="Puntos por jornada" grande={ritmo(t, min)} cuenta={`${fmt(t.puntos, 0)} puntos, solo horario normal`}
          comparaciones={[...(ta ? [['periodo anterior', fmt(ta.puntosPorJornada)] as [string, string]] : []), ['6 meses', fmt(e.taller6m.puntosPorJornada)]]} />
      </Tarjetas>
      {e.destacable.length > 0 && (
        <>
          <Titulo>Lo más destacable</Titulo>
          <ul className="flex flex-col gap-1.5 rounded-xl border border-borde-input bg-white px-3.5 py-2.5">
            {e.destacable.map((f, i) => (
              <li key={i} className="relative pl-3.5 text-[12.5px] leading-relaxed">
                <span className={`absolute top-[7px] left-0 h-[7px] w-[7px] rounded-full ${f.tono === 'mal' ? 'bg-[#b42318]' : 'bg-[#2f7d3b]'}`} />
                {f.nombre && <><b>{f.nombre}</b>: </>}{f.texto}
              </li>
            ))}
          </ul>
        </>
      )}
      <Titulo>Cada técnico, frente a su objetivo</Titulo>
      <Tabla etiqueta="Cada técnico, frente a su objetivo" cabeceras={['Técnico', 'Teléfonos', 'Puntos/jornada', 'Tendencia (8 semanas)', 'Objetivo']}>
        {e.grupos.map((g) => (
          <GrupoFilas key={g.id} nombre={g.nombre}>
            {g.tecnicos.map((f) => {
              const sinRitmo = f.papel === 'POSVENTA'
              const poco = f.kpi.jornadas < min
              const textoObj = sinRitmo ? 'sin objetivo de ritmo' : !f.objetivo ? 'sin datos suficientes' : poco ? 'pocas jornadas' : f.cumple ? 'cumple' : 'no cumple'
              return (
                <tr key={f.idTec}>
                  <Celda>{f.nombre}{sinRitmo && <Pill>posventa</Pill>}</Celda>
                  <CeldaNum>{telefonosConExtra(f.kpi)}</CeldaNum>
                  <CeldaNum className={!sinRitmo && f.color ? CLASE_COLOR[f.color as 'bueno' | 'malo'] : undefined}>
                    {ritmo(f.kpi, min)}
                    {f.objetivo && <span className="block text-[10.5px] font-normal text-azul-gris">obj. {fmt(f.objetivo.objetivo)}</span>}
                  </CeldaNum>
                  <CeldaNum>{f.tendencia ? <Chispa valores={f.tendencia} /> : '–'}</CeldaNum>
                  <CeldaNum className="text-azul-gris">{textoObj}</CeldaNum>
                </tr>
              )
            })}
            <tr className="bg-[#f8fafc] font-bold">
              <Celda>Todo el grupo</Celda><CeldaNum>{telefonosConExtra(g.total)}</CeldaNum><CeldaNum>{ritmo(g.total, min)}</CeldaNum>
              <CeldaNum>{g.tendencia ? <Chispa valores={g.tendencia} /> : '–'}</CeldaNum><CeldaNum />
            </tr>
          </GrupoFilas>
        ))}
        {e.apoyo.length > 0 && (
          <GrupoFilas nombre="Apoyo: cuenta en los teléfonos del taller, no en sus medias">
            {e.apoyo.map((f) => (
              <tr key={f.idTec}><Celda>{f.nombre}<Pill>apoyo</Pill></Celda><CeldaNum>{telefonosConExtra(f.kpi)}</CeldaNum>
                <CeldaNum>–</CeldaNum><CeldaNum>–</CeldaNum><CeldaNum>–</CeldaNum></tr>
            ))}
          </GrupoFilas>
        )}
      </Tabla>
      <Nota>
        Teléfonos: en total (entre paréntesis, los de horas extra); puntos por jornada, solo horario normal. <b>Verde</b>: cumple su objetivo.{' '}
        <b>Rojo</b>: va claramente peor que su propio nivel de los últimos 6 meses (puntos por jornada un 15 % por debajo). Sin color: entre los dos.
        El objetivo se recalcula cada día (en Datos y método, el de cada uno). La posventa no tiene objetivo de ritmo y no entra en «Todo el grupo».
        Con menos de {fmt(min, min % 1 ? 1 : 0)} jornadas en el periodo, guion.
      </Nota>
      <details className="rounded-xl border border-borde-input bg-white px-3.5 py-2.5">
        <summary className="cursor-pointer font-bold text-azul-medio">Evolución por técnico</summary>
        <div className="mt-2.5 flex flex-col gap-2">
          <SelectorAgrupacion valor={agrupacion} onCambio={onAgrupacion} />
          <Lineas etiquetas={e.evolucion.etiquetas} series={e.evolucion.series} alto={260} />
          <Nota>Puntos por jornada (horario normal).</Nota>
        </div>
      </details>
    </>
  )
}

function GrupoFilas({ nombre, children }: { nombre: string; children: React.ReactNode }) {
  return (
    <>
      <FilaGrupo columnas={5}>{nombre}</FilaGrupo>
      {children}
    </>
  )
}
```

- [ ] **Step 6: Comprobar que pasa**

Run: `npm run typecheck && npx vitest run src/modules/estadisticas`
Expected: verde.

- [ ] **Step 7: Commit**

```bash
git add src/modules/estadisticas
git commit -m "feat(estadisticas): pestanas Hoy/Ayer y Equipo (objetivo, color, lo mas destacable, tendencia y evolucion)"
```

---

### Task 16: Web — pestaña Productividad

**Files:**
- Create: `src/modules/estadisticas/PestanaProductividad.tsx`
- Test: `src/modules/estadisticas/PestanaProductividad.test.tsx`

**Interfaces:**
- Consumes: `useProductividad`, `graficos.tsx`, `piezas.tsx`, `formato.ts`.
- Produces: `PestanaProductividad({ periodo, agrupacion, onAgrupacion })`.

Contenido, en este orden (plantilla `vistaProductividad`, `ritmoDia`, `ultimaHora`, `tablaHorasExtra` y `barrasPuntos`):
1. **Cuatro tarjetas:** teléfonos por jornada, puntos por jornada, puntos por teléfono y horas extra. La de horas extra solo si hay.
2. **«Por técnico»:** Técnico · Teléfonos en horario normal · Jornadas · Tel./jornada · Puntos/jornada (negrita) · Puntos/teléfono · Puntos/jornada 6 m., por grupos, con «Todo el grupo».
3. **«De dónde salen los puntos de cada técnico»:**
   - barras apiladas con los colores de `CATEGORIAS`;
   - el ancho es proporcional al máximo de los `total` y cada tramo es `porCategoria[c] / total`;
   - las medias en negrita, separadas de su grupo;
   - leyenda.
4. **«Horas extra»:** Técnico · Horas extra · Teléfonos · Puntos · Puntos por hora extra · Puntos por hora normal. Verde si la hora extra rinde un 15 % más que la normal; rojo si un 15 % menos.
5. **«Rendimiento a lo largo del día»:**
   - texto con la «tarde frente a mañana» del taller;
   - `Lineas` con la curva (solo las medias horas con presencia ≥ 60 % de la máxima);
   - tabla por técnico (Mañana · 14-15 h · Tarde · Tarde frente a mañana · Jornadas usadas), con los no fiables en gris y su motivo como pastilla, y `sinTarde` cuando `tarde` es null («sin tarde»);
   - «Mes a mes, taller»;
   - «La última hora: de 17:00 a 18:00 (lunes y martes)» con el texto de la plantilla y la tabla por técnico (los que tienen `dias ≥ 4`);
   - la nota «Cómo se calcula…».
6. **«Evolución del ritmo»:** `SelectorAgrupacion` y `Lineas` con las dos series, más la nota con la dificultad del último periodo.

`CATEGORIAS` (mismo orden que `Tarea.CATEGORIAS` del servidor) y colores: Chasis `#a15c07` · Batería `#1d4ed8` · Cristal `#0f766e` · Pantalla `#7c3aed` · Otras piezas `#be185d` · Tareas con comentario `#475569` · Pulido `#65a30d` · Abrir y cerrar `#0891b2` · Láser `#94a3b8`.

- [ ] **Step 1: Escribir la prueba**

`src/modules/estadisticas/PestanaProductividad.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import type { EstProductividad } from '@/shared/api/client'
import { renderConProviders, SESION_ADMIN } from '@/test/render'
import { server } from '@/test/server'
import { PestanaProductividad } from './PestanaProductividad'
import { fila, kpi, periodo } from './test/datos'

const cat = (c: Partial<Record<string, number>>) => ({ Chasis: 0, Batería: 0, Cristal: 0, Pantalla: 0, 'Otras piezas': 0,
  'Tareas con comentario': 0, Pulido: 0, 'Abrir y cerrar': 0, Láser: 0, ...c })

const prod: EstProductividad = {
  periodo: periodo(), anterior: null, calculadoA: '12:40',
  taller: kpi({ jornadas: 29.4, telefonos: 288, telPorJornada: 9.8, puntos: 447, puntosPorJornada: 15.2, puntosPorTelefono: 1.55, horasExtra: 36, puntosExtra: 75, puntosPorHoraExtra: 2.1, puntosPorHora: 1.9, pctPuntosExtra: 14, telefonosExtra: 42 }),
  tallerAnterior: null, taller6m: kpi({ puntosPorJornada: 15 }),
  grupos: [{ id: 'grupo:reparacion', nombre: 'Reparación (batería, chasis y posventa)', total: kpi({ telefonos: 199 }), referencia: kpi(), tendencia: null,
    tecnicos: [fila({ kpi: kpi({ telefonos: 37, jornadas: 3.9, telPorJornada: 9.5, puntosPorJornada: 18.4, puntosPorTelefono: 1.93 }), referencia: kpi({ puntosPorJornada: 17.9 }) })] }],
  composicion: [{ ambitoId: 'tec:1', nombre: 'Técnico A', media: false, total: 18.4, porCategoria: cat({ Chasis: 6, Batería: 9, Pantalla: 3.4 }) },
                { ambitoId: 'grupo:reparacion', nombre: 'Reparación (batería, chasis y posventa)', media: true, total: 16.9, porCategoria: cat({ Chasis: 5, Batería: 9, Pantalla: 2.9 }) }],
  horasExtra: [{ idTec: 1, nombre: 'Técnico A', apoyo: false, kpi: kpi({ horasExtra: 6.9, telefonosExtra: 9, puntosExtra: 14.5, puntosPorHoraExtra: 2.1, puntosPorHora: 2.3 }) }],
  ritmo: { curva: [{ hora: '08:30', puntosPorHora: 2, horasPresencia: 30 }, { hora: '09:00', puntosPorHora: 2.1, horasPresencia: 31 }],
    taller: { idTec: null, nombre: 'Todo el taller', fiable: true, motivo: '', manana: 2.04, mediodia: 1.95, tarde: 1.49, tardeFrenteManana: -27, dias: 60 },
    tecnicos: [{ idTec: 1, nombre: 'Técnico A', fiable: true, motivo: '', manana: 2.2, mediodia: 2.1, tarde: 2.1, tardeFrenteManana: -5, dias: 28 },
               { idTec: 2, nombre: 'Técnico B', fiable: false, motivo: 'cierra por tandas', manana: null, mediodia: null, tarde: null, tardeFrenteManana: null, dias: 21 }],
    meses: [], ultimaTaller: { idTec: null, nombre: 'Todo el taller', ultimaMediana: '17:14', pctSinCierreDesde1700: 33, pctSinCierreDesde1730: 68, puntosHora1718: 1.02, puntosHora173018: 0.41, frenteManana: -50, dias: 20 },
    ultimaTecnicos: [] },
  evolucionRitmo: { agrupacion: 'semana', etiquetas: ['2-nov'], series: [{ nombre: 'Puntos por jornada', valores: [15] }, { nombre: 'Teléfonos por jornada', valores: [9.7] }] },
  revisar: [],
}

describe('Productividad (1.15.0)', () => {
  it('tarjetas, por técnico, de dónde salen los puntos, horas extra y ritmo del día', async () => {
    server.use(http.get('*/api/estadisticas/productividad', () => HttpResponse.json(prod)))
    renderConProviders(<PestanaProductividad periodo="semana:2026-12-07" agrupacion="semana" onAgrupacion={() => {}} />, { sesion: SESION_ADMIN })
    expect(await screen.findByRole('region', { name: 'Horas extra' })).toBeInTheDocument()
    expect(within(screen.getByRole('table', { name: 'Por técnico' })).getByText('18,4')).toBeInTheDocument()
    expect(screen.getByRole('img', { name: /Técnico A: 18,4 puntos por jornada/ })).toBeInTheDocument()
    expect(within(screen.getByRole('table', { name: 'Horas extra' })).getByText('2,10')).toBeInTheDocument()
    expect(screen.getByText(/el taller rinde/)).toHaveTextContent('−27 %')
    const ritmo = screen.getByRole('table', { name: 'Rendimiento a lo largo del día' })
    expect(within(ritmo).getByText('cierra por tandas')).toBeInTheDocument()
    expect(screen.getByText(/El último cierre del día suele ser/)).toHaveTextContent('17:14')
  })
})
```

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/estadisticas/PestanaProductividad.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Escribir `PestanaProductividad`**

`src/modules/estadisticas/PestanaProductividad.tsx`:

```tsx
import type { BarraPuntos } from '@/shared/api/client'
import { useProductividad, type Agrupacion } from './api'
import { avisoPeriodo, fmt, fmtPct, ritmo } from './formato'
import { Lineas, SelectorAgrupacion } from './graficos'
import { Aviso, CLASE_COLOR, Celda, CeldaNum, FilaGrupo, Nota, Pill, Revisar, Tabla, Tarjeta, Tarjetas, Titulo, Vacio } from './piezas'

export const CATEGORIAS: [string, string][] = [['Chasis', '#a15c07'], ['Batería', '#1d4ed8'], ['Cristal', '#0f766e'], ['Pantalla', '#7c3aed'],
  ['Otras piezas', '#be185d'], ['Tareas con comentario', '#475569'], ['Pulido', '#65a30d'], ['Abrir y cerrar', '#0891b2'], ['Láser', '#94a3b8']]

/** Productividad (spec §4.4; plantilla vistaProductividad, ritmoDia, ultimaHora, tablaHorasExtra, barrasPuntos). Sin colores
 *  salvo en horas extra y ritmo del día, como el programa externo. */
export function PestanaProductividad({ periodo, agrupacion, onAgrupacion }: { periodo: string; agrupacion: Agrupacion; onAgrupacion: (a: Agrupacion) => void }) {
  const { data: d, isLoading, isError } = useProductividad(periodo, agrupacion)
  if (isLoading) return <Vacio>Cargando…</Vacio>
  if (isError || !d) return <Vacio>No se pudo cargar este periodo. Vuelve a intentarlo en un momento.</Vacio>
  const p = d.periodo, min = p.minJornadas, t = d.taller, ta = d.tallerAnterior
  const ant = (v: number | null | undefined, dec = 1): [string, string][] => (ta ? [['periodo anterior', fmt(v, dec)]] : [])
  const aviso = avisoPeriodo(p)
  const r = d.ritmo
  const maxPres = Math.max(0, ...r.curva.map((c) => c.horasPresencia))
  const curva = r.curva.filter((c) => c.horasPresencia >= 0.6 * maxPres)
  const maxTotal = Math.max(1, ...d.composicion.map((b) => b.total))
  const ult = d.evolucionRitmo

  return (
    <>
      <div className="text-[17px] font-bold text-azul-medio">Productividad</div>
      <Nota>{p.etiqueta}. Teléfonos y puntos por jornada de 8 horas, en horario normal (un punto son 15 minutos de trabajo estándar); las horas extra, aparte.</Nota>
      <Revisar controles={d.revisar} />
      {aviso && <Aviso><b>{aviso}</b> Los totales no se comparan tal cual con un periodo completo; lo que va por jornada, como estas tarjetas, no cambia con un festivo.</Aviso>}
      <Tarjetas>
        <Tarjeta titulo="Teléfonos por jornada" grande={ritmo(t, min, 'telPorJornada')} cuenta={`${fmt(t.telefonos, 0)} teléfonos en ${fmt(t.jornadas, 1)} jornadas de 8 h`}
          comparaciones={[...ant(ta?.telPorJornada), ['6 meses', fmt(d.taller6m.telPorJornada)]]} />
        <Tarjeta titulo="Puntos por jornada" grande={ritmo(t, min)} cuenta={`${fmt(t.puntos, 0)} puntos`}
          comparaciones={[...ant(ta?.puntosPorJornada), ['6 meses', fmt(d.taller6m.puntosPorJornada)]]} />
        <Tarjeta titulo="Puntos por teléfono (dificultad)" grande={fmt(t.puntosPorTelefono, 2)}
          comparaciones={[...ant(ta?.puntosPorTelefono, 2), ['6 meses', fmt(d.taller6m.puntosPorTelefono, 2)]]} />
        {t.horasExtra > 0 && (
          <Tarjeta titulo="Horas extra" grande={`${fmt(t.horasExtra, 0)} h`} cuenta={`${fmt(t.pctPuntosExtra, 0)} % de los puntos`}
            comparaciones={[['puntos por hora extra', fmt(t.puntosPorHoraExtra, 2)], ['puntos por hora normal', fmt(t.puntosPorHora, 2)], ['teléfonos en extras', fmt(t.telefonosExtra, 0)]]} />
        )}
      </Tarjetas>

      <Titulo>Por técnico</Titulo>
      <Tabla etiqueta="Por técnico" cabeceras={['Técnico', 'Teléfonos en horario normal', 'Jornadas', 'Tel./jornada', 'Puntos/jornada', 'Puntos/teléfono', 'Puntos/jornada 6 m.']}>
        {d.grupos.map((g) => (
          <Bloque key={g.id} nombre={g.nombre} columnas={7}>
            {g.tecnicos.filter((f) => f.kpi.telefonos || f.kpi.puntos).map((f) => (
              <tr key={f.idTec}>
                <Celda>{f.nombre}{f.papel === 'POSVENTA' && <Pill>posventa</Pill>}</Celda>
                <CeldaNum>{fmt(f.kpi.telefonos, 0)}</CeldaNum><CeldaNum>{fmt(f.kpi.jornadas, 1)}</CeldaNum>
                <CeldaNum>{ritmo(f.kpi, min, 'telPorJornada')}</CeldaNum><CeldaNum className="font-bold">{ritmo(f.kpi, min)}</CeldaNum>
                <CeldaNum>{fmt(f.kpi.puntosPorTelefono, 2)}</CeldaNum><CeldaNum className="text-azul-gris">{fmt(f.referencia?.puntosPorJornada)}</CeldaNum>
              </tr>
            ))}
            <tr className="bg-[#f8fafc] font-bold">
              <Celda>Todo el grupo</Celda><CeldaNum>{fmt(g.total.telefonos, 0)}</CeldaNum><CeldaNum>{fmt(g.total.jornadas, 1)}</CeldaNum>
              <CeldaNum>{ritmo(g.total, min, 'telPorJornada')}</CeldaNum><CeldaNum>{ritmo(g.total, min)}</CeldaNum>
              <CeldaNum>{fmt(g.total.puntosPorTelefono, 2)}</CeldaNum><CeldaNum className="text-azul-gris">{fmt(g.referencia.puntosPorJornada)}</CeldaNum>
            </tr>
          </Bloque>
        ))}
      </Tabla>
      <Nota>Sin colores: el seguimiento de cada uno frente a su objetivo está en Equipo. Puntos por jornada = teléfonos por jornada × puntos por teléfono: quien hace más chasis o anota más tareas por teléfono hace más puntos con menos teléfonos. La posventa no entra en «Todo el grupo».</Nota>

      <Titulo>De dónde salen los puntos de cada técnico</Titulo>
      <Nota>Puntos por jornada separados por tipo de trabajo, en el periodo elegido. Explica por qué alguien hace más puntos con menos teléfonos: más chasis, más tareas anotadas o menos trabajos ligeros (abrir y cerrar, pulido).</Nota>
      <div className="flex flex-col gap-1.5 rounded-xl border border-borde-input bg-white px-3.5 py-3">
        {d.composicion.map((b) => <Barra key={b.ambitoId} b={b} maxTotal={maxTotal} />)}
        <div className="mt-1.5 flex flex-wrap gap-3 text-[11.5px] text-azul-gris">
          {CATEGORIAS.map(([n, c]) => <span key={n}><i className="mr-1.5 inline-block h-2.5 w-2.5 align-middle" style={{ background: c }} />{n}</span>)}
        </div>
      </div>
      <Nota>La suma de los tramos es exactamente los puntos por jornada de la tabla.</Nota>

      {d.horasExtra.length > 0 && (
        <>
          <Titulo>Horas extra</Titulo>
          <Nota>Lo cerrado después de la salida de cada técnico (más 15 minutos), sábados, domingos, festivos y días que su horario no trabaja. Las horas se estiman desde su hora de salida (el sábado, desde las 8:30) hasta su último cierre.</Nota>
          <Tabla etiqueta="Horas extra" cabeceras={['Técnico', 'Horas extra', 'Teléfonos', 'Puntos', 'Puntos por hora extra', 'Puntos por hora normal']}>
            {d.horasExtra.map((h) => {
              const x = h.kpi.puntosPorHoraExtra, n = h.kpi.puntosPorHora
              const cls = x != null && n ? (x >= n * 1.15 ? CLASE_COLOR.bueno : x <= n * 0.85 ? CLASE_COLOR.malo : undefined) : undefined
              return (
                <tr key={h.idTec}>
                  <Celda>{h.nombre}{h.apoyo && <Pill>apoyo</Pill>}</Celda><CeldaNum>{fmt(h.kpi.horasExtra)}</CeldaNum>
                  <CeldaNum>{fmt(h.kpi.telefonosExtra, 0)}</CeldaNum><CeldaNum>{fmt(h.kpi.puntosExtra)}</CeldaNum>
                  <CeldaNum className={cls}>{fmt(x, 2)}</CeldaNum><CeldaNum>{fmt(n, 2)}</CeldaNum>
                </tr>
              )
            })}
          </Tabla>
          <Nota>En verde, quien rinde claramente más por hora en extras que en su horario normal; en rojo, claramente menos. Con pocas horas, mejor mirar el mes.</Nota>
        </>
      )}

      <Titulo>Rendimiento a lo largo del día</Titulo>
      <Nota>Últimas 8 semanas, de lunes a jueves y en horario normal: puntos por hora y técnico en cada media hora. Por la tarde (desde las 15:00) el taller rinde <b>{fmtPct(r.taller.tardeFrenteManana)}</b> frente a la mañana: {fmt(r.taller.tarde, 2)} puntos por hora, frente a {fmt(r.taller.manana, 2)}.</Nota>
      {curva.length > 1 && <Lineas etiquetas={curva.map((c) => (c.hora.endsWith(':00') ? `${Number(c.hora.slice(0, 2))} h` : ''))} series={[{ nombre: 'Taller', valores: curva.map((c) => c.puntosPorHora) }]} />}
      <Tabla etiqueta="Rendimiento a lo largo del día" cabeceras={['Técnico', 'Mañana', '14-15 h', 'Tarde', 'Tarde frente a mañana', 'Jornadas usadas']}>
        {r.tecnicos.map((f) => (
          <tr key={f.idTec ?? f.nombre} className={f.fiable ? undefined : 'text-texto-suave'}>
            <Celda>{f.nombre}{!f.fiable && <Pill>{f.motivo}</Pill>}{f.fiable && f.tarde == null && <Pill>sin tarde</Pill>}</Celda>
            <CeldaNum>{f.fiable ? fmt(f.manana, 2) : '–'}</CeldaNum><CeldaNum>{f.fiable ? fmt(f.mediodia, 2) : '–'}</CeldaNum>
            <CeldaNum>{f.fiable ? fmt(f.tarde, 2) : '–'}</CeldaNum>
            <CeldaNum className={f.fiable && f.tardeFrenteManana != null ? (f.tardeFrenteManana <= -30 ? CLASE_COLOR.malo : f.tardeFrenteManana >= -10 ? CLASE_COLOR.bueno : undefined) : undefined}>
              {f.fiable ? fmtPct(f.tardeFrenteManana) : '–'}
            </CeldaNum>
            <CeldaNum>{f.dias}</CeldaNum>
          </tr>
        ))}
      </Tabla>
      {r.meses.length > 0 && (
        <>
          <h3 className="mt-2 text-[13px] font-bold text-azul-medio">Mes a mes, taller</h3>
          <Tabla etiqueta="Mes a mes, taller" cabeceras={['Mes', 'Mañana', 'Tarde', 'Tarde frente a mañana', 'Jornadas usadas']}>
            {r.meses.map((m) => (
              <tr key={m.mes}><Celda>{m.mes}</Celda><CeldaNum>{fmt(m.manana, 2)}</CeldaNum><CeldaNum>{fmt(m.tarde, 2)}</CeldaNum>
                <CeldaNum>{fmtPct(m.tardeFrenteManana)}</CeldaNum><CeldaNum>{m.dias}</CeldaNum></tr>
            ))}
          </Tabla>
        </>
      )}
      {r.ultimaTaller.ultimaMediana && (
        <>
          <h3 className="mt-2 text-[13px] font-bold text-azul-medio">La última hora: de 17:00 a 18:00 (lunes y martes)</h3>
          <Nota>
            Ya no salen envíos, pero la jornada sigue hasta las 18:00. En las últimas 8 semanas, el taller produce <b>{fmt(r.ultimaTaller.puntosHora1718, 2)} puntos por hora</b> de 17:00 a 18:00 ({fmtPct(r.ultimaTaller.frenteManana)} frente a la mañana) y {fmt(r.ultimaTaller.puntosHora173018, 2)} de 17:30 a 18:00.
            {' '}El último cierre del día suele ser a las <b>{r.ultimaTaller.ultimaMediana}</b>: en el {fmt(r.ultimaTaller.pctSinCierreDesde1700, 0)} % de las jornadas no hay ningún cierre después de las 17:00, y en el {fmt(r.ultimaTaller.pctSinCierreDesde1730, 0)} %, ninguno después de las 17:30.
          </Nota>
          {r.ultimaTecnicos.some((u) => u.dias >= 4 && u.ultimaMediana) && (
            <Tabla etiqueta="La última hora por técnico" cabeceras={['Técnico', 'Último cierre (mediana)', 'Días sin cierre desde las 17:00', 'Desde las 17:30', 'Puntos por hora 17-18 h', '17:30-18 h', 'Frente a su mañana', 'Días']}>
              {r.ultimaTecnicos.filter((u) => u.dias >= 4 && u.ultimaMediana).map((u) => (
                <tr key={u.idTec ?? u.nombre}>
                  <Celda>{u.nombre}</Celda><CeldaNum>{u.ultimaMediana}</CeldaNum>
                  <CeldaNum className={(u.pctSinCierreDesde1700 ?? 0) >= 40 ? CLASE_COLOR.malo : undefined}>{fmt(u.pctSinCierreDesde1700, 0)} %</CeldaNum>
                  <CeldaNum className={(u.pctSinCierreDesde1730 ?? 0) >= 75 ? CLASE_COLOR.malo : (u.pctSinCierreDesde1730 ?? 100) <= 35 ? CLASE_COLOR.bueno : undefined}>{fmt(u.pctSinCierreDesde1730, 0)} %</CeldaNum>
                  <CeldaNum>{fmt(u.puntosHora1718, 2)}</CeldaNum><CeldaNum>{fmt(u.puntosHora173018, 2)}</CeldaNum>
                  <CeldaNum className={(u.frenteManana ?? 0) <= -50 ? CLASE_COLOR.malo : undefined}>{fmtPct(u.frenteManana)}</CeldaNum><CeldaNum>{u.dias}</CeldaNum>
                </tr>
              ))}
            </Tabla>
          )}
        </>
      )}
      <Nota>Cómo se calcula: los puntos de cada teléfono se reparten por el tiempo desde el cierre anterior del técnico (lo que se cierra de golpe no se hizo todo a esa hora); la presencia es su horario del día menos la comida, que se detecta cada día (el hueco más largo entre cierres de 12:30 a 16:30); solo cuentan jornadas completas (cierre antes de las 10:00 y en su última hora y cuarto). No sale para quien cierra casi todo por tandas. Es un dato para hablarlo en el taller, no una sanción.</Nota>

      <Titulo>Evolución del ritmo</Titulo>
      <SelectorAgrupacion valor={agrupacion} onCambio={onAgrupacion} />
      <Lineas etiquetas={ult.etiquetas} series={ult.series} />
      <Nota>Si los puntos suben más que los teléfonos, el trabajo es más difícil (más chasis, más baterías).</Nota>
    </>
  )
}

function Bloque({ nombre, columnas, children }: { nombre: string; columnas: number; children: React.ReactNode }) {
  return (
    <>
      <FilaGrupo columnas={columnas}>{nombre}</FilaGrupo>
      {children}
    </>
  )
}

function Barra({ b, maxTotal }: { b: BarraPuntos; maxTotal: number }) {
  const resumen = `${b.nombre}: ${fmt(b.total)} puntos por jornada (${CATEGORIAS.filter(([c]) => b.porCategoria[c]).map(([c]) => `${c} ${fmt(b.porCategoria[c], 2)}`).join(', ')})`
  return (
    <div className={`grid grid-cols-[150px_1fr_48px] items-center gap-2.5 max-md:grid-cols-[90px_1fr_40px] ${b.media ? 'mb-2' : ''}`}>
      <span className={`truncate ${b.media ? 'font-bold text-azul-medio' : 'font-semibold'}`}>{b.media ? `Media · ${b.nombre.startsWith('Línea') ? 'cristal' : 'reparación'}` : b.nombre}</span>
      <span role="img" aria-label={resumen} className="flex h-3.5 overflow-hidden rounded bg-[#eef1f6]" style={{ width: `${(b.total / maxTotal) * 100}%` }}>
        {CATEGORIAS.map(([c, color]) => (b.porCategoria[c] ? <span key={c} style={{ width: `${(b.porCategoria[c] / b.total) * 100}%`, background: color }} /> : null))}
      </span>
      <span className="text-right font-bold tabular-nums">{fmt(b.total)}</span>
    </div>
  )
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `npm run typecheck && npx vitest run src/modules/estadisticas`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src/modules/estadisticas
git commit -m "feat(estadisticas): pestana Productividad (de donde salen los puntos, horas extra y rendimiento a lo largo del dia)"
```

---

### Task 17: Web — Datos y método con los valores editables

**Files:**
- Create: `src/modules/estadisticas/PestanaMetodo.tsx`, `src/modules/estadisticas/ValoresForm.tsx`, `src/modules/estadisticas/valores.ts`
- Test: `src/modules/estadisticas/valores.test.ts`, `src/modules/estadisticas/ValoresForm.test.tsx`, `src/modules/estadisticas/PestanaMetodo.test.tsx`

**Interfaces:**
- Consumes: `useMetodo`, `useValores`, `useGuardarValores`.
- Produces:
  - `valores.ts`: `NOMBRES_TAREAS: [clave, nombre, nota?][]` (las 16 tareas, en el orden de `Valores.TAREAS`), `NOMBRES_COMBINACION` (los 5 parámetros), `ejemplos(v: Record<string, number>)` (`{ bateriaPantalla, chasisBateria, chasisPantallaTresOtros }`), `leerNumero(texto)` (coma o punto, null si no vale), `fmtValor(v)` (hasta 3 decimales, sin ceros de la derecha: «0,625», «3», «0,5»);
  - `ValoresForm()`;
  - `PestanaMetodo()`.

Contenido de Datos y método (spec §4.5; plantilla `vistaDatos`, `calibracion` y `tablaAnotacionTodos`):
1. **«De dónde salen los datos»:** Taller (ERP: trabajos cerrados desde el 11/06/2026, con sus piezas; hasta: `ultimoCierre`), Horarios, Festivos y Cálculo («al abrir la pantalla; se rehace cada 5 minutos o al cambiar valores, papeles u horarios. Semanas de lunes a domingo»; `calculadoA`).
2. **«Controles de los datos»:** Estado (pastilla roja en REVISAR) · Control · Valor · Umbral · Detalle.
3. **«Objetivos de cada técnico»:** por grupo, Técnico · Sus 6 meses · Resto del grupo · Objetivo de puntos/jornada («mantener» si lo es). La posventa: «posventa: sin objetivo de ritmo»; sin objetivo: «sin datos suficientes».
4. **«Cuánto vale cada trabajo»:**
   - el formulario: dos bloques, «Puntos por tarea» y «Cuando hay varias tareas en el mismo teléfono», con los tres ejemplos;
   - «Deshacer» y «Guardar y recalcular»;
   - el texto de qué cambia («1 cambio sin guardar: Chasis 3 → 2,5.»);
   - error si un valor no está entre 0 y 99,99;
   - aviso breve al guardar («Guardado y en el Log. Estadísticas recalculadas.»).
5. **«Calibración de los puntos»:** Tarea · Puntos · Estándar · Medido · Desviación (verde ≤ 20 %, rojo > 20 %) · Base; pastilla «corto a propósito» en «otro».
6. **«Cómo anota cada técnico»** (6 meses, grupo de reparación): Técnico · Piezas por teléfono-día · Con tarea en «otro» · Con lavado de cámara · Lavados frente a lo esperado · Abrir y cerrar por 100 reparaciones · «Otro» sin comentario. Rojo si es 1,5 veces la media del grupo o más (salvo «con lavado» y «abrir y cerrar», sin color).
7. **«Calendario de festivos»:** los próximos, con la nota de que se mantienen en el calendario del ERP.
8. **Plegable «Cómo se calcula cada dato (glosario)»:** los seis párrafos del prototipo (Teléfono, Jornada, Puntos, Horas extra, Festivos y totales, Guion).

- [ ] **Step 1: Escribir las pruebas**

`src/modules/estadisticas/valores.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { ejemplos, fmtValor, leerNumero, NOMBRES_COMBINACION, NOMBRES_TAREAS } from './valores'

const V7 = { bateria: 1, chasis: 3, pantalla: 1.5, otro: 0.75, comb_segunda: 0.5, comb_bateria_chasis: 0.25, comb_tope_otro: 1.5, comb_tope_telefono: 4 }

describe('valores de puntos (1.15.0)', () => {
  it('los ejemplos de la valoración v7', () => {
    expect(ejemplos(V7)).toEqual({ bateriaPantalla: 2, chasisBateria: 3.25, chasisPantallaTresOtros: 4 })
    expect(ejemplos({ ...V7, chasis: 2.5 }).chasisBateria).toBe(2.75)
  })
  it('números con coma o punto y hasta tres decimales', () => {
    expect(leerNumero('2,5')).toBe(2.5)
    expect(leerNumero('0.625')).toBe(0.625)
    expect(leerNumero('')).toBeNull()
    expect(leerNumero('100')).toBeNull()
    expect(leerNumero('-1')).toBeNull()
    expect(fmtValor(0.625)).toBe('0,625')
    expect(fmtValor(3)).toBe('3')
  })
  it('todas las claves de la migración', () => {
    expect(NOMBRES_TAREAS.map(([k]) => k)).toEqual(['bateria', 'chasis', 'pantalla', 'glass', 'marco', 'puerto_carga', 'camara', 'face_id',
      'digitalizador', 'tapa', 'otro', 'pulido', 'laser', 'abrir', 'cerrar', 'revision'])
    expect(NOMBRES_COMBINACION.map(([k]) => k)).toEqual(['comb_segunda', 'comb_bateria_chasis', 'comb_tope_otro', 'comb_tope_telefono', 'union_dias'])
  })
})
```

`src/modules/estadisticas/ValoresForm.test.tsx`:

```tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import { renderConProviders, SESION_ADMIN } from '@/test/render'
import { server } from '@/test/server'
import { ValoresForm } from './ValoresForm'

const valores = Object.entries({ bateria: 1, chasis: 3, pantalla: 1.5, glass: 0.625, marco: 0.625, puerto_carga: 1.5, camara: 0.7, face_id: 1,
  digitalizador: 1, tapa: 1, otro: 0.75, pulido: 0.75, laser: 0.25, abrir: 0.375, cerrar: 0.375, revision: 0.2, comb_segunda: 0.5,
  comb_bateria_chasis: 0.25, comb_tope_otro: 1.5, comb_tope_telefono: 4, union_dias: 3 }).map(([clave, puntos]) => ({ clave, puntos }))

describe('valores editables (1.15.0)', () => {
  it('cambiar el chasis dice qué cambia, recalcula los ejemplos y guarda solo eso', async () => {
    let cuerpo: unknown = null
    server.use(
      http.get('*/api/valores-dificultad', () => HttpResponse.json(valores)),
      http.put('*/api/valores-dificultad', async ({ request }) => { cuerpo = await request.json(); return new HttpResponse(null, { status: 200 }) }),
    )
    renderConProviders(<ValoresForm />, { sesion: SESION_ADMIN })
    const chasis = await screen.findByLabelText(/^Chasis/)
    await userEvent.clear(chasis)
    await userEvent.type(chasis, '2,5')
    expect(screen.getByText('1 cambio sin guardar: Chasis 3 → 2,5.')).toBeInTheDocument()
    expect(screen.getByTestId('ejemplo-chasis-bateria')).toHaveTextContent('2,75')
    await userEvent.click(screen.getByRole('button', { name: 'Guardar y recalcular' }))
    expect(cuerpo).toEqual([{ clave: 'chasis', puntos: 2.5 }])
  })

  it('un valor fuera de rango no deja guardar', async () => {
    server.use(http.get('*/api/valores-dificultad', () => HttpResponse.json(valores)))
    renderConProviders(<ValoresForm />, { sesion: SESION_ADMIN })
    const pulido = await screen.findByLabelText(/^Pulido/)
    await userEvent.clear(pulido)
    await userEvent.type(pulido, '120')
    expect(screen.getByText('Hay un valor no válido (de 0 a 99,99).')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Guardar y recalcular' })).toBeDisabled()
  })
})
```

`src/modules/estadisticas/PestanaMetodo.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import { HttpResponse, http } from 'msw'
import { describe, expect, it } from 'vitest'
import type { EstMetodo } from '@/shared/api/client'
import { renderConProviders, SESION_ADMIN } from '@/test/render'
import { server } from '@/test/server'
import { PestanaMetodo } from './PestanaMetodo'

const metodo: EstMetodo = {
  calculadoA: '12:40', datosDesde: '2026-06-11', ultimoCierre: '15/12/2026 12:31',
  controles: [
    { estado: 'REVISAR', control: 'Técnicos con muchos menos días de lo normal en la última semana', valor: '1', umbral: '0', detalle: 'Técnico B: 0 días (lo normal, 5).' },
    { estado: 'OK', control: 'Líneas duplicadas quitadas', valor: '14', umbral: 'informativo', detalle: '' },
  ],
  objetivos: [
    { idTec: 1, nombre: 'Técnico A', grupo: 'reparacion', papel: 'REPARACION', objetivo: { nivel: 15, resto: 17, objetivo: 16, mantener: false } },
    { idTec: 3, nombre: 'Técnico P', grupo: 'reparacion', papel: 'POSVENTA', objetivo: null },
  ],
  calibracion: [
    { tarea: 'Batería', puntos: 1, estandarMin: 15, medidoMin: 20, desviacionPct: 33.3, base: '4 técnicos', porUnidades: false },
    { tarea: 'Chasis', puntos: 3, estandarMin: 45, medidoMin: null, desviacionPct: null, base: 'sin datos suficientes', porUnidades: false },
  ],
  anotacion: [
    { ambitoId: 'tec:1', nombre: 'Técnico A', media: false, telefonos: 120, lineasPorTelefono: 1.5, pctTareaComentada: 30, pctLavado: 6, lavadoFrenteEsperado: 1, abrirCerrarPor100: 7, pctOtroSinComentario: 2 },
    { ambitoId: 'grupo:reparacion', nombre: 'Media del grupo', media: true, telefonos: 600, lineasPorTelefono: 1.5, pctTareaComentada: 18, pctLavado: 6, lavadoFrenteEsperado: 1, abrirCerrarPor100: 7, pctOtroSinComentario: 3 },
  ],
  proximosFestivos: [{ fecha: '2026-12-25', nombre: 'Natividad del Senor' }],
}

describe('Datos y método (1.15.0)', () => {
  it('controles, objetivos, calibración, cómo anota, festivos y glosario', async () => {
    server.use(http.get('*/api/estadisticas/metodo', () => HttpResponse.json(metodo)), http.get('*/api/valores-dificultad', () => HttpResponse.json([])))
    renderConProviders(<PestanaMetodo />, { sesion: SESION_ADMIN })
    const controles = await screen.findByRole('table', { name: 'Controles de los datos' })
    expect(within(controles).getByText('REVISAR')).toBeInTheDocument()
    expect(within(screen.getByRole('table', { name: 'Objetivos de cada técnico' })).getByText('posventa: sin objetivo de ritmo')).toBeInTheDocument()
    const cal = screen.getByRole('table', { name: 'Calibración de los puntos' })
    expect(within(cal).getByText('+33 %')).toHaveClass('bg-[#fde3e1]')
    expect(within(cal).getByText('sin datos suficientes')).toBeInTheDocument()
    const anota = screen.getByRole('table', { name: 'Cómo anota cada técnico' })
    expect(within(anota).getByText('30 %')).toHaveClass('bg-[#fde3e1]')       // 30 ≥ 1,5 × 18
    expect(screen.getByText('Viernes 25 de diciembre de 2026')).toBeInTheDocument()
    expect(screen.getByText('Cómo se calcula cada dato (glosario)')).toBeInTheDocument()
  })
})
```
- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/estadisticas/valores.test.ts src/modules/estadisticas/ValoresForm.test.tsx src/modules/estadisticas/PestanaMetodo.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Escribir `valores.ts` y `ValoresForm`**

`src/modules/estadisticas/valores.ts`:

```ts
/** Valores de puntos de la valoración v7 (1.15.0, spec §5.4). Un punto son 15 minutos de trabajo estándar. */

export const NOMBRES_TAREAS: [string, string, string?][] = [
  ['bateria', 'Batería'], ['chasis', 'Chasis'], ['pantalla', 'Pantalla'], ['glass', 'Glass'], ['marco', 'Marco'],
  ['puerto_carga', 'Puerto de carga'], ['camara', 'Cámara'], ['face_id', 'Face ID'], ['digitalizador', 'Digitalizador'],
  ['tapa', 'Tapa trasera'], ['otro', 'Otro (lavado, altavoz…)', 'máximo por teléfono, abajo'], ['pulido', 'Pulido'], ['laser', 'Láser'],
  ['abrir', 'Abrir', 'solo si no hay otro trabajo en la reparación'], ['cerrar', 'Cerrar', 'ídem'], ['revision', 'Revisión NSYS', 'se usará más adelante'],
]

export const NOMBRES_COMBINACION: [string, string, string][] = [
  ['comb_segunda', 'Segunda tarea principal', 'factor: 0,5 = a la mitad'],
  ['comb_bateria_chasis', 'Batería o tapa con chasis', 'puntos que añade'],
  ['comb_tope_otro', 'Máximo de «otro» por reparación', 'puntos'],
  ['comb_tope_telefono', 'Máximo por reparación', 'puntos'],
  ['union_dias', 'Días de hueco para que sea la misma reparación', 'días'],
]

export function leerNumero(texto: string): number | null {
  const t = texto.trim().replace(',', '.')
  if (t === '' || !/^\d+(\.\d{1,3})?$/.test(t)) return null
  const v = Number(t)
  return v >= 0 && v <= 99.99 ? v : null
}

export function fmtValor(v: number): string {
  return v.toLocaleString('es-ES', { maximumFractionDigits: 3 })
}

/** Los tres ejemplos de VALORACION_V7 §3, con los valores que haya en pantalla. */
export function ejemplos(v: Record<string, number>) {
  const combinar = (principales: string[], otros: number) => {
    const ord = [...principales].sort((a, b) => v[b] - v[a])
    let p = 0
    ord.forEach((t, i) => {
      if (i === 0) p += v[t]
      else p += ord[0] === 'chasis' && (t === 'bateria' || t === 'tapa') ? v.comb_bateria_chasis : v[t] * v.comb_segunda
    })
    p += Math.min(otros * v.otro, v.comb_tope_otro)
    return Math.min(p, v.comb_tope_telefono)
  }
  return {
    bateriaPantalla: combinar(['bateria', 'pantalla'], 0),
    chasisBateria: combinar(['chasis', 'bateria'], 0),
    chasisPantallaTresOtros: combinar(['chasis', 'pantalla'], 3),
  }
}
```

`src/modules/estadisticas/ValoresForm.tsx`:

```tsx
import { useEffect, useMemo, useState } from 'react'
import { useAlerta } from '@/shared/ui/AlertaProvider'
import { useGuardarValores, useValores } from './api'
import { ejemplos, fmtValor, leerNumero, NOMBRES_COMBINACION, NOMBRES_TAREAS } from './valores'

/** «Cuánto vale cada trabajo» (spec §4.5 punto 4): sustituye al ⚙ Valores del cliente de escritorio. Al guardar, el
 *  servidor lo apunta en el Log y rehace la foto con todo el histórico. */
export function ValoresForm() {
  const { data } = useValores()
  const guardar = useGuardarValores()
  const { mostrarAviso, mostrarError } = useAlerta()
  const guardados = useMemo(() => Object.fromEntries((data ?? []).map((v) => [v.clave, v.puntos])), [data])
  const [textos, setTextos] = useState<Record<string, string>>({})
  useEffect(() => { setTextos(Object.fromEntries(Object.entries(guardados).map(([k, v]) => [k, fmtValor(v)]))) }, [guardados])

  const leidos = Object.fromEntries(Object.entries(textos).map(([k, t]) => [k, leerNumero(t)]))
  const malos = Object.values(leidos).some((v) => v == null)
  const nombre = (k: string) => NOMBRES_TAREAS.find(([c]) => c === k)?.[1] ?? NOMBRES_COMBINACION.find(([c]) => c === k)?.[1] ?? k
  const cambios = Object.keys(leidos).filter((k) => leidos[k] != null && leidos[k] !== guardados[k])
  const ej = malos ? null : ejemplos(leidos as Record<string, number>)
  const que = malos ? 'Hay un valor no válido (de 0 a 99,99).' : cambios.length
    ? `${cambios.length} cambio${cambios.length === 1 ? '' : 's'} sin guardar: ${cambios.map((k) => `${nombre(k)} ${fmtValor(guardados[k])} → ${fmtValor(leidos[k]!)}`).join('; ')}.`
    : 'Sin cambios.'

  const campo = ([k, n, nota]: [string, string, string?]) => (
    <div key={k} className="grid grid-cols-[1fr_76px] items-center gap-2.5">
      <label htmlFor={`valor-${k}`} className="text-[12.5px]">{n}{nota && <small className="block text-[11px] text-azul-gris">{nota}</small>}</label>
      <input id={`valor-${k}`} inputMode="decimal" value={textos[k] ?? ''} onChange={(e) => setTextos((t) => ({ ...t, [k]: e.target.value }))}
        className={`h-[30px] w-full rounded-md border px-2 text-right text-[13px] ${leidos[k] !== guardados[k] ? 'border-[#1d4ed8] bg-[#eef4ff]' : 'border-borde-input'}`} />
    </div>
  )

  return (
    <form className="flex flex-col gap-2.5" onSubmit={(e) => {
      e.preventDefault()
      guardar.mutate(cambios.map((k) => ({ clave: k, puntos: leidos[k]! })), {
        onSuccess: () => mostrarAviso('Guardado y en el Log. Estadísticas recalculadas.'),
        onError: () => mostrarError('No se pudieron guardar los valores. Vuelve a intentarlo.'),
      })
    }}>
      <div className="grid grid-cols-2 gap-3.5 max-md:grid-cols-1">
        <fieldset className="flex flex-col gap-1.5 rounded-xl border border-borde-input bg-white px-3.5 py-3">
          <legend className="sr-only">Puntos por tarea</legend>
          <h3 className="mb-1 text-[13px] font-bold text-azul-medio">Puntos por tarea</h3>
          {NOMBRES_TAREAS.map(campo)}
        </fieldset>
        <fieldset className="flex flex-col gap-1.5 rounded-xl border border-borde-input bg-white px-3.5 py-3">
          <legend className="sr-only">Varias tareas en el mismo teléfono</legend>
          <h3 className="mb-1 text-[13px] font-bold text-azul-medio">Cuando hay varias tareas en el mismo teléfono</h3>
          {NOMBRES_COMBINACION.map(campo)}
          {ej && (
            <p className="mt-1.5 text-xs leading-relaxed text-azul-gris">
              Ejemplos con los valores de ahora: batería + pantalla = <b>{fmtValor(ej.bateriaPantalla)}</b> · chasis + batería ={' '}
              <b data-testid="ejemplo-chasis-bateria">{fmtValor(ej.chasisBateria)}</b> · chasis + pantalla + lavado + altavoz + botonera = <b>{fmtValor(ej.chasisPantallaTresOtros)}</b>.
            </p>
          )}
        </fieldset>
      </div>
      <div className="flex flex-wrap items-center justify-end gap-2.5">
        <span className="mr-auto text-xs text-azul-gris" aria-live="polite">{que}</span>
        <button type="button" className="h-[34px] rounded-lg border border-[#b8c2d3] bg-white px-3.5 font-semibold disabled:opacity-45"
          disabled={!cambios.length && !malos} onClick={() => setTextos(Object.fromEntries(Object.entries(guardados).map(([k, v]) => [k, fmtValor(v)])))}>Deshacer</button>
        <button type="submit" className="h-9 rounded-3xl bg-azul-noche px-5 font-bold text-crema disabled:opacity-45"
          disabled={!cambios.length || malos || guardar.isPending}>Guardar y recalcular</button>
      </div>
    </form>
  )
}
```

> Mirar en `src/shared/ui/AlertaProvider.tsx` cómo se llaman sus funciones (`mostrarError` existe; el aviso breve puede ser `mostrarAviso`, `avisar` o el componente `AvisoBreve`). Usar la del proyecto: el texto es el de arriba.

- [ ] **Step 4: Escribir `PestanaMetodo`**

`src/modules/estadisticas/PestanaMetodo.tsx`:

```tsx
import type { EstMetodo } from '@/shared/api/client'
import { useMetodo } from './api'
import { fechaLarga, fmt, fmtPct, mayus } from './formato'
import { CLASE_COLOR, Celda, CeldaNum, FilaGrupo, Nota, Pill, Tabla, Titulo, Vacio } from './piezas'
import { ValoresForm } from './ValoresForm'

const GRUPOS: [string, string][] = [['cristal', 'Línea de cristal'], ['reparacion', 'Reparación (batería, chasis y posventa)']]

/** Datos y método (spec §4.5; plantilla vistaDatos, calibracion y tablaAnotacionTodos). */
export function PestanaMetodo() {
  const { data: m, isLoading, isError } = useMetodo()
  if (isLoading) return <Vacio>Cargando…</Vacio>
  if (isError || !m) return <Vacio>No se pudo cargar. Vuelve a intentarlo en un momento.</Vacio>
  return (
    <>
      <div className="text-[17px] font-bold text-azul-medio">Datos y método</div>
      <Nota>De dónde sale cada dato, qué controles pasa, el objetivo de cada técnico, cuánto vale cada trabajo y cómo se calcula todo.</Nota>

      <Titulo>De dónde salen los datos</Titulo>
      <Tabla etiqueta="De dónde salen los datos" cabeceras={['Datos', 'Fuente', 'Hasta']}>
        <tr><Celda>Taller: reparaciones, glass y pulidos</Celda><Celda className="whitespace-normal">ERP: trabajos cerrados desde el 11/06/2026, con sus piezas</Celda><Celda>{m.ultimoCierre ?? '–'}</Celda></tr>
        <tr><Celda>Horarios</Celda><Celda className="whitespace-normal">Gestión › Usuarios (horario de cada técnico; sin horario propio, el del taller)</Celda><Celda>—</Celda></tr>
        <tr><Celda>Festivos</Celda><Celda className="whitespace-normal">Calendario de festivos del ERP (el mismo que usa Pedidos)</Celda><Celda>—</Celda></tr>
        <tr><Celda>Cálculo</Celda><Celda className="whitespace-normal">Al abrir la pantalla; se rehace cada 5 minutos o al cambiar valores, papeles u horarios. Semanas de lunes a domingo</Celda><Celda>{m.calculadoA}</Celda></tr>
      </Tabla>

      <Titulo>Controles de los datos</Titulo>
      <Nota>REVISAR: mirarlo antes de sacar conclusiones.</Nota>
      <Tabla etiqueta="Controles de los datos" cabeceras={['Estado', 'Control', 'Valor', 'Umbral', 'Detalle']}>
        {m.controles.map((c) => (
          <tr key={c.control}>
            <Celda><Pill tono={c.estado === 'REVISAR' ? 'rojo' : 'gris'}>{c.estado}</Pill></Celda>
            <Celda className="min-w-[220px] whitespace-normal">{c.control}</Celda><CeldaNum>{c.valor}</CeldaNum>
            <Celda>{c.umbral}</Celda><Celda className="min-w-[220px] whitespace-normal">{c.detalle}</Celda>
          </tr>
        ))}
      </Tabla>

      <Titulo>Objetivos de cada técnico</Titulo>
      <Nota>Se recalculan con los últimos 6 meses de cada uno. Si está peor que la media del resto de su grupo (sin contarle a él), el objetivo es la mitad del camino entre su nivel y esa media; si está igual o mejor, mantener su nivel. Hacen falta 20 jornadas; la posventa no tiene objetivo de ritmo.</Nota>
      <Tabla etiqueta="Objetivos de cada técnico" cabeceras={['Técnico', 'Sus 6 meses', 'Resto del grupo', 'Objetivo de puntos/jornada']}>
        {GRUPOS.map(([g, nombre]) => {
          const filas = m.objetivos.filter((o) => o.grupo === g)
          if (!filas.length) return null
          return [
            <FilaGrupo key={g} columnas={4}>{nombre}</FilaGrupo>,
            ...filas.map((o) => (
              <tr key={o.idTec}>
                <Celda>{o.nombre}</Celda>
                {o.objetivo ? (
                  <><CeldaNum>{fmt(o.objetivo.nivel)}</CeldaNum><CeldaNum className="text-azul-gris">{fmt(o.objetivo.resto)}</CeldaNum>
                    <CeldaNum><b>{fmt(o.objetivo.objetivo)}</b>{o.objetivo.mantener && <span className="text-azul-gris"> mantener</span>}</CeldaNum></>
                ) : (
                  <Celda className="text-azul-gris" >{o.papel === 'POSVENTA' ? 'posventa: sin objetivo de ritmo' : 'sin datos suficientes'}</Celda>
                )}
              </tr>
            )),
          ]
        })}
      </Tabla>

      <Titulo>Cuánto vale cada trabajo</Titulo>
      <Nota>Un punto son 15 minutos de trabajo estándar (valoración v7). Al guardar, el cambio queda en el Log y <b>se recalcula todo el histórico</b>, para que las semanas sigan siendo comparables.</Nota>
      <ValoresForm />

      <Calibracion m={m} />
      <ComoAnota m={m} />

      <Titulo>Calendario de festivos</Titulo>
      <Nota>Los de Madrid capital, en el calendario de festivos del ERP (el mismo que usa Pedidos; se mantiene allí). Un festivo no sale como «faltan datos», la semana o el mes con festivo se anuncian, y lo que se trabaje ese día cuenta como horas extra.</Nota>
      <Tabla etiqueta="Calendario de festivos" cabeceras={['Día', 'Festivo']}>
        {m.proximosFestivos.map((f) => (
          <tr key={f.fecha}><Celda>{mayus(fechaLarga(f.fecha))} de {f.fecha.slice(0, 4)}</Celda><Celda>{f.nombre}</Celda></tr>
        ))}
      </Tabla>

      <details className="rounded-xl border border-borde-input bg-white px-3.5 py-2.5">
        <summary className="cursor-pointer font-bold text-azul-medio">Cómo se calcula cada dato (glosario)</summary>
        <div className="mt-2 flex flex-col gap-1.5">
          <Nota><b>Teléfono:</b> una reparación: todo lo que un técnico hace al mismo IMEI con hasta 3 días de hueco (abrir hoy y cerrar mañana es un teléfono). En el taller y en los grupos, la reparación es del teléfono, lo toquen los técnicos que lo toquen.</Nota>
          <Nota><b>Jornada:</b> 8 horas de su horario. Un lunes del taller (9 h) son 1,125 jornadas; un viernes (6 h), 0,75; un día de jornada reducida de 6 h, 0,75. Solo cuentan los días con algún cierre en horario normal.</Nota>
          <Nota><b>Puntos:</b> lo que vale cada trabajo (arriba). Con varias tareas en la misma reparación, la principal de más valor entera y las demás a la mitad; la batería con chasis, +0,25; los «otro», hasta 1,5; el total, hasta 4. Abrir y cerrar solo puntúan si no hay otro trabajo en la reparación.</Nota>
          <Nota><b>Horas extra:</b> lo cerrado después de la salida de cada técnico (más 15 minutos), en sábado, domingo, festivo o en un día que su horario no trabaja. Un cierre antes de la entrada es horario normal.</Nota>
          <Nota><b>Festivos y totales:</b> en un periodo con festivo, los totales salen más bajos sin que nadie trabaje peor; lo que va por jornada no cambia. Por eso los teléfonos se comparan también por día laborable.</Nota>
          <Nota><b>Guion:</b> con menos de 2 jornadas en una semana (4 en un bloque, 8 en un mes, 20 en 6 meses) no se da la cifra ni el color.</Nota>
        </div>
      </details>
    </>
  )
}

function Calibracion({ m }: { m: EstMetodo }) {
  return (
    <>
      <Titulo>Calibración de los puntos</Titulo>
      <Nota>Se comprueba que los puntos siguen valiendo lo que cuestan (últimas 13 semanas). Reparaciones: minutos entre un teléfono y el siguiente del mismo técnico, sin quien cierra por tandas. Cristal: cristales por día de 8 horas frente a la referencia de 12.</Nota>
      <Tabla etiqueta="Calibración de los puntos" cabeceras={['Tarea', 'Puntos', 'Estándar', 'Medido', 'Desviación', 'Base']}>
        {m.calibracion.map((c) => {
          const cls = c.desviacionPct == null ? undefined : Math.abs(c.desviacionPct) > 20 ? CLASE_COLOR.malo : CLASE_COLOR.bueno
          return (
            <tr key={c.tarea}>
              <Celda>{c.tarea}{c.tarea === 'otro' && <Pill>corto a propósito</Pill>}</Celda><CeldaNum>{fmt(c.puntos, 3).replace(/,?0+$/, '')}</CeldaNum>
              <CeldaNum>{c.porUnidades ? '–' : `${fmt(c.estandarMin, 0)} min`}</CeldaNum>
              <CeldaNum>{c.medidoMin == null ? '–' : `${fmt(c.medidoMin, 0)} min`}</CeldaNum>
              <CeldaNum className={cls}>{fmtPct(c.desviacionPct)}</CeldaNum>
              <Celda className="text-azul-gris">{c.base}</Celda>
            </tr>
          )
        })}
      </Tabla>
      <Nota>Verde: dentro del 20 %. Rojo: desviación de más del 20 %, candidata a ajustarse en la próxima revisión trimestral. Los «otro» se pagan por debajo de su tiempo a propósito, porque son lo más fácil de inflar anotando.</Nota>
    </>
  )
}

function ComoAnota({ m }: { m: EstMetodo }) {
  const media = m.anotacion.find((a) => a.media)
  const rojo = (v: number | null | undefined, ref: number | null | undefined) => (v != null && ref != null && ref > 0 && v >= 1.5 * ref ? CLASE_COLOR.malo : undefined)
  return (
    <>
      <Titulo>Cómo anota cada técnico</Titulo>
      <Nota>Grupo de reparación, últimos 6 meses. Separa las diferencias de trabajo de las diferencias de anotación: en rojo, 1,5 veces la media del grupo o más.</Nota>
      <Tabla etiqueta="Cómo anota cada técnico" cabeceras={['Técnico', 'Piezas por teléfono-día', 'Con tarea en «otro»', 'Con lavado de cámara', 'Lavados frente a lo esperado', 'Abrir y cerrar por 100 reparaciones', '«Otro» sin comentario']}>
        {[...m.anotacion.filter((a) => !a.media), ...(media ? [media] : [])].map((a) => (
          <tr key={a.ambitoId} className={a.media ? 'bg-[#f8fafc] font-bold' : undefined}>
            <Celda>{a.nombre}</Celda>
            <CeldaNum className={a.media ? undefined : rojo(a.lineasPorTelefono, media?.lineasPorTelefono)}>{fmt(a.lineasPorTelefono, 2)}</CeldaNum>
            <CeldaNum className={a.media ? undefined : rojo(a.pctTareaComentada, media?.pctTareaComentada)}>{fmt(a.pctTareaComentada, 0)} %</CeldaNum>
            <CeldaNum>{fmt(a.pctLavado, 0)} %</CeldaNum>
            <CeldaNum className={a.media ? undefined : rojo(a.lavadoFrenteEsperado, media?.lavadoFrenteEsperado)}>{fmt(a.lavadoFrenteEsperado, 1)}</CeldaNum>
            <CeldaNum>{fmt(a.abrirCerrarPor100, 0)}</CeldaNum>
            <CeldaNum className={a.media ? undefined : rojo(a.pctOtroSinComentario, media?.pctOtroSinComentario)}>{fmt(a.pctOtroSinComentario, 1)} %</CeldaNum>
          </tr>
        ))}
      </Tabla>
    </>
  )
}
```
- [ ] **Step 5: Comprobar que pasa**

Run: `npm run typecheck && npx vitest run src/modules/estadisticas`
Expected: verde.

- [ ] **Step 6: Commit**

```bash
git add src/modules/estadisticas
git commit -m "feat(estadisticas): Datos y metodo con controles, objetivos, valores editables, calibracion, como anota y festivos"
```

---

### Task 18: Web — «Papel en estadísticas» en Gestión › Usuarios

**Files:**
- Modify: `src/modules/gestion/usuarios/columnas.tsx`, `src/modules/gestion/usuarios/api.ts`, `src/modules/gestion/usuarios/UsuariosPage.tsx`, `src/modules/gestion/usuarios/textos.ts`
- Test: `src/modules/gestion/usuarios/columnas.test.tsx`, `src/modules/gestion/usuarios/UsuariosPage.test.tsx`

**Interfaces:**
- Consumes: `PUT /api/usuarios/{idUsu}/papel-estadistica` (Tarea 12), `UsuarioVista.papelEstadistica`.
- Produces:
  - `useCambiarPapel(): UseMutationResult<void, Error, { idUsu: number; papel: string }>`;
  - `columnasUsuarios({ …, onCambiarPapel })` con una columna `papel` («Papel en estadísticas», `ANCHOS_USUARIOS.papel = 150`) entre «Roles» y la de horario/estado;
  - `PAPELES: [valor, nombre][]` y `MSG_ERROR_PAPEL` en `textos.ts`.

- [ ] **Step 1: Pruebas**

En `columnas.test.tsx`:
- pasar `onCambiarPapel: vi.fn()` en `montar`;
- comprobar que en «Persona A» (`papelEstadistica: 'REPARACION'`) hay un `combobox` con nombre «Papel en estadísticas de Persona A», con valor «Reparación»;
- que elegir «Posventa» llama a `onCambiarPapel(personaA, 'POSVENTA')`;
- que una persona sin `idTec` enseña «sin rol Técnico» y no tiene desplegable.

En `UsuariosPage.test.tsx`: con `http.put('*/api/usuarios/:idUsu/papel-estadistica', …)`, elegir «Apoyo» en la fila de «Persona A»; comprobar que se envía `{ papel: 'APOYO' }` a `/api/usuarios/11/papel-estadistica` y que la lista se recarga (`cargas.n` sube).

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/gestion/usuarios`
Expected: FAIL.

- [ ] **Step 3: Implementar**

`textos.ts`:

```ts
/** 1.15.0: papel de cada técnico en Estadísticas › Rendimiento (spec §4.6). */
export const PAPELES: [string, string][] = [
  ['REPARACION', 'Reparación'], ['CRISTAL', 'Línea de cristal'], ['POSVENTA', 'Posventa'], ['APOYO', 'Apoyo'], ['NO_CUENTA', 'No cuenta'],
]
export const MSG_ERROR_PAPEL = 'No se pudo cambiar el papel en estadísticas.'
```

`api.ts`:

```ts
/** 1.15.0: cambia el papel en estadísticas. El servidor lo apunta en el Log y las estadísticas se recalculan. */
export function useCambiarPapel(): UseMutationResult<void, Error, { idUsu: number; papel: string }> {
  const recargar = useRecargaUsuarios()
  return useMutation({
    mutationFn: async ({ idUsu, papel }: { idUsu: number; papel: string }) => {
      await api.PUT('/api/usuarios/{idUsu}/papel-estadistica', { params: { path: { idUsu } }, body: { papel } })
    },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}
```

`columnas.tsx`: `ANCHOS_USUARIOS` gana `papel: 150`; `Acciones` gana `onCambiarPapel: (u: UsuarioVista, papel: string) => void`; la columna nueva:

```tsx
    {
      id: 'papel',
      header: 'Papel en estadísticas',
      size: ANCHOS_USUARIOS.papel,
      cell: ({ row }) => {
        const u = row.original
        if (u.idTec == null || u.papelEstadistica == null) return <span className="text-texto-sub">sin rol Técnico</span>
        return (
          <select aria-label={`Papel en estadísticas de ${u.nombre}`} value={u.papelEstadistica}
            className="h-7 max-w-full rounded-md border border-borde-input bg-white px-1.5 text-[12.5px]"
            onChange={(e) => onCambiarPapel(u, e.target.value)}>
            {PAPELES.map(([v, n]) => <option key={v} value={v}>{n}</option>)}
          </select>
        )
      },
    },
```

`UsuariosPage.tsx`: `const cambiarPapel = useCambiarPapel()` y, en `columnasUsuarios({...})`:

```tsx
      onCambiarPapel: (u, papel) => {
        setError(null)
        cambiarPapel.mutate({ idUsu: u.idUsu, papel }, { onError: () => setError(MSG_ERROR_PAPEL) })
      },
```

(con el `setError` de la línea de error que ya tiene la página).

- [ ] **Step 4: Comprobar que pasa**

Run: `npm run typecheck && npx vitest run src/modules/gestion`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src/modules/gestion
git commit -m "feat(usuarios): desplegable Papel en estadisticas (sustituye a excluir de estadisticas)"
```

---

### Task 19: Script de comparación con el programa externo (fuera del repo)

Lleva nombres de técnicos y cifras de la empresa: vive en `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\` y **no se sube a ningún repo**. Aquí solo se escribe; se usa en preproducción (ver «Después del plan»).

**Files:**
- Create: `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar.py`, `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\LEEME.md`

**Interfaces:**
- Consumes:
  - `kpi.csv` del programa externo: columnas `ambito`, `tipo_ambito`, `tipo_periodo`, `desde`, `telefonos`, `telefonos_total`, `jornadas`, `puntos`, `puntos_revisiones`, `horas_extra`;
  - `GET /api/estadisticas/periodos` y `GET /api/estadisticas/equipo?periodo=semana:…` del ERP (con un ADMIN de preprod).
- Produces: una tabla por técnico, grupo y taller, y semana, con las diferencias y su motivo conocido (spec §11).

- [ ] **Step 1: Escribir `comparar.py`**

```python
"""Compara las Estadísticas de la 1.15.0 con el programa externo «Calidad del taller» (spec §10.3).

Uso:
    python -I comparar.py --kpi RUTA/kpi.csv --erp https://preprod... --usuario ADMIN --semanas 20
          [--horario-propio "Nombre A,Nombre B"] [--nombres nombres.csv]
La contraseña va en la variable de entorno ERP_PASSWORD. Sale por pantalla y en diferencias.csv.

Tienen que coincidir exactamente, salvo lo que el spec §11 da por bueno:
  - técnicos con horario propio (el script usa el horario del taller con un factor);
  - la semana del 7 al 13 de diciembre de 2026 (el 07/12 es festivo en el ERP y día normal en el script);
  - puntos de más en el ERP en múltiplos de 1,5 (pantalla por rotura propia, que el script pone a 0: subproyecto 3).
Los puntos del script llevan las revisiones de NSYS: se restan (puntos - puntos_revisiones).
"""
import argparse
import csv
import os
import sys
import unicodedata
from datetime import date, timedelta

import requests

CAMPOS = [("telefonos", 0, 0), ("telefonos_total", 0, 0), ("jornadas", 2, 0.011), ("puntos", 2, 0.06), ("horas_extra", 1, 0.06)]


def norm(s):
    s = unicodedata.normalize("NFD", str(s or "").strip().lower())
    return "".join(c for c in s if unicodedata.category(c) != "Mn")


def leer_script(ruta):
    filas = {}
    with open(ruta, encoding="utf-8-sig") as f:
        for r in csv.DictReader(f):
            if r["tipo_periodo"] != "semana":
                continue
            v = lambda c: float(r[c]) if r.get(c) not in (None, "") else 0.0
            filas[(r["ambito"], r["desde"])] = {
                "telefonos": v("telefonos"), "telefonos_total": v("telefonos_total"), "jornadas": v("jornadas"),
                "puntos": v("puntos") - v("puntos_revisiones"), "horas_extra": v("horas_extra")}
    return filas


def sesion(url, usuario, clave):
    s = requests.Session()
    r = s.post(url + "/api/auth/login", json={"usuario": usuario, "password": clave}, timeout=30)
    r.raise_for_status()
    s.headers["Authorization"] = "Bearer " + r.json()["token"]
    return s


def del_erp(k):
    return {"telefonos": k["telefonos"], "telefonos_total": k["telefonosTotal"], "jornadas": k["jornadas"],
            "puntos": k["puntos"], "horas_extra": k["horasExtra"]}


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--kpi", required=True)
    ap.add_argument("--erp", required=True)
    ap.add_argument("--usuario", required=True)
    ap.add_argument("--semanas", type=int, default=20)
    ap.add_argument("--horario-propio", default="")
    ap.add_argument("--nombres", help="CSV nombre_erp;ambito_script para los que no casan solos")
    a = ap.parse_args()
    script = leer_script(a.kpi)
    propios = {norm(x) for x in a.horario_propio.split(",") if x.strip()}
    mapa = {}
    if a.nombres:
        with open(a.nombres, encoding="utf-8-sig") as f:
            for fila in csv.reader(f, delimiter=";"):
                mapa[norm(fila[0])] = fila[1].strip()
    s = sesion(a.erp.rstrip("/"), a.usuario, os.environ["ERP_PASSWORD"])
    base = a.erp.rstrip("/")
    periodos = s.get(base + "/api/estadisticas/periodos", timeout=60).json()
    semanas = [p for p in periodos["otros"] if p["tipo"] == "semana" and not p["enCurso"]][: a.semanas]
    salida, iguales = [], 0
    for p in semanas:
        e = s.get(base + "/api/estadisticas/equipo", params={"periodo": p["id"]}, timeout=120).json()
        lunes = p["desde"]
        con_festivo_0712 = lunes <= "2026-12-07" <= p["hasta"]
        ambitos = [("TALLER", "TALLER", e["taller"])]
        for g in e["grupos"]:
            ambitos.append((g["nombre"], "GRUPO_" + g["id"].split(":")[1], g["total"]))
            for t in g["tecnicos"]:
                ambitos.append((t["nombre"], mapa.get(norm(t["nombre"]), norm(t["nombre"]).split()[0]), t["kpi"]))
        for t in e["apoyo"]:
            ambitos.append((t["nombre"], mapa.get(norm(t["nombre"]), norm(t["nombre"]).split()[0]), t["kpi"]))
        for nombre, amb, k in ambitos:
            py = script.get((amb, lunes))
            if py is None:
                salida.append([lunes, nombre, "(no está en el script)", "", "", ""])
                continue
            erp = del_erp(k)
            for campo, dec, tol in CAMPOS:
                d = erp[campo] - py[campo]
                if abs(d) <= tol:
                    iguales += 1
                    continue
                motivo = ""
                if norm(nombre) in propios:
                    motivo = "horario propio (spec §11)"
                elif con_festivo_0712:
                    motivo = "07/12 festivo en el ERP (spec §11)"
                elif campo == "puntos" and d > 0 and abs(d / 1.5 - round(d / 1.5)) < 0.01:
                    motivo = "¿pantalla por rotura propia? (subproyecto 3)"
                salida.append([lunes, nombre, campo, round(py[campo], dec), round(erp[campo], dec), motivo or "SIN EXPLICAR"])
    with open("diferencias.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f, delimiter=";")
        w.writerow(["semana", "ambito", "campo", "script", "erp", "motivo"])
        w.writerows(salida)
    sin = [x for x in salida if x[-1] == "SIN EXPLICAR"]
    print(f"Comparadas {len(semanas)} semanas: {iguales} cifras iguales, {len(salida)} diferencias, {len(sin)} sin explicar.")
    for x in sin[:40]:
        print("  ", *x)
    return 1 if sin else 0


if __name__ == "__main__":
    sys.exit(main())
```

- [ ] **Step 2: Escribir `LEEME.md`** con los pasos de «Después del plan → comparación» (abajo) y probar que el script arranca: `python -I comparar.py --help`.

No hay commit: es fuera del repo.

---

### Task 20: Versión, E2E, prueba visual y cierre

**Files:**
- Modify: `package.json` (`"version": "1.15.0"`), `.env.e2e.example`
- Create: `tests/e2e/estadisticas.spec.ts`
- Modify (raíz, rama `docs_estadisticas_base`): `docs/superpowers/specs/2026-12-15-estadisticas-base-design.md` (cambios que salieron al hacer el plan)

- [ ] **Step 1: Versión**

En `package.json`, `"version": "1.15.0"`. Run: `npm run typecheck` (sin errores).

- [ ] **Step 2: La E2E**

`tests/e2e/estadisticas.spec.ts`:

```ts
import { expect, test, type APIRequestContext } from '@playwright/test'
import { credenciales } from './credenciales.ts'

/**
 * Estadísticas › Rendimiento (1.15.0, spec 2026-12-15-estadisticas-base). Solo contra PREPRODUCCIÓN (letrero).
 * ESCRIBE y lo deja como estaba (afterAll):
 * - con ADMIN_USER sube 0,25 el valor del pulido y comprueba que las estadísticas se recalculan al momento;
 * - pone a E2E_TEC_PRUEBA el papel APOYO y comprueba que sale en el apoyo.
 * Con E2E_USER comprueba que un técnico recibe 403.
 */
test.describe.configure({ mode: 'serial' })
test.use({ storageState: { cookies: [], origins: [] } })

const LETRERO_PRE = 'PREPRODUCCIÓN · datos de prueba'
type Sesion = { ctx: APIRequestContext; headers: Record<string, string> }
let tec: Sesion | null = null
let adm: Sesion | null = null
let pulidoAntes: number | null = null
let papelAntes: { idUsu: number; papel: string } | null = null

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
    if (adm && pulidoAntes != null) {
      const r = await adm.ctx.put('/api/valores-dificultad', { headers: adm.headers, data: [{ clave: 'pulido', puntos: pulidoAntes }] })
      expect.soft(r.status(), 'limpieza: valor del pulido').toBe(200)
    }
    if (adm && papelAntes) {
      const r = await adm.ctx.put(`/api/usuarios/${papelAntes.idUsu}/papel-estadistica`, { headers: adm.headers, data: { papel: papelAntes.papel } })
      expect.soft(r.status(), 'limpieza: papel').toBe(204)
    }
  } finally {
    await tec?.ctx.dispose()
    await adm?.ctx.dispose()
  }
})

test('un técnico no puede leer las estadísticas', async () => {
  credenciales('E2E_USER', 'E2E_PASS')
  for (const r of ['/api/estadisticas/periodos', '/api/estadisticas/dia', '/api/estadisticas/equipo?periodo=ult7', '/api/estadisticas/metodo'])
    expect((await tec!.ctx.get(r, { headers: tec!.headers })).status(), r).toBe(403)
})

test('el admin ve las cuatro pestañas', async ({ page }) => {
  const admin = credenciales('ADMIN_USER', 'ADMIN_PASS')
  await page.goto('/login')
  await page.getByPlaceholder('Usuario').fill(admin.usuario)
  await page.getByPlaceholder('Contraseña').fill(admin.clave)
  await page.getByRole('button', { name: 'Iniciar Sesión' }).click()
  await expect(page.getByText('FSGR:')).toBeVisible()
  expect(await page.getByText(LETRERO_PRE).isVisible(), `solo corre contra PREPRODUCCIÓN («${LETRERO_PRE}»)`).toBe(true)
  await page.goto('/estadisticas')
  await expect(page.getByRole('heading', { name: 'Rendimiento del taller' })).toBeVisible()
  await expect(page.getByRole('region', { name: /Teléfonos reparados|Teléfonos en horas extra/ })).toBeVisible()
  await page.getByRole('link', { name: 'Equipo' }).click()
  await expect(page.getByRole('table', { name: 'Cada técnico, frente a su objetivo' })).toBeVisible()
  await page.getByRole('link', { name: 'Productividad' }).click()
  await expect(page.getByText('De dónde salen los puntos de cada técnico')).toBeVisible()
  await page.getByRole('link', { name: 'Datos y método' }).click()
  await expect(page.getByRole('table', { name: 'Calibración de los puntos' })).toBeVisible()
})

test('cambiar un valor de puntos recalcula al momento', async () => {
  credenciales('ADMIN_USER', 'ADMIN_PASS')
  const valores = (await (await adm!.ctx.get('/api/valores-dificultad', { headers: adm!.headers })).json()) as { clave: string; puntos: number }[]
  pulidoAntes = valores.find((v) => v.clave === 'pulido')!.puntos
  const equipo = async () => ((await (await adm!.ctx.get('/api/estadisticas/productividad?periodo=ult6m', { headers: adm!.headers })).json()) as
    { composicion: { media: boolean; porCategoria: Record<string, number> }[] }).composicion.filter((b) => b.media)
  const antes = await equipo()
  const conPulido = antes.some((b) => b.porCategoria['Pulido'] > 0)
  test.skip(!conPulido, 'No hay pulidos en los últimos 6 meses de preprod: nada que recalcular')
  expect((await adm!.ctx.put('/api/valores-dificultad', { headers: adm!.headers, data: [{ clave: 'pulido', puntos: pulidoAntes + 0.25 }] })).status()).toBe(200)
  const despues = await equipo()
  expect(despues.map((b) => b.porCategoria['Pulido'])).not.toEqual(antes.map((b) => b.porCategoria['Pulido']))
})

test('el papel APOYO saca al técnico de su grupo', async () => {
  credenciales('ADMIN_USER', 'ADMIN_PASS')
  const nombreTec = process.env.E2E_TEC_PRUEBA
  test.skip(!nombreTec, 'Falta E2E_TEC_PRUEBA')
  const usuarios = (await (await adm!.ctx.get('/api/usuarios', { headers: adm!.headers })).json()) as { idUsu: number; nombre: string; papelEstadistica: string | null }[]
  const u = usuarios.find((x) => x.nombre === nombreTec && x.papelEstadistica)
  if (!u) throw new Error(`No hay una persona con rol Técnico llamada «${nombreTec}»`)
  papelAntes = { idUsu: u.idUsu, papel: u.papelEstadistica! }
  expect((await adm!.ctx.put(`/api/usuarios/${u.idUsu}/papel-estadistica`, { headers: adm!.headers, data: { papel: 'APOYO' } })).status()).toBe(204)
  const e = (await (await adm!.ctx.get('/api/estadisticas/equipo?periodo=ult6m', { headers: adm!.headers })).json()) as
    { grupos: { tecnicos: { nombre: string }[] }[]; apoyo: { nombre: string }[] }
  expect(e.grupos.flatMap((g) => g.tecnicos).some((t) => t.nombre === nombreTec)).toBe(false)
})
```

En `.env.e2e.example`, tras el bloque de `horario-tecnico.spec.ts`:

```
# estadisticas.spec.ts ESCRIBE (1.15.0): con ADMIN_USER sube 0,25 el valor del pulido y pone a E2E_TEC_PRUEBA el papel APOYO;
# afterAll lo deja todo como estaba. Con E2E_USER comprueba el 403 de un técnico. Solo contra preproducción.
```

Run: `npx eslint tests/e2e/estadisticas.spec.ts && npx playwright test --list tests/e2e/estadisticas.spec.ts`
Expected: sin errores; las cuatro pruebas en la lista. Se corre de verdad en preprod, con su turno.

- [ ] **Step 3: Prueba visual de escritorio y de móvil**

Con servidor y web en local contra una base de prueba (o en preprod con su turno), mirar con Playwright:
- **Las cuatro pestañas a 1280 y a 390 px:**
  - a 390, ninguna desplaza la página de lado y las pestañas son un desplegable;
  - las tarjetas van una debajo de otra;
  - las tablas se desplazan dentro de su marco.

  Comparar con el prototipo aprobado.
- **Gestión › Usuarios a 1280, 1366 y 1920 px:** solo cambia la columna «Papel en estadísticas». Renovar sus referencias con el procedimiento de la prueba visual de la 1.6.0 (`docs/superpowers/specs/2026-12-14-movil-fase0-design.md`); fuera de esa columna, 0 px de diferencia.
- **El menú:** un técnico no ve «Estadísticas»; el admin sí.

- [ ] **Step 4: Suites completas y commit de la web**

```bash
cd /c/Users/dev/Documents/wt/servidor-estadisticas-base && mvn -q test 2>&1 | tail -5
cd /c/Users/dev/Documents/wt/web-estadisticas-base && npm run check 2>&1 | tail -8
git add package.json .env.e2e.example tests/e2e/estadisticas.spec.ts
git commit -m "chore: 1.15.0 (Estadisticas, subproyecto 1) y su E2E de preproduccion"
```
Expected: servidor verde; web verde (salvo los preexistentes de la Tarea 0).

- [ ] **Step 5: Llevar al spec lo que cambió al hacer el plan**

En el worktree `C:\Users\dev\Documents\wt\docs-estadisticas-base`, `docs/superpowers/specs/2026-12-15-estadisticas-base-design.md`:
- §5.10: «Trabajo en festivo» es **siempre informativo**, como en el programa externo (allí solo avisaba de un festivo «por confirmar», y en el ERP no los hay);
- §6.1: los nombres de los esquemas de la API (`EstEquipo`, `KpiEstadisticas`…, Tarea 11 Step 7a);
- §9.1: las tablas son `table` del módulo (`piezas.tsx`) y no `DataTable`, porque llevan filas de grupo y de total;
- §4.2: «Hoy» cuenta la parte de jornada que ha pasado (`Jornadas.fraccionHasta`).

```bash
cd /c/Users/dev/Documents/wt/docs-estadisticas-base
git add docs/superpowers/specs/2026-12-15-estadisticas-base-design.md
git commit -m "docs(estadisticas): ajustes del spec al hacer la 1.15.0 (festivo informativo, nombres del contrato, tablas)"
```

- [ ] **Step 6: Apuntar el estado**

En `C:\Users\dev\Documents\Apuntes\versiones.md`, la línea de la 1.15.0: «**En rama (fecha)**: servidor `<sha>`, web `<sha>`, sin subir. Falta: revisión, merge (después de la 1.10.0), turno de preprod (migración + E2E `estadisticas.spec.ts` + comparación con el programa externo) y papeles iniciales con Imad». Sin merge, push ni tags: eso lo decide Imad.

---

## Después del plan (no son tareas de código)

- **Guion de preprod** (`Apuntes/preprod/v1140-preprod.md`):
  1. migración con vista previa (copiar la salida al guion);
  2. servidor y web;
  3. **papeles** de prueba (ver abajo);
  4. E2E `estadisticas.spec.ts`;
  5. revisión a mano de las cuatro pestañas en el PC y en el móvil;
  6. la **comparación** (abajo).
- **Comparación con el programa externo** (spec §10.3), en preprod:
  1. Con la base de preprod recién copiada de producción, descargar su copia del ERP con el `descargar_erp.py` de la copia del programa (`Apuntes/calidad-taller-programa-v10`), cambiando en su `config/config.yaml`:
     - `erp.url` a preprod;
     - `erp.carpeta` a una carpeta local;
     - `salida` y `entradas.publicar` a carpetas locales;
     - `proveedores.activo: false`.

     Contraseña en `ERP_PASSWORD`.
  2. Copiar `H:\Unidades compartidas\Reparaciones\Calidad taller\programa\calidad_taller\datos` (histórico de revisiones) a la copia del programa.
  3. En un entorno virtual con su `requirements.txt`: `python run.py --corte <día de la copia>`.
  4. `python -I comparar.py --kpi <salida>/tablas/kpi.csv --erp <url de preprod> --usuario <admin> --horario-propio "<quien tenga horario propio>"`. Tiene que acabar con **0 sin explicar**. Lo que no se explique es un error del ERP, de la 1.15.0 o del script: se mira uno a uno antes de producción.
- **Guion de producción** (`Apuntes/prod-v1140.md`):
  1. copia (`backup-erp.sh`);
  2. migración (guardar la salida de la vista previa: son los valores para volver atrás);
  3. servidor y web;
  4. **papeles iniciales con Imad**, en Gestión › Usuarios:
     - quién es Línea de cristal, Posventa y Apoyo (la lista del programa externo está en `Apuntes/calidad-taller-migracion-analisis.md`, «Técnicos»);
     - quién queda en No cuenta.
- **Documentación** de módulo + Mermaid + decisión, como cada versión hecha (`docs/modulos/estadisticas.md`).
- **Avisar** a la sesión del horario por técnico de que su `HorarioController` llama ahora a `EstadisticasService.invalidar()`.

