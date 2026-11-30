# POL-02 — Respaldo

**Objetivo:** Reducir el riesgo de pérdida definitiva de información operativa y de auditoría ante fallos de hardware, errores humanos o incidentes de seguridad.

**Alcance:** Aplica a las bases de datos `comercial` (esquemas `public`, `auditoria` y `gobierno` en PostgreSQL; colecciones `clientes` y `auditoria.instantaneas_privilegios` en MongoDB) y a las bitácoras exportadas en el ambiente de producción.

**Regla:** La base de datos de producción debe respaldarse diariamente de forma automatizada y almacenarse en una ubicación separada del servidor principal. El DBA debe verificar mensualmente que los respaldos se generaron completos y son legibles. El procedimiento técnico se definirá en la Unidad V.

**Responsable:** Decide: Gerencia Comercial y Dirección de TI (definen frecuencia y criticidad). Ejecuta y verifica: DBA.

**Excepciones:** No se admiten excepciones para el ambiente de producción. Los ambientes de desarrollo y pruebas pueden omitir respaldos diarios si cuentan con scripts de recreación aprobados por el DBA.

**Evidencia:** Hoy no existe evidencia técnica de respaldos ejecutados (el mecanismo y su bitácora de verificación se implementarán y evidenciarán en la Unidad V). Como evidencia previa de conservación de bitácoras existen `evidencias/E5-bitacora-postgresql.sha256` y `evidencias/E6-mongodb/hashes.sha256`.

**Revisión:** Anual, o cada vez que cambie la arquitectura de servidores o el volumen crítico de datos.