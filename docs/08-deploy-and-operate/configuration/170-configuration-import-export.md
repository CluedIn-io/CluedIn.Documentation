---
layout: cluedin
title: Configuration import and export
parent: Configuration
grand_parent: Deploy & operate
nav_order: 170
permalink: /operate/configuration/configuration-import-export
content_type: how-to
redirect_from: ["/administration/configuration-import-export"]
tags: ["administration", "configuration", "deployment", "import", "export"]
last_modified: 2026-12-30
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The **Configuration Import / Export** feature lets you move CluedIn configuration between environments directly from the user interface.

It is designed for scenarios where you configure CluedIn in one environment—for example, **Development**—and then want to promote that configuration to **Test** and **Production** without having to run PowerShell scripts.

A typical promotion flow is:

```text
Development  ->  Export configuration  ->  Configuration package
                                              |
                                              v
Test         <-  Import configuration  <------
                                              |
                                              v
Production   <-  Import approved configuration
```

This makes it easier for administrators and implementation teams to keep environments aligned while still maintaining separate Development, Test, and Production instances.

{:.important}
Configuration Import / Export moves **CluedIn configuration** between environments. It is not used to copy the mastered data stored in an environment and it does not deploy or upgrade the CluedIn application or its infrastructure.

## When to use Configuration Import / Export

Use the UI-based Configuration Import / Export experience when you want to:

- Promote configuration from Development to Test or Production.
- Reproduce an approved configuration in another CluedIn environment.
- Move configuration without installing or running PowerShell tooling.
- Perform occasional or administrator-driven environment synchronization.
- Create a configuration package that can be reviewed and then imported into another environment.
- Send the whole configuration [directly to a connected environment](#send-configuration-to-a-connected-environment), without a file.

For example, you might configure business domains, mappings, rules, streams, or other supported CluedIn configuration in Development, validate it, and then export the configuration for import into Test.

After testing is complete, the approved configuration can then be promoted to Production.

## Prerequisites

- Access to [feature flags](/administer/feature-flags), so that you can turn on the features below. It comes with the **Token Management** [claim](/administer/users-and-roles/claims). If you do not have it, ask your administrator.
- The **Configuration Import / Export** feature, turned on in **Administration** > **Feature Flags** in every environment that you export from or import into. It is off by default, and the page is hidden while it is off. Its status is Alpha.
- Optionally, the **Configuration Transfer Selection and Preview** feature, turned on in the same place. It was added in CluedIn 5.1 and is off by default. Its status is Beta. You need it to choose what to export or import, and to review a package before you import it.

To find the release name of a CluedIn version, see the [release notes](/release-notes).

{:.important}
Turn on Alpha and Beta features only in a test environment. To use one in production, contact CluedIn support. For more information, see [Feature flags](/administer/feature-flags).

### Without selection and preview

In versions before CluedIn 5.1, and while **Configuration Transfer Selection and Preview** is off:

- An export starts as soon as you select **Start export**. You cannot choose what it includes.
- An import starts as soon as you choose the package file. You cannot review the package first, and everything in it is imported.
- The export report, the progress details, the **How to use** guide, and the **Reprocess data** action are not available.

## Open Configuration Import / Export

To open the feature:

1. On the navigation pane, go to **Administration**.

1. Select **Configuration Import / Export**.

The page contains separate areas for:

- **Exports** – create and manage configuration packages produced from the current environment.
- **Imports** – import a configuration package into the current environment.
- **Instances** – [connect to another environment and send configuration directly](#send-configuration-to-a-connected-environment). This area is available only when its feature is turned on.

## Export configuration

Use an export to capture configuration from the current CluedIn environment.

For example, if Development contains the latest approved configuration, create the export from Development before moving it into Test.

**To export configuration**

1. Go to **Administration** > **Configuration Import / Export**.

1. Select **Exports**.

1. Select **Start export**. If **Configuration Transfer Selection and Preview** is off, the export starts now, and you can skip the next two steps.

1. Select the CluedIn configuration that you want to include.

1. Start the export.

CluedIn creates a configuration package that can be transferred to another environment.

Unless you choose the vocabularies yourself, the package contains only vocabularies that are in use. It never contains the passwords of export targets or the SQL connection details of data sources.

The export history on the page lets you keep track of configuration exports that have been created.

{:.note}
The configuration options available for export can vary depending on the CluedIn version and features enabled in the environment.

## Import configuration

Use an import to apply a previously exported configuration package to another CluedIn environment.

For example, after exporting configuration from Development:

1. Open the Test environment.

1. Go to **Administration** > **Configuration Import / Export**.

1. Select **Imports**.

1. Select **Import configuration**, and then choose the configuration package exported from Development. If **Configuration Transfer Selection and Preview** is off, the import of everything in the package starts now, and you can skip the next two steps.

1. Review the configuration to be imported.

1. Run the import.

Imported rules apply only to new data until you reprocess the existing data. When **Configuration Transfer Selection and Preview** is on, you can do that with **Reprocess data** in the list of imports. Otherwise, [reprocess the rules](/govern/rules/manage-rules#reprocess-rules) from the list of rules.

If the import creates export targets or SQL data sources, enter their passwords and connection details in the new environment, because the package does not contain them.

After validating the configuration in Test, you can repeat the process to promote the approved package to Production.

## Send configuration to a connected environment

In CluedIn 5.1 and later, you can connect to another CluedIn environment and send configuration in either direction without downloading a file. To use PowerShell scripts instead, see [Sync configuration between environments](/operate/configuration/sync-configuration-between-environments).

{:.important}
A sync always sends the **whole configuration**. You can't select items as you can in an export. Items that already exist in the receiving environment, such as rules, streams, and export targets, are updated. If you want to transfer only some items, use an export and an import.

### Before you connect

- In both environments, turn on **Configuration Sync Between Instances** in [**Administration** > **Feature Flags**](/administer/feature-flags). The feature is off by default. To see the page it is on, also turn on **Configuration Import / Export** in the environment you work in.
- Both features are at a status below Production. Before you use them in a production environment, read about [feature statuses](/administer/feature-flags).
- Both environments must run exactly the same version of CluedIn. Otherwise, the preview and the sync fail.
- You need the Accountable access level for the **Tenant Management** claim.
- In the other environment, [generate an API token](/administer/api-token) with the **Tenant Management** claim set to **Accountable**.

### Connect to another environment

1. Go to **Administration** > **Configuration Import / Export** > **Instances**.

1. Select **Add instance**.

1. Fill in the connection details:

    | Field | What to enter |
    |--|--|
    | **Display name** | A name for the other environment, such as `Staging`. |
    | **Base URL** | The address of the other environment. It must start with `https://`. |
    | **API token** | The token that you generated in the other environment. |

1. Select **Test connection**.

1. Select **Add instance**.

### Compare and sync

1. On the **Instances** page, select **Compare & sync** next to the environment.

    CluedIn shows the number of records, and of items such as rules and streams, in both environments. Equal numbers don't mean that the configuration is the same.

1. In **Direction**, choose whether to push your configuration to the other environment or pull its configuration into yours.

1. Select **Preview changes**. For each type of item, the preview shows how many are new and how many are already there.

1. Select **Sync now**, and then confirm.

When the sync has finished, the pane shows **Sync completed successfully** or the reason why it failed. Each sync is also listed under **Sync history**. After that, check the configuration in the receiving environment, because single items can be skipped, for example, when several streams have the same name.

{:.note}
To keep a copy of the configuration that a sync updates, first create an export in the receiving environment.

## Recommended Development, Test, and Production flow

A common process is:

1. **Configure in Development** – create and modify CluedIn configuration in the Development environment.

1. **Export from Development** – create a configuration package after the changes are ready for testing.

1. **Import into Test** – import the package into the Test environment.

1. **Validate in Test** – confirm that the imported configuration behaves as expected with the Test environment and its data.

1. **Promote the approved configuration** – use the approved configuration package to import the same configuration into Production.

This approach helps avoid manually recreating the same configuration in every environment.

It also reduces configuration drift because Test and Production can be based on the same configuration that was prepared in Development.

## Configuration Import / Export vs Product Deployment Toolkit

The UI-based Configuration Import / Export feature **does not replace the CluedIn Product Deployment Toolkit**.

Both approaches are intended to help move CluedIn configuration between environments, but they are optimized for different operating models.

| Approach | Best suited for |
|--|--|
| **Configuration Import / Export in the CluedIn UI** | Administrator-driven or occasional configuration promotion where users want to export and import configuration without running scripts. |
| **CluedIn Product Deployment Toolkit** | Automated configuration promotion, CI/CD pipelines, source-controlled releases, repeatable deployments, and integration with DevOps processes. |

### Use the UI when

The UI is a good choice when:

- An administrator wants to promote configuration manually.
- Configuration deployments happen occasionally.
- You do not need configuration deployment to be triggered automatically by a pipeline.
- You want a simpler experience without PowerShell.

### Use the Product Deployment Toolkit when

The Product Deployment Toolkit remains the preferred option when:

- Configuration promotion is part of a **CI/CD process**.
- Configuration must be stored and versioned in Git.
- Pull requests or other approval gates are part of the release process.
- Test and Production deployments should be automated.
- You need repeatable scripted deployments.
- Your organization treats CluedIn configuration as code.

For an example of using the Product Deployment Toolkit with GitHub Actions, see [CI/CD for CluedIn configuration with GitHub Actions](/operate/configuration/configuration-cicd).

## Choose the approach that fits your release process

The UI and Product Deployment Toolkit can coexist.

For example, a smaller implementation team might use Configuration Import / Export to manually move approved changes between environments, while an enterprise DevOps team might use the Product Deployment Toolkit to promote configuration automatically through Development, Test, and Production.

The important distinction is the **deployment mechanism**, not the configuration-management goal:

- The **UI** provides an interactive way to export and import configuration.
- The **Product Deployment Toolkit** provides a scriptable way to automate the same type of environment promotion as part of CI/CD.
