# 01_CONTEXTO.md — Auditoría del documento de contexto

Fecha: 2026-12-28 | Fase 0 (Previa) — Auditoría documental | Fuente: `contexto/CONTEXTO.md` (Versión 2.0)
Dominio: farmacia de local único — RBAC 6 roles, FEFO, alertas vencimiento/stock, recetas, `PENDIENTE_APROBACION`, caja/arqueo, bitácora inmutable.

## 1. Estructura evaluada

| Sección | Contenido | Estado |
| :--- | :--- | :--- |
| Encabezado | Versión 2.0, responsables A/B, propósito de validación | OK |
| §1 Problema y objetivo | Centralización FEFO/ventas/anulaciones/alertas/auditoría; criterios de éxito en RF/RNF | OK (ver C-01) |
| §2 Arquitectura y operación | Sucursal única, LAN, BD relacional ACID, Git, respaldos, bitácora, ≤ 2 s mostrador | OK |
| §3 Alcance y prioridades | P0/P1/P2 + planificación (ProjectLibre, calendario, ruta crítica, presupuesto) | OK (ver C-03, C-04) |
| §4 Actores y roles | 6 roles con permisos y prohibiciones detallados | OK |
| §5 Exclusiones | Multisucursal, facturación externa, móvil, portal, ERP, banca | OK |
| §6 Dependencias y aceptación | Validaciones por rol, QA antes de H4, despliegue antes de H5; mandato de auditoría de discrepancias | OK |

## 2. Coherencia interna y de dominio

| Elemento de dominio | ¿Presente en CONTEXTO? | Evidencia |
| :--- | :--- | :--- |
| Farmacia de local único (sin sucursales) | Sí | §1, §2, §5 |
| RBAC 6 roles (Super Admin, Regente, Vendedor, Cajero, Almacenero, Auditor) | Sí | §3 P0, §4 (6 roles detallados) |
| Inventario FEFO | Sí | §1, §2, §3 |
| Alertas de vencimiento y stock mínimo | Sí | §1, §3 P0 |
| Ventas con validación de recetas | Sí | §2, §3 P0 |
| Flujo `PENDIENTE_APROBACION` | Sí | §3 P0, §4 |
| Caja/arqueo independiente | Sí | §2, §3 P0 |
| Bitácora inmutable (usuario, fecha, hora, motivo) | Sí | §2, §3 P0, §4 |

Cobertura P0 ↔ RF-01…RF-07: **7/7** (P0 lista exactamente los siete dominios de los RF). Coherencia de roles §4 ↔ RF-05/RF-06/RF-07: sin contradicciones.

## 3. Hallazgos

| ID | Severidad | Hallazgo | Tratamiento |
| :--- | :--- | :--- | :--- |
| C-01 | Media | §1 cita `RNF-01–RNF-10` con nota de ajuste; `RNF.md` real tiene **6** (RNF-01…RNF-06); el CSV `plan_inicial` sí cita `RNF-01..RNF-06` | Autorizado por la propia CONTEXTO; unificar en revisión futura del docente |
| C-02 | Baja | Encabezado "Versión 2.0" vs §3 P2 "no contempladas en la **versión 1.0**" — numeración de versión contradictoria | Registrar; sin impacto en alcance |
| C-03 | Media | §3 P1 mezcla alcance de **producto** (exportación, respaldos) con actividades de **proyecto** (pruebas QA por rol, capacitación operativa) | Clasificación a corregir por el docente; ver 04_CONFLICTOS (CF-04) |
| C-04 | Alta | §3 declara cierre Bs. 9.500 = 8.550 + 950; la suma literal de `plan_inicial.csv` es **Bs. 9.550** | Conciliación en 09_CONSISTENCIA; no se alteran fuentes |
| C-05 | Baja | §4 "Gestión de usuarios" no especifica mecanismo de autenticación (contraseña, bloqueo, sesión) | Brecha funcional → 05_BRECHAS (BR-RF-01) |
| C-06 | Info | Rutas citadas en TAREA.md (`proyecto/contexto/`, `proyecto/datos/`) difieren de las reales (`contexto/`, `datos/`) | Documentado; estructura de salida creada en `proyecto/resultados/` |

## 4. Conclusión

**Apto con observaciones (C-01…C-06).** El contexto es internamente coherente, cubre el dominio completo de farmacia de local único y es consistente con RF-01…RF-07 en sus siete áreas P0. Requieren atención: la diferencia presupuestaria (C-04 → 09_CONSISTENCIA) y la mezcla de alcance producto/proyecto en P1 (C-03). No se modificó el documento fuente.
