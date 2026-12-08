---
layout: cluedin
title: Manage reference data sets
parent: Govern & improve
nav_order: 100
permalink: /govern/reference-data
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

A **reference data set** is a list of valid values, such as countries or currencies. The set has a rule that selects golden records you have already onboarded, and those records become the set's values. You can then link vocabulary keys to the set, so their values are validated against it and can be resolved to it.

You manage reference data sets in **Governance** > **Reference Data**.

## Create a reference data set

1. In **Governance** > **Reference Data**, select **Add Reference Data Set**.
1. Enter a **Name** and, optionally, a **Description** and a **Category**, and then select **Add**.
1. On the set's **Rule Builder** tab, build the rule that selects its values (for example, **Business domain** equals `/Country`), and then select **Save Rule**. Use the **Preview** tab to check which records the rule selects.

## Edit the name and description

You can change a reference data set's name and description at any time after you create it.

1. Open the reference data set and select **Edit**.

    ![Reference data set detail page with the Edit, Remove Data Set, and Link Vocabulary Key actions]({{ "/assets/images/govern/reference-data/reference-data-set-detail.png" | relative_url }})

1. In the **Edit reference data set** pane, change the **Name** or **Description**, and then select **Save**.

    ![Edit reference data set pane with the Name and Description fields]({{ "/assets/images/govern/reference-data/edit-reference-data-set-panel.png" | relative_url }})

The rule that selects the set's values, and any vocabulary keys linked to the set, are not affected.

## Link vocabulary keys

1. Open the reference data set and select **Link Vocabulary Key**.
1. Select the vocabulary keys to link, choose whether to track them on the **Monitoring** tab, and then select **Link & Reprocess**.

Each linked key becomes a **Lookup** key whose values come from the set. The records that already use the key are re-indexed in the background. Linked keys are listed on the **Linked vocabulary keys** tab. The **Monitoring** tab shows how many records hold a value that is not in the set, and the **Bulk Resolve** tab lets you map those values to the correct ones.

## Remove a reference data set

Open the reference data set, select **Remove Data Set**, and then confirm. This removes the set, its links to vocabulary keys, and its monitoring history.
