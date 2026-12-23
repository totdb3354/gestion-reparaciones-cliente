# Calibración de la tabla de puntos por «días mezclados» — diseño

- **Fecha:** 22/12/2026. Diseño hablado y aprobado por partes con el responsable de IT.
- **Versión:** 1.18.2 (reservada el 22/12 como 1.20.0; renumerada el mismo día). Sale después de la 1.18.0 (carga por puntos), en una versión propia con su paso por preprod.
- **Parte de:** la 1.18.0. Esta apaga la calibración por tiempo (spec
  [`2026-12-17-carga-por-puntos-design.md`](2026-12-17-carga-por-puntos-design.md) §10.1 y decisión
  [`2026-12-22-calibracion-por-tiempo-apagada.md`](../../decisiones/2026-12-22-calibracion-por-tiempo-apagada.md)) y deja la tabla
  en v7 a mano, con la tapa trasera sin sumar cuando va con un chasis.

## 1. Problema

La tabla de puntos por fila (`Dificultad_puntos`) dice cuánto vale cada tarea: batería 1, chasis 3, pantalla 1,5… Debe seguir lo que
cuesta de verdad cada trabajo. La calibración de la 1.18.0 medía el **hueco entre un teléfono y el siguiente** del mismo técnico.
Medida con los datos reales de producción, no sirve: casi todos los técnicos apuntan en tandas, así que el hueco mide cuándo apuntan,
no lo que cuesta la tarea («otro» salía a 1,60 y «abrir», como una batería). Por eso la 1.18.0 sale con la calibración apagada.

Una medida distinta, por **días mezclados**, se probó el 22/12 con 6 meses de producción y sí funciona: confirma la v7 en las tareas
principales y no depende de cuándo se apunta.

## 2. Decisiones

| # | Decisión |
|---|---|
| 1 | **Se mide por días mezclados:** cada día de un técnico es una ecuación (minutos del día = Σ unidades de cada tarea × minutos de esa tarea) y se resuelven cientos de días a la vez (§3). |
| 2 | **Ajuste con velocidad por técnico** (§3.4): corrige que una tarea la hagan sobre todo personas más rápidas o más lentas. |
| 3 | **La batería es la referencia y vale siempre 1.** Los puntos de cada fila = minutos de esa tarea ÷ minutos de una batería. Una referencia en minutos fijos escondería la mejora del taller: si todos van más rápido, todos los valores bajarían y los puntos por día no subirían. Los minutos se enseñan en «Medido» para vigilarlos. |
| 4 | **Una fila cambia sola solo si** no está a mano, tiene 40 unidades o más, su margen de precisión es de ±20 % o menos y el valor se mueve 0,05 o más (§4). |
| 5 | **Filas que se calibran:** chasis, pantalla, tapa, cámara, puerto de carga, Face ID, digitalizador, otro y pulido. **No:** batería (referencia), glass, marco y láser (los sigue llevando la igualación de glass), abrir y cerrar (a mano, 0,375 cada uno) y revisión (a mano). |
| 6 | **«Otro» lo calibra el sistema** (con la medida del 22/12 pasaría de 0,75 a unos 0,9). |
| 7 | **El día 1, primero la calibración y después la igualación de glass**, para que glass se iguale con la tabla recién calibrada. |
| 8 | **Lectura del texto (§5):** puerto de carga pasa a ser tarea propia a **1,2**; vibrador / taptic, un tipo de «otro»; «cámara frontal», cámara; las faltas de abrir y cerrar se reconocen. |
| 9 | **La tapa escrita a mano en un «otro» se queda como está** (era de antes de que existiera la línea de tapa; hoy no pasa). |
| 10 | **Abrir y cerrar** se quedan a mano en 0,375 cada uno (0,75 el par solo). La medida del par solo (~1,25) no se aplica. |
| 11 | Como cualquier cambio de la tabla, **cada calibración recalcula el histórico** (nivel, objetivo y Estadísticas), igual que en la 1.18.0. |

## 3. La medida

### 3.1 Ventana y equipo

- **Ventana:** la del nivel (`Niveles.desde(mes)` … `Niveles.hasta(mes)`): los 6 meses anteriores al mes en curso, desde el suelo.
- **Técnicos:** los del grupo **Taller**, **activos o no** (un técnico que se fue sigue aportando sus días). Apoyo no entra.

### 3.2 Días que valen

Un día de un técnico entra si:
- tiene horario ese día (`Horario.horasDe(día) > 0`) y no es festivo;
- no es un día que no viene (`Ausencia`);
- no es un **día de glass** (`DiaDeLinea`: 90 % o más de sus puntos en la línea de glass). Esos días los usa la igualación y no
  dicen nada de las tareas de taller;
- tiene algún trabajo anotado en su horario.

**Minutos del día** = `Horario.horasDe(día) × 60` del técnico (los mismos que cuentan las jornadas). Lo anotado como **horas extra no
entra** (ni sus unidades ni sus minutos), igual que en la prueba del 22/12.

**Recorte:** se quitan el 5 % de días con menos y el 5 % con más «puntos v7 por hora de horario» (unidades × valor v7 ÷ horas), para
sacar días partidos o anotados de golpe.

Con **menos de 200 días** después del recorte no se calibra ese mes (va al Log y se queda todo como está).

### 3.3 Unidades de cada día

Cada evento del ERP (`Tareas.eventos` → `Reparaciones.asignar` → `Puntos.calcular` → `Jornadas.marcar`) que no es extra es **una
unidad** de su variable. **No se aplican las reglas de combinación** (segunda principal al 50 %, tapa con chasis, topes): se mide lo
que cuesta cada trabajo hecho, no lo que se paga.

| Variable | Tareas |
|---|---|
| bateria, chasis, pantalla, camara, tapa, puerto_carga, face_id, digitalizador | la de su nombre |
| otro | `OTRO` y `SIN_COMENTARIO` |
| pulido | `PULIDO` y `PULIR` |
| glass_marco | `GLASS` y `MARCO` juntos (casi siempre van a la vez y no se pueden separar) |
| laser | `LASER` |
| abrir, cerrar | `ABRIR`, `CERRAR`; `ABRIR_CERRAR` cuenta 1 en cada una |
| otro_refurbish | `OTRO_REFURBISH` |

Una variable con **menos de 40 unidades** en la ventana se junta con las demás de pocas unidades en una sola, «pocas», que no da
valor a ninguna fila ese mes.

### 3.4 Ajuste con velocidad

Modelo: **minutos del día = (Σ unidades_k × m_k) ÷ s_t**, con m_k los minutos de cada variable y s_t la velocidad del técnico
(> 1 = más rápido; la media de las velocidades, ponderada por días, vale 1).

- Se alterna: **m** por mínimos cuadrados **no negativos** (NNLS, Lawson–Hanson, sin término independiente) sobre las unidades ÷ s;
  **s_t** por mínimos cuadrados con cada técnico por separado; se normaliza la media de s a 1.
- Hasta que ningún m_k cambie más de un 0,01 % o 200 vueltas.
- Para que sea rápido, el NNLS trabaja sobre la matriz de Gram (AᵀA, de 17 × 17 como mucho) y no sobre los cientos de días.

### 3.5 Puntos y margen de precisión

- **Valor medido** de una fila = m_k ÷ m_bateria × valor vigente de la batería (1), **con dos decimales**.
- **Margen:** se repite el ajuste **200 veces** con los días sorteados con reposición (semilla fija = año × 100 + mes, para que el
  mismo mes dé siempre lo mismo), cada vez empezando desde el resultado completo. Margen de una fila = la mitad del intervalo del 5 %
  al 95 % de su cociente con la batería, en % de su valor medido.
- Tiempo objetivo: menos de 30 s para los 6 meses de producción. Se mide en la prueba con la copia de producción (§9.2).

## 4. Qué hace con cada fila

Para cada fila calibrable (decisión 5), cada mes:

| Situación | Valor vigente (`PUNTOS`) | Valor del ERP (`PUNTOS_ERP`) | Se guarda la medida |
|---|---|---|---|
| Menos de 40 unidades | no cambia | no cambia | sí (unidades) |
| Margen > ±20 % | no cambia | no cambia | sí |
| Puesta a mano (`A_MANO`) | no cambia | **sí**, si pasa el margen (para verlo en tenue al lado) | sí |
| Pasa el margen y se mueve < 0,05 del valor del ERP | no cambia | no cambia | sí |
| Pasa el margen y se mueve 0,05 o más | **= medido** | **= medido** | sí |

«La medida» son las columnas `MEDIDO` (valor medido), `MARGEN` (%), `MINUTOS` (m_k), `CASOS` (unidades) y `CALCULADO_AT`.
La batería guarda sus minutos y unidades (para «Medido») pero su valor no cambia.

Cada calibración va al Log (`CALIBRACION_PUNTOS`): días usados, minutos de una batería y, de cada fila que cambia, antes y después;
de las que no, por qué en una palabra (pocas, margen, a mano, igual).

## 5. Lectura del texto

En `Tareas.categoriaOtro` / `deCategoria` (lo usan la carga por puntos y las Estadísticas):

1. **Puerto de carga, tarea propia.** «puerto de carga», «puerto carga», «flex de carga» y lo demás que hoy cae en «puerto de carga
   (otro)» pasa a `Tarea.PUERTO_CARGA` (principal; la segunda principal va al 50 %; ya no cuenta en el tope de «otro»).
   **Excepciones:** «puerto sim» y «puerto esim» no son puerto de carga (texto libre); «limp… puerto carga» sigue siendo lavado.
2. **Vibrador:** «vibr…» y «taptic» → «otro» con detalle «vibrador» (vale «otro»; antes caía en texto libre).
3. **Cámara:** un texto con «camara» o «cam frontal» sin «lente» → `Tarea.CAMARA` (0,7). «lente camara» sigue siendo «otro».
4. **Faltas en abrir y cerrar:** palabras que empiezan por «abri» o por «cer», una o más «r», «ar» («cerar», «cerrrar») se leen como
   abrir y cerrar. Se busca el **principio de palabra** («fabricante» no es abrir).

Cada regla con sus pruebas, también las que no deben cambiar. El histórico se recalcula: los puertos de carga pasados pasan de ~0,72
a 1,2 (con las reglas de combinación).

## 6. Tabla de partida (migración)

`sql/migracion-calibracion-dias.sql` (relanzable) y `sql/vuelta-atras-calibracion-dias.sql`:

1. Copia `Dificultad_puntos_antes_cal` (la vuelta atrás la usa).
2. `ALTER TABLE Dificultad_puntos ADD COLUMN IF NOT EXISTS MEDIDO DECIMAL(5,3) NULL, ADD COLUMN IF NOT EXISTS MARGEN DECIMAL(5,1) NULL`.
3. **Puerto de carga:** si `PUNTOS` = 1,5 (la v7, sin tocar) → `PUNTOS = PUNTOS_ERP = 1,2`. Si alguien lo cambió, se queda su
   valor y pasa a `A_MANO`.
4. **Filas calibrables** (decisión 5): si `PUNTOS` es el de la v7 → `PUNTOS_ERP = PUNTOS`, `A_MANO = FALSE`. Si es otro (alguien lo
   cambió a mano con la 1.18.0) → `A_MANO = TRUE`, para que la calibración no lo pise.
5. La vuelta atrás devuelve `PUNTOS`, `PUNTOS_ERP` y `A_MANO` de la copia y quita las dos columnas.

## 7. La tarea de cada hora

`RendimientoService.tareaHoraria()`, en este orden:
1. **Calibración**, si no se completó este mes (`Parametro CALIBRACION_MES` ≠ mes en curso). Se marca al terminar; si falla, se
   reintenta en una hora.
2. **Igualación de glass**, como en la 1.18.0 (una vez al mes). Mide R con la tabla recién calibrada.
3. Si la tabla cambió en 1 o 2: aviso a la foto de las Estadísticas y `rehacerMes`.
4. Estimación del día, como ahora.

El cálculo no toca el cerrojo de `rehacerMes`: lee, calcula y escribe las filas; el rehacer va después.

## 8. Pantalla «Puntos por fila»

> **Cambio del 23/12 (decisión del responsable de IT, prototipo
> [`2026-12-23-puntos-solo-tarea-y-puntos-prototipo.html`](assets/2026-12-23-puntos-solo-tarea-y-puntos-prototipo.html)):** la
> columna «Medido» **no se enseña**. «Puntos por fila» se queda con **Tarea y Puntos** (fuera también «Principal» y «Cómo la
> reconoce el ERP») y comparte la pestaña **«Puntos»** con «Estimación por asignación», que deja de ser una pestaña propia
> (`?pestana=estimacion` abre «Puntos»). En las dos tablas lo que calcula el ERP sale **atenuado**; lo puesto a mano, en negrita,
> con un botón **«↺ ERP …»** que lo devuelve al valor del ERP (sustituye a la «×», que parecía una multiplicación). Batería,
> abrir, cerrar y revisión salen normales y sin botón. El servidor sigue armando el texto de «Medido» (API sin cambios) y lo
> guarda en el Log. Lo de abajo queda como diseño de ese texto.

Lo único que cambia es la columna **«Medido»**, que pasa a explicar cada fila (texto armado en el servidor):

| Fila | Texto (ejemplos) |
|---|---|
| Batería | «referencia · 1 punto = 20,5 min · 3.175 casos» |
| Calibrable, aplicada | «medido 3,26 · 66,6 min · ±7 % · 896 casos · aplicado el 01/01» |
| Calibrable, sin cambio | «medido 0,82 · 16,8 min · ±9 % · 293 casos · igual» |
| Calibrable, poco precisa | «medido 1,25 · ±35 % · 258 casos · poco preciso, no se aplica» |
| Calibrable, pocos casos | «pocos casos (12; hacen falta 40)» |
| Calibrable, a mano | «medido 0,92 · ±12 % · manda el valor a mano» |
| Antes de la primera calibración | «se mide el día 1 con los días de trabajo» |
| Glass, marco, láser | lo de la igualación, como en la 1.18.0 |
| Abrir, cerrar, revisión | «a mano» |

Las filas calibrables vuelven a tener valor del ERP en tenue y «×» cuando están a mano (como glass, marco y láser en la 1.18.0).
«Cómo la reconoce el ERP» se actualiza para puerto de carga, cámara y otro.

**En el móvil:** la columna «Medido» parte el texto en varias líneas (`whitespace-normal` con `max-md:min-w-56`, como el texto de la
igualación en la 1.18.0); la tabla sigue con su desplazamiento horizontal y la primera columna fija. El escritorio no cambia de
anchos: prueba visual a 0 px salvo la columna «Medido».

Antes de tocar la web, **prototipo HTML** de la tabla con los textos de arriba a 1280 y 390 px, aprobado por el responsable de IT;
copia en `docs/superpowers/specs/assets/`.

## 9. Pruebas

### 9.1 Unitarias (lógica pura)

- **Ajuste:** días inventados con minutos conocidos por tarea y velocidades conocidas → recupera m y s con < 1 % de error; con
  velocidad 1 para todos, da lo mismo que el ajuste sin velocidad; NNLS nunca da negativos.
- **Margen:** mismo mes → mismo margen (semilla fija); con días muy ruidosos el margen pasa del 20 %.
- **Reglas del §4**, una por fila de la tabla; batería nunca cambia; abrir, cerrar, revisión, glass, marco y láser nunca cambian.
- **Días del §3.2:** ausencias, festivos, días de glass, horas extra y el recorte del 5 %.
- **Texto (§5):** cada caso nuevo y cada excepción.
- **Tarea de cada hora:** orden calibración → igualación → rehacer; una vez al mes; reintento si falla.

### 9.2 Con la copia de producción

La copia diaria del ERP (la de la carpeta compartida de «Calidad taller») pasada por el mismo camino del servidor, ventana de
diciembre de 2026: los cocientes deben caer dentro de lo medido el 22/12 con velocidad (chasis ~3,3, otro ~0,9, pulido ~0,8,
pantalla ~1,25 con margen > 20 %), y el tiempo, por debajo de 30 s. Resultado, con nombres, solo en los apuntes privados.

### 9.3 Preproducción

Migración, servidor y web; primera calibración forzada (borrando `CALIBRACION_MES`); comprobar Log, «Medido», que la igualación va
detrás y que las Estadísticas se rehacen. E2E de «Puntos por fila» con datos creados por API y limpieza.

## 10. Servidor

- `rendimiento/CalibracionDias.java` (nueva, pura): días, unidades, ajuste, margen y decisión por fila (§3-4).
- `rendimiento/Nnls.java` (nueva, pura): Lawson–Hanson sobre la matriz de Gram.
- `RendimientoService`: `calibrar()` con la medida nueva; `tareaHoraria()` con el orden del §7; `textoMedido` para la columna.
- `IgualacionGlass.calculaElErp` → la del ERP son las tres igualadas **y** las calibrables.
- `DificultadPuntosDAO`: guardar `MEDIDO` y `MARGEN`; `guardarErp` solo cuando se aplica.
- `estadisticas/Tareas.java`: §5. `TextosPuntos`: textos de «Cómo la reconoce el ERP».
- `CalibracionFilas.java` (la de los huecos) **se borra**, con sus pruebas.
- API: `FilaPuntosVista` cambia `igualado` por `medido` (texto de la columna); se regenera el OpenAPI y `schema.d.ts`.

## 11. Despliegue

Migración → servidor → web, como la 1.18.0. Aditivo (dos columnas). Tras el despliegue, la primera calibración se hace sola en la
siguiente vuelta de la tarea de cada hora si el mes no está calibrado. Vuelta atrás: el script de la migración y las imágenes
anteriores.

## 12. Fuera de alcance

- Fijar a mano el valor del par abrir + cerrar solo (se queda 0,75).
- Valores propios por tipo de «otro» (altavoz, botonera…): con los datos de hoy no se distinguen.
- Un botón para relanzar la calibración a mano.
- Enseñar la velocidad de cada técnico.
- Recalibrar las reglas de combinación (50 %, 0,25, topes).
