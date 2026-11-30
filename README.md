# LAB-03 — Políticas prácticas, gobierno de datos y evidencias

**Materia:** Gestión de Seguridad y Desempeño de Bases de Datos — Unidad III  
**Estudiante:** Jesus Jared Recio Ozua — Grupo 4-3  
**Motores:** PostgreSQL 17 y MongoDB 8.0.6 Community (Windows)  

Este repositorio contiene el expediente oficial de auditoría interna (`EXPEDIENTE.md`), los scripts SQL de gobierno, las seis políticas prácticas de datos (`POL-01` a `POL-06`) y las evidencias técnicas verificables (`E1` a `E6`) para la base de datos `comercial`.

---

## Preguntas de reflexión (Sección 18)

**1. ¿Por qué el gobierno de datos no es “burocracia” en el contexto del problema inicial de la unidad?**  
Porque sin propietarios, reglas escritas ni registro de cambios, los mecanismos técnicos (bitácoras y triggers) solo muestran *qué* cambió, pero no permiten responder si ese cambio era legítimo ni quién debe autorizar su corrección. El gobierno convierte los registros técnicos en responsabilidad clara y defendible ante una auditoría.

**2. ¿Qué diferencia hay entre el propietario técnico de una tabla en PostgreSQL y el propietario del dato?**  
El **propietario técnico** (`postgres` en `pg_class.relowner`) es la cuenta del motor que posee el objeto para administrarlo técnicamente; el **propietario del dato** (Gerencia Comercial) es el área de negocio con autoridad para decidir para qué se usa el dato, quién puede acceder y cuándo se corrige o elimina.

**3. ¿Por qué una política sin evidencia no supera una auditoría?**  
Porque una política sin evidencia es únicamente una afirmación o buena intención. En una auditoría interna se evalúa tanto el diseño del control (la regla escrita) como su eficacia operativa (el registro verificable que demuestra que se cumplió en la práctica).

**4. ¿Qué parte del expediente sería la más difícil de mantener actualizada? ¿Cómo lo resolverías?**  
El **catálogo, el diccionario extendido y la conciliación de cambios**, ya que cambian continuamente con nuevos despliegues y altas/bajas de usuarios. Se resolvería integrando la actualización del diccionario y del registro `gobierno.solicitudes_cambio` como requisito obligatorio dentro del flujo de despliegue (CI/CD o checklist de cambios) y automatizando las exportaciones mensuales de evidencias con scripts.

**5. ¿Qué hallazgo de tu expediente tiene mayor impacto y por qué?**  
La **desactivación del disparador `trg_auditoria_clientes` sin folio por el superusuario `postgres` (H-01)**, porque invalida temporalmente el principal control de auditoría sobre datos personales sensibles y demuestra que un administrador con privilegios totales puede alterar datos sin dejar rastro en la tabla de auditoría si no existe monitoreo externo independiente.

**6. ¿Por qué documentar una limitación es preferible a ocultarla ante una auditoría?**  
Porque ocultar una limitación genera falsa confianza y, cuando el auditor la descubre (lo cual suele ocurrir al revisar configuraciones reales), destruye la credibilidad del equipo y agrava la observación. Documentarla permite evaluar el riesgo de forma transparente, aplicar controles compensatorios y obtener una aceptación formal de la dirección.