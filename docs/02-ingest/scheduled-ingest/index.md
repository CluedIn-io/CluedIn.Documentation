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

No source has code of its own. Every source, built-in or one you add, is a [source definition](/ingest/scheduled-ingest/source-definition-reference): a JSON document that says how to call the system's API. The same ingest engine runs all of them. To see the exact requests a connection sends, open **Advanced settings** on its page; see [Manage sources](/ingest/scheduled-ingest/manage-sources#see-the-requests-a-source-sends). To add a system that isn't in the catalog, see [Build a custom source step by step](/ingest/scheduled-ingest/build-a-custom-source).

![Scheduled ingest in the Ingest menu, with the connections table and the source catalog]({{ "/assets/images/integration/ingest/ingest-home.png" | relative_url }})

Scheduled ingest is separate from the [connectors (crawlers)](/ingest/connectors) and from the [data sources](/ingest/data-sources) you upload or push yourself, although all three are in the **Ingest** section of the navigation pane.

## Built-in sources

CluedIn includes 85 sources, among them the most widely used SaaS applications. Use **Search sources** or the category filters in the catalog to find one.

| Source | Category | What it ingests |
| --- | --- | --- |
| Google Analytics 4 | Analytics | Accounts, properties and data streams, and standard daily reports (traffic, pages, events, geography, devices, e-commerce) for one property |
| SAP Analytics Cloud | Analytics | Stories and repository content, models with their fact and master data, dimensions, users and teams |
| SAP BW/4HANA and BW on HANA | Analytics | The results of BW queries released for OData, ODP extraction services and the Gateway service catalog |
| SAP Datasphere | Analytics | Spaces, exposed views and analytic models with their data, and space connections |
| SAP Signavio Process Intelligence | Analytics | The data of Process Intelligence views through the SIGNAL OData API |
| Miro | Collaboration | Boards with their items, frames, connectors, tags and members, and Enterprise organization members and teams |
| Slack | Collaboration | Channels, messages, people, user groups and files from a Slack workspace |
| Zoom | Collaboration | Users, groups, meetings, webinars, cloud recordings, Zoom Rooms and Zoom Phone data |
| Dynamics 365 Sales & Customer Service | CRM | Accounts, contacts, leads, opportunities, quotes, orders, invoices, cases, products, campaigns, activities, users and teams |
| HubSpot | CRM | Contacts, companies, deals, tickets, commerce objects, activities, owners, pipelines and marketing assets |
| Pipedrive | CRM | Deals, leads, persons, organizations, activities, notes, products, files' metadata, pipelines and stages, users and field definitions |
| Salesforce | CRM | Accounts, contacts, leads, opportunities, cases, campaigns, activities, products, price books, quotes, orders, contracts, assets and users, including custom fields |
| SAP Sales Cloud and SAP Service Cloud | CRM | Accounts, contacts, leads, opportunities, quotes, sales orders, tickets, activities, products, employees and territories (Cloud for Customer) |
| SAP Sales Cloud and Service Cloud Version 2 | CRM | Accounts, contacts, leads, opportunities, quotes, cases, activities, products and organizational units |
| Veeva CRM | CRM | Accounts (HCPs and HCOs), addresses, affiliations, calls, products, samples, key messages, medical inquiries, events, territories and data change requests |
| Zoho CRM | CRM | Leads, contacts, accounts, deals, campaigns, activities, notes, products, quotes, orders, invoices, cases, users and modules |
| Freshdesk | Customer support | Tickets with conversations, contacts, companies, agents, groups, satisfaction ratings, time entries and configuration |
| Intercom | Customer support | Contacts, companies, conversations with their parts, tickets, teammates, tags, segments, data attributes and help center content |
| Zendesk | Customer support | Tickets with their comments, events, metrics and satisfaction ratings, users, organizations, groups, ticket and user fields, macros, views and help center articles |
| Figma | Design | Team projects and files, file versions and comments, published components and styles, and Enterprise activity logs |
| Bitbucket Cloud | Developer tools | Repositories, pull requests, commits, branches, issues, pipelines, projects, members and repository documents |
| GitHub | Developer tools | Repositories, issues, pull requests, commits, releases, Actions, people and documents |
| GitLab | Developer tools | Projects, issues, merge requests and comments, epics, milestones, commits, releases, pipelines, members and repository documents (gitlab.com or self-managed) |
| Microsoft Dataverse | Developer tools | Any Dataverse environment (Power Apps, Dynamics 365): table and choice metadata, solutions, security, users, teams, accounts and contacts |
| SAP Commerce Cloud | E-commerce | Base sites, catalogs, products, categories, customers, orders, prices, stock levels and B2B units |
| Shopify | E-commerce | Orders, draft orders, abandoned checkouts, customers, products and variants, inventory, locations, collections, discounts, blogs and pages |
| DocuSign | E-signature | Envelopes, recipients, templates, users and groups, with the signed documents of completed envelopes in Unstructured Data |
| Gmail | Email | Email, threads, labels, drafts and mailbox settings |
| Dynamics 365 Business Central (Navision) | ERP | Customers, vendors, items, sales and purchase documents with lines, the general ledger, dimensions, journals and employees of every company |
| Dynamics 365 Finance & Operations | ERP | Customers, vendors, products, sales and purchase orders, the general ledger, legal entities, workers, fixed assets and projects, across all legal entities |
| Oracle E-Business Suite | ERP | Customers (TCA parties, accounts, sites, locations), suppliers and sites, payables invoices, receivables transactions, account combinations, purchase orders and items |
| Oracle Fusion Cloud ERP | ERP | Suppliers and sites, purchase orders and requisitions, items, payables invoices and payments, receivables invoices and receipts, customers, journals, ledgers, legal entities, business units, currencies, projects and expenses |
| Oracle NetSuite | ERP | Customers, vendors, contacts, employees, items, sales and purchase transactions with lines, accounts, subsidiaries, departments, classes, locations and currencies (SuiteQL) |
| PeopleSoft | ERP | HCM or FSCM data through PeopleSoft Query Access Services: the queries you name (PeopleTools 8.55 or later) |
| SAP Business ByDesign | ERP | Customers, suppliers, employees, materials, sales and purchasing documents, projects, KPIs and analytics data sources |
| SAP Business One | ERP | Business partners, items, price lists, warehouses, sales and purchasing documents, inventory postings, production orders, the chart of accounts, journal entries and payments (Service Layer) |
| SAP ECC | ERP | ECC 6.0 data through the SAP Gateway OData V2 services your SAP team has activated or built: you name the services and entity sets |
| SAP Integrated Business Planning | ERP | Key figures of planning areas, master data types, versions and scenarios |
| SAP S/4HANA (on-premise and Private Cloud) | ERP | Business partners, customers, suppliers, products, sales, billing, purchasing, inventory and material documents, production, maintenance and finance master data, through the standard OData APIs |
| SAP S/4HANA Cloud Public Edition | ERP | Business partners, products, finance, sales, purchasing, inventory, production, maintenance, projects and timesheets, through the APIs released for the public cloud |
| Box | File Storage | Files and folders (into Unstructured Data), collaborations, comments, tasks, users, groups, metadata templates and the enterprise event log |
| Dropbox | File Storage | Files and folders (into Unstructured Data), shared folders and members, shared links and file requests |
| Google Drive | File Storage | Files, folders, shared drives, sharing, comments and revisions from Google Drive, with document content streamed into Unstructured Data |
| QuickBooks Online | Finance | Customers, vendors, employees, items, accounts, invoices, payments, estimates, bills, expenses, purchase orders, journal entries and lists |
| SAP Concur | Finance | Expense reports, entries, itemizations and attendees, users, travel requests, Invoice payment requests and vendors, and custom lists |
| Xero | Finance | Contacts, invoices, payments, bank transactions, journals, the chart of accounts and settings |
| SurveyMonkey | Forms & surveys | Surveys with their questions, responses and collectors, contacts and contact lists, and workgroups |
| Typeform | Forms & surveys | Forms with their questions and logic, responses, workspaces and themes |
| BambooHR | HR | Employees with their job, compensation and other history tables, time off, fields and lists, users, benefits and recruiting |
| Deel | HR | People, contracts, timesheets, invoices, payments, time off, legal entities, groups, teams and departments |
| Greenhouse | HR | Candidates, applications, jobs, offers, interviews, scorecards, users and recruiting configuration |
| Gusto | HR | Employees, contractors, departments, locations, pay schedules, payrolls, contractor payments, benefits and time off |
| HiBob | HR | Employees, their work, employment and lifecycle history, pay, time off, tasks and company lists |
| Rippling | HR | Workers, users, compensation, departments, teams, work locations, titles, leave, time entries, app users, devices and custom objects |
| SAP SuccessFactors | HR | Users, people, employment and job information, the organization structure (companies, departments, locations, job codes, positions), recruiting and performance data |
| Workday | HR | Workers, organizations, cost centers, jobs and job profiles, time off and absence, plus any custom report (RaaS) |
| Google Workspace | Identity | Directory users, groups and members, organizational units, roles, resources and devices, plus the connected user's calendars, events and contacts |
| Okta | Identity | Users and their factors, groups and members, applications and assignments, the System Log, authorization servers, policies and devices |
| SAP Customer Data Cloud | Identity | Customer accounts, B2B organizations, consent records, the audit log and data store records (formerly Gigya) |
| Freshservice | IT service management | Tickets, problems, changes and releases, requesters, agents, departments, assets, contracts, the service catalog and knowledge base |
| PagerDuty | IT service management | Incidents with alerts, notes and log entries, services, escalation policies, schedules, on-calls, users, teams and audit records |
| SAP Field Service Management | IT service management | Service calls, activities, equipment, business partners, technicians, time and material entries, warehouses and teams |
| SAP LeanIX | IT service management | Fact sheets (applications, business capabilities, IT components, data objects, organizations and more) and tags |
| ServiceNow | IT service management | Incidents, problems, changes, catalog requests, CMDB configuration items, assets, users, groups, companies, locations, knowledge articles and customer service cases |
| Adobe Marketo Engage | Marketing | Leads (by program and static list), programs, smart campaigns, lists, emails, landing pages, forms, folders and channels |
| Klaviyo | Marketing | Profiles, lists and segments, events and metrics, campaigns, flows, templates, forms and the product catalog |
| Mailchimp | Marketing | Audiences and members, segments, campaigns and reports, automations, templates, landing pages, files and e-commerce stores |
| SAP Emarsys | Marketing | Contact lists, fields, segments, email campaigns, automation programs, forms, templates and media files |
| YouTube | Marketing | A YouTube channel's profile, videos, playlists, comments, activities and subscriptions |
| Stripe | Payments | Customers, payments, invoices, subscriptions, products and prices, balance, payouts, Connect accounts and events |
| SAP Ariba | Procurement | Suppliers, requisitions, purchase orders, invoices, receipts, contracts, and sourcing projects and events |
| SAP Fieldglass | Procurement | Workers, work orders, job postings, time sheets, invoices and reports from Fieldglass analytics providers |
| Airtable | Productivity & Collaboration | Bases, tables with their fields and views, and the records of every table in a chosen base |
| Calendly | Productivity & Collaboration | Scheduled events, event types, members, invitations, groups, routing forms and the activity log |
| Confluence | Productivity & Collaboration | Spaces, pages, blog posts, comments, tasks, labels, attachments (into Unstructured Data), permissions and groups |
| Microsoft 365 | Productivity & Collaboration | SharePoint sites, lists and documents, Teams channels and chats, Outlook email, calendars and contacts, OneDrive files, Planner, To Do and the directory |
| Notion | Productivity & Collaboration | Databases and their rows, pages with their content and comments, and users from a Notion workspace |
| Asana | Project management | Projects with their sections and tasks, users, teams and their members, tags, custom fields, portfolios and goals |
| ClickUp | Project management | Tasks with their comments, Spaces, Folders, Lists, custom fields, tags, goals, time entries, docs and user groups |
| Forecast | Project management | Projects, tasks, phases, sprints, time registrations, allocations, people, clients, rate cards and invoices |
| Jira | Project management | Projects, issues with their comments, worklogs and history, issue types, fields, statuses, users, groups, versions, components, boards and sprints |
| Linear | Project management | Issues with comments, relations and attachments, teams, users, projects, initiatives, cycles, documents and customers |
| monday.com | Project management | Boards, items with their column values, updates, activity logs, users, teams, workspaces and docs from monday.com |
| Smartsheet | Project management | Sheets with rows, columns, discussions and attachments (into Unstructured Data), workspaces, reports, dashboards, users and groups |
| Trello | Project management | Boards with their lists, cards, checklists, labels, custom fields, members, comments and activity, and Workspaces with their members |

### Choose the SAP source for your system

SAP products expose different APIs, so pick the source that matches the system you run:

| Your system | Source | What your SAP team sets up |
| --- | --- | --- |
| S/4HANA Cloud Public Edition | **SAP S/4HANA Cloud Public Edition** | A communication arrangement for each API (each object names its SAP_COM scenario), with a communication user or OAuth client. |
| S/4HANA on-premise, or S/4HANA Cloud Private Edition (RISE) | **SAP S/4HANA (on-premise and Private Cloud)** | The OData services activated in `/IWFND/MAINT_SERVICE` on the Gateway or Fiori front-end server, and a technical user. |
| ECC 6.0 or Business Suite on HANA | **SAP ECC** | SAP Gateway OData services for the data you need. ECC has no standard read APIs, so you name the services when you connect. Older R/3 releases without SAP Gateway can't be read this way. |
| SAP Business One (SQL Server or HANA) | **SAP Business One** | The Service Layer reachable over HTTPS with a trusted certificate, and a Business One user. |
| SAP Business ByDesign | **SAP Business ByDesign** | The custom OData services for the objects (SAP publishes ready-made ones), and a communication or business user. |

Beyond the ERP, there are sources for SAP SuccessFactors, Concur, Ariba, Fieldglass, Sales Cloud and Service Cloud (both versions), Commerce Cloud, Emarsys, Customer Data Cloud, Field Service Management, Datasphere, Analytics Cloud, BW/4HANA, Integrated Business Planning, LeanIX and Signavio Process Intelligence. Each source's settings explain what it needs.

Sources such as SAP ECC, SAP BW, PeopleSoft and SAP Ariba have no single standard read API: when you connect them you name the OData services, queries or reporting views your administrators have made available.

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
