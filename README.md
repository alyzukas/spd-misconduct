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
| Where is confirmed SPD misconduct happening? | Sustained allegations mapped by police beat; <br> beats shaded by number of cases; top 5 beats boxed and zoomed | 
| What was the misconduct? | ~40 OPA allegation types grouped into 5 categories (see Methods)| 
| How severe was it? | A 0–4 severity scale based on the discipline the officer received| 
| Why might it cluster there? | Neighborhood context for each beat; discussion of police activity <br> levels and multi-officer incidents | 

---
## Key Findings 
- OPA sustained 554 allegations of officer misconduct across 329 cases with a recorded location.

- Five beats account for about 23% of all confirmed allegations: SODO (O1), Broadway/First Hill (E2), Central Business District/Pioneer Square (K1), Licton Springs/Haller Lake (N3), and Pike Market (M1).

- SODO (Beat O1) had the most confirmed misconduct: 25 cases and 36 allegations.
  
- Downtown is the main hot spot. Three neighboring beats (E2, K1, M1) together account for 48 cases and 75 allegations.

- Procedural violations are the most common type (263 of 554 allegations), followed by use of force (121), professionalism (75), bias & stops (63), and integrity & law (32).

- Use of force is rare in the busiest beats (7 of their 129 allegations) and is instead concentrated in a few beats driven by single incidents involving several officers. For example, Beat D3 recorded 2

--- 
## Project Structure

```
spd-misconduct/
│
├── data/                                  # Raw downloads (unchanged)
│   ├── census_block.geojson                  # 2020 Census block groups 
│   └── neighborhoods.geojson                 # Neighborhood Map Atlas 
│   └── seattle_city.geojson                  # Seattle city outline (water removed)
│   └── spds_beats.geojson                    # SPD police beats (current)
│   └── opa_complaints.csv                    # OPA complaints (all records)
│
├── code/
│   ├── SPD-Misconduct-Data-Prep.ipynb         # SPD Misconduct data imports, cleaning and EDA
│   └── SPD-Misconduct-Crime-Bulletin.ipynb    # Bulletin Build: layers, tables, charts, maps, final bulletin overlay
│
├── cleaned-data/                          # Outputs of the Data Prep 
│   └── opa_confirmed_allegations.csv          # All sustained allegations, all years
│   └── opa_mappable_allegations.csv           # Sustained allegations with a beat (used for maps)
│   └── top_beats_table.csv                    # Top 5 beats summary table (bulletin table)               
│               
├── figures/                              # Images outputted from Bulletin Build 
│   └── chart1_type.png                        # Allegations by misconduct type
│   └── chart2_severity.png                    # Discipline severity in each numbered beat
│   └── main_map.png                           # Citywide map with point data
│   └── overview_map.png                       # Citywide map with point data, zoom panels, and arrows
│
│
├── analysis/
│   ├── CRJS5240-CrimeBulletin.pdf            # PDF Download of Final 1-page Crime Bulletin
│   └── 
│
├── README.md                                # Project overview, data sources, usage
└── .gitignore
```
---

## Data Sources

| Dataset | File | Source | Use | Link |
| --- | --- | --- | --- | --- |
| Office of Police Accountability Complaints | `opa_complaints.csv` | Office of Police Accountability Complaints (data.seattle.gov) | Misconduct allegations, findings, discipline, and incident beat | [OPA Complaint Data](https://www.google.com/url?q=https%3A%2F%2Fdata.seattle.gov%2FPublic-Safety%2FOffice-of-Police-Accountability-Complaints%2Fhyay-5x7b%2Fabout_data)
| Seattle Police Department Beats | `spd_beats.geojson` | City of Seattle GIS | Unit of analysis; map polygons | [SPD Beats](https://www.google.com/url?q=https%3A%2F%2Fdata-seattlecitygis.opendata.arcgis.com%2Fdatasets%2F93a2b23e9a6743e4b204e444c3798b66_0)
| Neighborhood Map Atlas Neighborhoods | `neighborhoods.geojson` | City of Seattle GIS (City Clerk's Office) | Neighborhood names for each beat | [Seattle GIS Open Data](https://www.google.com/url?q=https%3A%2F%2Fdata-seattlecitygis.opendata.arcgis.com%2Fdatasets%2Fb4a142f592e94d39a3bf787f3c112c1d_0)
| 2020 Census Block Groups – Top 50 ACS Data with Seattle Neighborhoods | `census_blocks.geojson` | 2020 Census Block Groups with ACS data and Seattle neighborhoods | Census context layer | [Census Block Data](https://www.google.com/url?q=https%3A%2F%2Fcatalog.data.gov%2Fdataset%2F2020-census-block-groups-top-50-american-community-survey-data-with-seattle-neighborhoods%3Futm_source%3Dchatgpt.com)
| seattle-geojson (Seattle Flu Study) | `seattle_city.geojson` | famulare GitHub | Seattle outline with water removed taken from Seattle Flu GitHub repository| [seattle-geojson](https://github.com/seattleflu/seattle-geojson)
- **Time Range** : 2014 - 2018

---

## Methods 
### 1. Data preparation (`SPD-Misconduct-Data-Prep.ipynb`)
- Loaded the OPA complaints file. Each raw row was one allegation, against one officer, in one complaint. `File Number` identifies a case.
- Renamed key columns (`File Number` to `Case_Number`, `Unique Id` to `Allegation_ID`, Incident Beat to Beat, `Finding` to `Confirmation`).
- Kept only confirmed allegations (sustained). An allegation is an accusation; it is only confirmed misconduct once OPA **sustains** it.
- Assigned a severity level from the discipline imposed (table below).
- Grouped allegations into categories (table below).
- Cleaned dates. 1900-01-01 is OPA's "no date" placeholder and is set to missing. A Year column is added.
- Flagged mappable rows and removed allegations with not correct location input (`-`, `X`, and `XX` in Beat mean no location).
- Filtered to 2014–2018 for mapping (see Limitations) and drop beats not on the map.


#### Misconduct Category 
| Category | OPA allegation types included |
| --- | --- |
| Use of Force | All `Force` allegations (use, de-escalation, reporting, investigation) 
| Bias & Stops | Bias-free policing; stops, detentions and arrests; search and seizure; tickets and traffic
| Integrity & Law | Conformance to law; integrity and ethics; retaliation; alcohol; off-duty conduct; self-reporting
| Professionalism | Professionalism; courtesy; discretion and authority; duty to provide identification
| Procedular | Everything else (video/audio recording, training, investigations and reports, vehicle operation, etc.)

#### Severity Scale
| Level | Discipline |
| --- | --- |
| 0 | No discipline
| 1 | Oral reprimand
| 2 | Written reprimand
| 3 | Suspension without pay / disciplinary transfer
| 4 | Termination
| - | Resigned or retired before discipline was decided, or not recorded (shown in gray)
A severity scale was built based on the documented discipline recieved.


### Bulletin Build (`SPD-Misconduct-Crime-Bulletin.ipynb`) 
1. **Beat summary**: Allegations were cross-tabulated by beat and category; unique cases were counted per beat.
2. **Join to the beat map**: Counts were joined to SPD beat polygons on the beat code. Harbor beats (H1–H3) and beat 99 were excluded.
3. **Neighborhood names**: Each beat was overlaid with the Neighborhood Map Atlas; every neighborhood covering ≥5% of the beat was listed.
4. **Point placement**: OPA records location only to the beat, so each allegation was placed at a random point inside its beat (fixed random seed for reproducibility, 150 ft inset from beat edges).
5. **Map Builds**: Beats were shaded by number of cases; dots were colored by severity. The top 5 beats by cases were boxed, numbered, and shown in zoom panels connected by callout arrows. All scales are accurate.
6. **Charts and Table:** Chart 1: Allegations by category; Chart 2: Severity mix in each numbered beat; Table: Top-5-beats table.
7. **Final Layout**: An HTML page embeded the figures and table, then it was printed to PDF.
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

