# Spatial Data Science: Code-First Spatial Pipeline Automation

**Replacing repetitive desktop spatial mouse-clicking with automated, reproducible Python and AI-assisted pipelines.**

This repository houses the curriculum outlines, live demonstration scripts, prompt-engineering chains, and sample slide decks for the **Applied Spatial Data Science** training program—a modular, 3-tier learning pathway built for domain specialists, researchers, students, and engineering teams across agriculture, climate science, surveying, urban planning, logistics, and remote sensing.

## Why Code-First? (The Click-Count Reality)

Traditional desktop spatial tools excel at visual inspection, but they become an operational bottleneck whenever workflows repeat across regions or require last-minute revisions:

* **The Manual GUI Trap:** Filtering an all-India vector dataset for a single district, styling markers, configuring basemaps, framing the viewport, and exporting a shareable map takes roughly **8–12 mouse clicks per region**. Across dozens of districts, an analyst loses an entire workday—and any last-minute request to add a road layer or adjust symbology forces the entire manual cycle to repeat from scratch.

* **The Python Automation Payoff:** Changing a single parameter—or looping across a list of districts—regenerates interactive maps, computes bounding boxes dynamically, and outputs clean cartographic deliverables in seconds.

## Can Non-Programmers Build This in 30 Hours?

**Yes—because we do not teach rote API memorization.**

Modern spatial engineers do not memorize hundreds of method signatures across `fiona`, `folium`, `shapely`, or `geopandas`. Instead, trainees master three practical pillars:

1. **Core Python Fundamentals:** Variables, loops, conditionals, dictionaries, functions, and clean file I/O.

2. **Module Awareness:** Knowing *which* library solves *which* spatial problem (`fiona` for reading/writing vector records, `shapely` for geometric operations, `pyproj` for CRS transformations, `geopandas` for spatial tables, `rasterio` for satellite grids, and `folium` for interactive web maps).

3. **Prompt-Driven Development & Doc Verification:** Guiding AI tools step by step through a structured prompt chain, then reading official library documentation to verify parameters, axis orders, and edge cases.

Explore the [`prompts/`](./prompts) and [`scripts/`](./scripts) directories to trace the exact progression—from a two-line plain-English prompt to a complete, repeatable district-mapping script.

## The 3-Tier Curriculum Architecture (90 Hours Total)

Each tier is an intensive **30-hour hands-on module** that can be taken independently based on current skill level or completed sequentially from foundational scripting to planetary-scale GeoAI:

| Tier | Program Title | Duration | Core Stack & Focus | Detailed Syllabus |
| :--- | :--- | :---: | :--- | :--- |
| **Tier 1** | **Programmatic Spatial Foundations** | 30 Hours | `Python`, `NumPy`, `Pandas`, `Shapely`, `Fiona`, `Folium`, `Pyproj`, `GeoPandas`, `Cartopy`, `Rasterio`, `Geopy` | [View Tier 1 ToC](./curriculum/tier_1_programmatic_spatial_foundations.md) |
| **Tier 2** | **Desktop & Spatial Engine Control** | 30 Hours | `QGIS`, `Python OOP`, `PyQGIS`, `GDAL/OGR`, `PostGIS / Spatial SQL`, `Leafmap`, `samgeo` | [View Tier 2 ToC](./curriculum/tier_2_desktop_and_spatial_engine_control.md) |
| **Tier 3** | **Cloud-Native Spatial Data & Spatial AI** | 30 Hours | `STAC`, `GeoParquet`, `COGs / TiTiler`, `Xarray / Dask`, `GeoDjango`, `Google Earth Engine`, `OpenEO/AWS`, `Agentic Coding / Spatial RAG` | [View Tier 3 ToC](./curriculum/tier_3_cloud_native_spatial_data_and_spatial_ai.md) |

## Program Highlights & Career Outcomes

* **Take-Home Capstone Project:** After the course, you receive a project brief and a shared open dataset. You build a complete spatial pipeline on your own time, from raw tables and vector data through to a publication-ready map, and submit it a week later. We evaluate your work against a published rubric.

* **GitHub Portfolio Development:** Graduate with a structured, public GitHub repository showcasing clean, reproducible Jupyter Notebooks, modular Python scripts, and documented spatial data pipelines ready to share with recruiters and research labs.

* **Multi-Source Spatial Data Acquisition:** Learn how to programmatically discover, fetch, clean, and fuse spatial datasets from diverse real-world sources—including tabular GPS logs (CSV/Excel), government and open vector portals (Shapefiles/GeoJSON), OpenStreetMap extracts, PostGIS spatial databases, and cloud-hosted satellite catalogs (Sentinel/Landsat via STAC and Google Earth Engine).

* **AI-Assisted Prototyping Without Lock-In:** Use AI coding assistants as productivity multipliers while retaining first-principles control over Coordinate Reference Systems (CRS), spatial indexing, and data validation.

* **Auditable AI Over Black-Box Agents:** Rather than letting autonomous LLMs guess coordinate projections, spectral bands, or buffer units behind the scenes, our AI workflow uses natural language strictly for intent parsing—translating plain-English queries into inspectable, version-controlled JSON contracts. Every spatial calculation is then executed deterministically in GeoPandas, Rasterio, or PostGIS, ensuring results are repeatable, debuggable, and defensible in production.

## Repository Structure

```text
├── README.md                                                                # Program overview, philosophy, and quickstart guide
├── requirements.txt                                                         # Core Python geospatial dependencies (Tier 1 quickstart)
├── .gitignore                                                               # Excludes raw shapefiles, rasters, and generated HTML maps
├── curriculum/
│   ├── tier_1_programmatic_spatial_foundations.md                           # Tier 1 syllabus (30 Hours)
│   ├── tier_2_desktop_and_spatial_engine_control.md                         # Tier 2 syllabus (30 Hours)
│   └── tier_3_cloud_native_spatial_engineering_and_spatial_ai.md            # Tier 3 syllabus (30 Hours)
├── notebook/
│   └── education_facilities.ipynb                                      # Fiona + Folium automation demo (single & batch runs)
├── prompts/
│   ├── 01_initial_map.md                                                    # Seed prompt: plotting India dataset on Folium
│   ├── 02_filter_region.md                                                  # Narrowing scope to a specific district/city
│   └── 03_layers_and_polish.md                                              # Adding Esri basemaps, LayerControl, and dynamic fit_bounds
└── slides/
    └── sample_deck.pdf                                                      # Sample slides illustrating the code-first pedagogy
```

## Quickstart: Running the Spatial Automation Demo

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

*(For the minimal demo script only, `pip install fiona folium` is sufficient.)*

### 2. Prepare Local Vector Data

Place your vector shapefile (e.g., `education_facilities_points.shp` along with its `.shx`, `.dbf`, and `.prj` sidecar files in `EPSG:4326`) inside a local `india_edu_facilities/` folder. *(Raw shapefiles and large rasters are excluded via `.gitignore`.)*

### 3. Execute the Pipeline

Set your target region (`addr_city` or district filter) inside `scripts/generate_district_map.py` and run:

```bash
python scripts/generate_district_map.py
```

The script filters features programmatically, computes the exact geographic bounding box, adds toggleable Esri Light Gray and World Street layers, and exports a standalone interactive HTML map (`education_facilities_pune.html`).

## Capstone Project

The capstone is a take-home task, not a class exercise. You get the brief and the data at the end of the course, work on it independently, and submit after one week.

**What you submit:** a GitHub repository with a Jupyter notebook, the interactive map or maps it generates, your prompts, and a README explaining your approach.

**How it is evaluated:**

* **Correctness:** the pipeline runs from start to finish and produces the required outputs.
* **Verification:** you checked your results. That means confirming the coordinate reference system, comparing feature counts before and after each step, and handling missing or inconsistently spelled values.
* **Reproducibility:** another person can rerun your work from the repository and get the same maps.
* **Clarity:** your code and README explain what you did and why.

Verification carries significant weight, because checking what the code produces is as important as writing it.

The repository you submit becomes part of your public portfolio.

## About the Instructor

**Santanu Chatterjee** — Training Strategist & Spatial Data Science Consultant

* **25+ Years of Experience** spanning Python, Data Science, Machine Learning, Statistical Computing, Linux/Systems Programming, and Functional Programming (Haskell).

* **10,000+ Professionals Trained** across 100+ organizations, including corporate enablement batches for **TomTom** (Python/spatial workflow automation), **Brose Automotive** (AI-assisted Python prototyping), and **G10X / H-E-B** (building a production Haskell engineering team).

* Open-source advocate and curriculum architect focused on empowering domain specialists with first-principles computational skills since 2002.

## Inquiries & Licensing

The curriculum outlines, demonstration scripts, prompt chains, and sample slides in this repository are shared for educational evaluation and workshop reference. For university workshops, startup bootcamps, or customized corporate training batches, feel free to connect via LinkedIn or open an issue in this repository.
