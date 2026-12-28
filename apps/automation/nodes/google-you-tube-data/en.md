---
node_id: "google-you-tube-data"
title: "Google YouTube Data API"
description: "Search and read YouTube videos, channels, playlists, comments and subscriptions, and manage playlists."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - youtube
  - videos
  - channels
  - playlists
  - comments
related_nodes:
  - google-calendar
  - google-sheets-values
---

<!-- SECTION: header -->
# Google YouTube Data API

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Search YouTube, and read videos, channels, playlists, comments and subscriptions with the YouTube Data API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs one operation of the YouTube Data API each time it is started.

### Use Cases

- Search the new videos on a subject.
- Follow the figures of a video or a channel.
- Create a playlist for each campaign.

### How It Works

1. The node signs in to Google with the token.
2. It runs the chosen operation.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | Yes | — | OAuth client id from Google Cloud Console |
| `clientSecret` | `string` | Yes | — | OAuth client secret of the same client |
| `redirectUri` | `string` | No | `http://localhost` | Redirect URI registered on the OAuth client |
| `refreshToken` | `string` | Yes\* | — | Refresh token; the node uses it to get a new access token |
| `accessToken` | `string` | No\* | — | Access token, to use instead of the refresh token |

> **A token is required, even though the form says otherwise.** The form shows `RefreshToken` and `AccessToken` as **(Optional)** because either one is enough, but the node does not work with both empty. The client id and the client secret identify the application; only the token gives access to a Google account. Fill `refreshToken`: an access token expires quickly.

### Getting the token

1. In Google Cloud Console, enable the API of this service and create an OAuth client.
2. In Fusion Automation, open **Google token helper** in the left menu. Register the redirect URI it shows on your OAuth client.
3. Enter the client id and the client secret, and select the scope **youtube.readonly** to read, or **youtube** to create, change or delete.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `listVideos` | What to do, see the table below |
| `videoId`, `channelId`, `playlistId`, `commentId`, `subscriptionId` | `string` | No | — | Id of the element to work on |
| `searchQuery` | `string` | No | — | Text to search |
| `playlistData` | `object` | No | — | `title`, `description`, `privacyStatus` (`private`, `public`, `unlisted`) |
| `subscriptionData` | `object` | No | — | `channelId` of the channel to follow |

| Subject | Operations |
|---------|------------|
| Videos | `listVideos`, `getVideo`, `updateVideo`, `deleteVideo`, `rateVideo`, `getVideoRating` |
| Channels | `listChannels`, `getChannel`, `updateChannel` |
| Playlists | `listPlaylists`, `getPlaylist`, `createPlaylist`, `updatePlaylist`, `deletePlaylist` |
| Playlist items | `listPlaylistItems`, `getPlaylistItem`, `createPlaylistItem`, `updatePlaylistItem`, `deletePlaylistItem` |
| Comments | `listComments`, `createComment`, `updateComment`, `deleteComment` |
| Subscriptions | `listSubscriptions`, `getSubscription`, `createSubscription`, `deleteSubscription` |
| Search | `search` |

### Filters

| Field | Content |
|-------|---------|
| `videoFilters` | `part`, `chart`, `maxResults`, `pageToken`, `regionCode`, `videoCategoryId` |
| `channelFilters` | `part`, `mine`, `maxResults`, `pageToken` |
| `searchFilters` | `part`, `type`, `maxResults`, `pageToken`, `order`, `publishedAfter`, `publishedBefore`, `regionCode`, `relevanceLanguage` |
| `commentFilters` | `part`, `videoId`, `maxResults`, `pageToken`, `order`, `textFormat` |

`part` chooses what YouTube returns, for example `snippet` for the title and the description, or `statistics` for the views.

### Operations without a field for their data

The form has no field for the new details of a video or a channel, for the text of a comment, for the rating of a video, or for the video to add to a playlist. Check the operations that need them, such as `updateVideo`, `createComment`, `rateVideo` and `createPlaylistItem`, before you rely on them.

### Quota

Google gives each project a daily quota, and a search costs much more than a simple read. Prefer `getVideo` or `listPlaylistItems` when you know the id.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google for the chosen operation |
| `error` | `Error` | Google refused the call, or a field is missing |

### Output Structure

Shortened example for `listVideos` with the part `snippet`:

```json
{
  "kind": "youtube#videoListResponse",
  "etag": "abc123",
  "items": [
    {
      "kind": "youtube#video",
      "etag": "def456",
      "id": "your-video-id",
      "snippet": {
        "publishedAt": "2026-12-25T18:00:10Z",
        "channelId": "your-channel-id",
        "title": "Title of the video",
        "description": "Description of the video"
      }
    }
  ]
}
```

- `items` holds the results. Each part asked for in the filters, such as `snippet` or `statistics`, adds its own block to each result.
- When there are more results, `nextPageToken` gives the next page.
- The answer can be long: the **Log** node may show it as **Truncated**. This is only the display; the run is successful.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read the popular videos of a country

```json
{
  "operation": "listVideos",
  "videoFilters": {
    "part": [
      "snippet",
      "statistics"
    ],
    "chart": "mostPopular",
    "regionCode": "MA",
    "maxResults": 5
  }
}
```

### Search videos

```json
{
  "operation": "search",
  "searchQuery": "{{input.subject}}",
  "searchFilters": {
    "part": [
      "snippet"
    ],
    "type": [
      "video"
    ],
    "order": "date",
    "maxResults": 10
  }
}
```

### Create a private playlist

```json
{
  "operation": "createPlaylist",
  "playlistData": {
    "title": "Training videos",
    "description": "Videos for new employees",
    "privacyStatus": "private"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read the popular YouTube videos of a country
```

The workflow is **Manual Trigger -> Google YouTube Data API -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `No access, refresh token, API key or refresh handler callback is set`

`refreshToken` and `accessToken` are both empty. Fill `refreshToken` and run the workflow again.

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **YouTube Data API v3** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### `quotaExceeded`

The daily quota of the project is used up. It is renewed the next day. Reduce the searches and the frequency of the workflow.

#### The comments are refused

The comments of the video are closed, or the token was made with **youtube.readonly** while the operation writes.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-calendar](/docs/google-calendar)
- [google-sheets-values](/docs/google-sheets-values)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
