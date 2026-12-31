AGENTS.md

Lee primero proyecto/contexto/CONTEXTO.md, proyecto/contexto/RF.md (RF-01 a RF-07) y proyecto/contexto/RNF.md (RNF-01 a RNF-06), y luego proyecto/datos/plan_inicial.csv y proyecto/datos/recursos.csv.

Los archivos CSV en proyecto/datos/ son la fuente de verdad; conserva todos los identificadores originales (fases 1.0–5.0, actividades 1.1–5.2, hitos H1–H5 y reserva RES) y mantén una tabla de equivalencias con los IDs internos asignados por ProjectLibre.

Si se reportan incidencias o discrepancias de auditoría (por ejemplo, INC-01 a INC-04 o diferencias entre documentos base, CSV, XML o prácticas posteriores), documéntalas de forma explícita y trazable sin alterar los archivos fuente.

No desarrolles código fuente del sistema de gestión de farmacia ni del módulo POS.

No modifiques ni sobrescribas archivos fuente originales, documentos de contexto, ni la línea base (proyecto/resultados/linea_base/Practica1.pod o proyecto/resultados/linea_base/Practica1.xml).

Antes de escribir archivos XML, modificar cronogramas o aplicar cambios mediante MCP, presenta una propuesta clara y solicita autorización explícita.

Guarda los reportes de auditoría (01_CONTEXTO.md a 09_CONSISTENCIA.md) en proyecto/resultados/, los archivos de intercambio/línea base en proyecto/resultados/linea_base/ y los reportes de validación/cierre (01_validacion.md, 02_plan_projectlibre.md, 03_resumen_practica1.md) en proyecto/resultados/reportes/. Nunca sobrescribas versiones previas; solo crea *_REV01.md o *_REV02.md ante correcciones o re-auditorías reales.

Usa rutas absolutas en todas las operaciones con el servidor MCP de ProjectLibre (projectlibre-mcp).

No inventes resultados, métricas EVM, salidas MCP ni capturas de pantalla. Distingue explícitamente supuestos o datos simulados de observaciones reales.

En conciliaciones financieras, reporta la suma literal de fases del plan (Bs. 9.550,00), la reserva de contingencia declarada (Bs. 950,00) y el presupuesto total consolidado (Bs. 10.500,00) de forma transparente y consistente.

Usa MCP para las operaciones compatibles; si una función no está soportada (por ejemplo, lectura directa de .pod), documenta el procedimiento manual en ProjectLibre Desktop.

No instales paquetes, herramientas ni dependencias adicionales sin autorización explícita.
