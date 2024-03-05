------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 05/03/2024 |
| Nombre | Guardar información de las citas en el historial de clientes. |
| Descripción | Al momento en que el cajero o el sistema cierran la cita se procede a guardar un reporte con los datos de la misma. |
| Datos entrada | Número de la cita, nombre del cliente, nombre del cajero que lo atendió, servicio que solicitó, sede de la cita, observaciones. |
| Datos salida | Reporte de la cita. |
| Actor | Sistema |
| Requerimiento base | RQ-06 |
| Precondiciones | Haber cerrado la cita. |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
|   | 1. Se toma toda la información necesaria para hacer el reporte de la atención prestada. | 
|   | 2. Se realiza un reporte con todos los datos previamente capturados. |


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el llamado, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
-----------------------