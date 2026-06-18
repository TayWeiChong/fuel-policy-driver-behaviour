# Fuel Policy & Driver Behaviour — Spatial Data

Geospatial layers built in QGIS for a study evaluating how a fuel (petrol) policy affected taxi-driver behaviour, using large-scale GPS data combined with weather data. These shapefiles are the spatial backbone of the analysis: they let raw GPS traces be matched to local weather and corrected where signal is lost in tunnels.

This repository contains the **spatial layers only**. The analysis code and underlying movement data are not included.

## Contents

```
shapefiles/
├── weather_grid/        # 54weatherstations — the weather grid
├── tunnel_zones/        # cte_north, cte_south, pie_east, pie_west — correction zones
├── road_network/        # expressway, roadsection — segmented expressway network
└── catchment_example/   # newboundary, wideboundary — one worked catchment (PIE_W_9)
```

### `weather_grid/54weatherstations`
A 500 m × 500 m grid of 7,452 cells covering roughly 54 × 34.5 km. Each cell is assigned to its nearest of 54 weather stations (a Voronoi-style partition), so any GPS point can inherit weather from the closest station rather than a single city-wide average. Projected in EPSG:32648 (UTM Zone 48N); attributes include cell bounds, the nearest-station ID, and distance to that station.

### `tunnel_zones/`
Per-direction polygons tracing the CTE (north/south) and PIE (east/west) expressways, segmented into discrete catchment zones. These flag stretches — particularly tunnels — where GPS signal drops, so affected trips can be repaired instead of discarded. EPSG:4326.

### `road_network/`
- `expressway` — expressway corridors as segmented polygons (IDs like `PIE_W_1` …).
- `roadsection` — finer road-section polygons used to tie GPS points to specific stretches.

EPSG:4326.

### `catchment_example/`
A single worked example for segment **PIE_W_9** on the PIE: a tight (`newboundary`) and wider (`wideboundary`) version of the catchment polygon drawn around one road section. Useful for illustrating the tunnel-correction method on its own. EPSG:4326.

## Coordinate reference systems

| Layer | CRS |
|---|---|
| `54weatherstations` | EPSG:32648 (UTM Zone 48N) |
| all other layers | EPSG:4326 (WGS 84) |

Reproject as needed before overlaying layers from different CRSs.

## Usage

Open any `.shp` in QGIS, ArcGIS, or with GeoPandas:

```python
import geopandas as gpd
grid = gpd.read_file("shapefiles/weather_grid/54weatherstations.shp")
zones = gpd.read_file("shapefiles/tunnel_zones/pie_west.shp")
```

A shapefile is a multi-file format — keep each layer's `.shp`, `.shx`, `.dbf`, `.prj`, and `.cpg` together.

## Notes

- `wideboundary` and `expressway` were re-saved to restore missing companion files (index/projection) so each layer is a complete, valid shapefile set. Geometry is unchanged.
- Shared as a portfolio reference for the geospatial work it represents.

## License

© 2026 Tay Wei Chong. All rights reserved.

These layers are made publicly viewable as a portfolio reference. They are **not** licensed for reuse, redistribution, or modification. See [LICENSE](LICENSE).
