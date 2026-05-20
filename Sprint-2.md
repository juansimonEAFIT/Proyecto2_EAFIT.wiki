# Segunda version de caso de negocio
## Finanzas
### Presupuesto Pre-Operación

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL | FUENTE |
|--------|--------|----------------|----------|----------|--------|
| PERSONAL (Desarrolladores) | Mes | $700.000 | 4 personas x 2 meses | $5.600.000 | Externa |
| EQUIPOS (uso de laptops) | Unidad | $0 | 3 | $0 | Propia |
| LICENCIAS / ACTIVOS DIGITALES | Mes | $0 | 2 meses | $0 | Propia |
| TRANSPORTE | Mes | $100.000 | 2 meses | $200.000 | Propia |
| REGISTRO DE PROPIEDAD INTELECTUAL | Único | $150.000 | 1 | $150.000 | Externa |
| PUBLICIDAD | Único | $100.000 | 1 | $100.000 | Externa |
| **TOTAL** | | | | **$5.950.000** | |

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

### Supuestos base

| Variable | Valor | Descripción |
|---|---|---|
| Empleados activos usando el sistema | 14 | Estimado en base al 60–80% de los 20 empleados de UDP que usan el servicio. |
| Precio por almuerzo (tiquete) | $3.500 | Valor real del tiquete en UDP, configurable desde la plataforma. |
| Consumos mensuales estimados | 200 | Estimado en base a los tiquetes mensuales gestionados por la empresa. |
| Valor mensual administrado por el sistema | $700.000 | 200 tiquetes x $3.500. |
| Costos fijos mensuales | $855.000 | |
| Costo variable unitario ($200 + $100) | $300 por consumo | |
| Costo variable total mensual | $60.000 | $300 por consumo x 200 consumos. |
| **Costo total mensual operativo** | **$915.000** | |

### Tabla mensual de ingresos y egresos – Año 1

| Mes | Valor administrado | Costos Fijos | Costos Variables | Egreso Total | Balance mensual | Balance acumulado |
|-----|----------|-------------|-----------------|-------------|----------------|------------------|
| 1 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$215.000 |
| 2 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$430.000 |
| 3 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$645.000 |
| 4 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$860.000 |
| 5 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$1.075.000 |
| 6 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$1.290.000 |
| 7 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$1.505.000 |
| 8 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$1.720.000 |
| 9 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$1.935.000 |
| 10 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$2.150.000 |
| 11 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$2.365.000 |
| 12 | $700.000 | $855.000 | $60.000 | $915.000 | -$215.000 | -$2.580.000 |
| **Total año** | **$8.400.000** | **$10.260.000** | **$720.000** | **$10.980.000** | **-$2.580.000** | |

**Nota:** LunchFlow es una herramienta de gestión interna y no genera ingresos directos. La columna "Valor administrado" representa el flujo mensual de tiquetes que el sistema controla, no ingresos propios de la plataforma. El balance negativo refleja que el costo de operar el sistema ($915.000/mes) supera el valor del beneficio que administra, lo cual es esperado para una herramienta interna. El valor real del sistema está en el ahorro de tiempo administrativo, la reducción de errores y la centralización de la información del proceso.

### Punto de equilibrio

$$Punto\ de\ equilibrio = \frac{Costos\ Fijos}{Precio\ unitario - Costo\ variable\ unitario}$$

$$= \frac{\$855.000}{\$3.500 - \$300} = \frac{\$855.000}{\$3.200} \approx 267\ tiquetes/mes$$

El punto de equilibrio operativo se alcanzaría con 267 tiquetes mensuales. Con los 200 tiquetes actuales, el sistema no cubre sus costos operativos desde el valor del beneficio únicamente. Sin embargo, esto es consistente con la naturaleza del proyecto: LunchFlow no es un producto comercial sino una solución interna cuya viabilidad se justifica por eficiencia operativa y no por rentabilidad directa.

<img width="697" height="455" alt="image" src="https://github.com/user-attachments/assets/d7f16249-0b82-488c-9a1b-9f582f188bca" />

## Riesgos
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

----

# Protocolo de pruebas de usabilidad de LunchFlow

## 1. Información general

- **Proyecto:** Proyecto2_EAFIT
- **Aplicación a evaluar:** LunchFlow
- **Fecha planeada para las pruebas:** 14 de mayo de 2026
- **Tipo de prueba:** Prueba de usabilidad
- **Roles que se van a evaluar:** Administrador, empleado y restaurante

## 2. Objetivo de la prueba

El objetivo de esta prueba es revisar si los usuarios pueden usar las funciones principales de LunchFlow de forma clara y sin muchas dificultades.

También se quiere observar si las opciones de la aplicación son fáciles de encontrar, si los usuarios entienden la información que aparece en pantalla y si pueden completar las tareas principales según su rol.

La idea no es evaluar al usuario, sino revisar qué tan fácil es usar la aplicación y qué partes se pueden mejorar.

## 3. Logística de la prueba

### 3.1 Lugar

Las pruebas se van a realizar en un espacio tranquilo, donde el participante pueda usar la aplicación sin interrupciones.  
El lugar debe tener conexión a internet y un computador disponible para ingresar a LunchFlow.

### 3.2 Duración estimada

Cada prueba tendrá una duración aproximada de **20 a 30 minutos**, dependiendo del rol evaluado y de la cantidad de tareas que deba realizar el usuario.

### 3.3 Personas necesarias

Para realizar la prueba se van a tener en cuenta las siguientes personas:

- **Participante:** persona que va a usar la aplicación con el rol asignado.
- **Facilitador:** persona que explica la actividad y le indica al participante qué tarea debe realizar.
- **Observador:** persona que toma apuntes sobre errores, dudas, comentarios, tiempos y comportamientos del usuario.

### 3.4 Equipos necesarios

Para realizar la prueba se necesitan:

- Computador con acceso a internet.
- Navegador web actualizado.
- Aplicación LunchFlow disponible para pruebas.
- Usuario de prueba para administrador.
- Usuario de prueba para empleado.
- Usuario de prueba para restaurante.
- Celular o cámara para tomar evidencias.
- Cronómetro para medir el tiempo aproximado de cada tarea.
- Formato de registro de observaciones.

### 3.5 Secuencia de la prueba

| Momento | Actividad | Tiempo aproximado |
|---|---|---:|
| 1 | Saludo y explicación breve de la prueba | 3 minutos |
| 2 | Contextualización del usuario | 2 minutos |
| 3 | Inicio de sesión según el rol asignado | 2 minutos |
| 4 | Ejecución de tareas | 15 a 20 minutos |
| 5 | Preguntas finales | 5 minutos |
| 6 | Cierre de la prueba | 2 minutos |

### 3.6 Contextualización para el usuario

Antes de comenzar, se le explicará al participante que la prueba busca revisar qué tan fácil es usar LunchFlow.

También se le aclarará que no se está evaluando su desempeño personal, sino la claridad de la aplicación.

El participante deberá realizar las tareas como lo haría normalmente. Si tiene dudas, se le pedirá que intente resolverlas primero por su cuenta. También se le puede pedir que diga en voz alta lo que piensa, lo que entiende o lo que le parece confuso.

## 4. Roles que se van a evaluar

Se van a evaluar tres roles principales:

- **Administrador:** encargado de gestionar usuarios, tiquetes, solicitudes, pagos, reportes, inventario y analíticas.
- **Empleado:** usuario que solicita tiquetes, consulta su QR, revisa su estado de cuenta y administra su perfil.
- **Restaurante:** usuario que valida los consumos mediante el código QR y revisa los consumos del día.

## 5. Hipótesis de usabilidad

Para esta prueba se plantean las siguientes hipótesis:

| ID | Hipótesis | Tareas relacionadas | Criterio de validación |
|---|---|---|---|
| H1 | El usuario administrador puede gestionar usuarios sin confundirse entre crear, editar o desactivar. | A2, A3 | La hipótesis se cumple si el usuario completa ambas tareas en el tiempo esperado y con máximo un error menor. |
| H2 | El usuario administrador puede consultar información importante del sistema en analítica, reportes, consumos y pagos. | A4, A5, A6, A7, A8 | La hipótesis se cumple si el usuario encuentra la información solicitada sin ayuda crítica y logra explicar de forma general qué está viendo. |
| H3 | El usuario administrador puede revisar solicitudes, configurar tiquetes desde inventario y verificar que el cambio se refleje en el panel general. | A9, A10, A11 | La hipótesis se cumple si el usuario encuentra las solicitudes pendientes, revisa inventario, agrega tiquetes y confirma que la cantidad cambia en el panel general. |
| H4 | El usuario empleado puede entender su página principal y realizar las acciones principales relacionadas con tiquetes. | E1, E2, E3, E4 | La hipótesis se cumple si el usuario inicia sesión, entiende la página principal, solicita tiquetes y encuentra su QR sin ayuda crítica. |
| H5 | El usuario empleado puede consultar su información financiera y gestionar acciones básicas de su cuenta. | E5, E6, E7, E8, E9 | La hipótesis se cumple si el usuario encuentra el valor debido, aprueba un pago, identifica elementos importantes del inicio, edita su perfil y cierra sesión correctamente. |
| H6 | El usuario restaurante puede validar consumos mediante QR y entender cuando un código no es válido. | R1, R2, R3 | La hipótesis se cumple si el usuario valida un QR correctamente y comprende el mensaje cuando intenta escanear nuevamente el mismo QR. |
| H7 | El usuario restaurante puede revisar los consumos del día y acceder a su información básica. | R4, R5, R6 | La hipótesis se cumple si el usuario encuentra los consumos del día, revisa su perfil y cierra sesión sin dificultad. |

## 6. Tareas definidas para la prueba

### 6.1 Prueba del rol Administrador

En esta parte se quiere revisar si el administrador puede manejar correctamente las funciones principales del sistema.

| ID | Tarea | Qué se le va a pedir al usuario | Qué se quiere observar | Tiempo esperado | Errores aceptables | Cuándo se considera exitosa |
|---|---|---|---|---:|---|---|
| A1 | Iniciar sesión como administrador | Ingresar a la aplicación con el usuario de administrador. | Si el inicio de sesión es claro y llega a la página correcta. | 2 minutos | Ningún error crítico. | El usuario entra correctamente a la página principal del administrador. |
| A2 | Desactivar un usuario | Entrar a la sección de usuarios, buscar un usuario y desactivarlo. | Si encuentra la opción de usuarios y entiende cómo cambiar el estado. | 3 minutos | Máximo 1 duda menor. | El usuario logra desactivar el usuario y ver que el cambio se aplicó. |
| A3 | Crear un usuario | Crear un nuevo usuario llenando la información necesaria. | Si entiende el formulario y los campos que debe completar. | 4 minutos | Máximo 1 error de formulario corregido. | El usuario crea el usuario correctamente. |
| A4 | Revisar analítica | Entrar al módulo de analítica y revisar la información que aparece. | Si encuentra el módulo y entiende los datos o gráficas mostradas. | 2 minutos | Máximo 1 duda sobre una gráfica o dato. | El usuario logra entrar y explicar de forma general qué información está viendo. |
| A5 | Revisar reportes | Entrar al módulo de reportes y revisar la información disponible. | Si entiende dónde están los reportes y para qué sirven. | 2 minutos | Máximo 1 duda de navegación. | El usuario encuentra el módulo y reconoce la información mostrada. |
| A6 | Descargar PDF de consumos | Descargar un PDF desde los reportes de consumo. | Si encuentra la opción de descarga y entiende el proceso. | 3 minutos | Ningún error crítico en la descarga. | El usuario logra descargar el PDF correctamente. |
| A7 | Ver consumos de un empleado | Consultar cuántos consumos tiene un empleado. | Si puede encontrar la información de consumo de un empleado específico. | 3 minutos | Máximo 1 intento de búsqueda incorrecto. | El usuario encuentra la cantidad de consumos del empleado. |
| A8 | Revisar deuda de un empleado | Entrar a “Registrar Pago” y ver cuánto debe un empleado. | Si entiende dónde se consulta el valor pendiente de pago. | 3 minutos | Máximo 1 duda sobre el valor mostrado. | El usuario identifica correctamente cuánto debe el empleado. |
| A9 | Buscar solicitudes pendientes | Buscar las solicitudes de tiquetes que están pendientes. | Si encuentra la sección de solicitudes y entiende los estados. | 2 minutos | Máximo 1 duda sobre el estado de la solicitud. | El usuario encuentra las solicitudes pendientes. |
| A10 | Revisar configuración de inventario | Entrar a inventario y ver cómo se configuran los tiquetes. | Si entiende la sección de inventario y los valores que se pueden modificar. | 3 minutos | Máximo 1 duda sobre los campos de inventario. | El usuario reconoce cómo se configuran los tiquetes. |
| A11 | Agregar más tiquetes | Agregar una cantidad adicional de tiquetes y revisar si se actualiza en el panel general. | Si el cambio hecho en inventario se refleja correctamente en el sistema. | 4 minutos | Ningún error crítico al actualizar tiquetes. | El usuario agrega tiquetes y verifica la actualización en el panel general. |
| A12 | Cerrar sesión | Salir de la aplicación. | Si la opción de cerrar sesión es clara. | 1 minuto | Ningún error crítico. | El usuario cierra sesión sin problema. |

### 6.2 Prueba del rol Empleado

En esta parte se quiere revisar si el empleado puede usar las funciones principales que necesita para solicitar y consultar sus tiquetes.

| ID | Tarea | Qué se le va a pedir al usuario | Qué se quiere observar | Tiempo esperado | Errores aceptables | Cuándo se considera exitosa |
|---|---|---|---|---:|---|---|
| E1 | Iniciar sesión como empleado | Ingresar a la aplicación con el usuario de empleado. | Si el inicio de sesión es claro y llega a la página correcta. | 2 minutos | Ningún error crítico. | El usuario entra correctamente a la página principal del empleado. |
| E2 | Explicar la página de inicio | Decir qué puede ver y qué puede hacer desde la página principal. | Si entiende las opciones principales del dashboard. | 2 minutos | Máximo 1 duda sobre una opción. | El usuario identifica las funciones principales de la página. |
| E3 | Solicitar tiquetes | Realizar una solicitud de tiquetes. | Si el proceso de solicitud es fácil de encontrar y completar. | 3 minutos | Máximo 1 duda menor. | El usuario solicita los tiquetes correctamente. |
| E4 | Ingresar al código QR | Buscar y abrir su código QR. | Si encuentra fácilmente el QR y entiende su función. | 2 minutos | Ningún error crítico. | El usuario llega al código QR y sabe que sirve para validar el consumo. |
| E5 | Ver valor debido | Entrar al estado de cuenta y revisar cuánto debe. | Si la información de deuda es clara. | 2 minutos | Máximo 1 duda sobre el valor mostrado. | El usuario encuentra el valor pendiente. |
| E6 | Aprobar un pago realizado | Revisar un pago realizado y aprobarlo o confirmarlo. | Si entiende el flujo de aprobación de pagos. | 3 minutos | Máximo 1 duda sobre el botón de aprobación. | El usuario aprueba o confirma el pago correctamente. |
| E7 | Mencionar aspectos importantes de la página principal | Decir qué elementos de la página principal le parecen más importantes. | Qué información considera útil el usuario. | 2 minutos | No aplica, porque es una respuesta verbal. | El usuario identifica elementos importantes y explica por qué. |
| E8 | Consultar y editar perfil | Entrar al perfil, revisar su información y editar un dato. | Si el perfil es fácil de encontrar y modificar. | 3 minutos | Máximo 1 error de edición corregido. | El usuario consulta y edita su perfil correctamente. |
| E9 | Cerrar sesión | Salir de la aplicación. | Si la opción de cerrar sesión es clara. | 1 minuto | Ningún error crítico. | El usuario cierra sesión sin problema. |

### 6.3 Prueba del rol Restaurante

En esta parte se quiere revisar si el usuario restaurante puede validar consumos con el código QR y consultar la información básica del día.

| ID | Tarea | Qué se le va a pedir al usuario | Qué se quiere observar | Tiempo esperado | Errores aceptables | Cuándo se considera exitosa |
|---|---|---|---|---:|---|---|
| R1 | Iniciar sesión como restaurante | Ingresar a la aplicación con el usuario restaurante. | Si el inicio de sesión es claro y llega al panel correcto. | 2 minutos | Ningún error crítico. | El usuario entra correctamente al panel del restaurante. |
| R2 | Escanear QR válido | Escanear el código QR de un empleado. | Si el proceso de escaneo es claro y rápido. | 2 minutos | Ningún error crítico. | El sistema valida correctamente el consumo. |
| R3 | Escanear nuevamente el mismo QR | Escanear otra vez el mismo código QR para ver qué pasa. | Si el sistema muestra un mensaje claro cuando el QR ya fue usado o no es válido. | 2 minutos | El usuario puede dudar, pero debe entender el mensaje final. | El usuario entiende que el consumo no se puede registrar dos veces. |
| R4 | Revisar consumos del día | Consultar los consumos registrados durante el día. | Si puede encontrar el historial o listado de consumos. | 2 minutos | Máximo 1 duda de navegación. | El usuario encuentra los consumos del día y entiende la información. |
| R5 | Consultar perfil | Entrar a la sección de perfil y revisar su información. | Si el perfil es fácil de encontrar. | 2 minutos | Máximo 1 duda menor. | El usuario accede a su información correctamente. |
| R6 | Cerrar sesión | Salir de la aplicación. | Si la opción de cerrar sesión es visible. | 1 minuto | Ningún error crítico. | El usuario cierra sesión correctamente. |

### (Nota: para mas informacion sobre las pruebas realizadas se recomienda revisar el backlog con cada una de las pruebas realizadas con los screenshots de como se ve el caso a probar)

## 7. Datos que se deben tomar en cada tarea

Para cada tarea se debe registrar la siguiente información:

| Dato | Registro |
|---|---|
| Rol evaluado | Administrador / Empleado / Restaurante |
| ID de la tarea |  |
| Nombre de la tarea |  |
| ¿Terminó la tarea? | Sí / No |
| ¿Necesitó ayuda? | Sí / No |
| Tiempo aproximado |  |
| Errores observados |  |
| Comentarios del usuario |  |
| Dudas o confusiones |  |
| Evidencia tomada | Foto / Captura / Video |
| Observaciones del evaluador |  |

## 8. Evidencias que se deben tomar

### 8.1 Administrador

Se deben tomar capturas o fotos de:

- Inicio de sesión como administrador.
- Usuario desactivado.
- Usuario creado.
- Módulo de analítica.
- Módulo de reportes.
- PDF descargado del reporte de consumos.
- Cantidad de consumos de un empleado.
- Valor que debe un empleado en “Registrar Pago”.
- Solicitudes pendientes de tiquetes.
- Configuración de tiquetes en inventario.
- Panel general antes o después de agregar más tiquetes.
- Cierre de sesión del administrador.

### 8.2 Empleado

Se deben tomar capturas o fotos de:

- Inicio de sesión como empleado.
- Página principal del empleado.
- Solicitud de tiquetes.
- Código QR.
- Estado de cuenta con el valor debido.
- Aprobación de pago.
- Página principal mientras el usuario menciona los aspectos importantes.
- Perfil consultado o editado.
- Cierre de sesión.

### 8.3 Restaurante

Se deben tomar capturas o fotos de:

- Inicio de sesión como restaurante.
- Escaneo exitoso del código QR.
- Mensaje cuando se escanea nuevamente el mismo QR.
- Consumos del día.
- Perfil del restaurante.
- Cierre de sesión.

## 9. Preguntas antes de iniciar la prueba

Antes de comenzar las tareas, se le pueden hacer estas preguntas al usuario:

1. ¿Has usado antes una aplicación parecida para gestionar almuerzos, pagos o solicitudes?
2. ¿Qué esperarías encontrar en una página principal de este tipo de sistema?
3. ¿Qué tan fácil crees que debería ser solicitar o validar un tiquete?
4. ¿Qué información considerarías importante ver en tu rol?
5. ¿Hay alguna parte de este tipo de sistemas que normalmente te genere dudas?

## 10. Preguntas asociadas a las tareas

Además de observar la ejecución de cada tarea, se harán algunas preguntas cortas para entender mejor la percepción del usuario.

### 10.1 Preguntas para el administrador

| Tarea | Pregunta |
|---|---|
| A1 | ¿El inicio de sesión como administrador fue fácil de realizar? |
| A2 | ¿Fue claro para ti cómo desactivar un usuario? |
| A3 | ¿Los campos para crear el usuario fueron fáciles de entender? |
| A4 | ¿Qué información de analítica te parece más útil? |
| A5 | ¿Los reportes estaban en un lugar fácil de encontrar? |
| A6 | ¿La opción para descargar el PDF fue clara? |
| A7 | ¿Fue fácil encontrar los consumos de un empleado? |
| A8 | ¿El valor que debe el empleado se entiende claramente? |
| A9 | ¿Fue fácil encontrar las solicitudes pendientes? |
| A10 | ¿La sección de inventario te permite entender cómo se configuran los tiquetes? |
| A11 | ¿Fue claro que la cantidad de tiquetes se actualizó en el panel general? |
| A12 | ¿La opción de cerrar sesión fue fácil de ubicar? |

### 10.2 Preguntas para el empleado

| Tarea | Pregunta |
|---|---|
| E1 | ¿El inicio de sesión fue fácil de realizar? |
| E2 | ¿Qué fue lo primero que entendiste al ver la página principal? |
| E3 | ¿Fue claro cómo solicitar tiquetes? |
| E4 | ¿El código QR fue fácil de encontrar? |
| E5 | ¿El valor debido se entiende claramente? |
| E6 | ¿Fue claro cómo aprobar el pago realizado? |
| E7 | ¿Qué elementos de la página principal consideras más importantes? |
| E8 | ¿Fue fácil encontrar y editar tu perfil? |
| E9 | ¿La opción de cerrar sesión fue fácil de ubicar? |

### 10.3 Preguntas para el restaurante

| Tarea | Pregunta |
|---|---|
| R1 | ¿El inicio de sesión como restaurante fue claro? |
| R2 | ¿El proceso de escanear el QR fue fácil? |
| R3 | ¿El mensaje de QR inválido o repetido fue fácil de entender? |
| R4 | ¿Fue fácil encontrar los consumos del día? |
| R5 | ¿La información del perfil fue clara? |
| R6 | ¿La opción de cerrar sesión fue fácil de encontrar? |

## 11. Preguntas finales al usuario

Al terminar todas las tareas, se le pueden hacer estas preguntas al usuario:

1. ¿Qué tan fácil te pareció usar la aplicación?
2. ¿Qué parte te generó más duda?
3. ¿Qué tarea te pareció más fácil?
4. ¿Qué tarea te pareció más difícil?
5. ¿La información que muestra la aplicación es clara?
6. ¿Qué cambiarías o mejorarías de la aplicación?
7. ¿Usarías esta aplicación en un contexto real?
8. ¿Sientes que la aplicación ayuda a organizar mejor el proceso de almuerzos?
9. ¿Hubo alguna opción que esperabas encontrar en otro lugar?
10. ¿Qué fue lo que más te gustó de la aplicación?

## 12. Criterios para analizar los resultados

Después de realizar las pruebas, se van a revisar los resultados teniendo en cuenta:

- Tareas que el usuario completó sin ayuda.
- Tareas que necesitó ayuda para completar.
- Tareas que no logró completar.
- Errores repetidos durante la navegación.
- Comentarios del usuario.
- Partes donde el usuario se demoró más de lo esperado.
- Funciones que fueron fáciles de entender.
- Funciones que generaron confusión.

Con esta información se podrán identificar mejoras para la aplicación LunchFlow.
