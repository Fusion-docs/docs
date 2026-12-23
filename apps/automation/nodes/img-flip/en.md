---
node_id: "img-flip"
title: "ImgFlip"
description: "Get the 100 most popular meme templates from ImgFlip, with their image link, size and number of text boxes."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - memes
  - images
  - imgflip
  - templates
related_nodes:
  - image-search
  - http-request
---

<!-- SECTION: overview -->
# ImgFlip

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get the list of the **100 most popular meme templates** on **ImgFlip**. For each template the node returns its ID, name, image link, size and the number of text boxes it supports. No account or key is needed.

### Use Cases

- **Social media:** Pick a popular template for a post or a newsletter.
- **Meme creation:** Get a template `id` to caption it later with the ImgFlip `caption_image` API (through an HTTP Request node).
- **Fun bots:** Send a random meme template in a chat or a Slack/Teams message.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None. The `get_memes` endpoint of ImgFlip is public.

### Parameters

The node has **no parameters**. It always returns the current top 100 templates.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. The input data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `total_results` (number of templates, usually 100), `memes` (the templates) and a `note`. |
| `error` | `Error` | `ImgFlip lookup failed: ImgFlip API error: <status>` when ImgFlip does not answer correctly. |

Fields of each template in `memes`:

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Template ID, used by ImgFlip `caption_image`. |
| `name` | `string` | Template name. |
| `url` | `string` | Link to the blank template image. |
| `width` / `height` | `number` | Image size in pixels. |
| `box_count` | `number` | Number of text boxes the template supports. |

### Output Example

```json
{
  "success": true,
  "total_results": 100,
  "memes": [
    {
      "id": "181913649",
      "name": "Drake Hotline Bling",
      "url": "https://i.imgflip.com/30b1gx.jpg",
      "width": 1200,
      "height": 1200,
      "box_count": 2
    },
    {
      "id": "87743020",
      "name": "Two Buttons",
      "url": "https://i.imgflip.com/1g8my4.jpg",
      "width": 600,
      "height": 908,
      "box_count": 3
    },
    {
      "id": "112126428",
      "name": "Distracted Boyfriend",
      "url": "https://i.imgflip.com/1ur9b0.jpg",
      "width": 1200,
      "height": 800,
      "box_count": 3
    }
  ],
  "note": "Returns top 100 meme templates. Use template ID to create memes via /caption_image endpoint"
}
```

The list is shortened here; the real answer has about 100 templates, ordered by popularity.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get meme templates
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **ImgFlip Node:** Gets the top 100 meme templates.
3. **Log Node:** Displays the list.

### Example Configuration

```json
{}
```

### Creating a meme from a template

To add text on a template, call `https://api.imgflip.com/caption_image` with an **HTTP Request** node (`POST`, form data) using:

- `template_id`: the `id` from this node,
- `username` / `password`: a free ImgFlip account (store them in **Secrets**),
- `text0`, `text1` or `boxes[i][text]`: the texts.

The answer contains the link of the generated meme in `data.url`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node sends no personal data and needs no credentials.
- If you caption memes with `caption_image`, store the ImgFlip username and password in Fusion's **Secrets** vault and use a dedicated account.
- Meme templates may contain copyrighted images: check the rules before commercial use.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `ImgFlip lookup failed: ImgFlip API error: <status>`
- **Cause:** ImgFlip is down or rate-limits the requests.
- **Solution:** Retry later and avoid calling the node in a tight loop; the list changes slowly, so one call per day is enough.

#### `ImgFlip lookup failed: fetch failed`
- **Cause:** The Fusion server cannot reach `api.imgflip.com`.
- **Solution:** Check the network or proxy settings of the server.

#### `memes` is empty
- **Cause:** ImgFlip returned an unexpected answer.
- **Solution:** Run the node again later.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: top 100 meme templates, output fields, captioning tip |

<!-- /SECTION: changelog -->
