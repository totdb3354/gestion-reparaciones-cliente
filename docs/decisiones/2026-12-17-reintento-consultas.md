# Las consultas reintentan una vez ante un corte; las escrituras, no

Fecha: 17/12/2026 · Versión: sin número (aviso «Sin actualizar») · Módulo: [web-listas-y-refresco.md](../modulos/web-listas-y-refresco.md) ·
Spec: [2026-12-17-aviso-sin-actualizar-design.md](../superpowers/specs/2026-12-17-aviso-sin-actualizar-design.md) §4

## Contexto

La web no reintentaba nada: `crearQueryClient` ponía `retry: false` a consultas y mutaciones, y `main.tsx` no lo cambiaba.
El 17/12 la red de la oficina perdía ~15 % de paquetes. Con la etiqueta «Sin actualizar» nueva, un solo paquete perdido en un
refresco de fondo pondría la lista en ámbar aunque el siguiente intento, un segundo después, hubiera salido bien: un aviso
que salta por nada se acaba ignorando.

Lo que no se puede cambiar:

- El límite de **15 s por petición** (`TIMEOUT_MS`) no se sube ni tiene excepciones.
- Las **escrituras** llevan Idempotency-Key, pero repetir una escritura sin que el usuario lo sepa cambia lo que ve (un
  diálogo que tarda más, un 409 donde esperaba un corte). El diálogo «Sin conexión…» ya le dice que no se guardó.

## Opciones

| Opción | Pros | Contras |
|---|---|---|
| **Sin reintento** (como estaba) | Nada cambia; el fallo se ve al momento | Con pérdida de paquetes, el aviso ámbar salta por nada |
| **Un reintento, solo ante un corte** (`ConexionError`: red, timeout, 5xx), solo en consultas | Un paquete suelto no cuenta; un 4xx no se repite (el servidor ya ha contestado) | Un fallo de verdad tarda ≈1 s más en verse (≈31 s si son dos timeouts) |
| **El de TanStack por defecto** (3 reintentos, cualquier error, 1 + 2 + 4 s) | Sin código | Repite 4xx; con timeouts, más de un minuto hasta avisar |
| **Reintentar también las escrituras** | Una escritura con un paquete perdido saldría sola | El usuario no decide; con un timeout, la escritura puede haber llegado y se repite (la Idempotency-Key lo evita en el servidor, pero el usuario espera ≈31 s sin saber nada) |

## Decisión

La segunda (Imad, 17/12, al aprobar el prototipo). `reintentarConsulta(fallos, error)` en `shared/api/queryClient.ts`:
`error instanceof ConexionError && fallos < 1`. Espera de TanStack entre intentos: 1 s. Las mutaciones siguen con
`retry: false`. Los tests siguen pudiendo apagarlo con `crearQueryClient({ retry: false })`; las consultas que ya llevaban
`retry: false` propio (tipo de cambio, ficha NSYS) lo conservan.

## Consecuencias

- Los reintentos van **dentro del mismo fetch** de TanStack: el estado de error, `errorUpdateCount` y `QueryCache.onError`
  llegan una sola vez, al agotar el reintento. El diálogo de la carga inicial sigue saliendo **una vez**, y la regla del
  contrato (`data === undefined && errorUpdateCount === 1`) no cambia.
- La etiqueta ámbar sale tras agotar el reintento: un paquete suelto no la enciende.
- El banner de conexión sigue encendiéndose en el primer intento fallido (lo enciende el cliente HTTP) y se apaga si el
  reintento acierta: puede parpadear ≈1 s, como ya hacía.
- **Peor caso: ≈31 s** (15 s + 1 s + 15 s) hasta que una consulta con dos timeouts cuenta como fallida. En la carga inicial,
  la capa «Cargando…» dura eso. Con un corte de red o un 5xx el fallo es inmediato y solo se añade ≈1 s.
- Con la pestaña oculta o sin red en el PC (evento `offline`), TanStack pausa el reintento hasta que la pestaña vuelve a verse o vuelve la red: sin red no hay ámbar, lo avisa el banner. No se usa `networkMode: 'always'` (Imad, 17/12).
- El «Deshacer» de la columna Técnico (`filaParaDeshacer`) espera ≈1 s más cuando el servidor está caído.
