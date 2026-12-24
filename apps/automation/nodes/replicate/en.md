---
node_id: "replicate"
title: "Replicate: Generate Content"
description: "Generate images, videos, or other content using Replicate API (Flux, SDXL, etc.)."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - replicate
  - models
  - image-generation
  - video-generation
  - inference
  - api
related_nodes:
  - prodia
  - recraft-ai
---

<!-- SECTION: header -->
# Replicate: Generate Content

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Run any model hosted on Replicate and read its prediction, by version id or by owner and name.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs a model hosted on Replicate and returns its prediction. Replicate hosts thousands of models, image, video, audio and text, each with its own inputs.

### Use Cases

- Generate an image or a video with a model that Fusion has no node for.
- Try several models on the same input and compare them.
- Run a published model of your own without hosting it.

### How It Works

1. The node names the model, by version id or by owner and name.
2. It sends the `input` object and Replicate starts the prediction. The node does not wait for the result.
3. The prediction leaves on `success`, usually while it is still running; any refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | API token of your Replicate account |
| `modelType` | `select` | No | `community` | `community` runs a model by version id, `official` runs it by owner and name |
| `version` | `string` | No | — | Version id of the model, for `community` |
| `modelOwner` | `string` | No | — | Owner of the model, for `official`, for example `black-forest-labs` |
| `modelName` | `string` | No | — | Name of the model, for `official`, for example `flux-dev` |
| `input` | `object` | Yes | — | The inputs of the model itself, as JSON |
| `webhook` | `string` | No | — | Your URL, called by Replicate when the run is finished |
| `webhookEventsFilter` | `array` | No | — | Which events to send, for example `["completed"]` |

### Choosing the model

The two ways cannot be mixed. With `community`, fill `version` with the long version id read on the page of the model. With `official`, fill `modelOwner` and `modelName` and leave `version` empty.

### The `input` object

Every model has its own inputs: a text model expects `prompt`, an image model may expect `image` and `width`. The page of the model on Replicate lists them, and the node sends the object as it is.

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
| `success` | `object` | The prediction that was started, often not finished yet |
| `error` | `Error` | The token was refused, the model was not found, or an input is missing |

### Output Structure

Replicate answers with a prediction: its `id`, its `status`, the `input` it was run with and the `output` of the model, whose shape depends entirely on the model, often a link to a generated file.

The node returns as soon as the prediction is created. With `flux-dev`, the answer looked like this:

```json
{
  "id": "your-prediction-id",
  "model": "black-forest-labs/flux-dev",
  "version": null,
  "input": { "prompt": "a paper boat on a still lake" },
  "logs": "",
  "output": null,
  "error": null,
  "status": "processing",
  "created_at": "2026-12-24T13:07:55.499Z",
  "urls": {
    "get": "https://api.replicate.com/v1/predictions/your-prediction-id",
    "cancel": "https://api.replicate.com/v1/predictions/your-prediction-id/cancel"
  }
}
```

To read the result, call the address in `urls.get` a little later with the same API token, or set `webhook`. `output` is filled once `status` is `succeeded`.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### An official model

```json
{
  "apiKey": "your-api-token",
  "modelType": "official",
  "modelOwner": "black-forest-labs",
  "modelName": "flux-dev",
  "input": { "prompt": "a paper boat on a still lake" }
}
```

### A community model by version

```json
{
  "apiKey": "your-api-token",
  "modelType": "community",
  "version": "the-long-version-id",
  "input": { "prompt": "{{input.prompt}}", "num_outputs": 2 }
}
```

### Receive the result on a webhook

```json
{
  "apiKey": "your-api-token",
  "modelType": "official",
  "modelOwner": "black-forest-labs",
  "modelName": "flux-dev",
  "input": { "prompt": "{{input.prompt}}" },
  "webhook": "https://example.com/hooks/replicate",
  "webhookEventsFilter": ["completed"]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Run a model on Replicate and log the prediction
```

The workflow is **Manual Trigger -> replicate -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401 Unauthorized`

The token is wrong. It is read in the account settings of Replicate.

#### `402` or a billing error

New accounts are billed through prepaid credit, so most models need a credit purchase first. The models of the [Try for Free](https://replicate.com/collections/try-for-free) collection, such as `black-forest-labs/flux-dev`, accept a limited number of runs without one.

#### `404 Not Found`

The version id, or the pair owner and name, does not exist. Check that `modelType` matches the fields you filled: a version id with `official` is ignored.

#### `422 Unprocessable Entity`

The `input` object does not match the model: a required input is missing, or a name is misspelled. The page of the model lists them.

#### `output` is `null` and `status` is `processing`

This is expected: the node returns before the model has finished. Read the address in `urls.get` later, or use `webhook` to receive the result.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [prodia](/docs/prodia)
- [recraft-ai](/docs/recraft-ai)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
