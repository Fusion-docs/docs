---
node_id: "get-img-ai"
title: "GetImg.ai Node"
description: "Generate an image from a text prompt with the getimg.ai Stable Diffusion text-to-image API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - getimg
  - stable-diffusion
  - image-generation
  - text-to-image
  - ai
related_nodes:
  - fal-ai
  - freepik
---

<!-- SECTION: overview -->
# GetImg.ai Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Generate an image from a **text prompt** with **getimg.ai** and its Stable Diffusion endpoint (`POST https://api.getimg.ai/v1/stable-diffusion/text-to-image`). The image comes back directly in the answer, as **base64**, with the seed used and the cost of the request.

The node uses getimg.ai's default Stable Diffusion model (there is no model field).

### Use Cases

- **Content creation:** Generate illustrations for posts or articles.
- **Prototyping:** Create quick visuals for mock-ups and presentations.
- **Variations:** Re-run the same prompt with different seeds.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | getimg.ai API key (**dashboard.getimg.ai → API keys**). Sent as `Authorization: Bearer <apiKey>`. |

### Parameters

| Parameter | Type | Required | Default | Sent as | Description |
|-----------|------|----------|---------|---------|-------------|
| `prompt` | `string` | Yes | — | `prompt` | Description of the image. |
| `steps` | `number` | No | `25` | `steps` | Denoising steps. More steps: more detail, slower. |
| `guidance` | `number` | No | `7.5` | `guidance` | How closely the image follows the prompt. |
| `outputFormat` | `enum` | No | `jpeg` | `output_format` | `jpeg`, `png` or `webp`. |
| `width` | `number` | No | model default (512) | `width` | Width in pixels. Use a multiple of 64. |
| `height` | `number` | No | model default (512) | `height` | Height in pixels. Use a multiple of 64. |
| `seed` | `number` | No | random | `seed` | Same seed + same prompt + same settings = same image. |

A value of `0` for `steps` or `guidance` is replaced by the default, and `0` for `seed`, `width` or `height` is not sent. Other API options (`negative_prompt`, `model`, `scheduler`…) are not available in the node.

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
| `success` | `object` | The getimg.ai answer, unchanged. |
| `error` | `Error` | `GetImg.ai API error (Status: <code>): <message>`. |

#### Output format

```json
{
  "image": "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT...",
  "seed": 42,
  "cost": 0.00663552
}
```

| Field | Description |
|-------|-------------|
| `image` | The image as base64 (no `data:` prefix), in the chosen `outputFormat`. |
| `seed` | Seed used. Reuse it to get the same image. |
| `cost` | Price of the request in USD, taken from your getimg.ai balance. |

To show or save the image, decode the base64 or add the prefix `data:image/jpeg;base64,` (or `png` / `webp`).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate an image with getimg.ai
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **GetImg.ai Node Node:** Generates an image from a prompt.
3. **Log Node:** Displays the result.

### Example Configurations

#### Basic image

```json
{
  "apiKey": "{{ secrets.GETIMG_API_KEY }}",
  "prompt": "A lighthouse on a cliff at sunset, oil painting"
}
```

#### PNG, landscape, fixed seed

```json
{
  "apiKey": "{{ secrets.GETIMG_API_KEY }}",
  "prompt": "{{ input.prompt }}",
  "steps": 30,
  "guidance": 7,
  "outputFormat": "png",
  "width": 768,
  "height": 512,
  "seed": 12345
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Each request is charged to your getimg.ai balance (see `cost`).
- The base64 image can be large: avoid logging it in full.
- Do not put personal data in prompts, and check getimg.ai's terms for commercial use.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `GetImg.ai API error (Status: 401): Incorrect API key provided`
- **Cause:** Wrong or revoked key.
- **Solution:** Create or copy a key in the getimg.ai dashboard.

#### `GetImg.ai API error (Status: 400)`
- **Cause:** Invalid value, e.g. `width` / `height` not supported by the model, or `steps` / `guidance` out of range.
- **Solution:** Use multiples of 64 up to 1024 px and usual values (steps 20–50, guidance 5–10).

#### `GetImg.ai API error (Status: 402)` / quota error
- **Cause:** Not enough balance.
- **Solution:** Add credits to your getimg.ai account.

#### The image does not display
- **Cause:** `image` is raw base64.
- **Solution:** Add the `data:image/<format>;base64,` prefix or decode it to a file.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
