# Móvil, fase 1: Asignaciones en el móvil

Fecha: 21/12/2026 · Versión: **1.19.0** (decidida por Imad el 22/12: sale después de la carga por puntos, 1.18.0) ·
Ramas: `dev_movil_asignaciones` en la web y `docs_movil_asignaciones` en la raíz, las dos desde `main` 1.17.1. Servidor sin
cambios. **En producción desde el 28/12 a las 11:40** (tag `v1.19.0`, web `d303080`; solo se reinició nginx).

Antes: [2026-12-14-movil-fase0-design.md](2026-12-14-movil-fase0-design.md) (1.6.0, base común),
[2026-12-15-movil-pendientes-design.md](2026-12-15-movil-pendientes-design.md) (1.9.0, tarjetas y hoja «⋯»),
[2026-12-17-movil-stock-telefonos-design.md](2026-12-17-movil-stock-telefonos-design.md) (1.16.0, hoja «Filtros»),
[2026-12-19-movil-pedidos-design.md](2026-12-19-movil-pedidos-design.md) (1.17.0, detalle a pantalla completa) y
[2026-12-21-movil-mejoras-design.md](2026-12-21-movil-mejoras-design.md) (1.17.1).

## Por qué

Asignaciones (`/reparaciones/asignaciones`; entra quien tiene LOGISTICA, el ADMIN incluido) es la última pantalla de la
fase 1. Hoy en el móvil se desplaza de lado: es una tabla de once columnas con el técnico y el tipo en desplegables, un menú del botón derecho
y una papelera por fila. «Asignar trabajos» es una ventana de dos columnas (colas a la izquierda, detalle a la derecha)
pensada para la pistola y el ratón. Se quiere poder hacer **todo** desde el móvil, también asignar trabajos nuevos.

## Decisiones (Imad, 21/12)

| Pregunta | Elegido | Descartado |
|---|---|---|
| Qué se hace en el móvil | **Todo**, también «Asignar trabajos» (se puede recortar más adelante si no se usa) | Ver y retocar sin asignar; solo mirar |
| «Asignar trabajos» en el móvil | **Por pasos**: lista → detalle a pantalla completa → «Asignar →» → siguiente | Todo seguido en una columna (subir y bajar con cada IMEI) |
| Dónde se cambia el técnico | **A la vista en la tarjeta** («Nombre ▾» abre la hoja de técnicos); el tipo, dentro del «⋯» | Técnico y tipo a la vista; todo dentro del «⋯» |
| Prototipo HTML | **No**, como en Pedidos | — |
| Número de versión | Al final: la carga por puntos sale antes y solo toca el panel de carga | — |

## Cómo se elige la vista

Como en las pantallas anteriores: `useEsMovil()` (`src/shared/lib/movil.ts`, ancho < 768 px). La página pinta **la tabla o
las tarjetas, nunca las dos**; la ventana «Asignar trabajos» pinta sus dos columnas o sus dos pasos. Lo del escritorio no se
toca: lo nuevo del móvil son componentes propios y clases `max-md:`.

```mermaid
flowchart TD
    A[Asignaciones] --> B{¿Móvil? ancho < 768 px}
    B -->|no| C[Tabla de siempre, menú del botón derecho, ventana de dos columnas]
    B -->|sí| D[Tarjetas + hoja «Filtros»]
    D --> E[«Nombre ▾» → hoja de técnicos → reasigna con «Deshacer»]
    D --> F[«⋯» → hoja de acciones]
    D --> G[«Asignar» → ventana por pasos]
    G --> H[Lista: campo del IMEI, colas roja y verde, «Guardar (N)» fijo]
    H -->|IMEI nuevo o tocar una fila| I[Detalle a pantalla completa]
    I -->|«Asignar →» y quedan rojos| I
    I -->|«Asignar →» sin rojos, «← Lista» o atrás| H
    H -->|«Guardar (N)»| J[Lote al servidor, como en el ordenador]
```

## Qué se ve en el móvil

### Cabecera

- «Asignaciones pendientes» con su contador (el de siempre: filas filtradas, tope 999+).
- Debajo, una fila de botones de 44 px que baja de línea si no cabe: **Asignar** (principal; no sale en solo lectura),
  **Filtros (n)** (n = filtros puestos; sin número si no hay ninguno), **Técnicos de glass** y **Carga**.
- La etiqueta «Actualizado …» y su reintento, al final de la lista, como en el ordenador.

### Hoja «Filtros»

La hoja desde abajo de Stock y Pedidos con los cinco filtros de `BarraFiltros` (IMEI, Técnico, Cliente, Tipo, Estado) y
«Limpiar». Mismo estado (`EstadoFiltros`) y misma función de filtrado (`aplicarFiltros`): solo cambia dónde se pintan. El
IMEI con teclado numérico y letra de 16 px (el iPhone no amplía la página). Abierta, congela el sondeo (D4).

### Tarjetas

Una por asignación, en el orden de la tabla (urgentes → con cliente → resto; `useAsignacionesTodas` ya lo da ordenado).

- Franja izquierda de 8 px: ámbar si hay solicitud de pieza, roja si es incidencia, nada si no (la misma regla que
  `claseFilaAsignacion`).
- **Línea 1:** el IMEI en grande (mono), la píldora del tipo y «N asignados» si el IMEI tiene más de un técnico (mismo
  conteo que la celda IMEI: sobre la lista completa, no la filtrada). «⋯» arriba a la derecha.
- **Línea 2:** el modelo (`descripcionTrabajo`).
- **Línea 3:** el **botón del técnico** («Nombre ▾», 44 px de alto). En solo lectura, el nombre como texto.
- **Debajo:** los avisos de estado (`BadgesEstadoPendiente`: urgente, «Llegó HH:mm», etc.), el cliente, el comentario
  completo (como en Pendientes, 1.9.0: en una tarjeta cabe y se lee sin tocar) y «por X» (quién asignó; «—» sin asignador).
  La fecha de asignación ya sale arriba a la derecha, en la cabecera común (cambio de la revisión final, 22/12: salía dos
  veces).
- Tocar la tarjeta la selecciona (fondo de la fila seleccionada), como en la tabla.

### Hoja de técnicos

«Nombre ▾» abre una hoja desde abajo con los técnicos activos (los mismos de la celda del escritorio), cada uno en una fila de
44 px con su % de carga, y el actual marcado. Tocar otro reasigna **al momento** y sale el aviso con «Deshacer», con la misma
escritura y las mismas guardas que la celda del escritorio. Para no duplicarla, la lógica de `CeldaTecnicoConectada`
(reasignar, releer la fila para deshacer, avisar si no se puede) pasa a un hook común que usan la celda y la hoja; la celda
del escritorio sigue pintándose igual.

### Hoja «⋯»

La hoja de acciones de Pendientes (`HojaAcciones`, 1.9.0). Cada opción sale solo cuando ya existe en el ordenador:

| Opción | Cuándo |
|---|---|
| Cambiar a glass / Cambiar a reparación | Con LOGISTICA y si no es pulido (`puedeCambiarTipo`). Si el servidor no lo deja, el mismo aviso que en el escritorio |
| Editar comentario | Con LOGISTICA |
| Editar modelo | Con LOGISTICA, solo pulido |
| Editar cliente | Con LOGISTICA |
| Marcar urgente / Quitar urgente | Con LOGISTICA, si no es pulido |
| Marcar chasis / Quitar chasis | Con LOGISTICA, solo reparación |
| Pantalla rota en glass / al abrir; cambiarla o quitarla | Con LOGISTICA, si no es pulido; las mismas opciones que el menú del escritorio (`opcionesPantallaRota`, desde la 1.18.3) |
| Copiar IMEI | Siempre |
| Borrar asignación | Con LOGISTICA; la misma confirmación de ahora |

Urgente, chasis, pantalla rota y tipo escriben con «Deshacer», como en el menú del escritorio; los editores abren los mismos diálogos
(`useEditores`), que en el móvil ya salen a pantalla completa. Abierta, congela el sondeo.

### «Asignar trabajos» por pasos

La lógica no cambia: el mismo reductor (`estado/reductor.ts`), las mismas colas roja y verde, la glass automática, los
técnicos que se mantienen entre IMEIs, el cliente que se propaga, el aviso «Descartar» y el guardado del lote con su clave de
idempotencia. Solo cambia cómo se pinta en el móvil.

**Siempre arriba:** el título, las pestañas Reparación · Glass · Pulido a 44 px con su contador, y la ✕.

**Paso 1, lista (Reparación y Glass):**
- El campo del IMEI a todo el ancho, teclado numérico (`inputMode="numeric"`), letra de 16 px, 44 px de alto. A las 15
  cifras entra solo (como la pistola); pegar varios sigue funcionando.
- El mensaje del escaneo debajo.
- Las dos colas, una debajo de otra y a todo el ancho: **Pendiente de asignar (n)** y **Asignados (n) · sin guardar**, sin
  la altura máxima de 220 px (crecen con la página). Cada fila con IMEI, tipo, modelo («⚠ falta modelo», «Buscando…»),
  técnicos, «auto» y «no está en NSYS»; la ✕ de quitar con 44 px.
- **Barra fija abajo** (`data-barra-inferior`): el resumen de siempre y «Guardar (N)».

**Paso 2, detalle** (pantalla completa dentro de la ventana):
- Arriba «← Lista» y el IMEI en curso.
- Lo de `DetalleEntrada`: modelo, **técnicos** (filas de 44 px con su %, la lista entera, sin el cuadro de 150 px), cliente,
  comentario, «Reparación de chasis», «Lleva glass». Campos de texto a 16 px.
- **«Asignar →»** (o «Guardar cambios» en una verde) fijo abajo.

**Paso de uno a otro:**
- Meter un IMEI lo deja «en curso» (el reductor ya lo hace) → se abre su detalle.
- «Asignar →» hace lo del ordenador: carga el siguiente rojo si queda → su detalle; si no queda, vuelve a la lista con el
  campo listo. «Guardar cambios» de una verde vuelve a la lista.
- Tocar una fila de las colas → su detalle.
- «← Lista» o el gesto de atrás del móvil → la lista. Desde la lista, atrás o la ✕ con IMEIs sin guardar → «Descartar»,
  como hoy.
- *Cambio al implementar (22/12):* el detalle **no** mete una entrada en el historial. Se aprovecha el bloqueo de atrás que
  la ventana ya tenía (`GuardiaAtras`): en un detalle, un atrás bloqueado vuelve a la lista sin preguntar. **Límite
  conocido, aceptado por Imad (22/12):** si Asignaciones es la primera página de la pestaña (marcador, icono en la pantalla
  de inicio), atrás sale de la web y los IMEIs escaneados se pierden; con «Descartar» desde la lista ya pasaba lo mismo en
  el escritorio. Se mira en preprod con un móvil de verdad.

**Pulido:**
- Arriba, el técnico que se aplica a lo que se escanee (desplegable a todo el ancho, 44 px). Debajo, el campo del IMEI y la
  lista.
- Escanear **no** abre el detalle: en pulido se escanea de seguido.
- Tocar una fila → su detalle (técnico, cliente, comentario) con «← Lista»; los cambios se aplican al momento, como ahora.

### Técnicos de glass

Ya sale a pantalla completa (fase 0). En el móvil, cada técnico ocupa una fila entera de 44 px (se marca tocando la fila,
no solo la casilla). «Aceptar» y «Cerrar» abajo.

### Carga y CSV

«Carga» abre el panel de carga (en el móvil sale minimizado de entrada, 1.17.1). Tocar un técnico en el panel filtra la
lista por él, como ahora. «Descargar CSV» del menú de usuario exporta lo que se ve.

### Letra y toques

Todo lo que se toca, a 44 px como mínimo; campos de texto a 16 px. Nada se sale de lado (`main` sin desplazamiento
horizontal).

## Lo que no cambia

- El escritorio: tabla, menú del botón derecho, papelera, ventana de dos columnas, Técnicos de glass. Prueba visual a 0 px.
- El servidor y las llamadas: las mismas escrituras, los mismos roles. Desde la 1.4.0 solo entra quien tiene LOGISTICA (el
  ADMIN la lleva), así que hoy nadie ve la pantalla en solo lectura; aun así, el móvil respeta `soloLectura` igual que la
  tabla (sin «Asignar», sin hoja de técnicos, «⋯» solo con «Copiar IMEI»), por si un día vuelve a hacer falta.
- El sondeo y su congelación mientras haya algo abierto (D4).

## Fuera de esta versión

- Leer el IMEI con la cámara (descartado en Pedidos, 19/12).
- Las asignaciones vistas por el técnico: son Pendientes (1.9.0).
- El panel de carga en sí (lo cambia la carga por puntos).

## Pruebas

- **Vitest:**
  - tarjeta (franja, líneas; en solo lectura, el técnico como texto);
  - hoja de técnicos: reasigna y deshace con el hook común; la celda del escritorio sigue pasando sus pruebas;
  - hoja «⋯»: las opciones según tipo y rol;
  - hoja «Filtros»: mismo resultado que `aplicarFiltros`;
  - «Asignar trabajos» en el móvil: escanear abre el detalle; «Asignar →» pasa al siguiente rojo o vuelve a la lista;
    tocar una fila abre su detalle; «← Lista»; pulido no abre el detalle al escanear.
- **Playwright local, 390×844, API falsa** (asignaciones inventadas en `tests/local/`):
  - lista y filtros;
  - cambiar de técnico y «Deshacer»;
  - «⋯» con sus opciones según el tipo (reparación, glass, pulido);
  - asignar dos IMEIs por pasos y comprobar que el lote enviado es el mismo que en el ordenador;
  - pulido;
  - Técnicos de glass;
  - nada de lado.
- **Prueba visual de escritorio a 0 px:** antes de tocar nada se añaden capturas de Asignaciones con filas y de «Asignar
  trabajos» con IMEIs en las colas (y las nuevas referencias se sacan de `main` 1.17.1); al acabar, todas a 0 px.
- **Preprod:**
  - las E2E de paso (`asignar`, `cambiar-tipo`, `abrir-glass`, `panel-carga`, `roles`);
  - la prueba del móvil y la del ordenador con Playwright, con datos creados por la API y borrados al acabar.
  - Nunca en producción.

## En el móvil

Esta spec es la del móvil: Asignaciones pasa a tarjetas con el técnico a la vista y «⋯», filtros en hoja, y «Asignar
trabajos» por pasos (lista → detalle → siguiente). Con esto quedan adaptadas todas las pantallas de la fase 1.

## Proceso

Brainstorming → esta spec → plan → implementación con subagentes → revisión final → preprod → número de versión → `main` →
producción (solo nginx, en horario). Al acabar, `docs/modulos/web-en-el-movil.md` suma la fila de Asignaciones.
