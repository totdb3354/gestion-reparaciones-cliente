# Progreso de los técnicos (1.21.0) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que cada técnico vea en Mis pendientes su «% hecho» del panel de carga como una barra de juego, con racha y mejor marca, y que
el responsable vea los días al 100 % de todos; con Historial e IMEIs solo para LOGISTICA.

**Architecture:** una foto por técnico y día (`Progreso_dia`), que guarda el cierre de cada hora. La carga del panel sale de un solo servicio
(`CargaPanelService`), que usan el panel, la barra del técnico y el cierre. La racha se calcula al leer, con dos piezas puras. En la web,
una franja en Mis pendientes con el fuego en SVG y CSS, y una pestaña nueva en Carga por puntos.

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
- [x] Web `dbdf88f`: `api/openapi.json`, `schema.d.ts` y los tipos `MiProgreso`, `SalidaProgreso`, `DiaProgreso`, `Dias100`, `FilaDias100`,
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
| W1 | Datos y lógica pura de la franja | `modules/taller/progreso/{api,tramos,mensajes,recuerdo}.ts` y sus pruebas |
| W2 | El fuego | `modules/taller/progreso/fuego/*` (`BarraFuego`, `Llama`, `MiniLlama`, `fuego.css`) y sus pruebas |
| W3 | Franja, detalle e integración | `modules/taller/progreso/{FranjaProgreso,DetalleProgreso}.tsx`, el sitio en Mis pendientes y sus pruebas |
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
export type Mensaje = { texto: string; fino?: string; tipo: 'normal' | 'salida' | 'terminado' | 'record' | 'rota' }
export function mensajeDe(p: MiProgreso, opciones: { vuelta: number; salidaEntendida: boolean }): Mensaje
// progreso/recuerdo.ts — localStorage, por usuario y día
export function leerRecuerdo(idUsu: number, fecha: string): { celebrado: Nivel; salida: string | null }
export function apuntarCelebrado(idUsu: number, fecha: string, nivel: Nivel): void
export function apuntarSalida(idUsu: number, fecha: string, hora: string): void
// progreso/api.ts
export const CLAVE_MI_PROGRESO = ['carga-tecnicos', 'mia'] as const
export function useMiProgreso(): { progreso: MiProgreso | null }        // null: sin datos, 404, oculto o quien no es técnico
// progreso/fuego/BarraFuego.tsx
export function BarraFuego(p: { pct: number; terminado: boolean; conLlama: boolean; pctAntes?: number | null; celebrar?: boolean; etiqueta: string; className?: string }): JSX.Element
// progreso/fuego/Llama.tsx y MiniLlama.tsx
export function Llama(p: { escalon: number; className?: string }): JSX.Element | null
export function MiniLlama(p: { nivel?: Nivel; apagada?: boolean; viva?: boolean; className?: string }): JSX.Element
// estadisticas/rendimiento/dias100/Calendario.tsx
export function Calendario(p: { datos: Dias100; onMes: (mes: string) => void; cargando: boolean }): JSX.Element
```

---

