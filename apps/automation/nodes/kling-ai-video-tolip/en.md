---
node_id: "kling-ai-video-tolip"
title: "Kling AI: Lip Sync (Video Tolip)"
description: "Make a person in a video speak new words with Kling AI lip sync, from an audio file or a text; returns the task ID of the generation."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kling-ai
  - lip-sync
  - video
  - dubbing
  - generative-ai
related_nodes:
  - kling-ai-avatar
  - kling-ai-video-to-audio
  - eleven-labs
---

<!-- SECTION: overview -->
# Kling AI: Lip Sync (Video Tolip)

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

**Lip-sync** a video with **Kling AI**: the mouth of the person in the video is changed to match a new **audio file** or a **text** read by a Kling voice. The node returns the `task_id`; the video is fetched afterwards (see **Getting the result**).

### Use Cases

- **Dubbing:** Translate a video and match the lips to the new language.
- **Corrections:** Change a sentence in a recorded video.
- **Avatars:** Make a generated character speak.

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
| `video` | `string` | One of `video` / `image` | — | Video URL with a visible face (Kling-generated video or your own, 2–10 s, 720p/1080p). |
| `image` | `string` | One of `video` / `image` | — | Character image (URL or base64). |
| `audio` | `string` | One of `audio` / `text` | — | Audio file (URL or base64) for the new speech. |
| `text` | `string` | One of `audio` / `text` | — | Text to speak with a Kling voice. |
| `soundInsertTime` | `number` | No | — | Second at which the audio starts in the video. |
| `faceId` | `string` | No | — | Face to animate when the video has several people. |
| `model` | `string` | No | `kling-v1` | Model name. |
| `seed` | `number` | No | — | Seed for reproducible results. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. **Data on the input replaces the parameters**: a plain text value is used as `video`, and an object can set `apiKey`, `image` / `imageUrl`, `video` / `videoUrl`, `audio` / `audioUrl`, `text` / `script`, `soundInsertTime` / `sound_insert_time`, `faceId` / `face_id`, `model` / `model_name`, `seed`. |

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
- **URL:** `https://api-singapore.klingai.com/v1/videos/lip-sync/{{ input.data.task_id }}`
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
title: Lip-sync a video
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Kling AI: Lip Sync (Video Tolip) Node:** Creates the lip-sync task.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Dub a video with an audio file

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "video": "https://example.com/talk.mp4",
  "audio": "https://example.com/talk-fr.mp3"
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
