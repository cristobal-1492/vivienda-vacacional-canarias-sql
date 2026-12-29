# Vivienda Vacacional en Canarias

Análisis de la vivienda vacacional en Canarias entre los años 2019 y 2026 con los datos del Instituto Canario de Estadística (ISTAC), dirigido a inversores o gestores de viviendas vacacionales que quieran decidir dónde operar.

## Preguntas de negocio

1. ¿Cuántas viviendas y plazas hay por isla, y cómo ha evolucionado la oferta desde 2019?
2. ¿Qué municipios concentran más oferta?
3. ¿Dónde es más rentable operar?
4. ¿Dónde cayó más la oferta en el último año?



## Datos

* **tarifas.xlsx**: Tarifas y  tarifas media diaria según el tamaño de la vivienda de los municipios de las islas Canarias
* **viviendas\_ingresos**.xlsx: Número de viviendas, ingresos, plazas, viviendas reservadas, estancia media y tasa de reserva en los municipios de las islas Canarias

Fuente: Instituto Canario de Estadística (ISTAC). Periodo: Enero de 2019 a Octubre de 2026

## Herramientas

* MySQL
* Git y GitHub

## Notas y limitaciones

* Desconocido excluido: en los datos de octubre de 2026 'Desconocido' solo suma 2 viviendas disponibles, mientras que Canarias tiene 45.555 y el total de islas suma 45.553. Al excluirlo no se pierde nada de ninguna isla.
* Tasa de vivienda reservada, estancia media y tarifa no se pueden sumar porque son medias o porcentajes. Por eso los valores de las islas se toman directamente del Excel, y no se calculan sumando municipios.
* Se reemplazan los ceros de las columnas "TarifaDe5a8" y "TarifaMasDe8" por null, porque darían resultados equivocados. Cuando tenemos un 0 significa que ese mes no hay dato, no un precio y que las medias y mínimos quedarían falseados.

## Limpieza de datos 
 Se crea una carpeta data\clean donde se añade una copia de los archivos para no tocar los originales.
### Viviendas e ingresos 
1. Se quitan las primeras 14 filas de arriba y las 7 últimas de abajo datos no necesarios, y filas vacías.
2. La primera fila pasa a ser el encabezado.
3. Se excluyen los filtros de 'Desconocido' y 'Canarias' sus datos no son influyentes en las islas.
4. Realizar relleno hacia abajo de la columna 'Indicador'.
5. Anulación de dinamización de todas las columnas menos 'Indicador' y 'Lugar'.
6. Se agrega columna llamada 'Isla'. 
7. Se agrega columna llamada 'Municipio'.
8. Columna atributo se le cambia el nombre a 'Mes'. 
9. Se dinamiza la columna 'Indicador' y se elige no agregar la columna 'Valor'. 
10. Se quita la columna 'Lugar' ya tenemos esos datos tanto en la columna 'Isla' como 'Municipio'. 
11. Se le realiza cambio de nombre y se ajustan los tipos de datos a las columnas. 

### Tarifas 
1. Se quitan las primeras 9 filas de arriba y las 8 últimas de abajo con datos no necesarios y filas vacías.
2. La primera fila pasa a ser el encabezado.
3. Se cambian los nombres de las dos primeras colunmas por 'Lugar' y 'Tamaño'.
4. En la columna 'Lugar' se cambia el valor de las celdas en blanco por null y se hace un relleno hacia abajo. 
5. Se excluyen los filtros de 'Desconocido' y 'Canarias' sus datos no son influyentes en las islas.
6. Anulación de dinamización de todas las columnas menos 'Lugar' y 'Tamaño'.
7. Se agrega columa llamada 'Isla' y se hace un relleno hacia abajo.
8. Se agrega columna llamada 'Municipio'
9. Se hace cambio de nombre a la columna 'Atributo' por 'Mes'.
10. Se dinamiza la columna 'Tamaño' y no se agrega la columna 'valor'. 
11. Se reemplaza los valores ceros de las columnas 'De 5 a 8' y de 'Más de 8' por null. 
12. Se elimina la columna 'Lugar', ya tenemos esos datos en las columnas 'Municipio' y en 'Isla'.
13. Se le realiza el cambio de nombre y se ajustan los tipos de datos a las columnas.

### Unión de las dos talas 
1. Se hace la combinación de las dos tablas con combinar consultas nuevas.
2. Se seleccionan las columnas en común de ambas tablas, 'Fecha', 'Isla' y 'Municipio'.
3. Se elige combinación externa que mantiene todas las filas de la primera tabla y trae lo que coincida de la segunda. 
4. Se expande las columnas diferentes.


## Modelo de datos

diseño de la tabla:

|Columna|Tipo|
|-|-|
|Isla|VARCHAR|
|Municipio|VARCHAR, vacío en filas de isla|
|Fecha|DATE, día 1 de cada mes|
|IngresosTotales|DECIMAL(11,2)|
|ViviendasDisponibles|INT|
|ViviendasReservadas|INT|
|PlazasDisponibles|INT|
|EstanciaMedia|DECIMAL(4,2)|
|Tasa|DECIMAL(5,2)|
|TarifaTotal, TarifaDe1a4, TarifaDe5a8, TarifaMasDe8|DECIMAL(6,2)|

Cada fila contiene los datos de los municipios e islas en un  mes, y lleva datos de ingresos, viviendas, plazas, estancia, tasa y tarifas.cada fila contiene los datos de los municipios e islas en un  mes, y lleva datos de ingresos, viviendas, plazas, estancia, tasa y tarifas.

