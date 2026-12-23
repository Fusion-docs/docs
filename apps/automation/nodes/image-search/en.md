---
node_id: "image-search"
title: "Image Search"
description: "Search free stock photos on Pexels, Unsplash or Pixabay and get image links in several sizes, with the photographer's name for attribution."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - images
  - stock-photos
  - pexels
  - unsplash
  - pixabay
related_nodes:
  - http-request
  - ideogram
---

<!-- SECTION: overview -->
# Image Search

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search **free stock photos** on **Pexels**, **Unsplash** or **Pixabay** with keywords. The node returns a list of photos with their links in several sizes and the name of the photographer. Results are **landscape** photos.

### Use Cases

- **Content:** Find a cover image for a blog post, a newsletter or a social media post written upstream.
- **Presentations and pages:** Add relevant photos to generated documents or landing pages.
- **Image pipelines:** Give a reference photo to an image editing or generation node.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | API key of the chosen source. |

The three keys are free:

| Source | Where to get the key | Sent as |
|--------|----------------------|---------|
| Pexels | **pexels.com/api** → Your API key | `Authorization: <key>` |
| Unsplash | **unsplash.com/developers** → New Application → **Access Key** | `Authorization: Client-ID <key>` |
| Pixabay | **pixabay.com/api/docs** (shown once you are logged in) | `key=<key>` in the URL |

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | `string` | Yes | Keywords, e.g. `mountain lake`. |
| `source` | `enum` | Yes | `pexels` (default), `unsplash` or `pixabay`. |
| `perPage` | `number` | No | Number of photos. Default `5`. Maximum: `80` (Pexels), `30` (Unsplash), `200` (Pixabay). **Pixabay needs at least `3`.** |

Fixed filters: landscape orientation on all sources; on Pixabay, photos only (no illustrations or vectors) with safe search on.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use an upstream value in `query` through an expression, e.g. `{{ input.topic }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `query`, `results` (the photos), `total_results` (photos in this answer) and a `note`. Pixabay adds `total_hits`. |
| `error` | `Error` | `Image search failed: <Source> API error: <status>`, or `Image search failed: <KEY NAME> is required` when `apiKey` is empty. |

Every result has an `id` and a **`url`** (a large version of the photo, ready to use); the other fields depend on the source.

### Output Examples

#### Pexels

```json
{
  "success": true,
  "query": "mountain lake",
  "results": [
    {
      "id": 2014422,
      "url": "https://images.pexels.com/photos/2014422/pexels-photo-2014422.jpeg?auto=compress&cs=tinysrgb&h=650&w=940",
      "photographer": "Joyston Judah",
      "photographer_url": "https://www.pexels.com/@joyston",
      "src": {
        "original": "https://images.pexels.com/photos/2014422/pexels-photo-2014422.jpeg",
        "large": "https://images.pexels.com/photos/2014422/pexels-photo-2014422.jpeg?auto=compress&cs=tinysrgb&h=650&w=940",
        "medium": "https://images.pexels.com/photos/2014422/pexels-photo-2014422.jpeg?auto=compress&cs=tinysrgb&h=350",
        "small": "https://images.pexels.com/photos/2014422/pexels-photo-2014422.jpeg?auto=compress&cs=tinysrgb&h=130",
        "thumbnail": "https://images.pexels.com/photos/2014422/pexels-photo-2014422.jpeg?auto=compress&cs=tinysrgb&dpr=1&fit=crop&h=200&w=280"
      }
    }
  ],
  "total_results": 1,
  "note": "Use the 'url' field of each result for image generation"
}
```

#### Unsplash

```json
{
  "success": true,
  "query": "mountain lake",
  "results": [
    {
      "id": "LBI7cgq3pbM",
      "url": "https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3&w=1080&q=80",
      "user": "Jane Doe",
      "user_url": "https://unsplash.com/@janedoe",
      "download_url": "https://unsplash.com/photos/LBI7cgq3pbM/download",
      "urls": {
        "raw": "https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3",
        "full": "https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3&q=85",
        "regular": "https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3&w=1080&q=80",
        "small": "https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3&w=400&q=80",
        "thumb": "https://images.unsplash.com/photo-1501785888041-af3ef285b470?ixlib=rb-4.0.3&w=200&q=80"
      }
    }
  ],
  "total_results": 1,
  "note": "Use the 'url' field of each result for image generation"
}
```

#### Pixabay

```json
{
  "success": true,
  "query": "mountain lake",
  "results": [
    {
      "id": 1072823,
      "url": "https://pixabay.com/get/ed6a99fd0a76647_1280.jpg",
      "pageURL": "https://pixabay.com/photos/mountain-lake-1072823/",
      "tags": "mountain, lake, nature",
      "user": "jplenio",
      "user_id": 7645255,
      "userImageURL": "https://cdn.pixabay.com/user/2020/01/01/jplenio_250x250.jpg",
      "previewURL": "https://cdn.pixabay.com/photo/2015/12/01/20/28/mountain-1072823_150.jpg",
      "previewWidth": 150,
      "previewHeight": 99,
      "webformatURL": "https://pixabay.com/get/35bbf209e13e39d2_640.jpg",
      "webformatWidth": 640,
      "webformatHeight": 426,
      "largeImageURL": "https://pixabay.com/get/ed6a99fd0a76647_1280.jpg",
      "imageWidth": 5472,
      "imageHeight": 3648,
      "downloads": 250000,
      "likes": 1800,
      "views": 420000
    }
  ],
  "total_results": 1,
  "total_hits": 500,
  "note": "Use the 'url' field of each result for image generation"
}
```

### Using the images

- **Pexels:** free to use; crediting the photographer (`photographer`, `photographer_url`) is appreciated.
- **Unsplash:** you must **credit the photographer and Unsplash** (`user`, `user_url`) and use the image links as returned (hotlinking), without copying the files to your own server.
- **Pixabay:** `largeImageURL` and `webformatURL` are temporary links and must not be used permanently on a website: **download the image** and host it yourself. Show `pageURL` or the user name as credit when possible.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search stock photos
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Image Search Node:** Searches the photos.
3. **Log Node:** Displays the results.

### Example Configurations

#### Pexels

```json
{
  "query": "mountain lake",
  "source": "pexels",
  "perPage": 5,
  "apiKey": "{{ secrets.PEXELS_API_KEY }}"
}
```

#### Unsplash, from the topic of the previous node

```json
{
  "query": "{{ input.topic }}",
  "source": "unsplash",
  "perPage": 3,
  "apiKey": "{{ secrets.UNSPLASH_ACCESS_KEY }}"
}
```

#### Pixabay

```json
{
  "query": "office teamwork",
  "source": "pixabay",
  "perPage": 10,
  "apiKey": "{{ secrets.PIXABAY_API_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- The Pixabay key is sent in the URL: do not log the request URLs.
- Check the licence rules of each source before using photos commercially (people and brands in photos may need extra rights).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Image search failed: PEXELS_API_KEY is required` (or `UNSPLASH_ACCESS_KEY`, `PIXABAY_API_KEY`)
- **Cause:** `apiKey` is empty.
- **Solution:** Set the key of the chosen `source`.

#### `Image search failed: <Source> API error: 401` / `403`
- **Cause:** Wrong key, or the key of another source (e.g. a Pexels key with `source: unsplash`).
- **Solution:** Use the key that matches `source`.

#### `Image search failed: Pixabay API error: 400`
- **Cause:** `perPage` is below 3 (Pixabay minimum), or the key is invalid.
- **Solution:** Set `perPage` to 3 or more, and check the key.

#### `Image search failed: <Source> API error: 429`
- **Cause:** Rate limit of the source reached (Unsplash demo apps: 50 requests per hour).
- **Solution:** Space out the searches, or ask the source for a higher limit.

#### `results` is empty
- **Cause:** No landscape photo matches the keywords.
- **Solution:** Use simpler or English keywords.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: Pexels, Unsplash and Pixabay search, result fields, usage rules |

<!-- /SECTION: changelog -->
