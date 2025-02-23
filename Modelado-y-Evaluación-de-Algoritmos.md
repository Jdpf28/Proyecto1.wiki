## Descripción de los Algoritmos Utilizados
Se implementaron tres algoritmos de aprendizaje supervisado para realizar la clasificación de noticias como verdaderas o falsas:

1. Support Vector Machines (SVM) con TF-IDF:
Utilizado por su capacidad para identificar patrones en textos cortos, maximizando la separación entre clases.

2. XGBoost con LightGBM:
Empleado debido a su eficiencia y alto rendimiento en tareas de clasificación, especialmente con grandes volúmenes de datos.

3. Naive Bayes:
Seleccionado por su simplicidad y buen desempeño en problemas de clasificación de texto, especialmente con el enfoque Bag of Words.

## Técnicas de Vectorización
Para transformar los textos en representaciones numéricas, se emplearon las siguientes técnicas:

TF-IDF (Term Frequency - Inverse Document Frequency): Captura la importancia de las palabras en cada noticia.
Bag of Words (BoW): Representa la frecuencia de cada palabra en el texto.
N-grams (Unigramas, Bigramas y Trigramas): Permite capturar combinaciones de palabras para identificar patrones característicos.

## Proceso de Entrenamiento
Los datos fueron divididos en un conjunto de entrenamiento (70%) y un conjunto de prueba (30%).
Se aplicaron técnicas de vectorización a los textos de los conjuntos de entrenamiento y prueba.
Para optimizar el rendimiento de cada modelo, se utilizó GridSearchCV para ajustar los hiperparámetros.

## Métricas de Evaluación
Los modelos fueron evaluados utilizando las siguientes métricas:

* Precisión (Precision): Porcentaje de predicciones positivas correctas.
* Exhaustividad (Recall): Porcentaje de casos positivos detectados.
* F1-score: Media armónica de precisión y recall, elegida como métrica principal debido a la importancia de equilibrar falsos positivos y falsos negativos.

## Resultados de los Modelos
* XGBoost con LightGBM: Obtuvo el mejor rendimiento, logrando un F1-score más alto debido a su capacidad para separar correctamente las noticias verdaderas de las falsas.
* Naive Bayes: Presentó un buen rendimiento y mayor velocidad de procesamiento, pero con un ligero descenso en el F1-score.
* SVM con TF-IDF: Aunque su rendimiento fue inferior, era el mas prometedor.

## Modelo Seleccionado
Se seleccionó el modelo XGBoost con LightGBM debido a su mayor F1-score y capacidad para identificar correctamente las noticias falsas. Este modelo fue utilizado para realizar las predicciones finales en el archivo de prueba proporcionado.