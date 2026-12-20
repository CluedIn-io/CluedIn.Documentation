---
layout: cluedin
title: Set deadlines for approval requests
parent: Rules
grand_parent: Govern & improve
nav_order: 100
permalink: /govern/rules/approval-deadlines
content_type: how-to
summary: Make held changes overdue after a set time, remind approvers, escalate to extra approvers, and reject requests nobody decides.
tags: ["rules", "approval"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An approval rule's **Require Approval** action holds a change to a golden record until its approvers decide it. By default a held change waits as long as it takes. With the optional **Deadlines** settings of the action, you can:

- show a request as **overdue** after a number of hours;
- **remind** the approvers at a set interval until they decide;
- **escalate** a request that waits too long to extra approvers;
- **expire** a request nobody decides, either rejecting it or leaving it open.

The deadlines apply to every request the action holds: field changes, and new records, deletions, merges and relationship changes alike.

Every clock runs **per approval level**. It starts when a request reaches a level, and starts again from zero when the request moves to its next level. Reminders and escalation always go to the approvers of the level the request is waiting on.

## Set the deadlines of a Require Approval action

1. Open the approval rule, and then open its **Require Approval** action.

1. In the **Deadlines** section, fill in the settings you need. Each one is optional; leave a field blank to turn it off. Hours can be fractions, such as `0.5` for 30 minutes.

    | Setting | What it does |
    |---|---|
    | **Due after (hours)** | The request shows an **Overdue** badge once its current level has waited this long. Until then it shows when it is due. |
    | **Remind every (hours)** | The approvers of the current level get a reminder, in CluedIn and by email, at this interval until they decide. The first reminder is sent one interval after the level started. |
    | **Escalate after (hours)** | Once the current level has waited this long, the **Escalation approvers** are added as extra approvers of that level and notified, in CluedIn and by email. They can then approve or reject the request. On a level that needs all or a number of its approvers, an escalation approver's approval completes the level by itself. A request is escalated at most once per level, and the escalation approvers are not carried over to the next level. |
    | **Escalation approvers** | The users and roles to escalate to, chosen with the same picker as the approvers of a level. The requester is never added, even when they are one of them. |
    | **Expire after (hours)** and **On expiry** | What happens once the current level has waited this long without a decision. **Reject the request** rejects it with the reason *Expired after N hours*, exactly as if an approver had rejected it, and tells the requester. **Do nothing** leaves it open. |

1. Save the action, and then save the rule.

The deadlines are copied onto each request when the change is held, like the approval levels. Editing the rule later changes only the requests held after the edit; requests that are already waiting keep the deadlines they were held with.

Requests held under an action with none of these settings behave exactly as before.

{:.important}
Deadlines are checked about once a minute, so a reminder, an escalation or an expiry can happen up to a minute after it is due.

## See the deadline of a request

In **Change requests to review** and in the request details, a request with deadlines shows:

- **Due** with the time left, or **Overdue** once that time has passed;
- **Escalated** once it was escalated at its current level.

Hover over the badges to see the exact due time, the next reminder, when it was escalated, and when it will be rejected if nobody decides it.

## Related

- [Approval report](/govern/rules/approval-report) – see how fast approval requests are decided, and where they wait.
- [Manage approval requests](/govern/workflows/manage-approval-requests)
