---
node_id: "youtube-search"
title: "YouTube Search"
description: "Search YouTube for videos, channels or playlists, with filters and sorting."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - youtube
  - search
  - video
  - channel
  - playlist
related_nodes:
  - youtube-api-thumbnails
  - split-out
  - if-else
---

<!-- SECTION: header -->
# YouTube Search

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Search YouTube for videos, channels or playlists. You need a free YouTube API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**YouTube Search** returns a list of videos, channels or playlists that match your words, with the title, description, channel, date and thumbnails of each one.

The node first tries **Invidious**, a free service that needs no key. If that fails, it uses the **YouTube Data API** with your key.

> ⚠️ `apiKey` is marked optional, but the default Invidious address did not answer when this page was written. Plan to use a key.

### Use Cases

- Find the newest videos about a topic
- Get the ID of a channel or playlist
- Build a list of videos to send in a message or save in a table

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

Google allows 100 searches per day for each project. Every run of the node counts as one.

> ⚠️ Remove the key before you export or share the workflow.

### Main Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | See above | — | YouTube Data API key |
| `query` | `string` | ❌ No | — | Words to search for |
| `type` | `select` | ❌ No | `video` | `video`, `channel` or `playlist` |
| `maxResults` | `number` | ❌ No | `10` | Maximum number of results |
| `order` | `select` | ❌ No | `relevance` | `relevance`, `date` (newest first), `rating`, `title`, `videoCount` or `viewCount` |

### Filters

All filters are optional.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `channelId` | `string` | — | Search only in this channel |
| `publishedAfter` | `string` | — | Only results after this date, e.g. `2026-01-01T00:00:00Z` |
| `publishedBefore` | `string` | — | Only results before this date, in the same format |
| `regionCode` | `string` | — | Country code, e.g. `MA` |
| `relevanceLanguage` | `string` | — | Language code, e.g. `fr` |
| `safeSearch` | `select` | `moderate` | Filter adult results: `none`, `moderate` or `strict` |
| `videoDuration` | `select` | `any` | `any`, `short`, `medium` or `long`. For videos |
| `videoDefinition` | `select` | `any` | `any`, `high` or `standard`. For videos |
| `videoCaption` | `select` | `any` | `any`, `closedCaption` (with captions) or `none` (without). For videos |
| `invidiousInstance` | `string` | `https://invidious.io` | Address of the Invidious server to try first |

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
| `success` | `object` | The search results. The list is empty when nothing matches |
| `error` | `Error` | The key is missing or not valid, or the search failed |

### Output Structure

These are the fields returned when the node uses your API key.

| Field | Description |
|-------|-------------|
| `items` | The results |
| `items[].id` | The ID of the result: `videoId`, `channelId` or `playlistId`, depending on `type` |
| `items[].snippet.title` | Title |
| `items[].snippet.description` | Start of the description |
| `items[].snippet.channelTitle`, `items[].snippet.channelId` | Name and ID of the channel |
| `items[].snippet.publishedAt` | Date and time it was published |
| `items[].snippet.thumbnails` | Image links in several sizes |
| `pageInfo.totalResults` | Number of matches on YouTube. Do not use it as an exact count |
| `regionCode` | Country used for the search |
| `method` | `api` when the results came from the YouTube Data API |

The output also contains `nextPageToken`, but the node has no field to use it. To get more results in one run, raise `maxResults`.

### Links to the Results

The node returns IDs, not links. Build the link from the ID:

| `type` | Link |
|--------|------|
| `video` | `https://www.youtube.com/watch?v=` + `videoId` |
| `channel` | `https://www.youtube.com/channel/` + `channelId` |
| `playlist` | `https://www.youtube.com/playlist?list=` + `playlistId` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search for Videos

```json
{
  "query": "how black holes form",
  "type": "video",
  "maxResults": 3,
  "order": "relevance"
}
```

**Output** (only one of the three results is shown, with one thumbnail):

```json
{
  "kind": "youtube#searchListResponse",
  "nextPageToken": "CAMQAA",
  "regionCode": "MA",
  "pageInfo": {
    "totalResults": 1000000,
    "resultsPerPage": 3
  },
  "items": [
    {
      "kind": "youtube#searchResult",
      "id": {
        "kind": "youtube#video",
        "videoId": "oRSmMDH11Ss"
      },
      "snippet": {
        "publishedAt": "2026-02-14T22:00:41Z",
        "channelId": "UCWvq4kcdNI1r1jZKFw9TiUA",
        "title": "Visualizing the birth of a Black Hole",
        "description": "What would we see when a star collapses? ...",
        "thumbnails": {
          "high": {
            "url": "https://i.ytimg.com/vi/oRSmMDH11Ss/hqdefault.jpg",
            "width": 480,
            "height": 360
          }
        },
        "channelTitle": "ScienceClic English",
        "liveBroadcastContent": "none",
        "publishTime": "2026-02-14T22:00:41Z"
      }
    }
  ],
  "method": "api"
}
```

### Example: Nothing Found

The node ends in `success` with an empty list:

```json
{
  "kind": "youtube#searchListResponse",
  "regionCode": "MA",
  "pageInfo": {
    "totalResults": 0,
    "resultsPerPage": 0
  },
  "items": [],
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
title: Search YouTube videos
```

1. Open the **YouTube Search** node, paste your key into `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** shows three videos for `how black holes form`.
4. To search for channels or playlists, stop the workflow, change `type`, save, and run it again.

### Common Patterns

- **Handle each result:** YouTube Search → Split Out (`items`) → next node
- **Handle "nothing found":** YouTube Search → If-Else (is `items` empty?) → next node

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Search failed. Invidious API unavailable and no YouTube API key provided.`

**Cause:** The Invidious server did not answer and `apiKey` is empty.

**Solution:** Add an API key. See [Get an API Key](#get-an-api-key).

#### `YouTube API error: API key not valid. Please pass a valid API key.`

**Cause:** The key is wrong or was deleted.

**Solution:** Copy the key again from **APIs & Services → Credentials** in Google Cloud, without spaces.

#### Searches worked, then stop until the next day

**Cause:** The project used its 100 searches for the day.

**Solution:** Wait for the reset at midnight Pacific Time, or run the workflow less often.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [YouTube Thumbnails](/docs/youtube-api-thumbnails) - Get every thumbnail size of a video
- [Split Out](/docs/split-out) - Handle the results one by one
- [If-Else](/docs/if-else) - Choose what to do when nothing is found

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
