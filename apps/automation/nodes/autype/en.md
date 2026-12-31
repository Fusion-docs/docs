---
node_id: "autype"
title: "Autype"
description: "Create PDF, DOCX and ODT documents from Markdown or JSON, and edit or merge PDF files with Autype."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - autype
  - pdf
  - docx
  - documents
  - templates
related_nodes:
  - pdfmonkey
  - apitemplate
  - i-love-pdf
---

<!-- SECTION: overview -->
# Autype

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create documents and work on PDF files with **Autype**: render a **PDF, DOCX or ODT** from Markdown or JSON, make one document per row of data, merge, split, protect or fill PDF files, fill in DOCX templates, and classify a document with AI. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Invoices and reports:** Turn data or the answer of an AI agent into a clean PDF.
- **Templates:** Fill in a contract in DOCX with the name of the customer.
- **PDF tools:** Merge several files, add a watermark, then protect the result with a password.
- **Sorting:** Detect if a received file is an invoice or a contract, and route it.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `render` | `markdown` (default), `json`, `document`, `validateMarkdown`, `validateJson`, `getJob`, `getAll`, `download` |
| `bulkRender` | `create`, `getJob`, `download` |
| `pdf` | `merge`, `split`, `rotate`, `pages`, `watermark`, `metadata`, `protect`, `unlock`, `compress`, `toImage`, `getFormFields`, `fillForm` |
| `office` | `replacePlaceholders` |
| `lens` | `classify` |
| `toolJob` | `get`, `getAll` |
| `file` | `upload`, `get`, `getAll`, `download`, `delete` |
| `image` | `upload`, `getAll`, `delete` |
| `document` | `getAll`, `get`, `create`, `getVariables` |
| `project` | `getAll`, `create` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Autype API key (starts with `ak_`), sent as `X-API-Key`. In Autype: **Settings → API Keys**. |

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `render`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `renderOperation`, `pdfOperation`. |

### Render

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `content` | markdown, validateMarkdown | Yes | Text in Autype Markdown. Write the variables as `${name}`. |
| `configJson` | json, validateJson | Yes | Autype document in JSON, with `document` and `sections`. |
| `documentId` | document | Yes | Document of your Autype workspace. |
| `format` | markdown, document | No | `pdf` (default), `docx` or `odt`. For `json`, it is set in the JSON. |
| `pageSize`, `orientation`, `title` | markdown | No | `A4` (default), `portrait` (default), and the title of the document. |
| `variablesJson` | markdown, document | No | Values of the variables, e.g. `{"name": "John Smith"}`. |
| `defaultsJson` | markdown | No | Default styles (Autype `defaults` object). |
| `strict` | markdown, json, validate | No | Also check anchors, references, citations and abbreviations. |
| `jobId` | getJob, download | Yes | Job given by a render. |

For `bulkRender` → `create`: `documentId`, `itemsJson` (one object of variables per document) and `format`. The result is a ZIP file.

### Files

The PDF, office and lens tools work on a **file ID**: send the file with file → `upload`, then use the `id` of the answer. A tool also gives an `outputFileId`, which can be used in the next tool. Autype deletes these files after **60 minutes**.

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `fileName`, `fileContent` | file and image upload | Yes | Name with extension, and content in base64 (up to 50 MB). |
| `mimeType` | file and image upload | No | Found from the name when empty. |
| `fileId` | pdf (except merge), office, lens, file | Yes | File to work on. |
| `fileIds` | pdf merge | Yes | 2 to 20 PDF files, in order, separated by commas. |

### PDF Tools

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `pages` | split, rotate, pages, watermark, toImage | Yes, except watermark and toImage | Pages separated by commas, e.g. `1,3-5,8-`. For `split`, each part gives one file. |
| `pagesMode` | pages | No | `keep` (default) or `remove`. |
| `angle` | rotate | No | `90` (default), `180` or `270`. |
| `watermarkText` | watermark | Yes | Also `fontSize`, `opacity` (0 to 1), `rotation` and `color`, all optional. |
| `password` | protect, unlock | Yes to unlock | Password to open the PDF. To protect, `password` or `ownerPassword` is needed. |
| `level` | compress | No | `medium` (default), `low` or `high`. |
| `imageFormat`, `dpi` | toImage | No | `png` (default) or `jpeg`, and 72 to 600 DPI. |
| `fieldsJson` | fillForm | Yes | Values by field name. Read the names with `getFormFields`. |
| `flatten` | fillForm | No | On: the form cannot be changed anymore. |

### Office and Lens

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `variablesJson` | replacePlaceholders | Yes | Values of the placeholders of the DOCX or ODT file. |
| `templateFormat` | replacePlaceholders | No | `docx` (default) or `odt`. Choose the same format as the template. |
| `categories` | classify | Yes | 2 to 50 names separated by commas, e.g. `invoice,contract,other`. |

### Workspace

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `projectId`, `title` | document create | Yes | Project of the document, and its title. `contentJson` and `description` are optional. |
| `documentId` | document get, getVariables | Yes | Document to read. |
| `name` | project create | Yes | Name of the project. |

> The free plan of Autype does not allow new projects or documents. Without a paid plan, use render → `markdown` or `json`, which need no saved document.

### Result

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `waitForResult` | operations that start a job | On (default): wait for the end of the job, 5 minutes at most. Off: return the job at once. |
| `downloadFile` | operations that create a file | On: also return the file, in base64. Off by default. |
| `limit`, `page` | lists | Number of results, and page to read. |
| `statusFilter` | render getAll | `all` (default), `COMPLETED`, `FAILED`, `PENDING` or `PROCESSING`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, count?, total?, data }`. With `downloadFile`, `data.file` holds `{ fileName, mimeType, size, base64 }`. |
| `error` | `Error` | Missing field, failed job, or the Autype error, e.g. `Autype error (401): ...`. |

#### pdf → merge (shortened)

```json
{
  "success": true,
  "resource": "pdf",
  "operation": "merge",
  "data": {
    "id": "1cc1877b-0000-4000-8000-000000000001",
    "action": "pdf.merge",
    "status": "COMPLETED",
    "inputFileIds": [
      "516063c7-0000-4000-8000-000000000002",
      "516063c7-0000-4000-8000-000000000002"
    ],
    "outputFileId": "7c3abac8-0000-4000-8000-000000000003",
    "error": null,
    "usage": {
      "credits": 1,
      "durationMs": 221
    }
  }
}
```

#### lens → classify (shortened)

```json
{
  "success": true,
  "resource": "lens",
  "operation": "classify",
  "data": {
    "id": "1cc1877b-0000-4000-8000-000000000001",
    "action": "lens.classify",
    "status": "COMPLETED",
    "result": {
      "category": "invoice",
      "reasoning": "The document has an invoice number and a total.",
      "confidence": 0.98
    }
  }
}
```

#### render → download

```json
{
  "success": true,
  "resource": "render",
  "operation": "download",
  "data": {
    "fileName": "document.pdf",
    "mimeType": "application/pdf",
    "size": 18240,
    "base64": "JVBERi0xLjcK..."
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a PDF with Autype
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Autype Node:** Creates the PDF from the Markdown text.
3. **Log Node:** Displays the result.

### Example Configurations

#### Create a PDF from Markdown

```json
{
  "apiKey": "{{ secrets.AUTYPE_KEY }}",
  "resource": "render",
  "renderOperation": "markdown",
  "content": "# Hello ${name}\n\nThank you for your order.",
  "variablesJson": "{\"name\": \"John Smith\"}",
  "format": "pdf",
  "downloadFile": true
}
```

#### Merge two PDF files

```json
{
  "apiKey": "{{ secrets.AUTYPE_KEY }}",
  "resource": "pdf",
  "pdfOperation": "merge",
  "fileIds": "{{ input.firstId }},{{ input.secondId }}"
}
```

#### Fill in a DOCX template

```json
{
  "apiKey": "{{ secrets.AUTYPE_KEY }}",
  "resource": "office",
  "officeOperation": "replacePlaceholders",
  "fileId": "{{ input.data.id }}",
  "variablesJson": "{\"name\": \"John Smith\"}",
  "templateFormat": "docx",
  "downloadFile": true
}
```

#### Classify a document

```json
{
  "apiKey": "{{ secrets.AUTYPE_KEY }}",
  "resource": "lens",
  "lensOperation": "classify",
  "fileId": "{{ input.data.id }}",
  "categories": "invoice,contract,other"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The files are sent to Autype. Check that this is allowed before sending personal or confidential documents.
- Delete a file with file → `delete` when it is not needed anymore, instead of waiting 60 minutes.
- Keep the PDF passwords in **Secrets** too.
- Renders and tools **use credits**: about 1 credit for a render or a PDF tool, and 6 for `classify`. Avoid running them in loops, and use `validateMarkdown` or `validateJson` first, which are free.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Autype error (401)`
- **Cause:** Wrong or deleted API key.
- **Solution:** Create a new key in **Settings → API Keys**.

#### `Autype error (403): Project limit reached` or `Document limit reached`
- **Cause:** The Autype plan does not allow another project or document.
- **Solution:** Change the plan, or use render → `markdown` or `json`, which need no saved document.

#### `Autype error (404)`
- **Cause:** Wrong ID, or the file was deleted after 60 minutes.
- **Solution:** Upload the file again and use its new ID.

#### `Autype job failed: ...`
- **Cause:** Autype accepted the request but could not finish the job.
- **Solution:** Read the reason in the message. If it says that a service is unavailable, try again later.

#### `The job is still running after 5 minutes`
- **Cause:** The document is large, or Autype is busy.
- **Solution:** Read the job later with render → `getJob`, bulkRender → `getJob` or toolJob → `get`.

#### `data.file` is missing
- **Cause:** `downloadFile` is off, or `waitForResult` is off.
- **Solution:** Turn both on, or use the `download` operation.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
