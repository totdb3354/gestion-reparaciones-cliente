# 1.2.0 — ya no está ocultas y color de RESERVADO — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ocultar por defecto (tabla y contadores) las filas de Pedidos/Simulador que ya no están, con un interruptor; y colorear la etiqueta RESERVADO de Stock según el aviso de su reserva.

**Architecture:** Web React/TS (`gestion-reparaciones-web`) y servidor Spring (`gestion-reparaciones-servidor`), submódulos del repo raíz. Parte A es un filtro en `PedidosPage` antes de todo lo que cuenta. Parte B: el servidor añade `reserva.aviso` reutilizando `VistaFilas`; la web reutiliza `partesAviso`/`lineasAviso`.

**Tech Stack:** Java 17 + Maven (Bash, `mvn` en PATH), Spring Boot, springdoc; React + Vitest + Testing Library + MSW; openapi-typescript.

**Spec:** [docs/superpowers/specs/2026-12-03-ya-no-esta-y-color-reservado-design.md](../specs/2026-12-03-ya-no-esta-y-color-reservado-design.md)

## Global Constraints

- Versión **1.2.0** (servidor y web). SemVer X.Y.Z.
- Ramas: `dev_stock_reservados_de_pedido` en web y raíz (ya existen, con el cambio 1.1.1); en el servidor, crearla desde `main`. Nada de merge, push ni tags sin confirmación del usuario.
- Commits sin `Co-Authored-By`. `git add` con rutas concretas.
- En la web hay un cambio ajeno sin commitear en `src/modules/taller/asignaciones/admin.test.tsx`: no tocarlo ni añadirlo.
- Vitest/npm desde **PowerShell con `C:` mayúscula** (`Set-Location "C:\Users\dev\Documents\ProgramaReparaciones\gestion-reparaciones-web"`); con `c:` o `/c/` falla con «failed to find the runner». Maven desde Bash.
- Fallo preexistente conocido: `PedidosFiltros.test.tsx` › «con menos de 2 caracteres no hay búsqueda aunque pase la espera» (falla ya en `main`).
- Datos de tests y docs inventados (repos públicos). Textos de la UI en español, exactos como en este plan.
- Colores: los de la celda de Pedidos (`TONO_PARTE` y `FONDO` de `CeldaImei.tsx`); azul de reserva `#1565C0` sobre `#E3F2FD` con borde `#90CAF9`.

---

### Task 1: Web · ocultar «ya no está» en Pedidos y Simulador

**Files:**
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/filas.ts` (nueva `yaNoEsta`, junto a `esPendiente`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/estado.ts` (`verYaNoEsta: boolean`, inicial `false`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/PedidosPage.tsx`
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/AyudaPedidos.tsx` (una línea)
- Test: `filas.test.ts`, `PedidosPage.test.tsx` (o un fichero nuevo `PedidosYaNoEsta.test.tsx` siguiendo el patrón de `PedidosRango.test.tsx`/`PedidosSimulador.test.tsx`), `PedidosAyuda.test.tsx`

**Interfaces:**
- Produces: `export const yaNoEsta = (f: FilaVista): boolean => estadoPantalla(f) === 'NO_PENDIENTE' && !(f.canal === 'SIMULADOR' && !!f.imei)`

- [x] **Step 1: Tests que fallan.**
  - `filas.test.ts`: `yaNoEsta` → true para `fila({ estado: 'NO_PENDIENTE' })` (ShippyPro) y para `fila({ estado: 'NO_PENDIENTE', canal: 'SIMULADOR', imei: null })`; false para Simulador NO_PENDIENTE con IMEI, PENDIENTE, ENVIADA, HISTORICO y una cancelada (`marca: 'CANCELADO'`).
  - Página (vista Pedidos): con 3 filas del periodo (una pendiente sin IMEI, una NO_PENDIENTE sin IMEI, una enviada): apagado, la tabla no tiene la NO_PENDIENTE y los contadores dicen «2 filas» y «1 sin IMEI»; el interruptor `role="switch"` de nombre «Ver las que ya no están (1)» está; al pulsarlo sale la fila «Ya no está en ShippyPro» y los contadores dicen «3 filas» y «2 sin IMEI». Con una búsqueda de 2+ caracteres (respuesta de la API con esas filas), la NO_PENDIENTE sale con el interruptor apagado. Sin ninguna NO_PENDIENTE, no hay interruptor.
  - Vista Simulador: una línea «Ya no está en el Simulador» (NO_PENDIENTE sin IMEI) se oculta; una «IMEI en el Simulador» (NO_PENDIENTE con IMEI) se ve.
  - Ayuda: `getByText(/Ver las que ya no están/)`.
- [x] **Step 2: Ver que fallan** (PowerShell, `npx vitest run <ficheros>`).
- [x] **Step 3: Implementación.**
  - `filas.ts`: `yaNoEsta` (javadoc: «1.2.0: «Ya no está en ShippyPro» o «Ya no está en el Simulador»; las del Simulador con IMEI están terminadas y no cuentan»).
  - `estado.ts`: `verYaNoEsta` en el tipo (con comentario) y `false` en el inicial.
  - `PedidosPage.tsx`: renombrar el actual `filas` (lo que sale de `partes`/`recibidas`) a `filasTodas`; `const nYaNoEsta = useMemo(() => filasTodas.filter(yaNoEsta).length, [filasTodas])`; `const filas = useMemo(() => (buscando || e.verYaNoEsta ? filasTodas : filasTodas.filter((f) => !yaNoEsta(f))), [buscando, e.verYaNoEsta, filasTodas])`. Todo lo que hoy usa `filas` sigue usando `filas`. Añadir `e.verYaNoEsta` a `clave` de la vista fija. El interruptor, junto a los de la barra de filtros (mismo marcado que «Ver también lo que no cuenta como stock» de `StockTelefonosPage.tsx`: botón `role="switch"` con `aria-checked`, pista gris/verde), texto «Ver las que ya no están» + ` (${nYaNoEsta})`; se pinta solo si `nYaNoEsta > 0 || e.verYaNoEsta`, y no mientras se busca.
  - `AyudaPedidos.tsx`: «Las filas que ya no están en ShippyPro o en el Simulador (sin IMEI) no salen ni cuentan: «Ver las que ya no están» las enseña. Buscando, salen siempre.»
- [x] **Step 4: Ver que pasan**, y `npx vitest run src/modules/telefonos/pedidos` (solo el fallo preexistente conocido), `npm run typecheck`, `npm run lint`.
- [x] **Step 5: Commit:** `feat(pedidos): las filas que ya no estan se ocultan por defecto, con interruptor y contadores al dia (1.2.0)`

---

### Task 2: Servidor · el aviso de la reserva en Stock

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/nsys/AvisoReserva.java`
- Modify: `nsys/ReservaMovil.java` (campo `@Schema(nullable = true) AvisoReserva aviso`, último)
- Modify: `pedidos/VistaFilas.java` (método público `vistasDe(List<FilaPedido>)` que delega en el privado `vistas`)
- Modify: `pedidos/ReservasParaStock.java` y `pedidos/FilasDAO.java` (`reservasParaStock`)
- Test: `pedidos/ReservasParaStockTest.java`, `nsys/StockTelefonosControllerTest.java`

**Interfaces:**
- Produces: `public record AvisoReserva(@Schema(nullable = true) String nivel, @Schema(nullable = true) String motivo, @Schema(nullable = true) String sim, boolean na, boolean ms, @Schema(nullable = true) String dato) {}`; `ReservaMovil(pedido, cliente, canal, desde, aviso)`. JSON: `reserva.aviso: { nivel, motivo, sim, na, ms, dato } | null`.

- [x] **Step 1: Leer** `VistaFilas.vistas`, `FilasDAO.conReservaOEsperando` (devuelve `FilaPedido` completas de las filas vivas con reserva o esperando) y `ReservasParaStock`.
- [x] **Step 2: Tests que fallan.**
  - `ReservasParaStockTest`: el método estático de mapeo recibe además una `FilaVista` (o nivel/motivo/detalle) y construye `aviso`: con `nivel = "OK"`, sin motivo y `detalle` con `na = true` → `aviso` con `na = true`; con `nivel = "MAL"`, `motivo = "COLOR"`, `dato = "Rojo"` → esos valores; con `nivel = null` o OK sin motivo ni sim/na/ms → `aviso` nulo.
  - `StockTelefonosControllerTest`: el JSON de una reserva con aviso trae `reserva.aviso.na = true`.
  - Ajustar las construcciones existentes de `ReservaMovil` en tests al quinto argumento.
- [x] **Step 3: Implementación.**
  - `AvisoReserva` (javadoc: «1.2.0: el aviso de la fila de Pedidos de una reserva, para colorear RESERVADO en Stock; los trabajos van en MovilStock.trabajos»).
  - `VistaFilas.vistasDe(List<FilaPedido> filas)`: público, devuelve `vistas(filas)`.
  - `ReservasParaStock`: inyecta `VistaFilas`. `porClave()`: filas = `dao.conReservaOEsperando()` filtradas a `imeiReservado` no vacío e `imei` vacío (las de `SQL_RESERVAS_PARA_STOCK`); vistas = `vistaFilas.vistasDe(filas)`; por cada una, `ReservaMovil` con el mapeo de hoy + `aviso` de su vista; clave `NsysDAO.claveCruce(imeiReservado)`; con un IMEI en dos filas, la de `reservadaEn` más antigua. Si así `FilasDAO.reservasParaStock()`/`SQL_RESERVAS_PARA_STOCK` quedan sin uso, borrarlos con su test; si `conReservaOEsperando` no trae `asociadaEn`/`plataforma`, usar la consulta que sí lo traiga (documentar la elección en el informe).
  - `aviso`: nulo si `nivel` nulo, o si `nivel = OK`, sin motivo y sin sim/na/ms; si no, `new AvisoReserva(nivel, motivo, d?.sim, d?.na, d?.ms, d?.dato)`.
- [x] **Step 4:** `mvn -q test -Dtest='ReservasParaStockTest,StockTelefonosControllerTest,VistaFilasTest,RolesStockTelefonosTest'` y después `mvn -q test` completo (contrato; deja `target/openapi.json`).
- [x] **Step 5: Commit:** `feat(stock-telefonos): la reserva trae el aviso de su fila de Pedidos (1.2.0)`

---

### Task 3: Web · tipos y color de RESERVADO

**Files:**
- Modify: `gestion-reparaciones-web/api/openapi.json` (copia de `../gestion-reparaciones-servidor/target/openapi.json`), `src/shared/api/schema.d.ts` (`npm run api:types:offline`)
- Modify: `src/modules/telefonos/pedidos/filas.ts` (firmas con `Pick`)
- Modify: `src/modules/telefonos/stock/modelo.ts` (`tonoReserva`, `tituloReserva` con frases), `src/modules/telefonos/stock/columnas.tsx`
- Modify: `src/modules/telefonos/test/fabrica.ts` si hace falta
- Test: `src/modules/telefonos/stock/modelo.test.ts`, `src/modules/telefonos/stock/columnas.test.tsx`

**Interfaces:**
- Consumes: `MovilStock.reserva.aviso` (Task 2).
- Produces: `export type AvisoFila = Pick<FilaVista, 'nivel' | 'motivo' | 'detalle' | 'skuMovil'>` en `pedidos/filas.ts`; `partesAviso`, `lineasAviso`, `textoMotivo`, `textoMotivoCorto` y `esRoja` reciben `AvisoFila`. En `stock/modelo.ts`: `avisoDeReserva(m: MovilStock): AvisoFila | null` (de `m.reserva.aviso` + `m.trabajos` como `detalle.trabajos`) y `tonoReserva(m): 'rojo' | 'naranja' | 'ambar' | null` (el más fuerte de `partesAviso`; null = azul).

- [x] **Step 1: Tipos:** copiar el openapi y regenerar; comprobar `aviso` en `ReservaMovil`.
- [x] **Step 2: Tests que fallan** (`columnas.test.tsx`, con un reservado `DE_PEDIDO`): con `aviso: { nivel: 'OK', motivo: null, sim: null, na: true, ms: false, dato: null }` la etiqueta tiene la clase de texto ámbar de `TONO_PARTE.ambar` y su `title` contiene «grado n/a: NSYS no le da grado»; `nivel: 'MAL', motivo: 'COLOR'` → naranja; `nivel: 'MAL', motivo: 'MODELO'` → rojo; `aviso: null` → azul (`text-[#1565C0]`). `modelo.test.ts`: `tonoReserva` en esos cuatro casos y con un trabajo abierto en `m.trabajos` y sin aviso → ámbar.
- [x] **Step 3: Implementación.** En `columnas.tsx` la etiqueta toma texto y fondo según el tono (los de la celda de Pedidos: importar `TONO_PARTE` y `FONDO` de `../pedidos/CeldaImei` o moverlos a `filas.ts` si importar el componente crea un ciclo; borde del mismo tono suave); `tituloReserva` añade al final las frases de `lineasAviso(avisoDeReserva(m))`.
- [x] **Step 4:** `npx vitest run src/modules/telefonos`, `npm run typecheck`, `npm run lint`.
- [x] **Step 5: Commit:** `feat(stock-telefonos): RESERVADO coge el color del aviso de su reserva (1.2.0)`

---

### Task 4: Versión 1.2.0, docs y comprobación completa

**Files:** `gestion-reparaciones-web/package.json`, `package-lock.json`, `CHANGELOG.md`; raíz `docs/modulos/pedidos.md`, este plan.

- [x] **Step 1:** `npm version 1.2.0 --no-git-tag-version` (PowerShell).
- [x] **Step 2: CHANGELOG:** sustituir la entrada `## [1.1.1] …` (no se publicó) por `## [1.2.0] - 2026-12-03 — Pedidos sin lo que ya no está; RESERVADO con el color de su aviso`, con tres puntos: Pedidos/Simulador ocultan «ya no está» (interruptor, contadores, buscando salen); Stock RESERVADO solo en «Pedidos realizados» (lo de la 1.1.1); RESERVADO coge el color del aviso (servidor 1.2.0 manda `reserva.aviso`).
- [x] **Step 3: `docs/modulos/pedidos.md`:** un párrafo de «ya no está» ocultas y la frase del color de RESERVADO; en la tabla de versiones, la fila `1.1.1` pasa a `1.2.0` con los tres cambios. Sin datos de la empresa.
- [x] **Step 4:** `mvn -q test` (servidor) y `npm run check` (web, PowerShell). Solo puede fallar el preexistente conocido.
- [x] **Step 5: Commits:** web `chore: version 1.2.0 (ya no esta ocultas y color de RESERVADO)`; raíz `docs: 1.2.0, ya no esta ocultas y color de RESERVADO` (con este plan marcado).
- [x] **Step 6:** Parar: merge, push, tag y preprod los confirma el usuario.
