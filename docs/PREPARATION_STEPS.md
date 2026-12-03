# Preparing the PLFS 2024 and 2025 Data — A Beginner's Guide

This document explains, in plain language, what the PLFS data is, what was done in
`notebooks/01_data_acquisition_and_preparation.ipynb`, and what the outputs mean. It also records
the assumptions and limitations honestly so that the later EDA does not accidentally treat
non-comparable numbers as comparable.

---

## 1. What this dataset is

The **Periodic Labour Force Survey (PLFS)** is a nationwide household survey run by the National
Statistical Office (NSO) under India's Ministry of Statistics and Programme Implementation
(MoSPI). It measures whether people are **working**, **unemployed and looking for work**, or
**not in the labour force**. The main indicators are:

- **LFPR** — Labour Force Participation Rate: the share of the population that is either working
  or unemployed and looking for work.
- **WPR** — Worker Population Ratio: the share of the population that is working.
- **UR** — Unemployment Rate: the share of the labour force that is unemployed.

PLFS unit-level data is released in two kinds of files:

| File type | Typical name | One row per | What it contains |
|---|---|---|---|
| Household-level | `chhv1_...` | Household | House/dwelling, amenities, consumer expenditure, household type, etc. |
| Person-level | `cperv1_...` | Person | Age, sex, education, activity status, industry, occupation, earnings, survey weight |

This project uses **only the person-level files** (`cperv1_2024.csv` and `cperv1_2025.csv`).
LFPR, WPR and UR are about people, and all the fields needed for them are already in the person
files. Household files would need a merge and add variables that the headline indicators do not
use. In this project copy, the household files are **not present** in `data/raw/`, so there is
nothing to merge.

### What is actually in the two files

| | 2024 file | 2025 file |
|---|---|---|
| Reference period | Calendar year 2024 (Jan–Dec) | Calendar year 2025 (Jan–Dec) |
| Survey design | Old PLFS design | Revamped/new PLFS design |
| Person rows | 415,549 | 1,148,634 |
| Raw columns | 140 | 153 |
| Months | No month column | 12 months (01–12) |
| Quarter labels | Q3, Q4, Q5, Q6 (old-design numbering for the four CY2024 quarters) | Q1, Q2, Q3, Q4 |
| Sectors | Rural 240,492; Urban 175,057 | Rural 656,160; Urban 492,474 |
| State/UT codes | 36 | 36 |
| Persons aged 15+ | 318,344 | 891,266 |

**Important correction to the original brief.** The brief said 2024 had about 77,054 rows and was
rural-only, and that 2025 had about 69,570 rows. The files in `data/raw/` do **not** match that:
2024 has 415,549 rows and includes urban India; 2025 has 1,148,634 rows. Both counts match the
official PLFS sample sizes exactly (the 2024 press note reports 4,15,549 persons; the 2025 report
reports 11,48,634 persons). So these are **complete samples**, not partial extracts. The notebook
reports this rather than hiding it.

---

## 2. Every step, and why it was done

1. **Read every raw column as text (`dtype=str`).**
   Why: the files contain padded values such as `"  60"`, zero-padded codes such as `"08"`, and
   blank cells. Reading as text prevents pandas from guessing the wrong type or losing leading
   zeros.

2. **Verify the real headers case-insensitively.**
   Why: 2024 uses long names (`Sector`, `State_UT_Code`, `General_Education_Level`, …) while 2025
   uses short codes (`sec`, `st`, `gedu_lvl`, …). We matched names ignoring case and surrounding
   spaces instead of assuming the guessed mapping was correct.

3. **Audit the raw files before cleaning.**
   Why: to see rows vs physical lines, null counts, duplicates, code distributions, age range and
   state/quarter/month coverage. This is how the “rural-only / partial” assumptions were found to
   be wrong.

4. **Keep only the needed columns.**
   Why: the raw files have 140 and 153 columns, including day-wise activity, industry, occupation,
   enterprise details, training, earnings and expenditure. Those are not needed for LFPR/WPR/UR or
   the eight Kaggle-style category files, and keeping them would make the masters huge and slow.
   The raw files remain untouched in `data/raw/`.

5. **Strip whitespace, turn blank strings into NaN, and convert numeric columns.**
   Why: raw text formatting is not analysis-ready. `pd.to_numeric(..., errors="coerce")` safely
   turns non-numeric text into NaN instead of crashing.

6. **Remove exact duplicate full records.**
   Why: exact duplicate survey records would double-count people. Both files had **0** such
   duplicates.

7. **Drop rows only where a key field is missing.**
   Why: sector, state, sex, age, principal status and multiplier are required to compute the
   indicators. We deliberately do **not** use a blanket `dropna()`, because subsidiary status is
   blank for most people who have no subsidiary activity. Dropping all blank subsidiary-status
   rows would delete most of the sample.

8. **Keep people aged 15 and above.**
   Why: official PLFS headline indicators and the earlier Kaggle files use the 15+ population.
   This removed 97,205 people in 2024 and 257,368 in 2025 (children under 15). The 2025 15+ count,
   891,266, matches the official figure exactly.

9. **Validate sex and sector codes.**
   Why: sex should be 1, 2 or 3; sector should be 1 or 2. There were no invalid codes, but the
   check is kept so future files cannot slip through silently.

10. **Map state codes to names, and print any unmapped code.**
    Why: readable outputs and no silent loss of small states. All 36 codes in both files mapped.
    Code 25 is the merged “Dadra & Nagar Haveli and Daman & Diu” UT; code 26 is not used in these
    two files.

11. **Add derived labels and status flags.**
    Why: consistent categories for EDA and for appending to the Kaggle files. This includes
    `Gender`, `Residence_Sector`, `Age_Group`, `Education_Group`, `Employed` and `Unemployed`.

12. **Build the survey weight.**
    Why: microdata needs weights so that each person represents the population, not just the
    sample. The formulas are provisional (see limitations).

13. **Save master files and category indicator files.**
    Why: later EDA notebooks can load clean, analysis-ready CSVs instead of repeating the cleaning.

14. **Validate the national estimates against published PLFS figures.**
    Why: to check that the cleaning, definitions and weights are sensible. We did **not** tweak
    parameters to force a match.

---

## 3. Column mapping table

| Final column | 2024 raw column | 2025 raw column | Meaning / note |
|---|---|---|---|
| `Quarter` | `Quarter` | `qtr` | Survey quarter |
| `Month` | — (not in file) | `month` | Survey month; missing by design in 2024 |
| `Visit` | `Visit` | `visit` | First visit / revisit |
| `Sector_Code` | `Sector` | `sec` | 1 = Rural, 2 = Urban |
| `State_Code` | `State_UT_Code` | `st` | NSS state/UT code; stored as a zero-padded string in the CSV |
| `Sex_Code` | `Sex` | `sex` | 1 = Male, 2 = Female, 3 = Transgender |
| `Age` | `Age` | `age` | Age in completed years |
| `Education_Code` | `General_Education_Level` | `gedu_lvl` | General education code |
| `Education_Years` | `Years_Formal_Education` | `grade` | 2024: total years of formal education. 2025: highest class/grade passed (1–12) — a different definition |
| `Principal_Status` | `Principal_Status_Code` | `pas` | Usual principal activity status |
| `Subsidiary_Status` | `Subsidiary_Status_Code` | `sas` | Usual subsidiary activity status |
| `Multiplier` | `Subsample_Multiplier` | `mult` | Raw survey multiplier |
| `NSS_Count` | `Ns_Count_Sector_Stratum_Substratum_Subsample` | — (not in file) | NSS count used in the 2024 weight rule |
| `NSC_Count` | `Ns_Count_Sector_Stratum_Substratum` | `nsc` | NSC count |
| `Weight` | derived | derived | Provisional survey weight |
| `Weight_Status` | derived (`PROVISIONAL`) | derived (`PROVISIONAL`) | Explicit warning that the weight is not official/calibrated |

Columns such as industry, occupation, enterprise type, earnings, training, day-wise activity and
expenditure were dropped from the masters. They are still in the raw files if a later project
needs them.

`State_Code` is written to the CSV as text, so codes such as `01` keep their leading zero. When
reading a master CSV back with pandas, use `dtype={"State_Code": str}` if you need the zero-padded
code; otherwise pandas may infer it as a number.

---

## 4. Cleaning log (row counts)

### 2024

| Step | Rows remaining | Rows removed | Reason |
|---|---:|---:|---|
| 1. Raw rows read | 415,549 | — | 140 raw columns |
| 2. Exact duplicate full records removed | 415,549 | 0 | Identical across every raw column |
| 3. Keep only needed columns | 415,549 | 0 | 13 raw columns kept |
| 4. Drop rows missing key fields | 415,549 | 0 | Sector/state/sex/age/principal status/multiplier |
| 5. Keep age ≥ 15 | 318,344 | 97,205 | Official 15+ definition and Kaggle files |
| 6. Drop invalid sex/sector codes | 318,344 | 0 | Valid sex 1–3, sector 1–2 |
| 7. Final cleaned rows | **318,344** | 0 | Ready for master |

### 2025

| Step | Rows remaining | Rows removed | Reason |
|---|---:|---:|---|
| 1. Raw rows read | 1,148,634 | — | 153 raw columns |
| 2. Exact duplicate full records removed | 1,148,634 | 0 | Identical across every raw column |
| 3. Keep only needed columns | 1,148,634 | 0 | 13 raw columns kept |
| 4. Drop rows missing key fields | 1,148,634 | 0 | Sector/state/sex/age/principal status/multiplier |
| 5. Keep age ≥ 15 | 891,266 | 257,368 | Official 15+ definition and Kaggle files |
| 6. Drop invalid sex/sector codes | 891,266 | 0 | Valid sex 1–3, sector 1–2 |
| 7. Final cleaned rows | **891,266** | 0 | Ready for master |

Combined master: **1,209,610 person rows**.

---

## 5. Code-label tables used

### Sex

| Code | Label |
|---:|---|
| 1 | Male |
| 2 | Female |
| 3 | Transgender |

### Sector

| Code | Label |
|---:|---|
| 1 | Rural |
| 2 | Urban |

### Age groups

| Age range | Label |
|---|---|
| 15–24 | 15-24 Youth |
| 25–34 | 25-34 Young Adult |
| 35–44 | 35-44 Mid-Age |
| 45–59 | 45-59 Mature Working Age |
| 60+ | 60+ Older Population |

### Education codes

The original mapping was a hypothesis. The data supports the broad ordering: the median years
rise as the education code rises. Two details matter:

- Codes 2, 3 and 4 are “literate without formal schooling” categories. They have 0 years of
  formal education by definition, so they sit in the “Literate / Below Primary” group even though
  their median is 0.
- In 2025, `grade` is the **highest class/grade passed** (1–12), not total years. Graduate and
  postgraduate both show a median of 12. The education **groups** are still comparable; the raw
  `Education_Years` values for 2025 are not the same concept as 2024.
- The original brief's list of education codes omitted **code 3**. The data does contain it
  (3 people in 2024 and 25 in 2025). It is treated as “literate without formal schooling” and
  grouped with codes 2, 4 and 5 under “Literate / Below Primary”. It is shown explicitly in the
  table below.

| Code | Standard PLFS meaning (hypothesis) | 7-group label used | Median `Education_Years` 2024 | Median `Education_Years` 2025 |
|---:|---|---|---:|---:|
| 1 | Not literate | Not Literate | 0 | 0 |
| 2 | Literate without formal schooling (EGS/NFEC/AEC) | Literate / Below Primary | 0 | 0 |
| 3 | Literate without formal schooling (TLC) | Literate / Below Primary | 0 | 0 |
| 4 | Literate without formal schooling (other) | Literate / Below Primary | 0 | 0 |
| 5 | Literate but below primary | Literate / Below Primary | 3 | 3 |
| 6 | Primary | Primary | 5 | 5 |
| 7 | Middle | Middle | 9 | 9 |
| 8 | Secondary | Secondary | 10 | 10 |
| 10 | Higher secondary | Higher Secondary / Diploma | 12 | 12 |
| 11 | Diploma / certificate | Higher Secondary / Diploma | 14 | 12 |
| 12 | Graduate | Graduate and Above | 15 | 12 |
| 13 | Postgraduate and above | Graduate and Above | 17 | 12 |

**Verdict:** the hypothesis holds for the **ordering** and for the broad group assignment. The
exact year values differ in 2025 because `grade` is capped at class 12. The notebook reports this
instead of pretending the two year variables are identical.

### State / UT codes

These are the 36 codes present in both files. Code 25 is the merged UT; code 26 (old Dadra &
Nagar Haveli) is not present.

| Code | State/UT | Code | State/UT |
|---|---|---|---|
| 01 | Jammu & Kashmir | 20 | Jharkhand |
| 02 | Himachal Pradesh | 21 | Odisha |
| 03 | Punjab | 22 | Chhattisgarh |
| 04 | Chandigarh | 23 | Madhya Pradesh |
| 05 | Uttarakhand | 24 | Gujarat |
| 06 | Haryana | 25 | Dadra & Nagar Haveli and Daman & Diu |
| 07 | Delhi | 27 | Maharashtra |
| 08 | Rajasthan | 28 | Andhra Pradesh |
| 09 | Uttar Pradesh | 29 | Karnataka |
| 10 | Bihar | 30 | Goa |
| 11 | Sikkim | 31 | Lakshadweep |
| 12 | Arunachal Pradesh | 32 | Kerala |
| 13 | Nagaland | 33 | Tamil Nadu |
| 14 | Manipur | 34 | Puducherry |
| 15 | Mizoram | 35 | Andaman & Nicobar Islands |
| 16 | Tripura | 36 | Telangana |
| 17 | Meghalaya | 37 | Ladakh |
| 18 | Assam | | |
| 19 | West Bengal | | |

### Principal and subsidiary status groups

| Group | Codes |
|---|---|
| Employed (principal) | 11, 12, 21, 31, 41, 51 |
| Unemployed (principal) | 81, 82 |
| Not in labour force (principal) | 91–99 |
| Worked in subsidiary capacity | 11, 12, 21, 31, 41, 51 |

A person is counted as **employed** if their principal status is 11–51, or if their principal
status is 81/82 (unemployed) but their subsidiary status is 11–51. A person is **unemployed** if
their principal status is 81/82 and they are not employed through subsidiary activity.

---

## 6. Known limitations and assumptions

### 6.1 Coverage: the files are complete, but not identical in structure

- The 2024 and 2025 files are **full official samples** for their reference periods, not partial
  extracts. The row counts match the official sample sizes.
- **2024 is not rural-only.** It contains 240,492 rural and 175,057 urban persons. After the 15+
  filter it has 179,460 rural and 138,884 urban respondents. The brief's warning that 2024 urban
  values would be missing is therefore not applicable: the urban estimates are real.
- **Chandigarh has no rural sample** in either year because it is a city UT. Its `Rural_UR` and
  `Urban_Rural_UR_Gap` are NaN in both years. This is the only genuinely missing rural value.
- **2024 has no month column**, and its quarter labels are Q3–Q6 (the old-design numbering for the
  four CY2024 quarters). 2025 has all 12 months and Q1–Q4. This limits month-level comparisons
  between the two years.
- **Both files contain only `V1` (first-visit) records.** There are no revisit records, so these
  files cannot be used to study transitions across PLFS visits. The 2024 calendar-year estimates
  are explicitly first-visit estimates in the official press note.
- The **Transgender** group is extremely small (14 people aged 15+ in 2024; 34 in 2025). Estimates
  for this group are unstable and should not be over-interpreted.
- Very old ages (above 100) were retained, not deleted. They are part of the official sample.
- No household files are present, so household-level variables are outside this preparation.

### 6.2 Provisional weights

The weights are **not official calibrated PLFS weights**. The formulas used are:

- **2024:** `Multiplier / 100` when `NSS_Count == NSC_Count`, otherwise `Multiplier / 200`.
- **2025:** `Multiplier / 100`.

Both are marked `Weight_Status = "PROVISIONAL"` in the master. The **relative** weights reproduce
the official national rates very closely:

| Year | Our LFPR | Official LFPR | Our WPR | Official WPR | Our UR | Official UR |
|---|---:|---:|---:|---:|---:|---:|
| 2024 | 59.61 | 59.6 | 57.70 | 57.7 | 3.21 | 3.2 |
| 2025 | 59.27 | 59.3 | 57.43 | 57.4 | 3.11 | 3.1 |

However, the **absolute scale** of the weights is not calibrated. The 2024 rule implies a 15+
population of about 3.6 billion, far above India's actual population; the 2025 rule implies about
0.90 billion. LFPR/WPR/UR are ratios, so the overall scale cancels out and the rates still match.
Do **not** use `Weight` to estimate the number of people in India without replacing it with
official calibrated weights.

### 6.3 Education mapping is tested but partly inferred

- The 7-group mapping matches the data's broad ordering, but the exact labels for codes 2, 3 and
  4 (“literate without formal schooling” sub-categories) come from the standard NSS convention,
  not from a label column in the raw file.
- 2024 `Years_Formal_Education` is total years; 2025 `grade` is highest class passed (1–12). This
  is why 2025 shows 12 years for graduates and postgraduates. The education **groups** are
  comparable; the raw years are not.
- Code 11 (diploma/certificate) is grouped with higher secondary to fit the 7-group Kaggle
  schema. If diploma holders matter for your analysis, use the raw education code separately.
- 2025 `grade = 99` is treated as “not known/not applicable” (NaN). There are 286 such people aged
  15+ in the final master. For education codes 1–4, `Education_Years` is set to 0 because those
  groups have no formal schooling; this is a data-driven rule, not an arbitrary fill.

### 6.4 Calendar year vs July–June, and old vs new design

The earlier Kaggle project covers **July–June** agricultural years from 2017-18 to 2023-24. The
2024 and 2025 files here are **calendar-year** (January–December) data. The 2024 file uses the
**old** PLFS design; 2025 uses the **revamped/new** design (monthly collection, expanded rural and
urban coverage, a different rotational panel). The 2025 report itself warns that its estimates
may not be strictly comparable with earlier annual/calendar-year estimates.

Consequences:

- Appending 2024 and 2025 to the Kaggle series creates a **methodological break**. Show it with a
  visual break, a separate colour, or a footnote in the EDA.
- Do not interpret a 2024→2025 jump as purely a labour-market change; part of it may be the design
  change.
- `Period_Type = "CY"` and `Design = "old"/"new"` are included in the master so the break is
  visible in the data.

### 6.5 Duplicates: full records vs attribute-level matches

- **Exact duplicate full records:** 0 in both files. No survey record was duplicated.
- **Duplicate combinations of the final master's attribute columns:** 14,305 rows. These are
  **not** duplicate survey records. They are different people who happen to share the same
  measured values (same state, age, sex, education, status and multiplier). They were kept,
  because dropping them would reduce the official sample sizes and bias the estimates.
- The notebook prints both facts so the distinction is clear.

### 6.6 State naming and historical comparability

The 2024/2025 files use the merged UT code 25 (“Dadra & Nagar Haveli and Daman & Diu”) and do not
use code 26. The historical Kaggle state files contain 38 state names over time because they
include the pre-2021 split “Dadra & Nagar Haveli” and “Daman & Diu” as separate rows. Our 2024 and
2025 outputs contain 36 states/UTs with the merged UT. When appending, this is a real schema
difference in the state dimension, not a missing value.

### 6.7 Expected nulls

These nulls are intentional and should not be “fixed”:

| Column | Where | Why |
|---|---|---|
| `Month` | All 2024 rows | 2024 file has no month column |
| `NSS_Count` | All 2025 rows | 2025 file has no NSS-count column |
| `Subsidiary_Status` | Most rows | Most people have no subsidiary activity |
| `Education_Years` | 286 rows in 2025 | `grade = 99` means not known/not applicable |
| `Rural_UR`, `Urban_Rural_UR_Gap` | Chandigarh, both years | Chandigarh has no rural sample |

---

## 7. Output files

All outputs are in `data/processed/`.

| File | Rows | One-line description |
|---|---:|---|
| `PLFS_Master_2024.csv` | 318,344 | Cleaned person-level 2024 data (15+), 26 columns |
| `PLFS_Master_2025.csv` | 891,266 | Cleaned person-level 2025 data (15+), same 26 columns |
| `PLFS_Master_2024_2025.csv` | 1,209,610 | Both years stacked with identical columns |
| `PLFS_Cleaning_Log_2024_2025.csv` | 14 | Row counts and reasons for every cleaning step |
| `PLFS_National_Indicators_2024_2025.csv` | 2 | National LFPR, WPR, UR, expected WPR and difference by year; exact supplied Kaggle national schema |
| `PLFS_Gender_Indicators_2024_2025.csv` | 6 | Indicators by year and gender |
| `PLFS_Rural_Urban_Indicators_2024_2025.csv` | 4 | Indicators by year and residence sector |
| `PLFS_Age_Group_Indicators_2024_2025.csv` | 10 | Indicators by year and five age groups |
| `PLFS_Education_Indicators_2024_2025.csv` | 14 | Indicators by year and seven education groups |
| `PLFS_State_Year_Indicators_2024_2025.csv` | 72 | Indicators by state/UT and year (36 × 2) |
| `PLFS_State_Gender_Gap_2024_2025.csv` | 72 | Female UR, male UR and female-minus-male gap by state/year |
| `PLFS_State_Rural_Urban_Gap_2024_2025.csv` | 72 | Rural UR, urban UR and urban-minus-rural gap by state/year |

All eight category files, including the national table, match their Kaggle reference column names
and order exactly.

---

## 8. What to do next

1. **Append the new rows to the Kaggle category files.**
   Keep `PLFS_Year` as `"2024"` / `"2025"` and keep `Period_Type` so the calendar-year break is
   visible. For state files, decide how to handle the merged UT: either keep the merged name or
   map it to the historical split rows if you need a continuous state panel.

2. **Run the EDA on the combined category files.**
   Look at national trends, gender gaps, rural–urban gaps, age and education patterns, and state
   comparisons. Use `Sample_Size` to avoid over-reading tiny groups.

3. **Mark the 2024/2025 design break.**
   A line chart that joins 2023-24 to 2024/2025 without a note would imply a comparability that
   does not exist. Use a dotted segment, a separate colour, or a clear footnote.

4. **Do not use the provisional weight for population totals.**
   If you need “number of unemployed people” rather than a rate, obtain official calibrated
   weights or use published PLFS population totals.

5. **Be careful with education years.**
   Use `Education_Group` for comparisons across 2024 and 2025. If you need exact years, use 2024
   only, or treat 2025 `grade` as “highest class passed”.

6. **If household characteristics are needed later**, obtain the `chhv1_2024` and `chhv1_2025`
   files and merge them on the household identifiers. They are not part of this preparation.

---

## 9. Combining with the Kaggle datasets

This step was added after the preparation work. It appends the 2024 and 2025 rows underneath the
Kaggle reference series (2017-18 to 2023-24) and writes the results to `data/combined/`. Nothing in
`data/raw/`, `data/reference/` or `data/processed/` was changed.

**Files written (same names as the reference files):**

| File | Old rows | New rows | Total rows |
|---|---|---|---|
| `PLFS_National_Indicators.csv` | 7 | 2 | 9 |
| `PLFS_Age_Group_Indicators.csv` | 35 | 10 | 45 |
| `PLFS_Education_Indicators.csv` | 49 | 14 | 63 |
| `PLFS_Gender_Indicators.csv` | 21 | 6 | 27 |
| `PLFS_Rural_Urban_Indicators.csv` | 14 | 4 | 18 |
| `PLFS_State_Gender_Gap.csv` | 252 | 72 | 324 |
| `PLFS_State_Rural_Urban_Gap.csv` | 252 | 72 | 324 |
| `PLFS_State_Year_Indicators.csv` | 252 | 72 | 324 |
| `Unemployment_Master_Dataset.csv` | 252 | 72 | 324 |
| `PLFS_Year_Reference.csv` (new lookup) | 0 | 9 | 9 |

The supplied `PLFS_National_Indicators.csv` is included, so the combined national file has 9 rows:
the 7 Kaggle reference years plus 2024 and 2025.

**What had to be changed in the new data:**

- `PLFS_Year` was stored as a number in the new files; it was converted to text so the new rows read
  `"2024"` and `"2025"` like the reference labels.
- Column names, column order and all other data types already matched the reference. No extra
  columns were added to the eight category files.
- All category labels already existed in the reference.
- All new state names already existed in the reference. The reference also has two older split UTs,
  `Dadra & Nagar Haveli` and `Daman & Diu`, which exist only in the old years. They were kept, not
  dropped; the new rows use the merged `Dadra & Nagar Haveli and Daman & Diu`.

**Master dataset:** LFPR, WPR, unemployment rate and sample size are copied from the new state-year
file. `Year_Order` and `Lagged_Unemployment_Rate` are recomputed using the same rule as the old rows.
The external columns (GSDP, PCNSDP, population, December inflation) are left as NaN because that
data is not available, so both availability flags are `False` for all new rows. No values were
invented. The master has no gender-gap or rural–urban-gap columns; those stay in the separate files.

**Coverage corrections (the data contradicts the brief):**

- **2024 is not rural-only.** It has 318,344 persons aged 15+: 179,460 rural and 138,884 urban,
  across 36 states/UTs. Its national, gender, age and education figures are all-India.
- **2025 is not a partial extract.** The raw file has 1,148,634 person rows; the cleaned master has
  891,266 persons aged 15+ (496,186 rural, 395,080 urban), all 12 months and 36 states/UTs. Only the
  weights are provisional.

**Remaining break:** the old years are July–June, while 2024 and 2025 are January–December, and 2025
uses the new/revamped PLFS design. Treat the join as a documented series break, not a seamless trend.
Charts should separate or clearly annotate the 2024/2025 segment.

Validation passed for row counts, unchanged old rows, columns/order, duplicates and new-row nulls.
The only schema exception is `Population_000` in the master, which becomes `float64` so the new NaN
rows can be stored; all old values are unchanged. Full validation output is printed in Part F of
`notebooks/01_data_acquisition_and_preparation.ipynb` and section 9 of
`notebooks/02_data_preparation_code_only.ipynb`. See `docs/COMBINE_SUMMARY.md` for the detailed
tables and the first new rows of every file.
