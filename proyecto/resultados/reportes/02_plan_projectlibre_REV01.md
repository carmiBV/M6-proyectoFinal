# 02_plan_projectlibre_REV01.md — Re-verificación de la línea base en ProjectLibre/MCP (Fase 3, REV01)

Fecha: 2026-12-28 | Versión base: `proyecto/resultados/reportes/02_plan_projectlibre.md` (**sin sobrescribir**)
Alcance de esta revisión: **solo re-verificación, sin cambios estructurales** (autorización explícita del usuario: "Modificar el XML existente → Solo re-verificar, sin cambios"). El archivo `Practica1.xml` **no fue alterado**.

## 1. Archivo verificado

`C:\Users\Luis Alberto\Documents\CMBV\MAESTRÍA\6 modulo\practica-1\proyecto\resultados\linea_base\Practica1.xml` (50.326 bytes, UTF-8; generado en la sesión previa con autorización; `.pod` original inexistente — F-07).

## 2. Re-verificación vía MCP (salidas reales de esta sesión)

| Herramienta | Resultado observado | Estado vs. base |
| :--- | :--- | :--- |
| `projectlibre_summarize_project` | `start = 2027-01-04T08:00`, `task_count = 21`, `resource_count = 2`, `milestones = [H1, H2, H3, H4, H5]`, `percent_complete = 0.0`, `finish = null` | ✅ idéntico a la emisión base |
| `projectlibre_list_tasks`* | 21 tareas ids `1…21`; predecesoras `FS` completas (incl. `12 ← 10,11`); hitos con `duration 0.0d` | ✅ sin cambios |
| `projectlibre_list_resources` | **R2**: 7 asignaciones (tareas 2, 3, 7, 11, **12**, 15, 20); **R1**: 6 asignaciones (2, 6, 10, **12**, 16, 19); `units = 50.0` en tareas 2 y 12 para ambos; `units = 100.0` en el resto | ✅ unidades 50 %/50 % en 1.1 y 3.3 intactas |
| `projectlibre_critical_path` | `free_slack = 0.0d` en las 11 actividades hoja; `critical_task_ids = []`; fechas `null` | ✅ mismo comportamiento documentado (MCP no calendariza; ver §4) |

\* La lectura completa de tareas se hizo en la sesión previa; en esta revisión se confirmaron estructura, hitos y recursos con las tres herramientas anteriores.

## 3. Equivalencia de IDs (se mantiene)

CSV `id` ↔ ProjectLibre `id` = **1:1** (1…21, mismo orden de creación). `RES` sin equivalencia (F-05). Tabla detallada: `02_plan_projectlibre.md` §2 (base, sin cambios).

## 4. Limitaciones MCP confirmadas nuevamente (pasos manuales en Desktop)

1. **No calendariza:** tareas sin `<Start>/<Finish>` en el XML → el fin `09/02/2027` debe verificarse al abrir/recalcular en Desktop (la ruta crítica de 27 días hábiles está recalculada de forma independiente en `01_validacion_REV01.md` §1).
2. **No soporta tareas resumen** → paso M-1 (convertir 1.0–5.0 en resúmenes; evitar duplicación 488 h vs 272 h — F-04/R-05).
3. **`work` refleja horas completas de la tarea pese a `Units=0.5`** (1.1 = 16 h, 3.3 = 32 h por recurso) → verificar carga real en Desktop: objetivo **R1 = 136 h, R2 = 136 h** (F-02/R-02).
4. **Sin parámetro de costos** → cargar Bs. 9.550 literales / cierre 9.500 según dictamen (F-01, paso M-6).
5. **No escribe `.pod`** → Guardar como `linea_base\Practica1.pod` (M-7) y fijar línea base (M-8).
6. Calendario en el XML: L–V con tramos 08:00–12:00 / 13:00–17:00 y sin festivos — ajustar/verificar 08:00–17:00 continuo si el docente lo exige (M-2).

## 5. Evidencias

Pendientes en `proyecto\evidencias\` (carpeta aún inexistente): `01_gantt_linea_base.png`, `02_ruta_critica.png`, `03_recursos_horas.png`, `04_guardado_pod.png` — **no se generan capturas desde MCP** (honestidad de datos).

## 6. Estado de la Fase 3 (REV01)

✅ XML re-verificado: **estructura, hitos, precedencias y recursos 50 %/50 % sin cambios ni corrupción**. ⏳ Pendientes M-1…M-8 en ProjectLibre Desktop. No se sobrescribió ningún archivo (ni XML, ni la base `02_plan_projectlibre.md`).
