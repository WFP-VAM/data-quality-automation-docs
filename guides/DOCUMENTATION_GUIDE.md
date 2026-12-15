---
title: "Documentation Guide"
---

This guide explains how this documentation site is organized and how to keep it
accurate and maintainable.

## Documentation repositories

| Repository | Purpose |
|---|---|
| [WFP-VAM/data-quality-automation-docs](https://github.com/WFP-VAM/data-quality-automation-docs) | Published documentation site (this repository) |
| [WFP-VAM/data-quality-automation](https://github.com/WFP-VAM/data-quality-automation) | Application source code and working notes under `docs/` |
| [WFP-VAM/JOR-data-quality-automation-docs](https://github.com/WFP-VAM/JOR-data-quality-automation-docs) | Reference documentation structure and Quarto setup |

This site is the published entry point for users and developers. The
application repository's `docs/` folder holds working design, requirements and
validation documents (including Assessment-team manual checks). When a change
affects architecture, configuration, calculations or user-visible behaviour,
update this site and the relevant working note in the application repository.

## Documentation structure

| Section | Audience | Content |
|---|---|---|
| **Getting Started** (`guides/`) | New developers | Installation, quick start, configuration, local workflow |
| **User Guide** (`user-guide/`) | Analysts, VAM staff, team leads | What each dashboard page shows and how to use it |
| **Development** (`development/`) | Contributors | Architecture, flag engine, pipeline, boundaries, testing, deployment, validation |
| **Reference** (`reference/`) | Developers | Environment variables, configuration keys, bundled data files, glossary |
| **Examples** (`examples/`) | Developers and validators | Worked validation and discovery examples |
| **Documentation Site** (`guides/BUILD_SITE.md`, this page) | Documentation maintainers | How to build, preview and publish the site |

## Writing style

- Use clear, direct language and short sections.
- State the **purpose** of a page or feature before implementation details.
- Use tables for options, environment variables and mappings.
- Use `::: {.callout-note}`, `.callout-tip`, `.callout-warning` and
  `.callout-important` for important context.
- Put commands in fenced code blocks with a language tag (`bash`, `r`, `yaml`,
  `json`, `text`).
- When referring to source files, use code formatting with repository paths,
  for example `app/R/utils_food_security.R`.
- Keep user-guide instructions UI-focused; keep implementation detail in the
  Development section.
- Do not include secrets, API keys, real survey responses or enumerator names in
  examples.

## When to update documentation

Update this site when a change affects any of the following:

| Change | Pages to review |
|---|---|
| New or changed dashboard tab/page | `user-guide/`, `development/ARCHITECTURE.qmd`, `guides/QUICK_START.md` |
| New or changed environment variable or config key | `guides/CONFIGURATION.md`, `reference/CONFIGURATION.md`, `development/DEPLOYMENT.md` if deployment-related |
| New or changed data quality check | `development/FLAG_ENGINE.md`, `development/VALIDATION.md`, user guide if the check is explained |
| Changed indicator calculation or threshold | `development/FLAG_ENGINE.md`, user guide pages for affected indicators |
| Changed cache, download or formatting pipeline | `development/DATA_PIPELINE.qmd` |
| Changed admin boundaries or map behaviour | `development/ADMIN_BOUNDARIES.md`, user guide pages with maps |
| Changed tests, CI or development workflow | `development/TESTING.md`, `development/CONTRIBUTING.md` |
| New bundled data file or report definition | `reference/DATA_FILES.md` |
| New deployment step or Docker change | `development/DEPLOYMENT.md` |
| New documentation page | `_quarto.yml` navigation and cross-links |

## Adding or editing pages

1. Edit the file in the appropriate folder.
2. Add front matter with a title:

   ```yaml
   ---
   title: "Page Title"
   ---
   ```

3. Use relative Markdown links to other pages (for example
   `[Testing](../development/TESTING.md)`).
4. Add new pages to both the **navbar** and **sidebar** in `_quarto.yml`.
5. Run `quarto preview` and check:
   - the page renders without warnings,
   - navigation and search find it,
   - internal links work,
   - code blocks and tables are readable.
6. Run `quarto render` before opening a pull request.

## Documentation review checklist

- [ ] The page has a clear title and purpose.
- [ ] Commands and paths match the current application repository.
- [ ] Environment variables match `app/R/utils_env.R`, `app/R/utils_cache.R`,
      `app/R/utils_admin_parquet.R`, `config.yml` and `.Renviron.example`.
- [ ] No secrets, API keys, personal data or real survey rows are included.
- [ ] New pages are linked from `_quarto.yml` and the home page or a relevant
      index page.
- [ ] Internal links resolve.
- [ ] `quarto render` succeeds locally.
- [ ] The GitHub Actions workflow succeeds after merging to `main`.

## Ownership and questions

Documentation changes are part of the normal pull-request workflow. For
questions about the application, open an issue in the
[application repository](https://github.com/WFP-VAM/data-quality-automation).
For problems with the documentation site, open an issue in the
[documentation repository](https://github.com/WFP-VAM/data-quality-automation-docs).
