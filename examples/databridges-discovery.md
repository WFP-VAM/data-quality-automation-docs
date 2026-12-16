---
title: "DataBridges Discovery"
---

The application repository includes interactive tools for exploring DataBridges
surveys and the Python client. Use them when adding a new country, checking
column names or debugging a missing indicator.

## Prerequisites

- `.Renviron` configured with WFP API Gateway client credentials.
- Python environment restored with `uv sync`.
- DataBridges API key available for survey data requests.

## Survey discovery

From the application repository root:

```r
source("tools/discover_surveys.r")

# Search surveys by keyword
search_surveys("CFSVA")

# Inspect a survey's columns, types and sample rows
inspect_survey(3094)

# Explore the loaded data
View(current_survey_data)
```

The script connects to DataBridges, lists/searches surveys, inspects column
names and types, identifies candidate filter columns and shows sample data.

::: {.callout-warning}
Do not commit printed survey rows or enumerator/supervisor identifiers. Use
synthetic data or approved secure storage for validation outputs.
:::

## DataBridges client methods

Inspect the methods available in `data_bridges_knots`:

```r
source("tools/list_api_methods.r")

# List every method signature
show_all_signatures()

# Inspect one method
inspect_method("get_household_survey")

# All public method names
public_methods
```

## Downloaded survey fixtures

`tools/download_databridges_surveys.R` can download local survey snapshots for
development. Local files under `app/data/surveys/` are untracked and may not
exist in other checkouts. Treat them as sensitive data.

## Related notebooks

- `notebooks/01_databridges_apiclient_exploration.qmd`
- `notebooks/02_databridges_knots_exploration.qmd`
- `notebooks/03_raw_response_structure_profiling.qmd`
- `notebooks/dq_p0_config_landing.qmd`

## After discovery

When adding support for a survey or indicator:

1. Check which indicator/filter columns exist.
2. Confirm exact column casing and coding conventions.
3. Add or update optional-field guards and tests if needed.
4. Update [Data Files](../reference/DATA_FILES.md) or
   [Flag Engine](../development/FLAG_ENGINE.md) when rules or data mappings
   change.
