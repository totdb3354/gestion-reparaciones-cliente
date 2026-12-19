# Móvil, fase 1: Pedidos de teléfonos en el móvil — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** en el móvil (< 768 px), Pedidos (`/telefonos/pedidos`) se usa entero: lista de tarjetas (una por fila) con buscador, contadores y una hoja «Filtros», y el detalle de una fila a pantalla completa con el IMEI (campo, recomendados, «Siguiente sin IMEI») y todos los botones del panel; el escritorio no cambia un píxel.

**Architecture:** `PedidosPage` sigue calculando todo (periodo, búsqueda, vista fija, contadores, orden) y, con `useEsMovil()`, pinta o lo de siempre o `PedidosMovil` con esos datos ya hechos. La lógica del campo del IMEI sale de `CampoImei` a un hook `useCampoImei` que usan la celda del escritorio y `CampoImeiMovil`. El panel de la fila y los filtros de las cabeceras se parten en piezas que comparten escritorio y móvil, con el mismo HTML en el escritorio. El detalle del móvil se abre con `?fila=<id>` en la URL (así el gesto de atrás vuelve a la lista).

**Tech Stack:** React 19, Tailwind 4, Radix (`radix-ui`), react-router 7, TanStack Query y `@tanstack/react-virtual`, Vitest + Testing Library + MSW, Playwright local con API falsa.

**Spec:** `docs/superpowers/specs/2026-12-19-movil-pedidos-design.md` (raíz). Sin prototipo (Imad, 19/12).

## Global Constraints

- Frontera: **768 px** (`useEsMovil()` de `src/shared/lib/movil.ts`). Por debajo, la vista del móvil; por encima, la de siempre. Se pinta **una de las dos**, nunca las dos.
- **El escritorio no cambia ni un píxel ni de comportamiento.** Clases nuevas en componentes que también pinta el escritorio, solo con `max-md:`; las existentes no se quitan ni se cambian. Lo que se mueva de sitio (`useCampoImei`, las piezas de `PanelFila`, los cuerpos de los filtros, `siguienteSinImei`, `HojaInferior`) da exactamente el mismo HTML y el mismo comportamiento. Los componentes que solo pinta el móvil (`PedidosMovil`, `TarjetaPedido`, `ListaPedidosMovil`, `HojaFiltrosPedidos`, `DetallePedidoMovil`, `CampoImeiMovil`) llevan clases normales.
- **No cambia la lógica:** `../api` (`useFilas`, `usePonerImei`, `useRecomendados`…), `filas.ts` (salvo añadir `siguienteSinImei`), `estado.ts`, `noValidos.ts`, `imei.ts` y el servidor no se tocan. Las reglas del IMEI son las de la celda: no hay confirmación al sustituir y elegir un recomendado lo guarda al momento.
- Prueba visual de escritorio: **0 píxeles** (`maxDiffPixels: 0`) a 1280, 1366 y 1920; referencia nueva sacada en la Task 1 (antes de tocar `src/`) en `C:/Users/dev/Documents/capturas-escritorio/v1.15.0`, **fuera del repo**. **87 capturas** (29 por ancho). Nunca `--update-snapshots` después de la Task 1.
- Las pruebas unitarias de escritorio que ya existen **no se cambian** (en jsdom no hay `matchMedia`: cuenta como escritorio). Las de Pedidos (`src/modules/telefonos/pedidos/*.test.tsx`) son la red de la refactorización.
- En el móvil: botones y opciones de al menos **44 px** de alto (`min-h-11` / `h-11`); campos de texto y desplegables a **16 px** (`text-base`).
- Nombres accesibles de siempre: «Buscar en todo el historial», «Contadores», «Detalle del pedido», «IMEI», «Ver recomendados», «Marca», «Nota de la marca», «Cancelar móvil», «Quitar cancelación», «Validar SKU», «Previsualizar etiqueta», «Falta por enviar» / «Ya ha salido», «Ayuda de Pedidos», «Listado». Nuevos: «Filtros», «← Pedidos», «Recomendados», «Guardar», «Guardar igual», «Cambiar IMEI», «Siguiente sin IMEI →», tarjeta `article` «Pedido {número}[ {n/m}]» (o «Pedido sin asociar…»).
- Datos de prueba inventados (pedidos «W-1001…», «402-0000000-…», IMEIs «3500…» con la cifra de control buena, «Cliente Web A»). Repos públicos: nada privado.
- Versión: **sin número** hasta la Task 9 (la pone Imad al final). Commits sin `Co-Authored-By`. Rama `dev_movil_pedidos` en la web. No merge, push ni tag sin confirmación.
- Comandos de la web desde el worktree `C:/Users/dev/Documents/wt/web-movil-pedidos`, en Bash (Git Bash). Con la CPU cargada, Vitest puede dar falsos fallos por tiempo: `npx vitest run <ficheros> --testTimeout=60000 --maxWorkers=3`.
- Playwright local: antes de cada pasada, nada escuchando en el 5199 (`netstat -ano | grep 5199`). Si el `webServer` de la configuración no arranca, compilar y servir a mano: `npx vite build && npx vite preview --port 5199 --strictPort` en segundo plano, pasar las pruebas y parar **solo ese proceso** al acabar.
- Prueba visual de escritorio (al final de cada tarea que toca `src/`): `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.15.0 npx playwright test -c playwright.local.config.ts escritorio-intacto` → **87 passed**. Con la compilación nueva (si se sirve a mano, volver a compilar antes).
- Línea base de la suite: lint 0 errores / 7 avisos; Vitest con un único fallo preexistente (`PedidosFiltros` «con menos de 2 caracteres…»).

## Ficheros

| Fichero (web, `src/modules/telefonos/pedidos/` salvo otra ruta) | Qué hace |
|---|---|
| `tests/local/pedidosFalsos.ts` (nuevo) | Filas de pedidos inventadas, recomendados e `imeiValido` |
| `tests/local/apiFalsa.ts` | Opción nueva `pedidos` |
| `tests/local/escritorio-intacto.spec.ts` | + Pedidos con datos: tabla, panel, celda con recomendados (3 capturas por ancho) |
| `useCampoImei.ts` (nuevo, + test) | La lógica del campo del IMEI (sale de `CampoImei`) |
| `CeldaImei.tsx` | `CampoImei` usa el hook; exporta `ContenidoImei`, `ListaRecomendados`, `textosRojo`, `MENSAJE_CORTO` |
| `filas.ts` (+ test) | `siguienteSinImei` |
| `TablaFilas.tsx` | `saltar` usa `siguienteSinImei` (mismo salto) |
| `PanelFila.tsx` | Exporta `DatosDelPedido`, `AccionesFila`, `DatosDelMovil`, `Historial` (con `sinTope`), `Titulo`; el panel las usa |
| `FiltroColumna.tsx` | Cuerpos `CuerpoFiltroColumna`, `CuerpoFiltroTienda`, `CuerpoFiltroEnviado`, `CuerpoFiltroImei`; `max-md:` en `Casilla` |
| `FiltroFechas.tsx`, `EditorMarca.tsx`, `CancelarMovil.tsx`, `BotonValidarSku.tsx`, `PrevisualizarEtiqueta.tsx`, `AyudaPedidos.tsx`, `DescargarBuscar.tsx`, `PildoraFuentes.tsx`, `PildoraAsociacion.tsx` | Clases `max-md:` |
| `src/shared/ui/HojaInferior.tsx` (nuevo) | El marco de las hojas de filtros que suben desde abajo |
| `src/modules/telefonos/stock/HojaFiltros.tsx` | Usa `HojaInferior` (mismo resultado) |
| `HojaFiltrosPedidos.tsx` (nuevo, + test) | La hoja «Filtros» de Pedidos |
| `TarjetaPedido.tsx` (nuevo, + test) | Una fila en tarjeta |
| `ListaPedidosMovil.tsx` (nuevo) | La lista de tarjetas (a trozos con muchas filas) |
| `PedidosMovil.tsx` (nuevo) | La pantalla del móvil: cabecera, lista u hoja, o el detalle |
| `DetallePedidoMovil.tsx` (nuevo) | El detalle de una fila y `CampoImeiMovil` |
| `PedidosPage.tsx` (+ `PedidosPage.movil.test.tsx`, `DetallePedidoMovil.test.tsx`) | `useEsMovil()`; los datos para el móvil |
| `tests/local/movil-pedidos.spec.ts` (nuevo) | Playwright en el móvil |

---

### Task 0: Worktree y línea base

**Files:** ninguno.

- [ ] **Step 1: Worktree** — ya creado el 19/12: `C:/Users/dev/Documents/wt/web-movil-pedidos`, rama `dev_movil_pedidos` desde `origin/dev_movil_stock` (`268ea98`, 1.15.0 con la 1.13.0 dentro). Comprobar e instalar:

```bash
cd /c/Users/dev/Documents/wt/web-movil-pedidos
git log --oneline -1   # 268ea98
git fetch origin && git log --oneline -1 origin/main   # si main ya lleva la 1.15.0 (o algo nuevo de la web), mergear origin/main y anotarlo
npm ci
```

- [ ] **Step 2: Línea base**

Run: `npm run check` (si hay fallos por tiempo: `npx vitest run --testTimeout=60000 --maxWorkers=3`).
Expected: lint 0 errores / 7 avisos; typecheck OK; Vitest con el único fallo de `PedidosFiltros`. Apuntar el número de tests.

- [ ] **Step 3: Registro** — en `C:/Users/dev/Documents/Apuntes/versiones.md`, en la línea «sin número» de Pedidos en el móvil: «**En rama** (worktree `wt/web-movil-pedidos`, sale de `268ea98`)».

---

### Task 1: Pedidos falsos y referencia visual del escritorio

**No cambia nada de `src/`.** Prepara pedidos en la API falsa, añade Pedidos con datos a la prueba visual de escritorio y saca la referencia con el código de la Task 0.

**Files:**
- Create: `tests/local/pedidosFalsos.ts`
- Modify: `tests/local/apiFalsa.ts`
- Modify: `tests/local/escritorio-intacto.spec.ts`

**Interfaces:**
- Produces: `prepararApiFalsa(page, { …lo de antes, pedidos?: PedidosFalsos })`; en `tests/local/pedidosFalsos.ts`: `type PedidosFalsos`, `PEDIDOS_FALSOS`, `pedidosMuchos(n)`, `imeiValido(n)`. Los usa la Task 8.

- [ ] **Step 1: Datos** — crear `tests/local/pedidosFalsos.ts`:

```ts
import type { Candidato, FilaVista } from '../../src/shared/api/client'

// Pedidos de teléfonos inventados para las pruebas locales (pedidos «W-…» y «402-…», IMEIs sintéticos «3500…» con la cifra de
// control buena, clientes genéricos). El reloj de la API falsa es el 14/12/2026: todas las filas caen en «Último mes».
// Solo tipos de `src/`: Playwright no resuelve el alias `@/` (por eso no sale de src/modules/telefonos/test/fabrica.ts).

/** IMEI sintético con la cifra de control de Luhn válida (14 cifras + dígito de control). No es de ningún móvil real. */
export function imeiValido(n: number): string {
  const base = `3500${String(n).padStart(10, '0')}`
  let suma = 0
  for (let i = 0; i < base.length; i++) {
    let d = Number(base[base.length - 1 - i])
    if (i % 2 === 0) { d *= 2; if (d > 9) d -= 9 }
    suma += d
  }
  return base + String((10 - (suma % 10)) % 10)
}

const fila = (p: Partial<FilaVista>): FilaVista => ({
  idFila: 1, fecha: '2026-12-10', plataforma: 'Web', sku: 'i13128AzulA', imei: null, pedido: 'W-1001', fechaCompra: '2026-12-10',
  estado: 'PENDIENTE', editable: true, envioFecha: null, impresaEn: null, tieneEtiqueta: false, transportista: null, seguimiento: null,
  nivel: null, motivo: null, skuMovil: null, caja: null, canal: 'PARTICULARES', faltaEnviarEn: null, sincronizadaEn: null,
  marca: null, marcaNota: null, marcaEn: null, marcaPor: null, asociadaEn: null, asociadaOrigen: null, validadaEn: null, validadaPor: null,
  motivoValidado: null, fechaSalida: null, pais: null, salidaDesde: null, detalle: null, imeiReservado: null, reservadaEn: null, ...p,
})

export type PedidosFalsos = { filas: FilaVista[]; recomendados: Candidato[] }

const FILAS: FilaVista[] = [
  fila({ idFila: 1, fecha: '2026-12-01', pedido: 'W-1001', fechaCompra: '2026-12-01', imei: imeiValido(1), nivel: 'OK', caja: 'CAJA LISTOS',
    estado: 'ENVIADA', envioFecha: '2026-12-02T10:30:00', impresaEn: '2026-12-02T11:00:00', tieneEtiqueta: true, transportista: 'UPSv2', seguimiento: '1Z0000000000000001' }),
  fila({ idFila: 2, fecha: '2026-12-05', pedido: 'W-1002', fechaCompra: '2026-12-05', sku: 'i14128NegroA', imei: imeiValido(2), nivel: 'MAL',
    motivo: 'MODELO', skuMovil: 'i14256NegroA', caja: 'Caja 7' }),
  fila({ idFila: 3, fecha: '2026-12-09', pedido: 'W-1003', fechaCompra: '2026-12-09', marca: 'ESPERA_STOCK', marcaNota: 'Llega el lunes',
    marcaEn: '2026-12-09T12:00:00', marcaPor: 'Supertécnico 1' }),
  fila({ idFila: 4, fecha: '2026-12-12', pedido: 'W-1004', fechaCompra: '2026-12-12', fechaSalida: '2026-12-12' }),
  fila({ idFila: 5, fecha: '2026-12-13', pedido: 'W-1005', fechaCompra: '2026-12-13', canal: 'DISTRIBUIDORES', plataforma: 'Cliente Web A',
    fechaSalida: '2026-12-14' }),
  fila({ idFila: 6, fecha: '2026-12-13', pedido: 'W-1005', fechaCompra: '2026-12-13', canal: 'DISTRIBUIDORES', plataforma: 'Cliente Web A',
    sku: 'i13128VerdeB', imeiReservado: imeiValido(6), reservadaEn: '2026-12-13T09:00:00' }),
  fila({ idFila: 7, fecha: '2026-12-14', pedido: '402-0000000-0000007', fechaCompra: '2026-12-14', canal: 'AMAZON', plataforma: 'AMZ',
    asociadaEn: '2026-12-14T09:00:00', asociadaOrigen: 'LIBRO' }),
  fila({ idFila: 8, fecha: '2026-12-14', pedido: 'W-1008', fechaCompra: '2026-12-14', sku: 'i15128RosaA' }),
]

const RECOMENDADOS: Candidato[] = [
  { imei: imeiValido(101), sku: 'i13128AzulA', caja: 'CAJA LISTOS', nivel: 1, reservado: false },
  { imei: imeiValido(102), sku: 'i13128AzulA100', caja: 'Caja 3', nivel: 2, reservado: false },
  { imei: imeiValido(103), sku: 'i13128VerdeA', caja: 'Caja 9', nivel: 3, reservado: false },
]

export const PEDIDOS_FALSOS: PedidosFalsos = { filas: FILAS, recomendados: RECOMENDADOS }

/** `n` filas sin IMEI (para la lista a trozos), de hasta hace un mes. */
export function pedidosMuchos(n: number): PedidosFalsos {
  const filas = Array.from({ length: n }, (_, i) => fila({
    idFila: 1000 + i, pedido: `W-${5000 + i}`, fecha: `2026-12-${String(1 + (i % 14)).padStart(2, '0')}`, fechaCompra: '2026-12-01',
  }))
  return { filas, recomendados: RECOMENDADOS }
}
```

- [ ] **Step 2: API falsa** — en `tests/local/apiFalsa.ts`:

Junto al import de `StockFalso`:

```ts
import type { PedidosFalsos } from './pedidosFalsos'
```

Antes de `export async function prepararApiFalsa(`:

```ts
/** Respuestas de Pedidos de teléfonos. `null` = no es de aquí. Las filas se copian por página: lo que se guarda (IMEI, marca, «falta
 *  por enviar», validación) cambia la copia y se ve al recargar la lista, como en el servidor. La vista del Simulador va vacía. */
function respuestaPedidos(metodo: string, url: URL, filas: PedidosFalsos['filas'], p: PedidosFalsos, cuerpo: () => Record<string, unknown> | null): { json: unknown } | null {
  const ruta = url.pathname
  if (metodo === 'GET') {
    if (ruta === '/api/pedidos/filas') return { json: { filas: url.searchParams.get('vista') === 'simulador' ? [] : filas, hayMas: false } }
    if (ruta === '/api/pedidos/fuentes') return { json: [{ fuente: 'SHIPPYPRO', ultimaBuena: '2026-12-14T09:50:00', resultado: 'OK', filas: filas.length, skuDesconocidos: null, motivo: null, nivel: 'OK', aviso: null }] }
    if (ruta === '/api/pedidos/asociaciones') return { json: { canales: [] } }
    if (/^\/api\/pedidos\/filas\/\d+\/recomendados$/.test(ruta)) return { json: p.recomendados }
    if (/^\/api\/pedidos\/filas\/\d+\/cambios$/.test(ruta)) return { json: [] }
  }
  const m = /^\/api\/pedidos\/filas\/(\d+)\/(imei|marca|falta-enviar|validacion)$/.exec(ruta)
  if (metodo === 'PUT' && m) {
    const f = filas.find((x) => x.idFila === Number(m[1]))
    if (!f) return null
    const c = cuerpo() ?? {}
    if (m[2] === 'imei') Object.assign(f, { imei: c.imei ?? null, imeiReservado: null, nivel: c.imei ? 'OK' : null })
    if (m[2] === 'marca') Object.assign(f, { marca: c.marca ?? null, marcaNota: c.marca ? (c.nota ?? null) : null, marcaEn: c.marca ? '2026-12-14T10:00:00' : null, marcaPor: c.marca ? 'admin' : null })
    if (m[2] === 'falta-enviar') Object.assign(f, { faltaEnviarEn: c.falta ? '2026-12-14T10:00:00' : null })
    return { json: f }
  }
  return null
}
```

En la firma de `prepararApiFalsa`, añadir `pedidos?: PedidosFalsos` al tipo de `opciones` y `pedidos` a la desestructuración:

```ts
  opciones: { panel?: 'abierto' | 'minimizado' | 'cerrado'; plegada?: boolean; nsys?: 'OK' | 'SIN_DATOS'; sesion?: keyof typeof SESIONES; pendientes?: PendientesFalsos; formulario?: FormularioFalso; stock?: StockFalso; pedidos?: PedidosFalsos } = {},
) {
  const { panel = 'cerrado', plegada = false, nsys = 'OK', sesion = 'admin', pendientes, formulario, stock, pedidos } = opciones
  // Copia por página (las escrituras de una prueba no pasan a la siguiente).
  const filasPedidos = pedidos ? structuredClone(pedidos.filas) : []
```

Dentro del `page.route`, después del bloque `if (stock) { … }`:

```ts
    if (pedidos) {
      const r = respuestaPedidos(route.request().method(), url, filasPedidos, pedidos, () => route.request().postDataJSON() as Record<string, unknown> | null)
      if (r) return route.fulfill({ json: r.json })
    }
```

- [ ] **Step 3: Prueba visual** — en `tests/local/escritorio-intacto.spec.ts`, import:

```ts
import { PEDIDOS_FALSOS } from './pedidosFalsos'
```

Dentro del `test.describe` de cada ancho, después de `'detalle de un IMEI con ficha y trabajos'`:

```ts
    test('pedidos con datos: la tabla', async ({ page }) => {
      await prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })
      await page.goto('/telefonos/pedidos')
      await esperarCarga(page)
      await expect(page.getByRole('region', { name: 'Tabla de pedidos' }).getByRole('row').nth(8)).toBeVisible()
      await comparar(page, `pedidos-tabla-${ancho}.png`)
    })

    test('pedidos con datos: el panel de una fila', async ({ page }) => {
      await prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })
      await page.goto('/telefonos/pedidos')
      await esperarCarga(page)
      await page.getByRole('button', { name: 'W-1003' }).click()
      await expect(page.getByRole('region', { name: 'Detalle del pedido' }).getByText('Nadie ha puesto IMEI todavía.')).toBeVisible()
      await comparar(page, `pedidos-panel-${ancho}.png`)
    })

    test('pedidos con datos: la celda del IMEI con los recomendados', async ({ page }) => {
      await prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })
      await page.goto('/telefonos/pedidos')
      await esperarCarga(page)
      await page.getByRole('row', { name: /W-1008/ }).getByRole('button', { name: 'pulsa para poner el IMEI…' }).click()
      await page.getByRole('button', { name: 'Ver recomendados' }).click()
      await expect(page.getByLabel('Recomendados').getByRole('button').nth(2)).toBeVisible()
      await comparar(page, `pedidos-recomendados-${ancho}.png`)
    })
```

- [ ] **Step 4: Referencia** (con `src/` sin tocar):

```bash
netstat -ano | grep 5199   # nada
mkdir -p /c/Users/dev/Documents/capturas-escritorio/v1.15.0
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.15.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
ls /c/Users/dev/Documents/capturas-escritorio/v1.15.0 | wc -l   # 87
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.15.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```

Expected: 87 PNG; la segunda pasada, **87 passed** (si alguna sale distinta en la segunda pasada, la captura no es estable: arreglar la espera de esa prueba y repetir el Step 4 entero). Abrir `pedidos-tabla-1366.png`, `pedidos-panel-1366.png` y `pedidos-recomendados-1366.png` y comprobar a ojo que salen las filas, el panel con su historial y la lista de recomendados.

- [ ] **Step 5: Commit**

```bash
git add tests/local/pedidosFalsos.ts tests/local/apiFalsa.ts tests/local/escritorio-intacto.spec.ts
git commit -m "test(movil): pedidos inventados en la API falsa y Pedidos con datos en la prueba visual de escritorio"
```

---

### Task 2: `useCampoImei` (la lógica del campo del IMEI, fuera de la celda)

Refactorización sin cambio de comportamiento: la lógica de `CampoImei` pasa a un hook que usará también el móvil. El escritorio pinta lo mismo.

**Files:**
- Create: `src/modules/telefonos/pedidos/useCampoImei.ts`
- Create: `src/modules/telefonos/pedidos/useCampoImei.test.tsx`
- Modify: `src/modules/telefonos/pedidos/CeldaImei.tsx`
- Modify: `src/modules/telefonos/pedidos/filas.ts` (+ `filas.test.ts`)
- Modify: `src/modules/telefonos/pedidos/TablaFilas.tsx`

**Interfaces:**
- Produces (los usan las Tasks 5 y 6):
  - `useCampoImei({ fila, fallo, noValido, onCerrar, onSaltar, onGuardado }): CampoImeiEstado` con `CampoImeiEstado = { texto: string; cambiar: (valor: string) => void; enviar: () => void; guardar: (imei: string | null) => void; corto: boolean; lecturaMala: boolean; enRojo: boolean; guardando: boolean; ver: boolean; setVer: (v: boolean) => void; recomendados: ReturnType<typeof useRecomendados> }`.
  - En `CeldaImei.tsx`: `export function ContenidoImei(...)`, `export function ListaRecomendados(...)`, `export function textosRojo(fallo?: FalloImei, noValido?: NoValido): { rojo: string | null; titulo: string | null }`, `export const MENSAJE_CORTO`.
  - En `filas.ts`: `siguienteSinImei(filas: FilaVista[], desde: number, noValidos: Record<number, unknown>): number | null`.

- [ ] **Step 1: Test de `siguienteSinImei`** — al final de `src/modules/telefonos/pedidos/filas.test.ts` (añadir `siguienteSinImei` al import de `./filas` y `fila` de `../test/fabrica` si no está):

```ts
describe('siguienteSinImei', () => {
  const filas = [
    fila({ idFila: 1 }),
    fila({ idFila: 2, imei: '350000000000022' }),
    fila({ idFila: 3, editable: false }),
    fila({ idFila: 4 }),
    fila({ idFila: 5 }),
  ]
  it('da la siguiente fila editable y sin IMEI después de la dada', () => {
    expect(siguienteSinImei(filas, 1, {})).toBe(4)
  })
  it('se salta las que tienen una lectura no válida', () => {
    expect(siguienteSinImei(filas, 1, { 4: {} })).toBe(5)
  })
  it('sin ninguna después, null; si la dada no está, busca desde el principio', () => {
    expect(siguienteSinImei(filas, 5, {})).toBeNull()
    expect(siguienteSinImei(filas, 99, {})).toBe(1)
  })
})
```

- [ ] **Step 2:** Run: `npx vitest run src/modules/telefonos/pedidos/filas.test.ts` → FAIL («siguienteSinImei is not a function» / no exportado).

- [ ] **Step 3: `siguienteSinImei`** — en `filas.ts`, justo después de `saltaElLector`:

```ts
/** La fila a la que se pasa tras poner un IMEI: la siguiente de `filas` (en su orden) después de `desde` que el lector puede rellenar
 *  (`saltaElLector`) y sin una lectura no válida pendiente. Si `desde` no está, busca desde el principio. La usan el salto de la celda
 *  (escritorio) y «Siguiente sin IMEI» (móvil). */
export function siguienteSinImei(filas: FilaVista[], desde: number, noValidos: Record<number, unknown>): number | null {
  const i = filas.findIndex((f) => f.idFila === desde)
  const j = filas.findIndex((f, k) => k > i && saltaElLector(f) && !(f.idFila in noValidos))
  return j < 0 ? null : filas[j].idFila
}
```

Nota: con `desde` ausente, `i = -1` y `k > -1` mira todas: es lo que pide el test.

- [ ] **Step 4: `TablaFilas` lo usa** — en `TablaFilas.tsx` añadir `siguienteSinImei` al import de `./filas` y cambiar `saltar` por (mismo resultado; la fila de partida siempre está en `lista`, como hoy se comprobaba con `i < 0`):

```ts
  const saltar = useCallback((desde: number) => {
    const lista = filasAhora.current
    const i = lista.findIndex((f) => f.idFila === desde)
    if (i < 0) return false
    const id = siguienteSinImei(lista, desde, estadoPedidos.get().noValidos)
    if (id === null) return false
    aEnseñar.current = lista.findIndex((f) => f.idFila === id)
    setAbierta(id)
    estadoPedidos.set((s) => (s.filaAqui === id ? s : { ...s, filaAqui: id }))
    return true
  }, [])
```

Run: `npx vitest run src/modules/telefonos/pedidos/filas.test.ts src/modules/telefonos/pedidos/TablaFilas.salto.test.tsx --testTimeout=60000` → PASS.

- [ ] **Step 5: Test del hook** — crear `src/modules/telefonos/pedidos/useCampoImei.test.tsx`:

```tsx
import { screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { beforeEach, describe, expect, it, vi } from 'vitest'
import type { FilaVista } from '@/shared/api/client'
import { server } from '@/test/server'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { fila } from '../test/fabrica'
import { estadoPedidos } from './estado'
import { useCampoImei } from './useCampoImei'

// El hook del campo del IMEI (sale de `CampoImei`): mismas reglas que la celda. Datos inventados; IMEIs con la cifra de control buena.
const BUENO = '350000000000014'
const MAL_LUHN = '350000000000015'

let puts: { id: string; imei: string | null; imeiAnterior: string }[] = []

beforeEach(() => {
  puts = []
  estadoPedidos.reset()
  server.use(
    http.put('*/api/pedidos/filas/:id/imei', async ({ params, request }) => {
      const c = await request.json() as { imei: string | null; imeiAnterior: string }
      puts.push({ id: String(params.id), ...c })
      return HttpResponse.json(fila({ idFila: Number(params.id), imei: c.imei }))
    }),
    http.get('*/api/pedidos/filas/:id/recomendados', () => HttpResponse.json([])),
  )
})

function Prueba({ f, onGuardado, onCerrar }: { f: FilaVista; onGuardado?: () => void; onCerrar?: () => void }) {
  const c = useCampoImei({ fila: f, onCerrar: onCerrar ?? (() => {}), onGuardado })
  return (
    <>
      <input aria-label="IMEI" value={c.texto} onChange={(e) => c.cambiar(e.target.value)} />
      <button type="button" onClick={c.enviar}>Enviar</button>
      {c.enRojo && <p>en rojo</p>}
      {c.corto && <p>corto</p>}
    </>
  )
}

const pintar = (f: FilaVista, props: { onGuardado?: () => void; onCerrar?: () => void } = {}) =>
  renderConProviders(<Prueba f={f} {...props} />, { sesion: SESION_SUPER })

describe('useCampoImei', () => {
  it('con un IMEI bueno de 15 cifras guarda (imeiAnterior vacío) y avisa con onGuardado', async () => {
    const onGuardado = vi.fn()
    pintar(fila({ idFila: 7 }), { onGuardado })
    await userEvent.type(screen.getByLabelText('IMEI'), BUENO)
    await waitFor(() => expect(puts).toEqual([{ id: '7', imei: BUENO, imeiAnterior: '' }]))
    await waitFor(() => expect(onGuardado).toHaveBeenCalledTimes(1))
  })

  it('con la cifra de control mal no guarda: lectura no válida apuntada y aviso con el pedido', async () => {
    pintar(fila({ idFila: 7, pedido: 'W-7' }))
    await userEvent.type(screen.getByLabelText('IMEI'), MAL_LUHN)
    await waitFor(() => expect(estadoPedidos.get().noValidos[7]?.imei).toBe(MAL_LUHN))
    expect(puts).toEqual([])
    expect(estadoPedidos.get().avisoImei).toMatch(/^Pedido W-7: IMEI no válido/)
  })

  it('con menos de 15 cifras, Enviar no guarda y queda en rojo («corto»)', async () => {
    pintar(fila({ idFila: 7 }))
    await userEvent.type(screen.getByLabelText('IMEI'), '35000')
    await userEvent.click(screen.getByRole('button', { name: 'Enviar' }))
    expect(screen.getByText('corto')).toBeInTheDocument()
    expect(screen.getByText('en rojo')).toBeInTheDocument()
    expect(puts).toEqual([])
  })

  it('vacío y Enviar con IMEI puesto lo quita (imei null)', async () => {
    const onCerrar = vi.fn()
    pintar(fila({ idFila: 7, imei: BUENO }), { onCerrar })
    await userEvent.click(screen.getByRole('button', { name: 'Enviar' }))
    await waitFor(() => expect(puts).toEqual([{ id: '7', imei: null, imeiAnterior: BUENO }]))
    await waitFor(() => expect(onCerrar).toHaveBeenCalled())
  })
})
```

- [ ] **Step 6:** Run: `npx vitest run src/modules/telefonos/pedidos/useCampoImei.test.tsx` → FAIL (no existe `./useCampoImei`).

- [ ] **Step 7: El hook** — crear `src/modules/telefonos/pedidos/useCampoImei.ts`. Es el cuerpo de `CampoImei` de hoy (líneas «const [texto, setTexto]…» hasta «const enRojo = …»), sin el `caja` ni el efecto del clic fuera (eso es de la celda), con `ver`/`recomendados` dentro y un `onGuardado` opcional que se llama al guardar bien. **Copiar los comentarios del código original tal cual.**

```ts
import { useEffect, useRef, useState } from 'react'
import type { FilaVista } from '@/shared/api/client'
import { crearClavesIdempotencia } from '@/shared/lib/clavesIdempotencia'
import { StaleDataError, mensajeDeError } from '@/shared/api/errors'
import { usePonerImei, useRecomendados } from '../api'
import { estadoPedidos, type FalloImei } from './estado'
import { marcarNoValido, quitarNoValido, textoNoValido, type MotivoNoValido, type NoValido } from './noValidos'
import { CIFRAS_IMEI, QUIETO_MS, SUSTITUIR_MS, luhnCuadra } from './imei'
import { pedidoVisible } from './filas'

/** Con lo que empieza el texto del 409 del servidor cuando el IMEI ya está en otro pedido. */
const PREFIJO_DUPLICADO = 'Este IMEI ya está'

type Opciones = {
  fila: FilaVista
  /** El último guardado de esta fila falló: el campo arranca con ese IMEI y reintenta con la misma clave. */
  fallo?: FalloImei
  /** La última lectura de esta fila no era un IMEI válido: el campo arranca con ella (revisión). */
  noValido?: NoValido
  /** Cerrar el campo (la celda); el móvil no cierra nada y pasa una función vacía. */
  onCerrar: () => void
  /** Tras una lectura (guardada o no válida): abre la siguiente celda vacía y dice si la hay. Solo el escritorio. */
  onSaltar?: () => boolean
  /** Se guardó bien (puesto, cambiado o quitado). Lo usa el móvil para «✓ Guardado». */
  onGuardado?: () => void
}

export type CampoImeiEstado = ReturnType<typeof useCampoImei>

/** La lógica del campo del IMEI de una fila de Pedidos (spec 2026-11-25 §1-§2): solo cifras, comprobación tras `QUIETO_MS` con 15 o
 *  más, cifra de control, guardado con clave de idempotencia y sus fallos (en `estadoPedidos`), «Guardar igual», quitar con el campo
 *  vacío y los recomendados. La usan la celda del escritorio (`CampoImei`) y el detalle del móvil (`CampoImeiMovil`). */
export function useCampoImei({ fila, fallo, noValido, onCerrar, onSaltar, onGuardado }: Opciones) {
  // Reabrir una celda en rojo trae lo que falló: la lectura no válida (para sustituirla o «Guardar igual») o el IMEI cuyo guardado
  // falló (Enter reintenta con la misma clave).
  const [texto, setTexto] = useState(noValido?.imei ?? (fallo && !fallo.duplicado ? fallo.imei ?? '' : ''))
  const [corto, setCorto] = useState(false)
  const [ver, setVer] = useState(false)
  const recomendados = useRecomendados(fila.idFila, ver)
  const poner = usePonerImei()
  const [claves] = useState(() => crearClavesIdempotencia())
  const [anterior] = useState(() => fila.imei ?? '')
  // Abierta sobre una lectura no válida: es revisión; otra lectura no válida aquí no salta.
  const [revision] = useState(() => !!noValido)
  // Guardado en vuelo (referencia y no `poner.isPending`: el Enter del lector llega antes de que React pinte «pendiente»).
  const enCurso = useRef(false)
  const ultimaEntrada = useRef(0)
  const quieto = useRef<ReturnType<typeof setTimeout> | undefined>(undefined)
  useEffect(() => () => clearTimeout(quieto.current), [])

  // (Copiar aquí, sin cambios, el comentario largo de encima de `guardar` en CampoImei.)
  const guardar = (imei: string | null, salto = false) => {
    if (enCurso.current || poner.isPending) return
    enCurso.current = true
    const idFila = fila.idFila
    const operacion = `imei:${idFila}`
    const clave = fallo && !fallo.duplicado && fallo.imei === imei ? fallo.clave : claves.para(operacion, { imei })
    const salta = salto && !!onSaltar && onSaltar()
    poner.mutateAsync({ idFila, imei, imeiAnterior: anterior, clave }).then(
      () => {
        claves.hecha(operacion); enCurso.current = false
        quitarNoValido(idFila)
        estadoPedidos.set((s) => {
          if (!(idFila in s.fallosImei)) return s
          const resto = { ...s.fallosImei }
          delete resto[idFila]
          return { ...s, fallosImei: resto }
        })
        onGuardado?.()
        if (!salta) onCerrar()
      },
      (e: unknown) => {
        enCurso.current = false
        if (e instanceof StaleDataError && e.message.startsWith(PREFIJO_DUPLICADO)) {
          // (comentario original del 409 por IMEI duplicado)
          const mensaje = e.message
          estadoPedidos.set((s) => ({ ...s, fallosImei: { ...s.fallosImei, [idFila]: { imei, clave, mensaje, duplicado: true } }, avisoImei: `Pedido ${pedidoVisible(fila) ?? idFila}: ${mensaje}` }))
          return
        }
        if (e instanceof StaleDataError) {
          // (comentario original del 409 por cambio de otra persona)
          const aviso = `Pedido ${pedidoVisible(fila) ?? idFila}: ${mensajeDeError(e)}`
          estadoPedidos.set((s) => {
            const resto = { ...s.fallosImei }
            delete resto[idFila]
            return { ...s, fallosImei: resto, avisoImei: aviso }
          })
          if (!salta) onCerrar()
          return
        }
        const mensaje = `No se guardó el IMEI del pedido ${pedidoVisible(fila) ?? idFila}. Vuelve a abrir su celda.`
        estadoPedidos.set((s) => ({ ...s, fallosImei: { ...s.fallosImei, [idFila]: { imei, clave, mensaje } }, avisoImei: mensaje }))
      },
    )
  }
  // Una lectura que no es un IMEI válido no se guarda ni frena: rojo, aviso arriba y a la siguiente (spec §2). En revisión, se cierra.
  const noValida = (cifras: string, motivo: MotivoNoValido) => {
    const nv = { imei: cifras, motivo, imeiFila: fila.imei ?? null }
    marcarNoValido(fila.idFila, nv)
    const { largo } = textoNoValido({ ...nv, en: 0 })
    estadoPedidos.set((s) => ({ ...s, avisoImei: `Pedido ${pedidoVisible(fila) ?? fila.idFila}: ${largo}` }))
    const salta = !revision && !!onSaltar && onSaltar()
    if (!salta) onCerrar()
  }
  const comprobar = (cifras: string) => {
    if (enCurso.current) return
    // La lectura no válida que se está revisando: se decide con «Guardar igual» o leyendo otra.
    if (noValido && cifras === noValido.imei) return
    if (cifras.length > CIFRAS_IMEI) { noValida(cifras, 'mas'); return }
    // Un IMEI cuyo guardado falló ya pasó la comprobación (o se guardó igual): Enter lo reintenta sin volver a mirarla.
    const reintento = !!fallo && !fallo.duplicado && fallo.imei === cifras
    if (!reintento && !luhnCuadra(cifras)) { noValida(cifras, 'luhn'); return }
    guardar(cifras, true)
  }
  const enviar = () => {
    if (enCurso.current) return
    clearTimeout(quieto.current)
    // Vacío: quita el IMEI si lo hay; sin IMEI es el Enter del lector en la celda recién abierta y no hace nada.
    if (texto.length === 0) { if (fila.imei) guardar(null); return }
    if (texto.length < CIFRAS_IMEI) { setCorto(true); return }
    comprobar(texto)
  }
  // Solo cifras (también al pegar). Con 15 o más se espera un momento quieto (QUIETO_MS) y se comprueba, para que toda la ráfaga del
  // lector (y su Enter) caiga aquí. Con la lectura no válida en el campo, lo que llega tras una pausa (SUSTITUIR_MS) es otra lectura.
  const cambiar = (valor: string) => {
    if (enCurso.current) return
    const ahora = Date.now()
    const pausa = ahora - ultimaEntrada.current
    ultimaEntrada.current = ahora
    clearTimeout(quieto.current)
    let cifras = valor.replace(/\D/g, '')
    if (noValido && texto === noValido.imei && pausa >= SUSTITUIR_MS && valor.startsWith(texto)) {
      const nuevas = valor.slice(texto.length).replace(/\D/g, '')
      if (nuevas !== '') cifras = nuevas
    }
    setTexto(cifras)
    setCorto(false)
    if (cifras.length >= CIFRAS_IMEI) quieto.current = setTimeout(() => comprobar(cifras), QUIETO_MS)
  }
  const lecturaMala = !!noValido && texto === noValido.imei
  const enRojo = corto || lecturaMala || texto.length > CIFRAS_IMEI
  return { texto, cambiar, enviar, guardar: (imei: string | null) => guardar(imei), corto, lecturaMala, enRojo, guardando: poner.isPending, ver, setVer, recomendados }
}
```

(Donde dice «comentario original», copiar el comentario que hay hoy en ese mismo sitio de `CampoImei`.)

- [ ] **Step 8: `CampoImei` usa el hook** — en `CeldaImei.tsx`:

1. `CampoImei` queda así (el JSX es **idéntico** al de hoy; solo cambia de dónde salen los valores):

```tsx
function CampoImei({ fila, fallo, noValido, onCerrar, onSaltar }: { fila: FilaVista; fallo?: FalloImei; noValido?: NoValido; onCerrar: () => void; onSaltar?: () => boolean }) {
  const { texto, cambiar, enviar, guardar, corto, lecturaMala, enRojo, guardando, ver, setVer, recomendados } = useCampoImei({ fila, fallo, noValido, onCerrar, onSaltar })
  const caja = useRef<HTMLDivElement>(null)
  // Pulsar fuera de la celda la cierra; no la lista de recomendados ni un diálogo. Perder el foco sin pulsar (otra ventana) no.
  useEffect(() => {
    const alPulsar = (ev: PointerEvent) => {
      const t = ev.target as Element | null
      if (!t || caja.current?.closest('td')?.contains(t)) return
      if (t.closest?.('[data-slot="popover-content"],[role="dialog"],[role="alertdialog"]')) return
      onCerrar()
    }
    document.addEventListener('pointerdown', alPulsar, true)
    return () => document.removeEventListener('pointerdown', alPulsar, true)
  }, [onCerrar])
  return (
    /* … el mismo JSX de hoy, cambiando `poner.isPending` por `guardando` (tres sitios: readOnly, «guardando…» y el disabled de
       «Guardar igual») y `ocupado={poner.isPending}` por `ocupado={guardando}` … */
  )
}
```

2. Quitar de `CeldaImei.tsx` lo que se fue al hook: `PREFIJO_DUPLICADO` y los imports que ya no se usen (`crearClavesIdempotencia`, `StaleDataError`, `mensajeDeError`, `usePonerImei`, `useRecomendados`, `marcarNoValido`, `quitarNoValido`, `MotivoNoValido`, `QUIETO_MS`, `SUSTITUIR_MS`, `luhnCuadra`, `pedidoVisible` si ya no se usan; `tsc` y `eslint` lo dicen). Añadir `import { useCampoImei } from './useCampoImei'`. `ListaRecomendados` recibe `recomendados: ReturnType<typeof useRecomendados>`: cambiar ese tipo por `CampoImeiEstado['recomendados']` (import `type CampoImeiEstado` de `./useCampoImei`).

3. Exportar para el móvil, sin cambiar su contenido: `export function ContenidoImei`, `export function ListaRecomendados`, `export const MENSAJE_CORTO`, y sacar a una función el cálculo del rojo de `CeldaImei`:

```ts
/** El texto en rojo de una fila (fallo al guardar o lectura no válida) y su explicación larga; sin nada de eso, `null`. */
export function textosRojo(fallo?: FalloImei, noValido?: NoValido): { rojo: string | null; titulo: string | null } {
  const textoFallo = fallo ? (fallo.duplicado ? fallo.mensaje : fallo.imei ? `No se guardó …${fallo.imei.slice(-4)} · pulsa para reintentar` : 'No se quitó el IMEI · pulsa para reintentar') : null
  const textosNoValido = noValido ? textoNoValido(noValido) : null
  return { rojo: textoFallo ?? textosNoValido?.corto ?? null, titulo: textoFallo ?? (textosNoValido ? `${textosNoValido.largo} Pulsa para revisarlo.` : null) }
}
```

y en `CeldaImei` sustituir las cuatro líneas `textoFallo`/`textosNoValido`/`rojo`/`tituloRojo` por:

```ts
  const { rojo, titulo: tituloRojo } = textosRojo(fallo, noValido)
```

4. En `ListaRecomendados`, para el móvil (clases solo `max-md:`): en el `button` de cada recomendado, añadir al final del `className` `max-md:min-h-11 max-md:grid-cols-[minmax(0,1fr)_auto] max-md:gap-x-2 max-md:gap-y-0.5 max-md:text-[13px]`.

- [ ] **Step 9: Pruebas** — Run:

```bash
npx vitest run src/modules/telefonos/pedidos --testTimeout=60000 --maxWorkers=3
npx tsc -b && npx eslint src/modules/telefonos/pedidos
```

Expected: todo PASS salvo el fallo conocido de `PedidosFiltros`; `useCampoImei.test.tsx` 4/4; `TablaFilas.celda`, `TablaFilas.salto`, `TablaFilas.abierta`, `PedidosPanel`, `PedidosCancelar`, `PedidosValidar` **sin tocar** y en verde. tsc y eslint limpios (7 avisos en todo el proyecto).

- [ ] **Step 10: Visual** — la prueba visual de escritorio (Global Constraints) → **87 passed**.

- [ ] **Step 11: Commit**

```bash
git add src/modules/telefonos/pedidos/useCampoImei.ts src/modules/telefonos/pedidos/useCampoImei.test.tsx src/modules/telefonos/pedidos/CeldaImei.tsx src/modules/telefonos/pedidos/filas.ts src/modules/telefonos/pedidos/filas.test.ts src/modules/telefonos/pedidos/TablaFilas.tsx
git commit -m "refactor(pedidos): la lógica del campo del IMEI en useCampoImei y siguienteSinImei, para compartirlas con el móvil"
```

---

### Task 3: Piezas del panel y de los filtros, y retoques `max-md:`

Refactorización sin cambio en el escritorio: el panel de la fila y los filtros de las cabeceras se parten en piezas que usará el móvil; los botones y campos que también saldrán en el móvil reciben sus medidas con `max-md:`.

**Files:**
- Modify: `src/modules/telefonos/pedidos/PanelFila.tsx`
- Modify: `src/modules/telefonos/pedidos/FiltroColumna.tsx`
- Modify: `src/modules/telefonos/pedidos/FiltroFechas.tsx`, `EditorMarca.tsx`, `CancelarMovil.tsx`, `BotonValidarSku.tsx`, `PrevisualizarEtiqueta.tsx`, `AyudaPedidos.tsx`, `DescargarBuscar.tsx`, `PildoraFuentes.tsx`, `PildoraAsociacion.tsx`

**Interfaces:**
- Produces (Tasks 4-6):
  - `PanelFila.tsx`: `export const Titulo`, `export function DatosDelPedido({ fila })`, `export function AccionesFila({ fila })`, `export function DatosDelMovil({ fila })`, `export function Historial({ fila, sinTope })`.
  - `FiltroColumna.tsx`: `export function CuerpoFiltroColumna(p: PropsValores)`, `export function CuerpoFiltroTienda(p: PropsTienda)`, `export function CuerpoFiltroEnviado(p: PropsEnviado)`, `export function CuerpoFiltroImei(p: PropsImei)` y los tipos `PropsValores`, `PropsTienda`, `PropsEnviado`, `PropsImei` exportados. Los `Filtro*` de siempre = `Marco` + su cuerpo.

- [ ] **Step 1: `PanelFila` en piezas** — en `PanelFila.tsx`:

1. `const Titulo` → `export const Titulo`.
2. `Historial`: exportarla y añadir `sinTope` (en el móvil la página ya desplaza):

```tsx
export function Historial({ fila, sinTope = false }: { fila: FilaVista; sinTope?: boolean }) {
```

y en su `<ul>` cambiar `className="m-0 max-h-[40vh] list-none overflow-x-hidden overflow-y-auto p-0"` por:

```tsx
className={cn('m-0 list-none overflow-x-hidden p-0', !sinTope && 'max-h-[40vh] overflow-y-auto')}
```

(En el escritorio, `cn` da las mismas clases; el orden de las clases en el atributo cambia pero el estilo es idéntico — lo confirma la prueba visual.)

3. Nuevas piezas, justo encima de `PanelFila`, con el **mismo** JSX que hoy hay dentro de `PanelFila`:

```tsx
/** «El pedido»: su título y sus datos (pedido, estado, tienda, plataforma, SKU, fechas y, si salió, el envío). */
export function DatosDelPedido({ fila: f }: { fila: FilaVista }) {
  const estado = estadoPantalla(f)
  const envio = estadoDe(f) === 'ENVIADA'
  return (
    <>
      <h3 className="mb-1.5 text-[11px] font-bold tracking-wide text-azul-gris uppercase">El pedido</h3>
      <dl className="m-0 grid grid-cols-[104px_minmax(0,1fr)] gap-x-2 gap-y-1.5 text-[12.5px]">
        {/* … las mismas líneas <Dato …> de hoy, de «Pedido» a «Seguimiento» … */}
      </dl>
    </>
  )
}

/** Lo que se puede hacer con la fila: «Falta por enviar», la marca (y «Cancelar móvil») y la etiqueta. */
export function AccionesFila({ fila: f }: { fila: FilaVista }) {
  return (
    <>
      <MarcaFalta key={`falta${f.idFila}`} fila={f} />
      {(f.editable || f.marca) && <Titulo>Marca</Titulo>}
      <SeccionMarca fila={f} />
      {f.tieneEtiqueta && <PrevisualizarEtiqueta key={f.idFila} fila={f} />}
    </>
  )
}

/** «El móvil» sin el título: el IMEI y su aviso, caja y validación (o «Sin IMEI»), y «Validar SKU». */
export function DatosDelMovil({ fila: f }: { fila: FilaVista }) {
  const estado = estadoPantalla(f)
  const motivo = lineasAviso(f).join(' · ') || null
  return (
    <>
      {/* … el mismo bloque de hoy: {f.imei ? (<dl>…</dl>) : (<p>…Sin IMEI…</p>)} … */}
      {f.imei && <BotonValidarSku key={`${f.idFila}:${f.motivoValidado}`} fila={f} />}
    </>
  )
}
```

4. `PanelFila` queda (mismo DOM y orden que hoy):

```tsx
export function PanelFila({ fila: f, onCerrar }: { fila: FilaVista; onCerrar: () => void }) {
  return (
    <section aria-label="Detalle del pedido" className="w-[min(380px,40vw)] min-w-0 shrink-0 overflow-x-hidden overflow-y-auto rounded-md border border-borde-input bg-superficie px-3.5 py-3">
      <div className="mb-2.5 flex items-center gap-2">
        <h2 className="m-0 text-[15px] font-bold text-azul-medio">Detalle del pedido</h2>
        <button type="button" onClick={onCerrar} className="ml-auto h-7 cursor-pointer rounded-md border border-borde-input bg-superficie px-2.5 text-[12px] font-semibold">Cerrar</button>
      </div>
      <DatosDelPedido fila={f} />
      <AccionesFila fila={f} />
      <Titulo>El móvil</Titulo>
      <DatosDelMovil fila={f} />
      <Titulo>Historial</Titulo>
      <Historial fila={f} />
    </section>
  )
}
```

- [ ] **Step 2: Cuerpos de los filtros** — en `FiltroColumna.tsx`:

1. `Casilla`: al `className` de su `label` añadir al final `max-md:min-h-11 max-md:text-[14px]`.
2. Exportar los tipos de props y partir cada filtro en cuerpo + marco. Por ejemplo, `FiltroColumna`:

```tsx
export type PropsValores = { columna: string; valores: string[]; seleccion: Set<string>; onChange: (s: Set<string>) => void }

/** Lo de dentro del filtro de Plataforma o SKU (lo pinta el desplegable de la cabecera y la hoja «Filtros» del móvil). */
export function CuerpoFiltroColumna({ columna, valores: recibidos, seleccion, onChange }: PropsValores) {
  const [texto, setTexto] = useState('')
  // (mismos comentarios y cálculo que hoy: ausentes, valores, vistos, activo, alternar)
  return (
    <>
      {valores.length > MAX_SIN_CAJA && (
        <input aria-label={`Buscar en ${columna}`} placeholder="Acortar la lista…" value={texto} autoComplete="off"
          onChange={(e) => setTexto(e.target.value)} className="mb-1.5 h-8 w-full rounded-md border border-borde-input px-2 text-[12px] max-md:h-11 max-md:text-base" />
      )}
      <Casilla marcada={!activo} onCambio={() => onChange(new Set())} texto="Todos" />
      <div className="max-h-64 overflow-y-auto">
        {vistos.map((v) => <Casilla key={v} marcada={seleccion.has(v)} onCambio={(m) => alternar(v, m)} texto={v} n={ausentes.includes(v) ? 0 : undefined} />)}
        {vistos.length === 0 && <p className="px-1.5 py-1 text-azul-gris">Ningún valor coincide.</p>}
      </div>
    </>
  )
}

/** El filtro de Plataforma o SKU en la cabecera: los valores que hay en lo recibido, con casillas y «Todos» (sin ninguna marcada, no filtra). */
export function FiltroColumna(p: PropsValores) {
  return <Marco columna={p.columna} activo={p.seleccion.size > 0}><CuerpoFiltroColumna {...p} /></Marco>
}
```

Igual con los otros tres (cuerpo con el contenido de hoy de dentro de `Marco`; el `Filtro*` = `<Marco columna=… activo=…><Cuerpo… {...p} /></Marco>`, con el mismo `activo` que hoy):

```tsx
export type PropsTienda = { tiendas: { valor: string; texto: string; n: number }[]; seleccion: Set<string>; onChange: (s: Set<string>) => void }
export function CuerpoFiltroTienda({ tiendas: presentes, seleccion, onChange }: PropsTienda) { /* tiendas, activo y las casillas de hoy, en un fragmento */ }
export function FiltroTienda(p: PropsTienda) {
  return <Marco columna="Plataforma" activo={p.seleccion.size > 0}><CuerpoFiltroTienda {...p} /></Marco>
}

export type PropsEnviado = { seleccion: Set<string>; onChange: (s: Set<string>) => void; recuentos: Record<string, number>; simulador?: boolean }
export function CuerpoFiltroEnviado({ seleccion, onChange, recuentos, simulador = false }: PropsEnviado) { /* las casillas de hoy, en un fragmento */ }
export function FiltroEnviado(p: PropsEnviado) {
  return <Marco columna="Enviado" activo={p.seleccion.size > 0}><CuerpoFiltroEnviado {...p} /></Marco>
}

export type PropsImei = {
  sinImei: boolean; noCuadran: boolean; onSinImei: (a: boolean) => void; onNoCuadran: (a: boolean) => void
  marcas: Set<string>; onMarcas: (s: Set<string>) => void; recuentoMarcas: Record<string, number>
  sinAsociar: boolean; onSinAsociar: (a: boolean) => void; recuentoSinAsociar: number
}
export function CuerpoFiltroImei(p: PropsImei) { /* las dos casillas y los grupos «Amazon» y «Con marca» de hoy, en un fragmento */ }
export function FiltroImei(p: PropsImei) {
  return <Marco columna="IMEI" activo={p.sinImei || p.noCuadran || p.marcas.size > 0 || p.sinAsociar}><CuerpoFiltroImei {...p} /></Marco>
}
```

- [ ] **Step 3: Medidas del móvil** (solo `max-md:`; añadir al final del `className` que se indica):

| Fichero | Elemento | Añadir |
|---|---|---|
| `FiltroFechas.tsx` | `const CLASE` (select y fechas) | `max-md:h-11 max-md:text-base` |
| `EditorMarca.tsx` | `select` «Marca» e `input` «Nota de la marca» | `max-md:h-11 max-md:text-base` |
| `CancelarMovil.tsx` | `const BOTON` | `max-md:h-11 max-md:px-4 max-md:text-[14px]` |
| `CancelarMovil.tsx` | `const BOTON_DIALOGO` | `max-md:h-11` |
| `CancelarMovil.tsx` | `input` «Nota de la cancelación» | `max-md:h-11 max-md:text-base` |
| `PanelFila.tsx` | botón de `MarcaFalta` | `max-md:h-11 max-md:px-4 max-md:text-[14px]` |
| `BotonValidarSku.tsx` | el `button` | `max-md:h-11 max-md:px-4 max-md:text-[14px]` |
| `PrevisualizarEtiqueta.tsx` | botón «Previsualizar etiqueta» y «Reintentar» | `max-md:h-11 max-md:px-4 max-md:text-[14px]` |
| `AyudaPedidos.tsx` | `PopoverTrigger` «Ayuda de Pedidos» | `max-md:size-11` |
| `DescargarBuscar.tsx` | botón «Listado» | `max-md:h-11 max-md:px-4` |
| `PildoraFuentes.tsx`, `PildoraAsociacion.tsx` | su `PopoverTrigger` | `max-md:inline-flex max-md:min-h-11 max-md:items-center` |

- [ ] **Step 4: Pruebas** — Run:

```bash
npx vitest run src/modules/telefonos/pedidos src/modules/telefonos/stock --testTimeout=60000 --maxWorkers=3
npx tsc -b && npx eslint src/modules/telefonos
```

Expected: PASS (solo el fallo conocido de `PedidosFiltros`), sin cambiar ningún test. tsc y eslint limpios.

- [ ] **Step 5: Visual** → **87 passed**.

- [ ] **Step 6: Commit**

```bash
git add src/modules/telefonos/pedidos
git commit -m "refactor(pedidos): panel de la fila y filtros de las cabeceras en piezas; medidas del móvil con max-md"
```

---

### Task 4: `HojaInferior` y la hoja «Filtros» de Pedidos

**Files:**
- Create: `src/shared/ui/HojaInferior.tsx`
- Modify: `src/modules/telefonos/stock/HojaFiltros.tsx`
- Create: `src/modules/telefonos/pedidos/HojaFiltrosPedidos.tsx`
- Create: `src/modules/telefonos/pedidos/HojaFiltrosPedidos.test.tsx`

**Interfaces:**
- Consumes: `CuerpoFiltroTienda`, `CuerpoFiltroColumna`, `CuerpoFiltroEnviado`, `CuerpoFiltroImei` y sus tipos (Task 3); `FiltroFechas`.
- Produces: `HojaInferior({ abierta, onCerrar, titulo, children, pie })`; `HojaFiltrosPedidos(p: PropsHojaFiltrosPedidos)` y el tipo `PropsHojaFiltrosPedidos` (Task 5).

- [ ] **Step 1: `HojaInferior`** — crear `src/shared/ui/HojaInferior.tsx` con el marco que hoy tiene la hoja de Stock (mismas clases):

```tsx
import type { ReactNode } from 'react'
import { Dialog as DialogPrimitive } from 'radix-ui'

type Props = { abierta: boolean; onCerrar: () => void; titulo: string; children: ReactNode; pie?: ReactNode }

/** Hoja que sube desde abajo con título, cuerpo que desplaza y pie fijo (móvil): el marco de las hojas «Filtros» de Stock (1.15.0) y de
 *  Pedidos. Es un `Dialog` de Radix, como `HojaAcciones`: el resto queda inerte y su fondo lleva `data-slot="dialog-overlay"`. Un
 *  `DialogPrimitive.Close` dentro del pie la cierra. */
export function HojaInferior({ abierta, onCerrar, titulo, children, pie }: Props) {
  return (
    <DialogPrimitive.Root open={abierta} onOpenChange={(v) => { if (!v) onCerrar() }}>
      <DialogPrimitive.Portal>
        <DialogPrimitive.Overlay data-slot="dialog-overlay" className="fixed inset-0 z-50 bg-black/45" />
        <DialogPrimitive.Content aria-describedby={undefined}
          className="fixed inset-x-0 bottom-0 z-50 flex max-h-[85dvh] flex-col rounded-t-2xl bg-superficie shadow-lg">
          <div aria-hidden className="mx-auto mt-2 mb-1 h-1.5 w-10 shrink-0 rounded-full bg-pill-borde" />
          <DialogPrimitive.Title className="shrink-0 border-b border-pill-bg px-[18px] pt-1 pb-2.5 text-[15px] font-bold text-azul-noche">{titulo}</DialogPrimitive.Title>
          <div className="min-h-0 flex-1 overflow-y-auto px-[18px] py-3">{children}</div>
          {pie && <div className="flex shrink-0 gap-2 border-t border-pill-bg px-[18px] py-3">{pie}</div>}
        </DialogPrimitive.Content>
      </DialogPrimitive.Portal>
    </DialogPrimitive.Root>
  )
}
```

- [ ] **Step 2: Stock la usa** — en `src/modules/telefonos/stock/HojaFiltros.tsx`, sustituir el `return (<DialogPrimitive.Root …>…</DialogPrimitive.Root>)` por `HojaInferior` con el mismo contenido: `titulo="Filtros"`, `children` = lo que hoy va dentro del `div` que desplaza (sección «Mostrar», las secciones de chips y «Ordenar por»), `pie` = los dos botones de hoy («Quitar filtros» y el `DialogPrimitive.Close` «Ver N móviles»). Importar `HojaInferior` de `@/shared/ui/HojaInferior`; `DialogPrimitive` sigue importado para el `Close`.

Run: `npx vitest run src/modules/telefonos/stock --testTimeout=60000 --maxWorkers=3` → PASS sin tocar tests (`HojaFiltros.test.tsx`, `StockTelefonosPage.movil.test.tsx`).

- [ ] **Step 3: Test de la hoja de Pedidos** — crear `src/modules/telefonos/pedidos/HojaFiltrosPedidos.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { HojaFiltrosPedidos, type PropsHojaFiltrosPedidos } from './HojaFiltrosPedidos'

const props = (p: Partial<PropsHojaFiltrosPedidos> = {}): PropsHojaFiltrosPedidos => ({
  abierta: true, onCerrar: vi.fn(),
  fechas: { periodo: 'mes', rango: { desde: '', hasta: '' }, onPeriodo: vi.fn(), onRango: vi.fn(), atenuado: false },
  vista: null,
  tienda: { tiendas: [{ valor: 'AMAZON', texto: 'Amazon', n: 3 }], seleccion: new Set(), onChange: vi.fn() },
  sku: { columna: 'SKU', valores: ['i13128AzulA', 'i14128NegroA'], seleccion: new Set(), onChange: vi.fn() },
  enviado: { seleccion: new Set(), onChange: vi.fn(), recuentos: { PENDIENTE: 4 } },
  imei: { sinImei: false, noCuadran: false, onSinImei: vi.fn(), onNoCuadran: vi.fn(), marcas: new Set(), onMarcas: vi.fn(), recuentoMarcas: {}, sinAsociar: false, onSinAsociar: vi.fn(), recuentoSinAsociar: 0 },
  orden: { valor: null, onCambiar: vi.fn(), textos: { asc: 'antiguo → nuevo', desc: 'nuevo → antiguo' } },
  yaNoEsta: null,
  activos: 0, onQuitar: vi.fn(), nFilas: 8,
  ...p,
})

describe('HojaFiltrosPedidos', () => {
  it('reúne periodo, plataforma, SKU, Enviado, IMEI y orden; «Ver 8 filas» cierra', async () => {
    const p = props()
    render(<HojaFiltrosPedidos {...p} />)
    const hoja = screen.getByRole('dialog', { name: 'Filtros' })
    for (const s of ['Periodo', 'Plataforma', 'SKU', 'Enviado', 'IMEI', 'Ordenar el SKU']) expect(within(hoja).getByRole('region', { name: s })).toBeInTheDocument()
    await userEvent.click(within(hoja).getByRole('button', { name: 'Ver 8 filas' }))
    expect(p.onCerrar).toHaveBeenCalled()
  })

  it('marcar una casilla llama a su filtro (Solo sin IMEI) y «Quitar filtros» va deshabilitado sin filtros', async () => {
    const p = props()
    render(<HojaFiltrosPedidos {...p} />)
    await userEvent.click(screen.getByRole('checkbox', { name: 'Solo sin IMEI' }))
    expect(p.imei.onSinImei).toHaveBeenCalledWith(true)
    expect(screen.getByRole('button', { name: 'Quitar filtros' })).toBeDisabled()
  })

  it('con vista y «ya no están» salen sus controles; el orden cambia con el desplegable', async () => {
    const p = props({ vista: { actual: 'pedidos', nSimulador: 2, onCambiar: vi.fn() }, yaNoEsta: { ver: false, n: 3, onCambiar: vi.fn() }, activos: 1 })
    render(<HojaFiltrosPedidos {...p} />)
    await userEvent.click(screen.getByRole('button', { name: 'Simulador (2)' }))
    expect(p.vista!.onCambiar).toHaveBeenCalledWith('simulador')
    await userEvent.click(screen.getByRole('switch', { name: 'Ver las que ya no están (3)' }))
    expect(p.yaNoEsta!.onCambiar).toHaveBeenCalled()
    await userEvent.selectOptions(screen.getByRole('combobox', { name: 'Ordenar el SKU' }), 'desc')
    expect(p.orden.onCambiar).toHaveBeenCalledWith('desc')
    await userEvent.click(screen.getByRole('button', { name: 'Quitar filtros' }))
    expect(p.onQuitar).toHaveBeenCalled()
  })
})
```

- [ ] **Step 4:** Run: `npx vitest run src/modules/telefonos/pedidos/HojaFiltrosPedidos.test.tsx` → FAIL (no existe).

- [ ] **Step 5: La hoja** — crear `src/modules/telefonos/pedidos/HojaFiltrosPedidos.tsx`:

```tsx
import type { ReactNode } from 'react'
import { Dialog as DialogPrimitive } from 'radix-ui'
import { cn } from '@/shared/lib/utils'
import { HojaInferior } from '@/shared/ui/HojaInferior'
import { CuerpoFiltroColumna, CuerpoFiltroEnviado, CuerpoFiltroImei, CuerpoFiltroTienda, type PropsEnviado, type PropsImei, type PropsTienda, type PropsValores } from './FiltroColumna'
import { FiltroFechas } from './FiltroFechas'
import type { OrdenSku, Periodo } from './filas'

export type PropsHojaFiltrosPedidos = {
  abierta: boolean; onCerrar: () => void
  fechas: { periodo: Periodo; rango: { desde: string; hasta: string }; onPeriodo: (p: Periodo) => void; onRango: (r: { desde: string; hasta: string }) => void; atenuado: boolean }
  /** El selector Pedidos / Simulador; `null` si hoy no sale (sin líneas del Simulador). */
  vista: { actual: 'pedidos' | 'simulador'; nSimulador?: number; onCambiar: (v: 'pedidos' | 'simulador') => void } | null
  tienda: PropsTienda; sku: PropsValores; enviado: PropsEnviado; imei: PropsImei
  orden: { valor: OrdenSku; onCambiar: (o: OrdenSku) => void; textos: { asc: string; desc: string } }
  /** «Ver las que ya no están (n)»; `null` si hoy no sale. */
  yaNoEsta: { ver: boolean; n: number; onCambiar: () => void } | null
  /** Cuántos filtros hay puestos (para habilitar «Quitar filtros»). */
  activos: number; onQuitar: () => void
  /** Las filas que se ven con lo puesto. */
  nFilas: number
}

const TITULO = 'mb-1.5 text-[12px] font-bold tracking-wide text-azul-gris uppercase'

function Seccion({ titulo, children }: { titulo: string; children: ReactNode }) {
  return <section aria-label={titulo} className="mb-4"><h3 className={TITULO}>{titulo}</h3>{children}</section>
}

/** La hoja «Filtros» de Pedidos en el móvil (spec 2026-12-19): lo que en el escritorio está en la barra y en las cabeceras, con los
 *  mismos datos (`estadoPedidos`) y los mismos cuerpos de filtro. Se aplica al tocar; «Ver N filas» cierra. */
export function HojaFiltrosPedidos({ abierta, onCerrar, fechas, vista, tienda, sku, enviado, imei, orden, yaNoEsta, activos, onQuitar, nFilas }: PropsHojaFiltrosPedidos) {
  return (
    <HojaInferior abierta={abierta} onCerrar={onCerrar} titulo="Filtros" pie={(
      <>
        <button type="button" disabled={activos === 0} onClick={onQuitar}
          className="h-11 flex-1 cursor-pointer rounded-lg border border-borde-input bg-superficie text-[14px] font-semibold text-azul-medio disabled:cursor-not-allowed disabled:opacity-40">
          Quitar filtros
        </button>
        <DialogPrimitive.Close className="h-11 flex-[2] cursor-pointer rounded-lg bg-azul-noche text-[14px] font-bold text-superficie">
          {`Ver ${nFilas} ${nFilas === 1 ? 'fila' : 'filas'}`}
        </DialogPrimitive.Close>
      </>
    )}>
      <Seccion titulo="Periodo"><FiltroFechas {...fechas} /></Seccion>
      {vista && (
        <Seccion titulo="Vista">
          <div role="group" aria-label="Vista" className="flex overflow-hidden rounded-lg border border-borde-input">
            {([['pedidos', 'Pedidos'], ['simulador', 'Simulador']] as const).map(([v, texto]) => (
              <button key={v} type="button" aria-pressed={vista.actual === v} onClick={() => vista.onCambiar(v)}
                className={cn('min-h-11 flex-1 cursor-pointer border-r border-borde-input text-[14px] font-semibold last:border-r-0',
                  vista.actual === v ? 'bg-azul-noche text-superficie' : 'bg-superficie text-azul-medio')}>
                {v === 'simulador' && vista.nSimulador !== undefined ? `${texto} (${vista.nSimulador})` : texto}
              </button>
            ))}
          </div>
        </Seccion>
      )}
      <Seccion titulo="Plataforma"><CuerpoFiltroTienda {...tienda} /></Seccion>
      <Seccion titulo="SKU"><CuerpoFiltroColumna {...sku} /></Seccion>
      <Seccion titulo="Enviado"><CuerpoFiltroEnviado {...enviado} /></Seccion>
      <Seccion titulo="IMEI"><CuerpoFiltroImei {...imei} /></Seccion>
      <Seccion titulo="Ordenar el SKU">
        <select aria-label="Ordenar el SKU" value={orden.valor ?? ''} onChange={(e) => orden.onCambiar((e.target.value || null) as OrdenSku)}
          className="h-11 w-full rounded-md border border-borde-input bg-superficie px-2.5 text-base text-azul-medio">
          <option value="">Por fecha (el de siempre)</option>
          <option value="asc">{`Por ${orden.textos.asc}`}</option>
          <option value="desc">{`Por ${orden.textos.desc}`}</option>
        </select>
      </Seccion>
      {yaNoEsta && (
        <button type="button" role="switch" aria-checked={yaNoEsta.ver} onClick={yaNoEsta.onCambiar}
          className="flex min-h-11 w-full cursor-pointer items-center gap-2 text-[14px] font-bold text-azul-medio">
          <span className={cn('relative h-[18px] w-[34px] shrink-0 rounded-full transition-colors', yaNoEsta.ver ? 'bg-verde-ok' : 'bg-pill-borde')}>
            <span className={cn('absolute top-[2px] h-[14px] w-[14px] rounded-full bg-superficie transition-[left]', yaNoEsta.ver ? 'left-[18px]' : 'left-[2px]')} />
          </span>
          {`Ver las que ya no están (${yaNoEsta.n})`}
        </button>
      )}
    </HojaInferior>
  )
}
```

- [ ] **Step 6:** Run: `npx vitest run src/modules/telefonos/pedidos/HojaFiltrosPedidos.test.tsx src/modules/telefonos/stock --testTimeout=60000 --maxWorkers=3` → PASS. `npx tsc -b && npx eslint src` limpios.

- [ ] **Step 7: Visual** → **87 passed**.

- [ ] **Step 8: Commit**

```bash
git add src/shared/ui/HojaInferior.tsx src/modules/telefonos/stock/HojaFiltros.tsx src/modules/telefonos/pedidos/HojaFiltrosPedidos.tsx src/modules/telefonos/pedidos/HojaFiltrosPedidos.test.tsx
git commit -m "feat(movil): hoja «Filtros» de Pedidos sobre un marco común (HojaInferior) que también usa Stock"
```

---

### Task 5: La lista del móvil (tarjetas, cabecera, contadores, hoja)

**Files:**
- Create: `src/modules/telefonos/pedidos/TarjetaPedido.tsx` (+ `TarjetaPedido.test.tsx`)
- Create: `src/modules/telefonos/pedidos/ListaPedidosMovil.tsx`
- Create: `src/modules/telefonos/pedidos/PedidosMovil.tsx`
- Modify: `src/modules/telefonos/pedidos/PedidosPage.tsx`
- Create: `src/modules/telefonos/pedidos/PedidosPage.movil.test.tsx`

**Interfaces:**
- Consumes: `ContenidoImei`, `textosRojo` (Task 2); `EtiquetaEstado`, `UMBRAL_VENTANA` no (el móvil tiene su umbral); `HojaFiltrosPedidos` (Task 4).
- Produces:
  - `TarjetaPedido({ fila, numero, hoy, aqui, fallo, noValido, onAbrir })`.
  - `PedidosMovil({ d }: { d: DatosPedidosMovil })` y `type DatosPedidosMovil` (abajo). En esta tarea el detalle (`?fila=`) pinta un marcador que la Task 6 sustituye por `DetallePedidoMovil`.
  - En `PedidosMovil.tsx`: `export const UMBRAL_TARJETAS = 200`.

- [ ] **Step 1: Test de la tarjeta** — crear `src/modules/telefonos/pedidos/TarjetaPedido.test.tsx`:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { fila } from '../test/fabrica'
import { TarjetaPedido } from './TarjetaPedido'

const HOY = '2026-11-23'

describe('TarjetaPedido', () => {
  it('enseña pedido con n/m, plataforma, estado, SKU y «Sin IMEI»; tocarla abre la fila', async () => {
    const onAbrir = vi.fn()
    render(<TarjetaPedido fila={fila({ idFila: 4, pedido: 'W-4', plataforma: 'Web', sku: 'i13128AzulA' })} numero="1/2" hoy={HOY} aqui={false} onAbrir={onAbrir} />)
    const t = screen.getByRole('article', { name: 'Pedido W-4 1/2' })
    expect(within(t).getByText('i13128AzulA')).toBeInTheDocument()
    expect(within(t).getByText('Pendiente')).toBeInTheDocument()
    expect(within(t).getByText('Sin IMEI')).toBeInTheDocument()
    await userEvent.click(within(t).getByRole('button'))
    expect(onAbrir).toHaveBeenCalledWith(4)
  })

  it('con IMEI lo enseña; con reservado, el reservado tenue; con lectura no válida, el texto en rojo', () => {
    const { rerender } = render(<TarjetaPedido fila={fila({ idFila: 1, pedido: 'W-1', imei: '350000000000014' })} hoy={HOY} aqui={false} onAbrir={vi.fn()} />)
    expect(screen.getByText('350000000000014')).toBeInTheDocument()
    rerender(<TarjetaPedido fila={fila({ idFila: 1, pedido: 'W-1', imeiReservado: '350000000000022' })} hoy={HOY} aqui={false} onAbrir={vi.fn()} />)
    expect(screen.getByText('350000000000022')).toHaveAttribute('data-reservado')
    rerender(<TarjetaPedido fila={fila({ idFila: 1, pedido: 'W-1' })} hoy={HOY} aqui={false} onAbrir={vi.fn()}
      noValido={{ imei: '350000000000015', motivo: 'luhn', imeiFila: null, en: 0 }} />)
    expect(screen.getByText('IMEI no válido · …0015')).toBeInTheDocument()
  })

  it('Amazon sin asociar se nombra así y la marca sale con su texto', () => {
    render(<TarjetaPedido fila={fila({ idFila: 2, canal: 'AMAZON', asociadaEn: null, marca: 'ESPERA_STOCK' })} hoy={HOY} aqui={false} onAbrir={vi.fn()} />)
    const t = screen.getByRole('article', { name: 'Pedido sin asociar' })
    expect(within(t).getByText('En espera de stock')).toBeInTheDocument()
  })
})
```

(Si el texto de `textoMarca('ESPERA_STOCK')` no es «En espera de stock», usar el que dé `textoMarca` — es el mismo de la tabla.)

- [ ] **Step 2:** Run: `npx vitest run src/modules/telefonos/pedidos/TarjetaPedido.test.tsx` → FAIL.

- [ ] **Step 3: La tarjeta** — crear `src/modules/telefonos/pedidos/TarjetaPedido.tsx`:

```tsx
import { memo } from 'react'
import type { FilaVista } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { diaNsys } from '@/shared/lib/telefonoNsys'
import { ContenidoImei, textosRojo } from './CeldaImei'
import { EtiquetaEstado } from './TablaFilas'
import type { FalloImei } from './estado'
import type { NoValido } from './noValidos'
import { CLASE_TONO, colorMarca, estadoPantalla, estaValidada, partesAviso, pedidoVisible, textoMarca, textoTienda, tiendaDe, tonoFila } from './filas'

type Props = {
  fila: FilaVista
  /** «1/3»: su lugar en un pedido de varios móviles (nada si es de uno). */
  numero?: string
  hoy: string
  /** «La fila en la que estás» (la última que se abrió): azul suave y raya, como en la tabla. */
  aqui: boolean
  fallo?: FalloImei
  noValido?: NoValido
  onAbrir: (idFila: number) => void
}

/** Una fila de Pedidos en el móvil (spec 2026-12-19): pedido con su n/m, tienda y fecha; el estado («Enviado») con su color; el SKU;
 *  el IMEI como en la celda (aviso, reservado tenue, «validado», caja), en rojo si falló o la lectura no era válida, o «Sin IMEI»; y
 *  la marca. Toda la tarjeta es un botón que abre el detalle. */
export const TarjetaPedido = memo(function TarjetaPedido({ fila: f, numero, hoy, aqui, fallo, noValido, onAbrir }: Props) {
  const estado = estadoPantalla(f)
  const pedido = pedidoVisible(f)
  const { rojo } = textosRojo(fallo, noValido)
  const reservado = !f.imei && !!f.imeiReservado
  const conMarca = !!f.marca && estado !== 'CANCELADO'
  const tono = tonoFila(f)
  return (
    <article aria-label={`Pedido ${pedido ?? 'sin asociar'}${numero ? ` ${numero}` : ''}`}
      className={cn('rounded-lg border border-borde-input bg-superficie', tono && CLASE_TONO[tono], aqui && 'bg-seleccion-suave shadow-[inset_4px_0_0_#2f6fe0]')}>
      <button type="button" onClick={() => onAbrir(f.idFila)} data-aqui={aqui || undefined}
        className="flex min-h-11 w-full cursor-pointer flex-col gap-1.5 px-3 py-2.5 text-left text-[13px]">
        <span className="flex w-full items-start gap-2">
          <span className="min-w-0 flex-1">
            <span className="font-bold text-azul-medio">{pedido ?? <span className="font-normal text-azul-gris italic">sin asociar</span>}</span>
            {numero && <span className="ml-1.5 text-[11px] text-azul-gris">{numero}</span>}
            <span className="block text-[11.5px] text-azul-gris">{`${textoTienda(tiendaDe(f))} · ${f.plataforma} · ${diaNsys(f.fecha)}`}</span>
          </span>
          <span className="shrink-0 text-right"><EtiquetaEstado fila={f} estado={estado} hoy={hoy} conDetalle={false} /></span>
        </span>
        <span className="font-mono text-[12.5px]">{f.sku}</span>
        <span className={cn('flex min-h-6 w-full flex-wrap items-center gap-x-2 gap-y-0.5 font-mono text-[12.5px]', rojo && 'rounded bg-[#FDE2E2] px-1.5')}>
          {!rojo && !f.imei && !reservado && f.editable
            ? <span className="rounded-md border border-dashed border-[#C8CDD5] px-2 font-sans text-[12px] font-bold text-azul-medio">Sin IMEI</span>
            : <ContenidoImei fila={f} rojo={rojo} reservado={reservado} partes={rojo ? [] : partesAviso(f)} validada={estaValidada(f)} />}
        </span>
        {conMarca && (
          <span className={cn('self-start rounded-lg px-2 py-px font-sans text-[11px] font-bold', colorMarca(f.marca!))}>
            {textoMarca(f.marca!)}{f.marcaNota && <span className="font-normal">{` · ${f.marcaNota}`}</span>}
          </span>
        )}
      </button>
    </article>
  )
})
```

(Si `textoTienda(tiendaDe(f))` y `f.plataforma` dicen lo mismo, enseñar solo uno: `textoTienda(tiendaDe(f)) === f.plataforma ? f.plataforma : \`${…} · ${…}\``.)

Run: `npx vitest run src/modules/telefonos/pedidos/TarjetaPedido.test.tsx` → PASS.

- [ ] **Step 4: La lista** — crear `src/modules/telefonos/pedidos/ListaPedidosMovil.tsx`:

```tsx
import { useLayoutEffect, useRef } from 'react'
import { observeElementRect, useVirtualizer } from '@tanstack/react-virtual'
import type { FilaVista } from '@/shared/api/client'
import { useStore } from '@/shared/lib/store'
import { estadoPedidos } from './estado'
import { TarjetaPedido } from './TarjetaPedido'

/** Con más tarjetas que estas, se pintan solo las que se ven (más un margen). Por debajo, todas (y el buscador del navegador las ve). */
export const UMBRAL_TARJETAS = 200
/** Alto estimado de una tarjeta mientras no se mide, y tarjetas de margen. Sin maquetación (jsdom), el contenedor mide 0: con el
 *  rectángulo de reserva se pinta un puñado, no ninguna (como `TablaFilas`). */
const ALTO_TARJETA = 120
const MARGEN = 6
const RECT_DE_RESERVA = { width: 390, height: 700 }

type Props = { filas: FilaVista[]; numeros: Map<number, string>; hoy: string; onAbrir: (idFila: number) => void }

/** Las tarjetas de Pedidos en el móvil, en el orden de la tabla. Como la tabla, empieza al final (lo más reciente); al volver del
 *  detalle, en la tarjeta de «la fila en la que estás». */
export function ListaPedidosMovil({ filas, numeros, hoy, onAbrir }: Props) {
  const [{ filaAqui, fallosImei, noValidos }] = useStore(estadoPedidos)
  const contenedor = useRef<HTMLDivElement>(null)
  const ventana = filas.length > UMBRAL_TARJETAS
  const virtualizador = useVirtualizer({
    count: ventana ? filas.length : 0,
    getScrollElement: () => contenedor.current,
    estimateSize: () => ALTO_TARJETA,
    overscan: MARGEN,
    enabled: ventana,
    getItemKey: (i) => filas[i]?.idFila ?? i,
    initialRect: RECT_DE_RESERVA,
    observeElementRect: (v, cb) => observeElementRect(v, (r) => cb(r.height > 0 ? r : RECT_DE_RESERVA)),
  })
  // Una vez al montar: a «la fila en la que estás» si se ve, si no al final.
  const colocada = useRef(false)
  useLayoutEffect(() => {
    if (colocada.current || filas.length === 0) return
    colocada.current = true
    const i = filaAqui === null ? -1 : filas.findIndex((f) => f.idFila === filaAqui)
    const c = contenedor.current
    if (ventana) { virtualizador.scrollToIndex(i >= 0 ? i : filas.length - 1, { align: i >= 0 ? 'center' : 'end' }); return }
    if (!c) return
    const destino = i >= 0 ? c.querySelector<HTMLElement>(`[data-id-fila="${filas[i].idFila}"]`) : null
    if (destino) destino.scrollIntoView({ block: 'center' })
    else c.scrollTop = c.scrollHeight
  }, [filas, filaAqui, ventana, virtualizador])

  const tarjeta = (f: FilaVista) => (
    <TarjetaPedido fila={f} numero={numeros.get(f.idFila)} hoy={hoy} aqui={filaAqui === f.idFila}
      fallo={fallosImei[f.idFila]} noValido={noValidos[f.idFila]} onAbrir={onAbrir} />
  )
  return (
    <div ref={contenedor} role="region" aria-label="Lista de pedidos" className="min-h-0 flex-1 overflow-y-auto px-3 py-2 [overflow-anchor:none]">
      {ventana ? (
        <div className="relative w-full" style={{ height: virtualizador.getTotalSize() }}>
          {virtualizador.getVirtualItems().map((it) => {
            const f = filas[it.index]
            return (
              <div key={it.key} data-index={it.index} data-id-fila={f.idFila} ref={virtualizador.measureElement}
                className="absolute inset-x-0 pb-2" style={{ transform: `translateY(${it.start}px)` }}>{tarjeta(f)}</div>
            )
          })}
        </div>
      ) : (
        <div className="flex flex-col gap-2">
          {filas.map((f) => <div key={f.idFila} data-id-fila={f.idFila}>{tarjeta(f)}</div>)}
        </div>
      )}
    </div>
  )
}
```

(`scrollIntoView` no existe en jsdom: si un test de la Task 5/6 falla por eso, en el test poner `Element.prototype.scrollIntoView = vi.fn()` en un `beforeEach`, como hace `ImeiDetallePage.movil.test.tsx`.)

- [ ] **Step 5: `PedidosMovil`** — crear `src/modules/telefonos/pedidos/PedidosMovil.tsx`:

```tsx
import { useState } from 'react'
import { useLocation, useNavigate, useSearchParams } from 'react-router'
import type { FilaVista } from '@/shared/api/client'
import { cn } from '@/shared/lib/utils'
import { estadoPedidos } from './estado'
import { AyudaPedidos } from './AyudaPedidos'
import { DescargarBuscar } from './DescargarBuscar'
import { PildoraAsociacion } from './PildoraAsociacion'
import { PildoraFuentes } from './PildoraFuentes'
import { HojaFiltrosPedidos, type PropsHojaFiltrosPedidos } from './HojaFiltrosPedidos'
import { ListaPedidosMovil } from './ListaPedidosMovil'
import type { Contador } from './filas'

export type DatosPedidosMovil = {
  hoy: string
  /** Las filas que se ven, ya con filtros, vista fija y orden: las de la tabla. */
  vistas: FilaVista[]
  /** Todas las recibidas (el detalle busca aquí su fila, como el panel). */
  recibidas: FilaVista[]
  numeros: Map<number, string>
  /** `vacio`: no hay filas en el periodo o la búsqueda (con su texto); `listo`: hay (aunque los filtros dejen 0). */
  estado: 'cargando' | 'error' | 'vacio' | 'listo'
  textoVacio: string
  buscar: string; onBuscar: (texto: string) => void
  avisoBusqueda: string | null
  buscandoAun: boolean
  contadores: { id: Contador; texto: string; ayuda: string }[]
  contadorPuesto: Contador | null
  onContador: (id: Contador) => void
  /** Los filtros puestos como etiquetas (con «Pendientes fuera del periodo» la primera, si está). */
  etiquetas: { clave: string; texto: string; onQuitar: () => void }[]
  avisoFuera: string | null; onVerFuera: () => void
  avisoImei: string | null; onCerrarAvisoImei: () => void
  hoja: Omit<PropsHojaFiltrosPedidos, 'abierta' | 'onCerrar' | 'nFilas'>
}

const CHIP = 'inline-flex items-center gap-1 rounded-md border border-[#9db8e8] bg-seleccion-suave py-px pr-1 pl-2 text-[12px] font-bold text-[#1d3a78]'

/** Pedidos en el móvil (spec 2026-12-19): cabecera (título, «Filtros (n)», buscador, contadores, etiquetas y avisos) y la lista de
 *  tarjetas; con `?fila=<id>` en la URL, el detalle de esa fila a pantalla completa (así el gesto de atrás vuelve a la lista). Los
 *  datos llegan ya calculados de `PedidosPage`: aquí no hay ninguna regla de Pedidos. */
export function PedidosMovil({ d }: { d: DatosPedidosMovil }) {
  const [hoja, setHoja] = useState(false)
  const [params] = useSearchParams()
  const navigate = useNavigate()
  const idDetalle = Number(params.get('fila')) || null
  const abrir = (id: number) => {
    estadoPedidos.set((s) => (s.filaAqui === id ? s : { ...s, filaAqui: id }))
    navigate({ search: `?fila=${id}` }, { state: { desdeLista: true } })
  }
  if (idDetalle !== null) return <DetalleProvisional idFila={idDetalle} />
  return (
    <div className="flex h-[calc(100dvh-var(--spacing-navbar))] flex-col">
      <div className="shrink-0 border-b border-borde-input bg-fondo-vista px-3 pt-3 pb-2">
        <div className="flex items-center gap-2">
          <h1 className="text-xl font-bold text-azul-medio">Pedidos</h1>
          <AyudaPedidos />
          <button type="button" onClick={() => setHoja(true)}
            className="ml-auto min-h-11 cursor-pointer rounded-lg border border-borde-input bg-superficie px-4 text-[14px] font-semibold text-azul-medio">
            {d.hoja.activos > 0 ? `Filtros (${d.hoja.activos})` : 'Filtros'}
          </button>
        </div>
        <div className="mt-1.5 flex flex-wrap items-center gap-2"><DescargarBuscar /><PildoraAsociacion /><PildoraFuentes /></div>
        <input aria-label="Buscar en todo el historial" placeholder="Buscar en todo el historial…" autoComplete="off" value={d.buscar}
          onChange={(e) => d.onBuscar(e.target.value)}
          className="mt-2 h-11 w-full rounded-md border border-borde-input bg-superficie px-3 text-base outline-none" />
        {d.estado === 'listo' && (
          <div role="group" aria-label="Contadores" className="-mx-3 mt-2 flex gap-1.5 overflow-x-auto px-3 pb-1">
            {d.contadores.map((c) => (
              <button key={c.id} type="button" title={c.ayuda} aria-pressed={d.contadorPuesto === c.id} onClick={() => d.onContador(c.id)}
                className={cn('min-h-11 shrink-0 cursor-pointer rounded-xl border px-3 text-[13px] font-bold whitespace-nowrap',
                  d.contadorPuesto === c.id ? 'border-azul-noche bg-azul-noche text-superficie' : 'border-borde-input bg-badge-neutro-bg text-azul-gris')}>{c.texto}</button>
            ))}
          </div>
        )}
        {d.etiquetas.length > 0 && (
          <div className="mt-1.5 flex flex-wrap gap-1.5">
            {d.etiquetas.map((t) => (
              <span key={t.clave} className={CHIP}>
                {t.texto}
                <button type="button" aria-label={`Quitar filtro ${t.texto}`} onClick={t.onQuitar} className="min-h-8 min-w-8 cursor-pointer text-[14px] leading-none font-bold">✕</button>
              </span>
            ))}
          </div>
        )}
        {d.avisoFuera && (
          <div role="status" aria-label="Pendientes fuera del periodo" className="mt-2 flex items-center gap-2 rounded-md border border-[#f0d58a] bg-[#fff8e1] px-3 py-1.5 text-[13px] text-[#6b4e00]">
            <span className="min-w-0 flex-1">⚠ {d.avisoFuera}</span>
            <button type="button" onClick={d.onVerFuera} className="min-h-11 shrink-0 cursor-pointer rounded-md border border-[#d9b44a] bg-superficie px-3 text-[13px] font-bold">Ver</button>
          </div>
        )}
        {d.avisoImei && (
          <div role="alert" className="mt-2 flex items-start gap-2 rounded-md border border-[#e0a0a0] bg-[#FDE2E2] px-3 py-2 text-[13px] font-bold text-texto-error">
            <span className="min-w-0 flex-1 [overflow-wrap:anywhere]">{d.avisoImei}</span>
            <button type="button" aria-label="Cerrar el aviso" onClick={d.onCerrarAvisoImei} className="min-h-8 min-w-8 cursor-pointer text-[15px] leading-none">✕</button>
          </div>
        )}
        {d.avisoBusqueda && <p role="status" className="mt-2 text-[12px] font-bold text-form-agotado-text">{d.avisoBusqueda}</p>}
        {d.buscandoAun && <p role="status" className="mt-2 text-[12px] text-azul-gris">Buscando…</p>}
      </div>
      {d.estado === 'cargando' && <p className="p-4 text-[13px] text-azul-gris">Cargando…</p>}
      {d.estado === 'error' && <p className="p-4 text-[13px] text-azul-gris">No se pudieron cargar los pedidos.</p>}
      {d.estado === 'vacio' && <p className="p-4 text-[13px] text-azul-gris">{d.textoVacio}</p>}
      {d.estado === 'listo' && (d.vistas.length === 0
        ? <p className="p-4 text-[13px] text-azul-gris">Ningún pedido cumple los filtros. Pulsa «Quitar filtros» para verlos todos.</p>
        : <ListaPedidosMovil filas={d.vistas} numeros={d.numeros} hoy={d.hoy} onAbrir={abrir} />)}
      <HojaFiltrosPedidos {...d.hoja} abierta={hoja} onCerrar={() => setHoja(false)} nFilas={d.vistas.length} />
    </div>
  )
}

/** Hasta la Task 6: el detalle de la fila. */
function DetalleProvisional({ idFila }: { idFila: number }) {
  const navigate = useNavigate()
  const location = useLocation()
  return <button type="button" onClick={() => (location.state?.desdeLista ? navigate(-1) : navigate({ search: '' }, { replace: true }))}>{`← Pedidos (${idFila})`}</button>
}
```

- [ ] **Step 6: `PedidosPage` pinta el móvil** — en `PedidosPage.tsx`:

1. Imports: `import { useEsMovil } from '@/shared/lib/movil'`, `import { PedidosMovil, type DatosPedidosMovil } from './PedidosMovil'` y los tipos `type PropsEnviado, type PropsImei, type PropsTienda, type PropsValores` de `./FiltroColumna`.

2. Justo después de `const etiquetas = useMemo(…)`, las props de los filtros, una vez para las cabeceras y la hoja:

```ts
  const propsTienda: PropsTienda = { tiendas, seleccion: filtros.plataformas, onChange: (plataformas) => setE((s) => ({ ...s, plataformas })) }
  const propsSku: PropsValores = { columna: 'SKU', valores: skus, seleccion: filtros.skus, onChange: (skus) => setE((s) => ({ ...s, skus })) }
  const propsEnviado: PropsEnviado = { simulador: e.vista === 'simulador', recuentos: estados, seleccion: filtros.enviado, onChange: (enviado) => setE((s) => ({ ...s, enviado })) }
  const propsImei: PropsImei = {
    sinImei: filtros.soloSinImei, noCuadran: filtros.noCuadran, onSinImei: (soloSinImei) => poner({ soloSinImei }), onNoCuadran: (noCuadran) => poner({ noCuadran }),
    marcas: filtros.marcas, onMarcas: (marcas) => poner({ marcas }), recuentoMarcas: conMarca,
    sinAsociar: filtros.sinAsociar, onSinAsociar: (sinAsociar) => poner({ sinAsociar }), recuentoSinAsociar: nSinAsociar,
  }
```

(`poner` se define más abajo hoy: subir su línea `const poner = …` encima de estas props.)

3. En el JSX del escritorio, los cuatro filtros pasan a: `Plataforma: <FiltroTienda {...propsTienda} />`, `SKU: <FiltroColumna {...propsSku} />`, `Enviado: <FiltroEnviado {...propsEnviado} />`, `IMEI: <FiltroImei {...propsImei} />` (mismas props que hoy, mismo resultado).

4. Los cambios de vista y de periodo que hoy están en el JSX pasan a funciones (el JSX del escritorio las usa igual):

```ts
  const cambiarVista = (v: 'pedidos' | 'simulador') => { setE((s) => ({ ...s, vista: v, filaElegida: null, filaAqui: null })); setPulsoVista((n) => n + 1) }
  const cambiarPeriodo = (p: Periodo) => setE((s) => ({ ...s, periodo: p, verFuera: false, rango: p === 'rango' && !rangoValido(s.rango) ? rangoDe(s.periodo, new Date(), s.rango) : s.rango }))
  const cambiarRango = (rango: { desde: string; hasta: string }) => setE((s) => ({ ...s, rango, verFuera: false }))
  const pulsarContador = (id: Contador) => { setE((s) => ({ ...s, ...filtrosDeContador(id) })); setPulsoVista((n) => n + 1) }
```

(importar `type Periodo` de `./filas`; en el JSX: `onClick={() => cambiarVista(v)}`, `onPeriodo={cambiarPeriodo}` — conservando su comentario —, `onRango={cambiarRango}`, `onClick={() => pulsarContador(c.id)}`.)

5. Después de `CONTADORES` y antes del `return` del escritorio:

```ts
  const movil = useEsMovil()
  if (movil) {
    const d: DatosPedidosMovil = {
      hoy, vistas, recibidas, numeros,
      estado: lista.isPending ? 'cargando' : sinCargar ? 'error' : lista.data && filas.length === 0 ? 'vacio' : 'listo',
      textoVacio: buscando ? 'Ningún pedido coincide con la búsqueda.' : viendoFuera ? 'Ya no quedan pendientes fuera del periodo.' : 'No hay pedidos en este periodo.',
      buscar: e.buscar, onBuscar: (buscar) => setE((s) => ({ ...s, buscar })),
      avisoBusqueda: buscando && e.buscar.trim().length >= MIN_BUSCAR && lista.data?.hayMas ? 'Hay más de 500 resultados: se enseñan los 500 más recientes. Afina la búsqueda.' : null,
      buscandoAun: lista.isPlaceholderData,
      contadores: CONTADORES, contadorPuesto, onContador: pulsarContador,
      etiquetas: [
        ...(viendoFuera ? [{ clave: 'fuera', texto: 'Pendientes fuera del periodo', onQuitar: () => setE((s) => ({ ...s, verFuera: false })) }] : []),
        ...etiquetas.map((t) => ({ clave: t.clave, texto: t.texto, onQuitar: () => setE((s) => t.quitar(s)) })),
      ],
      avisoFuera: aviso ? textoAvisoFuera(aviso, desde, hasta) : null, onVerFuera: () => setE((s) => ({ ...s, verFuera: true })),
      avisoImei: e.avisoImei, onCerrarAvisoImei: () => setE((s) => ({ ...s, avisoImei: null })),
      hoja: {
        fechas: { periodo: e.periodo, rango: e.rango, onPeriodo: cambiarPeriodo, onRango: cambiarRango, atenuado: buscando },
        vista: verSelector ? { actual: e.vista, nSimulador, onCambiar: cambiarVista } : null,
        tienda: propsTienda, sku: propsSku, enviado: propsEnviado, imei: propsImei,
        orden: { valor: e.ordenSku, onCambiar: (ordenSku) => setE((s) => ({ ...s, ordenSku })), textos: TEXTOS_ORDEN_SKU },
        yaNoEsta: !buscando && (nYaNoEsta > 0 || e.verYaNoEsta) ? { ver: e.verYaNoEsta, n: nYaNoEsta, onCambiar: () => setE((s) => ({ ...s, verYaNoEsta: !s.verYaNoEsta })) } : null,
        activos: etiquetas.length + (viendoFuera ? 1 : 0) + (e.buscar !== '' ? 1 : 0),
        onQuitar: quitarFiltros,
      },
    }
    return <PedidosMovil d={d} />
  }
```

**Ojo con los hooks:** `useEsMovil()` es un hook: va **antes** de cualquier `return` y fuera del `if` (como está escrito: `const movil = useEsMovil()` y luego el `if`). Todos los hooks de la página siguen llamándose en los dos casos.

- [ ] **Step 7: Test de la página en el móvil** — crear `src/modules/telefonos/pedidos/PedidosPage.movil.test.tsx`:

```tsx
import { screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { server } from '@/test/server'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { simularMovil } from '@/test/movil'
import { candidato, estadoNsys, fila, fuente } from '../test/fabrica'
import { congelarHoy } from '../test/hoy'
import { estadoPedidos } from './estado'
import { PedidosPage } from './PedidosPage'

congelarHoy()

// Pedidos en el móvil (spec 2026-12-19): tarjetas en vez de tabla, contadores, hoja «Filtros» y abrir el detalle. Datos inventados.
const FILAS = [
  fila({ idFila: 1, pedido: 'W-1', fecha: '2026-11-20', imei: '350000000000014' }),
  fila({ idFila: 2, pedido: 'W-2', fecha: '2026-11-21' }),
  fila({ idFila: 3, pedido: 'W-2', fecha: '2026-11-21', sku: 'i14128NegroA' }),
]

beforeEach(() => {
  simularMovil()
  estadoPedidos.reset()
  Element.prototype.scrollIntoView = vi.fn()
  server.use(
    http.get('*/api/pedidos/filas', () => HttpResponse.json({ filas: FILAS, hayMas: false })),
    http.get('*/api/pedidos/fuentes', () => HttpResponse.json([fuente({ fuente: 'SHIPPYPRO' })])),
    http.get('*/api/stock-telefonos/estado', () => HttpResponse.json(estadoNsys())),
    http.get('*/api/pedidos/filas/:id/recomendados', () => HttpResponse.json([candidato({ imei: '350000000000022' })])),
    http.get('*/api/pedidos/filas/:id/cambios', () => HttpResponse.json([])),
  )
})
afterEach(() => { vi.unstubAllGlobals() })

const abrir = () => renderConProviders(<PedidosPage />, { sesion: SESION_SUPER, ruta: '/telefonos/pedidos' })

describe('Pedidos en el móvil', () => {
  it('pinta tarjetas (con n/m) y no la tabla', async () => {
    abrir()
    expect(await screen.findByRole('article', { name: 'Pedido W-2 1/2' })).toBeInTheDocument()
    expect(screen.getByRole('article', { name: 'Pedido W-2 2/2' })).toBeInTheDocument()
    expect(screen.getByRole('article', { name: 'Pedido W-1' })).toBeInTheDocument()
    expect(screen.queryByRole('table')).toBeNull()
    expect(screen.queryByRole('region', { name: 'Tabla de pedidos' })).toBeNull()
  })

  it('un contador filtra como en el escritorio («2 sin IMEI»)', async () => {
    abrir()
    await userEvent.click(await screen.findByRole('button', { name: '2 sin IMEI' }))
    await waitFor(() => expect(screen.queryByRole('article', { name: 'Pedido W-1' })).toBeNull())
    expect(screen.getAllByRole('article')).toHaveLength(2)
    expect(screen.getByRole('button', { name: '2 sin IMEI' })).toHaveAttribute('aria-pressed', 'true')
  })

  it('la hoja «Filtros» filtra («Solo sin IMEI»), cuenta el filtro y deja la etiqueta con su ✕', async () => {
    abrir()
    await screen.findByRole('article', { name: 'Pedido W-1' })
    await userEvent.click(screen.getByRole('button', { name: 'Filtros' }))
    const hoja = screen.getByRole('dialog', { name: 'Filtros' })
    await userEvent.click(within(hoja).getByRole('checkbox', { name: 'Solo sin IMEI' }))
    await userEvent.click(within(hoja).getByRole('button', { name: 'Ver 2 filas' }))
    expect(screen.getByRole('button', { name: 'Filtros (1)' })).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Quitar filtro Sin IMEI' }))
    await waitFor(() => expect(screen.getAllByRole('article')).toHaveLength(3))
  })

  it('tocar una tarjeta la marca como «la fila en la que estás» y pone ?fila= en la URL', async () => {
    abrir()
    await userEvent.click(within(await screen.findByRole('article', { name: 'Pedido W-1' })).getByRole('button'))
    expect(estadoPedidos.get().filaAqui).toBe(1)
    expect(await screen.findByRole('button', { name: /← Pedidos/ })).toBeInTheDocument()
  })

  it('en el escritorio (sin matchMedia) sigue la tabla', async () => {
    vi.unstubAllGlobals()
    abrir()
    expect(await screen.findByRole('region', { name: 'Tabla de pedidos' })).toBeInTheDocument()
    expect(screen.queryByRole('article')).toBeNull()
  })
})
```

- [ ] **Step 8:** Run: `npx vitest run src/modules/telefonos/pedidos --testTimeout=60000 --maxWorkers=3` → PASS (solo el fallo conocido). `npx tsc -b && npx eslint src` limpios.

- [ ] **Step 9: Visual** → **87 passed**.

- [ ] **Step 10: Commit**

```bash
git add src/modules/telefonos/pedidos
git commit -m "feat(movil): Pedidos en tarjetas con buscador, contadores y hoja «Filtros»"
```

---

### Task 6: El detalle de la fila en el móvil y el IMEI

**Files:**
- Create: `src/modules/telefonos/pedidos/DetallePedidoMovil.tsx`
- Create: `src/modules/telefonos/pedidos/DetallePedidoMovil.test.tsx`
- Modify: `src/modules/telefonos/pedidos/PedidosMovil.tsx` (fuera `DetalleProvisional`)

**Interfaces:**
- Consumes: `useCampoImei`, `ListaRecomendados`, `textosRojo`, `MENSAJE_CORTO` (Task 2); `DatosDelPedido`, `AccionesFila`, `DatosDelMovil`, `Historial`, `Titulo` (Task 3); `siguienteSinImei` (Task 2); `DatosPedidosMovil` (Task 5).
- Produces: `DetallePedidoMovil({ fila, numero, vistas })`, `CampoImeiMovil({ fila, fallo, noValido, onGuardado })`.

- [ ] **Step 1: Test** — crear `src/modules/telefonos/pedidos/DetallePedidoMovil.test.tsx`:

```tsx
import { screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { server } from '@/test/server'
import { renderConProviders, SESION_SUPER } from '@/test/render'
import { simularMovil } from '@/test/movil'
import type { FilaVista } from '@/shared/api/client'
import { candidato, estadoNsys, fila, fuente } from '../test/fabrica'
import { congelarHoy } from '../test/hoy'
import { estadoPedidos } from './estado'
import { PedidosPage } from './PedidosPage'

congelarHoy()

// El detalle de una fila en el móvil (spec 2026-12-19): el IMEI (campo, recomendados, «Siguiente sin IMEI»), el pedido, los
// botones del panel y el historial. Datos inventados; IMEIs con la cifra de control buena.
const BUENO = '350000000000014'
let filas: FilaVista[] = []
let puts: { id: string; imei: string | null }[] = []

beforeEach(() => {
  simularMovil()
  estadoPedidos.reset()
  Element.prototype.scrollIntoView = vi.fn()
  puts = []
  filas = [
    fila({ idFila: 1, pedido: 'W-1', fecha: '2026-11-20' }),
    fila({ idFila: 2, pedido: 'W-2', fecha: '2026-11-21', imei: '350000000000022' }),
    fila({ idFila: 3, pedido: 'W-3', fecha: '2026-11-22' }),
    fila({ idFila: 4, pedido: 'W-4', fecha: '2026-11-22', canal: 'SIMULADOR', editable: false, imeiReservado: '350000000000030' }),
  ]
  server.use(
    http.get('*/api/pedidos/filas', () => HttpResponse.json({ filas, hayMas: false })),
    http.get('*/api/pedidos/fuentes', () => HttpResponse.json([fuente({ fuente: 'SHIPPYPRO' })])),
    http.get('*/api/stock-telefonos/estado', () => HttpResponse.json(estadoNsys())),
    http.get('*/api/pedidos/filas/:id/recomendados', () => HttpResponse.json([candidato({ imei: '350000000000048', caja: 'Caja 3' })])),
    http.get('*/api/pedidos/filas/:id/cambios', () => HttpResponse.json([])),
    http.put('*/api/pedidos/filas/:id/imei', async ({ params, request }) => {
      const c = await request.json() as { imei: string | null }
      puts.push({ id: String(params.id), imei: c.imei })
      const f = filas.find((x) => x.idFila === Number(params.id))!
      f.imei = c.imei
      return HttpResponse.json({ ...f })
    }),
  )
})
afterEach(() => { vi.unstubAllGlobals() })

const abrir = (id: number) => renderConProviders(<PedidosPage />, { sesion: SESION_SUPER, ruta: `/telefonos/pedidos?fila=${id}`, patron: '/telefonos/pedidos' })
const detalle = () => screen.findByRole('region', { name: 'Detalle del pedido' })

describe('Detalle de la fila en el móvil', () => {
  it('sin IMEI: campo a la vista; escribir uno bueno y «Guardar» lo guarda y ofrece «Siguiente sin IMEI →» a W-3', async () => {
    abrir(1)
    const d = await detalle()
    expect(screen.getByRole('heading', { name: /W-1/ })).toBeInTheDocument()
    await userEvent.type(within(d).getByRole('textbox', { name: 'IMEI' }), BUENO)
    await userEvent.click(within(d).getByRole('button', { name: 'Guardar' }))
    await waitFor(() => expect(puts).toEqual([{ id: '1', imei: BUENO }]))
    expect(await within(d).findByText('✓ Guardado')).toBeInTheDocument()
    await userEvent.click(within(d).getByRole('button', { name: 'Siguiente sin IMEI →' }))
    expect(await screen.findByRole('heading', { name: /W-3/ })).toBeInTheDocument()
  })

  it('la cifra de control mal: no guarda, lo dice y ofrece «Guardar igual»', async () => {
    abrir(1)
    const d = await detalle()
    await userEvent.type(within(d).getByRole('textbox', { name: 'IMEI' }), '350000000000015')
    // Sale dos veces: debajo del campo y en el aviso de arriba («Pedido W-1: …»).
    expect(await within(d).findAllByText(/IMEI no válido: 350000000000015/)).toHaveLength(2)
    expect(puts).toEqual([])
    await userEvent.click(within(d).getByRole('button', { name: 'Guardar igual' }))
    await waitFor(() => expect(puts).toEqual([{ id: '1', imei: '350000000000015' }]))
  })

  it('«Recomendados» se abre en la página y tocar uno lo guarda', async () => {
    abrir(1)
    const d = await detalle()
    await userEvent.click(within(d).getByRole('button', { name: 'Recomendados' }))
    await userEvent.click(await within(d).findByRole('button', { name: /350000000000048/ }))
    await waitFor(() => expect(puts).toEqual([{ id: '1', imei: '350000000000048' }]))
  })

  it('con IMEI: lo enseña con «Cambiar IMEI»; vaciar y «Guardar» lo quita', async () => {
    abrir(2)
    const d = await detalle()
    expect(within(d).getByText('350000000000022')).toBeInTheDocument()
    await userEvent.click(within(d).getByRole('button', { name: 'Cambiar IMEI' }))
    await userEvent.click(within(d).getByRole('button', { name: 'Guardar' }))
    await waitFor(() => expect(puts).toEqual([{ id: '2', imei: null }]))
  })

  it('fila del Simulador: sin campo, el reservado como texto; están los botones y el historial', async () => {
    abrir(4)
    const d = await detalle()
    expect(within(d).queryByRole('textbox', { name: 'IMEI' })).toBeNull()
    expect(within(d).getByText('350000000000030')).toBeInTheDocument()
    expect(within(d).getByRole('heading', { name: 'Historial' })).toBeInTheDocument()
  })

  it('el último sin IMEI: «No quedan filas sin IMEI»', async () => {
    abrir(3)
    const d = await detalle()
    await userEvent.type(within(d).getByRole('textbox', { name: 'IMEI' }), BUENO)
    await userEvent.click(within(d).getByRole('button', { name: 'Guardar' }))
    expect(await within(d).findByText('No quedan filas sin IMEI')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2:** Run: `npx vitest run src/modules/telefonos/pedidos/DetallePedidoMovil.test.tsx` → FAIL.

- [ ] **Step 3: El detalle** — crear `src/modules/telefonos/pedidos/DetallePedidoMovil.tsx`:

```tsx
import { useState } from 'react'
import { useLocation, useNavigate } from 'react-router'
import type { FilaVista } from '@/shared/api/client'
import { useStore } from '@/shared/lib/store'
import { cn } from '@/shared/lib/utils'
import { estadoPedidos, type FalloImei } from './estado'
import { textoNoValido, type NoValido } from './noValidos'
import { CIFRAS_IMEI } from './imei'
import { ListaRecomendados, MENSAJE_CORTO, textosRojo } from './CeldaImei'
import { AccionesFila, DatosDelMovil, DatosDelPedido, Historial, Titulo } from './PanelFila'
import { useCampoImei } from './useCampoImei'
import { pedidoVisible, siguienteSinImei } from './filas'

const BOTON = 'min-h-11 cursor-pointer rounded-lg border px-4 text-[14px] font-semibold disabled:cursor-default disabled:opacity-60'

/** El campo del IMEI en el móvil: las mismas reglas que la celda (`useCampoImei`), a 16 px, con «Guardar», «Guardar igual» y los
 *  recomendados dentro de la página. Tocar un recomendado lo guarda (como en el escritorio). No salta solo a la siguiente fila. */
export function CampoImeiMovil({ fila, fallo, noValido, onGuardado }: { fila: FilaVista; fallo?: FalloImei; noValido?: NoValido; onGuardado: () => void }) {
  const c = useCampoImei({ fila, fallo, noValido, onCerrar: () => {}, onGuardado })
  const { titulo: textoFallo } = textosRojo(fallo, undefined)
  return (
    <div>
      <div className={cn('flex items-center gap-2 rounded-md border px-3', c.enRojo ? 'border-[#e0a0a0] bg-[#FDE2E2]' : 'border-borde-input bg-superficie')}>
        <input aria-label="IMEI" inputMode="numeric" pattern="[0-9]*" autoComplete="off" value={c.texto} readOnly={c.guardando}
          placeholder={fila.imei ? 'Escribe otro, o vacíalo y Guardar para quitarlo' : 'Escribe o pega el IMEI'}
          onChange={(e) => c.cambiar(e.target.value)}
          onKeyDown={(e) => { if (e.key === 'Enter') { e.preventDefault(); c.enviar() } }}
          className="h-11 min-w-0 flex-1 bg-transparent font-mono text-base outline-none placeholder:font-sans placeholder:text-[14px] placeholder:text-texto-sub placeholder:italic" />
        <span aria-hidden="true" data-contador className={cn('shrink-0 font-mono text-[12px]', c.enRojo ? 'font-bold text-texto-error' : 'text-azul-gris')}>{c.texto.length}/{CIFRAS_IMEI}</span>
      </div>
      {c.corto && <p role="alert" className="mt-1 text-[13px] font-bold text-texto-error">{MENSAJE_CORTO}</p>}
      {c.lecturaMala && noValido && <p className="mt-1 text-[13px] font-bold text-texto-error">{textoNoValido(noValido).largo}</p>}
      {!c.lecturaMala && textoFallo && <p className="mt-1 text-[13px] font-bold text-texto-error">{textoFallo}</p>}
      <div className="mt-2 flex gap-2">
        <button type="button" disabled={c.guardando} onClick={c.enviar} className={cn(BOTON, 'flex-1 border-azul-noche bg-azul-noche text-superficie')}>
          {c.guardando ? 'Guardando…' : 'Guardar'}
        </button>
        {c.lecturaMala && noValido?.motivo === 'luhn' && (
          <button type="button" disabled={c.guardando} onClick={() => c.guardar(c.texto)} className={cn(BOTON, 'border-[#e0a0a0] bg-superficie text-texto-error')}>Guardar igual</button>
        )}
      </div>
      <button type="button" aria-expanded={c.ver} onClick={() => c.setVer(!c.ver)} className={cn(BOTON, 'mt-2 w-full border-borde-input bg-superficie text-azul-medio')}>
        Recomendados {c.ver ? '▴' : '▾'}
      </button>
      {c.ver && (
        <div role="region" aria-label="Recomendados" className="mt-1.5 rounded-md border border-borde-input p-1.5">
          <ListaRecomendados fila={fila} recomendados={c.recomendados} ocupado={c.guardando} onElegir={(imei) => c.guardar(imei)} />
        </div>
      )}
    </div>
  )
}

/** El IMEI de la fila en el detalle: campo si es editable y no tiene IMEI (o si falló, o si se pidió «Cambiar IMEI»); si no, sus datos.
 *  Tras guardar, «✓ Guardado» y «Siguiente sin IMEI →» (la siguiente de la lista, como el salto de la celda). */
function ZonaImei({ fila, vistas }: { fila: FilaVista; vistas: FilaVista[] }) {
  const [{ fallosImei, noValidos }] = useStore(estadoPedidos)
  const fallo = fallosImei[fila.idFila]
  const noValido = noValidos[fila.idFila]
  const [editando, setEditando] = useState(() => !fila.imei)
  const [guardado, setGuardado] = useState(false)
  const navigate = useNavigate()
  const location = useLocation()
  if (!fila.editable) {
    return (
      <>
        {!fila.imei && fila.imeiReservado && <p className="m-0 mb-1 text-[13px] text-azul-gris">Reservado: <span data-reservado className="font-mono">{fila.imeiReservado}</span></p>}
        <DatosDelMovil fila={fila} />
      </>
    )
  }
  if (guardado) {
    const sig = siguienteSinImei(vistas, fila.idFila, noValidos)
    return (
      <>
        <p className="m-0 mb-1.5 text-[14px] font-bold text-[#2f7d3b]">✓ Guardado</p>
        <DatosDelMovil fila={fila} />
        {sig !== null ? (
          <button type="button" onClick={() => {
            // «La fila en la que estás» pasa a la siguiente: al volver, la lista se coloca en ella.
            estadoPedidos.set((s) => ({ ...s, filaAqui: sig }))
            navigate({ search: `?fila=${sig}` }, { replace: true, state: location.state })
          }}
            className={cn(BOTON, 'mt-2 w-full border-azul-noche bg-azul-noche text-superficie')}>Siguiente sin IMEI →</button>
        ) : <p className="m-0 mt-2 text-[13px] text-azul-gris">No quedan filas sin IMEI</p>}
        <button type="button" onClick={() => { setGuardado(false); setEditando(true) }} className={cn(BOTON, 'mt-2 w-full border-borde-input bg-superficie')}>Cambiar IMEI</button>
      </>
    )
  }
  if (editando || fallo || noValido) {
    return (
      <>
        <CampoImeiMovil key={fila.idFila} fila={fila} fallo={fallo} noValido={noValido} onGuardado={() => { setGuardado(true); setEditando(false) }} />
        {fila.imei && !fallo && !noValido && (
          <button type="button" onClick={() => setEditando(false)} className={cn(BOTON, 'mt-2 w-full border-borde-input bg-superficie')}>No cambiar</button>
        )}
      </>
    )
  }
  return (
    <>
      <DatosDelMovil fila={fila} />
      <button type="button" onClick={() => setEditando(true)} className={cn(BOTON, 'mt-2 w-full border-borde-input bg-superficie')}>Cambiar IMEI</button>
    </>
  )
}

/** El detalle de una fila de Pedidos en el móvil, a pantalla completa (spec 2026-12-19): arriba fijo «← Pedidos» con el pedido y su
 *  n/m; el IMEI, el pedido, los botones del panel (las mismas piezas que `PanelFila`) y el historial. «← Pedidos» (o el gesto de atrás)
 *  vuelve a la lista. */
export function DetallePedidoMovil({ fila, numero, vistas }: { fila: FilaVista; numero?: string; vistas: FilaVista[] }) {
  const navigate = useNavigate()
  const location = useLocation()
  const [{ avisoImei }, setE] = useStore(estadoPedidos)
  const volver = () => ((location.state as { desdeLista?: boolean } | null)?.desdeLista ? navigate(-1) : navigate({ search: '' }, { replace: true }))
  return (
    <div className="flex h-[calc(100dvh-var(--spacing-navbar))] flex-col">
      <div className="flex shrink-0 items-center gap-2 border-b border-borde-input bg-superficie px-3 py-1.5">
        <button type="button" onClick={volver} className="min-h-11 cursor-pointer rounded-lg px-2 text-[14px] font-semibold text-azul-medio">← Pedidos</button>
        <h2 className="m-0 min-w-0 flex-1 truncate text-[16px] font-bold text-azul-medio">
          {pedidoVisible(fila) ?? 'Sin asociar'}{numero && <span className="ml-1.5 text-[12px] font-normal text-azul-gris">{numero}</span>}
        </h2>
      </div>
      <section aria-label="Detalle del pedido" className="min-h-0 flex-1 overflow-y-auto bg-superficie px-4 py-3 text-[13px]">
        {avisoImei && (
          <div role="alert" className="mb-3 flex items-start gap-2 rounded-md border border-[#e0a0a0] bg-[#FDE2E2] px-3 py-2 font-bold text-texto-error">
            <span className="min-w-0 flex-1 [overflow-wrap:anywhere]">{avisoImei}</span>
            <button type="button" aria-label="Cerrar el aviso" onClick={() => setE((s) => ({ ...s, avisoImei: null }))} className="min-h-8 min-w-8 cursor-pointer text-[15px] leading-none">✕</button>
          </div>
        )}
        <h3 className="mb-1.5 text-[11px] font-bold tracking-wide text-azul-gris uppercase">El IMEI</h3>
        <ZonaImei key={fila.idFila} fila={fila} vistas={vistas} />
        <div className="mt-4"><DatosDelPedido fila={fila} /></div>
        <AccionesFila fila={fila} />
        <Titulo>Historial</Titulo>
        <Historial fila={fila} sinTope />
      </section>
    </div>
  )
}
```

- [ ] **Step 4: `PedidosMovil` pinta el detalle** — en `PedidosMovil.tsx`, borrar `DetalleProvisional` (y el import de `useLocation` si ya no se usa), importar `DetallePedidoMovil` y cambiar la línea del detalle por:

```tsx
  const filaDetalle = idDetalle === null ? null : d.recibidas.find((f) => f.idFila === idDetalle) ?? null
  // La fila del enlace ya no está entre las recibidas (otro periodo, ya no existe): se vuelve a la lista.
  useEffect(() => {
    if (idDetalle !== null && d.estado !== 'cargando' && !filaDetalle) navigate({ search: '' }, { replace: true })
  }, [idDetalle, d.estado, filaDetalle, navigate])
  if (filaDetalle) return <DetallePedidoMovil fila={filaDetalle} numero={d.numeros.get(filaDetalle.idFila)} vistas={d.vistas} />
```

(`useEffect` de `react`; va **antes** del `return` y de cualquier `if` con `return`, junto a los demás hooks.)

- [ ] **Step 5:** Run: `npx vitest run src/modules/telefonos/pedidos --testTimeout=60000 --maxWorkers=3` → PASS (solo el fallo conocido); `DetallePedidoMovil.test.tsx` 6/6. `npx tsc -b && npx eslint src` limpios.

- [ ] **Step 6: Visual** → **87 passed**.

- [ ] **Step 7: Commit**

```bash
git add src/modules/telefonos/pedidos
git commit -m "feat(movil): detalle de la fila de Pedidos a pantalla completa con el IMEI, recomendados y «Siguiente sin IMEI»"
```

---

### Task 7: Revisión de medidas en Chromium (móvil) y retoques

Antes de la prueba de Playwright definitiva, mirar la pantalla de verdad a 390×844 y corregir lo que se salga o no llegue a 44 px / 16 px.

**Files:** los de las Tasks 5-6 si hay que retocar (solo componentes del móvil o `max-md:`).

- [ ] **Step 1: Capturas a mano** — con la compilación nueva servida en el 5199 (ver Global Constraints), un script de Playwright de usar y tirar en el scratchpad (no en el repo) que, con `prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })` a 390×844 y `hasTouch: true`, saque capturas de: la lista al entrar, la hoja «Filtros» abierta, el detalle de W-1008 (sin IMEI) con los recomendados abiertos, el detalle de W-1001 (enviado, con IMEI) y el de W-1003 (con marca y nota). Mirarlas.

- [ ] **Step 2: Medir** — en el mismo script: `main.scrollWidth - main.clientWidth <= 0` en la lista y en el detalle; alto ≥ 44 de los contadores, «Filtros», «← Pedidos», «Guardar», «Recomendados», cada recomendado, «Cambiar IMEI», «Marca», «Nota de la marca», «Cancelar móvil», «Previsualizar etiqueta», «Validar SKU»; `font-size` 16px del buscador, del campo IMEI, de «Nota de la marca» y del buscador del SKU en la hoja.

- [ ] **Step 3: Retocar** lo que falle (solo con clases del móvil o `max-md:`), repetir Steps 1-2 y pasar Vitest de `src/modules/telefonos/pedidos` y la visual (**87 passed**).

- [ ] **Step 4: Commit** (si hubo cambios)

```bash
git add src/modules/telefonos/pedidos
git commit -m "fix(movil): medidas de Pedidos en el móvil tras mirarlo en Chromium"
```

---

### Task 8: Prueba de Playwright en el móvil

**Files:**
- Create: `tests/local/movil-pedidos.spec.ts`

**Interfaces:**
- Consumes: `prepararApiFalsa`, `esperarCarga` (`apiFalsa.ts`); `PEDIDOS_FALSOS`, `pedidosMuchos`, `imeiValido` (Task 1).

- [ ] **Step 1: La prueba** — crear `tests/local/movil-pedidos.spec.ts`:

```ts
import { expect, test, type Page } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'
import { PEDIDOS_FALSOS, imeiValido, pedidosMuchos } from './pedidosFalsos'

// Pedidos en el móvil (spec 2026-12-19) en Chromium a 390×844, con la API falsa y pedidos inventados.
// Solo local: `npx playwright test -c playwright.local.config.ts movil-pedidos`.
test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })

/** Lo que se sale de lado. Se mide `main`: desde la 1.6.0 lleva `max-md:overflow-x-auto`, así que el documento nunca se desborda. */
const sobra = (page: Page) => page.locator('main').evaluate((m) => m.scrollWidth - m.clientWidth)
const letra = (page: Page, etiqueta: string) => page.getByLabel(etiqueta, { exact: true }).evaluate((e) => getComputedStyle(e).fontSize)

test('lista: tarjetas sin salirse, buscador a 16 px, contadores de 44 px y la hoja «Filtros»', async ({ page }) => {
  await prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })
  await page.goto('/telefonos/pedidos')
  await esperarCarga(page)
  await expect(page.getByRole('article', { name: 'Pedido W-1005 1/2' })).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
  expect(await letra(page, 'Buscar en todo el historial')).toBe('16px')
  for (const b of await page.getByRole('group', { name: 'Contadores' }).getByRole('button').all()) expect((await b.boundingBox())!.height).toBeGreaterThanOrEqual(44)
  await page.getByRole('button', { name: 'Filtros', exact: true }).click()
  const hoja = page.getByRole('dialog', { name: 'Filtros' })
  await hoja.getByRole('checkbox', { name: 'Solo sin IMEI' }).click()
  await hoja.getByRole('button', { name: /^Ver \d+ filas?$/ }).click()
  await expect(page.getByRole('button', { name: 'Filtros (1)' })).toBeVisible()
  await expect(page.getByRole('article', { name: /^Pedido W-1001/ })).toHaveCount(0)
})

test('detalle: poner un IMEI, «Siguiente sin IMEI →» y «← Pedidos» vuelve a la lista con la tarjeta', async ({ page }) => {
  await prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })
  await page.goto('/telefonos/pedidos')
  await esperarCarga(page)
  await page.getByRole('article', { name: 'Pedido W-1004' }).getByRole('button').click()
  const detalle = page.getByRole('region', { name: 'Detalle del pedido' })
  await expect(detalle).toBeVisible()
  expect(await sobra(page)).toBeLessThanOrEqual(0)
  expect(await letra(page, 'IMEI')).toBe('16px')
  const put = page.waitForRequest((r) => r.method() === 'PUT' && r.url().endsWith('/api/pedidos/filas/4/imei'))
  await detalle.getByLabel('IMEI', { exact: true }).fill(imeiValido(40))
  await detalle.getByRole('button', { name: 'Guardar' }).click()
  await put
  await expect(detalle.getByText('✓ Guardado')).toBeVisible()
  await detalle.getByRole('button', { name: 'Siguiente sin IMEI →' }).click()
  await expect(page.getByRole('heading', { name: /W-1005/ })).toBeVisible()
  await page.getByRole('button', { name: '← Pedidos' }).click()
  await expect(page).toHaveURL(/\/telefonos\/pedidos$/)
  await expect(page.getByRole('article', { name: 'Pedido W-1005 1/2' })).toBeInViewport()
})

test('detalle: el gesto de atrás vuelve a la lista; la nota de la marca va a 16 px', async ({ page }) => {
  await prepararApiFalsa(page, { pedidos: PEDIDOS_FALSOS })
  await page.goto('/telefonos/pedidos')
  await esperarCarga(page)
  await page.getByRole('article', { name: 'Pedido W-1003' }).getByRole('button').click()
  await expect(page.getByRole('region', { name: 'Detalle del pedido' })).toBeVisible()
  expect(await letra(page, 'Nota de la marca')).toBe('16px')
  await page.goBack()
  await expect(page.getByRole('article', { name: 'Pedido W-1003' })).toBeVisible()
})

test('2.000 filas: se pintan pocas tarjetas, empieza al final y se llega a la primera', async ({ page }) => {
  const muchos = pedidosMuchos(2000)
  await prepararApiFalsa(page, { pedidos: muchos })
  await page.goto('/telefonos/pedidos')
  await esperarCarga(page)
  const lista = page.getByRole('region', { name: 'Lista de pedidos' })
  await expect(lista.getByRole('article').first()).toBeVisible()
  expect(await lista.getByRole('article').count()).toBeLessThan(60)
  await lista.evaluate((el) => { el.scrollTop = 0 })
  await expect(lista.getByRole('article', { name: `Pedido ${muchos.filas[0].pedido}` })).toBeVisible()
})
```

(Si el orden de la lista con `pedidosMuchos` no deja la fila 0 arriba — la página ordena por fecha —, buscar en el `article` la fila con la fecha más antigua: `muchos.filas.reduce(…)` por `fecha` e `idFila`.)

- [ ] **Step 2:** Run: `npx playwright test -c playwright.local.config.ts movil-pedidos` → **4 passed**.

- [ ] **Step 3: Todo lo local** — `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.15.0 npx playwright test -c playwright.local.config.ts` → todo en verde (incluidas las 87 capturas y `pedidos-*.spec.ts`, `movil-*.spec.ts`).

- [ ] **Step 4: Suite completa** — `npm run check` (o `npx vitest run --testTimeout=60000 --maxWorkers=3`, `npx tsc -b`, `npx eslint .`): solo el fallo conocido; lint 0 errores / 7 avisos.

- [ ] **Step 5: Commit**

```bash
git add tests/local/movil-pedidos.spec.ts
git commit -m "test(movil): Pedidos en el móvil en Chromium (lista, hoja, detalle con IMEI, atrás y 2.000 filas)"
```

---

### Task 9: Número, CHANGELOG y documentación

**No empezar hasta que Imad diga el número** (`X.Y.Z` abajo; hoy el siguiente libre sería 1.16.0). Antes, `git fetch` en los tres repos y mirar tags y `Apuntes/versiones.md`: que el número siga libre. Si mientras tanto entró en `main` otra versión de la web (la 1.13.0/1.15.0 u otra), mergear `origin/main` en la rama, sacar referencia visual nueva desde ese `main` (con las 3 pruebas de Pedidos de la Task 1 añadidas) y repetir la Task 8 Steps 3-4.

- [ ] **Step 1: Número** — `npm version X.Y.Z --no-git-tag-version` (package.json y package-lock).
- [ ] **Step 2: CHANGELOG** — entrada `## [X.Y.Z] - AAAA-MM-DD` arriba: «Pedidos de teléfonos en el móvil: lista en tarjetas (una por móvil pedido, con su n/m, estado, SKU e IMEI), buscador, contadores y hoja «Filtros»; detalle de la fila a pantalla completa con el IMEI (escribir o pegar, recomendados, «Guardar igual», «Siguiente sin IMEI →») y todos los botones del panel (marca, falta por enviar, cancelar, validar SKU, etiqueta); el gesto de atrás vuelve a la lista. En el ordenador no cambia nada.»
- [ ] **Step 3: Doc del módulo** — en `docs/modulos/web-en-el-movil.md` (raíz, rama `docs_movil_pedidos`): fila `| Pedidos de teléfonos: tarjetas, hoja «Filtros», detalle con el IMEI (`?fila=`) | X.Y.Z |`; en «Dónde está», `PedidosMovil`, `ListaPedidosMovil`, `TarjetaPedido`, `HojaFiltrosPedidos`, `DetallePedidoMovil` / `CampoImeiMovil` y `useCampoImei` (`src/modules/telefonos/pedidos/`), `HojaInferior` (`src/shared/ui/`), `tests/local/movil-pedidos.spec.ts` y `pedidosFalsos.ts`; la prueba visual pasa a 87 capturas (29 por ancho, con Pedidos con datos); en «Specs», `2026-12-19-movil-pedidos-design.md`. En el spec y en este plan, «sin número» → `X.Y.Z`.
- [ ] **Step 4: Commits** — web: `git add package.json package-lock.json CHANGELOG.md && git commit -m "chore: X.Y.Z (móvil: Pedidos de teléfonos)"`; raíz: `git commit -m "docs(movil): Pedidos en la lista de pantallas adaptadas (X.Y.Z)"`.
- [ ] **Step 5: Registro** — `Apuntes/versiones.md`: la línea pasa a X.Y.Z, «hecha en rama» con los commits y las pruebas; turno de preprod pedido.
