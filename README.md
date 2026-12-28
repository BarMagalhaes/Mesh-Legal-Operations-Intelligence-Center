# Mesh Legal Operations Intelligence Center

A public, static executive dashboard prototype built with fictional demonstration data.

## What's included
- Executive overview of matter portfolio, risk, outside-counsel spend and invoice status.
- Matter register with search and status/risk filters.
- Financial controls highlighting paid, pending and disputed invoices.
- Vendor overview and data-quality/source notes.
- Responsive, dependency-free HTML/CSS/JavaScript; no build step.

## Data provenance and privacy
This repository contains only synthetic demonstration data and aggregate values derived from the synthetic `matters.csv`, `invoices.csv`, and `law_firms.csv` supplied for this prototype. No client, employer, or confidential business records are included. The source-data repository remains the private Google Drive Databricks folder; this public repository is the presentation layer only. Do not upload private source data or credentials here.

The current website is a static snapshot, not a live Google Drive/Sheets integration. A secure read-only ingestion endpoint and access review are required before enabling live refresh. No API keys, tokens, or secrets belong in browser code.

## Demo snapshot
- 60 matters
- 234 invoices
- 8 law firms
- Invoice dates: 8 February 2024 – 2 July 2026
- Total invoiced: USD 5,977,079.59
- Paid: USD 3,687,371.52
- Pending: USD 1,320,330.60
- Disputed: USD 969,377.47

All names and transactions are fictional. Values are illustrative and are not representations of Mesh or any real law firm.

## Run locally
Open `index.html` in a browser, or run:
```bash
python3 -m http.server 8000
```
Then visit http://localhost:8000.

## Publish with GitHub Pages
The included GitHub Actions workflow publishes the repository root whenever changes are pushed to `main`. In GitHub, open **Settings → Pages** and ensure the source is set to **GitHub Actions**. The expected site URL is:
https://barmagalhaes.github.io/Mesh-Legal-Operations-Intelligence-Center/

## Next integration phase
1. Keep the authoritative source tables in the private Google Drive Databricks folder.
2. Add a controlled read-only export/API with an explicit table and field allowlist.
3. Validate keys, referential integrity, date ranges and financial totals before publishing a refreshed snapshot.
4. Review access, privacy and security before any live endpoint is enabled.

## License
Demonstration code; no third-party runtime dependencies.


## Additional capability modules (v0.2)

The application now includes three additional navigation modules:
- **Contract intelligence:** synthetic CLM pipeline, review stages, cycle-time and renewal signals, clause deviation monitoring.
- **Spend intelligence:** synthetic e-billing line-item exceptions, billing review queue, vendor scorecard model and potential savings estimates.
- **Transformation intelligence:** technology implementation portfolio, UAT, AI governance, training and knowledge adoption.

### Additional source data
The private Google Sheets source workbook in the Google Drive Databricks folder now includes ten additional tabs: `contracts`, `contract_events`, `clause_deviations`, `e_billing_line_items`, `vendor_scorecards`, `technology_projects`, `uat_test_cases`, `ai_governance`, `training_adoption`, and `knowledge_articles`. These tables contain synthetic demonstration records only. The public site currently presents illustrative module summaries; a secure live ingestion service has not yet been connected. Do not publish private source rows or credentials.
