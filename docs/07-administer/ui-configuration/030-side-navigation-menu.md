---
layout: cluedin
title: Side navigation menu
parent: UI configuration
grand_parent: Administer
nav_order: 30
permalink: /administer/ui-configuration/side-navigation-menu
content_type: how-to
redirect_from: ["/administration/side-navigation-menu"]
source_path: docs/030-administration/user-interface/020-side-navigation-menu.md
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

On this page you can learn about the supported side menu layouts, as well as how to switch between them.

# Supported side menu layouts

CluedIn features a side navigation menu on the left that helps you navigate between the main modules of the platform.

![The CluedIn home page with the side navigation menu on the left highlighted]({{ "/assets/images/administration/side-navigation-menu/side_nav_menu.png" | relative_url }})

Initially, the menu consisted of all platform modules categorized into expandable groups. With this approach, there was no prioritization of modules based on how frequently they are used. Eventually, a new menu was introduced, taking prioritization into account.

By default, the new side layout menu is enabled, but you can switch to the old menu whenever needed.

{: .important }
The side menu layout applies at the organization level, and not for individual users.

## New side menu layout

The new side menu layout consists of the following elements.

![The new side menu with numbered callouts: 1 the Create button, 2 the menu search bar, 3 Home, 4 frequently used modules, 5 collapsible groups of other modules]({{ "/assets/images/administration/side-navigation-menu/new_side_nav_menu_explained.png" | relative_url }})

1. Action center – the **Create** button redirects to a page with most commonly used actions (related to ingestion, preparation, and other).

1. Search bar (applies to the side menu only).

1. Home page.

    Right below **Home** is the [Feed]({{ "/get-started/feed" | relative_url }}), a timeline of what happened since your last visit.

1. Frequently used modules – contain direct links to most frequently used modules of ClueIn.

    Hovering over a frequently used module displays brief information about the module, as well as statistics about the number of items in that module (total number of items, as well as the items with the largest count).

    ![Hovering over Business domains in the new side menu shows a pop-up with a module description and record counts per business domain]({{ "/assets/images/administration/side-navigation-menu/new_menu_popup_sp.png" | relative_url }})

1. Other modules – contain links to all modules of CluedIn, categorized into collapsible groups, such as **Consume**, **Management**, and so on.

## Old side menu layout

The old side menu layout consists of the following elements.

![The old side menu with numbered callouts: 1 the Create button, 2 Home, 3 module groups such as Ingestion, Preparation, Management and Governance]({{ "/assets/images/administration/side-navigation-menu/old_side_nav_menu_explained.png" | relative_url }})

1. Action center – the **Create** button redirects to a page with most commonly used actions (related to ingestion, preparation, and other).

1. Home page.

3. Links to all modules of CluedIn, categorized into groups, such as **Ingestion**, **Preparation**, and so on.

# Set a side menu layout

By default, the old side layout menu is enabled, but you can switch to the new menu whenever needed.

**Pre-requisites**

- You must have access to manage the [feature flags](/administer/feature-flags). This access requires [administrator permissions](/administer/users-and-roles/claims#admin).

**To set a side menu layout**

1. On the navigation menu, go to **Administration** > **Feature flags**.

1. Locate the feature called **New Main Menu**.

1. Do one of the following:

    - To enable the new side menu layout, turn the toggle on.

        ![The New Main Menu feature flag card with its toggle set to Enabled]({{ "/assets/images/administration/side-navigation-menu/enable_new_menu.png" | relative_url }})

    - To enable the old side menu layout, turn the toggle off.

        ![The New Main Menu feature flag card with its toggle set to Disabled]({{ "/assets/images/administration/side-navigation-menu/enable_old_menu.png" | relative_url }})

1. Confirm your changes.

    The selected side menu layout is now applied to CluedIn at the organization level.