# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Open included five-row CSV. Power Query: select registry_year, Unpivot Other Columns; rename attribute to topic and value to declared_count. Pivot by year for visual.
2. For each year calculate max with MAXIFS or group, gap=max-count, relative_to_max=count/max. Add descending dense rank (ties equal) and ascending dense rank for bottom-two rule. Use previous year same topic for change.
3. Count bottom-two years per topic, sort by rule; draft two questions that ask for actual supporting documents instead of a declaration.

**Scope**: UK Home Office modern slavery statement registry, aggregate six recommended topic counts, registry years 2021–2025. Self-declarations, not audited compliance; no company-level judgement.

**Illustrative calculation:** If maximum topic count is 1,000 and KPI topic count 700, gap=300 and relative benchmark=70%; this is not a compliance rate.

**Output contract:** [analysis specification](ANALYSIS_SPECIFICATION.md) and [deliverables](DELIVERABLES.md). Export exact required CSVs, not just screenshots. Record excluded rows, preserve source and rerun workflow.