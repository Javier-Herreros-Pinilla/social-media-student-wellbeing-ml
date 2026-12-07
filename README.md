<div align="center">

# 📱 Impacto de las Redes Sociales en el Bienestar y Rendimiento Estudiantil

**Proyecto Completo KDD (Hito 1 · Hito 2 · Entrega Final): Ingesta Auditada, EDA, Tarjeta de Datos, Modelado y Contrafactuales**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Javier-Herreros-Pinilla/social-media-student-wellbeing-ml/blob/main/Entrega_Final_Proyecto_KDD_Completo.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

*Asignatura: Minería de Datos · Grado en Ingeniería Informática (4.º curso · UCLM)*

</div>

---

## 🔗 Enlaces Directos de la Entrega Final

- **Repositorio GitHub:** https://github.com/Javier-Herreros-Pinilla/social-media-student-wellbeing-ml
- **Ejecutar en Google Colab (1 clic):** https://colab.research.google.com/github/Javier-Herreros-Pinilla/social-media-student-wellbeing-ml/blob/main/Entrega_Final_Proyecto_KDD_Completo.ipynb
- **Dataset Original (Kaggle):** https://www.kaggle.com/datasets/harishyadav0506/impact-of-social-media-on-life
- **Presentación Final:** `Presentacion_Final_Mineria_de_Datos.pptx`
- **Memoria Final Completa:** `Entrega_Final_Memoria_Completa_KDD.docx`

---

## 🎯 Resumen del Estudio (Hito 1 → Entrega Final)

Este proyecto aplica la metodología **KDD** (*Knowledge Discovery in Databases*) sobre **$N = 4.500$ perfiles estudiantiles** ($d = 16$ atributos en 5 bloques: demografía, hábitos digitales, descanso, psicometría y rendimiento) para:
1. **Clasificación (`Overall_Impact`, Línea 1):** Predecir el impacto global (*Beneficial* 81,8%, *Neutral* 14,5%, *Negative* 3,7%) maximizando el **F1-Macro**.
2. **Regresión y Ablación (`Academic_Performance_GPA`, Línea 2):** Estimar el GPA [1,90–4,00] comparando variables base frente a la ingeniería $H_1$.
3. **Clustering Fenotípico (Línea 3):** Descubrir arquetipos latentes de uso y bienestar mediante **k-Means** y **GMM**.
4. **IA Prescriptiva (Línea 4):** Generar recomendaciones contrafactuales accionables sobre uso diario, nocturnidad y sueño.

> **Hipótesis Principal ($H_1$):** El deterioro psicométrico y académico no responde a una relación lineal simple con las horas de pantalla, sino a una interacción mediada por un umbral de consumo intensivo ($>3,5\text{ h/día}$, $H_{1a}$), la cronodisrupción nocturna y deuda de sueño ($H_{1b}$) y la comparación social frecuente ($H_{1c}$).

---

## 🗺️ Resultados Verificados del Pipeline Completo

| Línea / Módulo | Método / Entregable | Resultados clave verificados (`RANDOM_SEED = 42`) |
| :---: | :--- | :--- |
| **M0–M1** | **Ingesta y Contexto Open Data** | Copia pública verificada por SHA-1 ($4.500 \times 16$), 131 filas con nulos (46 PSS, 85 GPA), 0 duplicados, `Student_ID` eliminado y cruces descriptivos INE/SIIU/ESTUDES excluidos de `X`. |
| **M2** | **Calidad y EDA** | Regla $\text{Uso} + \text{Sueño} \le 24\text{h}$ al 100% (máx. 19,5h); detección híbrida IQR + LOF (88/4.369 marcados); `Figura_1_EDA_H1.png`. |
| **M3–M4** | **Ingeniería $H_1$ y Tarjeta de Datos** | 29 predictores (`Weekly_Total_Hours`, `Weekend_Binge_Ratio`, `DSDI`, `CWU`, `PSS_Clinical_Ord` + 14 OHE), split estratificado 70/30, **14 PCs = 85,18% varianza**, `tarjeta_datos_consolidada_H2.csv`. |
| **Línea 1** | **Clasificación Multiclase (Test 30%)** | **Random Forest:** `F1-Macro = 0.9028` (`Acc = 95,56%`, `F1 Negative = 0.8866`) · **HistGradientBoosting:** `0.8897` · **CART:** `0.8858` · **Gaussian NB:** `0.8351` · **k-NN:** `0.7163`. |
| **Línea 2** | **Regresión GPA y Ablación** | **Ridge Linear:** `Test R² = 0.5414` (`RMSE = 0.2646`) · **Random Forest:** `R²` `0.5037 → 0.5097` con $H_1$ · **k-NN:** `R²` `0.4077 → 0.4436` con $H_1$. |
| **Línea 3** | **Clustering Fenotípico** | **k-Means (`Silueta = 0.2023`)** y **GMM (`0.2092`)**: Cluster C0 crítico (9,67h/d, 4,84h sueño, 23,19% *Negative*) vs. C1 equilibrado (3,66h/d, 7,35h sueño, 0,09% *Negative*) y C2 nocturno protegido (>7,2h sueño, 0,00% *Negative*). |
| **Línea 4** | **Contrafactuales Prescriptivos** | **61,7% de transición exitosa (29/47)** de perfiles *Negative* en Test hacia *Neutral* mediante reducción media de `-2,8h` de uso y `+0,8h` de sueño. |

---

## 📁 Estructura Unificada del Repositorio

```text
.
├── src/                                                   # Código modularizado (Módulo 1: auditoría, normalización, contexto)
├── data/                                                  # Referencias Open Data (INE, SIIU, ESTUDES)
├── tests/                                                 # Tests unitarios (11 pruebas unittest)
├── Informe Inicial - Impacto de las Redes Sociales en la Vida Estudiantil.docx / .pdf   # Hito 1 (ampliado)
├── Entrega_2_Informe_Estado_Practica_KDD.docx / .pdf      # Hito 2 (incluye resumen inicial del Hito 1)
├── Entrega_2_Pipeline_KDD_EDA_Preproceso.ipynb            # Notebook Hito 2 (Módulos 0–5 preliminares)
├── Entrega_Final_Proyecto_KDD_Completo.ipynb              # Notebook Final completo (Colab-ready, Líneas 1–4)
├── Entrega_Final_Memoria_Completa_KDD.docx                # Memoria técnica final para Campus Virtual
├── Presentacion_Final_Mineria_de_Datos.pptx               # Presentación final (12 diapositivas)
├── tarjeta_datos_consolidada_H2.csv                       # Vista minable final (4.500 × 32)
├── Figura_1_EDA_H1.png / Figura_2_PCA_Ranking.png         # Figuras EDA y PCA/Ranking (300 DPI)
├── Figura_3_Resultados_Modelado.png                       # Resultados Líneas 1 y 2 (300 DPI)
├── Figura_4_Clustering_Contrafactuales.png                # Resultados Líneas 3 y 4 (300 DPI)
├── TEAM_CHANGELOG.md                                      # Registro de cambios y responsabilidades
├── requirements.txt                                       # Dependencias del proyecto
└── README.md                                              # Documentación principal
```

---

## 🚀 Cómo Ejecutar en Local o Colab

- **En Google Colab (recomendado):** haz clic en el botón **Open in Colab** de la cabecera. El notebook clona automáticamente este repositorio y ejecuta todo el flujo de principio a fin.
- **En local:**
  ```bash
  pip install -r requirements.txt
  python -m unittest discover -s tests -v
  python src/ejecutar_modulo1.py --descargar
  jupyter notebook Entrega_Final_Proyecto_KDD_Completo.ipynb
  ```

---

<div align="center">
<sub>Proyecto académico de Minería de Datos · Entrega Final (Diciembre 2026)</sub>
</div>
