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

1. On the **Invite User** pane, enter the email addresses of the users you want to invite. To invite several users at once, enter or paste a list of addresses, one per line or separated by commas or semicolons. You can also paste recipients that you copied from your email client, such as `Jane Doe <jane@example.com>`. Repeated addresses are invited only once.

    ![The Invite User pane with four email addresses entered, the message "4 users will be invited", and the Invite 4 users button]({{ "/assets/images/administration/user-management/bulk-invite-users-1.png" | relative_url }})

    If an entry is not a valid email address, it is listed under the field and you cannot send the invitations until you correct or remove it.

1. Optionally, in **Roles**, select the roles to give the invited users. If you don't select a role, the users get the default role.

1. In the lower-right corner, select **Invite**. The button shows how many users will be invited.

    If all invitations are sent, the pane closes and a confirmation message shows how many users were invited. If some addresses could not be invited, for example because the user already exists or was already invited, the pane stays open and shows the status of each address. The remaining addresses are still invited.

    ![The Invite User pane showing "3 of 4 invited", with three addresses marked Invited and one marked Already a user or invited]({{ "/assets/images/administration/user-management/bulk-invite-users-2.png" | relative_url }})

    Each invited user will receive an email with a link to activate their account. After the user follows the link and creates a password, you will see the user on the **All users** page.

    ![The All users page showing the invited user john.smith@foobar.com with the OrganizationUser role and an Active status toggle]({{ "/assets/images/administration/user-management/invite-user-email-2.png" | relative_url }})

    By default, the user's role is OrganizationUser. It means that the user can view all sections and modules in a read-only mode. To give the user access to more features within the platform, [add another role to the user](/administer/users-and-roles/assign-roles).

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

## User management reference

Whenever a new user is added to CluedIn or changes are made to the user details page, they are recorded and can be found on the **Audit Log** tab. These actions include the following:

- Create a user
- Add a user to a role
- Remove a user from a role
- Activate a user
- Deactivate a user
- Delete user invite
- Complete registration