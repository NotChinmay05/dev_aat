ROLE
You are helping a beginner with "Data Exploration and Visualization" project. Work step by step, and explain everything in simple language.

CONTEXT
We have a Kaggle notebook 03-unemployment-eda-and-statistical-analysis-ipynb.ipynb; in data/reference/ that performs exploratory data analysis and statistical analysis of PLFS unemployment data for India, 2017-18 to 2023-24. We have already built combined datasets that extend the Kaggle datasets with calendar years 2024 and 2025, in data/combined/ (same file names and schemas as the Kaggle files, plus PLFS_Year_Reference.csv which describes each year's period type, design and coverage). I need a MODIFIED version of the Kaggle EDA notebook that runs on these combined datasets.

OUTPUT
- notebooks/03_eda_and_statistical_analysis.ipynb (main deliverable)
- docs/EDA_FINDINGS.md (short summary of findings, see the end)
- Save every figure as PNG in outputs/figures/ (create the folder), with clear file names.
Never modify files in data/raw/, data/reference/, data/processed/ or data/combined/. Never modify the original Kaggle notebook; work on a copy.

STEP 1: Study before writing (do not skip)
- Read the Kaggle notebook cell by cell. In your final summary and in a markdown cell at the top of my notebook, list its sections and which datasets, libraries, plots and statistical methods each section uses.
- Read data/combined/PLFS_Year_Reference.csv and inspect every combined dataset: shape, columns, PLFS_Year values, nulls in the 2024 and 2025 rows. Confirm from the data (do not trust this prompt) which sectors, states and quarters the 2024 and 2025 rows actually cover.

STEP 2: Build the new notebook
- Keep the original notebook's structure, section order, plot types and statistical methods wherever they still make sense with the new data. Reuse its code but fix anything that breaks (hard-coded year lists, year parsing from "2017-18" strings, Year_Order, axis ranges, category counts, titles saying "2017-2023").
- Treat PLFS_Year as an ordered categorical in the order of PLFS_Year_Reference.csv (2017-18 ... 2023-24, 2024, 2025). Do not sort the labels alphabetically and do not convert them to numbers by slicing strings.
- Update all titles, captions and axis labels so they correctly describe the years covered.
- Use short Markdown cells before each section and after each major plot with: what the plot/test shows, and a 1-3 sentence interpretation written from the actual numbers. Keep language simple (I am a beginner presenting to faculty). Every interpretation must be consistent with what the output shows; do not write generic claims.
- Use the libraries the Kaggle notebook uses (pandas, numpy, matplotlib, seaborn, scipy/statsmodels if used). Install missing packages if needed. Plotly is allowed only for 1-2 optional interactive charts, never as a replacement for the static ones.

STEP 3: Handle the data-quality issues honestly (this is the most important part)
Known issues, to be VERIFIED from the data:
1. Series break: 2017-18 to 2023-24 are July-June survey years; 2024 and 2025 are calendar years. 2024 is old survey design, 2025 is new design (from January 2025). On every time-series plot, mark the break (for example a dashed vertical line between 2023-24 and 2024 with a small label) and add a note below the chart.
2. Coverage: the 2024 rows appear to be RURAL ONLY and 2025 is a partial extract (both from the person-level microdata). So for 2024: national, gender, age and education values are rural-only and NOT comparable with all-India earlier years; urban values are missing. Do not silently mix them into all-India trends. Instead:
   a) Show full-period trend charts using ALL years but visually flag 2024 and 2025 (different marker style or hatching, and a legend entry like "Rural-only / partial extract").
   b) Add a dedicated like-for-like section: the RURAL-ONLY unemployment trend for all years 2017-18 to 2025, which is the one series comparable across the whole period. Build it from the rural rows of the rural/urban dataset.
   c) Run the main statistical tests and summary statistics for 2017-18 to 2023-24 (the consistent all-India period) and, separately, show what changes when 2024-25 are included. Clearly state which years each result uses.
3. Economic columns in Unemployment_Master_Dataset (GSDP, inflation, population, etc.) are NaN for 2024-25. Any correlation, regression or hypothesis test that uses them must automatically use only years with data. Print how many rows are used in each test.
4. Sample-size comparability: Sample_Size is not comparable between 2025 and earlier years, so don't use it as a trend variable. Mention this in a markdown cell.

STEP 4: Required sections in the notebook (adapt the Kaggle ones, add the missing ones)
1. Title, objective, data description (table of datasets used, year coverage, and the list of limitations above)
2. Data overview and quality checks (shape, dtypes, nulls, duplicates, descriptive statistics) on the combined data
3. National unemployment, LFPR and WPR trend (with series-break marker and flags for 2024-25)
4. Gender analysis (trend plus gap)
5. Rural vs urban analysis (include the rural-only like-for-like trend from Step 3b)
6. Age-group analysis (youth 15-24 versus others)
7. Education analysis, with extra focus on "Graduate and Above" unemployment and its gap with other education groups (this is the core of my project topic: graduate/fresher unemployment)
8. State-level analysis (top and bottom states per year, heatmap of unemployment rate by state and year, state rankings, change between 2023-24 and 2025 only for states present in both with a note on comparability)
9. State gender-gap and rural-urban-gap analysis
10. Correlation analysis and statistical tests, exactly the ones used in the Kaggle notebook (e.g. correlation matrix, normality tests, t-test or ANOVA between groups, trend tests, regression if present), with the year coverage printed for each test
11. COVID-19 effect: the 2019-20 to 2020-21 period against the others (the Kaggle notebook may already do this; keep or add a simple version, and describe it as an association, not proof of cause)
12. Key findings (5-8 bullet points based only on the notebook's outputs) and limitations

STEP 5: Quality
- The notebook must run top to bottom without errors. Execute it (jupyter nbconvert --to notebook --execute --inplace) so outputs are saved inside it.
- Use relative paths. Put all imports and settings (paths, plotting style, year order) in the first code cell. Use a helper function for repeated plot patterns (for example one function that draws a trend line with the series-break marker).
- Figures must have titles, axis labels, readable fonts, and no overlapping labels. Prefer a consistent colour scheme across the notebook.
- Do not change any numbers to make results look better. If a result looks odd for 2024 or 2025, say so in the markdown cell and explain the likely cause (coverage, design change).

DOCUMENTATION: docs/EDA_FINDINGS.md
Concise, plain English, only real outputs: (1) the list of Kaggle notebook sections and what was changed or added in ours; (2) a table of figures (file name, what it shows); (3) the key findings with the exact numbers; (4) limitations (series break, rural-only 2024, partial 2025, missing economic columns); (5) a short list of what is still missing for my project (US comparison and the 2016 gap).

When finished, give me a summary: notebook path, number of figures saved, which Kaggle sections were kept, changed or added, whether the notebook ran without errors, and any warnings or surprising results.