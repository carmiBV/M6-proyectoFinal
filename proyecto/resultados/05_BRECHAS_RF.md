# 05_BRECHAS_RF.md — Brechas funcionales (RF-01 … RF-07 vs contexto y dominio)

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuentes: `RF.md`, `CONTEXTO.md`, dominio de farmacia de local único
Definición: necesidad razonable del dominio que **no está cubierta** por ningún RF (ni está en las exclusiones de CONTEXTO §5).

| ID | Brecha | Evidencia | ¿Cubierta por otro RF/RNF? | Prioridad sugerida | Riesgo si se omite |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BR-RF-01 | **Autenticación y sesión**: no hay RF que defina login, política de contraseñas, bloqueo por intentos ni caducidad de sesión | RF-01 solo dice "administrar cuentas y permisos" | No (RNF-02 habla de permisos, no de credenciales) | Alta | Acceso no controlado; imposible probar la matriz RBAC sin mecanismo de ingreso |
| BR-RF-02 | **Configuración de umbrales**: nadie define quién carga el stock mínimo ni los días de aviso de vencimiento | RF-03 solo "genera alertas" | No | Alta | Alertas no configurables → RF-03 no testeable (vincula AMB-RF-01) |
| BR-RF-03 | **Catálogo maestro**: no hay RF para registrar/editar medicamentos, presentaciones ni proveedores | RF-02 solo registra facturas e ingreso de lotes | No | Alta | Sin catálogo no hay FEFO, ni ventas, ni alertas; ¿quién crea el producto? |
| BR-RF-04 | **Precios de venta**: ningún RF define la gestión de precios ni descuentos | `plan_inicial` no incluye tarea de precios | No (excluido: ERP contable, no precios) | Media | El POS no puede calcular importes |
| BR-RF-05 | **Ciclo de vida de la receta**: RF-04 "valida recetas" pero no adjuntar/consultar/receta vencida o duplicada | RF-04; CONTEXTO §2 | Parcial (RF-04) | Media | Trazabilidad sanitaria incompleta |
| BR-RF-06 | **Devoluciones / anulación parcial**: no existe RF para devolución de mercancía; el flujo RF-05 es anulación total de venta | RF-05; exclusiones §5 no lo excluyen explícitamente | No | Media | Diferencia entre lo pedido y lo excluido → discusión de alcance |
| BR-RF-07 | **Notificación de alertas**: RF-03 genera alertas, pero no define cómo llegan al usuario (¿en pantalla al iniciar sesión?, ¿correo?, ¿listado?) | RF-03; CONTEXTO §3 | No | Media | Alertas existentes pero ignoradas operativamente |
| BR-RF-08 | **Verificación de respaldos**: RNF-04 exige respaldos diarios, pero ningún RF cubre restauración o comprobación periódica | RNF-04; CONTEXTO §2 | No (solo RNF-04) | Media | Respaldos sin probar = continuidad no garantizada (ver BRECHA-RNF-01) |

## Nota de alcance

- **No es brecha:** exportación de reportes (RF-07), respaldo automático como requisito no funcional (RNF-04), capacitación y QA (actividades de proyecto en el EDT: tareas 4.1 y 5.2).
- **Exclusiones confirmadas** (CONTEXTO §5): multisucursal, facturación electrónica, móvil, portal, ERP, conciliación bancaria — estas no se proponen como brechas.
- Ninguna brecha modifica los CSV ni `RF.md`; se elevan a decisión del docente (prioridad Alta: BR-RF-01, BR-RF-02, BR-RF-03).
