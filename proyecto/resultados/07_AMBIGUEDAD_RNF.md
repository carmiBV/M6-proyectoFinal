# 07_AMBIGUEDAD_RNF.md — Ambigüedades detectadas en RNF-01 … RNF-06

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuente: `contexto/RNF.md` (cotejado con `CONTEXTO.md`)

| ID | RNF | Enunciado ambiguo | Interpretaciones posibles | Impacto | Clarificación sugerida |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AMB-RNF-01 | RNF-01 | "consistencia en **descuentos FEFO**" | (a) salidas/descuentos de inventario por FEFO; (b) descuentos de precio aplicados a la venta | Medio — FEFO es método de salida, no de precio | Usar "salidas de inventario bajo FEFO" si se refiere a movimientos de stock |
| AMB-RNF-02 | RNF-02 | "bitácora inmutable de **acciones críticas**" | (a) solo las definidas en RF-07 (pendiente de enumerar, AMB-RF-04); (b) cualquier escritura en BD; (c) acciones de negocio + de seguridad | Medio — volumen, esquema y pruebas de inmutabilidad | Enumerar acciones y definir "inmutable" (¿sin UPDATE/DELETE en tabla de log?, ¿hash encadenado?) |
| AMB-RNF-03 | RNF-03 | "respuesta objetivo **≤ 2 s** en consultas de mostrador" | (a) promedio; (b) percentil 95; (c) peor caso. Concurrencia: 1 usuario vs N simultáneos | Alto — define si la prueba de aceptación pasa o falla | Definir percentil (p. ej. p95), carga concurrente mínima (p. ej. 5 cajeros) y tipo de consulta |
| AMB-RNF-04 | RNF-05 | "interfaces **diferenciadas y adaptadas** a las funciones de cada rol" | (a) menús distintos por rol (mínimo); (b) flujos completos optimizados por rol; (c) más usabilidad (etiquetas, errores) | Medio — criterio de aceptación de QA | Definir checklist por rol: menú visible = permisos del rol (matriz RF-01) |
| AMB-RNF-05 | RNF-04 | "**automáticos diarios**" | (a) 1 respaldo/día en horario no laboral; (b) cada 24 h; (c) además de la hora, con retención N días | Bajo — testeable pero sin parámetros | Fijar hora, retención y ubicación (fuera del equipo o en disco local) |
| AMB-RNF-06 | RNF-06 | "contratos de API documentados en **OpenAPI**" | (a) archivo `openapi.yaml` con todos los endpoints; (b) solo los endpoints principales; ¿OpenAPI 3.x? | Bajo | Exigir cobertura total de endpoints en OpenAPI 3.x (artefacto de la tarea 2.2) |

## Resumen

- **6 ambigüedades**; la de mayor impacto es AMB-RNF-03 (criterio de medición del ≤ 2 s), seguida de AMB-RNF-02 (inmutabilidad).
- Ninguna impide aceptar los RNF; todas deben cerrarse **antes de las pruebas QA (tarea 4.1 / hito H4)** para que exista criterio objetivo de conformidad.
- No se modificó `RNF.md`.
