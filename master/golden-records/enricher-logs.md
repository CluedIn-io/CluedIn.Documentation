---
title: Enrichment logs
url: https://documentation.cluedin.net/master/golden-records/enricher-logs
content_type: how-to
section: Master > Golden records
---

# Enrichment logs

> how-to: Steps to accomplish one task.

When an enricher fails to add data to a golden record, you can see the errors for that one record from its golden record page, without searching the enricher's own **Logs** tab.

## Prerequisites

- You need permission to view enrichers (the same permission that shows the **Enrich** section). Without it, the **Enrichment logs** option is not shown.
- At least one enricher must apply to the golden record's business domain. If none does, the panel shows **No enrichment has run for this record yet.**

## View the enrichment logs of a golden record

1. Open the golden record.

1. In the upper-right corner, select **More**, and then select **Enrichment logs**.

    ![The More menu on a golden record page, open, with the options Copy link, Trigger external enrichment, Re-process entity, and Enrichment logs](https://documentation.cluedin.net/assets/images/golden-records/enricher-logs-menu-item.png)

    The **Enrichment logs** panel opens.

1. In the enricher list, select the enricher whose errors you want to see. The list contains only the enrichers that apply to the golden record's business domain, whether they are active or not. The first enricher in the list is selected when the panel opens.

1. Optionally, use the date filter next to the enricher list to show only the errors reported in a time range. By default, errors from any date are shown.

1. To see the details of an error, select the arrow at the start of its row. The row expands and shows the full message and the clues (records) that were involved in the error.

    ![The Enrichment logs panel for a golden record, with the Get Icon from Google enricher selected and one error row expanded](https://documentation.cluedin.net/assets/images/golden-records/enricher-logs-panel.png)

## What the panel shows

The table has two columns:

- **Message** – the error message.
- **Reported at** – when the error was reported.

The panel shows only the errors that the selected enricher reported for this golden record. Other log entries of the enricher, such as errors about other records or mapping and processing errors, are not shown here; to see them, open the enricher's own **Logs** tab. For the log types a data set can produce, see [Logs](https://documentation.cluedin.net/ingest/troubleshooting/logs.md).

To open the selected enricher's **Logs** tab in a new browser tab, select **View full logs**. The link is unavailable, with the tooltip **This enricher doesn't have a full logs page.**, when the enricher has no **Logs** tab. It is also unavailable when you don't have permission to open the enricher's page.

## What this changes

Nothing. The panel only displays existing logs; it doesn't delete, retry, or change anything.

## If something goes wrong

- **No enrichment logs found** – the selected enricher reported no errors for this golden record in the selected time range. Select another enricher, or widen the date filter.
- **No enrichment has run for this record yet.** – no enricher applies to the golden record's business domain. To check which business domains an enricher applies to, see the enricher's configuration.

Up: [Golden records](https://documentation.cluedin.net/master/golden-records.md)
