# DWH y Machine Learning 

![](https://i.pinimg.com/originals/49/57/81/49578197cd70ae883c21b5f2090fc160.gif)

El objetivo de este taller es poner en practica las herramientas principales de machine learning y aplicando lo que se trabajo en el Modulo de DWH. 
Para ello, crearemos una campaña de marketing dirigida a una tienda de bicicletas, mediante la predicción de la probabilidad que existe de que un cliente compre una bicicleta. 
***
¿Que tipo de algoritmo es? ¿cual podremos utilizar si ya conocemos el objetivo que vamos a realizar?
Tómense un momento para analizar este paso. 
***


# Paso 1: recopilar y preparar los datos

## Conexión a la base de datos

Los datos están en la vista **dbo.clientes_objetivo** en la base de datos DWH que se encuentra ubicada en masds.database.windows.net. Tomese su tiempo y revisa la información interesante que se tiene en esa vista.  
Para leer estos datos:
* Cree un nuevo experimento y defina un nombre como Taller final- Marketing digital 
* Arrastre el módulo Importar datos de Entrada y salida de datos desde el panel de módulos hasta el lienzo.
* Especifique los detalles del grupo de SQL en el panel Propiedades.
* Especifique la consulta de la base de datos **select * from [dbo].[clientes_objetivo]**
* Para ejecutar el experimento, haga clic en Ejecutar en el lienzo de experimentos.
* Cuando el experimento haya terminado de ejecutarse correctamente, haga clic en el puerto de salida en la parte inferior del módulo del lector y seleccione Visualizar para ver los datos importados.

## Limpiar los datos
Para limpiar los datos, se quitarán algunas columnas que no son relevantes para el modelo. Para ello, siga estos pasos:
* Arrastre el módulo Seleccionar columnas en el conjunto de datos bajo la opción Transformación de datos < Manipulación en el lienzo. Conecte este módulo al módulo Importar datos.
* Haga clic en Iniciar selector de columnas en el panel Propiedades para especificar las columnas que desea quitar.
Excluya dos columnas: CustomerAlternateKey y GeographyKey.

Paso 2: entrena al modelo

## Datos de entrenamiento y pruebas 
Dividiremos los datos en 80-20: 80 % para entrenar un modelo de aprendizaje automático y un 20 % para probar el modelo.
Usaremos los algoritmos de "dos clases" para este problema de clasificación binaria.
* Arrastre el módulo Dividir al lienzo. En el panel de propiedades, escriba 0,8 en la fracción de filas del primer conjunto de datos de salida.
* Arrastre el módulo Two-Class Boosted Decision al lienzo.
* Arrastre el módulo Modelo de entrenamiento al lienzo y especifique las entradas conectándolo a Two-Class Boosted Decision y Dividir (datos para entrenar el algoritmo).
* Conectar el módulo Entrenar modelo
*Haga clic en Iniciar el selector de columnas en el panel Propiedades. Seleccione la columna BikeBuyer como columna de clasificación.
 
# Paso 3: validar el modelo
Ahora, probaremos cómo funciona el modelo con datos de prueba. Compararemos el algoritmo que elijamos con otro algoritmo para comprobar cuál funciona mejor.
* Arrastre el módulo Score Model y conéctelo a los módulos Modelo de entrenamiento y Datos divididos.

***
¿como nos fue? , ¿podemos compararlo con otro algoritmo? , hagamoslo...
***

* Arrastre Two Class Bayes Point . 
* Copie y pegue los módulos Entrenar modelo y Puntuar modelo en el lienzo.
Ejecute el experimento.
Ejecución del experimento

# Paso 4: interpreta los resultados
* Arrastre el módulo Evaluate model  ara comparar los dos algoritmos.
* Las métricas proporcionadas son la curva ROC, el diagrama de retirada-precisión y la curva de elevación. 
* Revise la matriz de confunsión , ¿cual modelo es mejor?
Verá dos columnas más agregadas al conjunto de datos de prueba. }
* Probabilidades puntuadas: la probabilidad de que un cliente sea comprador de bicicletas. 
* Etiquetas puntuadas: la clasificación realizada por el modelo – comprador de bicicletas (1) o no (0).  
* Comparación de la columna BikeBuyer (real) con las etiquetas puntuadas (predicción), puede ver cómo ha funcionado el modelo.  
