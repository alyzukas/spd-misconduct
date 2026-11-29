# Confirmed SPD Officer Misconduct in Seattle: <br> A Hotspot Crime Bulletin (2014–2018)
**Author**: Alyssa Zukas <br>
**Deliverable**: One-page public crime bulletin ([analysis/CRJS5240-CrimeBulletin.pdf](https://github.com/alyzukas/spd-misconduct/blob/main/analysis/CRJS5240-CrimeBulletin.pdf))

## Project Overview
This project maps sustained (confirmed) misconduct allegations against Seattle Police Department (SPD) officers to show where confirmed misconduct occurred, what kind of misconduct it was, and how severely officers were disciplined.

Instead of mapping crime committed by the public, the bulletin turns the lens on police conduct, using Seattle Office of Police Accountability (OPA) complaint records joined to SPD police beats. 
  
- **Domain**: Data Visualization / Public Safety / Urban Analytics / Social Justice
  
### **Research Questions**
| Question | How it was answered |
| --- | --- |
| Where is confirmed SPD misconduct happening? | Sustained allegations mapped by police beat; <br> 
                                                  beats shaded by number of cases; top 5 beats boxed and zoomed | 
| What was the misconduct? | ~40 OPA allegation types grouped into 5 categories (see Methods)| 
| How severe was it? | A 0–4 severity scale based on the discipline the officer received| 
| Why might it cluster there? | Neighborhood context for each beat; discussion of police activity levels and multi-officer incidents | 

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

