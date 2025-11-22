## Diagrama de depliegue

![diagrama de despliegue](https://github.com/user-attachments/assets/99124591-8237-426e-89b7-a35d198f990e)

El diagrama representa cómo está distribuido el sistema que permite a los usuarios recibir recordatorios y gestionar sus pausas activas. La arquitectura combina una aplicación móvil, un servidor de aplicación y una base de datos en la nube.

1. **Dispositivo móvil (App Flutter)**  
   El usuario interactúa mediante una aplicación instalada en su teléfono. Desde allí configura sus horarios de trabajo, recibe alertas para realizar pausas activas y registra su actividad diaria. La app está desarrollada en Flutter (Dart) y se comunica con el servidor vía HTTP/REST.


2. **Servidor de aplicación (API Spring Boot)**  
   Sus responsabilidades incluyen: procesar las solicitudes enviadas desde la app, validar tiempos de inactividad, generar notificaciones de pausas activas, administrar la información registrada por cada usuario. El servicio está desarrollado en Spring Boot / Java y responde en formato JSON.

3. **Base de datos en la nube (PostgreSQL – Render)**  
   En esta base de datos se almacena toda la información del sistema, como: configuraciones del usuario, horarios de pausa, estados de actividad, registros históricos. Render proporciona alta disponibilidad y escalabilidad para garantizar un servicio confiable.
