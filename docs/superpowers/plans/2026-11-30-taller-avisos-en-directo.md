# Avisos en directo en el taller (SSE) — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** que un cambio del taller hecho por cualquier usuario aparezca en 1-2 s en las pantallas del taller de los demás, sin F5, y que el sondeo de 60 s pase a 5 min mientras el canal esté conectado.

**Architecture:** el servidor abre un canal SSE (`GET /api/eventos`, `SseEmitter`) por pestaña y emite `taller-cambiado` (agrupado cada 500 ms, sin datos) cuando un filtro detecta una escritura 2xx en una ruta del taller o cuando el urgente automático marca algo. La web abre el canal con `fetch` + token de la pestaña desde el shell, invalida las consultas del taller con cada aviso (Asignaciones respeta su congelado D4) y sondea cada 5 min mientras el canal está conectado.

**Tech Stack:** Spring Boot 3.3.4 (Spring MVC, Spring Security, JUnit 5, Mockito, MockMvc) · React 19 + TanStack Query + Vitest + MSW · nginx.

**Spec:** `docs/superpowers/specs/2026-11-30-taller-avisos-en-directo-design.md`

## Global Constraints

- Versión **0.9.50** (o la siguiente libre al empezar: comprobar `package.json` de la web y las ramas de las otras sesiones). El número visible de la web sube.
- Ramas `dev_avisos_directo` en `gestion-reparaciones-servidor` y en `gestion-reparaciones-web`, creadas desde `main` actualizado (`git fetch` antes). Merge a `main` con `--no-ff`, push y tags **solo con confirmación del usuario**.
- Commits sin `Co-Authored-By`.
- El límite de 15 s por petición (`TIMEOUT_MS` de `client.ts`) **no se toca**; el canal no pasa por `fetchConTimeout`.
- Nombre del evento: `taller-cambiado`. Ruta: `/api/eventos`. Propiedad: `avisos.en-directo.activo` (variable `AVISOS_EN_DIRECTO_ACTIVO`), por defecto `true`.
- Tiempos: latido 25 s, vida del emisor 10 min, agrupación 500 ms, esperas de reconexión `[0, 1000, 2000, 5000, 10000, 30000]` ms, sondeo de respaldo 5 min (300 000 ms).
- `shared/` de la web no importa de `modules/`.
- Servidor: `mvn test` (incluye `OpenApiContractTest`, que pilla roturas de arranque). Web: `npm run typecheck`, `npm run lint`, `npm test`.
- Shell: Bash (Maven incluido). JDK/Maven portables en `C:\Users\dev\tools` si no están en el PATH.

## Mapa de ficheros

**Servidor** (`gestion-reparaciones-servidor/`)
- Create `src/main/java/com/reparaciones/servidor/avisos/AvisosTaller.java` — registro de emisores, agrupación, latido, envío.
- Create `src/main/java/com/reparaciones/servidor/avisos/AvisoEscriturasTallerFilter.java` — avisa tras escrituras 2xx del taller.
- Create `src/main/java/com/reparaciones/servidor/controller/EventosController.java` — `GET /api/eventos`.
- Modify `src/main/java/com/reparaciones/servidor/config/SecurityConfig.java` — permitir el despacho ASYNC.
- Modify `src/main/java/com/reparaciones/servidor/job/UrgenteAutomaticoJob.java` — avisa si marca algo.
- Tests: `src/test/java/com/reparaciones/servidor/avisos/AvisosTallerTest.java`, `.../avisos/AvisoEscriturasTallerFilterTest.java`, `.../controller/EventosControllerTest.java`, `.../controller/EventosApagadoControllerTest.java`, modify `.../job/UrgenteAutomaticoJobTest.java`.

**Web** (`gestion-reparaciones-web/`)
- Create `src/shared/api/sse.ts` (+ `sse.test.ts`) — lector de SSE por trozos.
- Create `src/shared/api/avisosEnDirecto.ts` (+ `avisosEnDirecto.test.ts`) — conexión, reconexión, stores `estadoCanal` y `avisosTaller`.
- Modify `src/shared/api/refresco.ts` (+ `refresco.test.tsx`) — `useIntervaloRefrescoTaller`.
- Create `src/shared/lib/useRecargaPorAviso.ts` (+ test) — recarga con congelado.
- Create `src/modules/taller/avisos/AvisosTaller.tsx` (+ test) — monta el canal y recarga las claves del taller.
- Modify `src/app/shell/AppLayout.tsx`, `src/test/server.ts`.
- Modify `src/modules/taller/api.ts`, `src/modules/taller/asignaciones/api.ts`, `src/modules/taller/notificaciones/api.ts` — ritmo del taller y recarga por aviso.
- Modify `deploy/nginx/default.conf`, `package.json`, `package-lock.json`, `CHANGELOG.md`, `api/openapi.json`, `src/shared/api/schema.d.ts`.

---

### Task 1: Servidor — `AvisosTaller` (registro, agrupación y latido)

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/avisos/AvisosTaller.java`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/avisos/AvisosTallerTest.java`

**Interfaces:**
- Produces: `@Service AvisosTaller` con `boolean activo()`, `SseEmitter abrir()`, `void avisarCambio()`, `int conectados()`; constantes `EVENTO = "taller-cambiado"`, `VIDA_MS = 600_000`, `LATIDO_MS = 25_000`, `VENTANA_MS = 500`. Constructor de tests `AvisosTaller(boolean activo, ScheduledExecutorService planificador)` (no programa el latido) y métodos de paquete `void emitir()`, `void latir()`, `protected SseEmitter crearEmisor()`.

- [ ] **Step 1: Crear la rama**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-servidor
git fetch -q origin && git checkout main && git pull --ff-only && git checkout -b dev_avisos_directo
```

- [ ] **Step 2: Escribir el test que falla**

```java
package com.reparaciones.servidor.avisos;

import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

class AvisosTallerTest {

    private final ScheduledExecutorService planificador = mock(ScheduledExecutorService.class);
    private final List<SseEmitter> creados = new ArrayList<>();

    /** Los emisores son mocks: así se ve cada send sin servlet de por medio. */
    private AvisosTaller avisos(boolean activo) {
        return new AvisosTaller(activo, planificador) {
            @Override protected SseEmitter crearEmisor() {
                SseEmitter e = mock(SseEmitter.class);
                creados.add(e);
                return e;
            }
        };
    }

    private Runnable programado() {
        ArgumentCaptor<Runnable> tarea = ArgumentCaptor.forClass(Runnable.class);
        verify(planificador).schedule(tarea.capture(), eq(AvisosTaller.VENTANA_MS), eq(TimeUnit.MILLISECONDS));
        return tarea.getValue();
    }

    @Test void variosAvisosSeguidosProgramanUnSoloEnvio() throws IOException {
        AvisosTaller a = avisos(true);
        SseEmitter e = a.abrir();
        for (int i = 0; i < 20; i++) a.avisarCambio();
        programado().run();
        verify(e, times(1)).send(any(SseEmitter.SseEventBuilder.class));
    }

    @Test void trasEnviarUnAvisoNuevoVuelveAProgramar() {
        AvisosTaller a = avisos(true);
        a.avisarCambio();
        programado().run();
        a.avisarCambio();
        verify(planificador, times(2)).schedule(any(Runnable.class), eq(AvisosTaller.VENTANA_MS), eq(TimeUnit.MILLISECONDS));
    }

    @Test void apagadoNoProgramaNada() {
        AvisosTaller a = avisos(false);
        a.avisarCambio();
        verifyNoInteractions(planificador);
        assertFalse(a.activo());
    }

    @Test void unEmisorCaidoSeQuitaYLosDemasSiguen() throws IOException {
        AvisosTaller a = avisos(true);
        SseEmitter caido = a.abrir();
        SseEmitter vivo = a.abrir();
        doThrow(new IOException("cliente ido")).when(caido).send(any(SseEmitter.SseEventBuilder.class));
        a.emitir();
        assertEquals(1, a.conectados());
        a.emitir();
        verify(caido, times(1)).send(any(SseEmitter.SseEventBuilder.class));
        verify(vivo, times(2)).send(any(SseEmitter.SseEventBuilder.class));
    }

    @Test void elLatidoLlegaATodosYQuitaLosCaidos() throws IOException {
        AvisosTaller a = avisos(true);
        SseEmitter caido = a.abrir();
        SseEmitter vivo = a.abrir();
        doThrow(new IllegalStateException("completado")).when(caido).send(any(SseEmitter.SseEventBuilder.class));
        a.latir();
        verify(vivo).send(any(SseEmitter.SseEventBuilder.class));
        assertEquals(1, a.conectados());
    }

    @Test void abrirRegistraElEmisorYSusSalidas() {
        AvisosTaller a = avisos(true);
        SseEmitter e = a.abrir();
        assertEquals(1, a.conectados());
        verify(e).onCompletion(any());
        verify(e).onTimeout(any());
        verify(e).onError(any());
    }
}
```

- [ ] **Step 3: Ejecutar y ver que falla**

Run: `mvn -q test -Dtest=AvisosTallerTest`
Expected: FAIL de compilación («cannot find symbol: class AvisosTaller»).

- [ ] **Step 4: Implementar**

```java
package com.reparaciones.servidor.avisos;

import jakarta.annotation.PreDestroy;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.function.Supplier;

/** Avisos en directo del taller (spec 2026-11-30): los canales SSE abiertos (uno por pestaña) y el aviso
 *  «taller-cambiado», sin datos, agrupado en ventanas de {@value #VENTANA_MS} ms. Los envíos van en un hilo propio,
 *  nunca en el de la petición que escribió: un cliente lento no retrasa ninguna respuesta. */
@Service
public class AvisosTaller {

    private static final Logger log = LoggerFactory.getLogger(AvisosTaller.class);

    public static final String EVENTO = "taller-cambiado";
    /** El servidor cierra cada canal a los 10 min; la web reconecta con su token vigente (un usuario desactivado o con la
     *  sesión caducada se queda fuera ahí). */
    static final long VIDA_MS = 600_000;
    /** Comentario SSE para que ni nginx ni la red corten un canal en silencio. */
    static final long LATIDO_MS = 25_000;
    static final long VENTANA_MS = 500;

    private final Set<SseEmitter> emisores = ConcurrentHashMap.newKeySet();
    private final AtomicBoolean pendiente = new AtomicBoolean();
    private final ScheduledExecutorService planificador;
    private final boolean activo;

    @Autowired
    public AvisosTaller(@Value("${avisos.en-directo.activo:true}") boolean activo) {
        this(activo, Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "avisos-taller");
            t.setDaemon(true);
            return t;
        }));
        if (activo) planificador.scheduleAtFixedRate(this::latir, LATIDO_MS, LATIDO_MS, TimeUnit.MILLISECONDS);
    }

    /** Para tests: no programa el latido. */
    AvisosTaller(boolean activo, ScheduledExecutorService planificador) {
        this.activo = activo;
        this.planificador = planificador;
    }

    public boolean activo() {
        return activo;
    }

    public int conectados() {
        return emisores.size();
    }

    /** Un canal nuevo, ya registrado; sale del registro al completarse, caducar o fallar. */
    public SseEmitter abrir() {
        SseEmitter e = crearEmisor();
        emisores.add(e);
        e.onCompletion(() -> emisores.remove(e));
        e.onTimeout(() -> {
            emisores.remove(e);
            e.complete();
        });
        e.onError(t -> emisores.remove(e));
        return e;
    }

    protected SseEmitter crearEmisor() {
        return new SseEmitter(VIDA_MS);
    }

    /** Algo del taller ha cambiado. Desde cualquier hilo, sin bloquear: lo que llegue en {@value #VENTANA_MS} ms sale en un
     *  único aviso. */
    public void avisarCambio() {
        if (!activo) return;
        if (pendiente.compareAndSet(false, true)) planificador.schedule(this::emitir, VENTANA_MS, TimeUnit.MILLISECONDS);
    }

    void emitir() {
        pendiente.set(false);
        enviarATodos(() -> SseEmitter.event().name(EVENTO).data(""));
    }

    void latir() {
        enviarATodos(() -> SseEmitter.event().comment("ping"));
    }

    private void enviarATodos(Supplier<SseEmitter.SseEventBuilder> evento) {
        for (SseEmitter e : emisores) {
            try {
                e.send(evento.get());
            } catch (IOException | IllegalStateException ex) {
                // El cliente se fue (pestaña cerrada, red caída) o el emisor ya estaba completado.
                emisores.remove(e);
                log.debug("Canal de avisos cerrado al enviar: {}", ex.toString());
            }
        }
    }

    @PreDestroy
    void parar() {
        planificador.shutdownNow();
        emisores.forEach(SseEmitter::complete);
        emisores.clear();
    }
}
```

- [ ] **Step 5: Ejecutar y ver que pasa**

Run: `mvn -q test -Dtest=AvisosTallerTest`
Expected: PASS (6 tests).

- [ ] **Step 6: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/avisos/AvisosTaller.java src/test/java/com/reparaciones/servidor/avisos/AvisosTallerTest.java
git commit -m "feat(avisos): registro de canales SSE del taller con aviso agrupado y latido (0.9.50)"
```

---

### Task 2: Servidor — filtro que avisa tras las escrituras del taller

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/avisos/AvisoEscriturasTallerFilter.java`
- Test: `gestion-reparaciones-servidor/src/test/java/com/reparaciones/servidor/avisos/AvisoEscriturasTallerFilterTest.java`

**Interfaces:**
- Consumes: `AvisosTaller#avisarCambio()` (Task 1).
- Produces: `@Component AvisoEscriturasTallerFilter extends OncePerRequestFilter`; `static boolean esEscrituraDelTaller(String metodo, String ruta)`.

- [ ] **Step 1: Escribir el test que falla**

```java
package com.reparaciones.servidor.avisos;

import jakarta.servlet.FilterChain;
import org.junit.jupiter.api.Test;
import org.springframework.mock.web.MockHttpServletRequest;
import org.springframework.mock.web.MockHttpServletResponse;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class AvisoEscriturasTallerFilterTest {

    private final AvisosTaller avisos = mock(AvisosTaller.class);
    private final AvisoEscriturasTallerFilter filtro = new AvisoEscriturasTallerFilter(avisos);

    private void pasar(String metodo, String ruta, int estado) throws Exception {
        MockHttpServletRequest req = new MockHttpServletRequest(metodo, ruta);
        MockHttpServletResponse res = new MockHttpServletResponse();
        FilterChain cadena = (rq, rs) -> ((MockHttpServletResponse) rs).setStatus(estado);
        filtro.doFilter(req, res, cadena);
    }

    @Test void entregarAGlassConExitoAvisa() throws Exception {
        pasar("PATCH", "/api/reparaciones/asignaciones/A20261130_1/entrega-glass", 200);
        verify(avisos).avisarCambio();
    }

    @Test void borrarConNoContentAvisa() throws Exception {
        pasar("DELETE", "/api/pulidos/asignaciones/AP20261130_1", 204);
        verify(avisos).avisarCambio();
    }

    @Test void unaLecturaNoAvisa() throws Exception {
        pasar("GET", "/api/reparaciones/asignaciones", 200);
        verifyNoInteractions(avisos);
    }

    @Test void unErrorNoAvisa() throws Exception {
        pasar("PATCH", "/api/reparaciones/asignaciones/A1/entrega-glass", 409);
        pasar("POST", "/api/glass/asignaciones", 500);
        verifyNoInteractions(avisos);
    }

    @Test void unaRutaQueNoEsDelTallerNoAvisa() throws Exception {
        pasar("PUT", "/api/pedidos/filas/12", 200);
        pasar("POST", "/api/clientes", 201);
        verifyNoInteractions(avisos);
    }

    @Test void rutasDelTaller() {
        for (String r : new String[] {"/api/reparaciones", "/api/glass/asignaciones", "/api/pulidos/asignaciones/AP1",
                "/api/asignaciones/lote", "/api/solicitudes/3", "/api/solicitudes-stock/4", "/api/reparacion-componentes/R1/incidencia",
                "/api/telefonos/351111112222333/observacion", "/api/tecnicos/4/glass"})
            assertTrue(AvisoEscriturasTallerFilter.esEscrituraDelTaller("POST", r), r);
        assertFalse(AvisoEscriturasTallerFilter.esEscrituraDelTaller("POST", "/api/reparacionesX"));
        assertFalse(AvisoEscriturasTallerFilter.esEscrituraDelTaller("POST", "/api/eventos"));
        assertFalse(AvisoEscriturasTallerFilter.esEscrituraDelTaller("HEAD", "/api/reparaciones"));
    }
}
```

- [ ] **Step 2: Ejecutar y ver que falla**

Run: `mvn -q test -Dtest=AvisoEscriturasTallerFilterTest`
Expected: FAIL de compilación (no existe `AvisoEscriturasTallerFilter`).

- [ ] **Step 3: Implementar**

```java
package com.reparaciones.servidor.avisos;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;
import java.util.Set;

/** Spec avisos en directo §3.3: toda escritura que termina bien en una ruta del taller avisa a los canales abiertos. Un
 *  único punto, así ni hay que tocar cada endpoint ni acordarse en los nuevos. Las escrituras que solo calculan (p. ej.
 *  POST /api/glass/prediccion) avisan de más: es una recarga de más, sin efecto visible. */
@Component
public class AvisoEscriturasTallerFilter extends OncePerRequestFilter {

    static final Set<String> METODOS = Set.of("POST", "PUT", "PATCH", "DELETE");
    static final List<String> RUTAS = List.of("/api/reparaciones", "/api/glass", "/api/pulidos", "/api/asignaciones",
            "/api/solicitudes", "/api/solicitudes-stock", "/api/reparacion-componentes", "/api/telefonos", "/api/tecnicos");

    private final AvisosTaller avisos;

    public AvisoEscriturasTallerFilter(AvisosTaller avisos) {
        this.avisos = avisos;
    }

    static boolean esEscrituraDelTaller(String metodo, String ruta) {
        return METODOS.contains(metodo) && RUTAS.stream().anyMatch(r -> ruta.equals(r) || ruta.startsWith(r + "/"));
    }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain cadena)
            throws ServletException, IOException {
        cadena.doFilter(req, res);
        int estado = res.getStatus();
        if (estado >= 200 && estado < 300 && esEscrituraDelTaller(req.getMethod(), req.getRequestURI())) avisos.avisarCambio();
    }
}
```

- [ ] **Step 4: Ejecutar y ver que pasa**

Run: `mvn -q test -Dtest=AvisoEscriturasTallerFilterTest`
Expected: PASS (6 tests).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/avisos/AvisoEscriturasTallerFilter.java src/test/java/com/reparaciones/servidor/avisos/AvisoEscriturasTallerFilterTest.java
git commit -m "feat(avisos): toda escritura del taller que termina bien avisa a los canales abiertos"
```

---

### Task 3: Servidor — `GET /api/eventos`, despacho ASYNC y el urgente automático

**Files:**
- Create: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/controller/EventosController.java`
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/config/SecurityConfig.java` (`authorizeHttpRequests`)
- Modify: `gestion-reparaciones-servidor/src/main/java/com/reparaciones/servidor/job/UrgenteAutomaticoJob.java`
- Test: `.../controller/EventosControllerTest.java`, `.../controller/EventosApagadoControllerTest.java`, modify `.../job/UrgenteAutomaticoJobTest.java`

**Interfaces:**
- Consumes: `AvisosTaller#activo()`, `#abrir()`, `#avisarCambio()`.
- Produces: `GET /api/eventos` → 200 `text/event-stream` (cabeceras `X-Accel-Buffering: no`, `Cache-Control: no-cache`), 204 con el interruptor apagado, 403 sin `Authorization`, 401 con token inválido. `UrgenteAutomaticoJob(ReparacionDAO, AvisosTaller)` y `UrgenteAutomaticoJob(ReparacionDAO, AvisosTaller, Clock)`.

- [ ] **Step 1: Escribir los tests que fallan**

`src/test/java/com/reparaciones/servidor/controller/EventosControllerTest.java`:

```java
package com.reparaciones.servidor.controller;

import com.reparaciones.servidor.UsuariosOperativosTestConfig;
import com.reparaciones.servidor.avisos.AvisoEscriturasTallerFilter;
import com.reparaciones.servidor.security.JwtUtil;
import com.reparaciones.servidor.security.UsuarioPrincipal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.context.annotation.Import;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.web.servlet.MockMvc;

import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/** Spec avisos en directo §3.1: el canal exige sesión y abre un flujo asíncrono. */
@SpringBootTest
@AutoConfigureMockMvc
@Import(UsuariosOperativosTestConfig.class)
@TestPropertySource(properties = {
        "spring.sql.init.mode=never",
        "spring.datasource.url=jdbc:mariadb://localhost:3306/reparaciones",
        "spring.datasource.hikari.initialization-fail-timeout=-1",
        "jwt.secret=secreto-solo-para-tests-de-32-caracteres-o-mas",
        "jwt.expiration=86400000",
        "springdoc.api-docs.enabled=true"
})
class EventosControllerTest {

    @Autowired MockMvc mvc;
    @Autowired JwtUtil jwtUtil;
    @Autowired AvisoEscriturasTallerFilter filtro;

    private String tecnico() {
        return "Bearer " + jwtUtil.generateToken(new UsuarioPrincipal(42, "tecnico_j", "", "TECNICO", 7));
    }

    @Test void conSesionAbreElFlujo() throws Exception {
        mvc.perform(get("/api/eventos").header("Authorization", tecnico()))
                .andExpect(request().asyncStarted())
                .andExpect(header().string("X-Accel-Buffering", "no"));
    }

    @Test void sinSesionNoEntra() throws Exception {
        mvc.perform(get("/api/eventos")).andExpect(status().isForbidden());
        mvc.perform(get("/api/eventos").header("Authorization", "Bearer no-vale")).andExpect(status().isUnauthorized());
    }

    @Test void elFiltroDeEscriturasEstaRegistrado() {
        assertNotNull(filtro);
    }
}
```

`src/test/java/com/reparaciones/servidor/controller/EventosApagadoControllerTest.java`: el mismo encabezado (anotaciones y `@TestPropertySource` con **además** `"avisos.en-directo.activo=false"`), mismos `@Autowired MockMvc mvc; @Autowired JwtUtil jwtUtil;`, el mismo método `tecnico()` y:

```java
    @Test void apagadoRespondeSinContenido() throws Exception {
        mvc.perform(get("/api/eventos").header("Authorization", tecnico()))
                .andExpect(status().isNoContent());
    }
```

`UrgenteAutomaticoJobTest`: sustituir `new UrgenteAutomaticoJob(dao, fixed)` por `new UrgenteAutomaticoJob(dao, avisos, fixed)` con `AvisosTaller avisos = mock(AvisosTaller.class);` (import `com.reparaciones.servidor.avisos.AvisosTaller`), registrar el bean en `spring_puedeInstanciarElJobComoBean` con `ctx.registerBean(AvisosTaller.class, () -> mock(AvisosTaller.class));` y añadir:

```java
    @Test
    void ejecutar_avisaSoloSiMarcaAlgo() {
        Clock fixed = Clock.fixed(Instant.parse("2026-06-24T07:30:00Z"), ZoneId.of("Europe/Madrid"));
        ReparacionDAO dao = mock(ReparacionDAO.class);
        AvisosTaller avisos = mock(AvisosTaller.class);
        UrgenteAutomaticoJob job = new UrgenteAutomaticoJob(dao, avisos, fixed);

        when(dao.marcarUrgentesClienteVencidas(any())).thenReturn(0);
        job.ejecutar();
        verifyNoInteractions(avisos);

        when(dao.marcarUrgentesClienteVencidas(any())).thenReturn(2);
        job.ejecutar();
        verify(avisos).avisarCambio();
    }
```

- [ ] **Step 2: Ejecutar y ver que fallan**

Run: `mvn -q test -Dtest='EventosControllerTest,EventosApagadoControllerTest,UrgenteAutomaticoJobTest'`
Expected: FAIL (404 en `/api/eventos` y error de compilación del constructor del job).

- [ ] **Step 3: Implementar el controlador**

```java
package com.reparaciones.servidor.controller;

import com.reparaciones.servidor.avisos.AvisosTaller;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

/** Canal de avisos en directo del taller (spec 2026-11-30 §3.1). Cualquier rol con sesión. Con el interruptor
 *  `avisos.en-directo.activo=false`, 204: la web se queda en el sondeo de 60 s. */
@RestController
@RequestMapping("/api")
public class EventosController {

    private final AvisosTaller avisos;

    public EventosController(AvisosTaller avisos) {
        this.avisos = avisos;
    }

    @GetMapping(path = "/eventos", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public ResponseEntity<SseEmitter> eventos() {
        if (!avisos.activo()) return ResponseEntity.noContent().build();
        return ResponseEntity.ok()
                .header("X-Accel-Buffering", "no")
                .header(HttpHeaders.CACHE_CONTROL, "no-cache")
                .body(avisos.abrir());
    }
}
```

- [ ] **Step 4: Permitir el despacho ASYNC en `SecurityConfig`**

En `authorizeHttpRequests`, justo debajo de `.dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()`:

```java
                        // El canal SSE (/api/eventos) se completa en un despacho ASYNC de la misma petición, que ya pasó la
                        // autorización en su despacho REQUEST; sin esto Spring Security lo rechazaría con la respuesta ya
                        // empezada.
                        .dispatcherTypeMatchers(DispatcherType.ASYNC).permitAll()
```

- [ ] **Step 5: El urgente automático avisa**

En `UrgenteAutomaticoJob`: import `com.reparaciones.servidor.avisos.AvisosTaller`, campo `private final AvisosTaller avisos;`, constructores:

```java
    @Autowired
    public UrgenteAutomaticoJob(ReparacionDAO reparacionDAO, AvisosTaller avisos) {
        this(reparacionDAO, avisos, Clock.system(MADRID));
    }

    UrgenteAutomaticoJob(ReparacionDAO reparacionDAO, AvisosTaller avisos, Clock clock) {
        this.reparacionDAO = reparacionDAO;
        this.avisos = avisos;
        this.clock = clock;
    }
```

y en `ejecutar()`:

```java
        if (n > 0) {
            log.info("AUTO_URGENTE: {} asignaciones marcadas como urgentes", n);
            avisos.avisarCambio();
        }
```

- [ ] **Step 6: Ejecutar los tests de la tarea y la batería completa**

Run: `mvn -q test -Dtest='EventosControllerTest,EventosApagadoControllerTest,UrgenteAutomaticoJobTest'` → Expected: PASS.
Run: `mvn -q test` → Expected: BUILD SUCCESS (incluye `OpenApiContractTest`, que deja `target/openapi.json` con `/api/eventos`).

- [ ] **Step 7: Commit**

```bash
git add src/main/java/com/reparaciones/servidor/controller/EventosController.java src/main/java/com/reparaciones/servidor/config/SecurityConfig.java src/main/java/com/reparaciones/servidor/job/UrgenteAutomaticoJob.java src/test/java/com/reparaciones/servidor/controller/EventosControllerTest.java src/test/java/com/reparaciones/servidor/controller/EventosApagadoControllerTest.java src/test/java/com/reparaciones/servidor/job/UrgenteAutomaticoJobTest.java
git commit -m "feat(avisos): GET /api/eventos (SSE, interruptor AVISOS_EN_DIRECTO_ACTIVO) y el urgente automatico avisa"
```

---

### Task 4: Web — lector de SSE

**Files:**
- Create: `gestion-reparaciones-web/src/shared/api/sse.ts`
- Test: `gestion-reparaciones-web/src/shared/api/sse.test.ts`

**Interfaces:**
- Produces: `type EventoSse = { evento: string; datos: string }`; `crearLectorSse(alEvento: (e: EventoSse) => void): (trozo: string) => void`.

- [ ] **Step 1: Crear la rama**

```bash
cd /c/Users/dev/Documents/ProgramaReparaciones/gestion-reparaciones-web
git status --short   # si hay cambios ajenos (p. ej. admin.test.tsx de otra sesión), NO tocarlos: avisar al usuario antes de seguir
git fetch -q origin && git checkout main && git pull --ff-only && git checkout -b dev_avisos_directo
```

- [ ] **Step 2: Escribir el test que falla**

```ts
import { describe, expect, it } from 'vitest'
import { crearLectorSse, type EventoSse } from './sse'

function leer(...trozos: string[]): EventoSse[] {
  const eventos: EventoSse[] = []
  const lector = crearLectorSse((e) => eventos.push(e))
  trozos.forEach(lector)
  return eventos
}

describe('crearLectorSse', () => {
  it('lee un evento con nombre y datos vacíos', () => {
    expect(leer('event:taller-cambiado\ndata:\n\n')).toEqual([{ evento: 'taller-cambiado', datos: '' }])
  })
  it('junta un evento partido entre trozos', () => {
    expect(leer('event:taller-', 'cambiado\nda', 'ta:\n', '\n')).toEqual([{ evento: 'taller-cambiado', datos: '' }])
  })
  it('lee varios eventos de un mismo trozo y admite \\r\\n', () => {
    expect(leer('event:a\r\ndata:1\r\n\r\nevent:b\ndata:2\n\n')).toEqual([
      { evento: 'a', datos: '1' },
      { evento: 'b', datos: '2' },
    ])
  })
  it('ignora los comentarios (el latido) y los bloques sin datos ni nombre', () => {
    expect(leer(':ping\n\n', ':ping\n\n')).toEqual([])
  })
  it('sin nombre, el evento es «message» (como EventSource); quita un espacio tras los dos puntos', () => {
    expect(leer('data: hola\n\n')).toEqual([{ evento: 'message', datos: 'hola' }])
  })
})
```

- [ ] **Step 3: Ejecutar y ver que falla**

Run: `npx vitest run src/shared/api/sse.test.ts`
Expected: FAIL («Failed to resolve import "./sse"»).

- [ ] **Step 4: Implementar**

```ts
/** Un evento del canal de avisos (spec avisos en directo §4.1). */
export type EventoSse = { evento: string; datos: string }

/**
 * Lector mínimo de text/event-stream por trozos (el cuerpo del fetch llega partido por donde quiera la red): líneas
 * `event:` y `data:` hasta la línea en blanco; los comentarios (`:ping`, el latido del servidor) y los bloques vacíos no
 * dan evento. Sin nombre, «message», como EventSource.
 */
export function crearLectorSse(alEvento: (e: EventoSse) => void): (trozo: string) => void {
  let resto = ''
  let evento = ''
  let datos: string[] = []
  let hayCampos = false

  function linea(l: string) {
    if (l === '') {
      if (hayCampos) alEvento({ evento: evento || 'message', datos: datos.join('\n') })
      evento = ''
      datos = []
      hayCampos = false
      return
    }
    if (l.startsWith(':')) return
    const i = l.indexOf(':')
    const campo = i === -1 ? l : l.slice(0, i)
    let valor = i === -1 ? '' : l.slice(i + 1)
    if (valor.startsWith(' ')) valor = valor.slice(1)
    if (campo === 'event') {
      evento = valor
      hayCampos = true
    } else if (campo === 'data') {
      datos.push(valor)
      hayCampos = true
    }
  }

  return (trozo: string) => {
    resto += trozo
    const lineas = resto.split(/\r\n|\n|\r/)
    resto = lineas.pop() ?? ''
    lineas.forEach(linea)
  }
}
```

- [ ] **Step 5: Ejecutar y ver que pasa**

Run: `npx vitest run src/shared/api/sse.test.ts`
Expected: PASS (5 tests).

- [ ] **Step 6: Commit**

```bash
git add src/shared/api/sse.ts src/shared/api/sse.test.ts
git commit -m "feat(avisos): lector de SSE por trozos para el canal de avisos (0.9.50)"
```

---

### Task 5: Web — canal de avisos (conexión, reconexión y estado)

**Files:**
- Create: `gestion-reparaciones-web/src/shared/api/avisosEnDirecto.ts`
- Test: `gestion-reparaciones-web/src/shared/api/avisosEnDirecto.test.ts`
- Modify: `gestion-reparaciones-web/src/test/server.ts` (handler por defecto de `/api/eventos`)

**Interfaces:**
- Consumes: `crearLectorSse` (Task 4); `tokenDeEstaPestana`, `esSesionDeEstaPestana` (`@/shared/session/storage`); `crearStore`, `useStore` (`@/shared/lib/store`).
- Produces:
  - `type EstadoCanal = 'conectado' | 'desconectado' | 'apagado'`
  - `estadoCanal: Store<EstadoCanal>` (inicial `'desconectado'`), `useCanalConectado(): boolean`
  - `avisosTaller: Store<number>` (sube con cada `taller-cambiado` y con cada reconexión)
  - `ESPERAS_MS = [0, 1000, 2000, 5000, 10000, 30000]`
  - `abrirCanal(opciones: { alAviso: () => void; esperar?: (ms: number, signal: AbortSignal) => Promise<void> }): () => void` (devuelve el cierre)

- [ ] **Step 1: Handler por defecto en `src/test/server.ts`**

Añadir dentro de `setupServer(` (con su comentario):

```ts
  // 0.9.50: el shell abre el canal de avisos del taller en cualquier vista con sesión. Por defecto, apagado (204): el canal
  // no reintenta y el taller sigue con el sondeo de siempre, así que no altera lo que comprueban los demás tests.
  http.get('*/api/eventos', () => new HttpResponse(null, { status: 204 })),
```

- [ ] **Step 2: Escribir el test que falla**

```ts
import { HttpResponse, http } from 'msw'
import { afterEach, describe, expect, it, vi } from 'vitest'
import { server } from '@/test/server'
import { adoptarSesionGuardada, guardarSesion } from '@/shared/session/storage'
import { reportarExito, estaConectado } from './conexion'
import { abrirCanal, avisosTaller, estadoCanal } from './avisosEnDirecto'
import { SESION_TECNICO } from '@/test/sesiones'

const codificar = new TextEncoder()

/** Respuesta SSE con estos trozos; `abierta` deja el flujo sin cerrar (como el servidor real entre avisos). */
function flujo(trozos: string[], { abierta = false } = {}) {
  const cuerpo = new ReadableStream<Uint8Array>({
    start(c) {
      trozos.forEach((t) => c.enqueue(codificar.encode(t)))
      if (!abierta) c.close()
    },
  })
  return new HttpResponse(cuerpo, { headers: { 'Content-Type': 'text/event-stream' } })
}

function conSesion() {
  guardarSesion(SESION_TECNICO)
  adoptarSesionGuardada()
}

let cerrar: (() => void) | undefined
afterEach(() => {
  cerrar?.()
  cerrar = undefined
  reportarExito()
})

describe('abrirCanal', () => {
  it('manda el token de la pestaña y avisa con cada taller-cambiado', async () => {
    conSesion()
    let cabecera: string | null = null
    server.use(http.get('*/api/eventos', ({ request }) => {
      cabecera = request.headers.get('Authorization')
      return flujo([':ping\n\n', 'event:taller-cambiado\ndata:\n\n', 'event:taller-cambiado\ndata:\n\n'], { abierta: true })
    }))
    const alAviso = vi.fn()
    cerrar = abrirCanal({ alAviso })
    await vi.waitFor(() => expect(alAviso).toHaveBeenCalledTimes(2))
    expect(cabecera).toBe(`Bearer ${SESION_TECNICO.token}`)
    expect(estadoCanal.get()).toBe('conectado')
  })

  it('al cerrarse el flujo reconecta sin esperar y la reconexión cuenta como aviso', async () => {
    conSesion()
    let conexiones = 0
    server.use(http.get('*/api/eventos', () => {
      conexiones++
      return flujo([], { abierta: conexiones > 1 })
    }))
    const alAviso = vi.fn()
    const esperas: number[] = []
    cerrar = abrirCanal({ alAviso, esperar: async (ms) => { esperas.push(ms) } })
    await vi.waitFor(() => expect(conexiones).toBe(2))
    await vi.waitFor(() => expect(alAviso).toHaveBeenCalledTimes(1))
    expect(esperas).toEqual([0])
  })

  it('ante errores espera cada vez más, hasta 30 s', async () => {
    conSesion()
    let conexiones = 0
    server.use(http.get('*/api/eventos', () => {
      conexiones++
      return conexiones < 8 ? new HttpResponse(null, { status: 502 }) : flujo([], { abierta: true })
    }))
    const esperas: number[] = []
    cerrar = abrirCanal({ alAviso: vi.fn(), esperar: async (ms) => { esperas.push(ms) } })
    await vi.waitFor(() => expect(estadoCanal.get()).toBe('conectado'))
    expect(esperas).toEqual([0, 1000, 2000, 5000, 10000, 30000, 30000])
  })

  it.each([204, 401, 403, 404])('con %i no reintenta y queda apagado', async (status) => {
    conSesion()
    let conexiones = 0
    server.use(http.get('*/api/eventos', () => {
      conexiones++
      return new HttpResponse(null, { status })
    }))
    cerrar = abrirCanal({ alAviso: vi.fn(), esperar: async () => {} })
    await vi.waitFor(() => expect(estadoCanal.get()).toBe('apagado'))
    expect(conexiones).toBe(1)
  })

  it('un fallo del canal no enciende el banner de conexión', async () => {
    conSesion()
    server.use(http.get('*/api/eventos', () => HttpResponse.error()))
    let intentos = 0
    cerrar = abrirCanal({ alAviso: vi.fn(), esperar: async () => { intentos++ } })
    await vi.waitFor(() => expect(intentos).toBeGreaterThan(1))
    expect(estaConectado()).toBe(true)
  })

  it('sin sesión en la pestaña no conecta', async () => {
    const pedido = vi.fn()
    server.use(http.get('*/api/eventos', () => { pedido(); return flujo([]) }))
    cerrar = abrirCanal({ alAviso: vi.fn() })
    await new Promise((r) => setTimeout(r, 20))
    expect(pedido).not.toHaveBeenCalled()
    expect(estadoCanal.get()).toBe('apagado')
  })

  it('avisosTaller empieza en 0', () => {
    expect(avisosTaller.get()).toBe(0)
  })
})
```

Antes de ejecutarlo, comprobar cómo se llaman las sesiones de prueba (`grep -rn "export const SESION_" src/test`) y ajustar el import de `SESION_TECNICO` a la constante y el fichero reales (las usa `renderConProviders`).

- [ ] **Step 3: Ejecutar y ver que falla**

Run: `npx vitest run src/shared/api/avisosEnDirecto.test.ts`
Expected: FAIL («Failed to resolve import "./avisosEnDirecto"»).

- [ ] **Step 4: Implementar**

```ts
import { crearStore, useStore } from '@/shared/lib/store'
import { esSesionDeEstaPestana, tokenDeEstaPestana } from '@/shared/session/storage'
import { crearLectorSse } from './sse'

/**
 * Canal de avisos en directo del taller (spec 2026-11-30 §4.1). Una conexión por pestaña a GET /api/eventos con `fetch`
 * directo y el token de ESTA pestaña: ni EventSource (no admite cabeceras) ni el cliente de la API (su límite de 15 s
 * cortaría el canal; ese límite sigue intacto para todo lo demás). No informa al banner de conexión: lo gobiernan las
 * peticiones normales.
 */

export type EstadoCanal = 'conectado' | 'desconectado' | 'apagado'

export const RUTA_EVENTOS = '/api/eventos'
export const EVENTO_TALLER = 'taller-cambiado'
/** Espera antes de cada reintento: la primera, inmediata; tope de 30 s. Un cierre normal (los 10 min del servidor) vuelve
 *  a la primera. */
export const ESPERAS_MS = [0, 1000, 2000, 5000, 10000, 30000]

/** Origen de la API: vacío en producción (misma origin); absoluto en los tests (el fetch de jsdom no admite rutas
 *  relativas), como `baseUrl` de client.ts. */
const ORIGEN = import.meta.env.MODE === 'test' ? 'http://localhost' : ''

export const estadoCanal = crearStore<EstadoCanal>('desconectado')
/** Sube con cada «taller-cambiado» y con cada reconexión (por si se perdió alguno). Lo escuchan las vistas que no pueden
 *  recargar a cualquier hora (Asignaciones y su congelado D4). */
export const avisosTaller = crearStore<number>(0)

export function useCanalConectado(): boolean {
  return useStore(estadoCanal)[0] === 'conectado'
}

/** Sin estos, no hay canal hasta la próxima sesión o recarga: 204 = apagado por el interruptor; 404 = servidor anterior;
 *  401/403 = sin sesión válida (la caducidad la gestiona la siguiente petición normal). */
const SIN_REINTENTO = new Set([204, 401, 403, 404])

function esperaPorDefecto(ms: number, signal: AbortSignal): Promise<void> {
  return new Promise((resolve) => {
    if (ms === 0 || signal.aborted) return resolve()
    const t = setTimeout(resolve, ms)
    signal.addEventListener('abort', () => { clearTimeout(t); resolve() }, { once: true })
  })
}

export function abrirCanal({ alAviso, esperar = esperaPorDefecto }: {
  alAviso: () => void
  esperar?: (ms: number, signal: AbortSignal) => Promise<void>
}): () => void {
  const control = new AbortController()
  const { signal } = control

  const avisar = () => {
    avisosTaller.set((n) => n + 1)
    alAviso()
  }

  async function bucle() {
    let fallos = 0
    let conectadoAntes = false
    while (!signal.aborted) {
      const token = tokenDeEstaPestana()
      if (!token || !esSesionDeEstaPestana()) {
        estadoCanal.set('apagado')
        return
      }
      let cerradoBien = false
      try {
        const res = await fetch(`${ORIGEN}${RUTA_EVENTOS}`, {
          headers: { Authorization: `Bearer ${token}`, Accept: 'text/event-stream' },
          cache: 'no-store',
          signal,
        })
        if (SIN_REINTENTO.has(res.status)) {
          estadoCanal.set('apagado')
          return
        }
        if (res.ok && res.body) {
          estadoCanal.set('conectado')
          fallos = 0
          if (conectadoAntes) avisar()
          conectadoAntes = true
          const lector = crearLectorSse((e) => { if (e.evento === EVENTO_TALLER) avisar() })
          const texto = new TextDecoder()
          const reader = res.body.getReader()
          for (;;) {
            const { done, value } = await reader.read()
            if (done) break
            lector(texto.decode(value, { stream: true }))
          }
          cerradoBien = true
        }
      } catch {
        // red caída, backend reiniciándose o cierre al desmontar: se decide abajo
      }
      if (signal.aborted) return
      estadoCanal.set('desconectado')
      const espera = cerradoBien ? ESPERAS_MS[0] : ESPERAS_MS[Math.min(fallos, ESPERAS_MS.length - 1)]
      if (!cerradoBien) fallos++
      await esperar(espera, signal)
    }
  }

  void bucle()
  return () => {
    control.abort()
    estadoCanal.set('desconectado')
  }
}
```

Nota: con un 502 el primer reintento espera `ESPERAS_MS[0]` (0) y luego 1 s, 2 s, 5 s, 10 s, 30 s, 30 s…, que es lo que comprueba el test.

- [ ] **Step 5: Ejecutar y ver que pasa**

Run: `npx vitest run src/shared/api/avisosEnDirecto.test.ts`
Expected: PASS (10 casos).

- [ ] **Step 6: Commit**

```bash
git add src/shared/api/avisosEnDirecto.ts src/shared/api/avisosEnDirecto.test.ts src/test/server.ts
git commit -m "feat(avisos): canal de avisos del taller con fetch y el token de la pestana, reconexion y estado"
```

---

### Task 6: Web — ritmo del taller y recarga con congelado

**Files:**
- Modify: `gestion-reparaciones-web/src/shared/api/refresco.ts`, test `src/shared/api/refresco.test.tsx`
- Create: `gestion-reparaciones-web/src/shared/lib/useRecargaPorAviso.ts`, test `src/shared/lib/useRecargaPorAviso.test.tsx`

**Interfaces:**
- Consumes: `useCanalConectado`, `avisosTaller`, `estadoCanal` (Task 5); `useConexion` (`./conexion`).
- Produces: `INTERVALO_RESPALDO_MS = 300_000`; `useIntervaloRefrescoTaller(activo = true, conectadoMs = INTERVALO_CONECTADO_MS): number | false`; `useRecargaPorAviso(recargar: () => void, activo: boolean, opciones?: { diferir?: boolean }): void`.

- [ ] **Step 1: Escribir los tests que fallan**

Añadir a `src/shared/api/refresco.test.tsx` (con los imports que falten: `estadoCanal` de `./avisosEnDirecto`, `act` y `renderHook` de `@testing-library/react`, `reportarFallo`/`reportarExito` de `./conexion`):

```tsx
describe('useIntervaloRefrescoTaller', () => {
  it('5 min con el canal conectado, 60 s sin él y 5 s con el banner', () => {
    const { result, rerender } = renderHook(() => useIntervaloRefrescoTaller())
    expect(result.current).toBe(60_000)
    act(() => estadoCanal.set('conectado'))
    rerender()
    expect(result.current).toBe(INTERVALO_RESPALDO_MS)
    act(() => reportarFallo())
    rerender()
    expect(result.current).toBe(5_000)
    act(() => reportarExito())
  })
  it('respeta el ritmo propio sin canal (panel de carga, 30 s) y el apagado', () => {
    expect(renderHook(() => useIntervaloRefrescoTaller(true, INTERVALO_CARGA_MS)).result.current).toBe(30_000)
    expect(renderHook(() => useIntervaloRefrescoTaller(false)).result.current).toBe(false)
  })
})
```

`src/shared/lib/useRecargaPorAviso.test.tsx`:

```tsx
import { act, renderHook } from '@testing-library/react'
import { describe, expect, it, vi } from 'vitest'
import { avisosTaller } from '@/shared/api/avisosEnDirecto'
import { useRecargaPorAviso } from './useRecargaPorAviso'

const aviso = () => act(() => avisosTaller.set((n) => n + 1))

describe('useRecargaPorAviso', () => {
  it('activo: recarga con cada aviso, no al montarse', () => {
    const recargar = vi.fn()
    renderHook(() => useRecargaPorAviso(recargar, true))
    expect(recargar).not.toHaveBeenCalled()
    aviso()
    aviso()
    expect(recargar).toHaveBeenCalledTimes(2)
  })
  it('congelado: guarda el aviso y recarga UNA vez al descongelarse', () => {
    const recargar = vi.fn()
    const { rerender } = renderHook(({ activo }) => useRecargaPorAviso(recargar, activo), { initialProps: { activo: false } })
    aviso()
    aviso()
    expect(recargar).not.toHaveBeenCalled()
    rerender({ activo: true })
    expect(recargar).toHaveBeenCalledTimes(1)
    rerender({ activo: true })
    expect(recargar).toHaveBeenCalledTimes(1)
  })
  it('sin diferir: lo que llega inactivo se descarta', () => {
    const recargar = vi.fn()
    const { rerender } = renderHook(({ activo }) => useRecargaPorAviso(recargar, activo, { diferir: false }), { initialProps: { activo: false } })
    aviso()
    rerender({ activo: true })
    expect(recargar).not.toHaveBeenCalled()
  })
})
```

- [ ] **Step 2: Ejecutar y ver que fallan**

Run: `npx vitest run src/shared/api/refresco.test.tsx src/shared/lib/useRecargaPorAviso.test.tsx`
Expected: FAIL (no existen `useIntervaloRefrescoTaller`, `INTERVALO_RESPALDO_MS` ni `useRecargaPorAviso`).

- [ ] **Step 3: Implementar el ritmo en `refresco.ts`**

Añadir el import `import { useCanalConectado } from './avisosEnDirecto'` y:

```ts
/** Spec avisos en directo §4.4: con el canal de avisos conectado, las listas del taller solo sondean de respaldo. */
export const INTERVALO_RESPALDO_MS = 300_000

/** Como useIntervaloRefresco, para las consultas del TALLER: con el canal conectado, 5 min; sin canal, `conectadoMs` (60 s,
 *  o 30 s el panel de carga), como siempre; con el banner, 5 s. El resto de la app sigue con useIntervaloRefresco. */
export function useIntervaloRefrescoTaller(activo = true, conectadoMs = INTERVALO_CONECTADO_MS): number | false {
  const conectado = useConexion()
  const canal = useCanalConectado()
  if (!activo) return false
  if (!conectado) return INTERVALO_DESCONECTADO_MS
  return canal ? INTERVALO_RESPALDO_MS : conectadoMs
}
```

- [ ] **Step 4: Implementar `useRecargaPorAviso`**

```ts
import { useEffect, useRef } from 'react'
import { avisosTaller } from '@/shared/api/avisosEnDirecto'
import { useStore } from './store'

/**
 * Recarga con cada aviso del canal del taller, pero solo con `activo` (spec avisos en directo §4.3). Para las vistas que
 * congelan su sondeo (Asignaciones, D4): un aviso con un menú o un diálogo abiertos se guarda y recarga UNA vez al
 * cerrarse. `diferir: false` lo descarta en vez de guardarlo (el contador del lateral dentro de Asignaciones: manda la
 * vista). `recargar` puede cambiar de identidad entre renders: se usa siempre la última.
 */
export function useRecargaPorAviso(recargar: () => void, activo: boolean, { diferir = true }: { diferir?: boolean } = {}) {
  const [avisos] = useStore(avisosTaller)
  const visto = useRef(avisos)
  const pendiente = useRef(false)
  const ultima = useRef(recargar)
  ultima.current = recargar

  useEffect(() => {
    const nuevo = avisos !== visto.current
    visto.current = avisos
    if (activo) {
      if (nuevo || pendiente.current) {
        pendiente.current = false
        ultima.current()
      }
    } else if (nuevo && diferir) {
      pendiente.current = true
    }
  }, [avisos, activo, diferir])
}
```

- [ ] **Step 5: Ejecutar y ver que pasan**

Run: `npx vitest run src/shared/api/refresco.test.tsx src/shared/lib/useRecargaPorAviso.test.tsx`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add src/shared/api/refresco.ts src/shared/api/refresco.test.tsx src/shared/lib/useRecargaPorAviso.ts src/shared/lib/useRecargaPorAviso.test.tsx
git commit -m "feat(avisos): ritmo de respaldo de 5 min en el taller con el canal conectado y recarga por aviso con congelado"
```

---

### Task 7: Web — montar el canal y recargar el taller

**Files:**
- Create: `gestion-reparaciones-web/src/modules/taller/avisos/AvisosTaller.tsx`, test `src/modules/taller/avisos/AvisosTaller.test.tsx`
- Modify: `gestion-reparaciones-web/src/app/shell/AppLayout.tsx`
- Modify: `gestion-reparaciones-web/src/modules/taller/api.ts` (`useHistorial`, `useAsignaciones`, `useContadoresPendientes`)
- Modify: `gestion-reparaciones-web/src/modules/taller/asignaciones/api.ts` (`useAsignacionesTodas`, `useTotalAsignaciones`, `useCargaTecnicos`)
- Modify: `gestion-reparaciones-web/src/modules/taller/notificaciones/api.ts` (`useContadorNotificaciones`, `useSolicitudesPanel`)

**Interfaces:**
- Consumes: `abrirCanal` (Task 5), `useIntervaloRefrescoTaller`, `useRecargaPorAviso` (Task 6); claves `claveAsignaciones`, `claveHistorial`, `CLAVE_CONTADORES` (`../api`), `CLAVE_NOTIF` (`../formulario/api`), `CLAVE_CARGA_TECNICOS` (`@/shared/api/cargaTecnicos`).
- Produces: `CLAVES_TALLER_EN_DIRECTO`, `recargarTaller(qc: QueryClient): void`, componente `AvisosTaller` (sin props, devuelve `null`).

- [ ] **Step 1: Escribir el test que falla**

```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query'
import { render, waitFor } from '@testing-library/react'
import { describe, expect, it, vi } from 'vitest'
import { claveAsignaciones, claveHistorial } from '../api'
import { recargarTaller } from './AvisosTaller'

function Lista({ clave, fn }: { clave: readonly unknown[]; fn: () => Promise<number> }) {
  useQuery({ queryKey: clave, queryFn: fn })
  return null
}

describe('recargarTaller', () => {
  it('vuelve a pedir las listas del taller montadas y no las que no lo están', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } })
    const glass = vi.fn(async () => 1)
    const pedidos = vi.fn(async () => 1)
    qc.setQueryData([...claveHistorial('PULIDO')], 0) // en caché, sin observador
    render(
      <QueryClientProvider client={qc}>
        <Lista clave={[...claveAsignaciones('GLASS'), 'propio']} fn={glass} />
        <Lista clave={['pedidos', 'filas']} fn={pedidos} />
      </QueryClientProvider>,
    )
    await waitFor(() => expect(glass).toHaveBeenCalledTimes(1))
    recargarTaller(qc)
    await waitFor(() => expect(glass).toHaveBeenCalledTimes(2))
    expect(pedidos).toHaveBeenCalledTimes(1)
    expect(qc.getQueryState([...claveHistorial('PULIDO')])?.isInvalidated).toBe(true)
  })

  it('no toca la tabla unificada de Asignaciones (va por useRecargaPorAviso)', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } })
    const todas = vi.fn(async () => 1)
    render(
      <QueryClientProvider client={qc}>
        <Lista clave={['asignaciones', 'todas']} fn={todas} />
      </QueryClientProvider>,
    )
    await waitFor(() => expect(todas).toHaveBeenCalledTimes(1))
    recargarTaller(qc)
    await new Promise((r) => setTimeout(r, 20))
    expect(todas).toHaveBeenCalledTimes(1)
  })
})
```

Ojo con el segundo caso: `claveAsignaciones(tipo)` es `['asignaciones', tipo]`, prefijo de `['asignaciones', 'REPARACION', …]`, y **no** casa con `['asignaciones', 'todas']`; el test lo fija.

- [ ] **Step 2: Ejecutar y ver que falla**

Run: `npx vitest run src/modules/taller/avisos/AvisosTaller.test.tsx`
Expected: FAIL («Failed to resolve import "./AvisosTaller"»).

- [ ] **Step 3: Implementar `AvisosTaller.tsx`**

```tsx
import { useQueryClient, type QueryClient } from '@tanstack/react-query'
import { useEffect } from 'react'
import { abrirCanal } from '@/shared/api/avisosEnDirecto'
import { CLAVE_CARGA_TECNICOS } from '@/shared/api/cargaTecnicos'
import { CLAVE_CONTADORES, claveAsignaciones, claveHistorial } from '../api'
import { CLAVE_NOTIF } from '../formulario/api'

/** Lo que se recarga con cada «taller-cambiado» (spec avisos en directo §4.2). NO va la tabla unificada de Asignaciones
 *  (['asignaciones','todas']): respeta su congelado D4 con useRecargaPorAviso. Tampoco las cargas del formulario. */
export const CLAVES_TALLER_EN_DIRECTO: readonly (readonly unknown[])[] = [
  claveAsignaciones('REPARACION'), claveAsignaciones('GLASS'), claveAsignaciones('PULIDO'), CLAVE_CONTADORES,
  claveHistorial('REPARACION'), claveHistorial('GLASS'), claveHistorial('PULIDO'), CLAVE_NOTIF, CLAVE_CARGA_TECNICOS,
]

/** TanStack solo vuelve a pedir lo que tiene observadores; lo demás queda viejo y se pide al volver a ello.
 *  `cancelRefetch: false`: si ya hay una recarga en marcha (p. ej. la de una acción propia), se aprovecha. */
export function recargarTaller(qc: QueryClient) {
  for (const queryKey of CLAVES_TALLER_EN_DIRECTO) void qc.invalidateQueries({ queryKey }, { cancelRefetch: false })
}

/** Abre el canal de avisos mientras hay sesión (va en el shell, AppLayout) y lo cierra al salir. */
export function AvisosTaller() {
  const qc = useQueryClient()
  useEffect(() => abrirCanal({ alAviso: () => recargarTaller(qc) }), [qc])
  return null
}
```

- [ ] **Step 4: Montarlo en `AppLayout.tsx`**

Import `import { AvisosTaller } from '@/modules/taller/avisos/AvisosTaller'` y, junto a `<VigilanciaInactividad />`:

```tsx
      {/* 0.9.50: el canal de avisos en directo del taller (solo con sesión, como la vigilancia). */}
      <AvisosTaller />
```

- [ ] **Step 5: Las consultas del taller usan el ritmo del taller**

- `src/modules/taller/api.ts`: en `useHistorial`, `useAsignaciones` y `useContadoresPendientes`, cambiar `useIntervaloRefresco(` por `useIntervaloRefrescoTaller(` (mismos argumentos) y el import a `import { useIntervaloRefrescoTaller } from '@/shared/api/refresco'`.
- `src/modules/taller/notificaciones/api.ts`: lo mismo en `useContadorNotificaciones` y `useSolicitudesPanel` (la consulta de componentes gestionados, `CLAVE_NOTIF_COMPONENTES`, se queda con `useIntervaloRefresco`: es de Almacén).
- `src/modules/taller/asignaciones/api.ts`:

```ts
import { INTERVALO_CARGA_MS, useIntervaloRefrescoTaller } from '@/shared/api/refresco'
import { useRecargaPorAviso } from '@/shared/lib/useRecargaPorAviso'

export function useAsignacionesTodas({ activo = true }: { activo?: boolean } = {}) {
  const intervalo = useIntervaloRefrescoTaller(activo)
  const consulta = useQuery({
    queryKey: CLAVE_ASIGNACIONES_TODAS,
    queryFn: pedirTodas,
    refetchInterval: intervalo,
    refetchOnWindowFocus: activo,
  })
  // Spec avisos en directo §4.3: un aviso con algo abierto (D4) espera a que se cierre.
  useRecargaPorAviso(() => void consulta.refetch(), activo)
  return consulta
}

export function useTotalAsignaciones({ sondea }: { sondea: boolean }) {
  const intervalo = useIntervaloRefrescoTaller(sondea)
  const consulta = useQuery({
    queryKey: CLAVE_ASIGNACIONES_TODAS,
    queryFn: pedirTodas,
    select: (filas) => filas.length,
    refetchInterval: intervalo,
    refetchOnWindowFocus: sondea,
    meta: { sinCapa: true },
  })
  // Fuera de Asignaciones el contador se pone al día con cada aviso; dentro manda la vista (no se guarda nada).
  useRecargaPorAviso(() => void consulta.refetch(), sondea, { diferir: false })
  return consulta
}
```

(conservar los comentarios JSDoc existentes de las dos funciones y añadir una línea sobre los avisos). En `useCargaTecnicos`, `useIntervaloRefresco(habilitada, INTERVALO_CARGA_MS)` → `useIntervaloRefrescoTaller(habilitada, INTERVALO_CARGA_MS)`.

Comprobar que no queda ninguna consulta del taller con el ritmo viejo:

Run: `grep -rn "useIntervaloRefresco(" src/modules/taller | grep -v test`
Expected: solo la de `CLAVE_NOTIF_COMPONENTES` en `notificaciones/api.ts`.

- [ ] **Step 6: Test de Asignaciones con menú abierto**

Añadir a `src/modules/taller/asignaciones/AsignacionesPage.test.tsx` (siguiendo cómo ese fichero monta la vista y abre el menú contextual; `avisosTaller` de `@/shared/api/avisosEnDirecto`):

```tsx
it('un aviso con el menú abierto no recarga; al cerrarlo, sí (D4)', async () => {
  let pedidas = 0
  server.use(http.get('*/api/reparaciones/asignaciones', () => { pedidas++; return HttpResponse.json([fila]) }))
  abrir(SESION_SUPER)
  await screen.findByText(fila.idRep)
  const antes = pedidas
  fireEvent.contextMenu(screen.getByText(fila.idRep))
  await screen.findAllByRole('menuitem')
  act(() => avisosTaller.set((n) => n + 1))
  await new Promise((r) => setTimeout(r, 20))
  expect(pedidas).toBe(antes)
  fireEvent.keyDown(document.activeElement ?? document.body, { key: 'Escape' })
  await waitFor(() => expect(pedidas).toBe(antes + 1))
})
```

Usar los helpers reales del fichero (`abrir`, la fila de ejemplo, la constante de sesión del supertécnico) en vez de los nombres de este ejemplo si difieren.

- [ ] **Step 7: Ejecutar la batería de la web**

Run: `npm run typecheck && npm run lint && npm test`
Expected: sin errores; todos los tests en verde (los que montan `AppLayout` reciben el 204 por defecto de `/api/eventos`).

- [ ] **Step 8: Commit**

```bash
git add src/modules/taller/avisos src/app/shell/AppLayout.tsx src/modules/taller/api.ts src/modules/taller/asignaciones/api.ts src/modules/taller/asignaciones/AsignacionesPage.test.tsx src/modules/taller/notificaciones/api.ts
git commit -m "feat(avisos): el taller recarga en directo con cada aviso (Asignaciones respeta D4) y sondea cada 5 min con el canal"
```

---

### Task 8: nginx, contrato, versión y CHANGELOG

**Files:**
- Modify: `gestion-reparaciones-web/deploy/nginx/default.conf`
- Modify: `gestion-reparaciones-web/api/openapi.json`, `gestion-reparaciones-web/src/shared/api/schema.d.ts`
- Modify: `gestion-reparaciones-web/package.json`, `package-lock.json`, `CHANGELOG.md`

- [ ] **Step 1: Ruta del canal en nginx**

En `deploy/nginx/default.conf`, **antes** de `location /api/ {`:

```nginx
    # 0.9.50, avisos en directo del taller (SSE): sin buffer para que cada aviso salga al instante, HTTP/1.1 hacia el
    # backend para mantener la conexion y lectura de hasta 15 min (el backend cierra a los 10; la web reconecta).
    location = /api/eventos {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 15m;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
```

Comprobar la sintaxis (Docker Desktop en el PC):

Run: `docker run --rm -v "$PWD/deploy/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro" --add-host backend:127.0.0.1 nginx:alpine nginx -t 2>&1 | tail -3`
Expected: `syntax is ok` (si se queja solo de los certificados de `/etc/letsencrypt`, es esperable fuera de la VM: comprobar que no hay otro error).

- [ ] **Step 2: Contrato y tipos**

Con el servidor de la rama en `target/openapi.json` (Task 3, `mvn test`):

Run: `npm run api:types` (si el script pide el servidor levantado, usar el `target/openapi.json`: copiarlo a `api/openapi.json` y `npm run api:types:offline`).
Expected: `api/openapi.json` y `schema.d.ts` con `/api/eventos`; `npm run typecheck` en verde.

- [ ] **Step 3: Versión y CHANGELOG**

`npm version 0.9.50 --no-git-tag-version` y, en `CHANGELOG.md`, arriba, siguiendo el formato de la entrada de la 0.9.49:

```markdown
## 0.9.50 — avisos en directo en el taller

- Lo que hace otra persona en el taller (cerrar una asignación, entregar a glass, asignar, solicitudes…) aparece en 1-2 s
  en Pendientes, Asignaciones, Historiales, la campana y el panel de carga, sin pulsar F5.
- Asignaciones sigue sin moverse con un menú, un desplegable o una ventana abiertos: se pone al día al cerrarlos.
- Con los avisos conectados, las listas del taller solo se recargan solas cada 5 min de respaldo (antes, cada minuto).
- El contador de Asignaciones del lateral baja al momento al cerrar o entregar desde Pendientes.
```

- [ ] **Step 4: Batería completa y commit**

Run: `npm run typecheck && npm run lint && npm test`
Expected: verde.

```bash
git add deploy/nginx/default.conf api/openapi.json src/shared/api/schema.d.ts package.json package-lock.json CHANGELOG.md
git commit -m "chore: version 0.9.50 (avisos en directo en el taller), nginx con la ruta del canal y contrato al dia"
```

---

### Task 9: Revisión, preprod y guiones

**Files:**
- Create: `C:\Users\dev\Documents\Apuntes\preprod\v0950-preprod.md`
- Create: `C:\Users\dev\Documents\Apuntes\prod-v0950.md`
- Modify: `C:\Users\dev\Documents\Apuntes\mantenimiento-vm-prod\README.md` (registro), `C:\Users\dev\Documents\Apuntes\plan-futuro.md` (marcar al cerrar)

- [ ] **Step 1: Revisión de código** de las dos ramas (`superpowers:requesting-code-review`) y arreglar lo que salga.

- [ ] **Step 2: Pedir confirmación al usuario** para merge `--no-ff` a `main`, push y tags `v0.9.50` en servidor y web (con `git fetch` antes: puede haber sesiones en paralelo).

- [ ] **Step 3: Guion de preprod** `Apuntes/preprod/v0950-preprod.md`, con el formato de los anteriores (`preprod/v09485-preprod.md`): cada bloque empieza comprobando que **no** es producción (`backup-erp.sh` ausente); build en primer plano con el aviso «~2 min sin salida»; `docker exec` sin `-i` (nunca `docker compose exec -T` en bloques pegados). Pruebas E2E con datos sintéticos por API (cuentas de `~/.env.e2e`) y limpieza:
  1. Playwright con Pendientes de glass abierto; otra sesión entrega a glass por la API; la fila cambia en < 3 s sin recargar.
  2. Asignaciones con el menú contextual abierto: un cambio por API no recarga; al cerrar el menú, sí.
  3. `docker compose restart backend` con la pantalla abierta: reconecta y recarga.
  4. `AVISOS_EN_DIRECTO_ACTIVO=false` en el compose + `up -d --no-deps backend`: `GET /api/eventos` responde 204, el taller sondea cada 60 s, sin errores en pantalla; volver a `true`.
  5. `docker stats --no-stream` antes y después de 5 pestañas abiertas: el backend no se dispara.
  6. `grep eventos /var/log/nginx/erp.error.log` dentro del contenedor (sin errores) y borrado de los datos de prueba.

- [ ] **Step 4: Guion de producción** `Apuntes/prod-v0950.md`, con el formato de `prod-v09485.md`: bloque P1 dentro de `if [ -x /usr/local/sbin/backup-erp.sh ]`, copia, comprobación de commits esperados (`@@SRVMAIN@@`/`@@WEBMAIN@@` a rellenar tras el merge), `docker compose up -d --build --no-deps backend nginx` en primer plano, versión 0.9.50 en `version.json` y una comprobación del canal desde dentro de nginx:

```bash
  echo "canal sin token (esperado 403):"; docker exec reparaciones-nginx-1 wget -q -S -O - http://backend:8080/api/eventos 2>&1 | grep -E "HTTP/" | head -1
```

Vuelta atrás: el interruptor (`AVISOS_EN_DIRECTO_ACTIVO=false` y `docker compose up -d --no-deps backend`) y, si no basta, los commits anteriores y rebuild. Verificación con el taller: alguien entrega a glass y se ve en otra pantalla sin F5. En horario (corte de segundos, sin migración).

- [ ] **Step 5: Al cerrar**, apuntar en el registro de `mantenimiento-vm-prod/README.md` y marcar `[x]` en `plan-futuro.md` (avisos en directo y contador del lateral); actualizar la memoria `project_mantenimiento_vm_avisos_directo`.
