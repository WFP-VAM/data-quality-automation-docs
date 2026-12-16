---
title: "Data Collection Progress"
---

The **Data Collection Progress** page monitors fieldwork progress and coverage.

## Collection summary

The **Collection summary** card shows:

- **# Interviews** for the current filter selection.
- **Last Survey Date** in DD-Mon-YYYY format.
- **National progress** compared with an optional national collection target.

### National collection target

Enter a positive integer in the **Collection target** field in the Collection
summary card.

- The target is national/unfiltered: it compares the full loaded survey against
  the target, while the rest of the page respects the sidebar filters.
- Leave the field empty to hide national completion.
- Invalid or non-positive values show N/A and are rejected by validation.
- Completion above 100% is preserved.
- The progress bar uses red → orange → yellow → green bands as completion
  improves.
- The target resets when a different survey is loaded.

## Interviews Per Day

The full-width **Interviews Per Day** chart shows the daily interview trend for
the current filter selection.

- Dates are shown as DD-MM-YY.
- Hover a date to see the interview count.
- The chart supports full-screen mode.

## Data Collection by Admin Area

The map shows interview counts by WFP Admin 2 area for the current selection.

- The map resolves interviews using the WFP admin resolver (P-code, then
  parent-aware name, then GPS).
- Hover an area to see only the absolute number of interviews.
- There is no visible legend; the boundary/mapping summary is written to the R
  console log.
- The map fills the card and supports full-screen mode (zooming in one level on
  open and restoring the previous zoom on close).
- Map element IDs include a revision counter so a filtered map is not reused
  after filters are reset.

::: {.callout-note}
The detailed Collection counts tables (Admin 1, Admin 2, team and enumerator)
and a team donut were removed from the current layout to keep the page compact.
The underlying counting helpers remain in the code and are covered by tests.
:::

## Filters

All sidebar filters apply to the collection summary counts, daily chart and map.
National progress uses the full loaded survey against the national target. See
[Filters and Troubleshooting](filters-and-troubleshooting.md).
