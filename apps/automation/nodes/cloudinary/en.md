---
node_id: "cloudinary"
title: "Cloudinary"
description: "Upload images, videos and files to Cloudinary, search, tag and delete assets, build links that resize, crop, convert and optimize, embed videos, and generate images with AI."
category: "Storage & Files"
subcategory: "Cloud Drives"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - cloudinary
  - images
  - video
  - media
  - cdn
  - upload
  - ai-image
related_nodes:
  - manual-trigger
  - log
  - cloudinary-trigger
  - http-request
  - google-drive-file
---

<!-- SECTION: header -->
# Cloudinary

> **Category:** Storage & Files | **Subcategory:** Cloud Drives | **Type:** Action Node

Keep your images, videos and files in [Cloudinary](https://cloudinary.com) and deliver them fast from its CDN. Upload from a link or from base64 content, find assets with a search, add tags and metadata, delete what you don't need, build links that resize, crop, convert or optimize on the fly, get the embed code of a video player, and create images from a prompt with AI.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each operation is one call to Cloudinary, except `transformUrl` and `videoPlayer`, which only build a link and need no API Key or Secret. The result comes on the `success` output.

### Key Features

- **Upload:** From a link (`https://`, `s3://`, `gs://`, `ftp://`) or base64 content, as an image, video, audio or any other file, with folder, tags, context, structured metadata and an upload preset
- **Assets:** Get one asset by its asset ID or public ID, search with Cloudinary's search expressions, delete up to 100 assets at once
- **Tags and metadata:** Add, remove or replace tags on many assets, set structured metadata values, list your tags and metadata fields
- **Transform links:** Resize, crop (with the subject kept in the frame, or with AI filling the missing parts), convert, optimize, take a frame of a video, trim a video, or any transformation string; chain steps
- **Video player:** The embed link and `<iframe>` of the Cloudinary player, with autoplay, mute, loop and poster
- **AI images:** Create an image from a prompt, or change up to 4 reference images; save it in your library or get a link for 24 hours; run in the background
- **Usage:** Credits, storage and bandwidth used
- **Pages:** One page with a cursor, or **Return All** up to a maximum
- **Trigger:** The [Cloudinary Trigger](/docs/cloudinary-trigger) starts a workflow when a file is uploaded or an asset gets a tag

### Use Cases

- Upload every photo a form receives, tag it, and send its link to your shop
- Make a small WebP thumbnail link for each product image of a sheet
- Delete the assets of a folder that are older than a month
- Create a product picture from a prompt and save it in a folder
- Put the video a customer uploaded on a page with an embed code

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Sign up at [cloudinary.com](https://cloudinary.com). Open **Settings**, then **API Keys**: copy the **Cloud name**, the **API Key** and the **API Secret**.
2. Save the API Key and the API Secret as Fusion secrets.
3. Drag a **Manual Trigger**, a **Cloudinary** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
4. In **Cloudinary**, type your cloud name in **Cloud Name**, and choose the two secrets in **API Key** and **API Secret** with **Expression**. Keep **Operation** on `upload`.
5. Set **File** to `https://res.cloudinary.com/demo/image/upload/sample.jpg` and **Public ID** to `test/sample`.
6. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the new asset, with its `secure_url`.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `upload` | Adds a file to your library | File, File Type, Public ID, Folder, File Name, Tags, Context, Structured Metadata, Overwrite, Upload Preset, More Upload Options |
| `getAsset` | Gets one asset, with its size, format, tags and more | Asset, Asset Type, Delivery Type |
| `searchAssets` | Finds assets with a search expression | Search Expression, Asset Types, Sort By, Sort Direction, Also Return, Limit, Cursor, Return All, Max Results |
| `deleteAssets` | Deletes up to 100 assets | Public IDs, Asset Type, Delivery Type, Clear CDN Cache |
| `updateTags` | Adds, removes or replaces tags on up to 1000 assets | Public IDs, Tags, Tag Action, Asset Type, Delivery Type |
| `updateMetadata` | Sets structured metadata values on up to 100 assets | Public IDs, Structured Metadata, Asset Type, Delivery Type |
| `getTags` | Lists the tags of your library | Asset Type, Starts With, Limit, Cursor, Return All, Max Results |
| `getMetadataFields` | Lists your structured metadata fields | — |
| `transformUrl` | Builds a link that changes the asset as it is delivered (no API call) | Public ID, URL Type, Asset Type, Transformation and its fields, After Transformation, Version, Custom Domain |
| `videoPlayer` | Builds the embed link and `<iframe>` of a video (no API call) | Public ID, Autoplay, Muted, Loop, Controls, Skin, Width, Height, Aspect Ratio, Poster, Transformation String |
| `generateImage` | Creates an image with AI from a prompt, or from reference images | Prompt, Reference Images, Model, Model Tier, Auto Model, Width, Height, Aspect Ratio, Resolution, Image Format, Seed, Save to Library, Public ID, Run in Background, Notification URL, Simplify |
| `getGenerationTask` | Gets an image generated in the background | Task ID, Simplify |
| `getUsage` | Shows the credits, storage and bandwidth used | Date |
| `makeApiCall` | Calls any endpoint of the Cloudinary Admin API | Path, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Cloud Name | `cloudName` | `string` | ✅ Yes | — | Your cloud name, such as `dxyz123`. A `cloudinary://key:secret@cloud` link also works |
| API Key | `apiKey` | `string` | ✅ Yes | — | The numeric API Key. Use a Fusion secret. Not needed for `transformUrl` and `videoPlayer` |
| API Secret | `apiSecret` | `string` | ✅ Yes | — | The API Secret of that key. Use a Fusion secret. Not needed for `transformUrl` and `videoPlayer` |
| Operation | `operation` | `string` | ✅ Yes | `upload` | One of the [operations](#operations) |
| File | `file` | `string` | With `upload` | — | A link to the file, or its content as base64 (a `data:` URI works too). Base64 is limited to 100 MB: give a link for bigger files |
| File Type | `uploadResourceType` | `string` | — | `auto` | `auto`, `image`, `video` (audio too) or `raw` (PDF, ZIP, CSV and other files) |
| Public ID | `publicId` | `string` | With `transformUrl` and `videoPlayer` | made by Cloudinary | The name of the asset with its folders, such as `products/shoe-1` |
| Folder | `folder` | `string` | — | — | The folder to put the file in. Created if missing |
| File Name | `fileName` | `string` | — | — | The original name of the file, such as `shoe.jpg` |
| Tags | `tags` | `string` | With `updateTags` | — | Tags separated by commas |
| Context | `context` | `object` | — | — | Your own key-value data, such as `{"alt": "Red shoe"}` |
| Structured Metadata | `metadata` | `object` | With `updateMetadata` | — | Values by field external ID, such as `{"sku": "SH-1", "colors": ["red"]}`. The fields must exist in your library |
| Overwrite | `overwrite` | `boolean` | — | `true` | With a Public ID that exists: on replaces the asset, off keeps the old one and returns it with `existing: true` |
| Upload Preset | `uploadPreset` | `string` | — | — | The name of an upload preset, to apply its settings |
| More Upload Options | `uploadOptions` | `object` | — | — | Any other [Upload API parameter](https://cloudinary.com/documentation/image_upload_api_reference#upload), such as `{"unique_filename": false, "transformation": "c_limit,w_2000"}` |
| Asset | `asset` | `string` | With `getAsset` | — | The `asset_id` or the `public_id` of the asset |
| Public IDs | `publicIds` | `string` | With `deleteAssets`, `updateTags`, `updateMetadata` | — | Public IDs separated by commas or new lines |
| Asset Type | `resourceType` | `string` | — | `image` | `image`, `video` or `raw` |
| Delivery Type | `deliveryType` | `string` | — | `upload` | `upload` for public assets, `private` or `authenticated` |
| Clear CDN Cache | `invalidate` | `boolean` | — | `false` | Also removes the cached copies, so the links stop working at once |
| Tag Action | `tagCommand` | `string` | — | `add` | `add`, `remove`, `replace` (these tags only) or `removeAll` |
| Search Expression | `expression` | `string` | — | every asset | Such as `folder=products AND tags=summer AND uploaded_at>1w`. See [search expressions](https://cloudinary.com/documentation/search_expressions) |
| Asset Types | `searchResourceTypes` | `string` | — | all | `image`, `video`, `raw`, separated by commas |
| Sort By | `sortBy` | `string` | — | best match | A field such as `created_at`, `public_id` or `bytes` |
| Sort Direction | `sortDirection` | `string` | — | `desc` | `desc` or `asc` |
| Also Return | `withField` | `string` | — | — | Extra data for each asset: `tags`, `context`, `metadata`, `image_metadata`, `image_analysis` |
| Starts With | `prefix` | `string` | — | — | `getTags`: only tags that start with this text |
| Date | `usageDate` | `string` | — | current period | `getUsage`: the usage of one day, such as `2026-12-01` |
| Return All | `returnAll` | `boolean` | — | `false` | Goes through the pages for you, up to **Max Results** |
| Max Results | `maxResults` | `number` | — | `1000` | With **Return All**: the most results, 1 to 10,000 |
| Limit | `limit` | `number` | — | `50` | Results in one page, 1 to 500 |
| Cursor | `cursor` | `string` | — | — | For the next page: the `next_cursor` of the previous result |
| Path | `path` | `string` | With `makeApiCall` | — | Path under `https://api.cloudinary.com/v1_1/<cloud name>`, such as `/resources/image`. The key and secret are added for you |
| Method | `method` | `string` | — | `GET` | HTTP method |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, JSON |

The form only shows the fields of the selected operation.

### Transform Links

`transformUrl` builds a delivery link: Cloudinary makes the changed version the first time someone opens it, then serves it from the CDN. Each new version counts in your transformations.

| Transformation | What it does | Fields |
|----------------|--------------|--------|
| `resize` | To a width and/or height | **Width**, **Height**, **Fit**: `limit` (shrink only, keep the shape), `fit`, `scale` (stretch), `fill` (cover and cut), `pad` (add borders, with **Background**: a color such as `white` or `#FF0000`, `auto` or `blurred`)… |
| `crop` | To a size or an aspect ratio, keeping the subject | **Width**, **Height** or **Aspect Ratio** (`16:9`), **Focus**: `auto` finds the subject, `face` keeps a face. **Generative Fill** on: AI draws the missing parts instead of cutting |
| `convert` | To another format | **Format**, such as `webp`, `avif`, `png`, `jpg`, `gif`, `mp4` |
| `optimize` | Best format for each browser and a lighter file | **Quality**: `auto`, `best`, `good`, `eco`, `low` |
| `thumbnail` | A still frame of a video | **Start**: the time in seconds (`2.5`) or percent (`10p`); empty picks the best frame. **Format**, default `jpg` |
| `trim` | A part of a video | **Start**, **End**, **Duration**, in seconds or percent |
| `custom` | Your own [transformation string](https://cloudinary.com/documentation/transformation_reference) | **Transformation String**, such as `c_fill,w_400,h_400/e_grayscale` |

- **After Transformation** takes the `transformation` of an earlier `transformUrl` step to chain them, for example resize then optimize.
- **URL Type** `fetch` changes an image from the web: put its link in **Public ID**. New accounts block fetch links until you allow them (see [Troubleshooting](#fetch-links-give-401)).
- **Version** (from `upload`) skips old cached copies after an overwrite. **Custom Domain** uses your own delivery domain.

### AI Images

`generateImage` uses Cloudinary's Image Generation. With **Reference Images** (up to 4 `https://` links or asset IDs), the prompt says what to change; without them, it creates a new image.

- **Model:** a family such as `nano-banana`, `flux`, `gpt-image`, `recraft`, `ideogram`, with **Model Tier** `standard` or `premium`, or an exact model ID such as `flux-2-pro`. Empty: **Auto Model** picks one for `balanced`, `quality` or `economy` (fewest credits), or Cloudinary's default.
- **Size:** **Aspect Ratio** (`1:1`, `16:9`, `9:16`, `4:3`, `3:4`) with **Resolution** (`0.5K` to `4K`), or **Width** and **Height** together (64 to 4096).
- **Save to Library** on keeps the image as an asset (with **Public ID** if you give one). Off gives a temporary link that works for 24 hours.
- Each image uses AI credits: the free plan has 50 a month, and `limits.addons_quota` in the result shows what is left. **Run in Background** returns a `task_id` at once: read it with `getGenerationTask`, or give a **Notification URL**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The asset, the search results, the link or the generated image |
| `error` | `Error` | A missing or wrong field, a refused key, or an asset that is not found |

### Output Structure

**`upload`** (also **`getAsset`**, with more fields)

```json
{
  "asset_id": "0d47835305f47f8faecce93df630ae52",
  "public_id": "fusion-test/shoe-1",
  "version": 1798760447,
  "signature": "…",
  "width": 864,
  "height": 576,
  "format": "jpg",
  "resource_type": "image",
  "created_at": "2026-12-31T23:40:47Z",
  "tags": ["fusion-test", "summer"],
  "bytes": 109669,
  "type": "upload",
  "url": "http://res.cloudinary.com/dxyz123/image/upload/v1798760447/fusion-test/shoe-1.jpg",
  "secure_url": "https://res.cloudinary.com/dxyz123/image/upload/v1798760447/fusion-test/shoe-1.jpg",
  "asset_folder": "fusion-test",
  "display_name": "shoe-1",
  "context": { "custom": { "alt": "Red shoe" } },
  "original_filename": "sample"
}
```

Videos also have `duration`, `frame_rate` and `audio`. With **Overwrite** off and a Public ID that exists, the old asset comes back with `"existing": true`.

**`searchAssets`**

```json
{
  "total_count": 8,
  "time": 12,
  "resources": [
    { "asset_id": "…", "public_id": "fusion-test/dog", "resource_type": "video", "format": "mp4", "bytes": 9094354, "secure_url": "https://res.cloudinary.com/…/dog.mp4", "tags": ["fusion-test"] }
  ],
  "next_cursor": "4b5f…"
}
```

With **Return All**, `count` holds the number of `resources` returned. **`getTags`**: `{ "tags": ["sale", "summer"], "next_cursor": null }`.

**`deleteAssets`**

```json
{ "deleted": { "fusion-test/old-1": "deleted", "fusion-test/nothing": "not_found" }, "deleted_counts": { … }, "partial": false }
```

**`updateTags`**: `{ "public_ids": ["fusion-test/dot", "fusion-test/shoe-1"], "tags": ["sale"] }`. **`updateMetadata`**: `{ "public_ids": ["fusion-test/shoe-1"] }`.

**`transformUrl`**

```json
{
  "secure_url": "https://res.cloudinary.com/dxyz123/image/upload/c_limit,w_300/f_auto,q_auto:eco/fusion-test/shoe-1",
  "transformation": "c_limit,w_300/f_auto,q_auto:eco",
  "public_id": "fusion-test/shoe-1",
  "resource_type": "image",
  "type": "upload"
}
```

**`videoPlayer`**

```json
{
  "embed_url": "https://player.cloudinary.com/embed/?cloud_name=dxyz123&public_id=fusion-test%2Fdog&player[autoplayMode]=always&player[muted]=true&player[fluid]=true",
  "iframe_html": "<iframe src=\"https://player.cloudinary.com/embed/?…\" style=\"width:100%;aspect-ratio:16/9\" allow=\"autoplay; fullscreen; encrypted-media; picture-in-picture\" allowfullscreen frameborder=\"0\"></iframe>",
  "public_id": "fusion-test/dog",
  "resource_type": "video"
}
```

**`generateImage`** with **Simplify** on and **Save to Library** on

```json
{
  "asset_id": "70bc4e6762b605c7c5205d0f0cc4f181",
  "public_id": "fusion-test/gen-shoe",
  "secure_url": "https://res.cloudinary.com/dxyz123/image/upload/v1798760964/fusion-test/gen-shoe.webp",
  "storage_type": "managed_asset",
  "format": "webp",
  "width": 1024,
  "height": 1024,
  "bytes": 91854,
  "model": { "family": "mai-image", "id": "mai-image-2.7-flash", "tier": "standard" },
  "limits": { "addons_quota": [ { "type": "image_generation", "limit": 50, "remaining": 46, "used_by_request": 2 } ] },
  "request_id": "…"
}
```

With **Save to Library** off, `storage_type` is `temporary` and `expires_at` says when the link stops working. Several images come in `images`, with `count`. With **Run in Background**: `{ "task_id": "1363…", "status": "pending" }`. **`getGenerationTask`** returns the same image fields once `status` is `completed` (`pending`, `processing`, `completed` or `failed`). With **Simplify** off, the answer is the one Cloudinary sends, with the image in `data.assets`.

**`getUsage`**

```json
{
  "plan": "Free",
  "last_updated": "2026-12-30",
  "credits": { "usage": 0.01, "limit": 25, "used_percent": 0.04 },
  "storage": { "usage": 0 },
  "bandwidth": { "usage": 0 },
  "media_limits": { "image_max_size_bytes": 10485760, "video_max_size_bytes": 104857600, "raw_max_size_bytes": 10485760 }
}
```

**`getMetadataFields`**: `{ "metadata_fields": [ { "external_id": "sku", "label": "SKU", "type": "string", … } ] }`. **`makeApiCall`**: `{ "statusCode": 200, "headers": { … }, "body": { … } }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Upload a Photo from a Form

| Field | Value |
|-------|-------|
| Operation | `upload` |
| File | the link of the photo, with **Expression** |
| Folder | `orders` |
| Tags | `form, to-check` |
| Context | `{"customer": "the customer's email, with Expression"}` |

`secure_url` holds the link of the photo for the next node.

### Example: A WebP Thumbnail Link

| Field | Value |
|-------|-------|
| Operation | `transformUrl` |
| Public ID | the `public_id` from `upload` |
| Transformation | `crop` |
| Aspect Ratio | `1:1` |
| Width | `300` |
| Format | `webp` |

### Example: Clean a Folder

1. `searchAssets` with **Search Expression** `folder=tmp AND created_at<1w` (older than a week) and **Return All** on.
2. `deleteAssets` with **Public IDs** set to the `public_id` of each result, with **Expression**.

### Example: A Product Picture with AI

| Field | Value |
|-------|-------|
| Operation | `generateImage` |
| Prompt | `A red sneaker on a white background, studio light` |
| Aspect Ratio | `1:1` |
| Image Format | `webp` |
| Save to Library | on |
| Public ID | `products/ai/sneaker-1` |

### Example: Change an Image with AI

| Field | Value |
|-------|-------|
| Operation | `generateImage` |
| Prompt | `Make the sneaker green` |
| Reference Images | the `asset_id` from `upload` |
| Save to Library | off |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Upload an image to Cloudinary
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Cloudinary** | **Cloud Name**: yours, **API Key** and **API Secret**: your secrets, **Operation** `upload`, **File** `https://res.cloudinary.com/demo/image/upload/sample.jpg`, **Public ID** `test/sample` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the new asset and its `secure_url`.

### Common Patterns

- **Upload and share:** Webhook (a file link) → Cloudinary (`upload`) → Cloudinary (`transformUrl`, `optimize`) → Slack
- **Catalog images:** Google Sheets (image links) → Cloudinary (`upload` with **Folder** `products`) → Google Sheets (`secure_url`)
- **Clean up:** Schedule Trigger → Cloudinary (`searchAssets`) → Cloudinary (`deleteAssets`)
- **New uploads:** Cloudinary Trigger (`newAsset`) → Cloudinary (`transformUrl`) → your shop
- **AI pictures:** Cloudinary (`generateImage` with **Run in Background**) → Delay → Cloudinary (`getGenerationTask`)
- **Video page:** Cloudinary (`upload` with **File Type** `video`) → Cloudinary (`videoPlayer`) → your CMS (`iframe_html`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Fetch links give 401

**Cause:** New Cloudinary accounts block links of type `fetch` (URL Type `fetch` in `transformUrl`). The image does not load, and the answer has the header `X-Cld-Error: Images of type fetch are restricted in this account`.

**Solution:** In Cloudinary, open **Settings**, then **Security**, and untick **Fetched URL** under **Restricted image types**, then click **Save**. You can also list the sites you allow in **Allowed fetch domains**.

#### A new asset does not show in `searchAssets`

**Cause:** The search index takes a few seconds to add new assets.

**Solution:** Wait a few seconds before you search, or use `getAsset` with the `public_id`, which works at once.

#### The file is too large

**Cause:** Each plan has a size limit for each file (free plan: 10 MB for images and raw files, 100 MB for videos). `getUsage` shows yours in `media_limits`.

**Solution:** Give a smaller file, or upgrade the plan.

#### No AI credits left

**Cause:** Each generated image uses AI credits from a monthly quota (free plan: 50).

**Solution:** `limits.addons_quota` in each result shows what is left. Use **Auto Model** `economy` and a smaller **Resolution**, or upgrade the plan.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'cloudName' is required. …` | **Cloud Name** is empty | Copy it from **Settings**, **API Keys** |
| `'apiKey' must be the numeric API Key …, not the API Secret.` | The secret is in **API Key** | Put the numeric key in **API Key** and the secret in **API Secret** |
| `Cloudinary API Error: 401 Invalid Signature … Check the API Secret: …` | **API Secret** does not match **API Key** (uploads and tags) | Copy the API Secret of this key again |
| `Cloudinary API Error: 401 api_secret mismatch …` | **API Secret** does not match **API Key** | Copy the API Secret of this key again |
| `Cloudinary API Error: 401 disabled api_key …` | The key is wrong or turned off | Check the key in **Settings**, **API Keys** |
| `Cloudinary API Error: 401 cloud_name mismatch …` | The key belongs to another cloud | Check **Cloud Name** |
| `'file' is required: …` | **File** is empty | Give a link or base64 content |
| `'file' must be a link (https://…) or base64 content.` | **File** is neither | Give a full link or base64 content |
| `Cloudinary API Error: 404 Resource not found - https://…` | Cloudinary could not download the link | Check that the link opens in a browser without a login |
| `Cloudinary API Error: 404 Resource not found - fusion-test/x` | No asset with this public ID and type | Check **Public ID**, **Asset Type** and **Delivery Type** |
| `Cloudinary API Error: 400 The following metadata fields do not exist: ["sku"]` | The field is not in your library | Create it in Cloudinary, or use a name from `getMetadataFields` |
| `Cloudinary API Error: 400 Query Error (at position 15) …` | The search expression is wrong | Fix it; see [search expressions](https://cloudinary.com/documentation/search_expressions) |
| `resize needs a Width and/or a Height.` | Both are empty | Fill one of them |
| `'format' is required for convert, …` | **Format** is empty | Give a format such as `webp` |
| `thumbnail needs Asset Type video.` | `thumbnail` and `trim` work on videos | Set **Asset Type** to `video` |
| `'prompt' is required: …` | **Prompt** is empty | Describe the image |
| `generateImage needs both Width and Height, or neither.` | Only one is filled | Fill both, or use **Aspect Ratio** |
| `Cloudinary API Error: 400 model not supported: id … [MG_00400]` | **Model** is unknown | Use a family such as `flux`, or leave it empty |
| `Cloudinary API Error: 400 invalid task id [MG_00002]` | **Task ID** is wrong | Use the `task_id` from `generateImage` |
| `Cloudinary API Error: 420 Rate Limit Exceeded` | Too many Admin API calls this hour | The node waits when Cloudinary says how long; otherwise try again later |
| `'path' must be in your cloud: …` | **Path** points to another cloud or site | Give a path such as `/resources/image` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Cloudinary Trigger](/docs/cloudinary-trigger) - Start a workflow on new or tagged assets
- [HTTP Request](/docs/http-request) - Download a file from its `secure_url`
- [Google Drive](/docs/google-drive-file) - Move files between Drive and Cloudinary
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | First version: upload, assets, search, tags, metadata, transform links, video player, AI images, usage and API calls. With the Cloudinary Trigger |

<!-- /SECTION: changelog -->
