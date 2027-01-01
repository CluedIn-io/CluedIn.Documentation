---
layout: cluedin
title: Private network sources and targets
parent: Configuration
grand_parent: Deploy & operate
nav_order: 200
permalink: /operate/configuration/private-network-sources-and-targets
content_type: how-to
tags: ["deployment", "network", "ingestion", "writeback"]
last_modified: 2027-01-01
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Scheduled Ingest pulls data from other systems on a schedule, and Scheduled Writeback writes golden records back to them. By default, both connect only to public addresses. If a source or target is on your private network, turn on a server setting to allow private addresses.

{:.important}
Turn the setting on only if you trust both of the following, in every organization on the server: everyone who can edit Scheduled Ingest or Scheduled Writeback connections, and every system they connect to. Both can make the CluedIn server send requests to any system on your private network, including services inside the cluster.

- **People who can edit connections** choose the addresses in a connection and its source or target. To edit connections, a user needs at least Consulted access to the **Configured Integrations** claim (Scheduled Ingest) or the **Export Targets** claim (Scheduled Writeback).
- **Connected systems** choose addresses too. CluedIn follows their redirects, next-page links, delta links, and file download links, and these can point to private addresses.

Expect data from private systems to become readable in CluedIn. A connection test can show what a system answers, and a run ingests the answer as records.

## Prerequisites

- CluedIn 5.1 or later, with the **Scheduled Ingest** or **Scheduled Writeback** feature turned on. Both are off by default. See [Feature flags](/administer/feature-flags).
- Access to the cluster with `kubectl` and Helm. See [Connect to CluedIn cluster](/operate/configuration/connect-to-cluedin).
- A direct network route from the cluster to the source or target. Scheduled Ingest and Scheduled Writeback do not use an outbound proxy, whether this setting is on or off.

## Inputs

| Environment variable | Required | Default value | Description |
| --- | --- | --- | --- |
| `CLUEDIN_APPSETTINGS__INGEST_ALLOWPRIVATENETWORKADDRESSES` | No | `false` | Allows Scheduled Ingest and Scheduled Writeback to connect to private network addresses. It applies to every organization on the server. |

## Allow private network addresses

1. Find the version of the chart that is installed by running the following command. It is the number at the end of the **CHART** value, for example `3.0.0` in `cluedin-platform-3.0.0`.  
    `helm list -n cluedin`

1. Download the current cluster configuration file by running the following command:  
    `helm get values cluedin-platform -n cluedin -o yaml > Cluster-Current-values.yaml`

1. In the file, add the variable to the main server role. The processing and crawling roles read it from there too, so you do not need to set it on them:

    ```yaml
    application:
      cluedin:
        roles:
          main:
            extraConfiguration:
              CLUEDIN_APPSETTINGS__INGEST_ALLOWPRIVATENETWORKADDRESSES: "true"
    ```

1. Save the file and apply it to the cluster by running the following command. Replace `<chart-version>` with the version from step 1, so that the command changes only this setting and does not upgrade CluedIn:  
    `helm upgrade -i cluedin-platform cluedin/cluedin-platform --version <chart-version> -n cluedin --values Cluster-Current-values.yaml`

The upgrade restarts the servers with the new value. Restarting the servers without running the upgrade does not apply it.

## Verify the result

In CluedIn, open a Scheduled Ingest or Scheduled Writeback connection to a system on your private network, and then select **Test connection**. The message no longer starts with **Address not allowed**.

Do not use **Test outbound connectivity** on the [Network](/administer/network) page for this. It never connects to private addresses, whatever the setting is.

## What this changes

CluedIn checks the address that a host name resolves to, each time it connects. This includes redirects. An address in a blocked row is always blocked, even if it is also in the range of an allowed row.

| Address | Setting off | Setting on |
| --- | --- | --- |
| Loopback addresses (the server itself): `127.0.0.0/8` and `::1` | Blocked | Blocked |
| Link-local addresses: `169.254.0.0/16` and `fe80::/10` | Blocked | Blocked |
| Cloud metadata services and platform endpoints: `169.254.169.254`, `168.63.129.16`, `100.100.100.200`, `fd00:ec2::/32`, `fd20:ce::/32`, `fd00:c1::/32`, and `fd00:42::/32` | Blocked | Blocked |
| Other reserved ranges, such as `100.64.0.0/10` | Blocked | Blocked |
| Private addresses: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, and `fc00::/7` | Blocked | Allowed |
| Public addresses | Allowed | Allowed |

The setting does not change [webhook subscriptions](/publish/integration-patterns/webhook-subscriptions) or **Test outbound connectivity**. They do not accept private addresses.

## Turn the setting off

1. Follow the steps in [Allow private network addresses](#allow-private-network-addresses), but remove the variable from the file instead of adding it. If you also set it on another server role, remove it there too.

1. After the upgrade, test a connection to a system on your private network. The message starts with **Address not allowed**.

Connections to private systems then fail on their next run. Nothing is deleted.

## If something goes wrong

| Problem | Cause | What to do |
| --- | --- | --- |
| A connection test or run fails with a message that starts with **Address not allowed** | The host in the message resolves to an address that is blocked | If it is a private address, turn the setting on. The other blocked addresses cannot be allowed. |
| A Scheduled Ingest run of files fails with **Address not allowed** | The source gave a download address that is blocked. The run stops, so that no file is missed. | If it is a private address, turn the setting on. The next run continues with the files that are left. |
| A connection test or run fails with a message that starts with **Could not reach** | The server has no direct route to the system, for example because the cluster can only reach it through an outbound proxy | Allow a direct connection from the cluster to the system in your firewall. |
