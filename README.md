# Open-Data Walkability Analysis of Shahrekord, Iran

This repository presents an open-data, multi-criteria spatial framework for assessing urban walkability in Shahrekord, Iran. The analysis integrates pedestrian-network characteristics, intersection density, urban services, and service diversity extracted from OpenStreetMap.

## Study Overview

- **Study area:** Shahrekord, Iran, represented by a 4 km urban analysis buffer
- **Spatial unit:** 500 m × 500 m grid cells
- **Core indicators:**
  - Walkable street density
  - Intersection density
  - Density of pedestrian-oriented urban services
  - Diversity of urban services
- **Robustness check:** Equal-weight, network-focused, and service-focused weighting scenarios
- **Outputs:** Walkability scores, walkability classes, and intervention-priority areas

## Key Results

- Urban study area: **50.18 km²**
- Final urban analysis area: **29.37 km²**
- Walkable network: **5,823 nodes**, **8,231 unique segments**, and **589.32 km** of walkable paths
- Urban points of interest: **824**
- Final analysis cells: **120**
- Low-, moderate-, and high-walkability cells: **40 cells each**
- Low-walkability intervention priorities:
  - Integrated network and service intervention: **31 cells**
  - Network-connectivity intervention: **5 cells**
  - Service-access intervention: **4 cells**

## Repository Structure

```text
Shahrekord_Walkability_Analysis/
├── data/
│   ├── raw/                 # Study boundary and pedestrian network
│   └── processed/           # Derived spatial layers and analytical outputs
├── notebooks/
│   └── 01_OSM_Data_Collection.ipynb
├── outputs/
│   ├── figures/             # Publication-ready maps and charts
│   └── tables/              # Results tables in CSV format
├── docs/
├── requirements.txt
├── CITATION.cff
└── LICENSE

Reproducibility
Clone or download this repository.
Install the required Python packages:
pip install -r requirements.txt
Open and run the following notebook from top to bottom:
notebooks/01_OSM_Data_Collection.ipynb

The notebook automatically identifies the project root. Figures are saved to outputs/figures/, and tables are saved to outputs/tables/.

Data Source and Attribution

Pedestrian-network, building, and point-of-interest data were derived from OpenStreetMap. Please comply with OpenStreetMap attribution and data-use requirements when reusing these data.

## Citation

Please cite this repository using the metadata in CITATION.cff.

## DOI

Version 1.0.0 of this repository is archived on Zenodo:

[https://doi.org/10.5281/zenodo.22056830](https://doi.org/10.5281/zenodo.22056830)

License

The source code is released under the MIT License. OpenStreetMap-derived data remain subject to their own terms and attribution requirements.
