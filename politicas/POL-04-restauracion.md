# POL-04 — Restauración

**Objetivo:** Evitar sobrescrituras accidentales, pérdida de transacciones recientes o restauración de datos corruptos sin validación en el ambiente de producción.

**Alcance:** Aplica a cualquier recuperación total o parcial de la base `comercial` en PostgreSQL y MongoDB en producción y pruebas.

**Regla:** Ninguna restauración en producción puede ejecutarse sin autorización previa por escrito del propietario del dato y de la Dirección de TI, y toda restauración debe probarse primero en un ambiente aislado de pruebas cuando el incidente lo permita. El DBA debe ejecutar pruebas periódicas de restauración cada trimestre para comprobar que los respaldos sirven. El procedimiento técnico se definirá en la Unidad V.

**Responsable:** Decide: Propietario del dato (Gerencia Comercial) y Dirección de TI. Ejecuta: DBA.

**Excepciones:** En caso de caída total del servicio de producción, el DBA puede iniciar la restauración de emergencia con autorización inmediata de la Dirección de TI, documentando el incidente y la validación posterior del propietario.

**Evidencia:** Hoy no existe evidencia de pruebas o ejecuciones de restauración (se generarán actas y bitácoras de restauración en la Unidad V). Cualquier restauración en producción quedará registrada además en `gobierno.solicitudes_cambio` (Actividad 7).

**Revisión:** Anual, o después de cada incidente real que requiera restauración.