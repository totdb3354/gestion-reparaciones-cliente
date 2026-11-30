# Avisos en directo en el taller (SSE) — diseño

Fecha: 30/11/2026 · Versión prevista: 0.9.50 (o la siguiente libre) · Repos: servidor, web (incluye `deploy/nginx`)

## 1. Problema

Los usuarios avisan de que, cuando alguien cierra una asignación o entrega un teléfono a glass, los demás tardan en verlo y
terminan pulsando F5.

El diagnóstico de producción del 30/11 (`Apuntes/mantenimiento-vm-prod/2026-11-30-diagnostico-lentitud.md`) descarta el
servidor:
- la VM está sana (load 0,2 con 8 CPU, 13 GB de memoria libres);
- MariaDB no tiene ni consultas lentas ni esperas;
- `erp.error.log` no tiene ningún `upstream timed out`;
- solo hubo 2 respuestas 499 en 30.000 peticiones.

La causa es el diseño de la web. Las listas del taller se refrescan **por sondeo cada 60 s** (`useIntervaloRefresco`,
calco del `Poller` del JavaFX) y al volver a la pestaña. En Asignaciones, además, el sondeo se congela mientras hay un menú,
un desplegable o un diálogo abiertos (D4 de la spec 3a). Un cambio hecho por otra persona tarda, por tanto, hasta 60 s en
verse, y más si la pantalla estaba congelada.

Ese sondeo es además más de la mitad del tráfico de la API. Entre las últimas 30.000 peticiones había 4.513
`/api/reparaciones/asignaciones`, 4.494 `/pendientes/contadores`, 1.953 `/glass/asignaciones`, 1.605
`/pulidos/asignaciones`…

## 2. Objetivo y alcance

**Objetivo.** Que un cambio del taller hecho por cualquier usuario aparezca en 1-2 s en las pantallas del taller de los
demás, sin pulsar F5 y sin aumentar la carga del servidor.

**Dentro del alcance (solo el taller):**
- Pendientes (A, AG, AP) y sus contadores;
- Asignaciones (la tabla unificada y su contador del lateral);
- los historiales R, G y P;
- la campana de solicitudes;
- el panel de carga de técnicos.

**Fuera del alcance:**
- Pedidos, Stock de teléfonos, Almacén y Gestión siguen como hoy;
- no se muestra ninguna señal visual del cambio (ni resaltado ni aviso): la lista simplemente se actualiza;
- los cambios que entran por las importaciones de NSYS (capacidad y color) no avisan; los cubre el sondeo de respaldo.

Decisiones del usuario (30/11):
- alcance A (solo el taller);
- sin señal visual (A);
- mecanismo SSE (opción 1, frente a «¿ha cambiado algo?» cada 5 s y frente a WebSocket).

## 3. Servidor

### 3.1 Canal `GET /api/eventos`

- **Sesión obligatoria**: pasa por `JwtAuthFilter` como el resto de `/api/`. Puede usarlo cualquier rol. Sin token
  válido no entra: 403 sin cabecera `Authorization` y 401 con un token inválido o caducado, como el resto de la API (ver
  `OpenApiContractTest`). La web trata los dos igual: no reintenta.
- **Respuesta**: `text/event-stream` con `SseEmitter` de Spring MVC. No se añade ninguna librería.
- **Latido**: cada **25 s** se envía un comentario SSE (`: ping`). Si el envío falla, el cliente se ha ido y el emisor se
  quita del registro.
- **Vida máxima de 10 min**: el servidor completa el emisor y el cliente vuelve a conectar al momento con su token vigente.
  Un usuario desactivado o con la sesión caducada recibe 401 en la reconexión y deja de escuchar.
- **El límite de 15 s por petición no cambia.** El canal no es una petición que se espera, y todas las demás peticiones
  siguen con su límite.
- **Interruptor** `AVISOS_EN_DIRECTO_ACTIVO` (propiedad `avisos.en-directo.activo`, por defecto `true`). Con `false`,
  `GET /api/eventos` responde **204** y nunca abre el flujo, y la web vuelve al sondeo de 60 s (§4.4).

### 3.2 Registro y emisión (`AvisosTaller`)

- Un `@Service` guarda los emisores abiertos en una colección concurrente.
- Ofrece `avisarCambio()` para avisar de un cambio. Se puede llamar desde cualquier hilo y no bloquea.
- **Agrupación**: lo que llegue en una ventana de **500 ms** produce **un único** evento `taller-cambiado`. Por ejemplo,
  asignar 20 trabajos de golpe envía un aviso, no veinte. El envío lo hace un planificador propio, nunca el hilo de la
  petición, para que un cliente lento no retrase ninguna respuesta.
- **El evento no lleva datos**: el nombre `taller-cambiado` y un `data` vacío. Ni ids ni usuario ni contenido; cada
  navegador sabe qué listas pedir.
- Un error al enviar a un emisor lo quita del registro sin afectar a los demás.

### 3.3 Quién avisa

**Filtro de peticiones** (un `OncePerRequestFilter` o un `HandlerInterceptor#afterCompletion`). Llama a `avisarCambio()`
cuando se cumplen las tres condiciones:
- el método es POST, PUT, PATCH o DELETE;
- la ruta empieza por una de las del taller:
  - `/api/reparaciones`, `/api/glass`, `/api/pulidos`, `/api/asignaciones`;
  - `/api/solicitudes`, `/api/solicitudes-stock`, `/api/reparacion-componentes`;
  - `/api/telefonos` (modelo, cliente y observación salen en las listas);
  - `/api/tecnicos` (activar un técnico o cambiar quién hace glass);
- la respuesta es 2xx.

Hay métodos de escritura que solo calculan (por ejemplo `POST /api/glass/prediccion`). Hacen que se avise sin haber cambio,
lo cual es inofensivo: un aviso de más es una recarga de más.

**Tareas programadas**: `UrgenteAutomaticoJob` (00:00, Madrid) llama a `avisarCambio()` al terminar, si ha marcado
alguna urgencia.

### 3.4 Pruebas del servidor

- **Filtro**: escribir en una ruta del taller con 2xx avisa. No avisan un GET, un 4xx o 5xx, ni una ruta que no es del
  taller (por ejemplo `/api/pedidos/...` o `/api/clientes`).
- **Agrupación**: N avisos dentro de 500 ms dan un único envío, y dos avisos separados por más de 500 ms dan dos.
- **Emisor caído**: se quita del registro y los demás siguen recibiendo.
- **Canal**: 401 sin token; 204 con el interruptor apagado; flujo abierto con el interruptor encendido.
- **Contexto**: `OpenApiContractTest` sigue arrancando, que es lo que detecta los fallos de arranque. Se regeneran
  `openapi.json` y los tipos de la web, aunque el canal se consume con `fetch` directo.

## 4. Web

### 4.1 Conexión (`shared/api/avisosEnDirecto.ts`)

- **Una conexión por pestaña.** La abre el shell con sesión (`AppLayout`) y la cierra al cerrar sesión o desmontarse.
- **Con `fetch` directo y lectura del cuerpo en *streaming***, con la cabecera `Authorization: Bearer
  <tokenDeEstaPestana()>`. No sirve `EventSource`, que no admite cabeceras. Tampoco sirve el cliente de la API: su
  `fetchConTimeout` de 15 s cortaría el canal. Antes de conectar se comprueba `esSesionDeEstaPestana()`, como hace el
  middleware `auth`.
- **Análisis mínimo** de SSE: líneas `event:` y `data:` hasta la línea en blanco. Los comentarios (`:`) se ignoran.
- **Reconexión** tras cierre normal, error o 5xx: inmediata la primera vez; después espera 1 s, 2 s, 5 s, 10 s y 30 s como
  máximo. Un cierre normal (la vida máxima de 10 min) reconecta sin espera.
- **Al reconectar** se lanzan las mismas recargas que con un aviso (§4.2), por si se perdió alguno mientras estaba caída.
- **401**: no se reintenta. La sesión caducada la gestiona el mecanismo de siempre en la siguiente petición normal.
- **204** (interruptor apagado) **o 404** (servidor anterior, sin canal): no se reintenta hasta la próxima sesión o recarga de la página. El taller se queda en el
  sondeo de 60 s.
- **No informa al banner de conexión** (`reportarFallo`/`reportarExito`). Ese banner lo siguen gobernando las peticiones
  normales, así que el canal no puede dar falsas alarmas.
- Expone un *store* con el **estado** del canal (`conectado` / `desconectado`) y un **contador de avisos** que sube con cada
  `taller-cambiado` y con cada reconexión.

### 4.2 Qué se recarga con cada aviso

Una función central, `alAvisoTaller(qc)`, llama a `invalidateQueries` con `cancelRefetch: false`, de modo que si una
recarga ya está en marcha se aprovecha en vez de cortarla. Invalida estas claves:
- `claveAsignaciones('REPARACION' | 'GLASS' | 'PULIDO')` y `CLAVE_CONTADORES`;
- `claveHistorial('REPARACION' | 'GLASS' | 'PULIDO')`;
- `CLAVE_NOTIF` (la campana) y `CLAVE_CARGA_TECNICOS`.

TanStack **solo vuelve a pedir las consultas con observadores activos**. Las que nadie está mirando se quedan marcadas como
viejas y se piden al volver a ellas.

**No se tocan:**
- las cargas del formulario (`OPCIONES_CARGA`, `staleTime: Infinity`);
- `CLAVE_ASIGNACIONES_TODAS`, que tiene su propio camino (§4.3).

### 4.3 Asignaciones y su congelado (D4)

`invalidateQueries` vuelve a pedir datos aunque el observador tenga el intervalo apagado, así que saltaría el congelado D4.
Por eso `CLAVE_ASIGNACIONES_TODAS` no pasa por §4.2:
- **`useAsignacionesTodas({ activo })`** escucha el contador de avisos. Si `activo` es verdadero, hace `refetch()`. Si no,
  apunta que hay un aviso pendiente, y cuando `activo` vuelve a ser verdadero con un aviso pendiente, hace `refetch()` y lo
  borra. La tabla nunca se mueve con un menú, un desplegable o un diálogo abiertos, y se pone al día en cuanto se cierran.
- **`useTotalAsignaciones({ sondea })`** (el contador del lateral fuera de Asignaciones) escucha el mismo contador y hace
  `refetch()` solo si `sondea`. Dentro de Asignaciones manda la vista, igual que hoy.

Esto arregla de paso el contador de Asignaciones del lateral, que no se refrescaba al cerrar o entregar desde Pendientes.

### 4.4 Ritmo del sondeo

`useIntervaloRefresco` tiene en cuenta el estado del canal **solo en las consultas del taller**. Se hace con un parámetro
nuevo o con una variante `useIntervaloRefrescoTaller`; las demás pantallas no cambian.

| Canal | Conexión con el servidor | Intervalo |
|---|---|---|
| conectado | bien | **5 min** (respaldo) |
| desconectado o apagado | bien | 60 s (como hoy) |
| cualquiera | banner «sin conexión» | 5 s (como hoy) |

El panel de carga mantiene sus 30 s cuando el canal está desconectado, y pasa a 5 min cuando está conectado. Si el canal
falla, la aplicación se comporta exactamente como hoy.

### 4.5 Pruebas de la web (Vitest + MSW)

- **Análisis de SSE**: eventos partidos entre trozos, comentarios ignorados, varios eventos en un mismo trozo.
- **Conexión**: lleva el token de la pestaña; reconecta con la espera creciente; reconecta sin espera tras el cierre normal;
  no reintenta con 401 ni con 204; no toca el banner.
- **Aviso**: recarga las claves de §4.2 que están montadas y no las que no lo están; no toca las del formulario.
- **Asignaciones**: con un menú abierto no recarga, y al cerrarlo recarga una vez; el contador del lateral fuera de
  Asignaciones se recarga.
- **Intervalo**: 5 min conectado, 60 s desconectado, 5 s con el banner.
- **Reconexión**: dispara las recargas.

## 5. nginx (`gestion-reparaciones-web/deploy/nginx/default.conf`)

Se añade una ruta propia **antes** de `location /api/`:

```nginx
# Avisos en directo del taller (SSE): sin buffer para que cada aviso salga al instante; el backend cierra a los 10 min.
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

Además, el backend envía `X-Accel-Buffering: no` en la respuesta, por si en algún momento se pasa por otra ruta.
`text/event-stream` no está en `gzip_types` y así debe seguir: comprimir el canal retrasaría los avisos. Con HTTP/2 activo,
una conexión por pestaña no choca con el límite de conexiones del navegador.

## 6. Coste

- Una conexión abierta por pestaña. Con unas decenas de pestañas, el coste es de KB de memoria, y cuando el canal está en
  silencio no ocupa ningún hilo (`SseEmitter` es asíncrono).
- Un latido de pocos bytes cada 25 s por conexión, y un evento de pocos bytes por cambio (agrupado cada 500 ms).
- Las recargas son las mismas que hoy cuando hay cambios y ninguna cuando no los hay. El sondeo de 60 s pasa a 5 min. **El
  tráfico total baja.**
- A vigilar en preprod (§7): la memoria del backend con las conexiones abiertas y los `AsyncRequestNotUsableException` en
  el log (son normales cuando un cliente se va, pero no deben dispararse).

## 7. Despliegue, vuelta atrás y verificación

**Versión**: la siguiente libre (0.9.50 si sigue libre). El número visible de la web sube, también en la versión de solo
servidor.

**Orden:**
1. **Servidor.** El canal existe, pero la web aún no lo usa, así que no hay ningún cambio visible.
2. **Web y nginx**, juntos, porque el contenedor de nginx sirve la web.

Los cortes son de segundos y la base de datos no se toca, así que se puede desplegar en horario.

**Vuelta atrás:**
- **Interruptor**: `AVISOS_EN_DIRECTO_ACTIVO=false` en el `docker-compose.yml` de la VM y `docker compose up -d --no-deps
  backend`. La web vuelve sola al sondeo de 60 s.
- **Si no basta**: la web anterior (sondeo de 60 s) y, si hace falta, el servidor anterior.

**E2E en preprod** (datos sintéticos por API y limpieza al final; nunca en producción):
1. Pendientes de glass abierto en Playwright. Otra sesión entrega a glass por la API, y la fila cambia en menos de 3 s sin
   recargar la página.
2. Asignaciones con un menú contextual abierto. Un cambio por la API no la recarga; al cerrar el menú, sí.
3. `docker compose restart backend` con la pantalla abierta: el canal reconecta y la lista se recarga.
4. Interruptor a `false`: `GET /api/eventos` responde 204, el taller sondea cada 60 s y no sale ningún error en pantalla.
5. `docker stats` antes y después de abrir varias pestañas: el backend no se dispara.
6. Borrado de los datos de prueba.

**En producción**, tras desplegar:
- un técnico entrega a glass y se comprueba en otra pantalla;
- en la revisión semanal siguiente (`Apuntes/mantenimiento-vm-prod/README.md`), se miran los errores de `/api/eventos` en
  `erp.error.log`.

## 8. Riesgos

- **La red de la tienda corta las conexiones largas.** El latido de 25 s y la reconexión lo cubren; en el peor caso, el
  sondeo de 60 s, como hoy.
- **Desajuste de versiones durante el despliegue** (servidor nuevo con web vieja, o al revés). Ninguno de los dos casos
  rompe nada: la web vieja no llama al canal, y la nueva con un servidor viejo recibe 404, deja de intentarlo y se queda en
  60 s. El 404 se trata como el 204 de §4.1.
- **Avisos de más** (escrituras que solo calculan, acciones propias que ya invalidaron). Son recargas que se aprovechan
  (`cancelRefetch: false`); no tienen ningún efecto visible.

## 9. Cambios durante la implementación (30/11, revisados)

- **Comentario `: ok` al abrir** (servidor, `AvisosTaller.abrir()`): sin él, la respuesta de un `ResponseEntity<SseEmitter>` no
  sale hasta el primer aviso o latido (hasta 25 s) y la web tardaría eso en darse por conectada.
- **Vida mínima de 10 s** (`VIDA_MINIMA_MS`, web; decidido por el usuario): un flujo 2xx que se cierra antes cuenta como
  fallo y espera con el escalonado. El cierre de los 10 min, o cualquier conexión que vivió ≥ 10 s, reconecta al momento.
- **Vigilante de silencio de 75 s** (`SILENCIO_MAXIMO_MS`, web): si en 75 s no llega nada (ni el `: ping` de cada 25 s), la
  conexión se da por muerta y se reconecta. Sin él, una conexión medio abierta (wifi, suspensión) se quedaba «conectada»
  sondeando cada 5 min, peor que hoy.
- **`refetch({ cancelRefetch: false })`** también en Asignaciones y su contador: el aviso aprovecha la recarga en marcha.
- **Servidor robusto ante fallos de envío**: `avisarCambio()` no lanza tras el apagado; un emisor que falla no tumba el
  latido ni a los demás; `parar()` completa cada canal aunque uno falle. Con Spring Boot ≥ 3.4 (apagado ordenado por
  defecto) habría que completar los canales en un `SmartLifecycle.stop()`.
- **Lector SSE**: guarda un `\r` final hasta el siguiente trozo (un `\r\n` partido entre trozos no da una línea vacía falsa).
- Pendiente de verificar fuera del PC (sin Docker): `nginx -t` en el build de preprod.
