---
layout: cluedin
title: Build a report dashboard
parent: Publish & consume
nav_order: 70
permalink: /publish/report-dashboards
content_type: how-to
---

A dashboard puts the charts of several custom reports on one page, so you can follow a subject — such as a store network, or open supplier issues — at a glance instead of opening each report. Build one when you look at the same few custom reports together. To change what a single report selects or how it is charted, edit the report itself; a dashboard only arranges reports.

## Prerequisites

- The **Consultant** role or higher on **Management** > **Reports** to create, edit or delete a dashboard. **Informed** is enough to view one.
- At least one saved custom report. A dashboard shows custom reports only, not the built-in report templates. For the charts a report can draw, see [Custom report visualizations]({{ "/publish/custom-report-visualizations" | relative_url }}).

## Inputs

| Field | Required | Default | Accepts | Example |
|---|---|---|---|---|
| **Name** | Required | — | Up to 200 characters. | `Store network overview` |
| **Description** | Optional | — | Text, shown under the dashboard's name. | `Where our stores are and how they split by region and format.` |
| Reports | Optional | None | Up to 24 saved custom reports. The same report can be added more than once. You can save a dashboard with no reports and add them later. | `Total stores`, `Stores by region` |
| Width of each report | Required | **Full** for a heatmap, location map or table; **Half** for the rest | **Half** (one of two columns) or **Full** (the whole row). | **Full** |

## Create a dashboard

1. Go to **Management** > **Reports**. Dashboards are listed in the **Dashboards** section at the top.
1. Select **New dashboard**.
1. Enter a **Name**, and optionally a **Description**.
1. Under **Custom reports**, select **+** next to each report to add it. Reports are added to the end of **On this dashboard**, which is the order they appear in.
1. For each report under **On this dashboard**:
    - Choose **Half** or **Full** to set its width.
    - Use the up and down arrows to move it.
    - Use **×** to remove it from the dashboard. This does not delete the report.
1. Check the **Preview** below the form, which runs each report and shows the dashboard as it will look.
1. Select **Save dashboard**.

![Editing a dashboard: its name and description, saved custom reports to add on the left, four reports on the dashboard on the right with Half and Full width options, and the preview below]({{ "/assets/images/consume/reports/report-dashboard-editor.png" | relative_url }})

## Edit or delete a dashboard

Open the dashboard from the **Dashboards** section of the Reports page, then:

- Select **Edit** to change its name, description, reports, their order or their widths, and then **Save dashboard**. **Cancel** discards the changes.
- Select **Delete**, then **Confirm**, to delete it.

## Verify the result

After you save, the dashboard opens and a **Dashboard saved** message appears. Each report is a tile with its name and the number of golden records it matches; select the name to open the report. Tiles are laid out left to right in two columns, and a **Full** tile takes a row of its own. On a narrow window, every tile takes the full width.

The dashboard is listed in the **Dashboards** section of the Reports page, with its description (or, without one, its number of reports) and when it was last updated.

![A saved dashboard with four tiles: a single number and a bar chart side by side, then a location map and a heatmap each across the full width]({{ "/assets/images/consume/reports/report-dashboard.png" | relative_url }})

## How a dashboard shows its reports

- A tile shows the report's chart, not its table of golden records. A report whose visualization is **Table** shows its table.
- Every report runs again each time the dashboard opens, so the tiles show current data. Like the report itself, a tile counts at most the first 500 golden records the report selects, and says so under the chart when the report holds more.
- A tile always shows the report as it is now. Editing a report changes it on every dashboard that shows it.

## What this changes

A dashboard is saved for your whole organization, and everyone who can view reports sees it. Creating, editing or deleting a dashboard changes no golden records and no custom reports, and sends no data anywhere. Deleting a dashboard cannot be undone, but the reports it showed are kept.

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| A tile reads **This report has been deleted. Edit the dashboard to remove it.** | A report on the dashboard was deleted after the dashboard was saved. | Select **Edit**, remove the report with **×**, and save. |
| **Save dashboard** is not available | The dashboard has no name. | Enter a name. |
| The **Custom reports** list says there are no saved custom reports yet | No custom reports are saved. | Create and save a custom report first. |
| A tile shows an error instead of a chart | That report could not run, for example because a vocabulary key it uses was removed. | Open the report from the tile's name and fix it there. |
