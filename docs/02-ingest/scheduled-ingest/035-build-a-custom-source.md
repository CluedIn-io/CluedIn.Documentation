---
layout: cluedin
title: Build a custom source step by step
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 35
permalink: /ingest/scheduled-ingest/build-a-custom-source
content_type: tutorial
summary: Build a source for a REST API in the CluedIn UI, from an empty page to records arriving on a schedule, and see which part of the source definition each step writes.
tags: ["integration", "ingest", "tutorial"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">How do I build my own source, and what does each part of it do?</p>
  <p class="audience-who">Data engineers and administrators who connect systems that aren't in the catalog.</p>
</div>

In this tutorial you build a source for [JSONPlaceholder](https://jsonplaceholder.typicode.com), a free test API that anyone can call. You test it, save it to the catalog, connect it and run it. Along the way, each step shows which part of the source's **definition** it writes.

You don't write any code. A source is a JSON document, the source definition, that describes how to call an API: where it is, how to sign in, which objects it has and how to page through them. Every source, built-in or custom, is run by the same ingest engine in CluedIn. The engine reads the definition and makes the HTTP calls. Building a source means writing that definition, and the UI writes most of it for you. The [source definition reference](/ingest/scheduled-ingest/source-definition-reference) describes every part of it.

## Before you start

- You need permission to manage integrations.
- To have AI write the definition (step 2, option A), you need an AI chat endpoint. Option B doesn't need one.
- The finished definition is [jsonplaceholder.json]({{ "/assets/ingest-sources/jsonplaceholder.json" | relative_url }}). Download it, or keep it open to compare.

## Step 1: Open the source builder

On the navigation pane, go to **Ingest** > **Scheduled ingest**. In **Sources**, select **Add new source**.

The builder has five parts, top to bottom: **Describe the source**, **Review**, **Test**, **Refine with AI** and **JSON definition**. **Review** and **JSON definition** show the same definition: a change in one shows in the other.

## Step 2: Write the definition

### Option A: Have AI write it

In **Describe the source**, enter:

| Field | Enter | Becomes, in the definition |
| --- | --- | --- |
| **System** | `JSONPlaceholder` | `id`, `name` |
| **API base URL** | `https://jsonplaceholder.typicode.com` | `baseUrl` |
| **API documentation URL** | `https://jsonplaceholder.typicode.com/guide/` | `documentationUrl`. AI reads this page. |
| **Authentication** | `a bearer token` | `auth` |
| **What to ingest** | `users, posts, and the comments of each post` | `objects` |
| **AI endpoint** | Your chat endpoint | Nothing; it only writes the definition. |

Select **Generate with AI**. It takes about a minute.

### Option B: Paste it

Copy all of [jsonplaceholder.json]({{ "/assets/ingest-sources/jsonplaceholder.json" | relative_url }}) into **JSON definition**. You can also select **Import from file** in the catalog and choose the file; the same builder opens with the definition loaded.

Either way, the rest of the tutorial uses this definition:

```json
{
  "id": "jsonplaceholder",
  "name": "JSONPlaceholder",
  "description": "A free fake REST API for trying out scheduled ingest: users, posts and the comments of each post.",
  "category": "Tutorial",
  "documentationUrl": "https://jsonplaceholder.typicode.com/guide/",
  "baseUrl": "https://jsonplaceholder.typicode.com",
  "headers": { "Accept": "application/json" },
  "parameters": [
    { "key": "userId", "label": "Only the posts of user", "description": "Leave empty to ingest the posts of every user.", "placeholder": "1" }
  ],
  "auth": [
    {
      "id": "token",
      "type": "apiKey",
      "label": "API token",
      "description": "JSONPlaceholder accepts any token.",
      "fields": [{ "key": "token", "label": "Token", "secret": true }],
      "headers": { "Authorization": "Bearer {{auth.token}}" }
    }
  ],
  "test": { "path": "/users/1" },
  "objects": [
    { "id": "users", "name": "Users", "default": true, "request": { "path": "/users" }, "idPath": "id", "namePath": "name", "discover": true },
    {
      "id": "posts",
      "name": "Posts",
      "default": true,
      "request": { "path": "/posts", "query": { "userId": "{{param.userId}}", "_limit": "{{pageSize}}" } },
      "idPath": "id",
      "namePath": "title",
      "pagination": { "type": "offset", "param": "_start", "pageSize": 25 }
    },
    {
      "id": "comments",
      "name": "Comments of each post",
      "request": { "path": "/posts/{{parent.id}}/comments" },
      "idPath": "id",
      "namePath": "name",
      "forEach": { "object": "posts", "maxParents": 100 }
    }
  ]
}
```

## Step 3: Review what each part does

**Review** shows the definition in parts. This is what each part means and where it is in the JSON.

| In Review | In the JSON | What it does |
| --- | --- | --- |
| **Source ID**, **Name**, **Category**, **Description**, **Logo** | `id`, `name`, `category`, `description`, `logo` | The source's tile in the catalog. The ID can't change once connections use it. |
| (JSON only) | `baseUrl`, `headers` | Every request path is added to `baseUrl`. `headers` go with every request. |
| (JSON only) | `parameters` | The settings a connection asks for, such as an organization or a site name. Here, `userId`. A request uses one as `{{param.userId}}`. A query parameter whose value is empty is left out, so leaving the setting empty ingests every user's posts. |
| **Authentication** | `auth` | How CluedIn signs in. `fields` are what a connection asks for (here a token, marked `secret`), and `headers` say where it goes: `{{auth.token}}` becomes the token. A source can offer several methods. |
| (JSON only) | `test` | The request **Test authentication** and **Test connection** send. |
| Each object's **Name**, **Request path** and **Records path** | `objects[].name`, `request`, `recordsPath` | One object becomes one ingestion endpoint. `recordsPath` says where the list is in the answer. JSONPlaceholder answers with the list itself, so it is left out. |
| **Paging** | `objects[].pagination` | How to get the next page. *Posts* uses `offset`: the engine sends `_start=0`, then `_start=25`, and so on, and stops at a page with fewer than 25 records. `{{pageSize}}` is 25. |
| **Delta** or **Full runs only** | `objects[].delta`, `updatedAtPath` | How to read only what changed since the last run. JSONPlaceholder has no change dates, so every run reads everything. |
| **For each** | `objects[].forEach` | Runs the request once for each record of another object. *Comments of each post* reads `/posts/1/comments`, `/posts/2/comments`, and so on; `{{parent.id}}` is the post's `id`. |
| (JSON only) | `idPath`, `namePath`, `default`, `discover` | `idPath` is what identifies a record. `namePath` is the name shown when a new record is detected. `default` objects are selected when a connection is created. `discover` lets [watching](/ingest/scheduled-ingest/watch-for-changes) report new users. |

None of these parts contain a credential. A definition says *where* the token goes, never what it is. You enter credentials when you connect.

## Step 4: Test it against the real API

In **Test**:

1. In **Token**, enter any value, such as `tutorial`. Leave **Only the posts of user** empty.

1. Select **Test authentication**. CluedIn sends the `test` request and shows **Connected to JSONPlaceholder**.

1. Choose **Posts**, and then select **Sample pull**. CluedIn reads the first pages and shows up to 10 records with their properties.

1. Choose **Comments of each post**, and then select **Sample pull**. CluedIn reads the posts first, then their comments.

![The Test card of the source builder, with the JSONPlaceholder token test connected and a sample pull of ten Posts records]({{ "/assets/images/integration/ingest/build-source-test.png" | relative_url }})

What you enter in **Test** is used for the test only. It isn't saved with the source.

If a test fails, the error says which request failed and what the API answered. Select **Ask AI to fix this** to send the error to AI with the definition, or fix the JSON yourself and test again.

## Step 5: Save the source

Select **Save source**. JSONPlaceholder is added to the catalog under **Custom**, as version 1, and the page to connect it opens.

## Step 6: Connect and run it

A connection is your use of a source. It holds the parts that the definition leaves out: your credentials, your settings and your choice of objects.

| On the connection page | Is stored in | Not in the definition, because |
| --- | --- | --- |
| **Name** | The connection | It is also the name of the data source group the records go to. |
| **Authentication** | The connection, encrypted | Credentials belong to you, not to the source. |
| **Settings** (*Only the posts of user*) | The connection | Each connection can point at different data. |
| **Objects** and their schedules | One ingestion endpoint per object | Each object runs on its own schedule. |

1. In **Authentication**, enter any token, and then select **Test connection**.

1. In **Objects**, select **Users** and **Posts**. Choose a schedule, or **Manual only**.

1. Select **Save**. The connection page opens.

1. In **Ingestion endpoints**, select **Run now** on **Posts**.

## Step 7: Check the result

When the run finishes, **Posts** shows **Succeeded** and 100 records, which is all of JSONPlaceholder's posts. Select **Data source** on the endpoint to see the records in its ingestion endpoint, where you [map them](/ingest/mapping) like any other data.

To see exactly what the run sent, open **Advanced settings** at the bottom of the connection page and select **Show requests and definition**. For each object, **Requests** shows every request the engine sends, built by the same code that runs the connection:

- the first page: `GET https://jsonplaceholder.typicode.com/posts?_limit=25&_start=0`, with the header `Authorization: Bearer {{auth.token}}`
- the next page: `_start=25`

Credentials always show as their placeholder, such as `{{auth.token}}`. **Copy as curl** copies a request so you can run it yourself after you put in the token. **Definition** shows the definition the connection runs. See [Manage sources](/ingest/scheduled-ingest/manage-sources#see-the-requests-a-source-sends).

## Next steps

- [Share the source](/ingest/scheduled-ingest/manage-sources#download-a-source) as a file, or several sources as one `.zip` [source pack](/ingest/scheduled-ingest/manage-sources#import-sources-from-a-file-or-a-pack).
- [Sync it with AI](/ingest/scheduled-ingest/manage-sources#sync-a-source-with-its-api) when the API changes. Every save is a new version that you can roll back.
- Look up any part of a definition in the [source definition reference](/ingest/scheduled-ingest/source-definition-reference).
