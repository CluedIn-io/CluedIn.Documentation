---
layout: cluedin
title: History
parent: Golden records
grand_parent: Master
nav_order: 20
permalink: /master/golden-records/history
content_type: concept
redirect_from: ["/key-terms-and-features/golden-records/history", "/user-interface/history"]
source_path: docs/110-key-terms-and-features/golden-records/020-history.md
tags: ["golden record history"]
last_modified: 2026-12-11
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

History is an important aspect of a golden record because it shows which [data parts](/get-started/core-concepts/data-life-cycle) make up a golden record, what values each data part has, and what changes were made to those data parts. In this article, you will learn how the history of a golden record works and how to interpret changes made to golden records.

**Note:** Changes made by golden record rules, data part rules, and survivorship rules are not included in the golden record history.

Depending on which aspect of the history you want to look at, you can switch between the two:

- [Golden record history](#golden-record-history) – here, you can view detailed information about all data parts that make up a golden record.

- [Relations history](#relations-history) – here, you can see how the relationships (also referred to as _edges_) of a golden record changed over time, along with a graph of its current relationships.

    ![The History tab of a golden record with the Golden Record and Relations switch highlighted]({{ "/assets/images/golden-records/history_switch.png" | relative_url }})

## Golden record history

A golden record is made up of many data parts. These data parts can appear from clean projects, deduplication projects, files, crawlers, or manual modifications. For example, if you create a clean project and it affects a golden record property, then a new data part is added to the golden record history, showing the affected property along with other metadata properties. Similarly, if you manually edit a golden record property, then a new data part is added to the golden record history, showing the new property value.

Every time a data part appears in the history, a _branch_ is created. Branches help organize data parts by sources and easily retrieve data parts that were created from one source. For example, data parts that appeared from one clean project belong to one branch, and data parts from a different clean project belong to a different branch.

Each branch has a _head_ that contains values from the data parts belonging to that branch. The same golden record property can have different values in each head. By default, the latest value coming to CluedIn or the latest manually modified value is used in the golden record. If you want to determine which value should be used in a golden record property, create a [survivorship rule](/govern/rules). The following diagram illustrates the process of establishing a golden record.

![Diagram: the heads of the file data source, manually added and clean project branches feed a survivorship rule, which produces the golden record]({{ "/assets/images/key-terms-and-features/history-diagram.png" | relative_url }})

By default, the **History** page displays the data parts arranged by the sort date (this is the date when CluedIn received the data part). You can explore the data parts using the following views:

- [Data part view](#data-part-view)

- [Golden record view](#golden-record-view)

### Data part view

The data part view is the default view that shows all data parts that make up a golden record.

![The data part view listing two data parts, each with a color circle for its branch, source, record ID, author, dates and an Added status]({{ "/assets/images/key-terms-and-features/history-1.png" | relative_url }})

Each data part has the following attributes:

- A **color circle** that represents a branch. A branch contains the data part versions that appeared from the same source. For example, if you have a crawler that changes some properties of the data part, these changes will be added to the branch as separate data part versions. By selecting the color circle, you can view the branch (1) and its versions (2, 3).

    ![The History page filtered to the CluedInManualModification branch, showing its two data parts, one Changed and one Added]({{ "/assets/images/key-terms-and-features/history-2.png" | relative_url }})

- An **icon** that represents a source. A source is a place where the data part is coming from. A source can be a clean project, a deduplication project, a manual data entry project, a file, a crawler, and so on.

- A **title** of the data part that consists of the source name and additional details. For example, if the source is the clean project, then the title also includes the clean project name. You can view the source by selecting the title.

- A **data part ID** (also referred to as record ID). You can view the data part properties (vocabulary keys) by selecting the ID number. These data part properties are used to produce a head, which is then processed by survivorship rules to determine the operational values for the golden record.

- Data part **details**, such as the user who created the data part and dates associated with the data part. For more information about what each date means, see [Filters](#filters).

- Data part **status** that indicates the type of change made on the data part level. For more information about each status, see [Dat part statuses](#data-part-statuses).

By expanding the data part, you can view a table with the metadata properties and vocabulary keys associated with the data part. Each property is marked with the change type label, which indicates whether the property is newly added or changed from one data part version to another.

Each data part is an individual entity, and it is not linked to other data parts in any way, except if these data parts belong to one branch. Because each data part is individual, the first data part in the branch is marked with the **Added** status and does not contain previous values. If the subsequent data part within the branch contain some changes compared to the first data part in the branch, then such data parts are marked with the **Changed** status.

### Golden record view

The golden record view appears when you select any metadata properties or vocabulary keys on the filters pane on the left side of the **History** page. This view shows all records (1) where the selected property or vocabulary key is used, along with the value (2) that is used in the golden record (this is the value that is shown on the **Property** tab of the golden record details page). By looking at the sort date, you can track the historical changes in the property value across all data parts.

![The golden record view for Job Title: the golden record value Senior Accountant above a table of the value from each data part]({{ "/assets/images/key-terms-and-features/history-3.png" | relative_url }})

{:.important}
**Part ID** from the golden record view and **Record ID** from the data part view are the same.

### Filters

The **History** page contains various filters to help you navigate through the data parts:

- **Data source filter** – you can filter the data parts by the data source that indicates a place where a data part was produced. By default, the data parts from all data sources are displayed on the **History** page.

    ![The History page with the data source filter set to All data sources highlighted next to the total count]({{ "/assets/images/golden-records/data-source-filter.png" | relative_url }})

- **Date filter** – you can filter the data parts by one of the following dates:

    - **Sort date** – this date is determined by selecting the first available date among modified, created, and discovery dates. In most cases, this is the date when CluedIn received the data.

    - **Modified date** – the date when the data part was last modified in the source system.

    - **Created date** – the date when the data part was originally created in the source system.

    - **Discovery date** – the date when the data part was created in CluedIn.

        ![The sort date dropdown open with the options Sort Date, Modified Date, Created Date and Discovery Date]({{ "/assets/images/golden-records/date-filter.png" | relative_url }})

- **Metadata filter** – you can select any metadata property and see the data parts where it is used.

    ![The Authors metadata property selected on the filters pane, with the matching data parts and their authors shown on the right]({{ "/assets/images/golden-records/metadata-filter.png" | relative_url }})

- **Vocabulary key filter** – you can select any vocabulary key and see the data parts where it is used, as well as the value chosen for the golden record. The medal icon next to the vocabulary key signifies that this vocabulary key is used in the golden record.

    ![The Vocabulary Keys list on the filters pane with trainingcontact.job Title selected, each key marked with a medal icon]({{ "/assets/images/golden-records/vocab-key-filter.png" | relative_url }})

## Data part statuses

You can view the data part statuses when you're on the data part view of the **History** page.

| Status | Description |
|--|--|
| Discovered | A data part has been added for the first time in CluedIn. Such data parts do not have the **Created Date** value. The **Previous Value** column in such data part is always empty because this is the first data part in the history.|
| Added | A new data part has been added, creating a new branch. Such data part has the **Created Date** value. The **Previous Value** column is always empty because this is the first data part in a branch. |
| Changed | A new data part has been added within the existing branch. The **Previous Value** column contains the value from the previous data part in the branch. |

## Relations history

The relations history shows how the relationships (also referred to as _edges_) of a golden record changed over time: which relationships were added, which were removed, and which had their properties updated. It also shows the relationships the golden record has now.

![The Relations history: the filter pane on the left, then the search box and filters, the summary line, the relationship graph and the timeline of relationship changes grouped by day]({{ "/assets/images/golden-records/relations-history/relations-history-overview.png" | relative_url }})

At the top of the page, a summary line shows how many relationship changes match the current filters, and how many of them are added, removed and updated.

### Relationship graph

The **Relationship graph (current state)** shows the golden record in the middle and the records it is related to around it. Each related record is labelled with the relationship type, and the arrow shows the direction of the relationship. Select a related record to open it. You can also [step through the history](#step-through-the-history) to see what the graph looked like after any change.

A relationship that was removed and no longer exists is still drawn, with a dashed outline and a dashed line, so you can see what the golden record used to be related to. The legend explains each style and shows how many changes are added, removed and updated.

### Timeline of changes

Below the graph, the changes are listed by day, newest first, with the number of changes for each day. Each change is colour-coded by its type:

| Change type | Meaning |
|--|--|
| Added (green) | The relationship was created. |
| Removed (red) | The relationship was deleted. |
| Updated (blue) | The relationship still exists, but its properties changed. |

Each change shows the relationship type, the related record, the source that made the change, when it happened and who made it. Select **Details** to see the edge type, the direction, the codes of both records, the data part that contains the relationship, and the relationship properties before and after the change.

![An updated Parent company relationship with its details expanded, showing the share property changing from 40% to 60%]({{ "/assets/images/golden-records/relations-history/relations-history-details.png" | relative_url }})

### Step through the history

You can replay the relationship history one change at a time and watch the graph change with it. Select **Replay history** above the graph to start from the oldest change, or select any change in the timeline to jump to it. Then use the keyboard:

| Key | What it does |
|--|--|
| **→** / **←** | Step one change later or earlier in time. |
| **↓** / **↑** | Move to the next or previous change in the list. |
| **Home** / **End** | Jump to the first or last change in the list. |
| **Esc** | Return to the current state. |

While you step, the graph title shows the date and time of the selected change (**Relationship graph (as of …)**). The graph shows the relationships as they were right after that change, and highlights the relationship the change touched in its colour: green for added, blue for updated and red, dashed, for removed. Each related record keeps its place in the graph as others come and go. Changes that happened later are dimmed in the timeline. Select **Back to current state** or press **Esc** to stop stepping.

When the page is tall enough, the graph stays at the top while the timeline scrolls under it, so you can see both as you step. The search, filters and sort still apply: you step through the changes that are listed.

![Stepping through the history of Northwind Traders Ltd: change 20 of 38, an update to the Wayne Freight supplier relationship, highlighted in blue in the graph and selected in the timeline]({{ "/assets/images/golden-records/relations-history/relations-history-step.png" | relative_url }})

### Find a relationship change

Use the filter pane on the left, the search box and the filters above the graph to narrow down the changes. Filters and search update both the graph and the timeline.

- **Search** – finds changes by relationship type, related record, source or author (for example, _supplier_, _parent_ or _country_).

- **Relationship type** – shows only the selected relationship types. Each type shows how many changes it has.

- **Change type** – shows only added, removed or updated changes.

- **Related records** – shows only the changes for the selected related records.

- **Time** – shows only the changes from the last 7, 30 or 90 days, or from a custom date range.

- **Sort** – shows the newest or the oldest changes first.

If no change matches, select **Reset filters** to show all changes again.

### Delete a relationship

If a relationship was added by mistake or you no longer need it, you can delete the data part that contains it. Select **Details** on the change, select the number next to **Data part**, and then select **Delete**.

{:.important}
Deleting a data part removes everything that data part contributed to the golden record, not only the relationship. Check the properties listed in the panel before you delete it.

![The data part panel opened from a relationship change, with the Delete button]({{ "/assets/images/golden-records/relations-history/relations-history-data-part.png" | relative_url }})
