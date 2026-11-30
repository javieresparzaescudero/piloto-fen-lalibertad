# Piloto de tesis: TSM, precipitación e impactos de El Niño en La Libertad (2003–2025)

**Curso:** Geocomputación (1GEO20) — PUCP, 2026-II  
**Estudiante:** Javier Esparza (20211181)

[Abrir notebook en Google Colab](https://colab.research.google.com/github/javieresparzaescudero/piloto-fen-lalibertad/blob/main/notebook_analisis_lalibertad.ipynb) | [Carpeta de datos en Google Drive](https://drive.google.com/drive/folders/1zjmtOe0crnI9E6kSsdPGGyxp6k0KNTQR)

## Propósito
Este es un piloto metodológico de mi proyecto de tesis sobre los impactos de El Niño en La Libertad. El flujo cruza variables climáticas (anomalía mensual de TSM en Niño 1+2 y precipitación de ERA5-Land) con la base depurada de emergencias SINPAD (2003–2025), contrastando **El Niño Costero 2017** y el **Ciclón Yaku 2023** antes de integrar los episodios de **1982–83** y **1997–98** desde DesInventar y compendios históricos.

## Contenido del repositorio
* `notebook_analisis_lalibertad.ipynb`: Flujo reproducible en Python (`pandas`, `geopandas`, `folium`, `plotly`, `matplotlib` y `scipy`). Descarga automáticamente los insumos desde Drive sin requerir configuración adicional.
* `productos_presentacion/`: Salidas generadas por el notebook:
  * `mapa_fen_2017_2023.html`: Mapa coroplético distrital en Folium comparando población afectada en 2017 y 2023.
  * `series_clima_impacto.html`: Series mensuales sincronizadas (2003–2025) en Plotly.
  * `relacion_tsm_lluvia_impacto.html`: Cruce interactivo TSM–precipitación–impacto en veranos (ene–abr).
  * `piloto_tsm_lluvia_impacto.png`: Figura estática de síntesis.

## Principales hallazgos del piloto
![Síntesis TSM, precipitación e impacto humano en veranos 2003–2025](productos_presentacion/piloto_tsm_lluvia_impacto.png)

1. **La lluvia actúa como detonante directo:** En los veranos 2003–2025, la precipitación mensual correlaciona significativamente con los indicadores de daño (`tau = 0.273, p = 0.0002` en personas afectadas; `tau = 0.279, p = 0.0003` en red vial).
2. **La TSM Niño 1+2 opera por umbral:** No presenta correlación lineal significativa a escala mensual departamental (`p > 0.05`), pero los impactos críticos (marzo 2017 y marzo 2023) se disparan cuando coinciden **TSM > +1.3 °C y lluvia > 320 mm**.
3. **Siguiente paso para la tesis:** Promediar la lluvia sobre toda La Libertad mezcla costa árida con sierra lluviosa (en el análisis diario previo sobre Trujillo 2017 con `PISCOp_d` y `NOAA OISST`, el acoplamiento alcanzó `r = 0.582, p < 0.001`). En la siguiente etapa se separarán provincias costeras y andinas a escala diaria, sumando 1982–83 y 1997–98.

## Registro de uso de IA
Las secciones de código asistidas por IA están señalizadas directamente. En concreto, utilicé herramientas de IA generativa para:
- Estructurar la lectura directa de la tabla ASCII de anomalías TSM Niño 1+2 desde NOAA CPC y la reducción espacial mensual de ERA5-Land en Google Earth Engine (validado verificando que los máximos coincidieran con marzo de 2017 y marzo de 2023).
- Configurar las capas alternables, el *tooltip* comparativo y la leyenda HTML en Folium, así como las anotaciones en Plotly y Matplotlib (revisado comprobando la correspondencia entre UBIGEOs, nombres distritales y cifras de SINPAD).
