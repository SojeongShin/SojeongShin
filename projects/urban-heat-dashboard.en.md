# Satellite-based Urban Heat Dashboard

<sub>**English** · [한국어](urban-heat-dashboard.md)</sub>

A web map that compares how vegetation, water, and built-up areas affect land surface temperature. I built one pipeline from satellite image collection through storage, analysis, and visualization.

| | |
|---|---|
| **Period · Affiliation** | 2025.06 – 2025.08 · Freelance for EnergyLife |
| **Role** | Data pipeline, map dashboard, operations documentation |
| **Stack** | Python, Google Earth Engine, Google Cloud Storage, Folium, Landsat 8/9 |

## Pipeline

1. Pull Landsat 8/9 imagery in Google Earth Engine and remove clouds.
2. Classify land cover from satellite bands with vegetation (NDVI), water (MNDWI), and built-up (NDBI) indices.
3. Store the results in Google Cloud Storage.
4. Compare land surface temperature and land cover on a Folium map by toggling layers.

The study area grew from 4 km² to 40 km² and then 70 km².

## Screens

| Land surface temperature | Land cover |
|---|---|
| ![Land surface temperature heatmap](../images/heat_lst.jpg) | ![Land cover map split into water, vegetation, and built-up areas](../images/heat_landcover.jpg) |

Within the same area, land surface temperature ranged from 30.7°C to 53.8°C: lower near water and vegetation, higher in dense built-up areas.

This was client work, so the code is not public.
