# Progreso de los técnicos: barra del día, racha y «Días al 100 %» — diseño

- **Fecha:** 29/12/2026. Diseño hablado por partes con el responsable de IT; los dos prototipos, aprobados ese día.
- **Versión:** **1.21.0**.
- **Estado:** aprobado por el responsable de IT el 30/12/2026. En desarrollo.
- **Parte de:** la carga por puntos ([`2026-12-17-carga-por-puntos-design.md`](2026-12-17-carga-por-puntos-design.md)), el objetivo
  por racha ([`2026-12-23-objetivo-por-racha-design.md`](2026-12-23-objetivo-por-racha-design.md)) y la salida del día
  ([`2026-12-28-salida-del-dia-design.md`](2026-12-28-salida-del-dia-design.md)).
- **Prototipos** (técnicos y cifras inventados):
  - [`assets/2026-12-29-progreso-tecnico-prototipo.html`](assets/2026-12-29-progreso-tecnico-prototipo.html): lo que ve el técnico,
    en la cabecera de la web.
  - [`assets/2026-12-29-dias-al-100-prototipo.html`](assets/2026-12-29-dias-al-100-prototipo.html): lo que ve el responsable.

## 1. Por qué

El técnico no sabe cómo va su día: solo ve su lista de pendientes. Quien reparte sí lo ve, en la barra verde del panel de carga.
Se quiere enseñarle esa misma barra como si fuera un juego: se llena al reparar, prende al llegar al 100 % y suma una racha de días.

Para el responsable, lo útil es saber cuántas veces llega cada uno al 100 % y si su mejor ritmo sigue subiendo.

## 2. Decisiones

| # | Decisión |
|---|---|
| D1 | **La barra del técnico es la barra verde del panel de carga** (el «% hecho» del alcance Total): mismo cálculo, mismas horas del día y mismo redondeo. Si en el panel baja, por ejemplo al marcar que sale más tarde, también le baja a él, aunque pierda el 100 % |
| D2 | **Solo porcentajes.** Ni puntos ni la cifra del objetivo, tampoco en la respuesta del servidor. Al guardar **no sale ningún aviso** con lo que suma el trabajo: solo sube la barra |
| D3 | **Racha = días laborables seguidos al 100 % de su objetivo.** El día cuenta si al acabar pone 100 % (99,5 se ve 100 % y cuenta) |
| D4 | Un día sin llegar al 100 % pero **con todo terminado** ni suma ni rompe. Con trabajo pendiente, rompe. Un día que no se trabaja (ausencia, festivo, fin de semana, sin horario) ni suma ni rompe |
| D5 | Sin comodines ni reglas especiales para lo asignado a última hora. Lo que está en espera de pieza no cuenta como pendiente, igual que en el panel |
| D6 | **El objetivo no se toca:** ni su cálculo ni topes a su subida |
| D7 | **Sin objetivo** (técnico nuevo): ve la barra contra su nivel, o contra la mediana del taller si aún no tiene, como en el panel. Su racha empieza cuando tenga objetivo. Los de **Apoyo** no ven nada |
| D8 | **La chispa** sale desde el 90 %; **la llama**, desde el 100 %. Crece cada 5 % hasta el 150 % y cambia de color al 100, 110, 120, 130 y 150 % |
| D9 | **Pulso suave y constante** en la barra, siempre hacia la derecha y en función de la chispa o la llama (§6.3) |
| D10 | Mensaje positivo y **mejor racha** personal. Cada técnico ve solo lo suyo |
| D11 | **Historial e IMEIs, solo con LOGISTICA** (el ADMIN la incluye), en la web y en el servidor. Mis pendientes se queda como está |
| D12 | El responsable lo ve en una pestaña nueva, **«Días al 100 %»**, en Estadísticas › Carga por puntos (RENDIMIENTO y ADMIN). Va en la segunda entrega (D17) |
| D13 | **«Racha» es solo la del fuego.** La de las mejores 20 jornadas pasa a llamarse **«Mejor tramo»** en toda la web. Solo cambia el texto |
| D14 | La pantalla no se explica a sí misma: sin frases que definan términos ni cuenten reglas |
| D15 | El resultado de cada día se guarda en una **foto diaria** (§3). El histórico empieza de cero el día que se instala |
| D16 | La barra va **también en la cabecera del formulario de reparación** (30/12): tapa la de la web, y es donde está el técnico cuando sube |
| D17 | **Dos entregas** (30/12). La **1.21.0** lleva la vista del técnico, Historial e IMEIs solo con LOGISTICA, «Mejor tramo» y el servidor entero (foto diaria, cierre y `GET /api/rendimiento/dias-100`, aún sin pantalla). La **segunda**, todavía sin número, lleva la pestaña «Días al 100 %» (§7) |

## 3. La foto de cada día

Los días pasados no se pueden volver a calcular: no se guarda qué tenía pendiente cada uno, y lo hecho cambia si cambian la tabla de
puntos o el horario. Por eso se guarda el resultado al cerrar el día.

```sql
CREATE TABLE IF NOT EXISTS Progreso_dia (
    ID_TEC        INT          NOT NULL,
    FECHA         DATE         NOT NULL,
    PCT           SMALLINT     NOT NULL,   -- «% hecho» del panel, ya redondeado
    PCT_PENDIENTE SMALLINT     NOT NULL,   -- lo que le quedaba, ya redondeado
    CON_OBJETIVO  BOOLEAN      NOT NULL,   -- false: medido contra su nivel o la mediana
    HORAS         DECIMAL(4,2) NOT NULL,   -- las del día, con la salida marcada
    PUNTOS        DECIMAL(7,2) NOT NULL,   -- internos: nunca viajan a la vista del técnico
    CIEN          DECIMAL(7,2) NOT NULL,   -- los puntos que eran su 100 % ese día
    CERRADO_AT    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ID_TEC, FECHA),
    KEY idx_progreso_dia_fecha (FECHA),
    CONSTRAINT FK_PROGRESO_DIA_TEC FOREIGN KEY (ID_TEC) REFERENCES Tecnico (ID_TEC) ON DELETE CASCADE
);
INSERT IGNORE INTO Parametro (CLAVE, VALOR)
VALUES ('PROGRESO_CERRADO_HASTA', DATE_FORMAT(CURDATE() - INTERVAL 1 DAY, '%Y%m%d'));
```

- Migración `sql/migracion-progreso-dia.sql`: solo añade y se puede repetir. Lo mismo en `sql/crear_bd.sql`.
- Se guardan los porcentajes **ya redondeados**: 99,496 con dos decimales sería 99,50 y contaría como 100 sin haberlo sido.
- La fila dice lo que pasó, no si suma o rompe. Eso se decide **al leer** (§4), con las ausencias, los festivos y los horarios de
  ese momento: si mañana se marca que ayer no vino, su racha se arregla sola.
- Una fila por técnico activo del grupo Taller con horas ese día, también si está ausente. Sin fila para Apoyo ni para quien no
  tenía horas.
- Vuelta atrás: el servidor y la web anteriores no leen la tabla. Puede quedarse o borrarse, junto con el parámetro.

### 3.1 El cierre

- Lo hace la tarea de cada hora (`TareaRendimiento`), **antes que nada** (antes de `RendimientoService.tareaHoraria`): el día 1 hay que cerrar el último día del
  mes antes de que la calibración y la igualación cambien la tabla de puntos.
- Cierra los días que falten entre `PROGRESO_CERRADO_HASTA` y ayer, del más antiguo al más nuevo. Cada día va en su transacción:
  sus filas y el parámetro a la vez. Repetirlo deja lo mismo.
- Como mucho, los **7 últimos días**. Si el servidor estuvo parado más tiempo, los anteriores se quedan sin fila (ni suman ni rompen)
  y sale un `warn`.
- Usa el mismo cálculo del panel para ese día: los eventos, las horas con su salida marcada, el objetivo **del mes de ese día** y la
  estimación vigente.
- **Lo pendiente al acabar el día:** las asignaciones de los tres tipos creadas antes de medianoche y que a medianoche seguían
  abiertas (`FECHA_FIN` vacía o posterior), aunque se cierren después. Es una consulta nueva: la de «completadas hoy» no trae pulidos.
- Si falla, `warn`, el resto de la tarea sigue y se reintenta a la hora siguiente. Si pasa un día 1, ese día puede cerrarse con la
  tabla nueva y variar un poco. Es preferible a dejar al taller sin objetivos del mes.
- Si la carga en puntos no se puede calcular, el día no se cierra. No se usa la fórmula antigua.

## 4. El resultado de un día y la racha

Dos clases puras en `rendimiento/`: `ResultadoDia` y `RachaDias`. Las dos vistas usan las mismas.

Un día pasado, en este orden:

1. No es laborable para él (`Ausencias.laborable`: de lunes a viernes, no festivo y con franja en su horario), o está ausente → **neutro**.
2. No hay fila, o no tenía objetivo → **neutro**.
3. `PCT ≥ 100` → **suma**.
4. `PCT_PENDIENTE = 0` → **neutro** (terminó todo lo que tenía).
5. Si no → **corta**.

Racha actual: los días que suman desde el último que corta. Mejor racha: la más larga del histórico, contando la que está en curso.

**Hoy** se calcula en vivo y solo puede sumar: con el 100 %, la racha enseña un día más; si no, la que traía. Nunca se rompe antes de
acabar el día. Si hoy no es laborable para él, la barra funciona si el panel mide ese día, pero la racha no se mueve.

```mermaid
flowchart TD
    A[Día cerrado] --> B{¿Laborable para él y no ausente?}
    B -- No --> N[Neutro]
    B -- Sí --> C{¿Hay foto y tenía objetivo?}
    C -- No --> N
    C -- Sí --> D{¿100 % o más?}
    D -- Sí --> S[Suma un día]
    D -- No --> E{¿Le quedaba trabajo?}
    E -- No --> N
    E -- Sí --> R[Corta la racha]
```

## 5. La API

### 5.1 Lo del técnico: `GET /api/mi-progreso`

Rol TECNICO y con ficha de técnico (`PropiedadAsignacion.exigirTrabajoPropio`). Sin parámetros: siempre es el del token.

```json
{
  "fecha": "2026-12-29",
  "visible": true,            // false: Apoyo o técnico no activo; no se pinta nada
  "mide": true,               // false: hoy no viene o no tiene horario; solo se ve la racha
  "pct": 92,                  // el «% hecho» del panel, redondeado; null si mide = false
  "terminado": false,         // algo hecho hoy, menos del 100 % y nada pendiente
  "conObjetivo": true,
  "racha": 4,                 // con hoy incluido si ya suma
  "mejor": 12,
  "esRecord": false,          // hoy estrena mejor racha
  "dias": [ { "fecha": "2026-12-28", "resultado": "SUMA" } ]           // los 9 días anteriores; hoy no va
}
```

- **La cifra sale del mismo sitio que la del panel.** El cálculo que hoy está en `ReparacionController.getCargaTecnicos` pasa a un
  servicio que usan los dos. Una prueba comprueba que dan lo mismo.
- Si la carga en puntos falla, responde **503**. La web deja lo último que tenía o no pinta nada, sin diálogo de error. No se usa
  la fórmula antigua: daría un salto en la barra sin motivo.
- **Coste:** cada escritura del taller hará que todos los técnicos conectados lo pidan. El cálculo es para todos a la vez, así que se
  comparte: vale hasta la siguiente escritura del taller, y 10 s como mucho. Tiene que quedar olvidado **antes** de avisar en directo, para que
  la petición que provoca el aviso no lea lo viejo. Se mide en preprod con datos reales.

### 5.2 Lo del responsable: `GET /api/rendimiento/dias-100?mes=2026-12`

RENDIMIENTO, como el resto de `/api/rendimiento`. Sin `mes`, el actual. 422 si el mes es futuro o anterior al primer día guardado.

- Por técnico activo de Taller: racha actual y desde cuándo; mejor racha y sus fechas; días al 100 % y días medidos de este mes y
  del anterior; media de este mes; mejor día.
- Sus rachas, de la más reciente a la más antigua, con el día y el porcentaje que cortó cada una.
- Su mejor tramo y su objetivo de cada mes, de lo ya guardado en `Objetivo_mes`.
- Los días del mes pedido: porcentaje y resultado de cada uno (incluido el motivo si es neutro).
- «Días medidos» son los laborables con foto, no ausente y con objetivo. Hoy no entra: sale al día siguiente, cuando está cerrado.

### 5.3 Permisos que cambian

Pasan a pedir LOGISTICA: `GET /api/reparaciones/historial`, `GET /api/glass/historial`, `GET /api/pulidos/historial` y
`GET /api/reparaciones/imei/{imei}/ya-reparados` (solo lo usa corregir una reparación hecha, que ya es de LOGISTICA). Las demás
consultas por IMEI siguen abiertas al técnico: las necesita el formulario de reparación.

## 6. La vista del técnico

### 6.1 Dónde

En la **cabecera de la web**, a la izquierda del nombre del usuario (y de la campana, si la tiene), en todas las pantallas. La ve quien tiene el
rol TECNICO con su ficha, también si además es de logística. Es un botón redondeado sobre el azul de la cabecera con el porcentaje, la
barra, la llama del día y la racha (su llamita y el número). Al pulsarlo se abre el detalle. La cabecera no cambia de alto y las
pantallas no cambian nada; Mis pendientes tampoco.

**En el móvil:** el mismo botón, de 44 px de alto y con la barra más corta, entre el logotipo y el usuario. El detalle se abre como hoja desde
abajo. Sin desplazamiento lateral a 390 px.

#### En el formulario de reparación

El formulario (reparación y glass) se abre casi a pantalla completa y tapa la cabecera. Cada fila guardada cuenta en ese momento, y «Terminar
asignación» guarda las que faltan; sin esto, el técnico no lo vería hasta cerrar.

- **Escritorio:** el mismo indicador, a la izquierda de «Filtrar por modelo», sobre azul noche. Crece hacia la izquierda: ni el desplegable ni la ✕
  se mueven. Al pulsarlo abre el mismo detalle.
- **En el móvil:** en la línea del IMEI, antes de la ✕, con porcentaje, barra y llama; sin la racha, que se ve en el detalle.
- Con el formulario abierto, el indicador de la cabecera de la web no se ve ni celebra: hay uno solo a la vista y un solo aviso. Al cerrar, sigue
  donde estaba, sin volver a contar desde cero.
- Al guardar una fila o una acción y al terminar, se vuelve a pedir `mi-progreso` en el momento, también sin el canal de avisos.
- El aviso de la celebración sale con el formulario abierto y no tapa «Terminar asignación».
- En «editar» no sale: es una corrección de LOGISTICA, no trabajo del día. Sin progreso que enseñar, el formulario queda igual que antes.

### 6.2 El detalle

Panel bajo la cabecera, alineado con el botón. Porcentaje y barra en grande, el mensaje, las cinco llamas con su porcentaje (encendidas las
conseguidas hoy; solo desde el 100 %), la racha, la mejor racha y los últimos diez días: llama si sumó, círculo si cortó y raya si ni suma
ni rompe. No se dice el porcentaje de los días pasados.

### 6.3 La barra, la chispa y la llama

- **Al entrar** se llena desde cero hasta su sitio. **Al cambiar el dato** va del porcentaje que se veía al nuevo, con un pequeño
  estirón si sube. Un salto de varios niveles los recorre seguidos, en medio segundo como mucho.
- **El pulso** es una ola suave que recorre la barra hacia la derecha sin parar. Al llegar, la chispa o la llama late. El relleno marca
  siempre el porcentaje real: lo que sobresale es solo luz.

| Tramo | Color del pulso | Ritmo |
|---|---|---|
| Menos del 90 % | blanco, tenue | 3,2 s |
| 90-99 % (chispa) | el de la chispa | 2,7 s |
| 100-109 % (naranja) | el de la llama | 2,5 s |
| 110-119 % (roja) | el de la llama | 2,3 s |
| 120-129 % (magenta) | el de la llama | 2,1 s |
| 130-149 % (violeta) | el de la llama | 1,95 s |
| Desde el 150 % (azul) | el de la llama | 1,8 s |

- Sin librerías nuevas: SVG y CSS, y en lo que se repite solo `transform`, `scale` y `opacity`. Con la pestaña oculta o con «reducir
  movimiento» en el sistema, todo quieto.
- Los colores del fuego son variables propias, no las de los avisos ni las del panel de carga.
- Para lectores de pantalla, la barra es un `progressbar` con su texto («92 % de tu objetivo de hoy. Racha de 4 días»). El fuego es
  decorativo. El mensaje solo se anuncia al llegar al 100 %, al cambiar de color o al terminar todo.

### 6.4 Los mensajes

Los del prototipo (`MENSAJES`), según el tramo, en el detalle. Cambian al cambiar de tramo o al guardar un trabajo, no en cada refresco. Por
delante:

1. **Todo terminado sin llegar al 100 %:** barra en verde con su ✓ y «Todo lo de hoy, terminado.»
2. **Mejor racha:** el mensaje del tramo y «Nueva mejor racha: 13 días.»

No hay mensaje al cambiar la salida, al romperse la racha (se ve en la llamita apagada) ni sin objetivo. Sin objetivo no se enseña la racha, y
no salen los mensajes que hablan de «tu objetivo».

**Celebración:** al llegar al 100 %, al cambiar de color, al hacer récord o al terminar todo, el mensaje en un aviso breve del ERP
(y el fogonazo, si hay llama), que nunca dice cuánto sumó el trabajo. Una vez por nivel y día; se guarda en el navegador, por usuario.

### 6.5 Los datos

- Consulta con la clave `['carga-tecnicos', 'mia']`, para que se vuelva a pedir con la misma regla que el panel: tras cualquier
  escritura y con los avisos en directo. De respaldo, `useIntervaloRefrescoTaller` como el panel (5 min con el canal de avisos conectado; 30 s sin él).
- La fecha viene en la respuesta. Al cambiar el día se empieza de cero, sin animar la bajada.
- Si el servidor responde 404 (versión anterior) o falla la primera carga, no se pinta nada y la cabecera se queda como antes.

## 7. La pestaña «Días al 100 %»

**Segunda entrega** (D17): no va en la 1.21.0.

En Estadísticas › Carga por puntos, entre «Técnicos» y «Puntos», como en su prototipo:

- **Resumen por técnico:** racha actual y récord; días al 100 % de este mes y del anterior («7 de 18», 39 %); media del mes y mejor
  día. Se ordena por cada columna. Al desplegar una fila salen sus rachas, con qué cortó cada una, y su mejor tramo y su objetivo mes a mes.
- **Calendario** del mes, con los meses anteriores: un cuadro por día con su porcentaje y su color, las rachas de dos días o más
  subrayadas y la leyenda.
- El primer día, el resumen dice «Se llenará a partir de mañana». El mejor tramo sí sale desde el principio.

**En el móvil:** una tarjeta por técnico y el calendario con su propio desplazamiento, con el nombre fijo.

## 8. Historial e IMEIs solo con LOGISTICA

- Sin LOGISTICA desaparecen del menú y, si se entra por la dirección, sale el aviso genérico de permisos y se vuelve al inicio.
- **A dónde se entra** (`InicioReparaciones` y `RequiereTecnico`, que hoy mandan a Historial): ADMIN, a Historial; LOGISTICA, a
  Asignaciones; TECNICO, a Mis pendientes; quien solo tiene RENDIMIENTO, a Carga por puntos; cualquier otro, a Stock. Con una prueba de
  que no hay vueltas en bucle.
- Stock de teléfonos, cuya fila abre el detalle del IMEI, ya es solo de LOGISTICA: no cambia.
- El aviso del formulario que manda al historial pasa a decir «Si hay que corregirlo, díselo a logística.» a quien no tiene LOGISTICA.

## 9. «Mejor tramo»

Donde hoy pone «racha» para las mejores jornadas seguidas, pasa a «mejor tramo»: Carga por puntos › Técnicos y Objetivos, y
Estadísticas › Datos y método. También los mensajes de validación que hablan de esas jornadas. No cambian ni la API, ni la base, ni el
cálculo.

## 10. Casos raros

1. **Pierde el 100 % durante el día** (sale más tarde, se borra o se corrige un trabajo): la llama se apaga y la racha vuelve a la que
   traía. Si lo recupera, se enciende otra vez, sin repetir la celebración.
2. **Trabajo de varios días guardado de golpe:** cuenta el día en que se guarda, como en el panel. Se les explica en persona.
3. **Cambian los puntos, el objetivo o el horario a mitad del día:** la barra cambia como el panel. Los días cerrados no.
4. **Pasa a Apoyo o se da de baja:** deja de salir en las dos vistas. Su histórico se queda.
5. **Entre medianoche y el cierre:** ayer todavía no tiene foto y no cuenta. Se arregla solo en menos de una hora.
6. **Dos pestañas o dos equipos:** cada uno puede celebrar una vez.

## 11. Pruebas

**Servidor** (en el PC, solo lo tocado; la suite entera en CI):
- `ResultadoDia` y `RachaDias`: cada rama del §4, puentes, ausencias que se ponen y se quitan después, huecos sin foto, récord en curso;
- redondeo: 99,49 no cuenta y 99,5 sí, en vivo y en la foto;
- el cierre: antes de la calibración el día 1; objetivo del mes del día que se cierra; varios días seguidos; el tope de 7; repetirlo; que
  falle a medias; lo pendiente a medianoche, con pulidos y con trabajos cerrados esa misma mañana; cambio de hora de verano;
- `mi-progreso` y el panel dan la misma cifra: normal, con salida marcada, sin objetivo y ausente;
- la respuesta del técnico no lleva puntos ni objetivo; Apoyo; el cálculo compartido se olvida antes del aviso;
- permisos por rol: `mi-progreso`, `dias-100` y las cuatro rutas del §5.3, con su 200 y su 403. Las pruebas que hoy usan `/historial`
  con un técnico pasan a otra ruta, para que sigan probando algo;
- migración repetida, `crear_bd.sql` y `OpenApiContractTest`.

**Web** (Vitest): tramos y colores con el número redondeado; mensajes y su orden; que guardar no enseña cuánto suma; sin
objetivo, terminado, ausente, 404 y 503; cambio de día; celebración una sola vez; movimiento reducido; menú, entradas y rutas por
rol; la pestaña con datos y el primer día; que no queda ningún «racha» para el mejor tramo.

**Visual:** las dos vistas a 1600, 1100, 800 y 390 px, y que la llama no se corta. La prueba de escritorio a 0 px contra la 1.20.x cambia a
propósito en la cabecera de los técnicos, en el menú de quien no tiene LOGISTICA y en Carga por puntos; el resto, 0 px.

**Preprod**, con datos por la API y limpieza: guardar un trabajo y ver que la barra y el panel dan lo mismo; marcar una salida y ver que
las dos bajan; un técnico sin LOGISTICA no entra en Historial ni en IMEIs; al día siguiente, la foto cuadra con lo que ponía el
panel. Medir `mi-progreso` y mirar la fluidez en un PC del taller. Nunca en producción.

## 12. Despliegue y documentación

- Orden: migración, servidor y web en el mismo corte. El histórico empieza el día de la migración. Antes de activarlo se informa a los
  técnicos en persona.
- Módulos `rendimiento-y-carga.md` (la foto, el cierre, la racha y las dos vistas), `usuarios-y-roles.md`, `taller-imeis.md`,
  `web-listas-y-refresco.md` y `web-en-el-movil.md`. Registro de decisión `2026-12-29-progreso-tecnicos.md`. En el servidor, `schema.md`,
  `api_contract.md` y `autorizacion_endpoints.md`.

## 13. Fuera de esta versión

- Contar la calidad o las incidencias en la racha.
- Un objetivo estable o por trimestre: se estudiará con los mejores tramos que se vayan guardando.
- Revisar los puntos del pulido.
- Comparar técnicos entre ellos o enseñarles la racha de los demás.
- Rellenar rachas de antes de la instalación.
