# Healthcare Claims Analytics
**Senior Data Analyst Portfolio Project | Optum-Aligned | Power BI • SQL • Python • Snowflake**

![Domain](https://img.shields.io/badge/Domain-Healthcare%20Claims-blue) ![Tools](https://img.shields.io/badge/Tools-Power%20BI%20%7C%20SQL%20%7C%20Python-green) ![Status](https://img.shields.io/badge/Data-Synthetic%20%26%20De--identified-lightgrey)

## Overview
End-to-end analytics project analysing healthcare claims adjudication, member eligibility, and provider network performance — mirroring the operational reporting work of a Senior Data Analyst at Optum. Built to answer: *Where are claims being denied, where is eligibility data unreliable, and which providers / service lines are driving cost and SLA risk?*

> **HIPAA note:** All data in this repo is synthetic and de-identified. No real member, provider, or claims data is used. Column design follows HIPAA-conscious practice — no names, SSNs, or dates of birth; member keys are hashed IDs and dates are shifted to month grain in samples.

## Business Problem
Operations and clinical teams (8–10 stakeholder groups) need recurring, trustworthy visibility into:
- Claims volumes, paid / denied / pended rates, and turnaround time
- Overlapping eligibility spans and coding inconsistencies that cause false denials
- Provider network performance and service-level (SLA) breaches
Without validated data and clear KPI definitions, teams chase the same root causes every cycle.

## Tools & Stack
| Layer | Tools |
|---|---|
| Querying / Warehouse | SQL (Snowflake dialect, CTEs, window functions), SQL Server compatible |
| Analysis / Automation | Python (pandas, numpy), Alteryx-style ETL logic documented in Python |
| BI | Power BI (DAX, Power Query), Tableau-ready extracts |
| Quality | Data profiling, validation rules, reconciliation, anomaly flagging |
| Delivery | Agile / Jira-style requirements, data dictionary, lineage notes |

## Dataset (Synthetic)
- `data/claims_sample.csv` — 30 synthetic claims: claim_id, member_key, provider_id, claim_month, procedure_code, billed / paid, status, denial_reason
- `data/eligibility_sample.csv` — eligibility spans with deliberate overlaps to demonstrate DQ checks
- `data/providers_sample.csv` — provider_id, specialty, network_status, region
Schema and grain documented in `docs/data_dictionary.md`.

## Dashboard — Power BI
Spec in `powerbi/dashboard_spec.md`, measures in `powerbi/dax_measures.dax`.
**Pages:** 1) Executive KPI Overview 2) Claims & Denials Deep-Dive 3) Eligibility & Data Quality 4) Provider Performance
**KPIs:** Total Claims, Paid Rate %, Denial Rate %, Avg Days to Adjudicate, Paid Amount, Denial $ at Risk, Eligibility Overlap Count, SLA Breach %

Key DAX (see file for full set):
```dax
Denial Rate % = DIVIDE([Denied Claims], [Total Claims])
Paid Amount = SUM(claims[paid_amount])
Avg Days to Adjudicate = AVERAGE(claims[days_to_adjudicate])
```

## SQL Highlights (`sql/`)
- `01_claims_volume_trend.sql` — monthly volume / paid / denied with window-function MoM change
- `02_denial_root_cause.sql` — denial reason Pareto, by provider & procedure
- `03_eligibility_overlap_check.sql` — overlapping spans (LEAD/LAG), coding inconsistency flags
- `04_provider_performance.sql` — provider scorecard: volume, denial rate, avg paid, SLA

## Python Highlights (`python/`)
- `eda_claims.py` — EDA: distributions, denial Pareto, trend plots (console summaries)
- `data_quality_checks.py` — completeness, duplicate, overlap, range & referential checks; writes exception report
- `automate_data_prep.py` — Alteryx-style prep in pandas: standardise formats, consolidate sources, flag exceptions

## Results / Insights (on synthetic data — illustrative)
- Denials concentrate in 2–3 reasons (eligibility / coding) — a Pareto pattern typical in real operations; fixing eligibility validation upstream removes the largest denial bucket.
- Overlapping eligibility spans correlate with eligibility-related denials, demonstrating why DQ checks must run *before* dashboard publication.
- Provider variation is wide even within specialty — scorecard + drill-through is more actionable than a single network average.

## How to Run
```bash
pip install -r requirements.txt
python python/data_quality_checks.py   # -> outputs/exceptions.csv
python python/eda_claims.py
# SQL: run files in sql/ in order against Snowflake / DuckDB / SQL Server with data/ CSVs loaded as tables claims, eligibility, providers
# Power BI: create model from CSVs, paste measures from powerbi/dax_measures.dax, follow powerbi/dashboard_spec.md
```

## Skills Demonstrated (Resume-Aligned)
Power BI & DAX • Tableau-ready BI design • SQL (CTEs, window functions, optimisation) • Python & pandas • Snowflake • ETL / data transformation • Data profiling, validation & reconciliation • Root cause analysis (5 Whys in docs) • KPI reporting & data storytelling • Healthcare claims, eligibility, provider data & HIPAA-conscious workflows • Stakeholder requirements & documentation

## Structure
```
healthcare-claims-analytics/
├── README.md ├── requirements.txt
├── data/ (3 CSVs) ├── sql/ (4 queries) ├── python/ (3 scripts)
├── powerbi/ (dax_measures.dax, dashboard_spec.md)
└── docs/ (data_dictionary.md, root_cause_example.md)
```
---
*Author: Sreya Peddu — Senior Data Analyst, Dallas, TX | Power BI | Tableau | SQL | Python | Generative AI | linkedin.com/in/sreyapeddu*
