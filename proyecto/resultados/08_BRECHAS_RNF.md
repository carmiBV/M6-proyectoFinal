# 08_BRECHAS_RNF.md — Brechas no funcionales (RNF-01 … RNF-06 vs buenas prácticas del dominio)

Fecha: 2026-12-28 | Fase 0 (Previa) | Fuentes: `RNF.md`, `CONTEXTO.md`, dominio farmacia local (LAN, equipo dedicado)
Definición: categoría no funcional razonable para el sistema descrito **sin RNF que la cubra** y no excluida en CONTEXTO §5.

| ID | Brecha | Por qué aplica aquí | ¿Excluida en §5? | Prioridad sugerida | Vinculación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BR-RNF-01 | **Restauración y verificación de respaldos** (RTO/RPO, prueba periódica de restore) | RNF-04 solo exige *crear* respaldos diarios; sin restore probado la continuidad no está demostrada | No | Alta | BR-RF-08, tarea 5.1 |
| BR-RNF-02 | **Seguridad de sesión y cifrado**: timeout de sesión, bloqueo, HTTPS/cifrado en tránsito y en reposo de datos sensibles (contraseñas, recetas) | Sistema de salud con datos de recetas y ventas; LAN "de baja latencia" no elimina el riesgo interno | No | Alta | BR-RF-01 |
| BR-RNF-03 | **Compatibilidad de navegadores/dispositivos** (versión mínima, resolución) | Es "sistema web" en equipo local; sin esto, la prueba en el hardware real puede fallar | No | Media | Prueba 4.1 |
| BR-RNF-04 | **Monitorización y logs técnicos** (errores de aplicación, salud del servicio) distintos de la bitácora de negocio (RNF-02) | Bitácora = acciones de negocio; sin logs técnicos no hay diagnóstico de fallas ni de respaldos | No | Media | Tarea 5.1 |
| BR-RNF-05 | **Concurrencia/usuarios simultáneos**: RNF-03 da latencia pero no define cuántos cajeros/consultas simultáneas debe soportar | Múltiples roles en el mismo mostrador (Vendedor + Cajero + Regente) | No | Media | AMB-RNF-03 |
| BR-RNF-06 | **Accesibilidad básica** (contraste, navegación por teclado, etiquetas de campo) | Interfaces por rol para uso diario de personal no técnico; exigible como calidad de usabilidad junto a RNF-05 | No | Baja | RNF-05 |

## Nota de alcance

- **No es brecha:** escalabilidad multi-sucursal (excluida §5), integración ERP/facturación (excluida), apps móviles (excluida), portabilidad a otros SO (despliegue fijo en equipo local, §2).
- RNF-06 (Git/OpenAPI) no cubre **migraciones de esquema de BD**; se considera sub-brevecha de mantenibilidad → puede tratarse en la Práctica 2 sin crear un RNF nuevo.
- Prioridad Alta: BR-RNF-01 y BR-RNF-02. Ninguna brecha altera fuentes ni el plan; se elevan a decisión del docente.
