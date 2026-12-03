---
layout: cluedin
title: Unstructured documents
parent: Data sources
grand_parent: Ingest
nav_order: 50
permalink: /ingest/data-sources/unstructured-documents
content_type: how-to
tags: ["integration", "ai"]
last_modified: 2026-12-03
---

## On this page
{: .no_toc .text-delta }
1. TOC
{:toc}

Unstructured documents lets you bring documents into CluedIn, not just tabular data. CluedIn extracts each document's text and metadata, classifies the document, finds the people, organizations and other entities it mentions, and links the document to the matching golden records.

To open it, go to **Ingest** > **Unstructured Documents**.

![Unstructured documents list]({{ "/assets/images/integration/unstructured-documents/documents-list.png" | relative_url }})

## Supported file types

| Format | Extensions |
|---|---|
| PDF | `.pdf` |
| Word | `.docx` |
| PowerPoint | `.pptx` |
| Excel | `.xlsx` |
| Plain text | `.txt` (UTF-8, or any encoding with a byte order mark, such as UTF-16) |
| Images | `.png`, `.jpg`, `.jpeg` (text is read with OCR) |

An empty text file fails processing with the message _The text file is empty_.

## Upload documents

1. Go to **Ingest** > **Unstructured Documents**.
2. Drag files, or a whole folder, onto the upload area. You can also select **Browse Files**.
3. Each document is processed in the background. When its status changes to **Processed**, its content, metadata and entity links are ready.

You can also start an upload from anywhere: press **Ctrl+K** (or **Cmd+K** on Mac), type `upload` or a file type such as `txt`, and choose **Upload unstructured documents**. The page opens with the file picker already open.

![Command palette]({{ "/assets/images/integration/unstructured-documents/command-palette.png" | relative_url }})

The command palette also lists your five most recently uploaded documents, and an action to re-run entity reconciliation for all documents.

## Organize documents in folders

The list on the left of the documents table shows:

- **All Documents**: every document.
- **Not in a folder**: a built-in view of documents that have not been moved into any folder. It is not a folder, so it can't be renamed or deleted. Earlier versions called this view **Unfiled**.
- Your own folders, each with the number of documents in it.

To create a folder, select **New Folder**. To move a document into a folder, use the folder icon in the document's **Actions** column, or upload directly while the folder is selected.

To rename or delete a folder, select its **⋮** menu. You can also double-click a folder to rename it.

![Folder actions]({{ "/assets/images/integration/unstructured-documents/folder-actions.png" | relative_url }})

Deleting a folder asks for confirmation first. The documents in the folder are **not** deleted; they appear under **Not in a folder**.

![Delete folder confirmation]({{ "/assets/images/integration/unstructured-documents/folder-delete-confirm.png" | relative_url }})

## Set the business domain

By default, a document's golden record uses the `/File/UnstructuredDocument` business domain. To file it under another domain, such as `/Contract` or `/Organization`:

1. Open the document by selecting the eye icon in the **Actions** column.
2. Go to the **Details** tab.
3. Under **Business Domain**, choose an existing business domain and select **Save**.

The business domain appears in the document header, in the **Business Domain** column of the documents table, and on the document's golden record. To go back to the default, clear the selection and select **Save**.

## Extracted metadata

The **Details** tab also shows the metadata extracted from the document. The same values are added to the document's golden record as `unstructuredDocument.*` properties, so you can search, filter and build rules on them.

![Details tab]({{ "/assets/images/integration/unstructured-documents/details-tab.png" | relative_url }})

These fields are always extracted:

| Field | Golden record property |
|---|---|
| File extension | `unstructuredDocument.fileExtension` |
| SHA-256 of the file | `unstructuredDocument.sha256` |
| Character count | `unstructuredDocument.characterCount` |
| Word count | `unstructuredDocument.wordCount` |
| Line count | `unstructuredDocument.lineCount` |
| Estimated reading time, in minutes (about 200 words per minute) | `unstructuredDocument.estimatedReadingTimeMinutes` |

When a Chat AI endpoint is configured, these fields are also extracted when the document contains them:

| Field | Golden record property |
|---|---|
| Title | `unstructuredDocument.title` |
| Summary | `unstructuredDocument.summary` |
| Language | `unstructuredDocument.language` |
| Author | `unstructuredDocument.author` |
| Document date | `unstructuredDocument.documentDate` |
| Keywords (up to 20) | `unstructuredDocument.keywords` |
| Topics (up to 20) | `unstructuredDocument.topics` |
| Sentiment | `unstructuredDocument.sentiment` |

## Review entity links

The **Entity Links** tab lists the entities found in the document, such as people and organizations, together with the golden record each one best matches and a confidence score.

- **Accept** a link to connect the document to that golden record with an edge.
- **Reject** a link to ignore it.

### Choose the edge type

By default, a document is linked to a golden record with the `/UnstructuredDocument/Mentions` edge type. You can set a different edge type for each link in the **Edge type** column. Pick an existing edge type, or type a new one such as `Party To`. CluedIn removes spaces and adds the leading `/`, so `Party To` is saved as `/PartyTo`.

If you change the edge type of a link that is already accepted, CluedIn replaces the existing edge in the graph with one of the new type.

![Entity links with edge type]({{ "/assets/images/integration/unstructured-documents/entity-links-edge-type.png" | relative_url }})

### Re-run entity reconciliation

Entities are matched against the golden records that exist at the time the document is processed. If you ingest more data later, re-run reconciliation to pick up new matches:

- **One document**: on the **Entity Links** tab, select **Re-run reconciliation**. The tab shows when reconciliation last ran.
- **Many documents**: on the documents page, select **Re-run entity reconciliation**. This re-runs reconciliation for every processed document in the selected folder, or for all documents when **All Documents** is selected. It runs in the background.
- **From anywhere**: press **Ctrl+K** and choose **Re-run entity reconciliation for all unstructured documents**.

Re-running reconciliation:

- re-matches every **Proposed** link against the current golden records;
- adds newly found entities as **Proposed** links when a Chat AI endpoint is configured;
- never changes links you have already **accepted** or **rejected**.
