---
layout: cluedin
title: Properties and filters
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 25
permalink: /ingest/scheduled-ingest/properties-and-filters
content_type: how-to
summary: Choose which properties of an object to ingest, and which of its records, so CluedIn only pulls in the data you need.
tags: ["integration", "ingest"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">How do I ingest only some fields, or only some records, of an object?</p>
  <p class="audience-who">Data engineers and administrators running scheduled ingest.</p>
</div>

By default, an ingestion endpoint ingests every property of every record of its object. You can narrow that down for each endpoint:

- **Properties**: ingest only the properties you choose. The record's id is always kept, so the mapping can still identify records.
- **Filters**: ingest only records that match every filter, for example *state equals open* or *amount greater than 1000*. Numbers and dates compare as numbers and dates, and text comparisons ignore case.
- **Source query parameters**: send extra query parameters to the source, so the source itself only returns the data you want, for example `state=open` for GitHub issues. A parameter replaces one of the same name that the source definition already sends, and an empty value removes it.

Filters are applied in CluedIn as records are read, so the source still sends records that a filter leaves out. To reduce what the source sends, use source query parameters where its API supports them.

![Properties and filters of an endpoint]({{ "/assets/images/integration/ingest/properties-and-filters.png" | relative_url }})

**To choose properties and filters**

1. On the connection page, select the filter icon on the endpoint.

1. Select **Preview** to read a few records from the source. The preview shows the records as a run would ingest them with the current settings, and how many records the filters leave out.

1. In **Properties**, select the properties to ingest. Use the search box to find properties, **Choose all shown** to select all the properties the search matches, and **Ingest every property** to clear your choice.

1. In **Filters**, select **Add filter**, and then choose the property, the comparison (for example *equals*, *contains*, *greater than* or *is empty*) and the value.

1. In **Source query parameters**, add any parameters to send to the source.

1. Select **Preview** again to check the result, and then select **Save**.

The endpoint row shows a summary, for example *1 filter · 7 properties*. The [run history](/ingest/scheduled-ingest/schedules-and-runs#run-history) shows how many records each run left out.

{:.important}
Changes apply from the next run. A delta run only reads records that changed since the last run, so records that filters left out earlier are read again only after you **Reset watermark** on the endpoint.
