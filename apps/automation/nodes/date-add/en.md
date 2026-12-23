---
node_id: "date-add"
title: "Date Add"
description: "Add time to a date, or subtract time from it: years, months, days, hours, minutes or seconds."
category: "Data Transformation (ETL)"
subcategory: "Date & Time"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - date
  - time
  - add
  - subtract
  - deadline
related_nodes:
  - now
  - parse-date
  - convert-timezone
  - format-date
---

<!-- SECTION: header -->
# Date Add

> **Category:** Data Transformation (ETL) | **Subcategory:** Date & Time | **Type:** Action Node

Add time to a date, or subtract time from it. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a date, a number and a unit. It returns the new date.

| Data | Amount | Unit | Result |
|------|--------|------|--------|
| `2026-12-25T14:30:00Z` | `7` | `days` | `2027-01-01T14:30:00.000Z` |

### Key Features

- **Six units:** Years, months, days, hours, minutes and seconds
- **Add or subtract:** Use a negative number to go back in time
- **Real calendar:** Short months and leap years are taken into account
- **Flexible source:** Type the date, choose it from an earlier step, or use the result of the previous step

### Use Cases

- Calculate the due date of an invoice, 30 days after it was created
- Find the date to send a reminder, 2 hours before a meeting
- Get the start of a period, such as the last 7 days

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Date Add** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Date Add** node and type `2026-12-25T14:30:00Z` in **Data**.
3. Type `7` in **Amount**, set **Unit** to `days` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `2027-01-01T14:30:00.000Z`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The date to change. Leave it empty to use the result of the previous step |
| Amount | `amount` | `number` | ✅ Yes | — | How much time to add. Use a negative number to subtract |
| Unit | `unit` | `string` | ✅ Yes | — | The unit of **Amount** |

### Units

These results are for the date `2026-12-25T14:30:00Z`:

| Unit | Amount | Result | Amount | Result |
|------|--------|--------|--------|--------|
| `years` | `1` | `2027-12-25T14:30:00.000Z` | `-1` | `2025-12-25T14:30:00.000Z` |
| `months` | `1` | `2027-01-25T14:30:00.000Z` | `-1` | `2026-11-25T14:30:00.000Z` |
| `days` | `7` | `2027-01-01T14:30:00.000Z` | `-7` | `2026-12-18T14:30:00.000Z` |
| `hours` | `2` | `2026-12-25T16:30:00.000Z` | `-2` | `2026-12-25T12:30:00.000Z` |
| `minutes` | `45` | `2026-12-25T15:15:00.000Z` | `-45` | `2026-12-25T13:45:00.000Z` |
| `seconds` | `30` | `2026-12-25T14:30:30.000Z` | `-30` | `2026-12-25T14:29:30.000Z` |

Use whole numbers for `years` and `months`. For the other units, you can use a decimal number: `1.5` with `hours` adds one hour and 30 minutes.

For a week, use `7` with `days`.

### End of the Month

When the new month is shorter, the result is its last day:

| Data | Amount | Unit | Result |
|------|--------|------|--------|
| `2026-01-31` | `1` | `months` | `2026-02-28T00:00:00.000Z` |
| `2028-01-31` | `1` | `months` | `2028-02-29T00:00:00.000Z`, because 2028 is a leap year |
| `2028-02-29` | `1` | `years` | `2029-02-28T00:00:00.000Z` |

### How to Write the Date

| You have | Example |
|----------|---------|
| A date | `2026-12-25` or `25/12/2026` |
| A date and a time in UTC | `2026-12-25T14:30:00Z` or `2026-12-25 14:30` |
| A date and a time in another time zone | `2026-12-25T14:30:00+01:00` |
| A timestamp in milliseconds (13 digits) or in seconds (10 digits) | `1798209000000` or `1798209000` |

A date without a time zone is read in UTC, and a date without a time starts at `00:00`. The result is always in UTC.

### Which Date Is Used

| Previous step returns | Data | The node uses |
|-----------------------|------|---------------|
| Anything except a list | Filled in | The date in **Data** |
| A date or a timestamp | Empty | That date |

For a date inside an object, see [Calculate the Due Date of an Invoice](#example-calculate-the-due-date-of-an-invoice). For a list, see [Change Every Date in a List](#example-change-every-date-in-a-list).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the date to change when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The new date, in UTC |
| `error` | `Error` | There is no date, or the node cannot read it |

### Output Structure

The result is a text in ISO 8601 format, not an object:

```json
"2027-01-01T14:30:00.000Z"
```

To write it in another format, such as `01/01/2027`, place a **Parse Date** node after this one.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Calculate the Due Date of an Invoice

The previous step returns this invoice, to be paid within 30 days:

```json
{
  "id": 7,
  "created_at": "2026-12-25T14:30:00Z"
}
```

1. In **Date Add**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `created_at`.
3. Type `30` in **Amount** and set **Unit** to `days`.

Result: `2027-01-24T14:30:00.000Z`

---

### Example: Send a Reminder Before a Meeting

To find the time 2 hours before a meeting:

| Field | Value |
|-------|-------|
| Data | `2026-12-25T14:30:00Z` |
| Amount | `-2` |
| Unit | `hours` |

Result: `2026-12-25T12:30:00.000Z`

---

### Example: Get the Date of 7 Days Ago

1. Connect a **Now** node to **Date Add**. It returns the current date.
2. In **Date Add**, leave **Data** empty, type `-7` in **Amount** and set **Unit** to `days`.

The result is the same time, 7 days ago.

---

### Example: Add Days and Hours Together

To add 1 day and 2 hours, choose one of these ways:

- Use the smaller unit: `26` with `hours`.
- Use two **Date Add** nodes: the first adds `1` with `days`. In the second, leave **Data** empty and add `2` with `hours`.

For `2026-12-25T14:30:00Z`, the result is `2026-12-26T16:30:00.000Z`.

---

### Example: Change Every Date in a List

**Date Add** works on one date. For a list such as `["2026-12-25T14:30:00Z", "2026-12-26T09:00:00Z"]`, use a **Function** node instead. This code adds 7 days:

```javascript
const days = 7;
return input.map((date) =>
  new Date(new Date(date).getTime() + days * 24 * 60 * 60 * 1000).toISOString()
);
```

Result: `["2027-01-01T14:30:00.000Z", "2027-01-02T09:00:00.000Z"]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add 7 days to a date
```

Start the workflow, then click the **Manual Trigger**. The new date appears in the **Log** node.

### Common Patterns

- **Show a due date:** Date Add → Parse Date (`DD/MM/YYYY`) → send an email
- **Search the last 7 days:** Now → Date Add (`-7` `days`) → HTTP Request

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The hour is different from the one I typed

**Cause:** The result is in UTC, and your date is in another time zone.

**Solution:** To see the result in local time, place a **Convert Timezone** node after this one.

#### The day is not the same after adding a month

**Cause:** The new month does not have this day. For example, there is no 31 February.

**Solution:** The node uses the last day of the month. See [End of the Month](#end-of-the-month).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Date addition failed: Invalid date string: …` | The text is not a date the node can read, or the day does not exist, such as `2026-02-30` | Write the date as shown in [How to Write the Date](#how-to-write-the-date) |
| `Date addition failed: Invalid date input - expected Date, string, or number` | The previous step returned a list, or **Data** is empty and it returned an object, such as the **Manual Trigger** | Type a date, or choose the field that holds the date with **Expression** |
| `Date addition failed: Amount must be a whole number for months and years` | **Amount** is a decimal number | Use a whole number, or use `days` |
| `Data is required for date addition` | **Data** is empty and the previous step returned nothing | Type a date in **Data**, or check the previous step |
| `amount: Invalid number` | **Amount** is empty or is not a number | Type a number, such as `7` or `-7` |
| `unit: Invalid enum value` | No **Unit** is chosen | Choose a unit |
| `data: Invalid string` | An expression in **Data** points to a number | Add a **Function** node with `return input.timestamp;` before this node, and leave **Data** empty |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Now](/docs/now) - Get the current date and time
- [Parse Date](/docs/parse-date) - Read a date and change its format
- [Convert Timezone](/docs/convert-timezone) - Show a date in the local time of another zone
- [Format Date](/docs/format-date) - Write a date in a format of your own

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
