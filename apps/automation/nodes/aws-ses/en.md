---
node_id: "aws-ses"
title: "AWS SES v2: Send Email"
description: "Send an email with Amazon Simple Email Service."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - aws
  - ses
  - email
  - notifications
  - messaging
related_nodes:
  - sendgrid
  - aws-sns
---

<!-- SECTION: header -->
# AWS SES v2: Send Email

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Send an email with Amazon Simple Email Service.

> ⚠️ **This node was not tested.** We had no AWS account for this test. No email was sent. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS SES v2: Send Email** node sends a simple email, in text or HTML. It does not send attachments or templates.

### Use Cases

- Notify a team when a workflow ends
- Send a short report

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `region` | `string` | ✅ Yes | `us-east-1` | Region of your SES identity |
| `accessKeyId` | `string` | ✅ Yes | — | AWS access key ID |
| `secretAccessKey` | `string` | ✅ Yes | — | AWS secret access key |

The keys need the `ses:SendEmail` permission ([IAM guide](https://docs.aws.amazon.com/ses/latest/dg/control-user-access.html)). The form has no session token field.

> ⚠️ Keep your keys private. Never use the keys of the root account, and remove them before you export or share the workflow.

### Message

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `fromEmail` | `string` | ✅ Yes | — | Sender. It must be verified in SES |
| `toAddresses` | `string` | ✅ Yes | — | Recipient |
| `subject` | `string` | ✅ Yes | — | Subject |
| `bodyText` | `string` | ❌ No | — | Message as plain text |
| `bodyHtml` | `string` | ❌ No | — | Message as HTML |
| `configurationSetName` | `string` | ❌ No | — | Existing SES configuration set |

Fill in `bodyText` or `bodyHtml`.

> **Note:** A new SES account is in the **sandbox**: it can send only to verified addresses. See [production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) and [pricing](https://aws.amazon.com/ses/pricing/).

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
| `success` | `object` | The answer of SES |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked in Fusion. Use the **Log** node to see it. SES answers with a [`MessageId`](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html) when it accepts the message. This does not prove that the message arrived.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Plain Text Email

```json
{
  "region": "us-east-1",
  "fromEmail": "sender@example.com",
  "toAddresses": "recipient@example.com",
  "subject": "Fusion Automation SES test",
  "bodyText": "Hello! This is a test email from Fusion Automation."
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a test email
```

1. Open the node and fill in your keys.
2. Replace `fromEmail` and `toAddresses` with your own verified addresses.
3. Save, start the workflow and fire the **Manual Trigger**.
4. Check the inbox and the spam folder.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is denied

**Cause:** The keys are wrong or expired, or a permission is missing.

**Solution:** Check the keys and the IAM policy.

#### The address is not verified

**Cause:** The sender, or the recipient in the sandbox, is not verified in this region.

**Solution:** Verify the address in SES.

#### Sending is refused for quota

**Cause:** You reached the sending limit.

**Solution:** Wait, or ask AWS for a higher limit.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SendGrid](/docs/sendgrid) - Send email with SendGrid
- [AWS SNS](/docs/aws-sns) - Publish notifications

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
