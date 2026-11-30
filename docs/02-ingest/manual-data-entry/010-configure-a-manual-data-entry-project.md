---
layout: cluedin
title: Configure a manual data entry project
parent: Manual data entry
grand_parent: Ingest
nav_order: 10
permalink: /ingest/manual-data-entry/configure-a-manual-data-entry-project
content_type: how-to
redirect_from: ["/integration/manual-data-entry/configure-a-manual-data-entry-project"]
source_path: docs/040-integration/manual-data-entry/010-configure-a-manual-data-entry-project.md
last_modified: 2026-11-26
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn how to create and configure a manual data entry project to be able to add the records manually directly in CluedIn.

A manual data entry project is an underlying component of manual data entry in CluedIn. It contains the configuration, mapping, and permissions for records created within the project. The process of creating a manual data entry project consists of 4 parts:

1. Creating a manual data entry project with basic configuration – defining the business domain and vocabulary for the golden records that will be produced, as well as setting up the option to send records for approval before processing.

1. Adding the form fields in a manual data entry project – defining the specific types of data that will be added manually in order to create a record. A field represents a property of a record.

1. Reviewing and modifying the mapping configuration – ensuring that the primary identifier as well as additional identifiers for records in manual data entry project are configured correctly.

1. Defining the quality of the manual data entry project source – defining quality is useful if you have [survivorship rules](/govern/rules/rule-types#survivorship-rules) that determine which value from multiple sources should be used in a golden record based on the quality of the source.

## Create a manual data entry project

You can create as many manual data projects as you need. Consider having separate projects for different types of business data. For example, you can create a project for contact data, a project for product data, and a project for customer data. This way, you can better organize your manual records and ensure that each type of information is handled appropriately.

**To create a manual data entry project**

1. On the navigation pane, go to **Ingestion** > **Manual Data Entry**.

1. Select **Create**.

1. Enter the name of the manual data entry project.

1. Select the business domain for records that will be created in the manual data entry project.

1. Select the vocabulary that will be used in the manual data entry project. The vocabulary keys from this vocabulary will be available for selection when you [create](#create-form-fields) the form fields.

1. If you want to send the records created in the manual data entry project by non-owner users for approval, select the checkbox in **Require records approval**.

    If you enable records approval, you, as the project owner, and any other owners will receive notifications when non-owner users try to add new records to the project. The owner needs to approve these records before they can be processed. For more information, see [Approval](/ingest/processing/approval).

1. (Optional) Enter the description of the manual data entry project.

    ![The Create Manual Data Entry Project dialog with title, business domain and vocabulary filled in and Require records approval enabled]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-create-project.png" | relative_url }})

1. Select **Create**.

    The manual data entry project page opens where you can proceed to add the form fields.

## Create form fields

A form field is an element in a manual data entry project that represents a property of a record. For example, if you created a manual data entry project for contact data, your form fields may include ID, First Name, Last Name, Email, and Phone Number. Essentially, the process of adding a manual record consists of entering values into the defined form fields.

**To create a form field**

1. In the manual data entry project, go to the **Form Fields** tab.

1. Select **Create Form Field**.

1. In the **Vocabulary Key** section, expand the dropdown list, and select the vocabulary key that will be used as a field for manual data entry.

    By default, the list includes the vocabulary keys that belong to the vocabulary that you selected when creating the project. If you want to add a vocabulary key from another vocabulary, clear the checkmark and then find and select the needed vocabulary key.

1. Review the **Label** of the form field. This is the name of the field that will be displayed when adding a manual record.

    The label is added automatically based on the vocabulary key selected in the previous step. You can modify the label if needed. If you modify the label, the changes will only be visible in the manual data entry project, not in the vocabulary key.

1. Select the **Form Field Type**:

    - **Text Field** – an input type where you can enter any text in the field.

    - **Long text**, **Number**, **Date**, **Email address**, **Web address (URL)**, **Phone number** and **Image (link)** – an input made for that kind of value. Each one also checks the value's format; see [field types](/ingest/manual-data-entry/validation-rules#field-types-and-the-format-they-imply). An image link shows a preview of the image.

    - **Calculated (formula)** – a value computed from the record's other fields with an Excel-style formula, for example `=[First name] & " " & [Last name]`. It can't be typed over. See [Calculated fields](/ingest/manual-data-entry/calculated-fields).

    - **Pick List** – an input type where you can select an option from a list: items you enter, or the golden records of a business domain.

    - **Toggle** – an input type where you can switch between two states—true or false.

    - **Date and time**, **Time** – a date and time, or a time of day.

1. If you selected **Calculated (formula)**, enter the **Formula**. It is checked as you type, and the fields and functions you can use are listed under it. For the formula language, see [Calculated fields](/ingest/manual-data-entry/calculated-fields).

1. If you selected **Pick List**, add its items. Under **Items**, **Enter the items** is selected:

    1. In the **Pick list items** field, enter an option for the list, and then select **+ Add item**.

        The pick list item appears in the **Added pick list items section**.

    1. To add more pick list items, repeat the previous step.

        ![Form Field Type set to Pick List, with three items in Added pick list items: Project Manager, Accountant and Delivery Manager]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-pick-list.png" | relative_url }})

    1. (Optional) To make the list depend on another field—for example, cities that depend on the state—select that field under the list (**Depends on another field**). Then, next to each item, select the value of the other field it belongs to. An item without one is always offered.

        ![A City pick list depending on State/Region, with each city set to its state: Brisbane, Gold Coast and Cairns to Queensland, Sydney and Newcastle to New South Wales]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-pick-list-cascade.png" | relative_url }})

        When records are entered, the list offers only the items for the value chosen in the other field, and stays unavailable until that field has a value.

    To take the items from CluedIn instead—for example, the Country golden records you already have—select **Golden records of a business domain** under **Items**, select the business domain and, optionally, the vocabulary key whose value to show under **Value to show** (the record name by default). The list then offers the golden records that exist when records are entered. To narrow it by another field, select that field under **Depends on another field** and enter the vocabulary key of the records' property that holds the matching value.

1. If you selected **Text Field** and the value must come from a list of records—like a vocabulary key of the [Lookup data type](/model/data-catalog/lookup-data-type)—under **Allowed values**, select **Records of a glossary term**, and then select the glossary term. The names of the golden records in the term are the values to choose from. To offer all the golden records of a business domain instead, select **Golden records of a business domain**, and then select the business domain and, optionally, the **Value to show**.

    ![Allowed values set to Records of a glossary term, with the Customers glossary term selected and an optional field to depend on]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-allowed-values-glossary.png" | relative_url }})

    ![Allowed values set to Golden records of a business domain, with the Customer59618 business domain selected, an empty Value to show (the record name), and an optional field to depend on]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-allowed-values-golden-records.png" | relative_url }})

    To narrow the list by another field (cascading), select that field under **Depends on another field**, and then enter the vocabulary key of the records' property that holds the matching value. For example, for a City field whose records have a `city.state` property, depend on the State field and enter `city.state`.

1. If the field is required in a record, turn on the toggle for **Is Required**.

1. If you want to restrict the input in the field to only existing values from the vocabulary key, turn on the toggle for **Only Existing Values**. This option is available only for the **Text Field** type only.

1. If you want the field to number new records automatically—for example, `CUST-01001`, `CUST-01002`, and so on—turn on the toggle for **Identifier seed (auto-increment)**, and then enter:

    - **Start value** – the number of the first record.

    - **Increment** – how much the number grows from one record to the next.

    - (Optional) **Prefix** – text in front of the number, such as `CUST-`.

    - (Optional) **Minimum digits** – the number is padded with zeros to this many digits.

    The **Next values** line previews the result. This option is available for the **Text Field** type only.

    ![The Edit Form Field panel for Customer ID with Identifier seed (auto-increment) turned on, Start value 1001, Increment 1, Prefix CUST- and Minimum digits 5, previewing CUST-01001, CUST-01002, CUST-01003]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-identifier-seed.png" | relative_url }})

    Every new record gets the next value automatically, in both the Form and Tabular views of a session. CluedIn hands out each value only once, even when several people add records at the same time. A value is not reused when its record is deleted, so the numbers can have gaps. If you later raise the start value above the last value handed out, numbering continues from the new start value.

1. (Optional) Under **Validation rules**, select **Add rule** to add the checks the value must pass—for example, a postal code format, "required if another field has a value", a date in the past, or a value unique in the session. For a check none of the rules cover, add a **Custom expression**. A rule's own message replaces the default one. For the full list of rules and the expression language, see [Manual data entry validation rules](/ingest/manual-data-entry/validation-rules).

    ![Validation rules of the Postal code field: Matches pattern with a custom message, and a Custom expression that checks New Zealand postal codes]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-validation-rules.png" | relative_url }})

1. If you want to use the field for producing the identifier for a record, turn on the toggle for **Use as identifier**.

1. (Optional) Enter the description of the form field.

    ![The Create Form Field dialog with vocabulary key trainingcontact.firstName, label First Name, type Text Field and Is Required turned on]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-create-form-field.png" | relative_url }})

1. Select **Create**.

    The form field is added to the **Form Fields** tab of the manual data entry project.

1. To add more form fields, repeat steps 1–15.

    Once you have created all the form fields you need, [review](#review-and-modify-mapping-configuration) the mapping configuration for the records that will be created in a project and modify it as needed.

On the **Form Fields** tab, the fields are displayed in the order in which they appear when you add a record. You can change the order of the fields if needed. To do this, on the right side of the row, open the three-dot menu, and then select where you want to move the row.

![The three-dot menu of a form field row open, showing Move to top, Move up, Move down and Move to bottom]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-move-field.png" | relative_url }})

## Review and modify mapping configuration

The mapping configuration for records from the manual data entry project is created automatically based on the details you provide when adding form fields. By default, the [primary identifier](/model/identifiers) and the [origin](/get-started/core-concepts/origin) are auto-generated to ensure uniqueness of the records. Additionally, if you turned on the **Use as identifier** toggle for a form field, this field will be used to produce additional identifiers for the records.

Note that the default mapping configuration does not include the name for the records. This is the name that is displayed during search as well as on the golden record details page. If you do not select the field for producing the name, CluedIn will use automatically generated record ID. 

**To review and modify mapping configuration**

1. In the manual data entry project, go to the **Map** tab. You will see the default mapping configuration.

    ![The default mapping on the Map tab: the TrainingContact business domain with an auto-generated primary identifier and its vocabulary keys]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-mapping.png" | relative_url }})

1. Select **Edit mapping**.

1. In the **General details** section, select the field that will be used to produce the name for a record once it has been processed. You can add multiple fields.

    ![The General details section with trainingcontact.firstName selected as the entity name and an Add one more name key link]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-mapping-general-details.png" | relative_url }})

1. In the **Primary identifier** section, review the default configuration for producing a primary identifier: origin and property (field). You can select another origin and field if needed.

    ![The Primary Identifier section with an auto-generated origin, an Edit origin link and the Select key field set to Auto-generated]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-mapping-primary-identifier.png" | relative_url }})

1. In the **Identifiers** section, review the default configuration for producing additional identifiers. You can edit or delete the default identifier as well as add new additional identifiers.

    ![The Identifiers section listing the trainingcontact.id identifier with an auto-generated origin, plus Add property and Delete Identifier buttons]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-mapping-identifiers.png" | relative_url }})

1. Select **Finish**.

    Once you have reviewed and modified the mapping configuration as needed, you can proceed to [define](#define-quality-of-manual-data-entry-project-source) the quality of the manual data entry project source. This is only necessary if you use survivorship rules that determine the winning value based on the quality of the source. If you do not use such survivorship rules, you can proceed to [add](/ingest/manual-data-entry/add-records-in-a-manual-data-entry-project) the records manually.

## Define quality of manual data entry project source

If you have [survivorship rules](/govern/rules/rule-types#survivorship-rules) that determine which value from multiple sources should be used in a golden record based on the quality of the source, then you need to define the quality of the manual data entry project. If you believe that the values from the manual data entry project are of higher quality and more trustworthy than those from other sources, you can assign a higher quality rating for the manual data entry project. This way, in case of conflicting values between the manual data entry project and another source, CluedIn will prioritize the value from a manual data entry project.

**To define quality of manual data entry project source**

1. In the manual data entry project, go to the **Quality** tab.

1. In the **Source** section, select the category that best describes the manual data entry project.

1. In the **Source Quality** section, define the quality rating for the source by dragging the slider towards **Lower Quality** or **Higher Quality**.

    ![The Quality tab of a manual data entry project with a Source category selected and the Source quality slider between Lower and Higher Quality]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-quality.png" | relative_url }})

1. Select **Save**.

    The quality of the manual data entry project is updated. Next, you can proceed to [add](/ingest/manual-data-entry/add-records-in-a-manual-data-entry-project) the records manually.
