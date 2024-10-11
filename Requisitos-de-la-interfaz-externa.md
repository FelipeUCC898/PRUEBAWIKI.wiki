# Requisitos de la interfaz externa

## 3.1 Interfaces de usuario
* <Propuesta de interfaz de usuario:
* ![image](https://github.com/user-attachments/assets/a97d4444-a680-4053-86df-aef711b674c7)

* Logo de la web:
* ![Leonardo_Phoenix_Haz_un_logo_para_una_aplicacion_web_el_cual_t_1-removebg-preview](https://github.com/user-attachments/assets/db87d1e1-6b34-4181-bb8b-9137eca7d624)

>


## 3.2 Interfaces de software
* <(No aplica)>
## 3.3 Interfaces de software
* <El sistema interactuará con varios componentes y servicios de software externos. Las interfaces más relevantes incluyen:
Servicios de Autenticación:

Integración con servicios de autenticación externa (e.g., OAuth 2.0, Google, LinkedIn, o Facebook) para permitir un inicio de sesión rápido y seguro.
Base de Datos:

El sistema debe conectarse a bases de datos SQL o NoSQL para almacenar la información de usuarios, conexiones, publicaciones, mensajes y ofertas de empleo. Las consultas deben ser rápidas y eficientes para garantizar un rendimiento óptimo.
Servicios de Almacenamiento en la Nube:

Los archivos multimedia, como fotos de perfil y banners, se almacenarán utilizando servicios de almacenamiento en la nube (e.g., AWS S3 o Azure Blob Storage), lo cual permite gestionar grandes volúmenes de contenido multimedia de forma eficiente.
APIs de Terceros:

La plataforma se integrará con APIs de terceros para importar datos de portafolios, certificaciones o verificaciones de credenciales profesionales (RQ0028).>
## 3.4 Interfaces de Comunicacion
* <El sistema utilizará diferentes protocolos de comunicación para garantizar la transmisión de datos y notificaciones en tiempo real:

Protocolo HTTPS para la comunicación entre navegadores:

Toda la comunicación entre el cliente y el servidor se realizará a través de HTTPS, asegurando que los datos estén cifrados en tránsito mediante certificados SSL/TLS.
WebSockets:

Para las notificaciones en tiempo real sobre mensajes, solicitudes de conexión y actualizaciones (RQ0021, RQ0022, RQ0023), se utilizarán WebSockets, proporcionando una conexión persistente entre el servidor y el cliente.
Correo Electrónico:

La plataforma enviará correos electrónicos para confirmaciones de registro, recuperación de contraseñas (RQ003), y notificaciones relacionadas con ofertas de empleo o solicitudes de conexión. Se integrará con servicios de envío de correo electrónico como SendGrid o Amazon SES.

El Protocolo de control de transmisión (TCP) es un estándar de comunicación que permite a los programas y dispositivos de una red intercambiar mensajes. En el contexto de bases de datos, TCP/IP es un protocolo que permite que las aplicaciones JDBC se conecten a los servidores de datos.
>
