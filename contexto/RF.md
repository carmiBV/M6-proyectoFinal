# Requerimientos Funcionales (RF) — Sistema de Gestión Web y Control de Inventario para Farmacia de Local Único

| ID | Requerimiento | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| RF-01 | Gestión de usuarios y RBAC | Administrar cuentas y permisos diferenciados para los 6 roles definidos (Super Admin, Regente, Vendedor, Cajero, Almacenero, Auditor). | Alta |
| RF-02 | Recepción e ingreso de lotes (FEFO) | Registrar facturas de proveedor, ingreso de lotes, fechas de vencimiento y conteo físico por el Almacenero. | Alta |
| RF-03 | Alertas sanitarias y de stock | Generar alertas automáticas de medicamentos próximos a vencer y de stock bajo el mínimo. | Alta |
| RF-04 | Ventas en mostrador y validación de recetas | Permitir consultar catálogo/disponibilidad, registrar ventas y validar recetas médicas cuando corresponda. | Alta |
| RF-05 | Solicitud y aprobación de anulaciones | Permitir al Vendedor solicitar anulación (`PENDIENTE_APROBACION`) y únicamente al Super Admin aprobar o revertir de forma definitiva. | Alta |
| RF-06 | Caja y arqueo diario | Permitir al Cajero cobrar en efectivo/QR, emitir comprobantes, abrir/cerrar turno y realizar arqueo diario independiente. | Alta |
| RF-07 | Bitácora de auditoría y reportes | Registrar de forma inmutable toda acción crítica (usuario, fecha, hora, motivo) y permitir al Auditor consultar y exportar reportes financieros, libro de ventas e historial de anulaciones. | Alta |