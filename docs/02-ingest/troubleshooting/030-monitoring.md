---
layout: cluedin
title: Monitoring
parent: Troubleshoot ingestion
grand_parent: Ingest
nav_order: 30
permalink: /ingest/troubleshooting/monitoring
content_type: how-to
redirect_from: ["/integration/additional-operations-on-records/monitoring"]
source_path: docs/040-integration/additional-operations-on-records/070-monitoring.md
tags: ["integration", "monitoring"]
last_modified: 2026-12-07
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn about the features on the **Monitoring** tab to gain insight into what is happening with your records and help you quickly identify issues.

## Common monitoring elements

Regardless of the data source type—file, ingestion endpoint, or database—the **Monitoring** tab in the data set includes the following sections:

- **Total** – here you can view general information about the records from the current data set, including the total number of records, original columns, mapped columns, and records in quarantine. This is a useful tool to compare the number of original columns and mapped columns.

    ![Total section with tiles for Total Records, Total Fields, Total Mapped Fields, and Total In Quarantine]({{ "/assets/images/integration/additional-operations/monitoring-total.png" | relative_url }})

- **Global queues** – here you can view global statistics on ingestion and processing requests from all data sets. This is a useful tool to ensure that the system runs correctly.

    ![Global queues section with Ingestion data set and Commit data set tiles, each showing 0 messages and 2 consumers]({{ "/assets/images/integration/additional-operations/monitoring-global-queues.png" | relative_url }})

- **Data set queues** – here you can view statistics on the records in the current data set during different stages of their life cycle (loading, mapping, processing).

    ![Data set queues section with tiles for Submitting Messages, Processing Messages, Loading Failures, and Error Processing Messages, each with message and consumer counts]({{ "/assets/images/integration/additional-operations/monitoring-data-set-queues.png" | relative_url }})

If the number of messages of any type is greater than 0 while the number of consumers is 0, there may be an issue with your data. The following screenshot illustrates a situation where troubleshooting is needed to fix the processing of records.

![Processing Messages tile showing 11152 messages and 0 consumers, indicating a processing problem]({{ "/assets/images/integration/additional-operations/monitoring-error.png" | relative_url }})

To get better visibility into what is happening with your records, in addition to monitoring, use **system healthchecks**. You can find them in the upper-right corner of CluedIn.

![System healthchecks pane with green status indicators for Server, Components, and Data source services]({{ "/assets/images/integration/additional-operations/system-healthchecks.png" | relative_url }})

If the status of any item is red or orange, it means that something is wrong, and some services probably need to be restarted. To fix the problem, contact the person responsible for maintaining CluedIn for your organization (for example, system administrator) who can restart the needed service.

The following table provides the description of each queue and corresponding troubleshooting guidelines. If the number of messages doesn't return to 0 or if the number of consumers remains 0, refer to the **Troubleshooting** column for recommended actions.

| Queue | Description | Troubleshooting |
|--|--|--|
| Ingestion data set | Messages representing JSON objects sent to various endpoints. | If you are a system administrator, restart the pod named "datasource-processing". |
| Commit data set | Messages representing requests for data set processing. Messages can be added by selecting the **Process** button on the **Process** tab of the data set or each time the endpoint receives data with the auto-submission enabled. | If you are a system administrator, restart the pod named "datasource-processing". |
| Submitting Messages | Messages containing JSON objects sent to the mapping service to be converted into records during processing. | Go to the **Process** tab and select **Cancel**. If you are a system administrator, verify the status of the mapping service and restart the pod named "annotation". |
| Processing Messages | Messages containing records sent to the processing pipeline. | If you are a system administrator, restart the pod named "submitter". |
| Quarantine Messages | Messages containing records that were approved on the **Quarantine** tab and sent to the processing pipeline. | If you are a system administrator, restart the pod named "submitter". |
| Loading Failures | Messages containing records from the data set that cannot be fully loaded. | Go to the **Preview** tab and select **Retry**. |
| Error Processing Messages | Messages containing records that could not be processed by the processing pipeline because it does not respond. | Go to the **Process** tab and select **Retry**. If you are a system administrator, verify the status of processing pods. |

## Monitoring for ingestion endpoints

In a data set created from an ingestion endpoint, the **Monitoring** tab consists of three areas: 

- [Overview](#overview)

- [Ingestion reports](#ingestion-reports)

- [Ingestion anomalies](#ingestion-anomalies)

### Overview

The **Overview** area contains general statistics about the records and queues described in [Common monitoring elements](#common-monitoring-elements).

### Ingestion reports

The **Ingestion reports** area contains information about each request sent to the specific ingestion endpoint in CluedIn. This information is presented in a table that consists of the following columns:

- **ReceiptID** – unique identifier of a request. Each request you send to an ingestion endpoint in CluedIn, whether successful or not, has a unique receipt ID.

    ![Ingestion endpoint response body with the receiptId value highlighted]({{ "/assets/images/integration/additional-operations/monitoring-postman-receipt-id.png" | relative_url }})

    This ID allows you to quickly locate the request report in CluedIn. Simply copy the receipt ID from the request response and paste it to the search box above the table.

    ![Ingestion reports on the Monitoring tab, with a receipt ID pasted in the search box and the matching request in the table]({{ "/assets/images/integration/additional-operations/monitoring-search-receipt-id.png" | relative_url }})

    To view the records that were sent to CluedIn in that specific request, select the receipt ID. As a result, the records appear in the **Ingested records** pane.

    ![Ingested records pane listing the records sent in one request, with each column showing the vocabulary key it maps to]({{ "/assets/images/integration/additional-operations/monitoring-receipt-id-ingested-records.png" | relative_url }})

    Alternatively, you can copy the receipt ID, go to the **Preview** tab, paste the receipt ID in the search box, and start to search. As a result, only the records sent in a specific request will be displayed on the page.

- **Received** – the number of records received by CluedIn. If the number is 0, it means that the request contained errors and CluedIn rejected it.

- **Loaded** – the number of records loaded into CluedIn. This column contains three categories:

    - **Success** – the number of records that were successfully loaded into CluedIn.

    - **Failed** – the number of records that failed to load into CluedIn.

    - **Retry** – the number of records that attempted to reload into CluedIn.

- **Logs** – the number of logs generated for a specific request. You can view the log details by selecting the content of the cell. Keep in mind that for ingestion endpoints, we only log warnings. These logs are the same as those found on the **Logs** tab of the dataset. The difference is that the **Logs** tab contains logs for all requests, while the **Ingestion reports** table provides logs for each specific request. For more information on how to read logs, see the [Logs](/ingest/troubleshooting/logs) documentation.

- **Processed** – the number of times the records from a specific request have been processed in CluedIn.

- **Created at** – the timestamp indicating when the ingestion report was generated. This corresponds to the time when the HTTP request was executed.

- **Produced golden records** – the golden records generated from a specific request or those to which records from the request were aggregated as data parts. To view a list of golden records produced from a specific request, select **View ingested records**. As a result, the golden records appear in the **Produced golden records** pane.

    ![Produced golden records pane listing the golden records generated from a request, with search and Column Options]({{ "/assets/images/integration/additional-operations/monitoring-receipt-id-produced-golden-records.png" | relative_url }})

- **Processing report** – what processing did with the records from a specific request. To open the report, select **View report**. The report updates automatically while the records are being processed and contains the following:

    - **Status** – whether the records have not been processed yet, are being processed, or have finished processing. If the data set was processed again after the request, the status is **Processed more than once**. In this case, the counts add up every processing run.

    - **Statistics** – the number of input records, records sent to processing, golden records created, golden records updated, records ignored or skipped, and records sent to quarantine.

    - **Summary** – a plain-language description of the results, including one sentence for each reason records were ignored. For example, _30 records were ignored due to identical persist hashes_.

    - **Breakdown by outcome** – the number and percentage of records for each outcome, with a description of what it means. Records can be ignored or skipped for the following reasons:

        - **Identical persist hash** – the golden record already contains a record with exactly the same data. This happens when the same records are ingested more than once, or when a request contains duplicate rows.

        - **Identical record** – the golden record already contains an identical record from the same origin.

        - **No resulting changes** – merging the record left the golden record unchanged.

        - **Insignificant changes** – the changes in the record were too insignificant to apply.

        - **Removed by compaction** – the changed data was removed when the golden record was compacted.

        - **Ignored by a merge pre-processor**, **Filtered out**, or **Not allowed** – a merge pre-processor, a processing filter, or the processing settings stopped the record from being processed.

    ![Processing report pane for a request of 60 records: 20 golden records created, 10 updated and 30 ignored due to identical persist hashes, with a summary and a breakdown by outcome]({{ "/assets/images/integration/additional-operations/monitoring-processing-report.png" | relative_url }})

    Records that fail processing are not included in the report. The counts may lag a few seconds behind processing.

- **Actions** – currently, this column provides the possibility to remove records—golden records or data parts that were aggregated to the existing golden records—produced from a specific request. If you want to remove the records produced from a specific request, select **Remove records**. In the confirmation dialog, you can select the checkbox to remove the source records from the temporary storage on the **Preview** tab. To confirm your choice, enter _DELETE_, and then start the removal process.

    ![Remove records dialog with Remove records from temporary storage selected, DELETE typed to confirm, and the Remove records button]({{ "/assets/images/integration/additional-operations/monitoring-remove-records.png" | relative_url }})

    Once the records are removed, they will no longer be displayed when you select **View ingested records** for a specific request. The records removal mechanism is similar to the one described in [Remove records](/ingest/processing/remove-records), with the difference being that the article describes removing all records produced from the data set, while you have the option to remove records produced from a specific request that contributes to the data set.

### Ingestion anomalies

The **Ingestion anomalies** area contains a list of potential errors that can occur with the data set, along with remediation steps and the status for each error. This area provides a quick and easy way to monitor the data set for any problems, ensuring you have complete visibility. If you notice that the status of any error indicates a problem, refer to the remediation steps.

The following table contains the list of errors and remediation steps. You can find a similar table on the **Monitoring** tab in CluedIn.

| Error name | Remediation |
|--|--|
| **Error in logs**<br>This can occur due to various elements, generally data-related. For example, an invalid field name in the record or an unsupported value for a given data type. | Go to the **Logs** tab and filter the logs by the **Error** level. Then, select a log to view the detailed reason for the error. |
| **Loading failure**<br>This can occur when the search databases are under heavy load. | Go to the **Preview** tab. You should see the **Retry** button there. Select the **Retry** button to attempt reloading your records. If this does not resolve the issue, please reach out to our support team. |
| **Error in submissions**<br>This can occur when the CluedIn processing pipeline is under intense load and cannot handle all the incoming requests. | Go to the **Process** tab. You should see the **Retry** button for the submission in the **Error** state. Select the **Retry** button to attempt processing your records. If this does not resolve the issue, please reach out to our support team. |
| **Ingestion consumer lost**<br>Ingestion consumer is used to ingest any payload sent to CluedIn. If the ingestion consumer is lost, it means that CluedIn will not ingest any new records. | CluedIn has a self-healing mechanism that checks if a consumer exists for a queue every 5 minutes. If a consumer is lost, the administrator will receive a notification. |
| **Process consumer lost**<br>Process consumer is used to process any payload sent to CluedIn. If the process consumer is lost, it means that CluedIn will not process any new records. | CluedIn has a self-healing mechanism that checks if a consumer exists for a queue every 5 minutes. If a consumer is lost, the administrator will receive a notification. |
| **Commit consumer lost**<br>Commit consumer is used to map any payload sent to CluedIn. If the commit consumer is lost, it means that CluedIn will not map any new records. | CluedIn has a self-healing mechanism that checks if a consumer exists for a queue every 5 minutes. If a consumer is lost, the administrator will receive a notification. |
| **Submission consumer lost**<br>Submission consumer is used to send records to the processing pipeline. If the submission consumer is lost, it means that CluedIn will not send records to processing, and they will not become golden records. | CluedIn has a self-healing mechanism that checks if a consumer exists for a queue every 5 minutes. If a consumer is lost, the administrator will receive a notification. |
| **Quarantine consumer lost**<br>Quarantine consumer is used to send records to quarantine. If the quarantine consumer is lost, it means that CluedIn will not send any records to quarantine. | CluedIn has a self-healing mechanism that checks if a consumer exists for a queue every 5 minutes. If a consumer is lost, the administrator will receive a notification. |
| **Submissions stuck**<br>This can occur either because some messages were manually deleted or because the cluster is down. | If you encounter this error, please reach out to our support team. |
