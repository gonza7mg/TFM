# DSS Telecom CNMC (Streamlit)

Prototipo de **sistema de soporte a la decisión (DSS)** construido con **Streamlit** y datos abiertos de telecomunicaciones publicados por la **CNMC** (catálogo CKAN).

El repositorio implementa un flujo de trabajo en tres capas:

- **RAW** (`data/raw/`): datos originales descargados desde CNMC.
- **CLEAN** (`data/clean/`): limpieza/normalización mediante ETL.
- **FINAL** (`data/final/`): armonización de columnas y generación de métricas derivadas.

## Qué incluye

- Descarga de datasets RAW desde el CKAN de la CNMC.
- ETL **RAW → CLEAN** con rutinas específicas por dataset (`utils/data_cleaners/`).
- Armonización **CLEAN → FINAL** (`utils/harmonize_columns.py`).
- Evaluación de calidad de datos (dimensiones + **Quality Score**) (`utils/data_quality.py`).
- Dashboard y módulo de IA/escenarios (páginas de Streamlit en `pages/`).

## Recursos CNMC (CKAN)

Los `resource_id` están centralizados en `scripts/download_cnmc.py` (recomendado mantenerlo como “fuente de verdad”).

- Anual (datos generales): `5e2d8f37-2385-4774-82ec-365cd83d65bd`
- Anual (mercados): `7afbf769-655d-4b43-b49f-95c2919ec1fe`
- Mensual: `3632297f-07d8-480c-aca5-c987dcde0ccb`
- Provinciales: `1efe6d64-72a8-4f45-a36c-691054f3e277`
- Trimestrales: `5da45f2f-e596-4940-b682-eab18e85288a`
- Infraestructuras: `baab2a5e-cc52-4704-a799-a28b19223a3b`

> Nota: `app.py` contiene un diccionario de recursos para descarga directa desde la interfaz. Si se actualizan IDs, conviene sincronizar ambos puntos.

## Estructura del repositorio

- `app.py`: descarga de RAW y exploración básica.
- `pages/1_Limpieza_y_Normalizacion.py`: ejecución del ETL **RAW → CLEAN**.
- `pages/2_Calidad_de_Datos.py`: suite de calidad (RAW/CLEAN/FINAL).
- `pages/3_Dashboard_.py`: visualizaciones y KPIs.
- `pages/4_IA_y_escenarios.py`: módulo de IA y escenarios.
- `scripts/`:
  - `download_cnmc.py`: descarga de RAW y generación de CLEAN (alternativa por CLI).
  - `make_clean_from_raw.py`: genera `data/clean/*_clean.csv`.
  - `make_final_from_clean.py`: genera `data/final/*_final.csv` y `data/final/final_report.csv`.
- `utils/`: utilidades (CKAN, limpieza, calidad, armonización, MCDM).
- `data/`: `raw/`, `clean/`, `final/`.
- `logs/`: `logs/clean_report.csv`.

## Ejecución

Se recomienda desde CodeSpaces.

pip install -r requirements.txt
streamlit run app.py
```

## Generación de capas de datos (CLI)

1) Descargar RAW (opcional si ya están en `data/raw/`):

```bash
python scripts/download_cnmc.py
```

2) Generar CLEAN desde RAW:

```bash
python scripts/make_clean_from_raw.py
```

3) Generar FINAL desde CLEAN:

```bash
python scripts/make_final_from_clean.py
```

4) (Opcional) Construir dataset de entrada para el módulo de IA:

```bash
python 3_build_ia_trimestral_model_input.py
```

## Diseño del ETL (CLEAN)

La capa CLEAN se orienta a **estandarizar y hacer comparables** los datos: normaliza formatos, reduce incidencias (p. ej., duplicados) y aplica reglas homogéneas (agrupación “Otros”, consolidación de operadores cuando procede, etc.). El objetivo es obtener un dataset de trabajo consistente para análisis y decisión; no está diseñado como pipeline de preservación exhaustiva de series temporales.

## Calidad de datos

La suite de calidad (`utils/data_quality.run_quality_suite`) calcula incidencias por dimensión:

- completitud, validez, consistencia, unicidad, integridad, exactitud y actualidad.

El **Quality Score** se calcula como la media de `1 - pct_rows` de las pruebas ejecutadas (0–100). La página `Calidad de Datos` permite ejecutar la suite sobre RAW, CLEAN o FINAL y descargar el informe en CSV.

## Despliegue en Streamlit Cloud (opcional)

1) En Streamlit Cloud: desplegar desde GitHub apuntando a `app.py`.
2) (Opcional) Para habilitar subida de CSV al repositorio desde la app, configurar *secrets*:

- `GITHUB_REPO` (formato `owner/repo`)
- `GITHUB_TOKEN`
- `GITHUB_BRANCH` (opcional; por defecto `main`)

## Reproducibilidad

Los datos de CNMC pueden actualizarse/revisarse con posterioridad. Para reproducibilidad se recomienda guardar:

- fecha de extracción,
- CSV RAW utilizados,
- y la versión del repositorio (commit/tag) con la que se generaron CLEAN/FINAL.
