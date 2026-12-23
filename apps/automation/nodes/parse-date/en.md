---
node_id: "parse-date"
title: "Parse Date"
description: "Read a date written as text and return it in the format you choose."
category: "Data Transformation (ETL)"
subcategory: "Parsing & Serialization"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - date
  - parse
  - format
  - iso-8601
  - time
related_nodes:
  - format-date
  - trim
  - split
  - function
---

<!-- SECTION: header -->
# Parse Date

> **Category:** Data Transformation (ETL) | **Subcategory:** Parsing & Serialization | **Type:** Action Node

Read a date written as text and return it in the format you choose. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a date and choose an output format. It checks that it can read the date, then returns it as text in that format.

| Date Value | Output Format | Result |
|------------|---------------|--------|
| `2026-12-25T14:30:00Z` | `DD/MM/YYYY` | `25/12/2026` |

### Key Features

- **Six output formats:** ISO 8601, RFC 2822 and four common date formats
- **Many input formats:** Reads ISO dates, `25/12/2026`, `December 25, 2026`, timestamps, dates from email headers and more
- **Same result everywhere:** A date without a time zone is read in UTC
- **Flexible source:** Type the date, choose it from an earlier step, or use the result of the previous step
- **Clear errors:** A text that is not a date goes to the `error` output

### Use Cases

- Show a date from an API in a form that people can read
- Write every date in the same format before you save it to a database or a sheet
- Turn a timestamp into a date that people can read
- Check that a date typed in a form exists

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Parse Date** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Parse Date** node and type `2026-12-25T14:30:00Z` in **Date Value**.
3. Set **Output Format** to `DD/MM/YYYY` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `25/12/2026`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Date Value | `data` | `string` | ❌ No | — | The date to read. Leave it empty to use the result of the previous step |
| Output Format | `outputFormat` | `string` | ❌ No | `YYYY-MM-DD` | The format of the result |

### Output Formats

These results are for the date `2026-12-25T14:30:00Z`:

| Output Format | Result |
|---------------|--------|
| `ISO 8601` | `2026-12-25T14:30:00.000Z` |
| `RFC 2822` | `Fri, 25 Dec 2026 14:30:00 GMT` |
| `YYYY-MM-DD` | `2026-12-25` |
| `YYYY-MM-DD HH:mm:ss` | `2026-12-25 14:30:00` |
| `DD/MM/YYYY` | `25/12/2026` |
| `MM/DD/YYYY` | `12/25/2026` |

### How to Write the Date

| You have | Example | The node reads |
|----------|---------|----------------|
| A date | `2026-12-25` | 25 December 2026 |
| A date and a time | `2026-12-25 14:30` | 25 December 2026, 14:30 UTC |
| A date and a time in UTC | `2026-12-25T14:30:00Z` | 25 December 2026, 14:30 UTC |
| A date and a time in another time zone | `2026-12-25T14:30:00+01:00` | 25 December 2026, 13:30 UTC |
| A date with the day first | `25/12/2026` | 25 December 2026 |
| A date with the month first | `12/25/2026` | 25 December 2026 |
| A date with the month in English | `December 25, 2026` | 25 December 2026 |
| A date from an email header | `Fri, 25 Dec 2026 14:30:00 GMT` | 25 December 2026, 14:30 UTC |
| A timestamp in milliseconds (13 digits) | `1798209000000` | 25 December 2026, 14:30 UTC |
| A timestamp in seconds (10 digits) | `1798209000` | 25 December 2026, 14:30 UTC |

### Day First or Month First

In a date with `/`, the first number is the day: `05/03/2026` is 5 March 2026. When the second number is more than 12, it can only be the day, so `12/25/2026` is 25 December 2026.

If your dates always start with the month, see [Read Dates That Start with the Month](#example-read-dates-that-start-with-the-month).

### Time Zones

The result is always in UTC. A date without a time zone is read in UTC too. If your date is in another time zone, add its offset at the end, such as `+01:00`.

### Which Date Is Read

| Previous step returns | Date Value | The node reads |
|-----------------------|------------|----------------|
| Anything | Filled in | The date in **Date Value** |
| A text or a timestamp | Empty | That text or timestamp |

For a date inside an object, see [Read a Date from the Previous Step](#example-read-a-date-from-the-previous-step).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the date to read when **Date Value** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The date in the chosen format |
| `error` | `Error` | There is no date, or the text is not a date the node can read |

### Output Structure

The result is a text, not an object:

```json
"25/12/2026"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Change the Format of a Date

| Field | Value |
|-------|-------|
| Date Value | `25/12/2026` |
| Output Format | `YYYY-MM-DD` |

Result: `2026-12-25`

---

### Example: Read a Date from the Previous Step

The previous step returns this object, and the date is in `created_at`:

```json
{
  "id": 7,
  "created_at": "2026-12-25T14:30:00Z"
}
```

1. In **Parse Date**, click **Expression** next to **Date Value**.
2. Under `outputs`, open the previous step, then `success`, and choose `created_at`.
3. Set **Output Format** to `DD/MM/YYYY`.

Result: `25/12/2026`

---

### Example: Read Dates That Start with the Month

The previous step returns `05/03/2026`, which means May 3, 2026.

1. Add a **Function** node before **Parse Date** to put the year first:

```javascript
const [month, day, year] = input.split("/");
return `${year}-${month}-${day}`;
```

2. In **Parse Date**, leave **Date Value** empty and choose the **Output Format**.

Result with `YYYY-MM-DD`: `2026-05-03`

---

### Example: Read a Timestamp

| Field | Value |
|-------|-------|
| Date Value | `1798209000000` |
| Output Format | `YYYY-MM-DD HH:mm:ss` |

Result: `2026-12-25 14:30:00`

When the timestamp is inside an object of the previous step, such as `{"timestamp": 1798209000000}`:

1. Add a **Function** node before **Parse Date** with this code:

```javascript
return input.timestamp;
```

2. In **Parse Date**, leave **Date Value** empty.

---

### Example: Change Every Date in a List

**Parse Date** reads one date. For a list such as `["2026-12-25T14:30:00Z", "2026-12-26T09:00:00Z"]`, use a **Function** node instead:

```javascript
return input.map((date) => new Date(date).toISOString().slice(0, 10));
```

Result: `["2026-12-25", "2026-12-26"]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Change the format of a date
```

Start the workflow, then click the **Manual Trigger**. The date appears in the **Log** node in its new format.

### Common Patterns

- **Check a date typed by a user:** connect the `success` output to the next step, and the `error` output to a step that asks for the date again
- **Clean API data:** HTTP Request → Parse Date → save to a database or a sheet

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The day and the month are swapped

**Cause:** The date starts with the month, such as `05/03/2026` for May 3, and the first number was read as the day.

**Solution:** Follow [Read Dates That Start with the Month](#example-read-dates-that-start-with-the-month).

#### The hour or the day is different from the date you gave

**Cause:** The result is in UTC, and your date is in another time zone.

**Solution:** Add the offset of your time zone at the end of the date, such as `+01:00`. See [Time Zones](#time-zones).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Date parsing failed: invalid date "…"` | The text between the quotes is not a date the node can read, or the day does not exist, such as `2026-02-30` | Check the day and the month, and write the date in one of the forms of [How to Write the Date](#how-to-write-the-date) |
| `Date parsing failed: invalid date "[object Object]"` | **Date Value** is empty and the previous step returned an object, for example the **Manual Trigger** | Type a date, or follow [Read a Date from the Previous Step](#example-read-a-date-from-the-previous-step) |
| `data: Invalid string` | An expression in **Date Value** points to a number | Follow [Read a Timestamp](#example-read-a-timestamp) |
| `Date value is required` | **Date Value** is empty and the previous step returned nothing | Type a date, or check the previous step |
| `Date value cannot be empty` | The date is an empty text or only spaces | Type a date, or check the previous step |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Format Date](/docs/format-date) - Write a date in a format of your own
- [Trim](/docs/trim) - Remove the spaces around a text
- [Split](/docs/split) - Split a text into a list
- [Function](/docs/function) - Prepare a date with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
