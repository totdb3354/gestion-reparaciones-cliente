# IMEIs: los componentes usados en la celda «Trabajos» (1.10.0)

Fecha: 15/12/2026 · Ramas: `dev_imeis_componentes` en la web; `docs_imeis_componentes` en la raíz. El servidor no cambia.
Prototipo aprobado (opción **A · dos líneas**): [`assets/2026-12-15-imeis-componentes-prototipo.html`](assets/2026-12-15-imeis-componentes-prototipo.html).
Decidido con Imad el 15/12.

> **Estado (implementación, 16/12):** se renumeró a 1.11.0 el 15/12 y volvió a 1.10.0 el 16/12 (Imad: no saltar números al subir; el horario por técnico pasa a 1.11.0). La celda usa interlineado fijo (14 + 12 px) para que la
> fila siga en 44 px (con `leading-tight` crecía a 45). El tooltip va a 8 px de la celda (`sideOffset`, como la columna lateral):
> pegado, su flecha tapaba el puntero y se cerraba al abrirse. El tooltip no se abre por el foco que devuelve la ventana al
> cerrarse, solo con el ratón o con el teclado. Las piezas se leen solo de las reparaciones.
> **Preprod (16/12): el «fallo» del recuento (§ «Cómo está hecho hoy» y § 1) no pasa con datos reales.** El formulario guarda
> una reparación (un ID) por pieza (`ReparacionDAO.insertarCompleta`), así que «N Rep» ya contaba bien: de 5.825 IMEIs con
> reparaciones, 0 cambian de número. Contar IDs distintos se queda como defensa y da lo mismo.

## Por qué

En **Reparaciones › IMEIs** (maestro «Agrupado por IMEI»), la columna **Trabajos** dice cuántos trabajos tiene cada móvil
(«1 Rep · 1 Glass · 1 Pul»), pero no qué se le cambió. Para saberlo hay que abrir el detalle del IMEI. Se quieren ver los
componentes usados en la misma fila y, si no caben, completarlos con un tooltip.

## Cómo está hecho hoy

- La web junta los tres historiales (`GET /api/reparaciones/historial`, `/api/glass/historial` y `/api/pulidos/historial`) en
  `useTrabajos` y los agrupa por IMEI en `agruparPorImei` (`modules/taller/lib/grupoImei.ts`). El texto de la celda sale de
  `resumenTipos`.
- El historial de reparaciones trae **una fila por componente**: el SQL hace `LEFT JOIN Reparacion_componente`, y cada fila
  lleva su `tipoComponente`, `esReutilizado` y `observaciones`. Una reparación sin piezas llega como una sola fila con
  `tipoComponente` nulo. Glass y pulidos nunca traen componente.
- **Fallo supuesto (no pasa: ver el estado de arriba):** `construir` cuenta filas, no trabajos. Una reparación con pantalla y batería sale como «2 Rep», y en
  el CSV `agrupado_resumen` como 2 en «Reparaciones».

## Lo que cambia

### 1. El recuento cuenta trabajos, no filas

`countRep`, `countGlass` y `countPul` cuentan **IDs distintos** (`idRep`) de cada tipo. Una reparación con dos piezas es
«1 Rep». Arregla también la columna «Reparaciones» del CSV `agrupado_resumen`, que usa el mismo número. «Inc. abiertas»
no cambia: sigue contando las filas con incidencia abierta, como hoy.

### 2. La celda «Trabajos» en dos líneas

- **Primera línea:** el recuento de siempre («2 Rep · 1 Glass»), ya bien contado.
- **Segunda línea**, en gris pequeño (10,5 px, como la fecha de arriba de la columna Fechas): los componentes de todas las
  reparaciones del grupo, separados por comas.
  - En orden de asignación (la más antigua primero) y, dentro de una reparación, en el orden en que llegan.
  - Una pieza repetida sale una vez con «×N» (`lcdi14pro ×2`). La reutilizada cuenta aparte, en cursiva y con «(reut.)»
    (`lcdi14pro, lcdi14pro (reut.)`).
  - Si hay reparaciones y ninguna lleva piezas: «sin piezas», en cursiva.
  - Si el grupo no tiene reparaciones (solo glass o pulidos), no hay segunda línea y la primera queda centrada como hoy.
- Las dos líneas se cortan con «…» si no caben. El alto de fila no cambia (44 px).
- En la fila seleccionada, las dos líneas pasan a crema, como Fechas (`CREMA_EN_FILA_SELECCIONADA`).
- Las piezas son las de los trabajos que pasan los filtros de IMEI, fechas y cliente, igual que el recuento (los de técnico e incidencias dejan o quitan el IMEI entero, no trabajos sueltos).

### 3. Tooltip con el desglose

Al pasar el ratón por la celda sale el tooltip de la app (`shared/ui/tooltip`, fondo oscuro) con un bloque por trabajo, en
orden de asignación:

```
Reparación · 10/12/2026 · Técnico A
   lcdi15promax, bati15promax, cami15promax
Glass · 12/12/2026 · Técnico C
```

- Cabecera: tipo (Reparación / Glass / Pulido), fecha de asignación (`dd/MM/yyyy`) y técnico. Con incidencia abierta,
  «· incidencia abierta».
- Debajo, solo en las reparaciones: sus piezas, «(reutilizada)» si lo es y, en las piezas `otro…`, su descripción entre
  comillas («otroi13mini — «tornillos inferiores»»), que es donde la guarda el formulario. Sin piezas: «sin piezas».
- Sale siempre, quepa o no la celda: también da la fecha y el técnico de cada trabajo.

### 4. Pulsar la celda abre el desglose

Un clic en la celda abre la ventana de texto de la app (`mostrarTexto`, la misma de Observación y Cliente) con título
«Trabajos de <IMEI>», el desglose en texto y «Copiar». Es lo que se usa en el móvil, donde no hay tooltip. El doble clic en el
resto de la fila sigue abriendo el detalle.

### 5. «Copiar celda»

El menú de clic derecho copia lo que se ve, en una línea: `2 Rep · 1 Glass — lcdi14pro, lcdi14pro (reut.)` (o
`1 Rep — sin piezas`). Sin segunda línea (solo glass o pulidos), solo el recuento, como hoy.

## Fuera de alcance

- El CSV `agrupado_resumen` no gana columna de componentes (solo se arregla el número de «Reparaciones»). Se puede añadir más
  adelante si se pide.
- El detalle del IMEI no cambia: ya enseña una fila por pieza con su columna «Componente».
- El servidor no cambia.

## En el móvil

La pantalla IMEIs aún no está adaptada (la tabla se desplaza de lado). La celda nueva no añade anchos fijos. En el móvil no
hay tooltip (Radix no lo abre con el dedo): al tocar la celda se abre la ventana con el desglose y «Copiar», que en el móvil va
a pantalla completa (fase 0).

## Pruebas

- **Unitarias** (`grupoImei.test.ts`): recuento por IDs distintos (una reparación con dos filas = «1 Rep»), piezas con «×N»,
  reutilizadas aparte, «sin piezas», sin segunda línea si no hay reparaciones, orden por asignación y el texto del desglose
  (incidencia abierta, «otro» con su descripción).
- **De pantalla** (`ImeisPage.test.tsx`): la segunda línea en la fila, el tooltip al pasar el ratón, la ventana «Trabajos de …»
  al pulsar y «Copiar celda».
- **CSV** (`csvImeis.test.ts`): «Reparaciones» cuenta reparaciones.
- **Prueba visual de escritorio** contra la 1.8.0: 0 píxeles (la API falsa no trae trabajos, así que la tabla de IMEIs sale
  vacía y no cambia).
- **Preprod con datos reales:** mirar un IMEI con varias piezas, uno con pieza reutilizada y uno solo de glass.

## Versión

**1.10.0** (función nueva, solo web; la 1.9.0 es el móvil, fase 1, ya en producción; es la siguiente en salir y el horario por técnico pasa a la 1.11.0). CHANGELOG de la web, ficha de
paridad `docs/paridad/imeis.md` y documento del módulo `docs/modulos/taller-imeis.md` (nuevo).
