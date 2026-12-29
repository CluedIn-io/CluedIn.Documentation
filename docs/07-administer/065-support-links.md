---
layout: cluedin
title: Give support temporary access
parent: Administer
nav_order: 65
permalink: /administer/support-links
content_type: how-to
tags: ["support", "security", "access"]
last_modified: 2026-12-29
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

A support link lets CluedIn support sign in to your environment without an account. You decide what support can do, where they connect from, and for how long. The link works once, everything done with it is recorded, and you get a report when it closes.

## Prerequisites

- You have the **OrganizationAdmin** role.
- The **Support Link** feature is turned on in **Administration** > **Feature Flags**. It is off by default. See [Feature flags](/administer/feature-flags).
- Your CluedIn environment can be reached from the internet. If it cannot, links can be neither generated nor used.
- You know the public IP addresses that support will connect from. Ask support for them.

## Generate a support link

1. Go to **Administration** > **Settings** > **Support Links**.

1. Select **Generate support link**.

1. Enter the **IP addresses** that support will connect from, separated by commas. Requests from any other address are refused.

    You can enter up to 10 addresses or ranges. Write a range in CIDR notation, such as `203.0.113.0/28`. The largest range is `/24` for IPv4 and `/64` for IPv6.

1. Select the **Role** that support gets. Choose the role with the fewest [permissions](/administer/users-and-roles/roles) that is enough for the problem at hand.

1. In **Valid for**, select how long the link, and the session started with it, can be used.

    ![The Generate support link panel with an address and a range, a role and a validity of 1 hour]({{ "/assets/images/administration/support-links/generate.png" | relative_url }})

1. Select **Generate support link**, and then **Copy link**. Send the link to support.

{:.important}
The link is shown only once. If you lose it, revoke it and generate a new one.

## What support sees

Support opens the link and selects **Start support session**. In a browser that is already signed in to your environment, the support session replaces that sign-in.

During the session, a **Support Mode** banner is at the top of every page. It shows the role and when the session ends, and has two buttons:

- **Request extension** notifies you that support needs more time. The session is not extended until you do it.
- **Self-invalidate** ends the session immediately. The link cannot be used again. Signing out does the same.

![The Support Mode banner above the home page, with the Request extension and Self-invalidate buttons]({{ "/assets/images/administration/support-links/banner.png" | relative_url }})

Whatever its role, a support session cannot create API tokens, users, invitations or other support links, see existing API tokens, change roles or give them to users, change single sign-on, or impersonate a user.

## Follow a support session

The person who generated the link gets a notification in CluedIn when:

- **A support session starts.**
- **The link is refused 3 times**, for example because someone uses it from another address. You get this notification once for each link, while the link is open.
- **Support asks for more time.** Select **Extend by 1 hour**, **Extend by 4 hours** or **Decline** in the notification. If you decline, the session ends when it would have ended, and support can ask again.

![A notification that support asks for more time, with buttons to extend the session or decline]({{ "/assets/images/administration/support-links/notification.png" | relative_url }})

## Manage support links

**Administration** > **Settings** > **Support Links** lists all links of your organization. Every organization admin can manage them.

![The Support Links page with an active session that requested an extension]({{ "/assets/images/administration/support-links/list.png" | relative_url }})

- **Extend** gives an open link more time. A link can be valid for at most 7 days from now.
- **Decline extension** tells support that they do not get the time they asked for.
- **Revoke** closes a link. A session started with it ends immediately.
- **View report** shows what happened so far.

If you turn off the feature flag, links can no longer be used, and active sessions are refused at once. Within about a minute, every open link is closed for good, so turning the feature on again does not bring a session back.

## Read the report

When a link is closed or expires, the person who generated it gets a notification in CluedIn and an email with the report, usually within 2 minutes. The report shows the role, when the session started and ended, denied attempts, and what was done.

![A support session report with a summary and a timeline of events]({{ "/assets/images/administration/support-links/report.png" | relative_url }})

The full timeline is in **View report**, where you can also export it to a CSV file. An action marked **Failed** was attempted, but was refused or did not succeed.

If someone tries to use a link or its session from the wrong address, the timeline shows an **Access denied** event with that address. At most 100 of these events are kept for each link. If it is the address of support, the link was generated for the wrong one, or their address changed. A session goes on when support connects from an allowed address again. If it is an address inside your own network, see [Settings for administrators of the installation](#settings-for-administrators-of-the-installation).

The report does not name the person who used the link. It lists which operations ran, but not the values that were entered. Work on data sources and file uploads is recorded only as the pages that were opened.

Reports are deleted 7 days after the link closed, together with the link and the addresses in the report. To keep a report for longer, export it to a CSV file before then. An administrator of the installation can [change this time](#settings-for-administrators-of-the-installation).

## Settings for administrators of the installation

CluedIn compares the addresses of a link with the address that the ingress sees. These settings are needed only when the defaults do not fit your network or your retention policy.

| Setting | Default | Description |
|---|---|---|
| `SupportAccess.InstanceIsPublic` | Detected | By default, the environment is public if its host name resolves to public IP addresses. Set `true` or `false` if the DNS inside your cluster answers differently from the internet's. |
| `SupportAccess.TrustedProxyCount` | `1` | The number of proxies in front of CluedIn, including the ingress. Set `2` if a gateway or web application firewall is in front of the ingress. |
| `SupportAccess.ReportRetentionDays` | `7` | The number of days after which a closed link and its report are deleted. Set `0` to keep them forever. |

{:.important}
If you raise `SupportAccess.TrustedProxyCount`, configure the ingress to add to the `X-Forwarded-For` header instead of replacing it (`forwardfor: update` in HAProxy Ingress). Also make sure that the ingress accepts traffic only from your gateway. Otherwise, a client can send any address it wants.

The ingress must see the real address of the client. If its Kubernetes service is of type `LoadBalancer`, set `externalTrafficPolicy` to `Local`.
