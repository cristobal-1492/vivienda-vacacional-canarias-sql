# Vivienda Vacacional en Canarias 

Análisis de la vivienda vacacional en Canarias entre los años 2019 y 2026 con los datos del Instituto Canario de Estadística (ISTAC), dirigido a inversores o gestores de viviendas vacacionales que quieran decidir dónde operar. 

## Preguntas de negocio 
1. ¿Cuántas viviendas y plazas hay por isla, y cómo ha evolucionado la oferta desde 2019? 
2. ¿Qué municipios concentran más oferta? 
3. ¿Dónde es más rentable operar?
4. ¿Dónde cayó más la oferta en el último año? 


## Datos 
- **tarifas.xlsx**: Tarifas y  tarifas media diaria según el tamaño de la vivienda de los municipios de las islas Canarias  
- **viviendas_ingresos**.xlsx: Número de viviendas, ingresos, plazas, viviendas reservadas, estancia media y tasa de reserva en los municipios de las islas Canarias 

Fuente: Instituto Canario de Estadística (ISTAC). Periodo: Enero de 2019 a Octubre de 2026 

## Herramientas 
- MySQL 
- Git y GitHub 

## Notas y limitaciones 
- Desconocido excluido: en los datos de octubre de 2026 'Desconocido' solo suma 2 viviendas disponibles, mientras que Canarias tiene 45.555 y el total de islas suma 45.553. Al excluirlo no se pierde nada de ninguna isla.
- Tasa de vivienda reservada, estancia media y tarifa no se pueden sumar porque son medias o porcentajes. Por eso los valores de las islas se toman directamente del Excel, y no se calculan sumando municipios. 
