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

Each connection also [watches its source for changes](/ingest/scheduled-ingest/watch-for-changes), such as a new channel, object type or property, and notifies you so you can add it.

![Scheduled ingest in the Ingest menu, with the connections table and the source catalog]({{ "/assets/images/integration/ingest/ingest-home.png" | relative_url }})

Scheduled ingest is separate from the [connectors (crawlers)](/ingest/connectors) and from the [data sources](/ingest/data-sources) you upload or push yourself, although all three are in the **Ingest** section of the navigation pane.

## Built-in sources

| Source | Category | What it ingests |
| --- | --- | --- |
| Miro | Collaboration | Boards with their items, frames, connectors, tags and members, and Enterprise organization members and teams |
| Slack | Collaboration | Channels, messages, people, user groups and files from a Slack workspace |
| Zoom | Collaboration | Users, groups, meetings, webinars, cloud recordings, Zoom Rooms and Zoom Phone data |
| Dynamics 365 Sales & Customer Service | CRM | Accounts, contacts, leads, opportunities, quotes, orders, invoices, cases, products, campaigns, activities, users and teams |
| HubSpot | CRM | Contacts, companies, deals, tickets, commerce objects, activities, owners, pipelines and marketing assets |
| Salesforce | CRM | Accounts, contacts, leads, opportunities, cases, campaigns, activities, products, price books, quotes, orders, contracts, assets and users, including custom fields |
| Veeva CRM | CRM | Accounts (HCPs and HCOs), addresses, affiliations, calls, products, samples, key messages, medical inquiries, events, territories and data change requests |
| Zendesk | Customer support | Tickets with their comments, events, metrics and satisfaction ratings, users, organizations, groups, ticket and user fields, macros, views and help center articles |
| Figma | Design | Team projects and files, file versions and comments, published components and styles, and Enterprise activity logs |
| GitHub | Developer tools | Repositories, issues, pull requests, commits, releases, Actions, people and documents |
| Microsoft Dataverse | Developer tools | Any Dataverse environment (Power Apps, Dynamics 365): table and choice metadata, solutions, security, users, teams, accounts and contacts |
| DocuSign | E-signature | Envelopes, recipients, templates, users and groups, with the signed documents of completed envelopes in Unstructured Data |
| Gmail | Email | Email, threads, labels, drafts and mailbox settings |
| Dynamics 365 Business Central (Navision) | ERP | Customers, vendors, items, sales and purchase documents with lines, the general ledger, dimensions, journals and employees of every company |
| Dynamics 365 Finance & Operations | ERP | Customers, vendors, products, sales and purchase orders, the general ledger, legal entities, workers, fixed assets and projects, across all legal entities |
| Oracle E-Business Suite | ERP | Customers (TCA parties, accounts, sites, locations), suppliers and sites, payables invoices, receivables transactions, account combinations, purchase orders and items |
| Oracle Fusion Cloud ERP | ERP | Suppliers and sites, purchase orders and requisitions, items, payables invoices and payments, receivables invoices and receipts, customers, journals, ledgers, legal entities, business units, currencies, projects and expenses |
| Oracle NetSuite | ERP | Customers, vendors, contacts, employees, items, sales and purchase transactions with lines, accounts, subsidiaries, departments, classes, locations and currencies (SuiteQL) |
| PeopleSoft | ERP | HCM or FSCM data through PeopleSoft Query Access Services: the queries you name (PeopleTools 8.55 or later) |
| SAP ECC | ERP | ECC 6.0 data through the SAP Gateway OData V2 services your SAP team has activated or built: you name the services and entity sets |
| SAP S/4HANA | ERP | Business partners, customers, suppliers, products, sales orders, billing documents, purchase orders, supplier invoices, journal entry items and finance master data (Cloud or on-premise) |
| Google Drive | File Storage | Files, folders, shared drives, sharing, comments and revisions from Google Drive, with document content streamed into Unstructured Data |
| SAP Concur | Finance | Expense reports, entries, itemizations and attendees, users, travel requests, Invoice payment requests and vendors, and custom lists |
| Xero | Finance | Contacts, invoices, payments, bank transactions, journals, the chart of accounts and settings |
| Deel | HR | People, contracts, timesheets, invoices, payments, time off, legal entities, groups, teams and departments |
| Greenhouse | HR | Candidates, applications, jobs, offers, interviews, scorecards, users and recruiting configuration |
| HiBob | HR | Employees, their work, employment and lifecycle history, pay, time off, tasks and company lists |
| SAP SuccessFactors | HR | Users, people, employment and job information, the organization structure (companies, departments, locations, job codes, positions), recruiting and performance data |
| Workday | HR | Workers, organizations, cost centers, jobs and job profiles, time off and absence, plus any custom report (RaaS) |
| ServiceNow | IT service management | Incidents, problems, changes, catalog requests, CMDB configuration items, assets, users, groups, companies, locations, knowledge articles and customer service cases |
| Adobe Marketo Engage | Marketing | Leads (by program and static list), programs, smart campaigns, lists, emails, landing pages, forms, folders and channels |
| YouTube | Marketing | A YouTube channel's profile, videos, playlists, comments, activities and subscriptions |
| Stripe | Payments | Customers, payments, invoices, subscriptions, products and prices, balance, payouts, Connect accounts and events |
| SAP Ariba | Procurement | Suppliers, requisitions, purchase orders, invoices, receipts, contracts, and sourcing projects and events |
| Microsoft 365 | Productivity & Collaboration | SharePoint sites, lists and documents, Teams channels and chats, Outlook email, calendars and contacts, OneDrive files, Planner, To Do and the directory |
| Notion | Productivity & Collaboration | Databases and their rows, pages with their content and comments, and users from a Notion workspace |
| Forecast | Project management | Projects, tasks, phases, sprints, time registrations, allocations, people, clients, rate cards and invoices |
| Jira | Project management | Projects, issues with their comments, worklogs and history, issue types, fields, statuses, users, groups, versions, components, boards and sprints |
| monday.com | Project management | Boards, items with their column values, updates, activity logs, users, teams, workspaces and docs from monday.com |

Sources such as SAP ECC, PeopleSoft and SAP Ariba have no single standard read API: when you connect them you name the OData services, queries or reporting views your administrators have made available. Each source's settings explain what it needs.

You can add any other system with a REST API yourself: see [Add a new source with AI](/ingest/scheduled-ingest/add-a-new-source), or import a ready-made one from the [source library](/ingest/scheduled-ingest/source-library). When an API changes, [sync the source with AI](/ingest/scheduled-ingest/manage-sources).

## In this section

- [Connect a source](/ingest/scheduled-ingest/connect-a-source)
- [Schedules, delta runs and webhooks](/ingest/scheduled-ingest/schedules-and-runs)
- [Properties and filters](/ingest/scheduled-ingest/properties-and-filters)
- [Watch for changes and notifications](/ingest/scheduled-ingest/watch-for-changes)
- [Add a new source with AI](/ingest/scheduled-ingest/add-a-new-source)
- [Manage sources: sync with AI, versions, import and download](/ingest/scheduled-ingest/manage-sources)
- [Source library](/ingest/scheduled-ingest/source-library)

## Permissions

Viewing **Ingest** needs the **Integration > Configured Integrations** claim at the *Informed* level; creating, editing and running connections, and adding sources, needs *Consultant*.
