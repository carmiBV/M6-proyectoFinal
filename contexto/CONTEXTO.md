# Sistema web de gestión y control de inventario para farmacia de local único — Contexto
Versión 2.0 | Responsables: Barrientos Via Carminia Marcela (Responsable A) y Cruz Colque Florencio (Responsable B) | Especificación propuesta para validación documental.

## 1. Problema y objetivo
Centralizar la recepción de lotes, el control de inventario bajo criterio FEFO, las ventas en mostrador, el flujo de anulaciones con aprobación superior, las alertas sanitarias/de stock y la auditoría de una farmacia de sucursal única, reduciendo pérdidas por vencimiento, quiebres de stock, reversiones sin control y falta de trazabilidad. El éxito se evaluará con los criterios de `RF.md` (`RF-01`–`RF-07`) y `RNF.md` (`RNF-01`–`RNF-10`, ajustando el rango si tu archivo final contiene menos métricas).

## 2. Arquitectura y operación
Una sucursal (sin sucursales), desplegada sobre un equipo local dedicado en red LAN interna de baja latencia, con arquitectura web respaldada por una base de datos relacional transaccional (ACID) y control de versiones en Git/GitHub. La base de datos es la fuente única de verdad y no se expone directamente a internet; se aplican respaldos automáticos diarios para continuidad operativa.

La operación interna (catálogo, lotes FEFO, ventas, validación de recetas, emisión de comprobantes, arqueo de caja y consulta de alertas) prioriza la estabilidad en LAN con respuesta objetivo ≤ 2 s en consultas de mostrador. Los cobros en efectivo y QR, la apertura/cierre de turno y el arqueo diario se gestionan de forma independiente al mostrador. Las acciones críticas quedan registradas en una bitácora inmutable (usuario, fecha, hora y motivo).

## 3. Alcance y prioridades
- **P0 (Núcleo operativo):** Gestión de usuarios y RBAC (6 roles), recepción e ingreso de lotes FEFO, alertas de próximo vencimiento y stock mínimo, ventas en mostrador con validación de recetas, solicitud de anulación (`PENDIENTE_APROBACION`) con aprobación definitiva del Super Admin, caja (efectivo/QR) con arqueo independiente y bitácora inmutable.
- **P1 (Control y continuidad):** Exportación de reportes financieros/sanitarios, libro de ventas, historial de anulaciones, respaldos automáticos diarios, pruebas QA por rol y capacitación operativa.
- **P2 (Evolución posterior):** Mejoras o integraciones adicionales no contempladas en la versión 1.0; no bloquean la aceptación de P0/P1 y se evalúan por separado.

Gestión de planificación y presupuesto: Línea base en ProjectLibre Desktop (`Practica1.pod` / `Practica1.xml`), jornada de lunes a viernes (08:00–17:00), horizonte macro de 6 semanas (30 días hábiles), ruta crítica de 27 días hábiles (`04/01/2027` al `09/02/2027`) más 3 días hábiles de colchón (`10/02/2027` al `12/02/2027`) y presupuesto cerrado de Bs. 9.500 (Bs. 8.550 de costos directos planificados más Bs. 950 de reserva de contingencia del 10 %).

## 4. Actores y roles (RBAC)
- **Super Admin:** Gestión de usuarios y roles, consulta integral de almacén, auditoría completa, aprobación o reversión definitiva de ventas y configuración global (todo en bitácora inmutable).
- **Regente Farmacéutica:** Consulta de stock/lotes, alertas de vencimiento y stock mínimo, validación de recetas, registro de ventas y reportes operativos sanitarios (sin edición directa de BD ni reversión definitiva).
- **Vendedor / Vendedora:** Consulta de catálogo/disponibilidad, registro de ventas en mostrador y solicitud de anulación en estado `PENDIENTE_APROBACION` (prohibido editar BD o revertir ventas).
- **Cajero / Caja:** Cobro en efectivo/QR, emisión de comprobantes, apertura/cierre de turno y arqueo diario independiente (sin edición de inventario, BD ni reversión).
- **Almacenero / Auxiliar de Inventario:** Recepción física, registro de facturas de proveedor, ingreso de lotes/vencimientos (FEFO) y conteo físico (sin ventas, borrado histórico ni aprobación de reversiones).
- **Auditor / Contador:** Consulta y exportación de reportes financieros, libro de ventas, historial de anulaciones y bitácora en modo estrictamente de solo lectura.

## 5. Exclusiones
Multisucursal, integraciones con facturación electrónica externa, aplicaciones móviles nativas, portal público o reservas en línea, ERP contable completo y conciliación bancaria automática.

## 6. Dependencias y aceptación
Responsable A y Responsable B validan los requisitos, el modelo relacional ACID, los contratos OpenAPI y los wireframes por rol antes de la integración en staging; QA verifica la matriz RBAC de 6 roles, el flujo `PENDIENTE_APROBACION` y las alertas FEFO antes del hito H4; el despliegue en LAN y los respaldos diarios se comprueban antes del cierre H5. Las métricas son objetivos de prueba y de planificación, no resultados ejecutados; cualquier discrepancia documental (como la suma literal de costos frente al cierre de Bs. 9.500) debe registrarse en la auditoría sin alterar los archivos fuente.