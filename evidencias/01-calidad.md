## LAB-03 — Políticas prácticas, gobierno de datos y evidencias
_Gestión de seguridad y desempeño de bases de datos_

**Jesus Jared Recio Ozua - Grupo 4-3**

## Actividad 1 — Calidad de datos desde la operación

### Resultados observados en `psql`

```text
-- Correo con formato no válido
 id |   nombre   |   correo
----+------------+------------
  2 | Jorge Díaz | sin-correo
(1 row)

-- Edad fuera de rango
 id |   nombre   | edad
----+------------+------
  2 | Jorge Díaz |   -3
(1 row)

-- Completitud
 total | sin_telefono | sin_rfc
-------+--------------+---------
     3 |            1 |       1
(1 row)
```

*(Nota: Los registros simulados recibieron `id: 1` para Ana Lopez con RFC incompleto `LOAA850315AB` e `id: 2` para Jorge Díaz con correo inválido, edad `-3` y RFC `NULL`. Además, el registro previo de la tabla presenta `telefono` nulo).*

### Registro de hallazgos

| # | Hallazgo | Registros | Regla de calidad | ¿Quién decide la corrección? | Acción propuesta |
|---|---|---|---|---|---|
| C1 | RFC incompleto (`LOAA850315AB`, 12 caracteres) | 1 | Formato válido de RFC (12/13 caracteres con homoclave) | Gerencia Comercial (Propietario del dato) | Escalar a Gerencia Comercial para validar el RFC real con el cliente y solicitar corrección autorizada |
| C2 | Correo con formato no válido (`sin-correo`) | 2 | Formato válido de correo electrónico | Gerencia Comercial (Propietario del dato) | Escalar al área comercial para recabar el correo correcto y evaluar restricción `CHECK` |
| C3 | Edad fuera de rango (`-3`) | 2 | Rango lógico de edad (18 a 120 años) | Gerencia Comercial (Propietario del dato) | Confirmar fecha de nacimiento/edad real con el propietario y proponer restricción `CHECK` |
| C4 | Datos incompletos (`rfc` nulo en id 2; `telefono` nulo en registro previo) | 2 y registro previo | Completitud de campos obligatorios | Gerencia Comercial (Propietario del dato) | Definir qué campos deben ser `NOT NULL` y solicitar la actualización de los registros faltantes |

### Preguntas

**1. ¿Por qué el DBA no debe corregir por su cuenta el RFC del registro de Ana Lopez?**
Porque el DBA es el **custodio** del dato, no su propietario. Su responsabilidad es operar, proteger y reportar anomalías técnicas, pero no tiene la autoridad ni el conocimiento de negocio para decidir cuál es el RFC correcto de un cliente; esa decisión corresponde a la Gerencia Comercial.

**2. ¿Qué restricción (`CHECK`, `UNIQUE`) habría evitado cada hallazgo? ¿Quién debería aprobar agregarla?**
* **Duplicados por correo:** un índice único sobre `lower(correo)` (`CREATE UNIQUE INDEX ... ON clientes (lower(correo))`).
* **Formato de RFC y correo:** restricciones `CHECK` con expresiones regulares (`~`).
* **Edad fuera de rango:** una restricción `CHECK (edad BETWEEN 18 AND 120)`.
* **Campos nulos:** restricciones `NOT NULL`.
Agregar estas restricciones en producción debe ser aprobado por el **Propietario del dato (Gerencia Comercial)** junto con el **Comité de cambios**, ya que podría rechazar capturas de la aplicación si esta no valida los campos previamente.

**3. Si el DBA corrige un dato, ¿qué mecanismo del LAB-01 (Parte B) dejará evidencia del cambio?**
El disparador **`trg_auditoria_clientes`** (ejecutando `auditoria.registrar_cambio_cliente()`), que registra automáticamente en la tabla `auditoria.cambios_clientes` el usuario de sesión, el momento, la operación, el valor anterior y el valor nuevo del registro modificado[cite: 33].