# Color de la cuenta: elegido por cada persona y guardado en el servidor

Fecha: 18/12/2026 · Módulo: [usuarios-y-roles.md](../modulos/usuarios-y-roles.md) · Spec:
`docs/superpowers/specs/2026-12-18-color-cuenta-design.md`

## Contexto

Varias personas comparten PC y entran con su cuenta una tras otra. Con una sola apariencia es fácil no darse cuenta de qué
cuenta está abierta. Hace falta una señal visible a primera vista, que cada uno pueda poner a su gusto.

## Opciones

| Opción | Pros | Contras |
|---|---|---|
| **Color en `localStorage` del navegador** | Sin cambios en el servidor | No sigue a la cuenta: en otro PC o en el móvil sale el azul de siempre |
| **Color asignado por el administrador** | Sin repetidos | Hay que mantenerlo; la gente no lo elige; no es libertad de cada uno |
| **Modo oscuro / temas completos** | Más personalización | Obliga a revisar todos los colores de estado; mucho más alcance |
| **Color por cuenta, en el servidor, elegido por cada uno** | Sigue a la cuenta en cualquier PC y en el móvil | Una columna nueva y una ruta |

## Decisión

La última. Columna `Usuario.COLOR` (nula = azul) y `PUT /api/usuarios/yo/color`. Cada uno elige el suyo desde su menú; los
repetidos están permitidos. Seis colores, aprobados en el prototipo. Un «tema» es solo el color principal: se cambian los
ocho tokens de marca (barra, pestaña activa, botones, fila seleccionada, enlaces de acción, foco) y nada de los colores de
estado de las filas. Sin elegir, azul marino, como hasta ahora; el login siempre es azul.

## Consecuencias

- La migración solo añade una columna nula y va antes del servidor nuevo; sin ella el login falla (500) para todos. Vuelta
  atrás: quitar la columna, con el servidor anterior ya puesto (quitarla antes rompe el login).
- Quien no elige nada no ve ningún cambio; el escritorio en azul se verificó idéntico a la 1.12.0 (0 px de diferencia).
- Si falla el guardado (y entretanto no se ha elegido otro color ni ha entrado otra cuenta), la web vuelve al color anterior y avisa, para que lo que se ve sea siempre lo que hay guardado.
- No hay registro en Logs: no es un dato de negocio.

## Ampliación 1.13.1 (21/12/2026): el fondo de las pantallas

El gris de detrás de las tablas (`fondo-vista`, `#DDE1E7`) es azulado y desentonaba con los demás colores. Desde la 1.13.1
cada tema lleva también su fondo: el mismo gris claro con el matiz de su color, con algo más de color que un simple toque
(opción B del prototipo, Imad). El azul se queda en `#DDE1E7` para que quien no ha elegido no vea ningún cambio; los fondos
de Gestión, del login y de los diálogos pequeños, los colores de estado y las tablas no cambian. Spec:
`docs/superpowers/specs/2026-12-21-fondo-tema-design.md`.
