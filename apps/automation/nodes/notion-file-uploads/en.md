---
node_id: "notion-file-uploads"
title: "Notion File Uploads"
description: "Create, send, complete, retrieve, and list Notion file uploads."
category: "business-commerce"
subcategory: "productivity-office"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags: []
related_nodes: []
---

<!-- SECTION: header -->
# Notion File Uploads

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

Create, send, complete, retrieve, and list file uploads made through a Notion integration.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Start with **Create a file upload** to obtain an upload ID. Pass that ID to **Send a file upload** to send the file. For a multipart upload, send every numbered part before calling **Complete a file upload**. Use **Retrieve a file upload** to check a specific upload or **List file uploads** to browse uploads belonging to the integration.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---|---|
| Integration Token | A Notion integration token with access to the workspace. Use a secret reference and give the integration the capabilities needed for the selected action. |
| Action | Select Create, Send, Complete, Retrieve, or List. |
| File Upload ID | The ID returned by Create. Supply it for Send, Complete, or Retrieve. |
| Part Number | The number of the part being sent in a multipart upload, starting at 1. Leave this blank for a single-part upload. |
| File Name | Name of the file being uploaded, including its extension. |
| Content Type | Media type of the file, such as `text/plain`. |
| Status | Filters List to uploads with the selected status. |
| Page Size | Maximum number of uploads to return in the current List page. |
| Start Cursor | Cursor returned by a previous List call. Leave blank to get the first page. |

### Actions

| Action | Input | Result |
|---|---|---|
| Create a file upload | File name and content type when supplied. | An upload object with an ID. |
| Send a file upload | Upload ID and file content from the preceding node. With multipart uploads, also supply the Part Number. | Updated upload information. |
| Complete a file upload | Upload ID after all parts have been sent. Use a Notion plan that supports multipart uploads. | The finalized upload object. |
| Retrieve a file upload | Upload ID. | That upload’s metadata and current status. |
| List file uploads | Optional status, page size, and start cursor. | A page of uploads and pagination information. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

- **Input:** Connect a preceding node and pass an object containing the action’s input. For List, a Function node can pass `{ pageSize: 5 }`.
- **Success:** Returns the upload object for a single-upload action, or a list with `results`, `has_more`, and `next_cursor` for List.
- **Error:** Returns validation, access, or Notion API errors.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

Once starts the workflow. Function provides a page size, Notion File Uploads lists pending uploads, and Log shows the returned page. An integration with no pending uploads returns an empty list. The example does not upload a file.

1. Save a Notion integration token with read access as `NOTION_TOKEN` in Fusion Secrets and import it into the draft. If you use a different secret name, use that name in the expression.
2. Set the Function code to `return { pageSize: 5 };`.
3. In Notion File Uploads, set **Integration Token** to `secrets.NOTION_TOKEN`, choose **List file uploads**, and set **Status** to **pending**.
4. Start the unpublished draft, check `results` in Log, and stop the draft.

```fusion-workflow
src: example.workflow.json
title: List pending Notion file uploads
```
<!-- /SECTION: workflow-example -->
