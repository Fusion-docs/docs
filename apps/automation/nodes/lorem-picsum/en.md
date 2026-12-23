---
node_id: "lorem-picsum"
title: "Lorem Picsum"
description: "Get the URL of a random or specific placeholder photo from Lorem Picsum, with optional grayscale and blur."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - lorem-picsum
  - placeholder
  - image
  - photo
  - testing
  - mock-data
related_nodes:
  - loripsum-api
  - media-log
  - map-keys
  - log
---

<!-- SECTION: header -->
# Lorem Picsum

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Get a placeholder photo from [Lorem Picsum](https://picsum.photos/) — random or by ID, at any size, optionally in grayscale or blurred. The node returns the photo's final, stable URL. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Lorem Picsum answers an image request with a redirect to the actual file. The node builds the request URL, follows the redirect, and returns the address it lands on:

```text
GET https://picsum.photos/{width}/{height}              → random photo
GET https://picsum.photos/id/{imageId}/{width}/{height} → specific photo
```

`?grayscale=true` and `?blur=N` are added when set.

Because the redirect is resolved, the returned `url` always points to the **same** photo — reload it and you get the same image, unlike `https://picsum.photos/200/300`, which changes on every request.

### Key Features

- **Random or fixed:** Leave `imageId` empty for a random photo, or pick one
- **Any size:** Set width and height in pixels
- **Effects:** Grayscale and blur (1–10)
- **Stable URL:** The redirect is followed, so the link keeps pointing at the same photo
- **No authentication**

### Use Cases

- Fill mock-ups, demos and test data with realistic photos
- Test image-processing or upload workflows
- Give placeholder avatars or thumbnails to generated records
- Feed a sample picture to a **Media Viewer**

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `width` | `number` | ❌ No | `200` | Width in pixels |
| `height` | `number` | ❌ No | `300` | Height in pixels |
| `imageId` | `number` | ❌ No | — | ID of a specific photo. Empty for random |
| `grayscale` | `boolean` | ❌ No | `false` | Black and white |
| `blur` | `number` | ❌ No | — | Blur strength, from `1` to `10` |

### Notes

- **`0` means "not set".** An `imageId` of `0` gives a random photo, and a `blur` of `0` adds no blur. A `width` or `height` of `0` falls back to 200 or 300.
- **Photo IDs** can be browsed at `https://picsum.photos/v2/list`. An ID that doesn't exist returns an error.
- **Blur** outside 1–10 is rejected by Lorem Picsum.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The photo's URL and details |
| `error` | `Error` | A request failure |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Always `true` on this output |
| `url` | `string` | Final photo URL, after the redirect |
| `original_url` | `string` | The URL the node requested |
| `width` | `number` | Width used |
| `height` | `number` | Height used |
| `image_id` | `number \| null` | The requested ID, or `null` for random |
| `grayscale` | `boolean` | Whether grayscale was applied |
| `blur` | `number \| null` | Blur level, or `null` |
| `content_type` | `string` | MIME type, e.g. `image/jpeg` |
| `content_length` | `number \| null` | Size in bytes, when the server reports it |
| `note` | `string` | A fixed reminder to use `url` |

```json
{
  "success": true,
  "url": "https://fastly.picsum.photos/id/942/200/300.jpg?hmac=-R8RvfBhYBEgcvwIJRM7uJMtCvNW_kYOCm8sTnA5v_0",
  "original_url": "https://picsum.photos/200/300",
  "width": 200,
  "height": 300,
  "image_id": null,
  "grayscale": false,
  "blur": null,
  "content_type": "image/jpeg",
  "content_length": 9137,
  "note": "Use the 'url' field to display the image"
}
```

> The image's own ID can be read from the final URL (`/id/942/`) even when you asked for a random one.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Random Photo with Default Size

```json
{}
```

---

### Example: Specific Photo, Banner Size

```json
{
  "imageId": 1015,
  "width": 1200,
  "height": 400
}
```

---

### Example: Grayscale and Blurred Background

```json
{
  "width": 1920,
  "height": 1080,
  "grayscale": true,
  "blur": 5
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Get a placeholder image from Lorem Picsum
```

### Common Patterns

- **Preview a photo:** Lorem Picsum → Media Viewer (Photo)
- **Mock records:** Loop → Lorem Picsum → Map Keys (`url` → `avatar`) → Database
- **Test uploads:** Lorem Picsum → HTTP Request (download `url`) → Storage upload

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Lorem Picsum image fetch failed: Lorem Picsum API error: 404`

**Cause:** The `imageId` doesn't exist.

**Solution:** Pick an ID from `https://picsum.photos/v2/list`, or leave it empty.

#### `Lorem Picsum image fetch failed: Lorem Picsum API error: 400`

**Cause:** An invalid size or blur value.

**Solution:** Use positive sizes (Lorem Picsum caps them at 5000 px) and a blur from 1 to 10.

#### I asked for ID 0 but got a random photo

**Cause:** `0` is treated as "not set".

**Solution:** Use any other ID.

#### `content_length` is `null`

**Cause:** The server didn't send a `Content-Length` header for that photo.

**Solution:** Nothing to fix — the field is informational.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `... API error: 404` | Unknown `imageId` | Use a valid ID |
| `... API error: 400` | Bad size or blur | Check the values |
| `fetch failed` | Network problem | Check the runner can reach `picsum.photos` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Loripsum API](/docs/loripsum-api) - Placeholder text to go with the photos
- [Media Viewer](/docs/media-log) - Display the photo in the builder
- [Map Keys](/docs/map-keys) - Rename `url` to the field your data uses
- [Log](/docs/log) - Inspect the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
