------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez - 01 / 03 / 2024 |
| Nombre | Eliminar fechas que ya ocurrieron de la disponibilidad de empleados| 
| Descripción | Al momento que las citas ya han sucedido, las fechas y las horas que fueron almacenadas en la disponibilidad de los empleados anteriormente, quedarán en desuso, por lo mismo, la memoria de la base de datos de esa entidad se llenará diariamente, quedando con datos que no tienen un nuevo uso, dando en un futuro problemas de velocidad para el acceso a la información almacenada en la misma, por lo cual, esas fechas serán eliminadas de la disponibilidad de empleados, cabe recalcar que esta eliminación seguirá este proceso, verificación con el sistema al finalizar el día si esa fecha y hora asociada a esa jornada laboral ya sucedio, si es correcta esta condición, la información que se encuentra relacionada con esa misma sera eliminada, de lo contrario seguira igual hasta que cumpla esa condición, dajandonos al final de día la base de datos con solo los registros de disponibilidad de los días siguientes|
| Datos entrada | fecha (dia / mes / año) y hora (hora / minuto / segundo) del sistema, fecha y hora almacenadas en disponibilidad de empleados| 
| Datos salida | N/A | 
| Actor | Sistema |
| Requerimiento base | RQ-02 | 
| Precondiciones | Crear la disponibilidad de los empleados |
| Postcondiciones| N/A |
| Mockup | ![WhatsApp Image 2024-03-15 at 5 15 12 PM](https://github.com/andresrodriguezmt/proyectoIngSoft1-G15/assets/91474146/166e8166-c0ad-4106-be8c-39114be65a3d) | 



-----------------------

##  Flujo

| Actor | Sistema |
|---------| -------- |
| | 1. Verifica que sean las 4:00 pm(hora de finalización de jornada laboral)|
| | 2. Entra a los registros que están asociados con la fecha actual (dia / mes / año) que tiene el sistema| 
| | 3. Verifica que las fechas dentro de la disponibilidad ya sucedieron|
| | 4. Elimina los registros de la disponibilidad de los empleados que se encuentren asociados a esa fecha|


##  Excepciones

| Paso | Solución |
| ---------- | ----------- |
| 6. Al eliminar la información, ocurre una desconexión abrupta a la base de datos del programa| Generar un mensaje en un pop up el cual mostrara el siguiente mensaje "Ocurrió una desconexión con la bases de datos" |