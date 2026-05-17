## Finanzas
### Presupuesto Pre-Operación

| RUBROS                                   | UNIDAD  | COSTO UNITARIO | CANTIDAD               | SUBTOTAL     |
|------------------------------------------|--------|----------------|------------------------|--------------|
| PERSONAL (Desarrolladores)               | Mes    | $700.000     | 4 personas x 2 meses   | $5.600.000   |
| EQUIPOS (uso de laptops)                 | Unidad | $0             | 3                      | $0           |
| LICENCIAS / ACTIVOS DIGITALES            | Mes    | $0      | 2 meses                | $0     |
| TRANSPORTE                               | Mes    | $100.000       | 2 meses                | $200.000     |
| REGISTRO DE PROPIEDAD INTELECTUAL        | Único  | $150.000       | 1                      | $150.000     |
| PUBLICIDAD                               | Único  | $100.000       | 1                      | $100.000     |
| **TOTAL**                                |        |                |                        | **$5.950.000** |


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

----

# Protocolo de Pruebas de Usabilidad de LunchFlow

## 1. Identificación del documento

- **Proyecto:** `Proyecto2_EAFIT`
- **Producto evaluado:** `LunchFlow`
- **Organización de referencia:** `UDP Soporte`
- **Tipo de documento:** Protocolo académico de pruebas de usabilidad
- **Versión:** `1.0`
- **Fecha:** `13 de mayo de 2026`

## 2. Contexto del proyecto

`LunchFlow` es una aplicación web desarrollada para digitalizar el proceso de gestión de almuerzos corporativos en `UDP Soporte`. En el proceso actual, la empresa entrega tiquetes físicos a sus empleados a cambio de un valor determinado por el administrador. Dichos tiquetes son utilizados posteriormente para reclamar el almuerzo.

La solución propuesta busca reemplazar ese flujo físico por un sistema digital que permita solicitar, administrar, validar y registrar el uso de los almuerzos mediante la aplicación. Para ello, la plataforma articula tres perfiles de usuario:

- `Administrador`: gestiona personal, solicitudes, inventario, pagos, reportes y analíticas.
- `Empleado`: solicita tiquetes, consulta su estado de cuenta, visualiza su código QR y registra o confirma pagos.
- `Restaurante`: valida consumos por medio del escaneo del código QR del empleado y consulta el historial de consumos.

## 3. Planteamiento del problema

El uso de tiquetes físicos implica fricciones operativas como pérdida de comprobantes, dificultades de trazabilidad, procesos manuales para el control de pagos, validaciones lentas en el punto de consumo y poca visibilidad sobre el inventario y el uso real del beneficio. En consecuencia, se requiere verificar si `LunchFlow` permite a los usuarios ejecutar sus tareas de manera efectiva, eficiente y satisfactoria, reduciendo la dependencia del proceso manual previo.

## 4. Justificación de la prueba

La prueba de usabilidad se plantea para determinar si la solución digital responde adecuadamente a las necesidades operativas de `UDP Soporte`, especialmente en los perfiles con mayor impacto en el proceso:

- `Administrador`, como responsable de la gestión del beneficio.
- `Empleado`, como usuario directo del sistema para solicitar y consumir almuerzos.
- `Restaurante`, como actor operativo encargado de validar el consumo.

Dado que la prueba contará con participantes reales para los perfiles de administrador y empleado, los hallazgos tendrán valor práctico para validar la adopción de la solución en un contexto cercano al uso real.

## 5. Objetivos

### 5.1 Objetivo general

Evaluar la usabilidad de `LunchFlow` en el contexto operativo de `UDP Soporte`, verificando si los usuarios de los perfiles administrador, empleado y restaurante pueden completar las funcionalidades de la plataforma de forma comprensible, eficiente y satisfactoria.

### 5.2 Objetivos específicos

- Verificar si el administrador comprende y ejecuta correctamente las funciones de gestión integral del beneficio de almuerzo.
- Verificar si el empleado puede solicitar, consultar y utilizar sus tiquetes sin apoyo constante del evaluador.
- Verificar si el usuario del restaurante puede validar consumos rápidamente y sin errores críticos.
- Identificar puntos de fricción, ambigüedad o carga cognitiva en las interfaces.
- Detectar oportunidades de mejora relacionadas con navegación, terminología, retroalimentación del sistema y prevención de errores.

## 6. Preguntas de investigación

- ¿Los usuarios entienden la lógica general del sistema sin entrenamiento extenso?
- ¿Las funcionalidades principales son fáciles de encontrar para cada rol?
- ¿Los participantes completan las tareas críticas sin errores graves?
- ¿La plataforma comunica con claridad el estado de las operaciones realizadas?
- ¿La experiencia digital mejora o complica el flujo que antes se hacía con tiquetes físicos?

## 7. Alcance de la evaluación

La evaluación cubrirá las funcionalidades completas visibles para cada rol dentro de la aplicación, priorizando el flujo operativo real del negocio.

### 7.1 Alcance por rol

- `Administrador`
  - Acceso y comprensión del panel general.
  - Revisión y gestión de solicitudes.
  - Gestión de inventario mensual.
  - Registro de pagos manuales.
  - Consulta y exportación de reportes.
  - Revisión de analíticas.
  - Gestión de personal.
  - Consulta del historial de consumos y edición de registros.
  - Consulta y edición del perfil.

- `Empleado`
  - Acceso al panel principal.
  - Visualización del código QR personal.
  - Solicitud de tiquetes.
  - Consulta del estado de cuenta.
  - Registro y confirmación de pagos.
  - Consulta y edición del perfil.

- `Restaurante`
  - Acceso al panel de validación.
  - Escaneo y validación de códigos QR.
  - Revisión de historial de consumos.
  - Consulta del perfil.

### 7.2 Fuera de alcance

- Evaluación de rendimiento técnico a nivel de infraestructura.
- Pruebas de seguridad, penetración o robustez del backend.
- Validación estadística de gran escala con múltiples participantes por rol.

## 8. Participantes

La muestra propuesta corresponde a una evaluación cualitativa, moderada y orientada a detección de problemas de usabilidad.

| Rol | Tipo de participante | Cantidad estimada | Relación con el contexto real |
|---|---|---:|---|
| Administrador | Administrador real de Gestión Humana de `UDP Soporte` | 1 | Alta |
| Empleado | Empleado real de `UDP Soporte` | 1 | Alta |
| Restaurante | Usuario sustituto con perfil operativo básico | 1 | Media |

## 9. Tipo de prueba

La evaluación se plantea como una prueba de usabilidad:

- `Moderada`, porque habrá acompañamiento del evaluador.
- `Basada en tareas`, porque se observará la ejecución de acciones concretas.
- `Formativa`, porque el propósito principal es descubrir mejoras antes de consolidar el producto.
- `Cualitativa con apoyo cuantitativo`, porque se registrarán observaciones, errores, tiempos y percepción subjetiva.

## 10. Variables y métricas de evaluación

Se evaluarán tres dimensiones clásicas de usabilidad:

### 10.1 Eficacia

Capacidad del usuario para completar cada tarea correctamente.

Indicadores:

- Tarea completada sin ayuda.
- Tarea completada con ayuda.
- Tarea no completada.
- Número de errores por tarea.

### 10.2 Eficiencia

Relación entre el resultado logrado y el esfuerzo requerido.

Indicadores:

- Tiempo de ejecución por tarea.
- Número de clics, intentos o pasos innecesarios.
- Retrocesos o desvíos durante la navegación.

### 10.3 Satisfacción

Percepción subjetiva del usuario sobre facilidad, confianza y claridad.

Indicadores:

- Nivel de satisfacción general.
- Dificultad percibida por tarea.
- Comentarios espontáneos del participante.
- Respuestas al cuestionario posterior.

## 11. Entorno y recursos de prueba

### 11.1 Entorno

- Aplicación desplegada o ejecutándose en un entorno estable de prueba.
- Base de datos con usuarios y datos precargados.
- Navegador web actualizado.
- Dispositivo con cámara para el flujo de restaurante.

### 11.2 Recursos

- Guion del moderador.
- Formato de consentimiento, si la institución lo exige.
- Formato de observación de tareas.
- Cuestionario posterior a la prueba.
- Cronómetro o herramienta de medición de tiempos.
- Registro de pantalla o notas detalladas del evaluador.

## 12. Datos previos requeridos

Antes de ejecutar la prueba, el sistema deberá estar preparado con:

- Un usuario administrador activo.
- Un usuario empleado activo con datos de perfil completos.
- Un usuario restaurante activo.
- Inventario mensual configurado.
- Datos de ejemplo para solicitudes, pagos y consumos.
- Al menos un escenario con saldo pendiente.
- Al menos un pago pendiente de confirmación para el empleado.
- Un código QR válido para pruebas de validación.

## 13. Metodología de ejecución

### 13.1 Fases de la sesión

1. Introducción y contextualización.
2. Explicación breve del propósito de la prueba.
3. Solicitud de consentimiento para observación y toma de notas.
4. Ejecución de tareas por rol.
5. Entrevista breve posterior.
6. Consolidación de hallazgos.

### 13.2 Instrucciones al participante

Se le pedirá al participante:

- Realizar las tareas como lo haría normalmente.
- Pensar en voz alta cuando sea posible.
- Expresar dudas, expectativas o frustraciones.
- Intentar resolver por sí mismo antes de pedir ayuda.

### 13.3 Rol del moderador

El moderador deberá:

- Presentar la actividad sin sesgar al usuario.
- Evitar enseñar la ruta correcta de antemano.
- Registrar dudas, errores, comentarios y tiempos.
- Intervenir solo cuando la tarea esté completamente bloqueada o el participante solicite ayuda.

## 14. Escenarios y tareas de prueba

Las tareas definidas para la prueba de usabilidad buscan evaluar los flujos principales de la aplicación `LunchFlow` según cada perfil de usuario: administrador, empleado y restaurante.

Durante la prueba, cada participante deberá ejecutar una serie de tareas representativas de su rol dentro del sistema. El evaluador observará la forma en que el usuario navega por la interfaz, identifica las opciones disponibles, interpreta la información presentada y completa las acciones solicitadas.

El objetivo no es evaluar el desempeño del participante, sino identificar si la aplicación permite realizar las tareas de manera clara, eficiente y satisfactoria.

---

## 14.1 Protocolo de tareas para el Administrador

**Perfil evaluado:** Usuario encargado de la administración general del beneficio de almuerzos dentro de la organización.

**Objetivo del rol:** Verificar si el administrador puede gestionar usuarios, solicitudes, pagos, inventario, reportes y analíticas de forma comprensible y eficiente.

| ID | Tarea | Descripción de la tarea solicitada | Objetivo de evaluación | Criterio de éxito |
|---|---|---|---|---|
| A1 | Desactivar un usuario | Se le solicitará al participante ingresar al módulo de usuarios, buscar un usuario registrado y cambiar su estado para dejarlo inactivo. | Evaluar si el administrador comprende el flujo de gestión de usuarios y diferencia correctamente entre editar, eliminar o desactivar. | El participante logra ubicar al usuario, cambiar su estado y verificar que quedó desactivado. |
| A2 | Crear un usuario | Se le solicitará al participante crear un nuevo usuario en el sistema, diligenciando los campos requeridos y asignando el rol correspondiente. | Evaluar la claridad del formulario de creación de usuarios, la comprensión de los campos y la asignación de roles. | El participante crea el usuario correctamente y entiende la confirmación del sistema. |
| A3 | Ir al módulo de analítica y revisarlo | Se le pedirá al participante ingresar al módulo de analítica y revisar la información presentada en el panel. | Evaluar si el administrador puede encontrar el módulo de analíticas e interpretar los indicadores principales. | El participante accede al módulo y explica de manera general qué información observa. |
| A4 | Ir al módulo de reportes y revisar la información | Se le solicitará al participante ingresar al módulo de reportes, revisar la información disponible y reconocer los tipos de reportes presentados. | Evaluar la facilidad de acceso al módulo de reportes y la comprensión de la información mostrada. | El participante encuentra el módulo, identifica los reportes disponibles y entiende su propósito. |
| A5 | Descargar un PDF de los reportes de consumo | Se le pedirá al participante generar o descargar un reporte de consumos en formato PDF. | Evaluar la claridad del flujo de exportación de información y la visibilidad de la acción de descarga. | El participante descarga correctamente el PDF del reporte de consumos. |
| A6 | Ver la cantidad de consumos que tiene un empleado | Se le solicitará al participante consultar cuántos consumos tiene registrado un empleado específico. | Evaluar si el administrador puede consultar información individual de consumo de un empleado. | El participante ubica al empleado y encuentra la cantidad de consumos registrada. |
| A7 | Ir a “Registrar Pago” y ver cuánto debe un empleado | Se le pedirá al participante ingresar a la opción de registrar pago y consultar el valor pendiente de un empleado. | Evaluar si el administrador puede encontrar la deuda de un empleado dentro del flujo de pagos. | El participante identifica correctamente cuánto debe el empleado. |
| A8 | Buscar las solicitudes pendientes de tiquetes | Se le solicitará al participante encontrar las solicitudes de tiquetes que están pendientes de revisión. | Evaluar la visibilidad del flujo de solicitudes y la comprensión de los estados de cada solicitud. | El participante encuentra las solicitudes pendientes y comprende su estado. |
| A9 | Ver cómo configurar los tiquetes en la sección de inventario | Se le pedirá al participante ingresar al módulo de inventario y revisar cómo se configuran los tiquetes disponibles. | Evaluar si el administrador entiende la sección de inventario y los parámetros relacionados con la disponibilidad de tiquetes. | El participante identifica la configuración de tiquetes y comprende qué valores puede modificar. |
| A10 | Agregar una cantidad adicional de tiquetes y verificar la actualización en el panel general | Se le solicitará al participante aumentar la cantidad de tiquetes disponibles y luego verificar que el cambio se refleje en el panel general. | Evaluar la consistencia entre la configuración de inventario y la información mostrada en el panel principal. | El participante agrega tiquetes correctamente y confirma que la cantidad se actualiza en el panel general. |

---

## 14.2 Protocolo de tareas para el Empleado

**Perfil evaluado:** Usuario beneficiario del servicio de almuerzos corporativos.

**Objetivo del rol:** Verificar si el empleado puede iniciar sesión, comprender su página principal, solicitar tiquetes, consultar su código QR, revisar su estado de cuenta, aprobar pagos y gestionar su perfil.

| ID | Tarea | Descripción de la tarea solicitada | Objetivo de evaluación | Criterio de éxito |
|---|---|---|---|---|
| E1 | Iniciar sesión como empleado | Se le solicitará al participante ingresar a la aplicación utilizando las credenciales de un usuario empleado. | Evaluar si el acceso al sistema es claro y si el usuario reconoce que ingresó con el rol correcto. | El participante inicia sesión correctamente y llega a la página principal de empleado. |
| E2 | Explicar qué puede ver y hacer en la página de inicio | Se le pedirá al participante observar la página principal y describir qué opciones, datos o acciones identifica. | Evaluar la comprensión inicial del dashboard del empleado y la claridad de las opciones disponibles. | El participante identifica las funciones principales de la página de inicio. |
| E3 | Solicitar tiquetes | Se le solicitará al participante realizar una solicitud de tiquetes de almuerzo. | Evaluar la claridad del flujo de solicitud y la facilidad para completar la acción. | El participante solicita tiquetes correctamente y entiende la confirmación del sistema. |
| E4 | Ingresar a su código QR | Se le pedirá al participante buscar y abrir su código QR personal. | Evaluar la encontrabilidad del QR como recurso central para validar el consumo. | El participante encuentra el código QR y comprende para qué sirve. |
| E5 | Ver el valor debido en estado de cuenta | Se le solicitará al participante consultar su estado de cuenta e identificar el valor que debe. | Evaluar si la información financiera es visible, clara y comprensible para el empleado. | El participante encuentra el estado de cuenta e identifica el valor pendiente. |
| E6 | Aprobar un pago realizado | Se le pedirá al participante revisar un pago pendiente y aprobarlo o confirmarlo según el flujo disponible. | Evaluar la claridad del proceso de aprobación o confirmación de pagos desde el perfil empleado. | El participante aprueba o confirma el pago correctamente. |
| E7 | Identificar los aspectos más importantes de la página principal | Se le pedirá al participante mencionar cuáles elementos de la página principal considera más importantes para su uso diario. | Evaluar la percepción de utilidad de los elementos del dashboard y la relevancia de la información mostrada. | El participante identifica elementos relevantes y justifica su importancia. |
| E8 | Consultar y editar su perfil | Se le solicitará al participante ingresar a su perfil, revisar su información y modificar un dato permitido. | Evaluar la facilidad para acceder al perfil y actualizar información personal. | El participante consulta y edita su perfil correctamente. |
| E9 | Cerrar sesión | Se le pedirá al participante finalizar su sesión en la aplicación. | Evaluar si el cierre de sesión es visible y comprensible. | El participante cierra sesión sin dificultad. |

---

## 14.3 Protocolo de tareas para el Restaurante

**Perfil evaluado:** Usuario encargado de validar los consumos de almuerzo en el restaurante.

**Objetivo del rol:** Verificar si el usuario restaurante puede iniciar sesión, escanear códigos QR, interpretar validaciones válidas e inválidas, consultar consumos del día, revisar su perfil y cerrar sesión.

| ID | Tarea | Descripción de la tarea solicitada | Objetivo de evaluación | Criterio de éxito |
|---|---|---|---|---|
| R1 | Iniciar sesión como restaurante | Se le solicitará al participante ingresar a la aplicación utilizando las credenciales del perfil restaurante. | Evaluar si el acceso al sistema es claro y si el usuario reconoce la pantalla principal de validación. | El participante inicia sesión correctamente y llega al panel del restaurante. |
| R2 | Escanear el código QR de un empleado | Se le pedirá al participante escanear un código QR válido perteneciente a un empleado. | Evaluar la facilidad del flujo de validación de consumo mediante QR. | El participante escanea el código y valida correctamente el consumo. |
| R3 | Escanear nuevamente el mismo QR para generar un caso inválido | Se le solicitará al participante escanear nuevamente el código QR ya utilizado. | Evaluar cómo comunica el sistema los errores o casos inválidos, y si el usuario entiende que el consumo no puede repetirse. | El participante comprende el mensaje de error o invalidez mostrado por el sistema. |
| R4 | Revisar los consumos del día actual | Se le pedirá al participante consultar el historial o listado de consumos registrados durante el día. | Evaluar si el restaurante puede verificar la trazabilidad de los consumos realizados. | El participante encuentra los consumos del día y comprende la información presentada. |
| R5 | Consultar su información en el perfil | Se le solicitará al participante ingresar a la sección de perfil y revisar la información del usuario restaurante. | Evaluar la consistencia del acceso al perfil y la claridad de la información mostrada. | El participante accede al perfil y reconoce su información. |
| R6 | Cerrar sesión | Se le pedirá al participante finalizar su sesión en la aplicación. | Evaluar si el cierre de sesión es visible y fácil de ejecutar. | El participante cierra sesión correctamente. |

---

## 15. Criterios de observación por tarea

En cada tarea se deberán registrar los siguientes elementos:

- Tiempo de inicio.
- Tiempo de finalización.
- Tiempo total aproximado.
- Resultado de la tarea.
- Errores cometidos.
- Solicitudes de ayuda.
- Comentarios verbales del participante.
- Señales de duda, frustración o confianza.
- Evidencia visual, como captura de pantalla, fotografía o registro de pantalla.
- Severidad del hallazgo, si se identifica algún problema.

La clasificación del resultado será:

- `Éxito sin ayuda`: el participante completa la tarea correctamente sin intervención del evaluador.
- `Éxito con ayuda`: el participante completa la tarea, pero requiere orientación o aclaración.
- `Fracaso`: el participante no logra completar la tarea o abandona el flujo.

---

## 16. Formato sugerido de registro por tarea

Este formato se diligenciará para cada tarea ejecutada durante la prueba.

| Campo | Registro |
|---|---|
| Rol evaluado |  |
| ID de la tarea |  |
| Nombre de la tarea |  |
| Participante |  |
| Hora de inicio |  |
| Hora de finalización |  |
| Tiempo total |  |
| Resultado | Éxito sin ayuda / Éxito con ayuda / Fracaso |
| ¿Solicitó ayuda? | Sí / No |
| Errores observados |  |
| Comentarios textuales del participante |  |
| Dudas o señales de confusión |  |
| Evidencia tomada | Foto / Captura / Video / Ninguna |
| Severidad del hallazgo | Bajo / Medio / Alto / Crítico |
| Observaciones del evaluador |  |

---

## 17. Evidencias esperadas por rol

### Administrador

Se recomienda tomar evidencia visual de:

- Usuario desactivado.
- Formulario de creación de usuario.
- Módulo de analítica.
- Módulo de reportes.
- PDF de reporte de consumos descargado.
- Consulta de consumos por empleado.
- Valor adeudado por empleado en registrar pago.
- Solicitudes pendientes de tiquetes.
- Configuración de inventario.
- Panel general antes y después de agregar tiquetes.

### Empleado

Se recomienda tomar evidencia visual de:

- Inicio de sesión como empleado.
- Página principal del empleado.
- Solicitud de tiquetes realizada.
- Código QR del empleado.
- Estado de cuenta con valor debido.
- Aprobación o confirmación de pago.
- Comentarios sobre los elementos importantes del dashboard.
- Perfil del empleado editado.
- Cierre de sesión.

### Restaurante

Se recomienda tomar evidencia visual de:

- Inicio de sesión como restaurante.
- Escaneo exitoso de QR.
- Mensaje de QR inválido o consumo repetido.
- Consumos registrados en el día.
- Perfil del restaurante.
- Cierre de sesión.

---

## 18. Cuestionario posterior sugerido

Al finalizar la ejecución de tareas, se podrá realizar una entrevista breve con las siguientes preguntas:

1. ¿Qué tan fácil o difícil le pareció usar el sistema?
2. ¿Qué parte le generó más duda?
3. ¿Qué acción le pareció más clara?
4. ¿En qué momento sintió que necesitaba ayuda?
5. ¿La información mostrada por el sistema fue clara?
6. ¿Considera que esta herramienta facilita el proceso de gestión o uso de almuerzos?
7. ¿Qué cambiaría primero de la aplicación?
8. ¿Usaría esta herramienta en un contexto real de trabajo?