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

