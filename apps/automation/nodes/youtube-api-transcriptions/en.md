---
node_id: "youtube-api-transcriptions"
title: "YouTube Transcription"
description: "Get the transcript of a YouTube video. The node currently never returns the text."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - youtube
  - video
  - transcript
  - subtitles
  - captions
related_nodes:
  - youtube-get-video
  - youtube-search
  - vimeo-get-transcript
  - dailymotion-get-transcript
---

<!-- SECTION: header -->
# YouTube Transcription

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Get the transcript (subtitles) of a YouTube video.

> ⚠️ **This node does not work at the moment.** It never returned a transcript in our tests, with or without an API key, even for videos that have subtitles.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **YouTube Transcription** node should return the text spoken in a video. It first looks for public subtitles. If it finds none and you gave a key, it uses the **YouTube Data API**.

With a key, the node can list the subtitle languages of a video. It does not return their text.

### Use Cases

- Check which subtitle languages a video has (needs a key)
- Summarize or translate a video, once the node is fixed

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

`apiKey` is optional. You only need it to list the subtitle languages:

1. Open the [Google Cloud Console](https://console.cloud.google.com) and create a project.
2. In **APIs & Services → Library**, find **YouTube Data API v3** and enable it.
3. In **APIs & Services → Credentials**, choose **Create credentials → API key**.
4. Edit the key and restrict it to **YouTube Data API v3**.

> ⚠️ Remove the key before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `videoUrl` | `string` | ✅ Yes | — | Link or ID of the video |
| `apiKey` | `string` | ❌ No | — | YouTube Data API key. Used only when no public subtitles are found |
| `language` | `string` | ❌ No | `en` | Language code, e.g. `en` |
| `outputFormat` | `select` | ❌ No | `text` | Format of the transcript: `srt`, `vtt`, `ttml`, `json`, `txt` or `text` |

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
| `success` | `object` | The answer, even when no transcript was found |
| `error` | `Error` | The link is not a YouTube video |

### Fields of `success`

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `false` when there is no transcript |
| `videoUrl` | `string` | The link or ID you gave |
| `videoId` | `string` | ID of the video |
| `message` | `string` | Why there is no transcript |
| `availableLanguages` | `array` | Subtitle languages of the video. `null` without a key |

The fields of a real transcript could not be checked.

> ⚠️ The node uses the `success` output even when it fails. Check that the `success` field is `true` before you use the result.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

Both examples use a TED talk that has English subtitles.

### Example 1: Without a Key

```json
{
  "videoUrl": "iG9CE55wbtY"
}
```

**Current result:**

```json
{
  "success": false,
  "videoUrl": "iG9CE55wbtY",
  "videoId": "iG9CE55wbtY",
  "message": "No subtitles/transcription available for this video. Tried public API.",
  "availableLanguages": null
}
```

### Example 2: With a Key

```json
{
  "videoUrl": "https://www.youtube.com/watch?v=iG9CE55wbtY",
  "apiKey": "YOUR_YOUTUBE_KEY",
  "outputFormat": "text"
}
```

**Current result**, with the list of languages shortened:

```json
{
  "success": false,
  "videoUrl": "https://www.youtube.com/watch?v=iG9CE55wbtY",
  "videoId": "iG9CE55wbtY",
  "message": "No subtitles/transcription available for this video. Tried public API and YouTube Data API.",
  "availableLanguages": ["en", "es", "fr", "ar"]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a YouTube video's transcript
```

This workflow shows the settings. The **Log** node shows a result with `"success": false`.

1. Start the workflow and fire the **Manual Trigger**.
2. To list the languages, add your key in `apiKey`, save, and run it again.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `No subtitles/transcription available for this video`

**Cause:** The node shows this message even when the video has subtitles. The likely reason is that YouTube only lets you [download subtitles](https://developers.google.com/youtube/v3/docs/captions/download) after a Google sign-in, and the node only accepts an API key.

**Solution:** No setting fixes this. On YouTube, you can open the transcript of a video by hand from its description.

#### `Invalid YouTube URL. Could not extract video ID.`

**Cause:** `videoUrl` is not a YouTube link or video ID.

**Solution:** Copy the link of the video from YouTube.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [YouTube Get Video](/docs/youtube-get-video) - Get the details of a video
- [YouTube Search](/docs/youtube-search) - Find videos
- [Vimeo Get Transcript](/docs/vimeo-get-transcript) - Get the transcript of a Vimeo video
- [Dailymotion Get Transcript](/docs/dailymotion-get-transcript) - Get the transcript of a Dailymotion video

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
