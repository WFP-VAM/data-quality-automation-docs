---
title: "Filters and Troubleshooting"
---

## Global filter sidebar

The sidebar is shared by the dashboard pages and filters the loaded survey.

### Survey

Shows the currently loaded country and survey. Change or load another survey on
the **Get Data** tab.

### Flags by type

This selector appears only on:

- **Food Security Indicators**
- **Enumerator Performance**
- **Data Analysis**

Options:

- **All**
- **Impossible**
- **Unlikely**
- **Disqualified**

It filters flag counts, checks and charts. Interview counts remain overall on
the Enumerator Performance page.

### Date range

Use **Date From** and **Date To** to restrict the selection by interview date.
Leave either side empty to keep the range open.

### Administrative areas

- **Admin 1** — WFP Admin 1 area.
- **Admin 2** — WFP Admin 2 area, cascading from Admin 1.

Admin area choices use readable WFP names where available instead of numeric
survey codes.

### Team and enumerator

- **Enumerator Team** — team / supervisor (`EnuSupervisorName`).
- **Enumerator** — enumerator, cascading from the selected team.

The enumerator filter is disabled until a specific team is selected.

### Cascading and reset behaviour

- Child filters (Admin 2, Enumerator) are ignored while their parent (Admin 1,
  Enumerator Team) is **All**. This prevents a stale disabled selection from
  continuing to filter the data or maps.
- Filters reset to **All** and the full date range when:
  - the survey changes,
  - the user moves between dashboard tabs,
  - the user clicks **Reset filters**.

## Common states and messages

### “No data loaded”

Load a survey from the **Get Data** tab first. Most analysis pages show a
warning until data is available.

### Download failed

A dialog shows a message and expandable **Technical details** with a **Retry**
action. The previous dataset is preserved. Transient page failures are retried
automatically.

### Expired or invalid API key

The connection status indicates an invalid key. Generate a new DataBridges API
key and click **Connect** again.

### Country-specific FCS threshold not configured

The Get Data tab shows an **FCS threshold** selector defaulting to Standard
(21/35). Select the appropriate threshold for the country context.

### Empty chart or map

- Check the active filters and **Flags by type** selection.
- For the **Number of flags per day** chart, check that the survey has a valid
  date column and records in the selected date range.
- For maps, check that the survey has Admin 1/Admin 2 names, P-codes or GPS
  coordinates. Unmatched interviews and mapping diagnostics are written to the R
  console log.
- For indicator charts, the survey may be missing the optional indicator
  columns; the affected view shows an availability message.

### Visualizations not rendering or variables mislabelled

Open **Explore dataset and questionnaire** on the **Get Data** tab and review
the questionnaire metadata. If the mapping is incorrect, open
[DataBridges](https://databridges.vam.wfp.org/) and fix the mapping to Survey
Designer standards or review permissions.

### Data looks stale

Use **Refresh data** on the **Get Data** tab to bypass the shared cache and
download the survey again.

## Data privacy and handling

- The DataBridges API key is held in memory only and is never written to disk.
- Survey responses and enumerator/supervisor identifiers are sensitive data.
- Do not share downloaded datasets or reports outside approved WFP channels.
- Follow WFP data retention and security guidance for the shared cache.
