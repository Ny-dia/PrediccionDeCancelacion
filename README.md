# 📊 README: Predicción de Cancelación de Clientes (Churn Prediction)

## 🔍 Descripción del Proyecto

Este repositorio contiene un análisis y modelo predictivo para identificar clientes en riesgo de cancelación (churn) en una empresa. El proyecto utiliza técnicas de machine learning (Random Forest y Regresión Logística) para predecir si un cliente abandonará el servicio.  Este proyecto forma parte del challenge del programa ONE de Alura, especialización en Data Science.

## 📂Desarrollo

El proceso de desarrollo incluyó los siguientes pasos:

1.  **Carga de Datos:** Se cargaron los datos desde un archivo CSV.
2.  **Preprocesamiento de Datos:** Se eliminaron duplicados y valores nulos. Se seleccionaron las columnas más relevantes basándose en un análisis exploratorio previo.
3.  **Codificación One-Hot:** Se aplicó One Hot Encoding para transformar variables categóricas en un formato numérico adecuado para los modelos de machine learning.
4.  **División de Datos:** Los datos se dividieron en conjuntos de entrenamiento y prueba.
5.  **Modelado:** Se exploraron dos modelos de clasificación:
 *   **Random Forest:** Se utilizó un pipeline con SMOTE para manejar el desbalance de clases y GridSearchCV para optimizar hiperparámetros.
 *   **Regresión Logística:** Se utilizó un pipeline con normalización, SMOTE y se evaluó su rendimiento.

## 📈 **Análisis y Comparación de Modelos**

Se evaluaron ambos modelos utilizando métricas como Accuracy, Precision, Recall y F1-score, así como la matriz de confusión y la curva ROC.
*   **Random Forest:** Mostró un buen equilibrio general en las métricas.
*   **Regresión Logística:** Destacó por su alto Recall en la clase de "churn", lo que la hace más adecuada si el objetivo principal es identificar la mayor cantidad posible de clientes propensos a cancelar, incluso a costa de una menor precisión.

## 📌 Conclusiones

La elección entre el modelo Random Forest y la Regresión Logística dependerá del objetivo de negocio. Si se prioriza la detección de la mayor cantidad de casos de churn para aplicar estrategias de retención (alto Recall), la Regresión Logística es la opción recomendada. Si se busca un balance entre identificar churn y minimizar las intervenciones innecesarias (mayor precisión), Random Forest podría ser más adecuado.

## 📜 Licencia
MIT License © Ny-dia
