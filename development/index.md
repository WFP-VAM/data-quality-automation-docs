---
title: "Development Overview"
---

This section is for developers maintaining and extending the WFP Data Quality
Automation application.

## Start here

| If you need to... | Read |
|---|---|
| Set up the project | [Installation](../guides/INSTALLATION.md) and [Local Development](../guides/LOCAL_DEVELOPMENT.md) |
| Understand the codebase | [Architecture](ARCHITECTURE.qmd) |
| Change a check or indicator calculation | [Flag Engine](FLAG_ENGINE.md) and [Testing](TESTING.md) |
| Trace data download, caching and preparation | [Data Pipeline](DATA_PIPELINE.qmd) |
| Work on admin maps or boundaries | [Admin Boundaries](ADMIN_BOUNDARIES.md) |
| Add a feature, fix a bug or open a PR | [Contributing](CONTRIBUTING.md) |
| Run or add tests | [Testing](TESTING.md) |
| Build or deploy the container | [Deployment](DEPLOYMENT.md) |
| Validate flags against an Assessment workbook | [Flag Validation](VALIDATION.md) |
| Update this documentation site | [Building the Site](../guides/BUILD_SITE.md) and [Documentation Guide](../guides/DOCUMENTATION_GUIDE.md) |

## Application repository structure

```text
app/
├── app.R                 # Shiny UI and server entrypoint
├── global.R              # Libraries, helper/module sourcing, config, Python client
├── _brand.yml            # WFP brand theme
├── modules/              # Shiny modules: UI + server for each dashboard page
├── R/                    # Pure helpers, data access, calculations, validation
├── data/                 # Bundled thresholds, report definitions, boundaries
└── www/                  # Vendored static assets (Leaflet)

tests/testthat/           # Unit and module smoke tests
notebooks/                # DataBridges exploration and validation notebooks
tools/                    # Discovery, boundary and threshold build scripts
docs/                     # Working design, requirements and validation notes
```

## Core design principles

### Pure functions in `app/R/`

Business logic — filtering, flag calculations, FEWS NET aggregation, progress
counts, report generation and admin resolution — lives in pure `utils_*.R`
functions. These functions are unit-tested without starting Shiny.

### Thin Shiny modules in `app/modules/`

Modules own UI rendering, reactive values and event wiring. They delegate
computation to the pure helpers. This keeps modules easier to read and makes
calculations reusable across pages.

### Resilient optional fields

Surveys come from different countries and questionnaires. Indicator columns,
filter columns and questionnaire metadata can be absent or all-missing. The app
coerces invalid values to `NA`, checks that columns exist, and degrades
gracefully instead of crashing.

### Shared, consistent definitions

Check classifications, labels, thresholds and report wording are centralised in:

- `app/R/utils_indicator_checks.R` (`FSI_EXTRA_CHECKS`)
- `app/R/utils_check_catalogue.R` (`CHECK_MESSAGES`)
- `app/data/report_definitions.csv`
- `app/data/fcs_thresholds.csv`

When adding or changing a check, update all relevant sources and tests.

### Security and data handling

- Secrets are read from environment variables / `.Renviron`; never commit
  secrets.
- The DataBridges API key is entered in the UI and held in memory only.
- Survey responses, cached data and enumerator/supervisor identifiers must not
  be committed to Git or baked into the Docker image.

## Development workflow summary

```bash
# Restore dependencies
Rscript -e 'renv::restore()'
uv sync

# Run tests and lint
Rscript tests/testthat.R
Rscript -e 'lintr::lint_dir("app")'

# Run the app
Rscript -e 'shiny::runApp("app")'
```

See [Contributing](CONTRIBUTING.md) for branch, commit and review conventions.
