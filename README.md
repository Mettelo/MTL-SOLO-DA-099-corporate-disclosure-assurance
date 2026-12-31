# Corporate Disclosure Assurance

**Project:** MTL-SOLO-DA-099 · **Solo project**  
**Career focus:** ESG / governance / compliance analyst · **Stakeholder:** Responsible Sourcing Lead

## Business context and problem statement

A procurement team is revising the modern-slavery disclosure questions it asks suppliers. Existing questions encourage self-declaration but do not tell the team which topics tend to receive relatively less disclosure attention. The public registry contains aggregate counts of organisations that say their statement addresses six recommended topics; it does not validate the quality of those statements or establish compliance.

## Your assignment

Assess relative disclosure patterns across five registry years and identify two topic areas that should receive stronger supplier evidence requests. The outcome is a practical assurance checklist, not a judgement about the legal compliance of individual organisations.

**Scope:** UK Home Office modern slavery statement registry, 2021–2025; six recommended topics: organisational structure/supply chains, policies, risk assessment, due diligence, training and effectiveness indicators (KPIs), as named in the source. Counts of organisations self-declaring individual topics; no record-level or common-denominator inference.

## Data and resources

**Data availability:** The fixed input is included in this repository; no additional dataset is required.

**How to download:** Open the included fixed file and click GitHub's **Download raw file** button (or choose **Raw**, then save the CSV). No external download is required.

| File | Access |
|---|---|
| `registry_topics_2021_2025.csv` | [Included fixed dataset](data/raw/registry_topics_2021_2025.csv) · [Home Office original CSV](https://modern-slavery-statement-registry.service.gov.uk/download-data?dataKey=OrganisationsByRecommendedTopics) |

No download needed: use the fixed [registry_topics_2021_2025.csv](data/raw/registry_topics_2021_2025.csv). The source is an aggregate registry table, not a collection of individual statements. Required fields: registry_year, six recommended topic count fields, including supply_chains, policies, risk_assessment, due_diligence, training and kpis. The live registry may revise its figures; use the included extract for consistent review.

**Publisher:** [Source and documentation](https://modern-slavery-statement-registry.service.gov.uk/data-about-modern-slavery-statement-registry) · **Alternative access:** [Publisher or documented alternative](https://modern-slavery-statement-registry.service.gov.uk/download). [Detailed download guide](data/DOWNLOAD_GUIDE.md) · [Source/access status](data/ACCESS_VERIFICATION.md).

**Attribution and handling:** GOV.UK aggregate public sector information under OGL v3.0 unless otherwise stated; credit Home Office and record extraction date; no reproduction of third-party company statements. https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/ Keep restricted or large original inputs outside the delivery repository; provide source links or an approved accessible data path instead.

## Analytical requirements

Your approach is your decision. Your work must address the following questions and evidence requirements:

1. Compare the six topic counts each year and identify relative gaps against the highest declared-count topic within the same year.
2. Measure year-on-year count changes and relative rank or persistence of lower-count topics; show how priorities were selected across the five years, including ties.
3. Identify two areas of persistent relative disclosure weakness. Do not sum topic counts as unique organisations or convert a gap to a legal compliance rate.
4. Translate each priority into a specific supplier question, an example of documentary evidence required and a proposed review frequency or ownership arrangement.

## Tools and approach

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

## Expected deliverables

### Deliverable 1 — Disclosure topic comparison
- An editable year-topic comparison of the five years and six topics, including declared count, within-year maximum, absolute gap, relative-to-maximum comparison, rank and year-on-year change. Include a six-topic persistence or equivalent diagnostic table.
- Document the source snapshot, topic mapping, tie treatment and why counts are not compliance denominators.

Acceptable format: an editable workbook, SQL project, notebook/script, BI model, or equivalent working analysis with accessible supporting data or source references.

### Deliverable 2 — Disclosure assurance review
- A disclosure assurance review report or dashboard showing counts by topic and year, gaps to the leading topic and persistence of lower-ranked coverage. Present the evidence for the two priorities, with clear count-based labels and source caveats.
- Do not show inferred compliance percentages or named-company evaluations.

Acceptable format: dashboard, analytical report or presentation, with supporting figures/tables and an accessible export or preview if the authoring platform requires a licence or login.

### Deliverable 3 — Revised supplier evidence checklist
- A revised supplier evidence checklist covering exactly two supported topic priorities. For each, state the analytical reason, a precise supplier disclosure question, the supporting documentation to request, the reviewer and review cadence.

Acceptable format: concise action brief, written recommendations or a clearly labelled recommendation section within Deliverable 2. The three outcomes must be identifiable; they need not be three separate files.

## Acceptance criteria

The project is complete when all three outcomes are present and the following evidence can be reviewed:

- The supplied five-year aggregate dataset produces 30 year-topic comparisons with the six topic categories consistently mapped.
- Within-year gaps/ranks and year-on-year movements reconcile to counts; ties and missing values are explicitly treated.
- Priorities are reproducibly linked to relative gap or persistence over time, not a single arbitrary statement; cross-topic counts are not interpreted as unique organisations.
- The two checklist items specify assessable evidence and do not imply the registry verifies supplier compliance.
- The chosen approach is reproducible or auditable from accessible working files and sources; key figures in the decision product match the analysis. Record representative independent source checks and material limitations in a location the reviewer can identify.
- The submission is accessible to authorised Mettelo reviewers, and no unauthorised personal/restricted material or fabricated result is included.

## How to submit

1. Accept the Mettelo GitHub organisation invitation. Open your assigned delivery repository under [Mettelo](https://github.com/orgs/Mettelo/repositories), or create a **private repository owned by Mettelo** if you have permission. Recommended name: `MTL-SOLO-DA-099-<github-username>`. Use the assigned name if provided. If you cannot select Mettelo as owner, request provisioning rather than using a personal namespace.
2. Complete the analysis in your delivery repository, not in this master challenge. Organise your work so a reviewer can locate the three deliverables, source references, calculations and evidence. The provided folders and CSV headers are optional starting points, not a requirement to create separate files for every check.
3. Include a clear README in your delivery repository with the problem, tools used, source and version/access details, how to reproduce or inspect the analysis, links to the three deliverables, and any limitations or external/AI assistance. Commit your authored work; do not commit restricted or personal source data. Tag the final commit `v1.0-mettelo-submission`.
4. Submit the repository URL, tag and final commit SHA through the designated Mettelo submission channel; ensure Mettelo reviewers can access all necessary materials. See [submission guide](submission/SUBMISSION_GUIDE.md).

---

[Project brief](project/PROJECT_BRIEF.md) · [Deliverables](project/DELIVERABLES.md) · [Assessment rubric](project/ASSESSMENT_RUBRIC.md) · [Data access](data/DOWNLOAD_GUIDE.md) · [Submission guide](submission/SUBMISSION_GUIDE.md)
