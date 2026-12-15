---
title: "Building the Site"
---

This documentation site is built with [Quarto](https://quarto.org/) and
published to GitHub Pages. The setup follows the reference
[JOR Data Quality Automation documentation](https://github.com/WFP-VAM/JOR-data-quality-automation-docs).

## Prerequisites

Install Quarto from <https://quarto.org/docs/get-started/>.

Check the installation:

```bash
quarto --version
```

## Preview locally

From the documentation repository root:

```bash
quarto preview
```

Quarto builds the site, starts a local web server, opens the browser and reloads
automatically when source files change. By default the output is written to
`_site/` (gitignored).

## Build without serving

```bash
quarto render
```

The static HTML site is written to `_site/`.

## Project structure

```text
.
├── _quarto.yml                 # Website layout, navigation and format
├── _brand.yml                  # WFP brand: colours, fonts, logos
├── custom.scss                 # Bootstrap/Quarto theme customisations
├── styles.css                  # Additional CSS
├── _includes/
│   └── logo-link.html          # Makes the navbar logo link to wfp.org
├── index.qmd                   # Home page
├── guides/                     # Installation, quick start, configuration, site maintenance
├── user-guide/                 # Application user guide
├── development/                # Developer documentation
├── reference/                  # Reference tables
├── examples/                   # Worked examples
└── .github/workflows/
    └── publish-docs.yml        # GitHub Actions build and deploy
```

## How the site is configured

### `_quarto.yml`

Defines:

- **Website type and output directory:** `_site/`
- **Navbar and sidebar navigation**
- **Search** (enabled in the navbar and sidebar)
- **Theme and styling:** `_brand.yml`, `custom.scss`, `styles.css`
- **Page features:** table of contents, code copy, external-link icons,
  breadcrumbs, previous/next navigation and back-to-top
- **Mermaid diagrams:** pages with diagrams use the `.qmd` extension and
  `{mermaid}` blocks so Quarto renders them to SVG during the build
  (`mermaid-format: svg`); avoid adding executable R/Python chunks unless
  intended

### `_brand.yml`

Contains the WFP colour palette, Open Sans typography and logo URLs. Reuse it
for consistency with other WFP VAM documentation sites.

### `custom.scss` and `styles.css`

Theme and layout customisations. Keep changes minimal and consistent with the
WFP brand.

### `_includes/logo-link.html`

JavaScript include that makes the navbar logo open the WFP website.

## GitHub Pages deployment

The workflow `.github/workflows/publish-docs.yml` deploys the site automatically.

Triggers:

- Push to `main` or `master`
- Manual `workflow_dispatch`

Workflow steps:

1. Check out the repository.
2. Install Quarto.
3. Render the site (`quarto render`).
4. Upload `_site/` as a GitHub Pages artifact.
5. Deploy to GitHub Pages.

### One-time GitHub setup

In the repository:

1. Open **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Ensure Actions are allowed to deploy pages (the workflow requests
   `pages: write` and `id-token: write`).

After that, every push to `main` updates the published site.

## Adding a page

1. Create a `.md` or `.qmd` file in the relevant directory.
2. Add front matter:

   ```yaml
   ---
   title: "Page Title"
   ---
   ```

3. Add the page to the **navbar** and/or **sidebar** in `_quarto.yml`.
4. Preview with `quarto preview`.
5. Check that internal links resolve and the page appears in navigation.

Use `.md` for plain Markdown and `.qmd` when you need Quarto-specific layouts,
callouts, grids or executable code.

## Adding images or diagrams

- Put images in a dedicated folder (for example `images/`) and link with
  relative paths.
- Prefer Mermaid diagrams in fenced `{mermaid}` blocks; the project renders
  Mermaid to SVG during the build (`mermaid-format: svg`).
- Avoid committing large binary files. Screenshots should be current and
  relevant.

## Troubleshooting

### `quarto: command not found`

Install Quarto and restart the terminal. Confirm `quarto --version` works.

### Changes do not appear

Stop `quarto preview`, remove the cache, and restart:

```bash
rm -rf .quarto _site
quarto preview
```

### Links break after renaming a page

Search the repository for the old filename and update:

- `_quarto.yml`
- Markdown links in other pages
- Any redirects or README references

### Deployment fails on GitHub

Check:

- **Settings → Pages → Source** is set to **GitHub Actions**.
- The workflow has `pages: write` and `id-token: write` permissions.
- The render step completed without errors in the Actions log.
