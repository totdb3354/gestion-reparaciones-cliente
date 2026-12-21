# Asignaciones en el móvil — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que Asignaciones (`/reparaciones/asignaciones`) se use entera desde el móvil (< 768 px) —lista en tarjetas, reasignar,
acciones del «⋯», filtros, «Asignar trabajos» por pasos y Técnicos de glass— sin cambiar ni un píxel del escritorio.

**Architecture:** Como Pendientes (1.9.0), Stock (1.16.0) y Pedidos (1.17.0): `useEsMovil()` decide y la página pinta la tabla
**o** las tarjetas, nunca las dos. Lo del móvil son componentes nuevos en `asignaciones/movil/` y `asignaciones/modal/movil/`,
más clases `max-md:` en piezas compartidas. Las escrituras con «Deshacer» de la celda Técnico, la celda Tipo y el menú se
sacan a hooks comunes para que el móvil use **la misma** lógica. La ventana «Asignar trabajos» usa el mismo reductor; en el
móvil solo cambia el pintado (lista ↔ detalle).

**Tech Stack:** React 19, TypeScript, Tailwind 4 (`max-md:`), Radix (`radix-ui`), TanStack Query, Vitest + Testing Library +
msw, Playwright (local, API falsa).

**Spec:** `docs/superpowers/specs/2026-12-21-movil-asignaciones-design.md` (raíz, rama `docs_movil_asignaciones`).

## Global Constraints

- Worktree de la web: `C:/Users/dev/Documents/wt/web-movil-asignaciones`, rama `dev_movil_asignaciones` (desde `main` 1.17.1
  `da6a1b9`). Rutas de este plan relativas a ese worktree. **No** tocar `C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web`
  (otra sesión tiene cambios ahí).
- **El escritorio no cambia.** Solo clases `max-md:`, elementos que solo se montan en el móvil, o refactors que dejan el DOM
  del escritorio idéntico. Nada de anchos fijos nuevos sin su `max-md:`. La prueba visual de escritorio debe dar **0 píxeles**.
- Móvil = `useEsMovil()` (`src/shared/lib/movil.ts`, `(width < 48rem)`). En pruebas: `simularMovil()` de `src/test/movil.ts`
  con `vi.unstubAllGlobals()` en `afterEach`.
- Todo lo que se toca en el móvil: **≥ 44 px** de alto (`h-11`/`min-h-11`). Campos de texto en el móvil: **16 px**
  (`max-md:text-base`), si no el iPhone amplía la página.
- Textos de la interfaz en español de España, como el resto de la web. Repo público: nombres de técnicos genéricos
  («Técnico A»…), IMEIs sintéticos `3500…`.
- Vitest: `npx vitest run <ficheros> --testTimeout=60000 --maxWorkers=3` (Windows: nunca más de 3 workers).
- `npx tsc -b` y `npx eslint <ficheros>` limpios en lo que se toca.
- Playwright local: usar `playwright.p5699.config.ts` (copia de `playwright.local.config.ts` con el puerto **5699** en
  `baseURL` y en el `vite preview`; fuera de git: está o se añade en `.git/info/exclude` del repo común
  `C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web/.git/info/exclude`). Otras sesiones usan el 5199.
- Commits en español, estilo `feat(movil): …` / `test(movil): …` / `refactor(asignaciones): …`, **sin** línea
  `Co-Authored-By`. Sin push, sin merge, sin tags (lo hace el controlador con el OK de Imad).
- Número de versión: **no** se toca `package.json` ni `CHANGELOG.md` en estas tareas (se decide al final).

---

### Task 0: API falsa de Asignaciones y referencias de escritorio

Antes de tocar `src/`, la prueba visual de escritorio gana capturas de Asignaciones con filas y de las ventanas. Las
referencias se sacan **de este commit** (la interfaz aún es la de `main` 1.17.1).

**Files:**
- Create: `tests/local/asignacionesFalsas.ts`
- Modify: `tests/local/apiFalsa.ts`
- Modify: `tests/local/escritorio-intacto.spec.ts`
- Create (fuera de git): `playwright.p5699.config.ts`

**Interfaces:**
- Produces: `ASIGNACIONES_FALSAS: AsignacionesFalsas`, `IMEIS_NUEVOS: string[]` en `tests/local/asignacionesFalsas.ts`;
  opción `asignaciones?: AsignacionesFalsas` de `prepararApiFalsa`. Las pruebas que necesitan el lote enviado lo capturan con
  `page.waitForRequest('**/api/asignaciones/lote')`.

- [ ] **Step 1: Datos falsos**

`tests/local/asignacionesFalsas.ts`:

```ts
import { resumen, tecnico } from '../../src/modules/taller/test/fabrica'

// Asignaciones inventadas para las pruebas locales de Asignaciones (escritorio y móvil). IMEIs sintéticos «3500…», nombres genéricos.
export type AsignacionesFalsas = { reparaciones: unknown[]; glass: unknown[]; pulidos: unknown[]; tecnicos: unknown[]; clientes: unknown[] }

export const ASIGNACIONES_FALSAS: AsignacionesFalsas = {
  reparaciones: [
    resumen({ idRep: 'A20261214_31', imei: '350000000000017', modelo: '13', idTec: 1, nombreTecnico: 'Técnico A', cliente: 'CLIENTE DEMO', nombreTecnicoAsigna: 'Logística 1', urgente: true, esSolicitud: 1, tiposSolicitud: 'Pantalla', comentarioAsignacion: 'No enciende tras caída', fechaAsig: '2026-12-14T09:42:00' }),
    resumen({ idRep: 'A20261214_27', imei: '350000000000025', modelo: '14', idTec: 2, nombreTecnico: 'Técnico B', cliente: null, nombreTecnicoAsigna: 'Logística 2', fechaAsig: '2026-12-14T08:15:00' }),
    resumen({ idRep: 'A20261213_112', imei: '350000000000033', modelo: '12', idTec: 3, nombreTecnico: 'Técnico C', cliente: 'OTRO CLIENTE', esIncidencia: true, comentarioAsignacion: 'Revisar también el altavoz', nombreTecnicoAsigna: 'Logística 1', fechaAsig: '2026-12-13T17:20:00' }),
  ],
  glass: [
    resumen({ idRep: 'AG20261214_8', imei: '350000000000058', modelo: '13mini', idTec: 2, nombreTecnico: 'Técnico B', cliente: null, nombreTecnicoAsigna: 'Logística 1', fechaAsig: '2026-12-14T10:02:00' }),
  ],
  pulidos: [
    resumen({ idRep: 'AP20261214_3', imei: '350000000000074', modelo: '12pro', idTec: 4, nombreTecnico: 'Técnico D', cliente: null, nombreTecnicoAsigna: 'Logística 1', fechaAsig: '2026-12-14T07:30:00' }),
  ],
  tecnicos: [
    tecnico({ idTec: 1, nombre: 'Técnico A' }), tecnico({ idTec: 2, nombre: 'Técnico B', esGlass: true }),
    tecnico({ idTec: 3, nombre: 'Técnico C' }), tecnico({ idTec: 4, nombre: 'Técnico D' }),
  ],
  clientes: [
    { idCli: 1, nombre: 'CLIENTE DEMO', activo: true, updatedAt: '2026-09-01T00:00:00' },
    { idCli: 2, nombre: 'OTRO CLIENTE', activo: true, updatedAt: '2026-09-01T00:00:00' },
  ],
}

/** IMEIs nuevos para «Asignar trabajos»: el falso responde modelo «13», ningún cliente y «está en NSYS». */
export const IMEIS_NUEVOS = ['350000000000108', '350000000000116', '350000000000124'] as const
```

- [ ] **Step 2: Respuestas en la API falsa**

En `tests/local/apiFalsa.ts`:
1. `import type { AsignacionesFalsas } from './asignacionesFalsas'`.
2. Añadir la función (junto a `respuestaPedidos`):

```ts
/** Asignaciones (supertécnico): las tres listas SIN `?tecnico=` (las de la vista; el armazón las pide igual), técnicos, clientes y
 *  lo que pide «Asignar trabajos». Las escrituras cambian la copia de la página (se ve al recargar la lista). `null` = no es suyo. */
function respuestaAsignaciones(metodo: string, url: URL, a: AsignacionesFalsas, cuerpo: () => Record<string, unknown> | null): { status?: number; json: unknown } | null {
  const ruta = url.pathname
  const listas: Record<string, unknown[]> = { '/api/reparaciones/asignaciones': a.reparaciones, '/api/glass/asignaciones': a.glass, '/api/pulidos/asignaciones': a.pulidos }
  if (metodo === 'GET') {
    if (ruta in listas && !url.searchParams.has('tecnico')) return { json: listas[ruta] }
    if (ruta === '/api/tecnicos/activos' || ruta === '/api/tecnicos') return { json: a.tecnicos }
    if (ruta === '/api/clientes' || ruta === '/api/clientes/activos') return { json: a.clientes }
    if (/^\/api\/telefonos\/\d+\/modelo$/.test(ruta)) return { json: { value: '13' } }
    if (/^\/api\/telefonos\/\d+\/cliente$/.test(ruta)) return { json: { value: '' } }
    return null
  }
  if (metodo === 'POST') {
    if (ruta === '/api/stock-telefonos/comprobar') return { json: ((cuerpo()?.imeis as string[]) ?? []).map((imei) => ({ imei, encontrado: true })) }
    if (ruta === '/api/glass/prediccion') return { json: { idTec: 2, nombre: 'Técnico B' } }
    if (ruta === '/api/asignaciones/lote') return { json: { creadas: [], conflictos: [] } }
    if (ruta === '/api/telefonos') return { json: {} }
    return null
  }
  const m = /^\/api\/(reparaciones|pulidos)\/asignaciones\/([^/]+)(\/urgente|\/chasis)?$/.exec(ruta)
  if (metodo === 'PATCH' && m) {
    const todas = [...a.reparaciones, ...a.glass, ...a.pulidos] as Record<string, unknown>[]
    const f = todas.find((x) => x.idRep === m[2])
    if (!f) return { status: 404, json: {} }
    const c = cuerpo() ?? {}
    if (m[3] === '/urgente') f.urgente = c.urgente
    else if (m[3] === '/chasis') f.esChasis = c.esChasis
    else {
      const t = (a.tecnicos as { idTec: number; nombre: string }[]).find((x) => x.idTec === c.idTec)
      Object.assign(f, { idTec: c.idTec, nombreTecnico: t?.nombre ?? '', updatedAt: '2026-12-14T10:00:01' })
    }
    return { json: f }
  }
  return null
}
```

3. En la firma de `prepararApiFalsa`, añadir `asignaciones?: AsignacionesFalsas` a `opciones` y al destructurado.
   Copia por página, junto a `filasPedidos`:
   `const asig = asignaciones ? structuredClone(asignaciones) : null`
4. Dentro del `page.route`, **antes** de las listas de Pendientes (`const lista = LISTA_PENDIENTES[ruta]`):

```ts
    if (asig) {
      const r = respuestaAsignaciones(route.request().method(), url, asig, () => route.request().postDataJSON() as Record<string, unknown> | null)
      if (r) return route.fulfill({ status: r.status ?? 200, json: r.json })
    }
```

- [ ] **Step 3: Capturas nuevas en la prueba visual**

En `tests/local/escritorio-intacto.spec.ts`, importar `import { ASIGNACIONES_FALSAS, IMEIS_NUEVOS } from './asignacionesFalsas'`
y añadir dentro del `test.describe` de cada ancho, al final:

```ts
    test('asignaciones con filas', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'super', asignaciones: ASIGNACIONES_FALSAS })
      await page.goto('/reparaciones/asignaciones')
      await esperarCarga(page)
      await expect(page.getByRole('row').nth(5)).toBeVisible()
      await comparar(page, `asignaciones-filas-${ancho}.png`)
    })

    test('asignar trabajos con una verde y una roja', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'super', asignaciones: ASIGNACIONES_FALSAS })
      await page.goto('/reparaciones/asignaciones')
      await esperarCarga(page)
      await page.getByRole('button', { name: 'Asignar', exact: true }).click()
      const campo = page.getByPlaceholder('Escanea o escribe el IMEI (15 dígitos)...')
      await campo.fill(IMEIS_NUEVOS[0])
      await expect(page.getByTestId('imei-en-curso')).toHaveText(IMEIS_NUEVOS[0])
      await expect(page.getByText('Buscando…')).toHaveCount(0)
      await page.getByLabel('Técnico A').check()
      await page.getByRole('button', { name: 'Asignar →' }).click()
      await campo.fill(IMEIS_NUEVOS[1])
      await expect(page.getByTestId('imei-en-curso')).toHaveText(IMEIS_NUEVOS[1])
      await expect(page.getByText('Buscando…')).toHaveCount(0)
      await comparar(page, `asignar-trabajos-${ancho}.png`)
    })

    test('asignar trabajos: pulido con un IMEI', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'super', asignaciones: ASIGNACIONES_FALSAS })
      await page.goto('/reparaciones/asignaciones')
      await esperarCarga(page)
      await page.getByRole('button', { name: 'Asignar', exact: true }).click()
      await page.getByRole('button', { name: /^Pulido/ }).click()
      await page.getByPlaceholder('Escanea o escribe el IMEI (15 dígitos)...').fill(IMEIS_NUEVOS[2])
      await expect(page.getByTestId('imei-pulido')).toHaveText(IMEIS_NUEVOS[2])
      await comparar(page, `asignar-pulido-${ancho}.png`)
    })

    test('técnicos de glass abierto', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'super', asignaciones: ASIGNACIONES_FALSAS })
      await page.goto('/reparaciones/asignaciones')
      await esperarCarga(page)
      await page.getByRole('button', { name: 'Técnicos de glass' }).click()
      await expect(page.getByRole('dialog', { name: 'Técnicos de glass' }).getByLabel('Técnico D')).toBeVisible()
      await comparar(page, `tecnicos-glass-${ancho}.png`)
    })
```

Si un selector no encaja con el DOM real (p. ej. la etiqueta de la casilla del técnico lleva también el %, y `getByLabel('Técnico A')`
no la encuentra), ajustarlo mirando el componente (`modal/ListaTecnicos.tsx`, `TecnicosGlassDialog.tsx`) y usar
`getByLabel(/^Técnico A/)`; **no** cambiar `src/`.

- [ ] **Step 4: Config del puerto 5699**

```bash
cd C:/Users/dev/Documents/wt/web-movil-asignaciones
sed -e 's/5199/5699/g' playwright.local.config.ts > playwright.p5699.config.ts
grep -q 'playwright.p5699.config.ts' C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web/.git/info/exclude || echo 'playwright.p5699.config.ts' >> C:/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web/.git/info/exclude
git status --short   # playwright.p5699.config.ts NO debe salir
```

- [ ] **Step 5: Sacar las referencias (de este código, que aún es el de main)**

```bash
cd C:/Users/dev/Documents/wt/web-movil-asignaciones
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.17.1 npx playwright test -c playwright.p5699.config.ts tests/local/escritorio-intacto.spec.ts --update-snapshots=all
ls C:/Users/dev/Documents/capturas-escritorio/v1.17.1 | wc -l
```
Expected: todas pasan; **99** PNG (87 de antes + 12 nuevas).

- [ ] **Step 6: Comprobar que son estables (sin `--update-snapshots`)**

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.17.1 npx playwright test -c playwright.p5699.config.ts tests/local/escritorio-intacto.spec.ts
```
Expected: 99 passed, 0 píxeles. Si alguna nueva baila (temporizadores, «Buscando…»), endurecer su espera y repetir los Steps 5-6.

- [ ] **Step 7: Commit**

```bash
git add tests/local/asignacionesFalsas.ts tests/local/apiFalsa.ts tests/local/escritorio-intacto.spec.ts
git commit -m "test(movil): API falsa de Asignaciones y capturas de escritorio de la lista, Asignar trabajos y Tecnicos de glass"
```

---

### Task 1: Escrituras con «Deshacer» en hooks comunes

La celda Técnico, la celda Tipo y el menú (urgente/chasis) escriben con «Deshacer». El móvil necesita **la misma** lógica:
se saca a hooks; las celdas y el menú los usan y pintan lo mismo.

**Files:**
- Create: `src/modules/taller/asignaciones/escriturasConDeshacer.ts`
- Create: `src/modules/taller/asignaciones/escriturasConDeshacer.test.tsx`
- Modify: `src/modules/taller/asignaciones/CeldaTecnicoConectada.tsx`
- Modify: `src/modules/taller/asignaciones/CeldaTipoConectada.tsx`
- Modify: `src/modules/taller/asignaciones/MenuAsignacion.tsx`

**Interfaces:**
- Produces (en `escriturasConDeshacer.ts`):
  - `useReasignarConDeshacer({ tecnicos, ejecutar }: { tecnicos: Tecnico[]; ejecutar: (a: AccionReversible) => void }): (fila: ReparacionResumen, idTecNuevo: number) => void`
  - `useCambiarTipoConDeshacer({ ejecutar, onCambiado }: { ejecutar: (a: AccionReversible) => void; onCambiado?: (idNuevo: string) => void }): (fila: ReparacionResumen, destino: TipoCambiable) => void`
  - `useInterruptoresAsignacion(ejecutar: (a: AccionReversible) => void): { alternarUrgente: (fila: ReparacionResumen) => void; alternarChasis: (fila: ReparacionResumen) => void }`

- [ ] **Step 1: Prueba que falla**

`escriturasConDeshacer.test.tsx` (msw como en `CeldaTecnicoConectada.test.tsx`; leer ese fichero para el `server.use` y el
`renderConProviders`/`QueryClient` que usa):

```tsx
import { act, renderHook, waitFor } from '@testing-library/react'
import { http, HttpResponse } from 'msw'
import { describe, expect, it, vi } from 'vitest'
import { server } from '@/test/server'
import { conProviders } from '@/test/render'
import { resumen, tecnico } from '../test/fabrica'
import { useCambiarTipoConDeshacer, useInterruptoresAsignacion, useReasignarConDeshacer } from './escriturasConDeshacer'
import type { AccionReversible } from './useAccionConDeshacer'

const fila = resumen({ idRep: 'A20261214_1', imei: '350000000000017', idTec: 1, nombreTecnico: 'Técnico A' })

describe('escrituras con «Deshacer» (comunes a la tabla y al móvil)', () => {
  it('reasignar manda el técnico nuevo y nombra la fila y el técnico', async () => {
    let cuerpo: unknown = null
    server.use(http.patch('*/api/reparaciones/asignaciones/:id', async ({ request }) => { cuerpo = await request.json(); return HttpResponse.json({}) }))
    const ejecutar = vi.fn((a: AccionReversible) => void a.hacer())
    const { result } = renderHook(() => useReasignarConDeshacer({ tecnicos: [tecnico({ idTec: 2, nombre: 'Técnico B' })], ejecutar }), { wrapper: conProviders() })
    act(() => result.current(fila, 2))
    expect(ejecutar.mock.calls[0][0].texto).toBe('A20261214_1 reasignada a Técnico B')
    await waitFor(() => expect(cuerpo).toMatchObject({ idTec: 2 }))
  })

  it('urgente y chasis alternan el valor de la fila', () => {
    const ejecutar = vi.fn()
    const { result } = renderHook(() => useInterruptoresAsignacion(ejecutar), { wrapper: conProviders() })
    act(() => result.current.alternarUrgente(fila))
    act(() => result.current.alternarChasis(fila))
    expect(ejecutar.mock.calls[0][0].texto).toBe('IMEI 350000000000017 marcado como urgente')
    expect(ejecutar.mock.calls[1][0].texto).toBe('A20261214_1 marcada como chasis')
  })

  it('cambiar el tipo devuelve el ID nuevo a onCambiado', async () => {
    server.use(http.patch('*/api/reparaciones/asignaciones/:id/tipo', () => HttpResponse.json({ idRep: 'AG20261214_9' })))
    const onCambiado = vi.fn()
    const ejecutar = vi.fn((a: AccionReversible) => void a.hacer())
    const { result } = renderHook(() => useCambiarTipoConDeshacer({ ejecutar, onCambiado }), { wrapper: conProviders() })
    act(() => result.current(fila, 'GLASS'))
    await waitFor(() => expect(onCambiado).toHaveBeenCalledWith('AG20261214_9'))
  })
})
```

Si `@/test/render` no exporta un `wrapper` para `renderHook` (`conProviders`), mirar cómo lo hacen otras pruebas de hooks del
proyecto (`grep -rn "renderHook" src --include=*.test.tsx | head`) y usar lo mismo; no inventar providers nuevos.

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/taller/asignaciones/escriturasConDeshacer.test.tsx --testTimeout=60000 --maxWorkers=3`
Expected: FAIL (no existe `./escriturasConDeshacer`).

- [ ] **Step 3: Implementar el hook y usarlo**

`escriturasConDeshacer.ts`: **mover** (no copiar) a tres hooks el cuerpo de:
- `alElegir` + `filaParaDeshacer` de `CeldaTecnicoConectada.tsx` (con sus comentarios largos, que explican el porqué) →
  `useReasignarConDeshacer`, que devuelve `(fila, idTecNuevo) => void`;
- `alElegir` de `CeldaTipoConectada.tsx` → `useCambiarTipoConDeshacer`, que devuelve `(fila, destino) => void`;
- `alternarUrgente` / `alternarChasis` de `MenuAsignacion.tsx` → `useInterruptoresAsignacion`, que reciben la fila.

Después:
- `CeldaTecnicoConectada`: `const reasignar = useReasignarConDeshacer({ tecnicos, ejecutar })` y
  `<CeldaTecnico … onReasignar={(id) => reasignar(fila, id)} …/>`.
- `CeldaTipoConectada`: `const cambiar = useCambiarTipoConDeshacer({ ejecutar, onCambiado })` y `onChange={(v) => cambiar(fila, v as TipoCambiable)}`.
- `MenuAsignacion`: `const { alternarUrgente, alternarChasis } = useInterruptoresAsignacion(ejecutar)` y
  `onSelect={() => alternarUrgente(fila)}` / `onSelect={() => alternarChasis(fila)}`.

El JSX que pintan los tres no cambia.

- [ ] **Step 4: Pasan las nuevas y las de siempre**

Run: `npx vitest run src/modules/taller/asignaciones --testTimeout=60000 --maxWorkers=3`
Expected: todo PASS (incluidas `CeldaTecnicoConectada.test.tsx`, `CeldaTipoConectada.test.tsx`, `MenuAsignacion.test.tsx`,
`AsignacionesPage.test.tsx` **sin tocarlas**). `npx tsc -b` limpio.

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/asignaciones/escriturasConDeshacer.ts src/modules/taller/asignaciones/escriturasConDeshacer.test.tsx src/modules/taller/asignaciones/CeldaTecnicoConectada.tsx src/modules/taller/asignaciones/CeldaTipoConectada.tsx src/modules/taller/asignaciones/MenuAsignacion.tsx
git commit -m "refactor(asignaciones): reasignar, cambiar tipo, urgente y chasis con Deshacer en hooks comunes (para el movil)"
```

---

### Task 2: Opciones del «⋯» y cuenta de filtros (funciones puras)

**Files:**
- Create: `src/modules/taller/asignaciones/movil/opcionesHoja.ts`
- Create: `src/modules/taller/asignaciones/movil/opcionesHoja.test.ts`
- Modify: `src/modules/taller/asignaciones/filtros.ts` (añadir `contarFiltros`)
- Modify: `src/modules/taller/asignaciones/filtros.test.ts`
- Modify: `src/modules/taller/asignaciones/BarraFiltros.tsx` (exportar `OPCIONES_TIPO` y `OPCIONES_ESTADO`, sin cambiar nada más)

**Interfaces:**
- Produces:
  - `type ClaveHojaAsignacion = 'tipo' | 'comentario' | 'modelo' | 'cliente' | 'urgente' | 'chasis' | 'copiar' | 'borrar'`
  - `opcionesHojaAsignacion(fila: ReparacionResumen, soloLectura: boolean): (OpcionHoja & { clave: ClaveHojaAsignacion })[]`
  - `contarFiltros(f: EstadoFiltros): number`
  - `export const OPCIONES_TIPO`, `export const OPCIONES_ESTADO` (en `BarraFiltros.tsx`)

- [ ] **Step 1: Pruebas que fallan**

`movil/opcionesHoja.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { resumen } from '../../test/fabrica'
import { opcionesHojaAsignacion } from './opcionesHoja'

const textos = (idRep: string, extra = {}, soloLectura = false) =>
  opcionesHojaAsignacion(resumen({ idRep, ...extra }), soloLectura).map((o) => o.texto)

describe('opciones del «⋯» de una asignación (móvil)', () => {
  it('reparación: tipo, editores, urgente, chasis, copiar y borrar, en ese orden', () => {
    expect(textos('A20261214_1')).toEqual(['Cambiar a glass', 'Editar comentario', 'Editar cliente', 'Marcar urgente', 'Marcar chasis', 'Copiar IMEI', 'Borrar asignación'])
  })
  it('los interruptores dicen lo contrario de lo que hay', () => {
    expect(textos('A20261214_1', { urgente: true, esChasis: true })).toContain('Quitar urgente')
    expect(textos('A20261214_1', { urgente: true, esChasis: true })).toContain('Quitar chasis')
  })
  it('glass: «Cambiar a reparación» y sin chasis', () => {
    expect(textos('AG20261214_1')).toEqual(['Cambiar a reparación', 'Editar comentario', 'Editar cliente', 'Marcar urgente', 'Copiar IMEI', 'Borrar asignación'])
  })
  it('pulido: sin tipo, sin urgente ni chasis, con «Editar modelo»', () => {
    expect(textos('AP20261214_1')).toEqual(['Editar comentario', 'Editar modelo', 'Editar cliente', 'Copiar IMEI', 'Borrar asignación'])
  })
  it('solo lectura: solo copiar', () => {
    expect(textos('A20261214_1', {}, true)).toEqual(['Copiar IMEI'])
  })
  it('borrar va en rojo', () => {
    expect(opcionesHojaAsignacion(resumen({ idRep: 'A1' }), false).find((o) => o.clave === 'borrar')?.peligro).toBe(true)
  })
})
```

En `filtros.test.ts`, añadir:

```ts
describe('contarFiltros', () => {
  it('cuenta cada filtro puesto una vez', () => {
    expect(contarFiltros(FILTROS_VACIOS)).toBe(0)
    expect(contarFiltros({ imei: '3500', tecnicos: [1, 2], clientes: ['X'], tipos: ['GLASS'], estados: ['INCIDENCIA'] })).toBe(5)
    expect(contarFiltros({ ...FILTROS_VACIOS, imei: '   ' })).toBe(0)
  })
})
```
(importar `contarFiltros` y `FILTROS_VACIOS` de `./filtros`).

- [ ] **Step 2: Comprobar que fallan**

Run: `npx vitest run src/modules/taller/asignaciones/movil/opcionesHoja.test.ts src/modules/taller/asignaciones/filtros.test.ts --testTimeout=60000 --maxWorkers=3`
Expected: FAIL (no existen).

- [ ] **Step 3: Implementar**

`movil/opcionesHoja.ts`:

```ts
import type { ReparacionResumen } from '@/shared/api/client'
import type { OpcionHoja } from '@/shared/ui/HojaAcciones'
import { tipoDe } from '../filtros'

export type ClaveHojaAsignacion = 'tipo' | 'comentario' | 'modelo' | 'cliente' | 'urgente' | 'chasis' | 'copiar' | 'borrar'
type Opcion = OpcionHoja & { clave: ClaveHojaAsignacion }

/** Las opciones del «⋯» de una tarjeta de Asignaciones (móvil, spec 2026-12-21): las mismas que en el escritorio dan el desplegable
 *  de Tipo, el menú del botón derecho y la papelera, con la misma regla por tipo de trabajo. En solo lectura, solo copiar. */
export function opcionesHojaAsignacion(fila: ReparacionResumen, soloLectura: boolean): Opcion[] {
  const copiar: Opcion = { clave: 'copiar', texto: 'Copiar IMEI' }
  if (soloLectura) return [copiar]
  const tipo = tipoDe(fila.idRep)
  const ops: Opcion[] = []
  if (tipo !== 'PULIDO') ops.push({ clave: 'tipo', texto: tipo === 'REPARACION' ? 'Cambiar a glass' : 'Cambiar a reparación' })
  ops.push({ clave: 'comentario', texto: 'Editar comentario' })
  if (tipo === 'PULIDO') ops.push({ clave: 'modelo', texto: 'Editar modelo' })
  ops.push({ clave: 'cliente', texto: 'Editar cliente' })
  if (tipo !== 'PULIDO') ops.push({ clave: 'urgente', texto: fila.urgente ? 'Quitar urgente' : 'Marcar urgente' })
  if (tipo === 'REPARACION') ops.push({ clave: 'chasis', texto: fila.esChasis ? 'Quitar chasis' : 'Marcar chasis' })
  ops.push(copiar, { clave: 'borrar', texto: 'Borrar asignación', peligro: true })
  return ops
}
```

En `filtros.ts`:

```ts
/** Cuántos filtros hay puestos (el «Filtros (n)» del móvil). Clientes vacío = todos = sin filtro. */
export function contarFiltros(f: EstadoFiltros): number {
  return (f.imei.trim() ? 1 : 0) + (f.tecnicos.length > 0 ? 1 : 0) + (f.clientes.length > 0 ? 1 : 0) + (f.tipos.length > 0 ? 1 : 0) + (f.estados.length > 0 ? 1 : 0)
}
```

En `BarraFiltros.tsx`: `const OPCIONES_TIPO` → `export const OPCIONES_TIPO`; `const OPCIONES_ESTADO` → `export const OPCIONES_ESTADO`.

- [ ] **Step 4: Pasan**

Run: el mismo comando del Step 2 + `BarraFiltros.test.tsx`. Expected: PASS. `npx tsc -b` limpio.

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/asignaciones/movil/opcionesHoja.ts src/modules/taller/asignaciones/movil/opcionesHoja.test.ts src/modules/taller/asignaciones/filtros.ts src/modules/taller/asignaciones/filtros.test.ts src/modules/taller/asignaciones/BarraFiltros.tsx
git commit -m "feat(movil): opciones del menu de una asignacion y cuenta de filtros puestos"
```

---

### Task 3: Tarjeta, hoja de técnicos y hoja «Filtros»

**Files:**
- Create: `src/modules/taller/asignaciones/movil/TarjetaAsignacion.tsx`
- Create: `src/modules/taller/asignaciones/movil/HojaTecnicos.tsx`
- Create: `src/modules/taller/asignaciones/movil/HojaFiltrosAsignaciones.tsx`
- Create: `src/modules/taller/asignaciones/movil/movil.test.tsx`

**Interfaces:**
- Consumes: `OPCIONES_TIPO`, `OPCIONES_ESTADO` (Task 2), `contarFiltros` (Task 2), `useCargaTecnicos` (`../api`),
  `pctTotal`, `nivelCarga`, `formatearPct`, `CLASE_TEXTO_NIVEL` (`../carga`), `BotonMas`, `CabeceraTarjeta`, `ImeiTarjeta`
  (`../../pendientes/PartesTarjeta`), `HojaInferior` (`@/shared/ui/HojaInferior`).
- Produces:
  - `TarjetaAsignacion(props: { fila: ReparacionResumen; hoy: string; asignados: number; soloLectura: boolean; seleccionada: boolean; onSeleccionar: () => void; onTecnico: (boton: HTMLElement) => void; onMas: (boton: HTMLElement) => void })`
  - `HojaTecnicos(props: { fila: ReparacionResumen; tecnicos: Tecnico[]; onElegir: (idTec: number) => void; onCerrar: () => void })` — se monta solo abierta.
  - `HojaFiltrosAsignaciones(props: { abierta: boolean; onCerrar: () => void; valor: EstadoFiltros; onCambio: (f: EstadoFiltros) => void; tecnicos: Tecnico[]; clientes: string[]; nVisibles: number })`

- [ ] **Step 1: Pruebas que fallan**

`movil/movil.test.tsx` (msw para la carga; `renderConProviders` y `SESION_SUPER` de `@/test/render`, como en
`AsignacionesPage.test.tsx`):

```tsx
import { screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { http, HttpResponse } from 'msw'
import { useState } from 'react'
import { describe, expect, it, vi } from 'vitest'
import { server } from '@/test/server'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { filaCarga, resumen, tecnico } from '../../test/fabrica'
import { FILTROS_VACIOS, type EstadoFiltros } from '../filtros'
import { HojaFiltrosAsignaciones } from './HojaFiltrosAsignaciones'
import { HojaTecnicos } from './HojaTecnicos'
import { TarjetaAsignacion } from './TarjetaAsignacion'

const fila = resumen({ idRep: 'A20261214_31', imei: '350000000000017', idTec: 1, nombreTecnico: 'Técnico A', cliente: 'CLIENTE DEMO', comentarioAsignacion: 'No enciende', esSolicitud: 1, nombreTecnicoAsigna: 'Logística 1' })
const TECNICOS = [tecnico({ idTec: 1, nombre: 'Técnico A' }), tecnico({ idTec: 2, nombre: 'Técnico B' })]

describe('TarjetaAsignacion', () => {
  const props = { fila, hoy: '2026-12-14', asignados: 2, soloLectura: false, seleccionada: false, onSeleccionar: vi.fn(), onTecnico: vi.fn(), onMas: vi.fn() }
  it('lleva IMEI, técnico, cliente, comentario, quién asignó y «2 asignados»; franja ámbar con solicitud', () => {
    renderConProviders(<TarjetaAsignacion {...props} />, { sesion: SESION_SUPER })
    const t = screen.getByRole('article', { name: 'Asignación A20261214_31' })
    expect(t).toHaveClass('border-l-fila-solicitud-brd')
    for (const txt of ['350000000000017', 'CLIENTE DEMO', 'No enciende', /Logística 1/, '2 asignados']) expect(within(t).getByText(txt)).toBeInTheDocument()
    expect(within(t).getByRole('button', { name: 'Técnico de A20261214_31: Técnico A' })).toHaveClass('h-11')
  })
  it('el botón del técnico y el «⋯» avisan con su botón y no seleccionan la tarjeta', async () => {
    renderConProviders(<TarjetaAsignacion {...props} />, { sesion: SESION_SUPER })
    await userEvent.click(screen.getByRole('button', { name: /^Técnico de/ }))
    await userEvent.click(screen.getByRole('button', { name: 'Más acciones' }))
    expect(props.onTecnico).toHaveBeenCalledTimes(1)
    expect(props.onMas).toHaveBeenCalledTimes(1)
    expect(props.onSeleccionar).not.toHaveBeenCalled()
  })
  it('en solo lectura el técnico es texto', () => {
    renderConProviders(<TarjetaAsignacion {...props} soloLectura />, { sesion: SESION_SUPER })
    expect(screen.queryByRole('button', { name: /^Técnico de/ })).toBeNull()
    expect(screen.getByText('Técnico A')).toBeInTheDocument()
  })
})

describe('HojaTecnicos', () => {
  it('lista los técnicos con su % de Pedidos, marca el actual y elige otro', async () => {
    server.use(http.get('*/api/reparaciones/carga-tecnicos', () => HttpResponse.json({ pedidos: [filaCarga({ idTec: 2, pctHecho: 30, pctPendiente: 10 })], total: [] })))
    const onElegir = vi.fn()
    renderConProviders(<HojaTecnicos fila={fila} tecnicos={TECNICOS} onElegir={onElegir} onCerrar={vi.fn()} />, { sesion: SESION_SUPER })
    expect(screen.getByRole('button', { name: /Técnico A/ })).toHaveAttribute('aria-current', 'true')
    expect(await screen.findByText('40 %')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: /Técnico B/ }))
    expect(onElegir).toHaveBeenCalledWith(2)
  })
  it('tocar el actual no reasigna', async () => {
    const onElegir = vi.fn(); const onCerrar = vi.fn()
    renderConProviders(<HojaTecnicos fila={fila} tecnicos={TECNICOS} onElegir={onElegir} onCerrar={onCerrar} />, { sesion: SESION_SUPER })
    await userEvent.click(screen.getByRole('button', { name: /Técnico A/ }))
    expect(onElegir).not.toHaveBeenCalled()
    expect(onCerrar).toHaveBeenCalled()
  })
})

describe('HojaFiltrosAsignaciones', () => {
  function Hoja() {
    const [f, setF] = useState<EstadoFiltros>(FILTROS_VACIOS)
    return <><HojaFiltrosAsignaciones abierta onCerrar={vi.fn()} valor={f} onCambio={setF} tecnicos={TECNICOS} clientes={['CLIENTE DEMO', 'OTRO']} nVisibles={7} /><output data-testid="f">{JSON.stringify(f)}</output></>
  }
  it('técnico, tipo y estado se marcan como chips; cliente quita uno de «todos»; quitar filtros vacía', async () => {
    renderConProviders(<Hoja />, { sesion: SESION_SUPER })
    await userEvent.click(screen.getByRole('button', { name: 'Técnico B' }))
    await userEvent.click(screen.getByRole('button', { name: 'Glass' }))
    await userEvent.click(screen.getByRole('button', { name: 'Incidencias' }))
    await userEvent.click(screen.getByRole('button', { name: 'OTRO' }))
    expect(JSON.parse(screen.getByTestId('f').textContent!)).toMatchObject({ tecnicos: [2], tipos: ['GLASS'], estados: ['INCIDENCIA'], clientes: ['CLIENTE DEMO'] })
    await userEvent.click(screen.getByRole('button', { name: 'Quitar filtros' }))
    expect(JSON.parse(screen.getByTestId('f').textContent!)).toEqual(FILTROS_VACIOS)
    expect(screen.getByRole('button', { name: 'Ver 7 asignaciones' })).toBeInTheDocument()
  })
})
```

(Si `filaCarga` de la fábrica no acepta `pctHecho`/`pctPendiente`, mirar su firma en `src/modules/taller/test/fabrica.ts`
y ajustar la prueba para que `pctTotal` dé 40; el texto exacto del % sale de `formatearPct`.)

- [ ] **Step 2: Comprobar que fallan**

Run: `npx vitest run src/modules/taller/asignaciones/movil/movil.test.tsx --testTimeout=60000 --maxWorkers=3`
Expected: FAIL (no existen los componentes).

- [ ] **Step 3: Implementar**

`movil/TarjetaAsignacion.tsx`:

```tsx
import type { ReparacionResumen } from '@/shared/api/client'
import { FMT_FECHA_ASIGNACION, formatear } from '@/shared/lib/fechas'
import { cn } from '@/shared/lib/utils'
import { BadgesEstadoPendiente } from '../../componentes/BadgesEstadoPendiente'
import { descripcionTrabajo } from '../../lib/modelos'
import { BotonMas, CabeceraTarjeta, ImeiTarjeta } from '../../pendientes/PartesTarjeta'

type Props = {
  fila: ReparacionResumen; hoy: string
  /** Técnicos distintos con el IMEI (sobre la lista completa), como la tercera línea de la celda IMEI. */
  asignados: number
  soloLectura: boolean; seleccionada: boolean; onSeleccionar: () => void
  onTecnico: (boton: HTMLElement) => void; onMas: (boton: HTMLElement) => void
}

/** Tarjeta de una asignación en el móvil (spec 2026-12-21): lo de las once columnas, apilado. El técnico, a la vista (se reasigna con
 *  un toque); el resto, en «⋯». Franja izquierda como la fila: ámbar con solicitud de pieza, roja con incidencia. */
export function TarjetaAsignacion({ fila, hoy, asignados, soloLectura, seleccionada, onSeleccionar, onTecnico, onMas }: Props) {
  const borde = fila.esSolicitud > 0 ? 'border-l-fila-solicitud-brd' : fila.esIncidencia ? 'border-l-fila-incidencia-brd' : 'border-l-transparent'
  return (
    <article aria-label={`Asignación ${fila.idRep}`} aria-current={seleccionada || undefined} onClick={onSeleccionar}
      className={cn('rounded-[10px] border border-l-[7px] border-fila-sep px-3 pt-2.5 pb-3', borde, seleccionada ? 'bg-seleccion-suave' : 'bg-superficie')}>
      <div className="flex items-start gap-2">
        <div className="min-w-0 flex-1">
          <CabeceraTarjeta rep={fila} />
          <ImeiTarjeta rep={fila} />
          {asignados > 1 && <p className="text-[11.5px] font-bold text-pill-aviso-text">{`${asignados} asignados`}</p>}
          <p className="text-[13.5px] text-[#222]">{descripcionTrabajo(fila)}</p>
        </div>
        <BotonMas onClick={onMas} />
      </div>
      {soloLectura ? (
        <p className="mt-2 text-[14px] font-semibold text-azul-medio">{fila.nombreTecnico}</p>
      ) : (
        <button type="button" aria-label={`Técnico de ${fila.idRep}: ${fila.nombreTecnico}`}
          onClick={(e) => { e.stopPropagation(); onTecnico(e.currentTarget) }}
          className="mt-2 flex h-11 max-w-full cursor-pointer items-center gap-1.5 rounded-full bg-azul-noche px-4 text-[14px] font-bold text-crema">
          <span className="truncate">{fila.nombreTecnico}</span><span aria-hidden>▾</span>
        </button>
      )}
      <BadgesEstadoPendiente rep={fila} hoy={hoy} className="mt-2 flex-row flex-wrap gap-1.5" />
      {fila.cliente && <p className="mt-1.5 text-[12px] text-azul-gris">{`Cliente: ${fila.cliente}`}</p>}
      {fila.comentarioAsignacion && <p className="mt-1.5 rounded-md bg-pill-bg px-2 py-1 text-[12px] whitespace-pre-wrap text-[#444]">{fila.comentarioAsignacion}</p>}
      <p className="mt-1.5 text-[11.5px] text-texto-sub">{`${formatear(fila.fechaAsig, FMT_FECHA_ASIGNACION)} · por ${fila.nombreTecnicoAsigna ?? '—'}`}</p>
    </article>
  )
}
```

Nota: el comentario va completo (como en Pendientes, 1.9.0), no con `TextoExpandible`: en una tarjeta cabe y se lee sin tocar.

`movil/HojaTecnicos.tsx`:

```tsx
import { Dialog as DialogPrimitive } from 'radix-ui'
import type { ReparacionResumen, Tecnico } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { HojaInferior } from '@/shared/ui/HojaInferior'
import { useCargaTecnicos } from '../api'
import { CLASE_TEXTO_NIVEL, formatearPct, nivelCarga, pctTotal } from '../carga'

/** Hoja de técnicos del móvil: el desplegable de la celda Técnico, a pantalla de dedo. Los activos, cada uno con su % de Pedidos (como
 *  la lista de «Asignar trabajos»), y el actual marcado. Elegir otro reasigna (quien la monta lo hace con «Deshacer»). Se monta solo
 *  abierta: así la carga se pide al abrirla. */
export function HojaTecnicos({ fila, tecnicos, onElegir, onCerrar }: { fila: ReparacionResumen; tecnicos: Tecnico[]; onElegir: (idTec: number) => void; onCerrar: () => void }) {
  const { data: carga } = useCargaTecnicos(true)
  return (
    <HojaInferior abierta onCerrar={onCerrar} titulo={`Técnico de ${fila.imei}`} pie={
      <DialogPrimitive.Close className="h-11 flex-1 cursor-pointer rounded-lg border border-borde-input bg-superficie text-[14px] font-semibold text-azul-medio">Cancelar</DialogPrimitive.Close>
    }>
      <ul>
        {tecnicos.map((t) => {
          const f = carga?.pedidos.find((x) => x.idTec === t.idTec)
          const pct = f ? pctTotal(f) : null
          const actual = t.idTec === fila.idTec
          return (
            <li key={t.idTec}>
              <button type="button" aria-current={actual || undefined}
                onClick={() => { onCerrar(); if (!actual) onElegir(t.idTec) }}
                className={cn('flex min-h-12 w-full cursor-pointer items-center gap-2 border-b border-pill-bg px-1 text-left text-[15px] text-azul-medio active:bg-seleccion-suave', actual && 'font-bold')}>
                <span className="flex-1 truncate">{t.nombre}</span>
                {pct !== null && <span className={cn('text-[13px] font-bold', CLASE_TEXTO_NIVEL[nivelCarga(pct)])}>{formatearPct(pct)}</span>}
                {actual && <span aria-hidden className="text-azul-medio">✓</span>}
              </button>
            </li>
          )
        })}
      </ul>
    </HojaInferior>
  )
}
```

`movil/HojaFiltrosAsignaciones.tsx`:

```tsx
import type { ReactNode } from 'react'
import { Dialog as DialogPrimitive } from 'radix-ui'
import type { Tecnico } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { FiltroImei } from '@/shared/ui/FiltroImei'
import { HojaInferior } from '@/shared/ui/HojaInferior'
import { OPCIONES_ESTADO, OPCIONES_TIPO } from '../BarraFiltros'
import { contarFiltros, FILTROS_VACIOS, type EstadoFiltros } from '../filtros'

type Props = { abierta: boolean; onCerrar: () => void; valor: EstadoFiltros; onCambio: (f: EstadoFiltros) => void; tecnicos: Tecnico[]; clientes: string[]; nVisibles: number }

const TITULO = 'mb-1.5 text-[12px] font-bold tracking-wide text-azul-gris uppercase'

function Chip({ on, onClick, children }: { on: boolean; onClick: () => void; children: ReactNode }) {
  return (
    <button type="button" aria-pressed={on} onClick={onClick}
      className={cn('min-h-11 cursor-pointer rounded-full border px-3.5 text-[14px] font-semibold', on ? 'border-azul-noche bg-azul-noche text-superficie' : 'border-pill-borde bg-pill-bg text-azul-medio')}>
      {children}
    </button>
  )
}

function Seccion({ titulo, children }: { titulo: string; children: ReactNode }) {
  return <section aria-label={titulo} className="mb-4"><h3 className={TITULO}>{titulo}</h3><div className="flex flex-wrap gap-1.5">{children}</div></section>
}

const alternar = <T,>(lista: readonly T[], v: T): T[] => (lista.includes(v) ? lista.filter((x) => x !== v) : [...lista, v])

/** La hoja «Filtros» de Asignaciones en el móvil (spec 2026-12-21): los cinco filtros de `BarraFiltros`, con el mismo estado y el mismo
 *  `aplicarFiltros`; aquí como chips (se aplican al tocar). Cliente, como en el escritorio: vacío = todos; quitar uno de «todos» deja
 *  marcados los demás. «Ver N asignaciones» cierra. */
export function HojaFiltrosAsignaciones({ abierta, onCerrar, valor, onCambio, tecnicos, clientes, nVisibles }: Props) {
  const clientesMarcados = valor.clientes.length === 0 ? clientes : valor.clientes
  const tocarCliente = (c: string) => {
    const s = new Set(clientesMarcados)
    if (s.has(c)) s.delete(c)
    else s.add(c)
    const todos = s.size === 0 || clientes.every((x) => s.has(x))
    onCambio({ ...valor, clientes: todos ? [] : [...s] })
  }
  return (
    <HojaInferior abierta={abierta} onCerrar={onCerrar} titulo="Filtros" pie={(
      <>
        <button type="button" disabled={contarFiltros(valor) === 0} onClick={() => onCambio(FILTROS_VACIOS)}
          className="h-11 flex-1 cursor-pointer rounded-lg border border-borde-input bg-superficie text-[14px] font-semibold text-azul-medio disabled:cursor-not-allowed disabled:opacity-40">
          Quitar filtros
        </button>
        <DialogPrimitive.Close className="h-11 flex-[2] cursor-pointer rounded-lg bg-azul-noche text-[14px] font-bold text-superficie">
          {`Ver ${nVisibles} ${nVisibles === 1 ? 'asignación' : 'asignaciones'}`}
        </DialogPrimitive.Close>
      </>
    )}>
      <section aria-label="IMEI" className="mb-4">
        <h3 className={TITULO}>IMEI</h3>
        <FiltroImei valor={valor.imei} onChange={(imei) => onCambio({ ...valor, imei })} className="h-11 w-full" />
      </section>
      <Seccion titulo="Técnico">
        {tecnicos.map((t) => <Chip key={t.idTec} on={valor.tecnicos.includes(t.idTec)} onClick={() => onCambio({ ...valor, tecnicos: alternar(valor.tecnicos, t.idTec) })}>{t.nombre}</Chip>)}
      </Seccion>
      {clientes.length > 0 && (
        <Seccion titulo="Cliente">
          {clientes.map((c) => <Chip key={c} on={clientesMarcados.includes(c)} onClick={() => tocarCliente(c)}>{c}</Chip>)}
        </Seccion>
      )}
      <Seccion titulo="Tipo">
        {OPCIONES_TIPO.map((o) => <Chip key={o.clave} on={valor.tipos.includes(o.clave)} onClick={() => onCambio({ ...valor, tipos: alternar(valor.tipos, o.clave) })}>{o.etiqueta}</Chip>)}
      </Seccion>
      <Seccion titulo="Estado">
        {OPCIONES_ESTADO.map((o) => <Chip key={o.clave} on={valor.estados.includes(o.clave)} onClick={() => onCambio({ ...valor, estados: alternar(valor.estados, o.clave) })}>{o.etiqueta}</Chip>)}
      </Seccion>
    </HojaInferior>
  )
}
```

`FiltroImei` ya lleva `max-md:text-[16px]`. Si el centinela de «sin cliente» (`SIN_CLIENTE`) llega en `clientes`, se pinta tal cual
como en el `MultiSelect` del escritorio (mirar cómo lo etiqueta `BarraFiltros`/`opcionesCliente` y usar la misma etiqueta).

- [ ] **Step 4: Pasan**

Run: `npx vitest run src/modules/taller/asignaciones/movil --testTimeout=60000 --maxWorkers=3`
Expected: PASS. `npx tsc -b` y `npx eslint src/modules/taller/asignaciones/movil` limpios.

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/asignaciones/movil
git commit -m "feat(movil): tarjeta de asignacion, hoja de tecnicos y hoja Filtros de Asignaciones"
```

---

### Task 4: La página en el móvil

**Files:**
- Create: `src/modules/taller/asignaciones/movil/AsignacionesMovil.tsx`
- Modify: `src/modules/taller/asignaciones/AsignacionesPage.tsx`
- Create: `src/modules/taller/asignaciones/AsignacionesPage.movil.test.tsx`

**Interfaces:**
- Consumes: Tasks 1-3 (`useReasignarConDeshacer`, `useCambiarTipoConDeshacer`, `useInterruptoresAsignacion`,
  `opcionesHojaAsignacion`, `contarFiltros`, `TarjetaAsignacion`, `HojaTecnicos`, `HojaFiltrosAsignaciones`),
  `HojaAcciones`, `ListaTarjetas` (`../../pendientes/PartesTarjeta`), `copiarAlPortapapeles` (`@/shared/ui/copiar`),
  `avisar` (`@/shared/ui/avisos`), `motivoNoCambiaTipo`, `ETIQUETA_DESTINO` (`../cambioTipo`), `useAlerta`.
- Produces: `AsignacionesMovil(props: { filas: ReparacionResumen[]; hoy: string; asignadosPorImei: Map<string, number>; soloLectura: boolean; tecnicos: Tecnico[]; seleccionada: string | null; onSeleccionar: (id: string) => void; ejecutar: (a: AccionReversible) => void; onInteraccion: (abierto: boolean) => void; onBorrar: (f: ReparacionResumen) => void; onTipoCambiado: (idNuevo: string) => void; editores: { editarComentario: (f: ReparacionResumen) => void; editarModelo: (f: ReparacionResumen) => void; editarCliente: (f: ReparacionResumen) => void } })`

- [ ] **Step 1: Prueba que falla**

`AsignacionesPage.movil.test.tsx`: copiar el `beforeEach` de `AsignacionesPage.test.tsx` (las tres listas, técnicos activos,
clientes activos) y añadir:

```tsx
import { screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { http, HttpResponse } from 'msw'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { server } from '@/test/server'
import { simularMovil } from '@/test/movil'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { resumen, tecnico } from '../test/fabrica'
import { AsignacionesPage } from './AsignacionesPage'

const reparacion = resumen({ idRep: 'A20260916_1', imei: '000000000000001', cliente: null, idTec: 4, nombreTecnico: 'Técnico A' })
const pulido = resumen({ idRep: 'AP20260916_3', imei: '000000000000003', cliente: 'CLIENTE A', idTec: 4, nombreTecnico: 'Técnico A' })

beforeEach(() => {
  simularMovil()
  server.use(
    http.get('*/api/reparaciones/asignaciones', () => HttpResponse.json([reparacion])),
    http.get('*/api/glass/asignaciones', () => HttpResponse.json([])),
    http.get('*/api/pulidos/asignaciones', () => HttpResponse.json([pulido])),
    http.get('*/api/tecnicos/activos', () => HttpResponse.json([tecnico({ idTec: 4, nombre: 'Técnico A' }), tecnico({ idTec: 5, nombre: 'Técnico B' })])),
    http.get('*/api/clientes/activos', () => HttpResponse.json([])),
    http.get('*/api/reparaciones/carga-tecnicos', () => HttpResponse.json({ pedidos: [], total: [] })),
  )
})
afterEach(() => vi.unstubAllGlobals())

const abrir = () => renderConProviders(<AsignacionesPage />, { sesion: SESION_SUPER, ruta: '/reparaciones/asignaciones' })

describe('Asignaciones en el móvil', () => {
  it('pinta tarjetas y no la tabla; botones de la cabecera', async () => {
    abrir()
    expect(await screen.findByRole('article', { name: 'Asignación A20260916_1' })).toBeInTheDocument()
    expect(screen.queryByRole('table')).toBeNull()
    for (const n of ['Asignar', 'Filtros', 'Técnicos de glass', 'Carga']) expect(screen.getByRole('button', { name: n })).toHaveClass('h-11')
  })

  it('reasigna desde la tarjeta con el aviso «Deshacer»', async () => {
    let cuerpo: unknown = null
    server.use(http.patch('*/api/reparaciones/asignaciones/:id', async ({ request }) => { cuerpo = await request.json(); return HttpResponse.json({}) }))
    abrir()
    await userEvent.click(await screen.findByRole('button', { name: 'Técnico de A20260916_1: Técnico A' }))
    await userEvent.click(await screen.findByRole('button', { name: /Técnico B/ }))
    expect(await screen.findByText('A20260916_1 reasignada a Técnico B')).toBeInTheDocument()
    expect(cuerpo).toMatchObject({ idTec: 5 })
  })

  it('el «⋯» de un pulido ofrece «Editar modelo» y no urgente; «Borrar asignación» pide confirmación', async () => {
    abrir()
    const t = await screen.findByRole('article', { name: 'Asignación AP20260916_3' })
    await userEvent.click(within(t).getByRole('button', { name: 'Más acciones' }))
    expect(screen.getByRole('button', { name: 'Editar modelo' })).toBeInTheDocument()
    expect(screen.queryByRole('button', { name: 'Marcar urgente' })).toBeNull()
    await userEvent.click(screen.getByRole('button', { name: 'Borrar asignación' }))
    expect(await screen.findByRole('alertdialog')).toHaveTextContent('Borrar asignación AP20260916_3')
  })

  it('«Filtros» cuenta los puestos y filtra las tarjetas', async () => {
    abrir()
    await screen.findByRole('article', { name: 'Asignación A20260916_1' })
    await userEvent.click(screen.getByRole('button', { name: 'Filtros' }))
    await userEvent.click(screen.getByRole('button', { name: 'Pulido' }))
    await userEvent.click(screen.getByRole('button', { name: 'Ver 1 asignación' }))
    expect(screen.getByRole('button', { name: 'Filtros (1)' })).toBeInTheDocument()
    expect(screen.queryByRole('article', { name: 'Asignación A20260916_1' })).toBeNull()
  })
})
```

(Si el `ConfirmDialog` no es `alertdialog`, mirar su rol en `src/shared/ui/ConfirmDialog.tsx` y usarlo.)

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/taller/asignaciones/AsignacionesPage.movil.test.tsx --testTimeout=60000 --maxWorkers=3`
Expected: FAIL (hay tabla, no tarjetas).

- [ ] **Step 3: `AsignacionesMovil`**

`movil/AsignacionesMovil.tsx`:

```tsx
import { useEffect, useState } from 'react'
import type { ReparacionResumen, Tecnico } from '@/shared/api/client'
import { tipoDe } from '@/shared/lib/tipoTrabajo'
import { useAlerta } from '@/shared/ui/AlertaProvider'
import { avisar } from '@/shared/ui/avisos'
import { copiarAlPortapapeles } from '@/shared/ui/copiar'
import { HojaAcciones } from '@/shared/ui/HojaAcciones'
import { descripcionTrabajo } from '../../lib/modelos'
import { ListaTarjetas } from '../../pendientes/PartesTarjeta'
import { motivoNoCambiaTipo, type TipoCambiable } from '../cambioTipo'
import { useCambiarTipoConDeshacer, useInterruptoresAsignacion, useReasignarConDeshacer } from '../escriturasConDeshacer'
import type { AccionReversible } from '../useAccionConDeshacer'
import { HojaTecnicos } from './HojaTecnicos'
import { opcionesHojaAsignacion, type ClaveHojaAsignacion } from './opcionesHoja'
import { TarjetaAsignacion } from './TarjetaAsignacion'

type Props = {
  filas: ReparacionResumen[]; hoy: string; asignadosPorImei: Map<string, number>; soloLectura: boolean; tecnicos: Tecnico[]
  seleccionada: string | null; onSeleccionar: (id: string) => void
  ejecutar: (a: AccionReversible) => void; onInteraccion: (abierto: boolean) => void
  onBorrar: (f: ReparacionResumen) => void; onTipoCambiado: (idNuevo: string) => void
  editores: { editarComentario: (f: ReparacionResumen) => void; editarModelo: (f: ReparacionResumen) => void; editarCliente: (f: ReparacionResumen) => void }
}

/** La lista de Asignaciones en el móvil (spec 2026-12-21): una tarjeta por fila en el orden de la tabla, la hoja de técnicos y la hoja
 *  «⋯». Escribe con los mismos hooks que la tabla (técnico, tipo, urgente, chasis con «Deshacer») y los mismos editores. Con una hoja
 *  abierta, el sondeo se congela (D4), como con un menú del escritorio. */
export function AsignacionesMovil({ filas, hoy, asignadosPorImei, soloLectura, tecnicos, seleccionada, onSeleccionar, ejecutar, onInteraccion, onBorrar, onTipoCambiado, editores }: Props) {
  const [tecnicoDe, setTecnicoDe] = useState<ReparacionResumen | null>(null)
  const [hojaDe, setHojaDe] = useState<ReparacionResumen | null>(null)
  const [boton, setBoton] = useState<HTMLElement | null>(null)
  const reasignar = useReasignarConDeshacer({ tecnicos, ejecutar })
  const cambiarTipo = useCambiarTipoConDeshacer({ ejecutar, onCambiado: onTipoCambiado })
  const { alternarUrgente, alternarChasis } = useInterruptoresAsignacion(ejecutar)
  const { mostrarAviso } = useAlerta()
  const abierta = tecnicoDe !== null || hojaDe !== null
  useEffect(() => {
    if (!abierta) return
    onInteraccion(true)
    return () => onInteraccion(false)
  }, [abierta, onInteraccion])

  function elegir(f: ReparacionResumen, clave: ClaveHojaAsignacion) {
    switch (clave) {
      case 'tipo': {
        const motivo = motivoNoCambiaTipo(f)
        if (motivo) { mostrarAviso('No se puede cambiar el tipo', motivo); return }
        cambiarTipo(f, (tipoDe(f.idRep) === 'REPARACION' ? 'GLASS' : 'REPARACION') as TipoCambiable)
        return
      }
      case 'comentario': editores.editarComentario(f); return
      case 'modelo': editores.editarModelo(f); return
      case 'cliente': editores.editarCliente(f); return
      case 'urgente': alternarUrgente(f); return
      case 'chasis': alternarChasis(f); return
      case 'copiar': void copiarAlPortapapeles(f.imei); avisar({ texto: `IMEI ${f.imei} copiado`, tipo: 'ok' }); return
      case 'borrar': onBorrar(f); return
    }
  }

  return (
    <>
      <ListaTarjetas vacio="No hay asignaciones pendientes">
        {filas.map((f) => (
          <TarjetaAsignacion key={f.idRep} fila={f} hoy={hoy} asignados={asignadosPorImei.get(f.imei) ?? 1} soloLectura={soloLectura}
            seleccionada={f.idRep === seleccionada} onSeleccionar={() => onSeleccionar(f.idRep)}
            onTecnico={(b) => { setBoton(b); setTecnicoDe(f) }} onMas={(b) => { setBoton(b); setHojaDe(f) }} />
        ))}
      </ListaTarjetas>
      {tecnicoDe && <HojaTecnicos fila={tecnicoDe} tecnicos={tecnicos} onElegir={(id) => reasignar(tecnicoDe, id)} onCerrar={() => { setTecnicoDe(null); boton?.focus() }} />}
      <HojaAcciones abierta={hojaDe !== null} titulo={hojaDe?.imei ?? ''} subtitulo={hojaDe ? `${hojaDe.idRep} · ${descripcionTrabajo(hojaDe)}` : undefined}
        opciones={hojaDe ? opcionesHojaAsignacion(hojaDe, soloLectura) : []}
        onElegir={(clave) => { if (hojaDe) elegir(hojaDe, clave as ClaveHojaAsignacion) }}
        onCerrar={() => setHojaDe(null)} devolverFocoA={boton} />
    </>
  )
}
```

Ojo con `onElegir` de `HojaTecnicos`: llama a `onCerrar` primero y luego a `onElegir`; `reasignar(tecnicoDe, id)` usa la fila
capturada en el render, así que no importa que `tecnicoDe` pase a `null`. Si `tipoDe` no está en `@/shared/lib/tipoTrabajo`,
importarlo de `../filtros` (que lo reexporta).

- [ ] **Step 4: Cablear en `AsignacionesPage`**

En `AsignacionesPage.tsx` (el escritorio debe quedar con el **mismo DOM**):
1. Imports: `useEsMovil` (`@/shared/lib/movil`), `AsignacionesMovil`, `HojaFiltrosAsignaciones`, `contarFiltros` (de `./filtros`).
2. Estado: `const movil = useEsMovil()` y `const [filtrosAbiertos, setFiltrosAbiertos] = useState(false)`. La hoja de filtros
   congela el sondeo como el `ConfirmDialog` de borrar:
   ```ts
   useEffect(() => {
     if (!filtrosAbiertos) return
     marcar(true)
     return () => marcar(false)
   }, [filtrosAbiertos, marcar])
   ```
3. Contenedor: `<div className="p-10">` → `<div className="p-10 max-md:p-3">`.
4. La cabecera, los filtros y la fila de «Asignar»: envolver los tres bloques actuales en `movil ? (…móvil…) : (…lo de ahora tal cual…)`:

```tsx
      {movil ? (
        <>
          <div className="mb-3 flex items-center gap-2">
            <h1 className="text-[17px] font-bold text-azul-medio">Asignaciones pendientes</h1>
            <PildoraContador texto={etiquetaContador(visibles.length, 'asignación', 'asignaciones', TOPE_CONTADOR)} />
          </div>
          <div className="mb-3 flex flex-wrap gap-2">
            {!soloLectura && <BotonPrimario className="h-11 flex-1" onClick={() => setAsignando(true)}>Asignar</BotonPrimario>}
            <BotonSecundario className="h-11" onClick={() => setFiltrosAbiertos(true)}>{contarFiltros(filtros) > 0 ? `Filtros (${contarFiltros(filtros)})` : 'Filtros'}</BotonSecundario>
            <BotonSecundario className="h-11" onClick={() => setGlassAbierto(true)}>Técnicos de glass</BotonSecundario>
            <BotonSecundario className="h-11" onClick={abrirPanelCarga}>Carga</BotonSecundario>
          </div>
          <HojaFiltrosAsignaciones abierta={filtrosAbiertos} onCerrar={() => setFiltrosAbiertos(false)} valor={filtros} onCambio={setFiltros}
            tecnicos={tecnicos} clientes={clientes} nVisibles={visibles.length} />
        </>
      ) : (
        <>
          {/* … los tres bloques de ahora, sin tocar: cabecera, <BarraFiltros …/>, fila de «Asignar» … */}
        </>
      )}
```
5. La tabla: `{movil ? <AsignacionesMovil filas={visibles} hoy={hoy} asignadosPorImei={asignadosPorImei} soloLectura={soloLectura} tecnicos={tecnicos} seleccionada={seleccionada} onSeleccionar={setSeleccionada} ejecutar={ejecutar} onInteraccion={marcar} onBorrar={setABorrar} onTipoCambiado={setSeleccionada} editores={{ editarComentario, editarModelo, editarCliente }} /> : <DataTable …lo de ahora… />}`.

Si `BotonPrimario`/`BotonSecundario` no aceptan `className`, mirar `src/shared/ui/Botones.tsx`; aceptan (`ml-auto` ya se usa).

- [ ] **Step 5: Pasan la nueva y las de siempre**

Run: `npx vitest run src/modules/taller/asignaciones --testTimeout=60000 --maxWorkers=3`
Expected: PASS todo (las de escritorio sin tocar). `npx tsc -b` limpio, `npx eslint src/modules/taller/asignaciones` sin errores nuevos.

- [ ] **Step 6: Commit**

```bash
git add src/modules/taller/asignaciones/movil/AsignacionesMovil.tsx src/modules/taller/asignaciones/AsignacionesPage.tsx src/modules/taller/asignaciones/AsignacionesPage.movil.test.tsx
git commit -m "feat(movil): Asignaciones en tarjetas con tecnico a la vista, menu y hoja Filtros"
```

---

### Task 5: Piezas de «Asignar trabajos» y Técnicos de glass a tamaño de dedo (`max-md:`)

Solo clases `max-md:` y un atributo `inputMode`; el escritorio no cambia. Y se saca el detalle de pulido a su propio componente
(mismo DOM) para que el móvil lo pueda pintar solo.

**Files:**
- Modify: `src/modules/taller/asignaciones/modal/CampoEscaneo.tsx`
- Modify: `src/modules/taller/asignaciones/modal/FilaCola.tsx`
- Modify: `src/modules/taller/asignaciones/modal/ListaTecnicos.tsx`
- Modify: `src/modules/taller/asignaciones/modal/DetalleEntrada.tsx`
- Modify: `src/modules/taller/asignaciones/modal/PanelPulido.tsx` (extraer `DetallePulido`)
- Create: `src/modules/taller/asignaciones/modal/DetallePulido.tsx`
- Modify: `src/shared/ui/CampoAutocompletar.tsx`
- Modify: `src/modules/taller/asignaciones/TecnicosGlassDialog.tsx`
- Modify: `src/modules/taller/asignaciones/modal/AsignarTrabajosDialog.tsx` (solo clases de las pestañas y del contenido)
- Test: `src/modules/taller/asignaciones/modal/clasesMovil.test.tsx`

**Interfaces:**
- Produces: `DetallePulido(props: { estado: EstadoModal; dispatch: Dispatch<Accion>; tecnicos: Tecnico[]; carga: FilaCarga[]; clientes: Cliente[]; ultimoItems?: string | null })` —el `<fieldset>` que hoy está dentro de `PanelPulido`, con su `key` y sus `aria-label`, idéntico.

- [ ] **Step 1: Prueba que falla**

`modal/clasesMovil.test.tsx` (comprueba que las clases del móvil están; jsdom no aplica media queries, así que se mira la clase):

```tsx
import { render, screen } from '@testing-library/react'
import { describe, expect, it, vi } from 'vitest'
import { CampoEscaneo } from './CampoEscaneo'
import { ListaTecnicos } from './ListaTecnicos'
import { tecnico } from '../../test/fabrica'

describe('«Asignar trabajos» a tamaño de dedo (clases max-md)', () => {
  it('el campo del IMEI: teclado numérico, 16 px y 44 px en el móvil', () => {
    render(<CampoEscaneo etiqueta="Escanear" onImei={() => true} onPegado={vi.fn()} />)
    const campo = screen.getByPlaceholderText('Escanea o escribe el IMEI (15 dígitos)...')
    expect(campo).toHaveAttribute('inputmode', 'numeric')
    expect(campo).toHaveClass('max-md:text-base', 'max-md:min-h-11')
  })
  it('la lista de técnicos: sin tope de alto en el móvil y filas de 44 px', () => {
    render(<ListaTecnicos tecnicos={[tecnico({ idTec: 1, nombre: 'Técnico A' })]} carga={[]} marcados={[]} ocupados={new Set()} marcarGlass={false} onMarcar={vi.fn()} />)
    const caja = screen.getByText('Técnico A').closest('div.overflow-y-auto')
    expect(caja).toHaveClass('max-md:max-h-none')
    expect(screen.getByText('Técnico A').closest('div.flex.items-center')).toHaveClass('max-md:min-h-11')
  })
})
```

- [ ] **Step 2: Comprobar que falla**

Run: `npx vitest run src/modules/taller/asignaciones/modal/clasesMovil.test.tsx --testTimeout=60000 --maxWorkers=3`
Expected: FAIL.

- [ ] **Step 3: Clases y extracción**

Cambios exactos (añadir al final de cada `className` existente; no quitar nada):
- `CampoEscaneo.tsx`, `<input>`: atributo `inputMode="numeric"`; clases `max-md:min-h-11 max-md:text-base`.
- `FilaCola.tsx`: en el `<div>` de la fila, `max-md:min-h-14`; en el botón ✕, `max-md:flex max-md:size-11 max-md:items-center max-md:justify-center max-md:text-[16px]`.
- `ListaTecnicos.tsx`: en la caja `max-h-[150px] overflow-y-auto …`, `max-md:max-h-none`; en cada fila `flex items-center gap-2 py-[3px]`,
  `max-md:min-h-11`; en la `label`, `max-md:flex-1 max-md:text-[15px] max-md:min-h-11`.
- `DetalleEntrada.tsx`: `textarea` → `max-md:text-base`; las dos `label` de casillas → `max-md:min-h-11 max-md:text-[14px]`;
  `BotonPrimario` de «Asignar →» → `max-md:sticky max-md:bottom-0 max-md:h-12`.
- `CampoAutocompletar.tsx`: el `input` (línea con `rounded-full bg-azul-noche px-3 py-1 text-[12px]`) → `max-md:min-h-11 max-md:text-base`;
  cada opción de la lista (`mx-1.5 cursor-pointer truncate rounded-lg px-3 text-[12px]`) → `max-md:min-h-11 max-md:flex max-md:items-center max-md:text-[15px]`.
- `TecnicosGlassDialog.tsx`: cada `label` de técnico (`flex w-fit items-center gap-2 text-[13px]`) → `max-md:min-h-11 max-md:w-full max-md:text-[15px]`;
  la caja `max-h-[360px]` → `max-md:max-h-none`.
- `AsignarTrabajosDialog.tsx`: `DialogContent` → añadir `max-md:p-3`; el grupo de pestañas `inline-flex` → `max-md:flex max-md:w-full`;
  cada pestaña → `max-md:min-h-11 max-md:flex-1 max-md:justify-center max-md:text-[14px]`.
- `PanelPulido.tsx`: mover el `<fieldset …>…</fieldset>` entero (con `opcionesTec`, `opciones` y `sel` que necesita) a
  `DetallePulido.tsx`, y en `PanelPulido` poner `<DetallePulido estado={estado} dispatch={dispatch} tecnicos={tecnicos} carga={carga} clientes={clientes} ultimoItems={ultimoItems} />`
  en su sitio. `opcionesTec` lo usan los dos: sacarlo a una función `opcionesTecnicoPulido(tecnicos, carga)` exportada desde
  `DetallePulido.tsx` y usarla en ambos. El DOM resultante del escritorio debe ser idéntico.

- [ ] **Step 4: Pasan la nueva y las de siempre**

Run: `npx vitest run src/modules/taller/asignaciones src/shared/ui --testTimeout=60000 --maxWorkers=3`
Expected: PASS (incluidas `PanelPulido.test.tsx`, `DetalleEntrada.test.tsx`, `PanelRico.test.tsx`, `TecnicosGlassDialog.test.tsx`,
`AsignarTrabajosDialog.test.tsx` sin tocarlas). `npx tsc -b` limpio.

- [ ] **Step 5: Prueba visual del escritorio (0 px)**

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.17.1 npx playwright test -c playwright.p5699.config.ts tests/local/escritorio-intacto.spec.ts
```
Expected: 99 passed. Si alguna da diferencia, la clase añadida no es solo `max-md:` o el DOM cambió: corregir, no actualizar referencias.

- [ ] **Step 6: Commit**

```bash
git add src/modules/taller/asignaciones/modal src/shared/ui/CampoAutocompletar.tsx src/modules/taller/asignaciones/TecnicosGlassDialog.tsx
git commit -m "feat(movil): Asignar trabajos y Tecnicos de glass a tamano de dedo (max-md) y detalle de pulido aparte"
```

---

### Task 6: «Asignar trabajos» por pasos en el móvil

**Files:**
- Create: `src/modules/taller/asignaciones/modal/movil/usePasoMovil.ts`
- Create: `src/modules/taller/asignaciones/modal/movil/PanelRicoMovil.tsx`
- Create: `src/modules/taller/asignaciones/modal/movil/PanelPulidoMovil.tsx`
- Modify: `src/modules/taller/asignaciones/modal/AsignarTrabajosDialog.tsx`
- Create: `src/modules/taller/asignaciones/modal/AsignarTrabajosDialog.movil.test.tsx`

**Interfaces:**
- Consumes: `DetallePulido` (Task 5), `DetalleEntrada`, `CampoEscaneo`, `FilaCola`, `MensajeEscaneo`, `filasCola`,
  `imeiEnColaActiva`, `noEstaEnNsys` (`../estado/derivados`), `EstadoModal`, `Accion`, `Entrada` (`../estado/tipos`).
- Produces:
  - `type PasoMovil = { tipo: 'lista' } | { tipo: 'detalle-rico' } | { tipo: 'detalle-pulido'; seq: number }`
  - `usePasoMovil(estado: EstadoModal): { paso: PasoMovil; volver: () => void; abrirRico: () => void; abrirPulido: (seq: number) => void }`

- [ ] **Step 1: Pruebas que fallan**

`AsignarTrabajosDialog.movil.test.tsx`: copiar el `beforeEach` de `AsignarTrabajosDialog.test.tsx` (técnicos «Técnico A» id 3 y
«Técnico G» id 4 glass, carga, clientes vacíos, modelo «14», cliente vacío, predicción, lote) y su función de render, y añadir
`simularMovil()` / `vi.unstubAllGlobals()`:

```tsx
const escribir = async (imei: string) => userEvent.type(screen.getByPlaceholderText('Escanea o escribe el IMEI (15 dígitos)...'), imei)

describe('«Asignar trabajos» en el móvil, por pasos', () => {
  it('meter un IMEI abre su detalle; «← Lista» vuelve; tocar la fila lo reabre', async () => {
    abrir()
    await escribir('111111111111111')
    expect(await screen.findByTestId('imei-en-curso')).toHaveTextContent('111111111111111')
    expect(screen.queryByPlaceholderText('Escanea o escribe el IMEI (15 dígitos)...')).toBeNull()
    await userEvent.click(screen.getByRole('button', { name: '← Lista' }))
    expect(screen.queryByTestId('imei-en-curso')).toBeNull()
    expect(screen.getByText(/Pendiente de asignar \(1\)/)).toBeInTheDocument()
    await userEvent.click(screen.getByText('111111111111111'))
    expect(await screen.findByTestId('imei-en-curso')).toHaveTextContent('111111111111111')
  })

  it('«Asignar →» con otra roja abre la siguiente; sin rojas vuelve a la lista con «Guardar (N)»', async () => {
    abrir()
    // Pegar dos IMEIs (más de 15 cifras) los deja en rojo y abre uno.
    await userEvent.click(screen.getByPlaceholderText('Escanea o escribe el IMEI (15 dígitos)...'))
    await userEvent.paste('111111111111111 222222222222222')
    await userEvent.click(await screen.findByLabelText(/^Técnico A/))
    const primero = screen.getByTestId('imei-en-curso').textContent
    await waitFor(() => expect(screen.getByRole('button', { name: 'Asignar →' })).toBeEnabled())
    await userEvent.click(screen.getByRole('button', { name: 'Asignar →' }))
    await waitFor(() => expect(screen.getByTestId('imei-en-curso').textContent).not.toBe(primero))
    await waitFor(() => expect(screen.getByRole('button', { name: 'Asignar →' })).toBeEnabled())
    await userEvent.click(screen.getByRole('button', { name: 'Asignar →' }))
    expect(await screen.findByRole('button', { name: 'Guardar (2)' })).toBeInTheDocument()
    expect(screen.queryByTestId('imei-en-curso')).toBeNull()
  })

  it('en Pulido, escanear NO abre el detalle; tocar la fila sí', async () => {
    abrir()
    await userEvent.click(screen.getByRole('button', { name: /^Pulido/ }))
    await escribir('333333333333333')
    expect(screen.queryByTestId('imei-pulido')).toBeNull()
    await userEvent.click(screen.getByText('333333333333333'))
    expect(await screen.findByTestId('imei-pulido')).toHaveTextContent('333333333333333')
    await userEvent.click(screen.getByRole('button', { name: '← Lista' }))
    expect(screen.queryByTestId('imei-pulido')).toBeNull()
  })

  it('en el detalle no sale la barra de «Guardar»; en la lista sí', async () => {
    abrir()
    await escribir('111111111111111')
    await screen.findByTestId('imei-en-curso')
    expect(screen.queryByRole('button', { name: /^Guardar \(/ })).toBeNull()
    await userEvent.click(screen.getByRole('button', { name: '← Lista' }))
    expect(screen.getByRole('button', { name: /^Guardar \(/ })).toBeInTheDocument()
  })
})
```

Si pegar con `userEvent.paste` no dispara `PEGAR` (el campo filtra dígitos: «111… 222…» → 30 cifras > 15 → `onPegado`), es lo
esperado; si la prueba del escritorio (`PanelRico.test.tsx`) pega de otra forma, copiar esa forma.

- [ ] **Step 2: Comprobar que fallan**

Run: `npx vitest run src/modules/taller/asignaciones/modal/AsignarTrabajosDialog.movil.test.tsx --testTimeout=60000 --maxWorkers=3`
Expected: FAIL.

- [ ] **Step 3: `usePasoMovil`**

```ts
import { useState } from 'react'
import type { EstadoModal } from '../estado/tipos'

export type PasoMovil = { tipo: 'lista' } | { tipo: 'detalle-rico' } | { tipo: 'detalle-pulido'; seq: number }

/** Qué paso de «Asignar trabajos» se ve en el móvil (spec 2026-12-21). Reparación y Glass: el detalle es el de la entrada «en curso»
 *  del reductor (`estado.actual`), que ya se pone al escanear, al tocar una fila y al asignar (pasa a la siguiente roja o a ninguna);
 *  «← Lista» lo esconde hasta que cambie la entrada en curso. Pulido: escanear no abre nada (se escanea de seguido); el detalle es el
 *  de la fila que se toque. */
export function usePasoMovil(estado: EstadoModal) {
  const [listaPara, setListaPara] = useState<number | null>(null)
  const [pulido, setPulido] = useState<number | null>(null)
  let paso: PasoMovil = { tipo: 'lista' }
  if (estado.pestana === 'PULIDO') {
    if (pulido !== null && estado.pulido.some((f) => f.seq === pulido)) paso = { tipo: 'detalle-pulido', seq: pulido }
  } else if (estado.actual !== null && estado.actual !== listaPara) {
    paso = { tipo: 'detalle-rico' }
  }
  return {
    paso,
    volver: () => { if (estado.pestana === 'PULIDO') setPulido(null); else setListaPara(estado.actual) },
    abrirRico: () => setListaPara(null),
    abrirPulido: (seq: number) => setPulido(seq),
  }
}
```

- [ ] **Step 4: Los dos paneles del móvil**

`movil/PanelRicoMovil.tsx` (lista: campo, mensaje, las dos colas a todo el ancho; detalle: «← Lista» + `DetalleEntrada`):

```tsx
import type { Dispatch } from 'react'
import type { Cliente, FilaCarga, Tecnico } from '@/shared/api/client'
import { CampoEscaneo } from '../CampoEscaneo'
import { DetalleEntrada } from '../DetalleEntrada'
import { FilaCola } from '../FilaCola'
import { MensajeEscaneo } from '../MensajeEscaneo'
import { filasCola, imeiEnColaActiva, noEstaEnNsys } from '../estado/derivados'
import type { Accion, Entrada, EstadoModal } from '../estado/tipos'

type Props = {
  estado: EstadoModal; dispatch: Dispatch<Accion>; tecnicos: Tecnico[]; carga: FilaCarga[]; clientes: Cliente[]; ultimoItems?: string | null
  detalle: boolean; onAbrir: () => void; onVolver: () => void
}

export const CLASE_VOLVER = 'flex h-11 cursor-pointer items-center gap-1 self-start rounded-lg border border-pill-borde bg-superficie px-3.5 text-[14px] font-bold text-azul-medio'

/** Reparación y Glass en el móvil, por pasos (spec 2026-12-21): la lista (escaneo y colas) o el detalle del IMEI en curso. */
export function PanelRicoMovil({ estado, dispatch, tecnicos, carga, clientes, ultimoItems, detalle, onAbrir, onVolver }: Props) {
  if (estado.pestana === 'PULIDO') return null
  if (detalle) {
    return (
      <div className="flex flex-col gap-3">
        <button type="button" onClick={onVolver} className={CLASE_VOLVER}>← Lista</button>
        <DetalleEntrada estado={estado} dispatch={dispatch} tecnicos={tecnicos} carga={carga} clientes={clientes} ultimoItems={ultimoItems} />
      </div>
    )
  }
  const { rojas, verdes } = filasCola(estado, estado.pestana)
  const nombres = (e: Entrada) => tecnicos.filter((t) => e.tecnicos.includes(t.idTec)).map((t) => t.nombre).join(', ')
  const fila = (e: Entrada) => (
    <FilaCola key={e.seq} e={e} nombresTecnicos={nombres(e)} seleccionada={false} noEstaEnNsys={noEstaEnNsys(estado, e.imei)} ultimoItems={ultimoItems}
      onCargar={() => { onAbrir(); dispatch({ tipo: 'CARGAR', seq: e.seq }) }} onQuitar={() => dispatch({ tipo: 'QUITAR', seq: e.seq })} />
  )
  return (
    <div className="flex flex-col gap-3">
      <CampoEscaneo etiqueta="Escanear IMEI → pendiente de asignar" autoFocus
        onTeclear={() => dispatch({ tipo: 'LIMPIAR_MENSAJE', panel: 'rico' })}
        onImei={(imei) => { const repetido = imeiEnColaActiva(estado, imei); dispatch({ tipo: 'ESCANEAR', imei }); return !repetido }}
        onPegado={(texto) => dispatch({ tipo: 'PEGAR', texto })} />
      <MensajeEscaneo mensaje={estado.mensajeScan} />
      <section aria-label="Pendiente de asignar" className="flex flex-col gap-1.5">
        <span className="text-[13px] font-bold text-cola-roja">{`Pendiente de asignar (${rojas.length})`}</span>
        <div className="min-h-[34px] rounded-md border border-cola-roja-brd bg-white">{rojas.map(fila)}</div>
      </section>
      <section aria-label="Asignados sin guardar" className="flex flex-col gap-1.5">
        <span className="text-[13px] font-bold text-recibido-text">{`Asignados (${verdes.length}) · sin guardar`}</span>
        <div className="min-h-[34px] rounded-md border border-cola-verde-brd bg-white">{verdes.map(fila)}</div>
      </section>
    </div>
  )
}
```

Mirar `PanelRico.tsx` para los props exactos de `CampoEscaneo`/`FilaCola` y copiar lo mismo (este código los calca). Si
`ESCANEAR` deja `actual` en el nuevo, el hook abre su detalle solo; tocar una fila llama a `onAbrir()` (borra el «← Lista» anterior)
y luego `CARGAR`.

`movil/PanelPulidoMovil.tsx`:

```tsx
import type { Dispatch } from 'react'
import type { Cliente, FilaCarga, Tecnico } from '@/shared/api/client'
import { ComboNavy } from '@/shared/ui/ComboNavy'
import { CampoEscaneo } from '../CampoEscaneo'
import { DetallePulido, opcionesTecnicoPulido } from '../DetallePulido'
import { MensajeEscaneo } from '../MensajeEscaneo'
import { MarcaNoNsys } from '../MarcaNoNsys'
import { noEstaEnNsys } from '../estado/derivados'
import type { Accion, EstadoModal } from '../estado/tipos'
import { CLASE_VOLVER } from './PanelRicoMovil'

type Props = {
  estado: EstadoModal; dispatch: Dispatch<Accion>; tecnicos: Tecnico[]; carga: FilaCarga[]; clientes: Cliente[]; ultimoItems?: string | null
  detalle: number | null; onAbrir: (seq: number) => void; onVolver: () => void
}

/** Pulido en el móvil (spec 2026-12-21): técnico de arriba, escaneo de seguido y la lista; tocar una fila abre su detalle. */
export function PanelPulidoMovil({ estado, dispatch, tecnicos, carga, clientes, ultimoItems, detalle, onAbrir, onVolver }: Props) {
  if (detalle !== null) {
    return (
      <div className="flex flex-col gap-3">
        <button type="button" onClick={onVolver} className={CLASE_VOLVER}>← Lista</button>
        <DetallePulido estado={estado} dispatch={dispatch} tecnicos={tecnicos} carga={carga} clientes={clientes} ultimoItems={ultimoItems} />
      </div>
    )
  }
  const nombreTec = (id: number | null) => tecnicos.find((t) => t.idTec === id)?.nombre
  const nombreCli = (sinCliente: boolean, idCli: number | null) => (sinCliente ? 'sin cliente' : clientes.find((c) => c.idCli === idCli)?.nombre ?? '—')
  return (
    <div className="flex flex-col gap-3">
      <span className="text-[13px] font-bold text-azul-gris">Técnico (se aplica a los IMEIs que escanees)</span>
      <ComboNavy aria-label="Técnico para los IMEIs que escanees" valor={estado.tecPulidoArriba == null ? null : String(estado.tecPulidoArriba)}
        opciones={opcionesTecnicoPulido(tecnicos, carga)} onChange={(v) => dispatch({ tipo: 'PULIDO_TEC_ARRIBA', idTec: Number(v) })} textoVacio="" ancho="full" grande />
      <CampoEscaneo etiqueta="Escanear IMEI → pulido"
        onTeclear={() => dispatch({ tipo: 'LIMPIAR_MENSAJE', panel: 'pulido' })}
        onImei={(imei) => { const repetido = estado.pulido.some((f) => f.imei === imei); dispatch({ tipo: 'PULIDO_ESCANEAR', imei }); return !repetido }}
        onPegado={(texto) => dispatch({ tipo: 'PULIDO_PEGAR', texto })} />
      <MensajeEscaneo mensaje={estado.mensajePulido} />
      <span className="text-[13px] font-bold text-recibido-text">{estado.pulido.length === 0 ? 'Nada añadido aún' : `${estado.pulido.length} en pulido`}</span>
      <div className="rounded-md border border-cola-verde-brd bg-white">
        {estado.pulido.map((f) => (
          <div key={f.seq} onClick={() => { onAbrir(f.seq); dispatch({ tipo: 'PULIDO_SELECCIONAR', seq: f.seq }) }}
            className="flex min-h-14 cursor-pointer items-center gap-2 border-b border-pill-buscando-bg p-2">
            <div className="flex min-w-0 flex-1 flex-col gap-px">
              <span className="font-mono text-[14px] font-bold text-azul-medio">{f.imei}</span>
              <span className={f.idTec == null ? 'text-[12px] font-bold text-cola-roja' : 'text-[12px] text-azul-gris'}>
                {`${f.idTec == null ? '(sin técnico)' : nombreTec(f.idTec)} · ${nombreCli(f.sinCliente, f.idCli)}`}
              </span>
              {noEstaEnNsys(estado, f.imei) && <MarcaNoNsys ultimoItems={ultimoItems} />}
            </div>
            <button type="button" aria-label={`Quitar ${f.imei}`} className="flex size-11 items-center justify-center text-[16px] text-cola-quitar"
              onClick={(ev) => { ev.stopPropagation(); dispatch({ tipo: 'PULIDO_QUITAR', seq: f.seq }) }}>✕</button>
          </div>
        ))}
      </div>
    </div>
  )
}
```

En `DetallePulido.tsx` (Task 5), el `ComboNavy` del técnico pasa a `grande={movil}` con `const movil = useEsMovil()` dentro del
componente: en el escritorio `movil` es `false` y no cambia nada; en el móvil el desplegable mide 44 px.

- [ ] **Step 5: Cablear en `AsignarTrabajosDialog`**

1. `const movil = useEsMovil()` y `const pasos = usePasoMovil(estado)`.
2. Donde hoy pinta `{estado.pestana === 'PULIDO' ? <PanelPulido {...panel} /> : <PanelRico {...panel} />}`:

```tsx
          {movil ? (
            estado.pestana === 'PULIDO'
              ? <PanelPulidoMovil {...panel} detalle={pasos.paso.tipo === 'detalle-pulido' ? pasos.paso.seq : null} onAbrir={pasos.abrirPulido} onVolver={pasos.volver} />
              : <PanelRicoMovil {...panel} detalle={pasos.paso.tipo === 'detalle-rico'} onAbrir={pasos.abrirRico} onVolver={pasos.volver} />
          ) : estado.pestana === 'PULIDO' ? <PanelPulido {...panel} /> : <PanelRico {...panel} />}
```
3. La barra de abajo (`<div className="flex items-center gap-3 border-t …">` con el resumen y «Guardar (N)»): en el móvil solo en la
   lista y fija abajo. Envolver: `{(!movil || pasos.paso.tipo === 'lista') && (<div className="… lo de ahora … max-md:sticky max-md:bottom-0 max-md:-mx-3 max-md:bg-fondo-vista max-md:px-3 max-md:pb-3">…</div>)}`;
   y al botón «Guardar» añadirle `max-md:h-12`.
4. El gesto de atrás en el detalle vuelve a la lista (no pregunta «Descartar»): `GuardiaAtras` entrega el bloqueo; si se está en un
   detalle del móvil, se resetea y se vuelve:

```tsx
  const enDetalleMovil = movil && pasos.paso.tipo !== 'lista'
  useEffect(() => {
    if (bloqueo?.state === 'blocked' && enDetalleMovil) { bloqueo.reset(); pasos.volver() }
  }, [bloqueo, enDetalleMovil, pasos])
  const atrasBloqueado = bloqueo?.state === 'blocked' && !enDetalleMovil
```
   (sustituye la `const atrasBloqueado` de ahora; `pasos.volver` cambia en cada render: si el linter de efectos se queja, sacar
   `volver` con `useCallback` dentro del hook usando `estado.pestana` y `estado.actual` como dependencias).

- [ ] **Step 6: Pasan la nueva y las de siempre**

Run: `npx vitest run src/modules/taller/asignaciones --testTimeout=60000 --maxWorkers=3`
Expected: PASS todo. `npx tsc -b` limpio. Escritorio:
`ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.17.1 npx playwright test -c playwright.p5699.config.ts tests/local/escritorio-intacto.spec.ts` → 99 passed.

- [ ] **Step 7: Commit**

```bash
git add src/modules/taller/asignaciones/modal
git commit -m "feat(movil): Asignar trabajos por pasos en el movil (lista, detalle, siguiente roja; pulido de seguido)"
```

---

### Task 7: Playwright del móvil (390×844) con la API falsa

**Files:**
- Create: `tests/local/movil-asignaciones.spec.ts`

- [ ] **Step 1: Escribir las pruebas**

```ts
import { expect, test } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'
import { ASIGNACIONES_FALSAS, IMEIS_NUEVOS } from './asignacionesFalsas'

// Asignaciones en el móvil (spec 2026-12-21), Chromium 390×844 táctil, API falsa. Solo local.
test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })

const sobra = (page: import('@playwright/test').Page) => page.locator('main').evaluate((m) => m.scrollWidth - m.clientWidth)
const campo = (page: import('@playwright/test').Page) => page.getByPlaceholder('Escanea o escribe el IMEI (15 dígitos)...')

test.beforeEach(async ({ page }) => {
  await prepararApiFalsa(page, { sesion: 'super', asignaciones: ASIGNACIONES_FALSAS })
  await page.goto('/reparaciones/asignaciones')
  await esperarCarga(page)
})

test('tarjetas en el orden de la tabla, sin tabla y sin nada de lado', async ({ page }) => {
  await expect(page.getByRole('table')).toHaveCount(0)
  await expect(page.getByRole('article')).toHaveCount(5)
  await expect(page.getByRole('article').first()).toHaveAccessibleName('Asignación A20261214_31') // la urgente, primero
  expect(await sobra(page)).toBe(0)
})

test('reasignar con la hoja de técnicos y deshacer', async ({ page }) => {
  await page.getByRole('button', { name: 'Técnico de A20261214_27: Técnico B' }).tap()
  await page.getByRole('button', { name: /Técnico C/ }).tap()
  await expect(page.getByText('A20261214_27 reasignada a Técnico C')).toBeVisible()
  await expect(page.getByRole('button', { name: 'Técnico de A20261214_27: Técnico C' })).toBeVisible()
  await page.getByRole('button', { name: 'Deshacer' }).tap()
  await expect(page.getByRole('button', { name: 'Técnico de A20261214_27: Técnico B' })).toBeVisible()
})

test('«⋯» de una reparación y de un pulido', async ({ page }) => {
  await page.getByRole('article', { name: 'Asignación A20261214_27' }).getByRole('button', { name: 'Más acciones' }).tap()
  for (const n of ['Cambiar a glass', 'Editar comentario', 'Editar cliente', 'Marcar urgente', 'Marcar chasis', 'Copiar IMEI', 'Borrar asignación'])
    await expect(page.getByRole('button', { name: n })).toBeVisible()
  await page.getByRole('button', { name: 'Cancelar' }).tap()
  await page.getByRole('article', { name: 'Asignación AP20261214_3' }).getByRole('button', { name: 'Más acciones' }).tap()
  await expect(page.getByRole('button', { name: 'Editar modelo' })).toBeVisible()
  await expect(page.getByRole('button', { name: 'Marcar urgente' })).toHaveCount(0)
})

test('Filtros: Glass deja una tarjeta y el botón cuenta 1', async ({ page }) => {
  await page.getByRole('button', { name: 'Filtros' }).tap()
  await page.getByRole('button', { name: 'Glass' }).tap()
  await page.getByRole('button', { name: 'Ver 1 asignación' }).tap()
  await expect(page.getByRole('article')).toHaveCount(1)
  await expect(page.getByRole('button', { name: 'Filtros (1)' })).toBeVisible()
})

test('Asignar trabajos por pasos: dos IMEIs y el lote que se envía', async ({ page }) => {
  await page.getByRole('button', { name: 'Asignar', exact: true }).tap()
  const c = campo(page)
  await expect(c).toHaveAttribute('inputmode', 'numeric')
  expect(await c.evaluate((e) => getComputedStyle(e).fontSize)).toBe('16px')
  await c.fill(IMEIS_NUEVOS[0])
  await expect(page.getByTestId('imei-en-curso')).toHaveText(IMEIS_NUEVOS[0])
  await page.getByLabel(/^Técnico A/).check()
  await page.getByRole('button', { name: 'Asignar →' }).tap()
  await expect(campo(page)).toBeVisible() // sin rojas: de vuelta a la lista
  await campo(page).fill(IMEIS_NUEVOS[1])
  await expect(page.getByTestId('imei-en-curso')).toHaveText(IMEIS_NUEVOS[1])
  await page.getByRole('button', { name: 'Asignar →' }).tap() // Técnico A se mantiene
  const lote = page.waitForRequest('**/api/asignaciones/lote')
  await page.getByRole('button', { name: 'Guardar (2)' }).tap()
  const cuerpo = (await lote).postDataJSON()
  expect(JSON.stringify(cuerpo)).toContain(IMEIS_NUEVOS[0])
  expect(JSON.stringify(cuerpo)).toContain(IMEIS_NUEVOS[1])
  expect(await sobra(page)).toBe(0)
})

test('Pulido: escanear no abre el detalle; tocar la fila sí; atrás vuelve a la lista', async ({ page }) => {
  await page.getByRole('button', { name: 'Asignar', exact: true }).tap()
  await page.getByRole('button', { name: /^Pulido/ }).tap()
  await campo(page).fill(IMEIS_NUEVOS[2])
  await expect(page.getByTestId('imei-pulido')).toHaveCount(0)
  await page.getByText(IMEIS_NUEVOS[2]).tap()
  await expect(page.getByTestId('imei-pulido')).toHaveText(IMEIS_NUEVOS[2])
  await page.goBack()
  await expect(page.getByTestId('imei-pulido')).toHaveCount(0)
  await expect(page.getByRole('alertdialog')).toHaveCount(0) // no pregunta «Descartar»
})

test('Técnicos de glass: filas de 44 px', async ({ page }) => {
  await page.getByRole('button', { name: 'Técnicos de glass' }).tap()
  const fila = page.getByRole('dialog', { name: 'Técnicos de glass' }).getByText('Técnico D').locator('xpath=ancestor::label[1]')
  expect(Math.round((await fila.boundingBox())!.height)).toBeGreaterThanOrEqual(44)
})
```

Ajustar selectores al DOM real si hace falta (sin cambiar `src/` salvo bug real; si hay un bug real, arreglarlo con su prueba de
Vitest y anotarlo en el informe).

- [ ] **Step 2: Correr**

```bash
npx playwright test -c playwright.p5699.config.ts tests/local/movil-asignaciones.spec.ts tests/local/movil-base.spec.ts tests/local/movil-pendientes.spec.ts tests/local/movil-mejoras.spec.ts
```
Expected: todo PASS.

- [ ] **Step 3: Escritorio a 0 px, `tsc`, lint y Vitest de todo**

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.17.1 npx playwright test -c playwright.p5699.config.ts tests/local/escritorio-intacto.spec.ts
npx tsc -b
npx eslint src tests --max-warnings=50
npx vitest run --testTimeout=60000 --maxWorkers=3
```
Expected: 99 passed; tsc 0; lint sin errores (los avisos de antes, iguales); Vitest todo PASS salvo el fallo ya conocido de
`PedidosFiltros.test.tsx` («con menos de 2 caracteres no hay búsqueda aunque pase la espera»), que ya falla en `main`.

- [ ] **Step 4: Commit**

```bash
git add tests/local/movil-asignaciones.spec.ts
git commit -m "test(movil): Asignaciones en el movil con la API falsa (tarjetas, tecnico, menu, filtros, asignar por pasos, pulido, glass)"
```

---

### Después de las tareas (controlador, no subagentes)

- Revisión final de toda la rama.
- Número de versión con Imad → `package.json`/`package-lock.json` y `CHANGELOG.md` en un commit aparte.
- `docs/modulos/web-en-el-movil.md` (raíz, rama `docs_movil_asignaciones`): fila de Asignaciones en «Pantallas adaptadas»,
  decisión «Asignar trabajos por pasos» y que la fase 1 queda completa.
- Preprod (guion en Apuntes) y producción, con el OK de Imad en cada paso.
