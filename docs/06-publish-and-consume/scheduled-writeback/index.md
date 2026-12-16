---
layout: cluedin
title: Scheduled writeback
parent: Publish & consume
nav_order: 25
has_children: true
permalink: /publish/scheduled-writeback
content_type: landing
summary: "Scheduled writeback creates, updates and deletes records in a system such as Salesforce or HubSpot from your golden records, on a schedule, through that system's own API."
tags: ["consume", "data export", "writeback"]
---

Scheduled writeback is the mirror image of scheduled ingest. You connect a target system once, then add writebacks to it. Each writeback takes the golden records it selects and creates, updates and deletes the matching records in one object of the target (for example, HubSpot contacts) on a schedule.

Use it when the system you write to has a REST API of its own and you want CluedIn to maintain records there: creating the records the target does not have yet, keeping the ones it has up to date, and removing the ones that no longer qualify. To send golden records to a database, a file or a message bus, use a [stream](/publish/streams) instead.

Read [How scheduled writeback works](/publish/scheduled-writeback/how-scheduled-writeback-works) first, then [connect a target](/publish/scheduled-writeback/connect-a-target) and [add a writeback](/publish/scheduled-writeback/add-a-writeback). If the system you need is not in the list, [build a custom target](/publish/scheduled-writeback/build-a-custom-target) for it.

