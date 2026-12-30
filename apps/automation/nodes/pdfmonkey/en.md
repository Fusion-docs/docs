---
node_id: "pdfmonkey"
title: "PDFMonkey"
description: "Generate PDFs and images from PDFMonkey templates, and read, list or delete documents."
category: "storage-files"
subcategory: "files-documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - pdfmonkey
  - pdf
  - document
  - template
  - invoice
related_nodes:
  - pdfmonkey-trigger
  - manual-trigger
  - log
  - http-request
---

<!-- SECTION: header -->
# PDFMonkey

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Make PDFs, such as invoices, quotes or certificates, from your [PDFMonkey](https://pdfmonkey.io) templates: send the data of each run, and get the link of the finished file. The node needs the secret API key of your PDFMonkey account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Pick a template, give its data as JSON, such as `{"name": "Jane", "total": 42}`, and the node generates the document. By default the node waits until the file is ready and returns its `download_url` on the `success` output.

### Key Features

- **Generate a document:** Fill a template with your data, and choose the file name
- **Wait for the file:** The node waits until the document is ready and returns its link, or returns at once if you prefer
- **Read and delete documents:** Get the status and a fresh link of a document, list documents with filters, or delete one
- **Find your IDs:** List your workspaces and templates
- **Any other endpoint:** **Make an API Call** reaches every PDFMonkey endpoint, with your key already added

### Use Cases

- Make an invoice for each new order and email it to the customer
- Make a certificate for each person who finishes a course
- Make a quote from a form, then save it to cloud storage
- Delete old documents to keep your account clean

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API key: see [Get the API Key](#get-the-api-key).
2. Drag a **Manual Trigger**, a **PDFMonkey** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **PDFMonkey**, paste the key in **API Key** and choose **Operation** `listTemplates`.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your templates and their `id`.
5. Change **Operation** to `generateDocument`, paste the `id` in **Template ID**, and type the data of the template in **Dynamic Data (JSON)**, such as `{"name": "Jane"}`. Run it again. The **Log** node shows `"status": "success"` and the `download_url` of the PDF.

### Get the API Key

1. Create an account on [pdfmonkey.io](https://pdfmonkey.io).
2. In the dashboard, open the **API Key** page from the menu.
3. Copy the secret key.
4. Save it as a Fusion secret, and choose the secret in **API Key** with **Expression**.

Each generated document counts in the monthly quota of your plan. The free plan has 20 documents a month. Reading, listing and deleting documents is free. See [PDFMonkey pricing](https://pdfmonkey.io/pricing).

### Find the Template ID

- Run **Operation** `listTemplates`: each template has its `id`.
- Or open the template in the PDFMonkey dashboard: the ID is in the page address.

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `generateDocument` | Generate a Document | Makes a PDF or image from a template and your data | Template ID, Dynamic Data (JSON), Meta Data (JSON), File Name, Wait for Result, Wait Timeout |
| `getDocument` | Get a Document | Returns a document, its status and a fresh download link | Document ID |
| `deleteDocument` | Delete a Document | Deletes a document and its file | Document ID |
| `listDocuments` | — | Returns documents, with filters | Workspace ID, Template IDs, Status, Updated Since, Search, Page |
| `listTemplates` | — | Returns your templates | Workspace ID, Page |
| `listWorkspaces` | — | Returns your workspaces | — |
| `makeApiCall` | Make an API Call | Calls any PDFMonkey endpoint | URL, Method, Headers, Query String, Body |

To start a workflow when a document is ready, use the [PDFMonkey Trigger](/docs/pdfmonkey-trigger) (**Watch Documents** in Make).

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your PDFMonkey secret key |
| Operation | `operation` | `string` | ✅ Yes | `generateDocument` | One of the [operations](#operations) |
| Template ID | `templateId` | `string` | With `generateDocument` | — | ID of the template |
| Dynamic Data (JSON) | `payload` | `string` | — | `{}` | The data used in the template, as a JSON object. `{"name": "Jane"}` fills `{{name}}` |
| Meta Data (JSON) | `meta` | `string` | — | — | Data kept with the document but not used in the template, such as `{"orderId": "A12"}` |
| File Name | `filename` | `string` | — | — | Name of the file, such as `invoice-A12.pdf` |
| Wait for Result | `waitForResult` | `boolean` | — | `true` | On: the node waits until the document is ready and returns its link. Off: the node returns at once, with `status` `pending` |
| Wait Timeout (seconds) | `waitTimeout` | `number` | — | `120` | Longest wait, from 1 to 600 seconds |
| Document ID | `documentId` | `string` | With `getDocument`, `deleteDocument` | — | The `id` of a document |
| Workspace ID | `workspaceId` | `string` | — | — | Only this workspace, from `listWorkspaces`. Empty: all your workspaces |
| Template IDs | `templateIds` | `string` | — | — | Only documents of these templates, separated by commas |
| Status | `status` | `string` | — | `any` | Only documents with this status: `draft`, `pending`, `generating`, `success` or `failure` |
| Updated Since | `updatedSince` | `string` | — | — | Only documents changed after this date, such as `2026-12-30T00:00:00Z` |
| Search | `search` | `string` | — | — | A document ID, or a part of the file name |
| Page | `page` | `number` | — | `1` | Page to read. Each page has up to 24 items |
| URL | `url` | `string` | With `makeApiCall` | — | Path after `https://api.pdfmonkey.io/api/v1`, such as `/documents` |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The key is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

Make starts the document and returns at once. In Fusion, **Wait for Result** is on by default, so the next node gets a file that is ready.

### Document Status

| `status` | Meaning |
|----------|---------|
| `draft` | Saved but not generated |
| `pending` | In the queue |
| `generating` | The file is being made |
| `success` | The file is ready at `download_url` |
| `failure` | The document failed. `failure_cause` says why |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The document, the list, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong key, a call refused by PDFMonkey, or a document that failed while the node waited |

### Output Structure

**`generateDocument` and `getDocument`**

```json
{
  "id": "bba67ed8-4a95-4d46-844e-50745bf714c4",
  "app_id": "2eb8b447-ffee-46b3-81a2-e3bc0ff27735",
  "document_template_id": "171b1de5-1c84-40ea-9204-a59c42681f4f",
  "status": "success",
  "filename": "invoice-A12.pdf",
  "download_url": "https://pdfmonkey-store.s3.eu-west-3.amazonaws.com/.../invoice-A12.pdf?...",
  "preview_url": "https://preview.pdfmonkey.io/pdf/web/viewer.html?file=...",
  "public_share_link": "https://files.pdfmonkey.io/share/.../invoice-A12.pdf",
  "output_type": "pdf",
  "payload": { "name": "Jane", "total": 42 },
  "meta": { "_filename": "invoice-A12.pdf", "orderId": "A12" },
  "failure_cause": null,
  "generation_logs": [],
  "created_at": "2026-12-30T18:08:09.249+01:00",
  "updated_at": "2026-12-30T18:08:10.836+01:00"
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the document, for **Get a Document** and **Delete a Document** |
| `app_id` | ID of the workspace |
| `status` | See [Document Status](#document-status) |
| `download_url` | Link of the file. It works for 1 hour. **Get a Document** gives a new one |
| `preview_url` | Page to view the file in a browser |
| `public_share_link` | Link that does not expire, on the plans that have it |
| `payload`, `meta` | The data you sent, as objects |
| `failure_cause`, `generation_logs` | Why a document failed |

With **Wait for Result** off, the output has `status` `pending` and `download_url` is `null`.

**`listDocuments`**

```json
{
  "documents": [
    { "id": "bba67ed8-4a95-4d46-844e-50745bf714c4", "status": "success", "filename": "invoice-A12.pdf", "download_url": "https://...", "document_template_identifier": "Invoice" }
  ],
  "count": 1,
  "meta": { "current_page": 1, "next_page": null, "prev_page": null, "total_pages": 1 }
}
```

The documents in a list do not have `payload`. Use **Get a Document** to read it.

**`listTemplates`**

```json
{
  "templates": [
    { "id": "171b1de5-1c84-40ea-9204-a59c42681f4f", "identifier": "Invoice", "app_id": "2eb8b447-ffee-46b3-81a2-e3bc0ff27735", "output_type": "pdf", "is_draft": false }
  ],
  "count": 1,
  "meta": { "current_page": 1, "next_page": null, "prev_page": null, "total_pages": 1 }
}
```

`identifier` is the name of the template.

**`listWorkspaces`**

```json
{
  "workspaces": [{ "id": "2eb8b447-ffee-46b3-81a2-e3bc0ff27735", "name": "My workspace" }],
  "count": 1
}
```

**`deleteDocument`**

```json
{ "id": "bba67ed8-4a95-4d46-844e-50745bf714c4", "deleted": true }
```

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "content-type": "application/json; charset=utf-8" },
  "body": { "document_cards": [] }
}
```

`body` is the answer of PDFMonkey as it is, and `headers` its response headers.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: An Invoice for Each Order

| Field | Value |
|-------|-------|
| Operation | `generateDocument` |
| Template ID | the ID of your invoice template |
| Dynamic Data (JSON) | the order as JSON, with **Expression** |
| File Name | `invoice-` and the order number, with **Expression** |

`download_url` is the link of the PDF, ready to send or upload within the hour.

### Example: A New Link for an Old Document

| Field | Value |
|-------|-------|
| Operation | `getDocument` |
| Document ID | the `id` you saved when you made it |

### Example: Failed Documents of One Template

| Field | Value |
|-------|-------|
| Operation | `listDocuments` |
| Template IDs | the ID of the template |
| Status | `failure` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a PDF from a template
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **PDFMonkey** | **API Key**: your key, **Operation** `generateDocument`, **Template ID**: your template, **Dynamic Data (JSON)**: `{"name": "Jane"}` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `"status": "success"` and the `download_url` of the PDF.

### Common Patterns

- **Invoice per order:** Shopify or a form → PDFMonkey (`generateDocument`) → email with the `download_url`
- **Save the file:** PDFMonkey (`generateDocument`) → HTTP Request (download `download_url`) → cloud storage
- **Next steps when a document is ready:** [PDFMonkey Trigger](/docs/pdfmonkey-trigger) → the next steps

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The document fails

**Cause:** The template has an error, or the data misses a field that the template needs.

**Solution:** Read `failure_cause` and `generation_logs` with **Get a Document**, and test the template with the same data in the PDFMonkey editor.

#### `download_url` gives `403 Forbidden`

**Cause:** The link is more than 1 hour old.

**Solution:** Run **Get a Document** with the same ID to get a new link.

#### A field of the template stays empty

**Cause:** The key in **Dynamic Data (JSON)** has another name than in the template.

**Solution:** Use the same names. `{{name}}` in the template needs `"name"` in the data. Names are case-sensitive.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Paste your key. See [Get the API Key](#get-the-api-key) |
| `'templateId' is required.` | **Template ID** is empty | Paste the ID. See [Find the Template ID](#find-the-template-id) |
| `'templateId' must be an ID …` | **Template ID** is not an ID | Paste only the ID, such as `171b1de5-1c84-40ea-9204-a59c42681f4f` |
| `'payload' is not valid JSON …` | **Dynamic Data (JSON)** has a typo | Check the quotes, commas and braces |
| `'payload' must be a JSON object …` | **Dynamic Data (JSON)** is a list or a value | Use an object, such as `{"name": "Jane"}` |
| `'waitTimeout' must be a whole number from 1 to 600.` | **Wait Timeout** is out of range | Use a number from 1 to 600, or leave it empty |
| `PDFMonkey document … failed: …` | The document failed | See [The document fails](#the-document-fails) |
| `PDFMonkey document … is still pending after … s.` | **Wait Timeout** was reached | Raise **Wait Timeout**, or read it later with **Get a Document** |
| `PDFMonkey API Error: 401 Unauthorized …` | The key is wrong | Copy it again from the **API Key** page |
| `PDFMonkey API Error: 404 Not Found …` | No document has this ID in your account | Check the **Document ID** |
| `PDFMonkey API Error: 422 document_template_id The specified template does not exist.` | No template has this ID in your account | Check the **Template ID** |
| `'url' must be a path under https://api.pdfmonkey.io/api/v1 …` | **URL** points to another site | Type only the path, such as `/documents` |
| `PDFMonkey network error: …` | The server running Fusion cannot reach PDFMonkey | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [PDFMonkey Trigger](/docs/pdfmonkey-trigger) - Start a workflow when a document is ready
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
