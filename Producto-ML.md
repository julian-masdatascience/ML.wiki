# Ahora generaremos un productos de Analítica avanzada
![](https://madridpress.com/upload/images/04_2020/3666_tecnologia_empresas_2_0.jpg)
## Objetivo

Construir un dashboard que demuestre cuatro puntos clave que se requieren en el negocio:

1.	Explicación automática de desviaciones mes a mes de la información
2.	Explicación de valores claves que afectaron ese resultado
3.	Segmentación de datos
4.	Análisis no-supervisado desde la Nube


## Análisis de tendencias
* Nos conectamos a la bsae de datos que usamos usualmente y descargamos la tabla  **FacInternetSales**
* Creamos una visualización de tipo Line 
*  En el axis colocamos DueDate, dejando solo los tipos Year y Month , en el campo de valor se coloca TotalProductCost
* Defina un impacto por año y analice los resultados, ¿Qué concluye usted?
* Realice el mismo ejercicio pero de un mes del mismo año y analice los resultados, ¿Qué concluye usted?

## Análisis de segmentación 
Usaremos la misma tabla que previamente hemos construido. 
* Crea una nueva pestaña para hacer este análisis 
* Arrantrmos al lienzo el objeto Key-influencers (ya explicamos en clase que hace) 
*  En Analizar se incluye el TotalProductCost, ya que queremos ver que afecta el valor total del producto. En los campos de Explicar por, incluya ProductKey, RevisionNumber, SalesOrderLineNumber,PromotonKey y los campos que usted identifique interesntes
* Agregue un filtro por año, usando el campo DueDate, y defina año de análisis e identifique los principales influenciadores, ¿Qué concluye usted?

* Realice el mismo ejercicio pero ahora analizando los segmentos de datos, ¿Qué concluye usted?

## Análisis en la Nube  
 
* Publicar su producto de datos
* Nos dirigimos al mi área de trabajo,  conjunto de datos y  flujos de datos,  seleccionamos obtener conclusiones rápidas.
* ¿Qué datos obtuvo? ¿son coherentes?


## Bonus – Análisis de distribución  
 
* Crea una nueva pestaña para hacer este análisis 
* Importar la tabla informacion_paises
* Arrastramos al lienzo el objeto Decomposition tree  (ya explicamos en clase que hace) 
*  En Analizar se incluye la mortalidad. En los campos de Explicar por incluimos continente, región, país. 
*  Al Analizar los resultados, ¿Qué concluye usted?
* Agregue un filtro por año , y defina año de análisis e identifique los altos y bajos impactos, ¿Qué concluye usted?
