---
layout: cluedin
title: Connect a source
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 10
permalink: /ingest/scheduled-ingest/connect-a-source
content_type: how-to
summary: Create a connection to a system, test its credentials, and choose the objects CluedIn pulls on a schedule.
tags: ["integration", "ingest"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">How do I start pulling data from HubSpot, GitHub or another system?</p>
  <p class="audience-who">Data engineers and administrators connecting source systems.</p>
</div>

A **connection** links CluedIn to one account of a source system, for example your HubSpot portal or a GitHub organization. You can create more than one connection to the same source.

**To connect a source**

1. On the navigation pane, go to **Ingest** > **Scheduled ingest**.

1. In **Sources**, select the source you want to connect. Use the category filters, or **Custom** for the sources you added yourself.

1. In **Connection**, enter a **Name**. The name is also used for the data source group the connection creates.

1. In **Authentication**, choose how CluedIn signs in to the source and fill in the credentials. Depending on the source:

    - **API key or token**: paste a personal access token, private app token or API key.
    - **Username and password**: basic authentication.
    - **Login session (username and password)**: CluedIn logs in to the source first (for example to the SAP Business One Service Layer), keeps the session it gets back, and logs in again when the session expires. The session is never stored. The endpoints of a connection share one session, so sources that keep a single session per account (where a new login ends the previous one, such as Vanta) can run several endpoints at the same time.
    - **Client ID and secret**: CluedIn requests a token from the source with your app's credentials (OAuth 2.0 client credentials).
    - **OAuth sign-in**: register the redirect URL shown on the page in the app you create at the source, enter the app's client ID and secret, and then sign in to the source after saving the connection (see below).

    Secrets are stored encrypted. When you edit a connection later, leave a secret empty to keep the stored value.

1. In **Settings**, fill in what the source needs to find your data, for example the GitHub owner or the Microsoft 365 tenant.

1. Select **Test connection**. CluedIn calls the source with the credentials and shows whether it succeeded and how long it took. You can only save the connection once the test passes.

    ![Test connection succeeded]({{ "/assets/images/integration/ingest/test-connection.png" | relative_url }})

1. In **Objects**, select the objects to ingest. Each selected object becomes an ingestion endpoint with its own schedule. Select **Preview** next to an object to see a few of its records before you ingest anything.

    ![Preview of the records of an object]({{ "/assets/images/integration/ingest/objects-preview.png" | relative_url }})

    Objects marked **Files** are streamed into **Unstructured Data**; all other objects are ingested as records into the connection's data source group.

1. In **Schedule**, choose when the selected objects run (**Manual only**, every few minutes, hours or days, or a cron expression) and select **Apply to all selected**. You can change the schedule of each endpoint later.

1. If the source can send webhooks, you can turn on the events that should start a run between scheduled runs in **Webhooks**. See [Schedules, delta runs and webhooks](/ingest/scheduled-ingest/schedules-and-runs#webhooks).

1. Select **Create connection**.

CluedIn creates the data source group and one ingestion endpoint per object, and schedules them. The connection page opens.

## Sign in with OAuth

For a connection that uses **OAuth sign-in**, the endpoints can't run until you sign in to the source:

1. On the connection page, select **Connect**.

1. Sign in to the source and grant the requested scopes.

You're returned to the connection page, which now shows **Connected**. CluedIn refreshes the access token as needed. If the source revokes the authorization, select **Reconnect** to sign in again.

## Edit or delete a connection

On the connection page, select **Edit** to change the name, credentials, settings, objects or webhooks. Clearing an object stops pulling it and removes its schedule and watermark; the ingestion endpoint and the data it already ingested stay in the data source group. To pause an object instead, turn off **Enabled** on its endpoint.

Deleting a connection removes its schedules and stored credentials. The data source group, ingestion endpoints and documents it already ingested stay in CluedIn.
