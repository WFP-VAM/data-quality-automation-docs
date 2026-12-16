---
title: "Configuration Reference"
---

This page lists the application's configuration files, environment variables and
secrets.

## Configuration precedence

For non-secret settings, the resolution order is:

1. Environment variable (if set and non-empty)
2. `config.yml`
3. Built-in default

Secrets are read from environment variables (locally loaded from `.Renviron`).

## `config.yml` keys

The repository's `config.yml`:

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

Currently resolved by `app/global.R`:

| Key | Environment override | Default | Meaning |
|---|---|---|---|
| `default.app.python_venv` | `UV_PROJECT_ENVIRONMENT` | `../.venv` | Python virtual environment used by `reticulate` |
| `default.shiny.max_request_size` | `SHINY_MAX_REQUEST_SIZE` | `100MB` | Shiny maximum request size (parsed by `parse_size()`) |

`default.app.name`, `default.databridges.api_base_url` and
`default.databridges.version` document deployment/application metadata in the
configuration file.

## Secrets

| Variable | Required | Purpose |
|---|---|---|
| `WFP_API_CLIENT_ID` | Yes | WFP API Gateway OAuth client id |
| `WFP_API_CLIENT_SECRET` | Yes | WFP API Gateway OAuth client secret |

The **DataBridges API key** is not an environment variable. Users enter it in
the app's **Get Data** tab; it is kept in memory for the session only.

## Survey and questionnaire cache

| Variable | Default | Purpose |
|---|---|---|
| `DQA_CACHE_DIR` | `cache` (`/srv/cache` in Docker) | Root directory for survey/questionnaire/boundary cache |
| `DQA_CACHE_TTL_HOURS` | `6` | Survey and questionnaire cache lifetime in hours |
| `DQA_CACHE_ENABLED` | `true` | Set to `false` to bypass all cache reads/writes |
| `DQA_WFP_BOUNDARY_CACHE_HOURS` | `24` | Cache lifetime for the downloaded WFP boundary artifact |

Cache files:

```text
$DQA_CACHE_DIR/
├── surveys/          # survey Parquet/RDS + JSON sidecars
├── questionnaires/   # questionnaire metadata RDS
└── boundaries/       # wfp_admin_areas.parquet
```

## WFP admin boundaries

| Variable | Default | Purpose |
|---|---|---|
| `DQA_WFP_BOUNDARY_URL` | unset | HTTP(S) URL for `wfp_admin_areas.parquet`; takes precedence over S3 |
| `DQA_WFP_BOUNDARY_S3_URI` | unset | S3 URI for the derived boundary artifact |
| `DQA_WFP_BOUNDARY_S3_REGION` | fallback `AWS_REGION`, then `AWS_DEFAULT_REGION` | AWS region for S3 |
| `DQA_WFP_BOUNDARY_S3_ROLE_ARN` | unset | Optional cross-account IAM role to assume |
| `DQA_WFP_BOUNDARY_S3_SESSION_NAME` | `dqa-admin-boundaries` | AssumeRole session name |
| `DQA_WFP_BOUNDARY_CACHE_HOURS` | `24` | Hours before re-downloading the remote boundary artifact |

If no remote source is configured or loading fails, the app uses the bundled
`app/data/admin-boundaries/wfp_admin_areas.parquet`.

## Docker environment

The runtime image sets:

```text
DQA_CACHE_DIR=/srv/cache
DQA_CACHE_TTL_HOURS=6
DQA_CACHE_ENABLED=true
UV_PROJECT_ENVIRONMENT=/srv/.venv
RENV_CONFIG_SYNCHRONIZED_CHECK=FALSE
SHINY_LOG_STDERR=1
```

See [Deployment](../development/DEPLOYMENT.md) for the full container setup.

## Credential and settings checklist

- [ ] `.Renviron` exists locally with `WFP_API_CLIENT_ID` and
      `WFP_API_CLIENT_SECRET`.
- [ ] `.Renviron` is not committed to Git.
- [ ] Python virtual environment exists and is compatible with `reticulate`.
- [ ] In deployments: cache volume/EFS mounted at `/srv/cache` with restricted
      permissions and encryption.
- [ ] In deployments: boundary S3/HTTP source configured or bundled fallback
      accepted.
- [ ] DataBridges API key is provided by the user at runtime.
