# 01_validacion_REV01.md — Validación del plan y datos (Fase 1, re-auditoría REV01)

Fecha: 2026-12-28 | Versión base: `proyecto/resultados/reportes/01_validacion.md` (emisión previa, **sin sobrescribir**)
Motivo de revisión: re-auditoría real solicitada tras la actualización de TAREA.md (nueva Fase 0) y cruce con los reportes `01_CONTEXTO`…`09_CONSISTENCIA`.
Fuentes re-leídas: `AGENTS.md` (vacío), skill `planificacion-farmacia`, `CONTEXTO.md`, `RF.md`, `RNF.md`, `plan_inicial.csv`, `recursos.csv`.
Recálculo independiente ejecutado con PowerShell sobre los CSV: 21 filas, suma costos **9.550**, horas hojas **272**, horas total filas **488**, R1=**152 h**, R2=**136 h** — **idéntico a la emisión base**.

## 1. Resultados de verificación (confirmados en esta re-auditoría)

| Área | Resultado | Detalle |
| :--- | :--- | :--- |
| Estructura EDT/WBS | ✅ | Fases `1.0–5.0` (5), actividades `1.1–5.2` (11 hojas), hitos `H1–H5` (5, duración 0), ids `1…21` sin huecos; **no existe fila `RES`** (F-05) |
| Precedencias | ✅ | 21/21 relaciones `FS` verificadas, sin ciclos ni referencias rotas; `3.3 ← 10FS,11FS` |
| Paralelismo 3.1 ∥ 3.2 | ✅ | Ambas desde `7FS`: 15/01/2027 → 25/01/2027 (7 días hábiles c/u) |
| Calendario | ✅ | L–V 08:00–17:00 en `recursos.csv`; inicio `04/01/2027` = lunes; `horas = duración × 8` en 21/21 filas |
| Ruta crítica | ✅ | Recálculo día a día: 1.1→1.2→2.1→2.2→(3.1∥3.2)→3.3→4.1→4.2→5.1→5.2 = **27 días hábiles (04/01→09/02/2027)**; colchón 10–12/02 = 30 días / 6 semanas. Coincide 100 % con las fechas del CSV |
| Holguras | ⚠️ | Red serial: **total float = 0** en todas las actividades; única protección = colchón de 3 días (F-06) |
| Recursos | ✅ con Δ | R1 Barrientos Via Carminia Marcela (152 h declaradas), R2 Cruz Colque Florencio (136 h). Recálculo: R1 = **136 h**, R2 = **136 h** → **Δ R1 = 16 h** (= 3.3 al 100 % en vez de 50 %) (F-02). 50 %/50 % en `1.1` y `3.3` ✓ |
| Presupuesto | ❌ con Δ | Literal **9.550** vs declarado 8.550 (Δ **1.000**); 950 = 10 % del total 9.500, no de los directos (855). Cierre 9.500 se mantiene; **CSV intactos** (F-01 / CF-03) |
| Dominio farmacia | ✅ | Local único, 6 roles RBAC, FEFO, alertas, recetas, `PENDIENTE_APROBACION`, caja/arqueo, bitácora — RF-01…RF-07 y RNF-01…RNF-06 coherentes (ver 09_CONSISTENCIA) |
| Hitos (F-03) | ⚠️ | H1–H5 fechadas = fin del predecesor; con `FS` en ProjectLibre serán +1 día hábil (07/01, 15/01, 01/02, 05/02, 10/02). Sin sucesores → sin efecto en el fin 09/02 |

## 2. Hallazgos (actualizados con la Fase 0)

| ID | Sev. | Descripción | Referencia cruzada |
| :--- | :--- | :--- | :--- |
| F-01 | Alta | Costos literales 9.550 vs directos declarados 8.550 (Δ 1.000); base del 10 % ambigua | CF-03, 09_CONSISTENCIA §2 |
| F-02 | Media | Horas R1: 152 h declaradas vs 136 h recalculadas (Δ 16 h) | 09_CONSISTENCIA #15 |
| F-03 | Baja | Hitos +1 día hábil al importar con `FS` (sin efecto en ruta) | — |
| F-04 | Media | Filas resumen 1.0–5.0 duplican horas/costos (488 h vs 272 h) si se importan como tareas normales | — |
| F-05 | Media | No existe fila `RES` (reserva Bs. 950) en el CSV | 09_CONSISTENCIA #16 |
| F-06 | Media | Total float = 0 en toda la red | R-04 |
| F-07 | Alta | No existía `Practica1.pod` ni carpetas `proyecto/`; fuentes en `contexto/` y `datos/` (TAREA cita `proyecto/contexto/`) | C-06 |
| F-08 | Baja | CONTEXTO cita RNF-01…RNF-10 frente a 6 reales | CF-01 |
| **F-09** (nuevo) | Baja | CONTEXTO "Versión 2.0" vs §3 "versión 1.0" contradictorios | C-02, CF-02 |
| **F-10** (nuevo) | Media | P1 de CONTEXTO mezcla alcance de producto con actividades de proyecto (QA, capacitación) | CF-04, CF-05 |

## 3. Matriz de riesgos R-01 … R-06 (confirmada)

| ID | Riesgo | Prob. | Impacto | Mitigación |
| :--- | :--- | :--- | :--- | :--- |
| R-01 | Rechazo de la línea base por la diferencia presupuestaria 9.550 vs 8.550 | Media | Alto | Conciliación explícita (09_CONSISTENCIA); CSV intactos; dictamen antes de fijar costos en ProjectLibre (F-01/CF-03) |
| R-02 | Sobre-asignación de R1 (152 vs 136 h) | Media | Medio | Asignar unidades 50 % en 1.1 y 3.3 al crear el cronograma; verificar carga en Desktop (F-02) |
| R-03 | Desplazamiento +1 día hábil de hitos H1–H5 genera confusión en el Gantt | Alta | Baja | Documentar convención; sin sucesores en hitos (F-03) |
| R-04 | Cero holgura interna: cualquier desplazamiento mueve el fin 09/02/2027 | Alta | Alto | Colchón 10–12/02 como única reserva; vigilancia semanal (F-06) |
| R-05 | Importar 1.0–5.0 como tareas normales duplica horas y costos | Media | Alto | Crear como resúmenes en Desktop; verificar suma 272 h (F-04) |
| R-06 | Ausencia del `.pod` base obliga a reconstruir la línea base | Alta | Alto | Aportar/ubicar `Practica1.pod`; nunca sobrescribir originales (F-07) |

*Se conservan los IDs R-01…R-06 de la emisión base (ninguna riesgo fue retirado ni renombrado).*

## 4. Conclusión de la Fase 1 (REV01)

**Todos los resultados de la emisión base se confirman** tras el recálculo independiente: EDT íntegra, `FS` correctas, paralelismo 3.1∥3.2, ruta crítica 27 días hábiles (04/01→09/02/2027) + colchón al 12/02 (30 días / 6 semanas), roles y dedicaciones correctos, dominio de farmacia completo. Se añaden **2 hallazgos (F-09, F-10)** provenientes de la nueva Fase 0; el total es de **10 observaciones (F-01…F-10)**. Fuentes sin modificar. **Estado: apto para Fase 2 (propuesta ProjectLibre/MCP) — detención obligatoria para autorización antes de tocar XML.**
