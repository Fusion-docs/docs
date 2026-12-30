---
node_id: "pdfmonkey-trigger"
title: "PDFMonkey Trigger"
description: "Start a workflow when a PDFMonkey document has been generated, with its download link, by checking the PDFMonkey API at a regular interval."
category: "triggers"
subcategory: "PDFMonkey"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - pdfmonkey
  - pdf
  - document
  - trigger
  - polling
related_nodes:
  - pdfmonkey
  - log
---

<!-- SECTION: overview -->
# PDFMonkey Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a [PDFMonkey](https://pdfmonkey.io) document has been generated**, with its status, data and download link. This is **Watch Documents** in Make. You only give an API key: no webhook and no public address are needed.

### Use Cases

- **Send the file:** Email each new invoice as soon as it is ready, wherever it was generated from.
- **Archive:** Copy each new PDF to cloud storage.
- **Follow-up:** Update a CRM or a sheet when a contract or a quote is ready.

### How it works

1. **Workflow starts:** The node reads the documents already generated and remembers them. They never start the workflow. A wrong key fails the start.
2. **Every interval:** The node asks PDFMonkey for the documents with status `success` changed since the last check.
3. **The workflow runs** once per new document, oldest first, with the full document.
4. **Workflow stops:** The checks stop.

Only documents that succeed start the workflow. Documents of all your templates count, unless you choose some in **Template IDs**.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Your PDFMonkey secret key. |

To get the key: in the PDFMonkey dashboard, open the **API Key** page from the menu and copy the secret key. Save it as a Fusion secret.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Workspace ID | `workspaceId` | `string` | No | — | Only documents of this workspace. Get the ID with the `listWorkspaces` operation of the [PDFMonkey](/docs/pdfmonkey) node. |
| Template IDs | `templateIds` | `string` | No | — | Only documents of these templates, separated by commas. Empty: every template. |
| Limit | `limit` | `number` | No | `10` | Most documents sent to the workflow per check, from 1 to 100. The others are sent at the next check. |
| Check Every (minutes) | `intervalMinutes` | `number` | No | `5` | How often to look for new documents, from 1 to 1440 minutes. |

Each check is 1 request, and each new document 1 more. Checks do not count in the document quota of your plan.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new document (see below). |
| `error` | `object` | Checks started failing, as `{ name, message, status }`. It is sent once per outage, not at every check; the next successful check ends the outage. |

A wrong key or bad settings are shown as a start error of the workflow.

### Output Example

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
  "meta": { "orderId": "A12" },
  "created_at": "2026-12-30T18:08:09.249+01:00",
  "updated_at": "2026-12-30T18:08:10.836+01:00"
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the document. Use it with the **PDFMonkey** node (`getDocument`, `deleteDocument`). |
| `document_template_id` | The template used. |
| `download_url` | Link of the file. It works for 1 hour; `getDocument` gives a new one. |
| `payload`, `meta` | The data the document was made with, as objects. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a PDFMonkey document is ready
```

| Node | Settings |
|------|----------|
| **PDFMonkey Trigger** | **API Key**: your key, **Check Every (minutes)**: `1` |
| **Log** | — |

Start the workflow, then generate a document in PDFMonkey or with the **PDFMonkey** node. Within a minute, the **Log** node shows the document and its `download_url`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not put it in exported workflows.

- The node only calls `https://api.pdfmonkey.io`.
- No public address is opened: the node only sends requests to PDFMonkey.
- The key is replaced by `[REDACTED]` if PDFMonkey sends it back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `PDFMonkey API Error: 401 Unauthorized …` when the workflow starts
- **Cause:** The key is wrong or was rotated.
- **Solution:** Copy the key again from the **API Key** page of the dashboard.

#### The workflow does not start for a document
- **Cause:** The document was generated before the workflow started, it failed, or it is from a template that is not in **Template IDs**.
- **Solution:** Generate a new document while the workflow runs, and check **Template IDs**. Wait for the next check.

#### `PDFMonkey Trigger: could not check for new documents: …`
- **Cause:** PDFMonkey could not be reached, or refused the request.
- **Solution:** Read the message. The node tries again at the next check, and documents made meanwhile are not lost.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [PDFMonkey](/docs/pdfmonkey) - Generate, read and delete documents
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
