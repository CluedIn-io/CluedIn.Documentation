---
layout: cluedin
title: Add a writeback
parent: Scheduled writeback
grand_parent: Publish & consume
nav_order: 30
permalink: /publish/scheduled-writeback/add-a-writeback
content_type: how-to
tags: ["consume", "data export", "writeback"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Add a writeback to a connection to choose which golden records CluedIn writes to one object of the target, whether it creates, updates and deletes records there, how golden record values map to the object's fields, and when it runs. For the rules a writeback follows on each run, see [How scheduled writeback works](/publish/scheduled-writeback/how-scheduled-writeback-works).

## Prerequisites

- The **Export Targets** claim at the **Consulted** level or higher. See [Claims](/administer/users-and-roles/claims#consume).
- A [connection](/publish/scheduled-writeback/connect-a-target) to the target, signed in.
- For Update and Delete: a vocabulary key or an entity code origin on the golden records that holds each record's ID in the target. Usually it comes from ingesting the same system. Records the writeback creates itself are remembered without one.

## Inputs

| Field | Required | What it accepts | Example |
|--|--|--|--|
| **Object** | Required | One of the target's objects. | **Contacts** |
| **Name** | Optional | The writeback's name. Defaults to the object's name. | `Customers to HubSpot` |
| **Business domain** | Optional | The business domain of the golden records to write. Empty means every business domain. | `Person` |
| **Condition** | Optional | Rules the golden records must match, built like a stream's filter. Empty means every golden record of the business domain. | `user.contactType` equals `Customer` |
| **Records to send on each run** | Required | **Only those changed since the last run** (default) or **Every matching record**. | On |
| **Create**, **Update**, **Delete** | At least one | The operations to perform. An operation the target does not support for the object cannot be turned on. | Create and Update |
| **Delete a target record** | Required with Delete | **When a golden record this writeback wrote no longer matches it**, or **When a golden record matches a delete condition** (then a **Delete condition** is required). | No longer matches |
| **The ID is in** | Required with Update or Delete | **A golden record property** (then a **Property**, a vocabulary key) or **An entity code** (then an **Entity code origin**). | Property `hubspot.contact.id` |
| Field mapping | At least one field | For each **Target field**: **Golden record property** (a vocabulary key), **Golden record** (its name, ID or business domain) or **Fixed value**. Fields the target needs to create a record are added for you, marked *required to create*. **Other field…** maps a field that is not listed. | `email` ← `user.email` |
| **Schedule** | Required | **Every** a number of minutes, **Cron** (UTC) or **Manual only**. | Every 60 minutes |
| **Enabled** | Required | Whether the schedule runs. | On |

## Add a writeback

1. On the navigation pane, go to **Consume** > **Scheduled writeback**, and then select the connection.

1. Select **Add writeback**.

1. Under **Target object**, choose the **Object**, and optionally change the **Name**.

1. Under **Golden records**, choose the **Business domain**, and select **Add a rule** to add a **Condition** if you want only some of its golden records.

    ![The writeback builder: the Target object card and the Golden records card with business domain, condition and the records sent on each run]({{ "/assets/images/consume/scheduled-writeback/writeback-builder.png" | relative_url }})

1. Under **Operations**, choose **Create**, **Update** and **Delete**. With **Delete**, choose when a target record is deleted; for **When a golden record matches a delete condition**, add the **Delete condition**.

    ![The Operations card with Create, Update and Delete selected, and the choice of when a target record is deleted]({{ "/assets/images/consume/scheduled-writeback/operations.png" | relative_url }})

1. Under **Target record ID**, choose where the golden record keeps the ID of its record in the target, and the **Property** or **Entity code origin**.

    With Update or Delete on and no ID chosen, the card shows **Target ID mapping required**, and the writeback cannot be saved.

    ![The Target record ID card showing the error Target ID mapping required, with the empty Property field marked]({{ "/assets/images/consume/scheduled-writeback/target-id-required.png" | relative_url }})

1. Under **Field mapping**, map each target field to a golden record value. Select **Add field** for more.

    ![The Field mapping card: Email, First name, Last name and Phone mapped from golden record properties]({{ "/assets/images/consume/scheduled-writeback/field-mapping.png" | relative_url }})

1. Under **Schedule**, choose when the writeback runs, and whether it is **Enabled**.

1. Under **Preview**, select **Preview** to check the result before saving. See [Verify the result](#verify-the-result).

1. Select **Add writeback**. If the button is unavailable, **Before you can save** lists what is missing.

## Verify the result

**Preview** reads the first matching golden records and shows, without sending anything, what the writeback would do with each: **Create**, **Update**, **Delete** or **Skip** with the reason, the target ID, and the request. Select **View request** on a row to see its full request body. With a delete condition, the golden records matching it are listed separately.

![The preview: the operation, target ID and request for each golden record, and the full request of one record]({{ "/assets/images/consume/scheduled-writeback/preview.png" | relative_url }})

After saving, the writeback is listed on the connection page with its schedule. Select **Run now** (the play button) to run it at once; it starts within a minute. Its **Last run** shows the status and what was created, updated, deleted, skipped and failed, and **In target** the number of target records it has written. **Run history** lists the last 25 runs and the golden records that failed, with the error from the target.

![The run history: each run's start time, status, trigger, the records it read and the result]({{ "/assets/images/consume/scheduled-writeback/run-history.png" | relative_url }})

A run's **Succeeded** status means it finished; records that failed are counted in the result and listed under **Records that failed**.

## What this changes

Saving a writeback saves its configuration and schedule. Each run then **changes records in the target system**: it creates records, overwrites the mapped fields of existing records, and, with Delete on, deletes records. CluedIn cannot undo these changes in the target. Golden records in CluedIn are not changed.

Turning **Enabled** off stops the schedule; **Run now** still works. **Send all records again** makes the next run read every matching record once. Deleting a writeback stops it; the records it already wrote stay in the target.

## If something goes wrong

| Message or symptom | What it means and what to do |
|--|--|
| **Target ID mapping required** | Update or Delete is on, but no ID source is chosen. Choose the property or entity code origin that holds the target ID, or turn Update and Delete off. |
| *Map {field}: the target needs it to create a record.* | Create is on and a field the object requires is not mapped. Map it. |
| *The condition uses {key}, which is not a vocabulary key.* | A rule uses a key that is not a vocabulary key. Choose an existing vocabulary key. |
| A record is skipped with *It has no value for {field}, which creating a record needs* | The golden record has no value for a required field. It is created once it has one. |
| A record is skipped with *It has no target ID to delete* | It matches the delete condition, but the target has no record of it. Nothing to delete. |
| The run failed with *Stopped after 20 records failed in a row* | The target rejects every record, often because of a wrong field name or missing permission. See **Records that failed** in **Run history** for the target's error. |
| The writeback shows **Needs attention** | Its settings no longer fit the target, for example after the target was changed. Open it to see what is missing. |
