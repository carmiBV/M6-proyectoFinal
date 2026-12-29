# 01 — Informe de validación documental y de datos (Fase 1)

Fecha de ejecución: 2026-12-28 | Práctica 1 — Línea base | Estado: **APROBADO CON OBSERVACIONES**
Fuentes leídas (en el orden requerido): `AGENTS.md` (vacío, 0 líneas), `.opencode/skills/planificacion-farmacia/SKILL.md`, `contexto/CONTEXTO.md`, `contexto/RF.md` (RF-01…RF-07), `contexto/RNF.md` (RNF-01…RNF-06), `datos/plan_inicial.csv`, `datos/recursos.csv`.

> **Nota de rutas:** TAREA.md referencia `proyecto/contexto/` y `proyecto/datos/`, pero los archivos fuente están en `contexto/` y `datos/` (raíz del proyecto). No existen `proyecto/resultados/`, `proyecto/evidencias/` ni el archivo base `Practica1.pod`. Los entregables se han creado en `proyecto/resultados/` según lo especificado en TAREA.md. Ver hallazgo **F-07**.

---

## 1. Estructura EDT/WBS — CUMPLE (con observaciones)

| Elemento | Esperado (TAREA/CONTEXTO) | Hallado en `plan_inicial.csv` | Estado |
| :--- | :--- | :--- | :--- |
| Fases | `1.0`–`5.0` | `1.0`, `2.0`, `3.0`, `4.0`, `5.0` (5 filas) | OK |
| Actividades | `1.1`–`5.2` | `1.1`, `1.2`, `2.1`, `2.2`, `3.1`, `3.2`, `3.3`, `4.1`, `4.2`, `5.1`, `5.2` (11 filas) | OK |
| Hitos | `H1`–`H5` | `H1`, `H2`, `H3`, `H4`, `H5` (5 filas, duración 0, `hito=Sí`) | OK |
| Reserva | `RES` | **No existe ninguna fila `RES`** en el CSV | **F-05** |
| Total filas | — | 21 tareas (ids 1–21, sin huecos ni duplicados) | OK |

**Predecesoras (todas `FS`, verificadas id a id):** 1.1 sin predecesora (inicio); 1.2←2; H1←3; 2.0←3; 2.1←3; 2.2←6; H2←7; 3.0←7; 3.1←7; 3.2←7; 3.3←10,11; H3←12; 4.0←12; 4.1←12; 4.2←15; H4←16; 5.0←16; 5.1←16; 5.2←19; H5←20. **Sin ciclos, sin referencias rotas.**

**Paralelismo 3.1 / 3.2:** ambas con predecesora `7FS` (2.2), ambas inician `2027-01-15` y finalizan `2027-01-25` (7 días hábiles c/u). **Paralelismo confirmado.**

**Observación estructural (F-04):** las filas de fase `1.0`–`5.0` son *resúmenes* cuyo rango coincide exactamente con el de sus hijos y repiten horas/costos agregados (suma de todas las filas = 488 h; suma solo de hojas = 272 h). Al importar en ProjectLibre deben crearse como tareas resumen (auto), nunca como tareas normales, para no duplicar esfuerzo ni costo.

---

## 2. Calendario, fechas y ruta crítica — CUMPLE

- **Calendario:** L–V 08:00–17:00 (`recursos.csv`, ambos recursos). Sin festivos documentados.
- **Inicio:** `2027-01-04` = lunes ✓.
- **Recomputo día a día de la cadena principal (todas las fechas del CSV coinciden):**

| Secuencia FS | Actividad | Inicio | Fin | Días hábiles |
| :--- | :--- | :--- | :--- | :--- |
| — | 1.1 | 04/01/2027 (lun) | 05/01/2027 (mar) | 2 |
| 1.1FS | 1.2 | 06/01/2027 (mié) | 06/01/2027 | 1 |
| 1.2FS | 2.1 | 07/01/2027 (jue) | 12/01/2027 (mar) | 4 |
| 2.1FS | 2.2 | 13/01/2027 (mié) | 14/01/2027 (jue) | 2 |
| 2.2FS | 3.1 ∥ 3.2 | 15/01/2027 (vie) | 25/01/2027 (lun) | 7 |
| 3.1FS,3.2FS | 3.3 | 26/01/2027 (mar) | 29/01/2027 (vie) | 4 |
| 3.3FS | 4.1 | 01/02/2027 (lun) | 03/02/2027 (mié) | 3 |
| 4.1FS | 4.2 | 04/02/2027 (jue) | 04/02/2027 | 1 |
| 4.2FS | 5.1 | 05/02/2027 (vie) | 08/02/2027 (lun) | 2 |
| 5.1FS | 5.2 | 09/02/2027 (mar) | 09/02/2027 | 1 |

- **Duración de la ruta crítica:** 04/01/2027 → 09/02/2027 = **27 días hábiles** ✓ (coincide con CONTEXTO §3).
- **Colchón:** 10/02, 11/02, 12/02/2027 = 3 días hábiles → fin macro **12/02/2027** ✓.
- **Horizonte macro:** 30 días hábiles = 6 semanas ✓.
- **Resúmenes de fase** (`1.0` 3d, `2.0` 6d, `3.0` 11d, `4.0` 4d, `5.0` 3d): todos cuadran con sus hijos ✓.
- **Horas:** `horas = duracion_dias × 8` en las 21 filas ✓.
- **Observación F-03 (hitos):** H1–H5 están fechadas **el mismo día** que el fin de su predecesora (`H1=06/01`, `H2=14/01`, `H3=29/01`, `H4=04/02`, `H5=09/02`), convención "marca el cierre del predecesor". En ProjectLibre un enlace `FS` de duración 0 colocará el hito en el **siguiente día hábil** (07/01, 15/01, 01/02, 05/02, 10/02). Ningún hito tiene sucesores, por lo que el desplazamiento **no altera** el resto del cronograma ni el fin `09/02/2027`; solo cambia la visualización en el Gantt.
- **Observación F-06 (holguras):** toda la red es una cadena serial (más la bifurcación 3.1∥3.2 de duración idéntica). **Total float = 0 en todas las actividades**: no hay holgura interna; la única protección es el colchón de 3 días fuera de la red.

---

## 3. Recursos y roles — CUMPLE con observación aritmética

| Requisito | Hallado | Estado |
| :--- | :--- | :--- |
| `Responsable A` = Barrientos Via Carminia Marcela | `R1` en `recursos.csv` | OK |
| `Responsable B` = Cruz Colque Florencio | `R2` en `recursos.csv` | OK |
| Dedicación 50%/50% en `1.1` | `"R1 (50%), R2 (50%)"` | OK |
| Dedicación 50%/50% en `3.3` | `"R1 (50%), R2 (50%)"` | OK |
| Calendario L-V 08:00–17:00 | Ambos recursos | OK |
| Módulos clave por recurso | Coherentes con la asignación de tareas (R1: modelado/Super Admin/QA/despliegue; R2: EDT/API/FEFO/QA/capacitación) | OK |

**Recálculo de horas por recurso desde `plan_inicial.csv` (hojas únicas):**

- **R1:** 2.1 (32 h) + 3.1 (56 h) + 4.2 (8 h) + 5.1 (16 h) + 50% de 1.1 (8 h) + 50% de 3.3 (16 h) = **136 h**
- **R2:** 1.2 (8 h) + 2.2 (16 h) + 3.2 (56 h) + 4.1 (24 h) + 5.2 (8 h) + 50% de 1.1 (8 h) + 50% de 3.3 (16 h) = **136 h**
- **Total planificado desde el plan:** 272 h.

**F-02 (observación de auditoría):** `recursos.csv` declara **R1 = 152 h** y **R2 = 136 h** (total 288 h). R2 coincide; R1 excede en **16 h** el recálculo. La diferencia equivale exactamente a contar la tarea `3.3` al 100 % para R1 (32 h) en lugar del 50 % documentado (16 h). **No se modifica el CSV**; se registra para revisión del docente.

---

## 4. Presupuesto y conciliación — DIFERENCIA DETECTADA (no alterar CSV)

Suma literal de `costo_bs` por fase (solo filas con costo > 0):

| Fase | Actividades con costo | Suma (Bs.) |
| :--- | :--- | :--- |
| 1.0 Inicio | 1.1 (500) + 1.2 (350) | 850 |
| 2.0 Diseño | 2.1 (1.050) + 2.2 (700) | 1.750 |
| 3.0 Construcción | 3.1 (1.850) + 3.2 (1.750) + 3.3 (1.000) | 4.600 |
| 4.0 Pruebas | 4.1 (850) + 4.2 (500) | 1.350 |
| 5.0 Cierre | 5.1 (600) + 5.2 (400) | 1.000 |
| **Total literal** | | **9.550** |

**F-01 (diferencia aritmética documentada, sin tocar los CSV):**

| Concepto | Declarado (CONTEXTO §3) | Literal desde CSV | Diferencia |
| :--- | :--- | :--- | :--- |
| Costos directos | Bs. 8.550 | Bs. 9.550 | **+Bs. 1.000** |
| Reserva de contingencia | Bs. 950 (= 10 %) | no existe fila `RES` | — |
| **Total línea base** | **Bs. 9.500** (8.550 + 950) | 9.550 + 950 = 10.500 | **+Bs. 1.000** |

- La cifra cerrada de Bs. 9.500 **sí** cuadra como 8.550 + 950, pero los costos literales de las actividades suman 9.550, no 8.550.
- Adicional: 950 equivale al **10 % del total 9.500**, no al 10 % de los directos 8.550 (que sería 855); y 10 % de 9.550 sería 955.
- **Acción:** se mantiene el cierre de Bs. 9.500 y los CSV intactos; la diferencia queda como **observación de auditoría** para el docente (ver R-01).

---

## 5. Dominio de farmacia (RF-01…RF-07, RNF-01…RNF-06) — CUMPLE

| Requisito | Evidencia en fuentes | Estado |
| :--- | :--- | :--- |
| Farmacia de local único (sin sucursales) | CONTEXTO §1–2, §5 (excluye multisucursal); `plan_inicial.csv` entregables | OK |
| RBAC 6 roles (Super Admin, Regente, Vendedor, Cajero, Almacenero, Auditor) | RF-01; CONTEXTO §4 (6 roles detallados); RNF-05; tareas 1.1, 3.1, 4.1 | OK |
| Inventario FEFO | RF-02; CONTEXTO §2–3; tareas 2.1, 3.2 | OK |
| Alertas de vencimiento y stock mínimo | RF-03; CONTEXTO §3 P0; tareas 3.2, 4.1 | OK |
| Ventas con validación de recetas | RF-04; CONTEXTO §2–3; tareas 3.2, 3.3 | OK |
| Flujo de anulación `PENDIENTE_APROBACION` | RF-05; CONTEXTO §3–4; tareas 3.1, 3.3, 4.1 | OK |
| Caja/arqueo independiente | RF-06; CONTEXTO §2–3; tareas 3.3 | OK |
| Bitácora inmutable | RF-07 + RNF-02; CONTEXTO §2; tareas 2.1, 3.1 | OK |
| RNF-01…RNF-06 (ACID, seguridad, LAN ≤2 s, respaldos, usabilidad, Git/OpenAPI) | RNF.md completo; entregable de 1.1 cita `RNF-01..RNF-06` | OK |

**F-08 (menor):** CONTEXTO §1 menciona `RNF-01–RNF-10, ajustando el rango si tu archivo final contiene menos métricas`; el archivo real tiene **6** (RNF-01…RNF-06). La propia CONTEXTO autoriza el ajuste; sin impacto.

---

## 6. Inconsistencias detectadas (resumen)

| ID | Severidad | Descripción | Tratamiento |
| :--- | :--- | :--- | :--- |
| F-01 | Alta | Costos literales = Bs. 9.550 vs. directos declarados Bs. 8.550 (Δ 1.000); 950 = 10 % del total, no de los directos | Documentada; CSV intactos; cierre 9.500 se mantiene |
| F-02 | Media | Horas R1: 152 h declaradas vs. 136 h recalculadas (Δ 16 h = 3.3 al 100 %) | Documentada; CSV intactos |
| F-03 | Baja | Hitos H1–H5 fechados = fin del predecesor; con `FS` en ProjectLibre serán +1 día hábil (sin efecto en la ruta) | Aceptada; documentar en informe ProjectLibre |
| F-04 | Media | Filas resumen 1.0–5.0 duplican horas/costos de sus hijos (488 h vs. 272 h) | Importar como tareas resumen |
| F-05 | Media | No existe fila `RES` (reserva Bs. 950) en `plan_inicial.csv` | Reserva solo a nivel de presupuesto; crearla como concepto aparte si el docente lo exige |
| F-06 | Media | Total float = 0 en toda la red; solo protege el colchón de 3 días | Riesgo R-04 |
| F-07 | Alta | No existe `proyecto/resultados/`, `proyecto/evidencias/` ni el base **`Practica1.pod`**; fuentes están en `contexto/` y `datos/` (sin `proyecto/`) | Creada la estructura de salida; falta aportar/ubicar el `.pod` |
| F-08 | Baja | CONTEXTO cita RNF-01…RNF-10; hay 6 RNF (autorizado por la propia CONTEXTO) | Sin impacto |

---

## 7. Matriz de riesgos R-01 … R-06

> Propuesta derivada de los hallazgos de esta validación (el CSV solo declara que 1.2 entregará "riesgos R-01..R-06"; no existe un archivo de riesgos previo). Requiere confirmación del docente.

| ID | Riesgo | Prob. | Impacto | Responsable | Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R-01 | El docente rechace la línea base por la diferencia presupuestaria (9.550 literal vs. 8.550 declarados) | Media | Alto | Responsable A | Conciliación explícita en informe; no alterar CSV; solicitar dictamen antes de fijar costos en ProjectLibre |
| R-02 | Sobre-asignación de R1 (152 h vs. 136 h reales) cause sobrecarga al ejecutar | Media | Medio | Responsable B | Recalcular unidades al asignar en ProjectLibre (50 % en 1.1 y 3.3) |
| R-03 | Desplazamiento de hitos H1–H5 (+1 día hábil) genere confusión en el Gantt | Alta | Baja | Responsable A | Documentar la convención; ningún hito tiene sucesores (sin impacto en fechas) |
| R-04 | Cero holgura interna: cualquier desplazamiento mueve el fin 09/02/2027 | Alta | Alto | Ambos | Colchón de 3 días (10–12/02/2027) como única reserva; vigilancia semanal |
| R-05 | Importar 1.0–5.0 como tareas normales duplique horas y costos | Media | Alto | Responsable A | Crearlas como resúmenes automáticos; verificar suma 272 h / costos tras importar |
| R-06 | Ausencia del archivo base `Practica1.pod` impide contrastar y obliga a reconstruir la línea base | Alta | Alto | Ambos | Aportar/ubicar el `.pod` antes de Fase 3; nunca sobrescribir originales |

---

## 8. Conclusión de la Fase 1

La EDT, dependencias `FS`, paralelismo 3.1/3.2, calendario L–V, inicio `04/01/2027`, fin de ruta crítica `09/02/2027` (27 días hábiles) + colchón al `12/02/2027` (30 días / 6 semanas), roles y dedicaciones 50/50, y el dominio de farmacia (RF-01…RF-07, RNF-01…RNF-06) están **coherentes y verificados**. Se detectaron **8 observaciones** (F-01…F-08), de las cuales F-01 (presupuesto), F-02 (horas R1) y F-07 (falta del `.pod`) requieren decisión del docente. **No se ha modificado ningún archivo fuente.** Siguiente paso: Fase 2 (propuesta ProjectLibre/MCP) y **solicitud de autorización** antes de generar XML.
