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

## Global Constraints

- **Versión:** número al salir. Se reserva en `C:\Users\dev\Documents\Apuntes\versiones.md` justo antes de preprod (Tarea 21). Hasta entonces, ni `package.json` ni tags.
- **Va antes que Estadísticas base (1.13.0)** y le adelanta el motor v7, `Dificultad_puntos` en v7 con tres decimales y `Tecnico.PAPEL_ESTADISTICA`.
  - Mismos nombres de paquete, clases, claves y columnas que el plan de aquella: `C:\Users\dev\Documents\wt\docs-estadisticas-base\docs\superpowers\plans\2026-12-15-estadisticas-base.md`.
  - **No se toca ese worktree.** Solo se lee.
- **Valores v7 de partida** (`Dificultad_puntos`, `DECIMAL(5,3)`): bateria 1 · chasis 3 · pantalla 1,5 · glass 0,625 · marco 0,625 · puerto_carga 1,5 · camara 0,7 · face_id 1 · digitalizador 1 · tapa 1 · otro 0,75 · pulido 0,75 · laser 0,25 · abrir 0,375 · cerrar 0,375 · revision 0,2 · comb_segunda 0,5 · comb_bateria_chasis 0,25 · comb_tope_otro 1,5 · comb_tope_telefono 4 · union_dias 3.
- **Estimación de partida** (`Carga_estimacion`): NORMAL 1,14 · CHASIS 3,38 · GLASS 1,43 · PULIDO 0,75.
- **Objetivo:** `nivel + pesoMedia % × (media del resto del grupo − nivel, si es mayor) + pesoMejor % × (mejor del grupo − nivel, si es mayor)`.
  - Valores por defecto: pesoMedia 10, pesoMejor 20, minEquipo 60 jornadas, minObjetivo 20 jornadas.
  - Cambio del 17/12, después de escribir las Tareas 7-13 (spec 6233f0d): el nivel es lo suyo desde la primera jornada (mediana solo sin
    jornadas o «no cuenta»); `minMejor` (40) pasa a `minEquipo` (60, `OBJ_MIN_EQUIPO`): con menos no entra en la media del resto, el
    mejor, la mediana (Reparación y Cristal) ni la fila «Media del grupo». El código de esas tareas aquí es el de antes del cambio.
  - Sin tope.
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
| `tests/e2e/carga-puntos.spec.ts` | E2E | 21 |

**Documentación** (repo raíz, worktree `C:\Users\dev\Documents\wt\docs-carga-puntos`): doc de módulo `docs/modulos/rendimiento-y-carga.md` (con Mermaid), decisión `docs/decisiones/2026-12-17-carga-por-puntos.md`, plan (este fichero). Tarea 21.

**Fuera de los repos:** `C:\Users\dev\Documents\Apuntes\calidad-taller-comparar\comparar-carga.py` (Tarea 20), que lleva nombres.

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

### Task 21: Documentación, E2E, prueba visual y estado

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
- **Quién ve qué:** la tabla del §9.2.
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
    S->>D: ¿niveles del mes en curso?
    alt no hay (despliegue o día 1)
        S->>D: calibración (13 semanas) → Dificultad_puntos (sin tocar lo puesto a mano)
        S->>D: nivel y objetivo de cada técnico → Objetivo_mes
    end
    S->>D: ¿estimación calculada hoy?
    alt no
        S->>D: media de 6 meses por tipo → Carga_estimacion (sin tocar lo puesto a mano)
    end
```

`docs/decisiones/2026-12-17-carga-por-puntos.md`: contexto, decisión y consecuencias, con D1-D11 del spec en una línea cada una, y:
- por qué los porcentajes de la carga no se calculan si falla el cálculo en puntos (se usan los de antes);
- por qué una tarea cada hora en vez de horas fijas;
- por qué grupos separados (el cristal no se mide por tiempo, así que su escala no es la de reparación);
- que las ausencias de días enteros no cuentan como jornada, y lo que queda para el calendario de ausencias (medios días y el panel de hoy).

```bash
cd /c/Users/dev/Documents/wt/servidor-carga-puntos
git add docs
git commit -m "docs(rendimiento): modulo de rendimiento y carga (con Mermaid) y decision de la carga por puntos"
```

- [ ] **Step 2: E2E de preproducción (web)**

`tests/e2e/carga-puntos.spec.ts`: mismo esqueleto que `tests/e2e/estadisticas.spec.ts` de la rama de la 1.13.0, o que la E2E más reciente que escriba (`horario-tecnico.spec.ts`):
- `credenciales`, `sesion()` por API, letrero de PREPRODUCCIÓN;
- `afterAll` que lo deja todo como estaba.

Pruebas:

```ts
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
  // login de ADMIN por la pantalla; /estadisticas → redirige a /estadisticas/rendimiento; ver la tabla «Reparación»,
  // la línea «Taller»; pulsar «Puntos por fila», «Estimación por asignación» y «Objetivos» y ver su tabla
})
```

Escribir cada prueba con lo que dicen sus comentarios, reutilizando las utilidades de las E2E que ya existen (buscar con `ls tests/e2e`). En `.env.e2e.example`:

```
# carga-puntos.spec.ts ESCRIBE: asigna y repara un teléfono de prueba a E2E_TEC_PRUEBA (y lo borra), y fija y quita a
# mano el valor de «pantalla». Solo contra preproducción.
```

Run: `npx eslint tests/e2e/carga-puntos.spec.ts && npx playwright test --list tests/e2e/carga-puntos.spec.ts`
Expected: sin errores; cuatro pruebas en la lista. Se corre de verdad en preprod, en su turno.

- [ ] **Step 3: Prueba visual de escritorio (0 px) y del móvil**

Con servidor y web en local contra una base de prueba (o en preprod, en su turno), con Playwright:
- **La prueba visual de escritorio de siempre:** procedimiento de `docs/superpowers/specs/2026-12-14-movil-fase0-design.md`, a 1280, 1366 y 1920 px.
  - Tiene que dar **0 px** en todo, salvo lo que cambia a propósito:
    - el panel de carga con un usuario con RENDIMIENTO (columna de 96 px y cifra en puntos);
    - Gestión › Usuarios (tercera casilla).
  - Esas referencias se renuevan y se dice en el commit.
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

En `C:\Users\dev\Documents\Apuntes\versiones.md`, la línea de la carga por puntos: «**En rama (fecha)**: servidor `<sha>`, web `<sha>`, raíz `<sha>`, sin subir. Falta: revisión de Imad, número y turno de preprod, merge, preprod (migración + E2E + comparación) y grupos iniciales con Imad». Sin merge, push, tags ni número: lo decide Imad.

---

## Después del plan (no son tareas de código)

- **Número y turno**, reservados en `Apuntes/versiones.md` antes de numerar `package.json` (va antes que la 1.13.0) o de desplegar.
- **Aviso a la sesión de Estadísticas base (1.13.0)**, con lo del §13 del spec:
  - sus Tareas 2-4 ya están hechas (mismo paquete `estadisticas`);
  - su migración ya no lleva `Dificultad_puntos` en v7 ni `PAPEL_ESTADISTICA`;
  - sus pestañas van dentro de Estadísticas › Rendimiento y con el rol RENDIMIENTO.
- **Guion de preprod** (`Apuntes/preprod/carga-puntos-preprod.md`):
  1. la migración con su vista previa (copiar la salida al guion);
  2. servidor y web;
  3. esperar a la primera vuelta de la tarea (tres minutos) y mirar el Log: `CALIBRACION_PUNTOS` y `Objetivo_mes` del mes;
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
     - el grupo de cada técnico (Cristal, Posventa, Apoyo, No cuenta);
     - el rol Rendimiento a quien toque;
     - decidir si «otro» se fija a mano en 0,75.
- **Calendario de ausencias** (vacaciones, bajas, avisos el mismo día): otra sesión y otra versión. Toca los horarios, el panel de hoy y la glass automática.
  - Los días enteros sin trabajo ya no cuentan como jornada.
  - El calendario arreglaría dos cosas: los medios días (hoy cuentan como jornada entera) y que quien no viene salga del panel y del reparto de glass.
  - Apuntarlo en `Apuntes/plan-futuro.md`.
