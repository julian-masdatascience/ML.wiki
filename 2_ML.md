# Regresion

Ahora estaremos estimando cuanto es el valor de un auto con base en la información histórica que tengamos de una base de datos.  Esto cambia radicalmente nuestro enfoque anterior, en donde básicamente estábamos clasificando si se sobreviviesen o no al naufragio del Titanic, ahora nos enfocaremos a generar un forecast de un valor numérico con base en los parámetros que vamos a entrenar a nuestro modelo de aprendizaje supervisado. 


## Objetivo
En este ejercicio realizará una regresión en el conjunto de datos de automóviles. Este conjunto de datos contiene un número de características para cada automóvil con las cuales estaremos prediciendo el precio de cualquier… si CUALQUIER AUTOMOVIL. 

## Paso 1: recopilar y preparar los datos
* En Azure ML Studio, cree un nuevo experimento llamado ML-T2-Regresión-Sunombre.
* Agregue a su experimento de los conjuntos de datos de ejemplo el de **Automobile price data (Raw)**
* Agregue el módulo de  Normalize Data  con afectación a todas las características numéricas exceptuando a la característica objetivo de Price
![](https://github.com/julian-masdatascience/ML/blob/master/images/2_1_normalize.jpg)
* Agregue el módulo de  Clean Missing Data con afectación a todas las características . Defina como Cleaning mode la opción remove entire row
*  Agregue un módulo de Split Data y asegure una distribución del 70% para entrenamiento
* Importe a su experimento de los conjutos de datos de ejemplo el de **Automobile price data (Raw)**
* Usar el módulo de  Normalize Data  con afectación a todas las características numéricas exceptuando a la caracteristica objetivo de Price
## Paso 2: entrena al modelo
* Agregue un módulo Modelo de Train Model al experimento y conecte la salida izquierda del Módulo de Split data a la entrada derecha del Modelo de Train. En el panel Propiedades del módulo Modelo de tren, use el selector de columnas para seleccionar la columna inprice. Esto establece la columna que estaremos entrenando al modelo para que realice la predicción.
* Agregue un módulo de Linear Regression al experimento y conecte la entrada izquierda de Train Model. Esto especifica que el modelo de regresión se entrenará utilizando el algoritmo de regresión lineal. Los hiperparámetros a usar son: 
•  Solution method: Ordinary Least Squares 
•  L2 regularization weight: 0.001 
•  Include intercept term: Unchecked 
•  Random number seed: 0
•  Allow unknown categorical levels: Marcado
## Paso 3: validar el modelo
* Agregue un módulo Score Model  y conéctelo con la salida del módulo de Train Model a la entrada izquierda del módulo , mientras que la entrada derecha recibirá la salida derecha del módulo de Split Data  
* Agregue un módulo Evaluate Model al experimento y conecte la salida del Score Model  
* Ejecute el modelo 
***
En este momento el modelo debe asemejarse a este:
https://github.com/julian-masdatascience/ML/blob/master/images/2_2_model.jpg
***
## Paso 4: interpreta los resultados

* Cuando finalice el experimento, visualice la salida del módulo Score Model  y seleccione
la columna Scored Labels. Luego, en el menú desplegable compare to, seleccione lnprice y verifique que El gráfico de diagrama de dispersión resultante se parece a este:
https://github.com/julian-masdatascience/ML/blob/master/images/2_3_dispersion.jpg?raw=true

Tenga en cuenta que los valores de la etiqueta de puntaje y el precio, en su mayoría caen en una recta imaginaria línea diagonal con poca dispersión, lo que indica que el modelo se ajusta razonablemente bien.
*  Visualice la salida del módulo Evaluate Model   y observe las métricas para el modelo 
•	Mean Absolute Error
•	Root Mean Squared Error
•	Relative Absolute Error
•	Relative Squared Error
•	Coefficient of Determination
Más Adelante veremos en clase como se interpretan.
