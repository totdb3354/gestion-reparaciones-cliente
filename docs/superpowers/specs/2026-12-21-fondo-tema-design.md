# 1.13.1 Color de la cuenta: el fondo de las pantallas también

Fecha: 21/12/2026 · Ramas: `docs_fondo_tema` en la raíz (worktree `wt/docs-fondo-tema`); `dev_fondo_tema` en la web
(worktree `wt/web-fondo-tema`, desde `main` `3ee3139` = 1.13.0). Número 1.13.1 reservado en `Apuntes/versiones.md` (arreglo:
tercer campo, no mueve la 1.14.0, la 1.15.0 ni la 1.16.0). Prototipo aprobado (opción B):
[`assets/2026-12-21-fondo-tema-prototipo.html`](assets/2026-12-21-fondo-tema-prototipo.html).

## Por qué

La 1.13.0 ([spec](2026-12-18-color-cuenta-design.md)) cambia la barra, los botones y la selección, pero el fondo gris de las
pantallas (`fondo-vista`, `#DDE1E7`) es el mismo para todos. Es un gris azulado pensado para el azul marino: con verde,
granate o berenjena desentona (Imad, 21/12).

## Decisiones (Imad, 21/12)

| Decisión | |
|---|---|
| Qué fondo | Solo `fondo-vista`, el que hay detrás de las tablas |
| Intensidad | Opción B del prototipo: algo más de color que un simple toque |
| Azul marino | Se queda en `#DDE1E7`: quien no ha elegido color no ve ningún cambio |
| Número | 1.13.1, arreglo |

## Los fondos

Misma claridad que el gris de hoy y el matiz del color de la barra.

| Id | Hoy | 1.13.1 |
|---|---|---|
| `azul` | `#DDE1E7` | `#DDE1E7` (sin bloque, sin cambio) |
| `verde` | `#DDE1E7` | `#D9EBE4` |
| `petroleo` | `#DDE1E7` | `#D9E9EB` |
| `granate` | `#DDE1E7` | `#EBD9DE` |
| `berenjena` | `#DDE1E7` | `#E4D9EB` |
| `grafito` | `#DDE1E7` | `#DCDFE4` |

## Qué cambia y qué no

- **Cambia:** `src/shared/styles/colores-cuenta.css`. Cada uno de los 5 bloques `:root[data-tema='…']` añade
  `--color-fondo-vista`. Todo lo que pinta `bg-fondo-vista` lo coge solo: el fondo de las pantallas (`AppLayout`), la página
  de error (`ErrorRuta`), los diálogos grandes de Pedidos (`DialogoPedidoBase`, `DialogoAlmacen`), el de asignar trabajos
  (`AsignarTrabajosDialog`) y el hover del menú «⋮» de los bloques de Pedidos.
- **No cambian:** el fondo de Gestión (`fondo-gestion`), el del login (`fondo-login`, sin sesión siempre es azul), el de
  los diálogos pequeños (`fondo-input`), las tablas, los colores de estado ni el texto.
- Solo web: ni servidor ni migración.

**En el móvil:** cambia lo mismo que en el escritorio (el mismo token); no se toca la maquetación.

## Pruebas

- `src/shared/tema/colores.test.ts`: cada color menos el azul tiene `--color-fondo-vista` en su bloque, y es distinto de
  `#DDE1E7`.
- Prueba visual en local con Playwright: captura de la pantalla con cada uno de los 6 colores; con el azul, 0 píxeles de
  diferencia con la 1.13.0.

## Subida

- Sin preproducción: el cambio es solo CSS (5 líneas) y preproducción está ocupada por el móvil (1.14.0 + 1.16.0) desde el
  21/12. Mismo criterio que la 1.12.0.
- A producción solo el nginx (web), en horario: el corte es de segundos, no se añade nada a la base y la vuelta atrás es
  volver a la web anterior. Guion `Apuntes/prod-v1131.md`.
- La rama del móvil (`dev_movil_stock`) trae `main` antes de su merge, como siempre: no hay conflicto (no toca
  `colores-cuenta.css`).
