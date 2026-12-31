---
node_id: "pandadoc-trigger"
title: "PandaDoc Trigger"
description: "Start a workflow when a PandaDoc document changes status, is signed by a recipient, is viewed, updated or deleted, or when its signed PDF is ready, through a PandaDoc webhook that the node creates and removes itself."
category: "triggers"
subcategory: "PandaDoc"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - pandadoc
  - e-signature
  - documents
  - trigger
  - webhook
related_nodes:
  - pandadoc
---

<!-- SECTION: overview -->
# PandaDoc Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **when something happens to a PandaDoc document**: it is sent, viewed, signed by a recipient, completed, declined, deleted, or its signed PDF is ready. You only give an API key and choose the events: the node creates the PandaDoc webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in PandaDoc.

### Use Cases

- **Close the deal:** When a contract becomes `document.completed`, mark the deal as won in your CRM, using the `deal_id` you stored in the document's metadata.
- **Archive signed contracts:** On `document_completed_pdf_ready`, download the PDF with the **PandaDoc** node and store it.
- **Follow-ups:** Notify the sales rep when a client views a proposal, or when one signer of several has signed.

### How it works

1. **Workflow starts:** The node creates a PandaDoc webhook pointing to its own address, for the chosen events. PandaDoc returns a shared key for this webhook.
2. **A document event happens:** PandaDoc sends it to that address, signed with the shared key.
3. **The node checks the signature** before anything else. Unsigned or forged deliveries are refused and never start the workflow.
4. **The workflow runs** once per event. A delivery that PandaDoc sends again is ignored.
5. **Workflow stops:** The node deletes the PandaDoc webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | PandaDoc API key, used to create the webhook when the workflow starts and delete it when it stops. |

To get the key: in PandaDoc, open **Settings → Dev Center → API keys**. The free sandbox key works for webhooks on documents created with it.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `events` | `enum[]` | Yes | `["document_state_changed"]` | Which events start the workflow. `document_state_changed`: a document moved to a new status. `recipient_completed`: one recipient finished signing. `document_completed_pdf_ready`: the signed PDF can be downloaded. Also `recipient_viewed`, `document_updated`, `document_deleted`, `document_creation_failed`, `quote_updated`. |
| `statuses` | `enum[]` | No | | For `document_state_changed`: only start for these new statuses, e.g. `["document.completed"]`. Empty: every status. |
| `includeFields` | `boolean` | No | `false` | Send the values of the document fields. |
| `includeTokens` | `boolean` | No | `false` | Send the values of the document variables. |
| `includeMetadata` | `boolean` | No | `true` | Send the document's metadata, e.g. the IDs you stored when creating it. |
| `includePricing` | `boolean` | No | `false` | Send the pricing tables and products. |

### Requirements

- PandaDoc must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/pandadoc-trigger/<node id>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per document change (see below). |
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message, status }`, e.g. the node could not answer PandaDoc. |

Problems when the workflow starts (bad key, no event chosen, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `event` | The event, e.g. `document_state_changed`. |
| `documentId` | ID of the document. Use it with the **PandaDoc** node (`downloadDocument`, `getDocumentDetails`). |
| `name` | Name of the document. |
| `status` | Status of the document, e.g. `document.completed`. |
| `dateModified` | When the document last changed (ISO 8601). |
| `recipients` | Recipients, with their email, role and whether they have completed. |
| `metadata` | The document's metadata, or `null` when not sent. |
| `document` | The event data as PandaDoc sends it, with fields, variables and pricing when included. |

### Output Example

```json
{
  "event": "document_state_changed",
  "documentId": "BhVzRcxH9Z2LgfPPGXFUBa",
  "name": "Service agreement - Acme",
  "status": "document.completed",
  "dateModified": "2026-12-31T10:12:40.000Z",
  "recipients": [{ "email": "jane@client.com", "first_name": "Jane", "role": "Client", "has_completed": true }],
  "metadata": { "deal_id": "D-42" },
  "document": { "id": "BhVzRcxH9Z2LgfPPGXFUBa", "status": "document.completed" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a PandaDoc document is signed
```

### How it flows

1. **PandaDoc Trigger:** Starts the workflow when a document event arrives.
2. **Log Node:** Displays the event.

### Example Configurations

#### Only completed documents, with their metadata

```json
{
  "apiKey": "{{ secrets.PANDADOC_API_KEY }}",
  "events": ["document_state_changed"],
  "statuses": ["document.completed"],
  "includeMetadata": true
}
```

Use the event in the next node with expressions, e.g. `{{ input.documentId }}` or `{{ input.metadata.deal_id }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- **Signed deliveries:** PandaDoc signs each delivery with the webhook's shared key (HMAC-SHA256, in the `signature` query parameter). The node checks it before anything else, in constant time.
- **New key per run:** the webhook is created when the workflow starts, with a new shared key, and deleted when it stops.
- The API key is never logged and is replaced by `[REDACTED]` if PandaDoc sends it back in an error.
- Documents hold personal and contract data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `PandaDoc Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: PandaDoc cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `PandaDoc Trigger: events must list at least one event, ...`
- **Cause:** No event is chosen.
- **Solution:** Choose at least one event, e.g. `document_state_changed`.

#### `PandaDoc Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `PandaDoc error [401]: ...` when the workflow starts
- **Cause:** The key is wrong or was revoked.
- **Solution:** Create a new key in **Settings → Dev Center → API keys** and update the secret.

#### `PandaDoc Trigger: could not delete the PandaDoc webhook (delete it under Settings > Dev Center > Webhooks): ...`
- **Cause:** PandaDoc refused the delete when the workflow stopped. The address is closed anyway.
- **Solution:** Remove the leftover webhook in **Settings → Dev Center → Webhooks**. Its deliveries fail harmlessly until then.

#### No event after a document change
- **Cause:** The workflow is not running, the event or status is not in the chosen lists, or the document was made with another workspace's key.
- **Solution:** Start the workflow and check `events` and `statuses`. While the workflow is **paused**, the node answers PandaDoc that it is unavailable (`503`), so that PandaDoc can send the event again later; events sent while it is **stopped** are not received.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
