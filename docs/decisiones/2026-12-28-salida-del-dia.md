# La salida del día cambia solo el panel de carga

Fecha: 28/12/2026 · Versión: 1.20.0 (número reservado; el final lo fija el orden de salida) · Módulo:
[rendimiento-y-carga.md](../modulos/rendimiento-y-carga.md) (§2.8 y §2.9) · Spec:
[2026-12-28-salida-del-dia-design.md](../superpowers/specs/2026-12-28-salida-del-dia-design.md) · Decisión anterior:
[2026-12-23-objetivo-por-racha-y-mejor-semana.md](2026-12-23-objetivo-por-racha-y-mejor-semana.md)

## Contexto

- El 100 % de cada técnico en el panel de carga es su objetivo × las horas de hoy de su horario ÷ 8.
- Hay técnicos con jornada reducida que por temporadas se quedan horas extra, a veces sabiéndolo el mismo día. Su barra sale llena
  antes de tiempo y quien reparte no ve cuánto trabajo les cabe. Si alguien se va antes, pasa lo contrario.
- «Hecho hoy», en la burbuja de la fila, contaba asignaciones cerradas. Para saber qué había hecho cada uno había que ir al
  historial.

## Decisión

- **Una salida del día:** RENDIMIENTO y ADMIN marcan desde el panel a qué hora sale un técnico, solo hoy o cada día hasta una fecha.
  Se guarda en una tabla nueva, `Salida_dia`, una fila por técnico y día.
- **Solo cambia las horas de hoy del panel de carga** (D1 del spec). No toca jornadas, nivel, racha, objetivo, Estadísticas ni el
  reparto automático de glass, y guardar no rehace ningún mes.
- **La burbuja de la fila** pasa a ser el Tooltip del ERP y «Hecho hoy» cuenta lo guardado hoy por pieza o tarea, con etiquetas y
  orden fijos. Los recuentos salen de los mismos eventos que los puntos de hoy (D9-D12).

## Por qué

- **Lo que hacía falta es una ayuda visual para repartir a ojo, no otra medida.** La hora marcada a mano
  sirve para ver cuánto cabe hoy, no para comparar a personas.
- **El horario sigue siendo la única fuente de las jornadas.** Si la salida marcada entrara en ellas, cambiarían el nivel, la
  racha y las cifras del equipo por una anotación del panel.
- **Los recuentos y los puntos de la burbuja no se contradicen,** porque salen de los mismos eventos y en la misma pasada.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| Contar las horas extra en las jornadas | Cambia las estadísticas del equipo, y lo que se pidió es una ayuda para repartir. Si hace falta, se mira con datos en otra versión |
| Un periodo de horario de un día | El horario lo leen Rendimiento y Estadísticas: dejaría de ser solo del panel |
| Guardar la salida solo en memoria | Se perdería al reiniciar el servidor y no quedaría quién la marcó |
| Seguir contando asignaciones cerradas en «Hecho hoy» | No dice qué ha hecho cada uno |
| Una consulta propia para los recuentos | Más carga en cada refresco del panel |
| Decir «nada todavía» si la carga en puntos falla | Sería mentira: se dice «no se pudo contar ahora» |

Quedan fuera de esta versión: marcar días sueltos del futuro, marcar desde Gestión › Usuarios, cambiar la entrada y, en la burbuja,
contar por teléfono o enseñar los puntos de cada línea.

## Consecuencias

- **Las horas extra se siguen midiendo como hasta ahora.** Lo que se cierra más de 15 min después de la salida normal es hora extra:
  cuenta en la barra verde y en lo que genera el taller, no en el nivel, la racha ni el objetivo. El spec (D8) aceptaba que el nivel
  saliera algo más alto esos días; con las reglas de `Jornadas` y `Niveles` no sube.
- **Irse antes sí pesa en el nivel:** ese día vale las horas de su horario, aunque la salida marcada sea anterior.
- **Dos personas a la vez:** gana el último guardado, día a día, y los dos quedan en el Log (`SALIDA_DIA`).
- La migración solo añade una tabla y va antes del servidor nuevo.

## Cómo volver atrás

Poner la versión anterior del servidor y de la web. No hay nada que recalcular: ningún mes ni ninguna estadística se hizo con las
salidas marcadas. `Salida_dia` puede quedarse, porque la versión anterior no la lee, o borrarse después con
`DROP TABLE Salida_dia`; al borrarla se pierden las salidas marcadas.
