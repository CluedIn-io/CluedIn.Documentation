---
layout: cluedin
title: Add records in a manual data entry project
parent: Manual data entry
grand_parent: Ingest
nav_order: 20
permalink: /ingest/manual-data-entry/add-records-in-a-manual-data-entry-project
content_type: how-to
redirect_from: ["/integration/manual-data-entry/add-records-in-a-manual-data-entry-project"]
source_path: docs/040-integration/manual-data-entry/020-add-records-in-a-manual-data-entry-project.md
last_modified: 2026-11-26
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

In this article, you will learn how to add the records manually directly in CluedIn.

Once you have created a manual data entry project and added all the form fields you need, you can start adding the records manually. There are two options for adding the records manually:

- Adding single records – use the **Form** view of a session to fill out one record at a time, with every field of the record on screen. Right after you fill out all the required fields, you can publish the records to CluedIn.

- Adding multiple records – use the **Tabular** view of a session to enter many records at once in a spreadsheet-like table, and then publish them to CluedIn simultaneously.

Both views work on the same session, and you can switch between them at any time.

## Add single record

The process of adding a single record consists of filling out all the required fields and then publishing the record. You can add records one at a time. There are two ways to add a record:

- [In the manual data entry project](#add-single-record-in-the-manual-data-entry-project)
- [From the action center](#add-a-record-from-the-action-center)

### Add a record in the manual data entry project

1. On the navigation pane, go to **Ingestion** > **Manual Data Entry**.

1. Find and open the project where you want to add a record.

1. In the upper-right corner of the project page, select **Add Record**.

    A session opens in the **Form** view. The **Draft records** list on the left shows the records of the session, and the form on the right shows the fields of the selected record. If a form field is an [identifier seed](/ingest/manual-data-entry/configure-a-manual-data-entry-project#create-form-fields), the record already has its next value.

1. Fill out the fields for a record.

    ![Session in Form view: auto-save status and required fields progress above the form, cascading State/Region and City set to Queensland and Cairns, and the Email, Website, Founded and Employees fields flagged with their validation messages]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-form-view.png" | relative_url }})

    Press **Tab** to move to the next field. Every change is saved to the session automatically. Above the form, you can see when the record was last saved and how many of its required fields are filled. A required field that is empty, or a value that breaks one of the field's [validation rules](/ingest/manual-data-entry/validation-rules), is highlighted in red with the rule's message.

    A field whose values depend on another field—for example, a city that depends on the state—shows **Choose … first** until that field has a value, and then offers only the values that fit it.

1. To add another record, select **Save & add another** at the bottom of the page, or press **Ctrl+Enter** (**⌘+Enter** on a Mac). To move between the records of the session, use **Previous** and **Next**, or select a record in the **Draft records** list.

1. When all required fields are filled, select **Publish** in the upper-right corner of the page.

    **Publish** stays unavailable while any record of the session has an empty required field. After the records are processed, you can find them on the **Data** tab of the manual data entry project.

You can switch between the **Form** and **Tabular** views of a session at any time with the switch in the upper-right corner. Changes you haven't saved yet in the Tabular view are saved before the Form view opens, so you don't lose any work.

### Add a record from the action center

1. On the navigation pane, select **Create**.

1. Select **Enter data manually**.

    The **Manual data entry** pane opens to the right side of the page.

1. In the **Name** dropdown list, find and select the manual data entry project where you want to add a record.

    After selecting a project, the relevant form fields will appear.

1. Fill out the fields for a record.

    ![Manual Data Entry pane with a project selected in Name and the First Name, Last Name, Email and Job Title fields filled in]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-add-in-action-center.png" | relative_url }})

1. Select **Add record**.

    After the record is processed, you can find it on the **Data** tab of the manual data entry project you selected in step 3. To add more records, repeat steps 2–4.

## Add multiple records

The **Tabular** view of a session works like a spreadsheet: one row represents one record, and the columns represent the form fields. Use it to enter many records at once. You can switch between the **Form** and **Tabular** views of a session at any time.

**Prerequisites**

Go to **Administration** > **Feature Flags**, and then enable the **Manual data entry tabular view** feature.

![Manual data entry tabular view feature flag card, marked Beta, with the toggle set to Enabled]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-tabular-view-feature-flag.png" | relative_url }})

**To add multiple records**

1. On the manual data entry project page, select **Add Record**, and then select **Tabular** in the upper-right corner of the session.

1. Enter the data in the cells. Like a spreadsheet, the table always has empty rows below the records, enough to fill the page: just type into the next one. A row becomes a record as soon as you type into it (and gets its identifier seed, if the project has one); empty rows aren't records, so they aren't checked, saved or published.

    To add records you already have in Excel or a CSV file, copy the rows and paste them into the table—see [Paste records from Excel](#paste-records-from-excel).

    ![Session in Tabular view with the toolbar (Add row, Undo, Redo, Save, Reset, Fill down, Freeze, Filter, Smart paste, AI autofill, Install Excel add-in), four records including two pasted ones, and empty rows below them]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-tabular-view.png" | relative_url }})

    The right side of the toolbar shows the active cell (for example, **D1 · State/Region**), the number of rows, how many required fields are still missing, and how many values break a validation rule. Select the summary to show only the rows that need attention.

    To delete a record, select the delete icon in the **Actions** column.

1. Select **Save** (or press **Ctrl+S**) to save your changes to the session. If you want to take a break, you can close the session and return to it later.

1. When all required fields are filled, send the records for processing:

    1. Select **Publish**.

    1. If you want to remove the session once the records have been processed, select the **Cleanup session** checkbox. If you do not select this checkbox, the session will remain on the **Sessions** tab.

    1. Select **Confirm**.

    Once processed, the records appear on the **Data** tab of the manual data entry project.

### Work faster in the Tabular view

| Action | How |
|--|--|
| Add a record | Type into the next empty row, or select **Add row** |
| Paste cells from Excel | Select the first cell and press **Ctrl+V**: the cells go in place, as in Excel, adding rows as needed |
| Add many records from Excel or a CSV file, matching their columns to the fields | Paste rows with their header row, press **Ctrl+Shift+V**, or select **Smart paste** |
| Fill cells by dragging, as in Excel | Drag the small square at the bottom-right corner of the selection (the fill handle) down, up, left or right. Double-click it to fill down as far as the column next to it has data. |
| Copy the selected cell into the empty cells below it | **Fill down**. Cells that already have a value are not changed. |
| Keep the header row or the first column in view while scrolling | **Freeze** > **Freeze header row** / **Freeze first column** |
| Show only the rows with a missing required field or a value that breaks a validation rule | **Filter** > **Rows with issues** |

### Keyboard shortcuts

The Tabular view uses the same keyboard shortcuts as Microsoft Excel. As in Excel, a cell is in one of three modes, shown at the left of the status bar above the table:

- **Ready** – the cell is selected. The arrow keys move to another cell, and typing replaces the cell's value.
- **Enter** – you started typing into the cell. The arrow keys still move to another cell, keeping what you typed.
- **Edit** – you pressed **F2** or double-clicked the cell. The arrow keys move the cursor within the value.

Selecting a cell with a single click puts it in Ready mode. On a Mac, use **⌘** instead of **Ctrl**.

| Action | Shortcut |
|--|--|
| Move one cell | **←**, **→**, **↑**, **↓** (in Ready and Enter mode) |
| Move to the next or previous cell in the row | **Tab** / **Shift+Tab**. From the last column, **Tab** moves to the start of the next row; from the last cell, it adds a row. |
| Move to the cell below or above | **Enter** / **Shift+Enter**. After a run of **Tab** presses, **Enter** goes back to the column you started in, on the next row. |
| Move to the edge of the data | **Ctrl+arrow key** |
| Move to the first cell of the row | **Home** |
| Move to the first cell, or to the last cell with data | **Ctrl+Home** / **Ctrl+End** |
| Move one screen down or up | **Page Down** / **Page Up** |
| Edit the cell (cursor at the end) | **F2**, or double-click the cell |
| Cancel what you typed | **Esc** |
| Clear the selected cells | **Delete** |
| Clear the cell and start editing it | **Backspace** |
| Enter the value and stay in the cell; with several cells selected, enter it into all of them | **Ctrl+Enter** |
| Select cells | **Shift+arrow key**, **Shift+click**, or drag across the cells. **Ctrl+Shift+arrow key** extends to the edge of the data. |
| Select the column, the row, or all the cells | **Ctrl+Space** / **Shift+Space** / **Ctrl+A** |
| Fill down / fill right: copy the top row (or left column) of the selection into the rest of it; with one cell selected, copy the cell above (or to the left) | **Ctrl+D** / **Ctrl+R** |
| Copy the value of the cell above into the cell, to edit it | **Ctrl+'** |
| Insert the current date / time | **Ctrl+;** / **Ctrl+Shift+;** |
| Copy, cut, paste | **Ctrl+C**, **Ctrl+X**, **Ctrl+V**. Selected cells are copied as rows of tab-separated values, as Excel does. A block of cells pastes in place from the selected cell; a single value pasted over several selected cells goes into all of them. Rows pasted with a header row of field names open [Smart paste](#paste-records-from-excel). |
| Paste with Smart paste | **Ctrl+Shift+V** |
| Open the list of a list cell (such as a country) | **Alt+↓**, or start typing |
| Undo, redo, save | **Ctrl+Z**, **Ctrl+Y**, **Ctrl+S**. While typing in a cell, **Ctrl+Z** cancels the typing, as in Excel. |

Fill down, **Ctrl+D**, **Ctrl+R**, the fill handle and clearing don't change an identifier seed column, so its values stay unique, nor a [calculated](/ingest/manual-data-entry/calculated-fields) column, whose values come from its formula.

### Fill cells with the fill handle

As in Excel, the selected cells have a small square at their bottom-right corner, the fill handle. Drag it over the cells to fill; a dashed outline shows them.

![The fill handle of a Street address cell holding Unit 1, dragged down over the next three cells, which have a dashed outline]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-fill-handle.png" | relative_url }})

What the cells get follows Excel:

| The selection holds | The fill gives |
|--|--|
| One number, such as `5` | Copies of it. Hold **Ctrl** when you let go to count on instead: `6`, `7`, … |
| Two or more numbers, such as `1`, `3` | The next numbers in the series: `5`, `7`, … Hold **Ctrl** to repeat them instead. |
| A date (`YYYY-MM-DD`) | The next days, or the series of the selected dates. |
| Text ending in a number, such as `Unit 1` or `CUST-008` | `Unit 2`, `Unit 3`, … (keeping zeros in front: `CUST-009`, `CUST-010`). |
| Anything else | Copies, repeating the selection. |

Filling upward or to the left counts backward. Double-click the fill handle to fill down as far as the column next to the selection has data. Filling into the empty rows below the records makes them records.

### Paste records from Excel

Copy rows from Excel, Google Sheets or a CSV file and paste them into the table. When the first row holds column names that match the fields, the **Smart paste** panel opens to match the columns to the fields; to open it for any pasted rows, press **Ctrl+Shift+V**, or select **Smart paste** and paste them into the box. Other blocks of cells go in place from the selected cell, as in Excel.

1. The **Smart paste** panel shows each pasted column, a few of its values, and the field it goes to. Columns are matched to the fields by their names, and AI matches the rest from their names and values—for example, **Town** to **City** or **Staff** to **Employees**. If the first row isn't column names, clear **The first row holds the column names**: the columns then go to the fields in order, starting at the selected column.

    ![The Smart paste panel with columns Company, Country, State, Town, Post code, E-mail and Staff matched to the fields Name, Country, State/Region, City, Postal code, Email and Employees]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-smart-paste.png" | relative_url }})

1. Check the mapping. To change where a column goes, select another field; to leave a column out, clear it (**Don't import**).

1. Select **Add**.

    The rows are added as new records, in one step you can undo. Pick list values are matched regardless of case, and identifier seeds are filled in. The records are checked like any other: fix what is highlighted, and then select **Save**.

### Fill empty cells with AI

AI autofill suggests values for the empty cells of the columns you choose, based on the other values in each row—for example, a city from a postal code. Nothing changes until you accept the suggestions.

**Prerequisites**

AI autofill uses your organization's AI provider, the same one as **Create with AI**. If none is configured, the panel shows an error when you generate suggestions; ask an administrator to configure one.

**To fill empty cells with AI**

1. In the Tabular view, select **AI autofill**.

1. Under **Columns to fill**, select the columns that you want AI to fill. Each column shows how many of its cells are empty. Lookup, toggle and identifier seed columns are not listed.

1. (Optional) Enter **Instructions** for the AI, such as "Use the official state name, not its abbreviation".

1. Select **Generate suggestions**.

    ![The AI autofill panel with the columns to fill selected and three suggestions in the preview, each giving Australia as the country of a row]({{ "/assets/images/integration/manual-data-entry/manual-data-entry-ai-autofill.png" | relative_url }})

1. Review the suggestions. Clear the checkbox of any suggestion that you don't want, and then select **Accept**. A suggestion that breaks a validation rule of its field is already cleared, with the reason next to it. To discard all suggestions, select **Reject all**.

    The accepted values are added to the table as one change, which you can undo with **Undo**. Select **Save** to keep them.

### Enter records in Excel

You can also enter and edit records of a manual data entry project from Microsoft Excel with the CluedIn Excel Add-in. Select **Install Excel add-in** in the Tabular view to open the [installation instructions](/solutions/excel-add-in).

The link opens the CluedIn Excel Add-in article by default. An administrator can point it elsewhere, such as your organization's own add-in deployment, with the `REACT_APP_UI_EXCELADDIN_INSTALL_URL` setting of the CluedIn UI.
