# Film Junky Union — Sentiment Analysis

## Descripción del proyecto

Proyecto de Ciencia de Datos orientado al desarrollo de un sistema de clasificación automática de reseñas cinematográficas mediante técnicas de procesamiento del lenguaje natural (NLP) y Machine Learning.

## Objetivo empresarial

Identificar automáticamente reseñas negativas para facilitar la moderación y categorización de contenido en una comunidad de aficionados al cine.

El objetivo técnico consiste en alcanzar una métrica F1 de al menos 0.85.

## Conjunto de datos

- Fuente: IMDb Movie Reviews, proporcionado por TripleTen.
- Reseñas originales: 47,331.
- Títulos únicos: 6,648.
- Reseñas de entrenamiento: 23,755.
- Reseñas de prueba: 23,535.
- Variable objetivo: sentimiento positivo (1) o negativo (0).

## Metodología

1. Análisis exploratorio y evaluación de calidad de datos.
2. Identificación de duplicados y prevención de fugas de información.
3. Normalización de texto y conservación de negaciones.
4. Eliminación selectiva de palabras vacías.
5. Lematización y vectorización mediante TF-IDF.
6. Entrenamiento y evaluación de modelos de clasificación.
7. Extracción experimental de características mediante BERT.
8. Comparación de modelos bajo condiciones equivalentes.
9. Evaluación cualitativa con reseñas propias.

## Resultados

| Modelo | Accuracy | F1 positivo | F1 negativo |
|---|---:|---:|---:|
| DummyClassifier | 0.4985 | 0.6653 | 0.0000 |
| NLTK + TF-IDF + Regresión logística | **0.8863** | **0.8859** | **0.8866** |
| spaCy + TF-IDF + Regresión logística | 0.8829 | 0.8828 | 0.8830 |
| LightGBM | 0.8643 | 0.8638 | 0.8648 |
| BERT + Regresión logística | 0.7800 | 0.7925 | 0.7660 |

BERT se evaluó inicialmente con una muestra reducida de 200 reseñas de entrenamiento y 200 de prueba debido a su costo computacional. El notebook incluye una comparación adicional de todos los modelos utilizando estas mismas muestras.

## Modelo recomendado

El modelo basado en NLTK, TF-IDF y regresión logística obtuvo el mejor rendimiento sobre el conjunto completo de prueba:

- Accuracy: 88.63%.
- F1 negativo: 0.8866.
- ROC AUC: 0.9546.
- Average Precision: 0.9530.

El proyecto superó el objetivo establecido de F1 ≥ 0.85.

## Tecnologías utilizadas

- Python
- Pandas y NumPy
- Matplotlib y Seaborn
- NLTK y spaCy
- Scikit-learn
- LightGBM
- PyTorch
- Transformers y BERT
- Jupyter Notebook

## Instalación y ejecución

1. Clonar el repositorio.
2. Crear un entorno virtual con Python.
3. Instalar las dependencias con `python -m pip install -r requirements.txt`.
4. Descargar el modelo de spaCy con `python -m spacy download en_core_web_sm`.
5. Descargar el conjunto de datos y guardarlo como `imdb_reviews.tsv` en la carpeta principal.
6. Abrir `film_junky_union_sentiment_analysis.ipynb` en Jupyter Notebook o Visual Studio Code.
7. Ejecutar las celdas en orden.

El proyecto fue ejecutado localmente con Python 3.14.7. La primera ejecución de BERT requiere conexión a Internet para descargar el modelo preentrenado.

**Dataset:** https://practicum-content.s3.us-west-1.amazonaws.com/datasets/imdb_reviews.tsv

## Limitaciones

- El conjunto de datos no incluye puntuaciones intermedias de 5 y 6.
- Los modelos pueden presentar dificultades para interpretar sarcasmo y sentimientos mixtos.
- BERT requiere recursos computacionales adicionales para trabajar con el conjunto completo.
- Se recomienda una validación independiente antes de una implementación comercial.

## Autor

**Antonio Misael Ramos**

Proyecto académico de Ciencia de Datos desarrollado como parte del programa de formación de TripleTen y posteriormente mejorado para su incorporación al portafolio profesional.