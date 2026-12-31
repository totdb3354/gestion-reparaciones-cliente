# Las listas de la web: refresco, fallos y la etiqueta «Actualizado»

Cómo se mantienen al día las listas de la web (Pendientes, Asignaciones, Historial, Stock, Proveedores, Pedidos), qué pasa
cuando un refresco falla y cómo se entera el usuario. Solo web; el servidor no interviene.

## 1. Cómo se refresca una lista

Cada lista es una consulta de TanStack Query. Se vuelve a pedir sola:

| Cuándo | Ritmo | Dónde |
|---|---|---|
| Sondeo normal | cada 60 s | `useIntervaloRefresco` (`shared/api/refresco.ts`) |
| Taller con el canal de avisos en directo conectado | solo de respaldo, cada 5 min (los avisos invalidan al momento) | `useIntervaloRefrescoTaller`, `INTERVALO_RESPALDO_MS` |
| Con el banner de conexión encendido | cada 5 s | los dos |
| Al volver a la pestaña | al momento (`refetchOnWindowFocus`) | `crearQueryClient` |
| Al pulsar «Actualizado HH:mm» | al momento | `EtiquetaActualizado` |

## 2. Qué pasa cuando falla

**Reintento (desde el aviso «Sin actualizar», 17/12).** Antes de dar una consulta por fallida se reintenta **una vez**, a
los 1 s, y solo si el fallo es un corte (`ConexionError`: red, timeout de 15 s, 5xx). Un 4xx no se reintenta. Las escrituras
no se reintentan nunca. Por qué: [decisión del 17/12](../decisiones/2026-12-17-reintento-consultas.md).

Una vez agotado el reintento (contrato completo en el comentario de `refresco.ts`):

| Situación | Diálogo | Banner | Etiqueta del pie |
|---|---|---|---|
| Carga inicial (sin datos), corte | «Sin conexión con el servidor: …», **una vez** | sí | vacía (sin hora) |
| Refresco de fondo con datos, corte | no | sí | **ámbar** |
| Refresco de fondo con datos, 4xx (403, 404, 422…) | el genérico, con su mensaje | no | **ámbar** |
| Recarga pulsada que falla | sí (la pidió el usuario) | si es corte | **ámbar** |
| Refresco cancelado | no | no | sin cambios (no es un fallo) |
| 401 / sesión de otra pestaña | no | no | no se llega a ver: lleva al login |
| **Sin red en el PC** (evento `offline`: cable fuera, Wi-Fi caído del todo) | no | sí | **sin ámbar** (ver abajo) |

El banner (`ConnectionBanner`) es **global**: se enciende en el primer intento fallido de cualquier petición y se apaga con
el primer éxito de cualquiera. La etiqueta ámbar, en cambio, es **de esa lista**.

**Sin red en el PC (evento `offline`) no hay ámbar; lo avisa el banner.** TanStack pausa el reintento mientras el navegador
está sin red: la consulta queda en `fetchStatus: 'paused'`, sin error, y no llega a `isRefetchError`; al volver la red,
reintenta. Con pérdida de paquetes (el caso real) el navegador sigue «online» y el ámbar sale. Decidido el 17/12: no se usa
`networkMode: 'always'`. Con la **pestaña oculta** el reintento también se pausa: si una carga inicial falla en segundo
plano, la capa «Cargando…» desaparece (`useIsFetching` no cuenta las consultas pausadas) y queda la lista vacía, sin
diálogo, hasta volver a la pestaña.

**El progreso del técnico es la excepción** (1.21.0; clave `['carga-tecnicos', 'mia']`). Se vuelve a pedir como el panel de carga: tras
cualquier escritura propia y con los avisos en directo; de respaldo, cada 5 min con el canal de avisos conectado y cada 30 s sin él. Lo de las
escrituras propias es la regla general de `queryClient.ts`, así que al guardar en el formulario de reparación se pide al momento, haya o no
canal. Pero no es una lista que alguien haya abierto, así que **si falla no
abre ningún diálogo**: con datos, se queda lo último que tenía; sin ellos (404 de un servidor anterior, 503 si fallan los puntos), la cabecera
no enseña nada.

## 3. La etiqueta del pie

`EtiquetaActualizado` (`shared/ui/EtiquetaActualizado.tsx`) recibe `actualizadoEn` (`dataUpdatedAt`), `sinActualizar`
(`isRefetchError`: falló el último refresco y hay datos) y `onRecargar`.

```mermaid
stateDiagram-v2
    [*] --> Normal: primera carga buena
    Normal: «Actualizado 10:42» (10 px, gris)
    Reintentando: sigue «Actualizado 10:42»
    SinActualizar: «⚠ Sin actualizar desde 10:42 · pulsa para reintentar» (ámbar)
    Normal --> Normal: refresco bueno (la hora avanza)
    Normal --> Reintentando: refresco con corte (1.er intento)
    Reintentando --> Normal: el reintento, 1 s después, sale bien
    Reintentando --> SinActualizar: el reintento también falla
    Normal --> SinActualizar: refresco con 4xx (sin reintento)
    SinActualizar --> SinActualizar: siguen fallando (la hora no se mueve, no se vuelve a anunciar)
    SinActualizar --> Normal: un refresco sale bien (automático o pulsado)
    SinActualizar --> Normal: pintado optimista de una escritura (hasta su recarga; la hora no cambia)
```

- **La hora** es la del último refresco bueno y se queda parada mientras falle. Si no es de hoy lleva la fecha:
  «desde 16/12 18:05». Mientras dura el aviso la etiqueta se repinta cada minuto, así que con el ámbar toda la noche la
  fecha aparece sola al cruzar la medianoche (la región viva solo se vuelve a anunciar entonces).
- **Pintado optimista** (casilla «Auto» de Stock y reasignar técnico en Asignaciones): `setQueryData` deja la consulta en
  `success`, así que **apaga el ámbar hasta la siguiente recarga** (la de la propia escritura, que lo vuelve a encender si
  falla). La hora no cambia: el pintado y su vuelta atrás conservan el `dataUpdatedAt` de antes (`updatedAt`).
- **Ámbar** = los colores del banner (`banner-bg`, `banner-text`), en un `<span>` dentro del botón: el botón conserva sus
  clases y el estado normal no cambia ni un píxel. En ámbar el texto pasa a 12 px y la línea crece 3 px.
- **Lector de pantalla:** una región viva (`role="status"`, `sr-only`) montada siempre al lado del botón. Vacía si todo va
  bien; al pasar a ámbar dice «Lista sin actualizar desde las 10:42.» una vez; al volver se vacía.
- **Tooltip** en ámbar: «El último refresco de esta lista ha fallado: lo que ves puede estar atrasado.»

### Pantallas con etiqueta (8)

| Pantalla | Consulta |
|---|---|
| Pendientes (Reparaciones / Glass) | `useAsignaciones(tipo)` |
| Pulidos pendientes | `useAsignaciones('PULIDO')` |
| Asignaciones | `useAsignacionesTodas` |
| Historial (R/G) | `useHistorial(tipo)` |
| Historial de pulidos | `useHistorial('PULIDO')` |
| Stock actual | `useComponentesStock` |
| Proveedores | `useProveedoresComponentes` |
| Pedidos | `useLineasPedido`: junta dos consultas; `isRefetchError` si falla **cualquiera** y la hora es la más antigua |

**No llevan aviso:** los números de las pestañas de Pendientes (`useContadoresPendientes`), los badges del lateral, el progreso del técnico en la
cabecera, la campana y las pantallas sin etiqueta (IMEIs, Clientes, Stock de teléfonos…).

## 4. En el móvil

Pendientes va en tarjetas (1.9.0); la etiqueta sale al final, a la derecha. El aviso cabe en una línea a 390 px y, si no
cabe, baja de línea sin desbordar. Con muchas tarjetas hay que bajar para verlo (aceptado el 17/12; repetirlo junto al
título queda para otra versión).

## 5. Dónde está

- Reintento y política de errores: `src/shared/api/queryClient.ts` (`reintentarConsulta`, `QueryCache.onError`).
- Contrato de errores e intervalos: `src/shared/api/refresco.ts`.
- Banner: `src/shared/api/conexion.ts`, `src/app/shell/ConnectionBanner.tsx`. Timeout de 15 s: `TIMEOUT_MS` en
  `src/shared/api/client.ts`.
- Etiqueta: `src/shared/ui/EtiquetaActualizado.tsx`. Pedidos: `ConsultaLineas` en `src/modules/almacen/pedidos/api.ts`.

## 6. Pruebas

- `queryClient.test.tsx`: reintento (corte → acierto, dos cortes → un diálogo, corte de red y timeout, 4xx y mutaciones sin
  reintento, `retry: false` de los tests).
- `EtiquetaActualizado.test.tsx`: estado normal idéntico, ámbar, fecha de otro día (también al cruzar la medianoche),
  región viva, consulta real.
- `stock/api.test.tsx` y `asignaciones/api.test.tsx`: el pintado optimista y su vuelta atrás conservan la hora.
- El test de cada una de las 8 pantallas: un refresco fallido pinta el aviso en su pie.
- `tests/local/movil-pendientes.spec.ts`: el aviso no desborda a 390 px. `tests/local/escritorio-intacto.spec.ts`: 0 píxeles.
- Preprod con datos reales: con la lista abierta, bloquear la URL de la lista con el bloqueo de peticiones de DevTools o
  parar el backend de preprod hasta el siguiente refresco → ámbar con la hora parada; desbloquear o arrancar → vuelve sola.
  **Nunca** con el modo «Offline» ni quitando la red (no saldría ámbar, ver §2). En el móvil, parando el backend.
