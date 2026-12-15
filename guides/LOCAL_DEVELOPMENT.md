---
title: "Local Development"
---

This page describes the day-to-day workflow for developing the WFP Data
Quality Automation application.

## Repository layout

```text
.
├── app/
│   ├── app.R                 # Shiny UI and server entrypoint
│   ├── global.R              # Libraries, helper/module sourcing, config, Python client
│   ├── _brand.yml            # WFP visual identity used by bslib
│   ├── modules/              # Shiny modules (UI + server per dashboard page)
│   ├── R/                    # Pure helper functions and validation logic
│   ├── data/                 # Bundled reference data (thresholds, definitions, boundaries)
│   └── www/                  # Static assets (vendored Leaflet)
├── tests/testthat/           # Unit and module tests
├── notebooks/                # Exploratory and validation Quarto notebooks
├── tools/                    # Discovery and data-build scripts
├── docs/                     # Working design, requirements and validation notes
├── config.yml                # Non-secret configuration
├── renv.lock                 # R dependency lockfile
├── uv.lock                   # Python dependency lockfile
├── Dockerfile
└── .github/workflows/        # R tests (disabled) and Docker/ECR deployment
```

## Running the app

```r
shiny::runApp("app")
```

Useful options:

- `shiny::runApp("app", launch.browser = TRUE)`
- Open `app/app.R` in RStudio and click **Run App**.
- Set `options(shiny.maxRequestSize = ...)` through `config.yml` or
  `SHINY_MAX_REQUEST_SIZE` if needed.

## Development loop

1. Create a feature branch from `develop` (or the branch specified in the
   issue).
2. Make focused changes in pure helpers under `app/R/` where possible.
3. Add or update tests under `tests/testthat/`.
4. Run tests and lint:

   ```bash
   Rscript tests/testthat.R
   Rscript -e 'lintr::lint_dir("app")'
   ```

5. Preview user-visible changes by running the app.
6. Update documentation (this site and any working notes in `docs/`).
7. Open a pull request with a clear summary and test evidence.

## Where code belongs

| Change type | Location |
|---|---|
| Data quality calculation or aggregation | `app/R/utils_*.R` |
| Shiny UI, reactive wiring or module state | `app/modules/mod_*.R` |
| Shared app bootstrap, libraries, client | `app/global.R` |
| Application layout and tab registration | `app/app.R` |
| API exploration or one-off data inspection | `tools/` or `notebooks/` |
| Tests | `tests/testthat/test-*.R` |
| Bundled reference data | `app/data/` |
| Working design/validation notes | `docs/` |

Keep business logic out of Shiny modules. Pure functions in `app/R/` are easier
to test and reuse across pages.

## Notebooks and tools

The repository includes Quarto notebooks in `notebooks/`:

- `01_databridges_apiclient_exploration.qmd`
- `02_databridges_knots_exploration.qmd`
- `03_raw_response_structure_profiling.qmd`
- `04_fewsnet_matrix_example.qmd`
- `05_food_security_indicator_calculations.qmd`
- `dq_p0_config_landing.qmd`
- `dq_validate_congo_cfsva_2023.qmd`
- `dq_validate_food_security_flags.qmd`

Development tools are in `tools/`, including `discover_surveys.r`,
`list_api_methods.r`, `build_fcs_thresholds.R`,
`build_wfp_admin_areas.py`, `download_admin_boundaries.R`,
`download_databridges_surveys.R` and `docker-push-local.sh`. See
`tools/README.md` in the application repository.

## Working with `renv` and `uv`

Install or update R packages through `renv`, then commit the updated
`renv.lock`:

```r
renv::install("package")
renv::snapshot()
```

Install or update Python packages through `uv`, then commit `pyproject.toml` and
`uv.lock`:

```bash
uv add package
# or
uv lock
```

The Dockerfile asserts specific versions of `data-bridges-client`,
`data-bridges-knots` and a shared-library Python build. Update those assertions
deliberately when upgrading the Python dependencies.

## Logs and diagnostics

- The app writes structured status messages to the R console (for example
  `[food_security]`, `[cache]`, `[fetch]`, `[overview]`, `[progress]` and
  `[boundaries]`).
- Map mapping summaries and unmatched-area diagnostics are logged to the console
  rather than shown in the UI.
- Do not log row-level survey values, API keys or enumerator/supervisor names.

## Data and secrets hygiene

- Never commit `.Renviron`, API keys, survey responses, cached survey data or
  generated reports.
- Do not bake survey data or cache files into the Docker image.
- Keep raw XLSForms out of Git; use the agreed WFP SharePoint/Teams location.
- See [Contributing](../development/CONTRIBUTING.md) for the full checklist.
