---
title: "Flag Validation"
---

Flag validation compares the dashboard's calculations with an independent
Assessment-team workbook or manual check. It is used to confirm that check
definitions, missing-value handling, severity classifications and thresholds
match the agreed methodology.

## Validation materials

The application repository's `docs/` folder contains working validation
materials, for example:

- `261214_Data quality dashboard_Congo flag check_v2.md` — technical note
  describing findings and proposed fixes;
- `261214_Manual check_Congo CFSVA 2023 flags - Interviews.csv` — per-interview
  manual calculations;
- `261214_Manual check_Congo CFSVA 2023 flags - Flags by check.csv` — counts by
  check and interview categories;
- `261214_Manual check_Congo CFSVA 2023 flags - Notes.csv` — notes on the
  workbook.

Related notebooks:

- `notebooks/dq_validate_food_security_flags.qmd`
- `notebooks/dq_validate_congo_cfsva_2023.qmd`
- `notebooks/05_food_security_indicator_calculations.qmd`
- `notebooks/04_fewsnet_matrix_example.qmd`

## Recommended comparison steps

1. **Confirm the same interviews.**
   - Compare row counts and row order.
   - Compare raw answer columns (FCS groups, rCSI components, HHS yes/no and
     frequency questions, household-size columns).
   - Compare missingness patterns.
2. **Compare derived indicators.**
   - FCS, rCSI, HHS and household size.
   - Expenditure (watch for raw vs monthly units).
   - Interview duration (watch for timestamp parsing/rounding).
3. **Compare per-check flags.**
   - Use the workbook's "fixes" and "fixes + threshold" columns, not stale
     "current rules" columns.
   - Compare counts and sets of interviews per check, not only totals.
4. **Compare interview categories.**
   - Table 2-style counts are interviews by most serious type (each interview
     counted once), not triggered flags.
5. **Reconcile differences.**
   - Classify each difference as: check-set difference, severity
     classification, missing-value handling, unit/period conversion, aggregation
     (flags vs interviews), or threshold grouping.
   - Document the explanation and ask the Assessment team to confirm ambiguous
     rules.

## Common discrepancy categories

| Category | What to check |
|---|---|
| **Flags vs interviews** | Overview KPI categories count interviews by most serious type; indicator charts count triggered flag instances |
| **Check set / severity** | Workbook may use a different check or severity than the approved source checklist (e.g. one expenditure group vs zero non-food expenditure) |
| **Missing values** | Strict complete-case FCS vs missing-as-zero, skip-aware expenditure zeroes, all-missing component blocks |
| **Expenditure units** | Raw 7-day/6-month amounts vs converted monthly totals |
| **Trend thresholds** | Per-enumerator grouping identifier, denominator and threshold application; check both dashboard and report use the same thresholded flags |
| **Timestamp parsing** | Fractional seconds or timezone handling affecting interview duration |

## Validation example

See [Flag Validation Walkthrough](../examples/flag-validation.md) for a worked
comparison workflow using R against the manual interview sheet.

## When to update validation materials

- After changing a flag calculation, missing-value rule or threshold.
- After adding/removing a check.
- Before a release that affects data quality results.
- When the Assessment team updates its reference workbook.

Keep the validation workbook's original file intact; document comparison
results in a separate note or notebook and record open questions for the
Assessment team.
