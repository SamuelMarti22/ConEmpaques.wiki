## Resumen del proyecto

Este proyecto consiste en el desarrollo de una plataforma web orientada a la gestión logística de entregas para la empresa ConEmpaques S.A.S., con el objetivo de optimizar y centralizar el proceso de distribución de sus productos.

Actualmente, la empresa depende de servicios de transporte externos, lo que genera retrasos e incertidumbre en los tiempos de entrega. Como respuesta a esta problemática, el proyecto propone una solución de software que permita a ConEmpaques implementar un sistema propio de envíos, gestionando de manera directa a sus domiciliarios, rutas y pedidos.

La plataforma ofrece funcionalidades como la planificación y asignación de rutas óptimas, el seguimiento en tiempo real de los pedidos, la gestión de puntos de entrega y usuarios, así como dashboards informativos para el personal logístico y administrativo. De esta manera, se busca mejorar la eficiencia operativa, reducir la dependencia de terceros y brindar mayor transparencia y confianza a los clientes finales.

Este repositorio contiene la documentación técnica, el diseño de la arquitectura y el desarrollo del sistema, sirviendo como apoyo académico y como base funcional para la solución propuesta.

---

## Stack y Tecnologías

El proyecto está desarrollado utilizando un stack moderno orientado a aplicaciones web escalables y de tiempo real.

#### Frontend

**React:** Librería principal para la construcción de interfaces de usuario dinámicas e interactivas.

**TypeScript:** Lenguaje utilizado para mejorar la mantenibilidad y robustez del código.

**MapBox** API: Integración de mapas interactivos para la visualización de rutas, puntos de entrega y seguimiento de pedidos.

#### Backend

**Node.js:** Entorno de ejecución utilizado para la lógica del servidor y la gestión de peticiones.

**TypeScript:** Implementado en el backend para mantener consistencia, tipado fuerte y escalabilidad.

**Socket.io:** Comunicación en tiempo real para el seguimiento de pedidos y la actualización de estados.

#### Microservicios y APIs

**Microservicio de Routing:** Servicio independiente encargado del cálculo de rutas óptimas y reconocimiento de puntos.

**Google OR-Tools API:** Utilizada para la optimización de rutas y problemas de enrutamiento.

**OpenStreetMap API:** Fuente de datos geográficos para el cálculo de rutas.

#### Bases de Datos

**MySQL:** Base de datos relacional para la gestión estructurada de usuarios, pedidos y configuraciones.

**MongoDB:** Base de datos no relacional para el manejo de datos flexibles y de alta frecuencia, como eventos de tracking.

#### Infraestructura

**AWS:** Plataforma de nube utilizada para el despliegue y alojamiento del sistema.

**Docker:** Contenerización de servicios y bases de datos para facilitar el despliegue y la gestión del entorno.

---

## Glosario de terminos

Para mayor claridad utilizaremos los siguientes terminos dentro de la realización del proyecto

**Administrador:** Propietario de la empresa Con Empaques S.A.S. encargado de la toma de decisiones estratégicas y administrativas relacionadas con la operación y el crecimiento de la empresa.

**Logístico:** Empleado encargado de planificar, coordinar y supervisar los procesos logísticos de Con Empaques S.A.S., incluyendo la preparación y organización de las distribuciones.

**Repartidores:** Personal contratado para realizar la distribución de los productos, efectuando las entregas en las direcciones previamente establecidas.

**Puntos de entrega:** Lugares o direcciones específicas donde se realiza la entrega de los productos a los clientes.

**Cluster (Ruta de distribución):** Conjunto de puntos de entrega agrupados estratégicamente para conformar la ruta que seguirá un repartidor, con el fin de optimizar tiempos y recursos.

Tracking (Seguimiento): Funcionalidad que permite el seguimiento en tiempo real de los repartidores durante su recorrido de distribución, brindando información sobre ubicación, avance y estado de las entregas.

