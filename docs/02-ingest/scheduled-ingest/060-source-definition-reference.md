---
layout: cluedin
title: Source definition reference
parent: Scheduled ingest
grand_parent: Ingest
nav_order: 60
permalink: /ingest/scheduled-ingest/source-definition-reference
content_type: reference
summary: Every part of a scheduled ingest source definition, the JSON document that describes how CluedIn calls a system's API, with the placeholders its requests can use.
tags: ["integration", "ingest", "reference"]
last_modified: 2026-12-14
---

<div class="audience">
  <p class="audience-question">What can a source definition contain, and what does each part do?</p>
  <p class="audience-who">Data engineers who write, review or fix source definitions.</p>
</div>

Every source in **Scheduled ingest** is a source definition, a JSON document. This includes the built-in sources (Salesforce, Dynamics 365, SAP and the rest) and the ones you add. CluedIn's ingest engine reads it and makes the HTTP calls. No source has code of its own. To see the definition a connection runs, and the exact requests the engine builds from it, open **Advanced settings** on the connection page. See [Manage sources](/ingest/scheduled-ingest/manage-sources#see-the-requests-a-source-sends).

For a walk-through that builds a definition in the UI, see [Build a custom source step by step](/ingest/scheduled-ingest/build-a-custom-source).

## Placeholders

Paths, query parameters, headers, bodies and URLs are templates. These placeholders are replaced when a request is sent:

| Placeholder | Value |
| --- | --- |
| `{{param.<key>}}` | A setting of the connection, from `parameters`. |
| `{{auth.<key>}}` | A credential of the connection, from the authentication method's `fields`. Also `{{auth.accessToken}}` (OAuth2) and `{{auth.sessionToken}}` (session). |
| `{{parent.<path>}}` | A field of the parent record, in an object with `forEach`. |
| `{{record.<path>}}` | A field of the listed record, in a `detail` request or a file download. |
| `{{cursor}}`, `{{offset}}`, `{{page}}`, `{{pageSize}}` | The paging values. |
| `{{since}}` | When the last run's newest change happened, for delta runs. `{{since:iso}}` (the default), `{{since:isoMs}}`, `{{since:unix}}`, `{{since:unixMs}}`, `{{since:date}}`, `{{since:http}}`, `{{since:local}}` (no time zone), `{{since:sap}}` (`20261214093000`) and `{{since:sapDate}}` (`20261214`) format it. |

A query parameter or header whose value is empty is left out of the request. A body that is exactly one placeholder keeps the value's type, so a page number stays a number.

## Source

| Key | Required | What it is |
| --- | --- | --- |
| `id` | Yes | Lowercase letters, digits and dashes, up to 36 characters. Connections refer to it, so it can't change once they use it. An ID that is the ID of a built-in source replaces that source for your organization. |
| `name` | Yes | The name in the catalog. |
| `description`, `category` | No | Shown on the catalog tile. |
| `logo` | No | A `data:` URL of a PNG, SVG or JPEG image, up to 64 KB. |
| `documentationUrl` | No | The API documentation. **Sync with AI** reads it. |
| `baseUrl` | Yes | Request paths are added to it. It can contain `{{param.…}}`, such as `https://{{param.instance}}.my.salesforce.com`. |
| `headers` | No | Headers sent with every request. |
| `parameters` | No | The settings a connection asks for. See [Parameters](#parameters). |
| `auth` | Yes | One or more authentication methods. See [Authentication](#authentication). |
| `test` | No | The [request](#request) that tests the credentials. Without it, a test reads the first object. |
| `webhooks` | No | Events the source can send. See [Webhooks](#webhooks). |
| `objects` | Yes | What can be ingested. See [Objects](#objects). |

## Parameters

| Key | What it is |
| --- | --- |
| `key` | Used as `{{param.<key>}}`. |
| `label`, `description`, `placeholder` | The field on the connection page. |
| `default` | The value when the field is left empty. |
| `required` | Whether the field must be filled in. |

## Authentication

Each method in `auth` has an `id`, a `type`, a `label` and an optional `description`. Its `fields` are what a connection asks for. Each field has a `key`, a `label`, `secret` (masked, and never shown again) and `required` (`true` by default).

| `type` | How CluedIn signs in | Keys it uses |
| --- | --- | --- |
| `apiKey` | Every request carries the key. | `headers` or `query`, such as `{ "Authorization": "Bearer {{auth.token}}" }` |
| `basic` | An `Authorization: Basic` header. | `basic` (`username`, `password` templates). Without it, the first two `fields` are used. |
| `oauth2ClientCredentials` | Gets a token with the client ID and secret, and sends it as `Authorization: Bearer`. | `tokenUrl`, `scopes`, `scopeSeparator`, `clientAuthentication` (`body` or `basic`), `tokenHeaders`, `tokenParameters` |
| `oauth2AuthorizationCode` | A person signs in once with **Connect**. The token is refreshed when it expires. | The keys above, plus `authorizeUrl` and `authorizeParameters` |
| `session` | Logs in with a request of its own, and sends what the answer returns with every request. Logs in again after a `401`. The session is never saved. Runs with the same credentials share one session, and log in again only once after a `401`. | `login` (a [request](#request)), `sessionCookies` (cookies to keep; all when left out), `sessionTokenPath` (a token in the answer, used as `{{auth.sessionToken}}`) |

OAuth2 methods ask for **Client ID** and **Client secret** even when `fields` doesn't list them.

## Request

`test`, `objects[].request`, `delta.request`, `detail.request`, `pagination.nextRequest`, `file.downloadRequest` and `auth.login` are requests:

| Key | What it is |
| --- | --- |
| `method` | `GET` (the default), `POST`, `PUT` or `PATCH`. |
| `path` | Added to `baseUrl`, or an absolute URL. |
| `query` | Query parameters. |
| `headers` | Headers for this request only. |
| `body` | A JSON body. |
| `bodyType` | `json` (the default) or `form`. |

## Objects

| Key | What it is |
| --- | --- |
| `id`, `name`, `description` | An object becomes one ingestion endpoint of a connection. Its `id` can't change once connections use it. |
| `group` | Groups objects on the connection page, such as *CRM*. |
| `kind` | `records` (the default) go to an ingestion endpoint. `files` go to Unstructured Data. See `file`. |
| `default` | Selected when a connection is created. |
| `request` | The [request](#request) that lists the records. |
| `recordsPath` | Where the list is in the answer, such as `value` or `data.items`. Leave it out when the answer is the list. |
| `single` | The answer is one record, not a list. |
| `idPath` | What identifies a record. |
| `updatedAtPath` | When a record last changed. Delta runs use it. |
| `namePath` | The record's name, shown when a new record is detected. |
| `discover` | Report new records of this object when [watching for changes](/ingest/scheduled-ingest/watch-for-changes). Use it for objects that list things, such as projects or channels. |
| `pagination` | See [Paging](#paging). |
| `delta` | See [Delta](#delta). |
| `detail` | A `request` that reads each listed record in full, and `recordPath`, where the record is in its answer. |
| `forEach` | Runs `request` once for each record of another object. `object` is that object's `id`. `maxParents` caps how many are read (at most 1,000). `skipStatuses` lists answers (`400`, `403` or `422`) that skip a parent instead of failing the run; `404`, `409` and `410` always skip it. One level only. |
| `file` | For `kind: files`. `namePath`, `downloadUrlPath` or `downloadRequest`, `sizePath`, `skipWhenPath` (such as a folder), `defaultExtension`, `authenticateDownload`. |

## Paging

`pagination.type` is one of:

| Type | The next page | Keys |
| --- | --- | --- |
| `none` | There is one page. | |
| `cursor` | Sends the cursor from the answer in `param`. Stops when there is none. | `cursorPath` or `cursorHeader`, `param` |
| `nextUrl` | Opens the URL in the answer. | `nextUrlPath` |
| `linkHeader` | Opens the `rel="next"` URL of the `Link` header. | |
| `offset` | Sends how many records were read so far in `param`. Stops at a short or empty page. | `param`, `pageSize` |
| `page` | Sends the page number in `param`. Stops at a short or empty page. | `param`, `pageSize`, `startPage` |

Any type can also stop when `hasMorePath` is `false`. When later pages are asked for differently, `nextRequest`, `nextRecordsPath` and `nextCursorPath` describe them. Leave `param` out when the request uses `{{cursor}}`, `{{offset}}` or `{{page}}` itself, such as in a body.

## Delta

A delta run reads only what changed since the newest `updatedAtPath` value of the last successful run. `delta.type` is one of:

| Type | How the run asks for changes | Keys |
| --- | --- | --- |
| `queryParam` | A query parameter holds the time. | `param`, `format` |
| `header` | A header holds the time, such as `If-Modified-Since`. | `header`, `format` (`http` by default) |
| `request` | A different request, using `{{since}}`. | `request`, `recordsPath`, `pagination` |
| `deltaLink` | Opens the link the source returned at the end of the last run. | `deltaLinkPath` |
| `clientFilter` | Reads everything and keeps the records changed since the last run. | |

`overlapSeconds` reads that much before the last change too, for sources whose clocks or indexes lag. Each endpoint can turn delta off. **Reset watermark** makes the next run a full run.

## Webhooks

| Key | What it is |
| --- | --- |
| `events` | Each has an `id`, a `label`, and the `objects` it runs when it arrives. |
| `eventHeader` or `eventPath` | Where the event name is: a header, or a path in the payload. |
| `challenge` | `slack`, `graph` or `crc`, for sources that verify the URL first. |
| `instructions` | Shown next to the webhook URL: where to paste it in the source. |

## Validation

CluedIn checks a definition when it is saved, and when it is tested in the builder. It rejects a definition with the reasons, for example:

- an object without a request path, or a request whose method isn't `GET`, `POST`, `PUT` or `PATCH`
- paging or delta without the keys its type needs, such as `cursor` paging without `cursorPath` or `cursorHeader`
- a JSON path that isn't valid
- a `forEach` that names an object that doesn't exist, or one that itself has a `forEach`
- an authentication method of an unknown type, or one without what its type needs, such as a `tokenUrl`
- two objects, parameters or authentication methods with the same key
