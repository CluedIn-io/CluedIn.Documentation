---
layout: cluedin
title: Add a new source with AI
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 30
permalink: /ingest/scheduled-ingest/add-a-new-source
content_type: how-to
summary: Describe any system with a REST API and let AI write its connector, test it against the real system, and add it to the source catalog.
tags: ["integration", "ingest", "ai"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">The system I need isn't in the catalog. Can I add it without writing code?</p>
  <p class="audience-who">Data engineers and administrators connecting source systems.</p>
</div>

If the system you want to ingest from isn't one of the built-in sources, you can describe it and let AI write its connector. The result is a source definition that you review, test against the real system, and save to the catalog under **Custom**. From then on you connect it like any built-in source.

**Prerequisites**

- An AI chat endpoint, set up in the AI endpoints settings. If none exists, the page links to where you set one up.
- The base URL of the system's REST API, and credentials to test with.

**To add a new source**

1. On the navigation pane, go to **Ingest** > **Scheduled ingest**, and then in **Sources**, select **Add new source**.

1. In **Describe the source**, enter:

    - **System**: the name of the system, for example *Azure DevOps*.
    - **API base URL**, for example `https://dev.azure.com/{organization}`.
    - **API documentation URL** (optional).
    - **Authentication**: how the API authenticates, for example *a personal access token*.
    - **What to ingest**: the objects you need, for example *projects, teams and work items of an organization*.
    - **AI endpoint**: the chat endpoint to use.

1. Select **Generate with AI**. Writing the connector takes about a minute.

1. In **Review**, check what AI wrote: the source ID, name, category, description and logo, the authentication methods, and for each object its request path, where the records are in the response, how it pages through results and how it reads only changes.

    ![Review of a generated source]({{ "/assets/images/integration/ingest/add-source-review.png" | relative_url }})

    Change anything you need here or in the **JSON definition** below; the two stay in sync. To have AI change it instead, describe the change in **Refine with AI**, for example *add pipelines*, and select **Refine**.

1. In **Test**, enter credentials and settings, and then select **Test authentication**. Then choose an object and select **Sample pull** to read a page of real records. The credentials are used for the test only and aren't saved with the source.

    ![Test of a generated source]({{ "/assets/images/integration/ingest/add-source-test.png" | relative_url }})

    If a test fails, select **Ask AI to fix this** to send the error back to AI with the definition.

1. Select **Save source**.

The source is added to the catalog under **Custom**, and the page to [connect it](/ingest/scheduled-ingest/connect-a-source) opens.

To change a custom source later, select **Edit** on its tile in the catalog. To remove it, select **Delete**; a source that connections still use can't be deleted.

{:.important}
Generated connectors call the system as described by its API documentation, which AI can get wrong. Always test authentication and a sample pull of each object you plan to use before you save the source.
