# Sistema de Gestión Web y Control de Inventario para Farmacia de Local Único

Repositorio de planificación, gobernanza, auditoría documental y línea base del proyecto académico **Sistema de Gestión Web y Control de Inventario para Farmacia de Local Único**.

> **Naturaleza del entregable:** Este repositorio contiene exclusivamente artefactos de planificación, trazabilidad, validación y anexos técnicos (APA 7, tercera persona). **No incluye código fuente productivo, implementación de base de datos ni despliegue en producción.**

## Integrantes del equipo
- **Responsable A:** Barrientos Via Carminia Marcela
- **Responsable B:** Cruz Colque Florencio

## Resumen ejecutivo del proyecto
- **Dominio:** Farmacia de local único (sin sucursales), control de acceso RBAC de 6 roles, inventario bajo criterio FEFO, alertas de vencimiento y stock mínimo, ventas con validación de recetas médicas, flujo de reversión `PENDIENTE_APROBACION`, cajas/arqueos independientes y bitácora inmutable.
- **Horizonte de planificación:** 6 semanas (30 días hábiles macro); ruta crítica de **27 días hábiles** del **4 de enero al 9 de febrero de 2027**, con colchón hasta el **12 de febrero de 2027** (calendario lunes a viernes, 08:00–17:00).
- **Esfuerzo reconciliado:** 136 horas por recurso (`R1` y `R2`), contrastadas en ProjectLibre Desktop.
- **Marco presupuestario:** Cierre proyectado de **Bs. 9.500,00** (Bs. 8.550,00 directos + Bs. 950,00 de contingencia), con observación de conciliación documentada frente a la suma literal EDT/CSV (**Bs. 9.550,00**).
- **Evolución prospectiva (Fase 2.0):** Propuestas conceptuales de Modelo Entidad-Relación (MER, exportado desde `dbdiagram.io`) y contratos OpenAPI resumidos en los anexos.

## Estructura del repositorio

```text
.
├── AGENTS.md                                      # Directrices, restricciones y criterios de actuación
├── TAREA.md                                       # Especificación de fases, autorizaciones y trazabilidad
├── .gitignore                                     # Exclusiones de archivos temporales y cachés
├── .opencode/
│   └── skills/
│       └── planificacion-farmacia/
│           └── SKILL.md                           # Reglas especializadas del dominio
├── proyecto/
│   ├── contexto/
│   │   ├── CONTEXTO.md                            # Contexto operativo y alcance
│   │   ├── RF.md                                  # Requerimientos funcionales (RF-01 a RF-07)
│   │   └── RNF.md                                 # Requerimientos no funcionales (RNF-01 a RNF-06)
│   ├── datos/
│   │   ├── plan_inicial.csv                       # Fuente de verdad: EDT, duraciones, precedencias y costos
│   │   └── recursos.csv                           # Fuente de verdad: recursos, calendario y dedicación
│   └── resultados/
│       ├── 01_CONTEXTO.md ... 09_CONSISTENCIA.md  # Auditoría documental y de requisitos (*_REV01/REV02 si aplica)
│       ├── linea_base/
│       │   ├── Practica1.pod                      # Línea base nativa (no sobrescribir)
│       │   └── Practica1.xml                      # Intercambio XML (UTF-8) para ProjectLibre
│       └── reportes/
│           ├── 01_validacion.md                   # Hallazgos, conciliación y matriz de riesgos (R-01 a R-06)
│           ├── 02_plan_projectlibre.md            # Ruta crítica, holguras y pasos manuales (por confirmar)
│           └── 03_resumen_cierre.md               # Estado final y observaciones pendientes (por confirmar)
└── evidencias/                                    # Capturas PNG (Gantt, carga por recurso, CSV y MER Fase 2.0)
