# Módulo Ventas · Simulador, entrega 1

Estado: **entrega 1 hecha, sin número de versión asignado** (rama `dev_ventas_simulador`). La escritura en la hoja va **apagada por
defecto**. Diseño: `docs/superpowers/specs/2026-12-14-ventas-simulador-registro-design.md`; plan:
`docs/superpowers/plans/2026-12-14-ventas-simulador-entrega1.md`. Estructura de módulos: `docs/arquitectura.md` §5.

## 1. Qué hace

Logística trabaja los pedidos de venta B2B en una hoja de cálculo, pestaña «Registro actividad»: busca los móviles, teclea el IMEI en
la columna L, apunta notas, pone el OK de enviado en la M y teclea a mano los pedidos que no entran por ningún script. Desde la fase 1
(`pedidos.md` §2.5) el ERP **lee** esa pestaña para los pedidos del marketplace B2B y les reserva móvil.

Esta entrega hace que logística pueda **trabajar desde el ERP** y que el ERP **escriba** lo que hace en la hoja:

- **Picar un IMEI** en la línea de un pedido (la misma celda de IMEI que Pedidos, con sus ayudas y la comprobación con NSYS).
- **Apuntar una nota** en lugar del IMEI («Llega 29»), con el botón ✎ de la línea.
- **Dar el OK** de enviado.
- **Poner un pedido «en espera»**: se sueltan sus reservas hasta que se quita la espera.
- **Una nota del pedido** (solo del ERP, no se escribe en la hoja).

La pestaña **no se borra**: sigue siendo la copia que leen contabilidad, el motor de precios de la hoja, el panel y el resto de
scripts. Crear y editar pedidos desde el ERP no está en esta entrega (§8).

## 2. De dónde salen los datos

La lectura es la de Pedidos (`LecturaSimulador`, cada 5 minutos, últimas 5.000 filas), ampliada:

- Lee los pedidos abiertos de **todos los clientes menos los de reventa**, que llegan solos de otra hoja con el IMEI ya puesto
  (ajuste `ventas.simulador.excluidos`). Con la escritura apagada sigue leyendo solo al cliente del marketplace, como antes.
- Un **bloque es un pedido (Order id) de un cliente**. La cabecera sale de la primera fila: cliente (F), fecha (D), línea de
  facturación y forma de pago (B y C, solo lectura), id del marketplace (N, si lo hay) y **origen**: ERP, marketplace B2B, web
  (la solicitud empieza por «WEB») u hoja (el resto: hoja de peticiones o tecleados a mano).
- Entran los pedidos de los últimos 14 días sin fecha de factura. Con fecha de factura el pedido queda **cerrado**: se ve con «Ver
  cerrados» y no se toca.
- Las líneas de **móvil** siguen siendo filas de Pedidos (canal Simulador), con su reserva, avisos, marcas e historial. Los
  **complementos** (envíos, extensiones de garantía, cajas) se ven con su precio, sin IMEI ni reserva.
- **Precios e IVA** los pone el motor de la hoja y el ERP los lee; no copia sus reglas. Si la celda del SKU (columna **G**) lleva la
  nota de aviso de tarifa que pone el script de la hoja, la línea enseña el aviso («−11 € de tarifa»).
- Lo que dice la **columna L** (como en la fase 1): 15 cifras = IMEI; cualquier otro texto = **nota** (la línea sigue pendiente y con
  reserva). En la **M**, «OK» con color = enviado; «cancel…» = línea quitada.

Datos propios, en tablas nuevas (solo se añaden; la versión anterior sigue funcionando sobre la misma base):

| Tabla | Qué guarda |
|---|---|
| `Venta_pedido` | Cabecera del pedido: Order id (único), cliente, fecha, origen, id del marketplace, en espera, nota, fecha de factura |
| `Venta_linea` | Lo que el ERP sabe de cada línea de móvil frente a la hoja: último valor visto de L y M, lo que el ERP quiere escribir (`L_ERP`, `OK_ERP`), el OK con hora y usuario, el conflicto, el precio y el aviso. **Es también la cola de escritura**: `PENDIENTE_DESDE` no nulo = falta volcar |
| `Venta_complemento` | Las líneas que no son móviles, solo para enseñarlas; se reescriben en cada lectura |

El historial de cada línea sigue en `Pedido_fila_cambio`.

## 3. Cómo se escribe en la hoja

```mermaid
flowchart LR
  subgraph Hoja["Simulador de movimientos (hoja de cálculo)"]
    RA["«Registro actividad»"]
    MP["Motor de precios<br/>(pasada cada 30 min)"]
    SC["Scripts: marketplace B2B,<br/>hoja de peticiones, web, reventa"]
  end
  subgraph ERP
    LEC["Lectura (pedidos)<br/>cada 5 min"]
    PF[("Pedido_fila<br/>canal SIMULADOR")]
    VP[("Venta_pedido")]
    COLA[("Venta_linea<br/>(cola: PENDIENTE_DESDE)")]
    ESC["Escritor de la hoja (ventas)<br/>cada 20 s"]
    WEB["Vista «Simulador»<br/>bloques"]
  end
  SC -->|escriben filas| RA
  MP -->|precio, IVA, fecha factura| RA
  RA -->|lee| LEC
  LEC --> PF
  LEC --> VP
  WEB -->|picar, nota, OK, espera| PF
  WEB --> VP
  PF --> COLA
  VP --> COLA
  COLA --> ESC
  ESC -->|L, M, R| RA
  CONT["Contabilidad, panel"] -->|leen| RA
```

**Base de datos primero, hoja después.** Cada acción se guarda en el ERP (con historial y usuario) y deja la línea en la cola
(`Venta_linea.PENDIENTE_DESDE`). Una tarea (`TareaVolcado`, cada 20 s, solo existe con el interruptor encendido) la procesa; si no
hay ninguna línea a la que le toque intentarlo, no lee la hoja. La pantalla enseña la línea como «pendiente de volcar».

**Reintentos.** Una línea que falla por sí misma (no se encuentra su fila, su IMEI ya está en otra fila, no se confirma, Google
rechaza su celda) espera cada vez más antes del siguiente intento: 20 s, 40 s, 80 s… hasta 30 min (`Venta_linea.ULTIMO_INTENTO`).
Tras **10 intentos** queda en **error final**: ya no se reintenta sola, sale «⚠ sin volcar» con el último error y el botón
«Volver a escribir lo del ERP», que la devuelve a la cola desde cero (también lo hace cualquier cambio nuevo en la línea). Un fallo
de Google o de la hoja entera (429, 5xx, sin permiso, sin respuesta, columnas movidas) no es culpa de ninguna línea: no les cuenta
intento y **para todo el volcador** 1 min, 2 min, 4 min… hasta 30 min; la barra enseña el error. Si Google rechaza el lote por una
celda (400), se reintenta línea a línea y solo falla la mala.

**La lectura y el volcador no se mezclan.** Comparten un cerrojo: la lectura de cada 5 min (leer la hoja, comparar con lo que quiere
el ERP y aplicar) espera a que termine la pasada del volcador, y el volcador no empieza mientras la lectura está en marcha (lo
intenta 20 s después). Así la lectura nunca compara con una foto de la hoja anterior a una escritura.

**Antes de escribir** se vuelve a leer la ventana de la hoja, se localiza cada línea y se comprueba que la celda tiene **el último
valor que vio el ERP** (o ya el que el ERP quiere escribir). Si no, no se escribe y la línea queda «Cambiada en el Simulador». Todas
las celdas de la pasada van en **una sola petición** `batchUpdate`, y **justo después se vuelve a leer** para confirmar que quedó lo
escrito; si no cuadra, la línea sigue pendiente y se avisa. **Un IMEI nunca se escribe en dos filas:** si ya está en otra fila del
mismo pedido, o de otro pedido sin fecha de factura y sin «cancel…» en la M, no se escribe (un móvil devuelto sí puede salir en un
pedido nuevo: la fila facturada no cuenta).

**Cómo se encuentra la fila:** por una huella (Order id + SKU + orden del SKU dentro del pedido), nunca por el número de fila,
porque otros scripts insertan y borran filas. Si la ventana de lectura corta un pedido por arriba, **no se toca** ese pedido; si
dos filas comparten huella, tampoco. Dentro de un pedido, las líneas del mismo SKU se emparejan primero por el IMEI que ya tienen
(el picado en el ERP o el de la hoja) y después por orden: picar una de varias líneas iguales nunca cambia qué fila es de qué línea.

| Acción | En la hoja |
|---|---|
| Picar IMEI | L = el IMEI, como número (igual que lo teclea logística) |
| Nota sin IMEI | L = el texto de la nota (hasta 60 caracteres; 15 cifras solas se rechazan: es un IMEI) |
| Quitar la nota | L vacía |
| Quitar el IMEI | L vacía y, si la línea tenía el OK, también **M sin OK** (van juntas: la hoja nunca queda con un OK y la L vacía) |
| OK | M = «OK» con **color de fondo verde** (el script de la hoja solo da por bueno un OK coloreado) y R = fecha y hora en que se escribe en la hoja (`dd/MM/yyyy HH:mm:ss`, hora de Madrid) **si estaba vacía** |
| Quitar el OK | M vacía y sin color; la R no se toca |
| Fecha de factura (E) | **No la escribe el ERP**: la pone el motor de la hoja, en su pasada de 30 minutos, cuando todos los móviles del pedido tienen el OK con color |

La escritura por API no dispara los disparadores de edición de la hoja; por eso el ERP pone la R él mismo y el motor de precios
recoge el resto en su pasada. Antes de escribir se comprueba también que la cabecera de la hoja sigue en su sitio (L = IMEI, M =
«Rectifica»; la R sin cabecera): si las columnas se mueven, **no se escribe**.

## 4. Quién manda en cada columna

| Quién | Qué |
|---|---|
| **El ERP** | Las filas del bloque, F (cliente), G (SKU), H (cantidad), **L** (IMEI o nota) y el **OK de la M** (con la R) |
| **La hoja** | Precio (I y J), IVA (K), línea de facturación (B), forma de pago (C), fecha de factura (E), «cancel…» en la M y de la N en adelante |

El ERP **no escribe en la E** ni toca colores salvo el verde del OK. Un cambio hecho en la hoja en algo que es del ERP **no se pisa**:

### «Cambiada en el Simulador»

Cuando la L o la M de la hoja ya no es lo que el ERP vio ni lo que quiere escribir, la línea se marca «Cambiada en el Simulador» y
enseña los dos valores con dos salidas:

- **Quedarme con lo de la hoja**: el ERP adopta lo que hay en la hoja y deja de querer escribir esa columna. Si la L de la hoja es
  un IMEI, la fila lo toma (y se sueltan las reservas de ese IMEI en otras filas). Si la L está **vacía o es una nota**, la fila
  **suelta su IMEI**, como al quitarlo en Pedidos: el móvil vuelve al stock y la línea queda abierta para picar otra vez (si ya
  estaba cerrada, se reabre). Lo que la otra columna tenga pendiente de volcar se queda en la cola.
- **Volver a escribir lo del ERP**: la cola vuelve a intentarlo con el valor del ERP, desde cero.

Si la hoja cambió la L de una línea que el ERP sigue, las reservas de esa línea se sueltan como siempre. Una línea cancelada en la M
(«cancel…», 1.3.0) se trata como línea que ya no está.

## 5. Cuando algo falla

| Caso | El ERP | Logística ve |
|---|---|---|
| Google no responde, cuota (429), error de Google (5xx), tiempo agotado | La línea sigue en cola sin contarle intento; el volcador se para 1 min, 2 min… hasta 30 min | «Pendiente de volcar»; el error en la barra; aviso «Hay cambios sin volcar desde hace más de 15 min» si pasan 15 min |
| La lectura falla | Usa la última buena | «Última lectura del Simulador hace X min» |
| La cuenta no es Editor (403) | No escribe; el volcador se para como arriba | «El ERP no puede escribir en el Simulador» |
| Google rechaza el lote por una celda (400) | Reintenta línea a línea; solo falla la mala | El error en la línea |
| Una línea falla 10 veces | Deja de reintentarla (error final) | «⚠ sin volcar» con el último error y «Volver a escribir lo del ERP» |
| Celda cambiada en la hoja | No la pisa | «Cambiada en el Simulador» con las dos salidas |
| La fila ya no está, el pedido lo corta la ventana, o dos filas comparten huella | No escribe; reintenta con espera creciente | «No se encuentra la fila en el Simulador» |
| El IMEI ya está en otra fila de la hoja | No escribe; reintenta con espera creciente | «El IMEI ya está en otra fila del Simulador: no se escribe» |
| Se mueven las columnas de la hoja, o la R tiene cabecera | No escribe; el volcador se para como arriba | «Las columnas del Simulador no están donde se esperan (L = IMEI, M = Rectifica)» o «Las columnas del Simulador han cambiado: no se escribe» |
| Una celda de la hoja más larga que su columna en el ERP (L 60, B 10, C 40, N 60, cliente 150) | La guarda recortada; un pedido que no se puede guardar no frena a los demás | Aviso «No se pudo poner al día Ventas» en la lectura |
| Escrito pero no confirmado al releer | Lo deja pendiente | «Escrito pero no se confirma» |
| Pedido facturado | No deja editar (409 y los controles deshabilitados) | Los controles de la línea y del pedido salen deshabilitados |
| Interruptor apagado | Las escrituras responden 409 | «La fase 2 del Simulador está apagada» |
| Dos personas en la misma línea | 409 con clave de idempotencia en cada escritura | El error del servidor |

Los registros del servidor solo llevan recuentos y nombres de excepción: nunca el id de la hoja ni los valores de las celdas.

## 6. Ajustes

| Ajuste | Qué hace |
|---|---|
| `ventas.simulador.escribir` | `false` por defecto. Enciende la escritura, la tarea de volcado y la vista editable. Sin `pedidos.simulador.hoja` rellena se queda apagado. **Al encenderlo hay que recargar la página** del navegador para ver la vista nueva |
| `ventas.simulador.excluidos` | Clientes que no entran (reventa), separados por comas |
| `pedidos.simulador.hoja` | La hoja de cálculo que se lee y se escribe |
| `pedidos.simulador.pestana` | Pestaña (por defecto «Registro actividad») |
| `pedidos.simulador.cliente` | Cliente del marketplace B2B: decide qué pedidos tienen ese origen |
| `pedidos.simulador.activo` | Enciende la lectura (fase 1); sin ella no hay nada que escribir |
| `pedidos.simulador.filas` | Filas que se leen (5.000 por defecto): es la ventana |
| `pedidos.simulador.dias-entrada` | Días hacia atrás en que un pedido sin factura entra (14) |

**Requisito para escribir:** la cuenta de servicio del ERP tiene que ser **Editor** de la hoja (hasta ahora bastaba Lector).

**Despliegue, en este orden:** 1) la migración `sql/migracion-ventas-simulador.sql` (solo añade tablas; antes, la copia de
seguridad), 2) el servidor, 3) la web. Sin las tablas, la vista del Simulador responde 500 y la web avisa «No se pudo cargar la vista
del Simulador» aunque el interruptor esté apagado. El interruptor se enciende después, cuando todo está desplegado.

**Vuelta atrás:** apagar `ventas.simulador.escribir`. La vista vuelve a la de solo lectura y la lectura a un solo cliente. Lo ya
escrito está en la hoja; antes de apagar hay que mirar que la cola esté vacía (o apuntar las líneas pendientes).

## 7. Pantalla y permisos

Teléfonos › Pedidos, selector «Pedidos | Simulador (n)». Con la escritura encendida la vista Simulador son los **bloques**: barra
(cliente, «Solo pendientes», «Con avisos», «Ver cerrados», buscador por Order id, id del marketplace, SKU o IMEI), la línea de estado
de la lectura y de la cola, y una cabecera por pedido con su origen, pendientes, avisos y menú ⋮ (poner o quitar espera, nota del
pedido). Cada línea: SKU · Cant. · Precio · IMEI / nota · OK · Estado · ✎. La API es `/api/ventas/simulador` y exige el rol
**LOGISTICA**; con el interruptor apagado, o sin pedidos de ventas, la vista de Pedidos es la de antes. El código web de esta vista
vive en `modules/telefonos/pedidos/simulador` porque es una pantalla de Teléfonos › Pedidos y reutiliza su celda de IMEI.

## 8. Qué traen las entregas 2 y 3

- **Entrega 2, crear y editar:** formulario de pedido con «SKU × n», número de pedido del mismo turno que los scripts (con
  comprobación después de escribir), marcas ocultas en las filas del ERP, insertar y borrar filas, editar y cancelar pedidos del ERP.
- **Entrega 3, hoja de peticiones:** las peticiones de los clientes grandes entran en el ERP y la respuesta (SKU, IMEI o comentario)
  se escribe en esa hoja.
- **Un solo corte:** las tres entregas se prueban por separado y se activan juntas, para no trabajar nunca en dos sitios a la vez.

## 9. Decisiones

- **Base de datos primero, hoja después**, con la comprobación antes y después de escribir: preferimos no escribir a pisar lo que la
  hoja cambió.
- **La cola es la propia `Venta_linea`**, no una tabla aparte: una línea tiene a lo sumo un valor pendiente de L y de M.
- **El ERP no escribe la fecha de factura ni los precios:** son del motor de la hoja, que contabilidad ya lee.
- **El módulo nace en `ventas`** (servidor); las líneas siguen siendo de Pedidos para no duplicar reservas, celda y avisos.
- **Sin ficha de cliente:** el nombre es el de la columna F tal cual.
