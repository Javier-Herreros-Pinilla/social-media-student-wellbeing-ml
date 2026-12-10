# Documentación Completa del Proceso KDD y Evolución del Repositorio

**Proyecto:** Impacto de las Redes Sociales en el Bienestar Psicológico y Rendimiento Estudiantil  
**Asignatura:** Minería de Datos · Grado en Ingeniería Informática (UCLM)  
**Equipo:** Abdelmouiz Kobry · Ernesto Morales · Pablo Florín · Yeni · Javier Herreros  
**Dataset Base:** *Impact of Social Media on Life* (`data/origen.csv`, `4.500 × 16`, verificada bit a bit frente al CSV oficial de Kaggle mediante SHA-256 `893bcfc9165dc2d92caf2511bc10a0753b67df22c2a370a43b513f2417468a3f`) — [Enlace Kaggle](https://www.kaggle.com/datasets/harishyadav0506/impact-of-social-media-on-life) (`Enlace Base de datos.txt`)

---

## 1. Arquitectura General del Repositorio (4 Apartados)

Para garantizar trazabilidad académica entre las distintas entregas del Campus Virtual y evitar duplicidades, el repositorio se ha organizado en **4 apartados diferenciados**:

1. **Apartado General (Raíz del repositorio):**
   - `src/`: módulos Python reutilizables de ingesta, auditoría SHA-1, normalización y cruces descriptivos Open Data (`fuente_auditoria.py`, `seleccion_normalizacion.py`, `integracion_contextual.py`, `ejecutar_modulo1.py`).
   - `data/`: tablas de referencia Open Data españolas (`INE_TICH_2025_contexto.csv`, `SIIU_2024_25_contexto.csv`, `ESTUDES_2025_contexto_edad_sexo.csv`) y copia auditada local `origen.csv` (excluida de Git por `.gitignore`).
   - `tests/`: suite de 11 tests unitarios (`test_fuente.py`, `test_seleccion.py`, `test_integracion.py`, `test_ejecucion.py`) y fixture `muestra_publica_17.csv`.
   - `outputs/`: salidas intermedias generadas automáticamente al ejecutar el pipeline (excluidas de Git).
   - Documentación transversal y coordinación de equipo: `README.md`, `DOCUMENTACION_PROCESO.md`, `TEAM_CHANGELOG.md`, `Enlace Base de datos.txt`, `requirements.txt`, `Organizacion_y_Reparto_Carga_5_Personas_Hito2.docx` y `Organization_and_Workload_Distribution_5_Members_Milestone2.docx` (archivos de reparto de tareas preservados).
2. **`01_Entrega_1_Definicion_Problema/` (Cierre 30-10):**
   - `Informe Inicial - Impacto de las Redes Sociales en la Vida Estudiantil.pdf`: informe ampliado de 6 páginas con análisis estadístico real del CSV (`4.500 × 16`, `~475 KB`, 131 nulos), objetivos medibles `O1–O4`, hipótesis `H1 / H1a–H1c`, diferenciación frente a BI clásico, fuentes Open Data y diccionario técnico corregido.
3. **`02_Entrega_2_Preproceso_EDA/` (Cierre 27-11):**
   - `Entrega_2_Informe_Estado_Practica_KDD.docx`: memoria del Hito 2 con resumen inicial del Hito 1 (Sección 00), secciones 01–04, Figuras 1 y 2 a 300 DPI y matriz de trazabilidad.
   - `Entrega_2_Pipeline_KDD_EDA_Preproceso.ipynb`: notebook modular (Módulos 0–5 preliminares) ejecutable directamente desde su carpeta.
   - `tarjeta_datos_consolidada_H2.csv`, `Figura_1_EDA_H1.png` y `Figura_2_PCA_Ranking.png`.
4. **`03_Entrega_Final/` (Cierre 16-12-2026):**
   - `Entrega_Final_Memoria_Completa_KDD.pdf`: memoria integral final que unifica Hito 1 + Hito 2 + resultados de las 4 líneas finales + conclusiones + enlaces directos (GitHub, Google Colab, Kaggle).
   - `Entrega_Final_Proyecto_KDD_Completo.ipynb`: notebook completo listo para **Google Colab (1 clic)** y ejecución local.
   - `Presentacion_Final_Mineria_de_Datos.pptx`: presentación de 12 diapositivas.
   - `Figura_3_Resultados_Modelado.png` y `Figura_4_Clustering_Contrafactuales.png`.

---

## 2. Cronología y Decisiones Técnicas por Fase

### Fase 1 — Entregable 1: Definición del Problema (Octubre – Revisión final)
- Se definió el problema dual supervisado (`Overall_Impact` y `Academic_Performance_GPA`), las 4 capacidades diferenciales de IA frente a BI clásico y los 4 objetivos específicos (`O1–O4`).
- En la revisión final se corrigieron inconsistencias de la versión inicial (peso real de ~475 KB frente a 79 KB, detección real de 131 registros con nulos frente a "0 nulos", y corrección de la fila 16 del diccionario de datos para `Overall_Impact`).

### Fase 2 — Entregable 2: Selección, Preproceso, EDA y Tarjeta de Datos (Noviembre)
1. **Abdelmouiz Kobry (Módulo 1):** sustituyó un generador sintético inicial por la verificación estricta de la copia pública mediante longitud (`475.478` bytes) y Git Blob SHA-1 (`0fa68d5f03c79c51eb817d67514980d04f0cd6be`) —verificada posteriormente bit a bit mediante SHA-256 frente a la descarga oficial de Kaggle (`893bcfc9165dc2d92caf2511bc10a0753b67df22c2a370a43b513f2417468a3f`)—, eliminó `Student_ID`, normalizó categorías (`Undergraduate→Undergrad`, `Postgraduate→Postgrad`, `X (Twitter)→X`, `Frequently→Often`) e implementó tres `LEFT JOIN` descriptivos (INE 2025, SIIU 2024/25, ESTUDES 2025) excluidos de los predictores `X`.
2. **Ernesto Morales (Módulo 2):** auditó completitud (85 nulos en GPA, 46 en PSS, 0 duplicados), validó la regla física `Uso + Sueño <= 24h` (máximo 19,5 h), ejecutó detección híbrida IQR + LOF (`k=20`, contaminación 2%, marcando 88 de 4.369 registros completos como casos clínicos extremos retenidos) y generó `Figura_1_EDA_H1.png`.
3. **Pablo Florín (Módulo 3):** construyó `Weekly_Total_Hours`, `Weekend_Binge_Ratio`, `DSDI` y `CWU`; retiró `Relative_Usage_Delta` y `GPA_Cohort_Delta` para no mezclar medias agregadas nacionales con predictores individuales; discretizó PSS según umbrales clínicos de Cohen (1983); aplicó One-Hot Encoding (14 columnas) generando **29 predictores**, realizó el split estratificado 70/30 (`3.150 Train / 1.350 Test`) antes de imputar/escalar y conservó `X_train_raw` / `X_test_raw` para evitar fugas en validación cruzada.
4. **Yeni (Módulo 4):** calculó rankings por Random Forest e Información Mutua, ajustó PCA (**14 componentes = 85,18% de varianza**), ejecutó validación cruzada estratificada (`F1-Macro: 0,8893 ± 0,0403`), generó `Figura_2_PCA_Ranking.png` y exportó `tarjeta_datos_consolidada_H2.csv` (`4.500 × 32`).
5. **Javier Herreros (Módulo 5 y Coordinación):** integró las secciones en un informe único, corrigió el fallback de `statsmodels` en EDA, encapsuló la imputación por mediana dentro de `Pipeline` por *fold* en validación cruzada (`X_train_raw`), verificó la tarjeta de datos exportada y unificó el código disperso de carpetas personales en `src/`, `data/` y `tests/`.

### Fase 3 — Entrega Final: Estudio Completo, Colab y Presentación (Diciembre)
- Se completó `Entrega_Final_Proyecto_KDD_Completo.ipynb` con celda de auto-clonado para Google Colab y ejecución íntegra de las **4 líneas de minería de datos**:
  - **Línea 1 (Clasificación `Overall_Impact`):** `Random Forest (150)` obtiene `F1-Macro = 0,9028` y `Accuracy = 95,56%` en Test ciego (`n=1.350`), con `F1 = 0,8866` (`86%` recall) en la clase minoritaria `Negative`.
  - **Línea 2 (Regresión GPA y Ablación):** `Ridge` logra el mejor ajuste global (`Test R² = 0,5414`, `RMSE = 0,2646`), mientras la ingeniería $H_1$ mejora a `k-NN` (`R²: 0,4077 → 0,4436`) y `Random Forest` (`0,5037 → 0,5097`).
  - **Línea 3 (Clustering Fenotípico):** `k-Means` (`Silueta = 0,2023`) y `GMM` (`0,2092`) descubren 4 arquetipos diferenciados, destacando el riesgo concentrado en **C0** (`23,19% Negative`, 9,67 h/d uso, 4,84 h sueño) frente a **C1** (`0,09%`) y el efecto amortiguador del descanso en **C2** (`0,00%` con >7,2 h de sueño).
  - **Línea 4 (Contrafactuales Prescriptivos):** **29 de 47** perfiles `Negative` en Test (**61,7%**) revierten a `Neutral` reduciendo de media `-2,8 h` de uso diario y ganando `+0,8 h` de sueño.

---

## 3. Auditoría de Limpieza y Eliminación de Duplicados

Durante la reorganización del repositorio se eliminaron archivos redundantes u obsoletos manteniendo exclusivamente la versión de mayor calidad y completitud para cada entregable:

| Archivo eliminado | Motivo de eliminación / Archivo conservado en su lugar |
| :--- | :--- |
| `modulo1_abdelmouiz_kobry/*` | Unificado en `src/`, `data/` y `tests/`; la Sección 1 se integró en el informe del Hito 2. |
| `modul4-yeni/*` | Duplicado temporal del notebook y Word del Hito 2; integrado en `02_Entrega_2_Preproceso_EDA/`. |
| `Informe Inicial - ... .docx` | Versión preliminar más corta e incompleta (sin tabla estadística ni O1–O4 completos). Se conserva el PDF ampliado de 6 páginas en `01_Entrega_1_Definicion_Problema/`. |
| `Entrega_2_Informe_Estado_Practica_KDD.pdf` | Exportación antigua del 25-11 que carecía del resumen inicial del Hito 1 (Sección 00) y tenía fecha sin alinear. Se conserva el `.docx` actualizado en `02_Entrega_2_Preproceso_EDA/`. |
| `Entrega_Final_Memoria_Completa_KDD.docx` | Borrador corto (1.085 palabras) sustituido por `03_Entrega_Final/Entrega_Final_Memoria_Completa_KDD.pdf`, más completo y maquetado con todas las secciones de Hito 1, Hito 2 y Entrega Final. |

---

## 4. Verificación y Reproducibilidad

- **Tests unitarios (`python -m unittest discover -s tests -v`):** 11/11 pruebas superadas tras la reorganización.
- **Ejecución de notebooks:** ambos notebooks (`02_Entrega_2_Preproceso_EDA/Entrega_2_Pipeline_KDD_EDA_Preproceso.ipynb` y `03_Entrega_Final/Entrega_Final_Proyecto_KDD_Completo.ipynb`) se ejecutaron íntegramente desde sus respectivas carpetas sin errores.
- **Integridad documental:** todos los archivos `.docx`, `.pdf` y `.pptx` se han verificado estructuralmente y visualmente.
