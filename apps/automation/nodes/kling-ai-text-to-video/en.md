---
node_id: "kling-ai-text-to-video"
title: "Kling AI: Text to Video"
description: "Create a video from a text prompt with Kling AI, with seed and camera movement options; returns the task ID of the generation."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kling-ai
  - video
  - text-to-video
  - generative-ai
related_nodes:
  - kling-ai
  - kling-ai-image-to-video
  - kling-ai-multi-image-to-video
---

<!-- SECTION: overview -->
# Kling AI: Text to Video

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **video from a text description** with **Kling AI**, with extra control over the **seed** and the **camera movement**. The node starts a generation task and returns its `task_id`; the video is fetched afterwards (see **Getting the result**).

### Use Cases

- **Social media:** Generate short clips from a script.
- **Storyboards:** Test a scene with a given camera movement (zoom, pan, tilt).
- **Variations:** Re-run with the same `seed` to get comparable results.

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
| `prompt` | `string` | Yes | — | Description of the video (max 2500 characters). |
| `model` | `string` | No | `kling-v1` | Model name, e.g. `kling-v1-6`, `kling-v2-6`, `kling-v3`. |
| `mode` | `enum` | No | `std` | `std` (standard) or `pro` (higher quality, more units). |
| `duration` | `enum` | No | `5` | `5` or `10` seconds. |
| `ratio` | `enum` | No | `16:9` | `16:9`, `9:16` or `1:1`. |
| `cfgScale` | `number` | No | — | How closely to follow the prompt, 0 to 1. |
| `negativePrompt` | `string` | No | — | What to avoid, e.g. `blurry, distorted`. |
| `seed` | `number` | No | — | Seed for reproducible results. |
| `cameraControl` | `object` | No | — | Camera movement, e.g. `{ "type": "simple", "config": { "zoom": 5 } }`. Accepted fields: `horizontal`, `vertical`, `pan`, `tilt`, `roll`, `zoom` (values -10 to 10); only some models support it. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. **Data on the input replaces the parameters**: a plain text value is used as `prompt`, and an object can set `apiKey`, `prompt` / `text` / `description`, `model` / `model_name`, `mode`, `duration`, `ratio` / `aspect_ratio`, `cfgScale` / `cfg_scale`, `negativePrompt` / `negative_prompt`, `seed`, `cameraControl` / `camera_control`. |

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
- **URL:** `https://api-singapore.klingai.com/v1/videos/text2video/{{ input.data.task_id }}`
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
title: Generate a video from text
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Kling AI: Text to Video Node:** Creates the video task.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Slow zoom in

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "prompt": "A lighthouse on a cliff at sunset, waves crashing",
  "model": "kling-v1",
  "mode": "std",
  "duration": "5",
  "ratio": "16:9",
  "cameraControl": {
    "type": "simple",
    "config": {
      "zoom": 5
    }
  }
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

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
