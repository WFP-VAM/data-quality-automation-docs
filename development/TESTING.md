---
title: "Testing"
---

The application is tested with `testthat` for pure helpers and lightweight
Shiny module tests.

## Commands

```bash
# Full test suite
Rscript tests/testthat.R

# Single test file
Rscript -e 'library(testthat); test_file("tests/testthat/test-fcs.R", reporter = "summary")'

# Lint
Rscript -e 'lintr::lint_dir("app")'
```

## Test layout

```text
tests/
├── testthat.R                 # Test runner
└── testthat/
    ├── helper-app.R           # Sources app helpers and shared fixtures
    ├── test-*.R               # One file per module/helper area
```

The test suite uses `helper-app.R` to source helper functions without launching
the full Shiny app. Tests do not require network access, API keys or real survey
data; fixture data frames are constructed inline.

## What is covered

| Area | Example test files |
|---|---|
| Environment/config resolution | `test-utils-pipeline.R`, `test-fcs-thresholds.R` |
| DataBridges client and download helpers | `test-utils_databridges.R`, `test-download.R`, `test-cache.R` |
| Metadata and optional fields | `test-utils_metadata.R`, `test-optional-fields.R` |
| Filtering and choices | `test-utils_filters.R` |
| FCS/HHS/rCSI calculations and flags | `test-fcs.R`, `test-fsom-flags.R`, `test-indicator-checks.R`, `test-fewsnet.R` |
| Issue #166 calculation rules | `test-issue-166-calculations.R` |
| Overview categories and map | `test-overview.R`, `test-mod-overview.R` |
| Progress counts and map | `test-progress.R`, `test-mod-data-progress.R` |
| Enumerator performance and reports | `test-enumerator-performance.R`, `test-utils-reporting.R` |
| Admin boundaries and resolver | `test-admin-areas.R` |
| Disqualified time checks | `test-disqualified.R` |
| Module UI smoke tests | `test-mod-*.R` |
| Docker version assertions | `test-docker-versions.R` |

## Writing tests

### Pure functions

Prefer testing pure helpers in `app/R/` with small data frames:

```r
test_that("sum_num keeps completely unanswered components missing", {
  data <- data.frame(a = c(NA, 1, NA), b = c(NA, 2, 0))
  expect_equal(sum_num(data, c("a", "b")), c(NA, 3, 0))
})
```

Guidelines:

- Build minimal fixtures that include only the columns required by the rule.
- Test valid values, invalid values, all-missing rows and partial-missing rows.
- Test optional-column behaviour by omitting a column.
- Assert exact expected values, not only lengths or truthiness.
- For flag counts, assert both triggered and non-triggered rows where useful.
- Do not depend on external files, network calls or secrets.

### Shiny modules

Module tests use `shiny::testServer()` to exercise outputs and reactive wiring
without a browser:

```r
testServer(
  mod_overview_server,
  args = list(
    data = reactive(data),
    data_error = reactive(NULL),
    country_iso3 = reactive("COG")
  ),
  {
    expect_equal(output$n_impossible, "1")
  }
)
```

Use module tests for wiring, labels, empty/error states and regression checks on
displayed counts.

### Reporting and CSV output

Tests for `utils_reporting.R` and `utils_enumerator_performance.R` should verify:

- approved column names and order;
- report rows only for triggered checks (and trend checks only at threshold);
- Data Reliability Score rows are excluded;
- UTF-8 BOM is written;
- placeholders are replaced with generated values.

## Continuous integration

The R test/lint workflow is defined in `.github/workflows/r-tests.yml` but is
currently commented out/disabled. When enabling it:

- Install the system libraries needed to build/restore packages (see the
  Dockerfile).
- Use `r-lib/actions/setup-r@v2` and `r-lib/actions/setup-renv@v2`.
- Run `Rscript tests/testthat.R`.
- Install `lintr` if needed and run `lintr::lint_dir("app")`, failing on lints.

The Docker workflow includes smoke tests on the built image:

- all `renv.lock` packages are installed at the locked versions;
- core R packages load;
- the Python interpreter has a shared library (`Py_ENABLE_SHARED`);
- `data-bridges-client` is 9.0.3 and `data-bridges-knots` is 4.2.1.

## Notebooks and manual checks

Quarto notebooks under `notebooks/` provide exploratory and validation checks
against sample surveys. See [Flag Validation](VALIDATION.md) and the
[Validation examples](../examples/flag-validation.md).

## Documentation site checks

From the documentation repository:

```bash
quarto render
```

Before opening a pull request, confirm the render completes and internal links
work. See [Building the Site](../guides/BUILD_SITE.md).
