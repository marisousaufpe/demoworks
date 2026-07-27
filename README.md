# demoWorks

**Author:** Mariana Sousa  
**Overview:** Demonstration of python-based workflows for solar resource assessment, atmospheric data processing (CAMS), and weather station data qualification.

---

## 🛠️ Key Topics & Objectives
* **Data Qualification:** Automated pipelines to validate and clean solarimetric/weather station time-series data.
* **Atmospheric & Solar Modeling:** Processing Copernicus Atmosphere Monitoring Service (CAMS) and McClear clear-sky data.
* **Geospatial & Satellite Analytics:** Handling satellite imagery and spatial data for solar energy studies.

---

## 📂 Repository Structure

```text
demoworks
├── data
│   ├── input
│   │   ├── McClear_PE          # McClear model inputs for Pernambuco region
│   │   ├── McClear_Time-Series  # Solar irradiance time-series
│   │   └── raw                 # Raw, original datasets
│   └── output
│       └── quality             # Processed and quality-controlled datasets
├── notebooks                   # Experimental Jupyter Notebooks (Analysis, Satellite, CAMS, Quality)
└── outputs                     # Generated figures, plots, and analytical exports
