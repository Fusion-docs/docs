---
node_id: "aws-sqs"
title: "AWS SQS"
description: "Send, receive and delete messages in Amazon SQS queues."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - aws
  - sqs
  - queue
  - messages
  - messaging
related_nodes:
  - aws-sns
  - if-else
---

<!-- SECTION: header -->
# AWS SQS

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

Send, receive and delete messages in Amazon SQS queues.

> ⚠️ **This node was not tested.** We had no AWS account for this test. No message was sent. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS SQS** node works with Amazon Simple Queue Service. One side puts messages in a **queue**; another side reads them and then deletes them.

### Use Cases

- Keep events for later processing
- Separate the steps that produce work from the steps that do it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `accessKeyId` | `string` | ✅ Yes | — | AWS access key ID |
| `secretAccessKey` | `string` | ✅ Yes | — | AWS secret access key |
| `region` | `string` | ❌ No | `us-east-1` | Region of the queue |

> ⚠️ Keep your keys private. Never use the keys of the root account, and remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `sendMessage` | What to do. See the list below |
| `queueUrl` | `string` | ⚠️ Depends | — | Full URL of the queue, not its ARN |
| `messageBody` | `string` | ⚠️ Depends | — | Text to send |
| `receiptHandle` | `string` | ⚠️ Depends | — | To delete: the handle of the received message |
| `queueName` | `string` | ⚠️ Depends | — | For `createQueue` |

| Operation | Needs |
|---|---|
| `sendMessage` | `queueUrl`, `messageBody` |
| `receiveMessage` | `queueUrl` |
| `deleteMessage` | `queueUrl`, `receiptHandle` |
| `listQueues` | — |
| `createQueue` | `queueName` |
| `getQueueAttributes` | `queueUrl` |

> **Note:** A `MessageId` is not a receipt handle. Use the `ReceiptHandle` of the latest receive. See [DeleteMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html) and [pricing](https://aws.amazon.com/sqs/pricing/).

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
| `success` | `object` | The answer of SQS |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked in Fusion. Use the **Log** node to see it. A receive can return no message, even when the queue is not empty.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send a Message

```json
{
  "region": "us-east-1",
  "operation": "sendMessage",
  "queueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/your-test-queue",
  "messageBody": "Fusion Automation SQS test - SQS-001"
}
```

### Example: Receive Messages

```json
{
  "region": "us-east-1",
  "operation": "receiveMessage",
  "queueUrl": "https://sqs.us-east-1.amazonaws.com/123456789012/your-test-queue"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send and receive a message
```

1. Open both **AWS SQS** nodes and fill in your keys.
2. Replace `queueUrl` with your test queue.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows what was received.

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

#### Nothing is received

**Cause:** The message is not visible yet, or another consumer took it.

**Solution:** Run the receive again.

#### A message cannot be deleted

**Cause:** The receipt handle is old or wrong.

**Solution:** Receive the message again and use the new handle.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS SNS](/docs/aws-sns) - Publish to topics
- [If-Else](/docs/if-else) - Check the received message

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
