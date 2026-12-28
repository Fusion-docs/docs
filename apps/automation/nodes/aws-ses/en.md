---
node_id: "aws-ses"
title: "AWS SES v2: Send Email node"
description: "The AWS SES v2: Send Email node sends messages using Amazon Simple Email Service (SES) API v2."
category: "Communication & Messaging"
subcategory: "Email"
language: "en"
---

# AWS SES v2: Send Email node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The AWS SES v2: Send Email node sends messages using Amazon Simple Email Service (SES) API v2. The node exposes AWS credentials, sending region, sender and recipient addresses, subject, text and HTML body, and an optional configuration set.

| Property | Value |
|---|---|
| Package | aws |
| Node ID | aws-ses |
| Documentation status | Partially complete — account access and live validation pending |

### Purpose

Send transactional notifications or workflow messages from an authorized sender. SES v2 provides the SendEmail operation; the displayed Fusion fields correspond to a simple message. See the [SendEmail API reference](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html). Attachments, templates and other API features are not exposed by the supplied form.

### Use cases

- Send an internal completion notification after a workflow runs.
- Send a test report or status update as plain text or HTML.
- Notify an approved recipient of an operational event.

### Billing considerations

SES pricing depends on the account’s pricing plan and sending volume, and outbound sending can be billed per recipient. Additional plan or feature charges may apply. Eligible AWS Free Tier credits may offset costs; do not assume sending is free. See [Amazon SES pricing](https://aws.amazon.com/ses/pricing/) and the [AWS pricing-plan announcement](https://aws.amazon.com/blogs/messaging-and-targeting/introducing-amazon-simple-email-service-ses-pricing-plans/). No email was sent while preparing this documentation.

### Access limitation

Live testing requires authorized AWS credentials, verified sender identity in the selected region, an approved test recipient, and billing approval or eligible credit coverage. The example intentionally sends one message only.

## 2. Configuration

The fields below are taken from the supplied Fusion Automation form. The only populated parameter default shown was region = us-east-1.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the send task. |
| region | Yes | SES AWS region. Default: us-east-1. |
| accessKeyId | Yes | Approved AWS access key identifier. |
| secretAccessKey | Yes | Matching AWS secret access key. |
| fromEmail | Yes | Sender address authorized by a verified SES identity. |
| toAddresses | Yes | Destination email address(es); multi-address input syntax unverified. |
| subject | Yes | Message subject. |
| bodyHtml | No | HTML version of the message content. |
| bodyText | No | Plain-text version of the message content. |
| configurationSetName | No | Existing SES configuration set name, if applicable. |

### Authentication and permissions

The UI requires accessKeyId and secretAccessKey. Grant only ses:SendEmail and restrict the permitted sender and recipients where possible. See the [SES IAM guide](https://docs.aws.amazon.com/ses/latest/dg/control-user-access.html). Prefer short-lived credentials; however, the supplied form has no sessionToken or profile field. Confirm supported secure credential handling with the platform administrator. Do not use root credentials or enter incomplete temporary credentials.

### Verified identities and sandbox

SES verification and sandbox status are region-specific. An account in the sandbox can send only to verified destinations or the SES mailbox simulator. The sender must remain verified even after production access is granted. See [SES production access and sending limits](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html). A controlled verified mailbox is sufficient for this test; production access is not necessary.

### Message content

Supply at least one meaningful body. For the first test use bodyText and leave bodyHtml blank. If both are supplied, verify that the node produces the expected alternatives. A configuration set is optional; if provided, ensure that it exists in the selected SES region.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

### Prerequisites

- Authorized AWS account with SES enabled and approved billing or eligible credits.
- A verified sender identity and a controlled verified recipient mailbox in the selected region if sandbox restrictions apply.
- Approved credentials with ses:SendEmail and a confirmed supported authentication mechanism.

### Workflow — send one test notification

Objective: submit a single plain-text test email and verify delivery to the authorized test inbox.

| Manual Trigger | AWS SES v2: Send Email |
|---|---|
| Start the workflow on demand. | Send a plain-text email through Amazon SES. |

### Example configuration

| Field | Value |
|---|---|
| label | SES-Send-Test |
| description | Send a single internal test email. |
| region | us-east-1 (change to verified identity region) |
| accessKeyId | Reference approved stored AWS credential ID. |
| secretAccessKey | Reference approved matching secret credential. |
| fromEmail | &lt;VERIFIED_SENDER_EMAIL&gt; |
| toAddresses | &lt;AUTHORIZED_TEST_EMAIL&gt; (one address) |
| subject | Fusion Automation SES test |
| bodyText | Hello! This is a test email from Fusion Automation. |
| bodyHtml | Leave blank for the baseline. |
| configurationSetName | Leave blank unless an approved set is required. |

The email placeholders are not real destinations. Replace them with your own authorized addresses. Use a single recipient; verify the selector’s actual syntax before testing multiple addresses.

### Optional HTML example

After a successful baseline, use bodyHtml = &lt;p&gt;Hello from Fusion Automation!&lt;/p&gt; and keep a matching plain-text fallback if supported. Execute only if a second send is authorized. No email or configuration set was created for this guide.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect Manual Trigger to AWS SES v2: Send Email. Enter the configuration with secret references and verify the recipient before starting.
2. Execute once. Inspect the node success or error output, avoiding automatic repeats that may create duplicate emails or additional charges.
3. Check the authorized recipient inbox, including spam, or approved SES event monitoring. Record the actual result and compare subject and body.

### Expected result

SES SendEmail returns HTTP 200 with a MessageId if the request is accepted. This indicates acceptance, not guaranteed inbox delivery. See the [SendEmail response and error reference](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_SendEmail.html). The exact Fusion output wrapper and field names have not been validated.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid sender, destination and credentials | SES accepts request; confirm delivery separately. |
| Invalid or expired credentials | Authentication or authorization error. |
| Unverified sender or sandbox recipient | SES rejects request. |
| Invalid/missing destination or content | Input or provider validation error. |
| Unknown configuration set | Provider rejects request. |
| Sending quota exceeded | Provider throttles or rejects request. |

### Security and billing

Send only to controlled, consenting test recipients. Restrict credentials to the required sending action and store them securely. Do not use real customer data in tests. Review pricing, sending quotas and configuration-set effects; avoid duplicate sends and unintended bulk email.

### Completion status

Done partiel — all displayed fields and example workflow documented. Live execution requires authorized AWS SES credentials, verified identities and approved billing or eligible Free Tier credits. No email was actually sent or received.
