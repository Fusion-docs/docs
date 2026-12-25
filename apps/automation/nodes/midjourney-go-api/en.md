---
node_id: "midjourney-go-api"
title: "Midjourney (via GoAPI): Generate Images"
description: "Start a Midjourney image generation through GoAPI from a text prompt."
category: "AI"
subcategory: "Image Generation"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - ai
  - image
  - midjourney
  - goapi
  - generation
related_nodes:
  - kling-ai-image-generation
---

<!-- SECTION: header -->
# Midjourney (via GoAPI): Generate Images

> **Category:** AI | **Type:** Action Node

Create images with [Midjourney](https://www.midjourney.com/) through [GoAPI](https://goapi.ai/), a service that gives API access to Midjourney.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Midjourney (via GoAPI)** node sends your prompt to the GoAPI `imagine` endpoint and returns GoAPI's answer. Midjourney works in the background: the answer holds a `task_id` you use to follow the job and get the images.

### Key Features

- **Text to image** with Midjourney
- **fast** or **relax** mode
- **Aspect ratio** and **version** options

### Use Cases

- Create visuals for social media posts
- Make illustrations for blog articles
- Produce product concept images

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | GoAPI API key |
| `prompt` | `string` | ✅ Yes | — | Description of the image |
| `processMode` | `enum` | ❌ No | `fast` | `fast`, or `relax` (slower, cheaper) |
| `aspectRatio` | `string` | ❌ No | — | Shape of the image, e.g. `16:9`, `1:1`, `9:16` |
| `version` | `string` | ❌ No | — | Midjourney version, e.g. `6` |

### Get Your API Key

1. Create an account on [goapi.ai](https://goapi.ai/).
2. Open the **Workspace** and copy your API key.
3. Add credit: each generation is paid.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | GoAPI answer with the `task_id` |
| `error` | `object` | `Midjourney GoAPI error (Status: <code>): <message>` |

### Output Example

```json
{
  "task_id": "1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
  "status": "pending",
  "message": "success"
}
```

The images are ready later, in the GoAPI task.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Wide Banner

```json
{
  "apiKey": "",
  "prompt": "A sunrise over the Atlas mountains, watercolor style",
  "processMode": "fast",
  "aspectRatio": "16:9",
  "version": "6"
}
```

### Example: Cheaper Square Image

```json
{
  "apiKey": "",
  "prompt": "Minimalist logo of a coffee cup, flat design",
  "processMode": "relax",
  "aspectRatio": "1:1"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Midjourney image via GoAPI
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Midjourney (via GoAPI): Generate Images** sends the prompt to GoAPI.
3. **Log** shows GoAPI's answer and the `task_id`.

Set your GoAPI API key, then run the workflow. Each run uses GoAPI credit.

### Common Patterns

- **Form Trigger → Midjourney**: generate from a prompt typed by a user
- **LLM → Midjourney**: let an AI write the prompt

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Midjourney GoAPI error (Status: 401): Invalid API key`

**Cause:** Missing or wrong API key.

**Solution:** Copy the key again from the GoAPI workspace.

#### Error about credit or quota

**Cause:** No credit left on the GoAPI account.

**Solution:** Add credit, or use `relax` mode.

#### The prompt is refused

**Cause:** Midjourney blocks some words and topics.

**Solution:** Rewrite the prompt.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Kling AI Image Generation](/docs/kling-ai-image-generation) - Create images with Kling AI

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
