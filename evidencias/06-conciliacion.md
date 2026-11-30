## LAB-03 — Políticas prácticas, gobierno de datos y evidencias
_Gestión de seguridad y desempeño de bases de datos_

**Jesus Jared Recio Ozua - Grupo 4-3**

## Actividad 7 — Registro de cambios y conciliación

### Tabla de conciliación (bitácora vs. `gobierno.solicitudes_cambio`)

| Momento (bitácora) | Usuario | Sentencia | Folio que lo autoriza | ¿Autorizado? | Hallazgo |
|---|---|---|---|---|---|
| Sesión LAB-03 (Act. 7) | `postgres` | `ALTER TABLE clientes ADD COLUMN IF NOT EXISTS canal_alta VARCHAR(20)` | `CAM-2026-014` | Sí | — |
| Sesión LAB-01 (Act. 14) | `app_ventas` | `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` | Sin folio | No | Intento fallido de usuario de aplicación por desactivar la auditoría (rechazado por falta de privilegios) |
| Sesión LAB-01 (Act. 14) | `postgres` | `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` | Sin folio | No | **Hallazgo crítico:** desactivación del disparador de auditoría en producción sin folio de autorización |
| Sesión LAB-01 (Act. 14) | `postgres` | `ALTER TABLE clientes ENABLE TRIGGER trg_auditoria_clientes` | Sin folio | No | Reactivación del disparador sin folio (evidencia de ventana sin auditoría) |
| Sesión LAB-01 (Act. 6) | `postgres` | `GRANT UPDATE ON clientes TO app_ventas` / `REVOKE UPDATE ON clientes FROM soporte_ana` | Sin folio (preparación LAB-01) | No (previo a POL-06) | Cambio de privilegios ejecutado antes de implantar el registro de solicitudes |
| Sesión LAB-01 (Act. 6) | `postgres` | `CREATE ROLE rol_temporal LOGIN PASSWORD '<REDACTED>'` | Sin folio (preparación LAB-01) | No (previo a POL-06) | Exposición de contraseña en texto plano en la bitácora (requirió sanitización en E5) |
| Sesión LAB-03 (Act. 1) | `postgres` | `ALTER TABLE clientes ADD COLUMN ...` (columnas faltantes para práctica) | Sin folio (preparación LAB-03) | No (ajuste de entorno) | Modificación estructural para alinear esquema del laboratorio |

*(Nota de hueco de evidencia: La creación inicial de la vista `dba.bitacora` en el LAB-01 no aparece en el registro porque se ejecutó cuando `log_statement` aún valía `none`.)*

### Preguntas de la Actividad 7

**1. ¿Qué cambios de la bitácora no tienen folio? Clasifícalos: ¿son de preparación del laboratorio o representan hallazgos?**
* **Preparación del laboratorio:** Creación inicial de tablas/roles, ajustes de columnas para las prácticas y cambios de privilegios iniciales del LAB-01 realizados antes de existir `gobierno.solicitudes_cambio`.
* **Hallazgos reales de seguridad:** La desactivación temporal del disparador `trg_auditoria_clientes` por `postgres`, el intento de desactivación por `app_ventas` y la captura de la contraseña de `rol_temporal` en texto plano en la bitácora.

**2. La desactivación del disparador del LAB-01 (Actividad 14), ¿qué tan grave es como hallazgo? ¿Por qué? ¿Qué distingue la línea de `app_ventas` de la de `postgres`?**
Es un hallazgo de **severidad Alta (crítico)**, porque mientras el disparador está desactivado pueden alterarse datos sensibles (como un RFC) sin dejar rastro en `auditoria.cambios_clientes`. La diferencia clave es que el intento de `app_ventas` **falló** (los controles de privilegios funcionaron), mientras que `postgres` **sí logró desactivarlo** al ser superusuario, demostrando que el administrador puede evadir la auditoría a nivel de tabla.

**3. ¿Qué limitación tiene esta conciliación si `log_statement` estuvo en `none` durante algún periodo?**
Se produce un **punto ciego (hueco de evidencia)**: cualquier sentencia DDL o cambio de privilegios ejecutado durante ese periodo no quedó registrado en la bitácora, por lo que es imposible demostrar qué ocurrió ni conciliarlo contra las solicitudes aprobadas.

**4. ¿Quién debería realizar la conciliación: el DBA que hizo los cambios u otra persona?**
**Otra persona independiente** (como Auditoría Interna, Seguridad de la Información o un segundo DBA que no haya ejecutado los cambios), para mantener la separación de funciones y evitar que quien ejecuta el cambio se audite a sí mismo.

---

## Actividad 8 — Verificación de evidencias técnicas (E1 a E6)

### Preguntas de la Actividad 8

**1. Compara E2 (`evidencias/E2-privilegios.txt`) con la matriz de roles de la Unidad II. ¿Coinciden? Si no, ¿es un hallazgo?**
Si los privilegios vigentes en E2 muestran únicamente los accesos autorizados (`app_ventas` con `SELECT, UPDATE` y `soporte_ana` con `SELECT` sobre la vista/tabla según lo definido), coinciden con el principio de mínimo privilegio. Cualquier privilegio adicional o rol temporal activo que no figure en la matriz de la Unidad II constituye un **hallazgo de acceso no autorizado** y debe revocarse bajo `POL-01`.

**2. ¿Por qué E4 (`evidencias/E4-muestra-auditoria.txt`) muestra solo metadatos y no `valores_antes` ni `valores_despues`?**
Para cumplir con el principio de minimización y `POL-05`: el expediente de auditoría solo necesita demostrar que el mecanismo de registro está funcionando y capturando eventos; incluir `valores_antes` y `valores_despues` expondría datos personales completos (RFC, correos, teléfonos) innecesariamente dentro del expediente.

**3. ¿Qué evidencia demostraría que E1 estuvo vigente durante todo el periodo revisado y no solo hoy?**
La continuidad de la bitácora de PostgreSQL (`E5-bitacora-postgresql.log`) mostrando registros ininterrumpidos de conexiones y sentencias `mod` durante todo el periodo, junto con la ausencia de sentencias `ALTER SYSTEM SET log_statement = 'none'` y los hashes SHA-256 generados periódicamente en cada corte.