---
layout: cluedin
title: View and revert changes made by AI agent
parent: AI agents
grand_parent: Govern & improve
nav_order: 50
permalink: /govern/ai-agents/view-and-revert-changes-made-by-ai-agent
content_type: how-to
redirect_from: ["/management/ai-agents/view-and-revert-changes-made-by-ai-agent"]
source_path: docs/080-management/ai-agents/050-view-and-revert-changes-made-by-ai-agent.md
tags: ["management", "ai agents", "review ai agent results"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

All changes that an AI agent makes to golden records are recorded for further review. You can revert any of the changes whenever needed.

## View changes made by an AI agent

You can view the list of all golden records that an AI agent modified, as well as the changes made to a specific golden record.

**To view the changes made by an AI agent**

1. On the navigation pane, go to **AI agents** (or, alternatively, **Management** > **AI Agents**).

1. Select the needed agent in the list. Then, select the needed job.

1. On the job page, go to the **Affected Records** tab. You can now view the list of all golden records that the agent modified.

    ![Affected Records tab of an AI agent job page, listing the golden records the agent modified, with Refresh and Revert changes buttons]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_sp.png" | relative_url }})

1. To view the changes made to a specific record, select that record in the list.

1. On the golden record page, do one of the following:

    - Go to the **History** tab. Then, locate the record named **AI Agent Job Source** - _Agent name_ - _Job name_. For example, **AI Agent Job Source - Client Data Steward - Fix data quality issues**.

        ![History tab of a golden record with the AI Agent Job Source - Financial Data Steward - Fix client data record highlighted]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_history_tab.png" | relative_url }})

        Expand the record to view the list of changes made.

        ![Expanded AI Agent Job Source record on the History tab, listing each changed property with its change type, previous value and new value]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_history_tab_expanded.png" | relative_url }})

    - Go to the **Topology** tab. Then, locate the node that indicates the changes made by the AI agent. Such nodes are marked with the AI agent icon.

        ![Topology tab of a golden record with the node marked with the AI agent icon highlighted]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_topology_tab.png" | relative_url }})

        Click the node to view the list of changes made.

        ![Node pane for the AI agent's record showing its source job and the changed property with its new value, plus a Delete button]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_topology_tab_node_panel.png" | relative_url }})

        {:.important}
        In the **Value** column, you can view the new property value that the record received after the AI agent made the changes. If you want to view the values both before and after the changes, use the **History** tab.

## See why a value changed

When the current value of a property comes from an AI agent, you can see why the agent changed it.

1. Open the golden record, and then go to the **Properties** tab.

1. In the **Source** column of the property, select **Why?**.

    The pane shows the old and the new value, the reason the agent gave, its prompt and model, and who approved the change.

1. To see everything the agent did in that run, select the link to the run. See [See what an AI agent did in a run](/govern/ai-agents/see-what-an-ai-agent-did-in-a-run).

{:.note}
You need access to AI agents to see this link. It is shown for property values, and not for tags.

## Revert changes made by an AI agent

You can revert the following changes made by an AI agent:

- All changes made in one run.

- All changes made as part of a specific job.

- All changes made to a specific golden record.

**To revert all changes that an AI agent made**

1. On the navigation pane, go to **AI agents** (or, alternatively, **Management** > **AI Agents**).

1. Select the needed agent in the list. Then, select the needed job.

1. On the job page, go to the **Affected Records** tab.

1. In the upper-right corner of the **Affected Records** tab, select **Revert changes**.

    ![Affected Records tab of an AI agent job with the Revert changes button highlighted in the upper-right corner]({{ "/assets/images/management/ai-agents/revert-changes-made-by-ai-agents/view_affected_records_delete_btn.png" | relative_url }})

1. Confirm that you want to revert the changes.

**To revert changes that an AI agent made to a specific golden record**

1. Locate and open the needed golden record. You can do this as follows:

    - Using [search](/master/search).

    - From the AI agent page. To do this, on the navigation pane, go to **AI agents**. Select the needed AI agent and AI agent job, and then go to the **Affected Records** tab.

1. To revert the changes, do one of the following:

    - Go to the **History** tab. Then, locate the record named **AI Agent Job Source** - _Agent name_ - _Job name_. For example, **AI Agent Job Source - Client Data Steward - Fix data quality issues**.

        ![History tab of a golden record with the AI Agent Job Source - Financial Data Steward - Fix client data record highlighted]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_history_tab.png" | relative_url }})

        Open the three-dot menu and select **Delete**.

        ![AI Agent Job Source record on the History tab with its three-dot menu in the upper-right corner]({{ "/assets/images/management/ai-agents/revert-changes-made-by-ai-agents/delete_data_part_from_history_sp.png" | relative_url }})

        Then, confirm that you want to revert the changes.

    - Go to the **Topology** tab. Then, locate and open the node that corresponds to the needed change.

        ![Topology tab of a golden record with the node marked with the AI agent icon highlighted]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/view_affected_records_topology_tab.png" | relative_url }})

        In the upper-right corner of the node pane, select **Delete**.
        
        ![Node pane for the AI agent's record with the Delete button highlighted in the upper-right corner]({{ "/assets/images/management/ai-agents/revert-changes-made-by-ai-agents/delete_data_part_from_topology.png" | relative_url }})

        Then, confirm that you want to revert the changes.

### Undo one run

You can undo a run from the pane described in [See why a value changed](#see-why-a-value-changed), or from the [timeline of the run](/govern/ai-agents/see-what-an-ai-agent-did-in-a-run). You need at least Consultant access to the **management.aiagents** and **admin.datamanagement** claims, and access to all golden records that the run changed.

1. Next to the number of golden records that the run changed, select **Undo this run**.

1. Confirm that you want to undo the run.

The changes are removed in the background, which can take a few minutes. The number of golden records with changes left goes down to 0, and the run is then shown as undone.

Good to know:

- The values from the other sources of the golden records come back. Changes made by other runs stay.
- Other things that the run created, such as rules, stay.
- The agent doesn't propose the same changes again, and doesn't learn from the results of the run any more.
- A run that is still in progress must be stopped first. After you approve results, wait a minute before you undo the run.
- Runs whose results were approved before this feature was available can't be undone one by one. Revert all changes of the job instead.
