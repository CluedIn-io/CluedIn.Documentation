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

## Import a source from a file

You can add a source from a definition file, for example one from the [source library](/ingest/scheduled-ingest/source-library) or one downloaded from another CluedIn organization.

1. On the navigation pane, go to **Ingest** > **Scheduled ingest**, and then select **Import from file**.

1. Choose the JSON file. CluedIn opens the definition so you can review and test it.

1. Select **Save source** to add it to the catalog.

If the file's source ID is the ID of a built-in source, saving it replaces that built-in source for your organization, as described above.

## Download a source

To share a source, select **Download** on its tile in the catalog, or on the **Manage** page. The file holds the source definition only, never credentials.
