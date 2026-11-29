## LAB-03 — Políticas prácticas, gobierno de datos y evidencias
_Gestión de seguridad y desempeño de bases de datos_

**Jesus Jared Recio Ozua - Grupo 4-3**

## Actividad 4 — Catálogo mínimo de datos

### Inventario técnico obtenido en PostgreSQL (`sql/03-inventario-tablas.sql`)

```text
  esquema  |      tabla       | propietario_tecnico | filas_estimadas | tamano |                                                     descripcion
-----------+------------------+---------------------+-----------------+--------+---------------------------------------------------------------------------------------------------------------------
 auditoria | cambios_clientes | postgres            |               6 | 32 kB  |
 public    | clientes         | postgres            |               3 | 24 kB  | Clientes de Comercializadora Norte. Propietario: Gerencia Comercial. Custodio: DBA. Clasificación: confidencial (contiene datos personales).
(2 rows)
```

*(Nota: `propietario_tecnico` es `postgres`, que corresponde al dueño del objeto dentro del motor, no al propietario del dato en la organización. La consulta lista solo tablas `relkind = 'r'`, por lo que la vista `dba.bitacora` no aparece aunque también es un activo inventariable).*

### Catálogo mínimo de datos (PostgreSQL + MongoDB)

| ID | Conjunto de datos | Motor | Ubicación | Propietario | Custodio | Clasificación | Contiene datos personales | Finalidad | Conservación | Diccionario |
|---|---|---|---|---|---|---|---|---|---|---|
| CAT-01 | Clientes | PostgreSQL 17 | `localhost:5432 / comercial / public.clientes` | Gerencia Comercial | DBA | Confidencial | Sí | Gestión comercial, contacto y facturación de clientes | Mientras dure la relación comercial + plazo legal (a confirmar con Jurídico) | `evidencias/diccionario-clientes.csv` |
| CAT-02 | Auditoría de clientes | PostgreSQL 17 | `localhost:5432 / comercial / auditoria.cambios_clientes` | Auditoría Interna / Seguridad de la Información | DBA | Confidencial / Restringida | Sí | Trazabilidad de cambios (valores antes y después) sobre `clientes` | 12 meses en línea + archivo histórico (sujeto a revisión con Jurídico por retención de datos personales) | Pendiente de exportar (esquema `auditoria`) |
| CAT-03 | Registro de cambios | PostgreSQL 17 | `localhost:5432 / comercial / gobierno.solicitudes_cambio` | Comité de cambios | DBA | Interna | No | Control y autorización de cambios en producción (evidencia de POL-06) | Mínimo 24 meses para conciliación y auditorías anuales | Definido en `sql/04-registro-cambios.sql` |
| CAT-04 | Clientes (tienda) | MongoDB 8.0.6 Community | `127.0.0.1:27017 / comercial / clientes` | Gerencia Comercial | DBA | Confidencial | Sí | Operación de la aplicación web de ventas (`app-ventas-web`) | Mientras dure la relación comercial + plazo legal (a confirmar con Jurídico) | Esquema documental en LAB-02 |
| CAT-05 | Perfilado | MongoDB 8.0.6 Community | `127.0.0.1:27017 / comercial / system.profile` | Seguridad de la Información / Auditoría Interna | DBA | Confidencial / Restringida | Sí | Diagnóstico de desempeño y trazabilidad operativa de escrituras en MongoDB | Volátil en motor (colección limitada de 1 MB); exportado en JSON con hash SHA-256 por 90 días | Metadatos nativos de `system.profile` |

### Preguntas

**1. ¿Por qué CAT-02 y CAT-05 contienen datos personales aunque su propósito sea la auditoría?**
* **CAT-02 (`auditoria.cambios_clientes`):** Guarda en `valores_antes` y `valores_despues` el registro completo del cliente modificado (incluyendo nombre, correo, teléfono y RFC).
* **CAT-05 (`system.profile`):** Al registrar las operaciones enviadas al motor (especialmente en nivel 2 o en actualizaciones), almacena en texto plano los filtros y valores modificados (como el RFC o teléfono del cliente). Por eso ambos deben protegerse con la misma clasificación confidencial que la tabla original.

**2. ¿Qué pasa si CAT-01 y CAT-04 tienen propietarios distintos y el RFC de un cliente difiere entre ambos motores?**
Se genera una inconsistencia de datos sin autoridad única para resolverla: cada área defendería su versión como la válida, no habría una "fuente de verdad" definida y podrían emitirse facturas incorrectas o fallar las conciliaciones. Asignar un único propietario (**Gerencia Comercial**) para ambos conjuntos garantiza una sola decisión sobre cuál dato es el correcto.

**3. ¿Qué información del catálogo cambia con más frecuencia y quién debe actualizarla?**
Los elementos más dinámicos son la incorporación de nuevos conjuntos de datos (tablas o colecciones), cambios de ubicación/versión del motor y el enlace a diccionarios actualizados. El **DBA (custodio)** debe actualizar los metadatos técnicos cada vez que se ejecute un cambio aprobado en producción, mientras que el **propietario del dato** debe actualizar cambios en la finalidad, clasificación o responsables.