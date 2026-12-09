---
layout: cluedin
title: Generate an API token
parent: Administer
nav_order: 60
permalink: /administer/api-token
content_type: how-to
redirect_from: ["/administration/api-token"]
source_path: docs/030-administration/110-api-token.md
tags: ["api token", "api"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

API tokens allow external systems and applications to authenticate and interact with CluedIn programmatically. You can create and manage API tokens directly from the **Administration** section of CluedIn.

## Prerequisites

- You must be signed in to CluedIn Portal.  
- You need appropriate administrative permissions (only administrators can generate or revoke API tokens).  

## Steps to generate an API token

1. **Sign in to CluedIn**.
    - Open your CluedIn environment in your browser and sign in with an account that has administrative privileges.  

2. **Navigate to Administration**.  
   - On the left-hand navigation menu, select **Administration**.  
   - Select **API Tokens** from the options.  

3. **Create a new token**.
   - Select **New Token** or **+ Generate Token**.  
   - Enter a descriptive name for the token (e.g., `Integration_Snowflake_Export` or `MarketingAutomationSync`).  
   - (Optional) Specify a description to clarify its purpose.  

4. **Set token claims**.
   - In the **Claims** section, choose an access level for each claim you want the token to use. The claims and access levels are the same ones used by [role RACI approval controls](/administer/users-and-roles/roles#supported-access-levels), grouped by category. See [Claims](/administer/users-and-roles/claims) for what each claim governs.  
   - Choose the minimum necessary access level for each claim to follow security best practices (e.g., Informed for read-only access instead of Accountable).  

    {:.important}
    A claim left at **None** is not granted to the token. If you don't set any claims, the token can authenticate but won't be able to perform claim-gated actions.

    ![The Claims section of the Create API token panel, with the Duplicates claim set to Responsible and the rest left at None]({{ "/assets/images/administration/api-token/claims.png" | relative_url }})

5. **(Optional) Restrict the token to specific endpoints**.
   - In **Allowed endpoints**, enter the endpoints the token may call, one per line. See [Restrict a token to specific endpoints](#restrict-a-token-to-specific-endpoints) for the syntax.
   - Leave it empty to let the token call every endpoint its claims allow.

6. **(Optional) Bind the token to access control policies**.
   - In **Access control policies**, select one or more [access control policies](/administer/access-control). Requests made with the token then only see the data those policies grant. See [Bind a token to access control policies](#bind-a-token-to-access-control-policies).
   - Leave it empty to not bind the token.

    {:.important}
    Allowed endpoints and access control policies are part of the token itself and cannot be changed after it is generated. To change them, generate a new token and revoke the old one.

    ![The Allowed endpoints and Access control policies fields of the Create API token panel]({{ "/assets/images/administration/api-token/restrictions.png" | relative_url }})

7. **(Optional) Set expiry**.
   - If supported in your version, define an expiry date/time for the token.  
   - Tokens without an expiry remain valid until explicitly revoked.  

8. **Generate the token**.
   - Select **Generate**.  
   - CluedIn will display the newly created token.  

9. **Copy and store the token securely**.  
   - Copy the token value immediately and store it in a secure location (e.g., a password vault).

    {:.important}  
    You will not be able to see the token value again once you leave the page.  

## Restrict a token to specific endpoints

An API token with allowed endpoints can only call those endpoints. A request to any other endpoint is rejected with **403 Forbidden** before it is handled, and the response explains which call was refused:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Endpoint not allowed for this API token",
  "status": 403,
  "detail": "This API token is not allowed to call GET /api/v1/entity. It can only call the endpoints it was restricted to when it was generated."
}
```

Each allowed endpoint is an optional HTTP method followed by a path:

| Allowed endpoint | Matches |
|--|--|
| `POST /upload/api/endpoint/<id>` | Only `POST` requests sending data to that one [ingestion endpoint](/ingest/data-sources/endpoint). |
| `/api/graphql` | Any request to the GraphQL API, with any HTTP method. |
| `GET /api/entity/*` | `GET` requests to `/api/entity/` followed by exactly one more path segment, such as `/api/entity/123`. |
| `/upload/api/endpoint/**` | Any request to any ingestion endpoint, at any depth below `/upload/api/endpoint`. |

Endpoints are matched as follows:

- **Method**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` or `OPTIONS`. Omit the method, or use `*`, to allow every method.
- **Path**: must start with `/`. It is compared segment by segment, ignoring case. A trailing `/` is ignored.
- **Wildcards**: a segment of `*` matches exactly one path segment. A final segment of `**` matches the rest of the path, including nothing. A `*` cannot be part of a segment (for example, `/api/ent*` is not valid).
- **Query string**: never part of the match. An allowed endpoint cannot contain `?` or `#`, and a request matches whatever query string it carries.
- **Path to use**: write the path as you call it on your CluedIn domain, for example `/upload/api/endpoint/<id>` for an ingestion endpoint. The path the receiving service sees after CluedIn's ingress routes the request also works: for example `/ingest/api/endpoint/<id>`, or `/api/graphql` for the GraphQL API you call at `/api/api/graphql`.
- **GraphQL**: GraphQL is restricted at the endpoint level. Allowing `/api/graphql` allows every query and mutation the token's claims permit. Subscriptions over a WebSocket open the same path with `GET`, so allow `GET` (or every method) if the token uses them.

A token can have at most 100 allowed endpoints.

## Bind a token to access control policies

By default, an API token sees all data, whatever [access control policies](/administer/access-control) apply to the user who generated it. When you bind a token to one or more access control policies:

- The token is treated as a member of every rule in the selected policies, and of no other policy. It sees exactly what those policies grant, even when the user who generated it can see more.
- The policies apply even if access control is turned off for your organization.
- If a selected policy is later deactivated or deleted, the token sees less, never more: without any applicable policy, it sees no restricted data.
- The policies apply to both the REST and GraphQL APIs, including search.
- Like every user, the token can always see the record of the user who generated it and the record of your organization.

{:.important}
Binding a token to policies restricts which data it can see. It doesn't grant actions: the token's [claims](#steps-to-generate-an-api-token) still decide what it can do.

## Manage API tokens

- **View Active Tokens**: The **Administration** > **API Tokens** page lists all currently active tokens. The **Author** column shows the user who generated each token.  
- **View Restrictions**: For a token with allowed endpoints or access control policies, select **View restrictions** to see them.  
- **Revoke a Token**: To disable access, select the token, and then select **Revoke/Delete**. Revocation is immediate.  
- **Audit Usage**: Some environments log usage details (last used timestamp, created by). Review periodically to keep tokens up to date.  

## Best practices

- Generate tokens **per integration** (not shared across multiple apps).  
- Store tokens securely and never embed them in plain text or version control.  
- Use **least privilege** when assigning scopes.  
- Restrict tokens used by a single integration to the **endpoints** that integration needs, such as the one ingestion endpoint it sends data to.  
- Revoke tokens when they are no longer needed.  
- Rotate long-lived tokens regularly as part of your security policy.  

## Summary

You can generate an API token in CluedIn by navigating to **Administration** > **API Tokens**, creating a new token with a descriptive name, setting permissions, and securely storing the generated value. API tokens allow safe, authenticated access to CluedIn’s APIs for integrations and automation.
