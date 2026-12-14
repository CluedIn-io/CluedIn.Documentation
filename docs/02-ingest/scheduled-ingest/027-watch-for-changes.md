---
layout: cluedin
title: Watch for changes and notifications
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 27
permalink: /ingest/scheduled-ingest/watch-for-changes
content_type: how-to
summary: Let CluedIn check a source on a schedule for what a connection does not ingest yet - a new Slack channel, a new object type, a new property - and notify you so you can add it.
tags: ["integration", "ingest", "notifications"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">How do I find out when a source has something new that my connection does not ingest yet?</p>
  <p class="audience-who">Data engineers and administrators running scheduled ingest.</p>
</div>

Sources change after you connect them: someone creates a new Slack channel or GitHub repository, an administrator adds a custom object type in Salesforce, or an API starts returning a new property. A connection only ingests what it was set up to ingest, so CluedIn can **watch the source for changes** and tell you when there is something new, so that you can decide whether to add it.

Every connection watches its source by default, every 6 hours.

## What is detected

| Change | Example | What you can do |
| --- | --- | --- |
| **New records of a discovery object** | A new Slack channel, GitHub repository, Jira project, SharePoint site or Notion database | Review the endpoints that read per record of that object (for example the messages of each channel), and their [filters](/ingest/scheduled-ingest/properties-and-filters). Endpoints that read per record pick the new record up on their next run unless a filter leaves it out. |
| **New object** | The source definition now offers an object the connection does not ingest - for example after you [sync the source with AI](/ingest/scheduled-ingest/manage-sources) or import a newer version | **Ingest it** adds an ingestion endpoint for the object. |
| **New property** | Records of an ingested object come back with a property that was not there before | If the endpoint ingests only [chosen properties](/ingest/scheduled-ingest/properties-and-filters), **Add to properties** adds it. Endpoints that ingest every property already ingest it. |

The objects that are watched for new records are the source's *discovery* objects (marked **Discovery** in the editor) - typically the containers other objects are read per record of, such as channels, repositories, projects, sites, teams and object types. You can watch any other object of the source too.

New properties are found by the ingestion runs themselves, so they cost no extra API calls. The first time a connection is checked, or an endpoint runs, CluedIn only records what exists; only what appears after that is reported.

## Turn watching on or off

1. Open the connection and select **Edit**.
2. In **Watch for changes**:
   - **Watch the source for changes** turns the scheduled check on or off.
   - Select the **objects whose new records are reported**.
   - Set **how often to check**: **Manual only**, **Every** *n* minutes, or a **Cron** expression.
   - **Report objects the connection does not ingest** and **Report new properties of ingested records** choose what is reported.
   - **Notify me when something new is found** sends a notification to the owner of the connection.
3. Select **Save**.

![The Watch for changes card in the connection editor]({{ "/assets/images/integration/ingest/ingest-watch-for-changes.png" | relative_url }})

## Review what is new

When a check finds something, the connection shows an **N new** badge in the connections table, and its owner gets an **Action required** notification such as *New in Slack: 2 new channels*, with a **Review** link to the connection.

On the connection, **What's new** lists each finding with its actions:

- **Ingest it** (new object) adds an endpoint for the object, provisions it and runs it on its schedule.
- **Add to properties** (new property) adds the property to the endpoint's chosen properties.
- **Properties and filters of** *object* (new record) opens the filters of the endpoints that read per record of that object.
- **Dismiss** removes the finding without changing the connection; **Dismiss all** clears the list.

**Check now** runs the check immediately. If a check cannot read an object - for example because the credentials do not give access to it - the card shows **The last check could not read everything** with the reason, and the other objects are still checked.

![What's new on a GitHub connection: a new repository, and a warning that the Teams object could not be read]({{ "/assets/images/integration/ingest/ingest-whats-new.png" | relative_url }})

## Limits

- A check reads up to 20,000 records of each watched object (and of up to 200 parents for objects read per parent), and remembers up to 20,000 known records per object.
- Up to 300 findings are kept per connection; the oldest are dropped first.
- Deleted records, channels or objects are not reported.
