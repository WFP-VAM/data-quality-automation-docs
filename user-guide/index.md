---
title: "User Guide"
---

The **WFP Data Quality Dashboard** helps WFP Country Offices and VAM teams
monitor household food-security survey data quality during and after data
collection.

The dashboard loads surveys from
[DataBridges](https://databridges.vam.wfp.org/), applies data quality checks,
shows collection progress and enumerator performance, and produces cleaning
reports.

## Who this guide is for

- **VAM analysts and country-office staff** reviewing survey data quality.
- **Data analysts** preparing cleaning and validation steps after fieldwork.
- **Field team leads** receiving the Field Feedback report during data
  collection.

## Dashboard pages

| Page | Purpose | Typical use |
|---|---|---|
| **Home** | Landing page with an overview of the dashboard and getting-started links | Learn what the dashboard does and jump to other tabs |
| **Get Data** | Connect to DataBridges, select a survey, download data and explore the dataset/questionnaire | Start every session |
| **Data Quality Overview** | Summary of interviews by most serious flag type and an Admin 2 map | Rapidly assess overall data quality and where issues are concentrated |
| **Data Collection Progress** | Interview counts, national target completion, daily trend and Admin 2 map | Monitor fieldwork progress and coverage |
| **Food Security Indicators** | Flag counts by indicator and over time | Investigate FCS, HHS, rCSI, LCS and expenditure checks |
| **Enumerator Performance** | Team/enumerator flags, daily chart, Field Feedback report and team table | Identify teams/enumerators needing follow-up |
| **Data Analysis** | Download the Data Analyst Report | Prepare recommended cleaning steps after data collection |

## Typical workflow

1. **Load data** on the **Get Data** tab using your DataBridges API key.
2. **Filter** the selection with the global sidebar (dates, Admin 1, Admin 2,
   enumerator team, enumerator).
3. **Review overall quality** on the **Data Quality Overview** page.
4. **Investigate** flags on the **Food Security Indicators** and
   **Enumerator Performance** pages.
5. **Share feedback** during data collection by downloading the **Field
   Feedback** report from Enumerator Performance.
6. **Plan cleaning** after data collection by downloading the **Data Analyst
   Report** from Data Analysis.

## Global filters

The sidebar is shared by the dashboard pages. See
[Filters and Troubleshooting](filters-and-troubleshooting.md) for details on
cascading filters, the shared **Flags by type** selector and reset behaviour.

## Page guides

- [Get Data](get-data.md)
- [Data Quality Overview](data-quality-overview.md)
- [Data Collection Progress](data-collection-progress.md)
- [Food Security Indicators](food-security-indicators.md)
- [Enumerator Performance](enumerator-performance.md)
- [Data Analysis](data-analysis.md)
- [Filters and Troubleshooting](filters-and-troubleshooting.md)

::: {.callout-note}
The **Data Reliability Score** is a placeholder in the current release. It is
shown as **N/A / Coming Soon** until the WFP Survey Toolbox integration is
available.
:::
