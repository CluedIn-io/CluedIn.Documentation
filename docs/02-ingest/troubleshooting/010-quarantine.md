---
layout: cluedin
title: Quarantine
parent: Troubleshoot ingestion
grand_parent: Ingest
nav_order: 10
permalink: /ingest/troubleshooting/quarantine
content_type: how-to
redirect_from: ["/integration/additional-operations-on-records/quarantine"]
source_path: docs/040-integration/additional-operations-on-records/040-quarantine.md
tags: ["integration", "quarantine"]
last_modified: 2024-10-31
---

Quarantine is an area in CluedIn where records that do not meet certain conditions are sent during processing. These conditions are typically defined through the following:

- [Pre-process rules](/ingest/mapping/preprocess-rules)

- [Property rules](/ingest/mapping/property-rules)

- [Schema protection](/ingest/data-sources/endpoint#schema-protection)

To find out why the record is in quarantine, select the **View details** icon in the **Details** column. The **Reason** pane will display the rule that led to the record's quarantine. The value that led to the record's quarantine is marked with the information icon.

![Quarantine tab of a dataset with the Reason pane open, explaining the record was quarantined because Schema Protection is enabled and it has fields outside the schema]({{ "/assets/images/integration/additional-operations/quarantine-1.png" | relative_url }})

{:.note}
The total number of quarantined records across all your sources is also shown in the **Sources** tile on the Home dashboard, when it's greater than zero.

Once a record is in quarantine, you can perform the following actions:

- **Fix and process the record.** The record will disappear from the quarantine table. On the **Process** tab of the dataset, you will find a new entry including the number of records and the processing status. However, keep in mind that the record will remain in its original state on the **Preview** tab of the data set.

- **Reject the record.** The record will disappear from the quarantine table. However, the record will not be lost, it will remain in its original state on the **Preview** tab of the data set. If you re-process the data set without changing the previous rules, the record will appear in the quarantine table again.

If a record is quarantined due to the [Schema Protection feature](/ingest/data-sources/endpoint#schema-protection), it will be automatically released from quarantine if you disable the feature.

**To manage quarantined records**

1. On the navigation pane, go to **Integrations** > **Data Sources**. Then, find and open the data set.

1. Go to the **Quarantine** tab.

    All records are displayed in the table with editable cells.

1. Find values that need to be fixed, and then make changes directly in the cells.

1. When you are satisfied with changes, process the records in one of the following ways:

    - To process the records one by one, select the check mark in the **Actions** column.

    - To process specific records, select checkboxes in the first column for the needed records. You can also process all records by selecting the checkbox in the first column header. Then, in the upper right corner of the table, open the three-dot menu, and select **Process**.

        ![Animation: on the Quarantine tab, selecting records with the checkboxes, opening the three-dot menu, and selecting Process]({{ "/assets/images/integration/additional-operations/quarantine-3.gif" | relative_url }})

1. If you do not want to send the records from quarantine to CluedIn, reject them in one of the following ways:

    - To reject the records one by one, select the cross mark in the **Actions** column.

    - To reject specific records, select checkboxes in the first column for the needed records. You can also reject all records by selecting the checkbox in the first column header. Then, in the upper-right corner of the table, open the three-dot menu, and select **Reject**.

    Rejected records are removed from quarantine.

## Process or reject all quarantined records

You can process or reject the quarantined records of several data sets at once, without opening each data set. Use the **Data set records pending review** table, which you can find on the **Ingest** page and in **My Tasks**. The table includes up to 20 latest data sets.

![The Data set records pending review table with the Process All and Reject All buttons above it]({{ "/assets/images/integration/additional-operations/quarantine-process-all-reject-all.png" | relative_url }})

**To process or reject all quarantined records**

1. In the **Data set records pending review** table, review the numbers in the **Quarantine** column.

1. Above the table, select one of the following:

    - **Process All** – to send all quarantined records of the data sets in the table to processing. The records are sent as they are, including any corrections you made on the **Quarantine** tab.

    - **Reject All** – to remove all quarantined records of the data sets in the table from quarantine.

1. Review the number of records and data sets that will be affected, and then confirm your choice.

    When the action is complete, a message shows how many records were processed or rejected, and lists the data sets for which the action failed or was skipped.

Records that require approval are not affected by these actions. If there are no quarantined records in the table, both buttons are unavailable.

{:.note}
**Process All** skips data sets with records that were quarantined because they have too many data parts. Open the **Quarantine** tab of such a data set and use **Retry** instead.
