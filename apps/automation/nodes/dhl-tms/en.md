---
node_id: "dhl-tms"
title: "DHL TMS"
description: "Create, update and cancel the transport orders of DHL Supply Chain."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - dhl
  - transport
  - order
  - logistics
related_nodes:
  - dhl
  - function
  - http-request
---

<!-- SECTION: header -->
# DHL TMS

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Send your transport orders to [DHL Supply Chain](https://developer.dhl.com/api-reference/transportation-management).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

TMS means *Transport Management System*. An **order** asks DHL Supply Chain to move goods from one place to another. The node creates, updates or cancels one order.

This node is only for the customers of DHL Supply Chain. To follow a parcel, use the [DHL](/docs/dhl) node.

### Use Cases

- Create a transport order when a sale is confirmed
- Change the delivery address of an order
- Cancel the transport of a cancelled sale

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Ask your DHL Supply Chain contact for these values:

- A user name and a password. The test and the real environments have different ones
- Your `facilityId` and your `customerId`
- The guide of your TMS, which says the fields that you must send

1. Drag a **Manual Trigger**, a **DHL TMS** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **DHL TMS** node. Fill in **Username** and **Password**. Keep the operation `Create Order`.
3. In **Order Data**, write the order, as in the example below.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the answer of DHL.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Username | `username` | `string` | ✅ Yes | — | The user name given by DHL |
| Password | `password` | `string` | ✅ Yes | — | The password given by DHL |
| Base URL | `baseUrl` | `string` | ❌ No | `https://dsc.api-sandbox.dhl.com` | The test address. For real orders, type `https://dsc.api.dhl.com` |
| Operation | `operation` | `string` | ✅ Yes | `Create Order` | `Create Order`, `Update Order` or `Delete Order` |
| Order Data | `orderData` | `string` | For `Create Order` and `Update Order` | — | The order, as a JSON text: see below |
| Facility ID | `facilityId` | `string` | For `Delete Order` | — | The DHL site: `AU_0195` |
| Customer ID | `customerId` | `string` | For `Delete Order` | — | Your customer number at DHL |
| Order Number | `orderNumber` | `string` | For `Delete Order` | — | The number of the order to cancel |

### Fields of the Order

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `facilityId` | `string` | ✅ Yes | The DHL site |
| `customerId` | `string` | ✅ Yes | Your customer number at DHL |
| `orderNumber` | `string` | ✅ Yes | Your own order number |
| `orderType` | `string` | It depends on your TMS | The type of the order: `CustomerOrder` |
| `pickupDate` | `string` | It depends on your TMS | The local date and time: `2027-01-15T09:00:00` |
| `expectedDeliveryDate` | `string` | It depends on your TMS | The local date and time: `2027-01-17T18:00:00` |
| `shipperAddress` | `object` | It depends on your TMS | Where the goods leave from: `name`, `addressLine1`, `city`, `postCode`, `countryCode` |
| `receiverAddress` | `object` | It depends on your TMS | Where the goods go, with the same fields |
| `lineItems` | `array` | It depends on your TMS | The goods. Each item has a `quantity` |

The [DHL page](https://developer.dhl.com/api-reference/transportation-management) lists all the fields.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of DHL |
| `error` | `Error` | A field is missing, the order is not a correct JSON, or DHL refused it |

### Output Structure

**`Create Order` and `Update Order`:** `data` contains the order.

```json
{
  "success": true,
  "operation": "Create Order",
  "data": {
    "facilityId": "AU_0195",
    "customerId": "CI1234546",
    "orderNumber": "54321",
    "orderType": "CustomerOrder"
  },
  "statusCode": 200
}
```

**`Delete Order`:**

```json
{
  "success": true,
  "operation": "Delete Order",
  "data": { "status": "Order cancelled successfully", "detail": "order/1234" },
  "statusCode": 200
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create an Order

| Field | Value |
|-------|-------|
| Operation | `Create Order` |
| Order Data | The text below |

```json
{
  "facilityId": "AU_0195",
  "customerId": "CI1234546",
  "orderNumber": "54321",
  "orderType": "CustomerOrder",
  "pickupDate": "2027-01-15T09:00:00",
  "receiverAddress": {
    "name": "Sara Alami",
    "addressLine1": "123 Another Road",
    "city": "Springfield",
    "countryCode": "AU"
  },
  "lineItems": [{ "quantity": 2 }]
}
```

---

### Example: Use the Order of an Earlier Step

**Order Data** needs a text. Prepare it in a **Function** node before the **DHL TMS** node:

```javascript
const order = {
  facilityId: "AU_0195",
  customerId: "CI1234546",
  orderNumber: input.orderNumber,
};

return { text: JSON.stringify(order) };
```

In the **DHL TMS** node, next to **Order Data**, click **Expression**, open **Function**, then `success`, and choose `text`.

---

### Example: Cancel an Order

| Field | Value |
|-------|-------|
| Operation | `Delete Order` |
| Facility ID | `AU_0195` |
| Customer ID | `CI1234546` |
| Order Number | `54321` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a transport order
```

Type your user name and password in the **DHL TMS** node. In the **Function** node, type your `facilityId`, your `customerId` and the details of the order. Start the workflow and click the **Manual Trigger**. The **Log** node shows the answer of DHL.

### Common Patterns

- **New sale:** Webhook Trigger → Function → DHL TMS (`Create Order`) → Log
- **Cancelled sale:** Webhook Trigger → DHL TMS (`Delete Order`) → message to the customer

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `DHL TMS username is required`, `DHL TMS password is required` | The field is empty | Fill it in |
| `orderData is required` | **Order Data** is empty | Write the order |
| `Invalid JSON in orderData` | The text is not a correct JSON | Check the quotes and the commas, or use `JSON.stringify` in a **Function** node |
| `facilityId, customerId, and orderNumber are required` | A field of `Delete Order` is empty | Fill in all three |
| `status: 400` | DHL refused a value of the order | Read the end of the message, and check the guide of your TMS |
| `status: 401` | The user name or the password is wrong | Check that they belong to this environment |
| `status: 403` | Your account cannot use this site or this customer number | Check `facilityId` and `customerId` with DHL |
| `status: 404` | The order does not exist | Check **Order Number** |
| `status: 429` | Too many requests in a short time | Wait, then try again |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DHL](/docs/dhl) - Track a DHL parcel
- [Function](/docs/function) - Prepare the order
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
