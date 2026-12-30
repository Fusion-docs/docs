---
node_id: "fathom"
title: "Fathom"
description: "List Fathom meetings with their transcript, summary and action items, read one recording, download it, and list teams, members, users and meeting types."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - fathom
  - meetings
  - transcription
  - ai-notetaker
related_nodes:
  - fathom-trigger
  - fireflies
---

<!-- SECTION: overview -->
# Fathom

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with your **Fathom** meeting recordings from a workflow: list meetings with filters, read the transcript and AI summary of a recording, get its video or audio file, and list the teams, members, users and meeting types of your account. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **CRM notes:** Read the summary and action items of yesterday's sales calls and add them to the matching deals.
- **Knowledge base:** Copy the transcripts of a team's meetings into a wiki or a vector store for search.
- **Reporting:** Count the meetings held with external guests each week.
- **Archiving:** Download the recordings of important meetings to your own storage.

### Operations

| Operation | Fathom endpoint | What it does |
|-----------|-----------------|--------------|
| `listMeetings` | `GET /meetings` | Meetings with filters, and optionally their transcript, summary, action items, highlights and CRM matches. |
| `getSummary` | `GET /recordings/{recordingId}/summary` | AI summary of one recording, in Markdown. |
| `getTranscript` | `GET /recordings/{recordingId}/transcript` | Transcript of one recording, with speakers and timestamps. |
| `requestDownload` | `POST /recordings/{recordingId}/download` | Starts generating the video or audio file of a recording. |
| `getDownload` | `GET /recordings/{recordingId}/downloads/{downloadId}` | Status and link of that file. |
| `listTeams` | `GET /teams` | Teams of the account. |
| `listTeamMembers` | `GET /team_members` | Members, optionally of one team. |
| `listUsers` | `GET /users` | Users of the account, with filters. Account admins only. |
| `listMeetingTypes` | `GET /meeting_types` | Meeting types, to filter `listMeetings`. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fathom API key, sent in the `X-Api-Key` header. |

To get the key: in Fathom, open **Settings → API Access** and create a key. The key only sees the meetings its user recorded or that were shared with them. The API is available on every Fathom plan, the free one included.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listMeetings` | One of the operations above. |
| `recordingId` | `number` | getSummary, getTranscript, requestDownload, getDownload | | ID of the recording: `recording_id` in the output of `listMeetings` or of the **Fathom Trigger**. Digits as text are accepted. |
| `downloadId` | `string` | getDownload | | `download_id` returned by `requestDownload` for the same recording, e.g. `dl_CJAj1YPuruCgWHaKgEBv6Mb1UsNj8x`. |
| `createdAfter` | `string` | listMeetings | | Only meetings created after this date, in ISO 8601 with a time zone, e.g. `2026-01-01T00:00:00Z`. A plain date means midnight UTC. |
| `createdBefore` | `string` | listMeetings | | Only meetings created before this date, same format. |
| `recordedBy` | `string[]` | listMeetings | | Only meetings recorded by these users, as emails, e.g. `["ceo@acme.com"]`. |
| `teams` | `string[]` | listMeetings | | Only meetings of these teams, by name, e.g. `["Sales"]`. |
| `inviteeDomains` | `string[]` | listMeetings | | Only meetings with someone from these domains, e.g. `["client.com"]`. |
| `inviteeDomainsType` | `enum` | listMeetings | `all` | `all`, `only_internal` (only people of your company) or `one_or_more_external` (at least one outside guest). |
| `meetingType` | `string` | listMeetings | | Only meetings of this meeting type (see `listMeetingTypes`). |
| `includeTranscript` | `boolean` | listMeetings | `false` | Add the transcript of each meeting. |
| `includeSummary` | `boolean` | listMeetings | `false` | Add the AI summary of each meeting, in Markdown. |
| `includeActionItems` | `boolean` | listMeetings | `false` | Add the action items, with their assignee. |
| `includeHighlights` | `boolean` | listMeetings | `false` | Add the highlights (bookmarked moments). |
| `includeCrmMatches` | `boolean` | listMeetings | `false` | Add the contacts, companies and deals matched in your linked CRM. |
| `team` | `string` | listTeamMembers, listUsers | | Only the members of this team. Empty: everyone. |
| `userStatus` | `enum` | listUsers | `any` | `any`, `active`, `deactivated` or `invited`. |
| `settingsAccess` | `enum` | listUsers | `any` | `any`, `none`, `team_admin` or `account_admin`. Cannot be combined with the `invited` status. |
| `cursor` | `string` | list operations | | `next_cursor` of the previous call, to get the next page. Empty: first page. Fathom returns 10 items per page. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Fathom, from 1000 to 300000 ms. |

### Rate limits

Fathom allows **60 requests a minute**, and **30 a minute** for summaries, transcripts and downloads (including `listMeetings` with the transcript or summary). A `429` answer is not retried automatically: wait before running again.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.recording_id }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Fathom, as it returns it. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from Fathom, when there is one). |

### Output Example

#### listMeetings with the summary (shortened)

```json
{
  "items": [
    {
      "title": "Quarterly Business Review",
      "meeting_title": "QBR 2026 Q1",
      "recording_id": 123456789,
      "url": "https://fathom.video/xyz123",
      "share_url": "https://fathom.video/share/xyz123",
      "created_at": "2026-03-01T17:01:30Z",
      "recording_start_time": "2026-03-01T16:01:12Z",
      "recording_end_time": "2026-03-01T17:00:55Z",
      "recorded_by": { "name": "Alice Johnson", "email": "alice@acme.com" },
      "calendar_invitees": [{ "name": "John", "email": "john@client.com", "is_external": true }],
      "default_summary": { "template_name": "general", "markdown_formatted": "## Summary\nWe agreed on the renewal." }
    }
  ],
  "next_cursor": "eyJwYWdlX251bSI6Mn0="
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your recent Fathom meetings
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Fathom:** Lists the meetings.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Last week's meetings with external guests, with their summary

```json
{
  "apiKey": "{{ secrets.FATHOM_API_KEY }}",
  "operation": "listMeetings",
  "createdAfter": "2026-12-21T00:00:00Z",
  "inviteeDomainsType": "one_or_more_external",
  "includeSummary": true,
  "includeActionItems": true
}
```

#### Download a recording

Run `requestDownload` with the `recordingId`, then `getDownload` with the same `recordingId` and the returned `download_id` until the file is ready.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only calls `https://api.fathom.ai`, and never follows a redirect, so the key cannot be sent anywhere else.
- Recording and download IDs are checked before the request is built, so a value can never change the endpoint that is called.
- The key is never logged and is replaced by `[REDACTED]` if Fathom sends it back in an error.
- Transcripts and summaries hold what was said in meetings: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fathom error: apiKey is required. ...`
- **Cause:** The API key field is empty.
- **Solution:** Create a key in **Settings → API Access** and store it as a secret.

#### `Fathom error [401]: ... Check that the API key is valid ...`
- **Cause:** The key is wrong or was deleted in Fathom.
- **Solution:** Create a new key and update the secret.

#### `Fathom error [403]: ...`
- **Cause:** `listUsers` was called with a key whose user is not an account admin, or the recording is shared with limited access and cannot be downloaded.
- **Solution:** Use an account admin's key, or ask the owner of the recording.

#### `Fathom error [404]: ...`
- **Cause:** The recording, download or webhook does not exist, or the key's user cannot see it.
- **Solution:** Check the ID in the output of `listMeetings`.

#### `Fathom error [422]: ... no downloadable media.`
- **Cause:** The recording has no video or audio file to download.
- **Solution:** Read its transcript or summary instead.

#### `Fathom error [429]: ...`
- **Cause:** Too many requests in a minute.
- **Solution:** Wait for the number of seconds given in the message, and space out runs that read transcripts or summaries.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
