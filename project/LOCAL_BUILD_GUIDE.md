# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Read fixed extract, verify five years and six topic columns; unpivot to 30 year-topic rows.
2. For each year rank counts; compute gap = max topic count minus topic count and relative-to-max = topic/max topic count; label as benchmark, not compliance or coverage rate.
3. Calculate count change from prior year; compare ranks and persistent gaps; note registry year and cohort variation.
4. Do not divide by unique statements or total organisations from other tables: units/cohorts differ; no non-compliance inference.
5. Propose two checklist priorities, sample evidence questions and an internal review cadence.



**Expected cleaned grain:** one registry year × topic after unpivot. **Columns:** `registry_year,topic,declared_count`. Save to `data/processed/clean_data.csv`.

**Output columns:** `registry_year,topic,declared_count,max_topic_count,gap_to_max,relative_to_max,rank,prior_year_count,change_count`. Save to `outputs/summary.csv`.

**Worked example — not source data:** If maximum topic count is 1,000 and KPI topic count 700, gap=300 and relative benchmark=70%; this is not a compliance rate.

Use source documentation for definitions. Do not quietly drop rows: record exclusions and reasons. Avoid putting raw external data into your public repository unless redistribution is permitted.
