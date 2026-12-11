---
layout: cluedin
title: Build a custom report
parent: Reports
grand_parent: Master
nav_order: 30
permalink: /master/reports/build-a-custom-report
content_type: how-to
---

Build a report with your own choice of golden records and columns, save it, and run it whenever you need it. Do this when none of the [report templates](/master/reports/run-a-report-template) shows what you need, for example a list of customers with their email and country, grouped by country.

## Prerequisites

- The **Data Catalog** claim at the Informed access level or higher. See [Claims](/administer/users-and-roles/claims).
- To show a vocabulary key as a column, the key must exist. See [Vocabularies](/model/vocabularies).

## Inputs

| Field | Required | Default | What it accepts | Example |
|---|---|---|---|---|
| **Name** | Required to save | None | Any text. It becomes the report's title and the name of its export file. | `Customers by country` |
| **Description** | Optional | None | Any text, shown under the title. | `Customer golden records and their country` |
| **Business domain** | Optional | Any | One business domain. | `/Customer` |
| **Search text** | Optional | None | Text the golden records must contain, as in search. | `example.com` |
| **Conditions** | Optional | None | [Filter](/master/filters) rules and groups on properties and vocabulary keys. | Vocabulary key `customer.country` Is not null |
| **Golden record fields** | At least one column | Name, Business domain, Modified, Sources | Built-in columns. | Name |
| **Vocabulary keys** | At least one column | None | Vocabulary keys to show as columns. | `customer.email` |
| **Group by** | Optional | No grouping | One of the selected columns. | `customer.country` |

A golden record must match every one of **Business domain**, **Search text** and **Conditions** to be included.

## Build and run a custom report

1. In the main navigation, select **Reports**.

1. Under **Custom reports**, select **New custom report**.

1. In **Report definition**, enter a **Name**, and optionally a **Description**.

1. Choose the golden records the report covers: set a **Business domain**, enter **Search text**, or select **Add first rule** under **Conditions** to add filter conditions. See [Filters](/master/filters) for how conditions combine.

1. In **Columns**, choose what the report shows for each golden record:

    - Select or clear the **Golden record fields**.
    - Select **Choose vocabulary keys**, select the keys you need, and then select **Apply**.

1. Optionally, in **Group by**, select a column. The report then counts the golden records per value of that column.

    ![The custom report builder for a report named Customers by source: the Report definition with Name, Description, Business domain and Search text, an empty Conditions builder, and the Columns section with all four golden record fields selected]({{ "/assets/images/master/reports/custom-report-builder.png" | relative_url }})

1. Select **Run report**.

    ![The results of a custom report: totals of 32 golden records, 32 shown and 4 columns, and a table with Name, Business domain, Sources and Modified]({{ "/assets/images/master/reports/custom-report-results.png" | relative_url }})

1. Select **Save** to keep the report. It appears under **Custom reports** on the **Reports** page.

To run a saved report again, open it from **Custom reports** and select **Run report**. To change it, edit the fields, run it, and select **Save**.

## Export a custom report

1. Run the report.

1. Select **Export**, and then select **Excel workbook (.xlsx)**, **CSV (.csv)** or **PDF (print)**.

The Excel workbook has three sheets: the report data, a **Groups** sheet with the count of golden records per value (only when **Group by** is set), and a **Parameters** sheet. The CSV file holds the report data only.

## Delete a custom report

1. Open the report from **Custom reports**.

1. Select **Delete**, and then confirm.

## Verify the result

- After **Run report**, the totals show how many golden records match and how many are shown. The screen shows up to the first 500; the export holds up to 10,000.
- After **Save**, a **Report saved** message appears, and the report is listed under **Custom reports** with its number of columns and conditions and when it was last updated.

## What this changes

Saving a custom report stores its definition in **this browser**, for your user and organization only. Other users don't see it, and it isn't available in another browser or after you clear your browser's site data. Running or exporting the report only reads golden records. Deleting a report can't be undone.

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| **Save** is not available | The report has no name, or a condition is incomplete. | Enter a **Name** and finish or remove the incomplete condition. |
| **Run report** is not available | No column is selected, or a condition is incomplete. | Select at least one column, and finish or remove the incomplete condition. |
| **No golden records match this report.** | No golden record matches all of the business domain, search text and conditions. | Remove a condition, or clear the search text. |
| A saved report is missing | It was saved in another browser, by another user, or the browser's site data was cleared. | Build the report again. To keep results, export them. |
