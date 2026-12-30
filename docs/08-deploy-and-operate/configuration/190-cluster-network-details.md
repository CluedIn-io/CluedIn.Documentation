---
layout: cluedin
title: Cluster network details
parent: Configuration
grand_parent: Deploy & operate
nav_order: 190
permalink: /operate/configuration/cluster-network-details
content_type: reference
tags: ["deployment", "network", "ip addresses"]
last_modified: 2026-12-30
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

The [Network](/administer/network) page shows the region, network range, and IP addresses of your cluster. You can provide the values yourself, or let CluedIn detect some of them. Both require CluedIn 5.1 or later.

## Environment variables

Set these variables on the CluedIn server. See [Set the variables in Helm](#set-the-variables-in-helm).

| Environment variable | Label on the Network page | Default value | Description |
| --- | --- | --- | --- |
| `CLUEDIN_APPSETTINGS__CLUSTER_REGION` | **Region** | Empty | The Azure region of the cluster, for example `westeurope`. |
| `CLUEDIN_APPSETTINGS__CLUSTER_CIDR` | **Network range (CIDR)** | Empty | The network range of the cluster in CIDR notation, for example `10.0.0.0/16`. Use the subnet of the cluster nodes, which is also what detection returns. The value is shown as you enter it. |
| `CLUEDIN_APPSETTINGS__CLUSTER_EGRESSIPADDRESSES` | **Outbound IP address(es)** | Empty | The outbound IP addresses, separated by commas. |
| `CLUEDIN_APPSETTINGS__CLUSTER_INGRESSIPADDRESSES` | **Inbound IP address(es)** | Empty | The inbound IP addresses, separated by commas. |
| `CLUEDIN_APPSETTINGS__CLUSTER_DETECTENVIRONMENT` | None | `false` | Detects the region, network range, and inbound IP addresses that have no value. |

## Detection

A value you set yourself is always used instead of a detected one. When detection is off, CluedIn makes none of the calls below.

| Detail | How it is detected |
| --- | --- |
| Region | From the Azure Instance Metadata Service. Not detected outside Azure. |
| Network range | From the Azure Instance Metadata Service. This is the subnet of the node that the server runs on, not the pod range or the whole virtual network. Not detected outside Azure. |
| Inbound IP addresses | By looking up CluedIn's own host name in DNS, from inside the cluster. Only IPv4 addresses are returned. |
| Outbound IP addresses | Never detected. Set them yourself. |

{:.important}
The detected inbound IP addresses are whatever DNS returns inside the cluster, which is not always the address that external systems connect to. Set the inbound IP addresses yourself if the cluster is behind a proxy or gateway, because DNS may return the address of that proxy. Do the same if it uses an internal load balancer or private DNS, because DNS may return a private address.

## Details without a value

| Label | Meaning |
| --- | --- |
| **Not configured** | The value is not set, and CluedIn did not try to detect it. |
| **Not available** | Detection is on, but found no value. |

## Set the variables in Helm

1. Download the current cluster configuration file by running the following command:  
    `helm get values cluedin-platform -n cluedin -o yaml > Cluster-Current-values.yaml`

1. In the file, add the variables to the main server role. For example, to turn detection on and set the outbound IP addresses:

    ```yaml
    application:
      cluedin:
        roles:
          main:
            extraConfiguration:
              CLUEDIN_APPSETTINGS__CLUSTER_DETECTENVIRONMENT: "true"
              CLUEDIN_APPSETTINGS__CLUSTER_EGRESSIPADDRESSES: "203.0.113.10,203.0.113.11"
    ```

1. Save the file and apply it to the cluster by running the following command:  
    `helm upgrade -i cluedin-platform cluedin/cluedin-platform -n cluedin --values Cluster-Current-values.yaml`

The upgrade restarts the main server with the new values. Restarting the server without running the upgrade does not apply them.
