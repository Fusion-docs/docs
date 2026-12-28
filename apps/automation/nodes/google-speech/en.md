---
node_id: "google-speech"
title: "Google Speech-to-Text node"
description: "The Google Speech-to-Text node converts spoken audio into text through Google Cloud Speech-to-Text."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
language: "en"
---

# Google Speech-to-Text node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google Speech-to-Text node converts spoken audio into text through Google Cloud Speech-to-Text. It supports short synchronous transcription and asynchronous recognition of longer recordings, as well as retrieval of recognition operations.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-speech |
| Documentation status | Partially complete — live execution pending |

### Available operations

| Operation | Purpose |
|---|---|
| recognize | Transcribe short audio and return results after processing. |
| longRunningRecognize | Submit an asynchronous recognition request and obtain an operation reference. |
| getOperation | Retrieve the status or result of a long-running recognition operation. |
| listOperations | List recognition operations accessible to the authorized account. |

Operation names are confirmed from the supplied selector and suggest the Speech-to-Text v1 interface. The actual API version and operation-specific parameters other than recognize require confirmation.

### Billing prerequisite

Google requires billing to be enabled to use Cloud Speech-to-Text. The pricing page lists a monthly allowance of 60 minutes of eligible v1 standard recognition per account, with usage charges beyond the allowance. Charges vary by model, number of channels and API version. See [Speech-to-Text pricing](https://cloud.google.com/speech-to-text/pricing).

### Audio requirements

For v1 synchronous recognition, use a recording of no more than 60 seconds and 10 MB. REST requests with inline audio content require Base64-encoded bytes. Longer files should use the appropriate asynchronous workflow and Cloud Storage when required. See [Base64 audio encoding](https://docs.cloud.google.com/speech-to-text/docs/v1/base64-encoding).

### Use cases

- Transcribe short voice notes or commands.
- Convert authorized meeting recordings to text using asynchronous recognition.
- Prepare speech transcripts for downstream text processing.

## 2. Configuration

The supplied form displays the recognize operation. The table describes the visible fields and displayed defaults.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the transcription task. |
| clientId | Yes | OAuth 2.0 client identifier. |
| clientSecret | Yes | OAuth 2.0 client secret. |
| redirectUri | No | OAuth callback URI. Default: http://localhost. |
| refreshToken | No | OAuth credential to obtain a new access token. |
| accessToken | No | OAuth token for authorized requests. |
| operation | Selector | Select the speech action. Displayed: recognize. |
| audioData | No | Audio input for recognition. Confirm whether the node accepts raw Base64, a URI or another representation. |
| recognizeConfig | No | Group of recognition settings. |

### Recognition settings

| Nested parameter | Description |
|---|---|
| encoding | Audio encoding, e.g., LINEAR16 for 16-bit PCM. |
| sampleRateHertz | Native recording sample rate in Hz, e.g., 16000. |
| languageCode | Primary BCP-47 language code, e.g., en-US. |
| alternativeLanguageCodes | Optional list of additional language codes; support varies. |
| model | Recognition model, e.g., latest_short for short utterances. |
| useEnhanced | Request an enhanced model when supported. Default: off. |

See Google’s [RecognitionConfig reference](https://docs.cloud.google.com/speech-to-text/docs/reference/rest/v1/RecognitionConfig?hl=en) for valid values. The encoding and rate must match the actual recording. The node accepts expressions, but exact audio mapping and required runtime fields remain unverified.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

Objective: transcribe a short English test recording, “Hello, this is a Fusion Automation test.”

### Prerequisites

- An approved Google Cloud project with billing enabled and Speech-to-Text API enabled.
- Authorized OAuth credentials and access token with Speech-to-Text permissions.
- A non-sensitive mono WAV recording with 16-bit PCM audio at 16000 Hz, shorter than one minute and 10 MB.

Reference: [Set up Cloud Speech-to-Text](https://docs.cloud.google.com/speech-to-text/docs/setup).

### Prepare audio input

Save the test recording as test.wav. In PowerShell, run the following command to convert its bytes to Base64:

```text
[Convert]::ToBase64String([IO.File]::ReadAllBytes("./test.wav"))
```

Use the resulting Base64 string as the proposed audioData value. Verify that the node expects this representation before running; the command itself does not call the cloud API.

| Manual Trigger | Google Speech-to-Text |
|---|---|
| Start execution on demand. | recognize — transcribe the test recording. |

### Example configuration

| Field | Value |
|---|---|
| label | Speech-Recognize-Test |
| description | Transcribe an English sample. |
| clientId / clientSecret | Authorized OAuth credentials; secure storage. |
| redirectUri | Authorized OAuth redirect URI. |
| refreshToken / accessToken | Authorized token(s), as applicable. |
| operation | recognize |
| audioData | Base64 string of test.wav (proposed input). |
| recognizeConfig.encoding | LINEAR16 |
| recognizeConfig.sampleRateHertz | 16000 |
| recognizeConfig.languageCode | en-US |
| recognizeConfig.alternativeLanguageCodes | Leave empty. |
| recognizeConfig.model | latest_short |
| recognizeConfig.useEnhanced | Off |

## 4. Execution and validation

### Execution steps

1. Connect a Manual Trigger to the Google Speech-to-Text node and select recognize.
2. Configure approved OAuth credentials and audio settings, then provide the prepared audio data in the expected format.
3. Save and execute once. Inspect returned transcript and compare it with the actual test recording.

### Expected result

A successful v1 synchronous request returns recognition results with text alternatives and may include confidence scores. The expected transcript should be close to the spoken test sentence; punctuation and capitalization may differ. See [recognize method](https://docs.cloud.google.com/speech-to-text/docs/reference/rest/v1/speech/recognize). No Fusion Automation execution output has been captured.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid audio and credentials | Transcript returned; potentially confidence metadata. |
| Invalid / expired credentials | Authentication rejected or authorized refresh. |
| Invalid audio or mismatched encoding | Recognition may fail or return inaccurate results. |
| Unsupported language or model | Provider may reject the configuration. |
| Audio exceeds synchronous limits | Request rejected; use supported async path. |
| Billing disabled or quota exhausted | Provider may reject the request. |

### Validation checklist

| Test | Status |
|---|---|
| Short synchronous recognition | Not run |
| Long-running recognition and job retrieval | Not run |
| List operations | Not run |
| Audio format, authentication and quota errors | Not run |

### Completion status

Done partiel — documentation and proposed workflow prepared. Live validation requires billing enrollment and an authorized test project. Actual audioData format, API version and other operation-specific fields remain unverified. Process only recordings that you have permission to use.
