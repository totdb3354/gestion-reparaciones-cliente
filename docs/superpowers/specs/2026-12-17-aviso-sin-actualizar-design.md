# Listas: aviso «Sin actualizar» en la etiqueta del pie (sin número)

Fecha: 17/12/2026 · Ramas: `docs_aviso_sin_actualizar` en la raíz; `dev_aviso_sin_actualizar` en la web (sin crear). El servidor no cambia.
Prototipo: [`assets/2026-12-17-aviso-sin-actualizar-prototipo.html`](assets/2026-12-17-aviso-sin-actualizar-prototipo.html).
Capturas: `assets/2026-12-17-aviso-sin-actualizar-escritorio-normal.png`, `…-escritorio-fallido.png`, `…-movil-normal.png`,
`…-movil-fallido.png` y `…-que-probar.png`.

> **Estado (17/12):** spec y prototipo, pendiente del OK de Imad. Número al salir.

## Por qué

El 17/12 la red de la oficina perdía ~15 % de paquetes. Las listas se refrescan solas en segundo plano y, cuando ese refresco
falla, nadie se entera: la lista se queda con los datos de antes y parece al día.

- El diálogo «Sin conexión con el servidor: …» solo sale en el **primer** fallo de una consulta **sin datos** (la carga al
  entrar en la pantalla). Los refrescos de fondo (por intervalo, por foco, por los avisos en directo) solo encienden el banner
  (`QueryCache.onError` en `shared/api/queryClient.ts`; contrato en `shared/api/refresco.ts`).
- El banner (`ConnectionBanner`) es un indicador **global**: se apaga con el primer éxito de **cualquier** petición. Con ~10
  consultas sondeando y pérdida a ratos, parpadea y no se ve.
- Con el canal de avisos conectado, las listas del taller solo se refrescan de respaldo cada 5 min (`INTERVALO_RESPALDO_MS`):
  un refresco que falla deja la lista 5 min atrasada sin ninguna señal.
- La única pista es la etiqueta «Actualizado HH:mm» (gris, 10 px, abajo a la derecha), y hay que fijarse en la hora.

## Lo que cambia

### 1. La etiqueta avisa cuando el último refresco de SU lista ha fallado

`EtiquetaActualizado` (`shared/ui/EtiquetaActualizado.tsx`) tiene dos aspectos:

| Estado de la consulta | Texto | Aspecto |
|---|---|---|
| Bien (como hoy) | `Actualizado 10:42` | El de hoy, sin tocar: 10 px, gris `texto-vacio`, subrayado al pasar |
| Último refresco fallido, con datos en pantalla | `⚠ Sin actualizar desde 10:42 · pulsa para reintentar` | Ámbar: 12 px, negrita, fondo `banner-bg` y texto `banner-text` |

- **La hora** es la del último refresco bueno (`dataUpdatedAt`), la misma que enseña hoy. Mientras sigan fallando los
  refrescos se queda parada: es justo lo que hay que ver.
- **Si el último refresco bueno no es de hoy** (pestaña abierta de un día para otro), la hora lleva delante la fecha:
  `⚠ Sin actualizar desde 16/12 18:05 · pulsa para reintentar`. «Actualizado HH:mm» no cambia.
- **Al pulsarla** hace lo mismo que hoy: `refetch({ throwOnError: true })`; si falla, el diálogo de siempre («Sin conexión
  con el servidor: <detalle>»); si sale bien, la etiqueta vuelve a «Actualizado HH:mm» con la hora nueva.
- **Vuelve sola**: en cuanto un refresco (automático o pulsado) sale bien, recupera el aspecto normal.
- Tooltip (`title`) en el estado ámbar: «El último refresco automático de esta lista ha fallado: lo que ves puede estar
  atrasado.»
- El aviso es **de esa lista**: no depende del banner ni de otras consultas. Si Pendientes falla y la campana acierta, la
  etiqueta de Pendientes sigue en ámbar.
- Mientras se reintenta (pulsada o automático) se queda en ámbar; TanStack mantiene `status: 'error'` hasta que un refresco
  sale bien, así que no parpadea entre intento e intento.

Cómo se ve: la etiqueta sigue en su sitio y con su alineación; lo ámbar es un `<span>` dentro del botón, ajustado al texto
(no una franja de todo el ancho). En el estado ámbar el texto pasa de 10 a 12 px y la línea crece 3 px (15 → 18 px): solo
mientras dura el aviso.

### 2. Decisiones

1. **Cómo le llega el estado a la etiqueta: prop nueva `sinActualizar?: boolean`** (por defecto `false`). Cada pantalla
   pasa `isRefetchError` de su consulta, al lado del `dataUpdatedAt` que ya pasa:
   `<EtiquetaActualizado actualizadoEn={dataUpdatedAt} sinActualizar={isRefetchError} onRecargar={…} />`.
   - Por qué una prop y no la consulta entera: la etiqueta sigue sin saber de TanStack (como hoy con `actualizadoEn` y
     `onRecargar`), sus tests no necesitan un `QueryClient`, y Pedidos no tiene una `UseQueryResult` sino `ConsultaLineas`
     (dos consultas juntas). Un booleano opcional no rompe a nadie que no lo pase.
   - `isRefetchError` de TanStack v5 = `status === 'error'` **y** hay datos (`queryObserver.js`: `isError && hasData`): es
     exactamente «falló el último refresco de una lista que ya tenía datos». La primera carga fallida sin datos
     (`isLoadingError`) no cuenta: ahí la lista está vacía, sale el diálogo y la etiqueta no tiene hora que enseñar.
   - **Pedidos** (`useLineasPedido` junta compras y compras de otros): `ConsultaLineas` gana el campo
     `isRefetchError: compras.isRefetchError || otros.isRefetchError`. Cuenta como «falló» si falla **cualquiera** de las
     dos: la lista que se ve mezcla las dos. La hora ya es la más antigua de las dos (`Math.min`), que es la correcta.
   - Las otras 7 pantallas leen una sola consulta y solo añaden `isRefetchError` a la desestructuración que ya tienen.
2. **Cualquier error de refresco, no solo `ConexionError`.** Lo que se avisa es un hecho: «lo que ves no es lo último». Da igual
   que sea un corte (red, timeout, 5xx) o un 403/404/422: en todos la lista se queda con los datos viejos. Los errores que no son
   de conexión ya abren el diálogo genérico, pero al cerrarlo no queda rastro; con esto queda. Los que sacan de la pantalla
   (401 → login, sesión de otra pestaña) no llegan a verse. Un refresco **cancelado** no es un error (TanStack devuelve la
   consulta a su estado anterior), así que no pinta nada.
3. **Accesibilidad.** Junto al botón, una región viva **montada siempre** (`<span role="status" aria-live="polite"
   className="sr-only">`), como hace `ConnectionBanner`:
   - vacía mientras todo va bien → los refrescos normales («Actualizado 10:43», «10:48»…) no se leen;
   - al pasar a ámbar toma el texto «Lista sin actualizar desde las 10:42.» y se anuncia una vez;
   - mientras sigue fallando el texto no cambia (la hora está parada) → no se repite;
   - al volver a ir bien se vacía (no se anuncia nada; el botón ya dice «Actualizado …»).
   - El «⚠» va en un `<span aria-hidden="true">` para que no se lea «señal de advertencia». El nombre del botón queda
     «Sin actualizar desde 10:42 · pulsa para reintentar».
   - La región va fuera del botón (hermana, en un fragmento): una región viva dentro de un botón se anuncia mal. `sr-only` es
     `position: absolute`, así que no ocupa sitio ni en los pies normales ni en la fila flex de Stock.
4. **Colores: los del banner de conexión**, `bg-banner-bg` (#F6C453) y `text-banner-text` (#5A4500), que ya existen en
   `tokens.css`. Mismo ámbar que «⚠ Sin conexión con el servidor. Reintentando…», así se reconoce como el mismo tipo de aviso.
   Contraste 5,7 : 1 (pasa AA para texto pequeño). Se descartó `pill-aviso` (#9A6B00 sobre #FCE7C3): 3,9 : 1, no llega a 4,5.
   Ningún color nuevo.
5. **Lo que NO cambia:** el diálogo (cuándo sale y qué dice), el banner global (`conexion.ts`, `ConnectionBanner`), los
   intervalos de refresco (`refresco.ts`: 60 s, 5 min de respaldo, 5 s con banner), `QueryCache.onError` y la recarga al
   pulsar. El estado normal de la etiqueta no cambia ni un píxel.

### 3. Pantallas (8)

| Pantalla | Fichero | Qué pasa |
|---|---|---|
| Pendientes (Reparaciones / Glass) | `taller/pendientes/PendientesPage.tsx` | `isRefetchError` de `useAsignaciones(tipo)` |
| Pulidos pendientes | `taller/pendientes/PulidosPendientesPage.tsx` | `isRefetchError` de `useAsignaciones('PULIDO')` |
| Asignaciones | `taller/asignaciones/AsignacionesPage.tsx` | `isRefetchError` de `useAsignacionesTodas` (la misma consulta que el badge del lateral: comparten estado, bien) |
| Historial (R/G) | `taller/historial/HistorialPage.tsx` | `isRefetchError` de `useHistorial(tipo)` |
| Historial de pulidos | `taller/historial/HistorialPulidosPage.tsx` | `isRefetchError` de `useHistorial('PULIDO')` |
| Stock actual | `almacen/stock/StockPage.tsx` | `isRefetchError` de `useComponentesStock`. La etiqueta va en la fila flex del pie con `whitespace-nowrap`: el texto largo cabe (a la izquierda solo está «N desactivados») |
| Proveedores | `almacen/proveedores/ProveedoresPage.tsx` | `isRefetchError` de `useProveedoresComponentes` |
| Pedidos | `almacen/pedidos/PedidosPage.tsx` | `lineas.isRefetchError`, campo nuevo de `ConsultaLineas` (ver decisión 1) |

En Pendientes, los números de las pestañas salen de otra consulta (`useContadoresPendientes`) que no lleva etiqueta: no se
cubre (ver preguntas abiertas).

## En el móvil

Pendientes ya va en tarjetas (1.9.0) y la etiqueta sale al final de la lista, a la derecha, igual que en el ordenador. El
aviso ámbar cabe en una línea a 390 px (≈300 px de ancho; probado en el prototipo) y, si en un móvil más estrecho no cabe,
baja de línea sin desbordar (no lleva `whitespace-nowrap` salvo en Stock, que no está adaptada al móvil). «Pulsa» vale igual
con el dedo. Sin anchos fijos nuevos. Ojo: con muchas tarjetas la etiqueta queda abajo y hay que bajar para verla (como hoy
con «Actualizado»; ver preguntas abiertas).

## Fuera de alcance

- Mover la etiqueta arriba o añadir un aviso en la cabecera de la lista.
- Cambiar el banner global (que sea por consulta, que no parpadee) o los intervalos de refresco.
- Las pantallas sin etiqueta (IMEIs, Clientes, Stock de teléfonos…), los badges del lateral y la campana.
- El servidor.

## Pruebas

- **Unitarias** (`EtiquetaActualizado.test.tsx`):
  - sin `sinActualizar` (o `false`) el botón tiene **exactamente** las clases de hoy y el texto «Actualizado 09:21»;
  - con `sinActualizar` el nombre es «Sin actualizar desde 09:21 · pulsa para reintentar», lleva `bg-banner-bg`/`text-banner-text` y el «⚠» está oculto al lector;
  - fecha de otro día: «desde 16/12 18:05»;
  - la región `role="status"` existe siempre, vacía sin aviso y con «Lista sin actualizar desde las 09:21.» con aviso;
  - consulta real de TanStack: primera carga bien → refetch que falla (ConexionError) → aviso con la hora de la carga buena →
    refetch bien → «Actualizado» con la hora nueva y región vacía; y uno con un 422 (decisión 2);
  - el clic sigue recargando y abre el diálogo si falla (tests de hoy, sin cambios).
- **Pedidos** (`api.test.tsx`): `isRefetchError` de `useLineasPedido` se enciende si falla cualquiera de las dos.
- **De pantalla**: en una de las 8 (Pendientes), un refetch fallido pinta el aviso en su pie.
- **Prueba visual de escritorio** (`tests/local/escritorio-intacto.spec.ts`) contra la versión anterior: **0 píxeles**. La API
  falsa responde bien, así que la etiqueta está en su estado normal, que no cambia ni un píxel (y la región viva es `sr-only`).
- **Móvil** (`tests/local/movil-pendientes.spec.ts`): sin cambios; añadir un caso que falle el refresco y mire que el aviso
  no desborda a 390 px.
- **Preprod con datos reales:** con la lista abierta, cortar la red del PC (o parar el servidor un momento) hasta el siguiente
  refresco → ámbar con la hora parada; volver a conectar → vuelve sola. Mirarlo también en un móvil.

## Versión

Sin número todavía (se pone al salir; versión menor, cambia la interfaz). Solo web: CHANGELOG de la web y la nota de
`refresco.ts` (el contrato de errores gana una línea: «además, la etiqueta de la lista pasa a ámbar mientras su último refresco
haya fallado»).

## Preguntas abiertas (para Imad)

1. **Pantallas largas, sobre todo en el móvil:** la etiqueta está al final de la lista. Con muchas filas o tarjetas el aviso no
   se ve sin bajar. Propuesta: dejarlo así en esta versión (es el arreglo pequeño) y, si hace falta, en otra repetir el aviso
   junto al título. ¿Vale?
2. **Números de las pestañas de Pendientes** (Reparaciones 4 · Glass 1 · Pulidos 0): salen de otra consulta y pueden quedarse
   atrasados sin aviso. Propuesta: fuera de esta versión.
