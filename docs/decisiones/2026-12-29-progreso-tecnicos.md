# El técnico ve la misma cifra que el panel, y cada día se guarda al cerrarlo

Fecha: 29/12/2026 · Versión: 1.21.0 · Módulo: [rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§2.10) · Spec:
[2026-12-29-progreso-tecnicos-design.md](../superpowers/specs/2026-12-29-progreso-tecnicos-design.md) · Decisión anterior:
[2026-12-28-salida-del-dia.md](2026-12-28-salida-del-dia.md)

## Contexto

- El técnico solo ve su lista de pendientes. Cómo va su día lo ve quien reparte, en la barra verde del panel de carga.
- El responsable no puede saber cuántos días llegó cada uno al 100 %: el panel solo enseña hoy.
- Un día pasado no se puede volver a calcular. No se guarda qué tenía pendiente cada uno, y lo hecho cambia si cambian la tabla de
  puntos o el horario.

## Decisión

- **Una sola cifra.** La barra del técnico es el «% hecho» del panel (alcance Total), con su mismo redondeo. El panel, la barra y el
  cierre del día sacan la carga de `CargaPanelService`.
- **Solo porcentajes.** La respuesta del técnico no lleva puntos ni la cifra de su objetivo.
- **Una foto por técnico y día** (`Progreso_dia`), que guarda la tarea de cada hora al cerrar el día. La fila dice qué pasó; si suma o
  corta se decide al leer.
- **Racha:** días laborables seguidos al 100 %. Un día con todo terminado, o que no se trabaja, ni suma ni corta.
- **Va en la cabecera de la web**, en todas las pantallas, y el detalle se abre al pulsarla.
- **También en la cabecera del formulario de reparación** (30/12), una sola a la vista cada vez.
- **Lo que se repite en el fuego va con `element.animate`**, no con animaciones CSS (30/12).
- **Historial e IMEIs, solo con LOGISTICA**, en la web y en el servidor.
- **«Racha» es solo la de días.** La mejor media de 20 jornadas se llama «Mejor tramo» en pantalla.
- **En dos entregas** (30/12). La 1.21.0 lleva la vista del técnico y el servidor entero, con la foto diaria: la racha la necesita y la
  pestaña del responsable, «Días al 100 %», nacerá con histórico. La pestaña va en la segunda, aún sin número.

```mermaid
flowchart LR
  C[CargaPanelService] --> P[Panel de carga]
  C --> B[Barra del técnico]
  C --> X[Cierre del día] --> F[(Progreso_dia)]
  F --> R[Racha y mejor racha]
  A[(Ausencias, festivos<br/>y horarios de ahora)] --> R
  R --> B
  R --> D[GET dias-100<br/>sin pantalla todavía]
```

## Por qué

- **Si las dos cifras pudieran ser distintas, habría que explicar cuál vale.** Con un solo cálculo no hay discusión, aunque la barra baje
  cuando el panel baja (por ejemplo, al marcar que sale más tarde).
- **Decidir al leer arregla el pasado solo:** si mañana se marca que ayer no vino, su racha se corrige sin rehacer nada.
- **Un día terminado sin llegar al 100 % no corta** porque el técnico no decide cuánto se le asigna.
- **En la cabecera** se ve desde cualquier pantalla y Mis pendientes no pierde sitio.
- **El formulario tapa la cabecera de la web**, y es donde está el técnico cuando la barra sube.
- **React escucha `animationiteration` en la raíz:** cada vuelta de una animación CSS sin fin despertaba el hilo principal, también con la
  pantalla en reposo. Las lanzadas con la API no emiten ese evento. El movimiento se sigue escribiendo en `fuego.css`.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Una cifra propia para el técnico (sin las bajadas) | Diría algo distinto del panel |
| Recalcular los días pasados al leer | Faltan los datos de ese día y el resultado cambiaría con la tabla de puntos |
| Guardar en la fila si suma o corta | Marcar después una ausencia obligaría a rehacer filas |
| Usar la fórmula antigua si fallan los puntos | La barra saltaría sin motivo. Se responde 503 y la web deja lo que tenía |
| Una franja en Mis pendientes | Quita sitio a la lista y solo se ve allí |
| Dejar la barra solo en la cabecera de la web | No se vería subir hasta cerrar el formulario |
| Una recarga propia del progreso en el formulario | La regla general de la web ya lo pide tras cada escritura: se pediría dos veces |
| Dejar las animaciones sin fin en CSS | Gastan hilo principal en los PC del taller aunque no pase nada |
| Decir al guardar cuánto suma cada trabajo | Enseñaría los puntos por la puerta de atrás |
| Rellenar rachas de antes de la instalación | No hay datos fiables |

## Consecuencias

- El histórico empieza el día que se instala la migración.
- Cada escritura del taller hace que los técnicos conectados pidan su progreso. El cálculo se comparte entre todos: vale hasta la siguiente
  escritura y 10 s como mucho.
- Si el servidor está parado más de 7 días, los más antiguos se quedan sin foto: ni suman ni cortan.
- Un trabajo de varios días guardado de golpe cuenta el día en que se guarda.
- Quien solo tiene TECNICO o RENDIMIENTO deja de ver Historial e IMEIs. Lo que haya que corregir se le dice a logística.

## Cómo volver atrás

Poner la versión anterior del servidor y de la web, las dos a la vez: no leen `Progreso_dia` ni `PROGRESO_CERRADO_HASTA`, y Historial e IMEIs vuelven a
abrirse. La tabla puede quedarse o borrarse después con `DROP TABLE Progreso_dia`, junto con el parámetro; al borrarla se pierden las
rachas. Si se deja y se vuelve a la 1.21.0, el cierre recupera como mucho los 7 últimos días.
