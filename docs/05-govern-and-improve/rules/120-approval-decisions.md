---
layout: cluedin
title: Decide, return and withdraw approval requests
parent: Rules
grand_parent: Govern & improve
nav_order: 120
permalink: /govern/rules/approval-decisions
content_type: how-to
summary: Approve part of a held change, ask the requester for changes, send a request back a level, withdraw your own request, and approve or reject many requests at once.
tags: ["rules", "approval"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An approval rule's **Require Approval** action holds a change to a golden record as an approval request until its approvers decide it. Besides approving or rejecting a request as a whole, an approver can approve only some of its fields, ask the requester to change it, or send it back to the previous approval level. A requester can withdraw a request they no longer want, and an approver can decide many requests at once.

## Prerequisites

- An approval rule with a **Require Approval** action, and at least one change it holds. See [Create a rule](/govern/rules/create-rule).
- To decide a request, you must be one of the approvers it is currently waiting on, and not the user who requested the change. You also need view access to every field the request changes.
- To withdraw a request, you must be the user who requested it, or an administrator.

## How the decisions behave

These rules decide what each decision does. They are the same whichever page you decide a request from.

| Decision | Who | Allowed when | What happens |
|---|---|---|---|
| **Approve some fields** | An approver | The request changes individual fields (not a whole record) and has at least two fields | The fields you keep are approved at this level: they move to the next level, or are applied if this was the last level. The fields you reject are not applied, and your reason is recorded on them. |
| **Request changes** | An approver | Always, for an open request to change a record | The request gets the status **Changes requested** and waits on its requester. No approver can approve, reject or otherwise decide it until the requester resubmits it. |
| **Send back** | An approver | The request is past its first approval level | The request returns to the previous level, whose approvers decide it again. |
| **Resubmit** | The requester | The request has the status **Changes requested** | The requester edits the proposed values. The request restarts at its first level, and its approvers are worked out again from the rule's levels as they were when the change was held. |
| **Withdraw** | The requester, or an administrator | The request is open, including while changes are requested | The request closes with the status **Withdrawn**. Nothing is applied. |

Every decision is kept in the request's history, in the order it was made, with who made it, when, and the reason or comment. A partial decision appears as two entries at the same level: the rejected fields with the reason, then the approval of the rest.

A request that holds a **whole record** (for example, a full record submitted through an ingestion endpoint) is approved or rejected as a whole. Approving some of its fields is refused with a message saying so.

The same checks apply as to approving and rejecting: you cannot decide your own request, you cannot decide a request whose fields you cannot see, and a field whose value on the record changed since the request was made (a stale field) must be confirmed before you approve it. A partial decision only asks you to confirm the stale fields you approve, not the ones you reject.

## Approve some fields and reject the rest

1. Open the approval request from your assigned approval requests.
1. Select **Approve some fields**.
1. Select the fields to reject. Leave at least one field unselected.
1. Enter the reason for rejecting them. The requester sees it. Optionally, add a comment on the fields you approve.
1. Confirm.

## Ask the requester for changes

1. Open the approval request.
1. Select **Request changes**.
1. Enter what the requester should change, and confirm.

The requester can then open the request from their own requests, select **Edit and resubmit**, change the proposed values, optionally add a comment for the approvers, and resubmit it. Only the fields the request already changes can be edited; to change another field, make a new change to the record. A field set back to the record's current value is dropped from the request, as it no longer changes anything.

Editing all of the request's fields again on the record page, while the request waits on changes, also resubmits it.

## Send a request back to the previous level

1. Open the approval request. It must be waiting on its second level or later.
1. Select **Send back**.
1. Enter why, and confirm.

## Withdraw a request

1. Open the request from your own requests, or from the pending changes shown on the record.
1. Select **Withdraw**, optionally add a comment for the approvers, and confirm.

## Approve or reject many requests at once

1. In your assigned approval requests, select the requests to decide, or choose to decide every request in the list.
1. Select **Approve** or **Reject**. To reject, enter one reason, which is used for every request.
1. Review the summary.

Each request gets exactly the checks it would get if you decided it alone. A request that fails one is **skipped**, not decided, and the summary says why: you requested it, you cannot see one of its fields, one of its fields is stale, you are not one of its current approvers, it waits on changes from its requester, or it was already decided. Stale requests are skipped unless you confirm stale fields for the whole run.

Up to 25 requests are decided straight away. A larger selection, up to 5,000 requests, is decided in the background in batches of 25, and the summary shows its progress until it finishes.

## Notifications

| Event | Who is told | How |
|---|---|---|
| A request is rejected, some of its fields are rejected, changes are requested, or it is sent back | The requester | An in-app notification, and an email naming the rule, the record, the fields with their proposed values, and the reason |
| A request is sent back | The approvers of the previous level | The usual approval request notification |
| A request is resubmitted | The approvers of its first level | The usual approval request notification |
| A request is withdrawn | Its current approvers, and the requester if an administrator withdrew it | An in-app notification |

A **Send Email Notification** action in the approval rule sends its email when a held change is approved. Turn on its **Also Notify On Rejection** option to also send it when an approver rejects the change, rejects some of its fields, requests changes or sends it back. The email lists the changes concerned and the reason. Existing actions keep emailing on approval only.

A withdrawn request also raises the **WithdrawApprovalTaskEvent** event, the same way a rejected request raises **RejectApprovalTaskEvent**, so a webhook or workflow can react to it.

## Verify the result

- The request's status shows **Changes requested**, **Withdrawn**, **Approved** or **Rejected**, and its history lists the decision with its reason or comment.
- After a partial decision, the request lists only the approved fields. Once it is approved at its last level, only those are applied to the record.
- After a bulk decision, the summary counts the requests approved, moved on to their next level, rejected, skipped and failed, with a message for each skipped or failed one.

## What this changes

Approving at the last level, including through a partial or bulk decision, changes the golden record. A rejected field, a withdrawn request, a request that waits on changes and a request sent back change nothing on the record. None of the decisions can be undone; a requester whose change was rejected or withdrawn can make it again.

## If something goes wrong

| Message | Meaning | What to do |
|---|---|---|
| *This request changes a whole record...* | The request holds a whole record, so its fields cannot be decided apart. | Approve or reject it as a whole. |
| *This request is waiting on changes from its requester...* | Changes were requested. | Wait for the requester to resubmit, or ask them to withdraw it. |
| *This request is at its first approval level...* | There is no level to send it back to. | Request changes, or reject it. |
| *Every proposed value now equals the record's own value...* | Resubmitting would change nothing. | Withdraw the request. |
| *Only the user who requested the change, or an administrator, can withdraw it.* | You are neither. | Ask the requester or an administrator. |
