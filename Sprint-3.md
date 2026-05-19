# Caso de negocio 
## Sección 6. Viabilidad del Proyecto

### Análisis

A partir de la información presentada en el caso de negocio, se puede establecer que el proyecto **LunchFlow es viable desde el punto de vista técnico, operativo y funcional**, ya que responde a una necesidad concreta de la organización: mejorar la gestión del servicio de almuerzos corporativos, actualmente apoyada en procesos manuales, registros en Excel y validaciones presenciales.

Desde la perspectiva técnica, el proyecto es viable porque las funcionalidades propuestas corresponden al alcance de una aplicación web tipo MVP. El sistema puede ser desarrollado con tecnologías accesibles, herramientas de bajo costo y una infraestructura básica en la nube. Además, el equipo cuenta con una distribución de roles que permite cubrir aspectos funcionales, técnicos, de diseño, gestión del producto y organización del trabajo.

El sistema contempla funcionalidades esenciales como autenticación por roles, gestión de empleados y restaurantes, generación de códigos QR, registro automático de consumos, consulta de saldos, control de pagos, reportes, inventario y visualización de métricas básicas. Estas funcionalidades son alcanzables dentro del contexto académico del proyecto y permiten construir una solución funcional para validar el proceso propuesto.

Desde la perspectiva operativa, LunchFlow es viable porque permite centralizar la información del servicio de almuerzos en una sola plataforma. Esto reduce la dependencia de registros manuales, disminuye la posibilidad de errores, facilita el seguimiento de consumos y pagos, y mejora la trazabilidad de la información. Además, cada tipo de usuario interactúa con el sistema según sus responsabilidades: el empleado consulta su información, el restaurante registra consumos y el administrador gestiona usuarios, pagos, inventario y reportes.

La viabilidad del proyecto también depende de la calidad de la experiencia de usuario. Por esta razón, el sistema debe priorizar flujos claros, navegación sencilla, mensajes comprensibles y diseño responsive para que pueda ser utilizado correctamente desde computadores, celulares o tablets. Las pruebas de usabilidad son fundamentales para validar que los usuarios puedan completar tareas críticas como iniciar sesión, consultar el código QR, registrar un consumo, revisar saldos y generar reportes sin confusión.

En cuanto al presupuesto, se mantiene el valor de pre-operación estimado en **$5.950.000**. Este valor es adecuado para el contexto del proyecto, considerando que el desarrollo es realizado por estudiantes, se utilizan equipos propios y se priorizan herramientas gratuitas o de bajo costo. Sin embargo, la viabilidad del proyecto no se fundamenta únicamente en el presupuesto, sino principalmente en que la solución sea funcional, usable y coherente con la necesidad identificada.

Para que el proyecto pueda llevarse a un escenario real, se requiere finalizar las funcionalidades principales del MVP, realizar ajustes derivados de las pruebas de usabilidad, desplegar la aplicación en una nube pública, documentar el proceso de uso y despliegue, y garantizar que la información registrada en el sistema sea confiable y consistente.

### Conclusión

Con base en el análisis realizado, se concluye que **LunchFlow es un proyecto viable**, especialmente por su pertinencia frente al problema identificado y por la posibilidad de implementar sus funcionalidades principales dentro del alcance definido.

El proyecto es técnicamente viable porque puede desarrollarse como una aplicación web con módulos claros de autenticación, gestión administrativa, registro de consumos, control de pagos, consulta de saldos, reportes e inventario. Además, el uso de códigos QR permite reemplazar los tiquetes físicos y agilizar el proceso de identificación de los empleados al momento de consumir el almuerzo.

Desde el punto de vista operativo, la solución aporta valor porque mejora el control del proceso, centraliza la información y reduce errores asociados a la gestión manual. Esto permite que los empleados tengan mayor autonomía para consultar su información, que el restaurante registre consumos de manera más rápida y que la administración cuente con datos más organizados para la toma de decisiones.

La usabilidad es un factor clave para la viabilidad del proyecto. Si los usuarios pueden realizar las tareas principales de forma clara, rápida y sin pasos innecesarios, la plataforma tendrá mayores posibilidades de adopción. Por esta razón, los resultados de las pruebas de usabilidad deben orientar los ajustes finales de la interfaz, especialmente en navegación, formularios, visualización de información y adaptación a dispositivos móviles.

En conclusión, LunchFlow debe continuar hacia su implementación final, siempre que se completen las funcionalidades definidas para el MVP, se documenten adecuadamente los procesos, se realicen los ajustes necesarios de usabilidad y se garantice la confiabilidad de los registros de consumos, pagos, saldos e inventario.

# Resultados Pruebas de Usabilidad
## Logistica Implementada

### Lugar

Las prubeas fueron realizadas dentro de la empresa, en una habitacion dedicada al consumo de alimentos la cual se encontraba desocupada en el momento de ejecutar las pruebas. Este espacio fue elegido al encontrarse apartado del entorno de trabajo que puede no resultar lo suficientemente tranquilo como para realizar las pruebas sin distracciones externas.

### Duracion

La duracion de las pruebas vario entre las 3 personas con las cuales estas fueron realizadas, esto ya que nuestro sistema cuenta con 3 roles con funcionalidades diferentes, y como cada persona fue sujeta a probar las funcionalidades de un rol distinto, la duracion de su participacion se ve sujeta a la cantidad de pruebas requeridas por su rol.

### Personas Participantes

La participacion de estas personas se dio de manera presencial dentro de la empresa, estas tres personas se dedican a [Informacion pendiente] y cada uno asumio uno de los tres roles dentro de la aplicacion: Administrador, Empleado o Restaurante.

Nombre | Rol Asumido | Imagen | Aptitud para la Prueba
| -- | -- | -- | -- |
Sebastián Atehortua | Administrador | <img width="100" height="101" alt="image" src="https://github.com/user-attachments/assets/87c6e2db-1b56-40d6-af1a-8fbe44f0088d" /> | Dentro de la empresa una de sus principales responsabilidades es gestionar a otros empleados.
Carolina Mejía | Empleado | <img width="105" height="114" alt="image" src="https://github.com/user-attachments/assets/9cd77cc6-fe43-4aba-90b1-726eace5874c" /> | No solo el ser empleado en la empresa, si no que ademas ella usa el modelo de almuerzos actual de la empresa.
Santiago Ospina | Restaurante | <img width="103" height="99" alt="image" src="https://github.com/user-attachments/assets/461aed37-824c-4f5f-b7ab-ab5417b60a73" /> | Tiene responsabilidades relacionadas a la gestion de la relacion con el restaurante externo con el cual estan actualmente aliados en su sistema de almuerzos actual.

### Equipo Utilizado

Como se especifico en el protocolo, utilizamos el siguiente equipo:

- Computador con acceso a internet.
- Navegador web actualizado.
- Aplicación LunchFlow Desplegada disponible para pruebas.
- Usuario de prueba para administrador.
- Usuario de prueba para empleado.
- Usuario de prueba para restaurante.
- Celular o cámara para tomar evidencias.
- Cronómetro para medir el tiempo aproximado de cada tarea.
- Cuaderno de registro de observaciones.

## Realizacion y Documentacion de las Pruebas

### Tareas de la Prueba del Rol Administrador

Todas las tareas de este segmento hacen parte de la prueba del rol de administrador.

#### A1: Iniciar sesión como administrador

| ID de la tarea | A1 |
|---|---|
| Nombre de la tarea | Iniciar sesión como administrador |
| ¿Terminó la tarea? | Sí |
| ¿Necesitó ayuda? | No |
| Tiempo aproximado |  |
| Errores observados |  |
| Comentarios del usuario |  |
| Dudas o confusiones |  |
| Evidencia tomada | Foto / Captura / Video |
| Observaciones del evaluador |  |

#### A2: Desactivar un usuario

| **ID de la tarea** | A2 |
|---|---|
| **Nombre de la tarea** | Desactivar un usuario |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A3: Crear un usuario

| **ID de la tarea** | A3 |
|---|---|
| **Nombre de la tarea** | Crear un usuario |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A4: Revisar analítica

| **ID de la tarea** | A4 |
|---|---|
| **Nombre de la tarea** | Revisar analítica |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A5: Revisar reportes

| **ID de la tarea** | A5 |
|---|---|
| **Nombre de la tarea** | Revisar reportes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A6: Descargar PDF de consumos

| **ID de la tarea** | A6 |
|---|---|
| **Nombre de la tarea** | Descargar PDF de consumos |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A7: Ver consumos de un empleado

| **ID de la tarea** | A7 |
|---|---|
| **Nombre de la tarea** | Ver consumos de un empleado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A8: Revisar deuda de un empleado

| **ID de la tarea** | A8 |
|---|---|
| **Nombre de la tarea** | Revisar deuda de un empleado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A9: Buscar solicitudes pendientes

| **ID de la tarea** | A9 |
|---|---|
| **Nombre de la tarea** | Buscar solicitudes pendientes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A10: Revisar configuración de inventario

| **ID de la tarea** | A10 |
|---|---|
| **Nombre de la tarea** | Revisar configuración de inventario |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A11: Agregar más tiquetes

| **ID de la tarea** | A11 |
|---|---|
| **Nombre de la tarea** | Agregar más tiquetes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### A12: Cerrar sesión

| **ID de la tarea** | A12 |
|---|---|
| **Nombre de la tarea** | Cerrar sesión |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

### Tareas de la Prueba del Rol Empleado

Todas las tareas de este segmento hacen parte de la prueba del rol de empleado.

#### E1: Iniciar sesión como empleado

| **ID de la tarea** | E1 |
|---|---|
| **Nombre de la tarea** | Iniciar sesión como empleado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E2: Explicar la página de inicio

| **ID de la tarea** | E2 |
|---|---|
| **Nombre de la tarea** | Explicar la página de inicio |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E3: Solicitar tiquetes

| **ID de la tarea** | E3 |
|---|---|
| **Nombre de la tarea** | Solicitar tiquetes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E4: Ingresar al código QR

| **ID de la tarea** | E4 |
|---|---|
| **Nombre de la tarea** | Ingresar al código QR |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E5: Ver valor debido

| **ID de la tarea** | E5 |
|---|---|
| **Nombre de la tarea** | Ver valor debido |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E6: Aprobar un pago realizado

| **ID de la tarea** | E6 |
|---|---|
| **Nombre de la tarea** | Aprobar un pago realizado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E7: Mencionar aspectos importantes de la página principal

| **ID de la tarea** | E7 |
|---|---|
| **Nombre de la tarea** | Mencionar aspectos importantes de la página principal |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E8: Consultar y editar perfil

| **ID de la tarea** | E8 |
|---|---|
| **Nombre de la tarea** | Consultar y editar perfil |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### E9: Cerrar sesión

| **ID de la tarea** | E9 |
|---|---|
| **Nombre de la tarea** | Cerrar sesión |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

### Tareas de la Prueba del Rol Restaurante

Todas las tareas de este segmento hacen parte de la prueba del rol de restaurante.

#### R1: Iniciar sesión como restaurante

| **ID de la tarea** | R1 |
|---|---|
| **Nombre de la tarea** | Iniciar sesión como restaurante |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### R2: Escanear QR válido

| **ID de la tarea** | R2 |
|---|---|
| **Nombre de la tarea** | Escanear QR válido |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### R3: Escanear nuevamente el mismo QR

| **ID de la tarea** | R3 |
|---|---|
| **Nombre de la tarea** | Escanear nuevamente el mismo QR |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### R4: Revisar consumos del día

| **ID de la tarea** | R4 |
|---|---|
| **Nombre de la tarea** | Revisar consumos del día |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### R5: Consultar perfil

| **ID de la tarea** | R5 |
|---|---|
| **Nombre de la tarea** | Consultar perfil |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |

#### R6: Cerrar sesión

| **ID de la tarea** | R6 |
|---|---|
| **Nombre de la tarea** | Cerrar sesión |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** |  |
| **Errores observados** |  |
| **Comentarios del usuario** |  |
| **Dudas o confusiones** |  |
| **Evidencia tomada** | Foto / Captura / Video |
| **Observaciones del evaluador** |  |