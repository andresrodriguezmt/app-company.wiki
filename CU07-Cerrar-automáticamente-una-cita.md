------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 05/03/2024 |
| Nombre | Cerrar automáticamente una cita. |
| Descripción | Luego de pasados 3 min desde el primer llamado se cierra la cita automáticamente. Poniendo inasistencia por parte del cliente y aviso de cierre automático de la cita. |
| Datos entrada | Nombre del cliente, nombre del asesor. |
| Datos salida | N/A |
| Actor | Sistema |
| Requerimiento base | RQ-05 |
| Precondiciones |  |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
|   | 1. Luego del tiempo limite de espera se cierra la cita automáticamente.  | 


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el llamado, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
-----------------------