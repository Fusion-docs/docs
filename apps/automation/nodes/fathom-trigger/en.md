---
node_id: "fathom-trigger"
title: "Fathom Trigger"
description: "Start a workflow when the transcript, summary and action items of a new Fathom meeting are ready, through a Fathom webhook that the node creates and removes itself."
category: "triggers"
subcategory: "Fathom"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - fathom
  - meetings
  - transcription
  - trigger
  - webhook
related_nodes:
  - fathom
  - fireflies-trigger
---

<!-- SECTION: overview -->
# Fathom Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Fathom meeting is processed**, with its summary, action items and, if you want, its transcript. You only give an API key and choose what to receive: the node creates the Fathom webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Fathom.

### Use Cases

- **Follow-up emails:** Draft a recap from the summary and action items as soon as a call ends.
- **CRM updates:** Add the meeting notes to the contact or deal of each external guest.
- **Task creation:** Turn each action item into a task in your project tool.

### How it works

1. **Workflow starts:** The node creates a Fathom webhook pointing to its own address, with the content you chose. Fathom returns a signing secret for this webhook.
2. **A meeting ends:** Once Fathom has processed it, Fathom sends the meeting to that address.
3. **The node checks the signature** of the delivery with the secret. Unsigned, forged or old deliveries are refused and never start the workflow.
4. **The workflow runs** once per meeting. A delivery that Fathom sends again is ignored.
5. **Workflow stops:** The node deletes the Fathom webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fathom API key, used to create the webhook when the workflow starts and delete it when it stops. |

To get the key: in Fathom, open **Settings → API Access** and create a key. Webhooks are available on every Fathom plan, the free one included.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `triggeredFor` | `enum[]` | Yes | `["my_recordings"]` | Which recordings start the workflow. `my_recordings`: yours. `shared_external_recordings`: shared with you by people outside your team. `my_shared_with_team_recordings` and `shared_team_recordings`: on Team plans, the ones you shared with teams and the ones your team shares with you. |
| `includeSummary` | `boolean` | No | `true` | Send the AI summary, in Markdown. |
| `includeActionItems` | `boolean` | No | `true` | Send the action items, with their assignee. |
| `includeTranscript` | `boolean` | No | `false` | Send the full transcript, with speakers and timestamps. |
| `includeCrmMatches` | `boolean` | No | `false` | Send the contacts, companies and deals matched in your linked CRM. |

At least one of the four `include` options must be on: Fathom requires it.

### Requirements

- Fathom must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/fathom-trigger/<node id>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per meeting (see below). |
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message, status }`, e.g. the node could not answer Fathom. |

Problems when the workflow starts (bad key, no `include` option on, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `recordingId` | ID of the recording. Use it with the **Fathom** node (`getSummary`, `getTranscript`, `requestDownload`). |
| `title`, `meetingTitle` | Title of the recording, and of the calendar event. |
| `meetingType` | Meeting type, if one is set. |
| `url`, `shareUrl` | Links to the recording in Fathom. |
| `createdAt`, `recordingStartTime`, `recordingEndTime` | When the recording was created, started and ended (ISO 8601). |
| `recordedBy` | Who recorded it: `{ name, email, email_domain, team }`. |
| `calendarInvitees` | People on the calendar invite, with `is_external`. |
| `summary` | AI summary in Markdown, or `null` when not sent. |
| `actionItems` | Action items, each with `description`, `completed` and `assignee`. |
| `transcript` | Transcript items, each with `speaker`, `text` and `timestamp`. Empty when not sent. |
| `transcriptText` | The transcript as text, one `Speaker: text` line each. |
| `crmMatches` | CRM matches, or `null` when not sent. |
| `meeting` | The delivery as Fathom sends it. |

### Output Example

```json
{
  "recordingId": 123456789,
  "title": "Quarterly Business Review",
  "meetingTitle": "QBR 2026 Q1",
  "meetingType": null,
  "url": "https://fathom.video/xyz123",
  "shareUrl": "https://fathom.video/share/xyz123",
  "createdAt": "2026-03-01T17:01:30Z",
  "recordingStartTime": "2026-03-01T16:01:12Z",
  "recordingEndTime": "2026-03-01T17:00:55Z",
  "recordedBy": { "name": "Alice Johnson", "email": "alice@acme.com", "email_domain": "acme.com", "team": null },
  "calendarInvitees": [{ "name": "John", "email": "john@client.com", "email_domain": "client.com", "is_external": true }],
  "summary": "## Summary\nWe agreed on the renewal.",
  "actionItems": [
    { "description": "Email the proposal", "completed": false, "assignee": { "name": "Jane", "email": "jane@acme.com", "team": null } }
  ],
  "transcript": [],
  "transcriptText": "",
  "crmMatches": null,
  "meeting": { "recording_id": 123456789, "title": "Quarterly Business Review" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a Fathom meeting is ready
```

### How it flows

1. **Fathom Trigger:** Starts the workflow when a meeting is processed.
2. **Log Node:** Displays the meeting.

### Example Configurations

#### Your meetings, with summary, action items and transcript

```json
{
  "apiKey": "{{ secrets.FATHOM_API_KEY }}",
  "triggeredFor": ["my_recordings"],
  "includeSummary": true,
  "includeActionItems": true,
  "includeTranscript": true
}
```

Use the meeting in the next node with expressions, e.g. `{{ input.summary }}` or `{{ input.recordedBy.email }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- **Signed deliveries:** Fathom signs each delivery with the secret of the webhook (Standard Webhooks, HMAC-SHA256). The node checks the signature before anything else and refuses deliveries more than 5 minutes old, so a captured delivery cannot be replayed.
- **New secret per run:** the webhook is created when the workflow starts, with a new secret, and deleted when it stops.
- The key is never logged and is replaced by `[REDACTED]` if Fathom sends it back in an error.
- Meetings hold what was said: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fathom Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Fathom cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Fathom Trigger: turn on at least one of summary, action items, transcript or CRM matches; ...`
- **Cause:** All the `include` options are off.
- **Solution:** Turn on at least one of them.

#### `Fathom Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Fathom error [401]: ...` when the workflow starts
- **Cause:** The key is wrong or was deleted in Fathom.
- **Solution:** Create a new key in **Settings → API Access** and update the secret.

#### `Fathom Trigger: could not delete the Fathom webhook: ...` when the workflow stops
- **Cause:** Fathom refused the delete (key changed, network problem). The address is closed anyway.
- **Solution:** Remove the leftover webhook in Fathom. Its deliveries fail harmlessly until then.

#### No event after a meeting
- **Cause:** The workflow is not running, the meeting is not in the chosen `triggeredFor`, or Fathom has not finished processing it (it can take a few minutes after the call).
- **Solution:** Start the workflow and check `triggeredFor`. While the workflow is **paused**, the node answers Fathom that it is unavailable (`503`), so that Fathom can send the meeting again later; deliveries made while it is **stopped** are not received.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
