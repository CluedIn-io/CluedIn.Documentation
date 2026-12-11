---
layout: cluedin
title: Azure Event Hub connector
parent: Export targets
grand_parent: Publish & consume
nav_order: 40
permalink: /publish/export-targets/azure-event-hub-connector
content_type: reference
redirect_from: ["/consume/export-targets/azure-event-hub-connector"]
source_path: docs/150-consume/export-targets/040-azure-event-hub.md
last_modified: 2026-12-11
---

This article outlines how to configure the Azure Event Hub connector to publish data from CluedIn to Azure Event Hubs.

**Prerequisites:** Make sure you have an existing Event Hubs namespace with a specific event hub where you want to store the data from CluedIn. In addition, the event hub must have a policy with **Manage**, **Send**, and **Listen** access.

**To configure Azure Event Hub connector**

1. On the navigation pane, go to **Consume** > **Export Targets**. Then, select **Add Export Target**.

1. On the **Choose Target** tab, select **Azure Event Hub Connector**. Then, select **Next**.

    ![The Add Export Target dialog on the Choose Target tab, with Azure Event Hub Connector selected]({{ "/assets/images/consume/export-targets/event-hub-choose-target.png" | relative_url }})

1. On the **Configure** tab, enter the connection details:

    1. **Name** – user-friendly name of the export target that will be displayed on the **Export Target** page in CluedIn.

    1. **Connection String** – connection string to the event hub within a namespace where you want to store the data from CluedIn. To find this value, select the needed event hub. Then, select **Shared access policies** on the left menu under **Settings**. Finally, select the policy, and then select the **Copy** button next to the **Connection string-primary key** field. For more information, see [Microsoft documentation](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string#connection-string-for-a-specific-event-hub-in-a-namespace).

        ![Azure portal Shared access policies page for an event hub, with the SAS policy pane open and Connection string-primary key highlighted]({{ "/assets/images/consume/export-targets/event-hub-connection-string.png" | relative_url }})

    1. **Name** – name of the event hub in the Event Hubs namespace where you want to store the data from CluedIn.

       ![Azure portal Event Hubs namespace page listing event hubs, with the event hub name qaeventhub3 highlighted]({{ "/assets/images/consume/export-targets/event-hub-name.png" | relative_url }})

1. Test the connection to make sure it works, and then select **Add**.

    ![The Configure tab of the Azure Event Hub connector with Name, Connection String and Event Hub Name filled in, and the Test connection and Add buttons]({{ "/assets/images/consume/export-targets/event-hub-configure.png" | relative_url }})

    Now, you can select the Azure Event Hub connector in a stream and start exporting golden records.

## Combine records into one message

By default, the Azure Event Hub connector sends **one Event Hub message per record**. You can instead have it **combine several records into a single message**, which reduces the number of messages your consumers have to read when a stream publishes a high volume of records.

Combining is configured **on the stream that uses the Azure Event Hub export target**, rather than on the export target itself. This means that different streams using the same Azure Event Hub export target can use different settings.

To combine records:

1. Go to **Consume** > **Streams** and open the stream that uses the Azure Event Hub export target.

1. On the **Export target configuration** tab, select **Edit export configuration**, select the export target, and then select **Next**.

1. Turn on **Combine multiple records into a single Event Hub message**, and then set the following options:

    | Setting | Default | Allowed values | Description |
    |--|--|--|--|
    | **Batch size** | 20 | 1–1000 | Maximum number of records in one message. |
    | **Max message size (KB)** | 800 | 1–1000 | Maximum size of one message. A message is sent before it reaches the batch size if the next record would take it over this size. Keep it below the message size limit of your Event Hubs tier (1 MB on Standard, 256 KB on Basic). |
    | **Flush interval (seconds)** | 30 | 1–3600 | Longest time a record waits for its message to fill up. When it passes, the waiting records are sent even if there are fewer of them than the batch size. |

    ![The Connector properties step of a stream's export configuration, with Combine multiple records turned on and the Batch size, Max message size (KB) and Flush interval (seconds) fields showing validation errors for out-of-range values]({{ "/assets/images/consume/export-targets/event-hub-combine-settings.png" | relative_url }})

1. Finish the remaining steps and save the stream configuration.

### Message format

A combined message wraps the records in a `count` and a `messages` array. Each record has the same shape as when it is sent on its own:

```json
{
  "count": 2,
  "messages": [
    { "TimeStamp": "...", "Epoch": 1796957731, "VersionChangeType": "Added", "TargetName": "MyStream", "Data": { "Id": "...", "...": "..." } },
    { "TimeStamp": "...", "Epoch": 1796957732, "VersionChangeType": "Changed", "TargetName": "MyStream", "Data": { "Id": "...", "...": "..." } }
  ]
}
```

Make sure your downstream consumer can read this format before you turn combining on.

### How combined records are sent

- Each change is its own record. If a golden record changes three times, the message contains three records, in the order the changes were exported.
- Records from different streams are never combined into the same message, even when the streams use the same export target.
- Records waiting to be combined are kept in the **StreamCache** database, in one table per stream and export target. Rows are deleted as soon as they have been sent. A table is dropped when the stream is removed, and also once it has been empty for about 10 minutes; it is created again when the next record arrives.
- If you point a stream at a different export target, records that were already waiting are still sent to the export target they were queued for. If the Azure Event Hub can't be reached when you change a stream's export target configuration, the waiting records are kept and sent as soon as it is reachable again.
- If records can't be sent for a long time (for example, the Azure Event Hub is unreachable or its access key was rotated), the stream stops accepting new records once the oldest waiting record is more than 15 minutes past the flush interval. New records are then retried by the stream, as they are when combining is off, so the problem shows on the stream and the backlog doesn't keep growing. Sending resumes automatically once the Azure Event Hub can be reached.
- If the export target that records were queued for is deleted, the records are kept for one hour in case it was a temporary lookup problem, and then discarded.
- Only one CluedIn server sends a stream's records at a time, so running several servers doesn't send a record twice.

{:.important}
Delivery is _at least once_. If a server stops after a message has been sent but before its records are removed from the StreamCache database, those records are sent again when sending resumes. Design your consumer so that receiving the same record twice is harmless.

{:.important}
If your CluedIn instance has no StreamCache connection string configured, the connector combines records in memory instead, and a message holds at most 50 records whatever the batch size is.

{:.important}
Combining settings are specific to each stream. Changing them on one stream does not change other streams that use the same Azure Event Hub export target.
