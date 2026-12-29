# 02 — Plan en ProjectLibre / MCP (Fase 3 — línea base)

Fecha: 2026-12-28 | Archivo generado: `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\linea_base\Practica1.xml` (50.326 bytes, nuevo; **no** se sobrescribió ningún original — el `.pod` de referencia no existe, ver F-07).
Autorización: concedida por el usuario antes de generar el XML (Fase 2 → Fase 3).

## 1. Ejecución vía MCP (herramientas utilizadas)

| Paso | Herramienta MCP | Resultado observado |
| :--- | :--- | :--- |
| Crear proyecto + 21 tareas, duraciones, hitos, predecesoras `FS` | `projectlibre_create_project` | ⚠️ La llamada expiró por timeout (error -32001), **pero el archivo sí se escribió**; verificado posteriormente con `list_tasks`: 21/21 tareas correctas |
| Asignar R1/R2 al 50 % en 1.1 y 3.3 | `projectlibre_assign_resource` (`units=50`) | OK: 4 asignaciones escritas |
| Verificación de estructura | `projectlibre_list_tasks` | OK: 21 tareas, ids y predecesoras idénticos al CSV |
| Verificación de recursos | `projectlibre_list_resources` | OK: R1 (6 asignaciones) y R2 (7 asignaciones) |
| Ruta crítica / holguras | `projectlibre_critical_path` | Parcial: `free_slack = 0.0d` en las 11 actividades de cadena; `critical_task_ids = []` y fechas `null` (ver §3) |
| Resumen | `projectlibre_summarize_project` | OK: inicio `2027-01-04T08:00`, 21 tareas, 2 recursos, 5 hitos |

**Verificación directa del XML (lectura del archivo):** calendario base L–V 08:00–12:00 / 13:00–17:00 (8 h efectivas), `DayWorking=0` en DayType 1 y 7 (fin de semana), sin días festivos, `StartDate = 2027-01-04T08:00`, `ScheduleFromStart=1`. Asignaciones con `<Units>0.5</Units>` en tareas 2 y 12 ✓; `<Units>1</Units>` en el resto.

## 2. Tabla de equivalencia de IDs (confirmada tras creación)

| CSV `id` | WBS | ProjectLibre `UID`/`id` | Tipo | Predecesoras (FS) | Recurso (unidades) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1.0 | 1 | Tarea resumen* | — | — |
| 2 | 1.1 | 2 | Tarea | — | R1 50 %, R2 50 % |
| 3 | 1.2 | 3 | Tarea | 2 | R2 100 % |
| 4 | H1 | 4 | Hito | 3 | — |
| 5 | 2.0 | 5 | Tarea resumen* | 3 | — |
| 6 | 2.1 | 6 | Tarea | 3 | R1 100 % |
| 7 | 2.2 | 7 | Tarea | 6 | R2 100 % |
| 8 | H2 | 8 | Hito | 7 | — |
| 9 | 3.0 | 9 | Tarea resumen* | 7 | — |
| 10 | 3.1 | 10 | Tarea | 7 | R1 100 % |
| 11 | 3.2 | 11 | Tarea | 7 | R2 100 % |
| 12 | 3.3 | 12 | Tarea | 10, 11 | R1 50 %, R2 50 % |
| 13 | H3 | 13 | Hito | 12 | — |
| 14 | 4.0 | 14 | Tarea resumen* | 12 | — |
| 15 | 4.1 | 15 | Tarea | 12 | R2 100 % |
| 16 | 4.2 | 16 | Tarea | 15 | R1 100 % |
| 17 | H4 | 17 | Hito | 16 | — |
| 18 | 5.0 | 18 | Tarea resumen* | 16 | — |
| 19 | 5.1 | 19 | Tarea | 16 | R1 100 % |
| 20 | 5.2 | 20 | Tarea | 19 | R2 100 % |
| 21 | H5 | 21 | Hito | 20 | — |
| — | RES | *no aplica* | Presupuesto (Bs. 950) | — | Ver F-05 (01_validacion.md) |

**Equivalencia 1:1 exacta:** los `id` de ProjectLibre coinciden con los `id` del CSV (orden de creación idéntico). Sin desalineación.
\* `1.0`–`5.0` se crearon como tareas normales (MCP no soporta tareas resumen) → **paso manual M-1**.

## 3. Ruta crítica y holguras

- **MCP (`critical_path`):** `free_slack = 0.0d` en las 11 actividades hoja (1.1, 1.2, 2.1, 2.2, 3.1, 3.2, 3.3, 4.1, 4.2, 5.1, 5.2) → confirma **cero holgura libre** en la cadena (coherente con F-06). **No** devolvió `critical_task_ids` ni fechas (`start/finish = null`, proyecto `finish = null`): el XML no contiene campos `<Start>/<Finish>` calculados (0 ocurrencias) porque la calendarización la ejecuta ProjectLibre Desktop al abrir el archivo.
- **Recomputo independiente (Fase 1, `01_validacion.md` §2):** cadena 1.1→1.2→2.1→2.2→(3.1∥3.2)→3.3→4.1→4.2→5.1→5.2 = **04/01/2027 → 09/02/2027 (27 días hábiles)**, colchón 10–12/02 (30 días / 6 semanas). **Todo float total = 0**; única reserva: el colchón de 3 días fuera de la red.
- **Verificación final tras abrir en Desktop:** comprobar en el Gantt que el proyecto termine el **09/02/2027** y que las fechas coincidan con la tabla de §2 del informe 01.

## 4. Pasos manuales pendientes en ProjectLibre Desktop

| ID | Paso | Motivo (limitación MCP) |
| :--- | :--- | :--- |
| M-1 | Convertir las filas `1.0`, `2.0`, `3.0`, `4.0`, `5.0` en **tareas resumen** (sangría/indentar sobre sus hijos) | MCP no crea resúmenes; sin esto se duplican horas (488 h vs. 272 h) — riesgo R-05 |
| M-2 | Verificar/ajustar el **calendario**: L–V 08:00–17:00 (el XML trae 08–12 / 13–17 y sin festivos) | MCP no expone configuración de calendario |
| M-3 | Verificar **carga de recursos**: R1 = 136 h, R2 = 136 h (el XML registra `Work` = horas completas de la tarea pese a `Units=0.5`; puede mostrar 16 h/32 h en vez de 8 h/16 h) | Evidencia leída del XML; corregir en Desktop si aplica — riesgo R-02 |
| M-4 | **Recalcular** el proyecto (F9) y confirmar fin `09/02/2027`, hitos H1–H5 y ruta crítica resaltada | MCP no calcula fechas |
| M-5 | Revisar visualmente el **Diagrama de Gantt** (paralelismo 3.1∥3.2, hitos +1 día hábil por `FS`, ver F-03) | Solo revisión visual |
| M-6 | Introducir/verificar **costos por tarea** (Bs. 9.550 literales; cierre declarado Bs. 9.500 — F-01) | MCP no tiene parámetro de costo |
| M-7 | **Guardar como** `proyecto\resultados\linea_base\Practica1.pod` (Guardar como…, sin tocar originales) | MCP solo escribe `.xml` |
| M-8 | Establecer la **línea base** (Proyecto → Línea base) una vez verificado todo | Sin herramienta MCP equivalente |

## 5. Evidencias (capturas) — ubicación prevista

Carpeta: `C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\evidencias\` *(a crear; aún vacía — no se inventan capturas)*.

| Captura prevista | Contenido | Responsable |
| :--- | :--- | :--- |
| `01_gantt_linea_base.png` | Gantt completo con fechas 04/01→09/02/2027 y colchón al 12/02 | Responsable A |
| `02_ruta_critica.png` | Ruta crítica resaltada en Desktop | Responsable A |
| `03_recursos_horas.png` | Vista de recursos con R1/R2 = 136 h | Responsable B |
| `04_guardado_pod.png` | Diálogo "Guardar como" → `Practica1.pod` | Responsable B |

> Las capturas son **pendientes de realización manual**; este informe no las incluye ni afirma haberlas generado.

## 6. Estado de la Fase 3

✅ `Practica1.xml` generado y verificado (21 tareas, equivalencia 1:1, FS completos, hitos H1–H5, recursos con unidades 50 %/100 %, calendario L–V).
⏳ Pendiente: pasos manuales M-1…M-8 en ProjectLibre Desktop y capturas de evidencia (Fase 4 los registra como pendientes para el docente).
