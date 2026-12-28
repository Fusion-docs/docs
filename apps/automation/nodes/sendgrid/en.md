---
node_id: "sendgrid"
title: "SendGrid"
description: "Send emails with SendGrid, pause or cancel scheduled emails, and read your sending statistics."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - sendgrid
  - email
  - send
  - schedule
  - statistics
related_nodes:
  - schedule-trigger
  - if-else
---

<!-- SECTION: header -->
# SendGrid

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Send emails from a workflow, schedule them, and read your sending statistics. You need a SendGrid account and an API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[SendGrid](https://sendgrid.com) is an email service by Twilio. The **SendGrid** node uses it to send emails, manage scheduled emails, and read statistics.

### Use Cases

- Send a confirmation email after a form is filled in
- Schedule a reminder, and cancel it if it is no longer needed
- Check every week how many emails were delivered and opened

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Set Up SendGrid

1. Create an account at [signup.sendgrid.com](https://signup.sendgrid.com).
2. In **Settings → Sender Authentication**, add the address you want to send from. Click the link in the email you receive to verify it.
3. In **Settings → API Keys**, choose **Create API Key**, then **Restricted Access**.
4. Turn on **Mail Send**. Also turn on **Stats** if you want to use `Get Stats`.
5. Copy the key and paste it into `apiKey`. SendGrid shows it only once.

> ⚠️ Anyone with this key can send emails in your name. Remove it before you export or share the workflow.

### Operations

| `operation` | What it does | Needs |
|-------------|--------------|-------|
| `Send Email` (default) | Sends or schedules an email | See [Send Email](#send-email) |
| `Create Batch ID` | Creates an ID that groups scheduled emails | — |
| `Validate Batch ID` | Checks that a batch ID exists | `batchId` |
| `Pause Scheduled Send` | Pauses the scheduled emails of a batch | `batchId` |
| `Cancel Scheduled Send` | Cancels the scheduled emails of a batch | `batchId` |
| `Update Scheduled Send` | Changes a batch from paused to cancelled, or the reverse | `batchId`, `scheduledStatus` |
| `Resume Scheduled Send` | Removes the pause or cancellation | `batchId` |
| `Get Scheduled Send` | Shows whether a batch is paused or cancelled | `batchId` |
| `Get Many Scheduled Sends` | Lists all paused and cancelled batches | — |
| `Get Stats` | Reads your sending statistics | `startDate` |
| `Validate Email` | Checks an email address. Needs a paid SendGrid add-on | `emailToValidate` |

Every operation also needs `apiKey`.

### Send Email

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `fromEmail` | `string` | ✅ Yes | — | Sender. It must be a verified address |
| `fromName` | `string` | ❌ No | — | Sender name |
| `toEmails` | `string` | ✅ Yes | — | Recipients, separated by commas |
| `toNames` | `string` | ❌ No | — | Recipient names, in the same order as `toEmails` |
| `ccEmails`, `bccEmails` | `string` | ❌ No | — | Copy and hidden copy, separated by commas |
| `replyToEmail`, `replyToName` | `string` | ❌ No | — | Where the replies go |
| `subject` | `string` | Without a template | — | Subject |
| `htmlContent` | `string` | Without a template | — | Email body in HTML |
| `textContent` | `string` | ❌ No | — | Email body in plain text |
| `templateId` | `string` | ❌ No | — | ID of a SendGrid dynamic template, starting with `d-`. It replaces the subject and the body |
| `dynamicTemplateData` | `JSON` | ❌ No | — | Values for the template, e.g. `{"first_name": "Ada"}` |
| `attachments` | `JSON` | ❌ No | — | List of files, each with `content` (base64), `filename` and `type` |
| `categories` | `string` | ❌ No | — | Up to 10 labels, separated by commas |
| `sendAt` | `number` | ❌ No | — | When to send, as a Unix timestamp in seconds, at most 72 hours ahead. Empty sends now |
| `sendBatchId` | `string` | ❌ No | — | Batch ID, so that you can pause or cancel the email later |
| `sandboxMode` | `checkbox` | ❌ No | Off | Checks the email without delivering it |

> 💡 Turn on `sandboxMode` while you build a workflow. It does not check that `fromEmail` is verified, so test one real email before you go live.

### Other Parameters

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `batchId` | Batch operations | ID returned by `Create Batch ID` |
| `scheduledStatus` | `Update Scheduled Send` | `cancel` or `pause` |
| `startDate` | `Get Stats` | First day, e.g. `2026-12-23` |
| `endDate` | `Get Stats` | Last day. Defaults to today |
| `aggregatedBy` | `Get Stats` | Group the numbers by `day`, `week` or `month` |
| `emailToValidate` | `Validate Email` | Address to check |
| `validationSource` | `Validate Email` | Optional label saying where the address comes from |

> ⚠️ When you save the node after changing `operation`, fields that the new operation does not use are emptied. Check them when you change back.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` or `array` | The result |
| `error` | `Error` | SendGrid refused the request. `message` gives the reason |

### Output Structure

| Operation | Output |
|-----------|--------|
| `Send Email` | `success`, `statusCode`, `messageId` |
| `Create Batch ID`, `Validate Batch ID` | `batch_id` |
| `Pause Scheduled Send`, `Cancel Scheduled Send` | `batch_id`, `status` |
| `Update Scheduled Send`, `Resume Scheduled Send` | `success`, `statusCode` |
| `Get Scheduled Send`, `Get Many Scheduled Sends` | A list of batches, each with `batch_id` and `status` |
| `Get Stats` | A list of dates, each with its numbers in `stats[].metrics` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Check an Email Without Sending It

```json
{
  "operation": "Send Email",
  "fromEmail": "sender@example.com",
  "fromName": "Fusion",
  "toEmails": "recipient@example.com",
  "subject": "Hello from Fusion",
  "htmlContent": "<p>This is a test email.</p>",
  "textContent": "This is a test email.",
  "sandboxMode": true
}
```

**Output:**

```json
{
  "success": true,
  "statusCode": 200,
  "messageId": "YbdPt6scTje_37r38sOVew"
}
```

### Example: Pause a Batch

```json
{
  "operation": "Pause Scheduled Send",
  "batchId": "MjhhYmNiMTktZmZhOC0xMWYxLWEzMjQtOGUyNjE4NmY3MmQyLTJiYTM5NDU2MQ"
}
```

**Output:**

```json
{
  "batch_id": "MjhhYmNiMTktZmZhOC0xMWYxLWEzMjQtOGUyNjE4NmY3MmQyLTJiYTM5NDU2MQ",
  "status": "pause"
}
```

### Example: Read Your Statistics

```json
{
  "operation": "Get Stats",
  "startDate": "2026-12-23"
}
```

**Output** (one date and some of the numbers are shown):

```json
[
  {
    "date": "2026-12-23",
    "stats": [
      {
        "metrics": {
          "requests": 0,
          "delivered": 0,
          "opens": 0,
          "clicks": 0,
          "bounces": 0,
          "spam_reports": 0,
          "unsubscribes": 0
        }
      }
    ]
  }
]
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check an email with SendGrid
```

1. Open the **SendGrid** node, paste your key into `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** shows `"success": true`. Sandbox Mode is on, so no email is delivered.
4. To send a real email, stop the workflow. Put your verified address in `fromEmail` and a real recipient in `toEmails`, turn off `sandboxMode`, save, and run it again.

### Common Patterns

- **Schedule an email you can cancel:** SendGrid (`Create Batch ID`) → SendGrid (`Send Email` with `sendAt` and `sendBatchId`). Later, use `Cancel Scheduled Send` with the same ID.
- **Weekly report:** Schedule Trigger → SendGrid (`Get Stats`) → save or send the numbers

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Api key: This setting is required.`

**Cause:** `apiKey` is empty. The workflow does not start.

**Solution:** Add a key. See [Set Up SendGrid](#set-up-sendgrid).

#### `a status for this batch id exists, try PATCH to update the status`

**Cause:** The batch is already paused or cancelled, so it cannot be paused or cancelled again.

**Solution:** Use `Update Scheduled Send` to change its status, or `Resume Scheduled Send` first.

#### The email works in Sandbox Mode but not for real

**Cause:** `fromEmail` is not a verified address. Sandbox Mode does not check this.

**Solution:** Verify the address in **Settings → Sender Authentication**.

#### `success` is `true` but no email arrives

**Cause:** `sandboxMode` is on, or `sendAt` is in the future.

**Solution:** Turn off `sandboxMode` and empty `sendAt`. Then check the spam folder.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Schedule Trigger](/docs/schedule-trigger) - Send emails or reports at regular times
- [If-Else](/docs/if-else) - Send an email only when a condition is met

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
