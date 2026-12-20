---
layout: cluedin
title: Review the approval report
parent: Rules
grand_parent: Govern & improve
nav_order: 110
permalink: /govern/rules/approval-report
content_type: how-to
summary: See per approval rule, level and approver how many requests were decided, how fast, and how many are waiting or overdue.
tags: ["rules", "approval"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The approval report shows how the approval rules perform: how many change requests were decided, how long a decision took, and where requests are waiting now. Use it to find the rules, levels and approvers that slow approval down.

## Open the approval report

1. On the navigation pane, go to **Govern** > **Rules**, and then open the **Approval rules** tab.

1. Above the list of rules, select **Approval report**.

1. Choose the period: **Last 7 days**, **Last 30 days** or **Last 90 days**.

The report has three tables:

- **By rule** – one row per approval rule, plus an **All rules** row when there is more than one. The time to a decision runs from the request to its final approval or rejection.
- **By level** – one row per level of each rule. The time to a decision runs from the moment a request reached that level to the moment that level was decided.
- **By approver** – one row per approver, with the levels they decided and the requests waiting for them now. Requests rejected because they expired are shown as **Expired (no decision)**.

## Columns

| Column | Meaning |
|---|---|
| **Decided** | Requests (or levels, for the level and approver tables) decided in the period. |
| **Approved**, **Rejected** | How those decisions went. |
| **Median hours**, **P90 hours** | The median and the 90th percentile of the time to a decision, in hours. Nine in ten decisions took no longer than the P90. |
| **Open now** | Requests waiting now, whenever they were made. |
| **Overdue now** | Open requests past the due time of their current level. Only requests held under an action with [deadlines](/govern/rules/approval-deadlines) can be overdue. |
| **Oldest open (hours)** | How long the oldest open request has waited: since it was made in the rule table, since it reached its current level in the level and approver tables. |

Requests held before the approval report was available are shown under **(rule not recorded)**, because the rule they were held under was not stored with them.

## Get the report through the API

The same figures are available from the GraphQL API, for example:

```graphql
query {
  workflow {
    approvalMetrics(from: "2026-12-01T00:00:00Z", to: "2027-01-01T00:00:00Z") {
      byRule { ruleName decided approved rejected medianHoursToDecision p90HoursToDecision open overdue oldestOpenHours }
      byLevel { ruleName levelIndex decided medianHoursToDecision open overdue }
      byApprover { approver { username } decided medianHoursToDecision open overdue }
    }
  }
}
```

`from` defaults to 30 days before `to`, and `to` defaults to now. `levelIndex` counts from 0.
