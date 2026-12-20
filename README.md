# Analítica de plataformas de streaming (TFM)

Trabajo Final de Máster del Máster Universitario en Ciencia de Datos (UOC). El trabajo analiza el comportamiento de los usuarios de una plataforma de streaming, define indicadores clave (KPI), segmenta a los usuarios y evalúa un sistema de recomendación.

El dataset es sintético, por lo que los resultados describen la estructura de estos datos y no el comportamiento de una plataforma real.

## Datos
Dataset «Netflix 2025: User Behavior Dataset (210K+ Records)» de Kaggle: https://www.kaggle.com/datasets/sayeeduddin/netflix-2025user-behavior-dataset-210k-records 

Contiene seis tablas: `users`, `movies`, `watch_history`, `recommendation_logs`, `search_logs` y `reviews`. El repositorio no incluye los datos. Para reproducir el análisis, descarga los CSV y colócalos en `data/raw/`. La carpeta `data/clean/` se genera al ejecutar el notebook 02 a partir de `data/raw/`.

## Estructura

```
├── notebooks/     Análisis completo, un notebook por fase
├── reports/       Informes en CSV y figuras generadas por los notebooks
├── data/          Datos (no incluidos en el repositorio)
│   ├── raw/       CSV originales
│   └── clean/     Datos limpios (generados por el notebook 02)
├── requirements.txt
└── README.md
```

## Ejecución

1. Instala las dependencias: `pip install -r requirements.txt`
2. Coloca los CSV originales en `data/raw/`.
3. Ejecuta los notebooks en orden, desde la carpeta `notebooks/`:

| Notebook | Contenido |
|---|---|
| 01_calidad_inicial | Revisión de calidad de los datos originales |
| 02_limpieza | Limpieza y registro de las modificaciones |
| 03_kpis_ingenieria | Cálculo de los KPI |
| 04_descriptivo | Análisis descriptivo de las variables |
| 05_dataset_integrado | Integración de las seis tablas |
| 06_dataset_usuarios | Dataset de usuarios con variables agregadas |
| 07_matriz_correlacion | Análisis de correlaciones |
| 08_clusterizacion | Segmentación de usuarios (K-means, DBSCAN, jerárquico) |
| 09_recomendador | Sistema de recomendación y evaluación |

Los resultados de cada notebook se guardan en `reports/`.

## Autoría

Elena Arteaga Sánchez. Tutor: Francesc Julbe López. Universitat Oberta de Catalunya, 2026.