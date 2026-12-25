# Análisis de una plataforma de streaming sobre datos sintéticos: indicadores clave (KPI), segmentación de usuarios y sistemas de recomendación

Trabajo Final de Máster del Máster Universitario en Ciencia de Datos (UOC). El trabajo analiza el comportamiento de los usuarios de una plataforma de streaming, define indicadores clave (KPI), segmenta a los usuarios y evalúa un sistema de recomendación.

El dataset es sintético, por lo que los resultados describen la estructura de estos datos y no el comportamiento de una plataforma real.

## Datos
Dataset «Netflix 2025: User Behavior Dataset (210K+ Records)» de Kaggle: https://www.kaggle.com/datasets/sayeeduddin/netflix-2025user-behavior-dataset-210k-records 

Contiene seis tablas: `users`, `movies`, `watch_history`, `recommendation_logs`, `search_logs` y `reviews`. El repositorio no incluye los datos. Para reproducir el análisis, descarga los CSV y colócalos en `data/raw/`. Crea también la carpeta `data/clean/`, donde se guardan los datos limpios y los datasets integrados.

## Estructura

```
├── notebooks/     Análisis completo, un notebook por fase
├── reports/       Informes en CSV y figuras generadas por los notebooks
├── data/          Datos (no incluidos en el repositorio)
│   ├── raw/       CSV originales
│   └── clean/     Datos limpios y datasets integrados (generados por los notebooks 02, 05 y 06)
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
| 05_dataset_integrado | Integración de `watch_history`, `users` y `movies` |
| 06_dataset_usuarios | Dataset de usuarios con variables agregadas |
| 07_matriz_correlacion | Análisis de correlaciones |
| 08_clusterizacion | Segmentación de usuarios (K-means, DBSCAN, jerárquico) |
| 09_recomendador | Sistema de recomendación y evaluación |

Los informes de los notebooks 01 a 06 se guardan en `reports/`. Los resultados de los notebooks 07, 08 y 09 se muestran en el propio notebook.

## Autoría

Elena Arteaga Sánchez. Tutor: Francesc Julbé López. Universitat Oberta de Catalunya, 2027.