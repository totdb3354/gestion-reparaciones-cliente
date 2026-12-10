# Módulo «Posventa › Incidencias» (etapa 1: espejo de solo lectura)

Desde la versión **1.6.0** el ERP tiene una pantalla **Posventa › Incidencias** con las incidencias de los revendedores (un móvil
vendido que vuelve con un fallo). Las incidencias se siguen trabajando en una **app externa** al ERP; el ERP guarda un **espejo de
solo lectura** que se pone al día cada noche. Este documento cuenta el módulo tal como está en la 1.6.0. El porqué de cada
decisión está en el spec
[`superpowers/specs/2026-12-09-incidencias-espejo-design.md`](../superpowers/specs/2026-12-09-incidencias-espejo-design.md).

Los datos de este documento son de ejemplo (IMEI `3500000000…`, «Cliente Prueba …»).

## 1. Qué es

- Una pantalla que enseña **lo mismo que la app externa** (estados, pestañas, avisos, ficha), pero con lo que el ERP ya tiene
  **enlazado** en lugar de copiado: técnicos, usuarios, IMEI y ventas.
- **Todo es de solo lectura.** No hay ninguna ruta de escritura en `/api/incidencias/**`. La única escritura es la de la
  importación nocturna.
- Es de **LOGÍSTICA** (y del ADMIN, que la incluye). Un técnico recibe 403 y no ve el grupo «Posventa» del menú.
- No se toca ningún proceso del taller ni del stock.

## 2. Etapas

| Etapa | Qué | Estado |
|---|---|---|
| **1 (1.6.0)** | Espejo de solo lectura: lista, tablero, ficha, franja de estado, «Comprobación» y marcas «Incidencia R…» | Este documento |
| **2** | Trabajar en el ERP: acciones, alta, arrastre en el tablero, web, hoja de seguimiento, bot. La app externa deja de gestionar incidencias el mismo día | Otro diseño |

Nunca hay dos apps escribiendo: mientras no se confirme que el ERP lo ve todo igual, las incidencias se trabajan en la app
externa.

## 3. Cómo llegan los datos

```mermaid
flowchart LR
    APP["App externa<br/>copia SQLite diaria"] --> DRIVE["Carpeta de Drive<br/>incidencias-AAAA-MM-DD.db"]
    DRIVE --> IMP["Importador<br/>tarea cada 30 min"]
    IMP --> TAB[("Tablas del espejo<br/>en MariaDB")]
    TAB --> API["API /api/incidencias<br/>solo lectura, LOGISTICA"]
    API --> WEB["Web: Posventa › Incidencias"]
```

- Una tarea programada mira la carpeta **cada 30 minutos** y solo actúa si hay una copia más nueva que la última aplicada. Con
  varias pendientes coge **la más reciente**, porque cada copia es la base entera.
- **Al arrancar**, si el espejo está vacío, importa la más reciente al minuto, sin esperar a la noche.
- La copia se descarga a un fichero temporal, se abre en solo lectura y se borra al terminar, vaya bien o mal. La cuenta de
  servicio es la misma de la importación de NSYS, también en solo lectura.
- Solo existe con `incidencias.espejo.activo=true`. En pruebas y en entornos sin la carpeta no hay tarea.

### La importación, paso a paso

```mermaid
flowchart TD
    T["Tarea cada 30 min"] --> L["Listar en Drive las copias"]
    L --> N{"¿Más nueva que la<br/>última aplicada?"}
    N -- no --> F["Nada"]
    N -- sí --> D["Descargar a un temporal<br/>y abrir en solo lectura"]
    D --> V{"¿Tablas esperadas?<br/>¿no vacía?<br/>¿al menos 90 % de la anterior?"}
    V -- no --> R["RECHAZADO: el espejo<br/>se queda como estaba"]
    V -- sí --> TR["Traducir y emparejar"]
    TR --> A["Una transacción: borrar el espejo<br/>e insertar todo"]
    A --> OK["OK: recuento por estado<br/>y lo no traducido"]
```

**Traducción.** Cada incidencia pasa del JSON de la app externa a columnas. **Un dato raro nunca para la importación**: la
incidencia entra igual y el caso se apunta en «Lo que no se pudo traducir».

- Estado desconocido o ausente: entra como «abierta».
- Nota sin texto: se salta.
- Línea de historial sin campo: se guarda con el campo «(sin campo)».
- Valores con tipo equivocado (presupuesto, «acepta», ids de la web): se apuntan como «dato».
- IMEI que no son solo cifras, claves desconocidas, fechas que no se leen: entran tal cual y se apuntan.
- Técnicos, talleres y personas: se empareja el nombre normalizado (sin mayúsculas, acentos, signos ni espacios dobles) con
  `Tecnico.NOMBRE` (también los inactivos), `Reparador_externo.NOMBRE`, `Usuario.NOMBRE` y `Usuario.NOMBRE_USUARIO`. Si no casa,
  queda el texto y sale en la «Comprobación» con cuántas incidencias lo usan. Las **firmas automáticas** no son personas: se
  guardan tal cual y no se avisan.
- Las claves de motivo añadidas en la app externa entran en `Motivo_incidencia` como `ANADIDO`.
- **Un dato más largo que su columna se recorta**, no rompe la importación: cada texto se corta al largo de su columna (número
  20, cliente 200, pedido 60, IMEI 40, etc.) y el caso sale en la «Comprobación» como «dato» con el texto «<campo>: recortado»
  (una línea por campo, con cuántas incidencias y una de ejemplo). `NUMERO` es la clave única: si al recortar dos números
  quedaran iguales, la segunda lleva un sufijo («~2», «~3»…) y se apunta «numero: repetido al recortar», para que la
  transacción no falle por una clave duplicada.
- **«Lo que no se pudo traducir» se acota**: se guardan las primeras 50 entradas de cada tipo (las más repetidas primero) y,
  si hay más, una última «… y N más» con el recuento sumado del resto; así el total cuadra y lo guardado no crece sin límite.

**Aplicar.** En una sola transacción se borra el espejo y se inserta todo (unas 2.100 incidencias y decenas de miles de filas
de historial, un trabajo de segundos). Quien esté leyendo ve el espejo de antes o el de después, nunca uno a medias.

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

- **`Incidencia`**: columnas de verdad, sin JSON. `ID_INC` es **el mismo identificador que en la app externa**, para que los
  enlaces no cambien entre copias. `NUMERO` es único (`R…` o `PR…`). `ARCHIVO` marca las de la hoja antigua, que no salen en las
  pestañas.
- **Hijas**: `Incidencia_motivo` (lo que dice el cliente y lo encontrado), `Incidencia_tecnico` (los técnicos que ha tenido, en
  orden), `Incidencia_nota`, `Incidencia_historial` (campo a campo, en texto) e `Incidencia_foto` (solo nombres: la copia no
  trae las fotos y la ficha dice cuántas hay).
- **Catálogos**: `Motivo_incidencia` (las 22 claves fijas más las añadidas) y `Reparador_externo` (talleres externos, que se
  rellena en el despliegue y no en el código).
- **`Incidencia_importacion`**: una fila por importación (`OK`, `RECHAZADO` o `ERROR`, con el recuento por estado y lo no
  traducido). Alimenta la franja y la «Comprobación».
- **«Quién la repara»**: `REPARADOR_ID_TEC` / `REPARADOR_ID_EXT` (uno o ninguno) más `REPARADOR_TEXTO`, el nombre tal como venía.
- **Claves ajenas a `Tecnico` y `Reparador_externo`: `ON DELETE SET NULL`.** Borrar un técnico nunca lo bloquea el espejo; la
  incidencia conserva el nombre original como texto.
- **Fechas.** El espejo guarda hora de Madrid (como las escribe la app externa). **La API las envía en UTC**, como el resto del
  ERP: la conversión se hace en la frontera de la API.

## 5. Reglas que calcula el ERP

Las mismas que en la app externa, en hora de Madrid.

**Aviso por tarde.** Se cuentan los días naturales completos desde `ESTADO_DESDE` y el aviso salta cuando son **más** que el
umbral. Las atascadas, las finales (`enviada`, `cerrada`) y las del archivo no avisan nunca.

| Estado | Avisa con más de | Texto |
|---|---|---|
| abierta, con recogida por pedir | 1 día | «Lleva N días sin pedir la recogida» |
| abierta | 7 días | «Lleva N días esperando el móvil» |
| llegada | 2 días | «Lleva N días sin revisar» |
| reparación | 3 días | «Lleva N días en reparación» |
| pieza | 10 días | «Lleva N días esperando una pieza» |
| cliente | 5 días | «Lleva N días esperando al cliente» |
| devolver | 2 días | «Lleva N días sin enviarse» |

**A quién le toca.**

| Situación | Le toca a |
|---|---|
| Atascada | «Te toca» |
| Abierta, con recogida por pedir | «Te toca» |
| Abierta, en el resto de casos | se espera el móvil |
| Esperando al cliente | «Cliente» |
| Esperando pieza | «Pieza» |
| Cualquier otro estado no final | «Te toca» |

**Avisos de la ficha:** «Fuera de garantía» (compra de más de 12 meses el día en que se creó), «Sin venta» (pedido en blanco o
`PROF`, sin distinguir mayúsculas ni espacios), «Ya vino N veces» (otras incidencias del mismo IMEI, también como IMEI nuevo y las del archivo) y «Sin revisar»
(atascada).

**Relaciones de la ficha:** de dónde viene el móvil (hasta 6 reemplazos hacia atrás, por `IMEI_NUEVO`), la misma caja y otras
abiertas del mismo cliente. «Lo que sabe el ERP de este IMEI» sale de NSYS (`Nsys_movil`), de las ventas (`Pedido_fila`) y del
taller (`Reparacion`); del Simulador solo se leen filas recientes, así que en móviles antiguos puede saber menos que la app
externa (la venta de la propia incidencia viene completa).

**En la web.**
- La tabla y el tablero muestran «días en este paso» con el campo del servidor `diasEnPaso`; el navegador no lo recalcula.
- Tablero de 7 columnas, sin arrastrar. En lugar del botón de acción, la marca «Te toca», «Cliente» o «Pieza» y «se trabaja en
  la app externa».
- **Marcas «Incidencia R…»** en Reparaciones › IMEIs (en su propia línea bajo el IMEI) y en Stock de teléfonos (junto al IMEI),
  solo para LOGÍSTICA. Al pulsarla se abre la ficha (`?inc=<id>`). La lista de IMEI abiertos se pide una vez y se guarda 5
  minutos.

| Ruta (solo LOGÍSTICA, ADMIN incluido) | Devuelve |
|---|---|
| `GET /api/incidencias` | Estado del espejo y todas las incidencias en resumen, sin las del archivo |
| `GET /api/incidencias/{id}` | La ficha entera |
| `GET /api/incidencias/contador` | `{ avisos }` para el menú |
| `GET /api/incidencias/importaciones` | Las últimas 10 importaciones y lo no traducido de la última aplicada |
| `GET /api/incidencias/imeis-abiertos` | IMEI de las no finales, para las marcas |

## 6. Frenos de la importación

No se aplica nada y se guarda `RECHAZADO` con el motivo si:

- faltan las tablas o columnas esperadas;
- la copia no trae incidencias;
- trae menos del **90 %** de las incidencias de la última importación aplicada.

Reglas de resultado:

- **Toda importación empezada acaba en `OK`, `RECHAZADO` o `ERROR`**; nunca se queda «en curso».
- `RECHAZADO` **no se reintenta** (la misma copia daría lo mismo): hace falta una copia nueva o adaptar el traductor.
- `ERROR` (fallo de Drive o de la base de datos) **sí se reintenta** en la siguiente pasada.
- Una copia rechazada o con error deja el espejo como estaba: se sigue viendo la última buena.

## 7. Ajustes

Van en el entorno del servidor, no en el código.

| Ajuste | Qué es |
|---|---|
| `incidencias.espejo.activo` | Enciende la tarea de importación |
| `incidencias.espejo.carpeta` | Carpeta de Drive con las copias, compartida en lectura con la cuenta de servicio |
| `incidencias.espejo.firmas` | Firmas automáticas de la app externa que no son personas. Por defecto `Web,Excel`; en producción se añaden las demás firmas automáticas que use la app externa |

**Migración:** `sql/migracion-incidencias-espejo.sql` solo añade las tablas y las 22 claves de `Motivo_incidencia`, y se puede
repetir sin daño. `sql/crear_bd.sql` se actualiza a la par.

**Preprod** usa una copia **inventada** que genera `gestion-reparaciones-servidor/scripts/copia-incidencias-prueba.py`, dejada en
una carpeta de Drive de pruebas. Con datos reales no hace falta probar en preprod: la etapa 1 solo lee.

## 8. Cómo comprobar que cuadra

- **Franja del espejo** (arriba de la pantalla): de cuándo son los datos, si falta la copia de hoy (desde las 9:00; un `ERROR`
  de hoy no la oculta, solo cuentan `OK` y `RECHAZADO`) y si la base de origen está en modo prueba. Variantes:
  - al día: «Copia de solo lectura de la app externa · datos del DD/MM a las HH:MM …» (verde);
  - falta la copia de hoy: «La copia de hoy no ha llegado: lo que ves es del …» (ámbar);
  - **rechazada** (roja): «La copia del DD/MM no se aplicó (motivo). Lo que ves es del DD/MM a las HH:MM.»;
  - **con error** (roja): «La copia del DD/MM no se pudo aplicar (motivo). Lo que ves es del DD/MM a las HH:MM.»;
  - **sin datos todavía** (ámbar): «Aún no hay datos del espejo: la primera copia llegará esta noche.»; y, con el ajuste
    apagado y sin datos, «El espejo de incidencias no está activo en este entorno.»;
  - el aviso del modo prueba se suma a cualquiera de ellas.
- **Recuadro «Comprobación»**: las últimas importaciones (con el motivo si se rechazaron), el **recuento por estado** para
  comparar con la app externa, y **«Lo que no se pudo traducir»** (técnicos sin emparejar con su recuento, datos raros y datos recortados; con tope de 50 por tipo). El ejemplo es el número de la incidencia y enlaza con su ficha si está en la lista.
- Primeros días tras desplegar, Logística compara el recuento por estado y unas cuantas fichas con la app externa.

| Síntoma | Qué mirar |
|---|---|
| La franja dice que falta la copia de hoy | Que la app externa haya dejado el fichero en Drive; el espejo enseña la última buena |
| Copia rechazada | El motivo en «Comprobación»: forma de la base cambiada, copia vacía o por debajo del 90 % |
| Copia con error (franja roja) | El motivo en «Comprobación» y los logs: Drive o la base de datos; se reintenta sola en la pasada siguiente |
| Rechazada por el freno del 90 % y la bajada es real (p. ej. se archivaron incidencias) | Operación del administrador (guion privado): si la bajada es real, el freno compara con el `TOTAL` de la última importación `OK`, así que hay que hacer dos cosas en `Incidencia_importacion`: poner en esa última fila `OK` un `TOTAL` igual al de la copia nueva (o menor) y borrar la fila `RECHAZADO` de la copia nueva. La siguiente pasada (como mucho 30 min) la vuelve a leer y la aplica |
| Un técnico sale «sin emparejar» | Corregir el nombre en el ERP o añadir el taller externo; en la siguiente importación casa |
| Nadie importa nada | `incidencias.espejo.activo`, la carpeta compartida con la cuenta de servicio y los logs |
| Un técnico entra por la URL | Ve «No tienes acceso» (la API le da 403) |

## 9. Vuelta atrás

Basta volver a la versión anterior, que no conoce las tablas nuevas. Se pueden dejar o borrar. Como la etapa 1 solo lee y la app
externa no cambia, no hay datos que recuperar.

## 10. Ficha de decisión

El porqué completo está en el [spec](../superpowers/specs/2026-12-09-incidencias-espejo-design.md#2-decisiones).

| # | Decisión |
|---|---|
| D1 | Dos etapas: espejo de solo lectura ahora; trabajar en el ERP después. Nunca dos apps escribiendo |
| D2 | Incidencias es de LOGÍSTICA (y ADMIN); los técnicos solo figuran como «quién la repara» |
| D3 | «Igual, enganchado»: se ve lo mismo que en la app externa y lo que el ERP ya tiene se enlaza |
| D4 | Se pone al día cada noche desde la copia SQLite que la app externa deja en Drive; esa app no se toca |
| D5 | Tablas propias del ERP, pensadas para la etapa 2; se sustituye el espejo entero con frenos |
| D6 | «Quién la repara» sale de los técnicos del ERP o de una lista corta de talleres externos; si no casa, texto y aviso |
| D7 | Nueva sección del menú «Posventa › Incidencias», con contador rojo de avisos |
| D8 | Sin fotos en la etapa 1: se guardan los nombres y la ficha dice cuántas hay |
| D9 | Sin botones de acción ni arrastre en la etapa 1 |

## 11. Pruebas

- **Importador** con copias SQLite que generan las propias pruebas (nunca la real): una incidencia en cada estado, reemplazos en
  cadena, técnicos que casan y no, firmas, datos raros, los tres frenos, el `ERROR` de Drive (y de una librería nativa que no carga), los recortes, el tope de «no traducido», la copia más reciente y la
  importación al arrancar.
- **Reglas:** cada umbral en su borde (N y N+1 días), a quién le toca, garantía, «ya vino», origen y misma caja.
- **Autorización:** las rutas entran en la prueba de equivalencia de la 1.4.0; LOGÍSTICA y ADMIN pueden, TÉCNICO recibe 403.
- **Web:** pestañas, selector, filtros, búsqueda, tablero, ficha, franja en todas sus variantes, «Comprobación», marcas y menú
  según los roles.
