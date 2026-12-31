# Módulo «Pedidos» (Teléfonos › Pedidos)

Desde la versión 0.9.37 la tabla «Pedidos» del ERP sustituye a la hoja de Google «PEDIDOS 2026»: una fila por cada móvil
que hay que enviar, donde logística pone el IMEI del móvil que sale en cada pedido. Desde la 0.9.51 tiene además la vista
**«Simulador»**, con las líneas de móvil de un cliente B2B que se gestionan en la hoja «Simulador de movimientos». Este documento
cuenta el módulo entero tal como está en la **1.0.0** (01/12/2026). El detalle de cada pieza está en sus specs (al final).

Los datos de este documento son de ejemplo. La operación real (máquinas, claves, rutas) no va en el repositorio.

## 1. Qué hace y quién lo usa

- **Logística** ve los móviles que hay que preparar, descarga el **Listado** de lo que hay que buscar en el almacén, pone el
  IMEI de cada móvil (a mano o con la pistola) y marca las incidencias (falta stock, cancelado…).
- **Atención al cliente** sincroniza con la web los IMEI de los pedidos de las webs (plugin de WordPress), que van a la factura.
- **El bot de NSYS** (automatización de stock, fuera del ERP) mueve en NSYS a «Pedidos realizados» los móviles que tienen
  IMEI en un pedido (y, con el ajuste encendido, los **reservados**), para que dejen de contar como stock; le dice al ERP qué
  ha movido y **devuelve a su caja** los que el ERP le pide (IMEI corregidos y reservas soltadas). Ver §5.
- **La reserva de IMEI** (desde la 0.9.48): el ERP aparta un móvil concreto para cada fila que espera, y logística lo ve como
  sugerencia al picar. Ver §2.4.
- **La vista «Simulador»** (desde la 0.9.51): las líneas de móvil del cliente del ajuste que hay en el Simulador de movimientos,
  con su IMEI reservado. Es de solo lectura: logística teclea el IMEI en la hoja (columna L), como siempre. Ver §2.5.
- Pantalla para SUPERTECNICO y ADMIN. El técnico no la ve.

## 2. De dónde salen los datos

```mermaid
flowchart LR
    SHIP[ShippyPro] -- "cada 5 min · pedidos y envíos" --> LF
    SIM[Simulador de movimientos<br/>Google Sheets] -- "cada 5 min · líneas del cliente B2B" --> LF
    LIB[Libros de ventas de Amazon<br/>Google Drive] -- "cada 10 min · IMEI → pedido" --> LL
    HOJA[Hoja PEDIDOS 2026] -. "una vez, en el corte" .-> HIST
    ITEMS[Items de NSYS<br/>Google Drive] -- "cada 5 min" --> ESP[(Espejo de NSYS<br/>Nsys_movil · Nsys_evento)]

    subgraph ERP
        LF[LecturaFilas<br/>ShippyPro → Simulador → Reservas]
        LL[LecturaLibros]
        HIST[Carga del histórico]
        PF[(Pedido_fila<br/>Pedido_fila_cambio)]
        LF --> PF
        LL --> PF
        HIST --> PF
        ESP -- "avisos de la celda · reparto" --> LF
    end

    PF -- "GET /api/pedidos/vendidos" --> BOT[Bot de stock]
    PF -- "GET /api/bot/devoluciones" --> BOT
    BOT -- "POST /api/bot/movimientos" --> PF
    BOT -- "mueve a / desde «Pedidos realizados»" --> NSYS[NSYS]
    BOT -- "exporta" --> ITEMS
    PF -- "IMEI de los pedidos web" --> PLUG[Plugin de las webs]
    PLUG -- "POST /api/pedidos/sincronizados" --> PF
```

El ERP **nunca escribe** en ShippyPro, en los libros, en la hoja ni en el Simulador. **Las etiquetas se siguen generando e imprimiendo en
ShippyPro**, como antes del corte; el ERP solo lee que existen y si se han impreso (y la previsualización del panel solo descarga
el PDF). Generarlas desde el ERP es de la fase 2.

### 2.1 La lectura de ShippyPro (`LecturaFilas`, cada 5 minutos)

- Lee los pedidos pendientes (`GetPendingOrders`) de las cinco tiendas configuradas (Amazon, Amazon Stockroom y las tres webs) y
  crea **una fila por unidad** de cada línea de pedido nueva.
- Lee los envíos de los últimos 10 días (`GetShippedOrders`): pone a cada fila su fecha, transportista y seguimiento
  («Etiqueta generada») y, cuando la etiqueta se imprime, «Enviado».
- Una fila cuyo pedido **falta en dos lecturas buenas seguidas** sin haberse visto su envío pasa a **«Ya no está en ShippyPro»**
  (cancelado, juntado con otro en la misma caja o enviado con una etiqueta hecha a mano). Si el pedido vuelve, se reabre.
- Al final de cada lectura calcula la **fecha de salida** y el **país** de las filas vivas (§4).
- Si la lectura falla o trae pedidos sin fecha válida, no cierra nada; lo dice la píldora de fuentes.
- La píldora también se pone en ámbar, con su texto, si la lectura fue buena pero algo de la vuelta falló o hay que mirarlo: no
  llega ningún pedido pendiente y quedan filas abiertas, no se pudieron hacer las reservas, no se pudo poner la fecha de salida,
  no se pudo leer el Simulador, un pedido del Simulador no se pudo dar de alta o tiene un IMEI repetido (sigue en ámbar hasta que
  se corrige en la hoja). Las filas reabiertas son normales y no avisan.
- Los pedidos de un marketplace que no está en `pedidos.shippypro.canales` **no entran**. El log del backend lo avisa
  («el marketplace … no tiene canal») la primera vez y cuando cambia el número de pedidos.

### 2.2 El lector de los libros de Amazon (`LecturaLibros`, cada 10 minutos)

En Amazon, qué móvil va en qué pedido lo decide una persona en los libros de ventas (pestaña «Paso 1. Meter IMEI»). El ERP los lee
desde Drive cuando cambian (pedidos de los últimos 30 días) y:
- **asocia** cada IMEI a la fila de su pedido (la fila deja de estar «sin asociar» y enseña su número de pedido);
- si el IMEI estaba puesto en otra fila del mismo SKU, los **intercambia**;
- lo que no puede resolver va a la lista **«para revisar»** (el pedido no tiene hueco, el móvil ya salió en otro pedido, el pedido
  no está en el ERP, solo quedan filas canceladas).
- **El libro manda también en pedidos con etiqueta** (desde la 0.9.46). Si el pedido no tiene ninguna fila pendiente (sin etiqueta, sin confirmar y sin cancelar) y sí filas con la
  etiqueta hecha (impresa o no), o el pedido ya estaba asociado con otro IMEI, el ERP pone el IMEI del libro en la fila cuyo IMEI el
  libro no reconoce y la confirma. **Desde la 0.9.46.2 el libro manda siempre**: aunque el móvil no cuadre con el pedido (la celda
  avisa en rojo o naranja) y aunque en el libro corrijan un IMEI ya asociado. Con unidades de distinto SKU elige la fila con la que
  cuadra. Si ese IMEI estaba en otro pedido:
  - con etiqueta y también en el libro: ese otro pedido se queda sin IMEI y sin asociar hasta que llegue su línea del libro;
  - asociado, cancelado, o con la etiqueta **impresa** y fuera del libro: el otro pedido lo conserva y las dos celdas avisan «en otro
    pedido»;
  - con la etiqueta **sin imprimir** (aún no empaquetado) y fuera del libro, o pendiente: se intercambian (el otro pedido recibe el
    IMEI que tenía este); si tenía etiqueta, su historial dice «por el libro: comprobar el móvil».
  El IMEI quitado queda en el historial de la fila («libro»), para la futura devolución automática a stock.
- Un IMEI que el libro pone en varios pedidos (de los que tiene el ERP) se pone en todos; ninguno se lo quita a otro.
- Solo van a «para revisar» los imposibles: el pedido solo tiene filas canceladas, o no tiene fila libre (más IMEI que unidades).

### 2.3 La carga del histórico (una vez, en el corte)

`POST /api/pedidos/historico` (ADMIN) lee la hoja entera, borra el histórico anterior y, en una transacción: traspasa a las filas
pendientes del ERP los IMEI ya tecleados en la hoja (por número de pedido de Amazon; sin número, o en las webs, por SKU entre las
filas recientes) y carga el resto como **histórico** (filas grises, no editables). Repetirla da el mismo resultado.

### 2.4 La reserva de IMEI (`Reservas` + `Reparto`, desde la 0.9.48)

Al final de cada lectura de ShippyPro (cada 5 minutos), en cuatro pasos:

1. **Resuelve** las reservas de las filas que ya tienen IMEI: si se picó el reservado, «Confirmado por …»; si se picó otro,
   «Picó otro» y «Vuelve a stock» (la reserva queda **sustituida**).
2. **Suelta** las reservas que ya no valen, con su motivo en el historial: cancelada, marcada (en espera de stock, en revisión,
   pendiente de color), ya no está en ShippyPro, con la etiqueta impresa, salió sin picar el IMEI en 2 días laborables (desde la 1.5.3; antes, «enviada sin IMEI» al momento), el móvil no se encuentra (cajas de
   «Pendiente revisar…»), no disponible (vendido, de baja, caja que no cuenta), puesto en otra fila, o ya en «Pedidos realizados»
   sin el ajuste del bot encendido.
3. **Reparte** un móvil a cada fila viva sin IMEI ni reserva, y apunta «sin stock» a las que se quedan sin. Nunca reserva un Ms (salvo a
   un pedido de Ms, ver «Grado Ms»),
   un móvil puesto o reservado en otra fila, ni lo que una reserva soltada con la etiqueta impresa o ya en «Pedidos realizados» pudo sacar (fuera 30 días; desde la 1.5.3, una enviada sin IMEI ya no cuenta). Con un trabajo del
   taller abierto, el móvil solo vale si es exactamente el SKU del pedido.
4. **Mejora** (desde la 1.8.0) las reservas que siguen valiendo: si sobra un móvil libre de un **puesto mejor** que el de la
   reserva, la reserva cambia a él. El de antes se suelta como `MEJOR_PUESTO` («entró un móvil de un puesto mejor; vuelve a
   stock») y el bot lo devuelve. Solo cuenta el puesto, nunca la caja ni el grado dentro del mismo puesto. Va después del paso 3:
   las filas sin reserva cogen primero. Nunca coge el reservado de otra fila, ni toca una fila enviada que espera al picado.

**Picar a mano un IMEI reservado en otra fila (desde la 1.5.2).** La persona manda. Si se pone en la fila B, desde la celda, un IMEI
que la fila A tiene reservado, la reserva de A se suelta **en el mismo momento**, sin esperar a la pasada: «Reserva quitada» con el
motivo `PUESTO_EN_OTRA` y el usuario que picó. Antes de la 1.5.2 lo hacía la pasada (hasta 5 minutos después) y, mientras tanto, A
salía en rojo («en otra fila»). Solo se sueltan así las filas A vivas, sin marca y sin IMEI, y solo si B está viva y sin cancelar;
las demás las suelta la pasada con su motivo. A no recibe otro móvil al momento: se lo da la pasada siguiente. El bot no devuelve el
móvil a su caja (sale en el pedido de B). Los IMEI que llegan por la hoja del Simulador o el libro de Amazon siguen esperando a la
pasada.

```mermaid
sequenceDiagram
    actor P as Persona
    participant C as FilasController
    participant D as FilasDAO
    participant R as Pasada (cada 5 min)
    P->>C: PUT /filas/B/imei (X)
    C->>D: ponerImei(B, X) — transacción 1
    D-->>C: PUESTO
    C->>D: soltarReservasPorPuesto(B, X, usuario) — transacción 2
    D-->>C: A: RESERVA_QUITADA · PUESTO_EN_OTRA
    C-->>P: fila B (la web recarga la lista: A ya sin reserva)
    R->>D: reparte: A recibe otro móvil o «sin stock»
```

**Un pedido que sale sin IMEI espera al IMEI picado (desde la 1.5.3).** Lo que sale es lo que se pica, a mano o con el libro de
ventas de Amazon. Si una fila con reserva sale con envío **sin IMEI**, la reserva no se quita: espera hasta **2 días laborables**
desde lo último entre el envío y el cierre de la fila, a la misma hora, contando los festivos del calendario. Si ese día no es
laborable, cuenta desde el siguiente laborable a las 00:00: sábado 01:00 → miércoles 00:00. Mientras espera, el móvil no se reserva a
otra fila. Con «falta por enviar» la fila no ha salido y la reserva espera sin tope. «Cancelar móvil» no espera:
la reserva se suelta al momento (`CANCELADA`), aunque la fila ya tenga envío o la etiqueta impresa (desde la 1.17.2). `CON_ETIQUETA`
queda para las otras marcas.

- Si se pica el reservado, queda **confirmado**.
- Si se pica otro, queda **sustituido** y el bot devuelve el reservado a su caja.
- Si el reservado se pica en otro pedido, la reserva se quita (`PUESTO_EN_OTRA`).
- Si pasado el tope nadie ha picado nada, se quita como `SIN_PICAR` y el bot también lo devuelve.

Hasta la 1.5.2 se quitaba al momento (`ENVIADA_SIN_IMEI`), dando por hecho que había salido el reservado. No era así: el 11/12 lo
había hecho en 8 de 65 casos, y los demás reservados se quedaban en «Pedidos realizados».

**Decisión (14/12/2026, en producción desde ese día a las 11:56).** La regla de negocio es que lo que sale es **siempre** lo que se
pica, y el libro de Amazon cuenta como una persona. Si el reservado es el bueno, se pica encima ese mismo IMEI. Un pedido enviado
sin picar no dice qué móvil salió, solo que el IMEI todavía no ha llegado. Se valoraron tres opciones:

| Opción | Por qué no / por qué sí |
|---|---|
| Devolver el reservado en cuanto sale el pedido | Si el libro trae después ese mismo IMEI, el móvil habría estado unas horas a la venta estando vendido |
| Avisar y que una persona decida | Trabajo a mano todos los días, y el problema seguía si nadie miraba el aviso |
| **Esperar al IMEI picado con un tope (elegida)** | Reutiliza lo que ya había (confirmada o sustituida); el libro suele llegar a la mañana siguiente, y 2 días laborables dan margen para un fin de semana |

Las webs, que no tienen libro, llevan el mismo tope, porque allí el IMEI se pica en el ERP antes de enviar.

Los reservados que la regla antigua dejó atascados no se arreglan solos, porque su reserva ya no existe. Se limpian una vez al
desplegar, y otra vez a los 2-3 días, con una consulta. La consulta solo propone los que siguen en «Pedidos realizados» y no se han
picado ni reservado en ninguna fila **después** de soltarse la reserva, contando por la hora del apunte y nunca por la fecha de la
fila. Una persona comprueba en la tienda que están. Solo esos se apuntan como sustituidos (`LIMPIEZA_1_5_3`), o como `SIN_PICAR`
si su fila sigue sin IMEI pasados 7 días, y el bot los devuelve. Los que el bot no descontó (sin `DESCONTADO OK`) no los devuelve
él: se mueven a mano.

```mermaid
stateDiagram-v2
    [*] --> Reservada: la pasada reserva
    Reservada --> Esperando: sale con envío sin IMEI
    Esperando --> Confirmada: se pica el reservado (libro o persona)
    Esperando --> Sustituida: se pica otro (el bot devuelve el reservado)
    Esperando --> PuestoEnOtra: el reservado se pica en otro pedido
    Esperando --> SinPicar: 2 días laborables sin picar (el bot lo devuelve)
    Confirmada --> [*]
    Sustituida --> [*]
    PuestoEnOtra --> [*]
    SinPicar --> [*]
```

**Una reserva cambia sola a un puesto mejor (desde la 1.8.0).** Antes de la 1.8.0 una reserva no se movía mientras valiera: si un
pedido se reservaba con un C de otro color (puesto 3 de la web) porque no había otra cosa, y después entraba el SKU exacto
(puesto 1), el pedido se quedaba con el C. Desde la 1.8.0, la pasada lo cambia.

- **El puesto de la reserva** es el del porqué de su apunte `RESERVADO` («Puesto 3 · …»). No se recalcula con NSYS: con el bot
  descontando los reservados, el móvil está en «Pedidos realizados» y ya no se sabe si venía sin caja o de Devolución (que cuentan
  como N/A y bajan de puesto). Sin ese apunte, la reserva no se mejora.
- **Orden:** como en el paso 3 (canal y fecha del pedido). Un móvil solo mejora a una fila; si no la mejora, queda libre para la
  siguiente.
- **Logística coge el de antes:** si lo pica, manda el picado (1.5.2): la reserva nueva queda sustituida y el bot devuelve el nuevo.
- **Interruptor:** `PEDIDOS_RESERVA_MEJORAR` (§7). Apagado, la pasada es la de antes.

```mermaid
sequenceDiagram
    participant P as Pasada (cada 5 min)
    participant F as Fila con reserva (puesto 3)
    participant B as Bot de NSYS
    P->>P: paso 3: las filas sin reserva cogen primero
    P->>F: paso 4: sobra un móvil de puesto 1
    P->>F: RESERVA_QUITADA — MEJOR_PUESTO (el de antes)
    P->>F: RESERVADO «Puesto 1 · … (antes puesto 3)»
    B->>B: devuelve el de antes a su caja (RESERVA_LIBERADA)
    B->>B: descuenta el nuevo
```

**Orden del reparto** (el «Puesto N» del historial). Amazon (tabla 4.1 del spec):

| Puesto | Móvil |
|---|---|
| 1 | Mismo formato SIM, mismo color, grado del pedido o N/A |
| 2 | Mismo formato SIM, B o C (cualquier color) |
| 3 | El otro formato (eSIM ↔ física), mismo color, grado del pedido o N/A |
| 4 | El otro formato, B o C |
| 5 | Mismo formato, otro color, N/A |
| 6 | El otro formato, otro color, N/A |
| 7 | Mismo formato, otro color, A/A- (hay que transformarlo) |
| 8 | El otro formato, otro color, A/A- |

Webs y Simulador (tabla 4.2, desde la 0.9.52), **siempre del mismo formato SIM**, nunca Ms ni ID (los pedidos de Ms y de ID
van aparte: solo el puesto 1, ver abajo):

| Puesto | Móvil |
|---|---|
| 1 | El SKU exacto del pedido (mismo color) |
| 2 | C del mismo color, solo si el pedido es A o A100 |
| 3 | C de otro color, solo si el pedido es A o A100 |
| 4 | N/A del mismo color, pida el grado que pida |
| 5 | B del mismo color, solo si el pedido es A o A100 |
| 6 | B de otro color, solo si el pedido es A o A100 |
| 7 | N/A de otro color |

Un N/A es un móvil con grado n/a, sin caja («En revisión») o en Devolución; un N/A por caja nunca vale como exacto. Dentro de
cada puesto: la caja (Listos → Reparación / Pantalla rota → Pulir → Glass → Devolución y «En revisión»), el grado, la recepción
más antigua y el IMEI. **Prioridad entre filas** (enum `Canal`): `AMAZON` y `AMAZON_STOCKROOM` → `DISTRIBUIDORES` → `SIMULADOR` →
`PARTICULARES` → `BACKIPHONE`; dentro de cada canal, el pedido más antiguo. Un móvil en «Funcionalidad pendiente» o sin caja
(«En revisión») cuenta como N/A. **Una reserva no se cambia por otra mejor** si aparece después: se queda hasta que se suelta.

En la tabla: el IMEI reservado sale tenue en la celda, los contadores «reservadas» y «sin stock» se pueden pulsar, y el desplegable
de recomendados trae primero el reservado de la fila («reservado para este pedido») y nunca los reservados de otras filas.

**El aviso del reservado (desde la 1.1.0).** Una fila reservada y sin IMEI picado enseña, sobre el IMEI reservado (tenue), las
mismas ayudas que con uno picado: el fondo del aviso, «N/A», quién lo tiene (el taller), SIM, caja y su explicación al pasar el
ratón. Se calcula igual que con un IMEI picado, con el reservado. No cuenta en «no cuadran» ni permite validar el SKU: hasta que
logística pica el IMEI, es solo una ayuda.

**Un reservado que deja de ser vendible (`NO_VENDIBLE`, desde la 1.1.0).** Si el taller le pone grado F, FD o RMA a un móvil
reservado, la reserva se suelta con el motivo `NO_VENDIBLE` («Reserva quitada» en el historial), también cuando el bot ya lo había
pasado a «Pedidos realizados». La fila busca otro móvil en la misma pasada. Si el bot lo había descontado, lo devuelve a su caja
(§5), salvo que NSYS ya le dé ese grado o se haya reparado después del descuento: entonces lo deja «sin destino» («No se devuelve solo: grado F no es vendible») y una persona lo pasa a la
caja de su grado. Un reservado en
stock, sin bot, también se suelta así (antes, `NO_DISPONIBLE`). Con ese grado, el reparto no lo vuelve a reservar.

**Grado ID: solo con ID (desde la 1.3.1).** Un pedido web que pide grado ID (alguno de los productos que acepta su SKU es ID) solo
reserva un móvil de grado ID, del mismo color y formato, en el puesto 1; si no hay, la fila queda en blanco («sin stock»), nunca con un
n/a ni con otro grado. Y un móvil de grado ID solo va a un pedido que pide ID (Amazon, nunca): si un reservado pasa a ID en un pedido que
no lo pide, o deja de serlo en uno que sí, la reserva se suelta con `NO_VENDIBLE` y el bot lo devuelve a su caja. La celda sale en rojo
con el aviso `GRADO_ID` («pedido de ID: es A», «es ID: el pedido no es de ID»; validada, «grado ID: no va con el pedido»), se puede
validar con «Validar SKU» y la lista de recomendados solo ofrece lo que corresponde. Dos excepciones: si el móvil pasó a ID con un
trabajo del taller asignado después del descuento del bot, la regla de devoluciones lo deja «sin destino» («reparado después») y lo
recoloca una persona; y un reservado de un pedido de ID que pasa a MsID se mantiene (sigue siendo ID; el reparto nunca elige un Ms, y
quien mire la fila decide).

**Grado Ms: a un pedido de Ms, solo un Ms (desde la 1.20.1).** La web vende el Ms (el móvil que enseña un mensaje) aparte, con su
propio SKU, que acaba en `Ms` (`MsP` en Particulares). Un pedido con ese SKU solo reserva un Ms del mismo modelo, capacidad, color y
formato, en el puesto 1. Vale cualquiera (MsA, MsB, MsC…: comparten SKU), también en «Funcionalidad pendiente» o sin caja, porque la
web publica esas cajas. Si no hay, la fila queda «sin stock»: nunca un n/a ni otro grado. A un pedido que no es de Ms no se le reserva
nunca un Ms; darlo lo decide una persona.

```mermaid
flowchart TD
    A[Pedido web sin IMEI] --> B{¿El SKU acaba en Ms o MsP?}
    B -- No --> C[Tabla 4.2, nunca un Ms]
    B -- Sí --> D{¿Hay un Ms libre de ese SKU?}
    D -- Sí --> E[Se reserva; el bot lo descuenta y la web deja de venderlo]
    D -- No --> F[Sin stock]
```

- **Por qué.** Hasta la 1.20.0 el Ms no se reservaba nunca y a un pedido web de Ms se le apartaba un n/a. El bot descontaba el n/a, el Ms
  seguía publicado y se podía vender dos veces.
- **Qué manda:** el SKU que compró el cliente, no el grado de las filas del maestro (hay SKU de A cuyas filas son todas Ms).
- **En la celda:** un Ms en un pedido de Ms cuadra sin aviso, también un MsC. Lo que no es Ms sale como `GRADO` («grado: n/a»), se puede
  validar con «Validar SKU» y no aparece en los recomendados.
- **Reservas de antes:** un pedido de Ms con algo reservado que no es Ms lo suelta con `NO_VENDIBLE`, el bot lo devuelve a su caja y la
  fila busca un Ms en la misma pasada.
- **Lo que queda:** entre el pedido y el descuento del bot pasan unos minutos (de noche, más); dos pedidos del mismo Ms en ese rato aún
  pueden coincidir, como con cualquier otro grado.

**Stock de teléfonos: «Ver reservados» (desde la 1.1.0).** Ayuda visual: un interruptor y una píldora «N reservados» enseñan los
móviles reservados por una fila, cada uno con «RESERVADO · cliente · pedido» (Amazon: «Amazon» y el pedido, si está asociado).
**Los reservados no cuentan como stock**: los totales no cambian. «Ver también lo que no cuenta como stock» ya no los enseña, para no
mezclarlos con los «De pedido» picados. Desde la 1.2.0, la etiqueta y el interruptor son solo para los reservados que el bot ya pasó a
«Pedidos realizados» (de pedido): un reservado que sigue en stock, o en otra caja, se ve como cualquier otro, sin etiqueta. La etiqueta coge el color del aviso de su reserva (rojo, naranja o ámbar, como la celda del IMEI de Pedidos; azul si no
hay aviso) y su texto al pasar el ratón añade las frases del aviso. Desde la 1.2.1 no hay píldora con el total: el número de
«Ver reservados (N)» cuenta solo los reservados de lo que se ve (modelo abierto, pestaña de capacidad, SKU y filtros), esté el
interruptor como esté; en la lista de modelos, «+N res.» dice dónde hay.

**Filas «Ya no está» (desde la 1.2.0).** Pedidos y Simulador ocultan de la tabla y de todos los contadores las filas «Ya no está en
ShippyPro» / «Ya no está en el Simulador» (las del Simulador con IMEI, «IMEI en el Simulador», no se ocultan). El interruptor «Ver las
que ya no están (N)» las enseña; al buscar, salen siempre.

**Reservas y NSYS (`PEDIDOS_RESERVA_AL_BOT`).** Apagado, la reserva vive solo en el ERP (el móvil sigue a la venta). Encendido
(en producción desde el 26/11/2026), `/api/pedidos/vendidos` trae también los reservados de **todas** las filas vivas, sin la
ventana de días (desde la 0.9.48.1), y el bot los pasa a «Pedidos realizados» en su vuelta siguiente: dejan de venderse en el
Panel y las webs desde que se reservan. Si la reserva se suelta o se pica otro, el ERP pide devolverlo (§5). Los reservados solo van en la
lista que pide el bot (sin `canal`); el plugin de la web pide con `canal` y recibe solo los IMEI puestos, porque los copia a la
factura y un reservado aún no es el móvil que sale (desde la 1.0.1).

**Reservas del Simulador y NSYS (`PEDIDOS_SIMULADOR_AL_BOT`, desde la 0.9.52; encendido en producción el 01/12/2026).** Solo
cuenta con `PEDIDOS_RESERVA_AL_BOT` encendido. Apagado, la reserva de una línea del Simulador vive solo en el ERP. Encendido,
va al bot como las demás: el móvil pasa a «Pedidos realizados» y la reserva sigue valiendo «de pedido».
- Si en la L se teclea el mismo IMEI, el bot ya no lo mueve, porque ya está ahí.
- Si se teclea otro IMEI, la reserva queda sustituida y el bot devuelve el reservado.
- Si la línea se borra de la hoja, la reserva se suelta como «Cancelado» y el bot la devuelve.
- Si en la M («Rectifica a factura (si procede)») pone «cancelado», es como si la línea se hubiera borrado (desde la 1.3.0).
- Si se apaga la lectura del Simulador, sus reservas se sueltan (`SIMULADOR_APAGADO`) y el bot devuelve las que había descontado.

| Versión | Cambio |
|---|---|
| 0.9.48 | La reserva, con el ajuste apagado |
| 0.9.48.1 | Los reservados llegan al bot sin la ventana de días de vendidos |
| 0.9.48.2 | Solo los reservados con caja en NSYS (los sin caja no se podían devolver) |
| 0.9.48.3 | Todos otra vez: lo que vino sin caja se devuelve a la localización `--------------` (§5) |
| 0.9.48.4 | (26/11 15:45, en producción) Los puestos 3, 4, 6 y 8 empiezan a funcionar: el reparto no reconocía un eSIM como el mismo modelo que el físico («15 PRO eSIM» frente a «15 PRO» en el maestro) |
| 0.9.49 | Reserva web: un N/A (n/a, sin caja o Devolución) del mismo modelo, formato y color vale para un pedido A o A100, delante del B o C; acompaña a la regla «n/a como A» del ciclo de stock |
| 0.9.51 | Las líneas del Simulador también reservan, con las reglas de las webs, detrás de Distribuidores |
| 0.9.52 | Tabla 4.2 nueva (C y B de cualquier color, N/A para cualquier grado y N/A de otro color) y `PEDIDOS_SIMULADOR_AL_BOT` |
| 0.9.53 | La fila de una venta deshecha (el cliente devolvió el móvil) deja de ocuparlo: se puede volver a reservar (§5) |
| 1.0.1 | `/api/pedidos/vendidos` con `canal` (el plugin de la web) ya no trae los reservados; el bot sigue recibiéndolos |
| 1.5.3 | (14/12 11:56, en producción) Una fila enviada sin IMEI no suelta la reserva: espera 2 días laborables al IMEI picado (libro o persona); pasado el tope, `SIN_PICAR` y el bot la devuelve. `ENVIADA_SIN_IMEI` ya no se apunta ni veta el móvil 30 días |
| 1.8.0 | Una reserva que sigue valiendo cambia sola a un móvil libre de un puesto mejor (después de las filas sin reserva). El de antes se suelta como `MEJOR_PUESTO` y el bot lo devuelve. Interruptor `PEDIDOS_RESERVA_MEJORAR` |
| 1.17.2 | El IMEI de una fila cancelada queda libre, su reserva se suelta al momento y el bot lo devuelve a su caja, aunque la fila tenga envío o la etiqueta impresa; más avisos en la píldora; el log avisa de marketplaces sin canal |
| 1.3.1 | Grado ID solo con ID: a un pedido de ID solo un ID (si no, en blanco); se suelta la reserva de un ID que no va con su pedido (NO_VENDIBLE, el bot lo devuelve); aviso rojo GRADO_ID, validable |
| 1.3.0 | Simulador: «cancelado» en la columna M (lo escribe el script de B2B cuando el cliente quita un móvil) cuenta como si la línea no estuviera; la cabecera de la hoja se busca con los espacios y saltos de línea juntados |
| 1.2.1 | Stock: sin la píldora «N reservados»; el número de «Ver reservados» es el del modelo, capacidad y filtros que se ven |
| 1.2.0 | Pedidos y Simulador ocultan las filas «Ya no está» (interruptor «Ver las que ya no están», al buscar salen); la etiqueta «RESERVADO» y «Ver reservados» solo para los reservados ya en «Pedidos realizados»; RESERVADO con el color de su aviso |
| 1.1.0 | El reservado enseña las ayudas de un IMEI picado; «Ver reservados» en Stock de teléfonos; F, FD o RMA sueltan la reserva (`NO_VENDIBLE`) y el bot lo devuelve a su caja (salvo que NSYS ya le dé ese grado o se repare tras el descuento: «sin destino») |

### 2.5 La lectura del Simulador (`LecturaSimulador`, cada 5 minutos, desde la 0.9.51)

En la misma vuelta que ShippyPro, y justo antes de las reservas, el ERP lee las **últimas 5.000 filas** de la pestaña «Registro
actividad» de la hoja del Simulador. Usa la cuenta de servicio de NSYS, que solo tiene permiso de **Lector**. Coge las líneas de
móvil del cliente del ajuste (`PEDIDOS_SIMULADOR_CLIENTE`):

- **Entran** los pedidos de los últimos 14 días que tienen alguna línea con la L vacía. Una vez dentro, la línea sigue mientras esté
  en la hoja.
- **Identidad de una línea:** Order id + SKU + orden dentro del pedido, nunca el número de fila, porque otros scripts insertan y
  borran filas en medio.
- **Lo que dice la columna L** (manda el Simulador):

| En la L | En el ERP |
|---|---|
| Vacía, o cualquier texto («rev», «otro color»…) | Pendiente y con reserva |
| Un IMEI de 15 cifras | Se cierra con ese IMEI («IMEI en el Simulador») |
| Empieza por «cancel» o «anul», o su primera palabra es «no» | Marca Cancelado («Simulador: …») y se suelta la reserva |
| Un IMEI que ya tiene otra línea | No se pone: En revisión «Simulador: IMEI repetido» |
| Se cambia o se vacía después de cerrada | El ERP corrige el IMEI o reabre la línea |
| La fila desaparece | Se cierra en la **segunda** lectura seguida sin ella («Ya no está en el Simulador») |
| En la M, algo que empiece por «cancel» (desde la 1.3.0) | Como si la fila desapareciera, sea lo que sea la L y aunque tenga una marca puesta a mano: la pendiente se cierra en la **segunda** lectura («Ya no está en el Simulador») y suelta su reserva; a la cerrada se le quita el IMEI y el bot lo devuelve si lo había descontado él. El OK, «NO», «anulado» u otro texto en la M no cambian nada. El log dice si se encontró la columna |

En la pantalla, el selector **«Pedidos | Simulador (n)»** cambia de vista. n son las líneas pendientes sin IMEI, sin contar las
canceladas ni las que están en revisión. Es la misma tabla y el mismo panel, pero **de solo lectura**: la celda no se abre y las
escrituras responden 409 «Esta línea es del Simulador: el IMEI se teclea allí». Desde la 0.9.51.1 la celda enseña los avisos, la
caja y el estado como en Pedidos. Desde la 0.9.51.2 los textos hablan del Simulador, no de ShippyPro: «Entró desde el Simulador»,
«Cerradas en el Simulador».

## 3. La tabla

Columnas: Fecha · Plataforma (cliente) · SKU · IMEI · Pedido · Enviado · Fecha compra. Lo nuevo abajo; la tabla abre al final.

**Periodo** (por defecto, el último mes): la tabla enseña solo las filas con fecha dentro, como un filtro del Excel (desde la 0.9.38).
El servidor manda además las filas abiertas de otras fechas; con las pendientes (no las canceladas) la web monta un aviso amarillo
(«Hay 4 pendientes de antes del 20/11 (3 con retraso)») y «Ver» las enseña solas. Los contadores cuentan lo que se ve. El buscador no
mira el periodo: busca en todo el historial.

**Columna «Enviado»** (estado de la fila):

| Estado | Qué es |
|---|---|
| Sale hoy · Sale mañana · Sale lun 23/11 · Con retraso | Pendiente, con su fecha de salida (§4) |
| Falta por enviar | Envío parcial de una web: la etiqueta salió y este móvil no entró en la caja |
| Etiqueta generada | ShippyPro tiene la etiqueta; el móvil sigue en el almacén |
| Enviado | La etiqueta se imprimió |
| Ya no está en ShippyPro | El pedido desapareció de ShippyPro sin que se viera su envío |
| Cancelado | Puesto a mano con «Cancelar móvil» del panel: ese móvil no sale |
| (gris) | Histórico de la hoja |

Ciclo de vida de una fila de ShippyPro:

```mermaid
stateDiagram-v2
    state "Pendiente<br/>(Sale hoy · Con retraso)" as Pendiente
    state "Etiqueta generada" as Generada
    state "Falta por enviar" as Falta
    state "Ya no está en ShippyPro" as YaNo
    [*] --> Pendiente: ShippyPro trae el pedido (una fila por unidad)
    Pendiente --> Generada: ShippyPro da el envío
    Generada --> Enviado: etiqueta impresa
    Generada --> Falta: «Falta por enviar» (web, envío parcial)
    Falta --> Generada: la web sincroniza o «Ya ha salido»
    Pendiente --> YaNo: falta en 2 lecturas buenas sin envío
    YaNo --> Pendiente: el pedido vuelve
    Pendiente --> Cancelado: «Cancelar móvil»
    Cancelado --> Pendiente: «Quitar cancelación»
    Enviado --> [*]
```

Ciclo de vida de una línea del Simulador (§2.5):

```mermaid
stateDiagram-v2
    state "Pendiente<br/>(L vacía o con texto; reservada o sin stock)" as Pendiente
    state "IMEI en el Simulador" as Cerrada
    state "En revisión<br/>«Simulador: IMEI repetido»" as Revision
    state "Ya no está en el Simulador" as Borrada
    [*] --> Pendiente: entra el pedido (últimos 14 días)
    Pendiente --> Cerrada: IMEI de 15 cifras en la L
    Cerrada --> Pendiente: vacían la L
    Cerrada --> Cerrada: cambian el IMEI (manda el Simulador)
    Pendiente --> Cancelado: «cancel…», «anul…» o «no …» en la L
    Cancelado --> Pendiente: quitan la palabra
    Pendiente --> Revision: el IMEI ya está en otra línea
    Revision --> Cerrada: lo corrigen en la L
    Pendiente --> Borrada: falta en 2 lecturas seguidas
```

**Celda del IMEI (desde la 0.9.45):** el IMEI y, al lado, en corto, todo lo que pasa con él, separado por «·» (orden: SIM,
modelo o capacidad, N/A, MS y el resto). Al pasar el ratón, una frase larga por pieza con el SKU del móvil. Detrás de todo, en
gris, la **caja** de NSYS del móvil (picado o reservado): desde la 1.5.4 sale siempre, también con aviso o validada; antes solo
salía sin ningún aviso. Si falta sitio se recorta antes la caja que el aviso. Igual en la vista del Simulador.

La celda enseña **un solo motivo**; si hay varios, sale el primero en este orden: no está en NSYS → en otro pedido → modelo →
capacidad → no se vende → grado ID → C sin reparar → color / grado / «otro color o grado». Una excepción: un C sin reparar que
además es de otro color enseña los dos, «grado: C · color: Negro» (desde la 1.5.5; antes solo «grado: C», y el color se perdía: el
chasis que le ponga el taller tiene que ser del color del pedido). El servidor lo manda en `detalle.color`. El color que se compara
es el que vale (el del taller si lo corrigió; si no, el de NSYS). Una fila validada ya no enseña el motivo de SKU (ni ese color).

| Pieza | Color del texto | Fondo de la celda | Cuenta en «no cuadran» |
|---|---|---|---|
| `modelo: 14`, `capacidad: 256GB`, `no se vende: F`, `SKU desconocido`, `no está en NSYS`, `en otro pedido` (otro móvil o no se vende; desde la 0.9.46.2) | rojo | rojo | sí |
| `color: Rosa`, `grado: B`, `grado: C`, `otro color o grado` (lo arregla el taller) | naranja | naranja | sí |
| `eSIM` (pide SIM física) / `SIM física` (pide eSIM) | naranja | ninguno | no |
| `N/A` (grado n/a; si el pedido acepta n/a, cuadra) | ámbar | amarillo claro | no |
| `MS`, `B por A`, `reparándose · Técnico 1 · glass Técnico 2` | ámbar | ninguno | no |

Ejemplo: «eSIM · color: Rosa» (fondo naranja). Si un técnico lo tiene, se mira todo igual y además sale quién lo tiene («color: Rojo · reparándose · Técnico 1»; desde la 0.9.46.1). En un pedido ya impreso el
aviso solo informa de qué móvil salió: no cuenta en «no cuadran» ni se valida (desde la 0.9.46.2). Un aviso de SKU (los rojos y
naranjas salvo «no está en NSYS» y «en otro pedido») se puede dar por bueno con **«Validar SKU»**; la fila validada conserva
«eSIM», «N/A» y «MS». La pistola guarda y salta a la siguiente fila vacía.

**Cajas de NSYS (desde la 0.9.45):** «Caja · Pulir», «Caja · Glass», «Caja · Reparación», «Caja · Pantalla rota» y «Caja · Listos»
(antes «Taller · …» y «Listos»), en Pedidos, Stock y el rastro del IMEI. Migración `sql/renombrar-cajas-nsys.sql` (vuelta atrás
`renombrar-cajas-nsys-atras.sql`).

**Marcas de la fila** (una como mucho, con nota): En espera de stock · En revisión · Pendiente de color, en el desplegable de la celda del IMEI y del panel. **Cancelado** va aparte: botón «Cancelar móvil» del panel, con confirmación y nota opcional; se deshace con «Quitar cancelación» (también con confirmación). Una fila cancelada no lleva otra marca ni «Falta por enviar».

**Amazon «sin asociar»:** la fila de Amazon no enseña su número de pedido hasta que el libro la asocia (§2.2); el IMEI se puede
poner igual en cualquier fila de ese SKU.

**Panel de la fila:** datos del pedido, envío, historial de la fila (quién puso o cambió el IMEI, marcas, etiqueta, sincronización),
previsualizar la etiqueta, marcar «Falta por enviar», «Cancelar móvil / Quitar cancelación».
Desde la 0.9.47, el historial también recoge los tres apuntes del bot de NSYS al devolver a stock un móvil que salió del pedido: «Devuelto a stock», «No se pudo devolver» y «No se devuelve solo (lo mueve una persona)», cada uno con su motivo (§5). Desde la 0.9.48, los de la reserva: «Reservado» (con su puesto), «Confirmado por …», «Picó otro» + «Vuelve a stock», «Reserva quitada» (con su motivo) y «Sin stock».

**Botones flotantes:** «↓ Al final» y «Fila seleccionada».

## 4. Reglas

- **Fecha de salida.** Amazon: la fecha «Latest ship» que da ShippyPro. Webs (desde la 0.9.44): salen **«Sale hoy»** desde el día en
  que entra el pedido (o el primer laborable, si entra en fin de semana o festivo) y hasta el laborable siguiente, que es su fecha de
  salida; después, «Con retraso». No se mira el tipo de envío. En sábado o domingo nunca sale «Sale hoy» (dice «Sale lun»). Laborable = de lunes a viernes y que no esté en la tabla `Calendario_festivo`
  (festivos locales; **hay que cargar los de cada año nuevo**).
- **IMEI duplicado.** No se puede poner un IMEI que ya está en otra fila viva o con «Falta por enviar» (409 «Este IMEI ya está en el
  pedido X»). Sí si la otra fila está cancelada o ya se envió (un móvil devuelto puede volver a salir). El IMEI de una fila cancelada está libre, **también con la etiqueta impresa** (desde la 1.17.2: pudo imprimirse por error, y quien cancela ya lo ha revisado): no avisa «en otro pedido», sale en Recomendados y se puede reservar. No en el Simulador: allí el IMEI de la hoja es la venta. Quitar la cancelación pasa la misma comprobación: si el IMEI ya está en otra fila que cuenta, 409 y la fila sigue cancelada.
- **Lo que cuenta como vendido** (lista del bot, `GET /api/pedidos/vendidos`): las filas con IMEI puesto en los últimos días, salvo
  las canceladas y las que ya no están en ShippyPro sin envío (pedido anulado con el IMEI ya puesto: ese móvil no salió). Excepción:
  una fila web así **cuenta si la web la ha sincronizado** (pedidos juntados en una sola caja: el móvil sí salió). Con
  `PEDIDOS_RESERVA_AL_BOT` encendido, también los reservados de las filas vivas (§2.4). Desde la 0.9.53 no entra una **venta
  deshecha**: NSYS registra la venta (`VENTA`) después de poner el IMEI en la fila y, después, que el cliente lo devolvió
  (`VENTA_DESHECHA`), sin otra venta detrás. Una `REENTRADA` no cuenta, porque también la da una corrección en NSYS.
- **Envío parcial (webs).** Con la etiqueta generada, el móvil que no entra en la caja se marca «Falta por enviar»; la marca se quita
  al sincronizar la web o a mano con «Ya ha salido». Cancelar la fila quita «Falta por enviar» (apunte «al cancelar» en el historial) y no se puede marcar en una cancelada (409). En el despliegue de la 0.9.42 la migración sql/migracion-cancelado-sin-falta.sql limpió las filas viejas que tenían las dos (sin apunte).

## 5. El bot de NSYS: descontar, informar y devolver (desde la 0.9.47)

El bot vive en el repo de automatización (`stock/nsys_bot_completo.py`, cada 10 minutos). Vida de una reserva con el bot:

```mermaid
sequenceDiagram
    autonumber
    participant V as Vuelta de Pedidos (5 min)
    participant E as ERP (Pedido_fila)
    participant B as Bot de stock (10 min)
    participant N as NSYS
    V->>E: reparto: IMEI_RESERVADO + apunte RESERVADO («Puesto N»)
    B->>E: GET /api/pedidos/vendidos
    E-->>B: vendidos + reservados de filas vivas
    B->>N: a «Pedidos realizados» (si no está ya)
    B->>E: POST /api/bot/movimientos (DESCONTADO OK, caja de origen)
    alt logística pone el IMEI reservado
        V->>E: RESERVA_CONFIRMADA (el móvil se queda descontado)
    else pone otro, se cancela, se borra la línea o se apaga el Simulador
        V->>E: RESERVA_SUSTITUIDA o RESERVA_QUITADA (motivo)
    else el taller le pone grado F, FD o RMA
        V->>E: RESERVA_QUITADA (NO_VENDIBLE, también si el bot ya lo descontó)
    end
    opt el bot lo había descontado
        B->>E: GET /api/bot/devoluciones
        E-->>B: {destino: caja de origen, imeis}
        B->>N: de «Pedidos realizados» a su caja (salvo vendido en el Panel, y con grado F/FD/RMA en NSYS, sin destino)
        B->>E: POST /api/bot/movimientos (DEVUELTO OK / NO_APARECE / VENDIDO_PANEL)
    end
```

Lo que hace con el ERP:

- **Descontar**: pide `/api/pedidos/vendidos` (y las ventas del Panel), los pega en el filtro de IMEI de NSYS **en tandas de 900
  como mucho** (con 1.000 o más NSYS devuelve la tabla vacía sin error; arreglado el 26/11/2026) y los mueve a «Pedidos
  realizados». Nunca saca un móvil de las cajas de «Pendiente revisar…».
- **Informar**: manda al ERP (`POST /api/bot/movimientos`) cada `DESCONTADO` con su caja de origen y cada `DEVUELTO` con su
  resultado (OK, NO_APARECE, ERROR, VENDIDO_PANEL). Lo que no puede enviar lo guarda y lo reenvía en la vuelta siguiente.
- **Devolver** (interruptor `"devolver"` del bot, encendido desde el 26/11/2026): pide `/api/bot/devoluciones` y mueve cada móvil
  de «Pedidos realizados» al destino que le da el ERP.

**Qué pide devolver el ERP** (`ReglaDevoluciones`): un móvil que el bot descontó (DESCONTADO OK), que después salió de su fila
(otro IMEI encima, «Cancelar móvil» —desde la 1.17.2 también con la etiqueta impresa—, reserva soltada —cancelada, marcada, no vendible, desde la 1.5.3 sin picar en 2 días laborables o, desde la 1.8.0, cambiada a un puesto mejor— o sustituida) y que el espejo de NSYS sigue viendo en
«Pedidos realizados» desde ese descuento, salvo que otra fila lo esté vendiendo o ya haya salido (vender gana a devolver). Va a
**la caja de la que lo sacó el bot**, solo si cuenta como stock (Listos, Reparación, Pantalla rota, Pulir, Glass, Funcionalidad
pendiente). Desde la 0.9.48.3, lo que salió **sin caja** («En revisión») vuelve a la localización `--------------` (NSYS no deja
mover a «sin localización»; el ERP la trata igual que sin caja), solo si el espejo confirma que entró desde «En revisión».

**Devoluciones del cliente (desde la 0.9.53).** Si el bot descontó un móvil justo después de que el cliente lo devolviera,
porque el ERP aún veía la venta de antes, el ERP pide devolverlo. Tienen que cumplirse estas condiciones:
- NSYS tiene `VENTA_DESHECHA` y, entre el IMEI y la devolución, una `VENTA`, sin otra venta después;
- el descuento es posterior a la devolución (con 30 minutos de margen);
- ninguna fila tiene el IMEI puesto después de la devolución, porque eso sería una venta nueva.

Va a la caja de la que lo sacó el bot o, si no tenía caja, a «sin localización» (`--------------`) para que lo revise una persona.
El historial de la fila de la venta deshecha dice «devuelto por el cliente (devolución en NSYS)».

**No se devuelve solo** (apunte «No se devuelve solo», lo mueve una persona): sin caja de origen sin confirmar, caja que no cuenta
como stock (cajas de NSYS que no cuentan), grado F/FD/RMA, reparado después del descuento, «Ya no está en ShippyPro» (mezcla
cancelados y enviados: comprobar si salió), reserva soltada con la etiqueta impresa o enviada sin IMEI. Tras tres ERROR seguidos
deja de pedirlo. Si está vendido en el Panel, el bot no lo devuelve (`VENDIDO_PANEL`).

**Vuelta atrás**: en el bot, `"devolver": false`; en el ERP, quitar `PEDIDOS_RESERVA_AL_BOT` del compose (los reservados ya
descontados se sueltan como «ya en Pedidos realizados» y se devuelven a mano).

## 6. El Listado

Botón «Listado»: un Excel «Listado dd-MM HHhmm.xlsx» con una pestaña por plataforma, cada una para imprimir en A4:
- **AMZ** y **FNSK**: dos tablas SKU × país con el total, «Para hoy» (salen hoy o ya van tarde) y «Pueden esperar».
- **Webs**: un bloque por web, una fila por cliente, SKU y día de entrada, con las unidades.

Cuenta las filas **sin IMEI** y sin «Cancelado» que siguen pendientes o con «Falta por enviar».

**CSV de lo que se ve (0.9.40).** «Descargar CSV», en el menú del usuario, baja las filas que enseña la tabla: el periodo (o «Ver»
los pendientes de fuera, o la búsqueda), con los filtros de columna y el orden puestos. Columnas: Fecha, Plataforma, SKU, IMEI,
Pedido, Enviado, Fecha compra, Marca y Nota marca, con los textos de la pantalla. Sin filas a la vista, la opción sale deshabilitada.

## 7. Ajustes del servidor

Variables de entorno (valores fuera del repositorio):

| Variable | Para qué |
|---|---|
| `PEDIDOS_LECTURA_ACTIVA` | Enciende la lectura de ShippyPro (`true`/`false`) |
| `PEDIDOS_SHIPPYPRO_CLAVE` | Clave de la API de ShippyPro (solo lectura) |
| `PEDIDOS_SHIPPYPRO_CANALES` | `id_tienda:CANAL,…` de las cinco tiendas |
| `PEDIDOS_LIBROS_ACTIVA` | Enciende el lector de los libros de Amazon |
| `PEDIDOS_LIBRO_AMAZON`, `PEDIDOS_LIBRO_STOCKROOM` | Id de Drive de los dos libros |
| `PEDIDOS_HISTORICO_HOJA` | Id de la hoja para la carga del histórico |
| `PEDIDOS_VENDIDOS_CLAVE` | Clave de máquina del bot (`X-API-Key`) |
| `PEDIDOS_SINCRONIZADOS_CLAVE` | Clave de máquina del plugin de la web |
| `PEDIDOS_BOT_CLAVE` | Clave propia del bot para `/api/bot/movimientos` y `/api/bot/devoluciones` (la de vendidos no vale ahí) |
| `PEDIDOS_RESERVA_AL_BOT` | `true`: el bot descuenta también los reservados (§2.4). Por defecto apagado |
| `PEDIDOS_RESERVA_MEJORAR` | `false`: la pasada deja de cambiar reservas a un puesto mejor (§2.4, paso 4). Por defecto encendido (1.8.0) |
| `PEDIDOS_SIMULADOR_ACTIVO` | Enciende la lectura del Simulador (§2.5). Al apagarlo se sueltan sus reservas |
| `PEDIDOS_SIMULADOR_HOJA`, `PEDIDOS_SIMULADOR_CLIENTE` | Id de la hoja y nombre exacto del cliente cuyas líneas entran |
| `PEDIDOS_SIMULADOR_PESTANA`, `_DIAS_ENTRADA`, `_FILAS` | Pestaña (`Registro actividad`), días para entrar (14) y filas leídas desde el final (5.000) |
| `PEDIDOS_SIMULADOR_AL_BOT` | `true` (con `PEDIDOS_RESERVA_AL_BOT`): las reservas del Simulador también van al bot (§2.4) |

La cuenta de servicio de Google (la misma de NSYS) necesita lectura en los libros, en la hoja y en el Simulador. Sin clave, las rutas de máquina
responden 404 (apagadas) o 401.

## 8. Cuando algo falla

| Síntoma | Qué mirar |
|---|---|
| Píldora de ShippyPro en ámbar o rojo | Última lectura (tabla `Pedido_lectura`); clave o red de ShippyPro. Nada se cierra mientras falle |
| No entran pedidos nuevos | `PEDIDOS_LECTURA_ACTIVA`, la píldora, el log del backend; si faltan los de una sola tienda, el aviso «no tiene canal» del log |
| Píldora de los libros en ámbar | Drive no responde o el libro no se comparte; se reintenta cada 10 min |
| Muchas filas «para revisar» | Pedidos de Amazon con etiqueta sin IMEI en el ERP; IMEI cambiados en el libro y no en el ERP |
| Fila «Ya no está en ShippyPro» que sí salió | Juntada con otro pedido o etiqueta hecha a mano; el stock lo cubre la sincronización de la web |
| El bot no mueve un móvil | Que la fila tenga IMEI y no esté cancelada; que el bot tenga la clave; el log del bot (`[AVISO] ERP`); que pegue en tandas («IMEIs en N tandas») |
| El bot no mueve nada en horas («Tabla vacia» con la lista entera) | La versión del bot: sin las tandas de 900, con 1.000 IMEI o más NSYS devuelve la tabla vacía |
| Un móvil no vuelve a su caja | El historial de la fila («No se devuelve solo» y su motivo); `Bot_movimiento` (DEVUELTO y su resultado); la vuelta del bot (`DEVUELTOS: N`) |
| Una reserva rara (otro color, N/A) | El «Puesto N» del historial y el orden de §2.4; la reserva no se mejora sola si aparece después un móvil mejor |
| La web no recibe un IMEI | La fila debe tener IMEI y ser de esa web; la clave del plugin; «Revisar y sincronizar» |
| La vista «Simulador» no se actualiza | El aviso «No se pudo leer el Simulador» de la píldora; que la cuenta de servicio siga siendo Lectora de la hoja; el Simulador solo se lee si la lectura de ShippyPro de esa vuelta fue bien |
| Una línea del Simulador no se cierra al teclear la L | Que la L tenga exactamente 15 cifras; «Simulador: IMEI repetido» (En revisión) si ese IMEI ya está en otra línea |
| Un móvil devuelto por un cliente sigue en «Pedidos realizados» | Que NSYS tenga la devolución como venta deshecha (CustomerReturn), no solo un cambio de caja; la vuelta del bot (`DEVUELTOS`) |
| Un reservado sigue en «Pedidos realizados» y su pedido salió con otro móvil o sin IMEI | El historial de la fila: si espera al picado, se resuelve solo al llegar el IMEI o, a los 2 días laborables, con `SIN_PICAR`. Si lleva «falta por enviar», espera sin tope. Si se soltó como `ENVIADA_SIN_IMEI` (antes de la 1.5.3), no se arregla solo: va en la limpieza de la 1.5.3 |
| Un móvil «en stock» que ya salió en un pedido | Que el IMEI esté picado en la fila (a mano o por el libro): solo entonces el bot lo pasa a «Pedidos realizados». Antes de dar por atascado un reservado, mirar que no esté picado en otra fila **después** de soltarse la reserva |

Cada pieza externa tiene su interruptor (vuelta atrás sin tocar el ERP): la lectura y los libros con su variable; el bot y el
plugin, quitando su clave; la devolución, con `"devolver": false` en el bot; la reserva al bot, quitando `PEDIDOS_RESERVA_AL_BOT`;
el Simulador, con `PEDIDOS_SIMULADOR_ACTIVO: "false"` (sus reservas se sueltan y el bot devuelve lo descontado).

## 9. Specs y planes

Por orden: `2026-11-04-pieza2-pedidos`, `2026-11-10-pedidos-tabla`, `2026-11-11-pedidos-pantalla-v2`,
`2026-11-11-pedidos-vendidos-para-el-bot`, `2026-11-13-pedidos-envios-parciales`, `2026-11-13-pedidos-marcas`,
`2026-11-13-pedidos-amazon-asociacion`, `2026-11-16-pedidos-validar-sku`, `2026-11-18-pedidos-buscar-y-salida` (con el §8 de los
pedidos juntados), `2026-11-24-pedidos-celda-imei-y-cajas` (0.9.45), `2026-11-24-bot-devoluciones-design` (0.9.47, con sus planes 1-3),
`2026-11-24-pedidos-reserva-imei-design` (0.9.48), `2026-11-26-pedidos-reserva-web-na-design` (0.9.49),
`2026-11-30-pedidos-simulador-b2b-design` (0.9.51; la 0.9.52 y la 0.9.53 están en este documento y en el CHANGELOG), `2026-12-14-reserva-enviada-sin-imei-design` (1.5.3), `2026-12-15-mejorar-reserva-design` (1.8.0) y, para después, `2026-11-20-pedidos-juntar` (en `docs/superpowers/specs/`, con su plan en
`docs/superpowers/plans/`). Rutas y DTO: `gestion-reparaciones-servidor/docs/api_contract.md`. Tablas:
`gestion-reparaciones-servidor/docs/schema.md`.
