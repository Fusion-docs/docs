---
node_id: "creatomate"
title: "Creatomate"
description: "Render videos, images and GIFs from Creatomate templates or JSON, and read renders and templates."
category: "storage-files"
subcategory: "files-documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - creatomate
  - video
  - image
  - gif
  - render
  - template
related_nodes:
  - creatomate-trigger
  - manual-trigger
  - log
  - http-request
---

<!-- SECTION: header -->
# Creatomate

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Make videos, images and GIFs from your [Creatomate](https://creatomate.com) templates: change the texts, pictures and videos of a template for each run, and get the link of the finished file. The node needs the API key of a Creatomate project.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Pick a template, say what to change in it, such as the text of `Text-1`, and the node renders it. By default the node waits until the file is ready and returns its `url` on the `success` output.

### Key Features

- **Render a template:** Change the dynamic elements of a template with **Modifications**
- **Render from JSON:** Describe the whole video or image in RenderScript JSON, with no template
- **Wait for the file:** The node waits until the render is done and returns the final link, or returns at once if you prefer
- **Size and data:** Scale the output down, set a largest width or height, and keep your own **Metadata** with the render
- **Read renders and templates:** Get the status of a render, list your templates, and see the names of the elements you can change
- **Any other endpoint:** **Make an API Call** reaches every Creatomate endpoint, with your key already added

### Use Cases

- Make a video for each new product, with its name, price and photo
- Make a social media image for each blog post
- Send a personal video to each new customer
- Make a set of ad sizes from one template

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API key: see [Get the API Key](#get-the-api-key).
2. Drag a **Manual Trigger**, a **Creatomate** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **Creatomate**, paste the key in **API Key** and choose **Operation** `getTemplate`.
4. In **Template ID**, paste the ID of one of your templates. See [Find the Template ID](#find-the-template-id).
5. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the template and its `dynamic_elements`: these are the names to use in **Modifications**.
6. Change **Operation** to `renderTemplate`, add a row in **Modifications** with **Key** `Text-1` and a **Value** of your choice, then run it again. The **Log** node shows `"status": "succeeded"` and the `url` of the video.

### Get the API Key

1. Create an account on [creatomate.com](https://creatomate.com) and open a project.
2. Click **Project Settings**, then **API**.
3. Copy the **API Key**. Each project has its own key, and it only reaches the templates and renders of that project.
4. Save it as a Fusion secret, and choose the secret in **API Key** with **Expression**.

The **Public Token** on the same page is for the Creatomate web editor. The node does not use it.

Each render uses credits from your Creatomate plan, also a render that fails. Reading renders and templates is free. On the free plan the output is at most 480 pixels wide or high. See [Creatomate pricing](https://creatomate.com/pricing).

### Find the Template ID

- Run **Operation** `listTemplates`: each template has its `id`.
- Or open the template in Creatomate, click **Use Template**, then **API Integration**. The ID is in the code shown there.

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `renderTemplate` | Render a Template | Makes a video, image or GIF from a template | Template ID, Modifications, Modifications (JSON), and the [render options](#render-options) |
| `renderJson` | Render from JSON | Makes a video, image or GIF from RenderScript JSON | JSON, and the [render options](#render-options) |
| `getRender` | Get a Render | Returns the status and link of a render | Render ID |
| `listTemplates` | — | Returns the templates of the project | Tags |
| `getTemplate` | — | Returns one template and the names of its dynamic elements | Template ID |
| `makeApiCall` | Make an API Call | Calls any Creatomate endpoint | URL, Method, Headers, Query String, Body |

To start a workflow when a render is done, use the [Creatomate Trigger](/docs/creatomate-trigger) (**Watch Render** in Make).

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | API key of your Creatomate project |
| Operation | `operation` | `string` | ✅ Yes | `renderTemplate` | One of the [operations](#operations) |
| Template ID | `templateId` | `string` | With `renderTemplate`, `getTemplate` | — | ID of the template |
| Modifications | `modifications` | `array` | — | — | What to change, one row per change. **Key**: the name of an element, such as `Text-1`, or an element and a property, such as `Text-1.fill_color`. **Value**: the new text, the link of a picture or video, or the new property value |
| Modifications (JSON) | `modificationsJson` | `string` | — | — | The same as a JSON object, for numbers, `true` / `false`, or many keys: `{"Text-1": "Hello", "duration": 5}`. A row in **Modifications** wins over the same key here |
| JSON | `source` | `string` | With `renderJson` | — | RenderScript: `output_format`, `width`, `height`, `elements`… See the [RenderScript docs](https://creatomate.com/docs/json/introduction) |
| Render ID | `renderId` | `string` | With `getRender` | — | The `id` returned by a render |
| Tags | `tags` | `string` | — | — | Only the templates with these tags, separated by commas |
| URL | `url` | `string` | With `makeApiCall` | — | Path after `https://api.creatomate.com`, such as `/v2/templates` |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The key is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### Render Options

These fields are used by `renderTemplate` and `renderJson`.

| Field in the form | Name | Type | Default | Description |
|-------------------|------|------|---------|-------------|
| Render Scale | `renderScale` | `number` | `1` | Size of the output: `1` is 100 %, `0.5` is half. Not used when **Max Width** or **Max Height** is set |
| Max Width | `maxWidth` | `number` | — | Largest width in pixels. The output keeps its proportions |
| Max Height | `maxHeight` | `number` | — | Largest height in pixels. The output keeps its proportions |
| Metadata | `metadata` | `string` | — | Any text to keep with the render, such as an order ID. It comes back in the output and in the [Creatomate Trigger](/docs/creatomate-trigger) |
| Webhook URL | `webhookUrl` | `string` | — | Address that Creatomate calls when this render is done, such as the **Draft URL** or **Production URL** of a [Creatomate Trigger](/docs/creatomate-trigger) |
| Wait for Result | `waitForResult` | `boolean` | `true` | On: the node waits until the render is done and returns the final result. Off: the node returns at once, with `status` `planned` |
| Wait Timeout (seconds) | `waitTimeout` | `number` | `300` | Longest wait, from 1 to 900 seconds |

Make starts the render and returns at once. In Fusion, **Wait for Result** is on by default, so the next node gets a file that is ready. For long videos, turn it off and add a [Creatomate Trigger](/docs/creatomate-trigger) to the same workflow: the render calls it when it is done, and the steps after the trigger get the file. You can also use **Get a Render** later.

### Render Status

| `status` | Meaning |
|----------|---------|
| `planned` | The render is in the queue |
| `waiting` | Creatomate is waiting for files of the render, such as a video to download |
| `transcribing` | Creatomate is making subtitles |
| `rendering` | The file is being made |
| `succeeded` | The file is ready at `url` |
| `failed` | The render failed. `error_message` says why |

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
| `success` | `object` | The render, the templates, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong key, a call refused by Creatomate, or a render that failed while the node waited |

### Output Structure

**`renderTemplate`, `renderJson` and `getRender`**

```json
{
  "id": "7bd56ab1-114e-4ab2-af18-5bb08879fec4",
  "status": "succeeded",
  "url": "https://f002.backblazeb2.com/file/creatomate-.../7bd56ab1-114e-4ab2-af18-5bb08879fec4.mp4",
  "snapshot_url": "https://f002.backblazeb2.com/file/creatomate-.../7bd56ab1-114e-4ab2-af18-5bb08879fec4-snapshot.jpg",
  "template_id": "02ce0638-9f73-439f-8c5e-ebafdce7681a",
  "template_name": "Starter template",
  "template_tags": [],
  "output_format": "mp4",
  "render_scale": 0.2962962962962963,
  "width": 320,
  "height": 320,
  "frame_rate": 25,
  "duration": 11.52,
  "file_size": 966154,
  "modifications": {
    "Text-1": "Hello from Fusion",
    "Text-2": "Creatomate node"
  },
  "metadata": "order-42"
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the render, for **Get a Render** |
| `status` | See [Render Status](#render-status) |
| `url` | Link of the file. It works once `status` is `succeeded` |
| `snapshot_url` | A picture of the video, for templates that have one |
| `template_id`, `template_name`, `template_tags` | The template used, with `renderTemplate` |
| `output_format` | `mp4`, `gif`, `jpg`, `png`… |
| `width`, `height` | Size of the file in pixels |
| `frame_rate`, `duration` | For videos and GIFs: frames per second and length in seconds |
| `file_size` | Size of the file in bytes |
| `modifications`, `metadata` | What you sent |
| `error_message` | Why the render failed, with `getRender` and when **Wait for Result** is off |

With **Wait for Result** off, the output only has `id`, `status` (`planned`), `url`, `output_format` and what you sent. The file is not at `url` yet.

**`listTemplates`**

```json
{
  "templates": [
    {
      "id": "02ce0638-9f73-439f-8c5e-ebafdce7681a",
      "name": "Starter template",
      "tags": [],
      "created_at": "2026-12-30T12:40:10.549Z",
      "updated_at": "2026-12-30T12:40:10.549Z"
    }
  ],
  "count": 1
}
```

**`getTemplate`**

```json
{
  "id": "02ce0638-9f73-439f-8c5e-ebafdce7681a",
  "name": "Starter template",
  "tags": [],
  "source": { "width": 1080, "height": 1080, "duration": "11.5 s", "elements": [] },
  "created_at": "2026-12-30T12:40:10.549Z",
  "updated_at": "2026-12-30T12:40:10.549Z",
  "dynamic_elements": ["Video", "Text-1", "Text-2"]
}
```

`source` is the whole template in RenderScript. `dynamic_elements` lists the elements marked **Dynamic** in the template editor: use these names as **Key** in **Modifications**.

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "content-type": "application/json; charset=utf-8", "x-ratelimit-remaining": "29" },
  "body": []
}
```

`body` is the answer of Creatomate as it is, and `headers` its response headers.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: A Product Video

| Field | Value |
|-------|-------|
| Operation | `renderTemplate` |
| Template ID | the ID of your template |
| Modifications | `Title` = the product name, `Photo` = the link of the product photo, `Price.text` = the price, each with **Expression** |
| Metadata | the product ID, with **Expression** |

`url` is the link of the video, ready to post or send.

### Example: A Small Image From JSON

| Field | Value |
|-------|-------|
| Operation | `renderJson` |
| JSON | `{"output_format": "jpg", "width": 640, "height": 360, "fill_color": "#1e3a8a", "elements": [{"type": "text", "text": "Hello", "fill_color": "#ffffff"}]}` |

### Example: Start a Long Render and Get It Later

| Field | Value |
|-------|-------|
| Operation | `renderTemplate` |
| Template ID | the ID of your template |
| Wait for Result | off |

Save the `id`. Later, a second **Creatomate** node with **Operation** `getRender` and this **Render ID** returns the status and the link.

### Example: Templates With a Tag

| Field | Value |
|-------|-------|
| Operation | `listTemplates` |
| Tags | `Instagram` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Render a video from a template
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Creatomate** | **API Key**: your key, **Operation** `renderTemplate`, **Template ID**: your template, **Modifications**: `Text-1` = `Hello` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `"status": "succeeded"` and the `url` of the video.

### Common Patterns

- **Video per product:** Shopify or a database → Creatomate (`renderTemplate`) → post the `url` on social media
- **Long videos:** in one workflow, Manual Trigger → Creatomate (`renderTemplate`, **Wait for Result** off), and Creatomate Trigger → the next steps. Set **Webhook URL** to the **Draft URL** (or **Production URL**) of the trigger
- **Image per post:** RSS or a CMS → Creatomate (`renderJson`) → upload the image

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The render fails with `Source error`

**Cause:** The template or the JSON has an element that Creatomate cannot use, such as a wrong `type`, or a link to a file that cannot be downloaded.

**Solution:** Check the element named in the message. Open each picture or video link in a browser to see that it works.

#### A modification changes nothing

**Cause:** The element is not marked **Dynamic** in the template, or its name is different.

**Solution:** Run `getTemplate` and use a name from `dynamic_elements`. Names are case-sensitive.

#### `… is still rendering after 300 s`

**Cause:** The video is long and **Wait Timeout** was reached. The render goes on in Creatomate.

**Solution:** Raise **Wait Timeout** up to 900, or turn **Wait for Result** off and use the [Creatomate Trigger](/docs/creatomate-trigger) or **Get a Render**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Paste your key. See [Get the API Key](#get-the-api-key) |
| `'templateId' is required.` | **Template ID** is empty | Paste the ID. See [Find the Template ID](#find-the-template-id) |
| `'templateId' must be an ID …` | **Template ID** is not an ID | Paste only the ID, such as `02ce0638-9f73-439f-8c5e-ebafdce7681a` |
| `'modificationsJson' is not valid JSON …` | **Modifications (JSON)** has a typo | Check the quotes, commas and braces |
| `'source' is required.` | **JSON** is empty | Paste your RenderScript |
| `'source' must have an "elements" list …` | **JSON** has no `elements` | Add the list of elements |
| `'waitTimeout' must be a whole number of seconds from 1 to 900.` | **Wait Timeout** is out of range | Use a number from 1 to 900, or leave it empty |
| `Creatomate render … failed: …` | The render failed | See [The render fails](#the-render-fails-with-source-error) |
| `Creatomate API Error: 401 The provided API key is invalid.` | The key is wrong | Copy it again from **Project Settings → API** |
| `Creatomate API Error: 402 …` | No credits are left | Add credits to your Creatomate plan |
| `Creatomate API Error: 400 The parameter 'template_id' should be a valid template ID.` | No template has this ID in the project | Check the ID, and that the key is from the same project |
| `Creatomate API Error: 404 No render was found with that ID.` | No render has this ID in the project | Check the **Render ID** |
| `Creatomate API Error: 429 …` | More than 30 calls in 10 seconds | The node waits and tries again twice. Space out the runs |
| `'url' must be a path under https://api.creatomate.com …` | **URL** points to another site | Type only the path, such as `/v2/templates` |
| `Creatomate network error: …` | The server running Fusion cannot reach Creatomate | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Creatomate Trigger](/docs/creatomate-trigger) - Start a workflow when a render is done
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
