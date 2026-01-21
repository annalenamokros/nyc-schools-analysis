## Database Queries

### Overview
This notebook answers structured questions about NYC high schools using SQL executed via Python.
It combines two data sources (public Kaggle sources):
- **`nyc_schools.high_school_directory`** (loaded via database extract)
- **`nyc_schools.school_demographics`** (loaded from a CSV)

The tables are linked via the unique school identifier **`dbn`**.

### Questions Answered
- Number of schools per borough
- Average percentage of English Language Learners (ELL) per borough
- Top 3 schools per borough by special education share (`sped_percent`)
- Top 3 schools per borough restricted to the most recent school year

### Approach
- SQL queries written and executed via `pandas.read_sql`
- Tables joined using an **INNER JOIN** on `dbn`
- **Window functions** (`ROW_NUMBER() OVER (PARTITION BY ...)`) used to rank schools within each borough

### Notes
Only Manhattan appears in joined demographic results because the demographics dataset contains records for Manhattan high schools only.
