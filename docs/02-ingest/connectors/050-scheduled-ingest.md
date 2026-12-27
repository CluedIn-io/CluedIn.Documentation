---
layout: cluedin
title: Scheduled ingest
parent: Connectors
grand_parent: Ingest
nav_order: 50
permalink: /ingest/connectors/scheduled-ingest
content_type: how-to
tags: ["ingest","scheduled ingest","authentication","notifications"]
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

Scheduled ingest pulls data from systems such as HubSpot, Salesforce, Microsoft 365 or Zendesk on a schedule. You connect a system once and choose its objects. Each object becomes an ingestion endpoint, and CluedIn pulls it on its own schedule, reading only what changed since the last run when the system supports it.

This article covers what to grant in the source system, how to let someone else authenticate, the notifications you get, counting records before ingesting, documentation and testing for sources written with AI, and links from golden records back to the source system.

## Grant the right permissions in the source system

When you create or edit a connection, the **Authentication** section lists **Permissions to grant**. The list is built from the authentication method you choose and the objects you select:

- What the method needs, such as an API user's role or a private app.
- The OAuth scopes the method requests.
- The scopes or permissions each selected object needs.

Select the copy button to copy the list and pass it to whoever administers the source system. In the **Objects** section, each object also shows what it needs (for example, **Needs: crm.objects.contacts.read**).

![Authentication section with Someone else will authenticate selected and the list of permissions to grant]({{ "/assets/images/integration/scheduled-ingest/editor-auth.png" | relative_url }})

![Objects section with the scopes each object needs]({{ "/assets/images/integration/scheduled-ingest/editor-objects.png" | relative_url }})

## Let someone else authenticate with a remote authentication link

Often the person who sets up the connection doesn't hold the source system's credentials. Every built-in source supports a remote authentication link for this case:

1. In the connection editor, under **Authentication**, select **Someone else will authenticate, using a remote authentication link**. You don't enter or test any credentials.
1. Select **Create connection**. The connection page opens at its **Authentication link** section, which says that the connection is not authenticated yet.
1. Choose how long the link stays valid, and then select **Generate authentication link**.
1. Copy the link and send it to whoever holds the credentials. They don't need a CluedIn account.

The link opens a page that shows the permissions to grant and asks for the credentials (or a sign-in with the source system). Until someone authenticates, scheduled runs of the connection are skipped rather than failing.

![The remote authentication page with the permissions to grant and the reason the last attempt failed]({{ "/assets/images/integration/scheduled-ingest/authpage-failed.png" | relative_url }})

You get an in-product notification each time the link is used: one when authentication succeeds, or one that says why it failed. Until the link succeeds or expires, it can be used again.

![Notification Center with a failed and a successful authentication]({{ "/assets/images/integration/scheduled-ingest/notifications-auth-both.png" | relative_url }})

## Get notified when runs finish

When a connection's runs finish, its owner gets a notification with the source's name, what each object ingested (or why it failed), and the data quality metrics of the golden records the source contributes to. Endpoints that run together are reported in one notification.

To turn this off for a connection, clear **Notify me when runs finish** in the connection editor.

![Notification of a finished round of runs]({{ "/assets/images/integration/scheduled-ingest/notifications-run.png" | relative_url }})

Data quality shows as not measured yet until the endpoints are mapped and their records are processed.
{: .note }

## Count records in the source before ingesting

On a connection's page, select **Count records in source**. CluedIn asks the source system how many records each object holds, without ingesting anything, and shows the result in the **In source** column. An object whose API can't count records efficiently shows **Count unavailable**.

![Ingestion endpoints with the In source column]({{ "/assets/images/integration/scheduled-ingest/endpoints-count.png" | relative_url }})

## Sources written with AI

When the system you need isn't a built-in source, you can describe it and let AI write the source definition.

### Upload the API documentation as a PDF

Under **Documentation PDF**, upload the system's API documentation (up to 10 MB). This is useful when the published documentation needs a login. The AI reads the PDF along with the documentation URL. The PDF stays with the source, so when you reopen the source you can download it again or replace it, and later AI refinements use it too.

### Check paging and delta

In the **Test** section, enter test credentials and select **Check paging & delta** for an object. CluedIn runs the object like two scheduled runs in a row, without ingesting anything:

- **Paging**: pulls a few pages and checks that the paging ends with a condition it can detect (for example, the source says no more pages follow) rather than looping or repeating pages.
- **Delta**: remembers the first run's watermark and runs again asking only for records added, changed or deleted since then.

When a check fails, select **Ask AI to fix this** to have the AI correct the definition.

![Paging and delta checks: passed for Contacts, a failed paging check for Deals]({{ "/assets/images/integration/scheduled-ingest/builder-paging.png" | relative_url }})

## Link golden records back to the source system

Built-in sources know the web address of each record in the source system (for example, a HubSpot contact or a Salesforce account). Scheduled ingest adds this address to each record as the `_sourceUrl` column. Some sources need a parameter for it, such as HubSpot's **Hub ID**.

Mapping with AI maps `_sourceUrl` automatically. In any other mapping, open **Record properties** and set **Link to the source record** to the field that holds the address.

On the golden record page, **View original** opens the source record. When records from several sources are merged into one golden record, **View in source** lists one link per source record.

![View in source with a link to each source record of a merged golden record]({{ "/assets/images/integration/scheduled-ingest/golden-record-links.png" | relative_url }})
