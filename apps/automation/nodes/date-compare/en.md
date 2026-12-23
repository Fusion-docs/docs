---
node_id: "date-compare"
title: "Date Compare"
description: "Check whether a date is before, after or equal to another date, or inside a period."
category: "Data Transformation (ETL)"
subcategory: "Date & Time"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - date
  - compare
  - deadline
  - period
  - time
related_nodes:
  - date-start-of
  - date-add
  - if-else
  - parse-date
---

<!-- SECTION: header -->
# Date Compare

> **Category:** Data Transformation (ETL) | **Subcategory:** Date & Time | **Type:** Action Node

Compare dates and get `true` or `false`. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node answers one question about your dates:

| Operation | Question |
|-----------|----------|
| `before` | Is the first date before the second one? |
| `after` | Is the first date after the second one? |
| `same` | Are the two dates the same moment? |
| `between` | Is the date inside a period? |

For example, `2026-01-15` is `before` `2026-02-01`, so `result` is `true`.

### Key Features

- **Four comparisons:** Before, after, same moment and inside a period
- **Several formats:** ISO dates, `DD/MM/YYYY` and timestamps
- **Time zones included:** `14:30` in UTC and `15:30` in Paris are the same moment in winter

### Use Cases

- Find the invoices that are late
- Accept an order only during a promotion
- Check that an end date is after its start date

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Date Compare** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Date Compare** node. Type `2026-01-15` in **Date1** and `2026-02-01` in **Date2**.
3. Choose `before` in **Operation** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `result` is `true`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Date1 | `date1` | `string` | ✅ Yes | — | The date to check |
| Date2 | `date2` | `string` | For `before`, `after`, `same` | — | The date to compare with |
| Start Date | `startDate` | `string` | For `between` | — | The start of the period |
| End Date | `endDate` | `string` | For `between` | — | The end of the period |
| Operation | `operation` | `string` | ✅ Yes | — | `before`, `after`, `same` or `between` |

An empty date is read from the previous step, if it returns an object with the same name: `date1`, `date2`, `startDate` or `endDate`.

### Date Formats

| Format | Example |
|--------|---------|
| Day | `2026-12-25` |
| Date and time in UTC | `2026-12-25T14:30:00Z` |
| Date and time with a time zone | `2026-12-25T15:30:00+01:00` |
| Day, month, year | `25/12/2026` |
| Timestamp, in seconds or milliseconds | `1798209000`, `1798209000000` |

A date without an hour is midnight. A date without a time zone is read in UTC.

### How the Hour Counts

The node compares exact moments, not only days:

- `same` is `false` for `2026-01-15` and `2026-01-15T14:30:00Z`, because the first one is midnight.
- `between` includes the two limits. With `2026-01-31` in **End Date**, the period stops on 31 January at midnight. To include the whole day, type `2026-01-31T23:59:59Z`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It also gives the dates that are empty in the form |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer and the dates used |
| `error` | `Error` | A date is missing or cannot be read |

### Output Structure

```json
{
  "result": true,
  "date1": "2026-01-15T00:00:00.000Z",
  "date2": "2026-02-01T00:00:00.000Z"
}
```

| Field | Description |
|-------|-------------|
| `result` | `true` or `false` |
| `date1`, `date2` | The dates, in UTC |
| `startDate`, `endDate` | The limits of the period. Only for `between`, where `date2` is not there |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Check a Period

| Field | Value |
|-------|-------|
| Date1 | `2026-01-15` |
| Start Date | `2026-01-01` |
| End Date | `2026-01-31` |
| Operation | `between` |

Result:

```json
{
  "result": true,
  "date1": "2026-01-15T00:00:00.000Z",
  "startDate": "2026-01-01T00:00:00.000Z",
  "endDate": "2026-01-31T00:00:00.000Z"
}
```

---

### Example: Use a Date from the Previous Step

The previous step returns this object:

```json
{ "id": 7, "due": "2026-01-15" }
```

1. In **Date Compare**, click **Expression** next to **Date1**.
2. Under `outputs`, open the previous step, then `success`, and choose `due`.
3. Type `2026-02-01` in **Date2** and choose `before` in **Operation**.

`result` is `true`.

---

### Example: Check Two Dates of the Same Object

The previous step returns this object:

```json
{ "date1": "2026-01-15", "date2": "2026-02-01" }
```

Leave the dates empty and choose `before` in **Operation**. The node finds `date1` and `date2` by their names, and `result` is `true`.

---

### Example: Check Whether Two Dates Are on the Same Day

1. Add a **Date Start Of** node for each date, with `day` in **Unit**.
2. In **Date Compare**, use **Expression** to choose the two results in **Date1** and **Date2**.
3. Choose `same` in **Operation**.

For `2026-01-15T08:00:00Z` and `2026-01-15T14:30:00Z`, `result` is `true`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check whether a date is before another
```

Start the workflow, then click the **Manual Trigger**. The answer appears in the **Log** node, in `result`.

### Common Patterns

- **Late invoices:** get the invoice → Date Compare (`before` today) → If-Else → send a reminder
- **Seven days to answer:** Date Add (`7` `days`) → Date Compare

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `same` returns `false` for the same day

**Cause:** The hours are different.

**Solution:** Use **Date Start Of** with `day` on the two dates before.

#### The last day of the period is not included

**Cause:** The end date has no hour, so the period stops at midnight.

**Solution:** Add the hour in **End Date**: `2026-01-31T23:59:59Z`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Date comparison failed: date1 is required for date comparison` | **Date1** is empty and the previous step has no `date1` | Type a date or choose one with **Expression** |
| `Date comparison failed: date2 is required for date comparison` | **Date2** is empty and the previous step has no `date2` | Type a date or choose one with **Expression** |
| `Date comparison failed: startDate is required for 'between' operation` | **Start Date** is empty | Type the start of the period |
| `Date comparison failed: endDate is required for 'between' operation` | **End Date** is empty | Type the end of the period |
| `Date comparison failed: Invalid date1: invalid date string "2026-02-30"` | The day does not exist, or the format is not known. The message gives the name of the field | Use one of the formats above |
| `operation: Invalid enum value` | **Operation** is empty | Choose an operation |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Date Start Of](/docs/date-start-of) - Remove the hour before you compare two days
- [Date Add](/docs/date-add) - Calculate a deadline
- [If-Else](/docs/if-else) - Continue only when the answer is yes
- [Parse Date](/docs/parse-date) - Change the format of a date

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
