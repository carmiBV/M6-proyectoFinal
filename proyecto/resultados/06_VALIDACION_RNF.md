# 06_VALIDACION_RNF.md — Validación de requerimientos no funcionales (RNF-01 … RNF-06)

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuente: `contexto/RNF.md`
Criterios por RNF: claridad, métrica/verificabilidad, categoría cubierta, trazabilidad a CONTEXTO y al plan.

## 1. Evaluación por requerimiento

| ID | Categoría | Verificabilidad | Estado | Observación |
| :--- | :--- | :--- | :--- | :--- |
| RNF-01 | Integridad transaccional (ACID) | Media — cualitativa; aceptable mediante pruebas de concurrencia FEFO | **Válido con observación** | Ver AMB-RNF-01 ("descuentos FEFO") |
| RNF-02 | Seguridad e inmutabilidad | Media-alta — testeable por matriz de permisos y por intento de escritura/lectura; "bitácora inmutable" requiere definición técnica | **Válido con observación** | Sin definición de qué acciones son "críticas" (AMB-RNF-02) |
| RNF-03 | Rendimiento en LAN | **Alta — métrica explícita ≤ 2 s** en consultas de mostrador | **Válido con observación** | Falta percentil y nivel de concurrencia (AMB-RNF-03) |
| RNF-04 | Respaldos y continuidad | Media — "automáticos diarios" es testeable (existencia del respaldo); falta hora, retención y restauración | **Válido con observación** | Sin RTO/RPO ni prueba de restauración (BR-RNF-01) |
| RNF-05 | Usabilidad por rol | Baja-media — "diferenciadas y adaptadas" no tiene métrica; testeable con checklist de 6 UI/roles | **Válido con observación** | Sin criterio de aceptación (AMB-RNF-04) |
| RNF-06 | Mantenibilidad y documentación | Alta — repo Git/GitHub + especificación OpenAPI: artefactos comprobables | **Válido** | Cobertura de endpoints no especificada (AMB-RNF-06, menor) |

## 2. Evaluación global

| Criterio | Resultado |
| :--- | :--- |
| Cobertura de categorías clásicas | Seguridad (RNF-02), rendimiento (RNF-03), disponibilidad/continuidad (RNF-04), usabilidad (RNF-05), mantenibilidad (RNF-06), integridad (RNF-01) — **6/6 categorías base cubiertas** |
| Trazabilidad RNF ↔ CONTEXTO | RNF-03 = §2 (≤ 2 s); RNF-04 = §2/§6; RNF-01 = §2 (ACID); RNF-06 = §2 (Git/OpenAPI) — sin contradicciones |
| Trazabilidad RNF ↔ plan | Entregable 1.1 cita `RNF-01..RNF-06` ✓; tareas 2.1 (ACID/bitácora), 4.1 (QA), 5.1 (respaldos), 5.2 (capacitación) soportan los RNF |
| Métricas explícitas | **1 de 6** con umbral numérico (RNF-03 ≤ 2 s); el resto cualitativos |
| Ausencias de categoría | Sin RNF de sesión/cifrado, compatibilidad de navegadores, accesibilidad, monitorización ni restauración de respaldos → 08_BRECHAS_RNF |
| Rango de IDs | **RNF-01…RNF-06** confirmado (CONTEXTO cita hasta RNF-10: conflicto CF-01) |

## 3. Hallazgos

| ID | Hallazgo | Acción |
| :--- | :--- | :--- |
| V-RNF-01 | Solo RNF-03 tiene métrica numérica verificable sin interpretación | Clarificar métricas de RNF-04/05 (AMB-RNF) |
| V-RNF-02 | RNF-01 y RNF-02 dependen de definiciones de implementación (inmutabilidad, concurrencia) aún no fijadas | Definir criterios de prueba antes de H4 (tarea 4.1) |
| V-RNF-03 | Sin RNF de restauración/continuidad verificable ni de sesión/cifrado | Ver 08_BRECHAS_RNF |

## 4. Conclusión

**RNF-01 … RNF-06 válidos:** completos, trazables al contexto y al plan, y sin contradicciones entre sí. Cuatro requieren precisión de métricas/criterios (AMB-RNF-01…04) y existen seis brechas de categoría (08_BRECHAS_RNF). No se modificó `RNF.md`.
