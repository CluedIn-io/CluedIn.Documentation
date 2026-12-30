---
layout: cluedin
title: Manage queues
parent: Monitoring
grand_parent: Deploy & operate
nav_order: 25
permalink: /operate/monitoring/manage-queues
content_type: how-to
tags: ["monitoring", "queues", "dead letter", "processing pipeline"]
last_modified: 2026-12-30
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Queue management lets administrators retry failed messages, purge a queue, and look at waiting messages from the **Processing pipeline** page, without opening RabbitMQ. It is available from CluedIn 5.1 and is off by default. For what each queue does and how messages end up in a dead-letter queue, see [Queues in CluedIn](/operate/queues-in-cluedin).

{:.important}
The queues are shared by every organization on the cluster. When queue management is on, an administrator of any organization can read the contents of waiting messages that belong to other organizations, and a retry or purge affects the messages of all of them.

## Prerequisites

- CluedIn 5.1 or later.

- To turn queue management on: permission to update the Helm release of the cluster.

- To use it: the organization administrator role.

## Turn on queue management

1. Download the current cluster configuration file by running the following command:  
    `helm get values cluedin-platform -n cluedin -o yaml > Cluster-Current-values.yaml`

1. In the file, add the environment variable to the main server role:

    ```yaml
    application:
      cluedin:
        roles:
          main:
            extraConfiguration:
              CLUEDIN_APPSETTINGS__QUEUEMANAGEMENT_ENABLED: "true"
    ```

1. Save the file and apply it to the cluster by running the following command:  
    `helm upgrade -i cluedin-platform cluedin/cluedin-platform -n cluedin --values Cluster-Current-values.yaml`

    The upgrade restarts the main server with the new setting. Restarting the server without running the upgrade does not apply it.

To turn queue management off again, set the value to `"false"` and run the same `helm upgrade` command.

## Retry failed messages

You can retry the messages in two queues, **Dead Letter (Recoverable)** and **Dead Letter (Non-Recoverable)**. The first holds messages that failed because of a transient error. The second holds messages that failed because of a non-transient error, so fix the cause before you retry them. Otherwise, they are likely to fail again.

1. Go to **Engine room** > **Processing pipeline**.

1. On the card of the dead-letter queue, open the three-dot menu, and then select **Retry failed messages**.

    ![Processing pipeline page with the menu of a dead-letter queue open, showing View details, Retry failed messages and Purge]({{ "/assets/images/deploy-and-operate/monitoring/pipeline-queue-management.png" | relative_url }})

1. Confirm the retry.

CluedIn sends the messages back to the queues they failed on, so you do not need to move them in RabbitMQ.

## Purge a queue

1. Go to **Engine room** > **Processing pipeline**.

1. On the card of the queue, open the three-dot menu, and then select **Purge**.

1. Confirm the purge.

## Look at waiting messages

1. Go to **Engine room** > **Processing pipeline**.

1. On the card of the queue, open the three-dot menu, and then select **View details**.

The **Queue details** panel shows the number of consumers, how long the queue has been idle, and the first waiting messages. Looking at messages does not remove them from the queue.

The messages of quorum queues cannot be shown. CluedIn does not create quorum queues itself, so this applies only if your RabbitMQ is set up to use them.

## Verify the result

- After you turn queue management on, the three-dot menu of a queue card contains **Purge**.

- After a retry, a notification shows how many messages were sent back for processing and how many could not be retried. This means that the messages are back in their queues, not that they have been processed.

- After a purge, a notification confirms that the queue was purged.

- Retries and purges are listed on the **Audit log** tab of the **Processing pipeline** page and in **Administration** > **Global Audit Logs**.

## What this changes

- **Retry failed messages** processes the messages again. A message that fails again returns to a dead-letter queue.

- **Purge** permanently deletes every message waiting in the queue. The messages cannot be recovered. Messages that are already being processed are not affected.

- When queue management is off, **Retry failed messages** and **Purge** do not appear, and the **Queue details** panel does not show consumers, idle time, or waiting messages. The server also refuses requests to retry, purge, or look at the messages of a queue through the API that the page uses and the `admin/queueManagement` endpoints. Message counts and rates on the **Processing pipeline** page are still shown.

- After you turn queue management off, the **Audit log** tab lists only exports. Earlier retries and purges remain in **Administration** > **Global Audit Logs**.
