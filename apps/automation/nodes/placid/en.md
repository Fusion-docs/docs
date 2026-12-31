---
node_id: "placid"
title: "Placid"
description: "Make images, PDFs and videos from Placid templates, upload media, merge PDFs, and read, list or delete creatives."
category: "storage-files"
subcategory: "files-documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - placid
  - image
  - pdf
  - video
  - template
  - design
related_nodes:
  - placid-trigger
  - manual-trigger
  - log
  - http-request
---

<!-- SECTION: header -->
# Placid

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Make images, PDFs and videos, such as social posts, certificates or short clips, from your [Placid](https://placid.app) templates: send the texts and pictures of each run, and get the link of the finished file. The node needs an API token of your Placid project.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Pick a template, fill its layers, such as the text of `title` or the picture of `img`, and the node makes the file. By default the node waits until the file is ready and returns its link in `url` on the `success` output.

### Key Features

- **Create images, PDFs and videos:** Fill the layers of a template, and choose the size, format, quality or file name
- **Several pages or clips:** A PDF with one page per template, or a video with up to 5 clips
- **Wait for the file:** The node waits until the file is ready and returns its link, or returns at once if you prefer
- **Upload media:** Send a picture, video or audio file to Placid and use its link in a layer
- **Merge PDFs:** Join 2 to 10 PDFs into one
- **Read and delete creatives:** Get the status and link of an image, PDF or video, or delete it
- **Find your templates:** List the templates of the project, with filters, and read the layers of one
- **Any other endpoint:** **Make an API Call** reaches every Placid REST endpoint, with your token already added

### Use Cases

- Make a social post image for each new blog article
- Make a certificate PDF for each person who finishes a course
- Make a short video for each new product, with its photo and price
- Merge the PDFs of a month into one file

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API token: see [Get the API Token](#get-the-api-token).
2. Drag a **Manual Trigger**, a **Placid** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **Placid**, choose your token in **API Token** and choose **Operation** `listTemplates`.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your templates, with their `uuid` and `layers`.
5. Change **Operation** to `createImage`, paste the `uuid` in **Template UUID**, and add a row in **Layer Values**: **Key** `title.text`, **Value** `Hello`. Run it again. The **Log** node shows `"status": "finished"` and the `url` of the image.

### Get the API Token

1. Create an account on [placid.app](https://placid.app) and open a project.
2. In the project, open **API Tokens** and create a token.
3. Copy the token. It works only for the templates of this project.
4. Save it as a Fusion secret, and choose the secret in **API Token** with **Expression**.

Each file uses credits: 1 per image, 2 per PDF page, and 10 per 10 seconds of video. Reading, listing and deleting are free. While you build a workflow, turn on **Preview Mode** in the project settings in Placid: the files get a watermark and use no credits. See [Placid pricing](https://placid.app/pricing).

### Find the Template UUID and Layers

- Run **Operation** `listTemplates`: each template has its `uuid` and its `layers`, with their `name` and `type`.
- Or open the template in Placid: the UUID is in the page address and in the **API** panel of the editor.
- Run **Operation** `getTemplate` to read the layers of one template.

To use one saved version of a template, add `#` and its token, such as `9ghfsvwjzop5g#37cb06` (`revision.reference` in `getTemplate`).

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `createImage` | Create an Image | Makes an image from a template | Template UUID, Layer Values, Layers (JSON), Width, Height, Output File Name, Image Format, DPI, Color Mode, Create Now, Passthrough, Webhook URL, Transfer to S3, Wait for Finish, Wait Timeout |
| `createPdf` | Create a PDF | Makes a PDF from one template, or one page per template | Template UUID or Pages (JSON), Layer Values, Layers (JSON), Output File Name, DPI, Color Mode, Image Quality, Passthrough, Webhook URL, Transfer to S3, Wait for Finish, Wait Timeout |
| `createVideo` | Create a Video | Makes an mp4 video from one template, or up to 5 clips | Template UUID or Clips (JSON), Layer Values, Layers (JSON), Audio URL, Audio Duration, Audio Trim Start, Audio Trim End, Width, Height, FPS, Canvas Background, Output File Name, Passthrough, Webhook URL, Transfer to S3, Wait for Finish, Wait Timeout |
| `uploadMedia` | Upload Media | Sends a file to Placid and returns its link | File Name, File URL or File Data (base64) |
| `getImage` / `getPdf` / `getVideo` | — | Returns a creative, its status and its link | ID |
| `deleteImage` / `deletePdf` / `deleteVideo` | — | Deletes a creative and its file | ID |
| `mergePdfs` | — | Joins 2 to 10 PDFs into one | PDF URLs, Output File Name, Passthrough, Webhook URL, Wait for Finish, Wait Timeout |
| `listTemplates` | — | Returns the templates of the project | Collection ID, Title Contains, Tag, Order By, Limit |
| `getTemplate` | — | Returns one template and its layers | Template UUID |
| `makeApiCall` | Make an API Call | Calls any Placid REST endpoint | URL, Method, Headers, Query String, Body |

To start a workflow when Placid has made a file, use the [Placid Trigger](/docs/placid-trigger) (**Watch Images**, **Watch PDFs** and **Watch Videos** in Make).

### Fill the Layers

Each layer of a template has a name, such as `title` or `img`. Give its new values in **Layer Values**, one row per value:

| Key | Value | Effect |
|-----|-------|--------|
| `title.text` | `Meet Amina` | The text of the `title` layer |
| `title.text_color` | `#ff0000` | The color of the text |
| `img.image` | `https://example.com/photo.jpg` | The picture of the `img` layer |
| `logo.hide` | `true` | Hides the `logo` layer |
| `video.video` | `https://example.com/clip.mp4` | The video of a video layer |

The key is the layer name, a dot, then the property. `true`, `false` and numbers are sent as such. See [the layer properties](https://placid.app/docs/2.0/rest/layers) in the Placid docs.

You can also give all layers at once in **Layers (JSON)**, such as `{"title": {"text": "Hello"}, "img": {"image": "https://example.com/photo.jpg"}}`. The rows of **Layer Values** are added on top.

A picture or video URL must be public. Placid checks it at once: a URL it cannot read is refused with `422`.

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Token | `apiKey` | `string` | ✅ Yes | — | The API token of your Placid project |
| Operation | `operation` | `string` | ✅ Yes | `createImage` | One of the [operations](#operations) |
| Template UUID | `templateId` | `string` | With create operations and `getTemplate` | — | The UUID of the template. Not needed with **Pages (JSON)** or **Clips (JSON)** |
| Layer Values | `layerValues` | `array` | — | — | New values of the layers, one **Key** and **Value** per row. See [Fill the Layers](#fill-the-layers) |
| Layers (JSON) | `layers` | `object` | — | — | All layers as JSON |
| Pages (JSON) | `pages` | `array` | — | — | `createPdf`: one page per item, in order, such as `[{"template_uuid": "abc", "layers": {"title": {"text": "Page 1"}}}, {"template_uuid": "def"}]` |
| Clips (JSON) | `clips` | `array` | — | — | `createVideo`: up to 5 clips, in order, each with `template_uuid`, `layers` and the audio fields below |
| Audio URL | `audio` | `string` | — | — | `createVideo`: an mp3 file for the video |
| Audio Duration | `audioDuration` | `string` | — | `default` | `full`: the whole track. `auto`: cut it to the video length |
| Audio Trim Start / End | `audioTrimStart` / `audioTrimEnd` | `string` | — | — | Part of the track to use, such as `00:00:45` or `00:00:45.25` |
| ID | `creativeId` | `string` | With get and delete operations | — | The `id` of the image, PDF or video |
| PDF URLs | `urls` | `array` | With `mergePdfs` | — | 2 to 10 public PDF URLs, merged in this order |
| File Name | `fileName` | `string` | With `uploadMedia` | — | Name of the file with its extension, such as `photo.jpg` |
| File URL | `fileUrl` | `string` | — | — | `uploadMedia`: address of the file to send, up to 100 MB |
| File Data (base64) | `fileData` | `string` | — | — | `uploadMedia`: the file as base64, used when **File URL** is empty |
| Width (px) / Height (px) | `width` / `height` | `number` | — | — | New size. The template keeps its aspect ratio. Videos: up to 1920 |
| Output File Name | `filename` | `string` | — | — | Name of the file Placid makes, without the extension, such as `amina-card`. Placid adds the extension |
| Image Format | `imageFormat` | `string` | — | `default` | `auto` (jpg, or png when the canvas is transparent), `jpg`, `png` or `webp` |
| DPI | `dpi` | `number` | — | — | Image: 72, 150 or 300. PDF: 96, 150 or 300 |
| Color Mode | `colorMode` | `string` | — | `default` | `rgb`, or `cmyk` for print |
| Image Quality | `imageQuality` | `string` | — | `default` | `createPdf`: quality of the pictures in the PDF, `high`, `medium` or `low` |
| FPS | `fps` | `number` | — | — | `createVideo`: frames per second, 1 to 30. Empty: 25 |
| Canvas Background | `canvasBackground` | `string` | — | — | `createVideo`: behind clips of another size, a color such as `#000000`, or `blur` |
| More Modifications (JSON) | `modifications` | `object` | — | — | Other options of Placid's `modifications`, as JSON |
| Create Now | `createNow` | `boolean` | — | `false` | `createImage`: make the image at once instead of queueing it. At most 10 at the same time |
| Passthrough | `passthrough` | `string` | — | — | Text kept with the creative and sent back in its webhook, such as a record ID. Up to 1024 characters |
| Webhook URL | `webhookUrl` | `string` | — | — | Placid posts the result here when it is ready, such as the address of a [Placid Trigger](/docs/placid-trigger) |
| Transfer to S3 (JSON) | `transfer` | `object` | — | — | Also save the file in your S3 storage, such as `{"to": "s3", "key": "…", "secret": "…", "region": "eu-west-1", "bucket": "my-bucket", "path": "images/a.png", "visibility": "public"}`. Use Fusion secrets for the key and secret |
| Wait for Finish | `waitForFinish` | `boolean` | — | `true` | On: the node waits until the file is ready. Off: the node returns at once, with `status` `queued` |
| Wait Timeout (seconds) | `waitTimeout` | `number` | — | `300` | Longest wait, 1 to 3600 seconds. A file not ready by then is returned with `status` `queued` |
| Collection ID | `collectionId` | `string` | — | — | `listTemplates`: only this collection |
| Title Contains | `titleFilter` | `string` | — | — | `listTemplates`: only templates whose title has this text |
| Tag | `tag` | `string` | — | — | `listTemplates`: only templates with this tag |
| Order By | `orderBy` | `string` | — | `default` | `listTemplates`: `created_at-desc`, `created_at-asc`, `updated_at-desc`, `updated_at-asc`, `title-asc` or `title-desc` |
| Limit | `limit` | `number` | — | `100` | `listTemplates`: most templates returned, 1 to 1000 |
| URL | `url` | `string` | With `makeApiCall` | — | Path after `https://api.placid.app/api/rest`, such as `/templates` |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The token is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

Make starts the file and returns at once. In Fusion, **Wait for Finish** is on by default, so the next node gets a file that is ready. A video can take a few minutes; raise **Wait Timeout** for long videos.

### Creative Status

| `status` | Meaning |
|----------|---------|
| `queued` | Placid is making the file |
| `finished` | The file is ready at `url` |
| `error` | The file failed. `error_code`, `error_message` and `error_details` say why |

### Limits

- Placid accepts 60 calls a minute per token. The node waits and tries again when Placid answers `429`.
- A workflow in **Draft** stops after one hour. Publish it for long runs.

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
| `success` | `object` | The creative, the template, the list, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong token, a call refused by Placid, or a file that failed while the node waited |

### Output Structure

**`createImage` and `getImage`**

```json
{
  "id": 140638850,
  "type": "image",
  "status": "finished",
  "image_url": "https://placid-fra.fra1.digitaloceanspaces.com/production/rest-images/9ghfsvwjzop5g/rest-e4acf5065d710c3099bb0f7cbb24766d-ovts7ko0/amina-card.png",
  "transfer_url": null,
  "polling_url": "https://api.placid.app/api/rest/images/140638850",
  "passthrough": "order-77",
  "errors": [],
  "error_code": null,
  "error_message": null,
  "error_details": [],
  "url": "https://placid-fra.fra1.digitaloceanspaces.com/production/rest-images/9ghfsvwjzop5g/rest-e4acf5065d710c3099bb0f7cbb24766d-ovts7ko0/amina-card.png"
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the creative, for the get and delete operations |
| `status` | See [Creative Status](#creative-status) |
| `url` | Link of the file, the same as `image_url`, `pdf_url` or `video_url`. Added by Fusion so the next node can use one name |
| `image_url` / `pdf_url` / `video_url` | Link of the file from Placid |
| `transfer_url` | Link of the copy in your S3 storage, with **Transfer to S3** |
| `passthrough` | The text you sent in **Passthrough** |
| `error_code`, `error_message`, `error_details` | Why a file failed |

With **Wait for Finish** off, `status` is `queued` and the file URL is `null`. Read it later with `getImage`, or use a [Placid Trigger](/docs/placid-trigger).

**`createPdf`, `mergePdfs` and `getPdf`** have the same fields, with `"type": "pdf"` and `pdf_url`. **`createVideo` and `getVideo`** have `"type": "video"`, `video_url` and `status_display`.

**`uploadMedia`**

```json
{
  "url": "https://storage.placid.app/2026-12-31/f9013e38-583c-46dc-8416-bf29feb2e236.jpg",
  "fileName": "lion.jpg",
  "size": 125472
}
```

Use `url` in a layer, such as `img.image`.

**`listTemplates`**

```json
{
  "templates": [
    {
      "uuid": "9ghfsvwjzop5g",
      "title": "Employee Highlight",
      "thumbnail": "https://s3-placid-app.s3.eu-central-1.amazonaws.com/.../image-thumbnail.png",
      "width": 1200,
      "height": 1200,
      "tags": [],
      "layers": [
        { "name": "img", "type": "picture" },
        { "name": "title", "type": "text" },
        { "name": "subline", "type": "text" }
      ]
    }
  ],
  "count": 1,
  "hasMore": false
}
```

`hasMore` is `true` when the project has more templates than **Limit**.

**`getTemplate`** returns one template with the same fields, plus `revision.reference`, the UUID of this version.

**`deleteImage`, `deletePdf` and `deleteVideo`**

```json
{ "id": 140638297, "deleted": true }
```

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "content-type": "application/json" },
  "body": { "data": [], "links": {}, "meta": {} }
}
```

`body` is the answer of Placid as it is, and `headers` its response headers.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: A Social Post for Each Article

| Field | Value |
|-------|-------|
| Operation | `createImage` |
| Template UUID | the UUID of your post template |
| Layer Values | `title.text` = the article title, `img.image` = the article picture, with **Expression** |
| Image Format | `png` |

`url` is the link of the image, ready to post.

### Example: A PDF of Two Pages

| Field | Value |
|-------|-------|
| Operation | `createPdf` |
| Pages (JSON) | `[{"template_uuid": "cover", "layers": {"title": {"text": "Report"}}}, {"template_uuid": "page", "layers": {"title": {"text": "Results"}}}]` |
| Output File Name | `report` |

### Example: A Picture From Your Files

1. **Placid** with **Operation** `uploadMedia`, **File Name** `photo.jpg` and **File URL** the address of the file, or **File Data (base64)** from an earlier step.
2. **Placid** with **Operation** `createImage`, and a **Layer Values** row `img.image` = the `url` of step 1, with **Expression**.

### Example: Start Now, Get the File Later

| Field | Value |
|-------|-------|
| Operation | `createVideo` |
| Wait for Finish | Off |
| Webhook URL | the address of a [Placid Trigger](/docs/placid-trigger) |
| Passthrough | the ID of your record, with **Expression** |

The node returns at once. The workflow of the Placid Trigger starts when the video is ready, with the same `passthrough`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Make an image from a Placid template
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Placid** | **API Token**: your token, **Operation** `createImage`, **Template UUID**: your template, **Layer Values**: `title.text` = `Hello from Fusion` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `"status": "finished"` and the `url` of the image.

### Common Patterns

- **Post per article:** RSS or a CMS → Placid (`createImage`) → social network with the `url`
- **Certificate per student:** a form → Placid (`createPdf`) → email with the `url`
- **Long videos:** Placid (`createVideo`, **Wait for Finish** off, **Webhook URL**) → … and in another workflow [Placid Trigger](/docs/placid-trigger) → the next steps

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A layer keeps the text of the template

**Cause:** The key in **Layer Values** has another layer name than in the template, or no property.

**Solution:** Use the names from `getTemplate`, then a dot and the property, such as `title.text`. Names are case-sensitive.

#### The file is not ready after the wait

**Cause:** **Wait Timeout** was reached. The node returns the creative with `status` `queued`; Placid still makes the file.

**Solution:** Raise **Wait Timeout**, read it later with the get operation and its `id`, or use a [Placid Trigger](/docs/placid-trigger).

#### The file has a watermark

**Cause:** **Preview Mode** is on in the Placid project.

**Solution:** Turn it off in the project settings in Placid. Files then use credits.

#### The file still answers after a delete

**Cause:** Placid keeps the creative record after a delete, but removes the file.

**Solution:** Nothing to do: the file link no longer gives the file.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required. Create one in Placid: your project > API Tokens.` | **API Token** is empty | Choose your token. See [Get the API Token](#get-the-api-token) |
| `'templateId' is required.` | **Template UUID** is empty | Paste the UUID. See [Find the Template UUID and Layers](#find-the-template-uuid-and-layers) |
| `'templateId' must be a template UUID …` | **Template UUID** is not a UUID | Paste only the UUID, such as `9ghfsvwjzop5g` |
| `layerValues key '…' must be a layer name, a dot and a property …` | A **Layer Values** key has no property | Use `title.text`, not `title` |
| `'layers' is not valid JSON …` | **Layers (JSON)** has a typo | Check the quotes, commas and braces |
| `'clips' can have at most 5 clips.` | Too many clips | Use 5 clips or fewer |
| `'urls' must have 2 to 10 PDF URLs.` | **PDF URLs** has 1 or more than 10 items | Give 2 to 10 links |
| `'creativeId' must be the id of a creative …` | **ID** is not a number | Use the `id` of a create operation |
| `Placid image … failed: …` | The file failed | Read the message and the layer it names, then fix the value |
| `Placid API Error: 401 … Check the API token …` | The token is wrong or deleted | Copy it again from **API Tokens** in your project |
| `Placid API Error: 404 Template not found` | No template has this UUID in the project of the token | Check the **Template UUID** and that the token is from the same project |
| `Placid API Error: 422 The given data was invalid. (image: Cant find image on URL …)` | Placid cannot read the picture URL | Use a public link to the picture, or send it with `uploadMedia` first |
| `Placid API Error: 500 Server Error. Check the ID …` | No creative has this ID | Check the **ID** and the operation (image, PDF or video) |
| `Placid API Error: 429 …` | More than 60 calls a minute, even after retries | Slow down the workflow |
| `Placid: could not download fileUrl: …` | Fusion cannot read **File URL** | Check that the link is public |
| `'url' must be a path under https://api.placid.app/api/rest …` | **URL** points to another site | Type only the path, such as `/templates` |
| `Placid network error: …` | The server running Fusion cannot reach Placid | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Placid Trigger](/docs/placid-trigger) - Start a workflow when Placid has made a file
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial release |

<!-- /SECTION: changelog -->
