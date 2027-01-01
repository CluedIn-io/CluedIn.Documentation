---
layout: cluedin
title: Network
parent: Administer
nav_order: 90
permalink: /administer/network
content_type: reference
tags: ["administration", "network", "connectivity", "ip addresses"]
last_modified: 2027-01-01
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

**Network** (available from the administration menu) shows read-only information about your CluedIn cluster's network, and lets you test whether the cluster can reach a specific destination.

## Cluster details

The **Cluster details** section shows your CluedIn cluster's region, network range (CIDR), and inbound and outbound IP address(es). Outbound IP addresses are useful when a customer's export target needs to allowlist CluedIn's traffic — see, for example, the [Snowflake connector](/publish/export-targets/snowflake-connector) documentation. Inbound IP addresses are useful when an external system sends data into CluedIn, for example through a webhook callback or an API integration, and its firewall must allow that traffic.

![The Network page, showing Cluster details with every value Not configured, and the Test outbound connectivity control]({{ "/assets/images/administration/network/network-page.png" | relative_url }})

From CluedIn 5.1, a detail that nobody has set shows **Not configured**. The region, network range, and inbound IP addresses show **Not available** instead when detection is on but found no value. To set the details, or have CluedIn detect them, see [Cluster network details](/operate/configuration/cluster-network-details).

### Test outbound connectivity

The **Test outbound connectivity** control lets you check, directly from CluedIn, whether the cluster can reach a specific destination host and port — without having to cross-reference the outbound IP addresses above against a customer's firewall rules yourself, or open a support ticket to confirm.

Enter a destination **host or IP address** and a **port**, then select **Test connection**. CluedIn attempts a TCP connection to the destination from the server and reports the result as a notification:

- **Success** shows the resolved IP address and the connection latency in milliseconds.
- **Failure** shows the reason, such as a timeout or a refused connection.

The destination must resolve to a publicly routable address. A destination that resolves to a loopback, private-network, link-local, or cloud metadata address (for example `169.254.169.254`) is rejected before CluedIn attempts a connection, so the test cannot be used to probe the cluster's own internal network. This is also the case when Scheduled Ingest and Scheduled Writeback are allowed to connect to your private network. To check such a system, test its connection instead. See [Private network sources and targets](/operate/configuration/private-network-sources-and-targets). The test is also rate-limited per organization to prevent it being used to scan ports on other systems; if you hit the limit, wait a minute and try again.
