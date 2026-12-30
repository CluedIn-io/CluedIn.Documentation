---
layout: cluedin
title: User management
parent: Users and roles
grand_parent: Administer
nav_order: 10
permalink: /administer/users-and-roles/user-management
content_type: how-to
redirect_from: ["/administration/user-management"]
source_path: docs/030-administration/010-user-management.md
tags: ["administration", "users"]
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

In this article, you will learn how to add and deactivate users in your CluedIn organization.

<div class="videoFrame">
<iframe src="https://player.vimeo.com/video/936290630?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture;" title="How to add a user"></iframe>
</div>

**_This article is intended for users with the OrganizationAdmin role or users with the following claim access level._**

| Section | Claim | Access level |
|--|--|--|
| Admin | Users | At least Consulted |

A user is someone who can sign in to CluedIn. The user's access to CluedIn modules and features is defined by the user's roles. For more information, see [Roles](/administer/users-and-roles/roles).

You can perform the following actions to manage users:

- [Add user](#add-user-by-email-address)
- [Deactivate user](#deactivate-user)

## Add user

Users can be added to CluedIn in one of the following ways:

- [By the user's email address](#add-user-by-email-address)
- [Via Azure Active Directory single sign-on (SSO)](#add-user-via-sso)

### Add user by email address

If you don't have Azure Active Directory SSO enabled for CluedIn, you can add users to the platform by their email addresses.

The following diagram shows the flow of adding users to CluedIn.

![Diagram: a user with the required access level adds a user by email; the new user receives an activation email, creates a password and signs up, then signs in and starts using CluedIn]({{ "/assets/images/administration/user-management/add-user-diagram.gif" | relative_url }})

**To add a user by email address**

1. On the navigation pane, go to **Administration** > **User Management**.

1. On the actions pane, select **Users**. Then, select **Invite User**.

1. On the **Invite User** pane, enter the user's email address. Then, in the lower-right corner, select **Invite**.

    The user will receive an email with a link to activate their account. After the user follows the link and creates a password, you will see the user on the **All users** page.

    ![The All users page showing the invited user john.smith@foobar.com with the OrganizationUser role and an Active status toggle]({{ "/assets/images/administration/user-management/invite-user-email-2.png" | relative_url }})

    By default, the user's role is OrganizationUser. It means that the user can view all sections and modules in a read-only mode. To give the user access to more features within the platform, [add another role to the user](/administer/users-and-roles/assign-roles).

{:.note}
In CluedIn 5.1 and later, inviting several users at once and choosing their roles in the invitation are part of the **Invite Roles, Bulk Invite and Profile Editing** feature. It is off by default, and you can enable it in **Administration** > **Feature Flags**. When it is off, you invite one user at a time, as described above.

### Add user via SSO

If you have Azure Active Directory SSO enabled for CluedIn, the users will be able to sign in using SSO. For more information, see [Configure SSO](/operate/configuration/configure-sso).

{:.important}
Because the users are part of your SSO domain, they do not need an invite. They can log in directly using their organization credentials. Use invites only for CluedIn non-SSO users.

## Deactivate user

If you want to prevent the user from signing in to CluedIn, deactivate the user.

For SSO users, you can revoke user access in Azure Active Directory. For users added to CluedIn by their email address, you can deactivate them in CluedIn.

The following diagram shows the flow of deactivating a user in CluedIn.

![Diagram: a user with the required access level deactivates a user, after which that user cannot sign in to CluedIn]({{ "/assets/images/administration/user-management/deactivate-user-diagram.gif" | relative_url }})

**To deactivate a user in CluedIn**

1. On the navigation pane, go to **Administration** > **User Management**.

1. On the actions pane, select **Users**. 

1. On the **All users** page, find the user whom you want to deactivate.

1. In the **Active** column, turn off the status toggle.

    Alternatively, you can deactivate the user from the user details page. To do that, select the user and on the **Settings** tab, turn off the status toggle.

    The status of the user is changed to **Blocked**.

    ![The All users page with the status toggle for john.smith@foobar.com turned off and the status shown as Blocked]({{ "/assets/images/administration/user-management/deactivate-user-1.png" | relative_url }})

    The user won't be able to sign in to CluedIn.

## Optional user management features

In CluedIn 5.1 and later, the following features are off by default. You can enable them in **Administration** > **Feature Flags**.

| Feature | What it adds |
|--|--|
| **User Impersonation** | An **Impersonate** column on the list of users. It lets an organization admin temporarily view CluedIn as another user. |
| **SSO Service Account Passwords** | An option on the **Settings** tab of a user to mark an SSO user as a service account and generate a local password for it. When you turn the feature off, service accounts can no longer sign in with a password. |
| **Invite Roles, Bulk Invite and Profile Editing** | Invitations for several users with chosen roles, a notification for organization admins when a new user registers, and the **Profile** and **Your roles** sections in the user settings. |

## User management reference

Whenever a new user is added to CluedIn or changes are made to the user details page, they are recorded and can be found on the **Audit Log** tab. These actions include the following:

- Create a user
- Add a user to a role
- Remove a user from a role
- Activate a user
- Deactivate a user
- Delete user invite
- Complete registration