---
node_id: "google-gemini-image"
title: "Google Gemini: Generate Images"
description: "The Google Gemini: Generate Images node creates images from text prompts through Google’s image-generation API."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
language: "en"
---

# Google Gemini: Generate Images

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google Gemini: Generate Images node creates images from text prompts through Google’s image-generation API. The supplied configuration advertises Gemini 2.5 Flash Image (Nano Banana) and Imagen 3.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-gemini-image |
| Documentation status | Partially complete — live execution pending |

### Supported generation modes

| Mode | Configuration and purpose |
|---|---|
| Gemini | Use Imagen off. The form defaults to gemini-2.5-flash-image; generates images from text prompts. |
| Imagen | Use Imagen on. The form advertises Imagen 3; exact backend model mapping is not confirmed. |

### Billing requirement

The default Gemini image model is listed without a free API tier. An authorized API key associated with a paid Gemini API project is required for the example. Google lists standard image output at approximately USD 0.039 per image up to 1024 × 1024 pixels, plus applicable input charges. Pricing may change; consult [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing).

### Model lifecycle

Google lists imagen-3.0-generate-002 as shut down on 10 November 2025 and Gemini 2.5 Flash Image as deprecated, with shutdown scheduled for 15 March 2027. Check the current [model deprecations](https://ai.google.dev/gemini-api/docs/deprecations) before testing. The Imagen option is retained here as observed in the node UI; its runtime compatibility must be verified.

### Prerequisites

- An approved Google AI Studio project and API key, with paid access to the chosen model.
- Permission to use the Fusion Automation secret manager and execute workflows.
- A harmless sample prompt and an approved budget for one image-generation request.

## 2. Configuration

The parameters below are taken from the supplied node form. Defaults are the displayed values, not inferred runtime defaults.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the generation task. |
| apiKey | Yes | Gemini API credential. Store securely. |
| prompt | Yes | Text instruction describing the image. |
| model | No | Model identifier. Default: gemini-2.5-flash-image. |
| useImagen | No | Switch to the Imagen route. Default: off. |
| temperature | No | Sampling control. Default: 0.9; model applicability requires validation. |
| sampleCount | No | Requested number of images. Default: 1; behavior depends on the mode. |
| aspectRatio | No | Requested image proportions. Default: 1:1. |

### Aspect ratio options

| Value | Orientation |
|---|---|
| 1:1 | Square |
| 16:9 | Landscape, widescreen |
| 9:16 | Portrait, vertical |
| 4:3 | Landscape |
| 3:4 | Portrait |

Parameters support expression mode in the supplied interface. The node’s handling of parameters by model has not been verified.

Obtain an approved API key through [Google AI Studio](https://aistudio.google.com/apikey). Keep it in a platform secret or another authorized secure configuration; never paste the key into documentation.

## 3. Example workflow and validation

```fusion-workflow
src: example.workflow.json
```

Objective: generate one square image of an original robot illustration using the default Gemini mode.

| Manual Trigger | Google Gemini: Generate Images |
|---|---|
| Start execution on demand. | Generate an image from the configured prompt. |

### Example configuration

| Field | Value |
|---|---|
| Label | Generate-Test-Image |
| Description | Generate a square robot illustration. |
| API Key | Reference an authorized stored API key. |
| Prompt | A small friendly blue robot on a white background, clean flat illustration, no text. |
| Model | gemini-2.5-flash-image |
| Use Imagen | Off |
| Temperature | 0.9 |
| Sample Count | 1 |
| Aspect Ratio | 1:1 |

### Execution steps

1. Connect a Manual Trigger to the Google Gemini: Generate Images node.
2. Enter the configuration above, using an approved secret for the API key. Save the workflow.
3. Execute once and inspect the node output. Confirm that one image is returned and can be viewed; check its proportions.

### Expected result

A successful response contains generated image data or an image reference. The Fusion Automation output structure, MIME type and encoding must be confirmed from a real execution; no actual output has been captured.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid key, model and prompt | Image returned. |
| Invalid key / no paid access | Request rejected; inspect provider error. |
| Unsupported or retired model | Model unavailable or request rejected. |
| Quota or safety restriction | Request may fail or return no image. |

Done partiel — documentation and proposed workflow prepared; live generation requires paid API access. Imagen routing and model-specific parameters remain unverified.
