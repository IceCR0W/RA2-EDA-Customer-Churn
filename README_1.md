# Proyecto RA2 · Análisis Exploratorio de Datos (EDA)

**Asignatura:** Sistemas de Aprendizaje Automático · UT4
**Autor:** Hanssel Peña Colina

Análisis exploratorio completo del dataset **Customer Churn Model** (3.333 clientes de una operadora de telefonía). El objetivo es predecir qué clientes se darán de baja (*churn*, 14,5 %): una **clasificación binaria desbalanceada**.

## Contenido del repositorio

| Fichero | Descripción |
|---|---|
| `RA2_Hanssel_Peña_Colina_Z0316814V.ipynb` | Notebook de Colab **ejecutado** con los 11 puntos del enunciado y sus conclusiones |
| `Customer Churn Model.txt` | Dataset original (CSV separado por comas), del Aula Virtual · UT4/Datasets |
| `transcripcion_video.txt` | Transcripción del vídeo explicativo |

**Vídeo:** _(enlace de YouTube)_

## Puntos desarrollados

1. Extracción de datos (CSV)
2. Variables, tipos de datos y tipo de problema
3. Datos missing: MCAR simulado y comparación de media, mediana, mediana condicionada, KNN y moda
4. One-hot encoding, trampa de las variables dummy y alta cardinalidad (codificación por frecuencia)
5. Distribuciones: skewness, kurtosis, test de normalidad y ajuste por AIC
6. Outliers: boxplots (regla de Tukey) y tasa de churn de los clientes atípicos
7. Correlación: Pearson, Spearman, información mutua, VIF y selección de variables
8. Ingeniería de variables (`pd.concat`)
9. Transformaciones log1p y Yeo-Johnson; StandardScaler frente a MinMaxScaler
10. Train/test estratificado, regresión logística y Random Forest, importancia por coeficientes, MDI y permutación
11. SMOTE solo sobre el entrenamiento, comparación con `class_weight` y validación cruzada

## Resultados principales

- Las variables más importantes son la **factura total**, **4 o más llamadas al servicio de atención al cliente** y el **plan internacional**.
- Un **Random Forest con 10 variables** alcanza un PR-AUC ≈ 0.90, un recall ≈ 0.84 y una precisión ≈ 0.99 en validación cruzada.
- SMOTE sube el recall de la regresión logística de 0.39 a 0.82 (desplaza su umbral de decisión), pero no mejora al Random Forest.

## Cómo ejecutarlo

Abrir el notebook en Google Colab, subir `Customer Churn Model.txt` (o poner la URL *raw* de este repositorio en la celda del punto 1) y ejecutar *Entorno de ejecución → Ejecutar todas*.
