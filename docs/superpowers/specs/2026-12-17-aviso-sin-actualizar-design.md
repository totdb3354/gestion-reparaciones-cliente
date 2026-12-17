# Listas: aviso «Sin actualizar» en la etiqueta del pie (1.12.0)

Fecha: 17/12/2026 · Ramas: `docs_aviso_sin_actualizar` en la raíz; `dev_aviso_sin_actualizar` en la web (worktree `wt/web-aviso-sin-actualizar`). El servidor no cambia.
Prototipo: [`assets/2026-12-17-aviso-sin-actualizar-prototipo.html`](assets/2026-12-17-aviso-sin-actualizar-prototipo.html).
Capturas: `assets/2026-12-17-aviso-sin-actualizar-escritorio-normal.png`, `…-escritorio-fallido.png`, `…-movil-normal.png`,
`…-movil-fallido.png` y `…-que-probar.png`.

> **Estado (17/12):** prototipo aprobado por Imad el 17/12 con tres decisiones (ver «Decisiones de Imad»): el aviso solo en
> la etiqueta del pie, los números de las pestañas de Pendientes fuera y, nuevo en esta versión, **un reintento automático de
> las consultas antes de avisar** (§4). Número al salir.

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
  `⚠ Sin actualizar desde 16/12 18:05 · pulsa para reintentar`. «Actualizado HH:mm» no cambia. Mientras dura el aviso la
  etiqueta se repinta cada minuto (un `setInterval` que solo existe con el ámbar puesto), así que con el aviso toda la noche
  la fecha aparece sola al cruzar la medianoche; la región viva solo cambia (y se vuelve a anunciar) cuando aparece la fecha.
- **Al pulsarla** hace lo mismo que hoy: `refetch({ throwOnError: true })`; si falla, el diálogo de siempre («Sin conexión
  con el servidor: <detalle>»); si sale bien, la etiqueta vuelve a «Actualizado HH:mm» con la hora nueva.
- **Vuelve sola**: en cuanto un refresco (automático o pulsado) sale bien, recupera el aspecto normal.
- Tooltip (`title`) en el estado ámbar: «El último refresco de esta lista ha fallado: lo que ves puede estar
  atrasado.»
- El aviso es **de esa lista**: no depende del banner ni de otras consultas. Si Pendientes falla y la campana acierta, la
  etiqueta de Pendientes sigue en ámbar.
- Mientras se reintenta (pulsada o automático) se queda en ámbar; TanStack mantiene `status: 'error'` hasta que un refresco
  sale bien, así que no parpadea entre intento e intento.
- **Pintado optimista** (casilla «Auto» de Stock, `useMarcarAutoPedido`; reasignar técnico en Asignaciones, `useReasignar`):
  `setQueryData` pone la consulta en `status: 'success'`, así que **apaga el ámbar hasta la siguiente recarga** (la del
  `onSettled` de la propia escritura, que lo vuelve a encender si falla). Lo que no hace es poner una hora falsa: el pintado
  y su vuelta atrás pasan `updatedAt` = el `dataUpdatedAt` que ya tenía la consulta, y la etiqueta sigue con la hora del
  último refresco bueno.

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
5. **Lo que NO cambia:** el diálogo (qué dice y la regla de cuándo sale), el banner global (`conexion.ts`,
   `ConnectionBanner`), los intervalos de refresco (`refresco.ts`: 60 s, 5 min de respaldo, 5 s con banner), el código de
   `QueryCache.onError` y la recarga al pulsar. El estado normal de la etiqueta no cambia ni un píxel. Lo único que cambia
   fuera de la etiqueta es el reintento de las consultas (§4), que retrasa el momento en que un fallo «cuenta».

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
cubre (decisión 2 de Imad). Esa consulta sí se beneficia del reintento (§4), como todas.

### 4. Reintento automático de las consultas (nuevo, decisión 3 de Imad)

Hoy `crearQueryClient` (`shared/api/queryClient.ts`) deja `retry: false` y `main.tsx` no lo cambia: con ~15 % de paquetes
perdidos, un solo paquete perdido ya cuenta como fallo y pondría la etiqueta en ámbar sin motivo real. Antes de avisar, se
reintenta una vez.

- **Consultas (lecturas): un reintento, y solo ante `ConexionError`** (red, timeout de 15 s, 5xx sin mensaje de negocio). Una
  función `reintentarConsulta(fallos, error)` en `queryClient.ts`: `error instanceof ConexionError && fallos < 1`. Un 4xx
  (403, 404, 409, 422) **no** se reintenta: el servidor ha contestado y volver a preguntar daría lo mismo. Tampoco
  `SesionExpiradaError`, `SesionDeOtraPestanaError` ni un 503 con mensaje (`ReglaNegocioError`).
- **Espera entre intentos: la de TanStack por defecto**, `min(1000 · 2^fallos, 30 s)` = **1 s** antes del único reintento.
- **Mutaciones (escrituras): no cambian**, siguen sin reintento automático. Las protege la Idempotency-Key y el que decide
  repetir es el usuario (el diálogo «Sin conexión…» se lo dice).
- **Tests:** `crearQueryClient({ retry: false })` sigue apagando el reintento de consultas y mutaciones, como hoy
  (`renderConProviders` lo usa). «Los tests solo pueden tocar `retry`» sigue valiendo. Sin opciones = producción.
- **Las consultas con `retry: false` propio** (tipo de cambio en `pedidos/tasa.ts`, ficha NSYS en `imeis/apiNsys.ts`) lo
  mantienen: la opción de la consulta manda sobre la del cliente.

**Qué pasa con el contrato de errores** (`refresco.ts`, `QueryCache.onError`) — comprobado en el código de TanStack 5.102.8
(`retryer.js`, `query.js`):

- Los reintentos van **dentro del mismo `fetch`**. Mientras se reintenta, la consulta no pasa a `status: 'error'`: solo
  despacha `failed` (`failureCount`, `failureReason`). El `error` (que sube `errorUpdateCount` en 1) y `QueryCache.onError`
  llegan **una sola vez**, al agotar el reintento.
- Por tanto el diálogo de la carga inicial (`data === undefined && errorUpdateCount === 1`) **sale una vez, tras agotar el
  reintento, no dos**. La regla no cambia; solo cambia cuándo se cumple.
- La etiqueta pasa a ámbar (`isRefetchError`) también **tras agotar el reintento**: un paquete suelto perdido no la enciende.
- El **banner** sí se enciende en el primer intento fallido (lo enciende el cliente HTTP, `reportarFallo`, no TanStack) y se
  apaga si el reintento sale bien (`reportarExito`). Eso no cambia: ya parpadeaba con cada fallo.
- La **recarga al pulsar** (`refetch({ throwOnError: true })`) también reintenta una vez antes de rechazar y abrir el diálogo.
- **Sin red en el PC (evento `offline` del navegador: cable fuera, Wi-Fi caído del todo): no hay ámbar; lo avisa el
  banner.** TanStack pausa el reintento (`retryer.js`: `canContinue` exige `onlineManager.isOnline()`), la consulta se
  queda en `fetchStatus: 'paused'` sin error y no llega a `isRefetchError`; el banner sí se enciende por el primer intento
  fallido. Al volver la red, reintenta. Con pérdida de paquetes (el caso real del 17/12) el navegador sigue «online» y el
  ámbar sale como se describe. Decisión (Imad, 17/12): **no** usar `networkMode: 'always'`.
- **Pestaña oculta:** el reintento también se pausa hasta que la pestaña vuelve a verse. Efecto (solo informativo): si una
  carga inicial falla con la pestaña en segundo plano, la capa «Cargando…» desaparece (`useIsFetching` no cuenta las
  consultas en `'paused'`) y queda la lista vacía, sin diálogo, hasta volver a la pestaña; entonces reintenta.
- **Límite de 15 s por petición (`TIMEOUT_MS`): no se sube ni hay excepciones.** Cada intento tiene sus 15 s, así que en el
  peor caso (timeout y timeout) un fallo tarda **≈ 31 s** en contar (15 s + 1 s + 15 s): en la carga inicial, la capa de
  «Cargando…» y el diálogo salen a los ≈ 31 s en vez de a los 15 s. Con un corte de red o un 5xx el fallo es inmediato y solo
  se añade ≈ 1 s.
- **Deshacer de la columna Técnico** (`CeldaTecnicoConectada`, `filaParaDeshacer`): su `refetchQueries` sigue resolviendo sin
  lanzar cuando el servidor está caído, pero ≈ 1 s más tarde (o ≈ 31 s si son timeouts). Solo cambia su comentario.

El comentario del contrato en `refresco.ts` gana dos líneas: el reintento («un fallo de conexión de una consulta solo cuenta
tras un reintento; el diálogo y la etiqueta en ámbar llegan una vez, al agotarlo») y la etiqueta («además, la etiqueta de la
lista pasa a ámbar mientras su último refresco haya fallado»).

## En el móvil

Pendientes ya va en tarjetas (1.9.0) y la etiqueta sale al final de la lista, a la derecha, igual que en el ordenador. El
aviso ámbar cabe en una línea a 390 px (≈300 px de ancho; probado en el prototipo) y, si en un móvil más estrecho no cabe,
baja de línea sin desbordar (no lleva `whitespace-nowrap` salvo en Stock, que no está adaptada al móvil). «Pulsa» vale igual
con el dedo. Sin anchos fijos nuevos. Ojo: con muchas tarjetas la etiqueta queda abajo y hay que bajar para verla (como hoy
con «Actualizado»); Imad lo acepta para esta versión (decisión 1).

## Fuera de alcance

- Mover la etiqueta arriba o repetir el aviso junto al título de la lista (otra versión, si hace falta; decisión 1).
- Los números de las pestañas de Pendientes (`useContadoresPendientes`; decisión 2).
- Reintentos de las mutaciones.
- Cambiar el banner global (que sea por consulta, que no parpadee) o los intervalos de refresco.
- Las pantallas sin etiqueta (IMEIs, Clientes, Stock de teléfonos…), los badges del lateral y la campana.
- El servidor.

## Pruebas

- **Unitarias** (`EtiquetaActualizado.test.tsx`):
  - sin `sinActualizar` (o `false`) el botón tiene **exactamente** las clases de hoy y el texto «Actualizado 09:21»;
  - con `sinActualizar` el nombre es «Sin actualizar desde 09:21 · pulsa para reintentar», lleva `bg-banner-bg`/`text-banner-text` y el «⚠» está oculto al lector;
  - fecha de otro día: «desde 16/12 18:05»; con el ámbar puesto, al cruzar la medianoche aparece sola (relojes falsos) y la
    región viva no se toca mientras su texto no cambia; el `setInterval` solo existe mientras hay aviso;
  - la región `role="status"` existe siempre, vacía sin aviso y con «Lista sin actualizar desde las 09:21.» con aviso;
  - consulta real de TanStack: primera carga bien → refetch que falla (ConexionError) → aviso con la hora de la carga buena →
    refetch bien → «Actualizado» con la hora nueva y región vacía; y uno con un 422 (decisión 2);
  - el clic sigue recargando y abre el diálogo si falla (tests de hoy, sin cambios).
- **Reintento** (`queryClient.test.tsx`, con el cliente de producción, sin `retry: false`):
  - un 503 seguido de un 200: dos peticiones, datos en pantalla, sin diálogo;
  - siempre 503 en la carga inicial: dos peticiones y **un solo** diálogo (`errorUpdateCount` 1);
  - con datos, un refresco que falla dos veces deja `isRefetchError`; uno que falla una vez y acierta, no;
  - un corte de red (el `fetch` rechaza con `TypeError`) y un timeout de 15 s: también con un reintento;
  - un 422 (y un 403): una sola petición;
  - una mutación con 503: una sola petición, y sale el diálogo «Sin conexión con el servidor»;
  - `crearQueryClient({ retry: false })`: una sola petición (los tests siguen pudiendo apagarlo).
- **Pedidos** (`api.test.tsx`): `isRefetchError` de `useLineasPedido` se enciende si falla cualquiera de las dos.
- **Pintado optimista** (`stock/api.test.tsx`, `asignaciones/api.test.tsx`): con la lista en ámbar y hora X, el pintado y su
  vuelta atrás conservan `dataUpdatedAt` X.
- **De pantalla**: en **cada una de las 8**, un refetch fallido pinta el aviso en su pie (en el test de cada pantalla).
- **Prueba visual de escritorio** (`tests/local/escritorio-intacto.spec.ts`) contra la versión anterior: **0 píxeles**. La API
  falsa responde bien, así que la etiqueta está en su estado normal, que no cambia ni un píxel (y la región viva es `sr-only`).
- **Móvil** (`tests/local/movil-pendientes.spec.ts`): sin cambios; añadir un caso que falle el refresco y mire que el aviso
  no desborda a 390 px.
- **Preprod con datos reales:** con la lista abierta, **bloquear la URL de la lista** con el bloqueo de peticiones de DevTools
  (Network › clic derecho › «Block request URL») **o parar el backend de preprod** un momento, hasta el siguiente refresco
  (o pulsar la etiqueta) → ámbar con la hora parada; desbloquear o arrancar → vuelve sola. **Nunca** con el modo «Offline»
  de DevTools ni quitando la red del PC: el navegador pasa a `offline`, TanStack pausa el reintento y no sale ámbar (solo el
  banner; ver §4). Mirarlo también en un móvil (parando el backend).

## Versión

Sale como 1.12.0 (17/12, versión menor, cambia la interfaz; sin preprod por decisión de Imad). Solo web: CHANGELOG de la web y la nota de
`refresco.ts` (el contrato de errores gana las dos líneas de §4). Documentación: `docs/modulos/` (estados de la etiqueta y
reintento, con Mermaid) y una ficha en `docs/decisiones/` para el reintento automático de las consultas.

## Decisiones de Imad (17/12, al aprobar el prototipo)

1. **El aviso va solo en la etiqueta del pie.** Con muchas filas o tarjetas (sobre todo en el móvil) hay que bajar para verlo;
   repetirlo junto al título queda para otra versión si hace falta.
2. **Los números de las pestañas de Pendientes** (`useContadoresPendientes`) quedan fuera de esta versión.
3. **Nuevo: un reintento automático de las consultas antes de avisar** (§4): una vez, solo ante `ConexionError`; las
   mutaciones siguen sin reintento.
