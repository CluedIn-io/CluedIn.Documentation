---
layout: cluedin
title: Processing pipeline
parent: Monitoring
grand_parent: Deploy & operate
nav_order: 20
permalink: /operate/monitoring/processing-pipeline
content_type: concept
redirect_from: ["/engine-room/processing-pipeline", "/development/commands", "/development/events", "/developer/iprocessingfilter", "/developer/processing-pipeline", "/developer/preprocessor", "/developer/idatapartprocessor", "/developer/ientitypypeprocessor", "/developer/extending-pipelines", "/preparation/aggregation"]
source_path: docs/120-engine-room/010-cluedIn-performance-metrics.md
tags: ["development","performance"]
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

Conceptually, you can think of CluedIn as a streaming platform with multiple persistence stores. In addition, CluedIn ships with extensive functionality to integrate, manipulate, govern, and steward data on its way to downstream consumers.

With this in mind, the natural question arises: How long does it take to process data from input to output?

The answer depends on many factors, including:

- The number of CPU cores assigned to processing.

- The amount of RAM assigned to processing.

- The complexity and size of the data.

- Which CluedIn features are enabled in the processing pipeline (this article assumes all features are active).

## Processing architecture

CluedIn uses an Enterprise Service Bus (ESB) to queue incoming data. This data is then monitored by multiple workers—in-memory .NET Core processes that:

- Take one record at a time.

- Run it through hundreds of validations, automated cleaners, and processors.

Because the ESB itself can process messages extremely quickly, the performance bottleneck often comes from the volume of validations and processors. For example:

- Raw ESB rate: ~30,000 messages per second.

- With full processing: ~1,000 messages per second.

The more the system automates, the slower it processes data.

## Scaling

CluedIn scales vertically (bigger machines) and horizontally (more machines).

- Processing components are stateless, so you can run anywhere from 0 to 100+ processing services.

- While CluedIn can technically run on 1 CPU core, this is not optimal for production workloads.

- CPU cores and RAM for processing services are configured in Helm charts.

- Kubernetes Node Pools must also have sufficient resources to allow scaling.

## Simple vs. complex data

In CluedIn, we typically distinguish between simple and complex data:

- Simple data – Requires minimal built-in services, so it is processed faster.

    Example: small, well-structured records such as table rows or JSON/XML from a REST API.

- Complex data – Triggers many built-in processing functions, requiring more work.

    Example: physical files, large records in tables, or large JSON/XML packages.

{:.important}
Consider carefully whether you need to ingest all columns from all tables. You can always bring in additional data later without complex remodeling.

## Monitoring the performance

CluedIn provides ways to monitor the processing pipeline’s performance. Administrators can use the Engine Room in the UI to:

- View the overall speed of the processing pipeline.

- Drill down into each processing step to see throughput rates.

![Processing pipeline page showing data sets, clue processing queues with message rates, edge, parent and metrics processing steps, and outgoing streams with backlogs]({{ "/assets/images//development/engine-room.png" | relative_url }})

## Configuring the pipelines

You can selectively enable or disable certain processing pipelines. If you don’t need some of the more expensive steps, you can turn them off through configuration. This allows you to balance data quality against performance, depending on your requirements.

## Managing queues

Queue management lets administrators act on the queues shown on the **Processing pipeline** page. It is off by default. When it is on, an organization administrator can:

- **Retry failed messages** – send the messages in a dead-letter queue back to the queues they failed on.

- **Purge** – permanently delete every message waiting in a queue. Purged messages cannot be recovered.

- Look at the first waiting messages in a queue, its number of consumers, and how long it has been idle. The messages of quorum queues cannot be shown.

![Processing pipeline page with the menu of a dead-letter queue open, showing View details, Retry failed messages and Purge]({{ "/assets/images/deploy-and-operate/monitoring/pipeline-queue-management.png" | relative_url }})

{:.important}
The queues are shared by every organization on the cluster, so a retry or purge affects all of them.

When queue management is off, these actions do not appear in CluedIn, and the server refuses them. Retries and purges made while it was on stay in the global audit log.

To turn it on, set the following environment variable on the CluedIn server, and then restart the server:

| Environment variable | Default value | Description |
| --- | --- | --- |
| `CLUEDIN_APPSETTINGS__QUEUEMANAGEMENT_ENABLED` | `false` | Turns queue management on for the whole cluster. |

In the Helm values, add it to the main server role:

```yaml
application:
  cluedin:
    roles:
      main:
        extraConfiguration:
          CLUEDIN_APPSETTINGS__QUEUEMANAGEMENT_ENABLED: "true"
```
