## Generalidades del Proyecto

### Descripción del problema y su solución software
Actualmente, la gestión de los tiquetes de almuerzo en la empresa se realiza de forma manual mediante archivos de Excel y atención presencial en el área de Gestión Humana, lo que genera dependencia de una sola persona, pérdida de tiempo para los empleados, riesgo de errores en los registros y poca visibilidad sobre los consumos y saldos pendientes.

Para dar solución a esta problemática, se propone el desarrollo de una aplicación web que digitalice y automatice el proceso. El software permitirá a los empleados solicitar tiquetes de almuerzo, consultar el valor adeudado, programar la fecha de reclamo y registrar sus pagos. A su vez, el sistema contará con un perfil administrador para Gestión Humana, desde el cual se podrá llevar el control del inventario de tiquetes, el historial de solicitudes por empleado y la gestión de pagos, realizando automáticamente los cálculos de saldos. De esta manera, la aplicación mejora la eficiencia operativa, reduce errores y centraliza la información del proceso.

### Personas y roles del proyecto
| Foto | Nombre | Correo institucional | Rol |
|------|--------|----------------------|-----|
|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/71611b50-11f8-41d4-bf5e-c3e755187482" />| Valentina Aguilar | vaguilarc@eafit.edu.co | Líder de producto|
| ![Foto](URL_FOTO_2) | Juan Jose Gómez | jjgomezr1@eafit.edu.co | Analista funcional |
| ![Foto](URL_FOTO_3) | Sebastián Durán | sduranf@eafit.edu.co | Diseño de Interfaces |
| ![Foto](URL_FOTO_4) | David Ballesteros | daballestj@eafit.edu.co | Arquitecto de software |
| <img src="https://i.postimg.cc/wMpg9FHm/Whats-App-Image-2025-12-01-at-6-18-13-PM.jpg" width="100">| Juan Simón Ospina | jsospinam@eafit.edu.co | Scrum Master |


### Público objetivo y contexto
#### Público objetivo
El sistema está dirigido a los empleados de la empresa UDP, conformada por aproximadamente 20 colaboradores, quienes utilizan los tiquetes de almuerzo como un beneficio para acceder a un restaurante externo aliado. La aplicación les permitirá solicitar tiquetes, consultar su consumo y saldo, y definir la fecha de reclamo y pago.
Adicionalmente, el sistema contará con un usuario administrador del área de Gestión Humana, encargado de la entrega de tiquetes y del control del inventario, el consumo por empleado y los pagos, realizando automáticamente el cálculo de saldos y facilitando la gestión administrativa.

#### Contexto tecnológico
Actualmente, en UDP la gestión de los tiquetes de almuerzo se realiza de forma manual mediante hojas de Excel y atención presencial, lo que genera dependencia de registros locales, reprocesos y dificultades para el seguimiento y control de la información. Este enfoque limita la trazabilidad de los datos y la eficiencia del proceso.
La solución propuesta consiste en una aplicación web, accesible desde navegadores, que centralice y automatice la gestión de los tiquetes de almuerzo. El sistema permitirá administrar usuarios, solicitudes y pagos de forma digital, garantizando disponibilidad de la información en tiempo real, mayor control operativo y una mejor experiencia tanto para los empleados como para el área de Gestión Humana de UDP.

### Descripción del proceso de interacción
#### Interacción del empleado
El empleado accede a la aplicación web mediante su usuario y contraseña. Desde el sistema, puede solicitar los tiquetes de almuerzo indicando la cantidad requerida y la fecha en la que realizará el reclamo. La aplicación permite consultar el historial de solicitudes, el número de tiquetes consumidos y el valor acumulado pendiente de pago. Una vez realizado el pago, el empleado registra la información correspondiente y queda a la espera de la validación por parte del área de Gestión Humana.

#### Interacción del administrador (Gestión Humana)
El administrador accede al sistema con un perfil de gestión. Al inicio de cada mes, registra el inventario inicial de tiquetes disponibles. Durante el periodo, puede visualizar las solicitudes realizadas por los empleados, consultar el consumo individual y el saldo pendiente de cada uno. Cuando un empleado realiza un pago, el administrador registra el valor recibido, y el sistema actualiza automáticamente el saldo correspondiente. Adicionalmente, el administrador puede consultar reportes de consumo y pagos para facilitar el control del proceso.

### Glosario de términos

* **Administrador (Gestión Humana):** Usuario con permisos avanzados para gestionar empleados, consumos, pagos, inventario y reportes del sistema.
* **Almuerzo Corporativo:** Servicio de alimentación ofrecido por la empresa a sus empleados y gestionado por el sistema.
* **Análisis Predictivo:** Uso de datos históricos para estimar la demanda futura de almuerzos.
* **Backlog:** Lista priorizada de funcionalidades y tareas del sistema.
* **Código QR:** Identificador único generado por el sistema para registrar el consumo de un empleado.
* **Consumo de Almuerzo:** Registro de un almuerzo utilizado por un empleado en una fecha y hora determinadas.
* **Dashboard:** Panel visual que muestra métricas e indicadores clave del sistema.
* **Demanda de Almuerzos:** Cantidad estimada de almuerzos a consumir en un período específico.
* **Empleado:** Usuario del sistema que consume almuerzos y consulta su información.
* **Elicitación de Requerimientos:** Proceso de identificación y análisis de las necesidades del sistema.
* **Historial de Consumos:** Registro cronológico de los almuerzos consumidos por un empleado.
* **Historial de Pagos:** Registro de los pagos realizados por un empleado.
* **Inventario de Almuerzos:** Cantidad de almuerzos disponibles para un período determinado.
* **Perfil Digital del Empleado:** Información asociada a un empleado, incluyendo QR, consumos y pagos.
* **Pago:** Transacción registrada para abonar el valor de almuerzos consumidos.
* **Saldo Adeudado:** Valor acumulado pendiente de pago por parte del empleado.
* **Sistema de Gestión de Almuerzos:** Aplicación web que automatiza el control del servicio de almuerzos corporativos.
* **Stakeholder:** Persona o área interesada en el funcionamiento del sistema.
* **Story Mapping:** Técnica visual para organizar y priorizar funcionalidades del sistema.
* **Usuario:** Persona que interactúa con el sistema según su rol.
* **Visualización de Datos:** Representación gráfica de información para facilitar su análisis.

---

## Determinación de Necesidades

### Requisitos funcionales

**RF1 - Gestion de Usuarios**
* **Descripcion:** El sistema debe permitir que los administradores puedan crear, editar, habilitar y deshabilitar perfiles de empleados para el uso del servicio de almuerzos.
* **Actores:** Administradores.
* **Prioridad:** Alta

**RF2 - Autenticacion para el Acceso al Sistema**
* **Descripcion:** El sistema debe permitir el inicio de sesion tanto para administradores como empleados, otorgandole acceso a las funciones de su respectivo rol.
* **Actores:** Empleados y Administradores
* **Prioridad:** Alta

**RF3 - Generacion del Codigo QR de Empleado**
* **Descripcion:** El sistema debe generar un codigo QR para cada empleado asociado.
* **Actores:** Sistema
* **Prioridad:** Alta

**RF4 - Registro de Alimentos Consumidos**
* **Descripcion:** El sistema debe registrar automaticamente los alimentos consumidos por los empleados al escanear su codigo QR.
* **Actores:** Restaurante, Sistema
* **Prioridad:** Alta

**RF5 - Control de Saldos**
* **Descripcion:** El sistema debe mantener control al dia del valor del saldo adeudado de cada empleado segun su consumo.
* **Actores:** Sistema
* **Prioridad:** Alta

**RF6 - Validacion de Pagos**
* **Descripcion:** El sistema debe actualizar el saldo adeudado segun el empleado pague este.
* **Actores:** Empleado, Aministrador, Sistema
* **Prioridad:** Alta

**RF7 - Consulta de Historial de Alimentos**
* **Descripcion:** El sistema debe permitir que cada empleado pueda revisar su historial personal de alimentos adquiridos  y pagos realizados.
* **Actores:** Empleado
* **Prioridad:** Media

**RF8 - Monitoreo del Inventario**
* **Descripcion:** El sistema debe permitir que los administradores puedan ver y monitorear el inventario de los almuerzos en el restaurante.
* **Actores:** Administrador
* **Prioridad:** Media

**RF9 - Analitica de consumo**
* **Descripcion:** El sistema debe mostrar dashboards interactivos con las metricas de consumo y tendencias.
* **Actores:** Sistema, Administrador
* **Prioridad:** Media

**RF10 - Analisis Predictivo**
* **Descripcion:** El sistema debe generar analisis predictivos sobre la demanda futura de almuerzos en base al historial general de consumo.
* **Actores:** Sistema
* **Prioridad:** Media

**Proceso de Elicitacion de los Requisitos Funcionales**

Para determinar estos requerimientos funcionales se utilizaron los siguientes metodos:

* **Story Mapping:** Se utilizo el Story Mapping desarrollado durante este Sprint para determinar las principales funcionalidades del sistema, y asi definir mas facilmente la prioridad necesaria para cada requisito segun lo esencial que es para el uso del sistema desde la perspectiva de cada usuario.
* **Historias de Usuario:** A partir de las historias de usuario plasmadas en el Story Mapping, se crearon requisitos funcionales que siguieran el formato de escritura de un requisito funcional y que agruparan a la mayor cantidad de estar historias de usuario posible.
* **Identificacion de Participantes Claves:** En base a la definicion de nuestro proyecto, identificamos a los principales actores en el funcionamiento de nuestro sistema: Empleado, Administrador, Restaurante y el Sistema.

### Análisis de la competencia

A continuacion, se definen 3 aplicaciones ya existentes que tienen funcionalidades similares a la de nuestro sistema propuesto.

1. **HungerBox, Corporate Cafeteria Management**

HungerBox es una empresa enfocada en ofrecer una plataforma integral para resolver los problemas del ecosistema de las cafeterias integradas en corporaciones, instituciones educacionales y centros medicos. El costo para la implementacion de su servicio no se detalla publicamente en su sitio, algo que se podria dar debido a que este seguramente depende del tamaño de la compañia cliente y aspectos sujetos al funcionamiento de sus cafeterias. El mayor aspecto diferenciador entre nuestro sistema y HungerBox, es el aspecto predictivo sobre la demanda futura y el control del consumo individual por usuario, lo cual no es el enfoque de Hungerbox, el cual busca digitalizar toda la cafeteria para su gestion, incluyendo aspectos como distribuidores de alimentos.

2. **1OfficeView, Cafeteria Management Module**

1OfficeView busca digitalizar los aspectos sujetos a la operacion de una oficina, incluyendo cafeterias, aunque este no sea su enfoque principal. Este sistema incluye un sistema general de gestion de la cafeteria, dashboards de uso y gestion de usuarios. Este sistema tampoco viene con un costo definido publico de manera oficial, pues este tambien parece ajustarse segun los modulos a implementar a la empresa cliente. La principal diferencia con nuestro proyecto es el enfoque, mientras que 1OfficeView puede implementar un sistema que incluye parqueaderos, gestion de visitantes, cafeteria, entre otros, nuesto sistema se especializa en la gestion de los almuerzos de esta empresa.

3. **Zomato for Work**

Esta es una plataforma de pedidos y entrega de comida que tambien cuenta con soluciones corporativas del nombre "Zomato for Enterprize", la cual maneja la gestion de comidas y gastos de empresa. Como las dos empresas anteriores, no cuenta con un consto publico fijo, ya que este se adapta a tarifas de incorporacion de cliente y por usuario, y planes de comidas presonalizados. La mayor diferencia es que la gestion del consumo por parte de los empleados en nuestro proyecto se da por el uso de codigos QR en tiempo real, y nuestra plataforma calcula automaticamente el saldo endeudado de cada empleado.

---

## User Story Mapping y Backlog del Producto

### Story Mapping

[![imagen-2026-02-08-172930428.png](https://i.postimg.cc/t4tfNkjX/imagen-2026-02-08-172930428.png)](https://postimg.cc/jD2Zsz29)

[Accede al tablero para ver y organizar las tareas del proyecto.](https://miro.com/welcomeonboard/cHhSTDE3WXM4RGxEMi9wUTZ4dDV0R1FFWFRDdFQ2TlFySmo0c3NNNFl1QStVWGJsVTNldWVGNlJLSmpMc3R5RzJBL0poRWFYZ0JrcTlzRVVCVGo4dHlTanhma0FGT21uRTMyc2hIMUtOV1VCbGhZTENtMTBzZFoyaTlySitvMHJzVXVvMm53MW9OWFg5bkJoVXZxdFhRPT0hdjE=?share_link_id=165522117764)

### Backlog del producto
[Consulta las historias de usuario y el progreso del desarrollo.](https://github.com/users/juansimonEAFIT/projects/4)

### Sprint 1 Planning

#### Objetivo del Sprint 1
El objetivo del Sprint 1 es implementar las funcionalidades básicas que permitan la gestión inicial de usuarios, autenticación y consumo de almuerzos, sentando las bases técnicas y funcionales del sistema.

---

#### Alcance del Sprint 1
Durante este sprint se abordarán funcionalidades relacionadas con:
- Gestión de usuarios y roles
- Autenticación de empleados
- Identificación mediante código QR
- Registro y control del consumo de almuerzos
- Actualización automática de saldos

---

#### Historias de Usuario Seleccionadas
El Sprint 1 incluye historias de usuario de prioridad alta (P0 y P1), enfocadas en el núcleo funcional del sistema:

- Creación de empleados en el sistema  
- Asignación de roles a los usuarios  
- Inicio de sesión de empleados  
- Generación de código QR único por empleado  
- Escaneo de código QR por parte del restaurante  
- Validación de estado activo del empleado  
- Registro del consumo de almuerzos  
- Actualización automática del saldo del empleado  
- Consulta del estado de cuenta del empleado  

---

#### Responsables del Sprint 1

Cada integrante es responsable de aproximadamente dos historias de usuario, incluyendo su análisis, implementación y validación según los criterios de aceptación definidos.

---

#### Resultados Esperados
Al finalizar el Sprint 1 se espera contar con:
- Un sistema funcional a nivel básico
- Flujo completo de identificación y consumo de almuerzos
- Persistencia de usuarios, consumos y saldos
- Evidencias de planificación y ejecución del sprint en GitHub

[Aquí puedes encontrar el backlog programado para el sprint 1](https://github.com/users/juansimonEAFIT/projects/4/views/1)


---

## Diseño de la Arquitectura

### Alcance del MVP
El alcance que se espera para el MVP es lograr los módulos de administrador, usuario y calendario. Básicamente se usaran todas las funciones con las unicas exceptciones siendo el modulo completo de analitica, el uso de codigo QR y sin notificaciones automaticas.

A pesar que estos elementos pueden ser vistos como vitales o que facilitan muchas funciones para ciertos entes en si los usuarios unicamente necesitan el conteo de almuerzos y una forma de tomar en calendario estos, por ende se son designadas estas dos para ser hechas en la realización completa del producto.

### Dimensiones del sistema y requisitos no funcionales

#### Dimensiones del sistema

El sistema de gestión de almuerzos corporativos está diseñado para operar en un entorno empresarial de tamaño pequeño a mediano, como el de la empresa UDP, donde el uso del servicio de almuerzos se concentra en franjas horarias específicas y presenta picos de concurrencia durante el horario de almuerzo.

Desde el punto de vista de usuarios y uso esperado, se consideran las siguientes dimensiones:

- Cantidad aproximada de empleados: **20 usuarios**
- Porcentaje de empleados que utilizan el servicio de almuerzos: **60% – 80%**
- Días hábiles por mes: **22**
- Usuarios administradores (Gestión Humana): **1 – 2**
- Puntos de registro de consumo (restaurante): **1 estación**

Con base en estas cifras, se estima un volumen aproximado de:

- **260 – 350 consumos mensuales**
- **3.000 – 4.200 consumos anuales**
- Pagos registrados de forma periódica por cada empleado (1 por periodo de pago)

El sistema debe ser capaz de manejar estas cargas de manera eficiente, considerando que el registro de consumos se realiza principalmente en lapsos cortos de tiempo.

---

#### Carga esperada y peticiones al sistema

El escenario más crítico para el sistema corresponde al **registro de consumos de almuerzos**, el cual se realiza mediante el escaneo del código QR del empleado en el restaurante.

- Registro promedio esperado: **1 consumo cada 10–15 segundos**
- Carga sostenida esperada: **≤ 1 petición por segundo**
- Capacidad objetivo del sistema: soportar **hasta 5 peticiones por segundo** sin degradación del servicio

Las operaciones de consulta realizadas por los empleados (historiales, saldo, pagos) y por el administrador (reportes, inventario) se consideran de baja concurrencia y distribuidas a lo largo del día.

---

#### Requisitos no funcionales

##### Rendimiento
- El tiempo de respuesta para el registro de un consumo debe ser **menor a 2 segundos** en condiciones normales.
- La consulta de información del empleado (QR, saldo, historial) debe responder en **menos de 2 segundos**.
- La generación de reportes administrativos debe completarse en **menos de 10 segundos**.

---

##### Disponibilidad
- El sistema debe estar disponible durante la jornada laboral de la empresa.
- Disponibilidad objetivo: **≥ 99% mensual**.
- En caso de fallos parciales, el sistema debe mostrar mensajes de error claros sin comprometer la integridad de los datos.

---

##### Integridad y consistencia de la información
- El registro de consumos debe ser transaccional, evitando registros duplicados o inconsistentes.
- El sistema debe prevenir el registro múltiple de un consumo para un mismo empleado en un mismo período.
- Los cambios administrativos (correcciones, eliminaciones) deben quedar registrados para trazabilidad.

---

##### Seguridad
- El acceso al sistema debe realizarse mediante autenticación con usuario y contraseña.
- El sistema debe implementar control de acceso basado en roles (Empleado y Administrador).
- El código QR actúa únicamente como un identificador del empleado, no como mecanismo de autenticación.
- Las credenciales deben almacenarse de forma segura mediante técnicas de cifrado o hash.
- El sistema debe protegerse contra accesos no autorizados y validaciones incorrectas de entrada.

---

##### Usabilidad
- La interfaz debe ser clara e intuitiva, permitiendo que los empleados consulten su información sin necesidad de capacitación.
- El flujo del restaurante debe ser simple y rápido: **Escanear → Validar → Registrar**.
- Los mensajes del sistema deben ser claros y comprensibles para el usuario.

---

##### Accesibilidad
- El sistema debe ser accesible desde navegadores web modernos.
- La interfaz debe ser responsiva y funcional en dispositivos móviles y tablets.
- Se debe garantizar un contraste adecuado y etiquetas claras en los formularios.

---

##### Escalabilidad y mantenibilidad
- La arquitectura del sistema debe permitir la incorporación futura de nuevos módulos, como analítica avanzada o integraciones externas.
- El diseño debe facilitar el mantenimiento y la evolución del sistema sin afectar su operación principal.
- El código y la base de datos deben permitir el crecimiento moderado del volumen de información sin afectar el rendimiento.

---

##### Compatibilidad y operación
- El sistema debe ser compatible con los navegadores web más utilizados.
- Se deben realizar copias de seguridad periódicas de la información almacenada.
- El sistema debe permitir la recuperación de la información ante fallos operativos básicos.

### Modelado del dominio

Las entidades son el usuario el cual constituye a todos los tipos de usuarios que pueden haber en el sistema siendo o clientes, administradores o los vendedores los cuales tendran un acceso a ciertas caracteristicas del sistema dependiendo del rol, esto se hizo de esta forma debido a que el framework de Django ya permite la creacion de varios roles dentro de su modulo de usuarios predeterminado.

![Diagrama de clases](https://github.com/user-attachments/assets/ae9a7845-666e-4091-ad1b-4a841ee878d4)

### Descripción de los componentes
Los componentes esperados para el sistema son los siguientes:

- Interfaz grafica de administrador: Una interfaz de usuario que permita al administrador poder irónicamente, administrar recursos como lo son los calendarios, comidas, usuarios y graficas.

- Interfaz grafica de usuario: Una interfaz de usuario la cual permite observar los componentes principales del sistema como el calendario, comidas y permitir hacer los cambios en si de la aplicación

- Interfaz grafica de empleado: Una interfaz grafica hecha para la visualización de componentes relacionados a los empleados como por ejemplo el de verificación de qr, revisión de ventas y acceso a la interfaz de analítica.

- Sistema de calendario: Un componente dedicado a el procesamiento de todo lo relacionado a el calendario propuesto por la empresa y el restaurante para el usuario con una conexión a las comidas.

- Sistema de verificación: Un componente dado para la verificación de obtención de alimentos por parte de un usuario ya sea por medio de QR o por medio de un código único dado por el vendedor

- Componente de usuario: El componente que maneja la lógica de usuarios dependiendo de sus roles

- Componente de Menu: Un componente aparte el cual hace parte del calendario representando las comidas y sus partes como su precio.

- Servicios externos(APIs externas): Apis las cuales se lleguen a usar el sistema de forma externa

- Servicio de analitica: hecho para las analiticas y reportes para administradores y empleados

- Sistema de seguridad: Un sistema para la revisión de los datos necesitados por los otros componentes del sistema

- Base de datos: La base de datos dentro del sistema

### Diagrama de componentes del sistema
![Diagrama de componentes](https://github.com/user-attachments/assets/90f67bcd-d3cc-4ec0-99ac-9b5474bff969)

Primero estan las interfaces las cuales son las partes las cuales podra ver el usuario, sus diseños no son algo que entremos a ver en detalle en esta seccion pero si es necesario explicar que son exactamente, luego vienen los modulos como lo son el modulo de usuario, de calendario y comida.

Estos modulos son los principales dentro de la aplicacion, y se encargan del 90% de la logica a manejar. El modulo de usuario maneja todo lo relacionado a los usuarios que usen la aplicacion, desde el empleado que busca su comdia, el empleado del restaurante y el administrador.

Luego viene el modulo del calendario encargado de encapsular toda la logica relacionada a el calendario de comidas y como se dividiran dependiendo del usuario, este modulo es diferenciado del de comida porque este es un modulo acerca de la organizacion de las comidas de un empleado.

El modulo de comidas encargado de tener la logica y obtener la informacion por parte del server sobre las comidas que ofrece la empresa y sus diferentes opciones.

El componente de seguridad esta dado para evitar ataques a la base de datos y saber si los pedidos de informacion por parte de los modulos es valida.

El modulo de analitica esta conectada a usuarios unicamente ya que los usuarios son el modulo que manejaran la mayor cantidad de informacion y de esa forma se evitan llamados directos a la base de datos(aunque no son directos por el componente de seguridad pero bueno) al igual que perimte el paso de informacion de mejor manera ya que el modulo de usuarios tambien tendra la informacion mas valiosa para el de analitica.

Por ultimo tenemos las APIs externas las cuales se explican solas, aqui estaran todos los llamados a APIs que no pertenezcan al sistema y se conectaran solamente al modulo de calendario y al de analitica, estos no le daran mucha informacion y obtendran cosas como lo son interfaces para el manejo del calendario o metodos graficos para el modulo de analitica.

---

## Diseño de Interfaces

### Prototipo
vista login
<img width="1912" height="939" alt="Screenshot 2026-02-11 130220" src="https://github.com/user-attachments/assets/a123b291-7981-40eb-b2fd-6cc607eebf3d" />

vista empleado
<img width="1895" height="814" alt="Screenshot 2026-02-11 130247" src="https://github.com/user-attachments/assets/b30b42da-2f1b-4369-b863-b4c9a8de002e" />
<img width="1914" height="828" alt="Screenshot 2026-02-11 130236" src="https://github.com/user-attachments/assets/2b32a9c0-e0d2-4ae9-9368-96ffe81e9a46" />
<img width="1901" height="807" alt="Screenshot 2026-02-11 130319" src="https://github.com/user-attachments/assets/bff37741-e5eb-4fc3-8f34-f5bfb8486188" />
<img width="1901" height="832" alt="Screenshot 2026-02-11 130327" src="https://github.com/user-attachments/assets/9c549668-7ff8-40b2-901e-da0b38f75b85" />
<img width="1866" height="809" alt="Screenshot 2026-02-11 130307" src="https://github.com/user-attachments/assets/e64c2348-a109-460b-b8b0-95a2a7cb89de" />

vista restaurante
<img width="1762" height="781" alt="Screenshot 2026-02-11 131612" src="https://github.com/user-attachments/assets/f52d6f20-6236-48c3-8e7d-6a40f133a61e" />
<img width="1779" height="767" alt="Screenshot 2026-02-11 131626" src="https://github.com/user-attachments/assets/26dd1c22-fc62-40bd-8635-7ce9c4f5c3b3" />
<img width="1839" height="823" alt="Screenshot 2026-02-11 131638" src="https://github.com/user-attachments/assets/9677b084-502e-4f77-948b-742327ce2e53" />


vista admin
<img width="1681" height="802" alt="Screenshot 2026-02-11 131758" src="https://github.com/user-attachments/assets/6fe17f07-7068-4fb2-b55b-7949f120d5d4" />
<img width="1706" height="776" alt="Screenshot 2026-02-11 131809" src="https://github.com/user-attachments/assets/3ea28e32-d080-4e78-9391-55389e378d73" />
<img width="1674" height="743" alt="Screenshot 2026-02-11 131826" src="https://github.com/user-attachments/assets/63b8e906-8b57-4a6b-a10e-b4f28a7e2d67" />
<img width="1702" height="760" alt="Screenshot 2026-02-11 131749" src="https://github.com/user-attachments/assets/371d6f2f-cfe4-4477-af78-40e23235eff1" />
<img width="1751" height="770" alt="Screenshot 2026-02-11 131834" src="https://github.com/user-attachments/assets/613aff60-2bac-425e-aed3-4071e7262a80" />
<img width="1690" height="744" alt="Screenshot 2026-02-11 131843" src="https://github.com/user-attachments/assets/860df76a-8fd6-4478-8f92-a9109f9821aa" />
<img width="1765" height="809" alt="Screenshot 2026-02-11 131852" src="https://github.com/user-attachments/assets/a87e5805-d4ca-4494-9c2b-5643e1cc230e" />



### Prueba de prototipo
Para validar el prototipo interactivo del sistema de gestión de almuerzos, se realizó una prueba exploratoria con usuarios que representan los perfiles principales del sistema: empleado y administrador.

La prueba se enfocó en evaluar:

- Facilidad de uso.
- Claridad de la interfaz.
- Comprensión del flujo de consumo.
- Tiempo estimado para completar tareas básicas.
- Dudas o confusiones durante la navegación.

---

#### Escenario de prueba

Se solicitó a los participantes realizar las siguientes tareas:

1. Iniciar sesión como empleado.
2. Consultar su código QR.
3. Revisar su historial de consumos.
4. Consultar su saldo pendiente.
5. Simular el registro de un consumo desde el rol de restaurante.
6. Iniciar sesión como administrador y revisar el inventario mensual.

---

#### Resultados de la prueba inicial

**1. Interacción del empleado**

Los participantes indicaron que el proceso de inicio de sesión fue claro y directo.  
La visualización del código QR fue intuitiva y fácil de ubicar dentro del menú.

Uno de los comentarios fue:

> “Me gustó que el QR esté visible y no tenga que buscarlo mucho. Está claro para qué sirve.”

En cuanto al historial de consumos y saldo:

> “Es útil poder ver exactamente cuánto debo sin tener que preguntarle a alguien de Gestión Humana.”

No se reportaron dificultades para navegar entre las secciones principales.

---

**2. Interacción del restaurante**

El flujo de escaneo fue considerado simple:

> “Es práctico que solo sea escanear y confirmar. No tiene pasos innecesarios.”

Se sugirió que el mensaje de confirmación podría ser un poco más visible o llamativo para evitar dudas al momento del registro en horas de mayor flujo.

---

**3. Interacción del administrador**

El administrador pudo:

- Visualizar el inventario mensual.
- Revisar los consumos por empleado.
- Consultar pagos registrados.

Comentario recibido:

> “Me parece útil que el sistema calcule automáticamente el saldo. Eso evita errores que normalmente se cometen en Excel.”

Se destacó positivamente la organización del dashboard y la separación clara entre módulos.

---

### Retroalimentación general

Los usuarios consideraron que:

- La interfaz es limpia y fácil de entender.
- El sistema reduce significativamente la dependencia del registro manual en Excel.
- La visualización de saldos mejora la transparencia del proceso.

Sugerencias de mejora recibidas:

- Agregar notificaciones visuales más fuertes al registrar un consumo.
- Incluir un pequeño tutorial inicial para usuarios nuevos.
- Incorporar filtros más visibles en las tablas de consumo.

---

### Conclusiones de la validación

La prueba inicial permitió confirmar que el flujo principal del sistema (autenticación → identificación → registro de consumo → actualización de saldo) es comprensible y funcional.

No se identificaron errores críticos de usabilidad.  
Las mejoras sugeridas corresponden principalmente a ajustes visuales y de experiencia de usuario.

En general, la retroalimentación fue positiva y valida la viabilidad del diseño propuesto para su implementación.
---

## Evidencias 

### Acta de reunion 1
Fecha: 30/01/2026
Hora: 9:00 a.m.
Modalidad: Reunión virtual con acompañamiento presencial
Lugar: Virtual (Microsoft Teams)

#### 1. Asistentes
Empresa:
• Juan Diego Restrepo – Gerente UDP S.A.S

Equipo de Trabajo (Universidad):
• Valentina Aguilar Correa
• Juan Simón Ospina Martínez
• Juan José Gómez Ramírez
• Sebastián Durán
• David Alejandro Ballesteros Jaimes
Nota: La integrante Valentina Aguilar Correa se encontraba de manera presencial con el gerente durante la reunión, y el integrante Sebastián Durán se encontraba de manera presencial con Juan Simón durante la reunión.

#### 2. Objetivo de la Reunión
Realizar la primera toma de contacto entre el equipo de estudiantes y la empresa, con el fin de:
• Presentar al equipo de trabajo y el contexto académico del curso Proyecto 2.
• Exponer la idea general del proyecto (desarrollo de una aplicación web o móvil).
• Identificar posibles problemáticas, necesidades o retos de la empresa que puedan ser abordados mediante una solución de software.

#### 3. Desarrollo de la Reunión
• El equipo de trabajo realizó una presentación inicial, explicando quiénes son, el propósito de la reunión y el alcance general del curso Proyecto 2.
• Se explicó que el proyecto del curso consiste en el desarrollo de una aplicación de software, ya sea web o móvil, orientada a resolver una necesidad real de una empresa.
• Se mencionaron las instrucciones iniciales dadas por los docentes, las cuales indican que en esta primera fase se debe establecer contacto con la empresa y explorar posibles problemáticas o retos a resolver.
• Posteriormente, el gerente realizó una presentación general de la empresa, la cual se dedica a ofrecer servicios a otras empresas mediante soluciones de software que facilitan la comunicación con clientes y empleados.
• Uno de los integrantes del equipo presentó una idea preliminar de proyecto, consistente en el desarrollo de una aplicación basada en un sistema de puntos o recompensas para empleados (inicialmente pensada para programadores, pero adaptada a vendedores).
– La idea contempla el registro de evidencias de ventas realizadas.
– Estas evidencias serían validadas por un responsable.
– Al validarse, se asignarían puntos que podrían ser canjeados por incentivos o comisiones.
• El gerente explicó que actualmente la empresa maneja las comisiones a través de un sistema básico tipo CRM, donde se administra el pipeline de ventas y el cierre de oportunidades, lo cual dispara el proceso de comisión desde el área administrativa.
• Finalmente, el gerente propuso evaluar internamente si existe un proyecto o necesidad concreta que pueda ser desarrollada por el equipo, comprometiéndose a dar una respuesta posterior.
– En caso de no encontrar una necesidad clara, se planteó la posibilidad de continuar con la idea propuesta por el equipo como proyecto académico, con acompañamiento por parte de la empresa.

#### 4. Acuerdos y Compromisos
• El gerente de la empresa revisará internamente posibles proyectos o necesidades y dará respuesta al equipo.
• El equipo de trabajo avanzará en la definición del anteproyecto (Sprint 0), considerando tanto la idea propuesta como posibles requerimientos de la empresa.
• Se mantendrá comunicación para definir el proyecto final a desarrollar durante el curso.

#### 5. Observaciones
• La reunión cumplió su objetivo de primer acercamiento entre la empresa y el equipo.
• Se evidenció apertura por parte de la empresa para apoyar el desarrollo del proyecto académico.
• Esta acta se registra como primera evidencia formal del inicio del proyecto.

[![Whats-App-Image-2026-01-30-at-9-37-46-AM.jpg](https://i.postimg.cc/5yf11DCM/Whats-App-Image-2026-01-30-at-9-37-46-AM.jpg)](https://postimg.cc/8JXxmK4y)

[![Whats-App-Image-2026-01-30-at-9-37-54-AM.jpg](https://i.postimg.cc/FHYv9y7j/Whats-App-Image-2026-01-30-at-9-37-54-AM.jpg)](https://postimg.cc/pmM4CnQT)

### Acta de reunion 2 
Fecha: 06/02/2026
Hora: 9:00 a.m.
Modalidad: Reunión virtual
Plataforma: Microsoft Teams

#### 1. Asistentes
Empresa:
• Juan Diego Restrepo – Gerente

Equipo de Trabajo (Universidad):
• Valentina Aguilar Correa
• Juan Simón Ospina Martínez
• Juan José Gómez Ramírez
• Sebastián Durán
• David Alejandro Ballesteros Jaimes

#### 2. Objetivo de la Reunión
Definir y validar de manera conjunta la problemática específica que será abordada durante el curso Proyecto 2 y acordar la solución de software a desarrollar, estableciendo el alcance general de la aplicación.

#### 3. Desarrollo de la Reunión
• Se dio continuidad a los temas tratados en la primera reunión, enfocándose en la identificación de un proceso interno susceptible de mejora mediante software.
• El gerente expuso la situación actual de la gestión de tiquetes de almuerzo, la cual se realiza de forma manual mediante archivos de Excel y atención presencial en el área de Gestión Humana.
• Se identificaron problemáticas como dependencia de una sola persona, pérdida de tiempo para los empleados, riesgo de errores en los registros y poca visibilidad sobre consumos y saldos pendientes.
• Como solución, se propuso el desarrollo de una aplicación web que digitalice y automatice el proceso.
• El sistema permitirá a los empleados solicitar tiquetes, consultar valores adeudados, programar fechas de reclamo y registrar pagos.
• Adicionalmente, el sistema contará con un perfil administrador para Gestión Humana, desde el cual se gestionará el inventario de tiquetes, el historial de solicitudes por empleado y los pagos, realizando automáticamente los cálculos de saldos.

#### 4. Acuerdos y Compromisos
• Se aprueba como proyecto oficial el desarrollo de una aplicación web para la gestión de tiquetes de
almuerzo.
• El equipo iniciará la fase de Sprint 0 con la definición de requerimientos y alcance funcional.
• El gerente brindará acompañamiento y retroalimentación durante el desarrollo del proyecto.

#### 5. Observaciones
Esta acta deja constancia de la definición formal del proyecto a desarrollar durante el curso y se
registra como la segunda evidencia oficial del avance del proyecto.

[![Whats-App-Image-2026-02-09-at-3-36-53-PM.jpg](https://i.postimg.cc/Nj2hhQzp/Whats-App-Image-2026-02-09-at-3-36-53-PM.jpg)](https://postimg.cc/Sn41CbqM)