---
node_id: "eleven-labs-music-compose-detailed"
title: "Eleven Labs: Compose Music (Detailed)"
description: "Generate a song or instrumental track from a text prompt with ElevenLabs Music, with lyrics and a detailed answer."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - elevenlabs
  - music
  - generative-ai
  - audio
related_nodes:
  - eleven-labs
  - eleven-labs-music-compose
  - eleven-labs-text-to-dialogue
---

<!-- SECTION: overview -->
# Eleven Labs: Compose Music (Detailed)

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Generate **music** from a **text prompt** with **ElevenLabs Music**: background tracks, jingles or full songs with vocals. This version also accepts **lyrics** and returns a **detailed answer** (the audio plus metadata such as the composition plan). Music generation needs a **paid** ElevenLabs plan.

### Use Cases

- **Videos and podcasts:** Background music of a given mood and length.
- **Ads:** Short jingles.
- **Content:** Songs with your own lyrics.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | ElevenLabs API key, sent as the `xi-api-key` header. Create it in ElevenLabs: **Developers → API Keys**. |

Usage is counted in credits from your ElevenLabs plan. Music generation needs a **paid** plan.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | `string` | Yes | Description of the music, e.g. `calm lo-fi piano for a podcast intro, 90 bpm`. |
| `duration` | `number` | No | Length in **seconds** (ElevenLabs accepts 3 to 600 s). Empty = the model chooses. |
| `tags` | `array` | No | Style tags, e.g. `["jazz", "upbeat"]`. |
| `title` | `string` | No | Title of the track. |
| `lyrics` | `string` | No | Words to sing. Empty = instrumental or the model writes them. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The audio and the song metadata (composition plan with sections and lyrics, song details). |
| `error` | `Error` | `Eleven Labs API error (Status: <code>): <message>`. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compose music
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Eleven Labs: Compose Music (Detailed) Node:** Generates the track.
3. **Log Node:** Displays the result.

### Example Configurations

#### 30-second background track

```json
{
  "apiKey": "{{ secrets.ELEVENLABS_API_KEY }}",
  "prompt": "calm lo-fi piano for a podcast intro, 90 bpm",
  "duration": 30
}
```

#### Song with lyrics

```json
{
  "apiKey": "{{ secrets.ELEVENLABS_API_KEY }}",
  "prompt": "upbeat pop song about automation",
  "duration": 60,
  "lyrics": "Every task in line, every flow on time..."
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Only clone or use voices you have the right to use, and respect ElevenLabs' terms for generated audio and music.
- Check the licence terms of ElevenLabs Music before commercial use.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Eleven Labs API error (Status: 401)`
- **Cause:** Wrong or revoked API key, or the key has no permission for this feature.
- **Solution:** Create a new key in **Developers → API Keys**.

#### `Eleven Labs API error (Status: 402)` / quota error
- **Cause:** Not enough credits, or the feature needs a paid plan.
- **Solution:** Check your plan and credits.

#### `Status: 404`
- **Cause:** See the note from the Fusion team: the node calls `/music/compose-detailed`, while the ElevenLabs API endpoint is `POST /v1/music/detailed`, with the length in milliseconds (`music_length_ms`).
- **Solution:** Until the node is updated, call the endpoint with an **HTTP Request** node (`xi-api-key` header, body `{ "prompt": "...", "music_length_ms": 30000 }`).

#### The request is refused for the prompt
- **Cause:** The prompt names a real artist or copyrighted song.
- **Solution:** Describe the style instead (genre, mood, instruments, tempo).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
