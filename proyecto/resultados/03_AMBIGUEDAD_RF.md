# 03_AMBIGUEDAD_RF.md — Ambigüedades detectadas en RF-01 … RF-07

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuente: `contexto/RF.md` (cotejado con `CONTEXTO.md`)
Propósito: listar enunciados con más de una interpretación válida. **No se propone cambiar el alcance**, solo clarificar para aceptación y pruebas.

| ID | RF | Enunciado ambiguo | Interpretaciones posibles | Impacto | Clarificación sugerida (para el docente) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AMB-RF-01 | RF-03 | "próximos a vencer" y "stock bajo el mínimo" | (a) N días corridos antes del vencimiento; (b) X % de vida útil restante. Mínimo: (a) fijo global, (b) por producto | Alto — sin umbral no hay prueba objetiva ni alerta reproducible | Definir días de aviso (p. ej. 30/60/90) y quién configura el stock mínimo por producto |
| AMB-RF-02 | RF-04 | "validar recetas médicas **cuando corresponda**" | (a) solo medicamentos con receta obligatoria (lista oficial); (b) toda venta requiere receta; (c) decide el Regente caso por caso | Alto — cambia el flujo de caja y el POS | Definir el criterio (lista de medicamentos con receta) y quién valida (Regente según CONTEXTO §4) |
| AMB-RF-03 | RF-05 | Super Admin "**aprobar o revertir** de forma definitiva" | (a) aprobar = confirmar la anulación solicitada; revertir = deshacer una venta ya ejecutada; (b) ambos verbos son sinónimos del mismo acto | Medio — afecta estados del flujo y evidencia en bitácora | Precisar estados: `PENDIENTE_APROBACION → ANULADA/RECHAZADA` y si "reversión" es un caso distinto de anulación |
| AMB-RF-04 | RF-07 | registrar "**toda acción crítica**" | (a) solo ventas/anulaciones/configuración; (b) también logins, cambios de precio, ingresos de lote | Medio — define el volumen y el alcance de la bitácora | Enumerar las acciones críticas sujetas a bitácora |
| AMB-RF-05 | RF-01 | "administrar cuentas y permisos" | (a) alta/baja/edición de usuarios y roles; (b) incluye contraseña, bloqueo, caducidad de sesión | Medio — alcance de la primera funcionalidad | Detallar operaciones CRUD de usuario y políticas de credenciales (ver BR-RF-01) |
| AMB-RF-06 | RF-02 | "conteo físico" | (a) conteo que confirma el sistema; (b) conteo con registro de discrepancias y ajuste de stock | Medio — define si hay módulo de diferencias de inventario | Especificar si la discrepancia conteo vs sistema genera ajuste y quién lo aprueba |
| AMB-RF-07 | RF-06 | "arqueo diario" | (a) cuadre de efectivo+QR al cierre; (b) incluye comparación contra el libro de ventas y tolerancia de diferencia | Bajo — afecta el formato del reporte de arqueo | Definir alcance del arqueo y tolerancia máxima de diferencia |
| AMB-RF-08 | RF-07 | "consultar y **exportar** reportes" | (a) CSV; (b) PDF; (c) XLS; (d) todos | Bajo — impacta esfuerzo y pruebas | Definir formatos y reportes mínimos (financiero, sanitario, libro de ventas, anulaciones, bitácora) |

## Resumen

- **8 ambigüedades** (2 de alto impacto: AMB-RF-01, AMB-RF-02).
- Ninguna ambigüedad impide validar la existencia del RF; todas afectan la **aceptación y las pruebas** de RF-03, RF-04, RF-05 y RF-07.
- Ninguna se resolvió modificando `RF.md` (fuente intacta); las respuestas quedan para el docente antes de la Práctica 2.
