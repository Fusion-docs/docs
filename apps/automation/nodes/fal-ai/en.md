---
node_id: "fal-ai"
title: "Fal.ai Node"
description: "Send a text-to-image request (Flux and other fal.ai models) to the fal.ai queue and get back the request ID and the status and result URLs."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - fal-ai
  - flux
  - image-generation
  - text-to-image
  - ai
related_nodes:
  - http-request
  - freepik
---

<!-- SECTION: overview -->
# Fal.ai Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send a **text-to-image** request to **fal.ai**, a hosted platform for generative models (Flux, SDXL, Recraft…). The node submits the prompt to the fal.ai **queue** (`https://queue.fal.run/{model}`). By default it uses `fal-ai/flux/dev`.

> **Important:** The node only **submits** the request. It returns the queue receipt (`request_id`, `status_url`, `response_url`), **not the image**. To get the image, call `response_url` with an HTTP Request node once the status is `COMPLETED` (see the example workflow).

### Use Cases

- **Marketing visuals:** Generate an image for each product or post from a prompt.
- **Batch generation:** Queue many prompts and collect the results later.
- **Prototyping:** Try different fal.ai models by changing the `model` path.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | fal.ai API key (**Dashboard → Keys**). Sent as `Authorization: Key <apiKey>`. |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `prompt` | `string` | Yes | — | Description of the image. |
| `model` | `string` | No | `fal-ai/flux/dev` | fal.ai model ID, e.g. `fal-ai/flux/schnell`, `fal-ai/flux-pro/v1.1`, `fal-ai/fast-sdxl`. |
| `imageSize` | `enum` | No | model default | `square_hd`, `square`, `portrait_4_3`, `portrait_16_9`, `landscape_4_3`, `landscape_16_9`. Sent as `image_size`. |
| `numInferenceSteps` | `number` | No | `28` | Number of steps. Always sent as `num_inference_steps`. More steps: more detail, slower. |
| `guidanceScale` | `number` | No | model default | How closely the image follows the prompt. Sent as `guidance_scale`. |
| `seed` | `number` | No | random | Same seed + same prompt + same model gives the same image. |

The node only sends these five fields. Other model options (number of images, output format, safety checker…) are not available. A value of `0` for `guidanceScale` or `seed` is not sent.

Always-sent `num_inference_steps` suits Flux dev. Some models do not accept it or limit it (e.g. `fal-ai/flux/schnell` works best with 1–4 steps): set `numInferenceSteps` to a value the model accepts.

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
| `success` | `object` | The fal.ai queue receipt (below). |
| `error` | `Error` | `Fal.ai API error (Status: <code>): <detail>`. |

#### Queue receipt

```json
{
  "status": "IN_QUEUE",
  "request_id": "764cabcf-b745-4b3e-ae38-1200304cf45b",
  "response_url": "https://queue.fal.run/fal-ai/flux/requests/764cabcf-b745-4b3e-ae38-1200304cf45b",
  "status_url": "https://queue.fal.run/fal-ai/flux/requests/764cabcf-b745-4b3e-ae38-1200304cf45b/status",
  "cancel_url": "https://queue.fal.run/fal-ai/flux/requests/764cabcf-b745-4b3e-ae38-1200304cf45b/cancel",
  "queue_position": 0
}
```

`status_url` and `response_url` use the model owner and app only (`fal-ai/flux`), not the full model path. Use them as they are; do not build them yourself.

#### Result from `response_url` (once `COMPLETED`)

```json
{
  "images": [
    {
      "url": "https://fal.media/files/.../image.jpg",
      "width": 1024,
      "height": 768,
      "content_type": "image/jpeg"
    }
  ],
  "seed": 42,
  "has_nsfw_concepts": [
    false
  ],
  "prompt": "A cozy coffee shop at sunrise, watercolor style"
}
```

Both follow-up calls need the header `Authorization: Key <apiKey>`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate an image with fal.ai
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Fal.ai Node Node:** Submits a Flux prompt to the fal.ai queue.
3. **Log Node:** Displays the result.

### Example Configurations

#### Flux dev, landscape

```json
{
  "apiKey": "{{ secrets.FAL_KEY }}",
  "prompt": "A cozy coffee shop at sunrise, watercolor style",
  "imageSize": "landscape_4_3",
  "numInferenceSteps": 28,
  "guidanceScale": 3.5,
  "seed": 42
}
```

#### Fast draft with Flux schnell

```json
{
  "apiKey": "{{ secrets.FAL_KEY }}",
  "model": "fal-ai/flux/schnell",
  "prompt": "{{ input.prompt }}",
  "imageSize": "square_hd",
  "numInferenceSteps": 4
}
```

#### Get the image (HTTP Request node after a wait)

```json
{
  "method": "GET",
  "url": "{{ input.response_url }}",
  "headers": {
    "Authorization": "Key {{ secrets.FAL_KEY }}"
  }
}
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Each request costs credits on your fal.ai account, even if you never read the result.
- Image URLs on `fal.media` are public: anyone with the link can open them.
- Do not put personal data in prompts.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fal.ai API error (Status: 401)` / `403`
- **Cause:** Wrong or revoked API key, or a key without the API permission.
- **Solution:** Create a key with the **API** preset in the fal.ai dashboard.

#### `Fal.ai API error (Status: 404)`
- **Cause:** Wrong `model` path.
- **Solution:** Copy the model ID from its fal.ai page (e.g. `fal-ai/flux/dev`).

#### `Fal.ai API error (Status: 422)`
- **Cause:** A value the model does not accept (e.g. too many steps, or `image_size` not supported).
- **Solution:** Check the model's input schema on fal.ai and adjust `numInferenceSteps`, `imageSize` or `guidanceScale`.

#### `Fal.ai API error (Status: 402)` / balance error
- **Cause:** No credits left.
- **Solution:** Add credits to your fal.ai account.

#### The output has no image
- **Cause:** The node only returns the queue receipt.
- **Solution:** Call `status_url` until `status` is `COMPLETED`, then call `response_url` with an HTTP Request node. `COMPLETED` is also used for failed requests: check the result for an `error` field.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
