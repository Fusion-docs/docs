---
node_id: "recraft-ai"
title: "Recraft AI: Generate Vector/Image"
description: "Generate vector graphics or images using Recraft AI API."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - recraft
  - image-generation
  - vector
  - svg
  - design
  - generative
related_nodes:
  - prodia
  - replicate
---

<!-- SECTION: header -->
# Recraft AI: Generate Vector/Image

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Generate a raster image or a true SVG vector from a text prompt with the Recraft API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node generates an image, raster or vector, from a text prompt with the Recraft API. Unlike most image nodes it can answer with an SVG file.

### Use Cases

- Generate an icon or an illustration that has to stay sharp at any size.
- Produce a picture for a page, in the shape the layout needs.
- Try a visual idea in several styles before drawing it.

### How It Works

1. The node sends the prompt, the style, the format and the shape with the API key.
2. Recraft generates the image.
3. The image leaves on `success`; any refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | API key of your Recraft account |
| `prompt` | `string` | Yes | — | Description of the image to generate |
| `style` | `select` | No | `vector_illustration` | `vector_illustration`, `3d_render`, `photography`, `digital_art` |
| `format` | `select` | No | `svg` | `svg`, `png` or `jpg` |
| `aspectRatio` | `select` | No | — | `1:1`, `16:9`, `9:16`, `4:3` or `3:4` |

### API key

The key is created in the Recraft account, under the API section. The API is billed apart from the subscription of the web application: the free plan of the studio does not cover API calls, which are paid for with prepaid units.

### Vector output

With `format: svg` and `style: vector_illustration` the answer is a true vector file, which can be scaled without loss. That is the reason to pick this node over a raster generator.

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
| `success` | `object` | The generated image |
| `error` | `Error` | The key was refused, or the request is not covered by the plan |

### Output Structure

The node returns what Recraft answers for the generation: the image, as a link or as data, in the format asked for.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### A vector illustration

```json
{
  "apiKey": "your-api-key",
  "prompt": "a flat illustration of a delivery van, two colours",
  "style": "vector_illustration",
  "format": "svg"
}
```

### A photograph in 16:9

```json
{
  "apiKey": "your-api-key",
  "prompt": "an empty meeting room, morning light",
  "style": "photography",
  "format": "png",
  "aspectRatio": "16:9"
}
```

### Prompt coming from the previous node

```json
{
  "apiKey": "your-api-key",
  "prompt": "{{input.prompt}}",
  "style": "digital_art"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Generate an illustration and log the result
```

The workflow is **Manual Trigger -> recraft-ai -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Recraft AI API error (Status: 404): Not Found`

The address called by the node was not found on the Recraft side. In a test in December 2026 with an API key set, the node returned this error with both SVG and PNG output, so changing the style or the format does not fix it. The current address is in the [Recraft API reference](https://www.recraft.ai/docs/api-reference/endpoints); an **HTTP Request** node can call it directly.

#### `401` or `402`

The key is wrong, or the account has no API units left. API units are bought apart from the subscription of the web application.

#### The SVG is not really a vector

Ask for `format: svg` together with `style: vector_illustration`. The other styles are raster even when the format says otherwise.

#### The shape is ignored

Not every style accepts every ratio. Leave `aspectRatio` empty to let the service pick, then set it again once the rest works.

#### `429 Too Many Requests`

Too many generations at once. Put a **Delay** node between two calls.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [prodia](/docs/prodia)
- [replicate](/docs/replicate)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
