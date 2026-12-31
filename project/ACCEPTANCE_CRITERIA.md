# Acceptance criteria — Corporate Disclosure Assurance

## Data readiness (mandatory)
Open every approved input and inspect ≥5 rows/cells; confirm exact schema, period and grain, correct source and reuse terms, source size/hash, download date, row counts and scope. Save evidence in D1. If download fails, use documented equivalent route or obtain Mettelo approval; no made-up rows or alternate dataset. Pending source packs must not be marked ready.

## Scenario-specific validation

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | 5 unique years ×6 known topics after unpivot = 30 rows, integer counts ≥0; preserve source labels/mapping. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T2 | Per-year max_count, gap and relative-to-max recompute; max=0 => ratio null; descending dense rank, ties declared. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T3 | 2021 prior/change blank; later changes match previous count for same topic; no cross-topic sum interpreted as organisations. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T4 | Six persistence rows; bottom-two rule computed using rank ascending by count with dense ties (<=2); priority rank per stated tie-break. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T5 | Five source values checked; 2 evidence questions and documents linked; no compliance rate, missing-firm inference or named-company judgement. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |

## Sign-off gates
| Gate | Pass condition |
|---|---|
| A1 | D1 actual approved data opened and provenance complete; Q1–Q5 and scope recorded. |
| A2 | D2 same results when rerun from approved inputs; correct grain, filters, missing values and exclusions; no hidden manual steps. |
| A3 | D3 CSV header/order, row coverage and calculations meet [deliverables](DELIVERABLES.md), including `outputs/topic_persistence.csv`, `outputs/supplier_checklist.csv`; report quantitatively answers all Q1–Q5. |
| A4 | All three charts labelled with units, dates, cohort and source; figures trace to summary; T1–T5 executed, five source checks recorded; no unresolved material discrepancy. |
| A5 | D5 follows the decision rule below with evidence, comparator, practical owner/timeframe/KPI and limitations. |
| A6 | D6 repository is the participant's assigned delivery repository under Mettelo, reviewer has access; tag and SHA match, contributions/attribution complete; no prohibited data committed. |

## Decision rule
Count how often each topic is in bottom two by declared count across 2021–2025 (dense rank; ties at bottom boundary included). Rank by number of bottom-two years, then largest latest-year gap to leader and topic name. Select two and propose one example document and one specific assurance question per topic.

Material gate or test failure blocks sign-off. Unknown, unavailable, suppressed or excluded values must be stated; a BLOCKED test is not a pass. No marks for fictional findings.