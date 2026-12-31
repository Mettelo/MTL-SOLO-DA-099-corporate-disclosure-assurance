# Project brief — Corporate Disclosure Assurance

## Commission and problem
**Your role:** ESG · governance / compliance analyst. You are the solo analyst reporting to the **Responsible Sourcing Lead** in a simulated commission using authentic published data.

A responsible sourcing lead is revising the supplier modern-slavery disclosure checklist. Public registry totals show how often organisations self-declare the six recommended topics, but they do not measure verified legal compliance. Identify the two persistent relative gaps and translate them into specific evidence requests rather than labelling companies as non-compliant.

## Decision and outcome
Count how often each topic is in bottom two by declared count across 2021–2025 (dense rank; ties at bottom boundary included). Rank by number of bottom-two years, then largest latest-year gap to leader and topic name. Select two and propose one example document and one specific assurance question per topic.

## In scope
UK Home Office modern slavery statement registry, aggregate six recommended topic counts, registry years 2021–2025. Self-declarations, not audited compliance; no company-level judgement.

Out of scope: work requiring team members, paid services or production infrastructure, unapproved data substitution, fabricated outcomes, and unsupported causal or individual-level conclusions. The dataset represents the specified published source, not a real engagement with its publisher.

## Required business questions
Q1. Which topic counts are lowest each year?

Q2. What are absolute gaps to the leading topic per year?

Q3. Which topics changed in count since previous year?

Q4. Which topics have most years in bottom two?

Q5. Which two supplier checklist questions and evidence requests should be prioritised?

## How to work
1. Open included five-row CSV. Power Query: select registry_year, Unpivot Other Columns; rename attribute to topic and value to declared_count. Pivot by year for visual.
2. For each year calculate max with MAXIFS or group, gap=max-count, relative_to_max=count/max. Add descending dense rank (ties equal) and ascending dense rank for bottom-two rule. Use previous year same topic for change.
3. Count bottom-two years per topic, sort by rule; draft two questions that ask for actual supporting documents instead of a declaration.

See [calculation and output specification](ANALYSIS_SPECIFICATION.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [data download guide](../data/DOWNLOAD_GUIDE.md).
