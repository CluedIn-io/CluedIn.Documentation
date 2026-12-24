---
layout: cluedin
title: Use AI suggestions in the Fabric workload
parent: Microsoft Fabric
grand_parent: Solutions & integrations
nav_order: 50
permalink: /solutions/fabric/use-ai-suggestions-in-the-fabric-workload
content_type: how-to
tags: ["fabric", "ai", "rules", "hierarchies"]
last_modified: 2026-12-24
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

In the Master Data Management workload in Microsoft Fabric, **Check with AI** asks an AI model for suggestions about what you are looking at:

- On a golden record, it suggests processing rules for the record's whole business domain.
- On a hierarchy, it suggests where to place records of the hierarchy's business domain that aren't in it yet.

Nothing changes until you apply a suggestion. Use this to find rules and placements you would otherwise look for by hand. To create a rule or place a record yourself, see [Manage rules](/govern/rules/manage-rules) and [Manage hierarchies](/model/hierarchies/manage-hierarchies).

## Prerequisites

- The **Recommendations** feature flag is turned on for your organization in **Administration** > **Feature Flags** ([Feature flags](/administer/feature-flags)). It is an Alpha feature and is off by default. While it is off, the workload shows none of the buttons on this page.
- An AI model is set up. The check uses the AI endpoint chosen in the Copilot settings. See [Configure AI settings](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-ai-settings).
- Your instance uses the SQL search store. With the Elasticsearch search store, the check fails with "Check with AI needs the SQL search store."
- Your access to the claim of the area that a suggestion changes ([Claims](/administer/users-and-roles/claims)): **Rule Builder** for rule suggestions, **Hierarchies** for placements.

    | Access level | What you can do |
    |--|--|
    | Informed | See the suggestions and run **Check with AI**. |
    | Consultant or higher | Also apply and dismiss suggestions. With Informed access, the buttons are turned off. |

## Get rule suggestions for a business domain

1. Open a golden record in the workload.
1. In the record's header, select **AI suggestions (N)**, where N is the number of suggestions waiting. The **AI suggestions** panel opens over the page.
1. Select **Check with AI**. The button reads **Looking for suggestions...** while the model works in the background, and the panel updates when the check ends.

    ![The golden record page with the AI suggestions panel open, showing two rule suggestions: Trim spaces around email addresses with Create rule, and Write country codes in capitals with Update rule]({{ "/assets/images/microsoft-integration/fabric/ai-suggestions/golden-record-suggestions.png" | relative_url }})

1. For each suggestion, read its title and reason, then do one of the following:
    - Select **Create rule** to create the suggested processing rule. The rule is created turned off.
    - Select **Update rule** to add the suggested actions to an existing rule of the business domain.
    - Select **Dismiss** to hide the suggestion. It is not suggested again for this business domain.
1. After **Create rule** or **Update rule**, the **Turn on the rule?** dialog opens. Select **Turn on and reprocess** to turn the rule on and reprocess the records it covers now, or **Not now** to leave it as it is.

    ![The Turn on the rule? dialog, with Not now and Turn on and reprocess, over the golden record page]({{ "/assets/images/microsoft-integration/fabric/ai-suggestions/golden-record-turn-on.png" | relative_url }})

The suggestions belong to the business domain, not to one record: every golden record of the domain shows the same ones. Each check looks at one record's values, so checking another record can add suggestions. The ones already waiting stay until you apply or dismiss them.

## Get placement suggestions for a hierarchy

1. Open a hierarchy in the workload.
1. In the graph's toolbar, select **Check with AI**. The **AI suggestions** panel opens, and the check runs in the background.

    ![A hierarchy with the AI suggestions panel open, showing two placement suggestions, each with Dismiss and Accept]({{ "/assets/images/microsoft-integration/fabric/ai-suggestions/hierarchy-suggestions.png" | relative_url }})

1. For each suggestion, do one of the following:
    - Select **Accept** to place the record under the suggested parent.
    - Select **Dismiss** to hide the suggestion. It is not suggested again for this hierarchy.
1. To open the panel again later, select **Suggestions (N)** in the toolbar.
1. Publish the hierarchy as usual to keep the placements you accepted.

## What the AI looks at

- **Rule suggestions**: the golden record's values, how the values of each key are shaped across up to 500 records of the business domain, and the domain's existing rules. It suggests only actions that trim spaces, change case, change date formats or use a regular expression. A rule that an existing rule already covers is not suggested. Because people who can't see that golden record can see the suggestions, a suggestion that quotes one of its values in full is not kept, unless many records share the value.
- **Placement suggestions**: up to 40 records of the hierarchy's business domain that aren't in it, with their names, addresses and relations, and the hierarchy's top levels.
- Keys restricted by an access policy that can apply to the business domain are not sent to the model. An existing rule that uses such a key is left out too.
- You only see placement suggestions for records that your access lets you see.
- If nothing it would look at has changed since the last check, **Check with AI** doesn't ask the model again, and the suggestions stay as they are.

## Verify the result

- **Check with AI** has finished when the button reads **Check with AI** again. The panel then lists the new suggestions, or says **Nothing to suggest**.
- After **Create rule**, the rule appears in **Rule builder**, turned off unless you selected **Turn on and reprocess**.
- After **Accept**, the record's tile appears under its new parent, the hierarchy shows **Unpublished changes**, and the record leaves the **Records** panel.

    ![The hierarchy after Accept: the record's tile placed and selected, Suggestions (0) in the toolbar, and Unpublished changes in the header]({{ "/assets/images/microsoft-integration/fabric/ai-suggestions/hierarchy-placed.png" | relative_url }})

## What this changes

- **Check with AI** only stores suggestions. On a golden record, a new check adds to the suggestions already waiting. On a hierarchy, it removes an earlier suggestion that it doesn't repeat, but only when the check looked at that record again, the record has been placed since, or the suggested parent is no longer in the hierarchy.
- **Create rule** creates a processing rule, turned off, so it changes no golden records until it is turned on. **Update rule** changes an existing rule, which applies to records from its next processing onwards. Undo either in **Rule builder**.
- **Accept** places the record in the hierarchy's draft, like adding it by hand: until you publish, **Undo** takes it out and brings the suggestion back to the list, and **Redo** places it again.
- **Dismiss** is permanent for that suggestion. A check never suggests it again.

## If something goes wrong

| Message | What it means | What to do |
|--|--|--|
| No AI model is set up. Add one before checking with AI. | No AI endpoint is chosen in the Copilot settings. | Choose one, then check again. See [Configure AI settings](/govern/ai-agents/prerequisites-to-using-ai-agents#configure-ai-settings). |
| The AI model chosen in the Copilot settings can't be found. Choose another one. | The chosen AI endpoint was deleted. | Choose another one in the Copilot settings. |
| Check with AI needs the SQL search store. | The instance uses the Elasticsearch search store. | Check with AI isn't available on this instance. |
| This record has no values that AI may look at. | The golden record's keys are all empty or restricted by an access policy. | Check another golden record of the business domain. |
| The record's business domain changed. Check it again. | The record moved to another business domain while the check was waiting. | Select **Check with AI** again. |
| The AI model couldn't suggest anything this time. Try again. | The model's answer failed or couldn't be read. | Select **Check with AI** again. |
| The check stopped before it finished. Try again. | A check ran for more than 10 minutes without finishing, for example because the server restarted. | Select **Check with AI** again. |
| This suggestion no longer fits what it would change. | The rule or the data changed after the suggestion was made, so it was removed. | Select **Check with AI** for fresh suggestions. |
| The rule changed after this was suggested. Check with AI again. | Someone edited the rule that the suggestion would update, so the suggestion was removed. | Select **Check with AI** for fresh suggestions. |
| A rule that does this already exists. | Someone created a rule with the same effect after the suggestion was made, so the suggestion was removed. | No action needed. |
| Someone else decided this recommendation first. | Another user applied or dismissed it at the same time. | No action needed. |
