---
title: "Flag Engine"
---

The flag engine calculates food-security indicators and data quality flags from
the prepared survey data. It lives mainly in:

- `app/R/utils_food_security.R` — core indicator calculations, FCS/HHS/rCSI,
  expenditure helpers, time checks, engine aggregation.
- `app/R/utils_indicator_checks.R` — additional instance checks, applicability
  rules, FEWS NET matrix cell logic, per-enumerator trend thresholds.
- `app/R/utils_overview.R` — interview categories by most serious type and
  Overview totals.
- `app/R/utils_fewsnet.R` — 45-cell FEWS NET matrix aggregation/rendering.
- `app/R/utils_check_catalogue.R` — check explanations, recommended actions and
  classifications.
- `app/data/report_definitions.csv` — approved report wording, thresholds and
  trend metadata.

The main entrypoint is `compute_food_security_flags(data, fcs_thresholds,
include_interview_flags = FALSE)`.

## Classifications and terminology

| Classification | Meaning |
|---|---|
| **Impossible** | A contradiction that should not occur in valid data |
| **Unlikely** | A suspicious but possible pattern requiring review |
| **Disqualified Interview** | A critical interview-level time check: overnight or under 15 minutes |

A **flag** is a triggered check instance. An interview can trigger several
flags. An interview is assigned to its **most serious type** using the
precedence:

```text
Disqualified Interview  >  Impossible  >  Unlikely
```

The Food Security Indicators charts and Enumerator Performance show flag counts.
The Overview KPI cards and the engine's interview category totals count
interviews once by most serious type. Keep this distinction explicit when
adding new metrics.

## Indicator calculations

### Food Consumption Score (FCS)

Weights (`FCS_WEIGHTS` in `utils_food_security.R`):

| Food group | Weight |
|---|---:|
| `FCSStap` (staples) | 2 |
| `FCSPulse` (pulses) | 3 |
| `FCSVeg` (vegetables) | 1 |
| `FCSFruit` (fruit) | 1 |
| `FCSPr` (protein) | 4 |
| `FCSDairy` (dairy) | 4 |
| `FCSSugar` (sugar) | 0.5 |
| `FCSFat` (oil/fat) | 0.5 |

Rules:

- Food group values `< 0` or `>= 8` are invalid and become missing.
- A row is scored only when **every available FCS group** is answered (complete
  case). Missing or invalid groups make FCS `NA`.
- A score `< 0` or `>= 113` is invalid and becomes missing.
- `FCSStap`/`FCSFat`/`FCSSugar`/etc. absent from the survey are ignored; the
  weights are matched by column name.
- Conditions expect food groups answered `0` when the questionnaire skip rules
  determine a true zero; blank answers stay missing.

FCS categories (`fcs_category()`):

| Threshold profile | Poor | Borderline | Acceptable |
|---|---|---|---|
| **Standard / low** (21/35) | `FCS <= 21` | `21 < FCS <= 35` | `FCS > 35` |
| **High** (28/42) | `FCS <= 28` | `28 < FCS <= 42` | `FCS > 42` |

The profile is selected per country from `app/data/fcs_thresholds.csv`. Known
countries auto-select Standard or High; unknown countries use the Get Data
selector (default Standard). The same profile is used across the dashboard.

### Household Hunger Scale (HHS)

HHS uses three components: `HHSNoFood`, `HHSNotEat`, `HHSBedHung` and their
frequency columns `*_FR`.

The yes/no answer applies the questionnaire skip logic, and the frequency
answer provides the score:

- `no` → 0
- `yes` + rarely/sometimes (codes 1 or 2) → 1
- `yes` + often (code 3) → 2

The component score is `NA` when the yes/no answer is `"yes"` but the frequency
is missing. A component with both yes/no and frequency missing is incomplete.
If frequency columns are entirely absent, the yes/no columns are used as a
documented 0–3 fallback.

The total HHS score is the sum of the three components (0–6). The severe
threshold is `HHS >= 5`.

### Reduced Coping Strategies Index (rCSI)

Weights (`RCSI_WEIGHTS`):

| Component | Weight |
|---|---:|
| `rCSILessQlty` | 1 |
| `rCSIBorrow` | 2 |
| `rCSIMealNb` | 1 |
| `rCSIMealSize` | 1 |
| `rCSIMealAdult` | 3 |

The score is the weighted sum of answered components; completely unanswered
rCSI blocks return `NA` rather than 0. Maximum score is 56.

### Livelihood Coping Strategies (LCS)

Strategy columns are resolved across questionnaire naming conventions:

- `Lcs_*`
- `LcsR_*`
- `Lcsfs_*`
- `LcsEN_*`
- `LhCSI*`

Note/group columns without a strategy suffix are excluded. Duplicate aliases
(such as `Lcsfs_*` and `Lcs_*`) are collapsed before counting. N/A answers are
recognised by codes and labels including `0`, `4`, `9999`, `"n/a"`,
`"not applicable"` and Spanish equivalents.

Child-only strategy checks use `LCS_CHILD_RULES` and codes 3 (one-to-four
coding) or 20/30 (10/20/30 coding) while no child (or no female child for
marriage/out-school rules) is recorded. See `utils_food_security.R` for the
current rule list.

### Expenditure

- Amount columns are the monetary `_MN_` fields (`HHExpF*`, `HHExpNF*`). If a
  legacy/prepared dataset has no `_MN_` columns, the simple amount columns are
  used.
- Only monetary amounts are summed; yes/no columns are never added as amounts.
- Periods are converted to a monthly total:
  - `_7D` × `30/7`
  - `_6M` × `1/6`
  - `_1M` × 1
- Paired 0/1 acquisition questions distinguish skip zeros from missing amounts:
  - blank amount + paired question `0` → true zero
  - blank amount + paired question `1` → incomplete (`NA`)
- Group totals are `NA` when no amount/binary question is known or any item is
  incomplete. Total expenditure is `NA` if either food or non-food is `NA`.
- The additional z-score checks call `fsi_expenditure()`, which prefers an
  explicit total column (e.g. `TotalExpenditure`) when present and otherwise
  uses the food + non-food monthly total. The zero-expenditure checks use
  `expenditure_totals()` directly.
- Z-scores are computed across non-missing values; `NA` when fewer than 3 values
  or zero standard deviation.

### FEWS NET matrix

The fixed 45-cell matrix uses HHS rows (0, 1, 2–3, 4, 5–6), rCSI blocks (<4,
4–18, >18) and FCS columns (>35, 21.5–35, <21.5). Cut-offs are fixed by the
methodology and do not follow the country FCS threshold profile.

- **Unlikely** cells: 3, 4, 8, 9
- **Impossible** cells: 5, 10
- Interviews with missing FCS, rCSI or HHS are excluded from the matrix.

## Check catalogue

### Base impossible checks (`compute_food_security_flags()`)

| Check id | Rule |
|---|---|
| `rcsi_no_children` | No household member under 18 AND `rCSIMealAdult != 0` |
| `expenditure_zero` | Food and non-food expenditure both 0 |
| `expenditure_food_zero` | Food expenditure 0 |
| `expenditure_nonfood_zero` | Non-food expenditure 0 |
| `hhs_severe` | `HHS >= 5` AND FCS not poor |
| `lcs_children` | Child-only LCS strategy used without a child (or female child where required) |

### Additional checks (`FSI_EXTRA_CHECKS`)

| Check id | Indicator | Severity | Trend threshold |
|---|---|---|---|
| `expenditure_high` | Expenditure | Unlikely | 10% |
| `expenditure_low` | Expenditure | Unlikely | 10% |
| `fcs_identical` | FCS | Unlikely | 10% |
| `fcs_extremely_low` | FCS | Unlikely | none (all cases) |
| `fcs_very_high` | FCS | Unlikely | 20% |
| `fcs_low_cereal` | FCS | Unlikely | 10% |
| `fcs_low_fat` | FCS | Unlikely | 10% (high FCS contexts only) |
| `fcs_low_sugar` | FCS | Unlikely | 10% (high FCS contexts only) |
| `lcs_fs_na` | LCS | Unlikely | 10% |
| `lcs_en_na` | LCS | Unlikely | 10% |
| `rcsi_very_high` | rCS | Unlikely | 10% |
| `rcsi_low_coping` | rCS | Unlikely | 10% |
| `rcsi_high_coping` | rCS | Unlikely | 10% |
| `fews_unlikely` | rCS | Unlikely | 10% |
| `fews_impossible` | rCS | Impossible | none (all cases) |

### Interview time checks

| Check id | Rule | Classification |
|---|---|---|
| `disqualified_overnight` | Start at/after 8 PM and end before 6 AM | Disqualified Interview |
| `disqualified_duration` | Duration >= 0 and < 15 minutes | Disqualified Interview |

The checks use the recorded local clock time (timezone suffix dropped). Missing
or invalid timestamps are not applicable. These checks are not food-security
indicator flags and are excluded from the indicator charts, but appear in the
shared flag-type filter, Overview categories, Enumerator Performance and reports.

## Per-enumerator trend thresholds

Trend checks have a configured threshold (`threshold` in `FSI_EXTRA_CHECKS`).
The engine applies them per enumerator:

```r
apply_trend_thresholds(flags_by_check, data, thresholds)
```

- Enumerator grouping uses the resolved enumerator column (normally `EnuName`;
  see `filter_column_for(data, "enumerator")`).
- For each trend check, the flag is kept only for enumerators whose share of
  triggered interviews reaches the check threshold.
- All-case checks (threshold `NA`) are not thresholded.
- The same thresholded flags are used by the dashboard charts, Overview,
  Enumerator Performance and reports so views agree.

::: {.callout-note}
The exact enumerator identifier and supervisor/enumerator relationship matters
when a survey includes both `EnuName` and `EnuSupervisorName`. When validating
counts against an external workbook, confirm the grouping definition before
changing threshold logic.
:::

## Engine outputs

`compute_food_security_flags()` returns:

| Element | Contents |
|---|---|
| `rows` | One row per interview with date and most serious `category` |
| `by_indicator` | Triggered flag counts and interview counts by indicator, including `Overall` |
| `by_day` | Daily interview and flag totals, including severity-specific flag counts |
| `by_day_indicator` | Daily counts by indicator |
| `interview_flags` | Optional row-aligned logical matrix of triggered checks (`include_interview_flags = TRUE`) |
| `totals` | Disqualified, impossible, unlikely, no-flag interview counts, total covered interviews and total interviews |
| `checks` | Check catalogue with indicator, label, severity, interview and flag counts |
| `diagnostics` | FCS threshold profile, applicable indicators |

`summarise_flag_totals()` / `compute_flag_totals_by_type()` (`utils_overview.R`)
add:

- `flags`: triggered check instances per classification
- `interviews`: interviews assigned to each classification by most serious type
- `interviews_any`: interviews with at least one flag of each type
- `totals$no_flag` and `totals$interviews_with_flags`

## Missing data and optional fields

- Missing answers stay missing except where the questionnaire skip rule makes a
  blank a true zero (for example expenditure skip logic and explicit zero-coded
  FCS answers).
- FCS is complete-case for available food groups.
- Completely unanswered component blocks return `NA` for rCSI, HHS, LCS counts
  and child counts.
- Checks with missing inputs are not computed (the flag is `NA`, not `TRUE` or
  `FALSE`), so they do not inflate counts.
- Checks whose columns are absent from a survey are skipped; the rest of the
  engine continues.
- Optional indicator columns are validated with `utils_optional_fields.R`.
- Invalid values such as `"N/A"`, `""` and `-999` are coerced to `NA` before
  aggregation.

## Extending the flag engine

When adding a check:

1. Add the trigger calculation in `utils_food_security.R` or
   `utils_indicator_checks.R`.
2. Add the check definition to `flags_by_check` and `check_meta` (or
   `FSI_EXTRA_CHECKS` for additional checks).
3. Add applicability logic so the check is skipped when its columns are absent.
4. Add catalogue wording, classification and recommended action in
   `utils_check_catalogue.R` and `app/data/report_definitions.csv`.
5. Update `app/data/report_definitions.csv` if the check appears in reports.
6. Add unit tests and, if needed, update the Overview/Enumerator aggregation.
7. Update this page and the user guide if the check is user-visible.
8. Validate against any available Assessment-team workbook (see
   [Flag Validation](VALIDATION.md)).

## Validation and tests

Relevant tests include:

- `tests/testthat/test-fcs.R`
- `tests/testthat/test-indicator-checks.R`
- `tests/testthat/test-fewsnet.R`
- `tests/testthat/test-overview.R`
- `tests/testthat/test-enumerator-performance.R`
- `tests/testthat/test-disqualified.R`
- `tests/testthat/test-issue-166-calculations.R`
- `tests/testthat/test-fsom-flags.R`

Run the full suite with:

```bash
Rscript tests/testthat.R
```
