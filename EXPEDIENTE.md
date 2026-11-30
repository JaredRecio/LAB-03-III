# Expediente de auditoría interna — Base comercial

**Materia:** Gestión de Seguridad y Desempeño de Bases de Datos — Unidad III  
**Responsable del expediente:** Jesus Jared Recio Ozua — Grupo 4-3  
**Organización (escenario):** Comercializadora Norte S.A. de C.V.  

---

## 1. Alcance

* **Sistemas revisados:**
  * **PostgreSQL 17** (instalación local en Windows, `localhost:5432`), base de datos `comercial` (esquemas `public`, `auditoria`, `dba` y `gobierno`).
  * **MongoDB 8.0.6 Community** (instalación local en Windows, `127.0.0.1:27017`), base de datos `comercial` (colecciones `clientes`, `system.profile`) y base `auditoria` (`instantaneas_privilegios`).
* **Periodo revisado:** Octubre – noviembre de 2026 (evidencias integradas de los laboratorios LAB-01, LAB-02 y LAB-03).
* **Responsable de la integración:** DBA / Custodio de datos (Jesus Jared Recio Ozua).

---

## 2. Configuración de auditoría (A3)

Se configuraron y verificaron los siguientes mecanismos de trazabilidad:

* **PostgreSQL 17 (LAB-01):**
  * Registro de eventos del colector activo (`logging_collector = on`), registro de conexiones y desconexiones (`log_connections = on`, `log_disconnections = on`), registro de sentencias DDL y DML (`log_statement = 'mod'`), prefijo con marca de tiempo, usuario y aplicación (`log_line_prefix`), y registro de errores (`log_min_error_statement`). **Evidencia:** `evidencias/E1-configuracion-registro.txt`.
  * Auditoría a nivel de dato mediante el disparador `trg_auditoria_clientes` habilitado (`tgenabled = 'O'`) sobre `public.clientes`, que inserta valores anteriores y posteriores en `auditoria.cambios_clientes`. **Evidencia:** `evidencias/E3-disparadores.txt` y muestra de metadatos en `evidencias/E4-muestra-auditoria.txt`.
  * Bitácora exportada y sanitizada (`<REDACTED>` en contraseñas) con verificación de integridad SHA-256. **Evidencia:** `evidencias/E5-bitacora-postgresql.log` y `evidencias/E5-bitacora-postgresql.sha256`.
* **MongoDB 8.0.6 Community (LAB-02):**
  * Bitácora persistente del servidor `mongod` (`systemLog.path` con `logAppend: true`), perfilador de base de datos (`system.profile`) en colección limitada de 1 MB y cortes de privilegios en `auditoria.instantaneas_privilegios`. **Evidencia:** carpeta `evidencias/E6-mongodb/` (`bitacora-mongod.log`, `system-profile.json`, `hashes.sha256` y `09-comparacion.md`).

---

## 3. Bitácora interpretada (A3, A5)

A continuación se interpretan cuatro eventos relevantes extraídos de los registros técnicos:

### Evento 1 — Modificación del RFC de María García (incidente principal de la unidad)
* **Quién:** Usuario de aplicación `app_ventas` (sesión de aplicación comercial).
* **Cuándo:** Periodo operativo registrado en LAB-01 (Parte B) y reflejado en los metadatos de `evidencias/E4-muestra-auditoria.txt`.
* **Desde dónde:** Conexión local de la aplicación hacia la base `comercial` (PostgreSQL).
* **Qué ocurrió:** Se ejecutó una sentencia `UPDATE` sobre el registro de la cliente María García en `public.clientes`, modificando el valor de la columna `rfc`.
* **Tipo de evento:** Modificación de dato personal sensible (DML — `UPDATE`).
* **Qué prueba:** Demuestra que el disparador `trg_auditoria_clientes` (`evidencias/E3-disparadores.txt`) funciona correctamente al capturar en `auditoria.cambios_clientes` quién realizó el cambio, cuándo ocurrió y los valores antes y después, permitiendo reconstruir el RFC original sin depender únicamente del archivo de bitácora del servidor.

### Evento 2 — Desactivación temporal del disparador de auditoría
* **Quién:** Primero `app_ventas` (fallido) y posteriormente el superusuario `postgres` (exitoso).
* **Cuándo:** Sesión de pruebas de manipulación en LAB-01 (Actividad 14), conciliado en `evidencias/06-conciliacion.md`.
* **Desde dónde:** Cliente `psql` local en el servidor de base de datos.
* **Qué ocurrió:** `app_ventas` intentó ejecutar `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` y fue rechazado por privilegios insuficientes; posteriormente `postgres` ejecutó la desactivación y luego volvió a habilitar el disparador (`ENABLE TRIGGER`).
* **Tipo de evento:** Cambio estructural / Evasión de control de auditoría (DDL — `ALTER TABLE`).
* **Qué prueba:** Prueba dos hechos clave: (1) el principio de mínimo privilegio (`evidencias/E2-privilegios.txt`) impide que la aplicación desactive su propia auditoría; (2) el superusuario `postgres` sí puede desactivar la auditoría de tabla, aunque la bitácora del servidor (`evidencias/E5-bitacora-postgresql.log`) deja rastro del evento si `log_statement` está en `ddl` o `mod`.

### Evento 3 — Alta autorizada de la columna `canal_alta` en producción
* **Quién:** Usuario administrador `postgres`.
* **Cuándo:** Sesión de LAB-03 (Actividad 7), dentro de la ventana autorizada en `gobierno.solicitudes_cambio`.
* **Desde dónde:** Terminal local (`psql`) hacia `comercial`.
* **Qué ocurrió:** Se ejecutó `ALTER TABLE clientes ADD COLUMN IF NOT EXISTS canal_alta VARCHAR(20)` y se documentó con `COMMENT ON COLUMN`, amparado por el folio `CAM-2026-014` aprobado por el Comité de cambios.
* **Tipo de evento:** Cambio estructural autorizado en producción (DDL — `ALTER TABLE`).
* **Qué prueba:** Demuestra la operación del control `POL-06`: el cambio existe en la bitácora (`evidencias/E5-bitacora-postgresql.log`), cuenta con folio aprobado en `sql/04-registro-cambios.sql` y concilia sin hallazgos en `evidencias/06-conciliacion.md`.

### Evento 4 — Exposición de contraseña en texto plano en `CREATE ROLE`
* **Quién:** Usuario administrador `postgres`.
* **Cuándo:** Sesión de LAB-01 (Actividad 6), registrado en `evidencias/06-conciliacion.md`.
* **Desde dónde:** Terminal local (`psql`).
* **Qué ocurrió:** Al ejecutar `CREATE ROLE rol_temporal LOGIN PASSWORD '...'` con `log_statement = 'mod'`, PostgreSQL escribió la contraseña literal en la bitácora.
* **Tipo de evento:** Administración de roles y seguridad (DDL — `CREATE ROLE`).
* **Qué prueba:** Demuestra el riesgo de divulgar credenciales a través de las bitácoras y justifica el acceso restringido a `dba.bitacora` (`evidencias/02-responsables.md`) así como la sanitización aplicada (`<REDACTED>`) antes de exportar `evidencias/E5-bitacora-postgresql.log`.

---

## 4. Elementos de gobierno (A1, A2)

* **Responsables (Propietario, Custodio y Usuarios):** Definidos en `evidencias/02-responsables.md`. La **Gerencia Comercial** es propietaria de `clientes` (PostgreSQL y MongoDB); **Auditoría Interna / Seguridad** es propietaria de `auditoria.cambios_clientes`, las bitácoras y `system.profile`; el **DBA** actúa exclusivamente como custodio.
* **Catálogo mínimo de datos:** Cinco conjuntos de datos inventariados (`CAT-01` a `CAT-05`) entre PostgreSQL 17 y MongoDB 8.0.6 Community, con ubicación, propietario, clasificación y conservación en `evidencias/04-catalogo.md` y consulta técnica en `sql/03-inventario-tablas.sql`.
* **Diccionario de datos operativo:** Documentado dentro del propio motor mediante sentencias `COMMENT` (`sql/02-comentarios-diccionario.sql`), exportado en `evidencias/diccionario-clientes.csv` y complementado con clasificación, finalidad, controles y reglas de calidad en `evidencias/03-diccionario.md`.

---

## 5. Conservación (A3)

El criterio de conservación para los siete tipos de registro (accesos PostgreSQL, cambios de privilegios/estructura, modificaciones de datos, `auditoria.cambios_clientes`, bitácora de `mongod`, `system.profile` e instantáneas de privilegios de MongoDB) se detalla en `evidencias/05-conservacion.md`. Incluye plazos diferenciados (90 días en línea hasta 24 meses para privilegios/estructura), verificación de integridad con SHA-256 y escalamiento al área jurídica para resolver el conflicto entre retención de auditoría y supresión de datos personales.

---

## 6. Políticas (A4)

Las seis políticas prácticas de datos se encuentran redactadas como reglas verificables en la carpeta `politicas/`:

| ID | Política | Archivo | Evidencia vinculada |
|---|---|---|---|
| POL-01 | Acceso | `politicas/POL-01-acceso.md` | `evidencias/E2-privilegios.txt`, `evidencias/E5-bitacora-postgresql.log`, `evidencias/02-responsables.md` |
| POL-02 | Respaldo | `politicas/POL-02-respaldo.md` | Procedimiento y evidencia de respaldos pendientes para Unidad V; hashes de bitácoras en `E5` y `E6` |
| POL-03 | Retención | `politicas/POL-03-retencion.md` | `evidencias/05-conservacion.md`, `evidencias/E5-bitacora-postgresql.sha256`, `evidencias/E6-mongodb/hashes.sha256` |
| POL-04 | Restauración | `politicas/POL-04-restauracion.md` | Procedimiento y evidencia de pruebas de restauración pendientes para Unidad V |
| POL-05 | Uso de datos sensibles | `politicas/POL-05-datos-sensibles.md` | `evidencias/03-diccionario.md`, `evidencias/E3-disparadores.txt`, `evidencias/E4-muestra-auditoria.txt`, `evidencias/E5-bitacora-postgresql.log` |
| POL-06 | Cambios en producción | `politicas/POL-06-cambios-produccion.md` | `sql/04-registro-cambios.sql`, `evidencias/06-conciliacion.md`, `evidencias/E5-bitacora-postgresql.log` |

---

## 7. Conciliación de cambios (A5)

Se implementó el registro `gobierno.solicitudes_cambio` (`sql/04-registro-cambios.sql`) y se concilió contra las sentencias DDL y de privilegios registradas en `dba.bitacora` (`evidencias/06-conciliacion.md`). El cambio `CAM-2026-014` concilió correctamente dentro de su ventana autorizada; los cambios previos del LAB-01 y la desactivación del disparador carecen de folio y se reportan en la sección de hallazgos.

---

## 8. Hallazgos

| ID | Hallazgo | Fuente | Severidad | Impacto | Recomendación | Decisión requerida de |
|---|---|---|---|---|---|---|
| H-01 | Desactivación temporal del disparador `trg_auditoria_clientes` sin folio por `postgres` | `evidencias/06-conciliacion.md`, LAB-01 Act. 14 | **Alta** | Permite modificar datos sensibles en `clientes` sin dejar rastro en `auditoria.cambios_clientes` | Exigir folio de `POL-06` para cualquier DDL sobre triggers y enviar bitácoras en tiempo real a un servidor externo independiente | Auditoría Interna y Dirección de TI |
| H-02 | Exposición de contraseña en texto plano (`CREATE ROLE`) en bitácora de PostgreSQL | `evidencias/06-conciliacion.md`, `E5` | **Alta** | Posible compromiso de credenciales si personal no autorizado accede a los logs | Evitar contraseñas en texto plano en sentencias SQL (usar comandos seguros/hashes) y mantener sanitización y acceso restringido a logs | Seguridad de la Información y DBA |
| H-03 | Registros con errores de calidad en `clientes` (RFC incompleto, correo inválido, edad `-3`, nulos) | `evidencias/01-calidad.md` | **Media** | Errores de facturación, imposibilidad de contactar clientes y analítica distorsionada | Corregir registros previa validación con el cliente y aprobar restricciones `CHECK`, `NOT NULL` y `UNIQUE` sobre `lower(correo)` | Gerencia Comercial y Comité de cambios |
| H-04 | Hueco de evidencia durante el periodo inicial con `log_statement = 'none'` | `evidencias/06-conciliacion.md`, LAB-01 | **Media** | Imposibilidad de verificar la creación de `dba.bitacora` y cambios previos a activar el registro | Mantener `log_statement = 'mod'` de forma permanente desde el aprovisionamiento del servidor | Dirección de TI y Auditoría Interna |
| H-05 | Ausencia de auditoría nativa en MongoDB Community y volatilidad de `system.profile` | `evidencias/E6-mongodb/09-comparacion.md`, `05-conservacion.md` | **Media** | Pérdida de trazabilidad si se llena el buffer de 1 MB o se reinicia el servicio; sin auditoría nativa de lecturas ni roles | Automatizar exportación diaria de `system.profile` y cortes de `instantaneas_privilegios`, o evaluar migración a MongoDB Enterprise / Percona | Dirección de TI y Seguridad de la Información |
| H-06 | Procedimientos técnicos de respaldo y pruebas de restauración aún no implementados | `politicas/POL-02-respaldo.md`, `POL-04-restauracion.md` | **Baja** *(en transición académica)* | Riesgo de pérdida de disponibilidad ante fallo hasta completar la implementación en Unidad V | Diseñar, automatizar y probar respaldos y restauraciones en la Unidad V | Dirección de TI y Gerencia Comercial |

---

## 9. Limitaciones conocidas y riesgos aceptados (A6)

Se distinguen los controles **verificados en laboratorio** frente a las capacidades **documentadas pero no practicadas**:

* **Verificado — Superusuario puede desactivar la auditoría:** En PostgreSQL, `postgres` puede deshabilitar `trg_auditoria_clientes` o cambiar `log_statement`. *Riesgo a aceptar formalmente por:* **Dirección de TI y Auditoría Interna** (mitigable con envío remoto de logs a SIEM y separación de funciones).
* **Verificado — Lecturas (`SELECT`) no auditadas en PostgreSQL:** Con `log_statement = 'mod'` no se registran consultas de lectura sobre datos personales. *Documentado pero no practicado:* la extensión **`pgaudit`** permitiría auditar lecturas granulares. *Riesgo a aceptar formalmente por:* **Oficial de Seguridad / Gerencia Comercial**.
* **Verificado — MongoDB Community sin auditoría nativa:** Se verificó que `system.profile` es volátil (1 MB) y no sustituye un log de auditoría; los cambios de privilegios solo se detectan comparando instantáneas. *Documentado pero no practicado:* la auditoría nativa de **MongoDB Enterprise** (`auditLog`). *Riesgo a aceptar formalmente por:* **Dirección de TI y Seguridad de la Información**.
* **Verificado — Conflicto entre retención de auditoría y eliminación de datos personales:** Conservar `auditoria.cambios_clientes` retiene datos personales aunque el cliente sea dado de baja. *Riesgo y plazo definitivo a confirmar y aceptar por:* **Área Jurídica y Auditoría Interna**.

---

## 10. Índice de evidencias

| Archivo | Descripción | Hash SHA-256 (cuando aplica) |
|---|---|---|
| `sql/01-verificaciones-calidad.sql` | Consultas SQL de verificación de calidad de datos (Act. 1) | N/A |
| `sql/02-comentarios-diccionario.sql` | Sentencias `COMMENT` y consulta de diccionario en PostgreSQL (Act. 3) | N/A |
| `sql/03-inventario-tablas.sql` | Consulta de inventario técnico de tablas en PostgreSQL (Act. 4) | N/A |
| `sql/04-registro-cambios.sql` | Creación de `gobierno.solicitudes_cambio`, cambio `CAM-2026-014` y consulta de conciliación (Act. 7) | N/A |
| `evidencias/01-calidad.md` | Hallazgos de calidad de datos y escalamiento (Act. 1) | N/A |
| `evidencias/02-responsables.md` | Matriz ampliada de propietarios, custodios y usuarios (Act. 2) | N/A |
| `evidencias/diccionario-clientes.csv` | Diccionario estructural exportado desde PostgreSQL (Act. 3) | N/A |
| `evidencias/03-diccionario.md` | Diccionario extendido con clasificación y controles (Act. 3) | N/A |
| `evidencias/04-catalogo.md` | Catálogo mínimo de datos PostgreSQL + MongoDB (Act. 4) | N/A |
| `evidencias/05-conservacion.md` | Matriz de criterios de conservación de bitácoras (Act. 5) | N/A |
| `politicas/POL-01` a `POL-06` | Seis políticas prácticas de datos verificables (Act. 6) | N/A |
| `evidencias/06-conciliacion.md` | Conciliación de bitácora vs. solicitudes y verificación de E1–E6 (Act. 7 y 8) | N/A |
| `evidencias/E1-configuracion-registro.txt` | Parámetros vigentes de registro en PostgreSQL | N/A |
| `evidencias/E2-privilegios.txt` | Privilegios vigentes sobre tablas en PostgreSQL | N/A |
| `evidencias/E3-disparadores.txt` | Verificación de `trg_auditoria_clientes` habilitado (`O`) | N/A |
| `evidencias/E4-muestra-auditoria.txt` | Muestra de metadatos de `auditoria.cambios_clientes` sin datos personales completos | N/A |
| `evidencias/E5-bitacora-postgresql.log` | Bitácora exportada de PostgreSQL sanitizada (`<REDACTED>`) | `669BEC32BE0BA26C7A39C03DB4D572A3EE7729D48ACE48840DBB744B8C7E350B` (`E5-bitacora-postgresql.sha256`) |
| `evidencias/E6-mongodb/bitacora-mongod.log` | Bitácora de `mongod` copiada del LAB-02 | Ver `evidencias/E6-mongodb/hashes.sha256` |
| `evidencias/E6-mongodb/system-profile.json` | Exportación del perfilador de MongoDB copiada del LAB-02 | Ver `evidencias/E6-mongodb/hashes.sha256` |
| `evidencias/E6-mongodb/09-comparacion.md` | Comparación de trazabilidad PostgreSQL vs. MongoDB Community (LAB-02) | N/A |