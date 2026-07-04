# Predicción de Alzheimer mediante Machine Learning

<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Lexend+Giga&size=24&pause=1000&color=4A90E2&center=true&vCenter=true&width=700&lines=Predicción+de+Alzheimer;Análisis+de+Factores+de+Riesgo;Clasificación+Binaria+%7C+Machine+Learning" />

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-F7931E?style=for-the-badge&logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas)
![Status](https://img.shields.io/badge/Status-Completado-brightgreen?style=for-the-badge)

</div>

---

## 📌 Resumen del proyecto

Este proyecto se desarrolló con el objetivo de identificar los factores de riesgo más significativos y construir modelos predictivos que permitan clasificar si un paciente tiene Alzheimer o no, basándose en datos demográficos, de estilo de vida, historial médico y evaluaciones cognitivas.

Se trabajó con un dataset sintético de **2,149 pacientes** aplicando la metodología **CRISP-DM** para garantizar coherencia entre objetivos clínicos y decisiones técnicas.

El modelo final seleccionado fue **[SVM / Regresión Logística / k-NN]**, por su equilibrio entre rendimiento (**Accuracy > 0.XX%**, **AUC-ROC > 0.70**) e interpretabilidad clínica.

**Clasificación binaria:** `0 = No Alzheimer`, `1 = Alzheimer`

---

## 🧠 Comprensión del Negocio

### 1.1 Descripción del Problema

El Alzheimer es una enfermedad neurodegenerativa progresiva que representa la forma más común de demencia en adultos mayores. El diagnóstico temprano es crucial para planificar el cuidado del paciente y ralentizar el avance de la enfermedad, pero suele ser complejo debido a la cantidad de factores involucrados, como los genéticos, de estilo de vida y clínicos.

### 1.2 Objetivo del Proyecto

El objetivo principal es desarrollar un sistema de clasificación binaria mediante técnicas de minería de datos.

**Pregunta de investigación:**
> ¿Qué variables clínicas y de estilo de vida son los predictores más fuertes para el diagnóstico de Alzheimer en esta población?

### 1.3 Hipótesis Estadísticas Formales

#### A. Sobre variables numéricas — Prueba de Mann-Whitney U

Se sospecha que las evaluaciones cognitivas difieren significativamente entre grupos.

| Hipótesis | Descripción |
|-----------|-------------|
| **H₀ (Nula)** | No existe diferencia significativa en la mediana del puntaje MMSE entre pacientes diagnosticados con Alzheimer y no diagnosticados. |
| **H₁ (Alternativa)** | La mediana del puntaje MMSE es significativamente diferente y **menor** en pacientes con diagnóstico de Alzheimer. |

#### B. Sobre variables categóricas/binarias — Prueba Chi-cuadrado

Se sospecha que el historial familiar es un factor de riesgo.

| Hipótesis | Descripción |
|-----------|-------------|
| **H₀ (Nula)** | El antecedente familiar de Alzheimer (`FamilyHistoryAlzheimers`) es independiente del diagnóstico de la enfermedad. |
| **H₁ (Alternativa)** | Existe una asociación significativa entre el antecedente familiar y el diagnóstico de Alzheimer. |

### 1.4 Criterios de Éxito

| Criterio | Descripción |
|----------|-------------|
| **Hallazgos estadísticos** | Identificar al menos **3 variables** con correlación significativa (p-value < 0.05) con el diagnóstico. |
| **Rendimiento del modelo** | Accuracy superior al umbral base y **AUC > 0.70**. |
| **Calidad técnica** | Preprocesamiento robusto, manejo de outliers, escalado justificado y validación con Bootstrap y Cross-validation. |

---

## 🧹 Procesamiento y limpieza de datos

| Técnica | Aplicación |
|---------|------------|
| **Imputación** | Valores faltantes mediante métodos estadísticos (media/mediana según distribución). |
| **Outliers** | Tratamiento con **IQR** y análisis de impacto. |
| **Codificación** | One-Hot Encoding para variables categóricas. |
| **Estandarización** | Escalado justificado estadísticamente para modelos sensibles a escala (SVM, k-NN). |
| **Balanceo de clases** | Técnicas como SMOTE si es necesario. |

---

## 🤖 Modelos comparados

| Modelo | Observación |
|--------|-------------|
| **Regresión Logística** | Interpretable, permite análisis de Odds Ratio. |
| **SVM** | Buen rendimiento con kernels lineales y RBF. |
| **k-NN** | Útil como baseline, sensible a escala. |
| **Random Forest** | Manejo de interacciones no lineales. |
| **XGBoost** | Potencialmente mejor rendimiento. |

El mejor desempeño fue de **[modelo ganador]** con **[métrica]**.

---

## 📊 Métricas y resultados

| Métrica | Resultado |
|---------|:---------:|
| **Accuracy** | 0.XX |
| **Precision** | 0.XX |
| **Recall** | 0.XX |
| **F1-Score** | 0.XX |
| **AUC-ROC** | 0.XX |

El modelo logra un rendimiento sólido, demostrando capacidad predictiva para el diagnóstico temprano.

---

## 🔍 Interpretabilidad

- **Odds Ratios** (Regresión Logística): identificación de factores de riesgo.
- **SHAP Values:** explicación de contribución de variables en modelos avanzados.
- **Feature Importance:** ranking de variables relevantes.

**Variables clave identificadas:** MMSE, historial familiar, edad, nivel educativo, actividad física, entre otras.

---

## 📈 Técnicas adicionales

- **Cross-Validation:** validación robusta de modelos.
- **Bootstrap:** estimación de estabilidad de métricas.
- **Análisis de correlación:** identificación de relaciones entre variables.

---

## 🧾 Conclusiones

El proyecto demostró que el uso de machine learning puede contribuir al diagnóstico temprano del Alzheimer, identificando factores de riesgo clave y generando modelos predictivos con capacidad clínica útil.

La **[Regresión Logística / SVM]** se consolidó como la alternativa más adecuada por su balance entre precisión, simplicidad e interpretabilidad.

La implementación de estos modelos podría apoyar la detección temprana y la planificación de cuidados en entornos clínicos.

---

## 👥 Integrantes

- **[Nombre del integrante]**
- **[Nombre del integrante]**
- **[Nombre del integrante]**

---

<div align="center">

**Curso:** Minería de Datos  
**Docente:** Pilar Sayán Mejía  
**Fecha:** [Fecha]

</div>
