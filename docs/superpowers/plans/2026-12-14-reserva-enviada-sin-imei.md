# Un pedido que sale sin IMEI espera al IMEI picado (1.5.3) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Una fila enviada sin IMEI ya no suelta su reserva al momento. Espera hasta 2 días laborables a que el libro de ventas o una persona piquen el IMEI: si es el reservado, queda confirmada; si es otro, sustituida y el bot devuelve el reservado. Si en ese tiempo nadie pica nada, se suelta como `SIN_PICAR` y el bot también lo devuelve. Además, `ENVIADA_SIN_IMEI` sale del veto de 30 días, y un paso SQL del guion de producción limpia lo acumulado.

**Architecture:** Servidor Spring (`gestion-reparaciones-servidor`) y web React/TS (`gestion-reparaciones-web`), repos anidados en el repo raíz.
- **Servidor:**
  - `Reservas.motivoParaSoltar` recibe si la fila enviada está dentro del tope y, dentro, solo la suelta por `PUESTO_EN_OTRA`.
  - `Reservas.pasada` calcula el tope con `CalendarioLaboral` (inyectado).
  - `BotDAO` cuenta `SIN_PICAR` como salida de reserva.
  - `FilasDAO.SQL_RESERVAS_QUE_SALIERON` deja fuera `ENVIADA_SIN_IMEI`.
- **Web:** el texto del historial para `SIN_PICAR`, una frase de la ayuda, el CHANGELOG y el número 1.5.3.
- **Limpieza:** SQL en el guion de producción (no es código).

**Tech Stack:** Java 17 + Maven (Bash), Spring Boot 3.3, JUnit 5 + Mockito; Vitest + npm (PowerShell).

**Spec:** [docs/superpowers/specs/2026-12-14-reserva-enviada-sin-imei-design.md](../specs/2026-12-14-reserva-enviada-sin-imei-design.md)

## Revisión del 14/12 (aplicada después de las Task 1-5)

Una revisión independiente pidió siete cambios, ya hechos:
- **Servidor** (commit `b45d04f`):
  - el tope cuenta desde `max(ENVIO_FECHA, CERRADA_EN)` (`Reservas.baseDelPicado`);
  - si la base cae en un día no laborable, desde el siguiente laborable a las 00:00;
  - con `FALTA_ENVIAR_EN` no hay tope;
  - «Cancelar móvil» con `IMPRESA_EN` en una fila enviada sigue siendo `CON_ETIQUETA`.
- **Guiones** (`Apuntes`, privados):
  - P3 trabaja con una lista blanca y vuelve a comprobar cada caso antes de apuntarlo;
  - P3 y P5 hacen la copia al empezar;
  - la limpieza es idempotente entre A y B;
  - `volver_a` sale de `Bot_movimiento.ORIGEN_NSYS`;
  - el `EXISTS` de «Pedidos realizados» mira el lote más reciente;
  - preprod tiene un caso 6 con «falta por enviar».

Los pasos de abajo describen el estado anterior a la revisión. Donde no coincidan, vale la spec.

## Global Constraints

- **Ámbito:** solo una fila **cerrada con envío** (`cerradaEn != null && envioFecha != null`), **sin IMEI** y **con reserva**. Dentro del tope: `PUESTO_EN_OTRA` si su reservado está puesto en otra fila; si no, no se suelta (motivo `null`). Pasado el tope: `SIN_PICAR`. El resto de motivos no se miran para esa fila.
- **Tope:** `CalendarioLaboral.sumarLaborables(envioFecha.toLocalDate(), 2, festivos).atTime(envioFecha.toLocalTime())`. Se suelta cuando `!ahora.isBefore(tope)`.
- **Nombres:** motivo nuevo `Reservas.SIN_PICAR = "SIN_PICAR"`; constante `Reservas.DIAS_ESPERA_PICADO = 2`; helper `static LocalDateTime Reservas.limiteDelPicado(LocalDateTime envio, Set<LocalDate> festivos)`.
- **`ENVIADA_SIN_IMEI`** deja de apuntarse. La constante, el texto del historial web y su lugar entre las «no salidas» del bot se quedan por los apuntes antiguos.
- **`SIN_PICAR`** es salida de reserva: en `BotDAO.MOTIVOS_RESERVA_SALIDA` y en `BotDAO.ES_SALIDA`. No entra en `FilasDAO.SQL_RESERVAS_QUE_SALIERON`, que queda con `CON_ETIQUETA` y `EN_PEDIDOS_REALIZADOS`.
- **No cambian:** el Simulador (línea cerrada sin IMEI = `CANCELADA`), el bot, el libro de ventas, `/api/pedidos/vendidos`.
- **Versión 1.5.3**, reservada en `C:/Users/dev/Documents/Apuntes/versiones.md`. La web sube `package.json` a `1.5.3`.
- **Ramas y worktrees:** `dev_enviada_sin_imei` en servidor y web, en worktrees nuevos desde `origin/main`: `C:/Users/dev/Documents/wt/servidor-enviada-sin-imei` y `C:/Users/dev/Documents/wt/web-enviada-sin-imei`. La raíz usa el worktree ya creado `C:/Users/dev/Documents/wt/docs-enviada-sin-imei` (rama `docs_enviada_sin_imei`). **No tocar** el checkout principal `C:/Users/dev/Documents/ProgramaReparaciones` ni ramas de otras sesiones.
- **Git:** commits **sin** `Co-Authored-By`; `git add` con rutas concretas. Nada de merge, push, tags, preprod ni producción sin confirmación de Imad.
- **Herramientas:** Maven desde **Bash**. npm desde **PowerShell con `C:` mayúscula**.
- **Datos:** de tests inventados (los repos son públicos). Los IMEI, pedidos y nombres reales van solo en `Apuntes`.

---

### Task 0: Worktrees y línea base

- [ ] **Step 1: Crear los worktrees** (Bash):

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor && git fetch -q && git worktree add -b dev_enviada_sin_imei ../../wt/servidor-enviada-sin-imei origin/main && git -C ../../wt/servidor-enviada-sin-imei branch --unset-upstream
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web && git fetch -q && git worktree add -b dev_enviada_sin_imei ../../wt/web-enviada-sin-imei origin/main && git -C ../../wt/web-enviada-sin-imei branch --unset-upstream
```

Expected: `Preparing worktree (new branch 'dev_enviada_sin_imei')` dos veces.

- [ ] **Step 2: Línea base del servidor** (Bash): `cd /c/Users/dev/Documents/wt/servidor-enviada-sin-imei && mvn -q test`
Expected: `BUILD SUCCESS`. Si algo falla, parar y avisar.

- [ ] **Step 3: Línea base de la web** (PowerShell): `Set-Location "C:\Users\dev\Documents\wt\web-enviada-sin-imei"; npm ci; npx vitest run src/modules/telefonos/pedidos`
Expected: todos los tests en verde.

---

### Task 1: Servidor · la reserva de una fila enviada sin IMEI espera al picado

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/Reservas.java`: javadoc de la clase (líneas 26-34); constantes (~48-69); campos y constructores (~77-95); bucle del paso 2 de `pasada` (~137-152); `motivoParaSoltar` (~201-242); helpers al final.
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/CambioImei.java`: javadoc de los motivos (líneas 18-19 y 42-43).
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java`

**Interfaces:**
- Produces:
  - `public static final String Reservas.SIN_PICAR = "SIN_PICAR"`;
  - `static final int Reservas.DIAS_ESPERA_PICADO = 2`;
  - `static LocalDateTime Reservas.limiteDelPicado(LocalDateTime envio, Set<LocalDate> festivos)`;
  - `static String Reservas.motivoParaSoltar(FilaPedido, MovilNsys, Function<MovilNsys, LoQueVale.Valor>, boolean puesto, boolean alBot, boolean simuladorAlBot, Boolean pideId, boolean esperaPicado)`. Las sobrecargas de 5, 6 y 7 argumentos pasan `esperaPicado = false`.
  - Constructor `@Autowired public Reservas(FilasDAO, NsysDAO, TallerNsys, @Value("${pedidos.simulador.activo:false}") boolean simuladorActivo, CalendarioLaboral calendario)`. Los de 3 y 4 argumentos (pruebas) pasan `calendario = null`, que se lee como «sin festivos».

- [ ] **Step 1: Tests que fallan.** En `ReservasTest`:

1. Añadir `import java.util.Set;` junto a los demás `java.util`.
2. **Borrar** `cerradaConEnvioYSinImeiSeSueltaComoEnviadaSinImei` (~línea 276) y `elEnviadoSinImeiSoltadoNoSeReservaAOtraFilaEnLaMismaPasada` (~línea 443). Describen la regla vieja y los sustituyen los tests de abajo.
3. Añadir antes del último `}` de la clase:

```java
    // ---------------------------------------------------------------- 1.5.3: una fila enviada sin IMEI espera al picado

    private static final LocalDateTime HACE_UNA_HORA = AHORA.minusHours(1);
    /** Viernes 20/11 09:00: el tope (2 dias laborables) es el martes 24/11 09:00, ya pasado a las 10:00 de AHORA. */
    private static final LocalDateTime VIERNES = LocalDateTime.of(2026, 11, 20, 9, 0);

    private static FilaPedido enviada(int id, LocalDateTime envio, String marca, String reservado) {
        return fila(id, null, marca, envio, envio, reservado, null);
    }

    @Test void enviadaSinImeiDentroDelTopeNoSeSueltaYSuMovilNoSeDaAOtraFila() {
        filas(enviada(1, HACE_UNA_HORA, null, IMEI_1), esperando(2));
        reservados(enStock(IMEI_1));
        stock(enStock(IMEI_1));
        assertEquals(new Reservas.Resumen(0, 0, 1), reservas.pasada(AHORA));
        verify(dao, never()).soltarReserva(anyInt(), any(), any(), any());
        verify(dao, never()).reservar(anyInt(), anyString(), anyString(), any());
    }

    @Test void enviadaSinImeiPasadoElTopeSeSueltaComoSinPicarYElMovilQuedaLibre() {
        filas(enviada(1, VIERNES, null, IMEI_1), esperando(2));
        reservados(enStock(IMEI_1));
        stock(enStock(IMEI_1));
        assertEquals(new Reservas.Resumen(1, 1, 0), reservas.pasada(AHORA));
        verify(dao).soltarReserva(1, IMEI_1, Reservas.SIN_PICAR, AHORA);
        verify(dao).reservar(eq(2), eq(IMEI_1), anyString(), eq(AHORA));
        assertEquals("SIN_PICAR", Reservas.SIN_PICAR);
    }

    @Test void elTopeCuentaLosFestivosDelCalendario() {
        CalendarioLaboral calendario = mock(CalendarioLaboral.class);
        when(calendario.festivos()).thenReturn(Set.of(LocalDate.of(2026, 11, 23))); // lunes festivo: el tope pasa al miercoles 25/11
        Reservas conFestivo = new Reservas(dao, nsys, taller, true, calendario);
        filas(enviada(1, VIERNES, null, IMEI_1));
        reservados(enStock(IMEI_1));
        stock();
        conFestivo.pasada(AHORA);
        verify(dao, never()).soltarReserva(anyInt(), any(), any(), any());
    }

    @Test void limiteDelPicadoSonDosDiasLaborablesDespuesALaMismaHora() {
        assertEquals(LocalDateTime.of(2026, 11, 26, 15, 25), Reservas.limiteDelPicado(LocalDateTime.of(2026, 11, 24, 15, 25), Set.of()));
        assertEquals(LocalDateTime.of(2026, 11, 24, 15, 25), Reservas.limiteDelPicado(LocalDateTime.of(2026, 11, 20, 15, 25), Set.of()),
                "del viernes al martes");
        assertEquals(LocalDateTime.of(2026, 11, 24, 15, 25), Reservas.limiteDelPicado(LocalDateTime.of(2026, 11, 21, 15, 25), Set.of()),
                "un sabado cuenta desde el lunes");
        assertEquals(LocalDateTime.of(2026, 11, 25, 15, 25),
                Reservas.limiteDelPicado(LocalDateTime.of(2026, 11, 20, 15, 25), Set.of(LocalDate.of(2026, 11, 23))), "con el lunes festivo");
    }

    @Test void enviadaSinImeiConSuReservadoPicadoEnOtraFilaSeSueltaComoPuestoEnOtra() {
        filas(enviada(1, HACE_UNA_HORA, null, IMEI_1));
        reservados(enStock(IMEI_1));
        when(dao.shippyProConImeiDesde(any())).thenReturn(List.of(fila(2, IMEI_1, null, null, null, null, null)));
        stock();
        reservas.pasada(AHORA);
        verify(dao).soltarReserva(1, IMEI_1, Reservas.PUESTO_EN_OTRA, AHORA);
    }

    @Test void mientrasEsperaNiUnaMarcaNiUnMovilVendidoSueltanLaReserva() {
        filas(enviada(1, HACE_UNA_HORA, "EN_REVISION", IMEI_1), enviada(2, HACE_UNA_HORA, null, IMEI_2));
        reservados(enStock(IMEI_1), movil(IMEI_2, LISTOS, EstadoMovil.VENDIDO));
        stock();
        reservas.pasada(AHORA);
        verify(dao, never()).soltarReserva(anyInt(), any(), any(), any());
    }

    @Test void motivoParaSoltarDeUnaEnviadaSinImei() {
        Function<MovilNsys, LoQueVale.Valor> vale = m -> new LoQueVale.Valor(m.color(), m.grade(), m.sku(), null, null, null, false);
        FilaPedido f = enviada(1, HACE_UNA_HORA, null, IMEI_1);
        assertNull(Reservas.motivoParaSoltar(f, enStock(IMEI_1), vale, false, true, false, null, true));
        assertEquals(Reservas.PUESTO_EN_OTRA, Reservas.motivoParaSoltar(f, enStock(IMEI_1), vale, true, true, false, null, true));
        assertEquals(Reservas.SIN_PICAR, Reservas.motivoParaSoltar(f, enStock(IMEI_1), vale, false, true, false, null, false));
        assertEquals(Reservas.SIN_PICAR, Reservas.motivoParaSoltar(f, enStock(IMEI_1), vale, false, true),
                "las sobrecargas cortas dan el tope por pasado");
        assertEquals(Reservas.YA_NO_ESTA, Reservas.motivoParaSoltar(fila(3, null, null, AHORA, null, IMEI_1, null), enStock(IMEI_1), vale,
                false, true, false, null, true), "cerrada sin envio: como siempre");
    }
```

(`CalendarioLaboral` está en el mismo paquete que el test. `mock`, `when`, `verify`, `never`, `assertNull` y los matchers llegan por los `import static` que ya tiene el fichero.)

- [ ] **Step 2: Ver que fallan** (Bash): `cd /c/Users/dev/Documents/wt/servidor-enviada-sin-imei && mvn -q test -Dtest=ReservasTest`
Expected: error de compilación: `cannot find symbol` para `SIN_PICAR`, `limiteDelPicado`, el constructor de 5 argumentos y `motivoParaSoltar` de 8.

- [ ] **Step 3: Implementar en `Reservas`.**

**3a. Javadoc de la clase.** Sustituir el trozo

```java
 *  {@link #MARCADA}, {@link #YA_NO_ESTA}, {@link #CON_ETIQUETA}, {@link #ENVIADA_SIN_IMEI} (la fila se envio sin IMEI: logistica
 *  seguramente mando ese movil sin teclearlo, asi que las devoluciones NO deben devolverlo a stock), {@link #NO_ENCONTRADO},
```

por

```java
 *  {@link #MARCADA}, {@link #YA_NO_ESTA}, {@link #CON_ETIQUETA}, {@link #SIN_PICAR} (1.5.3: la fila salio con envio y en 2 dias
 *  laborables nadie pico su IMEI; mientras tanto la reserva espera, porque lo que sale es lo que se pica), {@link #NO_ENCONTRADO},
```

y, en la misma javadoc, `devuelven CANCELADA y MARCADA (y RESERVA_SUSTITUIDA y NO_VENDIBLE` por `devuelven CANCELADA, MARCADA y SIN_PICAR (y RESERVA_SUSTITUIDA y NO_VENDIBLE`.

**3b. Constantes.** Sustituir la javadoc de `ENVIADA_SIN_IMEI`:

```java
    /** La fila se cerro con envio y sin IMEI: seguramente salio el movil reservado sin teclearlo; no se devuelve a stock. */
```

por

```java
    /** Hasta la 1.5.2: la fila se cerro con envio y sin IMEI y se soltaba la reserva al momento, dando por hecho que salio el
     *  reservado. Desde la 1.5.3 ya no se apunta (la reserva espera al picado, ver {@link #SIN_PICAR}); se queda por los apuntes antiguos. */
```

Detrás de `public static final String PUESTO_EN_OTRA = "PUESTO_EN_OTRA";` añadir:

```java
    /** 1.5.3: la fila salio con envio y en {@link #DIAS_ESPERA_PICADO} dias laborables nadie pico su IMEI (ni a mano ni el libro de
     *  ventas). Lo que sale es lo que se pica, asi que el reservado no salio. Para el bot es una salida de reserva: lo devuelve a su caja. */
    public static final String SIN_PICAR = "SIN_PICAR";
    /** 1.5.3: dias laborables que una fila enviada sin IMEI espera a que se pique antes de soltar su reserva. */
    static final int DIAS_ESPERA_PICADO = 2;
```

**3c. Campo y constructores.** Sustituir

```java
    private final boolean simuladorActivo;

    /** Para las pruebas: con la lectura del Simulador encendida. */
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller) {
        this(dao, nsysDao, taller, true);
    }

    @Autowired
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller,
                    @Value("${pedidos.simulador.activo:false}") boolean simuladorActivo) {
        this.dao = dao;
        this.nsysDao = nsysDao;
        this.taller = taller;
        this.simuladorActivo = simuladorActivo;
    }
```

por

```java
    private final boolean simuladorActivo;
    /** Los festivos para el tope de las filas enviadas sin IMEI (1.5.3); null en las pruebas: sin festivos. */
    private final CalendarioLaboral calendario;

    /** Para las pruebas: con la lectura del Simulador encendida y sin festivos. */
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller) {
        this(dao, nsysDao, taller, true, null);
    }

    /** Para las pruebas: sin festivos. */
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller, boolean simuladorActivo) {
        this(dao, nsysDao, taller, simuladorActivo, null);
    }

    @Autowired
    public Reservas(FilasDAO dao, NsysDAO nsysDao, TallerNsys taller,
                    @Value("${pedidos.simulador.activo:false}") boolean simuladorActivo, CalendarioLaboral calendario) {
        this.dao = dao;
        this.nsysDao = nsysDao;
        this.taller = taller;
        this.simuladorActivo = simuladorActivo;
        this.calendario = calendario;
    }
```

**3d. Paso 2 de `pasada`.** Sustituir

```java
            for (FilaPedido f : conReserva) {
                String clave = NsysDAO.claveCruce(f.imeiReservado());
                Aceptacion ac = f.canal() == null ? null : aceptaReservadas.para(f.canal(), f.sku());
                String motivo = !simuladorActivo && delSimulador(f) ? SIMULADOR_APAGADO
                        : motivoParaSoltar(f, moviles.get(clave), vale, puestos.containsKey(clave), dao.reservadosAlBot(),
                        dao.simuladorAlBot(), ac == null ? null : ac.pideId());
```

por

```java
            Set<LocalDate> festivos = null; // se leen una sola vez, y solo si hay alguna fila enviada sin IMEI
            for (FilaPedido f : conReserva) {
                String clave = NsysDAO.claveCruce(f.imeiReservado());
                Aceptacion ac = f.canal() == null ? null : aceptaReservadas.para(f.canal(), f.sku());
                // 1.5.3: una fila enviada sin IMEI espera al picado hasta el tope.
                boolean esperaPicado = false;
                if (enviada(f)) {
                    if (festivos == null) festivos = festivos();
                    esperaPicado = ahora.isBefore(limiteDelPicado(f.envioFecha(), festivos));
                }
                String motivo = !simuladorActivo && delSimulador(f) ? SIMULADOR_APAGADO
                        : motivoParaSoltar(f, moviles.get(clave), vale, puestos.containsKey(clave), dao.reservadosAlBot(),
                        dao.simuladorAlBot(), ac == null ? null : ac.pideId(), esperaPicado);
```

y sustituir

```java
                // Seguramente salio sin teclearlo: no se reserva a otro pedido (en esta pasada y, por la lectura del paso 3, en las siguientes).
                if (ENVIADA_SIN_IMEI.equals(motivo) || CON_ETIQUETA.equals(motivo) || EN_PEDIDOS_REALIZADOS.equals(motivo)) retenidos.add(clave);
```

por

```java
                // Pudo salir con la etiqueta o ya esta en «Pedidos realizados»: no se reserva a otro pedido (en esta pasada y, por la
                // lectura del paso 3, en las siguientes). SIN_PICAR no: el reservado no salio y queda libre.
                if (CON_ETIQUETA.equals(motivo) || EN_PEDIDOS_REALIZADOS.equals(motivo)) retenidos.add(clave);
```

**3e. `motivoParaSoltar`.** Sustituir la sobrecarga de 7 argumentos, desde su javadoc

```java
    /** Como la de 6 argumentos; {@code pideId} (04/12): si el pedido pide grado ID, o null si no se sabe (SKU que el maestro no
     *  conoce): entonces no se suelta por el ID. ID solo con ID: se suelta como {@link #NO_VENDIBLE} un ID reservado para un pedido
     *  que no es de ID y el móvil de un pedido de ID que ya no es ID. */
    static String motivoParaSoltar(FilaPedido f, MovilNsys movil, Function<MovilNsys, LoQueVale.Valor> vale, boolean puesto,
                                   boolean alBot, boolean simuladorAlBot, Boolean pideId) {
        if (f.cerradaEn() != null && f.envioFecha() != null) return ENVIADA_SIN_IMEI;
```

hasta esa primera línea del cuerpo incluida, por

```java
    /** Como la de 6 argumentos; {@code pideId} (04/12): si el pedido pide grado ID, o null si no se sabe (SKU que el maestro no
     *  conoce): entonces no se suelta por el ID. ID solo con ID: se suelta como {@link #NO_VENDIBLE} un ID reservado para un pedido
     *  que no es de ID y el móvil de un pedido de ID que ya no es ID. Una fila enviada sin IMEI se trata como pasado el tope. */
    static String motivoParaSoltar(FilaPedido f, MovilNsys movil, Function<MovilNsys, LoQueVale.Valor> vale, boolean puesto,
                                   boolean alBot, boolean simuladorAlBot, Boolean pideId) {
        return motivoParaSoltar(f, movil, vale, puesto, alBot, simuladorAlBot, pideId, false);
    }

    /** Como la de 7 argumentos; {@code esperaPicado} (1.5.3): la fila salio con envio sin IMEI y aun no ha pasado el tope
     *  ({@link #limiteDelPicado}). Lo que sale es lo que se pica (a mano o con el libro de ventas): una fila enviada sin IMEI solo
     *  suelta la reserva si su reservado esta puesto en otra fila ({@link #PUESTO_EN_OTRA}); pasado el tope, {@link #SIN_PICAR}. */
    static String motivoParaSoltar(FilaPedido f, MovilNsys movil, Function<MovilNsys, LoQueVale.Valor> vale, boolean puesto,
                                   boolean alBot, boolean simuladorAlBot, Boolean pideId, boolean esperaPicado) {
        if (enviada(f)) return puesto ? PUESTO_EN_OTRA : esperaPicado ? null : SIN_PICAR;
```

(El resto del cuerpo, desde `// Como la regla de la 0.9.47…`, no cambia.)

**3f. Helpers.** Detrás de `private static boolean delSimulador(FilaPedido f) { … }` añadir:

```java
    /** 1.5.3: cerrada con envio (se llama solo con filas sin IMEI). */
    private static boolean enviada(FilaPedido f) {
        return f.cerradaEn() != null && f.envioFecha() != null;
    }

    /** 1.5.3: hasta cuando espera al picado una fila enviada sin IMEI: {@link #DIAS_ESPERA_PICADO} dias laborables despues del dia del
     *  envio, a la misma hora (lunes 15:25 → miercoles 15:25; viernes → martes; con un festivo en medio, un dia mas). */
    static LocalDateTime limiteDelPicado(LocalDateTime envio, Set<LocalDate> festivos) {
        return CalendarioLaboral.sumarLaborables(envio.toLocalDate(), DIAS_ESPERA_PICADO, festivos).atTime(envio.toLocalTime());
    }

    private Set<LocalDate> festivos() {
        return calendario == null ? Set.of() : calendario.festivos();
    }
```

- [ ] **Step 4: `CambioImei`.** En la javadoc de la clase, sustituir

```java
 *  (la fila se envio sin IMEI: el movil seguramente salio sin teclearlo y no se devuelve a stock), NO_ENCONTRADO, PUESTO_EN_OTRA o NO_DISPONIBLE) y SIN_STOCK
```

por

```java
 *  (hasta la 1.5.2: la fila se envio sin IMEI), SIN_PICAR (1.5.3: la fila salio con envio y en 2 dias laborables nadie pico su IMEI; vuelve a stock), NO_ENCONTRADO, PUESTO_EN_OTRA o NO_DISPONIBLE) y SIN_STOCK
```

y, en la javadoc de `RESERVA_QUITADA`, `ENVIADA_SIN_IMEI, NO_ENCONTRADO, PUESTO_EN_OTRA, NO_DISPONIBLE o NO_VENDIBLE` por `ENVIADA_SIN_IMEI (hasta la 1.5.2), SIN_PICAR, NO_ENCONTRADO, PUESTO_EN_OTRA, NO_DISPONIBLE o NO_VENDIBLE`.

- [ ] **Step 5: Ver que pasan** (Bash): `mvn -q test -Dtest=ReservasTest`
Expected: `BUILD SUCCESS`. Los tests de siempre siguen en verde: cerrada sin envío = `YA_NO_ESTA`, cancelada, con etiqueta, Simulador, resueltas.

- [ ] **Step 6: Commit**

```bash
cd /c/Users/dev/Documents/wt/servidor-enviada-sin-imei
git add src/main/java/com/reparaciones/servidor/pedidos/Reservas.java src/main/java/com/reparaciones/servidor/pedidos/CambioImei.java src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java
git commit -m "feat(pedidos): una fila enviada sin IMEI espera al picado 2 dias laborables; despues SIN_PICAR (1.5.3)"
```

---

### Task 2: Servidor · `ENVIADA_SIN_IMEI` fuera del veto de 30 días

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java`: `SQL_RESERVAS_QUE_SALIERON` y la javadoc de `reservasQueSalieron` (~líneas 241-249).
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java`

**Interfaces:**
- Consumes: `Reservas.SIN_PICAR` (Task 1).

- [ ] **Step 1: Test que falla.** En `ReservasTest`, detrás de `simuladorApagadoNoEsUnaSalida`, añadir:

```java
    @Test void loEnviadoSinImeiYaNoVetaElMovil() {
        // 1.5.3: lo que sale es lo que se pica; una reserva soltada sin picar no dice que el movil saliera.
        assertFalse(FilasDAO.SQL_RESERVAS_QUE_SALIERON.contains(Reservas.ENVIADA_SIN_IMEI));
        assertFalse(FilasDAO.SQL_RESERVAS_QUE_SALIERON.contains(Reservas.SIN_PICAR));
        assertTrue(FilasDAO.SQL_RESERVAS_QUE_SALIERON.contains(Reservas.CON_ETIQUETA));
        assertTrue(FilasDAO.SQL_RESERVAS_QUE_SALIERON.contains(Reservas.EN_PEDIDOS_REALIZADOS));
    }
```

- [ ] **Step 2: Ver que falla** (Bash): `mvn -q test -Dtest=ReservasTest#loEnviadoSinImeiYaNoVetaElMovil`
Expected: FAIL en la primera aserción.

- [ ] **Step 3: Implementar.** En `FilasDAO`, sustituir

```java
    static final String SQL_RESERVAS_QUE_SALIERON = "SELECT DISTINCT IMEI_ANTERIOR FROM Pedido_fila_cambio WHERE TIPO = 'RESERVA_QUITADA'"
            + " AND DETALLE IN ('" + Reservas.ENVIADA_SIN_IMEI + "', '" + Reservas.CON_ETIQUETA + "', '" + Reservas.EN_PEDIDOS_REALIZADOS + "')"
            + " AND FECHA >= ? AND IMEI_ANTERIOR IS NOT NULL";

    /** Los IMEI de reservas soltadas desde {@code desde} porque el telefono seguramente salio (enviada sin IMEI, con la etiqueta
     *  impresa) o ya esta en «Pedidos realizados» sin al-bot: no se vuelven a reservar. */
```

por

```java
    static final String SQL_RESERVAS_QUE_SALIERON = "SELECT DISTINCT IMEI_ANTERIOR FROM Pedido_fila_cambio WHERE TIPO = 'RESERVA_QUITADA'"
            + " AND DETALLE IN ('" + Reservas.CON_ETIQUETA + "', '" + Reservas.EN_PEDIDOS_REALIZADOS + "')"
            + " AND FECHA >= ? AND IMEI_ANTERIOR IS NOT NULL";

    /** Los IMEI de reservas soltadas desde {@code desde} porque el telefono pudo salir (con la etiqueta impresa) o ya esta en
     *  «Pedidos realizados» sin al-bot: no se vuelven a reservar. Desde la 1.5.3, ENVIADA_SIN_IMEI no: lo que sale es lo que se pica,
     *  y una reserva soltada sin picar no dice que el movil saliera. */
```

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=ReservasTest,ReservaDAOTest`
Expected: `BUILD SUCCESS`.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/pedidos/FilasDAO.java src/test/java/com/reparaciones/servidor/pedidos/ReservasTest.java
git commit -m "fix(pedidos): una reserva soltada por salir sin IMEI ya no veta el movil 30 dias (1.5.3)"
```

---

### Task 3: Servidor · el bot devuelve lo soltado como `SIN_PICAR`

**Files:**
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/bot/BotDAO.java`: javadoc de `Apunte.salida` (~líneas 50-54); `MOTIVOS_RESERVA_SALIDA` y su javadoc (~72-77); `ES_SALIDA` (~80-81).
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/bot/BotDAOTest.java`

**Interfaces:**
- Consumes: `Reservas.SIN_PICAR` (Task 1).

- [ ] **Step 1: Test que falla.** En `BotDAOTest`, detrás de `soltarPorGradoNoVendibleEsUnaSalidaDeReserva`, añadir:

```java
    /** 1.5.3: una fila enviada sin picar en 2 dias laborables suelta la reserva (SIN_PICAR): el reservado no salio y se devuelve. */
    @Test void soltarSinPicarEsUnaSalidaDeReserva() {
        String sinPicar = com.reparaciones.servidor.pedidos.Reservas.SIN_PICAR;
        assertTrue(BotDAO.ES_SALIDA.contains(sinPicar));
        assertTrue(BotDAO.SQL_ULTIMA_SALIDA.contains(sinPicar));
        assertTrue(BotDAO.SQL_CANDIDATOS.contains(sinPicar));
        BotDAO.Apunte apunte = new BotDAO.Apunte(11, LocalDateTime.of(2026, 12, 14, 9, 0), "350000000000001", null, "RESERVA_QUITADA", sinPicar, null);
        assertEquals(new ReglaDevoluciones.Salida(11, apunte.fecha(), "el ERP", ReglaDevoluciones.SALIDA_RESERVA), apunte.salida("350000000000001"));
    }
```

(El test que ya hay en ~línea 212, con `ENVIADA_SIN_IMEI` entre los motivos que **no** son salida, se queda: los apuntes antiguos no se devuelven solos.)

- [ ] **Step 2: Ver que falla** (Bash): `mvn -q test -Dtest=BotDAOTest`
Expected: FAIL en `soltarSinPicarEsUnaSalidaDeReserva`.

- [ ] **Step 3: Implementar.** En `BotDAO`:

```java
    static final Set<String> MOTIVOS_RESERVA_SALIDA = Set.of(Reservas.CANCELADA, Reservas.MARCADA, Reservas.SIMULADOR_APAGADO,
            Reservas.NO_VENDIBLE);
```

pasa a

```java
    static final Set<String> MOTIVOS_RESERVA_SALIDA = Set.of(Reservas.CANCELADA, Reservas.MARCADA, Reservas.SIMULADOR_APAGADO,
            Reservas.NO_VENDIBLE, Reservas.SIN_PICAR);
```

y en `ES_SALIDA`, `+ Reservas.NO_VENDIBLE + "', '" + Reservas.YA_NO_ESTA` pasa a `+ Reservas.NO_VENDIBLE + "', '" + Reservas.SIN_PICAR + "', '" + Reservas.YA_NO_ESTA`.

Javadocs:
- En la de `MOTIVOS_RESERVA_SALIDA`, añadir al final, antes de `*/`: `SIN_PICAR (1.5.3) si: la fila salio sin que nadie picara el reservado en 2 dias laborables, asi que no salio.`
- En la de `Apunte.salida`, `(con NO_VENDIBLE, 1.1.0)` pasa a `(con NO_VENDIBLE, 1.1.0, y SIN_PICAR, 1.5.3)`, y `El resto de motivos (enviada sin IMEI, con` pasa a `El resto de motivos (enviada sin IMEI, de antes de la 1.5.3; con`.

- [ ] **Step 4: Ver que pasan** (Bash): `mvn -q test -Dtest=BotDAOTest,DevolucionesTest,ReglaDevolucionesTest,ReglaDevolucionesClienteTest`
Expected: `BUILD SUCCESS`.

- [ ] **Step 5: Suite completa** (Bash): `mvn -q test`
Expected: `BUILD SUCCESS`. Incluye `OpenApiContractTest`, que arranca el contexto: comprueba que Spring inyecta `CalendarioLaboral` en `Reservas`. Si falla por haber dos constructores con `@Autowired`, revisar que solo el de 5 argumentos lo lleva.

- [ ] **Step 6: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/bot/BotDAO.java src/test/java/com/reparaciones/servidor/bot/BotDAOTest.java
git commit -m "feat(bot): SIN_PICAR es salida de reserva: el bot devuelve el reservado que no salio (1.5.3)"
```

---

### Task 4: Web · historial, ayuda, CHANGELOG y número 1.5.3

**Files:**
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/historial.ts` (~línea 65)
- Test: `gestion-reparaciones-web/src/modules/telefonos/pedidos/historial.test.ts` (~línea 143)
- Modify: `gestion-reparaciones-web/src/modules/telefonos/pedidos/AyudaPedidos.tsx` (~línea 103)
- Modify: `gestion-reparaciones-web/CHANGELOG.md`, `package.json`, `package-lock.json`

- [ ] **Step 1: Test que falla.** En `historial.test.ts`, en `it('RESERVA_QUITADA: según el motivo', …)`, detrás de la línea de `ENVIADA_SIN_IMEI`, añadir:

```ts
    expect(q('SIN_PICAR')).toMatchObject({ etiqueta: 'Reserva quitada', tono: 'aviso', texto: `${A}: salió sin picar el IMEI en 2 días laborables; vuelve a stock` })
```

- [ ] **Step 2: Ver que falla** (PowerShell): `Set-Location "C:\Users\dev\Documents\wt\web-enviada-sin-imei"; npx vitest run src/modules/telefonos/pedidos/historial.test.ts`
Expected: FAIL. Hoy sale el texto por defecto, `… ya no está disponible`.

- [ ] **Step 3: Implementar.** En `historial.ts`, detrás de `case 'ENVIADA_SIN_IMEI': …`, añadir:

```ts
        case 'SIN_PICAR': return quitada(`${imei}: salió sin picar el IMEI en 2 días laborables; vuelve a stock`)
```

En `AyudaPedidos.tsx`, en el texto de «IMEI tenue: reservado», sustituir

```
Para confirmarlo, pica ese IMEI; si logística coge otro, pon el que cojan y el reservado vuelve a stock.
```

por

```
Para confirmarlo, pica ese IMEI; si logística coge otro, pon el que cojan y el reservado vuelve a stock. Si el pedido sale sin picar, la reserva espera hasta 2 días laborables a que se pique (o a que lo traiga el libro de Amazon); si nadie lo pica, el reservado vuelve a stock.
```

- [ ] **Step 4: Ver que pasan** (PowerShell): `npx vitest run src/modules/telefonos/pedidos`
Expected: todo en verde. `PedidosAyuda.test.tsx` busca `/IMEI tenue: reservado/` y sigue valiendo.

- [ ] **Step 5: Número y CHANGELOG** (PowerShell): `npm version 1.5.3 --no-git-tag-version`. Expected: `v1.5.3`.

En `CHANGELOG.md`, encima de `## [1.5.1] - 2026-12-09 …`, añadir (la fecha se corrige al desplegar):

```markdown
## [1.5.3] - 2026-12-14 — Pedidos: un pedido que sale sin IMEI espera al IMEI picado

- Si un pedido con un móvil reservado sale **sin picar el IMEI**, la reserva ya no se quita al momento: espera hasta 2 días
  laborables a que se pique (a mano o con el libro de ventas de Amazon). Si se pica el reservado, queda confirmado; si se pica otro,
  el reservado vuelve a stock (el bot lo devuelve a su caja). Si en esos 2 días nadie pica nada, la reserva se quita («salió sin picar
  el IMEI en 2 días laborables; vuelve a stock») y el bot también lo devuelve. Antes el reservado se quedaba en «Pedidos realizados»
  aunque hubiera salido otro móvil.
```

- [ ] **Step 6: Comprobar** (PowerShell): `npx tsc -b --noEmit; git diff --stat`
Expected: sin errores de tipos. Cambian `historial.ts`, `historial.test.ts`, `AyudaPedidos.tsx`, `CHANGELOG.md`, `package.json` y `package-lock.json`.

- [ ] **Step 7: Commit** (PowerShell):

```powershell
git add src/modules/telefonos/pedidos/historial.ts src/modules/telefonos/pedidos/historial.test.ts src/modules/telefonos/pedidos/AyudaPedidos.tsx CHANGELOG.md package.json package-lock.json; git commit -m "feat(pedidos): 1.5.3, historial y ayuda de la reserva que espera al IMEI picado (SIN_PICAR)"
```

---

### Task 5: Raíz · doc del módulo Pedidos

**Files:**
- Modify: `C:/Users/dev/Documents/wt/docs-enviada-sin-imei/docs/modulos/pedidos.md`: §2.4 (puntos 2 y 3, ~líneas 103-109), tabla de versiones de §2.4 (~línea 230), §5 «Qué pide devolver el ERP» (~línea 414) y §9.

- [ ] **Step 1: §2.4 punto 2.** Sustituir `ya no está en ShippyPro, con la etiqueta impresa, enviada sin IMEI, el móvil no se encuentra` por `ya no está en ShippyPro, con la etiqueta impresa, salió sin picar el IMEI en 2 días laborables (desde la 1.5.3; antes, «enviada sin IMEI» al momento), el móvil no se encuentra`.

- [ ] **Step 2: §2.4 punto 3.** Sustituir `ni lo que una reserva soltada «seguramente salió» (fuera 30 días)` por `ni lo que una reserva soltada con la etiqueta impresa o ya en «Pedidos realizados» pudo sacar (fuera 30 días; desde la 1.5.3, una enviada sin IMEI ya no cuenta)`.

- [ ] **Step 3: Párrafo y diagrama.** Detrás del bloque de la 1.5.2 (el que acaba con el diagrama `sequenceDiagram` de «Picar a mano un IMEI reservado en otra fila»), añadir:

````markdown

**Un pedido que sale sin IMEI espera al IMEI picado (desde la 1.5.3).** Lo que sale es lo que se pica, a mano o con el libro de
ventas de Amazon. Si una fila con reserva sale con envío **sin IMEI**, la reserva no se quita: espera hasta **2 días laborables**
desde el envío, a la misma hora, contando los festivos del calendario. Mientras espera, el móvil no se reserva a otra fila.

- Si se pica el reservado, queda **confirmado**.
- Si se pica otro, queda **sustituido** y el bot devuelve el reservado a su caja.
- Si el reservado se pica en otro pedido, la reserva se quita (`PUESTO_EN_OTRA`).
- Si pasado el tope nadie ha picado nada, se quita como `SIN_PICAR` y el bot también lo devuelve.

Hasta la 1.5.2 se quitaba al momento (`ENVIADA_SIN_IMEI`), dando por hecho que había salido el reservado. No era así: el 11/12 lo
había hecho en 8 de 65 casos, y los demás reservados se quedaban en «Pedidos realizados».

```mermaid
stateDiagram-v2
    [*] --> Reservada: la pasada reserva
    Reservada --> Esperando: sale con envío sin IMEI
    Esperando --> Confirmada: se pica el reservado (libro o persona)
    Esperando --> Sustituida: se pica otro (el bot devuelve el reservado)
    Esperando --> PuestoEnOtra: el reservado se pica en otro pedido
    Esperando --> SinPicar: 2 días laborables sin picar (el bot lo devuelve)
    Confirmada --> [*]
    Sustituida --> [*]
    PuestoEnOtra --> [*]
    SinPicar --> [*]
```
````

- [ ] **Step 4: Tabla de versiones.** Detrás de la fila `| 1.0.1 | … |`, añadir:

```markdown
| 1.5.3 | Una fila enviada sin IMEI no suelta la reserva: espera 2 días laborables al IMEI picado (libro o persona); pasado el tope, `SIN_PICAR` y el bot la devuelve. `ENVIADA_SIN_IMEI` ya no se apunta ni veta el móvil 30 días |
```

- [ ] **Step 5: §5.** En «Qué pide devolver el ERP», sustituir `(otro IMEI encima, «Cancelar móvil» sin etiqueta impresa, reserva soltada o sustituida)` por `(otro IMEI encima, «Cancelar móvil» sin etiqueta impresa, reserva soltada —cancelada, marcada, no vendible o, desde la 1.5.3, sin picar en 2 días laborables— o sustituida)`.

- [ ] **Step 6: §9.** Sustituir `y, para después, \`2026-11-20-pedidos-juntar\`` por `, \`2026-12-14-reserva-enviada-sin-imei-design\` (1.5.3) y, para después, \`2026-11-20-pedidos-juntar\``.

- [ ] **Step 7: Commit** (Bash):

```bash
cd /c/Users/dev/Documents/wt/docs-enviada-sin-imei
git add docs/modulos/pedidos.md
git commit -m "docs(pedidos): 1.5.3 en el doc del módulo (la reserva espera al IMEI picado, SIN_PICAR, Mermaid)"
```

---

### Task 6: Guion de preproducción `Apuntes/preprod/v153-preprod.md`

Se escribe cuando el código esté revisado (Task 8, paso 1) y antes de pedir el turno de preprod. Va en `C:/Users/dev/Documents/Apuntes/preprod/` (privado, no es un repo).

**Files:**
- Create: `C:/Users/dev/Documents/Apuntes/preprod/v153-preprod.md`

- [ ] **Step 1: Escribirlo** con el formato de `preprod/v152-preprod.md` (bloques para pegar por `ssh preprod`). Cada bloque empieza comprobando que **no** es producción (`if [ ! -x /usr/local/sbin/backup-erp.sh ]`). Builds en primer plano. Nada de `docker exec -i` sin heredoc. Bloques:
  - **PP1 — desplegar:** ramas `dev_enviada_sin_imei` de servidor y web. Antes, comprobar en qué rama está cada clon y no tocar la de otra sesión. Luego build y `Started App`.
  - **PP2 — limpieza en seco:** el SELECT de candidatos de la sección «SQL de la limpieza» de abajo, sobre la copia de producción. Comparar con la lista del 11/12 (`Apuntes/atascados-enviada-sin-imei-2026-12-11.xlsx`): no debe salir ninguno de los vendidos ni de los ya devueltos a mano.
  - **PP3 — limpieza:** el INSERT con la hora de Madrid. Después, `GET /api/bot/devoluciones` con la clave del bot de preprod: los candidatos salen con su caja y ningún vendido sale. Al final, borrar los apuntes de limpieza de preprod (`DELETE FROM Pedido_fila_cambio WHERE DETALLE = 'LIMPIEZA_1_5_3'`).
  - **PP4 — espera y tope:** una fila de prueba enviada sin IMEI con reserva, montada por SQL sobre una fila cerrada real de la copia (guardando sus valores para devolverlos):
    - con `ENVIO_FECHA` de hace una hora: tras dos pasadas (10 min) conserva la reserva;
    - picar otro IMEI desde la web: `RESERVA_SUSTITUIDA` con el usuario, y el reservado aparece en `GET /api/bot/devoluciones` si tiene un `DESCONTADO OK`;
    - con `ENVIO_FECHA` de hace 4 días laborables: en la pasada siguiente, `RESERVA_QUITADA — SIN_PICAR` y el historial de la web dice «salió sin picar el IMEI en 2 días laborables; vuelve a stock».
    Al final, devolver la fila a sus valores y borrar sus apuntes de prueba.
  - **PP5 — limpieza de preprod y turno:** dejar preprod como estaba y marcar «Libre» en `Apuntes/versiones.md`.

#### SQL de la limpieza (lo usan PP2/PP3 y el guion de producción)

Candidatos (solo lectura). Hay que crear la tabla temporal en la **misma** sesión del cliente que el INSERT:

```sql
CREATE TEMPORARY TABLE limpieza153 AS
SELECT c.ID_CAMBIO, c.FECHA AS soltada, c.ID_FILA, f.CANAL, f.PEDIDO, c.IMEI_ANTERIOR AS reservado, f.IMEI AS picado,
       (SELECT MAX(m.UBICACION_ULTIMA) FROM Nsys_movil m WHERE m.IMEI_SN = c.IMEI_ANTERIOR AND m.LOCATION = 'Pedidos realizados') AS volver_a
FROM Pedido_fila_cambio c
JOIN Pedido_fila f ON f.ID_FILA = c.ID_FILA
WHERE c.TIPO = 'RESERVA_QUITADA' AND c.DETALLE = 'ENVIADA_SIN_IMEI'
  -- la fila tiene ahora OTRO IMEI picado
  AND f.IMEI IS NOT NULL AND f.IMEI <> '' AND f.IMEI <> c.IMEI_ANTERIOR
  -- la ultima vez que se solto asi ese reservado
  AND NOT EXISTS (SELECT 1 FROM Pedido_fila_cambio c2 WHERE c2.IMEI_ANTERIOR = c.IMEI_ANTERIOR AND c2.TIPO = 'RESERVA_QUITADA'
                  AND c2.DETALLE = 'ENVIADA_SIN_IMEI' AND c2.ID_CAMBIO > c.ID_CAMBIO)
  -- el reservado sigue «de pedido» en «Pedidos realizados»
  AND EXISTS (SELECT 1 FROM Nsys_movil m WHERE m.IMEI_SN = c.IMEI_ANTERIOR AND m.ESTADO = 'DE_PEDIDO' AND m.LOCATION = 'Pedidos realizados')
  -- no se ha picado ni reservado en ninguna fila DESPUES de soltarse (por la hora del apunte, no por la FECHA de la fila)
  AND NOT EXISTS (SELECT 1 FROM Pedido_fila_cambio p WHERE p.IMEI_NUEVO = c.IMEI_ANTERIOR
                  AND p.TIPO IN ('IMEI', 'RESERVA_CONFIRMADA', 'IMEI_INTERCAMBIADO', 'RESERVADO') AND p.FECHA > c.FECHA)
  -- ni esta hoy en una fila viva
  AND NOT EXISTS (SELECT 1 FROM Pedido_fila o WHERE (o.IMEI = c.IMEI_ANTERIOR OR o.IMEI_RESERVADO = c.IMEI_ANTERIOR) AND o.CERRADA_EN IS NULL)
  -- ni tiene ya su apunte de limpieza
  AND NOT EXISTS (SELECT 1 FROM Pedido_fila_cambio d WHERE d.IMEI_ANTERIOR = c.IMEI_ANTERIOR AND d.TIPO = 'RESERVA_SUSTITUIDA'
                  AND d.DETALLE = 'LIMPIEZA_1_5_3');
SELECT * FROM limpieza153 ORDER BY soltada;
```

Apunte, en la misma sesión. Si Imad ha descartado alguno tras mirarlo en la tienda, va antes un `DELETE FROM limpieza153 WHERE reservado IN (…)`. El bloque fija `AHORA=$(TZ=Europe/Madrid date '+%F %T')` y usa un heredoc **sin comillas** (`<<SQL`) para que se sustituya; el SQL no lleva otro `$`:

```sql
INSERT INTO Pedido_fila_cambio (ID_FILA, ID_USU, FECHA, IMEI_ANTERIOR, IMEI_NUEVO, TIPO, DETALLE)
SELECT ID_FILA, NULL, '$AHORA', reservado, picado, 'RESERVA_SUSTITUIDA', 'LIMPIEZA_1_5_3' FROM limpieza153;
SELECT ROW_COUNT() AS apuntados;
```

- [ ] **Step 2:** Enseñárselo a Imad antes de usarlo.

---

### Task 7: Guion de producción `Apuntes/prod-v153.md`

Se escribe tras el OK de preprod. Va en `C:/Users/dev/Documents/Apuntes/` (privado).

**Files:**
- Create: `C:/Users/dev/Documents/Apuntes/prod-v153.md`

- [ ] **Step 1: Escribirlo** con el formato de `prod-v152.md`: cabecera con los commits de `main`, lo que cambia para la gente y la vuelta atrás. En horario: es aditivo, el corte son segundos y la vuelta atrás es simple. Cada bloque va dentro de `if [ -x /usr/local/sbin/backup-erp.sh ]; then … else echo "ESTO NO PARECE PRODUCCIÓN: no se ha hecho nada"; fi`. Bloques:
  - **P1 — copia y despliegue:** `backup-erp.sh`, `pull --ff-only` de servidor y web con las guardas de rama y árbol limpio de la 1.5.2, build en primer plano. Avisar de que tarda 1-4 minutos sin salida.
  - **P2 — candidatos (solo lectura):** el SELECT de la Task 6. Imad lo compara con la tienda: los móviles tienen que estar físicamente.
  - **P3 — apunte:** el INSERT, con los descartes de Imad. Una vuelta del bot después (≤ 30 min), comprobar con una consulta de `Bot_movimiento` que hay `DEVUELTO OK` para los apuntados, y en `Nsys_movil` que han salido de «Pedidos realizados».
  - **P4 — a los 2-3 días:** repetir P2 y P3 para los que el libro trajo después del despliegue (es idempotente). Comprobar también que no queda ninguna `RESERVA_QUITADA — ENVIADA_SIN_IMEI` posterior al despliegue y que hay alguna `RESERVA_CONFIRMADA`/`RESERVA_SUSTITUIDA` de filas enviadas.
  - **P5 — aprobado por Imad el 14/12 (decisión 2 de la spec):** filas `ENVIADA_SIN_IMEI` de hace más de 2 días laborables que siguen sin IMEI y cuyo reservado sigue en «Pedidos realizados». Un apunte `RESERVA_QUITADA — SIN_PICAR` para cada una, con su propia lista revisada en la tienda.
  - **Vuelta atrás:** `reset --hard` a los commits de la 1.5.2 (servidor `6396b07`, web `fd248e3`, o los de la línea «ANTES») y build. Los apuntes de limpieza se quedan.

- [ ] **Step 2:** Enseñárselo a Imad antes de usarlo.

---

### Task 8: Cierre (con Imad, sin hacerlo solo)

- [ ] **Step 1:** Revisión del diff de servidor y web (`superpowers:requesting-code-review`).
- [ ] **Step 2:** Preguntar a Imad por los dos pendientes de la spec (webs sin libro; antiguos sin IMEI) y ajustar las Task 6 y 7 si cambia algo.
- [ ] **Step 3:** Preguntar a Imad antes de mergear con `--no-ff` a `main` en servidor, web y raíz, de los tags `v1.5.3`, del push y de los gitlinks de la raíz. Antes de mergear: `git fetch` y mirar `Apuntes/versiones.md` por si otra sesión ha cogido el número.
- [ ] **Step 4:** Preprod con el guion de la Task 6, pidiendo turno en `Apuntes/versiones.md`.
- [ ] **Step 5:** Producción con el guion de la Task 7, con el número 1.5.3 visible en la web. Actualizar `Apuntes/versiones.md` y la memoria `project_enviada_sin_imei_atascados`.
