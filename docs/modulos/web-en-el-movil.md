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
| La vista del móvil depende del **ancho** (< 768 px), no del aparato (decisión del 14/12) | Una ventana de escritorio a media pantalla o con zoom alto también recibe la vista del móvil. «Solo pantalla estrecha y táctil» se ofreció y no se eligió |
| Solo clases `max-md:` y elementos `md:hidden` | El CSS del escritorio no se toca: no puede cambiar |
| Enfoque C: clases para lo común y vistas propias solo para las tablas pesadas | Sin duplicar código salvo donde una tabla no se puede usar en el móvil |
| El menú reutiliza `GrupoLateral` de la columna | Lo que cambie en la columna cambia en el menú |
| En el móvil el panel de carga y su pastilla no se arrastran (y no se guarda posición) | Van fijos abajo a todo el ancho; arrastrar con el dedo estorba. En el móvil quedan por debajo de las ventanas, para no tapar sus botones (en el escritorio, por encima) |
| Prueba visual de escritorio con 0 píxeles de diferencia, en cada versión | Garantía de que el ordenador no cambia; las capturas, fuera del repo |

## Regla para cada versión

1. Lo que use los componentes comunes (menú, ventanas) ya sirve en el móvil.
2. Pantallas no adaptadas: no se puede empeorar; nada de anchos fijos nuevos sin su `max-md:`.
3. Pantallas adaptadas y nuevas: cada spec lleva su línea «En el móvil: …».
4. La prueba visual de escritorio se pasa en cada versión.

## Pantallas adaptadas

| Pantalla | Versión |
|---|---|
| Pendientes de los técnicos (Reparaciones, Glass, Pulidos): tarjetas, hoja «⋯» (`HojaAcciones`), barra de Pulidos | 1.9.0 |
| Formulario de reparación (Añadir y Editar): lista de componentes que se abren (`LineaComponente`), cabecera y zona de guardar fijas, opciones de los combos a 44 px | 1.14.0 |
| Estadísticas › Carga por puntos (pestañas en desplegable, tablas con la columna del técnico fija), ventana del reloj ⏱ con el calendario de días que no viene, fila «Ausente» del panel (ver [rendimiento-y-carga.md](rendimiento-y-carga.md)) | carga por puntos |

## Dónde está

- Menú: `src/app/shell/MenuMovil.tsx` (y `GrupoLateral` en `SubNav.tsx`).
- Ventanas: `src/shared/ui/dialog.tsx` (la ✕ fija arriba a la derecha: `max-md:fixed`; sin animación de zoom en el móvil).
- Frontera en JavaScript: `src/shared/lib/movil.ts` (`esMovil()` y, desde la 1.9.0, el hook `useEsMovil()`, que vuelve a
  pintar al girar el móvil: la pantalla pinta la tabla o las tarjetas, nunca las dos).
- Hoja de acciones desde abajo (el «⋯» de las tarjetas): `src/shared/ui/HojaAcciones.tsx` (1.9.0).
- Barras fijas abajo: llevan `data-barra-inferior`; con una en pantalla, la pastilla «Carga» sube encima (`PanelCarga.tsx`).
- API falsa para las pruebas locales: `tests/local/apiFalsa.ts` (con sesión de técnico o supertécnico y pendientes
  inventados en `tests/local/pendientesFalsos.ts`).
- Pruebas: `tests/local/movil-base.spec.ts` y `tests/local/movil-pendientes.spec.ts` (móvil, 390×844; el desborde se mide
  en `main`) y `tests/local/escritorio-intacto.spec.ts` (escritorio: 66 capturas desde la 1.14.0, 22 por ancho: lo de la
  1.6.0 más las pestañas de Pendientes con filas y Pulidos como supertécnico y el formulario de reparación abierto). Las capturas de referencia están fuera del
  repo, en la carpeta que indica `ESCRITORIO_REF`.
- Formulario de reparación (1.14.0; se hizo como 1.12.0, se renumeró a 1.13.0 el 17/12 y a 1.14.0 el 19/12, cuando la 1.13.0 fue el color de la cuenta): `VistaMovilFormulario` y `LineaComponente` (`src/modules/taller/formulario/`; el estado de qué líneas están abiertas es `lineasAbiertas` y la marca/clase por estado de la fila, `presentacionFila`, se comparte con la tabla del escritorio); `ComboNavy` con la opción `grande` (en el móvil el botón y las filas de la lista a 44 px); prueba `tests/local/movil-formulario.spec.ts` y, en `escritorio-intacto.spec.ts`, 66 capturas (22 por ancho: el formulario abierto y con una pieza elegida).
- API falsa: lo del armazón responde datos vacíos válidos y lo de cada pantalla 404; `esperarCarga` acepta los diálogos «Error».
- Specs: `docs/superpowers/specs/2026-12-14-movil-fase0-design.md` (1.6.0),
  `docs/superpowers/specs/2026-12-15-movil-pendientes-design.md` (1.9.0) y
  `docs/superpowers/specs/2026-12-15-movil-formulario-design.md` (1.14.0).

## Huecos conocidos y pruebas en preproducción

- Ventanas con su propia ✕ (`FormularioReparacion`, `DialogoDescripcionSolicitud`, `CambiarPasswordDialog`): sin la ✕ fija.
- Panel de notificaciones con pestañas de alto fijo: mirarlo apaisado.
- La prueba visual de escritorio no tiene pantalla con filas de tabla: añadir una antes de la fase 1.
- Con un móvil en preproducción: ventana con el panel de carga abierto y minimizado; notificaciones apaisado; rastro del IMEI y
  aviso breve; `FormularioReparacion` desplazado; barra superior con «NSYS sin datos».
