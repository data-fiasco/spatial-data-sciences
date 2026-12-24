# Step 1: Initial Map Generation

## Prompt
> I have a shapefile of Indian educational facilities. I want to plot it in a Jupyter notebook using `fiona` and a basemap of OSM using `folium`.

## Goal
Generate a baseline script that reads point features from a local shapefile using `fiona` and renders them interactively over an OpenStreetMap basemap using `folium`.

## What to Verify
* Confirm the shapefile path points to your local dataset.
* Check the coordinate order when passing geometry coordinates to `folium.Marker` (`[lat, lon]` rather than `[lon, lat]`).
* Verify the layer uses `EPSG:4326` (WGS84) so points align properly on the OSM basemap.
