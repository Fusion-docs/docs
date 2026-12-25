---
node_id: "nasa-media-search"
title: "NASA Media Search"
description: "Search NASA's Image and Video Library for images, videos and audio, with titles, descriptions, dates, keywords and preview links."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - nasa
  - images
  - videos
  - search
  - space
related_nodes:
  - nasa-apod
  - image-search
  - http-request
---

<!-- SECTION: overview -->
# NASA Media Search

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search the **NASA Image and Video Library** (images.nasa.gov): more than 140,000 images, videos and audio files from NASA missions and centres. For each result the node returns the NASA ID, title, description, date, centre, keywords, creator and a **preview link**. No key is needed.

### Use Cases

- **Content:** Find space images for articles, slides or posts.
- **Education:** Build galleries about a mission (Apollo, Artemis, Hubble…).
- **Media pipelines:** Get the NASA ID, then the full-size files from the asset manifest.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None: the NASA Image and Video Library API is open. The optional `apiKey` is sent but not needed.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | Yes | — | Words to search for, e.g. `saturn rings`, `apollo 11`. |
| `media_type` | `string` | No | `image` | `image`, `video` or `audio`; several types separated by commas, e.g. `image,video`. |
| `apiKey` | `string` | No | — | Not needed by this API. |

If `query` is empty and the input is plain text, that text is used.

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
| `success` | `object` | `success`, `query`, `media_type`, `results`, `total_results` (results in this answer, up to 100) and a `note`. |
| `error` | `Error` | `NASA media search failed: NASA API error: <status>`. |

Fields of each result: `nasa_id`, `title`, `description`, `media_type`, `date_created`, `center`, `keywords`, `photographer`, `location`, `secondary_creator`, `url` (preview image) and `links`.

`url` is a **preview** (thumbnail, also for videos). To get the original file, open `https://images-api.nasa.gov/asset/<nasa_id>` (for example with an HTTP Request node): it lists all sizes and formats.

### Output Example (shortened)

```json
{
  "success": true,
  "query": "saturn rings",
  "media_type": "image",
  "results": [
    {
      "nasa_id": "PIA12348",
      "title": "Saturn's Rings in Ultraviolet",
      "description": "This image from NASA's Cassini spacecraft shows Saturn's rings in ultraviolet light...",
      "media_type": "image",
      "date_created": "2009-08-04T00:00:00Z",
      "center": "JPL",
      "keywords": [
        "Saturn",
        "Cassini",
        "Rings"
      ],
      "photographer": "",
      "location": "",
      "secondary_creator": "NASA/JPL/University of Colorado",
      "url": "https://images-assets.nasa.gov/image/PIA12348/PIA12348~thumb.jpg",
      "links": [
        {
          "href": "https://images-assets.nasa.gov/image/PIA12348/PIA12348~thumb.jpg",
          "rel": "preview",
          "render": "image"
        }
      ]
    }
  ],
  "total_results": 100,
  "note": "Use the 'url' field of each result for media display"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search NASA images
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **NASA Media Search Node:** Searches the library.
3. **Log Node:** Displays the result.

### Example Configurations

#### Images of Saturn's rings

```json
{
  "query": "saturn rings",
  "media_type": "image"
}
```

#### Apollo 11 videos and audio

```json
{
  "query": "apollo 11",
  "media_type": "video,audio"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node sends only the search text.
- Most NASA media is public domain, but some items are from partners: check `secondary_creator` / `photographer` and NASA's media usage guidelines before commercial use. NASA's logo and insignia cannot be used to suggest endorsement.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `results` is empty
- **Cause:** No media matches, or the `media_type` filter is too strict.
- **Solution:** Use English keywords, fewer words, or `media_type: image,video,audio`.

#### Only 100 results are returned
- **Cause:** The node reads the first page only.
- **Solution:** Use more precise keywords (mission name, year).

#### The image is small
- **Cause:** `url` is a thumbnail.
- **Solution:** Get the large files from `https://images-api.nasa.gov/asset/<nasa_id>`.

#### The search is for `[object Object]`
- **Cause:** `query` is empty and the input is an object.
- **Solution:** Set `query`, e.g. `{{ input.topic }}`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
