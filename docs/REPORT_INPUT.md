# Report input: PLFS unemployment analysis

This file is verified source material for the university report. It is not the final report. Numeric statements have a source note immediately after the relevant fact or table.

## 1. Abstract material

- The project prepares and analyses Indian employment and unemployment indicators from PLFS data for 2017-18 to 2025. The earlier periods are July-June survey years; 2024 and 2025 are calendar years. (source: `data/combined/PLFS_Year_Reference.csv`)
- The 2024 raw person file has 415,549 rows and 140 columns; the 2025 raw person file has 1,148,634 rows and 153 columns. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Raw file audit”; `cperv1_2024.csv`; `cperv1_2025.csv`)
- The cleaned 15+ masters contain 318,344 rows for 2024 and 891,266 rows for 2025; the combined new-year master contains 1,209,610 rows. (source: `data/processed/PLFS_Master_2024.csv`; `data/processed/PLFS_Master_2025.csv`; `data/processed/PLFS_Master_2024_2025.csv`)
- The analysis uses pandas, NumPy, Matplotlib, Seaborn and SciPy for cleaning, aggregation, visualisation, correlations, regression, normality testing, t-tests, ANOVA and trend tests. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`; `notebooks/02_data_preparation_code_only.ipynb`; `notebooks/03_eda_and_statistical_analysis.ipynb`)
- National unemployment fell from 5.99% in 2017-18 to 3.18% in 2023-24; the combined values are 3.21% in 2024 and 3.11% in 2025. (source: `data/combined/PLFS_National_Indicators.csv`)
- Youth unemployment was 13.03% in 2025, compared with national unemployment of 3.11%; the gap was 9.92 percentage points. (source: `data/combined/PLFS_Age_Group_Indicators.csv`; `data/combined/PLFS_National_Indicators.csv`)
- Graduate and Above unemployment was 10.89% in 2025, compared with 5.02% for Higher Secondary / Diploma and 2.08% for Secondary. (source: `data/combined/PLFS_Education_Indicators.csv`)
- The main conclusion is descriptive: youth and graduates have higher measured unemployment than the overall rate, urban unemployment is higher than rural unemployment, and state outcomes vary widely. The 2024-25 values must be read with the period/design break and provisional-weight caveats below. (source: `data/combined/PLFS_Rural_Urban_Indicators.csv`; `data/combined/PLFS_State_Year_Indicators.csv`; `data/combined/PLFS_Year_Reference.csv`)

## 2. Introduction material

- Period covered: 2017-18, 2018-19, 2019-20, 2020-21, 2021-22, 2022-23 and 2023-24 are July-June survey years; 2024 and 2025 are January-December calendar years. (source: `data/combined/PLFS_Year_Reference.csv`)
- LFPR is the share of the 15+ population that is employed or unemployed. WPR is the share of the 15+ population that is employed. Unemployment rate is unemployed divided by the labour force, multiplied by 100. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Indicator definitions”; `data/combined/PLFS_National_Indicators.csv`)
- Employment status uses usual status based on principal status plus subsidiary status. Principal codes 11, 12, 21, 31, 41 and 51 are employed; principal 81/82 is unemployed unless subsidiary work makes the person employed. (source: `PROJECT.md`; `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Derived status variables”)
- The groups compared are gender, rural/urban residence, age group, education group and State/UT. The analysis also uses state gender gaps and state urban-rural gaps. (source: `data/combined/PLFS_Gender_Indicators.csv`; `data/combined/PLFS_Rural_Urban_Indicators.csv`; `data/combined/PLFS_Age_Group_Indicators.csv`; `data/combined/PLFS_Education_Indicators.csv`; gap files)
- The graduate/youth angle matters because 2025 youth unemployment was 13.03% and Graduate and Above unemployment was 10.89%, both well above the national rate of 3.11%. (source: `data/combined/PLFS_Age_Group_Indicators.csv`; `data/combined/PLFS_Education_Indicators.csv`; `data/combined/PLFS_National_Indicators.csv`)

## 3. Problem statement material

The analysis investigates how unemployment, LFPR and WPR changed over the PLFS periods and how outcomes differ by gender, rural/urban residence, age, education and State/UT. It gives special attention to youth and graduate unemployment and measures state-level gender and urban-rural gaps. It also checks associations with available economic variables, lagged unemployment and the 2019-20 to 2020-21 COVID-period comparison. (source: `notebooks/03_eda_and_statistical_analysis.ipynb`, sections “National PLFS indicators”, “Education analysis”, “Correlations and statistical tests” and “COVID-19 period association”)

## 4. Objectives (exactly 10)

| No. | Objective | Where answered | Answer in one sentence with numbers |
|---:|---|---|---|
| 1 | Measure the national LFPR, WPR and unemployment trend. | `PLFS_National_Indicators.csv`; `national_indicators_trend.png` | National unemployment fell from 5.99% in 2017-18 to 3.18% in 2023-24 and was 3.11% in 2025. |
| 2 | Compare male and female unemployment. | `gender_unemployment_trend.png`; `gender_unemployment_gap.png` | In 2025 female UR was 3.09% and male UR was 3.13%, giving a -0.04-point female-minus-male gap. |
| 3 | Compare rural and urban unemployment. | `rural_urban_unemployment_trend.png`; `rural_like_for_like_trend.png` | In 2025 rural UR was 2.44% and urban UR was 4.78%. |
| 4 | Measure youth unemployment against the overall rate. | `youth_vs_overall_unemployment.png` | Youth UR was 13.03% in 2025, 9.92 points above the overall 3.11%. |
| 5 | Measure education-group unemployment, especially graduates. | `education_unemployment_trends.png`; `graduate_unemployment_trend.png` | Graduate and Above UR was 10.89% in 2025, higher than Higher Secondary / Diploma at 5.02%. |
| 6 | Identify state variation and rankings. | `state_unemployment_heatmap.png`; `top_states_2025.png` | In 2025 Andaman & Nicobar Islands was highest at 9.98% and Gujarat was lowest at 0.95%. |
| 7 | Measure state gender and urban-rural gaps. | `PLFS_State_Gender_Gap.csv`; `PLFS_State_Rural_Urban_Gap.csv` | In 2025 Chandigarh had the largest female-minus-male gap at 12.12 points, while Arunachal Pradesh had the largest urban-rural gap at 10.75 points. |
| 8 | Examine relationships and correlations. | `population_growth_vs_unemployment.png`; correlation output in notebook | On 228 usable economic rows, UR correlations were -0.034 with GSDP Growth, 0.121 with PCNSDP and -0.073 with Population Growth. |
| 9 | Compare the COVID-period observations with other consistent years. | `covid_period_association.png` | Mean national UR was 4.50% in 2019-20 and 2020-21, versus 4.43% in the other five 2017-18 to 2023-24 periods. |
| 10 | Use visualisations to reveal demographic and geographic patterns. | all listed figures; `03_eda_and_statistical_analysis.ipynb` | The charts show a declining national rate, persistently higher youth and graduate rates, higher urban than rural UR, and wide State/UT variation. |

Every result involving 2024 or 2025 uses calendar-year rows and must be separated from the July-June series; 2024 is marked old design, 2025 new design, and the new-year weights are provisional. The data checks show 2024 has both rural and urban observations and 2025 is a full sample, so “rural-only 2024” and “partial 2025” are not supported by these files. (source: `data/combined/PLFS_Year_Reference.csv`; `data/combined/PLFS_Rural_Urban_Indicators.csv`; `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Coverage findings”)

## 5. Dataset description and data acquisition

### 5a. Raw files used

| File name | Level | Period | Rows | Columns | Note |
|---|---|---|---:|---:|---|
| `cperv1_2024.csv` | Person | CY2024 | 415,549 | 140 | Person-level file used for the 2024 master. |
| `cperv1_2025.csv` | Person | CY2025 | 1,148,634 | 153 | Person-level file used for the 2025 master. |
| 2024 household-level file | Household | CY2024 | NOT FOUND | NOT FOUND | No household-level file is present in the project files; it was not used. |
| 2025 household-level file | Household | CY2025 | NOT FOUND | NOT FOUND | No household-level file is present in the project files; it was not used. |

The person-file row counts are data rows; the raw files have one additional header line. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Raw file audit”; direct checks of `cperv1_2024.csv` and `cperv1_2025.csv`)

### 5b. Dataset name and source

The 2024 and 2025 inputs are PLFS unit-level person microdata from the official PLFS source published by MoSPI, Government of India: [PLFS_OFFICIAL_LINK]. The earlier inputs are PLFS-based category datasets for 2017-18 to 2023-24 (July-June survey years), derived from PLFS unit-level microdata. The project files name an official 2024 PLFS press note and a 2025 PLFS annual report, but do not provide their exact titles or URLs: **NOT FOUND**; look in the official PLFS publication catalogue linked by [PLFS_OFFICIAL_LINK]. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`, sections “Data description” and “Validation against published benchmarks”; `docs/PREPARATION_STEPS.md`)

### 5c. Why these datasets were selected

The person-level files contain age, sex, residence sector, education, principal status, subsidiary status and survey multipliers needed for labour-market indicators. Household-level files were not needed because the indicators are person outcomes and no household file was available in the project files. The category files make the earlier and new periods available in consistent indicator schemas for comparison. (source: `PROJECT.md`; `docs/PREPARATION_STEPS.md`; combined CSV headers)

### 5d. Rows and columns

| File | Rows | Columns |
|---|---:|---:|
| `data/processed/PLFS_Master_2024.csv` | 318,344 | 26 |
| `data/processed/PLFS_Master_2025.csv` | 891,266 | 26 |
| `data/processed/PLFS_Master_2024_2025.csv` | 1,209,610 | 26 |
| `data/processed/PLFS_National_Indicators_2024_2025.csv` | 2 | 5 |
| `data/processed/PLFS_Gender_Indicators_2024_2025.csv` | 6 | 6 |
| `data/processed/PLFS_Rural_Urban_Indicators_2024_2025.csv` | 4 | 6 |
| `data/processed/PLFS_Age_Group_Indicators_2024_2025.csv` | 10 | 6 |
| `data/processed/PLFS_Education_Indicators_2024_2025.csv` | 14 | 6 |
| `data/processed/PLFS_State_Year_Indicators_2024_2025.csv` | 72 | 6 |
| `data/processed/PLFS_State_Gender_Gap_2024_2025.csv` | 72 | 5 |
| `data/processed/PLFS_State_Rural_Urban_Gap_2024_2025.csv` | 72 | 5 |
| `data/processed/PLFS_Cleaning_Log_2024_2025.csv` | 14 | 5 |
| `data/combined/PLFS_National_Indicators.csv` | 9 | 6 |
| `data/combined/PLFS_Gender_Indicators.csv` | 27 | 6 |
| `data/combined/PLFS_Rural_Urban_Indicators.csv` | 18 | 6 |
| `data/combined/PLFS_Age_Group_Indicators.csv` | 45 | 6 |
| `data/combined/PLFS_Education_Indicators.csv` | 63 | 6 |
| `data/combined/PLFS_State_Year_Indicators.csv` | 324 | 6 |
| `data/combined/PLFS_State_Gender_Gap.csv` | 324 | 5 |
| `data/combined/PLFS_State_Rural_Urban_Gap.csv` | 324 | 5 |
| `data/combined/Unemployment_Master_Dataset.csv` | 324 | 16 |
| `data/combined/PLFS_Year_Reference.csv` | 9 | 5 |

(source: direct CSV shape and header checks for every file listed)

### 5e. Attribute descriptions

Pandas dtypes below are those returned when the CSVs were read by the analysis notebook. Category files share the columns listed first. The master table then describes its additional columns fully.

#### Shared category columns

| Dataset columns | Data type | Type category | Meaning | Example |
|---|---|---|---|---|
| `PLFS_Year` | object/string | Identifier/ordered categorical | Survey period label. | `2025` |
| `LFPR` | float64 | Numerical | Labour force participation rate, percent. | `59.27` |
| `WPR` | float64 | Numerical | Worker population ratio, percent. | `57.43` |
| `UR` or `Unemployment_Rate` | float64 | Numerical | Unemployment rate, percent. | `3.11` |
| `Sample_Size` | int64 | Numerical | Unweighted row count used for the indicator. | `891266` |
| `Gender` | object/string | Categorical | Male, Female or Transgender. | `Female` |
| `Residence_Sector` | object/string | Categorical | Rural or Urban. | `Rural` |
| `Age_Group` | object/string | Ordinal categorical | Five age bands from 15-24 to 60+. | `15-24 Youth` |
| `Education_Group` | object/string | Ordinal categorical | Seven education groups. | `Graduate and Above` |
| `State` | object/string | Identifier/categorical | State or Union Territory name. | `Gujarat` |

The national file also has `Expected_WPR` and `Difference`, both float64 numerical columns used to check the identity between LFPR, WPR and UR. Gap files contain `Female_UR`, `Male_UR`, `Gender_UR_Gap`, `Rural_UR`, `Urban_UR` and `Urban_Rural_UR_Gap`, all float64 numerical columns. (source: combined CSV dtypes and headers)

#### Combined master columns

| Column | Data type | Type category | Meaning | Example |
|---|---|---|---|---|
| `State` | object | Identifier/categorical | State/UT label. | `Andhra Pradesh` |
| `PLFS_Year` | object | Identifier/ordered categorical | Period label. | `2024` |
| `LFPR`, `WPR`, `Unemployment_Rate` | float64 | Numerical | State-period labour indicators in percent. | `58.08` |
| `Sample_Size` | int64 | Numerical | Unweighted indicator row count. | `11124` |
| `GSDP_Constant`, `GSDP_Growth`, `PCNSDP`, `Population_000`, `Population_Growth`, `December_YoY_Inflation` | float64 | Numerical | External economic variables; unavailable for some years, including all 2024-25 rows. | `NaN` in 2025 |
| `Year_Order` | int64 | Ordinal/numerical | Numeric first year used for ordering. | `2025` |
| `Lagged_Unemployment_Rate` | float64 | Numerical | Previous-period State/UT unemployment rate. | `3.18` |
| `Core_Data_Available`, `Extended_Data_Available` | bool | Categorical flag | Availability flags for economic modelling inputs. | `False` |

(source: `data/combined/Unemployment_Master_Dataset.csv`, direct dtype and header check)

#### Cleaned person-master columns

The cleaned masters contain 26 columns. `PLFS_Year`, `Period_Type`, `Design`, `Quarter`, `Visit`, `State`, `Residence_Sector`, `Gender`, `Age_Group`, `Education_Group` and `Weight_Status` are object/string columns; `Month` and `Subsidiary_Status` are float64 when missing values are present; the remaining code, age, status, multiplier and count fields are integer or float numeric columns. (source: `data/processed/PLFS_Master_2024.csv`; `data/processed/PLFS_Master_2025.csv`)

| Column | Meaning | Example |
|---|---|---|
| `PLFS_Year`, `Period_Type`, `Design` | Year, calendar-period label and old/new design label. | `2025`, `CY`, `new` |
| `Quarter`, `Month`, `Visit` | Survey quarter, month where supplied, and visit. | `Q1`, `1`, `V1` |
| `State_Code`, `State` | NSS State/UT code and mapped name. | `19`, `West Bengal` |
| `Sector_Code`, `Residence_Sector` | Residence sector code and label. | `1`, `Rural` |
| `Sex_Code`, `Gender` | Sex code and label. | `2`, `Female` |
| `Age`, `Age_Group` | Completed age and derived age band. | `23`, `15-24 Youth` |
| `Education_Code`, `Education_Group`, `Education_Years` | Education code, seven-group label and source education measure. | `12`, `Graduate and Above`, `12` |
| `Principal_Status`, `Subsidiary_Status` | Usual principal and subsidiary activity status. | `93`, blank |
| `Employed`, `Unemployed` | Derived 0/1 usual-status flags. | `0`, `0` |
| `Multiplier`, `NSS_Count`, `NSC_Count` | Raw weighting inputs retained from the source. | `119669`, blank, `12` |
| `Weight`, `Weight_Status` | Provisional analysis weight and warning label. | `1196.69`, `PROVISIONAL` |

### 5f. Time period covered by each dataset

The processed masters and processed category files cover 2024 and 2025. The combined category files and combined State/UT master cover 2017-18 through 2025. `PLFS_Year_Reference.csv` contains nine period rows and identifies the first seven as FY Jul-Jun, 2024 as CY Jan-Dec old design, and 2025 as CY Jan-Dec new design. (source: `data/processed/*.csv`; `data/combined/PLFS_Year_Reference.csv`)

### 5g. Data collection methodology

- The project files document person-level PLFS microdata, a 15+ analysis population, usual-status employment classification, survey quarters/months, first/revisit visit fields, and old versus revamped design labels. (source: `PROJECT.md`; `docs/PREPARATION_STEPS.md`; cleaned master columns)
- 2024 has quarter labels Q3, Q4, Q5 and Q6 and no month column. 2025 has Q1-Q4 and months 1-12. (source: `data/processed/PLFS_Master_2024.csv`; `data/processed/PLFS_Master_2025.csv`)
- Rotation of households, detailed sampling-frame design, exact sample selection, response rates and current weekly status methodology are **NOT FOUND** in the project files. These should be obtained from the official PLFS documentation at [PLFS_OFFICIAL_LINK].
- The headline indicators use usual status (principal plus subsidiary), not a current-week-only classification. (source: `PROJECT.md`; `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Derived status variables”)

### 5h. Limitations and reliability

- Coverage: the verified 2024 person file has 415,549 rows and both rural and urban sectors; the verified 2025 file has 1,148,634 rows, both sectors, all 12 months and 36 State/UT codes. The notebook records these as the full official person samples, so each file represents 100% of the stated official person-sample row count; the files do not support the earlier “rural-only 2024” or “partial 2025” description. (source: raw-file audit in `notebooks/01_data_acquisition_and_preparation.ipynb`; direct raw checks)
- The 2024 cleaned 15+ count is 318,344 and the 2025 cleaned 15+ count is 891,266. (source: `data/processed/PLFS_Master_2024.csv`; `data/processed/PLFS_Master_2025.csv`)
- Series break: 2017-18 to 2023-24 are July-June and old-design periods; 2024 is calendar-year old design; 2025 is calendar-year new design. (source: `data/combined/PLFS_Year_Reference.csv`)
- Weights are provisional. The formulas reproduce headline rates closely but are not official calibrated population weights; absolute population totals must not be inferred from them. (source: `PROJECT.md`; `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Validation against published benchmarks”)
- Education mapping was a hypothesis checked against median education values. The medians increase by code, but 2025 `grade` is highest class/grade passed rather than the same total-years concept used in 2024. (source: `docs/PREPARATION_STEPS.md`; education median check below)
- Economic columns are missing for all 72 2024-25 State-Year rows in the combined master. (source: `data/combined/Unemployment_Master_Dataset.csv`)
- Any comparison involving 2024 or 2025 must therefore state the calendar-year/design break and provisional weights; the verified sector coverage is both rural and urban for both years. (source: `data/combined/PLFS_Year_Reference.csv`; `data/combined/PLFS_Rural_Urban_Indicators.csv`)

## 6. Tools and technologies

| Tool/library | Verified version | Purpose |
|---|---:|---|
| Python | 3.11.9 | Notebook execution and analysis. |
| pandas | 3.1.1 | CSV loading, cleaning, grouping and summaries. |
| NumPy | 2.4.6 | Numeric arrays and trend calculations. |
| Matplotlib | 3.11.2 | Static charts and PNG export. |
| Seaborn | 0.13.2 | Statistical plots and heatmaps. |
| SciPy | 1.17.1 | Correlations, regression, Shapiro test, t-tests, ANOVA and Spearman trend tests. |
| IPython | 9.19.1 | Notebook display helpers. |
| pathlib | Python standard library | Relative file paths and output folders. |
| io | Python standard library | In-memory text handling in the code-only preparation notebook. |
| Jupyter | package family installed; individual command version not reported | Notebook execution environment. |
| Editor/environment | NOT FOUND | No editor is identified in the project files. |

(source: imports in the three notebooks; verified environment checks; `jupyter --version`)

## 7. Data preprocessing and preparation

### Missing values

The raw files were read as text, blanks became missing values, and only key fields were used for required-row removal. The subsidiary-status field was not used in a blanket missing-value drop because blank subsidiary status is normal for people without subsidiary activity. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`, section “Cleaning function”)

| Check | 2024 | 2025 |
|---|---:|---:|
| Raw missing subsidiary status | 366,731 | 1,032,081 |
| Cleaned missing subsidiary status | 269,706 | 774,904 |
| Cleaned missing key fields used for dropping | 0 removed | 0 removed |
| Cleaned missing education years | 0 | 286 |
| Cleaned missing month | 318,344 | 0 |
| Cleaned missing NSS count | 0 | 891,266 |

(source: direct raw key-null check; `data/processed/PLFS_Master_2024.csv`; `data/processed/PLFS_Master_2025.csv`)

Code teaching point:

```python
key_fields = ["Sector_Code", "State_Code", "Sex_Code",
              "Age", "Principal_Status", "Multiplier"]
df = df.dropna(subset=key_fields)
```

Real output: zero rows were removed for missing key fields in both years. (source: `data/processed/PLFS_Cleaning_Log_2024_2025.csv`)

### Duplicate records

Exact duplicate full records were checked before cleaning. There were 0 duplicates in 2024 and 0 in 2025, so no rows were removed for this step. (source: `data/processed/PLFS_Cleaning_Log_2024_2025.csv`)

```python
before = len(df)
df = df.drop_duplicates()
removed = before - len(df)
```

Real output: 2024 remained 415,549 rows and 2025 remained 1,148,634 rows. (source: `data/processed/PLFS_Cleaning_Log_2024_2025.csv`)

### Inconsistent entries and data types

Whitespace was stripped, blank strings were converted to missing values, numeric fields were converted with coercion, and 2024 long column names were mapped to 2025 short names. Zero-padded codes such as `08` were interpreted numerically for analysis; state labels were mapped using NSS codes. All 36 State/UT codes in each year were mapped. (source: `notebooks/01_data_acquisition_and_preparation.ipynb`, sections “Column mapping”, “State mapping” and “Cleaning function”)

```python
df.columns = [c.strip().lower() for c in df.columns]
df = df.replace(r"^\s*$", np.nan, regex=True)
df[numeric_columns] = df[numeric_columns].apply(pd.to_numeric, errors="coerce")
```

Real output: cleaned master files have 26 columns; no unmapped state code was reported. (source: `data/processed/PLFS_Master_2024.csv`; `data/processed/PLFS_Master_2025.csv`; notebook state-map output)

### Outliers

Outlier handling was not used to delete observations because ages above 100 are retained as part of the survey sample and large weights may reflect survey design. A supplementary IQR check was run for the key person-level numeric fields:

| Year | Variable | IQR outlier count | Decision |
|---:|---|---:|---|
| 2024 | Age | 330 | Retain; ages range from 15 to 112 and were not judged invalid. |
| 2024 | Education_Years | 18 | Retain; the value is a source education measure. |
| 2024 | Weight | 25,706 | Retain; weights are design-related and provisional. |
| 2025 | Age | 2,060 | Retain; ages range from 15 to 117 and were not judged invalid. |
| 2025 | Education_Years | 0 | No IQR outliers. |
| 2025 | Weight | 66,522 | Retain; weights are design-related and provisional. |

SUPPLEMENTARY (not in the notebooks). Recommendation: investigate unusual records in a later quality study, but do not remove them solely from an IQR rule. (source: supplementary IQR check run on the processed masters)

### Invalid values

| Validation | 2024 result | 2025 result |
|---|---:|---:|
| Invalid sex code outside 1, 2, 3 | 0 | 0 |
| Invalid sector code outside 1, 2 | 0 | 0 |
| Age below 15 or above 120 after cleaning | 0; range 15-112 | 0; range 15-117 |
| Unmapped State/UT code | 0 | 0 |
| Indicator rate outside 0-100 | 0 in combined indicator files | 0 in combined indicator files |

(source: direct validation of processed masters and combined indicator CSVs; `notebooks/01_data_acquisition_and_preparation.ipynb`)

### Dropping unnecessary columns

The cleaned person masters kept 13 raw analytical fields before derived columns: quarter, month where available, sector, state, sex, age, education code, education-years field, principal status, subsidiary status, multiplier, sample-count fields and visit. The raw files had 140 columns in 2024 and 153 in 2025, so 127 and 140 raw columns respectively were not carried forward. Day-wise activity, industry, occupation, enterprise, earnings, training and expenditure fields were omitted because they were not required for the planned LFPR/WPR/UR and category outputs. (source: raw headers; `docs/PREPARATION_STEPS.md`; cleaned master headers)

### Derived columns and rules

| Derived field | Rule |
|---|---|
| `PLFS_Year` | String year `2024` or `2025`. |
| `Period_Type` | `CY` for both new files. |
| `Design` | `old` for 2024 and `new` for 2025. |
| `State` | NSS code-to-name mapping. |
| `Gender` | 1 Male, 2 Female, 3 Transgender. |
| `Residence_Sector` | 1 Rural, 2 Urban. |
| `Age_Group` | 15-24 Youth; 25-34 Young Adult; 35-44 Mid-Age; 45-59 Mature Working Age; 60+ Older Population. |
| `Education_Group` | Seven groups shown in the mapping table below. |
| `Employed` | 1 if principal status is 11, 12, 21, 31, 41 or 51, or if principal is 81/82 with subsidiary status 11-51. |
| `Unemployed` | 1 if principal status is 81/82 and the person is not employed through subsidiary activity. |
| `Weight` | 2024: `Multiplier/100` when NSS equals NSC, otherwise `Multiplier/200`; 2025: `Multiplier/100`. |
| `Weight_Status` | `PROVISIONAL` for both years. |

(source: `PROJECT.md`; `notebooks/01_data_acquisition_and_preparation.ipynb`, sections “Derived columns” and “Weighting”)

Code teaching point:

```python
employed = principal.isin([11, 12, 21, 31, 41, 51])
sub_work = subsidiary.between(11, 51, inclusive="both")
df["Employed"] = (employed | ((principal >= 81) & sub_work)).astype(int)
df["Unemployed"] = ((principal.isin([81, 82])) & ~df["Employed"].astype(bool)).astype(int)
```

Real output: the combined indicator files contain populated LFPR, WPR and unemployment rates for all 9 periods; weight status is `PROVISIONAL`. (source: `data/combined/PLFS_National_Indicators.csv`; processed master headers)

### Cleaning log

| Step | 2024 rows remaining | 2024 removed | 2025 rows remaining | 2025 removed |
|---|---:|---:|---:|---:|
| Raw rows read | 415,549 | — | 1,148,634 | — |
| Exact duplicate records removed | 415,549 | 0 | 1,148,634 | 0 |
| Keep needed columns | 415,549 | 0 | 1,148,634 | 0 |
| Drop rows missing key fields | 415,549 | 0 | 1,148,634 | 0 |
| Keep age >= 15 | 318,344 | 97,205 | 891,266 | 257,368 |
| Drop invalid sex/sector codes | 318,344 | 0 | 891,266 | 0 |
| Final cleaned rows | 318,344 | 0 | 891,266 | 0 |

(source: `data/processed/PLFS_Cleaning_Log_2024_2025.csv`)

### Label mappings

#### Sex and sector

| Code | Sex label | Sector code | Sector label |
|---:|---|---:|---|
| 1 | Male | 1 | Rural |
| 2 | Female | 2 | Urban |
| 3 | Transgender | — | — |

(source: `PROJECT.md`; processed master value checks)

#### Education code to group

| Education code | Group |
|---:|---|
| 1 | Not Literate |
| 2, 3, 4, 5 | Literate / Below Primary |
| 6 | Primary |
| 7 | Middle |
| 8 | Secondary |
| 10, 11 | Higher Secondary / Diploma |
| 12, 13 | Graduate and Above |

The median education-years check was: 2024 code medians 1=0, 2=0, 3=0, 4=0, 5=3, 6=5, 7=9, 8=10, 10=12, 11=14, 12=15, 13=17; 2025 code medians 1=0, 2=0, 3=0, 4=0, 5=3, 6=5, 7=9, 8=10, 10=12, 11=12, 12=12, 13=12. The broad ordering supports the grouping, but 2025 `grade` is highest grade passed, not the same total-years measure as 2024. (source: supplementary grouped-median check; `docs/PREPARATION_STEPS.md`)

#### Age bins

| Age range | Label |
|---|---|
| 15-24 | 15-24 Youth |
| 25-34 | 25-34 Young Adult |
| 35-44 | 35-44 Mid-Age |
| 45-59 | 45-59 Mature Working Age |
| 60+ | 60+ Older Population |

(source: `PROJECT.md`; processed master `Age_Group` values)

### Before versus after examples

#### 2024 raw person rows: selected fields

| Quarter | Sector | State_UT_Code | Sex | Age | General_Education_Level | Years_Formal_Education | Principal_Status_Code | Subsidiary_Status_Code | Subsample_Multiplier | Visit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Q3 | 1 | 28 | 1 | 35 | 08 | 10 | 31 | 11 | 1204376 | V1 |
| Q3 | 1 | 28 | 2 | 33 | 08 | 10 | 21 | 41 | 1204376 | V1 |
| Q3 | 1 | 28 | 1 | 36 | 10 | 12 | 11 | 11 | 1204376 | V1 |
| Q3 | 1 | 28 | 2 | 34 | 10 | 12 | 31 | 21 | 1204376 | V1 |
| Q3 | 1 | 28 | 2 | 12 | 06 | 6 | 91 | blank | 1204376 | V1 |

(source: first five rows of `cperv1_2024.csv`, read as text)

#### 2024 cleaned master rows: selected fields

| PLFS_Year | Quarter | State | Residence_Sector | Gender | Age | Age_Group | Education_Group | Principal_Status | Subsidiary_Status | Employed | Unemployed | Weight |
|---:|---|---|---|---|---:|---|---|---:|---:|---:|---:|---:|
| 2024 | Q3 | Andhra Pradesh | Rural | Male | 35 | 35-44 Mid-Age | Secondary | 31 | 11 | 1 | 0 | 6021.880 |
| 2024 | Q3 | Andhra Pradesh | Rural | Female | 33 | 25-34 Young Adult | Secondary | 21 | 41 | 1 | 0 | 6021.880 |
| 2024 | Q3 | Andhra Pradesh | Rural | Male | 36 | 35-44 Mid-Age | Higher Secondary / Diploma | 11 | 11 | 1 | 0 | 6021.880 |
| 2024 | Q3 | Andhra Pradesh | Rural | Female | 34 | 25-34 Young Adult | Higher Secondary / Diploma | 31 | 21 | 1 | 0 | 6021.880 |
| 2024 | Q3 | Andhra Pradesh | Rural | Male | 32 | 25-34 Young Adult | Secondary | 11 | 41 | 1 | 0 | 6523.705 |

(source: first five rows of `data/processed/PLFS_Master_2024.csv`)

#### 2025 raw and cleaned summary

The 2025 raw first rows use short fields `qtr`, `sec`, `st`, `sex`, `age`, `gedu_lvl`, `grade`, `pas`, `sas`, `mult` and `visit`; the first five ages are 52, 44, 23, 14 and 49. The cleaned master removes the age-14 record and retains the 15+ records, with 891,266 final rows. (source: first five rows of `cperv1_2025.csv`; `data/processed/PLFS_Master_2025.csv`)

### Implementation screenshot markers

- [SCREENSHOT: 01_data_acquisition_and_preparation.ipynb > Raw file audit > raw shapes, columns and coverage output]
- [SCREENSHOT: 01_data_acquisition_and_preparation.ipynb > Cleaning function > cleaning log for 2024 and 2025]
- [SCREENSHOT: 01_data_acquisition_and_preparation.ipynb > Derived columns and weighting > derived fields and provisional weight output]
- [SCREENSHOT: 01_data_acquisition_and_preparation.ipynb > Validation against published benchmarks > 2024-25 headline comparison]

## 8. EDA, visualisation and interpretation

All figures below were checked for existence and non-blank pixel ranges. Any figure involving 2024 or 2025 uses calendar-year observations rather than July-June observations; 2024 is old design, 2025 is new design, and the weights are provisional. The verified files contain both rural and urban observations in 2024 and 2025, so the rural-only/partial-extract caveat does not apply to these actual files. (source: direct figure checks; `data/combined/PLFS_Year_Reference.csv`; raw-file audit)

### 8.1 Univariate analysis

#### Descriptive statistics

Person-level statistics below use the cleaned 15+ masters separately for 2024 and 2025. `Education_Years` is not conceptually identical across years: 2024 is formal-education years and 2025 is highest grade passed. `Age` and `Education_Years` are person-level variables; LFPR, WPR and UR are combined annual indicator variables.

| Dataset/years | Variable | Count | Mean | Median | Mode | Std | Min | Max |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Master 2024 | Age | 318,344 | 39.28 | 37.00 | 40 | 16.80 | 15 | 112 |
| Master 2024 | Education_Years | 318,344 | 8.32 | 9.00 | 0 | 5.10 | 0 | 25 |
| Master 2025 | Age | 891,266 | 38.83 | 37.00 | 45 | 16.78 | 15 | 117 |
| Master 2025 | Education_Years | 890,980 | 7.92 | 10.00 | 12 | 4.40 | 0 | 12 |

(source: direct descriptive-statistics check of `data/processed/PLFS_Master_2024.csv` and `data/processed/PLFS_Master_2025.csv`; calendar/design/weight caveat above)

Combined category descriptive statistics use all rows in each file, including 2024 and 2025.

| Dataset | Variable | Count | Mean | Median | Mode | Std | Min | Max |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| National, all 9 periods | LFPR | 9 | 55.61 | 55.17 | no unique mode | 3.92 | 49.79 | 60.13 |
| National, all 9 periods | WPR | 9 | 53.33 | 52.94 | no unique mode | 4.36 | 46.81 | 58.22 |
| National, all 9 periods | UR | 9 | 4.16 | 4.05 | 3.11, 3.16, 3.18 | 1.13 | 3.11 | 5.99 |
| Gender, all 9 periods | Unemployment_Rate | 27 | 3.79 | 3.27 | 0.00 | 3.48 | 0.00 | 15.90 |
| Rural/Urban, all 9 periods | Unemployment_Rate | 18 | 4.78 | 5.00 | 2.43, 2.44, 2.49 | 1.79 | 2.43 | 7.75 |
| Age group, all 9 periods | Unemployment_Rate | 45 | 4.74 | 0.74 | 0.09, 0.13 | 6.73 | 0.09 | 24.27 |
| Education group, all 9 periods | Unemployment_Rate | 63 | 4.38 | 2.11 | 1.08, 1.63, 2.52 | 4.79 | 0.16 | 16.50 |
| State-Year, all 9 periods | Unemployment_Rate | 324 | 5.54 | 4.77 | 2.33 | 3.75 | 0.03 | 31.60 |

(source: direct descriptive-statistics check of the six combined indicator files; 2024-25 calendar/design/weight caveat above)

#### Frequency tables

The cleaned person-level frequency tables are included for the main categorical variables. Counts are 15+ person rows and should not be treated as population totals.

| Variable | 2024 counts | 2025 counts |
|---|---|---|
| Gender | Female 159,906; Male 158,424; Transgender 14 | Female 448,732; Male 442,500; Transgender 34 |
| Residence_Sector | Rural 179,460; Urban 138,884 | Rural 496,186; Urban 395,080 |
| Age_Group | Youth 75,145; Young Adult 64,509; Mid-Age 62,170; Mature 69,169; Older 47,351 | Youth 220,873; Young Adult 181,553; Mid-Age 166,509; Mature 194,215; Older 128,116 |
| Education_Group | Middle 68,662; Not Literate 56,676; Secondary 49,830; Higher Secondary/Diploma 47,892; Graduate 45,022; Primary 35,313; Literate/Below Primary 14,949 | Middle 158,641; Not Literate 158,552; Secondary 152,473; Higher Secondary/Diploma 148,690; Graduate 146,520; Primary 89,588; Literate/Below Primary 36,802 |
| PLFS_Year | 2024: 318,344 | 2025: 891,266 |
| Quarter | Q3 80,049; Q4 80,064; Q5 79,155; Q6 79,076 | Q1 224,564; Q2 224,425; Q3 221,266; Q4 221,011 |

Top 10 State/UT row counts were: 2024 Uttar Pradesh 30,310, Maharashtra 24,592, West Bengal 20,019, Tamil Nadu 18,175, Madhya Pradesh 16,253, Bihar 15,233, Rajasthan 14,568, Kerala 12,408, Odisha 12,257 and Gujarat 12,070; 2025 Uttar Pradesh 130,003, Madhya Pradesh 70,857, Maharashtra 62,394, Rajasthan 61,842, Bihar 60,057, Gujarat 47,289, Karnataka 41,373, West Bengal 41,020, Tamil Nadu 40,103 and Assam 33,515. (source: direct frequency checks of processed masters; 2024/2025 calendar and design caveat above)

[FIGURE: report_extras/age_distribution_2024_2025.png]

[FIGURE: report_extras/education_group_counts_2024_2025.png]

These two figures are SUPPLEMENTARY (not in the notebooks). They provide the requested univariate distribution views; the age chart shows the 15+ age distribution and the education chart shows cleaned person-row counts by group.

### 8.2 Bivariate analysis

The national trend relates period to UR/LFPR/WPR; gender relates period to male/female UR; residence relates period to rural/urban UR; age relates period and age group to UR; education relates period and education group to UR; and State relates period and State/UT to UR. The graduate, youth and rural-urban interpretations below use exact combined-file values. (source: combined category CSVs and the figures listed below)

### 8.3 Multivariate analysis

The analysis used multi-series trend charts, a State-Year heatmap, gap plots, an economic regression plot, lagged-UR correlation, inflation correlation and a COVID-period comparison. The economic analysis used 228 State-Year rows with non-null economic fields; all 2024-25 economic fields were null. (source: `data/combined/Unemployment_Master_Dataset.csv`; `03_eda_and_statistical_analysis.ipynb`, section “Correlations and statistical tests”)

### 8.4 Statistical summary

| Test/statistic | Variables and years | n | Statistic | p-value | Plain-language reading |
|---|---|---:|---:|---:|---|
| Linear trend | National UR, 2017-18 to 2023-24 | 7 | slope -0.514 percentage points per period; r=-0.979 | 0.000125 | The seven annual national observations show a strong downward linear pattern. |
| Linear trend | National UR, 2017-18 to 2025 | 9 | slope -0.391; r=-0.943 | 0.000134 | The downward pattern remains when 2024-25 are included, but the series break limits direct continuity. |
| Spearman trend | National UR, 2017-18 to 2023-24 | 7 | rho=-0.964 | 0.00045 | The ordered period and UR relationship is strongly negative. |
| Shapiro-Wilk | Annual national UR, 2017-18 to 2023-24 | 7 | W=0.912 | 0.407 | There is no evidence against normality at conventional levels, but n=7 is very small. |
| Paired t-test | Urban UR minus rural UR, 2017-18 to 2023-24 | 7 paired years | t=23.234 | 0.000000417 | Urban UR is higher than rural UR across these paired periods. |
| One-way ANOVA | Age-group UR, 2017-18 to 2023-24 | 35 values, 5 groups | F=91.215 | 2.41e-16 | Mean UR differs across age groups, especially because youth is much higher. |
| Pearson correlation | UR and GSDP Growth, available State-Year rows | 228 | r=-0.034 | NOT REPORTED | No meaningful linear association is indicated by this coefficient alone. |
| Pearson correlation | UR and PCNSDP, available State-Year rows | 228 | r=0.121 | NOT REPORTED | The association is very weak and positive. |
| Pearson correlation | UR and Population Growth, available State-Year rows | 228 | r=-0.073 | NOT REPORTED | The association is very weak and negative. |
| Pearson correlation | UR and Lagged UR, rows with lag | 286 | r=0.83 in notebook output | NOT REPORTED | State unemployment is persistent across adjacent periods. |
| Pearson correlation | UR and December inflation, non-null rows | NOT FOUND | -0.08 in notebook interpretation | NOT REPORTED | The notebook describes a very weak negative association, but the exact usable-row count is not printed in the saved summary. |
| Welch t-test | COVID periods 2019-20/2020-21 vs other five consistent periods | 2 vs 5 | NOT REPORTED in saved interpretation | NOT REPORTED | The COVID-period mean was 4.50% versus 4.43%; this is descriptive, not causal. |

(source: executed `notebooks/03_eda_and_statistical_analysis.ipynb`, section “Correlations and statistical tests”; supplementary direct checks for trend, Shapiro, t-test and ANOVA)

### Figure inventory and interpretation

Suggested numbering follows the order below: Figures 1-14. The two supplementary figures are included first for the univariate section.

#### Figure 1 — Age distribution of cleaned 15+ person records

- File: `report_extras/age_distribution_2024_2025.png`
- Chart type and why: supplementary histogram; it shows the distribution and concentration of observed ages.
- Pattern observed: the data is restricted to age 15+, with maximum ages of 112 in 2024 and 117 in 2025. (source: processed-master validation)
- What the pattern indicates: the cleaned person records cover working-age and older populations, with a long upper-age tail.
- Meaningful conclusion: the age filter was applied without deleting ages above 100.
- Caveat: 2024 and 2025 are calendar-year samples with different designs; the chart is not a direct July-June trend.
- [FIGURE: report_extras/age_distribution_2024_2025.png]
- [SCREENSHOT: supplementary check > age histogram > capture the generated histogram]

#### Figure 2 — Education-group counts in cleaned 15+ records

- File: `report_extras/education_group_counts_2024_2025.png`
- Chart type and why: supplementary grouped bar chart; it compares unweighted person-row counts across education groups.
- Pattern observed: 2025 has 146,520 Graduate and Above rows, while 2024 has 45,022; 2025 has 158,641 Middle rows and 2024 has 68,662. (source: processed-master frequency tables)
- What the pattern indicates: the 2025 file is much larger, so raw category counts should not be interpreted as population differences.
- Meaningful conclusion: rates, not sample counts, are the correct basis for comparing education outcomes.
- Caveat: 2024 and 2025 use different calendar-year/design settings and provisional weights.
- [FIGURE: report_extras/education_group_counts_2024_2025.png]
- [SCREENSHOT: supplementary check > education-group counts > capture the generated bar chart]

#### Figure 3 — National PLFS indicators, 2017-18 to 2025

- File: `outputs/figures/national_indicators_trend.png`
- Chart type and why: multi-series line chart; it shows the movement of LFPR, WPR and UR over ordered periods.
- Pattern observed: UR declined from 5.99% in 2017-18 to 3.18% in 2023-24 and was 3.11% in 2025; 2025 LFPR and WPR were 59.27% and 57.43%. (source: `data/combined/PLFS_National_Indicators.csv`)
- What the pattern indicates: measured national unemployment declined while participation and worker ratios increased over the older series.
- Meaningful conclusion: the national labour indicators show improvement over the periods, subject to the series break.
- Caveat: 2024-25 are calendar years, 2025 is new design, and weights are provisional; 2024 has both rural and urban coverage and 2025 is full sample.
- [FIGURE: outputs/figures/national_indicators_trend.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > National unemployment, LFPR and WPR trend > capture the multi-series line chart]

#### Figure 4 — Male and female unemployment rates

- File: `outputs/figures/gender_unemployment_trend.png`
- Chart type and why: two-series line chart; it compares gender-specific rates over time.
- Pattern observed: in 2025 female UR was 3.09% and male UR was 3.13%; transgender UR was 0.00% in the combined category row but its sample was only 34. (source: `data/combined/PLFS_Gender_Indicators.csv`)
- What the pattern indicates: male and female rates are close in the latest period, while the transgender annual sample is very small.
- Meaningful conclusion: conclusions are most stable for male-female comparison, not for transgender estimates.
- Caveat: 2025 is a new-design calendar year and the new weights are provisional.
- [FIGURE: outputs/figures/gender_unemployment_trend.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Gender analysis > capture the male/female trend]

#### Figure 5 — Gender unemployment gap

- File: `outputs/figures/gender_unemployment_gap.png`
- Chart type and why: signed bar chart; it makes Female UR minus Male UR visible above or below zero.
- Pattern observed: the 2025 gap was -0.04 percentage points because female UR was 3.09% and male UR was 3.13%. (source: `data/combined/PLFS_Gender_Indicators.csv`)
- What the pattern indicates: the latest aggregate male-female unemployment rates are nearly equal.
- Meaningful conclusion: the gender gap is small nationally in 2025, although state-level gaps are much larger.
- Caveat: the 2025 calendar-year/new-design result is not a seamless continuation of the July-June old-design series.
- [FIGURE: outputs/figures/gender_unemployment_gap.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Gender analysis > capture the gap chart]

#### Figure 6 — Rural and urban unemployment rates

- File: `outputs/figures/rural_urban_unemployment_trend.png`
- Chart type and why: two-series line chart; it compares residence sectors across periods.
- Pattern observed: in 2023-24 rural UR was 2.49% and urban UR was 5.10%; in 2025 rural UR was 2.44% and urban UR was 4.78%. (source: `data/combined/PLFS_Rural_Urban_Indicators.csv`)
- What the pattern indicates: urban UR is higher than rural UR in the latest observations.
- Meaningful conclusion: residence is an important descriptive dimension of unemployment differences.
- Caveat: both 2024 and 2025 have rural and urban rows; the issue is the calendar-year/design break, not missing urban coverage.
- [FIGURE: outputs/figures/rural_urban_unemployment_trend.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Rural versus urban analysis > capture the two-sector trend]

#### Figure 7 — Like-for-like rural unemployment trend

- File: `outputs/figures/rural_like_for_like_trend.png`
- Chart type and why: single-series line chart; it isolates rural observations available in every period.
- Pattern observed: rural UR was 2.49% in 2023-24 and 2.44% in 2025. (source: `data/combined/PLFS_Rural_Urban_Indicators.csv`)
- What the pattern indicates: the rural series is relatively low in the latest periods.
- Meaningful conclusion: the rural-only view provides a clearer residence comparison than mixing rural and urban values into one series.
- Caveat: 2024-25 remain calendar-year periods, with 2025 new design and provisional weights.
- [FIGURE: outputs/figures/rural_like_for_like_trend.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Rural versus urban analysis > capture the like-for-like rural chart]

#### Figure 8 — Youth versus overall unemployment

- File: `outputs/figures/youth_vs_overall_unemployment.png`
- Chart type and why: two-series line chart; it compares a high-priority age group with the national benchmark.
- Pattern observed: youth UR fell from 24.27% in 2017-18 to 13.03% in 2025, while overall UR was 3.11% in 2025. (source: `data/combined/PLFS_Age_Group_Indicators.csv`; `data/combined/PLFS_National_Indicators.csv`)
- What the pattern indicates: youth unemployment declined but remained much higher than overall unemployment.
- Meaningful conclusion: youth is a clear labour-market pressure group in the observed data.
- Caveat: the 2025 youth value is a calendar-year/new-design result with provisional weights.
- [FIGURE: outputs/figures/youth_vs_overall_unemployment.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Age-group analysis > capture youth versus overall]

#### Figure 9 — Unemployment rate by education group

- File: `outputs/figures/education_unemployment_trends.png`
- Chart type and why: multi-series line chart; it shows how education-group rates differ and change.
- Pattern observed: 2025 Graduate and Above UR was 10.89%, Higher Secondary / Diploma was 5.02%, and Secondary was 2.08%. (source: `data/combined/PLFS_Education_Indicators.csv`)
- What the pattern indicates: higher education does not automatically correspond to lower measured unemployment in this dataset.
- Meaningful conclusion: the education gradient is non-monotonic, with the graduate group notably high.
- Caveat: 2025 is calendar-year/new design; 2025 `grade` and 2024 education-years are not identical source measures.
- [FIGURE: outputs/figures/education_unemployment_trends.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Education analysis > capture education-group trends]

#### Figure 10 — Graduate and Above unemployment

- File: `outputs/figures/graduate_unemployment_trend.png`
- Chart type and why: focused line chart; it isolates the project’s graduate/fresher unemployment topic.
- Pattern observed: Graduate and Above UR was 12.88% in 2023-24, 12.75% in 2024 and 10.89% in 2025. (source: `data/combined/PLFS_Education_Indicators.csv`)
- What the pattern indicates: graduate unemployment declined by 1.99 points from 2023-24 to 2025 but remained above the other highlighted education groups.
- Meaningful conclusion: graduate unemployment is a major descriptive finding, not evidence that education causes unemployment.
- Caveat: the 2023-24-to-2025 change includes calendar-year and design differences; weights are provisional.
- [FIGURE: outputs/figures/graduate_unemployment_trend.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Education analysis > capture Graduate and Above trend]

#### Figure 11 — State/UT unemployment heatmap

- File: `outputs/figures/state_unemployment_heatmap.png`
- Chart type and why: heatmap; it displays State/UT differences across all periods compactly.
- Pattern observed: the State-Year file contains 324 rows; the 2025 maximum is 9.98% in Andaman & Nicobar Islands and the minimum is 0.95% in Gujarat. (source: `data/combined/PLFS_State_Year_Indicators.csv`)
- What the pattern indicates: unemployment is heterogeneous across States/UTs and periods.
- Meaningful conclusion: national averages hide substantial geographic variation.
- Caveat: comparisons including 2024-25 cross the calendar-year/design break and use provisional weights.
- [FIGURE: outputs/figures/state_unemployment_heatmap.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > State-level analysis > capture the heatmap]

#### Figure 12 — Top State/UT rates in 2025

- File: `outputs/figures/top_states_2025.png`
- Chart type and why: horizontal bar chart; it makes the latest-year ranking readable.
- Pattern observed: Andaman & Nicobar Islands is highest at 9.98% and Gujarat is lowest at 0.95% among the 2025 State/UT rows. (source: `data/combined/PLFS_State_Year_Indicators.csv`)
- What the pattern indicates: the spread between the highest and lowest latest-year rates is 9.03 percentage points.
- Meaningful conclusion: State/UT ranking is a useful descriptive view but is not an absolute count of unemployed people.
- Caveat: 2025 is a calendar-year/new-design period and its weights are provisional.
- [FIGURE: outputs/figures/top_states_2025.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > State-level analysis > capture the 2025 ranking]

#### Figure 13 — Population growth versus unemployment

- File: `outputs/figures/population_growth_vs_unemployment.png`
- Chart type and why: scatter plot with regression line; it shows the direction and dispersion of a continuous-variable association.
- Pattern observed: the Pearson correlation between UR and Population Growth is -0.073 on 228 usable economic rows. (source: `data/combined/Unemployment_Master_Dataset.csv`; executed EDA output)
- What the pattern indicates: the linear association is very weak and negative, with substantial scatter.
- Meaningful conclusion: Population Growth alone does not explain State-Year unemployment differences.
- Caveat: the 228 rows exclude all 2024-25 economic values, so this plot does not represent the full 2017-2025 coverage.
- [FIGURE: outputs/figures/population_growth_vs_unemployment.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > Correlations and statistical tests > capture the regression plot]

#### Figure 14 — COVID-period association

- File: `outputs/figures/covid_period_association.png`
- Chart type and why: national bar chart with highlighted periods; it compares 2019-20 and 2020-21 with the other consistent years.
- Pattern observed: mean UR was 4.50% for 2019-20 and 2020-21, versus 4.43% for the other five 2017-18 to 2023-24 periods. (source: executed EDA output)
- What the pattern indicates: the two highlighted periods were slightly higher on average than the other five, but the comparison is based on only seven annual observations.
- Meaningful conclusion: the chart supports an association around the COVID period, not a causal claim.
- Caveat: this chart excludes 2024-25 from the COVID comparison; the new years have the separate calendar-year/design break and provisional-weight limitations.
- [FIGURE: outputs/figures/covid_period_association.png]
- [SCREENSHOT: 03_eda_and_statistical_analysis.ipynb > COVID-19 period association > capture the highlighted bar chart]

### Headline numbers for the report

| Period | National UR | Graduate and Above UR | Youth 15-24 UR | Female UR | Male UR | Rural UR | Urban UR |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2017-18 | 5.99 | 16.50 | 24.27 | 5.64 | 6.10 | 5.27 | 7.75 |
| 2018-19 | 5.76 | 15.91 | 23.14 | 5.31 | 5.94 | 5.06 | 7.43 |
| 2019-20 | 4.80 | 13.17 | 19.55 | 4.55 | 4.90 | 4.27 | 6.76 |
| 2020-21 | 4.20 | 12.87 | 16.39 | 4.20 | 4.20 | 3.81 | 5.95 |
| 2021-22 | 4.05 | 12.49 | 15.84 | 4.12 | 4.01 | 3.64 | 5.82 |
| 2022-23 | 3.16 | 12.58 | 13.40 | 3.30 | 3.08 | 2.43 | 5.39 |
| 2023-24 | 3.18 | 12.88 | 12.81 | 3.15 | 3.19 | 2.49 | 5.10 |
| 2024 | 3.21 | 12.75 | 12.89 | 3.08 | 3.28 | 2.53 | 5.02 |
| 2025 | 3.11 | 10.89 | 13.03 | 3.09 | 3.13 | 2.44 | 4.78 |

(source: direct joins of `data/combined/PLFS_National_Indicators.csv`, `PLFS_Education_Indicators.csv`, `PLFS_Age_Group_Indicators.csv`, `PLFS_Gender_Indicators.csv` and `PLFS_Rural_Urban_Indicators.csv`; 2024-25 calendar/design/weight caveat applies)

Latest State/UT headline: in 2025 Andaman & Nicobar Islands was highest at 9.98% and Gujarat lowest at 0.95%. (source: `data/combined/PLFS_State_Year_Indicators.csv`)

## 9. SDG material

| SDG-related indicator | Value(s) and years | Source file | Limitation |
|---|---|---|---|
| Youth unemployment, age 15-24 | 24.27% in 2017-18; 12.81% in 2023-24; 13.03% in 2025 | `PLFS_Age_Group_Indicators.csv` | This is unemployment among the youth labour force, not the share of all young people not in employment, education or training. |
| Gender unemployment gap | Female-minus-male gap -0.04 points in 2025 | `PLFS_Gender_Indicators.csv`; `PLFS_State_Gender_Gap.csv` | The aggregate rate does not measure employment quality, earnings or unpaid work. |
| Rural/urban unemployment difference | Urban 4.78% versus rural 2.44% in 2025 | `PLFS_Rural_Urban_Indicators.csv` | The 2025 design and calendar-year basis differ from the earlier series. |
| Graduate unemployment | 10.89% in 2025 | `PLFS_Education_Indicators.csv` | Education-years definitions differ between 2024 and 2025; the association is not causal. |
| WPR and LFPR | 2025 WPR 57.43%; LFPR 59.27% | `PLFS_National_Indicators.csv` | Provisional weights and survey-design break limit direct long-run comparison. |

The dataset does not contain a direct NEET indicator or education access/quality measure: **NOT FOUND**. These would require additional variables or a separate official source. (source: combined CSV schemas)

## 10. Conclusion material

### Significant trends identified

- National UR declined from 5.99% in 2017-18 to 3.18% in 2023-24 and was 3.11% in 2025. (source: `PLFS_National_Indicators.csv`)
- Youth UR declined from 24.27% in 2017-18 to 13.03% in 2025 but remained 9.92 points above overall UR in 2025. (source: age and national combined files)
- Graduate UR was 12.88% in 2023-24, 12.75% in 2024 and 10.89% in 2025. (source: `PLFS_Education_Indicators.csv`)
- Urban UR exceeded rural UR in 2023-24 and 2025: 5.10% versus 2.49%, and 4.78% versus 2.44%. (source: `PLFS_Rural_Urban_Indicators.csv`)

### Variables with strong relationships

- National period and UR had a linear slope of -0.514 percentage points per period across 2017-18 to 2023-24, with r=-0.979 and p=0.000125. (source: supplementary trend check; executed notebook)
- Lagged State-Year UR and current UR had correlation 0.83 in the notebook output, indicating persistence. (source: `03_eda_and_statistical_analysis.ipynb`, section “Correlations and statistical tests”)
- The age-group ANOVA was F=91.215 with p=2.41e-16 over 35 group-period values from 2017-18 to 2023-24. (source: supplementary statistical check; executed notebook)
- Economic correlations were weak: -0.034 with GSDP Growth, 0.121 with PCNSDP and -0.073 with Population Growth on 228 rows. (source: `Unemployment_Master_Dataset.csv`; executed notebook)

### Unusual patterns or anomalies

- Graduate unemployment is higher than Secondary unemployment in 2025: 10.89% versus 2.08%. (source: `PLFS_Education_Indicators.csv`)
- State-Year UR ranges from 0.03% to 31.60% across all 324 rows. (source: `PLFS_State_Year_Indicators.csv`)
- 2024 uses Q3-Q6 and has no month field; 2025 uses Q1-Q4 and months 1-12. This makes quarter labels unsuitable for a simple cross-year seasonal comparison. (source: processed masters)
- The apparent 2024-25 continuity in headline rates should not be read as a pure labour-market trend because 2024-25 are calendar years and 2025 is a new design. (source: `PLFS_Year_Reference.csv`)

### Highest and lowest categories

- Gender, 2025: female UR 3.09%; male UR 3.13%; transgender UR 0.00% with a sample size of 34. (source: `PLFS_Gender_Indicators.csv`)
- Sector, 2025: urban UR 4.78% is higher than rural UR 2.44%. (source: `PLFS_Rural_Urban_Indicators.csv`)
- Age, 2025: youth UR 13.03% is the highest age-group value in the file; the lowest is 60+ at 1.23%. (source: `PLFS_Age_Group_Indicators.csv`)
- Education, 2025: Graduate and Above is highest at 10.89%; Not Literate is lowest at 0.27%. (source: `PLFS_Education_Indicators.csv`)
- States, 2025: Andaman & Nicobar Islands is highest at 9.98%; Gujarat is lowest at 0.95%. (source: `PLFS_State_Year_Indicators.csv`)

### Seasonal or quarterly patterns

The person masters show 2024 Q3-Q6 counts of 80,049, 80,064, 79,155 and 79,076 after sorting by quarter label, while 2025 Q1-Q4 counts are 224,564, 224,425, 221,266 and 221,011. The 2024 labels are old-design quarter numbering and there is no 2024 month field; therefore a direct seasonal comparison is not meaningful. SUPPLEMENTARY (not in the notebooks). (source: direct quarter-frequency check of processed masters)

### Unexpected discoveries

- The actual raw 2024 and 2025 files are much larger than the initial project assumptions: 415,549 and 1,148,634 person rows. (source: raw audit)
- 2024 includes 179,460 rural and 138,884 urban 15+ rows; 2025 includes 496,186 rural and 395,080 urban 15+ rows. (source: `PLFS_Rural_Urban_Indicators.csv`)
- The education data contains code 3, which was not in the initial hypothesis list; it was grouped with Literate / Below Primary. (source: `docs/PREPARATION_STEPS.md`; processed master codes)

### Consolidated limitations

- July-June and calendar-year periods are combined in one series.
- 2025 uses a new/revamped survey design, so the 2023-24-to-2025 difference may include design effects.
- The new-year weights are provisional and not calibrated for population totals.
- 2025 education `grade` is not identical to 2024 formal education years.
- Economic fields are unavailable for all 2024-25 State-Year rows.
- Household-level files and detailed sampling-method documentation are not present in the project files.
- The analysis is descriptive and does not establish causal effects for education, COVID-19, gender or residence.
- The data supports youth unemployment but not a direct NEET rate or India-US comparison.

### Possible future scope

- Obtain and document official calibrated weights for population totals.
- Add a carefully harmonised India-US comparison for about ten years.
- Add the missing 2016 gap identified in the project plan.
- Add economic, industry, occupation, earnings and household variables where justified.
- Build a statistical or machine-learning model with explicit treatment of design and period breaks.
- Create an interactive dashboard with filters for State/UT, gender, education, age and residence.

## 11. References material

- Official data source: PLFS, Ministry of Statistics and Programme Implementation (MoSPI), Government of India — [PLFS_OFFICIAL_LINK].
- 2024 official publication: an official PLFS 2024 press note is named in the project files; exact title and URL are **NOT FOUND**. Find it through [PLFS_OFFICIAL_LINK].
- 2025 official publication: a PLFS 2025 annual report is named in the project files; exact title and URL are **NOT FOUND**. Find it through [PLFS_OFFICIAL_LINK].
- Dataset source links for the earlier PLFS-based category datasets: **NOT FOUND** in the project files; use the project’s supplied category CSVs and identify the official publication through [PLFS_OFFICIAL_LINK].
- GitHub repository link: PLACEHOLDER.
- Other project documents used for preparation and interpretation: `PROJECT.md`, `EDA_ANALYSIS.md`, `docs/PREPARATION_STEPS.md`, `docs/COMBINE_SUMMARY.md` and `docs/EDA_FINDINGS.md`.

## Appendix A: Item checklist

| Requirement | Status |
|---|---|
| Abstract facts and findings | DONE |
| Introduction period, indicators and groups | DONE |
| Problem statement | DONE |
| Exactly 10 measurable objectives | DONE |
| Raw person-file rows and columns | DONE |
| Household-file rows and columns | NOT FOUND — files are not present |
| Official source placeholder | DONE |
| Official report exact titles and URLs | NOT FOUND |
| Processed and combined file shapes | DONE |
| Combined attribute descriptions and dtypes | DONE |
| Survey methodology details beyond project files | NOT FOUND |
| Missing-value checks | DONE |
| Duplicate checks | DONE |
| Inconsistent-entry and type handling | DONE |
| Outlier check | SUPPLEMENTARY |
| Invalid-value checks | DONE |
| Derived columns and weights | DONE |
| Cleaning log | DONE |
| Label mappings | DONE |
| Before/after examples | DONE |
| Implementation screenshot markers | DONE |
| Univariate descriptive statistics | DONE |
| Univariate frequency tables | DONE |
| Univariate figures | SUPPLEMENTARY — 2 figures in `report_extras/` |
| Bivariate analysis | DONE |
| Multivariate analysis | DONE |
| Statistical tests | DONE |
| Headline numbers | DONE |
| SDG-related indicators | DONE |
| NEET indicator | NOT FOUND |
| Seasonal/quarterly comparison | SUPPLEMENTARY |
| Conclusion material | DONE |
| Dataset and official report links | NOT FOUND except placeholder |
| GitHub link | NOT FOUND — PLACEHOLDER |

## Appendix B: Screenshot list

1. [SCREENSHOT: `01_data_acquisition_and_preparation.ipynb` > Raw file audit > raw shapes, columns and coverage output]
2. [SCREENSHOT: `01_data_acquisition_and_preparation.ipynb` > Cleaning function > cleaning log for 2024 and 2025]
3. [SCREENSHOT: `01_data_acquisition_and_preparation.ipynb` > Derived columns and weighting > derived fields and provisional weight output]
4. [SCREENSHOT: `01_data_acquisition_and_preparation.ipynb` > Validation against published benchmarks > 2024-25 headline comparison]
5. [SCREENSHOT: supplementary check > age histogram > capture the generated histogram]
6. [SCREENSHOT: supplementary check > education-group counts > capture the generated bar chart]
7. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > National unemployment, LFPR and WPR trend > capture the multi-series line chart]
8. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Gender analysis > capture the male/female trend]
9. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Gender analysis > capture the gap chart]
10. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Rural versus urban analysis > capture the two-sector trend]
11. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Rural versus urban analysis > capture the like-for-like rural chart]
12. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Age-group analysis > capture youth versus overall]
13. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Education analysis > capture education-group trends]
14. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Education analysis > capture Graduate and Above trend]
15. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > State-level analysis > capture the heatmap]
16. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > State-level analysis > capture the 2025 ranking]
17. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > Correlations and statistical tests > capture the regression plot]
18. [SCREENSHOT: `03_eda_and_statistical_analysis.ipynb` > COVID-19 period association > capture the highlighted bar chart]
