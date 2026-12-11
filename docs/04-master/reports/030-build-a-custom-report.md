---
layout: cluedin
title: Build a custom report
parent: Reports
grand_parent: Master
nav_order: 30
permalink: /master/reports/build-a-custom-report
content_type: how-to
---

Build a report with your own choice of golden records, fields and chart, save it, and open it whenever you need it. Do this when none of the [report templates](/master/reports/run-a-report-template) shows what you need, for example customers broken down by the systems they come from, with their country and email.

A wizard takes you through five steps, one decision each. A preview beside every step shows the report as it stands, so you see the effect of each choice before you save.

## Prerequisites

- The **Data Catalog** claim at the Informed access level or higher to open custom reports, and at the Consultant level or higher to save, change, delete or build one with AI. See [Claims](/administer/users-and-roles/claims).
- To build a report with AI, an AI endpoint of the **Chat** type. See [AI agents](/govern/ai-agents) for setting up AI platforms, deployments and endpoints.
- To show a vocabulary key as a field, the key must exist. See [Vocabularies](/model/vocabularies).

## Inputs

| Step | Field | Required | Default | What it accepts | Example |
|---|---|---|---|---|---|
| Data | Business domain | Optional | All golden records | One business domain that has golden records. | `/Customer` |
| Filters | **Search text** | Optional | None | Text the golden records must contain, as in search. | `example.com` |
| Filters | **Conditions** | Optional | None | [Filter](/master/filters) rules and groups on properties and vocabulary keys. | Vocabulary key `customer.country` Is not null |
| Fields | Fields in your report | At least one | Name, Sources | Golden record fields (Name, Business domain, Modified, Sources) and vocabulary keys, in order. | Name, Sources, `customer.country` |
| Visualization | Chart | Required | Table | Table, Bar chart, Donut chart or Single number. | Donut chart |
| Visualization | **Break down by** | For a bar or donut chart | The first eligible field | One of the report's fields, except Name and Modified. | Sources |
| Name and save | **Name** | Required | None | Any text. It becomes the report's title and the name of its export file. | `Customers by source` |
| Name and save | **Description** | Optional | None | Any text, shown under the title. | `Customers by the systems they come from` |

A golden record must match the business domain, the search text and the conditions to be included.

## Build a custom report

1. In the main navigation, select **Reports**.

1. Under **Custom reports**, select **New custom report**.

1. **Data.** Select the business domain the report is about, or **All golden records**. Each tile shows how many golden records it has. Then select **Next**.

    ![The Data step of the custom report wizard: tiles for All golden records, Customer, User and Organization with their golden record counts, Customer selected, and the preview listing 30 golden records]({{ "/assets/images/master/reports/custom-report-wizard-data.png" | relative_url }})

1. **Filters.** Optionally, enter **Search text**, or select **Add first rule** under **Conditions** to add filter conditions. See [Filters](/master/filters) for how conditions combine. The preview updates its count as you type. Then select **Next**.

    ![The Filters step with the search text example.com, and the preview showing 24 golden records]({{ "/assets/images/master/reports/custom-report-wizard-filters.png" | relative_url }})

1. **Fields.** Under **Available fields**, select a field to add it to **Fields in your report**:

    - **Golden record fields** are Name, Business domain, Modified and Sources.
    - **Vocabulary keys in your data** lists the keys the golden records in the preview have, each with the share of them that has a value, for example `customer.phone 80% filled`.
    - To add a key that isn't listed, select **Other vocabulary keys**, select the keys, and then select **Apply**.
    - Use **Find a field** to filter the list.

    Under **Fields in your report**, use the up and down arrows to change the order of the columns, and the cross to remove a field. Then select **Next**.

    ![The Fields step: Available fields lists the golden record fields and the vocabulary keys in the data with their fill rates, and Fields in your report lists six fields in order with up, down and remove buttons]({{ "/assets/images/master/reports/custom-report-wizard-fields.png" | relative_url }})

1. **Visualization.** Select how the report looks above its table: **Table**, **Bar chart**, **Donut chart** or **Single number**. For a bar or donut chart, select the field to **Break down by**. Then select **Next**.

    ![The Visualization step with Donut chart selected and Break down by set to Sources, and the preview showing a donut chart of golden records by source]({{ "/assets/images/master/reports/custom-report-wizard-visualization.png" | relative_url }})

1. **Name and save.** Enter a **Name**, and optionally a **Description**. Check the summary of your choices, and then select **Save report**.

    ![The Name and save step with the name Customers by source, a description, and a summary of the report's data, filters, fields and visualization]({{ "/assets/images/master/reports/custom-report-wizard-save.png" | relative_url }})

You can go back to any step you have completed by selecting it at the top of the wizard, or with **Back**. To stop without saving, select **Cancel**.

## Build a custom report with AI

Describe the report instead of building it step by step. The AI only proposes a report: it opens in the wizard, and nothing is saved until you save it.

1. In the main navigation, select **Reports**.

1. Under **Custom reports**, in **Build a custom report with AI**, describe the report in **Describe your report**, or select one of the examples next to **Try**.

    ![The Build a custom report with AI card with the description Customers without a phone number, by country, three example descriptions, and the Build report button]({{ "/assets/images/master/reports/custom-report-ai-prompt.png" | relative_url }})

1. If your organization has more than one AI chat endpoint, select the **AI endpoint** to use.

1. Select **Build report**. Building takes a few seconds.

1. The wizard opens on the **Name and save** step, with every step filled in and a **Built with AI** note that repeats your description. Check the preview, and select any step at the top of the wizard to see or change what the AI chose.

    ![The wizard on the Name and save step for the AI-built report Customers without a phone number: the Built with AI note, the name, description and summary, and a preview with 6 golden records in a bar chart by country]({{ "/assets/images/master/reports/custom-report-ai-draft.png" | relative_url }})

    ![The Filters step of the AI-built report, with the condition Vocabulary customer.phone Does Not Exist]({{ "/assets/images/master/reports/custom-report-ai-filters.png" | relative_url }})

1. Select **Save report**.

The AI works from the business domains that have golden records and the vocabulary keys it finds on a sample of up to 50 golden records of each, with how often each key has a value. Every name it uses is checked against that list before the report opens. It only adds filter conditions on registered vocabulary keys, because a condition can only use those; for a key that isn't registered, it leaves the condition out and says so in the description. Your description and that list of business domains and keys are sent to the AI endpoint; no golden record values are.

## Open a saved report

Open the report from **Custom reports** on the **Reports** page. It runs as soon as it opens and shows its totals, its chart and a table of its golden records. Select a golden record's name to open it.

![A saved custom report named Customers by source: totals of 30 golden records, 30 shown and 6 columns, a donut chart of golden records by source with each value's count and share, and the table of golden records]({{ "/assets/images/master/reports/custom-report-results.png" | relative_url }})

## Change a custom report

1. Open the report from **Custom reports**.

1. Select **Edit**. The wizard opens on the **Fields** step, with the report's current choices.

1. Change what you need, in any step, and then select **Save report** in the **Name and save** step.

## Export a custom report

1. Open the report.

1. Select **Export**, and then select **Excel workbook (.xlsx)**, **CSV (.csv)** or **PDF (print)**.

The Excel workbook has the report data, a **Groups** sheet with the count of golden records per value of the **Break down by** field (only for a bar or donut chart), and a **Parameters** sheet. The CSV file holds the report data only.

## Delete a custom report

1. Open the report from **Custom reports**.

1. Select **Delete**, and then confirm.

## Verify the result

- After **Save report**, a **Report saved** message appears and the report opens on its results.
- The report is listed under **Custom reports** on the **Reports** page, with its description and when it was last updated.

    ![The Custom reports section of the Reports page: the Build a custom report with AI card, and saved reports as tiles with their chart icon, description, business domain and when they were last updated]({{ "/assets/images/master/reports/reports-home-with-custom.png" | relative_url }})

- The report's totals show how many golden records match and how many are shown. The screen shows up to the first 500; the export holds up to 10,000.

## What this changes

Saving a custom report stores its definition in CluedIn for the whole organization: everyone who can open **Reports** sees it and can open it, and users with the Consultant level can change or delete it. Building a report with AI only proposes a report and saves nothing. Building, running or exporting a report only reads golden records. Deleting a report can't be undone.

## If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| **Next** is not available on the **Filters** step | A condition is incomplete. | Finish or remove the incomplete condition. |
| **Next** is not available on the **Fields** step | The report has no fields. | Add at least one field. |
| **Next** is not available on the **Visualization** step | A bar or donut chart has no **Break down by** field. | Select a field, or choose **Table** or **Single number**. If no field is offered, add a field other than Name or Modified in the **Fields** step. |
| **Save report** is not available | The report has no name, or an earlier step is incomplete. | Enter a **Name**, and complete the steps that show no check mark. |
| **Vocabulary keys in your data** is empty | None of the golden records in the preview has a vocabulary key value. | Select **Other vocabulary keys** to choose any key. |
| **No golden records match this report.** | No golden record matches the business domain, search text and conditions together. | Select **Edit** and remove a condition or clear the search text. |
| **The report could not be saved** | You don't have the Consultant level of the **Data Catalog** claim, or the server couldn't be reached. | Ask an administrator for the claim, or try again. |
| **Build a custom report with AI** says it needs an AI chat endpoint | The organization has no AI endpoint of the **Chat** type. | Select **Set up an AI endpoint**, or ask an administrator to set one up. |
| **The AI could not build a report from that description.** | The AI's answers kept using business domains or keys that don't exist, or an incomplete chart. | Describe the report differently, naming the business domain and the fields, or build it step by step. |
| An AI-built report has no condition you asked for | The key isn't a registered vocabulary key, so a condition can't use it. The report's description says so. | Register the key in a vocabulary, or narrow the report down with **Search text** instead. |
