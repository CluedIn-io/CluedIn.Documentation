---
layout: cluedin
title: How scheduled writeback works
parent: Scheduled writeback
grand_parent: Publish & consume
nav_order: 10
permalink: /publish/scheduled-writeback/how-scheduled-writeback-works
content_type: concept
tags: ["consume", "data export", "writeback"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Scheduled writeback sends golden records to a system through that system's own API, and decides per record whether to create, update or delete a record there. This page explains the parts it is made of and the rules it follows on every run.

## Targets, connections and writebacks

| Part | What it is |
|--|--|
| **Target** | A system CluedIn can write to, and how: its address, how to sign in to it, and for each of its **objects** (contacts, accounts, deals and so on) the request that creates, updates and deletes one record. CluedIn comes with [built-in targets](/publish/scheduled-writeback/connect-a-target#built-in-targets) for 24 systems, including Salesforce, HubSpot, Dynamics 365, Business Central, NetSuite, SAP Business One, ServiceNow, Zendesk and Okta. You can [build a custom target](/publish/scheduled-writeback/build-a-custom-target) for any other REST API, yourself or with AI, or change a built-in one. |
| **Connection** | One signed-in account of a target: its name, its credentials and the target's settings (for example, the Salesforce instance URL). A connection holds one or more writebacks. |
| **Writeback** | One object of the target, the golden records written to it, what happens to them, how their values map to the object's fields, and when it runs. |

The word *target* here is not an [export target](/publish/export-targets). Export targets receive streams; scheduled writeback targets are configured on the **Scheduled writeback** page and are not listed under **Export targets**.

## What a writeback does with a golden record

On each run, a writeback reads the golden records it selects (a business domain and an optional rule condition) and decides one operation per record:

| The golden record… | Operation |
|--|--|
| has no target ID | **Create** a record in the target. |
| has a target ID | **Update** that record. |
| was written by this writeback before and no longer matches its selection (delete mode **When a golden record this writeback wrote no longer matches it**) | **Delete** that record. |
| matches the delete condition (delete mode **When a golden record matches a delete condition**) | **Delete** that record. The record is not created or updated in the same run. |

A record is skipped, with the reason shown in the preview and the run history, when the operation it needs is turned off, when it has no value for a field the target needs to create a record, or when it should be deleted but has no target ID.

A field whose golden record value is empty is left out of the request, so an update never clears a value in the target.

Before sending a create or update, CluedIn checks the values of fields that only accept certain values, such as picklist, select and lookup fields, against the values the target lists. A value given as an accepted value's label, or in another case, is sent as the accepted value. A record with a value the field does not accept is **rejected** and not sent. So is a record the target refuses. A rejected record does not hold the writeback back; it is listed with the reason and written again once it changes or someone selects **Try again**. See [Handle rejected records](/publish/scheduled-writeback/add-a-writeback#handle-rejected-records).

A writeback can **require approval**: runs then hold their changes until someone approves them, for targets without an approval workflow of their own. See [Approve changes before they are sent](/publish/scheduled-writeback/add-a-writeback#approve-changes-before-they-are-sent).

## The target record ID

Update and Delete are sent to one record in the target, so CluedIn has to know that record's ID. A writeback takes it from:

- **A golden record property**: a vocabulary key that holds the ID, for example one that ingestion mapped from the same system.
- **An entity code**: the value of the golden record's entity code with a given origin, for example `/Contact#HubSpot`.

Records that the writeback itself created are remembered too, with the ID the target returned, so the next run updates them instead of creating them again.

**A writeback with Update or Delete turned on must have a target ID mapping.** Without one it cannot be saved: the **Target record ID** card shows *Target ID mapping required*, and the save button lists what is missing.

## Which records a run sends

- **Only those changed since the last run** (the default). A run reads the golden records processed since the last record it wrote. If a record fails, the next run starts from that record again.
- **Every matching record**. Every run reads every golden record the writeback selects.

**Send all records again** on a writeback makes its next run read every matching record once, then carry on with changes only. Records the target already has are updated, not created again.

A run writes at most 50,000 records; the next run carries on from there. A run stops when 20 records in a row fail, and the run history keeps the last 25 runs of each writeback.

## Schedules

A writeback runs on its own schedule: **Every** a number of minutes, a **Cron** expression (in UTC), or **Manual only**. **Run now** starts a run at any time. Runs start at the next whole minute, so a run you start appears within a minute.
