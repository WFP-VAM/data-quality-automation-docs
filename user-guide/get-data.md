---
title: "Get Data"
---

The **Get Data** tab connects the dashboard to DataBridges and loads a survey.
The application also opens with a **Home** landing page that explains the
dashboard and links directly to the other tabs.

## Home landing page

The **Home** tab provides:

- A short explanation of the dashboard and the WFP VAM Data Quality Guidance.
- Key features and a “How the Data Quality Dashboard Works” section.
- Getting Started steps with direct links to **Get Data**, **Data Quality
  Overview**, **Data Collection Progress**, **Food Security Indicators**,
  **Enumerator Performance** and **Data Analysis**.
- A contact link to the VAM Global HQ team (`wfp.vaminfo@wfp.org`).

## Connect to DataBridges

1. Open the **Get Data** tab.
2. Enter your **DataBridges API Key**.
3. Click **Connect**.

### Getting a DataBridges API key

From the help tooltip in the app:

1. Open [DataBridges](https://databridges.vam.wfp.org/).
2. Click your WFP email address in the top-right corner.
3. Select **Profile**.
4. Open the **DataBridges API key** tab.
5. Click **Add new API Key**.
6. Give the key a name and select **Allow Access for PII data** when your
   survey requires it.
7. Save the key somewhere safe.

The API key is kept in memory for the session only. It is not written to
`.Renviron`, disk or logs.

## Select a country and survey

After connecting:

1. Select a **Country**.
2. Select a **Survey**.
3. Review the **FCS threshold** card.

### FCS threshold

The effective FCS threshold is resolved from `app/data/fcs_thresholds.csv`:

- Countries with a configured **Standard (21/35)** or **High (28/42)** entry
  automatically use that threshold.
- Countries without a Standard/High entry show an **FCS threshold** selector
  that defaults to Standard.

The same threshold is applied on the Data Quality Overview, Food Security
Indicators, Enumerator Performance and Data Analysis pages. On the Food Security
Indicators page it is shown as a compact one-liner above the Flags per Indicator
chart.

## Download the survey

Click **Get data**.

The application downloads the survey in API pages, retrieves questionnaire
metadata, maps labels and prepares the dashboard data. Progress is shown while
the download and preparation run.

- **Cache:** a valid cached survey can be loaded without calling the API. The
  status line indicates when data came from the cache and its age.
- **Refresh data:** downloads the survey again and replaces the cache entry.
- **Errors:** if a download fails, the previous dataset is preserved and a
  dialog offers **Retry** with technical details.
- **Authentication:** an expired session token is refreshed automatically where
  possible.

## Dataset summary

After a survey is loaded, the **Dataset** card shows:

- Survey title
- Number of records (interviews)
- Number of columns
- Download duration

## Explore data

Below the dataset summary, the **Explore dataset and questionnaire** control
opens a full-screen data explorer with two independently collapsible panels:

### Explore Dataset

A searchable, paginated preview of the loaded household survey rows and
columns. Select the number of rows per page (5, 10, 25, 50 or 100; default 5).

### Explore Questionnaire (XLSForm)

A searchable table of questionnaire variables, including labels, types, choice
lists and other metadata returned by DataBridges, plus the XLSForm id.

::: {.callout-tip}
If visualizations are not rendering or a variable looks mislabelled, open the
questionnaire mapping in [DataBridges](https://databridges.vam.wfp.org/) and
check it against Survey Designer standards or review your permissions.
:::

## Troubleshooting

| Symptom | What to check |
|---|---|
| **API key looks too short** or validation error | Paste the full DataBridges API key; it must be at least 8 characters |
| **Invalid or expired API key** | Generate a new key in DataBridges and confirm the survey permissions |
| **No countries or surveys listed** | Confirm WFP API Gateway credentials in `.Renviron` and your DataBridges access |
| **Download failed** | Open **Technical details** in the dialog and retry; transient page failures are retried automatically |
| **Survey data looks stale** | Click **Refresh data** to bypass the cache |
| **Questionnaire metadata missing** | Load the survey data and try again; check the XLSForm link in DataBridges |

See also [Filters and Troubleshooting](filters-and-troubleshooting.md).
