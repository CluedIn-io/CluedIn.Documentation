---
layout: cluedin
title: Share an authentication link
parent: Connectors
grand_parent: Ingest
nav_order: 50
permalink: /ingest/connectors/authentication-links
content_type: how-to
tags: ["integration", "scheduled ingest", "authentication"]
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

A Scheduled Ingest connection can only run once it is authenticated with its source. Often the person who sets up the connection doesn't hold the source's credentials, for example an admin account in Vanta, and the person who does hold them may not have a CluedIn account. In that case, generate an **authentication link** and send it to the credential owner. They open it, sign in to the source or enter its credentials, and the connection is authenticated. They never need to sign in to CluedIn.

## Prerequisites

- A Scheduled Ingest connection, saved with the authentication method it should use. Its parameters, such as a base URL or tenant, must already be set; the link only asks for credentials.
- For a source that signs in with OAuth, the connection's OAuth app (client ID and client secret) should already be registered, with the connection's redirect URL. If the connection has no client ID yet, the link page asks the credential owner for one.
- The **Consultant** level or above on **Integrations > Configured integrations**.

## Inputs

| Field | Required | Default | Accepts |
|---|---|---|---|
| Valid for | Optional | 24 hours | 1 hour, 24 hours or 7 days |

## Generate the link

1. Go to **Ingest > Scheduled ingest** and open the connection.
2. In the **Authentication link** card, choose how long the link is valid for, and then select **Generate authentication link**.

    ![The Authentication link card showing the status Waiting for authentication, the creation and expiry times, the generated link with a copy button, the Valid for options, and the Generate new link and Revoke link buttons]({{ "/assets/images/integration/ingest-auth-link/generated-link.png" | relative_url }})

3. Copy the link and send it to the credential owner. **The link is shown only once.** CluedIn stores only a hash of it, so if you lose it, generate a new one.

## What the credential owner does

When the credential owner opens the link, they see a page outside the CluedIn application that names the connection and the source:

- **OAuth sources:** they select **Sign in to <source>**, sign in to the source, and approve access. The source then returns them to a page confirming that authentication is complete.

    ![The page the link opens for an OAuth source: Authenticate CluedIn with Acme Compliance, with a Sign in to Acme Compliance button and the link's expiry]({{ "/assets/images/integration/ingest-auth-link/owner-sign-in.png" | relative_url }})

- **Other sources** (API key, basic authentication, client credentials, login): they enter the credentials and select **Save credentials**. CluedIn tests the credentials against the source first and keeps them only if the source accepts them. If it doesn't, the page asks them to check the credentials and try again.

    ![The page the link opens for an API key source, showing that the source did not accept the credentials and the API key field to enter them again]({{ "/assets/images/integration/ingest-auth-link/owner-credentials.png" | relative_url }})

## Verify the result

The **Authentication link** card on the connection refreshes on its own while the link is waiting:

| Status | Meaning |
|---|---|
| **Waiting for authentication** | The link has not been used yet, or the last attempt failed. If it failed, the card shows why, for example that the owner denied access or the source rejected the credentials. |
| **Completed** | The owner authenticated. The card shows when, and the connection's **Authentication** shows **Connected**. Its endpoints can now be run and scheduled. |
| **Expired** | The link was not used in time. Generate a new one. |

![The Authentication link card with the status Completed and the time it completed, above a connection whose Authentication shows Connected]({{ "/assets/images/integration/ingest-auth-link/completed-link.png" | relative_url }})

## What this changes

- Completing the link stores the credentials, or the OAuth tokens, with the connection, encrypted like credentials entered on the connection itself. CluedIn users never see them.
- A link works for **one connection only**: the connection it was generated for, in your organization. It can be used **once**. After that, it says it was already used.
- **Generate new link** replaces the previous link, which stops working. **Revoke link** makes a waiting link stop working. Changing the connection's authentication method also revokes it.
- A failed or cancelled attempt changes nothing on the connection. The link stays usable until it expires, so the owner can try again.

## If something goes wrong

| The owner sees | What it means | What to do |
|---|---|---|
| This link is not valid | The link was replaced, revoked, or copied incompletely, or the connection was deleted. | Generate a new link and send it again. |
| This link has expired | The link's validity period has passed. | Generate a new link, valid for longer if needed. |
| This link was already used | The connection was already authenticated with this link. | If it needs to be authenticated again, generate a new link. |
| Authentication was not completed | The sign-in at the source was denied or cancelled, or the source did not issue a token. | The owner can open the same link again to retry. The reason appears on the connection's card. |
