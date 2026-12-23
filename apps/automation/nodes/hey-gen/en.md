---
node_id: "hey-gen"
title: "HeyGen: Generate Avatar Video"
description: "Create a HeyGen avatar video from one or more scenes, each with an avatar or talking photo and a text or audio voice, and get its video ID."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - heygen
  - avatar
  - video-generation
  - text-to-speech
  - generative-ai
related_nodes:
  - http-request
  - delay
  - eleven-labs
---

<!-- SECTION: overview -->
# HeyGen: Generate Avatar Video

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create an **avatar video** with **HeyGen**: an AI avatar (or a talking photo) says a text with a HeyGen voice, or lip-syncs your own audio file. A video can have several **scenes**, played one after the other. The node starts the render and returns the **video ID**.

Rendering is **asynchronous** at HeyGen and takes from a few seconds to a few minutes; the finished video is fetched with the video ID (see **Getting the video**).

### Use Cases

- **Training and onboarding:** Turn a script into a presenter video.
- **Personalised messages:** Generate a video per customer with their name in the text.
- **Product updates:** Make a short spokesperson video from release notes written upstream.
- **Localisation:** Generate the same video with voices in other languages.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | HeyGen API key, sent in the `X-Api-Key` header. |

Get the key in HeyGen: **Settings → API** (or **Space Settings → API**). Each rendered video uses API credits of your HeyGen plan.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `videoInputs` | `array` | Yes | The scenes of the video, in order (1 to 50). |

Each scene has a **character** and a **voice**:

#### `character`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `enum` | Yes | `avatar` (a HeyGen or custom avatar) or `talking_photo` (an animated photo). |
| `avatarId` | `string` | When `type` = `avatar` | Avatar ID, e.g. `Daisy-inskirt-20220818`. |
| `talkingPhotoId` | `string` | When `type` = `talking_photo` | Talking photo ID. |

#### `voice`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `enum` | Yes | `text`: HeyGen speaks `inputText` with `voiceId`. `audio`: the avatar lip-syncs the file at `audioUrl`. |
| `inputText` | `string` | When `type` = `text` | The words to speak. |
| `voiceId` | `string` | When `type` = `text` | HeyGen voice ID, e.g. `2d5b0e6cf36f460aa7fc47e3eee4ba54`. |
| `audioUrl` | `string` | When `type` = `audio` | Public URL of an audio file (e.g. MP3, WAV) that HeyGen can download. |

### Finding avatar and voice IDs

Call the HeyGen API with your key (for example with an **HTTP Request** node, header `X-Api-Key`):

- **Avatars and talking photos:** `GET https://api.heygen.com/v2/avatars` → `data.avatars[].avatar_id` and `data.talking_photos[].talking_photo_id`.
- **Voices:** `GET https://api.heygen.com/v2/voices` → `data.voices[].voice_id`, with `language` and `gender`.

You can also copy an avatar ID from the avatar's page in the HeyGen app.

Request: `POST https://api.heygen.com/v2/video/generate` with `{ "video_inputs": [ { "character": ..., "voice": ... } ] }`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. a generated script) in `inputText` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The HeyGen response: `error` (`null`) and `data.video_id`. |
| `error` | `Error` | `HeyGen API error (Status: <code>): <message>` when HeyGen rejects the request. |

### Output Example

```json
{
  "error": null,
  "data": {
    "video_id": "af273759c9xa47369e05418c69drq174"
  }
}
```

### Getting the video

With `data.video_id`, read the video status from the HeyGen API (e.g. with an **HTTP Request** node, header `X-Api-Key`):

`GET https://api.heygen.com/v3/videos/{video_id}`

`status` goes `pending` → `processing` → `completed` (or `failed`). Call it again every 10–20 seconds (e.g. with a **Delay** node) until `completed`, then use `video_url`:

```json
{
  "data": {
    "id": "af273759c9xa47369e05418c69drq174",
    "title": "",
    "status": "completed",
    "created_at": 1798020000,
    "completed_at": 1798020087,
    "duration": 10.87,
    "video_url": "https://files2.heygen.ai/.../af273759c9xa47369e05418c69drq174.mp4?Expires=...",
    "thumbnail_url": "https://files2.heygen.ai/.../af273759c9xa47369e05418c69drq174.jpeg?Expires=...",
    "video_page_url": "https://app.heygen.com/videos/af273759c9xa47369e05418c69drq174"
  }
}
```

> `video_url` is a temporary link: download the file or call the status again to get a fresh link.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a HeyGen avatar video
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **HeyGen Node:** Starts the avatar video render.
3. **Log Node:** Displays the video ID.

### Example Configurations

#### One scene, avatar speaking a text

```json
{
  "apiKey": "{{ secrets.HEYGEN_API_KEY }}",
  "videoInputs": [
    {
      "character": {
        "type": "avatar",
        "avatarId": "Daisy-inskirt-20220818"
      },
      "voice": {
        "type": "text",
        "inputText": "Hello! Welcome to Fusion. Let me show you how to build your first workflow.",
        "voiceId": "2d5b0e6cf36f460aa7fc47e3eee4ba54"
      }
    }
  ]
}
```

#### Two scenes

```json
{
  "apiKey": "{{ secrets.HEYGEN_API_KEY }}",
  "videoInputs": [
    {
      "character": {
        "type": "avatar",
        "avatarId": "Daisy-inskirt-20220818"
      },
      "voice": {
        "type": "text",
        "inputText": "Hi {{ input.firstName }}, thanks for joining us.",
        "voiceId": "2d5b0e6cf36f460aa7fc47e3eee4ba54"
      }
    },
    {
      "character": {
        "type": "avatar",
        "avatarId": "Daisy-inskirt-20220818"
      },
      "voice": {
        "type": "text",
        "inputText": "Your account is ready. See you inside!",
        "voiceId": "2d5b0e6cf36f460aa7fc47e3eee4ba54"
      }
    }
  ]
}
```

#### Talking photo with your own audio

```json
{
  "apiKey": "{{ secrets.HEYGEN_API_KEY }}",
  "videoInputs": [
    {
      "character": {
        "type": "talking_photo",
        "talkingPhotoId": "{{ input.talkingPhotoId }}"
      },
      "voice": {
        "type": "audio",
        "audioUrl": "https://example.com/audio/intro.mp3"
      }
    }
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Each run renders a video and uses HeyGen credits: avoid loops and frequent triggers without a limit.
- `audioUrl` must be public for HeyGen to download it: do not put private audio behind a guessable link longer than needed.
- Only use custom avatars and voices of people who agreed to it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HeyGen API error (Status: 401): ...`
- **Cause:** The API key is missing or wrong.
- **Solution:** Copy the key again from HeyGen **Settings → API**.

#### `HeyGen API error (Status: 400): ...` (`invalid_parameter`)
- **Cause:** A scene is missing a field: `avatarId` for an avatar, `talkingPhotoId` for a talking photo, `inputText` and `voiceId` for a text voice, or `audioUrl` for an audio voice.
- **Solution:** Fill in the fields that match the chosen `type` (see **Parameters**).

#### `HeyGen API error (Status: 400/404): ...` about the avatar or voice
- **Cause:** The avatar, talking photo or voice ID does not exist or is not available on your account.
- **Solution:** List your IDs with `GET /v2/avatars` and `GET /v2/voices`.

#### The status is `failed`
- **Cause:** HeyGen could not render the video, e.g. the `audioUrl` could not be downloaded, or the plan has no credits left.
- **Solution:** Read the error details in the status response, check the audio link and your remaining credits.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: scenes with avatar or talking photo, text or audio voice, how to fetch the video |

<!-- /SECTION: changelog -->
