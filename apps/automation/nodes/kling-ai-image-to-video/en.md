---
node_id: "kling-ai-image-to-video"
title: "Kling AI: Image to Video"
description: "Animate a still image into a video with Kling AI, optionally ending on a second image; returns the task ID of the generation."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kling-ai
  - video
  - image-to-video
  - generative-ai
related_nodes:
  - kling-ai
  - kling-ai-text-to-video
  - kling-ai-multi-image-to-video
---

<!-- SECTION: overview -->
# Kling AI: Image to Video

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Turn a **still image into a video** with **Kling AI**: the image becomes the first frame and the prompt guides the motion. You can also give an **end frame** for a transition between two images. The node returns the `task_id`; the video is fetched afterwards (see **Getting the result**).

### Use Cases

- **Product videos:** Animate a product photo.
- **Social media:** Bring an illustration or a portrait to life.
- **Transitions:** Morph from one image to another.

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
| `image` | `string` | Yes | — | First frame: image URL or base64. |
| `imageTail` | `string` | No | — | Last frame (URL or base64), for a start-to-end transition. |
| `prompt` | `string` | No | — | How things should move (max 2500 characters). |
| `model` | `string` | No | `kling-v1` | Model name, e.g. `kling-v1-6`, `kling-v2-6`, `kling-v3`. |
| `mode` | `enum` | No | `std` | `std` (720p) or `pro` (1080p). |
| `duration` | `enum` | No | `5` | `5` or `10` seconds. |
| `cfgScale` | `number` | No | — | How closely to follow the prompt, 0 to 1. |
| `negativePrompt` | `string` | No | — | What to avoid. |

Images: public URL or base64 (a `data:...;base64,` prefix is removed). JPG/PNG, max 10 MB, at least 300 px, aspect ratio between 1:2.5 and 2.5:1. The video keeps the aspect ratio of the image.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. **Data on the input replaces the parameters**: a plain text value is used as `image`, and an object can set `apiKey`, `image` / `imageUrl` / `url`, `imageTail` / `image_tail`, `prompt` / `text`, `model` / `model_name`, `mode`, `duration`, `cfgScale` / `cfg_scale`, `negativePrompt` / `negative_prompt`. |

> Because of this, make sure the previous node does not send fields with these names by accident (e.g. a `text` or `url` field).

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Kling answer: `code` (`0` = OK), `message`, `request_id` and `data` with `task_id`, `task_status` (`submitted`), `created_at`, `updated_at` (ms timestamps). |
| `error` | `Error` | `Kling AI API error (Status: <code>): <message> - Details: {...}`. |

Task created:

```json
{
  "code": 0,
  "message": "SUCCEED",
  "request_id": "CjhY2mfZ8xcAAAAAACz3Rw",
  "data": {
    "task_id": "868839419583533106",
    "task_status": "submitted",
    "created_at": 1766570400000,
    "updated_at": 1766570400000
  }
}
```

### Getting the result

Kling works in **two steps**: this node **creates a task** and returns its `task_id`; the video is ready later (usually 1 to 5 minutes). To get it, add an **HTTP Request** node (after a **Delay** node, or in a loop until `task_status` is `succeed`):

- **Method:** `GET`
- **URL:** `https://api-singapore.klingai.com/v1/videos/image2video/{{ input.data.task_id }}`
- **Header:** `Authorization: Bearer <your API key>`

`task_status` goes `submitted` → `processing` → `succeed` (or `failed`, with the reason in `task_status_msg`). When it is `succeed`:

```json
{
  "code": 0,
  "message": "SUCCEED",
  "request_id": "CjhY2mfZ8xcAAAAAACz9Qa",
  "data": {
    "task_id": "868839419583533106",
    "task_status": "succeed",
    "task_status_msg": "",
    "created_at": 1766570400000,
    "updated_at": 1766570520000,
    "task_result": {
      "videos": [
        {
          "id": "ab12cd34-0000-4b5e-9f00-1234567890ab",
          "url": "https://cdn.klingai.com/bs2/upload-kling-api/.../video.mp4",
          "duration": "5.1"
        }
      ]
    }
  }
}
```

The video URLs are temporary: download or copy the file to your storage soon after.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Animate an image
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Kling AI: Image to Video Node:** Creates the video task.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Animate a product photo

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "image": "https://example.com/product.jpg",
  "prompt": "The camera slowly turns around the product, soft light",
  "model": "kling-v1-6",
  "mode": "std",
  "duration": "5"
}
```

#### Transition between two images

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "image": "https://example.com/day.jpg",
  "imageTail": "https://example.com/night.jpg",
  "prompt": "Day turns into night",
  "model": "kling-v1-6",
  "mode": "pro"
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

#### The node returns a `task_id` but no video
- **Cause:** Generation is asynchronous.
- **Solution:** Get the result with an HTTP Request node (see **Getting the result**).

#### `task_status` is `failed`
- **Cause:** The prompt was refused by Kling's content rules, or the model could not generate it.
- **Solution:** Read `task_status_msg` and change the prompt.

#### `400` about `image_tail`
- **Cause:** The model or mode does not support an end frame.
- **Solution:** Use a model and `mode: pro` that support first/last frame, or remove `imageTail`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
