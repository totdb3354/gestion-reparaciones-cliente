# Reservados con ayudas (1.1.0) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** El IMEI reservado de Pedidos lleva las mismas ayudas que uno picado; Stock de teléfonos enseña los reservados con «Ver reservados» (cliente y pedido); un reservado con grado F, FD o RMA suelta su reserva también con el bot y el bot lo devuelve.

**Architecture:** Servidor Spring (`gestion-reparaciones-servidor`, Java 17, JdbcTemplate, JUnit 5 + Mockito) y web React (`gestion-reparaciones-web`, TypeScript, Vitest + Testing Library + MSW). Son submódulos del repo raíz `ProgramaReparaciones`. El servidor calcula el aviso del reservado con el mismo `AvisoImei.de` y rellena los campos que ya existen; el stock recibe un campo nuevo `reserva` desde Pedidos por una interfaz del paquete `nsys` (sin que `nsys` dependa de `pedidos`). La web reutiliza `partesAviso`/`lineasAviso` y añade un interruptor.

**Tech Stack:** Java 17 + Maven (portables en `C:\Users\dev\tools`, Bash), Spring Boot, springdoc (OpenAPI), React 19 + TanStack Table, Vitest, openapi-typescript.

**Spec:** [docs/superpowers/specs/2026-12-02-reservados-ayudas-design.md](../specs/2026-12-02-reservados-ayudas-design.md) · **Prototipo:** [assets/2026-12-02-stock-ver-reservados-prototipo.html](../specs/assets/2026-12-02-stock-ver-reservados-prototipo.html)

## Global Constraints

- Versión **1.1.0** (SemVer estricto X.Y.Z, nunca 4 números); la web sube su número aunque el cambio sea de servidor.
- Rama `dev_pedidos_reservados_ayuda` en el repo raíz, en `gestion-reparaciones-servidor` y en `gestion-reparaciones-web`; merge `--no-ff` y tags **solo cuando el usuario lo confirme**. Nada de push sin confirmar.
- Commits sin `Co-Authored-By` de Claude.
- Datos de tests y docs inventados (repos públicos): nada de clientes, pedidos o IMEIs reales.
- Un reservado **no cuenta** como stock (ayuda visual); **no cuenta** en «no cuadran».
- Sin migraciones; el contrato de la API solo **añade** `MovilStock.reserva` (nullable).
- Color de reserva: `#1565C0` sobre `#E3F2FD` (el de «reservado para este pedido»).
- En `gestion-reparaciones-web` hay un cambio ajeno sin commitear (`src/modules/taller/asignaciones/admin.test.tsx`): **no tocarlo ni añadirlo** a ningún commit.
- Bash para todo (Maven incluido); `git add` siempre con rutas concretas.

---

### Task 0: Ramas

**Files:** ninguno.

- [ ] **Step 1: Crear la rama en los dos submódulos** (la del repo raíz ya existe, con la spec)

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-servidor fetch -q && git -C gestion-reparaciones-servidor switch -c dev_pedidos_reservados_ayuda origin/main
git -C gestion-reparaciones-web fetch -q && git -C gestion-reparaciones-web switch -c dev_pedidos_reservados_ayuda origin/main
```
Expected: `Switched to a new branch 'dev_pedidos_reservados_ayuda'` dos veces (el cambio ajeno de `admin.test.tsx` viaja sin tocarse).

---

### Task 1: Servidor · F, FD o RMA sueltan la reserva (`NO_VENDIBLE`) y el bot la devuelve

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Reservas.java` (constantes ~L40-66, `motivoParaSoltar` ~L202-216)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/bot/BotDAO.java` (`MOTIVOS_RESERVA_SALIDA` ~L72-75, `ES_SALIDA` ~L78-79, javadoc de `Apunte.salida`)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/CambioImei.java` (javadoc L19 y L43: añadir `NO_VENDIBLE` a la lista de motivos)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/bot/BotDAOTest.java`

**Interfaces:**
- Produces: `public static final String Reservas.NO_VENDIBLE = "NO_VENDIBLE"` (lo usa la web en el historial, Task 4).

- [ ] **Step 1: Tests que fallan (ReservasTest)**

Sustituir el test `enStockConUnGradoQueNoSeVendeSeSueltaComoNoDisponible` por estos dos, y añadir el del bot detrás de `conAlBotUnReservadoEnPedidosRealizadosEsSuPropioDescuentoYNoSeSuelta`:

```java
    @Test void enStockConUnGradoQueNoSeVendeSeSueltaComoNoVendible() {
        filas(reservada(1, IMEI_1));
        MovilNsys conRma = new MovilNsys(IMEI_1, "BT-1", "Apple iPhone 13 128GB", "RMA", "Available", LISTOS, "Proveedor", null, null,
                SKU, "13", "13", "128GB", "Azul", "RMA", false, null, null, EstadoMovil.STOCK, null, null);
        reservados(conRma);
        stock();
        reservas.pasada(AHORA);
        verify(dao).soltarReserva(eq(1), anyString(), eq(Reservas.NO_VENDIBLE), eq(AHORA));
    }

    @Test void conAlBotUnReservadoEnPedidosRealizadosConGradoFSeSueltaComoNoVendible() {
        when(dao.reservadosAlBot()).thenReturn(true);
        filas(reservada(1, IMEI_1), reservada(2, IMEI_2));
        MovilNsys conF = new MovilNsys(IMEI_1, "BT-1", "Apple iPhone 13 128GB", "F", "Available", "Pedidos realizados", "Proveedor", null,
                null, SKU, "13", "13", "128GB", "Azul", "F", false, null, null, EstadoMovil.DE_PEDIDO, null, null);
        reservados(conF, movil(IMEI_2, "Pedidos realizados", EstadoMovil.DE_PEDIDO));
        stock();
        reservas.pasada(AHORA);
        verify(dao).soltarReserva(eq(1), anyString(), eq(Reservas.NO_VENDIBLE), eq(AHORA));
        verify(dao, never()).soltarReserva(eq(2), any(), any(), any());
    }

    @Test void sinAlBotUnReservadoEnPedidosRealizadosConGradoFSigueSiendoEnPedidosRealizados() {
        filas(reservada(1, IMEI_1));
        MovilNsys conF = new MovilNsys(IMEI_1, "BT-1", "Apple iPhone 13 128GB", "F", "Available", "Pedidos realizados", "Proveedor", null,
                null, SKU, "13", "13", "128GB", "Azul", "F", false, null, null, EstadoMovil.DE_PEDIDO, null, null);
        reservados(conF);
        stock();
        reservas.pasada(AHORA);
        verify(dao).soltarReserva(eq(1), anyString(), eq(Reservas.EN_PEDIDOS_REALIZADOS), eq(AHORA));
    }
```

(El grado que vale sale de `m.grade()`, el 4.º argumento de `MovilNsys`: ver el `@BeforeEach` del test.)

- [ ] **Step 2: Test que falla (BotDAOTest)**

En el test que ya comprueba `SQL_CANDIDATOS` (~L60), cambiar la cadena esperada para que incluya el motivo nuevo:

```java
        assertTrue(BotDAO.SQL_CANDIDATOS.contains("c.IMEI_ANTERIOR = b.IMEI AND (c.TIPO IN ('IMEI', 'RESERVA_SUSTITUIDA')"
                + " OR (c.TIPO = 'RESERVA_QUITADA' AND c.DETALLE IN ('CANCELADA', 'MARCADA', 'SIMULADOR_APAGADO', 'NO_VENDIBLE', 'YA_NO_ESTA', 'EN_PEDIDOS_REALIZADOS')))"));
```

En el bucle `for (String motivo : List.of("CANCELADA", "MARCADA"))` (~L202), añadir `"NO_VENDIBLE"`:

```java
        for (String motivo : List.of("CANCELADA", "MARCADA", "NO_VENDIBLE"))
```

Y al final de la clase:

```java
    /** 1.1.0: un reservado al que el taller le pone F, FD o RMA suelta la reserva; si el bot lo desconto, lo devuelve a su caja. */
    @Test void soltarPorGradoNoVendibleEsUnaSalidaDeReserva() {
        String noVendible = com.reparaciones.servidor.pedidos.Reservas.NO_VENDIBLE;
        assertTrue(BotDAO.ES_SALIDA.contains(noVendible));
        assertTrue(BotDAO.SQL_ULTIMA_SALIDA.contains(noVendible));
        BotDAO.Apunte apunte = new BotDAO.Apunte(11, LocalDateTime.of(2026, 12, 2, 9, 0), "350000000000001", null, "RESERVA_QUITADA", noVendible, null);
        assertEquals(new ReglaDevoluciones.Salida(11, apunte.fecha(), "el ERP", ReglaDevoluciones.SALIDA_RESERVA), apunte.salida("350000000000001"));
    }
```

- [ ] **Step 3: Ver que fallan**

Run: `cd gestion-reparaciones-servidor && mvn -q test -Dtest='ReservasTest,BotDAOTest'`
Expected: error de compilación `cannot find symbol ... NO_VENDIBLE`.

- [ ] **Step 4: Implementación en Reservas**

Junto a `NO_DISPONIBLE`:

```java
    /** 1.1.0: el grado que vale es F, FD o RMA ({@link EstadoMovil#NO_VENDIBLES}) y el movil esta en stock o, con al-bot, «de pedido»
     *  por el propio descuento del bot: ya no se vende. Para el bot es una salida de reserva: si lo desconto, lo devuelve a su caja. */
    public static final String NO_VENDIBLE = "NO_VENDIBLE";
```

En `motivoParaSoltar(f, movil, vale, puesto, alBot, simuladorAlBot)`, sustituir las líneas desde `EstadoMovil estado = ...` hasta `if (estado != EstadoMovil.STOCK && estado != EstadoMovil.DE_PEDIDO) return NO_DISPONIBLE;` por:

```java
        String grado = grado(movil, vale);
        EstadoMovil estado = movil.estado() == null ? null : movil.estado().conGrado(grado);
        if (estado == EstadoMovil.DE_PEDIDO && !(alBot && (!delSimulador(f) || simuladorAlBot))) return EN_PEDIDOS_REALIZADOS;
        // 1.1.0: F, FD o RMA no se venden; tambien «de pedido» (con al-bot, el descuento del bot no cambia el grado).
        boolean vivo = movil.estado() == EstadoMovil.STOCK || movil.estado() == EstadoMovil.DE_PEDIDO;
        if (vivo && grado != null && EstadoMovil.NO_VENDIBLES.contains(grado.strip().toUpperCase(java.util.Locale.ROOT))) return NO_VENDIBLE;
        if (estado != EstadoMovil.STOCK && estado != EstadoMovil.DE_PEDIDO) return NO_DISPONIBLE;
```

Actualizar el javadoc de la clase (L30) añadiendo `{@link #NO_VENDIBLE}` a la lista de motivos y «y NO_VENDIBLE (1.1.0)» a lo que devuelven las devoluciones.

- [ ] **Step 5: Implementación en BotDAO**

```java
    static final Set<String> MOTIVOS_RESERVA_SALIDA = Set.of(Reservas.CANCELADA, Reservas.MARCADA, Reservas.SIMULADOR_APAGADO,
            Reservas.NO_VENDIBLE);
```

```java
    static final String ES_SALIDA = "(c.TIPO IN ('IMEI', 'RESERVA_SUSTITUIDA') OR (c.TIPO = 'RESERVA_QUITADA' AND c.DETALLE IN ('"
            + Reservas.CANCELADA + "', '" + Reservas.MARCADA + "', '" + Reservas.SIMULADOR_APAGADO + "', '" + Reservas.NO_VENDIBLE + "', '"
            + Reservas.YA_NO_ESTA + "', '" + Reservas.EN_PEDIDOS_REALIZADOS + "')))";
```

En el javadoc de `MOTIVOS_RESERVA_SALIDA` añadir: «NO_VENDIBLE (1.1.0) sí: el móvil sigue en la empresa, con un grado que no se vende.»

- [ ] **Step 6: Ver que pasan**

Run: `mvn -q test -Dtest='ReservasTest,BotDAOTest,Bot*Test,Devoluciones*Test'`
Expected: BUILD SUCCESS.

- [ ] **Step 7: Commit**

```bash
git -C gestion-reparaciones-servidor add src/main/java/com/reparaciones/servidor/pedidos/Reservas.java src/main/java/com/reparaciones/servidor/bot/BotDAO.java src/main/java/com/reparaciones/servidor/pedidos/CambioImei.java src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java src/test/java/com/reparaciones/servidor/bot/BotDAOTest.java
git -C gestion-reparaciones-servidor commit -m "feat(reservas): F, FD o RMA sueltan la reserva tambien con el bot (NO_VENDIBLE) y el bot la devuelve"
```

---

### Task 2: Servidor · el aviso del IMEI reservado en Pedidos

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/VistaFilas.java` (`vistas` L173-232, `llevaAviso` L240-246)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilaVista.java` (javadoc ~L26-28)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/VistaFilasTest.java`

**Interfaces:**
- Produces: las filas sin IMEI y con `imeiReservado` traen `nivel`, `motivo`, `skuMovil`, `caja` y `detalle` del reservado (los mismos campos de `FilaVista`; la web los lee en Task 4).

- [ ] **Step 1: Tests que fallan**

Helper detrás de `fila(...)`:

```java
    /** Una fila pendiente sin IMEI y con {@code reservado} reservado hace una hora. */
    private static FilaPedido reservada(int id, String reservado) {
        FilaPedido f = fila(id, null, null);
        return new FilaPedido(f.id(), f.fecha(), f.plataforma(), f.sku(), null, f.pedido(), f.fechaCompra(), f.origen(), f.canal(),
                f.posicion(), f.cerradaEn(),
                null, null, null,                    // envioFecha, transportista, seguimiento
                null, null, null, null,              // reabiertaEn, envioId, impresaEn, faltaEnviarEn
                null, null, null, null, null,        // sincronizadaEn, marca, marcaNota, marcaEn, marcaPor
                null, null,                          // asociadaEn, asociadaOrigen
                null, null, null,                    // validadaImei, validadaEn, validadaPor
                null, null,                          // fechaSalida, pais
                reservado, AHORA.minusHours(1), null);
    }

    /** Como {@link #reservada}, con un IMEI ya picado. */
    private static FilaPedido picadaConReserva(int id, String imei, String reservado) {
        FilaPedido r = reservada(id, reservado);
        return new FilaPedido(r.id(), r.fecha(), r.plataforma(), r.sku(), imei, r.pedido(), r.fechaCompra(), r.origen(), r.canal(),
                r.posicion(), r.cerradaEn(), null, null, null, null, null, null, null, null, null, null, null, null, null, null,
                null, null, null, null, null, reservado, r.reservadaEn(), null);
    }
```

Tests:

```java
    @Test void unaFilaReservadaTraeElAvisoDelReservado() {
        when(dao.delPeriodo(any(), any())).thenReturn(List.of(reservada(1, IMEI1)));
        when(dao.shippyProConImei(any(), any())).thenReturn(List.of());
        nsysConUnMovilQueCuadra(movil(IMEI1));
        when(nsys.trabajosAbiertos(anyCollection())).thenReturn(Map.of(NsysDAO.claveCruce(IMEI1),
                List.of(new TrabajoAbierto("REPARACION", "Técnico 1", AHORA.minusHours(2), null))));

        FilaVista f = vista.filas(null, null, null).filas().get(0);

        assertNull(f.imei());
        assertEquals(IMEI1, f.imeiReservado());
        assertNotNull(f.nivel(), "el reservado lleva aviso");
        assertEquals("Listos", f.caja());
        assertEquals(1, f.detalle().trabajos().size(), "quién lo tiene sale también en el reservado");
        assertNull(f.motivoValidado());
    }

    @Test void unReservadoPicadoEnOtraFilaEsEnOtroPedido() {
        when(dao.delPeriodo(any(), any())).thenReturn(List.of(reservada(1, IMEI1)));
        when(dao.shippyProConImei(any(), any())).thenReturn(List.of(fila(7, IMEI1, null)));
        nsysConUnMovilQueCuadra(movil(IMEI1));

        FilaVista f = vista.filas(null, null, null).filas().get(0);

        assertEquals("MAL", f.nivel());
        assertEquals("EN_OTRA_FILA", f.motivo());
    }

    @Test void conImeiPicadoElAvisoEsDelPicadoAunqueHayaReserva() {
        when(dao.delPeriodo(any(), any())).thenReturn(List.of(picadaConReserva(1, IMEI1, IMEI2)));
        when(dao.shippyProConImei(any(), any())).thenReturn(List.of());
        nsysConUnMovilQueCuadra(movil(IMEI1)); // IMEI2 no esta en NSYS: si el aviso fuera del reservado, saldria NO_EN_NSYS

        FilaVista f = vista.filas(null, null, null).filas().get(0);

        assertEquals("OK", f.nivel());
        assertNull(f.motivo());
    }
```

(Imports si faltan: `com.reparaciones.servidor.nsys.TrabajoAbierto`, `com.reparaciones.servidor.nsys.NsysDAO`.)

- [ ] **Step 2: Ver que fallan**

Run: `mvn -q test -Dtest=VistaFilasTest`
Expected: FAIL en `unaFilaReservadaTraeElAvisoDelReservado` («el reservado lleva aviso») y en `unReservadoPicadoEnOtraFilaEsEnOtroPedido`.

- [ ] **Step 3: Implementación**

Sustituir `llevaAviso` por:

```java
    /** El IMEI del que se calcula el aviso (1.1.0): el picado; sin el, el reservado. Null si la fila no lleva aviso: solo las de
     *  ShippyPro pendientes, no pendientes y enviadas (en una impresa el aviso solo informa, 0.9.46.2; la web no la cuenta en «no
     *  cuadran» ni deja validarla). */
    static String imeiAviso(FilaPedido f) {
        String estado = estado(f);
        if (!PENDIENTE.equals(estado) && !NO_PENDIENTE.equals(estado) && !ENVIADA.equals(estado)) return null;
        if (f.imei() != null && !f.imei().isBlank()) return f.imei();
        return f.imeiReservado() == null || f.imeiReservado().isBlank() ? null : f.imeiReservado();
    }
```

En `vistas`, primer bucle:

```java
        for (FilaPedido f : filas) {
            String imei = imeiAviso(f);
            if (imei == null) continue;
            imeis.add(imei);
            if (f.sku() != null) skus.add(f.sku());
        }
```

Segundo bucle, el bloque del aviso:

```java
            AvisoImei aviso = null;
            String imeiAviso = imeiAviso(f);
            if (imeiAviso != null) {
                String clave = NsysDAO.claveCruce(imeiAviso);
                MovilNsys m = moviles.get(clave);
                LoQueVale.Valor v = m == null ? null : vale.apply(m);
                Aceptacion ac = f.canal() == null ? null : acepta.para(f.canal(), f.sku());
                // Otra fila (no esta) con el mismo movil picado; la reserva de esta fila no cuenta.
                boolean enOtraFila = puestos.getOrDefault(clave, Set.of()).stream().anyMatch(id -> id != f.id());
                aviso = AvisoImei.de(ac, f.canal(), m, v, trabajos.getOrDefault(clave, List.of()), enOtraFila);
            }
```

(`validada` ya compara `validadaImei` con `f.imei()`: con el IMEI nulo nunca vale. No tocar.) El comentario de la primera línea de `vistas` pasa a: «Una sola carga para todas: las pendientes, las no pendientes y las enviadas con IMEI picado o, sin él, reservado (1.1.0), llevan aviso.»

En `FilaVista`, javadoc de `nivel`/`detalle`: añadir «Sin IMEI y con reserva, el aviso es del reservado (1.1.0).»

- [ ] **Step 4: Ver que pasan**

Run: `mvn -q test -Dtest='VistaFilasTest,FilasControllerTest'`
Expected: BUILD SUCCESS.

- [ ] **Step 5: Commit**

```bash
git -C gestion-reparaciones-servidor add src/main/java/com/reparaciones/servidor/pedidos/VistaFilas.java src/main/java/com/reparaciones/servidor/pedidos/FilaVista.java src/test/java/com/reparaciones/servidor/pedidos/VistaFilasTest.java
git -C gestion-reparaciones-servidor commit -m "feat(pedidos): la fila reservada trae el aviso del IMEI reservado (n/a, tecnico, SIM, caja)"
```

---

### Task 3: Servidor · la reserva de cada móvil en Stock de teléfonos

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/nsys/ReservaMovil.java`
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/nsys/ReservasDeStock.java`
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/ReservasParaStock.java`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java` (junto a `SQL_RESERVAS_VIVAS`, ~L245)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/nsys/StockTelefonosController.java` (constructores L60-69, `stock()` L76-91, record `MovilStock` L292-298)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ReservasParaStockTest.java` (nuevo)
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/nsys/StockTelefonosControllerTest.java`

**Interfaces:**
- Produces: `record ReservaMovil(String pedido, String cliente, String canal, LocalDateTime desde)` (nsys); `interface ReservasDeStock { Map<String, ReservaMovil> porClave(); }` (clave = `NsysDAO.claveCruce(imei)`); `MovilStock.reserva` (JSON `reserva: { pedido, cliente, canal, desde } | null`), que lee la web en Task 5.

- [ ] **Step 1: Tests que fallan**

`ReservasParaStockTest.java`:

```java
package com.reparaciones.servidor.pedidos;

import com.reparaciones.servidor.nsys.ReservaMovil;
import org.junit.jupiter.api.Test;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowCallbackHandler;

import java.sql.ResultSet;
import java.sql.Timestamp;
import java.time.LocalDateTime;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

/** La reserva de cada movil para «Ver reservados» del stock (1.1.0). Datos inventados. */
class ReservasParaStockTest {

    private static final LocalDateTime T = LocalDateTime.of(2026, 12, 2, 9, 14);

    @Test void unaWebDiceElClienteYElPedido() {
        assertEquals(new ReservaMovil("10482", "Cliente Uno", "PARTICULARES", T),
                ReservasParaStock.reserva("PARTICULARES", "10482", " Cliente Uno ", null, T));
    }

    @Test void unaWebSinClienteLoDejaNulo() {
        assertNull(ReservasParaStock.reserva("DISTRIBUIDORES", "10490", "  ", null, T).cliente());
    }

    @Test void amazonNoTieneClienteYSinAsociarTampocoPedido() {
        assertEquals(new ReservaMovil(null, null, "AMAZON", T), ReservasParaStock.reserva("AMAZON", "402-1111111-2222222", "AMZ", null, T));
        assertEquals(new ReservaMovil("402-1111111-2222222", null, "AMAZON_STOCKROOM", T),
                ReservasParaStock.reserva("AMAZON_STOCKROOM", "402-1111111-2222222", "FNSK", T.minusDays(1), T));
    }

    @Test void elDaoDaUnaReservaPorImeiYGanaLaMasAntigua() throws Exception {
        JdbcTemplate jdbc = mock(JdbcTemplate.class);
        doAnswer(inv -> {
            RowCallbackHandler h = inv.getArgument(1);
            h.processRow(fila("350000000000001", "PARTICULARES", "10482", "Cliente Uno", T.minusHours(2)));
            h.processRow(fila("350000000000001", "PARTICULARES", "10499", "Cliente Dos", T));
            h.processRow(fila("350000000000002", "AMAZON", "402-1111111-2222222", "AMZ", T));
            return null;
        }).when(jdbc).query(eq(FilasDAO.SQL_RESERVAS_PARA_STOCK), any(RowCallbackHandler.class));

        Map<String, ReservaMovil> r = new FilasDAO(jdbc).reservasParaStock();

        assertEquals(2, r.size());
        assertEquals("10482", r.get("350000000000001").pedido());
        assertEquals("AMAZON", r.get("350000000000002").canal());
        assertTrue(FilasDAO.SQL_RESERVAS_PARA_STOCK.contains("WHERE IMEI_RESERVADO IS NOT NULL ORDER BY RESERVADA_EN, ID_FILA"));
    }

    private static ResultSet fila(String imei, String canal, String pedido, String plataforma, LocalDateTime desde) throws Exception {
        ResultSet rs = mock(ResultSet.class);
        when(rs.getString("IMEI_RESERVADO")).thenReturn(imei);
        when(rs.getString("CANAL")).thenReturn(canal);
        when(rs.getString("PEDIDO")).thenReturn(pedido);
        when(rs.getString("PLATAFORMA")).thenReturn(plataforma);
        when(rs.getTimestamp("ASOCIADA_EN")).thenReturn(null);
        when(rs.getTimestamp("RESERVADA_EN")).thenReturn(Timestamp.valueOf(desde));
        return rs;
    }
}
```

En `StockTelefonosControllerTest`, al final:

```java
    @Test void elStockDiceLaReservaDeCadaMovilYNulaSiNoLaHay() {
        when(dao.enEmpresa()).thenReturn(List.of(
                movil("350000000000001", "BT-9001", "A", "Listos", "Listos", EstadoMovil.DE_PEDIDO),
                movil("350000000000002", "BT-9001", "A", "Listos", "Listos", EstadoMovil.STOCK)));
        ReservaMovil r = new ReservaMovil("10482", "Cliente Uno", "PARTICULARES", AHORA.minusHours(3));
        StockTelefonosController conReservas = new StockTelefonosController(dao, new TallerNsys(dao, tallerDao, logDao, reloj), reloj,
                () -> Map.of(NsysDAO.claveCruce("350000000000001"), r));
        JsonNode stock = json(conReservas.stock());
        assertEquals("Cliente Uno", stock.get(0).get("reserva").get("cliente").asText());
        assertEquals("10482", stock.get(0).get("reserva").get("pedido").asText());
        assertEquals("PARTICULARES", stock.get(0).get("reserva").get("canal").asText());
        assertTrue(stock.get(1).get("reserva").isNull());
    }
```

- [ ] **Step 2: Ver que fallan**

Run: `mvn -q test -Dtest='ReservasParaStockTest,StockTelefonosControllerTest'`
Expected: error de compilación (`ReservaMovil`, `ReservasParaStock`, `SQL_RESERVAS_PARA_STOCK` no existen).

- [ ] **Step 3: Implementación**

`nsys/ReservaMovil.java`:

```java
package com.reparaciones.servidor.nsys;

import io.swagger.v3.oas.annotations.media.Schema;

import java.time.LocalDateTime;

/** La reserva de Pedidos de un movil del stock (1.1.0, «Ver reservados»): el pedido (Amazon sin asociar: nulo), el cliente (webs y
 *  Simulador: el de la fila; Amazon: nulo), el canal de la fila y cuando se reservo. */
public record ReservaMovil(@Schema(nullable = true) String pedido, @Schema(nullable = true) String cliente,
                           @Schema(nullable = true) String canal, LocalDateTime desde) {}
```

`nsys/ReservasDeStock.java`:

```java
package com.reparaciones.servidor.nsys;

import java.util.Map;

/** Las reservas de IMEI de Pedidos que enseña el stock (1.1.0), por {@link NsysDAO#claveCruce}. Es una interfaz para que nsys no
 *  dependa de pedidos: la implementa {@code pedidos.ReservasParaStock}. */
@FunctionalInterface
public interface ReservasDeStock {
    Map<String, ReservaMovil> porClave();
}
```

`pedidos/ReservasParaStock.java`:

```java
package com.reparaciones.servidor.pedidos;

import com.reparaciones.servidor.nsys.ReservaMovil;
import com.reparaciones.servidor.nsys.ReservasDeStock;
import org.springframework.stereotype.Component;

import java.time.LocalDateTime;
import java.util.Map;

/** Las reservas vivas de Pedidos para Stock de teléfonos (1.1.0, spec «reservados con ayudas» parte 2). */
@Component
public class ReservasParaStock implements ReservasDeStock {

    private final FilasDAO dao;

    public ReservasParaStock(FilasDAO dao) {
        this.dao = dao;
    }

    @Override public Map<String, ReservaMovil> porClave() {
        return dao.reservasParaStock();
    }

    /** Lo que se enseña de una reserva: en Amazon no hay cliente y el pedido solo vale asociado (como {@code pedidoVisible} de la
     *  web); en las webs y el Simulador el cliente es la PLATAFORMA de la fila (vacia: nulo). */
    static ReservaMovil reserva(String canal, String pedido, String plataforma, LocalDateTime asociadaEn, LocalDateTime desde) {
        boolean amazon = "AMAZON".equals(canal) || "AMAZON_STOCKROOM".equals(canal);
        if (amazon) return new ReservaMovil(asociadaEn == null ? null : pedido, null, canal, desde);
        String cliente = plataforma == null || plataforma.isBlank() ? null : plataforma.strip();
        return new ReservaMovil(pedido, cliente, canal, desde);
    }
}
```

`FilasDAO`, detrás de `reservasVivas()`:

```java
    static final String SQL_RESERVAS_PARA_STOCK = "SELECT IMEI_RESERVADO, CANAL, PEDIDO, PLATAFORMA, ASOCIADA_EN, RESERVADA_EN"
            + " FROM Pedido_fila WHERE IMEI_RESERVADO IS NOT NULL ORDER BY RESERVADA_EN, ID_FILA";

    /** Las reservas de ahora por IMEI ({@link NsysDAO#claveCruce}) para el stock (1.1.0); con un IMEI en dos filas (no deberia),
     *  la mas antigua. */
    public Map<String, com.reparaciones.servidor.nsys.ReservaMovil> reservasParaStock() {
        Map<String, com.reparaciones.servidor.nsys.ReservaMovil> r = new LinkedHashMap<>();
        jdbc.query(SQL_RESERVAS_PARA_STOCK, (ResultSet rs) -> {
            Timestamp asociada = rs.getTimestamp("ASOCIADA_EN");
            Timestamp desde = rs.getTimestamp("RESERVADA_EN");
            r.putIfAbsent(NsysDAO.claveCruce(rs.getString("IMEI_RESERVADO")), ReservasParaStock.reserva(rs.getString("CANAL"),
                    rs.getString("PEDIDO"), rs.getString("PLATAFORMA"), asociada == null ? null : asociada.toLocalDateTime(),
                    desde == null ? null : desde.toLocalDateTime()));
        });
        return r;
    }
```

(La lambda `(ResultSet rs) -> {...}` sin valor devuelto es un `RowCallbackHandler`, igual que en `reservasVivas()`.)

`StockTelefonosController`:

```java
    private final ReservasDeStock reservas;

    @Autowired
    public StockTelefonosController(NsysDAO dao, TallerNsys taller, ReservasDeStock reservas) {
        this(dao, taller, Clock.system(MADRID), reservas);
    }

    StockTelefonosController(NsysDAO dao, TallerNsys taller, Clock clock) {
        this(dao, taller, clock, Map::of);
    }

    StockTelefonosController(NsysDAO dao, TallerNsys taller, Clock clock, ReservasDeStock reservas) {
        this.dao = dao;
        this.taller = taller;
        this.clock = clock;
        this.reservas = reservas;
    }
```

En `stock()`, antes del `return`: `Map<String, ReservaMovil> reservadas = reservas.porClave();`, y añadir como último argumento de `new MovilStock(...)`: `reservadas.get(NsysDAO.claveCruce(m.imeiSn()))`. En el record:

```java
                              @Schema(nullable = true) String skuNsys, @Schema(nullable = true) ReservaMovil reserva) {}
```

Javadoc de `stock()`: añadir «Desde la 1.1.0, la reserva de Pedidos de cada móvil (nula sin reserva): solo para enseñarla, no cambia el estado.»

- [ ] **Step 4: Ver que pasan (incluye el contrato y el arranque)**

Run: `mvn -q test`
Expected: BUILD SUCCESS (incluye `OpenApiContractTest`, que deja `target/openapi.json` con `MovilStock.reserva`).

- [ ] **Step 5: Commit**

```bash
git -C gestion-reparaciones-servidor add src/main/java/com/reparaciones/servidor/nsys/ReservaMovil.java src/main/java/com/reparaciones/servidor/nsys/ReservasDeStock.java src/main/java/com/reparaciones/servidor/pedidos/ReservasParaStock.java src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java src/main/java/com/reparaciones/servidor/nsys/StockTelefonosController.java src/test/java/com/reparaciones/servidor/pedidos/ReservasParaStockTest.java src/test/java/com/reparaciones/servidor/nsys/StockTelefonosControllerTest.java
git -C gestion-reparaciones-servidor commit -m "feat(stock-telefonos): cada movil trae su reserva de Pedidos (cliente y pedido) para Ver reservados"
```

---

### Task 4: Web · tipos al día y la celda del reservado en Pedidos

**Files:**
- Modify: `gestion-reparaciones-web/api/openapi.json` (copia de `../gestion-reparaciones-servidor/target/openapi.json`)
- Modify: `gestion-reparaciones-web/src/shared/api/schema.d.ts` (generado)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/filas.ts` (`claseCelda` L278-284, `noCuadra` L287)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/CeldaImei.tsx` (`ContenidoImei` L45-69, `titulo`/botón L96-103, Simulador L117-119, histórico L124-129)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/historial.ts` (`RESERVA_QUITADA`, ~L58-68)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/AyudaPedidos.tsx` (L102)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/test/fabrica.ts` (`movil`: `reserva: null`)
- Test: `gestion-reparaciones-web/src/modules/telefonos/pedidos/filas.test.ts`, `PedidosPage.test.tsx` (L466-480), `historial.test.ts`, `PedidosAyuda.test.tsx`

**Interfaces:**
- Consumes: `FilaVista.nivel/motivo/caja/detalle` rellenos en las reservadas (Task 2); `MovilStock.reserva` (Task 3, solo los tipos aquí); motivo `NO_VENDIBLE` (Task 1).

- [ ] **Step 1: Tipos**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
cp ../gestion-reparaciones-servidor/target/openapi.json api/openapi.json
npm run api:types:offline
grep -n "reserva" src/shared/api/schema.d.ts | head
```
Expected: aparece `reserva: components["schemas"]["ReservaMovil"] | null` (o el nombre que dé springdoc) en `StockTelefonosMovilStock`. Añadir `reserva: null` a la fábrica `movil()` de `src/modules/telefonos/test/fabrica.ts` (detrás de `skuNsys: null`). Run `npx tsc --noEmit -p .` → sin errores.

- [ ] **Step 2: Tests que fallan**

`filas.test.ts` (añadir; usa la fábrica `fila` ya importada en el fichero):

```ts
describe('1.1.0: el aviso del IMEI reservado', () => {
  const reservada = (p: Parameters<typeof fila>[0] = {}) => fila({ imei: null, imeiReservado: '350000000000777', ...p })
  it('la celda reservada se pinta con el aviso del reservado', () => {
    expect(claseCelda(reservada({ nivel: 'OK', detalle: { sim: null, na: true, ms: false, dato: null, trabajos: [] } }))).toBe('na')
    expect(claseCelda(reservada({ nivel: 'MAL', motivo: 'COLOR' }))).toBe('mal')
    expect(claseCelda(reservada({ nivel: 'MAL', motivo: 'EN_OTRA_FILA' }))).toBe('rojo')
    expect(claseCelda(fila({ imei: null }))).toBe('vacia')
  })
  it('un reservado que no cuadra no cuenta en «no cuadran»', () => {
    expect(noCuadra(reservada({ nivel: 'MAL', motivo: 'COLOR' }))).toBe(false)
    expect(noCuadra(fila({ imei: '350000000000555', nivel: 'MAL', motivo: 'COLOR' }))).toBe(true)
  })
})
```

(Importar `claseCelda` y `noCuadra` de `./filas` si el fichero aún no lo hace.)

`PedidosPage.test.tsx`: sustituir el test `'una fila con IMEI puesto enseña el IMEI normal aunque traiga reserva; la reservada no enseña piezas de aviso y lo dice a los lectores'` por:

```tsx
  it('una fila con IMEI puesto enseña el IMEI normal aunque traiga reserva; la reservada enseña las piezas del aviso del reservado', async () => {
    server.use(http.get('*/api/pedidos/filas', () => HttpResponse.json({ filas: [
      fila({ idFila: 1, pedido: '402-0000000-0000021', imei: '350000000000555', imeiReservado: RES }),
      fila({ idFila: 2, pedido: '402-0000000-0000022', imeiReservado: RES, nivel: 'AVISO', motivo: 'EN_TALLER', caja: 'Caja 7',
        detalle: { sim: 'ESIM', na: true, ms: false, dato: null, trabajos: [{ categoria: 'REPARACION', tecnico: 'Técnico 1', desde: '2026-11-24T09:00:00', entregado: null }] } }),
    ], hayMas: false })))
    abrir()
    const normal = await screen.findByText('350000000000555')
    expect(normal).not.toHaveAttribute('data-reservado')
    const res = screen.getByText(RES).closest('button')!
    expect(res.querySelector('[data-reservado]')).toHaveClass('opacity-45')
    expect(res).toHaveTextContent(`Reservado: ${RES}`)
    expect(res).toHaveTextContent('eSIM')
    expect(res).toHaveTextContent('N/A')
    expect(res).toHaveTextContent(/reparándose/)
    expect(res.title.split('\n')[0]).toBe('Reservado: pica este IMEI para confirmarlo o pon otro')
    expect(res.title).toContain('grado n/a: NSYS no le da grado')
    expect(res.closest('td')).toHaveClass('bg-form-agotado-bg')
  })

  it('la reservada sin piezas de aviso enseña su caja', async () => {
    server.use(http.get('*/api/pedidos/filas', () => HttpResponse.json({ filas: [
      fila({ idFila: 2, pedido: '402-0000000-0000022', imeiReservado: RES, nivel: 'OK', caja: 'Caja 7' }),
    ], hayMas: false })))
    abrir()
    const res = (await screen.findByText(RES)).closest('button')!
    expect(res).toHaveTextContent('Caja 7')
    expect(res.title).toBe('Reservado: pica este IMEI para confirmarlo o pon otro\nCaja 7')
  })
```

(El primer test del bloque, `'la celda reservada enseña el IMEI tenue, sin texto de motivo, y su title lo explica'`, sigue valiendo: esa fila no trae aviso.)

`historial.test.ts`, junto al `expect(q('NO_DISPONIBLE'))...` (~L142):

```ts
    expect(q('NO_VENDIBLE')).toMatchObject({ etiqueta: 'Reserva quitada', tono: 'aviso', texto: `${A}: su grado no se vende (F, FD o RMA)` })
```

`PedidosAyuda.test.tsx`, junto a la línea 120:

```ts
    expect(within(ayuda).getByText(/las mismas ayudas que un IMEI picado/)).toBeInTheDocument()
```

- [ ] **Step 3: Ver que fallan**

Run: `npx vitest run src/modules/telefonos/pedidos/filas.test.ts src/modules/telefonos/pedidos/PedidosPage.test.tsx src/modules/telefonos/pedidos/historial.test.ts src/modules/telefonos/pedidos/PedidosAyuda.test.tsx`
Expected: FAIL en los nuevos.

- [ ] **Step 4: Implementación**

`filas.ts`:

```ts
/** Cómo se pinta la celda del IMEI: vacía; roja si es otro móvil o no se vende; naranja si no cuadra y lo arregla el taller; amarillo
 *  claro si es N/A (el único amarillo); si no, sin fondo. Desde la 1.1.0, una fila sin IMEI y con reserva se pinta con el aviso del
 *  reservado (el IMEI se ve tenue). */
export function claseCelda(f: FilaVista): 'vacia' | 'ok' | 'na' | 'mal' | 'rojo' {
  if (!f.imei && !f.imeiReservado) return 'vacia'
  if (esRoja(f)) return 'rojo'
  if (f.nivel === 'MAL') return 'mal'
  if (f.detalle?.na) return 'na'
  return 'ok'
}

/** Las filas cuyo IMEI picado no cuadra con el pedido (la celda roja o naranja), sin las impresas: esas ya salieron y solo informan.
 *  Un reservado que no cuadra no cuenta (1.1.0): «no cuadran» es de IMEIs puestos. */
export const noCuadra = (f: FilaVista): boolean => !!f.imei && f.nivel === 'MAL' && !esImpresa(f)
```

`CeldaImei.tsx`, `ContenidoImei`: quitar `!reservado` de las dos condiciones de las piezas y de la caja:

```tsx
    {!rojo && partes.length > 0 && (
```
```tsx
    {!rojo && partes.length === 0 && !validada && fila.caja && <span className="min-w-0 truncate font-sans text-[11px] text-azul-gris">{fila.caja}</span>}
```

En `CeldaImei`, el título en reposo pasa a tener una primera línea propia para el reservado:

```tsx
  // El título en reposo (IMEI o «Reservado: …», «validado», líneas del aviso, caja): el mismo en el botón y en la celda del Simulador.
  const titulo = (primera: string | null) => [primera, avisoValidado, ...lineas, partes.length === 0 && !avisoValidado ? fila.caja : null].filter(Boolean).join('\n')
```

Botón:

```tsx
      title={tituloRojo ?? titulo(reservado ? 'Reservado: pica este IMEI para confirmarlo o pon otro' : fila.imei ?? 'pulsa para poner el IMEI…')}
```

Simulador:

```tsx
          title={titulo(reservado ? 'Reservado: este es el IMEI que hay que poner en el Simulador' : fila.imei) || undefined}>
```

Histórico sin edición con reserva (L124-129): dejarlo como está (no pasa; spec «Casos límite»).

`historial.ts`, en el `switch (c.detalle)` de `RESERVA_QUITADA`, antes de `default`:

```ts
        case 'NO_VENDIBLE': return quitada(`${imei}: su grado no se vende (F, FD o RMA)`)
```

`AyudaPedidos.tsx` L102, el texto de la línea del IMEI tenue:

```
IMEI tenue: reservado. El ERP ya eligió un teléfono para esa fila sin IMEI. Lleva las mismas ayudas que un IMEI picado (n/a, quién lo tiene, SIM, caja), pero no cuenta en «no cuadran». Para confirmarlo, pica ese IMEI; si logística coge otro, pon el que cojan y el reservado vuelve a stock. Se quita sola si el pedido se cancela, el teléfono ya no está disponible o su grado pasa a F, FD o RMA.
```

- [ ] **Step 5: Ver que pasan, y todo Pedidos**

Run: `npx vitest run src/modules/telefonos/pedidos`
Expected: PASS (si algún test viejo esperaba que la reservada no enseñara caja o piezas, es el comportamiento cambiado por la spec: ajustarlo a lo nuevo, nunca relajar lo demás).

- [ ] **Step 6: Commit**

```bash
git -C gestion-reparaciones-web add api/openapi.json src/shared/api/schema.d.ts src/modules/telefonos/test/fabrica.ts src/modules/telefonos/pedidos/filas.ts src/modules/telefonos/pedidos/CeldaImei.tsx src/modules/telefonos/pedidos/historial.ts src/modules/telefonos/pedidos/AyudaPedidos.tsx src/modules/telefonos/pedidos/filas.test.ts src/modules/telefonos/pedidos/PedidosPage.test.tsx src/modules/telefonos/pedidos/historial.test.ts src/modules/telefonos/pedidos/PedidosAyuda.test.tsx
git -C gestion-reparaciones-web commit -m "feat(pedidos): el IMEI reservado lleva las mismas ayudas que el picado (n/a, tecnico, SIM, caja) sin contar en no cuadran"
```

---

### Task 5: Web · «Ver reservados» en Stock de teléfonos

**Files:**
- Modify: `gestion-reparaciones-web/src/modules/telefonos/stock/modelo.ts` (`ModeloLista` L19, `modelosLista` L147-162, `pestanasCapacidad` L164-173, `ordenarTabla` L200-206; nuevas `esReservado`, `seVe`, `textoReserva`, `tituloReserva`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/stock/estado.ts` (`verReservados`)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/stock/columnas.tsx` (Ubicación L90-100)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/stock/ListaModelos.tsx` (cabecera del modelo L39-43)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/stock/StockTelefonosPage.tsx`
- Test: `gestion-reparaciones-web/src/modules/telefonos/stock/modelo.test.ts`, `StockTelefonosPage.test.tsx`

**Interfaces:**
- Consumes: `MovilStock.reserva: { pedido: string | null; cliente: string | null; canal: string | null; desde: string } | null` (Task 3/4).
- Produces: `esReservado(m)`, `seVe(m, verNoCuenta, verReservados)`, `textoReserva(r)`, `tituloReserva(r, deNsys)`; `ModeloLista.reservados: number`; `modelosLista(moviles, verNoCuenta, verReservados = false)`; `pestanasCapacidad(todos, verNoCuenta, verReservados = false)`.

- [ ] **Step 1: Tests que fallan (modelo.test.ts)**

```ts
describe('1.1.0: reservados', () => {
  const RES = { pedido: '10482', cliente: 'Cliente Uno', canal: 'PARTICULARES', desde: '2026-12-02T09:14:00' }
  const reservado = (p = {}) => visto({ imeiSn: '350000000000045', estado: 'DE_PEDIDO', reserva: RES, ...p })
  it('un reservado que no cuenta solo se ve con «Ver reservados»; uno que cuenta, siempre', () => {
    expect(seVe(reservado(), true, false)).toBe(false)
    expect(seVe(reservado(), false, true)).toBe(true)
    expect(seVe(reservado({ estado: 'STOCK' }), false, false)).toBe(true)
    expect(seVe(visto({ estado: 'DE_PEDIDO' }), true, false)).toBe(true)
  })
  it('la lista no cuenta los reservados en el total y dice cuántos hay solo con el interruptor', () => {
    const moviles = [visto({ imeiSn: '350000000000001' }), reservado()]
    expect(modelosLista(moviles, false, true)[0]).toMatchObject({ total: 1, reservados: 1 })
    expect(modelosLista(moviles, false, false)[0]).toMatchObject({ total: 1, reservados: 0 })
  })
  it('el texto de la etiqueta: cliente y pedido; Amazon sin nombre y con el final del pedido; web sin cliente', () => {
    expect(textoReserva(RES)).toBe('RESERVADO · Cliente Uno · 10482')
    expect(textoReserva({ ...RES, cliente: null, canal: 'AMAZON', pedido: '402-1111111-2222222' })).toBe('RESERVADO · Amazon · …2222222')
    expect(textoReserva({ ...RES, cliente: null, canal: 'AMAZON', pedido: null })).toBe('RESERVADO · Amazon')
    expect(textoReserva({ ...RES, cliente: null })).toBe('RESERVADO · Web · 10482')
  })
  it('el title explica la reserva', () => {
    expect(tituloReserva(RES, true)).toBe('Reservado para el pedido 10482 de Cliente Uno (Particulares)\nDesde el 02/12 09:14\nEn NSYS ya sale vendido (el bot), pero aún no se ha picado.\nSi logística pica otro móvil, este vuelve a stock solo.')
    expect(tituloReserva(RES, false)).not.toContain('En NSYS')
  })
  it('en la tabla van primero lo que cuenta, luego los reservados y al final lo que no cuenta', () => {
    const orden = ordenarTabla([visto({ imeiSn: 'NC', estado: 'NO_CUENTA' }), reservado({ imeiSn: 'R' }), visto({ imeiSn: 'S' })])
    expect(orden.map((m) => m.imeiSn)).toEqual(['S', 'R', 'NC'])
  })
})
```

(Importar `seVe`, `textoReserva`, `tituloReserva`, `modelosLista`, `ordenarTabla` de `./modelo` y `visto` de `../test/fabrica`.)

- [ ] **Step 2: Tests que fallan (StockTelefonosPage.test.tsx)**

Añadir a `STOCK` (fuera del total de 4 en stock; es iPhone 13 128GB):

```ts
  movil({ imeiSn: '350000000000008', color: 'Azul', grado: 'n/a', ubicacion: 'Caja 7', estado: 'DE_PEDIDO', sku: 'i13128AzulNA', dias: 11,
    reserva: { pedido: '10482', cliente: 'Cliente Uno', canal: 'PARTICULARES', desde: '2026-10-16T09:14:00' } }),
```

y actualizar el comentario de cabecera de `STOCK` («… y 008 reservado (de pedido por el bot)»). Tests nuevos:

```tsx
describe('1.1.0: Ver reservados', () => {
  const verReservados = () => screen.getByRole('switch', { name: /Ver reservados/ })
  it('apagado no enseña el reservado, tampoco con «lo que no cuenta»; encendido lo enseña con su etiqueta y sin cambiar los totales', async () => {
    const user = userEvent.setup()
    abrir()
    await primeraFila()
    expect(screen.queryByText('350000000000008')).not.toBeInTheDocument()
    await user.click(interruptor())
    expect(screen.queryByText('350000000000008')).not.toBeInTheDocument()
    expect(verReservados()).toHaveTextContent('(1)')
    await user.click(verReservados())
    const fila = (await screen.findByText('350000000000008')).closest('tr')!
    expect(fila).toHaveTextContent('RESERVADO · Cliente Uno · 10482')
    expect(fila).not.toHaveTextContent('NO CUENTA')
    expect(screen.getByText('4 móviles en stock')).toBeInTheDocument()
  })
  it('la píldora «1 reservados» enciende el interruptor', async () => {
    const user = userEvent.setup()
    abrir()
    await user.click(await screen.findByRole('button', { name: '1 reservados' }))
    expect(verReservados()).toHaveAttribute('aria-checked', 'true')
    expect(await screen.findByText('350000000000008')).toBeInTheDocument()
  })
})
```

Revisar los tests existentes que cuentan filas con «lo que no cuenta» encendido (L114, L557, L679): el 008 no sale con ese interruptor, así que no cambian; si alguno cuenta móviles del modelo sin interruptores, tampoco (no cuenta).

- [ ] **Step 3: Ver que fallan**

Run: `npx vitest run src/modules/telefonos/stock/modelo.test.ts src/modules/telefonos/stock/StockTelefonosPage.test.tsx`
Expected: FAIL (funciones y switch inexistentes).

- [ ] **Step 4: Implementación en modelo.ts**

```ts
export type ModeloLista = { clave: string; total: number; reservados: number; capacidades: Capacidad[]; reparto: Reparto; moviles: Movil[] }

export type Reserva = NonNullable<MovilStock['reserva']>

/** Reservado para un pedido de Pedidos (1.1.0): ayuda visual, no cambia si cuenta como stock. */
export const esReservado = (m: MovilStock): boolean => m.reserva != null

/** Se enseña: lo que cuenta, siempre; un reservado que no cuenta, con «Ver reservados»; el resto de lo que no cuenta, con «Ver
 *  también lo que no cuenta como stock». */
export const seVe = (m: MovilStock, verNoCuenta: boolean, verReservados: boolean): boolean =>
  cuentaComoStock(m) || (esReservado(m) ? verReservados : verNoCuenta)

const NOMBRE_CANAL: Record<string, string> = { AMAZON: 'Amazon', AMAZON_STOCKROOM: 'Amazon Stockroom', DISTRIBUIDORES: 'Distribuidores', PARTICULARES: 'Particulares', BACKIPHONE: 'BackiPhone', SIMULADOR: 'Simulador' }
const esAmazon = (r: Reserva) => r.canal === 'AMAZON' || r.canal === 'AMAZON_STOCKROOM'

/** «RESERVADO · Cliente · 10482»; Amazon: «RESERVADO · Amazon · …2222222» (sin asociar, sin pedido); web sin cliente: «Web». */
export function textoReserva(r: Reserva): string {
  const quien = esAmazon(r) ? 'Amazon' : r.cliente ?? 'Web'
  const pedido = r.pedido ? (esAmazon(r) ? `…${r.pedido.slice(-7)}` : r.pedido) : null
  return ['RESERVADO', quien, pedido].filter(Boolean).join(' · ')
}

/** El title de la etiqueta. `deNsys`: el móvil ya sale «de pedido» en NSYS (lo descontó el bot). */
export function tituloReserva(r: Reserva, deNsys: boolean): string {
  const canal = r.canal ? NOMBRE_CANAL[r.canal] ?? r.canal : null
  const quien = esAmazon(r) ? canal ?? 'Amazon' : `${r.cliente ?? 'Web'}${canal ? ` (${canal})` : ''}`
  return [
    `Reservado para el pedido ${r.pedido ?? 'aún sin asociar'} de ${quien}`,
    `Desde el ${r.desde.slice(8, 10)}/${r.desde.slice(5, 7)} ${r.desde.slice(11, 16)}`,
    deNsys ? 'En NSYS ya sale vendido (el bot), pero aún no se ha picado.' : null,
    'Si logística pica otro móvil, este vuelve a stock solo.',
  ].filter(Boolean).join('\n')
}
```

`modelosLista`:

```ts
export function modelosLista(moviles: Movil[], verNoCuenta: boolean, verReservados = false): ModeloLista[] {
  const mapa = new Map<string, Movil[]>()
  for (const m of moviles) {
    if (!seVe(m, verNoCuenta, verReservados)) continue
    const clave = modeloDe(m)
    const lista = mapa.get(clave)
    if (lista) lista.push(m)
    else mapa.set(clave, [m])
  }
  return [...mapa.entries()]
    .map(([clave, lista]) => ({
      clave, total: lista.filter(cuentaComoStock).length,
      reservados: verReservados ? lista.filter((m) => esReservado(m) && !cuentaComoStock(m)).length : 0,
      capacidades: capacidades(lista), reparto: reparto(lista), moviles: lista,
    }))
    .sort((a, b) => compararModelos(a.moviles[0], b.moviles[0]))
}
```

`pestanasCapacidad`:

```ts
export function pestanasCapacidad(todos: Movil[], verNoCuenta: boolean, verReservados = false): Pestana[] {
  const stock = todos.filter(cuentaComoStock).length
  const conAlgo = (c: string | null) => todos.some((m) => (c === null || capacidadDe(m) === c) && seVe(m, verNoCuenta, verReservados))
  return [
    { capacidad: null, stock, activa: stock > 0 || conAlgo(null) },
    ...capacidades(todos).map((c) => ({ capacidad: c.capacidad, stock: c.stock, activa: c.stock > 0 || verNoCuenta || conAlgo(c.capacidad) })),
  ]
}
```

`ordenarTabla`:

```ts
export function ordenarTabla(moviles: Movil[]): Movil[] {
  const aviso = (m: Movil) => (m.quien.descuadre ? 0 : m.quien.enCaja ? 1 : 2)
  const dias = (m: Movil) => m.dias ?? Number.MAX_SAFE_INTEGER
  // 1.1.0: lo que cuenta, luego los reservados que no cuentan y al final el resto de lo que no cuenta.
  const grupo = (m: Movil) => (cuentaComoStock(m) ? 0 : esReservado(m) ? 1 : 2)
  return [...moviles].sort((a, b) => grupo(a) - grupo(b) || aviso(a) - aviso(b) || dias(a) - dias(b))
}
```

Actualizar los javadocs de las tres funciones con «(1.1.0: los reservados con «Ver reservados»)».

- [ ] **Step 5: Implementación en estado.ts, columnas.tsx, ListaModelos.tsx y la página**

`estado.ts`: en `EstadoStock`, detrás de `verNoCuenta: boolean`:

```ts
  /** 1.1.0: el interruptor «Ver reservados» (ayuda visual: no cambia lo que cuenta). */
  verReservados: boolean
```

y `verReservados: false` en el valor inicial.

`columnas.tsx`, celda de Ubicación:

```tsx
      cell: ({ row }) => {
        const m = row.original
        return (
          <span className="whitespace-normal">
            <span className={cn(CLASES_PILDORA, clasesUbicacion(m.ubicacion))}>{m.ubicacion ?? '—'}</span>
            {m.reserva ? (
              <span data-reserva title={tituloReserva(m.reserva, m.estado === 'DE_PEDIDO')}
                className="ml-1 inline-block max-w-[290px] truncate rounded-md border border-[#90CAF9] bg-[#E3F2FD] px-1.5 align-[1px] text-[10.5px] font-bold text-[#1565C0]">
                {textoReserva(m.reserva)}
              </span>
            ) : (m.estado === 'NO_CUENTA' || m.estado === 'DE_PEDIDO') && (
              <span className={cn(MARCA, 'border-pill-borde text-azul-gris')}>{`NO CUENTA · ${textoEstadoMovil(m.estado)}`}</span>
            )}
          </span>
        )
      },
```

(Importar `textoReserva` y `tituloReserva` de `./modelo`.)

`ListaModelos.tsx`, dentro del botón de la cabecera del modelo, entre el nombre y el total:

```tsx
                {g.reservados > 0 && (
                  <span title={`${g.reservados} ${g.reservados === 1 ? 'reservado' : 'reservados'} para pedidos (no cuentan)`}
                    className="ml-1.5 rounded-md bg-[#E3F2FD] px-1 text-[10.5px] font-bold text-[#1565C0]">+{g.reservados} res.</span>
                )}
```

`StockTelefonosPage.tsx`:
- Leer `verReservados` del store junto a `verNoCuenta`.
- `const lista = useMemo(() => modelosLista(moviles, verNoCuenta, verReservados), [moviles, verNoCuenta, verReservados])`
- `const pestanas = pestanasCapacidad(todos, verNoCuenta, verReservados)`
- `const nReservados = moviles.filter((m) => esReservado(m) && !cuentaComoStock(m)).length` (importar `esReservado`).
- Detrás de la píldora de «en stock»:

```tsx
        {nReservados > 0 && (
          <button type="button" onClick={() => setEstado((e) => ({ ...e, verReservados: true }))}
            title="Ver los móviles reservados para un pedido (no cuentan en el stock)"
            className="cursor-pointer rounded-xl border border-[#90CAF9] bg-[#E3F2FD] px-2.5 py-[2px] text-[12px] font-bold text-[#1565C0] hover:underline">
            {`${nReservados} reservados`}
          </button>
        )}
```

- Detrás del interruptor de «lo que no cuenta», el nuevo (mismo marcado, azul):

```tsx
        <button type="button" role="switch" aria-checked={verReservados} onClick={() => setEstado((e) => ({ ...e, verReservados: !e.verReservados }))}
          className="flex cursor-pointer items-center gap-2 text-[12px] font-bold text-azul-medio">
          <span className={cn('relative h-[18px] w-[34px] rounded-full transition-colors', verReservados ? 'bg-[#1565C0]' : 'bg-pill-borde')}>
            <span className={cn('absolute top-[2px] h-[14px] w-[14px] rounded-full bg-superficie transition-[left]', verReservados ? 'left-[18px]' : 'left-[2px]')} />
          </span>
          Ver reservados <span className="font-semibold text-[#1565C0]">({nReservados})</span>
        </button>
```

- `filaClase`: `(m) => cn('border-l-4', esReservado(m) ? 'border-l-[#1565C0] bg-[#f7fbff]' : 'border-l-transparent', !cuentaComoStock(m) && !esReservado(m) && 'text-texto-suave')`
- `PIE`: añadir al final « Los reservados salen de Pedidos: el ERP los apartó para un pedido sin IMEI; si logística pica otro, el reservado vuelve a stock solo.»

- [ ] **Step 6: Ver que pasan, y todo el módulo con tipos y lint**

Run: `npx vitest run src/modules/telefonos && npm run typecheck && npm run lint`
Expected: PASS y sin errores.

- [ ] **Step 7: Commit**

```bash
git -C gestion-reparaciones-web add src/modules/telefonos/stock/modelo.ts src/modules/telefonos/stock/estado.ts src/modules/telefonos/stock/columnas.tsx src/modules/telefonos/stock/ListaModelos.tsx src/modules/telefonos/stock/StockTelefonosPage.tsx src/modules/telefonos/stock/modelo.test.ts src/modules/telefonos/stock/StockTelefonosPage.test.tsx
git -C gestion-reparaciones-web commit -m "feat(stock-telefonos): Ver reservados con el cliente y el pedido; no cuentan como stock"
```

---

### Task 6: Versión 1.1.0, CHANGELOG, documentación del módulo y comprobación completa

**Files:**
- Modify: `gestion-reparaciones-web/package.json`, `gestion-reparaciones-web/package-lock.json` (versión), `gestion-reparaciones-web/CHANGELOG.md`
- Modify: `docs/modulos/pedidos.md` (repo raíz): reservas (aviso del reservado, `NO_VENDIBLE` y devolución del bot) y la ayuda «Ver reservados» del stock, con el diagrama Mermaid de la reserva al día si lo hay.
- Modify: `docs/superpowers/plans/2026-12-02-reservados-ayudas.md` (marcar casillas)

- [ ] **Step 1: Versión**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && npm version 1.1.0 --no-git-tag-version
```
Expected: `v1.1.0`.

- [ ] **Step 2: CHANGELOG** (arriba, detrás de la cabecera)

```markdown
## [1.1.0] - 2026-12-02 — Reservados: las mismas ayudas que un IMEI picado y «Ver reservados» en Stock

- Pedidos: la celda de una fila reservada enseña lo mismo que con un IMEI picado (fondo, N/A, quién lo tiene, SIM, caja y su
  explicación al pasar el ratón), con el IMEI tenue. No cuenta en «no cuadran» ni se puede validar el SKU.
- Stock de teléfonos: interruptor «Ver reservados» y píldora «N reservados». Cada reservado sale con «RESERVADO · cliente · pedido»
  (Amazon: «Amazon» y el pedido si está asociado). Es solo una ayuda: los reservados no cuentan como stock.
- Servidor 1.1.0: un reservado al que el taller le pone grado F, FD o RMA suelta su reserva también cuando el bot ya lo pasó a
  «Pedidos realizados» (motivo NO_VENDIBLE); el bot lo devuelve a su caja y el pedido se reserva con otro teléfono.
```

- [ ] **Step 3: Doc del módulo**

Leer `docs/modulos/pedidos.md`, localizar la sección de la reserva de IMEI y añadir (sin datos de la empresa): el aviso del reservado; el motivo `NO_VENDIBLE` en la tabla/lista de motivos de «Reserva quitada», con «el bot lo devuelve»; y un párrafo «Stock de teléfonos: Ver reservados». Si la sección tiene un diagrama Mermaid de motivos de soltar, añadir la rama `grado F/FD/RMA → NO_VENDIBLE → devolución del bot`.

- [ ] **Step 4: Comprobación completa**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && mvn -q test
cd ../gestion-reparaciones-web && npm run check
```
Expected: BUILD SUCCESS; lint, typecheck y todos los tests de Vitest en verde. Si algo falla, arreglarlo (no saltarlo) y repetir.

- [ ] **Step 5: Commits**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones
git -C gestion-reparaciones-web add package.json package-lock.json CHANGELOG.md
git -C gestion-reparaciones-web commit -m "chore: version 1.1.0 (reservados con ayudas y Ver reservados en Stock)"
git add docs/modulos/pedidos.md docs/superpowers/plans/2026-12-02-reservados-ayudas.md
git commit -m "docs(pedidos): reservados con ayudas, Ver reservados y NO_VENDIBLE (1.1.0)"
```

- [ ] **Step 6: Parar y avisar al usuario**

No hacer merge, push ni tags. Resumir al usuario lo hecho y lo que queda: merge `--no-ff` a `main` en los tres repos (con `fetch` antes), gitlinks en el raíz, tag `v1.1.0`, despliegue a preprod con E2E sintético (fila web reservada con un n/a → celda amarilla con «N/A»; «Ver reservados» con el cliente) y después producción.
