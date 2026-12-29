---
node_id: "twilio"
title: Twilio SMS
description: The Twilio SMS action sends a text message using Twilio.
category: Communication & Messaging
subcategory: SMS
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- twilio
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# Twilio SMS

> **Category:** Communication & Messaging | **Subcategory:** SMS
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The Twilio SMS action sends a text message using Twilio. The node normalizes phone numbers to international E.164 format. It is suitable for authorized notifications and messaging within automation workflows.

| Property | Value |
| --- | --- |
| Node ID | twilio |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

All fields below are shown as required in the supplied node form.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| accountSid | String | Yes | Twilio account identifier. |
| authToken | String | Yes | Twilio authentication credential; store as a secret. |
| from | String | Yes | Authorized Twilio sender number. |
| to | String | Yes | Recipient phone number in E.164 format. |
| body | String | Yes | Text content of the SMS message. |

Expression mode is available for action parameters. Use an approved sender and a recipient who has consented to receive messages.

### Account access and billing

An authorized Twilio account, Account SID, Auth Token, eligible sender and recipient are required. SMS usage and phone number rental can incur charges. Twilio offers limited trials subject to availability, recipient verification, geography, expiry and permitted message content. Custom message bodies may require upgrading the account. Confirm charges and eligibility before execution.

Reference: [Twilio — Trial account requirements](https://www.twilio.com/docs/usage/trials)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Receives the trigger event or upstream workflow data. |
| Success | Intended to return the sending operation result. Actual output fields have not been observed; API acceptance does not establish delivery. |
| Error | Returns failure information if the action cannot complete. |

Keep authentication credentials and private phone numbers out of committed files. Use secret references where appropriate.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: Twilio SMS example
```

Connect Manual Trigger to Twilio SMS. Enter an authorized Account SID and Auth Token securely. Configure an approved sender and a consenting test recipient, then enter the sample message. Confirm account billing and recipient authorization before executing. This example was not run; no SMS was sent and no delivery result is asserted.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
