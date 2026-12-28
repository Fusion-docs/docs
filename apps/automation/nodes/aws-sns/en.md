---
node_id: "aws-sns"
title: "AWS SNS"
description: "Publish notifications and manage topics with Amazon SNS."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - aws
  - sns
  - notifications
  - topics
  - messaging
related_nodes:
  - aws-sqs
  - aws-ses
---

<!-- SECTION: header -->
# AWS SNS

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

Publish notifications and manage topics with Amazon SNS.

> ⚠️ **This node was not tested.** We had no AWS account for this test. No message was sent. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS SNS** node uses Amazon Simple Notification Service: you publish a message to a **topic**, and SNS sends it to the **subscribers** of the topic.

### Use Cases

- Notify several subscribers at once
- Send events to queues
- List topics and subscriptions

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `accessKeyId` | `string` | ✅ Yes | — | AWS access key ID |
| `secretAccessKey` | `string` | ✅ Yes | — | AWS secret access key |
| `region` | `string` | ❌ No | `us-east-1` | Region of the topic |

> ⚠️ Keep your keys private. Never use the keys of the root account, and remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `publish` | What to do. See the list below |
| `topicArn` | `string` | ⚠️ Depends | — | ARN of an existing topic |
| `message` | `string` | ⚠️ Depends | — | Text to publish |
| `subject` | `string` | ❌ No | — | Subject, used for email subscribers |
| `protocol` | `string` | ⚠️ Depends | — | For `subscribe`, e.g. `email` or `sqs` |
| `endpoint` | `string` | ⚠️ Depends | — | For `subscribe`, the destination |

| Operation | What it does |
|---|---|
| [`publish`](https://docs.aws.amazon.com/sns/latest/api/API_Publish.html) | Sends a message to a topic |
| [`createTopic`](https://docs.aws.amazon.com/sns/latest/api/API_CreateTopic.html) | Creates a topic |
| `listTopics` | Lists the topics of the region |
| `subscribe` | Adds a subscriber to a topic |
| `listSubscriptions` | Lists the subscriptions |

> **Note:** AWS needs a topic name for `createTopic`, but the form showed no name field with `publish` selected. This operation was not checked. See the [prices](https://aws.amazon.com/sns/pricing/).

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
| `success` | `object` | The answer of SNS |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked in Fusion. Use the **Log** node to see it. `publish` gets a `MessageId` from AWS. This does not prove that subscribers received the message.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Publish a Message

```json
{
  "region": "us-east-1",
  "operation": "publish",
  "topicArn": "arn:aws:sns:us-east-1:123456789012:your-test-topic",
  "message": "Hello from Fusion Automation SNS!",
  "subject": "Fusion Automation SNS test"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Publish a notification
```

1. Open the node and fill in your keys.
2. Replace `topicArn` with your test topic and check its subscribers.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is denied

**Cause:** The keys are wrong or expired, or a permission is missing.

**Solution:** Check the keys and the IAM policy.

#### The resource is not found

**Cause:** The name or the region is wrong.

**Solution:** Use the region of the resource.

#### An email subscriber receives nothing

**Cause:** The subscription is not confirmed.

**Solution:** Click the confirmation link in the email from AWS.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS SQS](/docs/aws-sqs) - Send messages to a queue
- [AWS SES v2: Send Email](/docs/aws-ses) - Send an email

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
