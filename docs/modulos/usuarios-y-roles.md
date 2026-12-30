# Módulo «Usuarios y roles» (Gestión › Usuarios)

Desde la versión **1.4.0** cada persona tiene **varios roles, que se suman**: lo que puede hacer es la suma de lo que da
cada uno. Este documento cuenta el módulo desde la 1.4.0, con lo que añadieron el horario por técnico (1.11.0) y la carga
por puntos (rol RENDIMIENTO, grupo y días que no viene). El porqué de cada decisión está en el spec
`superpowers/specs/2026-12-03-roles-acumulables-design.md`.

Los nombres de este documento son de ejemplo («Técnico 1», «Logística 1»).

## 1. Los roles

| Rol | Qué da | Notas |
|---|---|---|
| **TÉCNICO** | Reparar: «Pendientes», trabajo propio, solicitar piezas y su progreso del día en la cabecera (1.21.0) | Solo a quien lo tiene se le asigna trabajo (reparaciones, pulidos, glass). Cuenta en carga, capacidad, glass y estadísticas del taller |
| **LOGÍSTICA** | Gestionar: asignar y corregir trabajos, Historial e IMEIs (desde la 1.21.0, solo con este rol), Compras, Proveedores, Teléfonos (stock y pedidos), cambiar el cliente de un teléfono, previsión de compras | — |
| **ADMIN** | Gestión › Usuarios y Logs, parámetros de previsión, ajustar mínimos, carga del histórico de pedidos | **Incluye LOGÍSTICA y RENDIMIENTO**; nunca incluye TÉCNICO |
| **RENDIMIENTO** (carga por puntos) | Los puntos del panel de carga y su reloj (la salida del día, 1.20.0), Estadísticas › Rendimiento y, en Gestión › Usuarios, la lista y el reloj ⏱ (horario y días que no viene) | Desde el 22/12/2026 **un técnico puede tener también RENDIMIENTO** y entonces ve los puntos como cualquier RENDIMIENTO, sin perder nada de lo del técnico. Ver [rendimiento-y-carga.md](rendimiento-y-carga.md) |

- **Supertécnico** no es un rol: es tener TÉCNICO + LOGÍSTICA.
- Los roles se **suman**: alguien con TÉCNICO + LOGÍSTICA ve y hace lo de los dos.
- **Los administradores no se gestionan desde la aplicación.** No salen en Gestión › Usuarios, el rol ADMIN no se da
  desde ella y sobre un admin no se cambia nada (roles, activo, borrado). Se hace a mano, con el procedimiento del equipo.
  Puede haber varios admins.

### Menú según los roles

| Grupo › pestaña | TÉCNICO | LOGÍSTICA | RENDIMIENTO | ADMIN |
|---|:-:|:-:|:-:|:-:|
| Reparaciones › Asignaciones (con su contador) | | ✓ | | ✓ |
| Reparaciones › Pendientes | ✓ | | | |
| Reparaciones › Historial, IMEIs | | ✓ | | ✓ |
| Stock › Stock actual | ✓ | ✓ | ✓ | ✓ |
| Stock › Compras, Proveedores | | ✓ | | ✓ |
| Teléfonos | | ✓ | | ✓ |
| Estadísticas › Rendimiento (1.15.0; ver [estadisticas.md](estadisticas.md)) | | | | ✓ |
| Estadísticas › Carga por puntos (ver [rendimiento-y-carga.md](rendimiento-y-carga.md)) | | | ✓ | ✓ |
| Clientes | ✓ | ✓ | ✓ | ✓ |
| Gestión › Usuarios | | | ✓ (solo la lista y ⏱) | ✓ |
| Gestión › Logs | | | | ✓ |

Además, LOGÍSTICA (y por tanto el ADMIN) tiene la **campana** de solicitudes y alertas de stock. En Stock, el menú de una
pieza es la suma: TÉCNICO «Solicitar pieza»; LOGÍSTICA «Pedir», «Editar stock» y «Activar/Desactivar»; ADMIN además
«Ajustar mínimo».

**Historial e IMEIs, solo con LOGÍSTICA** (1.21.0). Sin el rol no salen en el menú; por la dirección sale «No tienes permisos para realizar esta
acción.» y se vuelve a la entrada. Stock de teléfonos ya era solo de LOGISTICA. El servidor responde 403 en
`GET /api/{reparaciones,glass,pulidos}/historial` y en `GET /api/reparaciones/imei/{imei}/ya-reparados`; las demás consultas por IMEI siguen
abiertas al técnico, porque las usa el formulario.

**Pantalla de entrada:**

```mermaid
flowchart TD
  E[Entra en la web] --> A{¿ADMIN?}
  A -->|sí| H[Historial]
  A -->|no| L{¿LOGÍSTICA?}
  L -->|sí| S[Asignaciones]
  L -->|no| T{¿TÉCNICO con ficha?}
  T -->|sí| P[Mis pendientes]
  T -->|no| R{¿RENDIMIENTO?}
  R -->|sí| C[Carga por puntos]
  R -->|no| K[Stock]
```

## 2. Cómo se guardan

```mermaid
erDiagram
    Usuario ||--o{ Usuario_Rol : tiene
    Usuario |o--o| Tecnico : "ficha (solo con TECNICO)"
    Usuario {
        int ID_USU PK
        varchar NOMBRE_USUARIO
        varchar NOMBRE
        bool ACTIVO
        int VERSION_ROLES
        enum ROL "rol único antiguo"
        int ID_TEC FK
    }
    Usuario_Rol {
        int ID_USU PK
        enum ROL PK "TECNICO, LOGISTICA, ADMIN o RENDIMIENTO"
    }
    Tecnico {
        int ID_TEC PK
        varchar NOMBRE
        bool ACTIVO "recibe trabajo"
        bool ES_GLASS
        enum PAPEL_ESTADISTICA "el grupo: TALLER o APOYO"
    }
```

- `Usuario_Rol` guarda los roles **marcados**. Que ADMIN incluye LOGÍSTICA lo decide el servidor (`RolesEfectivos`), no la
  tabla.
- `Usuario.NOMBRE` y `Usuario.ACTIVO` son de la persona: puede entrar si `ACTIVO = 1`.
- La ficha `Tecnico` es lo del taller. Invariante: `Tecnico.ACTIVO = 1` si y solo si la persona está activa y tiene TÉCNICO.
  Quitar TÉCNICO desactiva la ficha y conserva su historial.
- `Usuario.ROL` (el rol único de antes) se mantiene al día solo para poder volver a la 1.3.1, con su equivalente (con ADMIN
  → `ADMIN`; con LOGÍSTICA → `SUPERTECNICO`; si no → `TECNICO`). Se quitará en una 1.3.x.

## 3. Cómo se decide cada petición

```mermaid
sequenceDiagram
    participant W as Web
    participant F as JwtAuthFilter
    participant E as EstadoUsuarioService
    participant C as Controlador (@PreAuthorize)
    W->>F: petición con el token (roles, vr)
    F->>E: ¿activo? ¿versión de sus roles?
    alt desactivado o borrado
        F-->>W: 401
    else la versión no es la del token
        F-->>W: 401 «Tus permisos han cambiado; vuelve a entrar.»
    else todo bien
        F->>C: autoridades ROLE_<rol> de los roles efectivos
        C-->>W: 200, o 403 si su rol no está
    end
```

- El token lleva los roles **efectivos** (`roles`), la versión de los roles (`vr`) y el rol único antiguo (`rol`, para
  volver atrás). Un token de la 1.3.1 (solo `rol`) se traduce: nadie tiene que volver a entrar al desplegar.
- Cambiar los roles de alguien sube `VERSION_ROLES`. En su siguiente acción la web lo devuelve al login con «Tus permisos
  han cambiado; vuelve a entrar.».
- La web decide qué enseñar con `tiene(sesion, rol)`; el servidor vuelve a comprobarlo siempre.

## 4. Gestión › Usuarios

Solo ADMIN (desde la carga por puntos, también RENDIMIENTO, con solo el reloj ⏱: ver más abajo). Sustituye a la antigua «Técnicos» (`/gestion/tecnicos` lleva aquí).

- **Alta:** Nombre, Nombre de usuario y las casillas **Técnico**, **Logística** y **Rendimiento** (al menos una). El servidor genera una
  contraseña temporal que se enseña una sola vez; quien la recibe la cambia al entrar. Con Técnico se le crea su ficha.
- **Tabla:** Nombre · Usuario · Roles (una etiqueta por rol) · Grupo (Taller o Apoyo, solo los técnicos) · Estado · acciones (Cambiar roles, activar/desactivar,
  eliminar, restablecer contraseña). Sin administradores.
- **Cambiar roles:** las tres casillas y el resumen «Antes → Después» (el grupo ya no se cambia aquí, sino en su columna). No deja quitar Técnico a quien tiene trabajo sin
  terminar (asignaciones de reparación, glass o pulido abiertas): hay que reasignarlo antes.
- **Eliminar:** solo sin historial (reparaciones, revisiones, envíos…). Con historial se avisa antes y se puede desactivar.

| Ruta (solo ADMIN, salvo donde se dice) | Qué hace |
|---|---|
| `GET /api/usuarios` | Lista sin administradores (ADMIN o RENDIMIENTO) |
| `POST /api/usuarios` | Alta con roles (422 sin roles o con ADMIN; 409 si el nombre o el usuario ya existen) |
| `PUT /api/usuarios/{idUsu}/roles` | Cambia los roles (409 si es un admin, si da ADMIN o si quita Técnico con trabajo pendiente) |
| `PATCH /api/usuarios/{idUsu}/activar` · `/desactivar` | Activa o desactiva a la persona y su ficha (409 si es un admin) |
| `GET /api/usuarios/{idUsu}/tiene-historial` | Para avisar antes de borrar |
| `DELETE /api/usuarios/{idUsu}` | Borra si no tiene historial (409 si es un admin o tiene historial) |
| `POST /api/usuarios/{idUsu}/password-temporal` | Contraseña temporal |

Todo queda en Logs: `CREAR_USUARIO`, `CAMBIAR_ROLES` (antes y después), `ACTIVAR_USUARIO`, `DESACTIVAR_USUARIO` y
`ELIMINAR_USUARIO`.

**Grupo (1.15.0, un solo equipo desde la carga por puntos).** Una sola columna «Grupo» en la tabla, con un desplegable
**Taller / Apoyo** para el ADMIN (quien tiene RENDIMIENTO ve el texto) en cada usuario con rol Técnico. Decide en qué grupo
cuenta en Estadísticas ([estadisticas.md](estadisticas.md) §3.5) y en la carga por puntos, y sustituye a la antigua casilla de
excluir de estadísticas. `PUT /api/usuarios/{idUsu}/papel-estadistica` (solo ADMIN; 422 con un valor que no sea `TALLER` o
`APOYO` y 422 si la persona no tiene el rol Técnico), con el antes y el después en Logs (`PAPEL_ESTADISTICA`). Con el mismo
valor no hace nada. Sin historial: el cambio vale también para lo ya calculado, y avisa a la foto de las estadísticas y rehace
el mes del rendimiento. A quien se le da el rol Técnico empieza en Taller. Los usuarios que ya no tienen rol Técnico no se
pueden cambiar desde la web.

### Horario de cada técnico (1.11.0)

Hay técnicos con jornada reducida. Cada técnico puede tener **periodos de horario**. Cada periodo vale desde una fecha
(«desde») hasta el día antes del siguiente periodo: el «hasta» no se guarda, se deduce. Un periodo es **«Como el taller»** o
un **horario propio** por días de la semana (entrada y salida). Si un técnico no tiene periodos, o la fecha es anterior al
primero, usa el horario del taller.

- **Horas de un día:** salida − entrada; **si pasan de 6 h se resta media hora** de comida (6 h justas no restan). El taller
  (entrada 8:30) da 9 / 9 / 8 / 8 / 6 / 0 / 0 h, 40 h a la semana.
- **En la tabla:** un botón con un reloj, **solo en técnicos**, abre el diálogo «Horario de …»: arriba el editor de un
  periodo («Desde», «Como el taller» / «Horario propio», los siete días con casilla y horas, las horas de la semana) y
  abajo la lista de periodos con Editar y Borrar. «Horario propio» sale con el del taller día a día, y cada día se cambia
  en su fila. Guardar sobre un «desde» que ya existe lo sustituye. (La 1.11.0 tenía «Copiar el lunes a los demás días»;
  la 1.11.1 lo quitó porque ponía las 18:00 a todos.)
- **Etiqueta bajo el nombre** si **hoy** tiene horario propio: «L–V 8:30–14:30» si todos los días que trabaja son seguidos y
  con la misma franja; si no, «Horario propio · N h».
- **Para qué sirve:** el % del panel de carga de Asignaciones va sobre las horas de hoy de cada técnico, y el reparto
  automático de glass sobre sus horas semanales (ver [taller-asignaciones.md](taller-asignaciones.md)). Las estadísticas
  (1.15.0) sacan de aquí las jornadas y las horas extra de cada uno ([estadisticas.md](estadisticas.md)). Para cambiar solo la
  salida de hoy en el panel, sin tocar el horario: la salida del día, 1.20.0 ([rendimiento-y-carga.md](rendimiento-y-carga.md) §2.8).

```mermaid
flowchart LR
  A[Admin: Gestión › Usuarios] -->|PUT / DELETE periodo| P[(Horario_Periodo<br/>Horario_Dia)]
  P -->|vigentes hoy| E[Estado de la carga]
  E --> C[Panel de carga:<br/>% sobre sus horas de hoy]
  E --> G[Glass automática:<br/>carga × 40 / sus horas semanales]
  P -->|vigente hoy| L[Lista de usuarios:<br/>etiqueta bajo el nombre]
  P -.->|fecha anterior o sin periodos| T[Horario del taller]
```

| Ruta (ADMIN o RENDIMIENTO desde la carga por puntos; antes solo ADMIN) | Qué hace |
|---|---|
| `GET /api/usuarios/{idUsu}/horario` | Periodos, del más nuevo al más viejo, con `desde`, `hasta` (deducido) y sus días |
| `PUT /api/usuarios/{idUsu}/horario/{desde}` | Crea o sustituye el periodo de esa fecha: `{taller: true}` o `{taller: false, dias: [...]}`. 422 con el texto del error; 409 «Solo los técnicos tienen horario.» |
| `DELETE /api/usuarios/{idUsu}/horario/{desde}` | Borra ese periodo (404 «Ese periodo ya no existe.») |

`GET /api/usuarios` trae además `horarioDesde` y `horarioDias` (los dos nulos si hoy usa el del taller o no es técnico).
En Logs: `CAMBIAR_HORARIO` y `BORRAR_HORARIO`. Tablas `Horario_Periodo` (técnico, `DESDE`, `TALLER`; único por técnico y
fecha) y `Horario_Dia` (día 1–7, entrada y salida), en `sql/migracion-horario-tecnico.sql`. Por qué periodos con fecha y no
un horario sin más: [decisiones/2026-12-16-horario-por-periodos.md](../decisiones/2026-12-16-horario-por-periodos.md).

En el móvil: el diálogo ocupa la pantalla entera y la tabla se desplaza de lado para llegar a las acciones.

### Rendimiento, grupo y días que no viene (carga por puntos)

- Casilla **Rendimiento** en el alta y en «Cambiar roles», junto a Técnico y Logística; se pueden marcar los tres a la vez (desde
  el 22/12 Técnico y Rendimiento ya no se excluyen).
- **Grupo (Taller o Apoyo): un solo control**, el desplegable de la columna «Grupo» de la tabla, solo para el ADMIN (decisión
  de Imad, 21/12). «Cambiar roles» vuelve a ser solo roles. El valor es el mismo para las Estadísticas de la 1.15.0 y para la
  carga por puntos: no hay dos grupos. Al cambiarlo se avisa a la foto de las estadísticas y se rehace el mes del rendimiento.
  RENDIMIENTO ve el grupo pero no lo cambia.
- **Vuelta atrás de la carga por puntos y el rol Rendimiento:** **Quien tiene solo RENDIMIENTO se queda sin roles:** la vuelta atrás borra todas las filas `RENDIMIENTO` de `Usuario_Rol` y deja el ENUM con tres valores. Antes de lanzarla, el guion lista quién tiene RENDIMIENTO y con qué otros roles (id, usuario y roles restantes; el resultado se apunta) y se da otro rol o se desactiva, desde la web, a quien lo tenga como único rol; después, a quien lo necesite se le devuelven sus roles a mano.
- **Conversión de los papeles antiguos al desplegar:** la migración pasa REPARACION y CRISTAL → Taller y APOYO, NO_CUENTA y POSVENTA → Apoyo, y Imad corrige a mano a quien haga falta.
- **Quien tiene RENDIMIENTO** (sin ser ADMIN) entra en Gestión › Usuarios: ve la misma tabla, pero en Acciones solo el reloj
  ⏱. `GET /api/usuarios`, las rutas del horario y las de los días que no viene admiten ADMIN y RENDIMIENTO; el resto de
  `/api/usuarios/**` sigue siendo solo ADMIN.
- La ventana del reloj tiene dos hojas: **«⏱ Horario»** (la de arriba, sin cambios) y **«📅 Días que no viene»** (calendario).
  Bajo el nombre, junto a la etiqueta del horario propio (ahora con un tooltip con cada día y el total de la semana), sale
  «No viene hoy» o «No viene 22/12 – 05/01».
- Qué cambian esos días y cómo se quitan solos: [rendimiento-y-carga.md](rendimiento-y-carga.md) §4.

### Color de la cuenta

Cada persona elige el color de su propia cuenta en «Hola, …» › «Color de la cuenta» (azul marino, verde bosque, petróleo,
granate, berenjena o grafito). Sirve para distinguir cuentas en un PC compartido. Cambia solo los tokens de marca (barra,
pestaña activa de la columna, botones, fila seleccionada) y, desde la 1.13.1, el fondo gris de las pantallas
(`fondo-vista`: un gris claro con el matiz de cada color; en azul, el de siempre). Los colores de estado de las filas, las
tablas y los fondos de Gestión, del login y de los diálogos pequeños no cambian. Dos cuentas
pueden tener el mismo color, y nadie elige el de otro (tampoco el admin).

- **Dónde se guarda:** columna `Usuario.COLOR` (`VARCHAR(20)`, nula = azul), en `sql/migracion-color-cuenta.sql`, que va
  **antes** del servidor nuevo. Vuelta atrás, con el servidor anterior ya puesto (quitar la columna antes rompe el login): `ALTER TABLE Usuario DROP COLUMN COLOR`. El servidor valida contra los seis
  ids de `ColoresCuenta`; «azul» se guarda como nulo.
- **Login:** `LoginResponse.color` (nulo si no eligió). La web lo guarda en la sesión y pone `data-tema` en `<html>`; el
  login y la pantalla sin sesión siempre van en azul. Con varias pestañas abiertas el cambio se propaga por el evento
  `storage`, sin recargar y con el mismo token.
- **Cambio:** `PUT /api/usuarios/yo/color` con `{ "color": "granate" }`. Responde 204; 422 «Color no válido.» si no es uno
  de los seis. El usuario sale del token, nunca de la URL ni del cuerpo: solo se puede cambiar el propio. No deja registro
  en Logs.
- **En la web:** el menú aplica el color al instante y guarda; si el guardado falla (y nada cambió entretanto), vuelve al color anterior y avisa «No
  se ha podido guardar el color. Inténtalo de nuevo.». Código: `gestion-reparaciones-web/src/shared/tema/colores.ts` y
  `gestion-reparaciones-web/src/shared/styles/colores-cuenta.css`.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant M as Menú «Hola, …»
    participant S as Sesión (localStorage)
    participant H as html data-tema
    participant API as PUT /api/usuarios/yo/color
    U->>M: elige «Granate»
    M->>S: cambiarColor(granate)
    S->>H: data-tema = granate
    M->>API: { color: granate }
    alt 204
        API-->>M: guardado (Usuario.COLOR)
    else error
        API-->>M: fallo
        M->>S: cambiarColor(anterior)
        M-->>U: aviso «No se ha podido guardar el color…»
    end
```

Por qué en el servidor y por cuenta: [decisiones/2026-12-18-color-de-la-cuenta.md](../decisiones/2026-12-18-color-de-la-cuenta.md).

## 5. Qué mirar cuando algo falla

| Síntoma | Qué mirar |
|---|---|
| Alguien no ve una pestaña que debería | Sus roles en Gestión › Usuarios. Si se los acaban de cambiar, tiene que volver a entrar (le sale el aviso) |
| Un técnico ya no ve Historial ni IMEIs | Es lo esperado desde la 1.21.0. Si tiene que consultarlos, darle LOGÍSTICA (da también lo demás de ese rol) |
| A un técnico no se le puede asignar trabajo | Que tenga TÉCNICO y esté activo: solo entonces su ficha está activa y sale en las listas |
| «Tiene N trabajos sin terminar» al quitar Técnico | Reasignar o cerrar sus asignaciones abiertas y volver a intentarlo |
| Hay que dar o quitar ADMIN | Fuera de la aplicación, con el procedimiento del equipo |
| El % de carga de un técnico parece alto o bajo | Su horario de hoy (etiqueta bajo el nombre y su lista de periodos). Sin etiqueta, va con el del taller |
| Un técnico sale «no trabaja hoy» | Su periodo vigente no marca el día de hoy |
| En una asignación no consta quién la hizo | Quien asigna sin ficha de técnico (solo Logística, o el admin) deja vacío ese dato; el registro de actividad sí guarda quién fue |

## 6. Pruebas

- `EquivalenciaAutorizacionTest`: compara todas las `@PreAuthorize` con las de la 1.3.1. Para técnicos y supertécnicos
  nada cambia; el ADMIN gana lo que era solo del supertécnico. Falla también si alguna comprobación nombra a SUPERTECNICO.
- `RolesEfectivosTest`, `JwtAuthFilterEstadoTest`, `EstadoUsuarioServiceTest`: roles efectivos, token nuevo y antiguo,
  versión de los roles.
- `administracion/*Test`: reglas y rutas de Gestión › Usuarios.
- Web: `shared/session/roles.test.ts`, `app/shell/navegacion.test.ts` (menú por combinación de roles),
  `modules/gestion/usuarios/*.test.tsx` y `shared/session/sinSupertecnico.test.ts`.
