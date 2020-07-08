# Y... ¿Sobreviviremos?

# Y... ¿Sobreviviremos?

![](https://s3.amazonaws.com/iteraprocess.com/DISENO/D2/2019/Chile/Itera/6_Junio/Machine%20Learning/ezgif.com-crop.gif)
Es un poco trágico comenzar con esa frase, sin embargo el objetivo que vamos a tener ahora es predecir si alguno de nosotros podría haber sobrevivido en el titanic,  ¿Cómo lo ven? 

Utilizaremos en este momento el poder de Machine Learning para ello, lo que haremos es lo siguiente :

1.	Obtendremos la información de entrenamiento , en la cual estarán los datos de los pasajeros del titanic, características de su viaje, características del pasaje y finalmente si este, sobrevivió o no a este fatídico accidente
2.	Crearemos un experimento en blanco en Machine Learning y cargaremos los datos anteriormente descargado. 
3.	Crearemos un flujo de datos hasta entrenar nuestro modelo de Machine Learning
4.	Publicaremos nuestro nuevo modelo de aprendizaje supervisado y lo probaremos 

### Manos a la obra!

***

# 1 . Datos
Lo primero que haremos es descargar la fuente de datos y entenderla, para ello accedan al siguiente [Enlace](https://raw.githubusercontent.com/julian-masdatascience/ML/master/DS/titanic_train.csv) y descarguenlo, ya sea botón derecho descargar o entrar a la pagina web y descargarlo a través de su navegador. 

Una vez descargado el archivo, procedamos a entenderlo.  Los campos que se tienen son : 
* PassengerId; Id del pasajero en el titanic
* Survived : 1 si sobrevivió, 0 sino lo hizo
* Pclass: El número indica la clase y son 1,2,3
* Name: Nombre del pasajero
* Sex: Genero del pasajero , hombre(male) y mujer (female)
* Age: Edad del pasajero
* SibSp: Número de hermanos / cónyuges a bordo
* Parch: Número de padres / hijos a bordo
* Ticket: Id ticket
* Fare: Precio pagado
* Cabin: Cabina que ocupó
* Embarked: Ciudad en que se embargo

Léanlo, analícenlo, tómense unos minutos para ellos. 
<b> Entre mejor entendamos los datos, mejor generaremos nuestros resultados

# 2. Crear Nuestro experimento
* Accedamos al entorno de ML Studio studio.azureml.net
* Cargar los datos : Seleccione + New , DATASET, From Local File , y seleccionan el archivo descargado
![Dataset](https://github.com/julian-masdatascience/ML/blob/master/images/1_1_upload.gif )
* Cargan el archivo
* Crear Experimento : Seleccione + New, Blank Experiment
[Experimento](https://github.com/julian-masdatascience/ML/blob/master/images/1_2_experiment.gif)
* Cambiar nombre a Experimento : En la parte superior describe Experiment created … , cambiar por el nombre que le desee colocar como ML-Taller_1-SuNombre



# 3. Crear modelo

### Cargar Datos

* Se arrastra el Dataset previamente cagado, desde Saved Datasets,My Datasets

### Seleccionar Columnas 

Seleccionamos las columnas que harán parte de este entrenamiento, las cuales serán PClass, Age, Sex y la que nos indicará si sobrevive o no el pasajero. Se seleccionan estas variables ya que nos permitirá fácilmente interactuar con nuestro primer algoritmo. Para ello:
* Se va a Manipulation, Select Columns in Dataset y se arrastra al modelo. 
* Se conecta este con la fuente de datos
* A la derecha se presiona Launch columna selector
* Seleccionamos las columnas  PClass, Age, Sex y Survived



### Se definen los datos categóricos

Se definen que tipos de datos son categóricos, para que no sean tratados como valores numéricos que pueden ser sumados , promediados, etc. Para ello:
* Se va a Manipulation, Edit Medatada y se arrastra al modelo. 
* Se conecta este con el punto anterior
* A la derecha se presiona Launch columna selector
* Seleccionamos las columnas PClass, Age, Sex 
* A la derecha se selecciona Categorical, Make Categorical

### Se crean datos de Entrenamiento y pruebas del modelo 

Todo modelo de aprendizaje automático necesita entrenarse con un set de datos y dejar una porción aparte para ser usada como pruebas. Para ello:
* Se va a Data transformation, Split Data y se arrastra al modelo. 
* Se conecta este con el punto anterior
* A la derecha se cambia el valor a 0.7, lo que significa que el 70% de los datos serán de entrenamiento y 30% restante para comprobar ese entrenamiento del algoritmo
### Se Entrena el modelo 

Debido a que es una clasificación de información, podemos usar un algoritmo que funciona muy bien el cual es el bosque de decisión. Para ello
* Se va a Initialize Model,Classification, Two-Class Decision Forest y se arrastra al modelo. 
* Se va a Train, Train Model y se arrastra al modelo. 
* Se conecta este con el punto anterior
* La primera salida (izquierda) de Split data se conecta a entrada derecha de train model. Esto significa que con base en ese 70% de los datos aprenderá el modelo
* Se selecciona train model y a la derecha se presiona Launch column selector y escogemos Survived. Esto será el objetivo de clasificación que aprenderá el modelo 

### Se evalúa el modelo 

Se comprueba los resultados que genera el modelo vs los datos de pruebas. Para ello:
* Se va a Machine Learning, Score, Score Model y se arrastra al modelo. 
* Se conecta la entrada izquierda con el punto anterior
* Se conecta la entrada derecha con la salida derecha de Split data, esto es que le estará enviando ese 30% de datos que se reservaron para pruebas
* Se presiona RUN en la parte inferior para ejecutar el modelo

### Observar resultados 

En cada uno de los componentes anteriores se puede observar los resultados obtenidos, desde como se generan el bosque de decisión hasta la probabilidad que tiene cada valor de generar si estará vivo o no el pasajero. Para ello 
* Botón derecho sobre Score Model
* Scored Dataset, Visualize
* Apareceran dos columnas que no teníamos en la fuente de datos, y son el resultados del modelo,  Scored Probabilities si es mayor o igual a  0.5 será 1 (sobrevivio) de lo contrario 0, estos valores de 1 y 0 , es se visualiza en Scored Labels

## Estamos listos! Nuestro Primero modelo de Machine Learning!

 ![Modelo](https://github.com/julian-masdatascience/ML/blob/master/images/1_3_Modelo.jpg)
***


Y ahora nos preguntamos , muy chévere y que hacemos con él?


# 4. Publicar el Modelo

### Configuramos la publicación

Para ello vamos al botón SET UP WEB SERVICE, Predictive Web Service y le presionamios  clic, como verán se comienza a compactar todo nuestro modelo y se genera una nueva pestaña donde ya podremos usar nuestro modelo. 
Nota: Si no se ejecuta, vuelva a presionar RUN para que el modelo se procese nuevamente y posterior a ellos repita los pasos anteriores. 

Presione DEPLOY WEB SERVICE

En este momento ya podrá generar , usando TEST


Sin embargo aparecen muchos valores que no necesitamos , comenzando por el indicador de survived, por ello nos devolvemos atrás en nuestro navegador y  cambiamos el modelo de la siguiente forma , desconectamos la entrada del WebService y la conectamos al Score Model, luego en el paso de Select Columns in Datasets quitamos Survived para que ya no se tenga en cuenta como entrada, sino que la calcule el modelo. 
![WebService - Ajustado](https://github.com/julian-masdatascience/ML/blob/master/images/1_5_WebService.jpg)

Volvemos a presionar Deploy web Service , nos aparece una alerta de que vamos a escribir el servicio web anteriormente publicado, y le damos Yes (si). 

Ahora nuevamente TEST, seleccionen PCLASS 1 , SEX Female, AGE 38 y su resultado es **'Taller 1-Titanica Predictivo [Predictive Exp.]' test returned ["1","female","38","1","1"]**. , siendo los últimos dos valores el resultado de la clasificación, el primero es la marca si sobrevive o no y el segundo es la probabilidad de supevivencia; para el caso descrito sobrevivio. Sin embargo si repetimos exactamente el mismo experimento pero con genero Hombre el resultado no será favorable, solo con una probabilidad del 12.5% , se considera como no sobreviviente . 'Taller 1-Titanica Predictivo [Predictive Exp.]' test returned **["1","male","38","0","0.125"]**


### Bonus track  

Descargue ahora el Excel 2013 or later y  veremos como funciona!!


![](https://annalyzin.files.wordpress.com/2016/08/bagging.gif?w=620)