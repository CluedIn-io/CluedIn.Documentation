---
layout: cluedin
title: Add records in a manual data entry project
parent: Manual data entry
grand_parent: Ingest
nav_order: 20
permalink: /ingest/manual-data-entry/add-records-in-a-manual-data-entry-project
content_type: how-to
redirect_from: ["/integration/manual-data-entry/add-records-in-a-manual-data-entry-project"]
source_path: docs/040-integration/manual-data-entry/020-add-records-in-a-manual-data-entry-project.md
last_modified: 2026-12-17
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn how to add the records manually directly in CluedIn.

Once you have created a manual data entry project and added all the form fields you need, you can start adding the records manually. There are two options for adding the records manually:

- Adding single records – use this option if you want to add the records individually one by one. Right after you fill out all the required fields for a record, you can generate the record and publish it to CluedIn.

- Adding multiple records – use this option if you want to add the records in one session in a tabular view. You can add as many records as you need in one session, and then generate all records and publish them to CluedIn simultaneously. 

You can also let people outside CluedIn add records by [sharing a remote link](#share-a-remote-link).

## Add single record

The process of adding a single record consists of filling out all the required fields and then generating the record. You can add records one at a time. There are two ways to add a record:

- [In the manual data entry project](#add-single-record-in-the-manual-data-entry-project)
- [From the action center](#add-a-record-from-the-action-center)

### Add a record in the manual data entry project

1. On the navigation pane, go to **Ingestion** > **Manual Data Entry**.

1. Find and open the project where you want to add a record.

1. In the upper-right corner of the project page, select **Add** > **Add single record**.

1. Fill out the fields for a record.

    ![Add Record session in Form view, with a draft record John and fields First Name, Last Name, Email, Id and Job Title filled in]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-add-single-record.png" | relative_url }})

1. In the upper-right corner of the page, select **Generate**.

    After the record is processed, you can find it on the **Data** tab of the manual data entry project. To add more records, repeat steps 3–5.

### Add a record from the action center

1. On the navigation pane, select **Create**.

1. Select **Enter data manually**.

    The **Manual data entry** pane opens to the right side of the page.

1. In the **Name** dropdown list, find and select the manual data entry project where you want to add a record.

    After selecting a project, the relevant form fields will appear.

1. Fill out the fields for a record.

    ![Manual Data Entry pane with a project selected in Name and the First Name, Last Name, Email and Job Title fields filled in]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-add-in-action-center.png" | relative_url }})

1. Select **Add record**.

    After the record is processed, you can find it on the **Data** tab of the manual data entry project you selected in step 3. To add more records, repeat steps 2–4.

## Add multiple records

The process of adding multiple records requires creating a session, which represents a workspace with a tabular view. There, you can fill out the fields for all records and then generate the records simultaneously. You can add multiple records in the tabular view.

**Prerequisites**

Go to **Administration** > **Feature Flags**, and then enable the **Manual data entry tabular view** feature.

![Manual data entry tabular view feature flag card, marked Beta, with the toggle set to Enabled]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-tabular-view-feature-flag.png" | relative_url }})

**To add multiple records**

1. In the upper-right corner of the manual data entry project page, select **Add** > **Add multiple records**.

1. Enter the name of the session, and the select **Create**.

    A manual data entry session opens, where you can enter the data manually in a tabular format. One row represents one record, and the columns represent the form fields. To add more rows, select **Add row**.

1. Enter the data in the fields.

    ![Session in Tabular view with Add row and three rows of contact data, each with a delete icon in the Actions column]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-multiple-records.png" | relative_url }})

    If you decide that you no longer need the record, you can delete it by selecting the delete icon in the **Actions** column.

    If you want to take a break from entering records, you can close the session and return to it later. Any records you have entered will be saved.

1. After you have entered all records, send them for processing:

    1. Select **Generate**.

    1. If you want to remove the session once the records have been processed, select the **Cleanup session** checkbox. If you do not select this checkbox, the session will remain on the **Sessions** tab.

    1. Select **Confirm**.

    Once processed, the records appear on the **Data** tab of the manual data entry project.

## Share a remote link

A remote link lets people without a CluedIn login add records to the project through its form (one record at a time) or its table (several records at once). Every record sent through a remote link waits for approval on the **Approval** tab before it is processed.

**To share a remote link**

1. In the upper-right corner of the manual data entry project page, select **Share remote link**.

1. In **Share**, select **Form** or **Table**. Optionally, enter a **Name** for the link (for example, who it is for) and an **Expires on** date.

1. (Optional) To limit what this link's form asks for, expand **Advanced options**. These options apply to this link only; the project's form fields do not change.

    - **Show** – clear the checkbox for the fields that this link's form must not show. People who use the link cannot fill in those fields, and CluedIn rejects any value sent for them.

    - **Required** – select the checkbox for the fields that must be filled in on this link, even if they are not required in the project's form. CluedIn rejects a record sent through the link without them.

    Fields that are required in the project's form are always shown and required. Calculated fields, identifier seeds, and toggles cannot be made required.

    ![Advanced options with Show and Required checkboxes per field: Name is always shown as it is required by the form, Email is shown and required, Country is shown, Notes and Phone are not shown]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-remote-link-advanced-options.png" | relative_url }})

1. Select **Create link**, and then copy the link. For security, the link is shown only once.

    The link appears in the **Links** list, with how many fields it shows and how many fields it makes required. To stop a link from working, select **Revoke**.

People who open the link see only the fields that the link shows, with the link's required fields marked as required.

![Remote form showing only the Name, Email and Country fields, with Name and Email marked as required]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-remote-link-restricted-form.png" | relative_url }})
