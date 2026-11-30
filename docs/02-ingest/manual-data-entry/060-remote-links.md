---
layout: cluedin
title: Remote links
parent: Manual data entry
grand_parent: Ingest
nav_order: 60
permalink: /ingest/manual-data-entry/remote-links
content_type: how-to
last_modified: 2026-11-30
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

A remote link lets people outside CluedIn add records to a manual data entry project without signing in—for example, a supplier filling in their own details, or a colleague in another team sending a list of new customers. You send them a link to the project's **form** (one record at a time) or **table** (several records at once, which can be pasted from Excel). Every record sent through a link waits on the project's **Approval** tab until a steward approves it.

## Prerequisites

- Permission to manage the manual data entry project (the same permission as creating its form fields).
- At least one [form field](/ingest/manual-data-entry/configure-a-manual-data-entry-project#create-form-fields) in the project.

## Create a remote link

1. In the manual data entry project (or a session of it), select **Share remote link**.

1. Under **Share**, select **Form (one record at a time)** or **Table (several records at once)**.

1. (Optional) Enter a **Name** that says who the link is for, such as *Supplier onboarding*. It shows in the list of links and as the author of the records.

1. (Optional) Select the date the link **Expires on**. After that day, the link stops working.

1. Select **Create link**, and then select **Copy**.

    ![The Remote links panel: a Form link named Supplier onboarding has just been created and its link is ready to copy, above the list of links with their mode, status and number of records sent]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-remote-links.png" | relative_url }})

    For security, CluedIn keeps only a fingerprint of the link, so the link itself is shown only now. Copy it and send it to the people who should use it. If you lose it, create another link.

The **Links** list shows each link with its mode, whether it is active, revoked or expired, and how many records were sent through it.

## What people see

Anyone who opens the link sees the project's title and description and its form fields, without the CluedIn menus and without signing in.

- **Form**: they fill in the fields and select **Send**. Required fields and validation rules are checked as in CluedIn, before the record is sent and again when it arrives. They can then select **Add another**.

    ![A remote form for Customer onboarding with Name, Country, State/Region, City and Postal code filled in, and a calculated Notes field showing Harbour Supplies (BRISBANE, 2001)]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-remote-form.png" | relative_url }})

- **Table**: they type into the rows, or paste rows copied from Excel, and select **Send**. Only the rows with values are sent. The table uses the same keyboard shortcuts as Excel, including the fill handle.

    ![A remote table with two rows, Alpha Freight and Beta Logistics, pasted from Excel]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-remote-table.png" | relative_url }})

On a remote link:

- Fields whose values come from a glossary term, golden records or a lookup are typed in freely, because those lists can only be read when signed in to CluedIn. Pick lists, including cascading ones, work as in CluedIn.
- Identifier seeds are not shown: each record gets the next value when it arrives.
- [Calculated fields](/ingest/manual-data-entry/calculated-fields) are shown as they are computed, and computed again when the record arrives.

## Verify the result

- The person who sends a record sees *Thank you: your record was sent for review*. That means the record was accepted and is waiting for approval, not that it is in CluedIn yet.
- In CluedIn, the record appears on the project's **Approval** tab, and the project's owners are notified. In **Share remote link**, the number of records sent through the link goes up.

## What this changes

- Creating a link only saves the link. Nothing is sent to CluedIn until someone sends records through it.
- Records sent through a remote link always wait for approval, even if the project doesn't require approval for records added in CluedIn. Only approved records are processed into golden records.
- The records are added as the person who created the link, with the link's name.
- Identifier seed values are handed out when the records arrive, and aren't reused if a record is rejected.

## Revoke a link

To stop a link from working, select **Share remote link**, and then select **Revoke** next to the link. The link stops working immediately; records already sent are kept. People who open a revoked or expired link are told it is no longer valid.

## If something goes wrong

| What people see | What it means | What to do |
|--|--|--|
| *This link is not valid, or has expired* | The link was revoked, has expired, was copied incompletely, or its project was deleted. | Create a new link and send it. |
| *Some values need your attention* | A required field is empty, or a value breaks one of the field's validation rules. | Fix the highlighted fields and send again. |
| *Too many requests* | Many requests came from the same address, or to the same link, in a few minutes. | Wait a few minutes and try again. |
| *The form sends one record at a time*, or *At most 200 records can be sent at once* | Too many records in one submission. | Send them in smaller batches. |

## Security

- A link contains a long random secret. CluedIn stores only a fingerprint of it, never the link itself.
- A link only lets people read the project's form and send records to it. It doesn't show any records or other CluedIn data.
- The number of requests from one address and to one link is limited, and the form can send one record at a time, the table up to 200.
- Treat a link like a password: anyone who has it can send records until it is revoked or expires. Set an expiry date when you can.
