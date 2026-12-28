---
node_id: "aws-sqs"
title: "AWS SQS node"
description: "The AWS SQS node interacts with Amazon Simple Queue Service, a managed message queue for asynchronous communication."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
language: "en"
---

# AWS SQS node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The AWS SQS node interacts with Amazon Simple Queue Service, a managed message queue for asynchronous communication. Producers send messages to a queue, consumers receive and process them, and a successfully processed message can be deleted using its receipt handle.

| Property | Value |
|---|---|
| Package | aws |
| Node ID | aws-sqs |
| Documentation status | Partially complete — AWS account access and live validation pending |

### Supported operations

| Operation | Purpose |
|---|---|
| sendMessage | Send a message to an existing queue. |
| receiveMessage | Retrieve available messages from a queue. |
| deleteMessage | Delete a specific received message using its receipt handle. |
| listQueues | List queues in the selected region. |
| createQueue | Create a named queue, subject to permission. |
| getQueueAttributes | Retrieve selected queue configuration or approximate metrics. |

See the AWS API documentation for [SendMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html), [ReceiveMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html), [DeleteMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html) and [GetQueueAttributes](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html).

### Use cases

- Queue events for asynchronous workflow processing.
- Decouple producers and consumers of background tasks.
- Inspect a dedicated test queue and acknowledge processed messages.

### Billing and access

AWS SQS charges by request and payload size, with rates depending on the queue type. AWS advertises one million free SQS requests per month for all customers; KMS, data transfer and related services can cost extra. See [Amazon SQS pricing](https://aws.amazon.com/sqs/pricing/). Check account usage and the approved budget. No queue or message was created for this guide.

## 2. Configuration

The fields below are taken from the supplied form with sendMessage selected. Additional operation-specific fields, if any, have not been inspected.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the queue task. |
| accessKeyId | Yes | Approved AWS access key identifier. |
| secretAccessKey | Yes | Matching AWS secret access key. |
| region | No | AWS region. Displayed default: us-east-1. |
| operation | Selector | sendMessage (default), receiveMessage, deleteMessage, listQueues, createQueue, getQueueAttributes. |
| queueUrl | No | Full URL of the target SQS queue, not the ARN. |
| messageBody | No | Message text; required by AWS SendMessage. |
| receiptHandle | No | Handle returned by the most recent receive; required to delete a message. |
| queueName | No | Name for the createQueue operation. |

### Authentication and permissions

Grant only the SQS actions required for the operation, such as sqs:SendMessage, sqs:ReceiveMessage, sqs:DeleteMessage, sqs:ListQueues, sqs:CreateQueue or sqs:GetQueueAttributes. Restrict queue-specific actions to the dedicated test queue. The form shows no sessionToken or profile field; confirm secure credential support before use. Never use root credentials.

### Operation-specific requirements

Send requires queueUrl and messageBody. Receive requires queueUrl; after successful processing, delete requires the same queue URL and latest receiptHandle. A MessageId is not a receipt handle. CreateQueue requires queueName. For getQueueAttributes, AWS returns empty results without AttributeNames; no such field is visible, so verify how the node selects attributes.

ListQueues pagination, receive wait time, visibility timeout, FIFO group/deduplication settings and output mappings are unverified. Use a standard queue for the example.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

### Prerequisites

- Authorized AWS account with approved billing or eligible SQS Free Tier coverage.
- An existing dedicated private standard queue in a known region with no production consumers.
- Approved credentials with send and receive permissions and, if desired, delete permission for test messages.

### Workflow — send, receive and acknowledge

Objective: enqueue a unique small message, retrieve and validate it, then optionally delete only that test message.

| Manual Trigger | SQS — Send | SQS — Receive |
|---|---|---|
| Start on demand. | Enqueue test message. | Read and verify message. |

### Baseline send configuration

| Field | Value |
|---|---|
| label | SQS-Send-Test |
| description | Enqueue one small test message. |
| accessKeyId / secretAccessKey | Reference approved stored AWS credential pair. |
| region | us-east-1 (match the test queue region) |
| operation | sendMessage |
| queueUrl | &lt;AUTHORIZED_STANDARD_QUEUE_URL&gt; |
| messageBody | Fusion Automation SQS test — SQS-001 |
| receiptHandle / queueName | Leave blank for send. |

### Receive and optional delete

Use a second SQS node or a separate manual run, label SQS-Receive-Test, operation = receiveMessage, and the same queue URL and credentials. Leave messageBody, receiptHandle and queueName blank.

If the unique test message is returned, inspect its body and latest receipt handle. Only after validation and explicit cleanup approval, configure deleteMessage with the same queue URL and that exact handle. Do not guess the dynamic output path; select the actual receipt handle from the observed output. Never delete unrelated messages.

### Other operation examples

Use listQueues for approved inventory; getQueueAttributes with the test queue URL; and createQueue with an approved unique queueName only if creation is authorized. Confirm attribute mapping and defaults in the live node.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect Manual Trigger to SQS-Send-Test; replace the queue URL placeholder and use approved secret references. Execute once.
2. Run the receive step and compare the message body to the unique test value. A short poll may return no messages; allow only a limited number of retries.
3. If cleanup is authorized, delete the verified test message using its newest receipt handle before the visibility timeout expires. Record the actual output for each action.

### Expected result

AWS SendMessage returns a MessageId and body checksum. ReceiveMessage can return message records containing Body, MessageId and ReceiptHandle, or no messages. DeleteMessage should acknowledge deletion. Standard queues may deliver duplicates; consumers should account for this. The exact Fusion output format is not verified.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid send and receive | Test message accepted and then retrieved. |
| Invalid or expired credential | Authentication error. |
| Insufficient queue permission | Authorization error. |
| Wrong queue URL or region | Queue not found or provider error. |
| Empty receive | No messages; limited repeat may be appropriate. |
| Incorrect or stale receipt handle | Delete may fail or not remove the message. |
| Missing attribute selection | Attribute response may be empty. |

### Security and cost control

Use a dedicated queue, non-sensitive messages and scoped credentials. Avoid unlimited polling or unnecessary retries, which can incur charges. Do not purge or delete a production queue. Remove only the approved test message; confirm any resource cleanup separately.

### Completion status

Done partiel — all displayed fields, six operation choices and a send/receive example documented. Live testing requires authorized AWS access, approved billing or eligible Free Tier coverage, and actual node output validation. No message was sent, received or deleted.
