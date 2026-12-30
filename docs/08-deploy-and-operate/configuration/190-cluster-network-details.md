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

The [Network](/administer/network) page shows the region, network range, and IP addresses of your cluster. A detail that has no value shows **Not configured**.

You can provide the values yourself, or let CluedIn detect some of them. Use the environment variables below on the CluedIn server, and then restart the server.

## Environment variables

| Environment variable | Default value | Description |
| --- | --- | --- |
| `CLUEDIN_APPSETTINGS__CLUSTER_REGION` | Empty | The Azure region of the cluster, for example `westeurope`. |
| `CLUEDIN_APPSETTINGS__CLUSTER_CIDR` | Empty | The network range of the cluster. |
| `CLUEDIN_APPSETTINGS__CLUSTER_EGRESSIPADDRESSES` | Empty | The outbound IP addresses, separated by commas. |
| `CLUEDIN_APPSETTINGS__CLUSTER_INGRESSIPADDRESSES` | Empty | The inbound IP addresses, separated by commas. |
| `CLUEDIN_APPSETTINGS__CLUSTER_DETECTENVIRONMENT` | `false` | Detects the region, network range, and inbound IP addresses that have no value. |

## Detection

When detection is on, CluedIn asks the Azure Instance Metadata Service for the region and network range, and looks up its own public address in DNS for the inbound IP addresses. Outbound IP addresses are never detected, so set them yourself. A value you set yourself is always used instead of a detected one. If the cluster is behind a proxy or gateway, DNS may return the address of that proxy, so set the inbound IP addresses yourself. When detection is off, CluedIn makes none of these calls.

## Set the variables in Helm

In the Helm values, add the variables to the main server role:

```yaml
application:
  cluedin:
    roles:
      main:
        extraConfiguration:
          CLUEDIN_APPSETTINGS__CLUSTER_DETECTENVIRONMENT: "true"
```
