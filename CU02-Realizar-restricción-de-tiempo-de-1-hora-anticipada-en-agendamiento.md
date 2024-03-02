------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 01 / 03 / 2024 |
| Nombre | Realizar restricción de tiempo de 1 hora anticipada en agendamiento|
| Descripción | Realizar una restricción en la visualización de las disponibilidades de los empleados, ya que en cada uno de los agendamientos que realizan los clientes, el horario deberá ser posterior a una 1 a la que se encuentran realizando la solicitud de la cita, por lo tanto, la disponibilidad se mostrará dependiendo del horario en el cual realiza el agendamiento, siendo esa lista de datos de fecha (día / mes / año) y hora (hora / minuto / segudo) 1 hora posterior a hora actual del sistema. Por ejemplo, si el cliente empieza a realizar el formulario de agendamiento a las 8:00 am, en el apartado de solicitud debe mostrar (si se encuentran disponibles estos horarios), desde las 9:00 am en adelante. Por lo tanto, para realizarlo,se deberá tomar en cuenta la hora actual de Bogotá, Colombía y del ordenador desde donde se está realizando el agendamiento, para posteriormente sumarle 1 hora y esa hora sera el mínimo dato de fechas a empezar a visualizar|
| Datos entrada | hora del sistema, hora actual de Bogotá, hora de inicio de empezar formulario|
| Datos salida | lista de datos con la fecha (día / mes / año) y hora (hora / minuto / segundo) de disponibilidad | 
| Actor | Cliente |
| Requerimiento base | RQ-01 | 
| Precondiciones | Crear la disponibilidad de los empleados y el formulario de agendamiento para citas de clientes|
| Postcondiciones| N/A|
| Mockup | N/A | 

-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
| 1. Hace click sobre el boton agendar citas | |
| | 2. Toma la hora actual cuando el cliente entra al llenado del formulario | 
| | 3. Realiza cálculo para conocer el resultado de sumar 1 hora a la actual |
| | 4. Realiza la restricción de visualización de disponibilidad, tomando el cálculo generado anteriormente|
| | 5. Implementa la restricción a la lista de datos de fecha (día | / mes / año) y hora (hora / minuto / segundo) de la disponibilidad| 
| | 6. Muestra la lista de datos de disponibilidad con la restricción ya implementada |


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 6. Al tomar la  hora del sistema, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |