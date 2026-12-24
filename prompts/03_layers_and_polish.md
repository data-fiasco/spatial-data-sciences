# Step 3: Switching to Satellite Imagery

## Prompt
> Instead of OSM, convert it to satellite imagery.

## Goal
Replace the default OpenStreetMap tile layer with a high-resolution satellite imagery basemap (such as Esri World Imagery) so domain users can inspect facility locations against real-world land cover and urban context.

## What to Verify
* Ensure the tile URL and required attribution string are properly included in `folium.TileLayer`.
* Confirm markers remain clearly visible and high-contrast against the darker satellite imagery background.
* Optionally add `folium.LayerControl()` if you want users to toggle between basemaps.
