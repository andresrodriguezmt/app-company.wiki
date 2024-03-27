------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 15/03/2024 |
| Nombre | Realizar visualización de citas agendadas. |
| Descripción | Realizar la visualización de las citas que fueron agendadas previamente por parte de los clientes, a un servicio en especifico y en una sucursal que posee el banco, esta visualización mediante una tabla, permitirá observar la siguiente información, número de turno de la cita, nombre del cliente, nombre del servicio solicitado, un apartado para realizar un llamado en sala al cliente y otro para poder terminar la cita por parte del empleado. |
| Datos entrada | cita agendada por un cliente | 
| Datos salida |número de turno de la cita, nombre del cliente, nombre del servicio solicitado, un apartado para realizar un llamado en sala al cliente y otro para poder terminar la cita por parte del empleado |
| Actor | Empleado |
| Requerimiento base | RQ-21 |
| Precondiciones | Agendar citas por parte de los clientes |
| Postcondiciones | Realizar un llamado en sala al cliente y cerrar cita por parte del empleado |
| Mockup | N/A |

----------

## Flujo
| Actor | Sistema |
| ------ | ----------- |
|1. Da click sobre el apartado para visualizar las citas agendadas ||
| |2. Realiza una busqueda dentro de la base de datos para traer las citas que fueron agendadas previamente por los clientes.| 
| |3. Genera una tabla por servicio con la siguiente informacion: número de turno de la cita, nombre del cliente, nombre del servicio solicitado, un apartado para realizar un llamado en sala al cliente y otro para poder terminar la cita por parte del empleado.|

---------

## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer la busqueda de información de citas agendadas, falla la conexión a la persistencia | Generar un mensaje en un pop-up con el texto "No se tiene conexión la base de datos del programa." |
-----------------------