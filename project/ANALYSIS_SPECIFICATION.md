# Analysis specification — Corporate Disclosure Assurance

## Decision
Count how often each topic is in bottom two by declared count across 2021–2025 (dense rank; ties at bottom boundary included). Rank by number of bottom-two years, then largest latest-year gap to leader and topic name. Select two and propose one example document and one specific assurance question per topic.

## Walkthrough
1. Open included five-row CSV. Power Query: select registry_year, Unpivot Other Columns; rename attribute to topic and value to declared_count. Pivot by year for visual.
2. For each year calculate max with MAXIFS or group, gap=max-count, relative_to_max=count/max. Add descending dense rank (ties equal) and ascending dense rank for bottom-two rule. Use previous year same topic for change.
3. Count bottom-two years per topic, sort by rule; draft two questions that ask for actual supporting documents instead of a declaration.

**Illustrative calculation (fictional):** If maximum topic count is 1,000 and KPI topic count 700, gap=300 and relative benchmark=70%; this is not a compliance rate.

## Output contract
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

## Questions
Q1. Which topic counts are lowest each year?

Q2. What are absolute gaps to the leading topic per year?

Q3. Which topics changed in count since previous year?

Q4. Which topics have most years in bottom two?

Q5. Which two supplier checklist questions and evidence requests should be prioritised?

## Validation
See [acceptance criteria](ACCEPTANCE_CRITERIA.md).