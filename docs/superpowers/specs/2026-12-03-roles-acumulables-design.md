# Roles que se suman (1.4.0) — diseño


> **Renumerada el 04/12/2026: 1.3.0 → 1.4.0.** La 1.3.0 (Simulador, «cancelado» en la columna M) y la 1.3.1 (grado ID) las
> publicó otra sesión ese mismo día. La versión a la que se vuelve atrás es la 1.3.1 (o la que esté en producción al desplegar).

| | |
|---|---|
| **Fecha** | 03/12/2026 |
| **Versión** | 1.4.0 (web y servidor) |
| **Estado** | Aprobado en brainstorming. Pendiente de revisión del documento |
| **Contexto** | Fase 0 de la integración de la app externa de marketing y comercial en el ERP (hoja de ruta privada). Resuelve el rol LOGISTICA pendiente y «cambiar el rol de un usuario» |

## 1. Problema

- Cada usuario tiene **un solo rol** (`Usuario.ROL`: `TECNICO`, `SUPERTECNICO` o `ADMIN`).
- No se puede tener a alguien que gestione sin reparar (logística), ni combinar áreas (por ejemplo, logística y comercial).
- Para cambiar el rol de alguien hay que hacerlo con SQL a mano, y el cambio no surte efecto hasta que caduca su token (24 h).
- `SUPERTECNICO` es, en la práctica, la suma de dos cosas:
  - **reparar**: «Pendientes» y recibir trabajo por tener ficha `Tecnico`;
  - **gestionar**: asignar, corregir, Pedidos, stock de teléfonos, compras, proveedores, equivalencias y clientes.

## 2. Decisiones

| # | Decisión |
|---|---|
| D1 | Cada usuario tiene **varios roles, que se suman**: lo que puede hacer es la unión de lo que da cada uno |
| D2 | Roles base: **TECNICO** (repara), **LOGISTICA** (gestiona) y **ADMIN**. `COMERCIAL` llegará con el CRM (fase 1), no en esta versión |
| D3 | **Supertécnico deja de ser un rol**: es tener TECNICO + LOGISTICA. Sin atajo en la pantalla, que sería redundante (04/12) |
| D4 | **Solo quien tiene TECNICO recibe trabajo** (asignaciones, pulidos, glass) y cuenta en carga, capacidad, predicción de glass y estadísticas del taller |
| D5 | **ADMIN incluye LOGISTICA** (y COMERCIAL cuando exista), pero **no TECNICO**. El admin deja de estar en solo lectura en el taller y en compras |
| D6 | El ADMIN asigna los roles desde **Gestión › Usuarios** (sustituye a «Técnicos») |
| D9 | **Los administradores no se gestionan desde la aplicación** (04/12), como hasta ahora, que ni se creaban ni salían en la lista. No aparecen en Gestión › Usuarios, el rol ADMIN no se da desde ella y sobre un admin no se cambia nada (roles, activo, borrado); se hace a mano con el procedimiento documentado. Puede haber varios admins (uno solo no: si falta, nadie podría restablecer contraseñas) |
| D7 | Para los usuarios de hoy, el menú y lo que pueden hacer **no cambian**, salvo el admin (D5) |
| D8 | Una sola versión (1.4.0), con vuelta atrás a la 1.3.1 sin tocar la base de datos |

## 3. Modelo de datos

```mermaid
erDiagram
    Usuario ||--o{ Usuario_Rol : tiene
    Usuario |o--o| Tecnico : "ficha (solo con TECNICO)"
    Usuario {
        int ID_USU PK
        varchar NOMBRE_USUARIO
        varchar NOMBRE "nuevo: nombre visible"
        bool ACTIVO "nuevo: puede entrar"
        int VERSION_ROLES "nuevo"
        enum ROL "antiguo: solo para volver atrás"
        int ID_TEC FK
    }
    Usuario_Rol {
        int ID_USU PK
        enum ROL PK "TECNICO | LOGISTICA | ADMIN"
    }
    Tecnico {
        int ID_TEC PK
        varchar NOMBRE
        bool ACTIVO "recibe trabajo"
        bool ES_ESTADISTICA
        bool ES_GLASS
    }
```

- **`Usuario_Rol (ID_USU, ROL)`:** clave primaria compuesta, con `ON DELETE CASCADE` hacia `Usuario`. Guarda los roles **marcados**, no los efectivos: ADMIN se guarda como ADMIN, sin LOGISTICA.
- **`Usuario.NOMBRE`:** el nombre visible de la persona. Al migrar se copia de `Tecnico.NOMBRE`, o de `NOMBRE_USUARIO` si no tiene ficha.
- **`Usuario.ACTIVO`:** si la persona puede entrar. Al migrar se copia de `Tecnico.ACTIVO`; quien no tiene ficha queda a 1.
- **`Usuario.VERSION_ROLES`** (INT, por defecto 0): sube con cada cambio de roles. Sirve para cerrar las sesiones con roles antiguos (§5.4).
- **`Tecnico`:** se queda con lo del taller. **Invariante:** `Tecnico.ACTIVO = 1` ⇔ `Usuario.ACTIVO = 1` y la persona tiene TECNICO. Así las listas de técnicos asignables, la carga y la glass, que leen `Tecnico.ACTIVO`, no cambian.
- **`Usuario.ROL` (antiguo):** se sigue rellenando con su equivalente para poder volver a la 1.3.1 (§8). Se borra en una 1.3.x posterior.

### 3.1 Migración (`sql/migracion-roles-acumulables.sql`)

1. Crear `Usuario_Rol` y añadir `NOMBRE`, `ACTIVO` y `VERSION_ROLES` a `Usuario`.
2. Copiar `NOMBRE` y `ACTIVO` desde `Tecnico`.
3. Roles:

   | `ROL` antiguo | Roles nuevos |
   |---|---|
   | `TECNICO` | `TECNICO` |
   | `SUPERTECNICO` | `TECNICO`, `LOGISTICA` |
   | `ADMIN` | `ADMIN` |

4. Comprobaciones dentro del propio script:
   - cada usuario tiene al menos un rol;
   - recuento por combinación de roles;
   - **admins con ficha `Tecnico` activa**. Si sale alguno, se decide a mano antes de desplegar (dejarlo solo ADMIN o darle también TECNICO).
5. El script se puede volver a ejecutar sin daño (`IF NOT EXISTS` / `INSERT IGNORE`).

### 3.2 Equivalencia hacia la columna `ROL` antigua

| Roles marcados | `ROL` |
|---|---|
| contiene ADMIN | `ADMIN` |
| TECNICO + LOGISTICA | `SUPERTECNICO` |
| solo LOGISTICA | `SUPERTECNICO` (en la 1.3.1, sin ficha de técnico, no recibe trabajo ni ve «Pendientes») |
| solo TECNICO | `TECNICO` |

## 4. Roles efectivos

- `efectivos(marcados)` = los marcados; si contiene ADMIN, se añade LOGISTICA.
- Es una función pura del servidor (`RolesEfectivos`), la única que sabe que ADMIN incluye LOGISTICA. La web no repite esta regla: recibe los roles efectivos.
- Las autoridades de Spring son `ROLE_<rol>` por cada rol efectivo. Por eso `hasRole` y `hasAnyRole` funcionan sin cambiar de forma.

## 5. Servidor

### 5.1 Comprobaciones de rol

Traducción de las comprobaciones de hoy. Garantiza D7 para técnicos y supertécnicos, y D5 para el admin.

| Hoy | Después | Efecto |
|---|---|---|
| `hasRole('SUPERTECNICO')` | `hasRole('LOGISTICA')` | Igual para el supertécnico; el admin lo gana (D5) |
| `hasAnyRole('SUPERTECNICO','ADMIN')` | `hasRole('LOGISTICA')` | Igual |
| `hasAnyRole('SUPERTECNICO','TECNICO')` | `hasRole('TECNICO')` por defecto | Igual para todos los de hoy |
| `hasAnyRole('TECNICO','SUPERTECNICO','ADMIN')` | `hasAnyRole('TECNICO','LOGISTICA')` | Igual |
| `hasRole('ADMIN')` | sin cambios | Igual |

- **Resultado de la revisión:** de las 7 rutas `SUPERTECNICO`/`TECNICO`, seis son trabajo propio y se quedan en `TECNICO`. `POST /reparaciones/completa` pasa a `hasAnyRole('TECNICO','LOGISTICA')`: con asignación es trabajo propio (se exige TECNICO antes de leer nada); sin asignación es una corrección de gestión (se exige LOGISTICA).
- **Las listas de técnicos** (`TecnicoDAO`) filtran por el rol TECNICO en `Usuario_Rol`. Antes filtraban por `Usuario.ROL`, que dejaba fuera a un ADMIN + TECNICO.
- **Excepción a revisar ruta por ruta:** en las rutas `SUPERTECNICO`/`TECNICO` que no son trabajo propio del técnico (no comprueban la propiedad con `PropiedadAsignacion`), se decide si van con `hasAnyRole('TECNICO','LOGISTICA')`. Lo decisivo es si alguien que solo tiene LOGISTICA necesita esa ruta para gestionar. Cada caso queda anotado en el plan.
- **Comprobaciones dentro del código** (`getRol()`):

  | Dónde | Hoy | Después |
  |---|---|---|
  | `FiltroTecnico.efectivo` | filtro libre para SUPERTECNICO/ADMIN | filtro libre con LOGISTICA |
  | `PropiedadAsignacion.exigirSupertecnico` | — | exige LOGISTICA |
  | `TelefonoController` (cambiar el cliente) | solo SUPERTECNICO | LOGISTICA (el admin lo gana) |
  | `ComponenteController` (previsión y proveedores) | SUPERTECNICO/ADMIN | LOGISTICA |
  | `PoliticaPassword.umbral` | ADMIN | nota mínima 4 si tiene ADMIN entre los marcados |

- **Quien asigna sin ficha de técnico** (solo LOGISTICA, o el admin): las asignaciones guardan quién asignó en `Reparacion.ID_TEC_ASIGNA`, que apunta a `Tecnico` y admite nulos. Para estas personas queda vacío. No se rompe nada, porque el registro de actividad guarda su `ID_USU`. Pasar ese dato a un `ID_USU_ASIGNA` queda como mejora aparte (backlog), fuera de esta versión.
- **`UsuarioPrincipal`** lleva la lista de roles efectivos (`getRoles()`, `tiene(rol)`). `getRol()` desaparece, para que el compilador encuentre todos los usos.

### 5.2 Token

- **Claims nuevos:** `roles` (lista de efectivos) y `vr` (`VERSION_ROLES`).
- **Se mantiene** `rol` con la equivalencia de §3.2, para que un token nuevo valga en la 1.3.1 si hay que volver atrás.
- **Token antiguo** (sin `roles`): se traduce desde `rol` con la tabla de §3.1 y su `vr` cuenta como 0. Nadie tiene que volver a entrar al desplegar.

### 5.3 Inicio de sesión

- `UserDetailsServiceImpl` lee los roles de `Usuario_Rol` y comprueba `Usuario.ACTIVO = 1`. Ya no mira `Tecnico.ACTIVO`.
- `LoginResponse` añade `roles` (efectivos) y `nombre`, y mantiene `rol` (§3.2).

### 5.4 Cambio de roles en caliente

- `EstadoUsuarioService` lee también `Usuario.ACTIVO` y `VERSION_ROLES`, en la misma consulta y con la misma caché.
- Si el `vr` del token no coincide con el de la base de datos, la respuesta es **401** con el texto «Tus permisos han cambiado; vuelve a entrar.». La web lo enseña en la pantalla de entrada.
- Cambiar roles, activar, desactivar y eliminar llaman a `invalidar(idUsu)`, como ya se hace hoy.

### 5.5 API de usuarios (solo ADMIN)

Sustituye a `/api/usuarios/tecnicos/**`, que **sigue funcionando hasta que la web cambie de pantalla** (en la misma versión). Mientras tanto, esas rutas escriben en el modelo nuevo: el alta deja nombre y roles (técnico → TECNICO; supertécnico → TECNICO + LOGISTICA), y activar o desactivar mantienen `Usuario.ACTIVO` junto con `Tecnico.ACTIVO`.

| Ruta | Qué hace | Errores |
|---|---|---|
| `GET /api/usuarios` | Todos salvo los administradores (D9): idUsu, nombre, nombreUsuario, roles marcados, activo, idTec, esGlass, esEstadistica | — |
| `POST /api/usuarios` | Alta: nombre, nombreUsuario y roles. Crea la ficha `Tecnico` si lleva TECNICO. Devuelve la contraseña temporal, como hoy, y admite reintento con clave | 422 si no hay roles, lleva ADMIN, hay roles desconocidos o algún campo no es válido; 409 si el usuario o el nombre ya existen |
| `PUT /api/usuarios/{idUsu}/roles` | Cambia los roles marcados. Sube `VERSION_ROLES`, ajusta la ficha `Tecnico` (crearla o reactivarla al dar TECNICO, desactivarla al quitarlo), rellena `ROL` y anota `CAMBIAR_ROLES` en Logs con el antes y el después | 409 si es un admin, si da ADMIN o si quita TECNICO a quien tiene trabajo pendiente (el mensaje dice cuánto); 422 si no hay roles; 404 si no existe |
| `PATCH /api/usuarios/{idUsu}/activar` y `/desactivar` | `Usuario.ACTIVO` y, si tiene TECNICO, también `Tecnico.ACTIVO` | 409 si es un admin |
| `DELETE /api/usuarios/{idUsu}` | Como hoy: solo si no tiene historial | 409 si es un admin o si tiene historial |
| `POST /api/usuarios/{idUsu}/password-temporal` | Sin cambios | — |
| `PATCH /api/tecnicos/{idTec}/glass` y `excluir-` / `incluir-estadisticas` | Sin cambios (son de la ficha de técnico) | — |

«Trabajo pendiente» son las asignaciones sin completar a su ficha `Tecnico`: reparaciones, pulidos y glass. La consulta exacta se fija en el plan, a partir de la que usa la carga del taller. Hoy desactivar a un técnico no lo comprueba, y esto no cambia: desactivar a alguien no lo impide, solo quitarle TECNICO.

## 6. Web

### 6.1 Sesión

- `Sesion` pasa de `rol` a `roles: string[]`, más `nombre`.
- Una sesión guardada de la 1.3.1 (sin `roles`) se traduce al leerla, con la tabla de §3.1.
- Funciones: `tiene(sesion, rol)`. `esAdmin`, `esSuperTecnico` y `esAdminOSuperTecnico` se quitan, y cada uso se traduce:
  - lo que era «es supertécnico» en gestión → `tiene(LOGISTICA)`;
  - lo de «Pendientes» y trabajo propio → `tiene(TECNICO)`;
  - lo de Gestión → `tiene(ADMIN)`;
  - el **solo lectura del admin** (`soloLectura = esAdmin`) → `!tiene(LOGISTICA)`, que para el admin vale `false`.

### 6.2 Menú

| Grupo › pestaña | TECNICO | LOGISTICA | ADMIN |
|---|:-:|:-:|:-:|
| Reparaciones › Asignaciones (con contador) | | ✓ | ✓ |
| Reparaciones › Pendientes | ✓ | | |
| Reparaciones › Historial, IMEIs | ✓ | ✓ | ✓ |
| Stock › Stock actual | ✓ | ✓ | ✓ |
| Stock › Compras, Proveedores | | ✓ | ✓ |
| Teléfonos | | ✓ | ✓ |
| Estadísticas, Clientes | ✓ | ✓ | ✓ |
| Gestión › Usuarios, Logs | | | ✓ |

El menú es la unión de las columnas de los roles efectivos.

**Pantalla de entrada del taller, la misma que hoy:**
- con ADMIN, Historial;
- si no, con LOGISTICA, Asignaciones;
- si no, con TECNICO, Pendientes.

*(Corregido al implementar: el admin entra hoy en Historial, no en Asignaciones.)*

**Lo que el admin gana a la vista** (D5), además de las acciones de gestión: el contador de Asignaciones y la campana de solicitudes y alertas de stock. Su menú de una pieza en Stock es la suma: Pedir, Editar stock y Activar/Desactivar (de LOGISTICA) más Ajustar mínimo (suyo).

### 6.3 Gestión › Usuarios

`/gestion/usuarios`. `/gestion/tecnicos` redirige allí.

- **Tabla:**
  - sin los administradores (D9), como la lista de Técnicos de hoy;
  - columnas: Nombre · Usuario · Roles (una etiqueta por rol: Técnico, Logística) · Estado;
  - acciones: Cambiar roles, Activar/Desactivar, Restablecer contraseña y Eliminar, con los iconos de hoy;
  - glass y estadísticas no están en esta pantalla, como hoy (viven en Asignaciones).
- **Alta:**
  - Nombre y Usuario, con dos casillas: Técnico y Logística. Sin Admin (D9) y sin atajo Supertécnico (D3).
  - Hace falta al menos un rol.
- **Cambiar roles:**
  - diálogo con las mismas dos casillas y el resumen «Antes → Después»;
  - los 409 del servidor se enseñan con su mensaje.
- **Prototipo:** `specs/assets/2026-12-03-usuarios-roles-prototipo.html`, probado con Playwright y **aprobado el 04/12**.

## 7. Pruebas

1. **Equivalencia de autorización (la prueba clave).**
   - Se guarda una instantánea de las expresiones `@PreAuthorize` de `main` antes del cambio.
   - Una prueba recorre por reflexión todas las rutas y evalúa la expresión antigua con cada rol de hoy y la nueva con sus roles efectivos.
   - Deben dar lo mismo, salvo una **lista cerrada** de rutas que el admin gana (D5), escrita en la propia prueba.
2. **Sin `SUPERTECNICO`:** una prueba falla si queda en alguna anotación o literal del servidor; otra hace lo mismo en `src/` de la web, salvo en la traducción de sesiones antiguas.
3. **Unitarias del servidor:**
   - `RolesEfectivos`;
   - equivalencia hacia `ROL` (§3.2);
   - token nuevo y antiguo;
   - `VERSION_ROLES` → 401 con su mensaje;
   - las reglas del 409 (trabajo pendiente; ADMIN no se da; sobre un admin no se cambia nada) y la lista sin admins;
   - invariante de `Tecnico.ACTIVO`;
   - `PoliticaPassword`;
   - las `Roles*Test` que ya hay, adaptadas.
4. **Web:** menú y pantalla de entrada para cada combinación; traducción de una sesión antigua; la página de Usuarios (alta, cambiar roles, errores).
5. **Contrato OpenAPI** (`OpenApiContractTest`) y arranque (`mvn test`).
6. **Preproducción, de punta a punta:**
   - se crean por API usuarios sintéticos con cada combinación;
   - se recorre con Playwright qué ve y qué puede hacer cada uno;
   - al terminar se borran.

## 8. Despliegue y vuelta atrás

- **Preproducción:** copia de seguridad → script → servidor y web → punta a punta.
- **Producción:** `backup-erp.sh` → script → despliegue.
  - La migración solo añade y el corte es de segundos, así que se puede hacer en horario.
  - Después se comprueba la lista de usuarios con sus roles y una entrada de cada tipo.
- **Vuelta atrás a la 1.3.1:** volver a desplegar sus imágenes. Lee `ROL`, que sigue al día, ignora lo nuevo y acepta los tokens de la 1.4.0 por su `rol`.
  - Único repaso manual: las personas **sin ficha de técnico desactivadas con la 1.4.0**, porque la 1.3.1 las dejaría entrar. El procedimiento trae la consulta que las lista.
- **Más adelante (1.3.x):** borrar `Usuario.ROL` y el claim `rol`.

## 9. Fuera de alcance

- El rol COMERCIAL y el CRM (fase 1).
- Permisos sueltos por acción.
- Cambiar el nombre o el usuario de una persona ya creada.
- El cliente JavaFX (retirado).

## 10. Documentación al cerrar

- `docs/modulos/usuarios-y-roles.md` (nuevo, con Mermaid) y `docs/arquitectura.md` si cambia.
- El mapa privado de autorización por ruta en `Apuntes`.
- MER.
- CHANGELOG y novedades.
- Plan maestro y hoja de ruta.
