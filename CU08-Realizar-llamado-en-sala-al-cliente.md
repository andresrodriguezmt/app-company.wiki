------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 04 / 03 / 2024 |
| Nombre | Realizar llamado en sala al cliente| 
| Descripción | El empleado de cualquier servicio, al momento de terminar su cita, deberá seleccionar el siguiente empleado que se encuentre en la sala para atenderlo, dentro de este proceso de nueva atención, se encuentra el llamado en sala al cliente, donde el mismo permitirá evidenciar a todos los clientes, el siguiente turno correspondiente a la atención que dará dicho cajero, este llamado se realizará mediante un botón, con el nombre de "LLAMADO EN SALA", el cual estará localizado en la lista de citas por atender para ese servicio, durante ese día, cabe recalcar que esta lista de datos (tabla) con las citas pendientes a atender por parte de los cajeros estará ordenada por orden de fecha y hora más pronta a suceder, por lo tanto solamente deberá el empleado darle click al botón de la primera cita de la tabla, donde al mismo tiempo despues de darle click a ese botón, en pantalla se mostrará el número de turno que sigue por atender, el nombre del empleado que tomará o dara la atención y el modulo o sitio donde se debe dirigir el cliente, para recibir la atención.|
| Datos de entrada | número de turno a atender, nombre del empleado y número de cajero donde se atenderá|
| Datos salida | número de turno a atender, nombre del empleado y número de cajero donde se atenderá| 
| Actor | Empleado |
| Requerimiento base | RQ-07 | 
| Precondiciones | Crear la tabla de visualización de citas para atender por parte de empleados|
| Postcondiciones| Enviar correo electrónico a cliente en modo de advertencia |
| Mockup | ![WhatsApp Image 2024-03-15 at 5 26 41 PM](https://github.com/andresrodriguezmt/proyectoIngSoft1-G15/assets/91474146/efa6034f-9d1e-4427-bf28-26623107e9c3) | 

-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
| 1. Se dirige al apartado de visualización de citas que faltan por atender|  |
| 2. Hace click sobre el botón "LLAMADO EN SALA", en el registro correspondiente al siguiente cliente en el número de turno| | 
| |3. Selecciona de la información de la cita, el número de turno correspondiente al cliente| 
| | 4. Selecciona de la información del empleado, el nombre del cajero y el sitio donde está atendiendo|  
| | 5. Muestra en pantalla la información correspondiente al número de turno siguiente que será atendido, nombre del empleado que atenderá la cita y el sitio dentro de la sede donde atenderá al cliente el empleado | 


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 2. Al seleccionar la información de la cita, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje: "Ocurrió una desconexión con la bases de datos" |