---
title: "Data Quality Overview"
---

The **Data Quality Overview** page summarises the data quality findings for the
current filter selection and maps them by WFP Admin 2 area.

## KPI cards

The top strip has four cards:

| Card | Meaning |
|---|---|
| **Disqualified interviews** | Interviews assigned to the Disqualified Interview category |
| **Impossible combinations** | Interviews whose most serious issue type is Impossible |
| **Unlikely combinations** | Interviews whose most serious issue type is Unlikely |
| **Data Reliability Score** | Placeholder showing **N/A** until the WFP Survey Toolbox integration is available |

The three issue-type cards count **interviews once**, under their **most serious
flag type**:

```text
Disqualified Interview  >  Impossible  >  Unlikely
```

An interview that triggers several checks is counted only in its most serious
category. The cards use the same most-serious-type categories as the flag
engine's interview totals.

::: {.callout-note}
A **flag** is a triggered check instance. One interview can trigger several
flags. The Overview KPI cards count interviews by most serious type, not
triggered flags.
:::

Each metric header has a help icon with the approved definition tooltip.

## Admin 2 map

The main card is titled **Data Reliability Score** and displays a Leaflet
choropleth by Admin 2 area.

- The choropleth currently uses the **current number-of-flags value** as a
  placeholder until the Data Reliability Score is implemented.
- Palette: green (low flags / higher reliability) through yellow/orange to red
  (high flags / lower reliability).
- The map resolves interviews using the WFP admin resolver (Admin 2 P-code,
  then parent-aware Admin 2 name, then GPS).
- Hover an area to see:
  - Data Reliability Score: N/A
  - Disqualified interviews
  - Impossible combinations
  - Unlikely combinations
- There is no visible legend or mapping note; the mapped/unmatched summary is
  written to the R console log.
- The card supports full-screen mode. Opening full screen zooms in one level;
  closing restores the previous zoom.
- The map is sized to remain visible without scrolling.

## FEWSNET matrix

The 45-cell FEWSNET matrix (interviews by Household Hunger Scale and FCS/rCSI
cell) is implemented in the data layer and tested, but the matrix panel is
currently hidden in the Overview layout. The matrix outlines unlikely cells
(3, 4, 8, 9) and impossible cells (5, 10) and excludes interviews without
complete scores.

## Filters and refresh behaviour

- All sidebar filters apply to the Overview totals and map.
- Filters reset to **All** and the full date range when the survey changes, when
  moving between dashboard tabs, or when clicking **Reset filters**.
- Child filters (Admin 2, Enumerator) are ignored while their parent (Admin 1,
  Enumerator Team) is **All**.
- Map element IDs include a revision counter so a filtered map is not reused
  after filters are reset.

## Related pages

- [Food Security Indicators](food-security-indicators.md) — inspect flags by
  indicator.
- [Enumerator Performance](enumerator-performance.md) — identify teams and
  enumerators with flags.
- [Filters and Troubleshooting](filters-and-troubleshooting.md) — filter
  behaviour and common map/data states.
