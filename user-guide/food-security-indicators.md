---
title: "Food Security Indicators"
---

The **Food Security Indicators** page shows data quality flags for the food
security indicators: **FCS**, **HHS**, **rCS** (rCSI), **LCS** and
**Expenditure**.

## Effective FCS threshold

A compact line above the Flags per Indicator card shows the effective FCS
threshold for the selected country, for example **Standard (21/35)** or
**High (28/42)**. Hover the help icon to see the source and any caveats.

The threshold is applied consistently across the Overview, Food Security
Indicators, Enumerator Performance and Data Analysis views.

## Flags per Indicator

The horizontal bar chart shows the **number of flags** for each indicator:

- Indicators shown: **FCS**, **HHS**, **rCS**, **LCS** and **Expenditure**.
- The non-indicator **Overall** interview-time group is excluded.
- A **Total** row is added and equals the sum of the indicator flags.
- Multiple flags triggered by one interview are counted individually.
- The chart respects the **Flags by type** sidebar filter:
  - **All**
  - **Impossible**
  - **Unlikely**
  - **Disqualified**
- A check can be a single-interview check (all cases) or a trend check that
  applies only when an enumerator crosses its configured threshold.
- If no flags exist for the selected flag type, the chart shows an explanatory
  message instead of an empty plot.

The effective FCS threshold is displayed above this card; the card explanation
and source are available in the help tooltip.

## Number of flags per day

The **Number of flags per day** chart counts flags over time for the selected
indicator (or **All** indicators).

- Dates are displayed as DD-MM-YY and hover shows the flag count.
- The y-axis uses whole-number ticks.
- The **Overall** interview-time group is excluded from the indicator selector
  and chart.
- Use the indicator dropdown to focus on FCS, HHS, rCS, LCS or Expenditure.
- If dates are missing or no flags match the selection, the chart shows an
  explanatory message.
- The chart supports full-screen mode.

## Shared “Flags by type” filter

The **Flags by type** sidebar selector is available on:

- Food Security Indicators
- Enumerator Performance
- Data Analysis

It sits below the survey information in the compact sidebar. The filter narrows
flag counts, checks and charts. See
[Filters and Troubleshooting](filters-and-troubleshooting.md).

## What the indicator checks cover

| Indicator | Examples of checks |
|---|---|
| **FCS** | Extremely low FCS, very high FCS, identical food groups, low cereal consumption, low fat/sugar in high-threshold contexts |
| **HHS** | Severe household hunger with FCS not poor |
| **rCS** | Adult-meal strategy in a childless household, very high rCSI, no/low coping with inadequate FCS, high coping in food-secure households, problematic FEWS NET matrix cells |
| **LCS** | Child-only strategy without a child, frequent N/A answers in LCS modules |
| **Expenditure** | Zero total/food/non-food expenditure, high/low total expenditure outliers (z-score) |

The **Overall** group contains interview-time checks:

- Survey conducted between 8 PM and 6 AM
- Interview completed in less than 15 minutes

These checks are classified as **Disqualified Interview**, appear in the shared
flag-type filter and reports, but are not food security indicators.

## Missing and optional indicators

- Indicators that are absent or all-missing in a survey do not crash the page;
  the affected view shows a “not available” state or is omitted.
- FCS requires every available food group to be answered; missing or invalid
  groups make the score missing.
- HHS uses the yes/no skip logic and the frequency (`*_FR`) answers for the
  standard 0–6 score; an unanswered frequency after “yes” is incomplete.
- Expenditure uses only monetary `_MN_` amounts, converted to a monthly total;
  paired acquisition questions distinguish true skip zeros from missing amounts.
- Trend checks use the approved 10%/20% per-enumerator thresholds, matching the
  Enumerator report.

For full calculation details, see the
[Flag Engine](../development/FLAG_ENGINE.md) developer page.
