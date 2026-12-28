---
node_id: "aws-sns"
title: "AWS SNS node"
description: "The AWS SNS node sends notifications and manages selected Amazon Simple Notification Service resources."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
language: "en"
---

# AWS SNS node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The AWS SNS node sends notifications and manages selected Amazon Simple Notification Service resources. SNS uses a publish-subscribe model: a publisher submits a message to a topic, and SNS distributes the notification to subscribed endpoints.

| Property | Value |
|---|---|
| Package | aws |
| Node ID | aws-sns |
| Documentation status | Partially complete — AWS account access and live validation pending |

### Supported operations

| Operation | Purpose |
|---|---|
| publish | Send a message to an existing topic. |
| createTopic | Create a topic, or return the ARN of an existing same-named topic. |
| listTopics | Retrieve the account’s topics in the selected region. |
| subscribe | Register an endpoint to receive topic notifications. |
| listSubscriptions | Retrieve subscriptions for the account in the selected region. |

These selectors are shown in the provided form. For AWS-side behavior, see [Publish](https://docs.aws.amazon.com/sns/latest/api/API_Publish.html), [CreateTopic](https://docs.aws.amazon.com/sns/latest/api/API_CreateTopic.html), [Subscribe](https://docs.aws.amazon.com/sns/latest/api/API_Subscribe.html), [ListTopics](https://docs.aws.amazon.com/sns/latest/api/API_ListTopics.html) and [ListSubscriptions](https://docs.aws.amazon.com/sns/latest/api/API_ListSubscriptions.html).

### Use cases

- Send an internal workflow completion notification.
- Distribute events to approved subscribers or message queues.
- Inspect available notification topics and subscriptions.

### Billing and access

SNS usage may be billed for API requests, notification deliveries, payload size, data transfer and related AWS services. Charges vary by topic type and delivery protocol; eligible Free Tier allowances or credits may cover some usage. See [AWS SNS pricing](https://aws.amazon.com/sns/pricing/). Live testing requires authorized AWS access and approved billing. No notification or topic was created during documentation.

## 2. Configuration

Fields listed below are taken from the supplied form with publish selected. Fields that may appear after switching operations were not supplied.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the notification task. |
| accessKeyId | Yes | Approved AWS access key identifier. |
| secretAccessKey | Yes | Matching AWS secret access key. |
| region | No | AWS region. Displayed default: us-east-1. |
| operation | Selector | publish (default), createTopic, listTopics, subscribe, listSubscriptions. |
| topicArn | No | Amazon Resource Name of an existing topic. |
| message | No | Text to publish; required for the AWS Publish API. |
| subject | No | Optional notification subject, relevant to email delivery. |
| protocol | No | Subscription delivery protocol, such as email or sqs. |
| endpoint | No | Subscription destination appropriate to the protocol. |

### Authentication and authorization

Use an approved credential source and least-privilege permissions: sns:Publish, sns:CreateTopic, sns:ListTopics, sns:Subscribe or sns:ListSubscriptions as needed. Constrain publish and subscribe permissions to the test topic. The form has no visible sessionToken or profile field; confirm secure credential handling with the platform administrator before using credentials. Never use root keys.

### Operation-specific requirements

For publish use an existing topic ARN and a message. For subscribe use a topic ARN, valid protocol and destination. The AWS CreateTopic API requires a topic name, but no separate name field is visible in the supplied publish configuration. Switch operations and inspect the form before attempting creation; do not assume topicArn is a name field.

ListTopics and ListSubscriptions are paginated AWS APIs; the supplied form does not show a NextToken input. Result pagination and exact output mapping remain unverified.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

### Prerequisites

- Authorized AWS account with SNS access and approved billing or eligible Free Tier coverage.
- An existing private standard SNS test topic with a confirmed, controlled email subscription and no unintended subscribers.
- Approved credentials with sns:Publish permission on the test topic.

### Workflow — publish a test notification

Objective: publish one short message to the approved test topic and verify receipt at its controlled subscription.

| Manual Trigger | AWS SNS |
|---|---|
| Start the workflow on demand. | Publish a test notification to an SNS topic. |

### Example configuration

| Field | Value |
|---|---|
| label | SNS-Publish-Test |
| description | Publish a single internal test notification. |
| accessKeyId | Reference approved stored AWS credential ID. |
| secretAccessKey | Reference matching approved secret credential. |
| region | us-east-1 (match the topic region) |
| operation | publish |
| topicArn | &lt;AUTHORIZED_STANDARD_TEST_TOPIC_ARN&gt; |
| message | Hello from Fusion Automation SNS! |
| subject | Fusion Automation SNS test |
| protocol / endpoint | Leave blank for publish. |

Replace the topic placeholder with the ARN of your own authorized standard SNS topic. Verify every subscription before publishing. The example avoids FIFO topics because message group and deduplication settings are not visible in the supplied form.

### Other operation examples — conditional

Use listTopics or listSubscriptions for an authorized read-only inventory. For subscribe, use the test topic ARN, protocol = email and the controlled test address, then confirm the subscription from that mailbox. CreateTopic requires the topic-name mapping to be verified before execution. Do not create or subscribe resources without approval.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect Manual Trigger to AWS SNS, select publish and enter the test settings with secure credential references.
2. Verify the topic region and subscriptions, then execute once. Inspect the node success or error output.
3. Validate delivery at the confirmed test endpoint. Record the actual result, message and subject. Do not repeat an uncertain publish automatically.

### Expected result

A successful AWS Publish request returns a MessageId identifying the accepted message. Subscriber delivery requires separate verification; a successful response alone does not prove receipt. See the [Publish API response reference](https://docs.aws.amazon.com/sns/latest/api/API_Publish.html). Exact Fusion Automation result schema and delivery timing remain unverified.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid topic, message and credential | SNS accepts message; verify subscriber delivery. |
| Invalid or expired credentials | Authentication error. |
| Missing permission or blocked topic policy | Authorization failure. |
| Wrong region or unknown topic ARN | Provider rejects or cannot find the topic. |
| Pending subscription confirmation | Recipient does not receive normal notifications yet. |
| Invalid input or quota exceeded | Validation or throttling error. |

### Security and cost control

Use a private standard topic and confirm its subscribers. Avoid production topics, unapproved SMS destinations or sensitive data. Check the account’s pricing and credits before execution. Remove any dedicated test subscription or topic only if explicitly authorized.

### Completion status

Done partiel — all displayed fields and five operation choices documented; example publish workflow prepared. Live testing requires authorized SNS access, approved billing or eligible Free Tier coverage, and verification of credential and createTopic field mapping. No message was sent.
