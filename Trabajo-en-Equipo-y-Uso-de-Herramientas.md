## Roles y Responsabilidades
El desarrollo del proyecto se realizó en equipo, asignando los siguientes roles principales:

* **Líder del Proyecto Julian: Coordinación general, planificación de actividades y consolidación de entregables.**
* **Julian: Análisis y preparación de los datos, incluyendo perfilamiento y limpieza del dataset.**
* **Julian, Estiven y Daniel: Implementación y evaluación de los modelos de aprendizaje automático.**
* **Estiven y Daniel: Análisis de resultados, identificación de palabras clave y generación del archivo de predicciones.**


## Tareas Realizadas y Horas Dedicadas
* Entendimiento y preparación de los datos: 10 horas (perfilamiento, limpieza y vectorización).
* Implementación de modelos (SVM, LightGBM, Naive Bayes): 15 horas (entrenamiento, ajuste de hiperparámetros y evaluación).
* Análisis de resultados y palabras clave: 8 horas (matrices de confusión, curvas ROC y TF-IDF).
* Documentación y elaboración de la wiki: 7 horas (Machine Learning Canvas, redacción y estructura del contenido).

## Retos y Soluciones
* Desbalance de clases: Se aplicó SMOTE para aumentar la representación de noticias falsas, mejorando el recall.
* Optimización del rendimiento: El ajuste de hiperparámetros mediante GridSearchCV permitió mejorar el F1-score.
* Manejo de duplicados: La eliminación de registros repetidos garantizó la integridad del dataset.
* Coordinación del equipo: El uso de GitHub facilitó la colaboración y el control de versiones.

## Uso de Herramientas
* Lenguaje de Programación: Python, utilizando bibliotecas como Scikit-learn, NLTK, LightGBM y Pandas.
* Procesamiento de Texto: TF-IDF, Bag of Words, N-grams y SMOTE para el balance de clases.
* Visualización de Resultados: Matplotlib y Seaborn para curvas ROC y matrices de confusión.
* Plataforma de Colaboración: GitHub, para el control de versiones y la documentación en la wiki.

## Uso de ChatGPT
* **Soporte en Redacción y Documentación: Asistencia en la redacción de la wiki, incluyendo el Machine Learning Canvas y la síntesis de resultados.**
* **Optimización de Código: Sugerencias para la implementación de SMOTE, ajuste de hiperparámetros y técnicas de NLP.**
* **Análisis de Resultados: Interpretación de métricas y recomendaciones para mejorar el equilibrio entre precisión y recall.**

## Distribución de Puntos
La distribución de los 100 puntos entre los integrantes se realizó de acuerdo con la dedicación y las tareas ejecutadas, garantizando una asignación equitativa.

* **Julian:** 34 puntos (coordinación, normalizacion de datos, modelo SVM con TF-IDF).
* **Estiven:** 34 puntos (preparación de datos, graficas, modelo XG-Boost).
* **Daniel:** 32 puntos (wiki, analisis de resultados, modelo Naive Bayes).