---
node_id: "stemsplit"
title: "StemSplit"
description: "Split songs into vocals, instrumental, drums, bass, piano and guitar, from a file, a YouTube video or a SoundCloud track, and remove noise from recordings, with StemSplit."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - stemsplit
  - audio
  - music
  - vocals
  - stems
  - karaoke
  - noise
related_nodes:
  - manual-trigger
  - log
  - http
  - eleven-labs-speech-to-text
---

<!-- SECTION: header -->
# StemSplit

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Split any song into separate tracks with [StemSplit](https://stemsplit.io): vocals and instrumental, or 4 stems (vocals, drums, bass, other), or 6 stems (with piano and guitar). The audio can come from a link, from a file in base64, from a YouTube video or from a SoundCloud track. The node can also remove background noise from a voice recording. It waits until the files are ready and returns a download link for each one.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

StemSplit uses AI to pull apart the instruments of a song. You give it the audio, the node starts a **job**, waits for it to end, and returns the job on the `success` output, with one link per track in `outputs`. The links work for about one hour, so download the files or pass the links to the next node quickly.

StemSplit is paid by the second: a 3-minute song uses 3 minutes of credit, whatever the output type and the quality. A new account gets 5 free minutes.

### Key Features

- **2, 4 or 6 tracks:** Vocals and instrumental, or vocals, drums, bass and other, or also piano and guitar
- **Many sources:** A link to the file, the file in base64, a YouTube video or a SoundCloud track
- **Noise removal:** Clean a voice recording, or clean the vocals of a split
- **Waits for you:** The node waits for the files and returns their links, or returns the job at once if you prefer
- **Simple output:** With **Simplify**, one link per track, such as `vocalsUrl` and `instrumentalUrl`
- **Song details:** Tempo (BPM) and key of the song in the full job
- **Webhooks:** Be told when a job ends, without waiting

### Use Cases

- Make karaoke tracks: keep only the instrumental of a song
- Get a clean a cappella for a remix
- Pull the drums or the bass out of a track to practise or sample
- Clean the sound of podcast or interview recordings before you transcribe them
- Split every new track of a folder or a form, and save the stems to cloud storage

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Sign up at [stemsplit.io](https://stemsplit.io), then open [stemsplit.io/app/settings/api](https://stemsplit.io/app/settings/api) and create an API key. The key starts with `sk_live_`.
2. Save the key as a Fusion secret.
3. Drag a **Manual Trigger**, a **StemSplit** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
4. In **StemSplit**, choose the secret in **API Key** with **Expression**. Keep **Operation** on `separateStems`.
5. Set **Audio** to a public link to a song, such as `https://www.kozco.com/tech/piano2.wav`, and turn on **Simplify**.
6. Save, start the workflow, then click the **Manual Trigger**. After a few seconds, the **Log** node shows `vocalsUrl` and `instrumentalUrl`.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `separateStems` | Splits an audio file | Audio, File Name, Output Type, Quality, Output Format, Clean Vocals, Metadata, Wait for Finish, Max Wait in Minutes, Simplify |
| `separateYoutube` | Splits the audio of a YouTube video | YouTube URL, Output Type, Quality, Output Format, Wait for Finish, Max Wait in Minutes, Simplify |
| `separateSoundcloud` | Splits a SoundCloud track | SoundCloud URL, Wait for Finish, Max Wait in Minutes, Simplify |
| `removeNoise` | Removes background noise from a recording | Audio, File Name, Output Format, Wait for Finish, Max Wait in Minutes, Simplify |
| `getJob` | Reads one job, with fresh links | Job Type, Job ID, Simplify |
| `listJobs` | Lists your jobs, newest first | Job Type, Status, Limit, Offset |
| `getBalance` | Shows the credit left | — |
| `createWebhook` | Asks StemSplit to call a URL when a job ends | Webhook URL, Events |
| `listWebhooks` | Lists your webhooks | — |
| `deleteWebhook` | Deletes a webhook | Webhook ID |
| `makeApiCall` | Calls any endpoint of the StemSplit API | Path, Method, Headers, Query String, Body |

Only the four split and noise operations use credit.

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your StemSplit API key. Use a Fusion secret |
| Operation | `operation` | `string` | ✅ Yes | `separateStems` | One of the [operations](#operations) |
| Audio | `audio` | `string` | With `separateStems` and `removeNoise` | — | A public `https://` link to the audio file, or its content as base64 (a `data:audio/…;base64,` text works too). MP3, WAV, FLAC, M4A, OGG or WebM, from 5 seconds to 120 minutes. Base64 up to 200 MB; use a link for bigger files |
| File Name | `fileName` | `string` | When **Audio** is base64 | — | The name of the file with its extension, such as `song.mp3` |
| YouTube URL | `youtubeUrl` | `string` | With `separateYoutube` | — | A YouTube video link, or its 11-character id |
| SoundCloud URL | `soundcloudUrl` | `string` | With `separateSoundcloud` | — | A public SoundCloud track link, up to 15 minutes. Gives vocals, instrumental and the full audio, in MP3, best quality |
| Output Type | `outputType` | `string` | — | `BOTH` | `BOTH` (vocals and instrumental), `VOCALS`, `INSTRUMENTAL`, `FOUR_STEMS` (vocals, drums, bass, other) or `SIX_STEMS` (also piano and guitar, needs Quality `BEST`). YouTube takes `BOTH`, `VOCALS` or `INSTRUMENTAL` |
| Quality | `quality` | `string` | — | `BEST` | `BEST`, `BALANCED` or `FAST`. Faster is less clean. The price is the same |
| Output Format | `outputFormat` | `string` | — | `MP3` | `MP3`, `WAV` or `FLAC` |
| Clean Vocals | `denoiseVocals` | `boolean` | — | `false` | With `separateStems`: also removes background noise from the vocals |
| Metadata | `metadata` | `object` | — | — | With `separateStems`: your own data as a JSON object, such as `{"orderId": "123"}`. It comes back in the job and in webhooks |
| Wait for Finish | `waitForFinish` | `boolean` | — | `true` | On: waits until the files are ready. Off: returns the job at once; read it later with `getJob` |
| Max Wait in Minutes | `maxWaitMinutes` | `number` | — | `15` | Longest wait, 1 to 60 |
| Simplify | `simplify` | `boolean` | — | `false` | On: returns only the id, the status, the credit used, the length and one link per track |
| Job Type | `jobType` | `string` | — | `stems` | With `getJob` and `listJobs`: `stems` (`separateStems`), `youtube`, `soundcloud` or `denoise` (`removeNoise`) |
| Job ID | `jobId` | `string` | With `getJob` | — | The `id` of the job |
| Status | `status` | `string` | — | `all` | With `listJobs`: `all`, `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` or `EXPIRED` |
| Limit | `limit` | `number` | — | `20` | With `listJobs`: jobs to return, 1 to 100 |
| Offset | `offset` | `number` | — | `0` | With `listJobs`: jobs to skip, for the next pages |
| Webhook URL | `webhookUrl` | `string` | With `createWebhook` | — | The `https://` address StemSplit calls when a job ends |
| Events | `events` | `string` | — | `both` | `both`, `job.completed` or `job.failed` |
| Webhook ID | `webhookId` | `string` | With `deleteWebhook` | — | The `id` from `listWebhooks` |
| Path | `path` | `string` | With `makeApiCall` | — | Path under `https://stemsplit.io/api/v1`, such as `/balance`. The key is added for you |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### How Long a Job Takes

| Quality | About |
|---------|-------|
| `FAST` | 20 seconds per minute of audio |
| `BALANCED` | 40 seconds per minute of audio |
| `BEST` | 60 seconds per minute of audio |

A 4-minute song with `BEST` takes about 4 minutes. Raise **Max Wait in Minutes** for long files, or turn off **Wait for Finish** and use a webhook.

### Credit

- Each split or noise job uses the length of the audio, rounded up to the second.
- YouTube and SoundCloud jobs first hold 4 minutes of credit, then give back what the track did not use. You need at least 4 minutes left to start one.
- `getBalance` shows what is left. Buy more at [stemsplit.io/app/credits](https://stemsplit.io/app/credits).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The job, the list, the balance or the answer of StemSplit |
| `error` | `Error` | A missing or wrong field, a file StemSplit cannot read, a failed job, a refused key, or not enough credit |

### Output Structure

**`separateStems`** with **Simplify** on

```json
{
  "id": "cmyc0rubp02j2w1yv2kvmz7bx",
  "status": "COMPLETED",
  "creditsCharged": 7,
  "durationSeconds": 7,
  "vocalsUrl": "https://stemsplit-storage.…/vocals.mp3?…",
  "instrumentalUrl": "https://stemsplit-storage.…/instrumental.mp3?…",
  "linksExpireAt": "2026-12-31T21:32:01.000Z"
}
```

With `FOUR_STEMS` you also get `drumsUrl`, `bassUrl` and `otherUrl`; with `SIX_STEMS`, also `pianoUrl` and `guitarUrl`. SoundCloud and YouTube jobs also give `fullAudioUrl`. `removeNoise` gives `audioUrl`.

**`separateStems`** with **Simplify** off (shortened)

```json
{
  "id": "cmyc0rubp02j2w1yv2kvmz7bx",
  "status": "COMPLETED",
  "progress": 100,
  "createdAt": "2026-12-31T20:31:20.000Z",
  "startedAt": "2026-12-31T20:31:21.000Z",
  "completedAt": "2026-12-31T20:31:35.000Z",
  "input": { "fileName": "piano2.wav", "durationSeconds": 7, "fileSizeBytes": 1210892 },
  "options": { "outputType": "BOTH", "quality": "FAST", "outputFormat": "MP3", "denoiseVocals": false },
  "audioMetadata": { "bpm": 123, "key": "C#m", "duration": 6.3, "sampleRate": 44100, "waveformPeaks": { "vocals": [0.01, 0.12, "…"] } },
  "outputs": {
    "vocals": { "url": "https://stemsplit-storage.…/vocals.mp3?…", "expiresAt": "2026-12-31T21:32:01.000Z" },
    "instrumental": { "url": "https://stemsplit-storage.…/instrumental.mp3?…", "expiresAt": "2026-12-31T21:32:01.000Z" }
  },
  "creditsCharged": 7,
  "errorMessage": null,
  "metadata": null
}
```

**`separateYoutube`** (shortened): the same, with `videoId`, `videoTitle`, `videoDuration`, `videoThumbnail` and `channelName`. **`separateSoundcloud`**: with `trackTitle`, `trackDuration`, `trackArtwork` and `artistName`.

**`separateStems`** with **Wait for Finish** off

```json
{
  "id": "cmyc016st02gvw1yv1ccev831",
  "status": "PENDING",
  "progress": 0,
  "estimatedSeconds": 3,
  "creditsRequired": 7,
  "input": { "fileName": "Example.ogg", "durationSeconds": 7, "fileSizeBytes": 104793 },
  "options": { "outputType": "VOCALS", "quality": "FAST", "outputFormat": "MP3", "denoiseVocals": true },
  "outputs": null
}
```

**`listJobs`** (shortened)

```json
{
  "jobs": [
    { "id": "cmyc016st02gvw1yv1ccev831", "status": "COMPLETED", "input": { "fileName": "Example.ogg", "durationSeconds": 7 }, "creditsCharged": 7 }
  ],
  "pagination": { "total": 1, "limit": 20, "offset": 0, "hasMore": false }
}
```

**`getBalance`**

```json
{
  "balanceSeconds": 224,
  "balanceMinutes": 3,
  "balanceFormatted": "3m 44s",
  "updatedAt": "2026-12-31T20:31:42.000Z"
}
```

**`createWebhook`**

```json
{
  "id": "cmyc029a402gxw1yvgswal5d7",
  "url": "https://example.com/stemsplit",
  "events": ["job.completed"],
  "secret": "whsec_…",
  "isActive": true,
  "createdAt": "2026-12-31T20:11:48.000Z"
}
```

`secret` is shown only here: keep it to check that the calls come from StemSplit.

**`deleteWebhook`**: `{ "deleted": true }`. **`makeApiCall`**: `{ "statusCode": 200, "headers": { … }, "body": { … } }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Karaoke Version of a Song

| Field | Value |
|-------|-------|
| Operation | `separateStems` |
| Audio | `https://example.com/song.mp3` |
| Output Type | `INSTRUMENTAL` |
| Simplify | On |

`instrumentalUrl` is the song without the voice.

### Example: Drums, Bass and the Rest

| Field | Value |
|-------|-------|
| Operation | `separateStems` |
| Audio | the base64 of the file, from an earlier node |
| File Name | `track.wav` |
| Output Type | `FOUR_STEMS` |
| Output Format | `WAV` |
| Simplify | On |

### Example: Vocals of a YouTube Video

| Field | Value |
|-------|-------|
| Operation | `separateYoutube` |
| YouTube URL | `https://www.youtube.com/watch?v=jNQXAC9IVRw` |
| Output Type | `VOCALS` |
| Simplify | On |

### Example: Clean a Podcast Recording

| Field | Value |
|-------|-------|
| Operation | `removeNoise` |
| Audio | `https://example.com/interview.wav` |
| Output Format | `WAV` |
| Simplify | On |

`audioUrl` is the cleaned recording.

### Example: Start Now, Read Later

1. `separateStems` with **Wait for Finish** off returns the job `id` at once.
2. Later, `getJob` with **Job Type** `stems` and **Job ID** set to that `id` returns the job, with fresh links when it is `COMPLETED`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Split a song into vocals and instrumental
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **StemSplit** | **API Key**: your secret, **Operation** `separateStems`, **Audio** `https://www.kozco.com/tech/piano2.wav`, **Quality** `FAST`, **Simplify** on |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. After a few seconds, the **Log** node shows `vocalsUrl` and `instrumentalUrl`.

### Common Patterns

- **Karaoke from a form:** Webhook (song link) → StemSplit (`INSTRUMENTAL`) → Gmail with `instrumentalUrl`
- **Stems to storage:** Google Drive Trigger → StemSplit (`FOUR_STEMS`) → HTTP Request (download each link) → Google Drive
- **Clean then transcribe:** Manual Trigger → StemSplit (`removeNoise`) → ElevenLabs Speech to Text with `audioUrl`
- **Long files:** StemSplit with **Wait for Finish** off → Delay → StemSplit (`getJob`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### StemSplit cannot get the file from the link

**Cause:** The link is not public, needs a login, or the site refuses StemSplit's servers. Some sites, such as Wikimedia, often refuse them (`HTTP 429` or `HTTP 403`).

**Solution:** Open the link in a private browser window: it must download the audio file itself, not a web page. If the site refuses StemSplit, download the file in an earlier node and give it to **Audio** as base64, with **File Name**.

#### The download links do not work any more

**Cause:** The links in `outputs` work for about one hour.

**Solution:** Use `getJob` with the job `id` to get fresh links, or download the files right after the job.

#### The job did not end in time

**Cause:** The file is long, or **Quality** is `BEST`, and the job takes longer than **Max Wait in Minutes**. The job goes on at StemSplit.

**Solution:** Use `getJob` later with the `id` in the message, raise **Max Wait in Minutes**, or choose `FAST`.

#### Not enough credit

**Cause:** The audio is longer than the credit left. YouTube and SoundCloud jobs need at least 4 minutes left.

**Solution:** Check `getBalance`, and buy more at [stemsplit.io/app/credits](https://stemsplit.io/app/credits).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required. …` | **API Key** is empty | Choose the secret that holds your key |
| `StemSplit API Error: 401 Invalid API key. …` | The key is wrong or deleted | Create a new key at [stemsplit.io/app/settings/api](https://stemsplit.io/app/settings/api) |
| `StemSplit API Error: 401 Invalid API key format. …` | The text in **API Key** is not a StemSplit key | Give the whole key, which starts with `sk_live_` |
| `'audio' is required: a link (https://…) to the audio, or its content as base64.` | **Audio** is empty | Give a link or the base64 of the file |
| `'audio' must start with https://.` | The link starts with `http://` | Use an `https://` link |
| `'audio' must be a link (https://…) or base64 content.` | **Audio** is neither | Give a link, or the file as base64 |
| `'fileName' is required when Audio is base64, such as song.mp3.` | **File Name** is empty | Give the name with its extension |
| `'fileName' must end with .mp3, .wav, .flac, .m4a, .ogg or .webm. …` | The file type is not supported | Convert the file first |
| `StemSplit API Error: 400 Failed to access URL: HTTP 404 …` | The link gives no file | See [StemSplit cannot get the file from the link](#stemsplit-cannot-get-the-file-from-the-link) |
| `StemSplit API Error: 400 Failed to download file: HTTP 429 …` | The site of the link refuses StemSplit | Same as above |
| `Validation Error: Output Type SIX_STEMS needs Quality BEST.` | `SIX_STEMS` with another quality | Choose `BEST` |
| `Validation Error: YouTube jobs take Output Type BOTH, VOCALS or INSTRUMENTAL.` | 4 or 6 stems with YouTube | Choose one of these three |
| `StemSplit API Error: 400 Invalid YouTube URL format.` | **YouTube URL** is not a video link | Give a link such as `https://www.youtube.com/watch?v=…` |
| `StemSplit API Error: 400 Could not fetch track information. …` | The SoundCloud track is private, deleted or a playlist | Give the link of one public track |
| `StemSplit API Error: 402 Not enough credits for this job. … Needed: N seconds of credit. …` | Not enough credit | See [Not enough credit](#not-enough-credit) |
| `StemSplit job … failed: …` | StemSplit could not split the file | Check the file plays, and lasts at least 5 seconds |
| `StemSplit job … did not end in N minutes …` | The job takes longer than **Max Wait in Minutes** | See [The job did not end in time](#the-job-did-not-end-in-time) |
| `StemSplit API Error: 404 Job not found …` | Wrong **Job ID**, or wrong **Job Type** | Use the `id` of the job and the type that created it |
| `'webhookUrl' must start with https://.` | The webhook address is not `https://` | Use an `https://` address |
| `StemSplit API Error: 404 Webhook not found …` | Wrong **Webhook ID** | Use an `id` from `listWebhooks` |
| `'path' must be a path under https://stemsplit.io/api/v1, …` | **Path** of `makeApiCall` points to another site | Type only the path, such as `/balance` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ElevenLabs Speech to Text](/docs/eleven-labs-speech-to-text) - Turn the cleaned voice into text
- [HTTP Request](/docs/http) - Download the files from their links
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | First version: stems from files, YouTube and SoundCloud, noise removal, jobs, balance, webhooks and API calls |

<!-- /SECTION: changelog -->
