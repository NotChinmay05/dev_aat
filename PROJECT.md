ROLE
You are helping a beginner with "Data Exploration and Visualization" project. Work step by step, and explain everything in simple language.

PROJECT CONTEXT
We are analysing unemployment in India using PLFS (Periodic Labour Force Survey) unit-level microdata. An existing Kaggle project already covers 2017-18 to 2023-24 (July-June years). I must extend it with calendar-year 2024 and 2025 from raw microdata. Final goal (later stages, not now): append to the existing category files and run EDA.

INPUT FILES (in data/raw/; never modify or overwrite them)
- cperv1_2024.csv and cperv1_2025.csv: PERSON-level files, the ones to use.
- The two years use different column names (2024: verbose, e.g. Sector, State_UT_Code, Sex, Age, General_Education_Level, Years_Formal_Education, Principal_Status_Code, Subsidiary_Status_Code, Subsample_Multiplier, Ns_Count_Sector_Stratum_Substratum_Subsample, Ns_Count_Sector_Stratum_Substratum, Quarter, Visit. 2025: short codes, e.g. sec, st, sex, age, gedu_lvl, grade, pas, sas, mult, nsc, qtr, month, visit). Header case may differ, so match case-insensitively and strip whitespace. Verify the real headers yourself before relying on this mapping.
- Raw files have values padded with spaces (e.g. "  60"), zero-padded codes (e.g. "08") and many blank cells. Read everything as text first (dtype=str), strip, then convert.

KNOWN FACTS (from my earlier inspection, please re-verify, don't assume)
- 2024 file: ~77,054 rows, ALL sector=1 (rural only). 2025 file: ~69,570 rows, ~44k rural / ~25k urban. The full official 2025 survey has ~1.15 million persons, so both files may be partial extracts. Flag this clearly and do not hide or "fix" it.
- Codes: sex 1=Male 2=Female 3=Transgender; sector 1=Rural 2=Urban; Principal status: 11,12,21,31,41,51 = employed; 81 (and 82 if present) = unemployed; 91-99 = not in labour force (99 is likely young children). Subsidiary status 11-51 = worked in a subsidiary capacity.
- General education codes present: 1,2,4,5,6,7,8,10,11,12,13 (NO 14 or 15). My working hypothesis: 1 Not literate; 2-5 Literate/Below primary; 6 Primary; 7 Middle; 8 Secondary; 10 Higher secondary; 11 Diploma/certificate; 12 Graduate; 13 Postgraduate and above. This is UNVERIFIED. Test it by checking the median years of formal education per code and report whether the hypothesis holds. If it doesn't, say so and propose a mapping instead of silently using mine.
- IMPORTANT null rule: the subsidiary-status column is blank for most people. NEVER use a blanket dropna(). Only drop rows missing key fields (sector, state, sex, age, principal status, multiplier).
- State codes follow NSS numbering (e.g. 28 = Andhra Pradesh, 19 = West Bengal, 36 = Telangana, 37 = Ladakh). Print any state code that you cannot map; do not drop those rows silently.

TASKS
Create ONE Jupyter notebook: notebooks/01_data_acquisition_and_preparation.ipynb, using pandas (plus numpy; matplotlib only if useful). It must run top-to-bottom without errors; execute it (e.g. jupyter nbconvert --to notebook --execute --inplace) so outputs are saved in it. Use relative paths. Before every code cell, put a Markdown cell explaining in plain beginner-friendly language what the next step does and why.

Part A: Understand the raw data
1. Load all four raw files. Show shape, column list, dtypes, and 5 sample rows each.
2. Explain (in markdown) what person-level vs household-level files are, and why only the person files are used.
3. Data audit for each person file: rows read vs lines in the file, null count per column, duplicate rows, value counts of visit, sector, sex, quarter/month, state, principal status and education code, age range. Check whether state/quarter/month coverage looks complete. Write a short "Coverage findings" markdown cell stating clearly whether the files look complete.

Part B: Clean (a function per year or one function parametrised by year)
4. Standardise column names (a mapping table in a markdown cell) and keep only needed columns: quarter, (month if exists), sector, state, sex, age, education code, years of formal education, principal status, subsidiary status, multiplier, sample-count columns (nss/nsc where present), visit. Drop everything else (expenditure, day-wise activity, industry/occupation, etc.) and explain why.
5. Strip whitespace, turn blanks into NaN, convert numeric columns, remove exact duplicate rows.
6. Drop rows only where key fields are missing; keep age >= 15 (matching the Kaggle files); validate sex and sector codes. Record the number of rows remaining after every step in a "cleaning log" table and display it for each year.
7. Add derived columns: PLFS_Year ("2024"/"2025"), Period_Type ("CY"), Design ("old" for 2024, "new" for 2025), State (name), Gender, Residence_Sector, Age_Group (15-24 Youth, 25-34 Young Adult, 35-44 Mid-Age, 45-59 Mature Working Age, 60+ Older Population), Education_Group (7 labels: Not Literate, Literate / Below Primary, Primary, Middle, Secondary, Higher Secondary / Diploma, Graduate and Above), Employed (0/1), Unemployed (0/1) using usual status (principal + subsidiary): employed if principal status is 11-51, or if principal status >= 81 and subsidiary status is 11-51; unemployed if principal status is 81/82 and not employed via subsidiary.
8. Weight column: 2024 -> mult/100 if nss == nsc else mult/200; 2025 -> mult/100. Mark BOTH as PROVISIONAL (I have not verified the official weighting rules) and keep the raw mult/nss/nsc columns.

Part C: Master datasets (CSV, in data/processed/)
9. PLFS_Master_2024.csv, PLFS_Master_2025.csv (cleaned person-level, one per year) and PLFS_Master_2024_2025.csv (both combined, identical columns). Use clear Pascal_Case column names.

Part D: Split into category datasets, matching the existing Kaggle schemas
10. Weighted indicators: LFPR = 100*(employed+unemployed)/population; WPR = 100*employed/population; Unemployment_Rate = 100*unemployed/(employed+unemployed); Sample_Size = unweighted row count. Round to 2 decimals. Create (suffix _2024_2025):
   - PLFS_National_Indicators (PLFS_Year, LFPR, WPR, Unemployment_Rate, Sample_Size)
   - PLFS_Gender_Indicators (PLFS_Year, Gender, ...)
   - PLFS_Rural_Urban_Indicators (PLFS_Year, Residence_Sector, ...)
   - PLFS_Age_Group_Indicators (PLFS_Year, Age_Group, ...)
   - PLFS_Education_Indicators (PLFS_Year, Education_Group, ...)
   - PLFS_State_Year_Indicators (State, PLFS_Year, ...)
   - PLFS_State_Gender_Gap (State, PLFS_Year, Female_UR, Male_UR, Gender_UR_Gap = Female minus Male)
   - PLFS_State_Rural_Urban_Gap (State, PLFS_Year, Rural_UR, Urban_UR, Urban_Rural_UR_Gap = Urban minus Rural)
   If data/reference/ contains the Kaggle files, read their headers and match column names and order exactly; also state any difference you cannot match. For 2024, urban values will be missing because the file is rural-only: keep them as NaN and explain this, don't invent values.

Part E: Validation (report honestly, don't force a match)
11. Print the national 2025 LFPR, WPR and Unemployment_Rate and compare them with the published PLFS Annual Report 2025 (UR about 3.1%, LFPR about 59.3%, WPR about 57.4%). Write a markdown cell interpreting any gap (partial data? provisional weights? code assumptions?). Do NOT tweak parameters just to hit the targets.
12. Show the median Education_Years per Education_Code per year (education-code hypothesis test), a nulls-per-column table for the final master, and confirm that no duplicate rows remain and that all outputs have no unexpected nulls.

SECOND DELIVERABLE
Write docs/PREPARATION_STEPS.md for a beginner. Include: (1) what the dataset is and what the two file types are; (2) a numbered list of every step done and the reason for each; (3) the column mapping table (2024 vs 2025 vs final name); (4) the cleaning log (row counts); (5) the code-label tables used (sex, sector, education, state); (6) a "Known limitations and assumptions" section covering: partial / rural-only coverage, provisional weights, unverified education mapping, the calendar-year vs July-June break and the old-vs-new survey design (2024 old, 2025 new); (7) the list of output files with a one-line description each; (8) a short "what to do next" section.

RULES
- Never modify files in data/raw/. Write outputs only to data/processed/, notebooks/ and docs/.
- Do not delete rows silently; every row-removal step must show counts.
- If something in the data contradicts what I wrote above, trust the data, tell me what you found, and explain the change.
- Keep code simple and readable, with short comments; I'm a beginner.
- When finished, give me a summary: files created, rows in each master, and any warnings I should know.
