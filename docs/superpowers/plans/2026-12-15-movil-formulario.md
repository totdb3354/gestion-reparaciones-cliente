# Móvil, fase 1: el formulario de reparación en el móvil — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** en el móvil (< 768 px), el formulario de reparación (el que abren «Añadir reparación/glass» y «Editar») se ve como una lista corta de componentes que se abre al tocarla, con la cabecera arriba y «Terminar» abajo fijos; el escritorio no cambia un píxel.

**Architecture:** `FormularioCargado` usa `useEsMovil()` (1.9.0) para pintar la tabla de siempre o una vista nueva, `VistaMovilFormulario`, con el mismo `estado`, el mismo `dispatch` y las mismas funciones de guardado. Cada componente es una `LineaComponente`, que decide todo con los selectores de `estado.ts` que ya usa `FilaComponente`. Lo que comparten la fila y la línea (clases por estado, marcas) sale de `FilaComponente.tsx` a un fichero común. Los retoques de `OtrasAcciones`, `ZonaGuardar`, `SubFilaAgotado` y las ventanas van con clases `max-md:`.

**Tech Stack:** React 19, Tailwind 4, Radix (`radix-ui`), react-router 7, TanStack Query, Vitest + Testing Library + MSW, Playwright local con API falsa.

**Spec:** `docs/superpowers/specs/2026-12-15-movil-formulario-design.md` (raíz). Prototipo: `docs/superpowers/specs/assets/2026-12-15-movil-formulario-prototipo.html`.

## Global Constraints

- Frontera: **768 px** (`useEsMovil()` de `src/shared/lib/movil.ts`). En el móvil, la vista nueva; en el escritorio, la tabla de siempre. Se pinta **una de las dos**.
- **El escritorio no cambia ni un píxel ni de comportamiento.** Las clases nuevas en componentes que también pinta el escritorio, solo con `max-md:`; las existentes no se quitan ni se cambian. Lo que se mueva de fichero (clases por estado, marcas) da exactamente lo mismo.
- **No cambia la lógica:** `estado.ts`, `useGuardado.ts`, `useBorrador.ts`, `api.ts`, las guardias de salida y el aviso al salir no se tocan.
- Prueba visual de escritorio: **0 píxeles** (`maxDiffPixels: 0`) a 1280, 1366 y 1920; referencia nueva sacada de la `v1.9.0` (antes de tocar la web) en `C:/Users/dev/Documents/capturas-escritorio/v1.9.0`, **fuera del repo**. Nunca `--update-snapshots` después de la Task 1.
- Las pruebas unitarias de escritorio que ya existen **no se cambian** (en jsdom no hay `matchMedia`: cuenta como escritorio).
- Textos y nombres accesibles iguales que en la fila de la tabla: «Nueva {tipo}», «Reutilizada {tipo}», «Solicitar pieza {tipo}», «SKU de {tipo}», «Sumar {tipo}», «Restar {tipo}», «Volver atrás {tipo}», «Borrar observación de {tipo}», «Añadir observación», «✓ Guardar fila» / «✓ Confirmar», «Cerrar formulario», «Filtrar por modelo».
- En el móvil: botones de al menos **44 px** de alto; campos de texto a **16 px**.
- Datos de prueba inventados. Repos públicos: nada privado.
- Versión: **1.14.0** (se planeó como 1.12.0; renumerada el 17/12 y el 19/12). Commits sin `Co-Authored-By`. Rama `dev_movil_formulario` en la web. No merge, push ni tag sin confirmación.
- Comandos de la web desde el worktree `C:/Users/dev/Documents/wt/web-movil-formulario`. Bash (Git Bash). Antes de cada pasada de Playwright, nada escuchando en el 5199 (`netstat -ano | grep 5199`). Con la CPU cargada, `npx vitest run` puede dar falsos fallos por tiempo: repetir con `--testTimeout=60000 --maxWorkers=3`.
- Línea base de la suite: lint 0 errores / 7 avisos; Vitest con un único fallo preexistente (`PedidosFiltros` «con menos de 2 caracteres…»).

## Ficheros

| Fichero | Qué hace |
|---|---|
| `tests/local/formularioFalso.ts` (nuevo) | Datos de la carga del formulario para la API falsa |
| `tests/local/apiFalsa.ts` | Opción nueva `formulario` |
| `tests/local/escritorio-intacto.spec.ts` | + el formulario abierto (2 capturas por ancho) |
| `src/shared/ui/ComboNavy.tsx` (+ test) | Prop `grande` (44 px de alto, 14 px de letra) |
| `src/modules/taller/formulario/presentacionFila.ts` (nuevo) | `estadoDeFila`, clases por estado, marcas y colores de tendencia (salen de `FilaComponente.tsx`) |
| `src/modules/taller/formulario/FilaComponente.tsx` | Importa lo anterior (mismo resultado) |
| `src/modules/taller/formulario/lineasAbiertas.ts` (+ test) | Qué líneas salen abiertas |
| `src/modules/taller/formulario/LineaComponente.tsx` (+ test) | La línea del móvil |
| `src/modules/taller/formulario/CabeceraFormulario.tsx` | Prop `movil`; bandas en un componente común |
| `src/modules/taller/formulario/VistaMovilFormulario.tsx` (nuevo) | La vista del móvil entera |
| `src/modules/taller/formulario/FormularioReparacion.tsx` | `useEsMovil()`: tabla o vista del móvil |
| `src/modules/taller/formulario/FormularioReparacion.movil.test.tsx` (nuevo) | El formulario con `simularMovil()` |
| `OtrasAcciones.tsx`, `ZonaGuardar.tsx`, `SubFilaAgotado.tsx`, `DialogoObservacionFila.tsx`, `DialogoSolicitarPieza.tsx`, `DialogoDescripcionSolicitud.tsx` | Clases `max-md:` |
| `tests/local/movil-formulario.spec.ts` (nuevo) | Playwright en el móvil |

---

### Task 0: Worktree y rama

**Files:** ninguno.

- [ ] **Step 1: Worktree de la web desde `main` (`v1.9.0`)**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch origin --tags
git worktree add -b dev_movil_formulario ../../wt/web-movil-formulario origin/main
cd ../../wt/web-movil-formulario && npm ci
```

Expected: `git log --oneline -1` empieza por `830d654` (= `v1.9.0`; si otra sesión ha mergeado algo después, anotarlo: la referencia visual sale de este commit).

- [ ] **Step 2: Línea base**

Run: `npm run check` (si hay fallos por tiempo: `npx vitest run --testTimeout=60000 --maxWorkers=3`).
Expected: lint 0 errores / 7 avisos; typecheck OK; Vitest con el único fallo de `PedidosFiltros`. Apuntar el número de tests.

- [ ] **Step 3: Registro**

En `C:/Users/dev/Documents/Apuntes/versiones.md`, en la línea «sin número» del formulario en el móvil: «**En rama** (worktree `wt/web-movil-formulario`)».

---

### Task 1: API falsa del formulario y referencia visual desde la 1.9.0

**No cambia nada de la web.** Prepara la carga del formulario en la API falsa y saca la referencia del escritorio con el código de `v1.9.0`.

**Files:**
- Create: `tests/local/formularioFalso.ts`
- Modify: `tests/local/apiFalsa.ts`
- Modify: `tests/local/escritorio-intacto.spec.ts`

**Interfaces:**
- Consumes: `PENDIENTES` de `tests/local/pendientesFalsos.ts` (1.9.0); `agrupados()` de `src/modules/taller/test/fabrica.ts`.
- Produces: `prepararApiFalsa(page, { …lo de antes, formulario?: FormularioFalso })`; `type FormularioFalso = { asignacion: unknown; agrupados: unknown; modelo: string }`; `FORMULARIO` y `RUTA_FORMULARIO` en `tests/local/formularioFalso.ts`. Los usa la Task 6.

- [ ] **Step 1: Datos** — crear `tests/local/formularioFalso.ts`:

```ts
import { agrupados } from '../../src/modules/taller/test/fabrica'
import { PENDIENTES } from './pendientesFalsos'

// Carga del formulario para las pruebas locales: la primera reparación de PENDIENTES (IMEI sintético, modelo «13») con los SKU
// inventados de la fábrica de pruebas. Con el iPhone 13 salen batería, chasis, LCD, cámara y «Otras acciones».
export const ASIGNACION_FORMULARIO = PENDIENTES.reparaciones[0] as { idRep: string; imei: string }
export const RUTA_FORMULARIO = `/reparaciones/pendientes/reparar/${ASIGNACION_FORMULARIO.idRep}`
export const FORMULARIO = { asignacion: ASIGNACION_FORMULARIO, agrupados: agrupados(), modelo: '13' }
```

- [ ] **Step 2: Opción `formulario` en `tests/local/apiFalsa.ts`**

Añadir, encima de `prepararApiFalsa`:

```ts
export type FormularioFalso = { asignacion: unknown; agrupados: unknown; modelo: string }

/** Respuestas de la carga y del guardado del formulario de reparación (flujo nuevo). `null` = no es del formulario. */
function respuestaFormulario(metodo: string, ruta: string, f: FormularioFalso): { status?: number; json: unknown } | null {
  if (metodo === 'GET') {
    if (ruta === '/api/componentes/agrupados') return { json: f.agrupados }
    if (/^\/api\/reparaciones\/asignaciones\/[^/]+\/solicitudes$/.test(ruta)) return { json: [] }
    if (/^\/api\/reparaciones\/asignaciones\/[^/]+$/.test(ruta)) return { json: f.asignacion }
    if (/^\/api\/reparaciones\/imei\/[^/]+\/incidencia-activa$/.test(ruta)) return { json: { value: null } }
    if (/^\/api\/reparaciones\/imei\/[^/]+\/asignaciones-activas$/.test(ruta)) return { json: [] }
    if (/^\/api\/reparaciones\/imei\/[^/]+\/acciones$/.test(ruta)) return { json: [] }
    if (/^\/api\/telefonos\/[^/]+\/modelo$/.test(ruta)) return { json: { value: f.modelo } }
    if (/^\/api\/reparaciones\/[^/]+\/borrador$/.test(ruta)) return { json: { contenido: null } }
  }
  if ((metodo === 'PUT' || metodo === 'DELETE') && /^\/api\/reparaciones\/[^/]+\/borrador$/.test(ruta)) return { json: {} }
  if (metodo === 'POST' && /^\/api\/reparaciones\/[^/]+\/filas$/.test(ruta)) return { status: 201, json: { value: 'R20261215_9' } }
  if (metodo === 'POST' && /^\/api\/reparaciones\/[^/]+\/agotar-componente$/.test(ruta)) return { status: 201, json: {} }
  if (metodo === 'POST' && ruta === '/api/reparaciones/completa') return { status: 201, json: {} }
  return null
}
```

En `prepararApiFalsa`: añadir `formulario?: FormularioFalso` al tipo de `opciones`, sacarlo en la desestructuración (`…, pendientes, formulario } = opciones`) y, dentro de `page.route`, **justo después** de `const ruta = url.pathname`:

```ts
    if (formulario) {
      const r = respuestaFormulario(route.request().method(), ruta, formulario)
      if (r) return route.fulfill({ status: r.status ?? 200, json: r.json })
    }
```

Lo demás, igual: sin `formulario`, la API falsa responde lo mismo que antes.

- [ ] **Step 3: El formulario en la prueba visual** — en `tests/local/escritorio-intacto.spec.ts`, añadir `import { FORMULARIO, RUTA_FORMULARIO } from './formularioFalso'` y, dentro del `test.describe` de cada ancho, al final:

```ts
    test('formulario de reparación abierto con filas (técnico)', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES, formulario: FORMULARIO })
      await page.goto(RUTA_FORMULARIO)
      await expect(page.getByTestId('fila-bat')).toBeVisible()
      await comparar(page, `formulario-nuevo-${ancho}.png`)
    })

    test('formulario de reparación con una pieza elegida (zona de guardar)', async ({ page }) => {
      await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES, formulario: FORMULARIO })
      await page.goto(RUTA_FORMULARIO)
      await page.getByRole('button', { name: 'Nueva Batería' }).click()
      await page.getByRole('button', { name: 'Sumar Batería' }).click()
      await expect(page.getByTestId('zona-guardar')).toBeVisible()
      await comparar(page, `formulario-eleccion-${ancho}.png`)
    })
```

(Si `comparar` no espera a que acabe la carga o salen avisos del borrador, seguir el patrón de los tests de Pendientes de este fichero: `esperarCarga(page)` antes de comparar.)

- [ ] **Step 4: Referencia desde `v1.9.0` (este worktree aún no toca la web)**

```bash
mkdir -p /c/Users/dev/Documents/capturas-escritorio/v1.9.0
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.9.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
```

Expected: **66 passed** (22 por ancho), 66 PNG. Abrir con Read `formulario-nuevo-1366.png` y `formulario-eleccion-1366.png`: el formulario con el modelo «iPhone 13» puesto y sus filas (batería, chasis, LCD, cámara); en la segunda, la batería con «+ Nueva», 2 y la zona «Terminar asignación». Sin diálogo «Error». Si sale vacío o con error, arreglar la API falsa y repetir.

- [ ] **Step 5: Estable** — repetir sin `--update-snapshots`. Expected: 66 passed. Y `npx playwright test -c playwright.local.config.ts movil-base movil-pendientes`: todo verde.

- [ ] **Step 6: Commit**

```bash
git add tests/local/apiFalsa.ts tests/local/formularioFalso.ts tests/local/escritorio-intacto.spec.ts
git commit -m "test(movil): API falsa del formulario de reparación; formulario abierto en la prueba visual de escritorio"
```

---

### Task 2: `ComboNavy` grande

**Files:**
- Modify: `src/shared/ui/ComboNavy.tsx`
- Test: `src/shared/ui/ComboNavy.test.tsx`

**Interfaces:**
- Produces: prop opcional `grande?: boolean` de `ComboNavy` (con aspecto «navy»: el disparador a 44 px de alto y 14 px de letra). La usan la Task 4 y la Task 5.

- [ ] **Step 1: Test que falla** — al final de `ComboNavy.test.tsx`:

```tsx
describe('ComboNavy · grande (móvil, 1.12.0)', () => {
  const opciones = [{ valor: '13', etiqueta: 'iPhone 13' }]
  it('sin `grande`, el disparador sigue a 27 px y con su letra', () => {
    render(<ComboNavy aria-label="Modelo" valor="13" opciones={opciones} onChange={() => {}} textoVacio="—" ancho="full" />)
    const boton = screen.getByRole('combobox', { name: 'Modelo' })
    expect(boton).toHaveClass('h-[27px]', 'text-[12px]')
    expect(boton).not.toHaveClass('h-11')
  })
  it('con `grande`, 44 px de alto y 14 px de letra', () => {
    render(<ComboNavy aria-label="Modelo" valor="13" opciones={opciones} onChange={() => {}} textoVacio="—" ancho="full" grande />)
    const boton = screen.getByRole('combobox', { name: 'Modelo' })
    expect(boton).toHaveClass('h-11', 'text-[14px]')
    expect(boton).not.toHaveClass('h-[27px]')
    expect(boton).not.toHaveClass('text-[12px]')
  })
})
```

(Usar los `import` que ya tenga el fichero; añadir `render`/`screen` si faltan.)

- [ ] **Step 2: Ver que falla** — `npx vitest run src/shared/ui/ComboNavy.test.tsx`. Expected: FAIL en «con `grande`».

- [ ] **Step 3: Implementar** — en `ComboNavy.tsx`:
  - en `Props`, detrás de `tamanoTexto`: `/** Móvil: disparador de 44 px de alto y 14 px de letra (solo aspecto «navy»). */ grande?: boolean`;
  - en la firma, `grande = false`;
  - en el `cn(...)` del `PopoverTrigger`, **detrás de `tamano`**: `grande && !boton && !tipo && 'h-11 text-[14px]'` (`cn` usa tailwind-merge: `h-11` sustituye a `h-[27px]` y `text-[14px]` a `text-[12px]`).

- [ ] **Step 4: Ver que pasa** — `npx vitest run src/shared/ui/ComboNavy.test.tsx`. Expected: PASS, también los tests de antes.

- [ ] **Step 5: Commit**

```bash
git add src/shared/ui/ComboNavy.tsx src/shared/ui/ComboNavy.test.tsx
git commit -m "feat(movil): ComboNavy grande (44 px y 14 px) para el móvil"
```

---

### Task 3: Lo común de la fila y qué líneas salen abiertas

**Files:**
- Create: `src/modules/taller/formulario/presentacionFila.ts`
- Modify: `src/modules/taller/formulario/FilaComponente.tsx`
- Create: `src/modules/taller/formulario/lineasAbiertas.ts`
- Test: `src/modules/taller/formulario/lineasAbiertas.test.ts`

**Interfaces:**
- Produces (en `presentacionFila.ts`): `type EstadoFila = 'normal' | 'guardada' | 'editada' | 'yaReparado' | 'sinSku'`; `CLASES_ESTADO: Record<EstadoFila, string>`; `estadoDeFila(fila: FilaEstado): EstadoFila`; `COLOR_TENDENCIA: Record<PrevisionStock['tendencia'], string>`; `CLASES_MARCA: Record<MarcaPieza['tipo'], string>`; `TEXTO_MARCA: Record<MarcaPieza['tipo'], string>`.
- Produces (en `lineasAbiertas.ts`): `lineasAbiertasIniciales(e: EstadoFormulario): Set<string>` (prefijos).
- Los usan la Task 4 y la Task 5.

- [ ] **Step 1: Mover lo común** — crear `presentacionFila.ts` con **exactamente** las definiciones que hoy están en `FilaComponente.tsx` (copiar sin cambiar ni una clase):
  - `type EstadoFila` y `CLASES_ESTADO` (con su comentario);
  - `estadoDeFila` (con su comentario);
  - `COLOR_TENDENCIA` (con su comentario);
  - `CLASES_MARCA` y `TEXTO_MARCA`.

  Exportarlas todas e importar de `./estado` los tipos que necesiten (`FilaEstado`, `MarcaPieza`, `PrevisionStock`) y `filaSinSku`. En `FilaComponente.tsx`, borrar esas definiciones e importarlas de `./presentacionFila`; quitar de su `import` de `./estado` lo que ya no use. Nada más cambia.

- [ ] **Step 2: Comprobar que el escritorio no cambia** — `npx vitest run src/modules/taller/formulario` y `npx tsc -b`. Expected: todo como en la línea base.

- [ ] **Step 3: Test que falla** — crear `lineasAbiertas.test.ts`:

```ts
import { describe, expect, it } from 'vitest'
import { agrupados, detalleEdicion } from '../test/fabrica'
import { estadoInicial, reducir, type AccionFormulario, type DatosEditar, type DatosNuevo, type EstadoFormulario } from './estado'
import { lineasAbiertasIniciales } from './lineasAbiertas'

const datosNuevo = (parcial: Partial<DatosNuevo> = {}): DatosNuevo => ({
  modo: 'nuevo', idAsignacion: 'A20260916_1', imei: '355400000000111', agrupados: agrupados(), solicitudes: [], incidencia: null,
  modeloTelefono: null, ...parcial,
})
const datosEditar = (parcial: Partial<DatosEditar> = {}): DatosEditar => ({
  modo: 'editar', idRep: 'R20260916_5', detalle: detalleEdicion(), agrupados: agrupados(), yaReparados: [], accionesYaReparadas: [],
  ...parcial,
})
const aplicar = (e: EstadoFormulario, ...acciones: AccionFormulario[]) => acciones.reduce(reducir, e)
const con13 = () => reducir(estadoInicial(datosNuevo()), { tipo: 'CAMBIAR_MODELO', modelo: '13' })

describe('lineasAbiertasIniciales (móvil)', () => {
  it('flujo nuevo sin tocar: ninguna abierta', () => {
    expect([...lineasAbiertasIniciales(con13())]).toEqual([])
  })
  it('con una elección, una observación o una solicitud local sin guardar: esa abierta', () => {
    const e = aplicar(
      con13(),
      { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' },
      { tipo: 'PONER_OBSERVACION', prefijo: 'cam', texto: 'Mancha en la lente' },
    )
    expect([...lineasAbiertasIniciales(e)].sort()).toEqual(['bat', 'cam'])
  })
  it('una fila guardada sale cerrada', () => {
    const e = aplicar(con13(), { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' })
    const guardada = { ...e, filas: e.filas.map((f) => (f.prefijo === 'bat' ? { ...f, guardada: { idRep: 'R1', fecha: '15/12 17:40' } } : f)) }
    expect(lineasAbiertasIniciales(guardada).has('bat')).toBe(false)
  })
  it('editar: la fila editada abierta', () => {
    const e = estadoInicial(datosEditar())
    const editada = e.filas.find((f) => f.rol === 'editada')
    expect(editada).toBeDefined()
    expect([...lineasAbiertasIniciales(e)]).toEqual([editada!.prefijo])
  })
})
```

(Si `PONER_OBSERVACION` sobre `cam` sin elección no deja la observación puesta —porque el reductor lo impida—, usar en ese caso una fila que la acepte, mirando `estado.test.ts`, y explicarlo en el informe.)

- [ ] **Step 4: Ver que falla** — `npx vitest run src/modules/taller/formulario/lineasAbiertas.test.ts`. Expected: FAIL (no existe el módulo).

- [ ] **Step 5: Implementar** — crear `lineasAbiertas.ts`:

```ts
import type { EstadoFormulario } from './estado'

/** Móvil: las líneas que salen abiertas al abrir el formulario (spec 2026-12-15 §3): las que tienen algo en marcha sin guardar
 *  (una elección, una observación o una solicitud local) y, en «Editar», la fila editada. Las guardadas, las ya reparadas y las
 *  intactas, cerradas. */
export function lineasAbiertasIniciales(e: EstadoFormulario): Set<string> {
  const abiertas = new Set<string>()
  for (const f of e.filas) {
    const enMarcha = f.guardada === null && f.rol !== 'yaReparado' && (f.eleccion !== null || f.observacion !== null || f.agotado !== null)
    if (f.rol === 'editada' || enMarcha) abiertas.add(f.prefijo)
  }
  return abiertas
}
```

- [ ] **Step 6: Ver que pasa** — el mismo comando. Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add src/modules/taller/formulario/presentacionFila.ts src/modules/taller/formulario/FilaComponente.tsx src/modules/taller/formulario/lineasAbiertas.ts src/modules/taller/formulario/lineasAbiertas.test.ts
git commit -m "refactor(formulario): clases y marcas de la fila en presentacionFila; qué líneas salen abiertas en el móvil"
```

---

### Task 4: `LineaComponente`

**Files:**
- Create: `src/modules/taller/formulario/LineaComponente.tsx`
- Test: `src/modules/taller/formulario/LineaComponente.test.tsx`

**Interfaces:**
- Consumes: `presentacionFila.ts` (Task 3); `ComboNavy` con `grande` (Task 2); selectores de `estado.ts`; `SubFilaAgotado`, `DialogoObservacionFila`, `DialogoSolicitarPieza`; `opcionesSku`, `TEXTO_SIN_COLOR`; `PREFIJO_CHASIS`, `PREFIJOS_CON_COLOR` de `../lib/colores`.
- Produces: `LineaComponente({ estado, fila, dispatch, onGuardarFila, abierta, onAlternar })` con `data-testid="linea-{prefijo}"` y `data-estado`, botón de alternar `data-testid="alternar-{prefijo}"` con `aria-expanded`, cantidad `contador-{prefijo}`, marca `marca-{prefijo}`, estado `estado-{prefijo}`, stock `stock-{prefijo}`, botón de la fila `boton-derecho-{prefijo}`. La usa la Task 5.

- [ ] **Step 1: Tests que fallan** — crear `LineaComponente.test.tsx`. Monta la línea con un estado real (del reductor) y un `dispatch` espía; los textos y nombres accesibles son los de la fila de la tabla:

```tsx
import { render, screen, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'
import { agrupados } from '../test/fabrica'
import { estadoInicial, reducir, type AccionFormulario, type DatosNuevo, type EstadoFormulario } from './estado'
import { LineaComponente } from './LineaComponente'

const datosNuevo = (parcial: Partial<DatosNuevo> = {}): DatosNuevo => ({
  modo: 'nuevo', idAsignacion: 'A20260916_1', imei: '355400000000111', agrupados: agrupados(), solicitudes: [], incidencia: null,
  modeloTelefono: null, ...parcial,
})
const aplicar = (e: EstadoFormulario, ...acciones: AccionFormulario[]) => acciones.reduce(reducir, e)
const con13 = () => reducir(estadoInicial(datosNuevo()), { tipo: 'CAMBIAR_MODELO', modelo: '13' })

function montar(e: EstadoFormulario, prefijo: string, abierta: boolean) {
  const dispatch = vi.fn()
  const onGuardarFila = vi.fn()
  const onAlternar = vi.fn()
  const fila = e.filas.find((f) => f.prefijo === prefijo)!
  render(<LineaComponente estado={e} fila={fila} dispatch={dispatch} onGuardarFila={onGuardarFila} abierta={abierta} onAlternar={onAlternar} />)
  return { dispatch, onGuardarFila, onAlternar }
}

describe('LineaComponente · cerrada', () => {
  it('nombre y cantidad 0, sin marca ni estado; tocarla avisa (onAlternar) y no se ven controles', async () => {
    const { onAlternar } = montar(con13(), 'bat', false)
    const linea = screen.getByTestId('linea-bat')
    expect(linea).toHaveAttribute('data-estado', 'normal')
    expect(within(linea).getByText('Batería')).toBeInTheDocument()
    expect(screen.getByTestId('contador-bat')).toHaveTextContent('0')
    expect(screen.queryByTestId('marca-bat')).not.toBeInTheDocument()
    expect(screen.getByTestId('alternar-bat')).toHaveAttribute('aria-expanded', 'false')
    expect(screen.queryByRole('button', { name: 'Nueva Batería' })).not.toBeInTheDocument()
    await userEvent.click(screen.getByTestId('alternar-bat'))
    expect(onAlternar).toHaveBeenCalledTimes(1)
  })
  it('con «Nueva» elegida: marca «+ Nueva» y cantidad 1', () => {
    montar(aplicar(con13(), { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' }), 'bat', false)
    expect(screen.getByTestId('marca-bat')).toHaveTextContent('+ Nueva')
    expect(screen.getByTestId('contador-bat')).toHaveTextContent('1')
  })
  it('reutilizada: cantidad «—»', () => {
    montar(aplicar(con13(), { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'reutilizada' }), 'bat', false)
    expect(screen.getByTestId('contador-bat')).toHaveTextContent('—')
    expect(screen.getByTestId('marca-bat')).toHaveTextContent('↺ Reutilizada')
  })
  it('guardada: «✓ Guardada …» a la derecha y fondo de guardada', () => {
    const e = aplicar(con13(), { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' })
    const g = { ...e, filas: e.filas.map((f) => (f.prefijo === 'bat' ? { ...f, guardada: { idRep: 'R1', fecha: '15/12 17:40' } } : f)) }
    montar(g, 'bat', false)
    expect(screen.getByTestId('linea-bat')).toHaveAttribute('data-estado', 'guardada')
    expect(screen.getByTestId('estado-bat')).toHaveTextContent('✓ Guardada 15/12 17:40')
  })
  it('sin SKU para el modelo: atenuada y no se abre aunque la pidan abierta', () => {
    const e = con13()
    const sinSku = e.filas.find((f) => f.opciones.length === 0)!
    const dispatch = vi.fn()
    render(<LineaComponente estado={e} fila={sinSku} dispatch={dispatch} onGuardarFila={vi.fn()} abierta onAlternar={vi.fn()} />)
    expect(screen.getByTestId(`linea-${sinSku.prefijo}`)).toHaveAttribute('data-estado', 'sinSku')
    expect(screen.getByTestId(`alternar-${sinSku.prefijo}`)).toBeDisabled()
    expect(screen.getByTestId(`alternar-${sinSku.prefijo}`)).toHaveAttribute('aria-expanded', 'false')
  })
})

describe('LineaComponente · abierta', () => {
  it('sin elegir: «+ Nueva» y «↺ Reutilizada»; cada uno despacha lo mismo que la fila de la tabla', async () => {
    const { dispatch } = montar(con13(), 'bat', true)
    await userEvent.click(screen.getByRole('button', { name: 'Nueva Batería' }))
    expect(dispatch).toHaveBeenCalledWith({ tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' })
    expect(screen.getByRole('button', { name: 'Reutilizada Batería' })).toBeInTheDocument()
    expect(screen.getByTestId('stock-bat')).toHaveTextContent('Stock 5')
  })
  it('con «Nueva»: SKU grande, previsión, «−» y «+», «× Volver atrás» y «✓ Guardar fila»', async () => {
    const { dispatch, onGuardarFila } = montar(aplicar(con13(), { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' }), 'bat', true)
    expect(screen.getByRole('combobox', { name: 'SKU de Batería' })).toHaveClass('h-11')
    expect(screen.getByTestId('stock-bat')).toHaveTextContent('5 → 4')
    await userEvent.click(screen.getByRole('button', { name: 'Sumar Batería' }))
    expect(dispatch).toHaveBeenCalledWith({ tipo: 'SUMAR', prefijo: 'bat' })
    await userEvent.click(screen.getByRole('button', { name: 'Volver atrás Batería' }))
    expect(dispatch).toHaveBeenCalledWith({ tipo: 'VOLVER', prefijo: 'bat' })
    await userEvent.click(screen.getByTestId('boton-derecho-bat'))
    expect(screen.getByTestId('boton-derecho-bat')).toHaveTextContent('✓ Guardar fila')
    expect(onGuardarFila).toHaveBeenCalledWith('bat')
  })
  it('«Añadir observación» abre la ventana de siempre y guarda con PONER_OBSERVACION', async () => {
    const { dispatch } = montar(con13(), 'bat', true)
    await userEvent.click(screen.getByRole('button', { name: /Añadir observación/ }))
    await userEvent.type(screen.getByRole('textbox'), 'Hinchada')
    await userEvent.click(screen.getByRole('button', { name: 'Guardar' }))
    expect(dispatch).toHaveBeenCalledWith({ tipo: 'PONER_OBSERVACION', prefijo: 'bat', texto: 'Hinchada' })
  })
  it('con observación: el texto entero y la papelera', async () => {
    const { dispatch } = montar(aplicar(con13(), { tipo: 'ELEGIR', prefijo: 'bat', eleccion: 'nueva' }, { tipo: 'PONER_OBSERVACION', prefijo: 'bat', texto: 'Hinchada y con golpe' }), 'bat', true)
    expect(screen.getByText('Hinchada y con golpe')).toBeInTheDocument()
    await userEvent.click(screen.getByRole('button', { name: 'Borrar observación de Batería' }))
    expect(dispatch).toHaveBeenCalledWith({ tipo: 'BORRAR_OBSERVACION', prefijo: 'bat' })
  })
  it('sin stock (bati14 en el 14): «Solicitar pieza» en vez de «+ Nueva»', () => {
    const e = reducir(estadoInicial(datosNuevo()), { tipo: 'CAMBIAR_MODELO', modelo: '14' })
    const fila = e.filas.find((f) => f.prefijo === 'bat')!
    render(<LineaComponente estado={e} fila={fila} dispatch={vi.fn()} onGuardarFila={vi.fn()} abierta onAlternar={vi.fn()} />)
    expect(screen.getByRole('button', { name: 'Solicitar pieza Batería' })).toBeInTheDocument()
    expect(screen.queryByRole('button', { name: 'Nueva Batería' })).not.toBeInTheDocument()
  })
})
```

(El nombre del botón de guardar de `DialogoObservacionFila` es el que tenga hoy: mirarlo en el fichero y usarlo tal cual. Si `con13()` no tiene ninguna fila sin SKU visible, montar la fila sin SKU desde `estadoInicial(datosNuevo())` antes de elegir modelo con un `agrupados` que tenga un tipo solo con SKU desactivados del 13, como en `FormularioReparacion.test.tsx`; explicarlo en el informe.)

- [ ] **Step 2: Ver que fallan** — `npx vitest run src/modules/taller/formulario/LineaComponente.test.tsx`. Expected: FAIL (no existe el módulo).

- [ ] **Step 3: Implementar** — crear `LineaComponente.tsx`:

```tsx
import { useState, type Dispatch } from 'react'
import { cn } from '@/shared/lib/utils'
import { ComboNavy } from '@/shared/ui/ComboNavy'
import { PREFIJO_CHASIS, PREFIJOS_CON_COLOR } from '../lib/colores'
import { DialogoObservacionFila } from './DialogoObservacionFila'
import { DialogoSolicitarPieza } from './DialogoSolicitarPieza'
import {
  botonDerecho, botonNueva, chasisResaltados, filaEditadaInvalida, marcaPieza, muestraEleccion, previsionStock, reutilizadaJuntoASolicitud,
  stockDe, type AccionFormulario, type BotonDerecho, type EstadoFormulario, type FilaEstado,
} from './estado'
import { TEXTO_SIN_COLOR, opcionesSku } from './opcionesSku'
import { CLASES_ESTADO, CLASES_MARCA, COLOR_TENDENCIA, TEXTO_MARCA, estadoDeFila } from './presentacionFila'
import { SubFilaAgotado } from './SubFilaAgotado'

type Props = {
  estado: EstadoFormulario
  fila: FilaEstado
  dispatch: Dispatch<AccionFormulario>
  onGuardarFila: (prefijo: string) => void
  abierta: boolean
  onAlternar: () => void
}

/** Botón grande del móvil (44 px). */
const CLASE_GRANDE = 'h-11 flex-1 cursor-pointer rounded-md border-[1.5px] bg-superficie text-[14px] font-bold disabled:cursor-default disabled:opacity-40'

/** El botón derecho de la fila cuando es una etiqueta: va en la línea cerrada, a la derecha. */
function etiquetaEstado(boton: BotonDerecho): { texto: string; clase: string } | null {
  switch (boton.tipo) {
    case 'guardada': return { texto: boton.texto, clase: 'text-recibido-text' }
    case 'enCamino': return { texto: '⚠ En camino', clase: 'text-tipo-reparacion-text' }
    case 'recibido': return { texto: '✓ Recibido', clase: 'text-recibido-text' }
    case 'yaReparado': return { texto: '✓  Ya reparado', clase: 'text-verde-ok' }
    default: return null
  }
}

/** Un componente del formulario en el móvil (spec 2026-12-15): una línea (nombre, marca, cantidad, estado) que al tocarla se
 *  abre con los controles apilados. No decide nada: lo mismo que `FilaComponente`, con los mismos selectores y `dispatch`. */
export function LineaComponente({ estado, fila, dispatch, onGuardarFila, abierta, onAlternar }: Props) {
  const [dialogoObservacion, setDialogoObservacion] = useState(false)
  const [dialogoSolicitar, setDialogoSolicitar] = useState(false)
  const { prefijo, nombre: tipo } = fila
  const estadoFila = estadoDeFila(fila)
  const sinSku = estadoFila === 'sinSku'
  const inerte = sinSku || estadoFila === 'guardada'
  const abiertaDeVerdad = abierta && !sinSku
  const invalida = fila.rol === 'editada' && filaEditadaInvalida(estado)
  const marca = marcaPieza(fila)
  const boton = botonDerecho(estado, fila)
  const etiqueta = etiquetaEstado(boton)
  const prevision = previsionStock(estado, fila)
  const stock = stockDe(fila)
  const nueva = fila.eleccion === 'nueva'
  const izquierda = botonNueva(estado, fila)
  const solicitar = () => (fila.idCom === null ? dispatch({ tipo: 'ELEGIR', prefijo, eleccion: 'nueva' }) : setDialogoSolicitar(true))
  const idDetalle = `detalle-${prefijo}`

  return (
    <div data-testid={`linea-${prefijo}`} data-estado={estadoFila}
      className={cn('border-b', CLASES_ESTADO[estadoFila], abiertaDeVerdad && 'bg-superficie shadow-[inset_4px_0_0_var(--color-azul-medio)]')}>
      <button type="button" data-testid={`alternar-${prefijo}`} aria-expanded={abiertaDeVerdad} aria-controls={abiertaDeVerdad ? idDetalle : undefined}
        disabled={sinSku} onClick={onAlternar}
        className="flex min-h-[52px] w-full cursor-pointer items-center gap-2 bg-transparent px-3 text-left disabled:cursor-default">
        <span className="min-w-0 flex-1 text-[14.5px] font-semibold text-texto-incidencia">{tipo}</span>
        {marca !== null && (
          <span data-testid={`marca-${prefijo}`} className={cn('rounded-xl px-2.5 py-0.5 text-[11px] font-bold whitespace-nowrap', CLASES_MARCA[marca.tipo])}>
            {TEXTO_MARCA[marca.tipo]}
          </span>
        )}
        <span data-testid={`contador-${prefijo}`}
          className={cn('w-7 text-center font-[family-name:Inter,system-ui,sans-serif] text-[20px]', invalida ? 'font-bold text-rojo-cancelar' : fila.cantidad > 0 || fila.eleccion !== null ? 'text-texto-incidencia' : 'text-gris-borde')}>
          {fila.eleccion === 'reutilizada' ? '—' : fila.cantidad}
        </span>
        {etiqueta !== null && (
          <span data-testid={`estado-${prefijo}`} className={cn('text-[11.5px] font-bold whitespace-pre', etiqueta.clase)}>{etiqueta.texto}</span>
        )}
        <span aria-hidden="true" className={cn('w-3.5 text-center text-[18px] text-gris-borde transition-transform', abiertaDeVerdad && 'rotate-90')}>›</span>
      </button>

      {abiertaDeVerdad && (
        <div id={idDetalle} className="flex flex-col gap-2.5 px-3 pt-1 pb-3.5">
          {muestraEleccion(fila) ? (
            <div className="flex gap-2">
              {izquierda === 'solicitar' ? (
                <button type="button" aria-label={`Solicitar pieza ${tipo}`} disabled={inerte} onClick={solicitar}
                  className={cn(CLASE_GRANDE, 'border-ambar bg-form-agotado-bg text-form-agotado-text')}>
                  Solicitar pieza
                </button>
              ) : (
                <button type="button" aria-label={`Nueva ${tipo}`} disabled={inerte || izquierda === 'deshabilitada'}
                  onClick={() => dispatch({ tipo: 'ELEGIR', prefijo, eleccion: 'nueva' })}
                  className={cn(CLASE_GRANDE, 'border-azul-noche text-azul-noche')}>
                  + Nueva
                </button>
              )}
              <button type="button" aria-label={`Reutilizada ${tipo}`} disabled={inerte || !fila.controles.reutilizado}
                onClick={() => dispatch({ tipo: 'ELEGIR', prefijo, eleccion: 'reutilizada' })}
                className={cn(CLASE_GRANDE, 'border-recibido-text text-recibido-text')}>
                ↺ Reutilizada
              </button>
            </div>
          ) : (
            <ComboNavy
              aria-label={`SKU de ${tipo}`}
              valor={fila.idCom === null ? null : String(fila.idCom)}
              opciones={opcionesSku(fila, prefijo === PREFIJO_CHASIS ? chasisResaltados(estado) : new Set())}
              onChange={(valor) => dispatch({ tipo: 'CAMBIAR_SKU', prefijo, idCom: Number(valor) })}
              textoVacio={PREFIJOS_CON_COLOR.includes(prefijo) && fila.opciones.length > 0 && fila.rol === 'normal' ? TEXTO_SIN_COLOR : '—'}
              ancho="full"
              grande
              visibles={8}
              disabled={inerte || !fila.controles.sku}
            />
          )}

          <div className="flex items-center gap-2.5">
            <span data-testid={`stock-${prefijo}`} className={cn('flex-1 text-[13px] text-azul-gris', prevision !== null && ['font-bold', COLOR_TENDENCIA[prevision.tendencia]])}>
              {`Stock ${prevision !== null ? prevision.texto : (stock ?? '—')}`}
            </span>
            {nueva && (
              <>
                <button type="button" aria-label={`Restar ${tipo}`} disabled={inerte || !fila.controles.menos} onClick={() => dispatch({ tipo: 'RESTAR', prefijo })}
                  className="size-11 cursor-pointer rounded-md bg-gris-disabled text-[20px] font-bold disabled:cursor-default disabled:opacity-35">−</button>
                <span className="min-w-7 text-center font-[family-name:Inter,system-ui,sans-serif] text-[22px]">{fila.cantidad}</span>
                <button type="button" aria-label={`Sumar ${tipo}`} disabled={inerte || !fila.controles.mas} onClick={() => dispatch({ tipo: 'SUMAR', prefijo })}
                  className="size-11 cursor-pointer rounded-md bg-gris-disabled text-[20px] font-bold disabled:cursor-default disabled:opacity-35">+</button>
              </>
            )}
          </div>

          {marca !== null && marca.quitar && !inerte && (
            <button type="button" aria-label={`Volver atrás ${tipo}`} onClick={() => dispatch({ tipo: 'VOLVER', prefijo })}
              className="min-h-11 cursor-pointer self-start bg-transparent px-0 text-[13px] text-azul-gris underline">
              × Volver atrás (la fila queda como al principio)
            </button>
          )}
          {reutilizadaJuntoASolicitud(fila) && (
            <button type="button" aria-label={`Reutilizada ${tipo}`} onClick={() => dispatch({ tipo: 'ELEGIR', prefijo, eleccion: 'reutilizada' })}
              className={cn(CLASE_GRANDE, 'flex-none border-recibido-text text-recibido-text')}>
              ↺ Reutilizada
            </button>
          )}

          <SubFilaAgotado estado={estado} fila={fila} dispatch={dispatch} />

          {fila.observacion === null ? (
            <button type="button" disabled={inerte || !fila.controles.observacion} onClick={() => setDialogoObservacion(true)}
              className="flex h-11 cursor-pointer items-center gap-1.5 self-start rounded-md bg-form-obs-bg px-3 text-[13px] text-gris-disabled disabled:cursor-default disabled:opacity-40">
              <img src="/editar.png" alt="" className="h-4 w-4" />
              Añadir observación
            </button>
          ) : (
            <div className="flex min-h-11 items-center gap-2">
              <span className="min-w-0 flex-1 text-[13.5px] break-words whitespace-pre-wrap text-texto-incidencia">{fila.observacion}</span>
              <button type="button" aria-label={`Borrar observación de ${tipo}`} disabled={inerte || !fila.controles.observacion}
                onClick={() => dispatch({ tipo: 'BORRAR_OBSERVACION', prefijo })}
                className="size-11 shrink-0 cursor-pointer bg-transparent disabled:cursor-default disabled:opacity-40">
                <img src="/borrar.png" alt="" className="mx-auto h-5 w-5" />
              </button>
            </div>
          )}

          {boton.tipo === 'guardarFila' && (
            <button type="button" data-testid={`boton-derecho-${prefijo}`} disabled={boton.deshabilitado} onClick={() => onGuardarFila(prefijo)}
              className="h-11 w-full cursor-pointer rounded-md bg-azul-noche text-[14px] font-bold text-superficie disabled:cursor-default disabled:opacity-50">
              {boton.texto}
            </button>
          )}
        </div>
      )}

      <DialogoObservacionFila
        abierto={dialogoObservacion}
        tipo={tipo}
        inicial={fila.observacion ?? ''}
        onGuardar={(texto) => { dispatch({ tipo: 'PONER_OBSERVACION', prefijo, texto }); setDialogoObservacion(false) }}
        onCancelar={() => setDialogoObservacion(false)}
      />
      <DialogoSolicitarPieza
        abierto={dialogoSolicitar}
        tipo={tipo}
        variante="sinStock"
        stock={0}
        inicial=""
        onConfirmar={(descripcion) => { dispatch({ tipo: 'CONFIRMAR_AGOTADO', prefijo, descripcion }); setDialogoSolicitar(false) }}
        onCancelar={() => setDialogoSolicitar(false)}
      />
    </div>
  )
}
```

(Los colores son los tokens de `src/shared/styles/tokens.css`; si alguno no existe con ese nombre —p. ej. `bg-gris-disabled`—, usar el que use `FilaComponente` para lo mismo y decirlo en el informe.)

- [ ] **Step 4: Ver que pasan** — `npx vitest run src/modules/taller/formulario/LineaComponente.test.tsx`. Expected: PASS.

- [ ] **Step 5: Lint y tipos** — `npx tsc -b && npx eslint src/modules/taller/formulario`. Expected: sin errores ni avisos nuevos.

- [ ] **Step 6: Commit**

```bash
git add src/modules/taller/formulario/LineaComponente.tsx src/modules/taller/formulario/LineaComponente.test.tsx
git commit -m "feat(movil): LineaComponente, un componente del formulario como línea que se abre"
```

---

### Task 5: La vista del móvil en el formulario

**Files:**
- Modify: `src/modules/taller/formulario/CabeceraFormulario.tsx`
- Create: `src/modules/taller/formulario/VistaMovilFormulario.tsx`
- Modify: `src/modules/taller/formulario/FormularioReparacion.tsx`
- Modify (solo `max-md:`): `OtrasAcciones.tsx`, `ZonaGuardar.tsx`, `SubFilaAgotado.tsx`, `DialogoObservacionFila.tsx`, `DialogoSolicitarPieza.tsx`, `DialogoDescripcionSolicitud.tsx`
- Test: `src/modules/taller/formulario/FormularioReparacion.movil.test.tsx`

**Interfaces:**
- Consumes: `useEsMovil()` (1.9.0); `simularMovil()` de `src/test/movil.ts`; `LineaComponente` (Task 4); `lineasAbiertasIniciales` (Task 3); `ComboNavy` `grande` (Task 2); `conRegistro` de `./test/handlers`; `renderConRouter`, `SESION_TEC` de `@/test/render`.
- Produces: `CabeceraFormulario` con prop opcional `movil?: boolean`; `VistaMovilFormulario` con `data-testid="formulario-movil"`. La Task 6 la prueba en Playwright.

- [ ] **Step 1: Tests que fallan** — crear `FormularioReparacion.movil.test.tsx`:

```tsx
import { cleanup, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest'
import { renderConRouter, SESION_TEC } from '@/test/render'
import { server } from '@/test/server'
import { simularMovil } from '@/test/movil'
import { FormularioReparacion } from './FormularioReparacion'
import { conRegistro, type EscenarioFormulario } from './test/handlers'
import { borradorEnReposo } from './useBorrador'

beforeEach(() => { simularMovil() })
afterEach(async () => {
  cleanup()
  await borradorEnReposo()
  vi.unstubAllGlobals()
})

function abrir(escenario: EscenarioFormulario = { modeloTelefono: '13' }) {
  const onCerrar = vi.fn()
  const { handlers, llamadas } = conRegistro(escenario)
  server.use(...handlers)
  renderConRouter([{ path: '/', element: <FormularioReparacion modo="nuevo" idAsignacion="A20260916_1" onCerrar={onCerrar} /> }], { sesion: SESION_TEC, ruta: '/' })
  return { onCerrar, llamadas }
}

describe('FormularioReparacion en el móvil', () => {
  it('pinta la vista del móvil: líneas, sin la tabla ni la cabecera de columnas', async () => {
    abrir()
    expect(await screen.findByTestId('formulario-movil')).toBeInTheDocument()
    expect(screen.queryByTestId('formulario-marco')).not.toBeInTheDocument()
    expect(screen.queryByText('Unit (+/-)')).not.toBeInTheDocument()
    expect(screen.queryByText('Filtrar por modelo:')).not.toBeInTheDocument()
    expect(screen.getByRole('combobox', { name: 'Filtrar por modelo' })).toHaveClass('h-11')
    expect(screen.getAllByTestId(/^linea-/).map((l) => l.getAttribute('data-testid'))).toEqual(['linea-bat', 'linea-cha', 'linea-lcd', 'linea-cam'])
    expect(screen.queryByTestId(/^fila-/)).not.toBeInTheDocument()
  })

  it('abrir la batería, «+ Nueva», «+» y «✓ Guardar fila» guardan la fila como en el escritorio', async () => {
    const { llamadas } = abrir()
    await userEvent.click(await screen.findByTestId('alternar-bat'))
    await userEvent.click(screen.getByRole('button', { name: 'Nueva Batería' }))
    await userEvent.click(screen.getByRole('button', { name: 'Sumar Batería' }))
    expect(screen.getByTestId('contador-bat')).toHaveTextContent('2')
    await userEvent.click(screen.getByTestId('boton-derecho-bat'))
    await waitFor(() => expect(llamadas.some((l) => l.metodo === 'POST' && l.ruta.endsWith('/filas'))).toBe(true))
    expect(await screen.findByTestId('estado-bat')).toHaveTextContent('✓ Guardada')
    expect(screen.getByTestId('zona-guardar')).toBeInTheDocument()
  })

  it('tocar otra vez la línea la cierra; varias pueden estar abiertas', async () => {
    abrir()
    await userEvent.click(await screen.findByTestId('alternar-bat'))
    await userEvent.click(screen.getByTestId('alternar-cam'))
    expect(screen.getByTestId('alternar-bat')).toHaveAttribute('aria-expanded', 'true')
    expect(screen.getByTestId('alternar-cam')).toHaveAttribute('aria-expanded', 'true')
    await userEvent.click(screen.getByTestId('alternar-bat'))
    expect(screen.getByTestId('alternar-bat')).toHaveAttribute('aria-expanded', 'false')
  })

  it('sin modelo: «Selecciona un modelo de iPhone para continuar»', async () => {
    abrir({})
    expect(await screen.findByText('Selecciona un modelo de iPhone para continuar')).toBeInTheDocument()
    expect(screen.queryByTestId(/^linea-/)).not.toBeInTheDocument()
  })

  it('la ✕ cierra (onCerrar)', async () => {
    const { onCerrar } = abrir()
    await userEvent.click(await screen.findByRole('button', { name: 'Cerrar formulario' }))
    expect(onCerrar).toHaveBeenCalled()
  })

  it('girar a escritorio (≥ 768 px) vuelve a la tabla sin perder lo elegido', async () => {
    const { cambiar } = simularMovil()
    abrir()
    await userEvent.click(await screen.findByTestId('alternar-bat'))
    await userEvent.click(screen.getByRole('button', { name: 'Nueva Batería' }))
    act(() => cambiar(false))
    expect(await screen.findByTestId('formulario-marco')).toBeInTheDocument()
    expect(screen.getByTestId('contador-bat')).toHaveTextContent('1')
  })
})
```

(Añadir `act` al `import` de `@testing-library/react`. Si `modeloTelefono: '13'` no deja el modelo puesto en `handlers.ts`, elegirlo con el combo como `elegirModelo` de `FormularioReparacion.test.tsx`; explicarlo en el informe.)

- [ ] **Step 2: Ver que fallan** — `npx vitest run src/modules/taller/formulario/FormularioReparacion.movil.test.tsx`. Expected: FAIL (no hay `formulario-movil`).

- [ ] **Step 3: `CabeceraFormulario` con `movil`** — sacar las tres bandas (conflicto, incidencia, borrador) a una función interna `Bandas({ estado, conflicto })` con **el mismo marcado** que hoy, y pintarla en las dos ramas. Añadir `movil?: boolean` a `Props`. Si `movil`:

```tsx
    return (
      <>
        <div className="bg-form-barra-bg px-3 pt-2 pb-2.5">
          <div className="flex items-center gap-2">
            <span className="min-w-0 flex-1 text-[14px] font-bold whitespace-pre-wrap text-azul-medio">{etiquetaImei(estado)}</span>
            <button type="button" aria-label="Cerrar formulario" onClick={onCerrar} className="size-11 shrink-0 cursor-pointer text-[20px] leading-none font-bold text-azul-gris">
              ✕
            </button>
          </div>
          <div className="mt-1.5">
            <ComboNavy
              aria-label="Filtrar por modelo"
              valor={estado.modelo}
              opciones={estado.modelos.map((m) => ({ valor: m, etiqueta: traducirModelo(m) }))}
              onChange={(modelo) => dispatch({ tipo: 'CAMBIAR_MODELO', modelo })}
              textoVacio="— Selecciona modelo —"
              ancho="full"
              grande
              disabled={estado.modeloBloqueado}
            />
          </div>
        </div>
        <Bandas estado={estado} conflicto={conflicto} />
      </>
    )
```

La rama de escritorio queda exactamente igual (solo cambia que sus bandas salen de `Bandas`).

- [ ] **Step 4: `VistaMovilFormulario`** — crear `VistaMovilFormulario.tsx`:

```tsx
import { useState, type Dispatch } from 'react'
import { CabeceraFormulario } from './CabeceraFormulario'
import { filaVisible, filasVisibles, type AccionFormulario, type EstadoFormulario } from './estado'
import { LineaComponente } from './LineaComponente'
import { lineasAbiertasIniciales } from './lineasAbiertas'
import { OtrasAcciones } from './OtrasAcciones'
import { ZonaGuardar } from './ZonaGuardar'

type Props = {
  estado: EstadoFormulario
  dispatch: Dispatch<AccionFormulario>
  conflicto: string | null
  onCerrar: () => void
  onGuardarFila: (prefijo: string) => void
  onGuardarAccion: (id: number) => void
  onPulsarGuardar: () => void
}

type Abiertas = { modelo: string | null; prefijos: Set<string> }

/** El formulario en el móvil (spec 2026-12-15): cabecera arriba, lista de componentes que se abren, «Otras acciones» y la zona
 *  de guardar abajo, fija. Mismo estado y mismas funciones que la tabla. Lo único suyo es qué líneas están abiertas; al cambiar
 *  de modelo se vuelve a calcular (las de antes se olvidan). */
export function VistaMovilFormulario({ estado, dispatch, conflicto, onCerrar, onGuardarFila, onGuardarAccion, onPulsarGuardar }: Props) {
  const [abiertas, setAbiertas] = useState<Abiertas>(() => ({ modelo: estado.modelo, prefijos: lineasAbiertasIniciales(estado) }))
  let actuales = abiertas
  if (abiertas.modelo !== estado.modelo) {
    // Patrón «ajustar el estado al cambiar una prop» de React: se recalcula durante el render, sin efecto.
    actuales = { modelo: estado.modelo, prefijos: lineasAbiertasIniciales(estado) }
    setAbiertas(actuales)
  }
  const alternar = (prefijo: string) =>
    setAbiertas((a) => {
      const prefijos = new Set(a.prefijos)
      if (prefijos.has(prefijo)) prefijos.delete(prefijo)
      else prefijos.add(prefijo)
      return { ...a, prefijos }
    })

  return (
    <div data-testid="formulario-movil" className="flex min-h-0 w-full flex-1 flex-col">
      <CabeceraFormulario estado={estado} conflicto={conflicto} dispatch={dispatch} onCerrar={onCerrar} movil />
      <div data-testid="formulario-cuerpo" className="flex min-h-0 flex-1 flex-col overflow-x-hidden overflow-y-auto">
        {filasVisibles(estado) ? (
          estado.filas.filter((fila) => filaVisible(estado, fila)).map((fila) => (
            <LineaComponente key={fila.prefijo} estado={estado} fila={fila} dispatch={dispatch} onGuardarFila={onGuardarFila}
              abierta={actuales.prefijos.has(fila.prefijo)} onAlternar={() => alternar(fila.prefijo)} />
          ))
        ) : (
          <p className="px-4 py-10 text-center text-[14px] text-azul-gris">Selecciona un modelo de iPhone para continuar</p>
        )}
        <OtrasAcciones estado={estado} dispatch={dispatch} onGuardarAccion={onGuardarAccion} />
      </div>
      <ZonaGuardar estado={estado} onPulsar={onPulsarGuardar} />
    </div>
  )
}
```

(Si el lint de React se queja del `setAbiertas` durante el render, cambiarlo por `key={estado.modelo ?? ''}` en el `<VistaMovilFormulario>` de `FormularioReparacion` y quitar el campo `modelo`; decirlo en el informe.)

- [ ] **Step 5: `FormularioReparacion` elige la vista** — en `FormularioCargado`:
  - `import { useEsMovil } from '@/shared/lib/movil'` e `import { VistaMovilFormulario } from './VistaMovilFormulario'`;
  - `const movil = useEsMovil()` al principio (antes del `return`, junto a los demás hooks);
  - en `DialogContent`, `className={movil ? CLASES_DIALOGO_MOVIL : '<la cadena de hoy, sin tocar>'}` con, a nivel de módulo:

```ts
/** Móvil: el diálogo a toda la pantalla (sin los 48 px de margen ni el ancho mínimo de la tabla) y sin desplazarse de lado. */
const CLASES_DIALOGO_MOVIL = 'flex h-dvh max-h-dvh w-full max-w-none flex-col gap-0 overflow-hidden rounded-none border-0 bg-fondo-vista p-0'
```

  - detrás de `<DialogTitle …/>`: `{movil ? <VistaMovilFormulario estado={estado} dispatch={dispatch} conflicto={conflicto} onCerrar={cerrar} onGuardarFila={guardado.guardarFila} onGuardarAccion={guardado.guardarAccion} onPulsarGuardar={guardado.pulsarGuardar} /> : ( <el div formulario-marco de hoy, sin tocar> )}`;
  - las guardias (`GuardiaSalida` / `GuardiaAtras`) se quedan como están, fuera de la condición.

- [ ] **Step 6: Clases `max-md:`** (no cambian nada en el escritorio):
  - `OtrasAcciones.tsx`: la caja de líneas, `max-md:max-h-none`; cada línea (`data-testid="accion-…"`), `max-md:flex-wrap`; el `input`, `max-md:h-11 max-md:basis-full max-md:text-[16px]`; «✓ Guardar»/«✓ Confirmar», `max-md:h-10 max-md:flex-1 max-md:text-[13.5px]`; la papelera, `max-md:size-10`; «+ Añadir acción» y «+ Cerrar», `max-md:h-11 max-md:text-[13.5px]`.
  - `ZonaGuardar.tsx`: el `div`, `max-md:px-3 max-md:pb-4`; el `BotonPrimario`, `max-md:h-12 max-md:w-full max-md:text-[15px]`.
  - `SubFilaAgotado.tsx`: el `div`, `max-md:flex-col max-md:items-start max-md:rounded-md max-md:px-2.5 max-md:py-2 max-md:pl-2.5`; el texto, `max-md:text-[12.5px]`; el botón de solicitar, `max-md:h-10 max-md:text-[13px]`.
  - `DialogoObservacionFila.tsx`, `DialogoSolicitarPieza.tsx`, `DialogoDescripcionSolicitud.tsx`: el `textarea`, `max-md:text-[16px]`.

- [ ] **Step 7: Ver que pasan** — `npx vitest run src/modules/taller/formulario`. Expected: PASS los nuevos y **los de antes sin cambios**.

- [ ] **Step 8: Suite** — `npm run check` (o `npx vitest run --testTimeout=60000 --maxWorkers=3` si hay fallos por tiempo). Expected: como la línea base más los tests nuevos.

- [ ] **Step 9: Escritorio intacto** — `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.9.0 npx playwright test -c playwright.local.config.ts escritorio-intacto`. Expected: **66 passed**, 0 píxeles.

- [ ] **Step 10: Commit**

```bash
git add src/modules/taller/formulario
git commit -m "feat(movil): el formulario de reparación en el móvil (lista de componentes que se abren, cabecera y zona de guardar)"
```

---

### Task 6: Playwright en el móvil

**Files:**
- Create: `tests/local/movil-formulario.spec.ts`

**Interfaces:**
- Consumes: `prepararApiFalsa`, `esperarCarga` de `./apiFalsa`; `PENDIENTES`; `FORMULARIO`, `RUTA_FORMULARIO`, `ASIGNACION_FORMULARIO` (Task 1).

- [ ] **Step 1: Escribir las pruebas** — crear `tests/local/movil-formulario.spec.ts`:

```ts
import { expect, test, type Page } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'
import { ASIGNACION_FORMULARIO, FORMULARIO, RUTA_FORMULARIO } from './formularioFalso'
import { PENDIENTES } from './pendientesFalsos'

test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })

/** Lo que sobra de lado en el diálogo y en el cuerpo del formulario (0 = no se desborda). */
async function desborde(page: Page) {
  return page.evaluate(() => {
    const medir = (el: Element | null) => (el ? el.scrollWidth - el.clientWidth : -1)
    return { dialogo: medir(document.querySelector('[role="dialog"]')), cuerpo: medir(document.querySelector('[data-testid="formulario-cuerpo"]')) }
  })
}

test.describe('Formulario de reparación en el móvil', () => {
  test.beforeEach(async ({ page }) => {
    await prepararApiFalsa(page, { sesion: 'tecnico', pendientes: PENDIENTES, formulario: FORMULARIO })
  })

  test('desde Pendientes, «Añadir reparación» abre la vista del móvil sin desbordar', async ({ page }) => {
    await page.goto('/reparaciones/pendientes')
    await esperarCarga(page)
    await page.getByRole('article', { name: `Asignación ${ASIGNACION_FORMULARIO.idRep}` }).getByRole('button', { name: 'Añadir reparación' }).click()
    await expect(page.getByTestId('formulario-movil')).toBeVisible()
    await expect(page.getByTestId('formulario-marco')).toHaveCount(0)
    await expect(page.getByTestId('linea-bat')).toBeVisible()
    expect(await desborde(page)).toEqual({ dialogo: 0, cuerpo: 0 })
  })

  test('abrir la batería, «+ Nueva», «+» y «✓ Guardar fila» manda la fila; sale «Terminar asignación»', async ({ page }) => {
    await page.goto(RUTA_FORMULARIO)
    await page.getByTestId('alternar-bat').click()
    await page.getByRole('button', { name: 'Nueva Batería' }).click()
    await page.getByRole('button', { name: 'Sumar Batería' }).click()
    await expect(page.getByTestId('contador-bat')).toHaveText('2')
    const peticion = page.waitForRequest((r) => r.method() === 'POST' && /\/api\/reparaciones\/[^/]+\/filas$/.test(new URL(r.url()).pathname))
    await page.getByTestId('boton-derecho-bat').click()
    await peticion
    await expect(page.getByTestId('estado-bat')).toContainText('✓ Guardada')
    await expect(page.getByTestId('zona-guardar').getByRole('button', { name: 'Terminar asignación' })).toBeVisible()
    expect(await desborde(page)).toEqual({ dialogo: 0, cuerpo: 0 })
  })

  test('los botones miden al menos 44 px y los campos de texto van a 16 px (sin zoom en el iPhone)', async ({ page }) => {
    await page.goto(RUTA_FORMULARIO)
    await page.getByTestId('alternar-bat').click()
    for (const nombre of ['Nueva Batería', 'Reutilizada Batería']) {
      const caja = await page.getByRole('button', { name: nombre }).boundingBox()
      expect(caja!.height).toBeGreaterThanOrEqual(44)
    }
    expect((await page.getByRole('combobox', { name: 'Filtrar por modelo' }).boundingBox())!.height).toBeGreaterThanOrEqual(44)
    await page.getByRole('button', { name: '+ Añadir acción' }).click()
    const accion = page.getByRole('textbox', { name: 'Descripción de la acción 1' })
    expect(await accion.evaluate((el) => getComputedStyle(el).fontSize)).toBe('16px')
    await page.getByRole('button', { name: /Añadir observación/ }).first().click()
    const obs = page.getByRole('dialog').last().getByRole('textbox')
    expect(await obs.evaluate((el) => getComputedStyle(el).fontSize)).toBe('16px')
  })

  test('la ✕ vuelve a Pendientes', async ({ page }) => {
    await page.goto(RUTA_FORMULARIO)
    await page.getByRole('button', { name: 'Cerrar formulario' }).click()
    await expect(page).toHaveURL(/\/reparaciones\/pendientes$/)
    await expect(page.getByTestId('formulario-movil')).toHaveCount(0)
  })
})
```

- [ ] **Step 2: Pasarlas** — `npx playwright test -c playwright.local.config.ts movil-formulario`. Expected: 4 passed. Si alguna falla, ver si es la prueba o la web; arreglar la web si el fallo es de la vista (no ajustar la prueba para que pase).

- [ ] **Step 3: Comprobar que pueden fallar** — quitar un momento `max-md:text-[16px]` del `input` de `OtrasAcciones` y ver que la tercera falla; meter un momento un `div` de 2000 px en `VistaMovilFormulario` y ver que la primera y la segunda fallan. Devolverlo todo y volver a pasarlas. Anotar el RED/GREEN en el informe.

- [ ] **Step 4: Captura** — guardar `page.screenshot` de la segunda prueba (antes de «✓ Guardar fila», con la batería abierta) en el scratchpad de la sesión como `formulario-movil-real.png` y abrirla con Read: tiene que parecerse al prototipo.

- [ ] **Step 5: Todas las locales** — `npx playwright test -c playwright.local.config.ts`. Expected: todo verde (la visual se salta sin `ESCRITORIO_REF`).

- [ ] **Step 6: Commit**

```bash
git add tests/local/movil-formulario.spec.ts
git commit -m "test(movil): el formulario de reparación en el móvil con Playwright (abrir, elegir, guardar, 44 px, 16 px, sin desborde)"
```

---

### Task 7: Número, documentación y verificación (cuando Imad decida el número)

**No empezar hasta que Imad diga el número** (`X.Y.Z` abajo). Antes, `git fetch` en los tres repos y mirar tags y `Apuntes/versiones.md`: que el número siga libre.

**Files:**
- Modify: `package.json`, `package-lock.json`, `CHANGELOG.md` (web)
- Modify (raíz, worktree `C:/Users/dev/Documents/wt/docs-movil-formulario`): `docs/modulos/web-en-el-movil.md`, y el spec y este plan si dicen otro número

- [ ] **Step 1:** `npm version X.Y.Z --no-git-tag-version`.

- [ ] **Step 2: CHANGELOG** — encima de la entrada más reciente:

```markdown
## [X.Y.Z] - 2026-12-DD — Móvil: el formulario de reparación

- En el móvil (pantallas de menos de 768 px), el formulario de reparación (el de «Añadir reparación» y «Añadir glass» desde
  Pendientes, y el de «Editar» desde el Historial y los IMEIs) es una **lista de componentes**: cada uno en una línea con su
  cantidad, la marca de la pieza y su estado. Al tocar una línea se abre ahí mismo con «+ Nueva» / «↺ Reutilizada» (o
  «Solicitar pieza»), el SKU, el stock con su previsión, − y +, la observación y «✓ Guardar fila».
- La cabecera (IMEI, ✕ y modelo) queda arriba y «Terminar asignación» / «Guardar cambios» abajo, fijos. Los campos de texto van
  a 16 px para que el iPhone no haga zoom.
- En el ordenador no cambia nada (la prueba visual de escritorio ahora incluye el formulario abierto).
```

- [ ] **Step 3: Doc del módulo** — en `docs/modulos/web-en-el-movil.md` (raíz), tabla «Pantallas adaptadas», fila nueva: `| Formulario de reparación (Añadir y Editar): lista de componentes que se abren (LineaComponente), cabecera y zona de guardar fijas | X.Y.Z |`; en «Dónde está», `VistaMovilFormulario` y `LineaComponente` (`src/modules/taller/formulario/`), `ComboNavy` `grande` y `tests/local/movil-formulario.spec.ts`; en «Specs», `2026-12-15-movil-formulario-design.md`. Commit en la raíz: `docs(movil): el formulario de reparación en la lista de pantallas adaptadas (X.Y.Z)`.

- [ ] **Step 4: Verificación completa**

```bash
npm run check
npx playwright test -c playwright.local.config.ts
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.9.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```

Expected: `check` con el único fallo de `PedidosFiltros`; todas las pruebas locales en verde; la visual, 66 passed. (Si mientras tanto entró otra versión en `main`, mergearla en la rama antes, sacar referencia nueva desde ese `main` y repetir.)

- [ ] **Step 5: Commit web** — `git add package.json package-lock.json CHANGELOG.md && git commit -m "chore: X.Y.Z (móvil: el formulario de reparación)"`

- [ ] **Step 6: Registro y parar** — `Apuntes/versiones.md`, la línea del formulario en el móvil pasa a `X.Y.Z`: «**En rama, hecha (fecha)**: web `<hash>`, raíz `<hash>`; check y pruebas locales en verde; visual de escritorio 66/66». No merge, push ni tag sin confirmación.
