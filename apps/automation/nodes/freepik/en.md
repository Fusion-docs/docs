---
node_id: "freepik"
title: "Freepik Node"
description: "Generate images from a text prompt with the Freepik AI text-to-image API (Classic Fast)."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - freepik
  - magnific
  - image-generation
  - text-to-image
  - ai
related_nodes:
  - fal-ai
  - http-request
---

<!-- SECTION: overview -->
# Freepik Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Generate an image from a **text prompt** with the **Freepik AI** text-to-image endpoint (`POST https://api.freepik.com/v1/ai/text-to-image`, also called *Classic Fast*). Freepik's API is now also branded **Magnific** (`docs.magnific.com`); the `api.freepik.com` host still answers.

> **⚠️ Does not work in the current version of the node:** The node sends the key as `Authorization: Bearer <key>`, but Freepik reads it only from the `x-freepik-api-key` header. Every run fails with `401 Unauthorized: No API key provided` (verified on the live API). The `style`, `resolution` and `aspectRatio` fields are also not in Freepik's format. See Troubleshooting. This page documents the official API so the node can be checked once fixed.

### Use Cases

- **Marketing visuals:** Generate an image for a post or a product page from a prompt.
- **Mock-ups:** Quickly create illustrations for presentations.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Freepik API key (**freepik.com/api → API Dashboard → API key**). Freepik expects it in the `x-freepik-api-key` header. |

### Node parameters

| Parameter | Type | Required | Default | Sent as | Description |
|-----------|------|----------|---------|---------|-------------|
| `prompt` | `string` | Yes | — | `prompt` | Description of the image (min. 3 characters). |
| `style` | `enum` | No | `photo` | `style` (top level) | `photo`, `illustration` or `vector`. |
| `resolution` | `enum` | No | `4k` | `resolution` | `1k`, `2k` or `4k`. |
| `aspectRatio` | `enum` | No | — | `aspect_ratio` | `1:1`, `16:9`, `9:16`, `4:3`, `3:4`. |

### Official request format (Freepik API)

| Field | Type | Description |
|-------|------|-------------|
| `prompt` | `string` | Required. Text to generate the image from. |
| `negative_prompt` | `string` | What to avoid in the image. |
| `guidance_scale` | `number` | `0`–`2`. How closely the image follows the prompt. |
| `seed` | `integer` | Same seed + prompt = same image. |
| `num_images` | `integer` | Number of images (1–4). |
| `image.size` | `string` | `square_1_1`, `classic_4_3`, `traditional_3_4`, `widescreen_16_9`, `social_story_9_16`, `standard_3_2`, `portrait_2_3`, `horizontal_2_1`, `vertical_1_2`, `social_post_4_5`. |
| `styling.style` | `string` | e.g. `photo`, `digital-art`, `anime`, `cartoon`, `vector`, `watercolor`… |
| `styling.effects` | `object` | `color`, `lightning`, `framing`. |
| `filter_nsfw` | `boolean` | Filter adult content. |

The node's `style`, `resolution` and `aspect_ratio` are not part of this endpoint: the size must go in `image.size` (e.g. `widescreen_16_9`, not `16:9`) and the style in `styling.style`. `resolution` (`1k/2k/4k`) belongs to other Freepik endpoints such as **Mystic** (`/v1/ai/mystic`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Freepik answer, unchanged. |
| `error` | `Error` | `Freepik API error (Status: <code>): <message>`. |

#### Official response format (shortened)

```json
{
  "data": [
    {
      "base64": "iVBORw0KGgoAAAANSUhEUgAAASwAAAEsAQAAAABRBrPY...",
      "has_nsfw": false
    }
  ],
  "meta": {
    "image": {
      "size": "square_1_1",
      "width": 1024,
      "height": 1024
    },
    "seed": 42,
    "guidance_scale": 2,
    "prompt": "Crazy dog in the space",
    "num_inference_steps": 8
  }
}
```

The image is returned as **base64** in `data[].base64` (no URL). Decode it or send it to a node that accepts base64 to save it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate an image with Freepik
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Freepik Node Node:** Generates an image from a prompt.
3. **Log Node:** Displays the result.

### Example Configurations

#### Photo, landscape

```json
{
  "apiKey": "{{ secrets.FREEPIK_API_KEY }}",
  "prompt": "A cozy coffee shop at sunrise, soft light",
  "style": "photo",
  "resolution": "2k",
  "aspectRatio": "16:9"
}
```

#### Working call with the HTTP Request node (official format)

```json
{
  "method": "POST",
  "url": "https://api.freepik.com/v1/ai/text-to-image",
  "headers": {
    "x-freepik-api-key": "{{ secrets.FREEPIK_API_KEY }}",
    "Content-Type": "application/json"
  },
  "body": {
    "prompt": "A cozy coffee shop at sunrise, soft light",
    "num_images": 1,
    "image": {
      "size": "widescreen_16_9"
    },
    "styling": {
      "style": "photo"
    }
  }
}
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Each generation uses credits on your Freepik account.
- Check the Freepik license terms before using generated images commercially.
- Do not put personal data in prompts.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Freepik API error (Status: 401): Unauthorized: No API key provided`
- **Cause:** The node sends the key in `Authorization: Bearer …`. Freepik only reads `x-freepik-api-key`.
- **Solution:** No fix in the node. Use the HTTP Request node with the header `x-freepik-api-key` (see Workflow Example).

#### `401 ... The provided API key is invalid`
- **Cause:** Wrong or revoked key (when sent in the right header).
- **Solution:** Check the key in the Freepik / Magnific API dashboard.

#### `400` / size or style not applied
- **Cause:** `aspect_ratio: "16:9"`, `style` and `resolution` are not fields of this endpoint.
- **Solution:** Use `image.size` (`widescreen_16_9`…) and `styling.style` as in the official format.

#### `402` / `429`
- **Cause:** No credits left, or too many requests.
- **Solution:** Add credits or slow down.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
