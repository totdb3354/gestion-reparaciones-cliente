# Módulo «Usuarios y roles» (Gestión › Usuarios)

Desde la versión **1.3.0** cada persona tiene **varios roles, que se suman**: lo que puede hacer es la suma de lo que da
cada uno. Este documento cuenta el módulo tal como está en la 1.3.0. El porqué de cada decisión está en el spec
`superpowers/specs/2026-12-03-roles-acumulables-design.md`.

Los nombres de este documento son de ejemplo («Técnico 1», «Logística 1»).

## 1. Los roles

| Rol | Qué da | Notas |
|---|---|---|
| **TÉCNICO** | Reparar: «Pendientes», trabajo propio, solicitar piezas | Solo a quien lo tiene se le asigna trabajo (reparaciones, pulidos, glass). Cuenta en carga, capacidad, glass y estadísticas del taller |
| **LOGÍSTICA** | Gestionar: asignar y corregir trabajos, Compras, Proveedores, Teléfonos (stock y pedidos), cambiar el cliente de un teléfono, previsión de compras | — |
| **ADMIN** | Gestión › Usuarios y Logs, parámetros de previsión, ajustar mínimos, carga del histórico de pedidos | **Incluye LOGÍSTICA**; nunca incluye TÉCNICO |

- **Supertécnico** no es un rol: es tener TÉCNICO + LOGÍSTICA.
- Los roles se **suman**: alguien con TÉCNICO + LOGÍSTICA ve y hace lo de los dos.
- **Los administradores no se gestionan desde la aplicación.** No salen en Gestión › Usuarios, el rol ADMIN no se da
  desde ella y sobre un admin no se cambia nada (roles, activo, borrado). Se hace a mano, con el procedimiento del equipo.
  Puede haber varios admins.

### Menú según los roles

| Grupo › pestaña | TÉCNICO | LOGÍSTICA | ADMIN |
|---|:-:|:-:|:-:|
| Reparaciones › Asignaciones (con su contador) | | ✓ | ✓ |
| Reparaciones › Pendientes | ✓ | | |
| Reparaciones › Historial, IMEIs | ✓ | ✓ | ✓ |
| Stock › Stock actual | ✓ | ✓ | ✓ |
| Stock › Compras, Proveedores | | ✓ | ✓ |
| Teléfonos | | ✓ | ✓ |
| Estadísticas, Clientes | ✓ | ✓ | ✓ |
| Gestión › Usuarios, Logs | | | ✓ |

Además, LOGÍSTICA (y por tanto el ADMIN) tiene la **campana** de solicitudes y alertas de stock. En Stock, el menú de una
pieza es la suma: TÉCNICO «Solicitar pieza»; LOGÍSTICA «Pedir», «Editar stock» y «Activar/Desactivar»; ADMIN además
«Ajustar mínimo».

**Pantalla de entrada del taller:** con ADMIN, Historial; si no, con LOGÍSTICA, Asignaciones; si no, con TÉCNICO,
Pendientes.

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
        enum ROL PK "TECNICO, LOGISTICA o ADMIN"
    }
    Tecnico {
        int ID_TEC PK
        varchar NOMBRE
        bool ACTIVO "recibe trabajo"
        bool ES_ESTADISTICA
        bool ES_GLASS
    }
```

- `Usuario_Rol` guarda los roles **marcados**. Que ADMIN incluye LOGÍSTICA lo decide el servidor (`RolesEfectivos`), no la
  tabla.
- `Usuario.NOMBRE` y `Usuario.ACTIVO` son de la persona: puede entrar si `ACTIVO = 1`.
- La ficha `Tecnico` es lo del taller. Invariante: `Tecnico.ACTIVO = 1` si y solo si la persona está activa y tiene TÉCNICO.
  Quitar TÉCNICO desactiva la ficha y conserva su historial.
- `Usuario.ROL` (el rol único de antes) se mantiene al día solo para poder volver a la 1.2.1, con su equivalente (con ADMIN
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
  volver atrás). Un token de la 1.2.1 (solo `rol`) se traduce: nadie tiene que volver a entrar al desplegar.
- Cambiar los roles de alguien sube `VERSION_ROLES`. En su siguiente acción la web lo devuelve al login con «Tus permisos
  han cambiado; vuelve a entrar.».
- La web decide qué enseñar con `tiene(sesion, rol)`; el servidor vuelve a comprobarlo siempre.

## 4. Gestión › Usuarios

Solo ADMIN. Sustituye a la antigua «Técnicos» (`/gestion/tecnicos` lleva aquí).

- **Alta:** Nombre, Nombre de usuario y las casillas **Técnico** y **Logística** (al menos una). El servidor genera una
  contraseña temporal que se enseña una sola vez; quien la recibe la cambia al entrar. Con Técnico se le crea su ficha.
- **Tabla:** Nombre · Usuario · Roles (una etiqueta por rol) · Estado · acciones (Cambiar roles, activar/desactivar,
  eliminar, restablecer contraseña). Sin administradores.
- **Cambiar roles:** las dos casillas y el resumen «Antes → Después». No deja quitar Técnico a quien tiene trabajo sin
  terminar (asignaciones de reparación, glass o pulido abiertas): hay que reasignarlo antes.
- **Eliminar:** solo sin historial (reparaciones, revisiones, envíos…). Con historial se avisa antes y se puede desactivar.

| Ruta (solo ADMIN) | Qué hace |
|---|---|
| `GET /api/usuarios` | Lista sin administradores |
| `POST /api/usuarios` | Alta con roles (422 sin roles o con ADMIN; 409 si el nombre o el usuario ya existen) |
| `PUT /api/usuarios/{idUsu}/roles` | Cambia los roles (409 si es un admin, si da ADMIN o si quita Técnico con trabajo pendiente) |
| `PATCH /api/usuarios/{idUsu}/activar` · `/desactivar` | Activa o desactiva a la persona y su ficha (409 si es un admin) |
| `GET /api/usuarios/{idUsu}/tiene-historial` | Para avisar antes de borrar |
| `DELETE /api/usuarios/{idUsu}` | Borra si no tiene historial (409 si es un admin o tiene historial) |
| `POST /api/usuarios/{idUsu}/password-temporal` | Contraseña temporal |

Todo queda en Logs: `CREAR_USUARIO`, `CAMBIAR_ROLES` (antes y después), `ACTIVAR_USUARIO`, `DESACTIVAR_USUARIO` y
`ELIMINAR_USUARIO`.

## 5. Qué mirar cuando algo falla

| Síntoma | Qué mirar |
|---|---|
| Alguien no ve una pestaña que debería | Sus roles en Gestión › Usuarios. Si se los acaban de cambiar, tiene que volver a entrar (le sale el aviso) |
| A un técnico no se le puede asignar trabajo | Que tenga TÉCNICO y esté activo: solo entonces su ficha está activa y sale en las listas |
| «Tiene N trabajos sin terminar» al quitar Técnico | Reasignar o cerrar sus asignaciones abiertas y volver a intentarlo |
| Hay que dar o quitar ADMIN | Fuera de la aplicación, con el procedimiento del equipo |
| En una asignación no consta quién la hizo | Quien asigna sin ficha de técnico (solo Logística, o el admin) deja vacío ese dato; el registro de actividad sí guarda quién fue |

## 6. Pruebas

- `EquivalenciaAutorizacionTest`: compara todas las `@PreAuthorize` con las de la 1.2.1. Para técnicos y supertécnicos
  nada cambia; el ADMIN gana lo que era solo del supertécnico. Falla también si alguna comprobación nombra a SUPERTECNICO.
- `RolesEfectivosTest`, `JwtAuthFilterEstadoTest`, `EstadoUsuarioServiceTest`: roles efectivos, token nuevo y antiguo,
  versión de los roles.
- `administracion/*Test`: reglas y rutas de Gestión › Usuarios.
- Web: `shared/session/roles.test.ts`, `app/shell/navegacion.test.ts` (menú por combinación de roles),
  `modules/gestion/usuarios/*.test.tsx` y `shared/session/sinSupertecnico.test.ts`.
