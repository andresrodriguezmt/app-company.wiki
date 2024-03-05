------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 05/03/2024 |
| Nombre | Cambiar el estado de cliente. |
| Descripción | El sistema realizara 4 cambios de estado para la entidad cliente dentro del programa, donde el realizará y permitirá cambiar el estado del cliente a en espera, atendiendo, atendido y no asistió, a cada uno de los 4 mencionados anteriormente, pudiendo de esta forma cambiar los diferentes estados según la situación lo requiera. |
| Datos entrada | N/A |
| Datos salida | Estado del cliente. |
| Actor | Sistema |
| Requerimiento base | RQ-06 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
|   | 1. Se seleccione el cliente para cambiar el estado. | 
|   | 2. Se hace el cambio de estado por (en espera, atendiendo, atendido o no asistió) según se requiera. |


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el llamado, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
-----------------------