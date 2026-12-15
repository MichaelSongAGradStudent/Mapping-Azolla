# Mapping-Azolla

An interactive map for exploring barcoded Azolla collection locations and molecular groups.

## Use the map

Serve the repository over HTTP (for example, run `python3 -m http.server` from the repository directory and open `http://localhost:8000`) or publish it with GitHub Pages. The attached collection CSV loads by default; choose another CSV (or drag it onto the map) to replace it. The map can be searched and filtered by **Molecular data identified group**; select a sample to zoom to its location.

The CSV should include **Molecular data identified group** and latitude/longitude columns. The map accepts `Latitude` and `Longitude`, the `Latitute` and `Longitute` spellings in the collection sheet, or `Lat_num` and `Long_num` with optional `Lat_dir` and `Long_dir` columns. Coordinates may be decimal numbers or include N/S/E/W suffixes. Rows without valid coordinates are skipped and reported.

Markers use the Web Mercator projection to align with the OpenStreetMap tile basemap. The bundled Natural Earth country boundaries remain visible if map tiles cannot be reached. Map tiles require an internet connection and are attributed to OpenStreetMap contributors.
