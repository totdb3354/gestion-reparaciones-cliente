# Móvil: la hoja de técnicos de Asignaciones separa a los que no vienen hoy

Fecha: 28/12/2026 · Versión: **1.19.1** · Ramas: `dev_movil_hoja_ausentes` en la web y `docs_movil_hoja_ausentes` en la raíz,
las dos desde `main` 1.19.0. Servidor sin cambios. **En producción desde el 28/12 a las 16:52** (tag `v1.19.1`, web `68d6148`; solo
se reinició nginx).

Antes: [2026-12-21-movil-asignaciones-design.md](2026-12-21-movil-asignaciones-design.md) (1.19.0, la hoja de técnicos) y
la carga por puntos de la 1.18.0 (el panel de carga separa a los ausentes: [rendimiento-y-carga.md](../../modulos/rendimiento-y-carga.md)).

## Qué pasa hoy

En el móvil, al tocar el técnico de una tarjeta de Asignaciones se abre la **hoja de técnicos** (`HojaTecnicos`). La hoja
lista a todos los técnicos activos en un solo bloque, cada uno con su % de carga de Pedidos. No distingue a los que hoy no
vienen.

El **panel de carga** (escritorio y móvil) sí los separa desde la 1.18.0. Primero van los que vienen. Debajo, tras un
separador «No vienen hoy», van los ausentes, atenuados y con la pastilla «Ausente» en vez del %. Su ayuda dice: «No viene hoy.
El reparto automático de glass no le da nada hoy. Se le puede asignar a mano».

La hoja ya pide la misma respuesta de carga que el panel (`useCargaTecnicos`), y en ella cada fila trae `ausente`. El dato ya
llega; falta pintarlo.

## Qué cambia

Solo la hoja de técnicos del móvil:

1. **Arriba, los que vienen hoy**, en el mismo orden que ahora (el de la lista de técnicos). Cada uno lleva su % de color y
   el actual va en negrita con ✓.
2. **Si hay alguno ausente**, debajo va un separador «NO VIENEN HOY», con el mismo texto y estilo que el del panel (letra
   pequeña en mayúsculas, gris, con una línea). No es un botón y no se puede tocar.
3. **Los ausentes** van debajo, en el mismo orden relativo, atenuados como en el panel (`opacity-55`). En vez del % llevan la
   pastilla naranja «Ausente» del panel. Siguen a tamaño de dedo y **se pueden tocar**: reasigna directamente, con el aviso de
   «Deshacer», igual que con cualquier otro. No hay pregunta de confirmación (decidido el 28/12): es lo que ya hace el
   escritorio, que deja asignar a mano a quien no viene.
4. **Si el técnico actual de la asignación no viene hoy**, va abajo con los ausentes, en negrita y con ✓. Tocarlo solo
   cierra la hoja, como ahora.
5. **Mientras llega la carga** (los primeros instantes al abrir la hoja), sale la lista como hoy: todos juntos y sin %.
   Cuando llega, los ausentes pasan abajo. Es el mismo momento en que hoy aparecen los %.
6. Un técnico de la lista que **no venga en la respuesta de carga** cuenta como presente, igual que ahora, y sale sin %.

**Accesibilidad:** el nombre accesible del botón de un ausente es «Nombre, no viene hoy», para que un lector de pantalla no
lo lea igual que a los demás. El separador va con `aria-hidden` en su línea, como en el panel.

Descartado:
- Preguntar antes de asignar a un ausente, o no dejar elegirlo. Lo primero añade un paso que el escritorio no tiene; lo
  segundo va contra la regla del panel («se le puede asignar a mano»).
- Ordenar a los presentes por su carga, como hace el panel. Hoy la hoja sigue el orden de la lista de técnicos y esta
  versión no cambia eso.
- Reutilizar la fila del panel (`FilaTecnico`). Es otra caja (barras, 100 px de nombre, cifras a dos líneas) y obligaría a
  tocar el escritorio.
- Separar también a los ausentes en «Asignar trabajos» o en el desplegable de técnico del escritorio. Ahí se ve en el
  ordenador, y el escritorio no cambia en esta versión.

## Cómo se hace

- `HojaTecnicos.tsx` usa `separarAusentes` de `carga.ts`, la misma regla que el panel. Así la hoja y el panel siempre están
  de acuerdo en quién no viene. Como `separarAusentes` trabaja sobre filas de carga y la hoja pinta la lista de técnicos, la
  hoja reparte su lista con el conjunto de `idTec` ausentes que saca de esa función. Sin carga, ese conjunto está vacío.
- La pastilla «Ausente» del panel (`FilaTecnico.tsx`) lleva hoy sus clases escritas en el propio JSX. Se sacan a una constante
  exportada en `carga.ts` (`CLASES_PASTILLA_AUSENTE`) que usan el panel y la hoja. Las clases son las mismas, así que el
  panel no cambia; la prueba visual de escritorio lo comprueba.
- El texto del separador («No vienen hoy») también se comparte desde `carga.ts` (`TEXTO_NO_VIENEN_HOY`), para que no se
  separen con el tiempo.
- El servidor no cambia: `ausente` ya viene en `/api/reparaciones/carga-tecnicos` desde la 1.18.0.

## En el móvil

Es un cambio solo del móvil. La hoja ya era de tamaño de dedo y lo sigue siendo:
- botones de 48 px de alto (`min-h-12`), también los de los ausentes;
- el separador no se puede tocar y no roba altura de toque a los botones;
- nada nuevo con ancho fijo.

## En el ordenador

No cambia nada. La única pieza que toca el escritorio es sacar a una constante las clases de la pastilla «Ausente», con el
mismo texto exacto de clases. La prueba visual de escritorio (`escritorio-intacto`, 99 capturas a 1280, 1366 y 1920) tiene que
salir a 0 píxeles contra referencias hechas desde `main` 1.19.0.

## Pruebas

- **Unitarias de `HojaTecnicos`** (Vitest y Testing Library, con la carga simulada):
  - con un ausente, sale después del separador «No vienen hoy», y los presentes antes y en su orden;
  - el ausente lleva «Ausente» y no su %, y su nombre accesible es «…, no viene hoy»;
  - tocar a un ausente llama a `onElegir` con su `idTec`;
  - si el actual es ausente, va abajo con ✓ y tocarlo no llama a `onElegir`;
  - sin ausentes no hay separador;
  - sin carga todavía, todos juntos, sin separador y sin %.
- **`carga.ts`**: sin pruebas nuevas para las constantes. Las de `PanelCarga` ya miran en pantalla «No vienen hoy» y
  «Ausente», y la de `separarAusentes` sigue igual.
- **Prueba local del móvil** (`tests/local/movil-asignaciones.spec.ts`): a 390 px, con un técnico ausente en la carga
  inventada, al tocar el técnico de una tarjeta el ausente sale abajo, tras «No vienen hoy». Para no cambiar las capturas del
  escritorio, el ausente se marca con una opción nueva de `prepararApiFalsa` que solo usa esta prueba. La carga inventada de
  siempre (`CARGA` en `apiFalsa.ts`) no cambia.
- **Escritorio a 0 píxeles**, como arriba.
- **Preprod:** abrir la hoja con un técnico que hoy no viene (un día que no trabaja en su horario, o uno marcado con «no
  viene»), mirarlo con Playwright a tamaño de iPhone y reasignar a ese ausente con «Deshacer», comprobándolo por la API.

## Fuera de esta versión

- Ordenar a los presentes por carga en la hoja.
- Ausentes en «Asignar trabajos» y en el desplegable de técnico del escritorio.
