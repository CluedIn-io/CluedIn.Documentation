---
layout: cluedin
title: Home page layout
parent: UI configuration
grand_parent: Administer
nav_order: 70
permalink: /administer/ui-configuration/home-page-layout
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Edit your home page to choose which widgets it shows and in what order. You can add widgets for your role and any report saved in the **Reports** section, and lock a widget so that it keeps its place. The layout is yours alone: it is saved to your account, and editing it doesn't change anyone else's home page.

![The home page with the My steward tasks and Stream status widgets above two reports]({{ "/assets/images/administration/home-page-layout/home-page.png" | relative_url }})

## Edit your home page

1. Open the three-dot menu in the top right corner, and then select **Edit home page**. You can do this from any page; it takes you to your home page.

    ![The user menu, with Edit home page below Settings]({{ "/assets/images/administration/home-page-layout/user-menu.png" | relative_url }})

    Each widget gets a bar with its name, a lock and a remove button. While you edit, long widgets are shortened and their content can't be used.

    ![The home page in edit mode, with the Add widget and Done buttons at the top and the Stream status widget locked]({{ "/assets/images/administration/home-page-layout/edit-mode.png" | relative_url }})

1. Change the page:

    - To move a widget, drag it by its bar and drop it on the widget whose place it should take. With the keyboard, focus the handle at the start of the bar and use the arrow keys.
    - To keep a widget in place, select its lock. To move it again, select the lock again.
    - To remove a widget, select **X**.
    - To add a widget, select **Add widget**, and then select the widget or report. It is added at the end of the page.

1. Select **Done**.

Every change is saved as you make it. **Done** only closes edit mode, so there is nothing to discard or confirm. If you edit the page in two browser tabs at the same time, the last change saved wins.

## Add a widget or a report

The **Add widget** panel lists the built-in widgets first, and then every report saved in the **Reports** section. A widget or report that is already on the page is marked **Added**.

![The Add widget panel, listing the built-in widgets with a description of each]({{ "/assets/images/administration/home-page-layout/add-widget.png" | relative_url }})

| Widget | What it shows | On the page by default |
|---|---|---|
| **Workspace health** | Data health score, golden records, sources, and pipeline status | Yes |
| **Key figures** | Counts of sources, golden records, projects, and AI agents, with quick actions | Yes |
| **Requires attention** | Change requests, role requests, streams, and suggestions waiting for you | Yes |
| **Live data pipeline** | What is being ingested, processed, and streamed right now | Yes |
| **Golden record overview** | Golden records by business domain, and the most used tags | Yes |
| **Statistics** | Business domains, vocabularies, users, and billable records | Yes |
| **Recent activity** | The latest changes made in CluedIn | Yes |
| **Useful links** | Guides and help for getting started | Yes |
| **My steward tasks** | For data stewards: your open Steward Inbox tasks, the most urgent first | No |
| **Data profile rules** | For data quality owners: active data profile rules, failing ones first | No |
| **Stream status** | For data engineers: [streams]({{ "/publish/streams" | relative_url }}) and whether they are running, stopped and paused ones first | No |

**Live data pipeline**, **Data profile rules**, and **Stream status** are listed only if you have permission to view data sources, rules, or streams. The reports are listed only if you have access to the **Reports** section. A home page can have up to 50 widgets.

## How locking works

- A locked widget can't be dragged, and no other widget can be dropped on it.
- A locked widget keeps its position in the order while you move other widgets around it.
- When you remove a widget, the unlocked widgets after it fill the gap. A locked widget moves up only if there is no unlocked widget left to fill it.
- Locking covers the position only. You can still remove a locked widget.
- The lock stays until you unlock the widget, including after you refresh the page or sign in again.

## Verify the result

After a change, the bar at the top of the page shows **All changes saved**. Refresh the page: the widgets, their order, and their locks are the same.

## If something goes wrong

| Message | What to do |
|---|---|
| **Your changes could not be saved** | Select **Try again**. If you refresh or close the browser tab before the changes are saved, they are lost. |
| **Your saved home page could not be loaded** | Select **Try again**. You can't edit the page until your layout is loaded. |
| **You don't have access to this widget** | The widget is on your page, but you don't have permission to see its content. It is shown only while you edit. Remove it, or ask an administrator for access. |
| **There are no saved reports yet** | Build and save a report in the **Reports** section, and then open the panel again. |
