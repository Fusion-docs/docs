---
node_id: "azure-io-t-hub"
title: "Azure IoT Hub"
description: "List, read, create, update and delete Azure IoT Hub resources, and check if a hub name is free."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - iot
  - iot-hub
  - management
related_nodes:
  - io-t-hub-device-manager
  - io-t-hub-cloud-to-device
---

<!-- SECTION: header -->
# Azure IoT Hub

> **Category:** Integrations | **Type:** Action Node

Manage the [Azure IoT Hub](https://azure.microsoft.com/products/iot-hub) resources of a subscription.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Azure IoT Hub** node calls the Azure Resource Manager API (`Microsoft.Devices/IotHubs`). It works on the hubs themselves, not on devices: to manage devices or send messages, see the related nodes.

### Key Features

- **listIoTHubs:** all hubs of the subscription
- **getIoTHub:** details of one hub: SKU, location, host name, state
- **createOrUpdateIoTHub:** create a hub or change its settings
- **deleteIoTHub:** delete a hub
- **checkNameAvailability:** check that a hub name is free

### Use Cases

- Inventory the IoT hubs of a subscription
- Create a hub for each new site or customer
- Check a name before creating a hub

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `string` | ✅ Yes | — | Azure Resource Manager access token |
| `subscriptionId` | `string` | ✅ Yes | — | Azure subscription ID |
| `apiVersion` | `string` | ❌ No | `2019-11-04` | API version of `Microsoft.Devices` |
| `operation` | `enum` | ✅ Yes | `listIoTHubs` | `listIoTHubs`, `getIoTHub`, `createOrUpdateIoTHub`, `deleteIoTHub` or `checkNameAvailability` |
| `resourceGroupName` | `string` | ✅ Yes* | — | Resource group of the hub |
| `resourceName` | `string` | ✅ Yes* | — | Name of the hub |
| `iotHubData` | `object` | ✅ Yes* | — | `createOrUpdateIoTHub`: body of the hub, as in the [Azure REST API](https://learn.microsoft.com/rest/api/iothub/iot-hub-resource/create-or-update) |
| `nameToCheck` | `string` | ✅ Yes* | — | `checkNameAvailability`: name to check |

\* Only for the operations that use it.

### Get an Access Token

The node takes an Azure Resource Manager token (`https://management.azure.com`). With the Azure CLI:

```bash
az login
az account get-access-token --resource https://management.azure.com --query accessToken -o tsv
```

The token is valid for about one hour. The account needs a role on the subscription, such as **Reader** to read and **Contributor** to create or delete.

To find the subscription ID: Azure portal → **Subscriptions**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Response of the Azure API |
| `error` | `object` | `Azure IoT Hub API error (<status>): <text>` |

### Output Example (`listIoTHubs`)

```json
{
  "value": [
    {
      "id": "/subscriptions/…/resourceGroups/iot-rg/providers/Microsoft.Devices/IotHubs/factory-hub",
      "name": "factory-hub",
      "location": "westeurope",
      "sku": { "name": "S1", "tier": "Standard", "capacity": 1 },
      "properties": { "state": "Active", "hostName": "factory-hub.azure-devices.net" }
    }
  ]
}
```

`checkNameAvailability` returns `{ "nameAvailable": true }`, or `false` with a `reason` and a `message`. `deleteIoTHub` returns `{ "success": true }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Check a Name

```json
{
  "accessToken": "",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "operation": "checkNameAvailability",
  "nameToCheck": "factory-hub-paris"
}
```

### Example: Create a Free Hub

```json
{
  "accessToken": "",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "operation": "createOrUpdateIoTHub",
  "resourceGroupName": "iot-rg",
  "resourceName": "factory-hub-paris",
  "iotHubData": {
    "location": "westeurope",
    "sku": { "name": "F1", "capacity": 1 }
  }
}
```

Azure creates the hub in the background: `properties.state` is `Activating` first, then `Active`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Azure IoT hubs
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Azure IoT Hub** lists the IoT hubs of the subscription.
3. **Log** shows the hubs.

Set the access token and the subscription ID, then run the workflow.

### Common Patterns

- **checkNameAvailability → If → createOrUpdateIoTHub**: create the hub only if the name is free
- **listIoTHubs → Log / Email**: weekly inventory

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `(401): Unauthorized`

**Cause:** The token is missing, wrong or expired (after about one hour).

**Solution:** Get a new token with `az account get-access-token`.

#### `(403): Forbidden`

**Cause:** The account has no role that allows this action on the subscription or resource group.

**Solution:** Give it **Reader** (read) or **Contributor** (create, delete) in **Access control (IAM)**.

#### `(404): Not Found`

**Cause:** Wrong subscription ID, resource group or name.

**Solution:** Check the names in the Azure portal. They are case-insensitive but must exist.

#### `(400): Bad Request` on create

**Cause:** `iotHubData` is missing `location` or `sku`, or the SKU does not exist (only one free `F1` hub per subscription).

**Solution:** Send at least `location` and `sku`. Check the name first with `checkNameAvailability`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [IoT Hub Device Manager](/docs/io-t-hub-device-manager) - Manage the devices of a hub
- [IoT Hub Cloud to Device](/docs/io-t-hub-cloud-to-device) - Send a message to a device
- [IoT Hub Device to Cloud Trigger](/docs/io-t-hub-device-to-cloud-trigger) - Start a workflow on device messages

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
