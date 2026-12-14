---
layout: cluedin
title: Schedules, delta runs and webhooks
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 20
permalink: /ingest/scheduled-ingest/schedules-and-runs
content_type: how-to
summary: Schedule each ingestion endpoint, run it on demand, follow its run history, and let webhooks start runs between schedules.
tags: ["integration", "ingest"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">How often does CluedIn pull my data, and how do I know a run worked?</p>
  <p class="audience-who">Data engineers and administrators running scheduled ingest.</p>
</div>

The connection page lists its **Ingestion endpoints**, one per object, with the schedule, the delta watermark, the last run and the totals ingested so far.

![Ingestion endpoints of a connection]({{ "/assets/images/integration/ingest/connection-endpoints.png" | relative_url }})

## Schedules

Each endpoint runs on its own schedule:

- **Manual only**: the endpoint runs only when you select **Run now** or a webhook starts it.
- **Every** _n_ minutes, hours or days.
- **Cron**: a 5-field cron expression, for example `0 */6 * * *` for every six hours.

To change it, select **Change schedule** on the endpoint. Use **Enabled** to pause an endpoint without losing its schedule. Only one run of an endpoint happens at a time: a run that's due while the previous one is still going is skipped.

## Run now

Select **Run now** on an endpoint to start a run immediately, whatever its schedule.

## Delta runs and the watermark

Most objects support **delta** runs: after a full first run, CluedIn stores a watermark (the time of the last successful run, or a cursor the source returns) and the next runs ask the source only for what changed since then. The **Delta** column shows the watermark, for example *Changes since 14 Dec 2026, 09:00*. Objects that the source can't filter by change show **Full runs only**, and every run reads all their records.

The watermark only moves forward when a run succeeds, so a failed run is picked up by the next one.

To read every record again, select **Reset watermark** on the endpoint. The next run is a full run.

## Run history

Select **Run history** on an endpoint to see its runs: when each started, what started it (**Run now**, **Schedule** or **Webhook**), whether it was a full or delta run, how long it took, how many pages, records and files it read, and the error of a failed run.

![Run history of an endpoint]({{ "/assets/images/integration/ingest/run-history.png" | relative_url }})

The records of a run go to the endpoint's data source, where they're processed like any other ingested data: select **Data source** on the endpoint to open it and create or review the [mapping](/ingest/mapping). Files go to **Unstructured Data**: select **Documents** to open them.

## Webhooks

Some sources can call CluedIn when something changes. When you turn on webhook events for a connection, the connection page shows a webhook URL, for example:

```
https://<your CluedIn host>/api/ingest/webhooks/<organization>/<connection>/<token>
```

Register this URL in the source's webhook settings. When the source sends one of the events you selected, CluedIn starts a delta run of the objects that event changes, so changes arrive between scheduled runs. The token in the URL identifies the connection; keep the URL private. Calls with a wrong token are rejected.
