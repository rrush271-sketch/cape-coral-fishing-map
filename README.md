# Cape Coral / Sanibel Fishing Spot Map

Interactive, sunlight-readable, mobile-friendly fishing spot map built with **Leaflet.js** and `spots.csv`.

## Live Map
https://rrush271-sketch.github.io/cape-coral-fishing-map/

## Features
- Interactive map centered on Cape Coral & Sanibel, FL with **Street / Water** (Esri World Street Map), **Nautical** (Esri Ocean + OpenSeaMap seamarks), and **Satellite** (Esri World Imagery) layers — no API keys required.
- Click any pin or sidebar entry to view name, area, depth, **Decimal** and **DMS** coordinates (with one-tap copy), and notes.
- Sidebar search and type filters (`Artificial Reef`, `Marina`, `Ramp`, `Landmark`) with live counts.
- **Export to GPX** button that exports only the currently visible waypoints as a GPX 1.1 file ready for a **Lowrance HDS-9** chartplotter.
- Built-in **Load CSV** picker to preview updated CSV files without editing code.

## Importing into a Lowrance HDS-9
1. Filter or search to the waypoints you want (or keep all visible) and click **Export to GPX**.
2. Copy the downloaded `.gpx` file to a FAT32 microSD card.
3. On your HDS-9, open **Pages → Storage → Memory Card**, select the `.gpx` file, and tap **Import**.
