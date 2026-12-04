---
layout: cluedin
title: ServiceNow connector
parent: Export targets
grand_parent: Publish & consume
nav_order: 107
permalink: /publish/export-targets/servicenow-connector
content_type: reference
last_modified: 2026-12-04
---

The ServiceNow connector creates tickets in ServiceNow (incidents by default) for two kinds of things:

- **Golden records from a stream**, for example records that fail a data quality rule. Records are grouped into summary tickets, with a CSV attachment holding all the details. Each stream, or each record's own data, decides which group gets the ticket and who must approve it.
- **CluedIn organization events**, for example a failed processing workflow or a changed rule. No stream is needed for these.

When a ticket with approvals is approved or rejected in ServiceNow, the decision is written back to the golden records in CluedIn.

**Prerequisites**

- The `CluedIn.Connector.ServiceNow` package is installed through the Helm `components.packages` setting, on every CluedIn server pod.
- A ServiceNow integration user with the `itil` role (it creates and updates tickets, adds attachments and reads approvals).
- For OAuth: an OAuth application in **System OAuth** > **Application Registry**, which gives you a client ID and secret. Without them, the connector uses Basic authentication.
- For approvals: the CluedIn approval engine installed once on the ServiceNow instance. It ships with the connector (`servicenow/install-approvals.py`) and adds two fields on `task`, a script include and two business rules. Without it, tickets are still created, but no approvals are requested.

## Configure the export target

The export target says where tickets go and holds the defaults that streams fall back to.

1. On the navigation pane, go to **Consume** > **Export Targets**. Then, select **Add Export Target**.

1. On the **Choose Target** tab, select **ServiceNow Connector**. Then, select **Next**.

1. On the **Configure** tab, enter the connection details:

    - **Instance URL** – for example, `https://dev12345.service-now.com`.
    - **OAuth Client ID** and **OAuth Client Secret** – leave them empty to use Basic authentication.
    - **Integration user** and **Integration user password** – leave them empty if you use the OAuth client credentials grant.
    - **Ticket table** – the ServiceNow table the tickets are created in. The default is `incident`; any table that extends `task` works.

1. Fill in the defaults. A stream that leaves a setting empty uses these.

    - **Default assignment group** and **Default caller** – a name or a sys_id.
    - **Default category** and **Default ticket title prefix**.
    - **Golden record link template** – a URL with an `{id}` placeholder, for example `https://<organization>.<your CluedIn host>/entity/{id}`. Each record in the ticket then links to its golden record in CluedIn.

1. Optionally, set up [organization event routing](#route-organization-events) and leave **Record approval decisions in CluedIn** selected (see [Approval decisions in CluedIn](#approval-decisions-in-cluedin)).

1. Test the connection, and then select **Add**. Test connection also checks the default group, caller and every event routing line against ServiceNow.

## Send stream records to ServiceNow

1. Create a stream that filters the golden records that should raise a ticket, for example the records that fail a rule.
1. Choose the ServiceNow export target and the **Event Stream** mode, and select the properties you want in the CSV.
1. Answer the stream's questions:

    - **What raises a ticket?** Records entering the stream (**Created**), changes to records already in it (**Updated**), and records leaving it (**Left**). If none is selected, only Created applies. Updated fires for every new version of a golden record, so it can be noisy. A record that leaves the stream never opens a ticket of its own: it is reported as *Resolved* on the ticket it was on, while that ticket is open (up to a day). You can also raise a ticket when the stream finishes a run, changes state, or is reprocessed. Those tickets go to the stream's group, without approval.
    - **Who handles it?** **Assignment group**, **Caller**, **Urgency (1-3)**, **Impact (1-3)** and **Category**.
    - **Who approves it?** **Approval level 1**, **2** and **3**. See [Approvals](#approvals).
    - **When is it sent?** Live, or **Send on a schedule** with a cron schedule in UTC.

1. Optionally, select **Show advanced settings** to set a ticket title prefix, golden record link, additional ticket fields (JSON), a **Ticket message** for the top of every new ticket (placeholders `{count}` and `{subject}`), and the record routing options described below.
1. Start the stream.

![Routing settings of a stream]({{ "/assets/images/consume/export-targets/servicenow-stream-routing.png" | relative_url }})

When the stream is saved, the connector checks the group, caller, approvers and schedule against ServiceNow. A problem, such as *Approval level 1: no group or user named 'Finanse Stewards'*, is shown in the stream's **Stream log** as *Error setting up Connector*.

### Delivery

- **Live.** Records are sent in batches of up to 50, or after 10 seconds without new records. Batches that arrive within the **Live grouping window** (default 30 minutes) go to the same ticket as work notes, and each batch adds a CSV.
- **Scheduled.** One digest ticket per route and run. A record that changed several times appears once, with its latest values.

## Route each record by its own data

A stream can let each record decide its own routing. In the stream's mapping, map a property to one of these **export target property names**:

| Export target property name | Value | Overrides |
|---|---|---|
| `snAssignmentGroup` | Group name or sys_id | The stream's **Assignment group** |
| `snApprovalLevel1`, `snApprovalLevel2`, `snApprovalLevel3` | An approver, same syntax as the approval settings | The stream's approval levels (the whole chain) |
| `snCaller` | User name or sys_id | The stream's **Caller** |
| `snUrgency`, `snImpact` | 1-3. With several records in one ticket, the most urgent value wins | The stream's urgency or impact |
| `snCategory` | Choice value | The stream's **Category** |

These values are routing, not data: they are left out of the CSV and shown on the ticket's *Routing* line. A typical source is a rule, for example *if `organization.country` is in DACH, set `governance.stewardGroup` to `DACH Data Stewards`*, with `governance.stewardGroup` mapped to `snAssignmentGroup`. Business users then change the routing in the rule builder, without touching the connector.

- **Precedence**, for each field: the record's value, then the stream setting, then the export target default.
- **One ticket per route.** Records with the same group and approval chain share a ticket.
- **An invalid value never loses the record.** For example, if a group name is misspelled, the record falls back to the stream setting, and the ticket gets a note such as *Routing notes: unknown group 'Finanse Stewards' (2 records)*.
- **Maximum routes per window or run** (default 20) protects against a mapping that gives every record its own route. Beyond it, records use the stream's route, with a note.
- **Ignore routing values on the records** turns record routing off for the stream.

Every ticket's description shows how it was routed, for example:

```
Routing: Group: Finance Data Stewards (record value: snAssignmentGroup) · Approval: 2 levels (stream setting): 1. group Finance Data Stewards (any member approves) -> 2. group Treasury (all members must approve)
```

## Approvals

A ticket can need up to three approval levels, asked one after the other. Each level is written as one of the following:

| Value | Meaning |
|---|---|
| `Finance Data Stewards` | A group with that name, or else a user with that user name. |
| `group: Treasury` or `user: abel.tuter` | Only a group, or only a user. |
| `... \| all` | Every member of the group must approve. Without it, one member's approval is enough. |

Fill the levels in order: level 2 needs level 1.

ServiceNow runs the approvals with its standard approval records, so the usual approval list, email approvals, delegation and history all work. Level 2 is only requested after level 1 is approved. Any rejection stops the chain and sets the ticket's **Approval** to *Rejected*. The connector itself never sets **Approval**.

![Approvers requested for level 1 of a ticket]({{ "/assets/images/consume/export-targets/servicenow-approvers.png" | relative_url }})

Records that are added to a ticket after it was approved are listed in an *Added after approval* work note. They were not part of the approved set, and the approval is not restarted.

## Approval decisions in CluedIn

With **Record approval decisions in CluedIn** selected (the default), the connector checks ServiceNow every 2 minutes for stream tickets that were approved or rejected. ServiceNow never has to connect to CluedIn. For each such ticket, the connector writes the decision to every golden record on the ticket:

| Property | Value |
|---|---|
| `servicenow.approvalStatus` | `approved` or `rejected` |
| `servicenow.approvalTicket` | The ticket number, for example `INC0010028` |
| `servicenow.approvalTicketUrl` | A link to the ticket |
| `servicenow.approvalDecidedBy` | The approver (one per level when there are several levels) |
| `servicenow.approvalDecidedAt` | When the final decision was made (UTC) |
| `servicenow.approvalComment` | The approver's latest comment |

The golden record also gets the tag `servicenow:<approved|rejected>:<ticket number>`. A rule, a stream filter or a clean project can then act on the decision. The connector marks the ticket as recorded and adds a work note, so each decision is recorded once. Records that were added after the decision, or that left the stream before it, are not marked.

![The approval decision on a golden record]({{ "/assets/images/consume/export-targets/servicenow-approval-decision.png" | relative_url }})

- The properties show as unknown keys until you create a vocabulary with the key prefix `servicenow`. Create one to give them a display name and a data type.
- If the stream also raises tickets for **Updated** records, the recorded decision is itself a change and raises a new ticket. For approval streams, keep Updated off, or filter the stream on `servicenow.approvalStatus` having no value.
- Decisions on organization event tickets stay in ServiceNow, because those tickets aren't about golden records.

## Route organization events

Events that belong to no stream are routed on the export target, in **Organization event routing**, with one line per route:

```
<events> [-> <assignment group>] [; approve: <level 1>] [; approve: <level 2>] [; approve: <level 3>] [; message: <text>]
```

For example:

```
# lines starting with # are comments
processingFailures, -StatusChanged -> CluedIn Platform Ops
Rules, Vocabulary keys, -RuleState -> CluedIn Data Architects ; approve: Architecture Board ; message: Rule change in CluedIn ({event}). Please check that it was approved.
WorkflowFailed -> CluedIn Platform Ops ; approve: group: Platform Leads | all
```

- **Events** can be event names (`RuleCreated`), wildcards (`Workflow*`), the group names or ids from the table below, or `*` for all events. To leave an event out, prefix it with a minus sign, for example `-RuleState`.
- **The group, approvals and message are optional.** An empty group uses the **Default assignment group**. The message goes at the top of every new ticket of that line. It supports the placeholders `{count}`, `{subject}` and `{event}`.
- **Each matching line raises its own ticket.** In live mode, you get one ticket per event type and line, and later events within 30 minutes are added as work notes. To get one digest ticket per line and run instead, select **Send organization events on a schedule**.
- **Test connection checks every line**, and reports each problem with its line number: events that match nothing, unknown groups or approvers, and syntax errors. It also gives hints, such as an event selected on two lines.
- Changes take effect within 60 seconds.

Stream events, such as a stream finishing a run, are better selected on the stream itself, so that the ticket goes to that stream's group.

![Organization event routing on the export target]({{ "/assets/images/consume/export-targets/servicenow-event-routing.png" | relative_url }})

| Group (name or id) | What it catches |
|---|---|
| Processing failures (`processingFailures`) | A processing workflow failed or was interrupted, or the platform health status changed. |
| Processing jobs (`processingJobs`) | Long-running processing started or finished: workflows, stream reprocessing, reindexing. This group creates many events. |
| Streams and export targets (`streams`) | A stream was added, changed, removed, started or stopped, or became idle; an export target was registered or changed. |
| Rules (`rules`) | A rule was created, changed, deleted, activated or deactivated. |
| Data model (`dataModel`) | Vocabularies, vocabulary keys or business domains were added, changed, renamed or deleted. |
| Data sources, cleaning and Mesh (`dataPreparation`) | Data sources and clean projects changed; Mesh operations were created or triggered. |
| Users, access and settings (`access`) | Users, roles, permissions, single sign-on, API tokens or organization settings changed. |
| Approvals and tasks (`approvals`) | Approval items and approval or role-request tasks; user tasks. |
| Glossary (`glossary`) | Glossary categories and terms were added, changed or deleted. |
| AI agents (`ai`) | AI agents, jobs, job runs and endpoints were added, changed or deleted. |

## Upgrade from version 1.1

- **Event groups become routing lines.** An export target saved with the version 1.1 event checkboxes keeps working. Each selected group becomes a routing line without a group, so it uses the default assignment group as before, and keeps its ticket message. The excluded events are added to every line. The converted lines appear in **Organization event routing** and are saved the next time you save the export target.
- **Ticket settings** that version 1.1 had on the export target (urgency, impact, live grouping window, additional fields, ticket message) still apply to streams that don't set them.
- Tickets left open by version 1.1 are not continued. The next batch opens a new ticket.

## Several CluedIn pods

Every ticket carries a `correlation_id`. Pods, including pods that have restarted, find the open ticket through it and add to that ticket. If two pods create the first ticket at the same moment, the pod with the later ticket moves its records to the earlier ticket. It then cancels its own ticket and adds a "Duplicate of INC…" work note. For this, the integration user must be allowed to set an incident's state to Canceled. Approval decisions are recorded by one pod only.
