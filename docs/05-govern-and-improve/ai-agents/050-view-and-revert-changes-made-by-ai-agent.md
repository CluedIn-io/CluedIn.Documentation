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

All changes that an AI agent makes to golden records are recorded for further review. You can revert any of the changes whenever needed. You can also view the system objects, such as rules and deduplication projects, that an AI agent has created.

## View the objects created by an AI agent

Some AI agent jobs create system objects once you approve their results: for example, rules, deduplication projects, or other AI agent jobs. The **Artifacts** tab of an AI agent lists every such object that the agent's jobs have created, so you can find and open them in one place.

**To view the objects created by an AI agent**

1. On the navigation pane, go to **AI agents** (or, alternatively, **Management** > **AI Agents**).

1. Select the needed agent in the list. Then, go to the **Artifacts** tab. The number next to the tab name is the number of objects that the agent's jobs have created.

    ![Artifacts tab of an AI agent, listing the rules and deduplication projects the agent created, with the search box and the job and type filters above the list]({{ "/assets/images/management/ai-agents/view-changes-made-by-ai-agents/artifacts_tab.png" | relative_url }})

    The list has one row per object, newest first, with the following columns:

    - **Name** – the name of the object. Select it to open the object's page.

    - **Type** – the type of the object, such as **Data part rule** or **Deduplication project**.

    - **Job** – the AI agent job that created the object. Select it to open the job.

    - **Created on** – the date and time when the object was created.

1. To find the needed objects, do any of the following:

    - In the search box, start typing a part of the object name, type, or job name.

    - In the **All jobs** dropdown, select a job to show only the objects it created. In the **All types** dropdown, select a type to show only objects of that type.

    - To sort the list, select the arrows in the column header, or open the three-dot menu of the column and select **Sort ascending** or **Sort descending**.

    If no objects match, select **Clear filters** to reset the search and both filters. When you open an object and then come back to the tab, your search, filters, sorting, and page are kept.

Only objects created from approved results are listed. Results that are still pending approval, test run results, and jobs whose skills do not create any objects (for example, jobs that only change golden records) do not add anything to the **Artifacts** tab. If an object has been deleted since, it is no longer listed.

{:.note}
If you do not have access to an object, its name is shown in grey with a lock icon and cannot be opened. To get access, contact your administrator.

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

## Revert changes made by an AI agent

You can revert the following changes made by an AI agent:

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