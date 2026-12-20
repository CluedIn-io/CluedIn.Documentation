---
layout: cluedin
title: Configure approval levels and combine approval rules
parent: Rules
grand_parent: Govern & improve
nav_order: 130
permalink: /govern/rules/approval-levels-and-combined-rules
content_type: how-to
summary: Require all approvers or a number of approvers on a level, run levels in parallel, and combine several matching approval rules into one approval request.
tags: ["rules", "approval"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An approval rule's **Require Approval** action holds a change to a golden record until its approvers decide it. The action has one or more **levels**, and by default each level is decided by one approver, one level after another. In this article, you will learn how to:

- require **all** of a level's approvers, or a **number** of them, instead of one;
- let levels run **in parallel**, so different groups review a change at the same time;
- **combine** several approval rules that match the same change into one approval request.

None of these options is on by default. A rule you don't change keeps working exactly as before.

## Choose how many approvals a level needs

Each level of the **Require Approval** action has an **Approvals needed** setting:

| Setting | The level is complete when |
|--|--|
| **Any one approver** (default) | One of the level's approvers approves. |
| **All approvers** | Every approver *entry* of the level approves. Each named user is one entry, each named role is one entry that any one member of the role can satisfy, and the user in the level's **Approver Field** is one entry. |
| **A number of approvers** | The set **Number of approvals** of different approvers approve. |

**To change how many approvals a level needs**

1. Open the approval rule, and then open its **Require Approval** action.

1. In the level you want to change, select an option in **Approvals needed**.

1. If you selected **A number of approvers**, enter the **Number of approvals**.

1. Save the rule.

Some things to know:

- The person who requested the change can never approve it, on any level. An entry only the requester could satisfy is left out of an **All approvers** level, and an **A number of approvers** level never needs more approvals than it has approvers. A level that would have no approver at all falls back to the usual approvers (vocabulary owners, then data and tenant administrators), as before.
- One person counts once per level. Someone who is both a named user and a member of a named role satisfies one entry, not two, and nobody can approve the same level twice.
- A rejection by any approver still rejects the whole request at once.
- Approvers who have already approved a level, and approvers who can't move it any further, no longer see the request in their list of approvals to make.

## Run levels in parallel

Turn on **Runs in parallel with the previous level** on a level (from the second level on) to ask its approvers at the same time as those of the level before it. Consecutive levels with this option form a *parallel group*:

- All levels of the group are waiting for approval at the same time, and their approvers are told together.
- The group is complete when every level in it is complete. Then the next level that doesn't run in parallel starts.

For example, with levels **1 Data steward**, **2 Legal** (in parallel with the previous level) and **3 Finance**, the data steward and legal review the change at the same time, and finance is asked once both have approved.

An approver who belongs to more than one level of a parallel group approves each of those levels with one decision.

## Follow the progress of a request

On an approval request, the **Approval levels** section shows each level with its progress, for example *Level 2: 2 of 3 approved*, and marks the levels waiting for approval now and the ones that are complete. The decision history lists every individual approval, not only the one that completed a level.

## Combine matching approval rules

Normally, for each changed field, the **first** approval rule that matches the change decides: later matching rules don't apply. To have several rules apply to the same change, select **Combine with other matching approval rules** on their **Require Approval** actions.

When the first matching rule for a changed field has this option on, every later matching **Require Approval** action of another rule that *also* has it on applies as well:

- Their levels are added one after another, in rule order, to the levels of the first rule, so the change is decided by one approval request that goes through all of them.
- The request records every rule it was held under, and each rule's approval notifications are sent when the request is approved.
- A rule without the option is never combined into another rule's request, and an **Exempt From Approval** action that is the first match still exempts the change.

The approval preview on the record page shows the rules a change would be combined with, and the record's approval rules indicator marks the rules that combine with others. An approval request held under several rules lists them as **Held under rules**.

## Related

- [Approval delegation (out of office)](/govern/rules/approval-delegation)
- [Rules reference](/govern/rules/rules-reference)
