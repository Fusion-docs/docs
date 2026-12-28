---
node_id: "google-gemini-image"
title: "Google Gemini: Generate Images"
description: "Create images from a text prompt with Google Gemini or Imagen."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - gemini
  - imagen
  - image-generation
  - ai
related_nodes:
  - google-speech
  - google-cloud-storage
  - schedule-trigger
---

<!-- SECTION: header -->
# Google Gemini: Generate Images

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Create images from a text prompt with Google Gemini or Imagen.

> ⚠️ **This node was not tested.** Image generation needs a paid Gemini API project, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

> ⚠️ **Check the model before you run.** Google publishes the [list of deprecated models](https://ai.google.dev/gemini-api/docs/deprecations). It announces the shutdown of Gemini 2.5 Flash Image for 15 March 2027, and lists `imagen-3.0-generate-002` as already shut down.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Gemini: Generate Images** node sends your text to Google and returns a generated image. With `useImagen` off it uses a Gemini model; with `useImagen` on it uses the Imagen route.

### Use Cases

- Create an illustration for a message or a page
- Produce several visuals from a list of descriptions

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

Create a key in [Google AI Studio](https://aistudio.google.com/apikey) in a project with billing. See the [prices](https://ai.google.dev/gemini-api/docs/pricing).

> ⚠️ Keep your key private. Remove it before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | ✅ Yes | — | Gemini API key |
| `prompt` | `string` | ✅ Yes | — | Description of the image |
| `model` | `string` | ❌ No | `gemini-2.5-flash-image` | Model to use |
| `useImagen` | `boolean` | ❌ No | `false` | Use the Imagen route |
| `temperature` | `number` | ❌ No | `0.9` | How much the result varies |
| `sampleCount` | `number` | ❌ No | `1` | Number of images asked for |
| `aspectRatio` | `enum` | ❌ No | `1:1` | `1:1`, `16:9`, `9:16`, `4:3` or `3:4` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The generated image data or a reference to it |
| `error` | `Error` | The request failed or a setting is wrong |

The format of the image in the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: One Square Image

```json
{
  "prompt": "A small friendly blue robot on a white background, flat illustration, no text",
  "model": "gemini-2.5-flash-image",
  "useImagen": false,
  "temperature": 0.9,
  "sampleCount": 1,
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
title: Generate an image
```

1. Open the node and put your key in `apiKey`.
2. Check that `model` is still available.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The key is refused

**Cause:** The key is wrong, or the project has no paid access to the model.

**Solution:** Check the key and the billing of the project.

#### The model is not found

**Cause:** The model was retired.

**Solution:** Choose a current model.

#### No image is returned

**Cause:** A quota or a safety rule stopped the request.

**Solution:** Read the error message and change the prompt or wait.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Speech-to-Text](/docs/google-speech) - Turn speech into text
- [Google Cloud Storage](/docs/google-cloud-storage) - Store the generated files
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
