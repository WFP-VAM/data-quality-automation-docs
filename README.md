# WFP Data Quality Automation — Documentation

This repository contains the developer and user documentation website for the
[WFP VAM Data Quality Automation](https://github.com/WFP-VAM/data-quality-automation)
application.

The site is built with [Quarto](https://quarto.org/) and published to GitHub
Pages.

## Live documentation

Once GitHub Pages is enabled for this repository, the documentation is
available at:

**https://wfp-vam.github.io/data-quality-automation-docs/**

## Repository structure

```text
.
├── _quarto.yml                 # Quarto website configuration
├── _brand.yml                  # WFP visual identity (colours, fonts, logos)
├── custom.scss                 # Theme customisations
├── styles.css                  # Additional CSS
├── _includes/                  # HTML includes (logo link)
├── index.qmd                   # Documentation home page
├── guides/                     # Installation, quick start, configuration, docs maintenance
├── user-guide/                 # Application user guide
├── development/                # Architecture, flag engine, pipeline, testing, deployment
├── reference/                  # Configuration, data files, glossary
├── examples/                   # Worked examples and validation walkthroughs
└── .github/workflows/          # Automatic GitHub Pages deployment
```

## Preview locally

### Prerequisites

- [Quarto](https://quarto.org/docs/get-started/) (1.6 or newer recommended)
- Git
- A code editor

### Preview

From the repository root:

```bash
quarto preview
```

Quarto builds the site, starts a local web server, opens your browser and
reloads when you edit source files.

### Build without serving

```bash
quarto render
```

The rendered HTML site is written to `_site/` (ignored by Git).

## Editing the documentation

1. Edit the relevant Markdown (`.md`) or Quarto (`.qmd`) file.
2. Add or update navigation entries in `_quarto.yml` when adding a page.
3. Preview locally with `quarto preview`.
4. Commit and push your changes.
5. GitHub Actions automatically builds and deploys the site to GitHub Pages.

See [Building the Site](guides/BUILD_SITE.md) and the
[Documentation Guide](guides/DOCUMENTATION_GUIDE.md) for detailed maintenance
instructions.

## Automatic deployment

The workflow in `.github/workflows/publish-docs.yml` runs on pushes to `main`
(or `master`) and can also be triggered manually. It:

1. Checks out the repository.
2. Installs Quarto.
3. Renders the site into `_site/`.
4. Uploads the site as a GitHub Pages artifact.
5. Deploys it to GitHub Pages.

### One-time repository setting

In GitHub, open **Settings → Pages** and set **Source** to **GitHub Actions**.
The workflow will then publish the site automatically.

## Documentation structure

- **Getting Started** — installation, quick start, configuration and local
  development workflow.
- **User Guide** — how to use each page of the dashboard, from getting data to
  downloading reports.
- **Development** — architecture, flag engine, data pipeline, admin boundaries,
  testing, contributing, deployment and validation.
- **Reference** — environment variables, configuration keys, data files and
  glossary.
- **Examples** — worked validation and DataBridges discovery examples.
- **Documentation Site** — how to build, preview, maintain and publish this site.

## Related repositories

- **Application:** [WFP-VAM/data-quality-automation](https://github.com/WFP-VAM/data-quality-automation)
- **Reference documentation site:** [WFP-VAM/JOR-data-quality-automation-docs](https://github.com/WFP-VAM/JOR-data-quality-automation-docs)
- **Documentation repository:** [WFP-VAM/data-quality-automation-docs](https://github.com/WFP-VAM/data-quality-automation-docs)

## License

See [LICENSE](LICENSE). This documentation supports the WFP VAM Data Quality
Automation project.
