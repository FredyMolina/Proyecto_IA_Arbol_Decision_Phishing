# Proyecto IA - Detección de Correos Electrónicos de Phishing mediante Árboles de Decisión

## Descripción

Este proyecto desarrolla un modelo de Inteligencia Artificial basado en un Árbol de Decisión para clasificar correos electrónicos como legítimos o phishing. El modelo fue implementado en Python utilizando Scikit-Learn y entrenado con un conjunto de datos público de Kaggle.

## Objetivo

Diseñar, entrenar y evaluar un modelo de aprendizaje supervisado capaz de detectar correos electrónicos de phishing mediante técnicas de procesamiento de lenguaje natural (NLP) y un clasificador basado en árboles de decisión.

## Dataset

- Nombre: Phishing Email Dataset
- Registros: 82.486
- Variables:
  - text_combined
  - label

## Tecnologías utilizadas

- Python 3
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Google Colab

## Metodología

1. Carga del conjunto de datos.
2. Exploración y análisis de datos.
3. Verificación de valores nulos.
4. Vectorización del texto mediante TF-IDF.
5. División del conjunto de datos (80 % entrenamiento y 20 % prueba).
6. Entrenamiento del modelo Decision Tree.
7. Evaluación mediante Accuracy, Precision, Recall, F1-Score y Matriz de Confusión.

## Resultados obtenidos

| Métrica | Valor |
|---------|-------|
| Accuracy | 94.60 % |
| Precision | 95 % |
| Recall | 95 % |
| F1-Score | 95 % |

## Estructura del proyecto

```
Proyecto_IA_Arbol_Decision_Phishing
│
├── Proyecto_IA_Arbol_Decision_Phishing.ipynb
├── proyecto_ia_arbol_decision_phishing.py
└── README.md
```

## Autor

Fredy Molina
Ingeniería de Software
