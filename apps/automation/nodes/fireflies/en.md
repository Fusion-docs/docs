---
node_id: "fireflies"
title: "Fireflies"
description: "List and read Fireflies.ai meetings with their summary and transcript, read team users, send a file to transcribe and delete a meeting."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - fireflies
  - meetings
  - transcription
  - ai-notetaker
related_nodes:
  - fireflies-trigger
  - fathom
---

<!-- SECTION: overview -->
# Fireflies

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with your **Fireflies.ai** meetings from a workflow: list and search meetings, read one with its AI summary and full transcript, read the users of your team, send an audio or video file to transcribe, and delete a meeting. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Meeting search:** Find the meetings where a competitor or a price was mentioned.
- **CRM notes:** Read the summary and action items of a client call and add them to the account.
- **Transcription:** Send a recording stored elsewhere to Fireflies and get its transcript later with the **Fireflies Trigger**.
- **Clean-up:** Delete meetings that must not be kept.

### Operations

All operations go through the Fireflies GraphQL API (`https://api.fireflies.ai/graphql`).

| Operation | GraphQL | What it does |
|-----------|---------|--------------|
| `listTranscripts` | `transcripts` query | Meetings with filters, newest first, optionally with their summary and transcript. |
| `getTranscript` | `transcript` query | One meeting with its summary, and optionally its transcript, analytics and media links. |
| `getUser` | `user` query | One user; empty ID reads the owner of the API key. |
| `listUsers` | `users` query | The members of your team. |
| `uploadAudio` | `uploadAudio` mutation | Sends an audio or video file to transcribe. Paid Fireflies plans only. |
| `deleteTranscript` | `deleteTranscript` mutation | Deletes a meeting, for good. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fireflies API key, sent as a Bearer token. |

To get the key: in Fireflies, open **Integrations → Fireflies API** and copy the key. The API is available on the free plan.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listTranscripts` | One of the operations above. |
| `transcriptId` | `string` | getTranscript, deleteTranscript | | ID of the meeting: `id` in the output of `listTranscripts` or of the **Fireflies Trigger**. |
| `keyword` | `string` | listTranscripts | | Only meetings containing this word, at most 255 characters. |
| `scope` | `enum` | listTranscripts | `title` | Where the keyword is searched: `title`, `sentences` (what was said) or `all`. Ignored without a keyword. |
| `fromDate` | `string` | listTranscripts | | Only meetings after this date, in ISO 8601 with a time zone, e.g. `2026-01-01T00:00:00Z`. |
| `toDate` | `string` | listTranscripts | | Only meetings before this date, same format. |
| `hostEmail` | `string` | listTranscripts | | Only meetings hosted by this email address. |
| `organizers` | `string[]` | listTranscripts | | Only meetings organized by one of these emails. |
| `participants` | `string[]` | listTranscripts | | Only meetings attended by one of these emails. |
| `mine` | `boolean` | listTranscripts | `false` | Only meetings organized by the owner of the API key. Off: every meeting the key can see. |
| `userId` | `string` | listTranscripts, getUser | | listTranscripts: only meetings this user organized or attended. getUser: the user to read; empty reads the key's owner. |
| `channelId` | `string` | listTranscripts | | Only meetings of this Fireflies channel. |
| `limit` | `number` | listTranscripts | `10` | Number of meetings to return, from 1 to 50. |
| `skip` | `number` | listTranscripts | `0` | Number of meetings to skip, for the next page, from 0 to 5000. |
| `includeSummary` | `boolean` | listTranscripts, getTranscript | `true` | Add the AI summary: overview, action items, keywords, outline, topics. |
| `includeTranscript` | `boolean` | listTranscripts, getTranscript | `false` | Add every sentence with its speaker and time, plus `transcriptText`. Can be large. |
| `includeAnalytics` | `boolean` | getTranscript | `false` | Add the sentiment and the talk time, words and questions of each speaker. |
| `includeMediaUrls` | `boolean` | getTranscript | `false` | Add the `audio_url` and `video_url` download links. Fireflies records each read in its audit log. |
| `audioUrl` | `string` | uploadAudio | | Public HTTPS link to the file (mp3, mp4, wav, m4a or ogg), downloadable without login. |
| `title` | `string` | uploadAudio | | Name of the meeting in Fireflies. |
| `language` | `string` | uploadAudio | | Language code of the meeting, e.g. `fr`, `es` or `de`. Empty: the account's default language. |
| `meetingDate` | `string` | uploadAudio | | When the meeting took place, in ISO 8601, not in the future. Empty: the upload time. |
| `referenceId` | `string` | uploadAudio | | Your own identifier for this upload, to recognize it later. |
| `saveVideo` | `boolean` | uploadAudio | `false` | Keep the video of an mp4 file, not only its audio. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Fireflies, from 1000 to 300000 ms. |

### Rate limits

| Plan | Per minute | Per day |
|------|-----------|---------|
| Free | 30 requests | 500 requests |
| Pro | 60 requests | 5,000 requests |
| Business, Enterprise | 60 per paid seat, shared by the team | No daily cap |

`deleteTranscript` is limited to 10 calls a minute on every plan. A `429` answer is not retried automatically: wait before running again.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.transcriptId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result of the operation (see below). |
| `error` | `object` | The error, as `{ name, message, status }`. The message starts with the Fireflies error code, e.g. `Fireflies error [paid_required]: ...`. |

| Operation | `success` |
|-----------|-----------|
| `listTranscripts` | `{ transcripts: [...], count }` |
| `getTranscript` | The meeting, plus `transcriptText` when the transcript is asked. |
| `getUser` | The user. |
| `listUsers` | `{ users: [...], count }` |
| `uploadAudio` | `{ success, title, message }` |
| `deleteTranscript` | The deleted meeting: `id`, `title`, `date`, `duration`, `organizer_email`. |

### Output Example

#### getTranscript with the transcript (shortened)

```json
{
  "id": "01JAB2CDEF3GHJ4KMN5PQRST6V",
  "title": "Weekly sync",
  "dateString": "2026-12-29T10:00:00.000Z",
  "duration": 32.5,
  "transcript_url": "https://app.fireflies.ai/view/01JAB2CDEF3GHJ4KMN5PQRST6V",
  "organizer_email": "alice@acme.com",
  "participants": ["alice@acme.com", "bob@acme.com"],
  "meeting_info": { "fred_joined": true, "silent_meeting": false, "summary_status": "processed" },
  "summary": {
    "overview": "The team reviewed the roadmap.",
    "action_items": "Alice: send the release notes",
    "keywords": ["roadmap", "release"]
  },
  "sentences": [{ "index": 0, "speaker_name": "Alice", "text": "Let's start.", "start_time": 0.5, "end_time": 1.4 }],
  "transcriptText": "Alice: Let's start."
}
```

`duration` is in minutes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your recent Fireflies meetings
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Fireflies:** Lists the meetings.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Meetings where pricing was discussed, last month

```json
{
  "apiKey": "{{ secrets.FIREFLIES_API_KEY }}",
  "operation": "listTranscripts",
  "keyword": "pricing",
  "scope": "sentences",
  "fromDate": "2026-12-01T00:00:00Z",
  "limit": 20
}
```

#### Send a recording to transcribe

```json
{
  "apiKey": "{{ secrets.FIREFLIES_API_KEY }}",
  "operation": "uploadAudio",
  "audioUrl": "https://storage.example.com/calls/2026-12-29.mp3",
  "title": "Client call 29/12",
  "language": "fr"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only calls `https://api.fireflies.ai/graphql`, and never follows a redirect, so the key cannot be sent anywhere else.
- Every value is sent as a GraphQL variable, never pasted into the query, so a value cannot change the query that is run.
- The key is never logged and is replaced by `[REDACTED]` if Fireflies sends it back in an error.
- `deleteTranscript` is final and is never retried automatically.
- Transcripts hold what was said in meetings: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fireflies error [auth_failed]: ...`
- **Cause:** The key is wrong, expired or revoked.
- **Solution:** Copy the key again from **Integrations → Fireflies API**, or check its expiry in **Developer Settings**.

#### `Fireflies error [paid_required]: ... This needs a paid Fireflies plan (pro_or_higher).`
- **Cause:** `uploadAudio` (or video links) on the free plan.
- **Solution:** Use a Pro or higher plan for this operation.

#### `Fireflies error [object_not_found]: ...` or `transcript "..." was not found`
- **Cause:** The meeting or user does not exist, or the key cannot see it.
- **Solution:** Check the ID in the output of `listTranscripts` or `listUsers`.

#### `Fireflies error [require_elevated_privilege]: ...`
- **Cause:** Deleting or reading another member's meeting without team admin rights.
- **Solution:** Use the key of a team admin, or of the meeting's owner.

#### `Fireflies error [too_many_requests]: ...`
- **Cause:** The per-minute or daily quota of the plan is used up (500 a day on the free plan, 10 a minute for `deleteTranscript`).
- **Solution:** Wait, then run again. The daily quota resets at midnight UTC.

#### `Fireflies error: audioUrl must start with https://, ...`
- **Cause:** The file link is not HTTPS.
- **Solution:** Give a public HTTPS link that downloads the file directly, not a preview page.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
