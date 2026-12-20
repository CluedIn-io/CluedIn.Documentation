---
layout: cluedin
title: Approval for record operations
parent: Rules
grand_parent: Govern & improve
nav_order: 45
permalink: /govern/rules/approval-for-record-operations
content_type: how-to
tags: ["rules", "approval"]
last_modified: 2026-12-20
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An approval rule's **Require Approval** action holds changes to golden records until approvers accept them. By default, it holds edits of field values only. With the **Applies to** option, the same action can also hold the creation of a new golden record, the deletion of a golden record, a manual merge of golden records, and added or removed relationships. In this article, you will learn how to choose the operations an approval rule applies to, and what happens to each operation while it waits for approval.

## Prerequisites

- An approval rule with a **Require Approval** or **Exempt from Approval** action. You need access to the rule to change it, as described in [Manage rules](/govern/rules/manage-rules).

## Choose the operations an approval rule applies to

**To choose the operations**

1. Open the approval rule, and then open its **Require Approval** or **Exempt from Approval** action.

1. In the **Applies to** section, select one or more of the following operations:

    - **Edit field values** – a change to a value of a golden record. This is the default: an action where you select nothing applies to field edits only, exactly as before the option existed.

    - **Create record** – a new golden record.

    - **Delete record** – the deletion of a golden record.

    - **Merge records** – a manual merge of golden records.

    - **Relationship changes** – a relationship added to or removed from a golden record.

1. If you selected **Relationship changes**, optionally select one or more **Relationship types** (for example, `/WorksFor`). When you select none, the action applies to relationships of any type.

1. Save the rule.

The rule's filter, its requester conditions (users and roles) and its approvers work the same for every operation. Levels, approve, reject and force work the same, too.

| Operation | What the rule's filter is checked against | How the key conditions are used |
|---|---|---|
| Edit field values | The record before and after the change | The changed keys must be among the selected keys. |
| Create record | The new record as it would be | The new record must have a value for one of the selected keys. |
| Delete record | The record to delete | The record must have a value for one of the selected keys. |
| Merge records | Every record of the merge | **Require Approval**: any record of the merge. **Exempt from Approval**: all records of the merge. |
| Relationship changes | Not used | Not used; only the relationship types and the requester conditions are. |

When an action has no key conditions, it applies to the operation for every record its filter matches. As for field edits, the first action that applies decides, in rule order.

## Verify the result

The **Approval** preview of an approval rule and the approval indicator on a golden record list the operations each rule applies to. When a user creates, deletes, merges or relinks a record that a rule covers, CluedIn tells them the change was sent for approval, and an approval task appears in **My Tasks** for the approvers.

## What this changes

All operations are held as approval tasks, listed with field edits in **My Tasks**, and included in the approvers' notifications and digest. The task shows what it proposes, for example *Create record Acme*, *Delete record Acme*, *Merge Acme Ltd, ACME into Acme* or *Add relationship /WorksFor to Contoso*.

- **Create record** – the whole new record is held as one task, with its values. Approving the task processes the record as it was submitted. A record counts as new when no golden record has any of its identifiers. A record that would only merge into an existing one through a matching rule is not predicted, and is treated as new.

- **Delete record** – the record is kept until the task is approved; approving it deletes the record on behalf of the user who requested the deletion. When you delete several records at once, only those that need approval are held; the others are deleted straight away.

- **Merge records** – the merge, with the values you chose for the merged record, is held. Approving the task carries out the merge on behalf of the user who requested it.

- **Relationship changes** – only the added or removed relationships are held. Any field edits in the same change go through, or are held, on their own.

## Limitations

- Only changes made by a CluedIn user are held, as with field edits. Records ingested without a user, for example through an ingestion endpoint, are not held.

- Merges done by a deduplication project are not held: the project already has its own review of each group before the merge.

- Removing the records of a data source (deleting by source) is not held: it is an administrative bulk operation on data parts rather than the deletion of a golden record.

- For relationships, only those the record points to (outgoing relationships) are checked. A full record submitted without a relationship it had is not treated as removing it.
