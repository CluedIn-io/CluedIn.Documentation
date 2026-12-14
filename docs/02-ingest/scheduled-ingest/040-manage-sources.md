---
layout: cluedin
title: Manage sources
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 40
permalink: /ingest/scheduled-ingest/manage-sources
content_type: how-to
summary: Keep sources up to date with their APIs using AI, roll back to an earlier version, and import or download source definitions as files.
tags: ["integration", "ingest", "ai"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">An API changed and my source stopped working. How do I update it, or go back to the version that worked?</p>
  <p class="audience-who">Data engineers and administrators connecting source systems.</p>
</div>

Every source in the catalog, built-in or custom, is described by a source definition. On the navigation pane, go to **Ingest** > **Scheduled ingest**, and then select **Manage** on a source to update its definition, see its versions or download it.

## Sync a source with its API

APIs change over time: endpoints move, parameters are renamed, and new objects appear. **Sync with AI** reads the source's API documentation (its **API documentation URL**) as it is published now and updates the definition to match it.

**To sync a source**

1. Select **Manage** on the source.

1. In **Sync with AI**, choose the **AI endpoint**. Optionally, in **Also**, describe anything else to change, for example *Add the pipelines and releases objects*.

1. Select **Sync with AI**. Syncing takes about a minute.

    ![The result of syncing a source with AI]({{ "/assets/images/integration/ingest/sync-with-ai.png" | relative_url }})

    CluedIn shows whether it could read the documentation and what the proposed version changes: the objects added, removed and changed, and the other parts of the definition that changed. A removed object that your connections still pull is highlighted, because their endpoints would fail.

1. Review the definition, and then test it in **Test** with **Test authentication** and **Sample pull**.

1. In **Note for this version**, check the note (*Synced with AI*), and then select **Save version**.

Nothing is saved until you select **Save version**, and the version in use before stays available in **Versions**.

## Versions and rolling back

Each time you save a source, CluedIn keeps it as a numbered version. The last 20 versions are kept. **Versions** on the **Manage** page lists them with when and by whom each was saved, its note and its number of objects. The version in use is marked.

![Versions of a source]({{ "/assets/images/integration/ingest/source-versions.png" | relative_url }})

- To go back to an earlier version, select **Restore** on it. The restored definition is saved as a new version, so you can still go forward again.
- To get the file of a version, select **Download** on it.

### Built-in sources

You can sync or change a built-in source too. When you save it, your organization's version replaces the built-in source for every connection that uses it, and the catalog shows it as **Updated** with its version number. To go back to the built-in source, select the revert action on its tile in the catalog, or restore version 0 (*Shipped with CluedIn*) in **Versions**. Your saved versions stay, so you can restore them later.

## Import sources from a file or a pack

You can add sources from definition files, for example ones from the [source library](/ingest/scheduled-ingest/source-library) or ones downloaded from another CluedIn organization. A **source pack** is a `.zip` file of several definitions. Use one to hand over a set of sources in one go.

1. On the navigation pane, go to **Ingest** > **Scheduled ingest**, and then select **Import from file**.

1. Choose the file:

    - A definition (`.json`), or a pack with one definition in it, opens in the builder, so you can review and test it. Select **Save source** to add it to the catalog.
    - A pack with several definitions opens **Import a source pack**. It lists each source with its number of objects, and marks a source that already exists. A file in the pack that isn't a definition is listed with the reason. Select **Import** (for example, **Import 2 sources**) to save them all.

        ![The Import a source pack panel, listing two sources and a file that is not a source definition]({{ "/assets/images/integration/ingest/import-source-pack.png" | relative_url }})

    Each source is checked when it is saved, like a source added by hand. A source that already exists gets a new version, which you can roll back.

1. Select **Connect** next to an imported source to [connect it](/ingest/scheduled-ingest/connect-a-source), and then run it.

If a file's source ID is the ID of a built-in source, saving it replaces that built-in source for your organization, as described above.

### Make a source pack

A source pack is an ordinary `.zip` file. CluedIn reads:

- every `.json` file, in any folder, as a source definition
- a logo for a definition that doesn't have one: an image with the same name next to it (`acme.json` and `acme.svg`), or `logo.svg`, `logo.png` or `logo.jpg` in a folder that holds only one definition. A logo can be up to 64 KB.

Other files, such as a `README.md`, are ignored. Two definitions with the same source ID can't be in one pack. For an example, see [demo-source-pack.zip]({{ "/assets/ingest-sources/demo-source-pack.zip" | relative_url }}):

```text
demo-source-pack.zip
├── jsonplaceholder.json
└── dummyjson/
    ├── source.json
    └── logo.svg
```

## See the requests a source sends

Sources aren't code: each one is a [source definition](/ingest/scheduled-ingest/source-definition-reference) that CluedIn's ingest engine runs. To see exactly what a source does, go to a connection's page and, in **Advanced settings**, select **Show requests and definition**. The **Manage** page of a source has the same section, showing the requests with the source's default settings.

- **Requests** shows, for the authentication method in use, the request that signs in (an OAuth2 token request or a session login) and the request **Test connection** sends. For each object, it shows every request a run sends, in order:
    - the request for the parents, for an object read once for each record of another object
    - the first page of a full run
    - the first page of a run that only reads what changed. On a connection, it uses the time the last run reached.
    - the next page, or how the next page is found
    - the request that reads each record in full, if there is one

    Each request has its method, URL, headers and body, built by the same code that runs the connection. Nothing is sent to the source when you open it. Credentials are never shown: each one stays the placeholder it fills, such as `{{auth.accessToken}}`. **Copy as curl** copies a request, so you can run it yourself after you put in a credential.

    ![Advanced settings of an Azure DevOps connection, showing the requests of the Work Items object]({{ "/assets/images/integration/ingest/advanced-settings-requests.png" | relative_url }})

- **Definition**, on a connection's page, shows the definition the connection runs. Select **Download** to save it, or **Manage source** to change it.

## Download a source

To share a source, select **Download** on its tile in the catalog, or on the **Manage** page. The file holds the source definition only, never credentials.
