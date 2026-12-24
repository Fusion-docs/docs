---
node_id: "kling-ai-image-recognize"
title: "Kling AI: Image Recognize"
description: "Detect the main subject, faces, clothing and other elements of an image with Kling AI, to prepare references for generation."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kling-ai
  - image
  - recognition
  - generative-ai
related_nodes:
  - kling-ai-multi-image-to-image
  - kling-ai-multi-image-to-video
  - kling-ai-avatar
---

<!-- SECTION: overview -->
# Kling AI: Image Recognize

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Find the **elements of an image** with **Kling AI**: main subject, faces, clothing and other parts. The answer gives a cut-out image for each element, ready to be used as a reference in **Multi Image to Image** or **Multi Image to Video**. The answer comes **directly** (no task to wait for).

### Use Cases

- **Reference preparation:** Extract a person or a product before reusing it in a generation.
- **Checks:** Verify that an image contains a clear face before sending it to the **Avatar** node.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Kling AI API key, sent as `Authorization: Bearer <key>`. |

Create the key in the **Kling AI developer console** (kling.ai/dev) with **Create a new API Key**; it is shown only once. Generations use the prepaid units of the account.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `image` | `string` | Yes | — | Image URL or base64. |
| `model` | `string` | No | `kling-v1` | Model name. |

Images: public URL or base64 (a `data:...;base64,` prefix is removed). JPG/PNG, max 10 MB, at least 300 px, aspect ratio between 1:2.5 and 2.5:1.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. **Data on the input replaces the parameters**: a plain text value is used as `image`, and an object can set `apiKey`, `image` / `imageUrl` / `url`, `model` / `model_name`. |

> Because of this, make sure the previous node does not send fields with these names by accident (e.g. a `text` or `url` field).

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Kling answer: `code` (`0` = OK), `message`, `request_id` and `data.task_result.images`: one item per element found, with its type and the URL of the cut-out image. |
| `error` | `Error` | `Kling AI API error (Status: <code>): <message> - Details: {...}`. |

Example (shortened):

```json
{
  "code": 0,
  "message": "SUCCEED",
  "request_id": "CjhY2mfZ8xcAAAAAACzAbc",
  "data": {
    "task_result": {
      "images": [
        {
          "type": "object_seg",
          "is_contain": true,
          "url": "https://cdn.klingai.com/.../subject.png"
        },
        {
          "type": "head_seg",
          "is_contain": true,
          "url": "https://cdn.klingai.com/.../head.png"
        },
        {
          "type": "face_seg",
          "is_contain": true,
          "url": "https://cdn.klingai.com/.../face.png"
        },
        {
          "type": "cloth_seg",
          "is_contain": false,
          "url": ""
        }
      ]
    }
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
title: Recognize image elements
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Kling AI: Image Recognize Node:** Finds the elements of the image.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Find the elements of a photo

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "image": "https://example.com/model-photo.jpg"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Every task uses prepaid units, even if you never fetch the result: avoid running the node in loops by mistake.
- Images, videos and audio you send are processed by Kling AI (Kuaishou). Only use media you have the rights to, and never people's faces or voices without their consent.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Kling AI API error (Status: 401)`
- **Cause:** Missing, wrong or revoked API key.
- **Solution:** Create a new key in the Kling developer console.

#### `Kling AI API error (Status: 429)` or a balance error
- **Cause:** Too many tasks at the same time, or no units left.
- **Solution:** Wait for running tasks to finish, or buy units.

#### `Kling AI API error (Status: 400)`
- **Cause:** A parameter is not accepted by the chosen model (e.g. `duration`, `mode` or `ratio`), or an image does not meet the limits (JPG/PNG, max 10 MB, at least 300 px, aspect ratio between 1:2.5 and 2.5:1).
- **Solution:** Check the model options in the Kling documentation.

#### An element has `is_contain: false`
- **Cause:** The image has no such element (e.g. no visible clothing).
- **Solution:** Use another image, or ignore that element.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
