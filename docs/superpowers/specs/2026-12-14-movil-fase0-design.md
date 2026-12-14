# Móvil, fase 0: la base común para usar la web en el móvil

Fecha: 14/12/2026 · Versión: **1.6.0** (reservada en `Apuntes/versiones.md`; Imad decide el 14/12 dársela a esta; las incidencias de FoneAI
se quedan sin número hasta que vayan a salir) ·
Ramas: `dev_movil_fase0` en la web; `docs_movil_fase0` en la raíz. Decidido con Imad el 14/12 (enfoque **C**).
Prototipo **aprobado el 14/12**: [assets/2026-12-14-movil-fase0-prototipo.html](assets/2026-12-14-movil-fase0-prototipo.html).
En el móvil, las ventanas se desplazan enteras (los botones quedan al final, apilados); botones fijos abajo, si hacen falta,
irán en la fase de cada pantalla. El aviso breve puede tapar unos segundos el panel de carga, como hoy en el ordenador.

## Por qué

Todo el mundo puede acabar usando el ERP desde el móvil. La web es React + Tailwind y ya lleva
`<meta name="viewport" content="width=device-width">`, así que se abre en el móvil, pero está hecha solo para escritorio:

- casi nada se adapta al ancho (19 de 382 ficheros `.tsx` usan prefijos `sm:`/`md:`, casi todos en el login y en los diálogos);
- muchos anchos fijos en píxeles (`w-[420px]`, `w-[520px]`, `min-w-[280px]`…) que no caben en unos 390 px;
- la columna lateral (`SubNav`, 200 px) se come media pantalla;
- las tablas son anchas (`TablaFilas` de Pedidos tiene `min-w-[925px]`).

La condición de Imad: **la vista de ordenador, que ya funciona, no se puede tocar de ninguna manera**. Y se hace **poco a poco**.

## Opciones que se miraron

| Opción | Qué era | Decisión |
|---|---|---|
| A · Solo clases `max-md:` | Se añaden clases que solo actúan por debajo de 768 px; sin duplicar código | Se queda corta en las tablas pesadas |
| B · Pantallas móviles aparte | `PedidosMovil` junto a `PedidosPage`, con la misma lógica y los mismos datos | Mucho código doble y cada cambio se hace dos veces |
| **C · Mezcla** | A para lo común (menú, barra, diálogos, filtros, formularios) y B solo para las tablas pesadas, que en el móvil serán tarjetas o listas | **Elegida** |

## Fases

- **Fase 0 (esta, 1.6.0):** menú y barra superior, ventanas y paneles flotantes, más la prueba visual de escritorio. Al
  terminarla, el ERP ya se puede usar en el móvil: se entra, se navega por todo y las ventanas caben. Las tablas se desplazan
  de lado dentro de su caja.
- **Fases siguientes:** una pantalla por versión, empezando por la que más se use. En cada una: su barra de filtros, sus anchos
  fijos y, si es una tabla pesada, su vista de tarjetas (opción B).

**Fuera de la fase 0:** las barras de filtros (cada pantalla tiene la suya: Pedidos, Stock, Logs, Usuarios…; no hay
componente común), las tablas en tarjetas y los anchos fijos dentro de cada pantalla.

## La frontera: 768 px

Todo lo nuevo va con el prefijo **`max-md:`** de Tailwind 4, que solo se aplica por **debajo de 768 px** de ancho. Los
ordenadores del taller, también los de menos resolución, están siempre por encima. Las clases de escritorio que ya existen
**no se tocan**, solo se añaden otras, así que el CSS de escritorio no cambia.

**Decisión (Imad, 14/12): la vista del móvil depende del ANCHO (< 768 px), no del aparato.** Una ventana de escritorio a media
pantalla o con mucho zoom también recibe la vista del móvil. Se ofreció «solo pantalla estrecha y táctil» y no se eligió. En el
JavaScript la frontera es una sola (`src/shared/lib/movil.ts`, `(width < 48rem)`, la misma que `max-md`).

En Tailwind 4 una utilidad con variante va detrás de la que no la lleva, así que `max-md:w-full` gana a un `w-[420px]` del
mismo elemento sin tener que quitarlo. Solo hace falta `!` (`max-md:!left-2`) donde la posición la pone JavaScript con
`style` (el panel de carga).

## Qué se ve en el móvil (por debajo de 768 px)

### Menú y barra superior

- La **columna lateral** (`SubNav`) no se ve (`max-md:hidden`).
- En la **barra superior** (`TopBar`) aparece a la izquierda un botón **☰** (`md:hidden`, con `aria-label="Abrir el menú"`).
  Hay menos margen (`max-md:px-3`) y el logo es algo más pequeño. Siguen el aviso NSYS, la campana y el usuario. El texto
  «Gestión de Stock y Reparaciones V.x» ya se oculta hoy por debajo de `md`.
- El ☰ abre un **panel lateral** desde la izquierda, sobre la página y con un fondo oscuro, con **los mismos grupos y enlaces**
  que la columna. Reutiliza `GrupoLateral` y `EnlaceLateral` de `SubNav.tsx` tal cual, con la columna siempre abierta
  (`plegada = false`). Lo que se cambie en la columna cambia también en el panel.
- Los grupos se pliegan y despliegan como en la columna, y se recuerdan en las mismas preferencias (`preferencias.ts`).
- El panel se cierra al tocar un enlace, al tocar fuera, con la ✕ y con Escape. Se hace con el
  `Dialog` de Radix, así que el foco y la accesibilidad los resuelve él.
- Si el ancho pasa de 768 px con el panel abierto (al girar una tableta), el panel se cierra.

### Ventanas (diálogos)

- En `shared/ui/dialog.tsx`, `DialogContent` lleva clases `max-md:` para ocupar **la pantalla entera**: sin centrar ni
  trasladar, sin bordes redondeados, ancho y alto completos (`h-dvh`), con desplazamiento por dentro (`overflow-y-auto`).
- Como todas las ventanas de la web pasan por `DialogContent` (es el único fichero que usa el `Dialog` de Radix), esto arregla
  todas a la vez, también las que declaran `w-[420px]` o `w-[520px]`.
- La ✕ de cerrar queda arriba a la derecha y siempre visible: `max-md:fixed` (no se va al desplazar), y la ventana lleva
  `max-md:translate-none` para que la ✕ fija se mida contra la pantalla y no contra la ventana. En el móvil no hay animación de
  zoom al abrir.

### Lo que flota sobre la pantalla

| Elemento | Hoy | En el móvil |
|---|---|---|
| Panel de carga de técnicos (`PanelCarga`, 440 px, se arrastra) | Posición puesta por JS (`style`) | Anclado abajo a todo el ancho, con 8 px de margen (`max-md:!left-2 !right-2 !bottom-2 !top-auto !w-auto`); no se arrastra ni guarda ancla; una sola zona de desplazamiento; queda **por debajo** de las ventanas abiertas (en el escritorio va por encima, como siempre) |
| Barra minimizada del panel de carga | Posición puesta por JS | Abajo a la derecha, con 8 px de margen; no se arrastra y queda por debajo de las ventanas abiertas |
| Rastro del IMEI (`PanelRastro`, `min-w-[380px]`) | Lateral derecho | A todo el ancho (`max-md:w-full max-md:min-w-0`) |
| Aviso breve (`AvisoBreve`, `min-w-[320px]`) | Abajo centrado | `max-md:min-w-0`, con el ancho de la pantalla menos el margen |
| Panel de notificaciones (`PanelNotificaciones`, 480 px) | Posición puesta por JS (`style`) bajo la campana | `max-md:!left-2 !right-2 !w-auto`, con menos relleno |
| Saludo «Hola, …» del menú de usuario | Al lado del icono | Solo el icono (`max-md:sr-only`: el lector de pantalla lo sigue leyendo) |

### Contenido de las pantallas aún no adaptadas

`<main>` lleva `max-md:overflow-x-auto`: en el móvil, lo que no cabe se desplaza de lado dentro de `main`, y la barra superior
no se mueve. Así la página entera nunca se desborda.

## La garantía para el ordenador: prueba visual de escritorio

- Prueba nueva **`tests/local/escritorio-intacto.spec.ts`**, con la API falsa por `page.route` que ya usan las pruebas locales
  (datos inventados).
- Saca capturas a **1280, 1366 y 1920 px** de ancho (45 en total, 15 por ancho) de: 10 pantallas con el rol admin (Historial, Asignaciones,
  IMEIs, Stock actual, Compras, Stock de teléfonos, Pedidos, Clientes, Usuarios, Logs) con la columna abierta; la columna plegada;
  una ventana abierta; el panel de carga abierto y minimizado; el panel de notificaciones.
- Las capturas de referencia se generan con **la versión anterior** (un worktree de `main` antes del cambio, con
  `--update-snapshots`), y la rama tiene que dar **0 píxeles de diferencia** (`maxDiffPixels: 0`). Mismo PC y mismo Chromium,
  así que la comparación es exacta.
- Las imágenes **no se suben al repositorio** (es público): van a la carpeta de la variable `ESCRITORIO_REF`, fuera del repo
  (`snapshotPathTemplate` en `playwright.local.config.ts`). La cabecera de la prueba dice cómo sacar la referencia desde un tag.
- La API falsa: lo que el armazón pide en segundo plano (avisos, contadores del menú, indicador NSYS, asignaciones, carga de
  técnicos) responde con datos válidos y vacíos; lo propio de cada pantalla responde 404, para que pinte su barra, columna,
  filtros y cabeceras con su estado vacío o de error, siempre igual. El 404 abre el diálogo global «Error»: `esperarCarga` lo
  acepta y falla si queda alguno. Reloj fijo. La referencia se regeneró desde el commit anterior a cualquier cambio de interfaz. El texto de la versión va tapado (`mask`), porque cambia en cada entrega.
- El aviso breve no entra en la prueba visual (sale y se va solo); sus clases del móvil no cambian el escritorio.
- Si cambia un solo píxel en el ordenador, la versión **no se publica** hasta entender por qué.

## Pruebas del móvil

En **`tests/local/movil-base.spec.ts`**, a **390 × 844**, con la API falsa:

- no se ve la columna lateral y sí el ☰;
- el ☰ abre el panel con los grupos del rol; tocar un enlace navega y cierra el panel; Escape lo cierra;
- una ventana abierta ocupa la pantalla entera (su caja mide lo mismo que la ventana del navegador);
- en las pantallas principales, la página no se desborda de lado (`document.documentElement.scrollWidth <= innerWidth`); las
  tablas sí pueden desplazarse dentro de su caja;
- con una ventana abierta, el panel de carga (abierto y minimizado) queda por debajo y no tapa sus botones; la pastilla no se
  arrastra ni guarda posición;
- la barra superior cabe con el aviso «NSYS sin datos»;
- el panel de carga (abierto y minimizado) y el de notificaciones caben dentro de la pantalla. El rastro del IMEI y el aviso
  breve necesitan datos de una pantalla para salir: se comprueban a mano en preproducción, con un móvil.

Además, las pruebas unitarias de `TopBar` y `SubNav` que ya existen tienen que seguir pasando sin cambios. Para el panel
nuevo se añaden pruebas de abrir, cerrar al navegar y grupos plegados compartidos.

## Huecos conocidos, para las fases siguientes

- Las ventanas con su propia ✕ (`showCloseButton={false}`: `FormularioReparacion`, `DialogoDescripcionSolicitud`,
  `CambiarPasswordDialog`) no reciben la ✕ fija.
- El panel de notificaciones tiene pestañas de alto fijo: mirarlo en un móvil apaisado.
- La prueba visual de escritorio no tiene ninguna pantalla con filas de tabla: añadir una antes de la fase 1.

## Lista para probar con un móvil en preproducción

- Una ventana abierta con el panel de carga abierto y con él minimizado.
- El panel de notificaciones, también apaisado.
- El rastro del IMEI y el aviso breve.
- `FormularioReparacion` desplazado hacia abajo.
- La barra superior con «NSYS sin datos».

## Cómo se trabaja (proceso)

1. ~~Prototipo HTML~~ hecho y aprobado (14/12), en `docs/superpowers/specs/assets/`.
2. **Antes de tocar código:** generar la referencia de escritorio con `main` (1.5.x).
3. Rama `dev_movil_fase0` en la web, `npm run check` en verde, prueba visual de escritorio a 0 y pruebas del móvil en verde.
4. Preproducción con turno en `Apuntes/versiones.md`; se prueba con un móvil de verdad y con datos reales.
5. Producción. Sube el número de la web a 1.6.0.

## Regla de trabajo para las próximas versiones (decidida con Imad el 14/12)

1. **Lo común ya vale:** lo que use los componentes comunes (menú, diálogos) ya sirve en el móvil sin trabajo extra.
2. **Pantallas aún no adaptadas:** no hace falta su versión móvil, pero **no se puede empeorar**: nada de anchos fijos nuevos
   sin su `max-md:`.
3. **Pantallas ya adaptadas y pantallas nuevas:** cada cambio se piensa también para el móvil, con una línea **«En el móvil:
   …»** en el spec de cada versión.
4. **La prueba visual de escritorio se pasa en cada versión.**

Pantallas adaptadas al móvil hasta hoy: ninguna (la fase 0 solo deja la base común).
