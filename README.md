# Geospatial Data Analysis and Visualization of Nepal

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-Geospatial%20Analysis-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)

## Project Overview

This project demonstrates geospatial data analysis and thematic mapping of Nepal using Python. It explores the geographical boundaries and area distribution of Nepal's 77 districts across seven provinces.

The project uses GeoPandas for spatial data processing and Matplotlib for geographic visualization, progressing from basic district boundary maps to detailed province-level choropleth maps with district labels and a standardized colour scale.

## Project Objectives

- Load and process geospatial shapefile data using GeoPandas.
- Explore district boundaries and administrative attributes.
- Visualize district-level area distribution across Nepal.
- Standardize and organize province-level data.
- Develop thematic choropleth maps using a consistent colour scale.
- Improve map readability through automated label placement.
- Generate high-resolution maps for visual interpretation and reporting.

## Final Visualization

![Nepal District Area Map](output_maps/06_final_map.jpg)

*Province-wise visualization of Nepal's 77 districts using a shared colour scale representing district area in square kilometres.*

## Technologies and Libraries

| Technology | Purpose |
|------------|---------|
| Python | Programming and data analysis |
| GeoPandas | Geospatial data processing and mapping |
| Pandas | Tabular data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization and map generation |
| adjustText | Automated district label adjustment |
| Jupyter Notebook | Interactive analysis and documentation |
### Coordinate Reference System and Area

The notebook assigns the WGS 84 coordinate reference system (EPSG:4326). District area values are obtained from the existing `SUM_area` attribute.
## Dataset

The project uses a geospatial shapefile containing the administrative boundaries of Nepal's 77 districts across seven provinces.

Key dataset attributes include:

- District names
- Province names
- District area (km²)
- Administrative identification codes
- Geospatial geometry

The WGS 84 coordinate reference system (EPSG:4326) is assigned to the geographic data within the notebook.

### Data Source and Attribution

The Nepal district boundary shapefile was obtained from the GitHub repositories of [iamtekson](https://github.com/iamtekson).

The Python code, Jupyter Notebook, data processing workflow, geospatial analysis, and visualizations presented in this project were independently developed by Sunbal Sharif.

## Methodology

1. Import the required Python libraries.
2. Load and inspect the district shapefile.
3. Prepare and standardize administrative attributes.
4. Generate basic district boundary maps.
5. Create area-based choropleth maps.
6. Group districts according to their respective provinces.
7. Apply a unified colour normalization scale.
8. Optimize district label placement using adjustText.
9. Generate detailed province-level visualizations.
10. Export the resulting maps as high-resolution image files.

## Generated Maps

### 1. Basic District Map

![Basic District Map](output_maps/01_basic_map.jpg)

Visualization of the administrative boundaries of Nepal's districts.

### 2. District Area Map

![District Area Map](output_maps/02_area_map.jpg)

Visualization of geographical area distribution across Nepal's districts.

### 3. Nepal Thematic Map

![Nepal Thematic Map](output_maps/03_nepal_area_map.jpg)

Colour-coded choropleth map representing district area in square kilometres.

### 4. Province-Level Grid

![Province Grid](output_maps/04_province_grid.jpg)

Individual geographical maps of Nepal's seven provinces.

### 5. Labelled Province Grid

![Labelled Province Grid](output_maps/05_province_grid_labelled.jpg)

Province-level maps with district names and optimized label placement.

### 6. Final Comparative Map

[View Final High-Resolution Map](output_maps/06_final_map.jpg)

Detailed province-level comparison using a standardized colour scale and shared colourbar.

## Repository Structure

```text
geospatial_data_analysis/
│
├── data/
│   ├── district.dbf
│   ├── district.shp
│   └── district.shx
│
├── output_maps/
│   ├── 01_basic_map.jpg
│   ├── 02_area_map.jpg
│   ├── 03_nepal_area_map.jpg
│   ├── 04_province_grid.jpg
│   ├── 05_province_grid_labelled.jpg
│   └── 06_final_map.jpg
│
├── maps_with_geopandas_final.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/sunbalsharif52/geospatial_data_analysis.git
cd geospatial_data_analysis
```

### 2. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Analysis

Open `maps_with_geopandas_final.ipynb` and execute all cells sequentially.

The generated maps will be saved automatically in the `output_maps/` directory.

## Key Outcomes

- Geospatial visualization of 77 districts across seven provinces.
- Six progressively developed geographic visualizations.
- Consistent colour normalization for district area comparison.
- Improved district label readability through automated text adjustment.
- High-resolution geographic map generation.
- A structured and reproducible Python-based geospatial analysis workflow.

## Skills Demonstrated

- Python programming
- Geospatial data analysis
- Data preprocessing
- Exploratory data analysis
- Geographic Information Systems (GIS)
- Choropleth mapping
- Data visualization
- Spatial data interpretation
- Automated figure generation
- Reproducible computational workflows

## Potential Applications

- Geographic Information Systems (GIS)
- Regional development planning
- Administrative boundary mapping
- Spatial data analysis
- Geographic data visualization
- Environmental and socioeconomic research
## Reproducibility

All maps can be regenerated by running the Jupyter Notebook sequentially with the provided dataset and required Python libraries.
## Future Improvements

- Development of interactive maps using Folium.
- Integration of population and socioeconomic datasets.
- Population density and regional distribution analysis.
- Development of interactive geospatial dashboards.

## Author

**Sunbal Sharif**

GitHub: [sunbalsharif52](https://github.com/sunbalsharif52)
