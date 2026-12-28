---
node_id: "synthesia"
title: "Synthesia: Generate Avatar Video"
description: "Create a video where an avatar reads your text with Synthesia."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - synthesia
  - video
  - avatar
  - text-to-video
  - ai
related_nodes:
  - if-else
  - schedule-trigger
---

<!-- SECTION: header -->
# Synthesia: Generate Avatar Video

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Create a video where an avatar reads your text.

> ⚠️ **The Synthesia video API is paid.** It needs a [Pro, Team or Enterprise plan](https://help.synthesia.io/en/articles/6341327-how-do-i-use-the-synthesia-api). This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Synthesia makes videos with avatars, which are virtual people who speak. The **Synthesia: Generate Avatar Video** node sends your text, one scene at a time, and asks Synthesia to create the video.

### Use Cases

- Turn a text into a training video
- Create a welcome video for new customers

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

1. Sign in to [Synthesia](https://app.synthesia.io) with a paid plan.
2. Create an API key by following the [Synthesia guide](https://help.synthesia.io/en/articles/6341327-how-do-i-use-the-synthesia-api).
3. Put the key in the `apiKey` field of the node.

> ⚠️ Keep your key private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your Synthesia account |
| `input` | `array` | ✅ Yes | — | Scenes of the video, see below |
| `test` | `boolean` | ❌ No | `true` | Create a test video with a watermark, without using credits |
| `title` | `string` | ❌ No | — | Title of the video |
| `description` | `string` | ❌ No | — | Description of the video |

### Scenes

Add one item to `input` for each scene.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `scriptText` | `string` | ✅ Yes | Text that the avatar says |
| `avatar` | `string` | ✅ Yes | Avatar ID, e.g. `anna_costume1_cameraA` |
| `background` | `string` | ❌ No | Background, e.g. `green_screen` |
| `avatarSettings.voice` | `string` | ❌ No | Voice ID |
| `avatarSettings.style` | `string` | ❌ No | Shape of the avatar's frame, e.g. `rectangular` |

> ⚠️ Keep `test` turned on while you try the node. When it is off, each video uses your credits.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from the service |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Test Video With One Scene

```json
{
  "test": true,
  "title": "Welcome",
  "input": [
    {
      "scriptText": "Hello and welcome!",
      "avatar": "anna_costume1_cameraA",
      "background": "green_screen"
    }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a test video with Synthesia
```

1. Open the **Synthesia** node and put your key in `apiKey`.
2. Change `scriptText`, keep `test` turned on, and save.
3. Start the workflow and fire the **Manual Trigger**.
4. Open your Synthesia account to see the video.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Synthesia refuses the key

**Cause:** The key is not valid, or your plan does not include the video API.

**Solution:** Check `apiKey` and your plan.

#### The avatar is not found

**Cause:** The ID in `avatar` does not exist, or your plan does not include this avatar.

**Solution:** Copy the ID of an avatar from your Synthesia account.

#### The video has a watermark

**Cause:** `test` is turned on.

**Solution:** Turn off `test` when your video is ready. This uses credits.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Choose what to do with the result
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
