---
layout: cluedin
title: Extend the model with AI
parent: Model
nav_order: 30
permalink: /model/extend-the-model-with-ai
content_type: how-to
tags: ["data model", "business domains", "relationships", "vocabularies", "AI"]
last_modified: 2026-12-24
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

After your data is mapped, use the three AI actions in the **Actions** menu on the [Global Data Model](/model/global-data-model) page to improve the model without editing each mapping. **Suggest relationships** finds relationships that are missing between your data sets. **Suggest identifiers** finds identifiers that your data sources have in common, so that their records can merge. **Remodel** finds business domains that describe the same thing, such as User, Employee and Team member, and moves them to one.

All three show a preview first. Nothing changes until you approve it.

## Prerequisites

- An AI endpoint that is set for Copilot under **Administration** > **AI**.
- Data sets that are mapped and processed. **Suggest relationships** and **Suggest identifiers** compare their values, so they need data to compare.
- *Consultant* access to these [claims](/administer/users-and-roles/claims):

| Claim | Needed for |
|--|--|
| `governance.globaldatamodel` and `admin.entitytypes` | Seeing the actions |
| `management.annotation` and `integration.datasourcegroups` | Applying any of the actions |
| `management.datacatalog` | Applying **Remodel**, or **Suggest identifiers** when business domains differ |

To remodel, or to share an identifier between different business domains, you also need to own the vocabularies that change, or have *Accountable* access to `management.datacatalog`.

## Suggest relationships

1. Go to **Governance** > **Global Data Model**.
1. Select **Actions** > **Suggest relationships**. CluedIn compares the values of mapped columns with the primary identifiers of your other data sets, and the AI names the matches that are real relationships. Relationships that already exist are left out.

    ![The open Actions menu on the Global Data Model page, with Suggest relationships, Remodel and Sync with Microsoft Fabric Ontology]({{ "/assets/images/governance/gdm-actions-menu.png" | relative_url }})

1. Review each suggestion. It shows the column that holds the reference, the data set it refers to and the share of values that match.

    ![The Suggest relationships preview with two suggestions, Employee to Company and User to Company, each with a relationship type field and 100% of values matching]({{ "/assets/images/governance/gdm-suggest-relationships.png" | relative_url }})

1. Clear the check box of any suggestion that you don't want. To use another name, edit **Relationship type**.
1. Select **Approve**. To leave without changes, select **Cancel**.

CluedIn adds the approved relationships to the mappings of their source data sets, then processes those data sets again.

## Suggest identifiers

Records from different data sources become one golden record when they have the same [identifier](/model/identifiers): the same business domain, the same origin and the same value. For example, an HR system and a directory can both know an employee by the same work email. Their records only merge if both mappings use that email as an identifier with the same origin, and have the same business domain.

1. Go to **Governance** > **Global Data Model**.
1. Select **Actions** > **Suggest identifiers**. CluedIn compares the values of mapped columns between your data sets. The AI keeps the columns that identify the same thing in each of them.
1. Review each suggestion. It shows:

    - The columns that hold the identifier, and how many of their values are found in the other data sets.
    - What else is the same about the matching records, such as their names.
    - The **Origin** that all the data sets get. You can change it, unless one of them already uses it.
    - The **Business domain for all of them**, if they have different ones now. All records of the other business domains move to the one you choose.
    - Warnings, such as records that stay apart because their values differ in upper and lower case.

1. Clear the check box of any data set or suggestion that you don't want.
1. Select **Approve**. To leave without changes, select **Cancel**.

CluedIn moves the data sets to one business domain if needed, adds the identifier with the same origin to each mapping, and processes the data sets again.

CluedIn does not suggest a column when one of its values belongs to two different records in the same data set, because those records would merge as well. The preview lists columns that were left out for this reason. Columns that refer to another record, such as a manager's email, are left out too.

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
| **Suggest identifiers** | Adds identifiers with a shared origin to the mappings of the data sets, moves the data sets to one business domain if they differ, and processes them again. Records with the same identifier merge. Removing the identifier later does not split them again. |
| **Remodel** | Creates the target business domain and vocabulary keys if they are new, maps the existing keys to them, and changes the business domain of vocabularies, mappings and records. Relationships that pointed to an old business domain point to the target. The affected data sets are processed again. |

**Remodel**, and **Suggest identifiers** when it moves a business domain, do not change rules, streams, hierarchies or manual data entry projects that name an old business domain. The preview lists what to review.

Records from different business domains that have the same identifier become one golden record. You can't undo this by moving the business domain back, so check the warnings in the preview before you approve.

## If something goes wrong

| What you see | What to do |
|--|--|
| *This needs an AI endpoint* | Set an endpoint for Copilot under **Administration** > **AI**. |
| *AI endpoint did not finish answering within 15 minutes* or *gave no usable answer* | Check that the endpoint is available and fast enough under **Administration** > **AI**, then try again. Nothing was changed. |
| *Nothing was changed*, followed by a reason | The model changed after the preview was made, or you don't have the access that is needed. Resolve the reason, then ask for suggestions again. |
| *Not everything succeeded* | Read the failed steps, resolve the cause and select **Try again**. Steps that succeeded are kept. |
| *Another change to the global data model is still being applied* | Wait for that change to finish. Only one change can be applied at a time. |
