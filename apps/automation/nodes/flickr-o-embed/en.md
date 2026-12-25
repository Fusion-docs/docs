---
node_id: "flickr-o-embed"
title: "Flickr oEmbed Node"
description: "Get the embed code, title, author and thumbnail of a Flickr photo from its link with the Flickr oEmbed API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - flickr
  - oembed
  - embed
  - photos
  - images
related_nodes:
  - image-search
  - http-request
---

<!-- SECTION: overview -->
# Flickr oEmbed Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Turn a **Flickr photo link** into everything needed to show it on a page: the ready-to-paste **embed HTML**, the title, the author, the size and a thumbnail. The node calls the public **Flickr oEmbed** endpoint (`https://www.flickr.com/services/oembed/`).

No API key is needed.

### Use Cases

- **Blog or CMS:** Insert a Flickr photo in an article from its link.
- **Link preview:** Show title, author and thumbnail when someone shares a Flickr link.
- **Credits:** Get the author name and profile link for photo attribution.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `url` | `string` | Yes | — | Link of a Flickr photo, e.g. `https://www.flickr.com/photos/bees/2341623661/` or a short link `https://flic.kr/p/4yVr8K`. If empty, the node uses the input when it is a string. |
| `format` | `string` | No | `json` | Keep `json`. `xml` makes the node fail (see Troubleshooting). |

Only links on Flickr hosts (`www.flickr.com`, `flickr.com`, `flic.kr`, `*.staticflickr.com`) are accepted. Albums (`/sets/`, `/albums/`) are not supported by this endpoint.

Request sent: `GET https://www.flickr.com/services/oembed/?url=<url>&format=json`.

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
| `success` | `object` | oEmbed data (below). |
| `error` | `Error` | `Flickr OEmbed lookup failed: <message>`. |

#### Output format (tested)

```json
{
  "success": true,
  "url": "https://www.flickr.com/photos/bees/2341623661/",
  "type": "photo",
  "version": "1.0",
  "title": "ZB8T0193",
  "author": {
    "name": "bees",
    "url": "https://www.flickr.com/photos/bees/"
  },
  "provider": {
    "name": "Flickr",
    "url": "https://www.flickr.com/"
  },
  "thumbnail": {
    "url": "https://live.staticflickr.com/3123/2341623661_7c99f48bbf_q.jpg",
    "width": 150,
    "height": 150
  },
  "dimensions": {
    "width": 1024,
    "height": 683
  },
  "html": "<a data-flickr-embed=\"true\" href=\"https://www.flickr.com/photos/bees/2341623661/\" title=\"ZB8T0193 by bees, on Flickr\"><img src=\"https://live.staticflickr.com/3123/2341623661_7c99f48bbf_b.jpg\" width=\"1024\" height=\"683\" alt=\"ZB8T0193\"></a><script async src=\"https://embedr.flickr.com/assets/client-code.js\" charset=\"utf-8\"></script>",
  "cache_age": 3600,
  "note": "Returns OEmbed data for embedding Flickr photos"
}
```

| Field | Description |
|-------|-------------|
| `url` | The link you sent (not the image file). |
| `html` | Embed code: a link with the image and the Flickr embed script. Paste it in a page. |
| `thumbnail` | 150×150 square thumbnail. |
| `dimensions` | Size of the image in `html` (large size, up to 1024 px). |
| `cache_age` | Seconds the data can be cached. |

> **Not in the output:** Flickr also returns the direct image file URL (`url`, e.g. `https://live.staticflickr.com/..._b.jpg`), the photo page, the short link and the **license**, but the node drops them. The image file is still inside `html` (`<img src="...">`), and the thumbnail URL is in `thumbnail.url`. Author names can contain invisible Unicode direction characters copied from the Flickr profile.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Embed a Flickr photo
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Flickr oEmbed Node Node:** Gets the embed code of a Flickr photo.
3. **Log Node:** Displays the result.

### Example Configurations

#### Photo link

```json
{
  "url": "https://www.flickr.com/photos/bees/2341623661/"
}
```

#### Link from the previous node

```json
{
  "url": "{{ input.flickrUrl }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. The endpoint is public.
- Embedding does not give you the right to reuse the photo elsewhere. Check the photo license on Flickr (the node does not return it) and keep the author credit.
- The `html` contains a `<script>` from `embedr.flickr.com`. Only insert it in pages where third-party scripts are allowed.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Flickr OEmbed API error: 404`
- **Cause:** The photo does not exist or is private, the link is an album, or the host is not a Flickr host (Flickr answers *URL hostnames supported: …*).
- **Solution:** Use a public photo link from `www.flickr.com/photos/...` or `flic.kr/p/...`.

#### `Flickr OEmbed lookup failed: Unexpected token '<'` / JSON error
- **Cause:** `format` is `xml`. Flickr returns XML, but the node always reads JSON.
- **Solution:** Set `format` to `json` (or leave it empty).

#### Wrong or empty result
- **Cause:** `url` is empty and the input is an object: the node sends `[object Object]`, which gives a 404.
- **Solution:** Always set `url`, e.g. `{{ input.flickrUrl }}`.

#### I need the direct image link or the license
- **Solution:** Take the `src` of the `<img>` in `html`, or call the same oEmbed URL with the HTTP Request node to get `url`, `license` and `web_page`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
