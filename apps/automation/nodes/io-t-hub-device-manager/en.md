---
node_id: "io-t-hub-device-manager"
title: "Azure IoT Hub - Device Manager"
description: "Manage IoT Hub device identities and twins"
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-03-11"
author: "Fusion Team"
tags:
  - integration
  - azure
  - iothub
  - device
related_nodes:
  - io-t-hub-device-status-trigger
  - io-t-hub-cloud-to-device
  - io-t-hub-device-invoke
---

# Azure IoT Hub - Device Manager

> **Category:** Integrations | **Type:** Action Node

Operations:

- `createDevice`, `deleteDevice`, `getDevice`, `listDevices`, `updateDevice`
- `getTwin`, `updateTwin`, `queryDevices`

## Configuration

Required:

- `connection.connectionString`
- `operation`

Operation-specific:

- `device` for create/update
- `deviceId` for get/delete/getTwin
- `query` for `queryDevices`
- `twinPatch` for `updateTwin`
- `pageSize` for list/query

Notes:

- SAS keys must be valid 32-byte base64 for device auth.
- `updateTwin` applies patch under reported properties.

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: List devices in an Azure IoT Hub test instance
```

Use a non-production Azure IoT Hub and a connection string with permission to read the device registry. Bind it in Fusion Secrets and select `listDevices`.

Log shows the test device identities visible to the connection.
<!-- /SECTION: workflow-example -->
