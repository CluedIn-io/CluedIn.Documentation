---
layout: cluedin
title: Data Quality Dashboard
parent: Govern & improve
nav_order: 80
permalink: /govern/data-quality-dashboard
content_type: concept
redirect_from: ["/governance/data-quality-dashboard"]
source_path: docs/070-governance/030-data-quality-dashboard.md
tags: ["governance", "data quality", "metrics", "accuracy", "completeness", "connectivity", "relevance", "consistency", "currentness", "iso 25012", "business domains", "ai agents", "trust center", "provenance", "explainability", "human accountability", "thresholds"]
last_modified: 2026-12-19
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The **Data Quality Dashboard** gives you a single, visual overview of the quality of the data mastered in CluedIn. It is built on nine data quality metrics—**Accuracy**, **Completeness**, **Connectivity**, **Consistency**, **Currentness**, **Relevance**, **Provenance**, **Explainability**, and **Human Accountability**—and breaks them down by business domain, by source, by AI agent, and by overall trust, so you can quickly see where data quality issues are concentrated and act on them.

{:.note}
Consistency, Currentness, Provenance, and Explainability are per-record metrics. Consistency measures how often different sources agree on the same property value. Currentness measures how recently a record was last modified relative to an expected refresh interval (configurable by an administrator, 90 days by default). Provenance measures whether a record's data can be traced back to a known source. Explainability measures whether a record's properties map to a governed, documented vocabulary key rather than an untracked, free-form value. Human Accountability is the only organization-wide (not per-record) metric of the nine — see [Trust Dimensions](#trust-dimensions) below.

**To open the Data Quality Dashboard**

- On the navigation pane, go to **Governance** > **Quality metrics**.

    ![The Data Quality Dashboard Overview tab, showing the organization-wide score for each data quality metric, a trend chart, and a radar chart]({{ "/assets/images/governance/data-quality-dashboard/data-quality-dashboard-overview.png" | relative_url }})

The dashboard is organized into five tabs:

- **Overview** – each data quality metric as an overall, organization-wide score, plus a trend chart showing every metric over time and a radar chart comparing them all at a glance.
- **Business Domain** – the [Quality by Business Domain](#quality-by-business-domain) heatmap.
- **Source** – the [Quality by Source](#quality-by-source) breakdown.
- **AI Agent** – the [Quality by AI Agent](#quality-by-ai-agent) summary.
- **Trust Center** – the [Trust Center](#trust-center) overview, trust dimensions, freshness chart, governance maturity diagram, and improvement guides.

## Recalculating metrics manually

The scores on this dashboard are only as current as the last time the jobs that compute them ran:

- **Global metrics** – computes the organization-wide metric scores shown throughout this dashboard. Runs once a day by default.
- **High time resolution metrics** – recomputes the metrics this organization keeps at a high time resolution. Runs every 15 minutes by default.

If you've just ingested or changed data and don't want to wait for the next scheduled run, select **Run Global metrics** or **Run High time resolution metrics** at the top of the page to trigger the corresponding job immediately.

![The Data Quality Dashboard header, showing the Run High time resolution metrics and Run Global metrics buttons]({{ "/assets/images/governance/data-quality-dashboard/recalculate-metrics.png" | relative_url }})

{:.note}
These are the same two jobs listed on the [Jobs](/administer/jobs) page under **System-provided jobs** — running them from here is a shortcut, not a separate action. If your organization requires approval to run jobs, selecting the button sends a request to the job's owner instead of running it immediately.

## Setting a threshold on a metric

Every metric tile, on the Overview tab and in the Trust Center, lets you set a target threshold:

- Select **Set threshold** on a metric tile, enter a whole-number percentage (for example, `80`), and select **Save**.
- Once a threshold is set, the tile shows a **Target: X%** badge, colored green when the metric's current score meets or exceeds the threshold and red when it doesn't.
- Select the badge at any time to change or clear the threshold.
- If any metric is below its configured threshold when the dashboard loads, a notification appears listing which ones need attention.

    ![A metric tile with a Target badge, colored red because the metric's current score is below the configured threshold]({{ "/assets/images/governance/data-quality-dashboard/metric-threshold.png" | relative_url }})

{:.note}
A threshold of 0, or no threshold set, means the metric has no target configured — no badge is shown and it's never flagged as below target.

## Fixing the records behind a metric

Select a metric tile to open its detail page. Below the trend chart, **Entities used for calculation** lists the golden records the metric was calculated over, **lowest score first**, so the records pulling the metric down are always at the top.

The **Why it is below 100%** column explains, in the metric's own terms, what is holding each record back. Hover over it to see every affected key or property.

| Metric | What the explanation shows |
|---|---|
| Completeness | The vocabulary keys that have no value, or that none of the record's properties are mapped to a vocabulary |
| Accuracy | The properties whose values differ between versions of the record |
| Consistency | The keys on which sources disagree, and how many of them agree |
| Relevance | The untrusted vocabularies the record's properties are mapped to |
| Explainability | The properties that aren't mapped to a vocabulary key |
| Currentness | How many days ago the record last changed, against the expected refresh interval |
| Connectivity | That the record has no relationships to other records |
| Provenance | How many of the record's data parts have no known source |
| Approval | How many of the record's data parts took effect without approval |

![The Completeness records list, lowest score first, with the missing vocabulary keys for each record and the bulk fix toolbar]({{ "/assets/images/governance/data-quality-dashboard/metric-records-list.png" | relative_url }})

Above the list, three cards help you decide what to fix first:

- **Score distribution** – how many records fall in each 10% score range. Select a bar to list only the records in that range. Select it again to clear the filter.
- **Top gaps** – the most common reasons records lose score, such as a vocabulary key that is missing on many records, with the number of records affected. They are worked out from up to 100 of the lowest-scoring records. Select a reason to list only its records and select them all, ready for a bulk fix.
- **Impact of fixing the selection** – the metric's current value and how high it could go if the selected records were fixed to 100%. This is an upper bound, because a fix may not close every gap.

To narrow the list, search by record name, or use the **Business domain or source**, **Score**, and **Reason** filters above it. Choosing a business domain or source also updates the three cards for it.

![The Completeness records list filtered to the records missing dqdemo.employees, with the score distribution, top gaps, and an impact estimate of 62.5% to 78.8% for the 6 selected records]({{ "/assets/images/governance/data-quality-dashboard/metric-records-insights.png" | relative_url }})

**To fix records in bulk**

1. Select the records you want to fix, or select **Select all below 100%**.
2. Select the fix for that metric:

    - **Completeness** – **Fill missing values in Clean** opens the **Create clean project** panel already filled in: a project name, a filter matching exactly the selected records, and the missing vocabulary keys as the columns to edit. Review it, then create the project and fill in the values. To fill the values from an external source instead, select **Add an enricher**.
    - **Accuracy** – **Review differing values in Clean** does the same for the properties whose versions disagree.
    - **Consistency** – **Resolve disagreements in Clean** does the same for the keys the sources disagree on.
    - **Explainability** – **Map properties with AI** starts an AI session that maps the unmapped properties to vocabulary keys.

    The count on the button is the number of selected records the fix can actually change. Records with nothing of that kind to fix are left out. A Clean project can be created for up to 100 records at a time.

    ![The Create clean project panel, pre-filled with a project name and one filter rule per selected record]({{ "/assets/images/governance/data-quality-dashboard/metric-records-clean-panel.png" | relative_url }})

3. For every metric, **Recalculate** reprocesses the selected records so their scores are recalculated straight away.

**To fill missing values with AI**

For Completeness, AI can propose the missing values for you, inferred from each record's other values. For example, it can propose a website from an email address, or a country from a city. This uses the AI provider configured for Copilot in your organization.

1. Select up to 50 records, or select **Select all below 100%**.
2. Select **Fill with AI**. A banner shows that AI is working on the records. You can keep working on the page while it does.
3. When the proposals are ready, **Review AI proposals** opens. It lists each record, the vocabulary key, and the proposed value. AI leaves out a value it can't infer with reasonable confidence.
4. Every proposal is selected to start with. Select **Approve all** to save them all, or clear the ones you don't want and select **Approve selected**. Select **Discard** to save nothing.

Approved values are saved the same way as editing a golden record's properties, so the change is recorded in the record's history and can be reverted. If changes to golden records go through an approval workflow in your organization, the values are sent for approval instead. You need the Consultant role or higher for Metrics to ask AI for proposals, and permission to edit the records to save them.

![The Review AI proposals window, listing each record, the vocabulary key, and the proposed value, with Approve all and Discard]({{ "/assets/images/governance/data-quality-dashboard/metric-records-ai-review.png" | relative_url }})

Connectivity, Currentness, Relevance, Provenance, and Approval can't be fixed by editing values, so for these metrics the fix button is disabled. Hover over it to see what to do instead, for example adding a relationship in the source mapping or with a rule.

![The Connectivity records list with the fix button disabled and a tooltip explaining how to fix connectivity instead]({{ "/assets/images/governance/data-quality-dashboard/metric-records-no-fix.png" | relative_url }})

**While a fix is being processed**

After you start a fix, a banner shows how many of the records have been updated so far, and each affected record shows a **Recalculation pending** badge. A record counts as updated once it has been reprocessed since the fix started, even if its score didn't change. Select **Refresh** to check again, or close the banner to stop tracking the fix. The banner is kept for that metric and business domain or source while you leave the page, for example to work in the Clean project. It disappears by itself once every record has been updated.

![The records list showing the Recalculating banner with Refresh and a close button, and Recalculation pending badges on each record]({{ "/assets/images/governance/data-quality-dashboard/metric-records-pending.png" | relative_url }})

{:.note}
A record's own score updates as soon as it has been reprocessed. The metric's overall score on the dashboard updates the next time the metrics jobs run. To update it straight away, see [Recalculating metrics manually](#recalculating-metrics-manually).

## Quality by Business Domain

The **Quality by Business Domain** section shows a heatmap of every data quality metric against every [business domain](/model/business-domains/business-domains-explained) that has been scored. Each cell shows the score for one metric within one business domain, so you can quickly spot which combinations of metric and business domain need attention.

If no business domain has been scored yet, this section shows an empty state instead of the heatmap.

{:.important}
A business domain only appears in the heatmap once data quality metrics have been calculated for at least one record of that business domain.

## Quality by Source

The **Quality by Source** section lists every source feeding data into your CluedIn environment — connectors, file uploads, API ingestion endpoints, databases, and enrichers alike — each shown by its own name (for example, the uploaded file's name or the ingestion endpoint's configured name) together with its icon or a generic source icon, so you can identify at a glance which systems are behind your data quality scores. Where the data quality metrics have been calculated for a specific source, the corresponding score is shown next to it; otherwise, the entry shows **No data yet**.

{:.note}
A source whose records all came from a single ingestion event (for example, a one-off file upload) can appear more than once if that file was ingested more than once — each ingestion gets its own score.

If no sources are connected yet, this section shows an empty state instead of the list.

![The Quality by Source list, showing each connected source with its icon and data quality score]({{ "/assets/images/governance/data-quality-dashboard/quality-by-source.png" | relative_url }})

## Quality by AI Agent

The **Quality by AI Agent** section lists your [AI agents](/govern/ai-agents) and shows, for each one, the following information:

- **Pending review** – the number of results produced by that agent's jobs that are waiting to be approved or rejected.

- **Est. quality improvement** – an estimate, in percentage points, of how much the data quality metrics would improve, on average, if all of that agent's pending results were approved. This estimate is only shown while the agent has at least one pending result; otherwise, the entry shows **No pending results to review**.

If no AI agents exist in your environment yet, this section shows an empty state instead of the list.

![The Quality by AI Agent list, showing each agent's pending review count and estimated quality improvement]({{ "/assets/images/governance/data-quality-dashboard/quality-by-ai-agent.png" | relative_url }})

## Trust Center

The **Trust Center** tab brings together an overall trust score, the trust-specific metrics, a view of how fresh your data is, a governance maturity diagram, and concrete guidance for improving each metric.

![The Trust Center tab, showing the Overall Trust Score, trust dimensions, the Freshness & Decay chart, and improvement guides]({{ "/assets/images/governance/data-quality-dashboard/trust-center.png" | relative_url }})

### Overall Trust Score

The **Overall Trust Score** is a single number from 0–100, averaging every available data quality metric, including the trust dimensions below. It's colour-coded:

- **Green** (80–100) – your data quality and trust signals are strong.
- **Amber** (50–79) – some trust signals need attention.
- **Red** (0–49) – multiple trust signals are below target.

### Trust Dimensions

- **Provenance** – the fraction of a record's data that can be traced back to a known, identifiable source.
- **Explainability** – the fraction of a record's properties that map to a governed vocabulary key, rather than an untracked, free-form value whose meaning and origin aren't documented.
- **Human Accountability** – the only organization-wide metric here, rather than per-record: the fraction of AI agent suggestions that were explicitly acted on by a person rather than auto-approved. This metric only appears once your organization has at least one AI agent suggestion.

{:.note}
Rejecting an AI agent suggestion always counts as a human decision. An approval only counts if auto-approve is currently turned off for AI agents (see [AI Agents](/govern/ai-agents)) — an auto-approved suggestion was never reviewed by a person.

### Freshness & Decay

This chart groups your records into buckets by how many days have passed since they were last modified, so you can see at a glance how much of your data is fresh versus going stale. It's built from the same Currentness metric shown on the Overview tab.

### Governance Maturity

The **Governance Maturity** radar chart shows how much your organization actually uses five governance practices, each as a percentage from 0–100%:

- **Cleaning** – the percentage of your (non-archived) clean projects that have actually been applied at least once, rather than only ever created.
- **Matching & Merging** – the percentage of your (non-archived) matching/merging projects that run automatically on a schedule, rather than requiring someone to generate and commit candidates manually every time.
- **Agent Coverage** – the percentage of your active business domains that are targeted by at least one enabled AI agent job.
- **Rule Coverage** – the percentage of your vocabulary keys that are referenced by at least one rule.
- **Data Sharing** – the percentage of your streams that are started and have actually sent at least one record, rather than only ever configured.

{:.note}
A score of 0% on any axis means that practice hasn't been set up yet for your organization, not that data is missing — the chart always shows all five axes.

![The Governance Maturity radar chart, showing Cleaning, Matching & Merging, Agent Coverage, Rule Coverage, and Data Sharing as percentages]({{ "/assets/images/governance/data-quality-dashboard/governance-maturity.png" | relative_url }})

### How to improve your score

Each metric has a short, concrete guide for improving it — for example, Accuracy suggests plugging in an external enricher, such as Dun & Bradstreet, to validate your data against an official source of truth.

## Data quality for a Stream

Each [Stream](/publish/streams/concept-of-a-stream) also has its own **Data Quality** tab, which shows the same data quality metrics scoped to that stream's own business domain. For details, see [View stream details](/publish/streams/manage-streams#view-stream-details).
