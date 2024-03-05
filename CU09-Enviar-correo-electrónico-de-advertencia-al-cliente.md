------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 05/03/2024 |
| Nombre | Enviar correo electrónico de advertencia al cliente. |
| Descripción | Al monumento que se le hace el primer llamado en sala al cliente y empieza el tiempo de espera de 3 min, se le envia un correo indicandole que tiene 3 min para presentarse ante el cajero asignado. El formato del correo a enviar sera el siguiente. ![image](https://github.com/andresrodriguezmt/proyectoIngSoft1-G15/assets/112587672/89c017b9-323c-410f-a0cf-92ce0705c373) |
| Datos entrada | Nombre cliente, nombre cajero, puesto de trabajo, correo, fecha y hora de la cita. |
| Datos salida | Información consignada en el correo enviado. |
| Actor | Cajero |
| Requerimiento base | RQ-05 |
| Precondiciones | Haber sido llamado por lo menos una vez. |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
| 1. El empleado hace el primer llamado en sala al cliente.  | 
|   | 2. Se consulta en la persistencia el agendamiento de la cita. |
|   | 3. Se envía un correo con el formato de aviso. |


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el llamado, falla la conexión a la persistencia  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
| 2. El enviar el corereo, rebote por no existir.  | Generar un mensaje popup con el texto "El correo electrónico registrado no existe".  | 
-----------------------