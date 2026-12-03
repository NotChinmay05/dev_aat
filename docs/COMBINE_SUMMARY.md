# Combining the Kaggle PLFS series with 2024 and 2025

## 1. What was combined

The eight Kaggle category files in `data/reference/` were extended with the new 2024 and 2025 rows
from `data/processed/`. The `Unemployment_Master_Dataset.csv` was extended separately because it
also contains external economic columns. All outputs are in `data/combined/` with the same file
names as the reference files.

The reference folder contains `PLFS_National_Indicators.csv`, so the national table is combined too.
The output keeps the reference rows first and appends the processed 2024 and 2025 rows.

## 2. Files and row counts

| File | Rows before (reference) | Rows added (2024 + 2025) | Rows after (combined) |
|---|---|---|---|
| PLFS_National_Indicators.csv | 7 | 2 | 9 |
| PLFS_Age_Group_Indicators.csv | 35 | 10 | 45 |
| PLFS_Education_Indicators.csv | 49 | 14 | 63 |
| PLFS_Gender_Indicators.csv | 21 | 6 | 27 |
| PLFS_Rural_Urban_Indicators.csv | 14 | 4 | 18 |
| PLFS_State_Gender_Gap.csv | 252 | 72 | 324 |
| PLFS_State_Rural_Urban_Gap.csv | 252 | 72 | 324 |
| PLFS_State_Year_Indicators.csv | 252 | 72 | 324 |
| Unemployment_Master_Dataset.csv | 252 | 72 | 324 |
| PLFS_Year_Reference.csv | 0 | 9 | 9 |

The national file has 7 old annual rows and 2 new rows. The state-level files have 252 old rows (36 states/UTs × 7 years) and 72 new rows (36 × 2). The
age, education, gender and rural–urban files have fewer rows because they are grouped by category,
not by state.

## 3. Schema checks

| File | Columns/order | Dtypes | Category labels | State names |
|---|---|---|---|---|
| PLFS_National_Indicators.csv | Match after explicit national-schema normalization | Match after `PLFS_Year` int64 -> str | Not applicable | Not a state file |
| PLFS_Age_Group_Indicators.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: none | Not a state file |
| PLFS_Education_Indicators.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: none | Not a state file |
| PLFS_Gender_Indicators.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: none | Not a state file |
| PLFS_Rural_Urban_Indicators.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: none | Not a state file |
| PLFS_State_Gender_Gap.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: ['Dadra & Nagar Haveli', 'Daman & Diu'] | Only in old: Dadra & Nagar Haveli, Daman & Diu; only in new: none |
| PLFS_State_Rural_Urban_Gap.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: ['Dadra & Nagar Haveli', 'Daman & Diu'] | Only in old: Dadra & Nagar Haveli, Daman & Diu; only in new: none |
| PLFS_State_Year_Indicators.csv | Match | Match after PLFS_Year int64 -> str | New extra: none; missing: ['Dadra & Nagar Haveli', 'Daman & Diu'] | Only in old: Dadra & Nagar Haveli, Daman & Diu; only in new: none |
| Unemployment_Master_Dataset.csv | Match | Match except Population_000 (int64 -> float64) | No new labels | No new names; old split UTs kept |

### What was fixed

- **National schema:** the generated national table initially contains `Unemployment_Rate` and
  `Sample_Size`, but the supplied reference expects `UR`, `Expected_WPR`, and `Difference`. The
  notebook writes the new national rows as `UR = Unemployment_Rate`, drops `Sample_Size` for this
  category, calculates `Expected_WPR = LFPR × (1 − UR/100)`, and calculates `Difference = WPR − Expected_WPR`,
  all rounded to two decimals. This makes the new rows append-compatible without changing the
  master or the other indicator files.
- **`PLFS_Year` type:** the new files store it as `int64`; the reference stores text such as
  `2017-18`. The new column was converted to text (`2024`, `2025`). This was the only dtype change
needed in the eight category files.
- **Column names and order:** all eight category files already matched the reference. No extra
  columns were added.
- **Category labels:** no new labels were found. The reference age-group order (logical, not
  alphabetical) and education-group order (alphabetical) were preserved.
- **State names:** the reference has 38 unique names; the new files have 36. The two names only in
  the reference are **Dadra & Nagar Haveli** and **Daman & Diu** — the pre-2021 split UTs. They stay
  in the old rows unchanged. The new rows use the merged
  **Dadra & Nagar Haveli and Daman & Diu**, which already appears in the reference from 2021-22
  onward. No state rows were dropped, renamed or split. The combined state files therefore have 38
  unique names, but the 2024/2025 rows cover 36. This is a real break in the state dimension, not a
  missing value.
- **Master dtype exception:** `Population_000` is `int64` in the reference but must become
  `float64` in the combined file because the new rows have no external population value and are
  left as NaN. All old values are unchanged; after casting the old block back to `int64`, it equals
  the reference exactly. All other master dtypes match.

### Row order

The old reference block is kept first and is not re-sorted. The new rows are appended chronologically
(2024 then 2025); within each year, the category/state order matches the reference. For state files,
this means the old block remains state-by-state (as in the reference) and the new block is 2024 then
2025. Re-sorting the whole state file by state and year would have changed the old block, so it was
not done.

## 4. How the master dataset's columns were filled

| Column | How filled |
|---|---|
| State | Copied from new state-year file |
| PLFS_Year | Copied; converted to text |
| LFPR | Copied from new state-year file |
| WPR | Copied from new state-year file |
| Unemployment_Rate | Copied from new state-year file |
| Sample_Size | Copied from new state-year file |
| GSDP_Constant | NaN — external data unavailable |
| GSDP_Growth | NaN — external data unavailable |
| PCNSDP | NaN — external data unavailable |
| Population_000 | NaN — external data unavailable |
| Population_Growth | NaN — external data unavailable |
| December_YoY_Inflation | NaN — external data unavailable |
| Year_Order | Recomputed: first year of PLFS_Year (2024, 2025) |
| Lagged_Unemployment_Rate | Recomputed: previous year UR in same State |
| Core_Data_Available | Recomputed: GSDP present AND lag present -> False |
| Extended_Data_Available | Recomputed: Core AND December inflation present -> False |

The availability rules were checked against all 252 old rows with **0 mismatches**:

- `Core_Data_Available` = `GSDP_Constant` is present **and** `Lagged_Unemployment_Rate` is present.
- `Extended_Data_Available` = Core is available **and** `December_YoY_Inflation` is present.

For 2024 and 2025, GSDP, population and inflation are unavailable, so both flags are `False` for all
72 new rows. The master has no gender-gap or rural–urban-gap columns; those remain in their separate
combined category files. No values were invented.

`Year_Order` follows the existing convention (the first year of the label: 2017 for `2017-18`,
2024 for `2024`). `Lagged_Unemployment_Rate` is the previous year's unemployment rate in the same
state: 2024 uses 2023-24, and 2025 uses 2024.

## 5. Coverage, series break and limitations

### 2024

- **Not rural-only.** The 2024 master has **318,344** persons aged 15+: **179,460 rural** and
  **138,884 urban**, across 36 states/UTs. The brief's statement that 2024 was rural-only is
  contradicted by the data. The 2024 national, gender, age and education figures are therefore
  all-India, not rural-only.
- 2024 is a **calendar year (Jan–Dec)**, while the old Kaggle years are **July–June**. The 2024 file
  uses the **old PLFS design**, has no month column, and uses quarter labels Q3–Q6.
- Weights are **provisional**.

### 2025

- **Not a partial extract in the data.** The raw 2025 file has **1,148,634** person rows and the
  cleaned master has **891,266** persons aged 15+, with **496,186 rural** and **395,080 urban**,
  all 12 months and 36 states/UTs. This matches the full official sample size recorded in
  `PREPARATION_STEPS.md`. Only the weights are provisional.
- 2025 is a **calendar year**, uses the **new/revamped PLFS design**, and is therefore a design
  break versus the earlier years.

### Other limitations

- The old years are July–June; 2024 and 2025 are January–December. Do not join them as if they were
  the same period without marking the break.
- 2025 uses a new survey design. A 2024→2025 change may partly reflect the design change, not only
  the labour market.
- Weights for both new years are **PROVISIONAL**. Do not use them for population totals.
- The state panel is not continuous across the split/merged UT. `Dadra & Nagar Haveli` and
  `Daman & Diu` exist only in old years; the merged UT exists from 2021-22 onward. Comparing them as
  one series requires an explicit mapping and an assumption.
- Chandigarh has no rural sample, so `Rural_UR` and `Urban_Rural_UR_Gap` are NaN in 2024 and 2025
  (2 rows in the new part of `PLFS_State_Rural_Urban_Gap.csv`). This is expected, not a data error.
- 2024 has no month column; 2025 has all 12 months. Month-level comparisons across the two years
  are not possible.
- The combined national file is included and uses the normalized six-column schema from the supplied reference.

## 6. First 3 new rows of each combined file

For the master, the six rows are split into two tables so the table stays readable. The same rows
appear in both parts.

### `PLFS_Age_Group_Indicators.csv`

**2024**

| PLFS_Year | Age_Group | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2024 | 15-24 Youth | 36.41 | 31.71 | 12.89 | 75145 |
| 2024 | 25-34 Young Adult | 69.97 | 66.67 | 4.72 | 64509 |
| 2024 | 35-44 Mid-Age | 77.31 | 76.89 | 0.55 | 62170 |

**2025**

| PLFS_Year | Age_Group | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2025 | 15-24 Youth | 35.63 | 30.99 | 13.03 | 220873 |
| 2025 | 25-34 Young Adult | 70.42 | 67.35 | 4.36 | 181553 |
| 2025 | 35-44 Mid-Age | 77.27 | 76.81 | 0.60 | 166509 |

### `PLFS_Education_Indicators.csv`

**2024**

| PLFS_Year | Education_Group | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2024 | Graduate and Above | 67.04 | 58.50 | 12.75 | 45022 |
| 2024 | Higher Secondary / Diploma | 51.06 | 48.59 | 4.85 | 47892 |
| 2024 | Literate / Below Primary | 67.84 | 67.48 | 0.53 | 14949 |

**2025**

| PLFS_Year | Education_Group | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2025 | Graduate and Above | 67.21 | 59.90 | 10.89 | 146520 |
| 2025 | Higher Secondary / Diploma | 52.48 | 49.84 | 5.02 | 148690 |
| 2025 | Literate / Below Primary | 68.15 | 67.88 | 0.40 | 36802 |

### `PLFS_Gender_Indicators.csv`

**2024**

| PLFS_Year | Gender | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2024 | Female | 40.26 | 39.02 | 3.08 | 159906 |
| 2024 | Male | 79.23 | 76.63 | 3.28 | 158424 |
| 2024 | Transgender | 4.62 | 4.62 | 0.00 | 14 |

**2025**

| PLFS_Year | Gender | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2025 | Female | 40.02 | 38.78 | 3.09 | 448732 |
| 2025 | Male | 79.06 | 76.59 | 3.13 | 442500 |
| 2025 | Transgender | 27.75 | 27.75 | 0.00 | 34 |

### `PLFS_Rural_Urban_Indicators.csv`

**2024**

| PLFS_Year | Residence_Sector | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2024 | Rural | 62.95 | 61.35 | 2.53 | 179460 |
| 2024 | Urban | 52.18 | 49.56 | 5.02 | 138884 |

**2025**

| PLFS_Year | Residence_Sector | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2025 | Rural | 62.77 | 61.24 | 2.44 | 496186 |
| 2025 | Urban | 52.16 | 49.66 | 4.78 | 395080 |

### `PLFS_State_Gender_Gap.csv`

**2024**

| State | PLFS_Year | Female_UR | Male_UR | Gender_UR_Gap |
|---|---|---|---|---|
| Andaman & Nicobar Islands | 2024 | 24.04 | 7.85 | 16.19 |
| Andhra Pradesh | 2024 | 4.28 | 3.84 | 0.44 |
| Arunachal Pradesh | 2024 | 5.80 | 6.40 | -0.60 |

**2025**

| State | PLFS_Year | Female_UR | Male_UR | Gender_UR_Gap |
|---|---|---|---|---|
| Andaman & Nicobar Islands | 2025 | 16.36 | 6.20 | 10.16 |
| Andhra Pradesh | 2025 | 4.03 | 4.33 | -0.30 |
| Arunachal Pradesh | 2025 | 7.43 | 5.95 | 1.48 |

### `PLFS_State_Rural_Urban_Gap.csv`

**2024**

| State | PLFS_Year | Rural_UR | Urban_UR | Urban_Rural_UR_Gap |
|---|---|---|---|---|
| Andaman & Nicobar Islands | 2024 | 12.16 | 12.88 | 0.72 |
| Andhra Pradesh | 2024 | 3.20 | 6.16 | 2.96 |
| Arunachal Pradesh | 2024 | 5.23 | 12.46 | 7.23 |

**2025**

| State | PLFS_Year | Rural_UR | Urban_UR | Urban_Rural_UR_Gap |
|---|---|---|---|---|
| Andaman & Nicobar Islands | 2025 | 8.40 | 12.02 | 3.62 |
| Andhra Pradesh | 2025 | 3.35 | 6.15 | 2.80 |
| Arunachal Pradesh | 2025 | 4.89 | 15.64 | 10.75 |

### `PLFS_State_Year_Indicators.csv`

**2024**

| State | PLFS_Year | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| Andaman & Nicobar Islands | 2024 | 60.66 | 53.11 | 12.44 | 1364 |
| Andhra Pradesh | 2024 | 58.08 | 55.76 | 4.00 | 11124 |
| Arunachal Pradesh | 2024 | 73.47 | 68.96 | 6.14 | 5674 |

**2025**

| State | PLFS_Year | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| Andaman & Nicobar Islands | 2025 | 67.22 | 60.51 | 9.98 | 1698 |
| Andhra Pradesh | 2025 | 60.91 | 58.34 | 4.22 | 31386 |
| Arunachal Pradesh | 2025 | 71.32 | 66.63 | 6.58 | 5047 |

### `Unemployment_Master_Dataset.csv`

**2024 — PLFS columns**

| State | PLFS_Year | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| Andaman & Nicobar Islands | 2024 | 60.66 | 53.11 | 12.44 | 1364 |
| Andhra Pradesh | 2024 | 58.08 | 55.76 | 4.00 | 11124 |
| Arunachal Pradesh | 2024 | 73.47 | 68.96 | 6.14 | 5674 |

**2024 — external and derived columns**

| State | PLFS_Year | GSDP_Constant | GSDP_Growth | PCNSDP | Population_000 | Population_Growth | December_YoY_Inflation | Year_Order | Lagged_Unemployment_Rate | Core_Data_Available | Extended_Data_Available |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Andaman & Nicobar Islands | 2024 | NaN | NaN | NaN | NaN | NaN | NaN | 2024 | 11.77 | False | False |
| Andhra Pradesh | 2024 | NaN | NaN | NaN | NaN | NaN | NaN | 2024 | 4.08 | False | False |
| Arunachal Pradesh | 2024 | NaN | NaN | NaN | NaN | NaN | NaN | 2024 | 6.12 | False | False |

**2025 — PLFS columns**

| State | PLFS_Year | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| Andaman & Nicobar Islands | 2025 | 67.22 | 60.51 | 9.98 | 1698 |
| Andhra Pradesh | 2025 | 60.91 | 58.34 | 4.22 | 31386 |
| Arunachal Pradesh | 2025 | 71.32 | 66.63 | 6.58 | 5047 |

**2025 — external and derived columns**

| State | PLFS_Year | GSDP_Constant | GSDP_Growth | PCNSDP | Population_000 | Population_Growth | December_YoY_Inflation | Year_Order | Lagged_Unemployment_Rate | Core_Data_Available | Extended_Data_Available |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Andaman & Nicobar Islands | 2025 | NaN | NaN | NaN | NaN | NaN | NaN | 2025 | 12.44 | False | False |
| Andhra Pradesh | 2025 | NaN | NaN | NaN | NaN | NaN | NaN | 2025 | 4.00 | False | False |
| Arunachal Pradesh | 2025 | NaN | NaN | NaN | NaN | NaN | NaN | 2025 | 6.14 | False | False |

## 7. Validation results

- **Row counts:** every combined file equals reference rows + new rows. Pass for all 9 combined data files (8 indicator files plus the unemployment master).
- **Old rows unchanged:** all eight category files pass `DataFrame.equals` on the first reference
  block. The master old block passes after casting `Population_000` back to `int64`; exact
  `DataFrame.equals` is `False` only because the combined column is `float64` to hold new NaNs.
- **Columns and order:** pass for all eight category files and the master.
- **Dtypes:** pass for all eight category files. The master has one unavoidable exception
  (`Population_000`).
- **Duplicates:** 0 duplicate full rows and 0 duplicate key rows in every combined file. Keys used:
  `PLFS_Year + category` for non-state files and `State + PLFS_Year` for state files and the master.
- **Nulls in new rows:** only the expected ones — Chandigarh's `Rural_UR` and
  `Urban_Rural_UR_Gap` (2 rows), and the six external master columns (72 rows each).
- **Plausibility:** the unemployment rate does not show a large jump in 2024 or 2025. Female UR is
  2.93% (2022-23), 3.15% (2023-24), 3.08% (2024), 3.09% (2025); male UR is 3.27%, 3.19%, 3.28%,
  3.13%. The transgender group is tiny (11–34 people), so its rate is unstable and should not be
  interpreted. The 2024/2025 similarity is not evidence that the series is fully comparable: the
  period definition and 2025 design still create a break.

| PLFS_Year | Gender | LFPR | WPR | Unemployment_Rate | Sample_Size |
|---|---|---|---|---|---|
| 2022-23 | Female | 36.97 | 35.89 | 2.93 | 159128 |
| 2022-23 | Male | 78.54 | 75.97 | 3.27 | 161117 |
| 2022-23 | Transgender | 72.26 | 60.78 | 15.90 | 15 |
| 2023-24 | Female | 41.66 | 40.34 | 3.15 | 160042 |
| 2023-24 | Male | 78.80 | 76.28 | 3.19 | 159720 |
| 2023-24 | Transgender | 10.17 | 10.17 | 0.00 | 11 |
| 2024 | Female | 40.26 | 39.02 | 3.08 | 159906 |
| 2024 | Male | 79.23 | 76.63 | 3.28 | 158424 |
| 2024 | Transgender | 4.62 | 4.62 | 0.00 | 14 |
| 2025 | Female | 40.02 | 38.78 | 3.09 | 448732 |
| 2025 | Male | 79.06 | 76.59 | 3.13 | 442500 |
| 2025 | Transgender | 27.75 | 27.75 | 0.00 | 34 |

## 8. Files created in `data/combined/`

- `PLFS_Age_Group_Indicators.csv`
- `PLFS_Education_Indicators.csv`
- `PLFS_Gender_Indicators.csv`
- `PLFS_Rural_Urban_Indicators.csv`
- `PLFS_State_Gender_Gap.csv`
- `PLFS_State_Rural_Urban_Gap.csv`
- `PLFS_State_Year_Indicators.csv`
- `PLFS_Year_Reference.csv`
- `Unemployment_Master_Dataset.csv`

No file in `data/raw/`, `data/reference/` or `data/processed/` was modified.
