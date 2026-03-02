## Telecom X – Predicción de Cancelación de Clientes (Churn)

### Descripción del Proyecto

Este proyecto desarrolla un modelo de Machine Learning para predecir la cancelación de clientes (Churn) en una empresa de telecomunicaciones.

El objetivo es identificar los principales factores que influyen en la cancelación y proponer estrategias de retención basadas en evidencia estadística y modelos predictivos.

### Objetivos

- Analizar el comportamiento de cancelación de clientes.
- Identificar variables relevantes asociadas al churn.
- Comparar diferentes modelos de Machine Learning.
- Evaluar desempeño utilizando métricas estadísticas.
- Extraer insights accionables para la toma de decisiones.

### 📂 Estructura del Proyecto

```text
📁 Telecom_X_Parte_2
│
├── Challenge_part_2.ipynb
├── datos_work.csv
├── telecom_x_churn_tratado.csv
└── README.md
```

### Análisis Exploratorio

#### Distribución de la Variable Objetivo

El dataset presenta un desbalance moderado:

- Clientes activos: ~74%
- Clientes que cancelan: ~26%

Esto implica que la accuracy no es suficiente como única métrica de evaluación.

### Metodología

#### 1.- Limpieza y Preparación

- Eliminación de CustomerID
- Conversión de Churn a variable binaria
- Análisis de correlación
- Prueba estadística Chi-cuadrado para variables categóricas
- División 80/20 con stratify=y

#### 2.- Preprocesamiento

Se utilizó:

- ColumnTransformer
- OneHotEncoder para variables categóricas
- StandardScaler para variables numéricas
- Pipeline para evitar fuga de datos

#### 3.- Modelos Evaluados

- 🔹 DummyClassifier (Baseline)
- 🔹 Regresión Logística Balanceada
- 🔹 Random Forest

### 4.- Evaluación de Modelos

Se utilizaron las siguientes métricas:

- Accuracy
- Precision
- Recall
- F1-score
- Matriz de Confusión

#### 🔹 4.1.- Baseline

Predice siempre la clase mayoritaria.  
Sirve como referencia mínima de desempeño.

#### 🔹 4.2.-Regresión Logística Balanceada

Mejoró significativamente el recall de la clase churn.  
Permite interpretación directa de coeficientes.

#### 🔹 4.3.-Random Forest

Captura relaciones no lineales.  
Ofrece análisis de importancia de variables.

### 5.- Variables Más Influyentes

Según Random Forest:

- Antigüedad del cliente (Tenure)
- Tipo de contrato
- Cargos mensuales
- Servicios adicionales (TechSupport, OnlineSecurity)
- Método de pago

### 6.- Insights Estratégicos

- Clientes con baja antigüedad tienen mayor riesgo.
- Contratos mes a mes presentan mayor tasa de cancelación.
- La ausencia de servicios adicionales aumenta el churn.
- Incentivar contratos anuales reduce probabilidad de abandono.

### 7.- Recomendaciones

- Implementar modelo como sistema de alerta temprana.
- Desarrollar campañas para clientes con baja antigüedad.
- Ofrecer paquetes combinados de servicios.
- Incentivar migración a contratos largos.

### 8.- Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- Seaborn
- Matplotlib

### 9.- Conclusión

El modelo desarrollado permite predecir la cancelación con mayor precisión que un modelo base y ofrece información valiosa para la toma de decisiones estratégicas.

El enfoque combina análisis estadístico con Machine Learning, proporcionando una solución robusta y escalable.

### 10.- Autor

Michael Figueroa  
Proyecto desarrollado como parte del desafío Telecom X – Parte 2.