# 09_CONSISTENCIA.md — Cruce integral de fuentes (contexto ↔ RF ↔ RNF ↔ CSV ↔ presupuesto)

Fecha: 2026-12-28 | Fase 0 (Previa) — reporte cierre de la auditoría documental
Fuentes: `contexto/CONTEXTO.md`, `contexto/RF.md`, `contexto/RNF.md`, `datos/plan_inicial.csv`, `datos/recursos.csv`.

## 1. Matriz de trazabilidad cruzada

| # | Elemento | CONTEXTO | RF | RNF | plan_inicial.csv | recursos.csv | Resultado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Farmacia de local único | §1, §2, §5 | — | — | entregables (1.1, 3.x) | — | ✅ |
| 2 | RBAC 6 roles | §3 P0, §4 | RF-01 | RNF-02, RNF-05 | 1.1, 3.1, 4.1 | módulos clave R1/R2 | ✅ |
| 3 | Inventario FEFO | §1–§3 | RF-02 | RNF-01 | 2.1, 3.2 | R1/R2 | ✅ |
| 4 | Alertas vencimiento + stock mínimo | §1, §3 | RF-03 | — | 3.2, 4.1 | R2 | ✅ (umbrales sin definir → AMB-RF-01) |
| 5 | Ventas + validación de recetas | §2, §3 | RF-04 | — | 3.2, 3.3 | R1/R2 | ✅ ("cuando corresponda" → AMB-RF-02) |
| 6 | Anulación `PENDIENTE_APROBACION` | §3, §4 | RF-05 | RNF-02 | 3.1, 3.3, 4.1 | R1/R2 | ✅ |
| 7 | Caja/arqueo independiente | §2, §3 | RF-06 | — | 3.3 | R1/R2 | ✅ |
| 8 | Bitácora inmutable | §2–§4 | RF-07 | RNF-02 | 2.1, 3.1 | R1 | ✅ |
| 9 | Rango de RNF | §1: "RNF-01–RNF-10" (con nota de ajuste) | — | **RNF-01…RNF-06** | entregable 1.1: `RNF-01..RNF-06` | — | ⚠️ CF-01 |
| 10 | Responsables A/B | Encabezado | — | — | recursos en tareas | R1 = Barrientos Via Carminia Marcela; R2 = Cruz Colque Florencio | ✅ |
| 11 | Calendario L–V 08:00–17:00 | §3 | — | — | fechas L–V verificadas | `calendario` = L-V 08:00-17:00 | ✅ |
| 12 | Inicio 04/01/2027 → ruta crítica 09/02/2027 (27 hb) + colchón 12/02 (30 hb / 6 sem) | §3 | — | — | recalculado: **coincide** | — | ✅ |
| 13 | Dedicación 50 %/50 % en 1.1 y 3.3 | — | — | — | `"R1 (50%), R2 (50%)"` en filas 2 y 12 | capacidad 100 % c/u | ✅ |
| 14 | Presupuesto | §3: **9.500** = 8.550 + 950 | — | — | suma literal **9.550** | — | ❌ **CF-03 / F-01** |
| 15 | Horas planificadas | — | — | — | hojas = **272 h** (total filas 488 h) | R1 **152 h** + R2 136 h = 288 h | ⚠️ **F-02**: R1 recalculado = 136 h (Δ 16 h) |
| 16 | Reserva `RES` | §3 (Bs. 950) | — | — | **no existe fila RES** | — | ⚠️ F-05 |

## 2. Observación presupuestaria (exigida por TAREA)

| Concepto | Declarado (CONTEXTO §3) | Literal (`plan_inicial.csv`) | Δ |
| :--- | :--- | :--- | :--- |
| Costos directos | Bs. 8.550 | **Bs. 9.550** (850 + 1.750 + 4.600 + 1.350 + 1.000) | **+ Bs. 1.000** |
| Contingencia | Bs. 950 (= 10 % del total 9.500) | fila `RES` inexistente; 10 % de 8.550 = 855; 10 % de 9.550 = 955 | definiendo base |
| **Cierre** | **Bs. 9.500** | 9.550 + 950 = 10.500 | **+ Bs. 1.000** |

**Conclusión aritmética:** el cierre de Bs. 9.500 solo se sostiene con la cifra de directos **declarada** (8.550), no con la suma literal (9.550). Diferencia documentada como **observación de auditoría**; los CSV originales **no se modifican** (dictamen del docente: corregir partidas en una versión futura de los datos o aceptar 9.550 como directos).

## 3. Chequeo de identificadores y estructura (fuente de verdad = CSV)

- 21 filas, ids `1…21` sin huecos; fases `1.0–5.0` (5), actividades `1.1–5.2` (11 hojas), hitos `H1–H5` (5) ✓
- Precedencias `FS` íntegras (sin ciclos); paralelismo `3.1 ∥ 3.2` (ambas desde `7FS`, 15/01→25/01) ✓
- `horas = duración × 8` en las 21 filas ✓; hitos con 0 días / 0 h ✓
- Reserva `RES`: ausente como fila (F-05) — solo existe como concepto presupuestario en CONTEXTO.

## 4. Balance de hallazgos de la Fase 0

| Reporte | Hallazgos |
| :--- | :--- |
| 01_CONTEXTO | C-01…C-06 (6) |
| 02_VALIDACION_RF | V-01…V-03; 7 RF válidos (4 con observación) |
| 03_AMBIGUEDAD_RF | AMB-RF-01…08 (8) |
| 04_CONFLICTOS_RF | CF-01…CF-05 (5; 1 alta) |
| 05_BRECHAS_RF | BR-RF-01…08 (8; 3 altas) |
| 06_VALIDACION_RNF | V-RNF-01…03; 6 RNF válidos |
| 07_AMBIGUEDAD_RNF | AMB-RNF-01…06 (6) |
| 08_BRECHAS_RNF | BR-RNF-01…06 (6; 2 altas) |
| 09_CONSISTENCIA | 16 cruces: 11 ✅, 3 ⚠️, 1 ❌ (presupuesto), 1 ⚠️ (horas) |

**Sin archivos `*_REV01/REV02`:** esta es la primera emisión de los reportes 01–09; no hubo corrección previa sobre la que re-auditar.

## 5. Conclusión global de la Fase 0

El conjunto **contexto + RF-01…RF-07 + RNF-01…RNF-06 + CSV** es **consistente en alcance, dominio, calendario y recursos**, con **un conflicto de alta severidad (presupuesto 9.500 vs 9.550)**, uno medio de rango RNF (CF-01), 14 ambigüedades y 14 brechas que quedan para decisión del docente. Ninguna fuente fue modificada. **Estado: apto para pasar a la Fase 1 (validación del plan y datos).**
