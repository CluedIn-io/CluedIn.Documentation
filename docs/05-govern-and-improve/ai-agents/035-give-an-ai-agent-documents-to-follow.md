---
layout: cluedin
title: Give an AI agent documents to follow
parent: AI agents
grand_parent: Govern & improve
nav_order: 35
permalink: /govern/ai-agents/give-an-ai-agent-documents-to-follow
content_type: how-to
tags: ["ai agents", "agent documents", "standards and procedures"]
---

## On this page
{: .no_toc .text-delta }
- TOC
{:toc}

An AI agent can follow your organization's own standards and procedures, such as data cleaning guidelines or a naming convention, instead of relying only on what the model already knows. You upload these files to the agent on its **Documents** tab, and then add them to a job. When the job runs, the agent treats the documents in that job as the source of truth.

## Prerequisites

- An AI agent. See [Create, configure, and run an AI agent](/govern/ai-agents/create-configure-and-run-an-ai-agent).
- Optional: an **embedding endpoint** set on the agent's **Settings** tab. Jobs can follow documents without one, but the agent can search its documents for relevant passages only with one. Without one, the **Documents** tab shows a note with a **Go to Settings** link. When you set or change it, the agent reads its documents again with it.
- To add images, a **vision endpoint** (OCR) set on the agent's **Settings** tab. Without one, images can't be added.

## Inputs

| Where | Field | Required | What it accepts | Example |
|--|--|--|--|--|
| **Add documents** pane | Files, documents your other AI agents already have, or documents from **Unstructured Documents** | Yes | PDF, Word (.doc, .docx), Excel (.xls, .xlsx), CSV, text (.txt, .md) and images (.png, .jpg, .jpeg). Up to 50 MB each. Each file name must be unique within the agent. | `Data cleaning guidelines.docx` |
| **Add documents to job** pane | Agent documents | Yes | One or more of the agent's documents, or new files to upload. | `Data cleaning guidelines.docx` |

## Add documents to an AI agent

1. On the navigation pane, go to **AI Agents** (or, **Management** > **AI Agents**), and then select the agent.

1. Go to the **Documents** tab, and then select **Add document**.

1. On the **Add documents** pane, drag files onto the upload area, or select **Browse files**. You can add several files at once.

    Each file uploads straight away and shows its progress. A file that can't be added shows the reason instead: **This file type isn't supported**, **This file is larger than 50 MB**, or **A document with this name already exists**. An image added to an agent with no vision endpoint shows **This agent has no OCR (vision) endpoint configured, so images cannot be processed**. To leave a file out, select **X** next to it.

1. To reuse documents you already have, select them in the **Existing documents** list on the same pane. It lists two kinds of document, and each row says which it is:
   - **AI agent: *name***: a document another AI agent has read. The agent gets its own copy of the file and reads it again itself, with its own embedding endpoint if it has one, so deleting or replacing the original later doesn't change the copy.
   - **Unstructured Documents**: a document uploaded to the **Unstructured Documents** section of **Ingest**.

   You can search by file name, agent name, classification or business domain. Only documents that have finished processing are listed. A document the agent already has is marked **Already added**, and once you select a document, others with the same file name are marked **Same name already selected**.

1. Select **Add _N_ documents**. _N_ counts both the files you uploaded and the documents you selected.

    The documents appear at the top of the list with the **Reading** status while the agent reads them, which can take a few minutes. Each document then becomes **Ready**, or **Couldn't read** if the agent couldn't read it.

## Work with an agent's documents

The **Documents** tab lists each document with its type, length and size under its name (for example, _Word, 14 pages · 120 KB_), then its status, the jobs it is used in, who uploaded it and when. The newest documents are listed first. Drag the edge of a column heading to make the column wider or narrower.

- **Find a document**: type part of its name in the search box, or filter by type and status.
- **Preview a document**: select its name. Word and PDF documents show their pages, Excel workbooks show a table for each sheet, CSV files show a table, and text files and images show their content. The pane also shows which jobs use the document.
- **See which jobs use a document**: select the job count (for example, **1 job**) in the **Used in jobs** column. The pane lists each job and whether it is enabled.
- **Download a document**: select **Download**.
- **Export documents**: select **Export** > **All documents** for every document the list shows (with its search and filters), or **Selected documents** for the ones you selected. You can also select documents and then select **Export** on the selection bar. One document downloads as it is; more download as a .zip of their original files.
- **Replace a document**: select the actions menu (**⋮**) > **Replace file**, and then choose the new file. The agent reads the new file, and the jobs that use the document follow the new version. For a document the agent couldn't read, **Replace** is shown instead of **Download**.
- **Delete documents**: select the actions menu (**⋮**) > **Delete**. To delete several at once, select their check boxes, and then select **Delete** in the bar that shows how many items are selected. **Clear selection** clears the check boxes.

## Add documents to a job

1. Open the job, and go to its **Configuration** tab.

1. In the instructions, place the cursor where the documents should be mentioned.

1. Next to **Add data**, select **Add document**.

1. On the **Add documents to job** pane, select the documents the agent should follow in this job. You can also upload new files here; they are added to the agent as well.

    Documents already in the job are marked **In this job**. Documents the agent couldn't read can't be selected.

1. Select **Add _N_ to job**.

    Each document is added to the instructions where the cursor was (or at the end) as a tag with its name, and is listed next to **Add data**. The agent confirms in the chat which documents it will follow.

1. Select **Save**.

To preview a document from the job, select its tag in the instructions or its name next to **Add data**. To remove a document from the job, delete its tag from the instructions, or select **X** next to its name, and then save the job.

## Verify the result

- **Documents added to the agent**: on the **Documents** tab, each document has the **Ready** status.
- **Documents added to a job**: on the job's **Configuration** tab, each document is listed next to **Add data**, and on the agent's **Documents** tab its **Used in jobs** count includes the job.

## What this changes

- **Adding a document** stores the file and reads its text so the agent can use it. It doesn't change any golden records.
- **Adding a document to a job** changes only the job's instructions. When the job runs, the text of each of its documents is sent to the model endpoint with the instructions, under a **Documents To Follow** heading. Up to 20,000 characters are sent from each document and 60,000 characters in total; text beyond that is left out.
- **Replacing a document** keeps it in every job that uses it. The agent reads the new file again.
- **Deleting a document** removes it from the agent and from the instructions of every job that uses it. The confirmation names those jobs. You can't undo this.

## If something goes wrong

- **A document has the Couldn't read status.** The file may be password protected or damaged. Replace it with an unlocked copy. Legacy Word (.doc) and Excel (.xls) files can't be read; save them as .docx or .xlsx and replace the file.
- **An image can't be added.** The agent has no vision endpoint to read text in images. Set one on the agent's **Settings** tab, and then add the image again.
- **A document can't be selected on the Add documents to job pane.** The agent couldn't read it. Replace the file on the **Documents** tab.
