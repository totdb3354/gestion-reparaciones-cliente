# Stock de teléfonos: selector SIM física / eSIM

Fecha: 09/12/2026 · Versión: **1.5.0** (reservada en `Apuntes/versiones.md`) · Ramas: `dev_sim_esim` en la web; `docs_sim_esim` en la raíz.
Decidido con Imad el 09/12. Prototipo: [assets/2026-12-09-stock-selector-sim-prototipo.html](assets/2026-12-09-stock-selector-sim-prototipo.html)
(opción **A**; la B y la C se descartaron).

> **1.5.1 (09/12, decidido con Imad al verla en preprod):** el selector **sale siempre**, en todos los modelos. En uno de un solo
> tipo, la otra opción sale con 0, en gris y sin poder pulsarse (misma regla que una capacidad sin stock). `pestanasSim` da `null`
> solo sin móviles. Lo que esta spec dice de «solo sale con los dos tipos» vale para la 1.5.0 y queda sustituido por esto.

## Por qué

En «Stock de teléfonos» un modelo junta los móviles de SIM física y los eSIM: la columna lateral, las pestañas de capacidad y la
tabla color × grado los cuentan juntos. La única pista es la marca gris **eSIM** al lado del grado en cada fila
(`columnas.tsx`), y para saber cuántos eSIM hay de un modelo hay que contarlos fila a fila. Se quiere ver y filtrar el tipo de
SIM como ya se hace con la capacidad.

## Opciones que se miraron (prototipo)

| Opción | Qué era | Decisión |
|---|---|---|
| **A · Selector aparte** | «SIM: Todas · Física · eSIM» al lado de las pestañas de capacidad, combinable con ellas | **Elegida** |
| B · Dentro de las pestañas | «128 GB», «128 GB eSIM», «256 GB»… | Descartada: muchas pestañas |
| C · Separar en la columna | «iPhone 14» e «iPhone 14 eSIM» como dos modelos | Descartada: cambia la columna y el buscador |

En la A se probó también una marca «eSIM n» en la fila del modelo de la columna lateral: **no se pone**, la columna se queda como
está.

## Qué se ve

- En la cabecera del modelo, detrás de las pestañas de capacidad, una etiqueta pequeña **SIM** y un grupo de tres botones:
  **Todas · Física · eSIM**, cada uno con su número. Mismo aspecto que `PestanasCapacidad` (borde, azul noche al elegirlo, número en
  gris). El botón **eSIM** lleva su propio color (cian oscuro, como en el prototipo: texto `#0e7490`, fondo elegido `#0e7490`) para
  que no se confunda con una capacidad.
- El selector **solo sale si el modelo tiene móviles de los dos tipos** entre todos los suyos que llegan al stock (`todos`, los
  mismos de los que salen las pestañas de capacidad, cuenten o no). Un modelo solo de SIM física (iPhone 13) o solo eSIM no lo
  enseña.
- La marca **eSIM** de cada fila se queda como está. La columna lateral, el buscador de modelos y la tabla de móviles (columnas)
  no cambian.

## Cómo funciona

### Números cruzados

- Los números de las **pestañas de capacidad** cuentan solo los móviles del tipo de SIM elegido.
- Los números del **selector de SIM** cuentan solo los móviles de la capacidad elegida.
- Los dos cuentan como hoy las pestañas: solo lo que **cuenta como stock** (`cuentaComoStock`).
- Un botón (de capacidad o de SIM) está **apagado** si no tiene nada que enseñar con lo otro elegido: misma regla que
  `pestanasCapacidad` (activo si tiene stock o algún móvil que se ve con los interruptores como estén), también «Todas». Las
  pestañas de capacidad no desaparecen al elegir una SIM: las que se quedan sin nada salen apagadas.
- Si tras recargar la capacidad elegida se queda sin nada con la SIM elegida, la capacidad vale como «Todas» (como hoy cuando una
  pestaña se apaga).

### Lo que filtra

Con Física o eSIM elegido, el filtro entra en `delModelo`, así que lo siguen **todo lo de debajo**: la tabla color × grado
(`MatrizColorGrado`), los filtros (`FiltrosMoviles`), el contador «N móviles», la tabla de móviles y el número de «Ver
reservados» (`nReservados`, que también filtra por SIM).

### Cuándo vuelve a «Todas»

| Acción | SIM elegida | Filtros de color/grado/… y SKU |
|---|---|---|
| Abrir **otro** modelo (columna, buscador o una pastilla de capacidad de otro modelo en la columna) | Vuelve a **Todas** (salvo un SKU del buscador que la elija) | Se borran (como hoy) |
| Cambiar de capacidad del **mismo** modelo (pestaña de la cabecera o pastilla de su fila en la columna) | **Se queda** si esa SIM tiene algo en la capacidad nueva; si no, vuelve a **Todas** (revisión final, 09/12) | Se borran (como hoy) |
| Cambiar de SIM | — | **Se quedan** |
| «← Volver» desde el detalle de un IMEI | Se queda (vive en el store) | Se quedan (como hoy) |
| La SIM elegida deja de tener sentido (el modelo ya no tiene de los dos tipos tras recargar) | Vale como **Todas** | — |

### Buscador de SKU

`aplicarSku` hoy elige la capacidad si todos los móviles del SKU son de una. Igual con la SIM: si todos son del **mismo tipo** y el
modelo tiene de los dos, el destino lleva ese tipo (`sim: 'esim'` o `'fisica'`); si no, `null` (Todas). `resolverEnter` con un
modelo exacto abre con `sim: null`.

## Cómo se hace (solo web)

El servidor ya manda `esEsim` en cada móvil (`MovilStock`, desde la 0.9.24). No cambian el servidor ni la base.

- **`estado.ts`**: `EstadoStock` gana `sim: Sim | null` (`type Sim = 'fisica' | 'esim'`), al lado de `capacidad`; inicial `null`.
  `claveFiltros` **no** cambia (la SIM no forma parte de la clave, para que cambiarla no borre los filtros).
- **`modelo.ts`**:
  - `simDe(m): Sim` y `pasaSim(m, sim)` (`sim === null` pasa todo).
  - `pestanasCapacidad(todos, verNoCuenta, verReservados, sim)`: cuenta y activa con la SIM aplicada.
  - `pestanasSim(todos, verNoCuenta, verReservados, capacidad)`: `null` si el modelo no tiene de los dos tipos; si no, las tres
    pestañas (`{ sim: Sim | null; stock; activa }`) con la capacidad aplicada.
- **`SelectorSim.tsx`** (nuevo, junto a `PestanasCapacidad.tsx`): pinta las pestañas de SIM; `role="group"`, `aria-label="Tipo de
  SIM"`, `aria-pressed` y `aria-label` «eSIM: 5» en cada botón, como las de capacidad.
- **`buscador.ts`**: `Destino` gana `sim: Sim | null`; `aplicarSku` lo rellena como se dice arriba.
- **`StockTelefonosPage.tsx`**: lee `sim` del store, lo valida contra `pestanasSim` (como hace con la capacidad), lo aplica en
  `delModelo` y `nReservados`, pinta `SelectorSim` detrás de `PestanasCapacidad` y lo guarda en `abrirModelo` (otro modelo →
  `null`; misma pestaña de modelo con otra capacidad → se queda) y en un `elegirSim` nuevo que no toca `filtrosDe`.
- **Versión**: `package.json` de la web a **1.5.0** (la web enseña el número en producción).

## Pruebas

- `modelo.test.ts`: `pasaSim`; `pestanasCapacidad` con SIM (números y apagadas); `pestanasSim` (`null` con un solo tipo, números
  con capacidad, apagadas, solo stock en el número).
- `buscador.test.ts`: SKU todos eSIM → `sim: 'esim'`; mezclados → `null`; modelo de un solo tipo → `null`.
- `StockTelefonosPage.test.tsx`: el selector sale con un modelo mixto y no con uno de un solo tipo; elegir eSIM filtra la tabla y
  los números de capacidad; cambiar de capacidad mantiene la SIM; cambiar de modelo vuelve a Todas; cambiar de SIM mantiene un
  filtro de color.
- Preprod: mirar con datos reales un modelo con eSIM (iPhone 14/15 de EE. UU.) que los números de Física + eSIM sumen el de Todas.

## Fuera de alcance

- Marca «eSIM n» en la columna lateral (descartada en el prototipo).
- Partir por SIM en «Qué revisar» (ya separa físico y eSIM por modelo-color desde la 0.9.25) o en «Por pasar a NSYS».
- Un selector de SIM en Pedidos.
