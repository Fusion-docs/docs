---
node_id: "luma-dream-machine"
title: "Luma Dream Machine: Generate Video"
description: "Start a text-to-video generation with the Luma Dream Machine API."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - luma
  - dream-machine
  - video-generation
  - text-to-video
  - generative-ai
related_nodes:
  - http-request
  - delay
  - media-log
  - log
---

<!-- SECTION: header -->
# Luma Dream Machine: Generate Video

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Start a video generation from a text prompt with [Luma Dream Machine](https://lumalabs.ai/dream-machine). Choose the aspect ratio, make the clip loop, and fix the seed for repeatable results.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends one request to the Luma API:

```text
POST https://api.lumalabs.ai/dream-machine/v1/generations
```

The API key goes in an `Authorization: Bearer` header and the options in a JSON body.

> **The node does not wait for the video.** Luma renders videos asynchronously: the response is the generation record in its starting state (`queued` or `dreaming`), with no video URL yet. Poll `GET /generations/{id}` until `state` is `completed` — see [Get the Video](#example-get-the-video).

### Key Features

- **Text to video** from a single prompt
- **Six aspect ratios:** `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`
- **Looping clips** whose end flows back into the start
- **Reproducible:** Fix the seed

### Use Cases

- Produce short clips for social media from a written idea
- Create B-roll or background loops for presentations and sites
- Turn product descriptions into teaser videos
- Prototype storyboards quickly

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Luma API key |
| `prompt` | `string` | ✅ Yes | — | Description of the video |
| `aspectRatio` | `enum` | ❌ No | `16:9` | `16:9`, `9:16`, `1:1`, `4:3`, `3:4` or `21:9` |
| `loop` | `boolean` | ❌ No | `false` | Make the end flow back to the start |
| `duration` | `number` | ❌ No | — | Length in seconds |
| `seed` | `number` | ❌ No | — | Same seed and prompt give the same video |

### Request Body

| Parameter | Sent as |
|-----------|---------|
| `prompt` | `prompt` |
| `aspectRatio` | `aspect_ratio` |
| `loop` | `loop` |
| `duration` | `duration` (only when set) |
| `seed` | `seed` (only when set) |

> A `duration` or `seed` of `0` is treated as "not set" and left out.

### API Key

Create a key in the [Luma API dashboard](https://lumalabs.ai/api/keys). Store it in Fusion's secret system:

```json
{
  "apiKey": "{{secrets.lumaApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — bind values with expressions, e.g. `prompt: {{input.idea}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Luma's generation record, passed through unchanged |
| `error` | `Error` | An authentication, validation or API failure |

### Output Structure

```json
{
  "id": "4b2c1f3e-9a8d-4e7f-b6c5-1d2e3f4a5b6c",
  "state": "queued",
  "failure_reason": null,
  "created_at": "2026-12-23T10:15:00.000Z",
  "assets": null,
  "request": {
    "prompt": "A paper boat drifting down a rainy street",
    "aspect_ratio": "16:9",
    "loop": false
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Generation ID, used to poll for the result |
| `state` | `string` | `queued`, `dreaming`, `completed` or `failed` |
| `failure_reason` | `string \| null` | Why it failed, if it did |
| `assets.video` | `string` | Video URL, once `completed` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Basic Video

```json
{
  "apiKey": "{{secrets.lumaApiKey}}",
  "prompt": "A paper boat drifting down a rainy street, cinematic"
}
```

---

### Example: Vertical Looping Clip

```json
{
  "apiKey": "{{secrets.lumaApiKey}}",
  "prompt": "Slow-motion coffee pour, warm morning light",
  "aspectRatio": "9:16",
  "loop": true,
  "seed": 1234
}
```

---

### Example: Get the Video

After a **Delay** of a minute or two, use an **HTTP Request** node:

```text
GET https://api.lumalabs.ai/dream-machine/v1/generations/{{input.id}}
Authorization: Bearer {{secrets.lumaApiKey}}
```

When `state` is `completed`, the file is at `assets.video`. Repeat the check if it's still `dreaming`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Start a video generation with Luma Dream Machine
```

### Common Patterns

- **Generate and fetch:** Luma → Delay → HTTP Request (get generation) → Media Viewer (Video)
- **Idea to clip:** LLM (write prompt) → Luma → Delay → HTTP Request → Storage
- **Batch:** Spreadsheet → Loop → Luma → Database (store `id`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The output has no video URL

**Cause:** Expected — the node only starts the generation.

**Solution:** Poll `GET /generations/{id}` until `state` is `completed`.

#### `Luma Dream Machine API error (Status: 401): ...`

**Cause:** The API key is missing, wrong or revoked.

**Solution:** Check the key and that the secret resolves.

#### `Luma Dream Machine API error (Status: 400): ...`

**Cause:** Luma rejected the body. Common reasons: the prompt was blocked by moderation, `duration` isn't a value the model accepts, or the API version you're on expects fields this node doesn't send (such as `model`).

**Solution:** Read the message. Try without `duration` first. If you need options the node doesn't expose, call the API with an **HTTP Request** node.

#### `Luma Dream Machine API error (Status: 402)` or a credits message

**Cause:** Not enough credits on your Luma account.

**Solution:** Add credits in the Luma dashboard.

#### `Luma Dream Machine API error (Status: 429): ...`

**Cause:** Too many concurrent generations.

**Solution:** Wait for running jobs to finish, or slow down.

#### The poll shows `state: failed`

**Cause:** Luma couldn't render the video. The reason is in `failure_reason`.

**Solution:** Adjust the prompt and try again.

### Error Reference

| Status | Cause | Solution |
|--------|-------|----------|
| `400` | Invalid or blocked request | Read the message |
| `401` | Invalid API key | Check the key |
| `402` | No credits | Top up |
| `429` | Concurrency/rate limit | Slow down |
| `5xx` | Luma service error | Retry later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Poll the generation and download the video
- [Delay](/docs/delay) - Wait between polls
- [Media Viewer](/docs/media-log) - Watch the finished video in the builder
- [Luma API documentation](https://docs.lumalabs.ai/docs/api) - Full reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
