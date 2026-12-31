---
node_id: "autentique-trigger"
title: "Autentique Trigger"
description: "Start a workflow when an Autentique document is completed, signed, refused or viewed by a signer, or when a document is created."
category: "triggers"
subcategory: "Autentique"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - autentique
  - e-signature
  - trigger
  - polling
related_nodes:
  - autentique
---

<!-- SECTION: overview -->
# Autentique Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **when an Autentique document is completed, or when a signer signs, refuses or opens it**, or when a document is created. Autentique's webhooks can only be set up by hand in its dashboard, so the node checks the newest documents on a timer instead: nothing has to be set up in Autentique.

### Use Cases

- **Signed contracts:** When every signer has signed, mark the deal as closed in the CRM and store the signed file.
- **Refusals:** When a signer refuses, alert the account manager with the reason.
- **Follow-up:** When a signer opens the document, log it on the client's record.

### How it works

1. **Workflow starts:** The node reads your 60 newest documents with their signatures. What exists already is remembered and never starts the workflow.
2. **Every few minutes:** The node reads them again and compares each document and signature with the previous check.
3. **The workflow runs** once per change (a document completed, a signature signed, refused or viewed, a new document), oldest document first.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Autentique API key, from **Profile → API** in the dashboard. |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event` | `enum` | Yes | `documentCompleted` | What starts the workflow (see below). |
| `includeSandbox` | `boolean` | No | `false` | Also watch test documents created with `sandbox` on. Useful to try the workflow. |
| `intervalMinutes` | `number` | No | `5` | How often to check, from 1 to 1440 minutes. Each check is one request; the free plan allows 10 requests a minute. |

| Event | When |
|-------|------|
| `documentCompleted` | Every signer has signed the document. |
| `signatureSigned` | One signer signed. |
| `signatureRejected` | One signer refused to sign. |
| `signatureViewed` | One signer opened the document. |
| `newDocument` | A document was created. |

Only your 60 newest documents are watched: a change on an older document does not start the workflow.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per change (see below). |
| `error` | `object` | A check that failed while the workflow was running, as `{ name, message, status }`. Only the first failure of an outage is sent; the next successful check ends it. |

A wrong API key is shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `event` | The event, e.g. `signatureSigned`. |
| `documentId` | ID of the document, to use with the **Autentique** node. |
| `documentName` | Name of the document. |
| `signature` | For signature events: `{ publicId, name, email, action }` of the signer. |
| `at` | For signature events: when the signer signed, refused or opened the document. |
| `reason` | For `signatureRejected`: the reason the signer gave. |
| `document` | The whole document with its signatures, plus `signerCount`, `signedCount`, `rejectedCount` and `completed`. |

### Output Example

```json
{
  "event": "signatureSigned",
  "documentId": "a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a",
  "documentName": "Service agreement - Acme",
  "signature": { "publicId": "f0e1d2c3b4a5", "name": "Jane Doe", "email": "jane@client.com", "action": "SIGN" },
  "at": "2026-12-31 10:42:13",
  "document": { "id": "a1b2...", "name": "Service agreement - Acme", "signerCount": 2, "signedCount": 1, "completed": false }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when an Autentique document is completed
```

### How it flows

1. **Autentique Trigger:** Starts the workflow when every signer has signed a document.
2. **Log Node:** Displays the event.

### Example Configurations

#### Completed documents

```json
{
  "apiKey": "{{ secrets.AUTENTIQUE_API_KEY }}",
  "event": "documentCompleted",
  "intervalMinutes": 5
}
```

#### Refusals, including test documents

```json
{
  "apiKey": "{{ secrets.AUTENTIQUE_API_KEY }}",
  "event": "signatureRejected",
  "includeSandbox": true
}
```

Use the event in the next node with expressions, e.g. `{{ input.documentId }}` or `{{ input.signature.email }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only reads: it never changes anything in Autentique.
- The key is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- When Autentique limits requests, the node waits for the time Autentique gives (or a minute) before checking again.
- Events hold signers' names and emails: only send them to tools that are allowed to keep them.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Autentique error [401 ...]` when the workflow starts
- **Cause:** The key is wrong or was deleted.
- **Solution:** Create a new key in **Profile → API** and update the secret.

#### `Autentique Trigger: could not check for ...: Autentique error [429] ...`
- **Cause:** Too many requests (10 a minute on the free plan), often because other workflows use the same account.
- **Solution:** The node pauses by itself. If it happens often, raise `intervalMinutes`.

#### A test document did not start the workflow
- **Cause:** Sandbox documents are not watched by default.
- **Solution:** Turn on `includeSandbox`.

#### A change did not start the workflow
- **Cause:** The document is not among your 60 newest documents, or the change happened before the workflow started.
- **Solution:** Only changes on recent documents, after the start, run the workflow.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
