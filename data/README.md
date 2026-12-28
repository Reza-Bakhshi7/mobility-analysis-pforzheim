# Data

All layers use EPSG:25832. Vector layers are GeoPackages, the raster is a GeoTIFF.

| File | Content | Features | Source |
| --- | --- | --- | --- |
| `pforzheim.gpkg` | City boundary, 97.9 km² | 1 | Official boundary, see note |
| `streets.gpkg` | Street and path network | 5,633 | OpenStreetMap |
| `citycenter.gpkg` | Reference point for the city centre, at the main station | 1 | Own point |
| `hochschule_pforzheim.gpkg` | Campus area and buildings of Hochschule Pforzheim | 4 | OpenStreetMap, one own addition |
| `scooter_sharing.gpkg` | Free-floating e-scooters: Voi 287, Bolt 137 | 424 | MobiData BW, 16 May 2025, about 10:00 |
| `car_parkings.gpkg` | Car parks, not used in the report | 34 | MobiData BW |
| `walking_distance.tif` | Network distance from the centre in metres, 10 m cells | raster | Own calculation |
| `walking_distance_bands.gpkg` | Distance bands of 70 m up to 700 m | 10 | Own calculation |
| `buffer_666m.gpkg` | Straight-line buffer for ten minutes at 4 km/h | 1 | Own calculation |
| `barriers.gpkg` | Main roads used to cut the city area | 1,522 | OpenStreetMap |
| `main_streets_buffered.gpkg` | The same roads as buffered area | 1 | Own calculation |
| `convex_hulls.gpkg` | Convex hull of the main roads, helper layer | 1 | Own calculation |
| `road_fragments.gpkg` | Hull minus buffered roads, before clipping to the city | 1 | Own calculation |
| `mesh_zones.gpkg` | Zones inside the city boundary | 102 | Rebuilt in December 2026, see below |

## Mesh zones

The final mesh layer of the report was not saved in this repository. `mesh_zones.gpkg` was rebuilt from `road_fragments.gpkg`: clip with `pforzheim.gpkg`, split into single parts, remove slivers below 2,600 m². The report does not state a threshold. This one was chosen because it gives the 102 zones of the report.

| Statistic | Report | Rebuilt layer |
| --- | --- | --- |
| Zones | 102 | 102 |
| Total area | 88.0 km² | 87.9 km² |
| Mean | 862,558 m² | 861,877 m² |
| Median | 73,809 m² | 73,751 m² |
| Q1 | 30,420 m² | 30,452 m² |
| Q3 | 333,981 m² | 316,674 m² |
| Minimum | 2,627 m² | 2,625 m² |
| Maximum | 14.7 km² | 14.7 km² |

The total is smaller than the city area because the buffered roads are removed.

## Notes

- **City boundary:** the report names Geofabrik as the source. The attributes (`gml_id`, `gemeinde_id`, `regierungsbezirk_name`) are those of an official boundary dataset, not of OpenStreetMap. The exact download is not documented.
- **Not included:** bus stops, bike sharing stations, RadNETZ and district cycle network, heatmap raster, multi-modal access zone. The current source data are available from [MobiData BW](https://mobidata-bw.de/) and [Geofabrik](https://download.geofabrik.de/europe/germany/baden-wuerttemberg.html), but they differ from the state of 2025.
