# 04_CONFLICTOS_RF.md — Conflictos entre documentos (contexto, RF, RNF, CSV)

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuentes: `CONTEXTO.md`, `RF.md`, `RNF.md`, `plan_inicial.csv`, `recursos.csv`
Definición: dos o más fuentes afirman cosas incompatibles (a diferencia de las ambigüedades, que son enunciados con varias lecturas).

| ID | Fuentes en conflicto | Afirmación A | Afirmación B | Severidad | Resolución propuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CF-01 | CONTEXTO §1 vs `RNF.md` y `plan_inicial.csv` (entregable 1.1) | CONTEXTO: criterios `RNF-01–RNF-10` (con nota de ajuste) | RNF.md y CSV: `RNF-01…RNF-06` (6 métricas) | Media | Prevalece `RNF.md` (fuente de verdad de los RNF); corregir la cita en CONTEXTO en revisión futura. **No se altera la fuente** |
| CF-02 | CONTEXTO encabezado vs CONTEXTO §3 P2 | Encabezado: "Versión 2.0" | §3 P2: "no contempladas en la **versión 1.0**" | Baja | Unificar el número de versión del documento al corregir C-02 |
| CF-03 | CONTEXTO §3 vs `plan_inicial.csv` (costos) | Cierre: **Bs. 9.500** = 8.550 directos + 950 contingencia (10 %) | Suma literal de `costo_bs`: **Bs. 9.550** (Inicio 850 + Diseño 1.750 + Construcción 4.600 + Pruebas 1.350 + Cierre 1.000) → 9.550 + 950 = 10.500 | **Alta** | Conciliación en 09_CONSISTENCIA. Cifra declarada: Δ **Bs. 1.000**; además 950 = 10 % del total 9.500, no de los directos 8.550 (que serían 855). CSV **intactos**; dictamen del docente pendiente |
| CF-04 | CONTEXTO §3 P1 vs alcance de producto (RF) | P1 lista "pruebas QA por rol y capacitación operativa" como alcance | Son actividades del **proyecto** (tareas 4.1 y 5.2 de `plan_inicial.csv`), no funcionalidades del sistema; ningún RF las cubre | Media | Reclasificar P1: mantener producto (exportación, respaldos, historiales) y mover QA/capacitación a entregables de proyecto (ya están en el EDT) |
| CF-05 | CONTEXTO §1 vs §3 P1 (evaluación del éxito) | §1: éxito = RF-01…RF-07 + RNF (7 + 6) | §3 P1 agrega aceptaciones sin RF (capacitación, pruebas QA) | Baja | Derivada de CF-04; aceptación de P1 definida por entregables del EDT, no por RF |

## Conflictos verificados que NO existen (chequeo negativo)

| Cruce | Resultado |
| :--- | :--- |
| RF-05 (solo Super Admin aprueba/revierte) vs CONTEXTO §4 | Consistente |
| RF-02 (Almacenero) / RF-06 (Cajero) / RF-07 (Auditor) vs CONTEXTO §4 | Consistente |
| RNF-02 (solo lectura Auditor; sin reversión por otros roles) vs CONTEXTO §4 | Consistente |
| RNF-03 (≤ 2 s) vs CONTEXTO §2 (≤ 2 s mostrador) | Consistente |
| RNF-04 (respaldos diarios) vs CONTEXTO §2 y §6 | Consistente |
| CONTEXTO §6 (QA antes de H4; despliegue antes de H5) vs fechas del CSV (H4 = 04/02/2027, H5 = 09/02/2027) | Consistente |
| RF-01…RF-07 vs dominio del encabezado de TAREA (6 roles, FEFO, alertas, recetas, `PENDIENTE_APROBACION`, caja, bitácora) | Consistente |

## Conclusión

**5 conflictos** (1 de alta severidad: CF-03 presupuestario). Los cuatro restantes son documentales o de clasificación y no bloquean la línea base. Todos se registran para el docente **sin modificar las fuentes**. El detalle aritmético de CF-03 está en 09_CONSISTENCIA.
