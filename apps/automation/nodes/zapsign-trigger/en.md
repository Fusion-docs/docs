---
node_id: "zapsign-trigger"
title: "ZapSign Trigger"
description: "Start a workflow when a ZapSign document is created, signed, deleted or refused, by checking the ZapSign API at a regular interval."
category: "triggers"
subcategory: "ZapSign"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - zapsign
  - signature
  - document
  - trigger
  - polling
related_nodes:
  - zapsign
  - log
---

<!-- SECTION: overview -->
# ZapSign Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a [ZapSign](https://zapsign.co) document is created, signed, deleted or refused**, with the full document. This covers **Watch Document Created**, **Watch Document Signed** and **Watch Document Deleted** in Make. You only give an API token: no webhook and no public address are needed.

### Use Cases

- **Signed contract:** Save the signed PDF and update the CRM as soon as the customer signs.
- **Follow-up:** Tell the sales team when a customer refuses a document.
- **Audit:** Log every new or deleted document in a sheet.

### How it works

1. **Workflow starts:** The node reads your newest documents and remembers their state. What exists at that moment never starts the workflow. A wrong token fails the start.
2. **Every interval:** The node reads the list again and compares it with the previous check.
3. **The workflow runs** once per event, oldest first, with the document read again in full.
4. **Workflow stops:** The checks stop.

| Event | Starts the workflow when… |
|-------|---------------------------|
| `doc_created` | a new document appears |
| `doc_signed` | a signer signs. It fires once per signer; `status` is `signed` when everyone has signed |
| `doc_deleted` | a document is moved to the trash |
| `doc_refused` | a signer refuses the document, or it is canceled |
| `any` | any of these |

The node watches your newest documents, up to 10 pages of the ZapSign list. ZapSign refreshes its list about once a minute, so an event can take up to a minute more than **Check Every** to arrive.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Your ZapSign access token. |
| `environment` | `string` | Yes | `production` or `sandbox`, the environment of the token. |

To get the token: in ZapSign, open **Settings** > **Integrations** > **API ZapSign**, turn the API on and copy the **Access token**. Save it as a Fusion secret. A sandbox token (sandbox.app.zapsign.com.br) needs **Environment** `sandbox`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Event | `event` | `string` | No | `doc_signed` | `doc_created`, `doc_signed`, `doc_deleted`, `doc_refused` or `any` |
| Folder Path | `folderPath` | `string` | No | — | Only documents of this folder, such as `/clients/2026`. Empty: every document |
| Limit | `limit` | `number` | No | `10` | Most events sent to the workflow per check, from 1 to 100. The others are sent at the next check |
| Check Every (minutes) | `intervalMinutes` | `number` | No | `5` | How often to look for new events, from 1 to 1440 minutes |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event: the document, with `event_type` and `signer_who_signed` (see below). |
| `error` | `object` | Checks started failing, as `{ name, message, status }`. It is sent once per outage, not at every check; the next successful check ends the outage. |

### Output Example

```json
{
  "event_type": "doc_signed",
  "token": "0d269860-a4f4-437a-adf2-f117e61c9408",
  "name": "Contract 123",
  "status": "signed",
  "folder_path": "/clients/2026/",
  "external_id": "A12",
  "original_file": "https://zapsign.s3.amazonaws.com/.../original.pdf?...",
  "signed_file": "https://zapsign.s3.amazonaws.com/.../signed.pdf?...",
  "deleted": false,
  "rejected_reason": null,
  "last_update_at": "2026-12-30T22:00:05.120000Z",
  "signers": [
    { "token": "e23b8e35-0fa1-46b8-b74f-c26e71de54e4", "name": "Jane Doe", "email": "jane@example.com", "status": "signed", "signed_at": "2026-12-30T22:00:04.900000Z" }
  ],
  "signer_who_signed": {
    "token": "e23b8e35-0fa1-46b8-b74f-c26e71de54e4",
    "name": "Jane Doe",
    "email": "jane@example.com",
    "status": "signed",
    "signed_at": "2026-12-30T22:00:04.900000Z"
  }
}
```

| Field | Description |
|-------|-------------|
| `event_type` | `doc_created`, `doc_signed`, `doc_deleted` or `doc_refused` |
| `token` | Token of the document, for the **ZapSign** node |
| `signed_file` | The signed PDF once everyone has signed. Links work for 60 minutes; **Get a Document** gives new ones |
| `signer_who_signed` | For `doc_signed`, the signer who signed; `null` for the other events |
| `rejected_reason` | For `doc_refused`, the reason |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a ZapSign document is signed
```

| Node | Settings |
|------|----------|
| **ZapSign Trigger** | **API Token**: your token, **Environment**: your account, **Event** `doc_signed`, **Check Every (minutes)**: `1` |
| **Log** | — |

Start the workflow, then sign a document in ZapSign. Within two minutes, the **Log** node shows the document and the signer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not put it in exported workflows.

- The node only calls the ZapSign API of the chosen environment.
- No public address is opened: the node only sends requests to ZapSign.
- The token is replaced by `[REDACTED]` if ZapSign sends it back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `ZapSign API Error: 403 API token not found …` when the workflow starts
- **Cause:** The token is wrong, the API is off in ZapSign, or **Environment** does not match the token.
- **Solution:** Check **Settings** > **Integrations** > **API ZapSign** and copy the token again.

#### The workflow does not start for an event
- **Cause:** The event happened before the workflow started, the document is in another folder than **Folder Path**, or the list of ZapSign was not refreshed yet.
- **Solution:** Make the event while the workflow runs, check **Folder Path**, and wait one more minute.

#### `ZapSign Trigger: could not check for new events: …`
- **Cause:** ZapSign could not be reached, or refused the request.
- **Solution:** Read the message. The node tries again at the next check, and events made meanwhile are not lost.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ZapSign](/docs/zapsign) - Create, read, cancel and delete documents
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
