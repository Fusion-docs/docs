---
node_id: "io-t-hub-action"
title: "IoT Hub Action"
description: "Send a cloud-to-device message to a device registered in Azure IoT Hub, with the device ID and the message taken from the node input."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - iothub
  - iot
  - c2d
  - devices
related_nodes:
  - io-t-hub-cloud-to-device
  - io-t-hub-device-invoke
  - io-t-hub-device-to-cloud-trigger
---

<!-- SECTION: overview -->
# IoT Hub Action

> **Category:** Integrations · Azure &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send a **cloud-to-device (C2D) message** to one device of an **Azure IoT Hub**. The connection string is set on the node; the **device ID** and the **message** come from the **input data** of each run, so one node can message many devices.

The node uses the IoT Hub service SDK (`azure-iothub`). The device receives the message the next time it is connected and reads its C2D queue.

### Use Cases

- **Remote commands:** Send `reboot` or `update-config` to a device chosen by a previous step.
- **Alerts to devices:** Turn on a light or a buzzer when a sensor value is too high.
- **Fan-out:** Loop over a list of devices and send each one a message.

### IoT Hub Action or Cloud-to-Device (C2D)?

| | IoT Hub Action | [Cloud-to-Device (C2D)](/docs/io-t-hub-cloud-to-device) |
|---|---|---|
| Device ID and message | From the **input** of each run | In the **node settings** |
| Message properties / expiry | No | Fields exist (see that page) |
| Connection | Opened once when the workflow starts | Opened at each run |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Node settings

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connectionString` | `string` | Yes | IoT Hub connection string of a policy with the **Service connect** permission, e.g. the built-in `service` policy (**IoT Hub → Shared access policies → service → Primary connection string**). |

Format: `HostName=<hub>.azure-devices.net;SharedAccessKeyName=service;SharedAccessKey=<key>`

### Input data

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `deviceId` | `string` | Yes | ID of the device in the IoT Hub (**Devices** page). |
| `message` | `string` | Yes | Text sent to the device. |

The previous node must output an object with these two fields, e.g. `{ "deviceId": "sensor-42", "message": "reboot" }`.

> **Note:** The node always applies `JSON.stringify` to `message`. A text is therefore received **with quotes**: `reboot` arrives as `"reboot"`. The device code must parse the body as JSON (or strip the quotes). Objects are not accepted by the input schema (string only).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Confirmation (below). |
| `error` | `Error` | IoT Hub SDK error (connection, unknown device, quota…). |

#### Output format

```json
{
  "success": true,
  "deviceId": "sensor-42",
  "message": "reboot",
  "sentAt": "2026-12-25T16:30:00.000Z"
}
```

`success: true` means IoT Hub **accepted** the message into the device queue, not that the device has received it. The node does not return the IoT Hub message ID.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a message to an IoT device
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **IoT Hub Action Node:** Sends a C2D message to one device.
3. **Log Node:** Displays the result.

### Example Configurations

#### Node settings

```json
{
  "connectionString": "{{ secrets.IOTHUB_CONNECTION_STRING }}"
}
```

#### Input expected from the previous node

```json
{
  "deviceId": "sensor-42",
  "message": "reboot"
}
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the connection string in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Use a policy with **Service connect** only. Do not use `iothubowner`, which can also manage the device registry.
- Anyone with the connection string can send messages to all devices of the hub. Rotate the key if it leaks.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `IoT Hub client not initialized`
- **Cause:** The connection could not be opened when the workflow started (setup failed).
- **Solution:** Check the connection string and the network access to `<hub>.azure-devices.net` (AMQP, port 5671).

#### `ReferenceError: deviceId is ...` / validation error on input
- **Cause:** The input has no `deviceId` or `message`, or `message` is not a string.
- **Solution:** Make the previous node output `{ "deviceId": "...", "message": "..." }`. Convert objects to text first.

#### `DeviceNotFoundError`
- **Cause:** No device with this ID in the hub.
- **Solution:** Check the ID on the IoT Hub **Devices** page (it is case-sensitive).

#### `UnauthorizedError`
- **Cause:** Wrong key, or a policy without **Service connect**.
- **Solution:** Copy the connection string of the `service` policy again.

#### `DeviceMaximumQueueDepthExceededError`
- **Cause:** The device already has 50 messages waiting (it is offline or does not read them).
- **Solution:** Bring the device online or purge its C2D queue in the portal.

#### The device receives `"reboot"` with quotes
- **Cause:** The node stringifies the message as JSON.
- **Solution:** Parse the body as JSON on the device.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
