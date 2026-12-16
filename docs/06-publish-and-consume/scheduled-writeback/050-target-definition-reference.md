---
layout: cluedin
title: Target definition reference
parent: Scheduled writeback
grand_parent: Publish & consume
nav_order: 50
permalink: /publish/scheduled-writeback/target-definition-reference
content_type: reference
tags: ["consume", "data export", "writeback"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

A scheduled writeback target is a JSON definition. You edit it when you [build a custom target](/publish/scheduled-writeback/build-a-custom-target). The connection part (base URL, settings, sign-in and test request) has the same shape as a scheduled ingest source.

## Target

| Property | Required | Description |
|--|--|--|
| `id` | Required | Lower case letters, digits and dashes, at most 36. Saving a target with the ID of an existing one replaces it for your organization. |
| `name` | Required | The name shown in the catalog. |
| `description`, `category` | Optional | Shown on the target's tile. |
| `logo` | Optional | A `data:` URL of an image. |
| `baseUrl` | Required | The absolute `http` or `https` address requests are relative to. |
| `headers` | Optional | Headers sent with every request. |
| `parameters` | Optional | Settings a connection asks for, used as `{{param.x}}`: each with `key`, `label`, and optionally `description`, `placeholder`, `default`, `required`. |
| `auth` | Required | One or more sign-in methods. See [Sign-in methods](#sign-in-methods). |
| `test` | Optional | The request **Test connection** sends. |
| `objects` | Required | At least one object the target can write. See [Object](#object). |

## Sign-in methods

Each method has an `id`, a `type`, a `label`, and optionally a `description` shown to the person connecting. `fields` are the values the person connecting fills in, each with `key`, `label`, and optionally `description`, `placeholder`, `secret` and `required` (default `true`); they are used as `{{auth.x}}`. `headers` and `query` are added to every request.

| `type` | Other properties |
|--|--|
| `apiKey` | `fields`, and `headers` or `query` that send them, such as `"Authorization": "Bearer {{auth.token}}"`. |
| `basic` | `fields`, and `basic` with the `username` and `password` templates, such as `{ "username": "{{auth.user}}", "password": "{{auth.password}}" }`. |
| `oauth2ClientCredentials` | `tokenUrl`, `scopes`, `scopeSeparator`, `clientAuthentication` (`body` or `basic`). Client ID and secret fields are added when not declared, and requests send `Authorization: Bearer {{auth.accessToken}}` unless `headers` says otherwise. |
| `oauth2AuthorizationCode` | As `oauth2ClientCredentials`, plus `authorizeUrl` and `authorizeParameters`. The person connecting signs in through the system's own page; the redirect URI to register is shown when choosing the method. |
| `session` | `login`: a request that signs in, whose answer's cookies (`sessionCookies`) or token (`sessionTokenPath`, used as `{{auth.sessionToken}}`) are sent with every request. CluedIn signs in again when the system answers 401. |

## Object

| Property | Required | Description |
|--|--|--|
| `id`, `name` | Required | The object's ID and name, such as `contacts` and `Contacts`. |
| `description`, `group` | Optional | Shown when choosing the object. |
| `idField` | Optional | The name of the record ID in the target, such as `hs_object_id`. Shown when choosing where a golden record keeps it. |
| `fields` | Optional | Known fields, offered when mapping: `key`, `label`, and `required: true` for a field the target needs to create a record. Any other field can be mapped too. |
| `create` | Optional | The create request, and `idPath`: where the new record's ID is in the response, such as `id` or `Contacts[0].ContactID`. For an API that answers a create without a body, use `idHeader` instead: the response header with the new record's URL or ID, such as `Location`. CluedIn uses the URL's last segment, or the key of an OData entity URL such as `accounts(…)`. Without `idPath` or `idHeader`, records the writeback creates are not remembered. |
| `update`, `delete` | Optional | The update and delete requests. They must contain `{{record.id}}` in the path, query or body. |

An object needs at least one of `create`, `update` and `delete`.

An operation an object does not define cannot be turned on in its writebacks.

## Requests

A create, update or delete request has a `method` (`POST`, `PUT`, `PATCH` or `DELETE`), a `path` relative to `baseUrl` (or an absolute URL), and optionally `query`, `headers`, a `body`, and `bodyType`: `json` (the default) or `form`. A query parameter whose value is empty is left out.

## Placeholders

| Placeholder | Value |
|--|--|
| `{{record.id}}` | The record's ID in the target. |
| `"{{record.fields}}"` | The mapped fields as one JSON object. Use it as a whole JSON value, in quotes, such as `"properties": "{{record.fields}}"`. Empty fields are left out. |
| `{{record.fields.x}}` | One mapped field. |
| `{{record.entityId}}` | The golden record's ID in CluedIn. |
| `{{record.name}}` | The golden record's name. |
| `{{param.x}}` | The connection's setting `x`. |
| `{{auth.x}}` | The sign-in field `x`; `{{auth.accessToken}}` is the access token of an OAuth sign-in. |

## Example

The HubSpot target's contacts object:

```json
{
  "id": "contacts",
  "name": "Contacts",
  "group": "CRM",
  "idField": "hs_object_id",
  "fields": [
    { "key": "email", "label": "Email", "required": true },
    { "key": "firstname", "label": "First name" },
    { "key": "lastname", "label": "Last name" }
  ],
  "create": {
    "request": {
      "method": "POST",
      "path": "/crm/v3/objects/contacts",
      "body": { "properties": "{{record.fields}}" }
    },
    "idPath": "id"
  },
  "update": {
    "request": {
      "method": "PATCH",
      "path": "/crm/v3/objects/contacts/{{record.id}}",
      "body": { "properties": "{{record.fields}}" }
    }
  },
  "delete": {
    "request": { "method": "DELETE", "path": "/crm/v3/objects/contacts/{{record.id}}" }
  }
}
```
