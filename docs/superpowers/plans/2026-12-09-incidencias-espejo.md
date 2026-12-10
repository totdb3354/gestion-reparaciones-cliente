# Posventa › Incidencias, etapa 1: espejo de solo lectura (1.6.0) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que Logística vea en el ERP, en solo lectura y puestas al día cada noche, las incidencias de los revendedores que hoy
se trabajan en la app externa, con las mismas pantallas y avisos y enganchadas a técnicos, usuarios, IMEI y ventas del ERP.

**Architecture:**
- **Importación.** Una tarea programada del servidor busca en Drive la copia SQLite de cada noche (`incidencias-AAAA-MM-DD.db`),
  la abre en solo lectura, la traduce a tablas propias del ERP y sustituye el espejo entero en una transacción, con frenos.
- **Lectura.** Un servicio de solo lectura calcula los avisos y las relaciones con las reglas de la app externa y lo sirve en
  `/api/incidencias/**` a quien tiene LOGISTICA.
- **Web.** Un módulo nuevo `posventa` pinta la pantalla del prototipo aprobado, y una marca compartida señala los IMEI con
  incidencia en otras pantallas.

**Tech Stack:**
- servidor: Spring Boot 3, JdbcTemplate, MariaDB y `org.xerial:sqlite-jdbc` (nuevo);
- web: React, TypeScript, TanStack Query, Vitest, MSW y Playwright.

**Spec:** `docs/superpowers/specs/2026-12-09-incidencias-espejo-design.md` (raíz). **Prototipo:**
`docs/superpowers/specs/assets/2026-12-09-incidencias-espejo-prototipo.html`.

## Global Constraints

- **Versión 1.6.0** en web (`package.json`) y servidor (`pom.xml`), reservada en `Apuntes/versiones.md`. Tres números.
- **Todo es solo lectura.** No hay ninguna ruta de escritura en `/api/incidencias/**`. La única escritura es la de la importación.
- **Autorización:** todas las rutas llevan `@PreAuthorize("hasRole('LOGISTICA')")` en la clase. TECNICO recibe 403; ADMIN puede,
  por sus roles efectivos.
- **Textos de estados y soluciones**, exactos (los de la app externa):
  - Estados: `abierta` «Abierta», `llegada` «Ha llegado», `reparacion` «En reparación», `pieza` «Esperando pieza», `cliente`
    «Esperando al cliente», `devolver` «Lista para devolver», `enviada` «Enviada de vuelta», `cerrada` «Cerrada». Una atascada
    se rotula «Sin revisar».
  - Soluciones: `reparado` «Reparado», `reemplazado` «Reemplazado», `sin_fallo` «Sin fallo», `abono` «Abono / reembolso»,
    `rechazada` «Rechazada (plazo / manipulado)», `devuelto` «Devuelto sin reparar», `no_nuestro` «No es nuestro», `stock`
    «Metido a stock».
- **Motivos fijos** (clave → texto, en este orden): bat «Batería», lcd «Pantalla», cam «Cámara», sonido «Sonido / micrófono»,
  reinicia «Se reinicia», botones «Botones», red «Red / cobertura», FACE «Face ID / Touch ID», estetico «Estético», placa
  «Placa», rotura «Rotura», pieza «Pieza no original», ESIM «eSIM», Bloqueado «Bloqueado», software «Software», cliente «Del
  cliente», sinmotivo «Sin motivo», error «Error», Extravio «Extravío», otro «Otro», no_enciende «No enciende», carga «No carga».
- **Avisos por tarde** (días naturales completos desde `ESTADO_DESDE`; salta si son **más** que el umbral):

  | Estado | Umbral | Texto |
  |---|---|---|
  | abierta con `recogida_pendiente` | 1 | «Lleva N días sin pedir la recogida» |
  | abierta | 7 | «Lleva N días esperando el móvil» |
  | llegada | 2 | «Lleva N días sin revisar» |
  | reparacion | 3 | «Lleva N días en reparación» |
  | pieza | 10 | «Lleva N días esperando una pieza» |
  | cliente | 5 | «Lleva N días esperando al cliente» |
  | devolver | 2 | «Lleva N días sin enviarse» |

  Las atascadas, las finales (`enviada`, `cerrada`) y las del archivo no avisan.
- **Hora de Madrid** (`ZoneId.of("Europe/Madrid")`) en todo cálculo de fechas. El `Clock` se inyecta en las pruebas.
- **Frenos de la importación:** no se aplica si faltan tablas o columnas, si la copia no trae incidencias o si trae menos del
  **90 %** de la última aplicada. Una copia rechazada no se reintenta; un `ERROR` (Drive o base de datos) sí.
- **Repositorios públicos.** En el código, las pruebas y `docs/` no van:
  - nombres de personas, de talleres ni de la app externa o su bot;
  - IDs de carpetas ni de hojas.

  Las firmas automáticas se configuran con `incidencias.espejo.firmas`. Los datos de prueba son inventados: IMEI `3500000000…`
  y clientes «Cliente Prueba …».
- **Un módulo web no importa de otro.** Lo que usan IMEIs y Stock de teléfonos va en `src/shared/`.
- **Commits** sin `Co-Authored-By`. **No** se hace merge, push, tag ni despliegue sin el OK del usuario.
- **Copias de trabajo**, que las crea la Task 0:
  - servidor: `C:\Users\dev\Documents\wt\servidor-incidencias-espejo`, rama `dev_incidencias_espejo`;
  - web: `C:\Users\dev\Documents\wt\web-incidencias-espejo`, rama `dev_incidencias_espejo`;
  - raíz (docs): `C:\Users\dev\Documents\wt\docs-incidencias-espejo`, rama `docs_incidencias_espejo` (ya existe).
- **Comandos** con la herramienta Bash:
  - Maven: `/c/Users/dev/tools/apache-maven-3.9.16/bin/mvn`;
  - web: `npm` en su copia.
  - Las `@SpringBootTest` no necesitan la base levantada si mockean los DAO.

## Mapa de ficheros

**Servidor** (`src/main/java/com/reparaciones/servidor/posventa/`):

| Fichero | Responsabilidad |
|---|---|
| `ReglasIncidencia.java` | Reglas puras: textos, aviso por tarde, a quién le toca, garantía, sin venta, días |
| `Nombres.java` | Normalizar nombres para emparejar |
| `Emparejador.java` | Nombre → técnico del ERP, taller externo o usuario |
| `LectorCopia.java` | Abrir la copia SQLite en solo lectura, validar su forma y leer sus filas |
| `Espejo.java` | Records del espejo traducido (incidencia, hijas, lo no traducido) |
| `Traductor.java` | Copia → `Espejo` (JSON de cada incidencia a columnas y filas) |
| `EspejoDAO.java` | Escritura del espejo (sustituir en una transacción), registro de importaciones y datos para el emparejador |
| `ImportadorIncidencias.java` | Una pasada: elegir copia, descargar, frenos, traducir, aplicar y registrar |
| `TareaEspejoIncidencias.java` | `@Scheduled`, solo con `incidencias.espejo.activo=true` |
| `IncidenciasDAO.java` | Lecturas del espejo y de lo que sabe el ERP de un IMEI |
| `IncidenciasService.java` | Lista, ficha, contador, IMEI abiertos, estado del espejo e importaciones (con `Clock`) |
| `IncidenciasController.java` | `/api/incidencias/**` (LOGISTICA) |
| `VistasIncidencias.java` | Records de respuesta (lo que ve OpenAPI) |

**Cambios en ficheros existentes:**
- `nsys/ClienteDrive.java`: `listar(carpeta, contiene)`.
- `pom.xml`: `sqlite-jdbc` y versión 1.6.0.
- `sql/crear_bd.sql`.
- `sql/migracion-incidencias-espejo.sql` (nuevo).
- `scripts/copia-incidencias-prueba.py` (nuevo: genera la copia inventada de preprod).

**Pruebas** (`src/test/java/com/reparaciones/servidor/posventa/`):
- una por clase;
- `CopiaDePrueba.java` (ayudante que escribe copias SQLite inventadas);
- `DdlIncidenciasTest.java`;
- `IncidenciasAutorizacionTest.java`.

**Web** (`src/`):

| Fichero | Responsabilidad |
|---|---|
| `modules/posventa/api.ts` | Hooks de lista, ficha, contador e importaciones |
| `modules/posventa/rutas.tsx` | Enlaces del grupo «Posventa» y guarda `RequiereAccesoPosventa` |
| `modules/posventa/BadgeIncidencias.tsx` | Número rojo del menú |
| `modules/posventa/incidencias/textos.ts` | Textos de estados, soluciones, cómo avisó y cómo llega |
| `modules/posventa/incidencias/vista.ts` | Lógica pura: pestañas, filtros, búsqueda, «Hay más en…», secciones y recorrido |
| `modules/posventa/incidencias/IncidenciasPage.tsx` | Página: franja, pestañas, barra y cuerpo |
| `modules/posventa/incidencias/FranjaEspejo.tsx` | Estado del espejo y botón «Comprobación» |
| `modules/posventa/incidencias/TablaIncidencias.tsx` | Tabla y secciones de «Por hacer» |
| `modules/posventa/incidencias/Tablero.tsx` | 7 columnas, sin arrastrar |
| `modules/posventa/incidencias/FichaIncidencia.tsx` | Panel o «Ver en grande», tres columnas, notas e historial |
| `modules/posventa/incidencias/Comprobacion.tsx` | Importaciones, por estado y lo no traducido |
| `shared/api/incidenciasAbiertas.ts` | `useImeisConIncidencia()` (LOGISTICA, caché de 5 min) |
| `shared/ui/MarcaIncidencia.tsx` | Pastilla «Incidencia R…» que abre la ficha |

**Cambios en ficheros existentes:**
- `app/shell/navegacion.ts`, `app/shell/SubNav.tsx`, `shared/lib/enlaces.ts` y `app/router.tsx`;
- `modules/taller/imeis/ImeisPage.tsx` y `modules/telefonos/stock/columnas.tsx`;
- `shared/api/client.ts`, `shared/api/schema.d.ts` y `api/openapi.json`;
- `test/server.ts`;
- `package.json` y `CHANGELOG.md`.

Las E2E van en `tests/e2e/incidencias.spec.ts`.

**Raíz:**
- `docs/modulos/posventa-incidencias.md` (nuevo);
- `README.md` y `docs/arquitectura.md` (enlace al módulo);
- el estado de este plan.

---

### Task 0: Copias de trabajo

- [ ] **Step 1:** Crear las dos copias desde `origin/main` (servidor `652b72d` o posterior, web `29f30ef` o posterior):

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor fetch -q origin && git -C gestion-reparaciones-servidor worktree add -b dev_incidencias_espejo ../../wt/servidor-incidencias-espejo origin/main
git -C gestion-reparaciones-web fetch -q origin && git -C gestion-reparaciones-web worktree add -b dev_incidencias_espejo ../../wt/web-incidencias-espejo origin/main
cd ../wt/web-incidencias-espejo && npm ci
```

- [ ] **Step 2:** Comprobar que el punto de partida está en verde.

```bash
cd /c/Users/dev/Documents/wt/servidor-incidencias-espejo && /c/Users/dev/tools/apache-maven-3.9.16/bin/mvn -q test
cd /c/Users/dev/Documents/wt/web-incidencias-espejo && npm test
```

Esperado:
- servidor: todo en verde;
- web: todo en verde salvo `PedidosFiltros` («con menos de 2 caracteres…»), que ya falla en `main`.

Si hay otra diferencia, PARAR y avisar.

---

### Task 1: Tablas, migración, dependencia y versión (servidor)

**Files:**
- Create: `sql/migracion-incidencias-espejo.sql`
- Modify: `sql/crear_bd.sql` (al final, tras `Pedido_lectura`)
- Modify: `pom.xml` (versión `1.6.0`; dependencia `org.xerial:sqlite-jdbc`)
- Test: `src/test/java/com/reparaciones/servidor/posventa/DdlIncidenciasTest.java`

**Interfaces:**
- Produces: las tablas `Motivo_incidencia`, `Reparador_externo`, `Incidencia`, `Incidencia_motivo`, `Incidencia_tecnico`,
  `Incidencia_nota`, `Incidencia_historial`, `Incidencia_foto` e `Incidencia_importacion`, con estos nombres de columna exactos.

- [ ] **Step 1: Write the failing test**

```java
package com.reparaciones.servidor.posventa;

import org.junit.jupiter.api.Test;

import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

/** Las tablas del espejo de incidencias (1.6.0): el CREATE TABLE de la migración (el que se aplica en la VM) y el de crear_bd.sql
 *  son el mismo, la migración se puede repetir sin daño y trae los 22 motivos fijos. */
class DdlIncidenciasTest {

    static final List<String> TABLAS = List.of("Motivo_incidencia", "Reparador_externo", "Incidencia", "Incidencia_motivo",
            "Incidencia_tecnico", "Incidencia_nota", "Incidencia_historial", "Incidencia_foto", "Incidencia_importacion");

    private static List<String> crear(String fichero, String tabla) throws Exception {
        List<String> lineas = new ArrayList<>();
        boolean dentro = false;
        for (String linea : Files.readAllLines(Path.of("sql", fichero), StandardCharsets.UTF_8)) {
            String l = linea.replace("CREATE TABLE IF NOT EXISTS ", "CREATE TABLE ");
            if (l.startsWith("CREATE TABLE " + tabla + " (")) dentro = true;
            if (dentro) lineas.add(l.stripTrailing());
            if (dentro && l.startsWith(");")) break;
        }
        assertFalse(lineas.isEmpty(), tabla + " en " + fichero);
        return lineas;
    }

    @Test void lasNueveTablasSonIgualesEnLaMigracionYEnCrearBd() throws Exception {
        for (String t : TABLAS) assertEquals(crear("crear_bd.sql", t), crear("migracion-incidencias-espejo.sql", t), t);
    }

    @Test void laMigracionSePuedeRepetir() throws Exception {
        String sql = Files.readString(Path.of("sql", "migracion-incidencias-espejo.sql"), StandardCharsets.UTF_8);
        for (String t : TABLAS) assertTrue(sql.contains("CREATE TABLE IF NOT EXISTS " + t + " ("), t);
        assertTrue(sql.contains("INSERT IGNORE INTO Motivo_incidencia"));
    }

    @Test void traeLosVeintidosMotivosFijos() throws Exception {
        String sql = Files.readString(Path.of("sql", "migracion-incidencias-espejo.sql"), StandardCharsets.UTF_8);
        for (String clave : List.of("bat", "lcd", "cam", "sonido", "reinicia", "botones", "red", "FACE", "estetico", "placa", "rotura",
                "pieza", "ESIM", "Bloqueado", "software", "cliente", "sinmotivo", "error", "Extravio", "otro", "no_enciende", "carga"))
            assertTrue(sql.contains("('" + clave + "', "), clave);
    }

    @Test void laIncidenciaTieneIndicesPorImeiImeiNuevoEstadoYCaja() throws Exception {
        String t = String.join("\n", crear("crear_bd.sql", "Incidencia"));
        for (String k : List.of("KEY idx_inc_imei (IMEI)", "KEY idx_inc_imei_nuevo (IMEI_NUEVO)", "KEY idx_inc_estado (ESTADO)",
                "KEY idx_inc_caja (CAJA)", "UNIQUE KEY uq_inc_numero (NUMERO)"))
            assertTrue(t.contains(k), k);
    }
}
```

- [ ] **Step 2:** Ejecutar `mvn -q test -Dtest=DdlIncidenciasTest`. Esperado: FAIL («Motivo_incidencia en crear_bd.sql»).

- [ ] **Step 3: Write the migration.** `sql/migracion-incidencias-espejo.sql`. Copiar los mismos `CREATE TABLE` (sin
  `IF NOT EXISTS`) al final de `crear_bd.sql`, y también el `INSERT IGNORE` de los motivos.

```sql
-- 1.6.0 Posventa › Incidencias, etapa 1 (spec 2026-12-09-incidencias-espejo-design.md): el espejo de solo lectura de las
-- incidencias de la app externa. Solo añade tablas; se puede volver a ejecutar sin daño. La versión anterior no las usa.

CREATE TABLE IF NOT EXISTS Motivo_incidencia (
    CLAVE   VARCHAR(40)  NOT NULL,
    TEXTO   VARCHAR(80)  NOT NULL,
    ORIGEN  VARCHAR(10)  NOT NULL COMMENT 'FIJO o ANADIDO (añadido en la app externa)',
    ORDEN   INT          NOT NULL DEFAULT 999,
    PRIMARY KEY (CLAVE)
);

CREATE TABLE IF NOT EXISTS Reparador_externo (
    ID_EXT  INT          NOT NULL AUTO_INCREMENT,
    NOMBRE  VARCHAR(100) NOT NULL,
    ACTIVO  TINYINT(1)   NOT NULL DEFAULT 1,
    PRIMARY KEY (ID_EXT),
    UNIQUE KEY uq_ext_nombre (NOMBRE)
);

CREATE TABLE IF NOT EXISTS Incidencia (
    ID_INC               INT           NOT NULL COMMENT 'El mismo id que en la app externa',
    NUMERO               VARCHAR(20)   NOT NULL,
    CAJA                 VARCHAR(30)   NULL,
    CREADA               DATETIME      NULL,
    FECHA_APROX          TINYINT(1)    NOT NULL DEFAULT 0,
    AVISO                VARCHAR(20)   NULL COMMENT 'Como aviso el cliente: web, simulador, telefono, whatsapp, tienda o importada',
    CLIENTE              VARCHAR(200)  NULL,
    PEDIDO               VARCHAR(60)   NULL,
    COMPRA               DATE          NULL,
    SKU                  VARCHAR(60)   NULL,
    MODELO               VARCHAR(120)  NULL,
    IMEI                 VARCHAR(40)   NULL,
    IMEI_NUEVO           VARCHAR(40)   NULL,
    MOTIVO_TEXTO         TEXT          NULL,
    ESTADO               VARCHAR(20)   NOT NULL,
    ESTADO_DESDE         DATETIME      NULL,
    ATASCADA             TINYINT(1)    NOT NULL DEFAULT 0,
    ARCHIVO              TINYINT(1)    NOT NULL DEFAULT 0 COMMENT 'Hoja antigua: no sale en las pestañas',
    COMO_LLEGA           VARCHAR(30)   NULL,
    RECOGIDA_NUM         VARCHAR(60)   NULL,
    SEGUIMIENTO_LLEGADA  VARCHAR(80)   NULL,
    LLEGADA              DATETIME      NULL,
    LLEGADA_QUIEN        VARCHAR(100)  NULL,
    LLEGADA_ID_USU       INT           NULL,
    LLEGA_CAJA           TINYINT(1)    NOT NULL DEFAULT 0,
    LLEGA_COMPLEMENTOS   TINYINT(1)    NOT NULL DEFAULT 0,
    REPARADOR_ID_TEC     INT           NULL,
    REPARADOR_ID_EXT     INT           NULL,
    REPARADOR_TEXTO      VARCHAR(100)  NULL,
    SOLUCION             VARCHAR(30)   NULL,
    SOLUCION_MOTIVO      TEXT          NULL,
    PRESUPUESTO          DECIMAL(8,2)  NULL,
    ACEPTA               TINYINT(1)    NULL COMMENT 'NULL = sin respuesta',
    DIAGNOSTICO_TEXTO    TEXT          NULL,
    VUELTA_TRANSPORTISTA VARCHAR(60)   NULL,
    VUELTA_SEGUIMIENTO   VARCHAR(80)   NULL,
    VUELTA_FECHA         DATE          NULL,
    VUELTA_JUNTO         VARCHAR(20)   NULL COMMENT 'Numero de la incidencia con la que salio en el mismo paquete',
    CIERRE_MOTIVO        TEXT          NULL,
    DOC_TIPO             VARCHAR(20)   NULL,
    DOC_NUM              VARCHAR(30)   NULL,
    TELEFONO             VARCHAR(40)   NULL,
    EMAIL                VARCHAR(150)  NULL,
    DIRECCION            VARCHAR(300)  NULL,
    WEB_CASO_ID          INT           NULL,
    WEB_ENVIO            VARCHAR(40)   NULL,
    WEB_CLIENTE_ID       INT           NULL,
    WEB_EMAIL            VARCHAR(150)  NULL,
    WEB_TELEFONO         VARCHAR(40)   NULL,
    WEB_RECOGIDA         VARCHAR(200)  NULL,
    WEB_SEGUIMIENTO      VARCHAR(80)   NULL,
    EXCEL_ESTADO         TEXT          NULL,
    EXCEL_TECNICOS       VARCHAR(300)  NULL,
    EXCEL_CHECK_IMEI     VARCHAR(60)   NULL,
    EXCEL_RECEPCION      VARCHAR(40)   NULL,
    VERSION              INT           NOT NULL DEFAULT 0,
    PRIMARY KEY (ID_INC),
    UNIQUE KEY uq_inc_numero (NUMERO),
    KEY idx_inc_imei (IMEI),
    KEY idx_inc_imei_nuevo (IMEI_NUEVO),
    KEY idx_inc_estado (ESTADO),
    KEY idx_inc_caja (CAJA),
    CONSTRAINT fk_inc_tecnico FOREIGN KEY (REPARADOR_ID_TEC) REFERENCES Tecnico (ID_TEC),
    CONSTRAINT fk_inc_externo FOREIGN KEY (REPARADOR_ID_EXT) REFERENCES Reparador_externo (ID_EXT),
    CONSTRAINT fk_inc_llegada_usu FOREIGN KEY (LLEGADA_ID_USU) REFERENCES Usuario (ID_USU) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS Incidencia_motivo (
    ID_INC  INT          NOT NULL,
    TIPO    VARCHAR(10)  NOT NULL COMMENT 'CLIENTE (lo que dice el cliente) o ENCONTRADO',
    CLAVE   VARCHAR(40)  NOT NULL,
    ORDEN   INT          NOT NULL,
    PRIMARY KEY (ID_INC, TIPO, ORDEN),
    CONSTRAINT fk_incmot_inc FOREIGN KEY (ID_INC) REFERENCES Incidencia (ID_INC) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS Incidencia_tecnico (
    ID_INC  INT          NOT NULL,
    ORDEN   INT          NOT NULL,
    ID_TEC  INT          NULL,
    ID_EXT  INT          NULL,
    NOMBRE  VARCHAR(100) NOT NULL COMMENT 'El nombre tal como venia',
    PRIMARY KEY (ID_INC, ORDEN),
    CONSTRAINT fk_inctec_inc FOREIGN KEY (ID_INC) REFERENCES Incidencia (ID_INC) ON DELETE CASCADE,
    CONSTRAINT fk_inctec_tec FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC),
    CONSTRAINT fk_inctec_ext FOREIGN KEY (ID_EXT) REFERENCES Reparador_externo (ID_EXT)
);

CREATE TABLE IF NOT EXISTS Incidencia_nota (
    ID_NOTA INT          NOT NULL AUTO_INCREMENT,
    ID_INC  INT          NOT NULL,
    FECHA   DATETIME     NULL,
    QUIEN   VARCHAR(100) NULL,
    ID_USU  INT          NULL,
    TEXTO   TEXT         NOT NULL,
    PRIMARY KEY (ID_NOTA),
    KEY idx_incnota_inc (ID_INC),
    CONSTRAINT fk_incnota_inc FOREIGN KEY (ID_INC) REFERENCES Incidencia (ID_INC) ON DELETE CASCADE,
    CONSTRAINT fk_incnota_usu FOREIGN KEY (ID_USU) REFERENCES Usuario (ID_USU) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS Incidencia_historial (
    ID_HIST INT          NOT NULL AUTO_INCREMENT,
    ID_INC  INT          NULL COMMENT 'NULL = cambio en una lista',
    FECHA   DATETIME     NULL,
    QUIEN   VARCHAR(100) NULL,
    ID_USU  INT          NULL,
    CAMPO   VARCHAR(60)  NOT NULL,
    ANTES   TEXT         NULL,
    DESPUES TEXT         NULL,
    PRIMARY KEY (ID_HIST),
    KEY idx_inchist_inc (ID_INC),
    CONSTRAINT fk_inchist_inc FOREIGN KEY (ID_INC) REFERENCES Incidencia (ID_INC) ON DELETE CASCADE,
    CONSTRAINT fk_inchist_usu FOREIGN KEY (ID_USU) REFERENCES Usuario (ID_USU) ON DELETE SET NULL
);

CREATE TABLE IF NOT EXISTS Incidencia_foto (
    ID_INC    INT          NOT NULL,
    ARCHIVO   VARCHAR(300) NOT NULL,
    PENDIENTE TINYINT(1)   NOT NULL DEFAULT 0 COMMENT '1 = la app externa aun no la habia descargado de la web',
    PRIMARY KEY (ID_INC, ARCHIVO),
    CONSTRAINT fk_incfoto_inc FOREIGN KEY (ID_INC) REFERENCES Incidencia (ID_INC) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS Incidencia_importacion (
    ID_IMP       INT          NOT NULL AUTO_INCREMENT,
    FICHERO      VARCHAR(120) NOT NULL,
    ID_DRIVE     VARCHAR(120) NULL,
    FECHA_COPIA  DATE         NOT NULL COMMENT 'La fecha del nombre del fichero',
    FECHA_DATOS  DATETIME     NULL COMMENT 'Cuando se modifico la copia en Drive (hora de Madrid)',
    INICIO       DATETIME     NOT NULL,
    FIN          DATETIME     NULL,
    RESULTADO    VARCHAR(10)  NOT NULL COMMENT 'EN_CURSO, OK, RECHAZADO o ERROR',
    TOTAL        INT          NULL,
    POR_ESTADO   TEXT         NULL COMMENT 'JSON {estado: n}',
    NO_TRADUCIDO TEXT         NULL COMMENT 'JSON [{tipo, valor, cuantas, ejemplo}]',
    MODO_PRUEBA  TINYINT(1)   NOT NULL DEFAULT 0,
    MOTIVO       VARCHAR(500) NULL,
    PRIMARY KEY (ID_IMP),
    KEY idx_incimp_fecha (FECHA_COPIA)
);

INSERT IGNORE INTO Motivo_incidencia (CLAVE, TEXTO, ORIGEN, ORDEN) VALUES
    ('bat', 'Batería', 'FIJO', 1), ('lcd', 'Pantalla', 'FIJO', 2), ('cam', 'Cámara', 'FIJO', 3),
    ('sonido', 'Sonido / micrófono', 'FIJO', 4), ('reinicia', 'Se reinicia', 'FIJO', 5), ('botones', 'Botones', 'FIJO', 6),
    ('red', 'Red / cobertura', 'FIJO', 7), ('FACE', 'Face ID / Touch ID', 'FIJO', 8), ('estetico', 'Estético', 'FIJO', 9),
    ('placa', 'Placa', 'FIJO', 10), ('rotura', 'Rotura', 'FIJO', 11), ('pieza', 'Pieza no original', 'FIJO', 12),
    ('ESIM', 'eSIM', 'FIJO', 13), ('Bloqueado', 'Bloqueado', 'FIJO', 14), ('software', 'Software', 'FIJO', 15),
    ('cliente', 'Del cliente', 'FIJO', 16), ('sinmotivo', 'Sin motivo', 'FIJO', 17), ('error', 'Error', 'FIJO', 18),
    ('Extravio', 'Extravío', 'FIJO', 19), ('otro', 'Otro', 'FIJO', 20), ('no_enciende', 'No enciende', 'FIJO', 21),
    ('carga', 'No carga', 'FIJO', 22);
```

En `pom.xml`:
- poner `<version>1.6.0</version>` en el proyecto;
- añadir la dependencia que sigue. Fijar la última 3.x estable publicada en Maven Central y anotar en el commit la que se fija.

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.47.1.0</version>
</dependency>
```

- [ ] **Step 4:** `mvn -q test -Dtest=DdlIncidenciasTest` → PASS. Después, `mvn -q test` → todo en verde.
- [ ] **Step 5: Commit**

```bash
git add sql/migracion-incidencias-espejo.sql sql/crear_bd.sql pom.xml src/test/java/com/reparaciones/servidor/posventa/DdlIncidenciasTest.java
git commit -m "feat(posventa): tablas del espejo de incidencias, sqlite-jdbc y versión 1.6.0"
```

---

### Task 2: Reglas de la incidencia (servidor)

**Files:**
- Create: `src/main/java/com/reparaciones/servidor/posventa/ReglasIncidencia.java`
- Test: `src/test/java/com/reparaciones/servidor/posventa/ReglasIncidenciaTest.java`

**Interfaces:**
- Produces:
  - `ReglasIncidencia.ZONA` (`ZoneId`);
  - `ESTADOS` (`List<String>`, en orden);
  - `FINALES` (`Set<String>`);
  - `TEXTO_ESTADO` y `TEXTO_SOLUCION` (`Map<String,String>`).
  - `static Optional<String> aviso(String estado, String comoLlega, LocalDateTime estadoDesde, boolean atascada, boolean archivo, LocalDateTime ahora)`
  - `static String quienToca(String estado, String comoLlega, boolean atascada)`. Devuelve `"TOCA"`, `"ESPERA"`, `"CLIENTE"`,
    `"PIEZA"` o `null` si es final.
  - `static Boolean fueraDeGarantia(LocalDate compra, LocalDateTime creada)`. `null` si no hay compra.
  - `static boolean sinVenta(String pedido)`
  - `static long dias(LocalDateTime desde, LocalDateTime hasta)`. Días naturales completos, nunca negativos.

- [ ] **Step 1: Write the failing test**

```java
package com.reparaciones.servidor.posventa;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;

/** Reglas de la app externa (spec 2026-12-09 §6): mismos umbrales, textos y casos de borde. */
class ReglasIncidenciaTest {

    static final LocalDateTime AHORA = LocalDateTime.of(2026, 12, 10, 9, 30);

    @ParameterizedTest
    @CsvSource({
            "abierta, cliente, 7, ",
            "abierta, cliente, 8, Lleva 8 días esperando el móvil",
            "abierta, recogida_pendiente, 1, ",
            "abierta, recogida_pendiente, 2, Lleva 2 días sin pedir la recogida",
            "abierta, recogida_pedida, 8, Lleva 8 días esperando el móvil",
            "llegada, cliente, 2, ",
            "llegada, cliente, 3, Lleva 3 días sin revisar",
            "reparacion, cliente, 3, ",
            "reparacion, cliente, 4, Lleva 4 días en reparación",
            "pieza, cliente, 10, ",
            "pieza, cliente, 11, Lleva 11 días esperando una pieza",
            "cliente, cliente, 5, ",
            "cliente, cliente, 6, Lleva 6 días esperando al cliente",
            "devolver, cliente, 2, ",
            "devolver, cliente, 3, Lleva 3 días sin enviarse",
            "enviada, cliente, 90, ",
            "cerrada, cliente, 90, ",
    })
    void avisoPorTardeEnSuBorde(String estado, String comoLlega, int dias, String esperado) {
        Optional<String> a = ReglasIncidencia.aviso(estado, comoLlega, AHORA.minusDays(dias), false, false, AHORA);
        assertEquals(Optional.ofNullable(esperado), a);
    }

    @Test void unDiaQueNoEstaCompletoNoCuenta() {
        assertEquals(Optional.empty(), ReglasIncidencia.aviso("llegada", "cliente", AHORA.minusDays(3).plusMinutes(1), false, false, AHORA));
    }

    @Test void atascadaArchivoOSinFechaNoAvisan() {
        LocalDateTime viejo = AHORA.minusDays(40);
        assertTrue(ReglasIncidencia.aviso("reparacion", "cliente", viejo, true, false, AHORA).isEmpty());
        assertTrue(ReglasIncidencia.aviso("reparacion", "cliente", viejo, false, true, AHORA).isEmpty());
        assertTrue(ReglasIncidencia.aviso("reparacion", "cliente", null, false, false, AHORA).isEmpty());
        assertTrue(ReglasIncidencia.aviso("raro", "cliente", viejo, false, false, AHORA).isEmpty());
    }

    @ParameterizedTest
    @CsvSource({
            "abierta, recogida_pendiente, false, TOCA", "abierta, cliente, false, ESPERA", "abierta, recogida_pedida, false, ESPERA",
            "llegada, cliente, false, TOCA", "reparacion, cliente, false, TOCA", "pieza, cliente, false, PIEZA",
            "cliente, cliente, false, CLIENTE", "devolver, cliente, false, TOCA", "abierta, cliente, true, TOCA",
            "reparacion, cliente, true, TOCA",
    })
    void aQuienLeToca(String estado, String comoLlega, boolean atascada, String esperado) {
        assertEquals(esperado, ReglasIncidencia.quienToca(estado, comoLlega, atascada));
    }

    @Test void unaFinalNoLeTocaANadie() {
        assertNull(ReglasIncidencia.quienToca("enviada", "cliente", false));
        assertNull(ReglasIncidencia.quienToca("cerrada", "cliente", true));
    }

    @Test void laGarantiaSonDoceMesesDesdeLaCompraHastaElDiaDeCreacion() {
        LocalDate compra = LocalDate.of(2025, 12, 10);
        assertFalse(ReglasIncidencia.fueraDeGarantia(compra, LocalDateTime.of(2026, 12, 10, 23, 0)));
        assertTrue(ReglasIncidencia.fueraDeGarantia(compra, LocalDateTime.of(2026, 12, 11, 0, 0)));
        assertNull(ReglasIncidencia.fueraDeGarantia(null, AHORA));
        assertNull(ReglasIncidencia.fueraDeGarantia(compra, null));
    }

    @Test void sinVentaEsPedidoVacioOProf() {
        assertTrue(ReglasIncidencia.sinVenta(null));
        assertTrue(ReglasIncidencia.sinVenta(" "));
        assertTrue(ReglasIncidencia.sinVenta("PROF"));
        assertFalse(ReglasIncidencia.sinVenta("Web 123"));
    }

    @Test void losDiasNuncaSonNegativos() {
        assertEquals(0, ReglasIncidencia.dias(AHORA.plusDays(2), AHORA));
        assertEquals(3, ReglasIncidencia.dias(AHORA.minusDays(3), AHORA));
    }

    @Test void textosDeEstadosYSoluciones() {
        assertEquals("Lista para devolver", ReglasIncidencia.TEXTO_ESTADO.get("devolver"));
        assertEquals("Rechazada (plazo / manipulado)", ReglasIncidencia.TEXTO_SOLUCION.get("rechazada"));
        assertEquals(8, ReglasIncidencia.ESTADOS.size());
    }
}
```

- [ ] **Step 2:** `mvn -q test -Dtest=ReglasIncidenciaTest` → FAIL (no compila: falta `ReglasIncidencia`).

- [ ] **Step 3: Implementación**

```java
package com.reparaciones.servidor.posventa;

import java.time.Duration;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;

/** Reglas de las incidencias, las mismas que la app externa (spec 2026-12-09 §6). Puras: la hora llega de fuera. */
public final class ReglasIncidencia {

    private ReglasIncidencia() {}

    public static final ZoneId ZONA = ZoneId.of("Europe/Madrid");
    public static final List<String> ESTADOS = List.of("abierta", "llegada", "reparacion", "pieza", "cliente", "devolver", "enviada", "cerrada");
    public static final Set<String> FINALES = Set.of("enviada", "cerrada");

    public static final Map<String, String> TEXTO_ESTADO = mapa(
            "abierta", "Abierta", "llegada", "Ha llegado", "reparacion", "En reparación", "pieza", "Esperando pieza",
            "cliente", "Esperando al cliente", "devolver", "Lista para devolver", "enviada", "Enviada de vuelta", "cerrada", "Cerrada");
    public static final Map<String, String> TEXTO_SOLUCION = mapa(
            "reparado", "Reparado", "reemplazado", "Reemplazado", "sin_fallo", "Sin fallo", "abono", "Abono / reembolso",
            "rechazada", "Rechazada (plazo / manipulado)", "devuelto", "Devuelto sin reparar", "no_nuestro", "No es nuestro",
            "stock", "Metido a stock");

    private record Umbral(int dias, String texto) {}

    private static final Map<String, Umbral> UMBRAL = Map.of(
            "abierta", new Umbral(7, "esperando el móvil"), "llegada", new Umbral(2, "sin revisar"),
            "reparacion", new Umbral(3, "en reparación"), "pieza", new Umbral(10, "esperando una pieza"),
            "cliente", new Umbral(5, "esperando al cliente"), "devolver", new Umbral(2, "sin enviarse"));

    /** Días naturales completos de {@code desde} a {@code hasta} (como {@code timedelta.days}); nunca negativos. */
    public static long dias(LocalDateTime desde, LocalDateTime hasta) {
        return Math.max(0, Duration.between(desde, hasta).toDays());
    }

    public static Optional<String> aviso(String estado, String comoLlega, LocalDateTime estadoDesde, boolean atascada,
                                         boolean archivo, LocalDateTime ahora) {
        if (atascada || archivo || estado == null || FINALES.contains(estado) || estadoDesde == null) return Optional.empty();
        long n = dias(estadoDesde, ahora);
        if ("abierta".equals(estado) && "recogida_pendiente".equals(comoLlega))
            return n > 1 ? Optional.of("Lleva " + n + " días sin pedir la recogida") : Optional.empty();
        Umbral u = UMBRAL.get(estado);
        return u != null && n > u.dias() ? Optional.of("Lleva " + n + " días " + u.texto()) : Optional.empty();
    }

    public static String quienToca(String estado, String comoLlega, boolean atascada) {
        if (estado != null && FINALES.contains(estado)) return null;
        if (atascada) return "TOCA";
        if ("abierta".equals(estado)) return "recogida_pendiente".equals(comoLlega) ? "TOCA" : "ESPERA";
        if ("cliente".equals(estado)) return "CLIENTE";
        if ("pieza".equals(estado)) return "PIEZA";
        return "TOCA";
    }

    /** Doce meses desde la compra hasta el día en que se creó; null si falta alguna de las dos fechas. */
    public static Boolean fueraDeGarantia(LocalDate compra, LocalDateTime creada) {
        if (compra == null || creada == null) return null;
        return creada.toLocalDate().isAfter(compra.plusYears(1));
    }

    public static boolean sinVenta(String pedido) {
        return pedido == null || pedido.isBlank() || "PROF".equalsIgnoreCase(pedido.trim());
    }

    private static Map<String, String> mapa(String... kv) {
        Map<String, String> m = new LinkedHashMap<>();
        for (int i = 0; i < kv.length; i += 2) m.put(kv[i], kv[i + 1]);
        return java.util.Collections.unmodifiableMap(m);
    }
}
```

- [ ] **Step 4:** `mvn -q test -Dtest=ReglasIncidenciaTest` → PASS.
- [ ] **Step 5: Commit** `git add src/main/java/com/reparaciones/servidor/posventa/ReglasIncidencia.java src/test/java/com/reparaciones/servidor/posventa/ReglasIncidenciaTest.java && git commit -m "feat(posventa): reglas de las incidencias (avisos, a quién le toca, garantía)"`

---

### Task 3: Nombres y emparejador (servidor)

**Files:**
- Create: `posventa/Nombres.java` y `posventa/Emparejador.java`
- Test: `posventa/EmparejadorTest.java`

**Interfaces:**
- Produces:
  - `Nombres.normalizar(String) → String`. Devuelve `""` si es nulo o vacío.
  - `record Emparejador.Reparador(Integer idTec, Integer idExt, String texto)`, con `boolean emparejado()`.
  - `new Emparejador(Map<Integer,String> tecnicos, Map<Integer,String> externos, Map<Integer,List<String>> usuarios, Set<String> firmas)`.
    `usuarios` lleva, por cada id, su `NOMBRE` y su `NOMBRE_USUARIO`.
  - `Emparejador.Reparador reparador(String nombre)`.
  - `Integer usuario(String quien)`. Devuelve `null` si no casa o si es una firma.
  - `boolean esFirma(String quien)`.

- [ ] **Step 1: Write the failing test**

```java
package com.reparaciones.servidor.posventa;

import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;

class EmparejadorTest {

    private final Emparejador emp = new Emparejador(
            Map.of(3, "Técnico Ana", 4, "Técnico Luis", 5, "Repetido", 6, "repetido"),
            Map.of(1, "Taller Externo Uno (taller externo)"),
            Map.of(10, List.of("Ana Logística", "ana.log"), 11, List.of("Pablo", "pablo")),
            Set.of("Web", "Excel", "Bot"));

    @Test void normalizaSinMayusculasAcentosSignosNiEspaciosDobles() {
        assertEquals("tecnico ana", Nombres.normalizar("  TÉCNICO   Ana. "));
        assertEquals("taller externo uno taller externo", Nombres.normalizar("Taller Externo Uno (taller externo)"));
        assertEquals("", Nombres.normalizar(null));
    }

    @Test void casaConUnTecnicoDelErp() {
        assertEquals(new Emparejador.Reparador(3, null, "tecnico ANA"), emp.reparador("tecnico ANA"));
        assertTrue(emp.reparador("Técnico Luis").emparejado());
    }

    @Test void casaConUnTallerExterno() {
        assertEquals(new Emparejador.Reparador(null, 1, "Taller externo uno (Taller externo)"), emp.reparador("Taller externo uno (Taller externo)"));
    }

    @Test void sinCasarOAmbiguoQuedaComoTexto() {
        assertEquals(new Emparejador.Reparador(null, null, "Técnico Z"), emp.reparador("Técnico Z"));
        assertFalse(emp.reparador("REPETIDO").emparejado());
        assertNull(emp.reparador(null));
        assertNull(emp.reparador("  "));
    }

    @Test void personasPorNombreOUsuarioYLasFirmasNoSonPersonas() {
        assertEquals(10, emp.usuario("ana logistica"));
        assertEquals(10, emp.usuario("ANA.LOG"));
        assertEquals(11, emp.usuario("Pablo"));
        assertNull(emp.usuario("Becario"));
        assertNull(emp.usuario("web"));
        assertTrue(emp.esFirma("WEB"));
        assertFalse(emp.esFirma("Pablo"));
    }
}
```

- [ ] **Step 2:** `mvn -q test -Dtest=EmparejadorTest` → FAIL (no compila).

- [ ] **Step 3: Implementación**

```java
package com.reparaciones.servidor.posventa;

import java.text.Normalizer;
import java.util.Locale;

/** Nombre comparable: sin mayúsculas, acentos, signos ni espacios dobles (spec 2026-12-09 §5). */
public final class Nombres {
    private Nombres() {}

    public static String normalizar(String s) {
        if (s == null) return "";
        String sinAcentos = Normalizer.normalize(s, Normalizer.Form.NFD).replaceAll("\\p{M}", "");
        return sinAcentos.toLowerCase(Locale.ROOT).replaceAll("[^a-z0-9]+", " ").trim();
    }
}
```

```java
package com.reparaciones.servidor.posventa;

import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

/** Empareja los nombres de la app externa con los técnicos, los talleres externos y los usuarios del ERP. Un nombre que casa
 *  con más de uno (dos técnicos con el mismo nombre) no se empareja: queda como texto, igual que uno que no casa. */
public final class Emparejador {

    public record Reparador(Integer idTec, Integer idExt, String texto) {
        public boolean emparejado() { return idTec != null || idExt != null; }
    }

    private static final Integer AMBIGUO = -1;
    private final Map<String, Integer> tecnicos;
    private final Map<String, Integer> externos;
    private final Map<String, Integer> usuarios;
    private final Set<String> firmas = new HashSet<>();

    public Emparejador(Map<Integer, String> tecnicos, Map<Integer, String> externos, Map<Integer, List<String>> usuarios, Set<String> firmas) {
        this.tecnicos = indice(tecnicos);
        this.externos = indice(externos);
        Map<String, Integer> u = new HashMap<>();
        usuarios.forEach((id, nombres) -> nombres.forEach(n -> poner(u, Nombres.normalizar(n), id)));
        this.usuarios = u;
        firmas.forEach(f -> this.firmas.add(Nombres.normalizar(f)));
    }

    public Reparador reparador(String nombre) {
        String n = Nombres.normalizar(nombre);
        if (n.isEmpty()) return null;
        Integer tec = unico(tecnicos.get(n));
        if (tec != null) return new Reparador(tec, null, nombre.trim());
        Integer ext = unico(externos.get(n));
        if (ext != null) return new Reparador(null, ext, nombre.trim());
        return new Reparador(null, null, nombre.trim());
    }

    public Integer usuario(String quien) {
        String n = Nombres.normalizar(quien);
        if (n.isEmpty() || firmas.contains(n)) return null;
        return unico(usuarios.get(n));
    }

    public boolean esFirma(String quien) {
        return firmas.contains(Nombres.normalizar(quien));
    }

    private static Map<String, Integer> indice(Map<Integer, String> porId) {
        Map<String, Integer> m = new HashMap<>();
        porId.forEach((id, nombre) -> poner(m, Nombres.normalizar(nombre), id));
        return m;
    }

    private static void poner(Map<String, Integer> m, String clave, Integer id) {
        if (clave.isEmpty()) return;
        Integer previo = m.get(clave);
        m.put(clave, previo == null || previo.equals(id) ? id : AMBIGUO);
    }

    private static Integer unico(Integer id) {
        return id == null || id.equals(AMBIGUO) ? null : id;
    }
}
```

- [ ] **Step 4:** `mvn -q test -Dtest=EmparejadorTest` → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): emparejar nombres con técnicos, talleres externos y usuarios"` (con los cuatro ficheros).

---

### Task 4: Leer la copia SQLite (servidor)

**Files:**
- Create: `posventa/LectorCopia.java`
- Test: `posventa/CopiaDePrueba.java` (ayudante de pruebas) y `posventa/LectorCopiaTest.java`

**Interfaces:**
- Produces:
  - `record LectorCopia.FilaInc(int id, String numero, String datos)`
  - `record LectorCopia.FilaHist(int incId, String t, String quien, String campo, String antes, String despues)`
  - `record LectorCopia.Copia(List<FilaInc> incidencias, List<FilaHist> historial, List<String> motivosAnadidos, boolean modoPrueba)`
  - `static LectorCopia.Copia leer(Path fichero) throws LectorCopia.CopiaNoValida, SQLException`
  - `class LectorCopia.CopiaNoValida extends Exception`. Su mensaje dice qué falta.
  - `CopiaDePrueba` (solo en pruebas): `new CopiaDePrueba(Path)`, `.inc(int id, String numero, String json)`,
    `.hist(int incId, String t, String quien, String campo, String antesJson, String despuesJson)`, `.motivos(String... claves)`,
    `.modoPrueba(boolean)`, `.escribir()`, `.sinTabla(String)`.

La forma que se lee es la de la app externa:
- `inc(id, numero, imei, imei_nuevo, estado, datos)`;
- `hist(id, inc_id, t, quien, campo, antes, despues)`;
- `listas(nombre, valores)`, con `motivos` como lista JSON;
- `meta(clave, valor)`, con `modo_prueba` como JSON booleano o número.

- [ ] **Step 1: Ayudante y prueba que falla**

```java
package com.reparaciones.servidor.posventa;

import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

/** Escribe una copia SQLite con la forma de la app externa y datos inventados (nunca la real). */
final class CopiaDePrueba {
    private final Path fichero;
    private final List<Object[]> incs = new ArrayList<>();
    private final List<Object[]> hists = new ArrayList<>();
    private String motivos = "[]";
    private boolean modoPrueba;
    private final Set<String> sin = new HashSet<>();

    CopiaDePrueba(Path fichero) { this.fichero = fichero; }

    CopiaDePrueba inc(int id, String numero, String json) { incs.add(new Object[]{id, numero, json}); return this; }
    CopiaDePrueba hist(int incId, String t, String quien, String campo, String antes, String despues) {
        hists.add(new Object[]{incId, t, quien, campo, antes, despues}); return this;
    }
    CopiaDePrueba motivos(String... claves) {
        motivos = "[" + String.join(",", java.util.Arrays.stream(claves).map(c -> "\"" + c + "\"").toList()) + "]"; return this;
    }
    CopiaDePrueba modoPrueba(boolean v) { modoPrueba = v; return this; }
    CopiaDePrueba sinTabla(String t) { sin.add(t); return this; }

    Path escribir() throws Exception {
        try (Connection c = DriverManager.getConnection("jdbc:sqlite:" + fichero); Statement s = c.createStatement()) {
            if (!sin.contains("inc")) s.execute("CREATE TABLE inc (id INTEGER PRIMARY KEY, numero TEXT NOT NULL UNIQUE, imei TEXT NOT NULL DEFAULT '',"
                    + " imei_nuevo TEXT NOT NULL DEFAULT '', estado TEXT NOT NULL DEFAULT '', datos TEXT NOT NULL)");
            if (!sin.contains("hist")) s.execute("CREATE TABLE hist (id INTEGER PRIMARY KEY, inc_id INTEGER NOT NULL, t TEXT, quien TEXT, campo TEXT, antes TEXT, despues TEXT)");
            if (!sin.contains("listas")) s.execute("CREATE TABLE listas (nombre TEXT PRIMARY KEY, valores TEXT)");
            if (!sin.contains("meta")) s.execute("CREATE TABLE meta (clave TEXT PRIMARY KEY, valor TEXT)");
            if (!sin.contains("inc")) try (PreparedStatement p = c.prepareStatement("INSERT INTO inc (id, numero, datos) VALUES (?, ?, ?)")) {
                for (Object[] f : incs) { p.setInt(1, (Integer) f[0]); p.setString(2, (String) f[1]); p.setString(3, (String) f[2]); p.executeUpdate(); }
            }
            if (!sin.contains("hist")) try (PreparedStatement p = c.prepareStatement("INSERT INTO hist (inc_id, t, quien, campo, antes, despues) VALUES (?, ?, ?, ?, ?, ?)")) {
                for (Object[] f : hists) { for (int i = 0; i < 6; i++) p.setObject(i + 1, f[i]); p.executeUpdate(); }
            }
            if (!sin.contains("listas")) s.execute("INSERT INTO listas VALUES ('motivos', '" + motivos + "')");
            if (!sin.contains("meta")) s.execute("INSERT INTO meta VALUES ('modo_prueba', '" + (modoPrueba ? "1" : "0") + "')");
        }
        return fichero;
    }
}
```

```java
package com.reparaciones.servidor.posventa;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

import java.nio.file.Files;
import java.nio.file.Path;

import static org.junit.jupiter.api.Assertions.*;

class LectorCopiaTest {

    @TempDir Path dir;

    @Test void leeIncidenciasHistorialMotivosYModoPrueba() throws Exception {
        Path f = new CopiaDePrueba(dir.resolve("c.db"))
                .inc(7, "R7", "{\"numero\":\"R7\",\"estado\":\"abierta\"}").inc(8, "R8", "{\"numero\":\"R8\",\"estado\":\"cerrada\"}")
                .hist(7, "2026-12-01T10:00:00", "Pablo", "estado", "\"abierta\"", "\"llegada\"")
                .motivos("humedad").modoPrueba(true).escribir();
        LectorCopia.Copia c = LectorCopia.leer(f);
        assertEquals(2, c.incidencias().size());
        assertEquals(new LectorCopia.FilaInc(7, "R7", "{\"numero\":\"R7\",\"estado\":\"abierta\"}"), c.incidencias().get(0));
        assertEquals(new LectorCopia.FilaHist(7, "2026-12-01T10:00:00", "Pablo", "estado", "\"abierta\"", "\"llegada\""), c.historial().get(0));
        assertEquals(java.util.List.of("humedad"), c.motivosAnadidos());
        assertTrue(c.modoPrueba());
    }

    @Test void sinUnaTablaEsperadaNoEsValida() throws Exception {
        Path f = new CopiaDePrueba(dir.resolve("c.db")).sinTabla("hist").escribir();
        LectorCopia.CopiaNoValida e = assertThrows(LectorCopia.CopiaNoValida.class, () -> LectorCopia.leer(f));
        assertEquals("La copia no tiene la tabla «hist»", e.getMessage());
    }

    @Test void unFicheroQueNoEsSqliteNoEsValido() throws Exception {
        Path f = Files.writeString(dir.resolve("x.db"), "esto no es una base");
        assertThrows(LectorCopia.CopiaNoValida.class, () -> LectorCopia.leer(f));
    }

    @Test void noEscribeEnLaCopia() throws Exception {
        Path f = new CopiaDePrueba(dir.resolve("c.db")).inc(1, "R1", "{}").escribir();
        long antes = Files.getLastModifiedTime(f).toMillis();
        LectorCopia.leer(f);
        assertEquals(antes, Files.getLastModifiedTime(f).toMillis());
    }
}
```

- [ ] **Step 2:** `mvn -q test -Dtest=LectorCopiaTest` → FAIL (no compila).

- [ ] **Step 3: Implementación**

```java
package com.reparaciones.servidor.posventa;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.sqlite.SQLiteConfig;

import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DatabaseMetaData;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

/** Abre en solo lectura la copia SQLite de la app externa y lee lo que necesita el espejo (spec 2026-12-09 §5). Las colas y
 *  candados de la app externa no se leen. */
public final class LectorCopia {

    private LectorCopia() {}

    public record FilaInc(int id, String numero, String datos) {}
    public record FilaHist(int incId, String t, String quien, String campo, String antes, String despues) {}
    public record Copia(List<FilaInc> incidencias, List<FilaHist> historial, List<String> motivosAnadidos, boolean modoPrueba) {}

    public static final class CopiaNoValida extends Exception {
        public CopiaNoValida(String mensaje) { super(mensaje); }
    }

    static final Map<String, List<String>> FORMA = Map.of(
            "inc", List.of("id", "numero", "datos"),
            "hist", List.of("inc_id", "t", "quien", "campo", "antes", "despues"),
            "listas", List.of("nombre", "valores"),
            "meta", List.of("clave", "valor"));

    private static final ObjectMapper JSON = new ObjectMapper();

    public static Copia leer(Path fichero) throws CopiaNoValida, SQLException {
        SQLiteConfig cfg = new SQLiteConfig();
        cfg.setReadOnly(true);
        try (Connection c = DriverManager.getConnection("jdbc:sqlite:" + fichero.toAbsolutePath(), cfg.toProperties())) {
            comprobarForma(c);
            List<FilaInc> incs = new ArrayList<>();
            List<FilaHist> hist = new ArrayList<>();
            List<String> motivos = new ArrayList<>();
            boolean prueba = false;
            try (Statement s = c.createStatement()) {
                try (ResultSet r = s.executeQuery("SELECT id, numero, datos FROM inc ORDER BY id")) {
                    while (r.next()) incs.add(new FilaInc(r.getInt(1), r.getString(2), r.getString(3)));
                }
                try (ResultSet r = s.executeQuery("SELECT inc_id, t, quien, campo, antes, despues FROM hist ORDER BY id")) {
                    while (r.next()) hist.add(new FilaHist(r.getInt(1), r.getString(2), r.getString(3), r.getString(4), r.getString(5), r.getString(6)));
                }
                try (ResultSet r = s.executeQuery("SELECT valores FROM listas WHERE nombre = 'motivos'")) {
                    if (r.next()) for (JsonNode n : leerJson(r.getString(1))) if (n.isTextual() && !n.asText().isBlank()) motivos.add(n.asText());
                }
                try (ResultSet r = s.executeQuery("SELECT valor FROM meta WHERE clave = 'modo_prueba'")) {
                    if (r.next()) { JsonNode v = leerJson(r.getString(1)); prueba = v.asBoolean(false) || v.asInt(0) != 0; }
                }
            }
            return new Copia(incs, hist, motivos, prueba);
        } catch (SQLException e) {
            if (e.getMessage() != null && e.getMessage().contains("file is not a database")) throw new CopiaNoValida("La copia no es una base SQLite");
            throw e;
        }
    }

    private static void comprobarForma(Connection c) throws SQLException, CopiaNoValida {
        DatabaseMetaData md = c.getMetaData();
        for (var t : FORMA.entrySet()) {
            List<String> columnas = new ArrayList<>();
            try (ResultSet r = md.getColumns(null, null, t.getKey(), null)) { while (r.next()) columnas.add(r.getString("COLUMN_NAME")); }
            if (columnas.isEmpty()) throw new CopiaNoValida("La copia no tiene la tabla «" + t.getKey() + "»");
            for (String col : t.getValue())
                if (!columnas.contains(col)) throw new CopiaNoValida("La tabla «" + t.getKey() + "» de la copia no tiene la columna «" + col + "»");
        }
    }

    private static JsonNode leerJson(String texto) {
        try { return JSON.readTree(texto == null ? "null" : texto); } catch (Exception e) { return JSON.nullNode(); }
    }
}
```

- [ ] **Step 4:** `mvn -q test -Dtest=LectorCopiaTest` → PASS. Si el controlador abre un fichero que no es SQLite con otro
  mensaje, ajustar la condición del `catch` al mensaje real (en la prueba sale con `-e`) y mantener el texto «La copia no es una
  base SQLite».
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): leer la copia SQLite de la app externa en solo lectura"`

---

### Task 5: Traducir la copia al espejo (servidor)

**Files:**
- Create: `posventa/Espejo.java` y `posventa/Traductor.java`
- Test: `posventa/TraductorTest.java`

**Interfaces:**
- Consumes: `LectorCopia.Copia`, `Emparejador`, `ReglasIncidencia.ESTADOS`.
- Produces (en `Espejo.java`):

```java
package com.reparaciones.servidor.posventa;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;

/** El espejo traducido, listo para insertar (spec 2026-12-09 §4). */
public final class Espejo {
    private Espejo() {}

    public record Incidencia(int idInc, String numero, String caja, LocalDateTime creada, boolean fechaAprox, String aviso,
            String cliente, String pedido, LocalDate compra, String sku, String modelo, String imei, String imeiNuevo,
            String motivoTexto, String estado, LocalDateTime estadoDesde, boolean atascada, boolean archivo,
            String comoLlega, String recogidaNum, String seguimientoLlegada, LocalDateTime llegada, String llegadaQuien,
            Integer llegadaIdUsu, boolean llegaCaja, boolean llegaComplementos, Integer reparadorIdTec, Integer reparadorIdExt,
            String reparadorTexto, String solucion, String solucionMotivo, BigDecimal presupuesto, Boolean acepta,
            String diagnosticoTexto, String vueltaTransportista, String vueltaSeguimiento, LocalDate vueltaFecha,
            String vueltaJunto, String cierreMotivo, String docTipo, String docNum, String telefono, String email,
            String direccion, Integer webCasoId, String webEnvio, Integer webClienteId, String webEmail, String webTelefono,
            String webRecogida, String webSeguimiento, String excelEstado, String excelTecnicos, String excelCheckImei,
            String excelRecepcion, int version) {}

    public record Motivo(int idInc, String tipo, String clave, int orden) {}
    public record Tecnico(int idInc, int orden, Integer idTec, Integer idExt, String nombre) {}
    public record Nota(int idInc, LocalDateTime fecha, String quien, Integer idUsu, String texto) {}
    public record Historial(Integer idInc, LocalDateTime fecha, String quien, Integer idUsu, String campo, String antes, String despues) {}
    public record Foto(int idInc, String archivo, boolean pendiente) {}
    public record NoTraducido(String tipo, String valor, int cuantas, String ejemplo) {}

    public record Completo(List<Incidencia> incidencias, List<Motivo> motivos, List<Tecnico> tecnicos, List<Nota> notas,
            List<Historial> historial, List<Foto> fotos, List<String> motivosAnadidos, List<NoTraducido> noTraducido,
            Map<String, Integer> porEstado, boolean modoPrueba) {}
}
```

  Además: `new Traductor(Emparejador emp, java.util.Set<String> motivosConocidos)` y `Espejo.Completo traducir(LectorCopia.Copia copia)`.

**Reglas de traducción.** Todas tienen su prueba. Las claves son las del JSON `datos` de la app externa.

- **Fechas:**
  - `creada`, `estado_desde`, `llegada`, notas y `hist.t`: `"AAAA-MM-DDTHH:MM"` o `"AAAA-MM-DDTHH:MM:SS"` → `LocalDateTime`.
  - `compra` y `vuelta.fecha`: `"AAAA-MM-DD"` → `LocalDate`.
  - Una fecha que no se lee queda en `null` y se apunta en `NoTraducido("fecha", <texto>, …)`.
- **Motivos:**
  - `motivo_cat` y `diagnostico_cat` pueden ser una lista o un texto (lo antiguo: `"bat"` → `["bat"]`). Generan `Motivo` de tipo
    `CLIENTE` y `ENCONTRADO`, con `orden` desde 1.
  - Una clave que no está en `motivosConocidos` ni en `copia.motivosAnadidos` entra igual y se apunta como `("motivo", clave)`.
  - Las de `motivosAnadidos` van a `Completo.motivosAnadidos`.
- **Estado:**
  - `estado` fuera de `ReglasIncidencia.ESTADOS` entra tal cual y se apunta como `("estado", valor)`.
  - `porEstado` cuenta por `estado` **sin** las del archivo, más `"atascadas"` y `"archivo"`.
- **IMEI:** un `imei` o `imei_nuevo` no vacío que no sea solo cifras se apunta como `("imei", valor)`, con el número como ejemplo.
- **Quién la repara:**
  - `reparador` → `emp.reparador(...)` en `reparadorIdTec`, `reparadorIdExt` y `reparadorTexto`.
  - `tecnicos` (lista de nombres) → `Tecnico` con `orden` desde 1.
  - Un nombre no emparejado se apunta como `("tecnico", nombre)`, con cuántas incidencias lo usan.
- **Personas:**
  - `llegada_quien`, `notas[].quien` y `hist.quien` → `emp.usuario(...)`.
  - Una persona no emparejada que **no** sea firma se apunta como `("persona", nombre)`, con cuántas líneas la usan.
- **Llegada:** `llega_con` contiene `"caja"` → `llegaCaja`; contiene `"complementos"` → `llegaComplementos`.
- **Presupuesto y respuesta:** `presupuesto` numérico → `BigDecimal`; `acepta`: `true`, `false` o `null`.
- **Vuelta:** `vuelta.transportista`, `vuelta.seguimiento`, `vuelta.fecha` y `vuelta.junto`.
- **Web:** `web.caso_id`, `web.envio`, `web.cliente_id`, `web.email`, `web.telefono`, `web.recogida` y `web.seguimiento`.
- **Hoja antigua:** `excel.k` → `excelEstado`; `excel.tecnicos` → `excelTecnicos` (si es una lista, unida con `", "`);
  `excel.check_imei` y `excel.fecha_recepcion`.
- **Fotos:** `fotos[]` → `Foto(pendiente=false)`; `fotos_pendientes[]` → `Foto(pendiente=true)`.
- **Banderas:** `atascada` y `archivo` (booleanos, por defecto `false`); `fecha_aprox` (por defecto `false`).
- **Historial:**
  - `hist.antes` y `hist.despues` llegan en JSON. Si es un texto JSON, se guarda sin comillas; si no, el JSON compacto. `null` →
    `null`.
  - `hist.inc_id = 0` → `idInc = null`.
  - Una línea de historial de una incidencia que no existe en la copia se descarta y se apunta como `("historial", incId)`.
- **Datos raros:** un JSON `datos` que no se puede leer: la incidencia entra con `numero`, `estado = "abierta"` y nada más, y se
  apunta como `("datos", numero)`.
- **Agrupación de lo no traducido:** se agrupa por `(tipo, valor)`, con `cuantas` y el primer `numero` como `ejemplo`, y se
  ordena por tipo y luego por `cuantas` descendente.

- [ ] **Step 1: Write the failing test** (`TraductorTest`). Usar `CopiaDePrueba`, `@TempDir` y este `Emparejador`:
  técnico 3 «Técnico Ana», externo 1 «Taller Uno», usuario 10 «Pablo» y firmas «Web», «Excel» y «Bot». Una prueba por regla:

```java
@Test void unaIncidenciaCompletaPasaACadaColumna() throws Exception {
    String json = """
        {"numero":"R2051","caja":"C0045","creada":"2026-11-20T10:12","aviso":"web","cliente":"Cliente Prueba Uno","pedido":"Web 88123",
         "compra":"2026-06-02","sku":"i13128NegroA","modelo":"iPhone 13 128 GB Negro","imei":"350000000012345","imei_nuevo":"350000000098765",
         "motivo_cat":["bat","reinicia"],"motivo":"Se apaga solo.","estado":"devolver","estado_desde":"2026-12-09T12:40",
         "como_llega":"recogida_pedida","recogida_num":"R-55","seguimiento":"S-1","llegada":"2026-11-24T09:05","llegada_quien":"Pablo",
         "llega_con":["caja"],"reparador":"técnico ana","tecnicos":["Técnico Ana"],"solucion":"reemplazado","solucion_motivo":"",
         "presupuesto":45.5,"acepta":true,"diagnostico_cat":"placa","diagnostico":"humedad",
         "vuelta":{"transportista":"GLS","seguimiento":"613","fecha":"2026-12-10","junto":"R2050"},"cierre_motivo":"",
         "doc_tipo":"NIF","doc_num":"B00000000","telefono":"600000001","email":"a@ejemplo.test","direccion":"Calle Prueba 1",
         "fotos":["f1.jpg"],"fotos_pendientes":["https://web.test/f2.jpg"],
         "web":{"caso_id":7781,"envio":"E9921","cliente_id":55,"email":"w@ejemplo.test","telefono":"600","recogida":"lunes","seguimiento":"T1"},
         "excel":{"k":"reparando","tecnicos":["Técnico Ana","Otro"],"check_imei":"OK","fecha_recepcion":"31/10/2026"},
         "atascada":false,"archivo":false,"fecha_aprox":true,"version":7,"notas":[{"t":"2026-11-25T11:02","quien":"Pablo","texto":"Placa con humedad."}]}
        """;
    Espejo.Completo e = traducir(new CopiaDePrueba(dir.resolve("c.db")).inc(2051, "R2051", json));
    Espejo.Incidencia i = e.incidencias().get(0);
    assertEquals(2051, i.idInc());
    assertEquals(LocalDateTime.of(2026, 11, 20, 10, 12), i.creada());
    assertTrue(i.fechaAprox());
    assertEquals(LocalDate.of(2026, 6, 2), i.compra());
    assertEquals("350000000098765", i.imeiNuevo());
    assertEquals(10, i.llegadaIdUsu());
    assertTrue(i.llegaCaja()); assertFalse(i.llegaComplementos());
    assertEquals(3, i.reparadorIdTec()); assertNull(i.reparadorIdExt()); assertEquals("técnico ana", i.reparadorTexto());
    assertEquals(new BigDecimal("45.5"), i.presupuesto()); assertEquals(Boolean.TRUE, i.acepta());
    assertEquals("humedad", i.diagnosticoTexto());
    assertEquals(LocalDate.of(2026, 12, 10), i.vueltaFecha()); assertEquals("R2050", i.vueltaJunto());
    assertEquals(7781, i.webCasoId()); assertEquals(55, i.webClienteId());
    assertEquals("Técnico Ana, Otro", i.excelTecnicos()); assertEquals("31/10/2026", i.excelRecepcion());
    assertEquals(7, i.version());
    assertEquals(List.of(new Espejo.Motivo(2051, "CLIENTE", "bat", 1), new Espejo.Motivo(2051, "CLIENTE", "reinicia", 2),
            new Espejo.Motivo(2051, "ENCONTRADO", "placa", 1)), e.motivos());
    assertEquals(List.of(new Espejo.Tecnico(2051, 1, 3, null, "Técnico Ana")), e.tecnicos());
    assertEquals(List.of(new Espejo.Nota(2051, LocalDateTime.of(2026, 11, 25, 11, 2), "Pablo", 10, "Placa con humedad.")), e.notas());
    assertEquals(List.of(new Espejo.Foto(2051, "f1.jpg", false), new Espejo.Foto(2051, "https://web.test/f2.jpg", true)), e.fotos());
    assertTrue(e.noTraducido().isEmpty());
}
```

  Y además:
  - `unMotivoEnTextoEsUnaListaDeUno`;
  - `unaClaveDesconocidaEntraYSeApunta`;
  - `losMotivosAnadidosVanAlCatalogo`;
  - `unEstadoDesconocidoEntraYSeApunta`;
  - `unImeiConLetrasSeApuntaConSuNumero`;
  - `unTecnicoSinEmparejarSeCuentaPorIncidencias` (dos incidencias con «Técnico Z» → `cuantas == 2`);
  - `unTallerExternoSeEmpareja`;
  - `unaPersonaSinEmparejarSeApuntaYLasFirmasNo` («Becario» sí; «Web» y «Bot» no);
  - `elHistorialGuardaTextosSinComillasYJsonCompacto` (`"\"abierta\""` → `abierta`; `{"a":1}` → `{"a":1}`; `null` → `null`);
  - `historialDeListasLlevaIdIncNulo`;
  - `historialHuerfanoSeDescartaYSeApunta`;
  - `unaFechaQueNoSeLeeQuedaNulaYSeApunta`;
  - `unJsonRotoEntraComoAbiertaYSeApunta`;
  - `porEstadoCuentaSinArchivoYAparteAtascadasYArchivo`;
  - `elModoPruebaPasaAlResultado`.

  El ayudante de la prueba:

```java
private Espejo.Completo traducir(CopiaDePrueba copia) throws Exception {
    return new Traductor(emp, Set.of("bat", "lcd", "reinicia", "placa", "cam")).traducir(LectorCopia.leer(copia.escribir()));
}
```

- [ ] **Step 2:** `mvn -q test -Dtest=TraductorTest` → FAIL (no compila).

- [ ] **Step 3: Implementación** de `Traductor`. La estructura es obligatoria y los nombres son libres dentro de la clase:
  - Un `ObjectMapper` estático.
  - Un acumulador `Map<String, NoTraducidoAcum>` con clave `tipo + "\u0000" + valor`. El acumulador lleva `tipo`, `valor`,
    `cuantas` y `ejemplo`.
  - `traducir(copia)`: recorre `copia.incidencias()` → `incidencia(FilaInc)`, que devuelve la `Espejo.Incidencia` y añade sus
    hijas a las listas.
  - Después, `copia.historial()`: filtra los `incId` existentes (el conjunto de ids traducidos) o `0`.
  - Al final ordena `noTraducido` y construye `Completo`.
  - Ayudantes:
    - `texto(JsonNode, String)`: `null` si falta, es `null` o queda vacío tras `trim`.
    - `fechaHora(String, String numero)` y `fecha(String, String numero)`, con `DateTimeFormatter.ISO_LOCAL_DATE_TIME`, que
      admite segundos opcionales, y `ISO_LOCAL_DATE`.
    - `lista(JsonNode, String)`: un array de textos, o un texto suelto como lista de uno.
    - `valorHist(String json)`: `isTextual()` → `asText()`; si no, `toString()`; `null` → `null`.
  - Para contar «por incidencias» y no por menciones, en técnicos y personas se apunta cada nombre una vez por incidencia
    (un `Set` local por incidencia).

- [ ] **Step 4:** `mvn -q test -Dtest=TraductorTest` → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): traducir la copia de la app externa al espejo del ERP"`

---

### Task 6: Escribir el espejo y registrar las importaciones (servidor)

**Files:**
- Create: `posventa/EspejoDAO.java`
- Test: `posventa/EspejoDAOTest.java` (con el `JdbcTemplate` simulado, como `HechoDAOTest`)

**Interfaces:**
- Consumes: `Espejo.Completo`, `Emparejador`.
- Produces (en `EspejoDAO`):
  - `void reemplazar(Espejo.Completo e)`, `@Transactional`;
  - `int empezar(String fichero, String idDrive, LocalDate fechaCopia, LocalDateTime fechaDatos, LocalDateTime inicio)`;
  - `void terminar(int idImp, String resultado, Integer total, String porEstadoJson, String noTraducidoJson, boolean modoPrueba, String motivo, LocalDateTime fin)`;
  - `Optional<LocalDate> ultimaFechaCopia(Set<String> resultados)`;
  - `Optional<Integer> totalUltimaAplicada()`;
  - `Emparejador emparejador(Set<String> firmas)`;
  - `Set<String> motivosConocidos()`.
  - Constantes `OK`, `RECHAZADO`, `ERROR` y `EN_CURSO`.

**SQL exacto.** Van como constantes `static final`, que comprueba la prueba:
- **Borrar**, en este orden: `DELETE FROM Incidencia_motivo`, `DELETE FROM Incidencia_tecnico`, `DELETE FROM Incidencia_nota`,
  `DELETE FROM Incidencia_historial`, `DELETE FROM Incidencia_foto` y `DELETE FROM Incidencia`.
- **Insertar con `batchUpdate`**:
  - `INSERT INTO Incidencia (…las 56 columnas, en el orden del record…) VALUES (?, …)`;
  - `INSERT INTO Incidencia_motivo (ID_INC, TIPO, CLAVE, ORDEN) VALUES (?, ?, ?, ?)`;
  - `INSERT INTO Incidencia_tecnico (ID_INC, ORDEN, ID_TEC, ID_EXT, NOMBRE) VALUES (?, ?, ?, ?, ?)`;
  - `INSERT INTO Incidencia_nota (ID_INC, FECHA, QUIEN, ID_USU, TEXTO) VALUES (?, ?, ?, ?, ?)`;
  - `INSERT INTO Incidencia_historial (ID_INC, FECHA, QUIEN, ID_USU, CAMPO, ANTES, DESPUES) VALUES (?, ?, ?, ?, ?, ?, ?)`;
  - `INSERT IGNORE INTO Incidencia_foto (ID_INC, ARCHIVO, PENDIENTE) VALUES (?, ?, ?)`.
- **Motivos añadidos:** `INSERT IGNORE INTO Motivo_incidencia (CLAVE, TEXTO, ORIGEN, ORDEN) VALUES (?, ?, 'ANADIDO', 999)`, con el
  texto igual a la clave.
- **Importaciones:**
  - `empezar`: `INSERT INTO Incidencia_importacion (FICHERO, ID_DRIVE, FECHA_COPIA, FECHA_DATOS, INICIO, RESULTADO) VALUES (?, ?, ?, ?, ?, 'EN_CURSO')`,
    con `KeyHolder`.
  - `terminar`: `UPDATE Incidencia_importacion SET RESULTADO = ?, TOTAL = ?, POR_ESTADO = ?, NO_TRADUCIDO = ?, MODO_PRUEBA = ?, MOTIVO = ?, FIN = ? WHERE ID_IMP = ?`.
  - `ultimaFechaCopia`: `SELECT MAX(FECHA_COPIA) FROM Incidencia_importacion WHERE RESULTADO IN (…)`.
  - `totalUltimaAplicada`: `SELECT TOTAL FROM Incidencia_importacion WHERE RESULTADO = 'OK' ORDER BY ID_IMP DESC LIMIT 1`.
- **Emparejador:**
  - `SELECT ID_TEC, NOMBRE FROM Tecnico`, también los inactivos;
  - `SELECT ID_EXT, NOMBRE FROM Reparador_externo`;
  - `SELECT ID_USU, NOMBRE, NOMBRE_USUARIO FROM Usuario`.
- **Motivos conocidos:** `SELECT CLAVE FROM Motivo_incidencia`.
- Las fechas se pasan como `Timestamp.valueOf` o `Date.valueOf`, y `null` como `null`.

- [ ] **Step 1: Write the failing test.** Con `mock(JdbcTemplate.class)`, comprobar:
  - `reemplazar` ejecuta los seis `DELETE` en ese orden (`InOrder`) y luego los `batchUpdate`, con el número de filas de cada lista;
  - la fila de una incidencia lleva `Timestamp.valueOf(creada)` como cuarto parámetro (índice 3) y `null` donde el record tiene
    `null`;
  - `reemplazar` lleva `@Transactional`, comprobado por reflexión;
  - `ultimaFechaCopia(Set.of("OK","RECHAZADO"))` pide `… WHERE RESULTADO IN ('OK','RECHAZADO')`. Los valores son constantes de
    la clase, no entrada del usuario, así que pueden ir en el texto.
  - `emparejador` arma un `Emparejador` que casa «Técnico Ana» con el id que devuelve la consulta simulada.

- [ ] **Step 2:** `mvn -q test -Dtest=EspejoDAOTest` → FAIL.
- [ ] **Step 3: Implementación** con el SQL de arriba. `@Repository` y constructor `EspejoDAO(JdbcTemplate jdbc)`.
- [ ] **Step 4:** `mvn -q test -Dtest=EspejoDAOTest` → PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): sustituir el espejo en una transacción y registrar las importaciones"`

---

### Task 7: Drive, importador y tarea (servidor)

**Files:**
- Modify: `nsys/ClienteDrive.java`. Añadir `public List<FicheroDrive> listar(String carpeta, String contiene)`, y que
  `listarItems(carpeta)` pase a ser `listar(carpeta, "Items_")`.
- Create: `posventa/ImportadorIncidencias.java` y `posventa/TareaEspejoIncidencias.java`
- Test: `nsys/ClienteDriveTest.java` (un caso de `listar`) y `posventa/ImportadorIncidenciasTest.java`

**Interfaces:**
- Consumes: `ClienteDrive.listar` y `ClienteDrive.descargarA(id, Path)`, `LectorCopia`, `Traductor`, `EspejoDAO`.
- Produces:
  - `ImportadorIncidencias(ClienteDrive drive, EspejoDAO dao, @Value("${incidencias.espejo.carpeta:}") String carpeta, @Value("${incidencias.espejo.firmas:Web,Excel}") String firmas)`,
    y un constructor de paquete con `Clock`.
  - `void pasada()`.
  - `static Optional<LocalDate> fechaDelNombre(String)`, con el patrón `incidencias-(\d{4})-(\d{2})-(\d{2})\.db`.
  - Constantes `MINIMO = 0.9` y `ESPERA_DRIVE = Duration.ofMinutes(2)`.

**`pasada()`, en orden:**
1. **Sin carpeta:** si `carpeta` está vacía, `log.warn("Incidencias: falta el ajuste incidencias.espejo.carpeta; no se importa nada")` y salir.
2. **Elegir la copia:** `drive.listar(carpeta, "incidencias-")`. Quedarse con las que tienen fecha válida en el nombre y la más
   reciente por esa fecha.
   - Si su `modificado` es de hace menos de `ESPERA_DRIVE`, salir (puede estar subiéndose).
   - Si `dao.ultimaFechaCopia(Set.of(OK, RECHAZADO))` ≥ esa fecha, salir.
3. **Empezar:** `id = dao.empezar(nombre, idDrive, fecha, LocalDateTime.ofInstant(modificado, ZONA), ahora())`.
4. **Descargar:** fichero temporal `Files.createTempFile("incidencias-", ".db")`; `drive.descargarA(id, temp)`;
   `copia = LectorCopia.leer(temp)`.
5. **Frenos**, cada uno con `dao.terminar(id, RECHAZADO, …)` y su texto exacto:
   - `CopiaNoValida e` → `e.getMessage()`, con total `null`;
   - sin incidencias → «La copia no trae incidencias»;
   - con una aplicada antes y `total < previa * MINIMO` → `String.format("Trae %d incidencias frente a las %d de la última aplicada: se trata como incompleta", total, previa)`.
6. **Aplicar:** `espejo = new Traductor(dao.emparejador(firmas), dao.motivosConocidos()).traducir(copia)`; `dao.reemplazar(espejo)`;
   `dao.terminar(id, OK, total, json(espejo.porEstado()), json(espejo.noTraducido()), espejo.modoPrueba(), null, ahora())`.
7. **Errores:** `IOException`, `SQLException` o `DataAccessException` → `dao.terminar(id, ERROR, null, null, null, false, e.toString()
   recortado a 500, ahora())`. `InterruptedException`: restaurar la interrupción y salir.
8. **Siempre** (`finally`): borrar el temporal (`Files.deleteIfExists`).

`TareaEspejoIncidencias`:
- `@Component @ConditionalOnProperty(name = "incidencias.espejo.activo", havingValue = "true")`;
- `@Scheduled(initialDelay = 60_000, fixedDelay = 1_800_000) public void ejecutar() { importador.pasada(); }`.

Con el espejo vacío, la primera pasada al minuto de arrancar importa la copia más reciente, como pide la spec.

- [ ] **Step 1: Write the failing tests.** En `ImportadorIncidenciasTest`, con `ClienteDrive` y `EspejoDAO` simulados (Mockito), un
  `Clock.fixed(2026-12-10T08:00:00Z)` y `descargarA` respondido con `doAnswer` (copia `CopiaDePrueba` al `Path` destino):
  - `sinCarpetaNoHaceNada`
  - `eligeLaMasRecienteYSaltaLasDemas` (tres ficheros; se descarga solo el `incidencias-2026-12-10.db`)
  - `unaCopiaRecienSubidaSeEspera` (`modificado` = ahora − 1 min → sin `empezar`)
  - `noRepiteUnaYaAplicadaORechazada` (`ultimaFechaCopia` = 10/12 → sin `empezar`)
  - `aplicaYGuardaOkConElRecuento` (verifica `reemplazar` y `terminar(…, "OK", 2, …)`)
  - `unaCopiaSinTablasSeRechazaSinTocarElEspejo` (`never().reemplazar`; motivo «La copia no tiene la tabla «hist»»)
  - `unaCopiaVaciaSeRechaza`
  - `menosDelNoventaPorCientoSeRechaza` (previa 100, trae 89 → `RECHAZADO` con el texto exacto; 90 → `OK`)
  - `unFalloDeDriveEsErrorYSeReintenta` (`descargarA` lanza `IOException` → `terminar(…, "ERROR", …)`)
  - `elTemporalSeBorraSiempre` (capturar el `Path` de `descargarA` y comprobar que no existe al terminar)
  - `fechaDelNombre` («incidencias-2026-12-10.db» → 10/12; «incidencias-2026-13-01.db» → vacío; «otra.db» → vacío)

  En `ClienteDriveTest`, `listarFiltraPorElTextoDelNombre`, que copia el patrón de la prueba existente de `listarItems`: la
  consulta lleva `name contains 'incidencias-'`.

- [ ] **Step 2:** `mvn -q test -Dtest=ImportadorIncidenciasTest,ClienteDriveTest` → FAIL.
- [ ] **Step 3: Implementación** según lo descrito. En `ClienteDrive.listar`, la consulta es
  `"'" + carpeta + "' in parents and name contains '" + contiene + "' and trashed = false"`, con el mismo paginado que
  `listarItems`. `contiene` lo pone siempre el código; nunca viene del usuario.
- [ ] **Step 4:** `mvn -q test` → todo en verde, también las pruebas de NSYS que usan `listarItems`.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): importación nocturna del espejo desde Drive, con frenos"`

---

### Task 8: Lecturas del espejo (servidor)

**Files:**
- Create: `posventa/VistasIncidencias.java`, `posventa/IncidenciasDAO.java` y `posventa/IncidenciasService.java`
- Test: `posventa/IncidenciasServiceTest.java` (DAO simulado) y `posventa/IncidenciasDAOTest.java` (SQL exacto con el
  `JdbcTemplate` simulado)

**Interfaces.** Records de `VistasIncidencias`, que son la forma JSON que ve la web. Los campos que pueden faltar llevan
`@Schema(nullable = true)`:

```java
public record EstadoEspejo(boolean activo, LocalDateTime fechaDatos, String ultimoFichero, String ultimoResultado,
        String ultimoMotivo, LocalDateTime ultimoFin, boolean faltaCopiaDeHoy, boolean modoPrueba) {}
public record Resumen(int id, String numero, String caja, LocalDateTime creada, String aviso, String cliente, int pedidosCliente,
        String pedido, LocalDate compra, String sku, String modelo, String imei, String imeiNuevo, List<String> motivos,
        String motivoTexto, String estado, LocalDateTime estadoDesde, String comoLlega, boolean atascada, boolean llegada,
        String solucion, String avisoTarde, String quienToca, Boolean fueraDeGarantia, long dias) {}
public record Lista(EstadoEspejo espejo, Map<String, String> motivos, List<Resumen> incidencias) {}
public record Persona(String texto, Integer idUsu) {}
public record ReparadorVista(String texto, String tipo /* ERP, EXTERNO o TEXTO */, Integer idTec, Integer idExt) {}
public record NotaVista(LocalDateTime fecha, Persona quien, String texto) {}
public record CambioVista(LocalDateTime fecha, Persona quien, String campo, String antes, String despues) {}
public record Mini(int id, String numero, String modelo, String estado, LocalDateTime creada, String motivoTexto, String solucion, boolean archivo) {}
public record NsysVista(String estado, String ubicacion, String grado, String batch) {}
public record VentaVista(String canal, String pedido, LocalDate fecha, String plataforma) {}
public record TallerVista(String idRep, LocalDateTime fechaAsig, LocalDateTime fechaFin, String tecnico) {}
public record ErpImei(List<NsysVista> nsys, List<NsysVista> nsysNuevo, List<VentaVista> ventas, List<TallerVista> taller) {}
public record Ficha(Resumen resumen, boolean fechaAprox, String recogidaNum, String seguimientoLlegada, LocalDateTime llegada,
        Persona llegadaQuien, boolean llegaCaja, boolean llegaComplementos, ReparadorVista reparador, List<ReparadorVista> tecnicos,
        String solucionMotivo, BigDecimal presupuesto, Boolean acepta, String diagnosticoTexto, List<String> encontrado,
        String vueltaTransportista, String vueltaSeguimiento, LocalDate vueltaFecha, String vueltaJunto, String cierreMotivo,
        String docTipo, String docNum, String telefono, String email, String direccion, Integer webCasoId, String webEnvio,
        String excelEstado, String excelTecnicos, String excelCheckImei, String excelRecepcion, int fotos,
        List<NotaVista> notas, List<CambioVista> historial, List<Mini> mismaCaja, List<Mini> otrasAbiertas, List<Mini> yaVino,
        List<Mini> origen, ErpImei erp) {}
public record Contador(int avisos) {}
public record ImeiAbierto(String imei, int idInc, String numero, String estado) {}
public record Importacion(int id, String fichero, LocalDate fechaCopia, LocalDateTime inicio, LocalDateTime fin, String resultado,
        Integer total, String motivo) {}
public record NoTraducidoVista(String tipo, String valor, int cuantas, String ejemplo) {}
public record Importaciones(List<Importacion> ultimas, Map<String, Integer> porEstado, List<NoTraducidoVista> noTraducido) {}
```

**`IncidenciasService`.** Constructor `(IncidenciasDAO dao, @Value("${incidencias.espejo.activo:false}") boolean activo)`, más uno
de paquete con `Clock`. `ahora()` = `LocalDateTime.now(clock.withZone(ZONA))`.

- **`Lista lista()`:**
  - Las filas de `dao.resumenes()` sin archivo, con sus motivos de cliente (`dao.motivosCliente()`,
    `Map<Integer, List<String>>`).
  - Cada `Resumen` calcula:
    - `avisoTarde = ReglasIncidencia.aviso(...).orElse(null)`;
    - `quienToca`;
    - `fueraDeGarantia`;
    - `llegada = LLEGADA != null`;
    - `dias`: `dias(creada, estadoDesde)` si es final y `dias(creada, ahora)` si no. 0 si falta `creada`.
  - `pedidosCliente` = `dao.pedidosPorCliente()`, un `Map` de nombre normalizado → número.
  - `motivos` = `dao.catalogoMotivos()` (clave → texto, en orden).
  - `espejo = estadoEspejo()`.
- **`EstadoEspejo estadoEspejo()`:**
  - `fechaDatos` = `FECHA_DATOS` de la última OK, o su `FECHA_COPIA` a las 00:00 si es nula.
  - `ultimo*` = la última importación, sea cual sea su resultado.
  - `faltaCopiaDeHoy` = `activo && ahora.getHour() >= 9 && ninguna importación con FECHA_COPIA == hoy`.
  - `modoPrueba` = el de la última OK.
- **`Optional<Ficha> ficha(int id)`:**
  - `dao.fila(id)` (todas las columnas) más `dao.motivos(id)`, `dao.tecnicos(id)`, `dao.notas(id)`, `dao.historial(id)` y
    `dao.fotos(id)`.
  - `mismaCaja`: `dao.minisPorCaja(caja)`, sin la propia y sin archivo.
  - `otrasAbiertas`: `dao.minisAbiertasDeCliente(cliente)` (comparando `LOWER(TRIM(CLIENTE))`), sin la propia.
  - `yaVino`: `dao.minisPorImei(imei)` (por `IMEI` o `IMEI_NUEVO`, **con** las del archivo), sin la propia.
  - `origen`: hasta 6 saltos, cada uno con `dao.miniConImeiNuevo(imeiActual)`. Se para si repite un id.
  - `erp`:
    - `dao.nsys(imei)` y `dao.nsys(imeiNuevo)`;
    - `dao.ventas(imei)`, sobre `Pedido_fila` por `IMEI` o `IMEI_RESERVADO`;
    - `dao.taller(imei)`, sobre `Reparacion` con el `NOMBRE` del `Tecnico`.
  - `Persona` y `ReparadorVista` se arman con el texto guardado y el id. `tipo` es `ERP` si hay `idTec`, `EXTERNO` si hay
    `idExt` y `TEXTO` en el resto de casos.
- **`Contador contador()`:** el número de `lista().incidencias()` con `avisoTarde != null`. Se recalcula como mucho cada 60 s
  (caché en memoria con `Clock`), porque lo sondean todas las pestañas.
- **`List<ImeiAbierto> imeisAbiertos()`:** `dao.imeisAbiertos()`, las no finales y sin archivo. Una entrada por `IMEI` y otra por
  `IMEI_NUEVO` si lo tiene.
- **`Importaciones importaciones()`:**
  - las últimas 10 (`dao.importaciones(10)`);
  - `porEstado` y `noTraducido`, leídos del JSON de la última OK (con Jackson). Vacíos si no hay ninguna.

**SQL de `IncidenciasDAO`.** Constantes, comprobadas en `IncidenciasDAOTest`:
- `SQL_RESUMENES`: `SELECT ID_INC, NUMERO, CAJA, CREADA, AVISO, CLIENTE, PEDIDO, COMPRA, SKU, MODELO, IMEI, IMEI_NUEVO, MOTIVO_TEXTO, ESTADO, ESTADO_DESDE, COMO_LLEGA, ATASCADA, LLEGADA, SOLUCION FROM Incidencia WHERE ARCHIVO = 0`.
- `SQL_MOTIVOS_CLIENTE`: `SELECT ID_INC, CLAVE FROM Incidencia_motivo WHERE TIPO = 'CLIENTE' ORDER BY ID_INC, ORDEN`.
- `SQL_CATALOGO`: `SELECT CLAVE, TEXTO FROM Motivo_incidencia ORDER BY ORDEN, CLAVE`.
- `SQL_PEDIDOS_POR_CLIENTE`: `SELECT PLATAFORMA, COUNT(DISTINCT PEDIDO) AS N FROM Pedido_fila WHERE PEDIDO IS NOT NULL GROUP BY PLATAFORMA`.
  La clave se normaliza en Java con `Nombres.normalizar`, y se suman los que coinciden.
- `SQL_NSYS`: `SELECT ESTADO, LOCATION, GRADE, BATCH FROM Nsys_movil WHERE IMEI_SN = ? ORDER BY CAMBIADO DESC`.
- `SQL_VENTAS`: `SELECT CANAL, PEDIDO, COALESCE(FECHA_COMPRA, FECHA) AS F, PLATAFORMA FROM Pedido_fila WHERE IMEI = ? ORDER BY F DESC LIMIT 20`.
- `SQL_TALLER`: `SELECT r.ID_REP, r.FECHA_ASIG, r.FECHA_FIN, t.NOMBRE FROM Reparacion r JOIN Tecnico t ON t.ID_TEC = r.ID_TEC WHERE r.IMEI = ? ORDER BY r.FECHA_ASIG DESC LIMIT 20`.
- `SQL_IMEIS_ABIERTOS`: `SELECT ID_INC, NUMERO, ESTADO, IMEI, IMEI_NUEVO FROM Incidencia WHERE ARCHIVO = 0 AND ESTADO NOT IN ('enviada','cerrada')`.
- `SQL_IMPORTACIONES`: `SELECT ID_IMP, FICHERO, FECHA_COPIA, INICIO, FIN, RESULTADO, TOTAL, MOTIVO FROM Incidencia_importacion ORDER BY ID_IMP DESC LIMIT ?`.
- Las de la ficha, por `ID_INC` o por el campo de búsqueda, con `?`.

- [ ] **Step 1: Write the failing tests.** En `IncidenciasServiceTest`, con el DAO simulado y
  `Clock.fixed(Instant.parse("2026-12-10T08:30:00Z"), ZONA)` (las 9:30 de Madrid):
  - `laListaCalculaAvisoQuienTocaGarantiaYDias` (una en `llegada` desde hace 3 días → aviso; una `cerrada` → `dias` de creada a
    estado_desde)
  - `laListaNoTraeLasDelArchivo` (lo filtra el SQL; la prueba del DAO lo comprueba)
  - `faltaLaCopiaDeHoyDesdeLasNueve` (a las 8:59 no; a las 9:00 sí; con una importación de hoy, aunque sea `RECHAZADO`, no)
  - `sinActivoNoAvisaDeLaCopia`
  - `laFichaTraeOrigenHastaSeisSaltosSinBucles`
  - `yaVinoIncluyeElArchivoYMismaCajaNo`
  - `elReparadorDiceSiEsDelErpExternoOTexto`
  - `elContadorSeGuardaUnMinuto` (dos llamadas seguidas → un solo `resumenes()`; 61 s después, otra)
  - `losImeisAbiertosVanPorImeiYPorImeiNuevo`
  - `importacionesLeeElJsonDeLaUltimaAplicada`

  En `IncidenciasDAOTest`: los textos exactos de las constantes y que `imeisAbiertos` mapea las dos columnas.

- [ ] **Step 2:** `mvn -q test -Dtest=IncidenciasServiceTest,IncidenciasDAOTest` → FAIL.
- [ ] **Step 3: Implementación.**
- [ ] **Step 4:** PASS. Después, `mvn -q test` → todo en verde.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): lecturas del espejo (lista, ficha, contador, IMEI abiertos, importaciones)"`

---

### Task 9: API y autorización (servidor)

**Files:**
- Create: `posventa/IncidenciasController.java`
- Test: `posventa/IncidenciasControllerTest.java` y `posventa/IncidenciasAutorizacionTest.java`
- Modify: `src/test/java/com/reparaciones/servidor/OpenApiContractTest.java`. Si enumera esquemas o rutas, añadir las nuevas como
  hace con los bloques de pedidos.

**Interfaces:**
- Produces: `GET /api/incidencias`, `/api/incidencias/{id}`, `/contador`, `/importaciones` e `/imeis-abiertos`.

```java
package com.reparaciones.servidor.posventa;

import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;

/** Posventa › Incidencias, etapa 1 (spec 2026-12-09 §7): solo lectura, solo LOGISTICA (el ADMIN la incluye). */
@RestController
@RequestMapping("/api/incidencias")
@PreAuthorize("hasRole('LOGISTICA')")
public class IncidenciasController {

    static final String MSG_NO_EXISTE = "Esa incidencia no existe.";
    private final IncidenciasService servicio;

    public IncidenciasController(IncidenciasService servicio) { this.servicio = servicio; }

    @GetMapping public VistasIncidencias.Lista lista() { return servicio.lista(); }

    @GetMapping("/{id:\\d+}")
    public VistasIncidencias.Ficha ficha(@PathVariable int id) {
        return servicio.ficha(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, MSG_NO_EXISTE));
    }

    @GetMapping("/contador") public VistasIncidencias.Contador contador() { return servicio.contador(); }
    @GetMapping("/importaciones") public VistasIncidencias.Importaciones importaciones() { return servicio.importaciones(); }
    @GetMapping("/imeis-abiertos") public List<VistasIncidencias.ImeiAbierto> imeisAbiertos() { return servicio.imeisAbiertos(); }
}
```

- [ ] **Step 1: Write the failing tests.**
  - `IncidenciasControllerTest`, con el servicio simulado: cada ruta delega, y una ficha que no existe da 404 con
    «Esa incidencia no existe.».
  - `IncidenciasAutorizacionTest`, que reutiliza `EquivalenciaAutorizacionTest.Raiz` y la evaluación SpEL:

```java
package com.reparaciones.servidor.posventa;

import com.reparaciones.servidor.security.EquivalenciaAutorizacionTest;
import com.reparaciones.servidor.security.RolesEfectivos;
import org.junit.jupiter.api.Test;
import org.springframework.expression.spel.standard.SpelExpressionParser;
import org.springframework.expression.spel.support.StandardEvaluationContext;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;

import java.lang.reflect.Method;
import java.lang.reflect.Modifier;
import java.util.Arrays;
import java.util.Set;
import java.util.stream.Collectors;

import static org.junit.jupiter.api.Assertions.*;

/** Las rutas de Incidencias (1.6.0): LOGISTICA y ADMIN sí, TECNICO no; y ninguna escribe. */
class IncidenciasAutorizacionTest {

    private static boolean puede(String rolAntiguo) {
        String expr = IncidenciasController.class.getAnnotation(PreAuthorize.class).value();
        Set<String> roles = RolesEfectivos.efectivos(RolesEfectivos.desdeAntiguo(rolAntiguo)).stream().map(Enum::name).collect(Collectors.toSet());
        var ctx = new StandardEvaluationContext(new EquivalenciaAutorizacionTest.Raiz(roles));
        return Boolean.TRUE.equals(new SpelExpressionParser().parseExpression(expr).getValue(ctx, Boolean.class));
    }

    @Test void soloLogisticaYAdmin() {
        assertTrue(puede("SUPERTECNICO"));
        assertTrue(puede("ADMIN"));
        assertFalse(puede("TECNICO"));
    }

    @Test void ningunMetodoTieneSuPropiaAutorizacionNiEscribe() {
        for (Method m : IncidenciasController.class.getDeclaredMethods()) {
            if (!Modifier.isPublic(m.getModifiers())) continue;
            assertNull(m.getAnnotation(PreAuthorize.class), m.getName() + " no debe tapar la de la clase");
            assertNotNull(m.getAnnotation(GetMapping.class), m.getName() + " solo GET");
        }
    }
}
```

  Si el constructor de `Raiz` es de paquete, hacerlo `public` en `EquivalenciaAutorizacionTest`: es un cambio solo de pruebas.
  Para TECNICO + LOGISTICA sin pasar por un rol antiguo, añadir un caso con
  `RolesEfectivos.efectivos(Set.of(Rol.LOGISTICA))` → puede.

- [ ] **Step 2:** `mvn -q test -Dtest=IncidenciasControllerTest,IncidenciasAutorizacionTest` → FAIL.
- [ ] **Step 3: Implementación** (el controlador de arriba).
- [ ] **Step 4:** `mvn -q test` → todo en verde, con `OpenApiContractTest`. Comprobar que `target/openapi.json`, si la prueba lo
  escribe, trae `/api/incidencias` y los esquemas `Lista`, `Ficha` e `Importaciones`. Si los nombres de los esquemas chocan con
  otros (`Lista`, `Mini`), el `NombreEsquemaAnidado` del proyecto los prefija por clase; usar el nombre que salga en la web.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): API de solo lectura /api/incidencias para Logística"`

---

### Task 10: Copia inventada para preprod (servidor)

**Files:**
- Create: `scripts/copia-incidencias-prueba.py`

**Interfaces:**
- Produces: `python scripts/copia-incidencias-prueba.py <salida.db>`, que escribe una copia con la forma de la app externa y
  10 incidencias inventadas:
  - `R9001` a `R9010`, con clientes «Cliente Prueba A», «… B» y «… C»;
  - IMEI `350000000091001` a `350000000091010`;
  - una en cada estado, una atascada, dos en la misma caja, un reemplazo (`R9009.imei_nuevo` = `R9010.imei`), una del archivo,
    un técnico «Técnico Sin Emparejar», notas e historial.

  Con `fecha_aprox`, `web`, `excel`, `vuelta` y `fotos` en alguna.

- [ ] **Step 1:** Escribir el script. Solo usa la biblioteca estándar (`sqlite3`, `json`, `sys`, `datetime`). Crea las cuatro
  tablas con las columnas de `CopiaDePrueba` y fechas relativas a hoy para que salgan avisos: por ejemplo, la de `llegada`, con
  `estado_desde` de hace 4 días.
- [ ] **Step 2:** Comprobarlo con el lector real:
  `python scripts/copia-incidencias-prueba.py target/incidencias-2026-12-10.db`. Después, una prueba temporal en local (no se
  sube) que llame a `LectorCopia.leer` y a `Traductor` sobre ese fichero: 10 incidencias, y `NoTraducido` con el técnico sin
  emparejar.
- [ ] **Step 3: Commit** `git commit -m "test(posventa): script de la copia inventada de incidencias para preprod"`

---

### Task 11: Tipos, API, textos y datos de prueba (web)

**Files:**
- Modify: `api/openapi.json` y `src/shared/api/schema.d.ts`. Copiar el contrato que genera el servidor
  (`cp ../servidor-incidencias-espejo/target/openapi.json api/ && npm run api:types:offline`) o, si no se genera, editar los tipos
  a mano con los records de la Task 8.
- Modify: `src/shared/api/client.ts`. Exportar los tipos `IncidenciasLista`, `IncidenciaResumen`, `IncidenciaFicha`,
  `EstadoEspejo`, `ImportacionesIncidencias` e `ImeiAbierto`, desde `components['schemas'][...]` con los nombres que salgan.
- Create: `src/modules/posventa/api.ts`, `src/modules/posventa/incidencias/textos.ts` y `src/shared/api/incidenciasAbiertas.ts`.
- Modify: `src/test/server.ts`. Por defecto, `*/api/incidencias/contador` → `{ avisos: 0 }` y `*/api/incidencias/imeis-abiertos` → `[]`.
- Create: `src/modules/posventa/test/datos.ts`, con una `Lista` y una `Ficha` inventadas que cubren todos los casos, las del
  prototipo con sus números (`R2051`, `R2047`…).
- Test: `src/modules/posventa/api.test.tsx`

**Interfaces:**
- Produces:
  - `useIncidencias()`. Clave `['incidencias','lista']`, `refetchOnWindowFocus: false`, `meta: { silenciarError: true }`.
  - `useFichaIncidencia(id: number | null)`. Clave `['incidencias','ficha',id]`, `enabled: id != null`.
  - `useContadorIncidencias(habilitado: boolean)`. Clave `['incidencias','contador']`, `refetchInterval: 120_000`,
    `meta: { sinCapa: true }`.
  - `useImportacionesIncidencias(abierto: boolean)`.
  - `useImeisConIncidencia(): Map<string, ImeiAbierto>`. Solo con `tiene(sesion,'LOGISTICA')`, `staleTime: 300_000`,
    `meta: { sinCapa: true, silenciarError: true }`.
- `textos.ts`:
  - `ESTADOS`, `SOLUCIONES`, `AVISO` (web → «Web», telefono → «Llamada», whatsapp → «WhatsApp», simulador → «Simulador»,
    tienda → «Tienda», importada → «Del Excel»);
  - `COMO_LLEGA` (cliente → «Lo envía el cliente», recogida_pendiente → «Recogida por pedir», recogida_pedida → «Recogida pedida»);
  - `MSG_SIN_ACCESO = 'No tienes acceso a Incidencias.'`;
  - `TEXTO_SOLO_LECTURA = 'se trabaja en la app externa'`.

- [ ] **Step 1: Write the failing test.** En `api.test.tsx`, con MSW:
  - `useImeisConIncidencia` devuelve un `Map` por IMEI;
  - con una sesión solo TÉCNICO no hace la petición;
  - `useContadorIncidencias(false)` no pide nada.
- [ ] **Step 2:** `npx vitest run src/modules/posventa/api.test.tsx` → FAIL.
- [ ] **Step 3: Implementación.**
- [ ] **Step 4:** PASS. Después, `npm run typecheck`.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): tipos y consultas de Incidencias, marca de IMEI abiertos"`

---

### Task 12: Lógica pura de la pantalla (web)

**Files:**
- Create: `src/modules/posventa/incidencias/vista.ts`
- Test: `src/modules/posventa/incidencias/vista.test.ts`

**Interfaces:**
- Consumes: `IncidenciaResumen`.
- Produces:
  - `type Pestana = 'hacer' | 'abiertas' | 'tablero' | 'finalizadas'`, `type Sub = 'toca' | 'espera' | 'todo'` y
    `type Chip = 'web' | 'sim' | 'fuera'`.
  - `dePestana(lista, p, hoy: Date)`:
    - `hacer` y `abiertas`: las no finales;
    - `tablero`: no atascadas, no cerradas y las enviadas de los últimos 30 días (por `estadoDesde`);
    - `finalizadas`: las finales.
  - `filtrar(lista, { q, chips })`:
    - chips: `web` = el pedido empieza por «Web»; `sim` = empieza por «Sim»; `fuera` = `fueraDeGarantia === true`.
    - búsqueda sin acentos ni mayúsculas en número, cliente, pedido, caja, modelo, IMEI, IMEI nuevo y texto del motivo;
    - un `/^p?r\d+$/i` exacto solo encuentra ese número y sus `-N`.
  - `delSub(lista, sub)`: `toca` = `quienToca === 'TOCA'`; `espera` = `ESPERA`, `CLIENTE` o `PIEZA`; `todo` = todas.
  - `SECCIONES`: las siete secciones de «Por hacer», en el orden de la spec, cada una con `titulo` y `es(r)`.
  - `secciones(lista)`: las no vacías, con sus filas ordenadas por `estadoDesde` ascendente.
  - `ordenar(lista, p)`: abiertas por `creada` desc.; finalizadas por `estadoDesde` desc.
  - `hayMasEn(lista, actual, filtros, hoy)`: `[{ pestana, titulo, n }]` del resto de pestañas, sin el tablero, con `n > 0`.
  - `pasosRecorrido(r)`: `[abierta, enCamino, llegada, solucion, final]`, booleanos.
    - `enCamino` = `comoLlega === 'recogida_pedida' || llegada`;
    - `solucion` = hay solución o está `cerrada`;
    - `final` = es final.

- [ ] **Step 1: Write the failing test** con los datos de `test/datos.ts`. Un caso por regla, incluidos:
  - «R2051» → solo R2051;
  - «r20» → nada (no es un número exacto: busca «r20» como texto);
  - «Ejemplo» → por cliente;
  - «1234» → por IMEI;
  - «Hay más en» cuenta bien.
- [ ] **Step 2:** `npx vitest run src/modules/posventa/incidencias/vista.test.ts` → FAIL.
- [ ] **Step 3: Implementación.** Funciones puras; las fechas vienen como texto ISO y se comparan con `Date.parse`.
- [ ] **Step 4:** PASS.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): pestañas, filtros, búsqueda y secciones de Incidencias"`

---

### Task 13: Menú, ruta y contador (web)

**Files:**
- Modify: `src/shared/lib/enlaces.ts`. Añadir `'posventa'` a `IdGrupoNav` y `'incidencias'` a `Enlace['badge']`.
- Create: `src/modules/posventa/rutas.tsx` y `src/modules/posventa/BadgeIncidencias.tsx`
- Modify: `src/app/shell/navegacion.ts`. Grupo `{ id: 'posventa', titulo: 'Posventa', enlaces: enlacesPosventa(sesion) }` justo
  **después de Teléfonos**, solo si hay enlaces.
- Modify: `src/app/shell/SubNav.tsx`. `{e.badge === 'incidencias' && <BadgeIncidencias activo={isActive} compacto={plegada} />}`.
- Modify: `src/app/router.tsx`. `{ element: <RequiereAccesoPosventa />, children: [{ path: '/posventa/incidencias', element: <IncidenciasPage /> }] }`.
- Test: `src/app/shell/navegacion.test.ts` (casos nuevos) y `src/modules/posventa/rutas.test.tsx`

**Interfaces:**
- Produces:
  - `enlacesPosventa(sesion)`: con LOGISTICA, `[{ to: '/posventa/incidencias', label: 'Incidencias', icono: LifeBuoy, badge: 'incidencias' }]`;
    sin LOGISTICA, `[]`.
  - `RequiereAccesoPosventa`: con LOGISTICA, `<Outlet />`. Sin ella, el aviso «No tienes acceso a Incidencias.», con el mismo
    mecanismo que `RequiereAccesoTelefonos`, y vuelta a `/reparaciones`.
  - `BadgeIncidencias`: usa `useContadorIncidencias(true)` y no pinta nada con 0. Mismo aspecto que `BadgePendientes`.

- [ ] **Step 1: Write the failing tests:**
  - el técnico no tiene grupo «Posventa»;
  - Logística y admin sí, entre Teléfonos y Estadísticas;
  - el badge con `{ avisos: 6 }` pinta «6»;
  - un técnico en `/posventa/incidencias` ve el aviso y no la página.
- [ ] **Step 2:** FAIL.
- [ ] **Step 3: Implementación.** En el router, `IncidenciasPage` puede ser un componente vacío hasta la Task 14.
- [ ] **Step 4:** PASS. Pasar también las pruebas existentes de navegación y del layout. En las que montan el layout con una
  sesión de Logística, el contador por defecto de MSW (0) no pinta nada.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): menú Posventa › Incidencias con su contador y acceso solo de Logística"`

---

### Task 14: Página, franja, tabla y tablero (web)

**Files:**
- Create: `src/modules/posventa/incidencias/IncidenciasPage.tsx`, `FranjaEspejo.tsx`, `TablaIncidencias.tsx` y `Tablero.tsx`
- Test: `IncidenciasPage.test.tsx`

**Interfaces:**
- Consumes: `useIncidencias`, `vista.ts`, `textos.ts`.
- Produces:
  - La página entera del prototipo, sin los controles morados.
  - Estado de la URL: `?inc=<id>` abre la ficha (Task 15) y `?pestana=` es opcional.
  - El estado local (pestaña, sub, búsqueda y chips) se guarda en un `createStore` como el de los filtros de IMEIs, para que se
    recuerde al volver.

**Comportamiento**, copiado del prototipo (`docs/superpowers/specs/assets/2026-12-09-incidencias-espejo-prototipo.html`, raíz):
- **`FranjaEspejo`**, con cuatro variantes y el botón «Comprobación» (`onComprobacion`). Los textos llevan las fechas en
  formato `dd/MM` y `HH:mm`, en hora de Madrid:
  - Al día: «Copia de solo lectura de la app externa · datos del 10/12 a las 02:00 · Las incidencias se siguen trabajando en la app externa.»
  - Sin la copia de hoy (`faltaCopiaDeHoy`): «La copia de hoy no ha llegado: lo que ves es del 09/12 a las 02:00 · …»
  - Rechazada (`ultimoResultado === 'RECHAZADO'`): «La copia del 10/12 no se aplicó (<motivo>). Lo que ves es del 09/12 a las 02:00.»
  - En modo prueba: añade «Ojo: la app externa está en modo prueba (números PR…)».
  - Si `activo` es falso y no hay datos: «El espejo de incidencias no está activo en este entorno.»
- **Pestañas:**
  - «Por hacer», con el contador rojo de avisos;
  - «Abiertas» y «Finalizadas», con su número;
  - «Tablero».
- **Barra:**
  - selector «Me toca / Esperando / Todo» (solo en «Por hacer»);
  - buscador con el texto «Buscar por número, cliente, pedido o IMEI»;
  - tres chips;
  - «Hay más en …», con enlaces que cambian de pestaña.
- **`TablaIncidencias`:**
  - las columnas de la spec §8;
  - en «Por hacer», una tabla por sección, con su título y su número;
  - la fila seleccionada se resalta, y al pulsar una fila se pone `?inc=`;
  - la última columna lleva la marca y el texto `TEXTO_SOLO_LECTURA`;
  - sin filas: «Nada por aquí.».
- **`Tablero`:**
  - 7 columnas con su número;
  - tarjetas con número, modelo, cliente, «N d en este paso» (en rojo con aviso) y la marca;
  - borde izquierdo rojo si hay aviso;
  - al pulsar se abre la ficha;
  - debajo, «En la etapa 1 las tarjetas no se arrastran: se abre la ficha para mirar.».
- **Errores:** si falla la carga, «No se pudieron cargar las incidencias.» con un botón «Reintentar».

- [ ] **Step 1: Write the failing tests** con MSW y `test/datos.ts`:
  - abre en «Por hacer › Me toca» con las secciones en orden;
  - «Todo» y «Esperando» cambian las filas;
  - el aviso sale en rojo con su texto;
  - los chips filtran;
  - la búsqueda «Ejemplo» en «Abiertas» dice «Hay más en Finalizadas (n)» y el enlace cambia de pestaña;
  - el tablero tiene 7 columnas y no tiene nada arrastrable (ningún `draggable="true"`);
  - pulsar una fila pone `?inc=2051`;
  - las cuatro variantes de la franja;
  - el error de carga con «Reintentar».
- [ ] **Step 2:** FAIL.
- [ ] **Step 3: Implementación** con los componentes del proyecto (`DataTable` si encaja; si no, una `<table>` con las clases de
  las tablas existentes) y los tokens de color de Tailwind del proyecto. Nada de colores sueltos si hay un token equivalente.
- [ ] **Step 4:** PASS. Después, `npm run typecheck && npm run lint`.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): pantalla de Incidencias (franja, pestañas, tabla y tablero) en solo lectura"`

---

### Task 15: Ficha y comprobación (web)

**Files:**
- Create: `src/modules/posventa/incidencias/FichaIncidencia.tsx` y `Comprobacion.tsx`
- Modify: `IncidenciasPage.tsx` (montarlas)
- Test: `FichaIncidencia.test.tsx` y `Comprobacion.test.tsx`

**Interfaces:**
- Consumes: `useFichaIncidencia(id)`, `useImportacionesIncidencias(abierto)`.
- Produces:
  - `<FichaIncidencia id onCerrar />`: panel lateral o «Ver en grande», que se recuerda en `localStorage`
    (`incidencias.fichaGrande`).
  - `<Comprobacion abierto onCerrar />`: panel lateral.

**Ficha.** Las tres columnas, los avisos y los enlaces del prototipo:
- **Cabecera:**
  - número, estado («Sin revisar» si está atascada) y aviso por tarde;
  - avisos de la ficha: «Fuera de garantía», «Sin venta», «Ya vino N vez/veces» y «Sin revisar»;
  - botones «Notas (n)» (desplegable), «Ver en grande»/«Ver en panel» y «Cerrar» (con `aria-label="Cerrar"`). Escape también
    cierra.
- **Columna 1:**
  - «Copia de solo lectura. Esta incidencia se trabaja en la app externa (datos del …).»;
  - «Datos»;
  - «Lo que dice el cliente»: los motivos con su texto del catálogo y «Fotos del cliente: N (se verán en la etapa 2)» si hay;
  - «Historial de este IMEI»: los números enlazan con `?inc=` y las del archivo llevan la etiqueta «Excel antiguo».
- **Columna 2:**
  - «En qué punto está»: estado y desde, cómo llega, llegada (fecha, quién y qué trae), la repara, antes, presupuesto,
    solución, vuelta y cierre;
  - «Lo que hemos encontrado»;
  - «Lo que sabe el ERP de este IMEI»:
    - NSYS: «no está en el stock de NSYS» si viene vacío;
    - NSYS del IMEI nuevo;
    - Ventas: «el ERP no conoce su venta» si viene vacío;
    - Taller: los R… enlazan con `/reparaciones/imeis/<imei>`; «sin reparaciones en el taller» si viene vacío.
- **Columna 3:**
  - «El recorrido», con 5 pasos y sus fechas;
  - «En la misma caja (C…)», «Otras abiertas de este cliente» y «De dónde viene este móvil»: cada uno solo si tiene algo;
  - «Del Excel», si tiene algo;
  - «Historial (N cambios)», plegado, agrupado por fecha y quién, en frases:
    - `Creada` → «La crea.»;
    - `importada` → «Importada del Excel (…).»;
    - el resto → «Campo: antes → **después**».
- **Etiqueta del técnico:** «técnico del ERP», «taller externo» o «sin emparejar» (en rojo).
- **Personas sin emparejar:** el texto tal cual, sin etiqueta.

**Comprobación:**
- «Últimas importaciones»: copia, cuándo, «Aplicada», «Rechazada» o «Error» con su motivo, e incidencias;
- «Por estado (última aplicada)», con la nota «Compáralo con la app externa: lo que ves aquí es lo de las 02:00.»;
- «Lo que no se pudo traducir (N)»: una línea por caso con su etiqueta (técnico, persona, IMEI, motivo, estado, fecha, datos,
  historial), el valor, cuántas y el ejemplo, que enlaza con `?inc=` cuando es un número;
- abajo, «Las firmas automáticas de la app externa no son personas: salen tal cual.».

- [ ] **Step 1: Write the failing tests:**
  - R2051: «De dónde viene este móvil», con su enlace, y la etiqueta «técnico del ERP»;
  - R2039: «Ya vino 2 veces», «Excel antiguo» y «sin emparejar»;
  - R2044: «taller externo»;
  - las notas se despliegan;
  - el historial agrupa;
  - «Ver en grande» se recuerda;
  - Escape cierra;
  - un 404 de la ficha dice «Esa incidencia no existe.»;
  - la comprobación pinta los tres bloques y una rechazada con su motivo.
- [ ] **Step 2:** FAIL.
- [ ] **Step 3: Implementación.**
- [ ] **Step 4:** PASS. Después, `npm run typecheck && npm run lint`.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): ficha de la incidencia y comprobación del espejo"`

---

### Task 16: Marca «Incidencia R…» en IMEIs y Stock de teléfonos (web)

**Files:**
- Create: `src/shared/ui/MarcaIncidencia.tsx`
- Modify: `src/modules/taller/imeis/ImeisPage.tsx` (columna IMEI, al lado del número) y `src/modules/telefonos/stock/columnas.tsx`
  (columna IMEI)
- Test: `src/shared/ui/MarcaIncidencia.test.tsx`, más un caso en `ImeisPage.test.tsx` y otro en `columnas.test.tsx`

**Interfaces:**
- Consumes: `useImeisConIncidencia()`.
- Produces: `<MarcaIncidencia imei={string} />`.
  - Si el IMEI está en el mapa, pinta una pastilla roja «Incidencia R2051», con título «Incidencia abierta: <estado>», que lleva
    a `/posventa/incidencias?inc=<id>` (`Link`, con `stopPropagation` para no seleccionar la fila).
  - Si no, nada.

- [ ] **Step 1: Write the failing tests:**
  - con Logística y un IMEI del mapa sale la pastilla y su enlace;
  - un técnico no ve nada y no se hace la petición;
  - en `ImeisPage` y en la columna IMEI de stock, la pastilla va junto al IMEI.
- [ ] **Step 2:** FAIL.
- [ ] **Step 3: Implementación.**
  - En `columnas.tsx`, la celda ya es un botón: la marca va **fuera** del botón, en un `span` hermano.
  - En `ImeisPage`, al lado del texto del IMEI.
- [ ] **Step 4:** `npm test` → todo en verde (salvo `PedidosFiltros`, que ya falla en `main`). Después, `npm run typecheck && npm run lint`.
- [ ] **Step 5: Commit** `git commit -m "feat(posventa): marca «Incidencia R…» junto al IMEI en IMEIs y Stock de teléfonos"`

---

### Task 17: Versión, CHANGELOG y E2E (web)

**Files:**
- Modify: `package.json` (`"version": "1.6.0"`) y `CHANGELOG.md` (entrada 1.6.0 encima de la última)
- Create: `tests/e2e/incidencias.spec.ts`

**Entrada del CHANGELOG** (en el estilo de las anteriores):
- «Posventa › Incidencias (etapa 1): copia de solo lectura de las incidencias de los revendedores, puesta al día cada noche; mismas pestañas, avisos y ficha; técnicos, IMEI y ventas enlazados con el ERP.»
- «Marca «Incidencia R…» junto al IMEI en Reparaciones › IMEIs y en Stock de teléfonos.»

**E2E (`incidencias.spec.ts`)**, en preprod con la copia inventada de la Task 10 ya importada. Solo lee; nunca contra producción:
- Logística (`E2E_USER`):
  - el menú tiene «Posventa › Incidencias»;
  - la franja dice «Copia de solo lectura»;
  - en «Todo» sale `R9001`;
  - al abrirla sale la ficha con «Lo que sabe el ERP de este IMEI»;
  - «Comprobación» enseña «Técnico Sin Emparejar».
- Técnico (`TEC_USER`): no ve «Posventa». Por URL, `/posventa/incidencias` da el aviso.
- Se respeta el límite de 5 inicios de sesión por minuto: una sesión por usuario, con una pausa de 12 s entre las dos.

- [ ] **Step 1:** Escribir la prueba y la entrada.
- [ ] **Step 2:** `npm run check` → en verde salvo `PedidosFiltros`. La E2E se lanza en preprod (fuera de este plan: guion de
  preprod).
- [ ] **Step 3: Commit** `git commit -m "chore: versión 1.6.0, CHANGELOG y E2E de Incidencias"`

---

### Task 18: Documentación (raíz)

**Files:**
- Create: `docs/modulos/posventa-incidencias.md`
- Modify: `README.md` y `docs/arquitectura.md` (enlace al módulo, como se hizo con `usuarios-y-roles.md`)
- Modify: este plan (sección «Estado» al final)

- [ ] **Step 1:** Escribir el documento del módulo, como consultora y sin datos de la empresa:
  1. Qué es.
  2. Etapas.
  3. Diagrama Mermaid del flujo (Drive → importador → tablas → API → web).
  4. Modelo de datos (el `erDiagram` de la spec).
  5. Reglas (avisos, a quién le toca).
  6. Frenos.
  7. Ajustes (`incidencias.espejo.activo`, `.carpeta`, `.firmas`).
  8. Cómo comprobar que cuadra.
  9. Vuelta atrás.
  10. Ficha de decisión: D1-D9 de la spec, enlazada.
- [ ] **Step 2: Commit** en `docs_incidencias_espejo`: `git commit -m "docs: módulo Posventa › Incidencias (etapa 1)"`

---

## Después del plan (fuera de las tareas, con el OK del usuario)

1. **Revisión de código** de las dos ramas.
2. **Subir las ramas** y apuntarse el turno de preprod en `Apuntes/versiones.md`.
3. **Guion `Apuntes/preprod/v160-preprod.md`:**
   - P1: lee;
   - P2: migración y despliegue, con la copia inventada en una carpeta de Drive de pruebas y los ajustes de preprod;
   - P3: E2E;
   - P4: navegador.
4. **Merge** a `main` (`--no-ff`, haciendo antes `fetch`) y tags `v1.6.0`.
5. **Guion `Apuntes/prod-v160.md`:**
   - compartir la carpeta de copias con la cuenta de servicio del ERP;
   - rellenar `Reparador_externo` (nombres en el guion privado);
   - ajustes y migración;
   - despliegue;
   - comprobar la primera importación;
   - Logística compara unos días.
6. Con el espejo comprobado, el **diseño de la etapa 2**: acciones, arrastre en el tablero, web, hoja de seguimiento, bot y
   apagado de Incidencias en la app externa.

## Estado

Tareas 0-18 hechas.

- **Servidor:** rama `dev_incidencias_espejo`, cabeza `ae322a6`.
- **Web:** rama `dev_incidencias_espejo`, cabeza `fd2d58b`.
- **Raíz (docs):** rama `docs_incidencias_espejo`, módulo `docs/modulos/posventa-incidencias.md`.

Desviaciones respecto al diseño:
- La API envía las fechas en UTC, como el resto del ERP (el espejo guarda hora de Madrid; se convierte en la frontera de la API),
  y el tablero toma «días en este paso» del campo del servidor `diasEnPaso`.
- Las claves ajenas del espejo a `Tecnico` y `Reparador_externo` son `ON DELETE SET NULL`: borrar un técnico nunca lo bloquea el
  espejo y se conserva el nombre original como texto.
- La marca «Incidencia R…» va en su propia línea bajo el IMEI en Reparaciones › IMEIs (junto al IMEI en Stock de teléfonos).
- El traductor nunca para la importación (notas sin texto se saltan, historial sin campo «(sin campo)», estado ausente «abierta»,
  valores mal tipados como «dato»). Toda importación acaba en OK, RECHAZADO o ERROR; RECHAZADO no se reintenta y ERROR sí.

Pendiente: lo de «Después del plan» (revisión, subida de ramas, preprod, merge, producción).
