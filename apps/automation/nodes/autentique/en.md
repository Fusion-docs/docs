---
node_id: "autentique"
title: "Autentique"
description: "Send documents for electronic signature with Autentique: create them from a file with their signers, follow who signed, remind signers, make signing links, sign, update or delete documents, and organize folders."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - autentique
  - e-signature
  - documents
  - contracts
  - graphql
related_nodes:
  - autentique-trigger
  - zapsign
  - docuseal
---

<!-- SECTION: overview -->
# Autentique

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Autentique**, the Brazilian electronic signature platform, from a workflow: send a file for signature to one or more signers (by email, WhatsApp or SMS), follow who signed, remind the ones who did not, make a personal signing link, and organize documents in folders. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Contracts from a CRM:** When a deal is won, send the generated contract to the client for signature.
- **HR documents:** Send an offer letter to a new hire and a witness, in signing order.
- **Signing links:** Put a signer's personal link in your own email, chat message or portal.
- **Follow-up:** Each morning, list unsigned documents and remind their signers.

### Operations

| Operation | Autentique (GraphQL) | What it does |
|-----------|----------------------|--------------|
| `listDocuments` | `documents`, `documentsByFolder` | Your documents, newest first, with their signatures; optionally of one folder. |
| `getDocument` | `document` | One document with its signatures and files. |
| `createDocument` | `createDocument` | Uploads a file and sends it to the signers. |
| `updateDocument` | `updateDocument` | Changes the name, message, deadline, reminders or options of a document. |
| `signDocument` | `signDocument` | Signs a document as the account owner. |
| `deleteDocument` | `deleteDocument` | Deletes a document. |
| `resendSignatures` | `resendSignatures` | Reminds signers who have not signed yet. |
| `createSigningLink` | `createLinkToSignature` | Makes a short link that lets one signer sign. |
| `listFolders` | `folders` | Your folders. |
| `createFolder` | `createFolder` | Creates a folder, optionally inside another. |
| `moveDocumentToFolder` | `moveDocumentToFolder` | Moves a document to a folder, or out of its folder. |
| `getCurrentUser` | `me` | Your account, with its plan and remaining credits. |
| `graphqlQuery` | any | Any other Autentique query or mutation. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Autentique API key, sent as a Bearer token to `https://api.autentique.com.br/v2/graphql`. |

To get the key: in the Autentique dashboard, open **Profile → API** (painel.autentique.com.br/perfil/api). The free plan includes the API, 10 documents a month and 10 requests a minute. **Sandbox** documents are free and do not use credits: use them for tests.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listDocuments` | One of the operations above. |
| `documentId` | `string` | getDocument, updateDocument, signDocument, deleteDocument, moveDocumentToFolder | | ID of the document, from `listDocuments`, `createDocument` or the **Autentique Trigger**. |
| `fileBase64` | `string` | createDocument | | The file to sign, in base64. |
| `fileUrl` | `string` | createDocument | | Direct public `https` link to the file, used when `fileBase64` is empty. Redirects are not followed. |
| `fileName` | `string` | createDocument | `document.pdf` | Name with its extension: `pdf`, `docx`, `doc`, `odt`, `png` or `jpg`. With `fileUrl`, empty takes the name from the link. |
| `name` | `string` | createDocument, updateDocument, createFolder | | Name of the document (required to create one), or of the new folder. |
| `signers` | `object[]` | createDocument | | Who must act, e.g. `[{"email": "jane@client.com", "name": "Jane", "action": "SIGN"}]`. Each: `email` (or `phone` with `delivery_method` `DELIVERY_METHOD_WHATSAPP` or `DELIVERY_METHOD_SMS`), `name`, `action` (`SIGN`, `APPROVE`, `RECOGNIZE`, `SIGN_AS_A_WITNESS`; default `SIGN`), and optionally `positions`. |
| `message` | `string` | createDocument, updateDocument | | Message shown to the signers in the invitation. |
| `sandbox` | `boolean` | createDocument | `false` | Test document: free, not legally valid, deleted by Autentique after a few days. |
| `folderId` | `string` | createDocument, listDocuments, moveDocumentToFolder, createFolder | | Folder to create in, to list, or to move to; for `createFolder`, the parent folder. For `moveDocumentToFolder`, empty removes the document from its folder. |
| `sortable` | `boolean` | createDocument, updateDocument | | On: signers sign one after the other, in the order listed. |
| `refusable` | `boolean` | createDocument, updateDocument | | On: signers can refuse to sign. |
| `reminder` | `enum` | createDocument, updateDocument | | `DAILY` or `WEEKLY` reminders to pending signers; `NONE` for none. |
| `deadlineAt` | `string` | createDocument, updateDocument | | Last moment to sign, in ISO 8601, e.g. `2026-12-31T23:59:59Z`. |
| `documentOptions` | `object` | createDocument, updateDocument | | Other Autentique document options, e.g. `{"footer": "BOTTOM", "show_audit_page": true, "cc": [{"email": "legal@acme.com"}]}`. |
| `publicIds` | `string[]` | resendSignatures | | `public_id` of each signature to remind, from `getDocument` (`signatures[].public_id`). |
| `publicId` | `string` | createSigningLink | | `public_id` of the signer's signature. |
| `sandboxFilter` | `enum` | listDocuments | `exclude` | `exclude` (real documents), `include` (real and test) or `only` (test documents). |
| `search` | `string` | listFolders | | Only folders whose name contains this text. |
| `limit` | `number` | listDocuments, listFolders | `20` | Results per page, from 1 to 60. |
| `page` | `number` | listDocuments, listFolders | `1` | Page to read. Use the output's `nextPage` for the next one. |
| `query` | `string` | graphqlQuery | | A GraphQL query or mutation, e.g. `query { me { name email } }`. |
| `variables` | `object` | graphqlQuery | | Variables of the query. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Autentique, from 1000 to 300000 ms. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.clientEmail }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result described below. |
| `error` | `object` | The error, as `{ name, message, status }`. |

### Output Examples

#### createDocument, getDocument

The document as Autentique returns it, with counts added: `signerCount`, `signedCount`, `rejectedCount` and `completed` (every signer signed). The account owner is listed in `signatures` without an `action` when they do not sign.

```json
{
  "id": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a",
  "name": "Service agreement - Acme",
  "created_at": "2026-12-31 09:00:00",
  "signatures": [
    {
      "public_id": "f0e1d2c3b4a5",
      "name": "Jane Doe",
      "email": "jane@client.com",
      "action": { "name": "SIGN" },
      "viewed": null,
      "signed": null,
      "rejected": null
    }
  ],
  "signerCount": 1,
  "signedCount": 0,
  "rejectedCount": 0,
  "completed": false,
  "sandbox": true
}
```

#### listDocuments, listFolders

```json
{ "documents": [{ "id": "a1b2...", "name": "Service agreement - Acme", "completed": false }], "count": 1, "total": 12, "page": 1, "nextPage": null }
```

#### Other operations

- `signDocument`: `{ "documentId", "signed" }`; `deleteDocument`: `{ "documentId", "deleted" }`.
- `resendSignatures`: `{ "publicIds", "resent" }`.
- `createSigningLink`: `{ "publicId", "url" }`.
- `moveDocumentToFolder`: `{ "documentId", "folderId", "moved" }`.
- `createFolder`: the folder (`id`, `name`, `path`); `getCurrentUser`: the account; `graphqlQuery`: the query's `data`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Autentique documents
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Autentique:** Lists your newest documents with their signatures.
3. **Log Node:** Displays the list.

### Example Configurations

#### Send a contract for signature

```json
{
  "apiKey": "{{ secrets.AUTENTIQUE_API_KEY }}",
  "operation": "createDocument",
  "fileUrl": "{{ input.contractUrl }}",
  "name": "Service agreement - {{ input.company }}",
  "signers": [{ "email": "{{ input.clientEmail }}", "name": "{{ input.clientName }}", "action": "SIGN" }],
  "message": "Please review and sign the agreement.",
  "reminder": "DAILY",
  "deadlineAt": "2026-12-31T23:59:59Z"
}
```

#### Test document (free)

```json
{
  "apiKey": "{{ secrets.AUTENTIQUE_API_KEY }}",
  "operation": "createDocument",
  "fileBase64": "{{ input.pdfBase64 }}",
  "fileName": "test.pdf",
  "name": "Test",
  "signers": [{ "email": "me@acme.com", "action": "SIGN" }],
  "sandbox": true
}
```

#### Signing link for one signer

```json
{
  "apiKey": "{{ secrets.AUTENTIQUE_API_KEY }}",
  "operation": "createSigningLink",
  "publicId": "{{ input.document.signatures[0].public_id }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only calls `https://api.autentique.com.br`, and never follows a redirect, so the key cannot be sent anywhere else.
- `fileUrl` must be a public `https` address: local and private network addresses are refused, and redirects are not followed.
- IDs and text values are checked and escaped before they are put in a query, so a value cannot change the query.
- The key is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- A document creation is never retried automatically, so a lost answer cannot send the same document twice.
- Documents hold personal data and contracts: only send their content to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Autentique error [401 ...]: ... Check the API key ...`
- **Cause:** The key is wrong or was deleted.
- **Solution:** Create a new key in **Profile → API** and update the secret.

#### `Autentique error [unavailable_credits]: ...`
- **Cause:** No document credits left this month (10 on the free plan).
- **Solution:** Use `sandbox: true` for tests, wait for next month, or upgrade the plan.

#### `Autentique error [... document_not_found]: ...`
- **Cause:** The document ID is wrong, or the document was deleted.
- **Solution:** Get the ID again with `listDocuments`.

#### `Autentique error [not_your_turn]: ...`
- **Cause:** The signing order is set and another signer must sign first.
- **Solution:** Wait for the earlier signers, or create the document without `sortable`.

#### `Autentique error [too_many_resent_emails]: ...`
- **Cause:** The signers were already reminded recently.
- **Solution:** Try again later.

#### `Autentique error [429]: ...`
- **Cause:** More than 10 requests a minute on the free plan.
- **Solution:** Wait before running again, and space out the runs.

#### `Autentique error [413]: ...`
- **Cause:** The file is too large (5 MB on the free plan, 20 MB on paid plans).
- **Solution:** Compress the file or upgrade the plan.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
