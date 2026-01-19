# Flavor Report

## Capítulo I: Introducción

### 1.1. Startup Profile

#### 1.1.1. Descripción de la Startup

**Flavor** es una propuesta gastronómica innovadora que fusiona la riqueza de la cocina peruana con técnicas modernas, todo en un ambiente diseñado para evocar la calidez del hogar. Como startup, buscamos digitalizar la experiencia tradicional de un restaurante mediante una plataforma web robusta (desarrollada en React y Java) que gestione reservas y, en una etapa futura, pedidos de delivery.

**Misión:** Ofrecer una experiencia culinaria que combine la innovación de la alta cocina con la calidez de un hogar peruano, construyendo una comunidad respetuosa y fidelizada a través de un servicio accesible y de calidad.

**Visión:** Convertirse en el referente gastronómico local para familias y turistas que buscan nuevas experiencias, integrando la tecnología para facilitar el acceso a una comida exquisita sin perder el trato humano y cercano.

### 1.2. Solution Profile

Esta sección describe cómo la tecnología y la propuesta de valor de Flavor resuelven necesidades específicas del mercado actual.

#### 1.2.1. Antecedentes y problemática

Para comprender el entorno, analizamos la situación bajo el enfoque de las `5W's y 2H's`:

-   **What (Qué):** Existe una desconexión en la oferta actual: los restaurantes de "alta cocina" suelen percibirse como fríos o elitistas, mientras que los restaurantes "caseros" a menudo carecen de innovación o herramientas digitales eficientes.
    
-   **Who (Quién):** Nuestro público abarca desde familias que buscan un lugar seguro y cómodo, hasta turistas y jóvenes profesionales ("foodies") que desean explorar nuevas experiencias gastronómicas.
    
-   **Where (Dónde):** En el local físico para la experiencia completa y, digitalmente, a través de nuestra plataforma web que permite visualizar la carta y gestionar reservas desde cualquier lugar.
    
-   **Why (Por qué):** Los clientes modernos valoran su tiempo y la estética. La falta de digitalización en restaurantes tradicionales genera frustración por esperas innecesarias o falta de información visual sobre los platos.
    
-   **How (Cómo):** Mediante "Flavor Web", una aplicación que actúa como escaparate digital interactivo, permitiendo a los usuarios conectar con la historia de los platos, reservar mesa y sentirse bienvenidos antes de siquiera llegar al local.
    

#### 1.2.2. Lean UX Process

##### 1.2.2.1. Lean UX Problem Statements

Hemos observado que los clientes de nivel socioeconómico medio y medio-alto buscan experiencias gastronómicas que sean sofisticadas pero no intimidantes. Sin embargo, las opciones actuales les obligan a elegir entre "calidad/innovación" y "comodidad/calidez".

**La pregunta clave es:** ¿Cómo podemos ofrecer una experiencia gastronómica innovadora y tecnológica que mantenga la esencia de "sentirse en casa", facilitando el proceso de reserva y elección para familias y turistas?

##### 1.2.2.2. Lean UX Assumptions

-   **Business Assumptions:** Creemos que una web visualmente atractiva y funcional aumentará la tasa de ocupación del restaurante. Asumimos que la "comida innovadora con estilo peruano" fidelizará a los clientes si el servicio es cálido.
    
-   **User Assumptions:** Creemos que nuestros usuarios (familias y turistas) prefieren asegurar su mesa vía web antes que llamar o hacer fila. Asumimos que valoran ver fotos de alta calidad de los platos antes de pedir.
    

##### 1.2.2.3. Lean UX Hypothesis Statements

-   **Creemos que** al implementar un sistema de reservas web intuitivo, reduciremos el tiempo de espera en el local. **Sabremos que** tuvimos éxito cuando las reservas online representen el 40% de la ocupación total.
    
-   **Creemos que** al mostrar la historia y el origen "casero" de los platos innovadores en la web, aumentaremos la conexión emocional con la marca. **Sabremos que** tuvimos éxito cuando recibamos reseñas que mencionen la "calidez" de la experiencia.
    
-   **Creemos que** al dirigirnos a familias y turistas con una propuesta de calidad/precio justa, lograremos una recurrencia mensual en los clientes locales.

##### 1.2.2.4. Bussiness Model Canvas (similar al Lean UX Canvas)

![Bussines Model Canvas](/img/Lean%20UX%20Canvas%20Flavor.png)

---
### 1.3. Segmentos Objetivos
#### Segmento objetivo #1: El Organizador Familiar (Enfoque Hogareño)

-   **Perfil:** Padres o madres de familia, rango de 30 a 50 años.
    
-   **Intereses:** Buscan lugares seguros, cómodos y con buena atención para ir con hijos o familiares mayores. Valoran la relación calidad/precio.
    
-   **Comportamiento Digital:** Usan la web para verificar precios, ubicación y asegurar que haya sitio (reservas). Buscan "sentirse en casa".
    

#### Segmento objetivo #2: El Explorador Gastronómico / Turista (Enfoque Innovador)

-   **Perfil:** Jóvenes profesionales y turistas, rango de 20 a 35 años.
    
-   **Intereses:** Buscan "nuevas experiencias" y platos "instagrameables". Les atrae la fusión y la innovación culinaria.
    
-   **Comportamiento Digital:** Valoran una UI/UX moderna, fotos de alto impacto y la facilidad para compartir el lugar en redes sociales.

----------

## Capítulo II: Requirements Development & Software Solution Design

### 2.1. Competidores

Flavor se posiciona en un nicho intermedio entre los restaurantes tradicionales ("huariques" o familiares) y la alta cocina moderna. Por ello, la competencia no solo son otros restaurantes, sino también las plataformas digitales que gestionan la demanda gastronómica.

#### 2.1.1. Análisis competitivo

##### Competidores Directos:

Son restaurantes locales que ofrecen comida peruana o fusión con un ticket promedio medio/alto.

-   **Restaurantes Fusión Locales:** Locales que ya ofrecen innovación culinaria. Suelen tener buena comida, pero a menudo carecen de una identidad "hogareña" (se sienten fríos o elitistas) y su presencia digital suele limitarse a Instagram o una web estática sin reservas reales.
    
-   **Restaurantes Tradicionales de "Mantel Largo":** Ofrecen la experiencia familiar y cálida, pero sus cartas suelen ser estáticas y poco innovadoras. Su tecnología es nula o muy básica (reservas por teléfono).
    

##### Competidores Indirectos:

-   **Apps de Delivery (Rappi, PedidosYa):** Aunque son canales de venta, también compiten por la "decisión de compra" del cliente. Ofrecen comodidad tecnológica, pero cobran altas comisiones y eliminan la experiencia de marca y el trato personalizado.
    
-   **Dark Kitchens:** Cocinas ocultas enfocadas solo en delivery. Compiten en innovación y precio, pero carecen totalmente del espacio físico y la calidez de hogar que Flavor propone como valor central.
    

#### 2.1.2. Estrategias y tácticas frente a competidores

Para destacar, Flavor aprovechará su naturaleza de startup tecnológica gastronómica:

##### Frente a restaurantes tradicionales y fusión:

-   **Digitalización de la Hospitalidad:** A diferencia de la competencia que usa reservas telefónicas, Flavor ofrecerá un sistema de reservas web en tiempo real, permitiendo al usuario asegurar su mesa sin llamadas frustrantes.
    
-   **Narrativa Visual (Storytelling):** Usaremos la web para contar la historia detrás de cada plato innovador, conectando emocionalmente con el usuario antes de que llegue al local (algo que un menú PDF en Facebook no logra).
    

##### Frente a Apps de Delivery (Estrategia futura):

-   **Canal Propio sin Comisiones:** Al desarrollar una plataforma propia (React + Java), Flavor podrá ofrecer mejores precios o beneficios exclusivos (como acumulación de puntos) al pedir directo, desincentivando el uso de apps de terceros.
    
-   **Control de la Data:** Ser dueños de la información del cliente nos permitirá personalizar ofertas y fidelizar (ej. saludo por cumpleaños), algo imposible a través de Rappi.
    

### 2.3. Needfinding

#### 2.3.1. User Personas

User Persona #1: Ana, la Organizadora Familiar

[Imagen de una mujer adulta sonriendo en una mesa familiar]

-   **Perfil:** 42 años, Madre de familia, trabaja en administración.
    
-   **Frase:** "Quiero que el domingo sea especial y que todos coman bien sin estrés".
    
-   **Objetivos:** Encontrar un lugar donde sus hijos y sus padres se sientan cómodos (hogareño) pero que la comida sea de calidad.
    
-   **Frustraciones:** Llamar para reservar y que no contesten, llegar y tener que esperar mesa, que la carta sea aburrida.
    
-   **Escenario de uso:** Busca desde su laptop en la oficina un lugar para el almuerzo del domingo.
    

User Persona #2: Carlos, el Foodie Curioso

[Imagen de un joven tomando foto a un plato de comida]

-   **Perfil:** 28 años, Desarrollador de Software, soltero.
    
-   **Frase:** "Busco sabores nuevos que valga la pena compartir en Instagram".
    
-   **Objetivos:** Probar platos innovadores, vivir una experiencia estética, procesos digitales rápidos.
    
-   **Frustraciones:** Webs lentas que no cargan en el móvil, no poder ver fotos de los platos antes de ir.
    
-   **Escenario de uso:** Busca en su celular un lugar para cenar con amigos un viernes por la noche.
    

#### 2.3.2. User Task Matrix

|**Tareas del Usuario**| **Frecuencia (Ana - Familia)** | **Importancia (Ana)** | **Frecuencia (Carlos - Foodie)** |  **Importancia (Carlos)** |
|--|--|--| -- | -- |
| **Buscar menú visual con precios** | Alta | Alta | Muy Alta | Critica |
|**Reservar mesa online** | Alta | Critica| Media | Alta |
|**Leer historia/origen del plato**|Baja|Media|Alta|Alta|
|**Consultar ubicación y parqueo**|Alta|Alta|Media|Media|
|**Contactar por WhatsApp**|Media|Alta|Baja|Baja|
|**Compartir perfil del restaurante**|Baja|Baja|Alta|Media|

#### 2.3.3. User Journey Mapping

_(Enfocado en el escenario: Ana reservando para una fecha especial)_

1.  **Descubrimiento:** Ana recuerda que es el cumpleaños de su esposo. Busca "restaurantes comida peruana acogedores" en Google.
    
2.  **Consideración:** Encuentra la web de **Flavor**. Le atrae el diseño moderno pero con fotos cálidas. Revisa el menú y ve platos que le gustan a su esposo.
    
    -   _Punto de dolor potencial:_ Si la web es lenta o no tiene precios, podría irse.
        
3.  **Decisión:** Decide reservar. Hace clic en "Reservar Mesa". Ve la disponibilidad en tiempo real para el sábado a las 8:00 PM.
    
4.  **Acción:** Confirma la reserva ingresando sus datos básicos. Recibe un correo de confirmación inmediato.
    
    -   _Oportunidad:_ El sistema le sugiere pedir un postre especial por adelantado.
        
5.  **Experiencia:** Llega al local, su mesa está lista (sin espera). La comida cumple la promesa de "innovación con sabor a casa".
    

#### 2.3.4. Empathy Mapping

_(Consolidado para el segmento objetivo principal)_


| **¿Qué ve?** | **¿Qué dice y hace?** |
|--|--|
| Ofertas de comida rápida o sitios muy caros | Busca reseñas en Google Maps |
| Fotos de amigos en lugares "de moda" | Pregunta a amigos "¿dónde comemos?" |
| Webs de restaurantes desactualizadas | Comparte fotos de sus platos si le gustan |
||Valora la atención rápida|
|**¿Qué oye?**|**¿Qué piensa y siente?**|
|"Vamos a lo de siempre, es más seguro"|"¿Será realmente bueno o solo es publicidad?"|
|"Ese lugar nuevo tiene buena pinta"|Quiere sentirse especial (trato personalizado)|
|Quejas sobre malas atenciones en otros locales| Miedo a equivocarse al elegir el lugar y arruinar la salida|
||Desea un equilibrio entre precio y calidad|


#### 2.3.5. Ubiquitous Language (Lenguaje Ubicuo)

Para garantizar que el equipo de desarrollo (tú) y el negocio (tu visión) hablen el mismo idioma al programar en Java/React:

-   **Comensal (Diner):** Usuario registrado que realiza reservas o pedidos. No usamos "usuario" para mantener el enfoque en hospitalidad.
    
-   **Experiencia Flavor:** El conjunto de servicio digital + físico. No vendemos solo "comida".
    
-   **Reserva Confirmada:** Estado en el sistema cuando el aforo ha sido descontado y el cliente notificado.
    
-   **Carta Interactiva:** El menú digital en la web que permite ver fotos, descripción, alérgenos y precios (no es un PDF).
    
-   **Anfitrión (Host):** El rol administrativo en el sistema que gestiona las reservas y la asignación de mesas (tu staff).
    
-   **Slot de Reserva:** Intervalo de tiempo disponible para ser reservado en el calendario.
    
----------

### 2.4. Requirements Specification

En esta sección formalizamos los requerimientos funcionales del MVP de Flavor: una web informativa con catálogo interactivo y gestión de reservas.

#### 2.4.1. User Stories

Hemos priorizado las historias que aportan valor inmediato a los segmentos "Familiar" y "Explorador".

##### Epic: Catálogo Gastronómico (Menu Showcase)

| **Story ID** | **User** | **Story Points** | **Título** | **Descripción**|
|--|--|--|--|--|
| **US-01** | Comensal (Carlos) |3|**Visualización de Carta Interactiva** | **Como** comensal curioso, **quiero** ver el menú con fotos de alta calidad y descripciones detalladas **para** decidir qué platos probar antes de ir. <br>**Criterios de Aceptación:** <br>- Dado que el usuario entra a "Nuestra Carta", debe ver categorías (Entradas, Fondos). <br>- Cuando selecciona en un plato, se despliega una modal con foto HD, ingredientes y precio. <br>- Entonces la carga de imágenes debe ser optimizada. |
| **US-02** | Comensal (Ana) | 1 | **Filtrado por Preferencias** | **Como** madre de familia, **quiero** filtrar los platos por etiquetas (Picante, Vegano, Apto niños) **para** elegir opciones seguras para mi familia. <br> **Criterios de Aceptación:** <br>- Existen "tags" visibles en cada plato. <br>- El filtro debe actualizar la lista en tiempo real (React State).|
---
##### Epic: Gestión de Reservas (Booking Core)

| **Story ID** | **User** | **Story Points** | **Título** | **Descripción**|
|--|--|--|--|--|
|**US-03**|Comensal (Ana)|5|**Solicitud de Reserva Web**|**Como** organizadora, **quiero** seleccionar fecha, hora y número de personas en un calendario web **para** asegurar mi mesa sin llamar por teléfono. <br>**Criterios de Aceptación:**<br>- Formulario valida que la fecha no sea pasada.<br>- Valida disponibilidad de aforo en el Backend (Java).<br>- Envía correo de "Solicitud recibida"|
|**US-04**|Admin (Dueño)|5|**Gestión de Disponibilidad**|**Como** administrador del local, **quiero** bloquear fechas u horas específicas desde mi panel **para** evitar sobreventas en días festivos.<br>**Criterios de Aceptación:**<br>- Panel de administración protegido por login.<br>- Opción de "Cerrar fecha" que deshabilita el calendario en el frontend.|
---
##### Epic: Identidad y Comunidad

| **Story ID** | **User** | **Story Points** | **Título** | **Descripción**|
|--|--|--|--|--|
|**US-05**|Turista|3|**Historia de los Platos**|**Como** turista, **quiero** leer la historia detrás de los platos fusión **para** entender la propuesta "innovadora pero hogareña".<br>**Criterios de Aceptación:**<br>- Sección "Nuestra Historia" con diseño _scrollytelling_.<br>- Integración de fotos del equipo/familia|
---

##### Epic: Landing page 

|**Story ID**| **User**|**Story Points**|**Título** |**Descripción**|
|--|--|--|--|--|
| VS1 |Comensal | 3 | El Menú (Evolución de "conocer platos") |Como Comensal curioso, quiero explorar la Carta Interactiva con fotos HD y filtros, para decidir qué probar antes de ir.|
| VS2 | Visitante | 3 |Sobre Nosotros (Evolución de "conocer la empresa") | Como Visitante, quiero leer la historia detrás de la fusión y el equipo, para sentir la calidez de hogar y confiar en la marca.|
| VS3 | Comensal| 5 | Promociones (Evolución de "afiliación")|Como **Comensal frecuente**, quiero registrarme en el club digital de Flavor para recibir beneficios exclusivos (como descuentos por cumpleaños) y evitar las comisiones de apps externas.|
|VS4| Comensal| 3 |Contacto (Evolución de "información adicional")|Como **Organizadora familiar (Ana)**, quiero acceder rápidamente a la ubicación exacta e información de **estacionamiento** en la sección de contactos, para planificar la logística familiar sin estrés.|
|VS5|Comensal| 8 |Reservas (Evolución de "agendar un espacio")| Como Comensal, quiero visualizar la disponibilidad de mesas en tiempo real y reservar mi slot automáticamente, para asegurar mi espacio sin tener que llamar. |

---

#### 2.4.3. Product Backlog (Priorizado para MVP)

Organizamos el trabajo para tu primer Sprint de desarrollo (Java + React).

1.  **US-01:** Visualización de Carta Interactiva (Valor: Alto | Esfuerzo: Medio)
    
2.  **US-05:** Historia de los Platos (Valor: Alto | Esfuerzo: Bajo - _Quick Win_)
    
3.  **US-03:** Solicitud de Reserva Web (Valor: Crítico | Esfuerzo: Alto)
    
4.  **US-04:** Gestión de Disponibilidad (Valor: Alto | Esfuerzo: Alto)
    
5.  _US-Futura:_ Carrito de compras para Delivery (Post-MVP).
    

----------

### 2.5. Strategic-Level Domain-Driven Design

Para una arquitectura Java profesional, aplicaremos DDD para separar las responsabilidades del negocio gastronómico.

#### 2.5.1. EventStorming (Resumen de Flujos)

Identificamos los eventos de dominio clave para el sistema:

-   **Booking Context:** `ReservaSolicitada` -> `DisponibilidadVerificada` -> `MesaAsignada` -> `ReservaConfirmada` -> `EmailEnviado`.
    
-   **Menu Context:** `PlatoCreado` -> `PrecioActualizado` -> `PlatoDesactivado (por falta de stock)`.
    

#### 2.5.2. Context Mapping

Definimos cómo interactúan los módulos del backend monolítico modular:

-   **Menu Catalog Context:** Núcleo de información. Provee datos de platos.
    
-   **Booking Management Context:** Núcleo transaccional. Gestiona la disponibilidad de mesas.
    
-   **Identity & Admin Context:** Gestiona el acceso del staff para administrar la plataforma.
    
-   **Notification Context (Generic):** Servicio para enviar correos de confirmación (Gmail API / SendGrid).
    

#### 2.5.3. Software Architecture (Modelo C4)

##### 2.5.3.1. Context Level

-   **Sistema Flavor:** Interactúa con el Comensal (Web), el Administrador (Dashboard) y el Sistema de Correo Externo.
    

##### 2.5.3.2. Container Level

1.  **Web Application (Frontend):** React + Tailwind CSS. Consumida por Comensales.
    
2.  **Admin Portal (Frontend):** React (posiblemente la misma app con rutas protegidas). Consumida por el Dueño.
    
3.  **API Backend:** Java Spring Boot. Expone endpoints REST (`/api/menu`, `/api/bookings`).
    
4.  **Database:** PostgreSQL o MySQL. Almacena Platos, Reservas y Usuarios.

----------

## 2.6. Tactical-Level Domain-Driven Design

Esta sección describe el diseño táctico basado en DDD, detallando cómo se estructuran los diferentes Bounded Contexts de la plataforma. Incluye la organización de las capas de dominio, aplicación, infraestructura e interfaz, así como los diagramas que facilitan la comprensión técnica y funcional del sistema.

### 2.6.1. Bounded Context: Booking Management (Gestión de Reservas)

Este contexto maneja la lógica crítica del negocio: asegurar mesas en tiempo real sin conflictos de horario, eliminando la necesidad de llamadas telefónicas y garantizando que el aforo del restaurante *Flavor* se respete.

#### 2.6.1.1. Domain Layer (Reglas de Negocio)

| Class / Interface | Type | Responsibility |
| --- | --- | --- |
| **Booking** | Aggregate Root | Entidad principal. Controla la fecha, hora, estado (`PENDING`, `CONFIRMED`, `CANCELLED`) y el tamaño del grupo. |
| **DiningTable** | Entity | Representa una mesa física en el local con una capacidad específica (ej. 2, 4, 6 personas). |
| **TimeSlot** | Value Object | Define el intervalo de tiempo de la reserva (ej. 2023-10-25 de 19:00 a 21:00). Garantiza que no se solapen horas inválidas. |
| **BookingRepository** | Interface | Puerto de salida para persistencia (guardar/buscar reservas). |
| **AvailabilityDomainService** | Domain Service | Lógica compleja que cruza `Booking` vs `DiningTable` para confirmar si hay aforo disponible antes de aceptar una solicitud. |

**Reglas de Negocio:**

* No se permiten reservas con menos de 2 horas de anticipación.
* Una mesa no puede tener dos reservas activas en solapamiento de horario (`TimeSlot`).
* El sistema debe bloquear automáticamente fechas festivas definidas por el administrador.

#### 2.6.1.2. Interface Layer (API REST)

| Component | Technology | Responsibility |
| --- | --- | --- |
| **BookingController** | Spring REST | `POST /api/bookings` (Crear solicitud), `GET /api/bookings/availability` (Consultar slots), `PATCH /api/bookings/{id}/cancel` (Cancelar). |
| **AdminBookingController** | Spring REST | `GET /api/admin/bookings` (Ver lista para el staff), `PUT /api/admin/availability/block` (Bloquear fechas). |

#### 2.6.1.3. Application Layer (Orquestación)

| Component | Type | Responsibility |
| --- | --- | --- |
| **CreateBookingUseCase** | @Service | Recibe el DTO, valida disponibilidad usando el dominio, guarda la reserva y dispara el evento `BookingCreatedEvent`. |
| **CancelBookingUseCase** | @Service | Busca la reserva, cambia el estado a `CANCELLED` y libera la mesa. |
| **BookingNotificationListener** | @Component | Escucha `BookingCreatedEvent` y envía el correo de confirmación al comensal (usando JavaMail o servicio externo). |

#### 2.6.1.4. Infrastructure Layer (Persistencia y Herramientas)

| Component | Type | Responsibility |
| --- | --- | --- |
| **BookingRepository** | Interface | Puerto (Dominio). |
| **BookingJpaRepository** | Spring Data JPA | Implementación conectada a PostgreSQL. |
| **DiningTableJpaRepository** | Spring Data JPA | Acceso a la configuración de mesas. |
| **EmailNotificationAdapter** | @Component | Implementación técnica para el envío de correos (SMTP/SendGrid). |

#### 2.6.1.5. Bounded Context Database Design Diagram

Este diagrama refleja la estructura de tablas para soportar el módulo de reservas en PostgreSQL.

```mermaid
erDiagram
    DINING_TABLE ||--o{ BOOKING : "has"
    CUSTOMER ||--o{ BOOKING : "makes"
     
    DINING_TABLE {
        bigint id PK
        int number "Número de mesa visual"
        int capacity "Capacidad de personas"
        string location "Interior, Terraza"
        boolean is_active
    }

    BOOKING {
        bigint id PK
        bigint table_id FK
        bigint customer_id FK
        timestamp start_time
        timestamp end_time
        int diners_count "Cantidad de personas"
        string status "PENDING, CONFIRMED, CANCELLED"
        string special_requests
        timestamp created_at
    }

    CUSTOMER {
        bigint id PK
        string full_name
        string email
        string phone_number
    }

```
Se refleja un modelo no oficial el cual sera la base para la elaboración del mismo, es por ello que a continuación se mostrará el archivo ".erd" de la base de datos:

Primera visualización de la base de datos:
![Base de datos](/img/db_ss.PNG)


Tabla Users y Roles, el tipo de relacion es 1:N 
![Tabla roles y usuarios](/img/db_users.PNG)


Tabla Bookings, Dinning tables y Orders, los tipos de relaciones son 1:N & 1:1 
![Tabla Bookings, Dinning tables y Orders](/img/db_booking.PNG)


Tabla OrderItems, MenuItems y Categories, el tipo de relación es 1:N
![Tabla OrderItems, MenuItems y Categories](/img/db_order_item.PNG)


Finalmente tenemos MenuItemTags y Tags donde se maneja la relacion 1:N pero la tabla principal (MenuItemTag) recepciona de muchos a muchos es decir N:N
![Tabla MenuItemsTags y Tags](/img/db_tags.PNG)