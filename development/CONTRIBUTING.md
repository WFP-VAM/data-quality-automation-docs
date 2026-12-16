---
title: "Contributing"
---

This page describes the development conventions for the application and the
documentation site.

## Branching workflow

1. Start from the branch indicated in the issue or from `develop`.
2. Create a focused branch using a descriptive name, for example:

   ```text
   166-fix-flags-calculations-based-on-assessment-team-review
   150-create-developer-documentation
   ```

3. Make small, focused commits.
4. Open a pull request with:
   - a summary of the change;
   - the issue number;
   - test evidence (`Rscript tests/testthat.R`);
   - screenshots or notes for UI changes;
   - documentation updates.

## Commit messages

Use conventional prefixes followed by a concise imperative summary and the issue
number where applicable:

```text
feat(food-security): add indicator checks and priority filters (#56)
fix(overview): count interviews by most serious type (#166)
docs: document WFP-first boundaries and S3 setup (#132)
style(ui): tighten global bslib spacing (#155)
test: cover skip-aware expenditure zeroes (#166)
chore(deps): update data-bridges-knots
```

## Code conventions

### R helpers

- Put calculation and data logic in `app/R/utils_*.R` as pure functions.
- Keep Shiny modules (`app/modules/mod_*.R`) thin: UI, reactives and wiring.
- Use descriptive names and roxygen comments for exported/helper functions.
- Prefer `dplyr`/base R idioms already used in the codebase.
- Handle missing/optional columns explicitly; never assume a survey has every
  indicator.
- Return `NA` for not-applicable calculations rather than silently treating
  missing as zero, except where questionnaire skip rules justify a true zero.
- Avoid side effects in calculation helpers; pass data explicitly.

### Modules and UI

- Use `bslib` cards, layouts and the WFP `_brand.yml` palette.
- Provide accessible tooltips/help icons for metric definitions.
- Show informative empty/error states instead of crashing.
- Preserve the global filter and reset behaviour.
- Keep labels consistent with `app/data/report_definitions.csv` and the check
  catalogue.

### Tests and linting

- Add tests for every calculation change and regression fix.
- Run `Rscript tests/testthat.R` and `lintr::lint_dir("app")` before opening a
  pull request.
- See [Testing](TESTING.md) for patterns and examples.

## Dependencies

### R (`renv`)

```r
renv::install("package")
renv::snapshot()
```

Commit the updated `renv.lock`. If the package needs system libraries, update
the Dockerfile build stage as well.

### Python (`uv`)

```bash
uv add package
```

Commit `pyproject.toml` and `uv.lock`. Update the version assertions in the
Dockerfile when upgrading `data-bridges-client` or `data-bridges-knots`.

## Data and security rules

**Never commit:**

- `.Renviron`, API keys, client secrets or tokens;
- survey responses or downloaded survey data;
- cache files, generated reports or metadata snapshots;
- enumerator/supervisor names or other personally identifiable information;
- raw XLSForms if restricted; retain them in the agreed WFP SharePoint/Teams
  location.

Additional rules:

- Do not bake secrets into the Docker image (note the temporary build-arg flow
  documented in the Dockerfile for HIP).
- Do not log row-level data, names or API keys.
- Keep the shared cache encrypted, permission-restricted and outside Git.
- Review `docs/cache-security-review.md` before production changes.

## Documentation updates

Documentation lives in this separate repository. Update it when a change
affects:

- user-visible behaviour or labels;
- architecture or module responsibilities;
- environment variables or configuration;
- data quality checks or thresholds;
- data files;
- deployment or development workflow.

At minimum, update the relevant page here and the working design note in the
application repository's `docs/` when applicable. See the
[Documentation Guide](../guides/DOCUMENTATION_GUIDE.md).

## Pull-request checklist

- [ ] The change is focused on the linked issue.
- [ ] Tests added/updated and `Rscript tests/testthat.R` passes.
- [ ] `lintr::lint_dir("app")` passes or has no new warnings.
- [ ] No secrets, survey data or PII are included.
- [ ] Dependencies are locked (`renv.lock`, `uv.lock`) and Docker assertions
      updated if needed.
- [ ] User-visible changes are reflected in the documentation site.
- [ ] Documentation site renders locally with `quarto render` when docs change.
- [ ] Screenshots/notes are included for UI changes.
