---
title: "Glossary"
---

## Data and survey terms

| Term | Meaning |
|---|---|
| **DataBridges** | WFP VAM platform/API from which household survey data and questionnaire metadata are retrieved |
| **CFSVA** | Comprehensive Food Security and Vulnerability Analysis |
| **Household survey** | The unit of analysis: one row per interview/household |
| **XLSForm** | Questionnaire form definition (variables, labels, types, choices) linked to a survey |
| **DataBridges API key** | User-specific key entered in the app UI, held in memory only |
| **WFP API Gateway client credentials** | App-level OAuth client id/secret stored in `.Renviron`/deployment environment |
| **Admin 0 / 1 / 2** | Country / first-level / second-level administrative areas |
| **P-code** | OCHA place code used as a stable cross-survey admin-area key |
| **Enumerator team** | Team/supervisor grouping, normally `EnuSupervisorName` |
| **Enumerator** | Field interviewer, normally `EnuName` |
| **FCS threshold profile** | Country context for FCS categories: Standard (21/35) or High (28/42) |

## Indicators

| Term | Meaning |
|---|---|
| **FCS** | Food Consumption Score: weighted 0–112 score of food-group consumption frequency in the last 7 days |
| **rCSI** | Reduced Coping Strategies Index: weighted 0–56 score of food-based coping strategies |
| **HHS** | Household Hunger Scale: 0–6 score from three hunger components |
| **LCS** | Livelihood Coping Strategies: strategies used when facing food insecurity (FS and EN modules) |
| **FEWS NET matrix** | 45-cell coherence matrix combining FCS, rCSI and HHS; cells 3/4/8/9 unlikely, 5/10 impossible |
| **HDDS** | Household Dietary Diversity Score; listed in requirements but no dashboard flag calculation is currently implemented |

## Data quality flags

| Term | Meaning |
|---|---|
| **Flag** | A triggered check instance (one per interview and check); an interview can trigger several |
| **Flagged interview** | An interview with at least one flag |
| **Impossible** | Logically inconsistent/impossible value or combination |
| **Unlikely** | Suspicious but possible pattern requiring review |
| **Disqualified Interview** | Critical time check: overnight interview or duration under 15 minutes |
| **Most serious type** | Per-interview category with precedence Disqualified > Impossible > Unlikely |
| **All-cases check** | Check applied to every applicable interview, with no trend threshold |
| **Trend check** | Check with a per-enumerator threshold (10% or 20%) |
| **Threshold** | Minimum share of an enumerator's interviews that must trigger a trend check for the flag to apply |
| **Data Reliability Score (DRS)** | Placeholder score (N/A) pending WFP Survey Toolbox integration |

## Application terms

| Term | Meaning |
|---|---|
| **Survey cache** | Shared filesystem cache for survey data, questionnaire metadata and boundaries |
| **TTL** | Time-to-live for cache entries (default 6 hours for surveys) |
| **Filtered data** | Canonical reactive dataset after global sidebar filters, consumed by analysis pages |
| **Flags by type filter** | Shared selector (All / Impossible / Unlikely / Disqualified) on analysis pages |
| **Field Feedback report** | Enumerator Performance CSV report shared with team leads during data collection |
| **Data Analyst Report** | Data Analysis CSV report with recommended cleaning steps after data collection |
| **Reference data** | Bundled CSV/Parquet files such as FCS thresholds, report definitions and admin boundaries |

## Documentation terms

| Term | Meaning |
|---|---|
| **Quarto** | Markdown-based publishing system used to build this documentation site |
| **GitHub Pages** | Static hosting used for the published documentation |
| **`_quarto.yml`** | Website navigation, theme and rendering configuration |
| **`_brand.yml`** | WFP colour, typography and logo definitions for the docs theme |
