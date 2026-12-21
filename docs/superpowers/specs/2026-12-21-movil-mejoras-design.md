# Móvil: mejoras pequeñas tras la fase 1 (1.17.1) — diseño

21/12. Dos cosas vistas al probar Stock de teléfonos en el móvil (1.16.0) que vienen de piezas comunes, ya en producción.
Solo web; el escritorio no cambia.

## 1. Las fechas «Desde» / «Hasta» a 16 px en el móvil

**Ahora.** `RangoFechas` (`src/shared/ui/RangoFechas.tsx`) pinta los dos campos de fecha a 12 px y 40 px de alto, con 130 px de
ancho. En el iPhone, Safari amplía la página al tocar un campo con letra de menos de 16 px, y luego hay que deshacer el zoom a
mano. Lo usan el detalle del IMEI (filtros comunes), Historial, Historial de pulidos, Compras y Logs.

**Cambio.** Solo en el móvil (`max-md:`): letra de 16 px, alto de 44 px y ancho de 150 px (con 16 px, «21/12/2026» y el icono del
calendario no caben en 130). Las etiquetas «Desde:» y «Hasta:» no cambian. En el escritorio, las mismas clases de siempre.

Como el componente es común, el arreglo llega a las cinco pantallas a la vez. Ninguna de ellas pierde nada: en las no
adaptadas, los filtros ya se desplazan de lado dentro de la página.

## 2. El panel «Carga de técnicos» empieza minimizado en el móvil

**Ahora.** El panel (supertécnico y admin) recuerda en el navegador si está abierto, minimizado o cerrado. En un navegador que
aún no ha guardado nada, sale **abierto**; en el móvil, abierto va abajo a todo el ancho y tapa media pantalla hasta que se
minimiza.

**Cambio.** Lo que se ve «de fábrica» (sin nada guardado) depende de dónde se abre la web:
- en el **ordenador**, abierto, como siempre;
- en el **móvil** (menos de 768 px al cargar la web), **minimizado**: la pastilla abajo a la derecha, que se abre con un toque.

Lo que la persona elija después se guarda y se respeta, también si en el móvil lo abre. Un estado guardado roto en el móvil
cae también a minimizado.

**Decisión: minimizado, no cerrado.** La pastilla sigue enseñando la carga y un toque abre el panel; cerrado no se ve nada y
para abrirlo hay que buscar el botón en la barra azul. (Se habló el 21/12: «el panel minimizado en el móvil».)

**Cuándo se decide.** Al leer lo guardado, que es al cargar la web y al cerrar sesión. Girar el móvil no cambia nada: el
estado ya está en la página y, si la persona lo toca, guardado.

```mermaid
flowchart TD
    A[Se carga la web] --> B{¿Hay estado guardado en el navegador?}
    B -->|sí, válido| C[Ese estado: abierto, minimizado o cerrado]
    B -->|no, o roto| D{¿Menos de 768 px?}
    D -->|sí| E[Minimizado: pastilla abajo a la derecha]
    D -->|no| F[Abierto: como siempre en el ordenador]
    C --> G[Lo que la persona elija se guarda]
    E --> G
    F --> G
```

## En el móvil

- Las fechas de Historial, Historial de pulidos, Compras, Logs y los filtros del detalle del IMEI se tocan sin que la página se
  amplíe (16 px), con un alto de dedo (44 px).
- El panel de carga ya no tapa media pantalla la primera vez: sale como pastilla.

## Pruebas

- Unitarias: `leerPanelCarga` sin nada guardado da `abierto` en el ordenador y `minimizado` en el móvil; lo guardado manda en
  los dos; un estado roto cae al de fábrica de cada uno. `RangoFechas` lleva sus clases de móvil.
- Locales (Playwright, API falsa): en el móvil y con el navegador vacío, sale la pastilla y no el panel; en el detalle del IMEI
  y en Historial, las fechas a 16 px y 44 px.
- Escritorio: la prueba visual a 0 píxeles contra `main` 1.17.0 (`capturas-escritorio/v1.17.0`).
- Preprod: en el móvil (Playwright, tamaño de iPhone) con un navegador vacío, la pastilla; fechas a 16 px en el detalle del IMEI
  y en Historial. En el ordenador, el panel abierto como siempre en un navegador vacío.

## Fuera de esta versión

- Las casillas de los filtros de selección múltiple (`MultiSelect`) tienen poco alto para el dedo (no hacen zoom: no son campos
  de texto).
- Los detalles de Pedidos de la revisión final (contadores solo con la lista cargada, `?fila=` al cambiar de ancho, 409 tras
  «Guardar igual»).
