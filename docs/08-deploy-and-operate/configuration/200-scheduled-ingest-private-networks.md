---
layout: cluedin
title: Scheduled Ingest on private networks
parent: Configuration
grand_parent: Deploy & operate
nav_order: 200
permalink: /operate/configuration/scheduled-ingest-private-networks
content_type: reference
tags: ["deployment", "network", "ingestion"]
last_modified: 2027-01-01
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

By default, Scheduled Ingest and Scheduled Writeback connect only to public addresses. If your source or target systems are on a private network, allow private addresses with a server setting. This requires CluedIn 5.1 or later.

{:.important}
Turn the setting on only if you trust everyone who can edit connections. They can then make the CluedIn server send requests to any system on your private network, including services inside the cluster.

## Environment variable

| Environment variable | Default value | Description |
| --- | --- | --- |
| `CLUEDIN_APPSETTINGS__INGEST_ALLOWPRIVATENETWORKADDRESSES` | `false` | Allows Scheduled Ingest and Scheduled Writeback to connect to private network addresses. It applies to every organization on the server. |

The setting does not change webhook subscriptions or the outbound connectivity test. These never connect to private addresses.

## Allowed addresses

CluedIn checks the address that a host name resolves to, each time it connects. This includes redirects.

| Address | Setting off | Setting on |
| --- | --- | --- |
| Public addresses | Allowed | Allowed |
| Private addresses: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, and `fc00::/7` | Blocked | Allowed |
| The server itself (loopback), link-local addresses, and cloud metadata services | Blocked | Blocked |
| Other reserved ranges, such as `100.64.0.0/10` | Blocked | Blocked |

When an address is blocked, the connection test or the run fails with a message that starts with **Address not allowed** and names the host.

{:.important}
Scheduled Ingest and Scheduled Writeback connect directly and do not use an outbound proxy. The server must be able to reach the source or target itself.

## Set the variable in Helm

1. Download the current cluster configuration file by running the following command:  
    `helm get values cluedin-platform -n cluedin -o yaml > Cluster-Current-values.yaml`

1. In the file, add the variable to the main and processing server roles, because both of them run connections:

    ```yaml
    application:
      cluedin:
        roles:
          main:
            extraConfiguration:
              CLUEDIN_APPSETTINGS__INGEST_ALLOWPRIVATENETWORKADDRESSES: "true"
          processing:
            extraConfiguration:
              CLUEDIN_APPSETTINGS__INGEST_ALLOWPRIVATENETWORKADDRESSES: "true"
    ```

1. Save the file and apply it to the cluster by running the following command:  
    `helm upgrade -i cluedin-platform cluedin/cluedin-platform -n cluedin --values Cluster-Current-values.yaml`

The upgrade restarts the servers with the new value.
