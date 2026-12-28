---
node_id: "zoom"
title: "Zoom"
description: "Create, read, change and delete Zoom meetings, and read the users of your Zoom account."
category: "Communication & Messaging"
subcategory: "Chat & Collaboration"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - zoom
  - meetings
  - video
  - users
  - webinars
related_nodes:
  - google-calendar
  - gmail
  - schedule-trigger
  - split-out
---

<!-- SECTION: header -->
# Zoom

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration | **Type:** Action Node

Create, read, change and delete Zoom meetings, and read the users of your Zoom account. You need a Zoom account and an access token. A free account is enough for meetings and users.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Zoom** node sends requests to the Zoom API. It can manage meetings, webinars, users and recordings.

### Use Cases

- Create a meeting when a customer books an appointment, and send them the link
- Send the list of today's meetings every morning
- Delete a meeting when an appointment is cancelled

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an Access Token

1. Sign in to the [Zoom App Marketplace](https://marketplace.zoom.us/).
2. Click **Developers**, then the **+** button, then **Build an app**.
3. Choose **Server-to-Server OAuth app** and create it.
4. In **App credentials**, copy the **Account ID**, **Client ID** and **Client Secret**.
5. In **Information**, fill in the description, the company name and the contact.
6. In **Scopes**, add the permissions you need. See the table below.
7. In **Activation**, activate the app.
8. Ask Zoom for a token with this command, using your own three values:

   ```bash
   curl -X POST https://zoom.us/oauth/token -u "CLIENT_ID:CLIENT_SECRET" -d grant_type=account_credentials -d account_id=ACCOUNT_ID
   ```

9. Copy the value of `access_token` into `accessToken`.

> ⚠️ **The token stops working after 1 hour.** Run the command again to get a new one.

> ⚠️ The token gives access to your Zoom account. Remove it before you export or share the workflow.

### Scopes

| To do this | Add this scope |
|---|---|
| List meetings | `meeting:read:list_meetings:admin` |
| Read a meeting | `meeting:read:meeting:admin` |
| Create a meeting | `meeting:write:meeting:admin` |
| Change a meeting | `meeting:update:meeting:admin` |
| Delete a meeting | `meeting:delete:meeting:admin` |
| Read an invitation | `meeting:read:invitation:admin` |
| Read a user | `user:read:user:admin` |
| List users | `user:read:list_users:admin` |
| List all recordings | `cloud_recording:read:list_account_recordings:admin` |
| List the recordings of a user | `cloud_recording:read:list_user_recordings:admin` |
| List webinars | `webinar:read:list_webinars:admin` |

If a scope is missing, the error message gives its name. After you add a scope, get a new token.

### Operations

| `operation` | What it does | Also needs |
|---|---|---|
| `listMeetings` (default) | Lists the meetings of a user | `userId` |
| `getMeeting` | Reads one meeting | `meetingId` |
| `createMeeting` | Creates a meeting | `userId`, `meetingData` |
| `updateMeeting` | Changes a meeting | `meetingId`, `meetingData` |
| `deleteMeeting` | Deletes a meeting | `meetingId` |
| `getMeetingInvitation` | Reads the invitation text of a meeting | `meetingId` |
| `getCurrentUser` | Reads the user of the token | — |
| `getUser` | Reads one user | `userId` |
| `listUsers` | Lists the users of the account | — |
| `createUser`, `updateUser`, `deleteUser` | Manage the users of the account | `userData`, `userId` or `deleteUserParams` |
| `listWebinars`, `getWebinar`, `createWebinar`, `updateWebinar`, `deleteWebinar` | Manage webinars | `userId` or `webinarId`, and `webinarData` |
| `listRecordings` | Lists the cloud recordings of the account | — |
| `getUserRecordings` | Lists the cloud recordings of a user | `userId` |
| `deleteRecording` | Deletes a cloud recording | `deleteRecordingParams` |

> ⚠️ `deleteMeeting` cannot be undone in the node. Zoom can also send an email to the host when a meeting is deleted.

> ⚠️ **Webinars need a paid Zoom webinar plan.** Without it, Zoom refuses the webinar operations.

> **Note:** These operations were not tested: creating, reading, changing and deleting webinars (paid plan), deleting a recording (no recording to delete), and creating, changing and deleting users (they change real accounts).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `accessToken` | `string` | ✅ Yes | — | Zoom access token |
| `operation` | `select` | ✅ Yes | `listMeetings` | What to do. See the table above |
| `userId` | `string` | See above | — | Email or ID of the user. Use `me` for the user of the token |
| `meetingId` | `string` | See above | — | ID of the meeting. `createMeeting` and `listMeetings` return it as `id` |
| `meetingData` | `object` | See above | — | Details of the meeting. See the table below |
| `meetingFilters` | `object` | ❌ No | — | For `listMeetings`: `type` (`scheduled`, `live` or `upcoming`), `page_size` (1 to 300), `next_page_token`, `from`, `to` |
| `userFilters` | `object` | ❌ No | — | For `listUsers`: `status` (`active`, `inactive` or `pending`), `page_size` (1 to 300), `role_id` |
| `recordingFilters` | `object` | ❌ No | — | For `listRecordings`: `from`, `to`, `page_size` (1 to 300), `trash`. Without dates, Zoom looks only at yesterday and today |
| `meetingOccurrenceId` | `string` | ❌ No | — | One date of a recurring meeting |

> ⚠️ When you change `operation`, the node can clear `userId`. Check it before you save.

The main fields of `meetingData`:

| Field | Type | Description |
|---|---|---|
| `topic` | `string` | Title of the meeting |
| `type` | `number` | `1` instant, `2` scheduled, `3` recurring with no fixed time, `8` recurring with a fixed time |
| `start_time` | `string` | Start, e.g. `2027-01-15T10:00:00Z` |
| `duration` | `number` | Length in minutes |
| `timezone` | `string` | Time zone, e.g. `Africa/Casablanca` |
| `password` | `string` | Passcode to join |
| `agenda` | `string` | Description |
| `settings` | `object` | Options such as `waiting_room`, `join_before_host` and `mute_upon_entry` |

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
| `success` | `object` | The answer from Zoom |
| `error` | `Error` | The token is not valid, a scope is missing, or the meeting does not exist |

### Output Structure

| Operation | Output |
|---|---|
| `listMeetings` | `meetings` (a list, empty when there are none), `total_records`, `page_size`, `next_page_token` |
| `getMeeting`, `createMeeting` | The meeting. See the table below |
| `getMeetingInvitation` | `invitation` (the full text, ready to send) |
| `updateMeeting` | `null`. This means the change worked |
| `deleteMeeting` | `success`: `true` |
| `getCurrentUser`, `getUser` | The user: `id`, `email`, `display_name`, `type`, `timezone`, `status` |
| `listUsers` | `users` (a list), `total_records` |
| `listRecordings`, `getUserRecordings` | `meetings` (a list of the recorded meetings), `from`, `to`, `total_records` |

The main fields of a meeting:

| Field | Description |
|---|---|
| `id` | Meeting ID, to use in `meetingId` |
| `topic` | Title |
| `start_time`, `duration`, `timezone` | When it starts and how long it lasts |
| `status` | `waiting` when the meeting has not started |
| `join_url` | Link for the guests |
| `start_url` | Private link for the host |
| `password` | Passcode |

> ⚠️ Anyone with `start_url` can start the meeting as the host. Send only `join_url` to your guests.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The token is left out of these examples.

### Example: Create a Meeting

```json
{
  "operation": "createMeeting",
  "userId": "me",
  "meetingData": {
    "topic": "Fusion Test",
    "type": 2,
    "start_time": "2027-01-15T10:00:00Z",
    "duration": 30
  }
}
```

**Output** (some fields are left out):

```json
{
  "id": 84366578912,
  "topic": "Fusion Test",
  "type": 2,
  "status": "waiting",
  "start_time": "2027-01-15T10:00:00Z",
  "duration": 30,
  "timezone": "Africa/Casablanca",
  "join_url": "https://us05web.zoom.us/j/84366578912?pwd=...",
  "start_url": "https://us05web.zoom.us/s/84366578912?zak=..."
}
```

Keep `id`: you need it to read, change or delete the meeting.

### Example: Change the Title

Only the fields you fill in are changed.

```json
{
  "operation": "updateMeeting",
  "meetingId": "84366578912",
  "meetingData": {
    "topic": "Fusion Test updated"
  }
}
```

The output is `null`. To see the change, read the meeting with `getMeeting`.

### Example: Get the Invitation

```json
{
  "operation": "getMeetingInvitation",
  "meetingId": "84366578912"
}
```

**Output** (the text is shortened):

```json
{
  "invitation": "Your Name is inviting you to a scheduled Zoom meeting.\r\n\r\nTopic: Fusion Test\r\nTime: Jan 15, 2027 10:00 AM Casablanca\r\n\r\nJoin Zoom Meeting\r\nhttps://us05web.zoom.us/j/84366578912?pwd=..."
}
```

Use `invitation` as the text of an email to your guests.

### Example: Delete a Meeting

```json
{
  "operation": "deleteMeeting",
  "meetingId": "84366578912"
}
```

**Output:**

```json
{
  "success": true
}
```

### Example: No Upcoming Meetings

`listMeetings` ends in `success` with an empty list:

```json
{
  "page_size": 30,
  "total_records": 0,
  "next_page_token": "",
  "meetings": []
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Zoom meetings
```

1. Open the **Zoom** node, paste your token into `accessToken`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** shows your upcoming meetings. The list is empty if you have none.

### Common Patterns

- **Send the meetings of the day:** Schedule Trigger → Zoom (`listMeetings`) → Gmail
- **Handle the meetings one by one:** Zoom (`listMeetings`) → Split Out (`meetings`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Invalid access token, does not contain scopes`

**Cause:** The app does not have the permission for this operation. The message gives the name of the missing scope.

**Solution:** Add the scope to your Zoom app, then get a new token.

#### `Zoom API error (400): Webinar plan is missing`

**Cause:** Your Zoom account has no webinar plan.

**Solution:** Add a webinar plan to your Zoom account, or use a meeting instead.

#### The list of recordings is empty

**Cause:** There are no cloud recordings in the period. Without dates, the period is only yesterday and today.

**Solution:** With `listRecordings`, set `from` and `to` in `recordingFilters`.

#### `Zoom API error (404): Meeting does not exist`

**Cause:** `meetingId` is wrong, or the meeting was deleted.

**Solution:** Run `listMeetings` and copy the `id` of the meeting.

#### `Zoom API error (401): Access token is expired.`

**Cause:** The token is older than 1 hour.

**Solution:** Get a new token. See [Get an Access Token](#get-an-access-token).

#### `updateMeeting` returns `null`

**Cause:** This is normal. Zoom sends no data back after a change.

**Solution:** Run `getMeeting` to see the new values.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Calendar](/docs/google-calendar) - Add the meeting to a calendar
- [Gmail](/docs/gmail) - Send the link to your guests
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times
- [Split Out](/docs/split-out) - Handle the meetings one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
