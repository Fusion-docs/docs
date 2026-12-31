---
node_id: "placid-trigger"
title: "Placid Trigger"
description: "Start a workflow when Placid has made an image, a PDF or a video, with its link, through the webhook of each creative."
category: "triggers"
subcategory: "Placid"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - placid
  - image
  - pdf
  - video
  - trigger
  - webhook
related_nodes:
  - placid
  - log
---

<!-- SECTION: overview -->
# Placid Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time [Placid](https://placid.app) has made an image, a PDF or a video**, with its status and link. This is **Watch Images**, **Watch PDFs** and **Watch Videos** in Make.

### Use Cases

- **Long videos:** Start a video without waiting, and send it when it is ready.
- **Send the file:** Post or email each new image as soon as it is ready.
- **Follow-up:** Update a record with the file link, using the `passthrough` you sent.

### How it works

1. **Workflow starts:** The node opens its webhook address, shown in the node settings.
2. **You create a file** with the **Webhook URL** set to this address: with the [Placid](/docs/placid) node, or with any other tool that calls the Placid API (`webhook_success`).
3. **The file is ready:** Placid posts the creative to the address.
4. **The node checks the Secret Token** (if you set one). A request without it is refused with `401` and never starts the workflow.
5. **The node answers Placid** with `200` and starts the workflow with the creative, if it matches **Creative Type** and **Only Finished**.
6. **Workflow stops:** The node closes its address. Files ready while the workflow is stopped are not received.

Placid has no project-wide webhook: the address is given with each file you create.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Creative Type | `event` | `string` | No | `any` | Start only for `image`, `pdf` or `video`. `any`: every creative. |
| Only Finished | `onlyFinished` | `boolean` | No | `true` | Start only for files that are ready (`status` `finished`). Off: also for files that failed. |
| Secret Token | `secretToken` | `string` | No | — | A secret of your choice. When set, every request must carry it, or it is refused. Store it as a Fusion secret. |

### Setup

1. **Get the webhook address.** Open the node in Fusion and click the copy button next to the address you need. A draft shows two addresses:

   | Address | Use it for |
   |---------|------------|
   | **Draft URL** (`…/webhook/draft/<workflow id>/placid-trigger/<node id>`) | Testing while you build the workflow. |
   | **Production URL** (`…/webhook/<workflow id>/placid-trigger/<node id>`) | The published workflow. |

   The address uses the workflow's and the node's IDs, so it stays the same as long as you keep this node.

2. **If you set a Secret Token,** add `?token=` and your token at the end of the address, such as `…/placid-trigger/trigger?token=my-secret`. A tool that can send headers may send it in the `X-Fusion-Token` header instead.

3. **Put the address in Webhook URL** of each file you create: in the [Placid](/docs/placid) node, set **Webhook URL** and, for a long file, turn off **Wait for Finish**.

4. **Test it.** Start this workflow, then create an image with the address. When the image is ready, this workflow runs.

### Requirements

- The workflow must be **running** to receive files.
- Placid must reach Fusion over the internet. On a local installation, use a public HTTPS tunnel to the Fusion API and put the tunnel address in place of the start of the copied URL.
- A workflow in **Draft** stops after one hour. Publish it to receive files for longer.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per creative (see below). |
| `error` | `object` | A problem that happened while the workflow was running, e.g. a failed answer to Placid. |

### Output Example

```json
{
  "type": "image",
  "id": 140639423,
  "status": "finished",
  "image_url": "https://placid-fra.fra1.digitaloceanspaces.com/production/rest-images/9ghfsvwjzop5g/rest-4fef4fe3c6f536e1778e72b426393c6e-oxzbskud.jpg",
  "transfer_url": null,
  "polling_url": "https://api.placid.app/api/rest/images/140639423",
  "passthrough": "order-77",
  "error_code": null,
  "error_message": null,
  "error_details": [],
  "url": "https://placid-fra.fra1.digitaloceanspaces.com/production/rest-images/9ghfsvwjzop5g/rest-4fef4fe3c6f536e1778e72b426393c6e-oxzbskud.jpg",
  "receivedAt": "2026-12-31T11:10:42.118Z"
}
```

| Field | Description |
|-------|-------------|
| `type` | `image`, `pdf` or `video`. |
| `id` | ID of the creative. Use it with the **Placid** node (get and delete operations). |
| `status` | `finished`, or `error` when **Only Finished** is off. |
| `url` | Link of the file, the same as `image_url`, `pdf_url` or `video_url`. |
| `passthrough` | The text sent in **Passthrough** when the file was created. |
| `error_code`, `error_message`, `error_details` | Why a file failed. |
| `receivedAt` | When Fusion received the creative (ISO 8601, UTC). |

### Answers to Placid

| Code | When |
|------|------|
| `200` | The creative was received. It starts the workflow if it matches **Creative Type** and **Only Finished**. |
| `400` | The body is not a Placid image, PDF or video. |
| `401` | A Secret Token is set and the token is missing or wrong. |
| `503` | The workflow is paused. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when Placid has made a file
```

| Node | Settings |
|------|----------|
| **Placid Trigger** | **Creative Type**: `any`, **Secret Token**: your token |
| **Log** | — |

Start the workflow and copy its **Draft URL**. In another workflow, run the **Placid** node with **Webhook URL** = the address and `?token=` your token. When the file is ready, the **Log** node shows it and its `url`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Set a **Secret Token** and store it in Fusion's **Secrets** vault, so only your files start the workflow.

- The token is compared in constant time.
- A request without the right token gets `401` and never starts the workflow.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The workflow does not start
- **Cause:** The workflow was not running when the file was ready, the address or the token is wrong, or the creative does not match **Creative Type** or **Only Finished**.
- **Solution:** Start the workflow first, copy the address again, and check that `?token=` has the same token as the node.

#### Placid cannot reach the address
- **Cause:** Fusion runs on a computer that is not on the internet.
- **Solution:** Use a public HTTPS tunnel to the Fusion API, or a Fusion server on the internet.

#### A failed file does not start the workflow
- **Cause:** **Only Finished** is on.
- **Solution:** Turn it off, and check `status` in the next nodes.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Placid](/docs/placid) - Make images, PDFs and videos
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial release |

<!-- /SECTION: changelog -->
