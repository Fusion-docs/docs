---
node_id: "play-ht"
title: "Play.ht: Text to Speech"
description: "Convert text to speech using Play.ht API."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - playht
  - text-to-speech
  - tts
  - audio
  - voice
related_nodes:
  - eleven-labs-text-to-speech
  - eleven-labs-speech-to-text
---

<!-- SECTION: header -->
# Play.ht: Text to Speech

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Turn a text into spoken audio with the PlayHT API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

> **Service closed.** PlayHT was acquired by Meta in July 2025 and shut down on December 31, 2025. New API keys cannot be created, so this node can no longer reach the service. For new workflows, use [ElevenLabs Text to Speech](/docs/eleven-labs-text-to-speech). This page describes the node for existing workflows.

The node turns a text into speech with the PlayHT API, in the voice and the audio format you choose.

### Use Cases

- Read out a summary or a notification.
- Produce the voice track of a short video from a script.
- Give an audio version of an article.

### How It Works

1. The node sends the text, the voice and the audio options with the key and the user id.
2. PlayHT synthesises the speech.
3. The audio leaves on `success`; any refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | API key of your PlayHT account |
| `userId` | `string` | Yes | — | User id of the same account |
| `text` | `string` | Yes | — | The text to read out |
| `voice` | `string` | Yes | — | Id of the voice, or the URL of the voice manifest |
| `outputFormat` | `select` | No | `mp3` | `mp3`, `wav` or `ogg` |
| `speed` | `number` | No | — | `1` is the normal speed; below is slower, above is faster |
| `sampleRate` | `number` | No | — | Sample rate in Hz, for example `24000` |

### Credentials

PlayHT asks for two values, not one: the **secret key** and the **user id**. Both are on the API access page of the account, and both are required.

### Voice

A voice is named by an id or by the URL of its manifest, as the voice list of PlayHT gives it. A voice that belongs to a plan above the one of the account is refused even though the id is correct.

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
| `success` | `object` | The generated audio |
| `error` | `Error` | The credentials were refused, or the voice is not available |

### Output Structure

The node returns the audio produced for the text, in the chosen format, as PlayHT delivers it. Send it to a node that stores files, or to the next step of the workflow.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read a sentence

```json
{
  "apiKey": "your-secret-key",
  "userId": "your-user-id",
  "text": "The order has been shipped.",
  "voice": "s3://voice-cloning-zero-shot/.../manifest.json"
}
```

### Text coming from the previous node

```json
{
  "apiKey": "your-secret-key",
  "userId": "your-user-id",
  "text": "{{input.summary}}",
  "voice": "your-voice-id",
  "outputFormat": "wav"
}
```

### Slow down the delivery

```json
{
  "apiKey": "your-secret-key",
  "userId": "your-user-id",
  "text": "{{input.text}}",
  "voice": "your-voice-id",
  "speed": 0.9,
  "sampleRate": 24000
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a text out loud and log the audio
```

The workflow is **Manual Trigger -> play-ht -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The service does not answer

PlayHT is closed. No key or voice setting fixes this; move the workflow to another text to speech node.

#### `401 Unauthorized`

One of the two values is missing or wrong. PlayHT needs both the secret key and the user id; a correct key alone is refused.

#### The voice is refused

The id is wrong, or the voice belongs to a plan the account does not have. Take an id from the voice list of the account.

#### The audio is cut or empty

The text is too long for one call. Split it into several runs and join the pieces afterwards.

#### `429 Too Many Requests`

The plan limits how many requests run at the same time. Put a **Delay** node between two calls.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [eleven-labs-text-to-speech](/docs/eleven-labs-text-to-speech)
- [eleven-labs-speech-to-text](/docs/eleven-labs-speech-to-text)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
