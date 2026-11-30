# Pronóstico de Ventas Retail - Series Temporales

Pronóstico de demanda diaria para 1,782 series temporales (54 tiendas × 33 familias de productos) utilizando el dataset de Corporación Favorita (Kaggle).

## Arquitectura y Metodología
* **Ingesta de Alto Rendimiento:** Conversión de 3,000,888 registros CSV a formato columnar **Parquet (Snappy)** con **Polars** en 1.86 s (~315 MB RAM).
* **Ingeniería de Características:** Retardos temporales (`lags 1, 7, 14, 30, 365`), ventanas móviles, términos de **Series de Fourier** ($P = 365.25$), precios del petróleo WTI e indicadores de feriados.
* **Modelamiento y Evaluación:** Entrenamiento de modelo global **LightGBM** sobre $\log(y + 1)$, evaluado con **RMSLE** frente a un modelo *Baseline (Lag 7)* y un benchmark econométrico **SARIMA (1,1,1)(1,1,1,7)**.

## Estructura del Repositorio
* `PresentFinalPD2.ipynb`: Notebook completo con ingesta en Polars, análisis exploratorio, ingeniería de variables, entrenamiento de LightGBM y benchmark econométrico SARIMA.

## Cómo Ejecutar el Proyecto
1. Descargar las credenciales de la API de Kaggle (`kaggle.json`) desde la configuración de tu cuenta en Kaggle.
2. Instalar las dependencias principales:
   ```bash
   pip install polars lightgbm statsmodels scikit-learn matplotlib kagglehub
