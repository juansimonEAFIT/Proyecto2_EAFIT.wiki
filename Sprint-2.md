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

Las tareas se diseñan para cubrir las funcionalidades completas de cada rol en la aplicación.

### 14.1 Protocolo de tareas para el Administrador

**Perfil evaluado:** Responsable de Gestión Humana o administración del beneficio de almuerzo en `UDP Soporte`.

| ID | Tarea | Objetivo de evaluación | Criterio de éxito |
|---|---|---|---|
| A1 | Iniciar sesión y ubicar el panel administrativo | Evaluar orientación inicial y reconocimiento de navegación | El participante ingresa y reconoce las secciones principales sin ayuda |
| A2 | Revisar las solicitudes de tiquetes pendientes | Evaluar visibilidad del flujo operativo principal | El participante ubica la sección de solicitudes y entiende su estado |
| A3 | Aprobar o rechazar una solicitud | Evaluar claridad de la toma de decisiones y retroalimentación del sistema | El participante ejecuta la acción correcta y confirma el resultado |
| A4 | Consultar el inventario del mes actual | Evaluar comprensión del estado operativo del beneficio | El participante identifica cantidad disponible, inicial y reglas asociadas |
| A5 | Ajustar parámetros de inventario o aumentar existencias | Evaluar facilidad de configuración administrativa | El participante modifica el inventario correctamente sin confundir campos |
| A6 | Registrar un pago manual a un empleado | Evaluar control financiero y prevención de errores | El participante completa el registro y reconoce el cambio aplicado |
| A7 | Consultar el historial de consumos de un empleado | Evaluar descubribilidad de información histórica | El participante encuentra el historial desde la gestión administrativa |
| A8 | Editar un registro de consumo existente | Evaluar claridad de un flujo sensible y trazabilidad | El participante realiza la edición y comprende su impacto |
| A9 | Ingresar al módulo de reportes y aplicar filtros | Evaluar eficiencia de análisis operativo | El participante filtra información por criterios relevantes |
| A10 | Exportar reporte de consumos | Evaluar claridad del flujo de salida de datos | El participante genera la exportación adecuada |
| A11 | Exportar reporte de pagos | Evaluar consistencia entre filtros y resultados | El participante identifica el reporte correcto y lo exporta |
| A12 | Revisar el módulo de analíticas | Evaluar comprensión de visualizaciones e indicadores | El participante interpreta la información sin confundir métricas |
| A13 | Crear o editar un usuario del sistema | Evaluar gestión de personal y asignación de roles | El participante completa el formulario sin errores críticos |
| A14 | Cambiar el estado de un usuario | Evaluar facilidad de control de acceso operativo | El participante ubica la acción y comprende su efecto |
| A15 | Consultar y editar su perfil | Evaluar autoservicio y consistencia transversal | El participante encuentra su perfil y actualiza la información básica |
| A16 | Cerrar sesión | Evaluar finalización segura del flujo | El participante cierra sesión sin dificultad |

### 14.2 Protocolo de tareas para el Empleado

**Perfil evaluado:** Empleado beneficiario del almuerzo corporativo en `UDP Soporte`.

| ID | Tarea | Objetivo de evaluación | Criterio de éxito |
|---|---|---|---|
| E1 | Iniciar sesión y reconocer el panel principal | Evaluar comprensión inicial de la interfaz | El participante identifica sus opciones principales sin apoyo |
| E2 | Consultar su código QR personal | Evaluar encontrabilidad del recurso central de consumo | El participante llega al QR y entiende para qué sirve |
| E3 | Solicitar un tiquete de almuerzo | Evaluar claridad del flujo de solicitud | El participante completa la solicitud correctamente |
| E4 | Revisar si la solicitud quedó registrada | Evaluar feedback y percepción de control | El participante confirma que la acción fue exitosa |
| E5 | Consultar su estado de cuenta | Evaluar legibilidad de saldos, deudas y contexto financiero | El participante comprende cuánto debe o cuál es su situación |
| E6 | Registrar un pago | Evaluar facilidad del flujo de reporte de pago | El participante registra el pago sin confusión |
| E7 | Confirmar un pago pendiente, si aplica | Evaluar claridad del proceso de validación por parte del empleado | El participante identifica cuándo y cómo confirmar |
| E8 | Consultar información relevante en el dashboard | Evaluar utilidad de indicadores rápidos | El participante comprende el resumen de su actividad |
| E9 | Consultar y editar su perfil | Evaluar control sobre su información personal | El participante encuentra y actualiza sus datos básicos |
| E10 | Cerrar sesión | Evaluar cierre correcto del flujo | El participante cierra sesión sin problema |

### 14.3 Protocolo de tareas para el Restaurante

**Perfil evaluado:** Usuario encargado de validar el almuerzo en el punto de consumo.

| ID | Tarea | Objetivo de evaluación | Criterio de éxito |
|---|---|---|---|
| R1 | Iniciar sesión y reconocer la pantalla de validación | Evaluar orientación inmediata en un flujo operativo rápido | El participante identifica sin dudas la función principal |
| R2 | Escanear un código QR válido | Evaluar velocidad, claridad y confianza en la validación | El participante valida el consumo correctamente |
| R3 | Intentar procesar un caso inválido o confuso | Evaluar manejo de errores y mensajes del sistema | El participante comprende el mensaje y la acción a seguir |
| R4 | Revisar el historial de consumos del día | Evaluar trazabilidad del trabajo realizado | El participante ubica el historial y comprende la información |
| R5 | Consultar su perfil | Evaluar consistencia del sistema entre módulos | El participante accede al perfil sin dificultad |
| R6 | Cerrar sesión | Evaluar finalización segura del flujo | El participante cierra sesión correctamente |

## 15. Criterios de observación por tarea

En cada tarea se deberán registrar los siguientes elementos:

- Tiempo de inicio y finalización.
- Resultado de la tarea.
- Errores cometidos.
- Solicitudes de ayuda.
- Comentarios verbales del participante.
- Señales de duda, frustración o confianza.

Se recomienda clasificar el resultado de cada tarea así:

- `Éxito sin ayuda`
- `Éxito con ayuda`
- `Fracaso`

## 16. Escala de severidad para hallazgos

Los problemas detectados podrán clasificarse con la siguiente escala:

| Nivel | Descripción |
|---|---|
| 1. Bajo | Molestia menor que no impide completar la tarea |
| 2. Medio | Genera demora, dudas o pasos innecesarios |
| 3. Alto | Compromete seriamente la comprensión o produce errores relevantes |
| 4. Crítico | Impide completar una tarea clave o genera riesgo operativo |

## 17. Instrumentos de recolección

### 17.1 Formato de observación

Para cada participante se debe diligenciar una matriz con:

- Rol del participante.
- Tarea ejecutada.
- Tiempo.
- Resultado.
- Error observado.
- Comentario textual.
- Severidad del hallazgo.

### 17.2 Cuestionario posterior sugerido

Se puede aplicar al finalizar una entrevista breve con preguntas como:

1. ¿Qué tan fácil o difícil le pareció usar el sistema?
2. ¿Qué parte le generó más duda?
3. ¿Qué acción le pareció más clara?
4. ¿En qué momento sintió que necesitaba ayuda?
5. ¿Considera que este sistema mejora el proceso actual con tiquetes físicos?
6. ¿Usaría esta herramienta en su trabajo diario?
7. ¿Qué cambiaría primero de la aplicación?

## 18. Criterios de éxito global de la prueba

Se considerará que la prueba ofrece resultados favorables si:

- La mayoría de tareas críticas por rol se completan sin ayuda.
- Los errores críticos son escasos o inexistentes.
- Los participantes comprenden la lógica general del sistema.
- La percepción global del cambio de tiquete físico a digital es positiva.
- Los hallazgos encontrados son abordables mediante ajustes de interfaz o flujo.

## 19. Riesgos metodológicos

- El tamaño de muestra es reducido, por lo cual los hallazgos no deben interpretarse como resultados estadísticos generalizables.
- El participante del restaurante no pertenece al contexto real de `UDP Soporte`, por lo que sus hallazgos deben leerse con énfasis en interacción y no tanto en adecuación organizacional.
- Si los participantes ya conocen parcialmente el sistema, puede existir sesgo por familiaridad.

## 20. Consideraciones éticas

- Informar a cada participante el propósito de la prueba.
- Aclarar que se evalúa el sistema y no el desempeño de la persona.
- Solicitar autorización si se va a grabar audio, video o pantalla.
- Proteger datos personales y resultados individuales.

## 21. Estructura sugerida para el informe de resultados

Después de aplicar el protocolo, el informe final puede organizarse así:

1. Introducción.
2. Objetivo de la prueba.
3. Perfil de participantes.
4. Metodología.
5. Resultados por rol.
6. Hallazgos priorizados.
7. Recomendaciones de mejora.
8. Conclusiones.

## 22. Conclusión del protocolo

El presente protocolo permite evaluar de manera estructurada la usabilidad de `LunchFlow` en el contexto de `UDP Soporte`, con énfasis en la transición desde un modelo físico de tiquetes hacia un flujo digital integral. Su diseño prioriza la cobertura funcional por rol, la observación de tareas críticas del negocio y la generación de evidencia útil para iteraciones posteriores del sistema.
