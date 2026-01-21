## Database Population

### Overview
This task focuses on cleaning and validating SAT results data and loading it into a database.

[SAT Results - Kaggle Dataset](https://www.kaggle.com/datasets/new-york-city/new-york-city-sat-results)


### What I did
- Standardized column names (lowercase, stripped whitespace, consistent separators)
- Cleaned string fields (`.strip`) and removed duplicates
- Removed irrelevant / redundant columns (e.g. duplicate reading score column, phone number, internal school ID)
- Fixed inconsistent formatting (e.g. `80%` → `0.8`) and enforced correct data types (object → numeric where appropriate)
- Reviewed missing values and applied basic handling / decisions
- Validated SAT score ranges (kept only values within **200–800**)
- Checked outliers and visualized them using boxplots  

### Output
- Cleaned dataset: `cleaned_sat_results.csv`
- Notebook: `sat_modeling.ipynb` (cleaning + validation + export)
- Data uploaded to the database using `pandas.DataFrame.to_sql` into the `nyc_schools` schema

### Notes
Outliers were not automatically removed if they were plausibly explained by school size and participation context.