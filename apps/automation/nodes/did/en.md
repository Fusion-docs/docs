---
node_id: "did"
title: "D-ID: Generate Avatar Video"
description: "Make the face of a photo speak in a video, from a text or an audio file."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - d-id
  - avatar
  - video
  - text-to-video
related_nodes:
  - http-request
  - function
  - delay
  - if-else
---

<!-- SECTION: header -->
# D-ID: Generate Avatar Video

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Make the face of a photo speak in a video with [D-ID](https://www.d-id.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give a photo and a text, or a photo and an audio file. D-ID creates a video where the person of the photo says it.

D-ID needs some time to create the video. The node starts the work and returns its `id`. You then ask for the video with this `id`: see [Example: Get the Video](#example-get-the-video).

### Key Features

- **From a text:** D-ID reads it with a voice
- **From an audio file:** The person speaks with your own recording
- **Options:** Keep the full photo, add an expression, add a silence at the end

### Use Cases

- Create a welcome video for each new customer
- Turn a short text into a presentation video
- Give a face to a recorded message

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **D-ID: Generate Avatar Video** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **D-ID** node. Type your API key. In **Script**, choose the type `text` and type your text in **Input**. Type the link of the photo in **Source URL**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the `id` of the video.

### Get Your API Key

1. Sign in to [D-ID Studio](https://studio.d-id.com) and open the [account settings](https://studio.d-id.com/account-settings).
2. Open the **API keys** tab, click **New Key**, and copy the key. D-ID shows it only once. A trial plan allows one key.
3. Paste the full key in **API Key**. It has two parts with `:` between them: keep both.

Each video uses credits of your D-ID account.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | The full key of your D-ID account |
| Script | `script` | `object` | ✅ Yes | — | What the person says: see below |
| Source URL | `sourceUrl` | `string` | ✅ Yes | — | The public link of the photo. It starts with `https` and ends with `.jpg`, `.jpeg` or `.png` |
| Config | `config` | `object` | ❌ No | — | The options of the video: see below |

### Script

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Type | `type` | `string` | ✅ Yes | — | `text` or `audio` |
| Input | `input` | `string` | For `text` | — | The text to say, from 3 to 40,000 characters |
| Ssml | `ssml` | `string` | ❌ No | — | Type `true` when **Input** is written in SSML, a format that adds pauses and tones to a text. Leave it empty for a normal text |
| Audio URL | `audioUrl` | `string` | For `audio` | — | The public link of the audio file. 15 MB and 10 minutes maximum |

### Config

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Result Format | `resultFormat` | `string` | ❌ No | `mp4` | The format of the video |
| Fluent | `fluent` | `boolean` | ❌ No | `false` | Make the end of the movement join its start, without a jump |
| Pad Audio | `padAudio` | `number` | ❌ No | `0` | Silence at the end, from 0 to 60 seconds. It makes the video longer, so it uses more credits |
| Stitch | `stitch` | `boolean` | ❌ No | `false` | Show the full photo. Without it, the video shows only the area of the face |
| Driver Expressions | `driverExpressions` | `record` | ❌ No | — | The expressions of the face: see the example below |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | D-ID accepted the request. The video is not ready yet |
| `error` | `Error` | D-ID refused the request |

### Output Structure

```json
{
  "id": "tlk_AbCs-xcz",
  "object": "talk",
  "created_at": "2026-12-25T13:56:54.995Z",
  "created_by": "123",
  "status": "created"
}
```

| Field | Description |
|-------|-------------|
| `id` | The ID of the video. Use it to get the video |
| `status` | `created`: D-ID received the request |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get the Video

Add these nodes after **D-ID**:

1. A **Function** node, which prepares the address of the video:

```javascript
return { url: "https://api.d-id.com/talks/" + input.id };
```

2. A **Delay** node with **Duration** `30000`, to wait 30 seconds.
3. An **HTTP Request** node:

| Field | Value |
|-------|-------|
| URL | Click **Expression**, open **Function**, then `success`, and choose `url` |
| Method | `GET` |
| Headers | Name `Authorization`, value `Basic ` followed by your API key |

When the video is ready, `body` contains `"status": "done"` and the link of the video in `result_url`. The link works for 24 hours, so save the video before. For another status, see **Troubleshooting**.

---

### Example: Say the Name of Each Customer

Add a **Function** node before **D-ID**:

```javascript
return { message: "Hello " + input.name + ", welcome to our shop." };
```

In **Script**, click **Expression** next to **Input**, open **Function**, then `success`, and choose `message`.

---

### Example: Use Your Own Voice

In **Script**, choose the type `audio` and type the link of your recording in **Audio URL**, such as `https://example.com/hello.mp3`.

---

### Example: Add a Smile

In **Config**, add one line to **Driver Expressions**:

| Name | Value |
|------|-------|
| `expressions` | `[{"start_frame": 0, "expression": "happy", "intensity": 1}]` |

| Key | Description |
|-----|-------------|
| `start_frame` | The image of the video where the expression starts. `0` is the start |
| `expression` | `neutral`, `happy`, `serious` or `surprise` |
| `intensity` | From `0` (nothing) to `1` (strong) |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create an avatar video and get its link
```

Type your own API key in the **D-ID** node, and in the `Authorization` header of the **HTTP Request** node after `Basic `. Start the workflow, then click the **Manual Trigger**. After 30 seconds, open the result of **HTTP Request** to find the link of the video in `result_url`.

### Common Patterns

- **Welcome video:** Webhook Trigger → Function → D-ID → Delay → HTTP Request → an email node
- **Video from a generated text:** an AI node → D-ID → Delay → HTTP Request

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result has no `result_url`

**Cause:** D-ID is still working. The `status` is `created` or `started`.

**Solution:** Increase the **Delay**. A longer text needs more time.

#### The status is `error` or `rejected`

**Cause:** D-ID could not create the video, for example because no face was found or the content is not allowed.

**Solution:** Use a clear photo of one person, taken from the front, and check the text.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `D-ID API error (Status: 400): …` | A value is not accepted | Check the photo link, the text and the options |
| `D-ID API error (Status: 401): Unauthorized` | **API Key** is wrong or not complete | Paste the full key again, with its two parts |
| `D-ID API error (Status: 402): …` | Your account has no credits left | Add credits in D-ID Studio |
| `D-ID API error (Status: 403): …` | Your plan does not include this option | Turn the option off, or change your plan |
| `D-ID API error (Status: 451): …` | D-ID refused the photo, the text or the audio. Photos of celebrities are refused | Use another photo or another text |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Get the video when it is ready
- [Delay](/docs/delay) - Wait before you ask for the video
- [Function](/docs/function) - Prepare the text or the address
- [If-Else](/docs/if-else) - Continue only when the video is ready

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
