---
node_id: "fireflies-trigger"
title: "Fireflies Trigger"
description: "Start a workflow when a new Fireflies.ai meeting transcript is ready, with its summary and action items, by checking the Fireflies API at a regular interval."
category: "triggers"
subcategory: "Fireflies"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - fireflies
  - meetings
  - transcription
  - trigger
  - polling
related_nodes:
  - fireflies
  - fathom-trigger
---

<!-- SECTION: overview -->
# Fireflies Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a new Fireflies.ai meeting is ready**, with its AI summary, action items and, if you want, its full transcript. You only give an API key: no webhook and no public address are needed.

### Use Cases

- **Follow-up emails:** Draft a recap from the summary and action items once a call is transcribed.
- **CRM updates:** Add the meeting notes to the contacts who attended.
- **Archiving:** Copy each transcript to a document store or a knowledge base.

### How it works

Fireflies webhooks can only be set up by hand in Fireflies, so the node **checks the API at a regular interval** instead:

1. **Workflow starts:** The node reads the meetings of the last 48 hours and remembers them. They never start the workflow. A wrong key fails the start.
2. **Every interval:** The node asks for the latest meetings (IDs and status only) and finds the ones it has not seen yet.
3. **Waits when needed:** A meeting that is still live is skipped until it ends. With the summary included, the node waits until Fireflies has written it, up to 6 hours.
4. **The workflow runs** once per new meeting, oldest first. Only then does the node read the meeting's details.
5. **Workflow stops:** The checks stop.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fireflies API key, sent as a Bearer token. The trigger sees the meetings this key can see. |

To get the key: in Fireflies, open **Integrations → Fireflies API** and copy the key. The API is available on the free plan.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `intervalMinutes` | `number` | No | `5` | How often to look for new meetings, from 1 to 1440 minutes. |
| `onlyMine` | `boolean` | No | `false` | Only meetings organized by the owner of the API key. Off: every meeting the key can see (the whole team for an admin key). |
| `includeSummary` | `boolean` | No | `true` | Add the AI summary (overview, action items, keywords). The workflow then starts once Fireflies has written it, a few minutes after the meeting. |
| `includeTranscript` | `boolean` | No | `false` | Add every sentence with its speaker and time, plus `transcriptText`. Can be large. |

### API quota

Each check is **1 request**, and each new meeting **1 more**. Checking every 5 minutes uses 288 requests a day, within the **500 a day of the free plan**. Keep 5 minutes or more on the free plan; every minute would use 1440 requests a day.

When Fireflies answers `429`, the node sends no request until the wait it gives has passed.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new meeting (see below). |
| `error` | `object` | Checks started failing, as `{ name, message, status }`. It is sent once per outage, not at every check; the next successful check ends the outage. |

A wrong key or bad settings are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `transcriptId` | ID of the meeting. Use it with the **Fireflies** node (`getTranscript`, `deleteTranscript`). |
| `title` | Title of the meeting. |
| `date` | When the meeting was created (ISO 8601). |
| `durationMinutes` | Length of the meeting, in minutes. |
| `transcriptUrl` | Link to the meeting in Fireflies. |
| `meetingLink` | Link of the video call, when there is one. |
| `hostEmail`, `organizerEmail` | Host and organizer. |
| `participants`, `attendees`, `speakers` | People invited, people who attended, and the speakers detected. |
| `summaryStatus` | `processed`, `processing`, `failed` or `skipped`. |
| `overview`, `actionItems`, `keywords`, `summary` | The AI summary. Only with `includeSummary`. |
| `sentences`, `transcriptText` | The transcript, as sentences and as `Speaker: text` lines. Only with `includeTranscript`. |
| `transcript` | The meeting as Fireflies returns it. |

### Output Example

```json
{
  "transcriptId": "01JAB2CDEF3GHJ4KMN5PQRST6V",
  "title": "Weekly sync",
  "date": "2026-12-29T10:00:00.000Z",
  "durationMinutes": 32.5,
  "transcriptUrl": "https://app.fireflies.ai/view/01JAB2CDEF3GHJ4KMN5PQRST6V",
  "meetingLink": "https://meet.google.com/abc-defg-hij",
  "hostEmail": "alice@acme.com",
  "organizerEmail": "alice@acme.com",
  "participants": ["alice@acme.com", "bob@acme.com"],
  "attendees": [{ "displayName": "Bob", "email": "bob@acme.com" }],
  "speakers": [{ "id": 0, "name": "Alice" }, { "id": 1, "name": "Bob" }],
  "summaryStatus": "processed",
  "overview": "The team reviewed the roadmap.",
  "actionItems": "Alice: send the release notes",
  "keywords": ["roadmap", "release"],
  "summary": { "overview": "The team reviewed the roadmap.", "action_items": "Alice: send the release notes" },
  "transcript": { "id": "01JAB2CDEF3GHJ4KMN5PQRST6V", "title": "Weekly sync" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a Fireflies transcript is ready
```

### How it flows

1. **Fireflies Trigger:** Starts the workflow when a new meeting is ready.
2. **Log Node:** Displays the meeting.

### Example Configurations

#### Your meetings with summary and transcript, checked every 10 minutes

```json
{
  "apiKey": "{{ secrets.FIREFLIES_API_KEY }}",
  "intervalMinutes": 10,
  "onlyMine": true,
  "includeSummary": true,
  "includeTranscript": true
}
```

Use the meeting in the next node with expressions, e.g. `{{ input.overview }}` or `{{ input.actionItems }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only calls `https://api.fireflies.ai/graphql`, and never follows a redirect, so the key cannot be sent anywhere else.
- No public address is opened: the node only sends requests to Fireflies.
- The key is never logged and is replaced by `[REDACTED]` if Fireflies sends it back in an error.
- Meetings hold what was said: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fireflies error [auth_failed]: ...` when the workflow starts
- **Cause:** The key is wrong, expired or revoked.
- **Solution:** Copy the key again from **Integrations → Fireflies API**.

#### `Fireflies Trigger: could not check for new meetings: Fireflies error [too_many_requests]: ...`
- **Cause:** The quota of the plan is used up, often because the interval is too short (500 requests a day on the free plan).
- **Solution:** Set `intervalMinutes` to 5 or more. The node waits by itself until Fireflies accepts requests again; meetings are not lost if they are still within the last 48 hours.

#### No event after a meeting
- **Cause:** The meeting is still being processed, its summary is not written yet, or it is not visible to the key (`onlyMine` on, meeting of another member).
- **Solution:** Wait a few minutes after the call, and check that the meeting appears in Fireflies for the key's user. Meetings processed while the workflow is **paused** start it when it is resumed, if they are within the last 48 hours. Meetings from before the start never do.

#### The event has no summary
- **Cause:** Fireflies could not write it within 6 hours, or it failed or was skipped (`summaryStatus`).
- **Solution:** Read the meeting again later with the **Fireflies** node (`getTranscript`).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
