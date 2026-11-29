## LAB-03 — Políticas prácticas, gobierno de datos y evidencias
_Gestión de seguridad y desempeño de bases de datos_

**Jesus Jared Recio Ozua - Grupo 4-3**

## Actividad 3 — Diccionario de datos operativo dentro del motor

*(El diccionario estructural con comentarios exportado desde PostgreSQL se encuentra en `evidencias/diccionario-clientes.csv`, generado con el script `sql/02-comentarios-diccionario.sql`.)*

### Diccionario extendido (atributos de gobierno fuera del motor)

| Columna | Clasificación (Unidad II) | Finalidad | Control aplicado | ¿Cambios auditados? | Regla de calidad |
|---|---|---|---|---|---|
| `id` | Interno / Técnico | Identificador único del cliente | Llave primaria (`PRIMARY KEY`), secuencia automática | Sí, LAB-01 Parte B | No nulo, único |
| `nombre` | Dato personal (identificador directo) | Identificación del cliente | Acceso restringido a roles autorizados | Sí, LAB-01 Parte B | No nulo, texto válido |
| `correo` | Dato personal | Notificaciones y contacto al cliente | Acceso restringido a `app_ventas` y `soporte_ana` | Sí, LAB-01 Parte B | Formato de correo válido, unicidad (`lower(correo)`) |
| `telefono` | Dato personal | Comunicación comercial y soporte | Acceso restringido a roles autorizados | Sí, LAB-01 Parte B | Completitud, formato numérico de 10 dígitos |
| `rfc` | Dato personal | Facturación fiscal | Vista enmascarada para soporte (Unidad II) | Sí, LAB-01 Parte B | Formato RFC válido (12 o 13 caracteres) |
| `edad` | Dato personal | Analítica agregada | Acceso restringido a roles autorizados | Sí, LAB-01 Parte B | Rango lógico (18 a 120 años) |
| `ciudad` | Dato demográfico | Segmentación y envíos | Acceso estándar autorizado | Sí, LAB-01 Parte B | Texto estandarizado |
| `codigo_postal` | Dato geográfico | Facturación y logística | Acceso estándar autorizado | Sí, LAB-01 Parte B | Formato de 5 dígitos |
| `fecha_alta` | Dato operativo | Control histórico de registro | Valor por defecto (`CURRENT_DATE`) | Sí, LAB-01 Parte B | Fecha válida |
| `segmento` | Dato de negocio | Clasificación comercial | Acceso estándar autorizado | Sí, LAB-01 Parte B | Valores de catálogo comercial |

### Preguntas

**1. ¿Qué ventaja tiene guardar el significado en `COMMENT` en lugar de solo en un documento aparte?**
Al vivir dentro de los metadatos del propio motor (`pg_description`), la documentación acompaña siempre a la tabla, puede consultarse directamente desde `psql` o herramientas administrativas, se exporta automáticamente junto con los respaldos de esquema y reduce el riesgo de quedar desactualizada frente a documentos externos aislados.

**2. ¿Quedaron registrados los `COMMENT` en la bitácora? ¿Con qué nivel de `log_statement`?**
Sí. `COMMENT` es una sentencia de definición de datos (DDL), por lo que PostgreSQL la registra en la bitácora cuando `log_statement` está configurado en **`ddl`**, **`mod`** (valor vigente en este laboratorio) o **`all`**.

**3. ¿Qué información del diccionario debe mantenerse fuera del motor? ¿Por qué?**
Información como el detalle de controles organizacionales, procedimientos de escalamiento, matriz de aprobación de accesos, reglas de negocio complejas o políticas de retención legal. Mantenerla fuera (en el repositorio de gobierno) evita sobrecargar los comentarios cortos del motor y permite versionarla, revisarla y aprobarla formalmente sin alterar el esquema de producción.