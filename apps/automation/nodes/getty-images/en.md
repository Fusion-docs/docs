---
node_id: "getty-images"
title: "Getty Images Node"
description: "Search Getty Images stock photos and videos, or get the details of an image by its ID, with the Getty Images API v3."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - getty-images
  - stock-photos
  - images
  - videos
  - search
related_nodes:
  - image-search
  - flickr-o-embed
---

<!-- SECTION: overview -->
# Getty Images Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search the **Getty Images** catalog of stock **photos** and **videos**, or get the full details of one image by its ID, with the Getty Images REST API v3 (`https://api.gettyimages.com/v3`). Results include titles, captions, preview and thumbnail URLs, artist and collection.

Getty API keys are given by Getty Images to partners and customers: request one on the Getty Images developer site.

### Use Cases

- **Editorial work:** Find news or stock photos for an article.
- **Asset research:** Search videos for a campaign and share the preview links.
- **Licensing:** Get the details of an image (artist, collection, credit line) before buying it.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Getty Images API key, sent in the `Api-Key` header. |
| `accessToken` | `string` | No | OAuth access token, sent as `Authorization: Bearer <token>`. Needed for content and data tied to your Getty account (and for downloads, which the node does not do). |

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | — | Yes | `searchImages` (default), `searchVideos` or `getImage`. |
| `searchParams.phrase` | `string` | search | No | Words to search for. |
| `searchParams.page` | `number` | search | No | Page of results (starts at 1). |
| `searchParams.page_size` | `number` | search | No | Results per page (max 100). |
| `searchParams.sort_order` | `string` | search | No | `best_match`, `most_popular`, `newest`, `oldest` or `random`. |
| `imageId` | `string` | getImage | Yes | Getty image ID (the `id` field of a search result). |

### Requests sent

| Operation | Request |
|-----------|---------|
| `searchImages` | `GET /v3/search/images?phrase=..&page=..&page_size=..&sort_order=..` |
| `searchVideos` | `GET /v3/search/videos?phrase=..&page=..&page_size=..&sort_order=..` |
| `getImage` | `GET /v3/images/{imageId}` |

Other Getty filters (orientation, license type, editorial / creative, people, dates…) are not available in the node.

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
| `success` | `object` | The Getty Images answer, unchanged. |
| `error` | `Error` | `Getty Images API error (<status>): <status text>`. |

#### `searchImages` (shortened)

```json
{
  "result_count": 125430,
  "images": [
    {
      "id": "1435661978",
      "title": "Cat sleeping on a sofa",
      "caption": "A tabby cat sleeping on a grey sofa at home.",
      "asset_family": "creative",
      "collection_name": "Moment",
      "artist": "Jane Doe",
      "display_sizes": [
        {
          "name": "thumb",
          "uri": "https://media.gettyimages.com/id/1435661978/photo/....jpg?s=170x170",
          "is_watermarked": true
        }
      ],
      "license_model": "royaltyfree",
      "date_created": "2022-10-12T00:00:00"
    }
  ]
}
```

#### `searchVideos` (shortened)

```json
{
  "result_count": 8240,
  "videos": [
    {
      "id": "1316874293",
      "title": "Cat playing with a ball",
      "asset_family": "creative",
      "display_sizes": [
        {
          "name": "preview",
          "uri": "https://media.gettyimages.com/id/1316874293/video/....mp4",
          "is_watermarked": true
        }
      ],
      "clip_length": "00:00:12:00"
    }
  ]
}
```

#### `getImage` (shortened)

```json
{
  "images": [
    {
      "id": "1435661978",
      "title": "Cat sleeping on a sofa",
      "caption": "A tabby cat sleeping on a grey sofa at home.",
      "artist": "Jane Doe",
      "credit_line": "Jane Doe / Moment / Getty Images",
      "collection_name": "Moment",
      "asset_family": "creative",
      "display_sizes": [
        {
          "name": "thumb",
          "uri": "https://media.gettyimages.com/...",
          "is_watermarked": true
        }
      ]
    }
  ],
  "images_not_found": []
}
```

Values are examples. Preview and thumbnail images are **watermarked**; the full image requires a license and a download through Getty.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Getty Images
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Getty Images Node Node:** Searches the newest photos for a phrase.
3. **Log Node:** Displays the result.

### Example Configurations

#### Search photos

```json
{
  "apiKey": "{{ secrets.GETTY_API_KEY }}",
  "operation": "searchImages",
  "searchParams": {
    "phrase": "renewable energy",
    "page": 1,
    "page_size": 20,
    "sort_order": "newest"
  }
}
```

#### Search videos

```json
{
  "apiKey": "{{ secrets.GETTY_API_KEY }}",
  "operation": "searchVideos",
  "searchParams": {
    "phrase": "city timelapse",
    "page_size": 10,
    "sort_order": "best_match"
  }
}
```

#### Image details

```json
{
  "apiKey": "{{ secrets.GETTY_API_KEY }}",
  "operation": "getImage",
  "imageId": "{{ input.imageId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key and access token in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Search results and previews do not give you the right to use an image. Use images only under a Getty license and keep the credit line.
- Do not remove watermarks from previews.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Getty Images API error (401): Unauthorized`
- **Cause:** No API key reached Getty (empty `apiKey`).
- **Solution:** Set `apiKey`.

#### `Getty Images API error (403): Forbidden`
- **Cause:** Invalid key, or a key without access to this endpoint or content.
- **Solution:** Check the key and your Getty API plan; add `accessToken` if the content needs your account.

#### `Getty Images API error (404)`
- **Cause:** Wrong image ID.
- **Solution:** Take the `id` from a search result.

#### `Getty Images API error (400)`
- **Cause:** Invalid `sort_order` or `page_size` out of range.
- **Solution:** Use the values listed above and `page_size` ≤ 100.

#### `Getty Images client not initialized`
- **Cause:** The node was not set up before running (internal error).
- **Solution:** Run the workflow again.

The error only shows the HTTP status, not Getty's message. To see the full answer, call the same URL with the HTTP Request node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
