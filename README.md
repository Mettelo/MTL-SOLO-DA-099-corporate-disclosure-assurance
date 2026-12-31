# Corporate Disclosure Assurance

**Project:** MTL-SOLO-DA-099 · **Solo** · ESG · governance / compliance analyst · **Level:** beginner–intermediate · **Estimated effort:** 5–7 hours

## 1. The problem you will solve
You are a solo analyst reporting to the **Responsible Sourcing Lead** in a simulated commission using real published data.

A responsible sourcing lead is revising the supplier modern-slavery disclosure checklist. Public registry totals show how often organisations self-declare the six recommended topics, but they do not measure verified legal compliance. Identify the two persistent relative gaps and translate them into specific evidence requests rather than labelling companies as non-compliant.

**Decision and success outcome:** Count how often each topic is in bottom two by declared count across 2021–2025 (dense rank; ties at bottom boundary included). Rank by number of bottom-two years, then largest latest-year gap to leader and topic name. Select two and propose one example document and one specific assurance question per topic.

**Scope:** UK Home Office modern slavery statement registry, aggregate six recommended topic counts, registry years 2021–2025. Self-declarations, not audited compliance; no company-level judgement.

## 2. Get your data before analysis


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




Follow [exact download and access guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md). Open approved files, inspect five source rows/cells, record provenance and source fields, then start analysis. Do not use an unapproved substitute. 

## 3. Business questions
Q1. Which topic counts are lowest each year?

Q2. What are absolute gaps to the leading topic per year?

Q3. Which topics changed in count since previous year?

Q4. Which topics have most years in bottom two?

Q5. Which two supplier checklist questions and evidence requests should be prioritised?

## 4. How to complete it
1. Open included five-row CSV. Power Query: select registry_year, Unpivot Other Columns; rename attribute to topic and value to declared_count. Pivot by year for visual.
2. For each year calculate max with MAXIFS or group, gap=max-count, relative_to_max=count/max. Add descending dense rank (ties equal) and ascending dense rank for bottom-two rule. Use previous year same topic for change.
3. Count bottom-two years per topic, sort by rule; draft two questions that ask for actual supporting documents instead of a declaration.

Illustrative example (fictional numbers): If maximum topic count is 1,000 and KPI topic count 700, gap=300 and relative benchmark=70%; this is not a compliance rate.

Tools: Excel/Power Query, Python or SQL; one reproducible approach is sufficient. Power BI optional. [Detailed analysis/output specification](project/ANALYSIS_SPECIFICATION.md) and [local build guide](project/LOCAL_BUILD_GUIDE.md).

## 5. Deliverables
| ID | Required files | Specific acceptance evidence |
|---|---|---|
| D1 | `docs/01-discovery/requirements.md`, `data/metadata/SOURCE_MANIFEST.md`, `data/source_manifest.csv` | Stakeholder, decision, Q1–Q5, scope/field mapping; filenames, source/version, retrieval date, size/hash, row counts, five source checks and licence/portal access. |
| D2 | Editable `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql`; `data/processed/clean_data.csv`; `docs/02-implementation/method_log.md` | Reproducible from approved source, grain one registry year × topic after unpivot; all filters/formulas/exclusion logic documented. |
| D3 | `outputs/summary.csv`, `outputs/topic_persistence.csv`, `outputs/supplier_checklist.csv`, `outputs/data_quality.csv`, `outputs/quality_log.csv`, `outputs/report.pdf` or `outputs/report.md` | Exactly specified headers/rows and all five questions answered quantitatively. Three required visuals (below) and source/period/units/denominators labelled. |
| D4 | `docs/03-validation/test_results.csv`, `docs/03-validation/source_spot_checks.csv` | T1–T5 expected, actual, evidence, pass/fail/blocked and disposition; ≥5 independent checks, no unresolved material issue. |
| D5 | `docs/04-handover/recommendation.md` | Apply stated prioritisation rule; actual value, comparator, linked evidence, owner, next step, due date or timeframe, follow-up metric and limitation for each proposed review. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Assigned delivery repository under Mettelo, exact final commit SHA/tag, artifact links, source/AI disclosure and repeatability instructions. |

### Exact CSV outputs

| Path | Columns in order | Grain/required coverage |
|---|---|---|
| `data/processed/clean_data.csv` | `registry_year,topic,declared_count` | one registry year × topic after unpivot |
| `outputs/summary.csv` | `registry_year,topic,declared_count,max_topic_count,gap_to_max,relative_to_max,rank,prior_year_count,change_count` | 30 registry-year/topic observations |
| `outputs/topic_persistence.csv` | `topic,bottom_two_years,latest_count,latest_max_count,latest_gap,latest_rank,priority_rank` | One row per six topics, rank rule recorded. |
| `outputs/supplier_checklist.csv` | `priority_topic,question,evidence_requested,review_owner,review_frequency,limitation` | Two topic-linked requirements, no compliance finding. |
| `outputs/data_quality.csv` | `check_id,input_count,retained_count,excluded_count,missing_count,reason,unit` | One row per meaningful filter or quality check; don't add overlapping counts. |
| `outputs/quality_log.csv` | `check_id,issue,affected_rows,action,evidence` | One row per material issue or empty header if none. |
| `docs/03-validation/source_spot_checks.csv` | `check_id,source_file,source_locator,metric,expected,actual,status,evidence` | At least five independent checks. |

Use blank CSV cells for not available, not zero. Record units: percentages as proportions unless header says pct/pp; `*_pp` is percentage-point number, `*_pct` is percentage number. Do not round before calculation; display in suitable units, with rounding noted.

### Decision pack
- One-page decision summary, followed by methods, data quality and limitations (2–4 pages total or equivalent Markdown).
- Chart 1: Six-topic declared-count trend by registry year.
- Chart 2: 2025 gap to leading topic (count).
- Chart 3: Bottom-two persistence by topic (years out of five).
- Each conclusion links to a relevant table/chart and numerical result, with scope/denominator.
- Provide editable source, not screenshot-only. Supporting tables must be exports of the analysis or traceable calculations.

## 6. Acceptance criteria
- T1: 5 unique years ×6 known topics after unpivot = 30 rows, integer counts ≥0; preserve source labels/mapping.
- T2: Per-year max_count, gap and relative-to-max recompute; max=0 => ratio null; descending dense rank, ties declared.
- T3: 2021 prior/change blank; later changes match previous count for same topic; no cross-topic sum interpreted as organisations.
- T4: Six persistence rows; bottom-two rule computed using rank ascending by count with dense ties (<=2); priority rank per stated tie-break.
- T5: Five source values checked; 2 evidence questions and documents linked; no compliance rate, missing-firm inference or named-company judgement.

Use [full acceptance criteria](project/ACCEPTANCE_CRITERIA.md), [assessment rubric](project/ASSESSMENT_RUBRIC.md) and validation log. Data ready, all D1–D6, correct checks, traceability and own Mettelo delivery repository are mandatory. Material errors block sign-off.

## 7. Submit your work
Create/use your assigned **private repository under the Mettelo GitHub organisation** (recommended naming pattern `MTL-SOLO-DA-099-<github-username>`, unless assigned another name). Never commit your solution to this master challenge. Accept invitation, select owner Mettelo, upload authored files, commit and tag `v1.0-mettelo-submission`. If organisation permission is missing, request provisioning. Submit exact URL, tag and final SHA using the designated Mettelo submission channel. Full [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission template](submission/FINAL_SUBMISSION.md).

## 8. Project navigation
[Getting started](project/GETTING_STARTED.md) · [Project brief](project/PROJECT_BRIEF.md) · [Data download](data/DOWNLOAD_GUIDE.md) · [Analysis specification](project/ANALYSIS_SPECIFICATION.md) · [Deliverables](project/DELIVERABLES.md) · [Acceptance](project/ACCEPTANCE_CRITERIA.md) · [Submission](submission/SUBMISSION_GUIDE.md)
