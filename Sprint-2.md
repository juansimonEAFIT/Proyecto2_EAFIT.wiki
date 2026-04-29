## Finanzas
### Presupuesto Pre-Operación

| RUBROS                                   | UNIDAD  | COSTO UNITARIO | CANTIDAD               | SUBTOTAL     |
|------------------------------------------|--------|----------------|------------------------|--------------|
| PERSONAL (Desarrolladores)               | Mes    | $1.500.000     | 3 personas x 2 meses   | $9.000.000   |
| EQUIPOS (uso de laptops)                 | Unidad | $0             | 3                      | $0           |
| LICENCIAS / ACTIVOS DIGITALES            | Mes    | $50.000        | 2 meses                | $100.000     |
| TRANSPORTE                               | Mes    | $100.000       | 2 meses                | $200.000     |
| REGISTRO DE PROPIEDAD INTELECTUAL        | Único  | $150.000       | 1                      | $150.000     |
| PUBLICIDAD                               | Único  | $100.000       | 1                      | $100.000     |
| **TOTAL**                                |        |                |                        | **$9.550.000** |


### Costos Fijos (Mensuales)

| Rubro                     | Valor mensual |
|--------------------------|--------------|
| Hosting / servidor       | $50.000      |
| Dominio (prorrateado)    | $5.000       |
| Mantenimiento técnico    | $500.000     |
| Soporte administrativo   | $300.000     |
| **TOTAL**                | **$855.000** |



### Costos Variables

| Rubro                                           | Valor por unidad |
|------------------------------------------------|------------------|
| Costo por almuerzo registrado (uso sistema)    | $200             |
| Generación y uso de QR por empleado            | $100             |

## Riegos
### Inventario de Riesgos

| Código | Riesgo | Descripción |
|--------|--------|-------------|
| R1 | Exposición Secret Key | Claves hardcodeadas en el archivos pueden llevar a alguien con acceso al código a comprometer sesiones y autenticación. |
| R2 | Exposición Credenciales de BD | Exposición del usuario y contraseña de PostgreSQL en archivos pueden exponer la base de datos. |
| R3 | Carencia de Notificaciones | La falta de un sistema de notificaciones para avisar aprobaciones, rechazos o vencimientos de pago puede llevar a percances por parte de los empleados. |
| R4 | Dependencia de Administrador | Si no hay administradores disponibles, los pagos no autorizados pueden llevar a retraso en la actualización de saldos. |
| R5 | Sin Monitoreo de Alertas | Al no contar con herramientas para alertar ante errores críticos, se impide la detección temprana de fallos en producción. |
| R6 | Migración de Datos Históricos | Se debería tener un script y un plan de migración de los datos para que los empleados inicien con los datos correctos. |
| R7 | Sin Respaldo de BD | La carencia de un backup para la base de datos puede llevar a eliminaciones de los datos históricos, por comandos como por ejemplo 'docker compose down -v'. |
| R8 | No Rate Limiting | La falta de un limite de peticiones en inicio de sesión, solicitud de tiquetes o consumo por el QR puede llevar a solicitudes masivas o ataques de fuerza bruta. |
| R9 | Vulnerabilidad HTTP | No tener un 'ALLOWED_HOSTS' concreto puede llevar a aceptar cualquier host, generando vulnerabilidades a ataques HTTP. |
| R10 | Claridad Mensajes de Error | Los mensajes de error visibles para el usuario no siempre indican la acción que los causo, generando posible confusion y posible repetición de estos. |
| R11 | Falta de Confirmación para Acciones | Algunas acciones irreversibles no cuentan con una confirmación que requiera de mas de un click, generando posibles errores accidentales. |
| R12 | Sesión sin Tiempo de Expiración | Un equipo desatendido con una sesión abierta puede llevar a acciones no autorizadas por el usuario por parte de otras personas en el mismo entorno físico. |

### Matriz de Probabilidad e Impacto

| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Critico | Catastrófico |
|------------------------|--------------|----------|----------|----------|--------------|
| Seguro |  |  |  |  |  |
| Muy Probable |  | R10 | R3, R8 | R1, R2 |  |
| Posible |  | R11 | R4 | R5, R9 | R7 |
| Poco Probable |  |  |  | R6, R12 |  |
| Raro |  |  |  |  |  |

### Matriz RACI

La siguiente matriz define el nivel de involucramiento del equipo en las actividades de gestión de riesgos del Sprint 2. Se incluyen los roles internos del proyecto y el Product Owner/cliente para mantener trazabilidad entre la identificación de riesgos, su análisis y las acciones de mitigación.

**Convenciones:** R = Responsible, A = Accountable, C = Consulted, I = Informed.

| Actividad de gestión de riesgos | Product Owner / Cliente UDP | Valentina Aguilar (Líder de producto) | Juan José Gómez (Analista funcional) | Sebastián Durán (Gestión RACI) | David Ballesteros (Arquitectura) | Juan Simón Ospina (Scrum Master / Desarrollo) |
|---------------------------------|-----------------------------|----------------------------------------|--------------------------------------|---------------------------------|----------------------------------|-----------------------------------------------|
| Identificar riesgos del producto y operación | C | A | R | C | C | C |
| Consolidar inventario de riesgos | I | C | R | A | C | C |
| Clasificar probabilidad e impacto | C | A | R | R | C | C |
| Definir responsables por riesgo | I | C | C | A/R | C | C |
| Validar coherencia entre riesgos y mitigaciones | C | A | C | R | R | C |
| Definir mitigaciones funcionales y operativas | C | A | R | C | C | C |
| Definir mitigaciones técnicas y de seguridad | I | C | C | C | A/R | R |
| Priorizar acciones para el Sprint 2 | C | A | C | R | C | R |
| Dar seguimiento a mitigaciones pendientes | I | C | C | R | C | A |
| Comunicar riesgos críticos al equipo y cliente | I | A | C | R | C | R |

### Responsables por riesgo

| Código | Riesgo | Responsable principal | Apoyo / consultado | Criterio de asignación |
|--------|--------|-----------------------|--------------------|------------------------|
| R1 | Exposición Secret Key | David Ballesteros | Juan Simón Ospina, Sebastián Durán | Riesgo técnico de seguridad que requiere manejo de variables de entorno y rotación de secretos. |
| R2 | Exposición Credenciales de BD | David Ballesteros | Juan Simón Ospina | Riesgo técnico asociado a configuración de base de datos, permisos y secretos. |
| R3 | Carencia de Notificaciones | Valentina Aguilar | Juan José Gómez, Sebastián Durán | Riesgo funcional y de experiencia de usuario; requiere priorización del flujo de avisos. |
| R4 | Dependencia de Administrador | Valentina Aguilar | Product Owner / Cliente UDP, Juan José Gómez | Riesgo operativo relacionado con disponibilidad del área administrativa y reglas de respaldo. |
| R5 | Sin Monitoreo de Alertas | David Ballesteros | Juan Simón Ospina | Riesgo técnico de operación; requiere logging, alertas y criterios de error crítico. |
| R6 | Migración de Datos Históricos | David Ballesteros | Juan Simón Ospina, Product Owner / Cliente UDP | Riesgo técnico y de negocio; necesita plan de migración y validación de datos reales. |
| R7 | Sin Respaldo de BD | David Ballesteros | Juan Simón Ospina | Riesgo técnico de continuidad; requiere política de backups y pruebas de recuperación. |
| R8 | No Rate Limiting | David Ballesteros | Juan Simón Ospina | Riesgo de seguridad y abuso del sistema; se mitiga desde backend y configuración. |
| R9 | Vulnerabilidad HTTP | David Ballesteros | Juan Simón Ospina | Riesgo de despliegue y configuración; requiere `ALLOWED_HOSTS`, `DEBUG=False` y revisión del entorno. |
| R10 | Claridad Mensajes de Error | Sebastián Durán | Juan José Gómez, Valentina Aguilar | Riesgo de usabilidad; requiere mensajes claros, consistentes y sin exposición de información sensible. |
| R11 | Falta de Confirmación para Acciones | Sebastián Durán | Juan José Gómez, Valentina Aguilar | Riesgo de interacción; se mitiga con confirmaciones en acciones críticas y revisión de flujos. |
| R12 | Sesión sin Tiempo de Expiración | David Ballesteros | Juan Simón Ospina, Sebastián Durán | Riesgo de seguridad y sesión; requiere configuración backend y validación de experiencia de usuario. |

### Coherencia entre riesgos, responsables y mitigaciones

Los riesgos técnicos y de seguridad (R1, R2, R5, R7, R8, R9 y R12) quedan bajo responsabilidad principal de arquitectura y desarrollo, porque sus mitigaciones dependen de configuración del entorno, backend, base de datos, sesiones, monitoreo y controles de seguridad.

Los riesgos funcionales u operativos (R3, R4 y R6) se asignan a producto, análisis funcional y cliente cuando requieren reglas de negocio, validación con usuarios o disponibilidad de información real para tomar decisiones.

Los riesgos de experiencia de usuario (R10 y R11) se asignan a Sebastián Durán como responsable principal, ya que dependen de la claridad de los mensajes, la prevención de errores del usuario y la consistencia de las confirmaciones dentro de la interfaz.

### Estrategias de Mitigación

- R1 - Mover la Secret Key a una variable de entorno (ej: .env), reemplazar la clave si ya fue expuesta.
- R2 - Usar variables de entorno o gestores de secretos (ej: Docker Secrets), restringir accesos a la BD (usuarios con permisos mínimos)
- R3 - Implementar sistemas de notificaciones por e-mail o una bandeja de notificaciones.
- R4 - Automatizar aprobaciones simples, designar admins de respaldo.
- R5 - Integrar un sistema de logging y alertas, designar cuales errores serian considerados críticos.
- R6 - Crear scripts de migración de la BD (ej: scripts SQL o por migraciones de Django), hacer pruebas de la migración antes del caso real.
- R7 - Programar backups periódicos de la BD, almacenar backups mas allá del servidor principal.
- R8 - Implementar ratelimiting de Django (ej: django-ratelimit, bloqueo temporal por intentos fallidos consecutivos.
- R9 - Definir los 'ALLOWED_HOSTS' en settings.py, deshabilitar debug.
- R10 - Mejorar mensajes visibles por el usuario con mas información (no sensible), detallar en el backend errores visibles al usuario de lo que no.
- R11 - Agregar cuadros de confirmación en acciones criticas o necesidad de doble click.
- R12 - Configurar cierre de session automatic tras un tiempo determinado, forzar a autenticar de nuevo en cada acción sensible.
