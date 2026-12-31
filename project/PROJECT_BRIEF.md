# Project brief — Corporate Disclosure Assurance

Commissioner: Responsible Sourcing Lead. A corporate reporting team is designing a supplier disclosure checklist and needs evidence of which recommended modern-slavery reporting topics are least frequently self-declared in the public registry.

## Decision
Prioritise two topics for checklist strengthening and define evidence requests for each.

## Scope and boundaries
UK Home Office modern slavery statement registry, aggregate six recommended topic counts, registry years 2021–2025. Self-declarations, not audited compliance; no company-level judgement.

## Requirements
Q1 — Which topic consistently has lowest self-declared count?

Q2 — What is the gap to the leading topic per year?

Q3 — Which topic shows greatest count change?

Q4 — Which gaps persist across years?

Q5 — What specific evidence should suppliers be asked to provide?

## Required method
1. Read fixed extract, verify five years and six topic columns; unpivot to 30 year-topic rows.
2. For each year rank counts; compute gap = max topic count minus topic count and relative-to-max = topic/max topic count; label as benchmark, not compliance or coverage rate.
3. Calculate count change from prior year; compare ranks and persistent gaps; note registry year and cohort variation.
4. Do not divide by unique statements or total organisations from other tables: units/cohorts differ; no non-compliance inference.
5. Propose two checklist priorities, sample evidence questions and an internal review cadence.

## Acceptance
See [criteria](ACCEPTANCE_CRITERIA.md) and [deliverables](DELIVERABLES.md).
