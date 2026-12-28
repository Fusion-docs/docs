---
node_id: "youtube-get-channel"
title: "YouTube Get Channel"
description: "Get a YouTube channel's name, description, subscriber count and number of videos."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - youtube
  - channel
  - statistics
related_nodes:
  - youtube-search
  - youtube-get-video
  - if-else
---

<!-- SECTION: header -->
# YouTube Get Channel

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Get the details of one YouTube channel. You need a free YouTube API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**YouTube Get Channel** takes a channel ID and returns the name, description, country, picture, and subscriber, view and video counts.

The node first tries **Invidious**, a free service that needs no key. If that fails, it uses the **YouTube Data API** with your key.

> ⚠️ `apiKey` is marked optional, but the default Invidious address did not answer when this page was written. Plan to use a key.

### Use Cases

- Follow a channel's subscribers over time
- Show a channel's name and picture in a message or web page
- Compare several channels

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
| `channelId` | `string` | ✅ Yes | — | Channel ID. It starts with `UC` |
| `invidiousInstance` | `string` | ❌ No | `https://invidious.io` | Address of the Invidious server to try first |
| `apiKey` | `string` | See above | — | YouTube Data API key |

### Find the Channel ID

An `@name` such as `@googledevelopers` does not work. To find the ID:

- **On YouTube:** open the channel, open its description, then choose **Share channel → Copy channel ID**.
- **In a workflow:** use [YouTube Search](/docs/youtube-search) with `type` set to `channel`. The ID is in `items[].id.channelId`.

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
| `success` | `object` | The channel details. `channel` is `null` when no channel has this ID |
| `error` | `Error` | The key is missing, or the request failed |

### Output Structure

These are the fields returned when the node uses your API key.

| Field | Description |
|-------|-------------|
| `channel.id` | Channel ID |
| `channel.snippet.title` | Name |
| `channel.snippet.description` | Description |
| `channel.snippet.customUrl` | The channel's `@name` |
| `channel.snippet.publishedAt` | Date and time it was created |
| `channel.snippet.country` | Country code |
| `channel.snippet.thumbnails` | Links to the channel picture in three sizes |
| `channel.statistics.subscriberCount` | Subscribers, rounded by YouTube |
| `channel.statistics.hiddenSubscriberCount` | `true` when the channel hides its subscribers |
| `channel.statistics.viewCount` | Views of all videos |
| `channel.statistics.videoCount` | Number of videos |
| `channel.contentDetails.relatedPlaylists.uploads` | ID of the playlist with all the channel's videos |
| `method` | `api` when the details came from the YouTube Data API |

> 💡 The counts are text, not numbers. Convert them before you calculate or compare.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get a Channel

```json
{
  "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw"
}
```

**Output** (shortened):

```json
{
  "success": true,
  "channel": {
    "kind": "youtube#channel",
    "id": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
    "snippet": {
      "title": "Google for Developers",
      "customUrl": "@googledevelopers",
      "publishedAt": "2007-08-23T00:34:43Z",
      "country": "US"
    },
    "contentDetails": {
      "relatedPlaylists": {
        "likes": "",
        "uploads": "UU_x5XG1OV2P6uZZ5FSM9Ttw"
      }
    },
    "statistics": {
      "viewCount": "422744472",
      "subscriberCount": "2690000",
      "hiddenSubscriberCount": false,
      "videoCount": "6145"
    }
  },
  "method": "api"
}
```

### Example: The Channel Is Not Found

The node ends in `success`, with `channel` set to `null`. You get the same result when you enter an `@name`:

```json
{
  "success": true,
  "channel": null,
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
title: Get a YouTube channel's details
```

1. Open the **YouTube Get Channel** node, paste your key into `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** shows the details of the channel "Google for Developers".
4. To use another channel, stop the workflow, change `channelId`, save, and run it again.

### Common Patterns

- **Check that the channel exists:** YouTube Get Channel → If-Else (is `channel` empty?) → next node
- **Get the channel of a video:** YouTube Get Video → YouTube Get Channel (`video.snippet.channelId`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to get channel details. Tried Invidious API.`

**Cause:** The Invidious server did not answer and `apiKey` is empty. The message does not say that the key is missing.

**Solution:** Add an API key. See [Get an API Key](#get-an-api-key).

#### `channel` is `null`

**Cause:** No channel has this ID, or you entered an `@name`.

**Solution:** Enter the ID that starts with `UC`. See [Find the Channel ID](#find-the-channel-id).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [YouTube Search](/docs/youtube-search) - Find channels and their IDs
- [YouTube Get Video](/docs/youtube-get-video) - Get the details of one video
- [If-Else](/docs/if-else) - Check that the channel exists

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
