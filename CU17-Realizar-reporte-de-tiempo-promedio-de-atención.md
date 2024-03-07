------------------------
##  Identificación 

| Campo | Información |
| ------ | ----------- |
| Autor | @Alexander Uribe - 07/03/2024 |
| Nombre | Realizar reporte de tiempo promedio de atención. |
| Descripción | Luego de terminar cada atención al cliente por parte del cajero, el sistema recopilara datos como (Nombre del servicio prestado, nombre de la sede, tiempo del servicio) para posteriormente tener el calculo inmediato de el promedio de atención por sede y posteriormente poder generar un reporte por día, mes o año de cada una de las sedes según corresponda o de acuerdo a la necesidad del banco. Estas opciones para generar dicho reporte estarán consultadas en un formulario para luego visualizar dicho reporte pinchando un botón. |
| Datos entrada | Tiempo de atención, nombre sede, nombre de servicio. |
| Datos salida | Tiempo promedio de atención, nombre de sede, nombre de servicio. |
| Actor | Administrador |
| Requerimiento base | RQ-10 |
| Precondiciones | Haber terminado la cita por parte del cajero y que el cliente se haya presentado. |
| Postcondiciones | N/A |
| Mockup | N/A |


## Flujo
| Actor | Sistema |
| ------ | ----------- |
|   | 1. Recopila los datos (Tiempo de atención, sede y tipo de servicio) para calcular el promedio de la atención prestada y clasificarla. | 
| 2. Llena el formulario con todos los datos. |
| 3. Pincha el botón "GENERAR REPORTE". |
|   | 4. Genera el reporte según la información suministrada en el formulario. | 


## Excepciones
| Paso | Solución|
| ------ | ----------- |
| 1. Al hacer el llamado, falla la conexión a la persistencia.  | Generar un mensaje en un popup con el texto "No se tiene conexión con los datos." |
| 2. Al pichar el botón, falla la generación del reporte por falta de datos de a cuerdo al periodo de tiempo.  | Generar un mensaje en un popup con el texto "No se cuenta con los datos suficientes para generar el reporte." |
-----------------------