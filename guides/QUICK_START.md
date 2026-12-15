---
title: "Quick Start"
---

This page gets the application running and loads a first survey.

## Start the app

From the application repository root:

```r
shiny::runApp("app")
```

Alternatively, open `data-quality-automation.Rproj` in RStudio and run
`app/app.R`.

## Load a survey

1. Open the **Get Data** tab.
2. Enter your **DataBridges API Key**.
   - In DataBridges, click your WFP email in the top-right corner.
   - Open **Profile → DataBridges API key → Add new API Key**.
   - Allow PII data access if your survey requires it, then save the key.
3. Click **Connect**.
4. Select a **Country**.
5. Select a **Survey**.
6. Review the effective **FCS threshold** shown on the page. Known countries
   automatically use their configured Standard (21/35) or High (28/42)
   threshold; other countries show a selector defaulting to Standard.
7. Click **Get data**.

The download panel shows progress and phases (downloading, questionnaire
retrieval, label mapping and preparation). A valid shared cache entry can be
loaded without calling the API. Use **Refresh data** to bypass the cache.

## Explore the dashboard

| Page | What it shows |
|---|---|
| **Home** | Landing page with dashboard overview and getting-started links |
| [Get Data](../user-guide/get-data.md) | API key, country/survey selection, dataset summary and data explorer |
| [Data Quality Overview](../user-guide/data-quality-overview.md) | Interviews by most serious flag type and the Admin 2 flag map |
| [Data Collection Progress](../user-guide/data-collection-progress.md) | Interview counts, national completion target, daily trend and map |
| [Food Security Indicators](../user-guide/food-security-indicators.md) | Flag counts by indicator and over time |
| [Enumerator Performance](../user-guide/enumerator-performance.md) | Team/enumerator flags, daily chart, Field Feedback report and table |
| [Data Analysis](../user-guide/data-analysis.md) | Download the Data Analyst cleaning report |

Use the global sidebar filters to narrow the loaded data by date, Admin 1,
Admin 2, enumerator team and enumerator. The **Flags by type** selector appears
on the Food Security Indicators, Enumerator Performance and Data Analysis
pages.

## Common developer commands

```bash
# Run the unit tests
Rscript tests/testthat.R

# Lint the app code
Rscript -e 'lintr::lint_dir("app")'

# Restore environments
Rscript -e 'renv::restore()'
uv sync

# Preview this documentation site (from the docs repository)
quarto preview
```

## Next steps

- New to the codebase? Read the [Architecture](../development/ARCHITECTURE.qmd)
  and [Testing](../development/TESTING.md) pages.
- Working on a check? Read the [Flag Engine](../development/FLAG_ENGINE.md)
  page.
- Using the app as an analyst? Start with the
  [User Guide](../user-guide/index.md).
