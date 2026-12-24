---
node_id: "prodia"
title: "Prodia: Generate Images"
description: "Generate images using Prodia API (cheap image generation)."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - prodia
  - image-generation
  - text-to-image
  - ai
  - generative
related_nodes:
  - replicate
  - recraft-ai
---

<!-- SECTION: header -->
# Prodia: Generate Images

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Generate an image from a text prompt with the Prodia API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node generates an image from a text prompt through the Prodia API, a service known for cheap generation.

### Use Cases

- Illustrate an article or a product sheet from its title.
- Generate several variations of the same idea and keep the best one.
- Produce placeholder images for a mockup.

### How It Works

1. The node sends the prompt and the options to Prodia with the API key.
2. Prodia generates the image and answers when the job is done.
3. The image leaves on `success`; any refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | API key of your Prodia account |
| `prompt` | `string` | Yes | — | Description of the image to generate |
| `model` | `string` | No | `v4.5.ckpt` | Name of the model to use |
| `aspectRatio` | `select` | No | `square` | `square`, `portrait` or `landscape` |
| `steps` | `number` | No | — | More steps give more detail and take longer |
| `seed` | `number` | No | — | The same seed with the same prompt gives the same image |

### API key

Create an account on [app.prodia.com](https://app.prodia.com/), then create a token in the [API dashboard](https://app.prodia.com/api). Prodia asks for a **Pro subscription** before a token can be created, so a free account is not enough.

### Model

The default `v4.5.ckpt` is a checkpoint name. The current Prodia documentation names its models by job type instead, for example `inference.flux-2.klein.4b.txt2img.v1`. If the default is refused, check the [Prodia documentation](https://docs.prodia.com/).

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
| `success` | `object` | The generated image, as a link or as encoded data |
| `error` | `Error` | The key was refused, the model is unknown, or the prompt was rejected |

### Output Structure

The node returns what Prodia answers for the job: the image itself and the parameters it was generated with, the seed included, which lets you generate the same image again.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Generate an image

```json
{
  "apiKey": "your-api-key",
  "prompt": "a lighthouse on a cliff at sunrise, wide shot",
  "aspectRatio": "landscape"
}
```

### Prompt coming from the previous node

```json
{
  "apiKey": "your-api-key",
  "prompt": "{{input.prompt}}",
  "steps": 30
}
```

### Generate the same image again

```json
{
  "apiKey": "your-api-key",
  "prompt": "a lighthouse on a cliff at sunrise, wide shot",
  "seed": 1234567
}
```

Keep the seed when you want to compare two prompts on the same base.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Generate an image from a prompt and log the result
```

The workflow is **Manual Trigger -> prodia -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401` or `403`

The key is wrong, or the account has no Pro subscription. The key is read in the Prodia dashboard.

#### The model is unknown

The checkpoint written in `model` is no longer in service. Check the model names in the [Prodia documentation](https://docs.prodia.com/).

#### The image has nothing to do with the prompt

Raise `steps` and write a longer prompt. A short prompt leaves most of the choice to the model.

#### `429 Too Many Requests`

Too many jobs at once for the plan. Put a **Delay** node between two generations.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [replicate](/docs/replicate)
- [recraft-ai](/docs/recraft-ai)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
