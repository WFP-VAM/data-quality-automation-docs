---
title: "Data Analysis"
---

The **Data Analysis** page provides the downloadable report for data analysts
preparing cleaning and validation steps after data collection.

## Download Data Analyst Report

The page contains a single **Recommended Data Cleaning** card with the button:

**Download Data Analyst Report (CSV)**

Use it after data collection is complete. The report respects the current global
filters and the shared **Flags by type** filter.

### Report columns

The CSV uses the approved four-column template:

1. Module
2. Dashboard label
3. Threshold
4. Message for Data Analyst & Suggested cleaning

Data Reliability Score rows are excluded because the methodology is not yet
implemented.

### Report content

- Wording, dashboard labels, thresholds, classifications and trend thresholds
  come from `app/data/report_definitions.csv`, which mirrors the approved
  consolidated checklist.
- If a check has no approved definition, the report falls back to the shared
  check catalogue (`app/R/utils_check_catalogue.R`).
- Generated placeholders such as FCS values, interview duration and overnight
  times are replaced with the actual values where available.
- CSV files are written as UTF-8 with a BOM so special characters render
  correctly in Excel.

## Relationship to Field Feedback

The **Field Feedback** report on the
[Enumerator Performance](enumerator-performance.md) page is designed for
enumerator team leads during data collection. The **Data Analyst Report** on
this page is designed for the data analyst after data collection to plan
cleaning and validation.

Both reports are generated from the same flag engine and filter context, so
their check wording and thresholds stay consistent.
