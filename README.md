# Lucknow Flood Risk & Relief Suitability DSS

**Interactive WebGIS Spatial Decision-Support System for flood susceptibility mapping and emergency shelter planning across Lucknow District, India.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2563eb?style=flat-square)](https://yashverma1611.github.io/Lucknow-Flood-Portal/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![QGIS](https://img.shields.io/badge/QGIS-3.28%20LTR-green.svg?style=flat-square)](https://qgis.org)
[![CRS](https://img.shields.io/badge/CRS-EPSG%3A32644-orange.svg?style=flat-square)](https://epsg.io/32644)

---

## Case Study

1. **One-line Summary & Live Link:**
   Interactive WebGIS Decision-Support System mapping 2,528 km² of Lucknow District flood risk zones, 142 hospitals, 385 schools, and 4 emergency relief camps — [Launch Live Portal](https://yashverma1611.github.io/Lucknow-Flood-Portal/).
2. **The Problem & Who It Is For:**
   Monsoon waterlogging along the Gomti River threatens low-lying neighborhoods, hospitals, and arterial roads. Civic planners and emergency responders need one interactive spatial view to inspect exposed facilities and choose elevated, accessible shelter sites.
3. **What I Built & My Exact Role:**
   **Sole Author & Engineer — Yash Kumar Verma.** Built the QGIS spatial workflow, exported multi-layer GeoJSON datasets, implemented the PyQGIS / Python MCDA scripts, and engineered the interactive Leaflet + Chart.js web dashboard.
4. **Honest Tech Stack:**
   - **Frontend WebGIS:** HTML5, Tailwind CSS, JavaScript (ES6+), Leaflet.js, Chart.js, pre-bundled GeoJSON (`data/geo_datasets.js`)
   - **Spatial Pipeline & Modeling (in `scripts/`):** QGIS 3.28 LTR, PyQGIS, Python 3 standalone MCDA model (`EPSG:32644` / `EPSG:4326`)
5. **One Hard Problem Solved:**
   Harmonizing multi-source civic coordinates (Survey of India boundaries, 142 hospitals, 385 schools, Gomti river buffers, and 30m DEM elevation) so users can search any facility, run live Multi-Criteria Decision Analysis (MCDA) weight sliders in the browser, and inspect exact exposure trade-offs with zero backend latency.
6. **Preview Screenshot:**
   *Capture from your live GitHub Pages deployment (`assets/preview.png`) or view directly on the [portfolio showcase](https://yashverma1611.github.io/).*
7. **What I Would Do Next:**
   Connect live IMD rainfall telemetry and automated Sentinel-1 SAR flood-extent overlays for real-time monsoon alerting.

---

## Key Capabilities

- **Interactive WebGIS Explorer:** Toggle 8 spatial layers (Flood Risk Zones, Gomti River corridor, 250m/500m/1000m river buffers, arterial roads, 142 hospitals, 385 schools, and 4 candidate relief camps) across Satellite, Hybrid, Terrain, Street, and Dark basemaps.
- **MCDA Weight Simulator:** Adjust factor weights (Ground Elevation 30%, River Distance 25%, Rainfall 20%, Land Use 15%, Terrain Slope 10%) with live sum validation and recalculated exposure metrics.
- **Civic Exposure Analytics & Export:** Interactive Chart.js breakdowns, searchable facility directory, and instant GeoJSON / CSV export.
- **PyQGIS & Python Automation:** Included [`scripts/pyqgis_flood_pipeline.py`](scripts/pyqgis_flood_pipeline.py) and [`scripts/standalone_flood_model.py`](scripts/standalone_flood_model.py).

## How to Run & Deploy

- **Run Locally:** Open `index.html` directly in any browser (spatial layers are pre-bundled in `data/geo_datasets.js`), or run `python scripts/standalone_flood_model.py` to verify the Python MCDA model.
- **Deploy to GitHub Pages:** Push this folder to your `Lucknow-Flood-Portal` repository and enable **Settings → Pages → Deploy from branch (`main` / `root`)** (`.nojekyll` is already included).

## Project Structure

```text
Lucknow-Flood-Portal/
├── index.html                        # Interactive WebGIS portal & dashboard
├── css/custom.css                    # Layout, dark glass UI & A4 print styles
├── js/
│   ├── app.js                        # Leaflet controller, MCDA simulator & modal/search logic
│   └── charts.js                     # Chart.js exposure & suitability visualizations
├── data/
│   ├── geo_datasets.js               # Pre-bundled GeoJSON layers for instant browser loading
│   ├── flood_risk_zones.geojson
│   ├── gomti_river.geojson
│   ├── hospitals.geojson
│   ├── lucknow_district.geojson
│   ├── relief_camps.geojson
│   └── schools.geojson
└── scripts/
    ├── pyqgis_flood_pipeline.py      # QGIS 3.28 LTR automation script
    ├── standalone_flood_model.py     # Pure Python MCDA verification script
    └── push_to_github.ps1            # Git push helper
```

---

**Author:** Yash Kumar Verma · [Portfolio](https://yashverma1611.github.io/) · [GitHub](https://github.com/yashverma1611)
