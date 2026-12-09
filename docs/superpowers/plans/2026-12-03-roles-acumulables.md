# Roles que se suman (1.4.0) — plan de implementación


> **Renumerada el 04/12/2026: 1.3.0 → 1.4.0.** La 1.3.0 (Simulador, «cancelado» en la columna M) y la 1.3.1 (grado ID) las
> publicó otra sesión ese mismo día. La versión a la que se vuelve atrás es la 1.3.1 (o la que esté en producción al desplegar).

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que cada usuario tenga varios roles que se suman (TECNICO, LOGISTICA y ADMIN, con ADMIN ⊇ LOGISTICA y Supertécnico como atajo de TECNICO + LOGISTICA), sin que cambie nada para los usuarios de hoy salvo el admin, que pasa a poder editar.

**Architecture:**
- En la base de datos, una tabla `Usuario_Rol` con los roles marcados, y `NOMBRE`, `ACTIVO` y `VERSION_ROLES` en `Usuario`.
- En el servidor, una función pura (`RolesEfectivos`) calcula los roles efectivos. Cada uno se convierte en una autoridad `ROLE_<rol>` de Spring, así que `hasRole`/`hasAnyRole` siguen funcionando.
- El token lleva `roles`, `vr` y el `rol` antiguo (para volver atrás).
- La web recibe los roles efectivos y comprueba con `tiene(sesion, rol)`.

**Tech Stack:** Spring Boot 3 + Spring Security + JdbcTemplate + MariaDB (servidor); React + TypeScript + TanStack Query + Vitest + Playwright (web).

**Spec:** `docs/superpowers/specs/2026-12-03-roles-acumulables-design.md` (raíz).

## Global Constraints

- Versión **1.4.0** en web (`package.json`) y servidor (`pom.xml`). Tres números, nunca cuatro.
- Roles del servidor: exactamente `TECNICO`, `LOGISTICA` y `ADMIN`. **No** se añade `COMERCIAL` en esta versión.
- `ADMIN` ⇒ también `LOGISTICA` en los efectivos. **Nunca** ⇒ `TECNICO`.
- Para técnicos y supertécnicos de hoy no cambia ni un permiso. El admin gana exactamente las rutas que hoy son solo `SUPERTECNICO` (lista cerrada en la prueba de equivalencia).
- Texto del 401 al cambiar los roles: **«Tus permisos han cambiado; vuelve a entrar.»**
- `Usuario.ROL` se sigue escribiendo con la equivalencia: contiene ADMIN → `ADMIN`; TECNICO + LOGISTICA → `SUPERTECNICO`; solo LOGISTICA → `SUPERTECNICO`; solo TECNICO → `TECNICO`.
- Invariante: `Tecnico.ACTIVO = 1` ⇔ `Usuario.ACTIVO = 1` y la persona tiene TECNICO.
- Repositorios públicos: nada de nombres de personas, IPs ni secretos en código, pruebas o `docs/`.
- Commits sin `Co-Authored-By`. **No** se hace merge, push, tag ni despliegue sin el OK del usuario.
- Copias de trabajo:
  - servidor: `C:\Users\dev\Documents\wt\servidor-roles-acumulables`, rama `dev_roles_acumulables`;
  - web: `C:\Users\dev\Documents\wt\web-roles-acumulables`, rama `dev_roles_acumulables`;
  - raíz (docs): `C:\Users\dev\Documents\wt\docs-roles-acumulables`, rama `docs_roles_acumulables`.
- Comandos con la herramienta Bash:
  - Maven: `/c/Users/dev/tools/apache-maven-3.9.16/bin/mvn`;
  - web: `npm` en su copia.
- Las pruebas `@SpringBootTest` existentes apuntan a `jdbc:mariadb://localhost:3306/reparaciones` con `initialization-fail-timeout=-1`. No necesitan la base de datos levantada si mockean los DAO.

## Estado (04/12/2026)

| Tarea | Estado | Commit / nota |
|---|---|---|
| A1–A6 servidor | Hecho | `9a6043d`, `b93b513`, `4e2d6fa`. Equivalencia: el ADMIN gana 94 rutas, nada más cambia |
| A7 API de usuarios | Hecho | `ef7b3ce`…`fd96030`. Cambió respecto a lo escrito abajo: ver «Cambios aprobados» |
| A8 versión del servidor | No aplica | El servidor no lleva el número en ficheros: va en el merge y el tag |
| W1–W2 web | Hecho | `32824c2` y siguiente. El admin entra en Historial, como hoy |
| W3 prototipo | Hecho, **aprobado 04/12** | Raíz `4308006` y siguiente |
| W4 Gestión › Usuarios | Hecho | Web `8eac5bc`; servidor `tiene-historial` |
| W5 401 de roles cambiados | Hecho | Web `acf815c` (motivo «permisos»); servidor `d19178c` (pruebas del filtro) |
| W6 versión 1.4.0 | Hecho | Web `57c1c7d` (package.json y CHANGELOG); el servidor va en el merge y el tag |
| C1 documentación | Hecho | Raíz `0e03f5a` (módulo, índice, arquitectura); servidor `95edde3`, `417996a` (autorización, esquema); privado: tabla generada del código arriba de `Apuntes/servidor-autorizacion-endpoints.md`, MER con `Usuario_Rol` (copia `.bak-roles-1.4.0`), `Apuntes/novedades/NOVEDADES-v1.4.0.md`. Plan maestro y hoja de ruta: se marcan al pasar a producción |
| Extra | Hecho | Servidor `3a610c1`: el código nuevo de usuarios va en el paquete `administracion` (módulo objetivo) |
| D1–D3 | Pendiente | — |

### Cambios aprobados durante la implementación (mandan sobre lo escrito en las tareas)

- **D9 (04/12):** los administradores no se gestionan desde la aplicación. `GET /api/usuarios` no los devuelve;
  `POST` con ADMIN → 422 «El rol de administrador no se da desde la aplicación.»; roles, activar, desactivar o
  eliminar sobre un admin → 409 «Un administrador se gestiona fuera de la aplicación.». Sustituye a las reglas de
  «último admin» y «quitarse admin a uno mismo» (`ReglasRoles`: `validarAlta`, `comprobarCambio(antes, despues,
  pendientes)`, `comprobarQueNoEsAdmin`).
- **D3 (04/12):** sin atajo «Supertécnico» en la pantalla; en la tabla, una etiqueta por rol (Técnico, Logística).
- Las rutas `/api/usuarios/tecnicos/**` siguen vivas y escriben en el modelo nuevo. La web deja de usarlas en W4; **se
  retiran del servidor en la limpieza 1.3.x (D4)**, junto con `Usuario.ROL`: quitarlas arrastra ~40 pruebas y no estorban.
- W4 añade `GET /api/usuarios/{idUsu}/tiene-historial` (servidor), para avisar antes de borrar como hacía la pantalla de
  Técnicos (con historial solo informa; sin él, confirma).

---

## Mapa de ficheros

**Servidor** (`src/main/java/com/reparaciones/servidor/`):

| Fichero | Qué |
|---|---|
| `security/Rol.java` (nuevo) | enum `TECNICO, LOGISTICA, ADMIN` |
| `security/RolesEfectivos.java` (nuevo) | puro: efectivos, desde el rol antiguo, hacia el rol antiguo, desde texto |
| `security/UsuarioPrincipal.java` | lista de roles, `tiene(Rol)`; constructor antiguo traducido; sin `getRol()` |
| `security/JwtUtil.java` | claims `roles`, `vr` y `rol` |
| `security/JwtAuthFilter.java` | lee `roles` o traduce `rol`; autoridades por rol; 401 si `vr` no coincide |
| `security/EstadoUsuarioService.java` | `Usuario.ACTIVO` y `VERSION_ROLES` en la misma consulta |
| `security/UserDetailsServiceImpl.java` | roles de `Usuario_Rol`, `Usuario.ACTIVO` |
| `security/FiltroTecnico.java`, `security/PropiedadAsignacion.java`, `security/PoliticaPassword.java` | comprobaciones por rol |
| `model/LoginResponse.java`, `controller/AuthController.java` | `roles` y `nombre` |
| `controller/*.java` (22) | `@PreAuthorize` traducidas |
| `usuarios/` (nuevo paquete) | `UsuariosController`, `UsuariosDAO`, `ReglasRoles` (puro), DTO |
| `controller/UsuarioController.java` | se quedan solo `password-temporal` y lo de la ficha de técnico; el alta y los listados pasan a `usuarios/` |
| `sql/migracion-roles-acumulables.sql` (nuevo), `sql/crear_bd.sql` | esquema |
| `src/test/resources/autorizacion-1.3.1.txt` (nuevo) | instantánea de las `@PreAuthorize` de `main` |

**Web** (`src/`):

| Fichero | Qué |
|---|---|
| `shared/session/roles.ts` (nuevo) | `Rol`, `tiene`, `rolesDesdeAntiguo` |
| `shared/session/storage.ts`, `shared/session/SessionProvider.tsx` | `roles`, `nombre`; sesión antigua traducida |
| `app/shell/navegacion.ts`, `modules/*/rutas.tsx`, pantallas con `soloLectura` | traducción de las comprobaciones |
| `shared/api/errors.ts` | 401 de permisos cambiados |
| `modules/gestion/usuarios/` (nuevo; sustituye a `tecnicos/`) | página Usuarios |
| `docs/superpowers/specs/assets/2026-12-03-usuarios-roles-prototipo.html` (raíz) | prototipo |

---

## Parte A — Servidor

### Task A1: `Rol` y `RolesEfectivos` (puros)

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/security/Rol.java`
- Create: `src/main/java/com/reparaciones/servidor/security/RolesEfectivos.java`
- Test: `src/test/java/com/reparaciones/servidor/security/RolesEfectivosTest.java`

**Interfaces — Produces:**
- `enum Rol { TECNICO, LOGISTICA, ADMIN }`
- `RolesEfectivos.efectivos(Set<Rol> marcados): Set<Rol>` (EnumSet, inmutable)
- `RolesEfectivos.desdeAntiguo(String rol): Set<Rol>` (marcados; `IllegalArgumentException` si es desconocido)
- `RolesEfectivos.haciaAntiguo(Set<Rol> marcados): String`
- `RolesEfectivos.desdeTextos(Collection<String>): Set<Rol>` (`IllegalArgumentException` si alguno es desconocido)

- [ ] **Step 1: prueba que falla**

```java
package com.reparaciones.servidor.security;

import org.junit.jupiter.api.Test;
import java.util.EnumSet;
import java.util.List;
import java.util.Set;
import static org.junit.jupiter.api.Assertions.*;
import static com.reparaciones.servidor.security.Rol.*;

class RolesEfectivosTest {

    @Test void adminIncluyeLogisticaPeroNoTecnico() {
        assertEquals(EnumSet.of(ADMIN, LOGISTICA), RolesEfectivos.efectivos(Set.of(ADMIN)));
        assertEquals(EnumSet.of(ADMIN, LOGISTICA, TECNICO), RolesEfectivos.efectivos(Set.of(ADMIN, TECNICO)));
    }

    @Test void sinAdminLosEfectivosSonLosMarcados() {
        assertEquals(EnumSet.of(TECNICO), RolesEfectivos.efectivos(Set.of(TECNICO)));
        assertEquals(EnumSet.of(TECNICO, LOGISTICA), RolesEfectivos.efectivos(Set.of(TECNICO, LOGISTICA)));
        assertEquals(EnumSet.of(LOGISTICA), RolesEfectivos.efectivos(Set.of(LOGISTICA)));
    }

    @Test void desdeElRolAntiguo() {
        assertEquals(EnumSet.of(TECNICO), RolesEfectivos.desdeAntiguo("TECNICO"));
        assertEquals(EnumSet.of(TECNICO, LOGISTICA), RolesEfectivos.desdeAntiguo("SUPERTECNICO"));
        assertEquals(EnumSet.of(ADMIN), RolesEfectivos.desdeAntiguo("ADMIN"));
        assertThrows(IllegalArgumentException.class, () -> RolesEfectivos.desdeAntiguo("OTRO"));
        assertThrows(IllegalArgumentException.class, () -> RolesEfectivos.desdeAntiguo(null));
    }

    @Test void haciaElRolAntiguo() {
        assertEquals("ADMIN", RolesEfectivos.haciaAntiguo(Set.of(ADMIN)));
        assertEquals("ADMIN", RolesEfectivos.haciaAntiguo(Set.of(ADMIN, TECNICO)));
        assertEquals("SUPERTECNICO", RolesEfectivos.haciaAntiguo(Set.of(TECNICO, LOGISTICA)));
        assertEquals("SUPERTECNICO", RolesEfectivos.haciaAntiguo(Set.of(LOGISTICA)));
        assertEquals("TECNICO", RolesEfectivos.haciaAntiguo(Set.of(TECNICO)));
        assertThrows(IllegalArgumentException.class, () -> RolesEfectivos.haciaAntiguo(Set.of()));
    }

    @Test void desdeTextos() {
        assertEquals(EnumSet.of(TECNICO, ADMIN), RolesEfectivos.desdeTextos(List.of("ADMIN", "TECNICO")));
        assertThrows(IllegalArgumentException.class, () -> RolesEfectivos.desdeTextos(List.of("SUPERTECNICO")));
    }
}
```

- [ ] **Step 2:** `mvn -q test -Dtest=RolesEfectivosTest` → FALLA al compilar (no existen las clases).

- [ ] **Step 3: implementación**

```java
// Rol.java
package com.reparaciones.servidor.security;

/** Roles que se guardan en Usuario_Rol (spec 2026-12-03 roles que se suman). Se suman: lo que puede hacer alguien es la
 *  unión de lo que da cada uno. TECNICO repara y recibe trabajo; LOGISTICA gestiona; ADMIN administra e incluye LOGISTICA. */
public enum Rol { TECNICO, LOGISTICA, ADMIN }
```

```java
// RolesEfectivos.java
package com.reparaciones.servidor.security;

import java.util.Collection;
import java.util.Collections;
import java.util.EnumSet;
import java.util.Set;

/** Reglas de los roles que se suman. Único sitio que sabe que ADMIN incluye LOGISTICA (y nunca TECNICO) y cómo se
 *  traduce el rol único de antes (columna Usuario.ROL y claim «rol» de los tokens de la 1.3.1). Puro. */
public final class RolesEfectivos {

    private RolesEfectivos() {}

    public static Set<Rol> efectivos(Set<Rol> marcados) {
        EnumSet<Rol> r = marcados.isEmpty() ? EnumSet.noneOf(Rol.class) : EnumSet.copyOf(marcados);
        if (r.contains(Rol.ADMIN)) r.add(Rol.LOGISTICA);
        return Collections.unmodifiableSet(r);
    }

    /** Roles marcados equivalentes al rol único de la 1.3.1. */
    public static Set<Rol> desdeAntiguo(String rol) {
        if (rol == null) throw new IllegalArgumentException("Rol antiguo nulo");
        return switch (rol) {
            case "TECNICO" -> EnumSet.of(Rol.TECNICO);
            case "SUPERTECNICO" -> EnumSet.of(Rol.TECNICO, Rol.LOGISTICA);
            case "ADMIN" -> EnumSet.of(Rol.ADMIN);
            default -> throw new IllegalArgumentException("Rol antiguo desconocido: " + rol);
        };
    }

    /** Valor de la columna Usuario.ROL (y del claim «rol») para poder volver a la 1.3.1. */
    public static String haciaAntiguo(Set<Rol> marcados) {
        if (marcados.isEmpty()) throw new IllegalArgumentException("Sin roles");
        if (marcados.contains(Rol.ADMIN)) return "ADMIN";
        if (marcados.contains(Rol.LOGISTICA)) return "SUPERTECNICO";
        return "TECNICO";
    }

    public static Set<Rol> desdeTextos(Collection<String> textos) {
        EnumSet<Rol> r = EnumSet.noneOf(Rol.class);
        for (String t : textos) {
            try {
                r.add(Rol.valueOf(t));
            } catch (IllegalArgumentException | NullPointerException e) {
                throw new IllegalArgumentException("Rol desconocido: " + t);
            }
        }
        return r;
    }
}
```

- [ ] **Step 4:** `mvn -q test -Dtest=RolesEfectivosTest` → PASA.
- [ ] **Step 5:** commit `feat(roles): Rol y RolesEfectivos (roles que se suman)`.

### Task A2: esquema y migración

**Files:**
- Create: `sql/migracion-roles-acumulables.sql`
- Modify: `sql/crear_bd.sql` (tabla `Usuario` y nueva `Usuario_Rol`, tras `Usuario`)

- [ ] **Step 1:** escribir `sql/migracion-roles-acumulables.sql`. Se puede volver a ejecutar:

```sql
-- 1.4.0 Roles que se suman (spec 2026-12-03). Solo añade: la 1.3.1 sigue funcionando sobre esta base (lee Usuario.ROL).
-- Antes: backup. Ejecutar entero; se puede volver a ejecutar.

ALTER TABLE Usuario
    ADD COLUMN IF NOT EXISTS NOMBRE        VARCHAR(100) NULL AFTER NOMBRE_USUARIO,
    ADD COLUMN IF NOT EXISTS ACTIVO        TINYINT(1)   NOT NULL DEFAULT 1 AFTER NOMBRE,
    ADD COLUMN IF NOT EXISTS VERSION_ROLES INT          NOT NULL DEFAULT 0 AFTER ACTIVO;

CREATE TABLE IF NOT EXISTS Usuario_Rol (
    ID_USU INT NOT NULL,
    ROL    ENUM('TECNICO','LOGISTICA','ADMIN') NOT NULL,
    PRIMARY KEY (ID_USU, ROL),
    CONSTRAINT fk_usuario_rol_usuario FOREIGN KEY (ID_USU) REFERENCES Usuario (ID_USU) ON DELETE CASCADE
);

-- Nombre y estado de la persona, desde su ficha de técnico (sin ficha: el nombre de usuario y activo).
UPDATE Usuario u LEFT JOIN Tecnico t ON u.ID_TEC = t.ID_TEC
   SET u.NOMBRE = COALESCE(u.NOMBRE, t.NOMBRE, u.NOMBRE_USUARIO),
       u.ACTIVO = CASE WHEN t.ID_TEC IS NULL THEN u.ACTIVO ELSE t.ACTIVO END
 WHERE u.NOMBRE IS NULL;

ALTER TABLE Usuario MODIFY COLUMN NOMBRE VARCHAR(100) NOT NULL;

INSERT IGNORE INTO Usuario_Rol (ID_USU, ROL) SELECT ID_USU, 'TECNICO'   FROM Usuario WHERE ROL IN ('TECNICO','SUPERTECNICO');
INSERT IGNORE INTO Usuario_Rol (ID_USU, ROL) SELECT ID_USU, 'LOGISTICA' FROM Usuario WHERE ROL = 'SUPERTECNICO';
INSERT IGNORE INTO Usuario_Rol (ID_USU, ROL) SELECT ID_USU, 'ADMIN'     FROM Usuario WHERE ROL = 'ADMIN';

-- Comprobaciones
-- (a) Nadie sin rol: debe dar 0.
SELECT COUNT(*) AS usuarios_sin_rol FROM Usuario u WHERE NOT EXISTS (SELECT 1 FROM Usuario_Rol r WHERE r.ID_USU = u.ID_USU);
-- (b) Recuento por rol antiguo y combinación nueva: TECNICO→TECNICO, SUPERTECNICO→LOGISTICA,TECNICO, ADMIN→ADMIN.
SELECT u.ROL AS rol_antiguo, GROUP_CONCAT(r.ROL ORDER BY r.ROL) AS roles_nuevos, COUNT(DISTINCT u.ID_USU) AS usuarios
  FROM Usuario u JOIN Usuario_Rol r ON r.ID_USU = u.ID_USU GROUP BY u.ID_USU, u.ROL;
-- (c) Admins con ficha de técnico ACTIVA: si sale alguno, decidir a mano antes de desplegar (spec §3.1).
SELECT u.ID_USU, u.NOMBRE_USUARIO FROM Usuario u JOIN Tecnico t ON t.ID_TEC = u.ID_TEC WHERE u.ROL = 'ADMIN' AND t.ACTIVO = 1;
```

- [ ] **Step 2:** en `sql/crear_bd.sql`, dejar `Usuario` con `NOMBRE VARCHAR(100) NOT NULL`, `ACTIVO TINYINT(1) NOT NULL DEFAULT 1` y `VERSION_ROLES INT NOT NULL DEFAULT 0` tras `NOMBRE_USUARIO` (se mantiene `ROL`), y añadir `CREATE TABLE Usuario_Rol` como arriba, justo después de `Usuario`. Si `crear_bd.sql` inserta usuarios de partida, añadir también su `Usuario_Rol` y su `NOMBRE`.
- [ ] **Step 3:** si hay una MariaDB local, probar el script dos veces sobre una base de prueba con un usuario de cada rol antiguo; las comprobaciones (a) y (b) deben dar lo esperado. Si no hay base local, se prueba en preproducción (Task D2).
- [ ] **Step 4:** commit `feat(roles): esquema y migración de los roles que se suman`.

### Task A3: `UsuarioPrincipal`, token y filtro

**Files:**
- Modify: `security/UsuarioPrincipal.java`, `security/JwtUtil.java`, `security/JwtAuthFilter.java`
- Test: `src/test/java/com/reparaciones/servidor/security/JwtRolesTest.java` (nuevo), y adaptar `JwtAuthFilterTest`

**Interfaces — Consumes:** A1. **Produces:**
- `new UsuarioPrincipal(int idUsu, String nombreUsuario, String password, Set<Rol> marcados, Integer idTec, int versionRoles)`
- `new UsuarioPrincipal(int idUsu, String nombreUsuario, String password, String rolAntiguo, Integer idTec)`: traduce con `desdeAntiguo`, con versión 0. Lo usan las ~300 pruebas que ya existen, que así siguen valiendo como pruebas de equivalencia.
- `getMarcados(): Set<Rol>`, `getRoles(): Set<Rol>` (efectivos), `tiene(Rol): boolean`, `getVersionRoles(): int`, `getRolAntiguo(): String` (solo para el claim y el login).
- `getAuthorities()` = `ROLE_<r>` por cada efectivo.
- Se **quita** `getRol()`. Los usos que lo pidan dejarán de compilar a propósito; se arreglan en A4 y A5.
- Constante `JwtAuthFilter.MSG_ROLES_CAMBIADOS = "Tus permisos han cambiado; vuelve a entrar."`.

- [ ] **Step 1: prueba que falla** (`JwtRolesTest`, unitaria, con `new JwtUtil("secreto-solo-para-tests-de-32-caracteres-o-mas", 86400000)`):
  - un token generado con marcados `{ADMIN}` lleva `roles=["ADMIN","LOGISTICA"]` (orden del enum), `rol="ADMIN"` y `vr=0`;
  - con `{TECNICO, LOGISTICA}` lleva `rol="SUPERTECNICO"`;
  - `new UsuarioPrincipal(1,"x","","SUPERTECNICO",3).getAuthorities()` = `{ROLE_TECNICO, ROLE_LOGISTICA}`;
  - con `"ADMIN"` = `{ROLE_ADMIN, ROLE_LOGISTICA}`.
- [ ] **Step 2:** ejecutar → FALLA.
- [ ] **Step 3: implementar.**
  - `UsuarioPrincipal` guarda `marcados` (EnumSet), `efectivos = RolesEfectivos.efectivos(marcados)` y `versionRoles`.
  - `JwtUtil.generateToken`: `.claim("roles", efectivos como List<String>)`, `.claim("vr", versionRoles)` y `.claim("rol", RolesEfectivos.haciaAntiguo(marcados))`.
  - `JwtAuthFilter.doFilterInternal`:
    - leer `List<?> roles = claims.get("roles", List.class)`;
    - si es null, traducir desde `rol` con `desdeAntiguo`; si `rol` tampoco es válido, 401 como hoy;
    - si viene, quitar `LOGISTICA` cuando también venga `ADMIN`, para reconstruir los marcados (los efectivos se recalculan igual), y pasar los textos por `desdeTextos`; si alguno es desconocido, 401;
    - `vr = claims.get("vr", Integer.class)`, y 0 si es null;
    - construir el principal y las autoridades desde `principal.getAuthorities()`.
- [ ] **Step 4:** `mvn -q test -Dtest='JwtRolesTest,JwtAuthFilterTest'` → PASA. `mvn -q compile` fallará por `getRol()` en otros ficheros: es lo esperado. Se arregla en A4 y A5 antes del commit siguiente, así que este task se commitea junto con A4 si no compila solo.
- [ ] **Step 5:** commit `feat(roles): el token y el principal llevan la lista de roles`.

### Task A4: inicio de sesión, estado del usuario y cambio de roles en caliente

**Files:**
- Modify: `security/UserDetailsServiceImpl.java`, `security/EstadoUsuarioService.java`, `security/JwtAuthFilter.java`, `model/LoginResponse.java`, `controller/AuthController.java`
- Test: `EstadoUsuarioServiceTest`, `JwtAuthFilterEstadoTest` (añadir casos) y la prueba del login que ya exista (`AuthController*Test`)

**Produces:**
- `LoginResponse(int idUsu, String nombreUsuario, String nombre, String rol, List<String> roles, Integer idTec, String token, boolean passwordTemporal)`.
- `EstadoUsuarioService.versionRoles(int idUsu): int` (−1 si no se pudo consultar).

- [ ] **Step 1: pruebas que fallan.**
  - `EstadoUsuarioServiceTest`: con `Usuario.ACTIVO = 0` no está operativo; `versionRoles` devuelve la columna y lo cachea junto con lo demás; si la consulta falla, devuelve −1 y `operativo = true`.
  - `JwtAuthFilterEstadoTest`: un token con `vr=0` y la base con versión 1 da 401 con `MSG_ROLES_CAMBIADOS`; con versión −1 (fallo de la base de datos) deja pasar.
- [ ] **Step 2:** ejecutar → FALLA.
- [ ] **Step 3: implementar.**
  - `EstadoUsuarioService.SQL`:
    ```sql
    SELECT u.PASSWORD_TEMPORAL, u.VERSION_ROLES FROM Usuario u WHERE u.ID_USU = ? AND u.ACTIVO = 1
    ```
    La `Entrada` añade `int versionRoles`.
  - Actualizar el Javadoc de la clase: el rol sí se vuelve a comprobar, por su versión.
  - `JwtAuthFilter`: tras `estaOperativo`, `int v = estadoUsuario.versionRoles(idUsu); if (v >= 0 && v != vrDelToken) → response.sendError(401, MSG_ROLES_CAMBIADOS)`.
  - `UserDetailsServiceImpl`:
    ```sql
    SELECT u.ID_USU, u.NOMBRE_USUARIO, u.PASSWORD, u.ID_TEC, u.VERSION_ROLES,
           (SELECT GROUP_CONCAT(r.ROL) FROM Usuario_Rol r WHERE r.ID_USU = u.ID_USU) AS ROLES
      FROM Usuario u WHERE u.NOMBRE_USUARIO = ? AND u.ACTIVO = 1
    ```
    Los marcados salen con `desdeTextos(split(","))`; si `ROLES` es null, `UsernameNotFoundException`.
  - `AuthController`: devolver `roles` (efectivos como texto, en el orden del enum), `nombre` (de `Usuario.NOMBRE`, con un método `usuarioDao.getNombre(idUsu)`) y `rol = principal.getRolAntiguo()`. Sustituir los otros dos usos de `getRol()` (líneas ~111 y ~138: registro de actividad y política de contraseñas) por `getRolAntiguo()` en el texto del registro, y por `principal.tiene(Rol.ADMIN)` en la política (ver A5).
- [ ] **Step 4:** `mvn -q test -Dtest='EstadoUsuarioService*,JwtAuthFilter*,AuthController*'` → PASA.
- [ ] **Step 5:** commit `feat(roles): login con roles, usuario activo propio y 401 si cambian los roles`.

### Task A5: instantánea y prueba de equivalencia de autorización

**Files:**
- Create: `src/test/resources/autorizacion-1.3.1.txt`
- Create: `src/test/java/com/reparaciones/servidor/security/EquivalenciaAutorizacionTest.java`

- [ ] **Step 1: generar la instantánea desde el código de `main` (1.3.1),** antes de tocar ninguna `@PreAuthorize`. Un fichero con una línea por método de controlador anotado, `Clase#metodo(TiposParametros)<TAB>expresión`, ordenado. Se genera con una prueba temporal, que no se commitea, ejecutada con `mvn -q test -Dtest=GenerarInstantanea`. Esa prueba:
  - recorre con `ClassPathScanningCandidateComponentProvider` los `@RestController` de `com.reparaciones.servidor`;
  - lee la `@PreAuthorize` del método o, si no la tiene, la de la clase;
  - escribe el fichero.
  
  Comprobar a mano que tiene ~150 líneas y que aparecen `hasRole('SUPERTECNICO')` y `hasAnyRole(...)`.
- [ ] **Step 2: escribir `EquivalenciaAutorizacionTest`.**
  - Para cada línea de la instantánea, busca el método actual con la misma firma (si falta, falla con su nombre).
  - Evalúa con `SpelExpressionParser` las dos expresiones sobre una raíz con `hasRole(String)` y `hasAnyRole(String...)`, que mira un `Set<String>` de autoridades.
  - Casos:
    - expresión **antigua** con `{OLD}` para OLD ∈ {TECNICO, SUPERTECNICO, ADMIN};
    - expresión **nueva** con los efectivos de `desdeAntiguo(OLD)`.
  - Regla:
    - TECNICO y SUPERTECNICO: tienen que dar lo mismo;
    - ADMIN: lo mismo, o `antigua=false, nueva=true` **solo** si la antigua daba true para SUPERTECNICO (es lo que gana el admin por D5).
  - Cualquier otra diferencia falla y lista los métodos.
  - Además, una prueba falla si alguna expresión actual contiene `SUPERTECNICO`.
- [ ] **Step 3:** ejecutar → falla por las `SUPERTECNICO` que aún quedan (se traducen en A6).
- [ ] **Step 4:** commit `test(roles): instantánea de la autorización de la 1.3.1 y prueba de equivalencia`.

### Task A6: traducir las comprobaciones de rol

**Files:** las 22 clases de `controller/` con `SUPERTECNICO`, más `security/FiltroTecnico.java`, `security/PropiedadAsignacion.java`, `security/PoliticaPassword.java`, `controller/TelefonoController.java:71`, `controller/ComponenteController.java:47` y las pruebas que asuman que el admin recibe 403 en rutas de supertécnico.

- [ ] **Step 1: traducción mecánica** (por fichero, revisando cada sustitución):

  | Antes | Después |
  |---|---|
  | `hasRole('SUPERTECNICO')` | `hasRole('LOGISTICA')` |
  | `hasAnyRole('SUPERTECNICO', 'ADMIN')` / `hasAnyRole('SUPERTECNICO','ADMIN')` | `hasRole('LOGISTICA')` |
  | `hasAnyRole('SUPERTECNICO','TECNICO')` / `hasAnyRole('TECNICO','SUPERTECNICO')` | `hasRole('TECNICO')` |
  | `hasAnyRole('TECNICO', 'SUPERTECNICO', 'ADMIN')` | `hasAnyRole('TECNICO','LOGISTICA')` |

- [ ] **Step 2: revisar las 7 rutas `TECNICO`** que antes eran `SUPERTECNICO`/`TECNICO` (en `ReparacionController`: `POST /asignaciones`, `DELETE /imei/{imei}/incidencia-activa`, `POST /{idAsignacion}/agotar-componente`, `DELETE /{idRep}` y los tres de `/{idRep}/borrador`; y la otra de su tipo que salga con grep). Para cada una, mirar si el método usa `PropiedadAsignacion` o `getIdTec()` como dueño (trabajo propio → se queda `TECNICO`) o si la usa la gestión (→ `hasAnyRole('TECNICO','LOGISTICA')`, y en ese caso añadirla a la lista cerrada de diferencias permitidas en `EquivalenciaAutorizacionTest`, con un comentario). Dejar la decisión de cada una en el mensaje de commit.
- [ ] **Step 3: comprobaciones dentro del código.**
  - `FiltroTecnico.efectivo`: `if (principal.tiene(Rol.LOGISTICA)) return tecnico;` (el resto igual; actualizar el Javadoc).
  - `PropiedadAsignacion.exigirSupertecnico` → renombrar a `exigirLogistica` (y sus llamadas) con `principal.tiene(Rol.LOGISTICA)`. El mensaje `MSG_SOLO_SUPERTECNICO` pasa a decir «Solo logística puede hacer esto».
  - `TelefonoController:71`: `!principal.tiene(Rol.LOGISTICA)`, con el mensaje «Solo logística puede cambiar el cliente».
  - `ComponenteController:47`: `principal.tiene(Rol.LOGISTICA)`.
  - `PoliticaPassword.umbral(String rol)`: cambiar la firma a `umbral(boolean esAdmin)`. Los llamantes pasan `principal.tiene(Rol.ADMIN)`; en el alta de usuarios, si los roles nuevos contienen ADMIN. Adaptar `PoliticaPasswordTest`.
- [ ] **Step 4: prueba «sin SUPERTECNICO»** (dentro de `EquivalenciaAutorizacionTest`): recorre `src/main/java` y falla si encuentra el literal `"SUPERTECNICO"` fuera de `RolesEfectivos.java`.
- [ ] **Step 5:** `mvn -q test` completo. Las pruebas `Roles*Test` y de controladores que esperaban **403 para el admin** en rutas de supertécnico ahora ven 2xx: actualizar **solo esas** aserciones (comentario: «1.4.0: ADMIN incluye LOGISTICA»). Si una prueba de técnico o supertécnico cambia de resultado, es un fallo de traducción: arreglar la anotación, no la prueba.
- [ ] **Step 6:** `mvn -q test` → todo en verde, también `OpenApiContractTest` y la equivalencia.
- [ ] **Step 7:** commit `feat(roles): comprobaciones de rol con TECNICO y LOGISTICA; el admin gana lo de logística`.

### Task A7: API de usuarios

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/usuarios/ReglasRoles.java` (puro), `UsuariosDAO.java`, `UsuariosController.java`, `UsuarioVista.java` (record), `AltaUsuarioRequest.java`, `CambiarRolesRequest.java`
- Modify: `controller/UsuarioController.java` (quitar el alta, el listado y activar/desactivar/eliminar por `idTec`; se quedan `password-temporal`, estadísticas y `tiene-reparaciones` si la web lo usa), `dao/UsuarioDAO.java`, `ValidacionUsuarios`
- Test: `usuarios/ReglasRolesTest.java`, `usuarios/UsuariosControllerTest.java` (MockMvc + DAO mockeado, mismo patrón que `RolesPedidosTest`)

**Interfaces — Produces** (lo usa la web en W4):
- `GET /api/usuarios` → `UsuarioVista[]`: `{ idUsu, nombre, nombreUsuario, roles: string[] (marcados), activo, idTec|null, esGlass|null, esEstadistica|null }`, ordenado por nombre.
- `POST /api/usuarios` `{ nombre, nombreUsuario, roles: string[] }` → 201 `ValorTexto` (contraseña temporal), con la cabecera de idempotencia como el alta de hoy; 422 / 409.
- `PUT /api/usuarios/{idUsu}/roles` `{ roles: string[] }` → 204; 404 / 409 / 422.
- `PATCH /api/usuarios/{idUsu}/activar` y `/desactivar` → 204; 404 / 409.
- `DELETE /api/usuarios/{idUsu}` → 204; 404 / 409.
- Todas con `@PreAuthorize("hasRole('ADMIN')")`.

- [ ] **Step 1: `ReglasRoles` y su prueba** (pura):
  - `validar(Set<Rol> nuevos)`: vacío → 422 «Elige al menos un rol.».
  - `comprobarCambio(int idUsuObjetivo, int idUsuQuienCambia, Set<Rol> antes, Set<Rol> despues, int pendientesTecnico, int adminsActivosDistintosDelObjetivo)`, que devuelve un mensaje de 409 o null:
    - quita TECNICO y `pendientesTecnico > 0` → «Tiene N trabajos sin terminar: reasígnalos antes de quitarle Técnico.»;
    - quita ADMIN siendo uno mismo → «No puedes quitarte el rol de administrador a ti mismo.»;
    - quita ADMIN y `adminsActivosDistintosDelObjetivo == 0` → «Tiene que quedar al menos un administrador activo.».
  - `comprobarDesactivar(...)`: uno mismo → «No puedes desactivar tu propia cuenta.»; último admin activo → el mismo mensaje del último admin.
  
  Una prueba por regla, con un caso que pasa y otro que falla.
- [ ] **Step 2: `UsuariosDAO`** (JdbcTemplate). Métodos:
  - `listar()`;
  - `alta(nombre, nombreUsuario, hash, Set<Rol>)`, en una transacción: `INSERT Usuario (NOMBRE_USUARIO, NOMBRE, PASSWORD, ROL, PASSWORD_TEMPORAL, ACTIVO, VERSION_ROLES)` con `ROL = haciaAntiguo`, los `Usuario_Rol` y, si tiene TECNICO, `INSERT Tecnico (NOMBRE, ACTIVO=1)` y `UPDATE Usuario SET ID_TEC`;
  - `marcados(idUsu)`;
  - `cambiarRoles(idUsu, Set<Rol>)`, en una transacción:
    - borrar e insertar `Usuario_Rol`;
    - `UPDATE Usuario SET ROL = ?, VERSION_ROLES = VERSION_ROLES + 1`;
    - ficha `Tecnico`: al dar TECNICO, si no tiene ficha se crea con `Usuario.NOMBRE` y se enlaza, y si la tiene se pone `ACTIVO = Usuario.ACTIVO`; al quitarlo, `Tecnico.ACTIVO = 0`;
  - `activar(idUsu, boolean)`: `Usuario.ACTIVO` y, si tiene TECNICO, `Tecnico.ACTIVO`;
  - `adminsActivosSalvo(idUsu)`;
  - `pendientesDe(idUsu)`: `ReparacionDAO.contarPendientes(idTec)`, sumando rep + glass + pul; 0 sin ficha;
  - `tieneHistorial(idUsu)`: reutilizar `UsuarioDAO.tieneReferencias(idTec)` si tiene ficha, más las referencias por `ID_USU` que ya comprueba;
  - `eliminar(idUsu)`;
  - `existeNombre(nombre)`, `existeNombreUsuario(...)`.
- [ ] **Step 3: `UsuariosController`** con las rutas de arriba:
  - Cada escritura: `estadoUsuario.invalidar(idUsu)` después de escribir, y `logDao.insertar` con `CREAR_USUARIO` (`ROLES: [..]`), `CAMBIAR_ROLES` (`ID_USU: n, ANTES: [..], DESPUES: [..]`), `ACTIVAR_USUARIO` / `DESACTIVAR_USUARIO` y `ELIMINAR_USUARIO`.
  - El alta reutiliza `ValidacionUsuarios` (nombres), `PasswordTemporal` y `RegistroIdempotencia`, igual que el alta de hoy.
  - Mensajes de error en `{message}`, como el resto.
- [ ] **Step 4: `UsuariosControllerTest`:**
  - técnico y logística reciben 403 en todas las rutas;
  - el admin lista;
  - el alta con `[]` da 422;
  - el alta con `["SUPERTECNICO"]` da 422;
  - el cambio que quita TECNICO con pendientes da 409 con el mensaje;
  - quitarse ADMIN uno mismo da 409;
  - un cambio correcto da 204 y llama a `invalidar` y a `logDao.insertar("CAMBIAR_ROLES", ...)`.
- [ ] **Step 5:** `mvn -q test` → todo en verde (`OpenApiContractTest` cubre las rutas nuevas; si compara con un fichero guardado, regenerarlo como indique esa prueba).
- [ ] **Step 6:** commit `feat(usuarios): API de usuarios con roles que se suman`.

### Task A8: versión del servidor

- [ ] `pom.xml` `<version>1.4.0</version>` (y donde el servidor exponga su versión, si lo hace). `mvn -q test` en verde. Commit `chore: versión 1.4.0 del servidor`.

---

## Parte B — Web

### Task W1: sesión con roles

**Files:**
- Create: `src/shared/session/roles.ts`, `src/shared/session/roles.test.ts`
- Modify: `src/shared/session/storage.ts`, `src/shared/session/SessionProvider.tsx`, `src/shared/api/client.ts` (tipo `LoginResponse`, si se define a mano) y `src/shared/api/schema.d.ts` (regenerar con `npm run api:types` contra un servidor local de A7, o editar a mano los tipos de `LoginResponse` y `/api/usuarios` si no hay servidor)

**Produces:**
```ts
export type Rol = 'TECNICO' | 'LOGISTICA' | 'ADMIN'
export function tiene(sesion: { roles: readonly string[] } | null, rol: Rol): boolean
export function rolesDesdeAntiguo(rol: string): Rol[]   // TECNICO→[TECNICO]; SUPERTECNICO→[TECNICO,LOGISTICA]; ADMIN→[ADMIN,LOGISTICA]; otro→[]
```
`Sesion` añade `roles: string[]` y `nombre: string`, y se queda `rol` (lo manda el servidor; la web ya no lo usa para decidir).

- [ ] **Step 1: pruebas que fallan** (`roles.test.ts` y `storage.test.ts`):
  - `tiene` (null → false);
  - `rolesDesdeAntiguo`;
  - `leerSesion` de una sesión guardada sin `roles` (1.3.1) → `roles` traducidos y `nombre = nombreUsuario`;
  - una sesión con `roles` se conserva tal cual.
- [ ] **Step 2:** `npx vitest run src/shared/session` → FALLA.
- [ ] **Step 3: implementar.**
  - `leerSesion` acepta la sesión si trae `roles` (array de texto) **o** `rol` (texto).
  - `esLoginResponse` sigue exigiendo `rol`; `roles` es opcional, y si falta se traduce.
  - El login guarda `roles` y `nombre`.
  - Se **quitan** `esAdmin`, `esSuperTecnico` y `esAdminOSuperTecnico`. `npm run typecheck` listará cada uso; se arreglan en W2.
- [ ] **Step 4:** pruebas de la sesión en verde.
- [ ] **Step 5:** commit `feat(sesion): la sesión lleva la lista de roles`.

### Task W2: traducir las comprobaciones de la web

**Files:** todos los que salgan de `npm run typecheck` tras W1 (37 ficheros, unos 117 usos). Sobre todo:
- `app/shell/navegacion.ts`;
- `modules/taller/rutas.tsx`, `modules/almacen/rutas.tsx`, `modules/telefonos/rutas.tsx`, `modules/gestion/rutas.tsx`;
- la entrada por rol tras el login;
- las pantallas con `soloLectura`.

- [ ] **Step 1: reglas de traducción** (comentario «1.4.0» donde cambie el sentido):

  | Antes | Después |
  |---|---|
  | `esSuperTecnico(s)` en gestión (asignar, editar reparación, badge de Asignaciones, Compras, Proveedores, Teléfonos, cambiar cliente…) | `tiene(s, 'LOGISTICA')` |
  | `esAdminOSuperTecnico(s)` | `tiene(s, 'LOGISTICA')` |
  | Pestaña «Pendientes»: `!esAdmin(s) && s?.idTec != null` | `tiene(s, 'TECNICO')` |
  | `esAdmin(s)` para Gestión (menú, rutas de gestión) | `tiene(s, 'ADMIN')` |
  | `soloLectura = esAdmin(s)` y parecidos (el admin solo mira) | `soloLectura = !tiene(s, 'LOGISTICA')` |
  | `RequiereSupertecnico` | renombrar a `RequiereLogistica` con `tiene(s, 'LOGISTICA')` |
  | Entrada tras el login: SUPERTECNICO/ADMIN → Asignaciones, TECNICO → Pendientes | `tiene(LOGISTICA)` → Asignaciones; si no, `tiene(TECNICO)` → Pendientes |
  | Literales `'SUPERTECNICO'`, `'TECNICO'` o `'ADMIN'` comparados con `sesion.rol` | `tiene(...)` con la regla de arriba |

  Cuando un `esAdmin` sea ambiguo (¿solo lectura o Gestión?), leer el comentario y la prueba de esa pantalla. Si servía para **esconder acciones al admin**, va con `!tiene(LOGISTICA)`.
- [ ] **Step 2:** `npm run typecheck` sin errores.
- [ ] **Step 3: pruebas.**
  - Las de la web que montan sesiones `{ rol: 'SUPERTECNICO' }` siguen valiendo, porque `leerSesion` y los helpers de prueba traducen. Si algún helper construye `Sesion` a mano, añadirle `roles: rolesDesdeAntiguo(rol)`.
  - Las pruebas que esperan **que el admin no vea una acción** cambian a que sí la ve (comentario «1.4.0: ADMIN incluye LOGISTICA»). `src/modules/taller/asignaciones/admin.test.tsx` es una de ellas: **ojo**, en la copia principal de `main` ese fichero tiene un cambio sin commitear de otra sesión. Aquí se trabaja sobre la rama, sin tocar esa copia.
  - Ninguna prueba de técnico o supertécnico debe cambiar de resultado.
- [ ] **Step 4:** prueba nueva `app/shell/navegacion.test.ts`: menú y entrada para TECNICO, TECNICO + LOGISTICA, solo LOGISTICA, ADMIN y ADMIN + TECNICO, según la tabla del spec §6.2.
- [ ] **Step 5:** prueba «sin SUPERTECNICO» (`src/shared/session/sinSupertecnico.test.ts`): recorre `src/**/*.{ts,tsx}` (salvo `*.test.*` y `roles.ts`) y falla si encuentra `'SUPERTECNICO'` o `"SUPERTECNICO"`.
- [ ] **Step 6:** `npm run check` → lint, typecheck y pruebas en verde.
- [ ] **Step 7:** commit `feat(roles): menú y permisos de la web por roles que se suman`.

### Task W3: prototipo de Gestión › Usuarios — HECHO (aprobado 04/12)

`docs/superpowers/specs/assets/2026-12-03-usuarios-roles-prototipo.html` (raíz). Prueba Playwright de 12 comprobaciones
(guion en el scratchpad de la sesión: dos casillas, sin atajo, alta, Antes → Después, 409 de trabajo pendiente, sin
admins en la lista, sin errores de consola).

### Task W4: página Gestión › Usuarios

**Files:**
- Create: `src/modules/gestion/usuarios/UsuariosPage.tsx`, `api.ts`, `columnas.tsx`, `CambiarRolesDialog.tsx`,
  `CasillasRoles.tsx`, `etiquetasRoles.tsx` y sus pruebas (`UsuariosPage.test.tsx`, `CambiarRolesDialog.test.tsx`)
- Modify: `src/modules/gestion/rutas.tsx` (`/gestion/usuarios`; `/gestion/tecnicos` redirige), `src/app/shell/navegacion.ts`
  (enlace «Usuarios» en vez de «Técnicos»), `src/app/router.tsx`, `src/modules/gestion/api.ts` (consulta de la lista)
- Delete: `src/modules/gestion/tecnicos/` (con sus pruebas, pasadas a la nueva página lo que siga valiendo) y quitar su
  excepción en `src/shared/session/sinSupertecnico.test.ts`
- Servidor (`wt/servidor-roles-acumulables`): quitar las rutas `/api/usuarios/tecnicos` (alta, listado,
  activar/desactivar, eliminar, tiene-reparaciones) que la web ya no usa, sus pruebas y su parte en
  `OpenApiContractTest`; regenerar `api/openapi.json` y `schema.d.ts` en la web (`cp ../servidor-roles-acumulables/target/openapi.json api/ && npm run api:types:offline`)

**Consumes:** `GET/POST /api/usuarios`, `PUT /api/usuarios/{idUsu}/roles`, `PATCH .../activar|desactivar`,
`DELETE /api/usuarios/{idUsu}`, `POST /api/usuarios/{idUsu}/password-temporal`.

**Comportamiento (el del prototipo aprobado):**
- Misma estructura que la pantalla de Técnicos: cabecera, alta arriba, tabla «Usuarios registrados» debajo,
  `DataTable` con `altoFila={35}`, sin ordenación.
- Alta: campos Nombre y Usuario (avisos de duplicado en vivo como hoy), casillas **Técnico** y **Logística**
  (`CasillasRoles`, controlado: `{ valor: ('TECNICO'|'LOGISTICA')[], onCambio }`), botón «Registrar usuario»
  desactivado sin roles; clave de reintento y cerrojo de envío como hoy; diálogo de contraseña temporal.
- Tabla: Nombre · Usuario · Roles (etiquetas de color, una por rol) · Estado · acciones (✎ Cambiar roles, candado,
  papelera, llave), con los iconos de hoy. Sin administradores (ya no los manda el servidor).
- «Cambiar roles»: diálogo con las dos casillas, resumen «Antes → Después», «Guardar» desactivado sin roles o sin
  cambios; el mensaje del 409 sale dentro del diálogo y no se cierra.
- Activar/desactivar y eliminar con sus confirmaciones de hoy (textos con el nombre de la persona); el 409 de
  historial con su mensaje.

- [ ] **Step 1: pruebas que fallan** (Vitest + MSW, patrón de `TecnicosPage.test.tsx`): lista con etiquetas; alta que
  manda `{ nombre, nombreUsuario, roles }` y enseña la contraseña; sin roles no se envía; «Cambiar roles» manda `PUT`
  con los roles y enseña el 409 dentro del diálogo; activar/desactivar por `idUsu`; eliminar con su confirmación;
  `/gestion/tecnicos` redirige a `/gestion/usuarios`; el menú de Gestión dice «Usuarios».
- [ ] **Step 2:** `npx vitest run src/modules/gestion` → FALLA.
- [ ] **Step 3:** implementar reutilizando de `TecnicosPage` el cerrojo de envío, las claves de idempotencia,
  `DialogoPasswordTemporal`, `ConfirmDialog`, `useAlerta` y `mensajeInline`.
- [ ] **Step 4:** quitar `modules/gestion/tecnicos/` y su excepción en `sinSupertecnico.test.ts`; quitar las rutas
  antiguas del servidor y regenerar tipos.
- [ ] **Step 5:** `npm run check` (web) y `mvn test` (servidor) → en verde (salvo el fallo que ya trae `main` en
  `PedidosFiltros`).
- [ ] **Step 6:** commits `feat(usuarios): Gestión › Usuarios con roles que se suman` (web) y
  `refactor(usuarios): fuera las rutas de /api/usuarios/tecnicos` (servidor).

### Task W5: 401 de permisos cambiados

**Files:** `src/shared/api/errors.ts` (+ test), y la pantalla de entrada si enseña el motivo de la salida.

- [ ] **Step 1: prueba.** `clasificar(401, { message: 'Tus permisos han cambiado; vuelve a entrar.' })` devuelve `SesionExpiradaError` con ese texto; un 401 sin cuerpo mantiene `MSG_SESION_EXPIRADA`.
- [ ] **Step 2:** comprobar en el servidor que el 401 de `sendError` llega con `message` en el cuerpo (propiedad `server.error.include-message`). Si no llega, en A4 escribir el 401 con el cuerpo JSON `{"message": ...}` a mano para ese caso.
- [ ] **Step 3:** implementar y que la pantalla de entrada enseñe el texto recibido.
- [ ] **Step 4:** commit `feat(sesion): aviso al cambiar los roles de alguien con la sesión abierta`.

### Task W6: versión 1.4.0 de la web

- [ ] `package.json` y `package-lock.json` (raíz del paquete) a `1.4.0`, y donde la web enseñe su número.
- [ ] `CHANGELOG.md` de la web y del servidor: sección `[1.4.0] - fecha`.
- [ ] `npm run check` y `npm run build` en verde.
- [ ] Commit `chore: versión 1.4.0`.

---

## Parte C — Documentación

### Task C1

- [ ] `docs/modulos/usuarios-y-roles.md` (raíz, **genérico**): roles, tabla de menú, reglas (ADMIN ⊇ LOGISTICA, quién recibe trabajo), diagrama Mermaid del modelo y del cambio de roles en caliente. Añadirlo a `docs/README.md`.
- [ ] `Apuntes/servidor-autorizacion-endpoints.md` (privado): rehacer la tabla con los roles nuevos.
- [ ] MER `Apuntes/diagramas-empresa/erp/Tabla BBDD(Corregido).drawio`: `Usuario_Rol` y las columnas nuevas.
- [ ] `Apuntes/novedades/NOVEDADES-v1.4.0.md` (lenguaje de usuario).
- [ ] `Apuntes/plan-futuro.md` §10 y `Apuntes/integracion-foneai/hoja-de-ruta.md` §8: marcar la fase 0 al desplegar en producción.
- [ ] Commit (raíz) `docs(roles): documento del módulo de usuarios y roles`.

---

## Parte D — Preproducción y producción (con el usuario)

Claude no entra por SSH en las VMs: prepara los bloques y el usuario los ejecuta. Cada bloque empieza con `hostname` y comprueba que la rama del clon es la esperada antes de cambiar nada.

### Task D1: OK del usuario

- [ ] Enseñar el resumen y el diff, y pedir OK para el merge `--no-ff` de las tres ramas a `main`. Antes, `git fetch` y comparar con `origin/main` (puede haber otras sesiones). Después, el push.

### Task D2: preproducción

- [ ] Bloque: backup → `mysql < sql/migracion-roles-acumulables.sql` (mirar las tres comprobaciones) → build y despliegue del servidor y de la web (en primer plano) → versión 1.4.0 visible.
- [ ] Punta a punta con datos sintéticos por API (`~/.env.e2e`):
  - crear usuarios `e2e-tec`, `e2e-log`, `e2e-tec-log`, `e2e-admin-tec`;
  - con Playwright, entrar con cada uno y comprobar el menú, la pantalla de entrada y una acción permitida y otra prohibida por rol;
  - cambiar roles con la sesión abierta → aviso «Tus permisos han cambiado; vuelve a entrar»;
  - quitar TECNICO con un trabajo pendiente → 409;
  - borrar todo lo creado.

### Task D3: producción

- [ ] **Equivalencia persona por persona (Imad, 09/12: «no deben cambiar los roles»).** Justo después de la migración y
  ANTES del build, esta consulta tiene que salir **vacía**; si sale alguna fila, PARAR (no desplegar; la 1.3.1 sigue
  funcionando sobre la base migrada):
  ```sql
  SELECT u.ID_USU, u.NOMBRE_USUARIO, u.ROL AS antes,
         (SELECT GROUP_CONCAT(CAST(r.ROL AS CHAR) ORDER BY CAST(r.ROL AS CHAR)) FROM Usuario_Rol r WHERE r.ID_USU = u.ID_USU) AS despues
    FROM Usuario u
   WHERE COALESCE((SELECT GROUP_CONCAT(CAST(r.ROL AS CHAR) ORDER BY CAST(r.ROL AS CHAR)) FROM Usuario_Rol r WHERE r.ID_USU = u.ID_USU), '') <>
         CASE u.ROL WHEN 'TECNICO' THEN 'TECNICO' WHEN 'SUPERTECNICO' THEN 'LOGISTICA,TECNICO' WHEN 'ADMIN' THEN 'ADMIN' END
      OR u.ACTIVO <> COALESCE((SELECT t.ACTIVO FROM Tecnico t WHERE t.ID_TEC = u.ID_TEC), 1);
  ```
  (también comprueba que quien podía entrar sigue pudiendo y quien no, tampoco).
  Ojo: `ROL` es un ENUM y MariaDB lo ordena por su posición (TECNICO, LOGISTICA, ADMIN), no alfabéticamente: por eso el
  `CAST(... AS CHAR)`. Sin él, los supertécnicos salían como diferencia falsa («TECNICO,LOGISTICA»; visto en preprod el 09/12).
- [ ] Bloque: `hostname` + `/usr/local/sbin/backup-erp.sh` → migración (comprobaciones: 0 sin rol; la consulta (c) sin filas o decidida) → despliegue. En horario, porque solo añade y el corte es de segundos.
- [ ] Comprobar la lista de usuarios con sus roles en Gestión › Usuarios y una entrada de un técnico, un supertécnico y un admin.
- [ ] Vuelta atrás si hiciera falta: volver a desplegar la 1.3.1, sin tocar la base de datos, y repasar con
  ```sql
  SELECT ID_USU, NOMBRE_USUARIO FROM Usuario WHERE ACTIVO = 0 AND ID_TEC IS NULL;
  ```
  (personas sin ficha desactivadas con la 1.4.0: la 1.3.1 las dejaría entrar).
- [ ] Tags `v1.4.0` en web y servidor tras el OK.

### Task D4: limpieza posterior (1.3.x, otra versión)

- [ ] Cuando la 1.4.0 lleve unos días estable: quitar `Usuario.ROL`, el claim `rol` y la traducción de tokens y sesiones antiguas, y las rutas `/api/usuarios/tecnicos/**` (alta, listado, activar/desactivar, eliminar, tiene-reparaciones) con sus pruebas y su parte del contrato. Va en su propio diseño corto.
