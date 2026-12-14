---
layout: cluedin
title: Source library
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 50
permalink: /ingest/scheduled-ingest/source-library
content_type: reference
summary: Ready-made source definitions you can download and import, for systems that aren't built into CluedIn.
tags: ["integration", "ingest"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">Is there a ready-made connector for my system that I can just import?</p>
  <p class="audience-who">Data engineers and administrators connecting source systems.</p>
</div>

These source definitions were written for CluedIn's scheduled ingest and tested against the real systems. To use one, download its file and import it: on the navigation pane, go to **Ingest** > **Scheduled ingest**, select **Import from file**, and choose the file. CluedIn opens the definition so you can test it before you save it to your catalog. A `.zip` source pack adds several sources at once. See [Manage sources](/ingest/scheduled-ingest/manage-sources#import-sources-from-a-file-or-a-pack).

| Source | What it ingests | Authentication | Download |
| --- | --- | --- | --- |
| JSONPlaceholder | Users, posts, and the comments of each post, from a free test API. Used in [Build a custom source step by step](/ingest/scheduled-ingest/build-a-custom-source). | API token (any value) | [jsonplaceholder.json]({{ "/assets/ingest-sources/jsonplaceholder.json" | relative_url }}) |
| Demo source pack | Two free test APIs, JSONPlaceholder and DummyJSON (users and products), as one `.zip` [source pack](/ingest/scheduled-ingest/manage-sources#make-a-source-pack) | API token (any value) | [demo-source-pack.zip]({{ "/assets/ingest-sources/demo-source-pack.zip" | relative_url }}) |
| Azure DevOps | Projects, teams, work items (with delta), work item types and comments, repositories with commits, branches and tags, pull requests, builds, pipelines, releases, users, group memberships and permissions (20 objects) | Personal access token, or OAuth sign-in | [azure-devops.json]({{ "/assets/ingest-sources/azure-devops.json" | relative_url }}) |

The [built-in sources](/ingest/scheduled-ingest) already come with CluedIn, so they aren't listed here.

{:.important}
A definition only describes how to call the system's API: it never contains credentials. You enter those when you [connect the source](/ingest/scheduled-ingest/connect-a-source).

## Share a source you built

Any source in your catalog can be exported: in **Scheduled ingest**, select **Download** on the source. The file it downloads can be imported into another CluedIn organization as-is.
