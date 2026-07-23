# Bridge Condition Predictive Analytics

Predictive linear regression modeling and an interactive Power BI dashboard forecasting structural condition trends across **5,053 Ontario bridge structures**, using 20+ years of historical inspection data.

## Overview

Ontario's Ministry of Transportation inspects and tracks the structural condition of thousands of bridges over time. This project explores whether individual, structure-level trend modeling can provide more accurate and actionable forecasting than a single province-wide assumption — and whether that modeling can be made accessible to non-technical decision-makers through an interactive dashboard.

## Data Source

- **Ontario Data Catalogue** — public historical structural condition records, 2000–2020, covering 5,053 bridge structures across Ontario.
- `data/bridge_condition_open_data_2020_raw.csv` — original source data as pulled from the Ontario Data Catalogue.
- `data/bridge_condition_cleaned.csv` — cleaned dataset after resolving inconsistent inspection intervals and missing-year records (see notebook for full cleaning logic).


## Tech Stack

- **Python** — pandas (data cleaning/pipeline), scikit-learn (regression modeling)
- **Power BI** — dashboard, geographic visualization, What-If forecasting slider
- **SQL** — data querying and relational structuring

## Approach

1. **Data cleaning (Python / pandas)**
   Sourced and cleaned 20+ years of inspection records, resolving inconsistent inspection intervals and missing-year gaps to build a coherent per-structure time series.

2. **Modeling (Python / scikit-learn)**
   Applied linear regression independently to each of the 4,800+ structures with sufficient historical coverage, calculating:
   - A degradation/improvement rate per structure
   - An R² confidence score per structure, to flag how reliable each individual trend estimate is

3. **Key finding**
   Average condition trends are *not* strictly linear declines — major rehabilitation events reset individual structures' scores upward. A single province-wide linear assumption misrepresents structures affected by rehabilitation. The model reflects this transparently through structure-level R² scoring rather than treating all structures identically.

4. **Visualization (Power BI)**
   Built an interactive dashboard featuring:
   - A geographic map with condition-based color coding
   - Regional filtering
   - A custom **What-If Parameter** that projects future average condition using each structure's *own* calculated trend, rather than a single fixed assumption

## Repository Structure

```
bridge-condition-predictive-analytics/
├── data/
│   ├── bridge_condition_open_data_2020_raw.csv
│   └── bridge_condition_cleaned.csv
├── notebooks/
│   └── Project.ipynb
├── dashboard/
│   ├── Project_Dashboard.pbix
│   └── Dashboard_Screenshot.png
└── README.md
```

## Dashboard Preview

![Dashboard view](dashboard/Dashboard_Screenshot.png)

## Author

**Vithunkrishna Sitharthan**
Portfolio project, 2026
