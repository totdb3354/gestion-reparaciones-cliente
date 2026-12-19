# Móvil, fase 1 (1.9.0): Pendientes de los técnicos — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** en el móvil (< 768 px), las tres pestañas de Pendientes (Reparaciones, Glass, Pulidos) se ven en tarjetas, con «Añadir reparación» a un toque, el resto de acciones en una hoja «⋯» y, en Pulidos, casillas y una barra «Completar seleccionados»; el escritorio no cambia un píxel.

**Architecture:** un hook `useEsMovil()` decide en cada página si se pinta la tabla (escritorio, sin tocar) o la lista de tarjetas (móvil). Las opciones de acción salen de una función común `opcionesPendiente` que usan el menú de clic derecho y la hoja. La hoja (`HojaAcciones`) es un componente común reutilizable. Los retoques de cabecera y filtros van con clases `max-md:`.

**Tech Stack:** React 19, Tailwind 4, Radix (`radix-ui`), react-router 7, TanStack Query/Table, Vitest + Testing Library + MSW, Playwright local con API falsa.

**Spec:** `docs/superpowers/specs/2026-12-15-movil-pendientes-design.md` (raíz). Prototipo: `docs/superpowers/specs/assets/2026-12-15-movil-pendientes-prototipo.html` (opción B).

## Global Constraints

- Frontera: **768 px** (`CONSULTA_MOVIL = '(width < 48rem)'` de `src/shared/lib/movil.ts`). En el móvil, tarjetas; en el escritorio, la tabla de siempre. Se pinta **una de las dos** (no las dos con una escondida por CSS).
- **El escritorio no cambia ni un píxel ni de comportamiento.** Las clases nuevas solo con `max-md:`; las existentes no se quitan ni se cambian. Los componentes compartidos que se toquen (`TogglePill`, `FiltroImei`, `BadgesEstadoPendiente`, `MenuPendiente`) siguen dando exactamente lo mismo en el escritorio.
- Prueba visual de escritorio: **0 píxeles** (`maxDiffPixels: 0`) a 1280, 1366 y 1920; referencia nueva sacada de la `v1.6.0` (el primer commit de la rama, que no toca la web) en `C:/Users/dev/Documents/capturas-escritorio/v1.6.0`, **fuera del repo**. Nunca `--update-snapshots` después de la Task 1.
- Las pruebas unitarias de escritorio que ya existen **no se cambian** (en jsdom no hay `matchMedia`: cuenta como escritorio).
- Textos de la interfaz exactos: «Añadir reparación», «Añadir glass», «Más acciones» (aria-label del «⋯»), «Copiar IMEI», «Borrar asignación», «Cancelar», «Completar seleccionados» (con « (n)» si hay marcados), «Seleccionar todo», «IMEI {imei} copiado».
- Datos de prueba inventados. Repos públicos: nada privado.
- Versión **1.9.0**, solo web. Commits sin `Co-Authored-By`. Rama `dev_movil_pendientes` en la web. No merge, push ni tag sin confirmación.
- Comandos de la web desde el worktree `C:/Users/dev/Documents/wt/web-movil-pendientes`. Bash (Git Bash). Antes de cada pasada de Playwright, nada escuchando en el 5199 (`netstat -ano | grep 5199`). Con la CPU cargada, `npx vitest run` puede dar falsos fallos por tiempo: repetir con `--testTimeout=30000`.
- Línea base de la suite: lint 0 errores / 7 avisos; Vitest con un único fallo preexistente (`PedidosFiltros` «con menos de 2 caracteres…»).

## Ficheros

| Fichero | Qué hace |
|---|---|
| `tests/local/apiFalsa.ts` | Opciones nuevas `sesion` y `pendientes` |
| `tests/local/pendientesFalsos.ts` (nuevo) | Pendientes inventados (Reparaciones, Glass, Pulidos) |
| `tests/local/escritorio-intacto.spec.ts` | + Pendientes con filas (4 capturas por ancho) |
| `src/shared/lib/movil.ts` | + `useEsMovil()` |
| `src/shared/lib/movil.test.ts` (nuevo) | Pruebas del hook |
| `src/test/movil.ts` (nuevo) | `simularMovil()` para las pruebas unitarias |
| `src/modules/taller/lib/opcionesPendiente.ts` (+ `.test.ts`) | Opciones comunes del clic derecho y de la hoja |
| `src/modules/taller/pendientes/MenuPendiente.tsx` | Usa `opcionesPendiente` (mismo resultado) |
| `src/shared/ui/HojaAcciones.tsx` (+ `.test.tsx`) | Hoja de acciones desde abajo |
| `src/modules/taller/pendientes/BotonAnadir.tsx` (nuevo) | Sale de `PendientesPage.tsx`; acepta `className` |
| `src/modules/taller/pendientes/PartesTarjeta.tsx` (nuevo) | Cabecera, IMEI y datos comunes de las tarjetas |
| `src/modules/taller/pendientes/TarjetaPendiente.tsx`, `TarjetaPulido.tsx` (+ tests) | Las tarjetas |
| `src/modules/taller/componentes/BadgesEstadoPendiente.tsx` | Acepta `className` |
| `src/shared/ui/TogglePill.tsx`, `src/shared/ui/FiltroImei.tsx` | Clases `max-md:` |
| `src/modules/taller/pendientes/PendientesPage.tsx`, `PulidosPendientesPage.tsx` | Vista móvil |
| `tests/local/movil-pendientes.spec.ts` (nuevo) | Pruebas del móvil |
| `package.json`, `package-lock.json`, `CHANGELOG.md` | 1.9.0 |
| Raíz: `docs/modulos/web-en-el-movil.md` | Pendientes en «Pantallas adaptadas» |

---

### Task 0: Worktree y rama

**Files:** ninguno.

- [ ] **Step 1: Worktree de la web desde `main` (`v1.6.0`)**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch origin
git worktree add -b dev_movil_pendientes ../../wt/web-movil-pendientes origin/main
cd ../../wt/web-movil-pendientes && npm ci
```

Expected: `git log --oneline -1` empieza por `01b60aa` (o el `main` del día si otra sesión ha mergeado; si no es `01b60aa`, anotarlo: la referencia visual sale de este commit).

- [ ] **Step 2: Línea base**

Run: `npm run check`
Expected: lint 0 errores / 7 avisos; typecheck OK; Vitest con el único fallo de `PedidosFiltros`. Apuntar el número de tests.

- [ ] **Step 3: Registro**

En `C:/Users/dev/Documents/Apuntes/versiones.md`, línea 1.9.0: «**En rama** (worktree `wt/web-movil-pendientes`)».

---

### Task 1: API falsa con técnico y pendientes, y referencia visual desde la 1.6.0

**No cambia nada de la web.** Prepara los datos y saca la referencia del escritorio con el código de `v1.6.0`.

**Files:**
- Modify: `tests/local/apiFalsa.ts`
- Create: `tests/local/pendientesFalsos.ts`
- Modify: `tests/local/escritorio-intacto.spec.ts`

**Interfaces:**
- Produces: `prepararApiFalsa(page, { panel?, plegada?, nsys?, sesion?: 'admin' | 'tecnico' | 'super', pendientes?: PendientesFalsos })` (lo de antes sigue igual por defecto); `type PendientesFalsos = { reparaciones?: unknown[]; glass?: unknown[]; pulidos?: unknown[] }`; `PENDIENTES` en `tests/local/pendientesFalsos.ts`. Las usan la Task 6 y la 7.

- [ ] **Step 1: Pendientes inventados** — crear `tests/local/pendientesFalsos.ts`:

```ts
import { glass, normal, resumen } from '../../src/modules/taller/test/fabrica'

// Pendientes inventados para las pruebas locales (escritorio y móvil). IMEIs sintéticos «3500…», nombres genéricos.
export const PENDIENTES = {
  reparaciones: [
    resumen({ idRep: 'A20261214_31', imei: '350000000000017', modelo: '13', cliente: 'CLIENTE DEMO', nombreTecnicoAsigna: 'Logística 1', urgente: true, esSolicitud: 1, tiposSolicitud: 'Pantalla', comentarioAsignacion: 'No enciende tras caída', fechaAsig: '2026-12-14T09:42:00' }),
    resumen({ idRep: 'A20261214_27', imei: '350000000000025', modelo: '14', cliente: null, nombreTecnicoAsigna: 'Logística 2', fechaAsig: '2026-12-14T08:15:00' }),
    resumen({ idRep: 'A20261213_112', imei: '350000000000033', modelo: '12', cliente: 'OTRO CLIENTE', nombreTecnicoAsigna: 'Logística 1', esIncidencia: true, comentarioAsignacion: 'Revisar también el altavoz', fechaAsig: '2026-12-13T17:20:00' }),
    { ...normal(true, null), idRep: 'A20261213_95', imei: '350000000000041', modelo: '15', porCerrar: true, nombreTecnicoAsigna: 'Logística 2', fechaAsig: '2026-12-13T11:05:00' },
  ],
  glass: [
    { ...glass(null), idRep: 'AG20261214_8', imei: '350000000000058', modelo: '13mini', nombreTecnicoAsigna: 'Logística 1', fechaAsig: '2026-12-14T10:02:00' },
    { ...glass('2026-12-13T16:40:00'), idRep: 'AG20261213_41', imei: '350000000000066', modelo: '14pro', comentarioAsignacion: 'Marco rayado', nombreTecnicoAsigna: 'Logística 2', fechaAsig: '2026-12-13T15:40:00' },
  ],
  pulidos: [
    resumen({ idRep: 'AP20261214_3', imei: '350000000000074', modelo: '12pro', cliente: null, nombreTecnicoAsigna: 'Logística 1', fechaAsig: '2026-12-14T07:30:00' }),
    resumen({ idRep: 'AP20261214_2', imei: '350000000000082', modelo: '13', cliente: null, nombreTecnicoAsigna: 'Logística 1', fechaAsig: '2026-12-14T07:29:00' }),
    resumen({ idRep: 'AP20261213_19', imei: '350000000000090', modelo: '11', cliente: null, nombreTecnicoAsigna: 'Logística 2', comentarioAsignacion: 'Solo la tapa', fechaAsig: '2026-12-13T18:11:00' }),
  ],
}
```

(`fabrica.ts` solo importa tipos con `import type`, así que Playwright lo puede cargar por ruta relativa. Si no lo carga, copiar en este fichero la función `resumen` con sus valores por defecto y explicarlo en el informe.)

- [ ] **Step 2: Opciones `sesion` y `pendientes` en `tests/local/apiFalsa.ts`**

Añadir, encima de `prepararApiFalsa`:

```ts
export type PendientesFalsos = { reparaciones?: unknown[]; glass?: unknown[]; pulidos?: unknown[] }

const SESIONES = {
  admin: { idUsu: 1, nombreUsuario: 'admin', rol: 'ADMIN', idTec: null, token: 'jwt-admin', passwordTemporal: false },
  tecnico: { idUsu: 8, nombreUsuario: 'tecnico_demo', rol: 'TECNICO', idTec: 4, token: 'jwt-tec', passwordTemporal: false },
  super: { idUsu: 7, nombreUsuario: 'super_demo', rol: 'SUPERTECNICO', idTec: 3, token: 'jwt-super', passwordTemporal: false },
} as const

const LISTA_PENDIENTES: Record<string, keyof PendientesFalsos> = {
  '/api/reparaciones/asignaciones': 'reparaciones',
  '/api/glass/asignaciones': 'glass',
  '/api/pulidos/asignaciones': 'pulidos',
}
```

Cambiar la firma y el cuerpo de `prepararApiFalsa` así (lo que no se menciona, igual):

```ts
export async function prepararApiFalsa(
  page: Page,
  opciones: { panel?: 'abierto' | 'minimizado' | 'cerrado'; plegada?: boolean; nsys?: 'OK' | 'SIN_DATOS'; sesion?: keyof typeof SESIONES; pendientes?: PendientesFalsos } = {},
) {
  const { panel = 'cerrado', plegada = false, nsys = 'OK', sesion = 'admin', pendientes } = opciones
  await page.clock.setFixedTime(HORA_FIJA)
  await page.addInitScript(([panel, plegada, datosSesion]) => {
    localStorage.setItem('fsgr.sesion', JSON.stringify(datosSesion))
    localStorage.setItem('fsgr.latido', String(Date.now()))
    localStorage.setItem('panelCarga', JSON.stringify({ estado: panel }))
    localStorage.setItem('columnaLateral.plegada', plegada ? 'si' : 'no')
  }, [panel, plegada, SESIONES[sesion]] as const)
  await page.route((u) => u.pathname.startsWith('/api/'), (route) => {
    const url = new URL(route.request().url())
    const ruta = url.pathname
    // Las listas de Pendientes: el técnico las pide sin `?tecnico=`; el supertécnico, con su `?tecnico=`. Sin `?tecnico=`, para el
    // supertécnico son las del armazón (badges del menú), que siguen vacías.
    const lista = LISTA_PENDIENTES[ruta]
    if (pendientes && lista && (sesion === 'tecnico' || url.searchParams.has('tecnico'))) return route.fulfill({ json: pendientes[lista] ?? [] })
    if (pendientes && ruta === '/api/reparaciones/pendientes/contadores')
      return route.fulfill({ json: { reparaciones: pendientes.reparaciones?.length ?? 0, glass: pendientes.glass?.length ?? 0, pulidos: pendientes.pulidos?.length ?? 0 } })
    if (ruta === '/api/reparaciones/carga-tecnicos') return route.fulfill({ json: CARGA })
    if (ruta === '/api/stock-telefonos/estado' && nsys === 'SIN_DATOS') return route.fulfill({ json: { ultimaExportacion: null, nivel: 'SIN_DATOS', ultimoFallo: null, motivoFallo: null } })
    if (Object.hasOwn(DEL_ARMAZON, ruta)) return route.fulfill({ json: DEL_ARMAZON[ruta] })
    return route.fulfill({ status: 404, json: {} })
  })
}
```

- [ ] **Step 3: Pendientes en la prueba visual** — en `tests/local/escritorio-intacto.spec.ts`, añadir `import { PENDIENTES } from './pendientesFalsos'` y, dentro del `test.describe` de cada ancho, detrás del test «panel de notificaciones»:

```ts
    for (const [ruta, captura] of [
      ['/reparaciones/pendientes', 'pendientes-reparaciones'],
      ['/reparaciones/pendientes/glass', 'pendientes-glass'],
      ['/reparaciones/pendientes/pulidos', 'pendientes-pulidos'],
    ] as const) {
      test(`${ruta} con filas (técnico)`, async ({ page }) => {
        await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES })
        await page.goto(ruta)
        await expect(page.getByRole('row').nth(1)).toBeVisible()
        await comparar(page, `${captura}-${ancho}.png`)
      })
    }

    test('/reparaciones/pendientes con filas (supertécnico: papelera)', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'super', pendientes: PENDIENTES })
      await page.goto('/reparaciones/pendientes')
      await expect(page.getByRole('row').nth(1)).toBeVisible()
      await comparar(page, `pendientes-super-${ancho}.png`)
    })
```

- [ ] **Step 4: Referencia desde `v1.6.0` (este worktree aún no toca la web)**

```bash
mkdir -p /c/Users/dev/Documents/capturas-escritorio/v1.6.0
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.6.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
```

Expected: **57 passed** (19 por ancho), 57 PNG. Abrir con Read `pendientes-reparaciones-1366.png`, `pendientes-glass-1366.png`, `pendientes-pulidos-1366.png`, `pendientes-super-1366.png` y `stock-1366.png`: tablas **con filas**, sin diálogo «Error» ni capa de carga. Si alguna sale vacía o con error, arreglar la API falsa y repetir.

- [ ] **Step 5: Estable** — repetir sin `--update-snapshots`. Expected: 57 passed. Y `npx playwright test -c playwright.local.config.ts movil-base`: todo verde (la API falsa por defecto no ha cambiado).

- [ ] **Step 6: Commit**

```bash
git add tests/local/apiFalsa.ts tests/local/pendientesFalsos.ts tests/local/escritorio-intacto.spec.ts
git commit -m "test(movil): API falsa con técnico y pendientes; Pendientes con filas en la prueba visual de escritorio"
```

---

### Task 2: `useEsMovil()`

**Files:**
- Modify: `src/shared/lib/movil.ts`
- Create: `src/shared/lib/movil.test.ts`, `src/test/movil.ts`

**Interfaces:**
- Produces: `useEsMovil(): boolean` (en `@/shared/lib/movil`); `simularMovil(movil?: boolean): { cambiar(movil: boolean): void }` (en `@/test/movil`), que pone un `matchMedia` falso con `vi.stubGlobal` (el test llama a `vi.unstubAllGlobals()` en `afterEach`).

- [ ] **Step 1: Ayuda para las pruebas** — `src/test/movil.ts`:

```ts
import { vi } from 'vitest'
import { CONSULTA_MOVIL } from '@/shared/lib/movil'

/** `matchMedia` falso para probar la vista móvil en jsdom (que no lo tiene): la consulta del móvil da `movil`; cualquier otra,
 *  `false`. `cambiar` simula girar el móvil o cambiar el ancho (avisa a los oyentes de `change`). Deshacer con
 *  `vi.unstubAllGlobals()` en `afterEach`. */
export function simularMovil(movil = true) {
  let actual = movil
  const oyentes = new Set<() => void>()
  vi.stubGlobal('matchMedia', (q: string) => ({
    get matches() { return q === CONSULTA_MOVIL && actual },
    media: q,
    onchange: null,
    addEventListener: (_: string, f: () => void) => oyentes.add(f),
    removeEventListener: (_: string, f: () => void) => oyentes.delete(f),
    addListener() {}, removeListener() {}, dispatchEvent: () => false,
  }))
  return { cambiar(m: boolean) { actual = m; oyentes.forEach((f) => f()) } }
}
```

- [ ] **Step 2: Prueba que falla** — `src/shared/lib/movil.test.ts`:

```ts
import { act, renderHook } from '@testing-library/react'
import { afterEach, describe, expect, it, vi } from 'vitest'
import { simularMovil } from '@/test/movil'
import { useEsMovil } from './movil'

afterEach(() => vi.unstubAllGlobals())

describe('useEsMovil', () => {
  it('sin matchMedia (jsdom) es escritorio', () => {
    expect(renderHook(() => useEsMovil()).result.current).toBe(false)
  })
  it('sigue a la consulta del móvil y cambia al cambiar el ancho', () => {
    const pantalla = simularMovil(true)
    const { result } = renderHook(() => useEsMovil())
    expect(result.current).toBe(true)
    act(() => pantalla.cambiar(false))
    expect(result.current).toBe(false)
  })
})
```

Run: `npx vitest run src/shared/lib/movil.test.ts` → FAIL (`useEsMovil` no existe).

- [ ] **Step 3: El hook** — al final de `src/shared/lib/movil.ts` (y `import { useSyncExternalStore } from 'react'` arriba):

```ts
function suscribir(aviso: () => void): () => void {
  if (typeof window === 'undefined' || typeof window.matchMedia !== 'function') return () => {}
  const consulta = window.matchMedia(CONSULTA_MOVIL)
  consulta.addEventListener('change', aviso)
  return () => consulta.removeEventListener('change', aviso)
}

/** ¿Vista móvil? (1.9.0) Como `esMovil()`, pero se vuelve a pintar al cambiar el ancho (girar el móvil). Sin `matchMedia`,
 *  escritorio. Las pantallas adaptadas lo usan para pintar tarjetas en vez de la tabla. */
export function useEsMovil(): boolean {
  return useSyncExternalStore(suscribir, esMovil, () => false)
}
```

- [ ] **Step 4: Pasa** — `npx vitest run src/shared/lib/movil.test.ts` → PASS; `npm run lint && npm run typecheck`.

- [ ] **Step 5: Commit** — `git add src/shared/lib/movil.ts src/shared/lib/movil.test.ts src/test/movil.ts && git commit -m "feat(movil): useEsMovil, la vista móvil que sigue al ancho"`

---

### Task 3: `opcionesPendiente` común al clic derecho y a la hoja

**Files:**
- Create: `src/modules/taller/lib/opcionesPendiente.ts`, `src/modules/taller/lib/opcionesPendiente.test.ts`
- Modify: `src/modules/taller/pendientes/MenuPendiente.tsx`

**Interfaces:**
- Produces: `type ClaveOpcionPendiente = 'porCerrar' | 'entrega' | 'llegada' | 'deshacerLlegada'`; `type OpcionPendiente = { clave: ClaveOpcionPendiente; texto: string }`; `opcionesPendiente(rep: ReparacionResumen, glass: boolean, idTec: number | null): OpcionPendiente[]`. Las claves coinciden con las de `AccionesPendiente` (`MenuPendiente.tsx`).

- [ ] **Step 1: Prueba que falla** — `opcionesPendiente.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { glass, normal, resumen } from '../test/fabrica'
import { opcionesPendiente } from './opcionesPendiente'

const textos = (...a: Parameters<typeof opcionesPendiente>) => opcionesPendiente(...a).map((o) => o.texto)

describe('opcionesPendiente (las mismas que el clic derecho de Mis pendientes)', () => {
  it('reparación normal: por cerrar, y su texto depende del estado', () => {
    expect(textos(resumen(), false, 4)).toEqual(['Marcar por cerrar'])
    expect(textos(resumen({ porCerrar: true }), false, 4)).toEqual(['Quitar por cerrar'])
  })
  it('en la pestaña de glass no hay por cerrar', () => {
    expect(textos(glass(null), true, 4)).not.toContain('Marcar por cerrar')
  })
  it('cada opción lleva la clave de su acción', () => {
    expect(opcionesPendiente(resumen(), false, 4).map((o) => o.clave)).toEqual(['porCerrar'])
  })
  it('coincide con el menú de hoy en los casos de entrega y llegada', () => {
    for (const [rep, esGlass] of [[normal(true, null), false], [normal(true, '2026-12-13T10:00:00'), false], [glass(null), true], [glass('2026-12-13T10:00:00'), true]] as const) {
      const claves = opcionesPendiente(rep, esGlass, 7).map((o) => o.clave)
      expect(new Set(claves).size).toBe(claves.length)
    }
  })
})
```

Además, la prueba de equivalencia con el menú se hace en el Step 4 con las pruebas de `PendientesPage` de hoy (el clic derecho), que no se tocan.

Run: `npx vitest run src/modules/taller/lib/opcionesPendiente.test.ts` → FAIL.

- [ ] **Step 2: La función** — `src/modules/taller/lib/opcionesPendiente.ts`:

```ts
import type { ReparacionResumen } from '@/shared/api/client'
import { tipoDe } from '@/shared/lib/tipoTrabajo'
import { mostrarMarcarLlegada, opcionDeshacerLlegada, opcionMenuEntrega } from './entregaGlass'

export type ClaveOpcionPendiente = 'porCerrar' | 'entrega' | 'llegada' | 'deshacerLlegada'
export type OpcionPendiente = { clave: ClaveOpcionPendiente; texto: string }

/** Acciones de una fila de Mis pendientes, en el orden del menú (1.9.0). Las usan el clic derecho del escritorio
 *  (`MenuPendiente`) y la hoja «⋯» del móvil, para que nunca se separen. Calco del setRowFactory de PendientesTecnicoController. */
export function opcionesPendiente(rep: ReparacionResumen, glass: boolean, idTec: number | null): OpcionPendiente[] {
  const opciones: OpcionPendiente[] = []
  if (!glass && tipoDe(rep.idRep) === 'REPARACION') opciones.push({ clave: 'porCerrar', texto: rep.porCerrar ? 'Quitar por cerrar' : 'Marcar por cerrar' })
  const entrega = opcionMenuEntrega(rep, glass, idTec)
  if (entrega) opciones.push({ clave: 'entrega', texto: entrega })
  if (mostrarMarcarLlegada(rep, glass)) opciones.push({ clave: 'llegada', texto: 'Marcar que llegó' })
  const deshacer = opcionDeshacerLlegada(rep, glass, idTec)
  if (deshacer) opciones.push({ clave: 'deshacerLlegada', texto: deshacer })
  return opciones
}
```

- [ ] **Step 3: `MenuPendiente` la usa** — sustituir el cuerpo de `MenuPendiente` (los imports de `tipoDe` y de `entregaGlass` salen; entra `opcionesPendiente`):

```tsx
export function MenuPendiente({ rep, celda, glass, idTec, acciones }: { rep: ReparacionResumen; celda: CeldaPulsada; glass: boolean; idTec: number | null; acciones: AccionesPendiente }) {
  return (
    <>
      <MenuCopiarCelda texto={textoCeldaPendiente(rep, celda.columnaId)} celda={celda} />
      {opcionesPendiente(rep, glass, idTec).map((o) => (
        <ContextMenuItem key={o.clave} onSelect={() => acciones[o.clave](rep)}>{o.texto}</ContextMenuItem>
      ))}
    </>
  )
}
```

- [ ] **Step 4: Pasa y el escritorio sigue igual** — `npx vitest run src/modules/taller` → PASS, **sin tocar** `PendientesPage.test.tsx` (sus pruebas del menú de clic derecho comprueban que las opciones no han cambiado). `npm run lint && npm run typecheck`.

- [ ] **Step 5: Commit** — `git add src/modules/taller/lib/opcionesPendiente.ts src/modules/taller/lib/opcionesPendiente.test.ts src/modules/taller/pendientes/MenuPendiente.tsx && git commit -m "refactor(pendientes): las opciones del clic derecho salen de opcionesPendiente, común con el móvil"`

---

### Task 4: `HojaAcciones`

**Files:**
- Create: `src/shared/ui/HojaAcciones.tsx`, `src/shared/ui/HojaAcciones.test.tsx`

**Interfaces:**
- Produces: `type OpcionHoja = { clave: string; texto: string; peligro?: boolean }`; `HojaAcciones(props: { abierta: boolean; titulo: string; subtitulo?: string; opciones: OpcionHoja[]; onElegir: (clave: string) => void; onCerrar: () => void })`. Al elegir: llama a `onCerrar()` y después a `onElegir(clave)`.

- [ ] **Step 1: Prueba que falla** — `HojaAcciones.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { HojaAcciones } from './HojaAcciones'

const opciones = [{ clave: 'copiar', texto: 'Copiar IMEI' }, { clave: 'borrar', texto: 'Borrar asignación', peligro: true }]

describe('HojaAcciones', () => {
  it('cerrada no pinta nada', () => {
    render(<HojaAcciones abierta={false} titulo="350000000000017" opciones={opciones} onElegir={vi.fn()} onCerrar={vi.fn()} />)
    expect(screen.queryByRole('dialog')).toBeNull()
  })
  it('abierta: título, subtítulo y opciones; elegir cierra y avisa con la clave', async () => {
    const onElegir = vi.fn(); const onCerrar = vi.fn()
    render(<HojaAcciones abierta titulo="350000000000017" subtitulo="A20261214_31 · iPhone 13" opciones={opciones} onElegir={onElegir} onCerrar={onCerrar} />)
    expect(screen.getByRole('dialog', { name: '350000000000017' })).toBeInTheDocument()
    expect(screen.getByText('A20261214_31 · iPhone 13')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Borrar asignación' }))
    expect(onCerrar).toHaveBeenCalledTimes(1)
    expect(onElegir).toHaveBeenCalledWith('borrar')
  })
  it('Cancelar y Escape cierran sin elegir', async () => {
    const onElegir = vi.fn(); const onCerrar = vi.fn()
    render(<HojaAcciones abierta titulo="t" opciones={opciones} onElegir={onElegir} onCerrar={onCerrar} />)
    await userEvent.click(screen.getByRole('button', { name: 'Cancelar' }))
    await userEvent.keyboard('{Escape}')
    expect(onCerrar).toHaveBeenCalled()
    expect(onElegir).not.toHaveBeenCalled()
  })
})
```

Run → FAIL.

- [ ] **Step 2: El componente** — `src/shared/ui/HojaAcciones.tsx`:

```tsx
import { Dialog as DialogPrimitive } from 'radix-ui'
import { cn } from '@/shared/lib/utils'

export type OpcionHoja = { clave: string; texto: string; peligro?: boolean }

type Props = { abierta: boolean; titulo: string; subtitulo?: string; opciones: OpcionHoja[]; onElegir: (clave: string) => void; onCerrar: () => void }

/** Hoja de acciones que sube desde abajo (1.9.0, móvil): el «⋯» de las tarjetas. Opciones grandes (≥ 48 px) para el dedo.
 *  Se cierra al elegir, al tocar fuera, con Escape o con «Cancelar». Es un `Dialog` de Radix: el resto de la página queda
 *  inerte mientras está abierta, y su fondo lleva `data-slot="dialog-overlay"` como las ventanas (el panel de carga se queda
 *  debajo). Común: la reutilizan las pantallas que se adapten después. */
export function HojaAcciones({ abierta, titulo, subtitulo, opciones, onElegir, onCerrar }: Props) {
  return (
    <DialogPrimitive.Root open={abierta} onOpenChange={(v) => { if (!v) onCerrar() }}>
      <DialogPrimitive.Portal>
        <DialogPrimitive.Overlay data-slot="dialog-overlay" className="fixed inset-0 z-50 bg-black/45" />
        <DialogPrimitive.Content
          aria-describedby={undefined}
          className="fixed inset-x-0 bottom-0 z-50 max-h-[75dvh] overflow-y-auto rounded-t-2xl bg-superficie pt-2 pb-4 shadow-lg"
        >
          <div aria-hidden className="mx-auto mb-2 h-1.5 w-10 rounded-full bg-pill-borde" />
          <div className="border-b border-pill-bg px-[18px] pt-1 pb-2.5">
            <DialogPrimitive.Title className="text-[15px] font-bold text-azul-noche">{titulo}</DialogPrimitive.Title>
            {subtitulo && <p className="mt-0.5 text-[12px] text-azul-gris">{subtitulo}</p>}
          </div>
          <ul>
            {opciones.map((o) => (
              <li key={o.clave}>
                <button
                  type="button"
                  onClick={() => { onCerrar(); onElegir(o.clave) }}
                  className={cn('block min-h-12 w-full cursor-pointer border-b border-pill-bg px-[18px] py-3.5 text-left text-[15px] text-azul-medio active:bg-seleccion-suave', o.peligro && 'text-texto-error')}
                >
                  {o.texto}
                </button>
              </li>
            ))}
          </ul>
          <DialogPrimitive.Close className="block min-h-12 w-full cursor-pointer py-3.5 text-center text-[15px] text-azul-gris">Cancelar</DialogPrimitive.Close>
        </DialogPrimitive.Content>
      </DialogPrimitive.Portal>
    </DialogPrimitive.Root>
  )
}
```

- [ ] **Step 3: Pasa** — `npx vitest run src/shared/ui/HojaAcciones.test.tsx` → PASS; lint y typecheck.

- [ ] **Step 4: Commit** — `git add src/shared/ui/HojaAcciones.tsx src/shared/ui/HojaAcciones.test.tsx && git commit -m "feat(movil): HojaAcciones, la hoja «⋯» desde abajo"`

---

### Task 5: Las tarjetas

**Files:**
- Create: `src/modules/taller/pendientes/BotonAnadir.tsx`, `PartesTarjeta.tsx`, `TarjetaPendiente.tsx`, `TarjetaPulido.tsx`, `Tarjetas.test.tsx`
- Modify: `src/modules/taller/pendientes/PendientesPage.tsx` (solo mover `BotonAnadir` a su fichero e importarlo), `src/modules/taller/componentes/BadgesEstadoPendiente.tsx` (acepta `className`)

**Interfaces:**
- Produces:
  - `BotonAnadir({ rep, glass, className? })` (misma salida que hoy sin `className`).
  - `TarjetaPendiente({ rep, glass, hoy, onMas }: { rep: ReparacionResumen; glass: boolean; hoy: string; onMas: () => void })` → `<article aria-label="Asignación {idRep}">`.
  - `TarjetaPulido({ rep, marcado, onAlternar, onMas }: { rep: ReparacionResumen; marcado: boolean; onAlternar: () => void; onMas: () => void })` → `<article aria-label="Pulido {idRep}">` con una casilla `aria-label="Seleccionar {idRep}"`.
  - `ListaTarjetas({ vacio, children })`: lista con su texto de vacía.

- [ ] **Step 1: Pruebas que fallan** — `Tarjetas.test.tsx`:

```tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { renderConProviders, SESION_TEC } from '@/test/render'
import { glass, resumen } from '../test/fabrica'
import { TarjetaPendiente } from './TarjetaPendiente'
import { TarjetaPulido } from './TarjetaPulido'

const HOY = '2026-12-14'

describe('TarjetaPendiente', () => {
  it('enseña tipo, Id, fecha, IMEI, modelo, quién asignó, cliente, comentario y estados', () => {
    renderConProviders(<TarjetaPendiente rep={resumen({ idRep: 'A20261214_31', imei: '350000000000017', cliente: 'CLIENTE DEMO', nombreTecnicoAsigna: 'Logística 1', comentarioAsignacion: 'No enciende', urgente: true })} glass={false} hoy={HOY} onMas={vi.fn()} />, { sesion: SESION_TEC })
    const t = screen.getByRole('article', { name: 'Asignación A20261214_31' })
    expect(t).toHaveTextContent('A20261214_31')
    expect(t).toHaveTextContent('350000000000017')
    expect(t).toHaveTextContent('Asignó: Logística 1')
    expect(t).toHaveTextContent('Cliente: CLIENTE DEMO')
    expect(t).toHaveTextContent('No enciende')
    expect(t).toHaveTextContent('Urgente')
    expect(screen.getByRole('button', { name: 'Añadir reparación' })).toBeInTheDocument()
  })
  it('borde naranja con solicitud y rojo con incidencia', () => {
    const { unmount } = renderConProviders(<TarjetaPendiente rep={resumen({ idRep: 'A1', esSolicitud: 1 })} glass={false} hoy={HOY} onMas={vi.fn()} />)
    expect(screen.getByRole('article')).toHaveClass('border-l-fila-solicitud-brd')
    unmount()
    renderConProviders(<TarjetaPendiente rep={resumen({ idRep: 'A2', esIncidencia: true })} glass={false} hoy={HOY} onMas={vi.fn()} />)
    expect(screen.getByRole('article')).toHaveClass('border-l-fila-incidencia-brd')
  })
  it('en glass dice «Añadir glass»; «⋯» llama a onMas', async () => {
    const onMas = vi.fn()
    renderConProviders(<TarjetaPendiente rep={glass(null)} glass hoy={HOY} onMas={onMas} />)
    expect(screen.getByRole('button', { name: 'Añadir glass' })).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Más acciones' }))
    expect(onMas).toHaveBeenCalled()
  })
})

describe('TarjetaPulido', () => {
  it('tocar la tarjeta o la casilla alterna; «⋯» no alterna', async () => {
    const onAlternar = vi.fn(); const onMas = vi.fn()
    renderConProviders(<TarjetaPulido rep={resumen({ idRep: 'AP20261214_3', imei: '350000000000074' })} marcado={false} onAlternar={onAlternar} onMas={onMas} />)
    await userEvent.click(screen.getByRole('article', { name: 'Pulido AP20261214_3' }))
    await userEvent.click(screen.getByRole('checkbox', { name: 'Seleccionar AP20261214_3' }))
    expect(onAlternar).toHaveBeenCalledTimes(2)
    await userEvent.click(screen.getByRole('button', { name: 'Más acciones' }))
    expect(onMas).toHaveBeenCalledTimes(1)
    expect(onAlternar).toHaveBeenCalledTimes(2)
  })
})
```

Run → FAIL.

- [ ] **Step 2: `BotonAnadir` a su fichero** — crear `BotonAnadir.tsx` con la función que hoy está en `PendientesPage.tsx`, exportada y con `className` opcional pasado a `BotonPrimario`; borrarla de `PendientesPage.tsx` e importarla de `./BotonAnadir`:

```tsx
import { useNavigate } from 'react-router'
import type { ReparacionResumen } from '@/shared/api/client'
import { BotonPrimario } from '@/shared/ui/Botones'
import { ocultarAnadirGlass } from '../lib/entregaGlass'

/** "Añadir reparación" / "Añadir glass": abre el formulario de esa asignación como ruta hija (diálogo sobre la lista),
 *  directamente y sin confirmación previa. En una glass bloqueada (ocultarAnadirGlass) no se pinta. `className`: la tarjeta
 *  del móvil (1.9.0) lo pone a todo el ancho; la tabla no pasa nada. */
export function BotonAnadir({ rep, glass, className }: { rep: ReparacionResumen; glass: boolean; className?: string }) {
  const navigate = useNavigate()
  if (glass && ocultarAnadirGlass(rep)) return null
  const lista = glass ? '/reparaciones/pendientes/glass' : '/reparaciones/pendientes'
  return <BotonPrimario className={className} onClick={() => navigate(`${lista}/reparar/${rep.idRep}`)}>{glass ? 'Añadir glass' : 'Añadir reparación'}</BotonPrimario>
}
```

- [ ] **Step 3: `BadgesEstadoPendiente` acepta `className`** — firma `({ rep, hoy, className }: { rep: ReparacionResumen; hoy: string; className?: string })` y el `div` raíz `className={cn('flex flex-col items-start gap-0.5', className)}` (sin `className`, igual que hoy).

- [ ] **Step 4: Partes comunes** — `PartesTarjeta.tsx`:

```tsx
import type { ReactNode } from 'react'
import type { ReparacionResumen } from '@/shared/api/client'
import { formatear } from '@/shared/lib/fechas'
import { TIPO_TRABAJO } from '@/shared/lib/tipoTrabajo'
import { cn } from '@/shared/lib/utils'
import { BadgeTipo } from '@/shared/ui/BadgeTipo'
import { CLASES_MINI_PILDORA } from '@/shared/ui/pildora'
import { etiquetaGlassPendiente, etiquetaRepAbierta } from '../lib/entregaGlass'
import { descripcionTrabajo } from '../lib/modelos'
import { FMT_PENDIENTES } from './textoCelda'

/** Partes comunes de las tarjetas de Pendientes en el móvil (1.9.0): lo mismo que las columnas de la tabla, apilado. */
export function CabeceraTarjeta({ rep }: { rep: ReparacionResumen }) {
  return (
    <div className="flex items-center gap-1.5">
      <BadgeTipo idRep={rep.idRep} esChasis={rep.esChasis} />
      <span className="text-[12px] font-semibold text-azul-gris">{rep.idRep}</span>
      <span className="ml-auto text-[11.5px] text-texto-sub">{formatear(rep.fechaAsig, FMT_PENDIENTES)}</span>
    </div>
  )
}

/** El IMEI grande y, como en la celda de la tabla, la mini-píldora «Glass: X» o «Rep: X». */
export function ImeiTarjeta({ rep }: { rep: ReparacionResumen }) {
  const glassPendiente = etiquetaGlassPendiente(rep)
  const repAbierta = !glassPendiente ? etiquetaRepAbierta(rep) : null
  return (
    <p className="mt-1.5 text-[16px] font-extrabold tracking-wide text-azul-noche tabular-nums">
      {rep.imei}
      {glassPendiente && <span className={cn(CLASES_MINI_PILDORA, TIPO_TRABAJO.GLASS.clases, 'ml-1.5 align-[2px]')}>{glassPendiente}</span>}
      {repAbierta && <span className={cn(CLASES_MINI_PILDORA, TIPO_TRABAJO.REPARACION.clases, 'ml-1.5 align-[2px]')}>{repAbierta}</span>}
    </p>
  )
}

/** Modelo, quién la asignó, cliente y comentario completo. */
export function DatosTarjeta({ rep }: { rep: ReparacionResumen }) {
  return (
    <>
      <p className="text-[13.5px] text-[#222]">{descripcionTrabajo(rep)}</p>
      <p className="mt-0.5 text-[12px] text-azul-gris">
        Asignó: {rep.nombreTecnicoAsigna ?? '—'}
        {rep.cliente && ` · Cliente: ${rep.cliente}`}
      </p>
      {rep.comentarioAsignacion && <p className="mt-1.5 rounded-md bg-pill-bg px-2 py-1 text-[12px] whitespace-pre-wrap text-[#444]">{rep.comentarioAsignacion}</p>}
    </>
  )
}

export function BotonMas({ onClick }: { onClick: () => void }) {
  return (
    <button
      type="button"
      aria-label="Más acciones"
      onClick={(e) => { e.stopPropagation(); onClick() }}
      className="flex h-10 w-11 shrink-0 cursor-pointer items-center justify-center rounded-lg border border-pill-borde bg-superficie text-[20px] leading-none font-extrabold text-azul-medio"
    >
      ⋯
    </button>
  )
}

export function ListaTarjetas({ vacio, children }: { vacio: string; children: ReactNode[] }) {
  if (children.length === 0) return <p className="py-8 text-center text-[13px] text-texto-vacio">{vacio}</p>
  return <div className="flex flex-col gap-2.5">{children}</div>
}
```

- [ ] **Step 5: `TarjetaPendiente.tsx`**

```tsx
import type { ReparacionResumen } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { BadgesEstadoPendiente } from '../componentes/BadgesEstadoPendiente'
import { BotonAnadir } from './BotonAnadir'
import { BotonMas, CabeceraTarjeta, DatosTarjeta, ImeiTarjeta } from './PartesTarjeta'

/** Tarjeta de Reparaciones y Glass en el móvil (1.9.0, opción B): «Añadir» a un toque; el resto, en «⋯» (onMas). El borde
 *  izquierdo, como el de la fila: naranja con solicitud de pieza, rojo con incidencia. */
export function TarjetaPendiente({ rep, glass, hoy, onMas }: { rep: ReparacionResumen; glass: boolean; hoy: string; onMas: () => void }) {
  const borde = rep.esSolicitud > 0 ? 'border-l-fila-solicitud-brd' : rep.esIncidencia ? 'border-l-fila-incidencia-brd' : 'border-l-transparent'
  return (
    <article aria-label={`Asignación ${rep.idRep}`} className={cn('rounded-[10px] border border-l-[7px] border-fila-sep bg-superficie px-3 pt-2.5 pb-3', borde)}>
      <CabeceraTarjeta rep={rep} />
      <ImeiTarjeta rep={rep} />
      <DatosTarjeta rep={rep} />
      <BadgesEstadoPendiente rep={rep} hoy={hoy} className="mt-2 flex-row flex-wrap gap-1.5" />
      <div className="mt-2.5 flex justify-end gap-2">
        <BotonAnadir rep={rep} glass={glass} className="h-10 flex-1" />
        <BotonMas onClick={onMas} />
      </div>
    </article>
  )
}
```

(`border-l-[7px]` va después de `border` para que gane el ancho del borde izquierdo; comprobar en el Step 7 de la Task 6 que el borde se ve.)

- [ ] **Step 6: `TarjetaPulido.tsx`**

```tsx
import type { ReparacionResumen } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { Checkbox } from '@/shared/ui/checkbox'
import { BotonMas, CabeceraTarjeta, DatosTarjeta, ImeiTarjeta } from './PartesTarjeta'

/** Tarjeta de Pulidos en el móvil (1.9.0): tocarla marca o desmarca (como la casilla); «⋯» abre la hoja (Copiar IMEI y, para
 *  el supertécnico, Borrar). Marcada, en azul claro. */
export function TarjetaPulido({ rep, marcado, onAlternar, onMas }: { rep: ReparacionResumen; marcado: boolean; onAlternar: () => void; onMas: () => void }) {
  return (
    <article
      aria-label={`Pulido ${rep.idRep}`}
      onClick={onAlternar}
      className={cn('cursor-pointer rounded-[10px] border border-fila-sep bg-superficie px-3 pt-2.5 pb-3', marcado && 'border-fila-selected-brd bg-seleccion-suave')}
    >
      <div className="flex items-start gap-2">
        <div className="min-w-0 flex-1">
          <CabeceraTarjeta rep={rep} />
          <ImeiTarjeta rep={rep} />
          <DatosTarjeta rep={rep} />
        </div>
        <div className="flex flex-col items-center gap-2">
          <Checkbox aria-label={`Seleccionar ${rep.idRep}`} checked={marcado} onClick={(e) => e.stopPropagation()} onCheckedChange={onAlternar} className="size-6" />
          <BotonMas onClick={onMas} />
        </div>
      </div>
    </article>
  )
}
```

- [ ] **Step 7: Pasa** — `npx vitest run src/modules/taller` → PASS (también `PendientesPage.test.tsx` sin cambios); lint y typecheck.

- [ ] **Step 8: Commit** — `git add src/modules/taller && git commit -m "feat(movil): tarjetas de Pendientes y de Pulidos; BotonAnadir a su fichero"`

---

### Task 6: Reparaciones y Glass en el móvil

**Files:**
- Modify: `src/modules/taller/pendientes/PendientesPage.tsx`, `src/shared/ui/TogglePill.tsx`, `src/shared/ui/FiltroImei.tsx` (solo si hace falta, ver Step 3)
- Modify: `src/modules/taller/pendientes/PendientesPage.test.tsx` — **solo añadir** un `describe` nuevo al final (las pruebas de hoy no se tocan)
- Create: `tests/local/movil-pendientes.spec.ts`

**Interfaces:**
- Consumes: `useEsMovil` (Task 2), `opcionesPendiente` (Task 3), `HojaAcciones` (Task 4), `TarjetaPendiente`, `ListaTarjetas` (Task 5), `simularMovil` (Task 2), `prepararApiFalsa({ sesion, pendientes })`, `PENDIENTES` (Task 1).

- [ ] **Step 1: Pruebas unitarias que fallan** — al final de `PendientesPage.test.tsx` (con `import { simularMovil } from '@/test/movil'`, `afterEach` de `vitest` si no estaba, y `import { copiarAlPortapapeles } from '@/shared/ui/copiar'` con `vi.mock('@/shared/ui/copiar', () => ({ copiarAlPortapapeles: vi.fn(async () => {}) }))` si el fichero no lo mockea ya; si lo mockea de otra forma, seguir esa):

```tsx
describe('PendientesPage en el móvil (1.9.0)', () => {
  afterEach(() => vi.unstubAllGlobals())

  it('pinta tarjetas y no la tabla', async () => {
    simularMovil()
    abrir()
    expect(await screen.findByRole('article', { name: 'Asignación A20260915_29' })).toBeInTheDocument()
    expect(screen.queryByRole('table')).toBeNull()
  })

  it('«⋯» abre la hoja con Copiar IMEI y las opciones del menú; «Marcar por cerrar» manda el PATCH', async () => {
    simularMovil()
    const pedidos: string[] = []
    server.use(http.patch('*/api/reparaciones/asignaciones/:id/por-cerrar', ({ params }) => { pedidos.push(String(params.id)); return new HttpResponse(null, { status: 204 }) }))
    abrir()
    const tarjeta = await screen.findByRole('article', { name: 'Asignación A20260915_29' })
    await userEvent.click(within(tarjeta).getByRole('button', { name: 'Más acciones' }))
    const hoja = screen.getByRole('dialog', { name: '355400000000111' })
    expect(within(hoja).getByRole('button', { name: 'Copiar IMEI' })).toBeInTheDocument()
    expect(within(hoja).queryByRole('button', { name: 'Borrar asignación' })).toBeNull()
    await userEvent.click(within(hoja).getByRole('button', { name: 'Marcar por cerrar' }))
    await waitFor(() => expect(pedidos).toEqual(['A20260915_29']))
  })

  it('el supertécnico tiene «Borrar asignación», que pide la confirmación de siempre', async () => {
    simularMovil()
    abrir(SESION_SUPER)
    const tarjeta = await screen.findByRole('article', { name: 'Asignación A20260915_29' })
    await userEvent.click(within(tarjeta).getByRole('button', { name: 'Más acciones' }))
    await userEvent.click(screen.getByRole('button', { name: 'Borrar asignación' }))
    expect(await screen.findByRole('alertdialog', { name: /Borrar asignación A20260915_29/ })).toBeInTheDocument()
  })
})
```

(Si `ConfirmDialog` no tiene rol `alertdialog`, buscarlo por su título con `findByText('Borrar asignación A20260915_29')`.)

Run: `npx vitest run src/modules/taller/pendientes/PendientesPage.test.tsx` → las nuevas FAIL; las de antes PASS.

- [ ] **Step 2: Vista móvil en `PendientesPage.tsx`**

Imports nuevos: `useEsMovil` de `@/shared/lib/movil`; `HojaAcciones, type OpcionHoja` de `@/shared/ui/HojaAcciones`; `copiarAlPortapapeles` de `@/shared/ui/copiar`; `opcionesPendiente, type ClaveOpcionPendiente` de `../lib/opcionesPendiente`; `TarjetaPendiente` de `./TarjetaPendiente`; `ListaTarjetas` de `./PartesTarjeta`.

Dentro del componente, después de `const borrarIncidencia = ...`:

```tsx
  const movil = useEsMovil()
  const [hojaDe, setHojaDe] = useState<ReparacionResumen | null>(null)
```

Después de `const acciones = { ... }`:

```tsx
  /** Opciones de la hoja «⋯» (móvil): Copiar IMEI, las del clic derecho y, para el supertécnico, Borrar (en el escritorio, la papelera). */
  function opcionesHoja(r: ReparacionResumen): OpcionHoja[] {
    return [
      { clave: 'copiar', texto: 'Copiar IMEI' },
      ...opcionesPendiente(r, glass, idTec),
      ...(esSuper ? [{ clave: 'borrar', texto: 'Borrar asignación', peligro: true }] : []),
    ]
  }
  function elegirEnHoja(r: ReparacionResumen, clave: string) {
    if (clave === 'copiar') { void copiarAlPortapapeles(r.imei); avisar({ texto: `IMEI ${r.imei} copiado`, tipo: 'ok' }); return }
    if (clave === 'borrar') { setABorrar(r); return }
    acciones[clave as ClaveOpcionPendiente](r)
  }
```

En el JSX: la raíz `<div className="p-10 max-md:p-3">`; el título `className="text-2xl font-bold text-azul-medio max-md:text-[17px]"`; la barra de filtros `className="mb-3 flex flex-wrap items-center gap-3 max-md:gap-2"`; `<FiltroImei ... className="max-md:w-full max-md:basis-full" />`; el `MultiSelect` con `className="min-w-[130px] max-md:flex-1"`. Sustituir el `<DataTable ... />` por:

```tsx
      {movil ? (
        <ListaTarjetas vacio="No tienes asignaciones pendientes">
          {visibles.map((r) => <TarjetaPendiente key={r.idRep} rep={r} glass={glass} hoy={hoy} onMas={() => setHojaDe(r)} />)}
        </ListaTarjetas>
      ) : (
        <DataTable /* … exactamente las mismas props de hoy … */ />
      )}
```

y, junto al `ConfirmDialog`:

```tsx
      <HojaAcciones
        abierta={hojaDe !== null}
        titulo={hojaDe?.imei ?? ''}
        subtitulo={hojaDe ? `${hojaDe.idRep} · ${descripcionTrabajo(hojaDe)}` : undefined}
        opciones={hojaDe ? opcionesHoja(hojaDe) : []}
        onElegir={(clave) => { if (hojaDe) elegirEnHoja(hojaDe, clave) }}
        onCerrar={() => setHojaDe(null)}
      />
```

(Comprobar el tipo de `avisar`: `{ texto: string; tipo: TipoAviso }` en `@/shared/ui/avisos`; si `'ok'` no es un `TipoAviso`, usar el que usa `avisoEntrega` para «hecho».)

- [ ] **Step 3: Pestañas y filtro a todo el ancho** — `TogglePill.tsx`: la raíz `cn('inline-flex max-md:flex max-md:w-full', className)`; cada `NavLink`, añadir `'max-md:flex-1 max-md:py-2 max-md:text-center'` a su `cn(...)`. `FiltroImei`: ya acepta `className` y lo pasa a `cn` detrás de `w-[160px]`, así que el `max-md:w-full` del Step 2 basta; si su raíz no es el `input` (hay un envoltorio), poner la clase donde haga efecto y explicarlo.

- [ ] **Step 4: Pasa** — `npx vitest run src/modules/taller src/shared/ui` → PASS; `npm run lint && npm run typecheck`.

- [ ] **Step 5: Prueba del móvil** — `tests/local/movil-pendientes.spec.ts`:

```ts
import { expect, test } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'
import { PENDIENTES } from './pendientesFalsos'

// Pendientes en el móvil (spec 2026-12-15) en Chromium a 390×844, con la API falsa y pendientes inventados.
// Solo local: `npx playwright test -c playwright.local.config.ts movil-pendientes`.
test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })

test('Reparaciones: tarjetas y no tabla; «Añadir reparación» abre el formulario', async ({ page }) => {
  await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES })
  await page.goto('/reparaciones/pendientes')
  await esperarCarga(page)
  const tarjeta = page.getByRole('article', { name: 'Asignación A20261214_31' })
  await expect(tarjeta).toBeVisible()
  await expect(page.getByRole('table')).toHaveCount(0)
  await tarjeta.getByRole('button', { name: 'Añadir reparación' }).click()
  await expect(page).toHaveURL(/\/reparaciones\/pendientes\/reparar\/A20261214_31$/)
})

test('«⋯» abre la hoja; «Marcar por cerrar» manda el PATCH', async ({ page }) => {
  await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES })
  await page.goto('/reparaciones/pendientes')
  await esperarCarga(page)
  await page.getByRole('article', { name: 'Asignación A20261214_27' }).getByRole('button', { name: 'Más acciones' }).click()
  const hoja = page.getByRole('dialog', { name: '350000000000025' })
  await expect(hoja.getByRole('button', { name: 'Copiar IMEI' })).toBeVisible()
  const peticion = page.waitForRequest((r) => r.method() === 'PATCH' && r.url().includes('/api/reparaciones/asignaciones/A20261214_27/por-cerrar'))
  await hoja.getByRole('button', { name: 'Marcar por cerrar' }).click()
  await peticion
})

for (const ruta of ['/reparaciones/pendientes', '/reparaciones/pendientes/glass', '/reparaciones/pendientes/pulidos']) {
  test(`${ruta}: la página no se desborda de lado`, async ({ page }) => {
    await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES })
    await page.goto(ruta)
    await esperarCarga(page)
    const { ancho, visible } = await page.evaluate(() => ({ ancho: document.documentElement.scrollWidth, visible: window.innerWidth }))
    expect(ancho).toBeLessThanOrEqual(visible)
  })
}
```

Run (5199 libre): `npx playwright test -c playwright.local.config.ts movil-pendientes` → PASS. (La PATCH responde 404 con la API falsa y abre el diálogo «Error»: el test solo espera la petición.)

- [ ] **Step 6: Captura para mirar** (no se sube): un script temporal o un `page.screenshot` en el scratchpad (`C:/Users/dev/AppData/Local/Temp/claude/843904aa598bf0e0/3d6c955c-2437-49f4-8aaa-1eb4217baba1/scratchpad/pendientes-movil-real.png`) de `/reparaciones/pendientes` a 390×844; mirarla con Read: tarjetas como el prototipo, bordes de color visibles, pestañas a todo el ancho, filtro de IMEI a todo el ancho.

- [ ] **Step 7: Escritorio intacto** — `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.6.0 npx playwright test -c playwright.local.config.ts escritorio-intacto` → **57 passed**. Y `movil-base` verde.

- [ ] **Step 8: Commit** — `git add src tests && git commit -m "feat(movil): Reparaciones y Glass de Pendientes en tarjetas con la hoja «⋯»"`

---

### Task 7: Pulidos en el móvil

**Files:**
- Modify: `src/modules/taller/pendientes/PulidosPendientesPage.tsx`
- Modify: `src/modules/taller/pendientes/PulidosPendientesPage.test.tsx` — **solo añadir** un `describe` al final
- Modify: `tests/local/movil-pendientes.spec.ts`

**Interfaces:**
- Consumes: `useEsMovil`, `HojaAcciones`, `TarjetaPulido`, `ListaTarjetas`, `simularMovil`, `prepararApiFalsa`, `PENDIENTES`.

- [ ] **Step 1: Pruebas unitarias que fallan** — al final de `PulidosPendientesPage.test.tsx` (mirar al principio del fichero cómo monta la página y qué filas sirve; usar dos de esas filas, aquí `ID1` e `ID2`, sustituyendo por los Id reales del fichero):

```tsx
describe('Pulidos en el móvil (1.9.0)', () => {
  afterEach(() => vi.unstubAllGlobals())

  it('tarjetas con casilla; la barra «Completar seleccionados» cuenta y pide confirmación', async () => {
    simularMovil()
    /* montar la página como el resto del fichero */
    await userEvent.click(await screen.findByRole('article', { name: 'Pulido ID1' }))
    await userEvent.click(screen.getByRole('article', { name: 'Pulido ID2' }))
    const completar = screen.getByRole('button', { name: 'Completar seleccionados (2)' })
    expect(completar).toBeEnabled()
    await userEvent.click(completar)
    expect(await screen.findByText('Completar 2 pulidos')).toBeInTheDocument()
    expect(screen.queryByRole('table')).toBeNull()
  })
})
```

Run → FAIL.

- [ ] **Step 2: Vista móvil** — en `PulidosPendientesPage.tsx`: imports de `useEsMovil`, `HojaAcciones`, `copiarAlPortapapeles`, `avisar` (de `@/shared/ui/avisos`), `TarjetaPulido`, `ListaTarjetas`, `descripcionTrabajo` (ya está). Estado: `const movil = useEsMovil()` y `const [hojaDe, setHojaDe] = useState<ReparacionResumen | null>(null)`.

JSX: raíz `p-10 max-md:p-3 max-md:pb-24`; título `max-md:text-[17px]`; barra de filtros `max-md:gap-2`; `FiltroImei` con `className="max-md:w-full max-md:basis-full"`; el `BotonSecundario` de «Seleccionar todo» con `className="ml-6 max-md:ml-0"`; el `BotonPrimario` «Completar seleccionados» de la barra de filtros **solo en el escritorio** (`{!movil && (…)}`). Sustituir el `DataTable` por:

```tsx
      {movil ? (
        <ListaTarjetas vacio="No tienes pulidos pendientes">
          {visibles.map((r) => (
            <TarjetaPulido key={r.idRep} rep={r} marcado={seleccionados.has(r.idRep)} onAlternar={() => marcar(r.idRep, !seleccionados.has(r.idRep))} onMas={() => setHojaDe(r)} />
          ))}
        </ListaTarjetas>
      ) : (
        <DataTable /* … las mismas props de hoy … */ />
      )}
      {movil && (
        <div className="fixed inset-x-0 bottom-0 z-20 border-t border-fila-sep bg-superficie px-3 pt-2.5 pb-3.5">
          <BotonPrimario className="h-11 w-full" disabled={marcados.length === 0 || completar.isPending} onClick={completarSeleccionados}>
            {`Completar seleccionados${marcados.length > 0 ? ` (${marcados.length})` : ''}`}
          </BotonPrimario>
        </div>
      )}
      <HojaAcciones
        abierta={hojaDe !== null}
        titulo={hojaDe?.imei ?? ''}
        subtitulo={hojaDe ? `${hojaDe.idRep} · ${descripcionTrabajo(hojaDe)}` : undefined}
        opciones={[{ clave: 'copiar', texto: 'Copiar IMEI' }, ...(esSuper ? [{ clave: 'borrar', texto: 'Borrar asignación', peligro: true }] : [])]}
        onElegir={(clave) => {
          if (!hojaDe) return
          if (clave === 'copiar') { void copiarAlPortapapeles(hojaDe.imei); avisar({ texto: `IMEI ${hojaDe.imei} copiado`, tipo: 'ok' }) }
          if (clave === 'borrar') setABorrar(hojaDe)
        }}
        onCerrar={() => setHojaDe(null)}
      />
```

(Con el panel de carga abierto, el supertécnico lo tiene encima de esta barra: se minimiza. Anotarlo en el informe; no se cambia el panel.)

- [ ] **Step 3: Pasa** — `npx vitest run src/modules/taller` → PASS; lint y typecheck.

- [ ] **Step 4: Prueba del móvil** — añadir a `tests/local/movil-pendientes.spec.ts`:

```ts
test('Pulidos: marcar dos y «Completar seleccionados (2)» pide confirmación', async ({ page }) => {
  await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES })
  await page.goto('/reparaciones/pendientes/pulidos')
  await esperarCarga(page)
  await page.getByRole('article', { name: 'Pulido AP20261214_3' }).click()
  await page.getByRole('article', { name: 'Pulido AP20261214_2' }).click()
  await page.getByRole('button', { name: 'Completar seleccionados (2)' }).click()
  await expect(page.getByText('Completar 2 pulidos').first()).toBeVisible()
})
```

Run → PASS (todo el fichero).

- [ ] **Step 5: Escritorio intacto** — la prueba visual con `v1.6.0` → 57 passed; `movil-base` verde.

- [ ] **Step 6: Commit** — `git add src tests && git commit -m "feat(movil): Pulidos de Pendientes en tarjetas con casilla y barra «Completar seleccionados»"`

---

### Task 8: 1.9.0, documentación y verificación

**Files:**
- Modify: `package.json`, `package-lock.json`, `CHANGELOG.md` (web)
- Modify (raíz, worktree `C:/Users/dev/Documents/wt/docs-movil-pendientes`): `docs/modulos/web-en-el-movil.md`

- [ ] **Step 1:** `npm version 1.9.0 --no-git-tag-version` (si otra sesión ha cogido la 1.9.0 en `main`, el siguiente libre según `Apuntes/versiones.md`, y avisar).

- [ ] **Step 2: CHANGELOG** — encima de la entrada más reciente:

```markdown
## [1.9.0] - 2026-12-XX — Móvil: Pendientes de los técnicos

- En el móvil (pantallas de menos de 768 px), las tres pestañas de Pendientes (Reparaciones, Glass y Pulidos) se ven en
  **tarjetas**: tipo, Id y fecha, el IMEI grande, modelo, quién asignó, cliente, comentario y estados, con el borde de color
  de siempre.
- «Añadir reparación» / «Añadir glass» va en la tarjeta, a un toque. El resto de acciones (Copiar IMEI, por cerrar, entrega
  del glass, llegada y, para el supertécnico, Borrar) en el botón «⋯», que abre una hoja desde abajo.
- En Pulidos, tocar la tarjeta la marca; «Completar seleccionados (n)» queda fijo abajo.
- Pestañas y filtros a todo el ancho. En el ordenador no cambia nada (la prueba visual de escritorio ahora incluye Pendientes
  con filas).
```

- [ ] **Step 3: Doc del módulo** — en `docs/modulos/web-en-el-movil.md` (raíz), tabla «Pantallas adaptadas»: sustituir la fila «(ninguna todavía…)» por `| Pendientes de los técnicos (Reparaciones, Glass, Pulidos): tarjetas, hoja «⋯» (HojaAcciones), barra de Pulidos | 1.9.0 |`; en «Dónde está», añadir `useEsMovil` (`src/shared/lib/movil.ts`), `HojaAcciones` (`src/shared/ui/HojaAcciones.tsx`) y `tests/local/movil-pendientes.spec.ts`. Commit en la raíz: `docs(movil): Pendientes en la lista de pantallas adaptadas (1.9.0)`.

- [ ] **Step 4: Verificación completa**

```bash
npm run check
npx playwright test -c playwright.local.config.ts
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.6.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```

Expected: `check` con el único fallo de `PedidosFiltros` (si hay fallos por tiempo, repetir `npx vitest run --testTimeout=30000`); todas las pruebas locales en verde (la visual se salta sin la variable); la visual, 57 passed.

- [ ] **Step 5: Commit web** — `git add package.json package-lock.json CHANGELOG.md && git commit -m "chore: 1.9.0 (móvil: Pendientes de los técnicos)"`

- [ ] **Step 6: Registro y parar** — `Apuntes/versiones.md`, línea 1.9.0: «**En rama, hecha (fecha)**: web `<hash>`, raíz `<hash>`; check y pruebas locales en verde; visual de escritorio 57/57 (referencia `capturas-escritorio/v1.6.0`)». No merge, push ni tag sin confirmación.
