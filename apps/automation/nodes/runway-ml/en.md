---
node_id: "runway-ml"
title: "RunwayML: Image to Video"
description: "Generate videos from images using RunwayML Gen-3 API."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - runway
  - video-generation
  - image-to-video
  - gen-3
  - generative
related_nodes:
  - replicate
  - prodia
---

<!-- SECTION: header -->
# RunwayML: Image to Video

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Generate a short video from a still image with the RunwayML Gen-3 API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node turns a still image into a short video with the Gen-3 models of RunwayML. The image gives the first frame and the text describes the motion.

### Use Cases

- Animate a product photograph for a social post.
- Turn an illustration into a short clip for a presentation.
- Produce several motion variants of the same picture.

### How It Works

1. The node sends the image, the motion text and the options with the API key.
2. Runway creates a task and generates the video.
3. The result leaves on `success`; any refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | API key of your Runway account |
| `promptImage` | `string` | Yes | — | The first frame: a link to an image, or the image encoded in base64 |
| `promptText` | `string` | No | — | Description of the motion to apply |
| `model` | `string` | No | `gen3a_turbo` | Model to use |
| `duration` | `number` | No | `5` | Length of the video in seconds, 5 or 10 |
| `ratio` | `select` | No | — | `16:9`, `9:16` or `1:1` |
| `watermark` | `boolean` | No | — | Add the Runway watermark to the video |
| `extend` | `boolean` | No | — | Sent to Runway as `extend` |

### API key

The key comes from the developer portal of Runway, and the API is billed in credits bought by the organisation. A key that works in the web application is not always allowed on the API.

### The starting image

The node makes a video out of an image, not out of a text alone, so `promptImage` is required. Use a link that is reachable from the server; `promptText` then describes how the picture should move.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The generated video, or the task that produces it |
| `error` | `Error` | The key was refused, the image could not be read, or the account has no credits |

### Output Structure

Runway answers with the task it created for the generation, and with the video once it is ready.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Animate an image

```json
{
  "apiKey": "your-api-key",
  "promptImage": "https://example.com/photos/street.jpg",
  "promptText": "slow camera push forward",
  "duration": 5,
  "ratio": "16:9"
}
```

### Image coming from the previous node

```json
{
  "apiKey": "your-api-key",
  "promptImage": "{{input.imageUrl}}",
  "promptText": "{{input.motion}}",
  "duration": 10
}
```

### A vertical video without watermark

```json
{
  "apiKey": "your-api-key",
  "promptImage": "{{input.imageUrl}}",
  "ratio": "9:16",
  "watermark": false
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Animate an image and log the result
```

The workflow is **Manual Trigger -> runway-ml -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `RunwayML API error (Status: 401): Unauthorized` with a valid key

In a test in December 2026, the node returned this error with a key that the Runway API accepted when it was called directly. Creating another key does not fix it. Runway expects requests on `https://api.dev.runwayml.com` with the `X-Runway-Version` header; its documentation lists a wrong hostname among the causes of a `401`. Until the node is fixed, an [HTTP Request](/docs/http-request) node can call that address directly. See the [Runway troubleshooting guide](https://docs.dev.runwayml.com/errors/troubleshooting/).

#### `401` or `403`

The key is wrong, or it is not allowed on the API. The developer portal of Runway issues its own keys, apart from the web application.

#### The account has no credits

Generation is paid for in credits. Without credits the call is refused even though everything else is right.

#### The image cannot be read

`promptImage` must point directly at an image file and be reachable from the server, or carry the image in base64. A link to a page does not work.

#### The duration is refused

The models accept 5 or 10 seconds. Any other value is rejected.

#### The video takes a long time

Generation is counted in minutes, not seconds. Keep the workflow waiting, or split the work in two.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [replicate](/docs/replicate)
- [prodia](/docs/prodia)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
