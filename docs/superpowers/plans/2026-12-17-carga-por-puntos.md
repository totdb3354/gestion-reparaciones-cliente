# Carga de técnicos por puntos, objetivos y vista de Rendimiento — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que la carga del panel se mida en puntos v7 (la barra verde, exacta por fila; la de arriba, estimada por asignación), que el 100 % sea el nivel de cada técnico, con objetivo mensual, rol RENDIMIENTO y la vista Estadísticas › Rendimiento.

**Architecture:**
- **Servidor.**
  - Paquete `estadisticas`: el motor v7 (de pieza a tarea, reparaciones de varios días, puntos con combinación, jornadas y horas extra). Se copia tal cual del plan de Estadísticas base (sus tareas 2 a 4), así aquella versión lo encuentra hecho.
  - Paquete nuevo `rendimiento`:
    - piezas puras: `Niveles`, `CalibracionFilas`, `Estimaciones` y `CargaPuntos`;
    - un DAO;
    - un servicio con una tarea cada hora (base del mes, calibración y estimación) y una caché de la vista;
    - un controlador solo para RENDIMIENTO.
  - El endpoint de la carga pasa a puntos y vuelve a la fórmula de antes si el cálculo falla.
- **Web.**
  - El panel enseña los puntos a quien tiene RENDIMIENTO.
  - Gestión › Usuarios gana la casilla RENDIMIENTO y el grupo.
  - Módulo nuevo `src/modules/estadisticas/rendimiento` con las cuatro pestañas del prototipo.

**Tech Stack:**
- Servidor: Java 17, Spring Boot 3.3, JdbcTemplate, MariaDB; JUnit 5, Mockito, MockMvc.
- Web: React 19, TypeScript, TanStack Query, openapi-fetch, Tailwind; Vitest, Testing Library, msw; Playwright.

**Spec:** `docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md` (repo raíz, rama `docs_carga_puntos`, worktree `C:\Users\dev\Documents\wt\docs-carga-puntos`).
**Prototipo aprobado:** `docs/superpowers/specs/assets/2026-12-17-carga-por-puntos-prototipo.html` del mismo worktree. Ábrelo en el navegador (o léelo) antes de cualquier tarea de web. Textos, colores, orden de columnas y comportamiento salen de ahí.
**Reglas v7, en caso de duda:** el programa externo, copiado sin datos en `C:\Users\dev\Documents\Apuntes\calidad-taller-programa-v10\`. Manda su código, salvo lo que el spec deja fuera: pantalla rota propia y revisiones.

> **Cambios del 18/12** (spec `3cb47c7`): un solo equipo con grupos Taller y Apoyo, igualación de glass, marco y láser, y días que
> no viene. Las **Tareas 22-28** adaptan el código ya hecho en las 0-20; no se rehace nada. Orden: 22 → 28 y la **21 la última**.
> Prototipo de los días que no viene: `docs/superpowers/specs/assets/2026-12-18-ausencias-prototipo.html`.

> **Cambios del 21/12** (después de traer `main` con la 1.15.0): esta versión pasa también las Estadísticas de la 1.15.0 a un
> solo equipo, Taller y Apoyo, con la escala de glass igualada. Todo sale junto, sin 1.15.x. Conversión: REPARACION y
> CRISTAL → TALLER; APOYO, NO_CUENTA y POSVENTA → APOYO. La migración se reescribe para una base que ya tiene la 1.15.0.
> La calibración y la igualación de la primera hora cambian las cifras de Estadísticas, y eso se acepta. **Tareas 29-32**,
> antes del «Cierre»; la **21** se amplía y sigue siendo la última. Orden: 29 → 30 → 31 → 32 → 21. El aviso a la sesión
> de «Estadísticas base» de «Después del plan» ya no hace falta: la 1.15.0 está en main y estas tareas la adaptan.

## Global Constraints

- **Versión:** número al salir. Se reserva en `C:\Users\dev\Documents\Apuntes\versiones.md` justo antes de preprod (Tarea 21). Hasta entonces, ni `package.json` ni tags.
- **Va antes que Estadísticas base (1.13.0)** y le adelanta el motor v7, `Dificultad_puntos` en v7 con tres decimales y `Tecnico.PAPEL_ESTADISTICA`.
  - Mismos nombres de paquete, clases, claves y columnas que el plan de aquella: `C:\Users\dev\Documents\wt\docs-estadisticas-base\docs\superpowers\plans\2026-12-15-estadisticas-base.md`.
  - **No se toca ese worktree.** Solo se lee.
- **Valores v7 de partida** (`Dificultad_puntos`, `DECIMAL(5,3)`): bateria 1 · chasis 3 · pantalla 1,5 · glass 0,625 · marco 0,625 · puerto_carga 1,5 · camara 0,7 · face_id 1 · digitalizador 1 · tapa 1 · otro 0,75 · pulido 0,75 · laser 0,25 · abrir 0,375 · cerrar 0,375 · revision 0,2 · comb_segunda 0,5 · comb_bateria_chasis 0,25 · comb_tope_otro 1,5 · comb_tope_telefono 4 · union_dias 3.
- **Estimación de partida** (`Carga_estimacion`): NORMAL 1,14 · CHASIS 3,38 · GLASS 1,43 · PULIDO 0,75.
- **Objetivo:** `nivel + pesoMedia % × (media del resto del equipo − nivel, si es mayor) + pesoMejor % × (mejor del equipo − nivel, si es mayor)`.
  - Valores por defecto: pesoMedia 10, pesoMejor 20, minEquipo 60 jornadas, minObjetivo 20 jornadas.
  - Cambio del 17/12, después de escribir las Tareas 7-13 (spec 6233f0d): el nivel es lo suyo desde la primera jornada (mediana solo sin
    jornadas o «no cuenta»); `minMejor` (40) pasa a `minEquipo` (60, `OBJ_MIN_EQUIPO`): con menos no entra en la media del resto, el
    mejor, la mediana (Reparación y Cristal) ni la fila «Media del grupo». El código de esas tareas aquí es el de antes del cambio.
  - Sin tope.
- **Cambios del 18/12 (Tareas 22-28; spec `3cb47c7`, D12-D14 y §17):**
  - **Un solo equipo.** `Tecnico.PAPEL_ESTADISTICA ENUM('TALLER','APOYO') DEFAULT 'TALLER'`. Todos empiezan en Taller y el apoyo
    se marca a mano. Ya no hay Reparación, Cristal, Posventa ni «no cuenta».
  - **El apoyo es como las horas extra.** No tiene nivel propio (usa la mediana), ni objetivo, ni entra en media, mejor, mediana ni
    en la línea «Taller». Sí cuenta en «lo que genera el taller», aparte.
  - **Igualación de glass, marco y láser el día 1**, después de la calibración. Valores = v7 × R/G, siempre sobre la v7, con 30 días o
    más de cada tipo. Lo puesto a mano manda.
  - **Días que no viene** (tabla `Ausencia`). No son jornada, salen «Ausente» en el panel y la glass automática no les da nada. Se
    quitan solos al registrar desde el formulario.
  - **RENDIMIENTO entra en Gestión › Usuarios.** Ve la lista y el reloj ⏱ (horario y días que no viene); lo demás sigue siendo
    solo ADMIN.
  - **Toda `@SpringBootTest` lleva `@MockBean AusenciaDAO`.** Si no, se cuelga 30 s buscando la base.
  - **La Tarea 21 va la última.**
- **Ventana del nivel:** 6 meses antes del día 1 del mes, nunca antes del **06/07/2026** (`Niveles.SUELO`). Jornada = 8 h. Solo horario laboral (salida + 15 min). Sábados, domingos, festivos y días que no trabaja son hora extra.
- **Hora de Madrid** para todo. La BD guarda las fechas en UTC: se convierten con `Jornada.aMadrid(Timestamp)`.
- **Roles:**
  - RENDIMIENTO es incompatible con TECNICO.
  - El ADMIN lo tiene siempre: `RolesEfectivos` se lo añade, igual que LOGISTICA.
  - Los puntos solo salen del servidor hacia quien tiene RENDIMIENTO.
- **Límite de 15 s por petición, que no se sube.** Objetivo: panel < 1 s y vista < 2 s.
- **El repo es público:** ni nombres de técnicos ni cifras de la empresa en código, pruebas o documentos. En las pruebas, nombres inventados («Técnico A»).
- **Textos** en castellano, sin anglicismos, los del prototipo.
- **Móvil:**
  - ningún ancho fijo nuevo sin su `max-md:`;
  - cada pantalla nueva se comprueba a 390 px;
  - la prueba visual de escritorio da 0 px de diferencia, salvo lo que cambia a propósito (Tarea 21).
- **Git:**
  - commits sin `Co-Authored-By` de Claude, en español y sin acentos en el asunto;
  - no se hace merge, push ni tags sin que Imad lo diga;
  - antes de cualquier merge, `git fetch` (hay sesiones en paralelo).
- **Shell:**
  - Bash para todo, Maven incluido. Maven y el JDK están en `C:\Users\dev\tools` (ya en el PATH de Bash).
  - Código con barras invertidas (expresiones regulares): con Write/Edit, nunca con `cat <<EOF`, porque Bash se come las barras.
- **PC cargado:** `VITEST_MAX_WORKERS=3` al lanzar vitest entero.

## Ficheros

**Servidor** (`gestion-reparaciones-servidor`, worktree `C:\Users\dev\Documents\wt\servidor-carga-puntos`, rama `dev_carga_puntos`).

Abreviaturas:
- `est/` = `src/main/java/com/reparaciones/servidor/estadisticas/`
- `ren/` = `src/main/java/com/reparaciones/servidor/rendimiento/`

Las pruebas van en las carpetas de prueba equivalentes.

| Fichero | Qué | Tarea |
|---|---|---|
| `sql/migracion-carga-puntos.sql`, `sql/crear_bd.sql` | Rol, `Dificultad_puntos` v7 con valor del ERP y a mano, papel, `Carga_estimacion`, `Objetivo_mes`, parámetros, festivos | 1 |
| `est/Valores.java`, `est/Tarea.java`, `est/Papel.java`, `est/FilaTrabajo.java`, `est/Evento.java`, `est/Tareas.java` | Tipos y de pieza a tarea (copia del plan de la 1.13.0) | 2 |
| `est/Reparaciones.java`, `est/Puntos.java` | Reparaciones y valoración v7 (copia) | 3 |
| `est/Jornadas.java` | Jornada y horas extra (copia) | 4 |
| `security/Rol.java`, `security/RolesEfectivos.java`, `administracion/ReglasRoles.java` | Rol RENDIMIENTO | 5 |
| `dao/DificultadPuntosDAO.java`, `controller/DificultadController.java` | Valor del ERP y a mano; tres decimales | 6 |
| `ren/Niveles.java` | Ritmo, nivel, mediana y objetivo | 7 |
| `ren/CalibracionFilas.java` | Minutos medidos por tarea | 8 |
| `ren/TipoAsignacion.java`, `ren/Asignacion.java`, `ren/Estimaciones.java`, `ren/CargaPuntos.java` | Estimación y carga de hoy | 9 |
| `ren/RendimientoDAO.java` | Lecturas y escrituras | 10 |
| `ren/RendimientoService.java`, `ren/TareaRendimiento.java`, `ren/VistaTecnicos.java` | Orquestación, tarea de cada hora, vista | 11 |
| `model/CargaTecnicosRespuesta.java`, `controller/ReparacionController.java`, `service/CargaTecnicos.java` | La carga en puntos | 12 |
| `ren/RendimientoController.java`, `ren/VistasRendimiento.java`, `ren/TextosPuntos.java` | API de la vista | 13 |
| `administracion/UsuarioVista.java`, `UsuariosDAO.java`, `UsuariosController.java` | Papel en Usuarios | 14 |
| `ren/RendimientoService.java`, `ren/RendimientoController.java` (ritmo por rango) | Comparación con el programa externo | 20 |
| `est/Papel.java`, `ren/Niveles.java`, `ren/RendimientoService.java`, `ren/VistaTecnicos.java`, `administracion/UsuarioVista.java`, migración | Un solo equipo; grupos Taller y Apoyo | 22 |
| `dao/AusenciaDAO.java`, `administracion/{Ausencias,AusenciaController}.java`, `service/AusenciaAlRegistrar.java`, `UsuariosController`, `HorarioController`, `GuardadoReparacion`, `PulidoController`, migración | Días que no viene; Usuarios y horario para RENDIMIENTO | 23 |
| `ren/DiasAusente.java`, `ren/Niveles.java`, `ren/RendimientoService.java`, `service/CargaAsignacionesService.java`, `model/CargaTecnicosRespuesta.java`, `controller/{ReparacionController,GlassController}.java` | Efectos del día que no viene | 24 |
| `ren/IgualacionGlass.java`, `ren/{RendimientoService,RendimientoDAO,VistasRendimiento,RendimientoController}.java`, `dao/DificultadPuntosDAO.java`, `controller/DificultadController.java`, migración | Igualación de glass y escala de glass | 25 |
| `docs/modulos/rendimiento-y-carga.md`, `docs/decisiones/2026-12-17-carga-por-puntos.md` | Documentación | 21 |
| Se borran: `util/PuntosCalculo.java`, `model/PuntoEstadisticaPuntos.java`, `ReparacionDAO.getEstadisticasPuntos`, el GET de `ReparacionController`, y sus pruebas | Endpoint de puntos antiguo | 14 |

**Web** (`gestion-reparaciones-web`, worktree `C:\Users\dev\Documents\wt\web-carga-puntos`, rama `dev_carga_puntos`):

| Fichero | Qué | Tarea |
|---|---|---|
| `api/openapi.json`, `src/shared/api/schema.d.ts`, `src/shared/api/client.ts`, `src/shared/session/roles.ts` | Contrato, tipos, rol | 15 |
| `src/modules/taller/asignaciones/carga.ts`, `panel/FilaTecnico.tsx`, `panel/PanelCarga.tsx` | Puntos en el panel | 15 |
| `src/modules/gestion/usuarios/validacion.ts`, `CasillasRoles.tsx`, `EtiquetasRoles.tsx`, `CambiarRolesDialog.tsx`, `api.ts`, `textos.ts` | Casilla RENDIMIENTO y grupo | 16 |
| `src/app/shell/navegacion.ts`, `src/app/router.tsx`, `src/modules/estadisticas/rutas.tsx`, `src/modules/estadisticas/rendimiento/{RendimientoPage.tsx,api.ts,formato.ts,TabTecnicos.tsx}` | Menú, ruta, página y pestaña Técnicos | 17 |
| `src/modules/estadisticas/rendimiento/{CeldaValor.tsx,cambios.ts,DialogoConfirmarCambios.tsx,TabPuntosFila.tsx,Calculadora.tsx,TabEstimacion.tsx}` | Tablas con valor del ERP o a mano | 18 |
| `src/modules/estadisticas/rendimiento/TabObjetivos.tsx` | Pesos y mínimos con vista previa | 19 |
| `api/openapi.json`, `schema.d.ts`, `client.ts`, `src/modules/estadisticas/rendimiento/{formato.ts,TabTecnicos.tsx,TabPuntosFila.tsx}`, `gestion/usuarios/{validacion.ts,CambiarRolesDialog.tsx}` | Contrato; un solo equipo, apoyo y lo que genera el taller; grupo Taller/Apoyo; «igualado» | 26 |
| `src/modules/gestion/usuarios/{ausencias.ts,DiasNoViene.tsx,ChipHorario.tsx,columnas.tsx,UsuariosPage.tsx,HorarioDialog.tsx,api.ts,textos.ts}`, `gestion/rutas.tsx`, `app/router.tsx`, `app/shell/navegacion.ts` | Usuarios para RENDIMIENTO; etiquetas; calendario de días que no viene | 27 |
| `src/modules/taller/asignaciones/{carga.ts,panel/FilaTecnico.tsx,panel/PanelCarga.tsx}` | Fila «Ausente» en el panel | 28 |
| `tests/e2e/carga-puntos.spec.ts` | E2E | 21 |

**Documentación** (repo raíz, worktree `C:\Users\dev\Documents\wt\docs-carga-puntos`): doc de módulo `docs/modulos/rendimiento-y-carga.md` (con Mermaid), decisión `docs/decisiones/2026-12-17-carga-por-puntos.md`, plan (este fichero). Tarea 21.

**Fuera de los repos:** `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar-carga.py` (Tarea 20; R y G de la igualación, Tarea 25), que lleva nombres.

---

### Task 0: Ramas, worktrees y punto de partida

**Files:** ninguno (solo git).

- [ ] **Step 1: Traer `main` y comprobar que la 1.11.x está**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor fetch -q && git -C gestion-reparaciones-web fetch -q && git fetch -q
git -C gestion-reparaciones-servidor show origin/main:src/main/java/com/reparaciones/servidor/util/Periodos.java | head -3
git -C gestion-reparaciones-servidor show origin/main:src/main/java/com/reparaciones/servidor/dao/HorarioDAO.java | grep -n "public Map<Integer, Periodos> todos"
git -C gestion-reparaciones-servidor show origin/main:src/main/java/com/reparaciones/servidor/estadisticas/Tareas.java 2>&1 | head -2
```
Expected:
- `Periodos.java` y `todos()` existen;
- `estadisticas/Tareas.java` **no** existe («does not exist»).

Si ya existe, la 1.13.0 se adelantó. Entonces hay que parar y avisar a Imad: las Tareas 2-4 sobran y el resto hay que adaptarlo.

- [ ] **Step 2: Crear las ramas desde `origin/main` en worktrees**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor worktree add -b dev_carga_puntos /c/Users/dev/Documents/wt/servidor-carga-puntos origin/main
git -C gestion-reparaciones-web worktree add -b dev_carga_puntos /c/Users/dev/Documents/wt/web-carga-puntos origin/main
cd /c/Users/dev/Documents/wt/web-carga-puntos && npm ci --silent
```
Expected: dos worktrees nuevos; `npm ci` sin errores.

- [ ] **Step 3: Suites verdes antes de tocar nada**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test 2>&1 | tail -5
cd /c/Users/dev/Documents/wt/web-carga-puntos && VITEST_MAX_WORKERS=3 npm test 2>&1 | tail -6
```
Expected:
- servidor sin fallos;
- web sin fallos, salvo el conocido de `PedidosFiltros` si sale.

Apuntar los números en la respuesta de la tarea para compararlos al final.

---

### Task 1: Migración y `crear_bd.sql`

**Files:**
- Create: `sql/migracion-carga-puntos.sql`
- Modify: `sql/crear_bd.sql` (tablas `Tecnico` ~línea 75, `Usuario_Rol` ~153, `Dificultad_puntos` ~291, `Parametro` ~311, festivos ~682; tablas nuevas al final)

- [ ] **Step 1: Escribir la migración**

`sql/migracion-carga-puntos.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-carga-puntos.sql — carga de técnicos por puntos (spec 2026-12-17-carga-por-puntos-design §11.1).
-- Aditiva salvo los valores de Dificultad_puntos: la vista previa los saca antes, para poder volver atrás.
-- 1) Vista previa: COPIAR SU SALIDA AL GUION (son los valores de vuelta atrás).
-- 2) Migración. 3) Comprobación.
-- Los ALTER ... ADD COLUMN y CREATE TABLE dan error si ya existen: no relanzar entera.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT CLAVE, PUNTOS FROM Dificultad_puntos ORDER BY CLAVE;
SELECT COLUMN_TYPE FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = 'gestion_reparaciones' AND TABLE_NAME = 'Usuario_Rol' AND COLUMN_NAME = 'ROL';        -- enum('TECNICO','LOGISTICA','ADMIN')
SELECT COUNT(*) AS YA_HAY_PAPEL FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = 'gestion_reparaciones' AND TABLE_NAME = 'Tecnico' AND COLUMN_NAME = 'PAPEL_ESTADISTICA';  -- 0
SELECT ES_ESTADISTICA, ES_GLASS, COUNT(*) AS N FROM Tecnico GROUP BY ES_ESTADISTICA, ES_GLASS;
SELECT FECHA, NOMBRE FROM Calendario_festivo WHERE FECHA BETWEEN '2026-07-06' AND '2026-12-31' ORDER BY FECHA;

-- 2) Migración ────────────────────────────────────────────────────────────────
ALTER TABLE Usuario_Rol MODIFY ROL ENUM('TECNICO','LOGISTICA','ADMIN','RENDIMIENTO') NOT NULL;

ALTER TABLE Dificultad_puntos
    MODIFY PUNTOS DECIMAL(5,3) NOT NULL,
    ADD COLUMN PUNTOS_ERP   DECIMAL(5,3) NULL                  AFTER PUNTOS,
    ADD COLUMN A_MANO       BOOLEAN      NOT NULL DEFAULT FALSE AFTER PUNTOS_ERP,
    ADD COLUMN MINUTOS      DECIMAL(5,1) NULL                  AFTER A_MANO,
    ADD COLUMN CASOS        INT          NULL                  AFTER MINUTOS,
    ADD COLUMN CALCULADO_AT DATETIME     NULL                  AFTER CASOS;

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
INSERT IGNORE INTO Dificultad_puntos (CLAVE, PUNTOS) VALUES ('tapa', 1.000);

ALTER TABLE Tecnico ADD COLUMN PAPEL_ESTADISTICA
    ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION' AFTER ES_GLASS;
UPDATE Tecnico SET PAPEL_ESTADISTICA = CASE
    WHEN ES_ESTADISTICA = 0 THEN 'NO_CUENTA'
    WHEN ES_GLASS = 1       THEN 'CRISTAL'
    ELSE 'REPARACION' END;

-- Estimación por asignación (spec §6 y §10.2): PUNTOS es el vigente; PUNTOS_ERP, el último cálculo de la noche.
CREATE TABLE Carga_estimacion (
    TIPO         ENUM('NORMAL','CHASIS','GLASS','PULIDO') NOT NULL,
    PUNTOS       DECIMAL(5,3) NOT NULL,
    PUNTOS_ERP   DECIMAL(5,3) NULL,
    A_MANO       BOOLEAN      NOT NULL DEFAULT FALSE,
    CASOS        INT          NULL,
    CALCULADO_AT DATETIME     NULL,
    PRIMARY KEY (TIPO)
);
INSERT INTO Carga_estimacion (TIPO, PUNTOS) VALUES ('NORMAL', 1.140), ('CHASIS', 3.380), ('GLASS', 1.430), ('PULIDO', 0.750);

-- Nivel y objetivo de cada técnico, fijados el día 1 de cada mes (spec §7 y §8). PUNTOS y JORNADAS son los de la ventana
-- (en horario laboral): con ellos se rehace la vista previa de los objetivos sin volver a leer 6 meses.
CREATE TABLE Objetivo_mes (
    MES          CHAR(7)      NOT NULL,              -- '2026-12'
    ID_TEC       INT          NOT NULL,
    PAPEL        VARCHAR(12)  NOT NULL,
    PUNTOS       DECIMAL(8,2) NOT NULL,
    JORNADAS     DECIMAL(6,2) NOT NULL,
    NIVEL        DECIMAL(5,2) NOT NULL,              -- el suyo o, si USA_MEDIANA, la mediana del taller
    USA_MEDIANA  BOOLEAN      NOT NULL,
    MEDIA_GRUPO  DECIMAL(5,2) NULL,
    MEJOR_GRUPO  DECIMAL(5,2) NULL,
    OBJETIVO     DECIMAL(5,2) NULL,
    CALCULADO_AT DATETIME     NOT NULL,
    PRIMARY KEY (MES, ID_TEC),
    CONSTRAINT FK_OBJETIVO_MES_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);

INSERT IGNORE INTO Parametro (CLAVE, VALOR) VALUES
    ('OBJ_PESO_MEDIA', 10), ('OBJ_PESO_MEJOR', 20), ('OBJ_MIN_MEJOR', 40), ('OBJ_MIN_OBJETIVO', 20);

-- Festivos de Madrid de la ventana (desde el 06/07/2026) que faltan; los mismos que trae la 1.13.0.
INSERT IGNORE INTO Calendario_festivo (FECHA, NOMBRE, AMBITO) VALUES
    ('2026-08-15', 'Asuncion de la Virgen', 'COMUNIDAD'),
    ('2026-10-12', 'Fiesta Nacional de Espana', 'COMUNIDAD'),
    ('2026-11-02', 'Traslado de Todos los Santos', 'COMUNIDAD'),
    ('2026-11-09', 'La Almudena', 'COMUNIDAD');

-- 3) Comprobación ─────────────────────────────────────────────────────────────
SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO FROM Dificultad_puntos ORDER BY CLAVE;   -- 21 filas, valores v7, A_MANO 0
SELECT PAPEL_ESTADISTICA, COUNT(*) AS N FROM Tecnico GROUP BY PAPEL_ESTADISTICA;
SELECT * FROM Carga_estimacion;                                                   -- 4 filas
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE LIKE 'OBJ_%';                      -- 4 filas
SELECT FECHA, NOMBRE FROM Calendario_festivo WHERE FECHA BETWEEN '2026-07-06' AND '2026-12-31' ORDER BY FECHA;

-- Vuelta atrás a la versión anterior (solo si hace falta):
--   1. DELETE FROM Usuario_Rol WHERE ROL = 'RENDIMIENTO';   -- la versión anterior no conoce el rol y esa persona no podría entrar
--      (si alguien SOLO tenía RENDIMIENTO, darle antes LOGISTICA o desactivarlo);
--   2. poner a mano los valores de la vista previa en Dificultad_puntos.
-- Lo demás (columnas y tablas nuevas, papel, festivos) no molesta a la versión anterior.
```

- [ ] **Step 2: Llevar lo mismo a `crear_bd.sql`**

- `CREATE TABLE Tecnico`: después de `ES_GLASS ... ,`, añadir `PAPEL_ESTADISTICA ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION',`.
- `CREATE TABLE Usuario_Rol`: `ROL ENUM('TECNICO','LOGISTICA','ADMIN','RENDIMIENTO') NOT NULL,`.
- `CREATE TABLE Dificultad_puntos`:
  - `PUNTOS DECIMAL(5,3) NOT NULL,` seguido de las cinco columnas nuevas, como en la migración;
  - su `INSERT` pasa a tener las 21 claves con los valores de Global Constraints.
- Después del `INSERT` de `Parametro`, añadir el `INSERT` de los cuatro `OBJ_*`.
- En el `INSERT IGNORE INTO Calendario_festivo`, las cuatro filas de 2026 por orden de fecha, delante de `('2026-12-07', …)`.
- Al final del fichero, los dos `CREATE TABLE` nuevos y el `INSERT` de `Carga_estimacion`, con el mismo comentario.

- [ ] **Step 3: Comprobar que el contexto de Spring sigue arrancando**

Run: `cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=OpenApiContractTest 2>&1 | tail -5`
Expected: verde. Ninguna prueba usa `crear_bd.sql`.

- [ ] **Step 4: Commit**

```bash
git add sql/migracion-carga-puntos.sql sql/crear_bd.sql
git commit -m "feat(rendimiento): migracion de la carga por puntos (rol, puntos v7 con valor del ERP, papel, estimacion, objetivos)"
```

---

### Task 2: Tipos básicos y `Tareas` (de pieza a tarea) — copia del plan de Estadísticas base

**Files:**
- Create: `est/Valores.java`, `est/Tarea.java`, `est/Papel.java`, `est/FilaTrabajo.java`, `est/Evento.java`, `est/Tareas.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/TareasTest.java`

**Interfaces:**
- Produces (lo usan las Tareas 3 a 14):
  - `record Valores(Map<String, Double> mapa)` con `double de(String)`, `int unionDias()`, `static Valores v7()`, `List<String> TAREAS`, `List<String> COMBINACION`;
  - `enum Tarea` (BATERIA, CHASIS, PANTALLA, PUERTO_CARGA, CAMARA, FACE_ID, DIGITALIZADOR, TAPA, GLASS, MARCO, PULIDO, LASER, ABRIR, CERRAR, ABRIR_CERRAR, OTRO, SIN_COMENTARIO, OTRO_REFURBISH, PULIR) con `boolean principal()` y `double valorBase(Valores)`;
  - `enum Papel { REPARACION, CRISTAL, POSVENTA, APOYO, NO_CUENTA }` con `boolean cuentaEnRitmo()`;
  - `record FilaTrabajo(String idRep, int idTec, String imei, LocalDateTime cierre, String tipo, String observaciones)` (cierre en hora de Madrid);
  - `record Evento(int idTec, String imei, LocalDateTime cierre, Tarea tarea, String detalle, String pieza, char clase, String modelo, String repTec, String repTel, boolean extra, double puntos)` con `dia()`, `conReparacion`, `conExtra`, `conPuntos`, `conTarea`;
  - `Tareas.eventos(List<FilaTrabajo>) : Tareas.Resultado` (`.eventos()`).

Lo que sigue es **copia literal** de la Tarea 2 del plan de Estadísticas base (sus pasos 1 a 6). Solo cambia la carpeta del worktree. No cambiar nombres: aquella versión los reutiliza tal cual. Los «spec §…» de los comentarios de este código (Tareas 2 a 4) son del spec de Estadísticas base (`2026-12-15-estadisticas-base-design.md`), no del de esta versión: se dejan así.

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

Run: `cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=TareasTest 2>&1 | tail -15`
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

    /** Los valores de la migración de la 1.12.0. Para las pruebas. */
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

### Task 3: `Reparaciones` y `Puntos` — copia del plan de Estadísticas base

**Files:**
- Create: `est/Reparaciones.java`, `est/Puntos.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/PuntosTest.java`

**Interfaces:**
- Consumes: `Evento`, `Tarea`, `Valores` (Tarea 2).
- Produces:
  - `Reparaciones.asignar(List<Evento>, int unionDias) : List<Evento>` (mismo orden, `repTec = "idTec|imei|primerDía"`);
  - `Puntos.calcular(List<Evento> conReparacion, Valores) : List<Evento>` (mismo orden, con `puntos`).

Copia literal de la Tarea 3 del plan de Estadísticas base (pasos 1 a 5).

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

### Task 4: `Jornadas` — copia del plan de Estadísticas base

**Files:**
- Create: `est/Jornadas.java`
- Test: `src/test/java/com/reparaciones/servidor/estadisticas/JornadasTest.java`

**Interfaces:**
- Consumes: `Horario`, `Horario.Franja`, `Periodos` (1.11.0); `Evento` (Tarea 2).
- Produces:
  - `interface Jornadas.Horarios { Horario de(int idTec, LocalDate dia); }` y `static Horarios desde(Map<Integer, Periodos>)`;
  - `static List<Evento> marcar(List<Evento>, Horarios, Set<LocalDate> festivos)`;
  - `record DiaJornada(int idTec, LocalDate dia, double horas)` con `jornadas()`;
  - `static List<DiaJornada> jornadas(List<Evento> marcados, Horarios)`;
  - `record HorasExtra(int idTec, LocalDate dia, double horas)`;
  - `static List<HorasExtra> horasExtra(List<Evento> marcados, Horarios, Set<LocalDate> festivos)`.

Copia literal de la Tarea 4 del plan de Estadísticas base (pasos 1 a 5).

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

### Task 5: Rol RENDIMIENTO en el servidor

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/security/Rol.java`, `security/RolesEfectivos.java`, `administracion/ReglasRoles.java`
- Modify: `controller/ReparacionController.java` (solo la `@PreAuthorize` de `getCargaTecnicos`)
- Test: `src/test/java/com/reparaciones/servidor/security/RolRendimientoTest.java`; las pruebas que ya comprueban los roles efectivos del ADMIN

**Interfaces:**
- Produces:
  - `Rol.RENDIMIENTO`;
  - `RolesEfectivos.efectivos({ADMIN})` = {ADMIN, LOGISTICA, RENDIMIENTO};
  - `ReglasRoles.MSG_RENDIMIENTO_CON_TECNICO`;
  - `GET /api/reparaciones/carga-tecnicos` abierto a `hasAnyRole('LOGISTICA','RENDIMIENTO')`.

- [ ] **Step 1: Escribir la prueba**

`src/test/java/com/reparaciones/servidor/security/RolRendimientoTest.java`:

```java
package com.reparaciones.servidor.security;

import com.reparaciones.servidor.administracion.ReglasRoles;
import org.junit.jupiter.api.Test;

import java.util.EnumSet;

import static org.junit.jupiter.api.Assertions.*;

/** Rol RENDIMIENTO (spec 2026-12-17-carga-por-puntos §9.1). */
class RolRendimientoTest {

    @Test void elAdminTieneRendimientoSinMarcarlo() {
        assertEquals(EnumSet.of(Rol.ADMIN, Rol.LOGISTICA, Rol.RENDIMIENTO), RolesEfectivos.efectivos(EnumSet.of(Rol.ADMIN)));
    }

    @Test void rendimientoSoloNoDaLogistica() {
        assertEquals(EnumSet.of(Rol.RENDIMIENTO), RolesEfectivos.efectivos(EnumSet.of(Rol.RENDIMIENTO)));
    }

    @Test void rendimientoYTecnicoNoSeJuntan() {
        assertEquals(ReglasRoles.MSG_RENDIMIENTO_CON_TECNICO, ReglasRoles.validarAlta(EnumSet.of(Rol.TECNICO, Rol.RENDIMIENTO)));
        assertEquals(ReglasRoles.MSG_RENDIMIENTO_CON_TECNICO,
                ReglasRoles.comprobarCambio(EnumSet.of(Rol.LOGISTICA), EnumSet.of(Rol.TECNICO, Rol.RENDIMIENTO), 0));
        assertNull(ReglasRoles.validarAlta(EnumSet.of(Rol.LOGISTICA, Rol.RENDIMIENTO)));
        assertNull(ReglasRoles.comprobarCambio(EnumSet.of(Rol.LOGISTICA), EnumSet.of(Rol.RENDIMIENTO), 0));
    }

    @Test void haciaElRolAntiguoRendimientoNoDaPermisos() {
        // Al volver a la 1.3.1 (columna Usuario.ROL), quien solo tiene RENDIMIENTO queda como TECNICO sin ficha: no gestiona nada.
        assertEquals("TECNICO", RolesEfectivos.haciaAntiguo(EnumSet.of(Rol.RENDIMIENTO)));
        assertEquals("SUPERTECNICO", RolesEfectivos.haciaAntiguo(EnumSet.of(Rol.LOGISTICA, Rol.RENDIMIENTO)));
    }

    @Test void elNombreSeLeeDeLaBase() {
        assertEquals(EnumSet.of(Rol.RENDIMIENTO), RolesEfectivos.desdeTextos(java.util.List.of("RENDIMIENTO")));
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=RolRendimientoTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (`Rol.RENDIMIENTO`, `MSG_RENDIMIENTO_CON_TECNICO`).

- [ ] **Step 3: Implementar**

`Rol.java`:

```java
/**
 * Roles que se guardan en {@code Usuario_Rol} (spec 2026-12-03, roles que se suman). Se suman: lo que puede hacer alguien
 * es la unión de lo que da cada uno. TECNICO repara y recibe trabajo; LOGISTICA gestiona (asignar, corregir, pedidos,
 * stock, compras, proveedores); ADMIN administra e incluye LOGISTICA y RENDIMIENTO ({@link RolesEfectivos}); RENDIMIENTO
 * ve los puntos y la vista de Rendimiento (spec 2026-12-17-carga-por-puntos §9), nunca junto a TECNICO.
 */
public enum Rol { TECNICO, LOGISTICA, ADMIN, RENDIMIENTO }
```

`RolesEfectivos.efectivos`:

```java
    /** Roles con los que se decide qué puede hacer alguien: los marcados y, si está ADMIN, también LOGISTICA y RENDIMIENTO. */
    public static Set<Rol> efectivos(Set<Rol> marcados) {
        EnumSet<Rol> r = marcados.isEmpty() ? EnumSet.noneOf(Rol.class) : EnumSet.copyOf(marcados);
        if (r.contains(Rol.ADMIN)) {
            r.add(Rol.LOGISTICA);
            r.add(Rol.RENDIMIENTO);
        }
        return Collections.unmodifiableSet(r);
    }
```

Actualizar también el comentario de la clase: «ADMIN incluye LOGISTICA y RENDIMIENTO».

`ReglasRoles`:

```java
    public static final String MSG_RENDIMIENTO_CON_TECNICO =
            "Rendimiento no se puede dar a un técnico: los técnicos no ven los puntos.";

    /** Alta: al menos un rol, ninguno ADMIN y nunca TECNICO con RENDIMIENTO. */
    public static String validarAlta(Set<Rol> roles) {
        if (roles.isEmpty()) return MSG_SIN_ROLES;
        if (roles.contains(Rol.ADMIN)) return MSG_ADMIN_FUERA;
        if (roles.contains(Rol.TECNICO) && roles.contains(Rol.RENDIMIENTO)) return MSG_RENDIMIENTO_CON_TECNICO;
        return null;
    }
```

En `comprobarCambio`, después de `if (despues.contains(Rol.ADMIN)) return MSG_ADMIN_FUERA;`, añadir:

```java
        if (despues.contains(Rol.TECNICO) && despues.contains(Rol.RENDIMIENTO)) return MSG_RENDIMIENTO_CON_TECNICO;
```

`ReparacionController.getCargaTecnicos`: `@PreAuthorize("hasAnyRole('LOGISTICA','RENDIMIENTO')")`.

- [ ] **Step 4: Arreglar las pruebas que fijan los roles del ADMIN**

Run: `grep -rln "Rol.ADMIN, Rol.LOGISTICA\|\"LOGISTICA\", \"ADMIN\"\|LOGISTICA,ADMIN" src/test`

En cada aserción que espera exactamente {ADMIN, LOGISTICA} como **efectivos** (no como marcados), añadir RENDIMIENTO. Lo mismo para los roles que devuelve el login del admin (`LoginResponse.roles`).

- [ ] **Step 5: Comprobar que pasa, con la equivalencia de la 1.3.1**

Run: `mvn -q test -Dtest='RolRendimientoTest,EquivalenciaAutorizacionTest,RolesEfectivos*,*Roles*,UsuariosControllerTest,CargaTecnicosControllerTest,AuthController*' 2>&1 | tail -15`
Expected: verde. `EquivalenciaAutorizacionTest` evalúa la expresión nueva de la carga con los usuarios de antes:
- SUPERTECNICO → LOGISTICA: sí;
- ADMIN: sí;
- TECNICO: no.

Así que no cambia nada.

- [ ] **Step 6: Commit**

```bash
git add src
git commit -m "feat(rendimiento): rol RENDIMIENTO (el admin lo tiene; nunca con tecnico) y la carga abierta a el"
```

---

### Task 6: `Dificultad_puntos` con valor del ERP y a mano; tres decimales

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/dao/DificultadPuntosDAO.java`, `controller/DificultadController.java`
- Test: `src/test/java/com/reparaciones/servidor/dao/DificultadPuntosDAOTest.java` (nuevo); `controller/DificultadControllerTest.java`

**Interfaces:**
- Produces:
  - `record DificultadPuntosDAO.FilaPuntos(String clave, double puntos, Double puntosErp, boolean aMano, Double minutos, Integer casos, LocalDateTime calculadoAt)`;
  - `List<FilaPuntos> getFilas()`;
  - `void guardarErp(String clave, double puntos, double minutos, int casos)`: guarda el cálculo y, si no está a mano, lo pone como vigente;
  - `int fijarAMano(String clave, double puntos)`;
  - `int quitarAMano(String clave)`: vuelve al del ERP; si nunca se calculó, deja el que hay.

`getValores()` sigue igual: lo vigente (`PUNTOS`).

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/dao/DificultadPuntosDAOTest.java`:

```java
package com.reparaciones.servidor.dao;

import org.junit.jupiter.api.Test;
import org.springframework.jdbc.core.JdbcTemplate;

import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** Valor del ERP y valor a mano (spec 2026-12-17-carga-por-puntos §10). */
class DificultadPuntosDAOTest {

    final JdbcTemplate jdbc = mock(JdbcTemplate.class);
    final DificultadPuntosDAO dao = new DificultadPuntosDAO(jdbc);

    @Test void elCalculoDelErpNoPisaLoPuestoAMano() {
        dao.guardarErp("pantalla", 1.47, 22.0, 640);
        verify(jdbc).update(contains("PUNTOS = IF(A_MANO, PUNTOS, ?)"), eq(1.47), eq(22.0), eq(640), eq(1.47), eq("pantalla"));
    }

    @Test void aManoQuedaFijo() {
        dao.fijarAMano("otro", 0.75);
        verify(jdbc).update(contains("A_MANO = TRUE"), eq(0.75), eq("otro"));
    }

    @Test void quitarAManoVuelveAlDelErp() {
        dao.quitarAMano("otro");
        verify(jdbc).update(contains("PUNTOS = COALESCE(PUNTOS_ERP, PUNTOS)"), eq("otro"));
    }
}
```

En `DificultadControllerTest`, añadir:

```java
    @Test void elLogLlevaTresDecimales() {
        when(dao.getValores()).thenReturn(Map.of("glass", 0.5));
        when(dao.actualizar("glass", 0.625)).thenReturn(1);
        ctl.actualizarValores(List.of(new ValorDificultad("glass", 0.625)), admin);
        verify(logDao).insertar(eq(1), eq("EDITAR_PUNTOS"), contains("glass: 0,5 -> 0,625"));
    }
```

(con los nombres de campos que ya use esa prueba para el DAO, el log, el controlador y el principal; si no tiene `admin`, crearlo como en sus otras pruebas).

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest='DificultadPuntosDAOTest,DificultadControllerTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR en el DAO; la del controlador falla con «0,63».

- [ ] **Step 3: Implementar**

En `DificultadPuntosDAO`, añadir:

```java
    /** Una fila de la tabla (spec 2026-12-17-carga-por-puntos §10.1). puntos = el vigente; puntosErp = el último cálculo del
     *  ERP (null si la clave no se mide o aún no se calculó); aMano = lo puso una persona y el ERP no lo toca. calculadoAt en
     *  la zona de la JVM, como las demás fechas de la base. */
    public record FilaPuntos(String clave, double puntos, Double puntosErp, boolean aMano, Double minutos, Integer casos,
                             java.time.LocalDateTime calculadoAt) {}

    public List<FilaPuntos> getFilas() {
        return jdbc.query("SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS, CALCULADO_AT FROM Dificultad_puntos ORDER BY CLAVE",
                (rs, i) -> {
                    java.sql.Timestamp ts = rs.getTimestamp("CALCULADO_AT");
                    return new FilaPuntos(rs.getString("CLAVE"), rs.getDouble("PUNTOS"),
                            rs.getObject("PUNTOS_ERP") == null ? null : rs.getDouble("PUNTOS_ERP"),
                            rs.getBoolean("A_MANO"),
                            rs.getObject("MINUTOS") == null ? null : rs.getDouble("MINUTOS"),
                            rs.getObject("CASOS") == null ? null : rs.getInt("CASOS"),
                            ts == null ? null : ts.toLocalDateTime());
                });
    }

    /** Cálculo del ERP del día 1: se guarda siempre y pasa a vigente si nadie lo fijó a mano. */
    public void guardarErp(String clave, double puntos, double minutos, int casos) {
        jdbc.update("UPDATE Dificultad_puntos SET PUNTOS_ERP = ?, MINUTOS = ?, CASOS = ?, CALCULADO_AT = NOW(),"
                + " PUNTOS = IF(A_MANO, PUNTOS, ?) WHERE CLAVE = ?", puntos, minutos, casos, puntos, clave);
    }

    /** @return filas afectadas (0 si la clave no existe). */
    public int fijarAMano(String clave, double puntos) {
        return jdbc.update("UPDATE Dificultad_puntos SET PUNTOS = ?, A_MANO = TRUE WHERE CLAVE = ?", puntos, clave);
    }

    /** Vuelve al valor del ERP. Si el ERP nunca lo calculó, se queda el que hay (ya sin marca de a mano). */
    public int quitarAMano(String clave) {
        return jdbc.update("UPDATE Dificultad_puntos SET A_MANO = FALSE, PUNTOS = COALESCE(PUNTOS_ERP, PUNTOS) WHERE CLAVE = ?",
                clave);
    }
```

En `DificultadController.formatear`, `setScale(3, java.math.RoundingMode.HALF_UP)` en vez de `setScale(2, …)`. Sigue quitando ceros a la derecha («0,625», «0,25», «2,0»).

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest='DificultadPuntosDAOTest,DificultadControllerTest' 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src
git commit -m "feat(rendimiento): valores de puntos con valor del ERP y valor a mano; tres decimales en el log"
```

---

### Task 7: `Niveles` (ritmo, nivel, mediana y objetivo)

**Files:**
- Create: `ren/Niveles.java`
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/NivelesTest.java`

**Interfaces:**
- Consumes: `Evento`, `Papel`, `Jornadas` (Tareas 2 y 4).
- Produces:
  - `Niveles.SUELO` (2026-07-06), `Niveles.MESES` (6);
  - `static LocalDate desde(YearMonth)`, `static LocalDate hasta(YearMonth)`;
  - `record Parametros(double pesoMedia, double pesoMejor, double minMejor, double minObjetivo)` con `static porDefecto()`;
  - `record Ritmo(double puntos, double jornadas, double puntosExtra, double horasExtra)` con `Double porJornada()`;
  - `static Map<Integer, Ritmo> ritmo(List<Evento> marcados, Jornadas.Horarios, Set<LocalDate> festivos, LocalDate desde, LocalDate hasta)`;
  - `record Nivel(int idTec, Papel papel, double nivel, double jornadas, boolean usaMediana, Double mediaGrupo, Double mejorGrupo, Double objetivo)`;
  - `static List<Nivel> calcular(Map<Integer, Ritmo>, Map<Integer, Papel>, Parametros)`;
  - `static Double mediana(Collection<Double>)`.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/rendimiento/NivelesTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Papel;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.YearMonth;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Nivel y objetivo del mes (spec 2026-12-17-carga-por-puntos §7 y §8). 2026-12-14 es lunes. */
class NivelesTest {

    static final LocalDate LUN = LocalDate.of(2026, 12, 14), VIE = LocalDate.of(2026, 12, 18);
    static final Jornadas.Horarios TALLER = (tec, dia) -> Horario.TALLER;
    static final Niveles.Parametros P = Niveles.Parametros.porDefecto();

    static Evento e(int tec, LocalDateTime cuando, double puntos, boolean extra) {
        return new Evento(tec, "350000000000001", cuando, Tarea.BATERIA, null, "bati13", 'R', null, null, null, extra, puntos);
    }

    static Niveles.Ritmo r(double porJornada, double jornadas) {
        return new Niveles.Ritmo(porJornada * jornadas, jornadas, 0, 0);
    }

    static Niveles.Nivel de(List<Niveles.Nivel> l, int id) {
        return l.stream().filter(n -> n.idTec() == id).findFirst().orElseThrow();
    }

    @Test void laVentanaEsDeSeisMesesSinPasarDelSuelo() {
        assertEquals(LocalDate.of(2026, 7, 6), Niveles.desde(YearMonth.of(2026, 12)));
        assertEquals(LocalDate.of(2026, 11, 30), Niveles.hasta(YearMonth.of(2026, 12)));
        assertEquals(LocalDate.of(2026, 9, 1), Niveles.desde(YearMonth.of(2027, 3)));
    }

    @Test void ritmoSoloCuentaElHorarioLaboralYApartaLasHorasExtra() {
        var ev = List.of(e(1, LUN.atTime(10, 0), 1.0, false), e(1, LUN.atTime(19, 0), 1.5, true),
                e(1, VIE.atTime(10, 0), 3.0, false), e(1, VIE.plusDays(7).atTime(10, 0), 9.0, false));
        var m = Niveles.ritmo(ev, TALLER, Set.of(), LUN, VIE);
        var r = m.get(1);
        assertEquals(4.0, r.puntos(), 1e-9);
        assertEquals(1.125 + 0.75, r.jornadas(), 1e-9);
        assertEquals(1.5, r.puntosExtra(), 1e-9);
        assertEquals(1.0, r.horasExtra(), 1e-9);       // de las 18:00 a las 19:00
        assertEquals(4.0 / 1.875, r.porJornada(), 1e-9);
    }

    @Test void objetivoConLaMediaDelRestoYElMejor() {
        // el ejemplo del spec: media del resto 17,6 y mejor 20,2
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.4, 50), 2, r(15.0, 45), 3, r(20.2, 60));
        Map<Integer, Papel> pap = Map.of(1, Papel.REPARACION, 2, Papel.REPARACION, 3, Papel.REPARACION);
        var l = Niveles.calcular(rit, pap, P);
        var t1 = de(l, 1);
        assertEquals(15.4, t1.nivel(), 1e-9);
        assertEquals(17.6, t1.mediaGrupo(), 1e-9);
        assertEquals(20.2, t1.mejorGrupo(), 1e-9);
        assertEquals(15.4 + 0.10 * 2.2 + 0.20 * 4.8, t1.objetivo(), 1e-9);   // 16,58
        assertEquals(20.2, de(l, 3).objetivo(), 1e-9);                       // el mejor mantiene su nivel
    }

    @Test void conMenosDeVeinteJornadasUsaLaMedianaYNoTieneObjetivo() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.4, 50), 2, r(15.0, 45), 3, r(20.2, 60), 4, r(14.0, 12));
        Map<Integer, Papel> pap = Map.of(1, Papel.REPARACION, 2, Papel.REPARACION, 3, Papel.REPARACION, 4, Papel.REPARACION);
        var t4 = de(Niveles.calcular(rit, pap, P), 4);
        assertTrue(t4.usaMediana());
        assertEquals(15.4, t4.nivel(), 1e-9);
        assertNull(t4.objetivo());
        assertEquals(12, t4.jornadas(), 1e-9);
    }

    @Test void conPocasJornadasNoPuedeSerElMejorPeroSiCuentaEnLaMedia() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.0, 50), 2, r(25.0, 38));
        Map<Integer, Papel> pap = Map.of(1, Papel.REPARACION, 2, Papel.REPARACION);
        var t1 = de(Niveles.calcular(rit, pap, P), 1);
        assertNull(t1.mejorGrupo());
        assertEquals(15.0 + 0.10 * 10.0, t1.objetivo(), 1e-9);
    }

    @Test void posventaTieneSuNivelPeroNiObjetivoNiEntraEnElGrupo() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.0, 50), 2, r(17.0, 50), 5, r(30.0, 50));
        Map<Integer, Papel> pap = Map.of(1, Papel.REPARACION, 2, Papel.REPARACION, 5, Papel.POSVENTA);
        var l = Niveles.calcular(rit, pap, P);
        assertEquals(30.0, de(l, 5).nivel(), 1e-9);
        assertNull(de(l, 5).objetivo());
        assertEquals(17.0, de(l, 1).mediaGrupo(), 1e-9);
    }

    @Test void noCuentaVaConLaMedianaYCristalEsOtroGrupo() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.0, 50), 2, r(17.0, 50), 3, r(12.0, 50), 6, r(40.0, 50));
        Map<Integer, Papel> pap = Map.of(1, Papel.REPARACION, 2, Papel.REPARACION, 3, Papel.CRISTAL, 6, Papel.NO_CUENTA);
        var l = Niveles.calcular(rit, pap, P);
        assertTrue(de(l, 6).usaMediana());
        assertEquals(15.0, de(l, 6).nivel(), 1e-9);     // mediana de 15, 17 y 12
        assertNull(de(l, 3).mediaGrupo());              // solo en su grupo
        assertEquals(12.0, de(l, 3).objetivo(), 1e-9);
    }

    @Test void sinNadieConNivelLaMedianaEsCero() {
        var t = de(Niveles.calcular(Map.of(), Map.of(1, Papel.REPARACION), P), 1);
        assertTrue(t.usaMediana());
        assertEquals(0, t.nivel(), 1e-9);
    }

    @Test void losPesosSeCambian() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.4, 50), 2, r(15.0, 45), 3, r(20.2, 60));
        Map<Integer, Papel> pap = Map.of(1, Papel.REPARACION, 2, Papel.REPARACION, 3, Papel.REPARACION);
        var t1 = de(Niveles.calcular(rit, pap, new Niveles.Parametros(0, 50, 40, 20)), 1);
        assertEquals(15.4 + 0.5 * 4.8, t1.objetivo(), 1e-9);
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=NivelesTest 2>&1 | tail -15`
Expected: COMPILATION ERROR (no existe `rendimiento.Niveles`).

- [ ] **Step 3: Escribir `Niveles`**

`ren/Niveles.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Papel;

import java.time.LocalDate;
import java.time.YearMonth;
import java.util.*;

/**
 * Nivel de cada técnico (su 100 %) y objetivo del mes (spec 2026-12-17-carga-por-puntos §7 y §8). Puro.
 * Nivel = puntos en horario laboral / jornadas de 8 h en horario laboral, en los 6 meses anteriores al día 1 del mes.
 */
public final class Niveles {

    private Niveles() {}

    /** Antes de esta fecha el ERP no tenía todas las reparaciones. */
    public static final LocalDate SUELO = LocalDate.of(2026, 7, 6);
    public static final int MESES = 6;

    public record Parametros(double pesoMedia, double pesoMejor, double minMejor, double minObjetivo) {
        public static Parametros porDefecto() { return new Parametros(10, 20, 40, 20); }
    }

    /** Lo de un técnico en un periodo: puntos y jornadas en horario laboral; puntos y horas fuera de él. */
    public record Ritmo(double puntos, double jornadas, double puntosExtra, double horasExtra) {
        public Double porJornada() { return jornadas > 0 ? puntos / jornadas : null; }
    }

    /** nivel = el suyo, o la mediana del taller si usaMediana. Media, mejor y objetivo solo en Reparación y Cristal. */
    public record Nivel(int idTec, Papel papel, double nivel, double jornadas, boolean usaMediana,
                        Double mediaGrupo, Double mejorGrupo, Double objetivo) {}

    public static LocalDate desde(YearMonth mes) {
        LocalDate d = mes.atDay(1).minusMonths(MESES);
        return d.isBefore(SUELO) ? SUELO : d;
    }

    public static LocalDate hasta(YearMonth mes) {
        return mes.atDay(1).minusDays(1);
    }

    /** Ritmo por técnico entre dos días (incluidos). Los eventos ya llevan puntos y la marca de hora extra. */
    public static Map<Integer, Ritmo> ritmo(List<Evento> marcados, Jornadas.Horarios horarios, Set<LocalDate> festivos,
                                            LocalDate desde, LocalDate hasta) {
        List<Evento> en = marcados.stream().filter(e -> !e.dia().isBefore(desde) && !e.dia().isAfter(hasta)).toList();
        Map<Integer, double[]> acc = new HashMap<>();
        for (Evento e : en) {
            double[] a = acc.computeIfAbsent(e.idTec(), k -> new double[4]);
            if (e.extra()) a[2] += e.puntos(); else a[0] += e.puntos();
        }
        for (Jornadas.DiaJornada d : Jornadas.jornadas(en, horarios))
            acc.computeIfAbsent(d.idTec(), k -> new double[4])[1] += d.jornadas();
        for (Jornadas.HorasExtra h : Jornadas.horasExtra(en, horarios, festivos))
            acc.computeIfAbsent(h.idTec(), k -> new double[4])[3] += h.horas();
        Map<Integer, Ritmo> out = new HashMap<>();
        acc.forEach((id, a) -> out.put(id, new Ritmo(a[0], a[1], a[2], a[3])));
        return out;
    }

    /** Un nivel por técnico de {@code papeles} (los activos), ordenados por id. */
    public static List<Nivel> calcular(Map<Integer, Ritmo> ritmos, Map<Integer, Papel> papeles, Parametros p) {
        Map<Integer, Double> propio = new HashMap<>();
        papeles.forEach((id, papel) -> {
            Ritmo r = ritmos.get(id);
            if (r != null && r.jornadas() > 0 && r.jornadas() >= p.minObjetivo()) propio.put(id, r.puntos() / r.jornadas());
        });
        Double med = mediana(propio.entrySet().stream()
                .filter(e -> papeles.get(e.getKey()).cuentaEnRitmo()).map(Map.Entry::getValue).toList());
        double mediana = med == null ? 0 : med;
        List<Nivel> out = new ArrayList<>();
        for (var en : papeles.entrySet()) {
            int id = en.getKey();
            Papel papel = en.getValue();
            double jornadas = ritmos.containsKey(id) ? ritmos.get(id).jornadas() : 0;
            Double n = propio.get(id);
            if (n == null || papel == Papel.NO_CUENTA) {
                out.add(new Nivel(id, papel, mediana, jornadas, true, null, null, null));
                continue;
            }
            if (!papel.cuentaEnRitmo()) {
                out.add(new Nivel(id, papel, n, jornadas, false, null, null, null));
                continue;
            }
            List<Integer> resto = propio.keySet().stream().filter(o -> o != id && papeles.get(o) == papel).toList();
            Double media = resto.isEmpty() ? null : resto.stream().mapToDouble(propio::get).average().orElseThrow();
            Double mejor = resto.stream().filter(o -> ritmos.get(o).jornadas() >= p.minMejor()).map(propio::get)
                    .max(Double::compare).orElse(null);
            double obj = n;
            if (media != null && media > n) obj += p.pesoMedia() / 100 * (media - n);
            if (mejor != null && mejor > n) obj += p.pesoMejor() / 100 * (mejor - n);
            out.add(new Nivel(id, papel, n, jornadas, false, media, mejor, obj));
        }
        out.sort(Comparator.comparingInt(Nivel::idTec));
        return out;
    }

    public static Double mediana(Collection<Double> valores) {
        if (valores.isEmpty()) return null;
        double[] s = valores.stream().mapToDouble(Double::doubleValue).sorted().toArray();
        return s.length % 2 == 1 ? s[s.length / 2] : (s[s.length / 2 - 1] + s[s.length / 2]) / 2;
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=NivelesTest 2>&1 | tail -15`
Expected: verde (9 pruebas).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor/rendimiento
git commit -m "feat(rendimiento): nivel de cada tecnico y objetivo del mes (media del grupo y el mejor)"
```

---

### Task 8: `CalibracionFilas` (minutos medidos por tarea)

**Files:**
- Create: `ren/CalibracionFilas.java`
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/CalibracionFilasTest.java`

**Interfaces:**
- Consumes: `Evento`, `Tarea` (Tarea 2).
- Produces:
  - `CalibracionFilas.MEDIBLES : Map<String, Tarea>`: claves que se miden por tiempo, en orden;
  - `CalibracionFilas.SEMANAS` (13), `MIN_CASOS` (30), `MINUTOS_PUNTO` (15);
  - `record Medida(String clave, double minutos, int casos, int tecnicos)` con `double puntos()` (minutos / 15, dos decimales);
  - `static Map<String, Medida> medir(List<Evento> marcados, LocalDate hasta, Set<Integer> tecnicos)`: solo las claves con medida suficiente.

Reglas (spec §10.1, como `calibracion_puntos` del programa externo):
- últimas 13 semanas hasta `hasta`;
- solo horario laboral (`!extra`), sin trabajos de glass (clase G), solo los técnicos dados;
- un teléfono = técnico + día + IMEI, con su primer cierre del día;
- hueco = minutos desde el teléfono anterior del mismo técnico ese día; cuenta si está entre 1 y 90;
- un hueco cuenta para la clave K si en ese teléfono la única tarea es la de K, una sola vez (sin contar láser, «sin comentario» ni «otro refurbish»);
- se descarta al técnico que anota en tanda (más del 40 % de sus huecos de 2 min o menos);
- mediana por técnico con 8 huecos o más, y que no baje de 8 min;
- medido = mediana de esas medianas, con 2 técnicos y 30 casos como mínimo. Si no, la clave no sale y se queda el valor de antes.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/rendimiento/CalibracionFilasTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Tarea;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Calibración de los puntos por fila (spec 2026-12-17-carga-por-puntos §10.1). */
class CalibracionFilasTest {

    static final LocalDate HASTA = LocalDate.of(2026, 12, 16);
    static int imei = 0;

    static Evento e(int tec, LocalDateTime cuando, Tarea t, char clase, boolean extra) {
        return new Evento(tec, String.valueOf(350000000000000L + imei), cuando, t, null, "x", clase, null, null, null, extra, 0);
    }

    /** Para cada técnico y cada uno de los días, {@code porDia} teléfonos con solo {@code t}, separados {@code min} minutos. */
    static List<Evento> serie(Set<Integer> tecs, int dias, int porDia, int min, Tarea t) {
        List<Evento> out = new ArrayList<>();
        for (int tec : tecs)
            for (int d = 0; d < dias; d++)
                for (int i = 0; i < porDia; i++) {
                    imei++;
                    out.add(e(tec, HASTA.minusDays(d).atTime(9, 0).plusMinutes((long) i * min), t, 'R', false));
                }
        return out;
    }

    @Test void bateriaMedidaEnVeinteMinutos() {
        var m = CalibracionFilas.medir(serie(Set.of(1, 2), 3, 6, 20, Tarea.BATERIA), HASTA, Set.of(1, 2));
        var b = m.get("bateria");
        assertEquals(20.0, b.minutos(), 1e-9);
        assertEquals(30, b.casos());
        assertEquals(2, b.tecnicos());
        assertEquals(1.33, b.puntos(), 1e-9);
    }

    @Test void conMenosDeTreintaCasosNoSale() {
        assertFalse(CalibracionFilas.medir(serie(Set.of(1, 2), 2, 6, 20, Tarea.BATERIA), HASTA, Set.of(1, 2)).containsKey("bateria"));
    }

    @Test void conUnSoloTecnicoNoSale() {
        assertTrue(CalibracionFilas.medir(serie(Set.of(1), 8, 6, 20, Tarea.BATERIA), HASTA, Set.of(1)).isEmpty());
    }

    @Test void quienAnotaEnTandaNoCuenta() {
        List<Evento> ev = new ArrayList<>(serie(Set.of(1, 2), 3, 6, 20, Tarea.BATERIA));
        ev.addAll(serie(Set.of(3), 3, 10, 1, Tarea.BATERIA));            // todo a 1 minuto
        var b = CalibracionFilas.medir(ev, HASTA, Set.of(1, 2, 3)).get("bateria");
        assertEquals(2, b.tecnicos());
        assertEquals(20.0, b.minutos(), 1e-9);
    }

    @Test void unTelefonoConDosTareasNoMideNinguna() {
        List<Evento> ev = new ArrayList<>(serie(Set.of(1, 2), 3, 6, 20, Tarea.BATERIA));
        // a cada teléfono de batería se le añade una pantalla: ya no es «solo batería»
        List<Evento> conPantalla = new ArrayList<>();
        for (Evento x : ev) conPantalla.add(new Evento(x.idTec(), x.imei(), x.cierre().plusMinutes(1), Tarea.PANTALLA,
                null, "x", 'R', null, null, null, false, 0));
        ev.addAll(conPantalla);
        var m = CalibracionFilas.medir(ev, HASTA, Set.of(1, 2));
        assertFalse(m.containsKey("bateria"));
        assertFalse(m.containsKey("pantalla"));
    }

    @Test void elLaserNoEstorbaPeroLaHoraExtraYElGlassNoCuentan() {
        List<Evento> ev = new ArrayList<>(serie(Set.of(1, 2), 3, 6, 20, Tarea.BATERIA));
        for (Evento x : List.copyOf(ev)) ev.add(new Evento(x.idTec(), x.imei(), x.cierre(), Tarea.LASER, null, "x", 'R', null, null, null, false, 0));
        assertTrue(CalibracionFilas.medir(ev, HASTA, Set.of(1, 2)).containsKey("bateria"));
        List<Evento> extra = serie(Set.of(1, 2), 3, 6, 20, Tarea.BATERIA).stream().map(x -> x.conExtra(true)).toList();
        assertTrue(CalibracionFilas.medir(extra, HASTA, Set.of(1, 2)).isEmpty());
    }

    @Test void huecosLargosYMedianasCortasFuera() {
        assertTrue(CalibracionFilas.medir(serie(Set.of(1, 2), 3, 6, 120, Tarea.BATERIA), HASTA, Set.of(1, 2)).isEmpty());
        assertTrue(CalibracionFilas.medir(serie(Set.of(1, 2), 3, 6, 5, Tarea.BATERIA), HASTA, Set.of(1, 2)).isEmpty());
    }

    @Test void otroYAbrirSeMidenComoLasDemas() {
        List<Evento> ev = new ArrayList<>(serie(Set.of(1, 2), 3, 6, 18, Tarea.OTRO));
        var m = CalibracionFilas.medir(ev, HASTA, Set.of(1, 2));
        assertEquals(1.2, m.get("otro").puntos(), 1e-9);
        assertEquals(List.of("bateria", "chasis", "pantalla", "camara", "tapa", "puerto_carga", "face_id", "digitalizador",
                "otro", "pulido", "abrir", "cerrar"), List.copyOf(CalibracionFilas.MEDIBLES.keySet()));
    }

    @Test void fueraDeLasTreceSemanasNoCuenta() {
        List<Evento> viejos = serie(Set.of(1, 2), 3, 6, 20, Tarea.BATERIA).stream()
                .map(x -> new Evento(x.idTec(), x.imei(), x.cierre().minusWeeks(14), x.tarea(), null, "x", 'R', null, null, null, false, 0))
                .toList();
        assertTrue(CalibracionFilas.medir(viejos, HASTA, Set.of(1, 2)).isEmpty());
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=CalibracionFilasTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `CalibracionFilas`**

`ren/CalibracionFilas.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Tarea;

import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

/**
 * Minutos que lleva cada tarea, medidos con los huecos entre teléfonos (spec 2026-12-17-carga-por-puntos §10.1; programa
 * externo indicadores.calibracion_puntos). Un punto = 15 minutos. Puro.
 */
public final class CalibracionFilas {

    private CalibracionFilas() {}

    public static final int SEMANAS = 13, MIN_CASOS_TECNICO = 8, MIN_MEDIANA = 8, MAX_HUECO = 90, TANDA_MIN = 2,
            MIN_TECNICOS = 2, MIN_CASOS = 30, MINUTOS_PUNTO = 15;
    public static final double MAX_TANDA_PCT = 40;

    /** Claves que se miden, con la tarea que tiene que ser la única del teléfono. Glass, marco, láser y las reglas no. */
    public static final Map<String, Tarea> MEDIBLES;
    static {
        LinkedHashMap<String, Tarea> m = new LinkedHashMap<>();
        m.put("bateria", Tarea.BATERIA);
        m.put("chasis", Tarea.CHASIS);
        m.put("pantalla", Tarea.PANTALLA);
        m.put("camara", Tarea.CAMARA);
        m.put("tapa", Tarea.TAPA);
        m.put("puerto_carga", Tarea.PUERTO_CARGA);
        m.put("face_id", Tarea.FACE_ID);
        m.put("digitalizador", Tarea.DIGITALIZADOR);
        m.put("otro", Tarea.OTRO);
        m.put("pulido", Tarea.PULIDO);
        m.put("abrir", Tarea.ABRIR);
        m.put("cerrar", Tarea.CERRAR);
        MEDIBLES = Collections.unmodifiableMap(m);
    }

    private static final Set<Tarea> NO_ESTORBAN = EnumSet.of(Tarea.LASER, Tarea.SIN_COMENTARIO, Tarea.OTRO_REFURBISH);

    public record Medida(String clave, double minutos, int casos, int tecnicos) {
        public double puntos() { return Math.round(minutos / MINUTOS_PUNTO * 100) / 100.0; }
    }

    public static Map<String, Medida> medir(List<Evento> marcados, LocalDate hasta, Set<Integer> tecnicos) {
        LocalDate desde = hasta.minusDays(7L * SEMANAS - 1);
        Map<Tarea, String> claveDe = new EnumMap<>(Tarea.class);
        MEDIBLES.forEach((k, t) -> claveDe.put(t, k));

        record Tel(int tec, LocalDate dia, int minuto, List<Tarea> tareas) {}
        Map<String, Tel> tels = new LinkedHashMap<>();
        for (Evento e : marcados) {
            if (e.extra() || e.clase() == 'G' || !tecnicos.contains(e.idTec())) continue;
            if (e.dia().isBefore(desde) || e.dia().isAfter(hasta)) continue;
            int m = e.cierre().getHour() * 60 + e.cierre().getMinute();
            tels.merge(e.idTec() + "|" + e.dia() + "|" + e.imei(), new Tel(e.idTec(), e.dia(), m, List.of(e.tarea())),
                    (a, b) -> {
                        List<Tarea> t = new ArrayList<>(a.tareas());
                        t.addAll(b.tareas());
                        return new Tel(a.tec(), a.dia(), Math.min(a.minuto(), b.minuto()), t);
                    });
        }

        record Hueco(int tec, String clave, int minutos) {}
        List<Hueco> huecos = new ArrayList<>();
        Map<Integer, int[]> tanda = new HashMap<>();
        tels.values().stream().collect(Collectors.groupingBy(t -> t.tec() + "|" + t.dia())).values().forEach(l -> {
            List<Tel> s = new ArrayList<>(l);
            s.sort(Comparator.comparingInt(Tel::minuto));
            for (int i = 1; i < s.size(); i++) {
                Tel t = s.get(i);
                int gap = t.minuto() - s.get(i - 1).minuto();
                int[] c = tanda.computeIfAbsent(t.tec(), k -> new int[2]);
                c[1]++;
                if (gap <= TANDA_MIN) c[0]++;
                List<Tarea> cuentan = t.tareas().stream().filter(x -> !NO_ESTORBAN.contains(x)).toList();
                if (cuentan.size() == 1 && claveDe.containsKey(cuentan.get(0)))
                    huecos.add(new Hueco(t.tec(), claveDe.get(cuentan.get(0)), gap));
            }
        });
        Set<Integer> fiables = tanda.entrySet().stream()
                .filter(e -> e.getValue()[0] * 100.0 / e.getValue()[1] <= MAX_TANDA_PCT)
                .map(Map.Entry::getKey).collect(Collectors.toSet());

        Map<String, List<Double>> medianas = new HashMap<>();
        Map<String, Integer> casos = new HashMap<>();
        huecos.stream().filter(h -> h.minutos() > 0 && h.minutos() <= MAX_HUECO && fiables.contains(h.tec()))
                .collect(Collectors.groupingBy(h -> h.clave() + "|" + h.tec(),
                        Collectors.mapping(h -> (double) h.minutos(), Collectors.toList())))
                .forEach((k, gaps) -> {
                    Double med = Niveles.mediana(gaps);
                    if (gaps.size() < MIN_CASOS_TECNICO || med < MIN_MEDIANA) return;
                    String clave = k.substring(0, k.lastIndexOf('|'));
                    medianas.computeIfAbsent(clave, x -> new ArrayList<>()).add(med);
                    casos.merge(clave, gaps.size(), Integer::sum);
                });

        Map<String, Medida> out = new LinkedHashMap<>();
        for (String clave : MEDIBLES.keySet()) {
            List<Double> meds = medianas.get(clave);
            int n = casos.getOrDefault(clave, 0);
            if (meds == null || meds.size() < MIN_TECNICOS || n < MIN_CASOS) continue;
            out.put(clave, new Medida(clave, Niveles.mediana(meds), n, meds.size()));
        }
        return out;
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=CalibracionFilasTest 2>&1 | tail -15`
Expected: verde (9 pruebas).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor/rendimiento
git commit -m "feat(rendimiento): calibracion de los puntos por fila con los huecos entre telefonos"
```

---

### Task 9: Estimación por asignación y carga de hoy

**Files:**
- Create: `ren/TipoAsignacion.java`, `ren/Asignacion.java`, `ren/Estimaciones.java`, `ren/CargaPuntos.java`
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/CargaPuntosTest.java`

**Interfaces:**
- Consumes: `Evento` (Tarea 2).
- Produces:
  - `enum TipoAsignacion { NORMAL, CHASIS, GLASS, PULIDO }` con `static TipoAsignacion de(String idRep, boolean esChasis)` y `char clase()` (R, R, G, P);
  - `record Asignacion(String idRep, int idTec, String imei, LocalDateTime asignada, LocalDateTime cerrada, TipoAsignacion tipo, boolean enEspera, boolean conCliente)` (fechas en hora de Madrid; `cerrada` null si está abierta);
  - `Estimaciones.hechoEn(Asignacion, List<Evento>) : double`;
  - `record Estimaciones.Media(double media, int casos)`;
  - `Estimaciones.medias(List<Asignacion> cerradas, List<Evento>) : Map<TipoAsignacion, Media>`;
  - `record CargaPuntos.Fila(int idTec, double hecho, double pendiente, double cien, double pctHecho, double pctPendiente)`;
  - `CargaPuntos.calcular(LocalDate hoy, List<Evento> conPuntos, List<Asignacion> abiertas, Map<TipoAsignacion, Double> estimacion, Map<Integer, Double> cienHoy, Predicate<String> imeiConCliente) : Map<Integer, Fila>`. `imeiConCliente` null = alcance Total.

Reglas (spec §5.3 y §6):
- lo hecho en una asignación = puntos de los eventos del mismo técnico, IMEI y clase (A → R, AG → G, AP → P), desde que se asignó hasta un minuto después de cerrarla;
- lo que queda = máx(estimación − lo hecho, 0); en espera de pieza, 0;
- verde = puntos de hoy;
- % = puntos / 100 % de hoy × 100; con 100 % de 0, 0.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/rendimiento/CargaPuntosTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Tarea;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Estimación por asignación y carga de hoy (spec 2026-12-17-carga-por-puntos §5.3 y §6). */
class CargaPuntosTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16);
    static final String A = "350000000000001", B = "350000000000002", C = "350000000000003", D = "350000000000004";
    static final Map<TipoAsignacion, Double> EST = Map.of(TipoAsignacion.NORMAL, 1.14, TipoAsignacion.CHASIS, 3.38,
            TipoAsignacion.GLASS, 1.43, TipoAsignacion.PULIDO, 0.75);

    static Evento e(int tec, String imei, LocalDateTime cuando, double puntos, char clase) {
        return new Evento(tec, imei, cuando, Tarea.BATERIA, null, "x", clase, null, null, null, false, puntos);
    }

    static Asignacion abierta(String id, int tec, String imei, LocalDateTime cuando, TipoAsignacion t, boolean espera, boolean cliente) {
        return new Asignacion(id, tec, imei, cuando, null, t, espera, cliente);
    }

    @Test void tipoDeAsignacion() {
        assertEquals(TipoAsignacion.GLASS, TipoAsignacion.de("AG12", false));
        assertEquals(TipoAsignacion.PULIDO, TipoAsignacion.de("AP3", false));
        assertEquals(TipoAsignacion.CHASIS, TipoAsignacion.de("A77", true));
        assertEquals(TipoAsignacion.NORMAL, TipoAsignacion.de("A78", false));
        assertEquals('G', TipoAsignacion.GLASS.clase());
    }

    @Test void loHechoEnUnaAsignacion() {
        var a = new Asignacion("A1", 1, A, HOY.atTime(9, 0), HOY.atTime(12, 0), TipoAsignacion.NORMAL, false, false);
        var ev = List.of(
                e(1, A, HOY.atTime(10, 0), 1.0, 'R'),          // cuenta
                e(1, A, HOY.atTime(12, 0).plusSeconds(30), 0.5, 'R'), // guardado al cerrar: cuenta
                e(1, A, HOY.atTime(8, 0), 9.0, 'R'),           // antes de asignar
                e(1, A, HOY.atTime(10, 0), 9.0, 'G'),          // glass: es de otra asignación
                e(2, A, HOY.atTime(10, 0), 9.0, 'R'),          // otro técnico
                e(1, A, HOY.atTime(13, 0), 9.0, 'R'));         // después de cerrar
        assertEquals(1.5, Estimaciones.hechoEn(a, ev), 1e-9);
    }

    @Test void mediaPorTipoSinLasQueSeCerraronSinHacerNada() {
        var a1 = new Asignacion("A1", 1, A, HOY.atTime(9, 0), HOY.atTime(10, 0), TipoAsignacion.NORMAL, false, false);
        var a2 = new Asignacion("A2", 1, B, HOY.atTime(9, 0), HOY.atTime(11, 0), TipoAsignacion.NORMAL, false, false);
        var a3 = new Asignacion("A3", 1, C, HOY.atTime(9, 0), HOY.atTime(11, 0), TipoAsignacion.NORMAL, false, false);
        var ev = List.of(e(1, A, HOY.atTime(9, 30), 1.0, 'R'), e(1, B, HOY.atTime(10, 30), 2.0, 'R'));
        var m = Estimaciones.medias(List.of(a1, a2, a3), ev);
        assertEquals(1.5, m.get(TipoAsignacion.NORMAL).media(), 1e-9);
        assertEquals(2, m.get(TipoAsignacion.NORMAL).casos());
        assertFalse(m.containsKey(TipoAsignacion.CHASIS));
    }

    @Test void cargaDeHoyConVerdeYLoQueQueda() {
        var ev = List.of(
                e(1, A, HOY.atTime(9, 30), 1.0, 'R'),                  // asignación ya cerrada hoy
                e(1, B, HOY.atTime(10, 0), 1.0, 'R'),                  // de la abierta B
                e(1, D, HOY.minusDays(1).atTime(10, 0), 5.0, 'R'));    // ayer: no es verde de hoy
        var abiertas = List.of(
                abierta("A2", 1, B, HOY.atTime(9, 0), TipoAsignacion.NORMAL, false, false),   // queda 0,14
                abierta("A3", 1, C, HOY.atTime(9, 0), TipoAsignacion.NORMAL, true, false),    // en espera: 0
                abierta("A4", 1, D, HOY.minusDays(1).atTime(9, 0), TipoAsignacion.CHASIS, false, false)); // 3,38 − 5 → 0
        var f = CargaPuntos.calcular(HOY, ev, abiertas, EST, Map.of(1, 18.0), null).get(1);
        assertEquals(2.0, f.hecho(), 1e-9);
        assertEquals(0.14, f.pendiente(), 1e-9);
        assertEquals(18.0, f.cien(), 1e-9);
        assertEquals(2.0 / 18 * 100, f.pctHecho(), 1e-9);
        assertEquals(0.14 / 18 * 100, f.pctPendiente(), 1e-9);
    }

    @Test void laDeArribaNuncaQuedaPorDebajoDeLaVerde() {
        var ev = List.of(e(1, B, HOY.atTime(10, 0), 3.0, 'R'));
        var abiertas = List.of(abierta("A2", 1, B, HOY.atTime(9, 0), TipoAsignacion.NORMAL, false, false));
        var f = CargaPuntos.calcular(HOY, ev, abiertas, EST, Map.of(1, 18.0), null).get(1);
        assertEquals(3.0, f.hecho(), 1e-9);
        assertEquals(0, f.pendiente(), 1e-9);
    }

    @Test void alcancePedidosSoloConCliente() {
        var ev = List.of(e(1, A, HOY.atTime(9, 30), 1.0, 'R'), e(1, B, HOY.atTime(9, 30), 2.0, 'R'));
        var abiertas = List.of(abierta("A5", 1, C, HOY.atTime(9, 0), TipoAsignacion.NORMAL, false, true),
                abierta("A6", 1, D, HOY.atTime(9, 0), TipoAsignacion.NORMAL, false, false));
        var f = CargaPuntos.calcular(HOY, ev, abiertas, EST, Map.of(1, 18.0), Set.of(A, C)::contains).get(1);
        assertEquals(1.0, f.hecho(), 1e-9);
        assertEquals(1.14, f.pendiente(), 1e-9);
    }

    @Test void sinCienElPorcentajeEsCeroYSaleTodoTecnicoDelMapa() {
        var m = CargaPuntos.calcular(HOY, List.of(e(1, A, HOY.atTime(9, 30), 1.0, 'R')), List.of(), EST,
                Map.of(1, 0.0, 2, 18.0), null);
        assertEquals(0, m.get(1).pctHecho(), 1e-9);
        assertEquals(1.0, m.get(1).hecho(), 1e-9);
        assertEquals(0, m.get(2).hecho(), 1e-9);
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=CargaPuntosTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir las cuatro clases**

`ren/TipoAsignacion.java`:

```java
package com.reparaciones.servidor.rendimiento;

/** Tipos de asignación con estimación propia (spec 2026-12-17-carga-por-puntos §6). La clase es la de los trabajos que deja. */
public enum TipoAsignacion {
    NORMAL('R'), CHASIS('R'), GLASS('G'), PULIDO('P');

    private final char clase;

    TipoAsignacion(char clase) { this.clase = clase; }

    public char clase() { return clase; }

    public static TipoAsignacion de(String idRep, boolean esChasis) {
        if (idRep.startsWith("AG")) return GLASS;
        if (idRep.startsWith("AP")) return PULIDO;
        return esChasis ? CHASIS : NORMAL;
    }
}
```

`ren/Asignacion.java`:

```java
package com.reparaciones.servidor.rendimiento;

import java.time.LocalDateTime;

/** Una asignación A, AG o AP. Fechas en hora de Madrid; cerrada = null si sigue abierta. */
public record Asignacion(String idRep, int idTec, String imei, LocalDateTime asignada, LocalDateTime cerrada,
                         TipoAsignacion tipo, boolean enEspera, boolean conCliente) {}
```

`ren/Estimaciones.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;

import java.util.*;

/** Lo hecho en cada asignación y la media real por tipo (spec 2026-12-17-carga-por-puntos §6 y §10.2). Puro. */
public final class Estimaciones {

    private Estimaciones() {}

    /** Margen después del cierre: «Terminar asignación» guarda las filas y cierra en la misma transacción. */
    public static final int MARGEN_CIERRE_SEG = 60;

    public record Media(double media, int casos) {}

    public static double hechoEn(Asignacion a, List<Evento> eventos) {
        double s = 0;
        for (Evento e : eventos) if (es(a, e)) s += e.puntos();
        return s;
    }

    static boolean es(Asignacion a, Evento e) {
        if (e.idTec() != a.idTec() || e.clase() != a.tipo().clase() || !e.imei().equals(a.imei())) return false;
        if (e.cierre().isBefore(a.asignada())) return false;
        return a.cerrada() == null || !e.cierre().isAfter(a.cerrada().plusSeconds(MARGEN_CIERRE_SEG));
    }

    /** Media de lo hecho por tipo, sin las asignaciones que se cerraron sin ningún punto (no reparable, reasignada…). */
    public static Map<TipoAsignacion, Media> medias(List<Asignacion> cerradas, List<Evento> eventos) {
        Map<String, List<Evento>> porTecImei = new HashMap<>();
        for (Evento e : eventos) porTecImei.computeIfAbsent(e.idTec() + "|" + e.imei(), k -> new ArrayList<>()).add(e);
        Map<TipoAsignacion, double[]> acc = new EnumMap<>(TipoAsignacion.class);
        for (Asignacion a : cerradas) {
            double h = hechoEn(a, porTecImei.getOrDefault(a.idTec() + "|" + a.imei(), List.of()));
            if (h <= 0) continue;
            double[] x = acc.computeIfAbsent(a.tipo(), k -> new double[2]);
            x[0] += h;
            x[1]++;
        }
        Map<TipoAsignacion, Media> out = new EnumMap<>(TipoAsignacion.class);
        acc.forEach((t, x) -> out.put(t, new Media(x[0] / x[1], (int) x[1])));
        return out;
    }
}
```

`ren/CargaPuntos.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;

import java.time.LocalDate;
import java.util.*;
import java.util.function.Predicate;

/**
 * La carga de hoy en puntos (spec 2026-12-17-carga-por-puntos §5.3 y §6). Verde = puntos de hoy; de arriba = verde + lo que
 * queda de cada asignación abierta (estimación de su tipo menos lo ya hecho en ella, nunca negativo). Puro.
 */
public final class CargaPuntos {

    private CargaPuntos() {}

    public record Fila(int idTec, double hecho, double pendiente, double cien, double pctHecho, double pctPendiente) {}

    /** @param imeiConCliente null = alcance Total; si no, solo cuenta lo de los IMEI con cliente (alcance Pedidos). */
    public static Map<Integer, Fila> calcular(LocalDate hoy, List<Evento> conPuntos, List<Asignacion> abiertas,
                                              Map<TipoAsignacion, Double> estimacion, Map<Integer, Double> cienHoy,
                                              Predicate<String> imeiConCliente) {
        Map<Integer, double[]> acc = new HashMap<>();
        for (Integer id : cienHoy.keySet()) acc.put(id, new double[2]);
        Map<String, List<Evento>> porTecImei = new HashMap<>();
        for (Evento e : conPuntos) {
            porTecImei.computeIfAbsent(e.idTec() + "|" + e.imei(), k -> new ArrayList<>()).add(e);
            if (!e.dia().equals(hoy) || !acc.containsKey(e.idTec())) continue;
            if (imeiConCliente != null && !imeiConCliente.test(e.imei())) continue;
            acc.get(e.idTec())[0] += e.puntos();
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
            out.put(id, new Fila(id, x[0], x[1], cien, ph, pp));
        });
        return out;
    }
}
```

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=CargaPuntosTest 2>&1 | tail -15`
Expected: verde (7 pruebas).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor/rendimiento
git commit -m "feat(rendimiento): estimacion por asignacion y carga de hoy en puntos"
```

---

### Task 10: `RendimientoDAO`

**Files:**
- Create: `ren/RendimientoDAO.java`
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTest.java`

**Interfaces:**
- Consumes: `FilaTrabajo` (Tarea 2); `Niveles` (Tarea 7); `Asignacion`, `TipoAsignacion` (Tarea 9); `Jornada.aMadrid`, `Jornada.MADRID` (`util/Jornada.java`).
- Produces:
  - `record Fila(FilaTrabajo fila, boolean conCliente)` y `List<Fila> filas(LocalDate desde, LocalDate hasta)`: R, G y P cerrados esos días (hora de Madrid, los dos incluidos);
  - `List<Asignacion> asignacionesCerradas(LocalDate desde, LocalDate hasta)`;
  - `record NivelGuardado(int idTec, String papel, double puntos, double jornadas, double nivel, boolean usaMediana, Double mediaGrupo, Double mejorGrupo, Double objetivo)`;
  - `boolean hayNiveles(YearMonth)`, `void guardarNiveles(YearMonth, List<Niveles.Nivel>, Map<Integer, Niveles.Ritmo>)`, `Map<Integer, NivelGuardado> niveles(YearMonth)`;
  - `record FilaEstimacion(TipoAsignacion tipo, double puntos, Double puntosErp, boolean aMano, Integer casos)`;
  - `List<FilaEstimacion> estimacion()`, `Map<TipoAsignacion, Double> estimacionVigente()`, `void guardarEstimacionErp(TipoAsignacion, Double puntos, int casos)` (null = no hubo bastantes casos: solo apunta que se calculó), `int fijarEstimacion(TipoAsignacion, double)`, `int quitarEstimacionAMano(TipoAsignacion)`, `LocalDate estimacionCalculadaEl()` (día de Madrid, null si nunca);
  - `Niveles.Parametros parametros()`, `void guardarParametros(Niveles.Parametros)`;
  - `Map<Integer, String> papeles()` (ID_TEC → PAPEL_ESTADISTICA);
  - `record Cambio(LocalDateTime fecha, String usuario, String accion, String detalle)` y `List<Cambio> registro(int limite)`.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/rendimiento/RendimientoDAOTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Papel;
import org.junit.jupiter.api.Test;
import org.mockito.InOrder;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowCallbackHandler;

import java.time.YearMonth;
import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** Lecturas y escrituras de la carga por puntos (spec 2026-12-17-carga-por-puntos §11.1). */
class RendimientoDAOTest {

    final JdbcTemplate jdbc = mock(JdbcTemplate.class);
    final RendimientoDAO dao = new RendimientoDAO(jdbc);
    static final YearMonth DIC = YearMonth.of(2026, 12);

    @Test void guardarNivelesSustituyeLosDelMes() {
        var n = new Niveles.Nivel(4, Papel.REPARACION, 15.4, 50, false, 17.6, 20.2, 16.58);
        dao.guardarNiveles(DIC, List.of(n), Map.of(4, new Niveles.Ritmo(770, 50, 3, 1)));
        InOrder orden = inOrder(jdbc);
        orden.verify(jdbc).update(contains("DELETE FROM Objetivo_mes"), eq("2026-12"));
        orden.verify(jdbc).update(contains("INSERT INTO Objetivo_mes"), eq("2026-12"), eq(4), eq("REPARACION"), eq(770.0),
                eq(50.0), eq(15.4), eq(false), eq(17.6), eq(20.2), eq(16.58));
    }

    @Test void laEstimacionDelErpNoPisaLaPuestaAMano() {
        dao.guardarEstimacionErp(TipoAsignacion.NORMAL, 1.2, 640);
        verify(jdbc).update(contains("PUNTOS = IF(A_MANO OR ? IS NULL, PUNTOS, ?)"), eq(1.2), eq(640), eq(1.2), eq(1.2), eq("NORMAL"));
    }

    @Test void sinParametrosGuardadosVanLosDeFabrica() {
        assertEquals(Niveles.Parametros.porDefecto(), dao.parametros());
        verify(jdbc).query(contains("OBJ_PESO_MEDIA"), any(RowCallbackHandler.class));
    }

    @Test void lasFilasSonDeRGYPCerradas() {
        assertTrue(RendimientoDAO.SQL_FILAS.contains("r.ID_REP LIKE 'R%' OR r.ID_REP LIKE 'G%' OR r.ID_REP LIKE 'P%'"));
        assertTrue(RendimientoDAO.SQL_FILAS.contains("rc.ES_SOLICITUD = 0"));
        assertTrue(RendimientoDAO.SQL_CERRADAS.contains("ID_REP LIKE 'A%'"));
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=RendimientoDAOTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `RendimientoDAO`**

`ren/RendimientoDAO.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.FilaTrabajo;
import com.reparaciones.servidor.util.Jornada;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowCallbackHandler;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.sql.Timestamp;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.YearMonth;
import java.util.*;

/** Lecturas y escrituras de la carga por puntos (spec 2026-12-17-carga-por-puntos §11.1). Las fechas de la base van en UTC. */
@Repository
public class RendimientoDAO {

    private final JdbcTemplate jdbc;

    public RendimientoDAO(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public record Fila(FilaTrabajo fila, boolean conCliente) {}

    public record NivelGuardado(int idTec, String papel, double puntos, double jornadas, double nivel, boolean usaMediana,
                                Double mediaGrupo, Double mejorGrupo, Double objetivo) {}

    public record FilaEstimacion(TipoAsignacion tipo, double puntos, Double puntosErp, boolean aMano, Integer casos) {}

    public record Cambio(LocalDateTime fecha, String usuario, String accion, String detalle) {}

    static final String SQL_FILAS = """
            SELECT r.ID_REP, r.ID_TEC, r.IMEI, r.FECHA_FIN, r.ID_CLI, c.TIPO, rc.OBSERVACIONES
              FROM Reparacion r
              LEFT JOIN Reparacion_componente rc ON rc.ID_REP = r.ID_REP AND rc.ES_SOLICITUD = 0
              LEFT JOIN Componente c ON rc.ID_COM = c.ID_COM
             WHERE (r.ID_REP LIKE 'R%' OR r.ID_REP LIKE 'G%' OR r.ID_REP LIKE 'P%')
               AND r.FECHA_FIN >= ? AND r.FECHA_FIN < ?""";

    static final String SQL_CERRADAS = """
            SELECT ID_REP, ID_TEC, IMEI, FECHA_ASIG, FECHA_FIN, ES_CHASIS FROM Reparacion
             WHERE ID_REP LIKE 'A%' AND FECHA_FIN >= ? AND FECHA_FIN < ?""";

    /** Inicio de un día de Madrid, como instante (la base y la JVM del contenedor van en UTC). */
    static Timestamp inicio(LocalDate dia) {
        return Timestamp.from(dia.atStartOfDay(Jornada.MADRID).toInstant());
    }

    static LocalDateTime madrid(Timestamp ts) {
        return ts == null ? null : Jornada.aMadrid(ts).toLocalDateTime();
    }

    private static Double dbl(java.sql.ResultSet rs, String col) throws java.sql.SQLException {
        Object o = rs.getObject(col);
        return o == null ? null : rs.getDouble(col);
    }

    public List<Fila> filas(LocalDate desde, LocalDate hasta) {
        return jdbc.query(SQL_FILAS, (rs, i) -> new Fila(
                new FilaTrabajo(rs.getString("ID_REP"), rs.getInt("ID_TEC"), rs.getString("IMEI"),
                        madrid(rs.getTimestamp("FECHA_FIN")), rs.getString("TIPO"), rs.getString("OBSERVACIONES")),
                rs.getObject("ID_CLI") != null), inicio(desde), inicio(hasta.plusDays(1)));
    }

    public List<Asignacion> asignacionesCerradas(LocalDate desde, LocalDate hasta) {
        return jdbc.query(SQL_CERRADAS, (rs, i) -> new Asignacion(rs.getString("ID_REP"), rs.getInt("ID_TEC"),
                rs.getString("IMEI") == null ? "" : rs.getString("IMEI").strip(),
                madrid(rs.getTimestamp("FECHA_ASIG")), madrid(rs.getTimestamp("FECHA_FIN")),
                TipoAsignacion.de(rs.getString("ID_REP"), rs.getBoolean("ES_CHASIS")), false, false),
                inicio(desde), inicio(hasta.plusDays(1)));
    }

    // ── Nivel y objetivo del mes ──────────────────────────────────────────────

    public boolean hayNiveles(YearMonth mes) {
        Integer n = jdbc.queryForObject("SELECT COUNT(*) FROM Objetivo_mes WHERE MES = ?", Integer.class, mes.toString());
        return n != null && n > 0;
    }

    @Transactional
    public void guardarNiveles(YearMonth mes, List<Niveles.Nivel> niveles, Map<Integer, Niveles.Ritmo> ritmos) {
        jdbc.update("DELETE FROM Objetivo_mes WHERE MES = ?", mes.toString());
        for (Niveles.Nivel n : niveles) {
            Niveles.Ritmo r = ritmos.getOrDefault(n.idTec(), new Niveles.Ritmo(0, 0, 0, 0));
            jdbc.update("INSERT INTO Objetivo_mes (MES, ID_TEC, PAPEL, PUNTOS, JORNADAS, NIVEL, USA_MEDIANA, MEDIA_GRUPO,"
                            + " MEJOR_GRUPO, OBJETIVO, CALCULADO_AT) VALUES (?,?,?,?,?,?,?,?,?,?,NOW())",
                    mes.toString(), n.idTec(), n.papel().name(), r.puntos(), r.jornadas(), n.nivel(), n.usaMediana(),
                    n.mediaGrupo(), n.mejorGrupo(), n.objetivo());
        }
    }

    public Map<Integer, NivelGuardado> niveles(YearMonth mes) {
        Map<Integer, NivelGuardado> out = new LinkedHashMap<>();
        jdbc.query("SELECT ID_TEC, PAPEL, PUNTOS, JORNADAS, NIVEL, USA_MEDIANA, MEDIA_GRUPO, MEJOR_GRUPO, OBJETIVO"
                        + " FROM Objetivo_mes WHERE MES = ?",
                (RowCallbackHandler) rs -> out.put(rs.getInt("ID_TEC"), new NivelGuardado(rs.getInt("ID_TEC"),
                        rs.getString("PAPEL"), rs.getDouble("PUNTOS"), rs.getDouble("JORNADAS"), rs.getDouble("NIVEL"),
                        rs.getBoolean("USA_MEDIANA"), dbl(rs, "MEDIA_GRUPO"), dbl(rs, "MEJOR_GRUPO"), dbl(rs, "OBJETIVO"))),
                mes.toString());
        return out;
    }

    // ── Estimación por asignación ─────────────────────────────────────────────

    public List<FilaEstimacion> estimacion() {
        return jdbc.query("SELECT TIPO, PUNTOS, PUNTOS_ERP, A_MANO, CASOS FROM Carga_estimacion ORDER BY FIELD(TIPO,"
                        + " 'NORMAL','CHASIS','GLASS','PULIDO')",
                (rs, i) -> new FilaEstimacion(TipoAsignacion.valueOf(rs.getString("TIPO")), rs.getDouble("PUNTOS"),
                        dbl(rs, "PUNTOS_ERP"), rs.getBoolean("A_MANO"),
                        rs.getObject("CASOS") == null ? null : rs.getInt("CASOS")));
    }

    public Map<TipoAsignacion, Double> estimacionVigente() {
        Map<TipoAsignacion, Double> out = new EnumMap<>(TipoAsignacion.class);
        for (FilaEstimacion f : estimacion()) out.put(f.tipo(), f.puntos());
        return out;
    }

    /** @param puntos la media de la noche, o null si no hubo bastantes casos (entonces solo se apunta que se calculó). */
    public void guardarEstimacionErp(TipoAsignacion tipo, Double puntos, int casos) {
        jdbc.update("UPDATE Carga_estimacion SET PUNTOS_ERP = COALESCE(?, PUNTOS_ERP), CASOS = ?, CALCULADO_AT = NOW(),"
                + " PUNTOS = IF(A_MANO OR ? IS NULL, PUNTOS, ?) WHERE TIPO = ?", puntos, casos, puntos, puntos, tipo.name());
    }

    public int fijarEstimacion(TipoAsignacion tipo, double puntos) {
        return jdbc.update("UPDATE Carga_estimacion SET PUNTOS = ?, A_MANO = TRUE WHERE TIPO = ?", puntos, tipo.name());
    }

    public int quitarEstimacionAMano(TipoAsignacion tipo) {
        return jdbc.update("UPDATE Carga_estimacion SET A_MANO = FALSE, PUNTOS = COALESCE(PUNTOS_ERP, PUNTOS) WHERE TIPO = ?",
                tipo.name());
    }

    public LocalDate estimacionCalculadaEl() {
        Timestamp ts = jdbc.queryForObject("SELECT MAX(CALCULADO_AT) FROM Carga_estimacion", Timestamp.class);
        return ts == null ? null : Jornada.aMadrid(ts).toLocalDate();
    }

    // ── Parámetros de los objetivos ───────────────────────────────────────────

    static final List<String> CLAVES_OBJ = List.of("OBJ_PESO_MEDIA", "OBJ_PESO_MEJOR", "OBJ_MIN_MEJOR", "OBJ_MIN_OBJETIVO");

    public Niveles.Parametros parametros() {
        Map<String, Integer> m = new HashMap<>();
        jdbc.query("SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE IN ('OBJ_PESO_MEDIA','OBJ_PESO_MEJOR','OBJ_MIN_MEJOR',"
                + "'OBJ_MIN_OBJETIVO')", (RowCallbackHandler) rs -> m.put(rs.getString("CLAVE"), rs.getInt("VALOR")));
        Niveles.Parametros d = Niveles.Parametros.porDefecto();
        return new Niveles.Parametros(m.getOrDefault("OBJ_PESO_MEDIA", (int) d.pesoMedia()),
                m.getOrDefault("OBJ_PESO_MEJOR", (int) d.pesoMejor()), m.getOrDefault("OBJ_MIN_MEJOR", (int) d.minMejor()),
                m.getOrDefault("OBJ_MIN_OBJETIVO", (int) d.minObjetivo()));
    }

    public void guardarParametros(Niveles.Parametros p) {
        double[] v = {p.pesoMedia(), p.pesoMejor(), p.minMejor(), p.minObjetivo()};
        for (int i = 0; i < CLAVES_OBJ.size(); i++)
            jdbc.update("INSERT INTO Parametro (CLAVE, VALOR) VALUES (?, ?) ON DUPLICATE KEY UPDATE VALOR = VALUES(VALOR)",
                    CLAVES_OBJ.get(i), (int) Math.round(v[i]));
    }

    // ── Papeles y registro ────────────────────────────────────────────────────

    public Map<Integer, String> papeles() {
        Map<Integer, String> out = new HashMap<>();
        jdbc.query("SELECT ID_TEC, PAPEL_ESTADISTICA FROM Tecnico",
                (RowCallbackHandler) rs -> out.put(rs.getInt("ID_TEC"), rs.getString("PAPEL_ESTADISTICA")));
        return out;
    }

    /** Últimos cambios de las tablas, los objetivos y los papeles, con la calibración del día 1. Fechas como las de Logs. */
    public List<Cambio> registro(int limite) {
        return jdbc.query("SELECT FECHA, NOMBRE_USUARIO, ACCION, DETALLE FROM Log_Actividad WHERE ACCION IN"
                        + " ('PUNTOS_FILA','ESTIMACION_CARGA','OBJETIVOS_RENDIMIENTO','CALIBRACION_PUNTOS','PAPEL_ESTADISTICA')"
                        + " ORDER BY FECHA DESC, ID_LOG DESC LIMIT ?",
                (rs, i) -> new Cambio(rs.getTimestamp("FECHA").toLocalDateTime(), rs.getString("NOMBRE_USUARIO"),
                        rs.getString("ACCION"), rs.getString("DETALLE")), limite);
    }
}
```

Mirar cómo `LogDAO.getFiltered` saca `FECHA` y hacerlo igual, para que la web la pinte con el mismo formato que Logs.

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest=RendimientoDAOTest 2>&1 | tail -15`
Expected: verde (4 pruebas).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/rendimiento src/test/java/com/reparaciones/servidor/rendimiento
git commit -m "feat(rendimiento): DAO de filas, asignaciones cerradas, niveles del mes, estimacion y parametros"
```

---

### Task 11: `RendimientoService`, tarea de cada hora y vista de técnicos

**Files:**
- Create: `ren/RendimientoService.java`, `ren/TareaRendimiento.java`, `ren/VistaTecnicos.java`
- Modify: `service/CargaTecnicos.java` (`enEsperaDePieza` pasa a `public static`)
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java`

**Interfaces:**
- Consumes:
  - Tareas 2-4: `Tareas`, `Reparaciones`, `Puntos`, `Jornadas`, `Valores`, `Papel`, `Evento`, `FilaTrabajo`;
  - Tareas 7-10: `Niveles`, `CalibracionFilas`, `Estimaciones`, `CargaPuntos`, `Asignacion`, `TipoAsignacion`, `RendimientoDAO`;
  - existentes: `DificultadPuntosDAO.getValores/guardarErp`, `HorarioDAO.todos/vigentes`, `CalendarioLaboral.festivos()`, `TecnicoDAO.getAllActivos()`, `LogDAO.insertarIntento`.
- Produces:
  - `RendimientoService` (bean), con:
    - `LocalDate hoy()`;
    - `Valores valores()`;
    - `record Datos(List<Evento> eventos, Set<String> imeisConCliente)` y `Datos datos(LocalDate desde, LocalDate hasta, Valores, Jornadas.Horarios, Set<LocalDate>)`;
    - `List<Niveles.Nivel> rehacerMes(YearMonth)`;
    - `void calibrar()`, `void recalcularEstimacion()`, `void tareaHoraria()`;
    - `record CargaHoy(Map<Integer, CargaPuntos.Fila> total, Map<Integer, CargaPuntos.Fila> pedidos, Map<Integer, RendimientoDAO.NivelGuardado> niveles, Map<Integer, Double> objetivoDia)`;
    - `CargaHoy cargaDeHoy(List<Asignacion> abiertas, List<Tecnico> tecnicos, ToDoubleFunction<Integer> horasHoy)`;
    - `static Asignacion asignacion(ReparacionResumen)`;
    - `VistaTecnicos vistaTecnicos()`, `void invalidar()`;
    - `static final String ACTOR = "ERP"`, `static final int DIAS_CARGA = 14`, `static final int MIN_CASOS_ESTIMACION = 30`;
  - `record VistaTecnicos(LocalDate hasta, Taller taller, List<Grupo> grupos)`, con:
    - `record Taller(Double esteMes, Double mesAnterior, Double estaSemana, Double semanaAnterior)`: puntos del taller entero (sin horas extra) por día laborable (lunes a viernes sin festivos) de cada periodo; null si el periodo no tiene días laborables;
    - `record Grupo(String papel, Double media, Double mejor, List<FilaTecnico> filas, Equipo equipo)`;
    - `record Equipo(Double nivel, Double objetivo, Double esteMes, Double mesAnterior, Double estaSemana, Double semanaAnterior, double horasExtraMes)`: la fila «Media del grupo», con la media de cada columna entre quienes tienen valor;
    - `record FilaTecnico(int idTec, String nombre, double nivel, double jornadas, boolean usaMediana, Double objetivo, Double esteMes, Double mesAnterior, Double estaSemana, Double semanaAnterior, double horasExtraMes, boolean horarioPropio, Double mediaGrupo, Double mejorGrupo, List<PorCategoria> mesPorCategoria)`;
  - `record PorCategoria(String categoria, double puntos)`.

Decisiones de esta tarea:
- **Una tarea cada hora** (`@Scheduled(initialDelay = 180_000, fixedDelay = 3_600_000)`) en vez de horas fijas:
  - si el mes en curso no tiene niveles: calibra y los calcula. Es la base inicial al desplegar y la del día 1;
  - si la estimación no se calculó hoy: la recalcula.

  Si falla, se apunta en el log y lo intenta a la hora siguiente.
- **Carga de hoy:** se leen las filas de los últimos `DIAS_CARGA` (14) días.
  - Lo hecho en una asignación abierta más antigua solo cuenta esos días.
  - Así cada petición del panel (cada 30 s por usuario) lee poco.
- **Vista:** caché hasta medianoche o hasta `invalidar()`.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.estadisticas.FilaTrabajo;
import com.reparaciones.servidor.estadisticas.Valores;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.*;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** Orquestación de la carga por puntos (spec 2026-12-17-carga-por-puntos §4, §7 y §11.3). Hoy = miércoles 16/12/2026. */
class RendimientoServiceTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16);
    static final YearMonth DIC = YearMonth.of(2026, 12);
    static final String A = "350000000000001";

    final RendimientoDAO dao = mock(RendimientoDAO.class);
    final DificultadPuntosDAO puntosDao = mock(DificultadPuntosDAO.class);
    final HorarioDAO horarioDao = mock(HorarioDAO.class);
    final CalendarioLaboral calendario = mock(CalendarioLaboral.class);
    final TecnicoDAO tecnicoDao = mock(TecnicoDAO.class);
    final LogDAO logDao = mock(LogDAO.class);
    final Clock reloj = Clock.fixed(HOY.atTime(10, 0).atZone(Jornada.MADRID).toInstant(), Jornada.MADRID);
    RendimientoService s;

    @BeforeEach void montar() {
        s = new RendimientoService(dao, puntosDao, horarioDao, calendario, tecnicoDao, logDao, reloj);
        when(puntosDao.getValores()).thenReturn(Valores.v7().mapa());
        when(horarioDao.todos()).thenReturn(Map.of());
        when(horarioDao.vigentes(any())).thenReturn(Map.of());
        when(calendario.festivos()).thenReturn(Set.of());
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(new Tecnico(1, "Técnico A", true, true, false),
                new Tecnico(2, "Técnico B", true, true, false)));
        when(dao.papeles()).thenReturn(Map.of(1, "REPARACION", 2, "POSVENTA"));
        when(dao.parametros()).thenReturn(Niveles.Parametros.porDefecto());
        when(dao.filas(any(), any())).thenReturn(List.of());
        when(dao.asignacionesCerradas(any(), any())).thenReturn(List.of());
    }

    @Test void sinNivelesDelMesCalibraYLosCalcula() {
        when(dao.hayNiveles(DIC)).thenReturn(false);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        s.tareaHoraria();
        verify(logDao).insertarIntento(eq("ERP"), eq("CALIBRACION_PUNTOS"), anyString());
        verify(dao).guardarNiveles(eq(DIC), argThat(l -> l.size() == 2), anyMap());
        verify(dao).filas(LocalDate.of(2026, 7, 3), LocalDate.of(2026, 11, 30));   // 6 meses (suelo 06/07) con 3 días antes
        verify(dao, never()).asignacionesCerradas(any(), any());
    }

    @Test void conNivelesYEstimacionDeAyerSoloRehaceLaEstimacion() {
        when(dao.hayNiveles(DIC)).thenReturn(true);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY.minusDays(1));
        s.tareaHoraria();
        verify(dao, never()).guardarNiveles(any(), any(), any());
        for (TipoAsignacion t : TipoAsignacion.values()) verify(dao).guardarEstimacionErp(t, null, 0);
    }

    @Test void siFallaNoRevienta() {
        when(dao.hayNiveles(any())).thenThrow(new RuntimeException("sin base"));
        assertDoesNotThrow(() -> s.tareaHoraria());
    }

    @Test void cargaDeHoyConSuNivelYSusHoras() {
        when(dao.niveles(DIC)).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "REPARACION", 800, 50, 16.0, false, 17.0, 20.0, 17.0),
                2, new RendimientoDAO.NivelGuardado(2, "POSVENTA", 0, 5, 15.0, true, null, null, null)));
        when(dao.estimacionVigente()).thenReturn(Map.of(TipoAsignacion.NORMAL, 1.14));
        when(dao.filas(HOY.minusDays(14), HOY)).thenReturn(List.of(new RendimientoDAO.Fila(
                new FilaTrabajo("R9", 1, A, HOY.atTime(9, 30), "bati13", null), true)));
        var abierta = new Asignacion("A9", 1, "350000000000002", HOY.atTime(9, 0), null, TipoAsignacion.NORMAL, false, false);
        var c = s.cargaDeHoy(List.of(abierta), tecnicoDao.getAllActivos(), id -> 9.0);
        var t1 = c.total().get(1);
        assertEquals(18.0, t1.cien(), 1e-9);              // 16 × 9 / 8
        assertEquals(1.0, t1.hecho(), 1e-9);
        assertEquals(1.14, t1.pendiente(), 1e-9);
        assertEquals(17.0 * 9 / 8, c.objetivoDia().get(1), 1e-9);
        assertEquals(1.0, c.pedidos().get(1).hecho(), 1e-9);    // el IMEI tiene cliente
        assertEquals(0, c.pedidos().get(1).pendiente(), 1e-9);  // la abierta no
        assertEquals(15.0 * 9 / 8, c.total().get(2).cien(), 1e-9);
        assertFalse(c.objetivoDia().containsKey(2));
    }

    @Test void unTecnicoSinNivelDelMesVaConLaMediana() {
        when(dao.niveles(DIC)).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "REPARACION", 800, 50, 16.0, false, null, null, 16.0)));
        when(dao.estimacionVigente()).thenReturn(Map.of());
        var c = s.cargaDeHoy(List.of(), tecnicoDao.getAllActivos(), id -> 8.0);
        assertEquals(16.0, c.total().get(2).cien(), 1e-9);
    }

    @Test void laVistaAgrupaPorPapelYSeGuardaHastaQueSeInvalida() {
        when(dao.niveles(DIC)).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "REPARACION", 800, 50, 16.0, false, null, null, 16.0),
                2, new RendimientoDAO.NivelGuardado(2, "POSVENTA", 900, 50, 18.0, false, null, null, null)));
        var v = s.vistaTecnicos();
        assertEquals(HOY.minusDays(1), v.hasta());
        assertEquals(List.of("REPARACION", "POSVENTA"), v.grupos().stream().map(VistaTecnicos.Grupo::papel).toList());
        assertEquals(16.0, v.grupos().get(0).media(), 1e-9);
        assertNull(v.grupos().get(1).media());
        assertNull(v.grupos().get(0).filas().get(0).esteMes());     // sin trabajo este mes
        assertEquals(List.of(), v.grupos().get(0).filas().get(0).mesPorCategoria());
        assertEquals(16.0, v.grupos().get(0).equipo().nivel(), 1e-9);      // «Media del grupo»
        assertNull(v.grupos().get(0).equipo().esteMes());
        assertEquals(0.0, v.taller().esteMes(), 1e-9);                        // días laborables del 1 al 15, sin puntos
        assertNull(RendimientoService.porDiaLaborable(List.of(), LocalDate.of(2026, 12, 19), LocalDate.of(2026, 12, 20), Set.of()));
        s.vistaTecnicos();
        verify(dao, times(1)).filas(any(), any());
        s.invalidar();
        s.vistaTecnicos();
        verify(dao, times(2)).filas(any(), any());
    }
}
```

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=RendimientoServiceTest 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `VistaTecnicos`**

`ren/VistaTecnicos.java`:

```java
package com.reparaciones.servidor.rendimiento;

import io.swagger.v3.oas.annotations.media.Schema;

import java.time.LocalDate;
import java.util.List;

/** Pestaña «Técnicos» de Estadísticas › Rendimiento (spec 2026-12-17-carga-por-puntos §12.2): puntos por jornada de 8 h. Los
 *  periodos en curso van hasta {@code hasta} (ayer); null = sin jornadas en ese periodo (guion en la web). Arriba, el taller
 *  entero (puntos por día laborable); al pie de cada grupo, su media de cada columna (pedido de Imad el 17/12). */
public record VistaTecnicos(LocalDate hasta, Taller taller, List<Grupo> grupos) {

    public record Taller(@Schema(nullable = true) Double esteMes, @Schema(nullable = true) Double mesAnterior,
                         @Schema(nullable = true) Double estaSemana, @Schema(nullable = true) Double semanaAnterior) {}

    public record Grupo(String papel, @Schema(nullable = true) Double media, @Schema(nullable = true) Double mejor,
                        List<FilaTecnico> filas, Equipo equipo) {}

    public record Equipo(@Schema(nullable = true) Double nivel, @Schema(nullable = true) Double objetivo,
                         @Schema(nullable = true) Double esteMes, @Schema(nullable = true) Double mesAnterior,
                         @Schema(nullable = true) Double estaSemana, @Schema(nullable = true) Double semanaAnterior,
                         double horasExtraMes) {}

    public record FilaTecnico(int idTec, String nombre, double nivel, double jornadas, boolean usaMediana,
                              @Schema(nullable = true) Double objetivo,
                              @Schema(nullable = true) Double esteMes, @Schema(nullable = true) Double mesAnterior,
                              @Schema(nullable = true) Double estaSemana, @Schema(nullable = true) Double semanaAnterior,
                              double horasExtraMes, boolean horarioPropio,
                              @Schema(nullable = true) Double mediaGrupo, @Schema(nullable = true) Double mejorGrupo,
                              List<PorCategoria> mesPorCategoria) {}

    /** Puntos de este mes (hasta ayer, sin horas extra) por categoría de Tarea («Batería», «Pantalla»…), de más a menos. */
    public record PorCategoria(String categoria, double puntos) {}
}
```

- [ ] **Step 4: Escribir `RendimientoService` y `TareaRendimiento`**

En `service/CargaTecnicos.java`, `private static boolean enEsperaDePieza` → `public static boolean enEsperaDePieza` (mismo cuerpo y comentario).

`ren/RendimientoService.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.estadisticas.*;
import com.reparaciones.servidor.model.ReparacionResumen;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.service.CargaTecnicos;
import com.reparaciones.servidor.util.Horario;
import com.reparaciones.servidor.util.Jornada;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.sql.Timestamp;
import java.time.*;
import java.util.*;
import java.util.function.ToDoubleFunction;
import java.util.stream.Collectors;

/**
 * Carga por puntos, nivel y objetivo de cada técnico (spec 2026-12-17-carga-por-puntos §4-§8, §10, §11.3). Une el motor v7
 * (paquete estadisticas) con la base. El nivel y el objetivo se guardan por mes (Objetivo_mes); lo demás se calcula al pedirlo.
 */
@Service
public class RendimientoService {

    private static final Logger log = LoggerFactory.getLogger(RendimientoService.class);

    /** Quién firma en el Log lo que hace el ERP solo. */
    public static final String ACTOR = "ERP";
    /** Días de filas que lee la carga de hoy (para lo hecho en asignaciones abiertas de días anteriores). */
    public static final int DIAS_CARGA = 14;
    public static final int MIN_CASOS_ESTIMACION = 30;
    static final double HORAS_JORNADA = 8.0;

    private final RendimientoDAO dao;
    private final DificultadPuntosDAO puntosDao;
    private final HorarioDAO horarioDao;
    private final CalendarioLaboral calendario;
    private final TecnicoDAO tecnicoDao;
    private final LogDAO logDao;
    private final Clock clock;

    private volatile VistaTecnicos vista;
    private volatile LocalDate vistaDe;

    @Autowired
    public RendimientoService(RendimientoDAO dao, DificultadPuntosDAO puntosDao, HorarioDAO horarioDao,
                              CalendarioLaboral calendario, TecnicoDAO tecnicoDao, LogDAO logDao) {
        this(dao, puntosDao, horarioDao, calendario, tecnicoDao, logDao, Clock.system(Jornada.MADRID));
    }

    RendimientoService(RendimientoDAO dao, DificultadPuntosDAO puntosDao, HorarioDAO horarioDao, CalendarioLaboral calendario,
                       TecnicoDAO tecnicoDao, LogDAO logDao, Clock clock) {
        this.dao = dao;
        this.puntosDao = puntosDao;
        this.horarioDao = horarioDao;
        this.calendario = calendario;
        this.tecnicoDao = tecnicoDao;
        this.logDao = logDao;
        this.clock = clock;
    }

    public LocalDate hoy() {
        return LocalDate.now(clock.withZone(Jornada.MADRID));
    }

    public Valores valores() {
        return new Valores(puntosDao.getValores());
    }

    Jornadas.Horarios horarios() {
        return Jornadas.desde(horarioDao.todos());
    }

    public record Datos(List<Evento> eventos, Set<String> imeisConCliente) {}

    /** Eventos con reparación, puntos y hora extra de los cierres entre dos días (incluidos). */
    public Datos datos(LocalDate desde, LocalDate hasta, Valores v, Jornadas.Horarios h, Set<LocalDate> festivos) {
        List<RendimientoDAO.Fila> filas = dao.filas(desde, hasta);
        Set<String> conCliente = new HashSet<>();
        List<FilaTrabajo> ft = new ArrayList<>(filas.size());
        for (RendimientoDAO.Fila f : filas) {
            ft.add(f.fila());
            if (f.conCliente() && f.fila().imei() != null) conCliente.add(f.fila().imei().strip());
        }
        List<Evento> ev = Tareas.eventos(ft).eventos();
        ev = Reparaciones.asignar(ev, v.unionDias());
        ev = Puntos.calcular(ev, v);
        ev = Jornadas.marcar(ev, h, festivos);
        return new Datos(ev, conCliente);
    }

    /** Papel de cada técnico activo con el rol Técnico (en el orden de TecnicoDAO). */
    Map<Integer, Papel> papeles() {
        Map<Integer, String> guardados = dao.papeles();
        Map<Integer, Papel> out = new LinkedHashMap<>();
        for (Tecnico t : tecnicoDao.getAllActivos())
            out.put(t.getIdTec(), Papel.valueOf(guardados.getOrDefault(t.getIdTec(), Papel.REPARACION.name())));
        return out;
    }

    /** Nivel y objetivo de un mes con lo que hay hoy en la base (tabla de puntos, papeles y parámetros vigentes). */
    public List<Niveles.Nivel> rehacerMes(YearMonth mes) {
        LocalDate desde = Niveles.desde(mes), hasta = Niveles.hasta(mes);
        Valores v = valores();
        Jornadas.Horarios h = horarios();
        Set<LocalDate> fest = calendario.festivos();
        List<Evento> ev = hasta.isBefore(desde) ? List.of()
                : datos(desde.minusDays(v.unionDias()), hasta, v, h, fest).eventos();
        Map<Integer, Niveles.Ritmo> ritmos = Niveles.ritmo(ev, h, fest, desde, hasta);
        List<Niveles.Nivel> niveles = Niveles.calcular(ritmos, papeles(), dao.parametros());
        dao.guardarNiveles(mes, niveles, ritmos);
        invalidar();
        return niveles;
    }

    /** Calibración del día 1 (spec §10.1): los minutos de las últimas 13 semanas, hasta ayer. */
    public void calibrar() {
        LocalDate hasta = hoy().minusDays(1), desde = hasta.minusDays(7L * CalibracionFilas.SEMANAS - 1);
        Valores v = valores();
        Jornadas.Horarios h = horarios();
        List<Evento> ev = datos(desde.minusDays(v.unionDias()), hasta, v, h, calendario.festivos()).eventos();
        Set<Integer> tecs = papeles().entrySet().stream()
                .filter(e -> e.getValue() != Papel.APOYO && e.getValue() != Papel.NO_CUENTA)
                .map(Map.Entry::getKey).collect(Collectors.toSet());
        Map<String, CalibracionFilas.Medida> medidas = CalibracionFilas.medir(ev, hasta, tecs);
        StringBuilder det = new StringBuilder();
        medidas.forEach((clave, m) -> {
            puntosDao.guardarErp(clave, m.puntos(), m.minutos(), m.casos());
            if (det.length() > 0) det.append(", ");
            det.append(clave).append(": ").append(Formato.num(m.puntos())).append(" (").append(Formato.num(m.minutos()))
                    .append(" min, ").append(m.casos()).append(" casos)");
        });
        logDao.insertarIntento(ACTOR, "CALIBRACION_PUNTOS", det.length() == 0 ? "sin medidas suficientes" : det.toString());
    }

    /** Estimación de la noche (spec §10.2): media real de los últimos 6 meses (nunca antes del suelo), hasta ayer. */
    public void recalcularEstimacion() {
        LocalDate hoy = hoy(), hasta = hoy.minusDays(1);
        LocalDate desde = hoy.minusMonths(Niveles.MESES);
        if (desde.isBefore(Niveles.SUELO)) desde = Niveles.SUELO;
        Valores v = valores();
        List<Evento> ev = datos(desde.minusDays(v.unionDias()), hasta, v, horarios(), calendario.festivos()).eventos();
        Map<TipoAsignacion, Estimaciones.Media> medias = Estimaciones.medias(dao.asignacionesCerradas(desde, hasta), ev);
        for (TipoAsignacion t : TipoAsignacion.values()) {
            Estimaciones.Media m = medias.get(t);
            if (m != null && m.casos() >= MIN_CASOS_ESTIMACION)
                dao.guardarEstimacionErp(t, Math.round(m.media() * 100) / 100.0, m.casos());
            else dao.guardarEstimacionErp(t, null, m == null ? 0 : m.casos());
        }
        invalidar();
    }

    /** Cada hora (TareaRendimiento): base del mes y estimación del día si faltan. Nunca lanza. */
    public void tareaHoraria() {
        try {
            YearMonth mes = YearMonth.from(hoy());
            if (!dao.hayNiveles(mes)) {
                calibrar();
                rehacerMes(mes);
            }
            LocalDate ultima = dao.estimacionCalculadaEl();
            if (ultima == null || ultima.isBefore(hoy())) recalcularEstimacion();
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la tarea de cada hora falló; se reintenta en una hora", e);
        }
    }

    public record CargaHoy(Map<Integer, CargaPuntos.Fila> total, Map<Integer, CargaPuntos.Fila> pedidos,
                           Map<Integer, RendimientoDAO.NivelGuardado> niveles, Map<Integer, Double> objetivoDia) {}

    /** La carga de hoy en los dos alcances (spec §5.3, §6 y §7). */
    public CargaHoy cargaDeHoy(List<Asignacion> abiertas, List<Tecnico> tecnicos, ToDoubleFunction<Integer> horasHoy) {
        LocalDate hoy = hoy();
        Valores v = valores();
        Datos d = datos(hoy.minusDays(DIAS_CARGA), hoy, v, horarios(), calendario.festivos());
        Map<TipoAsignacion, Double> est = dao.estimacionVigente();
        Map<Integer, RendimientoDAO.NivelGuardado> niv = dao.niveles(YearMonth.from(hoy));
        Double med = Niveles.mediana(niv.values().stream()
                .filter(n -> !n.usaMediana() && Papel.valueOf(n.papel()).cuentaEnRitmo())
                .map(RendimientoDAO.NivelGuardado::nivel).toList());
        double mediana = med == null ? 0 : med;
        Map<Integer, Double> cien = new LinkedHashMap<>();
        Map<Integer, Double> objDia = new HashMap<>();
        for (Tecnico t : tecnicos) {
            int id = t.getIdTec();
            double horas = horasHoy.applyAsDouble(id);
            RendimientoDAO.NivelGuardado n = niv.get(id);
            cien.put(id, (n == null ? mediana : n.nivel()) * horas / HORAS_JORNADA);
            if (n != null && n.objetivo() != null) objDia.put(id, n.objetivo() * horas / HORAS_JORNADA);
        }
        Set<String> conCliente = new HashSet<>(d.imeisConCliente());
        for (Asignacion a : abiertas) if (a.conCliente()) conCliente.add(a.imei());
        return new CargaHoy(CargaPuntos.calcular(hoy, d.eventos(), abiertas, est, cien, null),
                CargaPuntos.calcular(hoy, d.eventos(), abiertas, est, cien, conCliente::contains), niv, objDia);
    }

    /** Una asignación abierta del listado de siempre, con su fecha en hora de Madrid. */
    public static Asignacion asignacion(ReparacionResumen r) {
        LocalDateTime asig = r.getFechaAsig() == null ? LocalDateTime.MIN
                : Jornada.aMadrid(Timestamp.valueOf(r.getFechaAsig())).toLocalDateTime();
        return new Asignacion(r.getIdRep(), r.getIdTec(), r.getImei() == null ? "" : r.getImei().strip(), asig, null,
                TipoAsignacion.de(r.getIdRep(), r.isEsChasis()), CargaTecnicos.enEsperaDePieza(r),
                r.getCliente() != null && !r.getCliente().isEmpty());
    }

    /** Pestaña «Técnicos» (spec §12.2): se guarda hasta medianoche o hasta {@link #invalidar()}. */
    public VistaTecnicos vistaTecnicos() {
        LocalDate hoy = hoy();
        VistaTecnicos c = vista;
        if (c != null && hoy.equals(vistaDe)) return c;
        LocalDate ayer = hoy.minusDays(1);
        LocalDate iniMes = hoy.withDayOfMonth(1), iniMesAnt = iniMes.minusMonths(1);
        LocalDate iniSem = hoy.with(DayOfWeek.MONDAY), iniSemAnt = iniSem.minusWeeks(1);
        Valores v = valores();
        Jornadas.Horarios h = horarios();
        Set<LocalDate> fest = calendario.festivos();
        LocalDate desde = (iniMesAnt.isBefore(iniSemAnt) ? iniMesAnt : iniSemAnt).minusDays(v.unionDias());
        List<Evento> ev = datos(desde, ayer, v, h, fest).eventos();
        Map<Integer, Niveles.Ritmo> mes = iniMes.isAfter(ayer) ? Map.of() : Niveles.ritmo(ev, h, fest, iniMes, ayer);
        Map<Integer, Niveles.Ritmo> mesAnt = Niveles.ritmo(ev, h, fest, iniMesAnt, iniMes.minusDays(1));
        Map<Integer, Niveles.Ritmo> sem = iniSem.isAfter(ayer) ? Map.of() : Niveles.ritmo(ev, h, fest, iniSem, ayer);
        Map<Integer, Niveles.Ritmo> semAnt = Niveles.ritmo(ev, h, fest, iniSemAnt, iniSem.minusDays(1));
        Map<Integer, RendimientoDAO.NivelGuardado> niv = dao.niveles(YearMonth.from(hoy));
        Map<Integer, Papel> pap = papeles();
        Map<Integer, Horario> vigentes = horarioDao.vigentes(hoy);
        Niveles.Parametros p = dao.parametros();
        List<Tecnico> tecnicos = tecnicoDao.getAllActivos();
        List<VistaTecnicos.Grupo> grupos = new ArrayList<>();
        for (Papel g : List.of(Papel.REPARACION, Papel.CRISTAL, Papel.POSVENTA)) {
            List<VistaTecnicos.FilaTecnico> filas = new ArrayList<>();
            for (Tecnico t : tecnicos) {
                int id = t.getIdTec();
                if (pap.get(id) != g) continue;
                RendimientoDAO.NivelGuardado n = niv.get(id);
                filas.add(new VistaTecnicos.FilaTecnico(id, t.getNombre(), n == null ? 0 : n.nivel(),
                        n == null ? 0 : n.jornadas(), n == null || n.usaMediana(), n == null ? null : n.objetivo(),
                        porJornada(mes, id), porJornada(mesAnt, id), porJornada(sem, id), porJornada(semAnt, id),
                        mes.containsKey(id) ? mes.get(id).horasExtra() : 0,
                        vigentes.getOrDefault(id, Horario.TALLER).propio(),
                        n == null ? null : n.mediaGrupo(), n == null ? null : n.mejorGrupo(),
                        porCategoria(ev, id, iniMes, ayer)));
            }
            if (filas.isEmpty()) continue;
            filas.sort(Comparator.comparing(VistaTecnicos.FilaTecnico::nombre, java.text.Collator.getInstance(new Locale("es"))));
            Double media = null, mejor = null;
            if (g != Papel.POSVENTA) {
                media = filas.stream().filter(f -> !f.usaMediana()).mapToDouble(VistaTecnicos.FilaTecnico::nivel)
                        .boxed().collect(Collectors.averagingDouble(x -> x));
                if (filas.stream().noneMatch(f -> !f.usaMediana())) media = null;
                mejor = filas.stream().filter(f -> !f.usaMediana() && f.jornadas() >= p.minMejor())
                        .map(VistaTecnicos.FilaTecnico::nivel).max(Double::compare).orElse(null);
            }
            grupos.add(new VistaTecnicos.Grupo(g.name(), media, mejor, filas, equipo(filas)));
        }
        VistaTecnicos.Taller taller = new VistaTecnicos.Taller(
                porDiaLaborable(ev, iniMes, ayer, fest), porDiaLaborable(ev, iniMesAnt, iniMes.minusDays(1), fest),
                porDiaLaborable(ev, iniSem, ayer, fest), porDiaLaborable(ev, iniSemAnt, iniSem.minusDays(1), fest));
        VistaTecnicos out = new VistaTecnicos(ayer, taller, grupos);
        vista = out;
        vistaDe = hoy;
        return out;
    }

    /** La fila «Media del grupo»: la media de cada columna entre quienes tienen valor (null si nadie). */
    static VistaTecnicos.Equipo equipo(List<VistaTecnicos.FilaTecnico> filas) {
        return new VistaTecnicos.Equipo(
                media(filas.stream().filter(f -> !f.usaMediana()).map(f -> (Double) f.nivel()).toList()),
                media(filas.stream().map(VistaTecnicos.FilaTecnico::objetivo).toList()),
                media(filas.stream().map(VistaTecnicos.FilaTecnico::esteMes).toList()),
                media(filas.stream().map(VistaTecnicos.FilaTecnico::mesAnterior).toList()),
                media(filas.stream().map(VistaTecnicos.FilaTecnico::estaSemana).toList()),
                media(filas.stream().map(VistaTecnicos.FilaTecnico::semanaAnterior).toList()),
                filas.stream().mapToDouble(VistaTecnicos.FilaTecnico::horasExtraMes).average().orElse(0));
    }

    static Double media(List<Double> valores) {
        var ok = valores.stream().filter(Objects::nonNull).mapToDouble(Double::doubleValue).toArray();
        return ok.length == 0 ? null : Arrays.stream(ok).average().orElseThrow();
    }

    /** Puntos de todo el taller (sin horas extra) entre los días laborables del periodo; null si no hay ninguno. */
    static Double porDiaLaborable(List<Evento> ev, LocalDate desde, LocalDate hasta, Set<LocalDate> festivos) {
        if (hasta.isBefore(desde)) return null;
        int dias = 0;
        for (LocalDate d = desde; !d.isAfter(hasta); d = d.plusDays(1))
            if (d.getDayOfWeek().getValue() <= 5 && !festivos.contains(d)) dias++;
        if (dias == 0) return null;
        double suma = 0;
        for (Evento e : ev) if (!e.extra() && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta)) suma += e.puntos();
        return suma / dias;
    }

    static List<VistaTecnicos.PorCategoria> porCategoria(List<Evento> ev, int idTec, LocalDate desde, LocalDate hasta) {
        Map<String, Double> suma = new HashMap<>();
        for (Evento e : ev)
            if (e.idTec() == idTec && !e.extra() && e.puntos() > 0 && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta))
                suma.merge(e.tarea().categoria(), e.puntos(), Double::sum);
        return suma.entrySet().stream().sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .map(x -> new VistaTecnicos.PorCategoria(x.getKey(), Math.round(x.getValue() * 100) / 100.0)).toList();
    }

    private static Double porJornada(Map<Integer, Niveles.Ritmo> m, int id) {
        Niveles.Ritmo r = m.get(id);
        return r == null ? null : r.porJornada();
    }

    public void invalidar() {
        vista = null;
    }

    /** Cifras con coma y sin ceros de más («1,2», «0,625»), como el Log de los valores. */
    static final class Formato {
        private Formato() {}

        static String num(double v) {
            String s = java.math.BigDecimal.valueOf(v).setScale(3, java.math.RoundingMode.HALF_UP)
                    .stripTrailingZeros().toPlainString();
            if (!s.contains(".")) s += ".0";
            return s.replace('.', ',');
        }
    }
}
```

`ren/TareaRendimiento.java`:

```java
package com.reparaciones.servidor.rendimiento;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

/** Cada hora: la base del mes (calibración, nivel y objetivo) si falta, y la estimación del día si falta (spec §4). La primera
 *  vuelta, tres minutos después de arrancar: tras desplegar deja la base inicial sola. */
@Component
public class TareaRendimiento {

    private final RendimientoService servicio;

    public TareaRendimiento(RendimientoService servicio) {
        this.servicio = servicio;
    }

    @Scheduled(initialDelay = 180_000, fixedDelay = 3_600_000)
    public void ejecutar() {
        servicio.tareaHoraria();
    }
}
```

- [ ] **Step 5: Comprobar que pasa, con el contexto de Spring**

Run: `mvn -q test -Dtest='RendimientoServiceTest,OpenApiContractTest' 2>&1 | tail -15`
Expected: verde (6 + las del contrato). Si `averagingDouble` sobre una lista vacía da 0 en vez de null, ya lo tapa la línea siguiente (`noneMatch`).

- [ ] **Step 6: Commit**

```bash
git add src
git commit -m "feat(rendimiento): servicio de la carga por puntos, tarea de cada hora (base del mes y estimacion) y vista de tecnicos"
```

---

### Task 12: La carga del panel en puntos

**Files:**
- Modify: `model/CargaTecnicosRespuesta.java`, `controller/ReparacionController.java`
- Modify: `src/test/resources/autorizacion-1.3.1.txt` (firma de `getCargaTecnicos`)
- Test: `src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java`

**Interfaces:**
- Consumes: `RendimientoService.cargaDeHoy`, `RendimientoService.asignacion`, `CargaHoy` (Tarea 11).
- Produces:
  - `FilaCarga` gana, al final, cinco campos que pueden ser null: `puntosHecho`, `puntosPendiente`, `puntosCien`, `objetivoDia` (`Double`) y `usaMediana` (`Boolean`). Solo llevan valor para RENDIMIENTO.
  - `pctHecho`/`pctPendiente` pasan a salir de los puntos.
  - Si el cálculo en puntos falla (o devuelve null), salen los de antes, con un aviso en el log.

Son campos sueltos y no un objeto: un `$ref` no puede ser nulo en OpenAPI 3.0 (como en `UsuarioVista`).

- [ ] **Step 1: Escribir las pruebas**

En `CargaTecnicosControllerTest`:
- añadir `@MockBean com.reparaciones.servidor.rendimiento.RendimientoService rendimiento;`. Sin `when(...)`, devuelve null, así que las pruebas que ya hay siguen probando la fórmula de antes (la vuelta atrás);
- añadir:

```java
    private String rendimiento() {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(9, "rendimiento_r", "",
                java.util.Set.of(com.reparaciones.servidor.security.Rol.RENDIMIENTO), null, 0));
    }

    private void mockearPuntos() {
        var fila1 = new com.reparaciones.servidor.rendimiento.CargaPuntos.Fila(1, 9.0, 3.0, 18.0, 50.0, 16.6667);
        var fila2 = new com.reparaciones.servidor.rendimiento.CargaPuntos.Fila(2, 0, 0, 16.0, 0, 0);
        var nivel1 = new com.reparaciones.servidor.rendimiento.RendimientoDAO.NivelGuardado(1, "REPARACION", 800, 50, 16.0,
                false, null, null, 17.0);
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenReturn(new com.reparaciones.servidor.rendimiento.RendimientoService.CargaHoy(
                java.util.Map.of(1, fila1, 2, fila2), java.util.Map.of(1, fila1, 2, fila2),
                java.util.Map.of(1, nivel1), java.util.Map.of(1, 19.125)));
    }

    @Test void logisticaVePorcentajesEnPuntosPeroNoLosPuntos() throws Exception {
        mockearTecnicosActivos();
        when(dao.getAsignaciones(any())).thenReturn(List.of());
        mockearPuntos();
        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", supertecnico()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[?(@.idTec == 1)].pctHecho").value(50.0))
                .andExpect(jsonPath("$.total[?(@.idTec == 1)].puntosHecho").value(org.hamcrest.Matchers.contains((Object) null)));
    }

    @Test void rendimientoYAdminVenLosPuntos() throws Exception {
        mockearTecnicosActivos();
        when(dao.getAsignaciones(any())).thenReturn(List.of());
        mockearPuntos();
        for (String quien : List.of(rendimiento(), admin()))
            mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", quien))
                    .andExpect(status().isOk())
                    .andExpect(jsonPath("$.total[?(@.idTec == 1)].puntosHecho").value(9.0))
                    .andExpect(jsonPath("$.total[?(@.idTec == 1)].puntosCien").value(18.0))
                    .andExpect(jsonPath("$.total[?(@.idTec == 1)].objetivoDia").value(19.125))
                    .andExpect(jsonPath("$.total[?(@.idTec == 1)].usaMediana").value(false))
                    .andExpect(jsonPath("$.total[?(@.idTec == 2)].usaMediana").value(true));
    }

    @Test void siLosPuntosFallanVaLaCargaDeAntes() throws Exception {
        mockearTecnicosActivos();
        when(dao.getAsignaciones(any())).thenReturn(List.of(asig("A1", 1, null)));
        when(rendimiento.cargaDeHoy(any(), any(), any())).thenThrow(new RuntimeException("sin base"));
        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", admin()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[?(@.idTec == 1)].puntosHecho").value(org.hamcrest.Matchers.contains((Object) null)));
    }

    @Test void elTecnicoNoVeLaCarga() throws Exception {
        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", tecnico()))
                .andExpect(status().isForbidden());
    }
```

Si `elTecnicoNoVeLaCarga` ya existe con otro nombre, no duplicarla. Los ayudantes `mockearTecnicosActivos()`, `asig(...)`, `tecnico()`, `supertecnico()` y `admin()` son los de la prueba que ya hay; si se llaman de otra forma, usar los suyos. Si el JSON del servidor omite los campos nulos (`spring.jackson.default-property-inclusion`), comprobar los null con `jsonPath("$.total[?(@.idTec == 1)].puntosHecho").doesNotExist()`; antes, mirar cómo comprueba los nulos `UsuariosControllerTest` (campo `esGlass` de quien no es técnico) y hacer lo mismo. Si el filtro JWT rechaza al usuario 9 por no existir, hacer como en las demás pruebas que crean usuarios con `Set<Rol>` (buscar `UsuariosOperativosTestConfig`).

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest=CargaTecnicosControllerTest 2>&1 | tail -20`
Expected: falla (no existe `puntosHecho`; `pctHecho` sale con la fórmula de antes).

- [ ] **Step 3: Implementar**

`CargaTecnicosRespuesta.FilaCarga`:

```java
    /** Una fila: el técnico y sus porcentajes del día ya escalados a SU jornada de hoy. horasHoy: esas horas (0 = no
     *  trabaja hoy); horarioPropio: si hoy tiene un horario propio (1.11.0). Desde la carga por puntos (spec
     *  2026-12-17-carga-por-puntos §11.4), los % salen de los puntos; los cinco últimos campos solo van con el rol
     *  RENDIMIENTO (null para los demás). */
    public record FilaCarga(int idTec, String nombre, double pctHecho, double pctPendiente,
                            DesgloseDto hecho, DesgloseDto pendiente, boolean sinJornada,
                            double horasHoy, boolean horarioPropio,
                            @Schema(nullable = true) Double puntosHecho,
                            @Schema(nullable = true) Double puntosPendiente,
                            @Schema(nullable = true) Double puntosCien,
                            @Schema(nullable = true) Double objetivoDia,
                            @Schema(nullable = true) Boolean usaMediana) {}
```

(con `import io.swagger.v3.oas.annotations.media.Schema;`).

`ReparacionController`:
- añadir `RendimientoService rendimiento` como último parámetro del constructor (campo `private final RendimientoService rendimiento;`);
- arreglar los `new ReparacionController(` de las pruebas (`grep -rn "new ReparacionController(" src/test`) con `mock(RendimientoService.class)`;
- si la clase no tiene `log`, añadir `private static final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger(ReparacionController.class);`;
- sustituir `getCargaTecnicos` y `filas` por:

```java
    @PreAuthorize("hasAnyRole('LOGISTICA','RENDIMIENTO')")
    @GetMapping("/carga-tecnicos")
    public CargaTecnicosRespuesta getCargaTecnicos(@AuthenticationPrincipal UsuarioPrincipal principal) {
        CargaAsignacionesService.Estado estado = cargaAsignaciones.cargar();
        List<ReparacionResumen> abiertas = estado.abiertas();
        List<ReparacionResumen> cerradasHoy = estado.cerradasHoy();
        DayOfWeek dia = CargaTecnicos.diaDeHoy();
        List<Tecnico> tecnicos = tecnicoDao.getAllActivos();
        java.util.function.ToDoubleFunction<Integer> horasHoy = id -> estado.horarioDe(id).horasDe(dia);
        RendimientoService.CargaHoy puntos = null;
        try {
            puntos = rendimiento.cargaDeHoy(abiertas.stream().map(RendimientoService::asignacion).toList(), tecnicos, horasHoy);
        } catch (RuntimeException e) {
            // degradación deliberada: con la fórmula de antes se sigue pudiendo asignar (spec 2026-12-17 §11.4)
            log.warn("La carga en puntos falló; se usa la de antes", e);
        }
        boolean verPuntos = principal != null && principal.tiene(Rol.RENDIMIENTO);
        return new CargaTecnicosRespuesta(
                filas(CargaTecnicos.calcularDia(abiertas, cerradasHoy, horasHoy, true, estado.inicioHoy()),
                        puntos == null ? null : puntos.pedidos(), puntos, verPuntos, estado, dia, tecnicos),
                filas(CargaTecnicos.calcularDia(abiertas, cerradasHoy, horasHoy, false, estado.inicioHoy()),
                        puntos == null ? null : puntos.total(), puntos, verPuntos, estado, dia, tecnicos));
    }

    /** Una fila por técnico ACTIVO, con ceros para quien no aparezca en el mapa, cada una con sus horas de hoy (1.11.0). El
     *  desglose (recuentos del tooltip) sale siempre de las asignaciones; los % salen de los puntos si los hay. */
    private List<CargaTecnicosRespuesta.FilaCarga> filas(Map<Integer, CargaTecnicos.DiaTecnico> mapa,
                                                          Map<Integer, CargaPuntos.Fila> enPuntos,
                                                          RendimientoService.CargaHoy carga, boolean verPuntos,
                                                          CargaAsignacionesService.Estado estado,
                                                          DayOfWeek dia, List<Tecnico> tecnicos) {
        CargaTecnicos.Desglose vacio = new CargaTecnicos.Desglose(0, 0, 0, 0, 0, 0);
        return tecnicos.stream()
                .map(t -> {
                    var horario = estado.horarioDe(t.getIdTec());
                    double horas = horario.horasDe(dia);
                    CargaTecnicos.DiaTecnico dt = mapa.getOrDefault(t.getIdTec(),
                            new CargaTecnicos.DiaTecnico(0, 0, vacio, vacio, horas <= 0));
                    CargaPuntos.Fila p = enPuntos == null ? null : enPuntos.get(t.getIdTec());
                    double pctHecho = p == null ? dt.pctHecho() : p.pctHecho();
                    double pctPendiente = p == null ? dt.pctPendiente() : p.pctPendiente();
                    boolean conPuntos = verPuntos && p != null;
                    var nivel = conPuntos ? carga.niveles().get(t.getIdTec()) : null;
                    return new CargaTecnicosRespuesta.FilaCarga(
                            t.getIdTec(), t.getNombre(), pctHecho, pctPendiente,
                            dto(dt.hecho()), dto(dt.pendiente()), dt.sinJornada(), horas, horario.propio(),
                            conPuntos ? p.hecho() : null, conPuntos ? p.pendiente() : null, conPuntos ? p.cien() : null,
                            conPuntos ? carga.objetivoDia().get(t.getIdTec()) : null,
                            conPuntos ? (nivel == null || nivel.usaMediana()) : null);
                })
                .toList();
    }
```

(con los `import` de `RendimientoService`, `CargaPuntos` y `security.Rol`).

En `src/test/resources/autorizacion-1.3.1.txt`, cambiar la firma de la línea de la carga:

```
com.reparaciones.servidor.controller.ReparacionController#getCargaTecnicos(UsuarioPrincipal)	hasAnyRole('SUPERTECNICO','ADMIN')
```

(la expresión antigua no se toca: es la de la 1.3.1).

- [ ] **Step 4: Comprobar que pasa**

Run: `mvn -q test -Dtest='CargaTecnicosControllerTest,EquivalenciaAutorizacionTest,OpenApiContractTest,ReparacionController*' 2>&1 | tail -15`
Expected: verde. Las pruebas que ya había siguen con sus % de antes: el mock devuelve null.

- [ ] **Step 5: Commit**

```bash
git add src
git commit -m "feat(rendimiento): la carga del panel en puntos, con los puntos solo para RENDIMIENTO y la de antes si falla"
```

---

### Task 13: API de Estadísticas › Rendimiento

**Files:**
- Create: `ren/RendimientoController.java`, `ren/VistasRendimiento.java`, `ren/TextosPuntos.java`
- Modify: `ren/RendimientoService.java` (métodos de la vista y de los cambios)
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoCambiosTest.java`, `RendimientoControllerTest.java`

**Interfaces:**
- Consumes: `RendimientoService`, `RendimientoDAO`, `DificultadPuntosDAO.getFilas/fijarAMano/quitarAMano/actualizar`, `CalibracionFilas.MEDIBLES`, `Reparaciones`, `Puntos`.
- Produces (todo bajo `/api/rendimiento`, `hasRole('RENDIMIENTO')`):

| Método y ruta | Cuerpo | Respuesta |
|---|---|---|
| `GET /tecnicos` | — | `VistaTecnicos` |
| `GET /puntos-fila` | — | `TablaPuntos { filas: FilaPuntosVista[], reglas: Regla[], registro: CambioVista[] }` |
| `PUT /puntos-fila` | `CambioValor[]` (`{clave, puntos}`; `puntos: null` = quitar lo puesto a mano) | 204 / 422 |
| `GET /estimacion` | — | `FilaEstimacionVista[]` |
| `PUT /estimacion` | `CambioValor[]` (`clave` = NORMAL, CHASIS, GLASS o PULIDO) | 204 / 422 |
| `GET /objetivos` | — | `Objetivos {pesoMedia, pesoMejor, minMejor, minObjetivo}` |
| `PUT /objetivos` | `Objetivos` | 204 / 422 |
| `POST /objetivos/previa` | `Objetivos` | `PreviaObjetivo[]` |
| `POST /calculadora` | `string[]` (claves) | `Calculo { lineas: LineaCalculo[], total }` |

Reglas de los cambios (spec §10):
- **PUT puntos-fila:**
  - clave desconocida → 422 «Clave desconocida: x»;
  - puntos fuera de 0-99,999 → 422 «Puntos fuera de rango para x»;
  - `null` en una clave que no se mide → 422 «x no se mide por tiempo: no tiene valor del ERP al que volver.»;
  - en una clave medible, un número la fija a mano y `null` la devuelve al ERP;
  - en una que no se mide, el número cambia el valor (`actualizar`);
  - lo que no cambia, no se escribe;
  - si cambia algo: Log `PUNTOS_FILA` («pantalla: 1,47 -> 1,6 (a mano)», «otro: 0,75 (a mano) -> 1,2 (ERP)») y `rehacerMes(mes en curso)`.
- **PUT estimacion:** las mismas reglas. Las cuatro claves se pueden fijar y devolver al ERP. Log `ESTIMACION_CARGA`. Solo `invalidar()`: no cambia los niveles.
- **PUT objetivos:**
  - pesos de 0 a 100 y mínimos de 1 a 250, si no 422;
  - Log `OBJETIVOS_RENDIMIENTO` («peso media: 10 -> 15»);
  - no recalcula nada: se aplica el día 1 siguiente.
- **POST objetivos/previa:** con los niveles guardados del mes (`PUNTOS` y `JORNADAS`) y los parámetros del cuerpo, los objetivos que saldrían. No escribe.
- **POST calculadora:** las claves como tareas de un mismo teléfono, del mismo técnico y a la misma hora, con la tabla vigente. glass, marco y láser van como trabajo de glass (G) y pulido como pulido (P). Una clave desconocida da 422.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/rendimiento/RendimientoCambiosTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.dao.DificultadPuntosDAO;
import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.TecnicoDAO;
import com.reparaciones.servidor.estadisticas.Valores;
import com.reparaciones.servidor.model.Tecnico;
import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Jornada;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.web.server.ResponseStatusException;

import java.time.*;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** Cambios de las tablas y los objetivos, vista previa y calculadora (spec 2026-12-17-carga-por-puntos §10 y §12.2). */
class RendimientoCambiosTest {

    static final LocalDate HOY = LocalDate.of(2026, 12, 16);
    static final YearMonth DIC = YearMonth.of(2026, 12);

    final RendimientoDAO dao = mock(RendimientoDAO.class);
    final DificultadPuntosDAO puntosDao = mock(DificultadPuntosDAO.class);
    final HorarioDAO horarioDao = mock(HorarioDAO.class);
    final CalendarioLaboral calendario = mock(CalendarioLaboral.class);
    final TecnicoDAO tecnicoDao = mock(TecnicoDAO.class);
    final LogDAO logDao = mock(LogDAO.class);
    RendimientoService s;

    static DificultadPuntosDAO.FilaPuntos fila(String clave, double puntos, Double erp, boolean aMano) {
        return new DificultadPuntosDAO.FilaPuntos(clave, puntos, erp, aMano, null, null, null);
    }

    @BeforeEach void montar() {
        s = new RendimientoService(dao, puntosDao, horarioDao, calendario, tecnicoDao, logDao,
                Clock.fixed(HOY.atTime(10, 0).atZone(Jornada.MADRID).toInstant(), Jornada.MADRID));
        when(puntosDao.getValores()).thenReturn(Valores.v7().mapa());
        when(puntosDao.getFilas()).thenReturn(List.of(fila("pantalla", 1.47, 1.47, false), fila("otro", 0.75, 1.2, true),
                fila("glass", 0.625, null, false), fila("comb_segunda", 0.5, null, false)));
        when(horarioDao.todos()).thenReturn(Map.of());
        when(calendario.festivos()).thenReturn(Set.of());
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(new Tecnico(1, "Técnico A", true, true, false),
                new Tecnico(2, "Técnico B", true, true, false), new Tecnico(3, "Técnico C", true, true, false)));
        when(dao.papeles()).thenReturn(Map.of(1, "REPARACION", 2, "REPARACION", 3, "REPARACION"));
        when(dao.parametros()).thenReturn(Niveles.Parametros.porDefecto());
        when(dao.filas(any(), any())).thenReturn(List.of());
    }

    @Test void fijarAManoYVolverAlErpRehaceElMes() {
        s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("pantalla", 1.6),
                new VistasRendimiento.CambioValor("otro", null)), 7);
        verify(puntosDao).fijarAMano("pantalla", 1.6);
        verify(puntosDao).quitarAMano("otro");
        verify(logDao).insertar(7, "PUNTOS_FILA", "pantalla: 1,47 -> 1,6 (a mano), otro: 0,75 (a mano) -> 1,2 (ERP)");
        verify(dao).guardarNiveles(eq(DIC), anyList(), anyMap());
    }

    @Test void loQueNoSeMideSeCambiaSinMarcaYNoSePuedeDevolverAlErp() {
        s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("glass", 0.7)), 7);
        verify(puntosDao).actualizar("glass", 0.7);
        verify(puntosDao, never()).fijarAMano(any(), anyDouble());
        var e = assertThrows(ResponseStatusException.class,
                () -> s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("glass", null)), 7));
        assertEquals(422, e.getStatusCode().value());
    }

    @Test void validaAntesDeEscribirNada() {
        assertThrows(ResponseStatusException.class, () -> s.cambiarPuntos(List.of(
                new VistasRendimiento.CambioValor("pantalla", 1.6), new VistasRendimiento.CambioValor("jefe", 1.0)), 7));
        assertThrows(ResponseStatusException.class, () -> s.cambiarPuntos(List.of(
                new VistasRendimiento.CambioValor("pantalla", -1.0)), 7));
        verify(puntosDao, never()).fijarAMano(any(), anyDouble());
    }

    @Test void sinCambiosNoEscribeNiRehace() {
        s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("comb_segunda", 0.5)), 7);
        verifyNoInteractions(logDao);
        verify(dao, never()).guardarNiveles(any(), any(), any());
    }

    @Test void estimacionAManoYVuelta() {
        when(dao.estimacion()).thenReturn(List.of(
                new RendimientoDAO.FilaEstimacion(TipoAsignacion.NORMAL, 1.14, 1.2, false, 640),
                new RendimientoDAO.FilaEstimacion(TipoAsignacion.GLASS, 1.43, 1.71, true, 300)));
        s.cambiarEstimacion(List.of(new VistasRendimiento.CambioValor("NORMAL", 1.3),
                new VistasRendimiento.CambioValor("GLASS", null)), 7);
        verify(dao).fijarEstimacion(TipoAsignacion.NORMAL, 1.3);
        verify(dao).quitarEstimacionAMano(TipoAsignacion.GLASS);
        verify(logDao).insertar(7, "ESTIMACION_CARGA", "NORMAL: 1,14 -> 1,3 (a mano), GLASS: 1,43 (a mano) -> 1,71 (ERP)");
        verify(dao, never()).guardarNiveles(any(), any(), any());
    }

    @Test void objetivosSeGuardanYSeValidan() {
        s.cambiarObjetivos(new VistasRendimiento.Objetivos(15, 20, 40, 20), 7);
        verify(dao).guardarParametros(new Niveles.Parametros(15, 20, 40, 20));
        verify(logDao).insertar(7, "OBJETIVOS_RENDIMIENTO", "peso media: 10 -> 15");
        assertThrows(ResponseStatusException.class, () -> s.cambiarObjetivos(new VistasRendimiento.Objetivos(150, 20, 40, 20), 7));
        assertThrows(ResponseStatusException.class, () -> s.cambiarObjetivos(new VistasRendimiento.Objetivos(10, 20, 0, 20), 7));
    }

    @Test void laVistaPreviaUsaLosNivelesGuardados() {
        when(dao.niveles(DIC)).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "REPARACION", 770, 50, 15.4, false, 17.6, 20.2, 16.58),
                2, new RendimientoDAO.NivelGuardado(2, "REPARACION", 675, 45, 15.0, false, null, null, null),
                3, new RendimientoDAO.NivelGuardado(3, "REPARACION", 1212, 60, 20.2, false, null, null, 20.2)));
        var p = s.previaObjetivos(new VistasRendimiento.Objetivos(0, 50, 40, 20));
        var t1 = p.stream().filter(x -> x.idTec() == 1).findFirst().orElseThrow();
        assertEquals("Técnico A", t1.nombre());
        assertEquals(16.58, t1.objetivoActual(), 1e-9);
        assertEquals(15.4 + 0.5 * 4.8, t1.objetivoNuevo(), 1e-9);
        verify(dao, never()).guardarParametros(any());
    }

    @Test void calculadoraConLasReglasV7() {
        var c = s.calcular(List.of("bateria", "pantalla"));
        assertEquals(2.0, c.total(), 1e-9);
        assertEquals(List.of("Batería", "Pantalla"), c.lineas().stream().map(VistasRendimiento.LineaCalculo::nombre).toList());
        assertEquals(0.5, c.lineas().get(0).puntos(), 1e-9);
        assertEquals(1.0, c.lineas().get(0).base(), 1e-9);
        assertEquals(0.75, s.calcular(List.of("abrir", "cerrar")).total(), 1e-9);
        assertEquals(3.25, s.calcular(List.of("chasis", "bateria")).total(), 1e-9);
        assertThrows(ResponseStatusException.class, () -> s.calcular(List.of("jefe")));
    }
}
```

`src/test/java/com/reparaciones/servidor/rendimiento/RendimientoControllerTest.java`: igual de montaje que `CargaTecnicosControllerTest` (mismas anotaciones `@SpringBootTest`, `@AutoConfigureMockMvc`, `@Import(UsuariosOperativosTestConfig.class)`, `@TestPropertySource` copiado tal cual), con `@MockBean RendimientoService rendimiento;` y:

```java
    @Test void soloRendimientoYAdmin() throws Exception {
        when(rendimiento.vistaTecnicos()).thenReturn(new VistaTecnicos(java.time.LocalDate.of(2026, 12, 15), List.of()));
        mvc.perform(get("/api/rendimiento/tecnicos").header("Authorization", tecnico())).andExpect(status().isForbidden());
        mvc.perform(get("/api/rendimiento/tecnicos").header("Authorization", supertecnico())).andExpect(status().isForbidden());
        mvc.perform(get("/api/rendimiento/tecnicos").header("Authorization", admin())).andExpect(status().isOk());
        mvc.perform(get("/api/rendimiento/tecnicos").header("Authorization", rendimiento()))
                .andExpect(status().isOk()).andExpect(jsonPath("$.hasta").value("2026-12-15"));
    }

    @Test void elPutPasaQuienLoHace() throws Exception {
        mvc.perform(put("/api/rendimiento/puntos-fila").header("Authorization", rendimiento())
                        .contentType("application/json").content("[{\"clave\":\"otro\",\"puntos\":null}]"))
                .andExpect(status().isNoContent());
        verify(rendimiento).cambiarPuntos(List.of(new VistasRendimiento.CambioValor("otro", null)), 9);
    }
```

(con los mismos `tecnico()`, `supertecnico()`, `admin()` y `rendimiento()` que `CargaTecnicosControllerTest`, y los `import` estáticos de `put`, `verify`).

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest='RendimientoCambiosTest,RendimientoControllerTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR.

- [ ] **Step 3: Escribir `VistasRendimiento` y `TextosPuntos`**

`ren/VistasRendimiento.java`:

```java
package com.reparaciones.servidor.rendimiento;

import io.swagger.v3.oas.annotations.media.Schema;

import java.time.LocalDateTime;
import java.util.List;

/** Cuerpos y respuestas de /api/rendimiento (spec 2026-12-17-carga-por-puntos §11.4 y §12.2). */
public final class VistasRendimiento {

    private VistasRendimiento() {}

    /** Una tarea de la tabla de puntos por fila. medible = el ERP la calcula (si no, solo a mano y sin «×»). */
    public record FilaPuntosVista(String clave, String nombre, double puntos, @Schema(nullable = true) Double puntosErp,
                                  boolean aMano, boolean medible, boolean principal,
                                  @Schema(nullable = true) Double minutos, @Schema(nullable = true) Integer casos,
                                  String reconoce) {}

    public record Regla(String clave, String nombre, double valor, String explicacion) {}

    public record CambioVista(LocalDateTime fecha, @Schema(nullable = true) String usuario, String accion, String detalle) {}

    public record TablaPuntos(List<FilaPuntosVista> filas, List<Regla> reglas, List<CambioVista> registro) {}

    /** puntos = null: quitar lo puesto a mano y volver al valor del ERP. */
    public record CambioValor(String clave, @Schema(nullable = true) Double puntos) {}

    public record FilaEstimacionVista(String tipo, String nombre, double puntos, @Schema(nullable = true) Double puntosErp,
                                      boolean aMano, @Schema(nullable = true) Integer casos) {}

    public record Objetivos(double pesoMedia, double pesoMejor, double minMejor, double minObjetivo) {}

    public record PreviaObjetivo(int idTec, String nombre, String papel, double nivel, boolean usaMediana,
                                 @Schema(nullable = true) Double objetivoActual, @Schema(nullable = true) Double objetivoNuevo) {}

    public record LineaCalculo(String clave, String nombre, double base, double puntos) {}

    public record Calculo(List<LineaCalculo> lineas, double total) {}
}
```

`ren/TextosPuntos.java`. Los textos se cotejan con la pestaña «Puntos por fila» del prototipo; si el prototipo dice otra cosa, manda el prototipo:

```java
package com.reparaciones.servidor.rendimiento;

import java.util.LinkedHashMap;
import java.util.Map;

/** Nombres y «cómo la reconoce el ERP» de la tabla de puntos por fila (spec 2026-12-17-carga-por-puntos §5.1). En el orden
 *  de la tabla: principales primero, de más a menos valor v7. */
public final class TextosPuntos {

    private TextosPuntos() {}

    public record Texto(String nombre, String reconoce, boolean principal) {}

    public static final Map<String, Texto> TAREAS;
    public static final Map<String, String[]> REGLAS;
    static {
        LinkedHashMap<String, Texto> t = new LinkedHashMap<>();
        t.put("chasis", new Texto("Chasis", "Pieza «cha…»", true));
        t.put("pantalla", new Texto("Pantalla", "Pieza «lcd…» (también las acabadas en «ic»)", true));
        t.put("puerto_carga", new Texto("Puerto de carga", "Pieza «carg…»", true));
        t.put("bateria", new Texto("Batería", "Pieza «bat…»", true));
        t.put("tapa", new Texto("Tapa trasera", "Pieza «tapa…», o «otro» que dice «tapa»", true));
        t.put("face_id", new Texto("Face ID", "Pieza «face…»", true));
        t.put("digitalizador", new Texto("Digitalizador", "Pieza «dg…»", true));
        t.put("camara", new Texto("Cámara", "Pieza «cam…» o «flexcam…»", true));
        t.put("otro", new Texto("Otro", "«Otro» con cualquier otro texto: lavado, altavoz, botonera… (máximo 1,5 por teléfono)", false));
        t.put("pulido", new Texto("Pulido", "Trabajo de pulido, u «otro» que dice «pulir»", false));
        t.put("glass", new Texto("Glass", "Pieza «gi…» o «gix…» en un trabajo de glass", false));
        t.put("marco", new Texto("Marco", "Pieza «mc…» en un trabajo de glass", false));
        t.put("abrir", new Texto("Abrir", "«Otro» que dice «abrir»; solo si el teléfono no lleva otro trabajo con puntos ni pantalla", false));
        t.put("cerrar", new Texto("Cerrar", "«Otro» que dice «cerrar»; igual que abrir", false));
        t.put("laser", new Texto("Láser", "«Otro» que dice «laser»", false));
        TAREAS = java.util.Collections.unmodifiableMap(t);

        LinkedHashMap<String, String[]> r = new LinkedHashMap<>();
        r.put("comb_segunda", new String[]{"Segunda principal y siguientes",
                "La principal de más puntos cuenta entera; las demás, por este factor (0,5 = la mitad)."});
        r.put("comb_bateria_chasis", new String[]{"Batería o tapa con chasis", "Lo que vale la batería o la tapa si va con un chasis."});
        r.put("comb_tope_otro", new String[]{"Máximo de «otro» por teléfono", "Si los «otro» pasan de aquí, se reducen en proporción."});
        r.put("comb_tope_telefono", new String[]{"Máximo por teléfono", "Si un teléfono pasa de aquí, todas sus líneas se reducen en proporción."});
        r.put("union_dias", new String[]{"Días para juntar una reparación",
                "Lo del mismo técnico al mismo IMEI con huecos de hasta estos días es una sola reparación."});
        REGLAS = java.util.Collections.unmodifiableMap(r);
    }
}
```

- [ ] **Step 4: Añadir los métodos al servicio**

En `RendimientoService` (con `import org.springframework.http.HttpStatus;` y `import org.springframework.web.server.ResponseStatusException;`):

```java
    private static ResponseStatusException regla(String msg) {
        return new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY, msg);
    }

    private static void validarRango(String clave, Double puntos) {
        if (puntos != null && (puntos < 0 || puntos > 99.999)) throw regla("Puntos fuera de rango para " + clave);
    }

    public VistasRendimiento.TablaPuntos tablaPuntos() {
        Map<String, DificultadPuntosDAO.FilaPuntos> filas = new HashMap<>();
        for (DificultadPuntosDAO.FilaPuntos f : puntosDao.getFilas()) filas.put(f.clave(), f);
        List<VistasRendimiento.FilaPuntosVista> tareas = new ArrayList<>();
        TextosPuntos.TAREAS.forEach((clave, t) -> {
            DificultadPuntosDAO.FilaPuntos f = filas.get(clave);
            if (f == null) return;
            tareas.add(new VistasRendimiento.FilaPuntosVista(clave, t.nombre(), f.puntos(), f.puntosErp(), f.aMano(),
                    CalibracionFilas.MEDIBLES.containsKey(clave), t.principal(), f.minutos(), f.casos(), t.reconoce()));
        });
        List<VistasRendimiento.Regla> reglas = new ArrayList<>();
        TextosPuntos.REGLAS.forEach((clave, r) -> {
            DificultadPuntosDAO.FilaPuntos f = filas.get(clave);
            if (f != null) reglas.add(new VistasRendimiento.Regla(clave, r[0], f.puntos(), r[1]));
        });
        List<VistasRendimiento.CambioVista> registro = dao.registro(30).stream()
                .map(c -> new VistasRendimiento.CambioVista(c.fecha(), c.usuario(), c.accion(), c.detalle())).toList();
        return new VistasRendimiento.TablaPuntos(tareas, reglas, registro);
    }

    public void cambiarPuntos(List<VistasRendimiento.CambioValor> cambios, int idUsu) {
        Map<String, DificultadPuntosDAO.FilaPuntos> filas = new HashMap<>();
        for (DificultadPuntosDAO.FilaPuntos f : puntosDao.getFilas()) filas.put(f.clave(), f);
        for (VistasRendimiento.CambioValor c : cambios) {
            if (c.clave() == null || !filas.containsKey(c.clave())) throw regla("Clave desconocida: " + c.clave());
            validarRango(c.clave(), c.puntos());
            if (c.puntos() == null && !CalibracionFilas.MEDIBLES.containsKey(c.clave()))
                throw regla(c.clave() + " no se mide por tiempo: no tiene valor del ERP al que volver.");
        }
        StringBuilder det = new StringBuilder();
        for (VistasRendimiento.CambioValor c : cambios) {
            DificultadPuntosDAO.FilaPuntos f = filas.get(c.clave());
            boolean medible = CalibracionFilas.MEDIBLES.containsKey(c.clave());
            String antes = Formato.num(f.puntos()) + (f.aMano() ? " (a mano)" : "");
            if (c.puntos() == null) {
                if (!f.aMano()) continue;
                puntosDao.quitarAMano(c.clave());
                double vuelta = f.puntosErp() == null ? f.puntos() : f.puntosErp();
                anotar(det, c.clave(), antes, Formato.num(vuelta) + " (ERP)");
            } else if (medible) {
                if (f.aMano() && Math.abs(f.puntos() - c.puntos()) < 0.0005) continue;
                puntosDao.fijarAMano(c.clave(), c.puntos());
                anotar(det, c.clave(), antes, Formato.num(c.puntos()) + " (a mano)");
            } else {
                if (Math.abs(f.puntos() - c.puntos()) < 0.0005) continue;
                puntosDao.actualizar(c.clave(), c.puntos());
                anotar(det, c.clave(), antes, Formato.num(c.puntos()));
            }
        }
        if (det.length() == 0) return;
        logDao.insertar(idUsu, "PUNTOS_FILA", det.toString());
        rehacerMes(YearMonth.from(hoy()));
    }

    private static void anotar(StringBuilder det, String clave, String antes, String despues) {
        if (det.length() > 0) det.append(", ");
        det.append(clave).append(": ").append(antes).append(" -> ").append(despues);
    }

    static final Map<TipoAsignacion, String> NOMBRE_TIPO = Map.of(TipoAsignacion.NORMAL, "Reparación normal",
            TipoAsignacion.CHASIS, "Reparación con chasis", TipoAsignacion.GLASS, "Glass", TipoAsignacion.PULIDO, "Pulido");

    public List<VistasRendimiento.FilaEstimacionVista> estimacionVista() {
        return dao.estimacion().stream().map(f -> new VistasRendimiento.FilaEstimacionVista(f.tipo().name(),
                NOMBRE_TIPO.get(f.tipo()), f.puntos(), f.puntosErp(), f.aMano(), f.casos())).toList();
    }

    public void cambiarEstimacion(List<VistasRendimiento.CambioValor> cambios, int idUsu) {
        Map<TipoAsignacion, RendimientoDAO.FilaEstimacion> filas = new EnumMap<>(TipoAsignacion.class);
        for (RendimientoDAO.FilaEstimacion f : dao.estimacion()) filas.put(f.tipo(), f);
        for (VistasRendimiento.CambioValor c : cambios) {
            try {
                if (!filas.containsKey(TipoAsignacion.valueOf(c.clave()))) throw new IllegalArgumentException();
            } catch (RuntimeException e) {
                throw regla("Clave desconocida: " + c.clave());
            }
            validarRango(c.clave(), c.puntos());
        }
        StringBuilder det = new StringBuilder();
        for (VistasRendimiento.CambioValor c : cambios) {
            TipoAsignacion t = TipoAsignacion.valueOf(c.clave());
            RendimientoDAO.FilaEstimacion f = filas.get(t);
            String antes = Formato.num(f.puntos()) + (f.aMano() ? " (a mano)" : "");
            if (c.puntos() == null) {
                if (!f.aMano()) continue;
                dao.quitarEstimacionAMano(t);
                anotar(det, c.clave(), antes, Formato.num(f.puntosErp() == null ? f.puntos() : f.puntosErp()) + " (ERP)");
            } else {
                if (f.aMano() && Math.abs(f.puntos() - c.puntos()) < 0.0005) continue;
                dao.fijarEstimacion(t, c.puntos());
                anotar(det, c.clave(), antes, Formato.num(c.puntos()) + " (a mano)");
            }
        }
        if (det.length() == 0) return;
        logDao.insertar(idUsu, "ESTIMACION_CARGA", det.toString());
        invalidar();
    }

    public VistasRendimiento.Objetivos objetivos() {
        Niveles.Parametros p = dao.parametros();
        return new VistasRendimiento.Objetivos(p.pesoMedia(), p.pesoMejor(), p.minMejor(), p.minObjetivo());
    }

    private static Niveles.Parametros validar(VistasRendimiento.Objetivos o) {
        if (o.pesoMedia() < 0 || o.pesoMedia() > 100 || o.pesoMejor() < 0 || o.pesoMejor() > 100)
            throw regla("Los pesos van de 0 a 100.");
        if (o.minMejor() < 1 || o.minMejor() > 250 || o.minObjetivo() < 1 || o.minObjetivo() > 250)
            throw regla("Las jornadas mínimas van de 1 a 250.");
        return new Niveles.Parametros(Math.round(o.pesoMedia()), Math.round(o.pesoMejor()), Math.round(o.minMejor()),
                Math.round(o.minObjetivo()));
    }

    public void cambiarObjetivos(VistasRendimiento.Objetivos o, int idUsu) {
        Niveles.Parametros nuevo = validar(o), antes = dao.parametros();
        StringBuilder det = new StringBuilder();
        String[] nombres = {"peso media", "peso mejor", "jornadas para ser el mejor", "jornadas para tener objetivo"};
        double[] a = {antes.pesoMedia(), antes.pesoMejor(), antes.minMejor(), antes.minObjetivo()};
        double[] d = {nuevo.pesoMedia(), nuevo.pesoMejor(), nuevo.minMejor(), nuevo.minObjetivo()};
        for (int i = 0; i < 4; i++)
            if (a[i] != d[i]) anotar(det, nombres[i], String.valueOf((int) a[i]), String.valueOf((int) d[i]));
        if (det.length() == 0) return;
        dao.guardarParametros(nuevo);
        logDao.insertar(idUsu, "OBJETIVOS_RENDIMIENTO", det.toString());
    }

    public List<VistasRendimiento.PreviaObjetivo> previaObjetivos(VistasRendimiento.Objetivos o) {
        Niveles.Parametros p = validar(o);
        Map<Integer, RendimientoDAO.NivelGuardado> niv = dao.niveles(YearMonth.from(hoy()));
        Map<Integer, Niveles.Ritmo> ritmos = new HashMap<>();
        Map<Integer, Papel> papeles = new LinkedHashMap<>();
        niv.forEach((id, n) -> {
            ritmos.put(id, new Niveles.Ritmo(n.puntos(), n.jornadas(), 0, 0));
            papeles.put(id, Papel.valueOf(n.papel()));
        });
        Map<Integer, Niveles.Nivel> nuevos = new HashMap<>();
        for (Niveles.Nivel n : Niveles.calcular(ritmos, papeles, p)) nuevos.put(n.idTec(), n);
        List<VistasRendimiento.PreviaObjetivo> out = new ArrayList<>();
        for (Tecnico t : tecnicoDao.getAllActivos()) {
            RendimientoDAO.NivelGuardado n = niv.get(t.getIdTec());
            if (n == null) continue;
            Niveles.Nivel x = nuevos.get(t.getIdTec());
            out.add(new VistasRendimiento.PreviaObjetivo(t.getIdTec(), t.getNombre(), n.papel(), x.nivel(), x.usaMediana(),
                    n.objetivo(), x.objetivo()));
        }
        return out;
    }

    private static final Map<String, Tarea> TAREA_DE_CLAVE = Map.ofEntries(
            Map.entry("bateria", Tarea.BATERIA), Map.entry("chasis", Tarea.CHASIS), Map.entry("pantalla", Tarea.PANTALLA),
            Map.entry("camara", Tarea.CAMARA), Map.entry("tapa", Tarea.TAPA), Map.entry("puerto_carga", Tarea.PUERTO_CARGA),
            Map.entry("face_id", Tarea.FACE_ID), Map.entry("digitalizador", Tarea.DIGITALIZADOR), Map.entry("otro", Tarea.OTRO),
            Map.entry("pulido", Tarea.PULIDO), Map.entry("glass", Tarea.GLASS), Map.entry("marco", Tarea.MARCO),
            Map.entry("laser", Tarea.LASER), Map.entry("abrir", Tarea.ABRIR), Map.entry("cerrar", Tarea.CERRAR));

    /** La calculadora de la pestaña «Puntos por fila»: las claves como un teléfono de un técnico, con la tabla vigente. */
    public VistasRendimiento.Calculo calcular(List<String> claves) {
        Valores v = valores();
        LocalDateTime cuando = hoy().atTime(10, 0);
        List<Evento> ev = new ArrayList<>();
        for (String clave : claves) {
            Tarea t = TAREA_DE_CLAVE.get(clave);
            if (t == null) throw regla("Clave desconocida: " + clave);
            char clase = (t == Tarea.GLASS || t == Tarea.MARCO || t == Tarea.LASER) ? 'G' : t == Tarea.PULIDO ? 'P' : 'R';
            ev.add(new Evento(0, "000000000000000", cuando, t, t == Tarea.OTRO ? "otro" : null, clave, clase, null, null, null,
                    false, 0));
        }
        List<Evento> conPuntos = Puntos.calcular(Reparaciones.asignar(ev, v.unionDias()), v);
        List<VistasRendimiento.LineaCalculo> lineas = new ArrayList<>();
        double total = 0;
        for (int i = 0; i < claves.size(); i++) {
            String clave = claves.get(i);
            Tarea t = TAREA_DE_CLAVE.get(clave);
            double base = (t == Tarea.ABRIR || t == Tarea.CERRAR) ? v.de(clave) : t.valorBase(v);
            double pts = conPuntos.get(i).puntos();
            total += pts;
            lineas.add(new VistasRendimiento.LineaCalculo(clave, TextosPuntos.TAREAS.get(clave).nombre(), base, pts));
        }
        return new VistasRendimiento.Calculo(lineas, total);
    }
```

- [ ] **Step 5: Escribir el controlador**

`ren/RendimientoController.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.security.UsuarioPrincipal;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

/** Estadísticas › Rendimiento (spec 2026-12-17-carga-por-puntos §11.4): solo RENDIMIENTO (el ADMIN lo tiene). */
@RestController
@RequestMapping("/api/rendimiento")
@PreAuthorize("hasRole('RENDIMIENTO')")
public class RendimientoController {

    private final RendimientoService servicio;

    public RendimientoController(RendimientoService servicio) {
        this.servicio = servicio;
    }

    @GetMapping("/tecnicos")
    public VistaTecnicos tecnicos() {
        return servicio.vistaTecnicos();
    }

    @GetMapping("/puntos-fila")
    public VistasRendimiento.TablaPuntos puntosFila() {
        return servicio.tablaPuntos();
    }

    @PutMapping("/puntos-fila")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({@ApiResponse(responseCode = "204", content = @Content), @ApiResponse(responseCode = "422", content = @Content)})
    public void cambiarPuntos(@RequestBody List<VistasRendimiento.CambioValor> cambios,
                              @AuthenticationPrincipal UsuarioPrincipal principal) {
        servicio.cambiarPuntos(cambios, principal.getIdUsu());
    }

    @GetMapping("/estimacion")
    public List<VistasRendimiento.FilaEstimacionVista> estimacion() {
        return servicio.estimacionVista();
    }

    @PutMapping("/estimacion")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({@ApiResponse(responseCode = "204", content = @Content), @ApiResponse(responseCode = "422", content = @Content)})
    public void cambiarEstimacion(@RequestBody List<VistasRendimiento.CambioValor> cambios,
                                  @AuthenticationPrincipal UsuarioPrincipal principal) {
        servicio.cambiarEstimacion(cambios, principal.getIdUsu());
    }

    @GetMapping("/objetivos")
    public VistasRendimiento.Objetivos objetivos() {
        return servicio.objetivos();
    }

    @PutMapping("/objetivos")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({@ApiResponse(responseCode = "204", content = @Content), @ApiResponse(responseCode = "422", content = @Content)})
    public void cambiarObjetivos(@RequestBody VistasRendimiento.Objetivos o,
                                 @AuthenticationPrincipal UsuarioPrincipal principal) {
        servicio.cambiarObjetivos(o, principal.getIdUsu());
    }

    @PostMapping("/objetivos/previa")
    public List<VistasRendimiento.PreviaObjetivo> previa(@RequestBody VistasRendimiento.Objetivos o) {
        return servicio.previaObjetivos(o);
    }

    @PostMapping("/calculadora")
    public VistasRendimiento.Calculo calculadora(@RequestBody List<String> claves) {
        return servicio.calcular(claves);
    }
}
```

- [ ] **Step 6: Comprobar que pasa**

Run: `mvn -q test -Dtest='RendimientoCambiosTest,RendimientoControllerTest,RendimientoServiceTest,OpenApiContractTest' 2>&1 | tail -15`
Expected: verde.

Si `calculadoraConLasReglasV7` falla en el orden de las líneas, revisar que `Puntos.calcular` conserva el orden de entrada. Lo hace: lo prueba `PuntosTest.conservaElOrden`.

- [ ] **Step 7: Commit**

```bash
git add src
git commit -m "feat(rendimiento): API de Estadisticas › Rendimiento (tablas con valor del ERP o a mano, objetivos, vista previa y calculadora)"
```

---

### Task 14: Papel en Usuarios y fuera el endpoint de puntos antiguo

**Files:**
- Modify: `administracion/UsuarioVista.java`, `administracion/UsuariosDAO.java`, `administracion/UsuariosController.java` y las pruebas que hacen `new UsuarioVista(` o `new UsuariosController(`
- Modify: `controller/ReparacionController.java`, `dao/ReparacionDAO.java`, `docs/api_contract.md`, `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java`
- Delete: `util/PuntosCalculo.java`, `model/PuntoEstadisticaPuntos.java`, `src/test/.../util/PuntosCalculoTest.java`, `src/test/.../dao/ReparacionDAOEstadisticasPuntosTest.java`
- Test: `src/test/java/com/reparaciones/servidor/administracion/PapelEstadisticaTest.java`

**Interfaces:**
- Consumes: `RendimientoService.rehacerMes`, `RendimientoService.hoy` (Tarea 11); `Papel` (Tarea 2).
- Produces:
  - `UsuarioVista.papelEstadistica : String | null`, después de `esEstadistica`. `esEstadistica` se queda: lo retira la 1.13.0;
  - `PUT /api/usuarios/{idUsu}/papel-estadistica` con cuerpo `{ "papel": "POSVENTA" }`: 204, 404 o 422 (sin rol Técnico o papel no válido). Log `PAPEL_ESTADISTICA`. Rehace los niveles del mes en curso;
  - `UsuariosDAO.papel(int idTec) : String` y `UsuariosDAO.cambiarPapel(int idTec, Papel)`;
  - fuera `GET /api/reparaciones/estadisticas/puntos`.

Mismo endpoint, mismo campo y mismo texto del Log que la Tarea 12 del plan de la 1.13.0. Aquí, en lugar de avisar a su «foto», se rehace el mes: el papel decide quién entra en la media y el mejor.

- [ ] **Step 1: Escribir las pruebas**

`src/test/java/com/reparaciones/servidor/administracion/PapelEstadisticaTest.java`. Construir el controlador como `UsuariosControllerTest` (mismos mocks), más un `mock(RendimientoService.class)` como último argumento:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.dao.HorarioDAO;
import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.ReparacionDAO;
import com.reparaciones.servidor.dao.UsuarioDAO;
import com.reparaciones.servidor.estadisticas.Papel;
import com.reparaciones.servidor.idempotencia.RegistroIdempotencia;
import com.reparaciones.servidor.rendimiento.RendimientoService;
import com.reparaciones.servidor.security.EstadoUsuarioService;
import com.reparaciones.servidor.security.Rol;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.web.server.ResponseStatusException;

import java.time.LocalDate;
import java.time.YearMonth;
import java.util.Optional;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** Grupo (papel en estadísticas) desde Gestión › Usuarios (spec 2026-12-17-carga-por-puntos §9.3). */
class PapelEstadisticaTest {

    final UsuariosDAO dao = mock(UsuariosDAO.class);
    final LogDAO logDao = mock(LogDAO.class);
    final RendimientoService rendimiento = mock(RendimientoService.class);
    final UsuariosController ctl = new UsuariosController(dao, mock(UsuarioDAO.class), mock(ReparacionDAO.class), logDao,
            mock(RegistroIdempotencia.class), mock(EstadoUsuarioService.class), mock(PasswordEncoder.class),
            mock(HorarioDAO.class), rendimiento);
    final UsuarioPrincipal admin = new UsuarioPrincipal(1, "admin", "", Set.of(Rol.ADMIN), null, 0);

    @Test void cambiaElPapelLoApuntaYRehaceElMes() {
        when(dao.estado(11)).thenReturn(Optional.of(new UsuariosDAO.Estado(11, "Persona A", Set.of(Rol.TECNICO), true, 21)));
        when(dao.papel(21)).thenReturn("REPARACION");
        when(rendimiento.hoy()).thenReturn(LocalDate.of(2026, 12, 16));
        ctl.cambiarPapel(11, new UsuariosController.PapelRequest("POSVENTA"), admin);
        verify(dao).cambiarPapel(21, Papel.POSVENTA);
        verify(rendimiento).rehacerMes(YearMonth.of(2026, 12));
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
        verifyNoInteractions(logDao, rendimiento);
    }

    @Test void siRehacerFallaElPapelQuedaGuardado() {
        when(dao.estado(11)).thenReturn(Optional.of(new UsuariosDAO.Estado(11, "Persona A", Set.of(Rol.TECNICO), true, 21)));
        when(dao.papel(21)).thenReturn("REPARACION");
        when(rendimiento.hoy()).thenReturn(LocalDate.of(2026, 12, 16));
        when(rendimiento.rehacerMes(any())).thenThrow(new RuntimeException("sin base"));
        assertDoesNotThrow(() -> ctl.cambiarPapel(11, new UsuariosController.PapelRequest("APOYO"), admin));
        verify(dao).cambiarPapel(21, Papel.APOYO);
    }
}
```

> Si `ValidacionUsuarios.regla(…)` devuelve otra excepción que el manejador de errores convierte en 422, ajustar los `assertThrows` a esa excepción. `UsuariosControllerTest` ya prueba los 422 y sirve de referencia.

En `OpenApiContractTest`, en la prueba que recorre `paths` (o en una nueva con el mismo montaje), añadir:

```java
        assertTrue(paths.path("/api/usuarios/{idUsu}/papel-estadistica").has("put"), "falta PUT …/papel-estadistica");
        assertTrue(paths.path("/api/rendimiento/tecnicos").has("get"), "falta GET /api/rendimiento/tecnicos");
        assertTrue(paths.path("/api/rendimiento/puntos-fila").has("put"), "falta PUT /api/rendimiento/puntos-fila");
        assertFalse(paths.has("/api/reparaciones/estadisticas/puntos"), "sigue el endpoint de puntos antiguo");
        JsonNode schemas = JSON.readTree(res.getContentAsString()).path("components").path("schemas");
        assertTrue(schemas.path("UsuarioVista").path("properties").has("papelEstadistica"));
        assertTrue(schemas.path("CargaTecnicosRespuestaFilaCarga").path("properties").has("puntosCien"));
```

(con los nombres de variables que ya use esa prueba: `paths`, `JSON`, `res`).

- [ ] **Step 2: Comprobar que falla**

Run: `mvn -q test -Dtest='PapelEstadisticaTest,OpenApiContractTest' 2>&1 | tail -15`
Expected: COMPILATION ERROR (constructor, `PapelRequest`, `papel`, `cambiarPapel`).

- [ ] **Step 3: Papel en Usuarios**

`UsuarioVista.java`:

```java
/** Una persona en Gestión › Usuarios (1.4.0): sus roles marcados (ADMIN sin la LOGISTICA que incluye) y, si tiene ficha
 *  de técnico, sus marcas de glass y estadísticas y su papel (grupo) en el rendimiento (spec 2026-12-17-carga-por-puntos
 *  §9.3). Desde la 1.11.0, si hoy tiene un horario propio, desde cuándo y sus días (dos campos sueltos y no un objeto: un
 *  $ref no puede ser nulo en el contrato OpenAPI 3.0). */
public record UsuarioVista(int idUsu, String nombre, String nombreUsuario, List<String> roles, boolean activo,
                           @Schema(nullable = true) Integer idTec,
                           @Schema(nullable = true) Boolean esGlass,
                           @Schema(nullable = true) Boolean esEstadistica,
                           @Schema(nullable = true, allowableValues = {"REPARACION", "CRISTAL", "POSVENTA", "APOYO", "NO_CUENTA"})
                           String papelEstadistica,
                           @Schema(nullable = true) java.time.LocalDate horarioDesde,
                           @Schema(nullable = true) List<DiaHorario> horarioDias) {

    public UsuarioVista conHorario(java.time.LocalDate desde, List<DiaHorario> dias) {
        return new UsuarioVista(idUsu, nombre, nombreUsuario, roles, activo, idTec, esGlass, esEstadistica, papelEstadistica,
                desde, dias);
    }
}
```

`UsuariosDAO`:
- en `SELECT_VISTA`, añadir `t.PAPEL_ESTADISTICA` junto a `t.ES_ESTADISTICA`;
- en `listar()`, después del argumento de `ES_ESTADISTICA`: `idTec == null ? null : rs.getString("PAPEL_ESTADISTICA"),`;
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
- añadir `RendimientoService rendimiento` como último parámetro del constructor (campo nuevo);
- añadir `public record PapelRequest(String papel) {}` junto a los otros records;
- añadir:

```java
    static final String MSG_PAPEL_SIN_TECNICO = "Solo las personas con el rol Técnico tienen grupo.";
    static final String MSG_PAPEL_NO_VALIDO = "Grupo no válido.";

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
        if (e.idTec() == null || !e.marcados().contains(Rol.TECNICO)) throw ValidacionUsuarios.regla(MSG_PAPEL_SIN_TECNICO);
        Papel nuevo;
        try {
            nuevo = Papel.valueOf(req.papel());
        } catch (RuntimeException x) {
            throw ValidacionUsuarios.regla(MSG_PAPEL_NO_VALIDO);
        }
        String antes = dao.papel(e.idTec());
        if (nuevo.name().equals(antes)) return;
        dao.cambiarPapel(e.idTec(), nuevo);
        logDao.insertar(principal.getIdUsu(), "PAPEL_ESTADISTICA", "ID_USU: " + idUsu + ", NOMBRE: " + e.nombre()
                + ", ANTES: " + antes + ", DESPUES: " + nuevo.name());
        try {
            rendimiento.rehacerMes(java.time.YearMonth.from(rendimiento.hoy()));
        } catch (RuntimeException x) {
            // el papel ya está guardado; el mes se rehará el día 1 o al siguiente cambio
            org.slf4j.LoggerFactory.getLogger(UsuariosController.class).warn("No se pudo rehacer el mes tras cambiar el papel", x);
        }
    }
```

(con `import com.reparaciones.servidor.estadisticas.Papel;` y `import com.reparaciones.servidor.rendimiento.RendimientoService;`).

Arreglar los `new UsuarioVista(` y `new UsuariosController(` de las pruebas: `grep -rn "new UsuarioVista(\|new UsuariosController(" src/test`.

- [ ] **Step 4: Fuera el endpoint de puntos antiguo**

1. `ReparacionController`:
   - borrar `getEstadisticasPuntos`;
   - si `dificultadDao` ya no se usa en la clase, borrar el campo y su parámetro del constructor, y arreglar los `new ReparacionController(` de las pruebas.
2. `ReparacionDAO`:
   - borrar `getEstadisticasPuntos` y los `import` de `PuntosCalculo` y `PuntoEstadisticaPuntos`;
   - si `inicioPeriodo` y `formatearPeriodo` ya no los usa nadie (`grep -rn "inicioPeriodo\|formatearPeriodo" src/main`), borrarlos también.
3. Borrar `util/PuntosCalculo.java`, `model/PuntoEstadisticaPuntos.java`, `PuntosCalculoTest.java` y `ReparacionDAOEstadisticasPuntosTest.java`.
4. `Jornada` **no se toca** (lo limpia la 1.13.0).
5. `docs/api_contract.md`:
   - quitar `GET /api/reparaciones/estadisticas/puntos`;
   - añadir las rutas de `/api/rendimiento` (tabla de la Tarea 13, solo RENDIMIENTO) y `PUT /api/usuarios/{idUsu}/papel-estadistica` (solo ADMIN);
   - en `GET /api/reparaciones/carga-tecnicos`: «LOGISTICA o RENDIMIENTO; los % en puntos; los campos `puntos*`, `objetivoDia` y `usaMediana` solo con RENDIMIENTO»;
   - en `GET /api/usuarios`: el campo `papelEstadistica`.

- [ ] **Step 5: Suite completa**

Run: `mvn -q test 2>&1 | tail -15`
Expected: verde. Comparar el número de pruebas con el de la Tarea 0: suben las nuevas y bajan las borradas.

- [ ] **Step 6: Commit**

```bash
git add -A src docs
git commit -m "feat(rendimiento): grupo del tecnico en Usuarios (rehace el mes) y fuera el endpoint de puntos antiguo"
```

---

## Web

Todas las tareas de la web se hacen en `C:\Users\dev\Documents\wt\web-carga-puntos` (rama `dev_carga_puntos`); las rutas son
relativas a esa carpeta. Pruebas: `VITEST_MAX_WORKERS=3 npx vitest run <ruta>`; al final de cada tarea, también
`npm run lint && npm run typecheck`.

### Task 15: Contrato, rol RENDIMIENTO y panel en puntos

**Files:**
- Modify: `api/openapi.json`, `src/shared/api/schema.d.ts` (generado), `src/shared/api/client.ts`
- Modify: `src/shared/session/roles.ts`, `src/shared/session/roles.test.ts`, `src/test/render.tsx`
- Modify: `src/modules/taller/asignaciones/carga.ts`, `carga.test.ts`
- Modify: `src/modules/taller/asignaciones/panel/FilaTecnico.tsx`, `FilaTecnico.test.tsx`, `PanelCarga.tsx`, `PanelCarga.test.tsx`

**Interfaces:**
- Consumes: el contrato de las Tareas 12-14 (`FilaCarga.puntosHecho/puntosPendiente/puntosCien/objetivoDia/usaMediana`, `/api/rendimiento/**`, `UsuarioVista.papelEstadistica`, `PUT /api/usuarios/{idUsu}/papel-estadistica`).
- Produces:
  - `Rol` incluye `'RENDIMIENTO'`;
  - `SESION_RENDIMIENTO` en `src/test/render.tsx`;
  - en `client.ts`, tipos `VistaTecnicos`, `GrupoRendimiento`, `FilaTecnicoRendimiento`, `EquipoRendimiento`, `TallerRendimiento`, `TablaPuntos`, `FilaPuntosVista`, `ReglaPuntos`, `CambioRegistro`, `CambioValor`, `FilaEstimacionVista`, `ObjetivosRendimiento`, `PreviaObjetivo`, `Calculo`, `LineaCalculo`;
  - en `carga.ts`, `formatearPuntos(n: number): string` («10,8»), `textoPuntos(f: FilaCarga): string | null` («10,8 / 17,5») y `lineasPuntos(f: FilaCarga): string[]` (para la burbuja);
  - `FilaTecnico` con `onElegir?: () => void`: sin él, la fila no se pulsa.

- [ ] **Step 1: Contrato**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=OpenApiContractTest 2>&1 | tail -5
cp target/openapi.json /c/Users/dev/Documents/wt/web-carga-puntos/api/openapi.json
cd /c/Users/dev/Documents/wt/web-carga-puntos && npm run api:types:offline
grep -n "VistaTecnicosFilaTecnico\|puntosCien\|papelEstadistica" src/shared/api/schema.d.ts | head
```

Expected: las tres cosas aparecen. Si un nombre de esquema no es el que se espera abajo, usar el que haya en `schema.d.ts`: springdoc junta la clase de fuera y la de dentro, como en `CargaTecnicosRespuestaFilaCarga`.

En `src/shared/api/client.ts`, junto a `FilaCarga`:

```ts
// Carga por puntos y Estadísticas › Rendimiento (spec 2026-12-17-carga-por-puntos §11.4)
export type VistaTecnicos = components['schemas']['VistaTecnicos']
export type TallerRendimiento = components['schemas']['VistaTecnicosTaller']
export type GrupoRendimiento = components['schemas']['VistaTecnicosGrupo']
export type EquipoRendimiento = components['schemas']['VistaTecnicosEquipo']
export type FilaTecnicoRendimiento = components['schemas']['VistaTecnicosFilaTecnico']
export type TablaPuntos = components['schemas']['VistasRendimientoTablaPuntos']
export type FilaPuntosVista = components['schemas']['VistasRendimientoFilaPuntosVista']
export type ReglaPuntos = components['schemas']['VistasRendimientoRegla']
export type CambioRegistro = components['schemas']['VistasRendimientoCambioVista']
export type CambioValor = components['schemas']['VistasRendimientoCambioValor']
export type FilaEstimacionVista = components['schemas']['VistasRendimientoFilaEstimacionVista']
export type ObjetivosRendimiento = components['schemas']['VistasRendimientoObjetivos']
export type PreviaObjetivo = components['schemas']['VistasRendimientoPreviaObjetivo']
export type Calculo = components['schemas']['VistasRendimientoCalculo']
export type LineaCalculo = components['schemas']['VistasRendimientoLineaCalculo']
```

Run: `npm run typecheck`
Expected: verde. Si alguna prueba o fábrica construye `FilaCarga` o `UsuarioVista` a mano, los campos nuevos son opcionales o nulos; añadirlos solo si el tipo lo exige.

- [ ] **Step 2: Pruebas de roles, textos y fila (deben fallar)**

`src/shared/session/roles.test.ts`, añadir:

```ts
  it('el admin de la 1.3.1 tiene también RENDIMIENTO (como manda el servidor)', () => {
    expect(rolesDesdeAntiguo('ADMIN')).toEqual(['LOGISTICA', 'ADMIN', 'RENDIMIENTO'])
    expect(tiene({ roles: ['RENDIMIENTO'] }, 'RENDIMIENTO')).toBe(true)
    expect(tiene({ roles: ['RENDIMIENTO'] }, 'LOGISTICA')).toBe(false)
  })
```

`src/modules/taller/asignaciones/carga.test.ts`, añadir:

```ts
describe('puntos (solo con RENDIMIENTO)', () => {
  it('formatea con una cifra decimal y coma', () => {
    expect(formatearPuntos(10.84)).toBe('10,8')
    expect(formatearPuntos(17)).toBe('17,0')
  })
  it('sin puntos no hay texto ni líneas', () => {
    expect(textoPuntos(filaCarga())).toBeNull()
    expect(lineasPuntos(filaCarga())).toEqual([])
  })
  it('hechos / su 100 % de hoy, y la burbuja con la estimación, de dónde sale y el objetivo', () => {
    const f = filaCarga({ puntosHecho: 10.84, puntosPendiente: 3.1, puntosCien: 17.5, objetivoDia: 19.12, usaMediana: false })
    expect(textoPuntos(f)).toBe('10,8 / 17,5')
    expect(lineasPuntos(f)).toEqual(['Puntos: 10,8 hechos + 3,1 estimados', '100 % de hoy: 17,5 (su media)', 'Objetivo de hoy: 19,1'])
    expect(lineasPuntos({ ...f, usaMediana: true, objetivoDia: null })).toEqual([
      'Puntos: 10,8 hechos + 3,1 estimados', '100 % de hoy: 17,5 (mediana del taller)',
    ])
  })
})
```

(importando `formatearPuntos`, `textoPuntos`, `lineasPuntos` de `./carga` y `filaCarga` de la fábrica que ya usa ese fichero).

`src/modules/taller/asignaciones/panel/FilaTecnico.test.tsx`, añadir:

```tsx
  it('con puntos: «hechos / 100 %» en gris bajo el ✓, solo en escritorio', () => {
    render(<FilaTecnico fila={filaCarga({ pctHecho: 50, puntosHecho: 9, puntosPendiente: 3, puntosCien: 18, usaMediana: false })} alcance="total" onElegir={() => {}} />)
    const t = screen.getByText('9,0 / 18,0')
    expect(t).toHaveClass('max-md:hidden')
    expect(screen.getByRole('button').title).toContain('Puntos: 9,0 hechos + 3,0 estimados')
  })
  it('sin puntos no sale la cifra y la columna sigue en 58 px', () => {
    const { container } = render(<FilaTecnico fila={filaCarga({ pctHecho: 50 })} alcance="total" onElegir={() => {}} />)
    expect(screen.queryByText(/ \/ /)).toBeNull()
    expect(container.querySelector('.w-\\[58px\\]')).not.toBeNull()
  })
  it('sin onElegir la fila no se pulsa (RENDIMIENTO sin LOGISTICA)', () => {
    render(<FilaTecnico fila={filaCarga()} alcance="total" />)
    expect(screen.queryByRole('button')).toBeNull()
    expect(screen.getByText('Técnico A').closest('[title]')?.getAttribute('title')).not.toContain('Click')
  })
```

`src/test/render.tsx`, junto a las otras sesiones:

```ts
export const SESION_RENDIMIENTO: Sesion = { idUsu: 9, nombreUsuario: 'rendimiento_r', rol: 'TECNICO', roles: ['RENDIMIENTO'], idTec: null, token: 'jwt-rend', passwordTemporal: false }
```

`rol` es el campo de la 1.3.1, obligatorio en `Sesion`; con `roles` presente no se mira.

`PanelCarga.test.tsx`: copiar la prueba que comprueba que el supertécnico ve el panel y hacer una igual con `SESION_RENDIMIENTO`. Debe ver la lista «Carga por técnico» y, al pulsar una fila, no navegar: la fila no es un botón.

- [ ] **Step 3: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/shared/session/roles.test.ts src/modules/taller/asignaciones`
Expected: FAIL (`formatearPuntos` no existe, `RENDIMIENTO` no es un `Rol`, el panel no sale con RENDIMIENTO).

- [ ] **Step 4: Implementar**

`roles.ts`:
- `export type Rol = 'TECNICO' | 'LOGISTICA' | 'ADMIN' | 'RENDIMIENTO'`;
- en `rolesDesdeAntiguo`: `case 'ADMIN': return ['LOGISTICA', 'ADMIN', 'RENDIMIENTO']`;
- en el comentario de arriba: «RENDIMIENTO ve los puntos y Estadísticas › Rendimiento; con ADMIN van LOGISTICA y RENDIMIENTO».

`carga.ts`, al final:

```ts
/** Puntos con una cifra decimal y coma (carga por puntos, spec 2026-12-17 §12.1). */
export function formatearPuntos(n: number): string {
  return n.toLocaleString('es-ES', { minimumFractionDigits: 1, maximumFractionDigits: 1, useGrouping: false })
}

/** «hechos / su 100 % de hoy», solo si el servidor mandó los puntos (rol RENDIMIENTO). */
export function textoPuntos(f: FilaCarga): string | null {
  if (f.puntosHecho == null || f.puntosCien == null) return null
  return `${formatearPuntos(f.puntosHecho)} / ${formatearPuntos(f.puntosCien)}`
}

/** Líneas de la burbuja con los puntos: hecho y estimado, el 100 % y de dónde sale, y el objetivo del día si lo tiene. */
export function lineasPuntos(f: FilaCarga): string[] {
  if (f.puntosHecho == null || f.puntosCien == null) return []
  const lineas = [
    `Puntos: ${formatearPuntos(f.puntosHecho)} hechos + ${formatearPuntos(f.puntosPendiente ?? 0)} estimados`,
    `100 % de hoy: ${formatearPuntos(f.puntosCien)} (${f.usaMediana ? 'mediana del taller' : 'su media'})`,
  ]
  if (f.objetivoDia != null) lineas.push(`Objetivo de hoy: ${formatearPuntos(f.objetivoDia)}`)
  return lineas
}
```

`FilaTecnico.tsx`:
- La prop pasa a `onElegir?: () => void`. El contenido actual (nombre, barras, cifras) sale a un fragmento `contenido`.
- Con `onElegir`, se pinta el `<button>` de siempre.
- Sin `onElegir`, se pinta `<div className="flex w-full items-center gap-2 rounded px-1 py-1 text-left">`: mismo título sin `PISTA_CLICK`, sin `cursor-pointer` ni `hover`.
- Título: `[textoDesglose(fila, alcance), lineaJornada(fila), ...lineasPuntos(fila), onElegir ? PISTA_CLICK : null].filter(Boolean).join('\n')`.
- Columna de cifras: `className={cn('flex shrink-0 flex-col items-end', puntos ? 'w-[96px] max-md:w-[58px]' : 'w-[58px]')}` con `const puntos = textoPuntos(fila)`.
- Debajo del `✓ %` (solo si `!fila.sinJornada && puntos`): `<span className="text-[10px] text-texto-sub max-md:hidden">{puntos}</span>`.
- Comentario del componente: «Con RENDIMIENTO, «hechos / 100 %» en gris (spec 2026-12-17 §12.1); en el móvil no sale (§12.4).»

`PanelCarga.tsx`:
- `if (!tiene(sesion, 'LOGISTICA') && !tiene(sesion, 'RENDIMIENTO')) return null`, y su comentario: «solo para quien asigna (LOGISTICA) o mide (RENDIMIENTO)».
- En la lista, `onElegir={puedeElegir ? () => elegir(f.idTec) : undefined}`, con `const puedeElegir = tiene(sesion, 'LOGISTICA')`. Tomar `sesion` con `useSession()` en el componente donde está la lista. Elegir lleva a Asignaciones, que RENDIMIENTO sin LOGISTICA no tiene.

- [ ] **Step 5: Comprobar que pasa**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/shared/session src/modules/taller/asignaciones src/app && npm run lint && npm run typecheck`
Expected: verde.

- [ ] **Step 6: Commit**

```bash
git add -A api src
git commit -m "feat(rendimiento): contrato, rol RENDIMIENTO y puntos en el panel de carga (solo con ese rol)"
```

---

### Task 16: Gestión › Usuarios: casilla Rendimiento y grupo

**Files:**
- Modify: `src/modules/gestion/usuarios/validacion.ts`, `validacion.test.ts`, `CasillasRoles.tsx`, `EtiquetasRoles.tsx`, `CambiarRolesDialog.tsx`, `api.ts`, `api.test.tsx`, `textos.ts`, `UsuariosPage.test.tsx`

**Interfaces:**
- Consumes: `PUT /api/usuarios/{idUsu}/papel-estadistica`, `UsuarioVista.papelEstadistica` (Tarea 14).
- Produces:
  - `ROLES_PANTALLA = ['TECNICO', 'LOGISTICA', 'RENDIMIENTO']`;
  - `motivoIncompatible(rol: RolPantalla, marcados: readonly RolPantalla[]): string | null`;
  - `PAPELES` y `ETIQUETA_PAPEL`;
  - `useCambiarPapel()`.

- [ ] **Step 1: Pruebas (deben fallar)**

`validacion.test.ts`, añadir:

```ts
describe('Rendimiento y Técnico no van juntos (spec 2026-12-17 §9.1)', () => {
  it('con Técnico marcado, Rendimiento no se puede marcar, y al revés', () => {
    expect(motivoIncompatible('RENDIMIENTO', ['TECNICO'])).toBe(MSG_RENDIMIENTO_CON_TECNICO)
    expect(motivoIncompatible('TECNICO', ['RENDIMIENTO'])).toBe(MSG_TECNICO_CON_RENDIMIENTO)
    expect(motivoIncompatible('LOGISTICA', ['TECNICO', 'RENDIMIENTO'])).toBeNull()
    expect(motivoIncompatible('RENDIMIENTO', ['LOGISTICA'])).toBeNull()
  })
  it('la pantalla ordena los tres roles', () => {
    expect(rolesDePantalla(['RENDIMIENTO', 'LOGISTICA', 'ADMIN'])).toEqual(['LOGISTICA', 'RENDIMIENTO'])
  })
})
```

`api.test.tsx`, añadir (mismo `envoltorio()` y `caducadas()` que las demás):

```tsx
  it('useCambiarPapel manda el grupo y recarga la lista', async () => {
    let cuerpo: unknown = null
    server.use(http.put('*/api/usuarios/:idUsu/papel-estadistica', async ({ request, params }) => {
      cuerpo = { id: params.idUsu, ...(await request.json() as object) }
      return new HttpResponse(null, { status: 204 })
    }))
    const { qc, wrapper } = envoltorio()
    const { result } = renderHook(() => useCambiarPapel(), { wrapper })
    result.current.mutate({ idUsu: 11, papel: 'POSVENTA' })
    await waitFor(() => expect(result.current.isSuccess).toBe(true))
    expect(cuerpo).toEqual({ id: '11', papel: 'POSVENTA' })
    expect(caducadas(qc).usuarios).toBe(true)
  })
```

`UsuariosPage.test.tsx`, añadir. Seguir el patrón de las pruebas de «Cambiar roles» que ya hay: misma lista de msw, mismo botón de la fila, mismo `user`.

```tsx
  it('Cambiar roles: Rendimiento desactivada con Técnico marcado, con el motivo', async () => {
    // persona con TECNICO (idTec 21, papelEstadistica 'REPARACION') en la lista de msw
    // abrir «Cambiar roles»; la casilla «Rendimiento» está desactivada y su title es MSG_RENDIMIENTO_CON_TECNICO
    // desmarcar «Técnico» → «Rendimiento» se activa; marcarla → «Técnico» desactivada con MSG_TECNICO_CON_RENDIMIENTO
  })
  it('Cambiar roles: el grupo de un técnico se guarda con su PUT', async () => {
    // misma persona; el desplegable «Grupo» enseña «Reparación»; elegir «Posventa» y Guardar
    // → un PUT a /api/usuarios/11/papel-estadistica con { papel: 'POSVENTA' } y ninguno a /roles; el diálogo se cierra
  })
  it('Cambiar roles: sin Técnico no hay grupo', async () => {
    // persona con LOGISTICA: no hay combobox «Grupo»
  })
```

Escribir el cuerpo de las tres con las mismas utilidades del fichero: `renderConProviders`, `server.use`, `screen.getByRole('checkbox', { name: 'Rendimiento' })`, `screen.getByRole('combobox', { name: 'Grupo' })` y `user.selectOptions`. Las líneas de arriba dicen qué comprobar.

- [ ] **Step 2: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/gestion/usuarios`
Expected: FAIL.

- [ ] **Step 3: Implementar**

`validacion.ts`:

```ts
/** Los roles que se marcan en la pantalla: Técnico, Logística y (carga por puntos) Rendimiento. ADMIN se gestiona fuera de
 *  la aplicación y «Supertécnico» es marcar Técnico y Logística (sin atajo). Rendimiento nunca va con Técnico. */
export const ROLES_PANTALLA = ['TECNICO', 'LOGISTICA', 'RENDIMIENTO'] as const
export type RolPantalla = (typeof ROLES_PANTALLA)[number]
export const ETIQUETA_ROL: Record<RolPantalla, string> = { TECNICO: 'Técnico', LOGISTICA: 'Logística', RENDIMIENTO: 'Rendimiento' }

/** Mismo texto que el 422 del servidor (ReglasRoles.MSG_RENDIMIENTO_CON_TECNICO). */
export const MSG_RENDIMIENTO_CON_TECNICO = 'Rendimiento no se puede dar a un técnico: los técnicos no ven los puntos.'
export const MSG_TECNICO_CON_RENDIMIENTO = 'Quien tiene Rendimiento no puede ser técnico: quita antes Rendimiento.'

/** Por qué no se puede marcar un rol con los que ya hay marcados, o null si se puede. */
export function motivoIncompatible(rol: RolPantalla, marcados: readonly RolPantalla[]): string | null {
  if (rol === 'RENDIMIENTO' && marcados.includes('TECNICO')) return MSG_RENDIMIENTO_CON_TECNICO
  if (rol === 'TECNICO' && marcados.includes('RENDIMIENTO')) return MSG_TECNICO_CON_RENDIMIENTO
  return null
}

/** Grupo con el que se compara a un técnico en Rendimiento (Tecnico.PAPEL_ESTADISTICA; spec 2026-12-17 §9.3). */
export const PAPELES = ['REPARACION', 'CRISTAL', 'POSVENTA', 'APOYO', 'NO_CUENTA'] as const
export type Papel = (typeof PAPELES)[number]
export const ETIQUETA_PAPEL: Record<Papel, string> = {
  REPARACION: 'Reparación', CRISTAL: 'Cristal', POSVENTA: 'Posventa', APOYO: 'Apoyo', NO_CUENTA: 'No cuenta',
}
```

`CasillasRoles.tsx`, en cada casilla:
- `const motivo = motivoIncompatible(rol, valor)`;
- `disabled={deshabilitado || (motivo !== null && !valor.includes(rol))}`;
- `title={motivo ?? undefined}` en el `<label>`;
- con el motivo, `cursor-not-allowed opacity-50` en el `<label>`.

Actualizar el comentario: «Técnico y Rendimiento se excluyen: la otra casilla queda desactivada con el motivo».

`EtiquetasRoles.tsx`, en `COLOR`: `RENDIMIENTO: 'bg-violet-100 text-violet-800'`.

`api.ts`:

```ts
/** Grupo del técnico en Rendimiento (carga por puntos, spec 2026-12-17 §9.3). El servidor rehace el nivel y el objetivo
 *  del mes en curso. */
export function useCambiarPapel(): UseMutationResult<void, Error, { idUsu: number; papel: Papel }> {
  const recargar = useRecargaUsuarios()
  return useMutation({
    mutationFn: async ({ idUsu, papel }: { idUsu: number; papel: Papel }) => {
      await api.PUT('/api/usuarios/{idUsu}/papel-estadistica', { params: { path: { idUsu } }, body: { papel } })
    },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}
```

(importando `Papel` de `./validacion`).

`CambiarRolesDialog.tsx` (`Contenido`):

```tsx
  const papelAntes = (usuario.papelEstadistica ?? 'REPARACION') as Papel
  const [papel, setPapel] = useState<Papel>(papelAntes)
  const cambiarPapel = useCambiarPapel()
  // El grupo es de la ficha de técnico: solo si ya era técnico y lo sigue siendo (al darle Técnico, se elige después).
  const conGrupo = usuario.idTec != null && antes.includes('TECNICO') && roles.includes('TECNICO')
  const papelCambia = conGrupo && papel !== papelAntes
  const rolesCambian = roles.join() !== antes.join()
  const ocupado = cambiar.isPending || cambiarPapel.isPending
  const puedeGuardar = roles.length > 0 && (rolesCambian || papelCambia) && !ocupado

  function guardar() {
    setError(null)
    const alError = (e: Error) => setError(mensajeInline(e, MSG_ERROR_ROLES, [404, 409, 422]))
    const guardarRoles = () => (rolesCambian ? cambiar.mutate({ idUsu: usuario.idUsu, roles }, { onSuccess: onCerrar, onError: alError }) : onCerrar())
    if (papelCambia) cambiarPapel.mutate({ idUsu: usuario.idUsu, papel }, { onSuccess: guardarRoles, onError: alError })
    else guardarRoles()
  }
```

- Sustituye a `sinCambios`/`puedeGuardar`/`guardar` de ahora. Las casillas pasan a `deshabilitado={ocupado}`.
- Debajo de las casillas, si `conGrupo`:

```tsx
      {conGrupo && (
        <label className="flex items-center gap-2 text-[12px] font-semibold text-azul-medio">
          Grupo
          <select
            aria-label="Grupo"
            value={papel}
            disabled={ocupado}
            onChange={(e) => { setPapel(e.target.value as Papel); setError(null) }}
            className="rounded border border-borde px-2 py-1 text-[12px]"
          >
            {PAPELES.map((p) => <option key={p} value={p}>{ETIQUETA_PAPEL[p]}</option>)}
          </select>
          <span className="text-[11px] font-normal text-azul-gris">con quién se le compara en Rendimiento</span>
        </label>
      )}
```

- El texto de ayuda lleva `max-md:hidden` si en el móvil no cabe en la línea.
- Actualizar el comentario del componente: casilla Rendimiento, incompatibilidad y grupo.

- [ ] **Step 4: Comprobar que pasa**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/gestion && npm run lint && npm run typecheck`
Expected: verde. Las pruebas de alta que contaban dos casillas ahora ven tres: ajustarlas.

- [ ] **Step 5: Commit**

```bash
git add src
git commit -m "feat(rendimiento): casilla Rendimiento (nunca con Tecnico) y grupo del tecnico en Usuarios"
```

---

### Task 17: Menú, ruta y pestaña «Técnicos»

**Files:**
- Create: `src/modules/estadisticas/rutas.tsx`, `src/modules/estadisticas/rendimiento/api.ts`, `formato.ts`, `formato.test.ts`, `RendimientoPage.tsx`, `RendimientoPage.test.tsx`, `TabTecnicos.tsx`, `TabTecnicos.test.tsx`
- Modify: `src/app/shell/navegacion.ts`, `navegacion.test.ts`, `src/app/router.tsx`; las pruebas que usan `/estadisticas` como página neutra (`MenuMovil.test.tsx`, `SubNav.test.tsx`)

**Interfaces:**
- Consumes: `GET /api/rendimiento/tecnicos`, `GET /api/rendimiento/objetivos` y los tipos de la Tarea 15; `abrirPanelCarga` de `src/shared/lib/panelCarga.ts`.
- Produces:
  - `RequiereRendimiento` (guarda de ruta);
  - `CLAVE_RENDIMIENTO = ['rendimiento'] as const`;
  - en `api.ts`: `useVistaTecnicos()`, `useObjetivos()`, `useTablaPuntos()`, `useEstimacion()`; las escrituras van en las Tareas 18 y 19;
  - en `formato.ts`: `fmt(n: number | null | undefined, dec?: number): string` («—» si null), `colorCifra(valor, nivel, objetivo)` y `flecha(actual, anterior)`;
  - `RendimientoPage` con las pestañas `tecnicos | puntos | estimacion | objetivos` en `?pestana=`.

- [ ] **Step 1: Pruebas (deben fallar)**

`formato.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { colorCifra, flecha, fmt } from './formato'

describe('formato de Rendimiento', () => {
  it('cifras con coma; sin valor, un guion', () => {
    expect(fmt(15.44)).toBe('15,4')
    expect(fmt(0.625, 3)).toBe('0,625')
    expect(fmt(null)).toBe('—')
  })
  it('verde si llega al objetivo, ámbar si pasa su nivel sin llegar, rojo si no llega a su nivel', () => {
    expect(colorCifra(17, 15.4, 16.6)).toBe('verde')
    expect(colorCifra(16, 15.4, 16.6)).toBe('ambar')
    expect(colorCifra(15, 15.4, 16.6)).toBe('rojo')
    expect(colorCifra(15, 15.4, null)).toBe('neutro')   // posventa: sin objetivo
    expect(colorCifra(null, 15.4, 16.6)).toBe('neutro')
  })
  it('flecha con la diferencia frente al periodo anterior', () => {
    expect(flecha(16.6, 15.4)).toEqual({ simbolo: '▲', texto: '1,2', sube: true })
    expect(flecha(15, 15.4)).toEqual({ simbolo: '▼', texto: '0,4', sube: false })
    expect(flecha(15, null)).toBeNull()
  })
})
```

`TabTecnicos.test.tsx` (con `renderConProviders` y msw; datos inventados):

```tsx
const VISTA: VistaTecnicos = {
  hasta: '2026-12-15',
  taller: { esteMes: 120.5, mesAnterior: 110.2, estaSemana: 118, semanaAnterior: 121 },
  grupos: [{
    papel: 'REPARACION', media: 16.9, mejor: 20.2,
    equipo: { nivel: 16.9, objetivo: 17.8, esteMes: 17.1, mesAnterior: 16.2, estaSemana: 17.5, semanaAnterior: 16.8, horasExtraMes: 1.5 },
    filas: [
      { idTec: 1, nombre: 'Técnico A', nivel: 15.4, jornadas: 80, usaMediana: false, objetivo: 16.6, esteMes: 17.0, mesAnterior: 15.0,
        estaSemana: 16.0, semanaAnterior: null, horasExtraMes: 3, horarioPropio: true, mediaGrupo: 17.6, mejorGrupo: 20.2,
        mesPorCategoria: [{ categoria: 'Pantalla', puntos: 120.5 }, { categoria: 'Batería', puntos: 60 }] },
      { idTec: 2, nombre: 'Técnico B', nivel: 12.3, jornadas: 12, usaMediana: false, objetivo: null, esteMes: null, mesAnterior: null,
        estaSemana: null, semanaAnterior: null, horasExtraMes: 0, horarioPropio: false, mediaGrupo: null, mejorGrupo: null, mesPorCategoria: [] },
    ],
  }],
}

describe('pestaña Técnicos', () => {
  beforeEach(() => server.use(
    http.get('*/api/rendimiento/tecnicos', () => HttpResponse.json(VISTA)),
    http.get('*/api/rendimiento/objetivos', () => HttpResponse.json({ pesoMedia: 10, pesoMejor: 20, minEquipo: 60, minObjetivo: 20 })),
  ))
  it('el taller arriba, una tabla por grupo con su media y su mejor, y la fila «Media del grupo»', async () => {
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    expect(await screen.findByText('Técnico A')).toBeInTheDocument()
    expect(screen.getByText(/Taller/)).toBeInTheDocument()
    expect(screen.getByText('120,5')).toBeInTheDocument()
    expect(screen.getByRole('table', { name: 'Reparación' })).toBeInTheDocument()
    expect(screen.getByText('Media del grupo')).toBeInTheDocument()
    expect(screen.getByText(/media 16,9 · mejor 20,2/)).toBeInTheDocument()
  })
  it('las etiquetas: aún no cuenta en el equipo y jornada reducida', async () => {
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    expect(await screen.findByText('12/60 jornadas: aún no cuenta en el equipo')).toBeInTheDocument()
    expect(screen.getByText('jornada reducida')).toBeInTheDocument()
  })
  it('al pulsar un técnico, cómo sale su objetivo y sus puntos del mes por tipo', async () => {
    const user = userEvent.setup()
    renderConProviders(<TabTecnicos />, { sesion: SESION_RENDIMIENTO })
    await user.click(await screen.findByRole('button', { name: /Técnico A/ }))
    expect(screen.getByText('15,4 + 10 % × (17,6 − 15,4) + 20 % × (20,2 − 15,4) = 16,6')).toBeInTheDocument()
    expect(screen.getByText('Pantalla')).toBeInTheDocument()
  })
})
```

`RendimientoPage.test.tsx`:

```tsx
  it('cuatro pestañas; «Técnicos» por defecto y la elegida en la URL', async () => { /* … tablist con 4 tabs, click en «Objetivos» → ?pestana=objetivos */ })
  it('el botón «Carga técnicos» abre el panel flotante', async () => { /* click → abrirPanelCarga llamado (vi.mock de '@/shared/lib/panelCarga') */ })
```

Escribir los dos cuerpos con `renderConProviders(<RendimientoPage />, { sesion: SESION_RENDIMIENTO, ruta: '/estadisticas/rendimiento' })`.

`navegacion.test.ts`:
- la prueba que espera `['/estadisticas', ChartColumn]` pasa a usar `SESION_RENDIMIENTO` y `'/estadisticas/rendimiento'`;
- añadir: `expect(gruposNav(SESION_SUPER).some((g) => g.id === 'estadisticas')).toBe(false)` y lo mismo con `SESION_TEC`;
- con `SESION_ADMIN`, sí.

- [ ] **Step 2: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas src/app/shell/navegacion.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implementar**

`src/modules/estadisticas/rutas.tsx`: copia de `RequiereAdmin` (`src/modules/gestion/rutas.tsx`) con `tiene(sesion, 'RENDIMIENTO')`, nombre `RequiereRendimiento` y comentario «Estadísticas › Rendimiento: solo RENDIMIENTO (el admin lo tiene). Copiado porque un módulo no importa de otro.»

`navegacion.ts`:
- el grupo `estadisticas` sale del array inicial;
- después de Teléfonos, antes de Clientes: `if (tiene(sesion, 'RENDIMIENTO')) grupos.splice(grupos.findIndex((g) => g.id === 'clientes'), 0, { id: 'estadisticas', titulo: 'Estadísticas', enlaces: [{ to: '/estadisticas/rendimiento', label: 'Rendimiento', icono: ChartColumn }] })`;
- actualizar el comentario: «Estadísticas, solo con RENDIMIENTO».

`router.tsx`, en lugar de `{ path: '/estadisticas/*', element: <PendienteDeMigrar … /> }`:

```tsx
          {
            // Carga por puntos (spec 2026-12-17 §12.2): solo RENDIMIENTO; el resto, por URL, recibe el aviso y vuelve.
            element: <RequiereRendimiento />,
            children: [
              { path: '/estadisticas/rendimiento', element: <RendimientoPage /> },
              { path: '/estadisticas/*', element: <Navigate to="/estadisticas/rendimiento" replace /> },
              { path: '/estadisticas', element: <Navigate to="/estadisticas/rendimiento" replace /> },
            ],
          },
```

Si `PendienteDeMigrar` ya no se usa, borrar su `import`, no el componente. En `MenuMovil.test.tsx` y `SubNav.test.tsx`, donde `/estadisticas` solo era una ruta cualquiera para `SESION_TEC`, poner `/clientes`.

`src/modules/estadisticas/rendimiento/api.ts`:

```ts
import { useQuery } from '@tanstack/react-query'
import { api, type FilaEstimacionVista, type ObjetivosRendimiento, type TablaPuntos, type VistaTecnicos } from '@/shared/api/client'

/** Raíz de las consultas de Estadísticas › Rendimiento: una escritura recarga todo lo de debajo. */
export const CLAVE_RENDIMIENTO = ['rendimiento'] as const

async function leer<T>(p: Promise<{ data?: T }>): Promise<T> {
  const { data } = await p
  if (data === undefined) throw new Error('Respuesta vacía del servidor.')
  return data
}

export function useVistaTecnicos() {
  return useQuery({ queryKey: [...CLAVE_RENDIMIENTO, 'tecnicos'], queryFn: () => leer<VistaTecnicos>(api.GET('/api/rendimiento/tecnicos')) })
}
export function useObjetivos() {
  return useQuery({ queryKey: [...CLAVE_RENDIMIENTO, 'objetivos'], queryFn: () => leer<ObjetivosRendimiento>(api.GET('/api/rendimiento/objetivos')) })
}
export function useTablaPuntos() {
  return useQuery({ queryKey: [...CLAVE_RENDIMIENTO, 'puntos-fila'], queryFn: () => leer<TablaPuntos>(api.GET('/api/rendimiento/puntos-fila')) })
}
export function useEstimacion() {
  return useQuery({ queryKey: [...CLAVE_RENDIMIENTO, 'estimacion'], queryFn: () => leer<FilaEstimacionVista[]>(api.GET('/api/rendimiento/estimacion')) })
}
```

`formato.ts`:

```ts
export type ColorCifra = 'verde' | 'ambar' | 'rojo' | 'neutro'

export function fmt(n: number | null | undefined, dec = 1): string {
  if (n == null) return '—'
  return n.toLocaleString('es-ES', { minimumFractionDigits: dec, maximumFractionDigits: dec, useGrouping: false })
}

/** Verde si llega al objetivo, ámbar si pasa su nivel sin llegar, rojo si no llega a su nivel (spec 2026-12-17 §12.2).
 *  Sin objetivo (posventa) o sin cifra, sin color. */
export function colorCifra(valor: number | null | undefined, nivel: number, objetivo: number | null | undefined): ColorCifra {
  if (valor == null || objetivo == null) return 'neutro'
  if (valor >= objetivo) return 'verde'
  return valor >= nivel ? 'ambar' : 'rojo'
}

export const CLASE_COLOR: Record<ColorCifra, string> = {
  verde: 'text-recibido-text', ambar: 'text-amber-700', rojo: 'text-texto-error', neutro: 'text-azul-medio',
}

export function flecha(actual: number | null | undefined, anterior: number | null | undefined) {
  if (actual == null || anterior == null) return null
  const d = actual - anterior
  return { simbolo: d >= 0 ? '▲' : '▼', texto: fmt(Math.abs(d)), sube: d >= 0 }
}

export const ETIQUETA_GRUPO: Record<string, string> = { REPARACION: 'Reparación', CRISTAL: 'Cristal', POSVENTA: 'Posventa' }
```

`RendimientoPage.tsx`:
- **Estructura:**
  - cabecera «Rendimiento», con «Datos hasta ayer, {dd/mm}» cuando la pestaña es Técnicos;
  - botón «Carga técnicos» que llama a `abrirPanelCarga()`;
  - las cuatro pestañas «Técnicos», «Puntos por fila», «Estimación por asignación» y «Objetivos», como `role="tablist"`, con `max-md:hidden`;
  - en el móvil, un `<select aria-label="Pestaña">` con `md:hidden`;
  - la pestaña sale de `useSearchParams()` (`pestana`, por defecto `tecnicos`).
- **Contenido:** `TabTecnicos`. Las pestañas de las Tareas 18 y 19 se enchufan aquí. Hasta entonces, cada una pinta `<p>Pendiente</p>`, y esa línea la quita su tarea.
- **Estilo:** el del prototipo (`docs/superpowers/specs/assets/2026-12-17-carga-por-puntos-prototipo.html` del repo raíz, en la rama `docs_carga_puntos`). Mismas clases de color que Gestión (`bg-fondo-gestion`, `text-azul-medio`…).

`TabTecnicos.tsx`:
- **Arriba, la línea «Taller»:** «Taller · 120,5 puntos al día este mes (▲ 10,3 frente al anterior) · 118,0 esta semana (▼ 3,0)», con `fmt` y `flecha` sobre `taller`.
- **Por cada grupo**, una `<table aria-label={ETIQUETA_GRUPO[papel]}>` dentro de `<div className="overflow-x-auto">`:
  - la primera columna con `sticky left-0 bg-…` (móvil, §12.4);
  - encima, «media {fmt(media)} · mejor {fmt(mejor)}» cuando hay valor;
  - columnas: Técnico, Nivel, Objetivo, Este mes, Mes anterior, Esta semana, Semana anterior, Horas extra.
- **Las cifras:**
  - las de periodo llevan `CLASE_COLOR[colorCifra(valor, f.nivel, f.objetivo)]`;
  - «Este mes» y «Esta semana» llevan su `flecha` frente al anterior, en pequeño.
- **La fila del técnico** es un `<button>` en la celda del nombre (nombre accesible = el nombre). Debajo del nombre, en gris pequeño:
  - `«usa la mediana del taller»` si `usaMediana` (sin jornadas con puntos o «no cuenta»);
  - si no, `«{fmt(jornadas, 0)}/{objetivos.minEquipo} jornadas: aún no cuenta en el equipo»` si `jornadas < objetivos.minEquipo`;
  - `«jornada reducida»` si `horarioPropio`.
- **Al pulsar**, una fila desplegada debajo (`colSpan` entero) con:
  - **la fórmula, si `objetivo != null && !usaMediana`:** `«{fmt(nivel)} + {pesoMedia} % × ({fmt(mediaGrupo)} − {fmt(nivel)}) + {pesoMejor} % × ({fmt(mejorGrupo)} − {fmt(nivel)}) = {fmt(objetivo)}»`.
    - Cada término solo si su referencia existe y es mayor que el nivel.
    - Si no hay ningún término, «Es el mejor del grupo: su objetivo es su nivel».
    - Si `usaMediana`: «Sin jornadas con puntos propias: se usa la mediana del taller».
    - Si `objetivo == null` y no `usaMediana`: «Con menos de {minObjetivo} jornadas aún no tiene objetivo».
    - Si `jornadas < minEquipo`: «Hasta {minEquipo} jornadas no cuenta en la media, el mejor ni la mediana del grupo».
  - **`mesPorCategoria`**, como lista «Pantalla 120,5 · Batería 60,0».
- **Al pie de cada tabla**, la fila «Media del grupo» con `equipo` (mismas columnas, en cursiva, sin color). El servidor ya la calcula solo con quienes tienen `minEquipo` jornadas o más; la pantalla no recalcula nada.
- **Posventa:** sin columna Objetivo ni fórmula, con la nota «sin objetivo: no se compara con nadie».

- [ ] **Step 4: Comprobar que pasa**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas src/app && npm run lint && npm run typecheck`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src
git commit -m "feat(rendimiento): Estadisticas › Rendimiento solo para RENDIMIENTO, con la pestaña Tecnicos (taller, grupos y su media)"
```

---

### Task 18: Puntos por fila, calculadora y estimación

**Files:**
- Create: `src/modules/estadisticas/rendimiento/CeldaValor.tsx`, `CeldaValor.test.tsx`, `cambios.ts`, `cambios.test.ts`, `DialogoConfirmarCambios.tsx`, `TabPuntosFila.tsx`, `TabPuntosFila.test.tsx`, `Calculadora.tsx`, `TabEstimacion.tsx`, `TabEstimacion.test.tsx`
- Modify: `src/modules/estadisticas/rendimiento/api.ts`, `RendimientoPage.tsx`

**Interfaces:**
- Consumes: `GET/PUT /api/rendimiento/puntos-fila`, `GET/PUT /api/rendimiento/estimacion`, `POST /api/rendimiento/calculadora`, y `CLAVE_RENDIMIENTO`, `fmt` (Tarea 17).
- Produces:
  - `leerValor(texto: string): number | null` (0 a 99,999, con coma o punto);
  - `type Pendientes = Record<string, number | null>` (clave → valor nuevo; null = volver al ERP);
  - `textoCambio(nombre, antes, aMano, nuevo, erp)`;
  - `useGuardarPuntos()`, `useGuardarEstimacion()`, `useCalcular()`.

Cómo se ve una celda: como la reserva de IMEI de Pedidos (`src/modules/telefonos/pedidos/CeldaImei.tsx`).
- **Valor del ERP:** normal; al pulsar se edita.
- **Valor a mano:** en negrita, con un «×» para quitarlo y, al lado, el del ERP atenuado (`opacity-45`): «1,6 × · ERP 1,47».
- **Tareas que no se miden (glass, marco, láser, revisión) y reglas:** se editan, pero sin «×» ni valor del ERP.
- **Cambio sin guardar:** con fondo `bg-seleccion-suave`.

«Guardar cambios» abre la confirmación con la lista de cambios. Abajo, el aviso:
- para la tabla de puntos: «Se recalculan el nivel y el objetivo de este mes de todos los técnicos.»;
- para la de estimación: «Cambia la barra de arriba del panel desde ya.».

- [ ] **Step 1: Pruebas (deben fallar)**

`cambios.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { leerValor, textoCambio } from './cambios'

describe('valores de las tablas', () => {
  it('acepta coma o punto, de 0 a 99,999', () => {
    expect(leerValor('1,6')).toBe(1.6)
    expect(leerValor(' 0.625 ')).toBe(0.625)
    expect(leerValor('')).toBeNull()
    expect(leerValor('-1')).toBeNull()
    expect(leerValor('100')).toBeNull()
    expect(leerValor('abc')).toBeNull()
  })
  it('describe cada cambio como el registro', () => {
    expect(textoCambio('Pantalla', 1.47, false, 1.6, 1.47)).toBe('Pantalla: 1,47 → 1,6 (a mano)')
    expect(textoCambio('Otro', 0.75, true, null, 1.2)).toBe('Otro: 0,75 (a mano) → 1,2 (ERP)')
  })
})
```

`CeldaValor.test.tsx`:

```tsx
describe('CeldaValor', () => {
  it('ERP: valor normal; al pulsar se edita y Enter lo deja pendiente', async () => {
    const onCambio = vi.fn()
    render(<CeldaValor nombre="Pantalla" valor={1.47} erp={1.47} aMano={false} medible pendiente={undefined} onCambio={onCambio} />)
    await userEvent.click(screen.getByRole('button', { name: 'Pantalla: 1,47' }))
    const input = screen.getByRole('textbox', { name: 'Pantalla' })
    await userEvent.clear(input)
    await userEvent.type(input, '1,6{Enter}')
    expect(onCambio).toHaveBeenCalledWith(1.6)
  })
  it('a mano: en negrita, con «×» y el del ERP atenuado; «×» pide volver al ERP', async () => {
    const onCambio = vi.fn()
    render(<CeldaValor nombre="Otro" valor={0.75} erp={1.2} aMano medible pendiente={undefined} onCambio={onCambio} />)
    expect(screen.getByText('ERP 1,2')).toHaveClass('opacity-45')
    await userEvent.click(screen.getByRole('button', { name: 'Quitar el valor puesto a mano en Otro' }))
    expect(onCambio).toHaveBeenCalledWith(null)
  })
  it('lo que no se mide no tiene «×» ni valor del ERP', () => {
    render(<CeldaValor nombre="Glass" valor={0.625} erp={null} aMano={false} medible={false} pendiente={undefined} onCambio={() => {}} />)
    expect(screen.queryByRole('button', { name: /Quitar/ })).toBeNull()
    expect(screen.queryByText(/ERP/)).toBeNull()
  })
  it('un valor no válido no se acepta y avisa', async () => {
    const onCambio = vi.fn()
    render(<CeldaValor nombre="Pantalla" valor={1.47} erp={1.47} aMano={false} medible pendiente={undefined} onCambio={onCambio} />)
    await userEvent.click(screen.getByRole('button', { name: 'Pantalla: 1,47' }))
    await userEvent.type(screen.getByRole('textbox', { name: 'Pantalla' }), '{selectall}200{Enter}')
    expect(onCambio).not.toHaveBeenCalled()
    expect(screen.getByRole('alert')).toHaveTextContent('De 0 a 99,999')
  })
})
```

`TabPuntosFila.test.tsx` (msw con `GET /api/rendimiento/puntos-fila` → tres filas: pantalla del ERP, otro a mano, glass que no se mide; dos reglas; un cambio en el registro):

```tsx
  it('la tabla, las reglas, «Medido» y el registro', async () => {
    // «46 min · 612 casos» en pantalla; «no se mide por tiempo» en glass; «pocos casos» si medible y casos == null;
    // la columna Principal con ✓ en pantalla; «Cómo la reconoce el ERP» con el texto del servidor;
    // reglas con su explicación; el registro con fecha (dd/mm hh:mm), usuario («ERP» si null) y detalle
  })
  it('guardar pide confirmar con la lista y el aviso del recálculo, y manda el PUT', async () => {
    // cambiar pantalla a 1,6 y quitar lo de «otro»; «Guardar cambios» → diálogo con
    // «Pantalla: 1,47 → 1,6 (a mano)», «Otro: 0,75 (a mano) → 1,2 (ERP)» y el aviso;
    // «Confirmar» → PUT con [{clave:'pantalla',puntos:1.6},{clave:'otro',puntos:null}]; los pendientes se vacían
  })
  it('un 422 sale dentro del diálogo, que sigue abierto', async () => { /* PUT → 422 {message:'Clave desconocida: x'} */ })
  it('la calculadora: al pulsar piezas sale el total con cada línea', async () => {
    // POST /api/rendimiento/calculadora con ['bateria','pantalla'] → {lineas:[…Batería 1→0,5, Pantalla 1,5→1,5], total:2}
    // pulsar «Batería» y «Pantalla» → «Total 2,0», «Batería 1,0 → 0,5»; «Vaciar» lo borra
  })
```

`TabEstimacion.test.tsx`: tabla con los cuatro tipos y sus casos («640 asignaciones»), cambiar «Reparación normal» a 1,3, confirmar → `PUT /api/rendimiento/estimacion` con `[{clave:'NORMAL',puntos:1.3}]`.

Escribir el cuerpo de cada prueba con lo que dicen sus comentarios. Los datos de msw son inventados.

- [ ] **Step 2: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas`
Expected: FAIL.

- [ ] **Step 3: Implementar**

`cambios.ts`:

```ts
import { fmt } from './formato'

export type Pendientes = Record<string, number | null>

export const MSG_VALOR = 'De 0 a 99,999, con hasta tres decimales.'

export function leerValor(texto: string): number | null {
  const t = texto.trim().replace(',', '.')
  if (t === '' || !/^\d+(\.\d{1,3})?$/.test(t)) return null
  const n = Number(t)
  return n >= 0 && n <= 99.999 ? n : null
}

/** Cifra de tabla: hasta tres decimales, sin ceros de más («1,6», «0,625», «1,0»). */
export function fmtValor(n: number): string {
  return n.toLocaleString('es-ES', { minimumFractionDigits: 1, maximumFractionDigits: 3, useGrouping: false })
}

/** Una línea de la confirmación, como el registro del servidor («Pantalla: 1,47 → 1,6 (a mano)»). */
export function textoCambio(nombre: string, antes: number, aMano: boolean, nuevo: number | null, erp: number | null, medible = true): string {
  const de = `${fmtValor(antes)}${aMano ? ' (a mano)' : ''}`
  const a = nuevo === null ? `${fmtValor(erp ?? antes)} (ERP)` : `${fmtValor(nuevo)}${medible ? ' (a mano)' : ''}`
  return `${nombre}: ${de} → ${a}`
}

export { fmt }
```

(`fmt` se reexporta solo si alguien lo usa desde aquí; si no, quitar esa línea).

`CeldaValor.tsx`:

```tsx
import { useState } from 'react'
import { cn } from '@/shared/lib/utils'
import { fmtValor, leerValor, MSG_VALOR } from './cambios'

type Props = {
  nombre: string
  valor: number
  erp: number | null
  aMano: boolean
  /** Lo calcula el ERP: se puede devolver a su valor con «×». */
  medible: boolean
  /** Cambio sin guardar: un número, null (volver al ERP) o undefined (ninguno). */
  pendiente: number | null | undefined
  onCambio: (v: number | null) => void
}

/** Un valor de las tablas de Rendimiento (spec 2026-12-17 §10): lo calcula el ERP y se puede fijar a mano. A mano queda en
 *  negrita con «×» y el del ERP atenuado al lado, como la reserva de IMEI de Pedidos (CeldaImei). */
export function CeldaValor({ nombre, valor, erp, aMano, medible, pendiente, onCambio }: Props) {
  const [editando, setEditando] = useState(false)
  const [texto, setTexto] = useState('')
  const [error, setError] = useState<string | null>(null)
  const vuelveAlErp = pendiente === null
  const mostrado = pendiente === undefined ? valor : pendiente === null ? (erp ?? valor) : pendiente
  const manual = vuelveAlErp ? false : pendiente !== undefined ? medible : aMano

  function aceptar() {
    const v = leerValor(texto)
    if (v === null) return setError(MSG_VALOR)
    setEditando(false)
    setError(null)
    if (v !== valor || pendiente !== undefined) onCambio(v)
  }

  if (editando) {
    return (
      <span className="inline-flex flex-col">
        <input
          aria-label={nombre}
          autoFocus
          value={texto}
          onChange={(e) => setTexto(e.target.value)}
          onKeyDown={(e) => { if (e.key === 'Enter') aceptar(); if (e.key === 'Escape') { setEditando(false); setError(null) } }}
          onBlur={() => (leerValor(texto) === null ? (setEditando(false), setError(null)) : aceptar())}
          className="w-[72px] rounded border border-borde px-1 py-0.5 text-[12px]"
        />
        {error && <span role="alert" className="text-[10px] text-texto-error">{error}</span>}
      </span>
    )
  }
  return (
    <span className={cn('inline-flex items-center gap-1.5 rounded px-1', pendiente !== undefined && 'bg-seleccion-suave')}>
      <button
        type="button"
        aria-label={`${nombre}: ${fmtValor(mostrado)}`}
        onClick={() => { setTexto(fmtValor(mostrado)); setEditando(true) }}
        className={cn('cursor-pointer text-[12px] text-azul-medio', manual && 'font-bold')}
      >
        {fmtValor(mostrado)}
      </button>
      {medible && manual && (
        <button type="button" aria-label={`Quitar el valor puesto a mano en ${nombre}`} onClick={() => onCambio(null)}
          className="cursor-pointer text-[12px] font-bold text-azul-gris hover:text-texto-error">×</button>
      )}
      {medible && manual && erp != null && <span className="text-[11px] text-azul-gris opacity-45">ERP {fmtValor(erp)}</span>}
    </span>
  )
}
```

`api.ts`, añadir:

```ts
/** Escrituras de Rendimiento: silencian el diálogo global (el error va dentro de la confirmación) y recargan la vista
 *  entera (cambiar la tabla de puntos rehace los niveles del mes). */
function useRecargaRendimiento() {
  const qc = useQueryClient()
  return () => {
    void qc.invalidateQueries({ queryKey: CLAVE_RENDIMIENTO })
    void qc.invalidateQueries({ queryKey: ['carga-tecnicos'] })
  }
}

export function useGuardarPuntos() {
  const recargar = useRecargaRendimiento()
  return useMutation({
    mutationFn: async (cambios: CambioValor[]) => { await api.PUT('/api/rendimiento/puntos-fila', { body: cambios }) },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}

export function useGuardarEstimacion() {
  const recargar = useRecargaRendimiento()
  return useMutation({
    mutationFn: async (cambios: CambioValor[]) => { await api.PUT('/api/rendimiento/estimacion', { body: cambios }) },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}

export function useCalcular() {
  return useMutation({
    mutationFn: (claves: string[]) => leer<Calculo>(api.POST('/api/rendimiento/calculadora', { body: claves })),
    meta: { silenciarError: true },
  })
}
```

- Usar la clave de la consulta de la carga que use `useCargaTecnicos`: buscarla con `grep -rn "queryKey" src/modules/taller/asignaciones/panel`.
- Añadir los `import` (`useMutation`, `useQueryClient`, `CambioValor`, `Calculo`).

`DialogoConfirmarCambios.tsx`:
- **Props:** `abierto`, `lineas: string[]`, `aviso: string`, `guardando: boolean`, `error: string | null`, `onConfirmar`, `onCancelar`.
- **Contenido:**
  - el `Dialog` de `@/shared/ui/dialog`, con título «¿Guardar estos cambios?»;
  - la lista `<ul>` de líneas y el aviso en `text-azul-gris`;
  - el error en `role="alert"`;
  - los botones «Cancelar» y «Confirmar», con las clases de `CambiarRolesDialog`;
  - anchura `max-w-[min(480px,calc(100%-2rem))]`.

`TabPuntosFila.tsx`:
- **Datos:** `useTablaPuntos()`, `const [pendientes, setPendientes] = useState<Pendientes>({})` y `useGuardarPuntos()`.
- **Tabla de tareas** en `overflow-x-auto`, con la primera columna fija. Columnas:
  - Tarea (`nombre`);
  - Puntos (`CeldaValor` con `medible` de la fila);
  - Medido:
    - `medible && minutos != null` → «{fmt(minutos,0)} min · {casos} casos»;
    - `medible` sin minutos → «pocos casos»;
    - si no → «no se mide por tiempo»;
  - Principal (✓);
  - Cómo la reconoce el ERP.
- **Reglas** (`reglas`): nombre, `CeldaValor` con `medible={false}` y explicación.
- **«Guardar cambios»:** desactivado sin pendientes. Abre `DialogoConfirmarCambios` con `textoCambio(...)` de cada pendiente, buscando la fila o la regla por clave. Para las reglas, `medible = false`: la línea no dice «(a mano)».
- **Confirmar:** `useGuardarPuntos().mutate(Object.entries(pendientes).map(([clave, puntos]) => ({ clave, puntos })), { onSuccess: () => { setPendientes({}); cerrar() }, onError: (e) => setError(e.message) })`.
- **«Descartar»:** vacía los pendientes.
- **`Calculadora`:** un botón por tarea de la tabla (las 15). Las pulsadas se acumulan en una lista con «quitar» y «Vaciar».
  - Cada cambio llama a `useCalcular().mutate(claves)`.
  - Enseña cada línea «{nombre} {fmt(base)} → {fmt(puntos)}» y «Total {fmt(total)}».
  - Al pie: «Las piezas de un mismo teléfono, con la tabla guardada (no con los cambios sin guardar)».
- **Registro:** «Últimos cambios»: fecha `dd/mm hh:mm` (con el formateador de fechas de `src/shared/lib/fechas.ts` que use Logs), usuario (o «ERP») y detalle.
- **Escritorio:** la calculadora y el registro en dos columnas (`md:grid-cols-2`). En el móvil, una debajo de otra.

`TabEstimacion.tsx`: lo mismo con `useEstimacion()` y `useGuardarEstimacion()`.
- **Columnas:**
  - Tipo (`nombre`);
  - Puntos por asignación (`CeldaValor`, `medible` siempre);
  - Asignaciones medidas («{casos} asignaciones», o «pocas para calcular» si `casos == null || casos < 30`).
- **Aviso** de la confirmación: «Cambia la barra de arriba del panel desde ya.».
- **Texto de arriba:** «Lo que se espera de cada asignación abierta mientras no tiene filas: la media real de los últimos 6 meses, recalculada cada noche.».

`RendimientoPage.tsx`: enchufar `TabPuntosFila` y `TabEstimacion`.

- [ ] **Step 4: Comprobar que pasa**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas && npm run lint && npm run typecheck`
Expected: verde.

- [ ] **Step 5: Commit**

```bash
git add src
git commit -m "feat(rendimiento): tablas de puntos por fila y de estimacion (ERP o a mano, con confirmacion), calculadora y registro"
```

---

### Task 19: Pestaña «Objetivos»

**Files:**
- Create: `src/modules/estadisticas/rendimiento/TabObjetivos.tsx`, `TabObjetivos.test.tsx`
- Modify: `src/modules/estadisticas/rendimiento/api.ts`, `RendimientoPage.tsx`

**Interfaces:**
- Consumes: `GET/PUT /api/rendimiento/objetivos`, `POST /api/rendimiento/objetivos/previa`, `useObjetivos`, `DialogoConfirmarCambios`, `fmt`.
- Produces: `useGuardarObjetivos()`, `usePreviaObjetivos()`.

- [ ] **Step 1: Pruebas (deben fallar)**

`TabObjetivos.test.tsx`:

```tsx
describe('pestaña Objetivos', () => {
  it('enseña los cuatro valores y la fórmula', async () => {
    // GET objetivos → {pesoMedia:10,pesoMejor:20,minEquipo:60,minObjetivo:20}; campos «Peso de la media del grupo (%)» 10, «Peso del mejor (%)» 20,
    // «Jornadas para contar en el equipo» 60, «Jornadas para tener objetivo propio» 20;
    // texto «objetivo = nivel + 10 % × (media − nivel) + 20 % × (mejor − nivel), cada parte solo si es mayor que su nivel»
  })
  it('al cambiar un valor sale la vista previa (sin guardar nada)', async () => {
    // POST previa → [{idTec:1,nombre:'Técnico A',papel:'REPARACION',nivel:15.4,usaMediana:false,objetivoActual:16.58,objetivoNuevo:17.8}]
    // cambiar «Peso del mejor» a 50 → tabla con «Técnico A 15,4 16,6 → 17,8» y ningún PUT
  })
  it('guardar confirma con el aviso del día 1 y manda el PUT', async () => {
    // «Guardar» → diálogo «Peso del mejor: 20 → 50» y «Se aplica el día 1 del mes que viene.»; Confirmar → PUT con los cuatro valores
  })
  it('valores fuera de rango no dejan guardar', async () => {
    // peso 150 → aviso «Los pesos van de 0 a 100.» y «Guardar» desactivado
  })
})
```

Escribir los cuerpos con msw y `userEvent`, como en la Tarea 18.

- [ ] **Step 2: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/rendimiento/TabObjetivos.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Implementar**

`api.ts`:

```ts
export function usePreviaObjetivos() {
  return useMutation({
    mutationFn: (o: ObjetivosRendimiento) => leer<PreviaObjetivo[]>(api.POST('/api/rendimiento/objetivos/previa', { body: o })),
    meta: { silenciarError: true },
  })
}

export function useGuardarObjetivos() {
  const recargar = useRecargaRendimiento()
  return useMutation({
    mutationFn: async (o: ObjetivosRendimiento) => { await api.PUT('/api/rendimiento/objetivos', { body: o }) },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}
```

`TabObjetivos.tsx`:
- **Arriba, el texto de cómo funciona:**
  - «Cada día 1 se calcula el objetivo del mes de cada técnico con su nivel (puntos por jornada de 8 h en los últimos 6 meses, solo en su horario):»;
  - la fórmula con los pesos actuales;
  - «El nivel de cada técnico es lo suyo desde su primera jornada. Con {minObjetivo} jornadas tiene objetivo; con {minEquipo} cuenta en la media, el mejor y la mediana del grupo, así un nuevo no rebaja la media. Sin tope.».
- **Los cuatro campos:** `<input inputMode="numeric">` con su `<label>`. Se guardan en un estado local, copia de `useObjetivos().data`.
- **Validación**, la misma del servidor:
  - pesos de 0 a 100 → si no, «Los pesos van de 0 a 100.»;
  - jornadas de 1 a 250 → si no, «Las jornadas mínimas van de 1 a 250.».
- **Vista previa:** con el estado válido y distinto del guardado, `usePreviaObjetivos().mutate(estado)` (en un `useEffect` sobre el estado, con 300 ms de espera).
  - Tabla: Técnico, Grupo, Nivel, Objetivo de este mes, Objetivo con estos valores.
  - Si ambos existen, la flecha «16,6 → 17,8».
  - Los que usan la mediana llevan «usa la mediana».
- **«Guardar»:** con el estado válido y distinto. Confirma con las líneas de lo que cambia («Peso del mejor: 20 → 50») y el aviso «Se aplica el día 1 del mes que viene.».
- **Móvil:** los campos uno debajo de otro, la tabla en `overflow-x-auto`.

`RendimientoPage.tsx`: enchufar `TabObjetivos` y quitar la última línea «Pendiente».

- [ ] **Step 4: Comprobar que pasa, con la suite entera**

Run: `VITEST_MAX_WORKERS=3 npm run test && npm run lint && npm run typecheck`
Expected: verde, sin pruebas saltadas nuevas.

- [ ] **Step 5: Commit**

```bash
git add src
git commit -m "feat(rendimiento): pestaña Objetivos con vista previa"
```

---

## Comprobación y cierre

### Task 20: Ritmo por periodo y comparación con el programa externo

La comparación es la prueba principal (spec §14.3): con la misma copia del ERP, los puntos v7 y las jornadas del ERP tienen
que cuadrar con los del programa externo. Para eso el servidor da el ritmo de cada técnico en cualquier rango, calculado con
los **valores v7** (los del programa externo) y no con la tabla calibrada. El script lleva nombres de técnicos: vive en
`C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\` y **no se sube a ningún repo**.

**Files:**
- Modify (server): `ren/RendimientoService.java`, `ren/RendimientoController.java`, `ren/VistasRendimiento.java`
- Test: `src/test/java/com/reparaciones/servidor/rendimiento/RendimientoRitmoTest.java`
- Create (fuera del repo): `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar-carga.py`, y en el mismo sitio una sección nueva en `LEEME.md`

**Interfaces:**
- Consumes: `RendimientoService.datos`, `Niveles.ritmo`, `Valores.v7()`.
- Produces:
  - `record RitmoTecnico(int idTec, String nombre, double puntos, double jornadas, double puntosExtra, double horasExtra)` en `VistasRendimiento`;
  - `List<RitmoTecnico> RendimientoService.ritmo(LocalDate desde, LocalDate hasta, boolean v7)`: rango de hasta 400 días, si no 422;
  - `GET /api/rendimiento/ritmo?desde=AAAA-MM-DD&hasta=AAAA-MM-DD&v7=true` (RENDIMIENTO).

**Añadido el 18/12 (decisión de Imad): comprobar la escala de glass.** Los valores de glass, marco y láser no se miden por tiempo:
v7 los fijó para que «un día completo valga lo mismo en todas las líneas» (12 cristales en 8 h ≈ un día de reparación; el 04/11
quedaron Cristal 16,4 = Reparación 16,4 puntos por jornada en 6 meses). Reparación se recalibra cada mes y glass no, así que pueden
separarse. Antes de decidir nada, el script lo mide:
- `RitmoTecnico` lleva también `String papel` (el grupo actual del técnico), después de `nombre`. Ajustar la prueba y el endpoint.
- `comparar-carga.py` imprime al final una tabla «Escala por grupo»: para Cristal y para Reparación, puntos por jornada de cada mes y
  de los últimos 6 meses (suma de puntos / suma de jornadas del grupo, solo técnicos con 60 jornadas o más en esos 6 meses), con los
  valores v7 (`v7=true`) y con la tabla calibrada (`v7=false`), y la diferencia Cristal − Reparación en %. No marca nada como «SIN
  EXPLICAR»: es información para decidir con Imad.

- [ ] **Step 1: Prueba (debe fallar)**

`RendimientoRitmoTest.java`: mismo montaje que `RendimientoServiceTest`, más:

```java
    @Test void ritmoDeUnRangoConLosValoresV7() {
        when(puntosDao.getValores()).thenReturn(Map.of("bateria", 2.0));   // tabla calibrada: no debe usarse con v7
        when(dao.filas(LocalDate.of(2026, 11, 27), LocalDate.of(2026, 11, 30))).thenReturn(List.of(new RendimientoDAO.Fila(
                new FilaTrabajo("R1", 1, "350000000000001", LocalDateTime.of(2026, 11, 30, 10, 0), "bati13", null), false)));
        var r = s.ritmo(LocalDate.of(2026, 11, 30), LocalDate.of(2026, 11, 30), true);
        var t1 = r.stream().filter(x -> x.idTec() == 1).findFirst().orElseThrow();
        assertEquals("Técnico A", t1.nombre());
        assertEquals(1.0, t1.puntos(), 1e-9);
        assertEquals(1.0, t1.jornadas(), 1e-9);      // lunes con horario del taller: 8 h = 1 jornada
    }

    @Test void unRangoDemasiadoLargoEs422() {
        var e = assertThrows(ResponseStatusException.class, () -> s.ritmo(LocalDate.of(2025, 1, 1), LocalDate.of(2026, 12, 1), true));
        assertEquals(422, e.getStatusCode().value());
    }
```

Si el horario del taller no da 8 h el lunes, ajustar la jornada esperada a `Horario.TALLER.horasDe(MONDAY) / 8`.

- [ ] **Step 2: Implementar**

`VistasRendimiento`:

```java
    public record RitmoTecnico(int idTec, String nombre, double puntos, double jornadas, double puntosExtra, double horasExtra) {}
```

`RendimientoService`:

```java
    /** Ritmo de cada técnico activo en un rango (para comparar con el programa externo, spec §14.3). Con v7, los valores de la
     *  migración y no la tabla vigente: el programa externo usa los v7. */
    public List<VistasRendimiento.RitmoTecnico> ritmo(LocalDate desde, LocalDate hasta, boolean v7) {
        if (hasta.isBefore(desde) || desde.plusDays(400).isBefore(hasta)) throw regla("Rango de 1 a 400 días.");
        Valores v = v7 ? Valores.v7() : valores();
        Jornadas.Horarios h = horarios();
        Set<LocalDate> fest = calendario.festivos();
        Map<Integer, Niveles.Ritmo> r = Niveles.ritmo(datos(desde.minusDays(v.unionDias()), hasta, v, h, fest).eventos(), h, fest, desde, hasta);
        List<VistasRendimiento.RitmoTecnico> out = new ArrayList<>();
        for (Tecnico t : tecnicoDao.getAllActivos()) {
            Niveles.Ritmo x = r.getOrDefault(t.getIdTec(), new Niveles.Ritmo(0, 0, 0, 0));
            out.add(new VistasRendimiento.RitmoTecnico(t.getIdTec(), t.getNombre(), x.puntos(), x.jornadas(), x.puntosExtra(), x.horasExtra()));
        }
        return out;
    }
```

`RendimientoController`:

```java
    @GetMapping("/ritmo")
    @ApiResponses({@ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "422", content = @Content)})
    public List<VistasRendimiento.RitmoTecnico> ritmo(@RequestParam LocalDate desde, @RequestParam LocalDate hasta,
                                                      @RequestParam(defaultValue = "false") boolean v7) {
        return servicio.ritmo(desde, hasta, v7);
    }
```

(con `import java.time.LocalDate;`). Añadir la ruta a `docs/api_contract.md`.

- [ ] **Step 3: Comprobar que pasa y commit**

Run: `mvn -q test -Dtest='RendimientoRitmoTest,RendimientoControllerTest,OpenApiContractTest' 2>&1 | tail -10`
Expected: verde.

```bash
git add src docs
git commit -m "feat(rendimiento): ritmo de cada tecnico en un rango, con los valores v7, para comparar con el programa externo"
```

Después, copiar otra vez `target/openapi.json` a la web y regenerar los tipos (como en la Tarea 15, Step 1). En la web:

```bash
git add api src/shared/api/schema.d.ts
git commit -m "chore(api): contrato con /api/rendimiento/ritmo"
```

- [ ] **Step 4: Escribir `comparar-carga.py` (fuera del repo)**

`C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar-carga.py`:

```python
"""Compara la carga por puntos (versión sin número, spec 2026-12-17-carga-por-puntos §14.3) con el programa externo
«Calidad del taller»: puntos, jornadas y puntos por jornada de cada técnico y mes, con la misma copia del ERP.

Uso:
    python -I comparar-carga.py --kpi RUTA/kpi.csv --erp https://preprod... --usuario ADMIN [--desde 2026-07]
          [--horario-propio "Nombre A,Nombre B"] [--nombres nombres.csv]
La contraseña va en ERP_PASSWORD. Sale por pantalla y en diferencias-carga.csv.

Diferencias que se dan por buenas (spec §5.2 y §14.3):
  - las revisiones de NSYS: el programa las suma a los puntos y a las jornadas; aquí se restan los puntos
    (puntos - puntos_revisiones) y una diferencia de jornadas solo en meses con revisiones se marca «revisiones»;
  - pantalla por rotura propia (el programa la pone a 0): puntos de más en el ERP en múltiplos de 1,5;
  - técnicos con horario propio (el programa usa el horario del taller con un factor);
  - el 07/12/2026, festivo en el ERP y día normal en el programa.
"""
import argparse
import csv
import os
import sys
import unicodedata
from datetime import date, timedelta

import requests

CAMPOS = [("jornadas", 2, 0.011), ("puntos", 2, 0.06), ("por_jornada", 2, 0.02)]


def norm(s):
    s = unicodedata.normalize("NFD", str(s or "").strip().lower())
    return "".join(c for c in s if unicodedata.category(c) != "Mn")


def leer_script(ruta):
    filas = {}
    with open(ruta, encoding="utf-8-sig") as f:
        for r in csv.DictReader(f):
            if r["tipo_periodo"] != "mes" or r["tipo_ambito"] != "tecnico":
                continue
            v = lambda c: float(r[c]) if r.get(c) not in (None, "") else 0.0
            pts = v("puntos") - v("puntos_revisiones")
            jor = v("jornadas")
            filas[(norm(r["ambito"]), r["periodo"])] = {"jornadas": jor, "puntos": pts, "por_jornada": pts / jor if jor else 0.0,
                                                         "con_revisiones": v("puntos_revisiones") > 0}
    return filas


def meses(desde, hasta):
    a, m = map(int, desde.split("-"))
    while (a, m) <= (hasta.year, hasta.month):
        ini = date(a, m, 1)
        fin = (date(a + (m == 12), m % 12 + 1, 1) - timedelta(days=1))
        yield f"{a:04d}-{m:02d}", max(ini, date(2026, 7, 6)), min(fin, hasta)
        a, m = (a + 1, 1) if m == 12 else (a, m + 1)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--kpi", required=True)
    ap.add_argument("--erp", required=True)
    ap.add_argument("--usuario", required=True)
    ap.add_argument("--desde", default="2026-07")
    ap.add_argument("--horario-propio", default="")
    ap.add_argument("--nombres", help="CSV nombre_erp;ambito_script para los que no casan solos")
    a = ap.parse_args()
    script = leer_script(a.kpi)
    propios = {norm(x) for x in a.horario_propio.split(",") if x.strip()}
    mapa = {}
    if a.nombres:
        with open(a.nombres, encoding="utf-8-sig") as f:
            for fila in csv.reader(f, delimiter=";"):
                mapa[norm(fila[0])] = norm(fila[1])
    base = a.erp.rstrip("/")
    s = requests.Session()
    r = s.post(base + "/api/auth/login", json={"usuario": a.usuario, "password": os.environ["ERP_PASSWORD"]}, timeout=30)
    r.raise_for_status()
    s.headers["Authorization"] = "Bearer " + r.json()["token"]
    ayer = date.today() - timedelta(days=1)
    salida, iguales = [], 0
    for mes, ini, fin in meses(a.desde, ayer):
        res = s.get(base + "/api/rendimiento/ritmo", params={"desde": ini.isoformat(), "hasta": fin.isoformat(), "v7": "true"}, timeout=120)
        res.raise_for_status()
        for t in res.json():
            amb = mapa.get(norm(t["nombre"]), norm(t["nombre"]).split()[0])
            py = script.get((amb, mes))
            if py is None:
                if t["puntos"] > 0:
                    salida.append([mes, t["nombre"], "(no está en el programa)", "", round(t["puntos"], 2), ""])
                continue
            erp = {"jornadas": t["jornadas"], "puntos": t["puntos"], "por_jornada": t["puntos"] / t["jornadas"] if t["jornadas"] else 0.0}
            for campo, dec, tol in CAMPOS:
                d = erp[campo] - py[campo]
                if abs(d) <= tol:
                    iguales += 1
                    continue
                motivo = ""
                if norm(t["nombre"]) in propios:
                    motivo = "horario propio"
                elif mes == "2026-12" and campo == "jornadas":
                    motivo = "¿07/12 festivo en el ERP?"
                elif campo == "jornadas" and py["con_revisiones"]:
                    motivo = "revisiones (días del programa)"
                elif campo == "puntos" and d > 0 and abs(d / 1.5 - round(d / 1.5)) < 0.01:
                    motivo = "¿pantalla por rotura propia?"
                elif campo == "por_jornada":
                    motivo = "sale de puntos y jornadas (ver esas filas)"
                salida.append([mes, t["nombre"], campo, round(py[campo], dec), round(erp[campo], dec), motivo or "SIN EXPLICAR"])
    with open("diferencias-carga.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.writer(f, delimiter=";")
        w.writerow(["mes", "tecnico", "campo", "programa", "erp", "motivo"])
        w.writerows(salida)
    sin = [x for x in salida if x[-1] == "SIN EXPLICAR"]
    print(f"{iguales} cifras iguales, {len(salida)} diferencias, {len(sin)} sin explicar.")
    for x in sin[:40]:
        print("  ", *x)
    return 1 if sin else 0


if __name__ == "__main__":
    sys.exit(main())
```

En `LEEME.md`, una sección «Carga por puntos» con los pasos de «Después del plan → comparación» y la orden de arriba.

Run: `cd /c/Users/dev/Documents/Apuntes/calidad-taller-comparar && python -I comparar-carga.py --help`
Expected: sale la ayuda. No hay commit: está fuera del repo.

---

## Cambios del 18/12 (Tareas 22-28)

Las Tareas 0-20 se hicieron con el spec del 17/12. El 18/12 Imad cambió tres cosas (spec `3cb47c7`: D12-D14, §7, §8, §9.2,
§9.3, §10.1, §10.3, §11.1, §11.4, §12.1-§12.4, §13-§15 y §17):

1. **Un solo equipo.** Los grupos pasan a ser **Taller** y **Apoyo**. El apoyo se trata como las horas extra: no cuenta en el
   rendimiento del equipo, pero sí en lo que genera el taller.
2. **Igualación de glass, marco y láser.** Se hace el día 1, después de la calibración.
3. **Días que no viene.** Tabla, API y calendario en Gestión › Usuarios. RENDIMIENTO entra en Gestión › Usuarios, pero solo con el reloj ⏱.

Las Tareas 22-28 **cambian el código ya hecho**: no se rehace nada. Cada una dice qué tareas anteriores toca. La migración
(`sql/migracion-carga-puntos.sql`) no se ha desplegado en ningún sitio, así que se corrige en su sitio.

**Orden:** 22 → 23 → 24 → 25 → 26 → 27 → 28 → **21** (la última).

**Dependencias:**
- La 24 usa el `AusenciaDAO` de la 23.
- La 25 usa `Papel.TALLER` (22) y `DiasAusente` (24).
- La 26 sincroniza el contrato de todo lo del servidor (22-25).
- La 27 y la 28 usan los tipos que trae la 26.

**Regla para todas las pruebas `@SpringBootTest` del servidor (desde la 23):** el `AusenciaDAO` nuevo es un bean real. Sin base de
datos, la primera consulta se queda colgada unos 30 s (`initialization-fail-timeout=-1`). Por eso, toda clase con `@SpringBootTest`
lleva `@MockBean AusenciaDAO ausenciaDao;`. Si llega a `GET /api/usuarios` o a los días que no viene, lleva también
`@MockBean CalendarioLaboral calendario;`. Para encontrarlas:

```bash
grep -rl "@SpringBootTest" src/test/java
```

### Task 22: Un solo equipo y grupos Taller y Apoyo (servidor)

**Cambia código de:** Tarea 1 (migración y `crear_bd.sql`), 2 (`Papel`), 7 (`Niveles`), 11 (`RendimientoService.vistaTecnicos`,
`VistaTecnicos`), 14 (`UsuarioVista`) y 20 (`ritmo`, papel por defecto).

**Files:**
- Modify: `est/Papel.java`, `ren/Niveles.java`, `ren/RendimientoService.java`, `ren/VistaTecnicos.java`,
  `src/main/java/com/reparaciones/servidor/administracion/UsuarioVista.java`, `sql/migracion-carga-puntos.sql`, `sql/crear_bd.sql`
- Test: `rendimiento/NivelesTest.java`, `rendimiento/RendimientoServiceTest.java`, `rendimiento/RendimientoRitmoTest.java`,
  `rendimiento/RendimientoCambiosTest.java`, `rendimiento/RendimientoControllerTest.java`, `rendimiento/RendimientoDAOTest.java`,
  `administracion/PapelEstadisticaTest.java`, `controller/CargaTecnicosControllerTest.java`

**Interfaces:**
- Consumes: `Niveles` (Tarea 7), `RendimientoService` (Tareas 11, 13 y 20), `RendimientoDAO.papeles()` (Tarea 10).
- Produces:
  - `enum Papel { TALLER, APOYO; boolean cuentaEnEquipo() }`. Desaparecen `cuentaEnRitmo()` y `grupo()`.
  - `Niveles.calcular` y `Niveles.medianaTaller` con la misma firma; solo entra TALLER.
  - `record VistaTecnicos(LocalDate hasta, Taller taller, Produccion produccion, Double media, Double mejor, List<FilaTecnico> filas, Equipo equipo, List<FilaApoyo> apoyo)`:
    - `record Produccion(double puntos, int telefonos, double puntosExtra, int telefonosExtra, double puntosApoyo, int telefonosApoyo)`;
    - `record FilaApoyo(int idTec, String nombre, double puntosMes, int telefonosMes, double puntosMesAnterior, int telefonosMesAnterior, double puntosSemana, int telefonosSemana, double puntosSemanaAnterior, int telefonosSemanaAnterior)`;
    - `Grupo` desaparece;
    - `Taller`, `Equipo`, `FilaTecnico` y `PorCategoria` no cambian.
  - `UsuarioVista.papelEstadistica` con `allowableValues = {"TALLER", "APOYO"}`. `Objetivo_mes.PAPEL` guarda `TALLER` o `APOYO`.
  - `PUT /api/usuarios/{idUsu}/papel-estadistica` acepta solo `TALLER` y `APOYO`; con cualquier otro valor, 422 «Grupo no válido.».

- [ ] **Step 1: Pruebas de `Niveles` que fallan**

En `NivelesTest`, sustituir `Papel.REPARACION` y `Papel.CRISTAL` por `Papel.TALLER` en las pruebas que quedan. Borrar las que solo
tenían sentido con grupos separados: posventa con nivel propio sin objetivo, cristal aparte de reparación y «no cuenta». Añadir:

```java
    @Test void todoElEquipoSeComparaJunto() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.4, 70), 2, r(15.0, 65), 3, r(20.2, 80));
        Map<Integer, Papel> pap = Map.of(1, Papel.TALLER, 2, Papel.TALLER, 3, Papel.TALLER);
        var t1 = de(Niveles.calcular(rit, pap, P), 1);
        assertEquals(17.6, t1.mediaGrupo(), 1e-9);
        assertEquals(15.4 + 0.10 * 2.2 + 0.20 * 4.8, t1.objetivo(), 1e-9);   // 16,58
    }

    @Test void elApoyoNoTieneNivelNiObjetivoYUsaLaMediana() {
        Map<Integer, Niveles.Ritmo> rit = Map.of(1, r(15.0, 70), 2, r(17.0, 70), 3, r(30.0, 70));
        Map<Integer, Papel> pap = Map.of(1, Papel.TALLER, 2, Papel.TALLER, 3, Papel.APOYO);
        var l = Niveles.calcular(rit, pap, P);
        var apoyo = de(l, 3);
        assertTrue(apoyo.usaMediana());
        assertEquals(16.0, apoyo.nivel(), 1e-9);              // mediana de 15 y 17: el apoyo no entra
        assertNull(apoyo.objetivo());
        assertNull(apoyo.mediaGrupo());
        assertNull(apoyo.mejorGrupo());
        assertEquals(70, apoyo.jornadas(), 1e-9);
        assertEquals(17.0, de(l, 1).mejorGrupo(), 1e-9);     // el apoyo (30) no es el mejor
        assertEquals(17.0, de(l, 1).mediaGrupo(), 1e-9);     // ni entra en la media del resto
    }

    @Test void laMedianaDelTallerNoCuentaElApoyo() {
        var propios = List.of(new Niveles.Propio(Papel.TALLER, 15, 70), new Niveles.Propio(Papel.TALLER, 17, 70),
                new Niveles.Propio(Papel.APOYO, 30, 70));
        assertEquals(16.0, Niveles.medianaTaller(propios, 60), 1e-9);
    }
```

Run: `cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=NivelesTest 2>&1 | tail -20`
Expected: no compila (`Papel.TALLER` no existe).

- [ ] **Step 2: `Papel` y `Niveles`**

`est/Papel.java`, entero:

```java
package com.reparaciones.servidor.estadisticas;

/** Grupo del técnico en estadísticas (Tecnico.PAPEL_ESTADISTICA; spec §9.3, decisión de Imad del 18/12): todos en un solo
 *  equipo (Taller) y el apoyo aparte, como las horas extra. */
public enum Papel {
    TALLER, APOYO;

    /** Entra en el rendimiento del equipo: nivel propio, media, mejor, mediana, objetivo y colores. */
    public boolean cuentaEnEquipo() { return this == TALLER; }
}
```

`ren/Niveles.java`:
- En `medianaTaller`, el filtro pasa a `x.papel().cuentaEnEquipo() && x.jornadas() > 0 && x.nivel() > 0`. El javadoc dice
  «niveles del equipo (Taller) con minEquipo jornadas o más; si nadie llega, los del equipo con nivel propio. El apoyo nunca entra».
- En `calcular`, las dos primeras ramas se juntan en una:

```java
            if (n == null || !papel.cuentaEnEquipo()) {
                out.add(new Nivel(id, papel, mediana, jornadas, true, null, null, null));
                continue;
            }
```

- El «resto» queda `papeles.get(o) == Papel.TALLER`, con el mismo filtro de `minEquipo`.
- En el javadoc del record `Nivel`: «Media, mejor y objetivo solo en el equipo (Taller)».

Run: `mvn -q test -Dtest=NivelesTest 2>&1 | tail -20`
Expected: no compila todavía `RendimientoService` (usa `Papel.REPARACION`). Se arregla en el paso 4.

- [ ] **Step 3: Prueba de la vista que falla**

En `RendimientoServiceTest`:
- En `montar()`, `when(dao.papeles()).thenReturn(Map.of(1, "TALLER", 2, "APOYO"));`.
- En todas las pruebas, `"REPARACION"` y `"POSVENTA"` pasan a `"TALLER"` y `"APOYO"` en los `NivelGuardado`.
- `v.grupos().get(0).media()` pasa a `v.media()`.
- La prueba `laVistaAgrupaPorPapelYSeGuardaHastaQueSeInvalida` pasa a llamarse `laVistaSeGuardaHastaQueSeInvalida`, con solo la parte de la caché.

Añadir:

```java
    @Test void laVistaTieneUnaSolaTablaYElApoyoAparte() {
        when(dao.niveles(DIC)).thenReturn(Map.of(
                1, new RendimientoDAO.NivelGuardado(1, "TALLER", 1120, 70, 16.0, false, null, null, 16.0),
                2, new RendimientoDAO.NivelGuardado(2, "APOYO", 0, 10, 16.0, true, null, null, null)));
        LocalDate mar = LocalDate.of(2026, 12, 15);
        when(dao.filas(any(), any())).thenReturn(List.of(
                new RendimientoDAO.Fila(new FilaTrabajo("R1", 1, A, mar.atTime(10, 0), "bati13", null), false),
                new RendimientoDAO.Fila(new FilaTrabajo("R2", 1, "350000000000002", mar.atTime(20, 30), "bati13", null), false),
                new RendimientoDAO.Fila(new FilaTrabajo("R3", 2, "350000000000003", mar.atTime(11, 0), "lcdi13", null), false)));
        var v = s.vistaTecnicos();
        assertEquals(List.of(1), v.filas().stream().map(VistaTecnicos.FilaTecnico::idTec).toList());
        assertEquals(List.of(2), v.apoyo().stream().map(VistaTecnicos.FilaApoyo::idTec).toList());
        assertEquals(16.0, v.media(), 1e-9);
        var p = v.produccion();
        assertEquals(1.0, p.puntos(), 1e-9);            // la batería de las 10:00
        assertEquals(1, p.telefonos());
        assertEquals(1.0, p.puntosExtra(), 1e-9);       // la de las 20:30
        assertEquals(1, p.telefonosExtra());
        assertEquals(1.5, p.puntosApoyo(), 1e-9);       // la pantalla del apoyo
        assertEquals(1, p.telefonosApoyo());
        assertEquals(1.0 / 11, v.taller().esteMes(), 1e-9);   // del 1 al 15/12, 11 días laborables; sin extra ni apoyo
        var ap = v.apoyo().get(0);
        assertEquals(1.5, ap.puntosMes(), 1e-9);
        assertEquals(1, ap.telefonosMes());
        assertEquals(1.5, ap.puntosSemana(), 1e-9);
        assertEquals(0, ap.telefonosMesAnterior());
    }

    @Test void unTelefonoConLineasEnHorarioYFueraCuentaEnHorario() {
        LocalDate mar = LocalDate.of(2026, 12, 15);
        when(dao.filas(any(), any())).thenReturn(List.of(
                new RendimientoDAO.Fila(new FilaTrabajo("R1", 1, A, mar.atTime(10, 0), "bati13", null), false),
                new RendimientoDAO.Fila(new FilaTrabajo("R2", 1, A, mar.atTime(20, 30), "lcdi13", null), false)));
        var p = s.vistaTecnicos().produccion();
        assertEquals(1, p.telefonos());
        assertEquals(0, p.telefonosExtra());
        assertTrue(p.puntosExtra() > 0);
    }
```

En `RendimientoRitmoTest`, `RendimientoCambiosTest`, `RendimientoControllerTest`, `RendimientoDAOTest` y `CargaTecnicosControllerTest`:
- los papeles en texto pasan a `"TALLER"` y `"APOYO"`;
- el `VistaTecnicos` de ejemplo del controlador se construye con el record nuevo.

Para encontrarlos: `grep -rn "REPARACION\|CRISTAL\|POSVENTA\|NO_CUENTA\|Grupo(" src/test/java/com/reparaciones/servidor/{rendimiento,administracion} src/test/java/com/reparaciones/servidor/controller/CargaTecnicosControllerTest.java`.
Los `"REPARACION"` de `nsys/` y `pedidos/` son de otras cosas y no se tocan.

En `PapelEstadisticaTest`, los papeles pasan a `TALLER` y `APOYO`, y se añade:

```java
    @Test void posventaYaNoEsUnGrupo() {
        when(dao.estado(11)).thenReturn(Optional.of(new UsuariosDAO.Estado(11, "Persona A", Set.of(Rol.TECNICO), true, 21)));
        var e = assertThrows(ResponseStatusException.class,
                () -> ctl.cambiarPapel(11, new UsuariosController.PapelRequest("POSVENTA"), admin));
        assertEquals(422, e.getStatusCode().value());
        assertEquals("Grupo no válido.", e.getReason());
        verify(dao, never()).cambiarPapel(anyInt(), any());
    }
```

- [ ] **Step 4: `VistaTecnicos` y `RendimientoService`**

`ren/VistaTecnicos.java`: se cambia el record de fuera y se quita `Grupo`. Los demás records se dejan igual.

```java
/** Pestaña «Técnicos» (spec §12.2, cambios del 18/12): un solo equipo (grupo Taller), con su media y su mejor, y el apoyo
 *  aparte, solo con teléfonos y puntos. Todo hasta ayer. */
public record VistaTecnicos(LocalDate hasta, Taller taller, Produccion produccion,
                            @Schema(nullable = true) Double media, @Schema(nullable = true) Double mejor,
                            List<FilaTecnico> filas, Equipo equipo, List<FilaApoyo> apoyo) {

    /** Lo que genera el taller este mes (hasta ayer): en horario laboral, en horas extra y del apoyo, cada cosa aparte.
     *  Teléfonos: reparaciones distintas (técnico + reparación); si una tiene líneas en horario y fuera, cuenta en horario. */
    public record Produccion(double puntos, int telefonos, double puntosExtra, int telefonosExtra,
                             double puntosApoyo, int telefonosApoyo) {}

    /** Una fila de la sección «Apoyo»: todo lo suyo (en horario o no), sin nivel, objetivo ni colores. */
    public record FilaApoyo(int idTec, String nombre, double puntosMes, int telefonosMes,
                            double puntosMesAnterior, int telefonosMesAnterior,
                            double puntosSemana, int telefonosSemana,
                            double puntosSemanaAnterior, int telefonosSemanaAnterior) {}
    // Taller, Equipo, FilaTecnico y PorCategoria: igual que antes
}
```

`ren/RendimientoService.java`:
- `papeles()`: por defecto `Papel.TALLER.name()`.
- `calibrar()`: el filtro de técnicos pasa a `.filter(e -> e.getValue().cuentaEnEquipo())`.
- `ritmo(...)`: el papel por defecto pasa a `Papel.TALLER.name()`.
- `vistaTecnicos()`: el bucle por grupos se sustituye por una sola lista y el apoyo aparte. Lo que cambia, desde
  `List<VistaTecnicos.Grupo> grupos` hasta el `new VistaTecnicos(...)`:

```java
        // apoyo: también los inactivos, porque su trabajo pasado sigue fuera de la línea «Taller»
        Set<Integer> apoyo = dao.papeles().entrySet().stream().filter(e -> Papel.APOYO.name().equals(e.getValue()))
                .map(Map.Entry::getKey).collect(Collectors.toSet());
        Predicate<Evento> delEquipo = e -> !apoyo.contains(e.idTec());
        java.text.Collator orden = java.text.Collator.getInstance(new Locale("es"));
        List<VistaTecnicos.FilaTecnico> filas = new ArrayList<>();
        List<VistaTecnicos.FilaApoyo> filasApoyo = new ArrayList<>();
        for (Tecnico t : tecnicos) {
            int id = t.getIdTec();
            if (pap.get(id) == Papel.APOYO) {
                Predicate<Evento> suyo = e -> e.idTec() == id;
                filasApoyo.add(new VistaTecnicos.FilaApoyo(id, t.getNombre(),
                        puntos(ev, suyo, iniMes, ayer), telefonos(ev, suyo, iniMes, ayer).size(),
                        puntos(ev, suyo, iniMesAnt, iniMes.minusDays(1)), telefonos(ev, suyo, iniMesAnt, iniMes.minusDays(1)).size(),
                        puntos(ev, suyo, iniSem, ayer), telefonos(ev, suyo, iniSem, ayer).size(),
                        puntos(ev, suyo, iniSemAnt, iniSem.minusDays(1)), telefonos(ev, suyo, iniSemAnt, iniSem.minusDays(1)).size()));
                continue;
            }
            RendimientoDAO.NivelGuardado n = niv.get(id);
            filas.add(new VistaTecnicos.FilaTecnico(/* igual que antes */));
        }
        filas.sort(Comparator.comparing(VistaTecnicos.FilaTecnico::nombre, orden));
        filasApoyo.sort(Comparator.comparing(VistaTecnicos.FilaApoyo::nombre, orden));
        List<VistaTecnicos.FilaTecnico> cuentan = cuentanEnEquipo(filas, p.minEquipo());
        Double media = media(cuentan.stream().map(f -> (Double) f.nivel()).toList());
        Double mejor = cuentan.stream().map(VistaTecnicos.FilaTecnico::nivel).max(Double::compare).orElse(null);
        List<Evento> evEquipo = ev.stream().filter(delEquipo).toList();
        VistaTecnicos.Taller taller = new VistaTecnicos.Taller(
                porDiaLaborable(evEquipo, iniMes, ayer, fest), porDiaLaborable(evEquipo, iniMesAnt, iniMes.minusDays(1), fest),
                porDiaLaborable(evEquipo, iniSem, ayer, fest), porDiaLaborable(evEquipo, iniSemAnt, iniSem.minusDays(1), fest));
        Set<String> telHorario = telefonos(ev, delEquipo.and(e -> !e.extra()), iniMes, ayer);
        Set<String> telExtra = new HashSet<>(telefonos(ev, delEquipo.and(Evento::extra), iniMes, ayer));
        telExtra.removeAll(telHorario);
        Predicate<Evento> deApoyo = e -> apoyo.contains(e.idTec());
        VistaTecnicos.Produccion produccion = new VistaTecnicos.Produccion(
                puntos(ev, delEquipo.and(e -> !e.extra()), iniMes, ayer), telHorario.size(),
                puntos(ev, delEquipo.and(Evento::extra), iniMes, ayer), telExtra.size(),
                puntos(ev, deApoyo, iniMes, ayer), telefonos(ev, deApoyo, iniMes, ayer).size());
        VistaTecnicos out = new VistaTecnicos(ayer, taller, produccion, media, mejor, filas, equipo(filas, p.minEquipo()), filasApoyo);
```

Las dos ayudas nuevas, junto a `porDiaLaborable`:

```java
    /** Puntos de los eventos que pasan el filtro entre dos días (incluidos); 0 si el periodo está vacío. */
    static double puntos(List<Evento> ev, Predicate<Evento> filtro, LocalDate desde, LocalDate hasta) {
        double s = 0;
        for (Evento e : ev) if (filtro.test(e) && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta)) s += e.puntos();
        return s;
    }

    /** Teléfonos (reparaciones distintas: técnico + reparación) de los eventos que pasan el filtro entre dos días. */
    static Set<String> telefonos(List<Evento> ev, Predicate<Evento> filtro, LocalDate desde, LocalDate hasta) {
        Set<String> out = new HashSet<>();
        for (Evento e : ev)
            if (filtro.test(e) && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta))
                out.add(e.idTec() + "|" + (e.repTec() != null ? e.repTec() : e.imei() + "|" + e.dia()));
        return out;
    }
```

`porDiaLaborable` no cambia: recibe ya los eventos sin el apoyo.

`UsuarioVista`: `allowableValues = {"TALLER", "APOYO"}`.

Run: `mvn -q test -Dtest='NivelesTest,RendimientoServiceTest,RendimientoRitmoTest,RendimientoCambiosTest,RendimientoControllerTest,RendimientoDAOTest,PapelEstadisticaTest,CargaTecnicosControllerTest' 2>&1 | tail -30`
Expected: verde.

- [ ] **Step 5: Migración y `crear_bd.sql`**

`sql/migracion-carga-puntos.sql`:
- La columna pasa a:

```sql
ALTER TABLE Tecnico ADD COLUMN PAPEL_ESTADISTICA
    ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER' AFTER ES_GLASS;
-- Todos empiezan en Taller; el apoyo se marca a mano en Gestión › Usuarios (spec §9.3, Imad 18/12).
```

- Se borra el `UPDATE Tecnico SET PAPEL_ESTADISTICA = CASE ...`.
- En la vista previa se borra `SELECT ES_ESTADISTICA, ES_GLASS, COUNT(*) ...`: ya no se usa para rellenar.
- En la comprobación, `SELECT PAPEL_ESTADISTICA, COUNT(*) ...` lleva el comentario `-- todos TALLER`.

`sql/crear_bd.sql`, línea 81: `PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER',`.

Run:
```bash
grep -rn "REPARACION','CRISTAL\|NO_CUENTA" sql src/main
mvn -q test 2>&1 | tail -15
```
Expected: el grep no encuentra nada, y la suite entera en verde. Si alguna prueba lee `crear_bd.sql`, también.

- [ ] **Step 6: Commit**

```bash
git add -A src sql
git commit -m "feat(rendimiento): un solo equipo y grupos Taller y Apoyo; el apoyo cuenta aparte, como las horas extra"
```

---

### Task 23: Días que no viene: tabla, API, acceso de RENDIMIENTO y se quita sola (servidor)

**Cambia código de:**
- Tarea 1: migración y `crear_bd.sql`.
- Tarea 14 y la 1.11.0: `UsuariosController`, `UsuarioVista`, `HorarioController`.
- Formulario y pulidos (anteriores a esta versión): `GuardadoReparacion`, `ReparacionDAO.completarPulido*` y `PulidoController`.

**Files:**
- Create:
  - `src/main/java/com/reparaciones/servidor/dao/AusenciaDAO.java`
  - `src/main/java/com/reparaciones/servidor/administracion/Ausencias.java`
  - `src/main/java/com/reparaciones/servidor/administracion/AusenciaController.java`
  - `src/main/java/com/reparaciones/servidor/service/AusenciaAlRegistrar.java`
- Modify:
  - `sql/migracion-carga-puntos.sql`, `sql/crear_bd.sql`
  - `administracion/UsuariosController.java`, `administracion/UsuarioVista.java`, `administracion/UsuariosDAO.java` (el `new UsuarioVista`)
  - `administracion/HorarioController.java`
  - `service/GuardadoReparacion.java`, `dao/ReparacionDAO.java`, `controller/PulidoController.java`
- Test:
  - Create: `administracion/AusenciasTest.java`, `administracion/AusenciaControllerTest.java`, `administracion/UsuariosRendimientoTest.java`, `service/AusenciaAlRegistrarTest.java`
  - Modify: `service/GuardadoReparacionTest.java`, `service/GuardadoReparacionTransaccionTest.java`, `administracion/PapelEstadisticaTest.java`, `administracion/HorarioControllerTest.java`, `controller/FiltroTecnicoControllersTest.java`, y todas las clases `@SpringBootTest` (ver la regla de arriba)

**Interfaces:**
- Consumes: `HorarioDAO.periodos(idTec)` y `todos()` (1.11.0), `CalendarioLaboral.festivos()` y `esLaborable`, `RendimientoService.hoy()` y `rehacerMes`, `LogDAO.insertar` y `insertarIntento`.
- Produces:
  - Tabla `Ausencia (ID_TEC, FECHA)`.
  - `AusenciaDAO`:
    - `Set<LocalDate> deTecnico(int idTec, LocalDate desde, LocalDate hasta)`
    - `Map<Integer, Set<LocalDate>> entre(LocalDate desde, LocalDate hasta)`
    - `Set<Integer> ausentesEl(LocalDate dia)`
    - `void cambiar(int idTec, Collection<LocalDate> marcar, Collection<LocalDate> quitar, int idUsu)`
    - `boolean quitarUno(int idTec, LocalDate dia)`
    - `Map<LocalDate, LocalTime> trabajados(int idTec, LocalDate desde, LocalDate hasta)`
    - `String nombre(int idTec)`
  - `Ausencias` (puro):
    - `record Tramo(LocalDate desde, LocalDate hasta, int dias)`
    - `record DiaTrabajado(LocalDate fecha, String primera)`
    - `record Calendario(List<LocalDate> ausencias, List<DiaTrabajado> trabajados, List<LocalDate> festivos, List<LocalDate> sinHorario, List<Tramo> tramos, int desdeHoy)`
    - `record Cambio(List<LocalDate> marcar, List<LocalDate> quitar)`
    - `Predicate<LocalDate> laborable(Periodos, Set<LocalDate>)`
    - `List<Tramo> tramos(Collection<LocalDate>, Predicate<LocalDate>)`
    - `Tramo proximo(List<Tramo>, LocalDate hoy)`
    - `String texto(List<Tramo>)`
  - API:
    - `GET /api/usuarios/{idUsu}/ausencias?desde&hasta` → `Ausencias.Calendario`
    - `PUT /api/usuarios/{idUsu}/ausencias` con `Ausencias.Cambio` → 204
    - las dos para ADMIN y RENDIMIENTO
  - `GET /api/usuarios` y `/api/usuarios/{idUsu}/horario…` abiertos a RENDIMIENTO.
  - `UsuarioVista` gana, al final, `boolean ausenteHoy, @Schema(nullable = true) LocalDate ausenciaDesde, @Schema(nullable = true) LocalDate ausenciaHasta`.
  - `AusenciaAlRegistrar.alRegistrar(int idTec)`.
  - `GuardadoReparacion(ReparacionDAO, TallerReparaciones, AusenciaAlRegistrar)` y `GuardadoReparacion.completarPulidos(List<String> ids)`.
  - `ReparacionDAO.completarPulido` devuelve `int` (el ID_TEC) y `completarPulidoLote` devuelve `Set<Integer>`.
  - Acción de Log `AUSENCIA`.

- [ ] **Step 1: Tabla**

Al final de la migración de `sql/migracion-carga-puntos.sql`, antes de la comprobación:

```sql
-- Días enteros que no viene un técnico (spec §17). Se marcan a mano en Gestión › Usuarios › ⏱.
CREATE TABLE Ausencia (
    ID_TEC     INT      NOT NULL,
    FECHA      DATE     NOT NULL,
    CREADO_POR INT      NULL,                              -- ID_USU de quien lo marcó
    CREADO_AT  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_ausencia_fecha (FECHA),
    CONSTRAINT FK_AUSENCIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
```

En la comprobación: `SELECT COUNT(*) AS AUSENCIAS FROM Ausencia;  -- 0`. El mismo `CREATE TABLE` va en `sql/crear_bd.sql`, después
de `Objetivo_mes`.

- [ ] **Step 2: Pruebas de `Ausencias` que fallan**

`src/test/java/com/reparaciones/servidor/administracion/AusenciasTest.java`:

```java
package com.reparaciones.servidor.administracion;

import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.util.List;
import java.util.Set;
import java.util.function.Predicate;

import static org.junit.jupiter.api.Assertions.*;

/** Días que no viene: tramos y textos (spec 2026-12-17-carga-por-puntos §17). */
class AusenciasTest {

    static LocalDate d(int a, int m, int dia) { return LocalDate.of(a, m, dia); }
    static final Set<LocalDate> FESTIVOS = Set.of(d(2026, 12, 25), d(2027, 1, 1));
    static final Predicate<LocalDate> TALLER = x -> x.getDayOfWeek().getValue() <= 5 && !FESTIVOS.contains(x);

    @Test void lasNavidadesSonUnSoloTramoDeNueveDias() {
        var dias = List.of(d(2026, 12, 22), d(2026, 12, 23), d(2026, 12, 24), d(2026, 12, 28), d(2026, 12, 29),
                d(2026, 12, 30), d(2026, 12, 31), d(2027, 1, 4), d(2027, 1, 5));
        var t = Ausencias.tramos(dias, TALLER);
        assertEquals(List.of(new Ausencias.Tramo(d(2026, 12, 22), d(2027, 1, 5), 9)), t);
        assertEquals("del 22/12 al 05/01 (9 días)", Ausencias.texto(t));
    }

    @Test void unDiaLaborableSinMarcarCortaElTramo() {
        var t = Ausencias.tramos(List.of(d(2026, 12, 15), d(2026, 12, 10), d(2026, 12, 11)), TALLER);
        assertEquals(2, t.size());
        assertEquals("del 10/12 al 11/12 (2 días), el 15/12", Ausencias.texto(t));
    }

    @Test void conSuHorarioDeLunesAJuevesElJuevesYElLunesVanJuntos() {
        Predicate<LocalDate> lunAJue = x -> x.getDayOfWeek().getValue() <= 4;
        var t = Ausencias.tramos(List.of(d(2026, 12, 17), d(2026, 12, 21)), lunAJue);
        assertEquals(List.of(new Ausencias.Tramo(d(2026, 12, 17), d(2026, 12, 21), 2)), t);
    }

    @Test void elProximoEsElDeHoyOElSiguiente() {
        var t = Ausencias.tramos(List.of(d(2026, 12, 10), d(2026, 12, 22), d(2026, 12, 23)), TALLER);
        assertEquals(d(2026, 12, 22), Ausencias.proximo(t, d(2026, 12, 18)).desde());
        assertEquals(d(2026, 12, 22), Ausencias.proximo(t, d(2026, 12, 23)).desde());
        assertNull(Ausencias.proximo(t, d(2026, 12, 24)));
    }
}
```

Run: `mvn -q test -Dtest=AusenciasTest 2>&1 | tail -20`
Expected: no compila (`Ausencias` no existe).

- [ ] **Step 3: `Ausencias` y `AusenciaDAO`**

`administracion/Ausencias.java`:

```java
package com.reparaciones.servidor.administracion;

import com.reparaciones.servidor.pedidos.CalendarioLaboral;
import com.reparaciones.servidor.util.Periodos;
import io.swagger.v3.oas.annotations.media.Schema;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.function.Predicate;

/** Días que no viene (spec 2026-12-17-carga-por-puntos §17): tramos, textos y lo que viaja por la API. Puro. */
public final class Ausencias {

    private Ausencias() {}

    static final DateTimeFormatter DM = DateTimeFormatter.ofPattern("dd/MM");

    /** Días marcados seguidos: entre uno y el siguiente solo hay días que no trabaja. */
    public record Tramo(LocalDate desde, LocalDate hasta, int dias) {}

    /** Un día con trabajo: la hora (Madrid) de su primera línea, «9:15». */
    public record DiaTrabajado(LocalDate fecha, String primera) {}

    /** Lo que pinta el calendario de un rango. tramos y desdeHoy no dependen del rango: tramos desde 90 días atrás (la lista
     *  «Días marcados») y desdeHoy = días marcados de hoy en adelante (el número del interruptor). sinHorario incluye los
     *  fines de semana. */
    public record Calendario(List<LocalDate> ausencias, List<DiaTrabajado> trabajados, List<LocalDate> festivos,
                             List<LocalDate> sinHorario, List<Tramo> tramos, int desdeHoy) {}

    /** Cuerpo del PUT: días a marcar y a quitar. */
    public record Cambio(@Schema(nullable = true) List<LocalDate> marcar, @Schema(nullable = true) List<LocalDate> quitar) {}

    /** ¿Trabaja ese día? De lunes a viernes, no festivo, y con franja en su horario de esa fecha (1.11.x). */
    public static Predicate<LocalDate> laborable(Periodos periodos, Set<LocalDate> festivos) {
        return d -> CalendarioLaboral.esLaborable(d, festivos) && periodos.en(d).franjaDe(d.getDayOfWeek()) != null;
    }

    public static List<Tramo> tramos(Collection<LocalDate> dias, Predicate<LocalDate> laborable) {
        List<LocalDate> s = new ArrayList<>(new TreeSet<>(dias));
        List<Tramo> out = new ArrayList<>();
        int i = 0;
        while (i < s.size()) {
            int j = i;
            while (j + 1 < s.size() && soloNoLaborables(s.get(j), s.get(j + 1), laborable)) j++;
            out.add(new Tramo(s.get(i), s.get(j), j - i + 1));
            i = j + 1;
        }
        return out;
    }

    private static boolean soloNoLaborables(LocalDate a, LocalDate b, Predicate<LocalDate> laborable) {
        for (LocalDate d = a.plusDays(1); d.isBefore(b); d = d.plusDays(1)) if (laborable.test(d)) return false;
        return true;
    }

    /** El tramo que incluye hoy o el siguiente; null si no hay ninguno. */
    public static Tramo proximo(List<Tramo> tramos, LocalDate hoy) {
        return tramos.stream().filter(t -> !t.hasta().isBefore(hoy)).findFirst().orElse(null);
    }

    /** «el 15/12», «del 22/12 al 05/01 (9 días)», separados por «, ». Para el Log. */
    public static String texto(List<Tramo> tramos) {
        StringJoiner j = new StringJoiner(", ");
        for (Tramo t : tramos)
            j.add(t.dias() == 1 && t.desde().equals(t.hasta()) ? "el " + t.desde().format(DM)
                    : "del " + t.desde().format(DM) + " al " + t.hasta().format(DM) + " (" + t.dias() + " días)");
        return j.toString();
    }
}
```

`dao/AusenciaDAO.java`. Las fechas de `Ausencia` son `DATE` y no tienen zona. `FECHA_FIN` de `Reparacion` va en UTC y se pasa a Madrid.

```java
package com.reparaciones.servidor.dao;

import com.reparaciones.servidor.util.Jornada;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.sql.Date;
import java.sql.Timestamp;
import java.time.*;
import java.util.*;

/** Tabla Ausencia: días enteros que no viene un técnico (spec 2026-12-17-carga-por-puntos §17). */
@Repository
public class AusenciaDAO {

    private final JdbcTemplate jdbc;

    public AusenciaDAO(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    private static Timestamp inicio(LocalDate dia) {
        return Timestamp.from(dia.atStartOfDay(Jornada.MADRID).toInstant());
    }

    public Set<LocalDate> deTecnico(int idTec, LocalDate desde, LocalDate hasta) {
        return new TreeSet<>(jdbc.query("SELECT FECHA FROM Ausencia WHERE ID_TEC = ? AND FECHA BETWEEN ? AND ?",
                (rs, i) -> rs.getDate(1).toLocalDate(), idTec, Date.valueOf(desde), Date.valueOf(hasta)));
    }

    public Map<Integer, Set<LocalDate>> entre(LocalDate desde, LocalDate hasta) {
        Map<Integer, Set<LocalDate>> out = new HashMap<>();
        jdbc.query("SELECT ID_TEC, FECHA FROM Ausencia WHERE FECHA BETWEEN ? AND ?",
                rs -> { out.computeIfAbsent(rs.getInt(1), k -> new TreeSet<>()).add(rs.getDate(2).toLocalDate()); },
                Date.valueOf(desde), Date.valueOf(hasta));
        return out;
    }

    public Set<Integer> ausentesEl(LocalDate dia) {
        return new HashSet<>(jdbc.queryForList("SELECT ID_TEC FROM Ausencia WHERE FECHA = ?", Integer.class, Date.valueOf(dia)));
    }

    @Transactional
    public void cambiar(int idTec, Collection<LocalDate> marcar, Collection<LocalDate> quitar, int idUsu) {
        for (LocalDate d : marcar)
            jdbc.update("INSERT IGNORE INTO Ausencia (ID_TEC, FECHA, CREADO_POR) VALUES (?, ?, ?)", idTec, Date.valueOf(d), idUsu);
        for (LocalDate d : quitar)
            jdbc.update("DELETE FROM Ausencia WHERE ID_TEC = ? AND FECHA = ?", idTec, Date.valueOf(d));
    }

    /** Quita la marca de un día. true si la había. */
    public boolean quitarUno(int idTec, LocalDate dia) {
        return jdbc.update("DELETE FROM Ausencia WHERE ID_TEC = ? AND FECHA = ?", idTec, Date.valueOf(dia)) > 0;
    }

    /** Días con trabajo (una reparación, glass o pulido terminado a su nombre) y la hora de Madrid de la primera línea. */
    public Map<LocalDate, LocalTime> trabajados(int idTec, LocalDate desde, LocalDate hasta) {
        Map<LocalDate, LocalTime> out = new TreeMap<>();
        jdbc.query("SELECT FECHA_FIN FROM Reparacion WHERE ID_TEC = ?"
                        + " AND (ID_REP LIKE 'R%' OR ID_REP LIKE 'G%' OR ID_REP LIKE 'P%') AND FECHA_FIN >= ? AND FECHA_FIN < ?",
                rs -> {
                    LocalDateTime t = Jornada.aMadrid(rs.getTimestamp(1)).toLocalDateTime();
                    out.merge(t.toLocalDate(), t.toLocalTime(), (a, b) -> a.isBefore(b) ? a : b);
                }, idTec, inicio(desde), inicio(hasta.plusDays(1)));
        return out;
    }

    public String nombre(int idTec) {
        List<String> n = jdbc.queryForList("SELECT NOMBRE FROM Tecnico WHERE ID_TEC = ?", String.class, idTec);
        return n.isEmpty() ? "Técnico " + idTec : n.get(0);
    }
}
```

`Reparacion` tiene índice por `ID_TEC` y por `FECHA_FIN` (comprobarlo con `grep -n "INDEX\|KEY" sql/crear_bd.sql | grep -i reparacion`).
La consulta recorre como mucho 62 días de un técnico.

Run: `mvn -q test -Dtest=AusenciasTest 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 4: Pruebas del controlador que fallan**

`src/test/java/com/reparaciones/servidor/administracion/AusenciaControllerTest.java`. El esqueleto es el de `HorarioControllerTest`:
`@SpringBootTest`, `@AutoConfigureMockMvc`, `@Import(UsuariosOperativosTestConfig.class)`, las mismas propiedades y `token(roles)`.

```java
    @MockBean UsuariosDAO usuariosDao;
    @MockBean HorarioDAO horarioDao;
    @MockBean AusenciaDAO ausenciaDao;
    @MockBean CalendarioLaboral calendario;
    @MockBean LogDAO logDao;
    @MockBean RendimientoService rendimiento;

    static final LocalDate HOY = LocalDate.of(2026, 12, 18);   // viernes

    @BeforeEach void montar() {
        when(rendimiento.hoy()).thenReturn(HOY);
        when(calendario.festivos()).thenReturn(Set.of(LocalDate.of(2026, 12, 25), LocalDate.of(2027, 1, 1)));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of()));
        when(usuariosDao.estado(5)).thenReturn(Optional.of(new UsuariosDAO.Estado(5, "Técnico A", Set.of(Rol.TECNICO), true, 21)));
    }

    private String rendimiento() { return token(Set.of(Rol.RENDIMIENTO)); }

    @Test void tecnicoYLogisticaNoEntran() throws Exception {
        for (String t : List.of(token(Set.of(Rol.TECNICO)), token(Set.of(Rol.LOGISTICA)))) {
            mvc.perform(get("/api/usuarios/5/ausencias?desde=2026-12-01&hasta=2026-12-31").header("Authorization", t))
                    .andExpect(status().isForbidden());
            mvc.perform(put("/api/usuarios/5/ausencias").header("Authorization", t).contentType(MediaType.APPLICATION_JSON)
                    .content("{\"marcar\":[\"2026-12-22\"],\"quitar\":[]}")).andExpect(status().isForbidden());
        }
        verifyNoInteractions(ausenciaDao);
    }

    @Test void elCalendarioTraeLoMarcadoLoTrabajadoYLoBloqueado() throws Exception {
        when(ausenciaDao.deTecnico(eq(21), any(), any())).thenReturn(Set.of(LocalDate.of(2026, 12, 10), LocalDate.of(2026, 12, 22)));
        when(ausenciaDao.trabajados(eq(21), any(), any())).thenReturn(Map.of(LocalDate.of(2026, 12, 17), LocalTime.of(9, 15)));
        mvc.perform(get("/api/usuarios/5/ausencias?desde=2026-12-01&hasta=2026-12-31").header("Authorization", rendimiento()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.ausencias", contains("2026-12-10", "2026-12-22")))
                .andExpect(jsonPath("$.trabajados[0].fecha").value("2026-12-17"))
                .andExpect(jsonPath("$.trabajados[0].primera").value("9:15"))
                .andExpect(jsonPath("$.festivos", contains("2026-12-25")))
                .andExpect(jsonPath("$.sinHorario", hasItem("2026-12-19")))      // sábado
                .andExpect(jsonPath("$.desdeHoy").value(1))
                .andExpect(jsonPath("$.tramos.length()").value(2));
    }

    @Test void masDe62DiasEs422() throws Exception {
        var r = mvc.perform(get("/api/usuarios/5/ausencias?desde=2026-12-01&hasta=2027-02-15").header("Authorization", rendimiento()))
                .andExpect(status().isUnprocessableEntity()).andReturn();
        assertEquals("Rango de 1 a 62 días.", ((ResponseStatusException) r.getResolvedException()).getReason());
    }

    @Test void unFestivoUnFinDeSemanaOUnDiaConTrabajoNoSeMarcan() throws Exception {
        when(ausenciaDao.trabajados(eq(21), any(), any())).thenReturn(Map.of(LocalDate.of(2026, 12, 17), LocalTime.of(9, 15)));
        for (var caso : List.of(
                new String[]{"2026-12-25", "El 25/12 es festivo."},
                new String[]{"2026-12-19", "El 19/12 no trabaja según su horario."},
                new String[]{"2026-12-17", "Ya ha registrado una reparación el 17/12 a las 9:15: ese día sí vino."})) {
            var r = mvc.perform(put("/api/usuarios/5/ausencias").header("Authorization", rendimiento())
                            .contentType(MediaType.APPLICATION_JSON).content("{\"marcar\":[\"" + caso[0] + "\"],\"quitar\":[]}"))
                    .andExpect(status().isUnprocessableEntity()).andReturn();
            assertEquals(caso[1], ((ResponseStatusException) r.getResolvedException()).getReason());
        }
        verify(ausenciaDao, never()).cambiar(anyInt(), any(), any(), anyInt());
    }

    @Test void marcaYQuitaSoloLoQueCambiaLoApuntaYRehaceElMesSiTocaUnDiaPasado() throws Exception {
        when(ausenciaDao.deTecnico(eq(21), any(), any())).thenReturn(Set.of(LocalDate.of(2026, 12, 17), LocalDate.of(2026, 12, 22)));
        mvc.perform(put("/api/usuarios/5/ausencias").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                        .content("{\"marcar\":[\"2026-12-22\",\"2026-12-23\",\"2026-12-24\",\"2026-12-28\"],\"quitar\":[\"2026-12-17\",\"2026-12-21\"]}"))
                .andExpect(status().isNoContent());
        verify(ausenciaDao).cambiar(21, List.of(LocalDate.of(2026, 12, 23), LocalDate.of(2026, 12, 24), LocalDate.of(2026, 12, 28)),
                List.of(LocalDate.of(2026, 12, 17)), 1);
        verify(logDao).insertar(1, "AUSENCIA",
                "marcó que Técnico A no viene del 23/12 al 28/12 (3 días); quitó que Técnico A no viene el 17/12");
        verify(rendimiento).rehacerMes(YearMonth.of(2026, 12));
    }

    @Test void sinCambiosNoEscribeNada() throws Exception {
        when(ausenciaDao.deTecnico(eq(21), any(), any())).thenReturn(Set.of(LocalDate.of(2026, 12, 22)));
        mvc.perform(put("/api/usuarios/5/ausencias").header("Authorization", rendimiento()).contentType(MediaType.APPLICATION_JSON)
                .content("{\"marcar\":[\"2026-12-22\"],\"quitar\":[\"2026-12-23\"]}")).andExpect(status().isNoContent());
        verify(ausenciaDao, never()).cambiar(anyInt(), any(), any(), anyInt());
        verifyNoInteractions(logDao);
        verify(rendimiento, never()).rehacerMes(any());
    }

    @Test void sinTecnicoEs409() throws Exception {
        when(usuariosDao.estado(6)).thenReturn(Optional.of(new UsuariosDAO.Estado(6, "Persona B", Set.of(Rol.LOGISTICA), true, null)));
        mvc.perform(get("/api/usuarios/6/ausencias?desde=2026-12-01&hasta=2026-12-31").header("Authorization", rendimiento()))
                .andExpect(status().isConflict());
    }
```

`UsuarioPrincipal` lleva `idUsu = 1`, como en `HorarioControllerTest`. Los imports de Hamcrest (`contains`, `hasItem`) son los mismos que
usan las otras pruebas de MockMvc.

`HorarioControllerTest`, añadir:

```java
    @Test void rendimientoTambienVeYCambiaElHorario() throws Exception {
        tecnico(5, 21, Set.of(Rol.TECNICO));
        when(horarioDao.periodos(21)).thenReturn(new Periodos(List.of()));
        mvc.perform(get("/api/usuarios/5/horario").header("Authorization", token(Set.of(Rol.RENDIMIENTO)))).andExpect(status().isOk());
    }
```

`src/test/java/com/reparaciones/servidor/administracion/UsuariosRendimientoTest.java`, con el mismo esqueleto y los mismos
`@MockBean` (más `UsuarioDAO`, `ReparacionDAO` y `EstadoUsuarioService` si el contexto los pide):

```java
    @Test void rendimientoVeLaListaPeroNadaMas() throws Exception {
        when(usuariosDao.listar()).thenReturn(List.of());
        String t = token(Set.of(Rol.RENDIMIENTO));
        mvc.perform(get("/api/usuarios").header("Authorization", t)).andExpect(status().isOk());
        mvc.perform(put("/api/usuarios/5/roles").header("Authorization", t).contentType(MediaType.APPLICATION_JSON)
                .content("{\"roles\":[\"TECNICO\"]}")).andExpect(status().isForbidden());
        mvc.perform(put("/api/usuarios/5/papel-estadistica").header("Authorization", t).contentType(MediaType.APPLICATION_JSON)
                .content("{\"papel\":\"APOYO\"}")).andExpect(status().isForbidden());
        mvc.perform(put("/api/usuarios/5/desactivar").header("Authorization", t)).andExpect(status().isForbidden());
        mvc.perform(delete("/api/usuarios/5").header("Authorization", t)).andExpect(status().isForbidden());
    }

    @Test void laListaDiceQuienNoVieneHoyYSuProximoTramo() throws Exception {
        when(rendimiento.hoy()).thenReturn(LocalDate.of(2026, 12, 18));
        when(usuariosDao.listar()).thenReturn(List.of(/* dos técnicos inventados, idTec 21 y 22, con el constructor de UsuarioVista */));
        when(ausenciaDao.entre(any(), any())).thenReturn(Map.of(
                21, Set.of(LocalDate.of(2026, 12, 18)),
                22, Set.of(LocalDate.of(2026, 12, 22), LocalDate.of(2026, 12, 23))));
        mvc.perform(get("/api/usuarios").header("Authorization", token(Set.of(Rol.ADMIN))))
                .andExpect(jsonPath("$[0].ausenteHoy").value(true))
                .andExpect(jsonPath("$[1].ausenteHoy").value(false))
                .andExpect(jsonPath("$[1].ausenciaDesde").value("2026-12-22"))
                .andExpect(jsonPath("$[1].ausenciaHasta").value("2026-12-23"));
    }

    @Test void siFallanLasAusenciasLaListaSaleIgual() throws Exception {
        when(usuariosDao.listar()).thenReturn(List.of(/* un técnico */));
        when(ausenciaDao.entre(any(), any())).thenThrow(new RuntimeException("sin base"));
        mvc.perform(get("/api/usuarios").header("Authorization", token(Set.of(Rol.ADMIN))))
                .andExpect(status().isOk()).andExpect(jsonPath("$[0].ausenteHoy").value(false));
    }
```

Las rutas de roles, activar y borrar se copian tal cual de `UsuariosController`: comprobarlas antes de escribir la prueba.

Run: `mvn -q test -Dtest='AusenciaControllerTest,HorarioControllerTest,UsuariosRendimientoTest' 2>&1 | tail -30`
Expected: no compila (`AusenciaController` no existe).

- [ ] **Step 5: `AusenciaController`, Usuarios y Horario**

`administracion/AusenciaController.java`:

```java
@RestController
@RequestMapping("/api/usuarios/{idUsu}/ausencias")
@PreAuthorize("hasAnyRole('ADMIN','RENDIMIENTO')")
public class AusenciaController {

    private static final Logger log = LoggerFactory.getLogger(AusenciaController.class);
    static final String MSG_NO_TECNICO = "Solo los técnicos tienen días que no viene.";
    static final DateTimeFormatter HM = DateTimeFormatter.ofPattern("H:mm");
    static final int DIAS_ATRAS_TRAMOS = 90, MAX_DIAS_RANGO = 62, MAX_DIAS_CAMBIO = 366;

    // constructor con UsuariosDAO, HorarioDAO, AusenciaDAO, CalendarioLaboral, LogDAO y RendimientoService

    @GetMapping
    @ApiResponses({ @ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "404", content = @Content),
            @ApiResponse(responseCode = "409", content = @Content), @ApiResponse(responseCode = "422", content = @Content) })
    public Ausencias.Calendario leer(@PathVariable int idUsu,
                                     @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate desde,
                                     @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate hasta) {
        if (hasta.isBefore(desde) || desde.plusDays(MAX_DIAS_RANGO - 1).isBefore(hasta)) throw regla("Rango de 1 a 62 días.");
        int idTec = tecnico(exigir(idUsu));
        LocalDate hoy = rendimiento.hoy();
        Set<LocalDate> fest = calendario.festivos();
        Predicate<LocalDate> lab = Ausencias.laborable(horarioDao.periodos(idTec), fest);
        LocalDate ini = min(desde, hoy.minusDays(DIAS_ATRAS_TRAMOS)), fin = max(hasta, hoy.plusDays(MAX_DIAS_CAMBIO));
        Set<LocalDate> marcadas = ausenciaDao.deTecnico(idTec, ini, fin);
        List<LocalDate> enRango = marcadas.stream().filter(d -> !d.isBefore(desde) && !d.isAfter(hasta)).sorted().toList();
        List<Ausencias.Tramo> tramos = Ausencias.tramos(
                marcadas.stream().filter(d -> !d.isBefore(hoy.minusDays(DIAS_ATRAS_TRAMOS))).toList(), lab);
        List<Ausencias.DiaTrabajado> trab = hoy.isBefore(desde) ? List.of()
                : ausenciaDao.trabajados(idTec, desde, min(hasta, hoy)).entrySet().stream()
                        .map(e -> new Ausencias.DiaTrabajado(e.getKey(), e.getValue().format(HM))).toList();
        List<LocalDate> festivos = new ArrayList<>(), sinHorario = new ArrayList<>();
        for (LocalDate d = desde; !d.isAfter(hasta); d = d.plusDays(1)) {
            if (fest.contains(d)) festivos.add(d);
            else if (!lab.test(d)) sinHorario.add(d);
        }
        int desdeHoy = (int) marcadas.stream().filter(d -> !d.isBefore(hoy)).count();
        return new Ausencias.Calendario(enRango, trab, festivos, sinHorario, tramos, desdeHoy);
    }

    @PutMapping
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({ @ApiResponse(responseCode = "204", content = @Content), @ApiResponse(responseCode = "404", content = @Content),
            @ApiResponse(responseCode = "409", content = @Content), @ApiResponse(responseCode = "422", content = @Content) })
    public void cambiar(@PathVariable int idUsu, @RequestBody Ausencias.Cambio c, @AuthenticationPrincipal UsuarioPrincipal principal) {
        UsuariosDAO.Estado e = exigir(idUsu);
        int idTec = tecnico(e);
        List<LocalDate> marcar = c.marcar() == null ? List.of() : c.marcar();
        List<LocalDate> quitar = c.quitar() == null ? List.of() : c.quitar();
        if (marcar.contains(null) || quitar.contains(null)) throw regla("Falta una fecha.");
        for (LocalDate d : marcar) if (quitar.contains(d)) throw regla("El " + d.format(Ausencias.DM) + " está para marcar y para quitar.");
        LocalDate hoy = rendimiento.hoy();
        List<LocalDate> todas = Stream.concat(marcar.stream(), quitar.stream()).sorted().toList();
        if (todas.isEmpty()) return;
        if (todas.get(0).isBefore(hoy.minusDays(MAX_DIAS_CAMBIO)) || todas.get(todas.size() - 1).isAfter(hoy.plusDays(MAX_DIAS_CAMBIO)))
            throw regla("Solo se puede marcar hasta un año antes o después de hoy.");
        Set<LocalDate> fest = calendario.festivos();
        Predicate<LocalDate> lab = Ausencias.laborable(horarioDao.periodos(idTec), fest);
        List<LocalDate> aMarcar = marcar.stream().distinct().sorted().toList();
        for (LocalDate d : aMarcar) {
            if (fest.contains(d)) throw regla("El " + d.format(Ausencias.DM) + " es festivo.");
            if (!lab.test(d)) throw regla("El " + d.format(Ausencias.DM) + " no trabaja según su horario.");
        }
        if (!aMarcar.isEmpty()) {
            Map<LocalDate, LocalTime> trab = ausenciaDao.trabajados(idTec, aMarcar.get(0), aMarcar.get(aMarcar.size() - 1));
            for (LocalDate d : aMarcar)
                if (trab.containsKey(d)) throw regla("Ya ha registrado una reparación el " + d.format(Ausencias.DM)
                        + " a las " + trab.get(d).format(HM) + ": ese día sí vino.");
        }
        Set<LocalDate> ya = ausenciaDao.deTecnico(idTec, todas.get(0), todas.get(todas.size() - 1));
        List<LocalDate> nuevos = aMarcar.stream().filter(d -> !ya.contains(d)).toList();
        List<LocalDate> quitados = quitar.stream().distinct().filter(ya::contains).sorted().toList();
        if (nuevos.isEmpty() && quitados.isEmpty()) return;
        ausenciaDao.cambiar(idTec, nuevos, quitados, principal.getIdUsu());
        StringJoiner det = new StringJoiner("; ");
        if (!nuevos.isEmpty()) det.add("marcó que " + e.nombre() + " no viene " + Ausencias.texto(Ausencias.tramos(nuevos, lab)));
        if (!quitados.isEmpty()) det.add("quitó que " + e.nombre() + " no viene " + Ausencias.texto(Ausencias.tramos(quitados, lab)));
        logDao.insertar(principal.getIdUsu(), "AUSENCIA", det.toString());
        if (Stream.concat(nuevos.stream(), quitados.stream()).anyMatch(d -> d.isBefore(hoy))) {
            try {
                rendimiento.rehacerMes(YearMonth.from(hoy));   // un día pasado cambia jornadas (spec §7); también invalida la vista
            } catch (RuntimeException ex) {
                log.warn("Días que no viene: no se pudo rehacer el mes; lo hará la tarea de cada hora", ex);
            }
        }
    }
    // exigir(idUsu): 404 si no existe, como HorarioController.exigir; tecnico(e): 409 MSG_NO_TECNICO si e.idTec() == null;
    // regla(msg): 422; min y max de LocalDate.
}
```

En el `Ausencias.tramos(quitados, lab)` del Log, un día quitado que no es laborable (se dejó de trabajar ese día) sale suelto.
Está bien así.

Aunque `rehacerMes` tarda menos de 5 s (§11.3), va dentro de la petición. Es como el cambio de grupo de la Tarea 14.

`UsuarioVista`: se añaden al final `boolean ausenteHoy, @Schema(nullable = true) LocalDate ausenciaDesde,
@Schema(nullable = true) LocalDate ausenciaHasta` y este método:

```java
    public UsuarioVista conAusencia(boolean hoy, LocalDate desde, LocalDate hasta) {
        return new UsuarioVista(/* todos los campos de antes */, hoy, desde, hasta);
    }
```

`conHorario` copia también los tres campos. `UsuariosDAO.listar()` los construye con `false, null, null`. Hay que actualizar todo
`new UsuarioVista(` en las pruebas; para encontrarlos: `grep -rn "new UsuarioVista(" src`.

`UsuariosController`:
- El constructor gana, al final, `AusenciaDAO ausenciaDao, CalendarioLaboral calendario`. Se actualiza la construcción en
  `PapelEstadisticaTest` y en `UsuariosControllerTest` si lo construye a mano.
- `listar()` lleva `@PreAuthorize("hasAnyRole('ADMIN','RENDIMIENTO')")` en el método: así manda sobre el de la clase, que sigue siendo ADMIN.
- Después de `conHorario`, si el usuario tiene `idTec`:

```java
        LocalDate hoy = rendimiento.hoy();
        Map<Integer, Set<LocalDate>> aus;
        Set<LocalDate> fest;
        try {
            aus = ausenciaDao.entre(hoy, hoy.plusDays(AusenciaController.MAX_DIAS_CAMBIO));
            fest = aus.isEmpty() ? Set.of() : calendario.festivos();
        } catch (RuntimeException e) {
            log.warn("Usuarios: no se pudieron leer los días que no viene; la lista sale sin ellos", e);
            aus = Map.of();
            fest = Set.of();
        }
        // dentro del map de cada usuario, con su idTec y sus días d (si hay):
        //   Ausencias.Tramo t = Ausencias.proximo(Ausencias.tramos(d, Ausencias.laborable(periodos, fest)), hoy);
        //   u = u.conAusencia(d.contains(hoy), t == null ? null : t.desde(), t == null ? null : t.hasta());
```

Los `periodos` de cada técnico salen de `horarioDao.todos()`; si no tiene, `new Periodos(List.of())`. `listar()` ya lee los
horarios para `conHorario`: se reutiliza esa lectura.

`HorarioController`: la anotación de la clase pasa a `@PreAuthorize("hasAnyRole('ADMIN','RENDIMIENTO')")`. El log de
`CAMBIAR_HORARIO` y `BORRAR_HORARIO` ya apunta el usuario que lo hace.

Run: `mvn -q test -Dtest='AusenciaControllerTest,HorarioControllerTest,UsuariosRendimientoTest,PapelEstadisticaTest,UsuariosControllerTest,RolesUsuariosTest' 2>&1 | tail -30`
Expected: verde.

- [ ] **Step 6: Se quita sola al registrar (pruebas que fallan)**

`src/test/java/com/reparaciones/servidor/service/AusenciaAlRegistrarTest.java`:

```java
class AusenciaAlRegistrarTest {

    final AusenciaDAO dao = mock(AusenciaDAO.class);
    final LogDAO logDao = mock(LogDAO.class);
    final Clock reloj = Clock.fixed(LocalDate.of(2026, 12, 18).atTime(10, 42).atZone(Jornada.MADRID).toInstant(), Jornada.MADRID);
    final AusenciaAlRegistrar a = new AusenciaAlRegistrar(dao, logDao, reloj);

    @Test void siEstabaMarcadoHoyLoQuitaYLoApunta() {
        when(dao.quitarUno(21, LocalDate.of(2026, 12, 18))).thenReturn(true);
        when(dao.nombre(21)).thenReturn("Técnico A");
        a.alRegistrar(21);
        verify(logDao).insertarIntento("ERP", "AUSENCIA",
                "quitó que Técnico A no viene el 18/12: ha registrado una reparación a las 10:42");
    }

    @Test void siNoEstabaMarcadoNoApuntaNada() {
        a.alRegistrar(21);
        verify(dao).quitarUno(21, LocalDate.of(2026, 12, 18));
        verifyNoInteractions(logDao);
    }

    @Test void siFallaElLogElGuardadoSigue() {
        when(dao.quitarUno(anyInt(), any())).thenReturn(true);
        doThrow(new RuntimeException("sin log")).when(logDao).insertarIntento(any(), any(), any());
        assertDoesNotThrow(() -> a.alRegistrar(21));
    }
}
```

En `GuardadoReparacionTest`: el montaje pasa a `new GuardadoReparacion(dao, taller, ausencias)`, con
`final AusenciaAlRegistrar ausencias = mock(AusenciaAlRegistrar.class);`. Se añade:

```java
    @Test void terminarSuAsignacionQuitaLaMarcaDeHoy() {
        guardado.insertarCompleta(List.of(fila()), IMEI, 21, null, "A1", "NORMAL", 1);
        verify(ausencias).alRegistrar(21);
    }

    @Test void unaCorreccionSinAsignacionNoLaQuita() {
        guardado.insertarCompleta(List.of(fila()), IMEI, 21, null, null, "NORMAL", 1);
        verify(ausencias, never()).alRegistrar(anyInt());
    }

    @Test void guardarUnaFilaLaQuita() {
        when(dao.guardarFilaIndividual(any(), any(), anyInt(), any(), any())).thenReturn("R1");
        guardado.guardarFilaIndividual(List.of(fila()), IMEI, 21, null, "A1", 1);
        verify(ausencias).alRegistrar(21);
    }

    @Test void completarPulidosLaQuitaACadaTecnico() {
        when(dao.completarPulidoLote(List.of("AP1", "AP2"))).thenReturn(new LinkedHashSet<>(List.of(21, 22)));
        guardado.completarPulidos(List.of("AP1", "AP2"));
        verify(ausencias).alRegistrar(21);
        verify(ausencias).alRegistrar(22);
    }

    @Test void editarNoLaQuita() {
        // con el montaje que ya usan las pruebas de editarReparacion
        verify(ausencias, never()).alRegistrar(anyInt());
    }
```

`fila()` e `IMEI` son los ayudantes que ya tiene la prueba; si se llaman de otra forma, se usan esos.

Run: `mvn -q test -Dtest='AusenciaAlRegistrarTest,GuardadoReparacionTest' 2>&1 | tail -20`
Expected: no compila.

- [ ] **Step 7: `AusenciaAlRegistrar`, `GuardadoReparacion` y pulidos**

`service/AusenciaAlRegistrar.java`:

```java
/** Si un técnico registra trabajo en un día marcado como que no viene, la marca se quita en la misma transacción y va al Log
 *  (spec 2026-12-17-carga-por-puntos §17). Solo la de hoy: lo que se registra desde el formulario es de ahora. */
@Service
public class AusenciaAlRegistrar {

    private static final Logger log = LoggerFactory.getLogger(AusenciaAlRegistrar.class);
    private static final DateTimeFormatter DM = DateTimeFormatter.ofPattern("dd/MM"), HM = DateTimeFormatter.ofPattern("H:mm");

    private final AusenciaDAO dao;
    private final LogDAO logDao;
    private final Clock clock;

    @Autowired
    public AusenciaAlRegistrar(AusenciaDAO dao, LogDAO logDao) { this(dao, logDao, Clock.system(Jornada.MADRID)); }

    AusenciaAlRegistrar(AusenciaDAO dao, LogDAO logDao, Clock clock) { this.dao = dao; this.logDao = logDao; this.clock = clock; }

    @Transactional
    public void alRegistrar(int idTec) {
        LocalDateTime ahora = LocalDateTime.now(clock.withZone(Jornada.MADRID));
        if (!dao.quitarUno(idTec, ahora.toLocalDate())) return;
        try {
            logDao.insertarIntento(RendimientoService.ACTOR, "AUSENCIA", "quitó que " + dao.nombre(idTec) + " no viene el "
                    + ahora.format(DM) + ": ha registrado una reparación a las " + ahora.format(HM));
        } catch (RuntimeException e) {
            log.warn("Días que no viene: no se pudo apuntar en el Log que se quitó la marca de hoy", e);
        }
    }
}
```

`GuardadoReparacion`:
- El constructor gana `AusenciaAlRegistrar ausencias`.
- En `insertarCompleta`, después de `taller.aplicar(...)`: `if (idAsignacion != null) ausencias.alRegistrar(idTec);`. Sin
  asignación es la corrección de LOGISTICA (una edición) y no quita la marca (spec §17).
- En `guardarFilaIndividual`, antes del `return`: `ausencias.alRegistrar(idTec);`.
- Método nuevo:

```java
    /** «Completar» de Pulidos: cierra los pulidos y quita la marca de hoy de cada técnico (spec §17). */
    @Transactional
    public void completarPulidos(List<String> ids) {
        for (int idTec : dao.completarPulidoLote(ids)) ausencias.alRegistrar(idTec);
    }
```

`ReparacionDAO`:
- `completarPulido` devuelve `((Number) row.get("ID_TEC")).intValue()`.
- `completarPulidoLote` devuelve los técnicos en orden:

```java
    @Transactional
    public Set<Integer> completarPulidoLote(List<String> ids) {
        Set<Integer> tecs = new LinkedHashSet<>();
        for (String idAP : ids) tecs.add(completarPulido(idAP));
        return tecs;
    }
```

Si `completarPulidoLote` no tenía `@Transactional`, se deja como estaba: la transacción la abre `completarPulidos`.

`PulidoController`:
- El constructor gana, al final, `GuardadoReparacion guardado`.
- `completarLote` llama a `guardado.completarPulidos(req.ids())` en vez de `dao.completarPulidoLote(req.ids())`.
- `FiltroTecnicoControllersTest` construye el controlador con `mock(GuardadoReparacion.class)` al final.

`GuardadoReparacionTransaccionTest`: el bean de su `@Configuration` se construye con `mock(AusenciaAlRegistrar.class)`.

**Glass del formulario:** comprobar con `grep -n "insertarCompleta\|guardarFilaIndividual" src/main/java -r` que el glass se
guarda por los mismos dos caminos, con su asignación AG. Si hubiera otro camino de guardado desde el formulario, se le añade la
misma llamada. La glass automática «Abrir» (0.9.11) no la quita: la crea el ERP, no el técnico.

Run: `mvn -q test -Dtest='AusenciaAlRegistrarTest,GuardadoReparacion*,FiltroTecnicoControllersTest,ReparacionDAO*' 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 8: `@MockBean` en las `@SpringBootTest` y suite**

Aplicar la regla de arriba a cada clase que sale de `grep -rl "@SpringBootTest" src/test/java`. Después:

Run: `mvn -q test 2>&1 | tail -15`
Expected: verde, y que no tarde más que antes. Si una clase tarda 30 s más, le falta un `@MockBean`.

- [ ] **Step 9: Commit**

```bash
git add -A src sql
git commit -m "feat(usuarios): dias que no viene (tabla, API y Log), Usuarios y horario para RENDIMIENTO, y la marca de hoy se quita al registrar"
```

---

### Task 24: Lo que hace un día que no viene: panel, glass automática y nivel (servidor)

**Cambia código de:** Tarea 7 (`Niveles.ritmo`), 11 (`RendimientoService`: constructor, `rehacerMes` y `vistaTecnicos`), 12
(`CargaTecnicosRespuesta`, `ReparacionController.filas`), 20 (`ritmo`) y la 3b (`GlassController.predecir`,
`CargaAsignacionesService`).

**Files:**
- Create: `ren/DiasAusente.java`
- Modify: `ren/Niveles.java`, `ren/RendimientoService.java`, `service/CargaAsignacionesService.java`,
  `model/CargaTecnicosRespuesta.java`, `controller/ReparacionController.java`, `controller/GlassController.java`
- Test: `rendimiento/NivelesTest.java`, `rendimiento/RendimientoServiceTest.java` (y `RendimientoRitmoTest` y
  `RendimientoCambiosTest`, que construyen el servicio), `controller/CargaTecnicosControllerTest.java`,
  `controller/PrediccionGlassControllerTest.java`

**Interfaces:**
- Consumes: `AusenciaDAO.entre` y `ausentesEl` (Tarea 23).
- Produces:
  - `interface DiasAusente { boolean en(int idTec, LocalDate dia); DiasAusente NINGUNO; static DiasAusente de(Map<Integer, Set<LocalDate>>) }`.
  - `Niveles.ritmo(marcados, horarios, festivos, desde, hasta, DiasAusente)`. La firma de antes queda y llama a esta con `NINGUNO`.
  - `RendimientoService(..., LogDAO logDao, AusenciaDAO ausenciaDao)` y el de paquete `(..., AusenciaDAO ausenciaDao, Clock clock)`.
  - `DiasAusente RendimientoService.ausencias(LocalDate desde, LocalDate hasta)`, de paquete.
  - `CargaAsignacionesService.Estado` gana `Set<Integer> ausentes`, al final.
  - `CargaTecnicosRespuesta.FilaCarga` gana `boolean ausente`, al final.

- [ ] **Step 1: Prueba de `Niveles` que falla**

En `NivelesTest`:

```java
    @Test void unDiaQueNoVieneNoEsJornadaYSusPuntosNoEntranEnElNivel() {
        var ev = List.of(e(1, LUN.atTime(10, 0), 1.0, false), e(1, VIE.atTime(10, 0), 3.0, false));
        DiasAusente aus = DiasAusente.de(Map.of(1, Set.of(VIE)));
        var r = Niveles.ritmo(ev, TALLER, Set.of(), LUN, VIE, aus).get(1);
        assertEquals(1.0, r.puntos(), 1e-9);
        assertEquals(1.125, r.jornadas(), 1e-9);        // solo el lunes (9 h)
        assertEquals(3.0, r.puntosExtra(), 1e-9);       // lo editado ese día: fuera del nivel, como lo de fuera de horario
        assertEquals(0.0, r.horasExtra(), 1e-9);        // y no suma horas extra
    }
```

Run: `mvn -q test -Dtest=NivelesTest 2>&1 | tail -20`
Expected: no compila.

- [ ] **Step 2: `DiasAusente` y `Niveles.ritmo`**

`ren/DiasAusente.java`:

```java
package com.reparaciones.servidor.rendimiento;

import java.time.LocalDate;
import java.util.Map;
import java.util.Set;

/** Días que no viene cada técnico (spec §17), para el cálculo del nivel. Puro. */
@FunctionalInterface
public interface DiasAusente {

    boolean en(int idTec, LocalDate dia);

    DiasAusente NINGUNO = (t, d) -> false;

    static DiasAusente de(Map<Integer, Set<LocalDate>> dias) {
        return (t, d) -> dias.getOrDefault(t, Set.of()).contains(d);
    }
}
```

`Niveles.ritmo`. La firma de cinco argumentos llama a la nueva con `DiasAusente.NINGUNO`. La nueva:

```java
    /** Ritmo por técnico entre dos días (incluidos). Un día que no viene (spec §7 y §17) no es jornada, y lo que tenga ese
     *  día (solo puede venir de editar) no entra en su nivel ni en sus horas extra: sus puntos van a puntosExtra, que es lo
     *  que no cuenta en el nivel pero sí en lo que genera el taller. */
    public static Map<Integer, Ritmo> ritmo(List<Evento> marcados, Jornadas.Horarios horarios, Set<LocalDate> festivos,
                                            LocalDate desde, LocalDate hasta, DiasAusente ausente) {
        List<Evento> cuentan = new ArrayList<>();
        Map<Integer, double[]> acc = new HashMap<>();
        for (Evento e : marcados) {
            if (e.dia().isBefore(desde) || e.dia().isAfter(hasta)) continue;
            double[] a = acc.computeIfAbsent(e.idTec(), k -> new double[4]);
            if (ausente.en(e.idTec(), e.dia()) || e.extra()) a[2] += e.puntos();
            else a[0] += e.puntos();
            if (!ausente.en(e.idTec(), e.dia())) cuentan.add(e);
        }
        for (Jornadas.DiaJornada d : Jornadas.jornadas(cuentan, horarios))
            acc.computeIfAbsent(d.idTec(), k -> new double[4])[1] += d.jornadas();
        for (Jornadas.HorasExtra h : Jornadas.horasExtra(cuentan, horarios, festivos))
            acc.computeIfAbsent(h.idTec(), k -> new double[4])[3] += h.horas();
        Map<Integer, Ritmo> out = new HashMap<>();
        acc.forEach((id, a) -> out.put(id, new Ritmo(a[0], a[1], a[2], a[3])));
        return out;
    }
```

Run: `mvn -q test -Dtest=NivelesTest 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 3: `RendimientoService` con los días que no viene**

Prueba en `RendimientoServiceTest`. El montaje gana `final AusenciaDAO ausenciaDao = mock(AusenciaDAO.class);` y el servicio se
construye con él antes del reloj. Lo mismo en `RendimientoRitmoTest` y `RendimientoCambiosTest`.

```java
    @Test void rehacerElMesLeeLosDiasQueNoVieneDeLaVentana() {
        s.rehacerMes(DIC);
        verify(ausenciaDao).entre(LocalDate.of(2026, 7, 6), LocalDate.of(2026, 11, 30));
    }

    @Test void unDiaQueNoVieneNoCuentaEnElEsteMesDeLaVista() {
        LocalDate lun = LocalDate.of(2026, 12, 14), mar = LocalDate.of(2026, 12, 15);
        when(dao.filas(any(), any())).thenReturn(List.of(
                new RendimientoDAO.Fila(new FilaTrabajo("R1", 1, A, lun.atTime(10, 0), "bati13", null), false),
                new RendimientoDAO.Fila(new FilaTrabajo("R2", 1, "350000000000002", mar.atTime(10, 0), "bati13", null), false)));
        when(ausenciaDao.entre(any(), any())).thenReturn(Map.of(1, Set.of(mar)));
        var f = s.vistaTecnicos().filas().stream().filter(x -> x.idTec() == 1).findFirst().orElseThrow();
        assertEquals(1.0 / 1.125, f.estaSemana(), 1e-9);   // solo el lunes es jornada
        assertEquals(2.0, s.vistaTecnicos().produccion().puntos(), 1e-9);   // lo que genera el taller cuenta los dos
    }
```

En la vista, `produccion.puntos` es de los eventos en horario. Un día que no viene no cambia si un evento es en horario o no, así
que cuenta igual (spec §17).

Implementación:
- `RendimientoService` guarda `AusenciaDAO ausenciaDao`, el último antes del reloj.
- Método nuevo:

```java
    DiasAusente ausencias(LocalDate desde, LocalDate hasta) {
        return DiasAusente.de(ausenciaDao.entre(desde, hasta));
    }
```

- `rehacerMes`: si `!hasta.isBefore(desde)`, `Niveles.ritmo(ev, h, fest, desde, hasta, ausencias(desde, hasta))`.
- `vistaTecnicos`: una sola lectura, `DiasAusente aus = ausencias(iniMesAnt.isBefore(iniSemAnt) ? iniMesAnt : iniSemAnt, ayer);`,
  y los cuatro `Niveles.ritmo(...)` con `aus`.
- `ritmo(desde, hasta, v7)`: también con `ausencias(desde, hasta)`. Con la v7, el programa externo no conoce los días que no
  viene. La diferencia solo aparece si se edita una reparación de un día marcado, y el script la enseña como diferencia.

Run: `mvn -q test -Dtest='RendimientoServiceTest,RendimientoRitmoTest,RendimientoCambiosTest,NivelesTest' 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 4: Panel y glass automática (pruebas que fallan)**

`CargaTecnicosControllerTest` (ya tiene `@MockBean AusenciaDAO` por la Tarea 23):

```java
    @Test void quienNoVieneHoySaleAusenteSinPorcentajesNiPuntos() throws Exception {
        when(ausenciaDao.ausentesEl(any())).thenReturn(Set.of(2));
        // técnicos activos 1 y 2, como en las otras pruebas de esta clase; token con LOGISTICA y RENDIMIENTO
        mvc.perform(get("/api/reparaciones/carga-tecnicos").header("Authorization", tokenRendimiento()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total[?(@.idTec == 2)].ausente", hasItem(true)))
                .andExpect(jsonPath("$.total[?(@.idTec == 2)].pctHecho", hasItem(0.0)))
                .andExpect(jsonPath("$.total[?(@.idTec == 2)].puntosCien", hasItem(nullValue())))
                .andExpect(jsonPath("$.total[?(@.idTec == 1)].ausente", hasItem(false)))
                .andExpect(jsonPath("$.pedidos[?(@.idTec == 2)].ausente", hasItem(true)));
    }
```

`PrediccionGlassControllerTest`:

```java
    @Test void laGlassAutomaticaNoLeDaNadaAQuienNoViene() throws Exception {
        // dos técnicos de glass activos, 1 y 2, sin carga; el 1 no viene hoy
        when(ausenciaDao.ausentesEl(any())).thenReturn(Set.of(1));
        mvc.perform(post("/api/glass/prediccion").header("Authorization", tokenLogistica())
                        .contentType(MediaType.APPLICATION_JSON).content("{\"imei\":\"350000000000001\",\"conCliente\":false,\"verdes\":[]}"))
                .andExpect(status().isOk()).andExpect(jsonPath("$.idTec").value(2));
    }
```

Los ayudantes de token y de técnicos son los que ya tienen esas clases: si se llaman de otra forma, se usan esos.

Run: `mvn -q test -Dtest='CargaTecnicosControllerTest,PrediccionGlassControllerTest' 2>&1 | tail -20`
Expected: falla (`ausente` no existe; la glass va al 1).

- [ ] **Step 5: Implementación**

`CargaAsignacionesService`:
- El constructor gana `AusenciaDAO ausenciaDao`.
- `Estado` gana `Set<Integer> ausentes` al final, con este javadoc: «quién no viene hoy (spec §17); vacío si esa consulta falla».
- En `cargar()`, con la misma degradación que los horarios:

```java
        Set<Integer> ausentes;
        try {
            ausentes = ausenciaDao.ausentesEl(LocalDate.now(Jornada.MADRID));
        } catch (RuntimeException e) {
            // degradación deliberada: sin los días que no viene, el panel y la glass siguen como antes
            log.warn("AusenciaDAO.ausentesEl() falló; la carga sale sin los días que no viene", e);
            ausentes = Set.of();
        }
        return new Estado(abiertas, cerradasHoy, corte.toLocalDateTime(), horarios, ausentes);
```

`CargaTecnicosRespuesta.FilaCarga` gana `boolean ausente` al final, y el javadoc dice: «ausente: hoy no viene (spec §12.1); va con
los % a 0 y sin puntos».

`ReparacionController.filas(...)`:

```java
                    boolean ausente = estado.ausentes().contains(t.getIdTec());
                    boolean conPuntos = verPuntos && p != null && !ausente;
                    ...
                    return new CargaTecnicosRespuesta.FilaCarga(
                            t.getIdTec(), t.getNombre(), ausente ? 0 : pctHecho, ausente ? 0 : pctPendiente,
                            /* el resto igual */, ausente);
```

El desglose (los recuentos del tooltip) se deja como está: lo hecho hoy por un técnico que no viene es raro, y si lo hay, la
marca se habrá quitado sola (Tarea 23).

`GlassController.predecir`:

```java
        List<Tecnico> presentes = tecnicoDao.getAllActivos().stream()
                .filter(t -> !estado.ausentes().contains(t.getIdTec())).toList();   // spec §17: sigue siendo de glass, a mano sí
        Tecnico t = PrediccionGlass.elegir(presentes, estado.abiertas(), ...);
```

`PrediccionGlass` no cambia.

Hay que buscar quién más construye `CargaAsignacionesService.Estado` o `FilaCarga` (en el código y en las pruebas) y
añadirles el campo nuevo:

```bash
grep -rn "Estado(\|new CargaTecnicosRespuesta.FilaCarga(\|new FilaCarga(" src --include=*.java | grep -v "UsuariosDAO\|EstadoUsuario"
```

Run: `mvn -q test 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 6: Commit**

```bash
git add -A src
git commit -m "feat(rendimiento): el dia que no viene no es jornada, sale Ausente en la carga y la glass automatica no le da nada"
```

---

### Task 25: Igualación de glass, marco y láser y su escala (servidor y script)

**Cambia código de:**
- Tarea 1 (migración): tabla `Igualacion_glass`.
- Tarea 6: `DificultadPuntosDAO` y `DificultadController`.
- Tarea 10: `RendimientoDAO`.
- Tarea 11: `RendimientoService.tareaHoraria` y `calibradoEsteMes`.
- Tarea 13: `tablaPuntos`, `cambiarPuntos`, `VistasRendimiento.FilaPuntosVista`, el controlador y el registro.
- Tarea 20: el script.

**Files:**
- Create: `ren/IgualacionGlass.java`
- Modify:
  - `ren/RendimientoService.java`, `ren/RendimientoDAO.java`, `ren/VistasRendimiento.java`, `ren/RendimientoController.java`
  - `dao/DificultadPuntosDAO.java`, `controller/DificultadController.java`
  - `sql/migracion-carga-puntos.sql`, `sql/crear_bd.sql`
- Modify (fuera de los repos): `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar-carga.py` y su `LEEME.md`
- Test:
  - Create: `rendimiento/IgualacionGlassTest.java`
  - Modify: `rendimiento/RendimientoServiceTest.java`, `rendimiento/RendimientoCambiosTest.java`, `rendimiento/RendimientoControllerTest.java`, `rendimiento/RendimientoDAOTest.java`

**Interfaces:**
- Consumes: `CalibracionFilas.MEDIBLES` (Tarea 8), `DiasAusente` (Tarea 24), `Papel.cuentaEnEquipo()` (Tarea 22), `Valores.v7()`.
- Produces:
  - `IgualacionGlass`:
    - constantes `CLAVES` (`glass`, `marco`, `laser`) y `MIN_DIAS = 30`;
    - `record Medida(Double r, Double g, int diasR, int diasG)` con `Double factor()`;
    - `Medida medir(List<Evento>, Jornadas.Horarios, Set<Integer> equipo, DiasAusente, LocalDate desde, LocalDate hasta)`;
    - `Map<String, Double> valores(double factor)`;
    - `boolean calculaElErp(String clave)`.
  - Tabla `Igualacion_glass` y, en `RendimientoDAO`, `boolean hayIgualacion(YearMonth)`, `void guardarIgualacion(YearMonth, IgualacionGlass.Medida)` e `IgualacionGlass.Medida ultimaIgualacion()`.
  - `DificultadPuntosDAO.guardarIgualado(String clave, double puntos)`.
  - `RendimientoService.igualarGlass(YearMonth)` y `RendimientoService.escalaGlass(LocalDate desde, LocalDate hasta, boolean v7)`.
  - `VistasRendimiento.FilaPuntosVista` gana, al final, `@Schema(nullable = true) String igualado`.
  - `record VistasRendimiento.EscalaGlass(Double r, Double g, int diasR, int diasG, Double factor)`.
  - `GET /api/rendimiento/escala-glass?desde&hasta&v7` → `EscalaGlass` (RENDIMIENTO, ADMIN; de 1 a 400 días, si no 422).
  - Acción de Log `IGUALACION_GLASS`, también en el registro de la pestaña.

**Por qué un endpoint aparte y no ampliar `/ritmo`:** `/ritmo` suma por técnico y periodo. R y G salen de otra cosa: de cada día
de cada técnico, con la parte de sus puntos que es de glass. Además, el endpoint usa el mismo `IgualacionGlass.medir` que el día 1,
así que lo que enseña el script es justo lo que calcula el ERP.

- [ ] **Step 1: Pruebas de `IgualacionGlass` que fallan**

`src/test/java/com/reparaciones/servidor/rendimiento/IgualacionGlassTest.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Test;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Igualación de glass, marco y láser (spec 2026-12-17-carga-por-puntos §10.3). */
class IgualacionGlassTest {

    static final Jornadas.Horarios TALLER = (tec, dia) -> Horario.TALLER;
    static final LocalDate INI = LocalDate.of(2026, 9, 7);   // lunes, sin festivos en la prueba

    static Evento ev(int tec, LocalDate d, Tarea t, char clase, double puntos) {
        return new Evento(tec, "35000000000000" + tec, d.atTime(11, 0), t, null, null, clase, null, "R" + tec + d, null, false, puntos);
    }

    /** Los primeros n días de lunes a viernes desde INI. */
    static List<LocalDate> laborables(int n) {
        List<LocalDate> out = new ArrayList<>();
        for (LocalDate d = INI; out.size() < n; d = d.plusDays(1))
            if (d.getDayOfWeek().getValue() <= 5) out.add(d);
        return out;
    }

    static double jornadas(List<LocalDate> dias) {
        return dias.stream().mapToDouble(d -> Horario.TALLER.horasDe(d.getDayOfWeek()) / 8).sum();
    }

    @Test void midelLosDiasDeReparacionYLosDeGlassYDejaFueraLosMixtos() {
        List<LocalDate> dias = laborables(30);
        List<Evento> e = new ArrayList<>();
        for (LocalDate d : dias) {
            e.add(ev(1, d, Tarea.BATERIA, 'R', 10));                                // día de reparación
            e.add(ev(2, d, Tarea.GLASS, 'G', 9));                                   // día de glass: glass + abrir de la G
            e.add(ev(2, d, Tarea.ABRIR, 'G', 0.5));
            e.add(ev(3, d, Tarea.BATERIA, 'R', 5));                                 // mixto (50 %): no entra
            e.add(ev(3, d, Tarea.GLASS, 'G', 5));
        }
        var m = IgualacionGlass.medir(e, TALLER, Set.of(1, 2, 3), DiasAusente.NINGUNO, INI, dias.get(29));
        assertEquals(30, m.diasR());
        assertEquals(30, m.diasG());
        assertEquals(300 / jornadas(dias), m.r(), 1e-9);
        assertEquals(285 / jornadas(dias), m.g(), 1e-9);
        assertEquals(300.0 / 285, m.factor(), 1e-9);
    }

    @Test void conMenosDeTreintaDiasDeAlgunoNoHayFactor() {
        List<LocalDate> dias = laborables(30);
        List<Evento> e = new ArrayList<>();
        for (LocalDate d : dias) e.add(ev(1, d, Tarea.BATERIA, 'R', 10));
        for (LocalDate d : dias.subList(0, 29)) e.add(ev(2, d, Tarea.GLASS, 'G', 9));
        var m = IgualacionGlass.medir(e, TALLER, Set.of(1, 2), DiasAusente.NINGUNO, INI, dias.get(29));
        assertEquals(29, m.diasG());
        assertNull(m.factor());
    }

    @Test void elApoyoLasHorasExtraYLosDiasQueNoVieneNoEntran() {
        List<LocalDate> dias = laborables(30);
        List<Evento> e = new ArrayList<>();
        for (LocalDate d : dias) {
            e.add(ev(1, d, Tarea.BATERIA, 'R', 10));
            e.add(ev(4, d, Tarea.BATERIA, 'R', 40));                               // apoyo: fuera del equipo
        }
        e.add(ev(1, dias.get(0), Tarea.BATERIA, 'R', 99).conExtra(true));         // hora extra
        var m = IgualacionGlass.medir(e, TALLER, Set.of(1), DiasAusente.de(Map.of(1, Set.of(dias.get(1)))), INI, dias.get(29));
        assertEquals(29, m.diasR());
        assertEquals(290 / (jornadas(dias) - jornadas(List.of(dias.get(1)))), m.r(), 1e-9);
    }

    @Test void losValoresSalenDeLaV7PorElFactorConTresDecimales() {
        var v = IgualacionGlass.valores(16.4 / 15.1);
        assertEquals(0.679, v.get("glass"), 1e-9);
        assertEquals(0.679, v.get("marco"), 1e-9);
        assertEquals(0.272, v.get("laser"), 1e-9);
        assertEquals(Set.of("glass", "marco", "laser"), v.keySet());
    }

    @Test void elErpCalculaLasMediblesYLasIgualadas() {
        assertTrue(IgualacionGlass.calculaElErp("bateria"));
        assertTrue(IgualacionGlass.calculaElErp("glass"));
        assertFalse(IgualacionGlass.calculaElErp("revision"));
        assertFalse(IgualacionGlass.calculaElErp("comb_segunda"));
    }
}
```

Si las claves de `Valores.v7().mapa()` no se llaman así, se usan las de la Tarea 2.

Run: `mvn -q test -Dtest=IgualacionGlassTest 2>&1 | tail -20`
Expected: no compila.

- [ ] **Step 2: `IgualacionGlass`**

`ren/IgualacionGlass.java`:

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.estadisticas.Valores;

import java.time.LocalDate;
import java.util.*;

/**
 * Igualación de glass, marco y láser con la línea de reparación (spec 2026-12-17-carga-por-puntos §10.3): un día completo vale
 * lo mismo en todas las líneas. R = puntos por jornada de los días de reparación; G = lo mismo en los días de glass; factor = R/G.
 * Puro.
 */
public final class IgualacionGlass {

    private IgualacionGlass() {}

    public static final List<String> CLAVES = List.of("glass", "marco", "laser");
    public static final double MIN_JORNADAS_DIA = 0.5;
    public static final double MAX_GLASS_EN_REPARACION = 0.10;
    public static final double MIN_LINEA_GLASS = 0.90;
    public static final int MIN_DIAS = 30;

    public record Medida(Double r, Double g, int diasR, int diasG) {
        /** R / G; null con menos de MIN_DIAS de alguno de los dos tipos (se queda el último valor). */
        public Double factor() {
            return r == null || g == null || g <= 0 || diasR < MIN_DIAS || diasG < MIN_DIAS ? null : r / g;
        }
    }

    /** ¿El ERP le calcula un valor? Las medibles por tiempo (§10.1) y las tres igualadas (§10.3). Las demás solo a mano. */
    public static boolean calculaElErp(String clave) {
        return CalibracionFilas.MEDIBLES.containsKey(clave) || CLAVES.contains(clave);
    }

    static boolean esGlass(Evento e) {
        return e.tarea() == Tarea.GLASS || e.tarea() == Tarea.MARCO || e.tarea() == Tarea.LASER;
    }

    /** Línea de glass: glass, marco, láser y lo que acompaña a un trabajo G (abrir, cerrar). */
    static boolean deLineaGlass(Evento e) {
        return esGlass(e) || e.clase() == 'G';
    }

    /** Días de un técnico del equipo en horario laboral, de MIN_JORNADAS_DIA o más, sin los días que no viene. Un día de
     *  reparación tiene el 10 % o menos de sus puntos en glass, marco o láser; uno de glass, el 90 % o más en la línea de
     *  glass. Los mixtos no entran. */
    public static Medida medir(List<Evento> marcados, Jornadas.Horarios horarios, Set<Integer> equipo, DiasAusente ausente,
                               LocalDate desde, LocalDate hasta) {
        Map<String, List<Evento>> porDia = new LinkedHashMap<>();
        for (Evento e : marcados)
            if (!e.extra() && equipo.contains(e.idTec()) && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta)
                    && !ausente.en(e.idTec(), e.dia()))
                porDia.computeIfAbsent(e.idTec() + "|" + e.dia(), k -> new ArrayList<>()).add(e);
        double pR = 0, jR = 0, pG = 0, jG = 0;
        int dR = 0, dG = 0;
        for (List<Evento> dia : porDia.values()) {
            Evento uno = dia.get(0);
            double jornadas = horarios.de(uno.idTec(), uno.dia()).horasDe(uno.dia().getDayOfWeek()) / Jornadas.HORAS_JORNADA;
            if (jornadas < MIN_JORNADAS_DIA) continue;
            double total = 0, glass = 0, linea = 0;
            for (Evento e : dia) {
                total += e.puntos();
                if (esGlass(e)) glass += e.puntos();
                if (deLineaGlass(e)) linea += e.puntos();
            }
            if (total <= 0) continue;
            if (glass / total <= MAX_GLASS_EN_REPARACION) { pR += total; jR += jornadas; dR++; }
            else if (linea / total >= MIN_LINEA_GLASS) { pG += total; jG += jornadas; dG++; }
        }
        return new Medida(jR > 0 ? pR / jR : null, jG > 0 ? pG / jG : null, dR, dG);
    }

    /** Valores del ERP: los v7 por el factor, con tres decimales. Siempre sobre la v7, para que no se acumule mes a mes. */
    public static Map<String, Double> valores(double factor) {
        Map<String, Double> v7 = Valores.v7().mapa();
        Map<String, Double> out = new LinkedHashMap<>();
        for (String c : CLAVES) out.put(c, Math.round(v7.get(c) * factor * 1000) / 1000.0);
        return out;
    }
}
```

Run: `mvn -q test -Dtest=IgualacionGlassTest 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 3: Tabla, DAO y servicio (pruebas que fallan)**

Migración: al final de la migración de `sql/migracion-carga-puntos.sql` y en `crear_bd.sql`:

```sql
-- Igualación de glass, marco y láser del día 1 (spec §10.3): la medida de cada mes, para la pestaña «Puntos por fila».
CREATE TABLE Igualacion_glass (
    MES          CHAR(7)      NOT NULL PRIMARY KEY,   -- '2026-12'
    R            DECIMAL(6,3) NULL,                   -- puntos por jornada de los días de reparación
    G            DECIMAL(6,3) NULL,                   -- lo mismo en los días de glass (con la v7)
    DIAS_R       INT          NOT NULL,
    DIAS_G       INT          NOT NULL,
    FACTOR       DECIMAL(6,4) NULL,                   -- NULL: pocos días; se quedó el valor anterior
    CALCULADO_AT DATETIME     NOT NULL
);
```

En la comprobación: `SELECT COUNT(*) AS IGUALACIONES FROM Igualacion_glass;  -- 0 (la primera la hace la tarea de cada hora)`.

En `RendimientoServiceTest`:
- El montaje añade `when(dao.hayIgualacion(any())).thenReturn(true);`. Así las pruebas que ya hay no cuentan llamadas de más.

```java
    @Test void elDiaUnoIgualaDespuesDeCalibrarYRehaceElMes() {
        when(dao.hayNiveles(DIC)).thenReturn(true);
        when(dao.hayIgualacion(DIC)).thenReturn(false);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        when(puntosDao.getFilas()).thenReturn(List.of(new DificultadPuntosDAO.FilaPuntos("bateria", 1, 1.0, false, 20.0, 40,
                LocalDateTime.of(2026, 12, 1, 7, 0))));
        s.tareaHoraria();
        verify(dao).guardarIgualacion(eq(DIC), any());
        verify(logDao).insertarIntento(eq("ERP"), eq("IGUALACION_GLASS"), contains("pocos días"));
        verify(puntosDao, never()).guardarIgualado(any(), anyDouble());     // sin datos: se quedan los valores
        verify(dao).guardarNiveles(eq(DIC), any(), anyMap());              // aunque ya hubiera niveles
    }

    @Test void conNivelesCalibracionEIgualacionDelMesNoRehaceNada() {
        when(dao.hayNiveles(DIC)).thenReturn(true);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        when(puntosDao.getFilas()).thenReturn(List.of(new DificultadPuntosDAO.FilaPuntos("bateria", 1, 1.0, false, 20.0, 40,
                LocalDateTime.of(2026, 12, 1, 0, 30))));   // 00:30 de Madrid del día 1
        s.tareaHoraria();
        verify(logDao, never()).insertarIntento(any(), eq("CALIBRACION_PUNTOS"), any());
        verify(dao, never()).guardarNiveles(any(), any(), any());
    }

    @Test void calibradoEsteMesSoloMiraLasMedibles() {
        when(puntosDao.getFilas()).thenReturn(List.of(new DificultadPuntosDAO.FilaPuntos("glass", 0.679, 0.679, false, null, null,
                LocalDateTime.of(2026, 12, 1, 7, 0))));
        assertFalse(s.calibradoEsteMes());
    }

    @Test void laTablaDiceComoSeIguala() {
        when(puntosDao.getFilas()).thenReturn(List.of(new DificultadPuntosDAO.FilaPuntos("glass", 0.679, 0.679, false, null, null, null)));
        when(dao.ultimaIgualacion()).thenReturn(new IgualacionGlass.Medida(16.4, 15.1, 412, 184));
        var f = s.tablaPuntos().filas().stream().filter(x -> x.clave().equals("glass")).findFirst().orElseThrow();
        assertTrue(f.medible());
        assertEquals("igualado: día de glass 15,1 → día de reparación 16,4 (factor 1,09; 184 y 412 días)", f.igualado());
    }

    @Test void laEscalaDeGlassValidaElRango() {
        var e = assertThrows(ResponseStatusException.class,
                () -> s.escalaGlass(LocalDate.of(2026, 1, 1), LocalDate.of(2027, 3, 1), true));
        assertEquals("Rango de 1 a 400 días.", e.getReason());
    }
```

En `RendimientoCambiosTest`:

```java
    @Test void elGlassSePuedeQuitarDeAManoPorqueElErpLoCalcula() {
        // glass a mano 0,7 con valor del ERP 0,679
        s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("glass", null)), 1);
        verify(puntosDao).quitarAMano("glass");
    }
```

En `RendimientoControllerTest`: `GET /api/rendimiento/escala-glass?desde=2026-11-01&hasta=2026-11-30&v7=true` da 200 con
RENDIMIENTO y 403 con LOGISTICA. En `RendimientoDAOTest`: el registro incluye `IGUALACION_GLASS`, siguiendo la forma de la
prueba que ya hay para las otras acciones.

Run: `mvn -q test -Dtest='RendimientoServiceTest,RendimientoCambiosTest,RendimientoControllerTest,RendimientoDAOTest' 2>&1 | tail -30`
Expected: no compila.

- [ ] **Step 4: Implementación**

`DificultadPuntosDAO`:
- `getFilas()` pasa `CALCULADO_AT` a hora de Madrid: `ts == null ? null : Jornada.aMadrid(ts).toLocalDateTime()`. La base va en
  UTC, y sin esto el día 1 entre las 00:00 y la 01:00 cuenta como el mes anterior.
- Método nuevo:

```java
    /** Valor del ERP de glass, marco o láser tras la igualación (spec §10.3). No toca minutos ni casos (no se miden). */
    public void guardarIgualado(String clave, double puntos) {
        jdbc.update("UPDATE Dificultad_puntos SET PUNTOS_ERP = ?, CALCULADO_AT = NOW(), PUNTOS = IF(A_MANO, PUNTOS, ?)"
                + " WHERE CLAVE = ?", puntos, puntos, clave);
    }
```

`RendimientoDAO`:

```java
    public boolean hayIgualacion(YearMonth mes) {
        Integer n = jdbc.queryForObject("SELECT COUNT(*) FROM Igualacion_glass WHERE MES = ?", Integer.class, mes.toString());
        return n != null && n > 0;
    }

    public void guardarIgualacion(YearMonth mes, IgualacionGlass.Medida m) {
        jdbc.update("REPLACE INTO Igualacion_glass (MES, R, G, DIAS_R, DIAS_G, FACTOR, CALCULADO_AT) VALUES (?,?,?,?,?,?,NOW())",
                mes.toString(), m.r(), m.g(), m.diasR(), m.diasG(), m.factor());
    }

    /** La última medida (el mes más reciente); null si aún no hay ninguna. */
    public IgualacionGlass.Medida ultimaIgualacion() {
        List<IgualacionGlass.Medida> l = jdbc.query("SELECT R, G, DIAS_R, DIAS_G FROM Igualacion_glass ORDER BY MES DESC LIMIT 1",
                (rs, i) -> new IgualacionGlass.Medida(dbl(rs, "R"), dbl(rs, "G"), rs.getInt("DIAS_R"), rs.getInt("DIAS_G")));
        return l.isEmpty() ? null : l.get(0);
    }
```

En `registro(...)`, añadir `'IGUALACION_GLASS'` y `'AUSENCIA'` a la lista `IN (...)`. Así la pestaña «Puntos por fila» enseña
también los días que no viene, que cambian niveles.

`RendimientoService`:

```java
    /** Igualación del día 1 (spec §10.3), después de la calibración. Ventana: la del nivel (6 meses, desde el suelo). Equipo:
     *  los técnicos activos del grupo Taller. Tabla: la vigente, con glass, marco y láser en su v7 (G se mide en v7; en los
     *  días de reparación casi no pesan). Con factor, guarda el valor del ERP de las tres (sin tocar las puestas a mano). La
     *  medida se guarda siempre y va al Log con antes y después. */
    public IgualacionGlass.Medida igualarGlass(YearMonth mes) {
        LocalDate desde = Niveles.desde(mes), hasta = Niveles.hasta(mes);
        Map<String, Double> m = new HashMap<>(puntosDao.getValores());
        Map<String, Double> v7 = Valores.v7().mapa();
        for (String c : IgualacionGlass.CLAVES) m.put(c, v7.get(c));
        Valores v = new Valores(m);
        Jornadas.Horarios h = horarios();
        Set<LocalDate> fest = calendario.festivos();
        List<Evento> ev = hasta.isBefore(desde) ? List.of() : datos(desde.minusDays(v.unionDias()), hasta, v, h, fest).eventos();
        IgualacionGlass.Medida med = IgualacionGlass.medir(ev, h, equipo(), ausencias(desde, hasta), desde, hasta);
        List<DificultadPuntosDAO.FilaPuntos> antes = puntosDao.getFilas();
        if (med.factor() != null) IgualacionGlass.valores(med.factor()).forEach(puntosDao::guardarIgualado);
        dao.guardarIgualacion(mes, med);
        logDao.insertarIntento(ACTOR, "IGUALACION_GLASS", detalleIgualacion(med, antes, puntosDao.getFilas()));
        return med;
    }

    /** Técnicos activos del grupo Taller. */
    Set<Integer> equipo() {
        return papeles().entrySet().stream().filter(e -> e.getValue().cuentaEnEquipo()).map(Map.Entry::getKey)
                .collect(Collectors.toSet());
    }

    /** R y G de un rango para el script de comparación (spec §14.3): con v7, todo en v7; sin ella, con la tabla vigente
     *  (ya igualada), para ver si la igualación junta las dos escalas. */
    public VistasRendimiento.EscalaGlass escalaGlass(LocalDate desde, LocalDate hasta, boolean v7) {
        if (hasta.isBefore(desde) || desde.plusDays(399).isBefore(hasta)) throw regla("Rango de 1 a 400 días.");
        Valores v = v7 ? Valores.v7() : valores();
        Jornadas.Horarios h = horarios();
        List<Evento> ev = datos(desde.minusDays(v.unionDias()), hasta, v, h, calendario.festivos()).eventos();
        IgualacionGlass.Medida m = IgualacionGlass.medir(ev, h, equipo(), ausencias(desde, hasta), desde, hasta);
        return new VistasRendimiento.EscalaGlass(m.r(), m.g(), m.diasR(), m.diasG(), m.factor());
    }
```

`detalleIgualacion(med, antes, despues)` (estático y de paquete, como `detalleCalibracion`). Ejemplos:
- Con factor: «Igualación de glass: día de glass 15,1 → día de reparación 16,4 (factor 1,09; 184 y 412 días). glass 0,625 →
  0,679; marco 0,625 → 0,679; laser 0,25 → 0,272». Solo salen las claves cuyo valor vigente cambia; si está a mano, «glass 0,7
  (a mano; el ERP calcula 0,679)».
- Sin factor: «Igualación de glass: pocos días para igualar (12 de glass y 40 de reparación; hacen falta 30 de cada). Se quedan
  los valores de antes».

Las cifras van con `String.format(new Locale("es"), "%.1f", …)` (R y G) y `"%.2f"` (factor). Los puntos, con `Formato.num`.

`tareaHoraria()`: la calibración y la igualación pasan a hacerse **fuera** del `if (!hayNiveles)`. Antes, si algo rehacía el mes
el día 1 antes que la tarea (un cambio de grupo, por ejemplo), la calibración no se hacía ese mes.

```java
        boolean cambioTabla = false;
        try {
            if (!calibradoEsteMes()) { calibrar(); cambioTabla = calibradoEsteMes(); }   // sin casos no guarda nada
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la calibración falló; se siguen usando los últimos valores", e);
        }
        try {
            if (calibradoEsteMes() && !dao.hayIgualacion(mes)) { igualarGlass(mes); cambioTabla = true; }   // después de calibrar
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la igualación de glass falló; se reintenta en una hora", e);
        }
        if (!hayNiveles || cambioTabla) {
            try {
                rehacerMes(mes);
            } catch (RuntimeException e) {
                log.warn("Rendimiento: el nivel del mes falló; se reintenta en una hora", e);
            }
        }
        // estimación: igual que antes
```

`calibradoEsteMes()` solo mira las claves medibles:

```java
    boolean calibradoEsteMes() {
        YearMonth mes = YearMonth.from(hoy());
        return puntosDao.getFilas().stream().filter(f -> CalibracionFilas.MEDIBLES.containsKey(f.clave()))
                .map(DificultadPuntosDAO.FilaPuntos::calculadoAt).anyMatch(t -> t != null && YearMonth.from(t).equals(mes));
    }
```

Si la calibración no encuentra ningún caso, no guarda nada y `calibradoEsteMes()` sigue a false. Entonces se reintenta cada hora,
la igualación espera y el mes no se rehace (`cambioTabla` sigue a false). Es lo que ya pasaba con la calibración.

Con este cambio, `conNivelesYEstimacionDeAyerSoloRehaceLaEstimacion` (Tarea 11) calibra, porque `getFilas()` del montaje sale
vacío. Sigue en verde (sin casos no rehace el mes). Si se quiere que no calibre, se le da una fila `bateria` calculada en
diciembre, como en `conNivelesCalibracionEIgualacionDelMesNoRehaceNada`.

`tablaPuntos()`:
- `medible` pasa a `IgualacionGlass.calculaElErp(clave)`;
- se añade el texto de `igualado`, que es null en las claves que no se igualan:

```java
        IgualacionGlass.Medida ig = dao.ultimaIgualacion();
        // por cada clave:
        String igualado = !IgualacionGlass.CLAVES.contains(clave) ? null
                : ig == null ? "se iguala el día 1 con la línea de reparación"
                : ig.factor() == null ? "igualado: pocos días (" + ig.diasG() + " de glass y " + ig.diasR() + " de reparación; hacen falta 30 de cada)"
                : String.format(new Locale("es"), "igualado: día de glass %.1f → día de reparación %.1f (factor %.2f; %d y %d días)",
                        ig.g(), ig.r(), ig.factor(), ig.diasG(), ig.diasR());
```

`cambiarPuntos()`: las dos veces que mira `CalibracionFilas.MEDIBLES.containsKey(c.clave())` pasan a
`IgualacionGlass.calculaElErp(c.clave())`. El mensaje «no se mide por tiempo…» no cambia.
`DificultadController`, línea 60: lo mismo.

`VistasRendimiento`:
- `FilaPuntosVista` gana `@Schema(nullable = true) String igualado` al final; hay que actualizar sus `new` en las pruebas.
- Record nuevo:

```java
    /** R y G de un rango (spec §10.3 y §14.3). */
    public record EscalaGlass(@Schema(nullable = true) Double r, @Schema(nullable = true) Double g, int diasR, int diasG,
                              @Schema(nullable = true) Double factor) {}
```

`RendimientoController`:

```java
    @GetMapping("/escala-glass")
    public VistasRendimiento.EscalaGlass escalaGlass(@RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate desde,
                                                     @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate hasta,
                                                     @RequestParam(defaultValue = "false") boolean v7) {
        return servicio.escalaGlass(desde, hasta, v7);
    }
```

Lleva las mismas `@ApiResponses` que `/ritmo`.

Run: `mvn -q test 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 5: Commit (servidor)**

```bash
git add -A src sql
git commit -m "feat(rendimiento): igualacion de glass, marco y laser el dia 1 (v7 por R/G, con Log) y escala de glass para la comparacion"
```

- [ ] **Step 6: Script de comparación (fuera de los repos, lleva nombres)**

`C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar-carga.py`:
- **Se borran:** `MIN_JORNADAS_6M`, `por_jornada_de_grupo`, `filtrar_seis_meses`, `escala`, `miembros` y `formatear_escala`, y en
  `main` las llamadas `cal_mes`, `v7_6`, `cal_6` y el `print(miembros(...))`.
- **Se quedan:** `diferencia_pct`, `seis_meses`, `meses`, `_n` y todo lo de la comparación por técnico.
- **Se añade** `MIN_DIAS_IGUALAR = 30` y:

```python
def formatear_escala_glass(filas):
    """R y G (spec §10.3) por mes y en la ventana de 6 meses, con la v7 y con la tabla del ERP. `filas`: [(periodo, v7, erp)],
    cada uno el JSON de /api/rendimiento/escala-glass ({r, g, diasR, diasG, factor}).
    >>> v7 = {"r": 16.4, "g": 15.1, "diasR": 412, "diasG": 184, "factor": 1.0861}
    >>> erp = {"r": 16.4, "g": 16.3, "diasR": 412, "diasG": 184, "factor": 1.0061}
    >>> pocos = {"r": 16.2, "g": 15.0, "diasR": 40, "diasG": 12, "factor": None}
    >>> print(formatear_escala_glass([("2026-11", pocos, pocos), ("6 meses", v7, erp)]))  # doctest: +NORMALIZE_WHITESPACE
    Escala de glass (spec §10.3): G = puntos por jornada de los días de glass; R = los de reparación
    periodo  v7: G  v7: R  v7: dif %  v7: factor  ERP: G  ERP: R  ERP: dif %  días G/R
    2026-11  15,00  16,20  -7,4  -  15,00  16,20  -7,4  12/40 (pocos)
    6 meses  15,10  16,40  -7,9  1,09  16,30  16,40  -0,6  184/412
    """
    def dif(x):
        return None if x["g"] is None or not x["r"] else diferencia_pct(x["g"], x["r"])
    cab = ["periodo", "v7: G", "v7: R", "v7: dif %", "v7: factor", "ERP: G", "ERP: R", "ERP: dif %", "días G/R"]
    lineas = ["Escala de glass (spec §10.3): G = puntos por jornada de los días de glass; R = los de reparación", "  ".join(cab)]
    for p, v, e in filas:
        dias = f"{v['diasG']}/{v['diasR']}" + (" (pocos)" if min(v["diasG"], v["diasR"]) < MIN_DIAS_IGUALAR else "")
        lineas.append("  ".join([p, _n(v["g"]), _n(v["r"]), _n(dif(v), 1), _n(v["factor"]),
                                 _n(e["g"]), _n(e["r"]), _n(dif(e), 1), dias]))
    return "\n".join(lineas)
```

- En `main`, después de `v7_mes` (que se queda para la comparación por técnico):

```python
    def escala_glass(ini, fin, v7):
        res = s.get(base + "/api/rendimiento/escala-glass", params={"desde": ini.isoformat(), "hasta": fin.isoformat(),
                                                                    "v7": "true" if v7 else "false"}, timeout=120)
        res.raise_for_status()
        return res.json()

    ini6, fin6 = seis_meses(date.today())
    filas = [(mes, escala_glass(ini, fin, True), escala_glass(ini, fin, False)) for mes, ini, fin in tramos]
    filas.append(("6 meses", escala_glass(ini6, fin6, True), escala_glass(ini6, fin6, False)))
```

  El `print(formatear_escala(...))` del final pasa a `print(formatear_escala_glass(filas))`.
- La descripción de `argparse` y el docstring del módulo pasan de «mide la escala por grupo» a «enseña R y G de la igualación de
  glass».
- En `LEEME.md`, el apartado de la escala dice lo mismo.

Run: `cd /c/Users/dev/Documents/Apuntes/calidad-taller-comparar && python -I comparar-carga.py --autoprueba`
Expected: sin fallos en los doctest. `diferencia_pct(15.0, 16.2)` da −7,41 y `diferencia_pct(16.3, 16.4)` da −0,61. Si
`diferencia_pct` redondea distinto, se ajusta el doctest, no la función. El script no está en git: no hay commit.

---
### Task 26: Contrato y vista de Rendimiento con un solo equipo (web)

**Cambia código de:** Tarea 15 (contrato y `client.ts`), 16 (`validacion.ts`, `CambiarRolesDialog`), 17 (`TabTecnicos`,
`formato.ts`), 18 (`TabPuntosFila`) y 19 (`TabObjetivos`).

**Files:**
- Modify: `api/openapi.json`, `src/shared/api/schema.d.ts`, `src/shared/api/client.ts`
- Modify: `src/modules/estadisticas/rendimiento/{formato.ts,TabTecnicos.tsx,TabPuntosFila.tsx,TabObjetivos.tsx}`
- Modify: `src/modules/gestion/usuarios/{validacion.ts,CambiarRolesDialog.tsx}`
- Test: `src/modules/estadisticas/rendimiento/{TabTecnicos.test.tsx,TabPuntosFila.test.tsx,TabObjetivos.test.tsx,formato.test.ts}`, `src/modules/gestion/usuarios/{validacion.test.ts,UsuariosPage.test.tsx}` y cualquier otra prueba que use `grupos`, `REPARACION` o `CRISTAL`

**Interfaces:**
- Consumes: el contrato del servidor tras las Tareas 22-25.
- Produces, en `client.ts`:
  - `ProduccionRendimiento`, `FilaApoyoRendimiento` y `EscalaGlass`;
  - `CalendarioAusencias`, `TramoAusencia`, `DiaTrabajado` y `CambioAusencias`, que se usan en la 27;
  - `FilaCarga` con `ausente`, que se usa en la 28;
  - `UsuarioVista` con `ausenteHoy`, `ausenciaDesde` y `ausenciaHasta`, que se usan en la 27;
  - sale `GrupoRendimiento`.
- Produces, en el resto:
  - `PAPELES = ['TALLER', 'APOYO']`;
  - `ETIQUETA_GRUPO = { TALLER: 'Taller', APOYO: 'Apoyo' }`.

- [ ] **Step 1: Contrato**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=OpenApiContractTest 2>&1 | tail -5
cp target/openapi.json /c/Users/dev/Documents/wt/web-carga-puntos/api/openapi.json
cd /c/Users/dev/Documents/wt/web-carga-puntos && npm run api:types:offline
```

En `src/shared/api/client.ts`, junto a los alias de rendimiento:
- se quita `GrupoRendimiento`;
- se añaden los alias de abajo.

Antes de escribirlos, los nombres exactos de los esquemas se buscan en `api/openapi.json`. Springdoc junta el record de fuera
con el de dentro, como en `VistaTecnicosGrupo`:

```ts
export type ProduccionRendimiento = components['schemas']['VistaTecnicosProduccion']
export type FilaApoyoRendimiento = components['schemas']['VistaTecnicosFilaApoyo']
export type EscalaGlass = components['schemas']['VistasRendimientoEscalaGlass']
export type CalendarioAusencias = components['schemas']['AusenciasCalendario']
export type TramoAusencia = components['schemas']['AusenciasTramo']
export type DiaTrabajado = components['schemas']['AusenciasDiaTrabajado']
export type CambioAusencias = components['schemas']['AusenciasCambio']
```

Run: `npx tsc --noEmit 2>&1 | head -30`
Expected: errores solo en lo que usa `grupos`, `GrupoRendimiento` o los papeles viejos. Se arreglan en los pasos siguientes.

- [ ] **Step 2: Pruebas que fallan**

En `TabTecnicos.test.tsx`, el `VISTA` de ejemplo pasa a la forma nueva:

```ts
const VISTA: VistaRendimiento = {
  hasta: '2026-12-15',
  taller: { esteMes: 15.2, mesAnterior: 14.8, estaSemana: 15.9, semanaAnterior: 14.1 },
  produccion: { puntos: 1240, telefonos: 412, puntosExtra: 96, telefonosExtra: 30, puntosApoyo: 21.5, telefonosApoyo: 9 },
  media: 16.3, mejor: 18.6,
  filas: [/* las de antes del grupo Reparación, juntas con las de Cristal */],
  equipo: { /* la de antes */ },
  apoyo: [{ idTec: 9, nombre: 'Técnico Z', puntosMes: 21.5, telefonosMes: 9, puntosMesAnterior: 12, telefonosMesAnterior: 5,
            puntosSemana: 4, telefonosSemana: 2, puntosSemanaAnterior: 0, telefonosSemanaAnterior: 0 }],
}
```

Añadir:

```tsx
it('una sola tabla para el equipo, con su media, y el apoyo aparte', async () => {
  renderTab()   // el ayudante que ya tiene la prueba
  const equipo = await screen.findByRole('table', { name: 'Equipo' })
  expect(within(equipo).getByText('Media del equipo')).toBeInTheDocument()
  expect(screen.queryByRole('table', { name: 'Reparación' })).not.toBeInTheDocument()
  const apoyo = screen.getByRole('table', { name: 'Apoyo' })
  expect(within(apoyo).getByText('Técnico Z')).toBeInTheDocument()
  expect(within(apoyo).getByText('21,5 (9)')).toBeInTheDocument()
  expect(screen.getByText(/media 16,3 · mejor 18,6/)).toBeInTheDocument()
})

it('lo que genera el taller: horario, horas extra y apoyo aparte', async () => {
  renderTab()
  expect(await screen.findByText(
    'Lo que genera el taller este mes: 1240,0 puntos y 412 teléfonos · + 96,0 de horas extra (30 teléfonos) · + 21,5 de apoyo (9 teléfonos)',
  )).toBeInTheDocument()
})

it('sin apoyo no sale la sección', async () => {
  renderTab({ ...VISTA, apoyo: [] })
  await screen.findByRole('table', { name: 'Equipo' })
  expect(screen.queryByRole('table', { name: 'Apoyo' })).not.toBeInTheDocument()
})
```

En `TabPuntosFila.test.tsx`, una fila de glass con `igualado`:

```tsx
it('glass dice cómo se iguala en vez de «no se mide por tiempo»', async () => {
  // fila glass: medible true, minutos null, igualado 'igualado: día de glass 15,1 → día de reparación 16,4 (factor 1,09; 184 y 412 días)'
  renderTab()
  expect(await screen.findByText('igualado: día de glass 15,1 → día de reparación 16,4 (factor 1,09; 184 y 412 días)')).toBeInTheDocument()
})
```

En `validacion.test.ts` y en la prueba del diálogo de roles (`UsuariosPage.test.tsx` o la que tenga el selector «Grupo»):

```tsx
it('el grupo es Taller o Apoyo', async () => {
  // abrir «Cambiar roles» de un técnico con papelEstadistica 'TALLER'
  const grupo = await screen.findByRole('combobox', { name: 'Grupo' })
  expect(within(grupo).getAllByRole('option').map((o) => o.textContent)).toEqual(['Taller', 'Apoyo'])
})
```

El selector puede ser un `select` nativo o un `ComboNavy`; se consulta como lo hace la prueba que ya existe.

Run: `npx vitest run src/modules/estadisticas/rendimiento src/modules/gestion/usuarios 2>&1 | tail -30`
Expected: fallan las nuevas.

- [ ] **Step 3: Implementación**

`formato.ts`: `export const ETIQUETA_GRUPO: Record<string, string> = { TALLER: 'Taller', APOYO: 'Apoyo' }`.
`TabObjetivos` la sigue usando sin más cambios.

`TabTecnicos.tsx`:
- Se quitan `posventa` y todas sus ramas: en `Explicacion`, `FilaTecnico` y `FilaEquipo`.
- «Es el mejor del grupo» pasa a «Es el mejor del equipo».
- La fila de abajo pasa a «Media del equipo».
- `TablaGrupo` pasa a `TablaEquipo({ v, obj })`:
  - título «Equipo» (`h2` y `aria-label` de la tabla);
  - al lado, `media ${fmt(v.media)} · mejor ${fmt(v.mejor)}` si alguno no es null;
  - filas `v.filas` y `FilaEquipo e={v.equipo}`.
- Componente nuevo `TablaApoyo({ filas })`. Si no hay filas, no se pinta nada. Si las hay:
  - la misma caja que `TablaEquipo`, con título «Apoyo»;
  - al lado, en gris: «no cuenta en el rendimiento del equipo; sí en lo que genera el taller»;
  - tabla con `aria-label="Apoyo"` y cabeceras «Técnico», «Este mes», «Mes anterior», «Esta semana» y «Semana anterior»;
  - en cada cifra, `${fmt(puntos)} (${telefonos})`, sin colores ni flechas;
  - debajo de la tabla, en gris pequeño: «puntos (teléfonos)».
- `Produccion({ p })`, debajo de la línea «Taller»:

```tsx
function Produccion({ p }: { p: ProduccionRendimiento }) {
  return (
    <p className="text-[13px] text-azul-medio">
      {`Lo que genera el taller este mes: ${fmt(p.puntos)} puntos y ${p.telefonos} teléfonos`}
      {` · + ${fmt(p.puntosExtra)} de horas extra (${p.telefonosExtra} teléfonos)`}
      {` · + ${fmt(p.puntosApoyo)} de apoyo (${p.telefonosApoyo} teléfonos)`}
    </p>
  )
}
```

  Si `fmt` pinta con otro número de decimales, se ajustan la prueba y el texto a lo que pinte `fmt`. La cifra va sin separador
  de miles, como el resto de la vista.
- `TabTecnicos` pinta, por orden: la línea «Taller», `<Produccion>`, `<TablaEquipo>` y `<TablaApoyo>`. El javadoc dice «un solo
  equipo (Taller) con su media, su mejor y la fila «Media del equipo», y el apoyo aparte».
- Las cajas y las tablas no llevan anchos fijos nuevos. Las tablas se siguen desplazando dentro de `overflow-x-auto`, con la
  primera columna `sticky`.

`TabPuntosFila.tsx`, celda «Medido»:

```tsx
                  <td className={`${TD} text-azul-gris ${f.igualado ? 'whitespace-normal' : 'whitespace-nowrap'}`}>
                    {f.igualado ?? (f.medible ? (f.minutos != null ? `${fmt(f.minutos, 0)} min · ${f.casos} casos` : 'pocos casos') : 'no se mide por tiempo')}
                  </td>
```

`validacion.ts`:

```ts
export const PAPELES = ['TALLER', 'APOYO'] as const
export type Papel = (typeof PAPELES)[number]
export const ETIQUETA_PAPEL: Record<Papel, string> = { TALLER: 'Taller', APOYO: 'Apoyo' }
```

`CambiarRolesDialog.tsx`:
- `papelAntes` sale con `'TALLER'` por defecto.
- La ayuda del selector pasa a «Apoyo: no cuenta en el rendimiento del equipo, sí en lo que genera el taller».

Para encontrar lo que queda: `grep -rn "REPARACION\|CRISTAL\|POSVENTA\|NO_CUENTA\|GrupoRendimiento\|grupos" src --include=*.ts --include=*.tsx`.
Los `REPARACION` de otros módulos (tipos de trabajo, Pedidos) no son esto y no se tocan.

Run:
```bash
npx tsc --noEmit && npx vitest run src/modules/estadisticas src/modules/gestion 2>&1 | tail -20
```
Expected: verde.

- [ ] **Step 4: Comprobación a 390 px**

Con `npm run dev` y la API de prueba (o msw), mirar Estadísticas › Rendimiento › Técnicos a 1280 y a 390 px:
- a 390 no se desplaza la página de lado;
- la línea de lo que genera el taller parte en varias líneas;
- la tabla «Apoyo» se desplaza dentro de su marco.

- [ ] **Step 5: Commit**

```bash
VITEST_MAX_WORKERS=3 npm run check 2>&1 | tail -8
git add -A api src
git commit -m "feat(rendimiento): contrato al dia, un solo equipo con lo que genera el taller y el apoyo aparte, grupo Taller o Apoyo e igualado en Puntos por fila"
```

---

### Task 27: Gestión › Usuarios para RENDIMIENTO, etiquetas y «Días que no viene» (web)

**Cambia código de:** Tarea 16 y la 1.11.0 (`columnas.tsx`, `UsuariosPage.tsx`, `HorarioDialog.tsx`, `api.ts`, `textos.ts`), la
navegación y las rutas (Tarea 17 y la 0.9.14: `navegacion.ts`, `router.tsx`, `gestion/rutas.tsx`).

**Files:**
- Create:
  - `src/modules/gestion/usuarios/ausencias.ts` y `ausencias.test.ts`
  - `src/modules/gestion/usuarios/DiasNoViene.tsx` y `DiasNoViene.test.tsx`
  - `src/modules/gestion/usuarios/ChipHorario.tsx`
- Modify:
  - `src/modules/gestion/usuarios/{columnas.tsx,UsuariosPage.tsx,HorarioDialog.tsx,api.ts,textos.ts}`
  - `src/modules/gestion/rutas.tsx`, `src/app/router.tsx`, `src/app/shell/navegacion.ts`
- Test (modify): `src/modules/gestion/usuarios/{columnas.test.tsx,UsuariosPage.test.tsx,HorarioDialog.test.tsx}`, `src/modules/gestion/rutas.test.tsx`, `src/app/shell/navegacion.test.ts` (o donde esté la prueba del menú)

**Interfaces:**
- Consumes:
  - `GET` y `PUT /api/usuarios/{idUsu}/ausencias` (Tarea 23);
  - `UsuarioVista.ausenteHoy`, `ausenciaDesde` y `ausenciaHasta`;
  - los tipos de la 26.
- Produces:
  - `RequiereAdminORendimiento` en `gestion/rutas.tsx`;
  - `columnasUsuarios({..., soloHorario})`;
  - `ChipHorario`, `useAusencias(idUsu, mes)`, `useCambiarAusencias()` y `DiasNoViene`;
  - en `ausencias.ts`: `mesDe`, `rangoMes`, `semanasDelMes`, `chipAusencia`, `textoTramo`, `resumenPendiente` y `motivoHoy`.

**Lo que manda es el prototipo** (`docs/superpowers/specs/assets/2026-12-18-ausencias-prototipo.html`): sus textos, sus colores y
cómo se comporta. Dos cosas del prototipo **no** se hacen (Imad): el rango con Mayúsculas y los campos «desde/hasta».

Colores del prototipo, como clases arbitrarias de Tailwind:
- ausencia: texto `#9a3412`, fondo `#fde4d3`, borde `#f4b48c`;
- horario: texto `#0f766e`, fondo `#d5f3ef`.

Si `tailwind.config` o `index.css` ya tienen nombres para ellos, se usan esos.

- [ ] **Step 1: Pruebas de `ausencias.ts` que fallan**

`src/modules/gestion/usuarios/ausencias.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { chipAusencia, motivoHoy, rangoMes, resumenPendiente, semanasDelMes, textoTramo } from './ausencias'

describe('ausencias', () => {
  it('rango del mes para la API', () => {
    expect(rangoMes('2026-12')).toEqual({ desde: '2026-12-01', hasta: '2026-12-31' })
  })

  it('semanas de lunes a domingo, con huecos', () => {
    const s = semanasDelMes('2026-12')          // el 1 es martes
    expect(s[0]).toEqual([null, '2026-12-01', '2026-12-02', '2026-12-03', '2026-12-04', '2026-12-05', '2026-12-06'])
    expect(s.at(-1)?.[3]).toBe('2026-12-31')    // jueves
  })

  it('etiqueta de la lista: hoy o el próximo tramo', () => {
    expect(chipAusencia({ ausenteHoy: true, ausenciaDesde: '2026-12-18', ausenciaHasta: '2026-12-18' })).toBe('No viene hoy')
    expect(chipAusencia({ ausenteHoy: false, ausenciaDesde: '2026-12-22', ausenciaHasta: '2027-01-05' })).toBe('No viene 22/12 – 05/01')
    expect(chipAusencia({ ausenteHoy: false, ausenciaDesde: '2026-12-22', ausenciaHasta: '2026-12-22' })).toBe('No viene 22/12')
    expect(chipAusencia({ ausenteHoy: false, ausenciaDesde: null, ausenciaHasta: null })).toBeNull()
  })

  it('tramos de la lista «Días marcados»', () => {
    expect(textoTramo({ desde: '2026-12-22', hasta: '2027-01-05', dias: 9 }, '2026-12-18')).toBe('22/12 – 05/01 · 9 días')
    expect(textoTramo({ desde: '2026-12-10', hasta: '2026-12-10', dias: 1 }, '2026-12-18')).toBe('10/12 · 1 día · pasado')
    expect(textoTramo({ desde: '2026-12-18', hasta: '2026-12-18', dias: 1 }, '2026-12-18')).toBe('18/12 · 1 día · hoy')
  })

  it('resumen de lo pendiente', () => {
    expect(resumenPendiente(new Set(['2026-12-22', '2026-12-23']), new Set(['2026-12-17']))).toBe('marcar 2 días · quitar 1')
    expect(resumenPendiente(new Set(['2026-12-22']), new Set())).toBe('marcar 1 día')
    expect(resumenPendiente(new Set(), new Set())).toBe('Sin cambios')
  })

  it('por qué no se puede «Hoy no viene»', () => {
    const base = { ausencias: [], trabajados: [], festivos: [], sinHorario: [], tramos: [], desdeHoy: 0 }
    expect(motivoHoy(base, '2026-12-18')).toBe('Lo marca y lo guarda al momento: sale del reparto de glass de hoy.')
    expect(motivoHoy({ ...base, sinHorario: ['2026-12-18'] }, '2026-12-18')).toBe('Hoy no trabaja según su horario.')
    expect(motivoHoy({ ...base, festivos: ['2026-12-18'] }, '2026-12-18')).toBe('Hoy no trabaja según su horario.')
    expect(motivoHoy({ ...base, ausencias: ['2026-12-18'] }, '2026-12-18')).toBe('Hoy no viene. Para quitarlo, pulsa el 18 y guarda.')
    expect(motivoHoy({ ...base, trabajados: [{ fecha: '2026-12-18', primera: '9:15' }] }, '2026-12-18'))
      .toBe('Hoy ya ha registrado una reparación a las 9:15: sí ha venido.')
  })
})
```

Run: `npx vitest run src/modules/gestion/usuarios/ausencias.test.ts`
Expected: falla (no existe el módulo).

- [ ] **Step 2: `ausencias.ts`**

Funciones puras, con fechas ISO (`'2026-12-18'`) sin `Date` con zona, para que no cambien de día:
- `mesDe(iso)` → `'2026-12'`; `sumarMes(mes, n)`.
- `rangoMes(mes)` → `{desde, hasta}`.
- `semanasDelMes(mes)` → `(string | null)[][]`, de lunes a domingo.
- `chipAusencia(u: Pick<UsuarioVista, 'ausenteHoy' | 'ausenciaDesde' | 'ausenciaHasta'>)` →
  `'No viene hoy' | 'No viene dd/mm – dd/mm' | 'No viene dd/mm' | null`.
- `textoTramo(t, hoy)`: sufijos « · pasado» si `t.hasta < hoy` y « · hoy» si `t.desde <= hoy <= t.hasta`. «1 día» o «N días».
- `resumenPendiente(marcar, quitar)`.
- `motivoHoy(cal, hoy)`. Devuelve el motivo y, aparte, si el botón está activo: `puedeHoyNoViene(cal, hoy): boolean`, true
  solo cuando el texto es el de «Lo marca y lo guarda al momento…».

Para las fechas se usa la aritmética de `horario.ts` (`fmtFecha`, `diaAntes`, `hoyIso`). Si hace falta sumar días, se escribe
`sumarDias(iso, n)` con `Date.UTC`.

Run: `npx vitest run src/modules/gestion/usuarios/ausencias.test.ts`
Expected: verde.

- [ ] **Step 3: API**

En `api.ts`:

```ts
export const claveAusencias = (idUsu: number, mes: string) => [...CLAVE_USUARIOS, 'ausencias', idUsu, mes] as const

export function useAusencias(idUsu: number, mes: string): UseQueryResult<CalendarioAusencias> {
  return useQuery({
    queryKey: claveAusencias(idUsu, mes),
    queryFn: async () => {
      const { desde, hasta } = rangoMes(mes)
      const { data } = await api.GET('/api/usuarios/{idUsu}/ausencias', { params: { path: { idUsu }, query: { desde, hasta } } })
      return data!
    },
    meta: { silenciarError: true },
  })
}

/** Marcar y quitar días. Sin Idempotency-Key: repetirlo deja lo mismo (el servidor solo escribe lo que cambia). Recarga la
 *  lista (las etiquetas) y el calendario, que cuelgan de CLAVE_USUARIOS. */
export function useCambiarAusencias(): UseMutationResult<void, Error, { idUsu: number; marcar: string[]; quitar: string[] }> {
  const recargar = useRecargaUsuarios()
  return useMutation({
    mutationFn: async ({ idUsu, marcar, quitar }) => {
      await api.PUT('/api/usuarios/{idUsu}/ausencias', { params: { path: { idUsu } }, body: { marcar, quitar } })
    },
    meta: { silenciarError: true },
    onSuccess: recargar,
  })
}
```

Al montar la página, la sesión RENDIMIENTO pide `GET /api/usuarios`, que desde la Tarea 23 le responde. Comprobar que
`UsuariosPage` no pide nada más que sea solo de ADMIN: por ejemplo, `tiene-historial` solo se pide al pulsar la papelera, y
RENDIMIENTO no la tiene.

- [ ] **Step 4: Ruta, menú y tabla (pruebas que fallan)**

En `rutas.test.tsx`:

```tsx
it('RENDIMIENTO entra en Usuarios pero no en Logs', async () => {
  // con SESION_RENDIMIENTO: /gestion/usuarios pinta la página; /gestion/logs vuelve a /reparaciones con el aviso
})
```

En la prueba de `navegacion.ts`:

```ts
it('RENDIMIENTO sin ADMIN ve Gestión con solo Usuarios', () => {
  const g = gruposNav(SESION_RENDIMIENTO).find((x) => x.id === 'gestion')
  expect(g?.enlaces.map((e) => e.label)).toEqual(['Usuarios'])
})
```

En `UsuariosPage.test.tsx`, con `SESION_RENDIMIENTO` y dos usuarios de ejemplo. Uno es técnico, con horario propio y
`ausenteHoy: true`; el otro es de logística.

```tsx
it('RENDIMIENTO ve la misma tabla con solo el reloj y sin el alta', async () => {
  renderPagina(SESION_RENDIMIENTO)
  const fila = (await screen.findByText('Técnico A')).closest('tr')!
  expect(within(fila).getByRole('button', { name: 'Horario y días que no viene' })).toBeInTheDocument()
  expect(within(fila).queryByRole('button', { name: /Cambiar roles/ })).not.toBeInTheDocument()
  expect(within(fila).queryByRole('button', { name: 'Eliminar' })).not.toBeInTheDocument()
  expect(within(fila).queryByRole('button', { name: /Desactivar|Activar/ })).not.toBeInTheDocument()
  expect(screen.queryByRole('button', { name: 'Registrar' })).not.toBeInTheDocument()
  expect(within(fila).getByText('No viene hoy')).toBeInTheDocument()
})

it('la etiqueta del horario explica el horario al pasar, al enfocar o al tocar', async () => {
  const user = userEvent.setup()
  renderPagina(SESION_ADMIN)
  const chip = await screen.findByRole('button', { name: /Horario propio/ })
  await user.click(chip)
  expect(await screen.findByText('Horario propio desde el 01/09/2026')).toBeInTheDocument()
  expect(screen.getByText(/Semana: \d+(,\d)? h \(el taller, 40 h\)/)).toBeInTheDocument()
})
```

`renderPagina` es el ayudante que ya tenga la prueba; si no lo hay, se crea con `renderConProviders` y `server.use` para
`GET */api/usuarios`. Los textos de la etiqueta de la tabla (`Técnico A`, la fecha y los días) son inventados.

Run: `npx vitest run src/modules/gestion src/app/shell 2>&1 | tail -30`
Expected: fallan las nuevas.

- [ ] **Step 5: Ruta, menú, tabla y etiquetas**

`gestion/rutas.tsx`: `RequiereAdminORendimiento`, igual que `RequiereAdmin` pero con
`tiene(sesion, 'ADMIN') || tiene(sesion, 'RENDIMIENTO')`.

`router.tsx`: `/gestion/usuarios` y la redirección de `/gestion/tecnicos` pasan a un bloque con `<RequiereAdminORendimiento />`.
`/gestion/logs` se queda en `<RequiereAdmin />`.

`navegacion.ts`:

```ts
  if (tiene(sesion, 'ADMIN')) {
    grupos.push({ id: 'gestion', titulo: 'Gestión', enlaces: [
      { to: '/gestion/usuarios', label: 'Usuarios', icono: UserCog },
      { to: '/gestion/logs', label: 'Logs', icono: ScrollText },
    ] })
  } else if (tiene(sesion, 'RENDIMIENTO')) {
    grupos.push({ id: 'gestion', titulo: 'Gestión', enlaces: [{ to: '/gestion/usuarios', label: 'Usuarios', icono: UserCog }] })
  }
```

El javadoc de la cabecera dice «Gestión: ADMIN entero; RENDIMIENTO, solo Usuarios (spec §9.2)».

`textos.ts`:
- `TOOLTIP_HORARIO = 'Horario y días que no viene'`;
- `MSG_ERROR_AUSENCIAS = 'No se pudieron guardar los días.'`;
- los textos del prototipo que use más de un fichero.

`columnas.tsx`:
- `Acciones` gana `soloHorario?: boolean`. Con `soloHorario`, la celda de acciones solo pinta el reloj si el usuario tiene TECNICO,
  y nada si no lo tiene. Sin `soloHorario`, todo como antes.
- La celda del nombre pinta debajo, en una fila con `flex-wrap` y `gap-1`:
  - `<ChipHorario u={u} />` si tiene horario propio;
  - la etiqueta de ausencia si `chipAusencia(u)` no es null: `rounded-full px-2 text-[10.5px] font-bold` en los colores de
    ausencia, con el icono `CalendarX` de lucide a 11 px.

`ChipHorario.tsx`: la etiqueta de antes, ahora como `button type="button"` dentro de un `Popover` de `@/shared/ui/popover`:
- se abre al pasar el ratón (`onPointerEnter` y `onPointerLeave`, solo con `pointerType === 'mouse'`), al enfocar y al pulsar;
- `aria-label` = «Horario propio: {etiquetaHorario(dias)}»;
- contenido:

```tsx
<PopoverContent className="w-auto max-w-[min(320px,calc(100vw-2rem))] p-3 text-[12px]">
  <p className="font-bold">{`Horario propio desde el ${fmtFecha(u.horarioDesde)}`}</p>
  {dias.map((f, i) => f && <p key={i}>{`${NOMBRES_DIA[i]}: ${f.entrada}–${f.salida} · ${fmtHoras(horasDia(f))}`}</p>)}
  {libres.length > 0 && <p>{`No trabaja: ${libres.join(', ')}`}</p>}
  <p className="mt-1 text-azul-gris">{`Semana: ${fmtHoras(horasSemana(dias))} (el taller, ${fmtHoras(HORAS_SEMANA_TALLER)})`}</p>
</PopoverContent>
```

Las horas van como en el prototipo: «8:30–13:00 · 4,5 h». Si `fmtHoras` o la franja pintan con otro formato, se usa el de
`horario.ts`, que ya es el de la 1.11.0.

`UsuariosPage.tsx`:
- `const admin = tiene(sesion, 'ADMIN')`.
- El bloque del alta (campos, `CasillasRoles` y «Registrar») solo se pinta con `admin`. La línea `p role="alert"` de los errores
  se queda fuera de esa condición.
- `columnasUsuarios({ ..., soloHorario: !admin })`.

Run: `npx vitest run src/modules/gestion src/app/shell 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 6: «Días que no viene» (pruebas que fallan)**

`src/modules/gestion/usuarios/DiasNoViene.test.tsx`, con `hoy = '2026-12-18'` (viernes) y msw:
- `GET */api/usuarios/5/ausencias` responde, para diciembre:
  - `ausencias ['2026-12-10']`;
  - `trabajados [{fecha:'2026-12-17', primera:'9:15'}]`;
  - `festivos ['2026-12-25']`;
  - los sábados y domingos en `sinHorario`;
  - `tramos [{desde:'2026-12-10', hasta:'2026-12-10', dias:1}]`;
  - `desdeHoy 0`.
- `PUT */api/usuarios/5/ausencias` guarda el cuerpo en una variable.

```tsx
it('marca días uno a uno, enseña lo pendiente y guarda con Guardar', async () => {
  const user = userEvent.setup()
  render()   // <DiasNoViene usuario={TEC} hoy="2026-12-18" onPendiente={vi.fn()} />
  await user.click(await screen.findByRole('button', { name: /22 de diciembre/ }))
  await user.click(screen.getByRole('button', { name: /23 de diciembre/ }))
  await user.click(screen.getByRole('button', { name: /10 de diciembre/ }))   // estaba marcado: quitar
  expect(screen.getByText('marcar 2 días · quitar 1')).toBeInTheDocument()
  await user.click(screen.getByRole('button', { name: 'Guardar' }))
  await waitFor(() => expect(cuerpo).toEqual({ marcar: ['2026-12-22', '2026-12-23'], quitar: ['2026-12-10'] }))
  expect(await screen.findByText('Guardado. El panel y el reparto de glass ya lo tienen en cuenta.')).toBeInTheDocument()
})

it('Descartar deshace lo no guardado', async () => {
  const user = userEvent.setup()
  render()
  await user.click(await screen.findByRole('button', { name: /22 de diciembre/ }))
  await user.click(screen.getByRole('button', { name: 'Descartar' }))
  expect(screen.getByText('Sin cambios')).toBeInTheDocument()
})

it('los festivos y los días sin horario no se pueden pulsar', async () => {
  render()
  expect(await screen.findByRole('button', { name: /25 de diciembre/ })).toBeDisabled()
  expect(screen.getByRole('button', { name: /19 de diciembre/ })).toBeDisabled()
})

it('un día con trabajo avisa y no se marca', async () => {
  const user = userEvent.setup()
  render()
  await user.click(await screen.findByRole('button', { name: /17 de diciembre/ }))
  expect(screen.getByRole('alert')).toHaveTextContent('Ya ha registrado una reparación el 17/12 a las 9:15: ese día sí vino.')
  expect(screen.getByText('Sin cambios')).toBeInTheDocument()
})

it('«Hoy no viene» guarda hoy al momento', async () => {
  const user = userEvent.setup()
  render()
  await user.click(await screen.findByRole('button', { name: 'Hoy no viene' }))
  await waitFor(() => expect(cuerpo).toEqual({ marcar: ['2026-12-18'], quitar: [] }))
  expect(await screen.findByText('Técnico A no viene hoy: sale del reparto de glass y en el panel como «Ausente».')).toBeInTheDocument()
})

it('el error del servidor sale en la línea roja', async () => {
  // PUT responde 422 con el mensaje «El 22/12 es festivo.» (como en las otras pruebas de errores de esta carpeta)
})
```

En `HorarioDialog.test.tsx`:

```tsx
it('el interruptor cambia de hoja y enseña los días marcados de hoy en adelante', async () => {
  const user = userEvent.setup()
  // GET ausencias con desdeHoy 3
  render()
  expect(await screen.findByRole('button', { name: /Días que no viene/ })).toHaveTextContent('3')
  await user.click(screen.getByRole('button', { name: /Días que no viene/ }))
  expect(screen.getByRole('button', { name: 'Hoy no viene' })).toBeInTheDocument()
})

it('cerrar con días sin guardar pregunta', async () => {
  const user = userEvent.setup()
  render()
  await user.click(await screen.findByRole('button', { name: /Días que no viene/ }))
  await user.click(await screen.findByRole('button', { name: /22 de diciembre/ }))
  await user.keyboard('{Escape}')
  expect(await screen.findByText('Hay días sin guardar. ¿Cerrar y descartarlos?')).toBeInTheDocument()
})
```

Las pruebas que buscaban el título «Horario de …» pasan a buscar el nombre y la línea del prototipo:
«{usuario} · se usa para su carga de trabajo, el reparto automático de glass y las estadísticas».

Run: `npx vitest run src/modules/gestion/usuarios 2>&1 | tail -30`
Expected: fallan las nuevas.

- [ ] **Step 7: `DiasNoViene` y el interruptor**

`DiasNoViene.tsx`:
- **Props:** `{ usuario: UsuarioVista; hoy: string; onPendiente: (hay: boolean) => void }`.
- **Estado:**
  - `mes`, que empieza en `mesDe(hoy)`;
  - `marcar` y `quitar`, dos `Set<string>`;
  - `aviso`: la línea roja (`role="alert"`) para el aviso del día con trabajo y los errores del servidor;
  - `hecho`: la línea verde de «Guardado…» y «… no viene hoy…».
  - Cada vez que cambian `marcar` o `quitar` se llama a `onPendiente(marcar.size + quitar.size > 0)`.
- **Datos:** `useAusencias(usuario.idUsu, mes)`. Al cambiar de mes con ‹ y ›, lo pendiente se queda: los `Set` guardan fechas, no
  meses.
- **De arriba abajo, como en el prototipo:**
  1. La nota: «Días enteros que no viene (vacaciones, baja, no se presenta). Ese día sale como «Ausente» en el panel, el
     reparto automático de glass no le da nada y no cuenta como jornada en su nivel.»
  2. La fila «Hoy no viene»: botón (activo solo si `puedeHoyNoViene`) y `motivoHoy` al lado. Al pulsarlo hace
     `PUT {marcar:[hoy], quitar:[]}`. Si va bien, pinta «{nombre} no viene hoy: sale del reparto de glass y en el panel como
     «Ausente».» y quita `hoy` de lo pendiente si estaba.
  3. La navegación del mes: ‹, «diciembre de 2026» y ›.
  4. La rejilla: `grid grid-cols-7 gap-1`, sin anchos fijos (siete columnas fluidas), con cabeceras L M X J V S D. Cada día es un
     `button`:
     - `aria-label` con la fecha larga y su estado: «22 de diciembre, no viene», «17 de diciembre, trabajó a las 9:15»,
       «25 de diciembre, festivo»…;
     - `disabled` si es festivo o está en `sinHorario`;
     - festivo y sin horario van rayados (`bg-[repeating-linear-gradient(...)]`), con «festivo» o «sin horario» en letra
       pequeña; los fines de semana van sin texto;
     - marcado: fondo y borde de ausencia y «no viene»;
     - pendiente de marcar: borde discontinuo y «no viene»;
     - pendiente de quitar: borde discontinuo y «quitar»;
     - con trabajo: «● 9:15»;
     - hoy: con contorno.
  5. La leyenda del prototipo.
  6. La lista «Días marcados»: `cal.tramos` con `textoTramo`. Si no hay ninguno, «Ninguno».
  7. El pie:
     - `resumenPendiente` a la izquierda;
     - «Descartar», que vacía lo pendiente y el aviso;
     - «Guardar», que hace `PUT` con `[...marcar].sort()` y `[...quitar].sort()`, deshabilitado sin cambios o mientras guarda;
     - si va bien: vacía, pinta «Guardado. El panel y el reparto de glass ya lo tienen en cuenta.» y el calendario se recarga
       solo (cuelga de `CLAVE_USUARIOS`);
     - si va mal: `mensajeInline(e, MSG_ERROR_AUSENCIAS, [404, 409, 422])` en la línea roja.
- **Al pulsar un día:**
  - si tiene trabajo y no está marcado, pinta en la línea roja «Ya ha registrado una reparación el {dd/mm} a las {primera}: ese
    día sí vino.» y no hace nada más;
  - si está marcado, entra o sale de `quitar`;
  - si no, entra o sale de `marcar`.
  - En todos los casos se borra la línea verde.

`HorarioDialog.tsx`:
- **Cabecera:**
  - el título pasa a `{usuario.nombre}`;
  - la descripción es la del prototipo;
  - debajo, el interruptor: dos botones con `aria-pressed`, «⏱ Horario» y «📅 Días que no viene», este último con una
    insignia con `desdeHoy` si es mayor que 0. `desdeHoy` sale de `useAusencias(idUsu, mesDe(hoy))`, la misma consulta que usa
    la hoja.
- **Hojas:** las dos están montadas y la que no se ve lleva `hidden`. Así lo pendiente no se pierde al cambiar de hoja. La hoja
  «Horario» es el contenido de antes, sin cambios.
- **Cerrar:** `onOpenChange(false)` con días pendientes abre un `ConfirmDialog`: «Hay días sin guardar. ¿Cerrar y descartarlos?»,
  con «Cerrar sin guardar» y «Seguir aquí».
- **En el móvil:** `DialogContent` ocupa toda la pantalla, con
  `max-md:h-dvh max-md:max-h-none max-md:w-screen max-md:max-w-none max-md:rounded-none`. El escritorio sigue con
  `max-w-[min(560px,calc(100%-2rem))]`.

Run:
```bash
npx tsc --noEmit && npx vitest run src/modules/gestion 2>&1 | tail -20
```
Expected: verde.

- [ ] **Step 8: Comprobación visual**

Con `npm run dev`, como ADMIN y como RENDIMIENTO, a 1280 y a 390 px. Abrir el prototipo al lado y comparar:
- la tabla con las etiquetas;
- el tooltip del horario, con el ratón, con Tab y tocando;
- las dos hojas;
- marcar, quitar, Guardar, Descartar y «Hoy no viene»;
- el aviso del día con trabajo;
- cerrar con días pendientes.

A 390, el calendario no desborda y la ventana ocupa toda la pantalla.

- [ ] **Step 9: Commit**

```bash
VITEST_MAX_WORKERS=3 npm run check 2>&1 | tail -8
git add -A src
git commit -m "feat(usuarios): Usuarios para RENDIMIENTO con solo el reloj, etiquetas de horario y ausencia, y calendario de dias que no viene"
```

---

### Task 28: El panel: «Ausente» abajo (web)

**Cambia código de:** Tarea 15 (`panel/FilaTecnico.tsx`, `panel/PanelCarga.tsx` y `carga.ts`).

**Files:**
- Modify: `src/modules/taller/asignaciones/{carga.ts,panel/FilaTecnico.tsx,panel/PanelCarga.tsx}`
- Test: `src/modules/taller/asignaciones/{carga.test.ts,panel/PanelCarga.test.tsx,panel/FilaTecnico.test.tsx}` (los que ya haya)

**Interfaces:**
- Consumes: `FilaCarga.ausente` (Tareas 24 y 26).
- Produces: `separarAusentes(filas): { presentes: FilaCarga[]; ausentes: FilaCarga[] }` y `TOOLTIP_AUSENTE` en `carga.ts`.

- [ ] **Step 1: Pruebas que fallan**

En `carga.test.ts`:

```ts
it('los ausentes van aparte y los presentes siguen ordenados por carga', () => {
  const filas = [fila({ idTec: 1, pctHecho: 10 }), fila({ idTec: 2, ausente: true }), fila({ idTec: 3, pctHecho: 80 })]
  const { presentes, ausentes } = separarAusentes(ordenarPorCarga(filas))
  expect(presentes.map((f) => f.idTec)).toEqual(ordenarPorCarga(filas).filter((f) => !f.ausente).map((f) => f.idTec))
  expect(ausentes.map((f) => f.idTec)).toEqual([2])
})
```

`fila()` es el ayudante que ya tenga la prueba; si no lo hay, un `FilaCarga` de ejemplo con `ausente: false`.

En `PanelCarga.test.tsx`:

```tsx
it('quien no viene hoy sale abajo, bajo «No vienen hoy», sin barras', async () => {
  // carga-tecnicos con Técnico A (presente) y Técnico B (ausente: true), para LOGISTICA
  renderPanel()
  const lista = await screen.findByRole('list', { name: 'Carga por técnico' })
  const items = within(lista).getAllByRole('listitem')
  expect(items.at(-1)).toHaveTextContent('Técnico B')
  expect(items.at(-1)).toHaveTextContent('Ausente')
  expect(within(items.at(-1)!).getByText('No viene hoy')).toBeInTheDocument()
  expect(screen.getByText('No vienen hoy')).toBeInTheDocument()
})

it('sin ausentes no sale el separador', async () => {
  renderPanel()
  await screen.findByRole('list', { name: 'Carga por técnico' })
  expect(screen.queryByText('No vienen hoy')).not.toBeInTheDocument()
})
```

Las pruebas que ya hay de `FilaCarga` necesitan `ausente: false` en sus datos de ejemplo. Para encontrarlas:
`grep -rln "puntosCien\|sinJornada" src --include=*.test.*`.

Run: `npx vitest run src/modules/taller/asignaciones 2>&1 | tail -20`
Expected: fallan las nuevas.

- [ ] **Step 2: Implementación**

`carga.ts`:

```ts
/** Hoy no viene (spec §12.1 y §17): abajo, aparte, para todos los roles. */
export function separarAusentes(filas: FilaCarga[]): { presentes: FilaCarga[]; ausentes: FilaCarga[] } {
  return { presentes: filas.filter((f) => !f.ausente), ausentes: filas.filter((f) => f.ausente) }
}

export const TOOLTIP_AUSENTE = 'No viene hoy.\nEl reparto automático de glass no le da nada hoy.\nSe le puede asignar a mano.'
```

`cuantosAlta` y `altoMiniBarra` no cuentan a los ausentes. Sus filas llegan con los % a 0, pero se excluyen igualmente de forma
explícita.

`FilaTecnico.tsx`, con `fila.ausente`:
- el nombre igual, en su `w-[100px]`;
- en lugar de las dos barras, `<span className="flex-1 text-[12px] italic text-azul-gris">No viene hoy</span>`;
- en lugar de la columna de cifras, la etiqueta «Ausente» (`rounded-full px-2 text-[10.5px] font-bold`, colores de ausencia),
  dentro de la misma caja de ancho (`w-[58px]`, o `w-[96px] max-md:w-[58px]` con puntos) para que las columnas cuadren;
- toda la fila con `opacity-55`;
- el `title`: `TOOLTIP_AUSENTE`, más la línea de «Click: ver sus asignaciones» si es pulsable, como las demás.

`PanelCarga.tsx`, en `Ventana`:
- `const { presentes, ausentes } = separarAusentes(filas)`;
- el `ul` pinta los presentes y, si hay ausentes, después:
  - un `li` sin `FilaTecnico` con el separador
    `<span className="text-[10px] font-semibold tracking-wide text-azul-gris uppercase">No vienen hoy</span>` y una raya
    (`aria-hidden`);
  - los ausentes con `FilaTecnico`.
- El atenuado al pasar el ratón (`group-hover/carga`) no se aplica al `li` del separador.
- En la pastilla minimizada, los ausentes van al final con la mini barra gris de 2 px.

El modal «Asignar trabajos» no cambia: usa `carga-tecnicos` y un ausente sale con 0 %. Se le puede asignar a mano (spec §17).

Run:
```bash
npx tsc --noEmit && npx vitest run src/modules/taller 2>&1 | tail -20
```
Expected: verde.

- [ ] **Step 3: Comprobación visual y commit**

Con `npm run dev` y un ausente de ejemplo (msw o la base local):
- el panel a 1280 px, con y sin RENDIMIENTO, y a 390 px;
- la fila «Ausente» abajo en los dos tamaños.

Compararlo con el panel del prototipo `2026-12-18-ausencias-prototipo.html`.

```bash
VITEST_MAX_WORKERS=3 npm run check 2>&1 | tail -8
git add -A src
git commit -m "feat(carga): quien no viene hoy sale abajo como Ausente, bajo No vienen hoy"
```

---

## Cambios del 21/12 (Tareas 29-32)

El 21/12 se trajo `main` a las ramas (servidor `9719a5c` + fix `8a19710`, web `a0d9e43`, raíz `8560a7c0`; informe
`.superpowers/sdd/merge-main-report.md`, revisión `.superpowers/sdd/merge-main-review.md`). Con él entró la **1.15.0
«Estadísticas, subproyecto 1»**, en producción desde el 21/12 a las 11:55. Lleva su propio `estadisticas.Papel` de cinco valores
(`REPARACION, CRISTAL, POSVENTA, APOYO, NO_CUENTA`) y la «Línea de cristal» aparte. El merge dejó un **puente**:
`rendimiento.Grupo` saca Taller/Apoyo de los cinco papeles, el PUT del papel acepta además `TALLER`, y la web tiene
`grupoDePapel()`.

Decisiones de Imad (21/12):
1. **Esta versión también pasa las Estadísticas de la 1.15.0 a un solo equipo**, Taller/Apoyo, con la escala de glass, marco
   y láser igualada cada mes (§10.3). Todo sale junto y no habrá una 1.15.x.
2. **Conversión del papel:** REPARACION y CRISTAL → `TALLER`; APOYO, NO_CUENTA y POSVENTA → `APOYO`. Después, Imad cambia a
   mano a quien haga falta.
3. **La calibración y la igualación de la primera hora tras el despliegue se quedan como están** (spec §10.1, «arranque
   automático»). Cambian todas las cifras de Estadísticas y se pierde la coincidencia de la 1.15.0 con el programa externo
   (1 493 de 1 510). Se documenta (Tarea 32) y se vigila en el despliegue (Tarea 21). Lo que Imad quiera conservar lo fija a
   mano nada más desplegar.

La migración `sql/migracion-carga-puntos.sql` **no está desplegada en ningún sitio**, pero ahora va contra una base que ya
tiene la 1.15.0. En esa base:
- `Tecnico.PAPEL_ESTADISTICA` existe con cinco valores;
- `Dificultad_puntos` ya es `DECIMAL(5,3)` con las 21 claves v7;
- los festivos ya están.

La migración de hoy falla en el `ADD COLUMN`, y sus `UPDATE … PUNTOS = CASE` y `ON DUPLICATE KEY UPDATE PUNTOS` pisarían
lo que el admin haya cambiado desde la 1.15.0. Se reescribe en la Tarea 29.

**Orden:** 29 → 30 → 31 → 32 → **21** (la última, ampliada).

**Dependencias:**
- La 30 usa los valores `TALLER`/`APOYO` que deja la 29 en la base. Las pruebas no tocan la base, así que la 30 no espera a
  que la 29 se pruebe en preprod.
- La 31 sincroniza el contrato que deja la 30.
- La 32 describe lo que hacen la 29, la 30 y la 31.
- La 21 (E2E, prueba visual, guion) va sobre todo lo anterior.

**Reglas de siempre:** repos públicos (datos inventados, sin nombres reales ni cifras de la empresa), commits sin
`Co-Authored-By`, regla del móvil, límite de 15 s, E2E solo en preprod, `VITEST_MAX_WORKERS=3`, toda `@SpringBootTest` con
`@MockBean AusenciaDAO`.

### Task 29: Migración para una base con la 1.15.0, vuelta atrás y comprobación (servidor)

**Cambia código de:** Tarea 1 (migración y `crear_bd.sql`), 22 (papel en la migración), 23 (`Ausencia`) y 25
(`Igualacion_glass`).

**Leer antes:**
- `sql/migracion-carga-puntos.sql` (la de hoy);
- `sql/migracion-estadisticas-base.sql` (la de la 1.15.0, ya en producción: su vista previa y el `lock_wait_timeout`);
- `sql/crear_bd.sql`, líneas de `Tecnico`, `Usuario_Rol`, `Dificultad_puntos`, `Parametro` y las cuatro tablas nuevas;
- `src/test/java/com/reparaciones/servidor/nsys/DdlTallerTest.java` (la forma de las pruebas sobre el texto de `sql/`);
- `rendimiento/CalibracionFilas.MEDIBLES` e `IgualacionGlass.CLAVES` (las claves que calcula el ERP);
- en el guion de preprod `C:\Users\dev\Documents\Apuntes\preprod\carga-puntos-preprod.md`, el P0, el P1, el P2 y la
  «Vuelta atrás».

**Files** (worktree `C:\Users\dev\Documents\wt\servidor-carga-puntos`):
- Modify: `sql/migracion-carga-puntos.sql` (entera)
- Create: `sql/vuelta-atras-carga-puntos.sql`
- Create: `sql/comprobar-carga-puntos.sql`
- Modify: `sql/crear_bd.sql`, línea 84-87 (`Tecnico.PAPEL_ESTADISTICA`)
- Modify: `docs/schema.md` (`Tecnico`, `Dificultad_puntos` y las tablas de respaldo)
- Create: `src/test/java/com/reparaciones/servidor/rendimiento/MigracionCargaPuntosTest.java`
- Modify (fuera de los repos, en disco): `C:\Users\dev\Documents\Apuntes\preprod\carga-puntos-preprod.md` (P0, P1, P2 y
  «Vuelta atrás»)

**Interfaces:**
- Consumes:
  - la base que deja la 1.15.0: `Tecnico.PAPEL_ESTADISTICA ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT
    NULL DEFAULT 'REPARACION'`, `Dificultad_puntos (CLAVE, PUNTOS DECIMAL(5,3), UPDATED_AT)` con las 21 claves, y
    `Usuario_Rol.ROL ENUM('TECNICO','LOGISTICA','ADMIN')`;
  - `Valores.v7().mapa()`, `CalibracionFilas.MEDIBLES` e `IgualacionGlass.CLAVES` (solo en la prueba).
- Produces:
  - `Tecnico.PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'`, la columna que leen las Tareas 30 y 31;
  - las tablas de respaldo `Tecnico_papel_antes (ID_TEC, PAPEL_ESTADISTICA, GUARDADO_AT)` y
    `Dificultad_puntos_antes (CLAVE, PUNTOS)`;
  - `Dificultad_puntos` con `PUNTOS_ERP, A_MANO, MINUTOS, CASOS, CALCULADO_AT`, y `A_MANO = TRUE` en lo que el admin cambió;
  - `Usuario_Rol.ROL` con `'RENDIMIENTO'`;
  - las tablas `Carga_estimacion`, `Objetivo_mes`, `Ausencia` e `Igualacion_glass`, y los `Parametro` `OBJ_*`. Son las de
    siempre, sin cambios.

**Qué hace la migración nueva, en este orden:**
1. **Tabla temporal `Valores_v7`** con las 21 claves. Es la única copia de la v7 en el fichero: la usan la vista previa, el
   alta de las claves que falten y la marca «a mano». Por eso el fichero se lanza **entero y en una sola sesión**.
2. **Vista previa** (solo lee): tipo de la columna, recuento por papel (con los activos), en qué quedará cada uno, reparto
   por técnico (solo `ID_TEC`, `ACTIVO` y papel), valores de `Dificultad_puntos` frente a la v7, claves que faltan, ENUM de
   roles y tablas nuevas que ya hubiera.
3. **Guardar antes de cambiar nada:** `CREATE TABLE Tecnico_papel_antes AS SELECT …` y `CREATE TABLE Dificultad_puntos_antes
   AS SELECT …`, **sin `IF NOT EXISTS`**. Si alguna ya existe, el cliente `mariadb` se para en ese error y no toca nada. Si
   la base no tiene la 1.15.0, también se para ahí (no existe la columna).
4. Rol `RENDIMIENTO`.
5. **Papel:**
   - `MODIFY` a seis valores (los cinco más `TALLER`), con `DEFAULT 'TALLER'`;
   - `UPDATE` con la conversión de Imad;
   - `MODIFY` a `ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'`.
   Si quedara algún valor raro, el último `MODIFY` falla (modo estricto) y se para.
6. **`Dificultad_puntos`:**
   - las cinco columnas con `ADD COLUMN IF NOT EXISTS`;
   - `INSERT IGNORE` de las claves que falten, con su v7. Ningún `UPDATE … SET PUNTOS`.
7. **Marca «a mano»** de lo que el admin cambió desde la 1.15.0: en las claves que calcula el ERP (las medibles y las tres
   igualadas), si `PUNTOS` no es la v7 ni el último valor del ERP. Sin esta marca, la primera calibración o igualación lo
   pisaría (spec §10: «lo puesto a mano manda»). Es lo mismo que hace hoy el PUT antiguo (`ValoresDificultadService.guardar`
   → `fijarAMano`).
8. Tablas nuevas con `CREATE TABLE IF NOT EXISTS` (los mismos cuerpos que `crear_bd.sql`) y sus filas con `INSERT IGNORE`.
   **Sin festivos:** ya los trae la 1.15.0.
9. **Comprobación.**

Desde el paso 4, todo se puede relanzar. Si se para a medias después del paso 3, la cabecera del fichero dice qué hacer.

- [ ] **Step 1: Pruebas sobre el texto que fallan**

`src/test/java/com/reparaciones/servidor/rendimiento/MigracionCargaPuntosTest.java`. Escribirla con Write: lleva barras
invertidas en expresiones regulares.

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Valores;
import org.junit.jupiter.api.Test;

import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.*;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import static org.junit.jupiter.api.Assertions.*;

/** sql/migracion-carga-puntos.sql sobre una base con la 1.15.0, su vuelta atrás y su comprobación (no hay base embebida: se
 *  prueba el texto, como DdlTallerTest). Secciones: «-- 0)», «-- 1) Vista previa», «-- 2) Migración», «-- 3) Comprobación». */
class MigracionCargaPuntosTest {

    static String leer(String f) throws Exception { return Files.readString(Path.of("sql", f), StandardCharsets.UTF_8); }

    /** Sentencias sin comentarios «--», en orden, con los espacios juntados. */
    static List<String> sentencias(String sql) {
        StringBuilder sin = new StringBuilder();
        for (String l : sql.split("\n")) {
            int c = l.indexOf("--");
            sin.append(c >= 0 ? l.substring(0, c) : l).append('\n');
        }
        List<String> out = new ArrayList<>();
        for (String s : sin.toString().split(";")) {
            String t = s.strip().replaceAll("\\s+", " ");
            if (!t.isEmpty()) out.add(t);
        }
        return out;
    }

    /** Lo que hay entre la marca de una sección y la siguiente «-- N)». */
    static String seccion(String sql, String marca) {
        int i = sql.indexOf(marca);
        assertTrue(i >= 0, "falta la sección " + marca);
        Matcher m = Pattern.compile("\n-- \\d\\)").matcher(sql);
        int fin = m.find(i + marca.length()) ? m.start() : sql.length();
        return sql.substring(i, fin);
    }

    static final Pattern ESCRIBE = Pattern.compile("^(ALTER|UPDATE|INSERT|DELETE|DROP|RENAME|CREATE(?! TEMPORARY))\\b",
            Pattern.CASE_INSENSITIVE);

    static int indice(List<String> s, String empieza) {
        for (int i = 0; i < s.size(); i++) if (s.get(i).startsWith(empieza)) return i;
        return fail("no está: " + empieza);
    }

    @Test void lasVistasPreviasYLaComprobacionNoEscriben() throws Exception {
        String mig = leer("migracion-carga-puntos.sql"), vuelta = leer("vuelta-atras-carga-puntos.sql");
        for (String trozo : List.of(seccion(mig, "-- 1) Vista previa"), seccion(mig, "-- 3) Comprobación"),
                seccion(vuelta, "-- 1) Vista previa"), seccion(vuelta, "-- 3) Comprobación"), leer("comprobar-carga-puntos.sql")))
            for (String s : sentencias(trozo))
                if (!s.startsWith("USE ") && !s.startsWith("SET SESSION")) assertFalse(ESCRIBE.matcher(s).find(), s);
    }

    @Test void loPrimeroQueEscribeEsGuardarElRepartoYLosValoresSinIfNotExists() throws Exception {
        List<String> s = sentencias(seccion(leer("migracion-carga-puntos.sql"), "-- 2) Migración"));
        assertTrue(s.get(0).startsWith("CREATE TABLE Tecnico_papel_antes AS SELECT ID_TEC, PAPEL_ESTADISTICA"), s.get(0));
        assertTrue(s.get(1).startsWith("CREATE TABLE Dificultad_puntos_antes AS SELECT CLAVE, PUNTOS"), s.get(1));
    }

    @Test void elPapelPasaPorSeisValoresYAcabaEnTallerYApoyo() throws Exception {
        List<String> s = sentencias(seccion(leer("migracion-carga-puntos.sql"), "-- 2) Migración"));
        String t = String.join(";\n", s);
        assertFalse(t.contains("ADD COLUMN PAPEL_ESTADISTICA") || t.contains("ADD COLUMN IF NOT EXISTS PAPEL_ESTADISTICA"));
        int seis = indice(s, "ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA','TALLER')");
        int conv = indice(s, "UPDATE Tecnico SET PAPEL_ESTADISTICA = CASE");
        int dos = indice(s, "ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'");
        assertTrue(seis < conv && conv < dos);
        assertEquals("UPDATE Tecnico SET PAPEL_ESTADISTICA = CASE"
                + " WHEN PAPEL_ESTADISTICA IN ('REPARACION','CRISTAL','TALLER') THEN 'TALLER'"
                + " WHEN PAPEL_ESTADISTICA IN ('APOYO','POSVENTA','NO_CUENTA') THEN 'APOYO'"
                + " ELSE PAPEL_ESTADISTICA END", s.get(conv));   // lo raro se queda y el último MODIFY se para
    }

    @Test void losValoresV7DelFicheroSonLosDelMotor() throws Exception {
        String ins = sentencias(leer("migracion-carga-puntos.sql")).stream()
                .filter(x -> x.startsWith("INSERT INTO Valores_v7")).findFirst().orElseThrow();
        Map<String, Double> leidos = new TreeMap<>();
        Matcher m = Pattern.compile("\\('([a-z_]+)', ([0-9.]+)\\)").matcher(ins);
        while (m.find()) leidos.put(m.group(1), Double.valueOf(m.group(2)));
        assertEquals(new TreeMap<>(Valores.v7().mapa()), leidos);
    }

    @Test void noPisaNingunValorDeDificultadPuntos() throws Exception {
        String t = String.join(";\n", sentencias(leer("migracion-carga-puntos.sql")));
        assertFalse(Pattern.compile("UPDATE Dificultad_puntos[^;]*SET[^;]*\\bPUNTOS\\s*=").matcher(t).find());
        assertFalse(t.contains("ON DUPLICATE KEY UPDATE"));
        assertTrue(t.contains("INSERT IGNORE INTO Dificultad_puntos (CLAVE, PUNTOS) SELECT CLAVE, V7 FROM Valores_v7"));
    }

    @Test void loCambiadoPorElAdminQuedaAManoSoloEnLasClavesQueCalculaElErp() throws Exception {
        String upd = sentencias(leer("migracion-carga-puntos.sql")).stream()
                .filter(x -> x.startsWith("UPDATE Dificultad_puntos d JOIN Valores_v7 v")).findFirst().orElseThrow();
        assertTrue(upd.contains("SET d.A_MANO = TRUE"));
        assertTrue(upd.contains("AND d.PUNTOS <> v.V7 AND (d.PUNTOS_ERP IS NULL OR d.PUNTOS <> d.PUNTOS_ERP)"));
        Matcher m = Pattern.compile("d\\.CLAVE IN \\(([^)]*)\\)").matcher(upd);
        assertTrue(m.find());
        Set<String> claves = new TreeSet<>();
        for (String c : m.group(1).split(",")) claves.add(c.strip().replace("'", ""));
        Set<String> erp = new TreeSet<>(CalibracionFilas.MEDIBLES.keySet());
        erp.addAll(IgualacionGlass.CLAVES);
        assertEquals(erp, claves);
    }

    @Test void loNuevoSePuedeRelanzar() throws Exception {
        for (String s : sentencias(seccion(leer("migracion-carga-puntos.sql"), "-- 2) Migración"))) {
            if (s.contains("ADD COLUMN")) assertEquals(s.split("ADD COLUMN", -1).length, s.split("ADD COLUMN IF NOT EXISTS", -1).length, s);
            if (s.startsWith("CREATE TABLE") && !s.contains("_antes AS SELECT")) assertTrue(s.startsWith("CREATE TABLE IF NOT EXISTS"), s);
            if (s.startsWith("INSERT INTO")) fail("sin IGNORE: " + s);
        }
    }

    @Test void soloNombraLaBaseEnElUse() throws Exception {
        for (String f : List.of("migracion-carga-puntos.sql", "vuelta-atras-carga-puntos.sql", "comprobar-carga-puntos.sql"))
            for (String s : sentencias(leer(f)))
                if (!s.equals("USE gestion_reparaciones")) assertFalse(s.contains("gestion_reparaciones"), f + ": " + s);
    }

    @Test void lasTablasNuevasYElPapelSonLosDeCrearBd() throws Exception {
        String mig = String.join(";\n", sentencias(leer("migracion-carga-puntos.sql")));
        String bd = String.join(";\n", sentencias(leer("crear_bd.sql")));
        for (String tabla : List.of("Carga_estimacion", "Objetivo_mes", "Ausencia", "Igualacion_glass")) {
            Matcher a = Pattern.compile("CREATE TABLE IF NOT EXISTS " + tabla + " (\\(.*?\\))(?=;|$)").matcher(mig);
            Matcher b = Pattern.compile("CREATE TABLE " + tabla + " (\\(.*?\\))(?=;|$)").matcher(bd);
            assertTrue(a.find() && b.find(), tabla);
            assertEquals(b.group(1), a.group(1), tabla);
        }
        assertTrue(bd.contains("PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER'"));
        assertFalse(bd.contains("'NO_CUENTA'"));
    }

    @Test void laVueltaAtrasSeParaSinCopiaYDeshaceEnOrden() throws Exception {
        List<String> s = sentencias(leer("vuelta-atras-carga-puntos.sql"));
        int primera = 0;
        while (s.get(primera).startsWith("USE ") || s.get(primera).startsWith("SET SESSION")) primera++;
        assertTrue(s.get(primera).startsWith("SELECT COUNT(*) AS GUARDADOS FROM Tecnico_papel_antes"), s.get(primera));
        int roles = indice(s, "DELETE FROM Usuario_Rol WHERE ROL = 'RENDIMIENTO'");
        int enumRoles = indice(s, "ALTER TABLE Usuario_Rol MODIFY ROL ENUM('TECNICO','LOGISTICA','ADMIN') NOT NULL");
        int valores = indice(s, "UPDATE Dificultad_puntos d JOIN Dificultad_puntos_antes a ON a.CLAVE = d.CLAVE SET d.PUNTOS = a.PUNTOS");
        int seis = indice(s, "ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA','TALLER')");
        int datos = indice(s, "UPDATE Tecnico t JOIN Tecnico_papel_antes a ON a.ID_TEC = t.ID_TEC SET t.PAPEL_ESTADISTICA = a.PAPEL_ESTADISTICA");
        int altas = indice(s, "UPDATE Tecnico SET PAPEL_ESTADISTICA = 'REPARACION' WHERE PAPEL_ESTADISTICA = 'TALLER'");
        int cinco = indice(s, "ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION'");
        int renombra = indice(s, "RENAME TABLE Tecnico_papel_antes TO Tecnico_papel_devuelto");
        assertTrue(primera < roles && roles < enumRoles && enumRoles < valores && valores < seis && seis < datos
                && datos < altas && altas < cinco && cinco < renombra);
    }
}
```

Run: `cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=MigracionCargaPuntosTest 2>&1 | tail -30`
Expected: falla. Faltan las secciones y los ficheros nuevos, hay `ADD COLUMN PAPEL_ESTADISTICA` y hay `UPDATE … SET PUNTOS`.

- [ ] **Step 2: `sql/migracion-carga-puntos.sql`, entera**

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-carga-puntos.sql — carga de técnicos por puntos (spec 2026-12-17-carga-por-puntos-design §11.1) sobre una
-- base que YA TIENE LA 1.15.0 (Estadísticas): Tecnico.PAPEL_ESTADISTICA de cinco valores, Dificultad_puntos DECIMAL(5,3)
-- con las 21 claves v7 y los festivos. Sin la 1.15.0 se para en el primer CREATE (no existe la columna).
-- Lanzarla ENTERA y en UNA sesión (mariadb ... < sql/migracion-carga-puntos.sql): usa una tabla temporal.
-- 0) Valores v7 de referencia (temporal). 1) Vista previa: COPIAR SU SALIDA AL GUION. 2) Migración. 3) Comprobación.
-- Lo primero que escribe son las copias Tecnico_papel_antes y Dificultad_puntos_antes (la vuelta atrás). Si ya existen, SE
-- PARA AHÍ sin tocar nada: ya se migró, o falta acabar una vuelta atrás (sql/vuelta-atras-carga-puntos.sql).
-- Si se para DESPUÉS de las copias (por ejemplo, Tecnico bloqueada: lock_wait_timeout), relanzar a partir de
-- «ALTER TABLE Usuario_Rol» en la misma sesión con la tabla temporal: todo lo de después se puede repetir.
-- Nunca pisa un valor de Dificultad_puntos: añade las claves que falten y deja «a mano» lo que el admin cambió.
-- En cualquier momento, sql/comprobar-carga-puntos.sql (solo lee).
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
-- Si Tecnico está bloqueada (consulta larga en horario), falla en 10 s en vez de poner en cola a todas las demás.
SET SESSION lock_wait_timeout = 10;

-- 0) Valores v7 de referencia (solo en esta sesión) ───────────────────────────
CREATE TEMPORARY TABLE Valores_v7 (CLAVE VARCHAR(20) NOT NULL PRIMARY KEY, V7 DECIMAL(5,3) NOT NULL);
INSERT INTO Valores_v7 (CLAVE, V7) VALUES
    ('bateria', 1.000), ('chasis', 3.000), ('pantalla', 1.500), ('glass', 0.625), ('marco', 0.625),
    ('puerto_carga', 1.500), ('camara', 0.700), ('face_id', 1.000), ('digitalizador', 1.000), ('tapa', 1.000),
    ('otro', 0.750), ('pulido', 0.750), ('laser', 0.250), ('abrir', 0.375), ('cerrar', 0.375), ('revision', 0.200),
    ('comb_segunda', 0.500), ('comb_bateria_chasis', 0.250), ('comb_tope_otro', 1.500), ('comb_tope_telefono', 4.000),
    ('union_dias', 3.000);

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT COLUMN_TYPE AS tipo_papel FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Tecnico' AND COLUMN_NAME = 'PAPEL_ESTADISTICA';   -- los cinco de la 1.15.0
SELECT PAPEL_ESTADISTICA, COUNT(*) AS N, SUM(ACTIVO) AS ACTIVOS FROM Tecnico GROUP BY PAPEL_ESTADISTICA ORDER BY PAPEL_ESTADISTICA;
SELECT CASE WHEN PAPEL_ESTADISTICA IN ('REPARACION','CRISTAL') THEN 'TALLER' ELSE 'APOYO' END AS QUEDARA, COUNT(*) AS N
  FROM Tecnico GROUP BY QUEDARA ORDER BY QUEDARA;
SELECT ID_TEC, ACTIVO, PAPEL_ESTADISTICA FROM Tecnico ORDER BY ID_TEC;   -- reparto por técnico: vuelta atrás si faltara la copia
SELECT d.CLAVE, d.PUNTOS, v.V7, d.PUNTOS <> v.V7 AS DISTINTO_DE_V7
  FROM Dificultad_puntos d LEFT JOIN Valores_v7 v ON v.CLAVE = d.CLAVE ORDER BY d.CLAVE;            -- los 1 quedarán «a mano»
SELECT v.CLAVE AS FALTA FROM Valores_v7 v LEFT JOIN Dificultad_puntos d ON d.CLAVE = v.CLAVE WHERE d.CLAVE IS NULL;  -- vacío
SELECT COLUMN_TYPE AS roles FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Usuario_Rol' AND COLUMN_NAME = 'ROL';            -- sin RENDIMIENTO
SELECT COUNT(*) AS tablas_ya FROM information_schema.TABLES WHERE TABLE_SCHEMA = DATABASE()
   AND TABLE_NAME IN ('Tecnico_papel_antes','Dificultad_puntos_antes','Carga_estimacion','Objetivo_mes','Ausencia','Igualacion_glass');  -- 0

-- 2) Migración ────────────────────────────────────────────────────────────────
-- Copias de antes. SIN «IF NOT EXISTS» a propósito: si ya están, el cliente se para aquí y no toca nada.
CREATE TABLE Tecnico_papel_antes AS SELECT ID_TEC, PAPEL_ESTADISTICA, NOW() AS GUARDADO_AT FROM Tecnico;
CREATE TABLE Dificultad_puntos_antes AS SELECT CLAVE, PUNTOS FROM Dificultad_puntos;

ALTER TABLE Usuario_Rol MODIFY ROL ENUM('TECNICO','LOGISTICA','ADMIN','RENDIMIENTO') NOT NULL;

-- Grupo (spec §9.3; Imad 18/12 y 21/12): un solo equipo. Primero se añade TALLER, después se convierte y al final quedan dos.
ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA
    ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA','TALLER') NOT NULL DEFAULT 'TALLER';
UPDATE Tecnico SET PAPEL_ESTADISTICA = CASE
    WHEN PAPEL_ESTADISTICA IN ('REPARACION','CRISTAL','TALLER') THEN 'TALLER'
    WHEN PAPEL_ESTADISTICA IN ('APOYO','POSVENTA','NO_CUENTA') THEN 'APOYO'
    ELSE PAPEL_ESTADISTICA END;
ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER';

-- Valor del ERP y valor a mano (spec §10). PUNTOS ya es DECIMAL(5,3) desde la 1.15.0.
ALTER TABLE Dificultad_puntos
    ADD COLUMN IF NOT EXISTS PUNTOS_ERP   DECIMAL(5,3) NULL                   AFTER PUNTOS,
    ADD COLUMN IF NOT EXISTS A_MANO       BOOLEAN      NOT NULL DEFAULT FALSE AFTER PUNTOS_ERP,
    ADD COLUMN IF NOT EXISTS MINUTOS      DECIMAL(5,1) NULL                   AFTER A_MANO,
    ADD COLUMN IF NOT EXISTS CASOS        INT          NULL                   AFTER MINUTOS,
    ADD COLUMN IF NOT EXISTS CALCULADO_AT DATETIME     NULL                   AFTER CASOS;

-- Las claves que falten, con su v7. Las que están no se tocan.
INSERT IGNORE INTO Dificultad_puntos (CLAVE, PUNTOS) SELECT CLAVE, V7 FROM Valores_v7;

-- Lo que el admin cambió desde la 1.15.0 (ni v7 ni último valor del ERP) queda «a mano» en las claves que calcula el ERP
-- (medibles por tiempo y las tres igualadas): si no, la primera calibración o igualación lo pisaría (spec §10).
UPDATE Dificultad_puntos d JOIN Valores_v7 v ON v.CLAVE = d.CLAVE
   SET d.A_MANO = TRUE
 WHERE d.CLAVE IN ('bateria','chasis','pantalla','camara','tapa','puerto_carga','face_id','digitalizador','otro','pulido',
                   'abrir','cerrar','glass','marco','laser')
   AND d.PUNTOS <> v.V7 AND (d.PUNTOS_ERP IS NULL OR d.PUNTOS <> d.PUNTOS_ERP);

-- (aquí, tal cual, los cuatro «CREATE TABLE IF NOT EXISTS» de Carga_estimacion, Objetivo_mes, Ausencia e
--  Igualacion_glass con los mismos cuerpos y comentarios que crear_bd.sql, más:)
INSERT IGNORE INTO Carga_estimacion (TIPO, PUNTOS) VALUES ('NORMAL', 1.140), ('CHASIS', 3.380), ('GLASS', 1.430), ('PULIDO', 0.750);
INSERT IGNORE INTO Parametro (CLAVE, VALOR) VALUES
    ('OBJ_PESO_MEDIA', 10), ('OBJ_PESO_MEJOR', 20), ('OBJ_MIN_EQUIPO', 60), ('OBJ_MIN_OBJETIVO', 20);

-- 3) Comprobación ─────────────────────────────────────────────────────────────
SELECT PAPEL_ESTADISTICA, COUNT(*) AS N FROM Tecnico GROUP BY PAPEL_ESTADISTICA;   -- solo TALLER y APOYO, con los N de «QUEDARA»
SELECT COUNT(*) AS GUARDADOS FROM Tecnico_papel_antes;                             -- = técnicos de la vista previa
SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO FROM Dificultad_puntos ORDER BY CLAVE;    -- 21; PUNTOS como en la vista previa; A_MANO 1 solo con DISTINTO_DE_V7 1
SELECT COUNT(*) AS CARGA_ESTIMACION FROM Carga_estimacion;                         -- 4
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE LIKE 'OBJ_%' ORDER BY CLAVE;        -- 4
SELECT COUNT(*) AS AUSENCIAS FROM Ausencia;                                         -- 0
SELECT COUNT(*) AS IGUALACIONES FROM Igualacion_glass;                              -- 0 (la primera la hace la tarea de cada hora)
```

Los cuatro `CREATE TABLE IF NOT EXISTS` se copian de `crear_bd.sql` (Step 4). La prueba
`lasTablasNuevasYElPapelSonLosDeCrearBd` compara sus cuerpos.

- [ ] **Step 3: `sql/vuelta-atras-carga-puntos.sql` y `sql/comprobar-carga-puntos.sql`**

`sql/vuelta-atras-carga-puntos.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- vuelta-atras-carga-puntos.sql — deja la base como la quiere el servidor de la 1.15.0. Lanzarla ENTERA, con el servidor
-- nuevo ya parado o justo antes de arrancar el anterior (si no, la tarea de cada hora vuelve a escribir).
-- Sin la copia Tecnico_papel_antes SE PARA en la primera sentencia sin tocar nada (entonces, el reparto de la vista previa
-- de la migración, a mano, en el mismo orden de abajo).
-- 1) Vista previa. 2) Vuelta atrás. 3) Comprobación.
-- Se quedan (el servidor de la 1.15.0 no las mira; si la migración se vuelve a lanzar, las reutiliza con lo que tengan):
-- Carga_estimacion, Objetivo_mes, Ausencia, Igualacion_glass, las columnas nuevas de Dificultad_puntos, los Parametro
-- OBJ_* y CALIBRACION_MES. Las copias se renombran a *_devuelto: así la migración se puede volver a lanzar.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
SET SESSION lock_wait_timeout = 10;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT COUNT(*) AS GUARDADOS FROM Tecnico_papel_antes;                  -- si no existe: ERROR y se para aquí
SELECT COUNT(*) AS VALORES_GUARDADOS FROM Dificultad_puntos_antes;
SELECT PAPEL_ESTADISTICA, COUNT(*) AS N FROM Tecnico GROUP BY PAPEL_ESTADISTICA;
SELECT ID_USU AS SOLO_RENDIMIENTO FROM Usuario_Rol GROUP BY ID_USU HAVING SUM(ROL = 'RENDIMIENTO') = COUNT(*);
-- ↑ si sale alguien, se queda sin roles y no podrá entrar: darle LOGISTICA o desactivarlo ANTES (desde la web)
SELECT d.CLAVE, d.PUNTOS AS AHORA, a.PUNTOS AS ANTES FROM Dificultad_puntos d JOIN Dificultad_puntos_antes a ON a.CLAVE = d.CLAVE
 WHERE d.PUNTOS <> a.PUNTOS ORDER BY d.CLAVE;                           -- lo que cambió desde el despliegue (se pierde)

-- 2) Vuelta atrás ─────────────────────────────────────────────────────────────
DELETE FROM Usuario_Rol WHERE ROL = 'RENDIMIENTO';
ALTER TABLE Usuario_Rol MODIFY ROL ENUM('TECNICO','LOGISTICA','ADMIN') NOT NULL;
UPDATE Dificultad_puntos d JOIN Dificultad_puntos_antes a ON a.CLAVE = d.CLAVE SET d.PUNTOS = a.PUNTOS;
-- Papel: primero el tipo (con TALLER, para poder escribir los cinco), después los datos, y al final los cinco de la 1.15.0.
ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA
    ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA','TALLER') NOT NULL DEFAULT 'REPARACION';
UPDATE Tecnico t JOIN Tecnico_papel_antes a ON a.ID_TEC = t.ID_TEC SET t.PAPEL_ESTADISTICA = a.PAPEL_ESTADISTICA;
UPDATE Tecnico SET PAPEL_ESTADISTICA = 'REPARACION' WHERE PAPEL_ESTADISTICA = 'TALLER';   -- altas de después del despliegue
ALTER TABLE Tecnico MODIFY PAPEL_ESTADISTICA
    ENUM('REPARACION','CRISTAL','POSVENTA','APOYO','NO_CUENTA') NOT NULL DEFAULT 'REPARACION';
RENAME TABLE Tecnico_papel_antes TO Tecnico_papel_devuelto, Dificultad_puntos_antes TO Dificultad_puntos_devuelto;
-- (si *_devuelto ya existía de otra vuelta atrás, este RENAME da error: lo de arriba ya está hecho; borrar las viejas a mano)

-- 3) Comprobación ─────────────────────────────────────────────────────────────
SELECT COLUMN_TYPE AS tipo_papel FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Tecnico' AND COLUMN_NAME = 'PAPEL_ESTADISTICA';   -- los cinco, sin TALLER
SELECT PAPEL_ESTADISTICA, COUNT(*) AS N FROM Tecnico GROUP BY PAPEL_ESTADISTICA;  -- = vista previa de la migración (+ altas en REPARACION)
SELECT COUNT(*) AS CON_RENDIMIENTO FROM Usuario_Rol WHERE ROL = 'RENDIMIENTO';    -- 0
SELECT CLAVE, PUNTOS FROM Dificultad_puntos ORDER BY CLAVE;                       -- = vista previa de la migración

-- 4) Solo si NO se va a volver a intentar (borra días que no viene y niveles guardados). No se lanza con el resto:
-- DROP TABLE Igualacion_glass, Ausencia, Objetivo_mes, Carga_estimacion;
-- ALTER TABLE Dificultad_puntos DROP COLUMN PUNTOS_ERP, DROP COLUMN A_MANO, DROP COLUMN MINUTOS, DROP COLUMN CASOS, DROP COLUMN CALCULADO_AT;
-- DELETE FROM Parametro WHERE CLAVE IN ('OBJ_PESO_MEDIA','OBJ_PESO_MEJOR','OBJ_MIN_EQUIPO','OBJ_MIN_OBJETIVO','CALIBRACION_MES');
```

`sql/comprobar-carga-puntos.sql` solo lee y vale antes, después y tras la vuelta atrás. Lleva `USE gestion_reparaciones;`
y estas consultas:
- tipo de `PAPEL_ESTADISTICA` y recuento por valor;
- ENUM de `Usuario_Rol.ROL` y cuántos tienen `RENDIMIENTO`;
- qué tablas existen de `Tecnico_papel_antes`, `Dificultad_puntos_antes`, `Tecnico_papel_devuelto`, `Carga_estimacion`,
  `Objetivo_mes`, `Ausencia` e `Igualacion_glass` (por `information_schema.TABLES` y `DATABASE()`);
- columnas de `Dificultad_puntos`;
- `CLAVE, PUNTOS` y, si existen, `PUNTOS_ERP, A_MANO, CALCULADO_AT`. Las columnas pueden no existir: se lee primero
  `information_schema.COLUMNS` y, si están, la tabla entera con `SELECT *`;
- la última `Igualacion_glass` (si existe la tabla, con `SELECT *` sobre `information_schema` primero; sin tabla, nada).

Un `SELECT` sobre una tabla que no existe para el cliente. Por eso, lo que puede no existir se pregunta solo a
`information_schema`, y lo demás va en las consultas que siempre funcionan.

Run: `mvn -q test -Dtest=MigracionCargaPuntosTest 2>&1 | tail -30`
Expected: verde salvo `lasTablasNuevasYElPapelSonLosDeCrearBd` (falta el Step 4).

- [ ] **Step 4: `crear_bd.sql` y `docs/schema.md`**

`sql/crear_bd.sql`, en `Tecnico`: fuera las dos líneas de comentario del puente, y:

```sql
    -- Grupo (spec 2026-12-17-carga-por-puntos §9.3): un solo equipo, Taller, y el apoyo aparte (como las horas extra).
    PAPEL_ESTADISTICA ENUM('TALLER','APOYO') NOT NULL DEFAULT 'TALLER',
```

`crear_bd.sql` no crea `Tecnico_papel_antes` ni `Dificultad_puntos_antes`: son copias de la migración. En
`docs/schema.md`:
- `Tecnico.PAPEL_ESTADISTICA`: `TALLER`/`APOYO`, sin el párrafo del puente;
- `Dificultad_puntos`: «A_MANO también para lo que el admin cambió desde la 1.15.0 (migración)»;
- una línea para las dos copias: «las deja la migración de la carga por puntos para su vuelta atrás; se renombran a
  `*_devuelto` al volver atrás».

Run:
```bash
mvn -q test -Dtest=MigracionCargaPuntosTest 2>&1 | tail -15
grep -n "NO_CUENTA\|POSVENTA" sql/crear_bd.sql sql/migracion-carga-puntos.sql
mvn -q test 2>&1 | tail -15
```
Expected:
- la prueba, verde;
- el grep solo encuentra el `MODIFY` a seis valores y el `CASE` de la migración;
- la suite entera, en verde. El código Java todavía lee cinco papeles: no pasa nada, porque las pruebas no tocan la base.
  La Tarea 30 lo cambia.

- [ ] **Step 5: Comprobación a mano para el guion de preprod (bloque P1b)**

En el PC no hay Docker ni MariaDB, así que se comprueba en preprod, en un esquema aparte que se borra al acabar. Claude no
entra en las VMs: el bloque lo pega Imad.

Se añade al guion (`Apuntes\preprod\carga-puntos-preprod.md`) **entre el P1 y el P2**, con el `hostname` y la comprobación
de que no es producción, como los demás bloques:

```bash
hostname; date
if [ -x /usr/local/sbin/backup-erp.sh ]; then echo "OJO: ESTO ES PRODUCCIÓN — no seguir"; else echo "ok: no es producción"; fi
if [ ! -x /usr/local/sbin/backup-erp.sh ]; then
cd /opt/reparaciones
git -C gestion-reparaciones-servidor fetch -q origin
G=gestion-reparaciones-servidor; R=origin/<RAMA>
M() { docker exec -i reparaciones-mariadb-1 sh -c 'mariadb --default-character-set=utf8mb4 -uroot -p"$MARIADB_ROOT_PASSWORD" -t'; }
echo "== esquema de prueba con las tablas que toca la migración (copia de la base de preprod, 1.15.0)"
M <<'SQL'
DROP DATABASE IF EXISTS prueba_carga_puntos;
CREATE DATABASE prueba_carga_puntos;
USE prueba_carga_puntos;
CREATE TABLE Tecnico LIKE gestion_reparaciones.Tecnico;                 INSERT INTO Tecnico SELECT * FROM gestion_reparaciones.Tecnico;
CREATE TABLE Usuario_Rol LIKE gestion_reparaciones.Usuario_Rol;         INSERT INTO Usuario_Rol SELECT * FROM gestion_reparaciones.Usuario_Rol;
CREATE TABLE Dificultad_puntos LIKE gestion_reparaciones.Dificultad_puntos; INSERT INTO Dificultad_puntos SELECT * FROM gestion_reparaciones.Dificultad_puntos;
CREATE TABLE Parametro LIKE gestion_reparaciones.Parametro;             INSERT INTO Parametro SELECT * FROM gestion_reparaciones.Parametro;
-- un valor cambiado por el admin y un técnico con cada papel raro, para ver la conversión
UPDATE Dificultad_puntos SET PUNTOS = 1.600 WHERE CLAVE = 'pantalla';
UPDATE Tecnico SET PAPEL_ESTADISTICA = 'POSVENTA' WHERE ID_TEC = (SELECT MIN(ID_TEC) FROM gestion_reparaciones.Tecnico);
SQL
echo "== 1) migración"
git -C $G show $R:sql/migracion-carga-puntos.sql | sed 's/^USE gestion_reparaciones;/USE prueba_carga_puntos;/' | M
echo "== 2) otra vez: tiene que PARAR en Tecnico_papel_antes (ERROR 1050) sin tocar nada"
git -C $G show $R:sql/migracion-carga-puntos.sql | sed 's/^USE gestion_reparaciones;/USE prueba_carga_puntos;/' | M
echo "== 3) vuelta atrás"
git -C $G show $R:sql/vuelta-atras-carga-puntos.sql | sed 's/^USE gestion_reparaciones;/USE prueba_carga_puntos;/' | M
echo "== 4) migración otra vez (tras la vuelta atrás tiene que poder)"
git -C $G show $R:sql/migracion-carga-puntos.sql | sed 's/^USE gestion_reparaciones;/USE prueba_carga_puntos;/' | M
echo "== 5) comprobar"
git -C $G show $R:sql/comprobar-carga-puntos.sql | sed 's/^USE gestion_reparaciones;/USE prueba_carga_puntos;/' | M
M <<'SQL'
DROP DATABASE prueba_carga_puntos;
SQL
date
fi
```

Esperado, paso a paso (pegar la salida y compararla):
1. **Vista previa:** los cinco papeles con sus N, más uno `POSVENTA`; `pantalla` con `DISTINTO_DE_V7` 1; `FALTA` vacío;
   `tablas_ya` 0.
   **Comprobación:** solo `TALLER` y `APOYO`, con los N de «QUEDARA»; `GUARDADOS` igual al número de técnicos;
   `pantalla` 1,600 con `A_MANO` 1 y las demás claves con `A_MANO` 0; `Carga_estimacion` 4; `OBJ_*` 4.
2. `ERROR 1050 … Table 'Tecnico_papel_antes' already exists` justo después de la vista previa, sin ninguna línea de la
   comprobación.
3. Los cinco papeles otra vez, igual que la vista previa del paso 1 (con el `POSVENTA`); `CON_RENDIMIENTO` 0; `pantalla`
   1,600.
4. Igual que el 1. `tablas_ya` sale 4, porque las tablas nuevas se quedaron en la vuelta atrás.
5. Coherente con el 4.

Si algo no cuadra, **no se sigue con el P2**: se arregla el `.sql` en la rama y se repite este bloque.

`ERROR 1050` en el paso 2 es lo esperado. El cliente se para y el bloque sigue con el paso 3, porque cada paso es un
`mariadb` aparte.

- [ ] **Step 6: El guion de preprod (P0, P2 y vuelta atrás)**

En `C:\Users\dev\Documents\Apuntes\preprod\carga-puntos-preprod.md` (fuera de los repos):
- **P0:**
  - pasa a «hecho en la rama (Tarea 29)», con la lista corta de lo que hace la migración (pasos 1-9 de arriba);
  - se quita lo de «ADD COLUMN da error»;
  - la decisión del 21/12 (conversión y equipo único) en dos líneas.
- **P1:**
  - el `grep -cE 'Tecnico_papel_antes|MODIFY +PAPEL_ESTADISTICA'` sigue valiendo;
  - se añade `tablas_ya` como en la vista previa.
- **P1b:** el bloque del Step 5.
- **P2:**
  - el esperado pasa a ser el de la comprobación nueva: papeles `TALLER`/`APOYO` con los N de «QUEDARA», `A_MANO` 1 solo
    donde la vista previa dice `DISTINTO_DE_V7` 1, y `Tecnico_papel_antes` con una fila por técnico;
  - «la vista previa se copia a Resultado».
- **Vuelta atrás:**
  - el bloque SQL a mano se sustituye por lanzar `sql/vuelta-atras-carga-puntos.sql` de la rama
    (`git show origin/<RAMA>:sql/vuelta-atras-carga-puntos.sql | docker exec -i … mariadb …`), **antes** de arrancar el
    servidor anterior;
  - se apunta su `SOLO_RENDIMIENTO`;
  - si falta la copia, el reparto de «Resultado» a mano, en el mismo orden.
- **Producción, punto 5:** lo mismo.

- [ ] **Step 7: Commit**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos
git add sql/migracion-carga-puntos.sql sql/vuelta-atras-carga-puntos.sql sql/comprobar-carga-puntos.sql sql/crear_bd.sql docs/schema.md src/test/java/com/reparaciones/servidor/rendimiento/MigracionCargaPuntosTest.java
git commit -m "feat(rendimiento): migracion sobre la base de la 1.15.0 (papel a TALLER/APOYO con copia, sin pisar valores), vuelta atras y comprobacion"
```

---

### Task 30: Las Estadísticas de la 1.15.0 con un solo equipo (servidor)

**Cambia código de:**
- la 1.15.0: `est/{Papel,Foto,Indicadores,Referencias,Vistas,Anotacion,Calibracion,RitmoDelDia,Controles}.java`;
- el puente del merge: `ren/Grupo.java`, `UsuariosController.papelDe`;
- nuestras Tareas 22 (`Niveles`), 25 (`IgualacionGlass`, `RendimientoService.tareaHoraria`), 11 y 13
  (`RendimientoService.cambiarPuntos`, `RendimientoDAO.registro`) y 14 (`UsuarioVista`).

**Leer antes:**
- el informe del merge (`.superpowers/sdd/merge-main-report.md`, secciones «El puente del Papel» y «Para las tareas del
  equipo único») y la revisión (`merge-main-review.md`, Minor 1-7);
- `est/Foto.java`, `est/Indicadores.java`, `est/Vistas.java` (enteras) y `est/Calibracion.java` (`cristal()`);
- `ren/IgualacionGlass.java` (`medir`) y `ren/RendimientoService.java` (`tareaHoraria`, `cambiarPuntos`, `papeles`,
  `ritmo`, `previaObjetivos`);
- `administracion/UsuariosController.java` (`cambiarPapel`, `papelDe`);
- las pruebas `estadisticas/Fabrica.java` e `IndicadoresTest.java` (sus técnicos `A, B, P, Y, N, C`).

**Files** (worktree `C:\Users\dev\Documents\wt\servidor-carga-puntos`):
- Modify: `est/{Papel,Foto,Indicadores,Referencias,Vistas,Anotacion,Calibracion,RitmoDelDia,Controles}.java`
- Create: `est/DiaDeLinea.java`
- Delete: `ren/Grupo.java`
- Modify: `ren/{IgualacionGlass,Niveles,RendimientoService,RendimientoDAO}.java`
- Modify: `src/main/java/com/reparaciones/servidor/administracion/{UsuariosController,UsuarioVista}.java`
- Modify: `docs/api_contract.md`
- Test:
  - `src/test/java/com/reparaciones/servidor/estadisticas/{Fabrica,IndicadoresTest,ReferenciasTest,VistasTest,RitmoCalibracionAnotacionTest,ControlesTest,FotoMemoTest,EstadisticasServiceTest,RendimientoEstadisticasTest,RolesEstadisticasTest}.java`;
  - Create `estadisticas/DiaDeLineaTest.java`;
  - `rendimiento/{NivelesTest,RendimientoServiceTest,RendimientoCambiosTest,RendimientoDAOTest,IgualacionGlassTest}.java`;
  - `administracion/{PapelEstadisticaTest,UsuariosRendimientoTest}.java`.
  - Para encontrar el resto: `grep -rlE "Papel\.(REPARACION|CRISTAL|POSVENTA|NO_CUENTA)|Grupo\.|grupo:cristal|grupo:reparacion" src/test`

**Interfaces:**
- Consumes: la columna `TALLER`/`APOYO` de la Tarea 29 (`EstadisticasDAO.tecnicos()` y `RendimientoDAO.papeles()` la
  leen tal cual).
- Produces:
  - `enum Papel { TALLER, APOYO; boolean cuentaEnEquipo(); static Papel de(String guardado) }`. `de(null)` es `TALLER`.
    Desaparecen `cuentaEnRitmo()`, `grupo()` y `rendimiento.Grupo`, y donde había `Grupo` va `Papel`:
    - `Niveles.Nivel(int idTec, Papel papel, …)`;
    - `Niveles.Propio(Papel papel, …)`;
    - `Niveles.calcular(Map<Integer, Ritmo>, Map<Integer, Papel>, Parametros)`;
    - `RendimientoService.papeles(): Map<Integer, Papel>`.
  - `Indicadores.ID_EQUIPO = "grupo:taller"`, `Indicadores.NOMBRE_EQUIPO = "Taller"` e `Indicadores.equipo(Foto): Ambito`
    (tipo `GRUPO`, los técnicos `TALLER`, también los inactivos, y `grupo` `"taller"`). Fuera `GRUPOS`, `ORDEN_GRUPOS` y
    `grupo(Foto, String)`.
  - `final class DiaDeLinea`:
    - `enum Tipo { REPARACION, GLASS, MIXTO }`;
    - `static Tipo de(List<Evento> delDia, double jornadas)`, que devuelve `null` si el día no cuenta;
    - `static boolean esGlass(Evento)` y `static boolean deLineaGlass(Evento)`;
    - las constantes `MIN_JORNADAS_DIA`, `MAX_GLASS_EN_REPARACION` y `MIN_LINEA_GLASS`.
    `IgualacionGlass` las toma de aquí y mantiene las suyas como alias.
  - **Contrato sin cambios de forma:**
    - `EstDia.grupos`, `EstEquipo.grupos` y `EstProductividad.grupos` siguen siendo listas: siempre de **un** elemento
      `{id: "grupo:taller", nombre: "Taller"}`, o vacía en «Hoy/Ayer» si nadie del taller trabajó;
    - `EstFilaObjetivo.grupo` vale `"taller"`;
    - `EstFilaTecnico.papel` vale `"TALLER"` o `"APOYO"`;
    - `BarraPuntos` de la media: `ambitoId "grupo:taller"`.
  - `UsuarioVista.papelEstadistica` con `allowableValues = {"TALLER","APOYO"}`, y `PapelRequest.papel` con el mismo
    `@Schema`. `PUT /api/usuarios/{idUsu}/papel-estadistica`, solo ADMIN:
    - acepta `TALLER` o `APOYO`;
    - con otro valor, 422 «Grupo no válido.»;
    - sin rol Técnico, 422 «Solo las personas con el rol Técnico tienen grupo.»;
    - con el mismo valor no hace nada.
    Es **un solo endpoint**: ya lo era tras el merge, solo se quita la rama `TALLER` del puente.
  - `Controles`: fuera el control 8 («Técnicos con «No cuenta» que cierran trabajos»), y `Foto` pierde `deNoCuenta`. Una
    fila de un técnico que no está en `Tecnico` se descarta; hoy no puede pasar.
  - `RendimientoDAO.registro` incluye `EDITAR_PUNTOS`, el PUT antiguo desde «Datos y método».

**Decisiones de esta tarea (justificadas aquí; van a la decisión de la Tarea 32):**
- **Fila «Cristal (glass + marco)» de la calibración: se mide en los días de glass del §10.3**, de cualquiera del taller. Es
  un día en horario laboral, de media jornada o más, con el 90 % o más de sus puntos en la línea de glass. Por qué:
  - ya no hay personas «de cristal», y un día de glass es justo lo que medía antes un día de alguien de cristal;
  - los cristales sueltos de un día de reparación o mixto bajarían los «cristales por día» sin que la línea vaya más lenta;
  - es la misma definición que usa la igualación, así que la calibración enseña la línea que se iguala.
  La referencia sigue siendo 12 cristales por día. El reparto por días usa los puntos de la foto (igualados): solo cambian
  glass, marco y láser, así que un día con el 90 % o más en la línea de glass casi nunca cambia de lado.
- **«Cómo anota»:** entran todos los del taller con **20 o más teléfonos R** en los 6 meses (`Anotacion.MIN_TELEFONOS = 20`),
  y la media pasa a ser «Media del taller». Antes la línea de cristal no entraba; con el mínimo, quien casi solo hace glass
  no sale con porcentajes de tres teléfonos.
- **Mismo grupo:** con dos valores, un cambio de papel siempre cambia el grupo. El Minor 7 de la revisión desaparece: un
  PUT con el mismo valor no escribe, no apunta nada y no rehace el mes.

- [ ] **Step 1: Pruebas que fallan (lo nuevo)**

`PapelEstadisticaTest`:
- fuera `elTallerDelSelectorDeGrupoDejaElPapelSiYaEsDelTaller` y `…PoneReparacionAQuienNoEsDelTaller`;
- las demás, con `TALLER`/`APOYO` en vez de `REPARACION`/`POSVENTA`;
- vuelve la prueba de antes del merge:

```java
    @Test void posventaYaNoEsUnGrupo() {
        tecnico("TALLER");
        for (String viejo : List.of("POSVENTA", "REPARACION", "CRISTAL", "NO_CUENTA")) {
            var e = assertThrows(ResponseStatusException.class,
                    () -> ctl.cambiarPapel(11, new UsuariosController.PapelRequest(viejo), admin));
            assertEquals(422, e.getStatusCode().value());
            assertEquals("Grupo no válido.", e.getReason());
        }
        verify(dao, never()).cambiarPapel(anyInt(), any());
        verify(rendimiento, never()).rehacerMes(any());
    }

    @Test void cambiaElGrupoLoApuntaAvisaYRehaceElMes() {
        tecnico("TALLER");
        ctl.cambiarPapel(11, new UsuariosController.PapelRequest("APOYO"), admin);
        verify(dao).cambiarPapel(21, Papel.APOYO);
        verify(est).invalidar();
        verify(rendimiento).rehacerMes(YearMonth.of(2026, 12));
        verify(logDao).insertar(1, "PAPEL_ESTADISTICA", "ID_USU: 11, NOMBRE: Persona A, ANTES: TALLER, DESPUES: APOYO");
    }
```

`elMismoPapelNoEscribeNada`, con `APOYO` → `APOYO`, comprueba además `verify(rendimiento, never()).rehacerMes(any())` y
`verify(est, never()).invalidar()`.

`IndicadoresTest`. Los técnicos de prueba pasan a:

```java
    static final TecnicoEst A = new TecnicoEst(1, "Técnico A", Papel.TALLER), B = new TecnicoEst(2, "Técnico B", Papel.TALLER),
            Y = new TecnicoEst(4, "Apoyo Y", Papel.APOYO), G = new TecnicoEst(6, "Técnico G", Papel.TALLER);
    static final List<TecnicoEst> TODOS = List.of(A, B, Y, G);
```

Fuera `laPosventaNoEntraEnElRitmoDelGrupoPeroSiEnElTaller`. Las de «no cuenta» pasan a `APOYO` o se borran si solo probaban
`NO_CUENTA`. Nueva:

```java
    @Test void unSoloEquipoTallerConGlassYReparacionJuntos() {
        var f = foto(AHORA, TODOS, List.of(r(1, imeiNuevo(), LUN.atTime(10, 0), "bati13"),
                fila('G', 6, imeiNuevo(), LUN.atTime(10, 0), "gi14negra", null),
                r(4, imeiNuevo(), LUN.atTime(11, 0), "bati13")));
        Ambito eq = Indicadores.equipo(f);
        assertEquals("grupo:taller", eq.id());
        assertEquals("Taller", eq.nombre());
        assertEquals(Set.of(1, 2, 6), eq.tecnicos());           // el apoyo no
        Kpi k = Indicadores.kpi(f, eq, dias(LUN, LUN));
        assertEquals(1.0 + 0.625, k.puntos(), 1e-9);             // la batería del apoyo no entra en el ritmo del equipo
    }
```

`VistasTest`:

```java
    @Test void elEquipoSaleEnUnSoloGrupoTallerYElApoyoAparte() {
        var f = foto(AHORA, List.of(A, G, Y), List.of(r(1, imeiNuevo(), LUN.atTime(10, 0), "bati13"),
                fila('G', 6, imeiNuevo(), LUN.atTime(10, 0), "gi14negra", null), r(5, imeiNuevo(), LUN.atTime(11, 0), "bati13")));
        var e = Vistas.equipo(f, "ult7", "semana").orElseThrow();
        assertEquals(1, e.grupos().size());
        assertEquals("Taller", e.grupos().get(0).nombre());
        assertEquals(List.of("Técnico A", "Técnico G"), e.grupos().get(0).tecnicos().stream().map(Vistas.FilaTec::nombre).toList());
        assertEquals(List.of("Apoyo Y"), e.apoyo().stream().map(Vistas.FilaTec::nombre).toList());
        assertTrue(Vistas.metodo(f).objetivos().stream().allMatch(o -> o.grupo().equals("taller")));
    }
```

En `VistasTest`, `G` es `new TecnicoEst(4, "Técnico G", Papel.TALLER)` e `Y` es `new TecnicoEst(5, "Apoyo Y", Papel.APOYO)`.
Ajustar los ids a los de la clase.

`ReferenciasTest`:

```java
    @Test void elRestoEsElRestoDelTallerConLosDeGlassDentro() {
        // A hace baterías y G hace glass, los dos 6 meses; el objetivo de A se compara con G (antes, con nadie de su papel).
        // Construir con Fabrica.baterias(1, …, 6) y los mismos días 12 glass de G; con la tabla v7, G va más lento por
        // jornada que A, así que A «mantiene» y G sube hacia A:
        // assertTrue(Referencias.objetivo(f, 1).orElseThrow().mantener());
        // assertFalse(Referencias.objetivo(f, 4).orElseThrow().mantener());
    }
```

Escribirla entera con los datos de arriba, como `calibracionDelCristal`.

`RitmoCalibracionAnotacionTest`:
- `C` pasa a `new TecnicoEst(4, "Técnico C", Papel.TALLER)`. `calibracionDelCristal` sigue igual y en verde: sus miércoles
  son días de glass;
- nueva:

```java
    @Test void laFilaDeCristalSaleDeLosDiasDeGlassDeTodoElTaller() {
        List<FilaTrabajo> f = new ArrayList<>();
        for (LocalDate d = LocalDate.of(2026, 10, 7); d.isBefore(AHORA.toLocalDate()); d = d.plusWeeks(1)) {   // miércoles, 8 h
            for (int k = 0; k < 16; k++) {                       // A: día de glass, 16 cristales
                String t = imeiNuevo();
                f.add(fila('G', 1, t, d.atTime(9, 0).plusMinutes(25L * k), "gi14negra", null));
                f.add(fila('G', 1, t, d.atTime(9, 5).plusMinutes(25L * k), "mci14negra", null));
            }
            for (int k = 0; k < 6; k++) f.add(r(2, imeiNuevo(), d.atTime(9, 0).plusMinutes(60L * k), "chai13"));   // B: reparación…
            f.add(fila('G', 2, imeiNuevo(), d.atTime(16, 0), "gi14negra", null));                                 // …con un cristal suelto
        }
        var cri = Calibracion.calcular(foto(AHORA, List.of(A, B), f)).stream()
                .filter(x -> x.tarea().startsWith("Cristal")).findFirst().orElseThrow();
        assertEquals(30.0, cri.medidoMin(), 1e-9);               // 480 min / 16 cristales: el de B no cuenta
        assertEquals("10 días de glass · 16,0 cristales por día de 8 h (referencia 12)", cri.base());
    }

    @Test void comoAnotaEsDelTallerConVeinteTelefonosOMasYLaMediaEsLaDelTaller() {
        // A: 25 teléfonos R con batería en 6 meses; G: 3 R y el resto glass → G no sale; la última fila es «Media del taller»
    }
```

Escribir la segunda entera con `Fabrica`. Se espera `List.of("Técnico A", "Media del taller")`.

La `comoAnota` que ya existe tiene 10 teléfonos de A (los días laborables del 1 al 14/12): con el mínimo de 20 se
quedaría sin fila. Su bucle empieza el 2026-11-02 en vez del 2026-12-01; sus porcentajes no cambian.

`ControlesTest`:

```java
    @Test void yaNoHayControlDeNoCuenta() {
        var f = foto(AHORA, List.of(A), List.of());
        assertTrue(Controles.calcular(f).stream().noneMatch(c -> c.nombre().contains("No cuenta")));
    }
```

Usar el nombre del campo de `Controles.Control` que exista.

`EstadisticasServiceTest`. La foto puntúa con la tabla vigente, que la igualación deja igualada:

```java
    @Test void laFotoPuntuaElGlassConLaTablaIgualada() {
        Map<String, Double> igualada = new HashMap<>(Valores.v7().mapa());
        igualada.put("glass", 1.25);                               // factor 2: la línea de glass a la escala de reparación
        when(valoresDao.getValores()).thenReturn(igualada);
        when(dao.trabajos()).thenReturn(List.of(new FilaTrabajo("G1", 1, "350000000000001", LocalDateTime.of(2026, 12, 14, 10, 0), "gi14negra", null)));
        when(dao.tecnicos()).thenReturn(List.of(new TecnicoEst(1, "Técnico A", Papel.TALLER)));
        when(dao.festivos()).thenReturn(Map.of());
        when(horarioDao.todos()).thenReturn(Map.of());
        Foto f = servicio.foto();
        assertEquals(1.25, f.porDia().firstEntry().getValue().get(0).puntos(), 1e-9);
    }
```

`RolesEstadisticasTest` (Minor 3). `/api/estadisticas/**` sigue siendo solo del ADMIN en esta versión:

```java
    @Test void soloRendimientoTambienEs403() throws Exception {
        String t = token(Set.of(Rol.RENDIMIENTO), null);
        for (String r : RUTAS) mvc.perform(get(r).header("Authorization", t)).andExpect(status().isForbidden());
        verifyNoInteractions(servicio);
    }
```

`RendimientoServiceTest` (Minor 2). Escrituras a medias:

```java
    @Test void siLaIgualacionFallaAMediasLaFotoSeAvisaIgualYElMesSeRehace() {
        // como laIgualacionVaDespuesDeCalibrar: calibrado este mes, sin igualación; guardarIgualado escribe glass y al
        // escribir marco lanza (doThrow(new RuntimeException("caída")).when(puntosDao).guardarIgualado(eq("marco"), anyDouble()))
        // tareaHoraria() no lanza; verify(estadisticas).invalidar(); y el mes se rehace (dao.guardarNiveles llamado)
    }
```

`RendimientoCambiosTest`:

```java
    @Test void siCambiarPuntosFallaAMediasLaFotoSeAvisaYElMesQuedaPorRehacer() {
        // dos cambios, el segundo lanza en puntosDao.fijarAMano → assertThrows; verify(estadisticas).invalidar();
        // el mes queda por rehacer: la siguiente tareaHoraria llama a rehacerMes aunque ya haya niveles
    }
```

Escribir las dos enteras con las ayudas de su clase.

`RendimientoDAOTest` (Minor 6):

```java
    @Test void elRegistroTraeTambienLosCambiosDeDatosYMetodo() {
        dao.registro(30);
        verify(jdbc).query(argThat((String sql) -> sql.contains("'EDITAR_PUNTOS'")), any(RowMapper.class), eq(30));
    }
```

Usar la forma de las demás pruebas de `registro` en esa clase.

`DiaDeLineaTest`, nueva:
- un día con el 5 % en glass → `REPARACION`;
- con el 95 % en la línea de glass (glass + `abrir` de un trabajo G) → `GLASS`;
- con el 50 % → `MIXTO`;
- con 0,4 jornadas → `null`;
- sin puntos → `null`.

Run: `mvn -q test -Dtest='PapelEstadisticaTest,IndicadoresTest,VistasTest,ReferenciasTest,RitmoCalibracionAnotacionTest,ControlesTest,EstadisticasServiceTest,RolesEstadisticasTest,RendimientoServiceTest,RendimientoCambiosTest,RendimientoDAOTest,DiaDeLineaTest' 2>&1 | tail -30`
Expected: no compila (`Papel.TALLER`, `Indicadores.equipo` y `DiaDeLinea` no existen).

- [ ] **Step 2: `Papel`, fuera `Grupo`**

`est/Papel.java`, entero:

```java
package com.reparaciones.servidor.estadisticas;

/** Grupo del técnico (Tecnico.PAPEL_ESTADISTICA; spec 2026-12-17-carga-por-puntos §9.3, D12 y D13; Imad 18/12 y 21/12):
 *  un solo equipo, el Taller, y el apoyo aparte, como las horas extra. Lo usan las estadísticas de la 1.15.0 y el
 *  rendimiento. Glass, marco y láser se igualan cada mes con la reparación (§10.3), así que no hay «línea de cristal». */
public enum Papel {
    TALLER, APOYO;

    /** Entra en el rendimiento del equipo: nivel, media, mejor, mediana, objetivo, colores y ritmo. */
    public boolean cuentaEnEquipo() { return this == TALLER; }

    /** Lo guardado en Tecnico.PAPEL_ESTADISTICA u Objetivo_mes.PAPEL; null (sin fila) es Taller, el valor por defecto.
     *  Un valor desconocido es un error. */
    public static Papel de(String guardado) { return guardado == null ? TALLER : valueOf(guardado); }
}
```

Borrar `ren/Grupo.java`. En `ren/Niveles.java`, `ren/RendimientoService.java` y `ren/VistaTecnicos.java` (javadoc):
`Grupo` → `Papel`, `Grupo.de(x)` → `Papel.de(x)`, `Grupo.TALLER` → `Papel.TALLER` y `Grupo.APOYO` → `Papel.APOYO`.

Run: `grep -rn "\bGrupo\b" src/main/java/com/reparaciones/servidor/rendimiento src/main/java/com/reparaciones/servidor/administracion`
Expected: nada. Quedan los `Grupo` de `nsys`, `pedidos` y `bot`, que son otra cosa.

- [ ] **Step 3: `DiaDeLinea` y la igualación**

`est/DiaDeLinea.java`:

```java
package com.reparaciones.servidor.estadisticas;

import java.util.List;

/** Qué línea ocupó un día de un técnico (spec 2026-12-17-carga-por-puntos §10.3): reparación (10 % o menos de sus puntos en
 *  glass, marco o láser), glass (90 % o más en la línea de glass: glass, marco, láser y lo que acompaña a un trabajo G) o
 *  mixto. Lo usan la igualación (rendimiento.IgualacionGlass) y la fila «Cristal» de la calibración. Puro. */
public final class DiaDeLinea {

    private DiaDeLinea() {}

    public enum Tipo { REPARACION, GLASS, MIXTO }

    public static final double MIN_JORNADAS_DIA = 0.5;
    public static final double MAX_GLASS_EN_REPARACION = 0.10;
    public static final double MIN_LINEA_GLASS = 0.90;

    public static boolean esGlass(Evento e) {
        return e.tarea() == Tarea.GLASS || e.tarea() == Tarea.MARCO || e.tarea() == Tarea.LASER;
    }

    public static boolean deLineaGlass(Evento e) { return esGlass(e) || e.clase() == 'G'; }

    /** Los eventos de horario laboral de un técnico en un día y sus jornadas de horario; null si no cuenta (menos de media
     *  jornada o sin puntos). */
    public static Tipo de(List<Evento> delDia, double jornadas) {
        if (jornadas < MIN_JORNADAS_DIA) return null;
        double total = 0, glass = 0, linea = 0;
        for (Evento e : delDia) {
            total += e.puntos();
            if (esGlass(e)) glass += e.puntos();
            if (deLineaGlass(e)) linea += e.puntos();
        }
        if (total <= 0) return null;
        if (glass / total <= MAX_GLASS_EN_REPARACION) return Tipo.REPARACION;
        if (linea / total >= MIN_LINEA_GLASS) return Tipo.GLASS;
        return Tipo.MIXTO;
    }
}
```

`ren/IgualacionGlass.java`:
- `MIN_JORNADAS_DIA`, `MAX_GLASS_EN_REPARACION` y `MIN_LINEA_GLASS` pasan a ser `= DiaDeLinea.…`;
- `esGlass` y `deLineaGlass` llaman a las de `DiaDeLinea`;
- en `medir`, el cuerpo del bucle por día queda así:

```java
        for (List<Evento> dia : porDia.values()) {
            Evento uno = dia.get(0);
            double jornadas = horarios.de(uno.idTec(), uno.dia()).horasDe(uno.dia().getDayOfWeek()) / Jornadas.HORAS_JORNADA;
            DiaDeLinea.Tipo tipo = DiaDeLinea.de(dia, jornadas);
            if (tipo == null || tipo == DiaDeLinea.Tipo.MIXTO) continue;
            double total = 0;
            for (Evento e : dia) total += e.puntos();
            if (tipo == DiaDeLinea.Tipo.REPARACION) { pR += total; jR += jornadas; dR++; }
            else { pG += total; jG += jornadas; dG++; }
        }
```

Run: `mvn -q test -Dtest='IgualacionGlassTest,DiaDeLineaTest' 2>&1 | tail -15`
Expected: verde. `IgualacionGlassTest` no se toca: es la prueba de que el cambio no altera nada.

- [ ] **Step 4: Un solo equipo en `estadisticas`**

`est/Foto.java`:
- en `construir`, `if (t == null || t.papel() == Papel.NO_CUENTA) noCuenta.add(f)` pasa a `if (t == null) continue;`;
- fuera la lista `noCuenta` y el componente `deNoCuenta` del record;
- `papel(idTec)` devuelve `Papel.APOYO` si no lo conoce, porque nunca cuenta en el equipo. Ajustar el javadoc.

`est/Indicadores.java`:

```java
    public static final String ID_EQUIPO = "grupo:taller", NOMBRE_EQUIPO = "Taller";

    public static Ambito tecnico(Foto f, int idTec) {
        Papel p = f.papel(idTec);
        return new Ambito("tec:" + idTec, f.nombre(idTec), p == Papel.APOYO ? Ambito.Tipo.APOYO : Ambito.Tipo.TECNICO,
                Set.of(idTec), p.cuentaEnEquipo() ? "taller" : null);
    }

    /** El equipo: todos los del Taller (también quien se fue: su trabajo sigue en el taller), sin el apoyo. */
    public static Ambito equipo(Foto f) {
        Set<Integer> ids = f.tecnicos().values().stream().filter(t -> t.papel().cuentaEnEquipo())
                .map(TecnicoEst::idTec).collect(Collectors.toUnmodifiableSet());
        return new Ambito(ID_EQUIPO, NOMBRE_EQUIPO, Ambito.Tipo.GRUPO, ids, "taller");
    }
```

Fuera `GRUPOS`, `ORDEN_GRUPOS` y `grupo(Foto, String)`. `ritmo` y `kpi` no cambian.

`est/Referencias.java`:
- `!t.papel().cuentaEnRitmo()` → `!t.papel().cuentaEnEquipo()`, en `calcularObjetivo` y en `destacable`;
- el resto: `x.idTec() != idTec && x.papel().cuentaEnEquipo()`;
- el `Ambito` del resto, con grupo `"taller"`.

`est/Vistas.java`:
- `deGrupo(f, g)` → `delEquipo(f)` (los `TALLER` ordenados por nombre);
- fuera `conPapel(f, Papel...)`: el apoyo usa `f.tecnicos().values().stream().filter(t -> t.papel() == Papel.APOYO)…`;
- en `dia`, `grupos(…)`, `productividad` y `metodo` desaparece el `for (String g : Indicadores.ORDEN_GRUPOS)`.

`grupos` pasa a ser:

```java
    /** El equipo como un solo grupo «Taller» (se deja la lista del contrato de la 1.15.0, siempre con un elemento). */
    private static List<GrupoVista> grupos(Foto f, Calendario.Periodo p, boolean conTendencia) {
        var seis = sel(f.calendario().seisMeses());
        List<FilaTec> filas = new ArrayList<>();
        for (TecnicoEst t : delEquipo(f)) {
            Kpi k = Indicadores.kpi(f, Indicadores.tecnico(f, t.idTec()), sel(p));
            Kpi k6 = Referencias.seisMeses(f, t.idTec());
            if (k.telefonosTotal() == 0 && k6.telefonosTotal() == 0) continue;
            filas.add(fila(f, t, k, k6, p.tipo(), conTendencia));
        }
        Ambito eq = Indicadores.equipo(f);
        return List.of(new GrupoVista(eq.id(), eq.nombre(), filas, Indicadores.kpi(f, eq, sel(p)),
                f.memo("k6:" + eq.id(), () -> Indicadores.kpi(f, eq, seis)), conTendencia ? Referencias.tendencia(f, eq) : null));
    }
```

En `dia`, igual. Si `filas` sale vacía no hay grupo, como hoy, y `sinTrabajo` sale de `delEquipo(f)`.

En `productividad`:
- las barras de cada técnico, para `delEquipo(f)`, y al final `Composicion.de(f, Indicadores.equipo(f), sel(p), true)`;
- en horas extra, fuera `if (t.papel() == Papel.NO_CUENTA) continue;`.

En `metodo`, `new FilaObjetivo(t.idTec(), t.nombre(), "taller", t.papel().name(), ov(o))` para `delEquipo(f)`.

En `empezarPiezas`, `cuentaEnEquipo()`.

En `equipo(...)`, `tecs` sale de `delEquipo(f)`.

`est/Calibracion.java`:
- `tecs`: `t.papel().cuentaEnEquipo()`;
- `cristal(f, desde, ayer)`, entero:

```java
    /** «Cristal (glass + marco)»: cristales por día de 8 h en los días de glass (spec 2026-12-17 §10.3) de todo el taller,
     *  frente a la referencia de 12. Ya no hay personas «de cristal»: un día de glass es lo que medía un día suyo, y los
     *  cristales sueltos de un día de reparación o mixto no cuentan. */
    private static Fila cristal(Foto f, LocalDate desde, LocalDate ayer) {
        double pts = f.valores().de("glass") + f.valores().de("marco");
        record TecDia(int tec, LocalDate dia) {}
        Map<TecDia, List<Evento>> porDia = new LinkedHashMap<>();
        for (List<Evento> l : f.porDia().subMap(desde, false, ayer, true).values())
            for (Evento e : l)
                if (!e.extra() && f.papel(e.idTec()).cuentaEnEquipo())
                    porDia.computeIfAbsent(new TecDia(e.idTec(), e.dia()), k -> new ArrayList<>()).add(e);
        List<Double> por8 = new ArrayList<>();
        porDia.forEach((k, l) -> {
            double h = f.horarios().de(k.tec(), k.dia()).horasDe(k.dia().getDayOfWeek());
            if (DiaDeLinea.de(l, h / Jornadas.HORAS_JORNADA) != DiaDeLinea.Tipo.GLASS) return;
            long cristales = l.stream().filter(e -> e.tarea() == Tarea.GLASS || e.tarea() == Tarea.MARCO).map(Evento::imei).distinct().count();
            if (cristales > 0) por8.add(cristales / h * 8);
        });
        if (por8.isEmpty()) return new Fila("Cristal (glass + marco)", pts, pts * MINUTOS_PUNTO, null, null, "sin datos suficientes", true);
        double m = mediana(por8);
        String base = String.format(Referencias.ES, "%d días de glass · %.1f cristales por día de 8 h (referencia %.0f)", por8.size(), m, CRISTALES_POR_DIA);
        return new Fila("Cristal (glass + marco)", pts, pts * MINUTOS_PUNTO, 8 * 60 / m, (CRISTALES_POR_DIA / m - 1) * 100, base, true);
    }
```

`est/Anotacion.java`:
- las filas, para los `TALLER` con `MIN_TELEFONOS = 20` teléfonos R o más (los `TelDia` de `porTd` de ese técnico);
- la media: `fila(Indicadores.ID_EQUIPO, "Media del taller", true, Indicadores.equipo(f).tecnicos(), x, tds, tasaModelo)`.

`est/RitmoDelDia.java`: `tecs` con `t.papel().cuentaEnEquipo()`.

`est/Controles.java`:
- control 3: `if (t.papel() == Papel.APOYO) continue;`;
- fuera el control 8 entero (`deNoCuenta` ya no existe).

`EstadisticasDAO.tecnicos()` no cambia: `Papel.valueOf` lee `TALLER`/`APOYO`.

Pruebas que quedan con los papeles viejos (`Fabrica`, `FotoMemoTest`, `RendimientoEstadisticasTest`, el resto de
`IndicadoresTest`, `VistasTest`, `ReferenciasTest` y `ControlesTest`):
- `REPARACION`/`CRISTAL` → `TALLER`;
- `NO_CUENTA` → `APOYO`;
- se borran las que solo probaban la posventa, «no cuenta» o los dos grupos («Línea de cristal», `grupo:cristal`).

Cada prueba borrada se nombra en el commit.

Run: `mvn -q test -Dtest='*Test' -Dsurefire.failIfNoSpecifiedTests=false -pl . 2>&1 | grep -E "Tests run|FAIL" | tail -5` (o la suite
de `estadisticas` con `-Dtest='com.reparaciones.servidor.estadisticas.**'`)
Expected: verde.

- [ ] **Step 5: Avisos a la foto en las escrituras a medias (Minor 2)**

En `RendimientoService.tareaHoraria`, cada intento de escribir en la tabla marca que la tabla pudo cambiar, aunque falle:

```java
        boolean cambioTabla = false, calibrado = false;
        try {
            calibrado = calibradoEsteMes() || dao.calibracionIntentada(mes);
            if (!calibrado) {
                cambioTabla = true;                 // pase lo que pase, puede haber escrito algo (autocommit)
                calibrar();
                calibrado = true;
                dao.apuntarCalibracion(mes);        // y no se repite cada hora
            }
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la calibración falló; se siguen usando los últimos valores", e);
        }
        try {
            if (calibrado && !dao.hayIgualacion(mes)) { cambioTabla = true; igualarGlass(mes); }   // después de calibrar
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la igualación de glass falló; se reintenta en una hora", e);
        }
        if (cambioTabla) estadisticas.invalidar();   // ya escrito (o a medias): la foto nueva verá lo que haya
```

`cambioTabla` deja de depender de `calibradoEsteMes()` después de calibrar. Con eso, el mes se rehace también cuando la
calibración no guardó nada. Es una vez al mes, así que sale barato. Si alguna prueba comprobaba lo contrario
(«calibrar sin casos no rehace el mes»), se cambia y se dice en el commit.

En `cambiarPuntos`, el bucle de escritura va así:

```java
        StringBuilder det = new StringBuilder();
        boolean escrito = false;
        try {
            for (VistasRendimiento.CambioValor c : cambios) {
                // … igual que ahora; justo después de cada quitarAMano / fijarAMano / actualizar:  escrito = true;
            }
        } catch (RuntimeException e) {
            if (escrito) apuntarRehacer();   // lo escrito se queda (cada UPDATE se confirma solo): la tarea de cada hora rehace el mes
            throw e;
        } finally {
            if (escrito) estadisticas.invalidar();
        }
        if (det.length() == 0) return;
        logDao.insertar(idUsu, "PUNTOS_FILA", det.toString());
        rehacerMes(YearMonth.from(hoy()));
```

Se quita el `estadisticas.invalidar()` que había antes del Log: ahora lo hace el `finally`.

`RendimientoDAO.registro`: se añade `'EDITAR_PUNTOS'` a la lista de `ACCION IN (…)` y al javadoc («… y los cambios desde
Datos y método de Estadísticas»).

Run: `mvn -q test -Dtest='RendimientoServiceTest,RendimientoCambiosTest,RendimientoDAOTest' 2>&1 | tail -20`
Expected: verde.

- [ ] **Step 6: Usuarios, contrato y documentación de la API**

`administracion/UsuariosController.java`:
- el javadoc de `cambiarPapel` sube encima de `@PutMapping` (Minor 4) y dice: «Grupo del técnico, Taller o Apoyo (spec
  §9.3). Lo cambia solo el ADMIN; va al Log, avisa a las estadísticas y rehace el mes del rendimiento»;
- fuera `import …rendimiento.Grupo`, y la rama `TALLER` y el `antes` de `papelDe`;
- los mensajes y la conversión:

```java
    static final String MSG_PAPEL_SIN_TECNICO = "Solo las personas con el rol Técnico tienen grupo.";
    static final String MSG_GRUPO_NO_VALIDO = "Grupo no válido.";

    public record PapelRequest(@Schema(allowableValues = {"TALLER", "APOYO"}) String papel) {}

    /** El grupo pedido; 422 si no es TALLER ni APOYO (los cinco papeles de la 1.15.0 ya no existen). */
    static Papel papelDe(String pedido) {
        if (pedido != null) for (Papel p : Papel.values()) if (p.name().equals(pedido)) return p;
        throw ValidacionUsuarios.regla(MSG_GRUPO_NO_VALIDO);
    }
```

En el cuerpo, `Papel nuevo = papelDe(req.papel());`. El resto no cambia: mismo valor → `return`; si no, se guarda, se
avisa a la foto, va al Log y se rehace el mes.

`administracion/UsuarioVista.java`: `allowableValues = {"TALLER", "APOYO"}`, y el javadoc sin el puente.

`docs/api_contract.md`:
- sección «Estadísticas (1.15.0)»: `grupos` con un solo grupo «Taller» (`grupo:taller`); `papel` `TALLER`/`APOYO`; fuera
  posventa, «no cuenta», «Línea de cristal» y el control de «No cuenta»; «la foto puntúa con la tabla vigente: glass, marco
  y láser igualados (§10.3)»; quién invalida la foto (añadir `RendimientoService`: puntos por fila, calibración e
  igualación);
- `PUT /api/usuarios/{idUsu}/papel-estadistica`: `TALLER`/`APOYO`, los dos 422 nuevos y fuera el párrafo del puente;
- `GET /api/rendimiento/puntos-fila`: el registro trae también `EDITAR_PUNTOS`;
- Minor 5: la línea en blanco antes de `## Carga por puntos y rendimiento`, y fuera la retirada repetida de `GET
  /api/reparaciones/estadisticas/puntos`.

Run:
```bash
grep -rnE "NO_CUENTA|POSVENTA|CRISTAL|cuentaEnRitmo|ORDEN_GRUPOS|Línea de cristal|grupo:cristal|grupo:reparacion" src/main docs | grep -v "nsys/\|pedidos/"
mvn -q test 2>&1 | tail -15
```
Expected:
- el grep no encuentra nada, salvo textos de piezas y tareas («cristal» como trabajo en `Tareas`, `Calibracion` o
  `Composicion`): cada uno se mira;
- la suite entera, en verde, con `OpenApiContractTest`. Deja `target/openapi.json` para la Tarea 31.

- [ ] **Step 7: Commit**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos
git add -A src docs
git commit -m "feat(estadisticas): un solo equipo Taller y Apoyo en las estadisticas de la 1.15.0; cristal medido en dias de glass; fuera el puente Grupo"
```

En el cuerpo del commit:
- las pruebas borradas o cambiadas, con el porqué;
- los Minor de la revisión del merge que se cierran: 2, 3, 4, 5, 6 y 7.

---

### Task 31: Estadísticas y Usuarios con un solo equipo, y el menú (web)

**Cambia código de:**
- la 1.15.0: `src/modules/estadisticas/{formato.ts,PestanaDia,PestanaEquipo,PestanaProductividad,PestanaMetodo}.tsx`,
  `src/modules/gestion/usuarios/{textos.ts,columnas.tsx}` y `src/app/shell/navegacion.ts`;
- nuestras Tareas 16 y 26 (`validacion.ts`, `CambiarRolesDialog.tsx`), 17 (`rutas.tsx`, `RendimientoPage.tsx`) y el merge
  (`router.tsx`, `api.ts`).

**Leer antes:**
- el informe del merge, sección «Web» y «Rutas y nombres»;
- la revisión, Minor 8;
- `src/modules/estadisticas/{PestanaDia,PestanaEquipo,PestanaProductividad,PestanaMetodo}.tsx` enteras;
- `src/modules/gestion/usuarios/{columnas.tsx,CambiarRolesDialog.tsx,validacion.ts,api.ts,UsuariosPage.tsx}`;
- `src/app/shell/{navegacion.ts,SubNav.tsx}` y `src/shared/lib/enlaces.ts`;
- `src/modules/estadisticas/rutas.tsx` y `src/app/router.tsx`, líneas 100-114.

**Files** (worktree `C:\Users\dev\Documents\wt\web-carga-puntos`):
- Modify: `api/openapi.json`, `src/shared/api/schema.d.ts`
- Modify: `src/modules/estadisticas/{formato.ts,PestanaDia.tsx,PestanaEquipo.tsx,PestanaProductividad.tsx,PestanaMetodo.tsx,rutas.tsx}`, `src/modules/estadisticas/rendimiento/RendimientoPage.tsx`
- Modify: `src/modules/gestion/usuarios/{textos.ts,columnas.tsx,validacion.ts,CambiarRolesDialog.tsx,api.ts,UsuariosPage.tsx}`
- Modify: `src/shared/lib/enlaces.ts`, `src/app/shell/{navegacion.ts,SubNav.tsx}`, `src/app/router.tsx`
- Test:
  - `src/modules/estadisticas/{PestanaDia,PestanaEquipo,PestanaProductividad,PestanaMetodo}.test.tsx`, `formato.test.ts`,
    `test/datos.ts`, `rutas.test.tsx`;
  - `src/modules/gestion/usuarios/{columnas,UsuariosPage,validacion,CambiarRolesDialog?}.test.tsx`: los que existan;
  - `src/app/shell/{navegacion.test.ts,SubNav.test.tsx}`;
  - `tests/local/{estadisticas.spec.ts,estadisticasFalsas.ts,carga-puntos-visual.spec.ts}`, `tests/e2e/estadisticas.spec.ts`
    (solo los textos y comentarios de «grupo»).

**Interfaces:**
- Consumes: `target/openapi.json` de la Tarea 30 (`UsuarioVista.papelEstadistica` y `PapelRequest.papel` como
  `'TALLER' | 'APOYO'`).
- Produces:
  - `Enlace.excepto?: string[]`: rutas, con sus hijas, en las que el enlace no sale activo aunque estén bajo su `to`;
  - `EntradaEstadisticas()` en `estadisticas/rutas.tsx`;
  - `useCambiarPapel(): UseMutationResult<void, Error, { idUsu: number; papel: Grupo }>`, que recarga
    `['estadisticas']` y `['rendimiento']`;
  - `columnasUsuarios({ …, onCambiarGrupo: (u: UsuarioVista, grupo: Grupo) => void, … })`. Sustituye a
    `onCambiarPapel`, con la columna `id: 'grupo'`;
  - fuera `PAPELES` (5) y `MSG_ERROR_PAPEL` de `textos.ts`, `grupoDePapel()` de `validacion.ts`, `NOMBRE_PAPEL` de
    `formato.ts` y el selector «Grupo» de `CambiarRolesDialog`;
  - `MSG_ERROR_GRUPO = 'No se pudo cambiar el grupo.'`.

**Decisiones de esta tarea (para confirmar con Imad; van a la decisión de la Tarea 32):**
- **Un solo control del grupo: el desplegable de la columna «Grupo»** de la tabla de Usuarios (el de la 1.15.0), solo para
  el ADMIN. RENDIMIENTO ve el texto. Sale el selector «Grupo» de «Cambiar roles». Por qué:
  - es lo que ya usa el admin en producción desde el 21/12;
  - es un clic sin abrir ventana, y el estado y el control están en el mismo sitio;
  - «Cambiar roles» vuelve a ser solo roles, sin dos PUT encadenados en un «Guardar».
  Se aparta del §12.3 del spec («en Cambiar roles»): la Tarea 32 lo corrige allí. A quien se le da el rol Técnico empieza en
  Taller (valor por defecto de la columna) y se cambia después en la tabla.
- **Menú:** se quedan dos enlaces en «Estadísticas»:
  - «Rendimiento» (1.15.0, ADMIN; su página se titula «Rendimiento del taller»);
  - «Carga por puntos» (la nuestra, RENDIMIENTO).
  El título de nuestra página pasa de «Rendimiento» a **«Carga por puntos»**, para que menú y título digan lo mismo. Por qué
  no una sola entrada, como quiere el spec (§12.2 y §13: las pestañas de la 1.15.0 dentro de nuestra vista y abiertas a
  RENDIMIENTO):
  - las dos pantallas tienen permisos distintos;
  - juntarlas es otro trabajo, fuera de este encargo;
  - «Rendimiento» ya es el nombre de la de la 1.15.0 en producción;
  - «Carga por puntos» dice a qué sirve la nuestra: el 100 % del panel, los objetivos y las tablas de puntos.
  Queda como decisión abierta en la Tarea 32.
- **El enlace «Rendimiento» no puede llevar `end`:** la 1.15.0 vive en `/estadisticas/dia`, `/equipo`… y con `end` dejaría
  de salir activo en todas. Por eso se añade `excepto: ['/estadisticas/rendimiento']`: debajo de esa ruta, el enlace se
  pinta como si tuviera `end`.
- **`/estadisticas`:**
  - ADMIN → `/estadisticas/dia`, como hoy;
  - solo RENDIMIENTO → `/estadisticas/rendimiento` (Minor 8: los favoritos de antes del merge);
  - los demás → aviso y `/reparaciones`.

- [ ] **Step 1: Contrato**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test -Dtest=OpenApiContractTest 2>&1 | tail -5
cp target/openapi.json /c/Users/dev/Documents/wt/web-carga-puntos/api/openapi.json
cd /c/Users/dev/Documents/wt/web-carga-puntos && npm run api:types:offline
npx tsc --noEmit 2>&1 | head -30
```
Expected: errores solo donde se usan los papeles viejos (`columnas.tsx`, `textos.ts`, `CambiarRolesDialog.tsx` y
fixtures). Se arreglan abajo.

- [ ] **Step 2: Pruebas que fallan**

`src/modules/gestion/usuarios/columnas.test.tsx`. La primera prueba pasa a ser esta. Los fixtures llevan
`papelEstadistica: 'TALLER'`:

```tsx
  it('grupo: desplegable Taller/Apoyo con el actual; elegir otro avisa; sin rol Técnico no hay desplegable', async () => {
    const { onCambiarGrupo } = montar()
    const combo = within(fila('Persona A')).getByRole('combobox', { name: 'Grupo de Persona A' })
    expect(combo).toHaveDisplayValue('Taller')
    expect(within(combo).getAllByRole('option').map((o) => o.textContent)).toEqual(['Taller', 'Apoyo'])
    await userEvent.selectOptions(combo, 'Apoyo')
    expect(onCambiarGrupo).toHaveBeenCalledWith(usuarios[0], 'APOYO')
    const c = within(fila('Persona C'))
    expect(c.getByText('sin rol Técnico')).toBeInTheDocument()
    expect(c.queryByRole('combobox')).not.toBeInTheDocument()
  })

  it('una sola columna de grupo, «Grupo»; con soloHorario se lee y no se cambia', () => {
    montar({ soloHorario: true })
    expect(screen.getAllByRole('columnheader').map((h) => h.textContent)).not.toContain('Papel en estadísticas')
    expect(screen.getByRole('columnheader', { name: 'Grupo' })).toBeInTheDocument()
    expect(within(fila('Persona A')).getByText('Taller')).toBeInTheDocument()
    expect(within(fila('Persona A')).queryByRole('combobox')).not.toBeInTheDocument()
  })
```

En `montar`, `onCambiarPapel` → `onCambiarGrupo`.

`UsuariosPage.test.tsx`:
- fuera las 5 pruebas del puente (CRISTAL→Taller…);
- `CambiarRolesDialog` ya no tiene «Grupo»: `expect(screen.queryByRole('combobox', { name: 'Grupo' })).toBeNull()` al
  abrirlo;
- elegir «Apoyo» en la columna manda `PUT …/papel-estadistica {papel: 'APOYO'}` con msw y recarga la lista;
- si falla, sale «No se pudo cambiar el grupo.».

`src/app/shell/SubNav.test.tsx`:

```tsx
  it('en /estadisticas/rendimiento solo «Carga por puntos» está activa; en /estadisticas/equipo, «Rendimiento»', () => {
    const { unmount } = renderConProviders(<SubNav />, { sesion: SESION_ADMIN, ruta: '/estadisticas/rendimiento' })
    expect(columna().getByRole('link', { name: 'Carga por puntos' })).toHaveAttribute('aria-current', 'page')
    expect(columna().getByRole('link', { name: 'Rendimiento' })).not.toHaveAttribute('aria-current')
    unmount()
    renderConProviders(<SubNav />, { sesion: SESION_ADMIN, ruta: '/estadisticas/equipo' })
    expect(columna().getByRole('link', { name: 'Rendimiento' })).toHaveAttribute('aria-current', 'page')
    expect(columna().getByRole('link', { name: 'Carga por puntos' })).not.toHaveAttribute('aria-current')
  })
```

`src/modules/estadisticas/rutas.test.tsx`. En el `describe` de las dos pantallas, `RedirigirADia` pasa a
`EntradaEstadisticas`, fuera de `RequiereAdminEstadisticas`:

```tsx
  it('/estadisticas: el admin va a la de la 1.15.0 y RENDIMIENTO sin ADMIN a la carga por puntos', () => {
    const { unmount } = renderConProviders(juntas, { sesion: SESION_ADMIN, ruta: '/estadisticas', patron: '*' })
    expect(screen.getByText('Rendimiento del taller')).toBeInTheDocument()
    unmount()
    renderConProviders(juntas, { sesion: SESION_RENDIMIENTO, ruta: '/estadisticas', patron: '*' })
    expect(screen.getByText('Carga por puntos')).toBeInTheDocument()
  })
  it('/estadisticas sin ninguno de los dos roles: aviso y a /reparaciones', () => {
    renderConProviders(juntas, { sesion: SESION_SUPER, ruta: '/estadisticas', patron: '*' })
    expect(screen.getByText('Inicio de reparaciones')).toBeInTheDocument()
  })
```

En `juntas`, `<Route path="/estadisticas" element={<EntradaEstadisticas />} />` va fuera del grupo de
`RequiereAdminEstadisticas`, igual que en el router.

Estadísticas:
- `test/datos.ts`:
  - un solo grupo `{ id: 'grupo:taller', nombre: 'Taller', … }`;
  - papeles `TALLER`/`APOYO`;
  - `objetivos` con `grupo: 'taller'`.
- `PestanaProductividad.test.tsx`: `la media de cristal se rotula por su id` pasa a esta:

```tsx
  it('la barra de la media se rotula «Media del equipo»', async () => {
    montar(prod)
    expect(await screen.findByText('Media del equipo')).toBeInTheDocument()
    expect(screen.queryByText(/cristal/i)).toBeNull()
  })
```

- `PestanaDia.test.tsx`, `PestanaEquipo.test.tsx` y `PestanaMetodo.test.tsx`:
  - fuera las filas `POSVENTA` y la píldora «posventa»;
  - una prueba por pestaña: «un solo grupo Taller; no sale “Línea de cristal” ni “Reparación (batería…)”».

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/gestion/usuarios src/modules/estadisticas src/app/shell 2>&1 | tail -30`
Expected: fallan las nuevas.

- [ ] **Step 3: Usuarios**

- `validacion.ts`: fuera `grupoDePapel()` y su comentario del puente. `GRUPOS`, `Grupo` y `ETIQUETA_GRUPO` se quedan.
- `textos.ts`: fuera `PAPELES`, y `MSG_ERROR_PAPEL` → `MSG_ERROR_GRUPO = 'No se pudo cambiar el grupo.'`.
- `columnas.tsx`: la columna `papel` pasa a ser esta:

```tsx
    {
      id: 'grupo',
      header: 'Grupo',
      size: ANCHOS_USUARIOS.grupo,
      cell: ({ row }) => {
        const u = row.original
        if (u.idTec == null || u.papelEstadistica == null) return <span className="text-texto-sub">sin rol Técnico</span>
        // RENDIMIENTO sin ADMIN lo ve pero no lo cambia (el PUT es solo del admin, spec §9.3).
        if (soloHorario) return ETIQUETA_GRUPO[u.papelEstadistica]
        return (
          <select aria-label={`Grupo de ${u.nombre}`} value={u.papelEstadistica}
            className="h-7 max-w-full rounded-md border border-borde-input bg-white px-1.5 text-[12.5px]"
            onChange={(e) => onCambiarGrupo(u, e.target.value as Grupo)}>
            {GRUPOS.map((g) => <option key={g} value={g}>{ETIQUETA_GRUPO[g]}</option>)}
          </select>
        )
      },
    },
```

  `ANCHOS_USUARIOS.papel: 150` → `grupo: 110`. Es el ancho de la columna de TanStack, no un ancho nuevo de CSS. Cambia la
  captura de escritorio de Usuarios a propósito (Tarea 21).
- `UsuariosPage.tsx`: `onCambiarPapel` → `onCambiarGrupo: (u, grupo) => { setError(null); mutarPapel({ idUsu: u.idUsu,
  papel: grupo }, { onError: () => setError(MSG_ERROR_GRUPO) }) }`.
- `api.ts`, `useCambiarPapel`:
  - el tipo de `papel` pasa a `Grupo`;
  - en `onSuccess`, también `void qc.invalidateQueries({ queryKey: ['rendimiento'] })` (literal: un módulo no importa de
    otro), porque el servidor rehace el mes;
  - el comentario, sin el puente.
- `CambiarRolesDialog.tsx`:
  - fuera el estado `papel`, `papelAntes`, `conGrupo`, `papelCambia`, `useCambiarPapel` y el `<select aria-label="Grupo">`;
  - `puedeGuardar` vuelve a `roles.length > 0 && rolesCambian && !cambiar.isPending`;
  - el javadoc dice que el grupo se cambia en la columna «Grupo».

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/gestion/usuarios 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 4: Estadísticas sin grupos de cristal**

- `formato.ts`: fuera `NOMBRE_PAPEL` (nadie lo usa fuera de sus pruebas).
- `PestanaDia.tsx` y `PestanaEquipo.tsx`:
  - fuera `sinRitmo` y la píldora «posventa». El ritmo y el objetivo salen siempre;
  - en Equipo, la fila de suma «Todo el grupo» → «Todo el equipo».
- `PestanaProductividad.tsx`:
  - fuera la píldora «posventa»;
  - `const etiqueta = b.media ? 'Media del equipo' : b.nombre`.
  - `CATEGORIAS` se queda: su «Cristal» es la categoría de trabajo (glass, marco y láser), no un grupo.
- `PestanaMetodo.tsx`:
  - fuera `GRUPOS`. La tabla de objetivos pinta una `FilaGrupo` «Taller» y las filas de `m.objetivos`;
  - fuera el texto «posventa: sin objetivo de ritmo»;
  - la nota de la calibración: «… Cristal: cristales por día de 8 horas en los días de glass (días con el 90 % o más de
    sus puntos en glass, marco y láser) frente a la referencia de 12.»
- `tests/local/estadisticasFalsas.ts`: un grupo `grupo:taller` «Taller», papeles `TALLER`, objetivos `grupo: 'taller'`.
- `tests/local/estadisticas.spec.ts`: lo que busque «Línea de cristal» pasa a «Taller».
- `tests/e2e/estadisticas.spec.ts`: solo los comentarios y textos de la prueba del apoyo («sale del equipo»). La limpieza
  ya devuelve el papel que leyó.

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 5: Menú y entrada de `/estadisticas`**

`src/shared/lib/enlaces.ts`:

```ts
export type Enlace = {
  to: string
  label: string
  icono: LucideIcon
  badge?: 'pendientes' | 'asignaciones'
  end?: boolean
  /** Rutas (con sus hijas) bajo `to` en las que el enlace no sale activo: allí se pinta como si tuviera `end`. Para
   *  «Rendimiento» (/estadisticas, con sus pestañas /estadisticas/dia…), que no debe encenderse en /estadisticas/rendimiento. */
  excepto?: string[]
}
```

`src/app/shell/SubNav.tsx`:
- `GrupoLateral` le pasa `pathname` a `EnlaceLateral`;
- en `EnlaceLateral`:

```tsx
  const fuera = e.excepto?.some((p) => matchPath({ path: p, end: false }, pathname) !== null) ?? false
  // …
    <NavLink to={e.to} end={e.end || fuera} …>
```

`dentro`, el del grupo, no cambia: en `/estadisticas/rendimiento` se sigue estando dentro de «Estadísticas».

`src/app/shell/navegacion.ts`:

```ts
  if (tiene(sesion, 'ADMIN'))
    estadisticas.push({ to: '/estadisticas', label: 'Rendimiento', icono: ChartColumn, excepto: ['/estadisticas/rendimiento'] })
  if (tiene(sesion, 'RENDIMIENTO')) estadisticas.push({ to: '/estadisticas/rendimiento', label: 'Carga por puntos', icono: Gauge })
```

`src/modules/estadisticas/rutas.tsx`:
- fuera `RedirigirADia` como ruta de `/estadisticas`. Se queda para las pestañas desconocidas, que lo usa
  `EstadisticasPage`;
- nueva:

```tsx
/** /estadisticas: el admin va a la 1.15.0 (/estadisticas/dia, con el periodo de la dirección); quien solo tiene
 *  RENDIMIENTO, a la carga por puntos (sus favoritos de antes del merge); los demás, aviso y /reparaciones. */
export function EntradaEstadisticas() {
  const { sesion } = useSession()
  const { search } = useLocation()
  const { mostrarError } = useAlerta()
  const admin = tiene(sesion, 'ADMIN')
  const rendimiento = tiene(sesion, 'RENDIMIENTO')
  useEffect(() => {
    if (!admin && !rendimiento) mostrarError(MSG_SIN_PERMISOS)
  }, [admin, rendimiento, mostrarError])
  if (admin) return <Navigate to={{ pathname: '/estadisticas/dia', search }} replace />
  if (rendimiento) return <Navigate to="/estadisticas/rendimiento" replace />
  return <Navigate to="/reparaciones" replace />
}
```

`src/app/router.tsx`:
- `{ path: '/estadisticas', element: <EntradaEstadisticas /> }` sale de los hijos de `RequiereAdminEstadisticas`;
- dentro se queda solo `/estadisticas/:pestana`.

`src/modules/estadisticas/rendimiento/RendimientoPage.tsx`: `<h1 …>Rendimiento</h1>` → `Carga por puntos`. Cambiar las
pruebas que busquen el título.

En el móvil: no hay anchos nuevos. El menú del móvil reutiliza `GrupoLateral`, así que el arreglo del enlace también vale
allí.

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/app src/modules/estadisticas 2>&1 | tail -15`
Expected: verde.

- [ ] **Step 6: Todo**

```bash
cd /c/Users/dev/Documents/wt/web-carga-puntos
grep -rnE "NO_CUENTA|POSVENTA|CRISTAL|Línea de cristal|grupo:cristal|grupo:reparacion|grupoDePapel|Papel en estadísticas" src tests | grep -v "schema.d.ts"
npm run typecheck && npm run lint
VITEST_MAX_WORKERS=3 npx vitest run 2>&1 | tail -8
```
Expected:
- el grep, vacío;
- `typecheck` limpio y `lint` sin errores (los avisos de antes);
- vitest en verde salvo el conocido de `PedidosFiltros` («con menos de 2 caracteres…»).

La prueba visual de escritorio se renueva en la Tarea 21, porque cambian el menú, la columna de Usuarios, los grupos de
Estadísticas y el título.

- [ ] **Step 7: Commit**

```bash
git add -A api src tests
git commit -m "feat(estadisticas): un solo equipo en las pantallas de la 1.15.0, una columna «Grupo» en Usuarios y el menu de Estadisticas sin dos enlaces activos"
```

---

### Task 32: Documentación del equipo único (raíz)

**Cambia:**
- la documentación de la 1.15.0: `docs/modulos/estadisticas.md`;
- la de usuarios: `docs/modulos/usuarios-y-roles.md`;
- la nuestra (Tarea 21): `docs/modulos/rendimiento-y-carga.md` y `docs/decisiones/2026-12-17-carga-por-puntos.md`;
- el spec.

**Leer antes:**
- lo que dejaron las Tareas 29-31 (sus commits);
- el informe y la revisión del merge (Important 1 y Minor 1);
- `docs/decisiones/2026-12-15-estadisticas-foto-en-memoria.md` (la forma de una decisión);
- los §8 y §9 de `docs/modulos/estadisticas.md`.

**Files** (worktree `C:\Users\dev\Documents\wt\docs-carga-puntos`):
- Modify: `docs/modulos/estadisticas.md`, `docs/modulos/usuarios-y-roles.md`, `docs/modulos/rendimiento-y-carga.md`,
  `docs/decisiones/2026-12-17-carga-por-puntos.md`
- Create: `docs/decisiones/2026-12-21-estadisticas-un-solo-equipo.md`
- Modify: `docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md` (§9.3, §11.1, §12.2, §12.3, §13 y §15)
- Modify: `docs/modulos/web-en-el-movil.md`, solo si su fila de Estadísticas nombra el título «Rendimiento» de nuestra
  página

**Interfaces:**
- Consumes: el comportamiento final de las Tareas 29-31.
- Produces: documentación sin nombres ni cifras de la empresa. En los ejemplos, «Técnico A». Las cifras de la comparación
  con el programa externo (1 493 de 1 510) ya están publicadas en el doc de la 1.15.0 y se pueden citar.

- [ ] **Step 1: `docs/modulos/estadisticas.md`**

- **§1 Quién lo ve:** colores y «sin color»: fuera la posventa; el apoyo, sin color.
- **§3.5 «Grupos, papeles y objetivos» → «Equipo y apoyo»:**
  - la tabla de cinco filas pasa a dos: `TALLER` (equipo: ritmo, objetivo y colores) y `APOYO` (cuenta en los teléfonos
    del taller, no en jornadas, medias ni objetivo);
  - un párrafo: «no hay línea de cristal aparte: glass, marco y láser se igualan cada mes con la reparación (rendimiento,
    §10.3 del spec de la carga por puntos) y la foto puntúa con esa tabla»;
  - el objetivo de cada técnico se compara con el resto del taller;
  - la conversión del 21/12 (REPARACION/CRISTAL → TALLER; APOYO/POSVENTA/NO_CUENTA → APOYO).
- **§3.6:**
  - la fila «Cristal» de la calibración se mide en los días de glass de todo el taller, con su definición;
  - «Cómo anota»: del taller, con 20 teléfonos R o más; «Media del taller».
- **§3.7 Controles:** fuera el de «No cuenta».
- **§4 La foto en memoria:**
  - la lista de quién llama a `invalidar()` (Minor 1) suma `RendimientoService`: puntos por fila (también si falla a
    medias), calibración e igualación de la tarea de cada hora;
  - «la foto lee `Dificultad_puntos.PUNTOS` tal cual: los valores igualados y los puestos a mano».
- **§6 Base de datos:**
  - en el `erDiagram`, `Tecnico.PAPEL_ESTADISTICA` es `enum TALLER_APOYO`;
  - `Dificultad_puntos` con `PUNTOS_ERP`, `A_MANO`, `CALCULADO_AT`;
  - fuera la línea del relleno inicial de cinco valores. En su lugar, la conversión y las copias `Tecnico_papel_antes` /
    `Dificultad_puntos_antes`.
- **§7 Web:**
  - un grupo «Taller» en cada pestaña;
  - Usuarios con la columna «Grupo» (Taller/Apoyo, solo ADMIN);
  - el menú con «Rendimiento» y «Carga por puntos».
- **§8 Diferencias con el programa externo.** Filas nuevas:
  - «Un solo equipo: el programa externo separa la línea de cristal; el ERP la mete en el taller con la escala igualada»
    → siempre;
  - «Glass, marco y láser valen v7 × factor del mes, no la v7» → siempre;
  - «Desde la primera hora tras el despliegue de la carga por puntos, la calibración automática cambia los valores
    medibles por tiempo («otro» sube de 0,75 a ~1,2) y la igualación cambia glass, marco y láser. La comparación de la
    1.15.0 (1 493 de 1 510) deja de valer; para comparar, el programa externo y el ERP tienen que usar la misma tabla. Lo que
    se quiera conservar se fija a mano (A_MANO)» → siempre (decisión de Imad, 21/12);
  - la fila de NO_CUENTA pasa a «el apoyo (antes también “no cuenta”) cuenta en los teléfonos del taller».
- **§9 Qué mirar:**
  - fuera «su papel es NO_CUENTA»;
  - nueva: «una cifra de glass cambió el día 1: es la igualación (Log `IGUALACION_GLASS`)»;
  - nueva: «cambiaron todas las cifras la primera hora: calibración (Log `CALIBRACION_PUNTOS`)».

- [ ] **Step 2: `usuarios-y-roles.md`, el módulo y la decisión nuestros**

- `docs/modulos/usuarios-y-roles.md`:
  - una sola columna «Grupo» (Taller/Apoyo), con el desplegable solo para el ADMIN;
  - fuera el enum de 5 valores y el punto «provisional» del puente;
  - «Cambiar roles» ya no lleva grupo.
- `docs/modulos/rendimiento-y-carga.md`:
  - el párrafo «Junto a la 1.15.0 (provisional)» se sustituye por «Las Estadísticas de la 1.15.0 usan el mismo grupo y la
    misma tabla (igualada)»;
  - las dos pantallas en el menú;
  - la primera hora tras el despliegue (calibración e igualación cambian las cifras de las dos pantallas; fijar a mano lo que
    se quiera conservar);
  - la migración nueva y su vuelta atrás (`vuelta-atras-carga-puntos.sql`);
  - el registro trae `EDITAR_PUNTOS`.
- `docs/decisiones/2026-12-17-carga-por-puntos.md`, consecuencias:
  - la conversión de papeles;
  - la calibración del despliegue (aceptada por Imad el 21/12);
  - el enlace a la decisión nueva.

- [ ] **Step 3: Decisión nueva `docs/decisiones/2026-12-21-estadisticas-un-solo-equipo.md`**

Con la forma de las otras (contexto, decisión, alternativas, consecuencias):
- **Contexto:**
  - la 1.15.0 copió el modelo del programa externo: grupos Reparación y Línea de cristal, posventa sin objetivo, «no cuenta»;
  - la carga por puntos decidió el 18/12 un solo equipo con la escala igualada;
  - las dos convivían con un puente desde el merge del 21/12.
- **Decisión (Imad, 21/12):**
  - un solo equipo, Taller, y el apoyo aparte, también en las Estadísticas;
  - conversión REPARACION/CRISTAL → TALLER y APOYO/POSVENTA/NO_CUENTA → APOYO;
  - todo sale en la misma versión.
- **Por qué se deja el modelo del programa externo:**
  - hay técnicos que hacen glass y reparación: un grupo fijo por persona compara sus días con la línea equivocada;
  - la causa de separar era la escala, y la igualación mensual la arregla (un día completo vale lo mismo en las dos líneas);
  - dos modelos en el mismo ERP darían dos «rendimientos» distintos para la misma persona;
  - posventa vuelve cuando el ERP tenga las revisiones.
- **Alternativas descartadas:**
  - mantener los cinco papeles con el puente (dos verdades);
  - una 1.15.x aparte (dos despliegues que tocan lo mismo).
- **Consecuencias:**
  - se pierde la coincidencia con el programa externo (§8 de `estadisticas.md`);
  - la fila «Cristal» de la calibración pasa a días de glass;
  - quien estaba en «no cuenta» pasa a apoyo y su trabajo suma en los teléfonos del taller. Los inactivos sin rol Técnico
    no se pueden cambiar desde la web: quedan en apoyo;
  - un solo control del grupo, la columna de Usuarios. Se aparta del §12.3 del spec;
  - el límite conocido: se igualan líneas, no personas.
- **Decisiones técnicas** de las Tareas 29-31, una línea cada una:
  - la marca «a mano» de lo que el admin cambió;
  - las copias `*_antes`;
  - `grupos` sigue siendo una lista de un elemento;
  - fuera el control «No cuenta»;
  - «Cómo anota» con 20 teléfonos R;
  - `excepto` en el menú;
  - `/estadisticas` según el rol.

- [ ] **Step 4: El spec**

En `docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md`:
- **§9.3:** «el grupo se cambia en la columna «Grupo» de Gestión › Usuarios, solo el ADMIN»;
- **§12.3:** lo mismo, y fuera «Selector «Grupo» en Cambiar roles»;
- **§11.1:** la migración va sobre la base de la 1.15.0 (conversión, copias, sin pisar valores) y tiene vuelta atrás en su
  fichero;
- **§12.2 y §13:**
  - las Estadísticas de la 1.15.0 ya usan Taller/Apoyo y la tabla igualada (hecho el 21/12);
  - queda abierto juntar las dos pantallas y abrirlas a RENDIMIENTO;
- **§15:** el punto 3 dice que la base inicial cambia las cifras de las Estadísticas en la primera hora.

- [ ] **Step 5: Commit**

```bash
cd /c/Users/dev/Documents/wt/docs-carga-puntos
git add docs/modulos docs/decisiones docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md
git commit -m "docs(estadisticas): un solo equipo Taller y Apoyo con la escala de glass igualada, la calibracion del despliegue y decision de dejar el modelo del programa externo"
```

---

## Cierre

### Task 21: Documentación, E2E, prueba visual y estado

**Orden:** se hace **la última**, después de la 32. Recoge también lo del 18/12 (Tareas 22-28) y lo del 21/12 (Tareas 29-32).

**Ampliación del 21/12 (después de las Tareas 29-32).** Lo de abajo se añade a los Steps 2, 3 y 5 y al guion; lo demás de
la tarea sigue igual. **Leer antes:** los commits de las Tareas 29-32, `tests/e2e/estadisticas.spec.ts` (web; su `afterAll`
devuelve el papel que leyó) y el guion `C:\Users\dev\Documents\Apuntes\preprod\carga-puntos-preprod.md` tal como lo dejó la
Tarea 29.

- **Files, además:**
  - Modify (web): `tests/e2e/estadisticas.spec.ts`
  - Modify (fuera de los repos): `C:\Users\dev\Documents\Apuntes\preprod\carga-puntos-preprod.md`
- **Step 2, además:**
  - en `carga-puntos.spec.ts`, la prueba «la vista: cuatro pestañas» entra por **`/estadisticas/rendimiento`**: con ADMIN,
    `/estadisticas` lleva ahora a la 1.15.0 (`/estadisticas/dia`, Tarea 31). Se añade al final: «con ADMIN, `/estadisticas`
    → `/estadisticas/dia` con el título «Rendimiento del taller»; en el menú, solo «Carga por puntos» lleva
    `aria-current` en `/estadisticas/rendimiento`»;
  - en `tests/e2e/estadisticas.spec.ts`, una prueba más (solo lee):

```ts
test('un solo equipo: «Taller», sin «Línea de cristal»', async ({ page }) => {
  // adm: GET /api/estadisticas/equipo?periodo=ult7&agrupacion=semana (los parámetros que use ya la spec) →
  //   grupos.length 1, grupos[0].id 'grupo:taller', grupos[0].nombre 'Taller';
  //   ninguna fila con papel distinto de TALLER en grupos[0].tecnicos y ninguna fila de apoyo con papel distinto de APOYO
  // adm: GET /api/estadisticas/metodo → todos los objetivos con grupo 'taller'
  // login de ADMIN por la pantalla, /estadisticas/equipo → se ve «Taller» y no se ve «Línea de cristal» ni «posventa»
})
```

    Y el comentario de la prueba que pone a E2E_TEC_PRUEBA en `APOYO` pasa a «sale del equipo» (lo dejó la Tarea 31; aquí
    se comprueba que su `afterAll` devuelve `TALLER` o `APOYO`, lo que leyó).

  Run: `npx eslint tests/e2e && npx playwright test --list tests/e2e/carga-puntos.spec.ts tests/e2e/estadisticas.spec.ts`
  Expected: sin errores; la lista con la prueba nueva.
- **Step 3, además:** las referencias de escritorio **se renuevan sobre la rama ya mezclada con main** (servidor `9719a5c`
  o posterior, web `a0d9e43` o posterior): las de antes del merge no valen. Cambian a propósito, y se dice en el commit:
  - el menú de Estadísticas (dos enlaces, uno activo) y el título «Carga por puntos» de nuestra página;
  - Gestión › Usuarios: la columna «Grupo» (110 px) en vez de «Papel en estadísticas», y «Cambiar roles» sin «Grupo»;
  - las cuatro pestañas de la 1.15.0 con un solo grupo «Taller» (Hoy/Ayer, Equipo, Productividad y Datos y método), a 1280
    y a 390 px: a 390, nada desplaza la página de lado.
  Todo lo demás, **0 px** contra las referencias de main.
- **Step 5, además:** la línea de `versiones.md` **sin número**: «carga por puntos + Estadísticas a un solo equipo (las dos
  juntas, sin 1.15.x)». Sin reservar nada: la 1.16.0 (Stock móvil) y la 1.17.0 (Pedidos móvil) ya están cogidas; el
  número lo decide Imad.
- **Guion de preprod y de producción** (`Apuntes/preprod/carga-puntos-preprod.md`, y lo mismo en `Apuntes/prod-<versión>.md`):
  1. **P0** lo hizo la Tarea 29 (migración para la base de la 1.15.0, vuelta atrás y comprobación). **P1b**, su
     comprobación a mano en un esquema aparte, va antes del P2.
  2. **Orden: la migración antes del servidor.** Con los cinco papeles en la base, el servidor nuevo falla al leerlos
     (`Papel.valueOf`) en Estadísticas y en el rendimiento; el de la 1.15.0 falla igual con `TALLER`/`APOYO`. Por eso, entre la migración y el
     servidor nuevo no se deja pasar tiempo, y la vuelta atrás va siempre **antes** de arrancar el servidor anterior.
  3. **Antes de la primera vuelta de la tarea de cada hora**, con el servidor nuevo recién arrancado (tiene 3 minutos), se
     guardan los valores de las claves que mide el ERP:

```bash
M <<'SQL'
SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO FROM Dificultad_puntos
 WHERE CLAVE IN ('bateria','chasis','pantalla','camara','tapa','puerto_carga','face_id','digitalizador','otro','pulido',
                 'abrir','cerrar','glass','marco','laser') ORDER BY CLAVE;
SQL
```

     Si el servidor tarda más en arrancar que esos 3 minutos, vale la vista previa de la migración (son los mismos
     `PUNTOS`).
  4. **Después de la primera vuelta (P3)**, la misma consulta, más `CALIBRACION_PUNTOS` e `IGUALACION_GLASS` en el Log:
     - se apunta en «Resultado» cada clave que cambió, con antes y después. Se espera «otro» de 0,75 a ~1,2, y glass, marco
       y láser × el factor;
     - las de `A_MANO` 1 no pueden haber cambiado;
     - se comprueba que Estadísticas › Equipo ha cambiado (la foto se rehízo: `8a19710` y la Tarea 30).
  5. **Aviso a Imad, nada más desplegar en producción:** las cifras de Estadísticas cambian desde la primera hora y ya no
     coinciden con el programa externo (decisión del 21/12). Si quiere conservar algún valor de antes, lo fija a mano en
     Estadísticas › Carga por puntos › Puntos por fila (queda `A_MANO`) **justo después** de esa primera vuelta, con la
     tabla del punto 3 delante. Después, quién es Apoyo (marcarlo rehace el mes): hay unos 4 más que marcar.
  6. **P6, `comparar-carga.py`:** se compara con el programa externo usando la tabla que tenga el ERP **después** de la
     primera vuelta. Si el programa externo sigue con la v7, las diferencias de glass, marco, láser y las medibles se
     explican por la tabla, no son fallos (`estadisticas.md` §8).
  7. **Vuelta atrás:** `sql/vuelta-atras-carga-puntos.sql`, con el servidor nuevo ya parado, y después el servidor y la web
     de la 1.15.0 (los tags `v1.15.0`). Su vista previa dice qué valores cambiados desde el despliegue se pierden.

**Files:**
- Create (servidor): `docs/modulos/rendimiento-y-carga.md`, `docs/decisiones/2026-12-17-carga-por-puntos.md`
- Create (web): `tests/e2e/carga-puntos.spec.ts`
- Modify (web): `.env.e2e.example`
- Modify (raíz, worktree `wt/docs-carga-puntos`): el spec, si al implementar algo cambió
- Modify (fuera de los repos): `C:\Users\dev\Documents\Apuntes\versiones.md`

**Interfaces:**
- Consumes: todo lo anterior.
- Produces: la documentación de módulo, la E2E de preproducción y el estado apuntado.

- [ ] **Step 1: Documentación del módulo y decisión (servidor)**

Mirar primero cómo son los de otras versiones: `ls docs/modulos docs/decisiones`, y seguir su forma.

`docs/modulos/rendimiento-y-carga.md`, sin nombres ni cifras de la empresa:
- **Qué es:** la verde, la de arriba, el 100 %, el objetivo y la vista.
- **De dónde sale cada número**, con las fórmulas de los §5-§8 del spec.
- **Quién ve qué:** la tabla del §9.2, con Gestión › Usuarios para RENDIMIENTO (solo ⏱).
- **Días que no viene:** cómo se marcan y qué cambian (§17).
- **Las tareas automáticas:** cada hora, la base del mes y la estimación de la noche.
- **Las tablas:** valor del ERP o puesto a mano.
- **La API.**
- **Dos diagramas Mermaid:**
  - el flujo (filas → tareas → reparaciones → puntos → jornadas → nivel/objetivo → panel), tomando como base el del §4 del spec;
  - una secuencia de la tarea de cada hora:

```mermaid
sequenceDiagram
    participant T as TareaRendimiento (cada hora)
    participant S as RendimientoService
    participant D as Base
    T->>S: tareaHoraria()
    alt sin calibrar este mes (despliegue o día 1)
        S->>D: calibración (13 semanas) → Dificultad_puntos (sin tocar lo puesto a mano)
    end
    alt sin igualación este mes
        S->>D: R y G (6 meses) → glass, marco y láser = v7 × R/G (sin tocar lo puesto a mano) → Igualacion_glass
    end
    alt sin niveles del mes, o la tabla acaba de cambiar
        S->>D: nivel y objetivo de cada técnico (sin los días que no viene) → Objetivo_mes
    end
    S->>D: ¿estimación calculada hoy?
    alt no
        S->>D: media de 6 meses por tipo → Carga_estimacion (sin tocar lo puesto a mano)
    end
```

`docs/decisiones/2026-12-17-carga-por-puntos.md`: contexto, decisión y consecuencias, con D1-D14 del spec en una línea cada una, y:
- por qué los porcentajes de la carga no se calculan si falla el cálculo en puntos (se usan los de antes);
- por qué una tarea cada hora en vez de horas fijas;
- por qué un solo equipo con la escala de glass igualada y no grupos separados: hay técnicos que hacen glass y reparación, y
  un grupo fijo los compararía con la línea equivocada. Incluye el límite conocido: se igualan líneas, no personas (§10.3);
- por qué el apoyo cuenta como las horas extra;
- los días que no viene (§17): no son jornada, salen del reparto de glass, se quitan solos al registrar. Queda fuera: medios días
  y el motivo.

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos
git add docs
git commit -m "docs(rendimiento): modulo de rendimiento y carga (con Mermaid) y decision de la carga por puntos"
```

- [ ] **Step 2: E2E de preproducción (web)**

`tests/e2e/carga-puntos.spec.ts`: mismo esqueleto que `tests/e2e/estadisticas.spec.ts` de la rama de la 1.13.0, o que la E2E más reciente que escriba (`horario-tecnico.spec.ts`):
- `credenciales`, `sesion()` por API, letrero de PREPRODUCCIÓN;
- `afterAll` que lo deja todo como estaba.

Pruebas (la de los días que no viene, la primera, en `test.describe.serial`):

```ts
test('un día que no viene: sale Ausente y se quita al registrar una reparación', async () => {
  // adm: si E2E_TEC_PRUEBA ya registró algo hoy, el PUT da 422 («ese día sí vino»): test.skip con ese motivo.
  // adm: PUT /api/usuarios/{idUsu de E2E_TEC_PRUEBA}/ausencias {marcar:[hoy], quitar:[]} → 204
  // adm: GET /api/reparaciones/carga-tecnicos → su fila con ausente true y pctHecho 0
  // tec (E2E_TEC_PRUEBA): asignarle un teléfono de prueba y guardar una fila de reparación con su asignación (como la prueba
  //   de la verde) → GET ausencias del mes: hoy ya no está; GET /api/logs (o el registro de /api/rendimiento/puntos-fila)
  //   con «quitó que … no viene el dd/mm: ha registrado una reparación a las …»
  // afterAll: quitar la marca si quedó (PUT quitar:[hoy]) y borrar la reparación y la asignación de prueba
})

test('roles: el técnico no recibe la carga; logística sin puntos; el admin con puntos', async () => {
  // tec → GET /api/reparaciones/carga-tecnicos 403 y GET /api/rendimiento/tecnicos 403
  // sup (E2E_SUPER_USER, LOGISTICA) → 200 con puntosHecho null en todas las filas; /api/rendimiento/tecnicos 403
  // adm → 200 con puntosCien numérico en las filas con jornada
})

test('al guardar una fila, sube la verde del técnico', async () => {
  // con adm: asignar un teléfono de prueba (IMEI inventado con Luhn, como las otras E2E) a E2E_TEC_PRUEBA;
  // leer su puntosHecho y puntosPendiente; guardar una reparación con una batería (por la API del formulario, como
  // tests/e2e/formulario*.spec.ts) → puntosHecho sube 1 (o lo que diga la tabla vigente) y puntosPendiente nunca baja de
  // lo hecho en la asignación; cerrar la asignación → puntosPendiente vuelve a lo de antes
  // afterAll: borrar la reparación y la asignación de prueba (como hacen las E2E del formulario)
})

test('fijar a mano un valor y quitarlo', async () => {
  // adm: GET /api/rendimiento/puntos-fila, guardar el de «laser»; PUT [{clave:'pantalla',puntos:1.234}] → 204;
  // GET → pantalla aMano true, puntos 1.234; PUT [{clave:'pantalla',puntos:null}] → aMano false, puntos = puntosErp
  // afterAll: si quedó a mano, quitarlo
})

test('la vista: cuatro pestañas', async ({ page }) => {
  // login de ADMIN por la pantalla; /estadisticas → redirige a /estadisticas/rendimiento; ver la tabla «Equipo»,
  // la línea «Taller» y «Lo que genera el taller»; pulsar «Puntos por fila» (glass dice «igualado: …» o «se iguala el día 1…»),
  // «Estimación por asignación» y «Objetivos» y ver su tabla
})
```

Escribir cada prueba con lo que dicen sus comentarios, reutilizando las utilidades de las E2E que ya existen (buscar con `ls tests/e2e`). En `.env.e2e.example`:

```
# carga-puntos.spec.ts ESCRIBE: marca que E2E_TEC_PRUEBA no viene hoy (se quita al repararle), asigna y repara un teléfono
# de prueba a E2E_TEC_PRUEBA (y lo borra), y fija y quita a mano el valor de «pantalla». Solo contra preproducción.
```

Run: `npx eslint tests/e2e/carga-puntos.spec.ts && npx playwright test --list tests/e2e/carga-puntos.spec.ts`
Expected: sin errores; cinco pruebas en la lista. Se corre de verdad en preprod, en su turno.

- [ ] **Step 3: Prueba visual de escritorio (0 px) y del móvil**

Con servidor y web en local contra una base de prueba (o en preprod, en su turno), con Playwright:
- **La prueba visual de escritorio de siempre:** procedimiento de `docs/superpowers/specs/2026-12-14-movil-fase0-design.md`, a 1280, 1366 y 1920 px.
  - Tiene que dar **0 px** en todo, salvo lo que cambia a propósito:
    - el panel de carga con un usuario con RENDIMIENTO (columna de 96 px y cifra en puntos);
    - Gestión › Usuarios (tercera casilla, etiquetas de horario y de ausencia).
  - Esas referencias se renuevan y se dice en el commit.
- **Referencias nuevas** (Tareas 26-28), a 1280 y a 390 px:
  - el panel con un técnico ausente (fila «Ausente» abajo, bajo «No vienen hoy»);
  - Gestión › Usuarios como ADMIN (con las dos etiquetas) y como RENDIMIENTO (solo ⏱, sin el alta);
  - el tooltip del horario abierto;
  - la ventana del reloj en sus dos hojas, «⏱ Horario» y «📅 Días que no viene», con días pendientes y el aviso del día con
    trabajo. A 390 ocupa toda la pantalla.
  - Estadísticas › Rendimiento › Técnicos: una sola tabla «Equipo», «Lo que genera el taller» y «Apoyo».
- **Estadísticas › Rendimiento a 1280 y a 390 px**, las cuatro pestañas:
  - a 390, ninguna desplaza la página de lado y las pestañas son un desplegable;
  - las tablas se desplazan dentro de su marco con la columna del técnico fija;
  - la calculadora va debajo de las reglas.

  Comparar con el prototipo.
- **El panel a 390 px:** sin la cifra en puntos, igual que antes.

Lo que no salga igual se arregla antes de seguir.

```bash
cd /c/Users/dev/Documents/wt/web-carga-puntos
git add tests .env.e2e.example
git commit -m "test(rendimiento): E2E de preproduccion de la carga por puntos y referencias visuales renovadas"
```

- [ ] **Step 4: Suites completas**

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos && mvn -q test 2>&1 | tail -5
cd /c/Users/dev/Documents/wt/web-carga-puntos && VITEST_MAX_WORKERS=3 npm run check 2>&1 | tail -8
```

Expected: verde en los dos; comparar los números con los de la Tarea 0.

- [ ] **Step 5: Estado**

En `C:\Users\dev\Documents\Apuntes\versiones.md`, la línea de la carga por puntos: «**En rama (fecha)**: servidor `<sha>`, web `<sha>`, raíz `<sha>`, sin subir. Falta: revisión de Imad, número y turno de preprod, merge, preprod (migración + E2E + comparación con R y G) y quién es apoyo, con Imad». Sin merge, push, tags ni número: lo decide Imad.

---

## Después del plan (no son tareas de código)

- **Número y turno**, reservados en `Apuntes/versiones.md` antes de numerar `package.json` (va antes que la 1.13.0) o de desplegar.
- **Aviso a la sesión de Estadísticas base (1.13.0)**, con lo del §13 del spec:
  - sus Tareas 2-4 ya están hechas (mismo paquete `estadisticas`);
  - su migración ya no lleva `Dificultad_puntos` en v7 ni `PAPEL_ESTADISTICA`;
  - sus pestañas van dentro de Estadísticas › Rendimiento y con el rol RENDIMIENTO;
  - `Papel` es ahora `TALLER` y `APOYO` (sin `cuentaEnRitmo()` ni `grupo()`), y `Niveles.ritmo` admite los días que no viene.
- **Guion de preprod** (`Apuntes/preprod/carga-puntos-preprod.md`):
  1. la migración con su vista previa (copiar la salida al guion);
  2. servidor y web;
  3. esperar a la primera vuelta de la tarea (tres minutos) y mirar el Log: `CALIBRACION_PUNTOS`, `IGUALACION_GLASS` (R, G, el
     factor y los días de cada tipo: ¿es razonable?) y `Objetivo_mes` del mes;
  4. la E2E `carga-puntos.spec.ts`;
  5. el panel con cada rol, en el PC y en el móvil;
  6. la comparación.
- **Comparación con el programa externo**, en preprod: los pasos 1-3 de la comparación del plan de la 1.13.0 («Después del plan»), con la copia del programa en `Apuntes/calidad-taller-programa-v10`. Después:

  `python -I comparar-carga.py --kpi <salida>/tablas/kpi.csv --erp <url de preprod> --usuario <admin> --horario-propio "<quien tenga horario propio>"`

  Tiene que acabar con **0 sin explicar**. Lo que no se explique se mira uno a uno antes de producción.
- **Guion de producción** (`Apuntes/prod-<versión>.md`):
  1. copia (`backup-erp.sh`);
  2. migración (guardar la vista previa: son los valores para volver atrás);
  3. servidor y web;
  4. la base inicial la hace sola la tarea de cada hora: comprobarla en el Log;
  5. **con Imad:**
     - quién es Apoyo (todos empiezan en Taller; marcarlo rehace el mes, mejor nada más desplegar);
     - el rol Rendimiento a quien toque;
     - los días que no viene que ya se sepan (vacaciones de Navidad).
- **Lo que queda de los días que no viene** (fuera de alcance, Imad 18/12): medios días (hoy cuentan como jornada entera) y el
  motivo. Apuntarlo en `Apuntes/plan-futuro.md`.
