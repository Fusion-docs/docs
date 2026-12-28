---
node_id: "youtube-api-thumbnails"
title: "YouTube Thumbnails"
description: "Get the thumbnail image links of a YouTube video, in every size, without an API key."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - youtube
  - thumbnail
  - video
  - image
related_nodes:
  - http-request
  - select-fields
  - if-else
---

<!-- SECTION: header -->
# YouTube Thumbnails

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Get the links of a YouTube video's thumbnail images. No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**YouTube Thumbnails** finds the video ID in the link you give it and builds the address of each thumbnail image. It returns **links**, not image files.

### Key Features

- Returns the links of all nine thumbnail images
- Can also put the size you choose in its own field, `selectedThumbnail`
- Accepts a video link or just the video ID

### Use Cases

- Show a preview image next to a video in a message or web page
- Save thumbnail links with a list of videos
- Send a thumbnail to an image tool

> ⚠️ The node does not check that the video or the image exists. See [Troubleshooting](#troubleshooting).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `videoUrl` | `string` | ✅ Yes | — | Link or ID of the video |
| `thumbnailSize` | `select` | ❌ No | `all` | Size to return in `selectedThumbnail`. With `all`, that field is left out |

### Thumbnail Sizes

| Value | Size in pixels | Notes |
|-------|----------------|-------|
| `maxresdefault` | 1280 × 720 | Not available for every video |
| `sddefault` | 640 × 480 | Not available for every video |
| `hqdefault` | 480 × 360 | A safe choice for most uses |
| `mqdefault` | 320 × 180 | |
| `default` | 120 × 90 | |
| `0` | 480 × 360 | Large image |
| `1`, `2`, `3` | 120 × 90 | Small images |

### Accepted Links

| Link | Accepted |
|------|----------|
| `https://www.youtube.com/watch?v=VIDEO_ID` | ✅ Yes, also with `&t=30s` or similar after the ID |
| `https://m.youtube.com/watch?v=VIDEO_ID` | ✅ Yes |
| `https://youtu.be/VIDEO_ID` | ✅ Yes, also with `?si=...` after the ID |
| `https://www.youtube.com/embed/VIDEO_ID` | ✅ Yes |
| `VIDEO_ID` | ✅ Yes |
| `https://www.youtube.com/shorts/VIDEO_ID` | ❌ No |
| `https://www.youtube.com/live/VIDEO_ID` | ❌ No |
| `https://www.youtube.com/watch?list=...&v=VIDEO_ID` | ❌ No, `v` must come first |

For a link that is not accepted, use the video ID alone.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Set the video in `videoUrl` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The thumbnail links |
| `error` | `Error` | No video ID was found in `videoUrl` |

### Output Structure

| Field | Description |
|-------|-------------|
| `success` | `true` when a video ID was found |
| `videoUrl` | The value you entered |
| `videoId` | The ID found in it |
| `thumbnails` | The link for each size. All sizes are always listed |
| `selectedThumbnail` | The link for the size you chose. Left out when `thumbnailSize` is `all` |
| `selectedSize` | The size you chose. Left out when `thumbnailSize` is `all` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get One Size

```json
{
  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "thumbnailSize": "hqdefault"
}
```

**Output:**

```json
{
  "success": true,
  "videoUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "videoId": "dQw4w9WgXcQ",
  "thumbnails": {
    "0": "https://img.youtube.com/vi/dQw4w9WgXcQ/0.jpg",
    "1": "https://img.youtube.com/vi/dQw4w9WgXcQ/1.jpg",
    "2": "https://img.youtube.com/vi/dQw4w9WgXcQ/2.jpg",
    "3": "https://img.youtube.com/vi/dQw4w9WgXcQ/3.jpg",
    "maxresdefault": "https://img.youtube.com/vi/dQw4w9WgXcQ/maxresdefault.jpg",
    "sddefault": "https://img.youtube.com/vi/dQw4w9WgXcQ/sddefault.jpg",
    "hqdefault": "https://img.youtube.com/vi/dQw4w9WgXcQ/hqdefault.jpg",
    "mqdefault": "https://img.youtube.com/vi/dQw4w9WgXcQ/mqdefault.jpg",
    "default": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg"
  },
  "selectedThumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/hqdefault.jpg",
  "selectedSize": "hqdefault"
}
```

With `thumbnailSize` set to `all`, the output is the same without `selectedThumbnail` and `selectedSize`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a YouTube video's thumbnail
```

1. Start the workflow and fire the **Manual Trigger**.
2. In the **Log**, copy the link in `selectedThumbnail` and open it in a browser to see the image.
3. To use another video, stop the workflow, change `videoUrl`, save, and run it again.

### Common Patterns

- **Check that the image exists:** YouTube Thumbnails → HTTP Request (open `selectedThumbnail`) → next node
- **Keep only the link:** YouTube Thumbnails → Select Fields (`selectedThumbnail`) → next node

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Invalid YouTube URL. Could not extract video ID.`

**Cause:** The link is not in an accepted format. Shorts and live links are not accepted.

**Solution:** Enter the video ID alone. It is the 11-character code in the link, e.g. `dQw4w9WgXcQ`.

#### The link opens a "not found" page or an empty grey image

**Cause:** The video has no image in that size, or the video does not exist. The node still returns the link in both cases.

**Solution:** Use `hqdefault` instead of `maxresdefault` or `sddefault`, and check the video ID.

### Error Reference

| Message | Output | Solution |
|---------|--------|----------|
| `Failed to get YouTube thumbnails: Invalid YouTube URL. Could not extract video ID.` | `error` | Use an accepted link or the video ID |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Download the image or check that it exists
- [Select Fields](/docs/select-fields) - Keep only the link you need
- [If-Else](/docs/if-else) - Choose what to do next

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
