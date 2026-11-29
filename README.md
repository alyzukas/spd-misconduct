# Confirmed SPD Officer Misconduct in Seattle: <br> A Hotspot Crime Bulletin (2014–2018)
- **Author**: Alyssa Zukas
- **Deliverable**: One-page public crime bulletin ([analysis/CRJS5240-CrimeBulletin.pdf](https://github.com/alyzukas/spd-misconduct/blob/main/analysis/CRJS5240-CrimeBulletin.pdf))

## Project Overview

This project uses data visualization and ... to tell one story about ... 


- **Objective**: 
  - ( insert )
  
- **Domain**: Data Visualization / Public Safety / Urban Analytics / Social Justice
  
- **Key Techniques:**
  - Exploratory data analysis (EDA) in Python
  - Data cleaning, filtering, and merging across multiple sources
  - Time-series, geographic, and comparative visualizations
  - Design justification grounded in perception and visualization theory
  - ( insert ARC GIS techniques used )

---

## Project Structure

```
spd-misconduct/
│
├── data/
│   ├── census_block.geojson
│   └── neighborhoods.geojson
│   └── seattle_city.geojson
│   └── spds_beats.geojson
│   └── opa_complaints.csv
│
├── code/
│   ├── SPD-Misconduct-Data-Prep.ipynb         # SPD Misconduct data imports, cleaning and EDA
│   └── SPD-Misconduct-Crime-Bulletin.ipynb    # SPD Misconduct Crime Bulletin Build - layers, tables, charts, maps, final bulletin overlay
│
├── cleaned-data/
│   └── opa_confirmed_allegations.csv
│   └── opa_mappable_allegations.csv
│   └── top_beats_table.csv                            
│               
├── figures/
│   └── chart1_type.png
│   └── chart2_severity.png
│   └── main_map.png
│   └── overview_map.png
│
│
├── analysis/
│   ├── CRJS5240-CrimeBulletin.pdf            # PDF Download of final crime bulletin
│   └── 
│
├── README.md                                # Project overview, data sources, usage
└── .gitignore
```
---

## Data Sources

| Dataset | Source | Used For |
| --- | --- | --- |
| SPD Crime Data | [data.seattle.gov](https://data.seattle.gov/) | Seattle incident-level crime trands |

- **Time Range** : XXXX - XXXX

---

## Key Insights
( to be finalized after analysis )

---

## Visualizations
( to be updated after final visualizations have been built )

| Number | Visualization | Questions it answers |
| --- | --- | --- |
| 1 | ...enter title | ... enter question |
| b | ...enter title | ... enter question |
| b | ...enter title | ... enter question |
| 10 | ...enter title | ... enter question |




---

## Tools & Technologies

- Python (pandas, NumPy, matplotlib, seaborn, plotly)
- ArcGIS Pro
- Google Colab / Jupyter Notebook
- GitHub & GitHub Pages
- ... add other tools
  
---

## Assumptions & Limitations

- ...

---

## Authors

- **Alyssa Zukas** — [alyzukas@seattleu.edu](mailto:alyzukas@seattleu.edu)

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- 
- Seattle University – *CRJS 5240: Crime Mapping (Fall 2026)*
- GitHub Repository: famulare [seattle-geojson](https://github.com/seattleflu/seattle-geojson/tree/master)
- Seattle Police Department and ...
- U.S. Census Bureau

