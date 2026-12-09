# Módulo «Stock de teléfonos» (Teléfonos › Stock de teléfonos)

Pantalla que enseña los móviles que hay en el almacén, agrupados por modelo. Este documento la cuenta tal como está en la
**1.5.1**: la 1.5.0 añade el selector de SIM (física / eSIM) y la 1.5.1 lo enseña en todos los modelos. Los datos de ejemplo son inventados.

## 1. Qué es y de dónde salen los datos

La pantalla tiene tres vistas, arriba a la izquierda:

- **Móviles**: la vista principal. Un modelo, sus capacidades, sus colores y grados, y la tabla de móviles (§3).
- **Por pasar a NSYS**: lo que el taller ha cambiado o lo que falta en NSYS (altas, caja, color, grado, móviles sin grado), más
  las filas descartadas e ignoradas, para que alguien lo pase a mano.
- **Qué revisar**: los modelos-color en los que ningún móvil tiene grado, y los que pueden subir de B a A. Sirve para decidir qué
  revisar primero.

Las vistas «Móviles» y «Qué revisar» salen de una misma petición, `GET /api/stock-telefonos`. El servidor junta tres fuentes:

- el **espejo de NSYS** (los móviles y la caja en la que está cada uno);
- los **trabajos del taller** (quién lo tiene y qué se le ha cambiado);
- las **reservas de Pedidos** (móviles apartados para un pedido).

«Qué revisar» se calcula en la web con esa lista (`listaRevisar` y `listaSubir`). «Por pasar a NSYS» tiene su propia petición,
`GET /api/stock-telefonos/por-pasar/tarjetas` (`usePorPasarTarjetas`). Aquí solo se cuenta «Móviles».

## 2. Qué cuenta como stock

Un móvil **cuenta como stock** si su estado es `STOCK`. Lo que está de pedido (vendido y sin liberar en NSYS) y las cajas que no
cuentan no son stock. Todos los números de la pantalla (columna lateral, pestañas, selector) cuentan solo stock.

Dos interruptores dejan **ver** más, sin cambiar lo que cuenta:

- **Ver también lo que no cuenta como stock**: enseña en la tabla los móviles que no son stock.
- **Ver reservados**: enseña los reservados para un pedido que ya no cuentan como stock. Lleva entre paréntesis cuántos hay en lo
  que se está viendo.

## 3. La vista «Móviles»

De izquierda a derecha y de arriba abajo:

1. **Columna lateral**: un modelo por fila, con su total en stock, sus capacidades y el reparto listos / taller / revisión. Arriba
   tiene el buscador «Buscar modelo o SKU».
2. **Cabecera del modelo**: las **pestañas de capacidad** y, desde la 1.5.0, el **selector de SIM**. Si hay un SKU elegido, sale
   su pastilla (el buscador de SKU está en la columna lateral, no aquí).
3. **Filtros**: color, grado, batería, ubicación, técnico y la tabla color × grado.
4. **Tabla de móviles**, con el contador «N móviles».

```mermaid
flowchart LR
  S[Móviles del espejo] --> M[Modelo<br/>columna lateral]
  M --> C[Capacidad<br/>pestañas]
  M --> SIM[SIM<br/>Todas · Física · eSIM]
  C --> D[delModelo]
  SIM --> D
  K[SKU del buscador] --> D
  D --> F[Filtros y<br/>tabla color × grado]
  F --> T[Tabla de móviles]
  D --> R[Número de «Ver reservados»]
```

Nota: el número de «Ver reservados» se cuenta con todos los móviles del modelo de la misma capacidad, SIM, SKU y filtros. No sale
de `delModelo`, así que los reservados cuentan aunque el interruptor esté apagado.

### 3.1 El selector de SIM (1.5.0)

Detrás de las pestañas de capacidad sale la etiqueta **SIM** con tres botones: **Todas · Física · eSIM**, cada uno con su número.
El botón eSIM tiene su propio color para no confundirlo con una capacidad.

- **Cuándo sale**: siempre, en todos los modelos (desde la 1.5.1). En un modelo solo de SIM física, o solo eSIM, el otro botón
  sale con 0, en gris y sin poder pulsarse, como una capacidad sin stock. En la 1.5.0 solo salía con los dos tipos; se cambió
  para que el selector esté siempre en el mismo sitio y se vea de un vistazo que un modelo no tiene de un tipo.
- **Qué hace**: con Física o eSIM elegido, todo lo de debajo lo sigue: la tabla color × grado, los filtros, el contador, la
  tabla de móviles y el número de «Ver reservados».
- **Qué no cambia**: la marca gris **eSIM** de cada fila, la columna lateral y el buscador de modelos.

### 3.2 Números cruzados

- Los números de las **pestañas de capacidad** cuentan solo los móviles del tipo de SIM elegido.
- Los números del **selector de SIM** cuentan solo los móviles de la capacidad elegida.
- Los dos cuentan solo lo que **cuenta como stock**.
- Un botón (de capacidad o de SIM, también «Todas») sale **apagado** si no tiene nada que enseñar con lo otro elegido: no tiene
  stock ni ningún móvil que se vea con los interruptores como estén. Las pestañas de capacidad no desaparecen al elegir una SIM:
  las que se quedan sin nada salen apagadas.

Ejemplo (inventado): un modelo con 3 móviles de 128 GB física, 2 de 128 GB eSIM y 4 de 256 GB física. Sin SIM elegida, las
pestañas dicen «128 GB (5)» y «256 GB (4)». Con eSIM elegido, «128 GB (2)» y «256 GB» apagada. Física + eSIM suman siempre el
número de «Todas».

### 3.3 Cuándo vuelve a «Todas»

| Acción | SIM elegida | Filtros (color, grado…) y SKU |
|---|---|---|
| Abrir **otro** modelo (columna, buscador, o una pastilla de capacidad de otro modelo) | Vuelve a **Todas** (salvo un SKU del buscador que la elija) | Se borran |
| Cambiar de capacidad del **mismo** modelo | Se queda si esa SIM tiene algo en la capacidad nueva; si no, vuelve a **Todas** | Se borran |
| Cambiar de SIM | — | Se quedan |
| «← Volver» desde el detalle de un IMEI | Se queda | Se quedan |
| La SIM elegida se queda sin nada tras recargar (el modelo ya no tiene de ese tipo) | Vale como **Todas** | — |

Una pastilla de capacidad de la columna lateral no sigue la SIM (sus números son de todas). Si se pulsa una capacidad en la que la
SIM elegida no tiene nada, gana la capacidad y la SIM vuelve a «Todas».

Un filtro de color o grado que se queda al cambiar de SIM puede dejar la tabla vacía si esa SIM no tiene nada con él. «Quitar
filtros» lo enseña y lo quita.

Si tras recargar la capacidad elegida se queda sin nada con la SIM elegida, la capacidad también vale como «Todas».

Cómo se decide en cada momento lo que se ve (`StockTelefonosPage`). Lo elegido se guarda tal cual en el store; lo que vale se
recalcula en cada pintado, en este orden, para que una SIM o una capacidad que se quedan sin nada (por recargar, por cambiar de
modelo o por un interruptor) no dejen la tabla vacía:

```mermaid
flowchart TD
  A[Modelo abierto<br/>elegido o el primero de la columna] --> B{¿Es el modelo elegido?}
  B -- no --> T1[SIM = Todas<br/>capacidad = Todas]
  B -- sí --> S{¿La SIM elegida tiene algo<br/>en el modelo, con todas las capacidades?}
  S -- no --> S0[SIM = Todas]
  S -- sí --> S1[SIM = la elegida]
  S0 --> P[Pestañas de capacidad<br/>contadas con esa SIM]
  S1 --> P
  P --> C{¿La capacidad elegida está encendida<br/>en esas pestañas?}
  C -- no --> C0[capacidad = Todas]
  C -- sí --> C1[capacidad = la elegida]
  C0 --> Q[Selector de SIM<br/>contado con esa capacidad]
  C1 --> Q
  T1 --> Q
  Q --> D[delModelo: capacidad + SIM + SKU]
```

Al **pulsar** una capacidad (pestaña o pastilla de la columna) la SIM se decide antes de guardar: se queda solo si esa SIM tiene
algo en la capacidad nueva (`abrirModelo`, `simSirve`). Así la capacidad pulsada siempre gana y nunca se abre una combinación vacía.

### 3.4 Buscador de SKU

Al elegir un SKU, el buscador abre su modelo y su capacidad si todos los móviles de ese SKU son de una. Con la SIM pasa igual: si
todos son del **mismo tipo** y el modelo tiene de los dos, abre con ese tipo (`eSIM` o `Física`); si están mezclados, con «Todas».
Abrir un modelo escribiendo su nombre exacto lo abre con SIM «Todas».

### 3.5 Decisiones de diseño (1.5.0-1.5.1)

| Decisión | Alternativas | Por qué |
|---|---|---|
| Selector propio «SIM» al lado de las pestañas de capacidad, combinable con ellas | Pestañas mezcladas («128 GB · eSIM»); un filtro más en la fila de filtros | Se lee igual que la capacidad, que ya se conoce; no multiplica las pestañas; está a la vista sin abrir filtros. Las tres se probaron en un prototipo |
| Sin marca «eSIM n» en la columna lateral | Marca por modelo | Recarga la columna; el número sale en el selector al abrir el modelo |
| La SIM **no** entra en la clave de los filtros | Filtros por modelo + capacidad + SIM | Cambiar de SIM es mirar el mismo stock de otra forma: borrar los filtros obligaría a ponerlos otra vez |
| Las capacidades salen siempre de todos los móviles del modelo; con una SIM, las que no tienen nada se apagan | Que desaparezcan | Que la fila de pestañas no cambie de forma al cambiar de SIM |
| **1.5.1:** el selector sale siempre; la opción sin móviles, a 0 y apagada | Solo con los dos tipos (1.5.0) | El selector está siempre en el mismo sitio, y «eSIM 0» también es información: se ve de un vistazo que un modelo no tiene de un tipo |
| Solo web | Calcular los números en el servidor | El servidor ya mandaba `esEsim` en cada móvil; los números se cuentan con la lista que la página ya tiene |

## 4. Dónde está el código

Solo la web (el servidor ya manda `esEsim` en cada móvil). Carpeta `src/modules/telefonos/stock/`:

| Archivo | Qué tiene |
|---|---|
| `modelo.ts` | Reglas puras: `cuentaComoStock`, `seVe`, `pestanasCapacidad`, `pestanasSim`, `pasaSim` |
| `estado.ts` | Lo elegido (modelo, capacidad, SIM, filtros), en un store para que «← Volver» lo deje todo igual |
| `buscador.ts` | Buscador de modelos y SKU, y el destino al abrir |
| `SelectorSim.tsx`, `PestanasCapacidad.tsx` | Los dos grupos de botones |
| `StockTelefonosPage.tsx` | La pantalla: junta todo y aplica los filtros en `delModelo` |

La SIM **no** forma parte de la clave de los filtros: por eso cambiar de SIM no los borra.

## 5. Fuera de alcance

- Marca «eSIM n» en la columna lateral (probada en el prototipo y descartada).
- Partir por SIM en «Qué revisar» (ya separa físico y eSIM por modelo-color) o en «Por pasar a NSYS».
- Un selector de SIM en Pedidos.

## 6. Qué mirar cuando algo no cuadra

| Síntoma | Qué mirar |
|---|---|
| Un móvil sale como físico y es eSIM (o al revés) | El tipo viene de NSYS: columna `ES_ESIM` de `Nsys_movil` en el espejo, que el servidor manda como `esEsim`. La web no lo deduce; hay que corregirlo en el origen |
| El número de Física o eSIM no coincide con una consulta a la base | La pantalla cuenta solo lo que **cuenta como stock**: el servidor quita de `STOCK` los de grado F, FD o RMA (`EstadoMovil.conGrado`, también con el grado que ha puesto el taller). Una consulta por `ESTADO = 'STOCK'` sale algo más alta |
| Física + eSIM no suman «Todas» | No puede pasar: los tres salen de la misma lista con el mismo filtro de capacidad (`pestanasSim`). Si pasa, es un error de la web |
| La tabla sale vacía con una SIM elegida | Un filtro de color o grado que se quedó al cambiar de SIM; «Quitar filtros» lo enseña |
| Al volver de un IMEI la SIM no es la de antes | La SIM vive en el store del módulo (`estado.ts`), como la capacidad: si se recarga la página entera se pierde, como el resto de lo elegido |

## 7. Pruebas

- **Unitarias** (`modelo.test.ts`, `buscador.test.ts`): `pasaSim`, los números y lo apagado de `pestanasCapacidad` y
  `pestanasSim` (también un modelo de un solo tipo), y la SIM que elige el buscador de SKU.
- **De pantalla** (`StockTelefonosPage.test.tsx`, describe «1.5.0: selector SIM física / eSIM»): que sale siempre, que filtra la
  tabla y los números, las reglas de §3.3 y la vuelta desde el detalle de un IMEI.
- **E2E de solo lectura** (`tests/e2e/selector-sim.spec.ts`, solo contra preproducción): recorre la columna con los datos reales
  del espejo; comprueba que el selector sale en todos los modelos, que en uno de un solo tipo la otra opción está a 0 y apagada, y
  en uno mixto que Física + eSIM = «Todas», que eSIM filtra la tabla y que se mantiene al elegir una capacidad. No apunta ningún
  modelo ni IMEI en el código.

## Historia

- Spec de la 1.5.0: [2026-12-09-stock-selector-sim-design.md](../superpowers/specs/2026-12-09-stock-selector-sim-design.md)
  (con la nota de la 1.5.1: el selector sale siempre).
- 1.5.1 (09/12): cambio pedido al revisar la 1.5.0 en preproducción; la 1.5.0 no llegó a producción sola (las dos
  entraron juntas el 09/12).
- Plan: [2026-12-09-stock-selector-sim.md](../superpowers/plans/2026-12-09-stock-selector-sim.md)
- Prototipo (opción A elegida; la B y la C, descartadas):
  [2026-12-09-stock-selector-sim-prototipo.html](../superpowers/specs/assets/2026-12-09-stock-selector-sim-prototipo.html)
