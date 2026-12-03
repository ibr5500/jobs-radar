# Global Tech & Data Hiring Intelligence

An end-to-end ETL and exploratory data analytics pipeline built with **DuckDB**, **pandas**, and **NumPy** to process ~8.8M global job postings, filter non-technical and guard/physical-security noise, extract technical skills from job descriptions, normalize salaries across countries and pay periods, and generate reproducible summary tables.

---

## Pipeline Overview (`01_cleaning_eda_v2.ipynb`)

1. **Title Filtering & Audit (`Section 2`)**
   - Uses non-alphanumeric boundary regexes (`bnd`) in DuckDB SQL to keep relevant tech/data/IT roles while applying **hard exclusions** (e.g., data entry, retail sales, cashiers) and **soft exclusions with rescue anchors** (e.g., retaining *Data Engineer – Manufacturing* or *Chief Information Security Officer*, while dropping non-infosec guard/officer titles).
   - Exports a title-filter breakdown to `data/outputs/title_filter_audit.csv` and runs unit tests on title rules.

2. **Single-Pass Skill Extraction (`Section 3`)**
   - Scans `data/raw/all.parquet` once to filter titles and extract description-level skills (`skills` list column and `skill_count`) without merging benchmark skills into individual postings.
   - Uses case-sensitive context patterns for ambiguous terms (`R`, `Go`, `Spark`, `RAG`, `SAS`) alongside literal pre-checks and regex rules for other skills, verified by unit tests.

3. **SQL & Pandas Deduplication (`Sections 4–5`)**
   - Deduplicates first by `global_id` and then by normalized business key (`company` + `title` + `location`), using window ordering (`ROW_NUMBER`) that prefers records containing salary bounds and a job description.
   - Filters to ASCII/English titles and tags `role_family`, `role_detail` (splitting out Data Analyst, BI/Reporting, Business/Systems Analyst, Data Engineer, Data Scientist, and ML/AI Engineer), `seniority` (including `Mid-level` and separating PM/program roles from `Lead / Manager`), and `work_mode` (preserving missing values as `Unknown`).

4. **Country-Tier Salary Normalization (`Section 6`)**
   - Converts `salary_min` and `salary_max` to annual USD using static FX rates (`fx_to_usd`) and pay-period multipliers (`PERIOD_MULT`).
   - Infers missing pay periods (`year`, `month`, `hour`) only when a single candidate period falls plausibly inside country-tier annual USD bounds (`high`, `gulf`, `upper_mid`, `lower_mid`, `low`, `default`).

5. **Benchmark Gap Analysis, Checkpoint & Sanity Checks (`Sections 7–9`)**
   - Compares extracted description skill frequencies against the 2026 role-skills benchmark (`skills-2026-by-role.csv`, cached locally in `data/interim/benchmark_skills_by_role.csv`) in `data/outputs/benchmark_gap.csv` without polluting posting-level `skills`.
   - Saves the cleaned dataset to `data/processed/clean_data_jobs.parquet` and enforces automated `assert` sanity checks across uniqueness, skill validity, guard-title removal, salary bounds, and disclosure rates.

6. **Analytics Summaries & Role / Regional Slices (`Sections 10–15`)**
   - Generates summary tables and CSV exports in `data/outputs/`, enforcing a minimum sample threshold (`MIN_N = 30`) before displaying salary medians and using postings with descriptions as the skill-share denominator.
   - Includes dedicated deep-dives for **Data Analyst** and **Data Scientist** roles plus a **Saudi / GCC** slice check.

---

## Repository Structure

```text
.
├── 01_cleaning_eda_v2.ipynb          # Main ETL & EDA pipeline
├── data/
│   ├── raw/                          # Source data (e.g., all.parquet) — gitignored
│   ├── interim/                      # Intermediate Parquets & cached benchmark — gitignored
│   ├── processed/                    # clean_data_jobs.parquet — gitignored
│   └── outputs/                      # Summary CSVs & audit tables
│       ├── title_filter_audit.csv
│       ├── benchmark_gap.csv
│       ├── data_funnel.csv
│       ├── summary_by_role_family.csv
│       ├── salary_top5_countries_by_role.csv
│       ├── salary_by_seniority.csv
│       ├── salary_by_work_mode.csv
│       ├── salary_by_role_detail.csv
│       ├── skills_summary.csv
│       ├── top10_jobs_by_seniority.csv
│       ├── top10_skills_by_role_family.csv
│       ├── data_analyst_skills.csv
│       ├── data_analyst_salary_by_country.csv
│       ├── data_scientist_skills.csv
│       ├── data_scientist_salary_by_country.csv
│       └── gcc_slice_check.csv
└── README.md
```

---

## Methodology Notes & Limitations

- **Title-based role classification:** `role_family`, `role_detail`, and `seniority` are derived from job title patterns rather than standardized taxonomy codes.
- **Salary disclosure bias:** Salary metrics reflect only the subset of postings with valid, country-bounded compensation data (~6.9% of cleaned postings) and should not be interpreted as market-wide pay for undisclosed roles.
- **Static FX & benchmark snapshot:** Currency conversion uses a static `fx_to_usd` lookup table (record the rate date before final reporting), and role-skill comparisons rely on the external 2026 role-skills benchmark.
- **Work mode missingness:** Missing `workplace_type` values remain `Unknown` rather than defaulting to `On-Site`.

---

## Acknowledgements

### Data Sources

- **Global Job Postings Dataset (`all.parquet`):** Sourced from the project's raw global job postings dataset (~8.8M postings). Please include the exact dataset source, collection period, and licensing terms here before public distribution.
- **2026 Role-Skills Benchmark (`skills-2026-by-role.csv`):** Sourced via Hugging Face (`yash2111/most-in-demand-skills-2026`) and used strictly as an external comparison/gap reference rather than injected into individual job postings.

### Technologies and Libraries

- **DuckDB:** High-performance analytical SQL engine used for single-pass filtering, regex matching, window-based deduplication, and Parquet processing.
- **pandas and NumPy:** Used for vectorized transformations, country-tier salary normalization, exploratory analytics, sanity assertions, and CSV summary exports.
- **Jupyter and Python:** Used for interactive pipeline development, unit-testing title and skill rules, and reproducible documentation.

### Reference and Disclaimer

Static foreign-exchange conversion rates (`fx_to_usd`) are reference snapshots and should be dated in any published report. All findings reflect empirical patterns in the processed dataset rather than financial or career advice.

## Author

**Ibrahim Ahmat** on [LinkedIn](https://www.linkedin.com/in/ibrahim-ahmat/).
