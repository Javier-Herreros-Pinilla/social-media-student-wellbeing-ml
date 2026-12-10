<div align="center">

# 📱 Impacto de las Redes Sociales en el Bienestar y Rendimiento Estudiantil

**Proyecto Completo KDD (Hito 1 · Hito 2 · Entrega Final): Definición, Preproceso, EDA, Modelado y Contrafactuales**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Javier-Herreros-Pinilla/social-media-student-wellbeing-ml/blob/main/03_Entrega_Final/Entrega_Final_Proyecto_KDD_Completo.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

*Asignatura: Minería de Datos · Grado en Ingeniería Informática (UCLM)*  
*Equipo: Abdelmouiz Kobry · Ernesto Morales · Pablo Florín · Yeni · Javier Herreros*

</div>

---

## 🔗 Enlaces Directos de la Entrega Final

- **Repositorio GitHub:** https://github.com/Javier-Herreros-Pinilla/social-media-student-wellbeing-ml
- **Ejecutar en Google Colab (1 clic):** https://colab.research.google.com/github/Javier-Herreros-Pinilla/social-media-student-wellbeing-ml/blob/main/03_Entrega_Final/Entrega_Final_Proyecto_KDD_Completo.ipynb
- **Dataset Base (Kaggle):** https://www.kaggle.com/datasets/harishyadav0506/impact-of-social-media-on-life *(ver `Enlace Base de datos.txt`)*
- **Memoria Final Completa:** [`03_Entrega_Final/Entrega_Final_Memoria_Completa_KDD.pdf`](03_Entrega_Final/Entrega_Final_Memoria_Completa_KDD.pdf)
- **Presentación Final:** [`03_Entrega_Final/Presentacion_Final_Mineria_de_Datos.pptx`](03_Entrega_Final/Presentacion_Final_Mineria_de_Datos.pptx)
- **Documentación del Proceso:** [`DOCUMENTACION_PROCESO.md`](DOCUMENTACION_PROCESO.md) · [`TEAM_CHANGELOG.md`](TEAM_CHANGELOG.md)

---

## 📁 Estructura del Proyecto (4 Apartados)

```text
.
├── [APARTADO GENERAL DEL PROYECTO]
│   ├── src/                                  # Auditoría SHA-1, normalización y cruces descriptivos Open Data
│   ├── data/                                 # Tablas de contexto INE/SIIU/ESTUDES (+ origen.csv ignorado en Git)
│   ├── tests/                                # 11 pruebas unitarias (unittest)
│   ├── Enlace Base de datos.txt              # Enlace oficial al dataset en Kaggle
│   ├── DOCUMENTACION_PROCESO.md              # Documentación completa de decisiones, evolución y limpieza
│   ├── TEAM_CHANGELOG.md                     # Registro de cambios y reparto de tareas
│   ├── Organizacion_y_Reparto_Carga_5_Personas_Hito2.docx
│   ├── Organization_and_Workload_Distribution_5_Members_Milestone2.docx
│   ├── requirements.txt                      # Dependencias del proyecto
│   └── README.md                             # Guía principal del repositorio
│
├── 01_Entrega_1_Definicion_Problema/         # [ENTREGABLE 1 — Cierre 30-10]
│   └── Informe Inicial - Impacto de las Redes Sociales en la Vida Estudiantil.pdf
│
├── 02_Entrega_2_Preproceso_EDA/              # [ENTREGABLE 2 — Cierre 27-11]
│   ├── Entrega_2_Informe_Estado_Practica_KDD.docx
│   ├── Entrega_2_Pipeline_KDD_EDA_Preproceso.ipynb
│   ├── tarjeta_datos_consolidada_H2.csv
│   ├── Figura_1_EDA_H1.png
│   └── Figura_2_PCA_Ranking.png
│
└── 03_Entrega_Final/                         # [ENTREGA FINAL — Cierre 16-12-2026]
    ├── Entrega_Final_Memoria_Completa_KDD.pdf
    ├── Entrega_Final_Proyecto_KDD_Completo.ipynb
    ├── Presentacion_Final_Mineria_de_Datos.pptx
    ├── Figura_3_Resultados_Modelado.png
    └── Figura_4_Clustering_Contrafactuales.png
```

---

## 🎯 Resumen del Estudio y Resultados Verificados (`RANDOM_SEED = 42`)

El proyecto aplica el ciclo **KDD** completo sobre **$N = 4.500$ perfiles estudiantiles** ($d = 16$ atributos originales; 131 filas con nulos reales: 46 en PSS y 85 en GPA; 0 duplicados):

| Fase / Línea | Método / Entregable | Resultados clave verificados |
| :---: | :--- | :--- |
| **M0–M1** | **Ingesta y Contexto Open Data** | Auditoría SHA-1 (`4.500 × 16`), eliminación de `Student_ID`, normalización de categorías y `LEFT JOIN` descriptivos (INE, SIIU, ESTUDES) excluidos de `X`. |
| **M2** | **Calidad y EDA** | Regla `Uso + Sueño <= 24h` al 100% (máx. 19,5 h); IQR + LOF (`88/4.369` atípicos retenidos); `Figura_1_EDA_H1.png`. |
| **M3–M4** | **Ingeniería $H_1$ y Tarjeta de Datos** | 29 predictores (`Weekly_Total_Hours`, `Weekend_Binge_Ratio`, `DSDI`, `CWU`, `PSS_Clinical_Ord` + 14 OHE), split estratificado 70/30, **14 PCs = 85,18% varianza**, `tarjeta_datos_consolidada_H2.csv`. |
| **Línea 1** | **Clasificación `Overall_Impact` (Test 30%)** | **Random Forest:** `F1-Macro = 0,9028` (`Acc = 95,56%`, `F1 Negative = 0,8866`) · **HistGradientBoosting:** `0,8897` · **CART:** `0,8858` · **Gaussian NB:** `0,8351` · **k-NN:** `0,7163`. |
| **Línea 2** | **Regresión GPA y Ablación** | **Ridge:** `Test R² = 0,5414` (`RMSE = 0,2646`) · **Random Forest:** `0,5037 → 0,5097` con $H_1$ · **k-NN:** `0,4077 → 0,4436` con $H_1$. |
| **Línea 3** | **Clustering Fenotípico** | **k-Means (`Silueta = 0,2023`)** y **GMM (`0,2092`)**: **C0 crítico** (`23,19% Negative`, 9,67 h uso, 4,84 h sueño) vs. **C1 equilibrado** (`0,09%`) y **C2 nocturno protegido** (`0,00%` con >7,2 h sueño). |
| **Línea 4** | **Contrafactuales Prescriptivos** | **61,7% de transición exitosa (29/47)** de perfiles *Negative* en Test hacia *Neutral* (`-2,8 h` uso diario y `+0,8 h` sueño de media). |

---

## 🚀 Cómo Ejecutar en Local o Colab

- **Google Colab (1 clic):** usa el botón **Open In Colab** de la cabecera (`03_Entrega_Final/Entrega_Final_Proyecto_KDD_Completo.ipynb`).
- **En local:**
  ```bash
  pip install -r requirements.txt
  python -m unittest discover -s tests -v
  python src/ejecutar_modulo1.py --descargar
  jupyter notebook 03_Entrega_Final/Entrega_Final_Proyecto_KDD_Completo.ipynb
  ```
