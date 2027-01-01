---
node_id: "cloudinary-trigger"
title: "Cloudinary Trigger"
description: "Start a workflow when a file is uploaded to Cloudinary, or when an asset gets a tag, by checking the Cloudinary API at a regular interval."
category: "triggers"
subcategory: "Cloudinary"
version: "1.0.0"
language: "en"
last_updated: "2027-01-01"
author: "Fusion Team"
tags:
  - cloudinary
  - images
  - video
  - trigger
  - polling
related_nodes:
  - cloudinary
  - log
---

<!-- SECTION: overview -->
# Cloudinary Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a file is uploaded to [Cloudinary](https://cloudinary.com)**, in your whole library or in one folder, or **each time an asset gets a tag**, with the asset. You only give your cloud name, API Key and API Secret: no webhook and no public address are needed.

### Use Cases

- **Process new files:** Make thumbnails, fill a catalog or send each new photo to your shop.
- **Review queue:** Tag an asset `to-review` in Cloudinary, and the workflow sends it to the team.
- **Backups:** Copy each new video to another storage.

### How it works

1. **Workflow starts:** The node reads the newest assets (or every asset with the tag). What exists already never starts the workflow. A wrong cloud name, key or secret fails the start.
2. **Every interval:** The node reads them again.
3. **The workflow runs** once per new asset, oldest first.
4. **Workflow stops:** The checks stop.

- **New Asset:** at each check the node reads the newest assets, 100 at a time, and reads more while it finds assets it has not sent yet, up to 300. An asset created by AI in your library counts as an upload.
- **New Tagged Asset:** an asset counts when it gets the tag, even if it was uploaded long ago. If the tag is removed and added again, the asset starts the workflow again. The node reads up to 2,500 assets with the tag per check.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `cloudName` | `string` | Yes | Your cloud name, such as `dxyz123`. |
| `apiKey` | `string` | Yes | The numeric API Key. |
| `apiSecret` | `string` | Yes | The API Secret of that key. |

To get them: in Cloudinary, open **Settings** > **API Keys**. Save the API Key and the API Secret as Fusion secrets.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Event | `event` | `string` | No | `newAsset` | `newAsset`: a file is uploaded. `newTaggedAsset`: an asset gets the tag |
| Asset Type | `resourceType` | `string` | No | `image` | `image`, `video` (audio too) or `raw` (other files) |
| Delivery Type | `deliveryType` | `string` | No | `upload` | With `newAsset`: `upload` for public assets, `private` or `authenticated` |
| Folder | `folder` | `string` | No | — | With `newAsset`: only assets put in this folder, not its subfolders. The folder can be created later |
| Tag | `tag` | `string` | With `newTaggedAsset` | — | The tag to watch |
| Check Every (minutes) | `intervalMinutes` | `number` | No | `2` | How often to check, from 1 to 1440 minutes |

Each check uses one call of your Admin API limit (500 an hour on the free plan; a long tag list uses one call per 500 assets). Checking every 2 minutes uses 30 calls an hour.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One asset, with `event` (see below). |
| `error` | `object` | Checks started failing, as `{ name, message, status }`. It is sent once per outage, not at every check; the next successful check ends the outage. |

### Output Example

`newTaggedAsset`:

```json
{
  "event": "newTaggedAsset",
  "tag": "watch",
  "asset_id": "7f47b29afa3f6022ebb5ed6df4b746f2",
  "public_id": "fusion-test/timer",
  "format": "png",
  "version": 1798762410,
  "resource_type": "image",
  "type": "upload",
  "created_at": "2027-01-01T00:20:10Z",
  "bytes": 70,
  "width": 1,
  "height": 1,
  "asset_folder": "",
  "display_name": "timer",
  "url": "http://res.cloudinary.com/dxyz123/image/upload/v1798762410/fusion-test/timer.png",
  "secure_url": "https://res.cloudinary.com/dxyz123/image/upload/v1798762410/fusion-test/timer.png",
  "tags": ["fusion-test", "watch"]
}
```

`newAsset` gives the same fields with `"event": "newAsset"`, without `tag` and `tags`.

| Field | Description |
|-------|-------------|
| `event` | `newAsset` or `newTaggedAsset` |
| `asset_id` | ID of the asset, for the **Cloudinary** node (`getAsset`) or as a reference image of `generateImage` |
| `public_id` | Name of the asset with its folders, for `transformUrl`, `updateTags` or `deleteAssets` |
| `secure_url` | Link of the file |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when an asset gets a tag in Cloudinary
```

| Node | Settings |
|------|----------|
| **Cloudinary Trigger** | **Cloud Name**: yours, **API Key** and **API Secret**: your secrets, **Event** `newTaggedAsset`, **Tag** `watch`, **Check Every (minutes)**: `1` |
| **Log** | — |

Start the workflow, then add the tag `watch` to an image in Cloudinary. Within two minutes, the **Log** node shows the image.

For a smaller copy, add a **Cloudinary** node with **Operation** `transformUrl` and **Public ID** = `public_id` of the trigger.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API Key and the API Secret in Fusion's **Secrets** vault. Do not put them in exported workflows.

- The node only calls the Cloudinary Admin API, with the key and secret in a header.
- No public address is opened: the node only sends requests to Cloudinary.
- The key and secret are replaced by `[REDACTED]` if Cloudinary sends them back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Cloudinary API Error: 401 api_secret mismatch …` when the workflow starts
- **Cause:** The API Secret does not belong to the API Key.
- **Solution:** In Cloudinary, open **Settings** > **API Keys** and copy the secret of this key again.

#### `Cloudinary API Error: 401 cloud_name mismatch …` or `401 disabled api_key …`
- **Cause:** The key belongs to another cloud, or it is wrong or turned off.
- **Solution:** Check **Cloud Name** and **API Key** on the same page.

#### `'tag' is required: …`
- **Cause:** **Event** is `newTaggedAsset` and **Tag** is empty.
- **Solution:** Give the tag to watch.

#### The workflow does not start for an asset
- **Cause:** The asset was uploaded or tagged before the workflow started or while it was stopped, or it has another **Asset Type**, **Delivery Type** or **Folder**. A workflow in **Draft** stops by itself after one hour: publish it to **Production** to keep it running.
- **Solution:** Upload or tag it again while the workflow runs, and check the fields.

#### `Cloudinary Trigger: could not check for …: Cloudinary API Error: 420 Rate Limit Exceeded`
- **Cause:** The Admin API calls of this hour are used, by this trigger and your other Cloudinary nodes.
- **Solution:** The node waits until the limit resets, then checks again; assets added meanwhile are not lost. Raise **Check Every (minutes)** to use fewer calls.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Cloudinary](/docs/cloudinary) - Upload, transform, tag and delete assets
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2027-01-01 | Initial release |

<!-- /SECTION: changelog -->
