Sprint 2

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

...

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