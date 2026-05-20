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
## Logística Implementada
 
### Lugar
 
Las pruebas fueron realizadas dentro de la empresa, en una habitación dedicada al consumo de alimentos la cual se encontraba desocupada en el momento de ejecutar las pruebas. Este espacio fue elegido al encontrarse apartado del entorno de trabajo que puede no resultar lo suficientemente tranquilo como para realizar las pruebas sin distracciones externas.
 
### Duración
 
La duración de las pruebas varió entre las 3 personas con las cuales estas fueron realizadas, esto ya que nuestro sistema cuenta con 3 roles con funcionalidades diferentes, y como cada persona fue sujeta a probar las funcionalidades de un rol distinto, la duración de su participación se ve sujeta a la cantidad de pruebas requeridas por su rol.
 
### Personas Participantes
 
La participación de estas personas se dio de manera presencial dentro de la empresa, estas tres personas se dedican a [Información pendiente] y cada uno asumió uno de los tres roles dentro de la aplicación: Administrador, Empleado o Restaurante.
 
Nombre | Rol Asumido | Imagen | Aptitud para la Prueba
| -- | -- | -- | -- |
Sebastián Atehortua | Administrador | <img width="100" height="101" alt="image" src="https://github.com/user-attachments/assets/87c6e2db-1b56-40d6-af1a-8fbe44f0088d" /> | Dentro de la empresa una de sus principales responsabilidades es gestionar a otros empleados.
Carolina Mejía | Empleado | <img width="105" height="114" alt="image" src="https://github.com/user-attachments/assets/9cd77cc6-fe43-4aba-90b1-726eace5874c" /> | No solo el ser empleado en la empresa, si no que además ella usa el modelo de almuerzos actual de la empresa.
Santiago Ospina | Restaurante | <img width="103" height="99" alt="image" src="https://github.com/user-attachments/assets/461aed37-824c-4f5f-b7ab-ab5417b60a73" /> | Tiene responsabilidades relacionadas a la gestión de la relación con el restaurante externo con el cual están actualmente aliados en su sistema de almuerzos actual.
 
### Equipo Utilizado
 
Como se especificó en el protocolo, utilizamos el siguiente equipo:
 
- Computador con acceso a internet.
- Navegador web actualizado.
- Aplicación LunchFlow Desplegada disponible para pruebas.
- Usuario de prueba para administrador.
- Usuario de prueba para empleado.
- Usuario de prueba para restaurante.
- Celular o cámara para tomar evidencias.
- Cronómetro para medir el tiempo aproximado de cada tarea.
- Cuaderno de registro de observaciones.
## Realización y Documentación de las Pruebas
 
### Tareas de la Prueba del Rol Administrador
 
Todas las tareas de este segmento hacen parte de la prueba del rol de administrador.
 
#### A1: Iniciar Sesión como Administrador
 
| **ID de la tarea** | A1 |
|---|---|
| **Nombre de la tarea** | Iniciar Sesión como Administrador |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 12 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="329" alt="image" src="https://github.com/user-attachments/assets/09d7d500-b1ff-441d-a050-65ef2d25bed4" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A2: Desactivar un usuario
 
| **ID de la tarea** | A2 |
|---|---|
| **Nombre de la tarea** | Desactivar un usuario |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 14 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Comenta que la manera de desactivar el usuario es algo que se podría no entender a primera vista, pero resalta que es fácil de entender más allá de la primera vez. |
| **Dudas o confusiones** | En principio creía que el estado del usuario se cambiaba en su respectiva pestaña de editar perfil, pero rápidamente se entera que es presionando en donde dice "Activo" para el usuario. |
| **Evidencia tomada** | <img width="204" height="196" alt="image" src="https://github.com/user-attachments/assets/e7623be1-4b2c-419a-8476-a8aa070cef09" /> Ejemplo de como se vería de cerca: <img width="328" height="189" alt="image" src="https://github.com/user-attachments/assets/37200577-9a03-4bd9-b373-7c59d2b25019" /> |
| **Observaciones del evaluador** | Le decimos al usuario que es algo que va a ser incluso más fácil de entender la primera vez gracias al manual de usuario. |
 
#### A3: Crear un usuario
 
| **ID de la tarea** | A3 |
|---|---|
| **Nombre de la tarea** | Crear un usuario |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 46 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Le pareció bien, intuitivo. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="207" height="208" alt="image" src="https://github.com/user-attachments/assets/389bc1a9-7f85-4756-aa5a-9a277114a593" /> <img width="196" height="205" alt="image" src="https://github.com/user-attachments/assets/06a34bde-12e9-48a4-9d70-d970e5ce2ab5" /> Pestaña en la que está de cerca: <img width="222" height="102" alt="image" src="https://github.com/user-attachments/assets/875bb88b-7dbc-44a8-a85d-fa8e8a2ec473" /> |
| **Observaciones del evaluador** | Ninguno |
 
#### A4: Revisar analítica
 
| **ID de la tarea** | A4 |
|---|---|
| **Nombre de la tarea** | Revisar analítica |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 45 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Lee en voz alta algunas de las cosas que se encuentran en esta sección. |
| **Dudas o confusiones** | Simplemente se le tuvo que explicar un poco sobre cómo funciona el sistema de filtros en la pestaña "Analíticas" |
| **Evidencia tomada** | <img width="209" height="236" alt="image" src="https://github.com/user-attachments/assets/c05e1a43-7945-49a1-8eb9-2a787879b2e1" /> <img width="202" height="234" alt="image" src="https://github.com/user-attachments/assets/3e10236b-7c77-41d2-90f0-b0d5d4a517cb" /> Observado en el sitio: <img width="215" height="84" alt="image" src="https://github.com/user-attachments/assets/427017b5-82ee-454b-a89c-44624e150f0f" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A5: Revisar reportes
 
| **ID de la tarea** | A5 |
|---|---|
| **Nombre de la tarea** | Revisar reportes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 27 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Comenta que le gustaría que "Reportes de Consumos" y "Reportes de Pagos" se pudieran ver desde la página, de manera que no tenga que exportar un archivo con estos. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="310" height="300" alt="image" src="https://github.com/user-attachments/assets/037faf47-a5c6-467f-b35a-3f156ff9a0ba" /> <img width="300" height="308" alt="image" src="https://github.com/user-attachments/assets/2a03531b-1ea9-4145-adb4-b5a3e64fae29" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A6: Descargar PDF de consumos
 
| **ID de la tarea** | A6 |
|---|---|
| **Nombre de la tarea** | Descargar PDF de consumos |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 3 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Simplemente lee los diferentes campos que hay en el PDF generado. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="304" height="300" alt="image" src="https://github.com/user-attachments/assets/b369adb3-3ac0-4f3e-8a35-22c2086c9db6" /> <img width="321" height="300" alt="image" src="https://github.com/user-attachments/assets/d5631ef6-db9d-4527-8cc6-c134e678d7c1" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A7: Ver consumos de un empleado
 
| **ID de la tarea** | A7 |
|---|---|
| **Nombre de la tarea** | Ver consumos de un empleado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 14 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="319" height="300" alt="image" src="https://github.com/user-attachments/assets/ca5cdda8-ab26-44fa-88fa-3db4a7abcaf9" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A8: Revisar deuda de un empleado
 
| **ID de la tarea** | A8 |
|---|---|
| **Nombre de la tarea** | Revisar deuda de un empleado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 5 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | En un principio creía que no se podía ver si el usuario debía algo o cuánto, pero después se dio cuenta que estaba en un usuario que no debía nada, y en efecto sí aparecía que debía $0. |
| **Evidencia tomada** | <img width="300" height="327" alt="image" src="https://github.com/user-attachments/assets/9c80245e-390b-470e-85b0-337cb046dc55" /> Ejemplo de como se vería de cerca: <img width="220" height="87" alt="image" src="https://github.com/user-attachments/assets/3e930a3b-793a-4e75-a0de-74154cbb5bc7" /> |
| **Observaciones del evaluador** | El usuario vio esta información a través de "Registrar Pago", pero también puede ser vista en "Gestión Personal". |
 
#### A9: Buscar solicitudes pendientes
 
| **ID de la tarea** | A9 |
|---|---|
| **Nombre de la tarea** | Buscar solicitudes pendientes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 3 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="356" alt="image" src="https://github.com/user-attachments/assets/8560caad-f260-4318-a556-785efc016e6b" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A10: Revisar configuración de inventario
 
| **ID de la tarea** | A10 |
|---|---|
| **Nombre de la tarea** | Revisar configuración de inventario |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 31 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Comenta que el inventario es claro y sencillo. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="317" height="300" alt="image" src="https://github.com/user-attachments/assets/7c77f605-f512-427d-bdb0-03853c767059" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### A11: Agregar más tiquetes
 
| **ID de la tarea** | A11 |
|---|---|
| **Nombre de la tarea** | Agregar más tiquetes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 12 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="344" height="300" alt="image" src="https://github.com/user-attachments/assets/78ab2a81-3cd9-49fa-8618-9df46e9caf21" /> <img width="300" height="318" alt="image" src="https://github.com/user-attachments/assets/18e572b8-585f-4ae4-9dc1-b84db1acf3bf" /> Antes (primera imagen): 45 tiquetes. Después (segunda imagen): 65 tiquetes.|
| **Observaciones del evaluador** | Ninguna |
 
#### A12: Cerrar sesión
 
| **ID de la tarea** | A12 |
|---|---|
| **Nombre de la tarea** | Cerrar sesión |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 3 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="202" height="206" alt="image" src="https://github.com/user-attachments/assets/1e833e29-1af3-4233-93b8-57160d212a6e" /> |
| **Observaciones del evaluador** | Ninguno |
 
### Tareas de la Prueba del Rol Empleado
 
Todas las tareas de este segmento hacen parte de la prueba del rol de empleado.
 
#### E1: Iniciar sesión como empleado
 
| **ID de la tarea** | E1 |
|---|---|
| **Nombre de la tarea** | Iniciar sesión como empleado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 15 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="315" alt="image" src="https://github.com/user-attachments/assets/386b1df2-581c-4f53-bf7e-2c239ca071c5" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E2: Explicar la página de inicio
 
| **ID de la tarea** | E2 |
|---|---|
| **Nombre de la tarea** | Explicar la página de inicio |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 34 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Dice lo que puede ver en la página de inicio, dice que le parece curioso el poder ver el estado de su cuenta ya que aún no sabe qué es. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="306" alt="image" src="https://github.com/user-attachments/assets/6d3eacf4-bc6a-4a16-a481-4ab647ab1374" /> <img width="304" height="300" alt="image" src="https://github.com/user-attachments/assets/5da24cb1-67ab-46c5-a8ce-14493e700956" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E3: Solicitar tiquetes
 
| **ID de la tarea** | E3 |
|---|---|
| **Nombre de la tarea** | Solicitar tiquetes |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 14 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | La usuaria comenta que al registrar los tiquetes el cambio ya se puede observar desde la página de inicio. Ella también comenta que le parece que un empleado podría tener la habilidad no solo de aumentar los tiquetes de los que dispone, si no también disminuirla. |
| **Dudas o confusiones** | La usuaria quería pedir más de un tiquete pero igualmente se enteró en el momento que por diseño de la página se puede pedir de a uno. |
| **Evidencia tomada** | <img width="300" height="320" alt="image" src="https://github.com/user-attachments/assets/bfd2605d-605f-46c5-9620-80646a365d7f" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E4: Ingresar al código QR
 
| **ID de la tarea** | E4 |
|---|---|
| **Nombre de la tarea** | Ingresar al código QR |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 2 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Le parece muy bien cómo apenas el restaurante escanea el código QR, el valor de la cantidad de tiquetes cambia casi que inmediatamente. |
| **Dudas o confusiones** | Pensaba que ella tenía que escanearlo, pero rápidamente se dio cuenta que este código era para el restaurante |
| **Evidencia tomada** | <img width="300" height="301" alt="image" src="https://github.com/user-attachments/assets/f57be468-19db-4014-868e-4dbce7c37983" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E5: Ver valor debido
 
| **ID de la tarea** | E5 |
|---|---|
| **Nombre de la tarea** | Ver valor debido |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 3 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ve que debe $3500, lo cual corresponde al valor del tiquete que solicitó en la tarea E3. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="314" alt="image" src="https://github.com/user-attachments/assets/ed83bab1-74d4-4537-84be-5ef3f16e78bf" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E6: Aprobar un pago realizado
 
| **ID de la tarea** | E6 |
|---|---|
| **Nombre de la tarea** | Aprobar un pago realizado |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 5 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguno |
| **Evidencia tomada** | <img width="300" height="317" alt="image" src="https://github.com/user-attachments/assets/10207f54-d4f6-40c7-9d55-111839114c91" /> |
| **Observaciones del evaluador** | Básicamente le comentamos cómo es el admin quien primero debe ingresar el valor pagado presencialmente por el empleado para que este último vea la posibilidad de aprobar el pago desde la página. |
 
#### E7: Mencionar aspectos importantes de la página principal
 
| **ID de la tarea** | E7 |
|---|---|
| **Nombre de la tarea** | Mencionar aspectos importantes de la página principal |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 17 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Los detalles que más importantes le parecen de la página principal son: El resumen, el cual contiene el costo del almuerzo y el estado del empleado, el saldo pendiente, los almuerzos consumidos este mes y la fecha del último consumo. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="381" alt="image" src="https://github.com/user-attachments/assets/e55b7f98-b41b-45fc-b818-9f710c45f123" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E8: Consultar y editar perfil
 
| **ID de la tarea** | E8 |
|---|---|
| **Nombre de la tarea** | Consultar y editar perfil |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 23 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Comenta que los cambios sucedieron perfecto. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="362" alt="image" src="https://github.com/user-attachments/assets/fc088f04-3f4f-406a-8891-76b71f384166" /> <img width="327" height="300" alt="image" src="https://github.com/user-attachments/assets/3262c286-7fca-4aae-a5ac-566526abd68d" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### E9: Cerrar sesión
 
| **ID de la tarea** | E9 |
|---|---|
| **Nombre de la tarea** | Cerrar sesión |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 2 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="311" alt="image" src="https://github.com/user-attachments/assets/354ff88a-20eb-4e67-910e-de74c13616f7" /> |
| **Observaciones del evaluador** | Ninguna |
 
### Tareas de la Prueba del Rol Restaurante
 
Todas las tareas de este segmento hacen parte de la prueba del rol de restaurante.
 
#### R1: Iniciar sesión como restaurante
 
| **ID de la tarea** | R1 |
|---|---|
| **Nombre de la tarea** | Iniciar sesión como restaurante |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 14 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="315" height="300" alt="image" src="https://github.com/user-attachments/assets/bc42bec1-0c4e-41d7-9386-46af9fd357c0" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### R2: Escanear QR válido
 
| **ID de la tarea** | R2 |
|---|---|
| **Nombre de la tarea** | Escanear QR válido |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 7 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Dice que le parece una muy buena implementación. Comenta que a pesar de que el público no esté tan familiarizado con esas tecnologías, es bastante sencillo de usar. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="304" alt="image" src="https://github.com/user-attachments/assets/f80c2454-273c-4f2f-aba7-975eaccf7b48" /> <img width="300" height="327" alt="image" src="https://github.com/user-attachments/assets/d707a0e0-3225-4d91-9cf9-141c5e6ea7d7" /> |
| **Observaciones del evaluador** | Le comentamos que la idea es que el empleado llegue con el QR en la mano (en el celular) y que no sea no más que el restaurante lo escanee y apruebe su consumo de almuerzo. |
 
#### R3: Escanear nuevamente el mismo QR
 
| **ID de la tarea** | R3 |
|---|---|
| **Nombre de la tarea** | Escanear nuevamente el mismo QR |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 8 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | El usuario comenta que entonces el QR del usuario ya estaría consumido y por ende inválido, lo cual es correcto. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="330" alt="image" src="https://github.com/user-attachments/assets/8e4ea60e-876f-41b4-8d66-8894c567ccae" /> |
| **Observaciones del evaluador** | Le comentamos que en efecto el propósito de esta tarea es que no se puede abusar del código QR para obtener más de un consumo de almuerzo a partir de un solo tiquete. |
 
#### R4: Revisar consumos del día
 
| **ID de la tarea** | R4 |
|---|---|
| **Nombre de la tarea** | Revisar consumos del día |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 4 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | El usuario comenta que es intuitivo, ya que ahí mismo se le pidió hacer esta tarea ya había intuido donde se podría encontrar esta información. |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="300" height="319" alt="image" src="https://github.com/user-attachments/assets/f7fd2483-460f-4acd-917d-7067f7fa0055" /> |
| **Observaciones del evaluador** | Ninguna |
 
#### R5: Consultar perfil
 
| **ID de la tarea** | R5 |
|---|---|
| **Nombre de la tarea** | Consultar perfil |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 11 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | El usuario lee por encima aspectos de su perfil: nombre de la empresa, la sede y el teléfono. |
| **Dudas o confusiones** | Pensaba en un principio que los restaurantes podían editar, pero esto es algo que solo puede hacerse desde un perfil administrador. |
| **Evidencia tomada** | <img width="339" height="300" alt="image" src="https://github.com/user-attachments/assets/ba47b1e6-5a81-4e7a-b2b5-9074ba99131a" /> |
| **Observaciones del evaluador** | Le comentamos que el estatus de la sede era "Sede principal", algo que es asignado en la creación del restaurante en el sistema. |
 
#### R6: Cerrar sesión
 
| **ID de la tarea** | R6 |
|---|---|
| **Nombre de la tarea** | Cerrar sesión |
| **¿Terminó la tarea?** | Sí |
| **¿Necesitó ayuda?** | No |
| **Tiempo aproximado** | 3 segundos |
| **Errores observados** | Ninguno |
| **Comentarios del usuario** | Ninguno |
| **Dudas o confusiones** | Ninguna |
| **Evidencia tomada** | <img width="301" height="300" alt="image" src="https://github.com/user-attachments/assets/c2ba189b-8637-41ee-8748-4a614621da3c" /> |
| **Observaciones del evaluador** | Ninguna |
 
## Análisis de Resultados Obtenidos
 
Como se puede ver por la documentación de las tareas realizadas para cada prueba, todas funcionaron sin ningún error observado y no hubo una que tardara un minuto o más. El usuario tampoco llegó a necesitar ayuda para ninguna de las pruebas.
 
Cuando se trata de observaciones por parte del usuario, estos no vieron la necesidad de hacer comentarios en gran parte de las tareas o directamente vocalizaron el hecho de que la realización de las pruebas fue lo suficientemente simple e intuitiva. Recapitularemos sobre algunas preguntas realizadas a los usuarios de prueba, una vez concluidas sus tareas:
 
- **¿Qué tan fácil te pareció usar la aplicación?:** Los tres usuarios respondieron positivamente a esta pregunta, resaltando el hecho de que cuando se les pedía realizar una acción en la aplicación, ya se podían hacer una idea de donde la podrían hacer, idea que resultaba siendo correcta la gran mayoría de los casos.
- **¿Qué parte te generó más duda?:** 
  - **Administrador:** En un principio creía que el estado de usuario se cambiaba en "Editar Perfil", rápidamente se dio cuenta que tenía que darle click al estado. De todas formas, esto sería parte del manual de usuario, pero afortunadamente también se llega a entender incluso sin este.
  - **Empleado:** Quién escaneaba su código QR, pero se dio cuenta que era el restaurante.
  - **Restaurante:** Creía que el restaurante podía editar su perfil sin intervención administrativa.
- **¿La información que muestra la aplicación es clara?:** A los 3 usuarios les pareció clara la información presentada por la aplicación.
- **¿Qué cambiarías o mejorarías de la aplicación?:**
  - **Administrador:** El usuario haría que fuese posible que "Reportes de Consumos" y "Reportes de Pagos" se pudieran ver desde la página sin la necesidad de descargar el archivo con estos.
  - **Empleado:** A la usuaria le gustaría que también un usuario pudiera reducir sus tiquetes sin tener que consumir un almuerzo.
  - **Restaurante:** El usuario no comentó mejoras posibles.
- **¿Usarías esta aplicación en un contexto real?:** Los 3 usuarios concordaron que sería una buena implementación en el contexto real, ya que el único obstáculo para la implementación en términos de usabilidad es el público objetivo adaptándose a la tecnología y a la costumbre de tener el código QR a la mano.
- **¿Sientes que la aplicación ayuda a organizar mejor el proceso de almuerzos?:** Sí, a todos los usuarios les pareció una buena integración tecnológica que facilita los procesos no solo logísticos, si no también de inventario en relación al consumo de almuerzos en la empresa.
- **¿Hubo alguna opción que esperabas encontrar en otro lugar?:** El único caso fue el administrador, quien creía que cambiar el estado de un empleado se hacía en la parte de "Editar Perfil" del respectivo empleado, pero esto era dándole click al estado del empleado respectivo en "Gestión de Personal".
- **¿Qué fue lo que más te gustó de la aplicación?:**
  - **Administrador:** Le pareció que estaba muy bien construida.
  - **Empleado:** Le pareció muy intuitivo por su lado de empleado.
  - **Restaurante:** Le gustó lo responsiva que es la página.
## Mejoras planteadas
 
En base a la información que recogimos a partir de estas pruebas, hemos planteado las siguientes mejoras que se le puede dar a la interfaz de nuestra aplicación:
 
- **Especificación sobre edición de perfil de restaurante:** Se colocaría un pequeño texto en la parte inferior con la información del perfil del restaurante que aclare que la edición de perfil para los restaurantes es un poder administrativo.
<img width="472" height="183" alt="image" src="https://github.com/user-attachments/assets/a9245669-756f-44d3-a0ad-35ebebf21c0f" />

Hay otras dos mejoras que se pueden proponer a partir de la información recogida de estas pruebas de usuario, pero proponen un desafío técnico que no parece viable para el tiempo dado para el Sprint 3. La visualización de reportes necesita refactorizar cómo se generan los datos (actualmente se crean al descargar, no están guardados). El reembolso de tiquetes impacta directamente la lógica de saldos de los empleados, que es fundamental para el sistema de pagos. Hacer estos cambios sin romper lo existente requiere testing exhaustivo y análisis profundo. Lo que podemos hacer, es proponer estas 2 mejoras como historias de usuario para un **hipotético** Sprint 4:
 
**HU:** Como administrador quiero ver los datos de los reportes directamente en la página sin necesidad de descargar archivos para consultar la información rápidamente.
 
- [ ] Los reportes se visualizan en una tabla interactiva en la página
- [ ] La tabla muestra los mismos datos que descargaría en CSV/Excel
- [ ] Los filtros aplicados se reflejan automáticamente en la visualización

**HU:** Como empleado quiero devolver tiquetes que no consumí y que mi saldo se reponga para ajustar mi cantidad de almuerzos.
 
- [ ] El empleado puede solicitar devolución desde "Mis Consumos"
- [ ] Solo se pueden devolver tiquetes sin consumir
- [ ] El administrador puede aprobar o rechazar la devolución
- [ ] Si se aprueba, el saldo se repone