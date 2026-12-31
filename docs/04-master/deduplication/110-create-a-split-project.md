---
layout: cluedin
title: Create a Split project
parent: Deduplication
grand_parent: Master
nav_order: 110
permalink: /master/deduplication/create-a-split-project
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Create a Split project when golden records that a [deduplication project](/master/deduplication/create-a-deduplication-project) previously merged no longer belong together - for example, because the data changed, or because you want to apply a stricter rule set than the one that merged them. A Split project evaluates every golden record in your organization against its own matching rules, and flags any golden record whose contributing records no longer all match each other. You review each flagged golden record, and it is split only when you approve it.

A Split project only ever undoes a merge: it removes contributing records that a previous merge brought in, and never removes a golden record's own original data. If none of a golden record's contributing records came from a merge, the Split project leaves it untouched, even if your rules would otherwise flag it.

## Prerequisites

- CluedIn 5.1 or later. Split projects aren't available in earlier versions.
- The **Split Projects** [feature flag](/administer/feature-flags), which is off by default. An administrator turns it on in **Administration** > **Feature Flags**. This requires at least the **Consulted** access level for the **Tenant Management** claim. Split Projects is a beta feature, so turn it on only in a test environment. To use it in production, contact CluedIn support first.
- The **Deduplication Project Management** claim, which covers creating and editing a Split project. See [Claims](/administer/users-and-roles/claims#management).
- Golden records that were produced by merging, so there is something for the project to potentially split apart.

## Inputs

The project:

| Field | Required | What it accepts | Example |
|--|--|--|--|
| **Name** | Required | A name that helps you find the project later. | `Contact re-split` |
| **Description** | Optional | A description of the project. | `Re-evaluate contacts merged before the stricter email rule` |
| **Folder** | Optional | A folder to organize the project in. | `Data quality` |

Each rule:

| Field | Required | What it accepts | Example |
|--|--|--|--|
| **Rule name** | Required | A name for the rule. | `Same email` |
| **Field type** | Required | **Vocabulary key** or **Property**. The default is **Vocabulary key**. | **Vocabulary key** |
| **Field name** | Required | The full name of the vocabulary key or property to compare. Type it in; there is no list to select from. | `contact.email` |
| **Comparison function** | Required | One of the [matching functions](/master/deduplication/deduplication-reference#matching-functions). | **Equals** |

{:.note}
A Split project currently evaluates every golden record in your organization - there is no equivalent to a deduplication project's business domain or advanced filter scope yet. Normalization rules aren't available on a Split project's rules either.

## Create a Split project

1. On the navigation pane, go to **Management** > **Split projects**.

1. Select **Create Split project**.

1. Enter a name, and optionally a description and folder, then save.

1. On the project's detail page, add one or more rules: enter a rule name, choose the field type, type the field name, choose a comparison function, then select **Add rule**.

1. Select **Run Split project**. The run flags golden records for review. It doesn't split them.

## Review the flagged golden records

When the run finishes, the golden records it flagged are listed under **Review** on the project's detail page, with the status **Pending review**.

1. Next to a golden record, select **View**. The panel compares its contributing records on the fields that your rules use. The records that don't match are marked **Will be split out**.

1. Select **Approve split** to split the golden record, or **Reject** to leave it as it is.

## Verify the result

- **While the project runs**, the **Run** section shows how many golden records have been evaluated so far. You can select **Cancel run**. Golden records that were already flagged stay in the **Review** list.
- **When the run has finished**, the **Run** section shows how many golden records were evaluated and how many were split. The second number counts the golden records that were flagged for review. None of them has been split yet.
- **After you approve a golden record**, CluedIn splits it in the background. Its status changes to **Approved** when that has finished.
- **After you reject a golden record**, its status is **Rejected**.

## What this changes

- **Running a Split project** doesn't change golden records. It only adds golden records to the **Review** list.
- **Approving a split changes the golden record.** It undoes all the merges in that golden record, not only the merge that brought in the records marked **Will be split out**. This works the same way as [unmerging records](/master/deduplication/manage-groups-of-duplicates#unmerge-records). The removed records are reprocessed and, if their own data still ties them together, reappear as their own golden record.
- **Rejecting a split** leaves the golden record unchanged.

## If something goes wrong

- **Split projects isn't in the Management menu.** The **Split Projects** feature flag is off, or you don't have the **Deduplication Project Management** claim. Ask an administrator to check both.
- **A link to a Split project shows a page not found message.** The feature flag is off. Ask an administrator to turn it on.
- **A request returns "The Split Projects feature is not enabled for this organization."** The feature flag is off. Ask an administrator to turn it on.
- **The run finished, but the golden records are still merged.** A run only flags golden records. [Review the flagged golden records](#review-the-flagged-golden-records) and approve the ones to split.
- **The run failed.** The **Run** section shows **The last run failed.** Select **Run Split project** to start it again.
