# Horario por técnico: periodos con fecha «desde», sin guardar el «hasta»

Fecha: 16/12/2026 · Versión 1.11.0 · Módulos: [usuarios-y-roles.md](../modulos/usuarios-y-roles.md),
[taller-asignaciones.md](../modulos/taller-asignaciones.md)

## Contexto

Hay técnicos con jornada reducida (por ejemplo, L–V 8:30–14:30). La carga del panel y el reparto automático de glass
suponían para todos el horario del taller (9/9/8/8/6 h, 40 h a la semana). Las estadísticas también necesitan saber cuántas
horas trabajaba cada uno **en cada fecha pasada**, no solo hoy: un horario que cambia borraría la historia.

## Opciones

| Opción | Pros | Contras |
|---|---|---|
| **Un horario por técnico**, sin fechas | Lo más simple | Al cambiarlo se pierde cómo era antes: las estadísticas de meses pasados se calcularían con el horario de hoy |
| **Periodos con «desde» y «hasta»** guardados | Explícito | Hay que mantener los «hasta» al día: huecos y solapes posibles al editar |
| **Periodos con solo «desde»**; el «hasta» es el día antes del siguiente | Sin huecos ni solapes por construcción; el horario de cualquier fecha sale de una búsqueda | Para «volver al taller» hace falta un periodo «Como el taller» |

## Decisión

La tercera. Tablas `Horario_Periodo` (técnico, `DESDE`, `TALLER`, única por técnico y fecha) y `Horario_Dia` (día 1–7,
entrada, salida). Guardar sobre un «desde» que ya existe lo sustituye, en una transacción. Sin periodos, o antes del primero,
vale el horario del taller.

Las horas de un día son salida − entrada, menos media hora si pasan de 6 h: la misma regla que da las 9 h netas del taller,
sobre las que se midieron los topes de la carga.

## Consecuencias

- La carga y la glass leen el periodo vigente hoy; las estadísticas podrán leer el de cualquier fecha.
- Volver al horario del taller es un periodo «Como el taller», no borrar: así queda constancia de desde cuándo.
- Con el horario del taller, carga y glass dan exactamente lo mismo que antes.
- La migración solo añade dos tablas vacías: desplegar sin datos no cambia nada.
