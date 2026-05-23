In this section we will be assembling the different deliverables from the different sprints, documenting all our progress throughout the semester.

- [Sprint 0](#sprint-0)
- [Sprint 1](#sprint-1)
- [Sprint 2](#sprint-2)
- [Sprint 3](#sprint-3)

---
<details>
<summary> Sprint 0 </summary>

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

<img width="1200" height="1000" alt="Diagrama de actividades" src="https://github.com/user-attachments/assets/4f32205c-03b0-4467-8052-8fcdb0509980" />

(Si alguna de las imágenes no se llega a apreciar muy bien, pueden darle click derecho y abrir en otra pestaña, donde podrán hacer zoom a la imagen)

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

**Épicas:**
- E1 Visualización del mapa.  
- E2 Gestión logística de pedidos.  
- E3 Gestión de repartidores.  
- E4 Generación y optimización de rutas.  
- E5 Supervisión de rutas.  
- E6 Seguimiento de pedidos en tiempo real.  
- E7 Navegación del repartidor.  
- E8 Monitoreo de repartidores.  
- E9 Métricas e historial.  
- E10 Autenticación y control de acceso.

| Épica | ID   | Requisito |
|-------|------|------------|
| E1 | RF01 | El sistema debe mostrar un mapa interactivo con la zona de operación definida. |
| E1 | RF02 | El sistema debe representar los pedidos como marcadores diferenciables visualmente. |
| E1 | RF03 | El sistema debe visualizar rutas activas sobre el mapa mostrando su recorrido completo. |
| E1 | RF04 | El sistema debe permitir consultar y reconstruir rutas históricas. |
| E2 | RF05 | El sistema debe permitir registrar y editar puntos de entrega. |
| E2 | RF06 | El sistema debe convertir automáticamente direcciones en coordenadas geográficas válidas y validar su consistencia. |
| E2 | RF07 | Los puntos de entrega deben almacenarse de forma estructurada para su uso en la generación de rutas. |
| E2 | RF08 | El sistema debe mostrar y actualizar en tiempo real el estado de cada punto de entrega (pendiente, en proceso, entregado). |
| E3 | RF09 | El sistema debe permitir registrar, editar y eliminar repartidores. |
| E3 | RF10 | El sistema no debe permitir eliminar repartidores con entregas o rutas activas. |
| E3 | RF11 | El sistema debe permitir definir horarios activos para los repartidores. |
| E3 | RF12 | El sistema debe mostrar y permitir asignar únicamente repartidores disponibles y en horario activo. |
| E3 | RF13 | Al asignar una entrega o ruta, el repartidor debe cambiar automáticamente su estado a “en entrega”. |
| E4 | RF14 | El sistema debe distribuir los puntos de entrega entre repartidores disponibles evitando sobrecargas. |
| E4 | RF15 | El sistema debe generar rutas optimizadas que minimicen la distancia total considerando múltiples puntos de entrega. |
| E4 | RF16 | Cada ruta generada debe asociarse a un único repartidor activo. |
| E4 | RF17 | El sistema debe almacenar las rutas generadas con el orden correspondiente de sus puntos de entrega. |
| E6 | RF18 | El sistema debe permitir visualizar en tiempo real la ubicación actual del repartidor en el mapa. |
| E6 | RF19 | El sistema debe actualizar automáticamente el progreso de la ruta conforme el repartidor complete entregas. |
| E6 | RF20 | El sistema debe notificar cambios relevantes en el estado de los pedidos. |
| E7 | RF21 | El sistema debe proporcionar al repartidor la secuencia ordenada de entregas asignadas. |
| E7 | RF22 | El sistema debe permitir al repartidor visualizar su ruta optimizada desde un dispositivo móvil. |
| E7 | RF23 | El sistema debe permitir marcar manualmente un pedido como entregado. |
| E8 | RF24 | El sistema debe permitir al personal logístico visualizar el estado actual de cada repartidor (disponible, en entrega, inactivo). |
| E8 | RF25 | El sistema debe permitir identificar en el mapa la ubicación de los repartidores activos. |
| E8 | RF26 | El sistema debe permitir supervisar el avance de las rutas en ejecución. |
| E9 | RF27 | El sistema debe generar métricas relacionadas con tiempos de entrega y cumplimiento de rutas. |
| E9 | RF28 | El sistema debe permitir consultar el historial de entregas realizadas por cada repartidor. |
| E9 | RF29 | El sistema debe permitir visualizar estadísticas agregadas para análisis administrativo. |
| E10 | RF30 | El sistema debe permitir el registro e inicio de sesión de usuarios. |
| E10 | RF31 | El sistema debe gestionar roles diferenciados (administrador, logístico, repartidor). |
| E10 | RF32 | El sistema debe restringir el acceso a funcionalidades según el rol del usuario autenticado. |
| E10 | RF33 | El sistema debe proteger la información sensible mediante mecanismos de autenticación segura. |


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

<img width="800" height="900" alt="Story Telling" src="https://github.com/user-attachments/assets/e832e14a-597c-4eff-b432-bff187572076" />

(Para verlo de mejor manera, se puede abrir la imagen en una pestaña aparte y hacerle zoom)

* **Backlog**

En el siguiente link encontrarán el backlog del proyecto, separado por épicas y con las historias de usuario repartidas

https://github.com/users/SamuelMarti22/projects/10/views/1 

* **Sprint 1 Planning**

**Épicas:**
- E1 Visualización del mapa.  
- E2 Gestión logística de pedidos.  
- E3 Gestión de repartidores.  
- E4 Generación y optimización de rutas.  
- E5 Supervisión de rutas.  
- E6 Seguimiento de pedidos en tiempo real.  
- E7 Navegación del repartidor.  
- E8 Monitoreo de repartidores.  
- E9 Métricas e historial.  
- E10 Autenticación y control de acceso.

Para la estimación de la dificultad de las historias de usuario utilizamos la técnica de T-shirt size

| Épica | ID | Historia de Usuario | Criterios de Aceptación | Tareas | Estimación | Responsable |
|-------|----|---------------------|--------------------------|--------|------------|-------------|
| E1 | HU-01 | Como usuario del sistema quiero visualizar un mapa interactivo de la ciudad para poder ubicar pedidos, rutas y entregas de forma clara. | - El sistema muestra un mapa interactivo al ingresar al aplicativo.<br>- El mapa carga correctamente la zona de operación. | - Integrar la API de mapas (Google Maps, Leaflet u OpenStreetMap).<br>- Configurar la vista inicial centrada en la zona de operación.<br>- Implementar carga del mapa al iniciar la aplicación.<br>- Realizar pruebas de carga y visualización en distintos dispositivos. | M | Samuel |
| E1 | HU-02 | Como logístico quiero visualizar los pedidos como marcadores en el mapa para identificar sus ubicaciones de entrega. | - Cada pedido se muestra como un marcador en el mapa.<br>- Los marcadores corresponden a direcciones válidas.<br>- El logístico puede distinguir visualmente los pedidos. | - Crear marcadores dinámicos en el mapa para cada pedido.<br>- Diferenciar visualmente los pedidos (colores o iconos).<br>- Validar que los marcadores correspondan a direcciones válidas. | M | Samuel |
| E2 | HU-03 | Como logístico quiero agregar y modificar puntos de entrega con la información necesaria para planificar correctamente las rutas de distribución. | - El sistema permite registrar un nuevo punto de entrega.<br>- Cada punto incluye dirección y datos básicos del pedido.<br>- El sistema permite editar la información de un punto de entrega.<br>- Los cambios se guardan correctamente y se reflejan en la planificación de rutas.<br>- Todas las direcciones se convierten a coordenadas válidas.<br>- Las coordenadas están en un formato unificado.<br>- El sistema detecta y maneja coordenadas inválidas.<br>- Los puntos de entrega se agrupan de manera eficiente para el algoritmo de generación de rutas. | - Crear formulario para registrar un punto de entrega con dirección y datos básicos.<br>- Implementar funcionalidad para editar un punto de entrega existente.<br>- Guardar la información (nueva o modificada) en la base de datos.<br>- Crear función para convertir direcciones a coordenadas geográficas.<br>- Validar que todas las coordenadas estén en un formato unificado.<br>- Implementar manejo de coordenadas inválidas o incompletas.<br>- Agrupar puntos de entrega por proximidad o zona.<br>- Estructurar y validar los datos para el algoritmo de generación de rutas. | L | David |
| E3 | HU-04 | Como logístico quiero gestionar los repartidores del sistema (crear, eliminar y actualizar) para mantener actualizada la operación de distribución. | - El sistema permite registrar nuevos repartidores.<br>- El sistema permite eliminar repartidores.<br>- El sistema permite actualizar repartidores.<br>- No se puede eliminar un repartidor si tiene entregas activas asignadas.<br>- El repartidor queda almacenado correctamente en la base de datos. | - Crear módulo para registrar nuevos repartidores.<br>- Implementar eliminación y actualización de datos.<br>- Validar que no se eliminen repartidores con entregas activas.<br>- Asegurar persistencia correcta en la base de datos. | M | David |
| E3 | HU-05 | Como logístico quiero definir los horarios activos de los repartidores para controlar su disponibilidad operativa. | - El sistema permite asignar horarios a cada repartidor.<br>- El sistema distingue entre horarios activos e inactivos.<br>- Solo repartidores en horario activo pueden recibir asignaciones. | - Crear interfaz para asignar horarios activos/inactivos.<br>- Implementar lógica para que solo repartidores activos puedan recibir asignaciones. | M | David |
| E3 | HU-06 | Como logístico quiero visualizar y asignar repartidores disponibles a entregas o rutas para asegurar una distribución organizada. | - El sistema muestra únicamente repartidores disponibles.<br>- El sistema verifica que el repartidor esté disponible y dentro de su horario activo antes de la asignación.<br>- El sistema permite asignar un repartidor a una entrega o ruta.<br>- El repartidor queda marcado como “en entrega” tras la asignación. | - Mostrar solo repartidores disponibles en la interfaz.<br>- Validar disponibilidad antes de asignar.<br>- Implementar asignación de repartidor a ruta o entrega.<br>- Actualizar estado del repartidor a “en entrega”.<br>- Probar asignaciones múltiples y conflictos de horarios. | L | David |
| E4 | HU-07 | Como logístico quiero que el sistema distribuya los puntos de entrega entre los repartidores disponibles para balancear la carga de trabajo. | - El sistema distribuye los puntos de entrega entre los repartidores disponibles.<br>- La distribución evita sobrecargar a un solo repartidor.<br>- Solo se consideran repartidores disponibles y en horario activo. | - Implementar algoritmo de balance de carga entre repartidores disponibles.<br>- Validar que ningún repartidor reciba exceso de puntos.<br>- Considerar solo repartidores activos para la distribución. | L | Laura |
| E4 | HU-08 | Como logístico quiero que el sistema genere rutas optimizadas para cada repartidor para reducir la distancia recorrida. | - El sistema genera una ruta por cada repartidor asignado.<br>- Las rutas buscan minimizar la distancia total recorrida.<br>- La generación de rutas se realiza a partir de múltiples puntos de entrega. | - Implementar algoritmo de optimización de rutas (minimizar distancia).<br>- Generar rutas individualmente para cada repartidor asignado. | L | Laura |
| E4 | HU-09 | Como logístico quiero que el sistema asigne automáticamente una ruta a cada repartidor para organizar la distribución. | - Cada ruta generada queda asociada a un repartidor.<br>- Un repartidor no puede tener más de una ruta activa simultáneamente.<br>- El sistema registra correctamente la asignación. | - Asociar cada ruta generada a un repartidor.<br>- Validar que un repartidor no tenga más de una ruta activa.<br>- Guardar asignación en base de datos. | M | Laura |
| E4 | HU-10 | Como sistema quiero guardar los puntos que componen cada ruta para mantener trazabilidad de la distribución. | - Cada ruta almacena los puntos de entrega asociados.<br>- Los puntos quedan registrados en el orden correspondiente.<br>- La información persiste en la base de datos. | - Implementar persistencia de puntos de entrega por ruta.<br>- Guardar el orden correcto de los puntos. | S | Laura |
| E5 | HU-11 | Como logístico quiero visualizar las rutas generadas sobre el mapa para supervisar el recorrido de las entregas. | - Las rutas se muestran claramente sobre el mapa.<br>- Cada ruta conecta múltiples puntos de entrega.<br>- El logístico puede identificar el inicio y fin de la ruta. | - Mostrar rutas activas en el mapa.<br>- Marcar inicio y fin de cada ruta. | M | Samuel |
| E5 | HU-12 | Como logístico quiero que el sistema pueda reconstruir rutas a partir de los puntos almacenados para consultar información histórica. | - El sistema puede reconstruir rutas usando los puntos guardados.<br>- Se conserva el orden original del recorrido.<br>- El logístico puede visualizar rutas anteriores. | - Implementar función para reconstruir rutas históricas desde la base de datos.<br>- Mantener el orden original de los puntos. | M | Samuel |
| E5 | HU-13 | Como logístico quiero visualizar el estado de cada punto de entrega dentro de la ruta para conocer si está pendiente, en proceso o entregado. | - Cada punto muestra su estado actual.<br>- El logístico puede diferenciar visualmente los estados.<br>- El sistema actualiza el estado en tiempo real. | - Mostrar estado (pendiente, en proceso, entregado) en cada punto del mapa.<br>- Actualizar estado en tiempo real según avances del repartidor. | M | Samuel |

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

* Módulo de enrutamiento: Recolecta los puntos de entrega asociados a los pedidos, los agrupa según criterios geográficos y operativos, y define el orden en el que un repartidor debe realizar las entregas.

El módulo no calcula directamente las rutas sobre el mapa, sino que actúa como intermediario entre la lógica del negocio y el microservicio de ruteo. Para ello, solicita al microservicio los recorridos óptimos entre puntos específicos y recolecta la información para generar la ruta final que será enviada al sistema de visualización y seguimiento. Tecnologías: Node.js y Google OR-Tools



* El microservicio de ruteo: es un servicio interno e independiente encargado exclusivamente del procesamiento del mapa y del cálculo de rutas. Gestiona la información cartográfica de la ciudad, la transforma en un grafo vial y ejecuta algoritmos especializados para determinar los recorridos óptimos entre puntos geográficos.

El microservicio realiza una fase de preprocesamiento del mapa para optimizar el rendimiento de las consultas, que permite a otros componentes del sistema solicitar rutas, distancias y tiempos estimados. Tecnologías: OpenStreet, OSRM, algoritmos: A*, Contraction Hierarchies



* El módulo de tracking es el encargado de realizar el seguimiento del proceso de distribución de los productos una vez estos han salido a ruta. Su función principal es brindar visibilidad y control sobre el estado de los repartidores y las entregas, permitiendo a la empresa y a los clientes conocer en tiempo real el avance de cada pedido.

Este módulo recopila información básica de ubicación de los repartidores durante su recorrido, la asocia con los puntos de entrega asignados y permite identificar el estado de cada entrega (en camino, entregado o con novedad). De esta manera, se reduce la incertidumbre durante la distribución y se mejora la capacidad de respuesta ante retrasos o incidentes. Tecnologias: Node.js, [socket.io](http://socket.io/), GPS del dispositivo movil, Caché en memoria - Redis



* El módulo de métricas tiene como objetivo consolidar y visualizar la información generada durante los procesos de distribución, presentando resúmenes claros y comprensibles sobre los viajes realizados. A través de un dashboard, este módulo permite analizar indicadores como tiempos de entrega, cantidad de pedidos atendidos, cumplimiento de rutas y desempeño general de los repartidores.

La información mostrada se obtiene a partir de los datos recolectados por los módulos de enrutamiento y tracking, permitiendo a la empresa evaluar la eficiencia de la operación logística, identificar posibles retrasos y apoyar la toma de decisiones estratégicas orientadas a la mejora continua del servicio. Tecnologías: Node.js y React



* El módulo de usuarios es el encargado de la administración de las personas que interactúan con el sistema, garantizando un acceso controlado y seguro a las funcionalidades de la plataforma. Este módulo gestiona el registro, autenticación y autorización de los distintos roles definidos en el sistema, como administradores, personal logístico y repartidores. Tecnologías: React, MySQL, Node.js, JWT

**Diagrama de Componentes**

![WhatsApp Image 2026-02-10 at 11 29 24 PM](https://github.com/user-attachments/assets/dc47013e-6748-4913-8b39-ec898831fc4a)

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

<img width="1548" height="945" alt="image" src="https://github.com/user-attachments/assets/b576bbbc-8fae-4a0c-a141-c88dde21c61d" />

<img width="1548" height="945" alt="image" src="https://github.com/user-attachments/assets/578d5ab8-39cb-48b0-9619-3fe3f3bf8d21" />

<img width="1548" height="677" alt="image" src="https://github.com/user-attachments/assets/91f2e45d-2d05-4241-801c-51ca5537afc4" />

<img width="1548" height="801" alt="image" src="https://github.com/user-attachments/assets/61f4479e-cd68-49c5-8095-638b61aed5d6" />


* **Prueba prototipo**

<img width="1600" height="811" alt="image" src="https://github.com/user-attachments/assets/a17702b2-8ef0-49aa-bfbd-e4c9581f99d9" />

Se realizo una reunion virtual con el representante de Con Empaques SAS para validar los prototipos
</details>

</details>

---

<details>
<summary> Sprint 1 </summary>

# Sprint 1

✔ Producto Software, con la funcionalidad comprometida para el Sprint 1.

✔ Actualización de los documentos de las entregas pasadas (solo si se considera necesario).

✔ Backlog al día (¡Es necesario ir cerrando los Sprints!).

✔ Evidencias de las ceremonias.

✔ Primera versión del Caso de Negocio.

✔ Pruebas Funcionales Manuales diseñadas y ejecutadas para el Sprint 1.

✔ Implementación de los elementos de Calidad del Software.

✔ Sustentación (hay sustentación para clientes, y para los profesores).

## Primera versión del Caso de Negocio
<details>
<summary>Ver Contenido </summary>
<details>
<summary> <b>Sección 1: Descripción del Negocio</b> </summary>

* **Descripción del Negocio**

La empresa HYT ofrece soluciones tecnológicas innovadoras orientadas a resolver problemáticas específicas de distintos públicos y sectores, mediante el desarrollo de software a la medida y servicios de consultoría especializada.

* **Fundadores/Equipos de gestión**

Nombre | Rol | Experiencias / habilidades
-- | -- | --
David Alejandro Gutierrez Leal | Desarrollador y Tester |  Desarrollador de software con habilidades en la planeación, diseño y despliegue de soluciones tecnológicas. Cuento con conocimientos en diversos lenguajes de programación como Java, C++, Python, PHP, TypeScript y JavaScript. Tengo experiencia trabajando con frameworks y herramientas de desarrollo como Laravel, Django, Node.js y React. Me caracterizo por mis habilidades de liderazgo, resolución de problemas y toma de decisiones, así como por mi capacidad para trabajar tanto de forma colaborativa como independiente.
Laura Andrea Castrillón Fajardo | Desarrolladora y Diseñadora | Tengo un profundo interés por las tecnologías y disfruto analizar los problemas desde una perspectiva abstracta y analítica, lo que me permite proponer soluciones creativas y eficientes. Cuento con conocimientos en desarrollo de software full stack, infraestructura de tecnologías de la información (TI) e investigación tecnológica, adquiridos en parte a través de mi participación en un semillero de investigación enfocado en computación de alto rendimiento (HPC). Además, he desarrollado habilidades en liderazgo y nociones de planteamiento y desarrollo de productos gracias a mi experiencia en espacios de creación y aprendizaje tipo maker. 
Samuel Martínez Arteaga | Desarrollador y SCRUM Master | Enfoque en arquitectura de software, desarrollo full-stack e infraestructura de TI. Tengo experiencia trabajando con múltiples tecnologías y lenguajes, incluyendo React, Node.js, Laravel, Django, Python, C, C++, Java, JavaScript y TypeScript, lo que me permite adaptarme rápidamente a diferentes entornos de desarrollo y diseñar soluciones robustas y escalables. He participado en el ASC 2025 (Asian Supercomputing Challenge), donde trabajé en entornos de computación de alto rendimiento (HPC), fortaleciendo mis habilidades en optimización, análisis de sistemas complejos y trabajo bajo presión en equipos técnicos altamente especializados.Me caracterizo por tener una mentalidad orientada a la resolución de problemas, liderazgo en equipos técnicos y una alta capacidad de aprendizaje autónomo. Disfruto enfrentar desafíos tecnológicos complejos y transformar ideas en soluciones eficientes que generen impacto real. 


* **Historia y antecedentes**

En la universidad, los fundadores se conocen y al trabajar juntos ven el valor que tiene su equipo y el software que producen. De esa manera crean MetroVerso, siendo el primer producto comercial. Después trabajaron con una empresa llamada ConEmpaques, sacaron su segundo producto. Y con esta base HYT comienza como una consultora de software, para seguir desarrollando software de calidad, creando soluciones a empresas y emprendedores pequeños.

* **Misión** 

Prestar un servicio personalizado y humano a cada empresa y emprendedor que llegue, dando soporte, mantenimiento y procurando el mejor producto de software para el crecimiento de nuestros clientes.

* **Visión**

Ser una firma de consultoría reconocida por transformar necesidades empresariales en soluciones tecnológicas innovadoras, generando eficiencia, competitividad y crecimiento sostenible para nuestros clientes.

* **Valores**

- Honestidad

- Diligencia

- Eficacia

- Cercanía

- Atención (Estar atentos a nuestros clientes, tanto en el proceso de la creación de software como después de entregado el producto)

</details>

<details>
<summary> <b>Sección 2: Análisis del Mercado</b> </summary>

* **Investigación de mercado**

La empresa de consultoría realiza un análisis del mercado empresarial para identificar oportunidades de crecimiento y necesidades específicas de las organizaciones.

1. Tendencias del mercado

Actualmente, las empresas buscan mejorar su competitividad mediante:

- Transformación digital.

- Optimización de procesos.

- Análisis de datos para la toma de decisiones.

- Implementación de estrategias sostenibles.

Esto genera una alta demanda de servicios de asesoría especializada.

2. Demanda

Existe una creciente necesidad de consultoría en:

- Pequeñas y medianas empresas (PYMES) que requieren estructuración y mejora organizacional.

- Empresas en expansión que necesitan planificación estratégica.

- Negocios que enfrentan cambios tecnológicos o económicos.

3. Clientes objetivo

El mercado objetivo está compuesto por:

- Empresas de distintos sectores (comercial, industrial, tecnológico y servicios).

- Emprendedores que buscan estructurar correctamente su negocio.

- Organizaciones que desean mejorar su rentabilidad y eficiencia.

4. Competencia

Se identifican:

- Firmas consultoras consolidadas.

- Consultores independientes.

- Empresas que ofrecen servicios similares de forma especializada (marketing, finanzas, talento humano, etc.).

La diferenciación se basará en la calidad del servicio, personalización de soluciones y experiencia profesional.

5. Factores económicos y externos

Factores como la inflación, cambios en regulaciones, avances tecnológicos y situación económica del país influyen en la demanda de servicios de consultoría.

* **Segmentación del Mercado**

En términos demográficos, el mercado se dirige principalmente a pequeñas y medianas empresas (PYMES), startups tecno lógicas y organizaciones en proceso de transformación digital.

Desde la perspectiva geográfica, se priorizan empresas ubicadas en entornos urbanos y metropolitanos donde la movilidad y la distribución representan un desafío operativo constante.

En cuanto a intereses y comportamiento, el público objetivo está conformado por organizaciones que buscan optimizar procesos, reducir costos operativos, mejorar tiempos de respuesta y adoptar soluciones tecnológicas innovadoras para fortalecer su competitividad.

* **Clientes Objetivo**

- Empresas que busquen un software para solucionar un problema interno

- Empresas que quieran posicionarse en el mundo digital con un aplicativo web

- Empresas que quieran actualizar el software con el que trabajan

- Pequeños emprendedores que quieran posicionarse en el mundo digital con un aplicativo web

* **Análisis de Competencia**

Competidor | Tipo | Fortalezas | Debilidades
-- | -- | -- | --
Freightos | Directa | Plataforma global SaaS especializada en logística y cotización de fletes; amplia red internacional. | Enfoque en comercio internacional; limitada personalización local.
Globant | Directa | Alta capacidad tecnológica, desarrollo a medida, prestigio internacional. | Costos elevados; orientado principalmente a grandes empresas.
Accenture | Directa | Consultoría estratégica y tecnológica integral; respaldo corporativo sólido. | Procesos complejos y alta inversión requerida.
Logistaas | Directa | Sistema TMS en la nube especializado en freight forwarders. | Enfoque de nicho; menor cobertura fuera del sector logístico tradicional.
TMS.IA / Rose Rocket | Directa | Automatización de rutas y seguimiento en tiempo real; modelo SaaS moderno. | Personalización limitada frente a soluciones totalmente a medida.
Shipday | Directa | Implementación rápida, monitoreo en tiempo real y gestión eficiente de entregas. | Funcionalidades más limitadas frente a plataformas logísticas más robustas.
Moovit | Directa | Especialización en transporte público; cálculo eficiente de rutas. | No ofrece personalización empresarial; depende de datos públicos.
Rappi | Indirecta | Infraestructura de entregas consolidada; solución inmediata sin inversión tecnológica. | Dependencia externa y costos por comisión; menor control operativo.
Google Maps | Indirecta (Directa en Metroverso) | Gratuito, masivo y fácil de usar para planificación de rutas. | No es un sistema logístico integral; carece de gestión avanzada.
Servientrega | Indirecta | Amplia cobertura nacional y experiencia en transporte. | Tercerización total; menor control estratégico del proceso.
Uber / DiDi | Indirecta | Alternativa rápida de movilidad privada. | No optimiza transporte público ni procesos logísticos internos.
Wix | Indirecta | Bajo costo y facilidad para crear soluciones digitales básicas. | No especializado en logística ni consultoría tecnológica avanzada.
SAP | Indirecta | Sistema empresarial robusto e integral con módulos logísticos. | Implementación costosa y compleja; requiere alta inversión y tiempo.

El análisis evidencia una oportunidad clara para desarrollar una solución que integre personalización estratégica con tecnología accesible, combinando optimización logística y movilidad en un mismo ecosistema. A diferencia de los SaaS estandarizados, podría ofrecer mayor flexibilidad, y a diferencia de las grandes consultoras, sin costo alguno, permitiendo además un mayor control operativo que la tercerización total. Esto la posiciona como una alternativa equilibrada entre personalización, eficiencia y control estratégico.

</details>

<details>
<summary> <b>Sección 3: Producto o Servicio</b> </summary>

* **Descripción del Producto/Servicio**

HYT es una empresa de consultoría tecnológica que ofrece servicios de análisis, diseño e implementación de soluciones digitales orientadas a mejorar procesos empresariales. Su oferta principal incluye consultoría tecnológica, desarrollo de software a medida y mantenimiento o actualización de sistemas existentes. A través de estos servicios, la empresa busca apoyar a organizaciones que necesitan digitalizar procesos, optimizar operaciones internas o implementar herramientas tecnológicas que respondan a necesidades específicas de su negocio.

Dentro de su portafolio inicial, HYT desarrolla también soluciones tecnológicas propias que sirven como base para proyectos de consultoría y adaptación a distintos clientes. Una de estas soluciones se encuentra en fase de Producto Mínimo Viable (MVP) y está orientada a la planificación y gestión de rutas de entrega para empresas que realizan procesos de distribución. Esta herramienta permite registrar direcciones de entrega, organizar pedidos, generar rutas optimizadas entre múltiples destinos y visualizar estimaciones de tiempo de recorrido mediante una interfaz web de administración.

El desarrollo del MVP busca resolver un problema frecuente en empresas que gestionan sus entregas de manera manual o dependen completamente de servicios externos de transporte, lo cual puede generar retrasos, poca visibilidad sobre los recorridos y dificultades para planificar la distribución de forma eficiente.

* **Propuesta de Valor**

La propuesta de valor de HYT consiste en ofrecer consultoría tecnológica y desarrollo de soluciones digitales personalizadas que permitan a las empresas resolver problemas operativos mediante el uso estratégico de la tecnología. Muchas organizaciones, especialmente pequeñas y medianas empresas, enfrentan dificultades para implementar herramientas tecnológicas adecuadas debido a los altos costos de grandes consultoras o a la falta de acompañamiento especializado. HYT busca cerrar esa brecha mediante un servicio cercano, flexible y adaptado a las necesidades reales de cada cliente.

A través del análisis de procesos empresariales y el desarrollo de software a medida, la empresa diseña soluciones que permiten optimizar la eficiencia operativa, mejorar la planificación de actividades y facilitar la transformación digital de las organizaciones. De esta manera, HYT no solo ofrece desarrollo de software, sino también acompañamiento estratégico para que las empresas puedan utilizar la tecnología como un factor de mejora en su competitividad y crecimiento.

</details>

</details>

## Diseño de casos de Pruebas Funcionales

<details>
<summary>Ver Contenido </summary>

* **Casos de Pruebas**

**HU-01**  
Como usuario del sistema quiero visualizar un mapa interactivo de la ciudad para poder ubicar pedidos, rutas y entregas de forma clara.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Carga inicial del mapa | Dado que ingreso al sistema, cuando se carga la aplicación, entonces el mapa se muestra automáticamente | Mapa visible en pantalla | [✔] |
| CP-02 | Visualización de mapa interactivo | Dado el mapa cargado, cuando interactúo (zoom, mover), entonces responde correctamente | Interacción fluida | [✔] |
| CP-03 | Centrado en zona de operación | Dado que el mapa carga, cuando inicia, entonces se centra en la zona definida | Ubicación correcta | [✔] |
| CP-04 | Carga correcta en distintos dispositivos | Dado diferentes dispositivos (PC, móvil), cuando abro la app, entonces el mapa se adapta correctamente | Visualización responsive | [✔] |
| CP-05 | Manejo de error de carga | Dado un fallo en la API de mapas, cuando intento cargar el mapa, entonces se muestra un mensaje de error | Error controlado | [✔] |
| CP-06 | Preprocesamiento del mapa | Dado el inicio de la aplicación, cuando se carga el mapa, entonces se ejecutan configuraciones previas correctamente | Mapa listo para uso | [✔] |
| CP-07 | Rendimiento de carga | Dado el acceso al sistema, cuando carga el mapa, entonces el tiempo de carga es aceptable | Carga sin retrasos notables | [✔] |

**HU-02**  
Como logístico quiero visualizar los pedidos como marcadores en el mapa para identificar sus ubicaciones de entrega.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Visualizar marcadores de pedidos | Dado que existen pedidos, cuando cargo el mapa, entonces se muestran como marcadores | Marcadores visibles en el mapa | [✔] |
| CP-02 | Marcadores con direcciones válidas | Dadas direcciones válidas, cuando se renderizan, entonces los marcadores se ubican correctamente | Ubicación correcta | [✔] |
| CP-03 | Diferenciación visual de pedidos | Dado múltiples pedidos, cuando se muestran, entonces se diferencian visualmente (iconos/colores) | Marcadores diferenciados | [✔] |
| CP-04 | Manejo de direcciones inválidas | Dada una dirección inválida, cuando se intenta mostrar, entonces se maneja el error | Marcador no mostrado o error controlado | [✔] |
| CP-05 | Actualización dinámica de marcadores | Dado un cambio en pedidos, cuando se actualiza el mapa, entonces los marcadores se refrescan | Datos actualizados | [✔] |
| CP-06 | Interacción con marcadores | Dado un marcador, cuando hago clic, entonces muestra información del pedido | Información visible | [✔] |
| CP-07 | Rendimiento con múltiples pedidos | Dado un alto número de pedidos, cuando se cargan, entonces el mapa responde correctamente | Sin degradación notable | [✔] |

**HU-03**  
Como logístico quiero agregar y modificar puntos de entrega con la información necesaria para planificar correctamente las rutas de distribución.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Crear punto de entrega válido | Dado datos completos (dirección y pedido), cuando registro un punto, entonces se guarda correctamente | Punto creado en BD | [✔] |
| CP-02 | Crear punto con datos incompletos | Dado datos faltantes, cuando intento registrar, entonces se rechaza | Error de validación | [✔] |
| CP-03 | Editar punto de entrega | Dado un punto existente, cuando modifico sus datos, entonces se actualiza correctamente | Datos actualizados | [✔] |
| CP-04 | Persistencia tras edición | Dado un punto editado, cuando consulto la BD, entonces los cambios se reflejan | Datos consistentes | [✔] |
| CP-05 | Conversión de dirección a coordenadas | Dada una dirección válida, cuando se procesa, entonces se convierte a coordenadas | Coordenadas generadas | [✔] |
| CP-06 | Validar formato de coordenadas | Dadas coordenadas generadas, cuando se almacenan, entonces cumplen formato unificado | Formato correcto | [✔] |
| CP-07 | Manejo de coordenadas inválidas | Dada una dirección inválida, cuando se procesa, entonces se detecta el error | Error controlado | [✔] |
| CP-08 | Agrupación de puntos | Dado un conjunto de puntos, cuando se agrupan, entonces se organizan por zona/proximidad | Agrupación correcta | [✔] |
| CP-09 | Integración con generación de rutas | Dado puntos válidos, cuando se envían al algoritmo, entonces se procesan correctamente | Datos listos para rutas | [✔] |
| CP-10 | Edición refleja en rutas | Dado un punto modificado, cuando se recalculan rutas, entonces se actualiza la planificación | Rutas actualizadas | [✔] |

**HU-04**  
Como logístico quiero gestionar los repartidores del sistema (crear, eliminar y actualizar) para mantener actualizada la operación de distribución.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Crear repartidor válido | Dado datos válidos, cuando registro un repartidor, entonces se guarda correctamente | Repartidor creado en BD | [✔] |
| CP-02 | Crear repartidor inválido | Dado datos inválidos, cuando intento registrar, entonces se rechaza | Mensaje de error | [✔] |
| CP-03 | Actualizar repartidor | Dado un repartidor existente, cuando actualizo datos válidos, entonces se guardan cambios | Datos actualizados | [✔] |
| CP-04 | Actualizar inválido | Dado datos inválidos, cuando intento actualizar, entonces se rechaza | Error de validación | [✔] |
| CP-05 | Eliminar sin entregas | Dado un repartidor sin entregas, cuando elimino, entonces se elimina | Eliminación exitosa | [✔] |
| CP-06 | Eliminar con entregas | Dado un repartidor con entregas activas, cuando elimino, entonces se bloquea | No se elimina | [✔] |
| CP-07 | Persistencia | Dado una operación de creación/actualización, cuando consulto BD, entonces los datos coinciden | Datos correctos | [✔] |

**HU-05**  
Como logístico quiero definir los horarios activos de los repartidores para controlar su disponibilidad operativa.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Crear horario válido | Dado un repartidor, cuando creo un horario con datos válidos, entonces se registra correctamente | Horario creado en BD | [✔] |
| CP-02 | Crear horario solapado | Dado un repartidor con horario existente, cuando intento crear otro en la misma franja, entonces se rechaza | Error de solapamiento | [✔] |
| CP-03 | Eliminación de horario | Dado un horario existente, cuando intento eliminarlo, entonces el sistema elimina el registro correctamente | Horario eliminado | [✔] |


**HU-06**  
Como logístico quiero visualizar la asignación de rutas a los repartidores para poder consultar qué rutas tiene cada uno y ver su recorrido en el mapa.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Visualizar lista de repartidores con rutas | Dado que existen rutas asignadas, cuando ingreso al módulo, entonces veo la lista de repartidores con sus rutas | Lista visible correctamente | [✔] |
| CP-02 | Mostrar ruta en mapa | Dado un repartidor con ruta asignada, cuando lo selecciono, entonces se visualiza su ruta en el mapa | Ruta dibujada correctamente | [✔] |
| CP-03 | Visualización sin repartidores con ruta asignada | Dado que no hay repartidores con rutas asignadas, cuando accedo al módulo, entonces se muestra mensaje informativo | Mensaje de “no hay rutas asignadas” | [✔] |

**HU-07**  
Como logístico quiero que el sistema distribuya los puntos de entrega entre los repartidores disponibles para balancear la carga de trabajo.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Distribución de puntos | Dado un conjunto de puntos y repartidores disponibles, cuando se ejecuta la distribución, entonces se asignan puntos a cada repartidor | Puntos distribuidos correctamente | [✔ ] |
| CP-02 | Balance de carga | Dado múltiples repartidores, cuando se distribuyen los puntos, entonces ninguno queda sobrecargado | Carga equilibrada | [✔ ] |
| CP-03 | Solo repartidores activos | Dado repartidores activos e inactivos, cuando se distribuye, entonces solo los activos reciben puntos | Asignación válida | [✔ ] |
| CP-04 | Sin repartidores disponibles | Dado que no hay repartidores activos, cuando se intenta distribuir, entonces se maneja correctamente | Mensaje o validación | [✔ ] |
| CP-05 | Distribución con pocos puntos | Dado pocos puntos y varios repartidores, cuando se distribuye, entonces se asignan de forma coherente | Distribución lógica | [✔ ] |
| CP-06 | Persistencia de distribución | Dada una distribución realizada, cuando consulto la base de datos, entonces se guarda correctamente | Datos consistentes | [✔ ] |
| CP-07 | Recalcular distribución | Dado cambios en puntos o repartidores, cuando se recalcula, entonces se actualiza correctamente | Nueva distribución válida | [✔ ] |

**HU-08**  
Como logístico quiero que el sistema genere rutas optimizadas para cada repartidor para reducir la distancia recorrida.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Generación de rutas | Dado un conjunto de puntos y repartidores, cuando ejecuto el algoritmo, entonces se genera una ruta por repartidor | Rutas generadas | [✔ ] |
| CP-02 | Minimización de distancia | Dado múltiples rutas posibles, cuando se optimiza, entonces se selecciona la de menor distancia | Distancia reducida | [✔ ] |
| CP-03 | Rutas por repartidor | Dado varios repartidores asignados, cuando se generan rutas, entonces cada uno tiene su propia ruta | Una ruta por repartidor | [✔ ] |
| CP-04 | Generación con múltiples puntos | Dado múltiples puntos de entrega, cuando se genera la ruta, entonces incluye todos los puntos | Ruta completa | [✔ ] |
| CP-05 | Sin puntos de entrega | Dado que no hay puntos, cuando se genera la ruta, entonces se maneja correctamente | Mensaje o validación | [✔ ] |
| CP-06 | Consistencia de rutas | Dado rutas generadas, cuando se consultan, entonces los puntos coinciden con la asignación | Datos consistentes | [✔ ] |
| CP-07 | Rendimiento del algoritmo | Dado un alto número de puntos, cuando se ejecuta, entonces responde en tiempo aceptable | Tiempo adecuado | [ ✔] |
| CP-08 | Reoptimización | Dado cambios en puntos o repartidores, cuando se recalcula, entonces se actualizan las rutas | Nuevas rutas optimizadas | [✔ ] |

**HU-09**  
Como logístico quiero que el sistema asigne automáticamente una ruta a cada repartidor para organizar la distribución.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Asignar ruta a repartidor | Dada una ruta generada y un repartidor disponible, cuando se asigna, entonces queda asociada correctamente | Ruta asignada al repartidor | [✔ ] |
| CP-02 | Persistencia de asignación | Dada una asignación realizada, cuando consulto la base de datos, entonces se registra correctamente | Datos consistentes en BD | [✔ ] |
| CP-03 | Repartidor con ruta activa | Dado un repartidor con ruta activa, cuando intento asignar otra, entonces se bloquea | No se permite nueva asignación | [✔ ] |
| CP-04 | Asignación múltiple a diferentes repartidores | Dadas varias rutas y repartidores, cuando se asignan, entonces cada uno recibe solo una ruta | Asignación correcta | [✔ ] |
| CP-05 | Asignación sin repartidor disponible | Dado que no hay repartidores disponibles, cuando intento asignar, entonces se maneja correctamente | Mensaje o validación | [✔ ] |
| CP-06 | Integridad ruta-repartidor | Dada una asignación, cuando se consulta, entonces la relación es correcta | Relación válida | [✔ ] |
| CP-07 | Reasignación de ruta | Dada una ruta asignada, cuando se cambia de repartidor, entonces se actualiza correctamente | Nueva asignación válida | [✔ ] |

**HU-10**  
Como sistema quiero guardar los puntos que componen cada ruta para mantener trazabilidad de la distribución.

| ID | Nombre | Escenario | Resultado Esperado | Estado |
|----|--------|----------|--------------------|--------|
| CP-01 | Guardar puntos de ruta | Dada una ruta generada, cuando se almacenan sus puntos, entonces quedan registrados en la base de datos | Puntos guardados correctamente | [✔ ] |
| CP-02 | Guardar múltiples puntos | Dada una ruta con varios puntos, cuando se guardan, entonces todos quedan asociados a la ruta | Todos los puntos persistidos | [✔ ] |
| CP-03 | Validar orden de puntos | Dada una ruta con secuencia definida, cuando se almacenan los puntos, entonces se conserva el orden | Orden correcto en BD | [✔ ] |
| CP-04 | Recuperar puntos ordenados | Dada una ruta almacenada, cuando consulto sus puntos, entonces se devuelven en el orden correcto | Puntos ordenados | [✔ ] |
| CP-05 | Ruta sin puntos | Dada una ruta vacía, cuando intento guardarla, entonces el sistema lo maneja correctamente | Mensaje o validación | [✔ ] |
| CP-06 | Persistencia en base de datos | Dada una ruta con puntos guardados, cuando consulto la BD, entonces los datos coinciden | Datos consistentes | [✔ ] |
| CP-07 | Asociación correcta ruta-puntos | Dado múltiples rutas, cuando guardo puntos, entonces cada punto pertenece a su ruta correspondiente | Relación correcta | [✔ ] |

* **Ejecución de Pruebas y Reporte de Errores**

### HU-01 Mapa interactivo - Evidencia

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d5ad2a3f-8934-474d-811d-a1e7cfbe2e9a" />

### HU-02 Visualización de puntos en el mapa Interactivo y HU-03 Agregar y modificar puntos de Entrega - Evidencia

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/5328f84b-b1e0-4e9d-8ea4-e2386d096107" />

### HU-04 CRUD Repartidores – Evidencia
![hu4](https://github.com/user-attachments/assets/9b45bafd-87ce-43a5-bc73-c92eccfca114)

### HU-05 Definir horarios activos de repartidores – Evidencia
![hu5](https://github.com/user-attachments/assets/ce6c3f52-c016-4a82-a0ef-82cc78521614)

### HU-06 Visualización de la asignación de las rutas a los repartidores – Evidencia
![hu6](https://github.com/user-attachments/assets/2ccf3d6d-80c1-496e-98df-9e911f1c56ef)

### HU-07 Distribución puntos de entrega y HU-08 Generación de rutas  – Evidencia
Link a los videos de las pruebas:
- Insuficiencia de capacidad de los repartidores: https://drive.google.com/file/d/1d52yM2UE5lwpZ_URobZ9TeP_yN-oDJ-k/view?usp=sharing
- Puntos no asignados: https://drive.google.com/file/d/1mzt-3cu6tUgnkiWKEtoiCLY93JCu25aJ/view?usp=sharing
- Repartidores no asignados: https://drive.google.com/file/d/1ZmUa847307Nr3UNPlRP8H9f4rnYPvnOG/view?usp=sharing

### HU-09 Asignacion de rutas a los repartidores y HU-10 Guardado de puntos de una ruta
Link al video de prueba.
- Latencia a mayores puntos y guardado de puntos: https://drive.google.com/file/d/10-Y1_EUYn-4BBTg-F5QeHuDr6-qoKVl6/view?usp=sharing

* **Conexión HUCP-Errores**
</details>

## Calidad del Software

<details>
<summary> Ver Contenido </summary>

* **Estándares de nombramiento**

Elemento | Convención
-- | --
Variables | camelCase
Funciones | camelCase
Clases | PascalCase
Interfases | PascalCase
Types | PascalCase
Enum | PascalCase
Constantes Globales | UPPER_SNAKE_CASE
Archivos | camelCase

* **Análisis estático de código**

Para garantizar la calidad, seguridad y consistencia del código, en este proyecto utilizamos **ESLint** como herramienta de análisis estático.

ESLint se configura y utiliza durante el proceso de desarrollo, especialmente antes de subir cambios a la rama `develop`, con el fin de detectar errores potenciales, problemas de estilo y malas prácticas.

Es importante tener en cuenta que ESLint es una herramienta de desarrollo, por lo que no se incluye ni se despliega en producción. Esto se debe a que no es necesaria en tiempo de ejecución y su inclusión podría representar riesgos innecesarios o exponer vulnerabilidades. Por ello, su uso se limita al entorno de desarrollo y validación previa del código.

</details>

</details>

---

<details>
<summary> Sprint 2 </summary>

# Sprint 2

✔ Producto Software con la funcionalidad comprometida para el Sprint 2.

✔ Actualización de los documentos de las entregas pasadas (solo si se considera necesario).

✔ Backlog al día (¡Es necesario cerrar los Sprints!).

✔ Evidencias de las ceremonias.

✔ Segunda versión del Caso de Negocio.

✔ Casos de Prueba diseñados y ejecutados para el Sprint 2.

✔ Pruebas Automáticas de Software.

✔ Protocolo para las Pruebas de Usabilidad.

✔ Sustentación (hay sustentación para los clientes y para los profesores).

---

## Segunda versión del Caso de Negocio
<details>
<summary>Ver Contenido </summary>

<details>
<summary> <b>Sección 4: Finanzas</b> </summary>

* **Presupuesto Pre-Operación**

#### Costos Indirectos

| RUBRO                          | UNIDAD  | COSTO UNITARIO (USD) | CANTIDAD | SUBTOTAL (USD) |
|--------------------------------|--------|----------------------|----------|----------------|
| Equipos de desarrollo (PC)     | Único   |         810          | 3        | 2430         |
| Internet desarrolladores       | Mensual | 15                   | 3        | 45             |

Total: 2475 

#### Costos Técnicos

| RUBRO                              | UNIDAD  | COSTO UNITARIO (USD) | CANTIDAD | SUBTOTAL (USD) |
|-----------------------------------|--------|----------------------|----------|----------------|
| Servidor AWS (EC2 + almacenamiento) | Mensual | 20                   | 1        | 20             |
| Mantener app en play store | Mensual | 20                   | 1        | 20             |
| API Geoencoding + search box                 | Mensual     | Free    | 500    | 0            |
| API Geoencoding + search box                 | Mensual     | > 500    |     | 12            |
| Mapbox (mapas + geojson)         | Mensual | Free                   | 50000        | 0             |
| Mapbox (mapas + geojson)         | Mensual | > 10000                   | 10        | 10             |
| Dominio (Hostinger)              | Anual   | 12                   | 1        | 12             |
| Certificado SSL                  | Anual   | 0 (incluido/free)    | 1        | 0              |

Total: 54 

#### Costos Operativos

| RUBRO                              | UNIDAD  | COSTO UNITARIO (USD) | CANTIDAD | SUBTOTAL (USD) |
|-----------------------------------|--------|----------------------|----------|----------------|
| Repartidor| Mensual |   490        | 1             | 490
| Datos moviles del repartidor   | Mensual     | 1    | 12    | 12            |
| Mantenimiento app                 | Semestral     |  1   | 1    | 150            | 150

Total: 640


**Costos Fijos**

| Rubro | Valor mensual |
|------|---------------|
| Servidor AWS (EC2 + almacenamiento) | 20 |
| Dominio (Hostinger)  | 2 |
| API Geoencoding + search box  | 12 |
| API Geoencoding + search box  | 10 |
| Mantenimiento app | 25 |

Total: 69

**Costos Variables**

| Rubro | Valor por unidad o cliente |
|------|-----------------------------|
| Repartidor | 490 |
| Datos moviles del repartidor | 12 |

Total: 502

</details>

<details>
<summary> <b>Sección 5: Riesgos</b> </summary>

* **Inventario de Riesgos**

| Código | Riesgo | Descripción |
|--------|--------|------------|
| R1 | Falla del servidor | Interrupción del servicio debido a caída del servidor en la nube, afectando la disponibilidad de la aplicación. |
| R2 | Falta de conexión a internet del repartidor | El repartidor no puede acceder a la aplicación debido a problemas de conectividad móvil.|
| R3 | Descarga del dispositivo móvil | El dispositivo del repartidor se apaga por falta de batería, interrumpiendo la operación. |
| R4 | Falla en APIs externas | Servicios externos como Google Maps o Mapbox presentan fallas o indisponibilidad. |
| R5 | Error en etiquetado de paquetes | Un paquete es asignado o etiquetado incorrectamente, generando errores en la entrega. |
| R6 | Cliente no disponible | El cliente no responde o no se encuentra en el lugar de entrega al momento de la llegada del repartidor. |
| R7 | Errores en geolocalización | Coordenadas incorrectas o imprecisas generan rutas erróneas o entregas fallidas. |
| R8 | Sobrecarga del sistema | Alto número de usuarios provoca lentitud o caída del sistema. |
| R9 | Pérdida de datos | Fallos en la base de datos pueden generar pérdida de información de pedidos o usuarios. |
| R10 | Problemas de seguridad | Accesos no autorizados o vulnerabilidades en la aplicación. |
| R11 | Errores en despliegue | Fallas al actualizar el sistema pueden dejar la aplicación inestable o fuera de servicio. |
| R12 | Dependencia de infraestructura cloud | Problemas en AWS afectan completamente la disponibilidad del sistema. |

* **Matriz de Probabilidad e Impacto**

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|-----------------------|-------------|----------|----------|---------|--------------|
| **Seguro**            | R6 | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable**      | Riesgo Mínimo | Riesgo Bajo | R7 | R3 | Riesgo Extremo |
| **Posible**           | Riesgo Mínimo | Riesgo Bajo | R2 | R8 | R5 - R11 |
| **Poco Probable**     | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo | R9 | R4 - R10|
| **Raro**              | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | R1 - R12 |


* **Matriz RACI**

| Código | Riesgo | PO | SM | TL | Stakeholders |
|--------|--------|----|----|----|--------------|
| R1 | Falla del servidor | I | C | R | I |
| R2 | Falta de internet del repartidor | I | R | C | I |
| R3 | Descarga del celular | I | R | C | I |
| R4 | Falla en APIs externas | I | C | R | I |
| R5 | Error en etiquetado de paquetes | A | R | C | I |
| R6 | Cliente no disponible | A | R | I | C |
| R7 | Error en geolocalización | I | C | R | I |
| R8 | Sobrecarga del sistema | I | C | R | I |
| R9 | Pérdida de datos | I | C | R | I |
| R10 | Problemas de seguridad | I | C | R | I |
| R11 | Errores en despliegue | I | C | R | I |
| R12 | Falla de infraestructura cloud | I | C | R | I |

* **Estrategias de Mitigación**

| Riesgo | Estrategia |
|--------|-----------|
| R1 | Implementar monitoreo del servidor, reinicio automático y uso de instancias redundantes en la nube para garantizar alta disponibilidad.|
| R2 | Permitir funcionamiento parcial offline o reintentos automáticos cuando se recupere la conexión del repartidor. |
| R3 | Establecer políticas de uso del dispositivo (carga previa) y notificaciones de batería baja en la aplicación. |
| R4 | Implementar manejo de errores, reintentos automáticos y uso de APIs alternativas en caso de falla. |
| R5 | Validar el etiquetado mediante códigos QR o verificación doble antes del despacho. |
| R6 | Definir protocolos de contacto (llamada, espera limitada) y reprogramación de entrega. |
| R7 | Validar coordenadas y permitir ajuste manual de ubicación por parte del usuario o repartidor. |
| R8 | Escalar recursos en la nube automáticamente (auto-scaling) y optimizar consultas al sistema. |
| R9 | Implementar backups automáticos periódicos y replicación de la base de datos. |
| R10 | Aplicar medidas de seguridad como autenticación, cifrado de datos y auditorías periódicas. |
| R11 | Usar entornos de prueba (staging) y despliegues controlados antes de pasar a producción. |
| R12 | Diseñar arquitectura tolerante a fallos y considerar multi-región o proveedores alternativos. |


</details>

</details>

## Pruebas Automáticas de Software

<details>
<summary> Ver Contenido </summary>

<details>
<summary>Servidor</summary>

## Gestión de horarios de repartidores

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Consulta de horarios de un repartidor | Unitaria | Se prueba el controlador de forma aislada utilizando mocks de la base de datos, validando entradas, existencia del usuario y respuestas sin interacción real con otros módulos |
| Manejo de errores en consulta de horarios | Unitaria | Se validan escenarios de error (id inválido, usuario inexistente, errores inesperados), asegurando robustez del controlador ante entradas incorrectas |
| Creación de horarios | Unitaria | Se valida la lógica de negocio del controlador (formato de datos, rangos de horas, solapamientos) sin depender de servicios externos, usando mocks |
| Reglas de negocio en creación de horarios (validaciones y solapamientos) | Unitaria | Se comprueba que las restricciones del dominio se cumplan correctamente antes de persistir datos, lo cual corresponde a lógica interna aislada |
| Actualización de horarios | Unitaria | Se prueba la modificación de datos validando entradas, existencia del recurso y conflictos, todo de forma aislada con mocks |
| Control de solapamientos en actualización | Unitaria | Se valida una regla crítica del negocio (no permitir traslapes) dentro del controlador sin necesidad de integración real con base de datos |
| Eliminación de horarios | Unitaria | Se verifica la eliminación lógica mediante mocks, validando parámetros y existencia sin interacción real con la base de datos |
| Validación de recepción de rutas por repartidor | Unitaria | Se prueba la lógica que determina si un repartidor puede recibir una ruta, evaluando múltiples condiciones (horario, disponibilidad, rutas existentes) de forma aislada |
| Validaciones de entrada en recepción de rutas (fecha, hora, formatos) | Unitaria | Se asegura que los datos de entrada cumplan formatos correctos antes de procesar la lógica, evitando errores en ejecución |
| Reglas de disponibilidad del repartidor (ocupado, sin horario, disponible) | Unitaria | Se validan diferentes escenarios del estado del repartidor, cubriendo completamente la lógica de decisión sin necesidad de pruebas de integración |

---

## Gestión de repartidores

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Creación de repartidores | Unitaria | Se prueba el controlador de forma aislada utilizando mocks de Prisma, validando creación exitosa, manejo de errores y restricciones como unicidad de email |
| Validaciones en creación de repartidores | Unitaria | Se asegura que los datos de entrada cumplan con las reglas de negocio antes de ser procesados, evitando inconsistencias en el sistema |
| Eliminación de repartidores | Unitaria | Se valida la lógica de eliminación incluyendo reglas de negocio como la restricción de no eliminar repartidores con entregas activas, utilizando transacciones mockeadas |
| Reglas de negocio en eliminación (entregas activas) | Unitaria | Se comprueba que el sistema respete restricciones críticas del dominio antes de eliminar datos, sin necesidad de conexión real a la base de datos |
| Actualización de repartidores | Unitaria | Se prueba la modificación de datos validando existencia, transformación de datos (email, password) y persistencia mediante mocks |
| Validaciones en actualización de repartidores | Unitaria | Se verifica que los campos enviados cumplan con formatos y restricciones antes de ejecutar la actualización |
| Consulta de repartidores (listado y por id) | Unitaria | Se valida la obtención de datos desde el controlador, simulando respuestas de base de datos y verificando estados como éxito y no encontrado |
| Manejo de errores en consulta de repartidores | Unitaria | Se cubren casos de id inválido y registros inexistentes, asegurando respuestas adecuadas del sistema |
| Consulta de repartidores disponibles por fecha | Unitaria | Se prueba la lógica de filtrado por fecha utilizando mocks, sin depender de lógica externa ni base de datos real |
| Validaciones de fecha en disponibilidad de repartidores | Unitaria | Se asegura que los parámetros de entrada relacionados con fechas cumplan formatos correctos, evitando errores en la lógica de negocio |

---

## Autenticación

### Pruebas de Controlador

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Autenticación de usuarios logísticos | Unitaria | Se prueba el controlador de forma aislada utilizando mocks del servicio de autenticación, validando el flujo completo de login sin dependencias externas |
| Validaciones de entrada en login logístico | Unitaria | Se asegura que los campos requeridos (email y password) estén presentes antes de procesar la solicitud, evitando errores en la lógica interna |
| Manejo de errores en login logístico | Unitaria | Se validan diferentes escenarios de error como credenciales inválidas, usuario no encontrado y errores internos, garantizando respuestas HTTP correctas |
| Autenticación de repartidores | Unitaria | Se valida el proceso de login específico para repartidores mediante mocks del servicio, asegurando correcta integración entre controlador y lógica de negocio |
| Validaciones de entrada en login de repartidores | Unitaria | Se comprueba que los datos enviados cumplan con los requisitos mínimos antes de ejecutar la lógica de autenticación |
| Manejo de errores en login de repartidores | Unitaria | Se cubren escenarios de error como credenciales incorrectas y usuarios inexistentes, asegurando robustez del sistema |
| Autenticación de clientes por código de pedido | Unitaria | Se prueba el acceso del cliente mediante código único, validando la respuesta del sistema sin necesidad de acceso real a base de datos |
| Validaciones de entrada en login de clientes | Unitaria | Se asegura que el código de pedido sea proporcionado antes de procesar la solicitud |
| Manejo de errores en login de clientes | Unitaria | Se validan errores como pedido no encontrado y fallos internos del sistema, garantizando respuestas controladas |

### Pruebas de servicio

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Autenticación de usuarios logísticos (servicio) | Unitaria | Se prueba la lógica del servicio de autenticación de forma aislada, simulando la base de datos con mocks y validando credenciales y respuesta esperada |
| Validación de credenciales en login logístico | Unitaria | Se verifica que el sistema detecte contraseñas incorrectas y lance errores específicos del dominio sin depender de controladores |
| Manejo de errores en autenticación logística | Unitaria | Se valida el lanzamiento de errores personalizados cuando el usuario no existe, asegurando control adecuado de excepciones |
| Búsqueda de usuarios por rol en autenticación | Unitaria | Se comprueba que las consultas a base de datos incluyan filtros correctos (como rol), garantizando coherencia en la lógica de negocio |
| Autenticación de repartidores (servicio) | Unitaria | Se prueba la lógica de autenticación específica para repartidores, validando interacción con la base de datos simulada |
| Manejo de errores en autenticación de repartidores | Unitaria | Se asegura que el sistema responda correctamente ante usuarios inexistentes o errores de autenticación |
| Autenticación de clientes por código de pedido (servicio) | Unitaria | Se valida la lógica que consulta datos mediante SQL directo, utilizando mocks para simular resultados sin ejecutar consultas reales |
| Manejo de resultados de consulta en login cliente | Unitaria | Se prueban diferentes escenarios de respuesta de la base de datos (vacío, null, múltiples resultados), garantizando comportamiento correcto |
| Validación de consulta SQL en autenticación de cliente | Unitaria | Se asegura que la consulta a base de datos se ejecute correctamente con los parámetros esperados |
| Manejo de errores en autenticación de clientes | Unitaria | Se valida el lanzamiento de errores cuando no se encuentra información asociada al código de pedido |
| Clases de error personalizadas | Unitaria | Se verifica que las clases de error mantengan nombres y mensajes adecuados, garantizando consistencia en el manejo de excepciones |

---

## Enrutamiento (Routing)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Obtención de rutas óptimas (controller) | Unitaria | Se prueba el controlador de forma aislada utilizando mocks del servicio de routing y del transformador a GeoJSON, validando el contrato HTTP sin ejecutar lógica real |
| Manejo de errores en obtención de rutas (controller) | Unitaria | Se valida que el controlador responda con código 500 cuando el servicio de routing falla |
| Integración con microservicio de optimización de rutas | Integración | Se prueba la comunicación con el servicio externo mediante fetch mockeado, validando construcción del request y procesamiento de la respuesta |
| Normalización de capacidades de repartidores | Unitaria | Se verifica la transformación de datos internos al formato requerido por el microservicio (idRepartidor, capacidadRepartidor) |
| Validación de estructura de respuesta del microservicio | Integración | Se comprueba que la respuesta contenga el formato esperado (rutas), lanzando error en caso contrario |
| Manejo de errores HTTP del microservicio de routing | Integración | Se validan distintos escenarios de error HTTP (422, 500, 503, etc.), asegurando correcta propagación del mensaje |
| Manejo de errores de red en routing | Integración | Se verifica el comportamiento cuando fetch falla, garantizando mensajes de error controlados |
| Validación de reglas de negocio en generación de rutas | Unitaria | Se comprueba que se detecten escenarios inválidos como rutas vacías o capacidad insuficiente |
| Transformación de rutas a formato GeoJSON | Unitaria | Se prueba la conversión de rutas a estructura GeoJSON (Feature/LineString) sin dependencias externas |
| Manejo de geometría en rutas (GeoJSON) | Unitaria | Se valida el uso de coordenadas reales o valores por defecto cuando no existen datos de geometría |

---

## Transformación y geolocalización (GeoJSON)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Optimización de rutas (controller) | Unitaria | Se prueba el controlador de forma aislada utilizando mocks del servicio de routing y transformación a GeoJSON, validando el contrato HTTP sin ejecutar lógica real |
| Manejo de errores en optimización de rutas (controller) | Unitaria | Se valida que el controlador responda correctamente ante fallos del servicio, garantizando códigos HTTP adecuados |
| Integración con microservicio de optimización de rutas | Integración | Se prueba la interacción con un servicio externo mediante fetch mockeado, validando construcción de request, envío de datos y procesamiento de respuesta |
| Normalización de datos para optimización de rutas | Unitaria | Se verifica la transformación de datos internos al formato requerido por el microservicio, asegurando consistencia en la comunicación |
| Validación de respuestas del microservicio de routing | Integración | Se comprueba que el sistema maneje correctamente respuestas válidas, inválidas o incompletas provenientes del servicio externo |
| Manejo de errores de red y HTTP en routing | Integración | Se validan distintos escenarios de error (fallos de red, respuestas HTTP con error, formatos incorrectos), asegurando robustez frente a dependencias externas |
| Validación de reglas de negocio en generación de rutas | Unitaria | Se comprueba que el sistema detecte condiciones inválidas como rutas vacías o capacidad insuficiente antes de retornar resultados |
| Transformación de rutas a formato GeoJSON | Unitaria | Se prueba la lógica de conversión de datos a formato GeoJSON sin dependencias externas, asegurando correcta serialización |
| Manejo de geometría en rutas (GeoJSON) | Unitaria | Se valida el comportamiento ante rutas con y sin coordenadas, incluyendo valores por defecto para garantizar consistencia de salida |

---

## Gestión de rutas (CRUD y lógica de negocio)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Listado de rutas (controller) | Unitaria | Se prueba el controlador de forma aislada mockeando el service, validando respuesta HTTP y estructura `{ rutasGuardadas }` |
| Manejo de errores en listado de rutas (controller) | Unitaria | Se valida que el controlador capture errores del service y responda con código 500 y mensaje adecuado |
| Validación de datos al guardar rutas (controller) | Unitaria | Se comprueba que el controlador rechace requests incompletos o con formato inválido (fecha, hora, rutas vacías, etc.) |
| Manejo de conflictos al guardar rutas (controller) | Unitaria | Se valida que errores de negocio como repartidores duplicados o ya asignados se traduzcan a códigos HTTP correctos (409) |
| Eliminación de rutas (controller) | Unitaria | Se verifica validación de parámetros y correcta delegación al service con respuesta HTTP esperada |
| Consulta de rutas por repartidor (controller) | Unitaria | Se prueba que el controlador procese parámetros correctamente y devuelva la información esperada |
| Consulta de detalle de ruta (controller) | Unitaria | Se valida la obtención de información detallada y manejo de errores cuando el ID es inválido |
| Actualización de estado de puntos (controller) | Unitaria | Se verifica validación de inputs y correcta llamada al service para actualizar estados |
| Finalización y cancelación de rutas (controller) | Unitaria | Se comprueba que el controlador gestione correctamente cambios de estado y errores asociados |
| Guardado de rutas con persistencia en MySQL y MongoDB | Integración | Se prueba la interacción con ambas bases de datos mockeadas, validando consistencia en la persistencia |
| Validación de fecha de reparto (service) | Unitaria | Se comprueba que fechas inválidas sean rechazadas antes de ejecutar lógica de negocio |
| Cálculo de carga y resumen de rutas | Unitaria | Se verifica la agregación de pesos y número de pedidos, ignorando valores inválidos como NaN |
| Validación de repartidores duplicados en lote | Unitaria | Se asegura que no se asignen múltiples rutas al mismo repartidor dentro de la misma operación |
| Validación de rutas existentes por fecha | Integración | Se verifica que no se creen rutas duplicadas para un mismo repartidor en una fecha determinada |
| Validación de puntos de entrega en rutas | Unitaria | Se comprueba que todos los puntos referenciados en una ruta existan en el lote recibido |
| Eliminación de rutas en múltiples fuentes de datos | Integración | Se valida que la eliminación impacte tanto en MySQL como en MongoDB de forma consistente |
| Transformación de datos combinados (MySQL + Mongo) | Integración | Se prueba la unión de datos de ambas fuentes para construir la respuesta final del sistema |
| Manejo de geometría en rutas | Unitaria | Se valida el tratamiento de coordenadas inválidas o inexistentes asegurando consistencia en la salida |
| Depuración de rutas antiguas | Integración | Se verifica la eliminación de registros vencidos en ambas bases de datos según reglas de negocio |
| Consulta de rutas por repartidor (service) | Integración | Se comprueba la consulta filtrada por fecha y repartidor, incluyendo agregación de datos |
| Consulta de detalle de ruta | Integración | Se valida la construcción completa del detalle combinando datos relacionales y documentos |
| Actualización de estado de ruta | Unitaria | Se prueba el cambio de estado en base de datos y manejo de casos donde la ruta no existe |
| Actualización de estado de puntos de entrega | Integración | Se verifica la actualización de múltiples documentos en MongoDB |
| Finalización de rutas | Integración | Se comprueba que el sistema actualice estado de ruta y puntos de entrega de forma consistente |
| Cancelación de rutas | Unitaria | Se valida el cambio de estado a cancelada y manejo de errores cuando la ruta no existe |

---

## WebSockets

### Handlers de WebSocket

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Inicialización de sesión de tracking (driver:start) | Unitaria | Se prueba el handler de sockets de forma aislada mockeando servicios, validando creación de sesión, unión a room y almacenamiento de datos en el socket |
| Manejo de errores al iniciar tracking (driver:start) | Unitaria | Se verifica que ante fallos al obtener la room se emita un evento de error al cliente |
| Validación de datos en envío de ubicación (driver:location) | Unitaria | Se comprueba que el handler valide la existencia de idRepartidor e idRuta antes de procesar la ubicación |
| Registro de posición del repartidor | Unitaria | Se valida que la posición enviada se almacene correctamente en el store con timestamp generado |
| Emisión de actualizaciones de ubicación | Integración | Se prueba la interacción entre socket y rooms para emitir eventos `location:update` a los clientes suscritos |
| Emisión de hitos de entrega (milestones) | Unitaria | Se verifica la lógica que dispara eventos según el ETA (≤ 2 min, ≤ 10 min), asegurando comportamiento en tiempo real |
| Unión de cliente a ruta (client:join) | Integración | Se valida la conexión del cliente a la room correspondiente y la sincronización inicial de datos |
| Sincronización de última ubicación al cliente | Unitaria | Se comprueba que, si existe una última posición, esta se envíe inmediatamente al cliente |
| Manejo de ausencia de última ubicación | Unitaria | Se valida que no se emita información cuando no existe posición previa, evitando datos inconsistentes |
| Manejo de errores al unirse a una ruta (client:join) | Unitaria | Se verifica que errores en la obtención de la room generen eventos de error adecuados |
| Finalización de tracking del repartidor (driver:finish) | Integración | Se prueba la eliminación de sesión y emisión de eventos a la room notificando finalización |
| Manejo de errores al finalizar tracking | Unitaria | Se valida que errores en la obtención de la room sean manejados correctamente mediante eventos de error |
| Manejo de desconexión de socket (disconnect) | Unitaria | Se asegura que el handler no falle ante desconexiones, independientemente de si existe o no un idRepartidor asociado |

### Gestión de rooms (Socket.IO)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Unión de socket a room (entrarARoom) | Integración | Se prueba la interacción entre Socket.IO y la base de datos (mock de Prisma), validando que el socket se una correctamente a la room correspondiente |
| Validación de existencia de socket (entrarARoom) | Unitaria | Se verifica que la función no ejecute lógica innecesaria cuando el socket no existe en la colección activa |
| Manejo de errores al obtener room (entrarARoom) | Integración | Se valida que errores provenientes de la base de datos se propaguen correctamente sin ejecutar acciones sobre el socket |
| Obtención de room por ID de ruta | Integración | Se prueba la consulta a base de datos para recuperar la room asociada a una ruta, asegurando correcta comunicación con Prisma |
| Validación de ruta inexistente en obtenerRoom | Unitaria | Se comprueba que el sistema lance un error cuando no existe la ruta solicitada |
| Validación de room nula en obtenerRoom | Unitaria | Se asegura que una ruta sin room asignada sea tratada como error, evitando inconsistencias en sockets |
| Manejo de errores de base de datos en obtenerRoom | Integración | Se verifica que fallos en la consulta a Prisma se propaguen correctamente al caller |
| Salida de socket de room (abandonarRoom) | Integración | Se valida que el socket abandone correctamente la room mediante integración con Socket.IO y consulta previa a base de datos |
| Validación de socket inexistente (abandonarRoom) | Unitaria | Se comprueba que la función no intente abandonar una room si el socket no está registrado |
| Manejo de errores al abandonar room | Integración | Se valida que errores al consultar la room se propaguen sin ejecutar acciones sobre el socket |

---

## Almacenamiento de tracking

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Creación de sesiones de tracking (crearSession) | Unitaria | Se valida la inicialización correcta de una sesión en memoria, asegurando estructura de datos consistente sin dependencias externas |
| Sobrescritura de sesiones existentes | Unitaria | Se comprueba que una sesión con el mismo ID se actualiza correctamente, evitando inconsistencias en el estado |
| Normalización de keys (número vs string) | Unitaria | Se verifica que el store maneje correctamente identificadores independientemente de su tipo, evitando errores de acceso |
| Obtención de última posición (obtenerUltimaPosicion) | Unitaria | Se prueba la lógica de recuperación de la posición más reciente, incluyendo casos sin datos |
| Manejo de sesiones inexistentes | Unitaria | Se valida que el sistema retorne valores seguros (null) cuando no hay datos, evitando fallos en ejecución |
| Obtención de sesión completa (obtenerSession) | Unitaria | Se asegura que el store retorne correctamente la información almacenada sin alteraciones |
| Eliminación de sesiones (eliminarSession) | Unitaria | Se prueba la eliminación de datos en memoria y que no genere errores si la sesión no existe |
| Agregado de posiciones (agregarPosicion) | Unitaria | Se valida la inserción de nuevas posiciones dentro de la sesión, asegurando consistencia de datos |
| Límite y orden de posiciones en memoria | Unitaria | Se comprueba que solo se mantengan las últimas 3 posiciones ordenadas por timestamp, optimizando uso de memoria |
| Descarte de posiciones antiguas | Unitaria | Se asegura que el sistema elimina correctamente datos obsoletos al superar el límite definido |

---

## Tracking de rutas

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Validación de parámetro rutaId | Unitaria | Se verifica que el controlador valide correctamente entradas inválidas (strings, negativos, cero), evitando procesamiento innecesario |
| Consulta de detalle de ruta | Unitaria | Se prueba el uso del servicio de rutas mediante mocks, asegurando correcta obtención de datos sin depender de servicios reales |
| Manejo de ruta inexistente | Unitaria | Se valida que el sistema responda con 404 cuando no se encuentra la ruta, garantizando consistencia en la API |
| Inicialización de tracking (crearSession) | Unitaria | Se comprueba que se crea la sesión correctamente en el store con los datos del repartidor y puntos de entrega |
| Actualización de estado de ruta | Unitaria | Se valida que el controlador invoque correctamente el servicio para cambiar el estado de la ruta |
| Actualización de puntosEntrega (EN_BODEGA → EN_ENTREGA) | Unitaria | Se asegura la correcta aplicación de reglas de negocio sobre los estados de entrega antes de iniciar tracking |
| Persistencia de cambios en MongoDB | Integración | Se verifica que los cambios en puntosEntrega se guarden correctamente mediante el modelo, simulando interacción con base de datos |
| Obtención de room de socket | Unitaria | Se prueba la integración con el servicio de rooms usando mocks, asegurando correcta asociación de la ruta con sockets |
| Respuesta exitosa al iniciar tracking | Unitaria | Se valida que el controlador retorne la estructura HTTP correcta con datos esperados |
| Manejo de errores en inicio de tracking | Unitaria | Se comprueba que errores del servicio sean capturados y devueltos como respuesta 500 |
| Obtención de ubicación del repartidor | Unitaria | Se valida que el controlador retorne correctamente la última posición desde el store |
| Manejo de ausencia de ubicación | Unitaria | Se asegura que el sistema responda con 404 cuando no hay datos disponibles |
| Manejo de errores al obtener ubicación | Unitaria | Se prueba la robustez del controlador ante fallos inesperados del store |
| Formateo de respuesta de ubicación | Unitaria | Se verifica que la respuesta incluya datos adicionales como tiempo relativo ("hace"), mejorando la experiencia del cliente |

---

## Vista cliente

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Validación de parámetro código de pedido | Unitaria | Se verifica que el controlador valide correctamente la entrada, evitando consultas innecesarias a la base de datos |
| Manejo de código vacío o inválido | Unitaria | Se asegura que entradas vacías o con solo espacios sean rechazadas con respuesta adecuada |
| Consulta de punto de entrega en base de datos | Integración | Se prueba la interacción con el modelo de MongoDB mediante mocks, validando la estructura de la consulta |
| Manejo de punto de entrega inexistente | Unitaria | Se valida que el sistema responda con 404 cuando no se encuentra el pedido |
| Manejo de rutas sin puntos de entrega | Unitaria | Se comprueba que el sistema maneje correctamente casos donde la ruta existe pero no contiene datos relevantes |
| Respuesta exitosa con punto de entrega | Unitaria | Se valida que el controlador retorne correctamente la información esperada del punto de entrega |
| Manejo de errores de base de datos | Integración | Se asegura que fallos en la consulta sean capturados y respondidos con código 500 |
| Construcción correcta de la query | Unitaria | Se verifica que la consulta a MongoDB utilice los parámetros correctos y filtros adecuados |
| Normalización del código de pedido (trim) | Unitaria | Se comprueba que el controlador elimine espacios innecesarios antes de realizar la consulta |
| Manejo de múltiples coincidencias | Unitaria | Se valida que el sistema retorne solo el primer punto de entrega cuando existen múltiples resultados |

</details>

<details>
<summary>Servicio de Enrutamiento</summary>

## API de optimización de rutas (test_api)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Verificación de salud del servicio (/health) | Integración | Se prueba el endpoint HTTP completo utilizando TestClient, validando que el servicio esté disponible sin mocks |
| Optimización de rutas con request válido | Integración | Se valida el flujo completo del endpoint /optimizar simulando el servicio de optimización mediante mocks, asegurando respuesta HTTP correcta |
| Validación de estructura de respuesta | Integración | Se comprueba que el API retorne el formato esperado (rutas, geometría, distancia, tiempo), garantizando contrato con el cliente |
| Manejo de request sin puntos de entrega | Integración | Se verifica que el sistema rechace entradas inválidas aunque pasen validación inicial de esquema (Pydantic) |
| Manejo de request sin repartidores | Integración | Se valida que el endpoint controle correctamente escenarios donde no hay capacidad de distribución |
| Manejo de capacidad insuficiente | Integración | Se prueba que errores de negocio (ValueError del servicio) se traduzcan correctamente a códigos HTTP (422) |
| Validación de request incompleto | Integración | Se asegura que el framework (FastAPI/Pydantic) rechace automáticamente payloads incompletos con código 422 |
| Validación de alias en parámetros (idRepartidor) | Integración | Se comprueba que el mapeo de campos (alias) funcione correctamente entre el request y el modelo interno |
| Serialización de modelos de respuesta | Integración | Se valida que los modelos (OptimizacionResponse, RutaRepartidor) se conviertan correctamente a JSON |
| Manejo de tipos de datos en respuesta | Integración | Se verifica que los tipos retornados (int, float, list) sean consistentes con el contrato del API|

---
## Servicio de optimización (test_service)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Ejecución completa del método `optimizar` | Unitaria | Se valida que el servicio orqueste correctamente los servicios internos (matrix, routing, geometry) mediante mocks, sin dependencias externas |
| Llamadas a servicios internos (matriz, routing, geometría) | Unitaria | Se comprueba que los métodos `get_matriz_distancias`, `get_matriz_tiempos` y `resolver_rutas` sean invocados correctamente |
| Cálculo de tiempo estimado de rutas | Unitaria | Se valida que el servicio actualice correctamente el `tiempo_estimado` a partir de la matriz de tiempos |
| Integración lógica entre servicios internos | Unitaria | Se verifica la correcta combinación de resultados entre matrix_service, routing_service y geometry_service |
| Generación de geometría de rutas | Unitaria | Se asegura que el servicio de geometría sea invocado y su resultado se integre correctamente en la respuesta final |

---

## Cálculo de tiempo

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Cálculo de tiempo para ruta válida | Unitaria | Se prueba la función interna `__calcular_tiempo` validando la suma correcta de tiempos entre depósito y puntos de entrega |
| Cálculo de tiempo con ruta inversa | Unitaria | Se valida que el orden de las paradas afecte correctamente el resultado del tiempo total |
| Cálculo de tiempo con una sola parada | Unitaria | Se comprueba que el cálculo funcione correctamente cuando solo existe un punto de entrega |
| Cálculo de tiempo con múltiples paradas | Unitaria | Se valida el cálculo acumulativo de tiempos en rutas con varios puntos de entrega |

---

## Casos borde en cálculo de tiempo

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Manejo de rutas con un solo punto | Unitaria | Se asegura que el sistema calcule correctamente el tiempo desde el depósito sin errores |
| Manejo de rutas con múltiples puntos | Unitaria | Se valida que el algoritmo escale correctamente con múltiples nodos en la ruta |
| Consistencia en índices de matriz de tiempos | Unitaria | Se comprueba que la correspondencia entre IDs de puntos y posiciones en la matriz sea correcta |

---

## Modelos de dominio

### Modelo PuntoEntrega

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Creación de punto de entrega válido | Unitaria | Se verifica que el modelo almacene correctamente los atributos (id, latitud, longitud, peso) |

### Modelo CapacidadRepartidor

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Creación con alias (`idRepartidor`, `capacidadRepartidor`) | Unitaria | Se valida que el modelo soporte correctamente aliases definidos en el esquema |
| Creación sin alias (`id`, `capacidad`) | Unitaria | Se comprueba compatibilidad con nombres internos del modelo sin uso de alias |

---

## Fixtures y datos de entrada

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Creación de request válido de optimización | Unitaria | Se asegura que el objeto `OptimizacionRequest` se construya correctamente con datos de prueba |
| Inicialización de puntos de entrega | Unitaria | Se valida que los fixtures generen datos consistentes para pruebas repetibles |
| Inicialización de capacidades de repartidores | Unitaria | Se comprueba que los datos de capacidades sean válidos para la lógica del servicio |
| Simulación de matrices de distancia y tiempo | Unitaria | Se garantiza que los mocks representen correctamente la estructura esperada por el servicio |

</details>

<details>
<summary>Cliente</summary>

## Módulo de entregas (client)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Carga inicial de rutas | Integración | Se valida el flujo completo del componente al realizar fetch, mostrando estado de carga y posteriormente las rutas |
| Visualización de rutas activas | Integración | Se comprueba que las rutas con estado "en ruta" se rendericen correctamente en la interfaz |
| Integración con visualización en mapa | Integración | Se verifica que la función `visualizarRutasEnMapa` sea llamada con los parámetros correctos según el estado de la UI |
| Manejo de estado sin rutas activas | Integración | Se valida que el sistema muestre mensaje informativo y limpie el mapa cuando no hay rutas disponibles |
| Renderizado del botón "Ver todas" | Unitaria | Se asegura que el botón aparezca cuando no hay rutas activas, permitiendo interacción del usuario |
| Selección de ruta | Integración | Se prueba la interacción del usuario al seleccionar una ruta, verificando cambios en el estado (`aria-pressed`) |
| Deselección de ruta | Integración | Se valida que al volver a hacer clic sobre una ruta seleccionada, esta se deseleccione correctamente |
| Cambio entre rutas seleccionadas | Integración | Se comprueba que el usuario pueda cambiar entre distintas rutas activas y que el estado se actualice correctamente |
| Restablecimiento de vista ("Ver todas") | Integración | Se verifica que al presionar "Ver todas" se limpie la selección y se actualice el mapa |
| Filtrado de rutas activas para el mapa | Unitaria | Se valida que solo las rutas con estado "en ruta" sean consideradas para visualización |
| Manejo de respuesta asincrónica (fetch pendiente) | Integración | Se prueba el comportamiento del componente mientras la promesa de fetch no ha sido resuelta |
| Manejo de error en fetch | Integración | Se verifica que el sistema maneje correctamente errores HTTP mostrando estado seguro y registrando errores en consola |
| Mock de componentes externos (MapaInteractivo, RutaResumenCard) | Unitaria | Se asegura aislamiento del componente bajo prueba evitando dependencias visuales o complejas |
| Renderizado dinámico de rutas | Integración | Se valida que múltiples rutas se muestren correctamente según la respuesta del backend |
| Interacción accesible con rutas (aria-pressed) | Unitaria | Se comprueba que el estado de selección sea accesible mediante atributos ARIA |

---

## Historial de rutas (módulo client)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Visualización de skeletons durante carga inicial | Unitaria | Se valida el estado de carga mientras la promesa de fetch no se resuelve, asegurando feedback visual al usuario |
| Renderizado de rutas tras respuesta exitosa | Integración | Se comprueba que los datos obtenidos del API se rendericen correctamente en la interfaz |
| Manejo de error HTTP en carga inicial | Integración | Se valida que el sistema muestre mensajes adecuados cuando el backend responde con error |
| Manejo de errores de red | Integración | Se asegura que fallos de conectividad sean capturados y mostrados al usuario |
| Visualización de estado vacío (sin rutas) | Integración | Se verifica que la UI muestre mensajes adecuados cuando no hay datos disponibles |
| Llamado correcto al endpoint de rutas | Integración | Se valida que el fetch se realice a la URL esperada al montar el componente |
| Conteo de rutas encontradas | Unitaria | Se comprueba que el contador refleje correctamente la cantidad de rutas cargadas |
| Cambio de contador al modo pedidos | Unitaria | Se valida que el contador cambie dinámicamente según el contexto (rutas vs pedidos) |
| Filtrado por nombre de repartidor | Unitaria | Se asegura que el buscador filtre correctamente por atributos del repartidor |
| Filtrado por código de seguimiento | Unitaria | Se valida la búsqueda por identificadores únicos de pedidos |
| Manejo de búsqueda sin coincidencias | Unitaria | Se comprueba que el sistema muestre estado vacío cuando no hay resultados |
| Filtrado de pedidos por estado | Unitaria | Se valida la lógica de filtrado sobre atributos específicos de pedidos |
| Filtrado por fecha de reparto | Unitaria | Se comprueba que el filtro por fecha funcione correctamente sobre las rutas |
| Población del select de repartidores | Unitaria | Se asegura que el selector incluya todos los repartidores disponibles |
| Filtrado por repartidor seleccionado | Unitaria | Se valida que la selección en el dropdown filtre correctamente los datos |
| Selección de ruta cambia a modo pedidos | Integración | Se comprueba la interacción entre componentes y cambio de vista al seleccionar una ruta |
| Visualización de pedidos de una ruta | Integración | Se valida que los pedidos asociados a una ruta se muestren correctamente |
| Aparición del botón "Limpiar filtros" | Unitaria | Se verifica que el botón aparezca solo cuando hay filtros activos |
| Deselección de ruta oculta botón limpiar | Unitaria | Se asegura que la UI vuelva al estado original al deseleccionar |
| Renderizado de información de pedidos | Unitaria | Se comprueba que datos como cliente y dirección se muestren correctamente |
| Visualización del nombre del repartidor en pedidos | Unitaria | Se valida la consistencia de datos entre rutas y pedidos |
| Selección de pedido filtra su ruta asociada | Integración | Se prueba la navegación inversa desde pedido hacia su ruta correspondiente |
| Ocultamiento de botón limpiar sin filtros | Unitaria | Se asegura que el botón no aparezca en estado inicial |
| Activación de botón limpiar al buscar | Unitaria | Se valida que el sistema detecte filtros activos en el buscador |
| Reset de filtros con botón limpiar | Integración | Se comprueba que todos los filtros se reinicien correctamente |
| Presencia de botones de vista (Grid/Lista) | Unitaria | Se valida que las opciones de visualización estén disponibles en la UI |
| Cambio a vista lista | Unitaria | Se verifica que la clase CSS correspondiente se aplique correctamente |
| Recarga manual de datos | Integración | Se prueba que el botón recargar dispare nuevamente la consulta al API |
| Modo inicial en rutas | Unitaria | Se asegura que la vista por defecto sea rutas |
| Cambio de placeholder según modo | Unitaria | Se valida que el input de búsqueda se adapte al contexto |
| Cambio de descripción del encabezado | Unitaria | Se comprueba que el texto informativo cambie según el modo activo |

---

## Módulo de gestión de horarios de repartidores (useHorariosRepartidor)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Carga de horarios ordenados por día, hora e id | Unidad | Se valida la lógica interna del hook asegurando consistencia en el ordenamiento de datos recibidos del API |
| Manejo de errores en carga de horarios | Unidad | Se comprueba que el hook capture errores del backend, actualice el estado de error y los propague correctamente |
| Creación de horario y actualización del estado local | Unidad | Se verifica que al crear una nueva franja se agregue correctamente al estado y se limpie cualquier error previo |
| Manejo de error al crear horario | Unidad | Se valida que fallos del API no dejen el estado en procesamiento y lancen el error correspondiente |
| Actualización de horario existente | Unidad | Se comprueba que el hook reemplace correctamente la franja modificada sin afectar las demás |
| Manejo de error al actualizar horario | Unidad | Se asegura que errores del backend no rompan el estado interno ni dejen flags activos |
| Eliminación de horario del estado local | Unidad | Se valida que al eliminar una franja se actualice correctamente el estado sin necesidad de recargar |
| Manejo de error al eliminar horario | Unidad | Se verifica que fallos en eliminación no dejen el estado inconsistente |
| Reseteo completo del estado con limpiarHorarios | Unidad | Se asegura que el hook pueda volver a su estado inicial eliminando datos, errores y flags |
| Manejo de estados de carga y procesamiento | Unidad | Se valida que los flags cargandoHorarios y procesandoHorarios reflejen correctamente el ciclo de vida de las operaciones |

---

## Módulo de autenticación (login)

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Cambio entre modo cliente y usuario | Integración | Se valida la interacción del usuario con la UI y el cambio dinámico de vistas dentro del componente |
| Visualización de estados de carga y error | Integración | Se comprueba que el estado global de autenticación se refleje correctamente en la interfaz (inputs deshabilitados y mensajes) |
| Validación de código vacío para cliente | Integración | Se asegura que no se envíen solicitudes inválidas al backend y se muestre feedback adecuado al usuario |
| Autenticación de cliente y redirección | Integración | Se valida el flujo completo desde ingreso de código hasta navegación a la vista correspondiente |
| Autenticación de usuario logístico y redirección | Integración | Se comprueba el flujo completo de login con credenciales y redirección al módulo logístico |
| Manejo de errores en login logístico | Integración | Se verifica que errores en autenticación sean capturados y no generen navegación incorrecta |
| Manejo de errores en login de cliente | Integración | Se valida que fallos en autenticación de cliente se manejen correctamente sin romper el flujo de la app |

---

## Módulo de gestión de repartidores

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Renderizado de lista de repartidores y acciones | Integración | Se valida que la UI muestre correctamente los datos provenientes del hook junto con las acciones disponibles |
| Visualización de estado de carga | Integración | Se comprueba que el sistema informe adecuadamente cuando los datos están siendo cargados |
| Manejo de estado vacío | Integración | Se asegura que la interfaz muestre un mensaje claro cuando no existen repartidores registrados |
| Visualización de errores del hook | Integración | Se valida que los errores del backend o lógica se reflejen correctamente en la UI |
| Deshabilitación de acciones durante procesamiento | Integración | Se comprueba que se bloqueen interacciones mientras se ejecutan operaciones críticas |
| Apertura de diálogo para crear repartidor | Integración | Se valida la interacción con SweetAlert y la correcta configuración del formulario |
| Validación de campos obligatorios en creación | Integración | Se asegura que no se envíen datos incompletos al backend |
| Validación de correo duplicado en creación | Integración | Se comprueba la lógica de negocio para evitar registros con emails repetidos |
| Validación de formato y valores de capacidad | Integración | Se verifica que la capacidad del vehículo cumpla restricciones mínimas |
| Cancelación de creación de repartidor | Integración | Se asegura que no se ejecuten acciones si el usuario cancela la operación |
| Creación exitosa de repartidor | Integración | Se valida el flujo completo incluyendo llamada al hook y confirmación visual |
| Manejo de error al crear repartidor | Integración | Se comprueba que fallos en backend se comuniquen correctamente al usuario |
| Validación de cambios en edición | Integración | Se asegura que no se envíen actualizaciones si no hay modificaciones |
| Edición de repartidor exitosa | Integración | Se valida la actualización de datos y la confirmación visual al usuario |
| Validaciones en edición (nombre, correo, duplicados, capacidad) | Integración | Se comprueba la consistencia de reglas de negocio en la modificación de datos |
| Cancelación de edición | Integración | Se asegura que no se ejecuten cambios si el usuario cancela |
| Eliminación de repartidor con confirmación | Integración | Se valida el flujo completo de eliminación con confirmación del usuario |
| Manejo de error en actualización | Integración | Se verifica que errores al editar no rompan la experiencia del usuario |
| Manejo de error en eliminación | Integración | Se asegura que fallos al eliminar se comuniquen correctamente |
| Cancelación de eliminación | Integración | Se valida que no se eliminen registros sin confirmación explícita |

---

## Hook de repartidores

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Carga de repartidores ordenados por id | Unidad | Se valida que los datos obtenidos del backend sean correctamente ordenados antes de almacenarse |
| Manejo de error en carga de repartidores | Unidad | Se comprueba que cuando la API responde con error, este se capture y se refleje en el estado |
| Creación de repartidor exitosa | Unidad | Se valida que un nuevo repartidor se agregue correctamente al estado local |
| Manejo de error en creación de repartidor | Unidad | Se asegura que errores en la API no dejen el estado en un estado inconsistente |
| Actualización de repartidor por id | Unidad | Se comprueba que un repartidor existente sea reemplazado correctamente en el estado |
| Manejo de error en actualización | Unidad | Se valida que los errores durante la actualización sean propagados correctamente |
| Eliminación de repartidor | Unidad | Se asegura que el repartidor sea removido correctamente del estado local |
| Manejo de error en eliminación | Unidad | Se comprueba que fallos en la eliminación no afecten negativamente el estado del sistema |

---

## Módulo de visión cliente

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Normalización de estado EN_ENTREGA a "En camino" | Integración | Se valida que los estados internos del sistema se traduzcan correctamente a valores entendibles por el usuario |
| Visualización de información del cliente y código de entrega | Integración | Se comprueba que los datos del usuario autenticado se muestren correctamente en la interfaz |
| Representación de pedido entregado con progreso completo | Integración | Se asegura que el flujo visual refleje correctamente cuando una entrega ha finalizado |
| Representación de estado pendiente con paso activo | Integración | Se valida que el progreso del pedido se ubique correctamente según su estado |
| Manejo de estado fallido con estilos visuales | Integración | Se comprueba que los errores se representen de forma clara mediante estilos diferenciados |
| Renderizado con usuario nulo (estado por defecto) | Integración | Se asegura que la aplicación maneje correctamente la ausencia de sesión sin romper la UI |
| Cierre de sesión y redirección a login | Integración | Se valida la interacción del usuario para salir del sistema y la correcta navegación posterior |

## Módulo de visión logística

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Renderizado de vista por defecto (Planeación) | Integración | Se valida que el módulo cargue inicialmente la vista principal esperada al iniciar |
| Navegación a módulo de repartidores | Integración | Se comprueba que la interacción con el menú permite cambiar correctamente entre vistas |
| Navegación a vista de entregas | Integración | Se asegura que el usuario pueda acceder al módulo de entregas desde el header |
| Navegación a dashboard | Integración | Se valida que el sistema permita visualizar métricas y estadísticas desde la navegación principal |
| Navegación a historial de rutas | Integración | Se comprueba que el usuario pueda acceder al historial y que el contenido se renderice correctamente |

</details>

---

### Herramientas utilizadas

- Para la implementación de pruebas en el proyecto se tomó la decisión de utilizar Vitest tanto en el cliente como en el servidor desarrollados con Node.js, TypeScript y React, mientras que para el servicio independiente de routing_service se emplea pytest.

La elección de Vitest se basó principalmente en la necesidad de mantener una uniformidad en la escritura y estructura de las pruebas a lo largo del proyecto principal. En lugar de utilizar herramientas distintas como Mocha para backend y otra librería diferente para frontend, se optó por una única solución que permite trabajar con una misma sintaxis, reduciendo la curva de aprendizaje y facilitando el mantenimiento del código de pruebas.

Por otro lado, en el caso del routing_service, se decidió utilizar pytest debido a que este servicio está desarrollado en Python, y pytest es una herramienta robusta, ampliamente adoptada y especialmente adecuada para este entorno.

---

### Estrategia de pruebas

- La estrategia de pruebas se basa en la validación de los principales comportamientos del sistema mediante la cobertura de casos relevantes, casos límite y escenarios esperados.

Se implementarán pruebas unitarias separando las responsabilidades por capas, especialmente entre controllers y servicios, con el objetivo de validar cada componente de forma aislada. Para esto, en el cliente y servidor se utilizará Vitest, mientras que en el routing_service se empleará pytest.

---

### Cobertura (Coverage)

- Cobertura del server
<img width="868" height="896" alt="image" src="https://github.com/user-attachments/assets/f0560312-780c-4310-87a0-aa51f5d0b9ef" />

- Cobertura del client
<img width="1183" height="891" alt="image" src="https://github.com/user-attachments/assets/0589f439-2ff2-4cb7-a4eb-a6e40e7cfff3" />

- Covertura de routing_service
<img width="1035" height="647" alt="image" src="https://github.com/user-attachments/assets/4f096232-818b-42c8-b348-59436723b0b5" />


</details>

---

## Protocolo Pruebas de Usabilidad

<details>
<summary> Ver Contenido </summary>

<details>
<summary> E1 Visualización del mapa </summary>

## Muestra

- logísticos
- clientes 
- repartidores 

---

### Hipótesis #1: Interacción básica y control del mapa

Si el mapa permite interacción fluida (moverse, hacer zoom y explorar) sin retrasos ni comportamientos inesperados, entonces los usuarios podrán manipularlo sin frustración ni necesidad de aprendizaje previo, manteniendo una experiencia de uso natural.

#### Preguntas previas
1. ¿Qué suele hacer normalmente cuando usa un mapa (mover, hacer zoom, buscar)?
2. ¿Ha tenido problemas usando mapas dentro de otras aplicaciones?

#### Tarea #1
**Escenario:**
Se encuentra revisando el mapa antes de iniciar sus actividades y desea explorar la zona de operación.

**Instrucción:**
Manipule el mapa libremente (muévalo, haga zoom y explore diferentes zonas).

#### Preguntas durante
1. ¿El mapa responde como usted esperaba?
2. ¿Hay algo que no funcione como en otros mapas que ha usado?
3. ¿Siente algún retraso o dificultad al interactuar?

#### Preguntas posteriores
1. ¿Le resultó natural interactuar con el mapa?
2. ¿Encontró algo incómodo o diferente a lo esperado?

#### Criterios de evaluación
- **Eficacia:** 5 de 5 usuarios logran interactuar con el mapa (zoom y desplazamiento) sin errores.
- **Eficiencia:** Interacciones realizadas sin pausas prolongadas ni bloqueos (>2s).
- **Satisfacción:** 80% de usuarios perciben la interacción como fluida y familiar.

---

### Hipótesis #2: Identificación de pedidos mediante marcadores

Si los pedidos se representan como marcadores visualmente diferenciados en el mapa, entonces los usuarios podrán identificar rápidamente las ubicaciones de entrega sin errores, mejorando la eficacia en la interpretación de la información.

#### Preguntas previas
1. ¿Cómo identifica normalmente ubicaciones de entrega en un mapa?
2. ¿Qué elementos visuales le ayudan a diferenciar puntos en un mapa?

#### Tarea #2
**Escenario:**
Debe revisar los pedidos asignados para el día y ubicar sus puntos de entrega.

**Instrucción:**
Identifique en el mapa los pedidos disponibles y sus ubicaciones.

#### Preguntas durante
1. ¿Puede identificar fácilmente los pedidos?
2. ¿Qué cree que representa cada marcador?
3. ¿Hay algo confuso en los íconos o colores?

#### Preguntas posteriores
1. ¿Tuvo dificultades para distinguir los pedidos?
2. ¿Los marcadores le parecieron claros y útiles?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente los pedidos en el mapa.
- **Eficiencia:** 4 de 5 usuarios lo logran en menos de 15 segundos.
- **Satisfacción:** 80% consideran los marcadores claros y comprensibles.

---

### Hipótesis #3: Validez y confianza en las ubicaciones

Si los marcadores corresponden a direcciones válidas y precisas, entonces los usuarios confiarán en la información mostrada y podrán planificar rutas sin verificar fuentes externas, mejorando la experiencia y reduciendo fricción.

#### Preguntas previas
1. ¿Qué tan importante es para usted que una dirección sea precisa en un mapa?
2. ¿Ha tenido problemas antes con direcciones incorrectas?

#### Tarea #3
**Escenario:**
Necesita validar que los pedidos mostrados tienen ubicaciones correctas antes de planificar su ruta.

**Instrucción:**
Revise algunos pedidos en el mapa y determine si sus ubicaciones parecen correctas.

#### Preguntas durante
1. ¿Confía en las ubicaciones que está viendo?
2. ¿Algo le hace dudar de la precisión?

#### Preguntas posteriores
1. ¿Sintió necesidad de verificar la información en otro medio?
2. ¿Qué le daría más confianza en las ubicaciones?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios confirman correctamente la validez de las ubicaciones.
- **Eficiencia:** Validación realizada en menos de 20 segundos.
- **Satisfacción:** 80% reportan confianza en los datos mostrados.

</details>

<details>
<summary> E2 Gestión logística de pedidos </summary>

## Muestra

- logísticos con experiencia en gestión de pedidos


---

### Hipótesis #1: Registro de puntos de entrega sin fricción

Si el formulario para agregar puntos de entrega presenta los campos de manera clara y en un orden lógico, entonces los usuarios podrán registrar un punto completo sin errores ni omisiones, reduciendo el tiempo de ingreso de información.

#### Preguntas previas
1. ¿Cómo registra actualmente la información de entregas o pedidos?
2. ¿Qué información considera indispensable al crear un punto de entrega?

#### Tarea #1
**Escenario:**
Debe registrar un nuevo punto de entrega para un cliente.

**Instrucción:**
Agregue un punto de entrega con la siguiente información:
- Cliente: Empresa XYZ  
- Celular: 3001234567  
- Dirección: (una dirección real en Colombia)  
- Peso: 5 kg  
- Descripción: Entrega de productos electrónicos  

#### Preguntas durante
1. ¿Hay algún campo que no entienda?
2. ¿Duda en qué información debe ingresar en algún momento?
3. ¿Hay algo que le haga detenerse o pensar demasiado?

#### Preguntas posteriores
1. ¿Le resultó fácil completar el formulario?
2. ¿Qué campo le generó más dificultad?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios completan el formulario correctamente sin errores.
- **Eficiencia:** 4 de 5 usuarios lo completan en menos de 60 segundos.
- **Satisfacción:** 80% consideran el formulario claro y fácil de usar.

---

### Hipótesis #2: Búsqueda y validación de direcciones

Si el sistema permite buscar direcciones en texto y las convierte automáticamente en ubicaciones válidas, entonces los usuarios podrán ingresar direcciones correctas sin necesidad de conocimientos técnicos, aumentando la confianza en los datos.

#### Preguntas previas
1. ¿Cómo suele buscar direcciones cuando usa aplicaciones como mapas?
2. ¿Ha tenido problemas ingresando direcciones en sistemas?

#### Tarea #2
**Escenario:**
Debe ingresar la dirección de un nuevo punto de entrega.

**Instrucción:**
Escriba una dirección real en Colombia y selecciónela desde el sistema.

#### Preguntas durante
1. ¿El sistema le sugiere direcciones útiles?
2. ¿Está seguro de que la dirección seleccionada es correcta?
3. ¿Algo le genera duda en este proceso?

#### Preguntas posteriores
1. ¿Confía en que la dirección quedó bien registrada?
2. ¿Qué mejoraría del proceso de búsqueda?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios ingresan una dirección válida correctamente.
- **Eficiencia:** 4 de 5 usuarios completan la acción en menos de 30 segundos.
- **Satisfacción:** 80% confían en la precisión de la dirección registrada.

---

### Hipótesis #3: Edición de puntos de entrega sin errores

Si el sistema permite editar fácilmente la información de un punto de entrega y refleja los cambios de forma inmediata, entonces los usuarios podrán corregir errores sin afectar su flujo de trabajo.

#### Preguntas previas
1. ¿Con qué frecuencia necesita modificar información de pedidos?
2. ¿Qué tan importante es poder editar rápidamente un punto de entrega?

#### Tarea #3
**Escenario:**
Se da cuenta de que un pedido tiene información incorrecta.

**Instrucción:**
Edite un punto de entrega existente cambiando el número de celular y la descripción.

#### Preguntas durante
1. ¿Le fue fácil encontrar la opción de editar?
2. ¿Tiene claro qué información está modificando?
3. ¿Algo le genera inseguridad al hacer el cambio?

#### Preguntas posteriores
1. ¿Sintió que los cambios se guardaron correctamente?
2. ¿Qué mejoraría del proceso de edición?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios editan correctamente el punto de entrega.
- **Eficiencia:** 4 de 5 usuarios realizan la edición en menos de 40 segundos.
- **Satisfacción:** 80% perciben el proceso como claro y confiable.

</details>

<details>
<summary> E3 Gestión de repartidores </summary>

## Muestra

- usuarios logísticos

---

### Hipótesis #1: Gestión integral y comprensible de repartidores

Si el sistema presenta de forma clara y organizada toda la información relevante del repartidor (datos generales, capacidad, tipo de vehículo y restricciones operativas), entonces los usuarios podrán crear, editar y eliminar repartidores correctamente sin cometer errores que afecten la operación.

#### Preguntas previas
1. ¿Qué información considera necesaria para gestionar correctamente un repartidor?
2. ¿Ha tenido problemas por información incompleta o incorrecta en otros sistemas?

#### Tarea #1
**Escenario:**
Debe registrar y administrar repartidores para asegurar la operación del día.

**Instrucción:**
- Cree un nuevo repartidor ingresando todos los datos requeridos.
- Modifique la información de un repartidor existente.
- Intente eliminar un repartidor (uno con entregas activas y otro sin ellas).

#### Preguntas durante
1. ¿Tiene claro qué información debe ingresar?
2. ¿Algún campo le genera duda o no entiende su propósito?
3. ¿El sistema le explica claramente las restricciones (por ejemplo, eliminación)?

#### Preguntas posteriores
1. ¿Sintió que la información del repartidor es suficiente para operar?
2. ¿Qué dato considera que falta o podría ser más claro?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios gestionan correctamente repartidores sin omitir datos clave.
- **Eficiencia:** Tareas completadas en menos de 2 minutos.
- **Satisfacción:** 80% perciben la información como clara y suficiente para la operación.

--- 

### Hipótesis #2: Asignación de rutas basada en disponibilidad real y restricciones operativas

Si el sistema integra claramente el el horario del repartidor (activo/inactivo), junto con restricciones operativas (capacidad, asignaciones previas y estado actual), entonces los usuarios podrán asignar rutas correctamente sin cometer errores, confiando en que el sistema previene asignaciones inválidas.

#### Preguntas previas
1. ¿Cómo controla actualmente la disponibilidad de repartidores?
2. ¿Qué factores considera al asignar rutas a repartidores?
3. ¿Ha tenido problemas asignando tareas a personal no disponible?

#### Tarea #2
**Escenario:**
Debe asignar rutas a los repartidores disponibles para iniciar la operación del día.

**Instrucción:**
- Asigne y modifique horarios de varios repartidores, identificando cuáles quedan activos e inactivos.
- Asigne rutas a repartidores disponibles.
- Intente asignar una ruta a un repartidor fuera de horario o no disponible.
- Intente asignar múltiples rutas a un mismo repartidor.
- Considere la capacidad del repartidor al realizar la asignación.

#### Preguntas durante
1. ¿Algo le genera duda al definir horarios?
2. ¿Puede identificar fácilmente qué repartidores están disponibles?
3. ¿El sistema le impide realizar asignaciones incorrectas?
4. ¿Entiende por qué no puede asignar una ruta en ciertos casos?

#### Preguntas posteriores
1. ¿Qué haría más claro este proceso de gestión de horarios?
2. ¿Confía en que las asignaciones realizadas son correctas?
3. ¿El sistema le ayudó a evitar errores?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios asignan rutas respetando disponibilidad, horario y capacidad.
- **Eficiencia:** Asignaciones realizadas en menos de 2 minutos.
- **Satisfacción:** 80% perciben que el sistema previene errores y facilita la toma de decisiones.

---

### Hipótesis #3: Comprensión visual de rutas asignadas

Si el sistema muestra las rutas en el mapa con diferenciación visual (colores por repartidor) y permite filtrar por repartidor, entonces los usuarios podrán entender rápidamente la distribución de entregas y validar asignaciones sin confusión.

#### Preguntas previas
1. ¿Cómo suele analizar rutas en un mapa?
2. ¿Qué le ayuda a entender múltiples rutas al mismo tiempo?

#### Tarea #3
**Escenario:**
Desea revisar cómo quedaron distribuidas las rutas entre los repartidores.

**Instrucción:**
- Observe todas las rutas en el mapa.
- Seleccione un repartidor específico y analice su ruta.

#### Preguntas durante
1. ¿Puede diferenciar fácilmente las rutas?
2. ¿Le resulta claro qué ruta pertenece a cada repartidor?
3. ¿El filtro por repartidor le ayuda?

#### Preguntas posteriores
1. ¿Le resultó fácil entender la distribución de rutas?
2. ¿Qué mejoraría de la visualización?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios interpretan correctamente las rutas asignadas.
- **Eficiencia:** Comprensión lograda en menos de 30 segundos.
- **Satisfacción:** 80% consideran clara la visualización.

</details>

<details>
<summary> E4 Generación y gestión de rutas óptimas </summary>

## Muestra

- usuarios logísticos

---

### Hipótesis #1: Confianza en la distribución automática de carga

Si el sistema distribuye automáticamente los puntos de entrega entre repartidores disponibles respetando su capacidad, entonces los usuarios confiarán en que la carga de trabajo está balanceada sin necesidad de ajustes manuales.

#### Preguntas previas
1. ¿Cómo distribuye actualmente los pedidos entre repartidores?
2. ¿Qué considera una distribución “justa” o equilibrada?

#### Tarea #1
**Escenario:**
Debe crear pedidos y con ellos generar y asignar ruta, para que el sistema distribuya múltiples puntos de entrega entre varios repartidores para iniciar la operación.

**Instrucción:**
Ejecute la funcionalidad de asignación automática de rutas entre repartidores.

#### Preguntas durante
1. ¿Percibe que algún repartidor está sobrecargado, o su ruta a seguir es excesivamente larga?
2. ¿Algo le genera duda o desconfianza en la distribución?

#### Preguntas posteriores
1. ¿Confía en que la distribución de trabajos adecuada?
2. ¿Sentiría necesidad de ajustarla manualmente? ¿Por qué?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente que la carga está balanceada.
- **Eficiencia:** Evaluación realizada en menos de 30 segundos.
- **Satisfacción:** 80% confían en la distribución automática.

---

### Hipótesis #2: Comprensión y validación de rutas optimizadas

Si el sistema genera rutas optimizadas minimizando la distancia y mostrando claramente el recorrido, entonces los usuarios podrán entender y validar rápidamente que las rutas son eficientes sin necesidad de herramientas externas.

#### Preguntas previas
1. ¿Cómo determina actualmente si una ruta es eficiente?
2. ¿Qué espera ver para confiar en una ruta generada automáticamente?

#### Tarea #2
**Escenario:**
El sistema ha generado rutas automáticamente para cada repartidor.

**Instrucción:**
Revise las rutas generadas en el sistema y evalúe su eficiencia.

#### Preguntas durante
1. ¿Le resulta claro el recorrido de cada ruta?
2. ¿Percibe que la ruta sigue un orden lógico?
3. ¿Preferiría utilizar una ruta generada por otra aplicación?

#### Preguntas posteriores
1. ¿Confía en que la ruta minimiza la distancia?
2. ¿Qué le ayudaría a entender mejor la optimización?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios interpretan correctamente las rutas generadas.
- **Eficiencia:** Comprensión lograda en menos de 40 segundos.
- **Satisfacción:** 80% consideran las rutas claras y lógicas.

---

### Hipótesis #3: Claridad en la asignación automática de rutas

Si el sistema asigna automáticamente una ruta a cada repartidor respetando restricciones (una sola ruta activa, disponibilidad, horario), entonces los usuarios podrán entender y validar las asignaciones sin confusión ni necesidad de intervención manual.

#### Preguntas previas
1. ¿Qué problemas ha tenido al asignar rutas manualmente?
2. ¿Qué espera de una asignación automática?

#### Tarea #3
**Escenario:**
El sistema ha asignado automáticamente rutas a los repartidores.

**Instrucción:**
Revise las asignaciones y verifique qué ruta corresponde a cada repartidor.

#### Preguntas durante
1. ¿Puede identificar fácilmente qué ruta pertenece a cada repartidor?
2. ¿El sistema le deja claro si hay restricciones (por ejemplo, rutas duplicadas)?
3. ¿Hay algo que no entienda en la asignación?

#### Preguntas posteriores
1. ¿Confirma que no es posible asignarle una ruta a un repartidor con ruta ya asignada?
2. ¿Qué mejoraría de la claridad del proceso?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente las asignaciones.
- **Eficiencia:** Validación realizada en menos de 30 segundos.
- **Satisfacción:** 80% perciben claridad en la asignación.

---

### Hipótesis #4: Comprensión de la secuencia y trazabilidad de las rutas

Si el sistema muestra el orden de los puntos de entrega dentro de cada ruta de forma clara, entonces los usuarios podrán entender la secuencia de distribución y validar la lógica del recorrido sin confusión.

#### Preguntas previas
1. ¿Qué tan importante es para usted conocer el orden de las entregas?
2. ¿Cómo valida normalmente una secuencia de ruta?

#### Tarea #4
**Escenario:**
Debe verificar el orden de los puntos de entrega dentro de una ruta.

**Instrucción:**
Revise una ruta generada e identifique el orden en que se realizarán las entregas.

#### Preguntas durante
1. ¿Puede seguir fácilmente el orden de la ruta?
2. ¿Le resulta claro cuál es el siguiente punto?
3. ¿Hay algo confuso en la secuencia?

#### Preguntas posteriores
1. ¿Confía en el orden de las entregas?
2. ¿Qué mejoraría para entender mejor la secuencia?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente el orden de la ruta.
- **Eficiencia:** Comprensión lograda en menos de 30 segundos.
- **Satisfacción:** 80% consideran clara la secuencia de entregas.

</details>

<details>
<summary> E5 Supervisión de rutas </summary>

## Muestra

- usuarios logísticos

---

### Hipótesis #1: Comprensión integral de rutas y estado de entregas

Si el sistema muestra las rutas en el mapa junto con el estado de cada punto (pendiente, en proceso, entregado) de forma clara y diferenciada, entonces los usuarios podrán comprender tanto el recorrido como el avance de la operación en tiempo real sin confusión.

#### Preguntas previas
1. ¿Cómo suele hacer seguimiento al progreso de una ruta?
2. ¿Qué necesita ver en un mapa para entender tanto el recorrido como el estado de las entregas?

#### Tarea #1
**Escenario:**
Desea supervisar una ruta en ejecución para entender tanto su recorrido como su avance.

**Instrucción:**
Observe una ruta en el mapa e identifique:
- punto de inicio y fin  
- recorrido general  
- estado de los puntos de entrega  

#### Preguntas durante
1. ¿Puede identificar fácilmente el inicio y fin de la ruta?
2. ¿Entiende el recorrido sin dificultad?
3. ¿Puede diferenciar claramente el estado de cada punto?
4. ¿Siente que tiene suficiente información para entender el progreso?

#### Preguntas posteriores
1. ¿Le resultó fácil entender tanto la ruta como su estado?
2. ¿Qué le generó más dificultad: el recorrido o los estados?
3. ¿Qué mejoraría de la visualización?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente recorrido y estados.
- **Eficiencia:** Comprensión lograda en menos de 25 segundos.
- **Satisfacción:** 80% consideran clara la visualización y útil para supervisión.

---

### Hipótesis #2: Consulta de historial de rutas con contexto operativo

Si el sistema permite visualizar rutas históricas incluyendo información relevante como repartidor asignado y puntos de entrega, entonces los usuarios podrán analizar operaciones pasadas y entender cómo se ejecutaron sin perder contexto.

#### Preguntas previas
1. ¿En qué situaciones necesita revisar rutas anteriores?
2. ¿Qué información considera importante al analizar una ruta pasada?

#### Tarea #2
**Escenario:**
Desea revisar una operación pasada para entender cómo se ejecutó una ruta.

**Instrucción:**
Acceda al historial de rutas y analice una ruta específica, identificando:
- repartidor asignado  
- puntos de entrega  
- recorrido general  

#### Preguntas durante
1. ¿Puede identificar fácilmente el repartidor de la ruta?
2. ¿Entiende qué pedidos estaban incluidos?
3. ¿Le resulta claro el contexto general de la operación?

#### Preguntas posteriores
1. ¿Le resultó útil la información mostrada para entender la ruta?
2. ¿Sintió que faltaba información relevante?
3. ¿Usaría esta funcionalidad para tomar decisiones o análisis?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente repartidor y pedidos de la ruta.
- **Eficiencia:** Análisis realizado en menos de 30 segundos.
- **Satisfacción:** 80% consideran útil la funcionalidad para revisión operativa.

</details>

<details>
<summary> E6 Seguimiento de pedidos en tiempo real </summary>

## Muestra

- logísticos 

---

### Hipótesis #1: Confianza del cliente en el seguimiento en tiempo real

Si el sistema actualiza automáticamente el estado del pedido y su ubicación en el mapa de forma consistente y comprensible, entonces el cliente podrá confiar en la información mostrada y reducir la necesidad de buscar confirmación por otros medios.

#### Preguntas previas
1. ¿Cómo hace seguimiento normalmente a sus pedidos?
2. ¿Qué le genera desconfianza en el seguimiento de entregas?
3. ¿Es más fácil hacer seguimiento de pedidos por parte de otra empresa?

#### Tarea #1
**Escenario:**
Ha realizado un pedido y desea monitorear su entrega en tiempo real.

**Instrucción:**
Acceda a "vista de entregas" y observe los cambios en estado y ubicación durante un periodo corto de tiempo.

#### Preguntas durante
1. ¿Percibe que la información se actualiza correctamente?
2. ¿Los cambios de estado son claros?
3. ¿La ubicación le parece coherente con el estado?

#### Preguntas posteriores
1. ¿Confía en la información mostrada en tiempo real?
2. ¿En qué momento dudaría de la información?
3. ¿Qué le haría sentir mayor seguridad?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente cambios de estado y ubicación.
- **Eficiencia:** Comprensión lograda en menos de 20 segundos.
- **Satisfacción:** 80% confían en el seguimiento sin necesidad de soporte adicional.

---

### Hipótesis #2: Asociación clara entre repartidor, ubicación y ruta

Si el sistema muestra la ubicación del repartidor en tiempo real junto con su relación clara a una ruta activa, entonces los logísticos podrán entender rápidamente qué está ocurriendo en la operación sin ambigüedad.

#### Preguntas previas
1. ¿Qué necesita ver para entender qué está haciendo un repartidor en tiempo real?
2. ¿Ha tenido dificultades interpretando ubicaciones en el mapas?

#### Tarea #2
**Escenario:**
Debe supervisar a los repartidores durante la ejecución de rutas.

**Instrucción:**
Observe el mapa e identifique:
- ubicación actual de repartidores  
- relación con su ruta activa  

#### Preguntas durante
1. ¿Puede entender fácilmente qué repartidor corresponde a cada ruta?
2. ¿La ubicación le parece coherente con el recorrido?
3. ¿Algo le genera duda o ambigüedad?

#### Preguntas posteriores
1. ¿Sintió que entendía lo que estaba pasando en la operación?
2. ¿Qué haría más clara esta relación?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente repartidor y su ruta.
- **Eficiencia:** Interpretación lograda en menos de 25 segundos.
- **Satisfacción:** 80% perciben claridad en la supervisión.

---

### Hipótesis #3: Detección de progreso y posibles retrasos en tiempo real

Si el sistema refleja el avance de las rutas en tiempo real de forma clara (progreso visible y estados actualizados), entonces los logísticos podrán detectar rápidamente retrasos o situaciones atípicas y tomar decisiones oportunas.

#### Preguntas previas
1. ¿Cómo identifica actualmente si una entrega está retrasada?
2. ¿Qué señales le indican que algo no va bien en una ruta?

#### Tarea #3
**Escenario:**
Debe monitorear varias rutas en ejecución para detectar posibles problemas.

**Instrucción:**
Observe el progreso de las rutas e identifique:
- rutas avanzadas  
- rutas con poco progreso  
- posibles retrasos  

#### Preguntas durante
1. ¿Puede identificar fácilmente qué rutas van más avanzadas?
2. ¿Le resulta evidente si una ruta está retrasada?
3. ¿La información le permite anticiparse a problemas?

#### Preguntas posteriores
1. ¿Sintió que podía tomar decisiones con esta información?
2. ¿Qué le ayudaría a detectar problemas más rápido?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente el estado de progreso de rutas.
- **Eficiencia:** Evaluación realizada en menos de 30 segundos.
- **Satisfacción:** 80% consideran útil la información para supervisión en tiempo real.

</details>

<details>
<summary> E7 Navegación del repartidores </summary>

## Muestra

- repartidores (o usuarios simulando rol de repartidor)
- Uso en dispositivos móviles

---

### Hipótesis #1: Comprensión rápida de la secuencia de entregas

Si el sistema presenta la lista de entregas en un orden claro y resalta el siguiente punto a visitar, entonces los repartidores podrán entender rápidamente qué deben hacer a continuación sin confusión.

#### Preguntas previas
1. ¿Cómo suele organizar el orden de sus entregas?
2. ¿Qué necesita ver para saber cuál es su siguiente parada?

#### Tarea #1
**Escenario:**
Está iniciando su ruta y necesita saber el orden de las entregas.

**Instrucción:**
Observe la lista de entregas e identifique:
- el orden general  
- el siguiente punto de entrega  

#### Preguntas durante
1. ¿Puede identificar fácilmente cuál es el siguiente destino?
2. ¿El orden de la lista le resulta claro?
3. ¿Hay algo que le genere duda sobre la secuencia?

#### Preguntas posteriores
1. ¿Le resultó fácil entender qué debía hacer primero?
2. ¿Qué mejoraría de la visualización de la secuencia?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente el siguiente punto.
- **Eficiencia:** Comprensión lograda en menos de 10 segundos.
- **Satisfacción:** 80% consideran clara la secuencia.

---

### Hipótesis #2: Uso efectivo del mapa en contexto móvil

Si el sistema muestra la ruta optimizada en un formato adaptado a dispositivos móviles, entonces los repartidores podrán utilizar el mapa durante la entrega sin dificultad ni necesidad de herramientas externas.

#### Preguntas previas
1. ¿Qué le resulta incómodo al usar mapas en el móvil?

#### Tarea #2
**Escenario:**
Está en ruta y necesita apoyarse en el mapa para desplazarse.

**Instrucción:**
Visualice su ruta en el mapa desde un dispositivo móvil e identifique:
- recorrido completo  
- puntos de entrega  
- inicio y fin  

#### Preguntas durante
1. ¿Puede usar el mapa sin dificultad?
2. ¿Le resulta cómodo interactuar con la pantalla?
3. ¿Necesitaría usar otra aplicación para guiarse?

#### Preguntas posteriores
1. ¿El mapa le resulta útil durante la entrega?
2. ¿Qué le incomodó al usarlo en el móvil?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente la ruta en el mapa.
- **Eficiencia:** Interacción fluida sin bloqueos ni confusión.
- **Satisfacción:** 80% consideran usable el mapa en móvil.

---

### Hipótesis #3: Facilidad y claridad al registrar entregas realizadas

Si el sistema permite marcar pedidos como entregados de forma rápida y muestra retroalimentación inmediata, entonces los repartidores podrán actualizar el estado sin errores ni interrupciones en su flujo de trabajo.

#### Preguntas previas
1. ¿Cómo registra normalmente que una entrega fue completada?
2. ¿Qué tan importante es que este proceso sea rápido?

#### Tarea #3
**Escenario:**
Ha llegado a un punto de entrega y necesita marcarlo como completado.

**Instrucción:**
Marque un pedido como entregado y observe los cambios en el sistema.

#### Preguntas durante
1. ¿Le resulta fácil encontrar la opción para marcar como entregado?
2. ¿El sistema responde inmediatamente?
3. ¿Tiene dudas sobre si la acción se realizó correctamente?

#### Preguntas posteriores
1. ¿Sintió que el proceso fue rápido y claro?
2. ¿Qué mejoraría de esta acción?
3. ¿Confía en que el estado se actualizó correctamente?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios marcan correctamente un pedido como entregado.
- **Eficiencia:** Acción realizada en menos de 20 segundos.
- **Satisfacción:** 80% consideran el proceso rápido y claro.

</details>

<details>
<summary> E8 Monitoreo de repartidores </summary>

## Muestra

- logísticos (supervisión)
- clientes (seguimiento sin login)

---

### Hipótesis #1: Comprensión rápida del estado operativo de repartidores

Si el sistema presenta el estado de cada repartidor (disponible, en entrega, inactivo) de forma clara y resumida, entonces los logísticos podrán identificar rápidamente la disponibilidad y tomar decisiones sin revisar información adicional.

#### Preguntas previas
1. ¿Cómo identifica actualmente qué repartidores están disponibles?
2. ¿Qué información necesita ver para tomar decisiones rápidas?

#### Tarea #1
**Escenario:**
Debe evaluar rápidamente qué repartidores están disponibles para una nueva operación.

**Instrucción:**
Observe la lista de repartidores e identifique:
- cuáles están disponibles  
- cuáles están en entrega  
- cuáles están inactivos  

#### Preguntas durante
1. ¿Puede diferenciar fácilmente los estados?
2. ¿Algún estado le genera duda?
3. ¿Necesita revisar otra información para entender la disponibilidad?

#### Preguntas posteriores
1. ¿Le resultó fácil identificar repartidores disponibles?
2. ¿Qué mejoraría de esta visualización?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente los estados.
- **Eficiencia:** Interpretación lograda en menos de 10 segundos.
- **Satisfacción:** 80% consideran clara la información.

---

### Hipótesis #2: Acceso al seguimiento mediante código sin fricción

Si el sistema permite ingresar un código de seguimiento con validaciones claras y mensajes comprensibles, entonces los clientes podrán acceder al estado de su pedido sin necesidad de iniciar sesión y sin confusión.

#### Preguntas previas
1. ¿Ha usado códigos de seguimiento antes?
2. ¿Qué espera que pase al ingresar un código?

#### Tarea #2
**Escenario:**
Desea consultar el estado de su pedido sin iniciar sesión.

**Instrucción:**
Ingrese un código de seguimiento (uno válido y uno inválido) y observe el resultado.

#### Preguntas durante
1. ¿Entiende qué debe ingresar?
2. ¿El sistema le indica claramente si el código es inválido?
3. ¿Tiene dudas sobre lo que ocurrió?

#### Preguntas posteriores
1. ¿Le resultó fácil acceder al seguimiento?
2. ¿El mensaje de error fue claro?
3. ¿Qué mejoraría del proceso?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios acceden correctamente con código válido y entienden el error con código inválido.
- **Eficiencia:** Acceso logrado en menos de 20 segundos.
- **Satisfacción:** 80% consideran el proceso claro y sin fricción.

---

### Hipótesis #3: Detección de inconsistencias en el estado de pedidos

Si el sistema presenta cambios de estado del pedido de forma clara y oportuna, entonces los usuarios podrán identificar rápidamente inconsistencias o retrasos en la operación.

#### Preguntas previas
1. ¿Cómo detecta normalmente si un pedido tiene problemas?
2. ¿Qué señales le indican que algo no va bien en una entrega?

#### Tarea #3
**Escenario:**
Está monitoreando un pedido y desea identificar si hay algún problema en su ejecución.

**Instrucción:**
Observe el estado del pedido a lo largo del tiempo e identifique:
- cambios de estado  
- posibles retrasos  
- comportamientos inusuales  

#### Preguntas durante
1. ¿Puede notar fácilmente cuándo el pedido cambia de estado?
2. ¿Detectaría si algo no avanza como debería?
3. ¿Hay algo que le genere duda o incertidumbre?

#### Preguntas posteriores
1. ¿Sintió que podía identificar problemas con la información mostrada?
2. ¿Qué le ayudaría a detectar inconsistencias más rápido?
3. ¿Confía en que el sistema le alertaría de un problema?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios identifican correctamente situaciones de retraso o inconsistencia.
- **Eficiencia:** Detección realizada en menos de 30 segundos.
- **Satisfacción:** 80% consideran útil la información para detectar problemas.

</details>

<details>
<summary> E9 Métricas e historial </summary>

## Muestra

- 5 usuarios
- 2 administradores
- 3 logísticos con experiencia en operación

---

### Hipótesis #1: Comprensión y utilidad de las estadísticas generales

Si el sistema presenta estadísticas agregadas de forma visual y clara, entonces los usuarios podrán interpretar rápidamente el estado general de la operación y obtener una visión global sin necesidad de analizar datos detallados.

#### Preguntas previas
1. ¿Qué indicadores revisa normalmente para entender cómo va una operación?
2. ¿Prefiere ver datos en tablas o en gráficos? ¿Por qué?

#### Tarea #1
**Escenario:**
Desea obtener una visión general del estado del sistema logístico.

**Instrucción:**
Observe el dashboard e identifique:
- volumen de pedidos  
- número de entregas  
- estado general de la operación  

#### Preguntas durante
1. ¿Entiende qué representa cada gráfica o indicador?
2. ¿Hay algo que le genere confusión?
3. ¿Puede identificar rápidamente si la operación va bien o mal?

#### Preguntas posteriores
1. ¿Le resultó útil esta vista general?
2. ¿Qué información le hizo falta?
3. ¿Tomaría decisiones con base en esta información?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios interpretan correctamente las estadísticas.
- **Eficiencia:** Comprensión lograda en menos de 20 segundos.
- **Satisfacción:** 80% consideran útil la vista general.

---

### Hipótesis #2: Exploración eficiente del historial de entregas

Si el sistema permite navegar el historial de entregas de forma organizada (por fecha, repartidor u otros filtros), entonces los usuarios podrán encontrar y analizar operaciones pasadas sin esfuerzo excesivo.

#### Preguntas previas
1. ¿Cómo suele buscar información histórica en sistemas?
2. ¿Qué filtros considera más útiles?

#### Tarea #2
**Escenario:**
Desea analizar una entrega pasada para entender cómo se ejecutó.

**Instrucción:**
Busque una entrega específica en el historial utilizando los filtros disponibles.

#### Preguntas durante
1. ¿Le resulta fácil encontrar la información?
2. ¿Los filtros son claros y útiles?
3. ¿Hay algo que le haga perder tiempo?

#### Preguntas posteriores
1. ¿Le resultó eficiente la búsqueda?
2. ¿Qué mejoraría para encontrar información más rápido?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios encuentran correctamente una entrega.
- **Eficiencia:** Búsqueda realizada en menos de 30 segundos.
- **Satisfacción:** 80% consideran fácil navegar el historial.

---

### Hipótesis #3: Interpretación de métricas para toma de decisiones

Si el sistema presenta métricas de desempeño (tiempos de entrega, rendimiento por repartidor, etc.) de forma clara y comparable, entonces los usuarios podrán identificar patrones y tomar decisiones informadas sobre la operación.

#### Preguntas previas
1. ¿Qué métricas considera más importantes en logística?
2. ¿Ha tomado decisiones basadas en datos antes?

#### Tarea #3
**Escenario:**
Desea evaluar el desempeño de la operación logística.

**Instrucción:**
Analice las métricas del sistema e identifique:
- repartidores con mejor y peor desempeño  
- tiempos de entrega  
- posibles mejoras en la operación  

#### Preguntas durante
1. ¿Puede identificar fácilmente diferencias entre repartidores?
2. ¿Entiende qué significan las métricas?
3. ¿Hay algo que le genere duda?

#### Preguntas posteriores
1. ¿Le sirven estas métricas para tomar decisiones?
2. ¿Qué información adicional necesitaría?
3. ¿Confía en los datos mostrados?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios interpretan correctamente las métricas.
- **Eficiencia:** Análisis realizado en menos de 40 segundos.
- **Satisfacción:** 80% consideran útil la información para decisiones.

</details>

<details>
<summary> E10 Autenticación y control de acceso </summary>

## Muestra

- usuarios del sistema

---

### Hipótesis #1: Comprensión y fluidez en el acceso a la plataforma

Si el sistema presenta procesos claros de registro e inicio de sesión (mensajes, validaciones y retroalimentación), entonces los usuarios podrán acceder a la plataforma sin confusión ni errores, entendiendo fácilmente qué hacer en cada paso.

#### Preguntas previas
1. ¿Qué espera ver al registrarse o iniciar sesión en una plataforma?
2. ¿Ha tenido problemas accediendo a sistemas anteriormente?

#### Tarea #1
**Escenario:**
Desea acceder al sistema para comenzar a usar la plataforma.

**Instrucción:**
- Regístrese como nuevo usuario.
- Cierre sesión.
- Inicie sesión nuevamente con sus credenciales.

#### Preguntas durante
1. ¿Tiene claro qué información debe ingresar?
2. ¿El sistema le indica correctamente si hay errores?
3. ¿En algún momento dudó qué hacer?

#### Preguntas posteriores
1. ¿Le resultó fácil acceder al sistema?
2. ¿Qué parte del proceso fue más confusa?
3. ¿Sintió que el sistema le guiaba correctamente?

#### Criterios de evaluación
- **Eficacia:** 4 de 5 usuarios completan registro e inicio de sesión sin errores.
- **Eficiencia:** Acceso logrado en menos de 1 minuto.
- **Satisfacción:** 80% consideran el proceso claro y guiado.

</details>

</details>

</details>

---
<details>
<summary> Sprint 3 </summary>

# Sprint 3

---

## Viabilidad del Proyecto

<details>
<summary> Ver contenido </summary>

### Análisis
El proyecto demuestra ser viable tanto técnica como operativamente.

Desde el punto de vista técnico, se cuenta con un equipo de desarrollo con experiencia en múltiples tecnologías (React, Node.js, AWS, entre otras), lo que permite implementar y mantener la solución propuesta sin limitaciones significativas. Además, la arquitectura planteada utiliza servicios en la nube y APIs externas ya consolidadas, lo que reduce la complejidad de infraestructura y facilita la escalabilidad del sistema.

En cuanto a la viabilidad operativa, el sistema responde a una necesidad real del mercado: la optimización de procesos logísticos y de distribución en empresas. El producto MVP permite gestionar rutas, pedidos y tiempos de entrega, lo que mejora la eficiencia operativa de los clientes. Asimismo, se identificaron riesgos relevantes (como fallas de servidor, dependencia de APIs o problemas de conectividad), pero estos cuentan con estrategias de mitigación claras, lo que fortalece la factibilidad del proyecto.

Adicionalmente, los costos operativos y técnicos son relativamente bajos en comparación con el valor que puede generar la solución, lo que favorece su implementación en pequeñas y medianas empresas.

### Conclusión
La conclusión del Caso de Negocio es coherente con el análisis de viabilidad y costo-beneficio realizado. El proyecto no solo es técnicamente posible y operativamente funcional, sino que también representa una oportunidad económicamente sostenible.  

La relación entre costos y beneficios es favorable, ya que la inversión inicial y los costos de mantenimiento son bajos frente al potencial de generar eficiencia, reducción de tiempos y mejora en la toma de decisiones para los clientes.  

En consecuencia, se concluye que el proyecto es viable y recomendable para su implementación, con un alto potencial de crecimiento y adaptación a diferentes contextos empresariales.

</details>

---

## Resultados Pruebas de Usabilidad

<details>
<summary> Ver contenido </summary>

# 6. Resultados de Pruebas de Usabilidad

## 6.1 Ejecución de las pruebas de usabilidad

### 🧪 Contextualización de la ejecución

Con el objetivo de validar la calidad de la experiencia de usuario del sistema desarrollado, se llevaron a cabo pruebas de usabilidad con trabajadores de la empresa, tomando como referencia el protocolo definido en el Sprint 2. Estas pruebas se orientaron a evaluar de manera integral los principios de **eficacia, eficiencia y satisfacción**, considerados fundamentales dentro de la interacción usuario-sistema.

A diferencia de una validación funcional tradicional, este proceso permitió analizar no solo si el sistema funciona correctamente, sino **cómo es percibido, comprendido y utilizado por los usuarios en escenarios reales**.

---

### 👤 Participantes y representatividad

Las pruebas se realizaron con los usuarios finales del sistema:

- **Usuarios internos (operativos):**
  Encargados de la gestión logística, administración de pedidos y supervisión de rutas. Estos usuarios interactúan con la mayor parte de las funcionalidades del sistema, por lo cual su participación resulta crítica para validar flujos complejos.

- **Usuarios externos:**
  - **Repartidores:** quienes interactúan con el sistema en dispositivos móviles en condiciones reales de operación siguiendo una ruta definida para repartir pedidos.
  - **Clientes:** usuarios que realizan seguimiento de pedidos sin autenticación.

La inclusión de estos perfiles permitió evaluar el sistema desde múltiples perspectivas, asegurando que la solución no esté sesgada hacia un único tipo de usuario.

---

### ⚙️ Logística de las pruebas

Para garantizar la correcta ejecución de las pruebas, se definió una logística estructurada:

- **Entorno de prueba:** sesiones en entorno controlado y modalidad tanto virtual cómo presencial
- **Periodo de ejecución:** Sprint 3
- **Duración por sesión:** entre 45 y 60 minutos
- **Modalidad:** pruebas individuales guiadas
- **Roles del equipo:**
  - Moderador: encargado de guiar la sesión sin intervenir en las decisiones del usuario (Samuel)
  - Observador: responsable de registrar tiempos, errores y comportamientos (Laura)
  - Analista: encargado de consolidar e interpretar los resultados (David)

- **Herramientas utilizadas:**
  - Computadores y dispositivos móviles
  - Grabación de pantalla y audio
  - Instrumentos de medición de tiempo

---

### 🔄 Flujo metodológico de las sesiones

Cada sesión siguió un flujo estructurado que permitió mantener consistencia en la recolección de datos:

1. **Introducción:** contextualización del sistema y objetivo de la prueba  
2. **Caracterización del usuario:** comprensión de experiencia previa  
3. **Ejecución de tareas:** interacción directa con el sistema bajo escenarios definidos  
4. **Entrevista posterior:** recolección de percepciones, dificultades y sugerencias  

Este enfoque permitió combinar observación directa con retroalimentación subjetiva del usuario.

---

### 📋 Protocolo

#### ✔ Aplicación de tareas
Se ejecutaron en su totalidad las tareas definidas en el protocolo, cubriendo las 10 épicas del sistema (E1–E10). Esto asegura que la evaluación no fue parcial, sino transversal a toda la solución.

Cada tarea fue diseñada para validar hipótesis específicas de usabilidad, permitiendo medir no solo el resultado, sino el proceso de interacción del usuario.

---

#### ✔ Representatividad de participantes
Los usuarios seleccionados corresponden a los perfiles definidos en el análisis inicial del sistema, lo cual garantiza la validez externa de los resultados.

---

#### ✔ Formulación de preguntas
Las preguntas fueron diseñadas estratégicamente en tres momentos (antes, durante y después), lo que permitió capturar:

- Expectativas del usuario
- Dificultades en tiempo real
- Nivel de satisfacción posterior

---

## 6.2 Resultados

### 📊 Recolección de datos

Durante las pruebas se recopilaron datos tanto cuantitativos como cualitativos:

- **Cuantitativos:**
  - Tiempos de ejecución
  - Porcentaje de éxito
  - Número de errores

- **Cualitativos:**
  - Observaciones del comportamiento
  - Comentarios de los usuarios
  - Percepción general del sistema

Como criterio general de aceptación, se estableció que:

- **Al menos 4 de cada 5 usuarios debían completar exitosamente las tareas propuestas**
- **El nivel de satisfacción debía ser igual o superior al 80%**

Los resultados obtenidos evidencian que dichos criterios fueron cumplidos satisfactoriamente en la mayoría de los escenarios evaluados.

---

### 📊 Tabla de ejecución y resultados

| Épica / Módulo | Hipótesis evaluada | Evidencia de ejecución | Resultados obtenidos | Cumplimiento de criterios | Observaciones y análisis |
|---|---|---|---|---|---|
| **E1 – Interacción con mapa** | El usuario logra interactuar correctamente con el mapa y comprender la información visual presentada | Los usuarios navegaron sobre el mapa, identificaron rutas y visualizaron puntos logísticos sin asistencia | La mayoría de usuarios completó las tareas en tiempos reducidos y sin errores críticos | ✅ Más de 4/5 usuarios completaron la tarea exitosamente <br> ✅ Satisfacción superior al 80% | Se evidenció facilidad de navegación y comprensión visual. Los usuarios interpretaron correctamente los marcadores y rutas mostradas |
| **E2 – Gestión logística de pedidos** | El usuario puede registrar y gestionar pedidos de manera eficiente | Se realizaron tareas de creación, edición y validación de pedidos | Los usuarios lograron completar las tareas exitosamente en tiempos consistentes | ✅ Criterios de eficacia y satisfacción cumplidos | La estructura de formularios resultó intuitiva. Se sugirió mejorar algunos mensajes de validación y retroalimentación |
| **E3 – Gestión de repartidores** | El usuario administra repartidores sin dificultades operativas | Se ejecutaron tareas de registro, visualización y supervisión de repartidores | No se presentaron errores relevantes durante la ejecución | ✅ Más del 80% de satisfacción general | Los usuarios identificaron rápidamente las funcionalidades disponibles y comprendieron correctamente los estados asociados |
| **E4 – Generación y asignación de rutas** | El usuario comprende y confía en la asignación automática de rutas | Se generaron rutas y se asignaron pedidos automáticamente | Las tareas fueron completadas satisfactoriamente por la totalidad de usuarios evaluados | ✅ 100% de éxito en tareas evaluadas | La funcionalidad generó percepción positiva debido a la rapidez y claridad de los resultados. Se destacó la utilidad de la optimización automática |
| **E5 – Supervisión de rutas** | El usuario puede monitorear el estado de las rutas activas | Los usuarios visualizaron estados y progreso de rutas en tiempo real | Se logró identificar correctamente el estado operativo de las rutas | ✅ Cumplimiento satisfactorio de los criterios definidos | La interfaz permitió comprender rápidamente el estado general de las entregas. No se detectaron bloqueos en la navegación |
| **E6 – Seguimiento en tiempo real** | El cliente puede realizar seguimiento de pedidos sin complejidad | Se accedió al seguimiento de pedidos desde la interfaz pública | Los usuarios localizaron la información en pocos segundos | ✅ Satisfacción superior al criterio mínimo establecido | La experiencia fue percibida como clara y directa. La información presentada resultó comprensible incluso para usuarios sin experiencia técnica |
| **E7 – Navegación móvil para repartidores** | El repartidor puede utilizar la aplicación móvil durante el recorrido | Los repartidores realizaron navegación y seguimiento desde dispositivos móviles | La interacción fue exitosa y sin errores críticos | ✅ Más de 4/5 usuarios completaron correctamente las tareas | La experiencia móvil fue estable y comprensible. Se sugirieron pequeños ajustes visuales relacionados con distribución de elementos |
| **E8 – Monitoreo de repartidores** | El usuario puede visualizar el estado operativo de los repartidores | Se verificaron estados, ubicación y actividad de repartidores | Los usuarios completaron la tarea sin asistencia | ✅ Cumplimiento general de eficacia y satisfacción | La información operativa fue interpretada correctamente y permitió seguimiento adecuado de actividades |
| **E9 – Métricas e historial** | El usuario interpreta correctamente métricas y estadísticas del sistema | Los usuarios accedieron a dashboards y reportes históricos | La mayoría comprendió correctamente los indicadores presentados | ✅ Más del 80% de usuarios interpretaron correctamente la información | Se destacó la claridad general del dashboard. Algunos usuarios sugirieron mejorar la organización visual de ciertos gráficos |
| **E10 – Autenticación y control de acceso** | El usuario accede al sistema de manera sencilla y segura | Se realizaron procesos de inicio de sesión y validación de acceso | No se presentaron errores relevantes en autenticación | ✅ Criterios mínimos de usabilidad cumplidos | El flujo fue considerado claro e intuitivo. Los usuarios identificaron fácilmente los campos y acciones requeridas |

---

### 🔍 Análisis detallado de resultados

El análisis evidencia un comportamiento altamente satisfactorio del sistema en todos los módulos evaluados.

Uno de los hallazgos más relevantes es que los usuarios lograron completar las tareas **sin necesidad de asistencia**, lo cual indica un alto nivel de intuitividad en la interfaz.

Adicionalmente, los tiempos de ejecución observados fueron consistentemente bajos, lo que sugiere que la estructura de navegación y organización de la información facilita la interacción.

Desde el punto de vista cualitativo, los usuarios manifestaron una percepción positiva del sistema, destacando aspectos como:

- Claridad en la visualización de información  
- Facilidad de navegación  
- Comprensión inmediata de funcionalidades  

No obstante, también se identificaron oportunidades de mejora, principalmente relacionadas con:

- Refinamiento de textos y etiquetas  
- Mayor claridad en algunos mensajes del sistema  
- Ajustes visuales menores  

Es importante resaltar que estas observaciones no afectan la funcionalidad del sistema, sino que corresponden a mejoras incrementales.

---

### 🧠 Interpretación de los resultados

Los resultados obtenidos permiten inferir que el sistema presenta:

- **Alta eficacia:** los usuarios completan las tareas correctamente  
- **Alta eficiencia:** los tiempos de ejecución son reducidos  
- **Alta satisfacción:** percepción positiva general  

Además, la ausencia de errores críticos sugiere que el sistema es robusto desde el punto de vista de interacción.

Otro aspecto relevante es la baja curva de aprendizaje observada, lo cual indica que el sistema puede ser adoptado fácilmente incluso por usuarios sin experiencia previa.

---

## 6.3 Ajustes a la interfaz

A partir de los resultados obtenidos, se identificaron dos tipos de ajustes:

### 🔧 Ajustes de baja complejidad
Pueden implementarse antes de la entrega final:

- Mejora en la redacción de textos
- Optimización de mensajes de retroalimentación
- Ajustes visuales menores
- Refinamiento de validaciones

---

### 🚧 Ajustes de alta complejidad (Sprint 4)

Requieren cambios estructurales y se planifican como trabajo futuro:

- Rediseño de ciertos flujos logísticos
- Mejoras avanzadas en visualización
- Optimización de experiencia móvil
- Integraciones externas

---

## 6.4 Conclusión general

A partir del análisis realizado, se concluye que el sistema cumple de manera satisfactoria con los criterios de usabilidad establecidos.

Las pruebas evidencian que la solución no solo es funcional, sino que ofrece una experiencia de usuario intuitiva, eficiente y consistente.

Los ajustes identificados corresponden a oportunidades de mejora incremental, lo que indica que el sistema se encuentra en un estado adecuado para su entrega, con una base sólida para futuras iteraciones.

</details>

---

## Manual de Usuario

<details>
<summary> Ver contenido </summary>

# 🚚 Con Empaques

# 📌 Introducción

Con Empaques es una plataforma de gestión logística que permite planificar, ejecutar y supervisar operaciones de entrega en tiempo real.

El sistema está diseñado para cubrir todo el flujo operativo:
📦 planificación → 🛣️ generación de rutas → 🚴 ejecución → 🗺️ monitoreo → 📊 análisis.

La plataforma cuenta con tres roles principales:

- 👨‍💼 **Logístico:** Planifica pedidos, genera rutas y supervisa la operación.
- 🚴 **Repartidor:** Ejecuta las entregas usando la aplicación móvil o web.
- 📦 **Cliente:** Consulta el estado y seguimiento de su pedido sin necesidad de registro.

A continuación encontrarás manuales separados para cada rol del sistema.

## Manual del Logístico
<details>
<summary> Ver contenido </summary>

# 🚚 Con Empaques — Manual del Logístico

# 📌 Introducción

Este manual está diseñado para el rol logístico dentro de Con Empaques.  
Desde aquí vas a encargarte de toda la operación de distribución: crear pedidos, organizar repartidores, generar rutas, supervisar entregas y revisar resultados.

El flujo normal del sistema es:

📦 Planificas → 🚴 asignas → 🛣️ generas rutas → 🗺️ supervisas → 📊 analizas

---

# 🎯 Antes de empezar

## 📅 Fecha de reparto

Toda la operación funciona por fecha.

Cada pedido y ruta queda asociado a un día específico, por lo que:
- los pedidos de hoy no se mezclan con los de mañana
- puedes cambiar entre fechas sin perder información
- el sistema carga automáticamente los datos de la fecha seleccionada

---

## 🚴 Repartidores disponibles

Solo participan en la generación de rutas los repartidores que:

✅ estén disponibles  
✅ estén dentro de horario  
✅ no tengan una ruta activa asignada  

---

## ⚡ Datos en tiempo real

El sistema actualiza automáticamente:
- ubicación de repartidores
- estados de pedidos
- avance de rutas
- entregas completadas

No necesitas recargar la página.

---

# 1️⃣ Registrar repartidores

Dirígete al módulo **Repartidores**.

Desde ahí puedes:
- crear repartidores
- modificar información
- cambiar disponibilidad
- revisar capacidad de carga

Cuando abras el formulario, llena:
- nombre
- identificación
- tipo de vehículo
- capacidad de carga
- disponibilidad

⚠️ Importante:

- si un repartidor ya tiene una ruta activa, el sistema lo excluye automáticamente
- solo repartidores disponibles participan en la generación de rutas

💡 Mantener esta información actualizada es clave para evitar errores operativos.

---

🎥 Video: Registro de repartidores  
https://drive.google.com/file/d/1qQwYMW2vfHYTmTBgXkLb52P8B5ebZ9hY/view?usp=sharing

---

# 2️⃣ Crear puntos de entrega

Ahora ve a **Planeación de Rutas**.

Primero selecciona la fecha de reparto.

Después empieza a registrar pedidos llenando:
- cliente
- contacto
- dirección
- peso
- descripción

El sistema genera automáticamente el código de seguimiento.

Mientras escribes la dirección:
- el sistema intenta ubicarla automáticamente en el mapa
- y transforma la dirección en coordenadas válidas

💡 Entre más específica sea la dirección, mejor será la precisión de las rutas.

⚠️ Direcciones mal escritas pueden afectar la optimización.

---

🎥 Video: Preparación de la operación  
https://drive.google.com/file/d/1WGpGc7t0G_q_vSW8SPb58-9aclZhja25/view?usp=sharing

---

# 3️⃣ Generar rutas automáticamente

Cuando ya tengas:
- pedidos registrados
- y repartidores disponibles

dirígete a **Generar Rutas**.

El sistema automáticamente:

✅ analiza pedidos  
✅ revisa capacidades  
✅ balancea carga  
✅ optimiza recorridos  
✅ asigna repartidores  

Estados posibles:

🟡 PENDIENTE  
🟢 EN_PROCESO  
✅ ENTREGADA  

💡 Si cambian pedidos o disponibilidad, puedes generar rutas nuevamente y el sistema recalcula automáticamente.

---

🎥 Video: Generación de rutas  
https://drive.google.com/file/d/1u2bAlT2sRJarJfk-BhEC-IEXO5ROLmqP/view?usp=sharing

---

# 4️⃣ Supervisar la operación en el mapa

Después de generar rutas, entra a **Mapa de Rutas**.

Aquí puedes ver:

🔵 puntos de entrega  
📍 rutas trazadas  
🚴 repartidores activos  
🚩 siguiente destino  

Estados visuales:

⚪ EN_BODEGA  
🟡 PENDIENTE  
🟠 EN_ENTREGA  
🟢 EN_CAMINO  
✅ ENTREGADO  
🔴 FALLIDO  

Puedes:
- mover el mapa
- hacer zoom
- seleccionar rutas
- enfocarte en un repartidor específico

💡 Esta es la pantalla principal de monitoreo operativo.

---

🎥 Video: Supervisión en el mapa  
https://drive.google.com/file/d/1XLY1zu_npPfbRch-wcL_J1f4B2_LjgWD/view?usp=sharing

---

# 5️⃣ Seguimiento en tiempo real

Mientras los repartidores trabajan, puedes monitorear:

🚗 movimiento de repartidores  
📊 cambios de estado  
📈 progreso de rutas  
⏱️ avance operativo  

Todo se actualiza automáticamente.

💡 Si una ruta deja de avanzar durante mucho tiempo, probablemente existe un problema operativo.

---

🎥 Video: Seguimiento logístico  
https://drive.google.com/file/d/1XLY1zu_npPfbRch-wcL_J1f4B2_LjgWD/view?usp=sharing

---

# 6️⃣ Dashboard e historial

Cuando termina la operación puedes revisar:

📊 pedidos entregados  
✅ porcentaje de éxito  
⏱️ tiempos promedio  
🚴 desempeño por repartidor  
📉 entregas fallidas  

También puedes:
- filtrar por fechas
- revisar rutas anteriores
- comparar repartidores
- analizar fallos frecuentes

---

🎥 Video: Dashboard e historial  
https://drive.google.com/file/d/1FJo2VEtlWRfmYnUrZn_ztwieDC_K9Ss0/view?usp=sharing

---

# 🔗 Tips importantes

## ✅ Antes de generar rutas

- revisa direcciones cuidadosamente
- confirma disponibilidad
- verifica capacidades reales

---

## ✅ Durante la operación

- usa el mapa como pantalla principal
- monitorea rutas detenidas
- revisa fallos rápidamente

---

## ✅ Después de la operación

- analiza métricas
- identifica patrones
- revisa zonas problemáticas

</details>

## Manual del Repartidor
<details>
<summary> Ver contenido </summary>

# 🚴 Con Empaques — Manual del Repartidor

# 📌 Introducción

Este manual está diseñado para el repartidor.

La aplicación te ayuda a:
- visualizar tus entregas
- seguir una ruta optimizada
- actualizar pedidos en tiempo real
- reportar novedades durante la entrega

La idea es que simplemente sigas el orden que el sistema propone.

---

# 🎯 Antes de empezar

## 📱 ¿Qué verás al ingresar?

Cuando abras la aplicación:
- verás tu ruta asignada
- los pedidos organizados en orden
- el siguiente punto recomendado

La aplicación se actualiza automáticamente mientras trabajas.

---

# 1️⃣ Revisar la secuencia de entregas

Cuando ingreses a la app verás la lista de pedidos del día.

Cada pedido muestra:
- cliente
- dirección
- estado
- posición dentro de la ruta

💡 El orden ya fue optimizado automáticamente por el sistema.

No necesitas reorganizar manualmente las entregas.

---

🎥 Video: Ejecución del repartidor en móvil  
https://drive.google.com/file/d/1p2Fi1-vLjyyO4pyiZWxYPo7htbLTirbM/view?usp=drive_link

---

# 2️⃣ Visualizar la ruta en el mapa

Desde la aplicación puedes abrir el mapa de tu ruta.

Ahí verás:

📍 puntos de entrega  
🛣️ recorrido completo  
🚩 siguiente destino  

Puedes:
- acercar el mapa
- moverlo
- revisar puntos específicos

💡 El mapa está pensado para acompañarte durante toda la jornada.

---

🎥 Video: Ruta optimizada en móvil  
https://drive.google.com/file/d/1p2Fi1-vLjyyO4pyiZWxYPo7htbLTirbM/view?usp=drive_link

---

# 3️⃣ Marcar pedidos como entregados

Cuando llegues a un punto:
- selecciona el pedido
- revisa la información
- confirma el resultado

Opciones disponibles:

✅ ENTREGADO  
❌ FALLIDO  

Si falla la entrega, puedes indicar motivos como:
- cliente ausente
- dirección incorrecta
- pedido rechazado
- pedido dañado

Cuando actualizas el pedido:

📍 cambia el estado automáticamente  
📱 el cliente lo ve en tiempo real  
🗺️ el logístico lo visualiza en el mapa  

💡 No necesitas reportar manualmente por llamadas o mensajes.

---

🎥 Video: Actualización de entregas  
https://drive.google.com/file/d/1p2Fi1-vLjyyO4pyiZWxYPo7htbLTirbM/view?usp=drive_link

---

# ⚡ Datos en tiempo real

Mientras utilizas la aplicación:
- tu ubicación se actualiza automáticamente
- el avance de la ruta se sincroniza
- los cambios llegan inmediatamente al sistema

---

# 🔗 Recomendaciones importantes

## ✅ Durante la ruta

- sigue el orden sugerido
- revisa direcciones antes de salir
- mantén internet activo
- reporta novedades inmediatamente

---

## ✅ Si una entrega falla

- selecciona el motivo correcto
- agrega observaciones si es necesario
- continúa con el siguiente punto

---

# ❓ Preguntas frecuentes

## ¿Puedo cambiar el orden de las entregas?

El sistema recomienda un orden optimizado.  
Lo ideal es seguirlo para evitar retrasos.

---

## ¿Qué pasa si pierdo internet?

La sincronización puede retrasarse hasta recuperar conexión.

---

## ¿Qué hago si no encuentro la dirección?

Marca la entrega como FALLIDA e indica el motivo correspondiente.

</details>

## Manual del Cliente
<details>

<summary> Ver contenido </summary>

# 📦 Con Empaques — Manual del Cliente

# 📌 Introducción

Este manual está diseñado para clientes que desean hacer seguimiento a sus pedidos.

No necesitas:
- crear cuenta
- iniciar sesión
- descargar aplicaciones adicionales

Solo necesitas el código de seguimiento.

---

# 🎯 Cómo funciona el seguimiento

Cada pedido tiene un código único.

Con ese código puedes:
- consultar el estado actual
- visualizar el avance de la entrega
- revisar ubicación aproximada
- recibir actualizaciones en tiempo real

---

# 1️⃣ Consultar un pedido

Dirígete a la sección **Seguimiento**.

Ahí encontrarás un campo para ingresar el código.

Escribe el código recibido y presiona consultar.

Si el código es válido, podrás ver:
- estado del pedido
- avance de la entrega
- ubicación aproximada
- información actualizada en tiempo real

⚠️ Si el código no existe, el sistema mostrará un mensaje de error.

---

🎥 Video: Seguimiento del cliente  
https://drive.google.com/file/d/1uIZddiNnJ_p54Gpbgvdq1MO9GsCAZAwj/view?usp=sharing

---

# 2️⃣ Estados del pedido

Los pedidos pueden pasar por distintos estados:

⚪ EN_BODEGA → pedido preparado  
🟡 PENDIENTE → listo para salir  
🟢 EN_CAMINO → repartidor en ruta  
✅ ENTREGADO → entrega completada  
🔴 FALLIDO → ocurrió un problema  

Si la entrega falla, también podrás ver el motivo reportado.

---

# 3️⃣ Seguimiento en tiempo real

Mientras el repartidor avanza:
- el estado cambia automáticamente
- la información se actualiza sola
- puedes revisar el progreso sin recargar la página

💡 El sistema muestra una ubicación aproximada del pedido sin exponer datos sensibles del repartidor.

---

# 🔗 Recomendaciones importantes

## ✅ Para hacer seguimiento correctamente

- usa el código completo
- revisa actualizaciones periódicamente
- mantén abierta la vista de seguimiento

---

# ❓ Preguntas frecuentes

## ¿Necesito crear cuenta?

No. Solo necesitas el código de seguimiento.

---

## ¿Puedo ver la ubicación exacta del repartidor?

No. El sistema muestra únicamente una ubicación aproximada.

---

## ¿Qué significa FALLIDO?

Indica que ocurrió un problema durante la entrega.  
El sistema mostrará el motivo reportado.

</details>

# Presentaciones

Además de esta documentación, también puedes consultar los manuales por roles en Canva:

- Manual del Logístico: 

[LINK_PRESENTACION_LOGISTICO](https://www.canva.com/design/DAHKb6upGJc/0pSyOa2HCEihMNVTYA0D4g/edit)

- Manual del Repartidor:
 
[LINK_PRESENTACION_REPARTIDOR](https://www.canva.com/design/DAHKbyfGNlQ/qY893LpyPNyuF65ooEsYcQ/edit)

- Manual del Cliente: 

[LINK_PRESENTACION_CLIENTE](https://www.canva.com/design/DAHKb3UWxd0/NSS-Q6Xb4iYB1tIPmEhjmQ/edit)

</details>

---

## Despliegue de la Aplicación
<details>
<summary> Ver contenido </summary>

Link de la página: http://32.196.118.8/login

Usuario admin: admin@gmail.com
Contraseña: 123456789

Código de pedido de ejemplo: PE-4F0AE0FC83

Una vez finalizado el desarrollo de las funcionalidades principales de la aplicación, se inició el proceso de despliegue con el objetivo de garantizar portabilidad, escalabilidad y facilidad de mantenimiento del sistema. Para ello, se tomó la decisión de utilizar contenedores Docker como tecnología principal de despliegue.

En primera instancia, se diseñó y configuró un archivo Dockerfile independiente para cada uno de los servicios de la arquitectura: el frontend, el backend y el microservicio encargado del sistema de routing. Esto permitió encapsular las dependencias y configuraciones específicas de cada componente, asegurando un entorno de ejecución consistente.

Posteriormente, se modificó el archivo docker-compose.yml con el fin de integrar las nuevas imágenes Docker que serían generadas para cada servicio como las bases de datos de mysql y mongodb. Gracias a esta configuración, fue posible orquestar toda la aplicación desde un único punto, facilitando tanto el despliegue como las pruebas locales y remotas.

Con la estructura de contenedores establecida, se creó un repositorio en Docker Hub para almacenar y distribuir las imágenes generadas del proyecto. A continuación, se implementó un flujo de integración y despliegue continuo mediante GitHub Actions. Para ello, se configuraron workflows y secrets en GitHub, permitiendo automatizar el proceso de construcción, actualización y publicación de imágenes cada vez que se realizaban cambios en el repositorio principal.

Después de configurar el pipeline de automatización, se realizaron múltiples pruebas para verificar el correcto funcionamiento del proceso completo de integración continua. Durante esta etapa se identificaron diversos errores relacionados con dependencias, configuración de contenedores y manejo de variables de entorno. Cada uno de estos inconvenientes fue analizado y corregido progresivamente hasta lograr una ejecución estable.

En cuanto a la infraestructura de despliegue, inicialmente se creó y configuró una instancia virtual en Google Cloud Platform (GCP). Sin embargo, tras ejecutar diferentes pruebas de rendimiento, se concluyó que la aplicación requería una mayor capacidad de procesamiento y memoria de la que ofrecían las instancias disponibles para el proyecto, lo que ocasionaba problemas de desempeño.

Debido a esto, se decidió migrar las pruebas de despliegue hacia Amazon Web Services (AWS), donde la aplicación presentó un comportamiento considerablemente más estable y eficiente. No obstante, durante esta etapa surgieron múltiples dificultades relacionadas principalmente con la gestión de variables de entorno y la comunicación entre servicios.

Finalmente, mediante ajustes en la configuración del archivo docker-compose, el uso adecuado de secrets en GitHub y la corrección de parámetros de despliegue, se logró estabilizar completamente la aplicación. Tras realizar las verificaciones correspondientes, se comprobó que todos los servicios funcionaban correctamente y que el pipeline automatizado respondía de manera satisfactoria ante nuevas actualizaciones del proyecto.

El proceso representó un reto técnico importante para el equipo, ya que implicó resolver problemas de infraestructura, automatización y configuración distribuida. Sin embargo, el resultado final permitió obtener un despliegue funcional, automatizado y preparado para futuras escalas y mejoras del sistema.
</details>

</details>