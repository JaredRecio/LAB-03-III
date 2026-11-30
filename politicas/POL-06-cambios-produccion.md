# POL-06 — Cambios en producción

**Objetivo:** Prevenir interrupciones del servicio, alteraciones no autorizadas de esquema o desactivación indebida de controles de auditoría en el ambiente de producción.

**Alcance:** Aplica a todo cambio de estructura (DDL), cambio de privilegios (`GRANT`/`REVOKE`), modificación de disparadores o ajuste de parámetros del motor en el ambiente de **producción** (distinguido de los ambientes de **desarrollo** y **pruebas** definidos en la Unidad I) de PostgreSQL y MongoDB.

**Regla:** Antes de aplicar un cambio en producción, debe existir una solicitud aprobada con folio, ventana autorizada y validación previa en pruebas; durante la ventana, el DBA ejecuta únicamente el cambio aprobado con la bitácora activa; después del cambio, una persona distinta al ejecutor concilia mensualmente la bitácora contra el registro de solicitudes aprobadas.

**Responsable:** Decide: Comité de cambios (con visto bueno del propietario del dato). Ejecuta: DBA. Concilia: Auditoría Interna o un segundo DBA independiente.

**Excepciones:** Cambios de emergencia para contener un incidente crítico de seguridad o disponibilidad pueden ejecutarse con aprobación de la Dirección de TI y registrarse retroactivamente en `gobierno.solicitudes_cambio` en un plazo máximo de 24 horas.

**Evidencia:** Registro de solicitudes aprobadas (`gobierno.solicitudes_cambio`, `sql/04-registro-cambios.sql`), tabla de conciliación (`evidencias/06-conciliacion.md`) y bitácora de PostgreSQL (`evidencias/E5-bitacora-postgresql.log`).

**Revisión:** Anual, o tras detectar hallazgos críticos en una conciliación.