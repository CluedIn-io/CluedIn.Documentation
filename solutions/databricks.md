---
title: Azure Databricks
url: https://documentation.cluedin.net/solutions/databricks
content_type: how-to
section: Solutions & integrations
---

# Azure Databricks

> how-to: Steps to accomplish one task.

In this article, you will learn how to connect CluedIn to an Azure Databricks workspace and onboard Unity Catalog tables into CluedIn as ingestion endpoints.

You manage the connections in **Azure Integration** > **Azure Databricks connections**. Each connection points to one Azure Databricks workspace. You can then reuse the connection every time you import tables from that workspace.

## Prerequisites

To connect CluedIn to Azure Databricks, you need the following:

- An Azure Databricks workspace with Unity Catalog enabled.
- CluedIn 5.1 or later. To find the release name of a CluedIn version, see the [release notes](https://documentation.cluedin.net/release-notes.md).
- The **Databricks Unity Catalog Import** feature, turned on in **Administration** > **Feature Flags**. It is off by default, and the Azure Databricks connections and import options are hidden while it is off. Its status is Beta, so turn it on only in a test environment, and contact CluedIn support to use it in production. Changing [feature flags](https://documentation.cluedin.net/administer/feature-flags.md) requires the **Token Management** [claim](https://documentation.cluedin.net/administer/users-and-roles/claims.md).
- The workspace URL — the URL you open the workspace with, for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- Credentials for one of the supported authentication types:
    - **Microsoft Entra ID service principal** — the tenant ID, client ID, and client secret of a Microsoft Entra ID app registration that was added to the workspace.
    - **Databricks service principal (OAuth secret)** — the client ID and an OAuth secret generated for a Databricks service principal.
    - **Personal access token** — a Databricks personal access token.
- Access, for the identity you connect with, to the Unity Catalog catalogs, schemas, and tables you want to onboard. CluedIn only shows what that identity can see.
- To preview and sync tables, a SQL warehouse the identity can use. Browsing Unity Catalog does not need a warehouse.

CluedIn encrypts the client secret and access token. They are never shown again after you connect.

## Create a connection

1. In CluedIn, go to **Azure Integration** > **Azure Databricks connections**, and then select **Create connection**.
1. Enter a **Name** for the connection and the **Workspace URL**.
1. In **Authentication**, select the authentication type, and then enter the credentials for it.
1. Optionally, select a default **SQL warehouse**. CluedIn uses it to preview and sync tables unless an import chooses a different one.
1. Select **Test connection**. When the connection works, CluedIn shows the metastore it connected to and how many catalogs the identity can access.
1. Select **Connect**.

The connection appears in the list. From the list, you can test, edit, or delete a connection, or rotate its credentials.

## Import Unity Catalog tables

1. Go to **Ingest** > **Sources**, open the import options, and then select **From Azure Databricks (Unity Catalog)**.
1. **Connect**: use an existing connection, or connect to a new Azure Databricks workspace. Optionally, choose the SQL warehouse to use for this import.
1. **Browse**: open a catalog and a schema, and then select the tables to onboard.
1. **Preview**: check the columns, primary keys, lineage, and sample rows of the selected tables.
1. **Map**: each table becomes its own ingestion endpoint, named after the table. To keep the ingestion endpoints in sync with Azure Databricks, turn on the sync option and choose a **Sync frequency** (every 15 minutes, hourly, or daily).

## Verify the result

- A new connection appears in **Azure Databricks connections**, with its workspace URL, authentication type, and metastore. **Test connection** from the list confirms it still works.
- Each imported table appears as its own ingestion endpoint under the data source. When sync is on, the data set shows its Azure Databricks sync status and schedule.

## What this changes

Creating a connection only saves the workspace URL and encrypted credentials; it reads nothing from Azure Databricks until you import tables. Importing tables creates ingestion endpoints and loads their rows into CluedIn. Records are not processed into golden records until you map and process the data.

After the import, map and process the data in each ingestion endpoint the same way as any other data set. For more information, see [Mapping](https://documentation.cluedin.net/ingest/mapping.md) and [Processing](https://documentation.cluedin.net/ingest/processing.md).

If you turn off the **Databricks Unity Catalog Import** feature after importing tables, their scheduled syncs pause until you turn it on again. While it is off, the data sets do not show their Azure Databricks sync status and schedule. The rows that were already imported stay in CluedIn.

## Related articles

- [Microsoft Fabric](https://documentation.cluedin.net/solutions/fabric.md)
- [Data sources](https://documentation.cluedin.net/ingest/data-sources.md)

Up: [Solutions & integrations](https://documentation.cluedin.net/solutions.md)
