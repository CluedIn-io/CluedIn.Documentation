---
layout: cluedin
title: Follow what happened with the Feed
parent: Get started
nav_order: 100
permalink: /get-started/feed
content_type: how-to
tags: ["getting-started", "feed"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The Feed is one timeline, newest first, of the data that arrived in CluedIn and of what people and the system did in it. Open it when you come back to CluedIn and want to know what happened since you last looked, without visiting each module in turn.

## Prerequisites

Every signed-in user has the Feed. What it shows depends on what you can already see elsewhere:

- Data arriving and new data sets need access to data sources, the same access the **Ingest** pages need.
- Activity holds the changes you can see in the Global Audit Log. The Feed leaves out system custom jobs, which CluedIn re-creates each time it starts.

## See what happened since your last visit

1. In the side menu, select **Feed**, right below **Home**. A badge on the menu entry counts the items that are new since your last visit.

    ![The Feed page: a summary of what happened since the last visit at 7:55 AM, then today's items marked New above a "You're all caught up" divider]({{ "/assets/images/getting-started/feed/feed-since-last-visit.png" | relative_url }})

1. Read the summary at the top. **Since your last visit** gives:

    | Tile | What it counts |
    | ---- | -------------- |
    | New in the feed | Items in the timeline that are newer than your last visit. |
    | Records received | Records that arrived in your data sets, and in how many batches. |
    | New golden records | Records that processing turned into new golden records. |
    | Merged into existing | Records that processing merged into golden records that already existed. |
    | Data sets added | Data sets created in your data sources. |
    | Actions | Changes made by people and by the system, counted the way the timeline shows them. |

    On your first visit there is no last visit yet, so the summary covers the last 7 days and no item is marked new.

1. Read the timeline. It's grouped by day. Items newer than your last visit carry a **New** badge and come before the **You're all caught up. Earlier:** divider. The timeline has three kinds of item:

    - **Data arriving.** For example, "200 records arrived in Customers". It shows the data source and the number of batches. One item covers one data set for one clock hour. Chips show what processing made of the records: new golden records, records merged into existing ones, unchanged records, quarantined records and failed records. **Not processed yet** means processing hasn't finished with any of them yet.
    - **New data sets**, with who added them.
    - **Activity**, such as "admin changed Data Source". The name links to the object, as in the Global Audit Log. When one person makes many changes of the same kind within a few minutes, the Feed shows one item. For example, creating a mapping adds many vocabulary keys, which appear as "admin created salesforce.account.name and 21 more".

1. To narrow the timeline, use the filters above it:

    - **Everything**, **Data arriving** or **Activity** choose the kind of item.
    - **Only since my last visit** hides everything before your last visit. It's off until you have a last visit.

1. To read further back, select **Load older** at the end of the timeline. To fetch what happened while the page was open, select **Refresh**.

## Verify the result

The menu badge disappears once you open the Feed. On your next visit, the summary starts from this visit. If nothing happened in between, every tile shows 0, and **Only since my last visit** shows **You're all caught up**.

![The Feed on the next visit: all summary tiles at 0, and the "You're all caught up" message with "Only since my last visit" turned on]({{ "/assets/images/getting-started/feed/feed-caught-up.png" | relative_url }})

## What this changes

Opening the Feed records the time of your visit for your user only. It changes nothing else: no data, no golden records, and no other user's Feed. While the page stays open, it keeps marking the items that were new when you opened it. The badge and summary start from the new visit the next time you open the Feed.

The numbers on a data item and in the summary can differ. A data item covers a whole clock hour. If your last visit fell inside that hour, the item counts all of the hour's records, but the summary counts only the records that arrived after your visit.
