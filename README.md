# Detección de cardiopatía con ensambles secuenciales (Boosting)

Proyecto de Machine Learning que predice si un paciente padece una **cardiopatía** a partir de datos clínicos, comparando tres modelos de *boosting*: **AdaBoost**, **Gradient Boosting** y **XGBoost**.

Corresponde al *Desafío 2* del Módulo 6 (Modelos avanzados y Redes Neuronales) del programa de Data Science de Desafío Latam.

**Autor:** Jose Ignacio Kuoman Jimenez

## Resultados en una mirada

| Modelo | Accuracy | F1 | AUC |
|---|---|---|---|
| AdaBoost (por defecto) | 0.8067 | 0.8067 | 0.878 |
| Gradient Boosting (por defecto) | 0.8319 | 0.8305 | – |
| Gradient Boosting + GridSearchCV | **0.8361** | **0.8340** | **0.912** |
| XGBoost (por defecto) | 0.8277 | 0.8270 | 0.898 |

Evaluación sobre un conjunto de test del 33 % (238 pacientes).

## Documentación completa

Todo el análisis está explicado paso a paso en la **[Wiki del proyecto](../../wiki)**:

- Descripción del problema y diccionario de variables
- Limpieza y preprocesamiento de datos
- Análisis exploratorio
- Modelos de Boosting
- Búsqueda de hiperparámetros
- Curvas ROC y AUC
- Importancia de variables
- Conclusiones y limitaciones
- Cómo ejecutar el proyecto y glosario

## Estructura

```
├── data/        # 3 archivos del repositorio UCI Heart Disease (Cleveland, Hungarian, Switzerland)
├── notebooks/   # Deteccion_de_cardiopatia.ipynb (análisis completo y comentado)
└── requirements.txt
```

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Deteccion_de_cardiopatia.ipynb
```

## Datos

[UCI Heart Disease Data Set](https://archive.ics.uci.edu/dataset/45/heart+disease): 720 registros de tres clínicas (303 Cleveland, 294 Hungarian, 123 Switzerland). Se usan 13 atributos clínicos más la variable objetivo `num`.
