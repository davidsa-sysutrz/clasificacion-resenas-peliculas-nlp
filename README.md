# Clasificación de reseñas de películas (NLP) — Film Junky Union

Modelo de procesamiento de lenguaje natural que detecta automáticamente las reseñas negativas de películas, para la comunidad Film Junky Union. Proyecto del bootcamp de Data Science de TripleTen.

## Resultados principales (conjunto de prueba)

| Modelo | F1 | ROC AUC |
|---|---|---|
| Dummy (aleatorio) | 0.50 | 0.50 |
| **TF-IDF + Regresión Logística** | **0.87** | **0.94** |
| spaCy (lematización) + TF-IDF + Regresión Logística | 0.86 | 0.94 |
| spaCy + TF-IDF + LightGBM | 0.86 | 0.94 |

Los tres modelos superan la meta de F1 ≥ 0.85, y el más sencillo fue el mejor.

## Datos

47,331 reseñas de IMDB etiquetadas como positivas o negativas, prácticamente balanceadas (23,715 negativas y 23,616 positivas) y ya divididas en entrenamiento y prueba. Los datos los proporcionó TripleTen y no se incluyen en el repositorio.

## Metodología

1. **Normalización del texto:** minúsculas y eliminación de etiquetas HTML, signos de puntuación y dígitos.
2. **Análisis exploratorio:** películas y reseñas por año, distribución de calificaciones y polaridad en entrenamiento y prueba.
3. **Vectorización:** TF-IDF, con y sin lematización de spaCy, sin stopwords.
4. **Modelos:** línea base aleatoria, Regresión Logística y LightGBM, evaluados con F1, ROC AUC y APS.

## Hallazgos

- Los tres modelos muestran sobreajuste (F1 de 0.95–0.99 en entrenamiento frente a 0.86–0.87 en prueba); se podría reducir con más regularización o limitando el vocabulario.
- La palabra 'not' está entre las stopwords de TF-IDF, así que se pierde la negación en frases como *I didn't expect the reboot to be so good!*

## Tecnologías

Python · scikit-learn · NLTK · spaCy · LightGBM · pandas · Jupyter

## Contenido

- `notebook_proyecto15.ipynb`: preprocesamiento del texto, análisis exploratorio, modelos y conclusiones.

**Autor:** David Sandoval Ulloa · [LinkedIn](https://www.linkedin.com/in/david-sandoval-u) · [Portafolio](https://app.notion.com/p/Portafolio-de-Ciencia-de-Datos-David-Sandoval-eb27fd1af3d04d18b05450c5eda5c534)
