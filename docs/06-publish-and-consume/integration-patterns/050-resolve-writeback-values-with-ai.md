---
layout: cluedin
title: Resolve writeback values with AI
parent: Integration patterns
grand_parent: Publish & consume
nav_order: 50
permalink: /publish/integration-patterns/resolve-writeback-values-with-ai
content_type: how-to
summary: Let AI turn golden record values into the form a Scheduled Writeback target accepts, for example a country name into its ISO code, with a preview before anything is sent and a record of every value it changed.
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

A target system often refuses a value that means the right thing but is in the wrong form. For example, the golden record says `Country = "Denmark"`, but the target only accepts the ISO code `DK`. **Resolve with AI** fixes this in **Scheduled Writeback**. Before a record is sent, an AI endpoint resolves the value of a field into one the target accepts.

- It only changes the fields you turn it on for.
- You can see what it would do in the preview before anything is sent.
- Each run records every value it changed, the original value, and why.
- A value the AI can't resolve confidently is **never sent**. The record is rejected with the reason, so you can fix it.

## Prerequisites

- An **AI chat endpoint** in your organization, under **AI endpoints**. The same endpoint can serve other AI features.
- Permission to edit Scheduled Writeback (Consume export targets, Consultant or above). Previewing a writeback that resolves values with AI needs the same permission, because the preview calls the AI endpoint.
- A Scheduled Writeback connection and a writeback whose field mapping sends the value, for example **Country** from `organization.address.countryName`.

## Turn on Resolve with AI for a field

1. Go to **Consume** > **Scheduled writeback**, open the connection, and add or edit a writeback.
1. In **Field mapping**, find the field the target is strict about and turn on **Resolve with AI**. It's available for fields mapped from a golden record property or value. A fixed value doesn't need it.
1. In **What {target} expects**, describe the form the target needs, for example `ISO 3166-1 alpha-2 country code, such as DK`. When the target lists the values a field accepts (a picklist or option set), the AI only answers with one of them. The instructions are optional in that case, but still help.
1. In **AI endpoint**, choose the endpoint that resolves the values. You can't save the writeback until you choose one.

![Field mapping with Resolve with AI turned on for Country, the instructions "ISO 3166-1 alpha-2 country code, such as DK", and the AI endpoint chosen](/assets/images/publish/writeback-ai/field-mapping-resolve-with-ai.png)

Values are resolved after the field's own value mapping (**Map a value**). A value the target already accepts, or one you've mapped yourself, isn't sent to the AI.

## Verify the result

### Preview what the AI resolves

Select **Preview** to run the writeback as a dry run on the first matching golden records. Nothing is sent to the target. The **Resolved with AI** column shows each value the AI changed (`country: Denmark → DK`), and hovering over it shows why. A record with a value the AI couldn't resolve shows as **Rejected**, with the reason.

![Preview of a writeback: Denmark, Sweden and United Kingdom resolve to DK, SE and GB, Atlantis is not resolved and the record is rejected, and Globex, already DE, is unchanged](/assets/images/publish/writeback-ai/preview-resolved-with-ai.png)

### Check what a run changed

Each run records what the AI did. Open the writeback's run history:

- The run's result says how many of its records had values resolved by AI, after what happened to them, for example *5 created, 1 rejected (3 with values resolved by AI)*. Those records are already counted as created, updated, waiting for approval or rejected, so the number in brackets isn't added to the others.
- **Values resolved with AI** lists each value once per run: the target field, the golden record value, what it was **Resolved to** (or **Not resolved**), how many records had it, and the AI's reason. When the writeback requires approval, a resolved value waits for approval rather than being sent straight away.

![Runs of a writeback: the run created 5 records and rejected 1, 3 of them with values resolved by AI, and the Values resolved with AI table lists United Kingdom resolved to GB, Atlantis not resolved, Denmark to DK and Sweden to SE, each with the reason](/assets/images/publish/writeback-ai/run-history-resolutions.png)

## If something goes wrong

### The AI can't resolve a value

If the AI isn't sure what a value means, or which value the field takes for it, it doesn't guess. The record isn't sent. It's listed under **Approvals and rejected records** > **Rejected records**, refused by **Value check**, with a reason such as:

> The AI could not resolve Country 'Atlantis' into a value the target accepts: 'Atlantis' is not a country I can identify. Map the value under the field's values, or correct it in the golden record.

Correct the golden record or add a value mapping, then select **Try again**. The record is also written again the next time it changes.

### The AI endpoint can't be reached

This includes the endpoint timing out. The records fail rather than being rejected, and show under **Records that failed** in the run history. The next run tries them again, including records you asked to try again. After 20 records fail in a row, the run stops.

A preview still shows the records, with their values as they are, and says why the values weren't resolved.

### A run reaches its limit of values resolved with AI

A run resolves at most 500 distinct values with AI. When it reaches that limit, it stops at the next record that needs new values, and the run reports "Resolved 500 values with AI, the most one run does; the next run carries on from there." Records aren't rejected for this, and nothing is skipped: the next run starts from that record.

### The AI endpoint was deleted

Approved changes, deletes, and records that need no AI are still sent. The run fails when it reaches a record whose values need resolving, with "The AI endpoint that resolves values no longer exists. Choose another one." Edit the writeback: the builder asks you to choose the AI endpoint again, and **Preview** and **Save** stay unavailable until you do.

## What this changes

Turning on **Resolve with AI** only changes what the writeback sends to the target. Golden records in CluedIn are never changed. Once a resolved value is sent, the target keeps it like any other value. To check the AI's changes before anything is sent, require approval (below).

### Approve resolved values before they're sent

To check the AI's changes before anything reaches the target, turn on **Require approval before sending** for the writeback. Waiting changes show which values the AI changed, for example `country: DK (AI, was Denmark)`, so you can approve or discard them.

![Waiting for approval: changes with country DK, SE and GB marked as resolved by AI from Denmark, Sweden and United Kingdom, and Atlantis Holdings rejected](/assets/images/publish/writeback-ai/approval-resolutions.png)

## What is sent to the AI

The AI gets only what it needs to resolve the values:

- each field's key, label and type
- your instructions
- the values the target accepts, when it lists them
- the distinct values to resolve

It doesn't get whole golden records. Each distinct value is asked about once per run, and a run resolves at most 500 values. Answers aren't kept in the endpoint's cache. AI usage shows in the usage and spend dashboard as **AiWritebackValueResolver**.
