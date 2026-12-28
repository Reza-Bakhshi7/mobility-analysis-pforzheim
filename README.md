# Mobilitätsanalyse Pforzheim · Mobility Analysis Pforzheim

GIS analysis by **Mohammadreza Bakhshi** on the question: how well are the parts of Pforzheim (Baden-Württemberg) served by bus, bike sharing and e-scooter sharing, and how does Hochschule Pforzheim compare with the city centre?

Individual seminar paper in the module *SUM 3 III.1 Data Analysis and Visualization*, M.Sc. Sustainable Mobilities, HfWU Nürtingen-Geislingen, submitted on 8 August 2025. All spatial analysis and maps were made in QGIS.

![Multi-modal access zone: areas with bus, bike sharing and e-scooter sharing within 200 m](maps/06_multimodal_access_zone.jpg)

## Kurzfassung

Die Einzelarbeit untersucht mit offenen Daten und QGIS, wo in Pforzheim Bus, Bikesharing und E-Scooter-Sharing gemeinsam in 200 m Entfernung erreichbar sind. Das Angebot bündelt sich in der Innenstadt und entlang der Bahnachse. Der Hauptcampus der Hochschule an der Tiefenbronner Straße liegt außerhalb aller multimodalen Zonen. Eingesetzt wurden Puffer und Verschneidung, Netzwerkanalyse, Heatmap und eine Flächenzerschneidung durch das Hauptstraßennetz. Der vollständige Bericht liegt auf Englisch vor.

## Findings

- **The service is centred on the inner city.** Areas with all three services within 200 m form one large zone around the main station. Further out they break up into single patches.
- **The main campus lies outside every multi-modal zone.** On the maps the missing element is bike sharing: no station is shown near the campus. E-scooters were present, with 15 vehicles within 200 m of the campus area in the snapshot used.
- **The road network cuts the city into 102 zones of very uneven size.** The median is 7.4 ha, the mean 86.3 ha and the largest zone 14.7 km².
- **The car dominates.** 61 % of trips in Pforzheim are made by car, as driver or passenger (MiD 2017).

The paper recommends sharing stations at the campus, a sharing partnership for students, better bus connections in the south, and spatial analysis as a regular part of planning.

## Maps

| | |
| --- | --- |
| ![Bus stops](maps/02_bus_stops.jpg) **Bus stops** | ![Bike and e-scooter sharing](maps/03_bike_scooter_sharing.jpg) **Bike and e-scooter sharing** |
| ![Ten-minute walk](maps/04_walking_10min.jpg) **Ten-minute walk from the centre** | ![Heatmap](maps/05_heatmap.jpg) **Sharing heatmap** |

All maps, including the overview and the mesh map, are in [maps/](maps/README.md).

## Method

| Step | QGIS method | Parameters |
| --- | --- | --- |
| Walking distance | Network analysis from the city centre, interpolated to a raster and to distance bands | about 4 km/h, 10 minutes, 70 m bands up to 700 m |
| Sharing density | Heatmap of the combined bike and e-scooter points | |
| Multi-modal access zone | Buffer around each service, then the area common to all three | 200 m |
| Mesh analysis | City area cut by the buffered main road network, area statistics per zone | 102 zones |

Coordinate reference system: EPSG:25832 (ETRS89 / UTM zone 32N).

## Open the project

1. Download the repository with **Code → Download ZIP** and extract it.
2. Open `qgis/pforzheim_mobility.qgz` in QGIS. Keep the folders `qgis/` and `data/` next to each other.

The project was saved with QGIS 3.40.6. The OpenStreetMap basemap needs an internet connection.

| Folder | Content |
| --- | --- |
| [docs/](docs/README.md) | Full report (PDF, English) and corrections to it |
| [maps/](maps/README.md) | Exported maps |
| [data/](data/README.md) | GeoPackage layers with description |
| [qgis/](qgis/README.md) | QGIS project |

## Limits

- The e-scooter layer is a snapshot of 424 free-floating vehicles from 16 May 2025, about 10:00. The report and the maps call them stations. The pattern changes during the day.
- Buffers use straight-line distance. Real walking distances are longer.
- The analysis covers location only. Departure frequency, capacity and actual use are not included.
- The layers for bus stops, bike sharing stations, the cycle network, the heatmap and the access zone are visible on the maps but not included as data.
- Some figures in the report have been corrected here. See [docs/](docs/README.md).

## Sources and rights

OpenStreetMap via Geofabrik, MobiData BW, Verkehrsministerium Baden-Württemberg (RadNETZ), BKG TopPlusOpen, MiD 2017. Credits and licences: [SOURCES_AND_RIGHTS.md](SOURCES_AND_RIGHTS.md).

## Author

**Mohammadreza Bakhshi**, M.Sc. student in Sustainable Mobilities, HfWU Nürtingen-Geislingen · [GitHub](https://github.com/Reza-Bakhshi7) · [LinkedIn](https://www.linkedin.com/in/m-rezabakhshi)
