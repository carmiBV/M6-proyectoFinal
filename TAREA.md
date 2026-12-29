# TAREA.md — Sistema de Gestión Web y Control de Inventario para Farmacia de Local Único

Actúa como asistente de gestión de proyectos de software usando el skill `.opencode/skills/planificacion-farmacia/SKILL.md`, las reglas de `AGENTS.md` y el servidor MCP de ProjectLibre (`projectlibre-mcp`).

## 1. Contexto y fuentes de verdad
Antes de ejecutar cualquier acción, lee en este orden:
1. `AGENTS.md`
2. `.opencode/skills/planificacion-farmacia/SKILL.md`
3. `proyecto/contexto/CONTEXTO.md`
4. `proyecto/contexto/RF.md` (`RF-01` a `RF-07`)
5. `proyecto/contexto/RNF.md` (`RNF-01` a `RNF-06`)
6. `proyecto/datos/plan_inicial.csv`
7. `proyecto/datos/recursos.csv`

Los archivos CSV en `proyecto/datos/` son la fuente de verdad. Conserva todos los identificadores originales (fases `1.0–5.0`, actividades `1.1–5.2`, hitos `H1–H5` y reserva `RES`).

## 2. Reglas obligatorias de ejecución
- **No desarrolles código fuente** del sistema de farmacia ni del módulo POS.
- **No modifiques ni sobrescribas** archivos originales, documentos de contexto, ni la línea base nativa (`proyecto/resultados/linea_base/linea_base.pod`).
- **Autorización previa:** Antes de escribir archivos XML, modificar cronogramas o aplicar cambios mediante MCP, presenta una propuesta clara y solicita autorización explícita.
- **Rutas absolutas:** Usa rutas absolutas en todas las operaciones con el servidor MCP de ProjectLibre.
- **Trazabilidad:** Mantén una tabla de equivalencias entre los IDs de la EDT/CSV y los IDs internos asignados por ProjectLibre.
- **Honestidad de datos:** No inventes resultados, métricas EVM, salidas MCP ni capturas de pantalla. Distingue datos simulados o supuestos de observaciones reales. Si una función no está soportada por MCP (por ejemplo, lectura directa de `.pod`), documenta el procedimiento manual en ProjectLibre Desktop.
- **Sin instalaciones:** No instales paquetes ni dependencias sin autorización explícita.
- **Salida y control de revisiones:** Guarda los reportes de auditoría en `proyecto/resultados/`, los archivos de línea base/intercambio en `proyecto/resultados/linea_base/` y los resúmenes de cierre en `proyecto/resultados/reportes/`, sin sobrescribir versiones previas. Solo crea archivos `*_REV01.md` o `*_REV02.md` si existió una corrección o re-auditoría real sobre el reporte base.

## 3. Fases de trabajo

### Fase 0 (Previa) — Auditoría documental y de requisitos (`01`–`09`)
Genera en `proyecto/resultados/` los reportes de auditoría para el dominio de farmacia de local único (RBAC de 6 roles, inventario FEFO, alertas de vencimiento y stock mínimo, ventas con validación de recetas, flujo `PENDIENTE_APROBACION`, caja/arqueo independiente y bitácora inmutable):
1. `01_CONTEXTO.md` (y `01_CONTEXTO_REV01.md` / `REV02.md` solo si se corrigen inconsistencias).
2. `02_VALIDACION_RF.md` (y revisiones si aplican).
3. `03_AMBIGUEDAD_RF.md` (y revisiones si aplican).
4. `04_CONFLICTOS_RF.md` (y revisiones si aplican).
5. `05_BRECHAS_RF.md` (y revisiones si aplican).
6. `06_VALIDACION_RNF.md` (y revisiones si aplican).
7. `07_AMBIGUEDAD_RNF.md` (y revisiones si aplican).
8. `08_BRECHAS_RNF.md` (y revisiones si aplican).
9. `09_CONSISTENCIA.md` (cruce integral entre contexto, `RF-01`–`RF-07`, `RNF-01`–`RNF-06`, `plan_inicial.csv`, `recursos.csv` y la observación presupuestaria de Bs. 9.550 frente al cierre de Bs. 9.500 = Bs. 8.550 directos + Bs. 950 contingencia).

### Fase 1 — Validación del plan y datos
1. Verifica estructura EDT/WBS (`1.0–5.0`, `1.1–5.2`, `H1–H5`, precedencias `FS`, paralelismo entre `3.1` y `3.2`).
2. Verifica calendario (L–V 08:00–17:00, inicio `04/01/2027`, ruta crítica de 27 días hábiles hasta `09/02/2027`, colchón hasta `12/02/2027` / 30 días hábiles).
3. Verifica recursos (`R1` Barrientos Via Carminia Marcela, `R2` Cruz Colque Florencio, 50%/50% en `1.1` y `3.3`) y conciliación de costos (sin alterar CSV originales).
4. Guarda `proyecto/resultados/reportes/01_validacion.md` con hallazgos y matriz de riesgos `R-01` a `R-06`.

### Fase 2 — Propuesta para ProjectLibre / MCP
1. Presenta la propuesta de cronograma, tabla de equivalencias de IDs y disponibilidad de herramientas MCP vs. pasos manuales en ProjectLibre Desktop.
2. **Detente aquí y solicita autorización explícita** antes de generar o modificar archivos XML.

### Fase 3 — Generación de entregables de línea base (tras autorización)
1. Genera `proyecto/resultados/linea_base/linea_base.xml` (UTF-8 limpio, moneda `Bs.`, sin sobrescribir el `.pod` original).
2. Documenta en `proyecto/resultados/reportes/02_plan_projectlibre.md` la ruta crítica, holguras, pasos manuales en ProjectLibre Desktop y la ruta prevista para capturas en `proyecto/evidencias/`.

### Fase 4 — Cierre de planificación y línea base
Genera `proyecto/resultados/reportes/03_resumen_cierre.md` con estado final de validación, rutas absolutas generadas, observaciones de auditoría pendientes para revisión docente y lineamientos para la evolución técnica prevista (Fase 2.0).

Comienza con la Fase 0 y la Fase 1, presenta los informes y detente antes de escribir XML o modificar cronogramas.