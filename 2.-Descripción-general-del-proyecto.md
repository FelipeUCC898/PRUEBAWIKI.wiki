# Descripción General
## 2.1 Perspectiva del Producto
* <A continuación se presentara el modelo de contexto de nuestro proyecto
![WhatsApp Image 2024-09-30 at 3 48 45 PM](https://github.com/user-attachments/assets/2ef79993-1bb5-40f6-9d35-ed6b14e3275c)
>
## 2.2 Funciones del Producto
* <A continuacion se presenta el diagrama de clases del proyecto.>
(Aqui va el diagrama de clases)
## 2.3 Clases de usuarios y Caracteristicas
* <Dentro de nuestro diagrama de contexto los usuarios son: Empresa y Usuario.
* La empresa es un tipo de usuario el cual va a poder: Publicar Ofertas de Empleo, Gestionar Ofertas de Empleo, Recibir y Gestionar Postulaciones, Buscar y Filtrar Perfiles, Ver Conexiones y Actualizaciones, Mensajería con Candidatos y Conexiones, Recibir Notificaciones, Ajustar Privacidad, Configuración de Cuenta.

* Dentro del programa el usuario va a poder:Editar la información del perfil profesional, Subir una foto de perfil, Cargar un banner personalizado, Enviar solicitudes de conexión a otros usuarios, Recibir solicitudes de conexión, Gestionar las conexiones con otros usuarios, Ver actualizaciones de sus conexiones en un feed de noticias, Crear y publicar actualizaciones de estado, artículos y compartir contenido multimedia, Dar "me gusta" a publicaciones, Comentar en publicaciones, Usar un motor de búsqueda para encontrar perfiles, empresas y ofertas de empleo, Filtrar resultados de búsqueda por ubicación, industria o nivel de experiencia, Postularse a ofertas de empleo publicadas, Gestionar las postulaciones en una sección dedicada, Utilizar un sistema de mensajería para comunicarse con sus conexiones, Recibir notificaciones en tiempo real sobre nuevas solicitudes de conexión, mensajes y actualizaciones relevantes, Ajustar la privacidad de su perfil, Decidir quién puede ver su información, Gestionar las configuraciones de su cuenta y notificaciones, Integrar su perfil con servicios de terceros para importar portafolios de trabajo o certificaciones, Compartir su perfil y contenido en otras redes sociales.>
>
## 2.4 Entorno operativo
* <El sistema operará en navegadores web modernos y estará optimizado para funcionar tanto en dispositivos de escritorio como móviles. Deberá ser compatible con los sistemas operativos más utilizados (Windows, macOS, Linux, Android, iOS).>
## 2.5 Limitaciones de diseño y aplicación
* <La primera restriccion de diseño e implementacion es el lenguaje de programacion, utilizando el lenguaje python. La plataforma debe cumplir con los estándares de seguridad para la protección de datos personales y la autenticación segura (cifrado SSL/TLS). Además, debe poder integrarse con servicios de terceros, como sistemas de verificación de credenciales y redes sociales.>
## 2.6 Documentacion De Usuarios
* <No Aplica>
## 2.7 Supuestos y dependencias
* <Se asume que los servicios de terceros (como APIs de verificación de credenciales, importación de datos desde plataformas externas y redes sociales) estarán disponibles y funcionando de manera estable. La plataforma depende de la correcta integración con estos servicios, y cualquier cambio o interrupción en estos podría afectar la funcionalidad de la web.
Se asume que los servicios de almacenamiento en la nube (como AWS S3 o Azure Blob Storage) estarán disponibles para almacenar archivos multimedia subidos por los usuarios.
Se asume que la infraestructura de red tendrá un rendimiento adecuado y estable para garantizar la disponibilidad y velocidad de carga del sitio.
Se asume que los sistemas de base de datos utilizados (por ejemplo, bases de datos NoSQL o relacionales) estarán disponibles y correctamente mantenidos para garantizar la integridad y disponibilidad de los datos del usuario. Cualquier fallo en la base de datos podría impactar negativamente en la experiencia del usuario y en la disponibilidad de la plataforma.>