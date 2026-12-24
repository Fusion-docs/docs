---
node_id: "date-calculator"
title: "Date Calculator"
description: "Calculate an age, the time between two dates, a date plus or minus some days, and the number of business days in a period."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - date
  - time
  - business-days
  - calculator
  - business-utils
related_nodes:
  - currency-converter
  - function
---

<!-- SECTION: overview -->
# Date Calculator

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Do common **date calculations** inside a workflow: an **age**, the **time between two dates**, a date **plus or minus some days**, and the number of **business days** (Monday to Friday) in a period. Everything runs locally: no external service is called.

### Use Cases

- **HR:** Compute an employee's age or length of service.
- **Deadlines:** Get a due date 30 days after an invoice date.
- **Planning:** Count the working days of a project or a leave period.
- **Reminders:** Know how many days are left before a contract ends.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `calculateAge` (default), `calculateDuration`, `addDays` or `calculateBusinessDays`. |
| `birthDate` | `string` | `calculateAge` | Yes | Date of birth, `YYYY-MM-DD`. |
| `startDate` | `string` | `calculateDuration`, `calculateBusinessDays` | Yes | First date, `YYYY-MM-DD`. |
| `endDate` | `string` | `calculateDuration`, `calculateBusinessDays` | Yes | Last date, `YYYY-MM-DD`. |
| `date` | `string` | `addDays` | Yes | Start date, `YYYY-MM-DD`. |
| `days` | `number` | `addDays` | No | Days to add; negative to subtract. Default `0`. |

Dates are read as **UTC** (`2026-12-24` = 24 December 2026 at 00:00 UTC). A full ISO date-time such as `2026-12-24T08:30:00Z` also works.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.invoiceDate }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result (see below). When a required date is missing, the node answers here with `success: false` and an `error` message, e.g. `Start date and end date are required`. |

### Operations and Output Examples

#### `calculateAge`: Age from a birth date

Years, months and days from `birthDate` to **now**, plus the totals. Example run on 2026-12-24.

**Configuration:**

```json
{
  "operation": "calculateAge",
  "birthDate": "1999-05-17"
}
```

**Output:**

```json
{
  "success": true,
  "years": 27,
  "months": 7,
  "days": 7,
  "totalDays": 10083,
  "totalMonths": 331,
  "formatted": "27 years, 7 months, 7 days"
}
```

#### `calculateDuration`: Time between two dates

Time between `startDate` and `endDate` in several units. The order of the dates does not matter. `months` uses 30.44 days and `years` 365.25 days.

**Configuration:**

```json
{
  "operation": "calculateDuration",
  "startDate": "2026-01-01",
  "endDate": "2026-12-24"
}
```

**Output:**

```json
{
  "success": true,
  "milliseconds": 30844800000,
  "seconds": 30844800,
  "minutes": 514080,
  "hours": 8568,
  "days": 357,
  "weeks": 51,
  "months": 11,
  "years": 0,
  "formatted": "357 days"
}
```

#### `addDays`: Add or subtract days

Adds `days` to `date`. Use a negative number to go back in time.

**Configuration:**

```json
{
  "operation": "addDays",
  "date": "2026-12-24",
  "days": 30
}
```

**Output:**

```json
{
  "success": true,
  "originalDate": "2026-12-24",
  "daysAdded": 30,
  "resultDate": "2027-01-23T00:00:00.000Z",
  "formatted": "1/23/2027"
}
```

#### `calculateBusinessDays`: Business days

Counts Monday-to-Friday days between `startDate` and `endDate`, **both included**. Public holidays are not removed.

**Configuration:**

```json
{
  "operation": "calculateBusinessDays",
  "startDate": "2026-12-01",
  "endDate": "2026-12-31"
}
```

**Output:**

```json
{
  "success": true,
  "businessDays": 23,
  "totalDays": 31,
  "weekends": 8
}
```

`formatted` in `addDays` follows the server's language settings; use `resultDate` (ISO format) for further steps.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Count business days
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Date Calculator Node:** Does the calculation.
3. **Log Node:** Displays the result.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The calculations run inside Fusion; no data is sent outside.
- Birth dates are personal data: do not log them with names or IDs without a reason, and follow your privacy rules (e.g. GDPR).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `success: false` with `... is required`
- **Cause:** A date needed by the chosen operation is empty.
- **Solution:** Set it, or check the expression that fills it.

#### Results are `null` / `NaN`, or `Invalid time value`
- **Cause:** A date is not in a format JavaScript can read, e.g. `24/12/2026`.
- **Solution:** Use `YYYY-MM-DD`.

#### Business days include public holidays
- **Cause:** The node only removes Saturdays and Sundays.
- **Solution:** Subtract the holidays of your country in a following step.

#### `businessDays` is `0` and `totalDays` is negative
- **Cause:** `startDate` is after `endDate`.
- **Solution:** Swap the dates.

#### Business days are off by one
- **Cause:** The Fusion server does not run in UTC, so a weekday can shift.
- **Solution:** Pass full UTC date-times (e.g. `2026-12-01T12:00:00Z`) or run the server in UTC.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation: age, duration, add days and business days |

<!-- /SECTION: changelog -->
