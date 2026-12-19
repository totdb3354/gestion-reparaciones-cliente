# Color de la cuenta (sin número)

Fecha: 18/12/2026 · Ramas: `docs_tema_cuenta` en la raíz (worktree `wt/docs-tema-cuenta`); `dev_tema_cuenta` en servidor y
web (sin crear). Número: se reserva en `Apuntes/versiones.md` al programarla (hoy el siguiente libre sería el 1.15.0).
Prototipo aprobado: [`assets/2026-12-18-color-cuenta-prototipo.html`](assets/2026-12-18-color-cuenta-prototipo.html).

## Por qué

Varias personas comparten PC en el taller y todas ven la misma barra azul marino: no se ve de un vistazo con qué cuenta se
está trabajando. Cada persona podrá elegir el **color de su cuenta** entre 6 tonos oscuros y apagados, que no cansan la vista.

| Decisión (Imad, 18/12) | |
|---|---|
| Qué es un «tema» | Solo el color principal (barra, columna, botones, selección). Sin modo oscuro |
| Dónde se guarda | En el servidor, en el usuario: el color sigue a la cuenta en cualquier PC y en el móvil |
| Quién lo elige | Cada usuario, el suyo, desde su menú. Nadie más, tampoco el admin |
| Sin elegir | Azul marino, como hoy |
| Repetidos | Se permiten: dos cuentas pueden tener el mismo color |
| Paleta | Los 6 de abajo (aprobados en el prototipo) |

## Los 6 colores

Todos con la oscuridad del azul de hoy, así que el texto claro de la barra (logo, «FSGR:», «Hola, …», campana) se sigue leyendo
igual sin cambiar nada.

| Id | Nombre en el menú | Base (`azul-noche`) | Hover | Borde de selección | Selección suave | Acción |
|---|---|---|---|---|---|---|
| `azul` | Azul marino | `#001232` | `#0A2040` | `#3D5070` | `#EAF1FF` | `#4A6FA5` |
| `verde` | Verde bosque | `#1E3B2F` | `#28493B` | `#4A6B5A` | `#E8F2EC` | `#3F7A5C` |
| `petroleo` | Petróleo | `#0E3A40` | `#174850` | `#3F6B70` | `#E4F1F2` | `#2F7A82` |
| `granate` | Granate | `#4A1E2A` | `#5A2835` | `#7A4A56` | `#F6EBEE` | `#8E4A5A` |
| `berenjena` | Berenjena | `#33213F` | `#402B4E` | `#5E4A6E` | `#EFE9F5` | `#6E4F8E` |
| `grafito` | Grafito | `#2A2E35` | `#363B43` | `#5A606A` | `#ECEEF1` | `#5A6676` |

La fila `azul` son los valores de hoy: no se escriben en ningún bloque nuevo, son los de `tokens.css` y `globals.css`.

## Qué cambia de color y qué no

Un tema redefine solo estos tokens:

| Token | Dónde se ve |
|---|---|
| `--color-azul-noche` | Barra superior, pestaña activa de la columna, botón principal, borde del secundario, títulos navy |
| `--color-azul-noche-hover` | Hover del botón principal |
| `--color-fila-selected-brd` | Raya de la fila seleccionada |
| `--color-seleccion-suave` | Fondo de la fila seleccionada y hovers suaves |
| `--color-texto-accion` | Enlaces de acción |
| `--primary`, `--accent-foreground` | Lo mismo que `azul-noche` en los componentes de shadcn (`button`, menús) |
| `--ring` | Contorno de foco (= borde de selección) |

**No cambian:** el fondo, el texto (`azul-medio`, `azul-gris`), las tablas, los grises, los colores de **estado** de las filas
(recibido, incidencia, solicitud, urgente, en edición, cancelado…), las pastillas de tipo, la carga de técnicos ni el amarillo de
la campana. El taller sigue leyendo los estados igual con cualquier color.

Los dos colores escritos a mano que se parecen al azul (`COLOR_BARRA_PEDIDO` de `almacen/stock/graficos.ts`, `bg-[#E8EAF0]` de
`PanelFila.tsx`) no son de marca (un gráfico y una etiqueta gris) y se quedan como están.

## Servidor

- **Migración** `sql/migracion-color-cuenta.sql`: `ALTER TABLE Usuario ADD COLUMN COLOR VARCHAR(20) NULL`. `NULL` = no ha
  elegido (azul). Solo añade: el servidor anterior la ignora. Vuelta atrás, con el servidor anterior ya puesto:
  `ALTER TABLE Usuario DROP COLUMN COLOR`. También en `crear_bd.sql` y `schema.md`.
- **Login**: `LoginResponse` lleva un campo más, `color` (texto, `nullable`). Si es `NULL`, va `null`.
- **Cambiar el propio**: `PUT /api/usuarios/yo/color` con cuerpo `{ "color": "verde" }`, para cualquier usuario con sesión.
  - El usuario sale del token (`UsuarioPrincipal`), nunca de la URL ni del cuerpo: nadie puede cambiar el color de otro.
  - `color` tiene que ser uno de los 6 ids → si no, **422** con mensaje. `azul` se guarda como `NULL`.
  - Responde **204**. No escribe en el log de actividad (es una preferencia, no una operación).
  - Con contraseña temporal pendiente se rechaza igual que el resto de la API (no hay excepción para esta ruta).
- La lista de ids válidos vive en una sola clase del servidor (`ColoresCuenta`); la web tiene la suya, y un test de contrato
  de cada lado comprueba los 6 ids.

## Web

- **`shared/tema/colores.ts`**: los 6 `{ id, nombre, base }` en el orden de la tabla (el submenú y los tests los toman de aquí).
- **Tokens**: en `src/shared/styles/colores-cuenta.css` (importado desde `globals.css` después de `tokens.css`), un bloque por color, `:root[data-tema="verde"] { --color-azul-noche: …; … }` con las columnas
  de la tabla. `azul` no tiene bloque.
- **Aplicar**: con sesión, `document.documentElement.dataset.tema = sesion.color`; con `azul`, `null` o un id desconocido,
  se **quita** el atributo. Sin sesión no hay atributo: el login es siempre azul (el color aparece al entrar, porque es el de
  esa cuenta). Sin atributo la página es exactamente la de hoy (lo comprueba la prueba visual de escritorio, abajo).
- **Sesión**: `Sesion` lleva `color?: string | null`, que viene del login. Una sesión guardada por la versión anterior no lo
  trae: sale azul hasta el siguiente login o hasta que elija uno.
- **Otras pestañas**: cambiar el color reescribe la sesión guardada con el mismo token. El oyente de `storage` de
  `SessionProvider`, que hoy con la misma sesión solo atiende a `passwordTemporal`, atiende también a `color`: las otras
  pestañas cambian de color sin recargar. Otro PC con la misma cuenta ya abierta lo verá en su siguiente login.
- **Menú «Hola, …»** (`UserMenu`): entre «Cambiar contraseña» y el separador, **«Color de la cuenta»**, con la muestra del
  actual, y un submenú (`DropdownMenuSub` de Radix) con los 6: círculo de color, nombre y ✓ en el actual
  (`DropdownMenuRadioGroup`, se maneja con el teclado).
- **Elegir uno**: se aplica al momento (sesión guardada + atributo) y se manda el `PUT`. Si falla (y nada cambió entretanto: otro color u otra cuenta), vuelve al color anterior y
  sale el aviso breve «No se ha podido guardar el color. Inténtalo de nuevo.»; si va bien, no hay aviso (el cambio ya se ve).
  Elegir el que ya tiene no hace nada.

**En el móvil:** el menú de usuario ya funciona con el dedo (fase 0). Al tocar «Color de la cuenta» el submenú se abre con
toque (no hace falta hover); Radix lo coloca dentro de la pantalla por colisión. Sin anchos fijos nuevos: el submenú usa el
ancho mínimo del menú, como el resto de `dropdown-menu`.

## Fuera

- Modo oscuro (puede venir después sobre los mismos bloques de tokens).
- Que el admin vea o asigne colores en Gestión › Usuarios.
- Impedir colores repetidos o avisar de ellos.
- Colores a mano fuera de los tokens de marca.

## Pruebas

- **Servidor**: test del controlador (204 y lo guardado; 422 con un id que no existe; `azul` → `NULL`; solo cambia el usuario
  del token; el 401 sin sesión lo cubre `SecurityConfig` (`anyRequest().authenticated()`), sin test propio), test del login con y sin color, y el contrato OpenAPI (`OpenApiContractTest`) regenerado.
- **Web (vitest)**: el submenú pinta los 6 con la ✓ en el actual; elegir aplica `data-tema` y llama al `PUT`; si falla vuelve
  al anterior y avisa; logout quita el atributo; el cambio desde otra pestaña (mismo token) cambia el color sin recargar; una
  sesión antigua sin `color` sale azul.
- **Prueba visual de escritorio** (`tests/local/escritorio-intacto.spec.ts`): 0 píxeles de diferencia a 1280/1366/1920 con la
  cuenta en azul. Además, una captura por color de la barra y la columna para revisar a ojo (no entran en la comparación).
- **Preprod (E2E con datos por API)**: entrar con un usuario de prueba, elegir verde, recargar y entrar en otra pestaña →
  sigue verde; cerrar sesión → login azul; dejar el usuario como estaba (color `NULL`).
