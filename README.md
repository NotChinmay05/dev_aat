# Graduate and Youth Unemployment in India: PLFS Data Exploration and Visualization (2017-2025)

Course: Data Exploration and Visualization

## 1. Overview

This project explores employment and unemployment trends in India using the Periodic Labour Force Survey (PLFS).
It covers July-June survey years from 2017-18 to 2023-24 and calendar years 2024 and 2025.
This stage prepares clean datasets and explores trends by gender, rural/urban sector, age group, education and State/UT.
The larger project goal is a future comparison of India and the United States over about ten years.

## 2. Data

| Dataset | Period | Description |
|---|---|---|
| PLFS category datasets | 2017-18 to 2023-24 | Annual indicators for July-June survey years. |
| PLFS 2024 microdata | Calendar year 2024 | Person-level PLFS data prepared from the MoSPI microdata portal at microdata.gov.in. |
| PLFS 2025 microdata | Calendar year 2025 | Person-level PLFS data prepared from the MoSPI microdata portal at microdata.gov.in. |

The 2024-25 microdata was cleaned, converted into the same eight category datasets, and combined with the earlier years in [data/combined/](data/combined/).

## 3. Project structure

```text
data/processed/                         # Cleaned 2024 and 2025 outputs
├── PLFS_Master_2024.csv                # Cleaned 2024 person-level master
├── PLFS_Master_2025.csv                # Cleaned 2025 person-level master
├── PLFS_Master_2024_2025.csv           # Combined new-year master
├── PLFS_Cleaning_Log_2024_2025.csv     # Row counts for cleaning steps
├── PLFS_National_Indicators_2024_2025.csv
├── PLFS_Gender_Indicators_2024_2025.csv
├── PLFS_Rural_Urban_Indicators_2024_2025.csv
├── PLFS_Age_Group_Indicators_2024_2025.csv
├── PLFS_Education_Indicators_2024_2025.csv
├── PLFS_State_Year_Indicators_2024_2025.csv
├── PLFS_State_Gender_Gap_2024_2025.csv
└── PLFS_State_Rural_Urban_Gap_2024_2025.csv

data/combined/                         # Full 2017-18 to 2025 analysis files
├── PLFS_National_Indicators.csv
├── PLFS_Gender_Indicators.csv
├── PLFS_Rural_Urban_Indicators.csv
├── PLFS_Age_Group_Indicators.csv
├── PLFS_Education_Indicators.csv
├── PLFS_State_Year_Indicators.csv
├── PLFS_State_Gender_Gap.csv
├── PLFS_State_Rural_Urban_Gap.csv
├── Unemployment_Master_Dataset.csv
└── PLFS_Year_Reference.csv             # Period, design and coverage labels

notebooks/                              # Reproducible preparation and analysis
├── 01_data_acquisition_and_preparation.ipynb
├── 02_data_preparation_code_only.ipynb
└── 03_eda_and_statistical_analysis.ipynb

outputs/figures/                        # Saved analysis charts
├── national_indicators_trend.png
├── graduate_unemployment_trend.png
├── youth_vs_overall_unemployment.png
├── rural_urban_unemployment_trend.png
├── state_unemployment_heatmap.png
└── ...
```

## 4. Steps performed

1. **Data acquisition:** Used PLFS person-level files for 2024 and 2025 from the MoSPI microdata portal at microdata.gov.in.
2. **Data audit:** Checked shapes, columns, nulls, duplicates, code coverage, states, sectors, quarters and years.
3. **Cleaning:** Stripped text fields, converted numeric fields, removed exact duplicates, kept people aged 15+, and dropped rows only when key fields were missing.
4. **Master datasets:** Created cleaned 2024 and 2025 masters with 318,344 and 891,266 rows. The combined new-year master has 1,209,610 rows.
5. **Category datasets:** Created National, Gender, Rural/Urban, Age Group, Education, State-Year, State Gender Gap and State Rural-Urban Gap datasets.
6. **Combination:** Appended the new indicators to the 2017-18 to 2023-24 series in `data/combined/`, with a year file marking the period and survey-design break.
7. **EDA and statistics:** Used trend plots, bar charts, state rankings, a heatmap, correlations, regression, lag analysis, normality testing, t-tests, ANOVA and a COVID-period comparison.

The three notebooks are:

- `01_data_acquisition_and_preparation.ipynb` — reads, audits, cleans and exports the 2024-25 datasets.
- `02_data_preparation_code_only.ipynb` — provides the preparation workflow in code-only form.
- `03_eda_and_statistical_analysis.ipynb` — explores the combined datasets and saves the figures.

## 5. Key findings

**National trend.** National unemployment fell from 5.99% in 2017-18 to 3.18% in 2023-24. It was 3.21% in 2024 and 3.11% in 2025.

![National LFPR, WPR and unemployment trend](outputs/figures/national_indicators_trend.png)

**Rural and urban difference.** In 2025, rural unemployment was 2.44% and urban unemployment was 4.78%. In 2023-24, the values were 2.49% and 5.10%.

![Rural and urban unemployment trend](outputs/figures/rural_urban_unemployment_trend.png)

**Gender gap.** In 2025, female unemployment was 3.09% and male unemployment was 3.13%. The female-minus-male gap was therefore -0.04 percentage points.

![Gender unemployment gap](outputs/figures/gender_unemployment_gap.png)

**Youth unemployment.** Youth unemployment for ages 15-24 was 13.03% in 2025. This was 9.92 percentage points above the overall 2025 rate of 3.11%.

![Youth versus overall unemployment](outputs/figures/youth_vs_overall_unemployment.png)

**Graduate unemployment.** The 2025 unemployment rate for Graduate and Above was 10.89%, compared with 5.02% for Higher Secondary / Diploma and 2.08% for Secondary.

![Graduate unemployment trend](outputs/figures/graduate_unemployment_trend.png)

**State variation.** In 2025, Andaman & Nicobar Islands had the highest State/UT unemployment rate at 9.98%. Gujarat had the lowest at 0.95%.

![State unemployment heatmap](outputs/figures/state_unemployment_heatmap.png)

## 6. Limitations

- 2017-18 to 2023-24 are July-June survey years; 2024 and 2025 are calendar years.
- 2025 uses a new/revamped survey design, so comparisons across the break need care.
- The actual 2024 data includes rural and urban observations, and the actual 2025 data is a full sample. They are not rural-only or partial extracts.
- Survey weights for the new years are provisional.
- Economic columns are missing for 2024-25, so economic analysis uses earlier rows with available values.

The 2024-25 results should be read with these limits in mind.

## 7. How to run

Install the libraries used by the notebooks:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Run the notebooks in this order:

```text
1. notebooks/01_data_acquisition_and_preparation.ipynb
2. notebooks/02_data_preparation_code_only.ipynb
3. notebooks/03_eda_and_statistical_analysis.ipynb
```

The data-preparation notebooks need the downloaded PLFS microdata files, which are not included in this repository. The analysis notebook runs directly on the files in `data/combined/`.
