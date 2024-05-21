------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 05 / 03 / 2024 |
| Nombre | Cambiar el estado de la cita | 
| Descripción | El sistema realizara 4 cambios de estado para la entidad cita dentro del programa, donde el mismo realizará y permitirá cambiar el estado de la cita de activa, en espera, terminada y inasistencia de cliente a cada algunos de los 3 anteriormente mencionado, realizándose de esa forma lo siguiente: cambiar el estado de activa a terminada, y de activa a inasistencia de cliente. |
| Datos salida | estado cambiado de la cita (activa, terminada, inasistencia de cliente) | 
| Actor | Sistema |
| Requerimiento base | RQ-04 | 
| Precondiciones | Cerrar la cita por parte del empleado, cerrar automáticamente la cita |
| Postcondiciones| N/A |
| Mockup | N/A | 

-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
| | 1. Selecciona la cita a la cual se le cambiará el estado | 
| | 2. Realiza el cambio del valor de la variable estado (Activa, Terminada o Inasistencia de cliente)|
| | 3. Guarda el estado cambiado dentro de la información de la cita en la base de datos del programa| 


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 3. Al guardar la información actualizada del estado de la cita, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |