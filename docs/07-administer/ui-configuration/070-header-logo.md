---
layout: cluedin
title: Header logo
parent: UI configuration
grand_parent: Administer
nav_order: 70
permalink: /administer/ui-configuration/header-logo
content_type: how-to
tags: ["ui", "theme", "logo", "branding"]
last_modified: 2026-12-09
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

Replace the CluedIn logo in the top-left corner of the header with your organization's own logo. You can upload an image, or enter the URL of an image hosted somewhere else. The logo applies to everyone in your organization.

## Prerequisites

- The **Admin** > **Tenant Management** claim, so that you can change your organization's settings.

## Inputs

| Field | Required | Accepts | Example |
|--|--|--|--|
| **Logo image** | Optional | An uploaded PNG, JPG, GIF or WebP image of up to 1 MB, or the full `http://` or `https://` URL of a PNG, SVG or JPG image. Leave it empty to use the CluedIn logo. | `https://example.com/logo.png` |

SVG images can only be used by URL. An uploaded SVG is rejected, because an SVG served from CluedIn's own address could run script.

## Change the header logo

1. Go to **Administration** > **Settings** > **Theme**.

1. In **Header logo**, do one of the following:

    - Select **Upload image**, and then select the image file. CluedIn stores the image and fills in **Logo image** with its address.
    - Enter the URL of your logo in **Logo image**.

1. Check the **Preview**. It shows the logo in the header with the main menu expanded and minimized.

1. Select **Save logo**.

To go back to the CluedIn logo, select **Use CluedIn logo**, and then select **Save logo**.

## Verify the result

After you save, the header shows your logo for everyone in your organization the next time their page loads. The image is scaled to fit the space of the CluedIn logo, 184 by 32 pixels, or 36 by 32 pixels with the main menu minimized, without being stretched or cropped. A wide logo works best when the menu is expanded.

## What this changes

Only the header logo, and only for your organization. Uploading an image does not change the logo by itself: the logo changes when you select **Save logo**.

## If something goes wrong

| What you see | What it means | What to do |
|--|--|--|
| **The image is too large** | The file is larger than 1 MB. | Reduce the image, and then upload it again. |
| **Could not upload the image. The file is not a supported image** | The file is not a PNG, JPG, GIF or WebP image, or it is an SVG. | Upload a PNG, JPG, GIF or WebP image, or use an SVG by URL. |
| The preview or the header shows the CluedIn logo, with a warning that the image can't be loaded | The logo URL does not lead to an image the browser can load. | Check that the URL is correct and that the image is publicly accessible. |
