---
layout: cluedin
title: Scheduled ingest
parent: Ingest
nav_order: 15
has_children: true
permalink: /ingest/scheduled-ingest
content_type: landing
summary: Connect a system once, pick its objects, and CluedIn pulls them on a schedule, reading only what changed since the last run.
tags: ["integration", "ingest"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">How do I keep CluedIn in sync with a SaaS system without building an integration?</p>
  <p class="audience-who">Data engineers and administrators connecting source systems.</p>
</div>

**Scheduled ingest** (on the navigation pane, under **Ingest**) pulls data from a connected system on a schedule. You connect the system once, choose which of its objects to ingest, and CluedIn takes care of authentication, paging through the API, and reading only the records that changed since the last run.

Each connection creates:

- a **data source group** named after the connection, and
- one **ingestion endpoint** per object you selected (for example *Contacts*, *Deals*, *Issues*), each with its own schedule and run history.

Objects that hold files (for example OneDrive or Google Drive documents, or files in a GitHub repository) are streamed into **Unstructured Data** instead, in a folder named after the connection and the object.

![Scheduled ingest in the Ingest menu, with the connections table and the source catalog]({{ "/assets/images/integration/ingest/ingest-home.png" | relative_url }})

Scheduled ingest is separate from the [connectors (crawlers)](/ingest/connectors) and from the [data sources](/ingest/data-sources) you upload or push yourself, although all three are in the **Ingest** section of the navigation pane.

## Built-in sources

| Source | What it ingests |
| --- | --- |
| HubSpot | CRM objects (contacts, companies, deals, tickets, line items, products, quotes…), engagements, owners, pipelines and marketing assets |
| GitHub | Repositories, issues, pull requests, commits, releases, Actions, people, teams and repository documents |
| Microsoft 365 | SharePoint sites, lists and documents, Teams channels and chats, Outlook email, calendars and contacts, OneDrive files, Planner, To Do and the directory |
| Xero | Contacts, invoices, payments, bank transactions, journals, accounts and settings |
| YouTube | Channel, videos, playlists, comments, activities and subscriptions |
| Google Drive | Files (with content into Unstructured Data), folders, shared drives, permissions, comments and revisions |
| Gmail | Messages, threads, labels, drafts and mailbox settings |
| Slack | Channels, messages, users, user groups and files |
| monday.com | Boards, items with column values, updates, activity logs, users, teams, workspaces and docs |
| HiBob | Employees, employment and lifecycle history, payroll, time off, tasks and company lists |
| Greenhouse | Candidates, applications, jobs, offers, interviews, scorecards, users and recruiting configuration |

You can add any other system with a REST API yourself: see [Add a new source with AI](/ingest/scheduled-ingest/add-a-new-source), or import a ready-made one from the [source library](/ingest/scheduled-ingest/source-library). When an API changes, [sync the source with AI](/ingest/scheduled-ingest/manage-sources).

## In this section

- [Connect a source](/ingest/scheduled-ingest/connect-a-source)
- [Schedules, delta runs and webhooks](/ingest/scheduled-ingest/schedules-and-runs)
- [Properties and filters](/ingest/scheduled-ingest/properties-and-filters)
- [Add a new source with AI](/ingest/scheduled-ingest/add-a-new-source)
- [Manage sources: sync with AI, versions, import and download](/ingest/scheduled-ingest/manage-sources)
- [Source library](/ingest/scheduled-ingest/source-library)

## Permissions

Viewing **Ingest** needs the **Integration > Configured Integrations** claim at the *Informed* level; creating, editing and running connections, and adding sources, needs *Consultant*.
