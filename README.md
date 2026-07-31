# CADA Lesson Datasets

Datasets for the 27 lessons of the **CADA™ (Certified Associate Data Analyst)** certification by the **Data Science Institute**. All datasets are synthetic and DSI-authored; they contain no real personal or commercial data.

This repository holds datasets only. Lesson decks, briefs, narration and other course materials are not published here, and no assessment or answer-key material is included.

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) — see [LICENSE](LICENSE). Attribution: **Data Science Institute**.

## How to cite

> Data Science Institute, *CADA Lesson Datasets*, 2026. Licensed under CC BY 4.0. https://github.com/datascience-institute/cada-datasets

## Structure

Lesson folders use stable numeric codes — `data/p<part>/u<unit>/l<lesson>/` — rather than lesson titles, so URLs never break when a title changes. Each lesson folder contains the dataset file(s) plus an `index.json` describing them (lesson names, file roles, row counts, columns). The root [`manifest.json`](manifest.json) is a machine-readable index of every dataset, including sizes and SHA-256 checksums.

## Download URLs

Pin downloads to a release tag, not to `main`, so data under a published link never changes silently:

```
https://raw.githubusercontent.com/datascience-institute/cada-datasets/<tag>/data/p2/u3/l1/clinic_appointments.csv
```

or via CDN:

```
https://cdn.jsdelivr.net/gh/datascience-institute/cada-datasets@<tag>/data/p2/u3/l1/clinic_appointments.csv
```

## Dataset index

| Code | Lesson | File(s) |
|---|---|---|
| P1U1L1 | What Business Problems Do Analysts Solve | `support_team_calls.csv` |
| P1U1L2 | From Business Question to Analytics Brief | `store-sales-april-may.csv` |
| P1U1L3 | AI as an Analyst Assistant from Day One | `insurance_claims.csv` |
| P1U2L1 | Understanding Business Data | `bluepine-deliveries.csv` |
| P1U2L2 | KPIs, Metrics and Targets | `factory_lines.csv` |
| P1U2L3 | Numerical Literacy for Business Decisions | `staff_salaries.csv` |
| P1U3L1 | Asking Better Questions of Data | `branch_requests.csv` |
| P1U3L2 | Using AI to Explore Possible Explanations | `clinic_appointments.csv` |
| P1U3L3 | Evidence, Assumptions and Limitations | `course-completions.csv` |
| P2U1L1 | Choosing the Right Visual for the Question | `retail_orders.csv` |
| P2U1L2 | Clear, Honest and Accessible Visual Design | `claims_settlement.csv` |
| P2U1L3 | Turning Visuals into Business Insight | `line_defects.csv` |
| P2U2L1 | Building a Simple Power BI Report | `delivery_log.csv`, `CADA_P2U2L1_delivery_performance_report.pbix` |
| P2U2L2 | Filters, Slicers, Relationships and Simple Measures | `calls_q2.csv`, `issue_types.csv`, `teams.csv` |
| P2U2L3 | AI and Natural Language in BI Tools | `category-margins.csv` |
| P2U3L1 | Matching Reports to Stakeholder Needs | `clinic_appointments.csv` |
| P2U3L2 | Writing Clear Business Recommendations | `store_sales.csv` |
| P2U3L3 | Communicating Risk, Uncertainty and Limitations | `claims_by_region.csv` |
| P3U1L1 | Cleaning and Structuring Data in Excel | `production_log_week3.xlsx` |
| P3U1L2 | Power Query for Data Preparation | `deliveries_apr_north.csv`, `deliveries_apr_south.csv`, `deliveries_apr_central.csv` |
| P3U1L3 | Pivot Tables, Lookups and Validation Checks | `invoices_q2.csv`, `customers_q2.csv` |
| P3U2L1 | How Databases Organise Business Data | `customers.csv`, `orders.csv`, `products.csv` |
| P3U2L2 | Retrieving and Filtering Data with SQL | `support-tickets.csv` |
| P3U2L3 | Summarising and Joining Data for Reports | `policies.csv`, `claims.csv` |
| P3U3L1 | Preparing the Analysis Workflow | `factory-output-decline.csv` |
| P3U3L2 | Building the Reporting Output | `delivery_orders.csv` |
| P3U3L3 | Presenting the Final Recommendation and CPDA® Bridge | `late_deliveries_q2.csv` |
