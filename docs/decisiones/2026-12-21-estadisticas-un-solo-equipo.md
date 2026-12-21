# Las Estadísticas de la 1.15.0 pasan a un solo equipo, Taller y Apoyo, con la escala de glass igualada

Fecha: 21/12/2026 · Versión: la de la carga por puntos (número al salir; no habrá 1.15.x) · Módulos:
[estadisticas.md](../modulos/estadisticas.md), [rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md),
[usuarios-y-roles.md](../modulos/usuarios-y-roles.md) · Decisión anterior:
[2026-12-17-carga-por-puntos.md](2026-12-17-carga-por-puntos.md) (D12, D13)

## Contexto

- La **1.15.0** (Estadísticas, en producción el 21/12) copió el modelo del programa externo: dos grupos con objetivo
  (Reparación y «Línea de cristal»), la posventa sin objetivo, y «no cuenta» para lo que no debe entrar en nada.
- La **carga por puntos** había decidido el 18/12 el contrario: **un solo equipo** con la escala de glass, marco y láser
  igualada cada mes, y el apoyo aparte (D12 y D13).
- Desde el merge del 21/12 las dos convivían con un **puente**: la carga por puntos sacaba Taller/Apoyo de los cinco papeles de
  la 1.15.0. Dos modelos para la misma columna.

## Decisión (Imad, 21/12)

- **Un solo equipo, Taller, y el apoyo aparte, también en las Estadísticas.** Todo sale junto, en la misma versión.
- **Conversión** de la columna `Tecnico.PAPEL_ESTADISTICA`: `REPARACION` y `CRISTAL` → `TALLER`; `APOYO`, `NO_CUENTA` y
  `POSVENTA` → `APOYO`. Después Imad cambia a mano a quien haga falta.
- **Las dos pantallas y sus permisos no cambian.** `/api/estadisticas/**` y las pantallas de la 1.15.0 siguen siendo **solo
  ADMIN** en esta versión. Abrirlas al rol RENDIMIENTO llegará cuando las dos pantallas se junten en una.
- **Un solo control del grupo:** la columna «Grupo» de Gestión › Usuarios, solo ADMIN. Sale el selector de «Cambiar roles».

## Por qué se deja el modelo del programa externo

- **Hay técnicos que hacen glass y reparación.** Un grupo fijo por persona compara sus días con la línea equivocada.
- **La causa de separar era la escala**, y la igualación mensual la arregla: un día completo vale lo mismo en las dos líneas.
- **Dos modelos en el mismo ERP darían dos «rendimientos» distintos** para la misma persona, según la pantalla.
- **La posventa vuelve** cuando el ERP tenga las revisiones.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Mantener los cinco papeles con el puente | Dos verdades para el mismo dato; cada cambio habría que mantenerlo en los dos modelos |
| Una 1.15.x aparte, solo con las Estadísticas | Dos despliegues que tocan las mismas tablas y la misma columna, con la calibración y la igualación entre medias |
| Juntar ya las dos pantallas y abrirlas a RENDIMIENTO | Permisos distintos y otro trabajo, fuera de este encargo; «Rendimiento» ya es el nombre de la de producción |

## Consecuencias

- **Se pierde la coincidencia con el programa externo** (1 493 de 1 510 con la 1.15.0 sola): ver §8 de
  [estadisticas.md](../modulos/estadisticas.md). En la primera hora tras el despliegue, la calibración automática y la
  igualación cambian los valores de la tabla y con ellos todas las cifras. Se aceptó el arranque automático; Imad fija a mano
  lo que quiera conservar (`A_MANO`) y el despliegue guarda los valores de antes y de después para vigilarlo.
- La fila «Cristal» de la calibración pasa a medirse en **días de glass** de todo el taller, no en los días de «gente de cristal».
- Quien estaba en «no cuenta» pasa a apoyo, y su trabajo **suma en los teléfonos del taller**. Los usuarios sin rol Técnico que
  siguen en la tabla (inactivos) no se pueden cambiar desde la web: normalmente quedan en apoyo (la migración los convierte por su papel de antes).
- **Un solo control del grupo**, la columna de Usuarios. Se aparta del §12.3 del spec, que lo ponía en «Cambiar roles»: es lo
  que el admin ya usa en producción, es un clic sin abrir ventana, el estado y el control están en el mismo sitio, y «Cambiar
  roles» vuelve a ser solo roles, sin dos `PUT` encadenados en un «Guardar».
- **Límite conocido:** se igualan líneas, no personas (decisión del 17/12).
- **La migración no es aditiva** (convierte una columna y cambia un tipo): en producción va fuera de horario, con un corte
  estimado de 40-60 s, y con vuelta atrás en `sql/vuelta-atras-carga-puntos.sql`.

## Decisiones técnicas

- **Marca «a mano»:** la migración nunca pisa `Dificultad_puntos.PUNTOS`; lo que el admin cambió desde la 1.15.0 (ni v7 ni el
  último valor del ERP) en las claves que calcula el ERP queda `A_MANO`, para que la primera calibración no lo pise.
- **Copias `Tecnico_papel_antes` y `Dificultad_puntos_antes`**, sin `IF NOT EXISTS`: si existen, la migración se para.
  Son la vuelta atrás.
- **`grupos` sigue siendo una lista** en la API de Estadísticas, de un solo elemento (`grupo:taller`, «Taller»): el contrato
  no cambia de forma.
- **Fuera el control «No cuenta»** (técnicos «No cuenta» que cierran trabajos): ya no existe ese papel.
- **«Cómo anota»** entra con 20 teléfonos R o más en 6 meses, y la media es «Media del taller»: quien casi solo hace glass no
  sale con porcentajes de tres teléfonos.
- **Fila «Cristal» de la calibración** por días de glass (la definición de la igualación, `DiaDeLinea`): ya no hay personas «de
  cristal», y los cristales sueltos de un día de reparación bajarían los «cristales por día» sin que la línea vaya más lenta.
- **Menú con `excepto`:** «Rendimiento» (1.15.0) no puede llevar `end` porque vive en `/estadisticas/dia`, `/equipo`…; con
  `excepto: ['/estadisticas/rendimiento']` no sale activo debajo de la ruta de «Carga por puntos».
- **`/estadisticas` según el rol:** el ADMIN va a Hoy / Ayer; quien solo tiene RENDIMIENTO, a «Carga por puntos» (los favoritos
  de antes); los demás, aviso y `/reparaciones`.
- **El registro de la tabla de puntos** trae `EDITAR_PUNTOS` (los cambios del antiguo `PUT` desde «Datos y método»).
