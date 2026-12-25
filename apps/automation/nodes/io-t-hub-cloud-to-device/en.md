---
node_id: "io-t-hub-cloud-to-device"
title: "Azure IoT Hub - Cloud-to-Device"
description: "Send cloud-to-device messages through IoT Hub"
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - integration
  - azure
  - iothub
  - c2d
related_nodes:
  - io-t-hub-device-to-cloud-trigger
  - io-t-hub-device-invoke
---

# Azure IoT Hub - Cloud-to-Device

> **Category:** Integrations | **Type:** Action Node

Sends a cloud-to-device message via IoT Hub service SDK.

## Configuration

| Parameter          | Type     | Required | Description                       |
| ------------------ | -------- | -------- | --------------------------------- |
| `connectionString` | `string` | ✅ Yes   | IoT Hub service connection string |
| `deviceId`         | `string` | ✅ Yes   | Target device ID                  |
| `message`          | `any`    | ✅ Yes   | Message payload                   |
| `properties`       | `object` | ❌ No    | Message properties                |
| `expirySeconds`    | `number` | ❌ No    | Expiry offset                     |

Output:
`{ messageId, status: "sent", raw }`

> **Note:** `properties` and `expirySeconds` are currently **not applied**. The node looks for a `Message` class in the `azure-iothub` package, which does not export it, so it falls back to sending the plain payload. Objects in `message` are sent as JSON text.

## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Send a cloud-to-device message
```
