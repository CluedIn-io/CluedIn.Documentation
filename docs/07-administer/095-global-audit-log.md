---
layout: cluedin
title: Global audit log
parent: Administer
nav_order: 95
permalink: /administer/global-audit-log
content_type: how-to
tags: ["administration", "audit log", "global audit", "ai", "what happened since"]
last_modified: 2026-12-09
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

**Global Audit Logs** (available from the administration menu) lists every configuration change that users and the system made in CluedIn: rules, streams, export targets, data sources, vocabularies, deduplication projects, glossary terms, access control, AI agents, and more. Each entry shows the object that changed, the action, the changed properties, who made the change, and when. From this page you can filter the log by date and object type, export it to CSV, and revert changes that can be reverted.

If you have been away, or want a quick briefing before a review, **What happened since** uses AI to summarize everything recorded in the global audit log from a date and time you choose up to now. Instead of reading entries one by one, you get a short overview, the meaningful changes grouped by area (who changed what), and anything worth a second look, such as deletions, access control changes, or disabled rules.

## Prerequisites

- Access to **Global Audit Logs** in the administration menu. You only see, and the summary only covers, changes to the kinds of objects your roles allow you to view.
- A chat AI endpoint configured for your organization. See [Configure AI settings](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-ai-settings). Without one, you can still see whether anything changed, but not a summary.

## Summarize what happened since a point in time

1. On the **Global Audit Logs** page, select **What happened since** in the toolbar.

1. In the panel that opens, in **Since**, choose the date and time to start from. It defaults to 24 hours ago, and it can't be in the future.

1. Select **Summarize**.

    CluedIn reads the audit log entries recorded from that point until now and generates a summary. This can take a few seconds.

1. To summarize a different period, change **Since** and select **Summarize again**.

## Verify the result

The summary appears in the panel, below the date. The line above it tells you how many changes it is based on and since when.

![The What happened since panel showing an AI summary of recent audit log activity]({{ "/assets/images/administration/global-audit-log/what-happened-since-summary.png" | relative_url }})

At most the **200 most recent** changes in the period are summarized. If more changes were recorded, the line above the summary says so – choose a later start time to cover a shorter period in detail.

The summary is AI-generated. Use the audit log entries on the page to confirm the details before acting on them.

## What this changes

Nothing. Summarizing only reads the audit log; it doesn't change, revert or record anything. The summary isn't saved – it's gone when you leave the page.

Each summary is one request to your organization's AI endpoint, in the same way as other AI features in CluedIn, and counts towards your organization's AI usage and spend limits. The AI endpoint receives the display names of the people who made the changes, the names of the changed objects, and the changed values (long values are shortened). It doesn't receive email addresses or internal IDs.

## If something goes wrong

| You see | What it means | What to do |
|---|---|---|
| **No activity found** | Nothing was recorded in the global audit log, among the objects you can view, since the date and time you chose. No AI request is made. | Choose an earlier date and time. |
| **No AI endpoint is configured** | Changes were recorded, but your organization doesn't have a chat AI endpoint to summarize them with. The message says how many changes there were. | Ask an administrator to [configure an AI endpoint](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-ai-settings). |
| **We couldn't generate the summary** | The AI endpoint couldn't be reached, returned an error, or returned an empty summary – for example, because your organization's AI spend limit has been reached. | Try again in a moment. If it keeps happening, ask an administrator to test the AI endpoint. |
