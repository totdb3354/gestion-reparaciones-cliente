# Calibración de la tabla de puntos por «días mezclados» — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que la tarea de cada hora vuelva a calibrar la tabla de puntos por fila una vez al mes. La medida es por «días mezclados»: cada día de un técnico del Taller es una ecuación, la batería es la referencia (1) y solo cambia lo que pasa el margen. La columna «Medido» explica cada fila.

**Architecture:**
- **Servidor** (paquete `rendimiento`).
  - Dos piezas puras nuevas:
    - `Nnls`: Lawson–Hanson sobre la matriz de Gram.
    - `CalibracionDias`: días, unidades, recorte, ajuste con velocidad por técnico, margen por remuestreo y decisión por fila.
  - `RendimientoService.calibrar(mes)` las usa. `tareaHoraria()` va en el orden calibración → igualación → rehacer.
  - `DificultadPuntosDAO` guarda `MEDIDO` y `MARGEN`.
  - `Tareas` lee mejor el texto (puerto de carga, cámara, vibrador, faltas de abrir y cerrar).
  - La API cambia `igualado` por `medido`.
  - `CalibracionFilas` se borra.
- **Web.**
  - Solo cambia la columna «Medido» de «Puntos por fila»: un texto armado en el servidor.
  - El «×» de las calibrables ya funciona: lo da `medible`.

**Tech Stack:**
- Servidor: Java 17, Spring Boot 3.3, JdbcTemplate, MariaDB; JUnit 5, Mockito, springdoc.
- Web: React 19, TypeScript, TanStack Query, openapi-fetch, Tailwind; Vitest, Testing Library, msw; Playwright.

**Spec:** `docs/superpowers/specs/2026-12-22-calibracion-dias-mezclados-design.md`, en el repo raíz, rama `docs_calibracion_dias`, worktree `C:\Users\dev\Documents\wt\docs-calibracion-dias`. Manda el spec: si algo de aquí lo contradice, se para y se pregunta.

**Rutas** (en el plan, abreviadas):
- **S** = `C:/Users/dev/Documents/wt/servidor-calibracion-dias`: servidor, rama `dev_calibracion_dias`.
- **W** = `C:/Users/dev/Documents/wt/web-calibracion-dias`: web, rama `dev_calibracion_dias`.
- **D** = `C:/Users/dev/Documents/wt/docs-calibracion-dias`: repo raíz, docs, rama `docs_calibracion_dias`.
- Java: `S/src/main/java/com/reparaciones/servidor/…` y `S/src/test/java/com/reparaciones/servidor/…`.

**Orden:**
1. 0 → 1. La Task 1 acaba en **STOP**.
2. Del servidor, 2 → 12.
3. De la web, 13 → 15. Solo con el prototipo aprobado.
4. 16 → 17.

Las tareas del servidor no esperan a la aprobación del prototipo.

## Global Constraints

- The repos are PUBLIC. No person names, technician IDs, IPs or company data in code, tests, commits or docs. Private results go only in `C:\Users\dev\Documents\Apuntes`.
- Commits have no Co-Authored-By line. Never push, merge or tag. **Pushing needs the IT lead's explicit OK.**
- Every request must stay under 15 s. The calibration runs in the hourly task, with a target under 30 s for 6 months.
- Web:
  - no fixed widths without `max-md:`;
  - reuse ERP UI components;
  - desktop visual test at 0 px, except the «Medido» column.
- E2E runs only in preprod, with data created through the API and cleaned up afterwards.
- Shell:
  - Bash (Git Bash on Windows).
  - Maven and JDK are on PATH. Run `mvn -q test` from the server worktree root.
  - En Windows, Vitest con `VITEST_MAX_WORKERS=3`.
- Server style:
  - Spanish identifiers and Javadoc;
  - pure logic classes without Spring;
  - JdbcTemplate DAOs;
  - follow the existing code.
- Claude no hace SSH a las VMs. Merge, push y tags, solo tras confirmación expresa.
- Prototipo: Playwright headless con los `node_modules` de la web (`NODE_PATH`) y datos siempre inventados.

---

### Task 0: Worktrees y punto de partida

**Files:** ninguno (solo git y comprobaciones).

**Interfaces:**
- Produces: worktrees **S** y **W** en la rama nueva `dev_calibracion_dias`, salida del `dev_carga_puntos` local.

- [ ] **Step 1: Anotar de dónde se sale**

```bash
git -C C:/Users/dev/Documents/wt/servidor-carga-puntos log --oneline -1 dev_carga_puntos
git -C C:/Users/dev/Documents/wt/web-carga-puntos log --oneline -1 dev_carga_puntos
```

Expected: una línea cada uno. El 22/12 eran `2e266ccf` (servidor) y `48ff789` (web).

En `web-carga-puntos` puede haber un merge a medias de **otra sesión** (`git status` con `UU`). No se toca: la rama nueva sale del commit de `dev_carga_puntos`, no de ese worktree. Si ese merge se confirma después, hay que traerlo a `dev_calibracion_dias`. Eso se avisa en la Task 17: no se hace aquí.

- [ ] **Step 2: Crear los worktrees**

```bash
cd C:/Users/dev/Documents/wt/servidor-carga-puntos && git worktree add -b dev_calibracion_dias C:/Users/dev/Documents/wt/servidor-calibracion-dias dev_carga_puntos
cd C:/Users/dev/Documents/wt/web-carga-puntos && git worktree add -b dev_calibracion_dias C:/Users/dev/Documents/wt/web-calibracion-dias dev_carga_puntos
```

Expected: `Preparing worktree (new branch 'dev_calibracion_dias')` dos veces.

- [ ] **Step 3: Línea base del servidor**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && mvn -q test
```

Expected: termina sin `FAIL` ni `ERROR` (código 0). Si algo falla aquí, ya fallaba antes: se para y se avisa.

- [ ] **Step 4: Línea base de la web**

```bash
cd C:/Users/dev/Documents/wt/web-calibracion-dias && npm ci && npx tsc -b && npx eslint . && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas
```

Expected: `tsc` y `eslint` sin salida; Vitest con todos los tests en verde.

---

### Task 1: Prototipo de la columna «Medido» (y STOP)

**Files:**
- Create: `D/docs/superpowers/specs/assets/2026-12-22-calibracion-dias-prototipo.html`
- Capturas: fuera del repo, en `C:/Users/dev/Documents/capturas-escritorio/calibracion-dias/`.

**Interfaces:**
- Produces: los textos y clases de la columna «Medido» que copian las Tasks 13 y 14.

- [ ] **Step 1: Escribir el prototipo** (datos inventados; colores del prototipo de la 1.18.0)

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Prototipo — Puntos por fila con la calibración por días mezclados</title>
<style>
  :root { --fondo-gestion:#f4f6fa; --azul-medio:#2C3B54; --azul-gris:#586376; --azul-noche:#001232; --borde:#e3e7ee; --crema:#fdf6e3; }
  * { box-sizing: border-box; }
  body { margin: 0; padding: 16px; background: var(--fondo-gestion); font-family: system-ui, sans-serif; color: var(--azul-medio); }
  .nota { max-width: 1200px; margin: 0 auto 12px; font-size: 12px; color: var(--azul-gris); }
  .caja { max-width: 1200px; margin: 0 auto; background: #fff; border-radius: 12px; padding: 16px; box-shadow: 0 1px 2px rgba(0,0,0,.06); }
  h2 { font-size: 14px; margin: 0 0 8px; }
  .marco { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; }
  th { padding: 8px 12px; text-align: left; font-size: 11px; font-weight: 600; color: var(--azul-gris); }
  td { padding: 8px 12px; text-align: left; font-size: 13px; border-top: 1px solid var(--borde); vertical-align: top; }
  td:first-child, th:first-child { position: sticky; left: 0; background: #fff; font-weight: 600; }
  .valor { font-weight: 400; }
  .valor.amano { font-weight: 700; }
  .x { margin-left: 4px; color: var(--azul-gris); cursor: pointer; }
  .erp { margin-left: 6px; font-size: 11px; color: var(--azul-gris); opacity: .45; }
  .medido { color: var(--azul-gris); white-space: normal; }
  .reconoce { color: var(--azul-gris); }
  @media (max-width: 767px) {
    body { padding: 8px; }
    .caja { padding: 12px; }
    .medido { min-width: 14rem; }   /* max-md:min-w-56 */
  }
</style>
</head>
<body>
<p class="nota">Prototipo (datos inventados). Solo cambia la columna «Medido»: la escribe el servidor. Las calibrables llevan el valor
del ERP en tenue y «×» cuando están a mano, como glass, marco y láser.</p>
<div class="caja">
  <h2>Puntos por fila</h2>
  <div class="marco">
    <table aria-label="Puntos por fila">
      <thead><tr><th>Tarea</th><th>Puntos</th><th>Medido</th><th>Principal</th><th>Cómo la reconoce el ERP</th></tr></thead>
      <tbody>
        <tr><td>Chasis</td><td><span class="valor">3,26</span></td><td class="medido">medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01</td><td>✓</td><td class="reconoce">Pieza «cha…»</td></tr>
        <tr><td>Pantalla</td><td><span class="valor">1,5</span></td><td class="medido">medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica</td><td>✓</td><td class="reconoce">Pieza «lcd…» (también las acabadas en «ic»)</td></tr>
        <tr><td>Puerto de carga</td><td><span class="valor">1,2</span></td><td class="medido">se mide el día 1 con los días de trabajo</td><td>✓</td><td class="reconoce">Pieza «carg…», u «otro» que dice «puerto» o «carga» (no «puerto sim»)</td></tr>
        <tr><td>Batería</td><td><span class="valor">1,0</span></td><td class="medido">referencia · 1 punto = 20,5 min · 3.175 casos</td><td>✓</td><td class="reconoce">Pieza «bat…»</td></tr>
        <tr><td>Tapa trasera</td><td><span class="valor amano">1,1</span><span class="x" title="Quitar el valor puesto a mano">×</span><span class="erp">ERP 0,92</span></td><td class="medido">medido 0,92 · ±12 % · manda el valor a mano</td><td>✓</td><td class="reconoce">Pieza «tapa…», o «otro» que dice «tapa»; con un chasis no suma</td></tr>
        <tr><td>Face ID</td><td><span class="valor">1,0</span></td><td class="medido">pocos casos (12; hacen falta 40)</td><td>✓</td><td class="reconoce">Pieza «face…»</td></tr>
        <tr><td>Cámara</td><td><span class="valor">0,7</span></td><td class="medido">medido 0,72 · 14,8 min · ±15 % · 120 casos · igual</td><td>✓</td><td class="reconoce">Pieza «cam…» o «flexcam…», u «otro» que dice «cámara» o «cam frontal» (no «lente»)</td></tr>
        <tr><td>Otro</td><td><span class="valor">0,8</span></td><td class="medido">medido 0,82 · 16,8 min · ±9 % · 293 casos · igual</td><td></td><td class="reconoce">«Otro» con cualquier otro texto: lavado, altavoz, botonera, vibrador… (máximo 1,5 por teléfono)</td></tr>
        <tr><td>Pulido</td><td><span class="valor">0,75</span></td><td class="medido">medido 0,78 · 16,0 min · ±11 % · 410 casos · igual</td><td></td><td class="reconoce">Trabajo de pulido, u «otro» que dice «pulir»</td></tr>
        <tr><td>Glass</td><td><span class="valor">0,688</span></td><td class="medido">igualado: día de glass 12,0 → día de reparación 13,2 (factor 1,10; 150 y 300 días)</td><td></td><td class="reconoce">Pieza «gi…» o «gix…» en un trabajo de glass</td></tr>
        <tr><td>Marco</td><td><span class="valor">0,688</span></td><td class="medido">igualado: día de glass 12,0 → día de reparación 13,2 (factor 1,10; 150 y 300 días)</td><td></td><td class="reconoce">Pieza «mc…» en un trabajo de glass</td></tr>
        <tr><td>Abrir</td><td><span class="valor">0,375</span></td><td class="medido">a mano</td><td></td><td class="reconoce">«Otro» que dice «abrir»; solo si el teléfono no lleva otro trabajo con puntos ni pantalla</td></tr>
        <tr><td>Cerrar</td><td><span class="valor">0,375</span></td><td class="medido">a mano</td><td></td><td class="reconoce">«Otro» que dice «cerrar»; igual que abrir</td></tr>
        <tr><td>Láser</td><td><span class="valor">0,275</span></td><td class="medido">igualado: día de glass 12,0 → día de reparación 13,2 (factor 1,10; 150 y 300 días)</td><td></td><td class="reconoce">«Otro» que dice «laser»</td></tr>
      </tbody>
    </table>
  </div>
</div>
</body>
</html>
```

- [ ] **Step 2: Capturas a 1280 y 390 px**

Guardar este script en el scratchpad de la sesión como `captura-prototipo.cjs`:

```js
const { chromium } = require('@playwright/test')
const fs = require('fs')
const salida = 'C:/Users/dev/Documents/capturas-escritorio/calibracion-dias'
fs.mkdirSync(salida, { recursive: true })
;(async () => {
  const b = await chromium.launch()
  for (const ancho of [1280, 390]) {
    const p = await b.newPage({ viewport: { width: ancho, height: 900 } })
    await p.goto('file:///C:/Users/dev/Documents/wt/docs-calibracion-dias/docs/superpowers/specs/assets/2026-12-22-calibracion-dias-prototipo.html')
    await p.screenshot({ path: `${salida}/prototipo-${ancho}.png`, fullPage: true })
    const desborda = await p.evaluate(() => document.documentElement.scrollWidth > window.innerWidth)
    console.log(ancho, 'la página se desborda de lado:', desborda)
  }
  await b.close()
})()
```

```bash
NODE_PATH=C:/Users/dev/Documents/wt/web-calibracion-dias/node_modules node <scratchpad>/captura-prototipo.cjs
```

Expected:
- `1280 la página se desborda de lado: false` y `390 la página se desborda de lado: false`. A 390 px la tabla se desplaza dentro de su marco.
- Mirar las dos capturas: a 390 px «Medido» se parte en líneas y la columna «Tarea» va fija.

- [ ] **Step 3: Commit del prototipo** (docs, sin las capturas)

```bash
cd C:/Users/dev/Documents/wt/docs-calibracion-dias && git add docs/superpowers/specs/assets/2026-12-22-calibracion-dias-prototipo.html && git commit -m "docs(rendimiento): prototipo de la columna Medido de Puntos por fila (calibracion por dias mezclados)"
```

- [ ] **Step 4: STOP**

Enseñar al responsable de IT las dos capturas (rutas de arriba) y el HTML. **Las Tasks 13, 14 y 15 no empiezan hasta su aprobación.** Si pide cambios en los textos, se cambian aquí y en `textoMedido` (Task 10) a la vez. Mientras, siguen las tareas del servidor.

---

### Task 2: `Nnls` — mínimos cuadrados no negativos sobre la matriz de Gram

**Files:**
- Create: `S/src/main/java/com/reparaciones/servidor/rendimiento/Nnls.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/NnlsTest.java`

**Interfaces:**
- Produces: `public static double[] Nnls.resolver(double[][] g, double[] b)`.
  - Devuelve x ≥ 0 que minimiza ½·xᵀGx − bᵀx.
  - G = AᵀA, de K × K; b = Aᵀy.
  - Una columna sin datos o que repite otra se queda en 0.

- [ ] **Step 1: Escribir el test que falla**

```java
package com.reparaciones.servidor.rendimiento;

import org.junit.jupiter.api.Test;

import java.util.Random;

import static org.junit.jupiter.api.Assertions.*;

/** NNLS de Lawson–Hanson sobre la matriz de Gram (spec 2026-12-22-calibracion-dias-mezclados §3.4). */
class NnlsTest {

    @Test void sinRestriccionActivaEsLaSolucionNormal() {
        assertArrayEquals(new double[]{1, 2}, Nnls.resolver(new double[][]{{2, 1}, {1, 1}}, new double[]{4, 3}), 1e-9);
    }

    @Test void loQueSaldriaNegativoSeQuedaEnCero() {
        assertArrayEquals(new double[]{3, 0}, Nnls.resolver(new double[][]{{1, 0}, {0, 1}}, new double[]{3, -1}), 1e-9);
        // sin restricción daría (−1, 3); con x ≥ 0, (0, 2)
        assertArrayEquals(new double[]{0, 2}, Nnls.resolver(new double[][]{{2, 1}, {1, 1}}, new double[]{1, 2}), 1e-9);
    }

    @Test void unaColumnaSinDatosSeQuedaEnCero() {
        assertArrayEquals(new double[]{2, 0, 2},
                Nnls.resolver(new double[][]{{4, 0, 0}, {0, 0, 0}, {0, 0, 9}}, new double[]{8, 0, 18}), 1e-9);
    }

    @Test void nuncaDaNegativosYCumpleLasCondicionesDeOptimo() {
        Random azar = new Random(7);
        for (int t = 0; t < 200; t++) {
            int k = 6, n = 20;
            double[][] a = new double[n][k];
            double[] y = new double[n];
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < k; j++) a[i][j] = azar.nextGaussian();
                y[i] = azar.nextGaussian();
            }
            double[][] g = new double[k][k];
            double[] b = new double[k];
            for (int i = 0; i < n; i++)
                for (int p = 0; p < k; p++) {
                    b[p] += a[i][p] * y[i];
                    for (int q = 0; q < k; q++) g[p][q] += a[i][p] * a[i][q];
                }
            double[] x = Nnls.resolver(g, b);
            for (int p = 0; p < k; p++) {
                double w = b[p];
                for (int q = 0; q < k; q++) w -= g[p][q] * x[q];
                assertTrue(x[p] >= 0, "negativo");
                assertTrue(w <= 1e-8, "se podría bajar el error subiendo x" + p);
                if (x[p] > 0) assertEquals(0, w, 1e-8, "libre con gradiente");
            }
        }
    }
}
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=NnlsTest`
Expected: `COMPILATION ERROR … cannot find symbol … Nnls`.

- [ ] **Step 3: Implementación**

```java
package com.reparaciones.servidor.rendimiento;

/**
 * Mínimos cuadrados no negativos (Lawson–Hanson) sobre la matriz de Gram (spec 2026-12-22-calibracion-dias-mezclados §3.4):
 * minimiza ½·xᵀGx − bᵀx con x ≥ 0, que es lo mismo que ‖Ax − y‖² con G = AᵀA y b = Aᵀy. Trabaja con matrices de K × K (17
 * como mucho), no con los cientos de días. Puro.
 */
public final class Nnls {

    private Nnls() {}

    /** x ≥ 0 que mejor resuelve G·x = b. Una columna sin datos (o que repite otra) se queda en 0. */
    public static double[] resolver(double[][] g, double[] b) {
        int k = b.length;
        double escala = 1;
        for (int i = 0; i < k; i++) escala = Math.max(escala, Math.abs(g[i][i]));
        double tol = 1e-10 * escala;
        boolean[] libre = new boolean[k];
        double[] x = new double[k];
        for (int vuelta = 0; vuelta < 3 * k + 10; vuelta++) {
            double[] w = gradiente(g, b, x);
            int j = -1;
            double max = tol;
            for (int i = 0; i < k; i++)
                if (!libre[i] && w[i] > max) { max = w[i]; j = i; }
            if (j < 0) break;
            libre[j] = true;
            for (int interior = 0; interior <= k; interior++) {
                double[] z = resolverLibres(g, b, libre, escala);
                boolean positivo = true;
                for (int i = 0; i < k; i++) if (libre[i] && z[i] <= 0) positivo = false;
                if (positivo) { x = z; break; }
                double alfa = 1;
                for (int i = 0; i < k; i++) {
                    if (!libre[i] || z[i] > 0) continue;
                    double d = x[i] - z[i];
                    alfa = Math.min(alfa, d <= 0 ? 0 : x[i] / d);
                }
                for (int i = 0; i < k; i++) x[i] += alfa * (z[i] - x[i]);
                for (int i = 0; i < k; i++)
                    if (libre[i] && x[i] <= 1e-12) { x[i] = 0; libre[i] = false; }
            }
        }
        for (int i = 0; i < k; i++) if (x[i] < 0) x[i] = 0;
        return x;
    }

    /** b − G·x: lo que bajaría el error al subir cada x. */
    private static double[] gradiente(double[][] g, double[] b, double[] x) {
        int k = b.length;
        double[] w = new double[k];
        for (int i = 0; i < k; i++) {
            double s = b[i];
            for (int j = 0; j < k; j++) s -= g[i][j] * x[j];
            w[i] = s;
        }
        return w;
    }

    /** G·z = b solo con las columnas libres (las demás, 0), por eliminación con pivote. Una columna sin pivote (sin datos o
     *  igual a otra) sale de las libres y se resuelve otra vez sin ella. */
    private static double[] resolverLibres(double[][] g, double[] b, boolean[] libre, double escala) {
        int k = b.length;
        while (true) {
            int[] p = new int[k];
            int n = 0;
            for (int i = 0; i < k; i++) if (libre[i]) p[n++] = i;
            double[][] a = new double[n][n + 1];
            for (int r = 0; r < n; r++) {
                for (int c = 0; c < n; c++) a[r][c] = g[p[r]][p[c]];
                a[r][n] = b[p[r]];
            }
            int singular = -1;
            for (int c = 0; c < n && singular < 0; c++) {
                int piv = c;
                for (int r = c + 1; r < n; r++) if (Math.abs(a[r][c]) > Math.abs(a[piv][c])) piv = r;
                if (Math.abs(a[piv][c]) < 1e-12 * escala) { singular = c; break; }
                double[] t = a[c]; a[c] = a[piv]; a[piv] = t;
                for (int r = 0; r < n; r++) {
                    if (r == c || a[r][c] == 0) continue;
                    double f = a[r][c] / a[c][c];
                    for (int q = c; q <= n; q++) a[r][q] -= f * a[c][q];
                }
            }
            if (singular >= 0) { libre[p[singular]] = false; continue; }
            double[] z = new double[k];
            for (int r = 0; r < n; r++) z[p[r]] = a[r][n] / a[r][r];
            return z;
        }
    }
}
```

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest=NnlsTest`
Expected: sin salida, código 0 (4 tests en verde).

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/rendimiento/Nnls.java src/test/java/com/reparaciones/servidor/rendimiento/NnlsTest.java && git commit -m "feat(rendimiento): NNLS de Lawson-Hanson sobre la matriz de Gram para la calibracion por dias mezclados"
```

---

### Task 3: `CalibracionDias` — variables, días que valen y recorte

**Files:**
- Create: `S/src/main/java/com/reparaciones/servidor/rendimiento/CalibracionDias.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/CalibracionDiasTest.java`

**Interfaces:**
- Consumes:
  - `Evento` (`idTec, imei, cierre, tarea, detalle, pieza, clase, modelo, repTec, repTel, extra, puntos`);
  - `Jornadas.Horarios`, `Jornadas.HORAS_JORNADA`;
  - `DiaDeLinea.de(List<Evento>, double)`;
  - `DiasAusente`;
  - `Valores.v7()`.
- Produces (las Tasks 4, 5, 9 y 12 lo usan):
  - Constantes:
    - `public static final int MIN_DIAS = 200, MIN_CASOS = 40, REMUESTREOS = 200, MAX_VUELTAS = 200;`
    - `public static final double RECORTE = 0.05, MAX_MARGEN = 20, MIN_CAMBIO = 0.05, TOLERANCIA = 1e-4;`
  - `public static final List<String> VARIABLES`: 15, en este orden: `bateria, chasis, pantalla, camara, tapa, puerto_carga, face_id, digitalizador, otro, pulido, glass_marco, laser, abrir, cerrar, otro_refurbish`.
  - `public static final List<String> CALIBRABLES = chasis, pantalla, tapa, camara, puerto_carga, face_id, digitalizador, otro, pulido`.
  - `public record Dia(int idTec, LocalDate dia, double minutos, int[] unidades)`. `unidades` va en el orden de `VARIABLES`.
  - `static String[] variables(Tarea t)`.
  - `public static List<Dia> dias(List<Evento> marcados, Jornadas.Horarios horarios, Set<LocalDate> festivos, Set<Integer> equipo, DiasAusente ausente, LocalDate desde, LocalDate hasta)`: ordenada por día y técnico.
  - `public static List<Dia> recortar(List<Dia> dias)`.
  - `static double[] valoresV7()` y `static double ritmoV7(Dia d, double[] v7)`.

- [ ] **Step 1: Escribir el test que falla**

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Tarea;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;
import java.util.*;

import static org.junit.jupiter.api.Assertions.*;

/** Calibración por días mezclados (spec 2026-12-22-calibracion-dias-mezclados §3-§4). Datos inventados. */
class CalibracionDiasTest {

    static final LocalDate LUN = LocalDate.of(2026, 11, 16);      // lunes
    static final Jornadas.Horarios TALLER = Jornadas.desde(Map.of());
    static final int BAT = 0, CHA = 1, PANT = 2, OTRO = 8, GLASS_MARCO = 10, ABRIR = 12, CERRAR = 13;

    static Evento ev(int tec, LocalDate dia, Tarea t, char clase, double puntos, boolean extra) {
        return new Evento(tec, "350000000000001", dia.atTime(10, 0), t, null, "x", clase, null, null, null, extra, puntos);
    }

    static int[] unidades(int bateria, int chasis, int otro) {
        int[] u = new int[CalibracionDias.VARIABLES.size()];
        u[BAT] = bateria;
        u[CHA] = chasis;
        u[OTRO] = otro;
        return u;
    }

    // ── Variables y días (§3.2, §3.3) ──

    @Test void cadaTareaVaASuVariable() {
        assertArrayEquals(new String[]{"abrir", "cerrar"}, CalibracionDias.variables(Tarea.ABRIR_CERRAR));
        assertArrayEquals(new String[]{"otro"}, CalibracionDias.variables(Tarea.SIN_COMENTARIO));
        assertArrayEquals(new String[]{"pulido"}, CalibracionDias.variables(Tarea.PULIR));
        assertArrayEquals(new String[]{"glass_marco"}, CalibracionDias.variables(Tarea.MARCO));
        assertArrayEquals(new String[]{"otro_refurbish"}, CalibracionDias.variables(Tarea.OTRO_REFURBISH));
        for (Tarea t : Tarea.values())
            for (String v : CalibracionDias.variables(t)) assertTrue(CalibracionDias.VARIABLES.contains(v), t + " → " + v);
    }

    @Test void losValoresV7DeCadaVariable() {
        double[] v7 = CalibracionDias.valoresV7();
        assertEquals(1.0, v7[BAT]);
        assertEquals(3.0, v7[CHA]);
        assertEquals(0.625, v7[GLASS_MARCO]);                                        // el del glass
        assertEquals(0.0, v7[CalibracionDias.VARIABLES.indexOf("otro_refurbish")]);   // no tiene valor propio
    }

    @Test void cuentanLosDiasDelEquipoEnHorarioSinFestivosAusenciasExtraNiGlass() {
        List<Evento> e = new ArrayList<>();
        e.add(ev(1, LUN, Tarea.BATERIA, 'R', 1, false));
        e.add(ev(1, LUN, Tarea.BATERIA, 'R', 1, false));
        e.add(ev(1, LUN, Tarea.CHASIS, 'R', 3, false));
        e.add(ev(1, LUN, Tarea.ABRIR_CERRAR, 'R', 0, false));
        e.add(ev(1, LUN, Tarea.CHASIS, 'R', 3, true));                          // hora extra: no cuenta
        e.add(ev(1, LUN.plusDays(1), Tarea.BATERIA, 'R', 1, false));            // festivo
        e.add(ev(1, LUN.plusDays(2), Tarea.BATERIA, 'R', 1, false));            // no viene
        for (int i = 0; i < 3; i++) e.add(ev(1, LUN.plusDays(3), Tarea.GLASS, 'G', 0.625, false));
        e.add(ev(1, LUN.plusDays(3), Tarea.MARCO, 'G', 0.625, false));          // día de glass
        e.add(ev(1, LUN.plusDays(4), Tarea.BATERIA, 'R', 1, true));             // solo extra
        e.add(ev(1, LUN.plusDays(5), Tarea.BATERIA, 'R', 1, false));            // sábado: sin horas de horario
        e.add(ev(2, LUN, Tarea.BATERIA, 'R', 1, false));                        // no es del equipo
        e.add(ev(1, LUN.minusDays(7), Tarea.BATERIA, 'R', 1, false));           // fuera de la ventana
        e.add(ev(3, LUN.plusDays(3), Tarea.BATERIA, 'R', 1, false));            // día mixto: sí cuenta
        e.add(ev(3, LUN.plusDays(3), Tarea.GLASS, 'G', 0.625, false));
        var dias = CalibracionDias.dias(e, TALLER, Set.of(LUN.plusDays(1)), Set.of(1, 3),
                DiasAusente.de(Map.of(1, Set.of(LUN.plusDays(2)))), LUN, LUN.plusDays(6));
        assertEquals(2, dias.size());
        var lunes = dias.get(0);
        assertEquals(1, lunes.idTec());
        assertEquals(LUN, lunes.dia());
        assertEquals(540, lunes.minutos(), 1e-9);                             // lunes del taller: 9 h
        int[] u = new int[CalibracionDias.VARIABLES.size()];
        u[BAT] = 2; u[CHA] = 1; u[ABRIR] = 1; u[CERRAR] = 1;                      // abrir+cerrar cuenta en las dos
        assertArrayEquals(u, lunes.unidades());
        var mixto = dias.get(1);
        assertEquals(3, mixto.idTec());
        assertEquals(480, mixto.minutos(), 1e-9);                             // jueves: 8 h
        assertEquals(1, mixto.unidades()[BAT]);
        assertEquals(1, mixto.unidades()[GLASS_MARCO]);
    }

    @Test void elRecorteQuitaEl5PorCientoDeCadaLado() {
        List<CalibracionDias.Dia> dias = new ArrayList<>();
        for (int i = 1; i <= 40; i++) dias.add(new CalibracionDias.Dia(1, LUN.plusDays(i), 540, unidades(i, 0, 0)));
        var quedan = CalibracionDias.recortar(dias);
        assertEquals(36, quedan.size());                                    // 2 de abajo y 2 de arriba
        assertEquals(3, quedan.get(0).unidades()[BAT]);
        assertEquals(38, quedan.get(35).unidades()[BAT]);
        assertEquals(19, CalibracionDias.recortar(dias.subList(0, 19)).size());   // con menos de 20 no quita ninguno
    }
}
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=CalibracionDiasTest`
Expected: `COMPILATION ERROR … cannot find symbol … CalibracionDias`.

- [ ] **Step 3: Implementación** (la clase entera; las Tasks 4 y 5 le añaden miembros)

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.DiaDeLinea;
import com.reparaciones.servidor.estadisticas.Evento;
import com.reparaciones.servidor.estadisticas.Jornadas;
import com.reparaciones.servidor.estadisticas.Tarea;
import com.reparaciones.servidor.estadisticas.Valores;

import java.time.LocalDate;
import java.util.*;

/**
 * Calibración de la tabla de puntos por «días mezclados» (spec 2026-12-22-calibracion-dias-mezclados §3-§4). Cada día de un
 * técnico del Taller es una ecuación: minutos del día = (Σ unidades_k × m_k) ÷ s_t, con m_k los minutos de cada tarea y s_t la
 * velocidad del técnico. Se resuelven todos los días a la vez y los puntos de una fila son m_k ÷ m_bateria × valor de la
 * batería: la batería es la referencia. Puro.
 */
public final class CalibracionDias {

    private CalibracionDias() {}

    public static final int MIN_DIAS = 200, MIN_CASOS = 40, REMUESTREOS = 200, MAX_VUELTAS = 200;
    public static final double RECORTE = 0.05, MAX_MARGEN = 20, MIN_CAMBIO = 0.05, TOLERANCIA = 1e-4;

    /** Variables del ajuste (§3.3), en este orden. */
    public static final List<String> VARIABLES = List.of("bateria", "chasis", "pantalla", "camara", "tapa", "puerto_carga",
            "face_id", "digitalizador", "otro", "pulido", "glass_marco", "laser", "abrir", "cerrar", "otro_refurbish");
    /** Filas que la calibración puede cambiar (decisión 5). La batería es la referencia y no cambia; glass, marco y láser los
     *  lleva la igualación; abrir, cerrar y revisión, a mano. */
    public static final List<String> CALIBRABLES = List.of("chasis", "pantalla", "tapa", "camara", "puerto_carga", "face_id",
            "digitalizador", "otro", "pulido");
    static final int BATERIA = 0;

    private static final Map<Tarea, int[]> INDICES = new EnumMap<>(Tarea.class);
    static {
        for (Tarea t : Tarea.values()) {
            String[] v = variables(t);
            int[] i = new int[v.length];
            for (int j = 0; j < v.length; j++) i[j] = VARIABLES.indexOf(v[j]);
            INDICES.put(t, i);
        }
    }

    /** Un día de un técnico: sus minutos de horario y las unidades de cada variable (en el orden de VARIABLES). */
    public record Dia(int idTec, LocalDate dia, double minutos, int[] unidades) {}

    /** Variables de una tarea (§3.3): ABRIR_CERRAR cuenta 1 en abrir y 1 en cerrar. */
    static String[] variables(Tarea t) {
        return switch (t) {
            case BATERIA -> new String[]{"bateria"};
            case CHASIS -> new String[]{"chasis"};
            case PANTALLA -> new String[]{"pantalla"};
            case CAMARA -> new String[]{"camara"};
            case TAPA -> new String[]{"tapa"};
            case PUERTO_CARGA -> new String[]{"puerto_carga"};
            case FACE_ID -> new String[]{"face_id"};
            case DIGITALIZADOR -> new String[]{"digitalizador"};
            case OTRO, SIN_COMENTARIO -> new String[]{"otro"};
            case PULIDO, PULIR -> new String[]{"pulido"};
            case GLASS, MARCO -> new String[]{"glass_marco"};
            case LASER -> new String[]{"laser"};
            case ABRIR -> new String[]{"abrir"};
            case CERRAR -> new String[]{"cerrar"};
            case ABRIR_CERRAR -> new String[]{"abrir", "cerrar"};
            case OTRO_REFURBISH -> new String[]{"otro_refurbish"};
        };
    }

    private static final Comparator<Dia> ORDEN = Comparator.comparing(Dia::dia).thenComparingInt(Dia::idTec);

    /** Días que valen (§3.2), ordenados por día y técnico: del equipo, en la ventana, en horario (sin lo anotado como extra),
     *  con horas de horario, sin festivos ni días que no viene, y que no sean de glass. Minutos = horas de su horario × 60. */
    public static List<Dia> dias(List<Evento> marcados, Jornadas.Horarios horarios, Set<LocalDate> festivos,
                                 Set<Integer> equipo, DiasAusente ausente, LocalDate desde, LocalDate hasta) {
        Map<String, List<Evento>> porDia = new HashMap<>();
        for (Evento e : marcados)
            if (!e.extra() && equipo.contains(e.idTec()) && !e.dia().isBefore(desde) && !e.dia().isAfter(hasta)
                    && !festivos.contains(e.dia()) && !ausente.en(e.idTec(), e.dia()))
                porDia.computeIfAbsent(e.idTec() + "|" + e.dia(), k -> new ArrayList<>()).add(e);
        List<Dia> out = new ArrayList<>();
        for (List<Evento> dia : porDia.values()) {
            Evento uno = dia.get(0);
            double horas = horarios.de(uno.idTec(), uno.dia()).horasDe(uno.dia().getDayOfWeek());
            if (horas <= 0) continue;
            if (DiaDeLinea.de(dia, horas / Jornadas.HORAS_JORNADA) == DiaDeLinea.Tipo.GLASS) continue;
            int[] u = new int[VARIABLES.size()];
            for (Evento e : dia) for (int k : INDICES.get(e.tarea())) u[k]++;
            out.add(new Dia(uno.idTec(), uno.dia(), horas * 60, u));
        }
        out.sort(ORDEN);
        return out;
    }

    /** Quita el 5 % de días con menos y el 5 % con más puntos v7 por hora de horario (§3.2). Devuelve el resto ordenado por
     *  día y técnico. */
    public static List<Dia> recortar(List<Dia> dias) {
        int n = dias.size(), q = (int) Math.floor(n * RECORTE);
        double[] v7 = valoresV7();
        List<Dia> orden = new ArrayList<>(dias);
        orden.sort(Comparator.comparingDouble((Dia d) -> ritmoV7(d, v7)).thenComparing(ORDEN));
        List<Dia> out = new ArrayList<>(orden.subList(q, n - q));
        out.sort(ORDEN);
        return out;
    }

    /** Valor v7 de cada variable: glass_marco, el del glass; otro_refurbish no tiene valor propio (0). */
    static double[] valoresV7() {
        Map<String, Double> v7 = Valores.v7().mapa();
        double[] out = new double[VARIABLES.size()];
        for (int k = 0; k < out.length; k++) {
            String v = VARIABLES.get(k);
            out[k] = v.equals("glass_marco") ? v7.get("glass") : v7.getOrDefault(v, 0.0);
        }
        return out;
    }

    /** Puntos v7 por hora de horario de un día. */
    static double ritmoV7(Dia d, double[] v7) {
        double p = 0;
        for (int k = 0; k < v7.length; k++) p += d.unidades()[k] * v7[k];
        return p / (d.minutos() / 60);
    }
}
```

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest=CalibracionDiasTest`
Expected: sin salida, código 0.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/rendimiento/CalibracionDias.java src/test/java/com/reparaciones/servidor/rendimiento/CalibracionDiasTest.java && git commit -m "feat(rendimiento): calibracion por dias mezclados, dias que valen, unidades y recorte del 5 %"
```

---

### Task 4: `CalibracionDias` — ajuste con velocidad por técnico

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/CalibracionDias.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/CalibracionDiasTest.java`

**Interfaces:**
- Consumes: `Nnls.resolver` (Task 2).
- Produces:
  - `public record Ajuste(double[] minutos, double[] velocidad, int vueltas)`:
    - `minutos` = m de cada columna;
    - `velocidad` = s de cada técnico por su índice 0..T-1, con media ponderada por días = 1.
  - `static Ajuste ajustar(double[][] x, double[] y, int[] tec, double[] pesos, Ajuste inicio)`. `inicio` puede ser null (velocidad 1).
  - `static double cambioRelativo(double[] antes, double[] ahora)`.

- [ ] **Step 1: Añadir los tests que fallan** (dentro de `CalibracionDiasTest`, antes de la última `}`)

```java
    // ── Ajuste con velocidad (§3.4) ──

    /** 7 composiciones (batería, chasis, otro) que se repiten, 3 técnicos uno tras otro. Minutos exactos: m = 20, 66 y 18
     *  divididos por la velocidad de cada técnico. */
    static final int[][] COMPOSICIONES = {{6, 5, 5}, {15, 2, 6}, {6, 3, 9}, {12, 2, 6}, {9, 0, 10}, {3, 4, 8}, {10, 1, 12}};
    static final double[] M = {20, 66, 18};

    record Datos(double[][] x, double[] y, int[] tec, double[] pesos) {}

    static Datos exactos(double[] velocidad) {
        int n = 210;
        double[][] x = new double[n][3];
        double[] y = new double[n], pesos = new double[n];
        int[] tec = new int[n];
        for (int i = 0; i < n; i++) {
            int[] c = COMPOSICIONES[(i / 3) % COMPOSICIONES.length];
            for (int p = 0; p < 3; p++) x[i][p] = c[p];
            tec[i] = i % 3;
            y[i] = (c[0] * M[0] + c[1] * M[1] + c[2] * M[2]) / velocidad[tec[i]];
            pesos[i] = 1;
        }
        return new Datos(x, y, tec, pesos);
    }

    @Test void recuperaLosMinutosYLaVelocidadDeCadaTecnico() {
        var d = exactos(new double[]{1.2, 0.8, 1.0});                   // media 1 (mismos días cada uno)
        var a = CalibracionDias.ajustar(d.x(), d.y(), d.tec(), d.pesos(), null);
        for (int p = 0; p < 3; p++) assertEquals(M[p], a.minutos()[p], M[p] * 0.01);
        assertArrayEquals(new double[]{1.2, 0.8, 1.0}, a.velocidad(), 0.01);
    }

    @Test void conVelocidad1DaLoMismoQueSinVelocidad() {
        var d = exactos(new double[]{1, 1, 1});
        var a = CalibracionDias.ajustar(d.x(), d.y(), d.tec(), d.pesos(), null);
        double[][] g = new double[3][3];
        double[] b = new double[3];
        for (int i = 0; i < d.y().length; i++)
            for (int p = 0; p < 3; p++) {
                b[p] += d.x()[i][p] * d.y()[i];
                for (int q = 0; q < 3; q++) g[p][q] += d.x()[i][p] * d.x()[i][q];
            }
        assertArrayEquals(Nnls.resolver(g, b), a.minutos(), 1e-6);
        assertArrayEquals(new double[]{1, 1, 1}, a.velocidad(), 1e-9);
    }

    @Test void unPesoDe2EsComoRepetirElDia() {
        Random azar = new Random(5);
        int n = 60;
        double[][] x = new double[n][3];
        double[] y = new double[n], pesos = new double[n];
        int[] tec = new int[n];
        for (int i = 0; i < n; i++) {
            for (int p = 0; p < 3; p++) x[i][p] = 1 + azar.nextInt(8);
            y[i] = x[i][0] * 20 + x[i][1] * 66 + x[i][2] * 18 + azar.nextGaussian() * 30;
            tec[i] = i % 3;
            pesos[i] = 1;
        }
        pesos[0] = 2;
        var conPeso = CalibracionDias.ajustar(x, y, tec, pesos, null);
        double[][] x2 = Arrays.copyOf(x, n + 1);
        x2[n] = x[0];
        double[] y2 = Arrays.copyOf(y, n + 1);
        y2[n] = y[0];
        int[] tec2 = Arrays.copyOf(tec, n + 1);
        tec2[n] = tec[0];
        double[] unos = new double[n + 1];
        Arrays.fill(unos, 1);
        assertArrayEquals(CalibracionDias.ajustar(x2, y2, tec2, unos, null).minutos(), conPeso.minutos(), 1e-9);
        // desde un resultado ya ajustado, no hace falta más que una vuelta
        assertEquals(1, CalibracionDias.ajustar(x, y, tec, pesos, conPeso).vueltas());
    }

    @Test void elCambioRelativoNoCuentaLasColumnasEnCero() {
        assertEquals(0.0, CalibracionDias.cambioRelativo(new double[]{0, 10}, new double[]{1e-12, 10}));
        assertEquals(0.1, CalibracionDias.cambioRelativo(new double[]{0, 10}, new double[]{0, 11}), 1e-12);
    }
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=CalibracionDiasTest`
Expected: `COMPILATION ERROR … cannot find symbol … ajustar`.

- [ ] **Step 3: Implementación** (añadir a `CalibracionDias`, después de `ritmoV7`)

```java
    /** minutos: m de cada columna; velocidad: s de cada técnico (por su índice); vueltas: las que hicieron falta. */
    public record Ajuste(double[] minutos, double[] velocidad, int vueltas) {}

    /** Ajuste con velocidad (§3.4) de días con peso (1 en el ajuste completo; las veces que sale en un remuestreo). x: unidades
     *  de cada día por columna; y: minutos del día; tec: índice del técnico (0..T-1). Empieza en inicio (null: velocidad 1).
     *  Alterna m por NNLS y s por técnico; normaliza la media de s, ponderada por días, a 1. Para hasta que ningún m cambie
     *  más de TOLERANCIA o MAX_VUELTAS. Cada vuelta trabaja con las sumas por técnico (Σ x·xᵀ, Σ x·y), no con los días. */
    static Ajuste ajustar(double[][] x, double[] y, int[] tec, double[] pesos, Ajuste inicio) {
        int n = y.length, k = n == 0 ? 0 : x[0].length, t = 0;
        for (int a : tec) t = Math.max(t, a + 1);
        double[][][] sxx = new double[t][k][k];
        double[][] sxy = new double[t][k];
        double[] dias = new double[t];
        for (int i = 0; i < n; i++) {
            double w = pesos[i];
            if (w == 0) continue;
            int a = tec[i];
            dias[a] += w;
            double[] xi = x[i];
            for (int p = 0; p < k; p++) {
                if (xi[p] == 0) continue;
                double wx = w * xi[p];
                sxy[a][p] += wx * y[i];
                for (int q = 0; q < k; q++) sxx[a][p][q] += wx * xi[q];
            }
        }
        double[] s = new double[t];
        Arrays.fill(s, 1);
        if (inicio != null) System.arraycopy(inicio.velocidad(), 0, s, 0, Math.min(t, inicio.velocidad().length));
        double[] m = inicio == null ? null : inicio.minutos().clone();
        int vuelta = 0;
        while (vuelta < MAX_VUELTAS) {
            vuelta++;
            double[][] g = new double[k][k];
            double[] b = new double[k];
            for (int a = 0; a < t; a++) {
                if (dias[a] == 0) continue;
                double u = 1 / s[a], u2 = u * u;
                for (int p = 0; p < k; p++) {
                    b[p] += u * sxy[a][p];
                    for (int q = 0; q < k; q++) g[p][q] += u2 * sxx[a][p][q];
                }
            }
            double[] nuevo = Nnls.resolver(g, b);
            for (int a = 0; a < t; a++) {
                if (dias[a] == 0) continue;
                double pp = cuadratica(sxx[a], nuevo), py = punto(sxy[a], nuevo);
                if (pp > 0 && py > 0) s[a] = pp / py;              // y ≈ (x·m)/s → 1/s = Σ y·(x·m) / Σ (x·m)²
            }
            double suma = 0, total = 0;
            for (int a = 0; a < t; a++) { suma += dias[a] * s[a]; total += dias[a]; }
            double media = total > 0 ? suma / total : 1;
            if (media > 0) {
                for (int a = 0; a < t; a++) s[a] /= media;
                for (int p = 0; p < k; p++) nuevo[p] /= media;       // m/s no cambia
            }
            boolean quieto = m != null && cambioRelativo(m, nuevo) <= TOLERANCIA;
            m = nuevo;
            if (quieto) break;
        }
        return new Ajuste(m == null ? new double[k] : m, s, vuelta);
    }

    private static double cuadratica(double[][] a, double[] v) {
        double s = 0;
        for (int p = 0; p < v.length; p++) for (int q = 0; q < v.length; q++) s += v[p] * a[p][q] * v[q];
        return s;
    }

    private static double punto(double[] a, double[] v) {
        double s = 0;
        for (int p = 0; p < v.length; p++) s += a[p] * v[p];
        return s;
    }

    /** El mayor cambio relativo entre dos vueltas. Las diferencias de 1e-9 o menos no cuentan (columnas en 0). */
    static double cambioRelativo(double[] antes, double[] ahora) {
        double max = 0;
        for (int p = 0; p < antes.length; p++) {
            double d = Math.abs(ahora[p] - antes[p]);
            if (d <= 1e-9) continue;
            max = Math.max(max, d / Math.max(Math.abs(antes[p]), 1e-9));
        }
        return max;
    }
```

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest=CalibracionDiasTest`
Expected: sin salida, código 0.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/rendimiento/CalibracionDias.java src/test/java/com/reparaciones/servidor/rendimiento/CalibracionDiasTest.java && git commit -m "feat(rendimiento): ajuste de la calibracion por dias con velocidad por tecnico (NNLS alternado)"
```

---

### Task 5: `CalibracionDias` — medida, margen y decisión por fila

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/CalibracionDias.java`
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/CalibracionDiasTest.java`

**Interfaces:**
- Produces (las Tasks 9, 10 y 12 lo usan):
  - `public record Medida(String clave, int casos, Double minutos, Double medido, Double margen)`:
    - batería: `medido` y `margen` null;
    - pocas unidades: `minutos`, `medido` y `margen` null.
  - `public record Resultado(int diasAntesDelRecorte, int dias, Double minutosBateria, Map<String, Medida> medidas, String motivo, int vueltas)` con `public boolean calibra()` (`motivo == null`).
    - `medidas` lleva la batería y las 9 calibrables, en ese orden. Si no calibra, va vacío.
  - `public enum Accion { POCAS, MARGEN, A_MANO, IGUAL, APLICAR }`.
  - `public static Resultado medir(List<Evento> marcados, Jornadas.Horarios horarios, Set<LocalDate> festivos, Set<Integer> equipo, DiasAusente ausente, LocalDate desde, LocalDate hasta, YearMonth mes, double valorBateria)`.
  - `static Resultado calcular(List<Dia> dias, int diasAntes, YearMonth mes, double valorBateria)`.
  - `public static Accion decidir(Medida m, boolean aMano, double valorErp)`.
  - Motivos:
    - `"pocos días (N; hacen falta 200)"`;
    - `"pocas baterías (N; hacen falta 40)"`;
    - `"la batería no se pudo medir"`.

- [ ] **Step 1: Añadir los tests que fallan** (dentro de `CalibracionDiasTest`; añadir `import java.time.YearMonth;`)

```java
    // ── Medida, margen y decisión (§3.5, §4) ──

    static final YearMonth DIC = YearMonth.of(2026, 12);
    /** Minutos del horario del taller por día de la semana de las composiciones de abajo. */
    static final int[][] SEMANA = {{6, 5, 5}, {15, 2, 6}, {6, 3, 9}, {12, 2, 6}, {9, 0, 10}};
    static final double[] MINUTOS_SEMANA = {540, 540, 480, 480, 360};

    /** n días exactos de 3 técnicos: batería 20 min, chasis 66 y otro 18. */
    static List<CalibracionDias.Dia> diasExactos(int n) {
        List<CalibracionDias.Dia> out = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            int c = (i / 3) % 5;
            out.add(new CalibracionDias.Dia(1 + i % 3, LocalDate.of(2026, 7, 6).plusDays(i / 3), MINUTOS_SEMANA[c],
                    unidades(SEMANA[c][0], SEMANA[c][1], SEMANA[c][2])));
        }
        return out;
    }

    /** 300 días con los minutos al azar: no se puede medir con precisión. */
    static List<CalibracionDias.Dia> diasRuidosos() {
        Random azar = new Random(3);
        List<CalibracionDias.Dia> out = new ArrayList<>();
        for (int i = 0; i < 300; i++) {
            int[] u = new int[CalibracionDias.VARIABLES.size()];
            u[BAT] = azar.nextInt(10);
            u[CHA] = azar.nextInt(4);
            u[OTRO] = azar.nextInt(8);
            out.add(new CalibracionDias.Dia(1 + i % 3, LocalDate.of(2026, 7, 6).plusDays(i / 3), 300 + azar.nextInt(240), u));
        }
        return out;
    }

    @Test void laBateriaEsLaReferencia() {
        var r = CalibracionDias.calcular(diasExactos(300), 300, DIC, 1.0);
        assertTrue(r.calibra());
        assertEquals(300, r.dias());
        assertEquals(20.0, r.minutosBateria());
        assertEquals(new CalibracionDias.Medida("bateria", 2880, 20.0, null, null), r.medidas().get("bateria"));
        assertEquals(new CalibracionDias.Medida("chasis", 720, 66.0, 3.3, 0.0), r.medidas().get("chasis"));
        assertEquals(new CalibracionDias.Medida("otro", 2160, 18.0, 0.9, 0.0), r.medidas().get("otro"));
        assertEquals(new CalibracionDias.Medida("pantalla", 0, null, null, null), r.medidas().get("pantalla"));
        assertEquals(List.of("bateria", "chasis", "pantalla", "tapa", "camara", "puerto_carga", "face_id", "digitalizador",
                "otro", "pulido"), List.copyOf(r.medidas().keySet()));
    }

    @Test void elValorDeLaBateriaEscalaLosPuntos() {
        assertEquals(6.6, CalibracionDias.calcular(diasExactos(300), 300, DIC, 2.0).medidas().get("chasis").medido());
    }

    @Test void unaVariableConPocasUnidadesNoDaValorNiEstropeaLasDemas() {
        List<CalibracionDias.Dia> dias = new ArrayList<>(diasExactos(300));
        for (int i = 0; i < 12; i++) {                                     // 12 pantallas de 30 min
            var d = dias.get(i);
            int[] u = d.unidades().clone();
            u[PANT] = 1;
            dias.set(i, new CalibracionDias.Dia(d.idTec(), d.dia(), d.minutos() + 30, u));
        }
        var r = CalibracionDias.calcular(dias, 300, DIC, 1.0);
        assertEquals(new CalibracionDias.Medida("pantalla", 12, null, null, null), r.medidas().get("pantalla"));
        assertEquals(3.3, r.medidas().get("chasis").medido());
    }

    @Test void conPocosDiasOPocasBateriasNoSeCalibra() {
        var pocos = CalibracionDias.calcular(diasExactos(199), 199, DIC, 1.0);
        assertFalse(pocos.calibra());
        assertEquals("pocos días (199; hacen falta 200)", pocos.motivo());
        assertTrue(pocos.medidas().isEmpty());
        List<CalibracionDias.Dia> sinBaterias = new ArrayList<>();
        for (int i = 0; i < 300; i++)
            sinBaterias.add(new CalibracionDias.Dia(1, LocalDate.of(2026, 7, 6).plusDays(i), 480, unidades(i < 39 ? 1 : 0, 2, 0)));
        assertEquals("pocas baterías (39; hacen falta 40)", CalibracionDias.calcular(sinBaterias, 300, DIC, 1.0).motivo());
    }

    @Test void elMismoMesDaElMismoMargenYConDiasRuidososPasaDel20() {
        var a = CalibracionDias.calcular(diasRuidosos(), 300, DIC, 1.0);
        var b = CalibracionDias.calcular(diasRuidosos(), 300, DIC, 1.0);
        assertEquals(a.medidas(), b.medidas());                           // semilla fija = año × 100 + mes
        assertTrue(a.medidas().get("chasis").margen() > CalibracionDias.MAX_MARGEN, a.medidas().get("chasis").toString());
    }

    @Test void queSeHaceConCadaFila() {
        var pocas = new CalibracionDias.Medida("pantalla", 12, null, null, null);
        assertEquals(CalibracionDias.Accion.POCAS, CalibracionDias.decidir(pocas, false, 1.5));
        assertEquals(CalibracionDias.Accion.POCAS, CalibracionDias.decidir(pocas, true, 1.5));
        assertEquals(CalibracionDias.Accion.MARGEN, CalibracionDias.decidir(new CalibracionDias.Medida("pantalla", 258, 25.6, 1.25, 20.1), false, 1.5));
        assertEquals(CalibracionDias.Accion.MARGEN, CalibracionDias.decidir(new CalibracionDias.Medida("tapa", 150, 19.0, 0.92, 35.0), true, 1.0));
        assertEquals(CalibracionDias.Accion.A_MANO, CalibracionDias.decidir(new CalibracionDias.Medida("tapa", 150, 19.0, 0.92, 12.0), true, 1.0));
        assertEquals(CalibracionDias.Accion.IGUAL, CalibracionDias.decidir(new CalibracionDias.Medida("otro", 293, 16.8, 0.82, 9.0), false, 0.8));
        assertEquals(CalibracionDias.Accion.APLICAR, CalibracionDias.decidir(new CalibracionDias.Medida("otro", 293, 17.4, 0.85, 20.0), false, 0.8));
        assertEquals(CalibracionDias.Accion.APLICAR, CalibracionDias.decidir(new CalibracionDias.Medida("chasis", 896, 58.0, 2.9, 7.0), false, 3.0));
    }

    @Test void soloSeCalibranLasNueveFilas() {
        assertEquals(List.of("chasis", "pantalla", "tapa", "camara", "puerto_carga", "face_id", "digitalizador", "otro", "pulido"),
                CalibracionDias.CALIBRABLES);
        for (String c : List.of("bateria", "glass", "marco", "laser", "abrir", "cerrar", "revision"))
            assertFalse(CalibracionDias.CALIBRABLES.contains(c), c);
    }
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=CalibracionDiasTest`
Expected: `COMPILATION ERROR … cannot find symbol … calcular`.

- [ ] **Step 3: Implementación**

1. Añadir `import com.reparaciones.servidor.estadisticas.Evento;` (ya está) e `import java.time.YearMonth;`.
2. Debajo de las constantes, añadir:

```java
    /** Lo que cabe en Dificultad_puntos.MEDIDO DECIMAL(5,3) y MARGEN DECIMAL(5,1). */
    static final double MAX_MEDIDO = 99.99, MAX_MARGEN_GUARDADO = 999.9;
```

3. Junto a los otros records, añadir:

```java
    /** La medida de una fila. Sin minutos, medido ni margen: pocas unidades (o la batería, que solo guarda minutos). */
    public record Medida(String clave, int casos, Double minutos, Double medido, Double margen) {}

    /** motivo = por qué no se calibra (null si se calibra). medidas: la batería y las calibrables, en ese orden. */
    public record Resultado(int diasAntesDelRecorte, int dias, Double minutosBateria, Map<String, Medida> medidas,
                            String motivo, int vueltas) {
        public boolean calibra() { return motivo == null; }
    }

    /** Qué se hace con una fila (§4), en el orden en que se mira. */
    public enum Accion { POCAS, MARGEN, A_MANO, IGUAL, APLICAR }
```

4. Al final de la clase, añadir:

```java
    /** Percentil con interpolación lineal; NaN si alguno lo es. */
    static double percentil(double[] valores, double p) {
        double[] a = valores.clone();
        for (double v : a) if (Double.isNaN(v)) return Double.NaN;
        Arrays.sort(a);
        double pos = p * (a.length - 1);
        int lo = (int) Math.floor(pos), hi = (int) Math.ceil(pos);
        return a[lo] + (pos - lo) * (a[hi] - a[lo]);
    }

    static double redondear(double v, int decimales) {
        double f = Math.pow(10, decimales);
        return Math.round(v * f) / f;
    }

    /** La medida del mes (§3): días, recorte, ajuste y margen. */
    public static Resultado medir(List<Evento> marcados, Jornadas.Horarios horarios, Set<LocalDate> festivos,
                                  Set<Integer> equipo, DiasAusente ausente, LocalDate desde, LocalDate hasta, YearMonth mes,
                                  double valorBateria) {
        List<Dia> todos = dias(marcados, horarios, festivos, equipo, ausente, desde, hasta);
        return calcular(recortar(todos), todos.size(), mes, valorBateria);
    }

    /** Ajuste y margen de unos días ya recortados (§3.3-§3.5). Las unidades se cuentan en esos días. */
    static Resultado calcular(List<Dia> dias, int diasAntes, YearMonth mes, double valorBateria) {
        int nv = VARIABLES.size(), n = dias.size();
        int[] casos = new int[nv];
        for (Dia d : dias) for (int v = 0; v < nv; v++) casos[v] += d.unidades()[v];
        if (n < MIN_DIAS)
            return new Resultado(diasAntes, n, null, Map.of(), "pocos días (" + n + "; hacen falta " + MIN_DIAS + ")", 0);
        if (casos[BATERIA] < MIN_CASOS)
            return new Resultado(diasAntes, n, null, Map.of(),
                    "pocas baterías (" + casos[BATERIA] + "; hacen falta " + MIN_CASOS + ")", 0);

        // Columnas: cada variable con MIN_CASOS o más; las demás con alguna unidad, juntas en una sola («pocas»).
        int[] columna = new int[nv];
        int k = 0;
        for (int v = 0; v < nv; v++) columna[v] = casos[v] >= MIN_CASOS ? k++ : -1;
        boolean hayPocas = false;
        for (int v = 0; v < nv; v++) if (casos[v] > 0 && casos[v] < MIN_CASOS) hayPocas = true;
        if (hayPocas) {
            int pocas = k++;
            for (int v = 0; v < nv; v++) if (casos[v] > 0 && casos[v] < MIN_CASOS) columna[v] = pocas;
        }
        Map<Integer, Integer> indiceTec = new LinkedHashMap<>();
        double[][] x = new double[n][k];
        double[] y = new double[n];
        int[] tec = new int[n];
        for (int i = 0; i < n; i++) {
            Dia d = dias.get(i);
            for (int v = 0; v < nv; v++) if (columna[v] >= 0) x[i][columna[v]] += d.unidades()[v];
            y[i] = d.minutos();
            tec[i] = indiceTec.computeIfAbsent(d.idTec(), id -> indiceTec.size());
        }
        double[] unos = new double[n];
        Arrays.fill(unos, 1);
        Ajuste completo = ajustar(x, y, tec, unos, null);
        int cb = columna[BATERIA];
        double mBat = completo.minutos()[cb];
        if (mBat <= 0)
            return new Resultado(diasAntes, n, null, Map.of(), "la batería no se pudo medir", completo.vueltas());

        // Margen (§3.5): días sorteados con reposición, con la semilla del mes, empezando desde el ajuste completo.
        List<String> medibles = new ArrayList<>();
        for (String c : CALIBRABLES) if (casos[VARIABLES.indexOf(c)] >= MIN_CASOS) medibles.add(c);
        double[][] cocientes = new double[medibles.size()][REMUESTREOS];
        Random azar = new Random(mes.getYear() * 100L + mes.getMonthValue());
        for (int r = 0; r < REMUESTREOS; r++) {
            double[] pesos = new double[n];
            for (int j = 0; j < n; j++) pesos[azar.nextInt(n)]++;
            Ajuste a = ajustar(x, y, tec, pesos, completo);
            double bat = a.minutos()[cb];
            for (int c = 0; c < medibles.size(); c++)
                cocientes[c][r] = bat > 0 ? a.minutos()[columna[VARIABLES.indexOf(medibles.get(c))]] / bat : Double.NaN;
        }

        Map<String, Medida> medidas = new LinkedHashMap<>();
        medidas.put("bateria", new Medida("bateria", casos[BATERIA], redondear(mBat, 1), null, null));
        for (String c : CALIBRABLES) {
            int v = VARIABLES.indexOf(c), i = medibles.indexOf(c);
            if (i < 0) { medidas.put(c, new Medida(c, casos[v], null, null, null)); continue; }
            double m = completo.minutos()[columna[v]], cociente = m / mBat;
            double medio = (percentil(cocientes[i], 0.95) - percentil(cocientes[i], 0.05)) / 2;
            double margen = cociente > 0 ? medio / cociente * 100 : Double.POSITIVE_INFINITY;
            if (Double.isNaN(margen) || margen > MAX_MARGEN_GUARDADO) margen = MAX_MARGEN_GUARDADO;
            double medido = Math.min(MAX_MEDIDO, redondear(cociente * valorBateria, 2));
            medidas.put(c, new Medida(c, casos[v], redondear(m, 1), medido, redondear(margen, 1)));
        }
        return new Resultado(diasAntes, n, redondear(mBat, 1), medidas, null, completo.vueltas());
    }

    /** Qué hacer con una fila (§4), en este orden: pocas unidades, margen de más de ±20 %, puesta a mano (solo se guarda el
     *  valor del ERP), se mueve menos de 0,05 del valor del ERP, o se aplica. valorErp: PUNTOS_ERP (o PUNTOS si no hay). Se
     *  compara en milésimas, para que 0,85 frente a 0,8 sea 0,05 justo. */
    public static Accion decidir(Medida m, boolean aMano, double valorErp) {
        if (m.medido() == null) return Accion.POCAS;
        if (m.margen() == null || m.margen() > MAX_MARGEN) return Accion.MARGEN;
        if (aMano) return Accion.A_MANO;
        long medido = Math.round(m.medido() * 1000), erp = Math.round(valorErp * 1000);
        if (Math.abs(medido - erp) < Math.round(MIN_CAMBIO * 1000)) return Accion.IGUAL;
        return Accion.APLICAR;
    }
```

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest=CalibracionDiasTest`
Expected: sin salida, código 0. El margen de chasis con días ruidosos sale en 26,4 (comprobado con este mismo código el 22/12).

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/rendimiento/CalibracionDias.java src/test/java/com/reparaciones/servidor/rendimiento/CalibracionDiasTest.java && git commit -m "feat(rendimiento): medida con la bateria de referencia, margen por remuestreo con semilla del mes y decision por fila"
```

---

### Task 6: Lectura del texto (`Tareas`) y «Cómo la reconoce el ERP» (`TextosPuntos`)

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/estadisticas/Tareas.java` (`categoriaOtro` y `deCategoria`)
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/TextosPuntos.java`
- Test: `S/src/test/java/com/reparaciones/servidor/estadisticas/TareasTest.java`

**Interfaces:**
- Produces:
  - `categoriaOtro` devuelve las categorías nuevas `"puerto de carga"`, `"camara"` y `"vibrador"`.
  - Ya no existe `"puerto de carga (otro)"`.
  - `deCategoria` lleva las dos primeras a `Tarea.PUERTO_CARGA` y `Tarea.CAMARA`.
  - Lo usan la carga por puntos y las Estadísticas.

- [ ] **Step 1: Añadir los tests que fallan** (dentro de `TareasTest`, antes de la última `}`)

```java
    // ── Lectura del texto (spec 2026-12-22-calibracion-dias-mezclados §5) ──

    static Evento uno(FilaTrabajo f) { return ev(f).get(0); }

    @Test void elPuertoDeCargaEsSuTarea() {
        for (String t : List.of("puerto de carga", "cambio puerto carga", "flex de carga"))
            assertEquals(Tarea.PUERTO_CARGA, uno(r("otroi13", t)).tarea(), t);
        assertEquals(Tarea.PUERTO_CARGA, uno(r("puerto carga", null)).tarea());     // escrito a mano en vez del código
    }

    @Test void elPuertoSimNoEsPuertoDeCargaYLaLimpiezaSigueSiendoLavado() {
        var sim = uno(r("otroi13", "puerto sim"));
        assertEquals(Tarea.OTRO, sim.tarea());
        assertEquals("otro: puerto sim", sim.detalle());
        assertEquals("otro: puerto esim roto", uno(r("otroi13", "puerto esim roto")).detalle());
        assertEquals("lavado/limpieza", uno(r("otroi13", "limpieza puerto carga")).detalle());
    }

    @Test void elVibradorEsUnOtro() {
        for (String t : List.of("vibrador", "taptic engine")) {
            var e = uno(r("otroi13", t));
            assertEquals(Tarea.OTRO, e.tarea(), t);
            assertEquals("vibrador", e.detalle(), t);
        }
        assertEquals("flex", uno(r("otroi13", "flex vibrador")).detalle());      // gana la regla de antes
    }

    @Test void laCamaraEsSuTareaSalvoLaLente() {
        for (String t : List.of("camara frontal", "cam frontal", "flex camara", "camaras face id calibracion"))
            assertEquals(Tarea.CAMARA, uno(r("otroi13", t)).tarea(), t);
        assertEquals("lente camara", uno(r("otroi13", "lente camara")).detalle());
        assertEquals("lavado/limpieza", uno(r("otroi13", "Lavado cámara")).detalle());
    }

    @Test void lasFaltasDeAbrirYCerrarSeReconocen() {
        assertEquals(Tarea.CERRAR, uno(r("otroi13", "cerar")).tarea());
        assertEquals(Tarea.CERRAR, uno(r("otroi13", "cerrrar")).tarea());
        assertEquals(Tarea.ABRIR, uno(r("otroi13", "abri")).tarea());
        assertEquals(Tarea.ABRIR_CERRAR, uno(r("otroi13", "abrirr y cerar")).tarea());
        assertEquals(Tarea.CERRAR, uno(g("otroi14", "cerar")).tarea());                 // también en glass
        for (String t : List.of("fabricante", "encerar", "cerrado", "abrillantar"))      // solo al principio de palabra
            assertEquals("otro: " + t, uno(r("otroi13", t)).detalle(), t);
    }

    @Test void enGlassUnOtroConPuertoOCamaraSigueSiendoRefurbish() {
        assertEquals(Tarea.OTRO_REFURBISH, uno(g("otroi14", "puerto de carga")).tarea());
        assertEquals(Tarea.OTRO_REFURBISH, uno(g("otroi14", "camara")).tarea());
    }
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=TareasTest`
Expected: FAIL. Por ejemplo, `elPuertoDeCargaEsSuTarea … expected: <PUERTO_CARGA> but was: <OTRO>`.

- [ ] **Step 3: Implementación**

En `Tareas.java`, sustituir el método `categoriaOtro` entero (con su Javadoc) por:

```java
    /** «abri», «abrir», «abrirr»… al principio de una palabra (spec 2026-12-22-calibracion-dias-mezclados §5.4). */
    private static final Pattern ABRIR = Pattern.compile("\\babrir*\\b");
    /** «cerar», «cerrar», «cerrrar»… al principio de una palabra («cerrado» y «encerar» no). */
    private static final Pattern CERRAR = Pattern.compile("\\bcer+ar");
    /** «puerto sim», «puerto esim»: no es el puerto de carga. */
    private static final Pattern PUERTO_SIM = Pattern.compile("puerto\\s*e?sim");

    static boolean diceAbrir(String c) { return c.contains("abrir") || ABRIR.matcher(c).find(); }

    static boolean diceCerrar(String c) { return c.contains("cerrar") || CERRAR.matcher(c).find(); }

    /** La tarea real de un «otro», por su texto ya normalizado (programa externo, _categoria_otro, con los cambios del spec
     *  2026-12-22-calibracion-dias-mezclados §5: puerto de carga y cámara son su tarea, vibrador es un «otro» y las faltas de
     *  abrir y cerrar se reconocen). */
    public static String categoriaOtro(String c) {
        c = c.replace("maq.laser", "maq. laser").replace("maq laser", "maq. laser");
        if (c.isEmpty()) return "sin comentario";
        boolean abrir = diceAbrir(c), cerrar = diceCerrar(c);
        if (abrir && cerrar) return "abrir+cerrar";
        if (abrir) return "abrir";
        if (cerrar) return "cerrar";
        if (c.contains("laser")) return "maq. laser";
        if (c.contains("lav") || c.contains("limp")) return "lavado/limpieza";
        if ((c.contains("camara") || c.contains("cam frontal")) && !c.contains("lente")) return "camara";
        boolean puertoSim = PUERTO_SIM.matcher(c).find();
        String[][] reglas = {{"alt", "altavoz"}, {"boton", "botonera"}, {"puerto", "puerto de carga"},
                {"carga", "puerto de carga"}, {"tapa", "tapa trasera"}, {"calib", "calibrar bateria"},
                {"lente", "lente camara"}, {"flex", "flex"}, {"sensor", "sensor"}, {"prox", "sensor"},
                {"mic", "microfono"}, {"pulir", "pulir"}};
        for (String[] r : reglas) {
            if (r[0].equals("puerto") && puertoSim) continue;
            if (c.contains(r[0])) return r[1];
        }
        if (c.contains("vibr") || c.contains("taptic")) return "vibrador";
        return "otro: " + c.substring(0, Math.min(20, c.length()));
    }
```

En `deCategoria`, detrás de `case "pulir" -> new Object[]{Tarea.PULIR, null};`, añadir:

```java
            case "puerto de carga" -> new Object[]{Tarea.PUERTO_CARGA, null};
            case "camara" -> new Object[]{Tarea.CAMARA, null};
```

En `TextosPuntos.java`, cambiar tres líneas:

```java
        t.put("puerto_carga", new Texto("Puerto de carga", "Pieza «carg…», u «otro» que dice «puerto» o «carga» (no «puerto sim»)", true));
```
```java
        t.put("camara", new Texto("Cámara", "Pieza «cam…» o «flexcam…», u «otro» que dice «cámara» o «cam frontal» (no «lente»)", true));
```
```java
        t.put("otro", new Texto("Otro", "«Otro» con cualquier otro texto: lavado, altavoz, botonera, vibrador… (máximo 1,5 por teléfono)", false));
```

- [ ] **Step 4: Ver que pasa** (y que nada más de estadísticas se rompe)

Run: `cd S && mvn -q test -Dtest='TareasTest,*Estadisticas*Test,PuntosTest,CalibracionDiasTest'`
Expected: sin salida, código 0. Los casos de antes («Lavado cámara», «abrir», «cambio altavoz», «algo raro»…) siguen igual: se comprobó con este mismo código el 22/12.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/estadisticas/Tareas.java src/main/java/com/reparaciones/servidor/rendimiento/TextosPuntos.java src/test/java/com/reparaciones/servidor/estadisticas/TareasTest.java && git commit -m "feat(puntos): puerto de carga y camara escritos en un otro son su tarea, vibrador es un otro y se reconocen las faltas de abrir y cerrar"
```

---

### Task 7: Migración, vuelta atrás y `crear_bd.sql`

**Files:**
- Create: `S/sql/migracion-calibracion-dias.sql`
- Create: `S/sql/vuelta-atras-calibracion-dias.sql`
- Modify: `S/sql/crear_bd.sql` (`CREATE TABLE Dificultad_puntos` y la fila `puerto_carga` del `INSERT`)
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/MigracionCalibracionDiasTest.java`

**Interfaces:**
- Consumes:
  - `MigracionCargaPuntosTest.leer/sentencias/seccion/ESCRIBE/indice`: estáticos del mismo paquete;
  - `CalibracionDias.CALIBRABLES`;
  - `Valores.v7()`.
- Produces:
  - columnas `Dificultad_puntos.MEDIDO DECIMAL(5,3) NULL` y `MARGEN DECIMAL(5,1) NULL`;
  - copia `Dificultad_puntos_antes_cal`.

- [ ] **Step 1: Escribir el test que falla**

```java
package com.reparaciones.servidor.rendimiento;

import com.reparaciones.servidor.estadisticas.Valores;
import org.junit.jupiter.api.Test;

import java.util.*;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import static com.reparaciones.servidor.rendimiento.MigracionCargaPuntosTest.*;
import static org.junit.jupiter.api.Assertions.*;

/** sql/migracion-calibracion-dias.sql y su vuelta atrás (spec 2026-12-22-calibracion-dias-mezclados §6). Se prueba el texto,
 *  como en MigracionCargaPuntosTest (de ahí salen leer, sentencias, seccion, ESCRIBE e indice). */
class MigracionCalibracionDiasTest {

    static final String MIG = "migracion-calibracion-dias.sql", VUELTA = "vuelta-atras-calibracion-dias.sql";

    @Test void lasVistasPreviasYLasComprobacionesNoEscriben() throws Exception {
        for (String f : List.of(MIG, VUELTA))
            for (String marca : List.of("-- 1) Vista previa", "-- 3) Comprobación"))
                for (String s : sentencias(seccion(leer(f), marca)))
                    if (!s.startsWith("USE ") && !s.startsWith("SET SESSION")) assertFalse(ESCRIBE.matcher(s).find(), f + ": " + s);
    }

    @Test void sePuedeRelanzarYDecideDesdeLaCopia() throws Exception {
        List<String> s = sentencias(seccion(leer(MIG), "-- 2) Migración"));
        for (String x : s) {
            if (x.contains("ADD COLUMN")) assertEquals(x.split("ADD COLUMN", -1).length, x.split("ADD COLUMN IF NOT EXISTS", -1).length, x);
            if (x.startsWith("CREATE TABLE")) assertTrue(x.startsWith("CREATE TABLE IF NOT EXISTS"), x);
            if (x.startsWith("UPDATE Dificultad_puntos d")) assertTrue(x.contains("JOIN Dificultad_puntos_antes_cal a"), x);
        }
        String copia = s.get(indice(s, "INSERT INTO Dificultad_puntos_antes_cal"));
        assertTrue(copia.endsWith("WHERE NOT EXISTS (SELECT 1 FROM Dificultad_puntos_antes_cal)"), copia);   // solo la primera vez
        assertTrue(indice(s, "INSERT INTO Dificultad_puntos_antes_cal") < indice(s, "ALTER TABLE Dificultad_puntos"));
    }

    @Test void lasCalibrablesEnSuV7TienenValorDelErpYLasCambiadasQuedanAMano() throws Exception {
        List<String> s = sentencias(leer(MIG));
        String upd = s.stream().filter(x -> x.startsWith("UPDATE Dificultad_puntos d") && x.contains("JOIN Valores_v7 v"))
                .findFirst().orElseThrow();
        assertTrue(upd.contains("d.PUNTOS_ERP = IF(a.PUNTOS = v.V7, a.PUNTOS, v.V7)"), upd);
        assertTrue(upd.contains("d.A_MANO = (a.PUNTOS <> v.V7)"), upd);
        Matcher m = Pattern.compile("d\\.CLAVE IN \\(([^)]*)\\)").matcher(upd);
        assertTrue(m.find());
        Set<String> claves = new TreeSet<>();
        for (String c : m.group(1).split(",")) claves.add(c.strip().replace("'", ""));
        Set<String> esperadas = new TreeSet<>(CalibracionDias.CALIBRABLES);
        esperadas.remove("puerto_carga");                                      // va aparte, a 1,2
        assertEquals(esperadas, claves);
        String v7 = s.get(indice(s, "INSERT INTO Valores_v7"));
        Matcher par = Pattern.compile("\\('([a-z_]+)', ([0-9.]+)\\)").matcher(v7);
        int n = 0;
        while (par.find()) {
            assertEquals(Valores.v7().de(par.group(1)), Double.parseDouble(par.group(2)), 1e-9, par.group(1));
            n++;
        }
        assertEquals(10, n);                                                   // batería y las 9 calibrables
    }

    @Test void elPuertoDeCargaPasaA12SoloSiSeguiaEnLaV7() throws Exception {
        String upd = sentencias(leer(MIG)).stream().filter(x -> x.contains("WHERE d.CLAVE = 'puerto_carga'")).findFirst().orElseThrow();
        assertTrue(upd.contains("d.PUNTOS = IF(a.PUNTOS = 1.5, 1.2, a.PUNTOS)"), upd);
        assertTrue(upd.contains("d.PUNTOS_ERP = 1.2"), upd);
        assertTrue(upd.contains("d.A_MANO = (a.PUNTOS <> 1.5)"), upd);
        String bd = String.join(";\n", sentencias(leer("crear_bd.sql")));
        assertTrue(bd.contains("('puerto_carga', 1.200)"), "crear_bd.sql: puerto de carga a 1,2");
    }

    @Test void lasColumnasNuevasSonLasDeCrearBd() throws Exception {
        String mig = String.join(";\n", sentencias(leer(MIG)));
        String bd = String.join(";\n", sentencias(leer("crear_bd.sql")));
        for (String col : List.of("MEDIDO DECIMAL(5,3) NULL", "MARGEN DECIMAL(5,1) NULL")) {
            assertTrue(mig.contains("ADD COLUMN IF NOT EXISTS " + col), col);
            assertTrue(bd.contains(col), "crear_bd.sql: " + col);
        }
    }

    @Test void laVueltaAtrasDevuelveTodoDeLaCopiaYQuitaLasColumnasAlFinal() throws Exception {
        List<String> s = sentencias(seccion(leer(VUELTA), "-- 2) Vuelta atrás"));
        int devuelve = indice(s, "UPDATE Dificultad_puntos d JOIN Dificultad_puntos_antes_cal a");
        for (String c : List.of("PUNTOS", "PUNTOS_ERP", "A_MANO", "MINUTOS", "CASOS", "CALCULADO_AT"))
            assertTrue(s.get(devuelve).contains("d." + c + " = a." + c), c);
        int marca = indice(s, "DELETE FROM Parametro WHERE CLAVE = 'CALIBRACION_MES'");
        int columnas = indice(s, "ALTER TABLE Dificultad_puntos DROP COLUMN IF EXISTS MEDIDO, DROP COLUMN IF EXISTS MARGEN");
        int renombra = indice(s, "RENAME TABLE Dificultad_puntos_antes_cal TO Dificultad_puntos_cal_devuelta");
        assertTrue(devuelve < marca && marca < columnas && columnas < renombra);
    }
}
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=MigracionCalibracionDiasTest`
Expected: FAIL con `NoSuchFileException: sql\migracion-calibracion-dias.sql`.

- [ ] **Step 3: Implementación**

`S/sql/migracion-calibracion-dias.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- migracion-calibracion-dias.sql — calibración de la tabla de puntos por «días mezclados» (spec
-- 2026-12-22-calibracion-dias-mezclados-design §6) sobre una base que YA TIENE LA 1.18.0 (carga por puntos).
-- Aditiva: dos columnas nuevas y una copia. Lanzarla ENTERA y en UNA sesión
-- (mariadb ... < sql/migracion-calibracion-dias.sql): usa una tabla temporal. Antes de arrancar el servidor nuevo.
-- 0) Valores v7 de referencia (temporal). 1) Vista previa: COPIAR SU SALIDA AL GUION. 2) Migración. 3) Comprobación.
-- Se puede relanzar mientras el servidor nuevo no haya calibrado: la copia Dificultad_puntos_antes_cal se llena solo la
-- primera vez y todas las decisiones salen de ella. Después de la primera calibración, NO: borraría la medida.
-- Vuelta atrás: sql/vuelta-atras-calibracion-dias.sql.
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
SET SESSION lock_wait_timeout = 10;

-- 0) Valores v7 de referencia (solo en esta sesión) ───────────────────────────
-- CLAVE copia la intercalación de Dificultad_puntos.CLAVE (si no, los JOIN dan ERROR 1267; ver migracion-carga-puntos.sql).
CREATE TEMPORARY TABLE Valores_v7 AS SELECT CLAVE, PUNTOS AS V7 FROM Dificultad_puntos WHERE 1 = 0;
ALTER TABLE Valores_v7 ADD PRIMARY KEY (CLAVE);
INSERT INTO Valores_v7 (CLAVE, V7) VALUES
    ('bateria', 1.000), ('chasis', 3.000), ('pantalla', 1.500), ('puerto_carga', 1.500), ('camara', 0.700),
    ('face_id', 1.000), ('digitalizador', 1.000), ('tapa', 1.000), ('otro', 0.750), ('pulido', 0.750);

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT d.CLAVE, d.PUNTOS, d.PUNTOS_ERP, d.A_MANO, v.V7, d.PUNTOS <> v.V7 AS DISTINTO_DE_V7
  FROM Dificultad_puntos d JOIN Valores_v7 v ON v.CLAVE = d.CLAVE ORDER BY d.CLAVE;
-- ↑ las calibrables con DISTINTO_DE_V7 1 quedarán «a mano»; puerto_carga en 1,5 pasa a 1,2 (si no, se queda y va a mano)
SELECT COUNT(*) AS copia_ya FROM information_schema.TABLES
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Dificultad_puntos_antes_cal';                 -- 0 la primera vez
SELECT COUNT(*) AS columnas_ya FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'Dificultad_puntos' AND COLUMN_NAME IN ('MEDIDO','MARGEN');   -- 0 la primera vez
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE = 'CALIBRACION_MES';                              -- vacío en producción

-- 2) Migración ────────────────────────────────────────────────────────────────
-- Copia de antes, una sola vez: la vuelta atrás y las decisiones de abajo salen de ella.
CREATE TABLE IF NOT EXISTS Dificultad_puntos_antes_cal AS
    SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS, CALCULADO_AT FROM Dificultad_puntos WHERE 1 = 0;
INSERT INTO Dificultad_puntos_antes_cal (CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS, CALCULADO_AT)
    SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS, CALCULADO_AT FROM Dificultad_puntos
     WHERE NOT EXISTS (SELECT 1 FROM Dificultad_puntos_antes_cal);

ALTER TABLE Dificultad_puntos ADD COLUMN IF NOT EXISTS MEDIDO DECIMAL(5,3) NULL AFTER CASOS,
                              ADD COLUMN IF NOT EXISTS MARGEN DECIMAL(5,1) NULL AFTER MEDIDO;

-- Puerto de carga (§6.3): en la v7 sin tocar (1,5) pasa a 1,2; si alguien lo cambió, se queda su valor y va «a mano».
UPDATE Dificultad_puntos d JOIN Dificultad_puntos_antes_cal a ON a.CLAVE = d.CLAVE
   SET d.PUNTOS = IF(a.PUNTOS = 1.5, 1.2, a.PUNTOS), d.PUNTOS_ERP = 1.2, d.A_MANO = (a.PUNTOS <> 1.5)
 WHERE d.CLAVE = 'puerto_carga';

-- Filas calibrables (§6.4): en su v7, valor del ERP = el vigente y sin marca; cambiadas a mano con la 1.18.0, «a mano»
-- (para que la calibración no las pise), con la v7 como valor del ERP hasta la primera calibración.
UPDATE Dificultad_puntos d JOIN Dificultad_puntos_antes_cal a ON a.CLAVE = d.CLAVE JOIN Valores_v7 v ON v.CLAVE = d.CLAVE
   SET d.PUNTOS = a.PUNTOS, d.PUNTOS_ERP = IF(a.PUNTOS = v.V7, a.PUNTOS, v.V7), d.A_MANO = (a.PUNTOS <> v.V7)
 WHERE d.CLAVE IN ('chasis','pantalla','tapa','camara','face_id','digitalizador','otro','pulido');

-- Lo que dejó la calibración por tiempo (apagada el 22/12) se quita de la batería y las calibrables: lo llena la primera
-- calibración. Glass, marco y láser conservan su CALCULADO_AT (lo pone la igualación).
UPDATE Dificultad_puntos SET MINUTOS = NULL, CASOS = NULL, CALCULADO_AT = NULL, MEDIDO = NULL, MARGEN = NULL
 WHERE CLAVE IN ('bateria','chasis','pantalla','tapa','camara','puerto_carga','face_id','digitalizador','otro','pulido');

-- 3) Comprobación (solo lee) ─────────────────────────────────────────────────
SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MEDIDO, MARGEN, MINUTOS, CASOS, CALCULADO_AT FROM Dificultad_puntos ORDER BY CLAVE;
SELECT COUNT(*) AS filas_copiadas FROM Dificultad_puntos_antes_cal;                              -- 21
```

`S/sql/vuelta-atras-calibracion-dias.sql`:

```sql
-- ══════════════════════════════════════════════════════════════════════════════
-- vuelta-atras-calibracion-dias.sql — deja Dificultad_puntos como antes de migracion-calibracion-dias.sql. Lanzarla ENTERA,
-- con el servidor nuevo ya PARADO y antes de arrancar el anterior (si no, la tarea de cada hora vuelve a calibrar).
-- Sin la copia Dificultad_puntos_antes_cal SE PARA en la primera sentencia sin tocar nada.
-- Partes: 1) Vista previa. 2) Vuelta atrás. 3) Comprobación.
-- Devuelve de la copia PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS y CALCULADO_AT de TODAS las filas (también glass, marco,
-- láser y las reglas): lo cambiado desde el despliegue se pierde (la vista previa lo enseña). Borra la marca
-- CALIBRACION_MES, quita MEDIDO y MARGEN y renombra la copia a Dificultad_puntos_cal_devuelta (así se puede volver a migrar).
-- ══════════════════════════════════════════════════════════════════════════════
USE gestion_reparaciones;
SET SESSION lock_wait_timeout = 10;

-- 1) Vista previa (no cambia nada) ────────────────────────────────────────────
SELECT COUNT(*) AS GUARDADOS FROM Dificultad_puntos_antes_cal;                 -- si no existe: ERROR y se para aquí
SELECT d.CLAVE, d.PUNTOS AS AHORA, a.PUNTOS AS ANTES, d.A_MANO AS A_MANO_AHORA, a.A_MANO AS A_MANO_ANTES
  FROM Dificultad_puntos d JOIN Dificultad_puntos_antes_cal a ON a.CLAVE = d.CLAVE
 WHERE d.PUNTOS <> a.PUNTOS OR d.A_MANO <> a.A_MANO ORDER BY d.CLAVE;            -- lo que se devuelve
SELECT CLAVE, VALOR FROM Parametro WHERE CLAVE = 'CALIBRACION_MES';

-- 2) Vuelta atrás ─────────────────────────────────────────────────────────────
UPDATE Dificultad_puntos d JOIN Dificultad_puntos_antes_cal a ON a.CLAVE = d.CLAVE
   SET d.PUNTOS = a.PUNTOS, d.PUNTOS_ERP = a.PUNTOS_ERP, d.A_MANO = a.A_MANO, d.MINUTOS = a.MINUTOS, d.CASOS = a.CASOS,
       d.CALCULADO_AT = a.CALCULADO_AT;
DELETE FROM Parametro WHERE CLAVE = 'CALIBRACION_MES';
-- Si el servidor nuevo ya igualó un mes nuevo, su fila de Igualacion_glass se queda: la 1.18.0 no vuelve a igualar ese mes
-- y glass, marco y láser quedan con los valores de la copia hasta el mes siguiente.
ALTER TABLE Dificultad_puntos DROP COLUMN IF EXISTS MEDIDO, DROP COLUMN IF EXISTS MARGEN;
RENAME TABLE Dificultad_puntos_antes_cal TO Dificultad_puntos_cal_devuelta;

-- 3) Comprobación (solo lee) ─────────────────────────────────────────────────
SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS FROM Dificultad_puntos ORDER BY CLAVE;
```

En `S/sql/crear_bd.sql`:

1. Dentro de `CREATE TABLE Dificultad_puntos`, detrás de `    CASOS        INT          NULL,`, añadir:

```sql
    MEDIDO       DECIMAL(5,3) NULL,
    MARGEN       DECIMAL(5,1) NULL,
```

2. En el `INSERT INTO Dificultad_puntos`, cambiar `('puerto_carga',         1.500),` por `('puerto_carga',         1.200),`.

`Valores.v7()` **no cambia**: es la v7 de referencia (1,5), y la usan el recorte y las pruebas.

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest='MigracionCalibracionDiasTest,MigracionCargaPuntosTest'`
Expected: sin salida, código 0.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add sql/migracion-calibracion-dias.sql sql/vuelta-atras-calibracion-dias.sql sql/crear_bd.sql src/test/java/com/reparaciones/servidor/rendimiento/MigracionCalibracionDiasTest.java && git commit -m "feat(rendimiento): migracion de la calibracion por dias (MEDIDO, MARGEN, puerto de carga a 1,2, calibrables cambiadas a mano) y su vuelta atras"
```

---

### Task 8: `DificultadPuntosDAO` — medida, margen y valor del ERP

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/dao/DificultadPuntosDAO.java`
- Test: `S/src/test/java/com/reparaciones/servidor/dao/DificultadPuntosDAOTest.java`

**Interfaces:**
- Produces (las Tasks 9 y 10 lo usan):
  - `record FilaPuntos(String clave, double puntos, Double puntosErp, boolean aMano, Double minutos, Integer casos, LocalDateTime calculadoAt, Double medido, Double margen)`. Lleva además un constructor de 7 argumentos (`medido` y `margen` null), para no tocar las pruebas que ya lo usan.
  - `public void guardarMedida(String clave, Double medido, Double margen, Double minutos, int casos)`.
  - `public void guardarErp(String clave, double puntos)`.
  - El `guardarErp(String, double, double, int)` de antes se queda hasta la Task 9, que lo borra.

- [ ] **Step 1: Añadir los tests que fallan** (en `DificultadPuntosDAOTest`; añadir `import static org.junit.jupiter.api.Assertions.assertTrue;`)

```java
    @Test void laCalibracionGuardaLaMedidaSinTocarLosPuntos() {
        dao.guardarMedida("chasis", 3.26, 7.2, 66.6, 896);
        verify(jdbc).update(argThat((String q) -> q.contains("MEDIDO = ?, MARGEN = ?, MINUTOS = ?, CASOS = ?, CALCULADO_AT = NOW()")
                && !q.contains("PUNTOS")), eq(3.26), eq(7.2), eq(66.6), eq(896), eq("chasis"));
    }

    @Test void laMedidaDePocosCasosGuardaNulos() {
        dao.guardarMedida("pantalla", null, null, null, 12);
        verify(jdbc).update(contains("MEDIDO = ?"), isNull(), isNull(), isNull(), eq(12), eq("pantalla"));
    }

    @Test void elValorDelErpNoPisaLoPuestoAManoNiTocaLaMedida() {
        dao.guardarErp("chasis", 3.3);
        verify(jdbc).update(argThat((String q) -> q.contains("PUNTOS_ERP = ?") && q.contains("PUNTOS = IF(A_MANO, PUNTOS, ?)")
                && !q.contains("CALCULADO_AT") && !q.contains("MINUTOS")), eq(3.3), eq(3.3), eq("chasis"));
    }

    @SuppressWarnings("unchecked")
    @Test void laFilaTraeElMedidoYElMargen() throws Exception {
        dao.getFilas();
        ArgumentCaptor<String> sql = ArgumentCaptor.forClass(String.class);
        ArgumentCaptor<RowMapper<DificultadPuntosDAO.FilaPuntos>> mapper = ArgumentCaptor.forClass(RowMapper.class);
        verify(jdbc).query(sql.capture(), mapper.capture());
        assertTrue(sql.getValue().contains("MEDIDO, MARGEN"), sql.getValue());
        ResultSet rs = mock(ResultSet.class);
        when(rs.getString("CLAVE")).thenReturn("chasis");
        when(rs.getObject("MEDIDO")).thenReturn(new java.math.BigDecimal("3.260"));
        when(rs.getDouble("MEDIDO")).thenReturn(3.26);
        when(rs.getObject("MARGEN")).thenReturn(new java.math.BigDecimal("7.2"));
        when(rs.getDouble("MARGEN")).thenReturn(7.2);
        var f = mapper.getValue().mapRow(rs, 0);
        assertEquals(3.26, f.medido());
        assertEquals(7.2, f.margen());
    }
```

Cambiar también el test `elCalculoDelErpNoPisaLoPuestoAMano` (usa la firma de 4 argumentos) por nada: lo sustituye `elValorDelErpNoPisaLoPuestoAManoNiTocaLaMedida`. Hay que borrarlo.

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=DificultadPuntosDAOTest`
Expected: `COMPILATION ERROR … cannot find symbol … guardarMedida`.

- [ ] **Step 3: Implementación**

1. Sustituir el record `FilaPuntos` y `getFilas()` por:

```java
    /** Una fila de la tabla (spec 2026-12-17-carga-por-puntos §10; 2026-12-22-calibracion-dias-mezclados §4). puntos = el
     *  vigente; puntosErp = el último cálculo del ERP (null si la clave no la calcula el ERP o aún no se calculó); aMano = lo puso
     *  una persona y el ERP no lo toca; minutos, casos, medido y margen = la última medida de la calibración (null si no hay).
     *  calculadoAt en hora de Madrid (la base va en UTC: sin pasarla, el día 1 entre las 00:00 y la 01:00 contaría como el mes
     *  anterior). */
    public record FilaPuntos(String clave, double puntos, Double puntosErp, boolean aMano, Double minutos, Integer casos,
                             java.time.LocalDateTime calculadoAt, Double medido, Double margen) {
        public FilaPuntos(String clave, double puntos, Double puntosErp, boolean aMano, Double minutos, Integer casos,
                          java.time.LocalDateTime calculadoAt) {
            this(clave, puntos, puntosErp, aMano, minutos, casos, calculadoAt, null, null);
        }
    }

    public List<FilaPuntos> getFilas() {
        return jdbc.query("SELECT CLAVE, PUNTOS, PUNTOS_ERP, A_MANO, MINUTOS, CASOS, CALCULADO_AT, MEDIDO, MARGEN"
                        + " FROM Dificultad_puntos ORDER BY CLAVE",
                (rs, i) -> {
                    java.sql.Timestamp ts = rs.getTimestamp("CALCULADO_AT");
                    return new FilaPuntos(rs.getString("CLAVE"), rs.getDouble("PUNTOS"),
                            rs.getObject("PUNTOS_ERP") == null ? null : rs.getDouble("PUNTOS_ERP"),
                            rs.getBoolean("A_MANO"),
                            rs.getObject("MINUTOS") == null ? null : rs.getDouble("MINUTOS"),
                            rs.getObject("CASOS") == null ? null : rs.getInt("CASOS"),
                            ts == null ? null : Jornada.aMadrid(ts).toLocalDateTime(),
                            rs.getObject("MEDIDO") == null ? null : rs.getDouble("MEDIDO"),
                            rs.getObject("MARGEN") == null ? null : rs.getDouble("MARGEN"));
                });
    }
```

2. Detrás del `guardarErp` de 4 argumentos (se queda hasta la Task 9), añadir:

```java
    /** La medida de la calibración por días mezclados (spec 2026-12-22-calibracion-dias-mezclados §4): se guarda siempre,
     *  aunque no se aplique. No toca PUNTOS ni PUNTOS_ERP. */
    public void guardarMedida(String clave, Double medido, Double margen, Double minutos, int casos) {
        jdbc.update("UPDATE Dificultad_puntos SET MEDIDO = ?, MARGEN = ?, MINUTOS = ?, CASOS = ?, CALCULADO_AT = NOW()"
                + " WHERE CLAVE = ?", medido, margen, minutos, casos, clave);
    }

    /** Valor del ERP de una fila calibrada (§4): pasa a vigente si nadie lo fijó a mano. La medida la guarda guardarMedida. */
    public void guardarErp(String clave, double puntos) {
        jdbc.update("UPDATE Dificultad_puntos SET PUNTOS_ERP = ?, PUNTOS = IF(A_MANO, PUNTOS, ?) WHERE CLAVE = ?",
                puntos, puntos, clave);
    }
```

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest='DificultadPuntosDAOTest,Rendimiento*Test,IgualacionGlassTest'`
Expected: sin salida, código 0.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/dao/DificultadPuntosDAO.java src/test/java/com/reparaciones/servidor/dao/DificultadPuntosDAOTest.java && git commit -m "feat(rendimiento): el DAO de puntos guarda la medida (MEDIDO, MARGEN, minutos y casos) aparte del valor del ERP"
```

---

### Task 9: `RendimientoService.calibrar`, orden de la tarea de cada hora y `calculaElErp`

**Files:**
- Modify:
  - `S/src/main/java/com/reparaciones/servidor/rendimiento/RendimientoService.java`: `calibrar`, `detalleCalibracion`, `calibradoEsteMes` y `tareaHoraria`;
  - `S/src/main/java/com/reparaciones/servidor/rendimiento/IgualacionGlass.java`: `calculaElErp`;
  - `S/src/main/java/com/reparaciones/servidor/rendimiento/RendimientoDAO.java`: Javadoc de `calibracionIntentada` y `apuntarCalibracion`;
  - `S/src/main/java/com/reparaciones/servidor/dao/DificultadPuntosDAO.java`: borrar el `guardarErp` de 4 argumentos;
  - `S/src/main/java/com/reparaciones/servidor/service/ValoresDificultadService.java`: comentario.
- Test:
  - `S/src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java`;
  - `S/src/test/java/com/reparaciones/servidor/rendimiento/RendimientoCambiosTest.java`;
  - `S/src/test/java/com/reparaciones/servidor/rendimiento/IgualacionGlassTest.java`;
  - `S/src/test/java/com/reparaciones/servidor/controller/DificultadControllerTest.java`.

**Interfaces:**
- Consumes:
  - `CalibracionDias.medir/decidir/CALIBRABLES/Resultado/Accion/Medida` (Tasks 3 a 5);
  - `DificultadPuntosDAO.guardarMedida/guardarErp(String,double)` (Task 8);
  - `RendimientoDAO.calibracionIntentada/apuntarCalibracion`, que ya existen.
- Produces:
  - `public CalibracionDias.Resultado calibrar(YearMonth mes)`;
  - `static String detalleCalibracion(CalibracionDias.Resultado r, Map<String, CalibracionDias.Accion> acciones, List<DificultadPuntosDAO.FilaPuntos> antes)`;
  - `Set<Integer> tallerConInactivos()`;
  - `IgualacionGlass.calculaElErp(clave)` = `CLAVES ∪ CalibracionDias.CALIBRABLES`.

- [ ] **Step 1: Cambiar los tests**

En `RendimientoServiceTest`:

1. En `montar()`, detrás de `when(dao.hayIgualacion(any())).thenReturn(true);`, añadir:

```java
        when(dao.calibracionIntentada(any())).thenReturn(true);      // por defecto, el mes ya está calibrado
```

2. Sustituir `laTareaNoCalibraNiTocaLosPuntosDeLasQueSeMedianPorTiempo` por:

```java
    @Test void conLaCalibracionDelMesHechaLaTareaSoloIgualaGlassMarcoYLaser() {
        when(dao.hayNiveles(DIC)).thenReturn(false);
        when(dao.hayIgualacion(DIC)).thenReturn(false, true);
        when(dao.estimacionCalculadaEl()).thenReturn(HOY);
        treintaDiasDeReparacionYDeGlass();
        s.tareaHoraria();
        s.tareaHoraria();
        verify(puntosDao, never()).guardarErp(any(), anyDouble());
        verify(puntosDao, never()).guardarMedida(any(), any(), any(), any(), anyInt());
        verify(puntosDao, never()).guardarIgualado(argThat(c -> !IgualacionGlass.CLAVES.contains(c)), anyDouble());
        verify(puntosDao, never()).actualizar(any(), anyDouble());
        verify(puntosDao, never()).fijarAMano(any(), anyDouble());
        verify(puntosDao, never()).quitarAMano(any());
        verify(logDao, never()).insertarIntento(any(), eq("CALIBRACION_PUNTOS"), any());
        verify(dao, never()).apuntarCalibracion(any());
        verify(puntosDao).guardarIgualado(eq("glass"), anyDouble());
    }
```

3. En `sinIgualacionPendienteLaTareaNoEscribeEnLaTabla`:
   - cambiar `verify(puntosDao, never()).guardarErp(any(), anyDouble(), anyDouble(), anyInt());` por `verify(puntosDao, never()).guardarErp(any(), anyDouble());`;
   - cambiar el comentario de la primera línea por `// con la calibración y la igualación del mes hechas, nada que escribir`.

4. Sustituir `elDetalleDeLaCalibracionSoloListaLoQueCambia` por:

```java
    @Test void elDetalleDeLaCalibracionDiceDiasBateriaYQueHaceConCadaFila() {
        var medidas = new LinkedHashMap<String, CalibracionDias.Medida>();
        medidas.put("bateria", new CalibracionDias.Medida("bateria", 3175, 20.5, null, null));
        medidas.put("chasis", new CalibracionDias.Medida("chasis", 896, 66.6, 3.26, 7.2));
        medidas.put("pantalla", new CalibracionDias.Medida("pantalla", 258, 25.6, 1.25, 35.0));
        medidas.put("otro", new CalibracionDias.Medida("otro", 293, 16.8, 0.82, 9.0));
        var r = new CalibracionDias.Resultado(320, 288, 20.5, medidas, null, 12);
        var acciones = new LinkedHashMap<String, CalibracionDias.Accion>();
        acciones.put("chasis", CalibracionDias.Accion.APLICAR);
        acciones.put("pantalla", CalibracionDias.Accion.MARGEN);
        acciones.put("otro", CalibracionDias.Accion.IGUAL);
        var antes = List.of(new DificultadPuntosDAO.FilaPuntos("chasis", 3.0, 3.0, false, null, null, null));
        assertEquals("Calibración por días mezclados: 288 días, batería 20,5 min. chasis 3,0 → 3,26; pantalla: margen; otro: igual",
                RendimientoService.detalleCalibracion(r, acciones, antes));
        var sin = new CalibracionDias.Resultado(150, 135, null, Map.of(), "pocos días (135; hacen falta 200)", 0);
        assertEquals("Calibración por días mezclados: pocos días (135; hacen falta 200). Se quedan los valores de antes",
                RendimientoService.detalleCalibracion(sin, Map.of(), antes));
    }
```

5. Borrar `calibradoEsteMesSoloMiraLasMedibles`.

6. Cambiar el separador `// ── Igualación: una vez al mes, sin esperar a ninguna calibración ──` por `// ── Igualación: una vez al mes, detrás de la calibración ──`.

7. En `laIgualacionSeHaceUnaVezAlMesSinEsperarANingunaCalibracion`:
   - renombrarlo a `conElMesCalibradoLaIgualacionSeHaceUnaVez`;
   - borrar su última línea, `verify(dao, never()).calibracionIntentada(any());`.

8. Añadir, al final de la clase (antes de la última `}`):

```java
    // ── Calibración por días mezclados (spec 2026-12-22-calibracion-dias-mezclados §3, §4 y §7) ──

    /** 106 días laborables (06/07 a 30/11) de tres técnicos del Taller (el 4 está inactivo: solo sale en papeles) con batería
     *  20 min, chasis 66 y otro 18; y uno de Apoyo (el 2) con un chasis al día, que no debe entrar. */
    private void diasExactosDelTaller() {
        when(tecnicoDao.getAllActivos()).thenReturn(List.of(new Tecnico(1, "Técnico A", true, false),
                new Tecnico(2, "Técnico B", true, false), new Tecnico(3, "Técnico C", true, false)));
        when(dao.papeles()).thenReturn(Map.of(1, "TALLER", 2, "APOYO", 3, "TALLER", 4, "TALLER"));
        int[][] semana = {{6, 5, 5}, {15, 2, 6}, {6, 3, 9}, {12, 2, 6}, {9, 0, 10}};   // de lunes a viernes: 540, 540, 480, 480, 360 min
        String[] piezas = {"bati13", "chai13", "otroi13"};
        List<RendimientoDAO.Fila> filas = new ArrayList<>();
        long imei = 350000000000000L;
        int n = 0;
        for (LocalDate d = LocalDate.of(2026, 7, 6); !d.isAfter(LocalDate.of(2026, 11, 30)); d = d.plusDays(1)) {
            int dia = d.getDayOfWeek().getValue();
            if (dia > 5) continue;
            for (int tec : new int[]{1, 3, 4})
                for (int p = 0; p < 3; p++)
                    for (int u = 0; u < semana[dia - 1][p]; u++)
                        filas.add(new RendimientoDAO.Fila(new FilaTrabajo("R" + ++n, tec, Long.toString(++imei), d.atTime(10, 0),
                                piezas[p], p == 2 ? "cambio altavoz" : null), false));
            filas.add(new RendimientoDAO.Fila(new FilaTrabajo("R" + ++n, 2, Long.toString(++imei), d.atTime(10, 0), "chai13", null), false));
        }
        when(dao.filas(any(), any())).thenReturn(filas);
    }

    @Test void calibrarMideConLosDiasDelTallerYAplicaLoQueToca() {
        diasExactosDelTaller();
        when(puntosDao.getFilas()).thenReturn(List.of(
                new DificultadPuntosDAO.FilaPuntos("bateria", 1.0, null, false, null, null, null),
                new DificultadPuntosDAO.FilaPuntos("chasis", 3.0, 3.0, false, null, null, null),
                new DificultadPuntosDAO.FilaPuntos("pantalla", 1.5, 1.5, false, null, null, null),
                new DificultadPuntosDAO.FilaPuntos("otro", 0.8, 0.75, true, null, null, null)));
        var r = s.calibrar(DIC);
        assertEquals(318, r.diasAntesDelRecorte());          // 106 días × los 3 del Taller (el inactivo también; Apoyo no)
        assertEquals(288, r.dias());                         // sin el 5 % de cada lado
        verify(puntosDao).guardarMedida("bateria", null, null, 20.0, 2727);
        verify(puntosDao).guardarMedida("chasis", 3.3, 0.0, 66.0, 696);
        verify(puntosDao).guardarMedida("pantalla", null, null, null, 0);
        verify(puntosDao).guardarMedida("otro", 0.9, 0.0, 18.0, 2058);
        verify(puntosDao).guardarErp("chasis", 3.3);        // pasa el margen y se mueve 0,3
        verify(puntosDao).guardarErp("otro", 0.9);          // a mano: solo el valor del ERP (no pisa lo puesto)
        verify(puntosDao, never()).guardarErp(eq("pantalla"), anyDouble());
        verify(puntosDao, never()).guardarErp(eq("bateria"), anyDouble());
        verify(logDao).insertarIntento("ERP", "CALIBRACION_PUNTOS",
                "Calibración por días mezclados: 288 días, batería 20,0 min. chasis 3,0 → 3,3; pantalla: pocas; otro: a mano");
        verifyNoInteractions(estadisticas);                  // el aviso y el rehacer los hace la tarea de cada hora
        verify(dao, never()).guardarNiveles(any(), any(), any());
    }

    @Test void elDiaUnoCalibraAntesDeIgualarYDespuesRehaceElMes() {
        mesYaHecho();
        when(dao.calibracionIntentada(DIC)).thenReturn(false);
        when(dao.hayIgualacion(DIC)).thenReturn(false);
        s.tareaHoraria();
        var orden = inOrder(logDao, dao, estadisticas);
        orden.verify(logDao).insertarIntento(eq("ERP"), eq("CALIBRACION_PUNTOS"), contains("pocos días (0; hacen falta 200)"));
        orden.verify(dao).apuntarCalibracion(DIC);
        orden.verify(dao).guardarIgualacion(eq(DIC), any());
        orden.verify(estadisticas).invalidar();
        orden.verify(dao).guardarNiveles(eq(DIC), any(), anyMap());
    }

    @Test void laCalibracionSeHaceUnaVezAlMes() {
        mesYaHecho();
        when(dao.calibracionIntentada(DIC)).thenReturn(false, true);
        s.tareaHoraria();
        s.tareaHoraria();
        s.tareaHoraria();
        verify(dao, times(1)).apuntarCalibracion(DIC);
        verify(logDao, times(1)).insertarIntento(eq("ERP"), eq("CALIBRACION_PUNTOS"), anyString());
        verify(dao, times(1)).guardarNiveles(eq(DIC), any(), anyMap());      // solo tras la calibración
    }

    @Test void siLaCalibracionFallaSeReintentaALaHoraSiguienteYLaIgualacionEspera() {
        mesYaHecho();
        when(dao.calibracionIntentada(DIC)).thenReturn(false);
        when(dao.hayIgualacion(DIC)).thenReturn(false);
        when(puntosDao.getFilas()).thenThrow(new RuntimeException("sin base"));
        s.tareaHoraria();
        s.tareaHoraria();
        verify(dao, never()).apuntarCalibracion(any());
        verify(dao, never()).hayIgualacion(any());             // la igualación espera a la tabla calibrada
        verify(dao, times(2)).calibracionIntentada(DIC);
        verify(estadisticas, times(2)).invalidar();            // pudo escribir a medias: la foto se avisa
        verify(dao, times(2)).guardarNiveles(eq(DIC), any(), anyMap());
    }
```

En `RendimientoCambiosTest`:

1. En `montar()`, añadir `fila("abrir", 0.375, null, false)` a la lista de `getFilas()`:

```java
        when(puntosDao.getFilas()).thenReturn(List.of(fila("pantalla", 1.5, 1.5, false), fila("marco", 0.75, 0.679, true),
                fila("glass", 0.625, null, false), fila("comb_segunda", 0.5, null, false), fila("abrir", 0.375, null, false)));
```

2. En `siCambiarPuntosFallaAMediasLaFotoSeAvisaYElMesQuedaPorRehacer`, junto a `when(dao.hayIgualacion(DIC)).thenReturn(true);`, añadir `when(dao.calibracionIntentada(DIC)).thenReturn(true);`.

3. Sustituir `loQueNoCalculaElErpSeCambiaSinMarcaYNoSePuedeDevolverAlErp` por:

```java
    @Test void loQueNoCalculaElErpSeCambiaSinMarcaYNoSePuedeDevolverAlErp() {
        // abrir, cerrar, batería, revisión y las reglas: solo a mano (ni calibración ni igualación)
        s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("comb_segunda", 0.6),
                new VistasRendimiento.CambioValor("abrir", 0.4)), 7);
        verify(puntosDao).actualizar("comb_segunda", 0.6);
        verify(puntosDao).actualizar("abrir", 0.4);
        verify(puntosDao, never()).fijarAMano(any(), anyDouble());
        verify(logDao).insertar(7, "PUNTOS_FILA", "comb_segunda: 0,5 -> 0,6, abrir: 0,375 -> 0,4");
        for (String clave : List.of("comb_segunda", "abrir")) {
            var e = assertThrows(ResponseStatusException.class,
                    () -> s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor(clave, null)), 7));
            assertEquals(422, e.getStatusCode().value());
            assertTrue(e.getReason().contains("solo se cambia a mano"), e.getReason());
        }
    }

    @Test void unaFilaCalibrableCambiadaQuedaAManoParaQueLaCalibracionNoLaPise() {
        s.cambiarPuntos(List.of(new VistasRendimiento.CambioValor("pantalla", 1.6)), 7);
        verify(puntosDao).fijarAMano("pantalla", 1.6);
        verify(puntosDao, never()).actualizar(any(), anyDouble());
        verify(logDao).insertar(7, "PUNTOS_FILA", "pantalla: 1,5 -> 1,6 (a mano)");
    }
```

En `IgualacionGlassTest`, sustituir `elErpSoloCalculaLasTresIgualadas` por:

```java
    @Test void elErpCalculaLasIgualadasYLasCalibrables() {
        for (String c : IgualacionGlass.CLAVES) assertTrue(IgualacionGlass.calculaElErp(c), c);
        for (String c : CalibracionDias.CALIBRABLES) assertTrue(IgualacionGlass.calculaElErp(c), c);
        for (String c : List.of("bateria", "abrir", "cerrar", "revision", "comb_segunda", "union_dias"))
            assertFalse(IgualacionGlass.calculaElErp(c), c);
    }
```

En `DificultadControllerTest.putActualizaYLogueaSoloLosCambios`:
- cambiar `when(dao.actualizar("chasis", 3.0)).thenReturn(1);` por `when(dao.fijarAMano("chasis", 3.0)).thenReturn(1);`;
- sustituir las líneas `verify(dao, never()).fijarAMano(anyString(), anyDouble());   // chasis ya no lo calcula el ERP: sin marca` y `verify(dao).actualizar("chasis", 3.0);` por:

```java
        verify(dao, never()).actualizar(anyString(), anyDouble());
        verify(dao).fijarAMano("chasis", 3.0);   // chasis lo calibra el ERP: queda a mano para que la calibración no lo pise
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest='RendimientoServiceTest,RendimientoCambiosTest,IgualacionGlassTest,DificultadControllerTest'`
Expected: `COMPILATION ERROR`. No existen `calibrar(YearMonth)` ni el `detalleCalibracion` nuevo.

- [ ] **Step 3: Implementación**

En `RendimientoService.java`:

1. Sustituir el bloque entero del Javadoc `/** Calibración del día 1 (spec §10.1)…` hasta el final de `calibradoEsteMes()` (es decir, `calibrar()`, `detalleCalibracion(...)` y `calibradoEsteMes()`) por:

```java
    /** Calibración del mes por días mezclados (spec 2026-12-22-calibracion-dias-mezclados §3-§4): días de los técnicos del
     *  grupo Taller, activos o no, en la ventana del nivel (6 meses, desde el suelo). Guarda la medida de la batería (sin
     *  cambiar su valor) y de cada fila calibrable, y el valor del ERP de las que se aplican o están a mano (§4). Con pocos días
     *  o pocas baterías no escribe nada. Va siempre al Log. No toca el cerrojo de rehacerMes: el rehacer va después. */
    public CalibracionDias.Resultado calibrar(YearMonth mes) {
        LocalDate desde = Niveles.desde(mes), hasta = Niveles.hasta(mes);
        Valores v = valores();
        Jornadas.Horarios h = horarios();
        Set<LocalDate> fest = calendario.festivos();
        List<Evento> ev = hasta.isBefore(desde) ? List.of() : datos(desde.minusDays(v.unionDias()), hasta, v, h, fest).eventos();
        List<DificultadPuntosDAO.FilaPuntos> antes = puntosDao.getFilas();
        Map<String, DificultadPuntosDAO.FilaPuntos> filas = new HashMap<>();
        for (DificultadPuntosDAO.FilaPuntos f : antes) filas.put(f.clave(), f);
        DificultadPuntosDAO.FilaPuntos bat = filas.get("bateria");
        CalibracionDias.Resultado r = CalibracionDias.medir(ev, h, fest, tallerConInactivos(), ausencias(desde, hasta), desde,
                hasta, mes, bat == null ? 1.0 : bat.puntos());
        Map<String, CalibracionDias.Accion> acciones = new LinkedHashMap<>();
        if (r.calibra()) {
            CalibracionDias.Medida mb = r.medidas().get("bateria");
            if (bat != null) puntosDao.guardarMedida("bateria", null, null, mb.minutos(), mb.casos());
            for (String clave : CalibracionDias.CALIBRABLES) {
                DificultadPuntosDAO.FilaPuntos f = filas.get(clave);
                CalibracionDias.Medida m = r.medidas().get(clave);
                if (f == null || m == null) continue;
                puntosDao.guardarMedida(clave, m.medido(), m.margen(), m.minutos(), m.casos());
                CalibracionDias.Accion a = CalibracionDias.decidir(m, f.aMano(), f.puntosErp() == null ? f.puntos() : f.puntosErp());
                acciones.put(clave, a);
                if (a == CalibracionDias.Accion.APLICAR || a == CalibracionDias.Accion.A_MANO) puntosDao.guardarErp(clave, m.medido());
            }
        }
        logDao.insertarIntento(ACTOR, "CALIBRACION_PUNTOS", detalleCalibracion(r, acciones, antes));
        return r;
    }

    /** Qué hizo la calibración (§4): días usados, minutos de una batería y, de cada fila, el antes y el después si cambia o
     *  por qué no (pocas, margen, a mano, igual). Sin calibrar, el motivo. */
    static String detalleCalibracion(CalibracionDias.Resultado r, Map<String, CalibracionDias.Accion> acciones,
                                     List<DificultadPuntosDAO.FilaPuntos> antes) {
        if (!r.calibra()) return "Calibración por días mezclados: " + r.motivo() + ". Se quedan los valores de antes";
        Map<String, DificultadPuntosDAO.FilaPuntos> previas = new HashMap<>();
        for (DificultadPuntosDAO.FilaPuntos f : antes) previas.put(f.clave(), f);
        List<String> partes = new ArrayList<>();
        acciones.forEach((clave, a) -> partes.add(switch (a) {
            case APLICAR -> clave + " " + Formato.num(previas.get(clave).puntos()) + " → " + Formato.num(r.medidas().get(clave).medido());
            case POCAS -> clave + ": pocas";
            case MARGEN -> clave + ": margen";
            case A_MANO -> clave + ": a mano";
            case IGUAL -> clave + ": igual";
        }));
        return String.format(new Locale("es"), "Calibración por días mezclados: %d días, batería %.1f min. ", r.dias(),
                r.minutosBateria()) + (partes.isEmpty() ? "Sin filas que calibrar" : String.join("; ", partes));
    }

    /** Técnicos del grupo Taller, activos o no (§3.1): uno que se fue sigue aportando sus días a la calibración. */
    Set<Integer> tallerConInactivos() {
        return dao.papeles().entrySet().stream().filter(e -> Papel.de(e.getValue()).cuentaEnEquipo()).map(Map.Entry::getKey)
                .collect(Collectors.toSet());
    }
```

2. Sustituir el Javadoc y el cuerpo de `tareaHoraria()` por:

```java
    /** Cada hora (TareaRendimiento), en este orden (spec 2026-12-22-calibracion-dias-mezclados §7): calibración (una vez al
     *  mes: Parametro CALIBRACION_MES, que se apunta al terminar), igualación de glass (una vez al mes y solo con el mes ya
     *  calibrado, para medir con la tabla nueva), aviso a la foto de las estadísticas y rehacer el mes si la tabla pudo cambiar,
     *  y estimación del día si falta. También rehace el mes si no hay niveles o quedó por rehacer ({@link #apuntarRehacer()}).
     *  Si la calibración falla, ni se apunta ni se iguala: las dos se reintentan en una hora. Nunca lanza. */
    public void tareaHoraria() {
        YearMonth mes = YearMonth.from(hoy());
        boolean hayNiveles;
        try {
            hayNiveles = dao.hayNiveles(mes);
        } catch (RuntimeException e) {
            log.warn("Rendimiento: no se pudo leer si hay niveles del mes; se reintenta en una hora", e);
            return;
        }
        boolean cambioTabla = false, calibrado = false;
        try {
            calibrado = dao.calibracionIntentada(mes);
            if (!calibrado) {
                cambioTabla = true;                 // pase lo que pase, puede haber escrito algo (autocommit)
                calibrar(mes);
                dao.apuntarCalibracion(mes);
                calibrado = true;
            }
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la calibración falló; se reintenta en una hora", e);
        }
        if (calibrado) {
            try {
                if (!dao.hayIgualacion(mes)) {
                    cambioTabla = true;
                    igualarGlass(mes);
                }
            } catch (RuntimeException e) {
                log.warn("Rendimiento: la igualación de glass falló; se reintenta en una hora", e);
            }
        }
        if (cambioTabla) estadisticas.invalidar();   // ya escrito (o a medias): la foto nueva verá lo que haya
        boolean pendiente = rehacerPendiente.getAndSet(false);
        if (!hayNiveles || cambioTabla || pendiente) {
            try {
                rehacerMes(mes);   // si falla, vuelve a quedar por rehacer
            } catch (RuntimeException e) {
                log.warn("Rendimiento: el nivel del mes falló; se reintenta en una hora", e);
            }
        }
        try {
            LocalDate ultima = dao.estimacionCalculadaEl();
            if (ultima == null || ultima.isBefore(hoy())) recalcularEstimacion();
        } catch (RuntimeException e) {
            log.warn("Rendimiento: la estimación falló; se reintenta en una hora", e);
        }
    }
```

3. El Javadoc de `equipo()` se queda («Técnicos activos del grupo Taller…»): la igualación sigue con los activos.

En `IgualacionGlass.java`, sustituir `calculaElErp` y su Javadoc por:

```java
    /** ¿El ERP le calcula un valor? Las tres igualadas (§10.3) y las que calibra por días mezclados (spec
     *  2026-12-22-calibracion-dias-mezclados, decisión 5). Batería (la referencia), abrir, cerrar, revisión y las reglas,
     *  solo a mano. */
    public static boolean calculaElErp(String clave) {
        return CLAVES.contains(clave) || CalibracionDias.CALIBRABLES.contains(clave);
    }
```

En `RendimientoDAO.java`:
- cambiar el separador `// ── Calibración intentada este mes (sin uso desde el 22/12: calibración por tiempo apagada) ──` por `// ── Calibración hecha este mes (spec 2026-12-22-calibracion-dias-mezclados §7) ──`;
- sustituir los Javadoc de `calibracionIntentada` y `apuntarCalibracion` por:

```java
    /** Ya se calibró este mes (Parametro CALIBRACION_MES = aaaamm), aunque no se aplicase nada: así la calibración y su línea
     *  del Log van una vez al mes y no cada hora. */
```
```java
    /** Apunta la calibración del mes al terminarla (si falla, no se apunta y se reintenta en una hora). */
```

En `DificultadPuntosDAO.java`, borrar el método `guardarErp(String clave, double puntos, double minutos, int casos)` con su Javadoc.

En `ValoresDificultadService.java`, cambiar las dos líneas de comentario de encima de `if (IgualacionGlass.calculaElErp(clave))` por:

```java
            // Las que calcula el ERP (glass, marco y láser, igualadas, y las calibrables) quedan a mano: si no, el día 1
            // pisaría el cambio. Las demás (batería, abrir, cerrar, revisión, reglas) se cambian sin marca.
```

- [ ] **Step 4: Ver que pasa**

Run: `cd S && mvn -q test -Dtest='RendimientoServiceTest,RendimientoCambiosTest,IgualacionGlassTest,DificultadControllerTest,DificultadPuntosDAOTest,CalibracionDiasTest,MigracionCargaPuntosTest'`
Expected: sin salida, código 0.

Las cifras 2727, 696 y 2058 y los 288 días salen de este mismo escenario, comprobado el 22/12 con el código de las Tasks 3 a 6. Si no cuadran, mirar antes de cambiar el test:
- el orden de `recortar`;
- que las filas del técnico 2 no entren.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add -A src/main/java src/test/java && git commit -m "feat(rendimiento): la tarea de cada hora calibra por dias mezclados una vez al mes antes de la igualacion; las calibrables vuelven a tener valor del ERP"
```

---

### Task 10: Columna «Medido» armada en el servidor (`medido` en vez de `igualado`)

**Files:**
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/VistasRendimiento.java`
- Modify: `S/src/main/java/com/reparaciones/servidor/rendimiento/RendimientoService.java` (`tablaPuntos`; añadir `textoMedido` y `miles`)
- Test: `S/src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java`

**Interfaces:**
- Consumes: `FilaPuntos.medido/margen` (Task 8), `CalibracionDias.CALIBRABLES/MIN_CASOS/MAX_MARGEN`.
- Produces:
  - `FilaPuntosVista(String clave, String nombre, double puntos, Double puntosErp, boolean aMano, boolean medible, boolean principal, Double minutos, Integer casos, String reconoce, String medido)`. `medido` nunca es null. La Task 13 lo usa en la web.
  - `static String textoMedido(String clave, DificultadPuntosDAO.FilaPuntos f, IgualacionGlass.Medida ig)`.
  - `static String miles(int n)`.

- [ ] **Step 1: Cambiar y añadir los tests** (en `RendimientoServiceTest`)

1. En `laTablaDiceComoSeIguala`, cambiar `f.igualado()` por `f.medido()`.
2. Añadir:

```java
    @Test void laColumnaMedidoExplicaCadaFila() {
        var dia1 = LocalDateTime.of(2027, 1, 1, 7, 0);
        assertEquals("referencia · 1 punto = 20,5 min · 3.175 casos", RendimientoService.textoMedido("bateria",
                new DificultadPuntosDAO.FilaPuntos("bateria", 1.0, null, false, 20.5, 3175, dia1, null, null), null));
        assertEquals("medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01", RendimientoService.textoMedido("chasis",
                new DificultadPuntosDAO.FilaPuntos("chasis", 3.26, 3.26, false, 66.6, 896, dia1, 3.26, 7.2), null));
        assertEquals("medido 0,82 · 16,8 min · ±9 % · 293 casos · igual", RendimientoService.textoMedido("otro",
                new DificultadPuntosDAO.FilaPuntos("otro", 0.8, 0.8, false, 16.8, 293, dia1, 0.82, 9.0), null));
        assertEquals("medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica", RendimientoService.textoMedido("pantalla",
                new DificultadPuntosDAO.FilaPuntos("pantalla", 1.5, 1.5, false, 25.6, 258, dia1, 1.25, 35.0), null));
        assertEquals("pocos casos (12; hacen falta 40)", RendimientoService.textoMedido("face_id",
                new DificultadPuntosDAO.FilaPuntos("face_id", 1.0, 1.0, false, null, 12, dia1, null, null), null));
        assertEquals("medido 0,92 · ±12 % · manda el valor a mano", RendimientoService.textoMedido("tapa",
                new DificultadPuntosDAO.FilaPuntos("tapa", 1.1, 0.92, true, 19.0, 150, dia1, 0.92, 12.0), null));
        assertEquals("se mide el día 1 con los días de trabajo", RendimientoService.textoMedido("camara",
                new DificultadPuntosDAO.FilaPuntos("camara", 0.7, 0.7, false, null, null, null), null));
        assertEquals("se mide el día 1 con los días de trabajo", RendimientoService.textoMedido("bateria",
                new DificultadPuntosDAO.FilaPuntos("bateria", 1.0, null, false, null, null, null), null));
        for (String c : List.of("abrir", "cerrar", "revision"))
            assertEquals("a mano", RendimientoService.textoMedido(c, new DificultadPuntosDAO.FilaPuntos(c, 0.375, null, false, null, null, null), null));
        assertEquals("se iguala el día 1 con la línea de reparación", RendimientoService.textoMedido("glass",
                new DificultadPuntosDAO.FilaPuntos("glass", 0.625, null, false, null, null, null), null));
        assertEquals("3.175", RendimientoService.miles(3175));
        assertEquals("896", RendimientoService.miles(896));
        assertEquals("12.345.678", RendimientoService.miles(12345678));
    }
```

- [ ] **Step 2: Ver que falla**

Run: `cd S && mvn -q test -Dtest=RendimientoServiceTest`
Expected: `COMPILATION ERROR … cannot find symbol … medido()` / `textoMedido`.

- [ ] **Step 3: Implementación**

En `VistasRendimiento.java`, sustituir el Javadoc y el record `FilaPuntosVista` por:

```java
    /** Una tarea de la tabla de puntos por fila. medible = el ERP le calcula un valor: glass, marco y láser (igualación) y las
     *  calibrables (calibración por días mezclados); se puede devolver a él con «×». minutos y casos: los de la última
     *  calibración. medido = el texto de la columna «Medido» (spec 2026-12-22-calibracion-dias-mezclados §8). */
    public record FilaPuntosVista(String clave, String nombre, double puntos, @Schema(nullable = true) Double puntosErp,
                                  boolean aMano, boolean medible, boolean principal,
                                  @Schema(nullable = true) Double minutos, @Schema(nullable = true) Integer casos,
                                  String reconoce, String medido) {}
```

En `RendimientoService.tablaPuntos()`, cambiar `textoIgualado(clave, ig)));` por `textoMedido(clave, f, ig)));`.

Detrás de `textoIgualado`, añadir:

```java
    static final String ANTES_DE_CALIBRAR = "se mide el día 1 con los días de trabajo";

    /** La columna «Medido» de cada fila (spec 2026-12-22-calibracion-dias-mezclados §8). Glass, marco y láser, lo de la
     *  igualación; la batería, la referencia; las calibrables, su última medida y qué se hizo con ella; las demás, «a mano».
     *  «aplicado el dd/MM» = el valor del ERP es el medido (fecha de la última medida). */
    static String textoMedido(String clave, DificultadPuntosDAO.FilaPuntos f, IgualacionGlass.Medida ig) {
        if (IgualacionGlass.CLAVES.contains(clave)) return textoIgualado(clave, ig);
        Locale es = new Locale("es");
        if (clave.equals("bateria")) {
            if (f.minutos() == null || f.casos() == null || f.puntos() <= 0) return ANTES_DE_CALIBRAR;
            return String.format(es, "referencia · 1 punto = %.1f min · %s casos", f.minutos() / f.puntos(), miles(f.casos()));
        }
        if (!CalibracionDias.CALIBRABLES.contains(clave)) return "a mano";
        if (f.casos() == null) return ANTES_DE_CALIBRAR;
        if (f.medido() == null) return "pocos casos (" + f.casos() + "; hacen falta " + CalibracionDias.MIN_CASOS + ")";
        String medido = String.format(es, "medido %.2f", f.medido());
        String margen = "±" + Math.round(f.margen() == null ? 0 : f.margen()) + " %";
        if (f.margen() == null || f.margen() > CalibracionDias.MAX_MARGEN)
            return medido + " · " + margen + " · " + miles(f.casos()) + " casos · poco preciso, no se aplica";
        if (f.aMano()) return medido + " · " + margen + " · manda el valor a mano";
        boolean aplicado = f.puntosErp() != null && Math.abs(f.puntosErp() - f.medido()) < 0.0005 && f.calculadoAt() != null;
        return medido + " · " + String.format(es, "%.1f min", f.minutos()) + " · " + margen + " · " + miles(f.casos())
                + " casos · " + (aplicado ? "aplicado el " + f.calculadoAt().format(java.time.format.DateTimeFormatter.ofPattern("dd/MM"))
                : "igual");
    }

    /** 3175 → «3.175». */
    static String miles(int n) {
        String s = Integer.toString(n);
        StringBuilder out = new StringBuilder();
        for (int i = 0; i < s.length(); i++) {
            if (i > 0 && (s.length() - i) % 3 == 0) out.append('.');
            out.append(s.charAt(i));
        }
        return out.toString();
    }
```

- [ ] **Step 4: Ver que pasa y regenerar el contrato**

Run:
```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && mvn -q test -Dtest='RendimientoServiceTest,RendimientoControllerTest,OpenApiContractTest' && grep -o '"medido":{[^}]*}' target/openapi.json | head -1 && grep -c '"igualado"' target/openapi.json
```
Expected:
- los tests en verde;
- `"medido":{"type":"string"}`;
- `0` (ya no hay `igualado`).

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git add src/main/java/com/reparaciones/servidor/rendimiento/VistasRendimiento.java src/main/java/com/reparaciones/servidor/rendimiento/RendimientoService.java src/test/java/com/reparaciones/servidor/rendimiento/RendimientoServiceTest.java && git commit -m "feat(rendimiento): la columna Medido de Puntos por fila la arma el servidor para cada fila (medido en vez de igualado)"
```

---

### Task 11: Borrar `CalibracionFilas`

**Files:**
- Delete: `S/src/main/java/com/reparaciones/servidor/rendimiento/CalibracionFilas.java`
- Delete: `S/src/test/java/com/reparaciones/servidor/rendimiento/CalibracionFilasTest.java`

**Interfaces:** ninguna (nada la usa desde la Task 9).

- [ ] **Step 1: Comprobar que nada la usa**

Run: `cd S && grep -rn "CalibracionFilas" src/main src/test`
Expected: solo las líneas de los dos ficheros que se borran.

- [ ] **Step 2: Borrar**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git rm src/main/java/com/reparaciones/servidor/rendimiento/CalibracionFilas.java src/test/java/com/reparaciones/servidor/rendimiento/CalibracionFilasTest.java
```

- [ ] **Step 3: Toda la batería del servidor**

Run: `cd S && mvn -q test`
Expected: sin `FAIL` ni `ERROR`, código 0. `OpenApiContractTest` incluido.

- [ ] **Step 4: Commit**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git commit -m "refactor(rendimiento): fuera la calibracion por huecos entre telefonos (CalibracionFilas), sustituida por la de dias mezclados"
```

---

### Task 12: Repetición con la copia de producción (NO se sube)

**Files:**
- Create **temporal** (no se sube y se borra al acabar): `S/src/test/java/com/reparaciones/servidor/rendimiento/ReplayCalibracionLocalTest.java`
- Resultado, solo en privado: `C:/Users/dev/Documents/Apuntes/preprod/calibracion-dias-replay-2026-12-22.md`

**Interfaces:**
- Consumes:
  - `Tareas.eventos`, `Reparaciones.asignar`, `Puntos.calcular`, `Jornadas.marcar`;
  - `CalibracionDias.medir/decidir`;
  - `Niveles.desde/hasta`.

- [ ] **Step 1: Escribir la prueba desechable**

```java
package com.reparaciones.servidor.rendimiento;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.reparaciones.servidor.estadisticas.*;
import com.reparaciones.servidor.util.Horario;
import org.junit.jupiter.api.Assumptions;
import org.junit.jupiter.api.Test;

import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.*;
import java.util.*;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.zip.GZIPInputStream;

/** NO SE SUBE. Calibración por días mezclados con la copia de producción (spec 2026-12-22 §9.2). Sin CAL_ERP_JSON se salta. */
class ReplayCalibracionLocalTest {

    @Test void repetirConLaCopiaDeProduccion() throws Exception {
        String json = System.getenv("CAL_ERP_JSON");
        Assumptions.assumeTrue(json != null, "sin CAL_ERP_JSON no se repite nada");
        Set<Integer> taller = ids(System.getenv("CAL_TALLER")), cortos = ids(System.getenv("CAL_CORTOS"));
        Path salida = Path.of(System.getenv("CAL_SALIDA"));

        JsonNode raiz;
        try (InputStream in = new GZIPInputStream(Files.newInputStream(Path.of(json)))) { raiz = new ObjectMapper().readTree(in); }
        YearMonth mes = YearMonth.of(2026, 12);
        LocalDate desde = Niveles.desde(mes), hasta = Niveles.hasta(mes);
        List<FilaTrabajo> filas = new ArrayList<>();
        for (String lista : List.of("reparaciones", "glass", "pulidos"))
            for (JsonNode r : raiz.path(lista)) {
                String id = r.path("idRep").asText("");
                if (id.isEmpty() || "RGP".indexOf(id.charAt(0)) < 0) continue;           // como SQL_FILAS
                if (r.path("esSolicitud").asBoolean(false) || !r.hasNonNull("fechaFin")) continue;
                LocalDateTime fin = LocalDateTime.parse(r.path("fechaFin").asText());
                if (fin.toLocalDate().isBefore(desde.minusDays(3)) || fin.toLocalDate().isAfter(hasta)) continue;
                filas.add(new FilaTrabajo(id, r.path("idTec").asInt(), texto(r, "imei"), fin, texto(r, "tipoComponente"),
                        texto(r, "observaciones")));
            }

        Map<String, Double> m = new HashMap<>(Valores.v7().mapa());
        m.put("puerto_carga", 1.2);                                                     // como tras la migración
        Valores v = new Valores(m);
        Map<DayOfWeek, Horario.Franja> corto = new EnumMap<>(DayOfWeek.class);
        for (DayOfWeek d : List.of(DayOfWeek.MONDAY, DayOfWeek.TUESDAY, DayOfWeek.WEDNESDAY, DayOfWeek.THURSDAY, DayOfWeek.FRIDAY))
            corto.put(d, new Horario.Franja(LocalTime.of(8, 30), LocalTime.of(14, 30)));
        Horario horarioCorto = new Horario(corto, true);
        Jornadas.Horarios h = (tec, dia) -> cortos.contains(tec) ? horarioCorto : Horario.TALLER;
        Set<LocalDate> festivos = festivos();

        long t0 = System.nanoTime();
        List<Evento> ev = Tareas.eventos(filas).eventos();
        ev = Reparaciones.asignar(ev, v.unionDias());
        ev = Puntos.calcular(ev, v);
        ev = Jornadas.marcar(ev, h, festivos);
        long t1 = System.nanoTime();
        CalibracionDias.Resultado r = CalibracionDias.medir(ev, h, festivos, taller, DiasAusente.NINGUNO, desde, hasta, mes, 1.0);
        long t2 = System.nanoTime();

        StringBuilder md = new StringBuilder("# Calibración por días mezclados — repetición con la copia de producción\n\n");
        md.append("- Copia: ").append(Path.of(json).getFileName()).append("; ventana ").append(desde).append(" a ").append(hasta).append('\n');
        md.append("- Días: ").append(r.diasAntesDelRecorte()).append(" → ").append(r.dias()).append(" tras el recorte; vueltas del ajuste: ")
                .append(r.vueltas()).append('\n');
        md.append("- Tiempo: lectura y motor v7 ").append((t1 - t0) / 1_000_000).append(" ms; calibración ").append((t2 - t1) / 1_000_000)
                .append(" ms (objetivo < 30 000)\n");
        md.append("- Motivo: ").append(r.motivo() == null ? "calibra" : r.motivo()).append("\n\n");
        md.append("| fila | casos | min | medido | margen % | v7 | qué haría |\n|---|---|---|---|---|---|---|\n");
        for (var e : r.medidas().entrySet()) {
            var x = e.getValue();
            double erp = e.getKey().equals("bateria") ? 1.0 : v.de(e.getKey());
            String accion = e.getKey().equals("bateria") ? "referencia" : CalibracionDias.decidir(x, false, erp).name();
            md.append("| ").append(e.getKey()).append(" | ").append(x.casos()).append(" | ").append(x.minutos()).append(" | ")
                    .append(x.medido()).append(" | ").append(x.margen()).append(" | ").append(erp).append(" | ").append(accion).append(" |\n");
        }
        md.append("\nEsperado (spec §9.2): chasis ~3,3, otro ~0,9, pulido ~0,8, pantalla ~1,25 con margen > 20 %.\n");
        Files.writeString(salida, md.toString(), StandardCharsets.UTF_8);
        System.out.println(md);
    }

    static Set<Integer> ids(String lista) {
        Set<Integer> out = new HashSet<>();
        if (lista != null) for (String s : lista.split(",")) if (!s.isBlank()) out.add(Integer.parseInt(s.strip()));
        return out;
    }

    static String texto(JsonNode r, String campo) { return r.hasNonNull(campo) ? r.path(campo).asText() : null; }

    /** Los festivos de las migraciones (la copia no los trae). */
    static Set<LocalDate> festivos() throws Exception {
        Set<LocalDate> out = new HashSet<>();
        Pattern p = Pattern.compile("\\('(\\d{4}-\\d{2}-\\d{2})', '");
        for (String f : List.of("crear_bd.sql", "migracion-estadisticas-base.sql")) {
            Matcher m = p.matcher(Files.readString(Path.of("sql", f), StandardCharsets.UTF_8));
            while (m.find()) out.add(LocalDate.parse(m.group(1)));
        }
        return out;
    }
}
```

- [ ] **Step 2: Lanzarla**

`CAL_TALLER` y `CAL_CORTOS` son listas de ID separadas por comas:
- `CAL_TALLER`: los técnicos del grupo Taller;
- `CAL_CORTOS`: los que tienen el horario corto de L–V de 08:30 a 14:30.

Se copian de la sección «Montaje» de la nota privada `C:/Users/dev/Documents/Apuntes/preprod/calibracion-diagnostico-2026-12-22.md`. **No se escriben en ningún fichero del repo ni en el commit.**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && CAL_ERP_JSON="H:/Unidades compartidas/Reparaciones/Calidad taller/entrada/erp/erp_2026-12-21.json.gz" CAL_TALLER="<de la nota>" CAL_CORTOS="<de la nota>" CAL_SALIDA="C:/Users/dev/Documents/Apuntes/preprod/calibracion-dias-replay-2026-12-22.md" mvn -q test -Dtest=ReplayCalibracionLocalTest
```

Expected:
- la tabla impresa, y el mismo contenido en `CAL_SALIDA`;
- «calibración … ms» por debajo de 30 000;
- cocientes dentro de lo medido el 22/12: chasis 3,1–3,5; otro 0,8–1,0; pulido 0,7–0,9; pantalla ~1,25 con margen > 20 (no se aplica).

Si alguno cae fuera, **no se cambia el código para cuadrarlo**: se apunta en la nota y se avisa en el informe final. El puerto de carga, la cámara y el vibrador se leen ahora distinto (Task 6), así que puede moverse algo respecto al 22/12.

- [ ] **Step 3: Borrar la prueba y comprobar que no queda nada**

```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && rm src/test/java/com/reparaciones/servidor/rendimiento/ReplayCalibracionLocalTest.java && git status --short
```

Expected: `git status` vacío. Sin commit en esta tarea.

---

### Task 13: Web — tipos, columna «Medido» y pruebas unitarias

> **Del prototipo (22/12):** la celda «Cómo la reconoce el ERP» lleva también `max-md:min-w-64`. Con los textos largos de «Medido», sin ese mínimo la última columna se aprieta a 390 px y las filas salen muy altas. Y el texto de la tapa en `TextosPuntos` (Task 6) pasa a ser «Pieza «tapa…»; con un chasis no suma»: un «otro» con «tapa» no cuenta como tapa.

> Solo con el prototipo de la Task 1 aprobado.

**Files:**
- Modify: `W/api/openapi.json` y `W/src/shared/api/schema.d.ts` (regenerados)
- Modify: `W/src/modules/estadisticas/rendimiento/TabPuntosFila.tsx`
- Test: `W/src/modules/estadisticas/rendimiento/TabPuntosFila.test.tsx`
- Test: `W/src/modules/estadisticas/rendimiento/CeldaValor.test.tsx`

**Interfaces:**
- Consumes: `FilaPuntosVista.medido: string` (Task 10).
- Produces: la celda «Medido» con `f.medido` y las clases `whitespace-normal max-md:min-w-56`, en todas las filas.

- [ ] **Step 1: Regenerar el contrato y los tipos**

```bash
cp C:/Users/dev/Documents/wt/servidor-calibracion-dias/target/openapi.json C:/Users/dev/Documents/wt/web-calibracion-dias/api/openapi.json
cd C:/Users/dev/Documents/wt/web-calibracion-dias && npm run api:types:offline && grep -n "medido: string;" src/shared/api/schema.d.ts && git diff --stat
```

Expected:
- una línea `medido: string;` en `VistasRendimientoFilaPuntosVista`;
- en el diff, solo `api/openapi.json` y `src/shared/api/schema.d.ts`.

Si el diff trae otros cambios (otra rama del servidor por delante), se para y se avisa.

- [ ] **Step 2: Escribir los tests que fallan**

Sustituir `TabPuntosFila.test.tsx` entero por:

```tsx
import { screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { beforeEach, describe, expect, it } from 'vitest'
import type { TablaPuntos } from '@/shared/api/client'
import { renderConProviders, SESION_RENDIMIENTO } from '@/test/render'
import { server } from '@/test/server'
import { TabPuntosFila } from './TabPuntosFila'

const IGUALADO = 'igualado: día de glass 15,1 → día de reparación 16,4 (factor 1,09; 184 y 412 días)'

const TABLA: TablaPuntos = {
  filas: [
    // El ERP calcula las calibrables (días mezclados) y glass, marco y láser (igualación); batería es la referencia y abrir,
    // cerrar y revisión van a mano. «Medido» lo escribe el servidor.
    { clave: 'pantalla', nombre: 'Pantalla', puntos: 1.5, puntosErp: 1.5, aMano: false, medible: true, principal: true, minutos: 25.6, casos: 258, reconoce: 'Cambio de pantalla completa', medido: 'medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica' },
    { clave: 'chasis', nombre: 'Chasis', puntos: 3.5, puntosErp: 3.26, aMano: true, medible: true, principal: true, minutos: 66.6, casos: 896, reconoce: 'Pieza «cha…»', medido: 'medido 3,26 · ±7 % · manda el valor a mano' },
    { clave: 'glass', nombre: 'Glass', puntos: 0.7, puntosErp: 0.679, aMano: true, medible: true, principal: false, minutos: null, casos: null, reconoce: 'Cristal suelto', medido: IGUALADO },
    { clave: 'marco', nombre: 'Marco', puntos: 0.625, puntosErp: null, aMano: false, medible: true, principal: false, minutos: null, casos: null, reconoce: 'Marco suelto', medido: 'se iguala el día 1 con la línea de reparación' },
    { clave: 'bateria', nombre: 'Batería', puntos: 1, puntosErp: null, aMano: false, medible: false, principal: false, minutos: 20.5, casos: 3175, reconoce: 'Cambio de batería', medido: 'referencia · 1 punto = 20,5 min · 3.175 casos' },
    { clave: 'abrir', nombre: 'Abrir', puntos: 0.375, puntosErp: null, aMano: false, medible: false, principal: false, minutos: null, casos: null, reconoce: '«Otro» que dice «abrir»', medido: 'a mano' },
  ],
  reglas: [
    { clave: 'comb_segunda', nombre: 'Segunda pieza', valor: 0.5, explicacion: 'Cada pieza extra del mismo teléfono' },
    { clave: 'union_dias', nombre: 'Unir días', valor: 3, explicacion: 'Días que se juntan' },
  ],
  registro: [
    { fecha: '2026-12-10T10:30:00', usuario: 'usuario_x', accion: 'PUNTOS', detalle: 'Pantalla: 1,4 → 1,47' },
    { fecha: '2026-12-11T09:00:00', usuario: null, accion: 'PUNTOS', detalle: 'Recalculado desde el ERP' },
  ],
}

describe('pestaña Puntos por fila', () => {
  let cuerpoPut: unknown
  beforeEach(() => {
    cuerpoPut = undefined
    server.use(
      http.get('*/api/rendimiento/puntos-fila', () => HttpResponse.json(TABLA)),
      http.post('*/api/rendimiento/calculadora', () => HttpResponse.json({
        lineas: [{ clave: 'bateria', nombre: 'Batería', base: 1, puntos: 0.5 }, { clave: 'pantalla', nombre: 'Pantalla', base: 1.5, puntos: 1.5 }],
        total: 2,
      })),
    )
  })

  it('la tabla, las reglas, «Medido» y el registro', async () => {
    renderConProviders(<TabPuntosFila />, { sesion: SESION_RENDIMIENTO })
    expect(await screen.findByText(IGUALADO)).toBeInTheDocument()
    expect(screen.getByText('se iguala el día 1 con la línea de reparación')).toBeInTheDocument()
    expect(screen.getByText('referencia · 1 punto = 20,5 min · 3.175 casos')).toBeInTheDocument()
    expect(screen.getByText('medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica')).toBeInTheDocument()
    expect(screen.getByText('medido 3,26 · ±7 % · manda el valor a mano')).toBeInTheDocument()
    expect(screen.getAllByText('a mano')).toHaveLength(1)   // solo abrir
    expect(screen.getAllByText('✓')).toHaveLength(2)        // pantalla y chasis
    expect(screen.getByText('Cambio de pantalla completa')).toBeInTheDocument()
    expect(screen.getByText('Cada pieza extra del mismo teléfono')).toBeInTheDocument()
    expect(screen.getByRole('button', { name: 'Segunda pieza: 0,5' })).toBeInTheDocument()
    expect(screen.getByText('10/12 11:30')).toBeInTheDocument()
    expect(screen.getByText('usuario_x')).toBeInTheDocument()
    expect(screen.getByText('ERP')).toBeInTheDocument()
    expect(screen.getByText('Pantalla: 1,4 → 1,47')).toBeInTheDocument()
  })

  it('guardar pide confirmar con la lista y el aviso del recálculo, y manda el PUT', async () => {
    server.use(http.put('*/api/rendimiento/puntos-fila', async ({ request }) => { cuerpoPut = await request.json(); return new HttpResponse(null, { status: 204 }) }))
    const user = userEvent.setup()
    renderConProviders(<TabPuntosFila />, { sesion: SESION_RENDIMIENTO })
    // una calibrable cambiada queda a mano, con «×»
    await user.click(await screen.findByRole('button', { name: 'Pantalla: 1,5' }))
    const pantalla = screen.getByRole('textbox', { name: 'Pantalla' })
    await user.clear(pantalla)
    await user.type(pantalla, '1,6{Enter}')
    expect(screen.getByRole('button', { name: 'Quitar el valor puesto a mano en Pantalla' })).toBeInTheDocument()
    // abrir no tiene valor del ERP al que volver: sin «×»
    await user.click(screen.getByRole('button', { name: 'Abrir: 0,375' }))
    const abrir = screen.getByRole('textbox', { name: 'Abrir' })
    await user.clear(abrir)
    await user.type(abrir, '0,4{Enter}')
    expect(screen.queryByRole('button', { name: 'Quitar el valor puesto a mano en Abrir' })).toBeNull()
    await user.click(screen.getByRole('button', { name: 'Quitar el valor puesto a mano en Glass' }))
    await user.click(screen.getByRole('button', { name: 'Guardar cambios' }))
    const dialogo = await screen.findByRole('dialog')
    expect(within(dialogo).getByText('Pantalla: 1,5 → 1,6 (a mano)')).toBeInTheDocument()
    expect(within(dialogo).getByText('Abrir: 0,375 → 0,4')).toBeInTheDocument()
    expect(within(dialogo).getByText('Glass: 0,7 (a mano) → 0,679 (ERP)')).toBeInTheDocument()
    expect(within(dialogo).getByText('Se recalculan el nivel y el objetivo de este mes de todos los técnicos.')).toBeInTheDocument()
    await user.click(within(dialogo).getByRole('button', { name: 'Confirmar' }))
    await waitFor(() => expect(cuerpoPut).toEqual([{ clave: 'pantalla', puntos: 1.6 }, { clave: 'abrir', puntos: 0.4 }, { clave: 'glass', puntos: null }]))
    await waitFor(() => expect(screen.queryByRole('dialog')).toBeNull())
    expect(screen.getByRole('button', { name: 'Guardar cambios' })).toBeDisabled()
  })

  it('un 422 sale dentro del diálogo, que sigue abierto', async () => {
    server.use(http.put('*/api/rendimiento/puntos-fila', () => HttpResponse.json({ message: 'Clave desconocida: x' }, { status: 422 })))
    const user = userEvent.setup()
    renderConProviders(<TabPuntosFila />, { sesion: SESION_RENDIMIENTO })
    await user.click(await screen.findByRole('button', { name: 'Marco: 0,625' }))
    const campo = screen.getByRole('textbox', { name: 'Marco' })
    await user.clear(campo)
    await user.type(campo, '0,7{Enter}')
    await user.click(screen.getByRole('button', { name: 'Guardar cambios' }))
    const dialogo = await screen.findByRole('dialog')
    await user.click(within(dialogo).getByRole('button', { name: 'Confirmar' }))
    expect(await within(dialogo).findByRole('alert')).toHaveTextContent('Clave desconocida: x')
    expect(screen.getByRole('dialog')).toBeInTheDocument()
  })

  it('la calculadora: al pulsar piezas sale el total con cada línea', async () => {
    const user = userEvent.setup()
    renderConProviders(<TabPuntosFila />, { sesion: SESION_RENDIMIENTO })
    await screen.findByText(IGUALADO)
    await user.click(screen.getByRole('button', { name: 'Batería' }))
    await user.click(screen.getByRole('button', { name: 'Pantalla' }))
    expect(await screen.findByText('Total 2,0')).toBeInTheDocument()
    expect(screen.getByText('Batería 1,0 → 0,5')).toBeInTheDocument()
    await user.click(screen.getByRole('button', { name: 'Vaciar' }))
    expect(screen.queryByText('Total 2,0')).toBeNull()
  })

  it('las calibrables y glass llevan el valor del ERP y «×» a mano; abrir y batería, sin «×»; «Medido» se parte en el móvil', async () => {
    renderConProviders(<TabPuntosFila />, { sesion: SESION_RENDIMIENTO })
    const chasis = (await screen.findByText('medido 3,26 · ±7 % · manda el valor a mano')).closest('tr')!
    expect(within(chasis).getByText('ERP 3,26')).toBeInTheDocument()
    expect(within(chasis).getByRole('button', { name: 'Quitar el valor puesto a mano en Chasis' })).toBeInTheDocument()
    const glass = screen.getByText(IGUALADO).closest('tr')!
    expect(within(glass).getByText('ERP 0,679')).toBeInTheDocument()
    // regla del móvil: el texto de «Medido» lleva su ancho mínimo solo en el móvil, en todas las filas
    for (const texto of [IGUALADO, 'medido 3,26 · ±7 % · manda el valor a mano', 'a mano', 'referencia · 1 punto = 20,5 min · 3.175 casos'])
      expect(screen.getByText(texto)).toHaveClass('whitespace-normal', 'max-md:min-w-56')
    for (const tarea of ['Cambio de batería', '«Otro» que dice «abrir»']) {
      const fila = screen.getByText(tarea).closest('tr')!
      expect(within(fila).queryByText(/^ERP /)).toBeNull()
      expect(within(fila).queryByRole('button', { name: /Quitar/ })).toBeNull()
    }
  })
})
```

En `CeldaValor.test.tsx`, añadir dentro del `describe`:

```tsx
  it('una fila calibrable a mano: «×» y el valor medido del ERP atenuado, como glass', async () => {
    const onCambio = vi.fn()
    render(<CeldaValor nombre="Chasis" valor={3.5} erp={3.26} aMano medible pendiente={undefined} onCambio={onCambio} />)
    expect(screen.getByText('ERP 3,26')).toHaveClass('opacity-45')
    await userEvent.click(screen.getByRole('button', { name: 'Quitar el valor puesto a mano en Chasis' }))
    expect(onCambio).toHaveBeenCalledWith(null)
  })
```

- [ ] **Step 3: Ver que falla**

Run: `cd W && npx tsc -b; VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas/rendimiento/TabPuntosFila.test.tsx`
Expected:
- `tsc`: `Property 'igualado' does not exist` en `TabPuntosFila.tsx`;
- Vitest: FAIL. Por ejemplo, no encuentra el texto de la batería o la clase `max-md:min-w-56` en «a mano».

- [ ] **Step 4: Implementación**

En `TabPuntosFila.tsx`, sustituir la celda de «Medido» (las tres líneas desde `<td className={`${TD} text-azul-gris ${f.igualado ? …`) por:

```tsx
                  {/* «Medido» lo escribe el servidor (spec 2026-12-22 §8): en el móvil se parte en líneas con su ancho mínimo */}
                  <td className={`${TD} whitespace-normal text-azul-gris max-md:min-w-56`}>{f.medido}</td>
```

Cambiar el Javadoc del componente por:

```tsx
/** Pestaña «Puntos por fila» (spec 2026-12-17 §10 y 2026-12-22 §8): la tabla de puntos de cada tarea (las calibrables las
 *  mide el ERP cada mes; glass, marco y láser los iguala; batería es la referencia; abrir, cerrar y revisión, a mano), las
 *  reglas de combinación, la calculadora y el registro de cambios. Los cambios quedan pendientes hasta «Guardar cambios» y
 *  su confirmación. */
```

`CeldaValor.tsx` no cambia: el «×» ya sale con `medible && manual`.

- [ ] **Step 5: Ver que pasa**

Run: `cd W && npx tsc -b && npx eslint src/modules/estadisticas && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas`
Expected: `tsc` y `eslint` sin salida; Vitest en verde.

- [ ] **Step 6: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-calibracion-dias && git add api/openapi.json src/shared/api/schema.d.ts src/modules/estadisticas/rendimiento/TabPuntosFila.tsx src/modules/estadisticas/rendimiento/TabPuntosFila.test.tsx src/modules/estadisticas/rendimiento/CeldaValor.test.tsx && git commit -m "feat(rendimiento): la columna Medido de Puntos por fila enseña el texto del servidor en todas las filas (calibracion por dias mezclados)"
```

---

### Task 14: Web — prueba visual local y referencias

**Files:**
- Modify: `W/tests/local/carga-puntos-visual.spec.ts`. Cambian los datos de «Puntos por fila».
- Referencias, fuera del repo:
  - `C:/Users/dev/Documents/capturas-escritorio/carga-puntos/cp-rendimiento-puntos-{1280,390}.png`, que se renuevan;
  - `C:/Users/dev/Documents/capturas-escritorio/calibracion-dias/` para `escritorio-intacto`.

**Interfaces:**
- Consumes: la tabla de la Task 13 y los textos del prototipo (Task 1).

- [ ] **Step 1: Cambiar los datos inventados**

En `carga-puntos-visual.spec.ts`, sustituir desde la línea `// Desde el 22/12 solo glass, marco y láser los calcula el ERP …` hasta el cierre de `TABLA_PUNTOS` (incluido su `registro`) por:

```ts
// Calibración por días mezclados (spec 2026-12-22 §8): «Medido» lo escribe el servidor en cada fila.
const IGUALADO = 'igualado: día de glass 12,0 → día de reparación 13,2 (factor 1,10; 150 y 300 días)'
const filaPuntos = (clave: string, nombre: string, puntos: number, medido: string, extra: Record<string, unknown> = {}) => ({
  clave, nombre, puntos, puntosErp: null, aMano: false, medible: false, principal: false, minutos: null, casos: null, reconoce: `Pieza «${clave}…»`, medido, ...extra,
})
const filaDelErp = (clave: string, nombre: string, puntos: number, medido: string, extra: Record<string, unknown> = {}) =>
  filaPuntos(clave, nombre, puntos, medido, { puntosErp: puntos, medible: true, ...extra })
const TABLA_PUNTOS = {
  filas: [
    filaPuntos('bateria', 'Batería', 1, 'referencia · 1 punto = 20,5 min · 3.175 casos', { principal: true, minutos: 20.5, casos: 3175 }),
    filaDelErp('chasis', 'Chasis', 3.26, 'medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01', { principal: true }),
    filaDelErp('pantalla', 'Pantalla', 1.5, 'medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica', { principal: true }),
    filaDelErp('camara', 'Cámara', 0.7, 'pocos casos (12; hacen falta 40)', { principal: true }),
    filaDelErp('puerto_carga', 'Puerto de carga', 1.2, 'se mide el día 1 con los días de trabajo', { principal: true }),
    filaDelErp('otro', 'Otro', 0.8, 'medido 0,82 · 16,8 min · ±9 % · 293 casos · igual'),
    filaDelErp('pulido', 'Pulido', 0.75, 'medido 0,92 · ±12 % · manda el valor a mano', { aMano: true, puntosErp: 0.92 }),
    filaDelErp('glass', 'Glass', 0.7, IGUALADO, { aMano: true, puntosErp: 0.688 }),
    filaDelErp('marco', 'Marco', 0.688, IGUALADO),
    filaDelErp('laser', 'Láser', 0.275, IGUALADO),
    filaPuntos('abrir', 'Abrir', 0.375, 'a mano'),
    filaPuntos('revision', 'Revisión', 0.2, 'a mano'),
  ],
  reglas: [
    { clave: 'comb_segunda', nombre: 'Segunda pieza principal', valor: 0.5, explicacion: 'Las principales que no son la de más puntos cuentan a la mitad' },
    { clave: 'comb_tope_telefono', nombre: 'Tope por teléfono', valor: 4, explicacion: 'Una reparación no pasa de 4 puntos' },
  ],
  registro: [
    { fecha: '2026-12-01T03:05:00', usuario: 'ERP', accion: 'IGUALACION_GLASS', detalle: 'Igualación de glass: día de glass 12,0 → día de reparación 13,2 (factor 1,10; 150 y 300 días). glass 0,7 (a mano; el ERP calcula 0,688); marco 0,625 → 0,688; laser 0,25 → 0,275' },
    { fecha: '2026-12-01T03:04:00', usuario: 'ERP', accion: 'CALIBRACION_PUNTOS', detalle: 'Calibración por días mezclados: 288 días, batería 20,5 min. chasis 3,0 → 3,26; pantalla: margen; camara: pocas; otro: igual; pulido: a mano' },
  ],
}
```

En el `test` de las pestañas de Rendimiento, dentro de `if (id === 'puntos') { … }` (rama del móvil), detrás de la comprobación de la columna fija, añadir:

```ts
            // «Medido» se parte en líneas con su ancho mínimo (224 px) y no ensancha la página
            const medido = t.getByText('medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01')
            expect((await medido.boundingBox())!.width).toBeGreaterThanOrEqual(224)
```

- [ ] **Step 2: Lo que no depende de capturas**

Run: `cd W && npx playwright test -c playwright.local.config.ts carga-puntos-visual`
Expected: en verde. Sin `ESCRITORIO_REF` no compara capturas.

- [ ] **Step 3: Comparar con las referencias de la 1.18.0 y renovar solo «Puntos por fila»**

```bash
cd C:/Users/dev/Documents/wt/web-calibracion-dias && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/carga-puntos npx playwright test -c playwright.local.config.ts carga-puntos-visual
```

Expected:
- solo fallan `cp-rendimiento-puntos-1280.png` y `cp-rendimiento-puntos-390.png`;
- en las imágenes de diferencia (`test-results/`) cambian solo la columna «Medido», sus alturas de fila y el registro.

Mirarlas a ojo contra las capturas del prototipo (Task 1). Si cambia algo más, se para y se arregla. Después:

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/carga-puntos npx playwright test -c playwright.local.config.ts carga-puntos-visual -g "Puntos por fila" --update-snapshots
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/carga-puntos npx playwright test -c playwright.local.config.ts carga-puntos-visual
```

Expected: la segunda pasada, toda en verde (0 px).

- [ ] **Step 4: El escritorio no cambia en ninguna otra pantalla**

Referencia sacada de `dev_carga_puntos`, en un worktree desechable:

```bash
cd C:/Users/dev/Documents/wt/web-calibracion-dias && git worktree add --detach C:/Users/dev/Documents/wt/ref-calibracion-dias dev_carga_puntos
cd C:/Users/dev/Documents/wt/ref-calibracion-dias && npm ci && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/calibracion-dias npx playwright test -c playwright.local.config.ts escritorio-intacto --update-snapshots
cd C:/Users/dev/Documents/wt/web-calibracion-dias && ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/calibracion-dias npx playwright test -c playwright.local.config.ts escritorio-intacto
git worktree remove --force C:/Users/dev/Documents/wt/ref-calibracion-dias
```

Expected: `escritorio-intacto` en verde en **W** (0 px).

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-calibracion-dias && git add tests/local/carga-puntos-visual.spec.ts && git commit -m "test(rendimiento): prueba visual de Puntos por fila con los textos de Medido de la calibracion por dias"
```

---

### Task 15: Web — E2E de «Puntos por fila» (solo preprod)

**Files:**
- Modify: `W/tests/e2e/carga-puntos.spec.ts`

**Interfaces:**
- Consumes: `GET/PUT /api/rendimiento/puntos-fila` con `medido`.

- [ ] **Step 1: Cambiar la prueba**

1. Tipo: cambiar `type FilaPuntos = { clave: string; puntos: number; puntosErp: number | null; aMano: boolean; igualado: string | null }` por:

```ts
type FilaPuntos = { clave: string; puntos: number; puntosErp: number | null; aMano: boolean; medido: string }
```

2. Sustituir `let glassAMano = false` por:

```ts
/** Claves que la prueba puso a mano: afterAll las quita si quedaron. */
const aManoPuestas = new Set<string>()
```

3. En `afterAll`, sustituir el bloque `if (glassAMano) { … }` por:

```ts
    for (const clave of aManoPuestas) {
      const r = await adm.ctx.put('/api/rendimiento/puntos-fila', { headers: h, data: [{ clave, puntos: null }] })
      expect.soft(r.status(), `limpieza: quitar «${clave}» a mano`).toBe(204)
    }
```

4. En el comentario de cabecera, cambiar «y quita «glass» a mano si quedó» por «y quita a mano lo que puso (glass, chasis) si quedó».

5. Sustituir el test `'fijar a mano un valor y quitarlo'` entero por:

```ts
for (const clave of ['glass', 'chasis']) {
  test(`fijar a mano «${clave}» y quitarlo`, async () => {
    credenciales('ADMIN_USER', 'ADMIN_PASS')
    const leer = async () => {
      const r = await adm!.ctx.get('/api/rendimiento/puntos-fila', { headers: adm!.headers })
      expect(r.status(), 'GET /api/rendimiento/puntos-fila').toBe(200)
      const filas = ((await r.json()) as { filas: FilaPuntos[] }).filas
      return { fila: filas.find((f) => f.clave === clave)!, abrir: filas.find((f) => f.clave === 'abrir')! }
    }
    const antes = await leer()
    test.skip(antes.fila.aMano, `«${clave}» ya está puesta a mano: no se toca lo que no es suyo`)
    test.skip(antes.fila.puntosErp == null, `«${clave}» aún no tiene valor del ERP al que volver`)

    aManoPuestas.add(clave) // antes del PUT: quitarla si ya no está a mano no cambia nada
    const fijar = await adm!.ctx.put('/api/rendimiento/puntos-fila', { headers: adm!.headers, data: [{ clave, puntos: 1.234 }] })
    expect(fijar.status(), 'PUT a mano').toBe(204)
    const fijada = await leer()
    expect(fijada.fila.aMano).toBe(true)
    expect(fijada.fila.puntos).toBeCloseTo(1.234, 3)
    expect(fijada.abrir, 'las demás claves no cambian').toEqual(antes.abrir)

    const quitar = await adm!.ctx.put('/api/rendimiento/puntos-fila', { headers: adm!.headers, data: [{ clave, puntos: null }] })
    expect(quitar.status(), 'PUT quitar a mano').toBe(204)
    aManoPuestas.delete(clave)
    const quitada = await leer()
    expect(quitada.fila.aMano).toBe(false)
    expect(quitada.fila.puntos, 'vuelve el valor del ERP').toBeCloseTo(antes.fila.puntosErp ?? antes.fila.puntos, 3)
    expect(quitada.abrir).toEqual(antes.abrir)
  })
}
```

6. En `'la vista: cuatro pestañas'`, detrás de la comprobación de la fila Glass, añadir:

```ts
  await expect(puntos.getByRole('row', { name: /^Batería/ }).first()).toContainText(/referencia · 1 punto = |se mide el día 1/)
  await expect(puntos.getByRole('row', { name: /^Chasis/ }).first()).toContainText(/medido |pocos casos|se mide el día 1/)
  await expect(puntos.getByRole('row', { name: /^Abrir/ }).first()).toContainText('a mano')
```

- [ ] **Step 2: Comprobar que compila** (la E2E **no se lanza aquí**: solo en preprod, con su guion)

Run: `cd W && npx tsc -b && npx eslint tests/e2e/carga-puntos.spec.ts && grep -n "glassAMano\|igualado" tests/e2e/carga-puntos.spec.ts`
Expected: `tsc` y `eslint` sin salida; el `grep`, sin líneas.

- [ ] **Step 3: Commit**

```bash
cd C:/Users/dev/Documents/wt/web-calibracion-dias && git add tests/e2e/carga-puntos.spec.ts && git commit -m "test(rendimiento): E2E de fijar a mano glass y chasis y de los textos de Medido (preprod)"
```

---

### Task 16: Documentación

**Files** (todos en **D**):
- Modify: `D/docs/modulos/rendimiento-y-carga.md`
- Create: `D/docs/decisiones/2026-12-22-calibracion-por-dias-mezclados.md`
- Modify: `D/docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md` (§10.1 y la lista de clases del paquete `rendimiento`)

**Interfaces:** ninguna.

- [ ] **Step 1: La decisión**

`D/docs/decisiones/2026-12-22-calibracion-por-dias-mezclados.md`:

````markdown
# La tabla de puntos por fila se calibra cada mes por «días mezclados», con la batería como referencia

Fecha: 22/12/2026 · Versión: sin número, justo después de la 1.18.0 · Módulo:
[rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§5 y §6.1) · Spec:
[2026-12-22-calibracion-dias-mezclados-design.md](../superpowers/specs/2026-12-22-calibracion-dias-mezclados-design.md) ·
Decisión anterior: [2026-12-22-calibracion-por-tiempo-apagada.md](2026-12-22-calibracion-por-tiempo-apagada.md)

## Contexto

- La 1.18.0 sale con la calibración por tiempo **apagada**: el hueco entre teléfonos medía cuándo apunta cada técnico, no lo
  que cuesta la tarea. La tabla se quedaba en la v7 y solo cambiaba a mano.
- El 22/12 se probó con 6 meses de producción una medida por **días mezclados**: cada día de un técnico es una ecuación
  (minutos del día = Σ unidades × minutos de cada tarea) y se resuelven cientos de días a la vez. Confirma la v7 en las tareas
  principales y no depende de cuándo se apunta.

## Decisión (responsable de IT, 22/12)

- **La tarea de cada hora calibra una vez al mes** por días mezclados (ventana del nivel, técnicos del Taller activos o no,
  días sin festivos, ausencias, glass ni horas extra, 5 % recortado por cada lado).
- **Ajuste con velocidad por técnico:** minutos del día = Σ unidades × minutos ÷ velocidad (NNLS para los minutos, mínimos
  cuadrados por técnico para la velocidad, media de velocidades 1).
- **La batería es la referencia y vale 1.** Puntos de una fila = minutos de su tarea ÷ minutos de una batería.
- **Una fila cambia sola solo si** no está a mano, tiene 40 unidades o más, su margen (remuestreo de días, semilla del mes)
  es de ±20 % o menos y se mueve 0,05 o más. Las calibrables: chasis, pantalla, tapa, cámara, puerto de carga, Face ID,
  digitalizador, otro y pulido.
- **Primero la calibración y después la igualación de glass**, el mismo día: glass se iguala con la tabla recién calibrada.
- **Lectura del texto:** puerto de carga y cámara escritos en un «otro» son su tarea (puerto a 1,2); vibrador es un «otro»;
  las faltas de abrir y cerrar se reconocen.

```mermaid
flowchart LR
    D[Días del Taller, 6 meses] --> R[Recorte del 5 % por cada lado]
    R --> A[Ajuste: minutos por tarea y velocidad por técnico]
    A --> B[Cociente con la batería]
    B --> M{¿40 casos, margen ≤ ±20 %,<br/>no a mano, se mueve ≥ 0,05?}
    M -->|sí| V[Valor vigente y del ERP = medido]
    M -->|no| G[Solo se guarda la medida]
```

## Por qué la batería y no minutos fijos

Una referencia en minutos (por ejemplo, 1 punto = 15 min) escondería la mejora del taller: si todos van más rápido, todos los
valores bajarían y los puntos por día no subirían. Con la batería de referencia, la tabla guarda las **proporciones** entre
tareas, y la mejora se ve en los puntos por día. Los minutos se enseñan en «Medido» para vigilarlos.

## Consecuencias

- **Las calibrables vuelven a tener valor del ERP y «×»**, como glass, marco y láser. Lo que alguien cambió a mano con la
  1.18.0 queda «a mano» al migrar, para que la calibración no lo pise.
- **Cada calibración recalcula el histórico** (nivel, objetivo y Estadísticas), como cualquier cambio de la tabla.
- **La columna «Medido»** explica cada fila: la medida, su margen, los casos y si se aplicó.
- **Migración aditiva:** dos columnas (`MEDIDO`, `MARGEN`) y una copia para la vuelta atrás.
- **`CalibracionFilas` (la de los huecos) se borra.**

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Seguir con la tabla v7 a mano | La tabla dejaría de seguir los cambios del taller (otra forma de trabajar, piezas nuevas) |
| Ajuste sin velocidad por técnico | Si una tarea la hacen sobre todo los más rápidos, saldría más barata de lo que es |
| Referencia en minutos fijos | Escondería la mejora del taller (arriba) |
| Aplicar también el par abrir + cerrar medido (~1,25) | Se quedan a mano en 0,375 cada uno: el par solo no se separa bien del resto |
| Un botón para relanzar la calibración | Fuera de alcance: se fuerza en preprod borrando `CALIBRACION_MES` |
````

- [ ] **Step 2: El módulo** (`D/docs/modulos/rendimiento-y-carga.md`)

1. Sustituir el párrafo que empieza por `**La primera hora tras el despliegue.**` (hasta `(`IGUALACION_GLASS`).`) por:

```markdown
**La primera hora tras el despliegue.** La tarea de cada hora hace la base inicial sola: **calibra** la tabla de puntos por
fila con los días mezclados de los últimos 6 meses (§6.1), iguala glass, marco y láser con la tabla recién calibrada (§6.2)
y calcula el nivel y el objetivo de cada técnico (§5). Las cifras de las dos pantallas cambian en esa hora por la
calibración, la igualación y el equipo único, y la coincidencia de la 1.15.0 con el programa externo (1 493 de 1 510) se
pierde. Se aceptó así (responsable de IT, 21/12 y 22/12). Lo puesto a mano manda y no se pisa: quien quiera conservar un
valor lo **fija a mano** nada más desplegar. El Log guarda los valores de antes y de después (`CALIBRACION_PUNTOS`,
`IGUALACION_GLASS`).
```

2. En §2, cambiar `` (`Niveles`, `CalibracionFilas`, `IgualacionGlass`, `Estimaciones`, `` por `` (`Niveles`, `CalibracionDias`, `Nnls`, `IgualacionGlass`, `Estimaciones`, ``.

3. En §2.1, sustituir el párrafo que empieza por `Un **«otro»** se lee por su observación` (hasta `cambiarlas es una versión.`) por:

```markdown
Un **«otro»** se lee por su observación (sin tildes y en minúsculas; gana la primera regla que encaja): «abrir» y «cerrar»
(también con faltas: «abri», «cerar», «cerrrar», siempre al principio de palabra), «laser», lavado, **cámara** («camara» o
«cam frontal», sin «lente»: es la tarea Cámara), altavoz, botonera, **puerto de carga** («puerto» o «carga», salvo «puerto
sim» y «puerto esim»: es la tarea Puerto de carga), tapa, calibrar batería, lente, flex, sensor, micrófono, «pulir» y
**vibrador** («vibr…», «taptic»). Todo lo que no es abrir, cerrar, láser, cámara, puerto de carga, tapa ni pulir puntúa como
«otro». Un «otro» que solo anota una pantalla rota es una **nota** (0 puntos); en un trabajo G, un «otro» que no es láser,
abrir ni cerrar vale 0 («otro refurbish»). La misma pieza en el mismo teléfono, técnico y día cuenta una vez; la cantidad no
multiplica. Las reglas de texto están en el código: cambiarlas es una versión.
```

4. En §5, en el diagrama:
   - sustituir la línea `    Note over S,D: sin calibración por tiempo (apagada el 22/12): la tabla de puntos por fila solo cambia a mano` por:

```
    alt sin calibración este mes (despliegue o día 1)
        S->>D: días mezclados (6 meses) → MEDIDO, MARGEN, MINUTOS, CASOS; PUNTOS y PUNTOS_ERP de las que pasan → CALIBRACION_MES
    end
```

   - cambiar `    alt sin igualación este mes (despliegue o día 1)` por `    alt mes calibrado y sin igualación`.

5. En §5, sustituir el punto que empieza por `- **No calibra (desde el 22/12).**` (tres líneas) por:

```markdown
- **La calibración, una vez al mes y la primera:** si `Parametro CALIBRACION_MES` no es el mes en curso, calibra (§6.1) y lo
  apunta al terminar. Si falla, no se apunta y se reintenta en una hora; mientras, la igualación espera, para medir siempre
  con la tabla calibrada. Siempre que lo intenta, avisa a la foto de las Estadísticas y rehace el mes.
```

6. En §5, en el punto `- **La igualación, una vez al mes:**`, cambiar `sin esperar a nada más` por `detrás de la calibración`.

7. En §5, cambiar `- El día 1 la tarea lee 6 meses dos veces (igualación y nivel; la estimación lee otros 6): medirlo en preprod.` por:

```markdown
- El día 1 la tarea lee 6 meses tres veces (calibración, igualación y nivel; la estimación lee otros 6). La calibración se
  midió con la copia de producción (objetivo: menos de 30 s); el total, medirlo en preprod.
```

8. En §6, sustituir la frase `En la de puntos por fila, desde el 22/12, **el ERP solo calcula glass, marco y láser** (§6.2); las demás filas se cambian a mano, sin «×».` por:

```markdown
En la de puntos por fila **el ERP calcula las calibrables** (§6.1) y glass, marco y láser (§6.2); batería (la referencia),
abrir, cerrar, revisión y las reglas se cambian a mano, sin «×».
```

9. Sustituir §6.1 entero (desde `### 6.1 Puntos por fila (`Dificultad_puntos`)` hasta antes de `### 6.2`) por:

````markdown
### 6.1 Puntos por fila (`Dificultad_puntos`) y calibración por días mezclados (`CalibracionDias`)

`PUNTOS` es siempre el vigente; `PUNTOS_ERP`, el último cálculo; `A_MANO`, si manda el puesto a mano; `MEDIDO`, `MARGEN`,
`MINUTOS`, `CASOS` y `CALCULADO_AT`, la última medida. Tres decimales.

**Cada mes, la tarea de cada hora calibra la tabla** (spec 2026-12-22;
[decisión](../decisiones/2026-12-22-calibracion-por-dias-mezclados.md)):

- **Días:** los de los técnicos del grupo Taller, activos o no, en la ventana del nivel (6 meses, desde el suelo), con
  horario ese día, sin festivos, sin días que no vino y sin días de glass. Minutos del día = horas de su horario × 60; lo
  anotado como hora extra no entra. Se quita el 5 % de días con menos y el 5 % con más puntos v7 por hora.
- **Unidades:** cada evento que no es extra es una unidad de su tarea (sin reglas de combinación). Otro + sin comentario van
  juntos; pulido + pulir; glass + marco; abrir + cerrar cuenta 1 en cada una. Lo que tiene menos de 40 unidades va a una
  columna común («pocas») que no da valor.
- **Ajuste:** minutos del día = Σ unidades × minutos de cada tarea ÷ velocidad del técnico. Se alterna NNLS
  (`Nnls`, Lawson–Hanson sobre la matriz de Gram) para los minutos y mínimos cuadrados por técnico para la velocidad, con la
  media de velocidades en 1.
- **Puntos:** minutos de la tarea ÷ minutos de una batería × valor de la batería (1), con dos decimales. La batería es la
  referencia y no cambia.
- **Margen:** 200 remuestreos de días con la semilla del mes (año × 100 + mes); mitad del intervalo del 5 % al 95 %, en %.
- **Con menos de 200 días o menos de 40 baterías** no se calibra ese mes (va al Log y no se toca nada).

| Fila calibrable (chasis, pantalla, tapa, cámara, puerto de carga, Face ID, digitalizador, otro, pulido) | Vigente | Del ERP |
|---|---|---|
| Menos de 40 unidades | igual | igual |
| Margen de más de ±20 % | igual | igual |
| Puesta a mano | igual | = medido |
| Se mueve menos de 0,05 | igual | igual |
| Se mueve 0,05 o más | = medido | = medido |

La medida se guarda siempre. Log: `CALIBRACION_PUNTOS` («Calibración por días mezclados: 288 días, batería 20,0 min. chasis
3,0 → 3,3; pantalla: margen; otro: a mano»). Glass, marco y láser los lleva la igualación (§6.2); abrir y cerrar (0,375
cada uno), la revisión y las reglas, a mano, sin «×».

```mermaid
flowchart TD
    A[Día 1: tarea de cada hora] --> B{¿CALIBRACION_MES = este mes?}
    B -->|no| C[Calibración: días mezclados → medida de cada fila]
    C --> D[Aplica las que pasan; guarda la medida; Log]
    D --> E[Apunta CALIBRACION_MES]
    C -->|falla| X[Se reintenta en una hora; la igualación espera]
    B -->|sí| F{¿Igualación este mes?}
    E --> F
    F -->|no| G[Igualación de glass con la tabla calibrada]
    F -->|sí| H
    G --> H[Aviso a la foto de Estadísticas y rehacer el mes]
```

En la pestaña, la columna **«Medido»** la escribe el servidor:
- batería: «referencia · 1 punto = 20,5 min · 3.175 casos»;
- calibrable aplicada: «medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01»;
- calibrable igual: «… · igual»;
- poco precisa: «medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica»;
- con pocos casos: «pocos casos (12; hacen falta 40)»;
- a mano: «medido 0,92 · ±12 % · manda el valor a mano»;
- antes de la primera calibración: «se mide el día 1 con los días de trabajo»;
- glass, marco y láser: lo de la igualación;
- abrir, cerrar y revisión: «a mano».

Al guardar se rehace el mes. Log: `PUNTOS_FILA`, con la clave, el antes y el después.

**Antes (hasta el 22/12):** la calibración por huecos entre teléfonos (`CalibracionFilas`) medía cuándo apuntan los técnicos
y no lo que cuesta cada tarea; se apagó
([decisión](../decisiones/2026-12-22-calibracion-por-tiempo-apagada.md)) y su código se borró con esta versión.
````

10. En §7, detrás de la tabla, añadir:

```markdown
**Calibración por días mezclados** (`sql/migracion-calibracion-dias.sql`, aditiva, antes del servidor):
- copia `Dificultad_puntos_antes_cal`, que se llena una sola vez;
- columnas `MEDIDO DECIMAL(5,3)` y `MARGEN DECIMAL(5,1)`;
- puerto de carga de 1,5 a 1,2 si seguía en la v7; si no, se queda con su valor y pasa a mano;
- las calibrables en su v7, con valor del ERP; las cambiadas con la 1.18.0, a mano;
- se borran los minutos y casos de la calibración por tiempo.

Se puede relanzar mientras el servidor nuevo no haya calibrado. Vuelta atrás: `sql/vuelta-atras-calibracion-dias.sql`,
con el servidor nuevo parado. Devuelve todas las filas desde la copia, borra `CALIBRACION_MES`, quita las dos columnas y
renombra la copia a `Dificultad_puntos_cal_devuelta`. En preprod, la primera calibración se fuerza borrando
`CALIBRACION_MES`.
```

11. En §9, cambiar `  2. **Puntos por fila:** la tabla (§6.1), las reglas, la calculadora y el registro de cambios.` por:

```markdown
  2. **Puntos por fila:** la tabla (§6.1) con la columna «Medido» que explica cada fila (en el móvil se parte en líneas),
     las reglas, la calculadora y el registro de cambios.
```

12. En §10, añadir estas filas al final de la tabla:

```markdown
| Una fila calibrable cambió de valor | Su «Medido» y el `CALIBRACION_PUNTOS` del mes: días, minutos de una batería, antes y después |
| Una fila calibrable no se aplica nunca | «Medido»: pocos casos (menos de 40) o poco preciso (margen de más de ±20 %). Es lo esperado: se queda la de antes |
| El día 1 no se igualó glass | La calibración falló (log del servidor): la igualación espera a que se calibre; se reintenta cada hora |
```

13. En §11:
    - cambiar `` `rendimiento/{NivelesTest,CalibracionFilasTest,IgualacionGlassTest,CargaPuntosTest}` `` por `` `rendimiento/{NivelesTest,CalibracionDiasTest,NnlsTest,IgualacionGlassTest,CargaPuntosTest,MigracionCalibracionDiasTest}` ``;
    - cambiar `pendiente vuelve al cerrar; fijar a mano glass (la que tiene valor del ERP) y quitarlo;` por `pendiente vuelve al cerrar; fijar a mano glass y chasis (tienen valor del ERP) y quitarlo; los textos de «Medido»;`.

14. En §12, añadir al final:

```markdown
- La calibración mide proporciones con la batería, no personas: la velocidad de cada técnico se calcula, pero no se enseña.
- «Otro» tiene un solo valor: con los datos de hoy no se distinguen altavoz, botonera, vibrador…
- Las reglas de combinación (50 %, 0,25, topes) no se recalibran.
- No hay botón para relanzar la calibración: se fuerza borrando `CALIBRACION_MES`.
```

- [ ] **Step 3: El spec de la carga por puntos**

En `D/docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md`:

1. Encima de la línea `> **22/12: la calibración por tiempo está apagada** (Imad; decisión`, añadir:

```markdown
> **Después (22/12): la calibración vuelve, por «días mezclados»**, en una versión propia justo detrás de esta. Spec
> [`2026-12-22-calibracion-dias-mezclados-design.md`](2026-12-22-calibracion-dias-mezclados-design.md) y decisión
> [`2026-12-22-calibracion-por-dias-mezclados.md`](../../decisiones/2026-12-22-calibracion-por-dias-mezclados.md). Lo de
> abajo cuenta por qué se apagó la de tiempo.
>
```

2. Cambiar `` `CalibracionFilas` (§10.1; sin uso desde el 22/12) `` por `` `CalibracionFilas` (§10.1; sin uso desde el 22/12 y borrada con la calibración por días mezclados, `CalibracionDias`) ``.

- [ ] **Step 4: Comprobar**

Run: `cd D && grep -n "CalibracionFilasTest\|No calibra (desde el 22/12)\|sin calibración por tiempo (apagada" docs/modulos/rendimiento-y-carga.md`
Expected: sin líneas.

- [ ] **Step 5: Commit**

```bash
cd C:/Users/dev/Documents/wt/docs-calibracion-dias && git add docs/modulos/rendimiento-y-carga.md docs/decisiones/2026-12-22-calibracion-por-dias-mezclados.md docs/superpowers/specs/2026-12-17-carga-por-puntos-design.md && git commit -m "docs(rendimiento): calibracion por dias mezclados en el modulo, su decision y el enlace desde el spec de la carga por puntos"
```

---

### Task 17: Comprobación final

**Files:** ninguno.

- [ ] **Step 1: Servidor entero**

Run: `cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && mvn -q test`
Expected: sin `FAIL` ni `ERROR`, código 0.

- [ ] **Step 2: Web**

Run: `cd C:/Users/dev/Documents/wt/web-calibracion-dias && npx tsc -b && npx eslint . && VITEST_MAX_WORKERS=3 npx vitest run src/modules/estadisticas`
Expected: `tsc` y `eslint` sin salida; Vitest en verde.

- [ ] **Step 3: Nada privado en lo que se va a subir**

Run:
```bash
cd C:/Users/dev/Documents/wt/servidor-calibracion-dias && git status --short && git log --oneline dev_carga_puntos..HEAD && git diff dev_carga_puntos..HEAD | grep -nEi "Apuntes|replay|CAL_TALLER|CAL_CORTOS" || echo "limpio"
cd C:/Users/dev/Documents/wt/web-calibracion-dias && git status --short && git log --oneline dev_carga_puntos..HEAD
cd C:/Users/dev/Documents/wt/docs-calibracion-dias && git status --short && git log --oneline -5
```

Expected:
- `git status` vacío en los tres;
- los commits de este plan;
- «limpio».

Comprobar a ojo que ningún commit lleva nombres de personas, ID de técnicos ni datos de la empresa.

- [ ] **Step 4: Avisar y parar**

Informe al responsable de IT:
- ramas y commits de **S**, **W** y **D**;
- resultado de la repetición con la copia de producción (Task 12): cocientes y tiempo, sin nombres. Va en la nota privada.

Pendientes que **no** se hacen sin su OK:
- push, merge, tags y número de versión (reservarlo en `Apuntes/versiones.md`);
- el guion de preprod:
  - migración, servidor y web;
  - primera calibración forzada borrando `CALIBRACION_MES`;
  - Log, «Medido», igualación detrás y Estadísticas rehechas;
  - la E2E de la Task 15.
- Si el merge a medias de `web-carga-puntos` (Task 0) ya se confirmó, hay que traer `dev_carga_puntos` a `dev_calibracion_dias` antes de preprod. Eso también va con su OK.

---

## Self-review

**Cobertura del spec:**

| Spec | Tarea |
|---|---|
| §2 decisiones 1-3 (días, velocidad, batería = 1) | 3, 4, 5 |
| §2.4 y §4 (40 casos, ±20 %, 0,05, a mano) | 5 (`decidir`), 9 (`calibrar`) |
| §2.5 (calibrables) | 3 (`CALIBRABLES`), 9 (`calculaElErp`) |
| §2.6 (otro lo calibra el sistema) | 3, 9 |
| §2.7 y §7 (calibración → igualación → rehacer) | 9 (`tareaHoraria`) |
| §2.8 y §5 (texto) | 6 |
| §2.9 (tapa a mano en un otro, igual) | 6 (no se toca la regla `tapa`) |
| §2.10 (abrir y cerrar a mano) | 3 (no calibrables), 7 |
| §2.11 (recalcula el histórico) | 9 (`cambioTabla` → `rehacerMes` y aviso a la foto) |
| §3.1-§3.3 (ventana, equipo, días, unidades, recorte, 200 días) | 3, 5, 9 (`tallerConInactivos`) |
| §3.4 (NNLS, Gram, 0,01 %, 200 vueltas) | 2, 4 |
| §3.5 (dos decimales, 200 remuestreos, semilla, < 30 s) | 5, 12 |
| §4 (medida siempre; Log) | 8, 9 |
| §6 (migración y vuelta atrás) | 7 |
| §8 (Medido, «×», reconoce, móvil, prototipo) | 1, 6, 10, 13, 14 |
| §9.1 (unitarias) | 2-10 |
| §9.2 (copia de producción) | 12 |
| §9.3 (preprod) | 15 (E2E lista); el guion, fuera de este plan (Task 17 Step 4) |
| §10 (servidor, `CalibracionFilas` fuera, API) | 2-11 |
| §11 (despliegue) | 7, 16 (doc); el despliegue, fuera de este plan |

**Ambigüedades del spec resueltas aquí** (si no valen, se cambian antes de la tarea que toca):
1. **Cámara:** se mira detrás de lavado/limpieza y antes de las reglas. «flex camara» y «camaras face id calibracion» son Cámara; «lavado camara» sigue siendo lavado.
2. **Faltas de abrir y cerrar:**
   - abrir: `contains("abrir")` o `\babrir*\b` («abri», «abrirr»);
   - cerrar: `contains("cerrar")` o `\bcer+ar` («cerar», «cerrrar»);
   - no entran «fabricante», «encerar», «cerrado» ni «abrillantar».
3. **Vibrador:** se mira detrás de las reglas: «flex vibrador» sigue siendo «flex» (las dos son «otro»).
4. **Glass, en un otro:** un «otro» de glass con puerto o cámara sigue siendo «otro refurbish».
5. **Unidades:** las 40 unidades se cuentan en los días que quedan tras el recorte.
6. **Días de glass:** un día solo se quita si es de glass (`DiaDeLinea` = GLASS). Los mixtos y los que `DiaDeLinea` no clasifica entran.
7. **Si la calibración falla**, la igualación espera, y se reintentan las dos en una hora. Cualquier intento de calibrar avisa a la foto de las Estadísticas y rehace el mes.
8. **Límites de las columnas:** `MEDIDO` ≤ 99,99 y `MARGEN` ≤ 999,9 (NaN o infinito → 999,9). Una batería medida en 0 da el motivo «la batería no se pudo medir».
9. **«aplicado el dd/MM» o «igual»:** se mira si `PUNTOS_ERP` = `MEDIDO`, y la fecha es la de la última medida. Una medida «igual» que coincide justo con el valor del ERP se lee «aplicado».
10. **Migración:**
    - relanzable mientras no se haya calibrado;
    - borra los minutos y casos de la calibración por tiempo;
    - las calibrables a mano quedan con la v7 como valor del ERP;
    - no borra `CALIBRACION_MES`: en preprod se borra a mano.
11. **Vuelta atrás:** devuelve todas las filas desde la copia, también glass, marco y láser.
12. **`Valores.v7()`** sigue con el puerto de carga en 1,5 (la v7 de referencia). El 1,2 está en la base y en `crear_bd.sql`.
13. **Columna «Medido» en el escritorio:** va con `whitespace-normal` en todas las filas. Es la única diferencia aceptada en las capturas.
