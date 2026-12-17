# cpv2024-vivienda-clustering

Segmentación de viviendas de El Salvador a partir del **Censo de Población y Vivienda 2024**, combinando reducción de dimensionalidad (PCA, t-SNE, UMAP) y clustering (KMeans, GMM, HDBSCAN, Agglomerative). El objetivo es identificar patrones latentes en las características habitacionales para apoyar el análisis institucional y la focalización de programas de vivienda.

Proyecto del curso de Machine Learning, Maestría en Ciencia de Datos e Inteligencia de Negocios (UDB).

## Resultados principales

| Método | Resultado |
|---|---|
| **KMeans (k=7)** | Método más equilibrado: Silhouette ≈ 0.63 y grupos manejables (de 1,700 a 14,000 viviendas). **Modelo recomendado.** |
| GMM (k=10) | Estructura más compleja; la ganancia en separación no justifica la complejidad para decisiones operativas. |
| HDBSCAN | Más de 100 micro-clusters y ruido: los datos de vivienda son muy heterogéneos, y el método sobre-segmenta. |

- `pca_1` está fuertemente correlacionada con el grado de urbanización.
- Los clusters 0 y 4 agrupan cerca del 35 % de la muestra: la vivienda "típica".
- Los clusters 1 y 6 (los minoritarios) concentran viviendas atípicas y son candidatos prioritarios para programas de mejora de vivienda.
- El **muestreo ponderado** del notebook 02 es clave: sin él, el modelo ignora las zonas rurales.

## Estructura del repositorio

```
data/       Diccionario de variables del CPV 2024 (los datos censales no se incluyen)
notebook/   Análisis principal
  01_exploracion_y_preprocesamiento_de_datos.ipynb
  02_reduccion_de_dimensionalidad.ipynb   PCA, t-SNE, UMAP y muestreo ponderado
  03_clustering_final.ipynb               KMeans, GMM, HDBSCAN
  04_interpretacion_conclusiones.ipynb    métricas, perfilado y recomendaciones
notebook2/  Segundo análisis (exploración y reducción de dimensionalidad alternativas)
docs/       Informe del proyecto
```

## Cómo reproducirlo

1. Descarga los datos censales del [GeoPortal del Banco Central de Reserva](https://geoportal.bcr.gob.sv/pages/teg-descarga-de-base-de-datos-censal-csv). Son públicos, pero hay que llenar un registro. Por tamaño (1.6 GB) no se incluyen aquí.
2. Clona el repositorio:
   ```bash
   git clone https://github.com/xcero/cpv2024-vivienda-clustering.git
   cd cpv2024-vivienda-clustering
   ```
3. Coloca `Datos.csv` en `data/` y ejecuta los notebooks de `notebook/` en orden (01 → 04). El notebook 01 genera `dataset_limpio.csv`, y el 03 genera `df_50k_clusters.csv`, que usa el 04.

## Siguientes pasos

- Proyectar `cluster_kmeans` en un mapa por departamento y municipio (`cod_depto`, `cod_munic`) para ver si las carencias se concentran espacialmente.
- Validación de campo: verificar 10 casos aleatorios por cluster contra la ficha técnica.

## Autores

- [@xrugamas](https://github.com/xrugamas): datos, notebooks y organización del repositorio
- [@Thrustrick](https://github.com/Thrustrick): documentación y comentarios de los notebooks
