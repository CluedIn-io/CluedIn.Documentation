---
layout: cluedin
title: Feature access
parent: Users and roles
grand_parent: Administer
nav_order: 90
permalink: /administer/users-and-roles/feature-access
content_type: how-to
redirect_from: ["/administration/user-access/feature-access"]
source_path: docs/030-administration/user-access/020-feature-access.md
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn about the main settings that define access to CluedIn features: roles and ownership.

<div class="videoFrame">
<iframe src="https://player.vimeo.com/video/1009084345?h=9c95eebafe&amp;badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write" title="Roles and ownership"></iframe>
</div>

{:.important}
Feature access does not affect access to data in CluedIn. For example, if you have access to the glossary, you still won't be able to view golden records from a glossary term without specific data access. For more information, see [Data access](/administer/users-and-roles/data-access).

Feature access means permissions that allow you to interact with CluedIn modules: Integrations, Governance, Preparation, Engine Room, Management, Consume, and Administration. Every module contains features that enable you to perform specific tasks. For example, in the Preparation module, you can create clean projects and add enrichers for enhancing golden records. Access to those features is managed by CluedIn roles and ownership permissions.

## Roles

The main parameter that determines whether the user can access CluedIn features is roles. For more information about roles, see a dedicated [article](/administer/users-and-roles/roles).

{:.important}
If you use Microsoft Entra ID and you enable automatic role synchronization, then you don’t need to manage access to features via roles in CluedIn. You can do that using Microsoft Entra ID application roles.

If you notice that you don't have access to a specific feature, you can submit a role request to an Administrator. For a detailed instruction on how to get access to features, see [Request access](/get-started/getting-access#request-access). As an Administrator, you can process such role requests and choose a suitable claim access level and a role for a user. For more information about roles requests, see [Process role requests](/administer/users-and-roles/process-role-requests). The user can have multiple roles with different claim access levels. In this case, the higher claim access level will be applied to the user.

The claim access levels within roles define the possible actions a user can perform on an element within the feature. To illustrate this statement, let's take a look at the example of rules. The access to rules is governed by the Rule Builder claim. Depending on the access level for the Rule Builder claim, you can do different actions with the rules:

- If your access level for the Rule Builder claim is None, you don't have access to the rules at all.

- If your access level for the Rule Builder claim is Informed, you can view all rules.

- If your access level for the Rule Builder claim is Consulted, you can create and manage your own rules. Also, you can make changes to the rules created by other users and submit such changes for approval to the owners of the rule.

- If your access level for the Rule Builder claim is Accountable, you can create and manage your own rules as well as manage all rules created by other users. In other words, this claim access level gives you administrator control over all rules.

## Ownership

Ownership defines the right to approve or reject change requests submitted by non-owner users as well as make direct changes.

Almost every element in CluedIn has the **Owners** tab with a list of users and/or roles who are considered owners. Such elements include clean projects, enrichers, access control policies, vocabularies, deduplication projects, rules, glossary terms, hierarchies, streams, and export targets.

Initially, the user who created the element—for example, a rule—is its owner. However, if you trust other users to process change requests related to the element and to make direct changes to the element, you can add those users to the list of owners. You can also add roles to the list of owners; this way, all users who have that role will get the ownership permissions.

**To add owners**

1. Open the element to which you want to add owners, and then go to the **Owners** tab.

1. Select **Add** > **Add Users** or **Add Roles**.

1. Select the checkboxes next to the users or roles who will be granted ownership.

1. In the lower-right corner, select **Add**.

    ![Animation: on the Owners tab of a rule, selecting Add, choosing users or roles, selecting their checkboxes, and selecting Add]({{ "/assets/images/administration/user-access/add-owner-role.gif" | relative_url }})

When the users or roles appear on the **Owners** tab of the element, they are granted permission to approve or reject change requests submitted by other users. Also, if their access level for the relevant claim is at least Consulted, they can make changes directly without submitting them for approval.

### Who can decide a change request

In CluedIn 5.1 and later, a change request goes to the owners of the element and to the users who have Accountable access to the feature. If there are none, it goes to the users who have Accountable access to Tenant Management. You can't approve your own request.

- **Nobody else can approve the change.** CluedIn refuses the change right away and tells you which access is missing, for example, *Give someone Accountable access to Rule Builder*. No request is created. Ask an administrator to give another user that access, and then make the change again. See [Assign or remove roles](/administer/users-and-roles/assign-roles). An owner can also approve the change, if their own access to the feature is at least Consulted.

- **All approvers have left.** If every approver of an open request has been deactivated or removed from the organization, a user with the Admin or OrganizationAdmin role can approve or reject it, unless they made the request. The history of the request shows that an administrator decided it, because no owner was left.

- **The request changed while you were reviewing it.** CluedIn refuses your decision. Reload the page to see what the request proposes now, and then decide again.

### Withdraw a change request

In CluedIn 5.1 and later, you can withdraw your own change request at any time before it is approved or rejected. Withdrawing closes the request without changing anything, and nobody can approve it afterwards. It is recorded in the audit log of the element. If the **Approval Deadlines, Delegation and Force Change** feature is turned on, a user with the Admin or OrganizationAdmin role can also withdraw the requests of other users.

**To withdraw a change request**

1. On the navigation pane, go to **Home** > **My Tasks**, and then select **Your change requests**.

1. On the **Pending** tab, find the request.

1. Select **Withdraw**. If needed, leave a comment for the approvers.

1. Select **Withdraw** to confirm.

    ![Withdraw this request dialog with an optional comment, opened from the Pending tab of the change requests]({{ "/assets/images/administration/user-access/withdraw-change-request.png" | relative_url }})

The request moves to the **History** tab with the **Withdrawn** status. To see who withdrew it and their comment, select **View changes**.

## Combinations of claim access levels and ownership

Since both claim access levels and ownership permissions regulate the activities that can be performed with an element within a CluedIn feature, it is important to understand how they work together. This section does not include the following combinations:

- None claim access level and ownership – the claim access level is not sufficient to open an element, so the ownership permission doesn't have any practical application in this combination.

- Accountable claim access level and ownership – the claim access level gives full control over all elements within a feature, so the ownership permission doesn't have any practical application in this combination.

**Consulted claim access level with ownership**

The Consulted claim access level gives you access to modify elements with a feature. With the ownership permission, you can modify the configuration of an element right away as well as receive and process change requests submitted by other, non-owner users.

![Diagram: an owner with Consulted access modifies configuration and changes apply right away; a non-owner with Consulted access submits changes for approval, and the owner approves or rejects them]({{ "/assets/images/administration/user-access/consulted-owner.gif" | relative_url }})

**Informed claim access level with ownership**

The Informed claim access level gives you access to view all elements within a feature. However, even if you have the ownership permission, you cannot approve or reject change requests submitted by other, non-owner users.