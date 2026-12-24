---
layout: cluedin
title: Run a report template
parent: Reports
grand_parent: Master
nav_order: 20
permalink: /master/reports/run-a-report-template
content_type: how-to
---

Open one of the ready-made reports (the merge report, the before and after report, or what records are merging), choose a business domain, and export the result. To pick your own columns instead, [build a custom report](/master/reports/build-a-custom-report). For what each report answers, see [About reports](/master/reports/about-reports).

## Prerequisites

- The **Data Catalog** claim at the Informed access level or higher. See [Claims](/administer/users-and-roles/claims).
- To narrow the report down with a rule, the rule must already exist. Any rule type works; only its conditions are used. See [Create a rule](/govern/rules/create-rule).

## Inputs

A business domain is all you need to choose. Without one, the report covers every business domain. The other fields are optional and are under **More filters**.

| Field | Report | Default | What it accepts |
|---|---|---|---|
| **Business domain** | All three | All business domains | One business domain, for example `/Customer`. |
| **Rule (optional)** | All three | None | A rule. The report covers the golden records that match the rule's conditions. |
| **Minimum sources** | Merge report, What records are merging | Any source | The number of different sources a golden record must have records from: any, or 2, 3, 4 or 5 or more. |
| **Minimum records** | What records are merging | 2 or more records | The number of records a golden record must be made of: 2, 3, 4, 5 or 10 or more. |
| **Vocabulary keys** | Before and after report | All properties | The vocabulary keys to compare. Leave empty to compare every property. |
| **Only show values that differ** | Before and after report | On | Hides properties whose status is **Unchanged**. |
| **Only golden records made of several records** | Before and after report | Off | Leaves out golden records made of a single record. |

When you use both **Rule** and **Business domain**, a golden record must match both.

## Run a report

1. In the main navigation, select **Reports**.

1. Under **Report templates**, select the report you want, and then select **Open report**.

    The report shows right away, for every business domain.

1. In **Business domain**, choose what the report is about. The report follows your choice.

1. To narrow the report down further, select **More filters**. See [Inputs](#inputs).

1. Read the results:

    - **Merge report.** You see one card per golden record, with its records in the order they joined. Each record shows its source, its record code, when it joined, and why it merged. Select **Load more** to see more golden records.
    - **Before and after report.** You see one row per property of each golden record: the original values, the golden record value, and a status. Point to an original value to see all of them with their sources.
    - **What records are merging.** You see one row per golden record, with how many records and sources it has and the names of those sources.

    Select a golden record's name to open it.

## Export a report

1. Open the report and choose a business domain.

1. In the upper-right corner, select **Export**, and then select a format:

    - **Excel workbook (.xlsx)** downloads the report data and a **Parameters** sheet.
    - **CSV (.csv)** downloads the report data.
    - **PDF (print)** opens your browser's print dialog. Choose **Save as PDF** as the printer.

    ![The Export menu next to All reports, with the options Excel workbook (.xlsx), CSV (.csv) and PDF (print)]({{ "/assets/images/master/reports/report-export-menu.png" | relative_url }})

The export uses the business domain and filters you see on screen. It holds every result up to the [export limit](/master/reports/reports-reference#export-limits), not only the ones loaded on screen. A PDF holds what is loaded on screen.

## Verify the result

- The totals at the top show how many golden records matched. If nothing matches, the report says so. If not all of them are loaded, the report says how many its charts and other figures cover. Select **Load more** to include more.
- An Excel or CSV export downloads a file named after the report and today's date, for example `merge-report-2026-12-11.xlsx`. The file's **Parameters** sheet records the rule, business domain and other parameters it was run with.
- If the results are larger than the export limit, a message tells you the export holds only the first part of the results.

## What this changes

Nothing. Running and exporting a report only reads golden records. Selecting a rule does not run its actions.

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| **The report could not be exported.** | Fetching all of the results for the export failed. | Export again. If it keeps failing, choose a business domain or narrow the report down under **More filters**. |
| **No golden record here is made of several records** | No golden record of the business domain is made of two or more records, or none of them matches the filters. | Choose another business domain, or clear the filters. |
| **Every value of the golden records shown is the same as in the sources** | The before and after report hides values that did not change. | Turn off **Only show values that differ**, or select **Load more**. |
| The report fails to run with a rule | The rule's conditions could not be turned into a search, for example because a condition uses a vocabulary key that is not registered. | Check the rule's conditions in [Manage rules](/govern/rules/manage-rules), or use a rule on golden record fields such as business domain or name. |
| **Reports** is not in the navigation | You don't have the Data Catalog claim. | Ask an administrator for Informed access to Data Catalog. |
