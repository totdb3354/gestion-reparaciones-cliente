# Móvil: controles a tamaño de dedo (1.20.1) — plan

> **Para agentes:** SUB-SKILL: superpowers:subagent-driven-development. Las tareas 1-4 van **a la vez**, cada una en su worktree y con
> sus propios ficheros; el coordinador las junta en `dev_movil_controles`.

**Objetivo:** en el móvil, desplegables de casillas, ✕ de las ventanas y «Cambiar contraseña» a tamaño de dedo.

**Arquitectura:** solo clases `max-md:` y `md:hidden` en los componentes que ya existen. Sin ramas de React nuevas ni servidor.

**Tecnología:** React 19, Tailwind 4, Radix, Vitest + Testing Library, Playwright local con la API falsa.

Spec: `docs/superpowers/specs/2026-12-28-movil-controles-design.md`.

## Global Constraints

- El escritorio (≥ 768 px) no cambia ni un píxel: toda clase nueva lleva `max-md:`, o el elemento nuevo lleva `md:hidden`.
- En el móvil: zona de toque ≥ 44 px, y campos de texto a 16 px.
- Nada se sale de lado a 390 px.
- No se cambia el texto «Close» de la ✕ común. La ✕ de las dos ventanas nuevas se llama «Cerrar».
- Cada tarea toca **solo** los ficheros de su lista. Si hace falta otro, parar y decirlo.
- Datos inventados en las pruebas: el repo es público (ni empresa ni personas).
- En el PC: Vitest con `VITEST_MAX_WORKERS=2` y solo los ficheros tocados; eslint de lo tocado; `npx tsc -b`. La suite entera la pasa GitHub.
- Commits en español, sin línea `Co-Authored-By`. Sin push, sin merge y sin tags.

---

### Task 0: Capturas de escritorio que faltan y referencias de la 1.20.0

**Files:**
- Modify: `tests/local/escritorio-intacto.spec.ts`

**Interfaces:**
- Produces: referencias en `C:/Users/dev/Documents/capturas-escritorio/v1.20.0` (108 PNG).

- [ ] **Step 1:** añadir, dentro del bucle de anchos, tres pruebas (9 capturas más), con el mismo estilo que las que hay:
  - `multiselect-abierto-${ancho}.png`: `/reparaciones/pendientes` con `PENDIENTES` y el desplegable de «Tipo» abierto, con una opción marcada.
  - `cambiar-password-${ancho}.png`: menú del usuario › «Cambiar contraseña», con la ventana abierta.
  - `descripcion-solicitud-${ancho}.png`: formulario con `FORMULARIO`, dejando la batería sin stock (en la prueba, sobre una copia de los datos), «Solicitar pieza» → confirmar → lápiz «Editar descripción de solicitud de Batería», con la ventana abierta.
  El cursor de texto no puede salir en la captura (Playwright lo oculta por defecto: no cambiar `caret`).
- [ ] **Step 2:** sacar las referencias (`--update-snapshots`) con `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.20.0`.
- [ ] **Step 3:** volver a pasar todo sin `--update-snapshots`. Esperado: 108 passed.
- [ ] **Step 4:** eslint, `npx tsc -b` y commit: `test(escritorio): capturas del desplegable abierto, «Cambiar contraseña» y «Editar descripción de solicitud»`.

---

### Task 1: Desplegable de casillas y filtros de Pendientes

**Files:**
- Modify: `src/shared/ui/MultiSelect.tsx`
- Modify: `src/modules/taller/pendientes/PendientesPage.tsx` (l. 153-165)
- Modify: `src/modules/taller/pendientes/PulidosPendientesPage.tsx` (l. 125 y su «Limpiar filtros», si lo tiene)
- Test: `src/shared/ui/MultiSelect.test.tsx`
- Create: `tests/local/movil-casillas.spec.ts`

- [ ] **Step 1: prueba que falla** en `MultiSelect.test.tsx`: con el desplegable abierto y con `opcionTodas`, el botón tiene `max-md:h-11` y
  `max-md:text-[14px]`; cada `<label>` (la de «todas» y las normales), `max-md:min-h-11` y `max-md:text-[14px]`; cada casilla,
  `max-md:size-5`; y siguen estando `h-10`, `text-[12px]`, `w-56`, `max-h-72` y `size-4`, que son las del escritorio.
- [ ] **Step 2:** pasarla y ver que falla.
- [ ] **Step 3: código.** Clases que se **añaden**, sin quitar ninguna:
  - botón: `max-md:h-11 max-md:text-[14px]`
  - `PopoverContent`: `max-md:w-auto max-md:min-w-[max(14rem,var(--radix-popover-trigger-width))] max-md:max-w-[calc(100vw-1rem)] max-md:max-h-[min(24rem,var(--radix-popover-content-available-height))] max-md:p-1`
  - las dos `<label>`: `max-md:min-h-11 max-md:gap-3 max-md:px-2 max-md:text-[14px]`
  - los dos `Checkbox`: `className="max-md:size-5"`
  - `PendientesPage`: `max-md:h-11` en `FiltroImei` y en el `BotonSecundario` «Limpiar filtros». Lo mismo en `PulidosPendientesPage`.
- [ ] **Step 4:** pasar Vitest de `MultiSelect` y de `src/modules/taller/pendientes`.
- [ ] **Step 5: Playwright** `movil-casillas.spec.ts` (390×844, `hasTouch`). Mide con `boundingBox`:
  - Pendientes («Tipo») y el detalle del IMEI («Técnico» e «Incidencias»; ver `movil-stock.spec.ts` para llegar): botón ≥ 44, **cada** fila
    ≥ 44, letra de 14 px, casilla de 20 px, la lista mide al menos lo que el botón y no se sale de los 390 px;
  - tocar una fila la marca, y el texto del botón cambia;
  - «Limpiar filtros» y «Filtrar por IMEI» de Pendientes ≥ 44, y el de Pulidos también;
  - la página no se desborda de lado.
- [ ] **Step 6:** eslint, `npx tsc -b` y commit: `feat(movil): los desplegables de casillas y los filtros de Pendientes, a 44 px`.

---

### Task 2: La ✕ común de las ventanas, a 44 px

**Files:**
- Modify: `src/shared/ui/dialog.tsx` (la clase de `DialogPrimitive.Close` y el comentario de `DialogContent`)
- Test: `src/shared/ui/dialog.test.tsx`
- Create: `tests/local/movil-ventanas.spec.ts`
- Modify, **solo si su título queda debajo de la ✕**: el fichero de esa ventana, añadiendo hueco a la derecha con `max-md:pr-12` en el título
  o en su cabecera. No se tocan `CambiarPasswordDialog.tsx`, `DialogoDescripcionSolicitud.tsx`, `CampoPassword.tsx` ni nada de las
  tareas 1, 3 y 4.

- [ ] **Step 1: prueba que falla** en `dialog.test.tsx`: la ✕ (`Close`) tiene `max-md:size-11`, `max-md:top-1`, `max-md:right-1` y `max-md:fixed`,
  y conserva `absolute`, `top-4` y `right-4`. Con `showCloseButton={false}`, no hay ✕.
- [ ] **Step 2:** pasarla y ver que falla.
- [ ] **Step 3: código.** En la clase de la ✕, cambiar `max-md:top-3 max-md:right-3` y `max-md:p-1.5` por
  `max-md:top-1 max-md:right-1 max-md:flex max-md:size-11 max-md:items-center max-md:justify-center`. El resto se queda igual. El centro del
  icono casi no se mueve (de 26 a 26 px del borde).
- [ ] **Step 4: repasar todas las ventanas** que usan `DialogContent` con la ✕ común (`grep -rn "<DialogContent\|<DialogoAlmacen" src`). Para cada
  una, ver en el código o a 390 px si la caja de la ✕ (x 342-386, y 4-48) pisa el título o el primer control. Arreglar solo las que lo
  pisen. En el informe, una tabla con **todas**: ventana, si la pisa y qué se hizo.
- [ ] **Step 5: Playwright** `movil-ventanas.spec.ts` (390×844, `hasTouch`): abrir al menos seis ventanas distintas que se puedan abrir con la API
  falsa (Nuevo cliente, comentario de una asignación, observación del formulario, «Asignar trabajos», «Técnicos de glass», una de
  `DialogoAlmacen`…). En cada una: la ✕ mide ≥ 44×44, está dentro de la pantalla, no se solapa con el texto del título (medido con
  un `Range` sobre su contenido, no con la caja del bloque) ni con ningún botón o campo, y al tocarla se cierra.
- [ ] **Step 6:** Vitest de `dialog.test.tsx` y de las ventanas tocadas; `movil-base` con Playwright, que sigue en verde.
- [ ] **Step 7:** eslint, `npx tsc -b` y commit: `feat(movil): la ✕ de las ventanas mide 44 px y ningún título queda debajo`.

---

### Task 3: «Editar descripción de solicitud» con cabecera y ✕

**Files:**
- Modify: `src/modules/taller/formulario/DialogoDescripcionSolicitud.tsx`
- Test: `src/modules/taller/formulario/SubFilaAgotado.test.tsx`
- Create: `tests/local/movil-formulario-cerrar.spec.ts`

**Interfaces:**
- Consumes: `DialogClose` de `@/shared/ui/dialog` (ya se exporta).

- [ ] **Step 1: prueba que falla** en `SubFilaAgotado.test.tsx`: abierta la ventana, hay un botón «Cerrar» dentro de un contenedor con `md:hidden`; al pulsarlo,
  la ventana se cierra y la descripción y la `revision` no cambian (igual que con «Cancelar»). El diálogo sigue llamándose
  «Editar descripción de solicitud».
- [ ] **Step 2:** pasarla y ver que falla.
- [ ] **Step 3: código.** `DialogContent` añade `max-md:flex max-md:flex-col`. Después del `DialogTitle` en `sr-only`, que no cambia, va:
  ```tsx
  {/* Solo en el móvil (1.20.1): título a la vista y ✕ de 44 px, fijos arriba. El nombre accesible sigue siendo el DialogTitle. */}
  <div className="sticky top-0 z-10 -mx-4 -mt-4 flex shrink-0 items-center gap-2 border-b border-fila-sep bg-fondo-input py-1 pr-1 pl-4 md:hidden">
    <span aria-hidden="true" className="min-w-0 flex-1 text-[14px] font-bold text-azul-medio">Descripción de la solicitud</span>
    <DialogClose asChild>
      <button type="button" aria-label="Cerrar" className="size-11 shrink-0 cursor-pointer text-[20px] leading-none font-bold text-azul-gris">✕</button>
    </DialogClose>
  </div>
  ```
  Al abrir, en el móvil, el foco inicial de Radix no puede quedarse en la ✕: tiene que ir al cuadro de texto, como hoy. Si hace falta, `autoFocus` en el
  `textarea`, comprobando que en el escritorio el foco inicial sigue siendo el mismo.
- [ ] **Step 4:** Vitest de `SubFilaAgotado` y de `FormularioReparacion*`.
- [ ] **Step 5: Playwright** `movil-formulario-cerrar.spec.ts` (390×844, `hasTouch`):
  - la ventana de la descripción (batería sin stock en una copia de los datos → «Solicitar pieza» → confirmar → lápiz): la ✕ mide ≥ 44×44, no pisa
    ni el título ni el cuadro de texto, el foco está en el cuadro de texto, y al tocarla se cierra y el formulario sigue abierto;
  - el formulario: con una pieza abierta, tras llevar `formulario-cuerpo` al final (comprobando que `scrollTop` > 0), «Cerrar formulario» sigue en y < 60 y
    mide 44×44.
- [ ] **Step 6:** eslint, `npx tsc -b` y commit: `feat(movil): «Editar descripción de solicitud» con título y ✕ de 44 px`.

---

### Task 4: «Cambiar contraseña» a tamaño de dedo

**Files:**
- Modify: `src/modules/gestion/cuenta/CambiarPasswordDialog.tsx`
- Modify: `src/shared/ui/CampoPassword.tsx`
- Test: `src/modules/gestion/cuenta/CambiarPasswordDialog.test.tsx`, `src/shared/ui/CampoPassword.test.tsx`
- Create: `tests/local/movil-password.spec.ts`

**Interfaces:**
- Consumes: `DialogClose` de `@/shared/ui/dialog` (ya se exporta).

- [ ] **Step 1: pruebas que fallan.**
  - `CambiarPasswordDialog.test.tsx`: hay un botón «Cerrar» con `md:hidden`; al pulsarlo se llama a `onCerrar`; mientras se envía está desactivado; los campos llevan
    `max-md:text-[16px]`; «Cancelar» y «Guardar», `max-md:min-h-11`.
  - `CampoPassword.test.tsx`: el botón del ojo lleva `max-md:size-11`, y la imagen sigue con `size-[18px]`.
- [ ] **Step 2:** pasarlas y ver que fallan.
- [ ] **Step 3: código.**
  - `DialogContent`: añadir `max-md:flex max-md:flex-col`.
  - La barra: `bg-azul-noche px-5 py-4 max-md:sticky max-md:top-0 max-md:z-10 max-md:flex max-md:shrink-0 max-md:items-center max-md:justify-between max-md:py-1.5 max-md:pr-1.5`,
    y detrás del título:
    ```tsx
    <DialogClose asChild>
      <button type="button" aria-label="Cerrar" disabled={cambiar.isPending} className="size-11 shrink-0 cursor-pointer text-[20px] leading-none font-bold text-white disabled:opacity-50 md:hidden">✕</button>
    </DialogClose>
    ```
  - `CLASE_CAMPO`: añadir `max-md:text-[16px]`. Comprobar que tailwind-merge no la quita.
  - «Cancelar» y «Guardar»: añadir `max-md:min-h-11`.
  - `CampoPassword`, el botón del ojo: añadir `max-md:right-0 max-md:flex max-md:size-11 max-md:items-center max-md:justify-center`.
  - Los comentarios de los dos ficheros, al día.
  El foco inicial sigue en «Contraseña actual» (`autoFocus`).
- [ ] **Step 4:** Vitest de los dos ficheros, de `src/app/login` y de `src/app/cuenta`.
- [ ] **Step 5: Playwright** `movil-password.spec.ts` (`hasTouch`), abriendo la ventana desde el menú del usuario:
  - a 390×844: ✕, ojos, «Cancelar» y «Guardar» ≥ 44; los tres campos a 16 px; el foco en «Contraseña actual»; tocar el ojo enseña la contraseña; la ✕ cierra;
  - a 390×320: tras desplazar la ventana al final (comprobando `scrollTop` > 0), la barra sigue en y = 0 y la ✕ en pantalla;
  - nada se sale de lado.
- [ ] **Step 6:** eslint, `npx tsc -b` y commit: `feat(movil): «Cambiar contraseña» con ✕ fija, campos a 16 px y botones a 44 px`.

---

### Task 5: Juntar, versión y documentación (coordinador)

- [ ] Llevar los commits de las tareas 1-4 a `dev_movil_controles`.
- [ ] `package.json` y `package-lock.json` a 1.20.1, y CHANGELOG `## [1.20.1] - Sin publicar — Móvil: desplegables, ✕ y contraseña a tamaño de dedo`.
- [ ] Todas las pruebas `movil-*` de Playwright.
- [ ] Escritorio: 108/108 a 0 px contra `capturas-escritorio/v1.20.0`.
- [ ] Revisión final de la rama entera, push de `dev_movil_controles` y CI en verde.
- [ ] `docs/modulos/web-en-el-movil.md`: fila de la 1.20.1, spec en la lista, fuera los dos huecos resueltos y dentro el del móvil girado.
