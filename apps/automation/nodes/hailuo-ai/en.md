---
node_id: "hailuo-ai"
title: "Hailuo AI (MiniMax): Generate Video"
description: "Start a MiniMax Hailuo text-to-video generation task from a prompt and get its task ID."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hailuo
  - minimax
  - video-generation
  - text-to-video
  - generative-ai
related_nodes:
  - http-request
  - kling-ai
  - delay
---

<!-- SECTION: overview -->
# Hailuo AI (MiniMax): Generate Video

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **text-to-video** task with the **MiniMax Hailuo** video models. You give a prompt, MiniMax starts generating the video, and the node returns the **task ID** of the generation.

Video generation is **asynchronous** at MiniMax: a video takes a few minutes. The node creates the task; the video itself is fetched later with the task ID (see **Getting the video**).

### Use Cases

- **Marketing:** Generate short product or social media clips from a text brief.
- **Content pipelines:** Turn AI-written scripts or scene descriptions into videos.
- **Prototyping:** Quickly visualise a scene or a camera movement before a real shoot.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | MiniMax API key, sent as `Authorization: Bearer <key>`. |

Create the key in the **MiniMax platform → Account → API Keys**. Video generation is billed per video: the account needs a positive balance or a plan that includes video.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | `string` | Yes | Description of the video, up to **2000 characters**. With `MiniMax-Hailuo-2.3`, `MiniMax-Hailuo-02` and `T2V-01-Director`, you can add camera moves in brackets, e.g. `[Pan left]`, `[Push in]`. |
| `model` | `string` | Yes (set it) | Video model: `MiniMax-Hailuo-2.3`, `MiniMax-Hailuo-02`, `T2V-01-Director` or `T2V-01`. |
| `duration` | `number` | No | Length in seconds. `6` (default) or `10`. `10` is only for `MiniMax-Hailuo-2.3` and `MiniMax-Hailuo-02`; the other models make 6-second videos. |

> Always set `model` to one of the 4 names above.

### Models

| Model | Durations | Notes |
|-------|-----------|-------|
| `MiniMax-Hailuo-2.3` | 6 s or 10 s | Latest Hailuo model. Camera commands supported. |
| `MiniMax-Hailuo-02` | 6 s or 10 s | Camera commands supported. |
| `T2V-01-Director` | 6 s | Camera commands supported. |
| `T2V-01` | 6 s | |

Request: `POST /v1/video_generation` with `{ "model", "prompt", "duration" }`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. a generated script) in `prompt` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The MiniMax response: `task_id` and `base_resp`. |
| `error` | `Error` | `Hailuo AI API error (Status: <code>): <message>` when MiniMax returns an HTTP error. |

### Output Example

```json
{
  "task_id": "106916112212032",
  "base_resp": {
    "status_code": 0,
    "status_msg": "success"
  }
}
```

`base_resp.status_code` is `0` when the task was created. Other values mean the task was **not** created:

| `status_code` | Meaning |
|---------------|---------|
| `0` | Task created. |
| `1002` | Rate limit reached: retry later. |
| `1004` | Authentication failed: check the API key. |
| `1008` | Insufficient balance. |
| `1026` | Sensitive content detected in the prompt. |
| `2013` | Invalid parameters (e.g. a model name or duration not allowed). |
| `2049` | Invalid API key. |

> Check `base_resp.status_code` after the node (e.g. with an **If** node) before going on.

### Getting the video

The task runs at MiniMax for a few minutes. With the `task_id`, the video is fetched in two calls of the MiniMax API (for example with **HTTP Request** nodes, same `Authorization: Bearer <key>` header):

1. **Task status:** `GET https://api.minimax.io/v1/query/video_generation?task_id=<task_id>`. `status` is `Preparing`, `Queueing`, `Processing`, `Success` or `Fail`. Call it again every 10 seconds or so (e.g. with a **Delay** node) until `Success`.

```json
{
  "task_id": "106916112212032",
  "status": "Success",
  "file_id": "176844028768320",
  "video_width": 1920,
  "video_height": 1080,
  "base_resp": {
    "status_code": 0,
    "status_msg": "success"
  }
}
```

2. **Download link:** `GET https://api.minimax.io/v1/files/retrieve?file_id=<file_id>` returns the file (`file.filename`, `file.bytes`) with `file.download_url`, a link to the MP4 that is valid for **1 hour**.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Start a Hailuo video generation
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Hailuo AI Node:** Creates the video generation task.
3. **Log Node:** Displays the task ID.

### Example Configurations

#### 6-second clip

```json
{
  "apiKey": "{{ secrets.MINIMAX_API_KEY }}",
  "model": "T2V-01",
  "prompt": "A red fox running through a snowy forest at sunrise, cinematic lighting"
}
```

#### 10-second clip with a camera move

```json
{
  "apiKey": "{{ secrets.MINIMAX_API_KEY }}",
  "model": "MiniMax-Hailuo-02",
  "duration": 10,
  "prompt": "[Push in] A barista pours latte art in a cosy coffee shop, warm light, shallow depth of field"
}
```

#### Prompt from an upstream node

```json
{
  "apiKey": "{{ secrets.MINIMAX_API_KEY }}",
  "model": "MiniMax-Hailuo-2.3",
  "prompt": "{{ input.scene }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Each task is billed. Avoid running the node in loops or on frequent triggers without a limit.
- Prompts are checked by MiniMax: prompts with sensitive content are refused (`1026`).
- The video files are stored by MiniMax for a limited time: download and keep them if you need them later.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `base_resp.status_code` is `1004` or `2049`
- **Cause:** Wrong or revoked API key.
- **Solution:** Create a new key in the MiniMax platform and update the secret.

#### `base_resp.status_code` is `1008`
- **Cause:** The account balance is too low for video generation.
- **Solution:** Top up the account or check the plan.

#### `base_resp.status_code` is `2013`
- **Cause:** A parameter is not allowed, e.g. an unknown model name or `duration: 10` with `T2V-01`.
- **Solution:** Use one of the 4 model names and a duration allowed for that model (see **Models**).

#### `base_resp.status_code` is `1026`
- **Cause:** MiniMax flagged the prompt as sensitive.
- **Solution:** Rewrite the prompt.

#### `base_resp.status_code` is `1002`
- **Cause:** Too many requests.
- **Solution:** Wait and retry, and space out the runs.

#### `Hailuo AI API error (Status: 401): ...`
- **Cause:** The API key is missing or invalid.
- **Solution:** Check the `apiKey` value.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: text-to-video task creation, models, durations, status codes, how to fetch the video |

<!-- /SECTION: changelog -->
