---
layout: cluedin
title: About reports
parent: Reports
grand_parent: Master
nav_order: 10
permalink: /master/reports/about-reports
content_type: concept
---

The **Reports** module answers questions about your golden records that you would otherwise piece together one record at a time: how a golden record was assembled from its sources, what mastering changed in the values, and which golden records bring together the most sources.

To open it, select **Reports** in the main navigation. You can also find it in the **Management** pillar.

![The Reports page, showing three report templates (Merge report, Before and after report, What records are merging) and an empty Custom reports list with a New custom report button]({{ "/assets/images/master/reports/reports-home.png" | relative_url }})

## Report templates

A report template is a ready-made report. You choose a business domain, and read or export the result. There are three.

**Merge report.** This report explains how each golden record was built. It lists every record that makes up the golden record in the order it joined, along with the source it came from and the reason it merged. A record merges for one of these reasons:

- It shares an [identifier](/model/identifiers) with an earlier record, so it merged automatically.
- It was merged by a manual merge, a deduplication project, or a fuzzy match.

The first record of each golden record is the one the others merged into. Use this report to answer "why are these records one customer?" for an auditor or a business user. It only lists golden records made of two or more records.

![A merge report for the golden record Lucas Silva: three records from HubSpot Marketing, SAP ERP and Salesforce CRM, with the SAP and Salesforce records marked Shared identifier because they share an email address with the HubSpot record]({{ "/assets/images/master/reports/merge-report-timeline.png" | relative_url }})

**Before and after report.** This report puts the original values from each source next to the golden record value today, property by property. Each row has a status that tells you whether mastering changed it:

- **Unchanged:** every source already agreed.
- **Resolved:** the sources disagreed and one of their values was kept.
- **Changed:** the golden record value differs from every original value, for example after cleaning or a rule.
- **Added:** no source provided this value.
- **Removed:** the golden record no longer has a value the sources provided.

Use this report to show the effect of mastering on your data.

**What records are merging.** This report lists the golden records made of the most records from the most sources. Use it to find good examples of your data coming together, or to spot golden records that merged more than you expected.

## Choosing the golden records

The merge, before and after, and what records are merging reports only need a business domain. They show as soon as you open them, for every business domain until you choose one.

If you want to, you can narrow them down further with a [rule](/govern/rules), under **More filters**. The report covers the golden records that match the rule's conditions, selected the same way the rule selects them when it runs. The rule's actions are not run, and nothing is changed.

## Custom reports

A custom report is a report you build yourself, in a step-by-step wizard that shows a live preview of the result as you go. You decide:

- what the report is about: one business domain, or all golden records;
- which golden records it includes, by search text and filter conditions;
- which fields it shows as columns, and in what order, from golden record fields and vocabulary keys;
- how it looks: a table, a bar chart, a donut chart, or a single number, with the field a chart breaks the golden records down by.

You can also describe the report you want, for example *customers without a phone number, by country*, and let AI build it. The AI picks the business domain, filters, fields and chart from the data in your organization, and opens the result in the wizard for you to check and save. Nothing is saved until you save it.

Custom reports are saved in CluedIn for the whole organization. Everyone who can open **Reports** sees them, and they are the same in every browser.

## Exporting

Every report has an **Export** action:

- **Excel workbook (.xlsx):** the report data, any chart groups, and a **Parameters** sheet recording how the report was run.
- **CSV (.csv):** the report data only.
- **PDF (print):** opens your browser's print dialog, where you can save the report as a PDF.

An export holds every result of the report up to a limit, not just the page on screen. See [Export limits](/master/reports/reports-reference#export-limits).

## Who can use reports


Reports read golden records and the records they are made of, so they require the **Data Catalog** claim at the Informed access level or higher (see [Claims](/administer/users-and-roles/claims)). Users without it don't see **Reports** in the navigation.
