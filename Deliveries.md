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

* **Público objetivo y contexto**

En el siguiente diagrama de contexto se puede apreciar el flujo de información entre el sistema y los actores externos involucrados.

<img width="869" height="860" alt="image" src="https://github.com/user-attachments/assets/a0a63367-6c9b-4836-80f6-7597591d3931" />


* **Descripción del proceso de interacción**

En el siguiente diagrama de casos de uso se representan las interacciones entre los distintos roles (actores) y las funcionalidades del sistema.

<img width="888" height="695" alt="image" src="https://github.com/user-attachments/assets/d66f9a01-8fb0-40c7-a34e-9773a5524285" />

En el siguiente diagrama de actividades se representa el flujo de acciones y decisiones que describen el comportamiento del sistema durante la ejecución del proceso.

<img width="1111" height="740" alt="image" src="https://github.com/user-attachments/assets/003cf8aa-1856-41ca-9d35-486bf780d8e1" />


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

* **Modelado del dominio**

* **Descripción de los componentes**

* **Diagrama de componentes del sistema**
</details>

## Diseño de Interfaces

<details>
<summary> Ver contenido </summary>

* **Prototipo**

* **Prueba prototipo**
</details>