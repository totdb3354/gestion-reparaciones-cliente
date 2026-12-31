# Documentación del ERP

Índice de la documentación técnica pública. Lo que habla **del código** del ERP está aquí. Lo que habla **de la empresa**
(procesos con personas, clientes, proveedores, operación real, máquinas y claves) vive fuera del repositorio, en las notas
privadas del equipo.

## Por dónde empezar

1. **[arquitectura.md](arquitectura.md):** qué piezas hay, cómo se hablan y quién manda en cada dato. Con diagramas.
2. **[reglas-de-medicion.md](reglas-de-medicion.md):** las reglas oficiales de los puntos del taller, sin código: qué es un
   punto, la tabla y las reglas de combinación, la calibración mensual, la igualación de glass, el nivel y el objetivo, y cómo
   comparar los números en el tiempo. Vigente desde la 1.18.2; cada versión que cambie una regla lo pone al día.
3. **[modulos/](modulos/):** un documento por módulo, con lo que hace el programa, sus flujos y estados, sus reglas, sus
   ajustes y qué mirar cuando algo falla.
   - [modulos/estadisticas.md](modulos/estadisticas.md): Estadísticas › Rendimiento del taller (Hoy / Ayer, Equipo,
     Productividad, Datos y método; valoración v7, papel de cada técnico, foto en memoria; 1.15.0).
   - [modulos/pedidos.md](modulos/pedidos.md): Teléfonos › Pedidos (ShippyPro, libros de Amazon, Simulador, reserva de IMEI y el
     bot de stock).
   - [modulos/stock-telefonos.md](modulos/stock-telefonos.md): Teléfonos › Stock de teléfonos (vista de móviles por modelo,
     capacidad y SIM, «Por pasar a NSYS» y «Qué revisar»).
   - [modulos/taller-asignaciones.md](modulos/taller-asignaciones.md): Reparaciones › Asignaciones (tipos y prefijos, ciclo de
     una asignación y cambio de tipo reparación ↔ glass, 1.7.0).
   - [modulos/taller-imeis.md](modulos/taller-imeis.md): Reparaciones › IMEIs (maestro por IMEI, recuento de trabajos y
     componentes usados en la celda «Trabajos», 1.10.0; solo con LOGÍSTICA desde la 1.21.0).
   - [modulos/usuarios-y-roles.md](modulos/usuarios-y-roles.md): roles que se suman (Técnico, Logística, Rendimiento, Admin), qué ve
     cada uno y por dónde entra, y Gestión › Usuarios (1.4.0), con el horario de cada técnico (1.11.0).
   - [modulos/rendimiento-y-carga.md](modulos/rendimiento-y-carga.md): el panel de carga en puntos (valoración v7), el 100 %
     y el objetivo de cada técnico, Estadísticas › Carga por puntos, los días que no viene y el progreso de cada técnico (la barra
     de la cabecera, la foto de cada día y la racha, 1.21.0).
4. **Contratos del servidor** (`gestion-reparaciones-servidor/docs/`): `api_contract.md` (rutas y DTO), `schema.md` (tablas),
   `deployment.md` (variables de entorno y despliegue genérico) y `autorizacion_endpoints.md`.

## Cómo se trabaja cada cambio

Cada versión pasa por estas fases:

1. **Spec de diseño:** `superpowers/specs/AAAA-MM-DD-<tema>-design.md`. El porqué y el qué, decidido antes de programar. Los
   prototipos de pantalla van en `superpowers/specs/assets/`.
2. **Plan de implementación:** `superpowers/plans/AAAA-MM-DD-<tema>.md`, con las tareas, los tests y el orden.
3. **Código y revisión** en una rama, con tests. Después, revisión independiente del cambio.
4. **Preprod y producción**, con su guion privado.
5. **Documentación viva al día:** el documento del módulo, sus diagramas, el CHANGELOG de cada repo y, si la hubo, la decisión
   técnica.

Un spec es la foto del diseño en su día. **La referencia viva es el documento del módulo.** Si un spec y el módulo no coinciden,
manda el módulo. El spec lleva al principio una nota de «estado» con lo que cambió.

## Convenciones

- **Diagramas:** en Mermaid, dentro del propio markdown. GitHub los dibuja y se revisan en los diffs.
- **Versiones:** versionado semántico desde la 1.0.0 (MAYOR.MENOR.PARCHE). Web y servidor llevan el mismo número en sus tags
  `vX.Y.Z`.
- **Datos de ejemplo:** inventados (IMEI `350000000000001`, «Técnico 1», «cliente B2B»). Nunca datos ni nombres reales.
- **Idioma:** español, frases cortas, sin jerga cuando no hace falta.

## Carpetas

| Carpeta | Qué hay |
|---|---|
| `modulos/` | Documento de referencia de cada módulo |
| `decisiones/` | Fichas de decisiones técnicas (contexto, opciones, decisión, consecuencias) |
| `superpowers/specs/` | Specs de diseño por versión y sus prototipos (`assets/`) |
| `superpowers/plans/` | Planes de implementación por versión |
| `superpowers/research/` | Estudios previos (por ejemplo, la migración a la web) |
