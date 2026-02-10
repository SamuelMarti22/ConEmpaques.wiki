In this section we will be assembling the different deliverables from the different sprints, documenting all our progress throughout the semester.

- [Sprint 0](#sprint-0)
- Sprint 1
- Sprint 2
- Sprint 3

---

# Sprint 0

✔ Acuerdos con el cliente.

✔ Evidencias de las ceremonias.

✔ Definición del Producto.

✔ Diseño de la Arquitectura.

✔ Mockups de las Interfaces de la aplicación a construir.

✔ Sustentación (hay sustentación para clientes, y para los profesores).
## Definición del Producto
<details>
<summary> Ver contenido </summary>
<details>
<summary><strong>Sección 1: Generalidades del proyecto</strong> </summary>

* **Descripción del problema y su solución software**

En ConEmpaques S.A.S. se ha identificado que, para la entrega de sus productos —principalmente en zonas aledañas del país—, existen retrasos e incertidumbre en el proceso de envío y entrega, debido a que la empresa depende completamente de un servicio de transporte externo.

Como solución, se ha propuesto la implementación de un sistema propio de envíos, en el cual ConEmpaques cuente con sus propios domiciliarios y sea independiente en la entrega de sus productos. No obstante, esta independencia implica una gestión logística amplia y compleja, que puede convertirse en un reto significativo para la empresa.

Para abordar esta necesidad, se propone el desarrollo de un aplicativo web que permita gestionar de manera eficiente toda la logística asociada al proceso de entrega. Este sistema contará con funcionalidades como la gestión de domiciliarios, gestión de puntos de entrega, creación de rutas óptimas y seguimiento en tiempo real de los pedidos, con el fin de brindar mayor control a la empresa y mayor seguridad y confianza a los clientes respecto al estado y tiempo estimado de entrega de sus pedidos. Además, crearemos un dashboard para los trabajadores logísticos y administradores de la aplicación, para llevar un seguimiento de los pedidos hechos, pendientes y no completados.

* **Personas y roles del proyecto**

| Nombre         | Correo                    | Rol                | Foto |
|----------------|---------------------------|--------------------|------|
| David Alejandro Gutierrez Leal    | dagutierrl@eafit.edu.co     | Desarrollador y Tester     | ![WhatsApp Image 2026-02-06 at 10 06 14 PM(1)](https://github.com/user-attachments/assets/0f5829e3-0552-4c0a-826d-8732ad07ea8b) |
| Laura Andrea Castrillón Fajardo   | lacastrilf@eafit.edu.co  | Desarrolladora y Diseñadora      | ![WhatsApp Image 2026-02-08 at 6 51 29 PM](https://github.com/user-attachments/assets/03b11cf8-de94-42d4-b3c5-ac3f2f62196c) |
| Samuel Martínez Arteaga | smartinea1@eafit.edu.co | Desarrollador y SCRUM Master | ![WhatsApp Image 2026-02-08 at 6 51 29 PM(1)](https://github.com/user-attachments/assets/50dfa35d-32ac-441e-8d9e-6dadd62e66b0) |
| Jesús David Benítez Sierra | jesusbenitez@conempaques.com | Product Owner  | <img width="572" height="460" alt="image" src="https://github.com/user-attachments/assets/ee6e5713-b9bf-4903-8f40-f5bf0d893c5d" /> |

* **Público objetivo y contexto**

En el siguiente diagrama de contexto se puede apreciar el flujo de información entre el sistema y los actores externos involucrados.

<img width="869" height="860" alt="image" src="https://github.com/user-attachments/assets/a0a63367-6c9b-4836-80f6-7597591d3931" />


* **Descripción del proceso de interacción**

En el siguiente diagrama de casos de uso se representan las interacciones entre los distintos roles (actores) y las funcionalidades del sistema.

<img width="888" height="695" alt="image" src="https://github.com/user-attachments/assets/d66f9a01-8fb0-40c7-a34e-9773a5524285" />

En el siguiente diagrama de actividades se representa el flujo de acciones y decisiones que describen el comportamiento del sistema durante la ejecución del proceso.

<img width="1111" height="740" alt="image" src="https://github.com/user-attachments/assets/003cf8aa-1856-41ca-9d35-486bf780d8e1" />

https://lauraacastrillon.atlassian.net/wiki/x/A4C2Ag

* **Glorasio de Términos** 

Para mayor claridad utilizaremos los siguientes terminos dentro de la realización del proyecto

  - Administrador: Propietario de la empresa Con Empaques S.A.S. encargado de la toma de decisiones estratégicas y administrativas relacionadas con la operación y el crecimiento de la empresa.

  - Logístico: Empleado encargado de planificar, coordinar y supervisar los procesos logísticos de Con Empaques S.A.S., incluyendo la preparación y organización de las distribuciones.

  - Repartidores: Personal contratado para realizar la distribución de los productos, efectuando las entregas en las direcciones previamente establecidas.

  - Puntos de entrega: Lugares o direcciones específicas donde se realiza la entrega de los productos a los clientes.

  - Cluster (Ruta de distribución): Conjunto de puntos de entrega agrupados estratégicamente para conformar la ruta que seguirá un repartidor, con el fin de optimizar tiempos y recursos.

  - Tracking (Seguimiento): Funcionalidad que permite el seguimiento en tiempo real de los repartidores durante su recorrido de distribución, brindando información sobre ubicación, avance y estado de las entregas.

</details>
<details>
<summary><strong>Sección 2: Determinación de Necesidades</strong></summary>

* **Requisitos funcionales**

* **Análisis de la competencia**

Como parte de la actividad, se identificaron **tres aplicaciones** que presentan funcionalidades similares a las que se planean implementar en el proyecto. Para cada una se analizó la empresa que la ofrece, su modelo de costos y los principales aspectos que permiten comparar y diferenciar estas soluciones frente a la propuesta planteada.

| Criterio | Google Maps | Rappi | Shipday |
|--------|------------|-------|---------|
| **Funcionalidad** | Permite agregar puntos de interés y marcar una ruta hacia ellos, indicando paso a paso cómo llegar usando distintos medios de transporte. | Gestión de pedidos en tiempo real, asignación de repartidores, seguimiento y pagos integrados. | Optimización de rutas, seguimiento de pedidos y asignación automática de entregas. |
| **UX** | Capacidad de utilizar la aplicación con el menor esfuerzo cognitivo posible. | Agiliza los tiempos de decisión del usuario y facilita la realización de pedidos. | Interfaz orientada a negocios, con paneles de control y visualización de entregas. |
| **Tecnologías** | TypeScript, frameworks internos, TensorFlow, gRPC, C++. | React, Next.js, Kotlin, Node.js, Java, Google Maps API. | React, Node.js, Python, Google Maps API. |
| **Modelo de Negocios (Costos)** | Modelo freemium: gratuita para usuarios finales, monetiza mediante publicidad, servicios premium y análisis de datos agregados. | Comisiones por pedido, suscripciones (Rappi Prime), publicidad interna y servicios financieros para usuarios y comercios. | Suscripción mensual para empresas, con planes según número de entregas, funcionalidades y nivel de soporte. |
| **Seguridad** | Cifrado de datos, control de accesos y anonimización de información para proteger los datos personales. | Tokenización de pagos, autenticación segura, cifrado de extremo a extremo y detección de fraudes. | Uso de APIs seguras, autenticación por tokens, cifrado de comunicaciones y control de acceso. |
| **Rendimiento** | Alto rendimiento y disponibilidad, soporta millones de usuarios simultáneos con actualizaciones en tiempo real. | Plataforma estable incluso en horas pico, optimizando tiempos de carga y procesamiento. | Rendimiento escalable para gestionar múltiples entregas y comercios simultáneamente. |
| **Factor Diferencial** | Generación de rutas logísticas con múltiples destinos definidos por el encargado de logística, superando la navegación punto a punto. | Gestión interna de entregas sin intermediarios, con construcción automática de rutas y repartidores propios. | Adaptación específica a la operación empresarial, permitiendo definir múltiples destinos, generar rutas automáticas y ofrecer visibilidad del pedido. |

</details>

<details>

<summary><strong>Sección 3: User Story Mapping y Backlog del Producto</strong></summary>

* **Story Mapping**

<img width="815" height="906" alt="image" src="https://github.com/user-attachments/assets/cb2ff7d6-fb4c-4cec-bc65-c40ab732bcb8" />

* **Backlog**

En el siguiente link encontrarán el backlog del proyecto, separado por épicas y con las historias de usuario repartidas

https://github.com/users/SamuelMarti22/projects/10/views/1 

* **Sprint 1 Planning**
</details>
</details>

## Diseño de la Arquitectura
<details>
<summary>Ver contenido</summary>

* **Alcance**

El alcance del proyecto contempla el desarrollo completo de la solución propuesta. Este incluye la implementación de los módulos de gestión de domiciliarios, gestión de puntos de entrega, creación y asignación de rutas óptimas de entrega, así como el seguimiento en tiempo real de los pedidos tanto por parte del trabajador logístico como del cliente.

Adicionalmente, el sistema contará con un dashboard informativo dirigido a los trabajadores logísticos y a los administradores de la aplicación, el cual permitirá llevar un seguimiento de los pedidos realizados, pendientes y no completados, facilitando la toma de decisiones y el control del proceso logístico.

* **Dimensiones del sistema y Requisitos no funcionales**

En este apartado se describen los **requisitos no funcionales** del sistema, los cuales definen las condiciones de rendimiento, capacidad, seguridad, usabilidad, disponibilidad y escalabilidad que la solución debe cumplir para garantizar una operación eficiente y confiable.

| ID | Categoría | Descripción |
|----|----------|-------------|
| RNF01 | Rendimiento / Tiempos esperados | El sistema deberá responder a cualquier consulta del estado de un pedido en un tiempo no mayor a 3 segundos bajo condiciones normales de operación. |
| RNF02 | Rendimiento / Tiempos esperados | La actualización de la ubicación del repartidor en el mapa deberá reflejarse para el cliente y el logístico en un tiempo no mayor a 2:00 minutos. |
| RNF03 | Capacidad / Cantidad de usuarios | El sistema deberá soportar hasta 20 usuarios concurrentes, distribuidos entre clientes, encargados de logística y repartidores. |
| RNF04 | Capacidad / Cantidad de usuarios | El sistema deberá permitir la gestión simultánea de hasta 30 pedidos activos sin degradar el rendimiento. |
| RNF05 | Peticiones por segundo | El sistema deberá ser capaz de manejar hasta 40 peticiones por segundo, considerando consultas de estado, actualización de ubicación y generación de rutas. |
| RNF06 | Disponibilidad / Fiabilidad | El sistema deberá tener una disponibilidad mínima del 95% mensual. |
| RNF07 | Disponibilidad / Fiabilidad | En caso de falla, el sistema deberá poder recuperar la información de pedidos activos sin pérdida de datos críticos. |
| RNF08 | Usabilidad / UX | Un usuario nuevo (cliente o repartidor) deberá poder realizar una acción básica (consultar pedido o seguir ruta) sin capacitación previa. |
| RNF09 | Usabilidad / UX | Las acciones principales del sistema no deberán requerir más de 3 interacciones para completarse. |
| RNF10 | Seguridad | El sistema deberá implementar autenticación de usuarios mediante credenciales únicas. |
| RNF11 | Seguridad | La información de ubicación y pedidos deberá transmitirse mediante comunicación cifrada (HTTPS). |
| RNF12 | Seguridad | Solo un administrador o encargado de logística podrá acceder al dashboard y reportes globales del sistema. |
| RNF13 | Compatibilidad / Interoperabilidad | El sistema deberá ser accesible desde navegadores web modernos (Chrome, Edge, Firefox). |
| RNF14 | Compatibilidad / Interoperabilidad | El sistema deberá contar con una interfaz web responsiva, usable desde dispositivos móviles, tabletas y computadores sin pérdida de funcionalidad crítica. |
| RNF15 | Escalabilidad | El sistema deberá permitir incrementar el número de usuarios y pedidos sin necesidad de rediseñar completamente la arquitectura. |

* **Modelado del dominio**

El siguiente diagrama de clases representa la estructura del sistema, mostrando las principales entidades, sus atributos y los métodos que permiten gestionar la información.

<img width="1009" height="930" alt="image" src="https://github.com/user-attachments/assets/34e3dd53-2a36-436f-b5fb-3deec9c9949d" />

* **Descripción de los componentes**

* **Diagrama de componentes del sistema**

La siguiente figura es un diagrama de arquitectura, donde se puede ver físicamente las comunicaciones que habrán entre componentes.

<img width="1612" height="600" alt="image" src="https://github.com/user-attachments/assets/4e55bd50-abbc-4e1f-888d-1c1a60e90fd2" />

El sistema estará alojado en un servidor de AWS, lo que permite contar con una infraestructura confiable y escalable acorde al tipo de aplicación propuesta.

El frontend se desarrollará utilizando React, el cual se encargará de renderizar toda la parte visual de la aplicación, incluyendo el mapa interactivo proporcionado por la API de MapBox, herramienta que facilita la visualización y gestión de mapas dinámicos para los usuarios del sistema.

Para el backend se utilizará Node.js, estructurado en distintos módulos encargados de la gestión del seguimiento de pedidos en tiempo real, el enrutamiento y la gestión de usuarios. El módulo de tracking hará uso de Socket.io, permitiendo una comunicación en tiempo real más fluida y eficiente entre el servidor y los clientes.

Adicionalmente, se contará con un microservicio independiente de routing, el cual se encargará del reconocimiento de puntos y la generación de rutas óptimas utilizando herramientas y algoritmos especializados. Este microservicio se separa del backend principal debido a la alta carga computacional y al nivel de concurrencia que puede llegar a manejar, lo que favorece la escalabilidad y el rendimiento del sistema.

Por último, las bases de datos se desplegarán en contenedores Docker dentro del mismo servidor, ya que el proyecto no requiere un volumen elevado de datos ni altos niveles de concurrencia. Esta decisión permite una gestión más sencilla, mayor control del entorno y facilidad de despliegue, acorde al alcance del proyecto.

</details>

## Diseño de Interfaces

<details>
<summary> Ver contenido </summary>

* **Prototipo**

* **Prueba prototipo**
</details>