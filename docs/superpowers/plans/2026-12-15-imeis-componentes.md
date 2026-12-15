# IMEIs: componentes en la celda «Trabajos» (1.10.0): plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que la celda «Trabajos» del maestro de IMEIs enseñe, en una segunda línea, los componentes usados, con tooltip del desglose por trabajo y ventana al pulsar; y que «N Rep» cuente reparaciones, no filas de pieza.

**Architecture:** todo en la web. La lógica pura (recuento por IDs distintos, piezas juntadas, desglose por trabajo) va en `modules/taller/lib/grupoImei.ts`; la celda es un componente nuevo `CeldaTrabajos.tsx` (botón de dos líneas + `Tooltip` de Radix + `mostrarTexto` de `AlertaProvider`); `ImeisPage.tsx` solo la enchufa y cambia el texto de «Copiar celda». El servidor no cambia: el historial ya trae una fila por pieza con `tipoComponente`, `esReutilizado` y `observaciones`.

**Tech Stack:** React 19, TypeScript, Tailwind 4, Radix (`radix-ui`, vía `@/shared/ui/tooltip`), TanStack Table (vía `DataTable`), Vitest + Testing Library + MSW, Playwright (prueba visual local).

**Spec:** `docs/superpowers/specs/2026-12-15-imeis-componentes-design.md` (raíz). Prototipo aprobado (opción A): `docs/superpowers/specs/assets/2026-12-15-imeis-componentes-prototipo.html`.

## Global Constraints

- Versión **1.10.0**, solo web. El servidor no cambia.
- Recuento: `countRep`, `countGlass`, `countPul` = **IDs (`idRep`) distintos** de cada tipo. `incAbiertas` no cambia (sigue contando filas).
- Segunda línea: 10,5 px (`text-[10.5px]`), `text-azul-gris`, con `CREMA_EN_FILA_SELECCIONADA`; piezas separadas por `, `; repetidas con ` ×N`; reutilizada aparte, en cursiva, con ` (reut.)`; reparaciones sin ninguna pieza: «sin piezas» en cursiva; sin reparaciones: no hay segunda línea.
- Orden: trabajos por `fechaAsig` ascendente (sin fecha al final, orden estable); piezas en el orden de sus trabajos y, dentro de uno, en el que llegan.
- Tooltip: siempre (quepa o no), `delayDuration` 400 ms, `disableHoverableContent`. Cabecera de cada trabajo: `<Reparación|Glass|Pulido> · dd/MM/yyyy · <técnico>` + ` · incidencia abierta` si la tiene; en reparaciones, línea de piezas con ` (reutilizada)` y, en las `otro…`, ` — «<observaciones>»`; sin piezas, `sin piezas`.
- Clic en la celda: `mostrarTexto('Trabajos de <IMEI>', <desglose en texto>)`.
- «Copiar celda» de Trabajos: `<recuento>` + (` — <piezas>` si hay segunda línea).
- Ningún ancho fijo nuevo. El alto de fila sigue en 44 px.
- Prueba visual de escritorio contra la 1.8.0: 0 píxeles de diferencia.
- Datos de prueba siempre inventados. Commits **sin** línea `Co-Authored-By`. Rama `dev_imeis_componentes` en la web. **No** se hace merge, push ni tag sin confirmación de Imad.
- Comandos desde `gestion-reparaciones-web` del worktree, con Bash (Git Bash).

## Ficheros

| Fichero | Qué hace |
|---|---|
| `src/modules/taller/lib/grupoImei.ts` | Recuento por IDs distintos; `trabajosDe`, `piezasResumen`, `textoPiezas`, `cabeceraTrabajo`, `piezasTrabajo`, `textoDesglose`, `textoCopiarTrabajos` |
| `src/modules/taller/lib/grupoImei.test.ts` | Pruebas de lo anterior |
| `src/modules/taller/imeis/CeldaTrabajos.tsx` (nuevo) | La celda de dos líneas, el tooltip y el clic |
| `src/modules/taller/imeis/CeldaTrabajos.test.tsx` (nuevo) | Pruebas de la celda sola |
| `src/modules/taller/imeis/ImeisPage.tsx` | Enchufa la celda y el texto de «Copiar celda» |
| `src/modules/taller/imeis/ImeisPage.test.tsx` | Pruebas de pantalla |
| `src/modules/taller/imeis/csvImeis.test.ts` | «Reparaciones» cuenta reparaciones |
| `package.json`, `package-lock.json`, `CHANGELOG.md`, `docs/paridad/imeis.md` | 1.10.0 |
| Raíz: `docs/modulos/taller-imeis.md` (nuevo), `docs/README.md` | Documento del módulo |

---

### Task 0: Worktree, rama y referencia visual

**Files:** ninguno (preparación).

- [ ] **Step 1: Crear el worktree de la web desde `main` actualizado**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch origin
git worktree add -b dev_imeis_componentes ../../wt/web-imeis-componentes origin/main
cd ../../wt/web-imeis-componentes
npm ci
```

Expected: worktree en `C:/Users/dev/Documents/wt/web-imeis-componentes`, rama `dev_imeis_componentes`, `package.json` en `1.8.0` (o superior si otra sesión ha mergeado: entonces avisar).

- [ ] **Step 2: Comprobar que la suite está como en `main`**

Run: `npm test 2>&1 | tail -5`
Expected: todo verde salvo, como mucho, el fallo conocido de `PedidosFiltros` («<2 caracteres»). Apuntar el número de tests.

- [ ] **Step 3: Sacar la referencia visual de la 1.8.0 (si no existe ya)**

Si no existe `C:/Users/dev/Documents/capturas-escritorio/v1.8.0`:

```bash
cd /c/Users/dev/Documents/wt
git -C /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web worktree add ../../wt/ref-escritorio-v180 v1.8.0
cd ref-escritorio-v180 && npm ci
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.8.0 npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
```

Expected: 45 capturas en `capturas-escritorio/v1.8.0`. Después, quitar el worktree de referencia: `git -C /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web worktree remove ../../wt/ref-escritorio-v180`.

---

### Task 1: El recuento cuenta trabajos, no filas

**Files:**
- Modify: `src/modules/taller/lib/grupoImei.ts` (función `construir`)
- Test: `src/modules/taller/lib/grupoImei.test.ts`, `src/modules/taller/imeis/csvImeis.test.ts`

**Interfaces:**
- Produces: `GrupoImei.countRep/countGlass/countPul` = nº de `idRep` distintos de cada tipo (mismo tipo `number`).

- [ ] **Step 1: Escribir las pruebas que fallan**

En `grupoImei.test.ts`, dentro de `describe('grupoImei (calco de GrupoImei)', …)`, añadir:

```ts
  it('1.10.0: cuenta trabajos, no filas: una reparación con dos piezas es «1 Rep»', () => {
    const [g] = agruparPorImei([
      rr('R20261202_3', { tipoComponente: 'lcdi13' }),
      rr('R20261202_3', { tipoComponente: 'bati13' }),
      rr('G20261203_1'),
    ])
    expect(g.countRep).toBe(1)
    expect(g.countGlass).toBe(1)
    expect(resumenTipos(g)).toBe('1 Rep · 1 Glass')
  })
```

En `csvImeis.test.ts`, al final:

```ts
describe('CSV agrupado_resumen: «Reparaciones» (1.10.0)', () => {
  it('cuenta reparaciones, no filas de pieza', () => {
    const [g] = agruparPorImei([
      resumen({ idRep: 'R20261202_3', imei: '350000000000011', tipoComponente: 'lcdi13' }),
      resumen({ idRep: 'R20261202_3', imei: '350000000000011', tipoComponente: 'bati13' }),
    ])
    // Columnas: IMEI, Modelo, Capacidad, Color, Primera, Última, Reparaciones (índice 6)
    expect(filaResumen(g)[6]).toBe('1')
  })
})
```

- [ ] **Step 2: Ejecutarlas y ver que fallan**

Run: `npx vitest run src/modules/taller/lib/grupoImei.test.ts src/modules/taller/imeis/csvImeis.test.ts`
Expected: FAIL: `expected 2 to be 1` y `expected '2' to be '1'`.

- [ ] **Step 3: Cambiar el recuento en `construir`**

En `grupoImei.ts`, sustituir el principio de `construir`:

```ts
function construir(imei: string, trabajos: ReparacionResumen[]): GrupoImei {
  let countRep = 0, countGlass = 0, countPul = 0
  for (const t of trabajos) {
    const tipo = tipoDe(t.idRep)
    if (tipo === 'GLASS') countGlass++
    else if (tipo === 'PULIDO') countPul++
    else countRep++
  }
```

por:

```ts
function construir(imei: string, trabajos: ReparacionResumen[]): GrupoImei {
  // 1.10.0: el historial de reparaciones trae una fila por pieza; se cuentan los trabajos (ID distintos), no las filas.
  const ids = { REPARACION: new Set<string>(), GLASS: new Set<string>(), PULIDO: new Set<string>() }
  for (const t of trabajos) ids[tipoDe(t.idRep)].add(t.idRep)
  const countRep = ids.REPARACION.size, countGlass = ids.GLASS.size, countPul = ids.PULIDO.size
```

El resto de `construir` no cambia (sigue devolviendo `countRep`, `countGlass`, `countPul`).

- [ ] **Step 4: Ejecutar las pruebas y ver que pasan**

Run: `npx vitest run src/modules/taller/lib/grupoImei.test.ts src/modules/taller/imeis/csvImeis.test.ts`
Expected: PASS (también las de antes: `'2 Rep'` con `R20260630_1` y `R20260630_2` sigue valiendo, son dos IDs).

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/lib/grupoImei.ts src/modules/taller/lib/grupoImei.test.ts src/modules/taller/imeis/csvImeis.test.ts
git commit -m "fix(imeis): N Rep cuenta reparaciones, no filas de pieza (tambien en el CSV agrupado_resumen)"
```

---

### Task 2: Piezas y desglose de un grupo (lógica pura)

**Files:**
- Modify: `src/modules/taller/lib/grupoImei.ts` (añadir al final)
- Test: `src/modules/taller/lib/grupoImei.test.ts`

**Interfaces:**
- Consumes: `GrupoImei` (Task 1), `tipoDe`/`TIPO_TRABAJO`/`TipoTrabajo` de `@/shared/lib/tipoTrabajo`, `formatear` de `@/shared/lib/fechas`.
- Produces (exportados desde `grupoImei.ts`):
  - `type PiezaTrabajo = { tipo: string; reutilizada: boolean; nota: string | null }`
  - `type TrabajoDesglose = { idRep: string; tipo: TipoTrabajo; fechaAsig: string | null; tecnico: string; incidenciaAbierta: boolean; piezas: PiezaTrabajo[] }`
  - `type PiezaResumen = { tipo: string; reutilizada: boolean; veces: number }`
  - `trabajosDe(g: GrupoImei): TrabajoDesglose[]`
  - `piezasResumen(g: GrupoImei): PiezaResumen[]`
  - `textoPieza(p: PiezaResumen): string`
  - `textoPiezas(g: GrupoImei): string` (`''` sin reparaciones; `'sin piezas'` si las hay sin piezas)
  - `cabeceraTrabajo(t: TrabajoDesglose): string`
  - `piezasTrabajo(t: TrabajoDesglose): string`
  - `textoDesglose(g: GrupoImei): string`
  - `textoCopiarTrabajos(g: GrupoImei): string`

- [ ] **Step 1: Escribir las pruebas que fallan**

En `grupoImei.test.ts`, cambiar el import:

```ts
import {
  agruparPorImei, movilDe, ordenarPorActividad, piezasResumen, resumenTipos, textoCopiarTrabajos, textoDesglose, textoPiezas, trabajosDe,
} from './grupoImei'
```

y añadir al final del fichero:

```ts
describe('componentes del grupo (1.10.0)', () => {
  // Fechas en UTC (como las manda el servidor); a las 09:00 UTC sigue siendo el mismo día en Madrid.
  const g14 = () => agruparPorImei([
    rr('G20261211_2', { fechaAsig: '2026-12-11T09:00:00', nombreTecnico: 'Técnico C' }),
    rr('R20261209_1', { fechaAsig: '2026-12-09T09:00:00', nombreTecnico: 'Técnico A', tipoComponente: 'lcdi14pro', esReutilizado: true }),
    rr('R20261128_7', { fechaAsig: '2026-11-28T09:00:00', nombreTecnico: 'Técnico B', tipoComponente: 'lcdi14pro' }),
  ])[0]

  it('trabajosDe junta las filas de una reparación y ordena por asignación (sin fecha al final)', () => {
    const [g] = agruparPorImei([
      rr('P1', { fechaAsig: null, nombreTecnico: 'Técnico D' }),
      rr('R2', { fechaAsig: '2026-12-10T09:00:00', tipoComponente: 'lcdi15', nombreTecnico: 'Técnico A' }),
      rr('R2', { fechaAsig: '2026-12-10T09:00:00', tipoComponente: 'bati15', nombreTecnico: 'Técnico A', esIncidencia: true, esResuelto: false }),
      rr('G1', { fechaAsig: '2026-12-01T09:00:00', nombreTecnico: 'Técnico C' }),
    ])
    const ts = trabajosDe(g)
    expect(ts.map((t) => t.idRep)).toEqual(['G1', 'R2', 'P1'])
    expect(ts[1]).toEqual({
      idRep: 'R2', tipo: 'REPARACION', fechaAsig: '2026-12-10T09:00:00', tecnico: 'Técnico A', incidenciaAbierta: true,
      piezas: [{ tipo: 'lcdi15', reutilizada: false, nota: null }, { tipo: 'bati15', reutilizada: false, nota: null }],
    })
    expect(ts[0].piezas).toEqual([])
  })

  it('piezasResumen: repetidas con «×N», la reutilizada aparte, en orden de asignación', () => {
    const [g] = agruparPorImei([
      rr('R2', { fechaAsig: '2026-12-02T09:00:00', tipoComponente: 'bati13' }),
      rr('R1', { fechaAsig: '2026-12-01T09:00:00', tipoComponente: 'bati13' }),
      rr('R3', { fechaAsig: '2026-12-03T09:00:00', tipoComponente: 'bati13', esReutilizado: true }),
    ])
    expect(piezasResumen(g)).toEqual([
      { tipo: 'bati13', reutilizada: false, veces: 2 },
      { tipo: 'bati13', reutilizada: true, veces: 1 },
    ])
    expect(textoPiezas(g)).toBe('bati13 ×2, bati13 (reut.)')
    expect(textoPiezas(g14())).toBe('lcdi14pro, lcdi14pro (reut.)')
  })

  it('textoPiezas: «sin piezas» si hay reparaciones sin ninguna; vacío si no hay reparaciones', () => {
    expect(textoPiezas(agruparPorImei([rr('R1'), rr('P1')])[0])).toBe('sin piezas')
    expect(textoPiezas(agruparPorImei([rr('G1'), rr('P1')])[0])).toBe('')
  })

  it('textoDesglose: un bloque por trabajo, con piezas solo en las reparaciones', () => {
    expect(textoDesglose(g14())).toBe([
      'Reparación · 28/11/2026 · Técnico B',
      '   lcdi14pro',
      'Reparación · 09/12/2026 · Técnico A',
      '   lcdi14pro (reutilizada)',
      'Glass · 11/12/2026 · Técnico C',
    ].join('\n'))
  })

  it('textoDesglose: incidencia abierta, «otro» con su descripción y reparación sin piezas', () => {
    const [g] = agruparPorImei([
      rr('R1', { fechaAsig: '2026-12-04T09:00:00', nombreTecnico: 'Técnico A', tipoComponente: 'otroi13mini', observaciones: 'tornillos inferiores' }),
      rr('R2', { fechaAsig: '2026-12-05T09:00:00', nombreTecnico: 'Técnico B', tipoComponente: 'bati13mini', observaciones: 'nota que no se enseña' }),
      rr('R3', { fechaAsig: '2026-12-06T09:00:00', nombreTecnico: 'Técnico A', esIncidencia: true, esResuelto: false }),
    ])
    expect(textoDesglose(g)).toBe([
      'Reparación · 04/12/2026 · Técnico A',
      '   otroi13mini — «tornillos inferiores»',
      'Reparación · 05/12/2026 · Técnico B',
      '   bati13mini',
      'Reparación · 06/12/2026 · Técnico A · incidencia abierta',
      '   sin piezas',
    ].join('\n'))
  })

  it('textoCopiarTrabajos: recuento y, si hay segunda línea, « — » y las piezas', () => {
    expect(textoCopiarTrabajos(g14())).toBe('2 Rep · 1 Glass — lcdi14pro, lcdi14pro (reut.)')
    expect(textoCopiarTrabajos(agruparPorImei([rr('R1')])[0])).toBe('1 Rep — sin piezas')
    expect(textoCopiarTrabajos(agruparPorImei([rr('G1')])[0])).toBe('1 Glass')
  })
})
```

- [ ] **Step 2: Ejecutarlas y ver que fallan**

Run: `npx vitest run src/modules/taller/lib/grupoImei.test.ts`
Expected: FAIL: `trabajosDe is not a function` (o error de import de TypeScript/vitest con las funciones nuevas).

- [ ] **Step 3: Implementar**

En `grupoImei.ts`, cambiar los imports:

```ts
import type { ReparacionResumen } from '@/shared/api/client'
import { formatear } from '@/shared/lib/fechas'
import { TIPO_TRABAJO, tipoDe, type TipoTrabajo } from '@/shared/lib/tipoTrabajo'
```

y añadir al final del fichero:

```ts
// ── 1.10.0: componentes usados (spec 2026-12-15-imeis-componentes) ────────────────────────────────────────────────

/** Una pieza de una reparación: su tipo de componente, si fue reutilizada y, en las «otro…», la descripción que guarda el
 *  formulario en las observaciones de la pieza (en las demás, null). */
export type PiezaTrabajo = { tipo: string; reutilizada: boolean; nota: string | null }

/** Un trabajo del grupo: las filas de pieza de una misma reparación, juntas. */
export type TrabajoDesglose = {
  idRep: string
  tipo: TipoTrabajo
  fechaAsig: string | null
  tecnico: string
  incidenciaAbierta: boolean
  piezas: PiezaTrabajo[]
}

/** Una pieza de la segunda línea de la celda: las iguales (mismo tipo y misma marca de reutilizada) juntas. */
export type PiezaResumen = { tipo: string; reutilizada: boolean; veces: number }

/** Los trabajos del grupo en orden de asignación (sin fecha al final; a igualdad, en el orden en que llegan). */
export function trabajosDe(g: GrupoImei): TrabajoDesglose[] {
  const porId = new Map<string, TrabajoDesglose>()
  for (const t of g.trabajos) {
    let trabajo = porId.get(t.idRep)
    if (!trabajo) {
      trabajo = { idRep: t.idRep, tipo: tipoDe(t.idRep), fechaAsig: t.fechaAsig ?? null, tecnico: t.nombreTecnico ?? '', incidenciaAbierta: false, piezas: [] }
      porId.set(t.idRep, trabajo)
    }
    if (t.esIncidencia && !t.esResuelto) trabajo.incidenciaAbierta = true
    if (t.tipoComponente) {
      const esOtro = t.tipoComponente.toLowerCase().startsWith('otro')
      trabajo.piezas.push({ tipo: t.tipoComponente, reutilizada: t.esReutilizado, nota: esOtro && t.observaciones ? t.observaciones : null })
    }
  }
  return [...porId.values()].sort((a, b) => {
    if (a.fechaAsig === b.fechaAsig) return 0
    if (a.fechaAsig === null) return 1
    if (b.fechaAsig === null) return -1
    return a.fechaAsig < b.fechaAsig ? -1 : 1
  })
}

/** Las piezas de todas las reparaciones del grupo, en orden de asignación, con las iguales juntas. */
export function piezasResumen(g: GrupoImei): PiezaResumen[] {
  const lista: PiezaResumen[] = []
  for (const t of trabajosDe(g)) {
    for (const p of t.piezas) {
      const ya = lista.find((x) => x.tipo === p.tipo && x.reutilizada === p.reutilizada)
      if (ya) ya.veces++
      else lista.push({ tipo: p.tipo, reutilizada: p.reutilizada, veces: 1 })
    }
  }
  return lista
}

/** «lcdi14pro», «bati13 ×2», «lcdi14pro (reut.)». */
export function textoPieza(p: PiezaResumen): string {
  return `${p.tipo}${p.veces > 1 ? ` ×${p.veces}` : ''}${p.reutilizada ? ' (reut.)' : ''}`
}

/** La segunda línea en texto: '' si el grupo no tiene reparaciones; «sin piezas» si las tiene y ninguna lleva piezas. */
export function textoPiezas(g: GrupoImei): string {
  if (g.countRep === 0) return ''
  const piezas = piezasResumen(g)
  return piezas.length ? piezas.map(textoPieza).join(', ') : 'sin piezas'
}

/** «Reparación · 10/12/2026 · Técnico A» (+ « · incidencia abierta»). */
export function cabeceraTrabajo(t: TrabajoDesglose): string {
  const fecha = formatear(t.fechaAsig, 'dd/MM/yyyy') || '—'
  return `${TIPO_TRABAJO[t.tipo].etiqueta} · ${fecha} · ${t.tecnico}${t.incidenciaAbierta ? ' · incidencia abierta' : ''}`
}

/** Las piezas de una reparación: «lcdi13, bati13 (reutilizada)», «otroi13mini — «tornillos»»; sin piezas, «sin piezas». */
export function piezasTrabajo(t: TrabajoDesglose): string {
  if (t.piezas.length === 0) return 'sin piezas'
  return t.piezas.map((p) => `${p.tipo}${p.reutilizada ? ' (reutilizada)' : ''}${p.nota ? ` — «${p.nota}»` : ''}`).join(', ')
}

/** El desglose en texto (ventana «Trabajos de …» y su «Copiar»): un bloque por trabajo; las piezas, sangradas, solo en reparaciones. */
export function textoDesglose(g: GrupoImei): string {
  return trabajosDe(g)
    .map((t) => (t.tipo === 'REPARACION' ? `${cabeceraTrabajo(t)}\n   ${piezasTrabajo(t)}` : cabeceraTrabajo(t)))
    .join('\n')
}

/** «Copiar celda» de Trabajos: lo que se ve, en una línea. */
export function textoCopiarTrabajos(g: GrupoImei): string {
  const piezas = textoPiezas(g)
  return piezas ? `${resumenTipos(g)} — ${piezas}` : resumenTipos(g)
}
```

Nota: `TIPO_TRABAJO.REPARACION.etiqueta` es `'Reparación'`, `GLASS` `'Glass'` y `PULIDO` `'Pulido'` (`src/shared/lib/tipoTrabajo.ts`). `resumenTipos` está definida antes en el mismo fichero.

- [ ] **Step 4: Ejecutar las pruebas y ver que pasan**

Run: `npx vitest run src/modules/taller/lib/grupoImei.test.ts`
Expected: PASS (todas, también las de antes).

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/lib/grupoImei.ts src/modules/taller/lib/grupoImei.test.ts
git commit -m "feat(imeis): piezas y desglose por trabajo de un grupo de IMEI (1.10.0, logica pura)"
```

---

### Task 3: La celda `CeldaTrabajos` (dos líneas, tooltip y clic)

**Files:**
- Create: `src/modules/taller/imeis/CeldaTrabajos.tsx`
- Test: `src/modules/taller/imeis/CeldaTrabajos.test.tsx`

**Interfaces:**
- Consumes (Task 2): `piezasResumen`, `textoPieza`, `resumenTipos`, `trabajosDe`, `cabeceraTrabajo`, `piezasTrabajo`, `textoDesglose`, `type GrupoImei`.
- Produces: `export function CeldaTrabajos({ grupo }: { grupo: GrupoImei }): JSX.Element`.

- [ ] **Step 1: Escribir las pruebas que fallan**

Crear `src/modules/taller/imeis/CeldaTrabajos.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it } from 'vitest'
import { AlertaProvider } from '@/shared/ui/AlertaProvider'
import { agruparPorImei } from '../lib/grupoImei'
import { resumen } from '../test/fabrica'
import { CeldaTrabajos } from './CeldaTrabajos'

const IMEI = '350000000000022'
const t = (idRep: string, extra = {}) => resumen({ idRep, imei: IMEI, ...extra })
const pintar = (filas: ReturnType<typeof resumen>[]) =>
  render(<CeldaTrabajos grupo={agruparPorImei(filas)[0]} />, { wrapper: AlertaProvider })

describe('CeldaTrabajos (1.10.0)', () => {
  it('dos líneas: el recuento y, debajo, las piezas (la reutilizada en cursiva)', () => {
    pintar([
      t('R1', { fechaAsig: '2026-11-28T09:00:00', tipoComponente: 'lcdi14pro' }),
      t('R2', { fechaAsig: '2026-12-09T09:00:00', tipoComponente: 'lcdi14pro', esReutilizado: true }),
      t('G1', { fechaAsig: '2026-12-11T09:00:00' }),
    ])
    expect(screen.getByText('2 Rep · 1 Glass')).toBeInTheDocument()
    const linea2 = screen.getByTestId('piezas-trabajos')
    expect(linea2).toHaveTextContent('lcdi14pro, lcdi14pro (reut.)')
    expect(linea2).toHaveClass('text-[10.5px]', 'text-azul-gris', 'truncate')
    expect(screen.getByText('lcdi14pro (reut.)')).toHaveClass('italic')
  })

  it('«sin piezas» en cursiva si las reparaciones no llevan piezas', () => {
    pintar([t('R1'), t('P1')])
    expect(screen.getByText('sin piezas')).toHaveClass('italic')
  })

  it('sin reparaciones no hay segunda línea', () => {
    pintar([t('G1')])
    expect(screen.getByText('1 Glass')).toBeInTheDocument()
    expect(screen.queryByTestId('piezas-trabajos')).not.toBeInTheDocument()
  })

  it('al pasar el ratón sale el desglose por trabajo', async () => {
    const user = userEvent.setup()
    pintar([
      t('R1', { fechaAsig: '2026-12-10T09:00:00', nombreTecnico: 'Técnico A', tipoComponente: 'lcdi15' }),
      t('R1', { fechaAsig: '2026-12-10T09:00:00', nombreTecnico: 'Técnico A', tipoComponente: 'bati15' }),
      t('G1', { fechaAsig: '2026-12-12T09:00:00', nombreTecnico: 'Técnico C' }),
    ])
    await user.hover(screen.getByText('1 Rep · 1 Glass'))
    const tip = await screen.findByRole('tooltip')
    expect(tip).toHaveTextContent('Reparación · 10/12/2026 · Técnico A')
    expect(tip).toHaveTextContent('lcdi15, bati15')
    expect(tip).toHaveTextContent('Glass · 12/12/2026 · Técnico C')
  })

  it('al pulsar se abre «Trabajos de <IMEI>» con el desglose en texto', async () => {
    pintar([t('R1', { fechaAsig: '2026-12-10T09:00:00', nombreTecnico: 'Técnico A', tipoComponente: 'lcdi15' })])
    await userEvent.click(screen.getByRole('button', { name: /1 Rep/ }))
    const dlg = await screen.findByRole('dialog', { name: `Trabajos de ${IMEI}` })
    expect(dlg.querySelector('textarea')).toHaveValue('Reparación · 10/12/2026 · Técnico A\n   lcdi15')
  })
})
```

- [ ] **Step 2: Ejecutarlas y ver que fallan**

Run: `npx vitest run src/modules/taller/imeis/CeldaTrabajos.test.tsx`
Expected: FAIL: no se resuelve `./CeldaTrabajos`.

- [ ] **Step 3: Implementar la celda**

Crear `src/modules/taller/imeis/CeldaTrabajos.tsx`:

```tsx
import { cn } from '@/shared/lib/utils'
import { useAlerta } from '@/shared/ui/AlertaProvider'
import { CREMA_EN_FILA_SELECCIONADA } from '@/shared/ui/DataTable'
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from '@/shared/ui/tooltip'
import {
  cabeceraTrabajo, piezasResumen, piezasTrabajo, resumenTipos, textoDesglose, textoPieza, trabajosDe, type GrupoImei,
} from '../lib/grupoImei'

/** 1.10.0 (spec 2026-12-15-imeis-componentes): la celda «Trabajos» del maestro. Arriba el recuento; debajo, en gris pequeño,
 *  las piezas de las reparaciones (la reutilizada y «sin piezas» en cursiva; sin reparaciones, sin segunda línea). Al pasar
 *  el ratón, el desglose por trabajo; al pulsar (también en el móvil, donde no hay tooltip), la ventana de texto con
 *  «Copiar», como Observación. El provider va en la celda: la tabla no tiene uno y así la celda vale sola. */
export function CeldaTrabajos({ grupo }: { grupo: GrupoImei }) {
  const { mostrarTexto } = useAlerta()
  const piezas = piezasResumen(grupo)
  return (
    <TooltipProvider delayDuration={400} disableHoverableContent>
      <Tooltip>
        <TooltipTrigger asChild>
          <button
            type="button"
            onClick={() => mostrarTexto(`Trabajos de ${grupo.imei}`, textoDesglose(grupo))}
            className="flex w-full min-w-0 cursor-pointer flex-col text-left leading-tight"
          >
            <span className="truncate">{resumenTipos(grupo)}</span>
            {grupo.countRep > 0 && (
              <span data-testid="piezas-trabajos" className={cn('truncate text-[10.5px] text-azul-gris', CREMA_EN_FILA_SELECCIONADA)}>
                {piezas.length === 0 ? (
                  <span className="italic">sin piezas</span>
                ) : (
                  piezas.map((p, i) => (
                    <span key={`${p.tipo}|${p.reutilizada}`}>
                      {i > 0 && ', '}
                      <span className={p.reutilizada ? 'italic' : undefined}>{textoPieza(p)}</span>
                    </span>
                  ))
                )}
              </span>
            )}
          </button>
        </TooltipTrigger>
        <TooltipContent side="bottom" align="start" className="max-w-[380px] text-left leading-snug">
          {trabajosDe(grupo).map((t) => (
            <div key={t.idRep}>
              <div className="whitespace-nowrap">{cabeceraTrabajo(t)}</div>
              {t.tipo === 'REPARACION' && <div className="pl-3 opacity-80">{piezasTrabajo(t)}</div>}
            </div>
          ))}
        </TooltipContent>
      </Tooltip>
    </TooltipProvider>
  )
}
```

- [ ] **Step 4: Ejecutar las pruebas y ver que pasan**

Run: `npx vitest run src/modules/taller/imeis/CeldaTrabajos.test.tsx`
Expected: PASS (5 tests). `getByText` mira el texto propio de cada nodo: el span exterior de la segunda pieza solo tiene `', '`, así que `getByText('lcdi14pro (reut.)')` encuentra el interior, el de la cursiva.

- [ ] **Step 5: Lint y tipos de lo nuevo**

Run: `npx eslint src/modules/taller/imeis/CeldaTrabajos.tsx src/modules/taller/imeis/CeldaTrabajos.test.tsx src/modules/taller/lib/grupoImei.ts && npx tsc -b`
Expected: sin errores.

- [ ] **Step 6: Commit**

```bash
git add src/modules/taller/imeis/CeldaTrabajos.tsx src/modules/taller/imeis/CeldaTrabajos.test.tsx
git commit -m "feat(imeis): celda Trabajos en dos lineas con las piezas, tooltip del desglose y ventana al pulsar (1.10.0)"
```

---

### Task 4: Enchufar la celda en el maestro y «Copiar celda»

**Files:**
- Modify: `src/modules/taller/imeis/ImeisPage.tsx` (import, `textoCeldaGrupo` línea ~43, columna `trabajos` línea ~106)
- Test: `src/modules/taller/imeis/ImeisPage.test.tsx`

**Interfaces:**
- Consumes: `CeldaTrabajos` (Task 3), `textoCopiarTrabajos` y `resumenTipos` (Task 2).

- [ ] **Step 1: Escribir las pruebas que fallan**

Al final de `ImeisPage.test.tsx`:

```tsx
describe('ImeisPage: componentes en «Trabajos» (1.10.0)', () => {
  const C = '350000000000099'
  const conPiezas = [
    resumen({ idRep: 'R20261210_9', imei: C, modelo: '15', nombreTecnico: 'tecnico_i', fechaAsig: '2026-12-10T09:00:00', fechaFin: '2026-12-10T12:00:00', tipoComponente: 'lcdi15', cliente: null }),
    resumen({ idRep: 'R20261210_9', imei: C, modelo: '15', nombreTecnico: 'tecnico_i', fechaAsig: '2026-12-10T09:00:00', fechaFin: '2026-12-10T12:00:00', tipoComponente: 'bati15', cliente: null }),
  ]

  it('la fila enseña «1 Rep» (no 2) y debajo las piezas; al pulsar, el desglose', async () => {
    server.use(http.get('*/api/reparaciones/historial', () => HttpResponse.json([...reps, ...conPiezas])))
    abrir()
    await screen.findByText(C)
    const fila = screen.getAllByRole('row').find((r) => r.textContent?.includes(C))!
    expect(within(fila).getByText('1 Rep')).toBeInTheDocument()
    expect(within(fila).getByTestId('piezas-trabajos')).toHaveTextContent('lcdi15, bati15')
    await userEvent.click(within(fila).getByRole('button', { name: /1 Rep/ }))
    const dlg = await screen.findByRole('dialog', { name: `Trabajos de ${C}` })
    expect(dlg.querySelector('textarea')).toHaveValue('Reparación · 10/12/2026 · tecnico_i\n   lcdi15, bati15')
  })

  it('«Copiar celda» en Trabajos copia el recuento y las piezas en una línea', async () => {
    const descriptor = Object.getOwnPropertyDescriptor(navigator, 'clipboard')
    onTestFinished(() => { if (descriptor) Object.defineProperty(navigator, 'clipboard', descriptor); else Reflect.deleteProperty(navigator, 'clipboard') })
    const escribir = vi.fn().mockResolvedValue(undefined)
    Object.defineProperty(navigator, 'clipboard', { value: { writeText: escribir }, configurable: true })
    server.use(http.get('*/api/reparaciones/historial', () => HttpResponse.json([...reps, ...conPiezas])))
    abrir()
    await screen.findByText(C)
    const fila = screen.getAllByRole('row').find((r) => r.textContent?.includes(C))!
    await userEvent.pointer({ keys: '[MouseRight]', target: within(fila).getByText('1 Rep') })
    await userEvent.click(await screen.findByRole('menuitem', { name: /Copiar celda/ }))
    expect(escribir).toHaveBeenCalledWith('1 Rep — lcdi15, bati15')
  })
})
```

- [ ] **Step 2: Ejecutarlas y ver que fallan**

Run: `npx vitest run src/modules/taller/imeis/ImeisPage.test.tsx -t "1.10.0"`
Expected: FAIL: no encuentra `piezas-trabajos` (la celda sigue siendo texto plano) y el portapapeles recibe `'1 Rep'`.

- [ ] **Step 3: Cambiar `ImeisPage.tsx`**

Imports: sustituir

```ts
import { resumenTipos, type GrupoImei } from '../lib/grupoImei'
```

por

```ts
import { resumenTipos, textoCopiarTrabajos, type GrupoImei } from '../lib/grupoImei'
```

y añadir, junto a los imports locales (orden alfabético, detrás de `./BarraFiltrosImeis`):

```ts
import { CeldaTrabajos } from './CeldaTrabajos'
```

En `textoCeldaGrupo`, sustituir

```ts
    case 'trabajos': return resumenTipos(g)
```

por

```ts
    case 'trabajos': return textoCopiarTrabajos(g)
```

En `columnas`, sustituir

```ts
    { id: 'trabajos', header: 'Trabajos', size: 160, accessorFn: resumenTipos },
```

por

```ts
    // 1.10.0: dos líneas (recuento y piezas), tooltip del desglose y ventana al pulsar. accessorFn se queda para el orden.
    { id: 'trabajos', header: 'Trabajos', size: 160, accessorFn: resumenTipos, cell: ({ row }) => <CeldaTrabajos grupo={row.original} /> },
```

- [ ] **Step 4: Ejecutar todo el módulo de IMEIs**

Run: `npx vitest run src/modules/taller/imeis src/modules/taller/lib`
Expected: PASS, también las pruebas de antes (`toHaveTextContent('1 Rep · 1 Glass · 1 Pul')` sigue valiendo: es una subcadena de la fila).

- [ ] **Step 5: Commit**

```bash
git add src/modules/taller/imeis/ImeisPage.tsx src/modules/taller/imeis/ImeisPage.test.tsx
git commit -m "feat(imeis): el maestro usa la celda Trabajos con piezas y Copiar celda copia recuento y piezas (1.10.0)"
```

---

### Task 5: Versión 1.10.0, documentación y verificación final

**Files:**
- Modify: `package.json`, `package-lock.json`, `CHANGELOG.md`, `docs/paridad/imeis.md` (web)
- Create (raíz, worktree `C:/Users/dev/Documents/wt/docs-imeis-componentes`): `docs/modulos/taller-imeis.md`
- Modify (raíz): `docs/README.md`

- [ ] **Step 1: Número de versión**

Run: `npm version 1.10.0 --no-git-tag-version`
Expected: `v1.10.0`; cambian `package.json` y `package-lock.json`.

- [ ] **Step 2: CHANGELOG**

Debajo del párrafo de «Keep a Changelog» y encima de `## [1.8.0]`, añadir:

```markdown
## [1.10.0] - 2026-12-XX — IMEIs: los componentes usados, en la celda «Trabajos»

- En **Reparaciones › IMEIs**, la celda **Trabajos** del maestro tiene una segunda línea, en gris pequeño, con los componentes
  que se usaron en sus reparaciones: `lcdi13, bati13`. Las piezas repetidas salen una vez con «×2», y las reutilizadas en
  cursiva con «(reut.)». Si las reparaciones no llevaron piezas, «sin piezas». Si solo hay glass o pulidos, no hay segunda línea.
- Al pasar el ratón sale el desglose: cada trabajo con su fecha, su técnico y sus piezas. Al pulsar la celda se abre en una
  ventana con «Copiar» (en el móvil, al tocarla). «Copiar celda» copia el recuento y las piezas.
- Arreglo: «N Rep» contaba filas de pieza, no reparaciones (una reparación con pantalla y batería salía como «2 Rep»). Ahora
  cuenta reparaciones, también en la columna «Reparaciones» del CSV.
```

(La fecha `XX` se pone al mergear.)

- [ ] **Step 3: Ficha de paridad**

En `docs/paridad/imeis.md`, en la viñeta «Columnas» (línea ~33), sustituir

```markdown
· Trabajos (160; "2 Rep · 1 Glass · 1 Pul", omitiendo los tipos a cero) ·
```

por

```markdown
· Trabajos (160; "2 Rep · 1 Glass · 1 Pul", omitiendo los tipos a cero; **desde la 1.10.0** cuenta trabajos distintos, no filas de pieza, y lleva una segunda línea en gris con las piezas de las reparaciones, tooltip del desglose por trabajo y ventana «Trabajos de <IMEI>» al pulsar: diferencia deliberada, spec raíz `docs/superpowers/specs/2026-12-15-imeis-componentes-design.md`) ·
```

y en la viñeta del menú contextual (línea ~23), detrás de `Trabajos`, añadir ` (desde la 1.10.0, «2 Rep · 1 Glass — lcdi14pro, …»)`.

- [ ] **Step 4: Suite completa, lint y compilación**

Run: `npm run check 2>&1 | tail -8 && npm run build 2>&1 | tail -3`
Expected: lint y tipos sin errores; tests verdes salvo, como mucho, el fallo conocido de `PedidosFiltros`; build OK.

- [ ] **Step 5: Prueba visual de escritorio contra la 1.8.0**

Sin otro `vite preview` en el 5199:

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.8.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```

Expected: 45 passed (0 píxeles; la API falsa no trae trabajos y la tabla de IMEIs sale vacía).

- [ ] **Step 6: Mirarlo de verdad (prueba local con datos inventados)**

Con `npm run dev` y la sesión de prueba habitual, o con Playwright y `page.route` sobre `/api/reparaciones/historial`, `/api/glass/historial` y `/api/pulidos/historial` devolviendo los casos del prototipo (reparación con dos piezas, pieza reutilizada, sin piezas, cinco piezas que no caben, solo glass), sacar una captura a 1366 px del maestro y otra con el tooltip abierto, y compararlas con el prototipo aprobado. Las capturas no van al repo.

- [ ] **Step 7: Commit de la web**

```bash
git add package.json package-lock.json CHANGELOG.md docs/paridad/imeis.md
git commit -m "chore: 1.10.0 (componentes usados en la celda Trabajos de IMEIs; N Rep cuenta reparaciones)"
```

- [ ] **Step 8: Documento del módulo (raíz)**

En el worktree de la raíz (`C:/Users/dev/Documents/wt/docs-imeis-componentes`), crear `docs/modulos/taller-imeis.md`:

````markdown
# Reparaciones › IMEIs

Vista por móvil de todo lo que ha pasado por el taller: un **maestro** con una fila por IMEI y un **detalle** con sus trabajos.

## De dónde salen los datos

La web junta los tres historiales (las mismas consultas que la pantalla Historial, compartidas en caché) y los agrupa por IMEI.
El servidor manda una fila por pieza: una reparación con dos piezas son dos filas con el mismo ID.

```mermaid
flowchart LR
  R["GET /api/reparaciones/historial<br/>(una fila por pieza)"] --> U[useTrabajos]
  G["GET /api/glass/historial"] --> U
  P["GET /api/pulidos/historial"] --> U
  U --> F["filtros: IMEI, fechas, cliente"]
  F --> A["agruparPorImei<br/>(un grupo por IMEI)"]
  A --> T["filtros: técnico, incidencias"]
  T --> M["maestro"]
  A --> D["trabajosDe: filas juntas por ID,<br/>en orden de asignación"]
  D --> C["celda Trabajos:<br/>recuento + piezas + desglose"]
```

## El maestro

- **Trabajos** (desde la 1.10.0): arriba, cuántos trabajos hay de cada tipo («2 Rep · 1 Glass · 1 Pul»), contando IDs
  distintos. Debajo, en gris, las piezas de las reparaciones: las repetidas con «×N», las reutilizadas en cursiva con
  «(reut.)», «sin piezas» si no llevaron. Sin reparaciones no hay segunda línea.
- Al pasar el ratón, el desglose: cada trabajo con su tipo, fecha de asignación, técnico, «incidencia abierta» si la tiene y,
  en las reparaciones, sus piezas (las «otro…» con su descripción). Al pulsar, el mismo desglose en una ventana con «Copiar».
  En el móvil no hay tooltip: se toca la celda.
- El CSV `agrupado_resumen` lleva el recuento por tipo, sin las piezas.

## Decisiones

- **Las piezas se sacan en la web, no en el servidor** (1.10.0): el historial ya trae cada pieza en su fila; agrupar en el
  navegador evita otra consulta y respeta los mismos filtros que el recuento.
- **El tooltip sale siempre**, quepa o no la celda: además de las piezas da la fecha y el técnico de cada trabajo.

## Qué mirar si algo falla

- Un recuento raro: mirar en el detalle del IMEI cuántos IDs distintos hay (el detalle enseña una fila por pieza).
- Una pieza que no sale: la fila del historial no trae `tipoComponente` (reparación cerrada sin piezas).
````

En `docs/README.md`, en la lista de `modulos/`, detrás de la línea de `taller-asignaciones.md`, añadir:

```markdown
   - [modulos/taller-imeis.md](modulos/taller-imeis.md): Reparaciones › IMEIs (maestro por IMEI, recuento de trabajos y
     componentes usados en la celda «Trabajos», 1.10.0).
```

- [ ] **Step 9: Commit de la raíz**

```bash
cd /c/Users/dev/Documents/wt/docs-imeis-componentes
git add docs/modulos/taller-imeis.md docs/README.md
git commit -m "docs(imeis): documento del modulo Reparaciones > IMEIs (1.10.0, componentes en la celda Trabajos)"
```

- [ ] **Step 10: Registro y parada**

Actualizar la línea de la 1.10.0 en `C:/Users/dev/Documents/Apuntes/versiones.md` a «En rama» con los commits de la web y la raíz. **Parar aquí:** el merge a `main`, el push, los tags, los gitlinks de la raíz, el turno de preprod (guion `Apuntes/preprod/v1100-preprod.md`, con datos reales: un IMEI con varias piezas, uno con pieza reutilizada y uno solo de glass) y producción se hacen con el OK de Imad.
