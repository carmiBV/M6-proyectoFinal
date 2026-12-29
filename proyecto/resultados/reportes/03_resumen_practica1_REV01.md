# 03_resumen_practica1_REV01.md — Cierre de Práctica 1 (Fase 4, REV01)

Fecha: 2026-12-28 | Versión base: `proyecto/resultados/reportes/03_resumen_practica1.md` (**sin sobrescribir**)
Motivo de revisión: cierre re-emitido tras la actualización de TAREA.md (nueva Fase 0), la re-auditoría de la Fase 1 (`01_validacion_REV01.md`) y la re-verificación del XML (`02_plan_projectlibre_REV01.md`).
Alcance: **línea base únicamente** — sin datos de seguimiento, sin avances ni métricas EVM ejecutadas.

## 1. Estado final de validación

| Dimensión | Estado | Evidencia / observación principal |
| :--- | :--- | :--- |
| **Alcance** | ✅ Validado | EDT `1.0–5.0`, actividades `1.1–5.2`, hitos `H1–H5` verificadas; dominio de farmacia de local único coherente en las 5 fuentes (09_CONSISTENCIA: 11/16 cruces ✅). RF-01…RF-07 y RNF-01…RNF-06 válidos. **Pendientes:** 14 ambigüedades (AMB-RF-01…08, AMB-RNF-01…06) y 14 brechas (BR-RF-01…08, BR-RNF-01…06) para dictamen del docente; sin fila `RES` (F-05); CONTEXTO cita RNF hasta 10 (CF-01). |
| **Tiempo** | ✅ Validado | Inicio `04/01/2027` (lunes); ruta crítica **27 días hábiles** hasta `09/02/2027` (recálculo independiente, coincide 100 % con el CSV); colchón 10–12/02 → fin macro `12/02/2027` (30 días / 6 semanas). Precedencias `FS` íntegras, paralelismo `3.1 ∥ 3.2` confirmado. **Total float = 0** (F-06/R-04); hitos +1 día hábil en Desktop (F-03/R-03), sin efecto en el fin. |
| **Costo** | ⚠️ Con diferencia documentada | Cierre declarado **Bs. 9.500** (8.550 + 950); suma literal del CSV = **Bs. 9.550** → **Δ Bs. 1.000** (F-01/CF-03); 950 = 10 % del total, no de los directos (855). **CSV intactos**; costos aún no cargados en ProjectLibre (paso M-6). |
| **Recursos** | ⚠️ Con diferencia documentada | R1 Barrientos Via Carminia Marcela (152 h declaradas) y R2 Cruz Colque Florencio (136 h); dedicación 50 %/50 % en `1.1` y `3.3` ✓. Recálculo: R1 = 136 h → **Δ 16 h** (F-02). Unidades 50 % confirmadas en el XML (02_REV01 §2). |
| **Riesgos** | ✅ Matriz confirmada | **R-01…R-06** reconfirmadas en `01_validacion_REV01.md` §3 (presupuesto, horas R1, hitos, cero holgura, resúmenes duplicados, falta del `.pod`). |
| **Línea base (XML)** | ✅ Re-verificada | `Practica1.xml` sin cambios: 21 tareas, equivalencia de IDs 1:1, FS completas, 5 hitos, recursos 50 %/100 % (02_REV01). Pasos manuales M-1…M-8 pendientes en Desktop. |

## 2. Archivos creados (rutas absolutas)

### Fase 0 — auditoría documental (`proyecto\resultados\`)
1. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\01_CONTEXTO.md`
2. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\02_VALIDACION_RF.md`
3. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\03_AMBIGUEDAD_RF.md`
4. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\04_CONFLICTOS_RF.md`
5. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\05_BRECHAS_RF.md`
6. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\06_VALIDACION_RNF.md`
7. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\07_AMBIGUEDAD_RNF.md`
8. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\08_BRECHAS_RNF.md`
9. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\09_CONSISTENCIA.md`

### Fases 1, 3 y 4 — validación, plan y cierre (`proyecto\resultados\reportes\` y `linea_base\`)
10. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\reportes\01_validacion_REV01.md`
11. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\reportes\02_plan_projectlibre_REV01.md`
12. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\reportes\03_resumen_practica1_REV01.md` (este archivo)
13. `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\linea_base\Practica1.xml` (re-verificado, sin alterar)

### Versiones previas conservadas (no sobrescritas)
- `reportes\01_validacion.md`, `reportes\02_plan_projectlibre.md`, `reportes\03_resumen_practica1.md` (emisión anterior de las Fases 1/3/4).

**Fuentes no modificadas:** `AGENTS.md`, `TAREA.md`, skill, `contexto\{CONTEXTO,RF,RNF}.md`, `datos\{plan_inicial,recursos}.csv`. **No existe `Practica1.pod`** que preservar (F-07).

## 3. Observaciones de auditoría pendientes (para el docente)

1. **Presupuesto (F-01/CF-03, alta):** conciliar Bs. 9.550 (literal) vs. Bs. 8.550 (declarados) y el cierre de Bs. 9.500; definir si se corrigen partidas en una **versión nueva** de los CSV (los originales quedan intactos).
2. **Horas R1 (F-02):** confirmar 152 h vs. 136 h en `recursos.csv`.
3. **Conflictos documentales:** rango RNF (CF-01), versión del CONTEXTO (CF-02/F-09), clasificación P1 producto/proyecto (CF-04/F-10).
4. **Ambigüedades de mayor impacto:** AMB-RF-01 (umbrales de alerta), AMB-RF-02 (alcance de recetas), AMB-RNF-03 (criterio ≤ 2 s), AMB-RF-03 (semántica "revertir").
5. **Brechas de prioridad alta:** BR-RF-01 (autenticación), BR-RF-02 (configuración de umbrales), BR-RF-03 (catálogo maestro), BR-RNF-01 (restauración de respaldos), BR-RNF-02 (sesión/cifrado).
6. **Reserva `RES`:** definir si la Bs. 950 figura como fila del EDT o solo como línea presupuestaria (F-05).
7. **Línea base ausente:** aportar/ubicar el `Practica1.pod` original; las rutas reales (`contexto/`, `datos/`) difieren de las citadas en TAREA (`proyecto/contexto/`, `proyecto/datos/`) (F-07/C-06).
8. **Pendientes manuales M-1…M-8** en ProjectLibre Desktop (resúmenes, calendario, carga horaria 136/136 h, recálculo, Gantt, costos, guardado `.pod`, fijar línea base) y capturas en `proyecto\evidencias\` (02_REV01 §4–5).

## 4. Preparación para una eventual Práctica 2

- **Base disponible:** `Practica1.xml` re-verificado + tabla de equivalencias CSV ↔ ProjectLibre (1:1) + ruta crítica documentada y recalculada de forma independiente.
- **Para iniciar el seguimiento (sin mezclar datos ahora):** completar M-1…M-8, guardar `Practica1.pod`, fijar la línea base en Desktop y recién entonces registrar % de avance, costos reales y fechas reales por tarea.
- **Vigilar en el seguimiento:** R-04 (cero holgura → cualquier desplazamiento mueve el 09/02/2027; colchón de 3 días), R-02 (carga de R1 = 136 h), R-05 (resúmenes 1.0–5.0 duplicados).
- **Riesgos y hallazgos a retomar:** R-01…R-06, F-01…F-10 y las decisiones pendientes de §3.
- **No se incluyó:** porcentajes de avance, EVM (PV/EV/AC), desviaciones ni capturas — no existen datos ejecutados y no se inventan.

---
*Estado global Práctica 1 (REV01): **Fase 0 (9 auditorías) + Fase 1 + Fase 3 re-verificada + Fase 4 cerradas; 10 observaciones (F-01…F-10) y 6 riesgos (R-01…R-06) pendientes de dictamen docente; sin modificar ninguna fuente ni versión previa.***
