------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | Andres Felipe Rodriguez Ramirez  - 15/03/2024 |
| Nombre | Ingresar información a la base de datos. |
| Descripción |  Ingresar a la base de datos del sistema la siguiente información: las 3 sucursales que posee el banco (nombre, número de empleados que tiene, hora que abre, hora que cierra), los 3 servicios que cada una de las sucursales ofrece (nombre del servicio), los 18 empleados (nombre, edad, cédula, nombre del servicio que atiende, sucursal donde trabaja, estado del empleado, contraseña, correo electrónico) que se dividen en 6 para cada una de las sucursales, teniendo en cuenta que 3 son para servicios de caja y los otros 3 para asesoría y obtención de nuevos productos y finalmente 10 clientes (nombre, edad, número de cuenta, fecha de creación de la cuenta, estado del cliente, correo electrónico, contraseña). |
| Datos entrada | 3 sucursales que posee el banco (nombre, número de empleados que tiene, hora que abre, hora que cierra), 3 servicios (nombre del servicio), 18 empleados (nombre, edad, cédula, nombre del servicio que atiende, sucursal donde trabaja, estado del empleado, contraseña, correo electrónico) y 10 clientes (nombre, edad, número de cuenta, fecha de creación de la cuenta, estado del cliente, correo electrónico, contraseña). |
| Datos salida | N / A |
| Actor | Sistema |
| Requerimiento base | RQ-20 |
| Precondiciones | N/A|
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
| |1. Hace ingreso a la base de datos de las 3 sucursales que posee el banco.| 
| |2. Hace ingreso a la base de datos de los 3 servicios que posee cada sucursal.|
| | 3. Hace ingreso a la base de datos de los 18 empleados que tiene el banco.|
| | 4. Hace ingreso a la base de datos de los 10 clientes que usaran los servicios del banco.| 



## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el ingreso de datos, falla la conexión a la persistencia | Generar un mensaje en un pop-up con el texto "No se tiene conexión la base de datos del programa." |
-----------------------