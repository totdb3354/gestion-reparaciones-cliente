# Móvil: desplegables, ✕ y contraseña a tamaño de dedo

Fecha: 28/12/2026 · Versión: **1.20.1** · Ramas: `dev_movil_controles` en la web y `docs_movil_controles` en la raíz, las dos
desde `main` 1.20.0. Servidor sin cambios.

Prototipos aprobados el 28/12: [casillas](assets/2026-12-28-movil-casillas-prototipo.html) (opción A) y
[cabecera con ✕](assets/2026-12-28-movil-cabecera-ventanas-prototipo.html) (opción B del estudio de la ✕).

## Qué pasa hoy

Medido a 390×844 con la web real y datos inventados:

| Control en el móvil | Hoy | Hace falta |
|---|---|---|
| Desplegable de casillas (`MultiSelect`): botón | 40 px | 44 px |
| `MultiSelect`: cada fila de la lista | 25 px, letra de 12 px, casilla de 16 px | 44 px |
| `MultiSelect`: ancho de la lista | unos 220 px, aunque el botón mida 366 | el del botón |
| Pendientes: «Limpiar filtros» / «Filtrar por IMEI» | 36 px / 40 px | 44 px |
| La ✕ común de las ventanas (`dialog.tsx`) | 28 px | 44 px |
| «Editar descripción de solicitud» y «Cambiar contraseña» | sin ✕; solo «Cancelar» | ✕ de 44 px |
| «Cambiar contraseña»: campos / ojos / botones | letra de 13 px (el iPhone hace zoom) / 18 px / 38 px | 16 px / 44 px / 44 px |

Dos apuntes de «Huecos conocidos» estaban ya resueltos: las fechas de los filtros miden 16 px y 44 px desde la 1.17.1, y la
✕ de `FormularioReparacion` no se va al desplazar desde la 1.14.0.

## Qué cambia

**En el móvil:** todo lo de esta versión, por debajo de 768 px. **En el ordenador:** nada, ni un píxel.

1. **`MultiSelect`.** El mismo desplegable, más grande:
   - botón de 44 px con letra de 14 px;
   - filas de 44 px con letra de 14 px y casilla de 20 px;
   - la lista mide al menos lo que el botón y nunca más alto que lo que queda en pantalla.

   Se marca igual que ahora. Llega a todos los sitios donde se usa.
2. **Pendientes y Pulidos pendientes.** «Filtrar por IMEI» y «Limpiar filtros» a 44 px.
3. **La ✕ común de las ventanas** pasa de 28 a 44 px, en la misma esquina y con el mismo icono. Ningún título queda debajo
   de ella: al que le toque, se le deja hueco a la derecha.
4. **«Editar descripción de solicitud».** Arriba, una cabecera fija con el título «Descripción de la solicitud» y una ✕ de 44 px.
   La ✕ hace lo mismo que «Cancelar»: cierra sin cambiar nada.
5. **«Cambiar contraseña».**
   - La barra azul se queda fija arriba al desplazar y lleva una ✕ blanca de 44 px. Hace lo mismo que «Cancelar», y mientras
     se envía está desactivada, como él.
   - Los campos van a 16 px, y «Cancelar» y «Guardar» a 44 px.
   - El ojo de cada campo se puede tocar en 44 px, con el dibujo del mismo tamaño y en el mismo sitio (1 px como mucho).
     Es el campo de contraseña común, así que el ojo mejora también en la entrada y en el cambio obligatorio.
6. **`FormularioReparacion`.** No cambia. Se le añade la prueba de que su ✕ sigue arriba al desplazar.

## Cómo

- Solo clases `max-md:` y `md:hidden`, sin ramas nuevas de `useEsMovil()`. En el escritorio, un elemento `md:hidden` ni se ve ni
  se enfoca ni sale en el lector de pantalla.
- **Cabecera fija y rejilla.** `DialogContent` es una rejilla (`grid`), y ahí un elemento `sticky` solo se pega dentro de su propia
  fila: no serviría de nada. En esas dos ventanas, en el móvil, el contenido pasa a columna (`max-md:flex max-md:flex-col`).
- La ✕ de esas dos ventanas es `DialogClose`, con nombre accesible «Cerrar».

## Pruebas

- **Escritorio a 0 px.** La prueba visual no abría ningún `MultiSelect` ni ninguna de las dos ventanas. Antes de tocar nada se
  añaden esas tres capturas a los tres anchos (de 99 a 108) y se sacan las referencias de la 1.20.0. Al acabar, 108/108.
- **Vitest** de cada componente tocado.
- **Playwright local** a 390×844 y táctil, midiendo tamaños reales, y a 390×320 para ver que la cabecera de la contraseña
  sigue arriba al desplazar.
- **Preproducción,** a tamaño de iPhone: Pendientes, el detalle de un IMEI, y abrir y cerrar las dos ventanas sin guardar.

## Fuera de esta versión

- El móvil girado (844×390) ve el escritorio, y «Cambiar contraseña» sale cortada. Es la frontera de los 768 px.
- Tres `<select>` nativos en las hojas de Pedidos y de Stock. Ya miden 44 px.
- El texto «Close» de la ✕ común para el lector de pantalla, en inglés.
