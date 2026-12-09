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

### 3.4 Buscador de SKU

Al elegir un SKU, el buscador abre su modelo y su capacidad si todos los móviles de ese SKU son de una. Con la SIM pasa igual: si
todos son del **mismo tipo** y el modelo tiene de los dos, abre con ese tipo (`eSIM` o `Física`); si están mezclados, con «Todas».
Abrir un modelo escribiendo su nombre exacto lo abre con SIM «Todas».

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

## Historia

- Spec de la 1.5.0: [2026-12-09-stock-selector-sim-design.md](../superpowers/specs/2026-12-09-stock-selector-sim-design.md)
  (con la nota de la 1.5.1: el selector sale siempre).
- 1.5.1 (09/12): pedida por Imad al ver la 1.5.0 en preprod; la 1.5.0 no llegó a producción sola.
- Plan: [2026-12-09-stock-selector-sim.md](../superpowers/plans/2026-12-09-stock-selector-sim.md)
- Prototipo (opción A elegida; la B y la C, descartadas):
  [2026-12-09-stock-selector-sim-prototipo.html](../superpowers/specs/assets/2026-12-09-stock-selector-sim-prototipo.html)
