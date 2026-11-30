# POL-01 — Acceso

**Objetivo:** Reducir el riesgo de accesos no autorizados, privilegios excesivos o cuentas huérfanas en las bases de datos.

**Alcance:** Aplica a todos los usuarios, aplicaciones y administradores que acceden a la base `comercial` en PostgreSQL 17 y MongoDB 8.0.6 Community, en los ambientes de desarrollo, pruebas y producción.

**Regla:** Todo acceso nuevo o cambio de privilegios en producción requiere una solicitud escrita aprobada por el propietario del dato bajo el principio de mínimo privilegio. El DBA ejecuta el alta o modificación y realiza una revisión mensual de privilegios vigentes contra las solicitudes aprobadas.

**Responsable:** Decide: Propietario del dato (Gerencia Comercial para `clientes`; Auditoría Interna para tablas de auditoría y bitácoras). Ejecuta: DBA.

**Excepciones:** En emergencias operativas que afecten la continuidad del negocio, el DBA puede otorgar un acceso temporal por máximo 24 horas con autorización verbal o por mensaje de la Gerencia Comercial, regularizando el folio al siguiente día hábil.

**Evidencia:** Reporte de privilegios vigentes (`evidencias/E2-privilegios.txt`), líneas `GRANT`/`REVOKE` en la bitácora de PostgreSQL (`evidencias/E5-bitacora-postgresql.log`), instantáneas de privilegios en MongoDB (`auditoria.instantaneas_privilegios`, LAB-02 Actividad 7) y matriz de responsables (`evidencias/02-responsables.md`).

**Revisión:** Semestral, o de forma inmediata tras un incidente de seguridad o cambio organizacional.