# Pedidos · Fase 1 del Simulador: reserva de IMEI para los pedidos de Geekmarket

Fecha: 2026-11-30 · Estado: **en producción** (ver abajo) · Prototipo: `assets/2026-11-30-pedidos-simulador-geekmarket-prototipo.html`
Datos privados (cliente, id de la hoja, cuentas): en `Apuntes/simulador-integracion/`, fuera del repo.

> **Estado a 01/12/2026: lo que se hizo de verdad.** Este spec es el diseño inicial; la referencia viva es
> `docs/modulos/pedidos.md` §2.4 y §2.5. Diferencias con lo de abajo:
> - **El ERP solo lee el Simulador (0.9.51).** No escribe la L ni se pica en el ERP: el §6 entero, el punto 4 del §1, la columna
>   `ESCRITA_SIMULADOR_EN` del §5 y la cuenta de Editor no se hicieron. La vista «Simulador» es de solo lectura y logística teclea el
>   IMEI en la hoja, como siempre. Decisión de negocio del 30/11 y el 01/12: «que solo escriban en el Simulador, que es lo que manda».
> - **La L:** vacía o cualquier texto → pendiente con reserva; IMEI → cerrada; «cancel…», «anul…» o «no …» → Cancelado; fila
>   borrada → cerrada en la segunda lectura. Se leen 5.000 filas, no 3.000.
> - **Reserva real con el bot (0.9.52, `PEDIDOS_SIMULADOR_AL_BOT`):** a diferencia del §7, las reservas del Simulador sí van al bot y
>   pasan a «Pedidos realizados». Si se teclea otro IMEI, se borra la línea o se apaga el Simulador, el bot devuelve el reservado.
> - **Tabla 4.2 nueva (0.9.52):** exacto → C → C de otro color → N/A → B → B de otro color → N/A de otro color, siempre del mismo formato.
> - **0.9.51.1 y 0.9.51.2:** la celda y el panel enseñan los avisos como en Pedidos, y los textos hablan del Simulador, no de ShippyPro.

## 1. Objetivo

El cliente de Geekmarket es el de más volumen de la venta directa. Sus pedidos ya llegan solos al «Simulador de movimientos»: un
Apps Script lee el correo de Geekmarket, el encargado revisa el pedido en la pestaña «Geekmarket» y el script lo escribe en
«Registro actividad» con una fila por móvil y **el IMEI vacío**. Hoy logística busca los móviles y teclea los IMEI a mano.

Con esta fase el ERP:

1. lee esas filas;
2. reserva un IMEI concreto en cada una con la reserva de la 0.9.48 (reglas de las webs);
3. deja que logística pique el IMEI en «Pedidos», como en Amazon y las webs;
4. **escribe el IMEI picado en la columna L de esa fila del Simulador**, que es lo que hoy hace la persona.

Así el móvil queda apartado desde que el pedido entra hasta que se pica, también frente a Amazon y las webs. La lógica de stock
del script de Geekmarket (Public Stock List) no ve esas reservas.

## 2. Alcance

Dentro:
- Lectura periódica de «Registro actividad». Solo entran las filas del cliente de Geekmarket (ajuste), de móvil, con el IMEI
  vacío y de los últimos 14 días.
- Una vista **«Simulador»** dentro de «Pedidos» (§8), con reserva, celda, historial y confirmación.
- Escritura del IMEI confirmado en la columna L, con comprobaciones (§6).

**Entregas:**
1. **Hoy: lectura, reserva y vista.** Logística ve el reservado en el ERP y lo teclea en la L del Simulador, como siempre. El ERP
   lo recoge en la siguiente pasada y cierra la línea.
2. **Mañana: picar en el ERP y escribir la L**, detrás del ajuste `pedidos.simulador.escribir`.

Fuera (fase 2, sustitución del Simulador):
- los demás clientes de la venta directa;
- Holded y el número de factura;
- el Panel de Control, el verificador y el bot de WhatsApp;
- las pestañas del Simulador;
- la lógica Fácil / Media / Difícil del script de Geekmarket, que se queda como está.

## 3. Qué no cambia

| Sistema | Por qué no le afecta |
|---|---|
| Script de Geekmarket | Escribe las filas al final, como hoy. El ERP no toca sus pestañas |
| `GTX.gs` | Exige que el IMEI ya esté en el Simulador para dar de alta la línea E. El IMEI escrito por el ERP es justo lo que necesita. Solo añade filas al final y no reordena |
| Descuento a «Pedidos realizados» (`Deduccion_IMEIs.gs`) | Lee la columna L por su cuenta, sin `onEdit` |
| Verificador de SKU | Lee la hoja cada 30 minutos por su web app |
| Contabilidad (Holded) | Lee la copia xlsx de la hoja. Una L escrita por el ERP es igual que una tecleada |

Las escrituras por la API de Sheets no disparan los `onEdit` de la hoja. Nada de lo conocido depende de uno.

## 4. Lectura

- **Fuente:** la pestaña «Registro actividad» de la hoja del Simulador (ajuste `pedidos.simulador.hoja`). Se lee con
  `ClienteSheets` y la cuenta de servicio del ERP.
  - Solo se piden **las últimas 3.000 filas**, de la A a la L. La hoja tiene más de 63.000.
  - Las columnas se localizan por el nombre de la cabecera: Order id, Fecha, Cliente, SKU, IMEI.
  - Si falta alguna columna, la lectura se rechaza y se conservan los datos anteriores.
- **Frecuencia:** en la misma vuelta que ShippyPro, cada 5 minutos, que es el mismo ritmo del script de Geekmarket. Cada fuente
  va por separado: si el Sheet falla, ShippyPro sigue. Se avisa con la misma píldora que las demás fuentes.
- **Qué fila entra:**
  - Cliente = ajuste `pedidos.simulador.cliente`, sin distinguir mayúsculas.
  - SKU de móvil según el maestro (`AceptaSku` lo conoce). El GLS24 y los demás cargos se ignoran.
  - IMEI vacío.
  - Fecha de los últimos 14 días.
- **Identidad de una línea:** canal Simulador, PEDIDO = Order id y POSICION = su orden entre las líneas de móvil de ese pedido
  con el mismo SKU (1.ª, 2.ª…). **No vale el número de fila:** una línea cancelada se borra del Simulador y las de debajo
  suben. El número de fila de cada lectura se guarda solo para enseñarlo y para escribir (§6). Antes de escribir se vuelve a
  buscar la fila.
- La fecha de 14 días solo cuenta **para entrar**: evita importar al encenderlo líneas viejas que se quedaron sin IMEI. Una vez
  dentro, la línea sigue pendiente mientras exista en el Simulador con la L vacía, sin límite de días, igual que una fila de
  ShippyPro mientras ShippyPro la da por pendiente.

## 5. Datos y estados

Las filas van en `Pedido_fila` con `ORIGEN = 'SIMULADOR'` y `CANAL = 'SIMULADOR'` (valor nuevo del enum `Canal`, etiqueta
«Simulador»). Además:
- PLATAFORMA = el cliente;
- FECHA = la del Sheet;
- SKU, PEDIDO y POSICION como en §4.

**Migración aditiva:** una columna `ESCRITA_SIMULADOR_EN` (fecha y hora; nula hasta que se escribe la L). El motivo de un fallo de
escritura va al historial (`Pedido_fila_cambio`).

Cómo evoluciona una fila en cada pasada:

| En el Sheet | En el ERP |
|---|---|
| Fila nueva que cumple §4 | Se crea viva y se le reserva un IMEI (§7) |
| La L ya tiene un IMEI que no viene del ERP (tecleado a mano) | La fila toma ese IMEI y se cierra: gana el Simulador. Su reserva se quita (motivo `TECLEADO_EN_SIMULADOR`) |
| La L tiene el IMEI que escribió el ERP | Nada: es el estado normal tras escribir |
| La línea ya no está (cancelada: se borra), o cambian el Order id, el cliente o el SKU | La fila se cierra y su reserva se libera (motivo `FILA_CAMBIADA`). Se avisa en el historial |
| La línea desaparece **después** de tener IMEI | Se cierra con aviso. **No se devuelve el móvil a stock:** el Panel ya lo pasó a «Pedidos realizados» y la vuelta se hace a mano, como hoy (automatizarlo es de la fase 2) |
| En la L hay una palabra de cancelar: empieza por «cancel» o «anul», o su primera palabra es «no» («no», «no se envía») | Marca **Cancelado** de «Pedidos» (nota «Simulador: <texto>»): no cuenta como pendiente y su reserva se libera |
| En la L hay cualquier otro texto («rev» = el móvil se está revisando, «otro color», «nd»…) | **Como la L vacía** (decisión de Imad, 30/11): sigue pendiente y **mantiene su reserva**; sin marca. Así el móvil que se está revisando no se da a otro pedido |
| Un IMEI que ya está en otra línea | No se pone; la línea queda En revisión con la nota «Simulador: IMEI repetido» hasta que alguien lo corrija |
| La L vuelve a quedar vacía | Se quita la marca del Simulador y vuelve a reservar |
| La línea ya estaba cerrada con un IMEI y en la L cambian ese IMEI por otro | **Manda el Simulador:** el ERP pone el nuevo y apunta el cambio en el historial |
| La línea ya estaba cerrada con un IMEI y vacían la L | Se reabre sin IMEI y vuelve a esperar reserva |

**Cancelaciones (datos del 30/11):** mientras el vuelco del script siga en SIMULACRO, los pedidos se pasan a Registro a mano y las
líneas «No servir» llegan con «cancelar» en la L (3 en el pedido de hoy). Las canceladas de verdad se borran del Simulador (Imad, 30/11); las palabras de cancelar son la red por si se escriben. En los últimos 14 días
hubo, en la L de las líneas de Geekmarket: «rev» 16, «cancelar» 3, «no» 2 y «otro color» 3.

Las filas del Simulador **no** entran en lo que es solo de ShippyPro:
- etiquetas, envíos y «falta enviar»;
- el libro de Amazon;
- el plugin web y los «sincronizados»;
- la lista `/vendidos` que se manda al bot, porque el Panel ya lee el Simulador por su cuenta.

Las consultas que filtran por `ORIGEN = 'SHIPPYPRO'` ya las dejan fuera. Las que filtran por canal o por «filas vivas» se revisan
una por una en el plan.

## 6. Picar y escribir en el Simulador

1. Logística pica el IMEI en la celda, con el mismo flujo y las mismas validaciones que una fila de ShippyPro:
   - modelo, capacidad y formato;
   - IMEI duplicado en otra fila;
   - si pica otro distinto del reservado, la reserva queda sustituida.
2. Al confirmar, el ERP **vuelve a leer las últimas filas del Sheet** y busca la línea por Order id + SKU + orden (§4). Escribe en
   la L de esa fila **solo si** se cumple todo esto:
   - el Order id, el cliente y el SKU siguen siendo los de la fila;
   - la L está vacía, o tiene el IMEI que escribió el propio ERP en esa fila, que es el caso de un cambio de IMEI.
   
   Se escribe como texto (`valueInputOption=RAW`), igual que lo deja `GTX.gs`.
3. **Resultado:**
   - Si se escribe, se guarda `ESCRITA_SIMULADOR_EN` y en el historial queda «Escrito en el Simulador · fila N». En la celda sale
     «→ Simulador hh:mm».
   - Si no se cumple alguna comprobación, **no se escribe**. La celda sale en naranja con «NO ESCRITO» y el historial dice por qué
     (p. ej. «en el Simulador ya pone 35…»). Lo resuelve una persona: corrige en el Simulador o en el ERP.
   - Si la escritura falla por la red o la API, se reintenta en las pasadas siguientes mientras la fila siga igual.
4. Quitar el IMEI en el ERP después de escrito **no borra** la L. Sale un aviso para que lo corrijan en el Simulador.

**Permisos:** la cuenta de servicio del ERP se comparte como **Editor** en la hoja real y en la copia de pruebas. La escritura usa
un cliente aparte con alcance `spreadsheets`; la lectura de la pieza 2 sigue con `spreadsheets.readonly`.

## 7. Reserva

- Se usa `Reparto` con el canal Simulador y **las reglas de las webs** (tabla 4.2):
  - puesto 1: el SKU exacto;
  - si el pedido es A o A100: N/A (puesto 2) o B/C (puesto 3) del mismo color y formato;
  - nunca otro formato ni otro color, ni Ms ni ID.
- **Prioridad** entre filas que esperan a la vez: Amazon y Amazon Stockroom → Distribuidores → **Simulador** → Particulares →
  BackiPhone.
- Como en la 0.9.48, una reserva hecha nunca se quita para dársela a otro canal.
- Con `pedidos.reserva.al-bot` apagado, las reservas del Simulador no le llegan al bot. Al bot llega el IMEI cuando está en la L,
  a través del Panel, como hoy.

## 8. Pantalla

- **Vista aparte, igual que «Pedidos».** A la derecha de la cabecera de «Pedidos» hay un selector **«Pedidos | Simulador
  (n)»**, el mismo que «Móviles | Por pasar a NSYS | Qué revisar» de Stock de teléfonos. «n» son las líneas sin IMEI.
  - «Pedidos» queda como hoy: Amazon y webs, **sin ninguna línea del Simulador**.
  - «Simulador» es **la misma tabla** (mismo componente): Fecha, Plataforma (el cliente), SKU, IMEI y Pedido (el Order id). Tiene
    los mismos contadores, filtros por columna, panel de la fila e historial, pero solo con las líneas del Simulador.
  - Sin stock: celda vacía, como en «Pedidos». Solo cuenta en el contador y sale en el historial.
- **Celda:**
  - «→ Simulador hh:mm» cuando se ha escrito;
  - «NO ESCRITO» en naranja cuando no se ha podido;
  - «del Simulador» cuando lo tecleó una persona allí.
- **Historial:** «Leída del Simulador», «Reservado», «Confirmado», «Escrito en el Simulador», «No escrito», «Tecleado en el
  Simulador» y «Fila cambiada».
- El técnico no ve «Pedidos», como hoy.

## 9. Ajustes y vuelta atrás

| Ajuste | Valor |
|---|---|
| `pedidos.simulador.activo` | `false` por defecto |
| `pedidos.simulador.hoja` | Id de la hoja (en Apuntes; preprod apunta a la copia de pruebas) |
| `pedidos.simulador.cliente` | Nombre del cliente (en Apuntes) |
| `pedidos.simulador.escribir` | `false` por defecto. Permite encender primero solo la lectura y la reserva, y después la escritura |

**Vuelta atrás:** apagar `activo`. Las filas del Simulador quedan como historial y sus reservas se liberan en la siguiente pasada.
En el Sheet no queda nada más que los IMEI ya escritos, que son los mismos que habría tecleado logística.

## 10. Pruebas

- **Unitarias:**
  - lectura: cabecera por nombre, filtro de §4 y rechazo si falta una columna;
  - plan de altas y cierres (tabla de §5);
  - las comprobaciones antes de escribir (§6);
  - prioridad de canal en `Reparto`.
- **Integración:**
  - `ClienteSheets` con un servidor falso (lectura de las últimas filas y escritura de una celda);
  - consultas que no deben ver las filas del Simulador (etiquetas, `/vendidos`, libro de Amazon).
- **E2E en preprod con la copia de pruebas de la hoja:**
  - un pedido de Geekmarket escrito por el script en modo real sobre la copia;
  - reservas;
  - picado del reservado y de otro;
  - L escrita;
  - tecleo a mano;
  - fila borrada;
  - L ocupada.
  
  Se limpia al acabar. Nunca se prueba en producción.

## 11. Pendientes (no bloquean)

- Qué rellena la columna R (fecha y hora sin cabecera) de Registro actividad.
- Comparar con datos reales la propuesta del script de Geekmarket con la reserva del ERP, durante unos días.
- Fase 2: sustitución completa del Simulador (análisis en Apuntes).
