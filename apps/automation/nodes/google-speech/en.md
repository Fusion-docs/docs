---
node_id: "google-speech"
title: "Google Speech-to-Text"
description: "Turn spoken audio into text with Google Cloud Speech-to-Text."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - speech-to-text
  - audio
  - transcription
  - ai
related_nodes:
  - google-translate-action
  - google-gemini-image
  - google-cloud-storage
---

<!-- SECTION: header -->
# Google Speech-to-Text

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Turn spoken audio into text with Google Cloud Speech-to-Text.

> ⚠️ **This node was not tested.** Speech-to-Text needs a Google Cloud project with billing enabled, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Speech-to-Text** node writes down what is said in a recording. Short recordings are answered at once; longer ones start an operation that you read later.

### Use Cases

- Transcribe a voice note
- Turn a meeting recording into text
- Prepare text for the next steps of a workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | OAuth 2.0 client ID |
| `clientSecret` | `string` | ✅ Yes | — | OAuth 2.0 client secret |
| `redirectUri` | `string` | ❌ No | `http://localhost` | Redirect address saved in your OAuth client |
| `refreshToken` | `string` | ⚠️ Depends | — | Token used to get new access tokens |
| `accessToken` | `string` | ⚠️ Depends | — | Token used to call the API |

Fill in `refreshToken` or `accessToken`. To get them, follow [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server) with an account that has the needed permissions.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `recognize` | `recognize`, `longRunningRecognize`, `getOperation` or `listOperations` |
| `audioData` | `string` | ⚠️ Depends | — | The audio to transcribe, probably as Base64 text (not verified) |
| `recognizeConfig` | `object` | ❌ No | — | Settings of the recognition |

### Recognition Settings

| Field | Description |
|---|---|
| `encoding` | Audio format, e.g. `LINEAR16` |
| `sampleRateHertz` | Sample rate of the recording, e.g. `16000` |
| `languageCode` | Main language, e.g. `en-US` |
| `alternativeLanguageCodes` | Other possible languages |
| `model` | Recognition model, e.g. `latest_short` |
| `useEnhanced` | Use an enhanced model. Off by default |

The settings must match the recording. See the [configuration reference](https://docs.cloud.google.com/speech-to-text/docs/reference/rest/v1/RecognitionConfig) and the [prices](https://cloud.google.com/speech-to-text/pricing).

### Prepare the Audio

`recognize` accepts recordings of up to 60 seconds and 10 MB. On Windows, this command turns `test.wav` into Base64 text ([why Base64](https://docs.cloud.google.com/speech-to-text/docs/v1/base64-encoding)):

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("./test.wav"))
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The transcript, or the operation of a long recording |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Short English Recording

```json
{
  "operation": "recognize",
  "audioData": "BASE64_AUDIO",
  "recognizeConfig": {
    "encoding": "LINEAR16",
    "sampleRateHertz": 16000,
    "languageCode": "en-US",
    "model": "latest_short",
    "useEnhanced": false
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Transcribe a short recording
```

1. Enable the Speech-to-Text API in your project.
2. Open the node and fill in `clientId`, `clientSecret` and `refreshToken` or `accessToken`.
3. Replace `BASE64_AUDIO` in `audioData` with your recording.
4. Save, start the workflow and fire the **Manual Trigger**.
5. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The request is refused for authentication

**Cause:** A token is missing, expired or revoked, or the account lacks a permission.

**Solution:** Create a new token and check the roles of the account.

#### The text is wrong or empty

**Cause:** The settings do not match the recording.

**Solution:** Check `encoding`, `sampleRateHertz` and `languageCode`.

#### The audio is too long

**Cause:** `recognize` is limited to 60 seconds.

**Solution:** Use `longRunningRecognize`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Translate](/docs/google-translate-action) - Translate the transcript
- [Google Gemini: Generate Images](/docs/google-gemini-image) - Create images with Google
- [Google Cloud Storage](/docs/google-cloud-storage) - Store long recordings

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
