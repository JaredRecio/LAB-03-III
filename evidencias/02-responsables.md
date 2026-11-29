## LAB-03 — Políticas prácticas, gobierno de datos y evidencias
_Gestión de seguridad y desempeño de bases de datos_

**Jesus Jared Recio Ozua - Grupo 4-3**

## Actividad 2 — Propietarios, custodios y usuarios

### Matriz ampliada de responsables

| Conjunto de datos | Propietario | Custodio | Usuarios autorizados | Quién aprueba accesos | Quién aprueba correcciones |
|---|---|---|---|---|---|
| `comercial.public.clientes` (PostgreSQL) | Gerencia Comercial | DBA | `app_ventas` (lectura/escritura), `soporte_ana` (lectura enmascarada) | Gerencia Comercial | Gerencia Comercial |
| `auditoria.cambios_clientes` (PostgreSQL) | Auditoría Interna / Oficial de Seguridad | DBA | Auditoría Interna (solo lectura) | Auditoría Interna | No aplica (registro inmutable; solo retención/depuración aprobada por Auditoría Interna y Jurídico) |
| Bitácora de PostgreSQL (`dba.bitacora` / archivo de log) | Seguridad de la Información / Auditoría Interna | DBA | DBA y Auditoría Interna (solo lectura) | Seguridad de la Información / Auditoría Interna | No aplica (evidencia de solo lectura) |
| `comercial.clientes` (MongoDB) | Gerencia Comercial | DBA | `app_ventas` (`app-ventas-web`) | Gerencia Comercial | Gerencia Comercial |
| `comercial.system.profile` (MongoDB) | Seguridad de la Información / Auditoría Interna | DBA | DBA y Auditoría Interna (solo lectura para diagnóstico/trazabilidad) | Seguridad de la Información | No aplica (colección limitada de diagnóstico, no se corrige manualmente) |

### Preguntas

**1. ¿Por qué el propietario de `auditoria.cambios_clientes` no debería ser el mismo que opera `clientes`?**
Por el principio de **separación de funciones**. Si quien opera `clientes` (o su mismo propietario operativo) también decidiera sobre la tabla de auditoría, tendría conflicto de intereses: podría autorizar la eliminación de registros, desactivar el disparador o ocultar modificaciones indebidas sin supervisión independiente.

**2. ¿Quién debería poder leer las bitácoras y la vista `dba.bitacora`? Relaciónalo con lo observado en el LAB-01 (secretos en la bitácora).**
Únicamente personal estrictamente autorizado: el **DBA** (para operación y diagnóstico) y **Auditoría Interna / Seguridad de la Información** (para revisión y conciliación). En el LAB-01 se comprobó que las bitácoras pueden capturar secretos en texto plano (como la contraseña `Temporal_Practica_2026` en un `CREATE ROLE`) y datos personales en sentencias `INSERT`/`UPDATE`; si usuarios comunes o de aplicación pudieran leerlas, se expondrían credenciales y datos confidenciales.

**3. ¿Qué ocurre con la responsabilidad sobre un dato cuando nadie la tiene asignada? Relaciónalo con el problema inicial de la unidad.**
Cuando un dato no tiene propietario asignado, nadie decide si un valor es correcto, nadie aprueba ni revisa quién tiene acceso y nadie responde cuando ocurre un error o una alteración. Retomando el problema inicial de la unidad, sin un responsable definido es imposible demostrar ante Dirección o Auditoría Interna si un cambio (como el del RFC de un cliente) fue legítimo o indebido, ni a quién escalar su corrección.