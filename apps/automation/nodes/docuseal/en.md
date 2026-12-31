---
node_id: "docuseal"
title: "DocuSeal"
description: "Send documents for e-signature with DocuSeal, from a template, a PDF, a DOCX or HTML, and follow submissions, signers and templates."
category: "storage-files"
subcategory: "files-documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - docuseal
  - signature
  - e-signature
  - contract
  - document
related_nodes:
  - docuseal-trigger
  - manual-trigger
  - log
  - http-request
---

<!-- SECTION: header -->
# DocuSeal

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Send contracts and other documents for e-signature with [DocuSeal](https://www.docuseal.com): from one of your templates, or from a PDF, a DOCX or HTML made for this request. Each signer gets a signing link. The node needs the API key of your DocuSeal account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Choose who signs and what they sign, and the node creates a **submission** (a signature request) in DocuSeal. Each signer gets a signing link in `embed_src`: DocuSeal emails it, or you send it yourself.

### Key Features

- **From a template:** Send a template you made in DocuSeal, with field values filled in for each signer
- **From a file:** A PDF or DOCX as a link or base64, with `[[variables]]` filled in a DOCX
- **From HTML:** Write the document in HTML, with signature and text field tags
- **Follow and manage:** Read a submission, its signed documents and its signers; list, rename, archive or bring back submissions
- **Change a signer:** Fill fields, change the email, sign by API, or send the email again
- **Any server:** docuseal.com, docuseal.eu, or your own DocuSeal
- **Any other endpoint:** **Make an API Call** reaches every DocuSeal endpoint, with your key already added

### Use Cases

- Send a contract to each new customer, with their name and amount already filled
- Make an offer letter from a DOCX with `[[variables]]` and the data of a form
- Send a one-page agreement written in HTML, without making a template first
- Save the signed PDF of each completed submission to your storage

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API key: see [Get the API Key](#get-the-api-key).
2. Drag a **Manual Trigger**, a **DocuSeal** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **DocuSeal**, paste the key in **API Key**. Keep **Server** `global` for an account on docuseal.com.
4. Keep **Operation** `createSubmission`. Type the **Template ID** of a template (every new account has **Sample Document**: run `listTemplates` to see its `id`). Add one row in **Signers** with an **Email**, and turn off **Send Email** for a test.
5. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the submission `id` and the signer, with `"status": "awaiting"` and the signing link in `embed_src`. Open it to sign.

### Get the API Key

1. Create an account on [docuseal.com](https://docuseal.com/sign_up) (or [docuseal.eu](https://docuseal.eu) for the EU server).
2. Open **Settings** > **API**.
3. Copy the API key, and save it as a Fusion secret. Choose the secret in **API Key** with **Expression**.

A key works only on its own server: a docuseal.com key with **Server** `eu` gives `401 Not authenticated`. For your own DocuSeal, choose **Server** `custom` and type its API address, such as `https://sign.example.com/api`.

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `createSubmission` | Create Signature Request | Sends a template for signing | Template ID, Signers, Variables, [sending options](#sending-options) |
| `createSubmissionFromPdf` | Create Signature Request from PDF | Sends PDF files for signing | Documents or Documents (JSON), Signers, Flatten, Remove Text Tags, Merge Documents, Add Templates, Submission Name, sending options |
| `createSubmissionFromDocx` | Create Signature Request from DOCX | Sends DOCX files, with `[[variables]]` filled in | Documents or Documents (JSON), Variables, Signers, Merge Documents, Add Templates, Submission Name, sending options |
| `createSubmissionFromHtml` | Create Signature Request from HTML | Sends pages written in HTML | HTML Documents or Documents (JSON), Signers, Merge Documents, Add Templates, Submission Name, sending options |
| `getSubmission` | — | Returns a submission, its signers, events and documents | Submission ID |
| `listSubmissions` | — | Returns submissions, with filters | Template ID, Status, Search, Folder, Archived, Limit |
| `getSubmissionDocuments` | — | Returns the documents of a submission: signed when it is completed | Submission ID |
| `updateSubmission` | — | Renames, changes the expiry date, or brings back an archived submission | Submission ID, Submission Name, Expire At, Unarchive |
| `archiveSubmission` | — | Archives a submission | Submission ID |
| `updateSigner` | Update Signer | Changes a signer, fills fields, signs by API, or sends the email again | Signer ID, Email, Name, Phone, Field Values, Fields (JSON), Mark as Signed, Re-send Email / SMS, External ID, Metadata, 2FA, Reply To, Redirect URL, Email Subject / Body |
| `getSigner` | — | Returns a signer, with its field values and documents | Signer ID |
| `listSigners` | — | Returns signers, with filters | Submission ID, Search, External ID, Signed After / Before, Limit |
| `listTemplates` | — | Returns your templates | Search, External ID, Folder, Archived, Limit |
| `getTemplate` | — | Returns a template, its roles and its fields | Template ID |
| `makeApiCall` | Make an API Call | Calls any DocuSeal endpoint | URL, Method, Headers, Query String, Body |

To start a workflow when a document is signed, declined or completed, use the [DocuSeal Trigger](/docs/docuseal-trigger) (**Watch Signing Form Completed** and **Watch Submission Completed** in Make).

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your DocuSeal API key |
| Server | `server` | `string` | ✅ Yes | `global` | `global` (docuseal.com), `eu` (docuseal.eu) or `custom` (your own DocuSeal) |
| API URL | `baseUrl` | `string` | With `custom` | — | The API address of your DocuSeal, such as `https://sign.example.com/api` |
| Operation | `operation` | `string` | ✅ Yes | `createSubmission` | One of the [operations](#operations) |
| Template ID | `templateId` | `string` / `number` | With `createSubmission`, `getTemplate` | — | The `id` of a template, from `listTemplates` or the template's address in DocuSeal |
| Signers | `signers` | `array` | With the create operations | — | One row per signer, see [Signers](#signers) |
| Signers (JSON) | `signersJson` | `json` | — | — | All signers as JSON, used instead of the rows, such as `[{"role":"First Submitter","email":"jane@example.com"}]` |
| Variables (JSON) | `variables` | `json` | — | — | Values of the `[[variables]]` of a DOCX or a template, such as `{"client_name":"Acme"}` |
| Submission Name | `submissionName` | `string` | — | — | Name of the submission |
| Documents | `documents` | `array` | With `createSubmissionFromPdf` / `Docx` | — | One row per file: **Name**, **File** (a link or base64, required), **Position** |
| HTML Documents | `htmlDocuments` | `array` | With `createSubmissionFromHtml` | — | One row per page: **Name**, **HTML** (required), **HTML Header**, **HTML Footer**, **Page Size** (`Letter`, `Legal`, `Tabloid`, `Ledger`, `A0` to `A6`; `default`: DocuSeal's default), **Position** |
| Documents (JSON) | `documentsJson` | `json` | — | — | All documents as JSON, used instead of the rows. Use it to place fields on a PDF, see [Example: A PDF with a Signature Field](#example-a-pdf-with-a-signature-field) |
| Add Templates | `templateIds` | `string` | — | — | IDs of templates to add to the documents, separated by commas |
| Merge Documents | `mergeDocuments` | `boolean` | — | `false` | Merge all documents into one PDF |
| Flatten | `flatten` | `boolean` | — | `false` | Remove the PDF's own form fields |
| Remove Text Tags | `removeTags` | `boolean` | — | — | Remove `{{field}}` text tags from the PDF once DocuSeal has made fields from them. Empty: DocuSeal's default |
| Submission ID | `submissionId` | `string` / `number` | With the submission operations | — | The `id` of a submission. In `listSigners`: only its signers |
| Signer ID | `signerId` | `string` / `number` | With `updateSigner`, `getSigner` | — | The `id` of a signer, `submitters[].id` in a create output |
| Unarchive | `unarchive` | `boolean` | — | `false` | Bring an archived submission back |
| Limit | `limit` | `number` | — | `100` | Most items a list returns, from 1 to 1000. The node reads the pages for you |
| URL | `url` | `string` | With `makeApiCall` | — | A path such as `/templates`. The host follows **Server** |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The key is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### Signers

Each row of **Signers** is one person. **Email** or **Phone** is required.

| Field | Description |
|-------|-------------|
| **Role** | The role in the template or document, as named in the template, such as `First Submitter` in **Sample Document**. Not needed when there is one role |
| **Email**, **Name**, **Phone** | Who signs. Phone in E.164 format, such as `+212600000000` |
| **Values (JSON)** | Field values filled before signing, by field name, such as `{"Full Name":"Jane Doe"}` |
| **External ID** | Your own ID for this signer, such as a CRM contact ID. Returned in the outputs and the trigger |
| **Send Email** / **Send SMS** | For this signer only. Empty: the setting of the node |
| **Completed** | Sign for this signer at once, by API |
| **Require Email 2FA** / **Require Phone 2FA** | The signer types a code sent by email or SMS |
| **Redirect URL**, **Reply To** | The page after signing, and the Reply-To address of the emails |
| **Metadata (JSON)** | Extra data kept with the signer |
| **Fields (JSON)** | Field settings, such as `[{"name":"Total","default_value":"100","readonly":true}]` |

### Sending Options

Used by the four create operations.

| Field | Name | Default | Description |
|-------|------|---------|-------------|
| Send Email | `sendEmail` | `true` | DocuSeal emails each signer the signing link. Off: share `embed_src` yourself |
| Send SMS | `sendSms` | `false` | DocuSeal texts each signer with a phone |
| Signers Order | `order` | `default` | `preserved`: the next signer gets the email after the previous one signs. `random`: everyone at once. `default`: `preserved` |
| Email Subject / Email Body | `emailSubject`, `emailBody` | — | Your own email. The body must contain `{{submitter.link}}` |
| BCC Signed Documents To | `bccCompleted` | — | Email address that gets the signed documents |
| Reply To | `replyTo` | — | Reply-To address of the emails |
| Redirect URL | `completedRedirectUrl` | — | Page shown after signing |
| Expire At | `expireAt` | — | After this date nobody can sign, such as `2027-01-31` or `2027-01-31T18:00:00Z` |

### Field Tags in HTML and PDF

- **HTML:** put tags in the page, such as `<text-field name="Name" role="Signer"></text-field>` and `<signature-field name="Signature" role="Signer"></signature-field>`. Give each a size with `style`, such as `style="width:160px;height:80px"`.
- **PDF and DOCX:** write text tags in the document, such as `{{Signature;role=Signer;type=signature}}`. DocuSeal turns them into fields. Or place fields with **Documents (JSON)**.
- **DOCX variables:** write `[[client_name]]` in the document and give its value in **Variables (JSON)**.

### Submission and Signer Status

| `status` | Meaning |
|----------|---------|
| `pending` | A submission waiting for signatures |
| `awaiting` | A signer who has not signed yet |
| `sent`, `opened` | The signer got the email, or opened the form |
| `completed` | Signed (a signer), or everyone has signed (a submission) |
| `declined` | The signer declined. `decline_reason` says why |
| `expired` | **Expire At** has passed |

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
| `success` | `object` | The submission, signer, template, list, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong key, or a call refused by DocuSeal |

### Output Structure

**`createSubmission`**

```json
{
  "id": 15867537,
  "submitters": [
    {
      "id": 20642340,
      "submission_id": 15867537,
      "uuid": "8d6bf1c2-6ef1-40a3-b2b5-cd7f0b245c93",
      "email": "jane@example.com",
      "name": "Jane Doe",
      "phone": null,
      "role": "First Submitter",
      "status": "awaiting",
      "external_id": "crm-1",
      "metadata": {},
      "values": [{ "field": "Full Name", "value": "Jane Doe" }],
      "preferences": { "send_email": false, "send_sms": false },
      "sent_at": null,
      "opened_at": null,
      "completed_at": null,
      "declined_at": null,
      "embed_src": "https://docuseal.com/s/qRGrwyunLHXLV4"
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the submission, for the submission operations |
| `submitters[].id` | ID of each signer, for `updateSigner` and `getSigner` |
| `submitters[].embed_src` | The signing link of each signer |

**`createSubmissionFromPdf`, `createSubmissionFromDocx`, `createSubmissionFromHtml`, `getSubmission`**: the submission, with `id`, `name`, `status`, `submitters`, and for `getSubmission` also `template`, `submission_events`, `documents`, `audit_log_url` and `combined_document_url`.

**`getSubmissionDocuments`**

```json
{
  "id": 15867538,
  "documents": [{ "name": "agreement", "url": "https://docuseal.com/file/…/agreement.pdf" }]
}
```

**`updateSigner` and `getSigner`**: the signer, with `status`, `values` and `documents`.

**`listSubmissions`, `listSigners`, `listTemplates`**

```json
{ "submissions": [{ "id": 15867538, "status": "completed" }], "count": 1, "hasMore": false }
```

`listSigners` returns `signers` and `listTemplates` returns `templates`. With `hasMore` `true`, raise **Limit** or add filters.

**`archiveSubmission`**

```json
{ "id": 15867539, "archived": true, "archived_at": "2026-12-31T13:54:24.580Z" }
```

**`makeApiCall`**

```json
{ "statusCode": 200, "headers": { "content-type": "application/json; charset=utf-8" }, "body": { "data": [], "pagination": { "count": 0, "next": null, "prev": null } } }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: A Template with Filled Fields

| Field | Value |
|-------|-------|
| Operation | `createSubmission` |
| Template ID | the `id` of your template |
| Signers | one row: **Role** of the template, such as `First Submitter`, **Email** of the customer, **Values (JSON)** `{"Full Name": "…"}` with **Expression** |

### Example: A PDF with a Signature Field

| Field | Value |
|-------|-------|
| Operation | `createSubmissionFromPdf` |
| Documents (JSON) | `[{"name":"contract","file":"https://example.com/contract.pdf","fields":[{"name":"Signature","type":"signature","role":"Signer","areas":[{"x":0.1,"y":0.8,"w":0.3,"h":0.06,"page":1}]}]}]` |
| Signers | one row: **Role** `Signer`, **Email** |

`x`, `y`, `w` and `h` are parts of the page width and height, from `0` to `1`. Pages start at `1`.

### Example: A DOCX with Variables

| Field | Value |
|-------|-------|
| Operation | `createSubmissionFromDocx` |
| Documents | one row: **Name** `offer.docx`, **File**: the link or base64 of the DOCX |
| Variables (JSON) | `{"client_name": "Acme", "total": "100 USD"}` |

The DOCX has `[[client_name]]` and `[[total]]`, and a tag such as `{{Signature;role=Signer;type=signature}}`.

### Example: Sign by API, then Get the Signed PDF

1. `updateSigner` with **Signer ID** and **Mark as Signed** on.
2. `getSubmissionDocuments` with **Submission ID**: `documents[0].url` is the signed PDF.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a DocuSeal template for signature
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **DocuSeal** | **API Key**: your key, **Operation** `createSubmission`, **Template ID**: your template, **Signers**: one row with an **Email**, **Send Email** off |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the submission and the signing link in `embed_src`.

### Common Patterns

- **Contract per deal:** CRM or form → DocuSeal (`createSubmission`, with **Values (JSON)**) → email with `embed_src`
- **Signed file to storage:** [DocuSeal Trigger](/docs/docuseal-trigger) (`submission.completed`) → HTTP Request (download `data.documents[0].url`) → cloud storage
- **Reminder:** Schedule → DocuSeal (`listSubmissions`, `pending`) → DocuSeal (`updateSigner`, **Re-send Email**)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `401 Not authenticated`

**Cause:** The key is wrong, or **Server** does not match the account.

**Solution:** Copy the key again from **Settings** > **API**. Use `eu` for an account on docuseal.eu.

#### `403 Not authorized. No item with this ID in your account.`

**Cause:** The template, submission or signer ID belongs to another account.

**Solution:** Check the ID with `listTemplates`, `listSubmissions` or `listSigners`.

#### The signer gets no email

**Cause:** **Send Email** is off, or the signer row has **Send Email** off.

**Solution:** Turn it on, or send `embed_src` yourself. Use `updateSigner` with **Re-send Email** to send it again.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Paste your key. See [Get the API Key](#get-the-api-key) |
| `'templateId' is required.` | **Template ID** is empty | Type the `id` of a template |
| `'signers' needs at least one signer with an email or a phone.` | **Signers** is empty | Add a row with an **Email** |
| `signers[0] needs an email or a phone.` | A signer row has neither | Add the email or the phone |
| `'documents' needs at least one file.` | No file was given | Add a row in **Documents**, or use **Documents (JSON)** |
| `… must be a link (https://…) or base64 content.` | **File** is neither | Give a public link, or the file as base64 |
| `DocuSeal API Error: 404 Not found. Check the ID.` | No item has this ID | Check the ID |
| `DocuSeal API Error: 422 email is invalid in `submitters[0]`.` | DocuSeal refused a field | Fix the field named in the message |
| `'url' must be a path under https://api.docuseal.com …` | **URL** points to another site | Type only the path, such as `/templates` |
| `DocuSeal network error: …` | The server running Fusion cannot reach DocuSeal | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DocuSeal Trigger](/docs/docuseal-trigger) - Start a workflow when a document is signed, declined or completed
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial release |

<!-- /SECTION: changelog -->
