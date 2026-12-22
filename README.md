# Berlin Hauptbahnhof Indoor GIS

Indoor GIS analysis of Berlin Hauptbahnhof (Berlin Central Station) using OpenStreetMap data and Python. The project applies the concepts from the [PyGIS "Spatial Data"](https://pygis.io/docs/c_features.html) lesson to a real building.

## Features

- Download indoor elements and doors from OpenStreetMap
- Work with Points, LineStrings and Polygons in GeoPandas
- Build an attribute table with measurement levels and data types
- Compare vector (object view) and raster (field view) models
- Show the same place at two map scales
- Explore the station on an interactive Folium map with level selection

## Requirements

- Python 3.10 or newer
- VS Code with the Python and Jupyter extensions
- Internet connection (for the first data download and the basemap)

## Getting Started

Open the project folder in VS Code, then open a terminal.

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## Run the Notebook

Open `berlin_indoor.ipynb`, click **Select Kernel**, choose `.venv`, then click **Run All**.

## View the Map

**Windows**

```powershell
.venv\Scripts\python -m http.server 8000 --directory outputs
```

**macOS / Linux**

```bash
.venv/bin/python -m http.server 8000 --directory outputs
```

Open <http://localhost:8000/map.html> and choose a level from the list. Press `Ctrl+C` to stop the server.

## Outputs

| File | Description |
|---|---|
| `data/berlin_hbf_indoor.geojson` | Raw data downloaded from OpenStreetMap |
| `outputs/indoor_clean.geojson` | Cleaned data with levels, areas and lengths |
| `outputs/attribute_table.csv` | Attribute table without geometry |
| `outputs/vector_floor.png` | Vector plot of one level |
| `outputs/object_vs_field.png` | Vector and raster comparison |
| `outputs/scale.png` | Small-scale and large-scale views |
| `outputs/floor_field.tif` | Binary raster of one level (0.5 m pixels) |
| `outputs/map.html` | Interactive map |

## Notes and Limitations

- Indoor coverage depends on what OpenStreetMap contributors have mapped.
- The data does not include crowd or passenger counts.
- The red line in the vector plot is a geometry example, not a walking route.

## Troubleshooting

- **Download error:** the OpenStreetMap server may be busy. Wait a minute and run again.
- **Refresh the data:** delete `data/berlin_hbf_indoor.geojson` and run the notebook again.

## Data Credit

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).