---
layout: cluedin
title: Network
parent: Administer
nav_order: 90
permalink: /administer/network
content_type: reference
tags: ["administration", "network", "connectivity", "ip addresses"]
last_modified: 2026-12-30
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

**Network** (available from the administration menu) shows read-only information about your CluedIn cluster's network, and lets you test whether the cluster can reach a specific destination.

## Cluster details

The **Cluster details** section shows your CluedIn cluster's region, CIDR, and inbound and outbound IP address(es). Outbound IP addresses are useful when a customer's export target needs to allowlist CluedIn's traffic — see, for example, the [Snowflake connector](/publish/export-targets/snowflake-connector) documentation. Inbound IP addresses are useful when an external system needs to allowlist traffic it receives from CluedIn, such as a webhook callback.

![The Network page, showing Cluster details and the Test outbound connectivity control]({{ "/assets/images/administration/network/network-page.png" | relative_url }})

### Set or detect the cluster details

A detail that has no value shows **Not configured**. You can provide the values yourself, or let CluedIn detect some of them. Both are done with environment variables on the CluedIn server, and take effect after a server restart.

| Environment variable | Default value | Description |
| --- | --- | --- |
| `CLUEDIN_APPSETTINGS__CLUSTER_REGION` | Empty | The Azure region of the cluster, for example `westeurope`. |
| `CLUEDIN_APPSETTINGS__CLUSTER_CIDR` | Empty | The network range of the cluster. |
| `CLUEDIN_APPSETTINGS__CLUSTER_EGRESSIPADDRESSES` | Empty | The outbound IP addresses, separated by commas. |
| `CLUEDIN_APPSETTINGS__CLUSTER_INGRESSIPADDRESSES` | Empty | The inbound IP addresses, separated by commas. |
| `CLUEDIN_APPSETTINGS__CLUSTER_DETECTENVIRONMENT` | `false` | Detects the region, network range, and inbound IP addresses that have no value. |

When detection is on, CluedIn asks the Azure Instance Metadata Service for the region and network range, and looks up its own public address in DNS for the inbound IP addresses. Outbound IP addresses are never detected, so set them yourself. A value you set yourself is always used instead of a detected one. If the cluster is behind a proxy or gateway, DNS may return the address of that proxy, so set the inbound IP addresses yourself. When detection is off, CluedIn makes none of these calls.

In the Helm values, add the variables to the main server role:

```yaml
application:
  cluedin:
    roles:
      main:
        extraConfiguration:
          CLUEDIN_APPSETTINGS__CLUSTER_DETECTENVIRONMENT: "true"
```

### Test outbound connectivity

The **Test outbound connectivity** control lets you check, directly from CluedIn, whether the cluster can reach a specific destination host and port — without having to cross-reference the outbound IP addresses above against a customer's firewall rules yourself, or open a support ticket to confirm.

Enter a destination **host or IP address** and a **port**, then select **Test connection**. CluedIn attempts a TCP connection to the destination from the server and reports the result as a notification:

- **Success** shows the resolved IP address and the connection latency in milliseconds.
- **Failure** shows the reason, such as a timeout or a refused connection.

The destination must resolve to a publicly routable address. A destination that resolves to a loopback, private-network, link-local, or cloud metadata address (for example `169.254.169.254`) is rejected before CluedIn attempts a connection, so the test cannot be used to probe the cluster's own internal network. The test is also rate-limited per organization to prevent it being used to scan ports on other systems; if you hit the limit, wait a minute and try again.
