# Posventa › Incidencias, etapa 1: espejo de solo lectura (1.6.0) — diseño

| | |
|---|---|
| **Fecha** | 09/12/2026 |
| **Versión** | 1.6.0 (web y servidor) |
| **Estado** | Aprobado en brainstorming, con prototipo aprobado. Pendiente de revisión del documento |
| **Contexto** | Fase 1 de la integración en el ERP de la app externa de marketing y comercial (hoja de ruta privada): las **incidencias de los revendedores**. La fase 0 (roles que se suman, 1.4.0) ya está en producción |
| **Prototipo** | [`assets/2026-12-09-incidencias-espejo-prototipo.html`](assets/2026-12-09-incidencias-espejo-prototipo.html) (datos inventados) |

## 1. Problema

Las incidencias de los revendedores (un móvil vendido que vuelve con un fallo) se gestionan hoy en una app externa al ERP:
- base de datos propia (SQLite, unas 2.100 incidencias);
- usuario compartido;
- una lista de técnicos de texto libre que no está enlazada con los técnicos del ERP.

Esa app conecta con:
- la web de la tienda (casos que abre el cliente);
- una hoja de cálculo de seguimiento;
- el registro de ventas del Simulador;
- un bot de WhatsApp.

Hay que traerlas al ERP **sin que nadie deje de trabajar**. Mientras no se confirme que el ERP lo ve todo igual, las incidencias se
siguen trabajando en la app externa.

## 2. Decisiones

| # | Decisión |
|---|---|
| D1 | **Dos etapas.** Etapa 1 (esta versión): el ERP tiene un **espejo de solo lectura**. Etapa 2 (otra versión, con su diseño): se trabaja en el ERP (acciones, web, hoja, bot) y la app externa deja de gestionar incidencias el mismo día. Nunca hay dos apps escribiendo |
| D2 | **Incidencias es de LOGÍSTICA** (y del ADMIN, que la incluye). Los técnicos no entran en la pantalla; solo figuran como «quién la repara» |
| D3 | **«Igual, enganchado»:** se ve lo mismo que en la app externa (estados, pestañas, avisos, ficha), pero lo que el ERP ya tiene se **enlaza** en lugar de copiarse: técnicos, usuarios, IMEI y ventas. No se toca ningún proceso del taller ni del stock |
| D4 | **El espejo se pone al día cada noche** desde la copia de seguridad que la app externa deja en Drive (un fichero SQLite por día, `incidencias-AAAA-MM-DD.db`). La carpeta se comparte en solo lectura con la cuenta de servicio del ERP. **No se toca la app externa** |
| D5 | **Tablas propias del ERP**, pensadas ya para la etapa 2, que escribirá en ellas. Cada noche se traduce la copia y se **sustituye el espejo entero** de una vez, con frenos como los de la importación de NSYS |
| D6 | **«Quién la repara»** sale de los técnicos del ERP o de una lista corta de **talleres externos**. Al importar, cada nombre se empareja con el técnico o el taller; si no casa, se guarda como texto y se avisa |
| D7 | Nueva sección del menú **«Posventa» › Incidencias**, con su contador rojo de avisos |
| D8 | **Sin fotos en la etapa 1:** la copia no las trae. Se guardan sus nombres, y la ficha dice cuántas hay |
| D9 | En la etapa 1 **no hay botones de acción ni arrastre** en el tablero. El arrastre, con sus diálogos («Pasar a…»), queda para la etapa 2 |

## 3. Alcance

**Entra:**
- **Menú y avisos:** «Posventa» › Incidencias para quien tiene LOGISTICA (y el ADMIN), con el contador de avisos.
- **Pestañas:** Por hacer («Me toca» / «Esperando» / «Todo», en secciones), Abiertas, Tablero (7 columnas, sin arrastrar) y
  Finalizadas.
- **Búsqueda:** filtros «Comprado en la web», «En el Simulador» y «Fuera de garantía», y un buscador que avisa «Hay más en…».
- **Ficha completa en solo lectura:**
  - datos y lo que dice el cliente;
  - historial del IMEI;
  - en qué punto está y lo que hemos encontrado;
  - lo que sabe el ERP de ese IMEI;
  - el recorrido, la misma caja y otras abiertas del cliente;
  - de dónde viene el móvil (reemplazos), lo de la hoja antigua, las notas y el historial de cambios.
- **Franja de estado del espejo:** de cuándo son los datos, la copia que no llega, la copia rechazada y el modo prueba.
- **Recuadro «Comprobación»:** últimas importaciones, recuento por estado y lo que no se pudo traducir.
- **Marca «Incidencia R…»** en los IMEI con una incidencia abierta, en Reparaciones › IMEIs y en Stock de teléfonos (solo para
  LOGISTICA). Al pulsarla se abre la ficha.

**No entra** (etapa 2):
- acciones, alta de incidencias y arrastre en el tablero;
- conexión con la web, copia a la hoja de seguimiento y bot;
- fotos, ajustes y listas editables;
- los paneles e informes de incidencias, que son de la fase de paneles.

## 4. Modelo de datos

```mermaid
erDiagram
    Incidencia ||--o{ Incidencia_motivo : "cliente / encontrado"
    Incidencia ||--o{ Incidencia_tecnico : "técnicos, en orden"
    Incidencia ||--o{ Incidencia_nota : notas
    Incidencia ||--o{ Incidencia_historial : cambios
    Incidencia ||--o{ Incidencia_foto : "nombres de fotos"
    Incidencia }o--o| Tecnico : "la repara"
    Incidencia }o--o| Reparador_externo : "la repara"
    Incidencia_tecnico }o--o| Tecnico : ""
    Incidencia_tecnico }o--o| Reparador_externo : ""
    Incidencia_motivo }o--|| Motivo_incidencia : clave
    Incidencia_nota }o--o| Usuario : quien
    Incidencia_historial }o--o| Usuario : quien
```

Las fechas se guardan como `DATETIME` en hora de Madrid, que es como las escribe la app externa.

### 4.1 `Incidencia`

- **Clave:** `ID_INC` es el **mismo identificador que en la app externa**, para que los enlaces no cambien entre copias.
- **Columnas de verdad**, sin JSON:

| Grupo | Columnas |
|---|---|
| Identidad | `NUMERO` (único, `R…` o `PR…`), `CAJA`, `CREADA`, `FECHA_APROX` |
| Cómo avisó | `AVISO`: `web`, `simulador`, `telefono`, `whatsapp`, `tienda` o `importada` |
| Venta | `CLIENTE`, `PEDIDO`, `COMPRA` (fecha), `SKU`, `MODELO` |
| Móvil | `IMEI`, `IMEI_NUEVO` (índices en los dos) |
| Lo que dice el cliente | `MOTIVO_TEXTO` (las claves van en `Incidencia_motivo`) |
| Estado | `ESTADO` (índice), `ESTADO_DESDE`, `ATASCADA`, `ARCHIVO` (hoja antigua: no sale en las pestañas) |
| Llegada | `COMO_LLEGA`, `RECOGIDA_NUM`, `SEGUIMIENTO_LLEGADA`, `LLEGADA`, `LLEGADA_QUIEN`, `LLEGADA_ID_USU`, `LLEGA_CAJA`, `LLEGA_COMPLEMENTOS` |
| Quién la repara | `REPARADOR_ID_TEC` (FK `Tecnico`, nulo), `REPARADOR_ID_EXT` (FK `Reparador_externo`, nulo), `REPARADOR_TEXTO` (el nombre tal como venía) |
| Solución | `SOLUCION`, `SOLUCION_MOTIVO`, `PRESUPUESTO` (`DECIMAL(8,2)`), `ACEPTA` (nulo = sin respuesta), `DIAGNOSTICO_TEXTO` (heredado) |
| Vuelta y cierre | `VUELTA_TRANSPORTISTA`, `VUELTA_SEGUIMIENTO`, `VUELTA_FECHA`, `VUELTA_JUNTO` (número de la incidencia con la que salió), `CIERRE_MOTIVO` |
| Datos del cliente | `DOC_TIPO`, `DOC_NUM`, `TELEFONO`, `EMAIL`, `DIRECCION` |
| Web | `WEB_CASO_ID`, `WEB_ENVIO`, `WEB_CLIENTE_ID`, `WEB_EMAIL`, `WEB_TELEFONO`, `WEB_RECOGIDA`, `WEB_SEGUIMIENTO` |
| Hoja antigua | `EXCEL_ESTADO`, `EXCEL_TECNICOS`, `EXCEL_CHECK_IMEI`, `EXCEL_RECEPCION` |
| Control | `VERSION`. En la etapa 1 se copia; en la etapa 2 será el bloqueo optimista |

### 4.2 Tablas hijas y catálogos

| Tabla | Columnas | Notas |
|---|---|---|
| `Incidencia_motivo` | `ID_INC`, `TIPO` (`CLIENTE` o `ENCONTRADO`), `CLAVE`, `ORDEN` | Lo que dice el cliente y lo que hemos encontrado |
| `Incidencia_tecnico` | `ID_INC`, `ORDEN`, `ID_TEC` (nulo), `ID_EXT` (nulo), `NOMBRE` (original) | Los técnicos que ha tenido, en orden |
| `Reparador_externo` | `ID_EXT`, `NOMBRE` (único), `ACTIVO` | Talleres externos. Se rellena en el despliegue (guion privado), no en el código |
| `Incidencia_nota` | `ID_NOTA`, `ID_INC`, `FECHA`, `QUIEN`, `ID_USU` (nulo), `TEXTO` | |
| `Incidencia_historial` | `ID_HIST`, `ID_INC` (nulo = cambio en una lista), `FECHA`, `QUIEN`, `ID_USU` (nulo), `CAMPO`, `ANTES`, `DESPUES` | Campo a campo, como en la app externa. Valores en texto |
| `Incidencia_foto` | `ID_INC`, `ARCHIVO`, `PENDIENTE` | Solo nombres. Los ficheros llegan en la etapa 2 |
| `Motivo_incidencia` | `CLAVE` (PK), `TEXTO`, `ORIGEN` (`FIJO` o `ANADIDO`), `ORDEN` | Las 22 claves fijas, con el texto que usa hoy la app externa, más las añadidas allí |
| `Incidencia_importacion` | `ID_IMP`, `FICHERO`, `ID_DRIVE`, `FECHA_COPIA`, `FECHA_DATOS`, `INICIO`, `FIN`, `RESULTADO` (`OK`, `RECHAZADO` o `ERROR`), `TOTAL`, `POR_ESTADO` (JSON), `NO_TRADUCIDO` (JSON), `MODO_PRUEBA`, `MOTIVO` | Una fila por importación. Alimenta la franja y la «Comprobación» |

### 4.3 «Quién»

- **En la app externa, «quién» es un nombre que cada uno elige a mano.** También hay firmas automáticas: «Web», el bot y la
  importación de la hoja.
- **En el espejo** se guarda ese texto (`QUIEN`) y, al lado, el usuario del ERP con el que se haya emparejado (`ID_USU`).
- **En la etapa 2,** lo nuevo llevará siempre el usuario de la sesión.

## 5. Importación de cada noche

```mermaid
flowchart TD
    T["Tarea cada 30 min"] --> L["Listar en Drive incidencias-AAAA-MM-DD.db"]
    L --> N{"¿Más nueva que la<br/>última aplicada?"}
    N -- no --> F["Nada"]
    N -- sí --> D["Descargar a un temporal<br/>y abrir en solo lectura"]
    D --> V{"¿Tablas esperadas?<br/>¿no vacía?<br/>¿≥ 90 % de la anterior?"}
    V -- no --> R["RECHAZADO: el espejo<br/>se queda como estaba"]
    V -- sí --> TR["Traducir y emparejar"]
    TR --> A["Una transacción: borrar el espejo<br/>e insertar todo"]
    A --> OK["OK: recuento por estado<br/>y lo no traducido"]
```

**Cuándo:**
- Una tarea programada mira la carpeta cada 30 minutos y solo hace algo cuando aparece una copia más nueva que la última aplicada.
- Si hay varias pendientes, coge **la más reciente** y salta las demás, porque cada copia es la base entera.
- **Al arrancar**, si el espejo está vacío, importa la más reciente al minuto, sin esperar a la noche.
- Solo existe con `incidencias.espejo.activo=true`, igual que la tarea de NSYS. En las pruebas y en los entornos sin la carpeta no
  hay tarea.

**Lectura:**
- Usa el `ClienteDrive` de NSYS, con la misma cuenta de servicio y en solo lectura. Se le añade listar por prefijo de nombre.
- La copia se descarga a un fichero temporal y se abre con el controlador SQLite de Java, en modo solo lectura.
- Se leen las tablas de incidencias, historial y listas. Las colas y los candados de la app externa no se leen.
- El temporal se borra al terminar, vaya bien o mal.

**Frenos.** No se aplica nada y se guarda `RECHAZADO` con el motivo si:
- faltan las tablas o columnas esperadas;
- la copia no trae incidencias;
- trae menos del **90 %** de las incidencias de la última importación aplicada.

Un fallo de Drive o de la base de datos guarda `ERROR` y se reintenta en la siguiente pasada.

**Traducción:**
- **Cada incidencia** pasa del JSON de la app externa a las columnas de §4. Si un dato no se entiende (un estado o una clave
  desconocidos, un IMEI que no son solo cifras, una fecha que no se lee), la incidencia **entra igual**, con el valor tal cual,
  y el caso se apunta en `NO_TRADUCIDO`. Un dato raro nunca para la importación.
- **Técnicos y talleres:** se empareja el nombre normalizado (sin mayúsculas, acentos, signos ni espacios dobles) con
  `Tecnico.NOMBRE` (también los inactivos) y con `Reparador_externo.NOMBRE`. Si no casa, queda solo el texto y sale en
  `NO_TRADUCIDO`, con cuántas incidencias lo usan.
- **Personas:** el mismo emparejamiento, con `Usuario.NOMBRE` y `Usuario.NOMBRE_USUARIO`. Las firmas automáticas no son personas:
  se guardan tal cual y no se avisan.
- **Motivos:** las claves añadidas en la app externa entran en `Motivo_incidencia` como `ANADIDO`.
- **Modo prueba:** si la base de la app externa está en modo prueba, se apunta `MODO_PRUEBA` y la franja lo dice.

**Aplicar.** En una sola transacción se borra el espejo y se inserta todo: las 2.100 incidencias y su historial son decenas de
miles de filas, un trabajo de segundos. Las páginas que se estén leyendo en ese momento ven el espejo de antes o el de después,
nunca uno a medias.

## 6. Reglas que calcula el ERP

Son las mismas que las de la app externa, en hora de Madrid (`Clock` inyectable en las pruebas).

**Aviso por tarde:**
- Se cuentan los días naturales completos desde `ESTADO_DESDE`, y el aviso salta cuando son **más** que el umbral.
- Las atascadas, las finales (`enviada` y `cerrada`) y las del archivo no avisan nunca.

| Estado | Avisa con más de | Texto |
|---|---|---|
| abierta, con recogida por pedir | 1 día | «Lleva N días sin pedir la recogida» |
| abierta | 7 días | «Lleva N días esperando el móvil» |
| llegada | 2 días | «Lleva N días sin revisar» |
| reparacion | 3 días | «Lleva N días en reparación» |
| pieza | 10 días | «Lleva N días esperando una pieza» |
| cliente | 5 días | «Lleva N días esperando al cliente» |
| devolver | 2 días | «Lleva N días sin enviarse» |

**A quién le toca:**

| Situación | Le toca a |
|---|---|
| Atascada | «Te toca» |
| Abierta, con recogida por pedir | «Te toca» |
| Abierta, en el resto de casos | se espera el móvil |
| Esperando al cliente | «Cliente» |
| Esperando pieza | «Pieza» |
| Cualquier otro estado no final | «Te toca» |

**Avisos de la ficha:**
- «Fuera de garantía»: la compra tiene más de 12 meses el día en que se creó la incidencia.
- «Sin venta»: el pedido está vacío o es `PROF`.
- «Ya vino N veces»: otras incidencias del mismo IMEI, también como IMEI nuevo y también las del archivo.
- «Sin revisar»: la incidencia está atascada.

**Relaciones de la ficha:**
- **De dónde viene este móvil:** hasta 6 reemplazos hacia atrás, por `IMEI_NUEVO`.
- **En la misma caja:** las otras incidencias con la misma `CAJA`.
- **Otras abiertas de este cliente:** las no finales del mismo cliente, comparando el nombre en minúsculas, como hoy.

**Lo que sabe el ERP de este IMEI:**
- **NSYS:** estado, ubicación y grado, de `Nsys_movil`.
- **Ventas:** las líneas de `Pedido_fila` con ese IMEI (web y Simulador).
- **Taller:** las reparaciones de `Reparacion` de ese IMEI.

Del Simulador, el ERP solo lee las filas recientes, así que en móviles antiguos puede saber menos que la app externa. La venta
propia de cada incidencia sí viene completa en la copia.

**Orden de las secciones de «Por hacer»:**
1. Revisar lo atascado.
2. Recogidas por pedir.
3. Esperando el móvil.
4. Ha llegado.
5. Esperando al cliente.
6. En reparación (incluye «Esperando pieza»).
7. Lista para devolver.

Dentro de cada sección, la que lleva más tiempo va primero.

## 7. API

Todas las rutas llevan `@PreAuthorize("hasRole('LOGISTICA')")`, que el ADMIN cumple por sus roles efectivos. Un técnico recibe 403.

| Método | Ruta | Devuelve |
|---|---|---|
| GET | `/api/incidencias` | El **estado del espejo** (fecha de los datos, última importación, si falta la copia de hoy desde las 9:00, modo prueba) y **todas las incidencias en resumen**, sin las del archivo. Cada una con su aviso, a quién le toca, la garantía y los pedidos del cliente. El filtrado y la búsqueda van en el navegador, como hoy, porque son unas 2.100 filas con gzip |
| GET | `/api/incidencias/{id}` | La ficha entera: datos, motivos, técnicos, notas, historial, misma caja, otras abiertas, «ya vino», origen, hoja antigua, lo que sabe el ERP del IMEI y el número de fotos |
| GET | `/api/incidencias/contador` | `{ avisos }` para el menú, con el mismo mecanismo que los contadores de Reparaciones |
| GET | `/api/incidencias/importaciones` | Las últimas 10 importaciones y lo no traducido de la última aplicada |
| GET | `/api/incidencias/imeis-abiertos` | `[{ imei, idInc, numero, estado }]` de las no finales, por IMEI y por IMEI nuevo, para las marcas |

## 8. Web

- **Menú:** grupo nuevo **«Posventa»** con «Incidencias», visible si `tiene(sesion, 'LOGISTICA')`, con el contador rojo.
  - Ruta: `/posventa/incidencias`.
  - La ficha se abre con `?inc=<id>`, que es lo que usan las marcas de otras pantallas.
  - Un técnico que entra por la URL ve «No tienes acceso».
- **Pantalla:** la del prototipo aprobado.
  - Encima de todo, la franja del espejo, con el botón «Comprobación».
  - Pestañas con sus recuentos, y el contador de avisos en «Por hacer».
  - Selector «Me toca / Esperando / Todo», buscador y filtros.
- **Tabla:**
  - Columnas: Nº y caja; Entró y cómo avisó; Cliente y número de pedidos; Equipo (modelo, últimos 4 dígitos del IMEI y pedido);
    Qué le pasa; Recorrido (5 pasos); Abierta / Tardó, en rojo si hay aviso.
  - En lugar del botón de acción, la marca «Te toca», «Cliente» o «Pieza» y el texto «se trabaja en la app externa».
- **Tablero:** 7 columnas, de «Abierta» a «Enviada de vuelta» (las enviadas, solo las de los últimos 30 días). Sin arrastrar.
- **Ficha:**
  - Panel lateral o «Ver en grande», que se recuerda.
  - Tres columnas, como en §3. Las notas en un desplegable y el historial plegado, agrupado por momento.
  - Los técnicos llevan su etiqueta: «técnico del ERP», «taller externo» o «sin emparejar».
- **Comprobación:** las últimas importaciones, con el motivo si se rechazaron; el recuento por estado, para comparar con la app
  externa; y lo que no se pudo traducir.
- **Marcas:** en Reparaciones › IMEIs y en Stock de teléfonos, «Incidencia R…» junto al IMEI, solo para LOGISTICA. Se pide
  `/imeis-abiertos` una vez y se guarda 5 minutos.
- **Textos:** se usan los de la app externa para estados, soluciones, motivos y avisos, para que nadie note el cambio.

## 9. Configuración, despliegue y vuelta atrás

**Ajustes nuevos.** Van en el entorno del servidor, no en el código:
- `incidencias.espejo.activo`;
- `incidencias.espejo.carpeta`, el id de la carpeta de Drive;
- `incidencias.espejo.firmas`, las firmas automáticas de la app externa que no son personas (por defecto `Web,Excel`; en
  producción se añade la del bot).

La cuenta de servicio es la de NSYS.

**Migración.** `sql/migracion-incidencias-espejo.sql`:
- solo añade las tablas de §4 y las 22 claves de `Motivo_incidencia`;
- se puede repetir sin daño.

`sql/crear_bd.sql` se actualiza a la par.

**Antes de producción** (guion privado):
1. Compartir la carpeta de copias, en lectura, con la cuenta de servicio del ERP.
2. Rellenar `Reparador_externo`.
3. Poner los dos ajustes.

**Preprod.** Se prueba con una copia inventada que genera un script de pruebas, dejada en una carpeta de Drive de pruebas.
Con datos reales no hace falta probar en preprod: la etapa 1 solo lee y la app externa no cambia, así que la comparación de verdad
se hace en producción sin riesgo.

**Vuelta atrás.** Basta volver a la versión anterior, que no conoce las tablas nuevas. Se pueden dejar o borrar.

**Datos personales.** El espejo guarda datos de contacto de clientes (documento, teléfono, email, dirección), los mismos que la
app externa. Solo los ve LOGISTICA, y la copia de seguridad del ERP los cubre como al resto de la base.

## 10. Pruebas

- **Importador** (copias SQLite que generan las propias pruebas, nunca la real):
  - una incidencia en cada estado;
  - reemplazos en cadena, misma caja, archivo y atascada;
  - técnicos y personas que casan y que no, y firmas automáticas;
  - motivos añadidos y datos raros;
  - los tres frenos y el `ERROR` de Drive;
  - que una copia rechazada deja el espejo como estaba;
  - la elección de la copia más reciente;
  - la importación al arrancar con el espejo vacío.
- **Reglas:** cada umbral en su borde (N y N+1 días), quién toca, garantía, ya vino, origen y misma caja.
- **Autorización:** las rutas nuevas entran en la prueba de equivalencia de la 1.4.0. LOGISTICA y ADMIN pueden; TECNICO, 403.
- **Web** (Vitest + MSW):
  - pestañas y secciones, selector, filtros, búsqueda con «Hay más en…», tablero y ficha;
  - franja en sus cuatro estados, comprobación y marcas;
  - menú según los roles.
- **E2E en preprod:** con la copia inventada, Logística ve la lista, abre una ficha y ve la marca en IMEIs; un técnico no ve
  Posventa.

## 11. Riesgos

| Riesgo | Qué se hace |
|---|---|
| La copia de la noche no llega (PC de la app externa apagado, Drive sin sincronizar) | La franja y la «Comprobación» lo dicen desde las 9:00. El espejo enseña la última buena |
| La app externa cambia la forma de su base (sigue evolucionando fuera del ERP) | El freno de forma la rechaza con el motivo. Se adapta el traductor |
| Nombres de técnicos o personas que no casan | Salen en «Comprobación» con su recuento. Se corrige el nombre en el ERP o se añade el taller externo |
| El ERP sabe menos ventas antiguas del Simulador que la app externa | Solo afecta al bloque «Lo que sabe el ERP». La venta de cada incidencia viene completa |
| La copia lleva datos personales | Viaja solo entre la Drive de la empresa y el servidor del ERP, con la cuenta de servicio, en solo lectura |
