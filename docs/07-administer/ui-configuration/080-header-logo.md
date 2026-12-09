---
layout: cluedin
title: Header logo
parent: UI configuration
grand_parent: Administer
nav_order: 80
permalink: /administer/ui-configuration/header-logo
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

You can show your organization's own logo in the top-left corner of the CluedIn header instead of the CluedIn logo. Everyone in the organization sees the logo you set.

## Set your logo

You need permission to edit the organization's settings (`admin.tenantmanagement`).

1. Go to **Administration** > **Settings** > **Theme**.
2. In the **Header logo** section, enter the full URL of your logo image in **Logo image URL**. It must start with `http://` or `https://`, and everyone who uses CluedIn must be able to open it in their browser. PNG, SVG and JPG images all work.
3. Check the **Preview**. It shows the logo in the header with the navigation menu expanded (left) and minimized (right).
4. Select **Save logo**.

The new logo appears in the header right away.

![The Header logo section of the Theme page, with a logo URL entered and the logo previewed in the expanded and minimized header]({{ "/assets/images/administration/header-logo/header-logo-settings.png" | relative_url }})

![The CluedIn header showing a custom logo in the top-left corner]({{ "/assets/images/administration/header-logo/header-with-custom-logo.png" | relative_url }})

## How your logo is sized

CluedIn scales your logo to fit the space the CluedIn logo uses, and never stretches or crops it:

- With the navigation menu expanded, the logo fits in an area up to **184 × 32 pixels**. It is aligned to the left and centered vertically.
- With the navigation menu minimized, the logo fits in an area up to **36 × 32 pixels**, centered.

Images of any shape keep their proportions. A wide logo fills the width, and a tall logo fills the height. For the best result, use a horizontal logo with a transparent background, roughly 6:1 or narrower, and at least 64 pixels tall so it stays sharp on high-resolution screens. A wide logo becomes very small when the menu is minimized.

## Go back to the CluedIn logo

On the **Theme** page, select **Use CluedIn logo**, then select **Save logo**.

## If your logo can't be loaded

When the image can't be loaded (for example, the URL is wrong, the image has been removed, or the user's network can't reach it), CluedIn shows the CluedIn logo instead, so the header never shows a broken image. The **Preview** on the **Theme** page also shows a warning when it can't load the URL you entered.

![The Header logo preview showing the CluedIn logo and a warning that the image can't be loaded from the URL]({{ "/assets/images/administration/header-logo/header-logo-load-error.png" | relative_url }})
