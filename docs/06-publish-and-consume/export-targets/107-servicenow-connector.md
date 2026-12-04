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

- **Golden records from a stream**, for example records that fail a data quality rule. Records are grouped into one summary ticket, with a CSV attachment holding all the details.
- **CluedIn platform events**, for example a failed processing workflow or a changed rule. No stream is needed for these.

Tickets are created **live** or as a **scheduled digest**:

- **Live.** Items are sent in batches of up to 50, or after 10 seconds without new items. Batches that arrive within the live grouping window (default 30 minutes) go to the same ticket as work notes, and each batch adds a CSV.
- **Scheduled.** One digest ticket is created per run, on a cron schedule in UTC.

**Prerequisites**

- The `CluedIn.Connector.ServiceNow` package is installed through the Helm `components.packages` setting, on every CluedIn server pod.
- A ServiceNow integration user with the `itil` role (it creates and updates incidents and adds attachments).
- For OAuth: an OAuth application in **System OAuth** > **Application Registry**, which gives you a client ID and secret. Without them, the connector uses Basic authentication.

## Configure the export target

1. On the navigation pane, go to **Consume** > **Export Targets**. Then, select **Add Export Target**.

1. On the **Choose Target** tab, select **ServiceNow Connector**. Then, select **Next**.

1. On the **Configure** tab, enter the connection details:

    - **Instance URL** – for example, `https://dev12345.service-now.com`.
    - **OAuth Client ID** and **OAuth Client Secret** – leave them empty to use Basic authentication.
    - **Integration user** and **Integration user password** – leave them empty if you use the OAuth client credentials grant.
    - **Ticket table** – the ServiceNow table the tickets are created in. The default is `incident`.

1. Optionally, fill in the ticket defaults. Streams can override each of them.

    - **Ticket title prefix** – the short description becomes `<prefix>: <n> golden records from stream '<stream>'`.
    - **Assignment group** and **Caller** – a name or a sys_id.
    - **Category**, **Urgency (1-3)** and **Impact (1-3)**.
    - **Live grouping window (minutes)**.
    - **Golden record link template** – a URL with an `{id}` placeholder, for example `https://<organization>.<your CluedIn host>/entity/{id}`. Each item in the ticket then links to its golden record in CluedIn.
    - **Additional ticket fields (JSON)** – for example `{"subcategory":"general_information"}`. A choice field needs a value that exists on your instance, otherwise ServiceNow leaves it empty.
    - **Ticket message** – text shown at the top of every new ticket, for example what the assignees should do. You can use the placeholders `{count}` (the number of items in the first batch) and `{subject}` (for example, *from stream 'Invalid VAT numbers'*).

1. Test the connection to make sure it works, and then select **Add**.

## Raise tickets for platform events

To create tickets for events in CluedIn itself, open the export target, select **Raise tickets for platform events**, and then select the event groups you want tickets for. Each group's description lists the events it covers.

![ServiceNow export target with the platform event groups]({{ "/assets/images/consume/export-targets/servicenow-event-groups.png" | relative_url }})

| Group | What it catches |
|---|---|
| Processing failures | A processing workflow failed or was interrupted, or the platform health status changed. |
| Processing jobs | Long-running processing started or finished: workflows, stream reprocessing, reindexing. This group creates many events. |
| Streams and export targets | A stream was added, changed, removed, started or stopped, or became idle; an export target was registered or changed. |
| Rules | A rule was created, changed, deleted, activated or deactivated. |
| Data model | Vocabularies, vocabulary keys or business domains were added, changed, renamed or deleted. |
| Data sources, cleaning and Mesh | Data sources and cleaning projects changed; Mesh operations were created or triggered. |
| Users, access and settings | Users, roles, permissions, single sign-on, API tokens or organization settings changed. |
| Approvals and tasks | Approval items and approval or role-request tasks; user tasks. |
| Glossary | Glossary categories and terms were added, changed or deleted. |
| AI agents | AI agents, jobs, job runs and endpoints were added, changed or deleted. |

To leave out single events of a selected group, enter them in the group's **exclude events** field, separated by commas, for example `RuleState`. An excluded event never raises a ticket, even if **More platform events (advanced)** names it. **Test connection** reports names that aren't events of that group.

Each selected group has its own **ticket message**. Use it to tell the right team what to do. Besides `{count}` and `{subject}`, it supports `{event}`, the event name (for example, `RuleCreated`). If a group's message is empty, its tickets use the general **Ticket message**.

![A ticket message for each selected event group]({{ "/assets/images/consume/export-targets/servicenow-event-group-messages.png" | relative_url }})

In live mode, you get one ticket per event type. To get one digest ticket per run instead, select **Send platform events on a schedule** and set the schedule. To add single events outside the selected groups, enter them in **More platform events (advanced)**, separated by commas. You can use event names (`RuleCreated`), wildcards (`Workflow*`) or group names. Changes take effect within 60 seconds.

## Send stream records to ServiceNow

1. Create a stream that filters the golden records that should raise a ticket, for example the records that fail a rule.
1. Choose the ServiceNow export target and the **Event Stream** mode, and select the properties you want in the CSV.
1. Optionally, override the ticket defaults for this stream. To send a digest instead of live tickets, select **Send on a schedule** and set the schedule.
1. Start the stream.

## Several CluedIn pods

Every ticket carries a `correlation_id`. Pods, and pods that have restarted, find the open ticket through it and add to that ticket. If two pods create the first ticket at the same moment, the pod with the later ticket moves its items to the earlier ticket. It then cancels its own ticket and adds a "Duplicate of INC…" work note. For this, the integration user must be allowed to set an incident's state to Canceled.
