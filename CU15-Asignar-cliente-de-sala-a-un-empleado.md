------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 05/03/2024 |
| Nombre | Asignar cliente de sala a un empleado. |
| Descripción | En el momento en que un cajero este en estado "libre" se le asignara automáticamente el siguiente cliente en la cola de espera. |
| Datos entrada | Nombre cliente, nombre cajero, fecha y hora de la cita. |
| Datos salida | Nombre del cliente. |
| Actor | Sistema |
| Requerimiento base | RQ-07 |
| Precondiciones | El cajero debe tener el estado "libre", el cliente debe tener el estado "en espera". |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
|   | 1. Se toma el cliente en espera que sigue en la cola y se le asigna al cajero | 
|   | 2. El cajero puede empezar a hacer llamados al cliente asignado. |


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el llamado, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
-----------------------