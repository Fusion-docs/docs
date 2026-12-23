---
node_id: "date-end-of"
title: "Date End Of"
description: "Get the last moment of the day, week, month or year of a date."
category: "Data Transformation (ETL)"
subcategory: "Date & Time"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - date
  - time
  - end
  - period
  - month
related_nodes:
  - now
  - date-start-of
  - date-add
  - parse-date
---

<!-- SECTION: header -->
# Date End Of

> **Category:** Data Transformation (ETL) | **Subcategory:** Date & Time | **Type:** Action Node

Get the last moment of the day, week, month or year of a date. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a date and a unit. It goes to the end of that period and returns its last moment.

| Data | Unit | Result |
|------|------|--------|
| `2026-12-23T14:30:00Z` | `month` | `2026-12-31T23:59:59.999Z` |

### Key Features

- **Four periods:** Day, week, month and year
- **Exact end:** The time of the result is always `23:59:59.999`
- **Real calendar:** Months of 28, 29, 30 and 31 days are taken into account
- **Flexible source:** Type the date, choose it from an earlier step, or use the result of the previous step

### Use Cases

- Set the end of a period in a report or a search
- Find the last day of the month to send an invoice
- Set a deadline at the end of the day

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Date End Of** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Date End Of** node and type `2026-12-23T14:30:00Z` in **Data**.
3. Set **Unit** to `month` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `2026-12-31T23:59:59.999Z`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The date to use. Leave it empty to use the result of the previous step |
| Unit | `unit` | `string` | ✅ Yes | — | The period: `day`, `week`, `month` or `year` |

### Units

These results are for Wednesday 23 December 2026 at 14:30, written `2026-12-23T14:30:00Z`:

| Unit | Result | Meaning |
|------|--------|---------|
| `day` | `2026-12-23T23:59:59.999Z` | The end of the same day |
| `week` | `2026-12-26T23:59:59.999Z` | The end of Saturday |
| `month` | `2026-12-31T23:59:59.999Z` | The end of the last day of the month |
| `year` | `2026-12-31T23:59:59.999Z` | The end of 31 December |

The week starts on Sunday and ends on Saturday. If your week ends on Sunday, see [End the Week on Sunday](#example-end-the-week-on-sunday).

### Last Day of the Month

| Data | Unit | Result |
|------|------|--------|
| `2026-02-10` | `month` | `2026-02-28T23:59:59.999Z` |
| `2028-02-10` | `month` | `2028-02-29T23:59:59.999Z`, because 2028 is a leap year |
| `2026-04-15` | `month` | `2026-04-30T23:59:59.999Z` |

### How to Write the Date

| You have | Example |
|----------|---------|
| A date | `2026-12-23` or `23/12/2026` |
| A date and a time in UTC | `2026-12-23T14:30:00Z` or `2026-12-23 14:30` |
| A date and a time in another time zone | `2026-12-23T14:30:00+01:00` |
| A timestamp in milliseconds (13 digits) or in seconds (10 digits) | `1798209000000` or `1798209000` |

A date without a time zone is read in UTC. The end of the period is also calculated in UTC.

### Which Date Is Used

| Previous step returns | Data | The node uses |
|-----------------------|------|---------------|
| Anything except a list | Filled in | The date in **Data** |
| A date or a timestamp | Empty | That date |

For a date inside an object, see [Use a Date from the Previous Step](#example-use-a-date-from-the-previous-step). For a list, see [Change Every Date in a List](#example-change-every-date-in-a-list).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the date to use when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The end of the period, in UTC |
| `error` | `Error` | There is no date, or the node cannot read it |

### Output Structure

The result is a text in ISO 8601 format, not an object:

```json
"2026-12-31T23:59:59.999Z"
```

To write it in another format, such as `31/12/2026`, place a **Parse Date** node after this one.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get the First and Last Moment of the Current Month

1. Connect a **Now** node to a **Date Start Of** node and to a **Date End Of** node.
2. In both nodes, leave **Data** empty and set **Unit** to `month`.

On 23 December 2026, the results are:

| Node | Result |
|------|--------|
| Date Start Of | `2026-12-01T00:00:00.000Z` |
| Date End Of | `2026-12-31T23:59:59.999Z` |

---

### Example: Use a Date from the Previous Step

The previous step returns this object, and the date is in `created_at`:

```json
{
  "id": 7,
  "created_at": "2026-12-23T14:30:00Z"
}
```

1. In **Date End Of**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `created_at`.
3. Set **Unit** to `day`.

Result: `2026-12-23T23:59:59.999Z`

---

### Example: Get the End of Last Month

1. Add a **Date Add** node with your date in **Data**, `-1` in **Amount** and `months` in **Unit**.
2. After it, add a **Date End Of** node with **Unit** set to `month`. Leave its **Data** empty.

For `2026-12-23T14:30:00Z`, the result is `2026-11-30T23:59:59.999Z`.

---

### Example: End the Week on Sunday

Use three nodes in this order. Leave **Data** empty in the last two:

1. **Date Add** with your date in **Data**, `-1` in **Amount** and `days` in **Unit**
2. **Date End Of** with **Unit** set to `week`
3. **Date Add** with `1` in **Amount** and `days` in **Unit**

For `2026-12-23T14:30:00Z`, the result is Sunday `2026-12-27T23:59:59.999Z`.

---

### Example: Change Every Date in a List

**Date End Of** works on one date. For a list such as `["2026-12-23T14:30:00Z", "2026-11-05T09:00:00Z"]`, use a **Function** node instead. This code gives the end of each month:

```javascript
return input.map((value) => {
  const date = new Date(value);
  const nextMonth = Date.UTC(date.getUTCFullYear(), date.getUTCMonth() + 1, 1);
  return new Date(nextMonth - 1).toISOString();
});
```

Result: `["2026-12-31T23:59:59.999Z", "2026-11-30T23:59:59.999Z"]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the end of the month
```

Start the workflow, then click the **Manual Trigger**. The last moment of the month appears in the **Log** node.

### Common Patterns

- **Show the last day of the month:** Now → Date End Of (`month`) → Parse Date (`DD/MM/YYYY`)
- **Set a deadline in 7 days:** Now → Date Add (`7` `days`) → Date End Of (`day`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is the day before

**Cause:** The date has an offset, and in UTC it is still the day before. For example, `2026-12-23T00:30:00+01:00` is 22 December at 23:30 in UTC.

**Solution:** To keep the local day, give the node only the date, such as `2026-12-23`.

#### The week ends on Saturday, not on Sunday

**Cause:** In this node, Saturday is the last day of the week.

**Solution:** Follow [End the Week on Sunday](#example-end-the-week-on-sunday).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Date end of operation failed: Invalid date string: …` | The text is not a date the node can read, or the day does not exist, such as `2026-02-30` | Write the date as shown in [How to Write the Date](#how-to-write-the-date) |
| `Date end of operation failed: Invalid date input - expected Date, string, or number` | The previous step returned a list, or **Data** is empty and it returned an object, such as the **Manual Trigger** | Type a date, or follow [Use a Date from the Previous Step](#example-use-a-date-from-the-previous-step) |
| `Data is required for date end of operation` | **Data** is empty and the previous step returned nothing | Type a date in **Data**, or check the previous step |
| `unit: Invalid enum value` | No **Unit** is chosen | Choose a unit |
| `data: Invalid string` | An expression in **Data** points to a number | Add a **Function** node with `return input.timestamp;` before this node, and leave **Data** empty |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Now](/docs/now) - Get the current date and time
- [Date Start Of](/docs/date-start-of) - Get the first moment of a period
- [Date Add](/docs/date-add) - Add time to a date, or subtract time from it
- [Parse Date](/docs/parse-date) - Read a date and change its format

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
