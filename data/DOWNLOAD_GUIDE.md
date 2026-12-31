# Download and prepare the data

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


## Step by step
1. Open the official link in a browser. If a JSON response displays as text, Ctrl+S (Windows) or Cmd+S (Mac); ensure extension is .json, not .html. If CSV is displayed, save as .csv. For XLSX or ZIP save downloaded file rather than its web preview. Rename to the local filename above where appropriate.
2. If ZIP, extract the stated CSV; if XLSX, open the relevant table and consult notes, not all worksheets. 
3. Put the required input in `data/raw/` and check the file isn't an HTML error page. The supplied fixed CSV can be used immediately.
4. From repo root optionally run `python scripts/check_inputs.py`; follow errors. Where manual fallback is used, record the equivalent source and adjust read instructions, rather than claiming the checker passed unchanged.
5. Complete `data/source_manifest.csv` with actual retrieval and source version. Use an immutable copy for analysis; note any revised vintage.
6. If both official routes fail, request the exact data pack from Mettelo and provide project ID and error; do not invent data or use a non-equivalent mirror.



## Mettelo data-pack handoff and mandatory readiness check

When Mettelo has published an approved data pack, use that fixed copy first. Download the exact project files, do not extract unrelated datasets or overwrite the original. Save in local `data/raw/` (unless 095 large original: outside repo). Check file opens, required field names, time/cohort, size and record count. Run `python scripts/check_inputs.py` where available; if using equivalent manual route, document the structural validation in manifest. Inspect five source rows/cells, record their original row/worksheet/ID, values, retrieval date and SHA-256 if possible (Windows PowerShell `Get-FileHash -Algorithm SHA256 <path>`).

If download returns HTML, sign-in page, empty file, missing columns or a wrong period, do not analyse it. Use the exact fallback API/file route above. If still unavailable, send Mettelo the project ID, filename, link, error and attempt. No substitute data without sign-off. Do not upload the original to a public GitHub repository; use approved data portal, share authorised extracts only.
