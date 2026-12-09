# Stock de teléfonos: selector SIM física / eSIM — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** En la cabecera del modelo de «Stock de teléfonos», un selector «SIM: Todas · Física · eSIM» con su número, combinable con las pestañas de capacidad, que filtra todo lo de debajo.

**Architecture:** Solo web (`gestion-reparaciones-web`, submódulo del repo raíz). El servidor ya manda `esEsim` en cada `MovilStock`. Reglas puras en `modelo.ts` (`simDe`, `pasaSim`, `pestanasSim`, `pestanasCapacidad` con SIM) y en `buscador.ts` (`Destino.sim`); un componente nuevo `SelectorSim.tsx`; la página guarda `sim` en su store (`estado.ts`) al lado de `capacidad`.

**Tech Stack:** React + TypeScript, Tailwind, Vitest + Testing Library + MSW.

**Spec:** [docs/superpowers/specs/2026-12-09-stock-selector-sim-design.md](../specs/2026-12-09-stock-selector-sim-design.md) · Prototipo: [assets/2026-12-09-stock-selector-sim-prototipo.html](../specs/assets/2026-12-09-stock-selector-sim-prototipo.html) (opción A).

## Global Constraints

- Versión **1.5.0** (reservada en `C:\Users\dev\Documents\Apuntes\versiones.md`). La 1.4.0 es de otra sesión (roles). Si al mergear la 1.5.0 ya estuviera en `main`, se coge el siguiente número libre y se cambia allí.
- Solo web. El servidor y la base no cambian. Si hace falta un tag `v1.5.0` en el servidor (web y servidor llevan el mismo número), se decide al cerrar la versión, fuera de este plan.
- Textos exactos de la UI: etiqueta **«SIM»**; botones **«Todas» · «Física» · «eSIM»**; `aria-label` de los botones **«Todas las SIM: N»**, **«SIM física: N»** y **«eSIM: N»**; grupo `role="group"` con `aria-label="Tipo de SIM"`.
- Color del botón eSIM: texto `#0e7490`; elegido, fondo `#0e7490` con texto blanco y número `#c8eef5`.
- El selector solo sale si el modelo tiene móviles **de los dos tipos** entre `todos` (todos sus móviles que llegan al stock, cuenten o no).
- Cambiar de SIM **no** borra los filtros ni el SKU (`claveFiltros` no cambia). Abrir **otro** modelo vuelve a «Todas» salvo que el buscador de SKU elija una SIM; cambiar de capacidad del **mismo** modelo mantiene la SIM.
- Sin marca «eSIM n» en la columna lateral. La columna, el buscador de modelos y las columnas de la tabla no cambian.
- Rama `dev_sim_esim` de la web en un worktree nuevo desde `main`: `C:/Users/dev/Documents/wt/web-sim-esim`. **No tocar** el checkout principal de la web: tiene un cambio sin guardar de otra sesión (`src/modules/taller/asignaciones/admin.test.tsx`). Docs de la raíz en la rama `docs_sim_esim`, ya creada en `C:/Users/dev/Documents/ProgramaReparaciones`.
- Commits sin `Co-Authored-By`. `git add` con rutas concretas. Nada de merge, push, tags ni preprod sin confirmación del usuario.
- Vitest/npm desde **PowerShell con `C:` mayúscula** (`Set-Location "C:\Users\dev\Documents\wt\web-sim-esim"`); con `c:` o `/c/` falla con «failed to find the runner». Git desde Bash.
- Fallo preexistente conocido en la web: `PedidosFiltros.test.tsx` › «con menos de 2 caracteres no hay búsqueda aunque pase la espera». No es de este cambio.
- Datos de tests inventados (repo público). Comentarios y textos en español, frases cortas, como el código de alrededor.

Rutas de abajo relativas al worktree de la web (`C:/Users/dev/Documents/wt/web-sim-esim`) salvo que se diga otra cosa.

---

### Task 0: Worktree de la web

- [ ] **Step 1: Crear el worktree** (Bash)

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch -q origin
git rev-parse main origin/main   # deben coincidir; si no, parar y avisar
git worktree add /c/Users/dev/Documents/wt/web-sim-esim -b dev_sim_esim main
```

Expected: `Preparing worktree (new branch 'dev_sim_esim')`.

- [ ] **Step 2: Dependencias y prueba de humo** (PowerShell)

```powershell
Set-Location "C:\Users\dev\Documents\wt\web-sim-esim"
npm ci
npx vitest run src/modules/telefonos/stock
```

Expected: todos los tests de `stock` en verde.

---

### Task 1: Reglas de la SIM en `modelo.ts`

**Files:**
- Modify: `src/modules/telefonos/stock/modelo.ts` (tipos junto a `Pestana`, ~línea 85; `pestanasCapacidad`, ~línea 235)
- Test: `src/modules/telefonos/stock/modelo.test.ts`

**Interfaces:**
- Produces:
  - `export type Sim = 'fisica' | 'esim'`
  - `export type PestanaSim = { sim: Sim | null; stock: number; activa: boolean }`
  - `export const simDe = (m: MovilStock): Sim`
  - `export const pasaSim = (m: MovilStock, sim: Sim | null): boolean`
  - `export function pestanasSim(todos: Movil[], verNoCuenta: boolean, verReservados: boolean, capacidad: string | null): PestanaSim[] | null`
  - `export function pestanasCapacidad(todos: Movil[], verNoCuenta: boolean, verReservados = false, sim: Sim | null = null): Pestana[]` (parámetro nuevo al final, con valor por defecto: las llamadas de hoy no cambian)

- [ ] **Step 1: Tests que fallan.** En `modelo.test.ts`, añadir `pasaSim, pestanasSim, simDe` al `import { … } from './modelo'` y, al final del fichero:

```ts
describe('1.5.0: SIM física / eSIM', () => {
  const F1 = visto({ imeiSn: '350000000000201', capacidad: '128GB' })
  const E1 = visto({ imeiSn: '350000000000202', capacidad: '128GB', esEsim: true })
  const E2 = visto({ imeiSn: '350000000000203', capacidad: '256GB', esEsim: true })
  const E3 = visto({ imeiSn: '350000000000204', capacidad: '256GB', esEsim: true, estado: 'DE_PEDIDO' })
  const todos = [F1, E1, E2, E3]

  it('el tipo de SIM de un móvil; «Todas» (null) deja pasar todo', () => {
    expect(simDe(F1)).toBe('fisica')
    expect(simDe(E1)).toBe('esim')
    expect(pasaSim(F1, null)).toBe(true)
    expect(pasaSim(F1, 'esim')).toBe(false)
    expect(pasaSim(E1, 'esim')).toBe(true)
  })

  it('sin los dos tipos en el modelo no hay selector', () => {
    expect(pestanasSim([F1], false, false, null)).toBeNull()
    expect(pestanasSim([E1, E2], false, false, null)).toBeNull()
  })

  it('el selector cuenta el stock de la capacidad elegida; sin nada, apagado salvo con el interruptor si tiene algo', () => {
    expect(pestanasSim(todos, false, false, null)).toEqual([
      { sim: null, stock: 3, activa: true }, { sim: 'fisica', stock: 1, activa: true }, { sim: 'esim', stock: 2, activa: true },
    ])
    expect(pestanasSim(todos, false, false, '256GB')).toEqual([
      { sim: null, stock: 1, activa: true }, { sim: 'fisica', stock: 0, activa: false }, { sim: 'esim', stock: 1, activa: true },
    ])
    expect(pestanasSim([F1, E3], false, false, null)?.[2]).toEqual({ sim: 'esim', stock: 0, activa: false })
    expect(pestanasSim([F1, E3], true, false, null)?.[2]).toEqual({ sim: 'esim', stock: 0, activa: true })
  })

  it('las pestañas de capacidad con una SIM cuentan solo ese tipo y no desaparecen: las que se quedan sin nada, apagadas', () => {
    expect(pestanasCapacidad(todos, false, false, 'fisica')).toEqual([
      { capacidad: null, stock: 1, activa: true }, { capacidad: '128GB', stock: 1, activa: true }, { capacidad: '256GB', stock: 0, activa: false },
    ])
    expect(pestanasCapacidad(todos, false, false, 'esim')).toEqual([
      { capacidad: null, stock: 2, activa: true }, { capacidad: '128GB', stock: 1, activa: true }, { capacidad: '256GB', stock: 1, activa: true },
    ])
    expect(pestanasCapacidad(todos, false, false)).toEqual(pestanasCapacidad(todos, false, false, null))
  })
})
```

- [ ] **Step 2: Comprobar que fallan** (PowerShell)

Run: `npx vitest run src/modules/telefonos/stock/modelo.test.ts`
Expected: FAIL (`simDe is not a function` o error de import).

- [ ] **Step 3: Implementación.** En `modelo.ts`, justo después de `export type Pestana = …` (~línea 85):

```ts
/** 1.5.0 (spec «selector SIM física / eSIM»): el tipo de SIM de un móvil, de `esEsim` de NSYS. */
export type Sim = 'fisica' | 'esim'
/** Una pestaña del selector de SIM de la cabecera del modelo: `sim` null es «Todas»; `activa`, que tiene algo que enseñar. */
export type PestanaSim = { sim: Sim | null; stock: number; activa: boolean }

export const simDe = (m: MovilStock): Sim => (m.esEsim ? 'esim' : 'fisica')
/** ¿Es del tipo de SIM elegido? null («Todas») deja pasar todo. */
export const pasaSim = (m: MovilStock, sim: Sim | null): boolean => sim === null || simDe(m) === sim
```

Sustituir `pestanasCapacidad` entera por:

```ts
/** Las pestañas de la cabecera del modelo: «Todas» y una por capacidad que el espejo tiene del modelo, con su número de
 *  stock. La web no tiene un catálogo de capacidades: salen de todos los móviles del modelo que llegan al stock, cuenten o
 *  no. Sin stock, apagada; con el interruptor encendido se puede abrir si tiene algo que no cuenta (1.1.0: los reservados con «Ver reservados»).
 *  1.5.0: con una SIM elegida, los números y lo que se puede abrir son solo de ese tipo; las capacidades siguen siendo todas. */
export function pestanasCapacidad(todos: Movil[], verNoCuenta: boolean, verReservados = false, sim: Sim | null = null): Pestana[] {
  const deSim = todos.filter((m) => pasaSim(m, sim))
  const stock = deSim.filter(cuentaComoStock).length
  const conAlgo = (c: string | null) => deSim.some((m) => (c === null || capacidadDe(m) === c) && seVe(m, verNoCuenta, verReservados))
  const stockDe = new Map(capacidades(deSim).map((c) => [c.capacidad, c.stock]))
  return [
    { capacidad: null, stock, activa: stock > 0 || conAlgo(null) },
    ...capacidades(todos).map((c) => {
      const n = stockDe.get(c.capacidad) ?? 0
      return { capacidad: c.capacidad, stock: n, activa: n > 0 || conAlgo(c.capacidad) }
    }),
  ]
}

/** 1.5.0: el selector de SIM de la cabecera del modelo. null si el modelo no tiene de los dos tipos entre `todos` (los mismos de
 *  las pestañas de capacidad); si no, «Todas», «Física» y «eSIM» con su número de stock en la capacidad elegida, apagadas con la
 *  misma regla que las pestañas de capacidad. */
export function pestanasSim(todos: Movil[], verNoCuenta: boolean, verReservados: boolean, capacidad: string | null): PestanaSim[] | null {
  if (!todos.some((m) => m.esEsim) || todos.every((m) => m.esEsim)) return null
  const deCap = todos.filter((m) => capacidad === null || capacidadDe(m) === capacidad)
  return ([null, 'fisica', 'esim'] as const).map((sim) => {
    const xs = deCap.filter((m) => pasaSim(m, sim))
    const stock = xs.filter(cuentaComoStock).length
    return { sim, stock, activa: stock > 0 || xs.some((m) => seVe(m, verNoCuenta, verReservados)) }
  })
}
```

- [ ] **Step 4: Comprobar que pasan** (PowerShell)

Run: `npx vitest run src/modules/telefonos/stock/modelo.test.ts`
Expected: PASS, también los tests de siempre de `pestanasCapacidad`.

- [ ] **Step 5: Commit** (Bash, en el worktree)

```bash
git add src/modules/telefonos/stock/modelo.ts src/modules/telefonos/stock/modelo.test.ts
git commit -m "feat(stock): reglas de la SIM física / eSIM y pestañas de capacidad por SIM (1.5.0)"
```

---

### Task 2: El buscador de SKU elige la SIM

**Files:**
- Modify: `src/modules/telefonos/stock/buscador.ts` (import de la línea 1, `Destino` en la línea 9, `aplicarSku` y `resolverEnter`)
- Test: `src/modules/telefonos/stock/buscador.test.ts`

**Interfaces:**
- Consumes: `Sim`, `simDe` de `./modelo` (Task 1).
- Produces: `export type Destino = { modelo: string; capacidad: string | null; sku: FiltroSku | null; sim?: Sim | null }`. `sim` **sin poner** (`undefined`) = la SIM se queda si es el mismo modelo y vuelve a «Todas» si es otro; `null` = «Todas»; `'fisica'`/`'esim'` = esa. `aplicarSku` y `resolverEnter` la ponen siempre.

- [ ] **Step 1: Tests que fallan.** En `buscador.test.ts`:

1. En **todas** las expectativas con `destino:` que ya existen (líneas ~44, 49, 50, 52, 62 y 63), añadir `sim: null` detrás de `capacidad`. Por ejemplo, la de la línea 62 queda:

```ts
    expect(resolverEnter(LISTA, MOVILES, '14')).toEqual({ destino: { modelo: 'iPhone 14', capacidad: null, sim: null, sku: null } })
```

y la de la línea 44:

```ts
      destino: { modelo: 'iPhone 13 Pro', capacidad: '128GB', sim: null, sku: { texto: 'i13PRO128GrafitoA', exacto: true } },
```

2. Añadir dentro del `describe`, al final:

```ts
  it('1.5.0: si todos los móviles del SKU son de un tipo de SIM y el modelo tiene de los dos, también elige ese tipo', () => {
    const c = (p: Parameters<typeof visto>[0]) => visto({ modelo: '14', modeloMaestro: '14', ...p })
    const xs = [
      c({ imeiSn: '350000000000301', sku: 'i14128AzulA' }),
      c({ imeiSn: '350000000000302', sku: 'i14128RosaA', esEsim: true }),
      c({ imeiSn: '350000000000303', sku: 'i14256AzulA', capacidad: '256GB', esEsim: true }),
    ]
    expect(aplicarSku(xs, 'i14256', false)).toEqual({
      destino: { modelo: 'iPhone 14', capacidad: '256GB', sim: 'esim', sku: { texto: 'i14256', exacto: false } },
    })
    expect(aplicarSku(xs, 'i14128AzulA', true)).toEqual({
      destino: { modelo: 'iPhone 14', capacidad: '128GB', sim: 'fisica', sku: { texto: 'i14128AzulA', exacto: true } },
    })
    expect(aplicarSku(xs, 'i14128', false), 'mezclados: Todas').toEqual({
      destino: { modelo: 'iPhone 14', capacidad: '128GB', sim: null, sku: { texto: 'i14128', exacto: false } },
    })
    expect(aplicarSku([xs[1], xs[2]], 'i14256', false), 'modelo solo eSIM: sin selector, Todas').toEqual({
      destino: { modelo: 'iPhone 14', capacidad: '256GB', sim: null, sku: { texto: 'i14256', exacto: false } },
    })
  })
```

- [ ] **Step 2: Comprobar que fallan** (PowerShell)

Run: `npx vitest run src/modules/telefonos/stock/buscador.test.ts`
Expected: FAIL (falta `sim` en los destinos).

- [ ] **Step 3: Implementación.** En `buscador.ts`:

Línea 1:

```ts
import { capacidadDe, cuentaComoStock, modeloDe, normalizar, simDe, type FiltroSku, type ModeloLista, type Movil, type Sim } from './modelo'
```

`Destino` (línea 8-9):

```ts
/** Adónde lleva el buscador: un modelo, su pestaña de capacidad (null = «Todas») y el filtro de SKU. 1.5.0: `sim`, la pestaña de
 *  SIM (null = «Todas»); sin poner, se queda la de ahora si es el mismo modelo y vuelve a «Todas» si es otro. */
export type Destino = { modelo: string; capacidad: string | null; sku: FiltroSku | null; sim?: Sim | null }
```

En `aplicarSku`, cambiar el comentario y el `return` final:

```ts
/** Filtrar por SKU: los móviles en stock con ese SKU (exacto) o que empiezan por lo escrito. Si son de un modelo, lo abre;
 *  si además son de una capacidad, también la elige; 1.5.0: y si son de un tipo de SIM y el modelo tiene de los dos, ese tipo.
 *  Si algún SKU es igual a lo escrito, el filtro es ese SKU exacto. */
export function aplicarSku(moviles: Movil[], texto: string, exacto: boolean): Resultado {
  const q = normalizar(texto)
  const xs = moviles.filter(enStockConSku).filter((m) => (exacto ? normalizar(m.sku) === q : normalizar(m.sku).startsWith(q)))
  if (xs.length === 0) return { aviso: 'Ningún móvil en stock tiene un SKU que empiece así' }
  const modelos = new Set(xs.map(modeloDe))
  if (modelos.size > 1) return { aviso: `Hay SKU de ${modelos.size} modelos que empiezan así: elige uno o escribe más` }
  const modelo = modeloDe(xs[0])
  const capacidades = new Set(xs.map(capacidadDe))
  const sims = new Set(xs.map(simDe))
  const delModelo = moviles.filter((m) => modeloDe(m) === modelo)
  const mixto = delModelo.some((m) => m.esEsim) && delModelo.some((m) => !m.esEsim)
  const igual = xs.find((m) => normalizar(m.sku) === q)
  return {
    destino: {
      modelo,
      capacidad: capacidades.size === 1 ? [...capacidades][0] : null,
      sim: mixto && sims.size === 1 ? [...sims][0] : null,
      sku: igual ? { texto: igual.sku, exacto: true } : { texto: texto.trim(), exacto: false },
    },
  }
}
```

En `resolverEnter`, la línea del modelo exacto:

```ts
  if (exacto && !algunSku) return { destino: { modelo: exacto.clave, capacidad: null, sim: null, sku: null } }
```

- [ ] **Step 4: Comprobar que pasan** (PowerShell)

Run: `npx vitest run src/modules/telefonos/stock/buscador.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit** (Bash)

```bash
git add src/modules/telefonos/stock/buscador.ts src/modules/telefonos/stock/buscador.test.ts
git commit -m "feat(stock): el buscador de SKU elige también la SIM si es de un solo tipo (1.5.0)"
```

---

### Task 3: El selector en la pantalla

**Files:**
- Create: `src/modules/telefonos/stock/SelectorSim.tsx`
- Modify: `src/modules/telefonos/stock/estado.ts` (tipo `EstadoStock` y valor inicial)
- Modify: `src/modules/telefonos/stock/StockTelefonosPage.tsx` (imports, cálculo de `pestanas`/`capacidad`, `abrirModelo`, `delModelo`, `nReservados`, cabecera del modelo)
- Test: `src/modules/telefonos/stock/StockTelefonosPage.test.tsx`

**Interfaces:**
- Consumes: `Sim`, `PestanaSim`, `pasaSim`, `pestanasSim`, `pestanasCapacidad(…, sim)` (Task 1); `Destino.sim` (Task 2).
- Produces: `export function SelectorSim(props: { pestanas: PestanaSim[]; elegida: Sim | null; onElegir: (sim: Sim | null) => void })`; `EstadoStock.sim: Sim | null`.

- [ ] **Step 1: Tests que fallan.** Al final de `StockTelefonosPage.test.tsx`:

```tsx
describe('1.5.0: selector SIM física / eSIM', () => {
  // iPhone 14: 101 física (128GB, Azul); eSIM 102 (128GB, Rosa), 103 y 104 (256GB, Azul). iPhone 13: 105, solo física.
  const MIXTO = [
    movil({ imeiSn: '350000000000101', modelo: '14', modeloMaestro: '14', color: 'Azul', sku: 'i14128AzulA', dias: 1 }),
    movil({ imeiSn: '350000000000102', modelo: '14', modeloMaestro: '14', color: 'Rosa', esEsim: true, sku: 'i14128RosaA', dias: 2 }),
    movil({ imeiSn: '350000000000103', modelo: '14', modeloMaestro: '14', capacidad: '256GB', color: 'Azul', esEsim: true, sku: 'i14256AzulA', dias: 3 }),
    movil({ imeiSn: '350000000000104', modelo: '14', modeloMaestro: '14', capacidad: '256GB', color: 'Azul', esEsim: true, sku: 'i14256AzulA', dias: 4 }),
    movil({ imeiSn: '350000000000105', color: 'Azul', sku: 'i13128AzulA', dias: 5 }),
  ]
  beforeEach(() => {
    server.use(http.get('*/api/stock-telefonos', () => HttpResponse.json(MIXTO)))
  })
  const grupoSim = () => screen.queryByRole('group', { name: 'Tipo de SIM' })
  const imeis = () => filas().map(imeiDe).sort()

  it('sale con un modelo que tiene de los dos tipos, con sus números, y no con uno de un solo tipo', async () => {
    const user = userEvent.setup()
    abrir()
    await primeraFila()
    expect(screen.getByRole('heading', { level: 2, name: 'iPhone 14' })).toBeInTheDocument()
    const g = grupoSim()!
    expect(within(g).getByRole('button', { name: 'Todas las SIM: 4' })).toHaveAttribute('aria-pressed', 'true')
    expect(within(g).getByRole('button', { name: 'SIM física: 1' })).toHaveTextContent('Física1')
    expect(within(g).getByRole('button', { name: 'eSIM: 3' })).toHaveTextContent('eSIM3')
    await user.click(screen.getByRole('button', { name: 'iPhone 13: 1 en stock' }))
    expect(grupoSim()).not.toBeInTheDocument()
  })

  it('eSIM filtra la tabla y los números de capacidad; cambiar de capacidad la mantiene', async () => {
    const user = userEvent.setup()
    abrir()
    await primeraFila()
    await user.click(screen.getByRole('button', { name: 'eSIM: 3' }))
    expect(imeis()).toEqual(['350000000000102', '350000000000103', '350000000000104'])
    expect(screen.getByText('3 móviles')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Todas: 3' })).toHaveAttribute('aria-pressed', 'true')
    expect(screen.getByRole('button', { name: '128 GB: 1' })).toBeEnabled()
    await user.click(screen.getByRole('button', { name: '256 GB: 2' }))
    expect(screen.getByRole('button', { name: 'eSIM: 2' })).toHaveAttribute('aria-pressed', 'true')
    expect(screen.getByRole('button', { name: 'SIM física: 0' })).toBeDisabled()
    expect(imeis()).toEqual(['350000000000103', '350000000000104'])
  })

  it('cambiar de SIM mantiene los filtros; abrir otro modelo vuelve a «Todas»', async () => {
    const user = userEvent.setup()
    abrir()
    await primeraFila()
    await user.click(colorAzul())
    expect(screen.getByRole('button', { name: 'Quitar filtros (1)' })).toBeInTheDocument()
    await user.click(screen.getByRole('button', { name: 'eSIM: 3' }))
    expect(screen.getByRole('button', { name: 'Quitar filtros (1)' })).toBeInTheDocument()
    expect(imeis()).toEqual(['350000000000103', '350000000000104'])
    await user.click(screen.getByRole('button', { name: 'iPhone 13: 1 en stock' }))
    await user.click(screen.getByRole('button', { name: 'iPhone 14: 4 en stock' }))
    expect(screen.getByRole('button', { name: 'Todas las SIM: 4' })).toHaveAttribute('aria-pressed', 'true')
    expect(filas()).toHaveLength(4)
  })

  it('un SKU del buscador que solo es eSIM abre su capacidad con eSIM', async () => {
    const user = userEvent.setup()
    abrir()
    await primeraFila()
    await user.type(screen.getByRole('textbox', { name: 'Buscar modelo o SKU' }), 'i14256')
    await user.keyboard('{Enter}')
    expect(screen.getByRole('button', { name: '256 GB: 2' })).toHaveAttribute('aria-pressed', 'true')
    expect(screen.getByRole('button', { name: 'eSIM: 2' })).toHaveAttribute('aria-pressed', 'true')
  })

  it('al volver de un móvil sigue la SIM elegida', async () => {
    const user = userEvent.setup()
    const primera = abrir()
    await primeraFila()
    await user.click(screen.getByRole('button', { name: 'eSIM: 3' }))
    await user.click(screen.getAllByRole('button', { name: /^Abrir / })[0])
    expect(await screen.findByText(/^Detalle del IMEI/)).toBeInTheDocument()
    primera.unmount()

    abrir()
    expect(await screen.findByRole('button', { name: 'eSIM: 3' })).toHaveAttribute('aria-pressed', 'true')
    expect(filas()).toHaveLength(3)
  })
})
```

- [ ] **Step 2: Comprobar que fallan** (PowerShell)

Run: `npx vitest run src/modules/telefonos/stock/StockTelefonosPage.test.tsx -t "1.5.0"`
Expected: FAIL (no hay grupo «Tipo de SIM»).

- [ ] **Step 3: El componente.** Crear `src/modules/telefonos/stock/SelectorSim.tsx`:

```tsx
import { cn } from '@/shared/lib/utils'
import type { PestanaSim, Sim } from './modelo'

type Props = { pestanas: PestanaSim[]; elegida: Sim | null; onElegir: (sim: Sim | null) => void }

const TEXTO = { todas: 'Todas', fisica: 'Física', esim: 'eSIM' } as const
const NOMBRE = { todas: 'Todas las SIM', fisica: 'SIM física', esim: 'eSIM' } as const

/** 1.5.0 (spec «selector SIM física / eSIM»): «SIM: Todas · Física · eSIM» detrás de las pestañas de capacidad, con su número de
 *  stock; sin nada que enseñar, apagado. Mismo aspecto que `PestanasCapacidad`; eSIM en su color (cian oscuro). */
export function SelectorSim({ pestanas, elegida, onElegir }: Props) {
  return (
    <div className="flex items-center gap-1.5">
      <span className="text-[11px] font-bold tracking-wide text-azul-gris">SIM</span>
      <div role="group" aria-label="Tipo de SIM" className="flex overflow-hidden rounded-lg border border-borde-input">
        {pestanas.map((p) => {
          const k = p.sim ?? 'todas'
          const on = p.sim === elegida
          const esim = p.sim === 'esim'
          return (
            <button key={k} type="button" aria-label={`${NOMBRE[k]}: ${p.stock}`} aria-pressed={on} disabled={!p.activa}
              onClick={() => onElegir(p.sim)}
              className={cn('cursor-pointer border-r border-borde-input px-3 py-1 text-[12px] font-semibold whitespace-nowrap last:border-r-0',
                on ? cn('text-superficie', esim ? 'bg-[#0e7490]' : 'bg-azul-noche')
                  : cn('bg-superficie hover:bg-seleccion-suave', esim ? 'text-[#0e7490]' : 'text-azul-medio'),
                'disabled:cursor-default disabled:text-texto-suave disabled:hover:bg-superficie')}>
              {TEXTO[k]}
              <span className={cn('ml-1', on ? (esim ? 'text-[#c8eef5]' : 'text-[#c9d3e6]') : esim ? 'text-[#0e7490]' : 'text-azul-gris')}>{p.stock}</span>
            </button>
          )
        })}
      </div>
    </div>
  )
}
```

- [ ] **Step 4: El store.** En `estado.ts`:

Import (línea 3):

```ts
import { FILTROS_VACIOS, type FiltroSku, type Filtros, type Sim } from './modelo'
```

En `EstadoStock`, debajo de `capacidad: string | null`:

```ts
  /** 1.5.0: la pestaña de SIM del modelo elegido; null es «Todas». No forma parte de la clave de los filtros: cambiarla no los
   *  borra. */
  sim: Sim | null
```

En el valor inicial de `estadoStockTelefonos`, detrás de `capacidad: null,`: `sim: null,`.

- [ ] **Step 5: La página.** En `StockTelefonosPage.tsx`:

1. Imports: añadir `pasaSim, pestanasSim` y `type Sim` al import de `./modelo` (línea ~19-20) e `import { SelectorSim } from './SelectorSim'` junto al de `PestanasCapacidad`.

2. En la desestructuración del store (línea ~44), añadir `sim: simElegida` detrás de `capacidad: capacidadElegida`.

3. Sustituir las líneas de `pestanas` y `capacidad` (~60-62):

```tsx
  const pestanas = pestanasCapacidad(todos, verNoCuenta, verReservados)
  const capacidad = modelo !== null && modelo.clave === elegido && pestanas.some((p) => p.capacidad !== null && p.capacidad === capacidadElegida && p.activa)
    ? capacidadElegida : null
```

por:

```tsx
  // 1.5.0: la SIM se valida con todas las capacidades; las pestañas de capacidad, con la SIM; y el selector, con la capacidad.
  const mismoModelo = modelo !== null && modelo.clave === elegido
  const simsDelModelo = pestanasSim(todos, verNoCuenta, verReservados, null)
  const sim = mismoModelo && simsDelModelo?.some((p) => p.sim !== null && p.sim === simElegida && p.activa) ? simElegida : null
  const pestanas = pestanasCapacidad(todos, verNoCuenta, verReservados, sim)
  const capacidad = mismoModelo && pestanas.some((p) => p.capacidad !== null && p.capacidad === capacidadElegida && p.activa)
    ? capacidadElegida : null
  const pestanasDeSim = pestanasSim(todos, verNoCuenta, verReservados, capacidad)
```

4. Sustituir `abrirModelo` entero por:

```tsx
  const abrirModelo = (d: Destino) => {
    // 1.5.0: sin SIM en el destino, se queda la de ahora en el mismo modelo y vuelve a «Todas» en otro.
    const simNueva = d.sim !== undefined ? d.sim : d.modelo === modelo?.clave ? sim : null
    // Volver a pulsar lo que ya está abierto no borra sus filtros; elegir un SKU sí los cambia.
    if (d.sku === null && d.modelo === modelo?.clave && d.capacidad === capacidad && simNueva === sim) return
    // 0.9.28: la columna «Cap.» solo está con «Todas»; al elegir una capacidad, un orden por «Cap.» se quita.
    setEstado((e) => ({ ...e, ordenMoviles: d.capacidad === null ? e.ordenMoviles : e.ordenMoviles.filter((o) => o.id !== 'capacidad'), elegido: d.modelo, capacidad: d.capacidad, sim: simNueva, filtrosDe: { clave: claveFiltros(d.modelo, d.capacidad), filtros: FILTROS_VACIOS, sku: d.sku } }))
  }
  // 1.5.0: cambiar de SIM no toca los filtros (su clave es el modelo y la capacidad). Fija también el modelo y la capacidad que se
  // ven, por si el modelo abierto es el primero de la lista sin haberlo elegido.
  const elegirSim = (s: Sim | null) => {
    if (modelo) setEstado((e) => ({ ...e, elegido: modelo.clave, capacidad, sim: s }))
  }
```

5. `delModelo` (~línea 72-75):

```tsx
  const delModelo = useMemo(
    () => (modelo?.moviles ?? []).filter((m) => (capacidad === null || capacidadDe(m) === capacidad) && pasaSim(m, sim) && pasaSku(m, sku)),
    [modelo, capacidad, sim, sku],
  )
```

6. `nReservados` (~línea 80-83):

```tsx
  const nReservados = useMemo(
    () => todos.filter((m) => esReservado(m) && (capacidad === null || capacidadDe(m) === capacidad) && pasaSim(m, sim) && pasaSku(m, sku) && pasa(m, filtros)).length,
    [todos, capacidad, sim, sku, filtros],
  )
```

7. En la cabecera del modelo, justo detrás de `<PestanasCapacidad … />`:

```tsx
                {pestanasDeSim && <SelectorSim pestanas={pestanasDeSim} elegida={sim} onElegir={elegirSim} />}
```

- [ ] **Step 6: Comprobar que pasan** (PowerShell)

Run: `npx vitest run src/modules/telefonos/stock`
Expected: PASS todo `stock` (los tests nuevos y los de siempre).

- [ ] **Step 7: Lint y tipos** (PowerShell)

Run: `npm run lint; npm run typecheck`
Expected: sin errores.

- [ ] **Step 8: Commit** (Bash)

```bash
git add src/modules/telefonos/stock/SelectorSim.tsx src/modules/telefonos/stock/estado.ts src/modules/telefonos/stock/StockTelefonosPage.tsx src/modules/telefonos/stock/StockTelefonosPage.test.tsx
git commit -m "feat(stock): selector SIM física / eSIM en la cabecera del modelo (1.5.0)"
```

---

### Task 4: Versión, comprobación completa y vista en el navegador

**Files:**
- Modify: `package.json` y `package-lock.json` (versión)
- Modify: `CHANGELOG.md`

- [ ] **Step 1: Número** (PowerShell)

```powershell
npm version 1.5.0 --no-git-tag-version
```

Expected: `v1.5.0`; `package.json` y `package-lock.json` con `"version": "1.5.0"`.

- [ ] **Step 2: CHANGELOG.** En `CHANGELOG.md`, encima de `## [1.3.1]` (si la 1.4.0 ya estuviera en `main` al mergear, esta entrada va encima de la suya):

```markdown
## [1.5.0] - 2026-12-09 — Stock de teléfonos: selector SIM física / eSIM

- En la cabecera del modelo, detrás de las pestañas de capacidad, «SIM: Todas · Física · eSIM» con su número de stock. Solo sale si
  el modelo tiene móviles de los dos tipos. Se combina con la capacidad (los números de cada uno cuentan con lo elegido en el otro)
  y filtra la tabla color × grado, los filtros, el contador, la tabla y el número de «Ver reservados».
- Cambiar de SIM no borra los filtros; abrir otro modelo vuelve a «Todas»; cambiar de capacidad la mantiene. El buscador de SKU
  elige también la SIM si todos los móviles del SKU son de un tipo. Solo web: el servidor ya mandaba `esEsim`.
```

- [ ] **Step 3: Todo** (PowerShell)

Run: `npm run check`
Expected: lint, tipos y tests en verde, salvo el fallo preexistente conocido de `PedidosFiltros.test.tsx` (decirlo en el informe si sale; cualquier otro fallo hay que mirarlo).

- [ ] **Step 4: Verlo en el navegador.** Levantar la web contra el servidor de desarrollo o con datos simulados, como en las versiones anteriores (skill `run` si no se sabe cómo), abrir «Stock de teléfonos» y un modelo con eSIM, y comparar con el prototipo (`docs/superpowers/specs/assets/2026-12-09-stock-selector-sim-prototipo.html`, opción A). Si no se puede levantar, decirlo en el informe; no dar la pantalla por buena sin verla.

- [ ] **Step 5: Commit** (Bash)

```bash
git add package.json package-lock.json CHANGELOG.md
git commit -m "chore: 1.5.0 (selector SIM física / eSIM en Stock de teléfonos)"
```

---

### Task 5: Documentación viva (raíz, rama `docs_sim_esim`)

**Files** (rutas de la raíz `C:/Users/dev/Documents/ProgramaReparaciones`):
- Create: `docs/modulos/stock-telefonos.md`
- Modify: `docs/README.md` (índice de módulos)
- Modify (privado, fuera del repo): `C:/Users/dev/Documents/Apuntes/versiones.md`

- [ ] **Step 1: Documento del módulo.** Hoy no existe documento de «Stock de teléfonos». Crear `docs/modulos/stock-telefonos.md` corto, genérico (sin nombres ni datos de la empresa) y vivo, con al menos:
  - Qué es la pantalla (vistas «Móviles», «Por pasar a NSYS» y «Qué revisar») y de dónde salen los datos (espejo de NSYS + trabajos del taller + reservas de Pedidos, `GET /api/stock-telefonos`).
  - Qué cuenta como stock (`estado === 'STOCK'`) y los interruptores «Ver también lo que no cuenta» y «Ver reservados».
  - La vista «Móviles»: columna lateral → modelo → **capacidad × SIM** → SKU y filtros → tabla, con las reglas de esta spec (números cruzados, cuándo sale el selector, cuándo vuelve a «Todas», el buscador de SKU).
  - Un diagrama Mermaid del filtrado:

````markdown
```mermaid
flowchart LR
  S[Móviles del espejo] --> M[Modelo<br/>columna lateral]
  M --> C[Capacidad<br/>pestañas]
  M --> SIM[SIM<br/>Todas · Física · eSIM]
  C --> D[delModelo]
  SIM --> D
  K[SKU del buscador] --> D
  D --> F[Filtros y<br/>tabla color × grado]
  F --> T[Tabla de móviles]
  D --> R[Número de «Ver reservados»]
```
````

  - Enlace a esta spec y al prototipo, como historia.

- [ ] **Step 2: Índice.** En `docs/README.md`, en la lista de `modulos/`, debajo de la línea de `pedidos.md`:

```markdown
   - [modulos/stock-telefonos.md](modulos/stock-telefonos.md): Teléfonos › Stock de teléfonos (vista de móviles por modelo,
     capacidad y SIM, «Por pasar a NSYS» y «Qué revisar»).
```

- [ ] **Step 3: Registro de versiones.** En `Apuntes/versiones.md`, la fila de la 1.5.0: estado **«En rama (local), sin subir»** con el commit final de la web (`git -C /c/Users/dev/Documents/wt/web-sim-esim rev-parse --short HEAD`).

- [ ] **Step 4: Commit de la raíz** (Bash)

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git add docs/modulos/stock-telefonos.md docs/README.md docs/superpowers/plans/2026-12-09-stock-selector-sim.md
git commit -m "docs: módulo Stock de teléfonos con el selector SIM (1.5.0)"
```

- [ ] **Step 5: Parar y avisar.** Informe al usuario: commits de la web y de la raíz, resultado de `npm run check`, lo visto en el navegador. **No** hacer merge, push, tags, gitlinks ni preprod: eso va después y con su confirmación (preprod tiene turno en `versiones.md`; ahora la ocupa la 1.4.0).
