# Color de la cuenta · Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** cada usuario elige el color de su cuenta (6 tonos oscuros) desde «Hola, …» › «Color de la cuenta»; se guarda en
`Usuario.COLOR` y pinta la barra, la columna activa, los botones y la selección.

**Architecture:** el servidor guarda el color (columna nueva, `NULL` = azul), lo devuelve en el login y lo deja cambiar con
`PUT /api/usuarios/yo/color` (solo el propio, desde el token). La web lo guarda en la sesión (localStorage), pone
`<html data-tema="…">` y un bloque CSS por color redefine solo los tokens de marca. Azul = sin atributo = la página de hoy.

**Tech Stack:** Spring Boot 3 + JdbcTemplate + MariaDB (servidor, JUnit 5 + Mockito); React 19 + Vite + Tailwind v4 +
Radix (`radix-ui`) + openapi-fetch (web, Vitest + Testing Library + MSW; Playwright local).

**Spec:** `docs/superpowers/specs/2026-12-18-color-cuenta-design.md` (raíz, rama `docs_tema_cuenta`). Prototipo:
`docs/superpowers/specs/assets/2026-12-18-color-cuenta-prototipo.html`.

## Global Constraints

- Ids y nombres, en este orden: `azul` Azul marino · `verde` Verde bosque · `petroleo` Petróleo · `granate` Granate ·
  `berenjena` Berenjena · `grafito` Grafito. `azul` se guarda como `NULL` y no tiene bloque CSS.
- Tonos por color (base · hover · borde de selección · selección suave · acción):
  `verde` `#1E3B2F` `#28493B` `#4A6B5A` `#E8F2EC` `#3F7A5C` ·
  `petroleo` `#0E3A40` `#174850` `#3F6B70` `#E4F1F2` `#2F7A82` ·
  `granate` `#4A1E2A` `#5A2835` `#7A4A56` `#F6EBEE` `#8E4A5A` ·
  `berenjena` `#33213F` `#402B4E` `#5E4A6E` `#EFE9F5` `#6E4F8E` ·
  `grafito` `#2A2E35` `#363B43` `#5A606A` `#ECEEF1` `#5A6676` ·
  `azul` (hoy) `#001232` `#0A2040` `#3D5070` `#EAF1FF` `#4A6FA5`.
- Solo cambian `--color-azul-noche`, `--color-azul-noche-hover`, `--color-fila-selected-brd`, `--color-seleccion-suave`,
  `--color-texto-accion`, `--primary`, `--accent-foreground`, `--ring`. Ni texto, ni fondo, ni colores de estado.
- Cada usuario cambia **solo el suyo** (el id sale del token). 422 con un id que no es de los 6. Sin log de actividad.
- Fallo al guardar: vuelve al color anterior y aviso breve `warn` con el texto exacto
  «No se ha podido guardar el color. Inténtalo de nuevo.» Si va bien, sin aviso.
- El login (sin sesión) siempre en azul. Escritorio en azul: **0 píxeles** de diferencia (`escritorio-intacto`).
- Regla móvil: nada de anchos fijos nuevos sin `max-md:`.
- Commits sin `Co-Authored-By`. Sin push, merge ni tags (lo decide Imad). Número de versión: **ninguno** (no tocar
  `package.json`/`pom.xml` versión ni el título del CHANGELOG; se pone al reservarla).
- Maven y npm desde Bash. Vitest en Windows: `VITEST_MAX_WORKERS=3`.

## Worktrees y ramas

| Repo | Worktree | Rama | Desde |
|---|---|---|---|
| servidor | `C:/Users/dev/Documents/wt/servidor-tema-cuenta` | `dev_tema_cuenta` | `origin/main` (`ecc3cd3`) |
| web | `C:/Users/dev/Documents/wt/web-tema-cuenta` | `dev_tema_cuenta` | `origin/main` (`bbf9db3`, 1.12.0) |
| raíz (docs) | `C:/Users/dev/Documents/wt/docs-tema-cuenta` | `docs_tema_cuenta` | ya existe |

## Ficheros

**Servidor**
- Crear `src/main/java/com/reparaciones/servidor/controller/ColoresCuenta.java` — lista de ids y validación.
- Modificar `src/main/java/com/reparaciones/servidor/dao/UsuarioDAO.java` — `getColor`, `guardarColor`.
- Modificar `src/main/java/com/reparaciones/servidor/model/LoginResponse.java` — campo `color`.
- Modificar `src/main/java/com/reparaciones/servidor/controller/AuthController.java` — pasa el color al login.
- Modificar `src/main/java/com/reparaciones/servidor/controller/UsuarioController.java` — `PUT /yo/color`.
- Crear `sql/migracion-color-cuenta.sql`; modificar `sql/crear_bd.sql` y `docs/schema.md`.
- Tests: `ColoresCuentaTest`, `UsuarioDAOColorTest`, `UsuarioControllerColorTest`, `AuthControllerTest`, `OpenApiContractTest`.

**Web**
- Crear `src/shared/tema/colores.ts` (+ `colores.test.ts`) — lista, `colorDe`, `aplicarColor`.
- Crear `src/shared/tema/api.ts` — `guardarColorCuenta`.
- Crear `src/shared/styles/colores-cuenta.css`; modificar `src/shared/styles/globals.css` (import).
- Modificar `src/shared/session/storage.ts` (tipo), `src/shared/session/SessionProvider.tsx` (login, aplicar, pestañas,
  `cambiarColor`) y su test.
- Modificar `src/app/shell/UserMenu.tsx`; crear `src/app/shell/UserMenu.color.test.tsx`.
- `api/openapi.json` + `src/shared/api/schema.d.ts` regenerados.
- `tests/local/apiFalsa.ts` (opción `color`), crear `tests/local/colores-cuenta.spec.ts`, crear `tests/e2e/color-cuenta.spec.ts`.
- `CHANGELOG.md` (entrada «Sin publicar»).

**Raíz (docs)**: `docs/modulos/usuarios-y-roles.md`, `docs/decisiones/2026-12-18-color-de-la-cuenta.md`.

---

### Task 1: Servidor · columna `COLOR`, lista de colores y DAO

**Files:**
- Create: `C:/Users/dev/Documents/wt/servidor-tema-cuenta/src/main/java/com/reparaciones/servidor/controller/ColoresCuenta.java`
- Create: `.../src/test/java/com/reparaciones/servidor/controller/ColoresCuentaTest.java`
- Modify: `.../src/main/java/com/reparaciones/servidor/dao/UsuarioDAO.java` (junto a `getNombre`, ~línea 213)
- Create: `.../src/test/java/com/reparaciones/servidor/dao/UsuarioDAOColorTest.java`
- Create: `.../sql/migracion-color-cuenta.sql`; Modify: `.../sql/crear_bd.sql` (tabla `Usuario`, ~línea 137), `.../docs/schema.md`

**Interfaces:**
- Produces: `ColoresCuenta.IDS` (`List<String>`), `ColoresCuenta.valido(String): boolean`,
  `ColoresCuenta.aGuardar(String): String` (null para `azul`), `ColoresCuenta.MSG_NO_VALIDO`;
  `UsuarioDAO.getColor(int idUsu): String` (null si no hay), `UsuarioDAO.guardarColor(int idUsu, String color): int`.

- [ ] **Step 0: Worktree**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor
git fetch -q origin
git worktree add -b dev_tema_cuenta /c/Users/dev/Documents/wt/servidor-tema-cuenta origin/main
cp src/main/resources/application.properties /c/Users/dev/Documents/wt/servidor-tema-cuenta/src/main/resources/ 2>/dev/null || true
```

(`application.properties` no está en git; los tests unitarios no lo necesitan y `OpenApiContractTest` trae sus claves.)

- [ ] **Step 1: Tests que fallan**

`ColoresCuentaTest.java`:

```java
package com.reparaciones.servidor.controller;

import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class ColoresCuentaTest {

    @Test void losSeisIdsEnSuOrden() {
        assertEquals(List.of("azul", "verde", "petroleo", "granate", "berenjena", "grafito"), ColoresCuenta.IDS);
    }

    @Test void soloValenLosSeis() {
        for (String id : ColoresCuenta.IDS) assertTrue(ColoresCuenta.valido(id), id);
        assertFalse(ColoresCuenta.valido(null));
        assertFalse(ColoresCuenta.valido(""));
        assertFalse(ColoresCuenta.valido("Verde"));
        assertFalse(ColoresCuenta.valido("rojo"));
    }

    @Test void elAzulSeGuardaComoNull() {
        assertNull(ColoresCuenta.aGuardar("azul"));
        assertEquals("granate", ColoresCuenta.aGuardar("granate"));
    }
}
```

`UsuarioDAOColorTest.java`:

```java
package com.reparaciones.servidor.dao;

import org.junit.jupiter.api.Test;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.security.crypto.password.PasswordEncoder;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

/** Color de la cuenta (spec 2026-12-18-color-cuenta): Usuario.COLOR, NULL = azul. */
class UsuarioDAOColorTest {

    private final JdbcTemplate jdbc = mock(JdbcTemplate.class);
    private final UsuarioDAO dao = new UsuarioDAO(jdbc, mock(PasswordEncoder.class));

    @Test void leeElColorGuardado() {
        when(jdbc.queryForList("SELECT COLOR FROM Usuario WHERE ID_USU = ?", String.class, 8)).thenReturn(List.of("verde"));
        assertEquals("verde", dao.getColor(8));
    }

    @Test void sinColorOSinUsuarioDevuelveNull() {
        when(jdbc.queryForList("SELECT COLOR FROM Usuario WHERE ID_USU = ?", String.class, 8))
                .thenReturn(Arrays.asList((String) null));
        assertNull(dao.getColor(8));
        when(jdbc.queryForList("SELECT COLOR FROM Usuario WHERE ID_USU = ?", String.class, 9)).thenReturn(List.of());
        assertNull(dao.getColor(9));
    }

    @Test void guardaElColorDeEseUsuario() {
        when(jdbc.update("UPDATE Usuario SET COLOR = ? WHERE ID_USU = ?", "granate", 8)).thenReturn(1);
        assertEquals(1, dao.guardarColor(8, "granate"));
        verify(jdbc).update("UPDATE Usuario SET COLOR = ? WHERE ID_USU = ?", "granate", 8);
    }

    @Test void guardarNullVuelveAlAzul() {
        dao.guardarColor(8, null);
        verify(jdbc).update("UPDATE Usuario SET COLOR = ? WHERE ID_USU = ?", null, 8);
    }
}
```

- [ ] **Step 2: Comprobar que fallan**

Run: `cd /c/Users/dev/Documents/wt/servidor-tema-cuenta && mvn -q test -Dtest='ColoresCuentaTest,UsuarioDAOColorTest'`
Expected: error de compilación (`ColoresCuenta` y `getColor` no existen).

- [ ] **Step 3: Implementar**

`ColoresCuenta.java`:

```java
package com.reparaciones.servidor.controller;

import java.util.List;

/**
 * Colores de la cuenta (spec 2026-12-18-color-cuenta): los 6 ids que acepta {@code PUT /api/usuarios/yo/color}. «azul» es el
 * de siempre y se guarda como NULL (no ha elegido). La web tiene la misma lista en {@code shared/tema/colores.ts}.
 */
public final class ColoresCuenta {

    public static final String POR_DEFECTO = "azul";
    public static final List<String> IDS = List.of("azul", "verde", "petroleo", "granate", "berenjena", "grafito");
    public static final String MSG_NO_VALIDO = "Color no válido.";

    private ColoresCuenta() {}

    public static boolean valido(String color) {
        return color != null && IDS.contains(color);
    }

    /** Lo que se guarda en Usuario.COLOR: null para el azul. */
    public static String aGuardar(String color) {
        return POR_DEFECTO.equals(color) ? null : color;
    }
}
```

En `UsuarioDAO.java`, después de `getNombre`:

```java
    /** Color de la cuenta (Usuario.COLOR, spec 2026-12-18-color-cuenta); null si no ha elegido (azul) o no existe. */
    public String getColor(int idUsu) {
        List<String> c = jdbc.queryForList("SELECT COLOR FROM Usuario WHERE ID_USU = ?", String.class, idUsu);
        return c.isEmpty() ? null : c.get(0);
    }

    /** Guarda el color de la cuenta; null = azul. Devuelve las filas tocadas. */
    public int guardarColor(int idUsu, String color) {
        return jdbc.update("UPDATE Usuario SET COLOR = ? WHERE ID_USU = ?", color, idUsu);
    }
```

`sql/migracion-color-cuenta.sql`:

```sql
-- Color de la cuenta (spec 2026-12-18-color-cuenta). Solo añade una columna: NULL = azul (no ha elegido).
-- Va ANTES del servidor nuevo (el anterior la ignora).
-- Vuelta atrás (con el servidor anterior ya puesto): ALTER TABLE Usuario DROP COLUMN COLOR;

ALTER TABLE Usuario ADD COLUMN IF NOT EXISTS COLOR VARCHAR(20) NULL;
```

En `sql/crear_bd.sql`, tabla `Usuario`, después de `PASSWORD_TEMPORAL TINYINT(1)   NOT NULL DEFAULT 0,`:

```sql
    -- Color de la cuenta (spec 2026-12-18-color-cuenta): NULL = azul.
    COLOR             VARCHAR(20)  NULL,
```

En `docs/schema.md`: añadir `COLOR` a la tabla `Usuario` siguiendo el formato que ya tenga esa sección (abrir el fichero y
copiar el estilo de las otras columnas): «`COLOR` VARCHAR(20) NULL — color de la cuenta; NULL = azul (spec
2026-12-18-color-cuenta)». Si la tabla `Usuario` no está documentada en `schema.md`, añadir la línea en la sección de
cambios/migraciones que use el fichero.

- [ ] **Step 4: Comprobar que pasan**

Run: `mvn -q test -Dtest='ColoresCuentaTest,UsuarioDAOColorTest'`
Expected: BUILD SUCCESS, 7 tests.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/controller/ColoresCuenta.java src/main/java/com/reparaciones/servidor/dao/UsuarioDAO.java src/test/java/com/reparaciones/servidor/controller/ColoresCuentaTest.java src/test/java/com/reparaciones/servidor/dao/UsuarioDAOColorTest.java sql/migracion-color-cuenta.sql sql/crear_bd.sql docs/schema.md
git commit -m "feat(usuarios): columna COLOR y lista de colores de la cuenta"
```

---

### Task 2: Servidor · color en el login y `PUT /api/usuarios/yo/color`

**Files:**
- Modify: `.../model/LoginResponse.java`, `.../controller/AuthController.java:73-77`, `.../controller/UsuarioController.java`
- Modify: `.../src/test/java/com/reparaciones/servidor/controller/AuthControllerTest.java`
- Create: `.../src/test/java/com/reparaciones/servidor/controller/UsuarioControllerColorTest.java`
- Modify: `.../src/test/java/com/reparaciones/servidor/OpenApiContractTest.java`

**Interfaces:**
- Consumes: `ColoresCuenta.valido`, `ColoresCuenta.aGuardar`, `ColoresCuenta.MSG_NO_VALIDO`, `UsuarioDAO.getColor`, `UsuarioDAO.guardarColor` (Task 1).
- Produces: `LoginResponse.color` (`String`, nullable, último campo); `PUT /api/usuarios/yo/color` con cuerpo
  `{ "color": string }` → 204 / 422; esquema del cuerpo publicado como `UsuarioColorRequest` (record anidado
  `UsuarioController.ColorRequest`; comprobar el nombre real en `target/openapi.json`). `target/openapi.json` actualizado.

- [ ] **Step 1: Tests que fallan**

En `AuthControllerTest.java`, añadir:

```java
    @Test void loginLlevaElColorDeLaCuenta() {
        var principal = new UsuarioPrincipal(7, "tecnico_f", "x", "SUPERTECNICO", 3);
        var auth = mock(Authentication.class);
        when(auth.getPrincipal()).thenReturn(principal);
        when(authManager.authenticate(any())).thenReturn(auth);
        when(jwtUtil.generateToken(principal)).thenReturn("jwt-123");
        when(usuarioDao.getColor(7)).thenReturn("berenjena");

        var body = ctl.login(new AuthController.LoginRequest("tecnico_f", "secreta"), null).getBody();

        assertNotNull(body);
        assertEquals("berenjena", body.color());
    }

    @Test void loginSinColorElegidoLlevaNull() {
        var principal = new UsuarioPrincipal(7, "tecnico_f", "x", "SUPERTECNICO", 3);
        var auth = mock(Authentication.class);
        when(auth.getPrincipal()).thenReturn(principal);
        when(authManager.authenticate(any())).thenReturn(auth);
        when(jwtUtil.generateToken(principal)).thenReturn("jwt-123");

        var body = ctl.login(new AuthController.LoginRequest("tecnico_f", "secreta"), null).getBody();

        assertNotNull(body);
        assertNull(body.color());
    }
```

`UsuarioControllerColorTest.java`:

```java
package com.reparaciones.servidor.controller;

import com.reparaciones.servidor.dao.LogDAO;
import com.reparaciones.servidor.dao.UsuarioDAO;
import com.reparaciones.servidor.idempotencia.RegistroIdempotencia;
import com.reparaciones.servidor.security.EstadoUsuarioService;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.web.server.ResponseStatusException;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.Mockito.*;

/** PUT /api/usuarios/yo/color (spec 2026-12-18-color-cuenta): cada uno cambia solo el suyo, 422 fuera de los 6, sin log. */
class UsuarioControllerColorTest {

    private final UsuarioDAO dao = mock(UsuarioDAO.class);
    private final LogDAO logDao = mock(LogDAO.class);
    private final UsuarioController ctl = new UsuarioController(dao, logDao, mock(RegistroIdempotencia.class),
            mock(EstadoUsuarioService.class));
    private final UsuarioPrincipal ana = new UsuarioPrincipal(8, "ana", "x", "TECNICO", 4);

    @Test void guardaElColorDelUsuarioDelTokenSinLog() {
        ctl.cambiarColor(new UsuarioController.ColorRequest("verde"), ana);
        verify(dao).guardarColor(8, "verde");
        verifyNoInteractions(logDao);
    }

    @Test void elAzulSeGuardaComoNull() {
        ctl.cambiarColor(new UsuarioController.ColorRequest("azul"), ana);
        verify(dao).guardarColor(8, null);
    }

    @Test void unColorQueNoEsDeLosSeisDa422SinGuardar() {
        for (String malo : new String[] { "rojo", "", "Verde", null }) {
            var e = assertThrows(ResponseStatusException.class,
                    () -> ctl.cambiarColor(new UsuarioController.ColorRequest(malo), ana), String.valueOf(malo));
            assertEquals(422, e.getStatusCode().value());
            assertEquals(ColoresCuenta.MSG_NO_VALIDO, e.getReason());
        }
        verify(dao, never()).guardarColor(anyInt(), any());
    }
}
```

En `OpenApiContractTest.elContratoPublicaLosEsquemasDeLaWeb`: añadir `"/api/usuarios/yo/color"` a la lista de rutas y
`"color"` a la lista de campos de `LoginResponse`:

```java
                "/api/asignaciones/lote", "/api/reparaciones/asignaciones/{idRep}/tipo", "/api/usuarios/yo/color")) {
```

```java
        for (String campo : List.of("idUsu", "nombreUsuario", "rol", "idTec", "token", "color")) {
```

- [ ] **Step 2: Comprobar que fallan**

Run: `mvn -q test -Dtest='AuthControllerTest,UsuarioControllerColorTest'`
Expected: error de compilación (`color()`, `cambiarColor`, `ColorRequest` no existen).

- [ ] **Step 3: Implementar**

`LoginResponse.java` (actualizar también el comentario):

```java
/** Respuesta del login. Mismo JSON que el Map anterior; tipada para el contrato OpenAPI. Desde la 1.4.0 lleva
 *  {@code roles} (los efectivos: con ADMIN va también LOGISTICA) y {@code nombre} (nombre visible de la persona);
 *  {@code rol} es el equivalente de la 1.3.1, solo para poder volver atrás (spec 2026-12-03 §5.3). {@code color} es el
 *  color de la cuenta, null si no ha elegido (azul; spec 2026-12-18-color-cuenta). */
public record LoginResponse(int idUsu, String nombreUsuario, String rol,
                            @Schema(nullable = true) Integer idTec, String token,
                            boolean passwordTemporal, String nombre, List<String> roles,
                            @Schema(nullable = true) String color) {}
```

`AuthController.login`, la construcción de la respuesta:

```java
            return ResponseEntity.ok(new LoginResponse(
                    principal.getIdUsu(), principal.getUsername(), principal.getRolAntiguo(),
                    principal.getIdTec(), token, usuarioDao.tienePasswordTemporal(principal.getIdUsu()),
                    usuarioDao.getNombre(principal.getIdUsu()),
                    principal.getRoles().stream().map(Enum::name).toList(),
                    usuarioDao.getColor(principal.getIdUsu())));
```

`UsuarioController.java`, antes de `record RegistrarTecnicoRequest`:

```java
    /** Color de la cuenta (spec 2026-12-18-color-cuenta): cualquier usuario con sesión cambia solo el suyo, que sale del
     *  token (nunca de la URL ni del cuerpo). 422 si no es uno de los 6 de {@link ColoresCuenta}; «azul» se guarda como
     *  NULL. Sin log de actividad: es una preferencia, no una operación. */
    @PutMapping("/yo/color")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @ApiResponses({
        @ApiResponse(responseCode = "204", content = @Content),
        @ApiResponse(responseCode = "422", content = @Content)
    })
    public void cambiarColor(@RequestBody ColorRequest req, @AuthenticationPrincipal UsuarioPrincipal principal) {
        if (!ColoresCuenta.valido(req.color())) {
            throw new ResponseStatusException(HttpStatus.UNPROCESSABLE_ENTITY, ColoresCuenta.MSG_NO_VALIDO);
        }
        dao.guardarColor(principal.getIdUsu(), ColoresCuenta.aGuardar(req.color()));
    }

    /** Cuerpo de {@link #cambiarColor}. Package-private para los tests, como {@link RegistrarTecnicoRequest}. */
    record ColorRequest(String color) {}
```

(`SecurityConfig` ya exige sesión con `anyRequest().authenticated()` y el `JwtAuthFilter` rechaza con contraseña temporal:
no hace falta `@PreAuthorize`, igual que `PATCH /api/auth/cambiar-password`.)

- [ ] **Step 4: Comprobar que pasan, y la suite entera**

Run: `mvn -q test -Dtest='AuthControllerTest,UsuarioControllerColorTest,OpenApiContractTest'`
Expected: BUILD SUCCESS.

Run: `mvn -q test` (suite completa, en primer plano; tarda varios minutos)
Expected: BUILD SUCCESS. Si falla un test que enumera los métodos de los controladores (p. ej.
`EquivalenciaAutorizacionTest`), mirar con `git log -p --follow` cómo se resolvió para el último endpoint nuevo
(`/api/usuarios/{idUsu}/horario`, 1.11.0) y hacer lo mismo; no tocar su instantánea `autorizacion-1.3.1.txt` si ese test
solo recorre sus propias líneas.

Comprobar `target/openapi.json`: tiene `/api/usuarios/yo/color` (put), `LoginResponse.color` con `nullable: true` y el
esquema del cuerpo (anotar su nombre real para la Task 3).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/model/LoginResponse.java src/main/java/com/reparaciones/servidor/controller/AuthController.java src/main/java/com/reparaciones/servidor/controller/UsuarioController.java src/test/java/com/reparaciones/servidor/controller/AuthControllerTest.java src/test/java/com/reparaciones/servidor/controller/UsuarioControllerColorTest.java src/test/java/com/reparaciones/servidor/OpenApiContractTest.java
git commit -m "feat(usuarios): color de la cuenta en el login y PUT /api/usuarios/yo/color"
```

---

### Task 3: Web · contrato, lista de colores y sesión con color

**Files:**
- Modify: `C:/Users/dev/Documents/wt/web-tema-cuenta/api/openapi.json`, `.../src/shared/api/schema.d.ts` (generado)
- Create: `.../src/shared/tema/colores.ts`, `.../src/shared/tema/colores.test.ts`, `.../src/shared/tema/api.ts`
- Modify: `.../src/shared/session/storage.ts` (tipo `Sesion`), `.../src/shared/session/SessionProvider.tsx` (login, ~línea 64)

**Interfaces:**
- Consumes: `target/openapi.json` de la Task 2 (`C:/Users/dev/Documents/wt/servidor-tema-cuenta/target/openapi.json`).
- Produces:
  - `COLORES_CUENTA: readonly { id; nombre; base }[]`, `type IdColorCuenta`, `COLOR_POR_DEFECTO = 'azul'`,
    `esColorCuenta(x: unknown): x is IdColorCuenta`, `colorDe(c: string | null | undefined): IdColorCuenta`,
    `baseDe(id: IdColorCuenta): string`, `aplicarColor(c: string | null | undefined): void` — en `@/shared/tema/colores`.
  - `guardarColorCuenta(color: IdColorCuenta): Promise<void>` — en `@/shared/tema/api`.
  - `Sesion.color?: string | null`.

- [ ] **Step 0: Worktree**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git fetch -q origin
git worktree add -b dev_tema_cuenta /c/Users/dev/Documents/wt/web-tema-cuenta origin/main
cd /c/Users/dev/Documents/wt/web-tema-cuenta && npm ci
```

- [ ] **Step 1: Contrato**

```bash
cd /c/Users/dev/Documents/wt/web-tema-cuenta
cp /c/Users/dev/Documents/wt/servidor-tema-cuenta/target/openapi.json api/openapi.json
npm run api:types:offline
git diff --stat
```

Expected: el diff de `api/openapi.json` y `schema.d.ts` es **solo** la ruta `/api/usuarios/yo/color`, su esquema de cuerpo y
`LoginResponse.color`. Si sale más (el `main` del servidor y el de la web no casan), parar e informar: no seguir con un
contrato mezclado.

- [ ] **Step 2: Tests que fallan**

`src/shared/tema/colores.test.ts`:

```ts
import { afterEach, describe, expect, it } from 'vitest'
import css from '@/shared/styles/colores-cuenta.css?raw'
import { aplicarColor, baseDe, COLORES_CUENTA, colorDe, esColorCuenta } from './colores'

afterEach(() => {
  delete document.documentElement.dataset.tema
})

describe('colores de la cuenta', () => {
  it('son los 6 de la spec, en su orden y con su base', () => {
    expect(COLORES_CUENTA.map((c) => [c.id, c.nombre, c.base])).toEqual([
      ['azul', 'Azul marino', '#001232'],
      ['verde', 'Verde bosque', '#1E3B2F'],
      ['petroleo', 'Petróleo', '#0E3A40'],
      ['granate', 'Granate', '#4A1E2A'],
      ['berenjena', 'Berenjena', '#33213F'],
      ['grafito', 'Grafito', '#2A2E35'],
    ])
    expect(baseDe('granate')).toBe('#4A1E2A')
  })

  it('un color desconocido, vacío o null se pinta azul', () => {
    expect(esColorCuenta('verde')).toBe(true)
    expect(esColorCuenta('rojo')).toBe(false)
    expect(colorDe('petroleo')).toBe('petroleo')
    expect(colorDe('rojo')).toBe('azul')
    expect(colorDe(null)).toBe('azul')
    expect(colorDe(undefined)).toBe('azul')
  })

  it('aplicarColor pone data-tema en <html>, y el azul lo quita', () => {
    aplicarColor('verde')
    expect(document.documentElement.dataset.tema).toBe('verde')
    aplicarColor('azul')
    expect(document.documentElement.dataset.tema).toBeUndefined()
    aplicarColor('grafito')
    aplicarColor('no-existe')
    expect(document.documentElement.dataset.tema).toBeUndefined()
  })

  it('cada color menos el azul tiene su bloque en colores-cuenta.css con su base', () => {
    for (const c of COLORES_CUENTA) {
      const bloque = new RegExp(`:root\\[data-tema='${c.id}'\\]\\s*\\{[^}]*--color-azul-noche:\\s*${c.base}`, 'i')
      if (c.id === 'azul') expect(css).not.toContain(`data-tema='azul'`)
      else expect(css).toMatch(bloque)
    }
  })
})
```

En `src/shared/session/SessionProvider.test.tsx`, añadir un test de login (copiar la forma de los tests de login que ya
hay en ese fichero: mismo `server.use(http.post('*/api/auth/login', …))` y mismo componente de prueba que llama a `login`):
la respuesta trae `color: 'granate'` → `leerSesion()?.color === 'granate'`; y otro con una respuesta sin `color` →
`leerSesion()` no tiene la propiedad `color` (`expect(leerSesion()).not.toHaveProperty('color')`).

- [ ] **Step 3: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/shared/tema src/shared/session/SessionProvider.test.tsx`
Expected: FAIL (no existe `./colores` ni `colores-cuenta.css`; el login no guarda `color`).

- [ ] **Step 4: Implementar**

`src/shared/tema/colores.ts`:

```ts
/**
 * Color de la cuenta (spec 2026-12-18-color-cuenta). Mismos ids que `ColoresCuenta` del servidor. `base` es el tono de la
 * barra: el submenú de «Hola, …» lo usa en su muestra. Los demás tonos de cada color están en `colores-cuenta.css`.
 */
export const COLORES_CUENTA = [
  { id: 'azul', nombre: 'Azul marino', base: '#001232' },
  { id: 'verde', nombre: 'Verde bosque', base: '#1E3B2F' },
  { id: 'petroleo', nombre: 'Petróleo', base: '#0E3A40' },
  { id: 'granate', nombre: 'Granate', base: '#4A1E2A' },
  { id: 'berenjena', nombre: 'Berenjena', base: '#33213F' },
  { id: 'grafito', nombre: 'Grafito', base: '#2A2E35' },
] as const

export type IdColorCuenta = (typeof COLORES_CUENTA)[number]['id']

/** Quien no ha elegido: el azul de siempre (el servidor lo guarda como NULL). */
export const COLOR_POR_DEFECTO: IdColorCuenta = 'azul'

export function esColorCuenta(x: unknown): x is IdColorCuenta {
  return COLORES_CUENTA.some((c) => c.id === x)
}

/** El color con el que se pinta una sesión: el suyo si es uno de los 6; si no (sin elegir, null, uno desconocido), azul. */
export function colorDe(color: string | null | undefined): IdColorCuenta {
  return esColorCuenta(color) ? color : COLOR_POR_DEFECTO
}

export function baseDe(id: IdColorCuenta): string {
  return COLORES_CUENTA.find((c) => c.id === id)?.base ?? COLORES_CUENTA[0].base
}

/** Pone el color en la página: `data-tema` en `<html>`, salvo el azul (sin atributo = la página de siempre, 0 píxeles). */
export function aplicarColor(color: string | null | undefined) {
  const c = colorDe(color)
  if (c === COLOR_POR_DEFECTO) delete document.documentElement.dataset.tema
  else document.documentElement.dataset.tema = c
}
```

`src/shared/tema/api.ts` (sin `useMutation` a propósito: una mutación enciende la capa de carga de `AppLayout` y el diálogo
global de error, y aquí el fallo lo trata el menú con un aviso breve):

```ts
import { api } from '@/shared/api/client'
import type { IdColorCuenta } from './colores'

/** PUT /api/usuarios/yo/color: guarda el color de la cuenta con la que se ha entrado. Lanza si falla. */
export async function guardarColorCuenta(color: IdColorCuenta): Promise<void> {
  await api.PUT('/api/usuarios/yo/color', { body: { color } })
}
```

`src/shared/styles/colores-cuenta.css` (se crea aquí para que el test pase; la Task 4 lo importa):

```css
/* Color de la cuenta (spec 2026-12-18-color-cuenta). Cada bloque redefine solo los tokens de marca de tokens.css y
   globals.css; el azul no tiene bloque (sin data-tema la página es la de siempre). Ids: shared/tema/colores.ts.
   :root[data-tema] gana a :root (más específico) y a @theme (capa theme). */
:root[data-tema='verde'] {
  --color-azul-noche: #1E3B2F;
  --color-azul-noche-hover: #28493B;
  --color-fila-selected-brd: #4A6B5A;
  --color-seleccion-suave: #E8F2EC;
  --color-texto-accion: #3F7A5C;
  --primary: #1E3B2F;
  --accent-foreground: #1E3B2F;
  --ring: #4A6B5A;
}
:root[data-tema='petroleo'] {
  --color-azul-noche: #0E3A40;
  --color-azul-noche-hover: #174850;
  --color-fila-selected-brd: #3F6B70;
  --color-seleccion-suave: #E4F1F2;
  --color-texto-accion: #2F7A82;
  --primary: #0E3A40;
  --accent-foreground: #0E3A40;
  --ring: #3F6B70;
}
:root[data-tema='granate'] {
  --color-azul-noche: #4A1E2A;
  --color-azul-noche-hover: #5A2835;
  --color-fila-selected-brd: #7A4A56;
  --color-seleccion-suave: #F6EBEE;
  --color-texto-accion: #8E4A5A;
  --primary: #4A1E2A;
  --accent-foreground: #4A1E2A;
  --ring: #7A4A56;
}
:root[data-tema='berenjena'] {
  --color-azul-noche: #33213F;
  --color-azul-noche-hover: #402B4E;
  --color-fila-selected-brd: #5E4A6E;
  --color-seleccion-suave: #EFE9F5;
  --color-texto-accion: #6E4F8E;
  --primary: #33213F;
  --accent-foreground: #33213F;
  --ring: #5E4A6E;
}
:root[data-tema='grafito'] {
  --color-azul-noche: #2A2E35;
  --color-azul-noche-hover: #363B43;
  --color-fila-selected-brd: #5A606A;
  --color-seleccion-suave: #ECEEF1;
  --color-texto-accion: #5A6676;
  --primary: #2A2E35;
  --accent-foreground: #2A2E35;
  --ring: #5A606A;
}
```

`storage.ts`, en el tipo `Sesion`, después de `nombre?`:

```ts
  /** Color de la cuenta (spec 2026-12-18-color-cuenta): uno de `COLORES_CUENTA`; null o ausente = azul. Una sesión guardada
   *  por una versión anterior no lo trae. */
  color?: string | null
```

`SessionProvider.tsx`, en `login`, al construir `s` después de la línea de `nombre`:

```ts
      ...(typeof data.color === 'string' ? { color: data.color } : {}),
```

- [ ] **Step 5: Comprobar que pasan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/shared/tema src/shared/session && npx tsc -b`
Expected: PASS y tsc sin errores. (Si `?raw` no resuelve en el tipado, añadir `/// <reference types="vite/client" />`
donde el proyecto ya lo tenga o comprobar que `vite-env.d.ts` existe; no cambiar la config de vitest.)

- [ ] **Step 6: Commit**

```bash
git add api/openapi.json src/shared/api/schema.d.ts src/shared/tema src/shared/styles/colores-cuenta.css src/shared/session/storage.ts src/shared/session/SessionProvider.tsx src/shared/session/SessionProvider.test.tsx
git commit -m "feat(tema): colores de la cuenta, contrato y color en la sesion"
```

---

### Task 4: Web · aplicar el color y seguirlo entre pestañas

**Files:**
- Modify: `.../src/shared/styles/globals.css:3` (import), `.../src/shared/session/SessionProvider.tsx`
- Modify: `.../src/shared/session/SessionProvider.test.tsx`

**Interfaces:**
- Consumes: `aplicarColor`, `IdColorCuenta` (Task 3).
- Produces: en el contexto de `useSession()`, `cambiarColor(color: IdColorCuenta): void` (reescribe la sesión guardada con
  ese color, mismo token, y la aplica). `<html data-tema>` sigue siempre a `sesion?.color`.

- [ ] **Step 1: Tests que fallan** (en `SessionProvider.test.tsx`; `afterEach(() => { delete document.documentElement.dataset.tema })`)

1. Con una sesión guardada `{ ...TECNICO, color: 'verde' }` al montar → `document.documentElement.dataset.tema === 'verde'`.
2. Sesión sin `color` → `dataset.tema` es `undefined`.
3. `cambiarColor('granate')` desde un componente de prueba (`const { cambiarColor } = useSession()`; un botón que lo llama)
   → `dataset.tema === 'granate'` y `leerSesion()?.color === 'granate'` y el token no cambia.
4. `logout()` con sesión en `verde` → `dataset.tema` `undefined`.
5. Otra pestaña reescribe la sesión con el mismo token y `color: 'petroleo'` (usar los ayudantes que ya tiene el fichero:
   `cambioEnOtraPestana('fsgr.sesion', () => escribirDesdeOtraPestana({ ...misma sesión, color: 'petroleo' }))`) →
   `dataset.tema === 'petroleo'` y **no** recarga (`window.location.replace` no se llama; mirar cómo lo comprueban los
   tests de `passwordTemporal` del mismo fichero y hacer lo mismo).

- [ ] **Step 2: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/shared/session/SessionProvider.test.tsx`
Expected: FAIL (no hay `cambiarColor` ni se aplica el color).

- [ ] **Step 3: Implementar**

`globals.css`, después de `@import './tokens.css';`:

```css
@import './colores-cuenta.css';
```

`SessionProvider.tsx`:

```ts
import { aplicarColor, type IdColorCuenta } from '@/shared/tema/colores'
```

En `type Ctx`:

```ts
  /** Cambia el color de la cuenta en esta pestaña y en lo guardado (mismo token: las otras pestañas lo siguen sin recargar).
   *  No llama al servidor: eso lo hace quien lo elige (UserMenu), que vuelve al anterior si falla. */
  cambiarColor: (color: IdColorCuenta) => void
```

Dentro de `SessionProvider`, después de `olvidarPasswordTemporal`:

```ts
  const cambiarColor = useCallback((color: IdColorCuenta) => {
    const guardada = leerSesion()
    if (guardada === null) return
    guardarSesion({ ...guardada, color })
    setSesion(leerSesion())
  }, [])

  // El color sigue a la sesión: con sesión, el suyo; sin sesión (login), azul.
  const color = sesion?.color
  useEffect(() => {
    aplicarColor(color)
  }, [color])
```

En el oyente de `storage`, sustituir la última comprobación:

```ts
      // Misma sesión, mismo token: solo puede haber cambiado la marca de contraseña temporal o el color de la cuenta, porque
      // se cambiaron en otra pestaña.
      if (guardada.passwordTemporal !== sesion.passwordTemporal || guardada.color !== sesion.color) setSesion(guardada)
```

Y añadir `cambiarColor` al `useMemo` del valor y a sus dependencias.

- [ ] **Step 4: Comprobar que pasan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/shared/session src/shared/tema && npx tsc -b && npx eslint src/shared`
Expected: PASS, sin errores.

- [ ] **Step 5: Commit**

```bash
git add src/shared/styles/globals.css src/shared/session/SessionProvider.tsx src/shared/session/SessionProvider.test.tsx
git commit -m "feat(tema): la pagina toma el color de la cuenta y lo sigue entre pestañas"
```

---

### Task 5: Web · «Color de la cuenta» en el menú de usuario

**Files:**
- Modify: `.../src/app/shell/UserMenu.tsx`
- Create: `.../src/app/shell/UserMenu.color.test.tsx`

**Interfaces:**
- Consumes: `COLORES_CUENTA`, `colorDe`, `baseDe`, `esColorCuenta` (Task 3), `guardarColorCuenta` (Task 3),
  `useSession().cambiarColor` (Task 4), `avisar` de `@/shared/ui/avisos`.
- Produces: `MSG_COLOR_NO_GUARDADO` exportado desde `UserMenu.tsx`.

- [ ] **Step 1: Tests que fallan**

`src/app/shell/UserMenu.color.test.tsx` (patrón de `TopBar.test.tsx`: `renderConProviders(<AppLayout />, { sesion })`):

```tsx
import { screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { HttpResponse, http } from 'msw'
import { afterEach, describe, expect, it } from 'vitest'
import { leerSesion } from '@/shared/session/storage'
import { onAviso, type AvisoBreve } from '@/shared/ui/avisos'
import { renderConProviders, SESION_TEC } from '@/test/render'
import { server } from '@/test/server'
import { AppLayout } from './AppLayout'
import { MSG_COLOR_NO_GUARDADO } from './UserMenu'

afterEach(() => {
  delete document.documentElement.dataset.tema
})

async function abrirColores() {
  await userEvent.click(screen.getByRole('button', { name: /Hola, tecnico_n/ }))
  await userEvent.click(screen.getByRole('menuitem', { name: /Color de la cuenta/ }))
  return screen.findAllByRole('menuitemradio')
}

describe('Color de la cuenta (menú de usuario)', () => {
  it('enseña los 6 colores con el actual marcado', async () => {
    renderConProviders(<AppLayout />, { sesion: { ...SESION_TEC, color: 'verde' } })
    const opciones = await abrirColores()
    expect(opciones.map((o) => o.textContent)).toEqual(['Azul marino', 'Verde bosque', 'Petróleo', 'Granate', 'Berenjena', 'Grafito'])
    expect(screen.getByRole('menuitemradio', { name: 'Verde bosque' })).toHaveAttribute('aria-checked', 'true')
    expect(document.documentElement.dataset.tema).toBe('verde')
  })

  it('sin color elegido, marca el azul y la página no lleva data-tema', async () => {
    renderConProviders(<AppLayout />, { sesion: SESION_TEC })
    await abrirColores()
    expect(screen.getByRole('menuitemradio', { name: 'Azul marino' })).toHaveAttribute('aria-checked', 'true')
    expect(document.documentElement.dataset.tema).toBeUndefined()
  })

  it('elegir uno lo aplica al momento y lo guarda en el servidor', async () => {
    const cuerpos: unknown[] = []
    server.use(http.put('*/api/usuarios/yo/color', async ({ request }) => { cuerpos.push(await request.json()); return new HttpResponse(null, { status: 204 }) }))
    renderConProviders(<AppLayout />, { sesion: SESION_TEC })
    await abrirColores()
    await userEvent.click(screen.getByRole('menuitemradio', { name: 'Granate' }))
    expect(document.documentElement.dataset.tema).toBe('granate')
    await waitFor(() => expect(cuerpos).toEqual([{ color: 'granate' }]))
    expect(leerSesion()?.color).toBe('granate')
  })

  it('si no se guarda, vuelve al anterior y avisa', async () => {
    const avisos: AvisoBreve[] = []
    const quitar = onAviso((a) => avisos.push(a))
    server.use(http.put('*/api/usuarios/yo/color', () => new HttpResponse(null, { status: 500 })))
    renderConProviders(<AppLayout />, { sesion: { ...SESION_TEC, color: 'verde' } })
    await abrirColores()
    await userEvent.click(screen.getByRole('menuitemradio', { name: 'Grafito' }))
    await waitFor(() => expect(avisos).toEqual([{ texto: MSG_COLOR_NO_GUARDADO, tipo: 'warn' }]))
    expect(document.documentElement.dataset.tema).toBe('verde')
    expect(leerSesion()?.color).toBe('verde')
    quitar()
  })

  it('elegir el que ya tiene no llama al servidor', async () => {
    let llamadas = 0
    server.use(http.put('*/api/usuarios/yo/color', () => { llamadas++; return new HttpResponse(null, { status: 204 }) }))
    renderConProviders(<AppLayout />, { sesion: { ...SESION_TEC, color: 'verde' } })
    await abrirColores()
    await userEvent.click(screen.getByRole('menuitemradio', { name: 'Verde bosque' }))
    await new Promise((r) => setTimeout(r, 50))
    expect(llamadas).toBe(0)
  })
})
```

Si en jsdom el clic no abre el submenú de Radix, abrirlo con el teclado en `abrirColores`: enfocar el `menuitem` y
`await userEvent.keyboard('{ArrowRight}')`. Si un 500 abre además el diálogo global de error del cliente, comprobar que no
es así (no es una mutación); si lo hiciera, informar antes de tocar `client.ts`.

- [ ] **Step 2: Comprobar que fallan**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/app/shell/UserMenu.color.test.tsx`
Expected: FAIL (no existe la opción ni `MSG_COLOR_NO_GUARDADO`).

- [ ] **Step 3: Implementar** — `UserMenu.tsx` completo:

```tsx
import { Check } from 'lucide-react'
import { useState } from 'react'
import { useNavigate } from 'react-router'
import { DropdownMenu as DropdownMenuPrimitive } from 'radix-ui'
import { CambiarPasswordDialog } from '@/modules/gestion/cuenta/CambiarPasswordDialog'
import {
  DropdownMenu, DropdownMenuContent, DropdownMenuItem, DropdownMenuRadioGroup, DropdownMenuSeparator, DropdownMenuSub,
  DropdownMenuSubContent, DropdownMenuSubTrigger, DropdownMenuTrigger,
} from '@/shared/ui/dropdown-menu'
import { useSession } from '@/shared/session/SessionProvider'
import { guardarColorCuenta } from '@/shared/tema/api'
import { baseDe, COLORES_CUENTA, colorDe, esColorCuenta } from '@/shared/tema/colores'
import { avisar } from '@/shared/ui/avisos'
import { useExportable } from '@/shared/ui/exportable'

// eslint-disable-next-line react-refresh/only-export-components -- texto del aviso, compartido con su test
export const MSG_COLOR_NO_GUARDADO = 'No se ha podido guardar el color. Inténtalo de nuevo.'

/** Muestra redonda de un color de la cuenta. El color va en `style` porque ES el dato que se enseña (la base de cada tema,
 *  de `COLORES_CUENTA`), no un color de la interfaz. */
function Muestra({ base }: { base: string }) {
  return <span aria-hidden className="size-3.5 shrink-0 rounded-full ring-1 ring-gris-borde" style={{ backgroundColor: base }} />
}

export function UserMenu() {
  const { sesion, logout, cambiarColor } = useSession()
  const navigate = useNavigate()
  const exportar = useExportable()
  // "Cambiar contraseña" es un diálogo sobre la vista actual (G6, calco del Stage modal): estado local, sin ruta.
  const [passwordAbierto, setPasswordAbierto] = useState(false)
  if (!sesion) return null
  const actual = colorDe(sesion.color)

  /** Color de la cuenta (spec 2026-12-18-color-cuenta): se aplica al momento y se guarda; si falla, vuelve al anterior. */
  const elegirColor = async (valor: string) => {
    if (!esColorCuenta(valor) || valor === actual) return
    const anterior = actual
    cambiarColor(valor)
    try {
      await guardarColorCuenta(valor)
    } catch {
      cambiarColor(anterior)
      avisar({ texto: MSG_COLOR_NO_GUARDADO, tipo: 'warn' })
    }
  }

  return (
    <>
      <DropdownMenu>
        <DropdownMenuTrigger className="flex cursor-pointer items-center gap-2.5 rounded-lg px-2 py-1 hover:bg-white/8">
          <img src="/user.png" alt="" className="h-7 w-7" />
          <span className="text-[12px] font-bold text-crema max-md:sr-only">Hola, {sesion.nombreUsuario}</span>
        </DropdownMenuTrigger>
        {/* Gestión (Técnicos y Logs) está en la columna desde la 0.9.14. */}
        <DropdownMenuContent align="end">
          <DropdownMenuItem disabled={!exportar} onSelect={() => exportar?.()}>Descargar CSV</DropdownMenuItem>
          <DropdownMenuItem onSelect={() => setPasswordAbierto(true)}>Cambiar contraseña</DropdownMenuItem>
          <DropdownMenuSub>
            <DropdownMenuSubTrigger>
              <Muestra base={baseDe(actual)} />
              Color de la cuenta
            </DropdownMenuSubTrigger>
            <DropdownMenuSubContent>
              <DropdownMenuRadioGroup value={actual} onValueChange={(v) => void elegirColor(v)}>
                {COLORES_CUENTA.map((c) => (
                  <DropdownMenuPrimitive.RadioItem
                    key={c.id}
                    value={c.id}
                    className="relative flex cursor-default items-center gap-2 rounded-sm px-2 py-1.5 text-sm outline-hidden select-none focus:bg-accent focus:text-accent-foreground"
                  >
                    <Muestra base={c.base} />
                    {c.nombre}
                    <DropdownMenuPrimitive.ItemIndicator className="ml-auto pl-3">
                      <Check aria-hidden className="size-4" />
                    </DropdownMenuPrimitive.ItemIndicator>
                  </DropdownMenuPrimitive.RadioItem>
                ))}
              </DropdownMenuRadioGroup>
            </DropdownMenuSubContent>
          </DropdownMenuSub>
          <DropdownMenuSeparator />
          <DropdownMenuItem onSelect={() => { logout(); navigate('/login', { replace: true }) }}>Cerrar Sesión</DropdownMenuItem>
        </DropdownMenuContent>
      </DropdownMenu>
      {/* Fuera del DropdownMenu: el menú se cierra al elegir y el diálogo sigue montado. Portal de Radix: no ocupa sitio en
          la barra (la campana y el botón siguen siendo hermanos directos, TopBar.test). */}
      <CambiarPasswordDialog abierto={passwordAbierto} onCerrar={() => setPasswordAbierto(false)} />
    </>
  )
}
```

(`textContent` de cada opción en el test es solo el nombre: la muestra y la ✓ no tienen texto. Si la ✓ de `lucide` añade
texto, ajustar el test a `toHaveAccessibleName`.)

- [ ] **Step 4: Comprobar que pasan, y lo de alrededor**

Run: `VITEST_MAX_WORKERS=3 npx vitest run src/app/shell src/shared && npx tsc -b && npx eslint src/app src/shared`
Expected: PASS (incluido `TopBar.test.tsx`), sin errores.

- [ ] **Step 5: Commit**

```bash
git add src/app/shell/UserMenu.tsx src/app/shell/UserMenu.color.test.tsx
git commit -m "feat(tema): «Color de la cuenta» en el menu de usuario"
```

---

### Task 6: Web · pruebas en el navegador (escritorio intacto, colores, móvil)

**Files:**
- Modify: `.../tests/local/apiFalsa.ts` (opción `color`)
- Create: `.../tests/local/colores-cuenta.spec.ts`

**Interfaces:**
- Consumes: todo lo anterior; `prepararApiFalsa(page, { color })`.

- [ ] **Step 1: Opción `color` en la API falsa**

En `prepararApiFalsa`, añadir `color?: string` a las opciones y meterlo en la sesión guardada:

```ts
  opciones: { panel?: 'abierto' | 'minimizado' | 'cerrado'; plegada?: boolean; nsys?: 'OK' | 'SIN_DATOS'; sesion?: keyof typeof SESIONES; pendientes?: PendientesFalsos; color?: string } = {},
```

```ts
  const { panel = 'cerrado', plegada = false, nsys = 'OK', sesion = 'admin', pendientes, color } = opciones
  const datosSesion = color === undefined ? SESIONES[sesion] : { ...SESIONES[sesion], color }
```

y pasar `datosSesion` en lugar de `SESIONES[sesion]` al `addInitScript`. Añadir también, antes del 404 final:

```ts
    if (ruta === '/api/usuarios/yo/color' && route.request().method() === 'PUT') return route.fulfill({ status: 204 })
```

- [ ] **Step 2: `tests/local/colores-cuenta.spec.ts`**

```ts
import { expect, test } from '@playwright/test'
import { esperarCarga, prepararApiFalsa } from './apiFalsa'

// Color de la cuenta (spec 2026-12-18-color-cuenta). Solo local:
// `npx playwright test -c playwright.local.config.ts colores-cuenta`. Las capturas quedan en test-results para mirarlas.
const COLORES = [
  ['verde', 'rgb(30, 59, 47)'],
  ['petroleo', 'rgb(14, 58, 64)'],
  ['granate', 'rgb(74, 30, 42)'],
  ['berenjena', 'rgb(51, 33, 63)'],
  ['grafito', 'rgb(42, 46, 53)'],
] as const

for (const [color, rgb] of COLORES) {
  test(`${color}: barra, pestaña activa y botón principal toman su color`, async ({ page }, info) => {
    await prepararApiFalsa(page, { color })
    await page.goto('/clientes')
    await esperarCarga(page)
    await expect(page.locator('html')).toHaveAttribute('data-tema', color)
    await expect(page.getByRole('banner')).toHaveCSS('background-color', rgb)
    await expect(page.getByRole('navigation', { name: 'Sub-navegación' }).locator('a[aria-current="page"]')).toHaveCSS('background-color', rgb)
    await page.screenshot({ path: info.outputPath(`${color}.png`) })
  })
}

test('azul: sin data-tema y la barra es la de siempre', async ({ page }) => {
  await prepararApiFalsa(page)
  await page.goto('/clientes')
  await esperarCarga(page)
  await expect(page.locator('html')).not.toHaveAttribute('data-tema', /.*/)
  await expect(page.getByRole('banner')).toHaveCSS('background-color', 'rgb(0, 18, 50)')
})

test('elegir un color en el menú lo aplica sin recargar', async ({ page }) => {
  await prepararApiFalsa(page)
  await page.goto('/clientes')
  await esperarCarga(page)
  await page.getByRole('button', { name: /Hola, admin/ }).click()
  await page.getByRole('menuitem', { name: /Color de la cuenta/ }).click()
  await page.getByRole('menuitemradio', { name: 'Petróleo' }).click()
  await expect(page.getByRole('banner')).toHaveCSS('background-color', 'rgb(14, 58, 64)')
})

test.describe('en el móvil', () => {
  test.use({ viewport: { width: 390, height: 844 }, hasTouch: true })
  test('el submenú se abre al tocar y cabe en la pantalla', async ({ page }, info) => {
    await prepararApiFalsa(page)
    await page.goto('/clientes')
    await esperarCarga(page)
    await page.getByRole('button', { name: /Hola, admin/ }).tap()
    await page.getByRole('menuitem', { name: /Color de la cuenta/ }).tap()
    const sub = page.getByRole('menuitemradio', { name: 'Grafito' })
    await expect(sub).toBeVisible()
    const caja = await page.locator('[data-slot="dropdown-menu-sub-content"]').boundingBox()
    expect(caja).not.toBeNull()
    expect(caja!.x).toBeGreaterThanOrEqual(0)
    expect(caja!.x + caja!.width).toBeLessThanOrEqual(390)
    await page.screenshot({ path: info.outputPath('movil-submenu.png') })
    await sub.tap()
    await expect(page.getByRole('banner')).toHaveCSS('background-color', 'rgb(42, 46, 53)')
  })
})
```

(Si `/clientes` no tiene la pestaña activa en la columna para el admin, usar la ruta que use `escritorio-intacto` para
«con la columna abierta». Si el enlace activo no lleva `aria-current="page"`, localizarlo por la clase `bg-azul-noche`.)

- [ ] **Step 3: Correr las locales**

Run: `npx playwright test -c playwright.local.config.ts colores-cuenta movil-base`
Expected: todo OK. Mirar las capturas de `test-results/` (los 5 colores y el submenú del móvil) con la herramienta de leer
imágenes y comprobar que no hay texto ilegible ni nada fuera de sitio.

- [ ] **Step 4: Escritorio intacto (0 píxeles)**

La referencia de `main` 1.12.0 ya existe en `C:/Users/dev/Documents/capturas-escritorio/v1.12.0`:

```bash
ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.12.0 npx playwright test -c playwright.local.config.ts escritorio-intacto
```

Expected: todas OK a 0 píxeles. Si falla alguna, abrir el diff: con la cuenta en azul **no** puede cambiar nada.

- [ ] **Step 5: Commit**

```bash
git add tests/local/apiFalsa.ts tests/local/colores-cuenta.spec.ts
git commit -m "test(tema): colores de la cuenta en el navegador y en el movil"
```

---

### Task 7: E2E de preprod, CHANGELOG y documentación

**Files:**
- Create: `C:/Users/dev/Documents/wt/web-tema-cuenta/tests/e2e/color-cuenta.spec.ts`
- Modify: `C:/Users/dev/Documents/wt/web-tema-cuenta/CHANGELOG.md`
- Modify: `C:/Users/dev/Documents/wt/docs-tema-cuenta/docs/modulos/usuarios-y-roles.md`
- Create: `C:/Users/dev/Documents/wt/docs-tema-cuenta/docs/decisiones/2026-12-18-color-de-la-cuenta.md`

- [ ] **Step 1: E2E de preprod** — copiar la estructura de `tests/e2e/horario-tecnico.spec.ts` (letrero de PREPRODUCCIÓN
antes de escribir nada, `credenciales`, `serial`, `afterAll` que deja todo como estaba):

```ts
import { expect, test } from '@playwright/test'
import { credenciales } from './credenciales.ts'

/**
 * Color de la cuenta (spec 2026-12-18-color-cuenta). Solo contra PREPRODUCCIÓN (letrero). ESCRIBE el color de la cuenta de
 * E2E_USER: lo cambia a verde desde el menú, comprueba que se guarda (recargar, otra pestaña, volver a entrar) y que el login
 * es azul. afterAll lo deja en azul (NULL) por la API.
 */
test.describe.configure({ mode: 'serial' })
test.use({ storageState: { cookies: [], origins: [] } })

const LETRERO_PRE = 'PREPRODUCCIÓN · datos de prueba'
const VERDE = 'rgb(30, 59, 47)'
const AZUL = 'rgb(0, 18, 50)'

test('el color elegido sigue a la cuenta y el login es azul', async ({ page, context }) => {
  const { usuario, clave } = credenciales('E2E_USER', 'E2E_PASS')
  await page.goto('/login')
  await expect(page.getByText(LETRERO_PRE)).toBeVisible()
  await expect(page.locator('html')).not.toHaveAttribute('data-tema', /.*/)
  await page.getByLabel('Usuario').fill(usuario)
  await page.getByLabel('Contraseña').fill(clave)
  await page.getByRole('button', { name: 'Entrar' }).click()
  await page.getByRole('button', { name: new RegExp(`Hola, ${usuario}`) }).click()
  await page.getByRole('menuitem', { name: /Color de la cuenta/ }).click()
  const guardado = page.waitForResponse((r) => r.url().endsWith('/api/usuarios/yo/color') && r.request().method() === 'PUT')
  await page.getByRole('menuitemradio', { name: 'Verde bosque' }).click()
  expect((await guardado).status()).toBe(204)
  await expect(page.getByRole('banner')).toHaveCSS('background-color', VERDE)

  await page.reload()
  await expect(page.getByRole('banner')).toHaveCSS('background-color', VERDE)
  const otra = await context.newPage()
  await otra.goto('/')
  await expect(otra.getByRole('banner')).toHaveCSS('background-color', VERDE)
  await otra.close()

  await page.getByRole('button', { name: new RegExp(`Hola, ${usuario}`) }).click()
  await page.getByRole('menuitem', { name: 'Cerrar Sesión' }).click()
  await expect(page.locator('html')).not.toHaveAttribute('data-tema', /.*/)
  await expect(page.locator('body')).not.toHaveCSS('background-color', VERDE)
  await page.getByLabel('Usuario').fill(usuario)
  await page.getByLabel('Contraseña').fill(clave)
  await page.getByRole('button', { name: 'Entrar' }).click()
  await expect(page.getByRole('banner')).toHaveCSS('background-color', VERDE)
})

test.afterAll(async ({ playwright }, testInfo) => {
  const usuario = process.env.E2E_USER, password = process.env.E2E_PASS
  if (!usuario || !password) return
  const ctx = await playwright.request.newContext({ baseURL: testInfo.project.use.baseURL as string })
  const login = await ctx.post('/api/auth/login', { data: { usuario, password } })
  const { token } = (await login.json()) as { token: string }
  const r = await ctx.put('/api/usuarios/yo/color', { data: { color: 'azul' }, headers: { Authorization: `Bearer ${token}` } })
  expect(r.status()).toBe(204)
  await ctx.dispose()
})
```

(Ajustar las etiquetas del login y el texto del letrero a los que usen las otras E2E; `AZUL` se usa si se comprueba la
barra antes de elegir. No se corre aquí: se corre en el turno de preprod.)

Run: `npx tsc -b && npx eslint tests`
Expected: sin errores.

- [ ] **Step 2: CHANGELOG de la web** — entrada arriba, **sin número** (se pone al reservarla), con el formato de las de
debajo:

```markdown
## [Sin publicar] — Color de la cuenta

- Cada persona elige el color de su cuenta en «Hola, …» › «Color de la cuenta»: azul marino, verde bosque, petróleo,
  granate, berenjena o grafito. Cambia la barra, la pestaña activa de la columna, los botones y la fila seleccionada; los
  colores de estado de las filas no cambian. Sirve para distinguir cuentas en un PC compartido.
- Se guarda en la cuenta (servidor): sale igual en cualquier PC y en el móvil. Sin elegir, azul. El login siempre es azul.
- Servidor: columna `Usuario.COLOR` (`sql/migracion-color-cuenta.sql`, va antes del servidor), `color` en el login y
  `PUT /api/usuarios/yo/color`.
```

Commit en la web:

```bash
git add tests/e2e/color-cuenta.spec.ts CHANGELOG.md
git commit -m "test(tema): E2E de preprod del color de la cuenta y CHANGELOG"
```

- [ ] **Step 3: Documentación (raíz, `wt/docs-tema-cuenta`)**

En `docs/modulos/usuarios-y-roles.md`, una sección «Color de la cuenta» con: qué es, la columna `COLOR`, el login, la ruta
`PUT /api/usuarios/yo/color` (solo el propio, 422) y este diagrama:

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

`docs/decisiones/2026-12-18-color-de-la-cuenta.md` (formato de `2026-12-16-horario-por-periodos.md`): contexto (PCs
compartidos), decisión (en el servidor por cuenta; cada uno el suyo; repetidos permitidos; azul por defecto; solo tokens de
marca), alternativas descartadas (localStorage por navegador: no sigue a la cuenta; asignado por el admin; modo oscuro) y
consecuencias (columna nueva aditiva; el escritorio en azul no cambia).

```bash
cd /c/Users/dev/Documents/wt/docs-tema-cuenta
git add docs/modulos/usuarios-y-roles.md docs/decisiones/2026-12-18-color-de-la-cuenta.md docs/superpowers/plans/2026-12-18-color-cuenta.md
git commit -m "docs(tema): color de la cuenta en usuarios-y-roles, decision y plan"
```

- [ ] **Step 4: Comprobación final de la web**

Run: `cd /c/Users/dev/Documents/wt/web-tema-cuenta && VITEST_MAX_WORKERS=3 npm run check`
Expected: lint y tsc limpios; vitest con, como mucho, el fallo conocido de `PedidosFiltros` («<2 caracteres»).
