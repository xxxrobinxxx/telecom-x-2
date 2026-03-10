# 📊 Telecom X — Análisis y Predicción de Evasión de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Notebook-Google%20Colab-orange?logo=googlecolab)
![Status](https://img.shields.io/badge/Status-Completo-brightgreen)
![Alura](https://img.shields.io/badge/Challenge-Alura%20LATAM-blueviolet)

---

## 📌 Descripción del Proyecto

Este proyecto forma parte del **Challenge de Data Science de Alura LATAM** (Partes 1 y 2), y tiene como objetivo analizar el comportamiento de los clientes de **Telecom X** para:

1. **Identificar factores** que influyen en la evasión de clientes (churn)
2. **Construir modelos predictivos** para anticipar qué clientes tienen riesgo de cancelar
3. **Generar recomendaciones estratégicas** de retención basadas en datos

---

## 🗂️ Estructura del Proyecto

El análisis está dividido en **2 partes principales**:

### 📊 PARTE 1 — Análisis Exploratorio de Datos (EDA)

| Sección | Descripción |
|--------|-------------|
| 📌 **Extracción** | Carga del dataset en formato JSON anidado desde el repositorio oficial de Alura |
| 🔧 **Transformación** | Limpieza, corrección de tipos, tratamiento de nulos y creación de nuevas variables |
| 📊 **Carga y Análisis** | Análisis exploratorio con visualizaciones por segmento |
| 📄 **Informe Final** | Hallazgos clave, tablas de churn por variable y conclusiones |

### 🤖 PARTE 2 — Machine Learning Predictivo

| Sección | Descripción |
|--------|-------------|
| 🔧 **Preparación de Datos** | Encoding, normalización, balanceo con SMOTE, train/test split |
| 📊 **Correlación y Variables** | Análisis de correlación, selección de features, análisis dirigido |
| 🤖 **Modelado Predictivo** | Entrenamiento de Regresión Logística y Random Forest, evaluación con métricas |
| 📄 **Interpretación** | Feature importance, análisis de coeficientes, recomendaciones estratégicas |

---

## 📁 Dataset

- **Fuente:** [Repositorio oficial Alura LATAM](https://github.com/alura-cursos/challenge2-data-science-LATAM)
- **Formato:** JSON anidado (`TelecomX_Data.json`)
- **Total de registros:** 7,267 clientes
- **Registros para análisis:** 7,032 (tras limpieza)
- **Clientes sin etiqueta (para predecir):** 224
- **Variable objetivo:** `Churn` (Yes / No)

### Columnas del dataset

| Categoría | Variables |
|----------|-----------|
| **Cliente** | `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure` |
| **Teléfono** | `PhoneService`, `MultipleLines` |
| **Internet** | `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| **Cuenta** | `Contract`, `PaperlessBilling`, `PaymentMethod`, `Monthly`, `Total`, `Daily_Charges` |

---

## 🔧 Tecnologías Utilizadas

- **Lenguaje:** Python 3.10+
- **Entorno:** Google Colab
- **Librerías:**

```python
# Manipulación y análisis
pandas
numpy

# Visualización
matplotlib
seaborn

# Machine Learning
scikit-learn
imbalanced-learn  # Para SMOTE
