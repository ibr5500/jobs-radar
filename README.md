# Global Tech & Data Hiring Intelligence (Jobs Radar)

An end-to-end ETL, analytics, and business intelligence pipeline built with **DuckDB**, **pandas**, **NumPy**, **matplotlib**, and **Power BI**. It processes **9,156,395** raw global job postings from Stapply Data (CC0) into **435,709** deduplicated tech, data, and AI/ML postings, extracts skills directly from job descriptions, and answers 18 hiring-market questions for the **last 12 complete months (Dec 2025 - Nov 2026)** through reproducible charts and a Power BI star-schema report.

---

## Key Findings

* **Entry-Level Market Share (Q3):** Roughly **13%** of tech and data postings that specify a seniority level are entry or junior (`Entry share of stated %`).
* **Best Entry-Level Data Role (Q3, Q8):** **Data Analyst** provides the most accessible entry point into data-**14.31%** of all Data Analyst postings are entry level (**20.02%** of those stating a level), highest among core data roles, whereas **Data Engineer** is lowest at **7.03%**.
* **Core Entry-Level Data Analyst Stack (Q1, Q10):** The top 5 skills requested for entry-level Data Analyst roles are **SQL (42%), Data Visualization (35%), Power BI (26%), Excel (25%), and Python (24%)**.
* **Data & AI/ML Market Footprint (Q6):** Core Data and AI/ML roles account for roughly half of the charted technical market across the 12-month reporting window.
* **Compensation & Work Mode Guardrails (Q13, Q14):** Salary insights are restricted strictly to postings disclosing valid pay figures and suppressed whenever sample sizes fall below `MIN_N = 30`, ensuring small-sample outliers do not distort role or seniority medians.

---

## Data Cleaning Funnel

| Stage | Row Count | Technique & Tools |
| :--- | :---: | :--- |
| **0. Raw Postings** | `9,156,395` | Source dataset (`all.parquet`) from Stapply Data (CC0) |
| **1. Date Window** | `6,202,740` | Filtered to `2020-01-01` – `2026-12-01` in UTC via Python & DuckDB SQL |
| **2. Tech Titles Extracted** | `466,876` | Single-pass regex title rules (include, exclude, and guard lists) in DuckDB |
| **3. Deduplication (`global_id`)** | `466,876` | Unique-ID check in pandas (`0` duplicates found) |
| **4. Composite Deduplication** | `435,709` | Grouped on `company + title + location`; prioritized rows with valid salary and description, then earliest `posted_at` (`31,167` duplicates removed) |
| **5. Report Window** | `Last 12 Months` | Scoped to Dec 2025 – Nov 2026 (excluding partial trailing months) |

---

## Project Brief

### Problem It Solves

Raw job-posting datasets are noisy: duplicated across job boards and locations, mixed across languages, inconsistent in pay units and currencies, and prone to false-positive keyword matches (such as non-tech "security guard" titles or ambiguous terms like *Go*, *React*, or *Spark*). Job seekers and analysts cannot reliably see from raw feeds which roles are hiring, which skills define each role, or how much of the market is open to junior talent. This project builds an auditable transformation layer from raw Parquet files to statistical outputs and an interactive Power BI report.

### Target Audience

* **Job Seekers & Early-Career Data / AI Professionals:** Identify high-opportunity entry-level roles, core skill requirements, and top hiring markets.
* **Career Coaches, Educators & Bootcamps:** Align curricula with verified employer demand rather than anecdotal trends.
* **Talent Acquisition & Market Analysts:** Benchmark role mix, seniority distribution, work modes, and disclosed compensation across countries.

### Business Rules & Guardrails

* **Role Filtering & Rescue Rules:** Retain tech, data, IT, and AI/ML roles; rescue legitimate hybrid titles (e.g., *Data Engineer - Manufacturing*, *Chief Information Security Officer*) while filtering out data-entry and physical-security noise.
* **Language Standardization:** Retain English-language titles only (normalizing currency symbols and accents while dropping non-Latin or non-English titles).
* **Deterministic Deduplication:** Resolve repeated postings by keeping records with disclosed salary and full descriptions first, followed by earliest posting timestamp.
* **Description-Only Skill Extraction:** Extract skills strictly from job descriptions (never injected from external benchmarks) and compute skill share against postings containing descriptions.
* **Seniority Inference:** Classify seniority from job titles first, falling back to description heuristics (years of experience and level phrasing) when titles are silent, tracked via `seniority_source`.
* **Salary Normalization:** Convert disclosed pay to annual USD using static FX rates, pay-period multipliers, and country-tier plausibility bounds.
* **Small-Sample Suppression:** Suppress shares and medians where group size `n < 30` (`MIN_N = 30`), exclude `Other / Unclassified` from comparative charts via `is_charted_role`, and retain missing work modes explicitly as `Unknown`.

---

## Questions Answered

### Core Report Questions

| # | Question | Power BI Page / Charts |
| :--- | :--- | :--- |
| **Q1** | Which skills appear most for Data Analyst, Data Scientist, and ML / AI Engineer roles? | Skills & Demand (`Chart 4`, supporting: `14, 15, 5`) |
| **Q2** | Which countries have the most openings (last 12 months and last month)? | Overview (`Chart 2a`, supporting: `1a, 1b, 2, 18, 12b`) |
| **Q3** | What share of roles are entry or junior level? | Seniority & Overview (`Charts 17c, 17a`, supporting: `8, 6, 17b, 9, 7`) |
| **Q4** | How does demand for key skills change over the months collected? | Skills & Demand (`Charts 5b, 16`, supporting: `5, 3a, 3b`) |
| **Q5** | Which skills are requested together (co-occurrence)? | Skills & Demand (`Chart 13`, supporting: `15`) |

### Extended Market Questions

| # | Question | Supporting Charts |
| :--- | :--- | :--- |
| **Q6** | Which roles make up the market, and what share do Data & AI/ML roles take? | `1a, 1b` |
| **Q7** | How does the role mix change month by month and year-over-year? | `3a, 3b` |
| **Q8** | Which seniority levels does each role hire for? | `17a, 8` |
| **Q9** | How do requested skills shift across seniority levels? | `6, 7, 9` |
| **Q10** | Which skills do entry-level postings request compared with all postings? | `17b` |
| **Q11** | Which skills uniquely define each role (skill lift vs. market)? | `14` |
| **Q12** | How similar are roles based on their skill profiles (Jaccard similarity)? | `15` |
| **Q13** | What do roles pay by role, seniority, and country? | `10, 11` |
| **Q14** | What is the breakdown of Remote, Hybrid, and On-site work by role? | `12a, 12b, 12c` |
| **Q15** | What does the Saudi / GCC tech hiring market look like? | `18a, 18b` |
| **Q16** | Which companies hire the most for each role? | `19` |
| **Q17** | How do external public skill benchmarks compare with actual job postings? | `20` |
| **Q18** | How well does a target skill set cover each role, and what gaps remain? | `21` |

---

## Pipeline Architecture

| Phase | Implementation |
| :--- | :--- |
| **1. Problem Definition** | Business requirements, KPI definitions (`Entry share %` vs. `Entry share of stated %`), and sample-size rules |
| **2. Data Acquisition & Prep** | **Notebook 01:** DuckDB single-pass extraction, regex filtering, pandas deduplication, role/seniority/work-mode classification, and USD salary normalization |
| **3. Statistical Analysis** | **Notebook 02:** 12-month windowing, skill explosion, co-occurrence/lift metrics, and dual-scope chart generation (`_all` vs. `_focus`) |
| **4. Validation & QA** | Pipeline `assert` checks (unique `posting_id`, valid skill vocabulary, zero guard-word leaks, plausible salary bounds) |
| **5. BI Deployment** | Star-schema export (`fact_postings`, `fact_posting_skill`, `dim_role`, `dim_seniority`, `dim_country`) into Power BI |

### Notebook 01: Cleaning & Feature Engineering
1. **DuckDB Single-Pass Extraction:** Scans `data/raw/all.parquet` once using non-alphanumeric boundary regexes (`bnd`), hard/soft exclusion rules with rescue anchors, and case-sensitive context patterns for ambiguous skills (`R`, `Go`, `Spark`, `RAG`, `SAS`). Writes `tech_jobs_raw.parquet`.
2. **pandas Standardization & Deduplication:** Cleans English titles, deduplicates on `global_id` and `company | title | location`, assigns primary role (first match wins from specific to broad families), infers seniority from title/description, classifies work mode (`Remote`, `Hybrid`, `On-Site`, `Unknown`), and normalizes annual USD salaries.
3. **Checkpoint & Benchmark Audit:** Compares extracted skill frequencies against an external 2026 benchmark (`benchmark_gap.csv`) and writes `data/processed/clean_data_jobs.parquet`.

### Notebook 02: Analysis, Visualization & Power BI Export
* Filters to the **last `WINDOW_MONTHS = 12` complete months** (`Dec 2025 – Nov 2026`), retaining the prior 12 months exclusively for year-over-year comparisons (`Chart 3b`).
* Generates both `_all` (all charted roles, excluding `Other / Unclassified` everywhere except the 100% market-share pie) and `_focus` (core Data & AI/ML roles: Data Analyst, Data Scientist, Data Engineer, ML Engineer, AI Engineer) outputs.
* Suppresses groups below `MIN_N = 30` and months below `MIN_MONTH_N = 100`.
* Exports chart CSVs, high-resolution PNG figures, `chart_manifest.csv`, `analysis_run_info.json`, and Power BI star-schema tables.

---

## Repository Structure

```text
.
├── notebooks/
│   ├── Cleaning_(EDA).ipynb            # DuckDB extraction, pandas cleaning, classification & EDA
│   └── Analysis_Charts.ipynb         # 12-month analysis, matplotlib figures & Power BI export
├── data/
│   ├── raw/                             # all.parquet (source) - gitignored
│   ├── interim/                         # tech_jobs_raw.parquet, cached benchmark - gitignored
│   ├── processed/                       # clean_data_jobs.parquet - gitignored
│   └── outputs/
│       ├── benchmark_gap.csv
│       ├── data_funnel.csv              # Row counts for each data-cleaning funnel stage
│       ├── default_tier_countries.csv   # Country tier assignments used for salary validation
│       ├── chart_manifest.csv           # Manifest of all generated figures
│       ├── analysis_run_info.json       # Window boundaries, row counts & thresholds
│       ├── charts/                      # Underlying CSV data for every chart
│       ├── figures/                     # Exported PNG charts (_all and _focus)
│       └── powerbi/                     # Power BI star-schema tables
│           ├── fact_postings.csv
│           ├── fact_posting_skill.csv
│           ├── dim_role.csv
│           ├── dim_seniority.csv
│           └── dim_country.csv
└── README.md
```

---

## How to Run

1. Place the raw dataset at `data/raw/all.parquet`.
2. Execute **`notebooks/Cleaning_(EDA).ipynb`** from top to bottom to produce `data/processed/clean_data_jobs.parquet`.
3. Execute **`notebooks/Analysis_Charts.ipynb`** (*Restart and Run All*). Configurable parameters (`WINDOW_MONTHS`, `MIN_N`, focus roles, and `MY_SKILLS`) are centralized in the first code cell.
4. Load the tables in `data/outputs/powerbi/` into Power BI and link relationships on `posting_id`, `country_iso`, `role`, and `skill`. Use `dim_role[is_charted_role]` to exclude `Other / Unclassified` on comparative visuals and `dim_role[is_focus_role]` to isolate core Data & AI/ML roles.

---

## Methodology Notes & Limitations

* **12-Month Window:** Findings reflect the trailing 12 complete months (`Dec 2025 – Nov 2026`) rather than multi-year historical totals; year-over-year comparison is scoped to `Chart 3b`.
* **Rule-Based Classification:** Roles and seniority levels are derived from deterministic title and description patterns rather than a standardized HR taxonomy.
* **Country Granularity:** Geographic analysis is aggregated at the `country_iso` level.
* **Salary Disclosure Bias:** Compensation metrics reflect only the subset of postings that disclose valid pay (~6.9% of cleaned postings) and should not be interpreted as a random sample of all market salaries.
* **Static FX & Benchmark Reference:** Currency conversions rely on a static `fx_to_usd` lookup table, and the external 2026 benchmark dataset is used solely for comparative validation.
* **Postings vs. Headcount:** Counts represent deduplicated job postings rather than total open seats.

---

## Acknowledgements

* **Dataset:** Global job postings from [Stapply Data](https://storage.stapply.ai/jobs/v1/all.parquet) (CC0).
* **Benchmark Reference:** 2026 role-skills benchmark (`yash2111/most-in-demand-skills-2026` on Hugging Face), used strictly for post-extraction comparison.
* **Stack:** DuckDB, pandas, NumPy, matplotlib, Power BI, and Jupyter.

## Author

**Ibrahim Ahmat** — [LinkedIn](https://www.linkedin.com/in/ibrahim-ahmat/) | [GitHub](https://github.com/ibr5500/jobs-radar)
