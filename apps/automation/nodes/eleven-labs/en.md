---
node_id: "eleven-labs"
title: "Eleven Labs"
description: "All-in-one ElevenLabs node: list voices, text to speech (with or without timestamps), speech to text, speech to speech, dialogues and music."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - elevenlabs
  - text-to-speech
  - speech-to-text
  - voice
  - audio
  - ai
related_nodes:
  - eleven-labs-text-to-dialogue
  - eleven-labs-music-compose
  - eleven-labs-music-compose-detailed
---

<!-- SECTION: overview -->
# Eleven Labs

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

One node for the main **ElevenLabs** features: **list voices**, **text to speech** (with or without character timestamps), **speech to text** (transcription), **speech to speech** (change the voice of a recording), **text to dialogue** and **music**. Choose the feature with `operation`.

### Use Cases

- **Voice-overs:** Turn scripts, articles or notifications into natural speech.
- **Transcription:** Turn meeting recordings or voice messages into text.
- **Subtitles:** Get speech with timestamps to sync captions.
- **Voice changing:** Re-voice a recording with another voice.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | ElevenLabs API key, sent as the `xi-api-key` header. Create it in ElevenLabs: **Developers → API Keys**. |

Usage is counted in credits from your ElevenLabs plan. Music generation needs a **paid** plan.

### Parameters by operation

| Operation | Main parameters |
|-----------|-----------------|
| `list-voices` | — |
| `text-to-speech` (default) | `voiceId`, `text`, `modelId`, `outputFormat`, voice options |
| `text-to-speech-with-timestamps` | `voiceId`, `text`, `modelId`, voice options |
| `speech-to-text` | `audioUrl` or `audioFile`, `speechToTextModelId` |
| `speech-to-speech` | `voiceId`, `audio` or `audioUrl`, `enableExtraNoiseReduction` |
| `text-to-dialogue` / `text-to-dialogue-with-timestamps` | `voiceId`, `dialogues` (see **Eleven Labs: Text to Dialogue**) |
| `music-compose` / `music-compose-detailed` | `prompt`, `duration`, `tags`, `title`, `lyrics` (see **Eleven Labs: Compose Music**) |

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `voiceId` | `string` | — | Voice ID, e.g. `JBFqnCBsd6RMkjVDRZzb` (from `list-voices`). |
| `text` | `string` | — | Text to speak. |
| `modelId` | `string` | `eleven_multilingual_v2` | TTS model, e.g. `eleven_multilingual_v2`, `eleven_flash_v2_5`, `eleven_v3`. |
| `languageCode` | `string` | — | ISO 639-1 code, e.g. `fr`. |
| `outputFormat` | `enum` | `mp3_44100_128` | e.g. `mp3_44100_128`, `pcm_16000`, `ulaw_8000` (telephony), `opus_48000_64`. |
| `voiceSettings` | `object` | voice defaults | `stability`, `similarity_boost`, `style` (0–1), `use_speaker_boost`, `speed` (e.g. `1`). |
| `pronunciationDictionaryLocators` | `array` | — | Up to 3 dictionaries. |
| `seed` | `number` | — | Seed for more repeatable audio. |
| `previousText` / `nextText` | `string` | — | Text around this part, for a natural flow when splitting long texts. |
| `previousRequestIds` / `nextRequestIds` | `array` | — | Request IDs of neighbouring parts. |
| `applyTextNormalization` | `enum` | — | `auto`, `on`, `off`: spell out numbers and abbreviations. |
| `optimizeStreamingLatency` | `number` | — | 0 (off) to 4: faster but lower quality. |
| `enableLogging` | `boolean` | — | `false` = zero-retention mode (enterprise). |
| `audioUrl` | `string` | — | Public link of an audio file (speech-to-text, speech-to-speech). |
| `audioFile` / `audio` | `string` | — | Audio as base64 (speech-to-text / speech-to-speech). |
| `speechToTextModelId` | `string` | `scribe_v2` | Transcription model. |
| `enableExtraNoiseReduction` | `boolean` | — | Clean background noise before speech-to-speech. |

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
| `success` | `object` | Depends on the operation (see below). |
| `error` | `Error` | `Eleven Labs API error (Status: <code>): <message>`, or a missing parameter (e.g. `voiceId is required for text-to-speech operation`). |

#### text-to-speech, speech-to-speech, text-to-dialogue, music-compose

```json
{
  "audio": "SUQzBAAAAAAAI1RTU0UAAAAPAAADTGF2ZjYxLjEuMTAwAAAAAAAAAAAAAAD/...",
  "contentType": "audio/mpeg"
}
```

`audio` is the audio file in **base64** (MP3 by default). Save it with a file or storage node, e.g. **S3 Compatible - File** (`upload` with `body`).

#### text-to-speech-with-timestamps (shortened)

```json
{
  "audio_base64": "SUQzBAAAAAAAI1RTU0UAAAAPAAAD...",
  "alignment": {
    "characters": [
      "H",
      "e",
      "l",
      "l",
      "o"
    ],
    "character_start_times_seconds": [
      0.0,
      0.09,
      0.14,
      0.19,
      0.25
    ],
    "character_end_times_seconds": [
      0.09,
      0.14,
      0.19,
      0.25,
      0.38
    ]
  },
  "normalized_alignment": {
    "characters": [
      "H",
      "e",
      "l",
      "l",
      "o"
    ],
    "character_start_times_seconds": [
      0.0,
      0.09,
      0.14,
      0.19,
      0.25
    ],
    "character_end_times_seconds": [
      0.09,
      0.14,
      0.19,
      0.25,
      0.38
    ]
  }
}
```

#### speech-to-text (shortened)

```json
{
  "language_code": "fra",
  "language_probability": 0.98,
  "text": "Bonjour, je vous appelle au sujet de ma commande.",
  "words": [
    {
      "text": "Bonjour,",
      "start": 0.12,
      "end": 0.61,
      "type": "word"
    }
  ]
}
```

#### list-voices (shortened)

```json
{
  "voices": [
    {
      "voice_id": "JBFqnCBsd6RMkjVDRZzb",
      "name": "George",
      "category": "premade",
      "labels": {
        "accent": "british",
        "gender": "male"
      },
      "preview_url": "https://storage.googleapis.com/eleven-public-prod/.../preview.mp3"
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Text to speech
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Eleven Labs Node:** Turns the text into speech.
3. **Log Node:** Displays the result.

### Example Configurations

#### Text to speech

```json
{
  "apiKey": "{{ secrets.ELEVENLABS_API_KEY }}",
  "operation": "text-to-speech",
  "voiceId": "JBFqnCBsd6RMkjVDRZzb",
  "text": "Hello and welcome to Fusion.",
  "modelId": "eleven_multilingual_v2",
  "outputFormat": "mp3_44100_128"
}
```

#### Transcribe a recording

```json
{
  "apiKey": "{{ secrets.ELEVENLABS_API_KEY }}",
  "operation": "speech-to-text",
  "audioUrl": "https://example.com/meeting.mp3"
}
```

#### List voices

```json
{
  "apiKey": "{{ secrets.ELEVENLABS_API_KEY }}",
  "operation": "list-voices"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Only clone or use voices you have the right to use, and respect ElevenLabs' terms for generated audio and music.
- Recordings sent to speech-to-text may contain personal data: use them according to your privacy rules.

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

#### `voiceId is required ...` / `text is required ...`
- **Cause:** A required parameter of the chosen operation is empty.
- **Solution:** Set it (see the table by operation).

#### `Status: 404` / `422` with `text-to-dialogue` or `music-compose`
- **Cause:** These operations use the same requests as the separate nodes, which do not match the current ElevenLabs endpoints (see **Eleven Labs: Text to Dialogue** and **Eleven Labs: Compose Music**).
- **Solution:** Use an **HTTP Request** node for these features until the node is updated.

#### speech-to-text fails with a link
- **Cause:** The URL is not public or not a direct audio file.
- **Solution:** Use a direct public link, or send the audio as base64 in `audioFile`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
