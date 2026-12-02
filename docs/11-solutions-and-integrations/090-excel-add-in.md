---
layout: cluedin
title: Excel Add-in
parent: Solutions & integrations
nav_order: 90
permalink: /solutions/excel-add-in
content_type: how-to
redirect_from: ["/microsoft-integration/excel-add-in"]
source_path: docs/180-microsoft-integration/090-excel-add-in.md
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn how to add the Excel Add-in, connect it to CluedIn, and use it to work with data. The add-in enables you to load the data from CluedIn into Excel, modify the data, and send the changes back to CluedIn.

## Add CluedIn Excel Add-in

The CluedIn Excel Add-in allows you to extend Excel application functionality across multiple platforms including Windows, Mac, and in a browser.

{:.important}
The CluedIn Excel Add-in is hosted on the internet. If you have a zero-trust corporate environment that restricts internet access, contact our support team at [support@cluedin.com](mailto:support@cluedin.com) to organize the installation into your tenant.

**To add CluedIn Excel Add-in**

1. In Excel, go to the **Home** tab, and then select **Add-ins**.

    ![The Home tab of the Excel ribbon with the Add-ins button highlighted]({{ "/assets/images/microsoft-integration/excel-add-in/excel-add-ins.png" | relative_url }})

1. Select **More Add-ins**. In the search bar, enter _CluedIn_ and then start the search.

1. Next to the CluedIn Excel Add-in, select **Add**.

    ![The Office Add-ins store searched for CluedIn, showing the CluedIn Excel Add-in with an Add button]({{ "/assets/images/microsoft-integration/excel-add-in/excel-cluedin-add-in.png" | relative_url }})

1. In the **License terms and privacy policy** dialog, select **Continue**.

    A new [group](#actions-in-cluedin-group) called **CluedIn** appears on the ribbon of the **Home** tab in Excel.

    ![The new CluedIn group on the Excel ribbon, with only Show Taskpane available and the other actions greyed out]({{ "/assets/images/microsoft-integration/excel-add-in/cludin-group-inactive.png" | relative_url }})

1. In the **New Office Add-in** pane, select **Allow and Continue**. If you do not see this pane, select **Show Taskpane** in the CluedIn group.

    As a result, the CluedIn Excel Add-in is added to your Excel application.

    ![The CluedIn Excel Add-in task pane on the Connect screen, showing no connections and Connect and New buttons]({{ "/assets/images/microsoft-integration/excel-add-in/excel-cluedin-add-in-added.png" | relative_url }})

    Next, connect the add-in to your CluedIn instance.

## Connect CluedIn Excel Add-in to CluedIn

To enable the CluedIn Excel Add-in to communicate with your CluedIn instance, provide the server address and then sign in to your CluedIn instance when prompted. 

**To connect CluedIn Excel Add-in to CluedIn**

1. In the **CluedIn Excel Add-in** task pane, select **New**.

1. Enter the **Description** and the **Server address** of a CluedIn instance that you want to connect to. Then, select **Create**.

    ![The New Connection form with a description and the server address https://cluedin.mycompany.com, and a Create button]({{ "/assets/images/microsoft-integration/excel-add-in/create-connection-to-cluedin.png" | relative_url }})

1. Hover over the newly added connection, and then select the checkbox next to in. Then, select **Connect**.

    ![The Connect screen with the new connection selected and the Connect button]({{ "/assets/images/microsoft-integration/excel-add-in/connect-to-cluedin.png" | relative_url }})

    A new window opens, prompting you to sign in to your CluedIn instance. You can sign in using your username and password, or with SSO if it is enabled for you. After you sign in to CluedIn, you can start [working with the CluedIn Excel Add-in](#work-with-cluedin-excel-add-in).

You can add multiple connections to the CluedIn Excel Add-in. However, you can connect only to one CluedIn instance at a time.

**To add another connection**

1. In the **CluedIn Excel Add-in** task pane, do one of the following:

    - If you have already connected to a CluedIn instance, select **Change connection**.

        ![The task pane header with the Change connection option highlighted next to Refresh]({{ "/assets/images/microsoft-integration/excel-add-in/change-connection.png" | relative_url }})

    - If you have not yet connected to a CluedIn instance, select **New**.

        ![The Connect screen listing an existing connection, with the New button highlighted]({{ "/assets/images/microsoft-integration/excel-add-in/add-new-connection.png" | relative_url }})

1. Enter the **Description** and the **Server address** of a CluedIn instance that you want to connect to. Then, select **Create**.

    A new connection is added to the CluedIn Excel Add-in.

    ![The Connect screen listing two connections, a staging instance and a training instance]({{ "/assets/images/microsoft-integration/excel-add-in/two-connections.png" | relative_url }})

    To connect to a specific CluedIn instance, hover over the needed connection, and then select the checkbox next to in. Then, select **Connect**. You will be prompted to sign in to the CluedIn instance.

## Actions in CluedIn group

When the CluedIn Excel Add-in is added, a new group called **CluedIn** appears on the ribbon of the **Home** tab in Excel. This group contains several actions for working with the add-in. Note that the actions become available only after you [connect to CluedIn](#connect-cluedin-excel-add-in-to-cluedin).

![The CluedIn ribbon group with Show Taskpane, Create Entity Type, Merge Entity, Delete entity, View entity, Publish and Refresh]({{ "/assets/images/microsoft-integration/excel-add-in/actions-in-cluedin-group.png" | relative_url }})

- **Show Taskpane** – opens the CluedIn Excel Add-in task pane to the right side of the window.

- **Create Entity Type** – opens the business domain (previously entity type) creation pane in CluedIn in your default browser. For more information, see [Create business domain](/model/business-domains/manage-business-domains#create-a-business-domaine).

- **Merge Entity** – initiates the merging process by opening the merging page in CluedIn in your default browser.

    To define the records for merging, select multiple cells or rows in the worksheet, and then select **Merge Entity**. In the **CluedIn Excel Add-in** task pane, select the checkbox next to the target record into which you want to merge other records. and then select **Merge**.

    ![The Merge Entities pane listing three selected records with one checked as the target, and Merge and Cancel buttons]({{ "/assets/images/microsoft-integration/excel-add-in/merge-entities.png" | relative_url }})

    As a result, the merging page opens in CluedIn in your default browser. There, you can select the winning properties for the target record and complete the merging process.

- **View Entity** – opens the golden record page in CluedIn in your default browser. To specify a golden record that you want to open in CluedIn, select the row number or any cell in the row of the record that you want to view.

- **Publish** – publishes the changes made to the data in Excel to CluedIn. 

- **Refresh** – refreshes the data on the worksheet to include any new data that has appeared in CluedIn since the last load or refresh.

## Work with CluedIn Excel Add-in

Once you connect to an instance of CluedIn, you can start working with the data from CluedIn in your Excel application.

### Load data from CluedIn to Excel

1. In **Entity Type**, select the business domain (previously entity type) of golden records that you want to load. The dropdown list contains the business domains that are currently used in CluedIn.

1. Specify the **Vocabulary Keys** of golden records that you want to load. To add all vocabulary keys associated with the selected business domain, use the **Auto-select** option.

    ![The Load Data tab with entity type /TrainingEmployee and all its vocabulary keys added using the highlighted auto-select option]({{ "/assets/images/microsoft-integration/excel-add-in/load-data-auto-select.png" | relative_url }})

    Alternatively, start entering the name of the vocabulary key, and then select the needed option.

    ![The Vocabulary Keys field with training typed, suggesting the /TrainingEmployee keys Email, First Name, Full Name and ID]({{ "/assets/images/microsoft-integration/excel-add-in/load-data-vocab-keys.png" | relative_url }})

    If you cannot find the needed vocabulary keys, refresh the reference data.

    ![The task pane header with the Refresh option highlighted above the Load Data tab]({{ "/assets/images/microsoft-integration/excel-add-in/refresh-reference-data.png" | relative_url }})

    If you cannot find the needed vocabulary keys after refreshing the reference data, select the gear icon and clear the **Exclude Non-core Keys** and **Exclude Provider Keys** checkboxes.

    ![The gear icon next to Vocabulary Keys selected, showing the cleared Exclude Non-core Keys and Exclude Provider Keys checkboxes]({{ "/assets/images/microsoft-integration/excel-add-in/load-data-clear-checkboxes.png" | relative_url }})

1. (Optional) To specify additional filters for loading golden records, use the following options:

    - **Text Filter** – enter the text filter to load only golden records that contain specific text.

    - **Providers** – enter the name of the provider to load only golden records that appeared in CluedIn from a specific provider.

    - **Tags** – enter the tag to load only golden records that contain a specific tag.

    - **Glossary Terms** – enter the name of the glossary term to load only golden records that belong to a specific glossary term.

        You can enter multiple filters in each field, separated by commas.

        ![The Optional filters section with Text Filter set to Accountant, empty Providers, Tags and Glossary Terms fields, and a Load button]({{ "/assets/images/microsoft-integration/excel-add-in/load-data-optional-filters.png" | relative_url }})

1. Select **Load**.

    When the data is loaded, it becomes available in the spreadsheet, and you can start [modifying](#modify-loaded-data-in-excel) it as needed. By default, the rows are presented in alternating light blue and white colors.

    Note that the sheet name corresponds to the business domain of loaded golden records. If you want to load the data of another business domain, just add a new sheet, edit the configuration on the **Load Data** tab, and load the data. and You can have as many sheets as you like.

    ![Golden records loaded into a worksheet named TrainingEmployee, with a column for each selected vocabulary key]({{ "/assets/images/microsoft-integration/excel-add-in/loaded-data.png" | relative_url }})

    You can view the summary on the latest data load on the **Overview** tab.

    ![The Overview tab showing entity type /TrainingEmployee and the Last Loaded date, with Last Published empty]({{ "/assets/images/microsoft-integration/excel-add-in/load-data-overview.png" | relative_url }})

### Modify loaded data in Excel

When the data from CluedIn is loaded to Excel, you can modify it by making changes to the cells or adding new rows. These new rows will then become new records once published to CluedIn.

**To modify uploaded data in Excel**

1. Make changes to the loaded data. Note that the background of the modified cells is changed to orange.

    ![The worksheet with a modified Job Title cell, Senior Accountant, shown with an orange background]({{ "/assets/images/microsoft-integration/excel-add-in/modify-data-organge.png" | relative_url }})

    If you want to undo the changes you have just made, select **Undo** on the Quick Access Toolbar or press Ctrl+Z.  

1. To send your changes to CluedIn, on the **Home** tab, in the **CluedIn** group, select **Publish**.

    ![The CluedIn ribbon group with the Publish button highlighted]({{ "/assets/images/microsoft-integration/excel-add-in/modify-data-publish.png" | relative_url }})

    When the changes are published, the background of the modified cells is changed to blue.

    ![The worksheet after publishing, with the modified Job Title cell now shown with a blue background]({{ "/assets/images/microsoft-integration/excel-add-in/published-data-dark-blue.png" | relative_url }})

    To make sure the changes have been saved in CluedIn, refresh the loaded data by selecting **Refresh** in the **CluedIn** [group](#actions-in-cluedin-group) on the **Home** ribbon tab. As a result, the background of the cells returns to its default color (light blue or white).

    You can view the summary on the latest published data load on the **Overview** tab.

    ![The Overview tab with the Last Published date and time highlighted]({{ "/assets/images/microsoft-integration/excel-add-in/overview-last-published.png" | relative_url }})

### Validate data in Excel

The add-in can check the values that users enter in Excel, for example that a value is filled in, isn't too long, or matches a pattern. You define these validation rules in the description of a vocabulary key, and the add-in applies them to that key's column.

**To add a validation rule**

1. In CluedIn, open the vocabulary key, select **Edit**, and add the rule to its **Description**. For more information, see [Edit a vocabulary key](/model/vocabularies/manage-vocabulary-keys#edit-a-vocabulary-key).

    Write each rule on its own line, using one of the formats in the following table. Replace the placeholders in square brackets, including the brackets, with your own values. `[BUSINESS_DOMAIN]` is the business domain of the worksheet, including the leading slash, for example `/Customer`. A rule only applies to worksheets loaded for that business domain, so one vocabulary key can have different rules for different business domains.

1. In Excel, load the data again by selecting **Load** on the **Load Data** tab, so that the worksheet picks up the rule.

| Rule | What it checks |
|---|---|
| `Required for [BUSINESS_DOMAIN]` | The cell isn't empty. |
| `MinValue for [BUSINESS_DOMAIN] [VALUE]` | The value is at least `[VALUE]`. `[VALUE]` is a number, or a date and time in ISO 8601 format, such as `2024-01-30T00:00Z`. |
| `MaxValue for [BUSINESS_DOMAIN] [VALUE]` | The value is at most `[VALUE]`, a number or an ISO 8601 date and time. |
| `MinLength for [BUSINESS_DOMAIN] [VALUE]` | The value has at least `[VALUE]` characters. |
| `MaxLength for [BUSINESS_DOMAIN] [VALUE]` | The value has at most `[VALUE]` characters. |
| `RegexPattern for [BUSINESS_DOMAIN] [REGEX_PATTERN] **[VALIDATION_MESSAGE]**` | The value matches the JavaScript regular expression `[REGEX_PATTERN]`. If it doesn't, the cell shows `[VALIDATION_MESSAGE]`, which must be between double asterisks. |
| `ReadOnlyWhenPopulated for [BUSINESS_DOMAIN]` | The value can't be changed or cleared once it is populated. See [Protect populated values](#protect-populated-values). |

Apart from `Required`, the rules only check cells that have a value. The add-in also checks values against the data type of the vocabulary key: a **DateTime** key needs an ISO 8601 date and time, such as `2024-01-30T14:30Z` or `2024-01-30T14:30+10:00`, an **Integer** key a whole number, and a **Number** key a number.

For example, this description makes an organization number required for the `/Customer` business domain, limits it to 20 characters, checks its format, and stops users from changing it once it is set:

```
The company's registration number.
Required for /Customer
MaxLength for /Customer 20
RegexPattern for /Customer ^NO[0-9]+$ **Must be NO followed by digits**
ReadOnlyWhenPopulated for /Customer
```

When you write a `RegexPattern` rule:

- Don't use backslashes. In a description saved in CluedIn, they are lost before the add-in reads the pattern. Use a character class instead, for example `[0-9]` instead of `\d` or `[.]` instead of `\.`.
- Use only one `RegexPattern` rule per business domain on a vocabulary key. To check several conditions, combine them into one pattern.

**When a value breaks a rule**

- The cell gets a red border. Select the cell to see what is wrong with it.
- You can't publish while a row that you changed has a cell that breaks a rule. The task pane shows a warning, and nothing is published until you fix the cells and select **Publish** again.
- Values already in CluedIn that break a rule are marked when you load the data, but they only stop you from publishing if you change their row.

#### Protect populated values

The `ReadOnlyWhenPopulated` rule lets users fill in a value in Excel while it is empty, but not change or clear it once it holds a value. Use it for values that are captured once and must not be edited afterwards, such as an organization number.

- Populated cells in the column are greyed out.
- An empty cell can be filled in and published as usual. The value is protected as soon as it is published, although it keeps the blue published fill until you select **Refresh**, and only then turns grey.
- Changing or clearing a populated cell is a validation error, so the change can't be published. To undo it, enter the original value again.

{:.important}
The rule is enforced only by the Excel add-in. The value can still be changed in CluedIn itself or by other sources, such as ingestion or the API. A value that was filled in somewhere else after you loaded the worksheet is protected in Excel only after you select **Refresh**.

### Cluster and edit data in Excel

You can identify groups of different cell values that may represent the same thing. Additionally, you can merge these values into one, thereby performing data cleaning.

**To cluster and edit data**

1. In the **CluedIn Excel Add-in** task pane, go to the **Cluster** tab.

1. Select the **Column Name** that you want to cluster, and then select **View Clusters**.

    ![The Cluster tab with Job Title selected as the Column Name and a View Clusters button]({{ "/assets/images/microsoft-integration/excel-add-in/cluster-column-name.png" | relative_url }})

    The clustering results page opens in a new window where you can view the clusters identified per the selected column.

1. If you want to merge the values in a cluster:

    1. Select the corresponding checkbox and enter the new cell value.

    1. Select **Merge & Update Worksheet**.

        ![The Cluster and Edit Job Title column view with a tolerance slider, a cluster of two similar values marked for merge, and Merge and Update Worksheet]({{ "/assets/images/microsoft-integration/excel-add-in/cluster-details.png" | relative_url }})

        The modified values are highlighted in orange. To send these changes to CluedIn, select **Publish** in the **CluedIn** group on the **Home** ribbon tab.

        Note that after applying a new cell value, you cannot revert this change using the standard Excel undo functionality. If you want to return the data to its original state, go to the **Load Data** tab of the **CluedIn Excel Add-in** task pane, and select **Load**. You will see a message informing you that all unpublished changes will be lost. If you agree to this, select **Confirm**.