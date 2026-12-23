---
node_id: "leonardo-ai"
title: "Leonardo.ai: Generate Images"
description: "Start an image generation job on Leonardo.ai from a text prompt."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - leonardo
  - leonardo-ai
  - image-generation
  - text-to-image
  - generative-ai
related_nodes:
  - http-request
  - delay
  - function
  - log
---

<!-- SECTION: header -->
# Leonardo.ai: Generate Images

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Start an image generation on [Leonardo.ai](https://leonardo.ai/) from a text prompt, using the model of your choice.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends one request to the Leonardo REST API:

```text
POST https://cloud.leonardo.ai/api/rest/v1/generations
```

The API key goes in an `Authorization: Bearer` header and the parameters in a JSON body.

> **The node does not wait for the images.** Leonardo generates images asynchronously: this call returns a **generation ID** straight away, not the pictures. To fetch the images, call `GET /generations/{generationId}` later — see [Fetch the Images](#example-fetch-the-images).

### Key Features

- **Any Leonardo model:** Pass the model ID you want
- **Size control:** Width and height in pixels
- **Batch:** Request several images in one generation
- **Reproducible:** Fix the seed to get the same image again

### Use Cases

- Produce marketing visuals or product mock-ups from text
- Generate illustrations for articles written by an LLM
- Create concept art or game assets in bulk
- Make thumbnails for social media posts

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Leonardo.ai API key |
| `prompt` | `string` | ✅ Yes | — | Description of the image |
| `modelId` | `string` | ✅ Yes | — | ID of the Leonardo model to use |
| `width` | `number` | ❌ No | `1024` | Width in pixels |
| `height` | `number` | ❌ No | `768` | Height in pixels |
| `numImages` | `number` | ❌ No | `1` | Number of images to generate |
| `guidanceScale` | `number` | ❌ No | — | How closely the image follows the prompt |
| `seed` | `number` | ❌ No | — | Same seed and prompt give the same image |

### Request Body

The parameters map to these API fields:

| Parameter | Sent as |
|-----------|---------|
| `prompt` | `prompt` |
| `modelId` | `modelId` |
| `width` | `width` |
| `height` | `height` |
| `numImages` | `num_images` |
| `guidanceScale` | `guidance_scale` (only when set) |
| `seed` | `seed` (only when set) |

> `0` counts as "not set": a `seed` or `guidanceScale` of `0` is not sent, and a `width`, `height` or `numImages` of `0` falls back to its default.

### Model ID

Find model IDs in the Leonardo web app or with `GET https://cloud.leonardo.ai/api/rest/v1/platformModels`. Each model has its own size limits and supported options.

### API Key

Create a key under **API Access** in your Leonardo account. Store it in Fusion's secret system:

```json
{
  "apiKey": "{{secrets.leonardoApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — bind values with expressions, e.g. `prompt: {{input.prompt}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Leonardo's response, passed through unchanged |
| `error` | `Error` | An authentication, validation or API failure |

### Output Structure

```json
{
  "sdGenerationJob": {
    "generationId": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
    "apiCreditCost": 8
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `sdGenerationJob.generationId` | `string` | ID to fetch the images with |
| `sdGenerationJob.apiCreditCost` | `number` | Credits charged for this generation |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Basic Generation

```json
{
  "apiKey": "{{secrets.leonardoApiKey}}",
  "prompt": "A lighthouse on a cliff at sunset, oil painting",
  "modelId": "<your-model-id>"
}
```

---

### Example: Square, Four Images, Fixed Seed

```json
{
  "apiKey": "{{secrets.leonardoApiKey}}",
  "prompt": "Minimalist logo of a fox, flat vector",
  "modelId": "<your-model-id>",
  "width": 1024,
  "height": 1024,
  "numImages": 4,
  "guidanceScale": 7,
  "seed": 42
}
```

---

### Example: Prompt from a Previous Node

```json
{
  "apiKey": "{{secrets.leonardoApiKey}}",
  "prompt": "{{input.imagePrompt}}",
  "modelId": "<your-model-id>"
}
```

---

### Example: Fetch the Images

After a **Delay** of 20–30 seconds, use an **HTTP Request** node:

```text
GET https://cloud.leonardo.ai/api/rest/v1/generations/{{input.sdGenerationJob.generationId}}
Authorization: Bearer {{secrets.leonardoApiKey}}
```

When `generations_by_pk.status` is `COMPLETE`, the image URLs are in `generations_by_pk.generated_images[].url`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Generate images with Leonardo.ai
```

### Common Patterns

- **Generate and fetch:** Leonardo.ai → Delay → HTTP Request (get generation) → Log
- **Article illustration:** LLM (write prompt) → Leonardo.ai → Delay → HTTP Request → CMS
- **Batch assets:** Spreadsheet rows → Loop → Leonardo.ai → Database (store IDs)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The output has no images

**Cause:** Expected behaviour — the node only starts the generation.

**Solution:** Wait, then fetch `GET /generations/{generationId}` as shown above.

#### `Leonardo.ai API error (Status: 401): ...`

**Cause:** The API key is missing, wrong or revoked.

**Solution:** Check the key and that the secret resolves.

#### `Leonardo.ai API error (Status: 400): ...`

**Cause:** A parameter was rejected — often an unknown `modelId`, or a width/height the model doesn't support.

**Solution:** Check the model ID and use sizes the model accepts (multiples of 8, within its limits).

#### `Leonardo.ai API error (Status: 402)` or a credits message

**Cause:** Not enough API credits.

**Solution:** Top up credits in your Leonardo account.

#### `Leonardo.ai API error (Status: 429): ...`

**Cause:** Rate or concurrency limit reached.

**Solution:** Slow down, or reduce parallel generations.

### Error Reference

| Status | Cause | Solution |
|--------|-------|----------|
| `400` | Invalid parameter or model | Check `modelId` and sizes |
| `401` | Invalid API key | Check the key |
| `402` | No credits | Top up |
| `429` | Rate limit | Slow down |
| `5xx` | Leonardo service error | Retry later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Fetch the finished images
- [Delay](/docs/delay) - Wait for the generation to finish
- [Function](/docs/function) - Extract image URLs
- [Leonardo.ai API reference](https://docs.leonardo.ai/reference) - Full parameter list

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
