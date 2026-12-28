# Móvil: hoja de técnicos con los ausentes aparte — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** En el móvil, la hoja de técnicos de Asignaciones pone abajo, tras «No vienen hoy», a los técnicos que hoy no vienen,
atenuados y con «Ausente» en vez del %, y se les puede seguir eligiendo.

**Architecture:** `HojaTecnicos.tsx` reparte la lista de técnicos en presentes y ausentes con `separarAusentes` de `carga.ts`
(la misma regla que el panel de carga), sobre la respuesta de carga que ya pide. La pastilla «Ausente» y el texto «No vienen
hoy» pasan a constantes de `carga.ts`, que usan el panel y la hoja; en el escritorio quedan las mismas clases y el mismo texto.

**Tech Stack:** React 19, Tailwind 4, TanStack Query, Vitest + Testing Library + msw, Playwright local con API falsa.

Spec: `docs/superpowers/specs/2026-12-28-movil-hoja-tecnicos-ausentes-design.md`. Web: worktree
`C:/Users/dev/Documents/wt/web-movil-hoja-ausentes`, rama `dev_movil_hoja_ausentes` desde `main` `d303080` (1.19.0).

## Global Constraints

- El escritorio no cambia: la prueba visual `escritorio-intacto` tiene que dar 99/99 a 0 píxeles.
- Solo el móvil cambia de aspecto: la hoja de técnicos (`HojaTecnicos`), que solo se monta por debajo de 768 px.
- Tocar a un ausente reasigna directamente (llama a `onElegir(idTec)`), sin preguntar. Tocar al actual solo cierra.
- Texto del separador: `No vienen hoy` (en pantalla en mayúsculas por CSS, como en el panel). Texto de la pastilla: `Ausente`.
- Nombre accesible del botón de un ausente: `` `${nombre}, no viene hoy` ``. El de los presentes no cambia (sin `aria-label`).
- Clases de la pastilla, idénticas a las de hoy en `FilaTecnico.tsx`:
  `rounded-full bg-[#fde4d3] px-2 text-[10.5px] font-bold whitespace-nowrap text-[#9a3412]`.
- Ausentes atenuados con `opacity-55`, como en el panel. Botones de la hoja con `min-h-12`, también los de los ausentes.
- Sin carga todavía: la lista como hoy (todos juntos, sin %, sin separador).
- Vitest con `VITEST_MAX_WORKERS=3`. En el PC solo los tests de los ficheros tocados y eslint de los ficheros tocados; la suite
  completa y el lint completo los pasa GitHub al subir. `npx tsc -b` antes de subir.
- Commits sin línea `Co-Authored-By`. No hacer merge en `main` ni tags.

---

### Task 1: La hoja de técnicos separa a los ausentes

**Files:**
- Modify: `src/modules/taller/asignaciones/carga.ts` (dos constantes nuevas junto a `separarAusentes`, hacia la línea 141)
- Modify: `src/modules/taller/asignaciones/panel/FilaTecnico.tsx:26` (la pastilla usa la constante)
- Modify: `src/modules/taller/asignaciones/panel/PanelCarga.tsx:169` (el separador usa la constante)
- Modify: `src/modules/taller/asignaciones/movil/HojaTecnicos.tsx` (entero)
- Test: `src/modules/taller/asignaciones/movil/movil.test.tsx` (bloque `describe('HojaTecnicos')`, hacia la línea 45)

**Interfaces:**
- Consumes: `separarAusentes(filas: FilaCarga[]): { presentes: FilaCarga[]; ausentes: FilaCarga[] }` de `carga.ts` (ya existe);
  `useCargaTecnicos(activo: boolean)` de `../api` (ya existe; `data?.pedidos: FilaCarga[]`, cada fila con `ausente: boolean`).
- Produces: `export const CLASES_PASTILLA_AUSENTE: string` y `export const TEXTO_NO_VIENEN_HOY = 'No vienen hoy'` en `carga.ts`.
  `HojaTecnicos` mantiene sus props: `{ fila: ReparacionResumen; tecnicos: Tecnico[]; onElegir: (idTec: number) => void; onCerrar: () => void }`.

- [ ] **Step 1: Escribir los tests que fallan**

En `src/modules/taller/asignaciones/movil/movil.test.tsx`:

1. Cambiar la línea de imports de msw para traer `delay`:

```tsx
import { delay, http, HttpResponse } from 'msw'
```

2. En el primer test de `describe('HojaTecnicos')` («lista los técnicos con su % de Pedidos…»), justo después de
   `expect(await screen.findByText('40%')).toBeInTheDocument()`, añadir:

```tsx
    expect(screen.queryByText('No vienen hoy')).toBeNull() // sin ausentes, sin separador
```

3. Añadir estos tests al final del bloque `describe('HojaTecnicos')` (antes de su `})` de cierre):

```tsx
  const TRES = [tecnico({ idTec: 1, nombre: 'Técnico A' }), tecnico({ idTec: 2, nombre: 'Técnico B' }), tecnico({ idTec: 3, nombre: 'Técnico C' })]
  const textosDeLaLista = () => within(screen.getByRole('list')).getAllByRole('listitem').map((li) => li.textContent)

  it('quien no viene hoy va abajo, tras «No vienen hoy», con «Ausente» y sin %; se le puede elegir', async () => {
    server.use(http.get('*/api/reparaciones/carga-tecnicos', () => HttpResponse.json({
      pedidos: [filaCarga({ idTec: 1, pctHecho: 50 }), filaCarga({ idTec: 2, pctHecho: 30, ausente: true }), filaCarga({ idTec: 3, pctHecho: 20 })], total: [],
    })))
    const onElegir = vi.fn()
    renderConProviders(<HojaTecnicos fila={fila} tecnicos={TRES} onElegir={onElegir} onCerrar={vi.fn()} />, { sesion: SESION_SUPER })
    expect(await screen.findByText('No vienen hoy')).toBeInTheDocument()
    expect(textosDeLaLista()).toEqual(['Técnico A50%✓', 'Técnico C20%', 'No vienen hoy', 'Técnico BAusente'])
    const ausente = screen.getByRole('button', { name: 'Técnico B, no viene hoy' })
    expect(ausente).toHaveClass('opacity-55', 'min-h-12')
    expect(within(ausente).queryByText('30%')).toBeNull()
    await userEvent.click(ausente)
    expect(onElegir).toHaveBeenCalledWith(2)
  })

  it('si el actual no viene hoy, va abajo con ✓ y tocarlo solo cierra', async () => {
    server.use(http.get('*/api/reparaciones/carga-tecnicos', () => HttpResponse.json({
      pedidos: [filaCarga({ idTec: 1, ausente: true }), filaCarga({ idTec: 2, pctHecho: 10 })], total: [],
    })))
    const onElegir = vi.fn(); const onCerrar = vi.fn()
    renderConProviders(<HojaTecnicos fila={fila} tecnicos={TECNICOS} onElegir={onElegir} onCerrar={onCerrar} />, { sesion: SESION_SUPER })
    expect(await screen.findByText('No vienen hoy')).toBeInTheDocument()
    expect(textosDeLaLista()).toEqual(['Técnico B10%', 'No vienen hoy', 'Técnico AAusente✓'])
    const actual = screen.getByRole('button', { name: 'Técnico A, no viene hoy' })
    expect(actual).toHaveAttribute('aria-current', 'true')
    await userEvent.click(actual)
    expect(onElegir).not.toHaveBeenCalled()
    expect(onCerrar).toHaveBeenCalled()
  })

  it('mientras no llega la carga, todos juntos, sin % y sin separador', () => {
    server.use(http.get('*/api/reparaciones/carga-tecnicos', async () => { await delay('infinite'); return HttpResponse.json({ pedidos: [], total: [] }) }))
    renderConProviders(<HojaTecnicos fila={fila} tecnicos={TRES} onElegir={vi.fn()} onCerrar={vi.fn()} />, { sesion: SESION_SUPER })
    expect(textosDeLaLista()).toEqual(['Técnico A✓', 'Técnico B', 'Técnico C'])
    expect(screen.queryByText('No vienen hoy')).toBeNull()
  })
```

Nota: `fila` (ya definida arriba en el fichero) tiene `idTec: 1` (Técnico A), así que A es el actual en los tres. El ✓ va en un
`<span aria-hidden>`, que cuenta en `textContent`.

- [ ] **Step 2: Comprobar que fallan**

Run (en `C:/Users/dev/Documents/wt/web-movil-hoja-ausentes`):
`VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/movil/movil.test.tsx`
Expected: FAIL en «quien no viene hoy va abajo…» y en «si el actual no viene hoy…» (no hay «No vienen hoy»). El de «mientras
no llega la carga» puede pasar ya (hoy la hoja no separa): es la red para que no se rompa.

- [ ] **Step 3: Las constantes en `carga.ts`**

En `src/modules/taller/asignaciones/carga.ts`, justo debajo de la función `separarAusentes` (y antes de `TOOLTIP_AUSENTE`), añadir:

```ts
/** Separador de los ausentes, en el panel de carga y en la hoja de técnicos del móvil (en pantalla, en mayúsculas por CSS). */
export const TEXTO_NO_VIENEN_HOY = 'No vienen hoy'

/** Pastilla naranja «Ausente» del panel de carga y de la hoja de técnicos del móvil. */
export const CLASES_PASTILLA_AUSENTE = 'rounded-full bg-[#fde4d3] px-2 text-[10.5px] font-bold whitespace-nowrap text-[#9a3412]'
```

- [ ] **Step 4: El panel usa las constantes (mismo aspecto)**

En `src/modules/taller/asignaciones/panel/FilaTecnico.tsx`:
- en el import de `'../carga'`, añadir `CLASES_PASTILLA_AUSENTE`;
- cambiar la línea de la pastilla

```tsx
        <span className="rounded-full bg-[#fde4d3] px-2 text-[10.5px] font-bold whitespace-nowrap text-[#9a3412]">Ausente</span>
```

por

```tsx
        <span className={CLASES_PASTILLA_AUSENTE}>Ausente</span>
```

En `src/modules/taller/asignaciones/panel/PanelCarga.tsx`:
- en el import de `'../carga'`, añadir `TEXTO_NO_VIENEN_HOY`;
- cambiar

```tsx
                <span className="text-[10px] font-semibold tracking-wide text-azul-gris uppercase">No vienen hoy</span>
```

por

```tsx
                <span className="text-[10px] font-semibold tracking-wide text-azul-gris uppercase">{TEXTO_NO_VIENEN_HOY}</span>
```

- [ ] **Step 5: La hoja separa a los ausentes**

Sustituir todo `src/modules/taller/asignaciones/movil/HojaTecnicos.tsx` por:

```tsx
import { Dialog as DialogPrimitive } from 'radix-ui'
import type { ReparacionResumen, Tecnico } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { HojaInferior } from '@/shared/ui/HojaInferior'
import { useCargaTecnicos } from '../api'
import { CLASE_TEXTO_NIVEL, CLASES_PASTILLA_AUSENTE, formatearPct, nivelCarga, pctTotal, separarAusentes, TEXTO_NO_VIENEN_HOY } from '../carga'

/** Hoja de técnicos del móvil: el desplegable de la celda Técnico, a pantalla de dedo. Los activos, cada uno con su % de Pedidos (como
 *  la lista de «Asignar trabajos»), y el actual marcado. Elegir otro reasigna (quien la monta lo hace con «Deshacer»). Se monta solo
 *  abierta: así la carga se pide al abrirla.
 *  1.19.1: quien hoy no viene va abajo, tras «No vienen hoy», atenuado y con «Ausente» en vez del %, como en el panel de carga
 *  (la misma regla, `separarAusentes`). Se le puede elegir igual: el panel dice «se le puede asignar a mano». Sin carga todavía,
 *  todos juntos, como antes. */
export function HojaTecnicos({ fila, tecnicos, onElegir, onCerrar }: { fila: ReparacionResumen; tecnicos: Tecnico[]; onElegir: (idTec: number) => void; onCerrar: () => void }) {
  const { data: carga } = useCargaTecnicos(true)
  const idsAusentes = new Set(separarAusentes(carga?.pedidos ?? []).ausentes.map((f) => f.idTec))
  const presentes = tecnicos.filter((t) => !idsAusentes.has(t.idTec))
  const ausentes = tecnicos.filter((t) => idsAusentes.has(t.idTec))

  function boton(t: Tecnico, ausente: boolean) {
    const f = carga?.pedidos.find((x) => x.idTec === t.idTec)
    const pct = f && !ausente ? pctTotal(f) : null
    const actual = t.idTec === fila.idTec
    return (
      <li key={t.idTec}>
        <button type="button" aria-current={actual || undefined} aria-label={ausente ? `${t.nombre}, no viene hoy` : undefined}
          onClick={() => { onCerrar(); if (!actual) onElegir(t.idTec) }}
          className={cn('flex min-h-12 w-full cursor-pointer items-center gap-2 border-b border-pill-bg px-1 text-left text-[15px] text-azul-medio active:bg-seleccion-suave', actual && 'font-bold', ausente && 'opacity-55')}>
          <span className="flex-1 truncate">{t.nombre}</span>
          {ausente && <span className={CLASES_PASTILLA_AUSENTE}>Ausente</span>}
          {pct !== null && <span className={cn('text-[13px] font-bold', CLASE_TEXTO_NIVEL[nivelCarga(pct)])}>{formatearPct(pct)}</span>}
          {actual && <span aria-hidden className="text-azul-medio">✓</span>}
        </button>
      </li>
    )
  }

  return (
    <HojaInferior abierta onCerrar={onCerrar} titulo={`Técnico de ${fila.imei}`} pie={
      <DialogPrimitive.Close className="h-11 flex-1 cursor-pointer rounded-lg border border-borde-input bg-superficie text-[14px] font-semibold text-azul-medio">Cancelar</DialogPrimitive.Close>
    }>
      <ul>
        {presentes.map((t) => boton(t, false))}
        {ausentes.length > 0 && (
          // Separador, como el del panel: no es un botón y no se toca.
          <li className="flex items-center gap-2 px-1 pt-2 pb-0.5">
            <span className="text-[10px] font-semibold tracking-wide text-azul-gris uppercase">{TEXTO_NO_VIENEN_HOY}</span>
            <span aria-hidden className="h-px flex-1 bg-carga-pista" />
          </li>
        )}
        {ausentes.map((t) => boton(t, true))}
      </ul>
    </HojaInferior>
  )
}
```

(El separador lleva las mismas clases que el del panel, como pide la spec.)

- [ ] **Step 6: Comprobar que pasan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/asignaciones/movil src/modules/taller/asignaciones/panel src/modules/taller/asignaciones/carga.test.ts src/modules/taller/asignaciones/AsignacionesPage.movil.test.tsx`
Expected: PASS todos (incluido `PanelCarga.test.tsx` «quien no viene hoy sale abajo, bajo «No vienen hoy», sin barras»).

Run: `npx eslint src/modules/taller/asignaciones/carga.ts src/modules/taller/asignaciones/panel/FilaTecnico.tsx src/modules/taller/asignaciones/panel/PanelCarga.tsx src/modules/taller/asignaciones/movil/HojaTecnicos.tsx src/modules/taller/asignaciones/movil/movil.test.tsx`
Expected: sin errores.

Run: `npx tsc -b`
Expected: sin errores.

- [ ] **Step 7: Commit**

```bash
git add src/modules/taller/asignaciones/carga.ts src/modules/taller/asignaciones/panel/FilaTecnico.tsx src/modules/taller/asignaciones/panel/PanelCarga.tsx src/modules/taller/asignaciones/movil/HojaTecnicos.tsx src/modules/taller/asignaciones/movil/movil.test.tsx
git commit -m "feat(movil): la hoja de técnicos de Asignaciones pone abajo, tras «No vienen hoy», a quien hoy no viene"
```

---

### Task 2: Prueba local del móvil y número 1.19.1

**Files:**
- Modify: `tests/local/apiFalsa.ts` (opción nueva `cargaAusentes` en `prepararApiFalsa`; la constante `CARGA` NO cambia)
- Modify: `tests/local/movil-asignaciones.spec.ts` (un test nuevo)
- Modify: `package.json`, `package-lock.json` (versión 1.19.1)
- Modify: `CHANGELOG.md` (entrada 1.19.1)

**Interfaces:**
- Consumes: la hoja de la Task 1 (separador con el texto `No vienen hoy`; botón del ausente con nombre `` `${nombre}, no viene hoy` ``).
- Produces: `prepararApiFalsa(page, { …, cargaAusentes?: number[] })`: los `idTec` que vienen con `ausente: true` en la carga
  falsa (en `pedidos` y en `total`). Sin la opción, la carga es la de siempre.

- [ ] **Step 1: La opción `cargaAusentes` en la API falsa**

En `tests/local/apiFalsa.ts`, en la firma de `prepararApiFalsa`, añadir al tipo de `opciones` (después de `color?: string`):

```ts
 /** 1.19.1: idTec que hoy no vienen en la carga falsa. Solo para pruebas del móvil: la carga de siempre la usan las capturas de escritorio. */ cargaAusentes?: number[]
```

y a la desestructuración de la línea siguiente, `cargaAusentes = []`:

```ts
  const { panel = 'cerrado', plegada = false, nsys = 'OK', sesion = 'admin', pendientes, formulario, stock, pedidos, asignaciones, color, cargaAusentes = [] } = opciones
```

Justo debajo de `const asig = asignaciones ? structuredClone(asignaciones) : null`, añadir:

```ts
  const marcar = (filas: Array<Record<string, unknown>>) => filas.map((f) => (cargaAusentes.includes(f.idTec as number) ? { ...f, ausente: true } : f))
  const carga = cargaAusentes.length === 0 ? CARGA : { pedidos: marcar(CARGA.pedidos), total: marcar(CARGA.total) }
```

y cambiar la línea

```ts
    if (ruta === '/api/reparaciones/carga-tecnicos') return route.fulfill({ json: CARGA })
```

por

```ts
    if (ruta === '/api/reparaciones/carga-tecnicos') return route.fulfill({ json: carga })
```

- [ ] **Step 2: El test del móvil**

Al final de `tests/local/movil-asignaciones.spec.ts`, añadir:

```ts
test.describe('hoja de técnicos con un ausente (1.19.1)', () => {
  test.beforeEach(async ({ page }) => {
    await prepararApiFalsa(page, { sesion: 'super', asignaciones: ASIGNACIONES_FALSAS, cargaAusentes: [3] })
    await page.goto('/reparaciones/asignaciones')
    await esperarCarga(page)
  })

  test('el ausente va abajo, tras «No vienen hoy», y se le puede reasignar', async ({ page }) => {
    await page.getByRole('button', { name: 'Técnico de A20261214_27: Técnico B' }).tap()
    const hoja = page.getByRole('dialog')
    await expect(hoja.getByText('No vienen hoy')).toBeVisible()
    const nombres = await hoja.getByRole('list').getByRole('button').evaluateAll((bs) => bs.map((b) => b.getAttribute('aria-label') ?? b.textContent?.replace(/\d+%|✓/g, '').trim()))
    expect(nombres).toEqual(['Técnico A', 'Técnico B', 'Técnico D', 'Técnico C, no viene hoy'])
    const ausente = hoja.getByRole('button', { name: 'Técnico C, no viene hoy' })
    expect(Math.round((await ausente.boundingBox())!.height)).toBeGreaterThanOrEqual(48)
    expect(await page.locator('main').evaluate((m) => m.scrollWidth - m.clientWidth)).toBe(0)
    await ausente.tap()
    await expect(page.getByText('A20261214_27 reasignada a Técnico C')).toBeVisible()
  })
})
```

Nota: el beforeEach de arriba del fichero también corre (prepara la API sin ausentes); este `describe` vuelve a preparar con
`cargaAusentes: [3]`. Si Playwright no deja registrar dos veces la ruta y la segunda no manda, cambiar a: sacar el test a su
propio fichero `tests/local/movil-hoja-ausentes.spec.ts` con el mismo `test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })`
y los mismos imports que `movil-asignaciones.spec.ts`. Comprobarlo en el Step 3.

- [ ] **Step 3: Pasar la prueba local**

Run (en el worktree; el config `playwright.p5699.config.ts` está fuera de git: copiarlo antes desde
`C:/Users/dev/Documents/Apuntes/movil-asignaciones/playwright.p5699.config.ts` a la raíz del worktree si no está):
`npx playwright test -c playwright.p5699.config.ts movil-asignaciones`
Expected: los 8 de antes y el nuevo, PASS (las de escritorio salen «skipped» sin `ESCRITORIO_REF`).

- [ ] **Step 4: Versión 1.19.1 y CHANGELOG**

En `package.json`, `"version": "1.19.0"` → `"version": "1.19.1"`. En `package-lock.json`, las dos primeras apariciones de
`"version": "1.19.0"` (la de la raíz y la de `packages[""]`) → `"1.19.1"`.

En `CHANGELOG.md`, encima de `## [1.19.0] - 2026-12-28 — Móvil: Asignaciones`, añadir:

```markdown
## [1.19.1] - Sin publicar — Móvil: la hoja de técnicos separa a los que no vienen hoy

- En el móvil, al tocar el técnico de una tarjeta de Asignaciones, quien hoy no viene sale abajo, tras «No vienen hoy»,
  atenuado y con «Ausente» en vez del %, como en el panel de carga. Se le puede reasignar igual, con «Deshacer».
- En el ordenador no cambia nada (la pastilla «Ausente» y el texto «No vienen hoy» del panel salen ahora de una constante común,
  con las mismas clases).

```

- [ ] **Step 5: Lint y tipos**

Run: `npx eslint tests/local/apiFalsa.ts tests/local/movil-asignaciones.spec.ts` (o el fichero nuevo, si se separó)
Expected: sin errores.
Run: `npx tsc -b`
Expected: sin errores.

- [ ] **Step 6: Commit**

```bash
git add tests/local/apiFalsa.ts tests/local/movil-asignaciones.spec.ts package.json package-lock.json CHANGELOG.md
git commit -m "test(movil): la hoja de técnicos con un ausente a 390 px; versión 1.19.1"
```

---

## Después de las tareas (lo hace quien coordina)

- Prueba visual de escritorio: `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.18.4 npx playwright test -c playwright.p5699.config.ts escritorio-intacto`
  → 99/99 a 0 píxeles (esas referencias siguieron valiendo con la 1.19.0, que no cambió nada de lo que capturan).
- Revisión final de toda la rama; subir `dev_movil_hoja_ausentes` (es `dev_*`) y comprobar el CI de GitHub.
- `docs/modulos/web-en-el-movil.md`: la fila de la 1.19.1 en «Pantallas adaptadas» y quitar el hueco conocido de la hoja de
  técnicos. Rama `docs_movil_hoja_ausentes`; se sube con el OK de Imad.
