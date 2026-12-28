---
node_id: "tripo-ai"
title: "Tripo AI: Generate 3D Models"
description: "Create a 3D model from a text or an image with Tripo AI."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - tripo
  - 3d
  - 3d-models
  - ai
  - image-to-3d
related_nodes:
  - meshy
  - schedule-trigger
---

<!-- SECTION: header -->
# Tripo AI: Generate 3D Models

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Create a 3D model from a text or an image with Tripo AI.

> ⚠️ **The Tripo API is paid.** You [add money to your account](https://developers.tripo3d.ai/pricing) first, from $1. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Tripo AI** node sends a text or an image to Tripo, waits until the 3D model is ready, and returns the result.

### Use Cases

- Create a 3D object for a game from a short description
- Turn the photo of a product into a 3D model
- Create several versions of an object from a list of descriptions

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

1. Create an account on the [Tripo developer site](https://developers.tripo3d.ai/).
2. Add money to your account.
3. Open [API Keys](https://developers.tripo3d.ai/en/keys) and click **Create Key**.
4. Copy the key into `apiKey`. Tripo shows it only once.

> ⚠️ Keep your key private. Remove it before you export or share the workflow, because each model created with it is paid from your account.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | ✅ Yes | — | API key from your Tripo account |
| `type` | `select` | ✅ Yes | `text_to_model` | `text_to_model` or `image_to_model` |
| `prompt` | `string` | For `text_to_model` | — | Description of the 3D model |
| `imageUrl` | `string` | For `image_to_model` | — | Public link of the image |
| `model_version` | `string` | ✅ Yes | `v2.0-20240919` | Version of the Tripo model. See the warning below |

> ⚠️ **Check `model_version` before you pay.** On 28 December 2026, the default value `v2.0-20240919` was not in the [list of Tripo versions](https://developers.tripo3d.ai/en/docs/models-and-versions). If Tripo refuses it, use a version from that list.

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
| `success` | `object` | The answer from Tripo |
| `error` | `Error` | A setting is missing, or Tripo refused the request |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

> ⚠️ Tripo keeps the files it creates for 7 days. Download the ones you want to keep.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The key is left out of these examples.

### Example: From a Text

```json
{
  "type": "text_to_model",
  "prompt": "a small wooden chair",
  "model_version": "v2.0-20240919"
}
```

### Example: From an Image

```json
{
  "type": "image_to_model",
  "imageUrl": "https://example.com/chair.png",
  "model_version": "v2.0-20240919"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a 3D model from text
```

1. Open the **Tripo AI** node and put your key in `apiKey`.
2. Describe the object in `prompt`, check `model_version`, and save.
3. Start the workflow and fire the **Manual Trigger**. Creating a model takes some time.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Tripo refuses the model version

**Cause:** The version in `model_version` is no longer available.

**Solution:** Choose a version from the [list of Tripo versions](https://developers.tripo3d.ai/en/docs/models-and-versions).

#### Tripo refuses the key or the request

**Cause:** The key is not valid, or there is not enough money in the account.

**Solution:** Check the key and the balance on the Tripo developer site.

#### The image cannot be read

**Cause:** The link in `imageUrl` is private, or it opens a web page and not the image itself.

**Solution:** Use a public link that opens the image directly.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Meshy](/docs/meshy) - Create 3D models with Meshy
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
