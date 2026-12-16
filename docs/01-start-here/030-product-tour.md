---
layout: cluedin
title: Take the in-app product tour
parent: Get started
nav_order: 30
permalink: /get-started/product-tour
content_type: how-to
redirect_from: ["/getting-started/product-tour"]
tags: ["getting-started"]
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

Besides the written guides in this section, CluedIn also includes a short, interactive product tour that you can take directly in the application. It gives you a quick overview of the major areas of CluedIn before you dive into the step-by-step guides.

## What the tour covers

The tour is a 13-step guided walkthrough covering:

- Welcome and prerequisites
- Core concepts
- First-time setup (connecting data sources and ingesting data)
- Data modeling and business domains
- Rules and processing
- Deduplication projects
- Streams and exports
- Tag monitoring
- Workflows
- Clean projects
- Hierarchy builder
- AI agents and agent jobs
- Where to find documentation and support

Each step gives a short explanation, and most steps include a **Take me there** button that navigates you directly to that area of CluedIn.

![Welcome step of the product tour]({{ "/assets/images/getting-started/product-tour/tour-welcome-step.png" | relative_url }})

## Why these areas matter

Some steps also explain why that area is worth your time, not just what it does. You'll find the same answers below.

![A step with its "why" note]({{ "/assets/images/getting-started/product-tour/tour-why-note.png" | relative_url }})

### Core concepts

**Why does this flow matter?** Because CluedIn builds entities from clues instead of editing your source data, you never lose the original and every value can be traced back to where it came from. That is what lets you change your mind later – rules, merges, and models can be reprocessed rather than rebuilt from scratch.

### First-time setup

**Why start with your data?** Connecting real data first shows you what you actually have – its gaps, its quirks, its duplicates – in minutes instead of weeks of workshops. Every decision after that is easier when it is based on your data rather than assumptions about it.

### Data modeling & business domains

**Why skip upfront modeling?** Upfront modeling puts you in the mindset of drawing a box around your data, and in practice that box is never maintainable. Start with the data you have and shape the model as you learn from it.

### Mapping

**Why does mapping matter?** Mapping is where data from different sources starts speaking the same language. Once two sources map to the same vocabulary keys, CluedIn can compare, match, and merge them, and nothing downstream needs to know which system a value came from. Map what you need today – you can always map more later.

### Rules & processing

**Why use rules?** Every fix you make by hand, you will have to make again the next time the data arrives. A rule makes the fix once and applies it to every record, now and in the future – so what your team knows about the data lives in CluedIn, not in someone's head.

### Deduplication projects

**Why deduplicate?** Duplicates are what stop you trusting simple questions like "how many customers do we have?". Merging them gives you one golden record per real-world thing, while CluedIn keeps the source records behind it so you can always see where each value came from. Start with matching rules you would be happy to automate – see Clean projects.

### Streams & exports

**Why streams?** Clean data only creates value when it reaches the systems and people that use it. Streams keep those systems up to date automatically as your data changes, so there are no one-off exports going stale and no point-to-point integrations to maintain.

### Tag monitoring

**Why tag monitoring?** Some data quality problems cannot be fixed automatically. Monitoring them means you are alerted when one needs a person's attention, instead of finding out later from the systems that use your data.

### Workflows

**Why workflows?** Some changes should not happen without a person agreeing to them. Workflows put that human check exactly where it is needed, so you can automate confidently everywhere else.

### Clean projects

**Why clean the data?** Clean data is the obvious benefit, but there is another reason. Matching and merging works the opposite way to what you might expect: instead of building matching rules to fit your data, build rules for what you would be willing to automate, then clean your data to fit those rules.

### Hierarchy builder

**Why build hierarchies?** Many business questions are about groups, not single records – total spend across a parent company and all its subsidiaries, or sales across a whole product family. Hierarchies make those questions answerable straight from your unified data.

### AI agents & agent jobs

**When should you use AI agents?** Want the truth? Because AI agents can use the same tools you use in CluedIn, there is really no task where an AI agent does not make sense.

### Connect an AI client via MCP

**Why MCP?** Put simply, setting up your use case in CluedIn through an AI client is easier, quicker, and cheaper – and it produces a better solution in the end.

## Starting the tour

The tour opens automatically the first time you sign in to a new organization. You can dismiss it at any time with **Skip tour** or the close button — it never blocks you from using the rest of CluedIn.

**To open the tour again at any time**

1. In the top navigation bar, select the **Help** (**?**) icon.
1. Select **Product Tour**.

    ![Product Tour entry in the Help menu]({{ "/assets/images/getting-started/product-tour/help-menu-product-tour.png" | relative_url }})

1. Depending on your progress, select **Start tour**, **Resume tour**, or **Restart tour**.

    ![Resume and restart options]({{ "/assets/images/getting-started/product-tour/resume-restart.png" | relative_url }})

## Return to the tour after Take me there

When you select **Take me there**, the tour closes and remembers the step you left from, so you can try the task in that area of CluedIn and then carry on where you stopped.

While you are away from the tour, a **Product tour paused** card appears in the lower-left corner of the page.

![Product tour paused card]({{ "/assets/images/getting-started/product-tour/tour-paused-prompt.png" | relative_url }})

- **Finish the task.** For steps where you create something, such as a rule, a deduplication project, a stream, a workflow, a clean project, a hierarchy, or an AI agent, the tour reopens on its own at the same step as soon as you create it. It confirms that you completed the step, so you can select **Next** when you are ready.

    ![Tour reopened after completing the step]({{ "/assets/images/getting-started/product-tour/tour-resumed-after-task.png" | relative_url }})

- **Come back yourself.** Select **Resume tour** on the card at any time to reopen the tour at the step you left. This is how you return from steps that only show you around an area without creating anything.
- **Not now.** Select **Dismiss** to hide the card. The tour then stays closed until you reopen it from the Help menu.

The tour reopens on its own only once for each **Take me there**, so it won't keep interrupting you if you create more items in the same area. If you don't return within a day, the card is no longer shown.

## Skip, resume, and restart

- **Skip** closes the tour without losing your place — your progress is saved so you can pick up later.
- **Resume** reopens the tour at the exact step you last viewed.
- **Restart** clears your progress and reopens the tour from the first step, even if you already completed it.

Once you finish the last step, the tour won't reappear automatically — you can always relaunch it from the Help menu as described above.
