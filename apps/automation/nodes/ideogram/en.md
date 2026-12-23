---
node_id: "ideogram"
title: "Ideogram: Generate Images"
description: "Generate images from a text prompt with Ideogram, a model known for readable text inside images, and get the image links."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ideogram
  - image-generation
  - text-to-image
  - generative-ai
  - design
related_nodes:
  - kling-ai-image-generation
  - http-request
---

<!-- SECTION: overview -->
# Ideogram: Generate Images

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Generate images from a text prompt with **Ideogram**. Ideogram is strong at **text inside images** (posters, logos, social media visuals, mockups with words). The generation is synchronous: the node returns the image links directly.

### Use Cases

- **Marketing visuals:** Create a poster or a banner with a title and a date written in the image.
- **Social media:** Generate a post image from a caption written upstream.
- **Design drafts:** Get logo or packaging ideas from a short brief.
- **Illustrations:** Add an image to an article, an email or a presentation.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Ideogram API key. |

Create the key on **ideogram.ai → API** (developer dashboard), after adding a payment method. Each generated image is billed.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | `string` | Yes | Description of the image. Put text that must appear in the image between quotes, e.g. `A poster that says "Summer Sale"`. |
| `model` | `string` | No | Ideogram model version. |
| `aspectRatio` | `enum` | No | Shape of the image: `16:9`, `9:16`, `1:1`, `4:3` or `3:4`. Default `16:9`. |
| `style` | `string` | No | Style of the image, e.g. `REALISTIC`, `DESIGN`, `GENERAL`. |
| `seed` | `number` | No | Same seed and prompt give the same image (0 to 2147483647). |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values in `prompt` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Ideogram response: `created`, and `data` with one entry per image. |
| `error` | `Error` | `Ideogram API error (Status: <code>): <message>` when Ideogram refuses the request. |

### Output Example

```json
{
  "created": "2026-12-23T16:12:03.512Z",
  "request_id": "Hk2lYwJ8Q3aW1fZ0t7pXbA",
  "data": [
    {
      "prompt": "A colourful summer sale poster that says \"Summer Sale -50%\"",
      "resolution": "1312x736",
      "is_image_safe": true,
      "seed": 12345,
      "url": "https://ideogram.ai/api/images/ephemeral/xtdZiqPwRxqY1Y7NExFmzB.png?exp=1798128723&sig=...",
      "style_type": "DESIGN"
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `data[].url` | Link to the image. The link is **temporary**: download the image if you need to keep it. |
| `data[].prompt` | The prompt used (it can be enhanced by Ideogram). |
| `data[].resolution` | Size of the image in pixels. |
| `data[].seed` | Seed of the image, to make it again. |
| `data[].is_image_safe` | `false` if the image was flagged by Ideogram's safety check. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate an image with Ideogram
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Ideogram Node:** Generates the image.
3. **Log Node:** Displays the image link.

### Example Configurations

#### Poster with text

```json
{
  "apiKey": "{{ secrets.IDEOGRAM_API_KEY }}",
  "prompt": "A colourful summer sale poster that says \"Summer Sale -50%\"",
  "aspectRatio": "9:16",
  "style": "DESIGN"
}
```

#### Square image from upstream text

```json
{
  "apiKey": "{{ secrets.IDEOGRAM_API_KEY }}",
  "prompt": "{{ input.imagePrompt }}",
  "aspectRatio": "1:1",
  "seed": 12345
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Each run generates and bills an image: avoid loops and frequent triggers without a limit.
- Image links are temporary and can be opened by anyone who has them: do not share them for private content.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Ideogram API error (Status: 401): ...`
- **Cause:** The API key is missing or wrong.
- **Solution:** Copy the key again from the Ideogram API dashboard.

#### `Ideogram API error (Status: 400): ...` / `422: ...`
- **Cause:** A value is not accepted (model, aspect ratio, style), or the prompt was refused by the safety check.
- **Solution:** Check the values and rewrite the prompt.

#### `Ideogram API error (Status: 429): ...`
- **Cause:** Too many requests, or no credit left on the account.
- **Solution:** Wait and retry, and check the billing of the Ideogram account.

#### The image link no longer opens
- **Cause:** Ideogram image links expire.
- **Solution:** Download the image right after the generation (e.g. with an **HTTP Request** node) and store it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
