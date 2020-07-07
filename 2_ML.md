# Regresion - Y ¿ si predecimos un Valor ?

Ahora estaremos estimando cuanto es el valor de un auto con base en la información histórica que tengamos de una base de datos.  Esto cambia radicalmente nuestro enfoque anterior, en donde básicamente estábamos clasificando si se sobreviviesen o no al naufragio del Titanic, ahora nos enfocaremos a generar un forecast de un valor numérico con base en los parámetros que vamos a entrenar a nuestro modelo de aprendizaje supervisado. 


## Objetivo
En este ejercicio realizará una regresión en el conjunto de datos de automóviles. Este conjunto de datos contiene un número de características para cada automóvil con las cuales estaremos prediciendo el precio de cualquier… si CUALQUIER AUTOMOVIL. 

## Paso 1: recopilar y preparar los datos
* En Azure ML Studio, cree un nuevo experimento llamado ML-T2-Regresión-Sunombre.
* Agregue a su experimento de los conjuntos de datos de ejemplo el de **Automobile price data (Raw)**
* Agregue el módulo de  Select Columns in Dataset e incluya todos exceptuando normalized-losses
 
* Agregue el módulo de  Clean Missing Data con afectación a todas las características . Defina como Cleaning mode la opción remove entire row
*  Agregue un módulo de Split Data y asegure una distribución del 70% para entrenamiento
## Paso 2: entrena al modelo
* Agregue un módulo Modelo de Train Model al experimento y conecte la salida izquierda del Módulo de Split data a la entrada derecha del Modelo de Train. En el panel Propiedades del módulo Modelo de tren, use el selector de columnas para seleccionar la columna price. Esto establece la columna que estaremos entrenando al modelo para que realice la predicción.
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
![](https://github.com/julian-masdatascience/ML/blob/master/images/2_2_model.jpg)
***
## Paso 4: interpreta los resultados

* Cuando finalice el experimento, visualice la salida del módulo Score Model  y seleccione
la columna Scored Labels. Luego, en el menú desplegable compare to, seleccione lnprice y verifique que El gráfico de diagrama de dispersión resultante se parece a este:

![](https://github.com/julian-masdatascience/ML/blob/master/images/2_3_dispersion.jpg) 

Tenga en cuenta que los valores de la etiqueta de puntaje y el precio, en su mayoría caen en una recta imaginaria línea diagonal con poca dispersión, lo que indica que el modelo se ajusta razonablemente bien.
*  Visualice la salida del módulo Evaluate Model   y observe las métricas para el modelo 
•	Mean Absolute Error
•	Root Mean Squared Error
•	Relative Absolute Error
•	Relative Squared Error
•	Coefficient of Determination
Más Adelante veremos en clase como se interpretan.

* Responda [Esta encuesta](https://forms.gle/XsyR5cHTEvFt8HfK9) para validar sus resultados. 
***
# Bonus Track!!

## Publiquemos nuestro servicio Web

Con el experimento listo…
* haga clic en el ícono SET UP WEB SERVICE en la parte inferior de Azure ML Studio y haga clic en  Predictive Web Service [Recommended]. 
* Una nueva pestaña del Experimento se creará automáticamente, esta nueva pestaña será nuestro servicio Web. 
**Nota:** El servicio web actualmente devuelve las etiquetas calificadas y todos los demás campos. Tendremos que modifíquelo para devolver solo el precio previsto.  
* Elimine la conexión entre el módulo Score Model y el módulo de  Webservice input. Su salida la conectará con el modulo Score Model
* Agregue un módulo  Select Columns in Dataset  después del modulo de Apply Transformation y seleccione todas las columnas excepto la que vamos a predecir Price. Su salida va a ser la entrada al modulo de Score Model.

* Elimine la conexión entre el módulo Score Model y el módulo de  Webservice output.
* Agregue un módulo  Select Columns in Dataset  al experimento y conecte la salida del Módulo Score Model. Luego, en el panel Propiedades  utilice el selector de columnas para seleccionar solo la columna  Scored Labels. La salida de este modulo es la entrada de Web Service output

* Asegúrese de que el experimento predictivo ahora tenga el siguiente aspecto, y luego guárdelo y ejecútelo:
![](https://github.com/julian-masdatascience/ML/blob/master/images/2_4_model.jpg)
 
**Nota:** Los modulos que se encuentren en el cuadrante rojo , son los que tuvimos que modificar. 

Implementar y usar el servicio web
* En el experimento Autos [Exp. Predictiva], haga clic en el icono Implementar servicio web en la parte inferior de la ventana de Azure ML Studio.
* Espere unos segundos para que aparezca la página del panel y presione Test
* Probemos el servicio web con los siguientes datos
1. ymboling: 0 
2. normalized-losses: 0 
3. make-id: 1 
4. fuel-type: gas
5. spiration: turbo 
6. num-of-doors: four 
7. body-style: sedan 
8. drive-wheels: fwd 
9. engine-location: front 
10. wheel-base: 106 
11. length: 192.5 
12. width: 71.5 
13. height: 56 
14. curb-weight: 3085 
15. engine-type: ohc 
16. num-of-cylinders: five 
17. engine-size: 130 
18. fuel-system: mpfi 
19. bore: 3.15 
20. stroke: 3.4 
21. compression-ratio: 8.5 
22. horsepower: 140 
23. peak-rpm: 5500 
24. city-mpg: 17 
25. highway-mpg: 22 

5. Tenga en cuenta el precio previsto, y luego cambie el tipo de combustible a diesel y prediga el precio nuevamente.
> Pruebe con mas opciones para ver los resultados que obtiene. 

