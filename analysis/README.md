# Analysis workspace

Create analysis.xlsx, analysis.ipynb or analysis.sql here; include instructions to reproduce all outputs. Follow [local build guide](../project/LOCAL_BUILD_GUIDE.md).

1. Read fixed extract, verify five years and six topic columns; unpivot to 30 year-topic rows.
2. For each year rank counts; compute gap = max topic count minus topic count and relative-to-max = topic/max topic count; label as benchmark, not compliance or coverage rate.
3. Calculate count change from prior year; compare ranks and persistent gaps; note registry year and cohort variation.
4. Do not divide by unique statements or total organisations from other tables: units/cohorts differ; no non-compliance inference.
5. Propose two checklist priorities, sample evidence questions and an internal review cadence.
