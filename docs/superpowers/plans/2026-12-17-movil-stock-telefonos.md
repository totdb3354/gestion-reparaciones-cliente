# Móvil, fase 1: Stock de teléfonos (y el detalle del IMEI) en el móvil — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** en el móvil (< 768 px), Stock de teléfonos se usa por pasos (modelos → un modelo con su tabla color × grado, una hoja de filtros y los móviles en tarjetas), «Por pasar a NSYS» y «Qué revisar» van en tarjetas, y el detalle del IMEI se ve en columna con sus trabajos en tarjetas; el escritorio no cambia un píxel.

**Architecture:** cada parte usa `useEsMovil()` (1.9.0) para pintar la vista de siempre o la del móvil, con los mismos datos, cálculos, mutaciones y estado de la página. Lo que comparten la tabla y la tarjeta sale una vez: las celdas de un móvil (`CeldasStock.tsx`), el orden de la tabla (`ordenMoviles.ts`), las columnas de cada lista de «Por pasar» (`Columna<T>`) y las opciones del menú de un trabajo (`opcionesHistorial`). Lo único nuevo en el store es `pasoMovil`. Los retoques de los componentes que también pinta el escritorio van con clases `max-md:`.

**Tech Stack:** React 19, Tailwind 4, Radix (`radix-ui`), react-router 7, TanStack Query/Table, Vitest + Testing Library + MSW, Playwright local con API falsa.

**Spec:** `docs/superpowers/specs/2026-12-17-movil-stock-telefonos-design.md` (raíz). Prototipo: `docs/superpowers/specs/assets/2026-12-17-movil-stock-telefonos-prototipo.html`.

## Global Constraints

- Frontera: **768 px** (`useEsMovil()` de `src/shared/lib/movil.ts`). Por debajo, la vista del móvil; por encima, la de siempre. Se pinta **una de las dos**, nunca las dos.
- **El escritorio no cambia ni un píxel ni de comportamiento.** Clases nuevas en componentes que también pinta el escritorio, solo con `max-md:`; las existentes no se quitan ni se cambian. Lo que se mueva de fichero (celdas, orden, columnas, opciones del menú) da exactamente el mismo HTML y el mismo comportamiento. Los componentes que solo pinta el móvil (`MovilesMovil`, `TarjetaMovil`, `HojaFiltros`, `TarjetaFila`, `TrabajosMovil`) llevan clases normales.
- **No cambia la lógica:** `useStockTelefonos`, `usePorPasarTarjetas`, las mutaciones de `../api`, `modelo.ts`, `porPasar.ts`, `queRevisar.ts` y `abrirModelo` no se tocan. Lo único nuevo en el store es `pasoMovil: 'modelos' | 'modelo'`, que el escritorio no lee.
- Prueba visual de escritorio: **0 píxeles** (`maxDiffPixels: 0`) a 1280, 1366 y 1920; referencia nueva sacada en la Task 1 (antes de tocar la web) en `C:/Users/dev/Documents/capturas-escritorio/v1.12.0`, **fuera del repo**. **78 capturas** (26 por ancho). Nunca `--update-snapshots` después de la Task 1.
- Las pruebas unitarias de escritorio que ya existen **no se cambian** (en jsdom no hay `matchMedia`: cuenta como escritorio).
- En el móvil: botones de al menos **44 px** de alto (los de dentro de las tarjetas de arriba de «Por pasar», 36 px); campos de texto a **16 px** (`text-base`).
- Nombres accesibles de siempre: «Abrir {IMEI}», «Hecho {IMEI}», «Deshacer Hecho de {IMEI}», «Descartar {IMEI}», «Ignorar {IMEI}», «Corregir {IMEI}», «Revisado {idRep} de {IMEI}», «Copiar IMEIs para {caja}», «Más acciones», «Ver también lo que no cuenta como stock», «Ver reservados (n)».
- Datos de prueba inventados (IMEIs «3500…», «Técnico A», «CLIENTE DEMO»). Repos públicos: nada privado.
- Versión: **1.16.0** (puesta en la Task 10 como 1.15.0, renumerada el 19/12; hasta entonces, sin número). Commits sin `Co-Authored-By`. Rama `dev_movil_stock` en la web. No merge, push ni tag sin confirmación.
- Comandos de la web desde el worktree `C:/Users/dev/Documents/wt/web-movil-stock`, en Bash (Git Bash). Con la CPU cargada, Vitest puede dar falsos fallos por tiempo: `npx vitest run <ficheros> --testTimeout=60000 --maxWorkers=3`.
- Playwright local: antes de cada pasada, nada escuchando en el 5199 (`netstat -ano | grep 5199`). Si el `webServer` de la configuración no arranca (ERR_CONNECTION_REFUSED desde un shell en segundo plano), compilar y servir a mano: `npx vite build && npx vite preview --port 5199 --strictPort` en segundo plano, pasar las pruebas y parar **solo ese proceso** al acabar.
- Prueba visual de escritorio (se repite al final de cada tarea que toca `src/`): `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.12.0 npx playwright test -c playwright.local.config.ts escritorio-intacto` → **78 passed**. Con la compilación nueva (si se sirve a mano, volver a compilar antes).
- Línea base de la suite: lint 0 errores / 7 avisos; Vitest con un único fallo preexistente (`PedidosFiltros` «con menos de 2 caracteres…»).

## Ficheros

| Fichero (web, `src/modules/telefonos/stock/` salvo otra ruta) | Qué hace |
|---|---|
| `tests/local/stockFalso.ts` (nuevo) | Stock, tarjetas de «Por pasar», ficha y trabajos inventados |
| `tests/local/apiFalsa.ts` | Opción nueva `stock` |
| `tests/local/escritorio-intacto.spec.ts` | + Stock de teléfonos en sus tres vistas y el detalle del IMEI (4 capturas por ancho) |
| `ordenMoviles.ts` (nuevo, + test) | El orden de la tabla de móviles: lo usan la tabla y las tarjetas |
| `CeldasStock.tsx` (nuevo) | Color, grado, SKU y ubicación de un móvil (salen de `columnas.tsx`) |
| `columnas.tsx` | Usa los dos anteriores (mismo resultado) |
| `InterruptoresStock.tsx` (nuevo) | Los dos interruptores (salen de la página) |
| `estado.ts` (+ test) | `pasoMovil` |
| `TarjetaMovil.tsx` (nuevo, + test) | Un móvil en tarjeta |
| `HojaFiltros.tsx` (nuevo, + test) | La hoja «Filtros» del móvil |
| `MovilesMovil.tsx` (nuevo) | «Móviles» en el móvil: paso Modelos y paso de un modelo |
| `StockTelefonosPage.tsx` (+ `StockTelefonosPage.movil.test.tsx`) | `useEsMovil()`; cabecera con `max-md:` |
| `ListaModelos.tsx`, `BuscadorModelo.tsx`, `BuscadorImei.tsx`, `PestanasCapacidad.tsx`, `SelectorSim.tsx`, `MatrizColorGrado.tsx` | Clases `max-md:` |
| `TarjetaFila.tsx` (nuevo) | `Columna<T>`, la tarjeta de una fila de «Por pasar» y su lista |
| `ListasPorPasar.tsx` | Columnas una vez; tabla o tarjetas |
| `CeldaHecho.tsx`, `EnlaceIgnorar.tsx`, `TarjetasNsys.tsx`, `PorPasarNsys.tsx` (+ `PorPasarNsys.movil.test.tsx`) | Clases `max-md:` |
| `VistaQueRevisar.tsx` (+ `VistaQueRevisar.movil.test.tsx`) | Grupos en tarjetas que se abren; «Ordenar» |
| `src/modules/taller/lib/opcionesHistorial.ts` (nuevo, + test) | Las opciones del menú de un trabajo |
| `src/modules/taller/componentes/MenuHistorial.tsx` | Las saca de `opcionesHistorial` (mismo menú) |
| `src/modules/taller/imeis/TrabajosMovil.tsx` (nuevo) | Trabajos en tarjetas con «⋯» |
| `src/modules/taller/imeis/ImeiDetallePage.tsx` (+ `ImeiDetallePage.movil.test.tsx`), `FichaMovil.tsx`, `BarraFiltrosImeis.tsx` | `useEsMovil()`; clases `max-md:` |
| `tests/local/movil-stock.spec.ts` (nuevo) | Playwright en el móvil |

---

### Task 0: Worktree y rama

**Files:** ninguno.

- [ ] **Step 1: Worktree de la web desde la rama de la 1.12.0**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch origin --tags
git log --oneline -1 origin/main
git log --oneline -1 origin/dev_movil_formulario
```

Si `origin/main` ya tiene la 1.12.0 (tag `v1.12.0` o el commit `c3c934d` dentro de `main`), la rama sale de `origin/main`; si no, de `origin/dev_movil_formulario` (`c3c934d`):

```bash
git worktree add -b dev_movil_stock ../../wt/web-movil-stock origin/dev_movil_formulario   # o origin/main
cd ../../wt/web-movil-stock && npm ci
```

Expected: `git log --oneline -1` es `c3c934d` (o el `main` con la 1.12.0). Anotar el commit: la referencia visual sale de él.

- [ ] **Step 2: Línea base**

Run: `npm run check` (si hay fallos por tiempo: `npx vitest run --testTimeout=60000 --maxWorkers=3`).
Expected: lint 0 errores / 7 avisos; typecheck OK; Vitest con el único fallo de `PedidosFiltros`. Apuntar el número de tests.

- [ ] **Step 3: Registro**

En `C:/Users/dev/Documents/Apuntes/versiones.md`, en la línea «sin número» de Stock de teléfonos en el móvil: «**En rama** (worktree `wt/web-movil-stock`, sale de `<commit>`)».

---

### Task 1: Stock falso y referencia visual del escritorio

**No cambia nada de la web.** Prepara el stock en la API falsa, añade Stock de teléfonos con datos y el detalle del IMEI a la prueba visual de escritorio y saca la referencia con el código de la Task 0.

**Files:**
- Create: `tests/local/stockFalso.ts`
- Modify: `tests/local/apiFalsa.ts`
- Modify: `tests/local/escritorio-intacto.spec.ts`

**Interfaces:**
- Consumes: `fichaMovil()` y `resumen()` de `src/modules/taller/test/fabrica.ts` (solo importa tipos de `@/`: Playwright no resuelve el alias, por eso el stock de teléfonos va escrito aquí y no sale de `src/modules/telefonos/test/fabrica.ts`).
- Produces: `prepararApiFalsa(page, { …lo de antes, stock?: StockFalso })`; `type StockFalso`; `STOCK_FALSO` e `IMEI_DETALLE` en `tests/local/stockFalso.ts`. Los usa la Task 9.

- [ ] **Step 1: Datos** — crear `tests/local/stockFalso.ts`:

```ts
import type { FilaAltaNsys, FilaCajaNsys, FilaColorNsys, FilaGradoNsys, FilaRevisarNsys, MovilStock, PorQueTaller } from '../../src/shared/api/client'
import { fichaMovil, resumen } from '../../src/modules/taller/test/fabrica'

// Stock de teléfonos inventado para las pruebas locales (IMEIs sintéticos «3500…», nombres genéricos). iPhone 13 de 128 GB y de
// 256 GB en varios colores y grados, un reservado (de pedido) y uno que no cuenta; un iPhone 14. Rosa 128 y Morado 256 solo tienen
// «n/a» (salen en «Revisar sin grado») y Verde 128 solo un B (sale en «Subir B a A").
const movil = (p: Partial<MovilStock>): MovilStock => ({
  imeiSn: '350000000000101', lote: 'BT-9001', modelo: '13', modeloMaestro: '13', capacidad: '128GB', color: 'Azul', grado: 'A',
  bateriaNueva: false, esEsim: false, sku: 'i13128AzulA', ubicacion: 'Caja · Listos', estado: 'STOCK', dias: 6, trabajos: [],
  colorNsys: null, gradoNsys: null, skuNsys: null, reserva: null, ...p,
})

export const IMEI_DETALLE = '350000000000101'

const MOVILES: MovilStock[] = [
  movil({ imeiSn: IMEI_DETALLE, dias: 2 }),
  movil({ imeiSn: '350000000000102', bateriaNueva: true, sku: 'i13128AzulA100', dias: 5 }),
  movil({ imeiSn: '350000000000103', color: 'Verde', grado: 'B', sku: 'i13128VerdeB', dias: 9 }),
  movil({ imeiSn: '350000000000104', color: 'Blanco', sku: 'i13128BlancoA', dias: 1 }),
  movil({ imeiSn: '350000000000105', color: 'Rosa', grado: 'n/a', sku: null, ubicacion: 'En revisión', dias: 4 }),
  movil({ imeiSn: '350000000000106', capacidad: '256GB', color: 'Negro', grado: 'A-', sku: 'i13256NegroA-', dias: 12 }),
  movil({ imeiSn: '350000000000107', capacidad: '256GB', color: 'Morado', grado: 'n/a', sku: null, dias: 3 }),
  movil({ imeiSn: '350000000000108', grado: 'n/a', sku: 'i13128AzulNA', ubicacion: 'Caja 7', estado: 'DE_PEDIDO', dias: 11,
    reserva: { pedido: '10482', cliente: 'CLIENTE DEMO', canal: 'PARTICULARES', desde: '2026-12-10T09:14:00', aviso: null } }),
  movil({ imeiSn: '350000000000109', grado: 'B', sku: 'i13128AzulB', ubicacion: 'Esperando pieza', estado: 'NO_CUENTA', dias: 9 }),
  movil({ imeiSn: '350000000000110', modelo: '14', modeloMaestro: '14', color: 'Medianoche', sku: 'i14128MedianocheA', dias: 7 }),
]

const porQue = (p: Partial<PorQueTaller>): PorQueTaller => ({ dato: 'GRADO', origen: 'MANO', usuario: 'Técnico 1', motivo: 'batería nueva', idRep: null, ...p })
const SIN_MARCAS = { hechoPor: null, hechoEn: null, hechoVolvio: null } as const
const SIN_VUELTA = { vendidoEn: null, bajaEn: null, vueltoDesde: null, ignoradoAntesPor: null, ignoradoAntesEn: null } as const

const COLOR: FilaColorNsys = {
  imeiSn: '350000000000201', modelo: '13', modeloMaestro: '13', capacidad: '128GB', colorDe: 'Blue', colorA: '(PRODUCT)RED',
  productoNsys: 'Apple iPhone 13 128GB Blue', gradoNsys: 'B', ponerProducto: 'Apple iPhone 13 128GB (PRODUCT)RED', compruebalo: false,
  tambienGrado: false, porQue: [porQue({ dato: 'COLOR', origen: 'REPARACION', idRep: 'R20261210_12', usuario: 'Técnico B', motivo: 'chasis nuevo' })],
  desde: '2026-12-10T10:12:00', ...SIN_MARCAS, ...SIN_VUELTA, esEsim: false, caja: 'CAJA LISTOS',
}
const GRADO: FilaGradoNsys = {
  imeiSn: '350000000000202', modelo: '14', modeloMaestro: '14', capacidad: '256GB', gradoDe: 'A', gradoA: 'A100',
  productoNsys: 'Apple iPhone 14 256GB Midnight', conColor: false,
  porQue: [porQue({ origen: 'REPARACION', idRep: 'R20261211_31', usuario: 'Técnico B', motivo: 'batería nueva' })],
  desde: '2026-12-11T12:40:00', ...SIN_MARCAS, ...SIN_VUELTA, esEsim: false,
}
const ALTA: FilaAltaNsys = {
  imeiSn: '350000000000203', modelo: '14', ultimoTrabajo: 'R20261206_57', categoria: 'REPARACION', abierto: false, tecnico: 'Técnico B',
  cliente: 'CLIENTE DEMO', trabajos: 2, desde: '2026-12-06T09:00:00', ...SIN_MARCAS, descartadoAntesPor: null, descartadoAntesEn: null,
  descartadoAntesMotivo: null,
}
const REVISAR: FilaRevisarNsys = {
  idAviso: 1, imeiSn: '350000000000204', modelo: '14', modeloMaestro: '14', capacidad: '512GB', tipo: 'SIN_COLOR', causa: null, dato: 'COLOR',
  de: 'chasis-amarillo', a: null, motivo: 'chasis nuevo', idRep: 'R20261212_2', usuario: 'Técnico C', fecha: '2026-12-12T11:14:00',
  vendidoEn: null, bajaEn: null, vueltoDesde: null, esEsim: false, ignoradoAntesPor: null, ignoradoAntesEn: null,
}
const CAJA: FilaCajaNsys = {
  imeiSn: '350000000000205', modelo: '12', modeloMaestro: '12', capacidad: '64GB', esEsim: false, color: 'Negro', grado: 'F', gradoNsys: null,
  caja: 'CAJA REP. OFICINA', ubicacion: 'Caja · Reparación', cajaQueToca: 'CF021',
}

const TRABAJO = { imei: IMEI_DETALLE, modelo: '13', cliente: 'CLIENTE DEMO', nombreTecnicoAsigna: 'Logística 1' }

export type StockFalso = { moviles: unknown[]; tarjetas: unknown; ficha: unknown; trabajos: { reparaciones: unknown[]; glass: unknown[]; pulidos: unknown[] } }

export const STOCK_FALSO: StockFalso = {
  moviles: MOVILES,
  tarjetas: { color: [COLOR], grado: [GRADO], altas: [ALTA], revisar: [REVISAR], descartadas: [], sinGrado: [], ignorados: [], cajas: [CAJA] },
  ficha: fichaMovil({ imeiSn: IMEI_DETALLE, modelo: '13', modeloMaestro: '13', color: 'Azul', grado: 'A', bateriaNueva: false, gradoAnterior: null,
    sku: 'i13128AzulA', estado: 'STOCK', dias: 2 }),
  trabajos: {
    reparaciones: [
      resumen({ ...TRABAJO, idRep: 'R20261210_4', nombreTecnico: 'Técnico A', fechaAsig: '2026-12-10T09:00:00', fechaFin: '2026-12-10T12:30:00',
        tipoComponente: 'bateria-13', observaciones: 'Batería al 79 %' }),
      resumen({ ...TRABAJO, idRep: 'R20261212_9', nombreTecnico: 'Técnico B', fechaAsig: '2026-12-12T10:00:00', fechaFin: '2026-12-12T11:00:00',
        tipoComponente: 'pantalla-13', esIncidencia: true, incidencia: 'No carga', idRepAnterior: 'R20261210_4' }),
    ],
    glass: [resumen({ ...TRABAJO, idRep: 'G20261211_2', nombreTecnico: 'Técnico C', fechaAsig: '2026-12-11T08:00:00', fechaFin: '2026-12-11T09:15:00',
      tipoComponente: 'glass-13', esReutilizado: true })],
    pulidos: [],
  },
}
```

(Si `tsc` se queja de algún campo de `FilaColorNsys`/`FilaGradoNsys`/`FilaAltaNsys`/`FilaRevisarNsys`/`FilaCajaNsys`/`MovilStock`, copiar los que falten de `src/modules/telefonos/test/fabrica.ts`, que tiene todos.)

- [ ] **Step 2: Opción `stock` en `tests/local/apiFalsa.ts`**

Añadir arriba `import type { StockFalso } from './stockFalso'` y, encima de `prepararApiFalsa`:

```ts
/** Respuestas de Stock de teléfonos y del detalle de un IMEI. `null` = no es de aquí. La ficha es la misma para cualquier IMEI. */
function respuestaStock(metodo: string, ruta: string, s: StockFalso): { json: unknown } | null {
  if (metodo === 'GET') {
    if (ruta === '/api/stock-telefonos') return { json: s.moviles }
    if (ruta === '/api/stock-telefonos/por-pasar/tarjetas') return { json: s.tarjetas }
    if (/^\/api\/stock-telefonos\/\d{6,}\/rastro$/.test(ruta)) return { json: [] }
    if (/^\/api\/stock-telefonos\/\d{6,}$/.test(ruta)) return { json: s.ficha }
    if (ruta === '/api/reparaciones/historial') return { json: s.trabajos.reparaciones }
    if (ruta === '/api/glass/historial') return { json: s.trabajos.glass }
    if (ruta === '/api/pulidos/historial') return { json: s.trabajos.pulidos }
    if (ruta === '/api/tecnicos' || ruta === '/api/tecnicos/activos') return { json: [] }
  }
  if ((metodo === 'PUT' || metodo === 'DELETE' || metodo === 'POST') && ruta.startsWith('/api/stock-telefonos/por-pasar/')) return { json: {} }
  return null
}
```

En `prepararApiFalsa`: añadir `stock?: StockFalso` al tipo de `opciones`, sacarlo en la desestructuración (`…, formulario, stock } = opciones`) y, dentro de `page.route`, **justo después** del bloque de `formulario`:

```ts
    if (stock) {
      const r = respuestaStock(route.request().method(), ruta, stock)
      if (r) return route.fulfill({ json: r.json })
    }
```

`/api/stock-telefonos/estado` no casa con `\d{6,}`: sigue saliendo de `DEL_ARMAZON`. Sin `stock`, la API falsa responde lo mismo que antes.

- [ ] **Step 3: Stock y detalle en la prueba visual** — en `tests/local/escritorio-intacto.spec.ts`, añadir `import { IMEI_DETALLE, STOCK_FALSO } from './stockFalso'` y, dentro del `test.describe` de cada ancho, al final:

```ts
    test('stock de teléfonos con datos: un modelo con un color elegido', async ({ page }) => {
      await prepararApiFalsa(page, { stock: STOCK_FALSO })
      await page.goto('/telefonos/stock')
      await esperarCarga(page)
      await page.getByRole('button', { name: /^iPhone 13: \d+ en stock$/ }).click()
      await page.getByRole('table', { name: 'Color y grado' }).getByRole('button', { name: 'Color Azul' }).click()
      await expect(page.getByRole('region', { name: 'Tabla de móviles' }).getByRole('row').nth(1)).toBeVisible()
      await comparar(page, `stock-moviles-${ancho}.png`)
    })

    test('stock de teléfonos con datos: Por pasar a NSYS', async ({ page }) => {
      await prepararApiFalsa(page, { stock: STOCK_FALSO })
      await page.goto('/telefonos/stock')
      await esperarCarga(page)
      await page.getByRole('button', { name: /^Por pasar a NSYS/ }).click()
      await expect(page.getByRole('table', { name: 'Cambio de color' }).getByRole('row').nth(1)).toBeVisible()
      await comparar(page, `stock-por-pasar-${ancho}.png`)
    })

    test('stock de teléfonos con datos: Qué revisar con un grupo elegido', async ({ page }) => {
      await prepararApiFalsa(page, { stock: STOCK_FALSO })
      await page.goto('/telefonos/stock')
      await esperarCarga(page)
      await page.getByRole('button', { name: /^Qué revisar/ }).click()
      await page.getByRole('button', { name: /^Ver los móviles de / }).first().click()
      await expect(page.getByRole('region', { name: 'Móviles del modelo-color' }).getByRole('row').nth(1)).toBeVisible()
      await comparar(page, `stock-que-revisar-${ancho}.png`)
    })

    test('detalle de un IMEI con ficha y trabajos', async ({ page }) => {
      await prepararApiFalsa(page, { stock: STOCK_FALSO })
      await page.goto(`/reparaciones/imeis/${IMEI_DETALLE}`)
      await expect(page.getByRole('region', { name: 'Ficha de NSYS' })).toBeVisible()
      await expect(page.getByRole('row').nth(3)).toBeVisible()
      await comparar(page, `imei-detalle-${ancho}.png`)
    })
```

- [ ] **Step 4: Referencia (este worktree aún no toca la web)**

```bash
mkdir -p /c/Users/dev/Documents/capturas-escritorio/v1.12.0
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.12.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
```

Expected: **78 passed** (26 por ancho), 78 PNG. Abrir con Read `stock-moviles-1366.png`, `stock-por-pasar-1366.png`, `stock-que-revisar-1366.png` e `imei-detalle-1366.png`: la columna con iPhone 13 e iPhone 14 y el iPhone 13 abierto con «Azul» elegido y sus móviles; las cinco tarjetas con la lista de color; «Qué revisar» con un modelo-color elegido y sus móviles a la derecha; la ficha de NSYS y tres trabajos. Sin diálogo «Error» y sin «No se pudo cargar». Si algo sale vacío o con error, arreglar la API falsa y repetir.

- [ ] **Step 5: Estable** — repetir sin `--update-snapshots`. Expected: 78 passed. Y `npx playwright test -c playwright.local.config.ts movil-base movil-pendientes movil-formulario`: todo verde.

- [ ] **Step 6: Commit**

```bash
git add tests/local/stockFalso.ts tests/local/apiFalsa.ts tests/local/escritorio-intacto.spec.ts
git commit -m "test(movil): stock de teléfonos falso; sus tres vistas y el detalle del IMEI en la prueba visual de escritorio"
```

---

### Task 2: Lo común de la tabla de móviles (sin cambio visible)

Saca de la tabla lo que va a usar también la tarjeta: el orden de cada columna, las celdas de color, grado, SKU y ubicación, y los dos interruptores. Añade `pasoMovil` al store. **El escritorio da exactamente lo mismo.**

**Files:**
- Create: `src/modules/telefonos/stock/ordenMoviles.ts`, `src/modules/telefonos/stock/ordenMoviles.test.ts`
- Create: `src/modules/telefonos/stock/CeldasStock.tsx`
- Create: `src/modules/telefonos/stock/InterruptoresStock.tsx`
- Modify: `src/modules/telefonos/stock/columnas.tsx`
- Modify: `src/modules/telefonos/stock/StockTelefonosPage.tsx:130-143`
- Modify: `src/modules/telefonos/stock/estado.ts`, `src/modules/telefonos/stock/estado.test.ts`

**Interfaces:**
- Produces (las usan las Tasks 3 y 4):
  - `ordenMoviles.ts`: `type Valor = string | number`; `type ColumnaOrden = 'imei' | 'capacidad' | 'color' | 'grado' | 'sku' | 'ubicacion' | 'quien' | 'dias'`; `type Criterio = { valor: (m: Movil) => Valor | null | undefined; comparar: (a: Valor, b: Valor) => number; descPrimero?: boolean }`; `CRITERIOS_MOVILES: Record<ColumnaOrden, Criterio>`; `valorOrden(c: Criterio, m: Movil): Valor | undefined`; `ordenarComoTabla(filas: readonly Movil[], orden: SortingState): Movil[]`; `COLUMNAS_ORDEN: { id: ColumnaOrden; texto: string }[]`; `ordenDeColumna(id: string): SortingState`; `compararTexto(a: string, b: string): number`.
  - `CeldasStock.tsx`: `ColorMovil({ m })`, `GradoMovil({ m })`, `SkuMovil({ m, sku })`, `UbicacionMovil({ m })` (`m: Movil`, `sku: FiltroSku | null`).
  - `InterruptoresStock.tsx`: `type PropsInterruptores = { verNoCuenta: boolean; verReservados: boolean; nReservados: number; onNoCuenta: () => void; onReservados: () => void }`; `InterruptoresStock(props: PropsInterruptores & { clase?: string })`, que devuelve un fragmento con los dos `role="switch"`.
  - `estado.ts`: `EstadoStock.pasoMovil: 'modelos' | 'modelo'` (empieza en `'modelos'`).

- [ ] **Step 1: Prueba del orden** — crear `src/modules/telefonos/stock/ordenMoviles.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { visto } from '../test/fabrica'
import { CRITERIOS_MOVILES, ordenarComoTabla, ordenDeColumna } from './ordenMoviles'

const a = visto({ imeiSn: '350000000000003', dias: 2, ubicacion: 'Caja 10' })
const b = visto({ imeiSn: '350000000000001', dias: null, ubicacion: 'Caja 2' })
const c = visto({ imeiSn: '350000000000002', dias: 9, ubicacion: null })
const imeis = (xs: { imeiSn: string }[]) => xs.map((m) => m.imeiSn)

describe('ordenarComoTabla (el orden de la tabla de móviles, para las tarjetas del móvil)', () => {
  it('sin orden, o con una columna que no existe, tal cual', () => {
    expect(imeis(ordenarComoTabla([a, b, c], []))).toEqual([a.imeiSn, b.imeiSn, c.imeiSn])
    expect(imeis(ordenarComoTabla([a, b, c], [{ id: 'nada', desc: false }]))).toEqual([a.imeiSn, b.imeiSn, c.imeiSn])
  })

  it('por IMEI, en los dos sentidos', () => {
    expect(imeis(ordenarComoTabla([a, b, c], [{ id: 'imei', desc: false }]))).toEqual([b.imeiSn, c.imeiSn, a.imeiSn])
    expect(imeis(ordenarComoTabla([a, b, c], [{ id: 'imei', desc: true }]))).toEqual([a.imeiSn, c.imeiSn, b.imeiSn])
  })

  it('por días: lo vacío va al final en los dos sentidos', () => {
    expect(imeis(ordenarComoTabla([a, b, c], [{ id: 'dias', desc: true }]))).toEqual([c.imeiSn, a.imeiSn, b.imeiSn])
    expect(imeis(ordenarComoTabla([a, b, c], [{ id: 'dias', desc: false }]))).toEqual([a.imeiSn, c.imeiSn, b.imeiSn])
  })

  it('por ubicación: los números como números y sin ubicación al final', () => {
    expect(imeis(ordenarComoTabla([a, b, c], [{ id: 'ubicacion', desc: false }]))).toEqual([b.imeiSn, a.imeiSn, c.imeiSn])
  })

  it('ordenDeColumna: con el primer sentido de la columna (Días, de mayor a menor); vacío, el orden de siempre', () => {
    expect(CRITERIOS_MOVILES.dias.descPrimero).toBe(true)
    expect(ordenDeColumna('dias')).toEqual([{ id: 'dias', desc: true }])
    expect(ordenDeColumna('imei')).toEqual([{ id: 'imei', desc: false }])
    expect(ordenDeColumna('')).toEqual([])
  })
})
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/telefonos/stock/ordenMoviles.test.ts`. Expected: FAIL (no existe `./ordenMoviles`).

- [ ] **Step 3: `ordenMoviles.ts`**

```ts
import type { SortingState } from '@tanstack/react-table'
import { compararCapacidades, compararGrados, type Movil } from './modelo'

/** Texto de la A a la Z sin mirar mayúsculas ni acentos, con los números como números («Caja 2» antes que «Caja 10»). */
export const compararTexto = (a: string, b: string): number => a.localeCompare(b, 'es', { numeric: true, sensitivity: 'base' }) || a.localeCompare(b, 'es')

export type Valor = string | number
export type ColumnaOrden = 'imei' | 'capacidad' | 'color' | 'grado' | 'sku' | 'ubicacion' | 'quien' | 'dias'
/** Cómo se ordena por una columna (0.9.28, spec «ordenar por columna» §5): su valor y cómo se comparan dos. `descPrimero`: el
 *  primer clic ordena de mayor a menor. */
export type Criterio = { valor: (m: Movil) => Valor | null | undefined; comparar: (a: Valor, b: Valor) => number; descPrimero?: boolean }

const texto = (a: Valor, b: Valor) => compararTexto(String(a), String(b))

/** Los de la tabla de móviles (columnas.tsx) y los de las tarjetas del móvil: los mismos, para que salgan en el mismo orden. */
export const CRITERIOS_MOVILES: Record<ColumnaOrden, Criterio> = {
  imei: { valor: (m) => m.imeiSn, comparar: texto },
  capacidad: { valor: (m) => m.capacidad, comparar: (a, b) => compararCapacidades(String(a), String(b)) },
  color: { valor: (m) => m.color, comparar: texto },
  grado: { valor: (m) => m.grado, comparar: (a, b) => compararGrados(String(a), String(b)) },
  sku: { valor: (m) => m.sku, comparar: texto },
  ubicacion: { valor: (m) => m.ubicacion, comparar: texto },
  quien: { valor: (m) => m.quien.texto, comparar: texto },
  dias: { valor: (m) => m.dias, comparar: (a, b) => Number(a) - Number(b), descPrimero: true },
}

/** El valor por el que se ordena; lo vacío (null, '' o «—») no tiene valor y va siempre al final, en los dos sentidos. */
export function valorOrden(c: Criterio, m: Movil): Valor | undefined {
  const v = c.valor(m)
  return v === null || v === undefined || v === '' || v === '—' ? undefined : v
}

/** Los móviles en el orden de la tabla (la primera columna del orden; los empates, como vienen). */
export function ordenarComoTabla(filas: readonly Movil[], orden: SortingState): Movil[] {
  const o = orden[0]
  const c = o ? (CRITERIOS_MOVILES as Partial<Record<string, Criterio>>)[o.id] : undefined
  if (!o || !c) return [...filas]
  return [...filas].sort((x, y) => {
    const a = valorOrden(c, x)
    const b = valorOrden(c, y)
    if (a === undefined || b === undefined) return a === b ? 0 : a === undefined ? 1 : -1
    return (o.desc ? -1 : 1) * c.comparar(a, b)
  })
}

/** «Ordenar por» de la hoja de filtros del móvil: las columnas de la tabla. */
export const COLUMNAS_ORDEN: { id: ColumnaOrden; texto: string }[] = [
  { id: 'imei', texto: 'IMEI' }, { id: 'capacidad', texto: 'Capacidad' }, { id: 'color', texto: 'Color' }, { id: 'grado', texto: 'Grado' },
  { id: 'sku', texto: 'SKU' }, { id: 'ubicacion', texto: 'Ubicación' }, { id: 'quien', texto: 'Quién lo tiene' }, { id: 'dias', texto: 'Días en stock' },
]

/** El orden al elegir una columna, en su primer sentido (como el primer clic en la cabecera); `''`, el de siempre. */
export function ordenDeColumna(id: string): SortingState {
  const c = (CRITERIOS_MOVILES as Partial<Record<string, Criterio>>)[id]
  return c ? [{ id, desc: c.descPrimero ?? false }] : []
}
```

- [ ] **Step 4: Pasa** — mismo comando. Expected: PASS (5 tests).

- [ ] **Step 5: `CeldasStock.tsx`** — las celdas de `columnas.tsx`, tal cual, como componentes:

```tsx
import { clasesUbicacion, SIN_SKU_MAESTRO, textoEstadoMovil } from '@/shared/lib/telefonoNsys'
import { cn } from '@/shared/lib/utils'
import { MarcaTaller } from '@/shared/ui/MarcaTaller'
import { CLASES_PILDORA } from '@/shared/ui/pildora'
import { FONDO, TONO_PARTE } from '../pedidos/filas'
import { esReservado, frasesReserva, muestraColor, partesSku, textoReserva, tituloReserva, tonoReserva, type FiltroSku, type Movil } from './modelo'
import { PildoraGrado } from './PildoraGrado'

/** Lo de un móvil del stock que pintan igual la tabla del escritorio (columnas.tsx, 0.9.18) y la tarjeta del móvil. Desde la 0.9.21
 *  (spec «SKU del taller» §2.4), color, grado y SKU son los que valen: si el taller los cambia, llevan la marca «taller» y, debajo,
 *  lo de NSYS. */

const MARCA = 'ml-1 inline-block rounded border px-1 align-[1px] text-[10px] font-bold'

/** Etiqueta RESERVADO: azul sin aviso; con aviso, el texto y el fondo de la celda del IMEI de Pedidos (1.2.0). */
const CLASES_RESERVA = {
  azul: 'border-[#90CAF9] bg-[#E3F2FD] text-[#1565C0]',
  rojo: cn('border-[#B42318]/30', FONDO.rojo, TONO_PARTE.rojo),
  naranja: cn('border-[#B45309]/30', FONDO.mal, TONO_PARTE.naranja),
  ambar: cn('border-[#B45309]/30', FONDO.na, TONO_PARTE.ambar),
}

/** En línea (no flex), para que la celda corte con «…» un color largo a 1366; el nombre entero, al pasar el ratón. */
export function ColorMovil({ m }: { m: Movil }) {
  return (
    <MarcaTaller nsys={m.colorNsys}>
      <span title={m.color ?? undefined}>
        <span aria-hidden className="mr-1.5 inline-block h-2.5 w-2.5 rounded-full border border-pill-borde align-[-1px]" style={{ background: muestraColor(m.color) }} />
        {m.color ?? '—'}
      </span>
    </MarcaTaller>
  )
}

/** El grado con «100» si la batería es nueva y «eSIM». Si no caben las marcas, la celda las corta con «…»: al pasar el ratón se leen todas. */
export function GradoMovil({ m }: { m: Movil }) {
  return (
    <MarcaTaller nsys={m.gradoNsys}>
      <span title={[m.grado ?? '—', m.bateriaNueva && 'batería nueva', m.esEsim && 'eSIM'].filter(Boolean).join(' · ')}>
        <PildoraGrado grado={m.grado} />
        {m.bateriaNueva && <span title="Batería nueva" className={cn(MARCA, 'border-fila-recibido-brd text-fila-recibido-brd')}>100</span>}
        {m.esEsim && <span className={cn(MARCA, 'border-pill-borde text-azul-gris')}>eSIM</span>}
      </span>
    </MarcaTaller>
  )
}

/** El SKU, con la parte buscada resaltada (`sku`, spec §4.2). Sin SKU por un cambio del taller (el maestro no lo da): «sin SKU en el
 *  maestro»; sin SKU de NSYS, la raya de siempre. */
export function SkuMovil({ m, sku }: { m: Movil; sku: FiltroSku | null }) {
  const valor = m.sku
  const partes = valor ? partesSku(valor, sku) : null
  const vacio = m.skuNsys != null ? <i className="font-sans text-fila-solicitud-brd">{SIN_SKU_MAESTRO}</i> : '—'
  return (
    <MarcaTaller nsys={m.skuNsys}>
      <span className="font-mono text-[11.5px]" title={valor ?? undefined}>
        {partes ? <><mark className="bg-amarillo/60 text-azul-noche">{partes[0]}</mark>{partes[1]}</> : (valor ?? vacio)}
      </span>
    </MarcaTaller>
  )
}

/** La ubicación, con la etiqueta de la reserva o «NO CUENTA · …» si no cuenta como stock. */
export function UbicacionMovil({ m }: { m: Movil }) {
  return (
    <span className="whitespace-normal">
      <span className={cn(CLASES_PILDORA, clasesUbicacion(m.ubicacion))}>{m.ubicacion ?? '—'}</span>
      {m.reserva && esReservado(m) ? (
        <span data-reserva title={tituloReserva(m.reserva, true, frasesReserva(m))}
          className={cn('ml-1 inline-block max-w-[290px] truncate rounded-md border px-1.5 align-[1px] text-[10.5px] font-bold', CLASES_RESERVA[tonoReserva(m) ?? 'azul'])}>
          {textoReserva(m.reserva)}
        </span>
      ) : (m.estado === 'NO_CUENTA' || m.estado === 'DE_PEDIDO') && (
        <span className={cn(MARCA, 'border-pill-borde text-azul-gris')}>{`NO CUENTA · ${textoEstadoMovil(m.estado)}`}</span>
      )}
    </span>
  )
}
```

- [ ] **Step 6: `columnas.tsx` con lo común** — sustituir el fichero entero por:

```tsx
import type { ColumnDef, Row } from '@tanstack/react-table'
import { CeldaQuien } from './CeldaQuien'
import { ColorMovil, GradoMovil, SkuMovil, UbicacionMovil } from './CeldasStock'
import { capacidadDe, textoCapacidad, type FiltroSku, type Movil } from './modelo'
import { compararTexto, CRITERIOS_MOVILES, valorOrden, type ColumnaOrden, type Valor } from './ordenMoviles'

export { compararTexto }

/** Por qué se ordena una columna (0.9.28, spec «ordenar por columna» §5): su valor y cómo se compara, los de `CRITERIOS_MOVILES`
 *  (las tarjetas del móvil ordenan con los mismos). Lo vacío no tiene valor y va siempre al final, en los dos sentidos. */
function orden(id: ColumnaOrden) {
  const c = CRITERIOS_MOVILES[id]
  return {
    accessorFn: (m: Movil) => valorOrden(c, m),
    sortingFn: (a: Row<Movil>, b: Row<Movil>, col: string) => c.comparar(a.getValue<Valor>(col), b.getValue<Valor>(col)),
    sortUndefined: 'last' as const,
    sortDescFirst: c.descPrimero ?? false,
  }
}

/** `conCapacidad`: con la pestaña «Todas», la columna «Cap.» detrás del IMEI (spec §4.3). `sku`: el filtro de SKU, cuya
 *  parte buscada se resalta en la columna SKU (§4.2). */
export type OpcionesColumnas = { conCapacidad?: boolean; sku?: FiltroSku | null }

/** Columnas de la tabla de móviles (0.9.18, spec §4.6): IMEI · (Cap.) · Color · Grado (con «100» si la batería es nueva y
 *  «eSIM») · SKU · Ubicación (con «NO CUENTA · …» si no cuenta como stock) · Quién lo tiene · Días. El IMEI es un botón
 *  que abre el detalle. Las celdas salen de CeldasStock.tsx, que usa también la tarjeta del móvil. */
export function columnasMoviles(abrir: (imeiSn: string) => void, { conCapacidad = false, sku = null }: OpcionesColumnas = {}): ColumnDef<Movil>[] {
  const imei: ColumnDef<Movil> = {
    id: 'imei', header: 'IMEI', size: 125, maxSize: 160, ...orden('imei'),
    cell: ({ row }) => (
      <button type="button" aria-label={`Abrir ${row.original.imeiSn}`} onClick={(e) => { e.stopPropagation(); abrir(row.original.imeiSn) }}
        className="cursor-pointer font-mono text-[11.5px] text-azul-noche hover:underline">{row.original.imeiSn}</button>
    ),
  }
  const capacidad: ColumnDef<Movil> = {
    id: 'capacidad', header: 'Cap.', size: 55, maxSize: 80, ...orden('capacidad'),
    cell: ({ row }) => textoCapacidad(capacidadDe(row.original)),
  }
  return [
    imei,
    ...(conCapacidad ? [capacidad] : []),
    { id: 'color', header: 'Color', size: 90, ...orden('color'), cell: ({ row }) => <ColorMovil m={row.original} /> },
    { id: 'grado', header: 'Grado', size: 95, maxSize: 120, ...orden('grado'), cell: ({ row }) => <GradoMovil m={row.original} /> },
    { id: 'sku', header: 'SKU', size: 135, ...orden('sku'), cell: ({ row }) => <SkuMovil m={row.original} sku={sku} /> },
    { id: 'ubicacion', header: 'Ubicación', size: 145, ...orden('ubicacion'), cell: ({ row }) => <UbicacionMovil m={row.original} /> },
    { id: 'quien', header: 'Quién lo tiene', size: 160, ...orden('quien'), cell: ({ row }) => <CeldaQuien quien={row.original.quien} /> },
    { id: 'dias', header: 'Días', size: 45, maxSize: 60, ...orden('dias') },
  ]
}
```

- [ ] **Step 7: `InterruptoresStock.tsx`** — los dos de la página, con el mismo HTML:

```tsx
import { cn } from '@/shared/lib/utils'

export type PropsInterruptores = { verNoCuenta: boolean; verReservados: boolean; nReservados: number; onNoCuenta: () => void; onReservados: () => void }

/** Los dos interruptores de «Stock de teléfonos»: lo que no cuenta (0.9.18) y los reservados (1.1.0; su número es el de lo que se
 *  ve). Sin `clase`, los de la barra del escritorio; el móvil les da su tamaño con `clase`. Devuelve los dos botones sueltos. */
export function InterruptoresStock({ verNoCuenta, verReservados, nReservados, onNoCuenta, onReservados, clase }: PropsInterruptores & { clase?: string }) {
  return (
    <>
      <button type="button" role="switch" aria-checked={verNoCuenta} onClick={onNoCuenta}
        className={cn('flex cursor-pointer items-center gap-2 text-[12px] font-bold text-azul-medio', clase)}>
        <span className={cn('relative h-[18px] w-[34px] rounded-full transition-colors', verNoCuenta ? 'bg-verde-ok' : 'bg-pill-borde')}>
          <span className={cn('absolute top-[2px] h-[14px] w-[14px] rounded-full bg-superficie transition-[left]', verNoCuenta ? 'left-[18px]' : 'left-[2px]')} />
        </span>
        Ver también lo que no cuenta como stock
      </button>
      <button type="button" role="switch" aria-checked={verReservados} onClick={onReservados}
        className={cn('flex cursor-pointer items-center gap-2 text-[12px] font-bold text-azul-medio', clase)}>
        <span className={cn('relative h-[18px] w-[34px] rounded-full transition-colors', verReservados ? 'bg-[#1565C0]' : 'bg-pill-borde')}>
          <span className={cn('absolute top-[2px] h-[14px] w-[14px] rounded-full bg-superficie transition-[left]', verReservados ? 'left-[18px]' : 'left-[2px]')} />
        </span>
        Ver reservados <span className="font-semibold text-[#1565C0]">({nReservados})</span>
      </button>
    </>
  )
}
```

En `StockTelefonosPage.tsx`, importar `InterruptoresStock` y cambiar los dos `<button role="switch">` (líneas 130-143) por:

```tsx
        <InterruptoresStock verNoCuenta={verNoCuenta} verReservados={verReservados} nReservados={nReservados}
          onNoCuenta={() => setEstado((e) => ({ ...e, verNoCuenta: !e.verNoCuenta }))}
          onReservados={() => setEstado((e) => ({ ...e, verReservados: !e.verReservados }))} />
```

(`cn(X, undefined)` da la misma cadena que `X`: el HTML no cambia.)

- [ ] **Step 8: `pasoMovil`** — en `estado.ts`, en `EstadoStock` detrás de `queRevisar`:

```ts
  /** Móvil (spec «Stock de teléfonos en el móvil»): el paso de «Móviles», la lista de modelos o un modelo. El escritorio no lo lee. */
  pasoMovil: 'modelos' | 'modelo'
```

y en `crearStore`, detrás de `queRevisar: {…}`, `pasoMovil: 'modelos'`. En `estado.test.ts`, al final del `describe` principal:

```ts
  it('el paso del móvil empieza en la lista de modelos', () => {
    expect(estadoStockTelefonos.get().pasoMovil).toBe('modelos')
  })
```

(importar `estadoStockTelefonos` de `./estado` si el test no lo importa ya).

- [ ] **Step 9: Pruebas** — `npx tsc -b --noEmit` (o `npm run typecheck` si existe) y `npx vitest run src/modules/telefonos` . Expected: todo en verde (las pruebas de `columnas.test.tsx`, `StockTelefonosPage.test.tsx` y `estado.test.ts` de antes, sin cambiar).

- [ ] **Step 10: Prueba visual de escritorio** — (ver Global Constraints). Expected: 78 passed.

- [ ] **Step 11: Commit**

```bash
git add src/modules/telefonos/stock
git commit -m "refactor(stock): el orden, las celdas y los interruptores de la tabla de móviles, comunes (para el móvil); pasoMovil"
```

---

### Task 3: `TarjetaMovil` y la hoja «Filtros»

Los dos componentes nuevos de «Móviles» en el móvil, con sus pruebas. Aún no los pinta nadie.

**Files:**
- Create: `src/modules/telefonos/stock/TarjetaMovil.tsx`, `src/modules/telefonos/stock/TarjetaMovil.test.tsx`
- Create: `src/modules/telefonos/stock/HojaFiltros.tsx`, `src/modules/telefonos/stock/HojaFiltros.test.tsx`

**Interfaces:**
- Consumes: `ColorMovil`, `GradoMovil`, `SkuMovil`, `UbicacionMovil` (Task 2); `InterruptoresStock`, `PropsInterruptores` (Task 2); `COLUMNAS_ORDEN`, `ordenDeColumna` (Task 2); `opciones`, `Dimension`, `Filtros`, `Movil` de `modelo.ts`.
- Produces (Task 4):
  - `TarjetaMovil({ m: Movil; conCapacidad: boolean; sku: FiltroSku | null; onAbrir: (imeiSn: string) => void })`: `<article aria-label="Móvil {IMEI}">` con un botón «Abrir {IMEI}» que la ocupa entera.
  - `HojaFiltros({ abierta, onCerrar, moviles, filtros, onCambiar, activos, onQuitar, nVisibles, orden, onOrden, conCapacidad, interruptores })`: diálogo «Filtros».

- [ ] **Step 1: Prueba de la tarjeta** — `TarjetaMovil.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { visto } from '../test/fabrica'
import { TarjetaMovil } from './TarjetaMovil'

const RESERVA = { pedido: '10482', cliente: 'Cliente Uno', canal: 'PARTICULARES', desde: '2026-10-16T09:14:00', aviso: null }

describe('TarjetaMovil (un móvil del modelo en el móvil)', () => {
  it('lo de la fila: IMEI, capacidad con «Todas», color, grado, ubicación, SKU, quién lo tiene y días; tocar abre el IMEI', async () => {
    const onAbrir = vi.fn()
    render(<TarjetaMovil m={visto({ imeiSn: '350000000000001', capacidad: '256GB', color: 'Rosa', grado: 'B', bateriaNueva: true, sku: 'i13256RosaB100', dias: 3 })}
      conCapacidad sku={null} onAbrir={onAbrir} />)
    const t = screen.getByRole('article', { name: 'Móvil 350000000000001' })
    for (const texto of ['256 GB', 'Rosa', 'B', '100', 'Caja · Listos', 'SKU: i13256RosaB100', 'Quién lo tiene', '3 días']) expect(t).toHaveTextContent(texto)
    await userEvent.click(screen.getByRole('button', { name: 'Abrir 350000000000001' }))
    expect(onAbrir).toHaveBeenCalledWith('350000000000001')
  })

  it('sin «Todas», sin capacidad', () => {
    render(<TarjetaMovil m={visto({ capacidad: '128GB' })} conCapacidad={false} sku={null} onAbrir={vi.fn()} />)
    expect(screen.getByRole('article')).not.toHaveTextContent('128 GB')
  })

  it('reservado: borde azul y «Reservado»; lo que no cuenta, en gris con «NO CUENTA»', () => {
    render(<>
      <TarjetaMovil m={visto({ imeiSn: '350000000000008', estado: 'DE_PEDIDO', reserva: RESERVA })} conCapacidad={false} sku={null} onAbrir={vi.fn()} />
      <TarjetaMovil m={visto({ imeiSn: '350000000000004', estado: 'NO_CUENTA' })} conCapacidad={false} sku={null} onAbrir={vi.fn()} />
    </>)
    const reservado = screen.getByRole('article', { name: 'Móvil 350000000000008' })
    expect(reservado).toHaveClass('border-l-[#1565C0]')
    expect(reservado).toHaveTextContent('Reservado')
    const noCuenta = screen.getByRole('article', { name: 'Móvil 350000000000004' })
    expect(noCuenta).toHaveClass('text-texto-suave')
    expect(noCuenta).toHaveTextContent('NO CUENTA')
  })
})
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/telefonos/stock/TarjetaMovil.test.tsx`. Expected: FAIL (no existe el componente).

- [ ] **Step 3: `TarjetaMovil.tsx`**

```tsx
import { cn } from '@/shared/lib/utils'
import { CeldaQuien } from './CeldaQuien'
import { ColorMovil, GradoMovil, SkuMovil, UbicacionMovil } from './CeldasStock'
import { capacidadDe, cuentaComoStock, esReservado, textoCapacidad, type FiltroSku, type Movil } from './modelo'

type Props = { m: Movil; conCapacidad: boolean; sku: FiltroSku | null; onAbrir: (imeiSn: string) => void }

/** Un móvil del modelo en el móvil (spec «Stock de teléfonos en el móvil»): lo mismo que la fila de la tabla, apilado, con las mismas
 *  celdas (CeldasStock). Toda la tarjeta abre el IMEI. Reservado: borde azul y «Reservado»; lo que no cuenta, en gris, como la fila. */
export function TarjetaMovil({ m, conCapacidad, sku, onAbrir }: Props) {
  const reservado = esReservado(m)
  return (
    <article aria-label={`Móvil ${m.imeiSn}`}
      className={cn('rounded-[10px] border border-l-4 border-fila-sep bg-superficie text-[13px] text-azul-medio',
        reservado ? 'border-l-[#1565C0] bg-[#f7fbff]' : 'border-l-transparent', !cuentaComoStock(m) && !reservado && 'text-texto-suave')}>
      <button type="button" aria-label={`Abrir ${m.imeiSn}`} onClick={() => onAbrir(m.imeiSn)} className="block w-full cursor-pointer px-3 py-2.5 text-left">
        <span className="flex flex-wrap items-baseline gap-x-2">
          <span className="font-mono text-[15px] font-bold text-azul-noche">{m.imeiSn}</span>
          {conCapacidad && <span className="font-semibold">{textoCapacidad(capacidadDe(m))}</span>}
          {reservado && <span className="rounded-md bg-[#E3F2FD] px-1.5 text-[11px] font-bold text-[#1565C0]">Reservado</span>}
          {m.dias != null && <span className="ml-auto text-[12px] text-azul-gris">{`${m.dias} ${m.dias === 1 ? 'día' : 'días'}`}</span>}
        </span>
        <span className="mt-1 flex flex-wrap items-center gap-x-3 gap-y-1"><ColorMovil m={m} /><GradoMovil m={m} /></span>
        <span className="mt-1 block"><UbicacionMovil m={m} /></span>
        <span className="mt-1 block"><span className="text-azul-gris">SKU: </span><SkuMovil m={m} sku={sku} /></span>
        <span className="mt-1 block"><span className="text-azul-gris">Quién lo tiene: </span><CeldaQuien quien={m.quien} /></span>
      </button>
    </article>
  )
}
```

- [ ] **Step 4: Pasa** — mismo comando. Expected: PASS (3 tests).

- [ ] **Step 5: Prueba de la hoja** — `HojaFiltros.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { visto } from '../test/fabrica'
import { HojaFiltros } from './HojaFiltros'
import { FILTROS_VACIOS, type Filtros } from './modelo'

const MOVILES = [
  visto({ imeiSn: '350000000000001', color: 'Azul', grado: 'A' }),
  visto({ imeiSn: '350000000000002', color: 'Rosa', grado: 'B', ubicacion: 'Caja 7' }),
]

function pintar(p: Partial<Parameters<typeof HojaFiltros>[0]> = {}) {
  const props = {
    abierta: true, onCerrar: vi.fn(), moviles: MOVILES, filtros: FILTROS_VACIOS, onCambiar: vi.fn(), activos: 0, onQuitar: vi.fn(), nVisibles: 2,
    orden: [], onOrden: vi.fn(), conCapacidad: true,
    interruptores: { verNoCuenta: false, verReservados: false, nReservados: 0, onNoCuenta: vi.fn(), onReservados: vi.fn() }, ...p,
  }
  render(<HojaFiltros {...props} />)
  return props
}

describe('HojaFiltros (la hoja «Filtros» del móvil)', () => {
  it('«Mostrar» con los dos interruptores y un chip por opción con su número', async () => {
    const p = pintar()
    const hoja = screen.getByRole('dialog', { name: 'Filtros' })
    await userEvent.click(within(hoja).getByRole('switch', { name: 'Ver también lo que no cuenta como stock' }))
    expect(p.interruptores.onNoCuenta).toHaveBeenCalled()
    expect(within(hoja).getByRole('region', { name: 'Color' })).toHaveTextContent('Azul (1)')
    expect(within(hoja).getByRole('region', { name: 'Ubicación' })).toHaveTextContent('Caja 7 (1)')
  })

  it('tocar un chip suma su valor al filtro', async () => {
    const p = pintar()
    await userEvent.click(screen.getByRole('button', { name: 'Azul (1)' }))
    expect((p.onCambiar.mock.calls[0][0] as Filtros).color).toEqual(new Set(['Azul']))
  })

  it('un chip elegido sale pulsado y tocarlo lo quita', async () => {
    const p = pintar({ filtros: { ...FILTROS_VACIOS, color: new Set(['Azul']) }, activos: 1 })
    const chip = screen.getByRole('button', { name: 'Azul (1)' })
    expect(chip).toHaveAttribute('aria-pressed', 'true')
    await userEvent.click(chip)
    expect((p.onCambiar.mock.calls[0][0] as Filtros).color).toEqual(new Set())
  })

  it('«Ordenar por» pone la columna en su primer sentido; «Quitar filtros» y «Ver N móviles»', async () => {
    const p = pintar({ activos: 1, nVisibles: 1 })
    await userEvent.selectOptions(screen.getByRole('combobox', { name: 'Ordenar por' }), 'Días en stock')
    expect(p.onOrden).toHaveBeenCalledWith([{ id: 'dias', desc: true }])
    await userEvent.click(screen.getByRole('button', { name: 'Quitar filtros' }))
    expect(p.onQuitar).toHaveBeenCalled()
    await userEvent.click(screen.getByRole('button', { name: 'Ver 1 móvil' }))
    expect(p.onCerrar).toHaveBeenCalled()
  })

  it('sin filtros, «Quitar filtros» no se puede pulsar; sin «Todas», no se ordena por capacidad', () => {
    pintar({ conCapacidad: false })
    expect(screen.getByRole('button', { name: 'Quitar filtros' })).toBeDisabled()
    expect(within(screen.getByRole('combobox', { name: 'Ordenar por' })).queryByRole('option', { name: 'Capacidad' })).not.toBeInTheDocument()
  })
})
```

- [ ] **Step 6: Falla** — `npx vitest run src/modules/telefonos/stock/HojaFiltros.test.tsx`. Expected: FAIL.

- [ ] **Step 7: `HojaFiltros.tsx`**

```tsx
import type { SortingState } from '@tanstack/react-table'
import { Dialog as DialogPrimitive } from 'radix-ui'
import { cn } from '@/shared/lib/utils'
import { InterruptoresStock, type PropsInterruptores } from './InterruptoresStock'
import { opciones, type Dimension, type Filtros, type Movil } from './modelo'
import { COLUMNAS_ORDEN, ordenDeColumna } from './ordenMoviles'

type Props = {
  abierta: boolean; onCerrar: () => void
  /** Los móviles del modelo con la pestaña, la SIM y el SKU de ahora (los de la tabla color × grado). */
  moviles: Movil[]; filtros: Filtros; onCambiar: (f: Filtros) => void
  activos: number; onQuitar: () => void; nVisibles: number
  orden: SortingState; onOrden: (o: SortingState) => void; conCapacidad: boolean
  interruptores: PropsInterruptores
}

const SECCIONES: [Dimension, string][] = [['color', 'Color'], ['grado', 'Grado'], ['bateria', 'Batería'], ['ubicacion', 'Ubicación'], ['tecnico', 'Técnico']]
const TITULO = 'mb-1.5 text-[12px] font-bold tracking-wide text-azul-gris uppercase'

/** La hoja «Filtros» del móvil (spec «Stock de teléfonos en el móvil»): sube desde abajo, como `HojaAcciones` (1.9.0). «Mostrar» (los
 *  dos interruptores), los mismos filtros que `FiltrosMoviles` y la tabla color × grado, como chips con su número (las mismas
 *  opciones y cuentas, `opciones` de modelo.ts; aquí sí se pueden juntar varios: no hay Ctrl), «Ordenar por» (el `ordenMoviles` de la
 *  tabla) y al pie «Quitar filtros» y «Ver N móviles», que cierra. */
export function HojaFiltros({ abierta, onCerrar, moviles, filtros, onCambiar, activos, onQuitar, nVisibles, orden, onOrden, conCapacidad, interruptores }: Props) {
  const tocar = (dim: Dimension, valor: string) => {
    const s = new Set(filtros[dim])
    if (s.has(valor)) s.delete(valor)
    else s.add(valor)
    onCambiar({ ...filtros, [dim]: s })
  }
  return (
    <DialogPrimitive.Root open={abierta} onOpenChange={(v) => { if (!v) onCerrar() }}>
      <DialogPrimitive.Portal>
        <DialogPrimitive.Overlay data-slot="dialog-overlay" className="fixed inset-0 z-50 bg-black/45" />
        <DialogPrimitive.Content aria-describedby={undefined}
          className="fixed inset-x-0 bottom-0 z-50 flex max-h-[85dvh] flex-col rounded-t-2xl bg-superficie shadow-lg">
          <div aria-hidden className="mx-auto mt-2 mb-1 h-1.5 w-10 shrink-0 rounded-full bg-pill-borde" />
          <DialogPrimitive.Title className="shrink-0 border-b border-pill-bg px-[18px] pt-1 pb-2.5 text-[15px] font-bold text-azul-noche">Filtros</DialogPrimitive.Title>
          <div className="min-h-0 flex-1 overflow-y-auto px-[18px] py-3">
            <section aria-label="Mostrar" className="mb-4">
              <h3 className={TITULO}>Mostrar</h3>
              <div className="flex flex-col gap-1">
                <InterruptoresStock {...interruptores} clase="min-h-11 w-full text-[14px]" />
              </div>
            </section>
            {SECCIONES.map(([dim, titulo]) => {
              const lista = opciones(moviles, dim, filtros)
              if (lista.length === 0) return null
              return (
                <section key={dim} aria-label={titulo} className="mb-4">
                  <h3 className={TITULO}>{titulo}</h3>
                  <div className="flex flex-wrap gap-1.5">
                    {lista.map((o) => {
                      const on = filtros[dim].has(o.valor)
                      return (
                        <button key={o.valor} type="button" aria-pressed={on} onClick={() => tocar(dim, o.valor)}
                          className={cn('min-h-11 cursor-pointer rounded-full border px-3.5 text-[14px] font-semibold',
                            on ? 'border-azul-noche bg-azul-noche text-superficie' : 'border-pill-borde bg-pill-bg text-azul-medio')}>
                          {o.valor}{' '}<span className={on ? 'text-[#c9d3e6]' : 'text-azul-gris'}>{`(${o.cuenta})`}</span>
                        </button>
                      )
                    })}
                  </div>
                </section>
              )
            })}
            <label className="block">
              <span className={TITULO}>Ordenar por</span>
              <select aria-label="Ordenar por" value={orden[0]?.id ?? ''} onChange={(e) => onOrden(ordenDeColumna(e.target.value))}
                className="mt-1 h-11 w-full rounded-md border border-borde-input bg-superficie px-2.5 text-base text-azul-medio">
                <option value="">El de siempre</option>
                {COLUMNAS_ORDEN.filter((c) => conCapacidad || c.id !== 'capacidad').map((c) => <option key={c.id} value={c.id}>{c.texto}</option>)}
              </select>
            </label>
          </div>
          <div className="flex shrink-0 gap-2 border-t border-pill-bg px-[18px] py-3">
            <button type="button" disabled={activos === 0} onClick={onQuitar}
              className="h-11 flex-1 cursor-pointer rounded-lg border border-borde-input bg-superficie text-[14px] font-semibold text-azul-medio disabled:cursor-not-allowed disabled:opacity-40">
              Quitar filtros
            </button>
            <DialogPrimitive.Close className="h-11 flex-[2] cursor-pointer rounded-lg bg-azul-noche text-[14px] font-bold text-superficie">
              {`Ver ${nVisibles} ${nVisibles === 1 ? 'móvil' : 'móviles'}`}
            </DialogPrimitive.Close>
          </div>
        </DialogPrimitive.Content>
      </DialogPrimitive.Portal>
    </DialogPrimitive.Root>
  )
}
```

- [ ] **Step 8: Pasa** — `npx vitest run src/modules/telefonos/stock/HojaFiltros.test.tsx src/modules/telefonos/stock/TarjetaMovil.test.tsx`. Expected: PASS.

- [ ] **Step 9: Commit**

```bash
git add src/modules/telefonos/stock/TarjetaMovil.tsx src/modules/telefonos/stock/TarjetaMovil.test.tsx src/modules/telefonos/stock/HojaFiltros.tsx src/modules/telefonos/stock/HojaFiltros.test.tsx
git commit -m "feat(stock): tarjeta de un móvil y hoja «Filtros» para el móvil"
```

---

### Task 4: «Móviles» en el móvil (pasos) y la cabecera

**Files:**
- Create: `src/modules/telefonos/stock/MovilesMovil.tsx`
- Create: `src/modules/telefonos/stock/StockTelefonosPage.movil.test.tsx`
- Modify: `src/modules/telefonos/stock/StockTelefonosPage.tsx`
- Modify (solo `max-md:`): `ListaModelos.tsx`, `BuscadorModelo.tsx`, `BuscadorImei.tsx`, `PestanasCapacidad.tsx`, `SelectorSim.tsx`, `MatrizColorGrado.tsx`

**Interfaces:**
- Consumes: Tasks 2 y 3; `useEsMovil` de `@/shared/lib/movil`; `simularMovil` de `@/test/movil`.
- Produces: `MovilesMovil(props)` (abajo). Nada más lo usa.

- [ ] **Step 1: Prueba de la página en el móvil** — `StockTelefonosPage.movil.test.tsx`:

```tsx
import { act, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { Route, useLocation } from 'react-router'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { simularMovil } from '@/test/movil'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { server } from '@/test/server'
import { estadoNsys, movil } from '../test/fabrica'
import { estadoStockTelefonos } from './estado'
import { StockTelefonosPage } from './StockTelefonosPage'

// El stock de StockTelefonosPage.test.tsx: iPhone 13 128GB con 001 (Azul A) y 003 (Rosa n/a), 256GB con 006; 002 y 007 de pedido,
// 004 que no cuenta (Azul B 128GB) y 008 reservado; iPhone 14 con 005.
const STOCK = [
  movil({ imeiSn: '350000000000001', color: 'Azul', grado: 'A', ubicacion: 'Caja · Listos', sku: 'i13128AzulA', dias: 2 }),
  movil({ imeiSn: '350000000000002', color: 'Azul', grado: 'A-', bateriaNueva: true, ubicacion: 'Caja · Glass', estado: 'DE_PEDIDO', sku: 'i13128AzulA-100', dias: 30 }),
  movil({ imeiSn: '350000000000003', color: 'Rosa', grado: 'n/a', ubicacion: 'En revisión', sku: null, dias: 4 }),
  movil({ imeiSn: '350000000000004', color: 'Azul', grado: 'B', ubicacion: 'Esperando pieza', estado: 'NO_CUENTA', sku: 'i13128AzulB', dias: 9 }),
  movil({ imeiSn: '350000000000005', modelo: '14', modeloMaestro: '14', ubicacion: 'Caja · Listos', sku: 'i14128AzulA', dias: 3 }),
  movil({ imeiSn: '350000000000006', capacidad: '256GB', color: 'Rosa', grado: 'B', ubicacion: 'Caja · Listos', sku: 'i13256RosaB', dias: 1 }),
  movil({ imeiSn: '350000000000007', capacidad: '512GB', ubicacion: 'Caja · Listos', estado: 'DE_PEDIDO', sku: 'i13512AzulA', dias: 50 }),
  movil({ imeiSn: '350000000000008', color: 'Azul', grado: 'n/a', ubicacion: 'Caja 7', estado: 'DE_PEDIDO', sku: 'i13128AzulNA', dias: 11,
    reserva: { pedido: '10482', cliente: 'Cliente Uno', canal: 'PARTICULARES', desde: '2026-10-16T09:14:00', aviso: null } }),
]

let giro: ReturnType<typeof simularMovil>
beforeEach(() => {
  giro = simularMovil()
  server.use(
    http.get('*/api/stock-telefonos', () => HttpResponse.json(STOCK)),
    http.get('*/api/stock-telefonos/estado', () => HttpResponse.json(estadoNsys())),
  )
})
afterEach(() => vi.unstubAllGlobals())

function DetalleFalso() {
  const desde = (useLocation().state as { desde?: string } | null)?.desde
  return <p>Detalle del IMEI{desde ? ` desde ${desde}` : ''}</p>
}
const abrir = () => renderConProviders(<StockTelefonosPage />, {
  sesion: SESION_SUPER, ruta: '/telefonos/stock',
  rutas: <Route path="/reparaciones/imeis/:imei" element={<DetalleFalso />} />,
})
// `hidden: true`: con la hoja «Filtros» abierta, Radix marca el resto de la página con aria-hidden.
const tarjetas = () => screen.getAllByRole('article', { name: /^Móvil /, hidden: true }).map((t) => t.getAttribute('aria-label')?.slice(6))

describe('Stock de teléfonos en el móvil', () => {
  it('paso Modelos: la lista y los interruptores, sin la tabla; «Pegar varios»', async () => {
    abrir()
    expect(await screen.findByRole('button', { name: 'iPhone 13: 3 en stock' })).toBeInTheDocument()
    expect(screen.getByRole('navigation', { name: 'Modelos' })).toBeInTheDocument()
    expect(screen.queryByRole('region', { name: 'Tabla de móviles' })).not.toBeInTheDocument()
    expect(screen.getByRole('switch', { name: 'Ver también lo que no cuenta como stock' })).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Pegar varios' })).toBeInTheDocument()
  })

  it('tocar un modelo pasa a su paso con «Todas» y las tarjetas en el orden de la tabla; «← Modelos» vuelve sin perder lo elegido', async () => {
    const user = userEvent.setup()
    abrir()
    await user.click(await screen.findByRole('button', { name: 'iPhone 13: 3 en stock' }))
    expect(screen.getByRole('heading', { level: 2, name: 'iPhone 13' })).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Todas: 3' })).toHaveAttribute('aria-pressed', 'true')
    expect(tarjetas()).toEqual(['350000000000006', '350000000000001', '350000000000003'])
    expect(screen.getByRole('article', { name: 'Móvil 350000000000006' })).toHaveTextContent('256 GB')
    expect(screen.queryByRole('switch')).not.toBeInTheDocument()
    await user.click(screen.getByRole('button', { name: '← Modelos' }))
    expect(screen.getByRole('button', { name: 'iPhone 13: 3 en stock' })).toHaveAttribute('aria-pressed', 'true')
    expect(estadoStockTelefonos.get().pasoMovil).toBe('modelos')
  })

  it('tocar una capacidad abre esa pestaña; una casilla de la tabla color × grado filtra y volver a tocarla lo quita', async () => {
    const user = userEvent.setup()
    abrir()
    await user.click(await screen.findByRole('button', { name: 'iPhone 13 128GB: 2' }))
    expect(screen.getByRole('button', { name: '128 GB: 2' })).toHaveAttribute('aria-pressed', 'true')
    expect(tarjetas()).toEqual(['350000000000001', '350000000000003'])
    const casilla = within(screen.getByRole('table', { name: 'Color y grado' })).getByRole('button', { name: 'Azul A: 1' })
    await user.click(casilla)
    expect(tarjetas()).toEqual(['350000000000001'])
    await user.click(within(screen.getByRole('table', { name: 'Color y grado' })).getByRole('button', { name: 'Azul A: 1' }))
    expect(tarjetas()).toEqual(['350000000000001', '350000000000003'])
  })

  it('la hoja «Filtros» cambia los mismos filtros, enseña los interruptores y ordena las tarjetas', async () => {
    const user = userEvent.setup()
    abrir()
    await user.click(await screen.findByRole('button', { name: 'iPhone 13 128GB: 2' }))
    await user.click(screen.getByRole('button', { name: 'Filtros' }))
    const hoja = screen.getByRole('dialog', { name: 'Filtros' })
    await user.click(within(hoja).getByRole('button', { name: 'Rosa (1)' }))
    expect(tarjetas()).toEqual(['350000000000003'])
    await user.click(within(hoja).getByRole('button', { name: 'Rosa (1)' }))
    await user.selectOptions(within(hoja).getByRole('combobox', { name: 'Ordenar por' }), 'Días en stock')
    expect(tarjetas()).toEqual(['350000000000003', '350000000000001'])
    await user.click(within(hoja).getByRole('switch', { name: 'Ver también lo que no cuenta como stock' }))
    expect(estadoStockTelefonos.get().verNoCuenta).toBe(true)
    await user.click(within(hoja).getByRole('button', { name: /^Ver \d+ móvil/ }))
    expect(screen.queryByRole('dialog', { name: 'Filtros' })).not.toBeInTheDocument()
    expect(tarjetas()).toContain('350000000000004')
  })

  it('tocar una tarjeta abre el IMEI desde el stock', async () => {
    const user = userEvent.setup()
    abrir()
    await user.click(await screen.findByRole('button', { name: 'iPhone 13: 3 en stock' }))
    await user.click(screen.getByRole('button', { name: 'Abrir 350000000000001' }))
    expect(await screen.findByText('Detalle del IMEI desde /telefonos/stock')).toBeInTheDocument()
  })

  it('al pasar a escritorio (girar o ensanchar) sale la tabla, con lo elegido', async () => {
    const user = userEvent.setup()
    abrir()
    await user.click(await screen.findByRole('button', { name: 'iPhone 13 128GB: 2' }))
    act(() => giro.cambiar(false))
    expect(screen.getByRole('region', { name: 'Tabla de móviles' })).toBeInTheDocument()
    expect(screen.getByRole('button', { name: '128 GB: 2' })).toHaveAttribute('aria-pressed', 'true')
    expect(screen.queryByRole('article', { name: /^Móvil / })).not.toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/telefonos/stock/StockTelefonosPage.movil.test.tsx`. Expected: FAIL (sale la tabla).

- [ ] **Step 3: `MovilesMovil.tsx`**

```tsx
import type { SortingState } from '@tanstack/react-table'
import { useEffect, useRef, useState, type ReactNode } from 'react'
import { PildoraContador } from '@/shared/ui/PildoraContador'
import { HojaFiltros } from './HojaFiltros'
import { InterruptoresStock, type PropsInterruptores } from './InterruptoresStock'
import { ListaModelos } from './ListaModelos'
import { MatrizColorGrado } from './MatrizColorGrado'
import type { FiltroSku, Filtros, ModeloLista, Movil, Pestana, PestanaSim, Sim } from './modelo'
import { PastillaSku } from './PastillaSku'
import { PestanasCapacidad } from './PestanasCapacidad'
import { SelectorSim } from './SelectorSim'
import { TarjetaMovil } from './TarjetaMovil'

export type Paso = 'modelos' | 'modelo'

type Props = {
  paso: Paso; onPaso: (p: Paso) => void
  /** Paso 1: la lista de modelos (la de la columna lateral), su buscador y los interruptores. */
  modelos: ModeloLista[]; buscador: ReactNode; elegido: string | null; interruptores: PropsInterruptores
  onAbrirModelo: (modelo: string, capacidad: string | null) => void
  /** Paso 2: lo mismo que la sección «Móviles del modelo» del escritorio. */
  modelo: ModeloLista | null; capacidad: string | null; pestanas: Pestana[]; pestanasDeSim: PestanaSim[] | null; sim: Sim | null
  onElegirSim: (s: Sim | null) => void; sku: FiltroSku | null; onQuitarSku: () => void
  delModelo: Movil[]; filtros: Filtros; onCambiarFiltros: (f: Filtros) => void; activos: number; onQuitarFiltros: () => void
  filas: Movil[]; orden: SortingState; onOrden: (o: SortingState) => void; onAbrirImei: (imeiSn: string) => void
  /** «No se pudo cargar…» o «No hay móviles en stock.»; null si hay modelos. */
  mensaje: string | null; pie: string
}

const BOTON = 'h-11 shrink-0 cursor-pointer rounded-lg border border-borde-input bg-superficie px-3 text-[14px] font-semibold text-azul-medio'

/** «Móviles» en el móvil (spec «Stock de teléfonos en el móvil»), por pasos: la lista de modelos (como la columna lateral) y, al tocar
 *  uno, ese modelo con sus pestañas, la tabla color × grado, la hoja «Filtros» y sus móviles en tarjetas. Recibe lo mismo que la vista
 *  del escritorio y llama a lo mismo; el paso vive en el store de la página (volver de un IMEI lo deja donde estaba). */
export function MovilesMovil(p: Props) {
  const [hoja, setHoja] = useState(false)
  const arriba = useRef<HTMLDivElement>(null)
  const pasoAntes = useRef(p.paso)
  // Al cambiar de paso, arriba del todo: si no, al tocar un modelo del final de la lista se vería el final del paso 2.
  useEffect(() => {
    if (pasoAntes.current === p.paso) return
    pasoAntes.current = p.paso
    arriba.current?.scrollIntoView?.({ block: 'start' })
  }, [p.paso])

  if (p.paso === 'modelos' || !p.modelo) {
    return (
      <div ref={arriba} className="flex flex-col gap-3">
        <div className="flex flex-col gap-1 rounded-md bg-superficie p-2">
          <InterruptoresStock {...p.interruptores} clase="min-h-11 w-full text-[14px]" />
        </div>
        {p.mensaje && <p className="p-4 text-[13px] text-azul-gris">{p.mensaje}</p>}
        <ListaModelos modelos={p.modelos} elegido={p.elegido} capacidad={p.capacidad} buscador={p.buscador}
          onAbrir={(m, c) => { p.onAbrirModelo(m, c); p.onPaso('modelo') }} />
      </div>
    )
  }
  const modelo = p.modelo
  const n = p.filas.length
  return (
    <section ref={arriba} aria-label="Móviles del modelo" className="flex flex-col gap-2.5">
      <div className="flex items-center gap-2">
        <button type="button" onClick={() => p.onPaso('modelos')} className={BOTON}>← Modelos</button>
        <h2 className="min-w-0 truncate text-[17px] font-bold text-azul-noche">{modelo.clave}</h2>
        <span className="ml-auto shrink-0"><PildoraContador texto={`${n} ${n === 1 ? 'móvil' : 'móviles'}`} /></span>
      </div>
      <div className="-mx-3 flex items-center gap-2 overflow-x-auto px-3 pb-1">
        <PestanasCapacidad pestanas={p.pestanas} elegida={p.capacidad} onElegir={(c) => p.onAbrirModelo(modelo.clave, c)} />
        {p.pestanasDeSim && <SelectorSim pestanas={p.pestanasDeSim} elegida={p.sim} onElegir={p.onElegirSim} />}
      </div>
      {(p.sku || p.activos > 0) && (
        <div className="flex flex-wrap items-center gap-2">
          {p.sku && <PastillaSku sku={p.sku} onQuitar={p.onQuitarSku} />}
          {p.activos > 0 && (
            <button type="button" onClick={p.onQuitarFiltros} className="min-h-11 cursor-pointer text-[14px] font-bold text-texto-accion">
              {`Quitar filtros (${p.activos})`}
            </button>
          )}
        </div>
      )}
      <div className="-mx-3 overflow-x-auto px-3">
        <MatrizColorGrado moviles={p.delModelo} filtros={p.filtros} onCambiar={p.onCambiarFiltros} />
      </div>
      <button type="button" onClick={() => setHoja(true)} className={`${BOTON} w-full`}>{`Filtros${p.activos > 0 ? ` (${p.activos})` : ''}`}</button>
      <div className="flex flex-col gap-2">
        {n === 0 ? <p className="py-6 text-center text-[13px] text-azul-gris">Ningún móvil con estos filtros</p>
          : p.filas.map((m) => <TarjetaMovil key={`${m.imeiSn}|${m.lote}`} m={m} conCapacidad={p.capacidad === null} sku={p.sku} onAbrir={p.onAbrirImei} />)}
      </div>
      <p className="text-[11.5px] text-azul-gris">{p.pie}</p>
      <HojaFiltros abierta={hoja} onCerrar={() => setHoja(false)} moviles={p.delModelo} filtros={p.filtros} onCambiar={p.onCambiarFiltros}
        activos={p.activos} onQuitar={p.onQuitarFiltros} nVisibles={n} orden={p.orden} onOrden={p.onOrden} conCapacidad={p.capacidad === null}
        interruptores={p.interruptores} />
    </section>
  )
}
```

(«Quitar filtros (n)» lleva el mismo nombre que en el escritorio. Con la hoja abierta hay dos botones «Quitar filtros…»: el de la hoja se llama «Quitar filtros», sin número.)

- [ ] **Step 4: La página** — en `StockTelefonosPage.tsx`:

1. Imports: `import { useEsMovil } from '@/shared/lib/movil'`, `import { InterruptoresStock, type PropsInterruptores } from './InterruptoresStock'` (ya está de la Task 2), `import { MovilesMovil, type Paso } from './MovilesMovil'`, `import { ordenarComoTabla } from './ordenMoviles'`.
2. Tras `const navigate = useNavigate()`: `const movil = useEsMovil()`. En la desestructuración del store, añadir `pasoMovil`.
3. Tras `const cambiarOrden = …`:

```tsx
  // Móvil: el paso de «Móviles», las tarjetas en el orden de la tabla y los interruptores (en el paso Modelos y en la hoja «Filtros»).
  const setPaso = (p: Paso) => setEstado((e) => ({ ...e, pasoMovil: p }))
  const filasMovil = useMemo(() => ordenarComoTabla(filas, orden), [filas, orden])
  const interruptores: PropsInterruptores = {
    verNoCuenta, verReservados, nReservados,
    onNoCuenta: () => setEstado((e) => ({ ...e, verNoCuenta: !e.verNoCuenta })),
    onReservados: () => setEstado((e) => ({ ...e, verReservados: !e.verReservados })),
  }
  const buscadorModelo = (
    <BuscadorModelo lista={lista} moviles={moviles} texto={textoModelo} sugerencias={sugerencias}
      onTexto={(t) => setEstado((e) => ({ ...e, textoModelo: t }))} onAbrir={(d) => { abrirModelo(d); if (movil) setPaso('modelo') }} />
  )
  const sinModelo = modelo ? null : sinCargar ? 'No se pudo cargar el stock de teléfonos.' : stock.data ? 'No hay móviles en stock.' : null
```

4. Raíz: `className="flex h-[calc(100vh-var(--spacing-navbar))] flex-col p-10 max-[1500px]:p-5 max-md:h-auto max-md:p-3"`.
5. `<h1 …>`: añadir `max-md:text-[19px]`.
6. El grupo «Vista»: `className="ml-auto flex overflow-hidden rounded-lg border border-borde-input max-md:ml-0 max-md:grid max-md:w-full max-md:grid-cols-3"`; cada botón, a su `cn(…)` del principio añadirle `max-md:min-h-11 max-md:px-1 max-md:text-[13px] max-md:leading-tight`; los dos `<span>` del número, `className={cn(vista === v ? 'text-superficie' : 'text-taller-text', 'max-md:block')}`.
7. La fila del buscador: `className="mb-3 flex shrink-0 flex-wrap items-center gap-4 max-md:flex-nowrap max-md:gap-2"`; el botón: `<BotonSecundario onClick={() => setVarios('')} className="max-md:h-11 max-md:shrink-0">{movil ? 'Pegar varios' : 'Pegar varios IMEIs'}</BotonSecundario>`; los interruptores: `{!movil && <InterruptoresStock {...interruptores} />}` (sustituye a lo de la Task 2; mismo HTML).
8. En la columna del escritorio, `buscador={buscadorModelo}` (con `movil` falso hace lo mismo que antes).
9. La rama de «Móviles»: entre `vista === 'que-revisar' ? … :` y la rejilla del escritorio, la del móvil:

```tsx
        : vista === 'que-revisar' ? <VistaQueRevisar … /> : movil ? (
          <MovilesMovil paso={pasoMovil} onPaso={setPaso} modelos={visibles} buscador={buscadorModelo} elegido={modelo?.clave ?? null}
            interruptores={interruptores} onAbrirModelo={(m, c) => abrirModelo({ modelo: m, capacidad: c, sku: null })}
            modelo={modelo} capacidad={capacidad} pestanas={pestanas} pestanasDeSim={pestanasDeSim} sim={sim} onElegirSim={elegirSim}
            sku={sku} onQuitarSku={() => cambiarFiltros(filtros, null)} delModelo={delModelo} filtros={filtros}
            onCambiarFiltros={(f) => cambiarFiltros(f, sku)} activos={activos} onQuitarFiltros={() => cambiarFiltros(FILTROS_VACIOS, null)}
            filas={filasMovil} orden={orden} onOrden={cambiarOrden} onAbrirImei={abrir} mensaje={sinModelo} pie={PIE} />
        ) : (
      <div className="grid min-h-0 flex-1 grid-cols-[270px_1fr] …">  {/* la de siempre, sin cambios salvo buscador={buscadorModelo} */}
```

- [ ] **Step 5: Retoques `max-md:` de los componentes comunes** (el escritorio no cambia):
  - `ListaModelos.tsx`: el `<li>`, añadir `max-md:pb-3`; el botón del modelo, `max-md:min-h-11 max-md:items-center`; su nombre, `max-md:text-[15px]`; cada botón de capacidad, al `cn(…)` del principio `max-md:min-h-9 max-md:min-w-11 max-md:px-2.5 max-md:text-[13px]`; el `div` de las capacidades, `max-md:gap-1.5`.
  - `BuscadorModelo.tsx`: el `input`, `max-md:h-11 max-md:text-base`; cada sugerencia, `max-md:min-h-11`.
  - `BuscadorImei.tsx`: el `div` de fuera, `relative max-md:min-w-0 max-md:flex-1`; el `input`, `max-md:h-11 max-md:w-full max-md:text-base`; la lista, `max-md:w-full`; cada sugerencia, `max-md:min-h-11`.
  - `PestanasCapacidad.tsx`: el grupo, `max-md:shrink-0`; cada botón, `max-md:min-h-11 max-md:px-3.5 max-md:text-[13px]`.
  - `SelectorSim.tsx`: el `div` de fuera, `max-md:shrink-0`; cada botón, `max-md:min-h-11 max-md:px-3.5 max-md:text-[13px]`.
  - `MatrizColorGrado.tsx` (la columna del color fija y casillas de 44 × 44):
    - la tabla: `max-md:text-[14px]`;
    - el `th` «color \ grado»: `max-md:sticky max-md:left-0 max-md:z-[1] max-md:bg-superficie`;
    - el botón de cada grado: `className="cursor-pointer max-md:min-h-11 max-md:min-w-11"`;
    - el `th` de cada color: `className={cn('border-b border-pill-bg py-0.5 pr-2.5 pl-1 text-left font-semibold whitespace-nowrap max-md:sticky max-md:left-0 max-md:z-[1]', colorElegido(filtros, c) ? 'bg-azul-noche text-superficie' : 'max-md:bg-superficie')}` (el fondo blanco solo si no está elegido: si no, taparía el azul);
    - el botón de cada color: `max-md:min-h-11`;
    - el `td` de cada casilla: `max-md:h-11 max-md:min-w-11`;
    - el `th` «Total» de la última fila: `cn('px-1 text-left max-md:sticky max-md:left-0', TOTAL)`.

- [ ] **Step 6: Pasa** — `npx vitest run src/modules/telefonos`. Expected: PASS, también `StockTelefonosPage.test.tsx` sin cambios.

- [ ] **Step 7: Mirarlo** — compilar y servir (ver Global Constraints) y, con Playwright a 390×844 y `prepararApiFalsa(page, { stock: STOCK_FALSO })` (un script de un solo uso fuera del repo, en el scratchpad), capturar `/telefonos/stock` en el paso Modelos, en «iPhone 13» y con la hoja «Filtros» abierta. Abrir las capturas con Read: nada se sale de lado (`main.scrollWidth - main.clientWidth <= 0`), la columna del color fija al deslizar la tabla, botones grandes. Comparar con el prototipo (`docs/superpowers/specs/assets/2026-12-17-movil-stock-telefonos-prototipo.html`, raíz). Arreglar lo que no cuadre antes del commit.

- [ ] **Step 8: Prueba visual de escritorio** — Expected: 78 passed.

- [ ] **Step 9: Commit**

```bash
git add src/modules/telefonos/stock
git commit -m "feat(stock): Móviles en el móvil por pasos (modelos y un modelo), hoja de filtros y móviles en tarjetas"
```

---

### Task 5: «Por pasar a NSYS» en el móvil (tarjetas de arriba, Color, Grado y No está en NSYS)

Cada lista da sus columnas **una vez** (`Columna<T>`: nombre, clases de la celda y contenido); la tabla del escritorio las pinta en `<td>` (el mismo HTML de hoy) y el móvil, en tarjetas. Esta tarea hace las tres listas con «Hecho»; la Task 6, las demás.

**Files:**
- Create: `src/modules/telefonos/stock/TarjetaFila.tsx`
- Create: `src/modules/telefonos/stock/PorPasarNsys.movil.test.tsx`
- Modify: `src/modules/telefonos/stock/ListasPorPasar.tsx` (`Imei`, `PEQUENO`, `TablaConHecho`, `ListaColor`, `ListaGrado`, `ListaAltas`)
- Modify (solo `max-md:`): `CeldaHecho.tsx`, `EnlaceIgnorar.tsx`, `TarjetasNsys.tsx`, `PorPasarNsys.tsx`

**Interfaces:**
- Produces (Task 6): `TarjetaFila.tsx` → `type Columna<T> = { nombre: string; clase?: string; celda: (f: T) => ReactNode }`; `TarjetaFila<T>({ fila, columnas, etiqueta, gris?, acciones? })` (`<article aria-label={etiqueta}>`: la primera columna arriba y en grande, las demás «nombre: contenido», los botones abajo); `ListaFilas({ nombre, vacio, children })` (`<section aria-label={nombre}>`, o el texto `vacio` sin hijos). En `ListasPorPasar.tsx`, `PEQUENO` con sus `max-md:` y `Imei` con los suyos.

- [ ] **Step 1: Prueba** — `PorPasarNsys.movil.test.tsx`:

```tsx
import { screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import type { TarjetasPorPasar } from '@/shared/api/client'
import { simularMovil } from '@/test/movil'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { server } from '@/test/server'
import { filaAlta, filaColor, filaGrado, tarjetas } from '../test/fabrica'
import { PorPasarNsys } from './PorPasarNsys'

const HECHO = { hechoPor: 'Supertécnico 1', hechoEn: '2026-10-25T12:31:00', hechoVolvio: null }

function pintar(t: TarjetasPorPasar, onAbrirImei = vi.fn()) {
  renderConProviders(<PorPasarNsys tarjetas={t} cargando={false} error={false} onAbrirImei={onAbrirImei} />, { sesion: SESION_SUPER })
  return onAbrirImei
}

beforeEach(() => { simularMovil() })
afterEach(() => vi.unstubAllGlobals())

describe('«Por pasar a NSYS» en el móvil', () => {
  it('Color: cada fila en una tarjeta con lo de sus columnas, sin tabla; el IMEI abre el detalle', async () => {
    const abrir = pintar(tarjetas({ color: [filaColor({ tambienGrado: true })] }))
    expect(screen.queryByRole('table', { name: 'Cambio de color' })).not.toBeInTheDocument()
    const t = within(screen.getByRole('region', { name: 'Cambio de color' })).getByRole('article', { name: 'Cambio de color: 350000000000011' })
    for (const texto of ['Modelo: iPhone 13 128GB', 'Color: Blue → (PRODUCT)RED', 'también en «Cambio de grado» (después)', 'Caja: CAJA LISTOS',
      'Poner en NSYS: Apple iPhone 13 128GB (PRODUCT)RED', 'Desde: 24/10/2026 10:12']) expect(t).toHaveTextContent(texto)
    await userEvent.click(within(t).getByRole('button', { name: 'Abrir 350000000000011' }))
    expect(abrir).toHaveBeenCalledWith('350000000000011')
  })

  it('«Hecho» manda la marca; la marcada sale en gris con «deshacer»; «✓ Marcar todo» va a todo el ancho', async () => {
    let cuerpo: unknown = null
    server.use(http.put('*/api/stock-telefonos/por-pasar/hecho', async ({ request }) => { cuerpo = await request.json(); return HttpResponse.json({}) }))
    pintar(tarjetas({ color: [filaColor(), filaColor({ imeiSn: '350000000000012', ...HECHO })] }))
    expect(screen.getByRole('button', { name: '✓ Marcar todo (1)' })).toHaveClass('w-full')
    expect(screen.getByRole('article', { name: 'Cambio de color: 350000000000012' })).toHaveClass('bg-badge-neutro-bg')
    expect(screen.getByRole('button', { name: 'Deshacer Hecho de 350000000000012' })).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Hecho 350000000000011' }))
    await waitFor(() => expect(cuerpo).toEqual({ tarjeta: 'COLOR', imeis: ['350000000000011'] }))
  })

  it('Grado y No está en NSYS, también en tarjetas; «descartar» abre su ventana', async () => {
    pintar(tarjetas({ grado: [filaGrado()], altas: [filaAlta()] }))
    await userEvent.click(screen.getByRole('button', { name: 'Cambio de grado' }))
    expect(screen.getByRole('article', { name: 'Cambio de grado: 350000000000022' })).toHaveTextContent('Grado: A → A100')
    await userEvent.click(screen.getByRole('button', { name: 'No está en NSYS' }))
    const alta = screen.getByRole('article', { name: 'No está en NSYS: 350000000000088' })
    expect(alta).toHaveTextContent('Técnico: Técnico 2')
    await userEvent.click(within(alta).getByRole('button', { name: 'Descartar 350000000000088' }))
    expect(await screen.findByRole('dialog')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/telefonos/stock/PorPasarNsys.movil.test.tsx`. Expected: FAIL (salen las tablas).

- [ ] **Step 3: `TarjetaFila.tsx`**

```tsx
import { Children, type ReactNode } from 'react'
import { cn } from '@/shared/lib/utils'

/** Una columna de una lista de «Por pasar a NSYS»: su cabecera, las clases de su celda en la tabla y su contenido. La tabla del
 *  escritorio la pinta en un `<td>`; la tarjeta del móvil, como «nombre: contenido». Así cada lista da sus columnas una vez. */
export type Columna<T> = { nombre: string; clase?: string; celda: (f: T) => ReactNode }

type Props<T> = { fila: T; columnas: Columna<T>[]; etiqueta: string; gris?: boolean; acciones?: ReactNode }

/** Una fila en el móvil (spec «Stock de teléfonos en el móvil»): la primera columna (el IMEI) arriba y en grande, las demás como
 *  «nombre: contenido» y los botones abajo. Las marcadas, en gris como la fila. */
export function TarjetaFila<T>({ fila, columnas, etiqueta, gris = false, acciones }: Props<T>) {
  const [primera, ...resto] = columnas
  return (
    <article aria-label={etiqueta}
      className={cn('rounded-[10px] border border-fila-sep bg-superficie px-3 py-2.5 text-[13px] text-azul-medio', gris && 'bg-badge-neutro-bg text-texto-suave')}>
      {primera && <div className={cn(primera.clase, 'text-[15px]')}>{primera.celda(fila)}</div>}
      <dl className="mt-1.5 flex flex-col gap-1">
        {resto.map((c) => (
          <div key={c.nombre}>
            <dt className="inline font-semibold text-azul-gris">{`${c.nombre}: `}</dt>
            <dd className="inline">{c.celda(fila)}</dd>
          </div>
        ))}
      </dl>
      {acciones && <div className="mt-2.5 flex flex-wrap items-center gap-2">{acciones}</div>}
    </article>
  )
}

/** Las tarjetas de una lista, con el nombre de su tabla; sin filas, el texto de vacío. */
export function ListaFilas({ nombre, vacio, children }: { nombre: string; vacio: string; children: ReactNode }) {
  return (
    <section aria-label={nombre} className="flex flex-col gap-2">
      {Children.count(children) > 0 ? children : <p className="py-4 text-[13px] text-azul-gris">{vacio}</p>}
    </section>
  )
}
```

- [ ] **Step 4: `ListasPorPasar.tsx`, la parte con «Hecho»**

Imports: añadir `import { useEsMovil } from '@/shared/lib/movil'` y `import { ListaFilas, TarjetaFila, type Columna } from './TarjetaFila'`; quitar `type ReactNode` del import de `react` si ya no se usa.

`PEQUENO` (también lo usan «Corregir…», «✓ Revisado» y «Copiar IMEIs»): añadir al final ` max-md:h-11 max-md:px-4 max-md:text-[14px]`.

`Imei`: a su `className`, añadir ` max-md:min-h-11 max-md:text-[15px] max-md:font-bold`.

`TablaConHecho`, entera:

```tsx
/** Una lista con «Hecho»: «✓ Marcar todo (n)» (lo pendiente) y las filas marcadas en gris. En el escritorio, la tabla de siempre; en el
 *  móvil, «Marcar todo» a todo el ancho y una tarjeta por fila, con los mismos botones. */
function TablaConHecho<T extends ConHecho & { imeiSn: string }>({ nombre, columnas, filas, vacio, ocupado, onMarcar, onDeshacer, onDescartar, onIgnorar }:
  Omit<ConHechoProps<T>, 'onAbrirImei'> & { nombre: string; columnas: Columna<T>[]; onDescartar?: (imeiSn: string) => void; onIgnorar?: (imeiSn: string) => void }) {
  const movil = useEsMovil()
  const n = pendientes(filas).length
  const hecho = (f: T) => (
    <CeldaHecho fila={f} imeiSn={f.imeiSn} ocupado={ocupado} onMarcar={() => onMarcar([f.imeiSn])} onDeshacer={() => onDeshacer(f.imeiSn)}
      onDescartar={onDescartar ? () => onDescartar(f.imeiSn) : undefined} onIgnorar={onIgnorar && 'vueltoDesde' in f && f.vueltoDesde ? () => onIgnorar(f.imeiSn) : undefined} />
  )
  const marcarTodo = (
    <button type="button" disabled={n === 0 || ocupado} title="Marca como hechas todas las filas pendientes"
      onClick={() => onMarcar(pendientes(filas).map((f) => f.imeiSn))} className={movil ? cn(PEQUENO, 'w-full') : PEQUENO}>{`✓ Marcar todo (${n})`}</button>
  )
  if (movil) {
    return (
      <div className="flex flex-col gap-2.5">
        {marcarTodo}
        <ListaFilas nombre={nombre} vacio={vacio}>
          {filas.map((f) => <TarjetaFila key={f.imeiSn} fila={f} columnas={columnas} etiqueta={`${nombre}: ${f.imeiSn}`} gris={marcada(f)} acciones={hecho(f)} />)}
        </ListaFilas>
      </div>
    )
  }
  return (
    <div className="min-h-0 flex-1 overflow-auto rounded-lg border border-fila-sep">
      <table aria-label={nombre} className="w-full border-collapse text-[12.5px] text-azul-medio">
        <thead className="sticky top-0 bg-crema">
          <tr>
            {columnas.map((c) => <th key={c.nombre} scope="col" className="px-2 py-1.5 text-left font-bold whitespace-nowrap">{c.nombre}</th>)}
            <th scope="col" className="px-2 py-1.5 text-left">{marcarTodo}</th>
          </tr>
        </thead>
        <tbody>
          {filas.length === 0 && (
            <tr><td colSpan={columnas.length + 1} className="px-2 py-3 text-[12px] text-azul-gris">{vacio}</td></tr>
          )}
          {filas.map((f) => (
            <tr key={f.imeiSn} className={cn('border-t border-fila-sep', marcada(f) && 'bg-badge-neutro-bg text-texto-suave')}>
              {columnas.map((c) => <td key={c.nombre} className={cn(CELDA, c.clase)}>{c.celda(f)}</td>)}
              <td className={cn(CELDA, 'whitespace-nowrap')}>{hecho(f)}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  )
}
```

Las tres listas: sus celdas pasan a columnas (el mismo contenido y las mismas clases que los `<td>` de hoy; `cn(CELDA, undefined)` da `CELDA`, como el `<td className={CELDA}>` de antes):

```tsx
const columnasColor = (onAbrirImei: (imeiSn: string) => void): Columna<FilaColorNsys>[] => [
  { nombre: 'IMEI', celda: (f) => <><Imei imeiSn={f.imeiSn} onAbrir={onAbrirImei} /><Vuelta f={f} /></> },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDeFila(f) },
  {
    nombre: 'Color', clase: 'whitespace-nowrap',
    celda: (f) => (
      <>
        <span className={CAMBIA_COLOR}>{`${f.colorDe ?? '—'} → ${f.colorA ?? '—'}`}</span>
        {f.tambienGrado && <span className={GRIS}>también en «Cambio de grado» (después)</span>}
      </>
    ),
  },
  { nombre: 'En NSYS hoy', celda: (f) => f.productoNsys ?? '—' },
  { nombre: 'Caja', clase: 'whitespace-nowrap', celda: (f) => <Caja caja={f.caja} /> },
  {
    nombre: 'Poner en NSYS',
    celda: (f) => (
      <>
        {f.ponerProducto
          ? <b className="text-azul-noche"><Resaltado texto={f.ponerProducto} parte={f.colorA} />{f.compruebalo && <span className="font-semibold text-fila-solicitud-brd">{` (${COMPRUEBALO})`}</span>}</b>
          : <><span className="font-semibold text-fila-solicitud-brd">{SIN_PRODUCTO_NSYS}</span><br /><span className={FUERA}>no va en la plantilla</span></>}
        <span className={GRIS}>{`grado ${f.gradoNsys || '—'} `}<span className="text-texto-suave">(el de NSYS hoy)</span></span>
      </>
    ),
  },
  { nombre: 'Por qué', clase: 'min-w-[220px]', celda: (f) => f.porQue.map((p, i) => <span key={i} className="block">{textoPorQue(p)}</span>) },
  { nombre: 'Desde', clase: 'whitespace-nowrap', celda: (f) => textoDesde(f.desde) },
]

const columnasGrado = (onAbrirImei: (imeiSn: string) => void): Columna<FilaGradoNsys>[] => [
  { nombre: 'IMEI', celda: (f) => <><Imei imeiSn={f.imeiSn} onAbrir={onAbrirImei} /><Vuelta f={f} /></> },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDeFila(f) },
  {
    nombre: 'Grado', clase: 'whitespace-nowrap',
    celda: (f) => (
      <>
        <span className={CAMBIA_GRADO}>{`${f.gradoDe ?? '—'} → ${f.gradoA ?? '—'}`}</span>
        {f.conColor && <span className={GRIS}>primero su cambio de color</span>}
      </>
    ),
  },
  { nombre: 'Producto en NSYS hoy', celda: (f) => f.productoNsys ?? '—' },
  { nombre: 'Por qué', clase: 'min-w-[220px]', celda: (f) => f.porQue.map((p, i) => <span key={i} className="block">{textoPorQue(p)}</span>) },
  { nombre: 'Desde', clase: 'whitespace-nowrap', celda: (f) => textoDesde(f.desde) },
]

const columnasAltas = (onAbrirImei: (imeiSn: string) => void): Columna<FilaAltaNsys>[] => [
  {
    nombre: 'IMEI',
    celda: (f) => <><Imei imeiSn={f.imeiSn} onAbrir={onAbrirImei} />{textoDescartadoAntes(f) && <span className={AMBAR}>{textoDescartadoAntes(f)}</span>}</>,
  },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => <>{modeloDelTaller(f)}<span className={GRIS}>el del taller</span></> },
  { nombre: 'Último trabajo', clase: 'whitespace-nowrap', celda: (f) => textoUltimoTrabajo(f) },
  { nombre: 'Técnico', clase: 'whitespace-nowrap', celda: (f) => f.tecnico ?? '—' },
  { nombre: 'Cliente', clase: 'whitespace-nowrap', celda: (f) => f.cliente ?? '—' },
  { nombre: 'Trabajos', clase: 'text-right whitespace-nowrap', celda: (f) => f.trabajos },
  { nombre: 'Desde', clase: 'whitespace-nowrap', celda: (f) => diaNsys(f.desde) },
]
```

y en `ListaColor`, `ListaGrado` y `ListaAltas`, el `TablaConHecho` pasa a `columnas={columnasColor(onAbrirImei)}` (y `columnasGrado`, `columnasAltas`) en vez de `columnas={[…]}` y `celdas={…}`. Lo demás de cada lista (sus `Ignorados` y `Descartados`), igual.

- [ ] **Step 5: Retoques `max-md:`**
  - `CeldaHecho.tsx`: a `BOTON`, añadir al final ` max-md:h-11 max-md:px-4 max-md:text-[14px]`; nueva constante `const ENLACE_MOVIL = 'max-md:ml-0 max-md:inline-flex max-md:h-11 max-md:items-center max-md:rounded-lg max-md:border max-md:border-borde-input max-md:px-3 max-md:text-[13px]'` (en el móvil, «deshacer» y «descartar» son botones de 44 px); el `className` de «deshacer» pasa a `cn('block cursor-pointer text-[11px] text-azul-noche hover:underline disabled:opacity-40', ENLACE_MOVIL)` y el de «descartar» a `cn('ml-2 cursor-pointer text-[11px] text-texto-suave hover:text-fila-urgente-brd disabled:cursor-not-allowed disabled:opacity-40', ENLACE_MOVIL)` (importar `cn`); el aviso `volvio`, añadir `max-md:max-w-none max-md:basis-full`.
  - `EnlaceIgnorar.tsx`: a la primera cadena del `cn`, añadir ` max-md:ml-0 max-md:inline-flex max-md:h-11 max-md:items-center max-md:rounded-lg max-md:border max-md:border-borde-input max-md:px-3 max-md:text-[13px]`.
  - `TarjetasNsys.tsx`: el contenedor, `grid shrink-0 grid-cols-5 gap-2.5 max-md:-mx-3 max-md:flex max-md:overflow-x-auto max-md:px-3 max-md:pb-1` (se desliza de lado); cada `article`, añadir `max-md:w-[150px] max-md:shrink-0`; el botón del nombre, `max-md:min-h-9`.
  - `PorPasarNsys.tsx`: a `BOTON`, añadir al final ` max-md:h-auto max-md:min-h-9 max-md:py-1 max-md:text-left max-md:whitespace-normal` (los de dentro de las tarjetas: 36 px, y el texto se parte en el ancho de la tarjeta).

- [ ] **Step 6: Pasa** — `npx vitest run src/modules/telefonos/stock`. Expected: PASS (las pruebas de escritorio de `PorPasarNsys.test.tsx`, sin cambios, también).

- [ ] **Step 7: Prueba visual de escritorio** — Expected: 78 passed.

- [ ] **Step 8: Commit**

```bash
git add src/modules/telefonos/stock
git commit -m "feat(stock): Por pasar a NSYS en el móvil: tarjetas que se deslizan y Color, Grado y No está en NSYS en tarjetas"
```

---

### Task 6: «Por pasar a NSYS» en el móvil (Revisar a mano, Fuera de su caja, Descartados e Ignorados)

**Files:**
- Modify: `src/modules/telefonos/stock/ListasPorPasar.tsx` (`Descartados`, `Ignorados`, `ListaRevisar`, `ListaCajas`)
- Modify: `src/modules/telefonos/stock/PorPasarNsys.movil.test.tsx`

**Interfaces:**
- Consumes: `Columna`, `TarjetaFila`, `ListaFilas` y `PEQUENO`/`Imei` de la Task 5.

- [ ] **Step 1: Pruebas** — añadir a `PorPasarNsys.movil.test.tsx` (y a su import de la fábrica, `filaCaja, filaDescartada, filaIgnorada, filaRevisar, filaSinGrado`):

```tsx
  it('Revisar a mano: sin grado y avisos en tarjetas, con «Corregir…» y «✓ Revisado»', async () => {
    let revisado = false
    server.use(http.post('*/api/stock-telefonos/por-pasar/avisos/:id/revisado', () => { revisado = true; return HttpResponse.json({}) }))
    const abrir = pintar(tarjetas({ revisar: [filaRevisar()], sinGrado: [filaSinGrado()] }))
    await userEvent.click(screen.getByRole('button', { name: 'Revisar a mano' }))
    expect(screen.queryByRole('table', { name: 'Revisar a mano' })).not.toBeInTheDocument()
    const sinGrado = screen.getByRole('article', { name: 'Revisar a mano: 350000000000201' })
    expect(sinGrado).toHaveTextContent('Qué pasa:')
    await userEvent.click(within(sinGrado).getByRole('button', { name: 'Corregir 350000000000201' }))
    expect(abrir).toHaveBeenCalledWith('350000000000201')
    const aviso = screen.getByRole('article', { name: 'Revisar a mano: 350000000000101' })
    expect(aviso).toHaveTextContent('Reparación: R20261022_2')
    await userEvent.click(within(aviso).getByRole('button', { name: 'Revisado R20261022_2 de 350000000000101' }))
    await waitFor(() => expect(revisado).toBe(true))
  })

  it('Fuera de su caja: cada caja con «Copiar IMEIs» a todo el ancho y sus móviles en tarjetas', async () => {
    pintar(tarjetas({ cajas: [filaCaja()] }))
    await userEvent.click(screen.getByRole('button', { name: 'Fuera de su caja' }))
    expect(screen.getByText('Llevar a «CF021»')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Copiar IMEIs para CF021' })).toHaveClass('w-full')
    expect(screen.getByRole('article', { name: 'Fuera de su caja: 350000000000214' })).toHaveTextContent('Caja de hoy en NSYS: CAJA REP. OFICINA')
  })

  it('Ignorados y Descartados: plegables, con sus filas en tarjetas y «deshacer»', async () => {
    pintar(tarjetas({ color: [filaColor()], ignorados: [filaIgnorada()], altas: [filaAlta()], descartadas: [filaDescartada()] }))
    await userEvent.click(screen.getByRole('button', { name: 'Ver ignorados (1)' }))
    expect(screen.getByRole('article', { name: 'Ignorado: 350000000000123' })).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Deshacer ignorar 350000000000123' })).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'No está en NSYS' }))
    await userEvent.click(screen.getByRole('button', { name: 'Ver descartados (1)' }))
    expect(screen.getByRole('article', { name: 'Descartado: SIN-IMEI-CAM' })).toHaveTextContent('Motivo: «no es un móvil, es una cámara»')
    expect(screen.getByRole('button', { name: 'Deshacer descarte de SIN-IMEI-CAM' })).toBeInTheDocument()
  })
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/telefonos/stock/PorPasarNsys.movil.test.tsx`. Expected: los tres nuevos FAIL.

- [ ] **Step 3: Las columnas de las cuatro** — en `ListasPorPasar.tsx`:

```tsx
const IMEI_GRIS = 'font-mono text-[11.5px] whitespace-nowrap'
/** El botón «deshacer» de Descartados e Ignorados: en el móvil, de 44 px. */
const DESHACER = 'cursor-pointer text-[11px] text-azul-noche hover:underline disabled:opacity-40'
const DESHACER_MOVIL = 'h-11 cursor-pointer rounded-lg border border-borde-input bg-superficie px-4 text-[14px] font-semibold text-azul-medio disabled:cursor-not-allowed disabled:opacity-40'
const PLEGABLE = 'cursor-pointer text-[12px] text-azul-gris hover:underline'

const COLUMNAS_DESCARTADOS: Columna<FilaDescartadaNsys>[] = [
  { nombre: 'IMEI', clase: IMEI_GRIS, celda: (f) => f.imeiSn },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDelTaller(f) },
  { nombre: 'Último trabajo', clase: 'whitespace-nowrap', celda: (f) => textoUltimoTrabajo(f) },
  { nombre: 'Descartado', clase: 'whitespace-nowrap', celda: (f) => textoDescartado(f) },
  { nombre: 'Motivo', clase: 'italic', celda: (f) => `«${f.motivo}»` },
]

const COLUMNAS_IGNORADOS: Columna<FilaIgnoradaNsys>[] = [
  { nombre: 'IMEI', clase: IMEI_GRIS, celda: (f) => f.imeiSn },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDeFila(f) },
  { nombre: 'En NSYS', clase: 'whitespace-nowrap', celda: (f) => textoEnNsys(f) },
  { nombre: 'Ignorado', clase: 'whitespace-nowrap', celda: (f) => textoIgnorado(f) },
]

const columnasSinGrado = (onAbrirImei: (imeiSn: string) => void): Columna<FilaSinGradoNsys>[] => [
  { nombre: 'IMEI', celda: (f) => <><Imei imeiSn={f.imeiSn} onAbrir={onAbrirImei} /><Vuelta f={f} /></> },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDeFila(f) },
  {
    nombre: 'Qué pasa', clase: 'min-w-[300px]',
    celda: (f) => {
      const bateria = textoBateriaDeFila(f)
      return (
        <>
          <span className={cn('mb-0.5 inline-block rounded px-1.5 text-[10.5px] font-bold', ETIQUETA.SIN_GRADO)}>{ETIQUETA_SIN_GRADO}</span>
          <span className="block">{textoGradoNsys(f)}</span>
          {bateria && <span className={GRIS}>{bateria}</span>}
        </>
      )
    },
  },
  { nombre: 'Qué hacer', clase: 'min-w-[220px] text-[12px]', celda: () => QUE_HACER_SIN_GRADO },
  { nombre: 'Reparación', clase: 'whitespace-nowrap', celda: (f) => textoUltimoTrabajoSinGrado(f) },
]

const columnasAviso = (onAbrirImei: (imeiSn: string) => void): Columna<FilaRevisarNsys>[] => [
  { nombre: 'IMEI', celda: (f) => <><Imei imeiSn={f.imeiSn} onAbrir={onAbrirImei} /><Vuelta f={f} /></> },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDeFila(f) },
  {
    nombre: 'Qué pasa', clase: 'min-w-[300px]',
    celda: (f) => (
      <>
        <span className={cn('mb-0.5 inline-block rounded px-1.5 text-[10.5px] font-bold', ETIQUETA[f.tipo])}>{ETIQUETA_AVISO[f.tipo] ?? f.tipo}</span>
        <span className="block">{textoAvisoTaller({ tipo: f.tipo, causa: f.causa, dato: f.dato, de: f.de, idRep: f.idRep, usuario: f.usuario, motivo: f.motivo })}</span>
      </>
    ),
  },
  { nombre: 'Qué hacer', clase: 'min-w-[220px] text-[12px]', celda: (f) => queHacerAviso(f.tipo, f.dato) },
  { nombre: 'Reparación', clase: 'whitespace-nowrap', celda: (f) => <>{f.idRep}<span className={GRIS}>{`${f.usuario ?? '—'} · ${textoDesde(f.fecha)}`}</span></> },
]

const columnasCajas = (onAbrirImei: (imeiSn: string) => void): Columna<FilaCajaNsys>[] => [
  { nombre: 'IMEI', clase: 'whitespace-nowrap', celda: (f) => <Imei imeiSn={f.imeiSn} onAbrir={onAbrirImei} /> },
  { nombre: 'Modelo', clase: 'whitespace-nowrap', celda: (f) => modeloDeFila(f) },
  { nombre: 'Color', clase: 'whitespace-nowrap', celda: (f) => f.color ?? '—' },
  {
    nombre: 'Grado', clase: 'whitespace-nowrap',
    celda: (f) => {
      const nota = notaGradoNsys(f)
      return <><PildoraGrado grado={f.grado} />{nota && <span className={GRIS}>{nota}</span>}</>
    },
  },
  {
    nombre: 'Caja de hoy en NSYS', clase: 'whitespace-nowrap',
    celda: (f) => <>{f.caja ? f.caja : <span className="font-semibold text-ambar-grafico">{SIN_CAJA}</span>}<span className={GRIS}>{f.ubicacion ?? '—'}</span></>,
  },
]
```

- [ ] **Step 4: `Descartados` e `Ignorados`** (mismo HTML en el escritorio; la cabecera vacía del final sigue siendo un `<th>` vacío con las mismas clases):

```tsx
function Descartados({ filas, ocupado, onRecuperar }: { filas: FilaDescartadaNsys[]; ocupado: boolean; onRecuperar: (imeiSn: string) => void }) {
  const movil = useEsMovil()
  const [abierto, setAbierto] = useState(false)
  const deshacer = (f: FilaDescartadaNsys) => (
    <button type="button" disabled={ocupado} aria-label={`Deshacer descarte de ${f.imeiSn}`} onClick={() => onRecuperar(f.imeiSn)}
      className={movil ? DESHACER_MOVIL : DESHACER}>deshacer</button>
  )
  return (
    <div className="shrink-0">
      <button type="button" aria-expanded={abierto} onClick={() => setAbierto(!abierto)}
        className={movil ? cn(PLEGABLE, 'min-h-11 text-[14px]') : PLEGABLE}>{textoVerDescartados(filas.length, abierto)}</button>
      {abierto && (movil ? (
        <div className="mt-1.5 flex flex-col gap-2">
          {filas.map((f) => <TarjetaFila key={f.imeiSn} fila={f} columnas={COLUMNAS_DESCARTADOS} etiqueta={`Descartado: ${f.imeiSn}`} gris acciones={deshacer(f)} />)}
        </div>
      ) : (
        <div className="mt-1.5 max-h-[220px] overflow-auto rounded-lg border border-fila-sep">
          <table aria-label="Descartados" className="w-full border-collapse bg-badge-neutro-bg text-[12.5px] text-texto-suave">
            <thead>
              <tr>{[...COLUMNAS_DESCARTADOS.map((c) => c.nombre), ''].map((c, i) => <th key={i} scope="col" className="px-2 py-1.5 text-left font-bold whitespace-nowrap">{c}</th>)}</tr>
            </thead>
            <tbody>
              {filas.map((f) => (
                <tr key={f.imeiSn} className="border-t border-fila-sep">
                  {COLUMNAS_DESCARTADOS.map((c) => <td key={c.nombre} className={cn(CELDA, c.clase)}>{c.celda(f)}</td>)}
                  <td className={cn(CELDA, 'whitespace-nowrap')}>{deshacer(f)}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      ))}
    </div>
  )
}
```

`Ignorados`: igual, con `COLUMNAS_IGNORADOS`, `textoVerIgnorados`, `aria-label="Ignorados"` en la tabla, la etiqueta de la tarjeta `Ignorado: ${f.imeiSn}`, y el botón `aria-label={`Deshacer ignorar ${f.imeiSn}`} onClick={() => onDeshacer(f.imeiSn)}`.

- [ ] **Step 5: `ListaRevisar`**

```tsx
export function ListaRevisar({ filas, sinGrado, vacio, ocupado, onAbrirImei, onRevisado, ignorados, onIgnorar, onDeshacerIgnorado }: RevisarProps) {
  const movil = useEsMovil()
  const deSinGrado = columnasSinGrado(onAbrirImei)
  const deAviso = columnasAviso(onAbrirImei)
  const accionesSinGrado = (f: FilaSinGradoNsys) => (
    <>
      <button type="button" aria-label={`Corregir ${f.imeiSn}`} onClick={() => onAbrirImei(f.imeiSn)} className={PEQUENO}>Corregir…</button>
      {f.vueltoDesde && <EnlaceIgnorar imeiSn={f.imeiSn} ocupado={ocupado} onIgnorar={() => onIgnorar(f.imeiSn)} className="ml-2" />}
    </>
  )
  const accionesAviso = (f: FilaRevisarNsys) => (
    <span className="flex gap-1.5 max-md:flex-wrap">
      <button type="button" disabled={ocupado} aria-label={`Revisado ${f.idRep} de ${f.imeiSn}`} onClick={() => onRevisado(f.idAviso)} className={PEQUENO}>✓ Revisado</button>
      <button type="button" aria-label={`Corregir ${f.imeiSn}`} onClick={() => onAbrirImei(f.imeiSn)} className={PEQUENO}>Corregir…</button>
      {f.vueltoDesde && <EnlaceIgnorar imeiSn={f.imeiSn} ocupado={ocupado} onIgnorar={() => onIgnorar(f.imeiSn)} />}
    </span>
  )
  return (
    <div className="flex min-h-0 flex-1 flex-col gap-2">
      {movil ? (
        <ListaFilas nombre="Revisar a mano" vacio={vacio}>
          {sinGrado.map((f) => <TarjetaFila key={`sin-grado-${f.imeiSn}`} fila={f} columnas={deSinGrado} etiqueta={`Revisar a mano: ${f.imeiSn}`} acciones={accionesSinGrado(f)} />)}
          {filas.map((f) => <TarjetaFila key={f.idAviso} fila={f} columnas={deAviso} etiqueta={`Revisar a mano: ${f.imeiSn}`} acciones={accionesAviso(f)} />)}
        </ListaFilas>
      ) : (
        <div className="min-h-0 flex-1 overflow-auto rounded-lg border border-fila-sep">
          <table aria-label="Revisar a mano" className="w-full border-collapse text-[12.5px] text-azul-medio">
            <thead className="sticky top-0 bg-crema">
              <tr>{[...deAviso.map((c) => c.nombre), ''].map((c, i) => <th key={i} scope="col" className="px-2 py-1.5 text-left font-bold whitespace-nowrap">{c}</th>)}</tr>
            </thead>
            <tbody>
              {filas.length === 0 && sinGrado.length === 0 && (
                <tr><td colSpan={deAviso.length + 1} className="px-2 py-3 text-[12px] text-azul-gris">{vacio}</td></tr>
              )}
              {sinGrado.map((f) => (
                <tr key={`sin-grado-${f.imeiSn}`} className="border-t border-fila-sep">
                  {deSinGrado.map((c) => <td key={c.nombre} className={cn(CELDA, c.clase)}>{c.celda(f)}</td>)}
                  <td className={cn(CELDA, 'whitespace-nowrap')}>{accionesSinGrado(f)}</td>
                </tr>
              ))}
              {filas.map((f) => (
                <tr key={f.idAviso} className="border-t border-fila-sep">
                  {deAviso.map((c) => <td key={c.nombre} className={cn(CELDA, c.clase)}>{c.celda(f)}</td>)}
                  <td className={cn(CELDA, 'whitespace-nowrap')}>{accionesAviso(f)}</td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      )}
      {ignorados.length > 0 && <Ignorados filas={ignorados} ocupado={ocupado} onDeshacer={onDeshacerIgnorado} />}
    </div>
  )
}
```

- [ ] **Step 6: `ListaCajas`**

```tsx
export function ListaCajas({ filas, vacio, onAbrirImei, onCopiar }: CajasProps) {
  const movil = useEsMovil()
  const columnas = columnasCajas(onAbrirImei)
  const grupos = gruposCajas(filas)
  const copiar = (g: GrupoCaja, clase: string) => (
    <button type="button" aria-label={`Copiar IMEIs para ${g.cajaQueToca}`} onClick={() => onCopiar(g)} className={cn(PEQUENO, clase)}>{`Copiar IMEIs (${g.filas.length})`}</button>
  )
  if (movil) {
    return (
      <section aria-label="Fuera de su caja" className="flex flex-col gap-3">
        {filas.length === 0 && <p className="py-4 text-[13px] text-azul-gris">{vacio}</p>}
        {grupos.map((g) => (
          <div key={g.cajaQueToca} className="flex flex-col gap-2">
            <div className="rounded-[10px] bg-seleccion-suave px-3 py-2.5 text-azul-medio">
              <p className="text-[14px] font-bold">{`Llevar a «${g.cajaQueToca}»`}</p>
              <p className="text-[12.5px] text-azul-gris">{textoGrupoCaja(g)}</p>
              {copiar(g, 'mt-2 w-full')}
            </div>
            {g.filas.map((f, i) => <TarjetaFila key={`${f.imeiSn}|${i}`} fila={f} columnas={columnas} etiqueta={`Fuera de su caja: ${f.imeiSn}`} />)}
          </div>
        ))}
      </section>
    )
  }
  return (
    <div className="min-h-0 flex-1 overflow-auto rounded-lg border border-fila-sep">
      <table aria-label="Fuera de su caja" className="w-full border-collapse text-[12.5px] text-azul-medio">
        <thead className="sticky top-0 bg-crema">
          <tr>{columnas.map((c) => <th key={c.nombre} scope="col" className="px-2 py-1.5 text-left font-bold whitespace-nowrap">{c.nombre}</th>)}</tr>
        </thead>
        <tbody>
          {filas.length === 0 && (
            <tr><td colSpan={columnas.length} className="px-2 py-3 text-[12px] text-azul-gris">{vacio}</td></tr>
          )}
          {grupos.map((g) => (
            <Fragment key={g.cajaQueToca}>
              <tr className="border-t border-fila-sep bg-seleccion-suave">
                <td colSpan={columnas.length} className="px-2 py-1.5">
                  <span className="flex items-center gap-2.5">
                    <span className="text-[13px] font-bold">{`Llevar a «${g.cajaQueToca}»`}</span>
                    <span className="text-[12px] text-azul-gris">{textoGrupoCaja(g)}</span>
                    {copiar(g, 'ml-auto')}
                  </span>
                </td>
              </tr>
              {g.filas.map((f, i) => (
                <tr key={`${f.imeiSn}|${i}`} className="border-t border-fila-sep">
                  {columnas.map((c) => <td key={c.nombre} className={cn(CELDA, c.clase)}>{c.celda(f)}</td>)}
                </tr>
              ))}
            </Fragment>
          ))}
        </tbody>
      </table>
    </div>
  )
}
```

- [ ] **Step 7: Pasa** — `npx vitest run src/modules/telefonos/stock`. Expected: PASS (también `PorPasarNsys.test.tsx` sin cambios). `npx eslint src/modules/telefonos/stock`: sin errores (si `ReactNode` o algún texto importado quedó sin usar, quitarlo).

- [ ] **Step 8: Prueba visual de escritorio** — Expected: 78 passed.

- [ ] **Step 9: Commit**

```bash
git add src/modules/telefonos/stock
git commit -m "feat(stock): Revisar a mano, Fuera de su caja, Descartados e Ignorados en tarjetas en el móvil"
```

---

### Task 7: «Qué revisar» en el móvil

**Files:**
- Modify: `src/modules/telefonos/stock/VistaQueRevisar.tsx`
- Create: `src/modules/telefonos/stock/VistaQueRevisar.movil.test.tsx`

**Interfaces:**
- Consumes: `useEsMovil`; lo de `queRevisar.ts` que ya usa la vista.

- [ ] **Step 1: Prueba** — `VistaQueRevisar.movil.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { simularMovil } from '@/test/movil'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { visto } from '../test/fabrica'
import { estadoStockTelefonos } from './estado'
import { listaRevisar, listaSubir } from './queRevisar'
import { VistaQueRevisar } from './VistaQueRevisar'

const MOVILES = [
  visto({ imeiSn: '350000000000003', color: 'Rosa', grado: 'n/a', dias: 4 }),
  visto({ imeiSn: '350000000000009', color: 'Rosa', grado: 'n/a', dias: 8 }),
  visto({ imeiSn: '350000000000004', capacidad: '256GB', color: 'Morado', grado: 'n/a', dias: 2 }),
  visto({ imeiSn: '350000000000005', color: 'Verde', grado: 'B', dias: 9 }),
]

beforeEach(() => { simularMovil() })
afterEach(() => vi.unstubAllGlobals())

function pintar(onAbrirImei = vi.fn()) {
  renderConProviders(<VistaQueRevisar revisar={listaRevisar(MOVILES)} subir={listaSubir(MOVILES)} cargando={false} error={false} onAbrirImei={onAbrirImei} />,
    { sesion: SESION_SUPER })
  return onAbrirImei
}

describe('«Qué revisar» en el móvil', () => {
  it('los modelos-color en tarjetas, sin tabla ni panel; tocar uno abre sus móviles y volver a tocarlo lo cierra', async () => {
    const abrir = pintar()
    expect(screen.queryByRole('table', { name: 'Revisar sin grado' })).not.toBeInTheDocument()
    const lista = screen.getByRole('region', { name: 'Revisar sin grado' })
    const rosa = within(lista).getByRole('article', { name: 'iPhone 13 128 GB Rosa' })
    expect(rosa).toHaveTextContent('Sin grado: 2')
    const boton = within(rosa).getByRole('button', { expanded: false })
    await userEvent.click(boton)
    expect(boton).toHaveAttribute('aria-expanded', 'true')
    const moviles = within(rosa).getByRole('list', { name: 'Móviles de iPhone 13 128 GB Rosa' })
    expect(within(moviles).getAllByRole('button').map((b) => b.getAttribute('aria-label'))).toEqual(['Abrir 350000000000009', 'Abrir 350000000000003'])
    await userEvent.click(within(moviles).getByRole('button', { name: 'Abrir 350000000000003' }))
    expect(abrir).toHaveBeenCalledWith('350000000000003')
    await userEvent.click(boton)
    expect(boton).toHaveAttribute('aria-expanded', 'false')
    expect(estadoStockTelefonos.get().queRevisar.elegido.revisar).toBeNull()
  })

  it('«Ordenar» usa el mismo orden de la tarjeta; «Subir B a A» también va en tarjetas', async () => {
    pintar()
    await userEvent.selectOptions(screen.getByRole('combobox', { name: 'Ordenar' }), 'Sin grado')
    expect(estadoStockTelefonos.get().queRevisar.orden.revisar).toEqual({ columna: 'Sin grado', desc: true })
    await userEvent.click(screen.getByRole('button', { name: 'Subir B a A' }))
    expect(within(screen.getByRole('region', { name: 'Subir B a A' })).getByRole('article', { name: 'iPhone 13 128 GB Verde' })).toHaveTextContent('B: 1')
  })

  it('el Excel a todo el ancho', () => {
    pintar()
    expect(screen.getByRole('button', { name: /^⬇ Descargar Excel/ })).toHaveClass('max-md:w-full')
  })
})
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/telefonos/stock/VistaQueRevisar.movil.test.tsx`. Expected: FAIL.

- [ ] **Step 3: `VistaQueRevisar.tsx`**

1. Imports: `useEsMovil` de `@/shared/lib/movil`.
2. En `VistaQueRevisar`, `const movil = useEsMovil()` y `elegir` pasa a:

```tsx
  // Lo elegido es de cada tarjeta y vive en el estado de la página: sigue al volver del detalle del IMEI, al cambiar de tarjeta
  // y cuando el sondeo trae el stock nuevo. En el escritorio, volver a pulsar el elegido no lo quita; en el móvil, lo cierra.
  const elegir = (clave: string) => setEstado((e) => {
    const actual = e.queRevisar.elegido[e.queRevisar.tarjeta]
    const nuevo = movil && actual === clave ? null : clave
    return { ...e, queRevisar: { ...e.queRevisar, elegido: { ...e.queRevisar.elegido, [e.queRevisar.tarjeta]: nuevo } } }
  })
```

3. Las dos tarjetas: al contenedor, `max-md:grid-cols-2 max-md:gap-2`.
4. La fila de la ayuda: el `div` del botón, `ml-auto flex items-center gap-3 max-md:ml-0 max-md:w-full max-md:flex-col max-md:items-stretch max-md:gap-2`; a `PRIMARIO`, añadir al final ` max-md:h-11 max-md:w-full max-md:text-[14px]`; detrás del botón, `{movil && <OrdenMovil columnas={elegida === 'revisar' ? COLUMNAS_REVISAR : COLUMNAS_SUBIR} orden={queRevisar.orden[elegida]} onOrden={ordenar} />}`.
5. Las listas: `<div className={COLUMNAS}>…</div>` pasa a `{movil ? <div …móvil…/> : <div className={COLUMNAS}>…</div>}` con, en el móvil:

```tsx
      {movil ? (
        mensaje !== null ? <p className="p-4 text-[13px] text-azul-gris">{mensaje}</p> : (
          <section aria-label={NOMBRE_QR[elegida]} className="flex flex-col gap-2">
            {elegida === 'revisar'
              ? bloquesRevisar(visiblesRevisar).map((b) => (
                <div key={b.titulo} className="flex flex-col gap-2">
                  <h3 className="mt-1 text-[13px] font-bold text-azul-noche">{b.titulo}</h3>
                  {b.grupos.map((g) => (
                    <TarjetaGrupo key={g.clave} g={g} abierto={detalle?.g.clave === g.clave} gris={g.pendientes === 0} grado={gradoRevisar}
                      cifras={<>Sin grado: <Cuenta n={g.pendientes} tecnico={g.conTecnico} /></>} palabras={palabras} onElegir={elegir} onAbrirImei={onAbrirImei} />
                  ))}
                </div>
              ))
              : visiblesSubir.map((g) => (
                <TarjetaGrupo key={g.clave} g={g} abierto={detalle?.g.clave === g.clave} gris={!pendienteSubir(g)} grado={gradoSubir}
                  cifras={<>B: <Cuenta n={g.b} tecnico={g.bTecnico} />{' · '}B100: <Cuenta n={g.b100} tecnico={g.b100Tecnico} /></>}
                  palabras={palabras} onElegir={elegir} onAbrirImei={onAbrirImei} />
              ))}
          </section>
        )
      ) : (
        <div className={COLUMNAS}>{/* lo de siempre, sin cambios */}</div>
      )}
```

6. Dos componentes nuevos al final del fichero:

```tsx
/** «Ordenar» del móvil (no hay cabeceras que pulsar): las mismas columnas y el mismo `queRevisar.orden` de la tarjeta, cada una en su
 *  primer sentido (los números, de mayor a menor). */
function OrdenMovil({ columnas, orden, onOrden }: {
  columnas: readonly { nombre: string; descPrimero?: boolean }[]; orden: OrdenQR | null; onOrden: (orden: OrdenQR | null) => void
}) {
  return (
    <label className="flex items-center gap-2 text-[13px] font-semibold text-azul-medio">
      Ordenar:
      <select aria-label="Ordenar" value={orden?.columna ?? ''}
        onChange={(e) => {
          const c = columnas.find((x) => x.nombre === e.target.value)
          onOrden(c ? { columna: c.nombre, desc: c.descPrimero ?? false } : null)
        }}
        className="h-11 min-w-0 flex-1 rounded-md border border-borde-input bg-superficie px-2 text-base text-azul-medio">
        <option value="">El de siempre</option>
        {columnas.map((c) => <option key={c.nombre} value={c.nombre}>{c.nombre}</option>)}
      </select>
    </label>
  )
}

/** Un modelo-color en el móvil (spec «Stock de teléfonos en el móvil»): su descripción y su cuenta; tocarlo lo elige (lo mismo que la
 *  fila del escritorio) y abre debajo sus móviles (lo del panel), cada uno una línea de 44 px que abre el IMEI. */
function TarjetaGrupo({ g, abierto, gris, grado, cifras, palabras, onElegir, onAbrirImei }: {
  g: GrupoBase; abierto: boolean; gris: boolean; grado: (m: Movil) => ReactNode; cifras: ReactNode; palabras: readonly string[]
  onElegir: (clave: string) => void; onAbrirImei: (imeiSn: string) => void
}) {
  const id = useId()
  return (
    <article aria-label={descripcion(g)} className={cn('rounded-[10px] border bg-superficie text-azul-medio', abierto ? 'border-azul-noche' : 'border-fila-sep', gris && SUAVE)}>
      <button type="button" aria-expanded={abierto} aria-controls={abierto ? id : undefined} onClick={() => onElegir(g.clave)}
        className="flex min-h-11 w-full cursor-pointer items-center gap-2 px-3 py-2 text-left">
        <span className="min-w-0 flex-1">
          <span className="block text-[14px] font-bold text-azul-noche">{descripcion(g)}</span>
          <span className="block text-[12.5px]">{cifras}</span>
        </span>
        <span aria-hidden className="text-azul-gris">{abierto ? '▾' : '▸'}</span>
      </button>
      {abierto && (
        <ul id={id} aria-label={`Móviles de ${descripcion(g)}`} className="border-t border-fila-sep">
          {g.moviles.map((m) => (
            <li key={`${m.imeiSn}|${m.lote}`} className={cn('border-b border-fila-sep last:border-b-0', conTecnico(m) && SUAVE, imeiBuscado(m, palabras) && 'bg-amarillo/40')}>
              <button type="button" aria-label={`Abrir ${m.imeiSn}`} onClick={() => onAbrirImei(m.imeiSn)}
                className="flex min-h-11 w-full cursor-pointer flex-wrap items-center gap-x-2 gap-y-0.5 px-3 py-1.5 text-left text-[13px]">
                <span className="font-mono font-bold text-azul-noche">{m.imeiSn}</span>
                {grado(m)}
                <span className={cn(CLASES_PILDORA, clasesUbicacion(m.ubicacion))}>{m.ubicacion ?? '—'}</span>
                <span className="text-azul-gris tabular-nums">{m.dias == null ? '—' : `${m.dias} ${m.dias === 1 ? 'día' : 'días'}`}</span>
                <span className="basis-full"><CeldaQuien quien={m.quien} /></span>
              </button>
            </li>
          ))}
        </ul>
      )}
    </article>
  )
}
```

(Importar `pendienteSubir` si no está; `Cuenta`, `gradoRevisar`, `gradoSubir`, `SUAVE`, `CLASES_PILDORA`, `clasesUbicacion`, `conTecnico` e `imeiBuscado` ya están en el fichero.)

- [ ] **Step 4: Pasa** — `npx vitest run src/modules/telefonos/stock/VistaQueRevisar.movil.test.tsx src/modules/telefonos/stock/VistaQueRevisar.test.tsx`. Expected: PASS (las de escritorio sin cambios: en el escritorio, volver a pulsar el elegido no lo quita).

- [ ] **Step 5: Prueba visual de escritorio** — Expected: 78 passed.

- [ ] **Step 6: Commit**

```bash
git add src/modules/telefonos/stock
git commit -m "feat(stock): Qué revisar en el móvil: modelos-color en tarjetas que abren sus móviles y «Ordenar»"
```

---

### Task 8: El detalle del IMEI en el móvil

**Files:**
- Create: `src/modules/taller/lib/opcionesHistorial.ts`, `src/modules/taller/lib/opcionesHistorial.test.ts`
- Modify: `src/modules/taller/componentes/MenuHistorial.tsx`
- Create: `src/modules/taller/imeis/TrabajosMovil.tsx`
- Create: `src/modules/taller/imeis/ImeiDetallePage.movil.test.tsx`
- Modify: `src/modules/taller/imeis/ImeiDetallePage.tsx`
- Modify (solo `max-md:`): `src/modules/taller/imeis/FichaMovil.tsx`, `src/modules/taller/imeis/BarraFiltrosImeis.tsx`

**Interfaces:**
- Consumes: `HojaAcciones`, `OpcionHoja` (`@/shared/ui/HojaAcciones`, 1.9.0); `BotonMas` de `../pendientes/PartesTarjeta` (1.9.0, mismo módulo); `copiarAlPortapapeles` (`@/shared/ui/copiar`), `avisar` (`@/shared/ui/avisos`).
- Produces: `opcionesHistorial(rep: ReparacionResumen, puedeEditar: boolean, puedeCorregirCliente: boolean): OpcionHistorial[]`, con `type ClaveOpcionHistorial = 'editar' | 'borrar' | 'corregirCliente' | 'anadirIncidencia' | 'cancelarIncidencia'` (las mismas claves que `AccionesHistorial`) y `type OpcionHistorial = { clave; texto; grupo: 'trabajo' | 'incidencia' }`. `TrabajosMovil(props)` y `TarjetaTrabajo(props)`.

- [ ] **Step 1: Prueba de las opciones** — `src/modules/taller/lib/opcionesHistorial.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { resumen } from '../test/fabrica'
import { opcionesHistorial } from './opcionesHistorial'

const claves = (o: { clave: string }[]) => o.map((x) => x.clave)
const CERRADA = '2026-09-11T10:00:00'

describe('opcionesHistorial (las mismas que el clic derecho del Historial y del detalle de IMEIs)', () => {
  it('reparación cerrada, con permisos: Editar, Borrar, Corregir cliente y Añadir incidencia', () => {
    expect(opcionesHistorial(resumen({ idRep: 'R20260910_1', fechaFin: CERRADA }), true, true))
      .toEqual([
        { clave: 'editar', texto: 'Editar', grupo: 'trabajo' }, { clave: 'borrar', texto: 'Borrar', grupo: 'trabajo' },
        { clave: 'corregirCliente', texto: 'Corregir cliente', grupo: 'trabajo' }, { clave: 'anadirIncidencia', texto: 'Añadir incidencia', grupo: 'incidencia' },
      ])
  })

  it('glass se edita; pulido no', () => {
    expect(claves(opcionesHistorial(resumen({ idRep: 'G20260912_1' }), true, false))).toEqual(['editar', 'borrar', 'anadirIncidencia'])
    expect(claves(opcionesHistorial(resumen({ idRep: 'P20260913_1' }), true, false))).toEqual(['borrar', 'anadirIncidencia'])
  })

  it('incidencia abierta: Cancelar incidencia; resuelta: ninguna de las dos', () => {
    expect(claves(opcionesHistorial(resumen({ idRep: 'R1', esIncidencia: true }), true, false))).toEqual(['editar', 'borrar', 'cancelarIncidencia'])
    expect(claves(opcionesHistorial(resumen({ idRep: 'R1', esIncidencia: true, esResuelto: true }), true, false))).toEqual(['editar', 'borrar'])
  })

  it('sin permisos de edición: solo Corregir cliente, y solo con el trabajo cerrado', () => {
    expect(claves(opcionesHistorial(resumen({ idRep: 'R1', fechaFin: CERRADA }), false, true))).toEqual(['corregirCliente'])
    expect(claves(opcionesHistorial(resumen({ idRep: 'R1', fechaFin: null }), false, true))).toEqual([])
    expect(claves(opcionesHistorial(resumen({ idRep: 'R1', fechaFin: CERRADA }), false, false))).toEqual([])
  })
})
```

- [ ] **Step 2: Falla** — `npx vitest run src/modules/taller/lib/opcionesHistorial.test.ts`. Expected: FAIL.

- [ ] **Step 3: `opcionesHistorial.ts`**

```ts
import type { ReparacionResumen } from '@/shared/api/client'
import { tipoDe } from '@/shared/lib/tipoTrabajo'

export type ClaveOpcionHistorial = 'editar' | 'borrar' | 'corregirCliente' | 'anadirIncidencia' | 'cancelarIncidencia'
/** `grupo`: en el menú del escritorio, las del trabajo van antes de «Copiar celda» y las de la incidencia, después. */
export type OpcionHistorial = { clave: ClaveOpcionHistorial; texto: string; grupo: 'trabajo' | 'incidencia' }

/** Las acciones de un trabajo del Historial y del detalle de IMEIs, en el orden del menú. Las usan el clic derecho del escritorio
 *  (`MenuHistorial`) y la hoja «⋯» del móvil, para que nunca se separen (como `opcionesPendiente`, 1.9.0). Editar, solo filas R y G;
 *  Corregir cliente, con el trabajo cerrado y si se puede (supertécnico y administrador); sin permisos de edición, solo eso. */
export function opcionesHistorial(rep: ReparacionResumen, puedeEditar: boolean, puedeCorregirCliente: boolean): OpcionHistorial[] {
  const corregir = puedeCorregirCliente && !!rep.fechaFin
  const opciones: OpcionHistorial[] = []
  if (!puedeEditar) {
    if (corregir) opciones.push({ clave: 'corregirCliente', texto: 'Corregir cliente', grupo: 'trabajo' })
    return opciones
  }
  const tipo = tipoDe(rep.idRep)
  if (tipo === 'REPARACION' || tipo === 'GLASS') opciones.push({ clave: 'editar', texto: 'Editar', grupo: 'trabajo' })
  opciones.push({ clave: 'borrar', texto: 'Borrar', grupo: 'trabajo' })
  if (corregir) opciones.push({ clave: 'corregirCliente', texto: 'Corregir cliente', grupo: 'trabajo' })
  if (!rep.esIncidencia) opciones.push({ clave: 'anadirIncidencia', texto: 'Añadir incidencia', grupo: 'incidencia' })
  if (rep.esIncidencia && !rep.esResuelto) opciones.push({ clave: 'cancelarIncidencia', texto: 'Cancelar incidencia', grupo: 'incidencia' })
  return opciones
}
```

- [ ] **Step 4: `MenuHistorial` las saca de ahí** (el mismo menú; los separadores, donde estaban):

```tsx
import type { ReparacionResumen } from '@/shared/api/client'
import { ContextMenuItem, ContextMenuSeparator } from '@/shared/ui/context-menu'
import type { CeldaPulsada } from '@/shared/ui/DataTable'
import { MenuCopiarCelda } from '@/shared/ui/MenuCopiarCelda'
import { opcionesHistorial, type OpcionHistorial } from '../lib/opcionesHistorial'

export type AccionesHistorial = {
  editar: (rep: ReparacionResumen) => void
  borrar: (rep: ReparacionResumen) => void
  anadirIncidencia: (rep: ReparacionResumen) => void
  cancelarIncidencia: (rep: ReparacionResumen) => void
  corregirCliente: (rep: ReparacionResumen) => void
}

/** Menú contextual del Historial y del detalle de IMEIs: Editar (solo filas R y G; abre el formulario en modo edición,
 *  sin confirmación previa), Borrar, Copiar celda, Añadir incidencia (si no tiene), Cancelar incidencia (si está abierta).
 *  Corregir cliente (filas cerradas, supertécnico y administrador). Sin permisos de edición: Copiar celda y, si puede, Corregir cliente.
 *  Las opciones salen de `opcionesHistorial`, las mismas que la hoja «⋯» del móvil. */
export function MenuHistorial({ rep, celda, texto, puedeEditar, puedeCorregirCliente, acciones }: { rep: ReparacionResumen; celda: CeldaPulsada; texto: string | null; puedeEditar: boolean; puedeCorregirCliente: boolean; acciones: AccionesHistorial }) {
  const opciones = opcionesHistorial(rep, puedeEditar, puedeCorregirCliente)
  const item = (o: OpcionHistorial) => <ContextMenuItem key={o.clave} onSelect={() => acciones[o.clave](rep)}>{o.texto}</ContextMenuItem>
  const trabajo = opciones.filter((o) => o.grupo === 'trabajo')
  const incidencia = opciones.filter((o) => o.grupo === 'incidencia')
  if (!puedeEditar) {
    if (trabajo.length === 0) return <MenuCopiarCelda texto={texto} celda={celda} />
    return (
      <>
        <MenuCopiarCelda texto={texto} celda={celda} />
        <ContextMenuSeparator />
        {trabajo.map(item)}
      </>
    )
  }
  return (
    <>
      {trabajo.map(item)}
      <ContextMenuSeparator />
      <MenuCopiarCelda texto={texto} celda={celda} />
      {incidencia.length > 0 && <ContextMenuSeparator />}
      {incidencia.map(item)}
    </>
  )
}
```

- [ ] **Step 5: Pasa** — `npx vitest run src/modules/taller`. Expected: PASS (las pruebas del menú en `ImeiDetallePage.test.tsx`, `HistorialPage*.test.tsx` y demás, sin cambios).

- [ ] **Step 6: Prueba del detalle en el móvil** — `src/modules/taller/imeis/ImeiDetallePage.movil.test.tsx`:

```tsx
import { screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { simularMovil } from '@/test/movil'
import { renderConProviders, SESION_SUPER, SESION_TEC } from '@/test/render'
import { server } from '@/test/server'
import { fichaMovil, resumen, tecnico } from '../test/fabrica'
import { ImeiDetallePage } from './ImeiDetallePage'

const A = '351900000000041'
const reps = [resumen({ idRep: 'R20260910_1', imei: A, modelo: '16', idTec: 6, nombreTecnico: 'tecnico_b', nombreTecnicoAsigna: 'Técnico M', fechaAsig: '2026-09-10T10:00:00',
  fechaFin: '2026-09-11T10:00:00', tipoComponente: 'lcdi16negra', esIncidencia: true, incidencia: 'no enciende', observaciones: 'Pantalla con rayas' })]
const glass = [resumen({ idRep: 'G20260912_1', imei: A, modelo: '16', idTec: 5, nombreTecnico: 'tecnico_i', fechaAsig: '2026-09-12T10:00:00', fechaFin: '2026-09-12T11:00:00',
  tipoComponente: 'glassi16', esReutilizado: true, idRepAnterior: 'R20260910_1' })]
const pulidos = [resumen({ idRep: 'P20260913_1', imei: A, modelo: '16', idTec: 5, nombreTecnico: 'tecnico_i', fechaAsig: '2026-09-13T10:00:00', fechaFin: '2026-09-13T11:00:00',
  idRepAnterior: 'AP20260913_1' })]
const TECNICOS = [tecnico({ idTec: 5, nombre: 'tecnico_i' }), tecnico({ idTec: 6, nombre: 'tecnico_b' })]

beforeEach(() => {
  simularMovil()
  server.use(
    http.get('*/api/reparaciones/historial', () => HttpResponse.json(reps)),
    http.get('*/api/glass/historial', () => HttpResponse.json(glass)),
    http.get('*/api/pulidos/historial', () => HttpResponse.json(pulidos)),
    http.get('*/api/tecnicos', () => HttpResponse.json(TECNICOS)),
    http.get('*/api/tecnicos/activos', () => HttpResponse.json(TECNICOS)),
    http.get('*/api/stock-telefonos/:imei', () => HttpResponse.json(fichaMovil({ imeiSn: A }))),
    http.get('*/api/stock-telefonos/:imei/rastro', () => HttpResponse.json([])),
  )
})
afterEach(() => vi.unstubAllGlobals())

const abrir = (sesion = SESION_SUPER) => renderConProviders(<ImeiDetallePage />, { sesion, ruta: `/reparaciones/imeis/${A}`, patron: '/reparaciones/imeis/:imei' })
const opcionesDe = async (idRep: string) => {
  await userEvent.click(within(screen.getByRole('article', { name: `Trabajo ${idRep}` })).getByRole('button', { name: 'Más acciones' }))
  return within(await screen.findByRole('dialog', { name: idRep })).getAllByRole('button').map((b) => b.textContent)
}

describe('El detalle del IMEI en el móvil', () => {
  it('sin título ni tabla: «← Volver», los trabajos, la ficha y los trabajos en tarjetas en su orden', async () => {
    abrir()
    const r = await screen.findByRole('article', { name: 'Trabajo R20260910_1' })
    expect(screen.queryByRole('heading', { name: 'Agrupado por IMEI' })).not.toBeInTheDocument()
    expect(screen.queryByRole('table')).not.toBeInTheDocument()
    expect(screen.getByRole('button', { name: '← Volver' })).toBeInTheDocument()
    expect(screen.getByText('3 trabajos')).toBeInTheDocument()
    expect(await screen.findByRole('region', { name: 'Ficha de NSYS' })).toBeInTheDocument()
    expect(screen.getAllByRole('article', { name: /^Trabajo / }).map((a) => a.getAttribute('aria-label')))
      .toEqual(['Trabajo R20260910_1', 'Trabajo G20260912_1', 'Trabajo P20260913_1'])
    expect(r).toHaveClass('border-l-fila-incidencia-brd')
    for (const texto of ['lcdi16negra', 'Pantalla con rayas', 'Asignó: Técnico M', 'no enciende']) expect(r).toHaveTextContent(texto)
    expect(screen.getByRole('article', { name: 'Trabajo G20260912_1' })).toHaveTextContent('Reutilizado')
    expect(screen.getByRole('article', { name: 'Trabajo P20260913_1' })).not.toHaveTextContent('Anterior')
  })

  it('«Anterior: R…» lleva a esa tarjeta', async () => {
    abrir()
    await userEvent.click(await screen.findByRole('button', { name: 'Anterior: R20260910_1' }))
    expect(screen.getByRole('article', { name: 'Trabajo R20260910_1' })).toHaveClass('ring-2')
  })

  it('«⋯» abre la hoja con las mismas opciones que el clic derecho, y «Copiar Id»', async () => {
    abrir()
    await screen.findByRole('article', { name: 'Trabajo R20260910_1' })
    expect(await opcionesDe('R20260910_1')).toEqual(['Editar', 'Borrar', 'Corregir cliente', 'Cancelar incidencia', 'Copiar Id', 'Cancelar'])
  })

  it('un pulido no se edita; el técnico solo puede copiar el Id', async () => {
    abrir()
    await screen.findByRole('article', { name: 'Trabajo P20260913_1' })
    expect(await opcionesDe('P20260913_1')).toEqual(['Borrar', 'Corregir cliente', 'Añadir incidencia', 'Copiar Id', 'Cancelar'])
  })

  it('técnico: «Copiar Id» y nada más', async () => {
    abrir(SESION_TEC)
    await screen.findByRole('article', { name: 'Trabajo R20260910_1' })
    expect(await opcionesDe('R20260910_1')).toEqual(['Copiar Id', 'Cancelar'])
  })
})
```

(`textoTrabajos` da «• 3 trabajos»: en el móvil se pinta sin el «• ». Si en el detalle del técnico hay que esperar a otra cosa, seguir el patrón de `ImeiDetallePage.test.tsx`.)

- [ ] **Step 7: Falla** — `npx vitest run src/modules/taller/imeis/ImeiDetallePage.movil.test.tsx`. Expected: FAIL.

- [ ] **Step 8: `TrabajosMovil.tsx`**

```tsx
import { useEffect, useState } from 'react'
import type { ReparacionResumen } from '@/shared/api/client'
import type { Patron } from '@/shared/lib/fechas'
import { tipoDe } from '@/shared/lib/tipoTrabajo'
import { cn } from '@/shared/lib/utils'
import { BadgeTipo } from '@/shared/ui/BadgeTipo'
import { CeldaFechas } from '@/shared/ui/CeldaFechas'
import { HojaAcciones, type OpcionHoja } from '@/shared/ui/HojaAcciones'
import { CeldaEstadoTrabajo } from '../componentes/CeldaEstadoTrabajo'
import { CeldaIncidencia } from '../componentes/CeldaIncidencia'
import { CeldaReparador } from '../componentes/CeldaReparador'
import { estadoIncidencia } from '../lib/filtros'
import { descripcionTrabajo } from '../lib/modelos'
import { BotonMas } from '../pendientes/PartesTarjeta'

type PropsTarjeta = {
  rep: ReparacionResumen; patronFechas: Patron; atenuada: boolean; seleccionada: boolean
  onIrA: (idRep: string) => void; onMas: (boton: HTMLElement) => void
}

/** Un trabajo del detalle del IMEI en el móvil (spec «Stock de teléfonos en el móvil»): lo de las columnas de la tabla, apilado, con
 *  el borde de 8 px de incidencia de la fila (rojo abierta, verde cerrada). «Anterior: R…» lleva a esa tarjeta, como el enlace de la
 *  tabla (no en los pulidos). «⋯» abre las acciones. */
export function TarjetaTrabajo({ rep, patronFechas, atenuada, seleccionada, onIrA, onMas }: PropsTarjeta) {
  const incidencia = estadoIncidencia(rep)
  const anterior = rep.idRepAnterior && tipoDe(rep.idRep) !== 'PULIDO' ? rep.idRepAnterior : null
  return (
    <article id={`trabajo-${rep.idRep}`} aria-label={`Trabajo ${rep.idRep}`}
      className={cn('rounded-[10px] border border-l-8 border-fila-sep bg-superficie px-3 pt-2.5 pb-3 text-[13px] text-azul-medio',
        incidencia === 'abiertas' ? 'border-l-fila-incidencia-brd' : incidencia === 'cerradas' ? 'border-l-fila-reparado-brd' : 'border-l-transparent',
        atenuada && 'opacity-45', seleccionada && 'ring-2 ring-azul-noche')}>
      <div className="flex items-start gap-2">
        <div className="min-w-0 flex-1">
          <div className="flex flex-wrap items-center gap-1.5">
            <BadgeTipo idRep={rep.idRep} />
            <span className="text-[12px] font-semibold text-azul-gris">{rep.idRep}</span>
          </div>
          <div className="mt-1 text-[12px]"><CeldaFechas inicio={rep.fechaAsig} fin={rep.fechaFin} patron={patronFechas} /></div>
        </div>
        <BotonMas onClick={onMas} />
      </div>
      {rep.tipoComponente && (
        <p className="mt-1.5 font-semibold text-azul-noche">
          {rep.tipoComponente}
          {rep.esReutilizado && <span className="ml-1.5 text-[11px] font-normal text-texto-fecha-inicio italic">Reutilizado</span>}
        </p>
      )}
      <p className="mt-1 text-[12.5px]">
        <span className="text-azul-gris">Reparador: </span><CeldaReparador rep={rep} />
        <span className="text-azul-gris">{` · Asignó: ${rep.nombreTecnicoAsigna ?? '—'}`}</span>
      </p>
      <p className="mt-0.5 text-[12.5px]"><span className="text-azul-gris">Cliente: </span>{rep.cliente ?? '—'}</p>
      <div className="mt-1.5 flex flex-wrap items-center gap-2">
        <CeldaEstadoTrabajo esIncidencia={rep.esIncidencia} esResuelto={rep.esResuelto} />
        <CeldaIncidencia rep={rep} />
      </div>
      {rep.observaciones && <p className="mt-1.5 rounded-md bg-pill-bg px-2 py-1 text-[12.5px] whitespace-pre-wrap">{rep.observaciones}</p>}
      {anterior && (
        <button type="button" onClick={() => onIrA(anterior)} className="mt-1 min-h-11 cursor-pointer text-[13px] text-texto-accion underline">
          {`Anterior: ${anterior}`}
        </button>
      )}
    </article>
  )
}

type Props = {
  filas: ReparacionResumen[]; vacio: string; patronFechas: Patron; esAjena: (r: ReparacionResumen) => boolean
  seleccionada: string | null; peticion: number; onIrA: (idRep: string) => void
  opciones: (r: ReparacionResumen) => OpcionHoja[]; onElegir: (r: ReparacionResumen, clave: string) => void
}

/** Los trabajos del detalle del IMEI en el móvil, en tarjetas, con la hoja de acciones (`HojaAcciones`, 1.9.0). Ir a un trabajo
 *  («Anterior» o el rastro) desplaza hasta su tarjeta, como `pedirDesplazamiento` en la tabla. */
export function TrabajosMovil({ filas, vacio, patronFechas, esAjena, seleccionada, peticion, onIrA, opciones, onElegir }: Props) {
  const [hojaDe, setHojaDe] = useState<ReparacionResumen | null>(null)
  const [boton, setBoton] = useState<HTMLElement | null>(null)
  useEffect(() => {
    if (peticion > 0 && seleccionada) document.getElementById(`trabajo-${seleccionada}`)?.scrollIntoView?.({ block: 'center' })
  }, [peticion, seleccionada])
  return (
    <>
      {filas.length === 0 ? (vacio ? <p className="py-8 text-center text-[13px] text-texto-vacio">{vacio}</p> : null) : (
        <div className="flex flex-col gap-2.5">
          {filas.map((r) => (
            <TarjetaTrabajo key={r.idRep} rep={r} patronFechas={patronFechas} atenuada={esAjena(r)} seleccionada={r.idRep === seleccionada}
              onIrA={onIrA} onMas={(b) => { setBoton(b); setHojaDe(r) }} />
          ))}
        </div>
      )}
      <HojaAcciones abierta={hojaDe !== null} titulo={hojaDe?.idRep ?? ''} subtitulo={hojaDe ? descripcionTrabajo(hojaDe) : undefined}
        opciones={hojaDe ? opciones(hojaDe) : []} onElegir={(clave) => { if (hojaDe) onElegir(hojaDe, clave) }}
        onCerrar={() => setHojaDe(null)} devolverFocoA={boton} />
    </>
  )
}
```

- [ ] **Step 9: `ImeiDetallePage.tsx`**

1. Imports: `import type { ReparacionResumen } from '@/shared/api/client'`, `import { useEsMovil } from '@/shared/lib/movil'`, `import { avisar } from '@/shared/ui/avisos'`, `import { copiarAlPortapapeles } from '@/shared/ui/copiar'`, `import type { OpcionHoja } from '@/shared/ui/HojaAcciones'`, `import { opcionesHistorial, type ClaveOpcionHistorial } from '../lib/opcionesHistorial'`, `import { TrabajosMovil } from './TrabajosMovil'`.
2. Tras `const conFiltroTecnico = …`:

```tsx
  // Móvil: la hoja «⋯» de cada trabajo, con las opciones del clic derecho (opcionesHistorial) y «Copiar Id» (no hay celda que copiar).
  const movil = useEsMovil()
  const irA = (idRep: string) => { setSeleccionada(idRep); setPeticionDesplazamiento((n) => n + 1) }
  const opcionesHoja = (r: ReparacionResumen): OpcionHoja[] => [
    ...opcionesHistorial(r, puedeEditar, tiene(sesion, 'LOGISTICA')).map((o) => ({ clave: o.clave, texto: o.texto, peligro: o.clave === 'borrar' })),
    { clave: 'copiarId', texto: 'Copiar Id' },
  ]
  const elegirEnHoja = (r: ReparacionResumen, clave: string) => {
    if (clave === 'copiarId') {
      void copiarAlPortapapeles(r.idRep)
      avisar({ texto: `Id ${r.idRep} copiado`, tipo: 'ok' })
      return
    }
    accionesMenu[clave as ClaveOpcionHistorial](r)
  }
```

3. El JSX: la raíz, `className="p-10 max-md:p-3"`; el `<h1>` pasa a:

```tsx
      {movil ? (
        <div className="mb-2 flex items-center gap-3">
          <BotonSecundario onClick={() => navigate(volverA)} className="h-11">← Volver</BotonSecundario>
          <span className="text-[13px] text-azul-gris">{textoTrabajos(detalle, conFiltroTecnico).replace(/^•\s*/, '')}</span>
        </div>
      ) : (
        <h1 className="mb-2 text-2xl font-bold text-azul-medio">Agrupado por IMEI</h1>
      )}
      {/* Sin ficha (técnico, o IMEI que no está en NSYS), el IMEI y el modelo, que en el escritorio van en la barra de encima de la tabla. */}
      {movil && !(veNsys && ficha.data) && (
        <p className="mb-2 text-[14px] font-bold text-azul-medio">{`IMEI: ${imei}`}{modelo && <span className="font-normal text-azul-gris">{` • ${modelo}`}</span>}</p>
      )}
```

(conservar el comentario del `<h1>` en la rama del escritorio). Y la barra de «← Volver» + la `DataTable` pasan a:

```tsx
      {movil ? (
        <TrabajosMovil filas={detalle.filas} vacio={veNsys && sinTrabajos ? 'Este móvil no ha pasado por el taller' : ''} patronFechas={FMT}
          esAjena={(r) => esAjeno(r, filtros)} seleccionada={seleccionada} peticion={peticionDesplazamiento} onIrA={irA}
          opciones={opcionesHoja} onElegir={elegirEnHoja} />
      ) : (
        <>
          {/* la barra «← Volver · IMEI · modelo · N trabajos» y la DataTable de siempre, sin cambios */}
        </>
      )}
```

- [ ] **Step 10: Retoques `max-md:`**
  - `FichaMovil.tsx`: la `section`, añadir `max-md:flex-col max-md:items-stretch max-md:gap-y-1 max-md:px-3`; la píldora de la ubicación, `cn(CLASES_PILDORA, clasesUbicacion(ficha.ubicacion), 'max-md:self-start')`; la de «Vendido…», `cn(CLASES_PILDORA, 'bg-azul-noche text-superficie max-md:self-start')`; el `span` de los botones, `ml-auto flex flex-wrap gap-2 max-md:mt-1.5 max-md:ml-0 max-md:flex-col`; a `BOTON`, añadir al final ` max-md:min-h-11 max-md:w-full max-md:justify-center max-md:text-[14px]`.
  - `BarraFiltrosImeis.tsx`: la raíz, `mb-2 flex flex-wrap items-center gap-3 max-md:flex-col max-md:items-stretch max-md:gap-2`; «Limpiar filtros», `className="max-md:h-11"`. (La usa también la lista de IMEIs, que no está adaptada: apilar los filtros no la empeora.)

- [ ] **Step 11: Pasa** — `npx vitest run src/modules/taller`. Expected: PASS (`ImeiDetallePage.test.tsx` sin cambios).

- [ ] **Step 12: Mirarlo** — como en la Task 4 (script de un solo uso en el scratchpad, 390×844, `prepararApiFalsa(page, { stock: STOCK_FALSO })`): capturar `/reparaciones/imeis/350000000000101`, con y sin la hoja «⋯» abierta. Nada se sale de lado; los filtros (técnico, fechas, incidencias) caben apilados. Si `RangoFechas` no cabe en 366 px, darle `max-md:` en su `className` (o dentro de `RangoFechas`, solo con `max-md:`).

- [ ] **Step 13: Prueba visual de escritorio** — Expected: 78 passed.

- [ ] **Step 14: Commit**

```bash
git add src/modules/taller
git commit -m "feat(imeis): el detalle del IMEI en el móvil: ficha en columna y trabajos en tarjetas con «⋯» (opciones comunes con el menú)"
```

---

### Task 9: Playwright en el móvil

**Files:**
- Create: `tests/local/movil-stock.spec.ts`

**Interfaces:**
- Consumes: `prepararApiFalsa(page, { stock })`, `esperarCarga` (`tests/local/apiFalsa.ts`); `STOCK_FALSO`, `IMEI_DETALLE` (`tests/local/stockFalso.ts`).

- [ ] **Step 1: La prueba**

```ts
import { expect, test, type Page } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'
import { IMEI_DETALLE, STOCK_FALSO } from './stockFalso'

// Stock de teléfonos y el detalle del IMEI en el móvil (spec 2026-12-17) en Chromium a 390×844, con la API falsa y un stock inventado.
// Solo local: `npx playwright test -c playwright.local.config.ts movil-stock`.
test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })

/** Lo que se sale de lado. Se mide `main`: desde la 1.6.0 lleva `max-md:overflow-x-auto`, así que el documento nunca se desborda. */
const sobra = (page: Page) => page.locator('main').evaluate((m) => m.scrollWidth - m.clientWidth)
const alto = async (page: Page, nombre: string | RegExp) => (await page.getByRole('button', { name: nombre }).first().boundingBox())!.height

test('Móviles: modelos → modelo → Filtros → tarjeta → detalle → «← Volver» al mismo modelo con su filtro', async ({ page }) => {
  await prepararApiFalsa(page, { stock: STOCK_FALSO })
  await page.goto('/telefonos/stock')
  await esperarCarga(page)
  await expect(page.getByRole('navigation', { name: 'Modelos' })).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
  await page.getByRole('button', { name: /^iPhone 13 128GB: \d+$/ }).click()
  await expect(page.getByRole('heading', { level: 2, name: 'iPhone 13' })).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
  await page.getByRole('button', { name: 'Filtros', exact: true }).click()
  const hoja = page.getByRole('dialog', { name: 'Filtros' })
  await hoja.getByRole('button', { name: /^Azul \(/ }).click()
  await hoja.getByRole('button', { name: /^Ver \d+ móvil/ }).click()
  await expect(hoja).toBeHidden()
  const tarjetas = page.getByRole('article', { name: /^Móvil / })
  await expect(tarjetas.first()).toBeVisible()
  // Con «Azul», solo los Azul que se ven con los interruptores de serie (101 y 102); se cuenta aquí para comprobarlo a la vuelta.
  const n = await tarjetas.count()
  for (let i = 0; i < n; i++) await expect(tarjetas.nth(i)).toContainText('Azul')
  await page.getByRole('button', { name: `Abrir ${IMEI_DETALLE}` }).click()
  await expect(page).toHaveURL(new RegExp(`/reparaciones/imeis/${IMEI_DETALLE}$`))
  await expect(page.getByRole('article', { name: 'Trabajo R20261210_4' })).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
  await page.getByRole('button', { name: '← Volver' }).click()
  await expect(page).toHaveURL(/\/telefonos\/stock$/)
  await expect(page.getByRole('heading', { level: 2, name: 'iPhone 13' })).toBeVisible()
  await expect(tarjetas).toHaveCount(n)
})

test('Por pasar a NSYS: tarjetas que se deslizan, filas en tarjetas y «Hecho» manda la marca', async ({ page }) => {
  await prepararApiFalsa(page, { stock: STOCK_FALSO })
  await page.goto('/telefonos/stock')
  await esperarCarga(page)
  await page.getByRole('button', { name: /^Por pasar a NSYS/ }).click()
  const fila = page.getByRole('article', { name: 'Cambio de color: 350000000000201' })
  await expect(fila).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
  const peticion = page.waitForRequest((r) => r.method() === 'PUT' && r.url().includes('/api/stock-telefonos/por-pasar/hecho'))
  await fila.getByRole('button', { name: 'Hecho 350000000000201' }).click()
  await peticion
})

test('Qué revisar: un modelo-color se abre con sus móviles', async ({ page }) => {
  await prepararApiFalsa(page, { stock: STOCK_FALSO })
  await page.goto('/telefonos/stock')
  await esperarCarga(page)
  await page.getByRole('button', { name: /^Qué revisar/ }).click()
  const rosa = page.getByRole('article', { name: 'iPhone 13 128 GB Rosa' })
  await rosa.getByRole('button').first().click()
  await expect(rosa.getByRole('button', { name: 'Abrir 350000000000105' })).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
})

test('Detalle del IMEI: «⋯» abre la hoja con «Copiar Id»', async ({ page }) => {
  await prepararApiFalsa(page, { stock: STOCK_FALSO })
  await page.goto(`/reparaciones/imeis/${IMEI_DETALLE}`)
  await esperarCarga(page)
  await page.getByRole('article', { name: 'Trabajo R20261212_9' }).getByRole('button', { name: 'Más acciones' }).click()
  await expect(page.getByRole('dialog', { name: 'R20261212_9' }).getByRole('button', { name: 'Copiar Id' })).toBeVisible()
})

test('buscadores a 16 px y botones de 44 px', async ({ page }) => {
  await prepararApiFalsa(page, { stock: STOCK_FALSO })
  await page.goto('/telefonos/stock')
  await esperarCarga(page)
  expect(await page.getByLabel('Buscar IMEI en todos los móviles').evaluate((e) => getComputedStyle(e).fontSize)).toBe('16px')
  expect(await page.getByLabel('Buscar modelo o SKU').evaluate((e) => getComputedStyle(e).fontSize)).toBe('16px')
  for (const nombre of [/^Móviles/, /^Por pasar a NSYS/, /^Qué revisar/, 'Pegar varios']) expect(await alto(page, nombre)).toBeGreaterThanOrEqual(44)
  expect((await page.getByRole('switch', { name: 'Ver también lo que no cuenta como stock' }).boundingBox())!.height).toBeGreaterThanOrEqual(44)
})
```

- [ ] **Step 2: Pasarla** — compilar y servir si hace falta (Global Constraints); `npx playwright test -c playwright.local.config.ts movil-stock`. Expected: 5 passed. Si algo falla, mirar la captura del fallo (`test-results/`) y arreglar el código de la web (no la prueba), salvo que la prueba esté mal escrita (un nombre que no casa con el de la spec): entonces corregir la prueba y decirlo en el informe.

- [ ] **Step 3: Todas las locales** — `npx playwright test -c playwright.local.config.ts` (sin `ESCRITORIO_REF`, la visual se salta) y la visual con `ESCRITORIO_REF`. Expected: todo verde; visual 78 passed.

- [ ] **Step 4: Commit**

```bash
git add tests/local/movil-stock.spec.ts
git commit -m "test(movil): Stock de teléfonos y el detalle del IMEI en el móvil (Playwright, 390×844)"
```

---

### Task 10: Número, documentación y verificación (cuando Imad decida el número)

**No empezar hasta que Imad diga el número** (`X.Y.Z` abajo). Antes, `git fetch` en los tres repos y mirar tags y `Apuntes/versiones.md`: que el número siga libre. Si la 1.12.0 (u otra versión) ha entrado en `main` mientras tanto, mergear `origin/main` en la rama, sacar referencia visual nueva desde ese `main` (con las 4 pruebas de la Task 1 añadidas) y repetir la verificación.

**Files:**
- Modify: `package.json`, `package-lock.json`, `CHANGELOG.md` (web)
- Modify (raíz, worktree `C:/Users/dev/Documents/wt/docs-movil-stock`): `docs/modulos/web-en-el-movil.md`, y el spec y este plan con el número

- [ ] **Step 1:** `npm version X.Y.Z --no-git-tag-version`.

- [ ] **Step 2: CHANGELOG** — encima de la entrada más reciente:

```markdown
## [X.Y.Z] - 2026-12-DD — Móvil: Stock de teléfonos y el detalle del IMEI

- En el móvil (pantallas de menos de 768 px), **Stock de teléfonos** va por pasos: la lista de modelos (con sus capacidades y el
  reparto listos / taller / revisión) y, al tocar uno, ese modelo con sus pestañas, la tabla color × grado (la columna del color
  fija), una hoja «Filtros» (lo que se ve, color, grado, batería, ubicación, técnico y el orden) y sus móviles en tarjetas.
- **Por pasar a NSYS** y **Qué revisar** también: las tarjetas de arriba se deslizan, cada fila es una tarjeta con sus datos y sus
  botones (Hecho, Deshacer, Ignorar, Descartar, Revisado, Copiar IMEIs), y en «Qué revisar» cada modelo-color se abre con sus
  móviles. Las descargas de Excel van a Descargas.
- **El detalle del IMEI**: la ficha de NSYS en columna y los trabajos en tarjetas, con «⋯» para las mismas acciones que el clic
  derecho y «Copiar Id».
- En el ordenador no cambia nada (la prueba visual de escritorio ahora incluye Stock de teléfonos con datos y el detalle del IMEI).
```

- [ ] **Step 3: Doc del módulo** — en `docs/modulos/web-en-el-movil.md` (raíz), tabla «Pantallas adaptadas», fila nueva: `| Stock de teléfonos (Móviles por pasos, Por pasar a NSYS y Qué revisar en tarjetas) y el detalle del IMEI | X.Y.Z |`; en «Dónde está», `MovilesMovil`, `TarjetaMovil`, `HojaFiltros`, `TarjetaFila` (`src/modules/telefonos/stock/`), `TrabajosMovil` y `opcionesHistorial` (`src/modules/taller/`), y `tests/local/movil-stock.spec.ts`; en «Specs», `2026-12-17-movil-stock-telefonos-design.md`. En el spec y en este plan, «sin número» → `X.Y.Z`. Commit en la raíz: `docs(movil): Stock de teléfonos y el detalle del IMEI en la lista de pantallas adaptadas (X.Y.Z)`.

- [ ] **Step 4: Verificación completa**

```bash
npm run check
npx playwright test -c playwright.local.config.ts
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.12.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```

Expected: `check` con el único fallo de `PedidosFiltros`; todas las pruebas locales en verde; la visual, 78 passed.

- [ ] **Step 5: Commit web** — `git add package.json package-lock.json CHANGELOG.md && git commit -m "chore: X.Y.Z (móvil: Stock de teléfonos y el detalle del IMEI)"`

- [ ] **Step 6: Registro y parar** — `Apuntes/versiones.md`, la línea de Stock de teléfonos en el móvil pasa a `X.Y.Z`: «**En rama, hecha (fecha)**: web `<hash>`, raíz `<hash>`; check y pruebas locales en verde; visual de escritorio 78/78». No merge, push ni tag sin confirmación. El guion de preprod (`Apuntes/preprod/vXYZ-preprod.md`) se escribe al subir: E2E de escritorio de Stock de teléfonos y del detalle del IMEI, y prueba en un móvil de verdad (las tres vistas, abrir un IMEI y volver, una descarga a Descargas en un iPhone; «Hecho» → «Deshacer» o datos de prueba creados por la API y borrados).
