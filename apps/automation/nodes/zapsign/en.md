---
node_id: "zapsign"
title: "ZapSign"
description: "Send documents for electronic signature with ZapSign, from a PDF, a DOCX, markdown text or a template, and read, list, cancel or delete them."
category: "storage-files"
subcategory: "files-documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - zapsign
  - signature
  - e-signature
  - contract
  - document
related_nodes:
  - zapsign-trigger
  - manual-trigger
  - log
  - http-request
---

<!-- SECTION: header -->
# ZapSign

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Send contracts and other documents for electronic signature with [ZapSign](https://zapsign.co): create the document from a PDF, a DOCX, markdown text or one of your templates, and get a signing link for each signer. The node needs the API token of your ZapSign account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Choose who signs, give the file, and the node creates the document in ZapSign. Each signer gets a `sign_url` in the output: send it yourself, or let ZapSign email it.

### Key Features

- **Create from a file:** A public link to a PDF or DOCX, the file as base64, or markdown text that ZapSign turns into a PDF
- **Create from a template:** Fill the variables of a DOCX template, such as `{{FULL NAME}}`
- **Follow and manage documents:** Read a document with its signers and files, list documents with filters, cancel or delete one
- **Change who signs:** Add or remove a signer of a document that is not signed yet
- **Test for free:** The **sandbox** environment works without a paid plan, without legal validity
- **Any other endpoint:** **Make an API Call** reaches every ZapSign endpoint, with your token already added

### Use Cases

- Send a contract to each new customer and save the signed PDF when it comes back
- Make an employment contract from a template with the data of a form
- Cancel the documents that nobody signed after a deadline
- Add a second signer when a deal needs a manager's approval

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API token: see [Get the API Token](#get-the-api-token).
2. Drag a **Manual Trigger**, a **ZapSign** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **ZapSign**, paste the token in **API Token** and choose the **Environment** of your account (`sandbox` for a test account).
4. Keep **Operation** `createDocumentFromUpload`. Type a **Document Name**, choose **File Source** `markdownText`, type a short text in **File**, and add one signer with a **Name** in **Signers**.
5. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the document, with `"status": "pending"` and the `sign_url` of the signer. Open it to sign.

### Get the API Token

1. Create an account on [zapsign.co](https://zapsign.co), or a free test account on [sandbox.app.zapsign.com.br](https://sandbox.app.zapsign.com.br).
2. Open **Settings** > **Integrations** > **API ZapSign**.
3. Turn on **API ZapSign**. The **Access token** appears below.
4. Copy it, and save it as a Fusion secret. Choose the secret in **API Token** with **Expression**.

A token works only in its own environment: a sandbox token in **Environment** `production` gives `403 API token not found`. The production API needs a ZapSign API plan; the sandbox is free and its documents have no legal validity. See [ZapSign plans](https://zapsign.co/plans-and-prices).

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `createDocumentFromUpload` | Create a Document via Upload | Creates a document from a file, with its signers | Document Name, File Source, File, Signers, Language, Folder Path, External ID, Disable Signer Emails, More Fields (JSON) |
| `createDocumentFromTemplate` | Create a Document via Template | Creates a document from a DOCX template and your values | Template ID, Replacements, Signer Name, Signer Email, Signer Phone, Send Automatic Email / WhatsApp, Language, Folder Path, External ID, Disable Signer Emails, More Fields (JSON) |
| `getDocument` | — | Returns a document, its signers and its files | Document Token |
| `listDocuments` | — | Returns documents, with filters | Status, Folder Path, Deleted Documents, Signer Email, Created From, Created To, Order, Include Signers, Page |
| `cancelDocument` | — | Stops a document from being signed | Document Token, Reason, Notify Signers |
| `deleteDocument` | — | Moves a document to the trash | Document Token |
| `addSigner` | — | Adds a signer to a document | Document Token, Signer Name, Signer Email, Signer Phone, Authentication, Send Automatic Email / WhatsApp |
| `removeSigner` | — | Removes a signer who has not signed | Signer Token |
| `listTemplates` | — | Returns your templates | Page |
| `getTemplate` | — | Returns a template and its variables | Template ID |
| `makeApiCall` | Make an API Call | Calls any ZapSign endpoint | URL, Method, Headers, Query String, Body |

To start a workflow when a document is created, signed, deleted or refused, use the [ZapSign Trigger](/docs/zapsign-trigger) (**Watch Document Created / Signed / Deleted** in Make).

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Token | `apiKey` | `string` | ✅ Yes | — | Your ZapSign access token |
| Environment | `environment` | `string` | ✅ Yes | `production` | `production` (legal validity, needs an API plan) or `sandbox` (free test account) |
| Operation | `operation` | `string` | ✅ Yes | `createDocumentFromUpload` | One of the [operations](#operations) |
| Document Name | `name` | `string` | With `createDocumentFromUpload` | — | Name shown to the signers |
| File Source | `fileSource` | `string` | — | `pdfUrl` | `pdfUrl`, `docxUrl`, `pdfBase64`, `docxBase64` or `markdownText` |
| File | `fileContent` | `string` | With `createDocumentFromUpload` | — | A public link to the file (up to 10 MB), the file as base64, or the markdown text |
| Signers | `signers` | `array` | With `createDocumentFromUpload` | — | One row per signer: **Name** (required), **Email**, **Phone Country Code**, **Phone Number**, **Authentication**, **Send Automatic Email**, **Send Automatic WhatsApp** |
| Template ID | `templateId` | `string` | With `createDocumentFromTemplate`, `getTemplate` | — | Token of the template, from `listTemplates` |
| Replacements | `replacements` | `array` | — | — | One row per variable: **Variable** as written in the template, such as `{{FULL NAME}}`, and its **Value** |
| Document Token | `documentToken` | `string` | With `getDocument`, `cancelDocument`, `deleteDocument`, `addSigner` | — | The `token` of a document |
| Signer Name | `signerName` | `string` | With `createDocumentFromTemplate`, `addSigner` | — | Full name of the signer |
| Signer Email | `signerEmail` | `string` | — | — | Email of the signer. In `listDocuments`: only documents of this signer |
| Signer Phone Country Code | `signerPhoneCountry` | `string` | — | — | Such as `212`, `55` or `1` |
| Signer Phone Number | `signerPhoneNumber` | `string` | — | — | Phone number of the signer |
| Authentication | `authMode` | `string` | — | `assinaturaTela` | How the signer proves who they are, see [Authentication](#authentication) |
| Send Automatic Email | `sendAutomaticEmail` | `boolean` | — | `false` | ZapSign emails the signing link. Needs an email |
| Send Automatic WhatsApp | `sendAutomaticWhatsapp` | `boolean` | — | `false` | ZapSign sends the link by WhatsApp, with paid credits. Needs a phone number |
| Signer Token | `signerToken` | `string` | With `removeSigner` | — | `signers[].token` of the document |
| Language | `lang` | `string` | — | `pt-br` | Language of the signing page: `pt-br`, `en`, `es` or `fr` |
| Folder Path | `folderPath` | `string` | — | `/` | Folder of the document, such as `/clients/2026`. In `listDocuments`: only this folder |
| External ID | `externalId` | `string` | — | — | Your own ID, returned with the document |
| Disable Signer Emails | `disableSignerEmails` | `boolean` | — | `false` | ZapSign sends no emails to the signers about this document |
| More Fields (JSON) | `moreFields` | `string` | — | — | Other fields of the ZapSign API, such as `{"date_limit_to_sign": "2027-01-31T00:00:00Z"}` |
| Reason | `rejectedReason` | `string` | With `cancelDocument` | — | Shown in the document details |
| Notify Signers | `notifySigner` | `boolean` | — | `false` | The signers get an email about the cancellation |
| Status | `status` | `string` | — | `any` | `pending`, `signed` or `refused` |
| Deleted Documents | `deleted` | `boolean` | — | `false` | List the documents in the trash instead |
| Created From / Created To | `createdFrom`, `createdTo` | `string` | — | — | Dates such as `2026-12-01` |
| Order | `sortOrder` | `string` | — | `desc` | `desc`: newest first. `asc`: oldest first |
| Include Signers | `includeSigners` | `boolean` | — | `false` | Each listed document comes with its signers |
| Page | `page` | `number` | — | `1` | Page to read |
| URL | `url` | `string` | With `makeApiCall` | — | Path such as `/api/v1/docs/`. The host follows **Environment** |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The token is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### Authentication

| `authMode` | The signer… |
|------------|-------------|
| `assinaturaTela` | draws a signature on the screen (default) |
| `tokenEmail` | types a code sent by email |
| `assinaturaTela-tokenEmail` | draws a signature and types a code sent by email |
| `tokenSms` | types a code sent by SMS |
| `assinaturaTela-tokenSms` | draws a signature and types a code sent by SMS |
| `tokenWhatsapp` | types a code sent by WhatsApp |
| `assinaturaTela-tokenWhatsapp` | draws a signature and types a code sent by WhatsApp |

### Document Status

| `status` | Meaning |
|----------|---------|
| `pending` | Waiting for signatures |
| `signed` | Everyone has signed. `signed_file` is the signed PDF |
| `recusado` | Refused by a signer, or canceled with `cancelDocument`. `rejected_reason` says why |

`deleted` is `true` for a document in the trash.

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
| `error` | `Error` | A missing field, a wrong token, or a call refused by ZapSign |

### Output Structure

**`createDocumentFromUpload`, `createDocumentFromTemplate` and `getDocument`**

```json
{
  "token": "0d269860-a4f4-437a-adf2-f117e61c9408",
  "open_id": 1,
  "name": "Contract 123",
  "status": "pending",
  "folder_path": "/clients/2026/",
  "external_id": "A12",
  "lang": "en",
  "original_file": "https://zapsign.s3.amazonaws.com/.../original.pdf?...",
  "signed_file": null,
  "deleted": false,
  "rejected_reason": null,
  "created_at": "2026-12-30T21:39:02.606588Z",
  "last_update_at": "2026-12-30T21:39:02.606600Z",
  "signers": [
    {
      "token": "e23b8e35-0fa1-46b8-b74f-c26e71de54e4",
      "name": "Jane Doe",
      "email": "jane@example.com",
      "status": "new",
      "sign_url": "https://app.zapsign.co/verificar/e23b8e35-0fa1-46b8-b74f-c26e71de54e4",
      "auth_mode": "assinaturaTela",
      "times_viewed": 0,
      "signed_at": null
    }
  ],
  "answers": []
}
```

| Field | Description |
|-------|-------------|
| `token` | Token of the document, for the other operations and the trigger |
| `status` | See [Document Status](#document-status) |
| `original_file`, `signed_file` | Links of the files. They work for 60 minutes; **Get a Document** gives new ones |
| `signers[].sign_url` | The signing link of each signer |
| `signers[].token` | Token of the signer, for `removeSigner` |
| `signers[].status` | `new`, `link-opened` or `signed` |
| `answers` | For a template, the values given to its variables |

**`listDocuments` and `listTemplates`**

```json
{
  "documents": [
    { "token": "0d269860-a4f4-437a-adf2-f117e61c9408", "name": "Contract 123", "status": "pending", "created_at": "2026-12-30T21:39:02.606588Z" }
  ],
  "count": 1,
  "total": 31,
  "hasMore": true
}
```

`count` is the number on this page, `total` the number in all pages. With `hasMore` `true`, read the next **Page**. `listTemplates` returns `templates` instead of `documents`.

**`cancelDocument`**

```json
{ "token": "0d269860-a4f4-437a-adf2-f117e61c9408", "canceled": true, "message": "Documento cancelado com sucesso. …" }
```

**`deleteDocument`**: the document, with `"deleted": true` and `deleted_at`. ZapSign keeps it in the trash, and **Get a Document** still reads it.

**`addSigner`**: the new signer, with its `token` and `sign_url`.

**`removeSigner`**

```json
{ "signerToken": "e23b8e35-0fa1-46b8-b74f-c26e71de54e4", "removed": true, "message": "Signatário removido com sucesso." }
```

**`getTemplate`**: the template, with `inputs[].variable` for each variable, such as `{{FULL NAME}}`.

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "content-type": "application/json" },
  "body": { "count": 2, "next": null, "previous": null, "results": [] }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: A Contract from a PDF Link

| Field | Value |
|-------|-------|
| Operation | `createDocumentFromUpload` |
| Document Name | `Contract ` and the customer name, with **Expression** |
| File Source | `pdfUrl` |
| File | the public link of the PDF |
| Signers | one row: **Name** and **Email** of the customer, **Send Automatic Email** on |

### Example: A Contract from a Template

| Field | Value |
|-------|-------|
| Operation | `createDocumentFromTemplate` |
| Template ID | the token of your template |
| Replacements | `{{FULL NAME}}` → the customer name, `{{TOTAL}}` → the amount |
| Signer Name | the customer name |

Run `getTemplate` first to see the variables of the template.

### Example: Cancel a Document

| Field | Value |
|-------|-------|
| Operation | `cancelDocument` |
| Document Token | the `token` of the document |
| Reason | `Offer expired` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a document for signature
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **ZapSign** | **API Token**: your token, **Environment**: your account, **Operation** `createDocumentFromUpload`, **File Source** `markdownText`, **File**: your text, **Signers**: one row with a **Name** |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the document and the `sign_url` of the signer.

### Common Patterns

- **Contract per deal:** CRM or form → ZapSign (`createDocumentFromTemplate`) → email with the `sign_url`
- **Signed file to storage:** [ZapSign Trigger](/docs/zapsign-trigger) (`doc_signed`) → HTTP Request (download `signed_file`) → cloud storage
- **Clean up:** Schedule → ZapSign (`listDocuments`, `pending`) → ZapSign (`cancelDocument`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `403 API token not found …`

**Cause:** The token is wrong, the API is turned off in ZapSign, or **Environment** does not match the token.

**Solution:** In **Settings** > **Integrations** > **API ZapSign**, check that the API is on and copy the token again. Use `sandbox` for a token of sandbox.app.zapsign.com.br.

#### `402 …` in production

**Cause:** The production API needs a ZapSign API plan.

**Solution:** Subscribe to an API plan, or test with **Environment** `sandbox`.

#### `400 Erro para baixar o seu arquivo …`

**Cause:** ZapSign could not download the file at the link in **File**.

**Solution:** Use a public link that opens the file without a login, up to 10 MB.

#### A deleted document comes back after a cancel

**Cause:** ZapSign finishes a cancel in the background, a few seconds after `cancelDocument` returns. A `deleteDocument` sent right after it can be undone when the cancel finishes.

**Solution:** Wait a few seconds between `cancelDocument` and `deleteDocument` on the same document, for example with a [Delay](/docs/delay) node. To only remove a document, `deleteDocument` alone is enough.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Token** is empty | Paste your token. See [Get the API Token](#get-the-api-token) |
| `'signers' needs at least one signer with a name.` | **Signers** is empty | Add a row with a **Name** |
| `'signers[0]' needs an email when Send Automatic Email is on.` | A signer has no email | Add the email, or turn **Send Automatic Email** off |
| `'fileContent' must be a public http(s) link to the file.` | **File Source** is a link but **File** is not | Paste the link, or choose another **File Source** |
| `'documentToken' must be a token …` | **Document Token** is not a token | Paste only the token, such as `0d269860-a4f4-437a-adf2-f117e61c9408` |
| `ZapSign API Error: 404 No Doc matches the given query.` | No document has this token in your account | Check the token and the **Environment** |
| `ZapSign API Error: 404 No Template matches the given query.` | No template has this token in your account | Check the **Template ID** |
| `ZapSign API Error: 400 Folder not found at the folder_path …` | `listDocuments` with a **Folder Path** that has no document yet | Check the path. ZapSign makes a folder when the first document is saved in it |
| `ZapSign API Error: 403 Não se pode cancelar um documento que ja foi cancelado/recusado.` | The document was already canceled or refused | Nothing to do |
| `'url' must be a path under https://api.zapsign.com.br/api/v1 …` | **URL** points to another site | Type only the path, such as `/api/v1/docs/` |
| `ZapSign network error: …` | The server running Fusion cannot reach ZapSign | Try again later |

ZapSign writes many messages in Portuguese; the node shows them as they are.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ZapSign Trigger](/docs/zapsign-trigger) - Start a workflow when a document is created, signed, deleted or refused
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
