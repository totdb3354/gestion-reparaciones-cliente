# Pantalla rota como etiqueta del IMEI — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** sustituir la línea «Pantalla rota» del formulario de glass (versión del 21/12, rama `dev_captura_taller`) por una
etiqueta del IMEI que el de glass pone desde el menú de su asignación, que ve el técnico de la reparación, que logística
cambia o quita, y que se cierra sola al poner una pantalla.

**Spec:** `docs/superpowers/specs/2026-12-23-pantalla-rota-etiqueta-design.md` (raíz, worktree `wt/docs-captura-taller`). Léela
entera antes de empezar: las reglas de §3 y las columnas de §4 son literales.

**Architecture:** tabla nueva `Pantalla_rota` con su DAO; una ruta `PUT /api/reparaciones/asignaciones/{idRep}/pantalla-rota`;
`ReparacionResumen.pantallaRota` en las listas de asignaciones abiertas; cierre en el guardado de reparaciones. En la web:
etiqueta en Pendientes, Asignaciones y formulario de reparación; opciones en `opcionesPendiente` y `MenuAsignacion`; filtro en
Asignaciones. Se quita todo lo de la versión del 21/12 (columnas, rutas, línea del formulario, borrador, guardado al terminar).

**Tech Stack:** Spring Boot 3.3 / Java 17 / JdbcTemplate / MariaDB; React 19 + TS, Tailwind v4, TanStack Query, openapi-fetch,
MSW, Vitest, Playwright.

## Global Constraints

- Worktrees: servidor `C:\Users\dev\Documents\wt\servidor-captura-taller`, web `C:\Users\dev\Documents\wt\web-captura-taller`,
  raíz `C:\Users\dev\Documents\wt\docs-captura-taller`. Ramas `dev_captura_taller` / `docs_captura_taller`. No tocar otras
  carpetas ni ramas.
- Commits **sin** `Co-Authored-By`. No hacer merge a `main`, ni tags, ni push (lo hace el controlador).
- Repos públicos: nada de nombres de técnicos ni datos de la empresa en código, tests o docs.
- Maven: `export JAVA_HOME=/c/Users/dev/tools/jdk-17; export PATH=/c/Users/dev/tools/apache-maven-3.9.16/bin:$JAVA_HOME/bin:$PATH`.
- **En el PC solo los tests de lo tocado** (las suites completas corren en GitHub): servidor con `mvn -q test -Dtest='…'`; web con
  `VITEST_MAX_WORKERS=3 npx vitest run <ficheros>`, `npx eslint <ficheros tocados>` y `npx tsc -b` una vez al final.
- Textos de la interfaz, literales: «Pantalla rota · en glass», «Pantalla rota · al abrir», «Pantalla rota en glass»,
  «Pantalla rota al abrir», «Cambiar a rota en glass», «Cambiar a rota al abrir», «Quitar pantalla rota», filtro «Pantalla rota».
- Colores de la etiqueta: azul neutro (los de la línea del 21/12 en `PantallaRota.tsx`: navy/azul suave), nunca rojo.
- Controles del ERP (menús contextuales y hoja «⋯» existentes); nada de `<select>` nativo.
- Móvil: sin anchos fijos (o con `max-md:`); la etiqueta puede partirse en dos líneas.
- Tipos: `type PantallaRota = 'GLASS' | 'ABRIR'` (enum Java `PantallaRota { GLASS, ABRIR }` ya existe en
  `model/PantallaRota.java`: se reutiliza).

---

### Task 1: Servidor — tabla, DAO y cierre al poner pantalla

**Files:**
- Modify: `sql/crear_bd.sql` (quitar `PANTALLA_ROTA`, `PANTALLA_ROTA_TEC` y `fk_rep_pantalla_rota_tec` de `Reparacion`; crear
  `Pantalla_rota` como en la spec §4, después de `Reparacion`, `Tecnico` y `Usuario`)
- Rewrite: `sql/migracion-captura-taller.sql` (cabecera: aditiva, idempotente con `CREATE TABLE IF NOT EXISTS`; vista previa
  `SELECT COUNT(*) AS YA_HAY_TABLA` de `information_schema.TABLES`; el `CREATE TABLE`; comprobación de columnas; vuelta atrás
  comentada `DROP TABLE Pantalla_rota;`. Un bloque aparte, comentado y marcado «SOLO PREPROD», que quita las 2 columnas y la FK
  de la versión del 21/12 de `Reparacion`)
- Modify: `docs/schema.md` (tabla nueva; quitar las 2 columnas)
- Create: `src/main/java/com/reparaciones/servidor/dao/PantallaRotaDAO.java`
- Create: `src/main/java/com/reparaciones/servidor/model/MarcaPantalla.java`
- Modify: `src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java` (quitar los métodos y el SQL de la versión del 21/12)
- Modify: `src/main/java/com/reparaciones/servidor/service/GuardadoReparacion.java` (cierre)
- Delete: `src/test/java/com/reparaciones/servidor/dao/ReparacionDAOPantallaRotaTest.java`
- Test: `src/test/java/com/reparaciones/servidor/dao/PantallaRotaDAOTest.java`,
  `src/test/java/com/reparaciones/servidor/service/GuardadoReparacionPantallaRotaTest.java`

**Interfaces (Produces):**
```java
public record MarcaPantalla(int idPr, String imei, PantallaRota tipo, Integer idTecCargado) {}

@Repository public class PantallaRotaDAO {
  public PantallaRotaDAO(JdbcTemplate jdbc)
  /** La marca ABIERTA del IMEI, si hay. */
  public Optional<MarcaPantalla> abierta(String imei)
  /** A quién se carga (spec §3): AG = idRep si empieza por "AG", si no la AG abierta más antigua del IMEI.
   *  GLASS → su ID_TEC; ABRIR → su ENTREGADO_POR; sin AG → null. */
  public Integer tecnicoCargado(String imei, String idRep, PantallaRota tipo)
  /** Inserta una ABIERTA o actualiza la abierta (TIPO, ID_TEC_CARGADO, ID_USU_PUESTA, PUESTA_AT = NOW()). */
  public void poner(String imei, PantallaRota tipo, Integer idTecCargado, int idUsu)
  /** La abierta pasa a QUITADA (ID_USU_QUITADA, QUITADA_AT = NOW()). true si había. */
  public boolean quitar(String imei, int idUsu)
  /** La abierta pasa a CERRADA (ID_REP_CIERRE, CERRADA_AT = NOW()). true si había. */
  public boolean cerrar(String imei, String idRepCierre)
}
```
`GuardadoReparacion` recibe `PantallaRotaDAO` y `LogDAO` por constructor (añadir al final de los parámetros) y, **después**
de guardar con éxito en `insertarCompleta` y `guardarFilaIndividual`, si alguna fila guardada lleva un componente cuyo
`Componente.TIPO` empieza por `lcd` (ignorando mayúsculas; nueva o reutilizada) llama a `cerrar(imei, idRepR)` y, si devolvió
true, registra en `Log_Actividad` la acción `PANTALLA_ROTA` con `IMEI: …, ASIGNACION: …, <tipo> → cerrada por <R…>`. Mira
cómo saben hoy esos métodos el `TIPO` del componente (si solo tienen `idCom`, léelo con una consulta al `Componente`; añade
el método al DAO que toque). Ajusta todos los `new GuardadoReparacion(...)` de los tests (busca con grep).

- [ ] Paso 1: tests del DAO que fallan (con `JdbcTemplate` simulado, como el resto de tests de DAO): `poner` sin abierta hace
  INSERT y con abierta UPDATE; `quitar`/`cerrar` filtran `ESTADO = 'ABIERTA'` y devuelven si cambió algo; `tecnicoCargado` con
  AG en la asignación, con A (busca la AG abierta más antigua), GLASS → `ID_TEC`, ABRIR → `ENTREGADO_POR`, sin AG → null.
- [ ] Paso 2: implementar DAO y modelo; SQL y migración; quitar lo de la versión del 21/12 en `ReparacionDAO`.
- [ ] Paso 3: tests de `GuardadoReparacion`: con pieza `LCD…` cierra y deja log; con `lcd` reutilizada cierra; con otra pieza
  no llama a `cerrar`; sin marca abierta (`cerrar` → false) no deja log.
- [ ] Paso 4: implementar el cierre. Correr `mvn -q test -Dtest='PantallaRotaDAOTest,GuardadoReparacion*Test,ReparacionDAO*Test'`
  y compilar los tests (`mvn -q test-compile`).
- [ ] Paso 5: commit `feat(glass): pantalla rota como marca del IMEI (tabla, DAO y cierre al poner pantalla)`.

### Task 2: Servidor — ruta PUT, permisos, log, avisos y `pantallaRota` en las listas

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/controller/ReparacionController.java` (quitar las 4 rutas de la versión del
  21/12 y su `PantallaRotaRequest`; añadir la nueva)
- Modify: `src/main/java/com/reparaciones/servidor/model/ReparacionResumen.java` (`@Schema(nullable = true) private
  PantallaRota pantallaRota;` con getter/setter, como los demás campos)
- Modify: `src/main/java/com/reparaciones/servidor/dao/ReparacionDAO.java` (subconsulta
  `(SELECT pr.TIPO FROM Pantalla_rota pr WHERE pr.IMEI = r.IMEI AND pr.ESTADO = 'ABIERTA' LIMIT 1) AS PANTALLA_ROTA` en
  `ASIGNACION_SELECT`, en la SELECT de las asignaciones de glass (`getAsignacionesGlass`) y en la de `getAsignacionById`; el
  `RESUMEN_MAPPER` la lee solo si la columna existe, como ya hace con otras columnas opcionales, o pon `NULL AS PANTALLA_ROTA`
  en las otras SELECT que usan el mismo mapper)
- Modify: `docs/api_contract.md`
- Modify: `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java`
- Rewrite: `src/test/java/com/reparaciones/servidor/controller/ReparacionControllerPantallaRotaTest.java`

**Interfaces:**
- Consumes: `PantallaRotaDAO` (Task 1).
- Produces: `PUT /api/reparaciones/asignaciones/{idRep}/pantalla-rota`, cuerpo `record PantallaRotaRequest(PantallaRota tipo)`
  (`tipo` nullable), respuesta 204; `ReparacionResumen.pantallaRota` (`"GLASS" | "ABRIR" | null` en el JSON).

Reglas (spec §3): busca la asignación (`getAsignacionById` o el método que ya usan las rutas de asignación); 404 si no existe;
422 si es pulido (`AP…`) o tiene `FECHA_FIN`; técnico → 403 si no es `AG…` o su `ID_TEC` no es el del usuario; logística y
admin pasan. Lee `abierta(imei)`: si `tipo == null` → `quitar`; si el tipo es el mismo que el abierto → nada (204, sin log);
si no → `poner(imei, tipo, tecnicoCargado(imei, idRep, tipo), idUsu)`. Log `PANTALLA_ROTA` solo si cambió, con
`IMEI: …, ASIGNACION: …, <antes> → <después>` (textos `sin marca`, `rota en glass`, `rota al abrir`). Después, el aviso en
directo que ya usan las rutas de asignación del mismo controlador (mira `entrega-glass` / `llegada`) para que las listas se
refresquen. Usa el mismo patrón de roles/dueño que esas rutas.

- [ ] Paso 1: tests del controlador que fallan: 404, 422 pulido, 422 cerrada, 403 técnico en A, 403 técnico en AG ajena, técnico
  en su AG pone GLASS (llama a `poner` con el cargado de `tecnicoCargado`), logística en A pone ABRIR, mismo tipo → sin
  `poner` ni log, `null` → `quitar` y log, cambio de tipo → log `rota en glass → rota al abrir`.
- [ ] Paso 2: implementar; quitar las rutas viejas.
- [ ] Paso 3: `pantallaRota` en `ReparacionResumen` y en las SELECT; test del mapper o de la SELECT (que el SQL contiene la
  subconsulta) en un test de DAO existente o nuevo.
- [ ] Paso 4: contrato OpenAPI (la ruta nueva, sin las viejas, y el campo) y `docs/api_contract.md`.
- [ ] Paso 5: `mvn -q test -Dtest='ReparacionControllerPantallaRotaTest,OpenApiContractTest,ReparacionDAO*Test,PantallaRotaDAOTest'`.
- [ ] Paso 6: commit `feat(glass): ruta PUT de pantalla rota y la marca en las listas de asignaciones`.

### Task 3: Web — quitar la línea del formulario de glass y tipos de la API

**Files:**
- Modify: `api/openapi.json` (a mano, igual que lo deja el servidor de Task 2: quitar las 4 rutas viejas y sus esquemas;
  añadir la `PUT` con su `PantallaRotaRequest` y `pantallaRota` en `ReparacionResumen`, enum `GLASS`/`ABRIR`, nullable)
- Regenerate: `src/shared/api/schema.d.ts` con `npm run -s api:types:offline`
- Modify: `src/shared/api/client.ts` (exporta `PantallaRota` si lo hacía; ajusta)
- Delete: `src/modules/taller/formulario/PantallaRota.tsx`, `PantallaRota.test.tsx`, `estado.pantallaRota.test.ts`
- Modify: `src/modules/taller/formulario/FormularioReparacion.tsx`, `VistaMovilFormulario.tsx`, `estado.ts`, `api.ts`,
  `borrador.ts`, `useGuardado.ts`, `test/handlers.ts` y sus tests (`FormularioReparacion.test.tsx`, `api.test.tsx`,
  `borrador.test.ts`, `estado.edicion.test.ts`, `useGuardado.test.tsx`): quitar todo lo de `pantallaRota`
  (`MARCAR_PANTALLA_ROTA`, `PANTALLA_ROTA_GUARDADA`, `pantallaRotaOriginal`, `pantallaRotaAlTerminar`, el PATCH al terminar,
  el GET de la marca, el campo del borrador, la edición desde Historial). **Conserva** lo de la 1.17.2 en `useGuardado.ts`
  (`resolverDudosos` y sus tests): solo sale el bloque de la marca.

Comprueba con `git diff origin/main -- src/modules/taller/formulario` al acabar que del formulario solo queda lo que añade la
Task 4 (la etiqueta) y nada de la versión del 21/12.

- [ ] Paso 1: openapi.json + schema.d.ts.
- [ ] Paso 2: quitar el código y los tests de la versión del 21/12.
- [ ] Paso 3: `npx tsc -b`; `VITEST_MAX_WORKERS=3 npx vitest run src/modules/taller/formulario`.
- [ ] Paso 4: commit `refactor(glass): fuera la linea de pantalla rota del formulario de glass (pasa a etiqueta del IMEI)`.

### Task 4: Web — etiqueta, menús y filtro

**Files:**
- Create: `src/modules/taller/componentes/EtiquetaPantallaRota.tsx` (+ test): recibe `pantallaRota: PantallaRota | null`,
  pinta nada si es null; si no, «Pantalla rota · en glass» o «Pantalla rota · al abrir», con el estilo de las otras etiquetas de
  la fila (mira la de «Urgente»/«Llegó» en `pendientes/PartesTarjeta.tsx` y en `componentes/CeldaImeiPendiente.tsx`) y colores
  azul neutro.
- Modify: Pendientes — tarjeta del móvil (`pendientes/PartesTarjeta.tsx`) y fila del escritorio (donde salen «Urgente» y
  «Llegó»), en las dos pestañas (Reparaciones y Glass).
- Modify: Asignaciones — la celda donde salen las etiquetas de la fila (`asignaciones/columnas.tsx` o
  `componentes/CeldaImeiPendiente.tsx`, la que use Asignaciones).
- Modify: formulario de reparación — la etiqueta bajo la cabecera (`formulario/CabeceraFormulario.tsx` o donde el formulario ya
  tenga los datos de la asignación; en la vista del móvil también). El dato sale de la asignación (`ReparacionResumen` de
  `GET /asignaciones/{idRep}`), no de una llamada nueva.
- Modify: `src/modules/taller/lib/opcionesPendiente.ts` (+ test): claves nuevas `'pantallaGlass' | 'pantallaAbrir' |
  'quitarPantalla'`, solo con `glass === true`, la asignación `AG…` y `rep.idTec === idTec`: sin marca → «Pantalla rota en
  glass» y «Pantalla rota al abrir»; con `GLASS` → «Cambiar a rota al abrir» y «Quitar pantalla rota»; con `ABRIR` →
  «Cambiar a rota en glass» y «Quitar pantalla rota».
- Modify: `src/modules/taller/pendientes/PendientesPage.tsx` (las acciones de esas claves)
- Modify: `src/modules/taller/api.ts` (o el `api.ts` del módulo donde vivan las mutaciones de asignación, junto a la de
  entrega a glass): `useMarcarPantallaRota()` → `PUT` con `{ tipo }`, invalida las mismas consultas que la entrega a glass.
- Modify: `src/modules/taller/asignaciones/MenuAsignacion.tsx` (+ test): las mismas opciones (mismo texto según la marca) en
  filas `A…` y `AG…`, no en pulidos; solo se monta para logística/admin, como el resto del menú.
- Modify: `src/modules/taller/asignaciones/filtros.ts` y `BarraFiltros.tsx` (+ test): filtro «Pantalla rota» (solo las filas
  con `pantallaRota != null`), siguiendo el patrón de los filtros existentes.
- Modify: `src/modules/taller/formulario/test/handlers.ts` / handlers de MSW que hagan falta para la `PUT`.

- [ ] Paso 1: tests que fallan (opciones por caso, etiqueta, menú de logística, filtro, etiqueta en el formulario).
- [ ] Paso 2: implementar.
- [ ] Paso 3: `npx eslint` de los ficheros tocados; vitest de los ficheros de test tocados y de `src/modules/taller/pendientes`,
  `src/modules/taller/asignaciones`, `src/modules/taller/formulario`; `npx tsc -b`.
- [ ] Paso 4: prueba visual del escritorio sin marcas a 0 px: copia temporal de `playwright.local.config.ts` en el puerto
  5299 con `reuseExistingServer: false`, `ESCRITORIO_REF=C:/Users/dev/Documents/capturas-escritorio/v1.18.0 npx playwright test
  -c <copia> escritorio-intacto`; borra la copia. Si alguna pantalla cambia, avisa (no actualices referencias).
- [ ] Paso 5: commit `feat(glass): etiqueta de pantalla rota, opciones en los menus y filtro en Asignaciones`.

### Task 5: E2E, CHANGELOG y documentación

**Files:**
- Rewrite: `tests/e2e/pantalla-rota.spec.ts` (web). Reutiliza de la versión actual las utilidades de datos (`imeiSintetico`,
  `loteGlass`, `glassConStock`, la limpieza de `afterAll`, `credenciales`, `entrar`). Flujo: el técnico (`TEC_USER`) tiene una
  AG de un IMEI sintético y una A del mismo IMEI (créala por la API del supertécnico como hace `loteGlass`); desde Pendientes ›
  Glass, menú de la fila (clic derecho en escritorio) → «Pantalla rota en glass» → la etiqueta «Pantalla rota · en glass» sale
  en la AG y en la A (Pendientes › Reparaciones); logística (`E2E_USER`) por la API: `PUT` ABRIR → la etiqueta cambia; `PUT null`
  → desaparece; vuelve a marcar y guarda por la API una reparación del IMEI con una pieza `lcd…` (o el formulario) → la marca ya
  no sale. Un test a 390 px: la etiqueta en la tarjeta y la opción en la hoja «⋯», sin desplazamiento lateral. En el móvil la
  lista son tarjetas (`article`), no filas: localiza con `page.locator('tr, article').filter({ hasText: imei })`.
- Modify: `CHANGELOG.md` (web): reescribe la entrada de arriba (la de «Glass: pantalla rota») con el comportamiento nuevo; el
  número se deja como está (lo pone el controlador al fusionar).
- Modify (raíz): `docs/modulos/estadisticas.md` y `docs/modulos/taller-asignaciones.md`: sección «Pantalla rota» con las
  reglas, un diagrama Mermaid del flujo (glass marca → etiqueta en las asignaciones del IMEI → logística borra la AG o quita la
  marca → reparación con `lcd…` → cerrada) y la decisión del 23/12 (por qué etiqueta del IMEI y no línea del formulario).

- [ ] Paso 1: E2E (no se puede correr contra preprod hasta desplegar: que compile con `npx tsc -b` y pase eslint).
- [ ] Paso 2: CHANGELOG y docs.
- [ ] Paso 3: commits `test(e2e): pantalla rota como etiqueta del IMEI` (web) y `docs(glass): pantalla rota como etiqueta del
  IMEI` (raíz).
