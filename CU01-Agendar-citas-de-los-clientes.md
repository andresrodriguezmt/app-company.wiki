------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 29 / 02 / 2024 |
| Nombre | Agendar citas de los clientes| 
| Descripción | Los clientes pueden agendar una cita en el banco DINIER, mediante el diligenciamiento de un formulario, los datos a diligenciar serán los siguientes, escoger entre la lista de datos de las 4 sedes que tiene el banco (Zona centro, Zona norte, Zona sur y Aeropuerto), escoger entre la lista de datos de los 3 servicios que el banco ofrece (Servicio de caja, Asesoría y Obtener nuevos productos), y finalmente seleccionar entre una lista de datos perteneciente a la disponibilidad de los empleados para atender a los clientes, esta lista mostrara la fecha (día / mes / años) y hora (hora / minuto / segundo) dentro del tiempo de apertura que tiene el banco (desde las 8:00 hasta las 4:00 pm) y que se debe agendar una hora antes a la escogida. Además estara la presencia de un boton el cual diga "AGENDAR CITA"|
| Datos entrada | sede del banco, servicio de banco, disponibilidad|
| Datos salida | N/A| 
| Actor | Cliente |
| Requerimiento base | RQ-01 | 
| Precondiciones | Crear la disponibilidad de los empleados |
| Postcondiciones| N/A |
| Mockup | ![Caso de uso 1](https://github.com/andresrodriguezmt/proyectoIngSoft1-G15/assets/91474146/16401c02-696f-4c56-93d0-e58a74fbfa94) | 


-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
| 1. Hace click sobre el botón para agendar cita |  |
| | 2. Se carga el formulario en pantalla para agendamiento de la cita | 
| 3. Diligenciamiento de los datos encontrados en el formulario: sede del banco, servicio de banco, disponibilidad | |
| 4. Hace click en el botón de enviar formulario|  |
| | 5. Verifica que ningún campo del formulario este vacío| 
| | 6. Realiza el almacenamiento de datos en la base de datos del programa| 


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 6. Al almacenar la  información, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |
 