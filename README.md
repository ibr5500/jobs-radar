# Jobs Radar

A repeatable data and AI jobs intelligence project for Saudi Arabia.

## Project Brief

Jobs Radar analyzes real job postings to show employers' most-requested skills, locations, experience levels, and monthly hiring patterns for Data Analyst, Data Scientist, and ML/AI Engineer roles.

The project collects and cleans at least 400 postings, extracts and validates relevant skills, and turns the results into an accessible dashboard and a concise written report.

## Problem It Solves

Job seekers and graduates often lack a clear, data-based view of employer demand. They may spend time learning skills that are rarely requested, while universities, trainers, recruiters, and policy teams also have limited evidence about the Saudi data and AI labor market.

Jobs Radar replaces guesswork with a visible, repeatable view of real posting data.

## Who Needs It

- Job seekers and recent graduates
- University career offices
- Training providers and bootcamps
- Recruiters and hiring teams
- Policymakers and organizations tracking digital talent

## Business Requirements

1. Answer key labor-market questions from real Saudi job postings.
2. Provide a dashboard that a non-technical user can understand in about two minutes.
3. Build a repeatable pipeline that can be refreshed monthly.
4. Document the source, methodology, coverage, and limitations of the data.

## Questions Answered

- **Q1:** Which skills appear most for Data Analyst, Data Scientist, and ML/AI Engineer roles?
- **Q2:** Which cities have the most openings?
- **Q3:** What share of roles are entry or junior level?
- **Q4:** How does demand for key skills change over the collected months?
- **Q5:** Which skills are commonly requested together, such as SQL with Power BI?

## Success Criteria

- At least 400 cleaned and deduplicated job postings
- Skill-extraction accuracy of at least 85% on a hand-checked sample of 30 postings
- A 3-page dashboard published with a public link
- 3–5 written insights, each paired with a recommendation
- A final report published alongside the project

## Planned Deliverables

- Data collection and cleaning pipeline
- Standardized, deduplicated posting dataset
- Skill extraction results with validation notes
- Public, 3-page dashboard
- Written analysis and final report
- Methodology and data-limitations documentation

## Recommended Dashboard Structure

1. **Market overview:** Total postings, role mix, city coverage, and role-level distribution
2. **Skills analysis:** Most-requested skills by role and co-occurring skill pairs
3. **Hiring trends:** Monthly demand and changes in key skills

## Proposed Insights Format

For each insight:

1. State the observed result.
2. Quantify the result.
3. Explain the practical implication.
4. Give one specific recommendation.

## Data and Methodology

The pipeline should extract role title, location, experience level, posting date, and relevant skills from supported sources. Data should be cleaned, normalized, deduplicated, and summarized consistently.

Skills can include technical tools and concepts such as SQL, Python, Power BI, Excel, Tableau, cloud platforms, machine learning, statistics, and communication skills. A controlled skill taxonomy and hand-checked validation sample should be used to reduce ambiguity.

## Data Limitations

- Results reflect the sampled postings and may not represent the entire Saudi labor market.
- Job-posting volume is affected by source coverage, posting frequency, and how jobs are advertised.
- Skill mentions are not a direct measure of hiring outcomes or employer salaries.
- Titles and level labels may vary across employers and should be normalized carefully.
- Short collection periods may not establish a reliable long-term trend.
- Public links and source terms should be respected in all published outputs.

## Refresh Process

The intended monthly workflow is:

1. Collect new postings from approved sources.
2. Remove duplicates and outdated records.
3. Normalize titles, cities, levels, dates, and skills.
4. Re-run analysis and dashboard updates.
5. Re-check data quality and validate a sample.
6. Publish refreshed outputs and update the report's collection period.

## Suggested Technology Stack

- Python for collection, cleaning, and skill extraction
- pandas for data preparation
- SQL or a structured data file for storage
- Power BI, Tableau, or a similar tool for dashboards
- Markdown for methodology and final reporting

The final implementation may use alternative tools if they produce consistent, auditable, and reproducible results.

## Success Notes

Success means not only meeting the posting and dashboard targets, but also producing a transparent methodology, clearly stated limitations, and actionable recommendations that users can understand.