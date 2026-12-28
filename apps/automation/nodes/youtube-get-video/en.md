---
node_id: "youtube-get-video"
title: "YouTube Get Video"
description: "Get a YouTube video's title, description, statistics and duration."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - youtube
  - video
  - statistics
related_nodes:
  - youtube-search
  - youtube-api-thumbnails
  - if-else
---

<!-- SECTION: header -->
# YouTube Get Video

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Get the details of one YouTube video. You need a free YouTube API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**YouTube Get Video** takes a video link or ID and returns the title, description, channel, tags, view and like counts, duration and thumbnails.

The node first tries **Invidious**, a free service that needs no key. If that fails, it uses the **YouTube Data API** with your key.

> ⚠️ `apiKey` is marked optional, but the default Invidious address did not answer when this page was written. Plan to use a key.

### Use Cases

- Follow the views and likes of a video over time
- Get the length of a video before you process it
- Add the full description and tags to search results

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

1. Open the [Google Cloud Console](https://console.cloud.google.com) and create a project.
2. In **APIs & Services → Library**, find **YouTube Data API v3** and enable it.
3. In **APIs & Services → Credentials**, choose **Create credentials → API key**.
4. Edit the key and restrict it to **YouTube Data API v3**.
5. Paste it into `apiKey`.

Google gives each project 10,000 free units per day. One run of this node uses 1 unit.

> ⚠️ Remove the key before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `videoUrl` | `string` | ✅ Yes | — | Link or ID of the video |
| `parts` | `string` | ❌ No | `snippet,statistics,contentDetails` | Groups of details to return, separated by commas |
| `invidiousInstance` | `string` | ❌ No | `https://invidious.io` | Address of the Invidious server to try first |
| `apiKey` | `string` | See above | — | YouTube Data API key |

### Parts

| Value | Returns |
|-------|---------|
| `snippet` | Title, description, channel, tags, date and thumbnails |
| `statistics` | View, like and comment counts |
| `contentDetails` | Duration, definition and whether the video has captions |

The default returns all three.

### Accepted Links

| Link | Accepted |
|------|----------|
| `https://www.youtube.com/watch?v=VIDEO_ID` | ✅ Yes |
| `https://youtu.be/VIDEO_ID` | ✅ Yes, also with `?si=...` after the ID |
| `https://www.youtube.com/shorts/VIDEO_ID` | ✅ Yes |
| `VIDEO_ID` | ✅ Yes |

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
| `success` | `object` | The video details. `video` is `null` when the video does not exist |
| `error` | `Error` | The key is missing, or the request failed |

### Output Structure

These are the fields returned when the node uses your API key.

| Field | Part | Description |
|-------|------|-------------|
| `video.id` | Always | Video ID |
| `video.snippet.title` | `snippet` | Title |
| `video.snippet.description` | `snippet` | Full description |
| `video.snippet.publishedAt` | `snippet` | Date and time it was published |
| `video.snippet.channelTitle`, `video.snippet.channelId` | `snippet` | Name and ID of the channel |
| `video.snippet.tags` | `snippet` | List of tags |
| `video.snippet.thumbnails` | `snippet` | Image links in several sizes |
| `video.statistics.viewCount` | `statistics` | Views |
| `video.statistics.likeCount` | `statistics` | Likes |
| `video.statistics.commentCount` | `statistics` | Comments |
| `video.contentDetails.duration` | `contentDetails` | Length, e.g. `PT20M4S` for 20 minutes 4 seconds |
| `video.contentDetails.definition` | `contentDetails` | `hd` or `sd` |
| `video.contentDetails.caption` | `contentDetails` | `"true"` when the video has captions |
| `total_results` | Always | `1` when the video was found, `0` when not |
| `method` | Always | `api` when the details came from the YouTube Data API |

> 💡 The counts are text, not numbers. Convert them before you calculate or compare.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get All the Details

```json
{
  "videoUrl": "https://www.youtube.com/watch?v=iG9CE55wbtY",
  "parts": "snippet,statistics,contentDetails"
}
```

**Output** (shortened):

```json
{
  "success": true,
  "video": {
    "kind": "youtube#video",
    "id": "iG9CE55wbtY",
    "snippet": {
      "publishedAt": "2007-01-07T05:00:34Z",
      "channelId": "UCAuUUnT6oDeKwE6v1NGQxug",
      "title": "Do schools kill creativity? | Sir Ken Robinson | TED",
      "channelTitle": "TED",
      "tags": ["Ken", "Robinson", "TED"]
    },
    "contentDetails": {
      "duration": "PT20M4S",
      "definition": "sd",
      "caption": "true"
    },
    "statistics": {
      "viewCount": "25192842",
      "likeCount": "309221",
      "favoriteCount": "0",
      "commentCount": "13067"
    }
  },
  "total_results": 1,
  "method": "api"
}
```

### Example: Get Only the Statistics

Set `parts` to `statistics`:

```json
{
  "success": true,
  "video": {
    "kind": "youtube#video",
    "id": "iG9CE55wbtY",
    "statistics": {
      "viewCount": "25192842",
      "likeCount": "309221",
      "favoriteCount": "0",
      "commentCount": "13067"
    }
  },
  "total_results": 1,
  "method": "api"
}
```

### Example: The Video Does Not Exist

The node ends in `success`, with `video` set to `null`:

```json
{
  "success": true,
  "video": null,
  "total_results": 0,
  "method": "api"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a YouTube video's details
```

1. Open the **YouTube Get Video** node, paste your key into `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** shows the details of a TED talk.
4. To use another video, stop the workflow, change `videoUrl`, save, and run it again.

### Common Patterns

- **Check that the video exists:** YouTube Get Video → If-Else (is `total_results` more than 0?) → next node
- **Get details for search results:** YouTube Search → Split Out (`items`) → YouTube Get Video (`id.videoId`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to get video details. Tried Invidious API.`

**Cause:** The Invidious server did not answer and `apiKey` is empty. The message does not say that the key is missing.

**Solution:** Add an API key. See [Get an API Key](#get-an-api-key).

#### `video` is `null`

**Cause:** No public video has this ID.

**Solution:** Open the link in a browser to check it. In the workflow, test `total_results` before you use the details.

#### A group of details is missing

**Cause:** Its name is not in `parts`.

**Solution:** Add it, e.g. `snippet,statistics,contentDetails`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [YouTube Search](/docs/youtube-search) - Find videos and their IDs
- [YouTube Thumbnails](/docs/youtube-api-thumbnails) - Get every thumbnail size of a video
- [If-Else](/docs/if-else) - Check that the video exists

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
