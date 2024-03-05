------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 05 / 03 / 2024 |
| Nombre | Realizar reporte de servicio más usado | 
| Descripción | En la pantalla del empleado se encontrara un apartado (segunda pantalla secundaria) de reportes, en el mismo se encontrara un botón con el nombre "REPORTE SERVICIO MÁS USADO", el cual mediante una lista de datos, en la misma se mostrará la siguiente información: Nombre del servicio más utilizado, cantidad de veces utilizado por los clientes, sucursal o sede del banco, es importante mencionar que este reporte se realizará para cada una de las sucursales que tiene el banco | 
| Datos entrada | Nombre del servicio más utilizado, cantidad de veces utilizado por los clientes, sucursal o sede del banco |
| Datos salida | N/A|
| Actor | Empleado |
| Requerimiento base | RQ-06 | 
| Precondiciones | Cerrar cita por parte del empleado, Almacenar citas en el historial de cliente.|
| Postcondiciones| N / A|
| Mockup | N/A | 

-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
|1. Se dirige a la pantalla de reportes||
|1. Da click sobre el botón "REPORTE SERVICIO MÁS USADO".| |
| | 2. Realiza la acción correspondiente para encontrar el servicio más usado dentro de la entidad de clientes.| 
| | 3. Realiza el cálculo para saber la cantidad de veces que se ha realizado ese servicio que más ha sido utilizado.|
| | 4. Realiza la eliminación del registro de la cita con el estado de terminada de la entidad cita en la base de datos.| 


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 4. Al Seleccionar la información de la entidad de citas el registro de la cita, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |