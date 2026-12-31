# Reparaciones › IMEIs

Vista por móvil de todo lo que ha pasado por el taller: un **maestro** con una fila por IMEI y un **detalle** con sus trabajos.

Solo con **LOGÍSTICA** (el ADMIN la incluye) desde la 1.21.0, igual que Historial: sin el rol no está en el menú y el servidor responde 403
([usuarios-y-roles.md](usuarios-y-roles.md) §1).

## De dónde salen los datos

La web junta los tres historiales (las mismas consultas que la pantalla Historial, compartidas en caché) y los agrupa por IMEI.
El formulario guarda una reparación (un ID `R…`) por cada pieza: una visita en la que se cambian pantalla y batería son dos
reparaciones, cada una con su pieza. El recuento cuenta IDs distintos por si alguna llegara con varias filas (hoy no pasa).

Desde la 1.21.0, la cabecera del formulario lleva la barra del técnico: cada fila guardada se ve subir sin cerrar
([rendimiento-y-carga.md](rendimiento-y-carga.md) §9). Al editar una reparación hecha no sale.

```mermaid
flowchart LR
  R["GET /api/reparaciones/historial<br/>(una reparación por pieza)"] --> U[useTrabajos]
  G["GET /api/glass/historial"] --> U
  P["GET /api/pulidos/historial"] --> U
  U --> F["filtros: IMEI, fechas, cliente"]
  F --> A["agruparPorImei<br/>(un grupo por IMEI)"]
  A --> T["filtros: técnico, incidencias"]
  T --> M["maestro"]
  A --> D["trabajosDe: filas juntas por ID,<br/>en orden de asignación"]
  D --> C["celda Trabajos:<br/>recuento + piezas + desglose"]
```

## El maestro

- **Trabajos** (desde la 1.10.0): arriba, cuántos trabajos hay de cada tipo («2 Rep · 1 Glass · 1 Pul»), contando IDs
  distintos. Debajo, en gris, las piezas de las reparaciones: las repetidas con «×N», las reutilizadas en cursiva con
  «(reut.)», «sin piezas» si no llevaron. Sin reparaciones no hay segunda línea.
- Al pasar el ratón, el desglose: cada trabajo con su tipo, fecha de asignación, técnico, «incidencia abierta» si la tiene y,
  en las reparaciones, sus piezas (las «otro…» con su descripción). Al pulsar, el mismo desglose en una ventana con «Copiar».
  En el móvil no hay tooltip: se toca la celda.
- El CSV `agrupado_resumen` lleva el recuento por tipo, sin las piezas.

## Decisiones

- **Las piezas se sacan en la web, no en el servidor** (1.10.0): el historial ya trae cada pieza en su fila; agrupar en el
  navegador evita otra consulta y respeta los mismos filtros que el recuento.
- **El tooltip sale siempre**, quepa o no la celda: además de las piezas da la fecha y el técnico de cada trabajo.

## Qué mirar si algo falla

- Un recuento raro: mirar en el detalle del IMEI cuántos IDs distintos hay (el detalle enseña una fila por reparación, cada una con su pieza).
- Una pieza que no sale: la fila del historial no trae `tipoComponente` (reparación cerrada sin piezas).
- «No tienes permisos para realizar esta acción.» al abrirla: a esa persona le falta LOGÍSTICA.
