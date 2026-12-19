---
layout: cluedin
title: Feed
parent: Govern & improve
nav_order: 85
permalink: /govern/feed
content_type: concept
tags: ["feed", "activity", "golden records", "related records", "hierarchy", "audit log", "data arriving"]
last_modified: 2026-12-19
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The **Feed** shows everything that happened in CluedIn, newest first:
- data arriving from your sources,
- data sets being added,
- the actions people and the system took,
- the records added and changed around your golden records.

**To open the Feed**

- On the navigation pane, go to **Feed**. The badge on the menu item shows how many items are new since your last visit.

## What the feed shows

At the top, a summary counts what happened since your last visit, or in the last 7 days on your first visit: the records received, the new golden records, the records merged into existing golden records, the data sets added, and the actions taken. The summary is kept for up to 30 seconds, so a few seconds can pass before it catches up with the items below it.

Below it, items are grouped by day:

| Item | What it shows |
|---|---|
| **Data** | Records that arrived in a data set, how many became new golden records or were merged into existing ones, and how complete the data set is. |
| **New data set** | A data set someone added, and its data source. |
| **Activity** | Something a person or CluedIn did, for example creating a rule or changing a role, from the Global Audit Log. |
| **Related records** | The records added and changed below a golden record in a day. See [Related records](#related-records). |

Use **Everything**, **Data arriving** and **Activity** to choose which items to show. Related records show under **Everything** and **Data arriving**. Turn on **Only since my last visit** to hide what you've already seen.

## Related records

Rather than listing every record that was added or changed, the feed sums them up around the golden record they belong to. For example, when three people joined Microsoft and sent four emails, the feed shows one item:

> 7 related records added or changed around **Microsoft**
> - 4 new Mail records — through records associated with Microsoft
> - 3 new Person records — associated with Microsoft

![The feed, with a related records item for Contoso and one for Microsoft]({{ "/assets/images/governance/feed/feed-related-records.png" | relative_url }})

A related records item:

- **Counts the records below the golden record, two levels down.** These are the records that are related to it (its children, such as the people who work for an organization) and the records related to those (their children, such as the emails those people sent). The item says whether the records are associated with the golden record directly, through its related records, or both.
- **Counts per business domain.** Each business domain gets its own line, saying how many records are new that day and how many already existed and were updated.
- **Lists the records behind each count.** Select **Show** to see the most recent records of a business domain, each linked to its golden record.
- **Covers one day.** A golden record gets at most one item a day.

![A related records item, with the records behind each count shown]({{ "/assets/images/governance/feed/feed-related-records-expanded.png" | relative_url }})

To keep the feed readable:
- On the full feed, a golden record only gets an item when at least two records were added or changed around it that day.
- When a golden record's related records are already counted in a bigger item the same day, they are left out as a separate item. For example, the emails Satya Nadella sent are counted in the Microsoft item, so Satya Nadella doesn't get an item of their own.
- At most 20 related records items are shown a day, the biggest first.

Related records only count relations between golden records. They don't include the relations CluedIn keeps for its own bookkeeping, such as the location a record was created at, or deleted, shadow, infrastructure or provider records, also when one sits between the golden record and the record.

You only see the records you have access to. A record two levels down only counts when you can also see a record in between it and the golden record.

{:.note}
On a busy day, the feed reads at most the 2,000 most recently processed records, and at most 100,000 relations below a golden record. When there are more, the item says that its counts only cover part of the records.

## Narrowing the feed down

Select a person, a data source, a project, or a golden record on an item to show only what concerns them. A banner says what the feed shows. Select **Show everything** to see the whole feed again.

To see only what happened around a golden record, select **Show only what happened around** *name*, or the icon, on its related records item. The feed then shows that golden record's related records items, day by day. Here, every record below the golden record counts, even on a day with only one.

![The feed narrowed down to the records added and changed around Microsoft]({{ "/assets/images/governance/feed/feed-narrowed-to-golden-record.png" | relative_url }})

When nothing happened around a golden record that has no related records, the feed says there's nothing to show for it.
