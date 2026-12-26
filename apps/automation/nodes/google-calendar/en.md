---
node_id: "google-calendar"
title: "Google Calendar"
description: "Create, read, change and delete the events and the calendars of Google Calendar."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-calendar
  - events
  - meetings
  - schedule
related_nodes:
  - schedule-trigger
  - gmail
  - slack-action
  - function
---

<!-- SECTION: header -->
# Google Calendar

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Work with the events and the calendars of [Google Calendar](https://calendar.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each node does one operation: list the events, create an event, find the free times, and so on.

### How the Node Works

1. The node signs in to Google with your keys. With a refresh token, it gets a new access token at each run.
2. It reads **Operation**, then the fields of this operation, such as **CalendarId** and **EventData**.
3. It calls the Google Calendar API once.
4. The node gives the answer of Google on the `success` output: the event, the list of events, the calendar or the free and busy times.
5. When Google refuses, for example because the event does not exist, the reason goes to the `error` output.

### Key Features

- **Events:** List, search, read, create, change, move and delete them
- **Full events:** Guests, reminders, repetition, color and full days
- **Calendars:** Create, change and delete them, and choose which ones to show
- **Free times:** Know when a person or a room is busy

### Use Cases

- Create an event when a customer books an appointment
- Send the meetings of the day to the team each morning
- Check that a time is free before you book it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Google Calendar** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Google Calendar** node. Fill in **ClientId**, **ClientSecret** and **RefreshToken**. In **Operation**, keep `listEvents`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your events.

### Get Your Google Keys

1. In the [Google Cloud Console](https://console.cloud.google.com), choose or create a project. In **APIs & Services → Library**, turn on **Google Calendar API**.
2. Set up the **OAuth consent screen**. While its status is `Testing`, add your own Google address to the test users.
3. In **APIs & Services → Credentials**, create an **OAuth client ID** of type **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the client ID and the client secret.
4. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear icon, turn on **Use your own OAuth credentials**, and paste the client ID and the client secret.
5. In **Step 1**, type the scope `https://www.googleapis.com/auth/calendar`, click **Authorize APIs** and sign in with your Google account. In **Step 2**, click **Exchange authorization code for tokens**, then copy the **Refresh token**.

While the consent screen is in `Testing`, a refresh token stops working after 7 days. Publish the app to keep it longer.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ClientId | `clientId` | `string` | ✅ Yes | — | The OAuth client ID |
| ClientSecret | `clientSecret` | `string` | ✅ Yes | — | The OAuth client secret |
| RedirectUri | `redirectUri` | `string` | ❌ No | — | Leave it empty |
| RefreshToken | `refreshToken` | `string` | ✅ Yes | — | The refresh token of your Google account |
| AccessToken | `accessToken` | `string` | ❌ No | — | Not needed with a refresh token |
| Operation | `operation` | `string` | ✅ Yes | `listEvents` | What to do: see the tables below |
| CalendarId | `calendarId` | `string` | ❌ No | `primary` | The calendar. `primary` is your main calendar |

To find the ID of another calendar, use `listCalendars`, or open the settings of this calendar in Google Calendar, under **Integrate calendar**.

### Event Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listEvents` | List or search the events | **EventFilters** (optional) |
| `getEvent` | Read an event | **EventId** |
| `createEvent` | Create an event | **EventData** |
| `updateEvent` | Change an event | **EventId**, and the fields to change in **EventData** |
| `deleteEvent` | Delete an event | **EventId** |
| `moveEvent` | Move an event to another calendar | **EventId**, **DestinationCalendarId** |
| `quickAddEvent` | Create an event from a sentence | **QuickAddText** |
| `importEvent` | Copy an event of another calendar service | **EventData**, with **ICalUID** |
| `queryFreebusy` | Find when calendars are busy | **FreebusyData** |

### Calendar Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listCalendars`, `listCalendarList` | List your calendars | — |
| `getCalendar` | Read a calendar | **CalendarId** |
| `createCalendar` | Create a calendar | **CalendarData** |
| `updateCalendar` | Change a calendar | **CalendarId**, **CalendarData** |
| `deleteCalendar` | Delete a calendar that you created | **CalendarId** |
| `clearCalendar` | Delete **all** the events of your main calendar | **CalendarId**: `primary` |
| `getCalendarList` | Read how a calendar is shown in your list | **CalendarListId** |
| `insertCalendarList` | Add an existing calendar to your list | **CalendarId** |
| `updateCalendarList` | Change the color or the name in your list | **CalendarListId**, **CalendarListData** |
| `deleteCalendarList` | Remove a calendar from your list, without deleting it | **CalendarListId** |

### Create and Update an Event

These fields are in **EventData**.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Summary | `summary` | `string` | To create | — | The title |
| Description | `description` | `string` | ❌ No | — | The details |
| Location | `location` | `string` | ❌ No | — | The place |
| StartDateTime | `startDateTime` | `string` | To create, or **StartDate** | — | The start: `2027-01-05T10:00:00` |
| EndDateTime | `endDateTime` | `string` | With **StartDateTime** | — | The end: `2027-01-05T11:00:00` |
| StartDate | `startDate` | `string` | For a full day | — | The first day: `2027-01-05` |
| EndDate | `endDate` | `string` | With **StartDate** | — | The day **after** the last day: `2027-01-06` |
| TimeZone | `timeZone` | `string` | ❌ No | `UTC` | The time zone of the start and the end: `Africa/Casablanca` |
| Attendees | `attendees` | `string` | ❌ No | — | The emails of the guests, separated by commas |
| Recurrence | `recurrence` | `array` | ❌ No | — | The repetition: `RRULE:FREQ=WEEKLY;COUNT=10` |
| Reminders | `reminders` | `object` | ❌ No | — | Your own reminders: see the examples |
| ColorId | `colorId` | `string` | ❌ No | — | A color, from `1` to `11` |
| Visibility | `visibility` | `string` | ❌ No | — | `default`, `public`, `private` or `confidential` |
| Transparency | `transparency` | `string` | ❌ No | — | `opaque` shows you as busy, `transparent` as free |
| ICalUID | `iCalUID` | `string` | For `importEvent` | — | The unique ID of the event in the other service |

To change the time of an event, fill in both the start and the end. To change the guests, type the full list: it replaces the old one.

### List Events

These fields are in **EventFilters**.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| TimeMin | `timeMin` | `string` | ❌ No | — | Only the events that end after this time: `2027-01-05T00:00:00Z` |
| TimeMax | `timeMax` | `string` | ❌ No | — | Only the events that start before this time: `2027-01-06T00:00:00Z` |
| MaxResults | `maxResults` | `number` | ❌ No | — | The number of events, from 1 to 2500. Google returns 250 when it is empty |
| Q | `q` | `string` | ❌ No | — | Words to search in the title, the details, the place and the guests |
| SingleEvents | `singleEvents` | `boolean` | ❌ No | — | Turn it on to get each date of a repeated event |
| OrderBy | `orderBy` | `string` | ❌ No | — | `startTime` (only with **SingleEvents** on) or `updated` |
| ShowDeleted | `showDeleted` | `boolean` | ❌ No | — | Turn it on to also get the deleted events |
| TimeZone | `timeZone` | `string` | ❌ No | — | The time zone of the times in the result |

**TimeMin** and **TimeMax** need `Z` (UTC) or an offset such as `+01:00` at the end.

### Free and Busy Times

These fields are in **FreebusyData**.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| TimeMin | `timeMin` | `string` | ✅ Yes | — | The start: `2027-01-05T08:00:00Z` |
| TimeMax | `timeMax` | `string` | ✅ Yes | — | The end: `2027-01-05T18:00:00Z` |
| TimeZone | `timeZone` | `string` | ❌ No | — | The time zone of the times in the result |
| CalendarIds | `calendarIds` | `string` | ❌ No | — | The calendars, separated by commas. When it is empty, the node uses **CalendarId** |
| GroupExpansionMax | `groupExpansionMax` | `number` | ❌ No | — | The number of people to read in a group, 100 at most |
| CalendarExpansionMax | `calendarExpansionMax` | `number` | ❌ No | — | The number of calendars to read, 50 at most |

### Other Fields

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| EventId | `eventId` | `string` | See the operations | — | The `id` of the event |
| QuickAddText | `quickAddText` | `string` | For `quickAddEvent` | — | A sentence in English: `Dentist on June 3rd 10am-10:25am` |
| DestinationCalendarId | `destinationCalendarId` | `string` | For `moveEvent` | — | The new calendar |
| CalendarListId | `calendarListId` | `string` | See the operations | — | The ID of a calendar of your list |

**CalendarData** has **Summary** (the name), **Description**, **Location** and **TimeZone**.

**CalendarListData** has **SummaryOverride** (your own name for the calendar), **ColorId**, **BackgroundColor** and **ForegroundColor** (`#0088aa`), **Hidden** and **Selected**.

### Find the IDs

| ID | Where to find it |
|----|------------------|
| **CalendarId** | `primary` is your main calendar. For another calendar, open [Google Calendar](https://calendar.google.com), then **Settings** → the calendar → **Integrate calendar**: copy **Calendar ID** |
| **EventId** | The `id` in the result of `listEvents`, `createEvent` or `quickAddEvent` |

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, to change an event created by a previous node: `outputs.Google Calendar.success.id` in **EventId**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The node uses the values of the fields. To use a value of a previous step in a field, see [Use a Value from a Previous Step](#use-a-value-from-a-previous-step) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google Calendar |
| `error` | `Error` | A field is missing, or Google refused the request |

### Output Structure

**`listEvents`:** the events are in `items`.

```json
{
  "kind": "calendar#events",
  "summary": "sara@example.com",
  "timeZone": "Africa/Casablanca",
  "items": [
    {
      "id": "7g5n2k8c1q",
      "status": "confirmed",
      "htmlLink": "https://www.google.com/calendar/event?eid=...",
      "summary": "Sales meeting",
      "location": "Room 2",
      "start": { "dateTime": "2027-01-05T10:00:00+01:00", "timeZone": "Africa/Casablanca" },
      "end": { "dateTime": "2027-01-05T11:00:00+01:00", "timeZone": "Africa/Casablanca" },
      "attendees": [{ "email": "omar@example.com", "responseStatus": "needsAction" }]
    }
  ]
}
```

An event of a full day has `start.date` and `end.date` instead of `dateTime`.

**`getEvent`, `createEvent`, `updateEvent`, `moveEvent`, `quickAddEvent` and `importEvent`:** one event, with the same fields.

**`queryFreebusy`:** the busy times of each calendar.

```json
{
  "kind": "calendar#freeBusy",
  "timeMin": "2027-01-05T08:00:00.000Z",
  "timeMax": "2027-01-05T18:00:00.000Z",
  "calendars": {
    "primary": {
      "busy": [{ "start": "2027-01-05T09:00:00Z", "end": "2027-01-05T10:00:00Z" }]
    }
  }
}
```

**`listCalendars` and `listCalendarList`:** the calendars are in `items`, with their `id` and `summary`.

**The operations that delete, and `clearCalendar`:** `{ "success": true }`

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Meeting

| Field | Value |
|-------|-------|
| Operation | `createEvent` |
| EventData → Summary | `Sales meeting` |
| EventData → StartDateTime | `2027-01-05T10:00:00` |
| EventData → EndDateTime | `2027-01-05T11:00:00` |
| EventData → TimeZone | `Africa/Casablanca` |
| EventData → Attendees | `sara@example.com, omar@example.com` |

---

### Example: List the Events of a Day

| Field | Value |
|-------|-------|
| Operation | `listEvents` |
| EventFilters → TimeMin | `2027-01-05T00:00:00Z` |
| EventFilters → TimeMax | `2027-01-06T00:00:00Z` |
| EventFilters → SingleEvents | On |
| EventFilters → OrderBy | `startTime` |

For the events of today, prepare the two times in a **Function** node, and use them with **Expression**:

```javascript
const start = new Date();
start.setUTCHours(0, 0, 0, 0);
const end = new Date(start.getTime() + 24 * 60 * 60 * 1000);
return { timeMin: start.toISOString(), timeMax: end.toISOString() };
```

---

### Example: Add Two Reminders

In **EventData → Reminders**, turn off **UseDefault**, and type this in **Overrides**:

```json
[
  { "method": "email", "minutes": 1440 },
  { "method": "popup", "minutes": 10 }
]
```

The first is an email one day before, the second a notification 10 minutes before.

---

### Example: Repeat an Event

| Recurrence | Result |
|------------|--------|
| `RRULE:FREQ=DAILY;COUNT=5` | 5 days |
| `RRULE:FREQ=WEEKLY;BYDAY=MO,WE` | Each Monday and Wednesday |
| `RRULE:FREQ=MONTHLY;UNTIL=20271231T000000Z` | Each month until the end of 2027 |

---

### Example: Check That a Time Is Free

| Field | Value |
|-------|-------|
| Operation | `queryFreebusy` |
| FreebusyData → TimeMin | `2027-01-05T10:00:00Z` |
| FreebusyData → TimeMax | `2027-01-05T11:00:00Z` |

Then add a **Function** node:

```javascript
return { free: input.calendars.primary.busy.length === 0 };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a meeting in Google Calendar
```

Fill in your own keys, then start the workflow and click the **Manual Trigger**. The first **Function** node prepares a meeting for tomorrow at 10:00, **Google Calendar** creates it, the second **Function** node keeps its title, its start and its link, and the **Log** node shows them.

### Common Patterns

- **Booking:** Webhook → Google Calendar (`queryFreebusy`) → If-Else → Google Calendar (`createEvent`)
- **Meetings of the day:** Schedule Trigger → Function → Google Calendar (`listEvents`) → Slack

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The event is at the wrong hour

**Cause:** **TimeZone** is `UTC` by default.

**Solution:** Set it to your own time zone: `Africa/Casablanca`.

#### The guests do not receive an email

**Cause:** By default, Google sends an email only to the guests who do not use Google Calendar. The others see the event in their calendar.

**Solution:** Add a **Gmail** node to send your own invitation.

#### A full day event stops one day too early

**Cause:** **EndDate** is the day after the last day.

**Solution:** For an event on January 5 and 6, type `2027-01-07`.

#### The time of an event does not change

**Cause:** Only the start or only the end is filled in.

**Solution:** Fill in both.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Calendar operation failed` | The request was refused | Read the end of the message, and find it in this table |
| `Summary is required for creating an event` | The title is empty | Fill in **Summary** |
| `Either (startDate/endDate) or (startDateTime/endDateTime) is required` | The start or the end is empty | Fill in both |
| `Event ID and Calendar ID are required` | **EventId** or **CalendarId** is empty | Fill them in |
| `Event ID, Calendar ID, and Destination Calendar ID are required` | A field of `moveEvent` is empty | Fill in the three |
| `iCalUID is required for importing an event` | **ICalUID** is empty | Fill it in |
| `Calendar list ID is required` | **CalendarListId** is empty | Fill it in |
| `timeMin and timeMax are required for freebusy query` | The period is empty in **FreebusyData** | Fill in both |
| `invalid_client` | **ClientId** or **ClientSecret** is wrong | Copy them again from the Google Cloud Console |
| `invalid_grant` | The refresh token is expired or was made with another client | Create a new refresh token |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Schedule Trigger](/docs/schedule-trigger) - Start a workflow at a fixed time
- [Gmail](/docs/gmail) - Send an email
- [Slack](/docs/slack-action) - Send a message to the team
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
