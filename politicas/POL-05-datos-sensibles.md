# POL-05 — Uso de datos sensibles

**Objetivo:** Proteger los datos personales de clientes (nombre, correo, teléfono, RFC y edad) contra accesos indebidos, divulgación en texto plano o uso fuera de la finalidad autorizada.

**Alcance:** Aplica a `public.clientes`, `auditoria.cambios_clientes`, `comercial.clientes` (MongoDB), `system.profile`, vistas enmascaradas y bitácoras en todos los ambientes.

**Regla:** El acceso a datos personales en texto plano solo se autoriza para roles con finalidad de negocio justificada; los roles de soporte deben utilizar vistas enmascaradas y está prohibido copiar datos personales reales a desarrollo o pruebas sin anonimización. Toda modificación sobre `clientes` en PostgreSQL debe quedar auditada en `auditoria.cambios_clientes` (conservada al menos 12 meses conforme a POL-03) y las bitácoras exportadas deben revisarse para redactar secretos antes de compartirse.

**Responsable:** Decide: Propietario del dato (Gerencia Comercial) y Oficial de Seguridad / Auditoría Interna. Ejecuta: DBA.

**Excepciones:** El acceso temporal a datos sin enmascarar para resolver una incidencia crítica requiere autorización escrita de la Gerencia Comercial y registro de la sesión.

**Evidencia:** Diccionario de datos con clasificación (`evidencias/03-diccionario.md` y `evidencias/diccionario-clientes.csv`), disparador activo (`evidencias/E3-disparadores.txt`), muestra de auditoría sin valores completos (`evidencias/E4-muestra-auditoria.txt`) y bitácora sanitizada (`evidencias/E5-bitacora-postgresql.log`).

**Revisión:** Semestral, o ante cambios en la clasificación de datos o normativa aplicable.