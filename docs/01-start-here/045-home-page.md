---
layout: cluedin
title: Home page
parent: Get started
nav_order: 45
permalink: /get-started/home-page
content_type: concept
---

The home page is where CluedIn opens. It shows how healthy your workspace is and what needs attention, gives you the shortest way to add data, and lists the latest changes made in your organization.

## Workspace health

The **Workspace health** card at the top of the home page shows one score from 0% to 100%.

### How the score is calculated

The score is the average of two kinds of measurement:

- Your data quality dimensions, such as completeness, accuracy and timeliness, measured across your golden records. These are the same dimensions as in the [Trust Center](/govern/data-quality-dashboard#trust-center).
- **Human Accountability**: how many AI agent decisions a person has reviewed.

Every dimension that has a value counts equally. A score of 80% or more is good, 50% to 79% is fair, and below 50% is poor.

Select the information icon next to **Workspace health** to see this explanation in CluedIn, together with the three dimensions that are holding your score back the most. **Open the Trust Center** takes you to the full breakdown.

![The Workspace health explanation open on the home page. It describes how the score is calculated and the score bands, explains why a new workspace scores low, and lists Approval, Completeness and Consistency at 0% as the dimensions holding the score back.]({{ "/assets/images/getting-started/home-page/workspace-health-explanation.png" | relative_url }})

### Why a new workspace scores low

A new workspace usually starts with a low score. Little data has been ingested, so most dimensions are measured over only a few records or are still at 0%. Nothing has been cleaned, validated or reviewed yet either. The score rises as you ingest data, fix the quality issues that the Trust Center reports, and review AI agent suggestions.

### When the score changes

CluedIn remembers the score you last saw in this browser. When the score has gone up or down since then, a message at the top of the card shows the old and new score and the dimensions that moved the most, for example **Completeness down 60 points**. Close the message to acknowledge the new score. It doesn't appear again until the score changes again.

![A Workspace health message reading "Workspace health went down from 42% to 17% since you last checked", listing Completeness down 60 points, Accuracy up 55 points and Connectivity up 50 points.]({{ "/assets/images/getting-started/home-page/workspace-health-change-notice.png" | relative_url }})

The change since last week, shown under the score, has its own information icon that lists the dimensions that drove that change.

### Items that need attention

The card also shows how many items need your attention, such as AI agent suggestions waiting for review. **Action required** means at least one item is waiting. Select **Review issues** to open them.

## Add data

The **Add Data** button on the **Golden Records** and **Sources** tiles lists every way to bring data into CluedIn:

![The Add Data menu with From Files, From Database, From Ingestion Point, Create Manual Data Entry Project, Add from Microsoft Fabric, Add from Unity Catalog (Azure Databricks), Add from OneLake Catalog and Add Unstructured Data.]({{ "/assets/images/getting-started/home-page/add-data-menu.png" | relative_url }})

**Add from Unity Catalog (Azure Databricks)** and **Add from OneLake Catalog** open the import panel for that catalog, where you connect to it and choose the tables to import. For all the ways to get data in, see [Ingest](/ingest).

## Golden record overview

The **Business domains** chart shows how many golden records you have in each business domain. The **Top tags by golden record count** chart shows the tags applied to the most golden records. The bar charts get taller as you add more business domains or tags, so every label stays readable. Select **Refresh** on either chart to reload its data.

## Recent activity

**Recent activity** lists the latest changes in your organization: who made each change, what it was, and when. Select an item's name to open it, or select **View all** to open the full Global Audit Log.

Changes that CluedIn makes on its own are shown too. For example, **Create system scheduled job** means CluedIn has set up one of its built-in scheduled jobs. Enabling or disabling a [feature flag](/administer/feature-flags) appears as **Enabled feature flag** or **Disabled feature flag**, with the name of the flag and the user who changed it.

![Recent activity listing "Disabled feature flag" and "Enabled feature flag" for the Admin Tool flag by admin, followed by several "Create system scheduled job" entries.]({{ "/assets/images/getting-started/home-page/recent-activity.png" | relative_url }})
