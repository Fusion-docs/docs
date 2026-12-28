---
node_id: "sound-cloud"
title: "SoundCloud"
description: "Search SoundCloud tracks and read tracks, users and playlists."
category: "Web Search & Information"
subcategory: "Music"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - soundcloud
  - music
  - tracks
  - playlists
  - audio
related_nodes:
  - youtube-search
  - split-out
  - if-else
---

<!-- SECTION: header -->
# SoundCloud

> **Category:** Web Search & Information | **Subcategory:** Music | **Type:** Action Node

Search for music on SoundCloud and read the details of a track, a user or a playlist.

> ⚠️ **SoundCloud API access is paid.** You need an [Artist Pro subscription](https://developers.soundcloud.com/docs/api/register-app) to create an API app. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

SoundCloud is a website for sharing music and audio. The **SoundCloud** node searches for tracks, and reads a track, a user or a playlist from its ID.

### Use Cases

- Search for tracks on a subject
- Get the details of a playlist
- Follow the profile of an artist

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Client ID

1. Subscribe to Artist Pro on [soundcloud.com](https://soundcloud.com).
2. Follow the [SoundCloud guide](https://developers.soundcloud.com/docs/api/register-app) to create an app.
3. Put the client ID of your app in `clientId`. If you have an access token, put it in `accessToken`.

> ⚠️ Keep the client ID and the access token private. Do not leave them in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | ✅ Yes | — | Client ID of your SoundCloud app |
| `accessToken` | `string` | ❌ No | — | SoundCloud OAuth access token |
| `operation` | `select` | ✅ Yes | `searchTracks` | What to do, see below |
| `searchParams` | `object` | See below | — | Search options: `q`, `limit` and `offset` |
| `trackId` | `string` | See below | — | ID of the track |
| `userId` | `string` | See below | — | ID of the user |
| `playlistId` | `string` | See below | — | ID of the playlist |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `searchTracks` | Searches for tracks | `searchParams` |
| `getTrack` | Reads a track | `trackId` |
| `getUser` | Reads a user | `userId` |
| `getPlaylist` | Reads a playlist | `playlistId` |

### Search Options

| Field | Type | Description |
|-------|------|-------------|
| `q` | `string` | Words to search for |
| `limit` | `number` | Maximum number of results |
| `offset` | `number` | Number of results to skip, to read the next page |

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

### Example: Search for Tracks

```json
{
  "operation": "searchTracks",
  "searchParams": {
    "q": "piano",
    "limit": 10,
    "offset": 0
  }
}
```

### Example: Read a Track

```json
{
  "operation": "getTrack",
  "trackId": "YOUR_TRACK_ID"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search tracks on SoundCloud
```

1. Open the **SoundCloud** node and put your client ID in `clientId`.
2. Change the words in `q`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### SoundCloud refuses the request

**Cause:** `clientId` is not valid, or SoundCloud asks for an access token.

**Solution:** Check the client ID in your SoundCloud app, and fill in `accessToken`.

#### The track, user or playlist is not found

**Cause:** The ID is wrong, or the item is private.

**Solution:** Use the ID, not the web address. `searchTracks` can help you find the ID of a track.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [YouTube Search](/docs/youtube-search) - Search videos on YouTube
- [Split Out](/docs/split-out) - Handle the results one by one
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
