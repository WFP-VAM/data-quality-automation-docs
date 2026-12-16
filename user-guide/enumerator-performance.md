---
title: "Enumerator Performance"
---

The **Enumerator Performance** page helps identify teams and enumerators with
data quality issues and provides the report shared with team leads during
fieldwork.

## KPI strip

The summary card shows:

- **Teams** — number of enumerator teams/team leads
- **Enumerators** — number of enumerators
- **Interviews** — interviews in the current selection
- **Number of flags** — triggered check instances for the current selection

## Field Feedback report

The **Field Feedback** card downloads the Enumerator Performance Report (CSV)
for the selected team.

1. Choose the team in **Enumerator report team**.
2. Click **Download Enumerator Performance Report**.
3. Share the report directly with the Enumerator Team Lead during data
   collection.

The report uses the approved five columns:

1. Team Number
2. Enumerator Number
3. Dashboard label
4. Message for team leader
5. Action

Only triggered checks are listed. Trend checks appear only when the enumerator
reaches the configured threshold. Data Reliability Score rows are excluded.

If `EnuSupervisorName` is absent in the survey, the selector offers a single
**All** scope covering every enumerator.

## Number of flags per day

The daily chart shows flags over time for the current selection:

- Series order and colours:
  1. **Disqualified Interviews**
  2. **Impossible combinations**
  3. **Unlikely combinations**
- Dates are shown as DD-MM-YY and hovering shows a unified tooltip.
- The chart respects the shared **Flags by type** filter:
  - **All** shows all three series.
  - **Impossible**, **Unlikely** or **Disqualified** narrows the chart to the
    relevant series.
- The chart supports full-screen mode.

## Team performance table

The **Team performance** table lists teams/enumerators with:

| Column | Meaning |
|---|---|
| Team | Team / supervisor |
| Enumerator | Enumerator |
| Interviews | Interviews in the current selection |
| Disqualified interviews | Interviews with a Disqualified Interview flag |
| Number of flags | Triggered check instances for the current selection |
| Data Reliability Score | **N/A** until the WFP Survey Toolbox integration is available |

The explanation lives in the help icon on the card header:

- Flags are check instances; an interview can trigger several.
- Flag counts and checks follow the selected **Flags by type**; interviews
  remain overall.
- The Data Reliability Score is N/A for now.
- Disqualified interviews have at least one Disqualified Interview-severity
  check.
- The Field Feedback report is available in the card above.

The table is compact, has horizontal scroll for wide screens, and has no search
field.

## Filters

All global sidebar filters apply. The **Flags by type** filter affects flag
counts, checks and charts, while interview counts remain overall. The team and
enumerator filters cascade: enumerator choices depend on the selected team, and
the enumerator filter is ignored while the team is **All**.

See [Filters and Troubleshooting](filters-and-troubleshooting.md).
