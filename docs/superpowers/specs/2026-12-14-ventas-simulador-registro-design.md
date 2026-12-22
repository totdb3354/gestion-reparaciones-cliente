# Ventas · Fase 2 del Simulador: logística trabaja el «Registro actividad» desde el ERP

Fecha: 2026-12-14 · Estado: **entrega 1 probada en preprod; entrega 2 hecha y revisada (decisiones 17-35), pendiente de preprod** (actualizado 22/12) ·
Prototipo: `assets/2026-12-14-ventas-simulador-bloques-prototipo.html`
Datos privados (clientes, ids de las hojas, cuentas, personas): en `Apuntes/simulador-integracion/`, fuera del repo.
Parte de: fase 1 (`2026-11-30-pedidos-simulador-b2b-design.md`, en producción desde la 0.9.51) y 1.3.0
(`2026-12-03-simulador-cancelado-en-m-design.md`). Estructura de módulos: `docs/arquitectura.md` §5.

## 1. Objetivo

Hoy logística trabaja los pedidos de venta B2B **en la hoja** «Simulador de movimientos», pestaña «Registro actividad»: busca los
móviles, teclea el IMEI en la L, apunta notas («Llega 29»), pone el OK de enviado en la M y teclea a mano los pedidos que no entran
por ningún script. El ERP solo lee esa pestaña para los pedidos del marketplace B2B (fase 1) y les reserva móvil.

Con esta fase **logística trabaja solo en el ERP** y el ERP **vuelca** lo que hace en «Registro actividad». La pestaña no se borra:
queda como copia y sigue siendo lo que leen contabilidad (Power Query → Holded), el motor de precios de la hoja, el Panel y el resto
de scripts. Nada de eso cambia.

**Fuera de esta fase:** la pestaña «Pedidos web»; un maestro de clientes en el ERP (ficha, NIF, dirección); la factura con número
fijo; llevar los bloques a Pedidos (ShippyPro), que queda como idea si esto funciona bien.

## 2. Decisiones (con el responsable del ERP, 02/12 y 14/12/2026)

| # | Decisión |
|---|---|
| 1 | Primero «Registro actividad»; «Pedidos web» en otra fase |
| 2 | Un **bloque = un pedido (Order id) de un cliente**. Una sola vista «Simulador» con todos los clientes |
| 3 | Entran **todos los pedidos abiertos de cualquier cliente menos los de reventa**, que llegan solos de otra hoja con el IMEI ya puesto: no hay nada que picar |
| 4 | **Sin ficha de cliente.** El ERP escribe el nombre tal como está en la columna F; la lista sale de los nombres del Registro. Contabilidad sigue cruzando con su maestro |
| 5 | **Quién manda.** El ERP: filas del bloque, F, G, H, L (IMEI o nota) y el OK de la M (con la R). La hoja: precio (I/J), IVA (K), línea de facturación (B), forma de pago (C), «cancel…» en la M y de la N en adelante. Un cambio en la hoja de algo del ERP no se pisa: «Cambiada en el Simulador» |
| 6 | **Precios: los pone el motor de la hoja** y el ERP los lee. El ERP no copia sus reglas |
| 7 | **Todas las líneas pendientes reservan**, en el canal `SIMULADOR` (detrás de Distribuidores, delante de las webs), por antigüedad |
| 8 | Pedidos que crea un script (marketplace, hoja de peticiones, web): en el ERP **solo se pica IMEI, nota y OK**. Los creados en el ERP se editan enteros |
| 9 | Complementos (GLS24, GLS72, 12M10, BoxIphoneSmall): **como en la hoja**, líneas normales que añade la persona; sin automatismos |
| 10 | «SKU × n» en el formulario crea n líneas (una por móvil) |
| 11 | Filas del ERP marcadas con **metadatos ocultos de fila** de Sheets; respaldo: Order id + SKU + orden |
| 12 | **Order id del mismo turno** que los scripts (mayor de la A + 1) con comprobación después de escribir |
| 13 | Rol **LOGISTICA** (como Pedidos): quien lo tiene hace todo; solo TECNICO no ve la vista |
| 14 | Pantalla con la forma de los **pedidos de componentes** (tabla agrupada + formulario de pedido), parecida a la hoja |
| 15 | **Tres entregas probadas por partes y un solo corte**: nunca se trabaja en dos sitios a la vez |
| 16 | Arquitectura **mixta**: las líneas siguen siendo `Pedido_fila` (canal SIMULADOR); lo nuevo nace en el módulo `ventas` |

### 2.1 Decisiones al implementar la entrega 2 (21-22/12/2026)

Cambian o concretan lo de arriba y lo de §5-§8; el plan es `plans/2026-12-21-ventas-simulador-entrega2.md`.

| # | Decisión |
|---|---|
| 17 | **Dos colas.** Las celdas (L, M, R) siguen en `Venta_linea` (entrega 1); las filas que crea el ERP (crear, borrar, cambiar G/H) van en `Venta_fila`, una por fila de la hoja (§8). No hay `Venta_volcado` |
| 18 | **Marca oculta solo en las filas que crea el ERP**: metadato de fila de Sheets `erp-vfila=<ID_VFILA>` (visibilidad de proyecto, rango de una fila). El escritor encuentra esas filas por la marca, nunca por un número de fila guardado. Las filas de los demás pedidos se siguen encontrando por huella (Order id + SKU + orden) |
| 19 | **Marca repetida = ambigua, nunca «no está».** Si una marca sale en dos filas (una fila copiada o insertada que arrastra la marca), si una fila lleva dos marcas o si sale la marca de una fila ya borrada, el ERP no toca ninguna de esas filas: ni escribe, ni la vuelve a crear, ni la cierra, ni la da de alta como nueva (reservaría otro móvil). Se avisa en el log |
| 20 | **Orden de cada pasada del escritor:** primero la **estructura** (un `batchUpdate` por pedido, operaciones de abajo arriba para que cada índice siga valiendo), relectura y comprobación; después las **celdas**, con la tabla recién releída. Si algo no cuadra al releer, no se da por hecho |
| 21 | **Pedido nuevo:** filas insertadas debajo de la última fila con datos, con su contenido y su marca en la misma petición. Se escriben **A, B, C, D, F, G y H** (B y C copiadas del último pedido del cliente en la ventana leída; D como fecha de verdad); nunca E, I-K (las pone el motor), L/M/R al crear ni de la N en adelante. Las columnas se confirman en preprod contra la copia del Simulador |
| 22 | **Línea añadida** a un pedido ya escrito: antes de su primera fila de complemento, o detrás de su última fila |
| 23 | **Order id:** al crear, el mayor de la A leída, de `Venta_pedido` y de los pedidos del Simulador en `Pedido_fila`, más uno, saltando los ocupados (si dos se crean a la vez, el segundo prueba con el siguiente). Si al ir a escribir el número ya está en la A en filas sin marca del ERP, **se renumera en la base antes de escribir** y se escribe con el nuevo; si aparece después (choque en el mismo segundo), se reescribe la A de las filas propias. El pedido guarda el número de antes (`NUMERO_CAMBIADO_DE`) y la web avisa «Número cambiado de N a M» |
| 24 | **Editar** = añadir líneas, quitar líneas y cambiar SKU o cantidad **de los complementos**. Un móvil ya creado no cambia de SKU ni de cantidad: se quita y se añade otro (así su reserva se suelta y la nueva se pide por el camino de siempre). Cliente y fecha no cambian tras crear |
| 25 | **Quitar una línea** la deja siempre en `BORRAR`, también si aún no estaba en la hoja (el escritor podría estar escribiéndola en ese momento). El escritor borra la fila de la hoja (o, si no llegó a estar, nada), la pasa a `BORRADA` y solo entonces cierra la `Pedido_fila` del móvil; su reserva la suelta la pasada de reservas. Una línea con el OK o con un IMEI picado no se quita (409 «Esa línea ya tiene el OK: no se quita» / «Quita antes el IMEI de la línea») |
| 26 | **Cancelar pedido** = quitar las líneas sin OK ni IMEI. Si no queda ninguna, el pedido queda cancelado (`CANCELADO_EN`) y deja de verse (204). Si quedan, el pedido sigue con ellas (200) y la web avisa «No se canceló del todo: quedan N líneas con OK o IMEI». La confirmación dice «Se quitan de la hoja las líneas sin OK ni IMEI. Las que tienen OK o IMEI se quedan.» |
| 27 | **Catálogo del formulario:** los SKUs de móvil del Simulador de los últimos 180 días y los complementos fijos, como sugerencias; quien valida es el servidor al guardar (un SKU de móvil que el maestro no conoce para el Simulador se rechaza: no reservaría nunca). Clientes: los del Registro sin los excluidos; se puede escribir uno nuevo |
| 28 | **Interruptor apagado:** todo lo nuevo responde 409 («La fase 2 del Simulador está apagada») y no se escriben marcas. Mientras quede alguna `Venta_fila` viva, la lectura **sigue respetando** marcas y filas por crear (decisión 35); sin ninguna, todo es como antes de la entrega 2 |

Decisiones añadidas tras la revisión final (22/12):

| # | Decisión |
|---|---|
| 29 | **Order id en espera.** Un pedido del ERP sin ninguna fila escrita todavía deja su Order id «en espera» en la lectura: un pedido de script con ese mismo número no se funde con él (se importa cuando el escritor renumera el del ERP). Si la espera dura, hay aviso en el log y en el estado. La lectura **nunca cambia el cliente ni la fecha** de un pedido del ERP (el ERP es dueño de F y D) |
| 30 | **Pedido vaciado o cancelado sin llegar a la hoja suelta su número.** Su Order id pasa a una lápida no numérica (`N-cancelado-ID`) y el número anterior queda en `NUMERO_CAMBIADO_DE`. Quitar la última línea de un pedido así **lo cancela**. La lectura ignora del todo las filas con marca de un pedido con lápida (también sus complementos) hasta que el escritor las borra, y ninguna fila con marca del ERP crea un pedido nuevo ni se une a otro. Un renumerado solo se aplica si el pedido sigue con el número que vio el plan y no está cancelado |
| 31 | **Borrar o cambiar por número de fila:** justo antes, el escritor vuelve a buscar las marcas; si la fila objetivo se movió, no escribe en esa pasada. Si al releer parece que cayó en otra fila, conflicto «*» y ERROR «posible fila equivocada» en el log (con la fila escrita y la de la marca). Logística no debe ordenar la pestaña mientras el ERP escribe |
| 32 | **No se borra una fila con IMEI u OK.** Una línea quitada cuya fila tiene IMEI en la L u OK en la M, o con IMEI u OK puesto en el ERP después de quitarla, no se borra: queda en conflicto. Su `Pedido_fila` solo se cierra sin IMEI |
| 33 | **Avisos visibles y salida.** El error o conflicto de una `Venta_fila` llega a la vista (`avisoHoja`, texto fijo en castellano, nunca el texto de Google) y la web lo enseña en lugar de «⏳ por crear/quitar». Quitar, editar o cancelar limpian el conflicto. Un complemento que se está quitando se ve «⏳ por quitar de la hoja» (`porBorrar`), sin ✕ y fuera del formulario de editar. Las filas en conflicto no reciben escrituras de celdas, salvo L/M de una fila quitada en conflicto L/M (así se puede resolver desde el ERP). Los pendientes antiguos cuentan también las `Venta_fila` |
| 34 | **Marca perdida.** Una fila quitada cuya marca no aparece solo se da por borrada si no queda en la ventana una fila sin marca con el mismo pedido y SKU. Si llega a error final por eso, un segundo «quitar» de una persona la da por borrada (`FORZAR_BORRADO`), con los mismos 409 de OK e IMEI |
| 35 | **Apagar no es una vuelta atrás limpia** una vez hay pedidos del ERP: antes de apagar la escritura, la cola debe estar vacía (o cancelar los pedidos aún por crear); las filas `EN_HOJA` se quedan y la lectura sigue respetando sus marcas (una búsqueda de marcas por pasada) |

## 3. Visión general

```mermaid
flowchart LR
  subgraph Hoja["Simulador de movimientos (Google Sheets)"]
    RA["«Registro actividad»"]
    MP["Motor de precios<br/>(comprobarRectificaciones, 30 min)"]
    SC["Scripts: marketplace B2B,<br/>hoja de peticiones, web, reventa"]
  end
  subgraph ERP
    LEC["Lectura (pedidos)<br/>cada 5 min"]
    PF[("Pedido_fila<br/>canal SIMULADOR")]
    VP[("Venta_pedido")]
    COLA[("Venta_linea + Venta_fila<br/>(colas)")]
    ESC["Escritor de la hoja (ventas)"]
    WEB["Vista «Simulador»<br/>bloques + formulario"]
  end
  SC -->|escriben filas| RA
  MP -->|precio, IVA, fecha factura| RA
  RA -->|lee| LEC
  LEC --> PF
  LEC --> VP
  WEB -->|picar, nota, OK, crear| PF
  WEB --> VP
  PF --> COLA
  VP --> COLA
  COLA --> ESC
  ESC -->|L, M, R, filas nuevas| RA
  CONT["Contabilidad, Panel"] -->|leen| RA
```

| Pieza | Módulo | Qué hace |
|---|---|---|
| Lectura del Registro | `pedidos` (`LecturaSimulador`, ampliada) | Lee los pedidos abiertos de todos los clientes menos reventa, más las notas de la G |
| Líneas | `pedidos` (`Pedido_fila`, canal SIMULADOR) | Reserva, celda del IMEI, avisos de NSYS, marcas e historial, como hoy |
| Cabecera del pedido | `ventas` (nuevo) | Order id, cliente, origen, en espera, nota, id del marketplace |
| Cola y escritor de la hoja | `ventas` (nuevo) | Vuelca L, M, R y filas; marcas ocultas; turno del Order id; «Cambiada en el Simulador» |
| Pantallas | web, `modules/ventas` | Vista de bloques y formulario «Nuevo/Editar pedido» |

## 4. Lectura y bloques

**Qué se lee:** en la vuelta de 5 minutos de hoy, las últimas 5.000 filas de «Registro actividad», de **todos los clientes salvo los
del ajuste `ventas.simulador.excluidos`** (reventa).

**Qué pedidos entran:**
- sin fecha de factura (E vacía) y de los **últimos 14 días**, como en la fase 1;
- los creados en el ERP, mientras sigan abiertos, aunque tengan más de 14 días;
- con fecha de factura, el pedido queda **cerrado**: se ve con «Ver cerrados» y no se edita.

**Cabecera del bloque** (de la primera fila del pedido): cliente (F), fecha (D), línea de facturación y forma de pago (B, C; solo
lectura), id del marketplace (N de la primera fila, si lo hay) y **origen**:

| Origen | Cómo se reconoce |
|---|---|
| ERP | Sus filas llevan la marca oculta del ERP |
| Marketplace | Cliente del ajuste `pedidos.simulador.cliente` |
| Web | La columna de la solicitud web (S, sin cabecera) empieza por «WEB» |
| Hoja | El resto: hoja de peticiones o tecleados a mano antes del corte |

**Líneas:**
- **Móviles** (SKU de teléfono, `Textos.pareceTelefono`): filas de Pedidos con reserva, celda, avisos y marcas.
- **Complementos** (GLS24, GLS72, 12M10, BoxIphoneSmall): se ven con su precio; sin IMEI ni reserva.
- **Identidad:** en las filas que crea el ERP, la marca oculta (`erp-vfila=<ID_VFILA>`, §2.1); en el resto, Order id + SKU + orden
  dentro del pedido (fase 1).

**Qué se lee de cada línea:**

| Columna | Lectura |
|---|---|
| L | 15 cifras = IMEI; cualquier otro texto = **nota** (la línea sigue pendiente y con reserva) |
| M | «OK» con color = enviado; «cancel…» = quitada (1.3.0) |
| I/J/K | Precio e IVA, para enseñarlos |
| Nota de la celda G | Si es el aviso de tarifa del marketplace, aviso en la línea («−11 € de tarifa»). El color no se lee |

Igual que en la fase 1: línea que desaparece → cerrada en la segunda lectura seguida; IMEI repetido → «En revisión»; L corregida en
la hoja → el ERP corrige o reabre; al apagar se sueltan las reservas.

## 5. Escritura en la hoja

**Requisito:** la cuenta de servicio del ERP pasa de Lector a **Editor** en el Simulador real (el día del corte o antes, con el
interruptor apagado).

**Base de datos primero, hoja después.** Cada acción se guarda en el ERP (con historial y usuario) y deja la línea pendiente en su
cola (`Venta_linea` para las celdas, `Venta_fila` para las filas; §8), que el escritor recorre cada 20 s. Si Google falla, la tarea espera y se reintenta con espera creciente; la línea sale
«pendiente de volcar».

**Antes de cada escritura:** se relee la fila, se localiza por la marca (o por la huella) y se comprueba que la celda tiene **el último
valor que vio el ERP**. Si no, no se escribe y la línea queda «Cambiada en el Simulador». Justo después se vuelve a leer para confirmar.
Cada cambio va en **una sola petición** `batchUpdate` (insertar y rellenar a la vez).

| Acción | En la hoja |
|---|---|
| Picar IMEI | L = IMEI |
| Nota sin IMEI | L = nota |
| OK | M = «OK» con color de fondo (el `onEdit` solo da por bueno un OK coloreado) y R = `dd/MM/yyyy HH:mm:ss` (Madrid) si estaba vacía |
| Quitar el OK | M vacía; la R no se toca |
| Fecha de factura | **No la escribe el ERP**: la pone `comprobarRectificaciones` (≤ 30 min) cuando todos los móviles del pedido tienen OK con color |
| Crear pedido (entrega 2) | Order id = mayor de la A + 1; filas al final; B y C del último pedido del cliente; marca en cada fila; se relee la A y, si el número lo tiene otro pedido, se pasa al siguiente libre y se avisa |
| Añadir línea (entrega 2) | Fila insertada **antes de la GLS** del pedido (o detrás de su última fila), con marca |
| Quitar línea / cambiar SKU o cantidad (entrega 2) | Borra la fila, o escribe G/H; **solo sin OK** y con el pedido sin facturar |

La escritura por API no dispara el `onEdit` de la hoja; por eso el ERP pone la R y el motor de precios recoge los cambios en su pasada.

**Interruptor:** `ventas.simulador.escribir` (`false` por defecto). Apagado: el ERP no escribe y la vista sigue de solo lectura.

## 6. Pantallas

**Dónde:** Teléfonos › Pedidos, selector «Pedidos | Simulador (n)»; la vista Simulador pasa a bloques. Rol LOGISTICA.

**Barra:** cliente, «Solo pendientes», «Con avisos», «Ver cerrados», buscador (IMEI, SKU, Order id), «+ Nuevo pedido» (entrega 2) y el
estado de la lectura y de la cola.

**Cabecera del bloque** (`CabeceraBloque`, 40 px): `▼ 6605 · cliente · 14/12 · 12/35 pendientes · ⚠ 3 · [origen] · id …· ⋮`.
Menú ⋮: Poner/Quitar espera (suelta o recupera reservas), Nota del pedido; solo en pedidos del ERP sin facturar: Editar…, Cancelar
pedido… (borra las filas sin OK).

**Líneas:** SKU · Cant. · Precio · IMEI / nota · OK · Estado · (✕ solo en pedidos del ERP, líneas sin OK).
- La celda del IMEI es la de Pedidos: recomendados con el reservado primero, comprobación con NSYS antes de guardar («Validar de
  todos modos»), y texto libre como nota.
- Estado: reservado / sin stock / en espera, aviso de tarifa, «Cambiada en el Simulador» (con «Quedarme con lo de la hoja» y «Volver
  a escribir lo del ERP»), «pendiente de volcar», «En revisión».

**Formulario «Nuevo/Editar pedido»** (como `NuevoPedidoDialog` / `TablaLineas`): cliente con buscador de los nombres del Registro (o
uno nuevo), fecha de hoy, línea de facturación y forma de pago solo lectura («las pone la hoja»), tabla de líneas SKU (catálogo, con
los complementos) × cantidad, «+ Añadir línea».

**En el móvil:** la fase 2 (vista de bloques, «+ Nuevo pedido», menú ⋮ con Editar…/Cancelar pedido…, ✕ por línea) es **solo de
escritorio por ahora** (decisión del responsable del ERP, 22/12/2026). En el móvil, Pedidos enseña su vista móvil sin el Simulador.
Por qué: logística trabaja estos pedidos en el ordenador; la vista de bloques y el formulario son tablas anchas que pedirían su propia
adaptación, y una versión a medias en el móvil escribiría en la hoja que leen contabilidad y el motor de precios. Se adapta en una fase
del móvil aparte; el escritorio no cambia (prueba visual a 0 píxeles en las vistas que ya existían).

## 7. Cuando algo falla

| Caso | ERP | Logística ve |
|---|---|---|
| Google no responde o cuota | La cola reintenta; nada se pierde | «Pendiente de volcar»; aviso arriba si pasan 15 min |
| Falla la lectura | Usa la última buena | «Última lectura hace X min» |
| Sin permiso de Editor | No escribe; la cola espera | «El ERP no puede escribir en el Simulador» |
| Celda cambiada en la hoja | No la pisa | «Cambiada en el Simulador» con las dos salidas |
| La fila ya no está | No escribe; se cierra en la segunda lectura | «Ya no está en el Simulador» |
| Marca perdida (copiar/pegar) | Busca por huella; con dos candidatas no escribe | Aviso para revisarlo a mano |
| Otro script inserta filas a la vez | Comprueba antes y después; si no cuadra, reintenta | «Pendiente de volcar» un momento |
| Choque de Order id | Pasa al siguiente libre | «Número cambiado de 6606 a 6607» |
| Pedido facturado mientras se edita | 409 | «Este pedido ya está facturado» |
| Dos personas en la misma línea | 409 + clave de idempotencia | «Otra persona ha cambiado esta línea» |
| Fila del ERP que no se puede escribir o borrar (conflicto, error final) | No la toca más; quitar, editar o cancelar la destraban | «⚠ motivo» en la línea (decisión 33) |
| Filas movidas al ir a borrar o cambiar | No escribe esa pasada; si cayó en otra fila, conflicto «*» y ERROR | La línea en conflicto (decisión 31) |
| Línea quitada que ya tiene IMEI u OK | No borra la fila | Conflicto en la línea (decisión 32) |
| Error de configuración (credenciales, pestaña) | No escribe | «Falta configuración para escribir en el Simulador…» |

**Vuelta atrás:** apagar `ventas.simulador.escribir` **con la cola vacía** (decisión 35). Lo escrito ya está en la hoja; con algún
pedido del ERP sin escribir, su Order id quedaría en espera y la lectura seguiría respetando las marcas.

## 8. Datos

Como quedó al implementar (el diseño inicial hablaba de columnas nuevas en `Pedido_fila` y de una cola `Venta_volcado`: no existen).
Dos migraciones aditivas, `sql/migracion-ventas-simulador.sql` (entrega 1) y `sql/migracion-ventas-simulador-e2.sql` (entrega 2),
con `IF NOT EXISTS`, copiadas en `crear_bd.sql`; se ejecutan **antes** del servidor. `Pedido_fila` no cambia: cada móvil sigue siendo
una fila suya del canal `SIMULADOR`, con su reserva.

**`Venta_pedido`** — la cabecera de un pedido (un Order id):

| Columna | Qué guarda |
|---|---|
| `ID_VENTA`, `ORDER_ID` (único) | Id interno y el Order id de la A; en un pedido cancelado sin llegar a la hoja, la lápida `N-cancelado-ID` (decisión 30) |
| `CLIENTE`, `FECHA`, `LINEA_FACT`, `FORMA_PAGO` | F, D, B y C (las dos últimas las manda la hoja) |
| `ORIGEN` | `ERP`, `MARKETPLACE`, `WEB` u `HOJA` (§4) |
| `ID_MARKETPLACE` | La N de la primera fila, si la hay |
| `FACTURADO_EN` | La E (fecha de factura); nulo = abierto |
| `EN_ESPERA_EN`, `EN_ESPERA_USU`, `NOTA` | «En espera» y la nota del pedido (solo en el ERP) |
| `VISTO_EN`, `UPDATED_AT` | Última lectura en la que salió; último cambio |
| `CREADO_USU` (e2) | Quién lo creó en el ERP (nulo si llegó de la hoja) |
| `NUMERO_CAMBIADO_DE` (e2) | El Order id que tenía antes de renumerarlo por un choque (decisión 23); la web lo avisa |
| `CANCELADO_EN` (e2) | Cuándo se canceló del todo (decisión 26); un pedido cancelado deja de verse y no se edita |

**`Venta_linea`** — una por móvil (`ID_FILA` = su `Pedido_fila`), y la **cola de las celdas**: lo último que vio o escribió el ERP
en la L y la M (`L_HOJA`, `OK_HOJA`), lo que quiere el ERP (`L_ERP`, `OK_ERP`, `OK_EN`, `OK_USU`), `PENDIENTE_DESDE` (no nulo = falta
escribir), `INTENTOS`, `ULTIMO_INTENTO`, `ULTIMO_ERROR`, el conflicto («Cambiada en el Simulador»: `CONFLICTO_EN`, `CONFLICTO_HOJA`,
`CONFLICTO_COL`), la huella (`SKU`, `ORDEN_SKU`), el aviso de tarifa y el precio leído.

**`Venta_complemento`** — los complementos que trae la lectura, solo para enseñarlos (se reescriben en cada lectura).

**`Venta_fila`** (entrega 2) — una por **fila de la hoja que crea el ERP**, y la **cola de estructura**:

| Columna | Qué guarda |
|---|---|
| `ID_VFILA` | Id; es el valor de la marca oculta `erp-vfila` de su fila en la hoja |
| `ID_VENTA` | Su pedido |
| `ID_FILA` | Móvil: su `Pedido_fila` (única); complemento: nulo |
| `SKU`, `CANTIDAD` | Lo que quiere el ERP en G y H (un móvil, siempre 1) |
| `ORDEN` | Posición deseada dentro del pedido (1 = la primera) |
| `ESTADO` | `CREAR`, `EN_HOJA`, `BORRAR` o `BORRADA` (abajo) |
| `SKU_HOJA`, `CANTIDAD_HOJA` | Últimos G y H vistos o escritos por el ERP (para no pisar un cambio hecho en la hoja) |
| `PENDIENTE_DESDE` | No nulo = falta llevarla a la hoja (crear, borrar o cambiar G/H) |
| `INTENTOS`, `ULTIMO_INTENTO`, `ULTIMO_ERROR` | Reintentos con espera creciente, como en `Venta_linea` |
| `CONFLICTO_EN`, `CONFLICTO_HOJA`, `CONFLICTO_COL` | Conflicto: G o H cambiadas en la hoja, IMEI u OK en una fila quitada (L/M), A, o «*» posible fila equivocada |
| `FORZAR_BORRADO` | 1 = un segundo «quitar» la da por borrada aunque no aparezca su marca (decisión 34) |
| `CREADO_EN`, `CREADO_USU` | Cuándo y quién |

Estados de una `Venta_fila`:

| Estado | Qué quiere decir |
|---|---|
| `CREAR` | Creada en el ERP y aún no confirmada en la hoja. La lectura no cierra su `Pedido_fila` aunque no la vea |
| `EN_HOJA` | Escrita, con su marca, y confirmada al releer. Si `SKU`/`CANTIDAD` difieren de lo de la hoja (y está pendiente), falta cambiar G/H |
| `BORRAR` | Quitada en el ERP (decisión 25): falta borrarla de la hoja. Sigue protegida: la lectura la empareja por su marca y no da de alta otra (si su pedido tiene lápida, la lectura la ignora: decisión 30). No se borra con IMEI u OK (decisión 32) |
| `BORRADA` | Ya no está en la hoja. Final: no vuelve a ningún otro estado; su `Pedido_fila` (si es un móvil) se cierra en ese momento. Su marca, si aparece en otra fila (copiada a mano), se trata como ambigua |

```mermaid
stateDiagram-v2
  [*] --> CREAR: crear o añadir línea
  CREAR --> EN_HOJA: el escritor la inserta con su marca y la confirma
  CREAR --> BORRAR: quitar / cancelar
  EN_HOJA --> EN_HOJA: cambiar SKU o cantidad (complemento)
  EN_HOJA --> BORRAR: quitar / cancelar
  BORRAR --> BORRADA: el escritor borra la fila (o no llegó a estar)
  BORRADA --> [*]: se cierra la Pedido_fila; la reserva la suelta la pasada
```

Historial: cada picado, OK y reserva sigue quedando en `Pedido_fila_cambio`, como en Pedidos.

## 9. Ajustes

| Ajuste | Qué hace |
|---|---|
| `ventas.simulador.escribir` | `false` por defecto. Enciende la escritura y la vista editable (el corte) |
| `ventas.simulador.excluidos` | Clientes que no entran (reventa) |
| `pedidos.simulador.hoja`, `pedidos.simulador.cliente` | Los de la fase 1; el segundo pasa a decir qué pedidos son del marketplace |

## 10. Entregas, pruebas y corte

**Entrega 1 — picar:** lectura de todos los clientes, `Venta_pedido`, vista de bloques, celda, nota, OK, espera, cola y escritor (L,
M, R), «Cambiada en el Simulador», aviso de tarifa. **Entrega 2 — crear y editar:** formulario, «× n», turno del Order id, marcas
ocultas, insertar y borrar filas. **Entrega 3 — hoja de peticiones:** las peticiones de los clientes grandes entran en el ERP y la
respuesta (SKU, IMEI o comentario) se escribe en esa hoja; su diseño fino se cierra antes de empezarla (ver §11).

**Cada entrega:** tests del servidor con una hoja falsa (`mvn test` incluye el arranque), tests de la web, revisión fuerte por tarea
(en la fase 1 cazó cuatro fallos que los tests con mocks no veían), y en preprod un guion de casos sobre una **copia nueva del
Simulador real** que lleve **solo el activador de `comprobarRectificaciones`** (los demás leerían correo u otras hojas y crearían
pedidos de verdad), más E2E con datos inventados por API y limpieza. Al final, una mañana de prueba con logística sobre la copia.

**En producción** cada entrega sube con el interruptor apagado. **Un solo corte** cuando están las tres: cuenta a Editor, encender
el interruptor, avisar a logística («desde ahora solo en el ERP»), vigilar el primer día (cola vacía, R y fechas de factura, facturas
del día en contabilidad), subir el número de la web, y documentar el módulo `ventas` (doc con Mermaid y decisión).

## 11. Pendientes antes del corte

1. **Hoja de peticiones:** con su responsable, en qué sentido viaja cada columna (para la entrega 3).
2. **Contabilidad:** confirmar que el id del marketplace en la columna N («IMPORTE ADEUDADO») no rompe su Power Query.
3. **Seguridad:** el Simulador tiene el enlace con permiso de edición y un script auxiliar guarda su clave en el código; cerrarlo
   antes de dar Editor a la cuenta del ERP.
4. **Permisos:** cuenta de servicio del ERP a Editor.

## 12. Fuera de alcance

«Pedidos web»; maestro de clientes en el ERP; factura con número fijo; leer o escribir colores salvo el del OK; automatizar los
complementos; llevar los bloques a Pedidos (ShippyPro).
