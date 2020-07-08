# Agrupación - Y ¿ ahora quien podrá ayudarnos?

![](https://blog.bismart.com/hs-fs/hubfs/Imported_Blog_Media/ClassificationAndClustering/Clustering&clasification-Animales.gif?width=800&name=Clustering&clasification-Animales.gif)

Uno de los temas más álgidos en las áreas de negocio, más allá de la famosas predicciones de cifras son la necesidad de poder entender la relación que existe entre la información que se maneja. Muchas veces la necesidad de agrupar nuestros clientes, productos, servicios o prioridades se nos vuelve tan complejo y tan estático que olvidamos que muchas veces en esa agrupaciones puede residir la clave de poder mejorar mi negocio y/o sobrevivir a mi entorno. 
Es en este caso, donde la falta de ideas y de entendimiento de los datos viene como salvador los algoritmos de aprendizaje no-supervisado, los cuales al no tener una hipótesis definida permiten realizar agrupaciones entre los datos con el fin de crear grupos/segmentos de información que me permitirán “minar” mi información y generar los insights que antes no tenia a mi mano. 


## Objetivo
En este ejercicio realizará un Clustering con la información que se uso en nuestro primer ejemplo de clasificación de clientes que ganaran más de 50.000 dólares al año, en ese momento teníamos clara nuestra búsqueda e hipó tesis , clasificar a nuevos clientes en esas dos clases definidas; ahora el reto cambia ya que vamos a  entender como están los clientes a través de la agrupación de datos y poder descubrir el potencial que tenemos actualmente. 

## Paso 1: recopilar y preparar los datos
Los datos de origen para el modelo de clasificación que creará se proporcionan como un conjunto de datos de muestra en Azure ML antes de que pueda usarlos para entrenar un modelo de clasificación, debe preparar los datos utilizando algunas de las técnicas que aprendió anteriormente en nuestras clases.

* En Azure ML Studio, cree un nuevo experimento llamado ML-T3-Clustering-Sunombre.
* Agregue a su experimento de los conjuntos de datos de ejemplo el de **Adult Census Income Binary 
Classification**
* Visualice la salida del conjunto de datos y revise los datos que contiene. Tenga en cuenta que el conjunto de datos contiene las siguientes variables:
• age (edad): una característica numérica que representa la edad del encuestado del censo.

• workclass (clase de trabajo): una característica de cadena que representa el tipo de empleo del encuestado del censo.

• fnlwgt '(fnlwgt): una característica numérica que representa la ponderación de este registro de la muestra del censo cuando se aplica a la población total.

• education (educación): una característica de cadena que representa el nivel más alto de educación alcanzado por el encuestado del censo.

• education-num '(educación-num): una característica numérica que representa el nivel más alto de educación alcanzado por el encuestado del censo.

• marital-status '(estado civil): una función de cadena que indica el estado civil del encuestado del censo.

• occupation'(): una característica de cadena que representa la ocupación del encuestado del censo.

• relationship '(relación): una característica categórica que indica el papel de relación familiar del encuestado del censo.

• race '(raza): una característica de cadena que indica el origen étnico del encuestado del censo.

• sex '(sexo): una característica categórica que indica el género del encuestado del censo.

• capital-gain '(Ganancia de capital): una característica numérica que indica las ganancias de capital realizadas por el encuestado del censo.

• capital-loss '(pérdida de capital): una característica numérica que indica las pérdidas de capital incurridas por el encuestado del censo.

• hours-per-week: '(horas por semana): una función numérica que indica la cantidad de horas trabajadas por semana por el encuestado del censo.

• native-country '(país nativo): una característica de cadena que indica la nacionalidad del encuestado del censo.

• Ganancia (income): Una calsificación queindica si la persona gana  mas  o menos de $50.000 USD al año.

***
**Nota:**  Antes de entrenar un modelo de clasificación en cualquier conjunto de datos, debe estar preparado adecuadamente para que el algoritmo de clasificación pueda trabajar eficazmente con los datos. En la mayoría de los escenarios reales, necesitaría explorar los datos y realizar una limpieza y transformación de datos para preparar los datos utilizando las técnicas descritas en los módulos anteriores de este curso; pero para los propósitos de este laboratorio, las tareas de exploración de datos ya se han realizado para determinar las transformaciones de datos que se requieren. Específicamente, algunas columnas se han identificado como redundantes o no predictivamente útiles, los valores numéricos en el conjunto de datos deben escalarse *, y los valores de cadena deben convertirse en características categóricas.
***
*  Agregue un módulo  Select Columns in Dataset  al experimento y conecte la salida del conjunto de datos a su entrada.En el panel Propiedades, inicie el selector de columnas. Luego use el selector de columnas para excluir las siguientes columnas:
•  workclass  

•  education 

•  occupation 

•  capital-gain 

•  capital-loss 

•  native-country 

* Agregue un módulo  Normalize Data al experimento y conecte la salida del módulo Seleccionar columnas en el conjunto de datos a su entrada. Establezca las propiedades del módulo Normalizar datos de la siguiente manera:

•  Transformation method: MinMax 

•  Use 0 for constant columns: Unselected 

•  Columns to transform: All numeric columns 

**Agregue una excepción para que la columna income no sea afectada por este modulo.**
¿Dudas del por que esto?, pregúntenme 
* Agregue un módulo Edit Metadata al experimento y conecte la salida del conjunto de datos del módulo Normalizar datos a su entrada. Establezca las propiedades del módulo Editar metadatos de la siguiente manera:

•  Column: All string columns 

•  Data type: Unchanged 

•  Categorical: Make categorical 

•  Fields: Unchanged 

•  New column names:  Dejar en blanco

***
 Cuando el experimento haya terminado de ejecutarse, visualice el resultado del módulo Editar metadatos y verifique que:

• Las columnas que especificó se han eliminado.

• Todas las columnas numéricas ahora contienen un valor escalado entre 0 y 1.

• Todas las columnas de cadenas ahora tienen un Tipo de característica de característica categórica.


## Paso 2: entrena al modelo
 
*  Agregue un módulo  Train Clustering Model al experimento. En el panel Propiedades   use el selector de columnas para seleccionar todas las columnas exceptuando la de income, ya que lo que hará el algoritmo es generar unos conjuntos de información según la simetría de los datos y podríamos potenicalmente comparar que esta agrupación es similar a la de income.

*  Agregue un módulo de K-Means Clustering de dos clases al experimento y conecte la salida del módulo a la entrada del modelo sin entrenar (izquierda) del Train Model. 
*  Agregue un módulo de  Assign Data to Cluster. Como entrada de este modulo tendrá la salida de Train Clustering Model (izq.) y Edit Metadata (der).
***  


## Paso 3: validar el modelo
*  Agregue un módulo Evaluate Model al experimento y conéctela a la salida anterior.
* Agregue un modulo de Covert to CSV en donde su entrada es la salida de Assign Data to Cluster
***

El modelo final debe ser semejante a este:

 ![](https://github.com/julian-masdatascience/ML/blob/master/images/3_1_model.jpg?raw=true)

***
## Paso 4: interpreta los resultados

* Cuando finalice el experimento revise los valores generados por el modulo de Evaluate Model. ¿como los vio?
* Seleccine el modulo Covert to CSV y en vez de visualizarlo descarguelo (download). Una vez lo haga verifique la diferencias entre la columna income vs Assignments, la cual define el grupo en el cual clasifico el algoritmo de K-means. 
* A partir de esto genere usted mismo una matriz de confusión identificando los TP, TN, FP, FN 
* Una vez conteste las anteriores preguntas acceda y [Responda aquí.](https://forms.gle/mbd8e46ATjmt76q96)


***
# Bonus Track!!

Mas allá de corroborar que la agrupación es semejante a la inicial , se podrían generar unos segmentos de clientes  modificando la cantidad de agrupaciones (K)  e identificar agrupaciones interesantes para ustedes. 

La K no se define de forma aleatoria o por estimación, se utiliza la técnica del elbow para identificar el mejor K esperado. 
