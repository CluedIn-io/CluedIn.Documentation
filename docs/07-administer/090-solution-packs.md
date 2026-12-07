---
layout: cluedin
title: Solution packs
parent: Administer
nav_order: 90
permalink: /administer/solution-packs
content_type: how-to
tags: ["solution-packs", "marketplace", "vocabularies", "rules", "mapping"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

A solution pack is a ready-made set of configuration for one industry or use case. It can include business domains, vocabularies, rules, AI agents, matching configurations, workflows, roles, glossary terms and dashboards. Installing a pack gives you a starting point, so you don't have to build that configuration yourself. When the install finishes, a setup guide shows what the pack added and what to do next.

## Prerequisites

- Access to **Administration** > **Solution Packs**, granted by the **Solution Packs** claim in the **Marketplace** group. See [Claims](/administer/users-and-roles/claims).

## Install a solution pack

1. Go to **Administration** > **Solution Packs**.
1. On the **Catalogue** tab, find the pack. You can search, or filter by **Industry**, **Country**, **Compatibility** and **Installed status**.
1. Select **View details** to see what the pack contains. The **Contents** tab lists each item.
1. Select **Install pack**.

When the install finishes, CluedIn shows the message "*Pack name* was installed" and opens the pack's setup guide.

## Follow the setup guide

The setup guide has three sections.

**What was installed** has one row for each kind of item the pack added. Each row shows:

- how many items of that kind were installed
- where to find them in CluedIn (**Where:**), with an **Open** link to that page
- the item names. Items that CluedIn created link straight to their own page.

![The setup guide for the Retail Master Data Starter pack, listing the installed rules, matching configurations, dashboards, workflows, business domains, vocabularies, AI agents and role]({{ "/assets/images/administration/solution-packs/setup-guide-installed.png" | relative_url }})

Business domains, vocabularies, rules and AI agents are created when the pack installs. Rows marked **Reference only** are not created for you, for example matching configurations, workflows, roles and dashboards. They are recorded with the pack as a description of what to set up. You set them up yourself in their own area of CluedIn when you need them.

**Next steps** lists what to do after the install:

1. **Onboard your data.** Bring in the source data the pack is designed for: upload a file, add an ingestion endpoint, or connect a database, Microsoft Fabric or Azure Databricks. The guide lists the source types the pack suggests. See [Ingest](/ingest).
1. **Map it to the new vocabularies.** When you create the mapping, choose the business domain and the vocabularies the pack installed, and map each source column to a vocabulary key. The pack's rules work on your data only once it is mapped to these keys. See [Mapping](/ingest/mapping).
1. **Process and review.** Process the data to create golden records, then review the results, for example the records the pack's rules tagged.

**Start onboarding data** at the bottom of the guide takes you to **Ingest**.

![The Next steps and Tips sections of the setup guide, with links to Ingest, the vocabularies and the mapping documentation]({{ "/assets/images/administration/solution-packs/setup-guide-next-steps.png" | relative_url }})

**Tips** depend on what the pack installed. For example, they remind you to check the pack's rules before processing data, and to assign users to the pack's roles.

## Open the setup guide again

Closing the setup guide doesn't remove it. To open it again, use either of these:

- On the **Installed packs** tab, select **Setup guide** in the pack's row.
- On the pack's details page, select **Setup guide**.

## What this changes

Installing a pack creates its business domains, vocabularies, rules and AI agents in your organization. Items marked **Reference only** are not created. The setup guide itself changes nothing: it only shows what was installed and links to it.
