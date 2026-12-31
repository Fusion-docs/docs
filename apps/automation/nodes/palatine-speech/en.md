---
node_id: "palatine-speech"
title: "Palatine Speech"
description: "Transcribe and summarize recordings, tell who speaks, read a text aloud and use the AI model of Palatine Speech."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - palatine-speech
  - speech-to-text
  - transcription
  - text-to-speech
  - ai
related_nodes:
  - eleven-labs
  - deepgram
  - google-speech
---

<!-- SECTION: overview -->
# Palatine Speech

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with speech in your workflows using **Palatine Speech**: transcribe recordings, tell who speaks, read the tone, write a summary, read a text aloud, or ask a question to their AI model. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Meetings:** Turn a recording into decisions, tasks and open questions, then send them to the team.
- **Calls:** Transcribe a customer call with the speakers, their roles and the tone.
- **Videos:** Create SRT or VTT subtitles from a video.
- **Voice messages:** Transcribe a message received in a chat, then answer it.
- **Announcements:** Read a short text aloud and send the audio file.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `audio` | `transcribe` (default), `diarize`, `analyzeSentiment`, `summarize` |
| `text` | `chat`, `summarize`, `filterProfanity` |
| `speech` | `create` |
| `task` | `get` |
| `account` | `getBalance`, `getLimits`, `getModels` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Palatine Speech API key, from the [dashboard](https://speech.palatine.ru/dashboard). |

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `audio`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `audioOperation`, `textOperation`. |

### Recording (audio)

| Parameter | Required | Description |
|-----------|----------|-------------|
| `fileSource` | No | `url` (default) or `base64`. |
| `fileUrl` | With `url` | Direct https link to the audio or video file. |
| `fileContent`, `fileName` | With `base64` | Content of the file, or a `data:` URL, and its name with the extension (`audio.mp3` when empty). |

> `transcribe` without speakers, and `diarize`, let Palatine Speech open the link itself: a public video page can also work if the account allows it. The other cases need a **direct link to a file**, 200 MB at most, that the node downloads first.

### Transcribe

| Parameter | Required | Description |
|-----------|----------|-------------|
| `language` | No | Two letters, e.g. `en`. Empty: found automatically. |
| `model` | No | `palatine_large_highspeed` (more accurate), `palatine_small` (faster), `palatine_large_ru_v1` (Russian) or `default`. |
| `speakers` | No | `no` (default), `auto`, `palatine_diarize` (up to 8 people) or `palatine_diarize_multi` (more people, if the account has it). |
| `speakerCount` | No | Number of people, when you know it. |
| `roles` | No | `auto`, or roles separated by commas, e.g. `Agent, Customer`. Needs `speakers`. |
| `emotions` | No | `yes` gives the emotion of each part. Russian only. Needs `speakers`. |
| `dictionary` | No | Names and terms to spell well, separated by commas: 40 at most, 300 characters in all. |
| `hideProfanity` | No | `no` (default), `soft` or `hard`. |
| `subtitles` | No | `srt` or `vtt`: also returned in `subtitles`. |

> `roles` and `emotions` are billed in addition, and may have to be enabled for the account.

### Diarize and Summarize

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `diarizationModel`, `speakerCount` | diarize | No | `palatine_diarize` (default) or `palatine_diarize_multi`, and the number of people. |
| `mergeSegments` | diarize | No | `yes` joins the parts of the same speaker that follow each other. |
| `summaryType` | summarize | No | `meeting` (default): goals, decisions, tasks, open questions. `prompt`: your own instructions. |
| `prompt` | summarize | With `prompt` | What to do, e.g. `List the risks`. |
| `thinking` | summarize, chat | No | `yes` thinks longer first. |

### Text and Speech

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `message`, `systemPrompt` | chat | `message` | Question, and role or tone of the model. |
| `chatModel` | chat | No | Empty: `palatine:m`. |
| `answerFormat`, `jsonSchema` | chat | `jsonSchema` with this format | `text` (default), `json` or `jsonSchema`. In JSON, the data is also given in `parsed`. |
| `temperature`, `maxTokens` | chat | No | 0 to 2, and maximum length of the answer. |
| `text` | text summarize, filterProfanity; speech create | Yes | Text to use. Speech: 500 characters at most. |
| `level`, `mask` | filterProfanity | No | `hard` (default) or `soft`; `partial` (default) or `full`. |
| `voice` | speech create | No | `palatine-male-1` (default), `palatine-male-2`, `palatine-male-3` or `palatine-female-1`. |

### Long Jobs

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `waitForResult` | audio, text summarize, task | No | `yes` (default). `no` gives the `taskId` at once. |
| `maxWait` | audio, text summarize, task | No | Seconds to wait. Empty: 600. |
| `taskId`, `taskType` | task get | `taskId` | Job to read, and the operation that started it. |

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
| `success` | `object` | `{ success, resource, operation, count?, data }`. A job gives `taskId`, `status`, `result` and, when available, `subtitles` and `billing`. |
| `error` | `Error` | Missing field, failed job, or the Palatine Speech error, e.g. `Palatine Speech error (402): ...`. |

#### audio → transcribe (shortened)

```json
{
  "success": true,
  "resource": "audio",
  "operation": "transcribe",
  "data": {
    "taskId": "TASK_ID",
    "status": "success",
    "result": {
      "text": "Hello, how can I help you?",
      "language": "en",
      "duration": 2.4,
      "segments": [
        {
          "id": 1,
          "start": 0.0,
          "end": 2.4,
          "text": "Hello, how can I help you?"
        }
      ]
    },
    "subtitles": "1\n00:00:00,000 --> 00:00:02,400\nHello, how can I help you?"
  }
}
```

#### text → chat with a JSON schema (shortened)

```json
{
  "success": true,
  "resource": "text",
  "operation": "chat",
  "data": {
    "text": "{\"city\":\"Paris\"}",
    "parsed": {
      "city": "Paris"
    },
    "model": "palatine:m",
    "finishReason": "stop"
  }
}
```

#### speech → create

```json
{
  "success": true,
  "resource": "speech",
  "operation": "create",
  "data": {
    "fileName": "speech.wav",
    "mimeType": "audio/wav",
    "size": 96044,
    "base64": "UklGR..."
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Transcribe a recording
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Palatine Speech Node:** Transcribes the recording and waits for the result.
3. **Log Node:** Displays the result.

### Example Configurations

#### Transcribe a recording with subtitles

```json
{
  "apiKey": "{{ secrets.PALATINE_API_KEY }}",
  "resource": "audio",
  "audioOperation": "transcribe",
  "fileUrl": "https://example.com/meeting.mp3",
  "language": "en",
  "subtitles": "srt"
}
```

#### Transcribe a call with the speakers

```json
{
  "apiKey": "{{ secrets.PALATINE_API_KEY }}",
  "resource": "audio",
  "audioOperation": "transcribe",
  "fileUrl": "https://example.com/call.mp3",
  "speakers": "auto",
  "roles": "Agent, Customer"
}
```

#### Summarize with your own instructions

```json
{
  "apiKey": "{{ secrets.PALATINE_API_KEY }}",
  "resource": "text",
  "textOperation": "summarize",
  "text": "{{ input.data.result.text }}",
  "summaryType": "prompt",
  "prompt": "List the decisions in three points"
}
```

#### Read a text aloud

```json
{
  "apiKey": "{{ secrets.PALATINE_API_KEY }}",
  "resource": "speech",
  "speechOperation": "create",
  "text": "Your order is ready.",
  "voice": "palatine-female-1"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The recordings are processed **in Russia**. Check the rules of your company before you send personal or confidential data.
- Tell the people that they are recorded, and ask for their agreement when the law requires it.
- Anyone with the link can download the recording: use links that expire.
- Most operations are billed. Check the balance with account → `getBalance`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Palatine Speech error (402)` or `Not enough balance`
- **Cause:** The account has no more credit.
- **Solution:** Top up the account, or ask Palatine Speech for test minutes.

#### `This link opens a web page`
- **Cause:** The link leads to a page, not to the file.
- **Solution:** Use a direct link to the file, or its content in base64.

#### `feature_disabled`
- **Cause:** The option (roles, emotions, links to video sites...) is not enabled for the account.
- **Solution:** Turn the option off, or ask Palatine Speech to enable it.

#### `No recognizable speech`
- **Cause:** The recording has no clear voice.
- **Solution:** Check the file and its volume, then set `language`.

#### `The job ... is still running`
- **Cause:** The recording is long.
- **Solution:** Raise `maxWait`, or read the result later with task → `get` and the ID given in the message.

#### `The model did not answer with valid JSON`
- **Cause:** The answer was cut or badly written.
- **Solution:** Raise `maxTokens`, or use `jsonSchema`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
