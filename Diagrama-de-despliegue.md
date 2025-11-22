## Diagrama de depliegue

![diagrama de despliegue](https://github.com/user-attachments/assets/99124591-8237-426e-89b7-a35d198f990e)

El sistema está compuesto por tres elementos principales:

* Aplicación móvil (Flutter):
El usuario interactúa desde su dispositivo móvil mediante una app ligera que envía solicitudes al servidor para consultar y actualizar información.

* Servidor de aplicación (Spring Boot):
Este servidor procesa toda la lógica del negocio a través de una API REST. Se encarga de recibir las solicitudes del móvil, validarlas y ejecutar las operaciones correspondientes.

* Base de datos en la nube (PostgreSQL – Render):
Es el repositorio central donde se almacenan de forma segura los datos del sistema. El servidor consulta y actualiza esta base según las acciones realizadas por el usuario.
