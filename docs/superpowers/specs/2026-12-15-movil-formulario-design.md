# Móvil, fase 1: el formulario de reparación en el móvil

Fecha: 15/12/2026 · Versión: **1.14.0** (se reservó la 1.12.0; renumerada a 1.13.0 el 17/12 y a 1.14.0 el 19/12) (reserva en `Apuntes/versiones.md`) ·
Ramas: `dev_movil_formulario` en la web; `docs_movil_formulario` en la raíz. Decidido el 15/12 (opción **lista corta que se
abre**). Prototipo aprobado: [assets/2026-12-15-movil-formulario-prototipo.html](assets/2026-12-15-movil-formulario-prototipo.html).
Base: [2026-12-14-movil-fase0-design.md](2026-12-14-movil-fase0-design.md) (1.6.0) y
[2026-12-15-movil-pendientes-design.md](2026-12-15-movil-pendientes-design.md) (1.9.0, `useEsMovil`, `HojaAcciones`), en
producción.

## Por qué

Desde la 1.9.0 el técnico ve sus pendientes en el móvil, pero «Añadir reparación» abre el formulario de escritorio: una tabla de
1030 px que se desplaza de lado. Es el último paso para que el técnico haga **todo** desde el móvil (decisión del 15/12).

## Opciones que se miraron

| Opción | Qué era | Decisión |
|---|---|---|
| **Lista corta que se abre** | Cada componente es una línea; al tocarla se despliega ahí mismo con sus controles | **Elegida**: todo el modelo cabe en una o dos pantallas y el técnico solo toca 1-3 componentes de 15-20 |
| Todas como tarjeta | Cada componente con todos sus controles a la vista | Descartada: 3-4 pantallas de desplazamiento por modelo |
| Lista y hoja desde abajo | Los controles en una hoja; las ventanas de observación y solicitud encima | Descartada: tres capas de ventanas |

## Alcance

El formulario es **uno** y lo montan cinco rutas: Pendientes (reparación y glass, «Añadir») e Historial, Historial de glass e
IMEIs («Editar», supertécnico). Adaptar el formulario adapta las cinco. Las pantallas de Historial e IMEIs siguen sin adaptar
(su versión llegará con su fase); solo se adapta el formulario que abren.

## Cómo se elige la vista

- `useEsMovil()` (1.9.0). Por debajo de 768 px, `FormularioCargado` pinta la **vista del móvil**; por encima, la tabla de siempre.
  Se pinta una de las dos, no las dos: el escritorio no tiene ni un elemento de más y sus pruebas no cambian.
- **No cambia la lógica.** El reductor (`estado.ts`), el guardado (`useGuardado`), el borrador (`useBorrador`), las guardias de
  salida (`GuardiaSalida`, `GuardiaAtras`), el aviso al salir y el título de la pestaña son los mismos. Las dos vistas reciben el
  mismo `estado` y el mismo `dispatch`, y los mismos `guardarFila`, `guardarAccion` y `pulsarGuardar`.
- Las decisiones de cada fila (qué botón sale, si está habilitado, el texto del botón de la fila, la marca, la previsión de stock,
  la sub-fila de agotado) salen de los **mismos selectores** que usa `FilaComponente` (`botonDerecho`, `botonNueva`,
  `muestraEleccion`, `marcaPieza`, `previsionStock`, `subFila`, `filaSinSku`…). La vista del móvil no decide nada por su cuenta.
- Al girar el móvil o cambiar el ancho, la vista cambia sola sin perder nada (todo vive en el reductor). Lo único propio de la
  vista del móvil, qué líneas están abiertas, se recalcula al cambiar.

## Qué se ve en el móvil (de arriba abajo)

El diálogo ya ocupa la pantalla entera desde la 1.6.0. En el móvil no se aplican los `h/w-[calc(100vh-48px)]` ni el
`min-w-[1030px]` del marco: la vista ocupa el 100 % y **no se desplaza de lado**.

### 1. Cabecera (fija arriba)

- Primera línea: la etiqueta del IMEI (`etiquetaImei`, también «· Editando …» en edición) y la **✕** (44 px de toque).
- Segunda línea: el combo del **modelo a todo el ancho** (`ancho="full"`), con «— Selecciona modelo —» y bloqueado cuando hoy lo
  está (`modeloBloqueado`). El rótulo «Filtrar por modelo:» no sale en el móvil.
- Debajo, las bandas de siempre: conflicto, «⚠ Resuelve incidencia», «✓ Borrador recuperado».
- Sin modelo elegido, en lugar de la lista: «Selecciona un modelo de iPhone para continuar» (como hoy).

### 2. Lista de componentes (`LineaComponente`, componente nuevo)

Las mismas filas visibles que la tabla (`filasVisibles`, `filaVisible`), en el mismo orden. Cada una es una **línea** de al menos
52 px, tocable entera:

- el **nombre** del componente;
- la **marca** de la pieza (`marcaPieza`: «+ Nueva», «↺ Reutilizada», «Solicitada»), con sus colores;
- la **cantidad** (o «—» si es reutilizada), gris con 0 y negra si no, roja y en negrita si la fila editada es inválida;
- el **estado** a la derecha, el texto del botón derecho cuando es una etiqueta («✓ Guardada …», «⚠ En camino», «✓ Recibido»,
  «✓  Ya reparado»);
- una flecha que gira al abrir.

Fondo y borde: los mismos que la fila de la tabla por estado (`normal`, `guardada`, `editada`, `yaReparado`, `sinSku`). Una fila
**sin SKU** para el modelo sale atenuada y **no se abre**. La línea abierta lleva una franja azul a la izquierda y fondo blanco.

### 3. Línea abierta

Tocar la línea la abre ahí mismo; volver a tocarla la cierra. Pueden estar **varias abiertas** y no se cierran solas. Controles
apilados, de arriba abajo, cada uno solo cuando hoy sale en la fila:

1. **Elección** (si `muestraEleccion`): «+ Nueva» (o «Solicitar pieza» si `botonNueva` lo dice; deshabilitado si lo está hoy) y
   «↺ Reutilizada», mitad y mitad, 44 px de alto.
2. **SKU** (si no se muestra la elección): el `ComboNavy` de hoy, **a todo el ancho**, con las mismas opciones (`opcionesSku`, el
   chasis con sus resaltados) y el mismo texto vacío («— Elige color —»).
3. **Stock y cantidad**: «Stock N» o la previsión («5 → 4», con su color) y los botones **− y +** de 44 px con la cantidad en
   medio, habilitados como hoy (`controles.mas`, `controles.menos`, solo con «Nueva»).
4. **Pieza**: «× Volver atrás» si la marca lo permite (`marca.quitar`), y «↺ Reutilizada» junto a una solicitud
   (`reutilizadaJuntoASolicitud`).
5. **Agotado**: la sub-fila de hoy (`SubFilaAgotado`) a todo el ancho, con el texto partido en líneas y su botón debajo.
6. **Observación**: «✎ Añadir observación», o el texto completo (sin cortar) y la papelera.
7. **Botón de la fila** cuando es un botón (`guardarFila`: «Guardar fila» o su texto de hoy), a todo el ancho, 44 px.

Las ventanas de observación, solicitar pieza, descripción de la solicitud y salir sin guardar son las de hoy, a pantalla
completa en el móvil desde la 1.6.0.

**Qué líneas salen abiertas al abrir el formulario:** las que tienen algo en marcha sin guardar: una elección hecha, una
observación, una solicitud, o la fila **editada** en «Editar». Las guardadas, las ya reparadas y las intactas salen cerradas.
Si se cambia de modelo (otra lista de filas), las abiertas que ya no existen se olvidan.

### 4. Otras acciones

La sección de hoy (`OtrasAcciones`), con clases `max-md:`: cada acción en su caja, el campo **a todo el ancho** y debajo
«✓ Guardar» (o «✓ Confirmar») y la papelera; «+ Añadir acción» y «+ Cerrar» de 44 px. Sin el alto máximo de 150 px en el móvil
(la página entera ya se desplaza).

### 5. Zona de guardar (fija abajo)

`ZonaGuardar` con `max-md:`: el botón **a todo el ancho**, 48 px. Sale y se esconde cuando hoy (`zonaGuardarVisible`), con su
texto de hoy («Terminar asignación», «✓  Confirmar terminar», «Guardar cambios»).

### Letra y toques

- Campos de texto a **16 px** en el móvil (`max-md:text-[16px]`): las acciones de «Otras acciones» y los `textarea` de
  observación y solicitud. Así el iPhone no hace zoom al tocarlos.
- Todos los botones del móvil, al menos 44 px de alto. Los dos combos (modelo y SKU) también: 44 px de alto y 14 px de letra en
  el móvil, sin cambiar su tamaño en el escritorio.

## Lo que no cambia

- El escritorio entero: la tabla, sus anchos, la cabecera con «Filtrar por modelo:», las ventanas.
- Los datos, el servidor, las rutas, el borrador, los avisos y las confirmaciones.

## Pruebas

- **Unitarias (Vitest):**
  - `LineaComponente`: cerrada (nombre, marca, cantidad, estado, clase de fondo por estado; la sin SKU no se abre) y abierta (cada
    control según el estado, con los mismos selectores que la fila de la tabla; cada toque hace el mismo `dispatch` que la fila).
  - Qué líneas salen abiertas: flujo nuevo intacto (ninguna), con borrador (la de la elección), edición (la editada).
  - `FormularioReparacion` con `useEsMovil` a `true` (`simularMovil` de la 1.9.0): pinta líneas y no la tabla ni la cabecera de
    columnas; elegir «Nueva», sumar y «Guardar fila» llaman a lo mismo que en el escritorio; «Terminar asignación» igual.
  - Las pruebas de escritorio de hoy, **sin cambios**.
- **Móvil (Playwright, `tests/local/movil-formulario.spec.ts`, 390×844, API falsa):** se amplía `apiFalsa.ts` para servir la
  carga del formulario (agrupados de un modelo con varias filas, una ya reparada y una sin SKU) y aceptar el guardado de una fila.
  Abrir «Añadir reparación» desde Pendientes; abrir un componente; «+ Nueva»; «+»; «Guardar fila» manda la petición; «Terminar
  asignación» sale abajo; el formulario **no se desborda** (medido en el contenedor del diálogo); el campo de una acción a 16 px.
- **Escritorio (prueba visual):** antes de tocar nada, **referencia nueva desde la `v1.9.0`**, añadiendo a
  `escritorio-intacto.spec.ts` el formulario abierto con filas (flujo nuevo, a los tres anchos). La rama tiene que dar 0 píxeles
  de diferencia.

## En el móvil

Esta versión es justo eso: la regla 3 se cumple con el diseño de arriba.

## Proceso

1. Prototipo aprobado (15/12), copiado en `assets/`.
2. Plan; rama `dev_movil_formulario` desde `main` (1.9.0); referencia visual desde `v1.9.0` antes de tocar la web.
3. `npm run check`, pruebas del móvil y prueba visual de escritorio a 0 píxeles.
4. Preproducción con turno en `Apuntes/versiones.md`: E2E de escritorio del formulario y prueba en un móvil de verdad con datos de
   prueba creados por la API y borrados al acabar (una reparación de verdad guardada en preprod).
5. Producción; el número de la web sube al que toque.
