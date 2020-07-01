.
En este momento vamos a explorar una herramienta del mercado, que sin necesidad de programar (desarrollar código) podamos tener modelos de aprendizaje automatico a unos simples clicks. 
Con este fin , vamos a usar la base de datos que estuvimos usando en nuestras clases de Data Warehousing, y pongamos a hablar a estos datos.

## Objetivo
Con base en una lista de clientes, podamos establecer si van a o no a comprar un producto de la tienda. 


### Pasos para la solución

## Paso 1 : Ingrese Azure Machine Learning Studio 


* Haga clic en + NUEVO / New en la parte inferior izquierda de la pantalla y seleccione Experimento en blanco.
* Ingrese un nombre para su experimento: Forecast compra cliente.
* Arrastre el módulo Importar datos (import data) 
* Especifique los detalles de conexión en el panel Propiedades.

![](https://github.com/julian-masdatascience/ML/blob/master/Talleres/2020-06-22_11-02-40.jpg)


* Especifique la consulta de la base de datos para leer los datos de interés.
SELECT * FROM [dbo].[clientes_objetivo]

* Ejecute el experimento haciendo clic en Ejecutar (run) debajo del experimento.

* Una vez que el experimento termine de ejecutarse correctamente, haga clic en el resultados de salida (Results datasets)  y seleccione Visualizar (Visualize) para ver los datos importados.


## Paso 2. Seleccionar los datos del experimento
Usualmente no se utilizan todos lo datos, ya que pueden no ser relevantes , en este caso estaremos eliminando dos columnas del modelo de información , lo cual nos permitirá obtener mejores resultados. Para hacer esto:

* Arrastre el módulo Seleccionar columnas (Select Columns in Dataset) en el conjunto de datos en Transformación de datos 
* Haga clic en Iniciar selector de columnas (Launch column selector) en el panel Propiedades
* Seleccionamos Por reglas (By Rules), Todas las columnas (All Columns) y describimos Excluir (Exclude), alli excluimos : CustomerAlternateKey y GeographyKey.


## Paso 3 Construye el modelo de Aprendizaje automatico
Lo primero que se debe usar siempre es una segmentación de datos, en donde un % irá a entrenar el modelo y el % restante , se usará como prueba, para entender si se entreno bien o no el mismo. 
En esta ocasión dividiremos los datos 80-20: 80% para entrenar un modelo de aprendizaje automático y 20% para probar el modelo. Ahora el paso a paso:


* Arrastre el módulo Split Data  .
* En el panel de propiedades, ingrese 0.8 para Fracción de filas en el primer conjunto de datos de salida (Fraction of rows in the first output dataset).
*  Arrastre el módulo Árbol de decisión potenciado de dos clases (Two-Class Boosted Decision Tree).
* Arrastre el modelo de Entrenamiento (Train Model)
* ¿cual campo vamos a enseñarle importante al modelo?, el que neceistamos para definir si nos compraran o no , la columna BikeBuyer
* Arrastre Score Model , lo cual nos permitirá evaluar le modelo.
* Ahora conectamos todo, la salida del Algoritmo va hacia el Train Model. Al Train model, le ingresa los datos de entrenamiento de la salida izquierda del Split data.
* La salida del Train model va al Score model , y la salida derecha del split data (datos de prueba) va  la segunda entrada del score Model. 


***

No todos los algoritmos se comportan de la misma manera, y nos generan los mismos resultados; por ende , una buena practica es integrar más de un algoritmo en la evaluación del modelo para seleccionar el que mejor resutlados nos de, es por ello que vamos a integrar otro arbol de decision pero ahora probabilistico , y para ello:

* Arrastre la máquina de punto de Bayes de dos clases (Two-Class Bayes Point Machine)
* Seleccione los demás pasos de Train model hasta Score Model, Copie y pegue. Ahora conecte de la misma manera que lo hizo con el anterior algoritmo. 
* Para comparar los resultados de ambos , se integra el modulo Evaluar modelo (Evaluate Model), y como entrada tendran las salidas de ambos Score Model.


# Paso 4 Resultados del Modelo 

* Ejecute el experimento
* Haga clic en el modulo Evaluar modelo (Evaluate Model), y como entrada tendran las salidas de ambos Score Model. puerto de salida en la parte inferior del módulo Evaluar modelo y haga clic en Evauación de resultados (Evaluation REsults) y Visualizar (Visualize).

1. Las métricas proporcionadas son la curva ROC, el diagrama de recuperación de precisión y la curva de elevación. Al observar estas métricas, podemos ver que el primer modelo funcionó mejor que el segundo. Para ver lo que predijo el primer modelo, haga clic en el puerto de salida del Modelo de puntuación y haga clic en Visualizar.

![](https://github.com/julian-masdatascience/ML/blob/master/Talleres/2020-06-22_11-59-47.jpg)


1. Verá dos columnas más agregadas a su conjunto de datos de prueba.
Probabilidades puntuadas: la probabilidad de que un cliente sea un comprador de bicicletas.
Etiquetas puntuadas: la clasificación realizada por el modelo - comprador de bicicleta (1) o no (0). Este umbral de probabilidad para el etiquetado se establece en 50% y se puede ajustar.
Al comparar la columna BikeBuyer (real) con las etiquetas puntuadas (predicción), puede ver qué tan bien ha funcionado el modelo. 