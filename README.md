# Predicción de Vertidos Renovables (*Curtailment*) y Simulación BESS en España

Proyecto de Ciencia de Datos y *Machine Learning* orientado a la **predicción horaria en horizonte D-1 (24 horas)** de las restricciones técnicas a bajar en el sistema eléctrico peninsular español (`ESIOS 682`) y a la evaluación de su impacto técnico, económico y ambiental mediante la **simulación de despacho de almacenamiento en baterías (BESS)**.

> **Nota sobre el enfoque del proyecto:** Este repositorio tiene un enfoque estrictamente **técnico y académico**. Los modelos, análisis SHAP y simulaciones económicas constituyen un ejercicio de investigación reproducible sobre datos públicos oficiales (REE/ESIOS y AEMET), sin vinculación comercial.

---

## Resumen Ejecutivo

Con el crecimiento de la capacidad renovable instalada en España, los episodios de congestión de red y redespacho técnico a bajar (*curtailment*) representan un reto crítico para la operación del sistema eléctrico. Este proyecto construye un *pipeline* reproducible *end-to-end* sobre **33.600 horas consecutivas** (del `2023-01-01` al `2026-10-31` UTC) combinando datos del operador del sistema (**REE / ESIOS**) y observaciones meteorológicas de **5 nodos estratégicos de AEMET**:

* **Dualidad predictiva D-1 sin fuga de datos (*no data leakage*):**
  * **Regresión (NB 05):** Predicción continua del volumen de redespacho técnico a bajar (MWh). El modelo lineal regularizado **Ridge** alcanza un $R^2 = 0{,}5591$ (`RMSE = 166,54 MWh`, `MAE = 108,37 MWh`) en el conjunto de *test* (`jul 2025 – oct 2026`), superando a los modelos de *ensembles* y *baselines*.
  * **Clasificación (NB 06):** Detección binaria de episodios de congestión crítica ($\ge \text{P75}$ de `train`, `438,90 MWh`). El clasificador **Random Forest** seleccionado en validación alcanza un `F1 = 0,7326` y `ROC-AUC = 0,9039` en *test*.
* **Explicabilidad e impacto BESS (NB 07):**
  * El análisis con **SHAP (*TreeExplainer*)** identifica como impulsores principales la inercia reciente de restricciones (`restricciones_lag_24h`, `restricciones_roll_mean_168h`), la demanda residual (`demanda_residual_lag_168h`) y la intensidad eólica en los corredores de evacuación.
  * La simulación sobre una batería **BESS de 50 MWh / 25 MW** (eficiencia *round-trip* del 85 %) demuestra que el despacho guiado por **Clasificación** rescata `1.651,4 MWh/año` de energía de congestión (`157.064 €/año` estimados y `1.273,3 tCO₂/año` evitadas) reduciendo drásticamente los falsos positivos y el ciclado innecesario (`68,8 ciclos/año` frente a `336,5 ciclos/año` en una regla horaria heurística).

---

## Arquitectura del Repositorio

```text
Vertidos_Renovables/
├── data/
│   ├── raw/
│   │   ├── ree_esios/                  # Series horarias brutas de ESIOS (Parquet)
│   │   └── aemet/                      # Series diarias brutas de 5 estaciones AEMET (Parquet)
│   └── processed/
│       ├── ree_horario_utc.parquet     # Series REE limpias en malla horaria UTC
│       ├── aemet_5nodos_utc.parquet    # Nodos AEMET normalizados y expandidos a UTC
│       ├── dataset_maestro.parquet     # Dataset unificado (33.600 filas × 48 cols)
│       └── dataset_features.parquet    # Vista minable sin fugas (33.432 filas × 92 cols)
├── notebooks/
│   ├── 01_ingesta_esios_aemet.ipynb
│   ├── 02_limpieza_sincronizacion_utc.ipynb
│   ├── 03_eda_patrones_energeticos.ipynb
│   ├── 04_feature_engineering_sin_fugas.ipynb
│   ├── 05_modelado_regresion.ipynb
│   ├── 06_modelado_clasificacion.ipynb
│   └── 07_explicabilidad_shap_y_simulador_bess.ipynb
├── outputs/
│   ├── figures/                        # Gráficos EDA, evaluación y SHAP (PNG, 300 DPI)
│   ├── models/                         # Modelos serializados (.joblib), metadatos y preds regresión
│   ├── nb06_validation_metrics.csv
│   ├── nb06_test_metrics.csv
│   ├── nb06_test_predictions.parquet
│   └── nb07_bess_simulation_results.csv
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Pipeline de Notebooks

1. **[`01_ingesta_esios_aemet.ipynb`](notebooks/01_ingesta_esios_aemet.ipynb)** — Descarga automatizada por bloques semestrales desde la API de **ESIOS (REE)** (`1293` demanda real, `1295` solar FV, `682` restricciones a bajar) y la API de **AEMET OpenData** para 5 nodos representativos (Sevilla `5783`, Badajoz `4452`, Zaragoza `9434`, Lugo `1505`, Madrid `3129`), almacenando los resultados en `data/raw/`.
2. **[`02_limpieza_sincronizacion_utc.ipynb`](notebooks/02_limpieza_sincronizacion_utc.ipynb)** — Construcción de una malla horaria continua en UTC (33.600 horas sin duplicados DST), imputación diferenciada (0 MWh en huecos de redespacho, interpolación corta $\le 3\text{h}$ en series continuas), conversión numérica de formatos AEMET y generación de `dataset_maestro.parquet`.
3. **[`03_eda_patrones_energeticos.ipynb`](notebooks/03_eda_patrones_energeticos.ipynb)** — Análisis exploratorio de perfiles horarios y estacionales (*efecto pato*), evolución interanual 2023–2026, regímenes de saturación solar y matriz de correlación de Spearman multinodo.
4. **[`04_feature_engineering_sin_fugas.ipynb`](notebooks/04_feature_engineering_sin_fugas.ipynb)** — Generación de **89 variables predictoras** con estricto respeto causal para horizonte D-1: calendario y festivos nacionales (`holidays`), codificación cíclica (`sin`/`cos`), retardos ($\ge 24\text{h}$, `48h`, `168h`), estadísticas móviles pasadas, índices físicos por *hub* eólico/solar y partición cronológica fija (`train`, `val`, `test`).
5. **[`05_modelado_regresion.ipynb`](notebooks/05_modelado_regresion.ipynb)** — Entrenamiento y comparación frente a *baselines* de **Ridge**, **CART**, **Random Forest**, **XGBoost** y **MLPRegressor** mediante `TimeSeriesSplit`. Serialización del ganador (**Ridge**) y de **XGBoost** para interpretabilidad.
6. **[`06_modelado_clasificacion.ipynb`](notebooks/06_modelado_clasificacion.ipynb)** — Clasificación binaria de episodios críticos ($\ge 438{,}90\text{ MWh}$) evaluando **Dummy**, **Logistic Regression**, **KNN**, **SVM RBF**, **Random Forest**, **XGBoost** y **MLPClassifier**, con optimización de umbral por `F1` exclusivamente sobre validación.
7. **[`07_explicabilidad_shap_y_simulador_bess.ipynb`](notebooks/07_explicabilidad_shap_y_simulador_bess.ipynb)** — Interpretabilidad global y local (*Summary*, *Dependence* y *Waterfall* plots) con `shap.TreeExplainer`, seguida de la simulación técnico-económica y de emisiones evitadas para una batería BESS (50 MWh / 25 MW) en `test`.

---

## Stack Tecnológico

* **Lenguaje y Entorno:** Python 3.10+, Jupyter Notebook, `pathlib`, `python-dotenv`
* **Datos y Series Temporales:** `pandas`, `numpy`, `pyarrow`, `requests`, `holidays`
* **Modelado y Explicabilidad:** `scikit-learn`, `xgboost`, `shap`, `joblib`
* **Visualización:** `matplotlib`, `seaborn`

---

## Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone https://github.com/<usuario>/Vertidos_Renovables.git
cd Vertidos_Renovables
```

### 2. Crear entorno virtual e instalar dependencias

```bash
python -m venv .venv
# En Linux / macOS:
source .venv/bin/activate
# En Windows (PowerShell):
.venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configurar variables de entorno (solo necesario para re-ejecutar el NB 01)

Los archivos procesados y resultados ya se encuentran incluidos en `data/` y `outputs/`, por lo que los notebooks **02 a 07** pueden ejecutarse directamente sin credenciales externas. Para volver a descargar datos desde las APIs en el **NB 01**, crea el archivo `.env` en la raíz del proyecto a partir de la plantilla:

```bash
cp .env.example .env
```

Edita `.env` con tus claves personales:

```env
REE_TOKEN=tu_token_esios
AEMET_API_KEY=tu_api_key_aemet
```

### 4. Ejecutar los notebooks

Todos los notebooks detectan automáticamente la raíz del proyecto mediante `pathlib.Path`, por lo que pueden lanzarse tanto desde la raíz como desde la carpeta `notebooks/`:

```bash
jupyter notebook
```

---

## Equipo de Desarrollo

Proyecto desarrollado de forma colaborativa en un contexto técnico-académico de Ciencia de Datos aplicada al sector energético, abarcando las fases de ingeniería de datos e ingesta de APIs, análisis exploratorio, ingeniería de características temporal sin fugas, modelado predictivo (regresión y clasificación), explicabilidad con SHAP y simulación económica de almacenamiento BESS.
