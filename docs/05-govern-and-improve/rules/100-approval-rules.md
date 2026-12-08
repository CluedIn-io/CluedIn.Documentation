---
layout: cluedin
title: Approval rules
parent: Rules
grand_parent: Govern & improve
nav_order: 100
permalink: /govern/rules/approval-rules
content_type: how-to
tags: ["management", "rules", "approval"]
last_modified: 2026-12-03
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An **approval rule** decides which edits to golden records must be approved before they are applied. When a user changes a field that an approval rule covers, the change is held. Approvers review it, and it is applied only once every approval level has approved it.

Approval rules are listed under **Management** > **Rule builder** > **Approval rules**.

## Create an approval rule from a template

1. On the **Approval rules** page, select **Create** > **Create from template**.

1. Enter a **Name** and, optionally, a **Folder**.

1. Select a **Template**:

    - **Require approval** – holds changes to the vocabulary keys you choose.
    - **Require approval and notify** – holds changes to the vocabulary keys you choose, and sends an email to the recipients you choose once the change is approved.
    - **Require approval for any change on this Business Domain** – holds every change to any field of a golden record in the **Business domain** you choose.
    - **Exempt from approval** – lets changes to the vocabulary keys you choose through without approval.

1. Fill in the fields the template needs (vocabulary keys or business domain, approvers, recipients), and then select **Create**.

    ![Create from template with the "Require approval for any change on this Business Domain" template and the Organization business domain selected]({{ "/assets/images/management/rules/approval-rules/template-business-domain.png" | relative_url }})

1. Review the rule, and then activate it.

## Preview what an approval rule does

Approval rules apply when a record is edited, so the rule preview doesn't simulate them record by record. Instead, the **Action preview** tab lists each action of the rule, when it runs, and what it does:

- **When a change is made** – for example, **Require Approval** holds the change and lists the approvers of each level.
- **When approval completes** – for example, **Send Email** is sent once the change is approved, or once an administrator forces it through.
- **While the change is held** – for example, a webhook notification about held changes.

If the rule has no actions, the tab says that nothing runs when a change is made or approved.

![The rule preview of an approval rule, with Require Approval running when a change is made, holding the change for approval by the level 1 approver]({{ "/assets/images/management/rules/approval-rules/approval-action-preview.png" | relative_url }})

## Test an approval rule

On the **Tests** tab of an approval rule, each unit test is an edit to a record:

- **Given this record (as stored)** – the record's current field values. The rule's conditions are checked against them.
- **When these fields are changed** – each field the edit changes and its new value. Leave the value empty to clear the field. A value equal to the current one is not a change.
- **By this user (optional)** – the user who makes the change, for rules that exempt or target particular users or roles. By default, it is you.
- **Then expect** – the decision you expect for each changed field: **Requires approval**, **Exempt from approval**, or **Not decided by this rule**.

![The unit test editor of an approval rule]({{ "/assets/images/management/rules/approval-rules/approval-rule-test-editor.png" | relative_url }})

When you run the tests, each changed field shows its change, the expected and the actual decision, and whether it passed. A rule with a failing test is marked as unhealthy.

![Two approval rule tests: one passed, and one failed because Exempt from approval was expected but the change requires approval]({{ "/assets/images/management/rules/approval-rules/approval-rule-tests.png" | relative_url }})

## Records waiting for approval

As soon as you save a change that an approval rule holds, the golden record page shows a banner. You don't need to refresh the page. The banner shows:

- who requested the change and who can approve it;
- each changed field with its **Current value** and **Proposed value**.

![The approval banner on a golden record, showing that organization.industry would change from Renewable Energy to Solar Power]({{ "/assets/images/management/rules/approval-rules/held-change-banner.png" | relative_url }})

Approvers also find the change in the **Steward Inbox**. A **Record Change Approval** task shows the same proposed changes, so that the approver can approve or reject it without opening the record.

![A Record Change Approval task in the Steward Inbox, with its proposed changes]({{ "/assets/images/management/rules/approval-rules/steward-inbox-proposed-changes.png" | relative_url }})

When a request is approved, rejected, or forced through, the requester is notified. If browser notifications are turned on, select the notification to open the record.

## Force a change without approval

An administrator (a user with the **OrganizationAdmin** role) can apply a held change at once, bypassing every remaining approval level. Other users don't see this option.

1. On the approval banner of the golden record, or on the task in the **Steward Inbox**, select **Force change**.

1. Enter the **Reason** why the change can't wait for approval. The reason is required.

1. Select **Force change**.

    ![The Force change dialog with its warning and a reason]({{ "/assets/images/management/rules/approval-rules/force-change.png" | relative_url }})

The change is approved at once and applied to the record as soon as it has been processed. The approval history of the request records it as **FORCE CHANGE - approval bypassed by an administrator**, followed by the reason, and the requester is notified that an administrator bypassed the approval. Any **Send Email** action of the rule runs, as it would after an approval.

## Emails from approval rules

A **Send Email** action in an approval rule is sent only once the change has been approved at its last level, or forced through by an administrator. It is never sent while the change is waiting for approval. The email lists the approved changes, the approver's comment, if any, and a link to the record.
