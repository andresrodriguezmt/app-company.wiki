------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 05/03/2024 |
| Nombre | Enviar correo electrónico de advertencia al cliente. |
| Descripción | Al monumento que se le hace el primer llamado en sala al cliente . |
| Datos entrada | Nombre cliente, correo, fecha y hora de la cita. |
| Datos salida | Información consignada en el correo enviado. |
| Actor | Cliente |
| Requerimiento base | RQ-03 |
| Precondiciones | Haber realizado el agendamiento de la cita. |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
| 1. Picha el botón de agendar cita  | 
|   | 2. Se consulta en la persistencia el agendamiento de la cita. |
|   | 3. Se envía un correo con el formato de confirmación. |


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al pinchar el botón, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
-----------------------