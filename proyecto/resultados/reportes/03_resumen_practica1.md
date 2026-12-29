# 03 — Resumen de Práctica 1 (Fase 4 — cierre)

Fecha: 2026-12-28 | Alcance: **Línea base** (sin datos de seguimiento; no se registran avances ni métricas EVM ejecutadas)

## 1. Estado final de validación

| Dimensión | Estado | Evidencia / observación principal |
| :--- | :--- | :--- |
| **Alcance** | ✅ Validado | EDT 1.0–5.0, actividades 1.1–5.2, hitos H1–H5; dominio de farmacia de local único coherente con RF-01…RF-07 y RNF-01…RNF-06 (6 roles RBAC, FEFO, alertas, recetas, `PENDIENTE_APROBACION`, caja/arqueo, bitácora). Observación: no existe fila `RES` para la reserva (F-05); CONTEXTO cita RNF-01…RNF-10 frente a 6 reales (F-08, autorizado). |
| **Tiempo** | ✅ Validado | Inicio 04/01/2027 (lunes); ruta crítica 27 días hábiles hasta **09/02/2027**; colchón 10–12/02 → fin macro **12/02/2027** (30 días / 6 semanas). Precedencias `FS` verificadas una a una, paralelismo 3.1∥3.2 confirmado. **Total float = 0** en toda la red (F-06 / R-04); hitos H1–H5 desplazarán +1 día hábil en Desktop (F-03 / R-03), sin efecto en el fin. |
| **Costo** | ⚠️ Validado con diferencia | Cierre declarado **Bs. 9.500** (8.550 + 950). Suma literal de actividades = **Bs. 9.550** → **Δ Bs. 1.000** documentado como observación de auditoría (F-01 / R-01); 950 = 10 % del total, no de los directos. **CSV originales sin modificar.** Costos aún no cargados en ProjectLibre (paso M-6). |
| **Recursos** | ⚠️ Validado con diferencia | Roles y dedicaciones 50 %/50 % en 1.1 y 3.3 correctos. Horas recalculadas: R1 = 136 h, R2 = 136 h; `recursos.csv` declara R1 = 152 h → **Δ 16 h** (F-02 / R-02). |
| **Riesgos** | ✅ Matriz propuesta | R-01…R-06 definidas en `01_validacion.md` (derivadas de hallazgos; requieren confirmación del docente). |

## 2. Archivos creados (rutas absolutas)

| Archivo | Descripción |
| :--- | :--- |
| `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\reportes\01_validacion.md` | Fase 1 — validación documental, hallazgos F-01…F-08, matriz R-01…R-06 |
| `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\linea_base\Practica1.xml` | Fase 3 — archivo de intercambio generado vía MCP (21 tareas, FS, hitos, recursos) |
| `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\reportes\02_plan_projectlibre.md` | Fase 3 — equivalencia de IDs, ruta crítica, pasos manuales M-1…M-8, evidencias previstas |
| `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\reportes\03_resumen_practica1.md` | Este archivo — cierre de Práctica 1 |

**Archivos no modificados:** `contexto/CONTEXTO.md`, `contexto/RF.md`, `contexto/RNF.md`, `datos/plan_inicial.csv`, `datos/recursos.csv`, `AGENTS.md`, `TAREA.md` y el skill — **ninguna fuente original fue alterada**. No existe `Practica1.pod` que preservar (F-07).

**Carpetas creadas:** `proyecto\resultados\reportes\`, `proyecto\resultados\linea_base\`. Pendiente de crear por el usuario: `proyecto\evidencias\`.

## 3. Observaciones de auditoría pendientes (para el docente)

1. **F-01 / R-01 — Presupuesto:** conciliar Bs. 9.550 (literal) vs. Bs. 8.550 (declarados) y el cierre de Bs. 9.500; definir si alguna partida debe ajustarse **en una versión nueva de los CSV** (no se alteraron los originales) o si el error está en la cifra declarada.
2. **F-02 / R-02 — Horas R1:** confirmar si 152 h o 136 h son correctas para `recursos.csv` (la diferencia corresponde a 3.3 al 100 % en vez de 50 %).
3. **F-05 — Reserva `RES`:** definir si la reserva de Bs. 950 debe figurar como fila/entidad en el EDT o solo como línea presupuestaria.
4. **F-07 — Línea base ausente:** aportar/ubicar el archivo `Practica1.pod` original de referencia; la estructura de carpetas real (`contexto/`, `datos/`) difiere de la citada en TAREA.md (`proyecto/contexto/`, `proyecto/datos/`).
5. **Confirmación de R-01…R-06:** la matriz de riesgos fue derivada de los hallazgos, no de una fuente previa.
6. **Pendientes manuales M-1…M-8** (ver `02_plan_projectlibre.md`): resúmenes, calendario, carga de recursos, recálculo, Gantt, costos, guardado `.pod` y establecimiento de línea base.
7. **Timeout del MCP:** `create_project` expiró (-32001) pero el XML se escribió completo; se verificó por lectura directa. Reportar si se repite.

## 4. Preparación para una eventual Práctica 2

- **Base disponible:** `Practica1.xml` con estructura EDT completa, equivalencia de IDs 1:1 (CSV ↔ ProjectLibre) y ruta crítica documentada.
- **Para arrancar el seguimiento (sin mezclar datos ahora):** importar/guardar el `.pod`, fijar la línea base en Desktop y recién entonces registrar % de avance, costos reales y fechas reales por tarea.
- **Vigilar:** R-04 (cero holgura: cualquier desplazamiento mueve el 09/02/2027; colchón de 3 días), R-02 (carga de R1) y R-05 (resúmenes duplicados).
- **No se incluyó:** porcentaje de avance, EVM (PV/EV/AC), desviaciones ni capturas — no existen datos ejecutados y no se inventan.

---
*Estado global Práctica 1: **Línea base generada y validada con 8 observaciones (F-01…F-08); pendientes de decisión docente y de los pasos manuales en ProjectLibre Desktop.***
