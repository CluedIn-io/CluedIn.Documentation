---
layout: cluedin
title: Connect a target
parent: Scheduled writeback
grand_parent: Publish & consume
nav_order: 20
permalink: /publish/scheduled-writeback/connect-a-target
content_type: how-to
tags: ["consume", "data export", "writeback"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Connect a target to give CluedIn a signed-in account of the system you want to write golden records to. A connection on its own writes nothing: records are written once you [add a writeback](/publish/scheduled-writeback/add-a-writeback) to it.

## Prerequisites

- The **Export Targets** claim at the **Consulted** level or higher, to create and change connections; **Informed** is enough to view them. See [Claims](/administer/users-and-roles/claims#consume).
- An account in the target system that can create, update and delete the records you want to write, and its credentials: an API key or token, a client ID and secret, or an account to sign in with. Each target's sign-in options say which permissions (scopes) it needs.
- For a system that is not in the list, a [custom target](/publish/scheduled-writeback/build-a-custom-target).

## Inputs

| Field | Required | What it accepts | Example |
|--|--|--|--|
| **Name** | Required | The connection's name in the list of connections. | `HubSpot (production)` |
| Sign-in method | Required when the target offers more than one | One of the target's sign-in methods. | **Private app access token** |
| Credentials | Required | The fields of that method. Secret values are not shown again once saved. | `pat-na1-…` |
| Settings | Depends on the target | The target's own settings, such as the instance URL. | `https://acme.my.salesforce.com` |

## Connect a target

1. On the navigation pane, go to **Consume** > **Scheduled writeback**.

    The page lists your connections and, under **Targets**, the systems you can write to.

    ![The Scheduled writeback page, with the Connections table and the Targets catalog of built-in and custom targets]({{ "/assets/images/consume/scheduled-writeback/home.png" | relative_url }})

1. Under **Targets**, select the target.

1. Enter a **Name**, choose the sign-in method, and fill in its fields and any settings.

    ![The Connect to HubSpot page, with the connection name and the Authentication card showing the private app access token]({{ "/assets/images/consume/scheduled-writeback/connection-editor.png" | relative_url }})

1. Select **Test connection**. CluedIn signs in and calls the target, and shows whether it worked.

    For a method that signs in through the target's own page (OAuth sign-in), there is nothing to test yet: save the connection, then select **Connect** on the connection page and sign in.

1. Select **Create connection**.

## Verify the result

The connection page opens. Its **Authentication** shows **Connected** when CluedIn can sign in. A connection that still needs a sign-in shows *This connection is not signed in yet*, and its writebacks do not run until you select **Connect** and sign in.

![A connection page: the Authentication status, the totals written so far, and the table of its writebacks]({{ "/assets/images/consume/scheduled-writeback/connection.png" | relative_url }})

## What this changes

Creating a connection only saves it and its credentials. Nothing is read from or written to the target until a writeback runs.

Deleting a connection deletes its writebacks and their schedules. It does not delete anything in the target.

## If something goes wrong

| Message or symptom | What to do |
|--|--|
| The test fails with an HTTP status such as 401 or 403 | The credentials are wrong or lack a permission (scope) the target needs. Check them in the target system and test again. |
| **Connect** returns to the connection page with an error | The OAuth app's redirect URI must be the one the sign-in method shows. Add it to the app in the target system. |
