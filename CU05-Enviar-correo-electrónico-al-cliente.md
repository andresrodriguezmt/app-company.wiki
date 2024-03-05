------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 29/02/2024 |
| Nombre | Enviar correo electrónico al cliente. |
| Descripción | Se pinchara el botón de agendamiento de cita y al momento de que se realiza la acción de enviar un correo confirmando la cita ya apartada. El formato del correo es el que se ve a continuación. ![image](https://github.com/andresrodriguezmt/proyectoIngSoft1-G15/assets/112587672/732fc320-5d61-47d2-8f59-7c5c19643ea8) |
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
| 1. Picha el botón de agendar cita.  | 
|   | 2. Se consulta en la persistencia el agendamiento de la cita. |
|   | 3. Se envía un correo con el formato de confirmación. |


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al pinchar el botón, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
| 2. El enviar el corereo, rebote por no existir.  | Generar un mensaje popup con el texto "El correo electrónico registrado no existe".  | 
-----------------------