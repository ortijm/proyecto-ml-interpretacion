# Proyecto: Evaluación de modelos de Clasificación

## 📌 Descripción
Modelo de clasificación para predecir ingresos anuales (>50K o <=50K) utilizando el dataset **Adult Income**.  

## 🎯 Objetivos
Aplicar y comparar diferentes técnicas de validación cruzada y métricas de evaluación sobre un modelo predictivo, utilizando datos reales. El estudiante deberá interpretar y justificar los resultados obtenidos en base a las métricas de rendimiento como precisión, recall, F1-Score, matriz de confusión, y curvas ROC y Precision-Recall.

## 🛠️ Tecnologías utilizadas
- Python (Pandas, NumPy, Scikit-Learn, LogisticRegression)
- Jupyter Notebook

## 📂 Código fuente
- Notebooks: [`notebooks/`](notebooks/)

## 📊 Resultados
Todos los métodos arrojan resultados similares (85.08%-85.46%), lo que indica que el modelo es robusto a diferentes enfoques de validación.

El mejor método fue el K-Fold ya que muestra el mejor equilibrio entre exactitud (85.46%) y tiempo de cómputo.

Stratified K-Fold ofrece casi el mismo rendimiento que K-Fold, pero con mejor manejo de clases desbalanceadas.

Leave-One-Out (LOO) es un metodo muy costoso que se utiliza cuando se tienen dataset pequeños de lo contrario su ejecución tomaría horas. Este metodo de cross validation es mucho mas costoso que el resto de las técnicas ya que requiere n modelos para n muestras.

## 🤔 Reflexión personal
La validación cruzada es fundamental porque nos ayuda a saber si nuestro modelo realmente aprende o solo “memoriza” los datos. A lo largo de esta clase aprendimos que no basta con que un modelo tenga buen desempeño en un solo conjunto de prueba. Lo que buscamos es que funcione bien con datos nuevos y desconocidos, es decir, que generalice.

Este tipo de validación nos enseñó a:

Detectar si estamos sobreajustando (overfitting) o subajustando (underfitting).
Comparar estrategias de validación según el tipo de datos (por ejemplo, desbalanceados).
Tomar decisiones con evidencia, no solo con intuición.
Además, al visualizar los resultados (curvas ROC, Precision-Recall, matriz de confusión), entendimos que cada métrica tiene un propósito específico y que el mejor modelo no es siempre el más preciso, sino el más equilibrado y confiable para el problema que queremos resolver.

Resumiendo, validar bien un modelo es igual de importante que entrenarlo. Sin una buena validación, cualquier resultado puede ser engañoso.
