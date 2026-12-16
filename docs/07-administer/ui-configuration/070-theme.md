---
layout: cluedin
title: Theme
parent: UI configuration
grand_parent: Administer
nav_order: 70
permalink: /administer/ui-configuration/theme
content_type: how-to
tags: ["ui", "theme", "dark mode"]
last_modified: 2026-11-29
---

Change the color scheme CluedIn uses for everyone in your organization, including the **CluedIn Dark** theme, or switch between two themes automatically at set times of day. Use **CluedIn Dark** when your users work in low-light environments or prefer a dark interface.

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

## Prerequisites

- Permission to manage organization settings (the **Administration** > **Settings** pages). See [Claims](/administer/users-and-roles/claims).

## Available color schemes

| Color scheme | Description |
|--|--|
| **CluedIn** | Light theme with the CluedIn teal accent. |
| **CluedIn Radiant** | Light theme with a violet-to-blue gradient accent and header. |
| **CluedIn Dark** | Dark theme based on the CluedIn brand colors: navy surfaces, a mint accent, and sky blue, lavender, yellow and red for information, AI, warning and error states. |
| **Azure**, **Midnight**, **Forest**, **Sunset**, **Grape** | Light themes with alternative accent colors. |
| **Custom** | Light theme generated from a primary color that you choose. |

## Change the color scheme

1. In the navigation pane, go to **Administration** > **Settings**, and then select **Theme**.

1. In **Color Scheme**, select the theme that you want to use, for example, **CluedIn Dark**. The theme is previewed straight away, without reloading the page. The preview is only visible to you until you save.

    ![The Theme page of Organization settings with CluedIn Dark selected as the color scheme]({{ "/assets/images/administration/theme/theme-settings-cluedin-dark.png" | relative_url }})

1. (Optional) To override the sidebar colors, enter an **Accent Color** or a **Sidebar Background Color**. In CluedIn Dark, a custom accent color is automatically lightened if needed, so that it stays readable on the dark background.

1. Select **Save**.

To go back to a light theme, select another color scheme, such as **CluedIn**, and then select **Save**.

## Switch themes automatically

You can make CluedIn switch between two themes at set times of day. For example, you can use **CluedIn** during the day and **CluedIn Dark** at night.

1. On the **Theme** page, go to the **Scheduled theme** section.

1. Turn on **Enable scheduled theme**.

1. In **Day theme** and **Night theme**, select the color schemes to use. **Custom** is not available for scheduling.

1. In **Day starts at** and **Night starts at**, enter the times to switch themes. The times use each user's local time.

1. Save your changes.

## Verify the result

After you save, CluedIn shows a confirmation message, and the theme is applied when users next load CluedIn. Reload the page to see the saved theme. For example, in CluedIn Dark the home page looks like this:

![The CluedIn home page in the CluedIn Dark theme, with a navy sidebar and header and mint buttons]({{ "/assets/images/administration/theme/home-cluedin-dark.png" | relative_url }})

## What this changes

The theme only changes how CluedIn looks. It applies to every user in your organization and doesn't change any data. You can switch back to another theme at any time.
