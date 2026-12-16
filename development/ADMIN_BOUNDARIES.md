---
title: "Admin Boundaries"
---

Maps and admin-area filters use the **WFP Global Administrative Boundaries** as
the authoritative geographic reference. OCHA P-codes remain the stable
cross-survey key because DataBridges surveys are coded with OCHA P-codes.

## App-ready artifact

The bundled file is:

```text
app/data/admin-boundaries/wfp_admin_areas.parquet
```

Schema:

| Column | Meaning |
|---|---|
| `iso3` | Country ISO3. The WFP `PSE` layer is stored as `PSE`; the app maps the `PSG` country to Gaza features only. |
| `admin_level` | 0, 1 or 2 |
| `pcode` | OCHA P-code crosswalked onto the WFP feature (may be null for new/split WFP units) |
| `name` | WFP admin area name |
| `adm1_name` | WFP Admin 1 name for Admin 2 rows |
| `parent_pcode` | Crosswalked Admin 1 P-code for Admin 2 rows |
| `admin_id` | WFP feature id (`adm0_id` / `adm1_id` / `adm2_id`) |
| `objectid` | WFP feature id |
| `validity` | WFP validity flag |
| `geometry` | Flat WKB polygon/multipolygon, EPSG:4326 |

Current export:

- 16 Admin 0, 234 Admin 1 and 2,966 Admin 2 features.
- P-code coverage: 13/16 Admin 0, 225/234 Admin 1, 2,740/2,966 Admin 2.
- Features without an OCHA equivalent remain with a null `pcode`; the app assigns
  an internal key `WFP-<iso3>-<level>-<objectid>` so GPS/name assignments still
  count on maps.
- Douglas-Peucker simplification at 60 m (`--simplify-m`; use `0` for full
  precision), zstd compression, about 13 MB.
- Gaza (`PSG`) is filtered to WFP `PSE` Gaza Strip features: 1 Admin 0, 1 Admin 1
  and 5 Admin 2 units. The West Bank is excluded.

See `app/data/admin-boundaries/README.md` in the application repository for the
source details.

## Resolver order

`utils_admin_areas.R` (`resolve_admin_areas()`) assigns every interview to
canonical Admin 1 and Admin 2 areas using the first available source:

1. **Admin 2 P-code** — including P-codes stored in a name column when
   applicable.
2. **Parent-aware Admin 2 name** — names are accepted when globally unique, or
   when the Admin 1 parent is known.
3. **GPS point-in-polygon** — using the boundary polygons.

The resolver returns:

- `admin1_pcode`, `admin1_name`
- `admin2_pcode`, `admin2_name`
- `admin_source` (`pcode`, `name`, `gps`, or `NA`)
- diagnostics about unmatched records

The `boundaries` argument is the integration seam for alternative boundary
sources.

## Display labels

`enrich_admin_labels()` runs during pipeline preparation and adds:

- `Admin1Label`
- `Admin2Label`
- `ADMIN1PCODE`
- `ADMIN2PCODE`

The sidebar filters prefer readable WFP names while preserving the original
survey columns. Unmatched P-codes/names and diagnostics are logged for
troubleshooting.

## Runtime loading and S3/HTTP configuration

`utils_admin_parquet.R` reads the GeoParquet file natively with `nanoparquet`
plus a small WKB parser, avoiding GDAL, Arrow or Python at runtime.

In deployment, point the app at the derived artifact in S3:

| Variable | Purpose |
|---|---|
| `DQA_WFP_BOUNDARY_S3_URI` | `s3://bucket/key/wfp_admin_areas.parquet` |
| `DQA_WFP_BOUNDARY_S3_REGION` | AWS region (falls back to `AWS_REGION` / `AWS_DEFAULT_REGION`) |
| `DQA_WFP_BOUNDARY_S3_ROLE_ARN` | Optional cross-account role to assume |
| `DQA_WFP_BOUNDARY_S3_SESSION_NAME` | Optional AssumeRole session name |
| `DQA_WFP_BOUNDARY_CACHE_HOURS` | Cache lifetime for the downloaded file (default 24) |
| `DQA_WFP_BOUNDARY_URL` | HTTP(S) URL; takes precedence over S3 |

Behaviour:

- The artifact is downloaded to `$DQA_CACHE_DIR/boundaries/wfp_admin_areas.parquet`.
- `paws.storage` handles S3; `paws.security.identity` assumes the optional role.
- If S3/HTTP is unavailable, misconfigured or packages are missing, the app logs
  a warning and falls back to the bundled local WFP file.
- The legacy OCHA GeoParquet and per-country GeoJSONs are retained only as
  fallbacks and as the source of the P-code crosswalk.

## Rebuilding the artifact

The raw WFP files are global, full-resolution layers (about 716 MB total) and
are not committed. Place them in `app/data/admin-boundaries/`:

- `ge_adm0.parquet`
- `ge_adm1.parquet`
- `ge_adm2.parquet`

Keep the legacy `ocha_admin_areas.parquet` for the P-code crosswalk, then run
from the application repository root:

```bash
uv run tools/build_wfp_admin_areas.py
```

The script writes `wfp_admin_areas.parquet` next to the inputs. Raw files are
ignored by Git and Docker; only the derived artifact is shipped.

Related scripts:

- `tools/build_admin_geoparquet.py` — builds the consolidated OCHA GeoParquet.
- `tools/download_admin_boundaries.R` — downloads legacy per-country GeoJSONs.

## Maps in the app

- **Data Quality Overview** — Admin 2 choropleth for the placeholder Data
  Reliability Score, using current flag counts and a green-to-red palette.
- **Data Collection Progress** — Admin 2 interviews map; tooltip shows only the
  absolute interview count.
- Both maps are rendered with the vendored Leaflet library in `app/www/` using
  R-computed fills.
- Map tooltips and full-screen behavior are described in the
  [User Guide](../user-guide/index.md).
