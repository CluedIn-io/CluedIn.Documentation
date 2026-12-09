---
layout: cluedin
title: Sign-in page
parent: UI configuration
grand_parent: Administer
nav_order: 90
permalink: /administer/ui-configuration/sign-in-page
content_type: how-to
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

You can give the CluedIn sign-in page your organization's own logo, background image and welcome message, so users recognize it as your platform before they sign in. The same branding appears on the forgot password, reset password and sign-up pages.

Anyone who opens your organization's sign-in page can see these, before signing in, so only use images and text you're happy to show publicly.

## Brand the sign-in page

You need permission to edit the organization's settings (`admin.tenantmanagement`).

1. Go to **Administration** > **Settings** > **Theme**.
2. In the **Sign-in page** section, fill in any of these. Each one you leave empty uses the CluedIn default.
    - **Logo image URL**: the full URL of your logo. If you leave it empty, the sign-in page uses your [header logo]({{ "/administer/ui-configuration/header-logo" | relative_url }}), or the CluedIn logo if you haven't set one.
    - **Background image URL**: the full URL of an image to show beside the sign-in form, instead of the CluedIn artwork.
    - **Welcome message**: a short message shown above the sign-in form, such as the name of your data platform. Up to 200 characters.
3. Select **Save sign-in page**.

Image URLs must start with `http://` or `https://`, and everyone who signs in must be able to open them in their browser. PNG, SVG and JPG images all work.

![The Sign-in page section of the Theme page, with a logo URL, a background image URL and a welcome message entered]({{ "/assets/images/administration/sign-in-page/sign-in-page-settings.png" | relative_url }})

![A branded sign-in page showing a custom logo, the welcome message above the sign-in buttons, and a custom background image]({{ "/assets/images/administration/sign-in-page/branded-sign-in-page.png" | relative_url }})

## Choosing images

- **Logo**: the sign-in page has a white background, so use a logo that shows up on white. That is why it's a separate setting from the header logo, which sits on the dark header. The logo is scaled to fit an area up to **240 × 64 pixels** without being stretched.
- **Background image**: the image is cropped to fill the space beside the form, and never stretched. How much is cropped depends on the size of the user's window. Use a large landscape image, at least 1600 pixels wide, with nothing important near its edges.

## Go back to the defaults

Clear the field you want to reset on the **Theme** page, then select **Save sign-in page**.

## If an image can't be loaded

If the logo or background image can't be loaded (for example, the URL is wrong, the image has been removed, or the user's network can't reach it), the sign-in page shows the CluedIn logo or artwork instead, so users never see a broken image. When you enter a URL that can't be loaded, the **Theme** page shows a warning before you save.
