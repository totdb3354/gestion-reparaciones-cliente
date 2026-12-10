# Arquitectura del ERP

Visión de conjunto: qué piezas hay, cómo se hablan y qué sistema manda en cada dato. El detalle de cada módulo está en
`docs/modulos/`. La operación real (máquinas, direcciones, claves, identificadores de hojas) no va en el repositorio.

Estado: versión **1.0.0** (01/12/2026).

## 1. Contexto: el ERP y los sistemas con los que habla

```mermaid
flowchart LR
    subgraph Personas
        TEC[Técnicos del taller]
        LOG[Logística]
        ADM[Administración]
    end

    ERP[["ERP<br/>(web + servidor + base de datos)"]]

    SHIP[ShippyPro<br/>gestor de envíos]
    NSYS[NSYS<br/>inventario de teléfonos]
    DRIVE[Google Drive / Sheets<br/>libros de ventas, Items de NSYS,<br/>Simulador de movimientos]
    BOT[Bot de stock<br/>automatización externa]
    WEB[Tiendas web<br/>plugin de WordPress]

    TEC -- navegador --> ERP
    LOG -- navegador --> ERP
    ADM -- navegador --> ERP

    ERP -- "lee pedidos y envíos (API, solo lectura)" --> SHIP
    ERP -- "lee Items, libros y Simulador (solo lectura)" --> DRIVE
    BOT -- "exporta el Items de NSYS" --> DRIVE
    BOT -- "pide vendidos y devoluciones · informa movimientos (clave de máquina)" --> ERP
    BOT -- "mueve teléfonos entre cajas" --> NSYS
    WEB -- "pide IMEI vendidos · avisa de sincronizados (clave de máquina)" --> ERP
```

**Quién manda en cada dato:**

| Dato | Manda | El ERP… |
|---|---|---|
| Pedidos de Amazon y de las webs, envíos y etiquetas | ShippyPro | Los lee cada 5 min; nunca escribe |
| Qué móvil va en cada pedido de Amazon | Los libros de ventas (Drive) | Los lee cada 10 min y asocia |
| Líneas de móvil del cliente B2B | El Simulador de movimientos (Sheets) | Lo lee cada 5 min; nunca escribe |
| Stock de teléfonos (caja, grado, estado) | NSYS | Lee el Items cada 5 min; el bot es quien mueve en NSYS |
| IMEI puesto en cada pedido, reservas, taller, piezas, compras | **El ERP** | Es la fuente |

## 2. Contenedores

```mermaid
flowchart LR
    NAV[Navegador] -- HTTPS --> NGINX
    subgraph Máquina virtual
        NGINX[nginx<br/>web React + proxy /api]
        BACK[backend<br/>Spring Boot · Java 17]
        DB[(MariaDB)]
        NGINX -- "/api" --> BACK
        BACK -- JDBC --> DB
    end
    BACK -- "salida HTTPS" --> EXT[ShippyPro · Google APIs]
    BOTX[Bot de stock] -- "HTTPS con clave" --> NGINX
```

- **Web** (`gestion-reparaciones-web`): React + TypeScript + TanStack Query. Se compila a ficheros estáticos que sirve nginx.
  Los tipos de la API salen del contrato OpenAPI del servidor.
- **Servidor** (`gestion-reparaciones-servidor`): Spring Boot 3, JdbcTemplate sobre MariaDB. Las personas entran con usuario y
  contraseña (JWT) y roles que se suman (TÉCNICO, LOGÍSTICA, ADMIN; desde la 1.4.0, ver
  [modulos/usuarios-y-roles.md](modulos/usuarios-y-roles.md)); las máquinas (bot, plugin, libros) entran con una clave propia por
  ruta (`X-API-Key`; una clave de una ruta no vale en otra). Avisos en directo por SSE
  (`/api/eventos`).
- **Posventa › Incidencias** (1.6.0): espejo de solo lectura de las incidencias de revendedores, importado cada noche desde una
  copia en Drive (ver [modulos/posventa-incidencias.md](modulos/posventa-incidencias.md)).
- **Base de datos**: MariaDB en su volumen; copia diaria con restauración probada (ver la guía privada de operación).
- **Cliente JavaFX** (`gestion-reparaciones-cliente`): retirado en el corte a la web (10/2026). Se conserva como histórico.

## 3. Procesos programados del servidor

| Proceso | Cada | Qué hace |
|---|---|---|
| `TareaImportacionNsys` | 5 min | Importa el Items de NSYS a su espejo (`Nsys_movil`) y registra los cambios como eventos (`Nsys_evento`) |
| `TareaHistoricoNsys` | continuo | Completa en segundo plano el histórico del espejo de NSYS |
| `TareaLecturaFilas` | 5 min | Pedidos: ShippyPro → Simulador → reservas de IMEI (en este orden y en la misma vuelta) |
| `TareaLecturaLibros` | 10 min | Pedidos: libros de ventas de Amazon (asociación IMEI → pedido) |
| `UrgenteAutomaticoJob` | diario, 00:00 | Taller: marca urgentes las asignaciones pendientes con cliente de días anteriores |

Cada fuente externa tiene su interruptor (variable de entorno): apagada, el resto del ERP sigue funcionando.

## 4. Integraciones por máquina

| Ruta | Quién la llama | Para qué |
|---|---|---|
| `GET /api/pedidos/vendidos` | Bot de stock | IMEI vendidos y reservados que hay que pasar a «Pedidos realizados» |
| `GET /api/bot/devoluciones` | Bot de stock | Teléfonos que hay que devolver de «Pedidos realizados» a su caja |
| `POST /api/bot/movimientos` | Bot de stock | Lo que el bot ha descontado y devuelto |
| `GET /api/pedidos/vendidos` · `POST /api/pedidos/sincronizados` | Plugin de las webs | IMEI de los pedidos web y aviso de «ya sincronizado» |
| `POST /api/pedidos/asociaciones` | Automatización de los libros | Asociaciones IMEI → pedido de Amazon |

Contrato completo: `gestion-reparaciones-servidor/docs/api_contract.md`; esquema: `gestion-reparaciones-servidor/docs/schema.md`.

## 5. Módulos: los de hoy y la estructura objetivo

El ERP creció como una solución de taller (SAT), y sus módulos siguen los departamentos que lo usan. **Desde la 1.0.0 la
estructura objetivo es la clásica de un ERP.** El código (servidor y web) y la documentación se reorganizan hacia ella **módulo a
módulo**, cuando toca documentar o cambiar cada uno: solo se mueven ficheros, sin cambiar reglas, en versiones de parche. Las
pantallas y los menús de cada departamento no cambian.

| Módulo objetivo | Contiene | Hoy, en la web | Hoy, en el servidor |
|---|---|---|---|
| `sat` | Taller: asignaciones, reparación, glass, pulido, vista por IMEI | `modules/taller` | `controller/`, `dao/`, `model/`, `service/` (mezclado) |
| `inventario` | Stock de piezas, stock de teléfonos (espejo de NSYS), reservas de IMEI | `modules/almacen/stock`, `modules/telefonos/stock` | `nsys/`, parte de `pedidos/` (reserva) y de las capas antiguas |
| `compras` | Pedidos de piezas, proveedores, «otros», lotes de teléfonos | `modules/almacen/pedidos`, `modules/almacen/proveedores` | capas antiguas |
| `ventas` | Pedidos de teléfonos por canal y Simulador; más adelante, presupuestos, albaranes y facturación | `modules/telefonos/pedidos` | `pedidos/`, `bot/` |
| `crm` | Clientes | `modules/gestion/clientes` | capas antiguas |
| `administracion` | Usuarios, técnicos, roles, parámetros, registros | `modules/gestion` | `administracion/` (Gestión › Usuarios, 1.4.0) y capas antiguas |
| `comun` | Seguridad, configuración, avisos en directo, idempotencia, utilidades | `shared/` | `security/`, `config/`, `avisos/`, `idempotencia/`, `util/` |

Reglas de la estructura objetivo:
- Un módulo usa a otro solo a través de su servicio público, nunca su acceso a la base. Un test de arquitectura lo vigilará.
- Lo nuevo nace ya en su módulo. Por ejemplo, la sustitución del Simulador (facturación, clientes) va en `ventas` y `crm`.
- Cada módulo tiene su documento en `docs/modulos/`.

## 6. Principios

- **Solo lectura hacia fuera**, salvo el bot: el ERP no escribe en ShippyPro, Drive ni NSYS. Lo que cambia NSYS lo hace el bot con
  la lista que le da el ERP, y el bot informa de vuelta.
- **Cada fuente, su interruptor**: la vuelta atrás de una integración no exige desplegar.
- **Lecturas defensivas**: una lectura fallida no cierra ni borra nada. Lo que desaparece de una fuente se da por desaparecido
  en la segunda lectura buena seguida.
- **Versionado semántico** desde la 1.0.0 (MAYOR.MENOR.PARCHE); web y servidor llevan el mismo número en sus tags.
