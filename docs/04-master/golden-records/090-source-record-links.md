---
layout: cluedin
title: Source record links
parent: Golden records
grand_parent: Master
nav_order: 90
permalink: /master/golden-records/source-record-links
content_type: how-to
last_modified: 2026-12-19
---

When a golden record gets its data through **Scheduled Ingest**, its **Overview** tab links to the records in the source systems that the data came from. A golden record merged from several sources, such as a company that exists in both Salesforce and HubSpot, gets one link for each contributing record.

## Prerequisites

- The golden record must contain data that a Scheduled Ingest connection pulled into CluedIn. For golden records with no such data, the **Source system records** widget is not shown.
- The source's object must have a record URL. Salesforce objects, and HubSpot contacts, companies, deals, and tickets, have one. A custom source can define one with `recordUrl` on an object (see [Record URLs in custom sources](#record-urls-in-custom-sources)).
- The ingestion endpoint's mapping must map the object's id column to a vocabulary key. A mapping created with the default settings does this.
- For HubSpot, enter the account's **Hub ID** on the connection. You can find it in HubSpot's account menu, or in the URL of any HubSpot record. Without it, HubSpot records are listed but not linked.

## Open a golden record's source records

1. Open the golden record. The **Overview** tab opens.

1. In the **Source system records** widget, below **External references**, find the source record you want. Each entry shows the logo of the connection's ingestion endpoint, the connection, the object, and the record's id in the source. The logo is the one set on the endpoint's data source in **Ingestion** > **Sources**. When none is set, the source's own logo is shown.

    ![The Source system records widget of a golden record merged from HubSpot and Salesforce, with a link for the HubSpot company and one for the Salesforce account]({{ "/assets/images/golden-records/source-records-widget.png" | relative_url }})

1. Select the entry. The record opens in its source system in a new browser tab. You must be signed in to that system to see the record.

## What this changes

Nothing. The widget only displays links built from the record ids that Scheduled Ingest has already pulled in. Opening a link doesn't change anything in CluedIn or in the source system.

## If something goes wrong

- **No link available for this source** – CluedIn can't build the link for this record, so the entry isn't clickable. This happens when:
    - the source's object has no record URL
    - a connection setting the link needs is empty, such as HubSpot's **Hub ID**
    - the ingestion endpoint's mapping doesn't map the object's id column
    - an access policy hides the record's id from you, in which case the id is not shown either

    ![The Source system records widget with the HubSpot entry showing No link available for this source, and a working Salesforce link]({{ "/assets/images/golden-records/source-records-widget-no-link.png" | relative_url }})

- **Source system records could not be loaded** – CluedIn couldn't get the links. Reload the page; if the message stays, contact your administrator.

- **The Source system records widget isn't shown** – no Scheduled Ingest connection contributed data to this golden record. Data from other sources, such as files or ingestion endpoints you post to yourself, is not linked.

## Record URLs in custom sources

{% raw %}
In a custom Scheduled Ingest source definition, add `recordUrl` to an object to link its records. The template can use the connection's parameters (`{{param.name}}`) and the record's id at the object's `idPath` (`{{record.<idPath>}}`). For example, Salesforce uses:

```json
{
  "id": "accounts",
  "idPath": "Id",
  "recordUrl": "https://{{param.instance}}/{{record.Id}}"
}
```

The record URL must be an absolute `http` or `https` URL. If any placeholder has no value, the record is listed without a link.
{% endraw %}
