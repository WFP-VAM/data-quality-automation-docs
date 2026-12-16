---
title: "Flag Validation Walkthrough"
---

This walkthrough shows how to compare the dashboard's flag engine with an
Assessment-team manual workbook in R.

::: {.callout-important}
Use only approved survey data on a secure machine. Do not commit the workbook,
survey export or generated comparison outputs to public repositories.
:::

## 1. Prepare the comparison inputs

From the application repository root, you need:

- a local survey export (for example `app/data/surveys/3094_COG.rds`);
- the manual interview sheet exported as CSV (for example
  `docs/261214_Manual check_Congo CFSVA 2023 flags - Interviews.csv`).

The manual sheet used for the Congo CFSVA check has:

- two header rows: a group row and a column-name row;
- one row per interview;
- 34 answer/derived columns followed by four groups of check columns (current
  rules, fixes, current + threshold, fixes + threshold).

Read it with `skip = 1` so the second row becomes the header:

```r
manual <- read.csv(
  "docs/261214_Manual check_Congo CFSVA 2023 flags - Interviews.csv",
  skip = 1,
  check.names = FALSE,
  stringsAsFactors = FALSE,
  fileEncoding = "UTF-8-BOM"
)
```

## 2. Load the survey and the app helpers

The test helper sources the pure app helpers without starting Shiny:

```r
library(dplyr)
source("tests/testthat/helper-app.R")

survey <- readRDS("app/data/surveys/3094_COG.rds")
```

## 3. Compare raw answers first

The first 27 columns of the manual sheet after `No.` are the raw answer
columns used by the engine:

```r
answer_cols <- names(manual)[2:28]

compare_column <- function(m, s) {
  m <- suppressWarnings(as.numeric(m))
  s <- suppressWarnings(as.numeric(unlist(s)))
  both_na <- is.na(m) & is.na(s)
  bad <- !both_na & (
    is.na(m) != is.na(s) |
      (!is.na(m) & !is.na(s) & m != s)
  )
  sum(bad)
}

vapply(answer_cols, function(col) {
  compare_column(manual[[col]], survey[[col]])
}, integer(1))
```

All answer columns should show 0 mismatches. If they do not, the comparison is
not using the same interviews or row order.

## 4. Run the current flag engine

```r
flags <- suppressMessages(
  compute_food_security_flags(survey, include_interview_flags = TRUE)
)
```

`flags$interview_flags` contains one logical column per check; `NA` means the
check did not apply to that interview. Use `%in% TRUE` when counting flags.

```r
sum(flags$interview_flags$rcsi_no_children %in% TRUE)
```

`flags$checks` lists each check's id, indicator, severity, interview count and
flag count. `flags$rows$category` contains each interview's most serious type
(`Disqualified Interview`, `Impossible`, `Unlikely`, `No flags`).

## 5. Compare per-check flags

The manual sheet contains four groups of check columns. Use the **fixes** and
**fixes + threshold** groups, not the stale **current rules** group.

For the Congo workbook, the **fixes + threshold** group starts at column 106
(`rCSI adult meals, no child`) and ends at column 126 (`Under 15 minutes`).
Column names repeat across groups in the CSV, so select by position or by group
block:

| Manual column (position) | Engine check id |
|---|---|
| 106 — rCSI adult meals, no child | `rcsi_no_children` |
| 107 — Food and non-food exp = 0 | `expenditure_zero` |
| 108 — HHS >= 5, FCS not poor | `hhs_severe` |
| 109 — Child strategy, no child | `lcs_children` |
| 110 — One exp group = 0 | compare with `expenditure_nonfood_zero` (same 218 interviews in Congo) |
| 111 — Exp z > 3 | `expenditure_high` |
| 112 — Exp z < -3 | `expenditure_low` |
| 113 — FCS groups identical | `fcs_identical` |
| 114 — FCS < 14 | `fcs_extremely_low` |
| 115 — FCS >= 100 | `fcs_very_high` |
| 116 — FCSStap < 4 | `fcs_low_cereal` |
| 117 — FCSFat < 4 | `fcs_low_fat` |
| 118 — FCSSugar < 4 | `fcs_low_sugar` |
| 119 — LCS N/A >= 5 | `lcs_fs_na` |
| 120 — LCS-EN N/A >= 5 | `lcs_en_na` |
| 121 — rCSI >= 42 | `rcsi_very_high` |
| 122 — rCSI <= 3, FCS poor/borderline | `rcsi_low_coping` |
| 123 — rCSI >= 19, FCS acceptable | `rcsi_high_coping` |
| 124 — FEWS NET cell 3/4/8/9 | `fews_unlikely` |
| 125 — Night interview | `disqualified_overnight` |
| 126 — Under 15 minutes | `disqualified_duration` |

Example: compare the `rcsi_no_children` field:

```r
manual_rcsi_no_children <- as.integer(manual[[106]])
manual_rcsi_no_children[is.na(manual_rcsi_no_children)] <- 0L

engine_rcsi_no_children <- as.integer(
  flags$interview_flags$rcsi_no_children %in% TRUE
)

table(
  manual = manual_rcsi_no_children,
  engine = engine_rcsi_no_children
)
```

## 6. Compare interview categories

If the workbook has an “Interviews by most serious type” section (Table 2
style), count interviews once using `flags$rows$category`:

```r
table(flags$rows$category)
```

Do **not** compare those values directly with the sum of triggered flags. The
Summary/Overview KPI cards in the dashboard use interviews by most serious type;
the indicator charts use triggered flags.

## 7. Explain every difference

When counts differ, identify whether the difference is:

- a different check set or severity classification;
- missing-value handling (for example complete-case FCS or skip-aware
  expenditure zeroes);
- expenditure raw vs monthly units;
- flags vs interviews aggregation;
- per-enumerator threshold grouping.

Document the reason and record any open question for the Assessment team. See
[Flag Validation](../development/VALIDATION.md) for the full checklist and
common discrepancy categories.
