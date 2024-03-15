------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 04 / 03 / 2024 |
| Nombre | Cambiar el estado de empleado | 
| Descripción | El sistema realizara 3 cambios de estado para la entidad empleado dentro del programa, donde el mismo realizará y permitirá cambiar el estado de empleado de libre, en espera y ocupado a cada uno de los 3 anteriormente mencionado, siendo de esa forma cambiar el estado de libre a en espera, de en espera a ocupado, de en espera a libre y de ocupado a libre|
| Datos entrada | estado actual del empleado| 
| Datos salida | estado cambiado del empleado| 
| Actor | Sistema |
| Requerimiento base | RQ-05 | 
| Precondiciones | N / A|
| Postcondiciones| N/A |
| Mockup | N/A | 

-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
| | 1. Selecciona el empleado al cual se le cambiará el estado | 
| | 2. Realiza el cambio del valor de la variable estado a libre, en espera o acupado |
| | 3. Guarda el estado cambiado dentro de la información del empleado en la bases de datos del programa| 


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 6. Al guardar la información actualizada del empleado, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |