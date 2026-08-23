# 🌍⚕️ World Health Analytics — TFM Data Analytics

Proyecto de análisis de datos y modelado predictivo con técnicas de machine learning (clustering, regresión y explicabilidad con SHAP) para el análisis global de mortalidad, esperanza de vida y factores socioeconómicos (2000–2019) en 191 países, con el EDA correspondiente, correlaciones, clustering, regresión e interpretabilidad SHAP para generar recomendaciones de políticas de salud pública orientadas a la WHO.

**Fuente de datos:** [Our World in Data](https://ourworldindata.org/) — Universidad de Oxford / Global Change Data Lab

[Informe técnico completo](./Informe%20Técnico/Informe_health_analytics.docx) · [Presentación](./World_health_analytics.pptx) · [Dashboard](./Dashboard/Link%20a%20Dashboard%20-%20KPIs%20y%20recomendaciones.docx)

---

## Objetivo del proyecto

El objetivo principal de este TFM es estudiar cómo distintos indicadores de salud pública y contexto socioeconómico se relacionan con la esperanza de vida y con distintos patrones de mortalidad entre países. Para ello, el proyecto integra información sobre cobertura vacunal, gasto público en salud, PIB, suicidios y causas de muerte, con el fin de identificar relaciones relevantes y construir una segmentación de países que permita interpretar mejor sus diferencias estructurales con el fin de sugerir políticas de salud pública que impacten positivamente en la esperanza de vida.

Además del análisis exploratorio, el proyecto busca generar valor analítico en tres niveles: comprender las correlaciones entre variables clave, agrupar países con características similares mediante clustering, y estimar el peso relativo de cada variable en la esperanza de vida usando modelos de regresión e interpretabilidad con SHAP. Finalmente, se incluye un bloque de recomendaciones orientadas a la lectura de resultados por clúster.

## Estructura del proyecto

```
├── Informe Técnico/
│   └── Informe_health_analytics.docx     # Memoria técnica completa
│
├── Notebooks/
│   ├── 1 EDAs y Correlaciones/
│   │   ├── life_expectancy.csv
│   │   ├── life_expectancy_clean.csv
│   │   ├── Gasto público en salud en relación al PIB/
│   │   ├── Causas de Muerte/
│   │   ├── Cobertura de vacunas/
│   │   └── Tasa de suicidios/
│   ├── 2 Merge y Clustering/
│   ├── 3 Regresión y SHAP/
│   ├── 4 Recomendaciones y KPIs/
│   └── visualizaciones/                  # Figuras exportadas, ordenadas por notebook
│
├── Dashboard/
│
├── World_health_analytics.pptx
├── requirements.txt
└── README.md
```

## Notebooks incluidos

| # | Notebook | Descripción |
|---|----------|-------------|
| 1 | `EDA_gasto_en_salud_PIB.ipynb` | Gasto público en salud, PIB y esperanza de vida |
| 2 | `EDA_causas_muerte.ipynb` | Análisis exploratorio de causas de muerte por país y año |
| 3 | `EDA_Vacunas_PCA.ipynb` | Cobertura vacunal, esperanza de vida y construcción de variables derivadas |
| 4 | `EDA_suicidios.ipynb` | Relación entre tasa de suicidios y esperanza de vida |
| 5 | `Merge_y_Clustering.ipynb` | Integración de datasets y segmentación de países mediante clustering (K-Means) |
| 6 | `Regresión_y_SHAP.ipynb` | Modelo de regresión e interpretabilidad con SHAP |
| 7 | `Recomendaciones_cluster_0.ipynb` | Visualización y recomendaciones para el clúster 0 |

**Datasets compartidos:** `life_expectancy.csv` y `life_expectancy_clean.csv` se encuentran en `1 EDAs y Correlaciones/`, ya que son utilizados de forma transversal por varios de los notebooks anteriores.

## Visualizaciones

Cada notebook tiene su carpeta correspondiente en `Notebooks/visualizaciones/`, con las figuras extraídas de los outputs para poder revisarlas sin reejecutar el análisis.

## Requisitos e instalación

- Python `3.11`
- `pip` actualizado

```bash
python -m venv .venv
```

**Windows:**
```bash
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

**macOS / Linux:**
```bash
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## Cómo ejecutar los notebooks

1. Mantener la estructura completa de carpetas del proyecto.
2. Abrir Jupyter Lab o Jupyter Notebook desde la raíz del repositorio.
3. Ejecutar los notebooks en este orden recomendado:

   1. `Notebooks/1 EDAs y Correlaciones/Gasto público en salud en relación al PIB/EDA_gasto_en_salud_PIB.ipynb`
   2. `Notebooks/1 EDAs y Correlaciones/Causas de Muerte/EDA_causas_muerte.ipynb`
   3. `Notebooks/1 EDAs y Correlaciones/Cobertura de vacunas/EDA_Vacunas_PCA.ipynb`
   4. `Notebooks/1 EDAs y Correlaciones/Tasa de suicidios/EDA_suicidios.ipynb`
   5. `Notebooks/2 Merge y Clustering/Merge_y_Clustering.ipynb`
   6. `Notebooks/3 Regresión y SHAP/Regresión_y_SHAP.ipynb`
   7. `Notebooks/4 Recomendaciones y KPIs/Recomendaciones_cluster_0.ipynb`

## Compatibilidad de rutas

Los notebooks fueron ajustados para evitar rutas absolutas del autor original. Buscan los datasets de forma portable dentro del proyecto, por lo que se pueden descargar y ejecutar localmente, subir a Google Drive, o abrir en Google Colab manteniendo la misma estructura de carpetas.

## Equipo

Proyecto en equipo — TFM del Máster en Data Analytics (Nuclio Digital School)

- Tutor: Víctor Barria

---

*Nota: si el proyecto se comparte por Google Drive, se recomienda comprimir y subir la carpeta completa para no perder la estructura entre notebooks, datasets y visualizaciones.*
