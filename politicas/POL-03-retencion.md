# POL-03 — Retención

**Objetivo:** Garantizar que la evidencia de auditoría esté disponible durante el tiempo necesario para investigaciones y revisiones, sin retener indefinidamente datos personales fuera de su finalidad.

**Alcance:** Aplica a los datos operativos de `clientes`, la tabla `auditoria.cambios_clientes`, el registro `gobierno.solicitudes_cambio`, las bitácoras de PostgreSQL y `mongod`, `system.profile` y las instantáneas de privilegios de MongoDB en producción.

**Regla:** Las bitácoras de accesos se conservan 90 días en línea y 12 meses en archivo histórico; las de cambios de privilegios, estructura e instantáneas se conservan 24 meses; `auditoria.cambios_clientes` se conserva 12 meses en línea (plazo histórico a confirmar con el área jurídica para conciliar auditoría con supresión de datos personales). Al vencer el plazo, la información debe eliminarse de forma segura o anonimizarse con acta documentada.

**Responsable:** Decide: Propietario del dato y Auditoría Interna (con validación del área jurídica para plazos normativos). Ejecuta: DBA.

**Excepciones:** Si existe una investigación activa, litigio o auditoría abierta, Auditoría Interna o el área jurídica pueden emitir una orden de retención legal (*legal hold*) que suspenda temporalmente la depuración.

**Evidencia:** Matriz de conservación aprobada (`evidencias/05-conservacion.md`), bitácoras exportadas con firma de integridad (`evidencias/E5-bitacora-postgresql.sha256` y `evidencias/E6-mongodb/hashes.sha256`). Hoy no existe evidencia de actas de depuración al vencimiento.

**Revisión:** Anual, junto con el área jurídica y Auditoría Interna.