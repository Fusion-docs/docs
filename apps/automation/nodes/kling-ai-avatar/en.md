---
node_id: "kling-ai-avatar"
title: "Kling AI: Avatar"
description: "Create a talking avatar video from a portrait image and an audio file with Kling AI; returns the task ID of the generation."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kling-ai
  - avatar
  - talking-head
  - video
  - generative-ai
related_nodes:
  - kling-ai-video-tolip
  - kling-ai-image-to-video
  - eleven-labs
---

<!-- SECTION: overview -->
# Kling AI: Avatar

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **talking avatar video** from a **portrait image** and **audio** with **Kling AI**: the face moves and the lips follow the voice. The video lasts as long as the audio. The node returns the `task_id`; the video is fetched afterwards (see **Getting the result**).

### Use Cases

- **Training videos:** A presenter reads a script recorded with a text-to-speech node.
- **Customer messages:** Personalised video greetings.
- **Characters:** Make an illustrated mascot speak.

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
| `image` | `string` | Yes | — | Portrait image (URL or base64) with a clear face. |
| `audio` | `string` | One of `audio` / `text` | — | Voice audio file (URL or base64; MP3, WAV, M4A, AAC). |
| `text` | `string` | One of `audio` / `text` | — | Text describing the expression and movement while speaking. |
| `model` | `string` | No | `kling-v1` | Model name. |
| `seed` | `number` | No | — | Seed for reproducible results. |

Images: public URL or base64 (a `data:...;base64,` prefix is removed). JPG/PNG, max 10 MB, at least 300 px, aspect ratio between 1:2.5 and 2.5:1.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. **Data on the input replaces the parameters**: a plain text value is used as `image`, and an object can set `apiKey`, `image` / `imageUrl` / `url`, `audio` / `audioUrl`, `text` / `script` / `prompt`, `model` / `model_name`, `seed`. |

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
- **URL:** `https://api-singapore.klingai.com/v1/videos/avatar/image2video/{{ input.data.task_id }}`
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
title: Create a talking avatar
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Kling AI: Avatar Node:** Creates the avatar task.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Presenter with a voice file

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "image": "https://example.com/presenter.png",
  "audio": "https://example.com/voice.mp3",
  "text": "Smiling, nodding while talking"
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


<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
