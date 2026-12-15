---
title: "Installation"
---

This guide sets up the WFP Data Quality Automation application for local
development.

## Prerequisites

| Requirement | Purpose |
|---|---|
| R (with `renv`) | Runs the Shiny application and tests |
| Python 3.14 (with `uv`) | Runs the DataBridges client through `reticulate` |
| Git | Clone the repositories |
| DataBridges API key | Entered in the app UI at runtime |
| WFP API Gateway client credentials | App-level OAuth credentials for DataBridges |
| Quarto | Only needed to build this documentation site |

## 1. Clone the application repository

```bash
git clone https://github.com/WFP-VAM/data-quality-automation.git
cd data-quality-automation
```

## 2. Restore R dependencies

The project uses `renv` with versions pinned in `renv.lock`:

```r
renv::restore()
```

Or from a shell:

```bash
Rscript -e 'renv::restore()'
```

## 3. Restore Python dependencies

The project uses `uv` with versions pinned in `uv.lock`. The app uses the
project virtual environment through `reticulate`.

```bash
uv sync
```

The default virtual environment path is `../.venv` relative to the app
directory. It can be overridden with `UV_PROJECT_ENVIRONMENT` or the
`python_venv` setting in `config.yml`.

::: {.callout-warning}
The Python interpreter must be built with a shared library
(`Py_ENABLE_SHARED`) for `reticulate` to bind to it. The project's Docker image
uses an official Python image for this reason. `uv sync` with the project's
Python setup should provide a compatible environment.
:::

## 4. Configure credentials

Copy the environment template and fill in the WFP API Gateway client
credentials:

```bash
cp .Renviron.example .Renviron
```

Edit `.Renviron`:

```dotenv
WFP_API_CLIENT_ID=your-client-id
WFP_API_CLIENT_SECRET=your-client-secret
```

Do **not** put the DataBridges API key in `.Renviron`. The DataBridges API key
is entered by the user in the application's **Get Data** tab and is held only in
memory for the session.

`.Renviron` is gitignored and must never be committed.

## 5. Verify the installation

Run the unit test suite:

```bash
Rscript tests/testthat.R
```

Run the linter:

```bash
Rscript -e 'lintr::lint_dir("app")'
```

Check that the DataBridges client imports:

```bash
uv run python -c "import data_bridges_client, data_bridges_knots; print('DataBridges packages OK')"
```

## 6. Start the application

```r
shiny::runApp("app")
```

The app opens on the **Home** landing page. Continue with the
[Quick Start](QUICK_START.md) guide.

## Documentation site setup

To preview this documentation site locally, install
[Quarto](https://quarto.org/docs/get-started/) and run:

```bash
git clone https://github.com/WFP-VAM/data-quality-automation-docs.git
cd data-quality-automation-docs
quarto preview
```

See [Building the Site](BUILD_SITE.md) for details.

## Troubleshooting

### `renv::restore()` fails to compile a package

Make sure the system libraries required by the R packages are installed. The
Dockerfile lists the build dependencies used in CI, including `libcurl`,
`libssl`, `libxml2`, `fontconfig`, `harfbuzz`, `fribidi`, `freetype`, `png`,
`tiff`, `jpeg`, `webp` and `libuv`.

### Python client import fails

Check that the virtual environment exists at the configured path and that
`reticulate` can find it:

```bash
uv sync
Rscript -e 'reticulate::py_config()'
```

### DataBridges connection fails

- Confirm `WFP_API_CLIENT_ID` and `WFP_API_CLIENT_SECRET` are present in
  `.Renviron`.
- Confirm the DataBridges API key entered in the app is valid and has access to
  the survey.
- See [Configuration](CONFIGURATION.md) and
  [Filters and Troubleshooting](../user-guide/filters-and-troubleshooting.md).
