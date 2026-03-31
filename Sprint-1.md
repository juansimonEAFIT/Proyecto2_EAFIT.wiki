## Primera versión del caso de negocio 

Para el trabajo del Caso de Negocio, deben subir en la Wiki un documento con la estructura que se detalla en el “Esquema del Caso de Negocio”. Para la entrega del Sprint 1 sólo deben desarrollar las siguientes secciones de dicho documento:

1. Descripción del Negocio.
2. Análisis del Mercado.
3. Producto o Servicio.

### Sección 1. Descripción del Negocio


| | |
|---|---|
| **Descripción del Negocio** | UDP ofrece a sus empleados el beneficio de almuerzos corporativos, actualmente gestionado de forma manual con Excel y procesos presenciales. <br>Este enfoque genera errores, pérdida de tiempo y falta de control.El proyecto busca digitalizar este servicio mediante una aplicación web que automatiza la gestión de tiquetes, consumos y pagos, mejorando la eficiencia y la experiencia de los usuarios. |
| **Misión y Visión** | • El objetivo es consolidar el sistema como una plataforma digital integral para la gestión de beneficios corporativos en UDP, incorporando analítica de datos y predicción de consumo para mejorar la toma de decisiones. A largo plazo, se busca que sea una solución escalable y adaptable a otros procesos de la empresa, impulsando su transformación digital y optimizando la eficiencia operativa y la experiencia de los empleados.<br>• La solución propuesta responde directamente a los problemas del proceso actual al reemplazar la gestión manual por una plataforma digital que automatiza el registro de consumos, el cálculo de saldos y la gestión de pagos. Esto reduce errores, mejora la eficiencia y brinda visibilidad en tiempo real de la información, facilitando el control administrativo y la experiencia del empleado, al tiempo que sienta las bases para futuras mejoras como analítica y predicción de consumo.<br>• La propuesta de valor del sistema radica en la automatización y centralización de la gestión de almuerzos corporativos, permitiendo reducir errores, ahorrar tiempo y mejorar la trazabilidad de la información. La solución facilita a los empleados el acceso a sus consumos, saldos y pagos en tiempo real, mientras que brinda al área administrativa un mayor control y eficiencia en la gestión del servicio. De esta manera, se genera una experiencia más ágil, transparente y confiable para todos los usuarios. |

### Sección 2. Análisis de mercado 

| | |
|---|---|
|**Investigación de mercado**|En la actualidad, muchas empresas, especialmente pequeñas y medianas, continúan utilizando procesos manuales y herramientas básicas, lo que genera ineficiencias, errores humanos y dificultades en la toma de decisiones.<br><br>Diversos estudios indican que el 52% de las empresas reducen errores manuales mediante la automatización y que el 99% reconoce beneficios en su implementación (fuente: https://www.businessdasher.com/research/business-statistics/).<br><br>Asimismo, el gasto global en transformación digital alcanzó los 1.85 trillones de dólares en 2022, y más del 90% de las organizaciones han adoptado tecnologías en la nube (fuente: https://www.statista.com/topics/6778/digital-transformation/).<br><br>La digitalización no solo optimiza procesos y productividad, sino que también simplifica tareas repetitivas (fuente: https://unayta.es/digitalizacion-empresas-eficiencia-productividad/). Esto evidencia una necesidad clara de soluciones para automatizar la gestión administrativa y el uso de recursos.|
|**Segmentación del Mercado**|El mercado se segmenta en:<br><br>• **Empresas pequeñas y medianas (20–200 empleados):** Buscan mejorar su eficiencia operativa, pero aún dependen de procesos manuales. Necesitan automatizar tareas administrativas y centralizar información.<br><br>• **Áreas administrativas (Gestión Humana / Finanzas):** Responsables de pagos, reportes y beneficios. Requieren reducir errores y mejorar la trazabilidad de la información.<br><br>• **Servicios internos de alimentación:** Necesitan herramientas para registrar consumos de forma rápida, reducir tiempos de atención y optimizar el uso de recursos.|
|**Clientes Objetivo**|Los clientes objetivo son empresas pequeñas y medianas que ofrecen servicios de alimentación corporativa y gestionan estos procesos de forma manual o con herramientas limitadas.<br><br>Se identifican dos perfiles clave:<br><br>• **Administradores:** Buscan reducir la carga operativa, automatizar registros y obtener reportes claros y confiables.<br><br>• **Empleados:** Prefieren procesos rápidos, acceso a su información (consumos, pagos, saldo) y eliminación de trámites presenciales.<br><br>En general, los usuarios empresariales muestran preferencia por soluciones que simplifiquen tareas repetitivas y mejoren la experiencia de uso (fuente: https://www.businessdasher.com/research/business-statistics/).|

### Sección 3.  Producto o Servicio
| | |
|---|---|
|**Descripción del Producto / Servicio**|LunchFlow es una **aplicación web** diseñada para digitalizar la gestión del beneficio de almuerzo corporativo en UDP. El sistema reemplaza el manejo manual en Excel y la atención presencial por una plataforma centralizada donde empleados, restaurante y área administrativa interactúan de forma ágil y controlada.<br><br>La solución permite administrar usuarios y roles, consultar información del servicio, registrar consumos mediante **códigos QR**, controlar pagos y mantener trazabilidad del inventario y de los consumos. De esta manera, el producto resuelve el problema principal del cliente: la falta de eficiencia, visibilidad y control en el proceso actual de almuerzos.|
|**Funcionalidades del Sistema**|Las funcionalidades principales del sistema se organizan según el tipo de usuario:<br><br>**Para empleados:** inicio de sesión, visualización de su código QR personal, consulta de saldo pendiente, historial de consumos, historial de pagos y solicitud de tiquetes.<br><br>**Para restaurante:** escaneo del código QR del empleado, validación del estado activo del usuario y registro inmediato del consumo del almuerzo.<br><br>**Para Gestión Humana / administración:** gestión de usuarios, validación de pagos, control de inventario de tiquetes, revisión de solicitudes y consulta del estado general del servicio.<br><br>Adicionalmente, el sistema fue concebido para escalar hacia analítica y seguimiento de demanda, fortaleciendo la toma de decisiones futuras.|
|**Propuesta de Valor**|La propuesta de valor de LunchFlow se centra en **automatizar, centralizar y hacer trazable** el proceso de almuerzos corporativos. Para la empresa, esto se traduce en menos errores operativos, reducción de reprocesos, mayor control administrativo y disponibilidad de información en tiempo real. Para los empleados, representa una experiencia más rápida, transparente y autónoma, al poder consultar su QR, consumos y pagos sin depender de procesos manuales.<br><br>Además, el uso de QR para registrar consumos hace que la operación en el restaurante sea más eficiente y confiable, mientras que la estructura digital del sistema crea una base sólida para incorporar reportes, métricas y funcionalidades de analítica en etapas posteriores del proyecto.|

---
## Diseño de casos de Pruebas Funcionales

|  |Casos de Pruebas (CP)|
|---|---|
|**Casos de Pruebas** |Las historias de usuario (HU) del Sprint 1 tienen criterios de aceptación y CP funcional asociados al igual que pruebas en forma de captuas de pantalla de cada tarea asociada a la aceptación del HU, se recomienda ver el backlog para la revisión de este punto|

---
## Calidad del Software
### Estándares de nombramiento
El proyecto debe de seguir un estándar de nombramiento claro y conciso.Este debe de estar documentado en la Wiki, al igual que una justificación del mismo. Idealmente, se deberá seguir un estándar oficial del lenguaje o framework, o un estándar reconocido por la comunidad. Agregar las debidas referencias.

 

### Análisis estático de código
El proyecto debe de usar al menos una herramienta de análisis estático de código. Se deberá configurar la herramienta al gusto del equipo de trabajo; se recomienda iniciar con un modo estricto o un modo recomendado por la comunidad. La(s) herramienta(s) a utilizar deberá ser documentada(s) en la Wiki, al igual que una justificación de su elección y configuración. Puntos adicionales si los estándares de nombramiento son enforzados por la(s) herramienta(s) de análisis estático de código. Puntos adicionales si la herramienta soporta corrección automática de errores estéticos, también conocidos como formateadores de código.

### Extras
- Seguir un branching stategy para Git, como: GitFlow, Github Flow, Trunk Based Development, etc. Documentar en la Wiki la estrategia usada y su justificación.
- Tener un pipeline de integración continua que automatice el proceso de calidad. Conectar dicho pipeline con el repositorio de código, y bloquear la fusión de un pull request hasta que el pipeline este “green” y tenga un approval (aprobado) de revisión de pares.
- Herramientas de análisis de seguridad y vulnerabilidades.

---
## Desarrollo de código

| | |
|---|---|
|Cumplimiento Funcional |¿Las historias de usuario planeadas para el Sprint 1 fueron implementadas correctamente en el MVP? |
|Gestión Técnica del Desarrollo |¿Se usaron adecuadamente las herramientas de desarrollo como Git? <br> •¿El repositorio contiene todo el código correspondiente al MVP? |


---
## Conclusion 
El Sistema de Gestión de Almuerzos para UDP surge como una respuesta a las limitaciones del proceso manual actual, caracterizado por ineficiencia, errores y baja visibilidad de la información. La propuesta consiste en una aplicación web que automatiza la gestión de tiquetes de almuerzo, permitiendo a los empleados interactuar de manera sencilla con el sistema y al área de Gestión Humana tener control total del proceso.

La solución aporta valor al negocio al mejorar la eficiencia, reducir costos operativos asociados a reprocesos y garantizar la disponibilidad de información en tiempo real. Asimismo, su diseño escalable permite incorporar funcionalidades futuras como analítica y predicción, fortaleciendo la toma de decisiones.

De esta manera, el proyecto no solo resuelve una necesidad operativa actual, sino que contribuye a la transformación digital de la empresa, mejorando la experiencia de los usuarios y optimizando la gestión interna.






