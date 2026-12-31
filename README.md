# Corporate Disclosure Assurance

**Project:** MTL-SOLO-DA-099 · **Solo** · ESG · governance / compliance analyst · **Level:** beginner–intermediate · **Estimated effort:** 5–7 hours

## 1. The case study

You are the analyst commissioned by the **Responsible Sourcing Lead**. A corporate reporting team is designing a supplier disclosure checklist and needs evidence of which recommended modern-slavery reporting topics are least frequently self-declared in the public registry.

**Business decision:** Prioritise two topics for checklist strengthening and define evidence requests for each.

This is a simulated business commission using real public data, not a claim of work commissioned by the data publisher. One participant owns all stages; no team, paid cloud service or advanced machine learning is required.

**Scope:** UK Home Office modern slavery statement registry, aggregate six recommended topic counts, registry years 2021–2025. Self-declarations, not audited compliance; no company-level judgement.

## 2. Get the data first

## Exact input files

| Local filename | Official source |
|---|---|
| `registry_topics_2021_2025.csv` | [Open/download](https://modern-slavery-statement-registry.service.gov.uk/download-data?dataKey=OrganisationsByRecommendedTopics) |

**Publisher page:** [Source and documentation](https://modern-slavery-statement-registry.service.gov.uk/data-about-modern-slavery-statement-registry)

**Fallback:** [Publisher or documented alternative](https://modern-slavery-statement-registry.service.gov.uk/download)

**Expected size/scope:** Included five-row aggregate CSV; official CSV also available; no bulk statements needed.

No download required; data/raw/registry_topics_2021_2025.csv is supplied (transcribed from registry table 31 Dec 2026). Alternatively click direct CSV or scroll to Organisations that have self-declared their statement covers the 6 recommended topics > Download data on organisations that have covered 6 recommended topics (CSV). Keep 2021–2025; page updates daily.

**Required data fields:** registry_year,supply_chains,policies,risk_assessment,due_diligence,training,kpis (counts of organisations self-declaring topic).

**Licence and attribution:** GOV.UK aggregate public sector information under OGL v3.0 unless otherwise stated; credit Home Office and record extraction date; no reproduction of third-party company statements. https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

**Data readiness (31 December 2026):** READY — a fixed, real-source CSV is included.


Read [download guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md) before importing. Start directly with the included CSV. Raw data goes in `data/raw/`. 

## 3. Questions to answer

Q1 — Which topic consistently has lowest self-declared count?

Q2 — What is the gap to the leading topic per year?

Q3 — Which topic shows greatest count change?

Q4 — Which gaps persist across years?

Q5 — What specific evidence should suppliers be asked to provide?

## 4. How to complete the project

1. Read fixed extract, verify five years and six topic columns; unpivot to 30 year-topic rows.
2. For each year rank counts; compute gap = max topic count minus topic count and relative-to-max = topic/max topic count; label as benchmark, not compliance or coverage rate.
3. Calculate count change from prior year; compare ranks and persistent gaps; note registry year and cohort variation.
4. Do not divide by unique statements or total organisations from other tables: units/cohorts differ; no non-compliance inference.
5. Propose two checklist priorities, sample evidence questions and an internal review cadence.

**Illustrative calculation (fictional numbers):** If maximum topic count is 1,000 and KPI topic count 700, gap=300 and relative benchmark=70%; this is not a compliance rate.

Recommended tools: Excel/LibreOffice for small CSVs, Power Query for JSON and workbooks, or Python/pandas or SQL. Choose one reproducible workflow; Power BI is optional for visuals, not a requirement.

## 5. Deliverables

| ID | Deliverable and exact submission location | Minimum acceptance |
|---|---|---|
| D1 | `docs/01-discovery/analysis_plan.md` + completed `data/source_manifest.csv` | Decision, Q1–Q5, scope, source URLs, actual download date and version, row counts, exclusions and data limitations. |
| D2 | `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql` plus import/run instructions; `data/processed/clean_data.csv` | Repeatable source-to-clean-to-output workflow; cleaned grain: one registry year × topic after unpivot; fields as specified below. |
| D3 | `outputs/summary.csv` + `outputs/report.pdf` (or `report.md`) + editable analysis file | All Q1–Q5 answered with correct values, counts, denominators; three relevant visuals: Topic-year heatmap, ranked 2025 gap, topic trend. |
| D4 | `docs/03-validation/test_results.csv` + `outputs/quality_log.csv` | T1–T5 passed or exception justified; at least five traced source checks; corrections/exclusions logged. |
| D5 | `outputs/recommendations.md` | 2–3 decision-ready actions, each with evidence, owner, timeframe, follow-up KPI and limitation. |
| D6 | `submission/FINAL_SUBMISSION.md` | Link to own repo/workspace; run instructions, file links, source credit and self-assessment; no raw restricted files. |

Clean CSV columns: `registry_year,topic,declared_count`.

Summary CSV columns: `registry_year,topic,declared_count,max_topic_count,gap_to_max,relative_to_max,rank,prior_year_count,change_count`.

Quality log columns: `check_id,issue,affected_rows,action,evidence`.


## 6. Acceptance and success

T1 — Five years × six topics = 30 unique rows; all counts integer non-negative.

T2 — Rank and max-gap correct within each year; relative benchmark ≤1.

T3 — 2021 change blank; compare years only, not cross-topic sum.

T4 — Reconcile five values to source fixed table; document live revisions.

T5 — No count of missing firms or compliance rate, no named-company claims.

Success means evidence is complete, traceable, repeatable and actionable. No target business improvement is assumed from historical data. Read [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [assessment rubric](project/ASSESSMENT_RUBRIC.md).

## 7. Where to work

- [Getting started](project/GETTING_STARTED.md) and [local build](project/LOCAL_BUILD_GUIDE.md)
- [Business context](project/BUSINESS_CONTEXT.md) and [project brief](project/PROJECT_BRIEF.md)
- [Data sources](data/DATA_SOURCES.md), [download guide](data/DOWNLOAD_GUIDE.md), [source register](data/SOURCE_REGISTER.md)
- [Deliverables](project/DELIVERABLES.md), [traceability](project/REQUIREMENTS_TRACEABILITY.md), [success metrics](project/SUCCESS_METRICS.md)
- [Analysis](analysis/README.md), [outputs](outputs/README.md), [tests](tests/README.md)

## 8. Submission

Use your own authorised workspace/repository; preserve the original Mettelo brief. Complete [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission](submission/FINAL_SUBMISSION.md). Do not share private data, raw restricted files or credentials. Credit Mettelo as the project brief and the original publisher as data source.
