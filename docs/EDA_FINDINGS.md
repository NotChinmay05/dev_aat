# EDA Findings: Combined PLFS Data

## 1. What was kept and changed from the Kaggle notebook

The source notebook was read cell by cell. Its imports, dataset groups, national trend, state ranking/hotspots, gender, rural/urban, age/youth, education, economic correlation/regression, lagged unemployment, inflation, demographic gaps, heatmap and validation sections were retained where applicable.

Changes in `notebooks/03_eda_and_statistical_analysis.ipynb`:

- Replaced Kaggle absolute paths with notebook-relative paths to `data/combined/`.
- Added the ordered `PLFS_Year_Reference.csv` year order and a visible break marker between 2023-24 and 2024.
- Verified coverage from the data: 2024 includes rural and urban observations, and 2025 is a full sample with both sectors; the earlier rural-only/partial-extract assumption was corrected.
- Extended all time series through 2025 and flagged 2024-25 as a period/design break.
- Added the like-for-like rural trend, graduate-focused education analysis, state heatmap, state rankings, 2023-24-to-2025 comparison, explicit statistical tests, and COVID-period association.
- Restricted economic analyses to rows with economic values and printed the usable row count.
- Replaced the source notebook's undefined youth-gap reference with available state gender and rural-urban gap datasets.

## 2. Figures saved

All 14 PNG figures are in `outputs/figures/`.

| File | What it shows |
|---|---|
| `national_indicators_trend.png` | National LFPR, WPR and UR through 2025 |
| `gender_unemployment_trend.png` | Male and female UR trends |
| `gender_unemployment_gap.png` | Female UR minus male UR |
| `rural_urban_unemployment_trend.png` | Rural and urban UR trends |
| `rural_like_for_like_trend.png` | Rural-only series across all periods |
| `youth_vs_overall_unemployment.png` | Youth 15-24 UR versus overall UR |
| `education_unemployment_trends.png` | UR by education group |
| `graduate_unemployment_trend.png` | Graduate and Above UR |
| `state_unemployment_heatmap.png` | State/UT UR by period |
| `top_states_2025.png` | Ten highest 2025 State/UT rates |
| `state_gender_gap_2025.png` | Largest 2025 female-minus-male gaps |
| `state_rural_urban_gap_2025.png` | Largest 2025 urban-minus-rural gaps |
| `population_growth_vs_unemployment.png` | Economic-row regression plot |
| `covid_period_association.png` | National UR with 2019-20 and 2020-21 highlighted |

## 3. Key findings

- National UR fell from **5.99%** in 2017-18 to **3.18%** in 2023-24. The combined rows are **3.21%** in 2024 and **3.11%** in 2025.
- In 2025, rural UR was **2.44%** and urban UR was **4.78%**. In 2023-24, the corresponding values were **2.49%** and **5.10%**.
- Youth UR was **13.03%** in 2025, **9.92 percentage points** above the overall 2025 UR of 3.11%.
- Graduate and Above UR was **10.89%** in 2025, compared with **5.02%** for Higher Secondary / Diploma and **2.08%** for Secondary.
- The highest 2025 State/UT UR was **9.98%** in Andaman & Nicobar Islands; the lowest was **0.95%** in Gujarat.
- The largest 2025 female-minus-male gap was **12.12 points** in Chandigarh. The largest urban-minus-rural gap was **10.75 points** in Arunachal Pradesh.
- Economic correlations used **228** rows because 2024-25 economic columns are null. Correlation with UR was **-0.034** for GSDP Growth, **0.121** for PCNSDP and **-0.073** for Population Growth.
- In the consistent 2017-18 to 2023-24 national series, the linear UR slope was **-0.514 percentage points per period**. The COVID-period mean UR for 2019-20 and 2020-21 was **4.50%**, versus **4.43%** for the other five consistent periods. This is an association, not proof of causation.

## 4. Limitations

- 2017-18 through 2023-24 are July-June periods; 2024 and 2025 are calendar years.
- 2025 uses the new/revamped survey design, so the 2023-24-to-2025 comparison includes a design break.
- The actual combined data shows full 2024 rural and urban coverage and a full 2025 sample. This contradicts the earlier rural-only/partial-extract assumption, but the new weights remain provisional.
- Economic columns are unavailable for 2024-25, so economic results do not cover the full nine-period series.
- `Sample_Size` is not treated as a time-trend variable because survey design and sample counts differ.
- State rankings are descriptive; they do not measure absolute numbers of unemployed people or establish causes.

## 5. Still missing for the project

- A comparable United States comparison.
- The 2016 gap identified in the project plan.
