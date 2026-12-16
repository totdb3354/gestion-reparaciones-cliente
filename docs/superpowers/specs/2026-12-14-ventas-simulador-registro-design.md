# Ventas · Fase 2 del Simulador: logística trabaja el «Registro actividad» desde el ERP

Fecha: 2026-12-14 · Estado: **diseño aprobado, pendiente de plan** · Prototipo: `assets/2026-12-14-ventas-simulador-bloques-prototipo.html`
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
    COLA[("Venta_volcado<br/>(cola)")]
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
- **Identidad:** la marca oculta (`erp-fila=<ID_FILA>`) si la tiene; si no, Order id + SKU + orden dentro del pedido (fase 1).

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

**Base de datos primero, hoja después.** Cada acción se guarda en el ERP (con historial y usuario) y deja una tarea en la cola
`Venta_volcado`, que se procesa al momento. Si Google falla, la tarea espera y se reintenta con espera creciente; la línea sale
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

**Vuelta atrás:** apagar `ventas.simulador.escribir`. Lo escrito ya está en la hoja; antes de apagar se comprueba que la cola está
vacía o se listan las líneas pendientes.

## 8. Datos

- **`Venta_pedido`** (nueva): `ID_VENTA`, `ORDER_ID` (único), `CLIENTE`, `FECHA`, `ORIGEN` (`ERP`, `MARKETPLACE`, `WEB`, `HOJA`),
  `ID_MARKETPLACE`, `EN_ESPERA` + usuario y fecha, `NOTA`, `FACTURADO_EN`, `CREADO_POR`, `UPDATED_AT`.
- **`Pedido_fila`** (aditiva): `ID_VENTA` (FK), `ORDEN_EN_PEDIDO`, `NOTA_HOJA` (la nota de la L), `OK_EN` / `OK_USU`, y los últimos
  valores vistos en la hoja de L y M para detectar «Cambiada en el Simulador».
- **`Venta_volcado`** (nueva, la cola): `ID`, `ID_FILA` o `ID_VENTA`, `OPERACION`, `VALOR_ESPERADO`, `VALOR_NUEVO`, `INTENTOS`,
  `ESTADO` (`PENDIENTE`, `HECHO`, `CONFLICTO`, `ERROR`), `ERROR`, `CREADO_EN`, `HECHO_EN`, `ID_USU`.
- Historial: cada escritura queda en `Pedido_fila_cambio` (tipos nuevos `VOLCADO`, `CONFLICTO_HOJA`, `OK`, `OK_QUITADO`, `NOTA`).
- Migración aditiva con vista previa y comprobación, como las anteriores.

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
