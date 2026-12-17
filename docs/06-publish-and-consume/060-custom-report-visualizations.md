---
layout: cluedin
title: Custom report visualizations
parent: Publish & consume
nav_order: 60
permalink: /publish/custom-report-visualizations
content_type: reference
---

A custom report in **Management** > **Reports** shows the golden records it selects in a table, and can chart them above the table. You choose the chart on the **Visualization** step of the custom report wizard. This page lists each visualization, the fields it needs, and what it adds to the report's export.

![The Visualization step of the custom report wizard, with Heatmap selected and its Rows and Columns fields set to store.region and store.format]({{ "/assets/images/consume/reports/custom-report-visualization-step.png" | relative_url }})

## Visualizations

| Visualization | What it shows | Fields it needs | Export adds |
|---|---|---|---|
| **Table** | Only the table of golden records. | None. | — |
| **Bar chart** | How many golden records have each value of a field, as bars. The 15 most common values are drawn. | **Break down by**: a field of the report. | A sheet with the count for every value. |
| **Donut chart** | How the values of a field split the golden records. Rare values are folded into **Other**. | **Break down by**: a field of the report. | A sheet with the count for every value. |
| **Single number** | How many golden records match the report. | None. | — |
| **Heatmap** | How many golden records have each pair of values of two fields, as a grid shaded light to dark by count. | **Rows** and **Columns**: two different fields of the report. | A sheet with the count for every value of **Break down by**, and a **Heatmap** sheet with the count for every pair of values. |
| **Location map** | Where the golden records are, on a world map you can drag to pan and scroll or zoom. | **Latitude** and **Longitude**: two different vocabulary keys of the report. | A **Locations** sheet with each place's latitude, longitude and number of golden records. |

The fields a chart uses must be among the report's columns. Add them on the **Fields** step first; if you later remove a field from the columns, the chart's field is cleared and the **Visualization** step must be completed again. **Name** and **Modified** can't be used to break a chart down, because almost every golden record has its own value.

## Heatmap

Each value of the **Rows** field gets a row, and each value of the **Columns** field gets a column. A cell shows how many golden records have both values; an empty cell means none. The darker the cell, the more golden records it holds, and a legend below the grid gives the range. Pointing at a cell shows its two values and its count.

The grid shows the 15 most common values of the rows and the 10 most common of the columns. Every other value is counted in an **Other** row or column, so no golden record is left out of the counts. A golden record with no value for a field is counted under **(no value)**.

![A heatmap of golden records by store.region and store.format: three regions as rows, four store formats as columns, each cell shaded by its count]({{ "/assets/images/consume/reports/custom-report-heatmap.png" | relative_url }})

## Location map

Each golden record is placed by the values of its **Latitude** and **Longitude** fields. When you choose **Location map**, CluedIn picks fields whose names end in `latitude` or `longitude` (or `lat`, `lng`, `lon`) for you; change them if they are wrong.

- A latitude must be a number from -90 to 90, and a longitude a number from -180 to 180, such as `55.6761` and `12.5683`. A decimal comma (`12,5683`) is also read. A golden record without a valid latitude and longitude is not drawn, and the caption above the map says how many golden records that is.
- Golden records at the same place share one marker. A marker is larger the more golden records it holds.
- The map opens framed on the golden records. Use **+** and **−** to zoom, and the third button to frame all the golden records again.
- Select a marker, or move to it with Tab and press Enter, to list the first golden records at that place below the map.

The map draws country outlines that ship with CluedIn, so it needs no map service or API key.

![A location map of golden records: blue markers across North America, Europe, Asia and Australia, with one marker selected and its golden record listed below the map]({{ "/assets/images/consume/reports/custom-report-location-map.png" | relative_url }})

## Charts and large reports

A report shows at most its first golden records on screen, and says so above its tiles. Every chart counts the golden records shown; when the report holds more, a note under the chart says so. The export reads every golden record, so its sheets count them all.

## Reports built with AI

**Build a custom report with AI** on the Reports page can choose any of these visualizations, including a heatmap and a location map, and fills in the fields each one needs. It only chooses a location map when your data has vocabulary keys holding a latitude and a longitude. You review the result in the wizard before saving it.

## Reports on a dashboard

To see the charts of several custom reports on one page, put them on a dashboard. See [Build a report dashboard]({{ "/publish/report-dashboards" | relative_url }}).
