# Aviation Risk Assessment

Which aircraft, and which operating conditions, carry the least risk for a company entering aviation? This project analyses **88,889 aviation accidents** from the US National Transportation Safety Board (NTSB), dated 1948 to 2022. It turns them into recommendations for a new aviation division's first aircraft purchases.

![Share of accidents that were fatal, by factor](images/fatal_share_by_factor.png)

## Business problem

**Stakeholder:** the head of a new aviation division deciding what to buy and how to operate it.

**Questions:**
1. Which aircraft categories, makes and designs have the least severe accident outcomes?
2. How do weather, phase of flight and flight purpose affect severity?
3. How have accidents changed over time, and where do they happen?

## Data

- **Source:** NTSB aviation accident database (`data/raw/Aviation_Data.csv`), 90,348 rows × 31 columns
- **Unit of analysis:** one accident or incident record
- **Key fields:** event date, location and country, aircraft category, make and model, engines, weather (VMC or IMC), broad phase of flight, purpose of flight, injury counts, injury severity

### Cleaning
1. Standardised column names (`Event.Date` → `Event_Date`) and converted dates and coordinates.
2. Dropped 1,459 records with no event date (empty rows in the source).
3. Filled missing injury counts with the median, which is 0.
4. **Labelled missing categories `Unknown` instead of filling them with the most common value.** Mode-filling would turn 64% of aircraft categories into *Airplane* and 32% of flight phases into *Landing*, and every comparison using those fields would be biased.
5. Merged duplicate spellings: `CESSNA`/`Cessna` and `UNK`/`Unk`/missing weather.
6. Removed duplicates, dropped columns over 80% empty and stripped characters that break Excel exports.
7. Grouped `Injury_Severity` values such as `Fatal(2)` and `Non-Fatal` into a single `Injury_Severity_Categorized` field.

## Key findings

20% of all recorded accidents were fatal. The chart above compares each factor against that baseline.

| Factor | Lower risk | Higher risk |
|---|---|---|
| **Weather** | Visual conditions (VMC): 16% fatal | Instrument conditions (IMC): **58% fatal**, 3.6× VMC |
| **Phase of flight** | Landing (2%) and taxi (2%), the most frequent but rarely fatal | Maneuvering (39%), climb (30%), cruise (27%) |
| **Purpose** | Instructional (10%), aerial application (11%) | Aerial observation (28%), business (26%), executive (25%) |
| **Aircraft category** | Gliders (17%), airplanes (19%) | Helicopters (23%) |

- **Weather is the strongest single factor.** Accidents in instrument conditions are fatal more than half the time.
- **Landing has the most accidents, but they are rarely fatal.** The deadly accidents happen in flight: maneuvering, climb and cruise.
- **Accidents have fallen steadily**, from about 3,600 a year in 1982 to about 1,600 in 2022.

![Accidents per year](images/accidents_per_year.png)

> **Caveat:** these are shares of *accidents*, not accident *rates*. The data has no flight hours or fleet sizes. A type can look safe because it has few, minor accidents, or because it rarely flies.

## Recommendations

1. **Restrict operations in instrument conditions** at first, and invest in instrument training and certification. This is where accidents are most likely to be fatal.
2. **Focus pilot training on in-flight phases** (maneuvering, climb and cruise) as well as takeoff and landing.
3. **Favour fixed-wing airplanes over helicopters** for the first fleet. The notebook's lowest-fatality makes are mostly balloon and glider builders with few records. Shortlist airplane makes by comparing them on the same measure once flight-hour data is added.
4. **Price in higher risk for business and executive flying.** These purposes have above-average fatal shares, so they need stronger safety management, not less.
5. **Next step:** combine this data with FAA fleet and flight-hour figures to compare true accident *rates* by make and model before signing a purchase.

## Tableau dashboards

- [Dashboard 1: Strategic Procurement Insights](https://public.tableau.com/app/profile/doreen.wathimu/viz/AviationRiskDashboard1byDoreenWathimu/AviationRiskAssessmentData-DrivenInsightsforStrategicProcument?publish=yes)
- [Dashboard 2: Advanced Insights](https://public.tableau.com/app/profile/doreen.wathimu/viz/AviationRiskDashboard2byDoreenWathimu/AviationRiskAssessmentData-DrivenInsightsforStrategicProcument2?publish=yes)

## Repository structure

```
├── data/
│   ├── raw/Aviation_Data.csv                  # NTSB source data
│   └── processed/                             # cleaned CSV and XLSX, and the Tableau extract
├── images/                                    # charts used in this README
├── notebooks/
│   └── aviation_risk_analysis.ipynb           # cleaning, analysis and charts
├── reports/                                   # presentation decks and notebook PDF export
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook aviation_risk_analysis.ipynb
```

Charts are made with Altair and saved as static images through `vl-convert-python`, so they display on GitHub.

## Author

**Doreen Wathimu Gitari**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/doreen-wathimu/) · [GitHub](https://github.com/Love-Reen) · [wathimugitari@gmail.com](mailto:wathimugitari@gmail.com)
