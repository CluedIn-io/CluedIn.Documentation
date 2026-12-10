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

Create a Split project when golden records that a [deduplication project](/master/deduplication/create-a-deduplication-project) previously merged no longer belong together - for example, because the data changed, or because you want to apply a stricter rule set than the one that merged them. A Split project evaluates every golden record in your organization against its own matching rules, and splits apart the contributing records of any golden record whose records no longer all match each other.

A Split project only ever undoes a merge: it removes contributing records that a previous merge brought in, and never removes a golden record's own original data. If none of a golden record's contributing records came from a merge, the Split project leaves it untouched, even if your rules would otherwise flag it.

## Prerequisites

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
| Rule name | Required | A name for the rule. | `Same email` |
| **Field type** | Required | **Vocabulary Key** or **Property**, and then the key or property to compare. | `contact.email` |
| **Comparison function** | Required | One of the [matching functions](/master/deduplication/deduplication-reference#matching-functions). | **Equals** |

{:.note}
A Split project currently evaluates every golden record in your organization - there is no equivalent to a deduplication project's business domain or advanced filter scope yet. Normalization rules aren't available on a Split project's rules either.

## Create a Split project

1. On the navigation pane, go to **Management** > **Deduplication**.

1. Select **Split projects**.

1. Select **Create Split project**.

1. Enter a name, and optionally a description and folder, then save.

1. On the project's detail page, add one or more rules: enter a rule name, choose the field type and field, choose a comparison function, then select **Add rule**.

1. Select **Run Split project**.

## Verify the result

The project's run status shows **Running** while it evaluates golden records, then **Completed**, along with how many golden records it evaluated and how many it split. A run that fails shows **Failed**. You can select **Cancel run** while a run is in progress; the project keeps whatever it already split up to that point.

## What this changes

For each golden record a Split project splits, it removes the contributing records that no longer match from that golden record, the same way [unmerging records](/master/deduplication/manage-groups-of-duplicates#unmerge-records) does - the removed records are reprocessed and, if their own data still ties them together, reappear as their own golden record. Golden records it evaluates but doesn't split are left completely unchanged.

## Organize Split projects into folders

You can use folders to organize Split projects. Folders and Split projects appear together in the same list, similar to files and folders in a file explorer, the same way as [streams](/publish/streams/manage-streams#organize-streams-into-folders). Split projects that aren't in a folder appear in the root list, below any folders.

Split projects share their folders with deduplication projects: a folder created in either list appears in both, and each list shows only its own projects inside it.

![The Split projects list showing the Q4 reviews folder at the top, followed by Split projects that are not in a folder]({{ "/assets/images/management/deduplication/organize-split-projects-folders-list.png" | relative_url }})

**To create a folder**

1. In the list of Split projects, select **Create** > **Add folder**.

1. Enter a folder name, and then select **Save**.

The new folder appears as a row in the list.

**To move a Split project into a folder**

- Drag the project's name and drop it onto the folder row. The folder row is highlighted while the project is over it. When you drop it, a **Folder updated** message appears and the project leaves the root list.

    ![The Split projects list after the Legacy CRM split project was dropped onto the Q4 reviews folder row, with a Folder updated message]({{ "/assets/images/management/deduplication/organize-split-projects-drag-to-folder.png" | relative_url }})

    You can also select the folder icon on the project's row, select a folder, and then select **Save**.

**To view the Split projects in a folder**

- In the list of Split projects, select the folder.

    ![The contents of the Q4 reviews folder, with a Split projects to Q4 reviews breadcrumb above the list of its projects]({{ "/assets/images/management/deduplication/organize-split-projects-inside-folder-breadcrumb.png" | relative_url }})

    The breadcrumb at the top of the list shows **Split projects > <folder name>**. Select **Split projects** in the breadcrumb to return to the root list.

**To take a Split project out of its folder**

- While viewing the folder's contents, drag the project's name and drop it onto the breadcrumb. The project returns to the root list.

Moving a project into or out of a folder only changes where it's listed. It doesn't change the project's rules, its runs, or any golden records.
