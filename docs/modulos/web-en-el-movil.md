# La web en el móvil

Desde la **1.6.0** la web se puede usar en el móvil. Se adapta **por fases**: la fase 0 deja la base común (menú, ventanas,
paneles flotantes) y después se adapta una pantalla por versión. En el ordenador no cambia nada.

## Cómo se decide qué se ve

```mermaid
flowchart TD
    A[Ancho de la pantalla] -->|768 px o más| B[Escritorio: columna lateral, ventanas centradas, panel de carga arrastrable]
    A -->|menos de 768 px| C[Móvil]
    C --> D[Barra con ☰ → menú lateral con los grupos de la columna]
    C --> E[Ventanas a pantalla completa, con la ✕ fija arriba a la derecha]
    C --> F[Paneles flotantes al ancho de la pantalla, sin arrastrar]
    C --> G{¿Pantalla adaptada?}
    G -->|sí| H[Su vista del móvil: filtros, tarjetas…]
    G -->|todavía no| I[Se desplaza de lado dentro de la página]
```

## Decisiones

| Decisión | Por qué |
|---|---|
| Frontera en 768 px (`md` de Tailwind) | Los ordenadores del taller, también los de menos resolución, están por encima |
| Solo clases `max-md:` y elementos `md:hidden` | El CSS del escritorio no se toca: no puede cambiar |
| Enfoque C: clases para lo común y vistas propias solo para las tablas pesadas | Sin duplicar código salvo donde una tabla no se puede usar en el móvil |
| El menú reutiliza `GrupoLateral` de la columna | Lo que cambie en la columna cambia en el menú |
| En el móvil el panel de carga y su pastilla no se arrastran (y no se guarda posición) | Van fijos abajo a todo el ancho; arrastrar con el dedo estorba |
| Prueba visual de escritorio con 0 píxeles de diferencia, en cada versión | Garantía de que el ordenador no cambia; las capturas, fuera del repo |

## Regla para cada versión

1. Lo que use los componentes comunes (menú, ventanas) ya sirve en el móvil.
2. Pantallas no adaptadas: no se puede empeorar; nada de anchos fijos nuevos sin su `max-md:`.
3. Pantallas adaptadas y nuevas: cada spec lleva su línea «En el móvil: …».
4. La prueba visual de escritorio se pasa en cada versión.

## Pantallas adaptadas

| Pantalla | Versión |
|---|---|
| (ninguna todavía; la 1.6.0 deja la base común) | — |

## Dónde está

- Menú: `src/app/shell/MenuMovil.tsx` (y `GrupoLateral` en `SubNav.tsx`).
- Ventanas: `src/shared/ui/dialog.tsx`.
- API falsa para las pruebas locales: `tests/local/apiFalsa.ts`.
- Pruebas: `tests/local/movil-base.spec.ts` (móvil, 390×844) y `tests/local/escritorio-intacto.spec.ts` (escritorio: 45
  capturas, 15 por ancho: 10 pantallas, columna plegada, una ventana, panel de carga abierto y minimizado, y panel de
  notificaciones). Las capturas de referencia están fuera del repo, en la carpeta que indica `ESCRITORIO_REF`.
- Spec: `docs/superpowers/specs/2026-12-14-movil-fase0-design.md`.
