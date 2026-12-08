# Global Tech & Data Hiring Intelligence (Jobs Radar)

An end-to-end ETL, analysis and BI pipeline built with **DuckDB**, **pandas**, **NumPy**, **matplotlib** and **Power BI**. It turns ~8.8M raw global job postings into a clean table of tech, data and AI/ML postings, extracts skills from job descriptions, and answers hiring-market questions for the **last 12 complete months** with reproducible charts, tables and Power BI tables.

## Project Brief

### Problem It Solves

Raw job-posting data is noisy: duplicated across boards and locations, mixed in language, inconsistent in salary units and currencies, and full of false-positive keyword matches (non-tech "security" guard titles, ambiguous skill words such as *go*, *react* or *spark*). Someone entering the data / AI market cannot see from raw postings which roles are hiring, which skills matter for each role, how much of the market is open to beginners, or where the openings are. This project builds a clean, auditable layer from raw postings to charts and BI-ready tables, so those answers can be checked.

### Who Needs It

- **Job seekers and early-career data / AI professionals:** see which skills each role asks for, which roles are open to entry-level candidates, and where the openings are.
- **Career coaches, educators and bootcamps:** align training with current employer demand.
- **Talent acquisition and market analysts:** compare roles, seniority, work modes and pay across countries.

### Business Requirements

- Keep tech, data, IT and AI/ML roles, audit what was excluded, and rescue legitimate titles (for example *Data Engineer - Manufacturing* or *Chief Information Security Officer*) while dropping guard and data-entry noise.
- Keep English-language titles only (accents and currency signs in an English title are fine).
- Deduplicate deterministically, preferring rows that have salary figures and a full description.
- Extract skills **only from job descriptions** (never from an external benchmark) and measure skill prevalence with postings that have a description as the denominator.
- Classify every posting into one role and one seniority level (from the title, rescued from the description when the title is silent).
- Normalise disclosed salaries to annual USD with static FX rates, pay-period multipliers and country-tier plausibility bounds.
- Hide any share or median when its group has fewer than `MIN_N = 30` postings, and keep missing work mode as `Unknown`.
- Export clean Parquet checkpoints, chart CSVs, chart images and a Power BI star schema.

### Questions It Answers

**Report questions**

| # | Question | Main charts |
|---|---|---|
| Q1 | Which skills appear most for Data Analyst, Data Scientist and ML / AI Engineer roles? | 4 (supporting: 14, 15, 5) |
| Q2 | Which countries have the most openings (last 12 months, and last month)? | 2a (supporting: 1a, 1b, 2, 18, 12b) |
| Q3 | What share of roles are entry or junior level? | 17c, 17a (supporting: 8, 6, 17b, 9, 7) |
| Q4 | How does demand for key skills change over the months collected? | 5b, 16 (supporting: 5, 3a, 3b) |
| Q5 | Which skills are requested together? | 13 (supporting: 15) |

**Extra questions**

| # | Question | Charts |
|---|---|---|
| Q6 | Which roles make up the market, and what share do the Data & AI/ML roles take? | 1a, 1b |
| Q7 | How does the role mix change month by month, and against last year? | 3a, 3b |
| Q8 | Which seniority levels does each role hire for? | 17a, 8 |
| Q9 | Do the skills asked for change with seniority? | 6, 7, 9 |
| Q10 | Which skills do entry-level postings ask for, compared with all postings? | 17b |
| Q11 | Which skills define each role, not just the common ones? | 14 |
| Q12 | How similar are the roles in the skills they ask for? | 15 |
| Q13 | What do the roles pay, by seniority and by country? | 10, 11 |
| Q14 | How much remote, hybrid and on-site work is there? | 12a, 12b, 12c |
| Q15 | What does the Saudi / GCC market look like? | 18a, 18b |
| Q16 | Which companies hire the most for each role? | 19 |
| Q17 | Do public skill benchmarks match what postings ask for? | 20 |
| Q18 | How well do my skills cover each role, and what am I missing? | 21 |

### Success Criteria

- Pipeline `assert` checks pass: unique `posting_id`, no skill outside the skills list, no guard / data-entry leaks, no out-of-bounds salaries, no unknown seniority labels.
- `clean_data_jobs.parquet`, chart CSVs, chart images, `chart_manifest.csv` and the Power BI tables regenerate end to end from the two notebooks.
- Every chart states its caveats in its footer: title-based roles, salary only for the disclosing minority, static FX, small-sample suppression, and the date window.

---

## Project Phases

| Phase | Where it happens |
|---|---|
| 1. Problem definition and business requirements | This README (brief, requirements, questions) |
| 2. Data acquisition and preparation | Notebook 01: DuckDB extraction, title filter, dedup, English filter, role, seniority, work mode, salary |
| 3. Analysis (the model-development step for a SQL + BI project) | Notebook 02: skill, role, seniority, salary and country analysis in pandas |
| 4. Evaluation and refinement | Assert checks, unit tests on title and skill rules, minimum-n rules, chart review against the report questions |
| 5. Deployment and monitoring | Power BI star schema, `chart_manifest.csv` and `analysis_run_info.json` for each run |

---

## Pipeline Overview

### Notebook 01: cleaning and EDA

1. **DuckDB single-pass extraction.** Scans `data/raw/all.parquet` once: filters titles with non-alphanumeric boundary regexes (`bnd`), applies hard exclusions (data entry, retail sales, cashiers) and soft exclusions with rescue anchors, and extracts description-level skills (`skills`, `skill_count`). Ambiguous terms (`R`, `Go`, `Spark`, `RAG`, `SAS`) use case-sensitive context patterns. Output: `tech_jobs_raw.parquet`. DuckDB is used only up to this point.
2. **pandas from here on.**
   - Title tidy and English filter (currency signs removed, accents stripped, non-Latin and foreign-word titles dropped).
   - Deterministic deduplication: sort by has-salary, has-description, earliest `posted_at`; keep the first per `global_id`, then per `company | title | location`.
   - **Role** (first match wins, specific roles before broad families): Data Analyst, Data Scientist, Data Engineer, ML Engineer, AI Engineer, BI / Reporting, Business / Systems Analyst, Software Engineering, Cloud / DevOps / Infra, Cybersecurity, Product / Project / Design, QA & IT Ops, Solutions & Field Engineering, Hardware / Embedded / Robotics, Other Data & Analytics, Other / Unclassified.
   - **Seniority** from the title (Executive / Head / Director, Staff / Principal / Architect, Lead / Manager, Senior, Mid-level, Entry / Junior / Intern), rescued from the description (years of experience asked, entry / mid / senior wording) when the title is silent; `seniority_source` records where each label came from.
   - **Work mode** (Remote, Hybrid, On-Site, Unknown) and annual USD salary normalisation by country tier.
3. **Benchmark gap and checkpoint.** Compares extracted skill shares with an external 2026 role-skills benchmark (`benchmark_gap.csv`) and saves `data/processed/clean_data_jobs.parquet` with assert sanity checks.

### Notebook 02: analysis and charts (pandas only)

- Loads the clean table and **keeps only the last `WINDOW_MONTHS = 12` complete months** (a partial last month is left out). The 12 months before the window are kept only for year-on-year charts (3b).
- Builds a posting-skill table (one row per posting and skill) with `explode`.
- Draws every chart in **two versions**:
  - `_all`: all roles together. **Other / Unclassified is left out of every chart except the pie (1a)**, so the pie adds to 100%.
  - `_focus`: only the five focus roles (Data Analyst, Data Scientist, ML Engineer, AI Engineer, Data Engineer), with every share and ranking computed inside those postings only.
- Hides any share or median with fewer than `MIN_N = 30` postings and any month with fewer than `MIN_MONTH_N = 100` postings.
- Exports each chart's numbers (CSV), picture (PNG), a chart list (`chart_manifest.csv`), a run summary (`analysis_run_info.json`) and the Power BI tables.
- Colours follow one fixed palette (the same role or seniority always has the same colour), one-hue light-to-dark scales for magnitude, and no dual axes.

---

## Key Findings

> Fill this section after the final run, using the charts in `data/outputs/figures/`. One line per report question, each with the chart it comes from.

- **Q1 (skills by role):** _TODO_
- **Q2 (countries with most openings):** _TODO_
- **Q3 (entry / junior share):** _TODO_
- **Q4 (skill demand over the months):** _TODO_
- **Q5 (skills requested together):** _TODO_

---

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_cleaning_eda.ipynb            # DuckDB extraction, then pandas cleaning and EDA
│   └── 02_analysis_charts.ipynb         # pandas charts, both versions, last 12 months
├── data/
│   ├── raw/                             # all.parquet (source) - gitignored
│   ├── interim/                         # tech_jobs_raw.parquet, cached benchmark - gitignored
│   ├── processed/                       # clean_data_jobs.parquet - gitignored
│   └── outputs/
│       ├── benchmark_gap.csv
│       ├── chart_manifest.csv           # every figure drawn in the run
│       ├── analysis_run_info.json       # window, row counts, thresholds
│       ├── charts/                      # one CSV per chart (numbers behind it)
│       ├── figures/                     # one PNG per chart (_all and _focus)
│       └── powerbi/
│           ├── fact_postings.parquet
│           ├── fact_posting_skill.parquet
│           ├── dim_country.csv
│           ├── dim_role.csv
│           └── dim_seniority.csv
└── README.md
```

Adjust the notebook file names to match your repository.

## How to Run

1. Put the raw dataset at `data/raw/all.parquet`.
2. Run **notebook 01** from the top. It writes `data/processed/clean_data_jobs.parquet`.
3. Run **notebook 02** from the top (*Restart and Run All*). Everything you may want to change (window length, minimum sizes, focus roles, your own skills list `MY_SKILLS`) is in the configuration block of its first code cell.
4. Load `data/outputs/powerbi/` into Power BI and relate the tables on `posting_id`, `country_iso`, `role` and `skill`. `dim_role` marks the focus roles (`is_focus_role`) and the roles the charts leave out (`is_charted_role`).

## Methodology Notes and Limitations

- **Last 12 months only.** The project describes the current market, not multi-year trends. Year-on-year comparison is limited to chart 3b. Months with fewer than 100 postings are left out of monthly trends.
- **Title-based roles.** `role` comes from title patterns, not a standard taxonomy. Seniority comes from the title, or from the description when the title is silent, so some labels are inferred.
- **Country-level, not city-level.** The clean table has `country_iso` but no city column, so Q2 is answered by country.
- **Salary disclosure bias.** Salary charts use only the minority of postings that disclose valid pay (about 6.9% of cleaned postings in the first full run) and are not a random sample.
- **Static FX and benchmark snapshot.** Currency conversion uses a static `fx_to_usd` table (record the rate date before reporting), and the role-skill benchmark is an external 2026 snapshot used only for comparison.
- **Postings, not headcount.** Counts are distinct company-title-location postings after deduplication.
- **Work mode.** Missing values stay `Unknown` and are shown, not hidden.

## Acknowledgements

### Data Sources

- **Global job postings (`https://storage.stapply.ai/jobs/v1/all.parquet`):** ~8.8M raw postings. Add the exact collection period and licensing terms here before public distribution.
- **2026 role-skills benchmark (`skills-2026-by-role.csv`):** from Hugging Face (`yash2111/most-in-demand-skills-2026`), used only as a comparison reference and never injected into posting-level skills.

### Technologies

- **DuckDB** for single-pass filtering, regex matching and Parquet processing.
- **pandas and NumPy** for cleaning, deduplication, classification, salary normalisation and every chart table.
- **matplotlib** for the charts, **Power BI** for the dashboard, **Jupyter and Python** for development and documentation.

### Disclaimer

Static foreign-exchange rates are reference snapshots and should be dated in any published report. Findings describe patterns in the processed dataset and are not financial or career advice.

## Author

**Ibrahim Ahmat** on [LinkedIn](https://www.linkedin.com/in/ibrahim-ahmat/).
