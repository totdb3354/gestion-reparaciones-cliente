# Ventas · Simulador fase 2 · Entrega 1 («picar») — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Con el interruptor `ventas.simulador.escribir` encendido, logística trabaja en el ERP todos los pedidos abiertos de
«Registro actividad» (menos reventa) en una vista de bloques: pica el IMEI, escribe una nota, da el OK y pone un pedido en espera; el
ERP lo vuelca a la hoja (L, M con color, R) y avisa si alguien cambió en la hoja algo del ERP. Apagado, todo sigue como la 1.5.5.

**Architecture:** Mixta (spec §3). Las líneas siguen siendo `Pedido_fila` (canal `SIMULADOR`: reserva, celda, avisos, marcas e
historial sin cambios). Lo nuevo nace en el paquete `ventas` (servidor) y en `modules/ventas` (web): cabecera del pedido
(`Venta_pedido`), estado de cada línea frente a la hoja (`Venta_linea`, que hace de cola de volcado), un participante de la lectura
del Simulador (`pedidos` llama a una interfaz propia; `ventas` la implementa, así `pedidos` no depende de `ventas`), el volcador que
escribe en Sheets y la vista de bloques.

**Tech Stack:** Java 17 + Spring Boot (JdbcTemplate, MariaDB 11.6+, READ COMMITTED), API REST de Google Sheets v4 por HTTP con la
cuenta de servicio de `nsys.drive.credenciales`, JUnit 5 + Mockito (DAO con `JdbcTemplate` simulado). Web: React + TypeScript,
TanStack Query, openapi-fetch (tipos de `src/shared/api/schema.d.ts`), Vitest + Testing Library.

**Spec:** `docs/superpowers/specs/2026-12-14-ventas-simulador-registro-design.md` (decisiones §2, lectura §4, escritura §5,
pantallas §6, fallos §7). Prototipo: `docs/superpowers/specs/assets/2026-12-14-ventas-simulador-bloques-prototipo.html`.

## Global Constraints

- Ramas `dev_ventas_simulador` en servidor y web (cada una en su worktree, `Documents/wt/servidor-ventas-simulador` y
  `Documents/wt/web-ventas-simulador`); la raíz, `docs_ventas_simulador_fase2`. Commits **sin** línea `Co-Authored-By`.
  Nada de merge, push ni tags sin el OK de Imad.
- Interruptor `ventas.simulador.escribir` (`false` por defecto). Apagado: **ningún** cambio de comportamiento respecto a la 1.5.5
  (misma lectura de un solo cliente, vista de solo lectura, 409 `MSG_SIMULADOR`, nada se escribe en la hoja).
- `ventas.simulador.excluidos`: lista separada por comas de clientes que no entran (reventa). Comparación sin mayúsculas ni
  espacios alrededor.
- El OK válido en la hoja es el texto `OK` **con fondo de color** (ni blanco ni negro): el ERP escribe `OK` y fondo `#B6D7A8`.
- La R se escribe solo si estaba vacía, con `dd/MM/yyyy HH:mm:ss`, hora de Madrid (`ImportadorNsys.MADRID`).
- El ERP **no** escribe la fecha de factura (E), ni B, C, I, J, K, ni de la N en adelante.
- Nunca se registra en el log un id de hoja, un cliente ni un IMEI: solo clases de excepción, ids de fila del ERP y cantidades.
- Cada escritura en la hoja relee y comprueba antes; si la celda no tiene el último valor que vio el ERP, no escribe y deja la
  línea en conflicto.
- Migraciones aditivas (`IF NOT EXISTS`), con su copia en `crear_bd.sql` y un test que compare las dos.
- Rol `LOGISTICA` en todo lo nuevo (`@PreAuthorize("hasRole('LOGISTICA')")`).
- Textos de la web en español de España, con «comillas latinas»; sin nombres de clientes en el código ni en los tests (datos
  inventados: «Cliente Uno SL», «Marketplace B2B SL»).
- Versión: **1.6.0** (sube el número de la web aunque el interruptor quede apagado en producción).

## Desviaciones de la spec (decididas al planificar, 14/12)

1. **Sin tabla `Venta_volcado`.** La cola es `Venta_linea`: cada línea guarda lo que el ERP quiere en la L y la M (`L_ERP`,
   `OK_ERP`) y `PENDIENTE_DESDE` (no nulo = falta volcar). Es idempotente (siempre se escribe el último estado deseado) y no puede
   duplicar escrituras. Spec §8 queda así.
2. **La nota de la L se escribe con su botón** (✎ en la línea), no tecleando texto en la celda del IMEI: `CeldaImei` solo admite
   15 cifras y es la de Pedidos; tocarla arriesga Pedidos. Spec §6 «si no hay IMEI, se escribe una nota» queda así.
3. **Complementos** (GLS, 12M10, caja): se guardan en `Venta_complemento` (se reescriben en cada lectura) solo para enseñarlos.

## Estructura de ficheros

**Servidor** (`gestion-reparaciones-servidor`):

| Fichero | Qué hace |
|---|---|
| `sql/migracion-ventas-simulador.sql` (nuevo) | Tablas `Venta_pedido`, `Venta_linea`, `Venta_complemento` |
| `sql/crear_bd.sql` | Las mismas tablas |
| `src/main/java/.../pedidos/ParticipanteSimulador.java` (nuevo) | Interfaz que `LecturaSimulador` llama antes de planificar y después de aplicar |
| `.../pedidos/SincroSimulador.java` | Varios clientes (filtro) y emparejamiento hoja→fila en el plan |
| `.../pedidos/LecturaSimulador.java` | Lee columnas opcionales, usa el filtro, llama al participante |
| `.../pedidos/FilasController.java` | Con fase 2 encendida deja IMEI, validación y marca en filas del Simulador y avisa al participante |
| `.../ventas/AjustesVentas.java` (nuevo) | Los ajustes `ventas.simulador.*` y el filtro de clientes |
| `.../ventas/EstadoLinea.java` (nuevo) | Lo que el ERP sabe de una línea frente a la hoja (record) |
| `.../ventas/ComparadorHoja.java` (nuevo, puro) | Decide, línea a línea, qué ve el plan, qué se adopta y qué es conflicto |
| `.../ventas/VentasDAO.java` (nuevo) | SQL de `Venta_pedido`, `Venta_linea`, `Venta_complemento` |
| `.../ventas/SincroVentas.java` (nuevo) | Implementa `ParticipanteSimulador`: cabeceras, líneas, conflictos, complementos |
| `.../ventas/HojaEscritura.java` (nuevo) | Cliente de escritura de Sheets (alcance `spreadsheets`) |
| `.../ventas/PlanVolcado.java` (nuevo, puro) | Qué escribir en qué fila, o por qué no |
| `.../ventas/Volcador.java` + `TareaVolcado.java` (nuevos) | La pasada de volcado y su `@Scheduled` |
| `.../ventas/VentasSimuladorController.java` (nuevo) | `/api/ventas/simulador/**` |
| `.../ventas/PedidoVentaVista.java`, `LineaVentaVista.java`, peticiones (nuevos) | Lo que ve la web |

**Web** (`gestion-reparaciones-web`):

| Fichero | Qué hace |
|---|---|
| `src/modules/ventas/simulador/api.ts` (nuevo) | Hooks de `/api/ventas/simulador` |
| `src/modules/ventas/simulador/bloques.ts` (nuevo, puro) | Recuentos, filtros y avisos de un bloque |
| `src/modules/ventas/simulador/VistaSimulador.tsx` (nuevo) | Barra, bloques y estado del volcado |
| `src/modules/ventas/simulador/CabeceraPedidoVenta.tsx` (nuevo) | Cabecera plegable con chips y menú ⋮ |
| `src/modules/ventas/simulador/LineasPedidoVenta.tsx` (nuevo) | Tabla de líneas con `CeldaImei`, OK, nota, estado y conflicto |
| `src/modules/telefonos/pedidos/PedidosPage.tsx` | Con fase 2, la vista «Simulador» es `VistaSimulador` |
| `src/shared/api/schema.d.ts` | Tipos regenerados |

---

## Tareas del servidor

### Task 1: Tablas de ventas (migración + `crear_bd.sql` + test)

**Files:**
- Create: `gestion-reparaciones-servidor/sql/migracion-ventas-simulador.sql`
- Modify: `gestion-reparaciones-servidor/sql/crear_bd.sql` (al final, tras las tablas de Pedidos)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/ventas/DdlVentasTest.java`

**Interfaces:**
- Produces: tablas `Venta_pedido(ID_VENTA, ORDER_ID UNIQUE, …)`, `Venta_linea(ID_FILA PK, …)`, `Venta_complemento`.

- [ ] **Step 1: Write the failing test**

```java
package com.reparaciones.servidor.ventas;

import org.junit.jupiter.api.Test;

import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

/** La migracion de ventas y crear_bd.sql dicen lo mismo (con los espacios juntados y sin «IF NOT EXISTS»), y la migracion solo anade. */
class DdlVentasTest {

    private static final String MIGRACION = "migracion-ventas-simulador.sql";

    private static String fichero(String nombre) throws Exception {
        return Files.readString(Path.of("sql", nombre), StandardCharsets.UTF_8);
    }

    private static String junto(String texto) {
        return texto.replaceAll("(?m)^--.*$", "").replace("IF NOT EXISTS ", "").replaceAll("\\s+", " ").strip();
    }

    private static String crear(String sql, String tabla) {
        String j = junto(sql);
        int desde = j.indexOf("CREATE TABLE " + tabla + " (");
        assertTrue(desde >= 0, tabla);
        return j.substring(desde, j.indexOf(");", desde) + 2);
    }

    @Test void lasTresTablasSonIgualesEnLaMigracionYEnCrearBd() throws Exception {
        for (String t : new String[]{"Venta_pedido", "Venta_linea", "Venta_complemento"})
            assertEquals(crear(fichero(MIGRACION), t), crear(fichero("crear_bd.sql"), t), t);
    }

    @Test void laMigracionSoloAnadeYSePuedeRepetir() throws Exception {
        String m = fichero(MIGRACION);
        assertTrue(!m.matches("(?is).*\\b(DROP|DELETE|TRUNCATE|ALTER TABLE \\w+ (DROP|MODIFY))\\b.*"), "solo anade");
        assertEquals(3, m.split("CREATE TABLE IF NOT EXISTS").length - 1);
    }

    @Test void laLineaApuntaALaFilaYAlPedido() throws Exception {
        String l = crear(fichero(MIGRACION), "Venta_linea");
        assertTrue(l.contains("PRIMARY KEY (ID_FILA)"));
        assertTrue(l.contains("FOREIGN KEY (ID_FILA) REFERENCES Pedido_fila (ID_FILA) ON DELETE CASCADE"));
        assertTrue(l.contains("FOREIGN KEY (ID_VENTA) REFERENCES Venta_pedido (ID_VENTA)"));
        assertTrue(l.contains("KEY idx_venta_linea_pendiente (PENDIENTE_DESDE)"));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

Run (en `gestion-reparaciones-servidor`): `mvn -q test -Dtest=DdlVentasTest`
Expected: FAIL (`NoSuchFileException: sql/migracion-ventas-simulador.sql`).

- [ ] **Step 3: Write the migration** (`sql/migracion-ventas-simulador.sql`)

```sql
-- 1.6.0 Ventas · Simulador fase 2, entrega 1 (spec 2026-12-14-ventas-simulador-registro-design.md, plan entrega 1).
-- Solo añade tablas: la 1.5.5 sigue funcionando sobre esta base. Antes: /usr/local/sbin/backup-erp.sh. Se puede volver a ejecutar.

-- Cabecera de un pedido del «Registro actividad» (un Order id).
CREATE TABLE IF NOT EXISTS Venta_pedido (
    ID_VENTA        INT          NOT NULL AUTO_INCREMENT,
    ORDER_ID        VARCHAR(30)  NOT NULL COMMENT 'Columna A del Registro',
    CLIENTE         VARCHAR(150) NOT NULL COMMENT 'Columna F, tal cual',
    FECHA           DATE         NULL     COMMENT 'Columna D',
    LINEA_FACT      VARCHAR(10)  NULL     COMMENT 'Columna B (la manda la hoja)',
    FORMA_PAGO      VARCHAR(40)  NULL     COMMENT 'Columna C (la manda la hoja)',
    ORIGEN          VARCHAR(12)  NOT NULL COMMENT 'ERP, MARKETPLACE, WEB u HOJA',
    ID_MARKETPLACE  VARCHAR(60)  NULL     COMMENT 'Columna N de la primera fila, si la hay',
    FACTURADO_EN    DATE         NULL     COMMENT 'Columna E (fecha de factura); NULL = abierto',
    EN_ESPERA_EN    DATETIME     NULL     COMMENT 'Cuando se puso en espera; NULL = no',
    EN_ESPERA_USU   INT          NULL,
    NOTA            VARCHAR(200) NULL,
    VISTO_EN        DATETIME     NOT NULL COMMENT 'Ultima lectura en la que salio',
    UPDATED_AT      TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_VENTA),
    UNIQUE KEY uk_venta_pedido_order (ORDER_ID),
    CONSTRAINT fk_venta_pedido_espera_usu FOREIGN KEY (EN_ESPERA_USU) REFERENCES Usuario (ID_USU) ON DELETE SET NULL
);

-- Lo que el ERP sabe de una linea de movil frente a la hoja. Hace de cola de volcado: PENDIENTE_DESDE no nulo = falta escribir.
CREATE TABLE IF NOT EXISTS Venta_linea (
    ID_FILA          INT          NOT NULL,
    ID_VENTA         INT          NOT NULL,
    SKU              VARCHAR(60)  NOT NULL COMMENT 'Para la huella: pedido + SKU + orden',
    ORDEN_SKU        INT          NOT NULL COMMENT 'Orden entre las lineas del mismo pedido y SKU en la hoja (1 = la primera)',
    L_HOJA           VARCHAR(60)  NULL     COMMENT 'Ultimo valor de la L que vio o escribio el ERP',
    OK_HOJA          TINYINT(1)   NOT NULL DEFAULT 0 COMMENT 'Ultimo valor de la M (OK) que vio o escribio el ERP',
    L_ERP            VARCHAR(60)  NULL     COMMENT 'Lo que el ERP quiere en la L (IMEI o nota); NULL = el ERP no la ha tocado',
    OK_ERP           TINYINT(1)   NULL     COMMENT 'Lo que el ERP quiere en la M; NULL = el ERP no la ha tocado',
    OK_EN            DATETIME     NULL     COMMENT 'Hora del OK puesto en el ERP (va a la R)',
    OK_USU           INT          NULL,
    PENDIENTE_DESDE  DATETIME     NULL     COMMENT 'NULL = volcado; si no, desde cuando falta escribir',
    INTENTOS         INT          NOT NULL DEFAULT 0,
    ULTIMO_ERROR     VARCHAR(200) NULL,
    CONFLICTO_EN     DATETIME     NULL     COMMENT 'Cambiada en el Simulador: cuando se vio; NULL = sin conflicto',
    CONFLICTO_HOJA   VARCHAR(60)  NULL     COMMENT 'Lo que habia en la hoja (L, o «OK»/«» si fue la M)',
    CONFLICTO_COL    CHAR(1)      NULL     COMMENT 'L o M',
    AVISO_PRECIO     VARCHAR(250) NULL     COMMENT 'Nota de la celda G si es el aviso de tarifa',
    PRECIO           DECIMAL(10,2) NULL    COMMENT 'Columna J (la manda la hoja)',
    PRIMARY KEY (ID_FILA),
    KEY idx_venta_linea_venta (ID_VENTA),
    KEY idx_venta_linea_pendiente (PENDIENTE_DESDE),
    CONSTRAINT fk_venta_linea_fila FOREIGN KEY (ID_FILA) REFERENCES Pedido_fila (ID_FILA) ON DELETE CASCADE,
    CONSTRAINT fk_venta_linea_venta FOREIGN KEY (ID_VENTA) REFERENCES Venta_pedido (ID_VENTA),
    CONSTRAINT fk_venta_linea_ok_usu FOREIGN KEY (OK_USU) REFERENCES Usuario (ID_USU) ON DELETE SET NULL
);

-- Lineas que no son moviles (GLS24, GLS72, 12M10, BoxIphoneSmall): solo para enseñarlas. Se reescriben en cada lectura.
CREATE TABLE IF NOT EXISTS Venta_complemento (
    ID_VENTA  INT           NOT NULL,
    ORDEN     INT           NOT NULL COMMENT 'Orden en el pedido (fila de la hoja)',
    SKU       VARCHAR(60)   NOT NULL,
    CANTIDAD  INT           NULL,
    PRECIO    DECIMAL(10,2) NULL,
    PRIMARY KEY (ID_VENTA, ORDEN),
    CONSTRAINT fk_venta_complemento_venta FOREIGN KEY (ID_VENTA) REFERENCES Venta_pedido (ID_VENTA) ON DELETE CASCADE
);

-- Comprobacion: las tres tablas existen (debe dar 3).
SELECT COUNT(*) AS tablas_ventas FROM information_schema.TABLES
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME IN ('Venta_pedido', 'Venta_linea', 'Venta_complemento');
```

- [ ] **Step 4: Copy the three `CREATE TABLE` (with `IF NOT EXISTS` removed) to the end of `sql/crear_bd.sql`**, under a comment
  `-- ── Ventas · Simulador fase 2 (1.6.0) ──`.

- [ ] **Step 5: Run the test**

Run: `mvn -q test -Dtest=DdlVentasTest` → Expected: PASS (3 tests).

- [ ] **Step 6: Commit**

```bash
git add sql/migracion-ventas-simulador.sql sql/crear_bd.sql src/test/java/com/reparaciones/servidor/ventas/DdlVentasTest.java
git commit -m "feat(ventas): tablas Venta_pedido, Venta_linea y Venta_complemento (1.6.0)"
```

---

### Task 2: `SincroSimulador` con varios clientes y emparejamiento hoja→fila

Hoy el plan solo mira un cliente y no dice qué línea de la hoja quedó con qué fila del ERP. `ventas` necesita las dos cosas.

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/pedidos/SincroSimulador.java`
- Test: `src/test/java/com/reparaciones/servidor/pedidos/SincroSimuladorTest.java` (añadir casos)

**Interfaces:**
- Produces:
  - `public interface FiltroClientes { boolean incluye(String cliente); static FiltroClientes uno(String cliente); static FiltroClientes todosMenos(java.util.Collection<String> excluidos); }` (anidada en `SincroSimulador`).
  - `public static Plan de(List<Linea> lineas, List<FilaPedido> existentes, FiltroClientes filtro, LocalDate hoy, int diasEntrada, int primeraFila, LocalDate fechaMasAntigua)`.
  - `Plan` gana dos campos finales: `Map<Integer, Integer> emparejadas` (fila de la hoja → `ID_FILA`) con las líneas que quedaron con una fila existente (incluida la regla A, mismo IMEI), y `Map<String, Integer> filaDeNueva` (`pedido + "#" + posicion` de cada fila de `insertar` → fila de la hoja de la que sale). `LecturaSimulador` casa `filaDeNueva` con los ids que obtiene tras insertar.
  - Las sobrecargas de hoy (`String cliente`) siguen y delegan con `FiltroClientes.uno(cliente)`; cliente nulo o en blanco = plan vacío, como hoy.

- [ ] **Step 1: Write the failing tests** (añadir a `SincroSimuladorTest`)

```java
    @Test void conTodosMenosEntranLosPedidosDeVariosClientesYNoLosExcluidos() {
        LocalDate hoy = LocalDate.of(2026, 12, 14);
        List<SincroSimulador.Linea> lineas = List.of(
                new SincroSimulador.Linea(10, "6605", hoy, "Marketplace B2B SL", "i14esim128RojoA100", ""),
                new SincroSimulador.Linea(11, "6606", hoy, "Cliente Uno SL", "i15esim512VerdeA", ""),
                new SincroSimulador.Linea(12, "6607", hoy, "Reventa BV", "i13128RosaA100", "359000000000001"));
        SincroSimulador.Plan p = SincroSimulador.de(lineas, List.of(),
                SincroSimulador.FiltroClientes.todosMenos(List.of(" reventa bv ")), hoy, 14, 0, LocalDate.MIN);
        assertEquals(List.of("6605", "6606"), p.insertar().stream().map(FilaPedido::pedido).toList());
        assertEquals(Map.of("6605#1", 10, "6606#1", 11), p.filaDeNueva());
    }

    @Test void elPlanDiceQueFilaDeLaHojaQuedoConQueFila() {
        LocalDate hoy = LocalDate.of(2026, 12, 14);
        FilaPedido viva = new FilaPedido(7, hoy, "Cliente Uno SL", "i14esim128RojoA100", null, "6606", hoy,
                SincroSimulador.ORIGEN, Canal.SIMULADOR, 1, null);
        FilaPedido cerrada = new FilaPedido(8, hoy, "Cliente Uno SL", "i14esim128RojoA100", "359000000000002", "6606", hoy,
                SincroSimulador.ORIGEN, Canal.SIMULADOR, 2, LocalDateTime.of(2026, 12, 14, 9, 0));
        List<SincroSimulador.Linea> lineas = List.of(
                new SincroSimulador.Linea(20, "6606", hoy, "Cliente Uno SL", "i14esim128RojoA100", "Llega 29"),
                new SincroSimulador.Linea(21, "6606", hoy, "Cliente Uno SL", "i14esim128RojoA100", "359000000000002"));
        SincroSimulador.Plan p = SincroSimulador.de(lineas, List.of(viva, cerrada),
                SincroSimulador.FiltroClientes.todosMenos(List.of()), hoy, 14, 0, LocalDate.MIN);
        assertEquals(Map.of(20, 7, 21, 8), p.emparejadas());
    }

    @Test void conUnSoloClienteSigueComoAntes() {
        LocalDate hoy = LocalDate.of(2026, 12, 14);
        List<SincroSimulador.Linea> lineas = List.of(
                new SincroSimulador.Linea(10, "6605", hoy, "Marketplace B2B SL", "i14esim128RojoA100", ""),
                new SincroSimulador.Linea(11, "6606", hoy, "Cliente Uno SL", "i15esim512VerdeA", ""));
        assertEquals(List.of("6605"), SincroSimulador.de(lineas, List.of(), "Marketplace B2B SL", hoy, 14)
                .insertar().stream().map(FilaPedido::pedido).toList());
    }
```

- [ ] **Step 2: Run** `mvn -q test -Dtest=SincroSimuladorTest` → Expected: FAIL (no compila: `FiltroClientes`, `emparejadas`).

- [ ] **Step 3: Implement**

  1. Añadir a `SincroSimulador`:

```java
    /** Qué clientes del Registro entran. Sin mayusculas ni espacios alrededor. */
    public interface FiltroClientes {
        boolean incluye(String cliente);

        /** Solo ese cliente (fase 1). Nulo o en blanco: ninguno. */
        static FiltroClientes uno(String cliente) {
            if (cliente == null || cliente.isBlank()) return c -> false;
            String k = clave(cliente);
            return c -> c != null && clave(c).equals(k);
        }

        /** Todos menos esos (fase 2). Un cliente vacio nunca entra. */
        static FiltroClientes todosMenos(java.util.Collection<String> excluidos) {
            Set<String> fuera = new java.util.HashSet<>();
            for (String e : excluidos) if (e != null && !e.isBlank()) fuera.add(clave(e));
            return c -> c != null && !c.isBlank() && !fuera.contains(clave(c));
        }

        private static String clave(String c) {
            return c.strip().toLowerCase(Locale.ROOT);
        }
    }
```

  2. `record Plan(..., List<Integer> quitarImei, Map<Integer, Integer> emparejadas, Map<String, Integer> filaDeNueva)`; en `de(...)`
     crear los dos mapas (`LinkedHashMap`) y devolverlos en los tres `return new Plan(...)`. Junto a cada
     `insertar.add(nueva(l, pedido, pos, hoy))` (pedido nuevo y líneas sobrantes), `filaDeNueva.put(pedido + "#" + pos, l.fila())`.
  3. Nueva firma principal con `FiltroClientes filtro`; las de `String cliente` delegan:
     `if (cliente == null || cliente.isBlank()) return planVacio(); return de(lineas, existentes, FiltroClientes.uno(cliente), ...)`.
     En el paso 1 cambiar `if (l.cliente() == null || !l.cliente().strip().equalsIgnoreCase(cli)) continue;` por
     `if (!filtro.incluye(l.cliente())) continue;`.
  4. Apuntar el emparejamiento: en la regla A (`texto(sheet.get(i)).equals(f.imei())`) hacer
     `emparejadas.put(sheet.get(i).fila(), f.id())` antes de quitarla; y pasar `emparejadas` a `emparejarEnOrden`, que hace
     `Linea l = sheet.remove(0); FilaPedido f = filas.remove(0); emparejadas.put(l.fila(), f.id()); emparejar(l, f, ...)`.

- [ ] **Step 4: Run** `mvn -q test -Dtest='SincroSimulador*,LecturaSimulador*'` → Expected: PASS (los de antes también).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/SincroSimulador.java src/test/java/com/reparaciones/servidor/pedidos/SincroSimuladorTest.java
git commit -m "feat(pedidos): el plan del Simulador admite varios clientes y dice que linea quedo con que fila"
```

---

### Task 3: `ParticipanteSimulador` y la lectura de fase 2 en `LecturaSimulador`

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/pedidos/ParticipanteSimulador.java`
- Modify: `src/main/java/com/reparaciones/servidor/pedidos/LecturaSimulador.java`
- Test: `src/test/java/com/reparaciones/servidor/pedidos/LecturaSimuladorTest.java` (añadir)

**Interfaces:**
- Produces:

```java
package com.reparaciones.servidor.pedidos;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;

/** Quien trabaja las lineas del Simulador ademas de Pedidos (fase 2: el modulo de ventas). Pedidos no conoce a ventas: solo esta
 *  interfaz. Sin implementacion (o con {@link #fase2()} false) la lectura hace lo de la 1.5.5. */
public interface ParticipanteSimulador {

    /** Fase 2 encendida: lectura de todos los clientes menos {@link #excluidos()} y lineas editables desde el ERP. */
    boolean fase2();

    /** Clientes que no entran en fase 2 (reventa). */
    List<String> excluidos();

    /** Antes de planificar: devuelve las lineas como debe verlas el plan (las pendientes de volcar o en conflicto llevan en la L y
     *  la M lo que quiere el ERP, para que el plan no deshaga su cambio). Apunta los conflictos que vea. */
    List<SincroSimulador.Linea> antesDePlanificar(List<SincroSimulador.Linea> lineas, TablaHoja tabla, LocalDateTime ahora);

    /** Despues de aplicar: {@code filaAId} = fila de la hoja → ID_FILA (emparejadas e insertadas). Pone al dia cabeceras y lineas. */
    void despuesDeAplicar(List<SincroSimulador.Linea> lineas, Map<Integer, Integer> filaAId, TablaHoja tabla, LocalDateTime ahora);

    /** Una persona puso o quito el IMEI de una fila del Simulador desde el ERP (ya guardado). */
    void imeiPuesto(int idFila, String imei, Integer idUsu, LocalDateTime ahora);

    /** Sin modulo de ventas: nada cambia. */
    ParticipanteSimulador NINGUNO = new ParticipanteSimulador() {
        @Override public boolean fase2() { return false; }
        @Override public List<String> excluidos() { return List.of(); }
        @Override public List<SincroSimulador.Linea> antesDePlanificar(List<SincroSimulador.Linea> l, TablaHoja t, LocalDateTime a) { return l; }
        @Override public void despuesDeAplicar(List<SincroSimulador.Linea> l, Map<Integer, Integer> f, TablaHoja t, LocalDateTime a) {}
        @Override public void imeiPuesto(int idFila, String imei, Integer idUsu, LocalDateTime ahora) {}
    };
}
```

- Consumes: `SincroSimulador.FiltroClientes`, `Plan.emparejadas()` (Task 2).

- [ ] **Step 1: Write the failing tests** (`LecturaSimuladorTest`, con `ClienteSheets` y `FilasDAO` simulados como los casos de
  hoy y un `ParticipanteSimulador` simulado con Mockito):

```java
    @Test void conFase2LeeTodosLosClientesMenosLosExcluidosYLlamaAlParticipante() throws Exception {
        ParticipanteSimulador p = mock(ParticipanteSimulador.class);
        when(p.fase2()).thenReturn(true);
        when(p.excluidos()).thenReturn(List.of("Reventa BV"));
        when(p.antesDePlanificar(anyList(), any(), any())).thenAnswer(i -> i.getArgument(0));
        // tabla con 6605 (Marketplace B2B SL), 6606 (Cliente Uno SL) y 6607 (Reventa BV), todas con la L vacia y de hoy
        when(sheets.leerUltimas(any(), any(), any(), anyInt())).thenReturn(tabla(
                fila(10, "6605", "Marketplace B2B SL", "i14esim128RojoA100", ""),
                fila(11, "6606", "Cliente Uno SL", "i15esim512VerdeA", ""),
                fila(12, "6607", "Reventa BV", "i13128RosaA100", "")));
        LecturaSimulador l = lectura(p);  // ajuste pedidos.simulador.cliente = «Marketplace B2B SL»
        assertNull(l.pasada(AHORA));
        ArgumentCaptor<List<FilaPedido>> insertadas = ArgumentCaptor.forClass(List.class);
        verify(dao, times(2)).insertar(insertadas.capture());
        assertEquals(Set.of("6605", "6606"), insertadas.getAllValues().stream().flatMap(List::stream).map(FilaPedido::pedido).collect(toSet()));
        verify(p).despuesDeAplicar(anyList(), anyMap(), any(), eq(AHORA));
    }

    @Test void sinFase2NoLlamaAlParticipanteYSoloLeeElClienteDelAjuste() throws Exception {
        ParticipanteSimulador p = mock(ParticipanteSimulador.class);
        when(p.fase2()).thenReturn(false);
        when(sheets.leerUltimas(any(), any(), any(), anyInt())).thenReturn(tabla(
                fila(10, "6605", "Marketplace B2B SL", "i14esim128RojoA100", ""),
                fila(11, "6606", "Cliente Uno SL", "i15esim512VerdeA", "")));
        assertNull(lectura(p).pasada(AHORA));
        verify(p, never()).antesDePlanificar(anyList(), any(), any());
        verify(p, never()).despuesDeAplicar(anyList(), anyMap(), any(), any());
        ArgumentCaptor<List<FilaPedido>> insertadas = ArgumentCaptor.forClass(List.class);
        verify(dao).insertar(insertadas.capture());
        assertEquals("6605", insertadas.getValue().get(0).pedido());
    }

    @Test void conFase2LasColumnasDeVentasSonOpcionales() {
        assertTrue(LecturaSimulador.FORMATO.opcionales().containsAll(List.of("Linea facturación", "Forma de pago",
                "Fecha factura", "Precio", "IVA", "IMPORTE ADEUDADO")));
    }
```

  (Los ayudantes `tabla(...)`, `fila(...)` y `lectura(p)` siguen el patrón de los tests que ya hay en `LecturaSimuladorTest`:
  construyen un `TablaHoja` con las columnas `Order id, Fecha, Cliente, SKU, IMEI` y crean `LecturaSimulador` con el constructor
  de paquete nuevo del Step 3.)

- [ ] **Step 2: Run** `mvn -q test -Dtest=LecturaSimuladorTest` → Expected: FAIL (no compila).

- [ ] **Step 3: Implement in `LecturaSimulador`**
  1. `FORMATO` = `new FormatoHoja(List.of("Order id", "Fecha", "Cliente", "SKU", "IMEI"), List.of(COLUMNA_M, "Linea facturación",
     "Forma de pago", "Fecha factura", "Cantidad", "Precio", "IVA", "IMPORTE ADEUDADO"), 18)`. La S (solicitud web) no tiene
     cabecera: `ventas` la lee por posición (índice 18) en `TablaHoja.Fila.celdas()`. Para que la lectura la traiga, `FormatoHoja`
     gana el campo `int ultimaColumnaMinima` (18 = S), que `ClienteSheets.leer` usa como mínimo del ancho:
     `int ancho = Math.max(formato.ultimaColumnaMinima(), …máximo de las columnas encontradas…)`. El constructor de dos argumentos
     de `FormatoHoja` sigue y pone `ultimaColumnaMinima = 0`, así que los demás usos no cambian. Test en `ClienteSheetsTest`:
     con `ultimaColumnaMinima = 18` el rango pedido llega a la columna `S`.
  2. Constructor: añadir `ParticipanteSimulador participante` (Spring inyecta el bean de `ventas`; para que los tests y los
     contextos sin ventas sigan, `@Autowired(required = false)` en un setter o `ObjectProvider<ParticipanteSimulador>` con
     `getIfAvailable(() -> ParticipanteSimulador.NINGUNO)`). Mantener un constructor de paquete para los tests.
  3. `activo`: con `participante.fase2()` basta con `hoja` (el cliente del ajuste ya no es obligatorio).
  4. En `pasada`: tras leer, `boolean f2 = participante.fase2();`; si `f2`, `lineas = participante.antesDePlanificar(lineas, t, ahora)`.
     Guardar `t` en una variable para el paso final.
  5. En `aplicar`: el conjunto `pedidos` se filtra con el mismo `FiltroClientes` que el plan
     (`f2 ? FiltroClientes.todosMenos(participante.excluidos()) : FiltroClientes.uno(cliente)`), y se llama a
     `SincroSimulador.de(lineas, existentes, filtro, …)`.
  6. Al final de `aplicar` (antes de `return`), si `f2`: construir `Map<Integer, Integer> filaAId = new HashMap<>(plan.emparejadas())`;
     para las insertadas, con los `ids` (`pedido#posicion` → `ID_FILA`) que ya se calculan tras insertar:
     `for (var e : plan.filaDeNueva().entrySet()) { Integer id = ids.get(e.getKey()); if (id != null) filaAId.put(e.getValue(), id); }`
     y `participante.despuesDeAplicar(lineas, filaAId, t, ahora)` dentro de un `try/catch (RuntimeException)` que registra
     `log.warn("Pedidos: fallo de ventas tras leer el Simulador: {}", e.getClass().getSimpleName())` y añade el aviso
     `"No se pudo poner al dia Ventas"`.

- [ ] **Step 4: Run** `mvn -q test -Dtest='LecturaSimulador*,SincroSimulador*,ClienteSheets*'` → Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/ src/test/java/com/reparaciones/servidor/pedidos/
git commit -m "feat(pedidos): la lectura del Simulador llama a un participante y, en fase 2, lee todos los clientes menos los excluidos"
```

---

### Task 4: `AjustesVentas`, `EstadoLinea` y `ComparadorHoja` (puro)

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/ventas/AjustesVentas.java`
- Create: `src/main/java/com/reparaciones/servidor/ventas/EstadoLinea.java`
- Create: `src/main/java/com/reparaciones/servidor/ventas/ComparadorHoja.java`
- Test: `src/test/java/com/reparaciones/servidor/ventas/ComparadorHojaTest.java`

**Interfaces:**
- Produces:

```java
// AjustesVentas.java
package com.reparaciones.servidor.ventas;

@org.springframework.stereotype.Component
public class AjustesVentas {
    private final boolean escribir;
    private final java.util.List<String> excluidos;
    private final String marketplace;
    private final String hoja;
    private final String pestana;

    public AjustesVentas(@org.springframework.beans.factory.annotation.Value("${ventas.simulador.escribir:false}") boolean escribir,
                         @org.springframework.beans.factory.annotation.Value("${ventas.simulador.excluidos:}") String excluidos,
                         @org.springframework.beans.factory.annotation.Value("${pedidos.simulador.cliente:}") String marketplace,
                         @org.springframework.beans.factory.annotation.Value("${pedidos.simulador.hoja:}") String hoja,
                         @org.springframework.beans.factory.annotation.Value("${pedidos.simulador.pestana:Registro actividad}") String pestana) {
        this.escribir = escribir && hoja != null && !hoja.isBlank();
        this.excluidos = java.util.Arrays.stream(excluidos.split(",")).map(String::strip).filter(s -> !s.isEmpty()).toList();
        this.marketplace = marketplace == null ? "" : marketplace.strip();
        this.hoja = hoja;
        this.pestana = pestana;
    }
    public boolean escribir() { return escribir; }
    public java.util.List<String> excluidos() { return excluidos; }
    public String marketplace() { return marketplace; }
    public String hoja() { return hoja; }
    public String pestana() { return pestana; }
}
```

```java
// EstadoLinea.java — lo que el ERP sabe de una linea frente a la hoja (fila de Venta_linea)
package com.reparaciones.servidor.ventas;

import java.time.LocalDateTime;

public record EstadoLinea(int idFila, int idVenta, String orderId, String sku, int ordenSku,
                          String lHoja, boolean okHoja, String lErp, Boolean okErp, LocalDateTime okEn,
                          LocalDateTime pendienteDesde, int intentos, LocalDateTime conflictoEn, String conflictoHoja,
                          String conflictoCol) {
    public boolean pendiente() { return pendienteDesde != null; }
    public boolean enConflicto() { return conflictoEn != null; }
}
```

```java
// ComparadorHoja.java — sin Spring ni base de datos
package com.reparaciones.servidor.ventas;

public final class ComparadorHoja {
    /** Lo que la hoja dice de una linea en esta lectura. */
    public record Vista(String l, String m) {}
    /** Decision: {@code lPlan}/{@code mPlan} = lo que debe ver el plan de Pedidos; {@code adoptar} = el ERP toma lo de la hoja
     *  como ultimo visto (L_HOJA/OK_HOJA); {@code conflicto} = columna en conflicto («L» o «M»), null si no hay. */
    public record Decision(String lPlan, String mPlan, boolean adoptar, String conflicto, String conflictoHoja) {}

    public static boolean esOk(String m) { return m != null && m.strip().equalsIgnoreCase("ok"); }
    static String norm(String s) { return s == null ? "" : s.strip(); }

    public static Decision decidir(EstadoLinea e, Vista hoja) { /* Step 3 */ }
}
```

- [ ] **Step 1: Write the failing tests**

```java
package com.reparaciones.servidor.ventas;

import org.junit.jupiter.api.Test;

import java.time.LocalDateTime;

import static org.junit.jupiter.api.Assertions.*;

class ComparadorHojaTest {

    private static final LocalDateTime T = LocalDateTime.of(2026, 12, 14, 10, 0);

    private static EstadoLinea estado(String lHoja, boolean okHoja, String lErp, Boolean okErp, boolean pendiente, boolean conflicto) {
        return new EstadoLinea(1, 1, "6605", "i14esim128RojoA100", 1, lHoja, okHoja, lErp, okErp, null,
                pendiente ? T : null, 0, conflicto ? T : null, conflicto ? "359000000000009" : null, conflicto ? "L" : null);
    }

    @Test void sinTocarPorElErpSeAdoptaLoDeLaHojaSinConflicto() {
        var d = ComparadorHoja.decidir(estado("", false, null, null, false, false), new ComparadorHoja.Vista("359000000000001", "OK"));
        assertEquals("359000000000001", d.lPlan());
        assertEquals("OK", d.mPlan());
        assertTrue(d.adoptar());
        assertNull(d.conflicto());
    }

    @Test void pendienteDeVolcarElPlanVeLoDelErpYNoSeAdoptaNada() {
        var d = ComparadorHoja.decidir(estado("", false, "359000000000001", true, true, false), new ComparadorHoja.Vista("", ""));
        assertEquals("359000000000001", d.lPlan());
        assertEquals("OK", d.mPlan());
        assertFalse(d.adoptar());
        assertNull(d.conflicto());
    }

    @Test void laHojaIgualALoUltimoVistoNoEsConflicto() {
        var d = ComparadorHoja.decidir(estado("359000000000001", true, "359000000000001", true, false, false),
                new ComparadorHoja.Vista(" 359000000000001 ", "ok"));
        assertNull(d.conflicto());
        assertEquals("359000000000001", d.lPlan());
    }

    @Test void cambiarEnLaHojaLaLQueEscribioElErpEsConflictoYElPlanSigueViendoLoDelErp() {
        var d = ComparadorHoja.decidir(estado("359000000000001", false, "359000000000001", null, false, false),
                new ComparadorHoja.Vista("359000000000009", ""));
        assertEquals("L", d.conflicto());
        assertEquals("359000000000009", d.conflictoHoja());
        assertEquals("359000000000001", d.lPlan());
        assertFalse(d.adoptar());
    }

    @Test void quitarEnLaHojaElOkQuePusoElErpEsConflictoDeLaM() {
        var d = ComparadorHoja.decidir(estado("359000000000001", true, "359000000000001", true, false, false),
                new ComparadorHoja.Vista("359000000000001", ""));
        assertEquals("M", d.conflicto());
        assertEquals("OK", d.mPlan());
    }

    @Test void unCancelEnLaMLoMandaLaHojaAunqueElErpPusieraOk() {
        var d = ComparadorHoja.decidir(estado("359000000000001", true, "359000000000001", true, false, false),
                new ComparadorHoja.Vista("359000000000001", "cancelado"));
        assertNull(d.conflicto());
        assertEquals("cancelado", d.mPlan());
        assertTrue(d.adoptar());
    }

    @Test void conUnConflictoAbiertoElPlanSigueViendoLoDelErpYNoSeApuntaOtro() {
        var d = ComparadorHoja.decidir(estado("359000000000001", false, "359000000000001", null, false, true),
                new ComparadorHoja.Vista("359000000000777", ""));
        assertNull(d.conflicto());
        assertEquals("359000000000001", d.lPlan());
        assertFalse(d.adoptar());
    }

    @Test void laMQueElErpNoTocoSeAdoptaAunqueLaLSeaDelErp() {
        var d = ComparadorHoja.decidir(estado("359000000000001", false, "359000000000001", null, false, false),
                new ComparadorHoja.Vista("359000000000001", "OK"));
        assertNull(d.conflicto());
        assertTrue(d.adoptar());
        assertEquals("OK", d.mPlan());
    }
}
```

- [ ] **Step 2: Run** `mvn -q test -Dtest=ComparadorHojaTest` → Expected: FAIL (no compila).

- [ ] **Step 3: Implement `decidir`**

```java
    public static Decision decidir(EstadoLinea e, Vista hoja) {
        String lH = norm(hoja.l());
        String mH = norm(hoja.m());
        boolean cancelM = com.reparaciones.servidor.pedidos.SincroSimulador.esCancelacionEnM(mH);
        String lErp = e.lErp();
        String mErp = e.okErp() == null ? null : (e.okErp() ? "OK" : "");
        // Lo que ve el plan: en cada columna que el ERP toco, lo del ERP; si no, lo de la hoja. Un «cancel…» en la M siempre es de la hoja.
        String lPlan = lErp != null ? lErp : lH;
        String mPlan = cancelM ? mH : (mErp != null ? mErp : mH);
        if (e.pendiente() || e.enConflicto()) return new Decision(lPlan, mPlan, false, null, null);
        boolean cambioL = !lH.equals(norm(e.lHoja()));
        boolean cambioM = !cancelM && esOk(mH) != e.okHoja();
        if (cambioL && lErp != null) return new Decision(lPlan, mPlan, false, "L", lH);
        if (cambioM && mErp != null) return new Decision(lPlan, mPlan, false, "M", esOk(mH) ? "OK" : "");
        return new Decision(lPlan, mPlan, true, null, null);
    }
```

- [ ] **Step 4: Run** `mvn -q test -Dtest=ComparadorHojaTest` → Expected: PASS (8 tests).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/ventas/ src/test/java/com/reparaciones/servidor/ventas/ComparadorHojaTest.java
git commit -m "feat(ventas): ajustes y comparador de la hoja (quien manda en cada columna, conflictos)"
```

---

### Task 5: `VentasDAO`

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/ventas/VentasDAO.java`
- Test: `src/test/java/com/reparaciones/servidor/ventas/VentasDAOTest.java` (con `JdbcTemplate` simulado, como `FilasDAOTest`)

**Interfaces:**
- Produces (todas las escrituras con `@Transactional(isolation = Isolation.READ_COMMITTED)`):

```java
public record Cabecera(String orderId, String cliente, java.time.LocalDate fecha, String lineaFact, String formaPago,
                       String origen, String idMarketplace, java.time.LocalDate facturadoEn) {}
public record Complemento(int orden, String sku, Integer cantidad, java.math.BigDecimal precio) {}
public record LineaLeida(int idFila, String sku, int ordenSku, java.math.BigDecimal precio, String avisoPrecio) {}

/** Inserta o actualiza la cabecera por ORDER_ID (no toca EN_ESPERA_*, NOTA); devuelve ID_VENTA. */
int guardarCabecera(Cabecera c, LocalDateTime ahora);
/** Reescribe los complementos del pedido. */
void guardarComplementos(int idVenta, List<Complemento> lista);
/** Inserta la linea si no existe (L_HOJA/OK_HOJA = lo leido) o pone al dia SKU, ORDEN_SKU, PRECIO, AVISO_PRECIO. */
void guardarLinea(int idVenta, LineaLeida l, String lHoja, boolean okHoja);
/** El ERP adopta lo de la hoja como ultimo visto. */
void adoptar(int idFila, String lHoja, boolean okHoja);
/** Apunta un conflicto (si no hay otro abierto). */
void conflicto(int idFila, String columna, String valorHoja, LocalDateTime ahora);
Map<Integer, EstadoLinea> estados(Collection<Integer> idFilas);   // por ID_FILA
List<EstadoLinea> pendientes(int tope);                           // PENDIENTE_DESDE no nulo, sin conflicto, mas antiguas primero
/** Lo que quiere el ERP; marca pendiente (PENDIENTE_DESDE = COALESCE(PENDIENTE_DESDE, ahora)). Solo cambia lo no nulo. */
void quererL(int idFila, String l, LocalDateTime ahora);
void quererOk(int idFila, boolean ok, Integer idUsu, LocalDateTime ahora);   // OK_EN = ahora si ok y OK_EN nulo
/** Volcado hecho: L_HOJA/OK_HOJA = lo escrito, PENDIENTE_DESDE = NULL, INTENTOS = 0, ULTIMO_ERROR = NULL. */
void volcada(int idFila, String l, boolean ok);
void fallo(int idFila, String error);                              // INTENTOS + 1, ULTIMO_ERROR recortado a 200
/** Resolver conflicto: HOJA = adoptar lo de la hoja (L_ERP/OK_ERP pasan a ese valor, sin pendiente); ERP = L_HOJA/OK_HOJA = lo de la hoja y pendiente. */
void resolver(int idFila, boolean quedarseHoja, LocalDateTime ahora);
void espera(String orderId, boolean enEspera, Integer idUsu, LocalDateTime ahora);
void notaPedido(String orderId, String nota);
List<PedidoVentaFila> abiertos(int dias, boolean conCerrados, java.time.LocalDate hoy);   // para la vista (Task 8)
Optional<Integer> idVentaDeFila(int idFila);
List<Integer> filasDe(String orderId);
```

- [ ] **Step 1: Write the failing tests** — uno por método de escritura, verificando el SQL y los parámetros con
  `verify(jdbc).update(startsWith("…"), …)` como en `FilasDAOTest`. Los imprescindibles:

```java
    @Test void guardarCabeceraEsUnInsertConOnDuplicateQueNoTocaEsperaNiNota() {
        when(jdbc.queryForObject(startsWith("SELECT ID_VENTA FROM Venta_pedido WHERE ORDER_ID = ?"), eq(Integer.class), eq("6605"))).thenReturn(4);
        int id = dao.guardarCabecera(new VentasDAO.Cabecera("6605", "Cliente Uno SL", LocalDate.of(2026, 12, 14), "X", "Transferencia",
                "HOJA", null, null), AHORA);
        assertEquals(4, id);
        ArgumentCaptor<String> sql = ArgumentCaptor.forClass(String.class);
        verify(jdbc).update(sql.capture(), any(Object[].class));
        assertTrue(sql.getValue().startsWith("INSERT INTO Venta_pedido"));
        assertTrue(sql.getValue().contains("ON DUPLICATE KEY UPDATE"));
        assertFalse(sql.getValue().contains("EN_ESPERA_EN ="));
        assertFalse(sql.getValue().contains("NOTA ="));
    }

    @Test void quererLMarcaPendienteSinPisarLaHoraDeUnoAnterior() {
        dao.quererL(7, "359000000000001", AHORA);
        verify(jdbc).update("UPDATE Venta_linea SET L_ERP = ?, PENDIENTE_DESDE = COALESCE(PENDIENTE_DESDE, ?) WHERE ID_FILA = ?",
                "359000000000001", Timestamp.valueOf(AHORA), 7);
    }

    @Test void volcadaDejaLoEscritoComoUltimoVistoYQuitaElPendiente() {
        dao.volcada(7, "359000000000001", true);
        verify(jdbc).update("UPDATE Venta_linea SET L_HOJA = ?, OK_HOJA = ?, PENDIENTE_DESDE = NULL, INTENTOS = 0, ULTIMO_ERROR = NULL WHERE ID_FILA = ?",
                "359000000000001", true, 7);
    }

    @Test void pendientesPideLasPendientesSinConflictoMasAntiguasPrimero() {
        dao.pendientes(200);
        verify(jdbc).query(contains("WHERE l.PENDIENTE_DESDE IS NOT NULL AND l.CONFLICTO_EN IS NULL ORDER BY l.PENDIENTE_DESDE LIMIT ?"),
                any(RowMapper.class), eq(200));
    }

    @Test void conflictoSoloSeApuntaSiNoHayOtroAbierto() {
        dao.conflicto(7, "L", "359000000000009", AHORA);
        verify(jdbc).update("UPDATE Venta_linea SET CONFLICTO_EN = ?, CONFLICTO_HOJA = ?, CONFLICTO_COL = ? WHERE ID_FILA = ? AND CONFLICTO_EN IS NULL",
                Timestamp.valueOf(AHORA), "359000000000009", "L", 7);
    }

    @Test void resolverConLaHojaPasaLaHojaAlErpYQuitaConflictoYPendiente() {
        dao.resolver(7, true, AHORA);
        verify(jdbc).update(startsWith("UPDATE Venta_linea SET L_ERP = CASE WHEN CONFLICTO_COL = 'L' THEN CONFLICTO_HOJA ELSE L_ERP END"), eq(7));
    }

    @Test void resolverConElErpDejaLaHojaComoVistaYLaVuelveAPoner() {
        dao.resolver(7, false, AHORA);
        verify(jdbc).update(startsWith("UPDATE Venta_linea SET L_HOJA = CASE WHEN CONFLICTO_COL = 'L' THEN CONFLICTO_HOJA ELSE L_HOJA END"),
                eq(Timestamp.valueOf(AHORA)), eq(7));
    }
```

- [ ] **Step 2: Run** `mvn -q test -Dtest=VentasDAOTest` → FAIL.
- [ ] **Step 3: Implement** con estas sentencias exactas (los tests las fijan):

```java
    static final String SQL_CABECERA = "INSERT INTO Venta_pedido (ORDER_ID, CLIENTE, FECHA, LINEA_FACT, FORMA_PAGO, ORIGEN, ID_MARKETPLACE, FACTURADO_EN, VISTO_EN)"
            + " VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?) ON DUPLICATE KEY UPDATE CLIENTE = VALUES(CLIENTE), FECHA = VALUES(FECHA),"
            + " LINEA_FACT = VALUES(LINEA_FACT), FORMA_PAGO = VALUES(FORMA_PAGO),"
            + " ORIGEN = IF(ORIGEN = 'ERP', ORIGEN, VALUES(ORIGEN)), ID_MARKETPLACE = VALUES(ID_MARKETPLACE),"
            + " FACTURADO_EN = VALUES(FACTURADO_EN), VISTO_EN = VALUES(VISTO_EN)";
    static final String SQL_ID_VENTA = "SELECT ID_VENTA FROM Venta_pedido WHERE ORDER_ID = ?";
    static final String SQL_BORRAR_COMPLEMENTOS = "DELETE FROM Venta_complemento WHERE ID_VENTA = ?";
    static final String SQL_COMPLEMENTO = "INSERT INTO Venta_complemento (ID_VENTA, ORDEN, SKU, CANTIDAD, PRECIO) VALUES (?, ?, ?, ?, ?)";
    static final String SQL_LINEA = "INSERT INTO Venta_linea (ID_FILA, ID_VENTA, SKU, ORDEN_SKU, L_HOJA, OK_HOJA, PRECIO, AVISO_PRECIO)"
            + " VALUES (?, ?, ?, ?, ?, ?, ?, ?) ON DUPLICATE KEY UPDATE ID_VENTA = VALUES(ID_VENTA), SKU = VALUES(SKU),"
            + " ORDEN_SKU = VALUES(ORDEN_SKU), PRECIO = VALUES(PRECIO), AVISO_PRECIO = VALUES(AVISO_PRECIO)";
    static final String SQL_ADOPTAR = "UPDATE Venta_linea SET L_HOJA = ?, OK_HOJA = ? WHERE ID_FILA = ?";
    static final String SQL_CONFLICTO = "UPDATE Venta_linea SET CONFLICTO_EN = ?, CONFLICTO_HOJA = ?, CONFLICTO_COL = ? WHERE ID_FILA = ? AND CONFLICTO_EN IS NULL";
    static final String SQL_QUERER_L = "UPDATE Venta_linea SET L_ERP = ?, PENDIENTE_DESDE = COALESCE(PENDIENTE_DESDE, ?) WHERE ID_FILA = ?";
    static final String SQL_QUERER_OK = "UPDATE Venta_linea SET OK_ERP = ?, OK_EN = IF(? AND OK_EN IS NULL, ?, OK_EN), OK_USU = IF(?, ?, OK_USU),"
            + " PENDIENTE_DESDE = COALESCE(PENDIENTE_DESDE, ?) WHERE ID_FILA = ?";
    static final String SQL_VOLCADA = "UPDATE Venta_linea SET L_HOJA = ?, OK_HOJA = ?, PENDIENTE_DESDE = NULL, INTENTOS = 0, ULTIMO_ERROR = NULL WHERE ID_FILA = ?";
    static final String SQL_FALLO = "UPDATE Venta_linea SET INTENTOS = INTENTOS + 1, ULTIMO_ERROR = ? WHERE ID_FILA = ?";
    static final String SQL_RESOLVER_HOJA = "UPDATE Venta_linea SET L_ERP = CASE WHEN CONFLICTO_COL = 'L' THEN CONFLICTO_HOJA ELSE L_ERP END,"
            + " OK_ERP = CASE WHEN CONFLICTO_COL = 'M' THEN (CONFLICTO_HOJA = 'OK') ELSE OK_ERP END,"
            + " L_HOJA = CASE WHEN CONFLICTO_COL = 'L' THEN CONFLICTO_HOJA ELSE L_HOJA END,"
            + " OK_HOJA = CASE WHEN CONFLICTO_COL = 'M' THEN (CONFLICTO_HOJA = 'OK') ELSE OK_HOJA END,"
            + " CONFLICTO_EN = NULL, CONFLICTO_HOJA = NULL, CONFLICTO_COL = NULL, PENDIENTE_DESDE = NULL WHERE ID_FILA = ?";
    static final String SQL_RESOLVER_ERP = "UPDATE Venta_linea SET L_HOJA = CASE WHEN CONFLICTO_COL = 'L' THEN CONFLICTO_HOJA ELSE L_HOJA END,"
            + " OK_HOJA = CASE WHEN CONFLICTO_COL = 'M' THEN (CONFLICTO_HOJA = 'OK') ELSE OK_HOJA END,"
            + " CONFLICTO_EN = NULL, CONFLICTO_HOJA = NULL, CONFLICTO_COL = NULL, PENDIENTE_DESDE = ? WHERE ID_FILA = ?";
    static final String SQL_ESTADOS = "SELECT l.ID_FILA, l.ID_VENTA, v.ORDER_ID, l.SKU, l.ORDEN_SKU, l.L_HOJA, l.OK_HOJA, l.L_ERP, l.OK_ERP, l.OK_EN,"
            + " l.PENDIENTE_DESDE, l.INTENTOS, l.CONFLICTO_EN, l.CONFLICTO_HOJA, l.CONFLICTO_COL FROM Venta_linea l JOIN Venta_pedido v ON v.ID_VENTA = l.ID_VENTA";
    static final String SQL_PENDIENTES = SQL_ESTADOS + " WHERE l.PENDIENTE_DESDE IS NOT NULL AND l.CONFLICTO_EN IS NULL ORDER BY l.PENDIENTE_DESDE LIMIT ?";
    static final String SQL_ESPERA = "UPDATE Venta_pedido SET EN_ESPERA_EN = ?, EN_ESPERA_USU = ? WHERE ORDER_ID = ?";
    static final String SQL_NOTA = "UPDATE Venta_pedido SET NOTA = ? WHERE ORDER_ID = ?";
```

  `estados(ids)` usa `SQL_ESTADOS + " WHERE l.ID_FILA IN (…)"` en tandas con `FilasDAO.trozos`/`FilasDAO.marcas` (hacerlos
  `public static` si no lo son). `OK_ERP` se lee con `rs.getObject("OK_ERP") == null ? null : rs.getBoolean("OK_ERP")`.
  `resolver(id, true, …)` ejecuta `SQL_RESOLVER_HOJA` con `id`; con `false`, `SQL_RESOLVER_ERP` con `(Timestamp ahora, id)`.
  `abiertos(...)` se escribe en Task 8.

- [ ] **Step 4: Run** `mvn -q test -Dtest=VentasDAOTest` → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(ventas): VentasDAO (cabeceras, lineas, cola de volcado y conflictos)"`

---

### Task 6: `SincroVentas` (implementa `ParticipanteSimulador`)

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/ventas/SincroVentas.java`
- Test: `src/test/java/com/reparaciones/servidor/ventas/SincroVentasTest.java`

**Interfaces:**
- Consumes: `ParticipanteSimulador` (Task 3), `ComparadorHoja` y `AjustesVentas` (Task 4), `VentasDAO` (Task 5), `FilasDAO.porId`.
- Produces: bean `SincroVentas implements ParticipanteSimulador` con `fase2() = ajustes.escribir()`, `excluidos() = ajustes.excluidos()`.

**Comportamiento:**
1. `antesDePlanificar(lineas, t, ahora)`: si `!fase2()`, devuelve `lineas`. Si no: para las líneas de clientes incluidos y de móvil
   (`SincroSimulador.esMovil`), calcula su `orderId#SKU#ordenSku` (orden en la hoja entre las de mismo pedido y SKU, empezando
   en 1, contando también las anuladas en M). Busca su `EstadoLinea` por esa huella en `dao.estadosDePedidos(orderIds)`
   (añadir a `VentasDAO`: `SQL_ESTADOS + " WHERE v.ORDER_ID IN (…)"`). Con estado: `ComparadorHoja.decidir(...)`; si `conflicto != null`,
   `dao.conflicto(idFila, col, conflictoHoja, ahora)`; devuelve la línea con `imeiOTexto = lPlan` y `m = mPlan` (records nuevos).
   Sin estado: igual que llegó.
2. `despuesDeAplicar(lineas, filaAId, t, ahora)`: si `!fase2()`, nada. Si no, agrupar las líneas por `orderId` (solo clientes
   incluidos); para cada pedido:
   - `Cabecera`: cliente (F), fecha (D), B (`"Linea facturación"`), C (`"Forma de pago"`), E (`"Fecha factura"` → fecha o null),
     `idMarketplace` = texto de `"IMPORTE ADEUDADO"` de la **primera** fila del pedido si no parece un número
     (`!texto.matches("-?[0-9.,]+")`), origen: `WEB` si la celda de índice 18 (S) de alguna fila empieza por «WEB»; `MARKETPLACE`
     si el cliente es `ajustes.marketplace()` (sin mayúsculas); si no, `HOJA`. → `idVenta = dao.guardarCabecera(...)`.
   - Complementos: filas cuyo SKU (mayúsculas) es `GLS24`, `GLS72`, `12M10`, `BOXIPHONESMALL` o empieza por `GLS` →
     `dao.guardarComplementos(idVenta, …)` con `orden = número de fila`, cantidad (`"Cantidad"`), precio (`"Precio"`).
   - Móviles con `filaAId.get(fila)` no nulo: `dao.guardarLinea(idVenta, new LineaLeida(idFila, sku, ordenSku, precio, null), lLeida, esOk(mLeida))`
     y, si el estado existía y `ComparadorHoja.decidir(...).adoptar()`, `dao.adoptar(idFila, lLeida, esOk(mLeida))`
     (lLeida/mLeida = lo que trajo la hoja, **no** lo de `antesDePlanificar`).
3. `imeiPuesto(idFila, imei, idUsu, ahora)`: si `!fase2()`, nada; si no, `dao.quererL(idFila, imei == null ? "" : imei, ahora)`.

- [ ] **Step 1: Write the failing tests** (con `VentasDAO` simulado y una `TablaHoja` construida a mano con cabeceras
  `Order id, Linea facturación, Forma de pago, Fecha, Fecha factura, Cliente, SKU, Cantidad, Precio, IVA, IMEI,
  Rectifica a factura (si procede), IMPORTE ADEUDADO` y 19 celdas por fila):

```java
    @Test void apagadoNoTocaNada() { /* fase2 false: antesDePlanificar devuelve la misma lista y despuesDeAplicar no llama al DAO */ }

    @Test void despuesDeAplicarGuardaCabeceraConOrigenMarketplaceYElIdDeLaN() {
        // pedido 6605 de «Marketplace B2B SL» (ajuste), N de la primera fila = «a1b2c3d4e5f6a7b8c9d0e1f2», un movil y un GLS24
        // → guardarCabecera(Cabecera("6605", "Marketplace B2B SL", 14/12, "X", "Transferencia", "MARKETPLACE", "a1b2c3…", null))
        // → guardarComplementos(4, [Complemento(fila, "GLS24", 1, 5)])
        // → guardarLinea(4, LineaLeida(7, "i14esim128RojoA100", 1, 280, null), "", false)
    }

    @Test void unPedidoConLaSQueEmpiezaPorWebEsDeOrigenWeb() { /* S = «WEB 123 | SIN EXTRAS» → origen "WEB" */ }

    @Test void unaNQueEsUnImporteNoEsElIdDelMarketplace() { /* N = 120.5 → idMarketplace null */ }

    @Test void antesDePlanificarPoneLoDelErpEnLasPendientesYApuntaLosConflictos() {
        // estado de 6606#i14esim128RojoA100#1: lHoja "", lErp "359000000000001", pendiente → la linea sale con imeiOTexto = IMEI
        // estado de 6606#i15esim512VerdeA#1: lHoja = lErp = "359000000000002", hoja trae "359000000000009" → dao.conflicto(8, "L", "359000000000009", AHORA)
    }

    @Test void imeiPuestoConFase2LoQuiereEnLaL() {
        sincro.imeiPuesto(7, "359000000000001", 3, AHORA);
        verify(dao).quererL(7, "359000000000001", AHORA);
    }
```

  Escribir cada uno completo con `when(dao…)`/`verify(dao…)` y los valores de los comentarios.

- [ ] **Step 2: Run** `mvn -q test -Dtest=SincroVentasTest` → FAIL.
- [ ] **Step 3: Implement** según «Comportamiento». El orden por SKU se calcula con un `Map<String, Integer>` por pedido:
  `int orden = cuenta.merge(orderId + "#" + sku.toUpperCase(Locale.ROOT), 1, Integer::sum)` recorriendo las filas en orden de fila.
- [ ] **Step 4: Run** `mvn -q test -Dtest='SincroVentasTest,LecturaSimulador*'` → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(ventas): SincroVentas pone al dia pedidos y lineas tras leer el Simulador y detecta los cambios hechos en la hoja"`

---

### Task 7: Escritura en la hoja (`HojaEscritura`, `PlanVolcado`, `Volcador`, `TareaVolcado`)

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/ventas/HojaEscritura.java`
- Create: `src/main/java/com/reparaciones/servidor/ventas/PlanVolcado.java`
- Create: `src/main/java/com/reparaciones/servidor/ventas/Volcador.java`
- Create: `src/main/java/com/reparaciones/servidor/ventas/TareaVolcado.java`
- Test: `src/test/java/com/reparaciones/servidor/ventas/PlanVolcadoTest.java`, `HojaEscrituraTest.java`, `VolcadorTest.java`

**Interfaces:**

```java
// PlanVolcado.java — puro
public final class PlanVolcado {
    /** Una celda a escribir: fila real de la hoja (1 = cabecera), columna (letra) y valor. {@code fondo}: color «#RRGGBB» o null. */
    public record Celda(int fila, String columna, String valor, String fondo) {}
    public enum Motivo { ESCRIBIR, NO_ENCONTRADA, AMBIGUA, CONFLICTO, NADA }
    public record Paso(EstadoLinea linea, Motivo motivo, List<Celda> celdas, String valorHoja, String columnaConflicto) {}

    /** Para cada pendiente, busca su fila en {@code t} por huella (Order id + SKU sin mayusculas + orden entre las del mismo pedido y
     *  SKU) y comprueba que la L y la M siguen con lo ultimo visto (L_HOJA/OK_HOJA). {@code ahoraTexto} = «dd/MM/yyyy HH:mm:ss». */
    public static List<Paso> de(List<EstadoLinea> pendientes, TablaHoja t, String ahoraTexto);

    public static final String FONDO_OK = "#B6D7A8";
}
```

Reglas de `de`:
- Columnas por cabecera: `"Order id"`, `"SKU"`, `"IMEI"` (L), `LecturaSimulador.COLUMNA_M`; la R es la columna de índice 17
  (letra `"R"`), leída de las celdas de la fila.
- Huella: recorre `t.filas()` en orden; cuenta por `orderId#SKU` y se queda con la fila cuyo contador = `ordenSku`. Ninguna →
  `NO_ENCONTRADA`. Si hay dos filas con el mismo pedido, SKU y orden (no puede pasar por construcción) → `AMBIGUA`.
- `lActual = norm(L)`, `okActual = esOk(M)`. Si `lActual != norm(lHoja)` → `CONFLICTO` columna `L` (valorHoja = lActual). Si
  `okActual != okHoja` y la M no es «cancel…» → `CONFLICTO` columna `M`.
- Celdas: si `lErp != null && !norm(lErp).equals(lActual)` → `Celda(fila, "L", lErp, null)`. Si `okErp != null && okErp != okActual`:
  con `true` → `Celda(fila, "M", "OK", FONDO_OK)` y, si la R está vacía, `Celda(fila, "R", ahoraTexto, null)`; con `false` →
  `Celda(fila, "M", "", "#FFFFFF")`. Sin celdas → `NADA` (se da por volcada).

```java
// HojaEscritura.java — alcance https://www.googleapis.com/auth/spreadsheets, misma cuenta (nsys.drive.credenciales)
@Component
public class HojaEscritura {
    /** Escribe las celdas en una sola peticion spreadsheets.batchUpdate (updateCells por celda: valor y, si lo lleva, fondo).
     *  Lanza IOException con el codigo HTTP (403 = sin permiso de editor). Los mensajes no llevan el id de la hoja. */
    public void escribir(String hoja, int idPestana, List<PlanVolcado.Celda> celdas) throws IOException, InterruptedException;
    /** sheetId (numerico) de la pestaña, para los GridRange. */
    public int idPestana(String hoja, String pestana) throws IOException, InterruptedException;
}
```

Cuerpo de `escribir` (una petición `POST {API}{hoja}:batchUpdate`):

```json
{"requests":[{"updateCells":{"range":{"sheetId":ID,"startRowIndex":F-1,"endRowIndex":F,"startColumnIndex":C,"endColumnIndex":C+1},
  "rows":[{"values":[{"userEnteredValue":{"stringValue":"VALOR"},
                      "userEnteredFormat":{"backgroundColor":{"red":R,"green":G,"blue":B}}}]}],
  "fields":"userEnteredValue,userEnteredFormat.backgroundColor"}}]}
```

(sin fondo: `"fields":"userEnteredValue"` y sin `userEnteredFormat`; un IMEI va como `stringValue` para que no salga en
notación científica; valor vacío = `"userEnteredValue":{}`). Reutiliza el patrón de `ClienteSheets` (HttpClient,
`ProveedorToken` con `GoogleCredentials.createScoped(List.of(ALCANCE_ESCRITURA))`, espera de 2 minutos, constructor de paquete
para tests con un `HttpClient` simulado).

```java
// Volcador.java
@Component
public class Volcador {
    public record Estado(LocalDateTime ultimaPasada, LocalDateTime ultimaBuena, String ultimoError, int pendientes) {}
    /** Una pasada: lee la ventana (ClienteSheets.leerUltimas con LecturaSimulador.FORMATO y pedidos.simulador.filas), planifica,
     *  escribe lo que toca y relee para confirmar. Apagado (fase 2 off) o sin pendientes, no hace nada. Nunca lanza. */
    public synchronized void pasada(LocalDateTime ahora);
    public Estado estado();
}
```

Pasada:
1. `List<EstadoLinea> p = dao.pendientes(200)`; vacía → registra `ultimaPasada` y sale.
2. `TablaHoja t = sheets.leerUltimas(...)`; `pasos = PlanVolcado.de(p, t, ahoraTexto)`.
3. `CONFLICTO` → `dao.conflicto(id, col, valorHoja, ahora)`; `NO_ENCONTRADA`/`AMBIGUA` → `dao.fallo(id, "No se encuentra la fila en el Simulador")`;
   `NADA` → `dao.volcada(id, lErp ?? lHoja, okErp ?? okHoja)`.
4. Todas las celdas de los `ESCRIBIR` en **una** llamada `hoja.escribir(...)`.
5. Releer (`leerUltimas` otra vez) y, por cada `ESCRIBIR`, volver a planificar esa línea con `lHoja = lErp`, `okHoja = okErp`:
   si sale `NADA` → `dao.volcada(...)`; si no → `dao.fallo(id, "Escrito pero no se confirma")`.
6. Cualquier `IOException` → `dao.fallo` en todas las de este intento con el mensaje (sin id de hoja), `ultimoError` = mensaje
   (`"El ERP no puede escribir en el Simulador"` si contiene «403»). `InterruptedException` → restaura la interrupción.

```java
// TareaVolcado.java
@Component
@ConditionalOnProperty(name = "ventas.simulador.escribir", havingValue = "true")
public class TareaVolcado {
    @Scheduled(initialDelay = 60_000, fixedDelay = 20_000)
    public void ejecutar() { volcador.pasada(LocalDateTime.now(ImportadorNsys.MADRID)); }
}
```

- [ ] **Step 1: Write the failing tests** — `PlanVolcadoTest` (puro, `TablaHoja` a mano):

```java
    @Test void escribeLaLDeLaFilaDeSuHuellaAunqueHayaFilasNuevasEnMedio() { /* pendiente 6606#i14…#2 con lErp IMEI; la tabla tiene una fila de otro pedido insertada entre las dos de 6606 → Celda(fila de la 2.ª de 6606, "L", IMEI, null) */ }
    @Test void elOkLlevaFondoYLaRSoloSiEstabaVacia() { /* okErp true, R vacia → M «OK» #B6D7A8 y R = ahoraTexto; con R ya rellena → solo la M */ }
    @Test void quitarElOkDejaLaMVaciaEnBlanco() { /* okErp false, M «OK» → Celda("M", "", "#FFFFFF") */ }
    @Test void siLaLNoTieneLoUltimoVistoEsConflictoYNoSeEscribe() { /* lHoja "", hoja "359…9" → CONFLICTO L, sin celdas */ }
    @Test void unCancelEnLaMNoEsConflicto() { /* M «cancelado», okHoja false, okErp null, lErp IMEI → ESCRIBIR solo la L */ }
    @Test void sinSuFilaEsNoEncontrada() { }
    @Test void loQueYaEstaEnLaHojaEsNada() { }
```

  `HojaEscrituraTest`: con un `HttpClient` simulado (como `ClienteSheetsTest`), comprueba el JSON enviado para una celda con fondo
  (`"backgroundColor":{"red":0.7137…`) y sin fondo (`"fields":"userEnteredValue"`), que el 403 lanza `IOException` con «403» y
  que el mensaje no lleva el id de la hoja.
  `VolcadorTest`: con `VentasDAO`, `ClienteSheets` y `HojaEscritura` simulados: pendiente escrita y confirmada → `volcada`;
  conflicto → `conflicto` y sin `escribir`; 403 → `fallo` y `estado().ultimoError()` = «El ERP no puede escribir en el Simulador»;
  sin pendientes → no lee la hoja.

- [ ] **Step 2: Run** `mvn -q test -Dtest='PlanVolcadoTest,HojaEscrituraTest,VolcadorTest'` → FAIL.
- [ ] **Step 3: Implement** según las interfaces y reglas de arriba.
- [ ] **Step 4: Run** los tres + `mvn -q test -Dtest=OpenApiContractTest` (el contexto arranca con el bean nuevo) → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(ventas): volcado a la hoja (L, M con color y R) con comprobacion antes y despues"`

---

### Task 8: API de ventas y apertura de las filas del Simulador en Pedidos

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/ventas/VentasSimuladorController.java`
- Create: `src/main/java/com/reparaciones/servidor/ventas/PedidoVentaVista.java`, `LineaVentaVista.java`, `PeticionNota.java`,
  `PeticionOk.java`, `PeticionEspera.java`, `PeticionConflicto.java`, `EstadoVolcadoVista.java`
- Modify: `src/main/java/com/reparaciones/servidor/ventas/VentasDAO.java` (`abiertos`)
- Modify: `src/main/java/com/reparaciones/servidor/pedidos/FilasController.java`
- Modify: `src/main/java/com/reparaciones/servidor/pedidos/VistaFilas.java` (editable en fase 2)
- Test: `VentasSimuladorControllerTest.java`, `RolesVentasTest.java` (como `RolesPedidosTest`), `FilasControllerTest.java` (añadir)

**Interfaces:**

```java
public record LineaVentaVista(FilaVista fila, @Schema(nullable = true) String nota, boolean ok, @Schema(nullable = true) LocalDateTime okEn,
                              boolean pendiente, @Schema(nullable = true) LocalDateTime pendienteDesde, int intentos,
                              @Schema(nullable = true) String ultimoError, @Schema(nullable = true) String conflictoColumna,
                              @Schema(nullable = true) String conflictoHoja, @Schema(nullable = true) String conflictoErp,
                              @Schema(nullable = true) String avisoPrecio, @Schema(nullable = true) BigDecimal precio) {}
public record ComplementoVista(String sku, @Schema(nullable = true) Integer cantidad, @Schema(nullable = true) BigDecimal precio) {}
public record PedidoVentaVista(String orderId, String cliente, @Schema(nullable = true) LocalDate fecha, String origen,
                               @Schema(nullable = true) String idMarketplace, @Schema(nullable = true) String lineaFact,
                               @Schema(nullable = true) String formaPago, boolean facturado, boolean enEspera,
                               @Schema(nullable = true) String nota, List<LineaVentaVista> lineas, List<ComplementoVista> complementos) {}
public record EstadoVolcadoVista(boolean escribir, @Schema(nullable = true) LocalDateTime ultimaLectura,
                                 @Schema(nullable = true) LocalDateTime ultimaPasadaBuena, @Schema(nullable = true) String ultimoError,
                                 int pendientes, int pendientesViejas) {}   // viejas = pendientes desde hace mas de 15 min
public record ListaPedidosVenta(EstadoVolcadoVista estado, List<PedidoVentaVista> pedidos) {}
```

Rutas (`@RequestMapping("/api/ventas/simulador")`, `@PreAuthorize("hasRole('LOGISTICA')")`, escrituras con
`RegistroIdempotencia` como `FilasController`, y 409 `"La fase 2 del Simulador está apagada"` si `!ajustes.escribir()` en
cualquier escritura):

| Método y ruta | Cuerpo | Qué hace |
|---|---|---|
| `GET /pedidos?cerrados=false` | — | `ListaPedidosVenta`: pedidos abiertos de los últimos 14 días + los ERP abiertos (+ facturados de 14 días si `cerrados`), con `FilaVista` de cada línea (`VistaFilas.vistasDe`) |
| `PUT /lineas/{idFila}/nota` | `{ "nota": "Llega 29" }` (vacía = quitar; máx. 60; no puede ser de 15 cifras) | `dao.quererL(id, nota)`; 409 si la fila tiene IMEI («Quita el IMEI antes de poner una nota») |
| `PUT /lineas/{idFila}/ok` | `{ "ok": true }` | 409 si `ok` y la fila no tiene IMEI («Para dar el OK hace falta el IMEI»); `dao.quererOk` |
| `PUT /pedidos/{orderId}/espera` | `{ "espera": true }` | `dao.espera`; a cada fila viva sin IMEI del pedido `filasDao.ponerMarca(id, ESPERA_STOCK, "En espera (pedido)", null, usu, ahora)`; al quitar, quita las `ESPERA_STOCK` con esa nota |
| `PUT /pedidos/{orderId}/nota` | `{ "nota": "…" }` (máx. 200) | `dao.notaPedido` |
| `POST /lineas/{idFila}/conflicto` | `{ "quedarse": "HOJA" \| "ERP" }` | `dao.resolver`; con `HOJA` y columna L de 15 cifras, además `filasDao.ponerImei(id, valor, null, usu, ahora)` |

Cambios en Pedidos (`FilasController`): inyectar `ParticipanteSimulador` (opcional, `NINGUNO` por defecto). En `ponerImei`,
`ponerValidacion` y `ponerMarca`, el `if (SincroSimulador.ORIGEN.equals(fila.origen())) throw 409 MSG_SIMULADOR` pasa a
`if (… && !participante.fase2())`. En `ponerImei`, tras `PUESTO` en una fila del Simulador:
`participante.imeiPuesto(id, imei, principal.getIdUsu(), LocalDateTime.now(clock))` (dentro del bloque idempotente).
`VistaFilas`: las filas `SIMULADOR` salen `editable = participante.fase2()` (hoy `false`).

- [ ] **Step 1: Write the failing tests**
  - `FilasControllerTest`: `conFase2SePuedePonerElImeiDeUnaFilaDelSimuladorYSeAvisaAVentas` (verify `imeiPuesto(7, IMEI, 1, …)`) y
    `sinFase2SigueEl409` (mensaje `MSG_SIMULADOR`).
  - `VentasSimuladorControllerTest`: nota de 15 cifras → 400; OK sin IMEI → 409 con el texto; fase 2 apagada → 409; espera pone
    `ESPERA_STOCK` solo en las vivas sin IMEI; conflicto `HOJA` con IMEI llama a `ponerImei`.
  - `RolesVentasTest`: `TECNICO` → 403 en `GET /api/ventas/simulador/pedidos`; `LOGISTICA` y `ADMIN` → 200 (mismo patrón que
    `RolesPedidosTest`).
  - `OpenApiContractTest`: añadir `"ListaPedidosVenta"`, `"PedidoVentaVista"`, `"LineaVentaVista"` a los esquemas que se exigen.
- [ ] **Step 2: Run** `mvn -q test -Dtest='VentasSimuladorControllerTest,RolesVentasTest,FilasControllerTest,OpenApiContractTest'` → FAIL.
- [ ] **Step 3: Implement.** `VentasDAO.abiertos` = una consulta de `Venta_pedido` (`FACTURADO_EN IS NULL AND (FECHA >= ? OR ORIGEN = 'ERP')`,
  o con cerrados `FACTURADO_EN >= ?`) + sus `Venta_linea` + `Venta_complemento`; el controlador junta con `filasDao` /
  `VistaFilas.vistasDe` por `ID_FILA`. `conflictoErp` = `L_ERP` (columna L) o `"OK"`/`""` (columna M).
- [ ] **Step 4: Run** `mvn -q test` (todo) → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(ventas): API de la vista Simulador (nota, OK, espera, conflictos) y filas del Simulador editables en fase 2"`

---

### Task 9: Aviso de tarifa (nota de la celda G)

**Files:**
- Modify: `src/main/java/com/reparaciones/servidor/pedidos/ClienteSheets.java` (método nuevo)
- Modify: `src/main/java/com/reparaciones/servidor/ventas/SincroVentas.java`
- Test: `ClienteSheetsTest.java`, `SincroVentasTest.java` (añadir)

**Interfaces:**
- Produces: `public Map<Integer, String> notas(String hoja, String pestana, String columna, int desde, int hasta)` en
  `ClienteSheets`: `GET {API}{hoja}?ranges='pestaña'!G{desde}:G{hasta}&fields=sheets.data.rowData.values.note` → fila real → nota
  (solo las no vacías).
- `SincroVentas.despuesDeAplicar`: con fase 2, una llamada a `notas(..., "G", primeraFilaLeida, ultimaFilaLeida)`; la nota de la
  fila de cada móvil, si empieza por el texto que pone el script de tarifas (`contains("tarifa")`, sin mayúsculas), va como
  `avisoPrecio` en `LineaLeida` (recortada a 250). Si la llamada falla, se registra la clase de excepción y se sigue sin avisos.
- [ ] **Step 1: Tests**: `ClienteSheetsTest.notasDevuelveLaNotaDeCadaFilaConSuNumeroReal` (respuesta JSON con `rowData` de 3 filas,
  la segunda sin nota → `{10: "…", 12: "…"}`), `SincroVentasTest.laNotaDeTarifaDeLaGVaComoAvisoDePrecio` y
  `unFalloAlLeerLasNotasNoParaLaLectura`.
- [ ] **Step 2-4:** FAIL → implementar → `mvn -q test` PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(ventas): el aviso de tarifa de la celda G sale en la linea"`

---

## Tareas de la web

### Task 10: Tipos y API de ventas

**Files:**
- Modify: `gestion-reparaciones-web/api/openapi.json`, `src/shared/api/schema.d.ts`, `src/shared/api/client.ts` (exportar tipos)
- Create: `src/modules/ventas/simulador/api.ts`
- Test: `src/modules/ventas/simulador/api.test.tsx`

**Interfaces:**
- Produces: `useListaPedidosVenta({ cerrados })`, `usePonerNota()`, `usePonerOk()`, `usePonerEspera()`, `usePonerNotaPedido()`,
  `useResolverConflicto()`; tipos `PedidoVentaVista`, `LineaVentaVista`, `ListaPedidosVenta`, `EstadoVolcadoVista`.
  `CLAVE_VENTAS = ['ventas', 'simulador']`. Todas las mutaciones mandan `Idempotency-Key` (`crearClavesIdempotencia`, como
  `usePonerImei`) e invalidan `CLAVE_VENTAS` y `CLAVE_FILAS` (Pedidos) al terminar. `useListaPedidosVenta` refresca cada 20 s
  (`refetchInterval: 20_000`) para ver el volcado.

- [ ] **Step 1:** `cp ../gestion-reparaciones-servidor/target/openapi.json api/openapi.json && npm run api:types:offline`
  (el `openapi.json` sale de `mvn test` del servidor con Task 8 hecha).
- [ ] **Step 2: Failing test** (`api.test.tsx`, con el `server` de MSW/fetch simulado que usan los `api.test.tsx` de `telefonos`):
  `usePonerNota` hace `PUT /api/ventas/simulador/lineas/7/nota` con `{ nota: 'Llega 29' }` y la cabecera de idempotencia;
  `useListaPedidosVenta` devuelve los pedidos; un 409 sale como error con el texto del servidor.
- [ ] **Step 3: Run** `npx vitest run src/modules/ventas/simulador/api.test.tsx` → FAIL; implementar; → PASS.
- [ ] **Step 4: Commit** `git commit -m "feat(ventas): tipos y API de la vista Simulador"`

### Task 11: Vista de bloques

**Files:**
- Create: `src/modules/ventas/simulador/bloques.ts` (+ `bloques.test.ts`)
- Create: `src/modules/ventas/simulador/VistaSimulador.tsx`, `CabeceraPedidoVenta.tsx`, `LineasPedidoVenta.tsx`
  (+ `VistaSimulador.test.tsx`)
- Modify: `src/modules/telefonos/pedidos/PedidosPage.tsx`

**Interfaces:**
- `bloques.ts` (puro): `pendientes(p)`, `moviles(p)`, `avisos(p)` (conflictos + aviso de precio en contra + sin stock),
  `visible(p, filtros)`, `etiquetaOrigen(origen)` → `'Marketplace' | 'Hoja' | 'Web' | 'ERP'`,
  `textoPendienteVolcar(l, ahora)`.
- `VistaSimulador({ desde, hasta })`: barra (cliente, «Solo pendientes», «Con avisos», «Ver cerrados», buscador) + estado
  («Última lectura del Simulador hace X min · cola de volcado vacía | N pendiente(s)»; si `ultimoError`, en rojo; si
  `pendientesViejas > 0`, «Hay cambios sin volcar desde hace más de 15 min») + un bloque por pedido (los abiertos por defecto
  desplegados si tienen pendientes).
- `CabeceraPedidoVenta`: una línea de 40 px como `almacen/pedidos/bloques/CabeceraBloque.tsx` (mismas clases):
  `▼ 6605 · cliente · 14/12 · 7/8 pendientes · ⚠ 2 · [chip origen] · id 6b1b… · [En espera] · [Facturado] · ⋮`.
  Menú ⋮ (`MenuBloqueContextual` de almacén si encaja; si no, `DropdownMenu` de `@/shared/ui`): «Poner en espera / Quitar espera»,
  «Nota del pedido…». (Editar y Cancelar son de la entrega 2: no salen.)
- `LineasPedidoVenta`: tabla `SKU · Cant. · Precio · IMEI / nota · OK · Estado · ✎`.
  - IMEI: `CeldaImei` de `telefonos/pedidos` con `fila = linea.fila`; el estado `abierta` lo lleva la tabla (`useState<number|null>`).
  - Nota: si no hay IMEI, el texto de la nota en azul en la celda (`linea.nota`); el botón ✎ abre un `Popover` con un campo
    (máx. 60) y «Guardar» → `usePonerNota`.
  - OK: `Checkbox` deshabilitado sin IMEI (título «Para dar el OK hace falta el IMEI») o si el pedido está facturado.
  - Estado: chips como el prototipo: reservado / sin stock / en espera (de la `FilaVista`), aviso de precio (`avisoPrecio`, título =
    texto entero), «⏳ pendiente de volcar» (con `ultimoError` en el título), «Cambiada en el Simulador».
  - Conflicto: fila extra debajo con «Cambiada en el Simulador: el ERP tenía X, en la hoja pone Y. El ERP no la pisa.» y los
    botones «Quedarme con lo de la hoja» / «Volver a escribir lo del ERP» → `useResolverConflicto`.
  - Complementos al final, en gris, sin celda ni OK.
- `PedidosPage`: si `e.vista === 'simulador'` y la lista de ventas dice `estado.escribir`, se pinta `<VistaSimulador …/>` en lugar
  de `TablaFilas`; con `escribir` false, todo como hoy.

- [ ] **Step 1: Failing tests** (`VistaSimulador.test.tsx`, con datos de prueba inventados en `datosPrueba.ts`):
  - pinta un bloque por pedido con su cabecera (`6605 · Marketplace B2B SL · …`) y el chip de origen;
  - los facturados no salen hasta marcar «Ver cerrados»;
  - el OK está deshabilitado en una línea sin IMEI y al marcarlo en otra llama a `PUT …/ok` con `{ ok: true }`;
  - ✎ → escribir «Llega 29» → `PUT …/nota`;
  - una línea con conflicto enseña los dos valores y «Quedarme con lo de la hoja» manda `{ quedarse: 'HOJA' }`;
  - «Poner en espera» del menú manda `PUT /pedidos/6605/espera` `{ espera: true }`;
  - con `estado.ultimoError` sale el aviso en rojo;
  - `bloques.test.ts`: recuentos, filtros y avisos.
  - `PedidosPage.test.tsx`: con `escribir` true, la vista Simulador es la de bloques; con false, la tabla de siempre.
- [ ] **Step 2: Run** `npx vitest run src/modules/ventas src/modules/telefonos/pedidos/PedidosPage.test.tsx` → FAIL.
- [ ] **Step 3: Implement.** Seguir el prototipo (`docs/superpowers/specs/assets/2026-12-14-ventas-simulador-bloques-prototipo.html`)
  en textos y orden; clases y colores de `CabeceraBloque` y `TablaFilas`.
- [ ] **Step 4: Run** `npx vitest run` (todo), `npx tsc --noEmit`, `npx eslint src/modules/ventas src/modules/telefonos/pedidos` → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(ventas): vista de bloques del Simulador (picar, nota, OK, espera y conflictos)"`

### Task 12: Versión 1.6.0, documentación y guion de preprod

**Files:**
- Modify: `gestion-reparaciones-web/package.json` (`"version": "1.6.0"`) y donde la web enseña la versión (mismo sitio que en la 1.5.5)
- Create: `docs/modulos/ventas.md` (raíz): qué hace, de dónde salen los datos, la escritura, quién manda, fallos, ajustes, Mermaid de §3 de la spec
- Modify: `docs/modulos/pedidos.md` §2.5 (fase 2: varios clientes y participante; enlace a `ventas.md`), `docs/arquitectura.md` §5 (`ventas` existe)
- Create (privado, fuera de git): `Apuntes/preprod/v160-preprod.md`

- [ ] **Step 1:** Escribir `docs/modulos/ventas.md` (genérico: «marketplace B2B», «hoja de peticiones», «reventa»), actualizar
  `pedidos.md` y `arquitectura.md`.
- [ ] **Step 2:** Guion de preprod (privado), con bloques `hostname; …` según `feedback_guion_comprobar_maquina`:
  P0 copia nueva del Simulador real solo con el activador de `comprobarRectificaciones` y la cuenta del ERP como Editor en la
  copia; P1 migración; P2 despliegue con `ventas.simulador.escribir=true` y `pedidos.simulador.hoja` = la copia; casos:
  R1 los pedidos de todos los clientes menos reventa salen en bloques; R2 picar un IMEI → L en la copia en ≤ 20 s; R3 nota → L;
  R4 OK → M «OK» verde y R con la hora; a los ≤ 30 min la E con la fecha si todo el pedido tiene OK; R5 cambiar a mano en la copia
  una L del ERP → «Cambiada en el Simulador» y las dos salidas; R6 quitar el permiso de editor → aviso y «pendiente de volcar»;
  devolverlo → se vuelca; R7 poner un pedido en espera suelta sus reservas; R8 apagar el interruptor → la vista vuelve a la de
  solo lectura y la lectura a un solo cliente.
- [ ] **Step 3: Commit** (web) `chore: 1.6.0`; (raíz) `docs(ventas): modulo de ventas, pedidos y arquitectura para la 1.6.0`.

---

## Revisión del plan contra la spec

| Spec | Tarea |
|---|---|
| §2.2 bloques, una vista | 6, 8, 11 |
| §2.3 todos menos reventa | 2, 3, 4 (`excluidos`) |
| §2.5 quién manda, «Cambiada en el Simulador» | 4, 6, 7, 8, 11 |
| §2.6 precios de la hoja | 6 (`PRECIO`), 9 (aviso) |
| §2.7 todas reservan (canal SIMULADOR) | 2, 3 (las filas nuevas entran con `Canal.SIMULADOR`; la reserva existente no cambia) |
| §2.8 pedidos de script: solo IMEI, nota, OK | 8, 11 (no hay editar ni cancelar en la entrega 1) |
| §2.13 rol LOGISTICA | 8 |
| §4 lectura, cabecera, origen, complementos, nota de la G | 3, 6, 9 |
| §5 cola, comprobación antes y después, OK con color, R, sin E | 5, 7 |
| §5 interruptor | 4, 7, 8 |
| §6 pantallas | 11 |
| §7 fallos (Google caído, 403, celda cambiada, fila que no está, 409) | 7, 8, 11 |
| §10 pruebas y preprod | todas + 12 |
| Entregas 2 y 3 (crear/editar, Order id, marcas ocultas, hoja de peticiones) | fuera de este plan |
