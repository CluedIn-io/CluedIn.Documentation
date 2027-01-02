---
layout: cluedin
title: Assign or remove roles
parent: Users and roles
grand_parent: Administer
nav_order: 30
permalink: /administer/users-and-roles/assign-roles
content_type: how-to
redirect_from: ["/administration/roles/assign-roles"]
source_path: docs/030-administration/030-assign-roles.md
tags: ["administration", "roles"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn how to assign and remove roles for users to manage their access to features within CluedIn.

## Assign roles

After you [add a user to CluedIn](/administer/users-and-roles/user-management), you can give the user access to more features within the platform by adding other roles to the user.

You can assign roles to the users in two places within the platform:

- [Administration > User Management > Users](#assign-roles-in-users) – this option is useful when you want to assign multiple roles to one user.

- [Administration > Roles](#assign-roles-in-roles) – this option is useful when you want to assign one role to multiple users.

The following diagram shows the flow of assigning roles to users.

![Flow diagram: a user with the required access level assigns a role to a user; the user receives an email with the role change notification, signs out and signs in to CluedIn, then explores and uses the features granted by the new role]({{ "/assets/images/administration/roles/add-role-diagram.gif" | relative_url }})

### Assign roles in Users

You can review the roles that are already assigned to the user and assign other roles in the **Users** section.

**To assign roles to a user in the Users section**

1. On the navigation pane, go to **Administration** > **User Management**. Then, select **Users**.

1. On the **All users** page, select the user to whom you want to assign the role. Then, go to the **Roles** tab.

1. Select **Add role to user**.

1. On the **Add role to user** pane, select the roles that you want to assign to the user. In the upper-right corner, select **Add Roles**, and then confirm that you want to assign the role to the user.

    ![The Add role to user pane with the DataCompliance role selected and the Add Roles button]({{ "/assets/images/administration/roles/add-role-1.png" | relative_url }})

    A new role is assigned to the user and it is displayed on the **Roles** tab of the **User Details** page.

    ![The Roles tab of a user's details page listing the assigned OrganizationAdmin role, with the Add role to user button]({{ "/assets/images/administration/roles/add-role-2.png" | relative_url }})

    The user will receive an email about the role changes. For the changes to take effect, the user has to sign out and sign in again.

### Assign roles in Roles

You can review the users who have been already added to the role and add other users in the **Roles** section.

**To assign roles to a user in the Roles section**

1. On the navigation pane, go to **Administration** > **Roles**.

1. Select the role that you want to assign to the user. Then, go to the **Users** tab. Here, you can view the users who have been added to the role.

1. Select **Add users**.

1. On the **Select users to add** pane, find and select the users that you want to add to the role. In the upper-right corner, select **Add users**, and then confirm that you want to add the users to the role.

    ![The Select users to add pane with one user selected and the Add users button]({{ "/assets/images/administration/roles/add-role-3.png" | relative_url }})

    The users are added to the role and they are displayed on the **Users** tab of the role.

    ![The Users tab of the DataGovernance role listing the two users that were added to the role]({{ "/assets/images/administration/roles/add-role-4.png" | relative_url }})

    The users will receive an email about the role changes. For the changes to take effect, the users have to sign out and sign in again.

## Who can assign which roles

In CluedIn 5.1 and later, the following rules apply when you assign or remove a role, invite a user with a role, approve a role request, or create or edit a role.

| Your role | What you can do |
|--|--|
| Admin | You can assign, remove, create, and edit all roles. |
| OrganizationAdmin | You can assign, remove, create, and edit all roles except for Admin, also if a role has higher access levels than yours. |
| Any other role with access to users or roles | You can't assign, remove, create, or edit the Admin and OrganizationAdmin roles, whatever your access levels are. You can assign, create, and edit other roles only if their access levels are not higher than yours. Otherwise, CluedIn refuses the change and lists the claims that are too high. You can remove all other roles. |

Admin is the role of the system administrators of the whole CluedIn installation. It is not one of the [default roles](/administer/users-and-roles/roles#default-roles) of an organization, and only another Admin can assign it.

If you invite a user without selecting a role, the user gets the OrganizationUser role, whatever your own access levels are.

### Keep at least one administrator

Each organization needs at least one user with access to each of the main administration claims, such as **Users** and **Roles**. CluedIn refuses to remove a role from a user, or to lower the access levels of a role, if nobody else has that access. This applies to everyone, including users with the Admin role. In CluedIn 5.1 and later, users who haven't accepted their invitation yet and deactivated users don't count. CluedIn doesn't check this when you deactivate a user, so make sure that another administrator is active first.

### Roles from single sign-on

If **Automatic Role Synchronization** is turned on, the roles come from your identity provider, and the access levels of a CluedIn user don't limit them. Control who can assign the application roles in Microsoft Entra ID. CluedIn still keeps the last administrator, so a role that you removed in Microsoft Entra ID can stay assigned in CluedIn.

## Remove roles

The following diagram shows the flow of removing roles from users.

![Flow diagram: a user with the required access level removes a role from a user; the user receives an email with the role change notification, signs out and signs in to CluedIn, then can no longer access the features granted by the removed role]({{ "/assets/images/administration/roles/remove-role-diagram.gif" | relative_url }})

**To remove roles from a user**

1. On the navigation pane, go to **Administration** > **Roles**. Then, select the needed role.

    Alternatively, you can go to **Administration** > **User Management** > **Users**. Select a user, go to the **Roles** tab, and then select the role that you want to remove from the user.

1. Go to the **Users** tab.

1. Select the checkbox next to the user whom you want to remove from the role.

1. Select **Remove from role**, and then confirm your choice.

    ![The Users tab of the DataGovernance role with one user selected and the Remove from role action shown]({{ "/assets/images/administration/roles/remove-role-1.png" | relative_url }})

    The role is removed from the user. The user will receive an email about the role changes. For the changes to take the effect, the users have to sign out and sign in again.