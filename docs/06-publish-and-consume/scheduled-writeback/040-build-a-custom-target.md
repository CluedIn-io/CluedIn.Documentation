---
layout: cluedin
title: Build a custom target
parent: Scheduled writeback
grand_parent: Publish & consume
nav_order: 40
permalink: /publish/scheduled-writeback/build-a-custom-target
content_type: how-to
tags: ["consume", "data export", "writeback"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Build a custom target to write golden records to a system with a REST API that is not in the list of targets, or to change how CluedIn writes to a built-in one. A target is a definition, in JSON, of how to sign in to the system and how to create, update and delete a record of each of its objects; the same engine writes to every target, so no code is involved. AI can write the definition for you, or change an existing one.

## Prerequisites

- The **Export Targets** claim at the **Consulted** level or higher. See [Claims](/administer/users-and-roles/claims#consume).
- The system's API documentation: its base URL, how to authenticate, and for each object the requests that create, update and delete one record, and where the new record's ID is in the create response.
- To use AI: an AI endpoint of the **Chat** type. See [AI endpoints](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-ai-settings).

## Build a target with AI

1. On the navigation pane, go to **Consume** > **Scheduled writeback**, and then select **Build a new target**.

1. In **Describe the target**, fill in:

    | Field | Required | What it accepts |
    |--|--|--|
    | **Sign in like** | Optional | A scheduled ingest source for the same system. The target uses that source's address, settings and sign-in methods, with write access, so AI only writes the requests. |
    | **System** | Required without **Sign in like** | The system's name, such as `Acme CRM`. |
    | **API base URL**, **Authentication** | Optional | Shown without **Sign in like**: the API's address, and how you sign in to it, such as `a personal access token`. |
    | **API documentation URL** | Optional | A page of the API's documentation. CluedIn reads it and gives it to AI with your description. |
    | **What to write** | Required | The records to write, such as `customers and contacts`. |

    ![The Describe the target card, signing in like the Zendesk scheduled ingest source]({{ "/assets/images/consume/scheduled-writeback/target-builder-ai.png" | relative_url }})

1. Choose the **AI endpoint**, and then select **Generate with AI**. Writing the target takes about a minute.

    The definition appears in **Definition**, and its objects under **Objects**. Nothing is saved yet.

1. Check the definition, test the sign-in under **Authentication**, and then select **Save target**.

## Change a target with AI

**Change with AI** is on the builder whenever it has a definition: one you are building, a custom target, or a built-in target (select its settings button on the **Scheduled writeback** page).

1. Under **Change with AI**, say what to change. For example, `add the Vendors object`, `add the tax number field to Customers`, or paste the error of a failed test.

    ![The Change with AI card on the built-in Shopify target]({{ "/assets/images/consume/scheduled-writeback/target-builder-change-ai.png" | relative_url }})

1. Select **Change**. AI rewrites the definition and keeps the target's ID and its objects' IDs, so existing writebacks keep working.

1. Check the definition, and then select **Save target**. Changing a built-in target saves your organization's copy of it.

## Build a custom target

1. On the navigation pane, go to **Consume** > **Scheduled writeback**, and then select **Build a new target**.

1. Under **Start from**, choose **Blank REST API** for an example definition, or a target to start from a copy of it.

1. Edit the **Definition**. Its shape is in the [target definition reference](/publish/scheduled-writeback/target-definition-reference). Under **Objects**, the builder summarizes the objects and flags an Update or Delete request that does not contain `{{record.id}}`, which it needs to find the target record.

    ![The target builder: Start from, and the JSON definition with the placeholders the requests can use]({{ "/assets/images/consume/scheduled-writeback/target-builder.png" | relative_url }})

1. Under **Authentication**, fill in credentials and select **Test connection** to check the sign-in and the test request against the real system.

1. Select **Save target**.

To change a target later, select its settings button on the **Scheduled writeback** page. Changing a built-in target saves your copy for your organization; **Revert** discards it and uses the built-in target again.

## Verify the result

The target appears under **Targets** marked **Custom**, and you can [connect](/publish/scheduled-writeback/connect-a-target) to it. Use a writeback's **Preview** to check the requests it sends before running it.

## What this changes

Saving a target only saves its definition for your organization. Connections that already use the target use the changed definition from their next run. A target that connections still use cannot be deleted.

## If something goes wrong

| Message | What to do |
|--|--|
| *The definition is not valid JSON* | Fix the JSON syntax. |
| *The AI could not write a working definition for that target.* | Add detail: the API's base URL and a documentation link, or choose the system's source under **Sign in like**. |
| *An AI chat endpoint is needed to write a target with AI.* | [Add an AI endpoint](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-ai-settings) of the Chat type. |
| *The {operation} request must contain {{record.id}} to find the target record.* | Add `{{record.id}}` to the path or query of the update or delete request. |
| *A target with this id exists: saving replaces {name} for your organization.* | Change `id` to keep the existing target, or save to replace it. |
