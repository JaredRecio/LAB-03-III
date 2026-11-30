## LAB-02 — Trazabilidad en MongoDB Community
_Gestión de seguridad y desempeño de bases de datos_

**Jesus Jared Recio Ozua - Grupo 4-3**

## Actividad 9 — Comparar los tres escenarios

| Evento auditable | PostgreSQL (bitácora + disparador) | MongoDB Community (perfilador + bitácora) | MongoDB Enterprise/Atlas (auditoría nativa) |
|---|---|---|---|
| **Acceso exitoso** | Sí (observado) | Sí (observado en bitácora de `mongod`, `msg: "Successfully authenticated"`) | Documentado, no practicado |
| **Acceso fallido** | Sí (observado) | Sí (observado en bitácora de `mongod`, `msg: "Failed to authenticate"`) | Documentado, no practicado |
| **Cambio de privilegios** | Sí (observado) | Parcial (no queda en bitácora ni en `system.profile`; solo se detecta el cambio de estado mediante el control compensatorio de instantáneas, sin autor ni hora exacta) | Documentado, no practicado |
| **Cambio de estructura** | Sí (observado) | Parcial (puede registrarse en `system.profile` si el perfilador está en nivel 2 o incluido en el filtro, pero sujeto a sobrescritura por límite de 1 MB) | Documentado, no practicado |
| **Modificación de datos** | Sí (observado) | Sí (observado en `system.profile` con nivel 2 o nivel 1 con filtro de escrituras) | Documentado, no practicado (requiere `auditAuthorizationSuccess: true`) |
| **Valor anterior del dato** | Sí (observado mediante disparador) | No (el perfilador solo guarda el comando enviado, no el estado previo del documento) | No (la auditoría nativa registra la operación/comando, no el valor anterior del documento) |
| **Lectura de datos sensibles** | Parcial (requiere `log_statement = 'all'` o `pgaudit`, con alto volumen) | Parcial (observado solo en nivel 2 del perfilador; alto costo de rendimiento y riesgo de exponer datos en filtros) | Documentado, no practicado (requiere `auditAuthorizationSuccess: true`) |
| **Cambio de configuración del registro** | Sí (observado) | Sí (observado en bitácora como `Profiler settings changed`, correlacionable con `ctx` dentro del mismo ciclo de ejecución) | Documentado, no practicado |