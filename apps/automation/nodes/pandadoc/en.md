---
node_id: "pandadoc"
title: "PandaDoc"
description: "Create PandaDoc documents from a template or a PDF, send them for e-signature, track their status, download the signed PDF, make signing links, and manage templates and contacts."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - pandadoc
  - e-signature
  - documents
  - contracts
  - proposals
related_nodes:
  - pandadoc-trigger
  - docu-sign
---

<!-- SECTION: overview -->
# PandaDoc

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **PandaDoc** documents from a workflow: create a document from a template or a PDF, fill its variables and fields, send it for e-signature, follow its status, download the signed PDF, and manage templates and contacts. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Contracts from your CRM:** When a deal is won, create the contract from a template with the client's data and send it for signature.
- **Embedded signing:** Create a signing link and show it in your own app, without sending any email.
- **Archiving:** Download the signed PDF and store it with the customer record.
- **Reporting:** List the documents completed this month, or still waiting for a signature.

### Operations

| Operation | PandaDoc endpoint | What it does |
|-----------|-------------------|--------------|
| `listDocuments` | `GET /documents` | Documents with filters (status, template, folder, tag, dates), sorted and paged. |
| `getDocumentStatus` | `GET /documents/{id}` | Status and basic data of one document. |
| `getDocumentDetails` | `GET /documents/{id}/details` | Full details: recipients, fields, variables, pricing, metadata. |
| `createFromTemplate` | `POST /documents` | Creates a draft from a template, with recipients, variables, fields, metadata and tags. |
| `createFromPdfUrl` | `POST /documents` | Creates a draft from a public PDF link. |
| `sendDocument` | `POST /documents/{id}/send` | Sends a draft to its recipients for signature. |
| `downloadDocument` | `GET /documents/{id}/download` | The PDF of the document, as base64. Completed documents use the protected download. |
| `createSigningLink` | `POST /documents/{id}/session` | A link where one recipient can sign, valid for a set time. |
| `deleteDocument` | `DELETE /documents/{id}` | Deletes a document. |
| `listTemplates` | `GET /templates` | Templates, with search, folder and paging. |
| `getTemplateDetails` | `GET /templates/{id}/details` | Roles, variables and fields of a template, to know what to fill. |
| `listContacts` | `GET /contacts` | Contacts, optionally the one with an exact email. |
| `createContact` | `POST /contacts` | Creates a contact. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | PandaDoc API key, sent as `Authorization: API-Key <key>`. |

To get the key: in PandaDoc, open **Settings → Dev Center → API keys**. The **sandbox key** is free on every plan, the free trial included: it allows 10 requests a minute per endpoint, and the sender and recipients must use your company's email domain. Production calls need a plan with API access.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listDocuments` | One of the operations above. |
| `documentId` | `string` | getDocumentStatus, getDocumentDetails, sendDocument, downloadDocument, createSigningLink, deleteDocument | | ID of the document: `id` in the output of a create or list operation, or `documentId` in the output of the **PandaDoc Trigger**. |
| `templateId` | `string` | createFromTemplate, getTemplateDetails, listDocuments | | ID of the template: `id` in `listTemplates`, or the ID in the template's address (`app.pandadoc.com/a/#/templates/<ID>/content`). For `listDocuments`: only documents made from it. |
| `name` | `string` | createFromTemplate, createFromPdfUrl | | Name of the new document. Required from a PDF; empty from a template means the template's name. |
| `pdfUrl` | `string` | createFromPdfUrl | | Public `https://` link to the PDF, downloadable without login. |
| `parseFormFields` | `boolean` | createFromPdfUrl | `false` | Turn the PDF's form fields into PandaDoc fields. |
| `recipients` | `object[]` | createFromTemplate, createFromPdfUrl | | People who receive the document (at least one from a template). Each: `email` (required), `first_name`, `last_name`, `role` (the template role, e.g. `Client`), `signing_order`. |
| `tokens` | `object` | createFromTemplate, createFromPdfUrl | | Template variables by name, e.g. `{"Client.Company": "Acme"}`. |
| `fields` | `object` | createFromTemplate, createFromPdfUrl | | Field values by field name, e.g. `{"Company": "Acme", "Agree": true}`. |
| `metadata` | `object` | createFromTemplate, createFromPdfUrl | | Your own data kept with the document and sent back by the trigger, e.g. `{"deal_id": "D-42"}`. |
| `tags` | `string[]` | createFromTemplate, createFromPdfUrl | | Tags shown in PandaDoc and usable as a list filter. |
| `folderId` | `string` | createFromTemplate, createFromPdfUrl, listDocuments, listTemplates | | Folder to create in, or to list from. |
| `subject` | `string` | sendDocument | | Subject of the email sent to the recipients. |
| `message` | `string` | sendDocument | | Message of that email. |
| `silent` | `boolean` | sendDocument | `false` | Send without emails or reminders, e.g. when recipients sign through a signing link. |
| `waitSeconds` | `number` | sendDocument, downloadDocument | `30` | How long to wait for a document that is not ready yet, from 0 to 120 s. A new document needs a few seconds before it can be sent, and a PDF can take time to build. |
| `recipientEmail` | `string` | createSigningLink, listContacts | | createSigningLink: email of the recipient who signs (the document must be sent first). listContacts: only this exact email. |
| `linkLifetime` | `number` | createSigningLink | `3600` | How long the signing link works, in seconds (60 to 31536000). |
| `search` | `string` | listDocuments, listTemplates | | Only names (or document reference numbers) containing this text. |
| `status` | `enum` | listDocuments | `any` | Only documents in this status, e.g. `document.completed`, `document.sent`, `document.draft`. |
| `tag` | `string` | listDocuments | | Only documents with this tag. |
| `createdFrom`, `createdTo` | `string` | listDocuments | | Only documents created in this period, as ISO 8601 dates, e.g. `2026-01-01T00:00:00Z`. |
| `modifiedFrom` | `string` | listDocuments | | Only documents changed after this date. |
| `orderBy` | `enum` | listDocuments | `-date_status_changed` | Sort order; a leading `-` means newest first. Also `date_created`, `date_modified`, `date_completed`, `name`. |
| `count` | `number` | listDocuments, listTemplates | `50` | Results per page, from 1 to 100. |
| `page` | `number` | listDocuments, listTemplates | `1` | Page to return. |
| `contactEmail` | `string` | createContact | | Email of the contact (required). |
| `firstName`, `lastName`, `company`, `jobTitle`, `phone` | `string` | createContact | | Details of the contact. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for each PandaDoc answer, from 1000 to 300000 ms. |

### Rate limits

The sandbox key allows **10 requests a minute per endpoint**; production keys allow more, depending on the plan. A `429` answer is not retried automatically: the error message says how long to wait.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.documentId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of PandaDoc, or the result described below. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from PandaDoc, when there is one). |

### Output Examples

#### createFromTemplate

```json
{
  "id": "BhVzRcxH9Z2LgfPPGXFUBa",
  "name": "Service agreement - Acme",
  "status": "document.uploaded",
  "date_created": "2026-12-31T09:30:00.000Z",
  "uuid": "BhVzRcxH9Z2LgfPPGXFUBa"
}
```

The document starts as `document.uploaded` and becomes `document.draft` a few seconds later; `sendDocument` waits for it (see `waitSeconds`).

#### downloadDocument

```json
{
  "documentId": "BhVzRcxH9Z2LgfPPGXFUBa",
  "status": "document.completed",
  "fileName": "Service agreement - Acme.pdf",
  "mimeType": "application/pdf",
  "size": 48213,
  "base64": "JVBERi0xLjQK..."
}
```

#### createSigningLink

```json
{
  "sessionId": "QYCPtavst3DqqBK72ZRtbF",
  "url": "https://app.pandadoc.com/s/QYCPtavst3DqqBK72ZRtbF",
  "expiresAt": "2026-12-31T10:30:00.000Z"
}
```

#### listDocuments, listTemplates, listContacts

`{ "documents": [...], "count": 2 }`, `{ "templates": [...], "count": 5 }` and `{ "contacts": [...], "count": 1 }`. `deleteDocument` returns `{ "documentId": "...", "deleted": true }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your PandaDoc documents
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **PandaDoc:** Lists the documents.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Create a contract from a template

```json
{
  "apiKey": "{{ secrets.PANDADOC_API_KEY }}",
  "operation": "createFromTemplate",
  "templateId": "kdk5rUayVDX9SWzNMJ5mJX",
  "name": "Service agreement - {{ input.company }}",
  "recipients": [{ "email": "{{ input.email }}", "first_name": "{{ input.firstName }}", "role": "Client" }],
  "tokens": { "Client.Company": "{{ input.company }}" },
  "metadata": { "deal_id": "{{ input.dealId }}" }
}
```

Then send it with `sendDocument` and the returned `id`. Use `getTemplateDetails` first to see the template's roles, variables and fields.

#### Documents signed this month

```json
{
  "apiKey": "{{ secrets.PANDADOC_API_KEY }}",
  "operation": "listDocuments",
  "status": "document.completed",
  "modifiedFrom": "2026-12-01T00:00:00Z"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only calls `https://api.pandadoc.com`, and never follows a redirect, so the key cannot be sent anywhere else.
- Document, template and folder IDs are checked before the request is built, so a value can never change the endpoint that is called.
- The key is never logged and is replaced by `[REDACTED]` if PandaDoc sends it back in an error.
- A create is never retried automatically, so a lost answer cannot create the same document twice.
- Signing links let anyone who has them sign as that recipient: give them only to that person, and keep `linkLifetime` short.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `PandaDoc error [401]: ... Check that the API key is valid ...`
- **Cause:** The key is wrong or was revoked, or its user left the workspace.
- **Solution:** Create a new key in **Settings → Dev Center → API keys** and update the secret.

#### `PandaDoc error [403]: ... With a sandbox key, sender and recipients must use your company's email domain ...`
- **Cause:** A sandbox key was used with a recipient outside your email domain, or a production call was made without API access.
- **Solution:** Use recipients from your domain while testing, or a production key.

#### `PandaDoc error [409]: ... The document is still being processed ...`
- **Cause:** The document was just created and is not a draft yet.
- **Solution:** Raise `waitSeconds`, or run `sendDocument` again a few seconds later.

#### `PandaDoc error [409]: The document is document.sent ...`
- **Cause:** Only a draft can be sent.
- **Solution:** Check the status with `getDocumentStatus`.

#### `PandaDoc error: the PDF of document ... is not ready yet.`
- **Cause:** PandaDoc is still building the PDF.
- **Solution:** Raise `waitSeconds` or run again later.

#### `PandaDoc error: the file is ... MB; the node returns files up to 25 MB.`
- **Cause:** The PDF is too large to return as base64.
- **Solution:** Use the document's link in PandaDoc instead.

#### `PandaDoc error [429]: ...`
- **Cause:** Too many requests (10 a minute per endpoint with the sandbox key).
- **Solution:** Wait for the time given in the message, and space out runs.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
