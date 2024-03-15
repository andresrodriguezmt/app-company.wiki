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
| Mockup | ![WhatsApp Image 2024-03-15 at 5 15 13 PM](https://github.com/andresrodriguezmt/proyectoIngSoft1-G15/assets/91474146/3f964934-b4b6-4789-982a-7ca9b9863dbb)| 

-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
|1. Se dirige a la pantalla de reportes||
|2. Da click sobre el botón "REPORTE SERVICIO MÁS USADO".| |
| | 3. Realiza la acción correspondiente para encontrar el servicio más usado dentro de la entidad de clientes.| 
| | 4. Realiza el cálculo para saber la cantidad de veces que se ha realizado ese servicio que más ha sido utilizado.|
| | 5. Selecciona la sede donde  se esta haciendo la acción de conocer el servicio más usado.| 
|| 6. Muestra la información (Nombre del servicio más utilizado, cantidad de veces utilizado por los clientes, sucursal o sede del banco) en una lista de datos. |

##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 3. Al Seleccionar la información del servicio más repetido en la entidad historial de cliente, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |