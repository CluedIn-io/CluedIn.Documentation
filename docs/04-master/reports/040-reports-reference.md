---
layout: cluedin
title: Reports reference
parent: Reports
grand_parent: Master
nav_order: 40
permalink: /master/reports/reports-reference
content_type: reference
---

The parameters, columns, statuses and export formats of the [Reports](/master/reports) module.

## Report templates

| Report | One row per | Golden records it covers | Parameters |
|---|---|---|---|
| Merge report | Record of each golden record | Made of two or more records | Rule, Business domain, Minimum sources |
| Before and after report | Property of each golden record | All, or only those made of several records | Rule, Business domain, Vocabulary keys, Only show values that differ, Only golden records made of several records |
| What records are merging | Golden record | Made of at least the minimum number of records | Rule, Business domain, Minimum records, Minimum sources |

A rule selects golden records with its conditions only. Its actions are not run.

## Merge reasons

The **How it merged** value of each record in the merge report.

| Value | Meaning |
|---|---|
| **First record** | The earliest record of the golden record. The other records merged into it. |
| **Shared identifier** | Merged automatically because it shares one or more identifiers with an earlier record. The shared identifiers are listed. |
| **Manual merge** | Merged by a user's manual merge. |
| **Deduplication project merge** | Merged from a [deduplication project](/master/deduplication). |
| **Deduplication merge** | Merged by deduplication. |
| **Fuzzy match merge** | Merged by fuzzy matching. |
| **Other** | Joined without a shared identifier or a recorded merge, for example through processing. |

Records are ordered by the date they joined the golden record.

## Before and after statuses

| Status | The golden record value… |
|---|---|
| **Unchanged** | equals every original value. |
| **Resolved** | equals some, but not all, of the original values: the sources disagreed and one value was kept. |
| **Changed** | differs from every original value. |
| **Added** | exists, but no source provided a value. |
| **Removed** | is empty, but a source provided a value. |

Values are compared exactly, including case.

## Export columns

**Merge report** (sheet **Merges**): Golden record, Golden record ID, Business domain, Source, Record, Joined at, How it merged, Explanation, Shared identifiers, Merged with.

**Before and after report** (sheet **Before and after**): Golden record, Golden record ID, Business domain, Property, Original values (as `source: value`, separated by `;`), Golden record value, Status.

**What records are merging** (sheet **Merging records**): Golden record, Golden record ID, Business domain, Records, Sources, Source names.

**Custom report**: Golden record ID, then the fields you selected, in their order. A report with a bar or donut chart also has a **Groups** sheet with each value of its **Break down by** field and its number of golden records.

Every Excel workbook also has a **Parameters** sheet with the parameters the report was run with.

## Export formats

| Format | Contents |
|---|---|
| Excel workbook (.xlsx) | Every sheet of the report. |
| CSV (.csv) | The first sheet only: the report data. |
| PDF (print) | What is on screen, through the browser's print dialog. |

Excel and CSV files are named after the report title and the date, for example `before-and-after-report-2026-12-11.csv`.

## Export limits

| Report | Most golden records in one export |
|---|---|
| Merge report | 1,000 |
| Before and after report | 1,000 |
| What records are merging | 10,000 |
| Custom report | 10,000 |

When a report has more results than this, the export holds the first ones and a message says how many of the total it holds. A custom report shows up to 500 golden records on screen.

## Custom report visualizations

| Visualization | Shows above the table | Needs **Break down by** |
|---|---|---|
| Table | Nothing: the table only. | No |
| Bar chart | The number of golden records per value of the breakdown field, up to the 15 most common values. | Yes |
| Donut chart | How the values of the breakdown field split the golden records: the 7 most common values, and the rest as **Other**. | Yes |
| Single number | How many golden records match the report. | No |

**Break down by** can be any field of the report except **Name** and **Modified**. When a report has more than 500 golden records, its chart counts the first 500 on screen, and the export counts them all, up to the export limit.

## Where custom reports are stored

On the CluedIn server, for the whole organization. Everyone with the **Data Catalog** claim at the Informed level or higher sees every saved custom report; saving or deleting one takes the Consultant level or higher. A report's definition (business domain, search text, conditions, fields and chart) is saved, not its results: a report reads the golden records again every time it opens.
