---
node_id: "docuseal-trigger"
title: "DocuSeal Trigger"
description: "Start a workflow when a DocuSeal document is signed, declined or completed, through a DocuSeal webhook."
category: "triggers"
subcategory: "DocuSeal"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - docuseal
  - signature
  - e-signature
  - trigger
  - webhook
related_nodes:
  - docuseal
  - log
---

<!-- SECTION: overview -->
# DocuSeal Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time something happens in [DocuSeal](https://www.docuseal.com)**: a signer signed or declined, every signer has signed, a submission expired, and more. This is **Watch Signing Form Completed** and **Watch Submission Completed** in Make.

### Use Cases

- **Signed contract:** Save the signed PDF and update the deal in your CRM when everyone has signed.
- **One signer done:** Tell your team each time a signer signs.
- **Declined:** Alert the owner of the deal with the reason.

### How it works

1. **Workflow starts:** The node opens its webhook address, shown in the node settings.
2. **You paste the address** in DocuSeal > **Settings** > **Webhooks**, and tick the events to send.
3. **Something happens:** DocuSeal posts the event to the address.
4. **The node checks the Signing Secret and the Secret Token** (if you set them). A request that fails is refused with `401` and never starts the workflow.
5. **The node answers DocuSeal** with `200` and starts the workflow with the event, if it matches **Event**.
6. **Workflow stops:** The node closes its address. DocuSeal sends a refused event again later.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Event | `event` | `string` | No | `form.completed` | The event that starts the workflow, see [Events](#events). `any`: every event ticked in DocuSeal |
| Signing Secret | `signingSecret` | `string` | No | — | The HMAC signing secret (`whsec_…`) of the webhook in DocuSeal. Requests without a valid signature are refused. Store it as a Fusion secret |
| Secret Token | `secretToken` | `string` | No | — | A secret of your choice. When set, every request must carry it, or it is refused. Store it as a Fusion secret |

### Events

| Event | When |
|-------|------|
| `form.completed` | A signer signed. Once per signer |
| `submission.completed` | Every signer has signed |
| `form.viewed` | A signer opened the form |
| `form.started` | A signer started to fill the form |
| `form.declined` | A signer declined |
| `submission.created` | A submission was created |
| `submission.expired` | A submission passed its expiry date |
| `submission.archived` | A submission was archived |
| `template.created`, `template.updated`, `template.archived` | A template was created, changed or archived |

### Setup

1. **Get the webhook address.** Open the node in Fusion and click the copy button next to the address you need. A draft shows two addresses:

   | Address | Use it for |
   |---------|------------|
   | **Draft URL** (`…/webhook/draft/<workflow id>/docuseal-trigger/<node id>`) | Testing while you build the workflow. |
   | **Production URL** (`…/webhook/<workflow id>/docuseal-trigger/<node id>`) | The published workflow. |

   The address uses the workflow's and the node's IDs, so it stays the same as long as you keep this node.

2. **Add the webhook in DocuSeal.** Open **Settings** > **Webhooks**, paste the address in **Webhook URL** and click **Save**. Tick the events you need, such as `form.completed` and `submission.completed`.

3. **Protect it (recommended).** In DocuSeal, click **Security** next to the webhook:
   - **HMAC:** copy the **HMAC Signing Secret** (`whsec_…`) and put it in **Signing Secret**. DocuSeal signs every request with the `X-Docuseal-Signature` header.
   - Or **Secret:** type **Key** `X-Fusion-Token` and your token as **Value**, and put the same token in **Secret Token**. You can also add `?token=` and your token at the end of the address instead.

4. **Test it.** Start this workflow, then sign a document in DocuSeal, or click **Test Webhook** on the webhooks page (it sends a `form.completed` example). This workflow runs.

### Requirements

- The workflow must be **running** to receive events.
- DocuSeal must reach Fusion over the internet. On a local installation, use a public HTTPS tunnel to the Fusion API and put the tunnel address in place of the start of the copied URL.
- A workflow in **Draft** stops after one hour. Publish it, and put the **Production URL** in DocuSeal, to receive events for longer.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event (see below). |
| `error` | `object` | A problem that happened while the workflow was running, e.g. a failed answer to DocuSeal. |

### Output Example

`form.completed`: `data` is the signer.

```json
{
  "event_type": "form.completed",
  "timestamp": "2026-12-31T14:27:37Z",
  "data": {
    "id": 20644138,
    "submission_id": 15868820,
    "email": "jane@example.com",
    "name": "Jane Doe",
    "role": "First Submitter",
    "status": "completed",
    "external_id": "crm-1",
    "metadata": {},
    "completed_at": "2026-12-31T14:27:36.986Z",
    "declined_at": null,
    "decline_reason": null,
    "values": [{ "field": "Full Name", "value": "Jane Doe" }],
    "documents": [{ "name": "sample-document", "url": "https://docuseal.com/file/…/sample-document.pdf" }],
    "audit_log_url": "https://docuseal.com/file/…/Audit%20Log.pdf",
    "submission_url": "https://docuseal.com/e/dXVXKNHSwshoU2",
    "template": { "id": 7712940, "name": "Sample Document", "folder_name": "Default" },
    "submission": { "id": 15868820, "status": "completed", "url": "https://docuseal.com/e/dXVXKNHSwshoU2", "combined_document_url": null }
  },
  "receivedAt": "2026-12-31T14:27:38.102Z"
}
```

`submission.completed`: `data` is the submission, with `id`, `status`, `submitters`, `template`, `created_by_user`, `submission_events`, `documents` (the signed PDFs), `audit_log_url` and `completed_at`.

| Field | Description |
|-------|-------------|
| `event_type` | The event, see [Events](#events). |
| `timestamp` | When DocuSeal sent it. |
| `data.id` | ID of the signer (`form.*`), the submission (`submission.*`) or the template (`template.*`). Use it with the [DocuSeal](/docs/docuseal) node. |
| `data.documents[].url` | Links of the signed documents. |
| `data.external_id` | The **External ID** given to the signer. |
| `receivedAt` | When Fusion received the event (ISO 8601, UTC). |

### Answers to DocuSeal

| Code | When |
|------|------|
| `200` | The event was received. It starts the workflow if it matches **Event**. |
| `400` | The body is not a DocuSeal event. |
| `401` | The signature or the token is missing or wrong. |
| `503` | The workflow is paused. DocuSeal sends the event again later. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a DocuSeal document is signed
```

| Node | Settings |
|------|----------|
| **DocuSeal Trigger** | **Event**: `form.completed`, **Signing Secret**: your secret |
| **Log** | — |

Start the workflow, copy its **Draft URL** and add it in DocuSeal > **Settings** > **Webhooks**. Sign a document, or click **Test Webhook**: the **Log** node shows the event.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Set the **Signing Secret** and store it in Fusion's **Secrets** vault, so only DocuSeal can start the workflow.

- The signature is the HMAC-SHA256 of `<timestamp>.<body>`, and is compared in constant time.
- The token is compared in constant time.
- A request that fails a check gets `401` and never starts the workflow.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The workflow does not start
- **Cause:** The workflow was not running, the address is wrong, the event is not ticked in DocuSeal, or it does not match **Event**.
- **Solution:** Start the workflow first, copy the address again, tick the event in DocuSeal, or set **Event** to `any`.

#### Every request gets `401`
- **Cause:** The **Signing Secret** is not the one of this webhook, or the token does not match.
- **Solution:** Copy the HMAC signing secret again from DocuSeal > **Webhooks** > **Security**. Each webhook has its own secret.

#### DocuSeal cannot reach the address
- **Cause:** Fusion runs on a computer that is not on the internet.
- **Solution:** Use a public HTTPS tunnel to the Fusion API, or a Fusion server on the internet.

#### `form.completed` starts the workflow several times
- **Cause:** It comes once per signer.
- **Solution:** Use `submission.completed` to run once, when everyone has signed.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DocuSeal](/docs/docuseal) - Send documents for signature
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial release |

<!-- /SECTION: changelog -->
