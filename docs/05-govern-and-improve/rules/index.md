---
layout: cluedin
title: Rules
parent: Govern & improve
nav_order: 40
has_children: true
permalink: /govern/rules
content_type: landing
summary: "Rules apply logic to your data automatically: change a value, add a tag, block a change."
list_children: false
redirect_from: ["/management/rules", "/developer/rules", "/governance/data-policies", "/kb/cel"]
source_path: docs/080-management/010-rules.md
tags: ["management","rules"]
---

Rules enable you to establish business logic for managing your records within CluedIn. In this section, you will learn how to automate data transformation, capture data quality issues, and determine operational values with the help of different types of rules.

A rule consists of a filter and one or more associated actions. Filter tells CluedIn what records should be affected by the rule's action. The following diagram shows the basic steps of creating a rule in CluedIn.

![Animation: how to set up rules in CluedIn in four steps: add a filter, add an action, activate the rule, and reprocess records]({{ "/assets/images/management/rules/rules-1.gif" | relative_url }})

This section covers the following areas:

- [Rule types](/govern/rules/rule-types) – explore different types of rules to learn which one would be best for your specific needs.

- [Creating a rule](/govern/rules/create-rule) – learn how to create a rule and apply it to the records.

- [Managing rules](/govern/rules/manage-rules) – learn how to edit, deactivate, and delete a rule, as well how these actions affect your records.

- [Reference information about rule's actions](/govern/rules/rules-reference) – find information about the actions associated with each type of rule.

- [Setting deadlines for approval requests](/govern/rules/approval-deadlines) – make held changes overdue, remind and escalate to approvers, and expire requests nobody decides.

- [Reviewing the approval report](/govern/rules/approval-report) – see how fast approval requests are decided, and where they wait.

- [Approval for record operations](/govern/rules/approval-for-record-operations) – require approval to create, delete or merge records, or to change their relationships, not only to edit field values.

- [Configuring approval levels and combining approval rules](/govern/rules/approval-levels-and-combined-rules) – require any, all or a number of approvers on a level, run levels in parallel, and combine the levels of several matching rules.

- [Deciding, returning and withdrawing approval requests](/govern/rules/approval-decisions) – approve some fields and reject others, ask the requester for changes, send a request back a level, withdraw a request, and decide many requests at once.

- [Delegating approvals while you are out of office](/govern/rules/approval-delegation) – let a colleague decide your approval requests for a period.

