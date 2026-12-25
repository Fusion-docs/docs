---
node_id: "eleven-labs-text-to-dialogue-with-timestamps"
title: "Eleven Labs: Text to Dialogue (with Timestamps)"
description: "Turn a multi-speaker script into one dialogue audio file with ElevenLabs, with character-level timestamps."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - elevenlabs
  - text-to-speech
  - dialogue
  - audio
  - ai
related_nodes:
  - eleven-labs
  - eleven-labs-text-to-dialogue
  - eleven-labs-music-compose
---

<!-- SECTION: overview -->
# Eleven Labs: Text to Dialogue (with Timestamps)

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Turn a **script with several speakers** into **one natural dialogue audio** with **ElevenLabs** (Eleven v3 model). Each line has its own voice; the model handles turn-taking and emotion, including audio tags such as `[laughing]` or `[whispering]`. The answer also gives **timestamps** for each character, to sync subtitles or animations.

### Use Cases

- **Podcasts and explainers:** Generate a conversation between two hosts.
- **Games and e-learning:** Voice dialogues between characters.
- **Ads:** Short scripted exchanges.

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

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dialogues` | `array` | Yes | — | Lines in order: `{ "speaker": "<voice ID>", "text": "..." }`. Up to 10 different voices; keep the total text under about 2,000 characters. |
| `voiceId` | `string` | Yes | — | A voice ID (required by the node). |
| `modelId` | `string` | No | `eleven_multilingual_v2` | Model; dialogue is made with `eleven_v3`. |
| `languageCode` | `string` | No | — | ISO 639-1 code, e.g. `fr`. |
| `voiceSettings` | `object` | No | — | `stability`, `similarity_boost`, `style`, `use_speaker_boost`, `speed`. |
| `pronunciationDictionaryLocators` | `array` | No | — | Up to 3 dictionaries: `{ pronunciation_dictionary_id, version_id? }`. |
| `seed` | `number` | No | — | Seed for more repeatable results. |
| `enableLogging` | `boolean` | No | — | `false` = zero-retention mode (enterprise). |

Get voice IDs from the ElevenLabs voice library, or with the **Eleven Labs** node (`list-voices`).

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
| `success` | `object` | `audio_base64` (the audio), `alignment` (characters with start / end times), `normalized_alignment`, and `voice_segments` (which voice speaks when). |
| `error` | `Error` | `Eleven Labs API error (Status: <code>): <message>`. |

### Output Example (shortened)

```json
{
  "audio_base64": "SUQzBAAAAAAAI1RTU0UAAAAPAAAD...",
  "alignment": {
    "characters": [
      "K",
      "n",
      "o",
      "c",
      "k"
    ],
    "character_start_times_seconds": [
      0.0,
      0.08,
      0.13,
      0.19,
      0.24
    ],
    "character_end_times_seconds": [
      0.08,
      0.13,
      0.19,
      0.24,
      0.31
    ]
  },
  "voice_segments": [
    {
      "voice_id": "JBFqnCBsd6RMkjVDRZzb",
      "start_time_seconds": 0.0,
      "end_time_seconds": 1.2,
      "character_start_index": 0,
      "character_end_index": 22,
      "dialogue_input_index": 0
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
title: Generate a dialogue
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Eleven Labs: Text to Dialogue (with Timestamps) Node:** Generates the dialogue audio.
3. **Log Node:** Displays the result.

### Example Configurations

#### Two-voice dialogue

```json
{
  "apiKey": "{{ secrets.ELEVENLABS_API_KEY }}",
  "voiceId": "JBFqnCBsd6RMkjVDRZzb",
  "modelId": "eleven_v3",
  "dialogues": [
    {
      "speaker": "JBFqnCBsd6RMkjVDRZzb",
      "text": "[giggling] Knock knock"
    },
    {
      "speaker": "Aw4FAjKCGjjNkVhN1Xmq",
      "text": "[curious] Who is there?"
    }
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Only clone or use voices you have the right to use, and respect ElevenLabs' terms for generated audio and music.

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

#### `Status: 404` or `422`
- **Cause:** See the note from the Fusion team: the node calls `/text-to-dialogue/<voiceId>` with a `dialogues` list, while the ElevenLabs API expects `POST /v1/text-to-dialogue/with-timestamps` with an `inputs` list of `{ text, voice_id }`.
- **Solution:** Until the node is updated, call the endpoint with an **HTTP Request** node (`xi-api-key` header, body `{ "inputs": [...] }`).

#### A voice sounds wrong
- **Cause:** `speaker` is not a valid voice ID.
- **Solution:** Use IDs from `list-voices`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
