# 02_VALIDACION_RF.md — Validación de requerimientos funcionales (RF-01 … RF-07)

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuente: `contexto/RF.md`
Criterios por RF: claridad, actor asignado, testeabilidad (¿se puede verificar?), cobertura del P0 de CONTEXTO, prioridad.

## 1. Evaluación por requerimiento

| ID | Requerimiento | Actor (fuente) | Testeable | Cobertura P0 | Prioridad | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RF-01 | Gestión de usuarios y RBAC (6 roles) | Super Admin (CONTEXTO §4) | Sí — matriz de permisos 6 roles | Sí | Alta | **Válido con observación** (autenticación no especificada → BR-RF-01) |
| RF-02 | Recepción e ingreso de lotes FEFO | Almacenero (RF-02 y CONTEXTO §4) | Sí — registro factura/lote/vencimiento/conteo | Sí | Alta | **Válido** |
| RF-03 | Alertas de vencimiento y stock mínimo | No asignado (implícito sistema) | Parcial — umbrales no definidos (AMB-RF-01) | Sí | Alta | **Válido con observación** |
| RF-04 | Ventas en mostrador y validación de recetas | No asignado en el RF (Regente/Vendedor en CONTEXTO §4) | Parcial — "cuando corresponda" indefinido (AMB-RF-02) | Sí | Alta | **Válido con observación** |
| RF-05 | Solicitud y aprobación de anulaciones | Vendedor solicita; Super Admin aprueba/revierte (explícito) | Sí — flujo `PENDIENTE_APROBACION` | Sí | Alta | **Válido con observación** (semántica "revertir" → AMB-RF-03) |
| RF-06 | Caja y arqueo diario | Cajero (explícito) | Sí — cobro, comprobante, turno, arqueo | Sí | Alta | **Válido** |
| RF-07 | Bitácora inmutable y reportes | Auditor consulta/exporta (explícito) | Parcial — "acciones críticas" sin enumerar (AMB-RF-04) | Sí | Alta | **Válido con observación** |

## 2. Evaluación global

| Criterio | Resultado |
| :--- | :--- |
| Completitud frente al P0 de CONTEXTO | **7/7 dominios cubiertos** (RBAC, FEFO, alertas, recetas, anulaciones, caja, bitácora) |
| Trazabilidad RF ↔ CONTEXTO §4 (roles) | Sin contradicciones; RF-02/05/06/07 nombran actor igual que §4 |
| Trazabilidad RF ↔ plan_inicial.csv | Entregables de 1.1 citan `RF-01..RF-07` ✓; tareas 2.1/3.1/3.2/3.3/4.1/5.2 cubren los 7 RF |
| Testeabilidad | 4 totalmente testeables (RF-01, 02, 05, 06); 3 requieren clarificación (RF-03, 04, 07) |
| Diferenciación de prioridad | Todas en "Alta"; los ítems P1 de CONTEXTO (exportación, respaldos) no tienen RF propio propio — la exportación está en RF-07, los respaldos solo en RNF-04 |
| Exclusividad de actores | Consistente con §4; sin permisos contradictorios entre RF |

## 3. Hallazgos

| ID | Hallazgo | Acción |
| :--- | :--- | :--- |
| V-01 | RF-03, RF-04 y RF-07 no superan totalmente el criterio de testeabilidad sin datos de entrada (umbrales, alcance de recetas, lista de acciones críticas) | Ver 03_AMBIGUEDAD_RF |
| V-02 | Ningún RF cubre autenticación, catálogo maestro, precios ni ciclo de vida de la receta | Ver 05_BRECHAS_RF |
| V-03 | Prioridad única "Alta" en los 7 RF: no jerarquiza dentro de P0 | Informativo |

## 4. Conclusión

**RF-01 … RF-07 válidos:** son claros, trazables al contexto y al plan, y cubren el 100 % del alcance P0 de farmacia de local único. Cuatro requieren precisión adicional (AMB-RF-01…04) y existen brechas de alcance documentadas aparte (BR-RF-01…07). No se modificó `RF.md`.
