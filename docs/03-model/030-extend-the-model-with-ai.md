---
layout: cluedin
title: Extend the model with AI
parent: Model
nav_order: 30
permalink: /model/extend-the-model-with-ai
content_type: how-to
tags: ["data model", "business domains", "relationships", "vocabularies", "AI"]
last_modified: 2026-12-23
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

After your data is mapped, use the two AI actions in the **Actions** menu on the [Global Data Model](/model/global-data-model) page to improve the model without editing each mapping. **Suggest relationships** finds relationships that are missing between your data sets. **Remodel** finds business domains that describe the same thing, such as User, Employee and Team member, and moves them to one.

Both actions show a preview first. Nothing changes until you approve it.

## Prerequisites

- An AI endpoint that is set for Copilot under **Administration** > **AI**.
- Data sets that are mapped and processed. **Suggest relationships** compares their values, so it needs data to compare.
- *Consultant* access to these [claims](/administer/users-and-roles/claims):

| Claim | Needed for |
|--|--|
| `governance.globaldatamodel` and `admin.entitytypes` | Seeing the two actions |
| `management.annotation` and `integration.datasourcegroups` | Applying either action |
| `management.datacatalog` | Applying **Remodel** |

To remodel, you also need to own the vocabularies that change, or have *Accountable* access to `management.datacatalog`.

## Suggest relationships

1. Go to **Governance** > **Global Data Model**.
1. Select **Actions** > **Suggest relationships**. CluedIn compares the values of mapped columns with the primary identifiers of your other data sets, and the AI names the matches that are real relationships. Relationships that already exist are left out.

    ![The open Actions menu on the Global Data Model page, with Suggest relationships, Remodel and Sync with Microsoft Fabric Ontology]({{ "/assets/images/governance/gdm-actions-menu.png" | relative_url }})

1. Review each suggestion. It shows the column that holds the reference, the data set it refers to and the share of values that match.

    ![The Suggest relationships preview with two suggestions, Employee to Company and User to Company, each with a relationship type field and 100% of values matching]({{ "/assets/images/governance/gdm-suggest-relationships.png" | relative_url }})

1. Clear the check box of any suggestion that you don't want. To use another name, edit **Relationship type**.
1. Select **Approve**. To leave without changes, select **Cancel**.

CluedIn adds the approved relationships to the mappings of their source data sets, then processes those data sets again.

## Remodel business domains

1. Go to **Governance** > **Global Data Model**.
1. Select **Actions** > **Remodel**.
1. Optional: Choose the **Business domains to consolidate** and the **Target business domain**. The target can be an existing business domain or a new name. Leave a field empty to let the AI choose.
1. Select **Suggest changes**.
1. Review the preview. For each consolidation it shows:

    - The business domains that move, their target and the number of records.
    - The vocabulary keys to map to a shared vocabulary, and any new keys.
    - The data sets to process again.
    - Warnings, such as records that will merge, or settings that you need to review yourself.

    ![The Remodel preview: User and TeamMember move to Employee, with 18 records, three vocabulary key mappings and the three data sets to process again]({{ "/assets/images/governance/gdm-remodel-preview.png" | relative_url }})

1. Clear the check box of any consolidation or key that you don't want.
1. Select **Approve**. To leave without changes, select **Cancel**.

## Verify the result

The panel lists each step as **Done** or **Failed** while the change is applied. The change is finished when the panel shows **Completed**. By then the data sets have been processed again.

You can close the panel or leave the page while the change is applied. A notification on the Global Data Model page tells you how it ended. If the panel shows **Status unknown**, the page lost contact with the server and the change may still be running. Select **Check again**.

![The Remodel panel after a successful run, with every step marked Done]({{ "/assets/images/governance/gdm-remodel-done.png" | relative_url }})

## What this changes

| Action | What it changes |
|--|--|
| **Suggest relationships** | Adds edges to the mappings of the source data sets and processes those data sets again. To undo it, remove the [edge](/model/relationships/edges) from the mapping and process the data set again. |
| **Remodel** | Creates the target business domain and vocabulary keys if they are new, maps the existing keys to them, and changes the business domain of vocabularies, mappings and records. Relationships that pointed to an old business domain point to the target. The affected data sets are processed again. |

**Remodel** does not change rules, streams, hierarchies or manual data entry projects that name an old business domain. The preview lists what to review.

Records from different business domains that have the same identifier become one golden record. You can't undo this by moving the business domain back, so check the warnings in the preview before you approve.

## If something goes wrong

| What you see | What to do |
|--|--|
| *This needs an AI endpoint* | Set an endpoint for Copilot under **Administration** > **AI**. |
| *AI endpoint did not finish answering within 15 minutes* or *gave no usable answer* | Check that the endpoint is available and fast enough under **Administration** > **AI**, then try again. Nothing was changed. |
| *Nothing was changed*, followed by a reason | The model changed after the preview was made, or you don't have the access that is needed. Resolve the reason, then ask for suggestions again. |
| *Not everything succeeded* | Read the failed steps, resolve the cause and select **Try again**. Steps that succeeded are kept. |
| *Another change to the global data model is still being applied* | Wait for that change to finish. Only one change can be applied at a time. |
