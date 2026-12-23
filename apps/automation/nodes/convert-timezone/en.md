---
node_id: "convert-timezone"
title: "Convert Timezone"
description: "Show a date and time in the local time of another time zone, such as Paris or Tokyo."
category: "Data Transformation (ETL)"
subcategory: "Date & Time"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - date
  - time
  - timezone
  - utc
  - convert
related_nodes:
  - now
  - parse-date
  - format-date
  - function
---

<!-- SECTION: header -->
# Convert Timezone

> **Category:** Data Transformation (ETL) | **Subcategory:** Date & Time | **Type:** Action Node

Show a date and time in the local time of another time zone. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a date and choose a time zone. It returns the same moment, written with the local time of that zone.

| Data | Target Timezone | Result |
|------|-----------------|--------|
| `2026-12-25T14:30:00Z` | `Europe/Paris` | `2026-12-25T15:30:00+01:00` |

When it is 14:30 in UTC, it is 15:30 in Paris. The end of the result, `+01:00`, says that Paris is one hour ahead of UTC.

### Key Features

- **38 time zones:** Africa, America, Asia, Australia, Europe and the Pacific
- **Summer time included:** The node uses the right hour for the date you give
- **Standard result:** ISO 8601 with the offset, which other nodes and services can read
- **Flexible source:** Type the date, choose it from an earlier step, or use the result of the previous step

### Use Cases

- Show a meeting time in the local time of each customer
- Write the local time of an order in a message or a report
- Check the local hour before you send a notification

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Convert Timezone** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Convert Timezone** node and type `2026-12-25T14:30:00Z` in **Data**.
3. Set **Target Timezone** to `Europe/Paris` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `2026-12-25T15:30:00+01:00`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The date to convert. Leave it empty to use the result of the previous step |
| Target Timezone | `targetTimezone` | `string` | ✅ Yes | — | The time zone of the result |

### Time Zones

| Region | Values |
|--------|--------|
| UTC | `UTC` |
| Africa | `Africa/Casablanca` |
| America | `America/New_York`, `America/Chicago`, `America/Denver`, `America/Los_Angeles`, `America/Phoenix`, `America/Anchorage` |
| Asia | `Asia/Dubai`, `Asia/Karachi`, `Asia/Kolkata`, `Asia/Dhaka`, `Asia/Almaty`, `Asia/Omsk`, `Asia/Bangkok`, `Asia/Singapore`, `Asia/Hong_Kong`, `Asia/Shanghai`, `Asia/Taipei`, `Asia/Tokyo`, `Asia/Seoul` |
| Australia | `Australia/Adelaide`, `Australia/Sydney`, `Australia/Melbourne` |
| Europe | `Europe/London`, `Europe/Paris`, `Europe/Berlin`, `Europe/Rome`, `Europe/Madrid`, `Europe/Amsterdam`, `Europe/Stockholm`, `Europe/Warsaw`, `Europe/Prague`, `Europe/Athens`, `Europe/Istanbul`, `Europe/Moscow` |
| Pacific | `Pacific/Honolulu`, `Pacific/Auckland` |

If your city is not in the list, choose a city that has the same time.

### Same Moment in Different Zones

These results are for the date `2026-12-25T14:30:00Z`:

| Target Timezone | Result |
|-----------------|--------|
| `UTC` | `2026-12-25T14:30:00+00:00` |
| `America/New_York` | `2026-12-25T09:30:00-05:00` |
| `Asia/Dubai` | `2026-12-25T18:30:00+04:00` |
| `Asia/Tokyo` | `2026-12-25T23:30:00+09:00` |
| `Pacific/Auckland` | `2026-12-26T03:30:00+13:00`, already the next day |

In summer, the hour can change. For `2026-07-01T14:30:00Z`, `Europe/Paris` gives `2026-07-01T16:30:00+02:00`.

### How to Write the Date

| You have | Example |
|----------|---------|
| A date and a time in UTC | `2026-12-25T14:30:00Z` or `2026-12-25 14:30` |
| A date and a time in another time zone | `2026-12-25T14:30:00+01:00` |
| A date with the day first | `25/12/2026 14:30` |
| A timestamp in milliseconds (13 digits) or in seconds (10 digits) | `1798209000000` or `1798209000` |

A date without a time zone is read in UTC. If your date is in another time zone, add its offset at the end, such as `+01:00`.

### Which Date Is Converted

| Previous step returns | Data | The node converts |
|-----------------------|------|-------------------|
| Anything except a list | Filled in | The date in **Data** |
| A date or a timestamp | Empty | That date |

For a date inside an object, see [Convert a Date from the Previous Step](#example-convert-a-date-from-the-previous-step). For a list, see [Convert Every Date in a List](#example-convert-every-date-in-a-list).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the date to convert when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The date in the chosen time zone |
| `error` | `Error` | There is no date, or the node cannot read it |

### Output Structure

The result is a text, not an object:

```json
"2026-12-25T15:30:00+01:00"
```

| Part | Meaning |
|------|---------|
| `2026-12-25` | The local date |
| `T` | Separates the date and the time |
| `15:30:00` | The local time |
| `+01:00` | The difference with UTC |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Convert a Date to New York Time

| Field | Value |
|-------|-------|
| Data | `2026-12-25T14:30:00Z` |
| Target Timezone | `America/New_York` |

Result: `2026-12-25T09:30:00-05:00`

---

### Example: Convert a Date from the Previous Step

The previous step returns this object, and the date is in `created_at`:

```json
{
  "id": 7,
  "created_at": "2026-12-25T14:30:00Z"
}
```

1. In **Convert Timezone**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `created_at`.
3. Set **Target Timezone** to `Asia/Tokyo`.

Result: `2026-12-25T23:30:00+09:00`

---

### Example: Get Only the Local Time

To write `15:30` in a message, add a **Function** node after **Convert Timezone**:

```javascript
return input.slice(11, 16);
```

For `2026-12-25T15:30:00+01:00`, the result is `15:30`. To get only the date, use `input.slice(0, 10)`.

---

### Example: Convert Every Date in a List

**Convert Timezone** works on one date. For a list such as `["2026-12-25T14:30:00Z", "2026-12-26T09:00:00Z"]`, use a **Function** node instead:

```javascript
return input.map((date) =>
  new Date(date).toLocaleString("sv-SE", { timeZone: "Europe/Paris" })
);
```

Result: `["2026-12-25 15:30:00", "2026-12-26 10:00:00"]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Convert a date to Paris time
```

Start the workflow, then click the **Manual Trigger**. The date appears in the **Log** node with the time in Paris.

### Common Patterns

- **Show the current time in a city:** Now → Convert Timezone
- **Tell a customer the local time:** Webhook → Convert Timezone → send an email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is one or more hours away from what I expect

**Cause:** Your date is in local time, but it does not say so, and the node reads it in UTC.

**Solution:** Add the offset at the end of the date. For 14:30 in Paris in winter, write `2026-12-25T14:30:00+01:00`.

#### The day has changed

**Cause:** It is already the next day, or still the day before, in the chosen time zone.

**Solution:** The result is correct. Nothing to change.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Timezone conversion failed: Invalid date string: …` | The text is not a date the node can read, or the day does not exist, such as `2026-02-30` | Write the date as shown in [How to Write the Date](#how-to-write-the-date) |
| `Timezone conversion failed: Invalid date input - expected Date, string, or number` | The previous step returned a list, or **Data** is empty and it returned an object, such as the **Manual Trigger** | Type a date, or follow [Convert a Date from the Previous Step](#example-convert-a-date-from-the-previous-step) |
| `Data is required for timezone conversion` | **Data** is empty and the previous step returned nothing | Type a date in **Data**, or check the previous step |
| `targetTimezone: Invalid enum value` | No time zone is chosen, or it is not in the list | Choose a value from [Time Zones](#time-zones) |
| `data: Invalid string` | An expression in **Data** points to a number | Add a **Function** node with `return input.timestamp;` before this node, and leave **Data** empty |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Now](/docs/now) - Get the current date and time
- [Parse Date](/docs/parse-date) - Read a date and change its format
- [Format Date](/docs/format-date) - Write a date in a format of your own
- [Function](/docs/function) - Change a date with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
