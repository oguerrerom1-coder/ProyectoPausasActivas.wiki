## Diagrama de depliegue

![diagrama de despliegue](https://github.com/user-attachments/assets/99124591-8237-426e-89b7-a35d198f990e)

El diagrama muestra cómo está distribuido el sistema que permite a los usuarios gestionar y recibir recordatorios para realizar pausas activas, usando una arquitectura móvil–servicio–base de datos en la nube.

* Dispositivo móvil (App Flutter): El usuario utiliza una aplicación instalada en su teléfono. Desde allí configura sus tiempos de trabajo, recibe notificaciones de pausas activas y registra su actividad. La app es ligera, intuitiva y se comunica constantemente con el servidor.

* Servidor de aplicación (API Spring Boot): Este servidor procesa toda la lógica del sistema:

** gestiona horarios configurados por el usuario,

** calcula momentos de inactividad,

** envía las alertas correspondientes,

** y administra el historial de pausas activas.

** La comunicación con el móvil se realiza mediante servicios REST seguros en formato JSON.

* Base de datos en la nube (PostgreSQL en Render): Aquí se almacena toda la información necesaria para operar el sistema:

** preferencias del usuario, tiempos configurados, registros de pausas, y estado de actividad.

**Esta infraestructura en la nube garantiza disponibilidad, seguridad y escalabilidad.
