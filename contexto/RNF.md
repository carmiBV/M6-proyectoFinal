# Requerimientos No Funcionales (RNF) — Sistema de Gestión Web y Control de Inventario para Farmacia de Local Único

| ID | Categoría | Descripción y métrica |
| :--- | :--- | :--- |
| RNF-01 | Integridad transaccional | El motor de base de datos relacional debe garantizar propiedades ACID para consistencia en descuentos FEFO y concurrencia en mostrador. |
| RNF-02 | Seguridad e inmutabilidad | Acceso estrictamente de solo lectura para Auditor/Contador; ninguna modificación directa de BD ni reversión por Regente, Vendedor, Cajero o Almacenero. Bitácora inmutable de acciones críticas. |
| RNF-03 | Rendimiento en red LAN | Operación en equipo local dedicado sobre red LAN interna con baja latencia (respuesta objetivo ≤ 2 s en consultas de mostrador). |
| RNF-04 | Respaldos y continuidad | Respaldos automáticos diarios de la base de datos para garantizar continuidad operativa. |
| RNF-05 | Usabilidad por rol | Interfaces (UI/wireframes) diferenciadas y adaptadas a las funciones específicas de cada uno de los 6 roles. |
| RNF-06 | Mantenibilidad y documentación | Código versionado en Git/GitHub y contratos de API documentados en OpenAPI. |