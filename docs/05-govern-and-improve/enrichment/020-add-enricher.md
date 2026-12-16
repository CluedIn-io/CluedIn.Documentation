---
layout: cluedin
title: Add an enricher
parent: Enrichment
grand_parent: Govern & improve
nav_order: 20
permalink: /govern/enrichment/add-enricher
content_type: how-to
redirect_from: ["/preparation/enricher/add-enricher"]
source_path: docs/050-preparation/enricher/020-add-enricher.md
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Add an enricher when you want CluedIn to add information from a third-party source to your golden records. While CluedIn offers a range of predefined enrichers for your use, you also have the option to create custom enrichers tailored to your specific needs. An added enricher is active: it enriches golden records during processing, and you can trigger enrichment for golden records that were processed before you added it.

## Prerequisites

- The **Enrichment** claim to add and edit enrichers, and the **Data Management** claim to trigger enrichment for a golden record. See [Claims](/administer/users-and-roles/claims).
- The details the enricher needs, such as an API key for the external service. The fields depend on the enricher; see its page under [Enricher reference](/govern/enrichment/enricher-reference).
- Golden records that have values in the vocabulary keys the enricher uses as input. If the enricher has no vocabulary key value to search with, it cannot look for additional information. See [Concept of enricher](/govern/enrichment/concept-of-enricher).

## Add and configure an enricher

You can add an enricher both before and after processing the data.

**To add and configure an enricher**

1. On the navigation pane, go to **Preparation** > **Enrich**.

1. Select **Add enricher** > **Add manually**.

1. On the **Choose Enricher** tab, select the needed enricher, and then select **Next**.

1. On the **Configure** tab, enter the authentication details. The list of fields that you need to complete depends on the selected enricher. You can complete the fields now or do it later on the enricher details page.

1. Optional: select **Configure with AI** to have AI suggest the configuration. See [Configure with AI](#configure-with-ai).

1. Select **Save**.

    ![Animation: from Enrich, Add Enricher is selected, an enricher is chosen, its Configure tab is completed, and the details page opens]({{ "/assets/images/preparation/enricher/add-enricher.gif" | relative_url }})

    The enricher details page opens, where you can view and change configuration information and other settings. The enricher is active, which means that the enrichment process will begin immediately after you start [processing](/ingest/processing/process-data). If you have already processed the data before adding an enricher, you can trigger the enrichment for the existing golden records.

On the enricher details page, you can manage the enricher:

- Change the display name of the enricher. 

- Select the source of data coming through the enricher.

- Specify the quality of data coming through the enricher.

- Inactivate the enricher if you no longer need it.

- Manage users who have access to the data coming through the enricher. For more details, see [Data access](/administer/users-and-roles/data-access).

## Add an enricher from a file

If you already have an enricher's configuration, for example one exported from another environment or kept in source control, you can add the enricher by uploading a settings file instead of filling in the **Configure** tab. You can also use a file to update an enricher that already exists.

You can upload either of these:

- A `.json` settings file. The enricher keeps its default icon.
- A `.zip` file that contains exactly one `.json` settings file and, optionally, an image (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp` or `.svg`) to use as the enricher's icon.

The file can be up to 1000 KB.

**To add an enricher from a file**

1. On the navigation pane, go to **Preparation** > **Enrich**.

1. Select **Add enricher** > **Add from file**.

    ![The Add enricher menu on the enrichers list, with the options Add manually and Add from file]({{ "/assets/images/preparation/enricher/add-from-file/add-enricher-menu.png" | relative_url }})
    {: .documentation-screenshot}

1. Drag the file onto the panel, or select **Browse files** and choose it.

1. If the `.zip` file contains an image, adjust the crop to choose the part of the image that becomes the enricher's icon. The two previews below the image show how the icon will look.

    ![The Add Enricher panel after a ZIP file was selected: the icon from the file in a crop area, two icon previews, a warning that the file version is older than the installed enricher version, and a summary that the file creates a new Web enricher with its landing zone, the icon from the file, and its settings]({{ "/assets/images/preparation/enricher/add-from-file/add-from-file-panel.png" | relative_url }})
    {: .documentation-screenshot}

1. Review the summary of what adding the file will do, and any warnings, and then select **Add**.

    The summary shows whether the file creates a new enricher or updates an existing one, and the enricher type. For a new enricher, it also shows the name, source, and source quality that the file sets, and the landing zone that records are sent to, if mapping is enabled in the file. For an update, it shows the name, source, and source quality that will be saved.

    Under **Settings**, the summary lists each setting that the file sets, in the order of the enricher's form, with its value:

    - Passwords, such as API keys, are shown as `••••••`.
    - Settings listed in `hiddenFields` are shown as **Hidden**, without their values.
    - Scripts and other text of more than one line are shown as a line count, for example **Script, 3 lines**.
    - Filters are shown as the number of rules.
    - Settings that the enricher doesn't have, and empty settings, are not listed.

    ![The Add Enricher panel after a REST API settings file was selected: a summary that the file creates a new REST API enricher, with its landing zone, the default icon, and the values of its settings, with the API key masked and the script shown as a line count]({{ "/assets/images/preparation/enricher/add-from-file/add-from-file-summary.png" | relative_url }})
    {: .documentation-screenshot}

    If the file creates a new enricher, the enricher details page opens. If the file updates an existing enricher, its configuration is saved and the panel closes.

### Settings file format

The settings file is a JSON object with the following properties.

| Property | Required | Description |
|--|--|--|
| `providerId` | Yes | The ID of the enricher type, for example `41FD7617-F9AD-45AA-A20A-04F2C26BDDC6` for the [Web](/govern/enrichment/web) enricher. It must match an enricher that is available in your organization. |
| `authInfo` | Yes | The enricher's configuration: the same values as the fields on the **Configure** tab. The names of the properties depend on the enricher. |
| `enricherLandingZone` | When `authInfo.enricherV2SendToLandingZone` is `true` | The settings for sending the enricher's results to a data set for mapping. |
| `enricherId` | No | The ID of an existing enricher to update. Leave it empty, or leave it out, to create a new enricher. If no enricher in your organization has this ID, for example because the file comes from another environment, the panel says so and adding the file creates a new enricher. The file's `providerId` must be for the same type of enricher as the existing one. |
| `hiddenFields` | No | The names of `authInfo` properties to hide on the enricher details page. To show a hidden property again, update the enricher with a file whose `authInfo` sets `<property>_hidden` to `false`, for example `"websiteKey_hidden": false`. |
| `version` | No | The version of the enricher that the file was made for. If it is older than the installed enricher, CluedIn shows a warning so that you can check the settings before you add the enricher. |
| `enricherName`, `source`, `sourceQuality` | No | The enricher's display name, source, and source quality. `source` must be one of the values in the **Source** list on the enricher details page, for example `IT department`. `sourceQuality` is a whole number from 0 to 10. When you create an enricher, properties that you leave out get their default values. When you update an enricher, they keep their current values. |

For example, this file adds a Web enricher that enriches `/companies` golden records using their `companies.website` vocabulary key:

```json
{
    "version": "4.6.0",
    "providerId": "41FD7617-F9AD-45AA-A20A-04F2C26BDDC6",
    "enricherId": "",
    "authInfo": {
        "acceptedEntityType": "/companies",
        "websiteKey": "companies.website",
        "enricherV2SendToLandingZone": true
    },
    "enricherLandingZone": {
        "name": "Web",
        "entityType": "/companies",
        "autoMap": true,
        "origin": "web",
        "vocabKeyPrefix": "website",
        "autoSubmission": false,
        "useEnricherOriginEntityCode": true,
        "supportConfidenceScore": false,
        "minConfidenceScore": 0,
        "maxConfidenceScore": 100
    }
}
```

{:.note}
To see the version of each enricher when you add one manually, go to **Administration** > **Settings** > **Advanced settings**, and then turn on **Display enricher version** in the **Enrichers** section. The version then appears next to each enricher on the **Choose Enricher** tab. The warning about an older file version appears whether or not this setting is on.

## Export an enricher

You can export an enricher's configuration to a file, and then add the file with **Add enricher** > **Add from file**. Use this to copy an enricher to another environment, keep its configuration in source control, or create a similar enricher. You can export one enricher at a time.

To export an enricher, you need **Accountable** access to the **Enrichment** claim, because the exported file can contain the enricher's secrets. The default **OrganizationAdmin** role has **Consulted** access to this claim, so an administrator might need to raise it first. See [Roles](/administer/users-and-roles/roles).

**To export an enricher**

1. On the navigation pane, go to **Preparation** > **Enrich**, and then open the enricher.

1. In the upper-right corner of the enricher details page, select the vertical ellipsis button (**More actions**) > **Export**.

    ![The More actions menu on the enricher details page, with Export above Clear cache, Remove records and Delete enricher]({{ "/assets/images/preparation/enricher/export/more-actions-export.png" | relative_url }})
    {: .documentation-screenshot}

1. In the **Export enricher** dialog, choose what happens when the file is added:

    - **Keep enricher ID** (default) – The file includes the enricher's ID in `enricherId`, so adding the file in this organization updates this enricher.
    - **New enricher** – `enricherId` is left empty, so adding the file creates a new enricher.

1. To include the enricher's secrets in the file, select **Include secrets**. A warning reminds you that the file will then contain credentials. Store and share it securely.

    ![The Export enricher dialog with Keep enricher ID selected, Include secrets cleared, and a note that API keys, tokens and passwords are left out of the file]({{ "/assets/images/preparation/enricher/export/export-dialog.png" | relative_url }})
    {: .documentation-screenshot}

1. Select **Export**. The file is downloaded and named after the enricher:

    - If the enricher has a custom icon, the file is a `.zip` file that contains the `.json` settings file and the icon.
    - Otherwise, the file is a `.json` settings file.

Each export is recorded in the enricher's **Audit log** as **Exported enricher without secrets** or **Exported enricher with secrets**.

### What the exported file contains

The `.json` settings file has the [settings file format](#settings-file-format):

| Property | Exported value |
|--|--|
| `version` | The version of the enricher that is installed. |
| `providerId` | The ID of the enricher type. |
| `enricherId` | The enricher's ID with **Keep enricher ID**, or empty with **New enricher**. |
| `enricherName`, `source`, `sourceQuality` | The enricher's display name, source, and source quality. |
| `authInfo` | The enricher's configuration, without secrets unless **Include secrets** is selected. |
| `hiddenFields` | The names of the settings that are hidden on the enricher details page. |
| `enricherLandingZone` | The enricher's landing zone settings, only when **Enable Mapping** is on. |

### Secrets

If you don't select **Include secrets**, the following settings are left out of `authInfo`:

- The enricher's password fields, such as **API Key** or **API Secret**.
- Any other text setting whose name ends in `token`, `secret`, `password`, `credential`, `connectionstring`, `clientid` or `accounts`, including settings nested inside other settings, such as `apiToken` in a list of request headers. On/off settings and numbers are kept whatever their name, such as `useDefaultCredential`.

All other settings are exported as they are, even if they contain a secret that you typed into them, such as the value of an `Authorization` header, a key in a URL, or a script. Check these settings before you share the file.

The secrets are left out of the file, not set to empty values. As a result:

- **When the file updates an existing enricher** (**Keep enricher ID**), the enricher keeps its current secrets.
- **When the file creates a new enricher**, the **Add Enricher** panel asks for the password fields that the file leaves out. **Add** stays disabled until you fill in the ones the enricher requires. Other settings left out by their name, such as a client ID, aren't asked for: enter them on the enricher's **Settings** page after you add it.

    ![The Add Enricher panel for an exported REST API file: the summary of the new enricher, a warning that the file does not include all secrets, and an API Key field to fill in]({{ "/assets/images/preparation/enricher/export/add-from-file-missing-secrets.png" | relative_url }})
    {: .documentation-screenshot}

## Configure with AI

Instead of filling in the **Configure** tab yourself, you can have AI suggest the vocabulary keys and, optionally, a filter, a rate limit, or a recurring schedule for the enricher.

![The Configure with AI panel on the Add Enricher dialog's Configure tab, with a Business domain selector, a Prompt field, and a Suggest settings button]({{ "/assets/images/preparation/enricher/configure-with-ai/configure-with-ai-panel.png" | relative_url }})
{: .documentation-screenshot}

**To configure an enricher with AI**

1. On the **Configure** tab, select **Configure with AI**.

1. Select the **Business domain** to enrich. AI reads the vocabulary keys that belong to this business domain to find candidates for the enricher's fields.

1. Optional: enter a **Prompt** with extra context, or ask AI to add a filter, a rate limit, or a recurring schedule. Drag a vocabulary key from the **Vocabulary keys** list into the prompt to reference it directly.

1. Optional: expand **Advanced** to choose a different AI endpoint. By default, suggestions use the organization's default AI endpoint.

1. Select **Suggest settings**.

   AI fills in the fields on the **Configure** tab with its suggestions. Each suggested field is labeled **AI suggested**, with the reason for that suggestion.

   ![The Configure tab after AI suggested settings: a summary banner showing the business domain, prompt and number of settings suggested, with Undo all and Suggest again buttons]({{ "/assets/images/preparation/enricher/configure-with-ai/ai-suggested-summary.png" | relative_url }})
   {: .documentation-screenshot}

1. Review the suggestions before saving the enricher:

   - For a vocabulary key field, AI fills in its best match. If more than one vocabulary key is a plausible match, the field is labeled **Requires manual action** and lists the **Possible keys** to choose from.
   - If your prompt asked for a rate limit or a recurring schedule, review the suggested values under **Rate Limiting** and **Recurring Enrichment** further down the **Configure** tab.

   ![The Website Vocabulary Key field with two AI-suggested possible keys, and Enable Rate Limiting turned on with a reason and a suggested number of calls]({{ "/assets/images/preparation/enricher/configure-with-ai/vocabulary-and-rate-limit-suggestion.png" | relative_url }})
   {: .documentation-screenshot}

   ![The Recurring Enrichment toggle turned on with an AI-suggested reason, and the Schedule Frequency fields below it showing the suggested repeat interval and days]({{ "/assets/images/preparation/enricher/configure-with-ai/schedule-suggestion.png" | relative_url }})
   {: .documentation-screenshot}

1. Optional: change any suggested value yourself, select **Suggest again** to rescan with a different prompt or business domain, or select **Undo all** to discard every AI suggestion and restore the values you had before.

1. Select **Save** on the **Configure** tab to save the enricher with the reviewed configuration.

{:.note}
**Configure with AI** only fills in the fields on the **Configure** tab; it does not save the enricher. Nothing from the AI suggestions is applied until you select **Save**.

## Trigger enrichment 

If you process the data and then add an enricher, the enrichment won't start automatically. To enrich the existing golden records, you can trigger enrichment in one of the following ways:

- Using the GraphQL tool.

- Manually trigger enrichment for each golden record.

**To trigger enrichment using the GraphQL tool**

1. On the navigation pane, go to **Consume** > **GraphQL**.

1. Enter a query to enrich all golden records that belong to a certain business domain. Replace _/Organization_ with the needed name of business domain.

    ```
    {
     search(query: "entityType:/Organization") {
         entries {
             actions {
                 enrich
             }
         }
     }
    }
    ```

1. Execute the query.

    You triggered the enrichment for the golden records belonging to the specified business domain. Now, you can view the enrichment results on the golden record details page.

**To trigger enrichment for each golden record manually**

1. Find and open the needed golden record.

1. In the upper-right corner of the golden record details page, select **More** > **Trigger external enrichment**.

    ![Animation: on the Organization golden record CluedIn, More is opened and Trigger external enrichment is selected]({{ "/assets/images/preparation/enricher/trigger-enrichment.gif" | relative_url }})

    Now, you can view the enrichment results on the golden record details page.

## View enrichment results

The **Properties** tab of the golden record lists new properties added through enrichment. The source of these properties is specified based on the type of enricher through which they were obtained.

![Animation: the Properties tab of the enriched CluedIn golden record, listing new properties with the enricher as their source]({{ "/assets/images/preparation/enricher/enricher-properties.gif" | relative_url }})

According to the [data life cycle](/get-started/core-concepts/data-life-cycle), properties added through enrichment appear in CluedIn as a clue. This clue is then transferred to the data part, which in turn becomes the constituent element of the golden record. The **History** tab of the golden record contains all the data parts that make up that golden record, including the data parts that came from the enricher. For more information, see [History](/master/golden-records/history).

![Animation: the History tab of the enriched CluedIn golden record, showing the data part that came from the enricher]({{ "/assets/images/preparation/enricher/enricher-history.gif" | relative_url }})

## Verify the result

- **After you save the enricher**, its details page opens and the enricher is active. This means that the configuration is saved; it does not mean that any golden record has been enriched yet.
- **After processing or triggering enrichment**, the new properties appear on the golden record's **Properties** tab and the enricher's data part on its **History** tab, as described in [View enrichment results](#view-enrichment-results). Enrichment data goes through the processing pipeline like any other clue, so it appears on the golden record once processing has finished, not at the moment you trigger it.
- If the enricher returns more than one possible match for a golden record, the candidates are not applied. They are stored on the enricher's **Matches** tab for review. See [Multi-match enrichment](/govern/enrichment/multi-match).

## What this changes

- **Adding an enricher saves its configuration and makes it active.** From then on, golden records are enriched when data is [processed](/ingest/processing/process-data). Golden records that were processed before you added the enricher are not enriched until you [trigger enrichment](#trigger-enrichment).
- **Enrichment changes golden records.** Information from the enricher arrives as a clue with the same primary identifier as the golden record. During processing, CluedIn turns it into a data part and merges it into the existing golden record by identifiers, so the golden record gains new properties and a new data part in its history. See [Concept of enricher](/govern/enrichment/concept-of-enricher).
- **Triggering enrichment with GraphQL** acts on every golden record that the search query returns, for example all golden records of a business domain.
- **To remove enriched data**, [delete the enricher's data part](/master/golden-records/delete-data-parts-from-golden-records) from the golden record. A data part from an enricher may appear again, so inactivate the enricher before you delete it.
- **Adding from a file with an `enricherId` of an existing enricher overwrites that enricher's configuration** with the `authInfo` in the file. The enricher's other settings, such as its data set mapping, are not changed.
- **Exporting an enricher doesn't change it.** It downloads a file and adds an entry to the enricher's audit log.
- **Selecting Suggest settings only fills in the Configure tab.** AI suggestions are not saved, and the enricher is not created, until you select **Save**.

## If something goes wrong

- **Existing golden records are not enriched.** Enrichment does not start automatically for data processed before the enricher was added. [Trigger enrichment](#trigger-enrichment).
- **The enricher finds nothing for a golden record.** Check that the golden record has a value in the vocabulary key the enricher searches with, and that the enricher's authentication details are complete on the enricher details page.
- **Enrichment results wait for review instead of appearing on the golden record.** The enricher returned several candidates. Review them on the **Matches** tab; see [Multi-match enrichment](/govern/enrichment/multi-match).
- **Deleted enrichment data comes back.** Inactivate the enricher, and then delete the data part again.
- **Add is disabled after you select a settings file.** The panel shows why. For example, the `.zip` file has no `.json` settings file or more than one, `providerId` or `authInfo` is missing, `providerId` doesn't match an enricher available in your organization, or a JSON file in the `.zip` file is not valid JSON. When the file updates an existing enricher (`enricherId`), its `providerId` must also be for the same type of enricher; a file for a REST API enricher can't update a Web enricher. If CluedIn can't check whether the enricher with that `enricherId` exists, for example because of a network error, select the file again to retry. Fix the file, select **Reset File**, and select it again.
- **The file is not supported or is too large.** Only `.json` and `.zip` files of up to 1000 KB are accepted.
- **Export fails for an enricher with Enable Mapping on.** The landing zone settings are read from the data set of the enricher. If they can't be read, or the enricher has no data set, nothing is downloaded, so that you don't get a file that can't be added. Try again later; if the enricher's data set was deleted, the enricher can't be exported.
- **Export is not in the More actions menu.** You need **Accountable** access to the **Enrichment** claim.
- **Suggest settings is disabled.** Select a **Business domain** first; AI needs it to find vocabulary key candidates.
- **AI could not suggest a configuration.** This can happen when no AI endpoint is configured, or when the AI request fails. Expand **Advanced** to check or change the AI endpoint, and try **Suggest settings** again. You can still fill in the **Configure** tab yourself.
