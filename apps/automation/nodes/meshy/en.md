---
node_id: "meshy"
title: "Meshy: Generate 3D Models"
description: "Generate 3D models from text or an image with Meshy, refine previews with textures, and wait for the finished model files."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - meshy
  - 3d
  - text-to-3d
  - image-to-3d
  - 3d-model
  - generative-ai
related_nodes:
  - meshy-colored
  - media-log
  - http-request
  - log
---

<!-- SECTION: header -->
# Meshy: Generate 3D Models

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Create 3D models with [Meshy](https://www.meshy.ai/) — from a text prompt or a picture — and refine a preview into a textured model. The node waits until the model is ready and returns its download links (GLB, FBX, OBJ, USDZ).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node works in two steps:

1. **Create a task**

   ```text
   POST https://api.meshy.ai/openapi/v2/text-to-3d   (text_to_3d, refine)
   POST https://api.meshy.ai/openapi/v2/image-to-3d  (image_to_3d)
   ```

2. **Wait for it.** Every 2 seconds the node checks `GET .../{taskId}` until the task is `SUCCEEDED`, `FAILED` or `EXPIRED`. It gives up after 180 checks (about **6 minutes**).

The API key is sent as `Authorization: Bearer`. On success, the node returns Meshy's full task object.

### Task Types

| `taskType` | What it does |
|------------|--------------|
| `text_to_3d` | Builds an **untextured preview** mesh from a prompt (`mode: preview`) |
| `refine` | Adds **textures** to a `text_to_3d` preview (`mode: refine`, PBR on) |
| `image_to_3d` | Builds a textured model from one image (PBR on) |

The usual flow for text is **preview first, then refine**: check the preview's shape, then spend credits on texturing only the ones you like.

### Key Features

- **Text or image** input
- **Refinement** of previews into textured PBR models
- **Waits for completion** — no polling node needed
- **Mesh control:** Quad or triangle topology and a target polygon count
- **Several formats** in the result: GLB, FBX, OBJ, USDZ

### Use Cases

- Generate game props or prototype assets from a description
- Turn a product photo into a 3D model for AR or e-commerce
- Produce 3D content in bulk from a spreadsheet of prompts
- Preview ideas before commissioning a 3D artist

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Meshy API key |
| `taskType` | `enum` | ❌ No | `text_to_3d` | `text_to_3d`, `image_to_3d` or `refine` |
| `prompt` | `string` | For `text_to_3d` | — | Description of the model |
| `artStyle` | `enum` | ❌ No | `realistic` | `realistic`, `sculpture` or `pbr` |
| `imageUrl` | `string` | For `image_to_3d` | — | Public URL of the image |
| `previewTaskId` | `string` | For `refine` | — | ID of the preview task to refine |
| `negativePrompt` | `string` | ❌ No | — | What to avoid |
| `seed` | `number` | ❌ No | — | Same seed and prompt give the same model |
| `aiModel` | `enum` | ❌ No | `latest` | `meshy-4` or `latest` (the newest Meshy model) |
| `topology` | `enum` | ❌ No | `triangle` | Mesh made of `quad`s or `triangle`s |
| `targetPolycount` | `number` | ❌ No | `30000` | Number of polygons, `100` to `300000` |

### Which Parameters Each Task Uses

| Parameter | `text_to_3d` | `image_to_3d` | `refine` |
|-----------|:---:|:---:|:---:|
| `prompt` | ✅ required | — | — |
| `artStyle` | ✅ | — | — |
| `negativePrompt` | ✅ | — | — |
| `seed` | ✅ | — | — |
| `imageUrl` | — | ✅ required | — |
| `previewTaskId` | — | — | ✅ required |
| `aiModel` | ✅ | ✅ | — |
| `topology` | ✅ | ✅ | — |
| `targetPolycount` | ✅ | ✅ | — |

Parameters marked "—" are ignored for that task type. A `seed` of `0` is treated as not set.

### Refining a Preview

`previewTaskId` is the `id` returned by a **successful `text_to_3d`** run. Chain two Meshy nodes:

```json
{
  "taskType": "refine",
  "previewTaskId": "{{input.id}}"
}
```

Previews from `image_to_3d` can't be refined this way — that task is already textured.

### API Key

Create a key under **API Keys** in your [Meshy account](https://www.meshy.ai/settings/api). Store it in Fusion's secret system:

```json
{
  "apiKey": "{{secrets.meshyApiKey}}"
}
```

> ⚠️ Never save a real API key inside a workflow file. Every task consumes Meshy credits.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — bind values with expressions, e.g. `previewTaskId: {{input.id}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The finished Meshy task, passed through unchanged |
| `error` | `Error` | A creation, polling, failure or timeout error |

### Output Structure

```json
{
  "id": "018a210d-8ba4-705c-b111-1f1776f7f578",
  "mode": "preview",
  "status": "SUCCEEDED",
  "progress": 100,
  "prompt": "a medieval wooden treasure chest",
  "art_style": "realistic",
  "model_urls": {
    "glb": "https://assets.meshy.ai/.../model.glb",
    "fbx": "https://assets.meshy.ai/.../model.fbx",
    "obj": "https://assets.meshy.ai/.../model.obj",
    "usdz": "https://assets.meshy.ai/.../model.usdz"
  },
  "thumbnail_url": "https://assets.meshy.ai/.../preview.png",
  "video_url": "https://assets.meshy.ai/.../output.mp4",
  "texture_urls": [],
  "created_at": 1766484000000,
  "finished_at": 1766484090000
}
```

| Field | Description |
|-------|-------------|
| `id` | Task ID — use it as `previewTaskId` to refine |
| `model_urls` | Download links per format |
| `thumbnail_url` | Preview image |
| `texture_urls` | Texture maps (after `refine` or `image_to_3d`) |

> Meshy's asset links expire after a while. Download the files you want to keep.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Text to 3D Preview

```json
{
  "apiKey": "{{secrets.meshyApiKey}}",
  "taskType": "text_to_3d",
  "prompt": "a medieval wooden treasure chest with iron bands",
  "artStyle": "realistic",
  "negativePrompt": "low quality, blurry",
  "topology": "quad",
  "targetPolycount": 20000
}
```

---

### Example: Refine the Preview

Connect a second Meshy node to the first one's `success` output:

```json
{
  "apiKey": "{{secrets.meshyApiKey}}",
  "taskType": "refine",
  "previewTaskId": "{{input.id}}"
}
```

---

### Example: Image to 3D

```json
{
  "apiKey": "{{secrets.meshyApiKey}}",
  "taskType": "image_to_3d",
  "imageUrl": "https://example.com/products/sneaker.png",
  "targetPolycount": 50000
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a 3D model with Meshy
```

### Common Patterns

- **Preview then texture:** Meshy (`text_to_3d`) → Meshy (`refine`) → Media Viewer (`3d_viewer`)
- **Photo to model:** Storage (image URL) → Meshy (`image_to_3d`) → HTTP Request (download GLB) → Storage
- **Bulk assets:** Spreadsheet of prompts → Loop → Meshy → Database (store `model_urls`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Prompt is required for text_to_3d.` / `Image URL is required for image_to_3d.` / `Preview Task ID is required for refinement.`

**Cause:** The field the chosen task type needs is empty.

**Solution:** See [Which Parameters Each Task Uses](#which-parameters-each-task-uses).

#### `Meshy API Error (Status: 401): ...`

**Cause:** Invalid or missing API key.

**Solution:** Check the key and that the secret resolves.

#### `Meshy API Error (Status: 402): ...`

**Cause:** Not enough credits.

**Solution:** Top up your Meshy account.

#### `Meshy API Error (Status: 400): ...`

**Cause:** A rejected value — for example `targetPolycount` out of range, an image URL Meshy can't download, or a `previewTaskId` that isn't a finished `text_to_3d` preview.

**Solution:** Read the message and fix the value. Image URLs must be public.

#### `Meshy API Error (Status: 404)` for `image_to_3d`

**Cause:** Meshy could not find the image-to-3D endpoint for your account.

**Solution:** Check in your Meshy account that Image to 3D is available on your plan, then retry.

#### `Task failed with status: FAILED. Message: ...`

**Cause:** Meshy couldn't generate the model.

**Solution:** Simplify the prompt or use a clearer image (one object, plain background).

#### `Task timed out while polling.`

**Cause:** The task took longer than about 6 minutes. It may still finish on Meshy's side.

**Solution:** Retrieve it later with `GET /openapi/v2/text-to-3d/{id}` via an **HTTP Request** node, or lower `targetPolycount`.

#### `Polling failed (<status>): ...`

**Cause:** A status check failed — network issue or rate limit.

**Solution:** Retry the run.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `... is required ...` | Missing field for task type | Fill it in |
| `Meshy API Error (Status: 401)` | Bad key | Check the key |
| `Meshy API Error (Status: 402)` | No credits | Top up |
| `Meshy API Error (Status: 400)` | Invalid value | Read the message |
| `Task failed with status: FAILED / EXPIRED` | Generation failed | Adjust inputs |
| `Task timed out while polling.` | Over ~6 minutes | Fetch it later |
| `Polling failed (...)` | Status check failed | Retry |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Meshy Colored](/docs/meshy-colored) - Another Meshy generation node
- [Media Viewer](/docs/media-log) - Preview the model with the 3D viewer
- [HTTP Request](/docs/http-request) - Download the model files
- [Meshy API documentation](https://docs.meshy.ai/) - Full API reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
