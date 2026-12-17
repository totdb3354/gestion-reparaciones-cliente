# Aviso «Sin actualizar» en la etiqueta del pie (sin número) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que la etiqueta «Actualizado HH:mm» del pie de las 8 listas pase a ámbar («⚠ Sin actualizar desde 10:42 · pulsa para reintentar») cuando el último refresco de SU lista haya fallado, y que las consultas reintenten una vez ante un corte antes de darlo por fallido.

**Architecture:** solo web. `crearQueryClient` gana un `retry` de consultas por función (`reintentarConsulta`: una vez, solo `ConexionError`); las mutaciones siguen sin reintento y `crearQueryClient({ retry: false })` lo apaga todo en los tests. `EtiquetaActualizado` gana la prop `sinActualizar?: boolean` (estado normal idéntico) y una región viva hermana. Cada pantalla pasa `isRefetchError` de su consulta; Pedidos lo saca de `useLineasPedido` (`ConsultaLineas.isRefetchError`, OR de las dos).

**Tech Stack:** React 19 + TypeScript + TanStack Query 5.102.8 + Tailwind 4; Vitest + Testing Library + msw; Playwright (pruebas locales con API falsa).

**Spec:** `docs/superpowers/specs/2026-12-17-aviso-sin-actualizar-design.md` (prototipo en `specs/assets/2026-12-17-aviso-sin-actualizar-prototipo.html`).

## Global Constraints

- **Sin número** hasta salir (versión menor). No se toca `version` de `package.json`; el CHANGELOG va en una sección sin número.
- El estado normal de la etiqueta no cambia **ni un píxel** (mismas clases, mismo texto): prueba visual de escritorio a 0 píxeles contra la 1.11.1.
- Reintento: **solo consultas**, **una vez**, **solo `ConexionError`**. Mutaciones sin reintento. `TIMEOUT_MS` (15 s) no se sube ni tiene excepciones.
- Colores: solo `banner-bg` / `banner-text` (ya en `tokens.css`). Ningún ancho fijo nuevo sin `max-md:`.
- Textos en castellano, exactos: «Actualizado 10:42», «⚠ Sin actualizar desde 10:42 · pulsa para reintentar», «Lista sin actualizar desde las 10:42.», tooltip «El último refresco de esta lista ha fallado: lo que ves puede estar atrasado.»
- TDD: primero el test que falla, luego el código. Suite con `VITEST_MAX_WORKERS=3`.
- Commits pequeños, en español, sin `Co-Authored-By`. Nada de push, merge ni tags sin que Imad lo diga. Ni preprod ni producción.
- Repos públicos: nada de nombres reales del taller, clientes ni IMEIs reales.

## Ficheros

**Web** (`gestion-reparaciones-web`, worktree `C:\Users\dev\Documents\wt\web-aviso-sin-actualizar`, rama `dev_aviso_sin_actualizar` desde `origin/main` = `v1.11.1`):

| Fichero | Qué |
|---|---|
| `src/shared/api/queryClient.ts` (+ `.test.tsx`) | `reintentarConsulta` y `retry` de consultas por defecto; mutaciones `false` |
| `src/shared/api/refresco.ts` | Comentario del contrato de errores: reintento y etiqueta ámbar |
| `src/modules/taller/asignaciones/CeldaTecnicoConectada.tsx` | Solo el comentario de `filaParaDeshacer` (ya no hay `retry: false`) |
| `src/shared/ui/EtiquetaActualizado.tsx` (+ `.test.tsx`) | Prop `sinActualizar`, aspecto ámbar, fecha de otro día, región viva |
| `src/modules/almacen/pedidos/api.ts` (+ `api.test.tsx`) | `ConsultaLineas.isRefetchError` |
| 8 pantallas (+ sus `.test.tsx`) | Pasan `sinActualizar` |
| `tests/local/movil-pendientes.spec.ts` | Caso: refresco fallido, el aviso no desborda a 390 px |
| `CHANGELOG.md` | Sección sin número |

**Raíz** (`docs_aviso_sin_actualizar`, worktree `C:\Users\dev\Documents\wt\docs-aviso-sin-actualizar`): `docs/modulos/web-listas-y-refresco.md` (nuevo, con Mermaid), `docs/decisiones/2026-12-17-reintento-consultas.md` (nuevo), spec y este plan.

---

### Task 0: Rama, worktree y referencia de la prueba visual

**Files:** ninguno (git y capturas fuera del repo).

- [ ] **Step 1:** `git -C gestion-reparaciones-web fetch` y comprobar que `origin/main` es `v1.11.1` (`git tag --points-at origin/main`).
- [ ] **Step 2:** `git -C gestion-reparaciones-web worktree add -b dev_aviso_sin_actualizar C:/Users/dev/Documents/wt/web-aviso-sin-actualizar origin/main` y `npm ci` dentro (los otros worktrees tienen su `node_modules` propio).
- [ ] **Step 3: Referencia de escritorio.** No hay capturas de la 1.11.x. Como la rama aún es idéntica a `v1.11.1`, se sacan desde el worktree antes de tocar nada (con el puerto 5199 libre):

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.11.1 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
```
Expected: 60 capturas en `capturas-escritorio/v1.11.1`.

### Task 1: Un reintento de las consultas, solo ante un corte

**Files:** `src/shared/api/queryClient.ts`, `src/shared/api/queryClient.test.tsx`, `src/shared/api/refresco.ts`, `src/modules/taller/asignaciones/CeldaTecnicoConectada.tsx`.

- [ ] **Step 1: Tests que fallan** (`describe('crearQueryClient: un reintento de las consultas')`, con `renderConProviders(…, { queryClient: crearQueryClient() })`, el cliente de producción). Contar peticiones en el handler de msw:
  - 503 y luego 200 → 2 peticiones, «DATOS», sin diálogo;
  - siempre 503 en la carga inicial → 2 peticiones, **un** diálogo «Sin conexión con el servidor: HTTP 503», `INTENTOS 1`;
  - con datos, refresco que falla dos veces → `isRefetchError`; que falla una y acierta → no;
  - 422 y 403 → 1 petición;
  - mutación con 503 → 1 petición;
  - `crearQueryClient({ retry: false })` con 503 → 1 petición.
  Espera de TanStack entre intentos: 1 s → `findBy…(…, { timeout: 3000 })`.
- [ ] **Step 2:** `npx vitest run src/shared/api/queryClient.test.tsx` → fallan los de 2 peticiones.
- [ ] **Step 3: Código.**

```ts
/** Reintentos de una consulta antes de darla por fallida (decisión 17/12): uno. */
export const REINTENTOS_CONSULTA = 1
/** Solo un corte (red, timeout de 15 s, 5xx) merece otro intento; un 4xx daría lo mismo. TanStack pasa los fallos previos (0 en el primero). */
export function reintentarConsulta(fallos: number, error: unknown): boolean {
  return error instanceof ConexionError && fallos < REINTENTOS_CONSULTA
}
// en crearQueryClient:
queries: { retry: opciones.retry ?? reintentarConsulta, … },
mutations: { retry: opciones.retry ?? false },
```
- [ ] **Step 4:** el test pasa; comentarios: contrato de `refresco.ts` (el fallo cuenta tras el reintento; diálogo y ámbar una vez, al agotarlo; un timeout puede tardar ≈31 s) y `filaParaDeshacer` en `CeldaTecnicoConectada.tsx`.
- [ ] **Step 5:** `git commit -m "feat(consultas): un reintento ante un corte antes de dar la consulta por fallida; mutaciones sin cambios"`

### Task 2: `EtiquetaActualizado` con `sinActualizar`

**Files:** `src/shared/ui/EtiquetaActualizado.tsx`, `src/shared/ui/EtiquetaActualizado.test.tsx`.

- [ ] **Step 1: Tests que fallan:**
  - sin prop o `false`: `className` del botón **exactamente** `mt-1 block w-full cursor-pointer text-right text-[10px] text-texto-vacio hover:underline`, texto «Actualizado 09:21», sin `title`;
  - con `sinActualizar`: nombre «Sin actualizar desde 09:21 · pulsa para reintentar», un `span` con `bg-banner-bg text-banner-text`, «⚠» en `aria-hidden`, `title` del spec;
  - otro día: «desde 16/12 18:05»;
  - región `role="status"` siempre montada: vacía sin aviso, «Lista sin actualizar desde las 09:21.» con aviso;
  - consulta real de TanStack (`renderConProviders`, `retry: false`): carga buena → refetch con `ConexionError` → ámbar con la hora de la carga buena → refetch bueno → «Actualizado» y región vacía; otro con un 422 (cierra el diálogo genérico y sigue en ámbar).
- [ ] **Step 2:** fallan. **Step 3: Código** (fragmento con botón + `<span role="status" aria-live="polite" className="sr-only">`; el ámbar es un `<span>` dentro: `rounded-xs bg-banner-bg px-1.5 text-[12px] font-bold text-banner-text box-decoration-clone`).
- [ ] **Step 4:** pasan, también los 4 de antes. **Step 5:** `git commit -m "feat(etiqueta): aviso ámbar «Sin actualizar desde HH:mm» con región viva"`

### Task 3: Pedidos, `isRefetchError` de las dos consultas

**Files:** `src/modules/almacen/pedidos/api.ts`, `src/modules/almacen/pedidos/api.test.tsx`.

- [ ] **Step 1:** test: con las dos cargadas, falla solo `compras-otros` → `isRefetchError` true; vuelve a ir bien → false. Igual con `compras`.
- [ ] **Step 2–4:** `ConsultaLineas` + `isRefetchError: compras.isRefetchError || otros.isRefetchError`.
- [ ] **Step 5:** `git commit -m "feat(pedidos): useLineasPedido avisa si falla el refresco de cualquiera de las dos listas"`

### Task 4: Las 8 pantallas pasan `sinActualizar`

**Files:** `PendientesPage`, `PulidosPendientesPage`, `AsignacionesPage`, `HistorialPage`, `HistorialPulidosPage`, `StockPage`, `ProveedoresPage`, `PedidosPage` (y su `.test.tsx`).

- [ ] **Step 1:** en el test de cada pantalla, el mismo caso: carga buena, el endpoint de su lista pasa a 503, `queryClient.refetchQueries()` (lo que haría el sondeo) → botón «Sin actualizar desde HH:mm · pulsa para reintentar». En Pedidos, solo `compras-otros` falla.
- [ ] **Step 2:** fallan los 8. **Step 3:** cada pantalla añade `isRefetchError` a su desestructuración y `sinActualizar={isRefetchError}` (Pedidos: `lineas.isRefetchError`).
- [ ] **Step 4:** pasan. **Step 5:** `git commit -m "feat(listas): las 8 pantallas con etiqueta pasan sinActualizar"`

### Task 5: Móvil

**Files:** `tests/local/movil-pendientes.spec.ts`.

- [ ] Caso nuevo: Pendientes a 390 px, la lista responde 503 después de cargar, se fuerza el refresco por foco (`visibilitychange`), y tras el reintento: aviso visible, `main` sin desborde y el botón dentro de los 390 px.
- [ ] `npx playwright test -c playwright.local.config.ts movil-pendientes` → pasan todos. Commit.

### Task 6: Comprobaciones

- [ ] `npx tsc -b` (o `--noEmit`) y `npm run lint`: 0 errores.
- [ ] `VITEST_MAX_WORKERS=3 npx vitest run`: solo el fallo conocido de `PedidosFiltros` («<2 caracteres»).
- [ ] `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.11.1 npx playwright test -c playwright.local.config.ts escritorio-intacto` → 0 píxeles.
- [ ] `git diff origin/main -- src | grep -E "^\+.*(w|min-w|max-w)-\[[0-9]+px\]"` sin `max-md:` → nada.

### Task 7: Documentación

- [ ] `docs/modulos/web-listas-y-refresco.md` (nuevo): cómo se refrescan las listas, el contrato de errores, la etiqueta (Mermaid de estados normal → reintentando → sin actualizar → normal) y el reintento.
- [ ] `docs/decisiones/2026-12-17-reintento-consultas.md`: contexto (15 % de pérdida), opciones (sin reintento / 1 solo ante corte / 3 por defecto de TanStack / reintentar también mutaciones), decisión y consecuencias (≈31 s con timeouts).
- [ ] `CHANGELOG.md` de la web: sección «Sin número (aviso «Sin actualizar»)».
- [ ] `Apuntes/versiones.md`: estado de la línea «*(sin número)*» del aviso.
- [ ] Commits en las dos ramas.

### Task 8: Ronda de arreglos tras la revisión independiente (17/12, aprobada por Imad)

- [ ] **Sin red (evento `offline`)**: no se cambia código (ni `networkMode`). Documentar en la spec §4, en el contrato de `refresco.ts` y en el módulo: «sin red en el PC no hay ámbar; lo avisa el banner». La prueba de preprod pasa a bloquear la URL de la lista (DevTools) o parar el backend, nunca el modo Offline. Anotar el efecto de la pestaña oculta en una carga inicial.
- [ ] **Pintado optimista** (`stock/api.ts` `useMarcarAutoPedido`, `asignaciones/api.ts` `useReasignar`): `setQueryData(…, { updatedAt: qc.getQueryState(CLAVE)?.dataUpdatedAt })` en el pintado y en la vuelta atrás. TDD: con la lista en ámbar a la hora X, los dos conservan X.
- [ ] **Fecha al cruzar la medianoche**: `EtiquetaActualizado` se repinta cada 60 s mientras hay aviso (`setInterval` que se limpia al apagarse o desmontar). TDD con relojes falsos; la región viva no se toca mientras su texto no cambia.
- [ ] **Tooltip** sin «automático»: «El último refresco de esta lista ha fallado: lo que ves puede estar atrasado.»
- [ ] **Tests que faltaban** en `queryClient.test.tsx` (cliente de producción): corte de red (`TypeError`) y timeout, los dos con un reintento; y la mutación sin reintento enseña el diálogo «Sin conexión con el servidor».
- [ ] Comprobaciones de la Task 6 otra vez.
