---
title: "Configuration"
---

The application separates **secrets**, **non-secret settings** and
**runtime user input**.

## Configuration layers

| Layer | File or source | Examples |
|---|---|---|
| Secret environment variables | `.Renviron` (gitignored) or deployment environment | `WFP_API_CLIENT_ID`, `WFP_API_CLIENT_SECRET` |
| Non-secret configuration | `config.yml` | Python venv path, Shiny upload limit, API base URL |
| Environment overrides | Process environment | `UV_PROJECT_ENVIRONMENT`, `SHINY_MAX_REQUEST_SIZE`, cache settings |
| Runtime user input | App UI | DataBridges API key, country, survey, filters, collection target |

Environment variables take precedence over `config.yml`, which takes precedence
over built-in defaults.

## Secrets

### WFP API Gateway credentials

These are application-level OAuth credentials used by the Python DataBridges
client:

```dotenv
WFP_API_CLIENT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
WFP_API_CLIENT_SECRET=your-secret
```

Copy `.Renviron.example` to `.Renviron` for local development. Never commit
`.Renviron`.

### DataBridges API key

The DataBridges API key is deliberately **not** read from the environment. The
user enters it in the app's **Get Data** tab; it is kept in memory for the
session only and never persisted or logged.

## Non-secret settings (`config.yml`)

The repository includes:

```yaml
default:
  app:
    name: "Data Quality Automation"
    python_venv: "../.venv"
  shiny:
    max_request_size: "100MB"
  databridges:
    api_base_url: "https://api.wfp.org"
    version: "v1"
```

Environment variables can override these settings. See the
[Configuration Reference](../reference/CONFIGURATION.md) for the full list.

## Shared survey cache

Survey downloads and questionnaire metadata are cached on disk to avoid repeated
DataBridges calls.

| Variable | Default | Purpose |
|---|---|---|
| `DQA_CACHE_DIR` | `cache` (`/srv/cache` in Docker) | Cache directory |
| `DQA_CACHE_TTL_HOURS` | `6` | Cache lifetime in hours |
| `DQA_CACHE_ENABLED` | `true` | Set to `false` to disable cache reads/writes |

In deployments, mount a persistent encrypted volume (for example Amazon EFS) at
`/srv/cache`. Survey payloads may contain PII and must follow WFP data handling
and retention rules. See [Data Pipeline](../development/DATA_PIPELINE.qmd) and
the application repository's `docs/cache-security-review.md`.

## WFP admin boundaries

The app bundles the derived WFP Admin 0/1/2 extracts in
`app/data/admin-boundaries/wfp_admin_areas.parquet`. In deployment, it can load
a copy from S3 or HTTP and cache it locally.

| Variable | Purpose |
|---|---|
| `DQA_WFP_BOUNDARY_URL` | HTTP(S) URL for `wfp_admin_areas.parquet` (takes precedence over S3) |
| `DQA_WFP_BOUNDARY_S3_URI` | S3 URI, e.g. `s3://bucket/path/wfp_admin_areas.parquet` |
| `DQA_WFP_BOUNDARY_S3_REGION` | AWS region (falls back to `AWS_REGION` / `AWS_DEFAULT_REGION`) |
| `DQA_WFP_BOUNDARY_S3_ROLE_ARN` | Optional cross-account role to assume |
| `DQA_WFP_BOUNDARY_S3_SESSION_NAME` | Optional AssumeRole session name |
| `DQA_WFP_BOUNDARY_CACHE_HOURS` | Cache lifetime in hours (default `24`) |

If the remote source is unavailable, the app falls back to the bundled local
file. See [Admin Boundaries](../development/ADMIN_BOUNDARIES.md).

## Data-driven configuration files

| File | Purpose |
|---|---|
| `app/data/fcs_thresholds.csv` | Country-specific Standard/High FCS threshold mapping |
| `app/data/report_definitions.csv` | Approved check wording, thresholds, classifications and report messages |
| `app/data/admin-boundaries/wfp_admin_areas.parquet` | Bundled WFP admin boundaries |
| `app/data/admin-boundaries/README.md` | Boundary schema, coverage and rebuild notes |

## Security checklist

- Do not commit `.Renviron`, API keys, survey responses or enumerator/supervisor
  identifiers.
- Keep raw XLSForms in the agreed WFP SharePoint/Teams location, not Git.
- Use encrypted storage for the shared cache.
- Restrict cache directory permissions to the application user.
- Review `docs/cache-security-review.md` in the application repository before
  production use.
