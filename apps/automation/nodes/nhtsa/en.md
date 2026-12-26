---
node_id: "nhtsa"
title: "NHTSA VIN Decoder"
description: "Decode a vehicle identification number (VIN) with the free API of the US NHTSA, and get the make, the model, the year and the engine of the vehicle."
category: "Web Search & Information"
subcategory: "Government"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - nhtsa
  - vin
  - vehicle
  - car
related_nodes:
  - function
  - http-request
  - google-sheets-values
  - log
---

<!-- SECTION: header -->
# NHTSA VIN Decoder

> **Category:** Web Search & Information | **Subcategory:** Government | **Type:** Action Node

Decode a vehicle identification number (VIN) with [vPIC](https://vpic.nhtsa.dot.gov/api/), the free vehicle database of the US National Highway Traffic Safety Administration (NHTSA).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A VIN is the 17-character number of a vehicle, written on the dashboard, the door frame and the registration papers. The node sends it to NHTSA and returns what the number says about the vehicle: the make, the model, the year, the factory, the body, the engine and more.

The service is free and needs no account and no key.

### Key Features

- **No key:** The NHTSA API is public and free
- **Ready-to-use fields:** The main values are in `decoded`, with simple names such as `make` and `modelYear`
- **All the data:** The full list of NHTSA, about 140 values, is in `results`

### Use Cases

- Fill in the make, the model and the year of a car from its VIN in a sales or insurance form
- Check that the VIN given by a customer matches the car that they describe
- Add the vehicle details to a list of cars in a spreadsheet

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **NHTSA VIN Decoder** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **NHTSA VIN Decoder** node, and type a VIN in **Vin**, such as `1HGCM82633A004352`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the vehicle.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Vin | `vin` | `string` | ✅ Yes | — | The vehicle identification number, 17 letters and digits: `1HGCM82633A004352` |

To decode the VIN of the previous step, click **Expression** in **Vin** and choose it, such as `input.vin`.

NHTSA knows mainly the vehicles sold in the United States. For other vehicles, many values can stay empty.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. **Vin** can read the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The vehicle |
| `error` | `Error` | The VIN is empty or wrong, or NHTSA did not answer |

### Output Structure

```json
{
  "success": true,
  "vin": "1HGCM82633A004352",
  "count": 141,
  "results": [
    { "Variable": "Make", "Value": "HONDA", "ValueId": "474", "VariableId": 26 }
  ],
  "decoded": {
    "make": "HONDA",
    "model": "Accord",
    "modelYear": "2003",
    "manufacturer": "AMERICAN HONDA MOTOR CO., INC.",
    "plantCountry": "UNITED STATES (USA)",
    "plantState": "OHIO",
    "plantCity": "MARYSVILLE",
    "vehicleType": "PASSENGER CAR",
    "bodyClass": "Coupe",
    "driveType": null,
    "engineConfiguration": "V-Shaped",
    "engineCylinders": "6",
    "engineDisplacement": "2.998832712",
    "fuelTypePrimary": "Gasoline",
    "transmissionStyle": "Automatic",
    "doors": "2",
    "gvwr": "Class 1C: 4,001 - 5,000 lb (1,814 - 2,268 kg)",
    "trim": "EX-V6",
    "series": null
  }
}
```

| Field | Description |
|-------|-------------|
| `decoded` | The main values. A value that NHTSA does not have is `null` |
| `decoded.engineDisplacement` | The size of the engine, in liters |
| `decoded.gvwr` | The class of the gross vehicle weight rating |
| `results` | All the values of NHTSA, each with its `Variable` name and its `Value` |
| `count` | The number of values in `results` |

All the values are text, numbers included. An empty value means that NHTSA has no data for it, not that the vehicle does not have this part.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Decode a VIN

| Field | Value |
|-------|-------|
| Vin | `1HGCM82633A004352` |

The car is in `decoded`: a 2003 Honda Accord coupe with a V6 gasoline engine.

---

### Example: Read a Value That Is Not in `decoded`

All the values of NHTSA are in `results`. A **Function** node after the NHTSA node finds one by its name:

```javascript
const value = (name) => input.results.find((item) => item.Variable === name)?.Value;
return {
  vin: input.vin,
  airbags: value("Front Air Bag Locations"),
  abs: value("Anti-lock Braking System (ABS)"),
  checkDigit: value("Error Text"),
};
```

`Error Text` tells if the check digit of the VIN is right, such as `0 - VIN decoded clean. Check Digit (9th position) is correct`.

---

### Example: Decode the VIN of a Form

A form sends `{ "vin": "1HGCM82633A004352", "email": "client@example.com" }`.

| Field | Value |
|-------|-------|
| Vin | **Expression** → `input.vin` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Decode a VIN with NHTSA
```

Start the workflow and click the **Manual Trigger**. The **Function** node keeps the year, the make, the model, the body, the fuel and the country of the factory, and the **Log** node shows them. No key is needed.

### Common Patterns

- **Form to spreadsheet:** Webhook → NHTSA VIN Decoder → Function → Google Sheets Values
- **Check a VIN:** NHTSA VIN Decoder → If-Else on `decoded.make` → reply to the customer

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Most values are `null`

**Cause:** NHTSA has little data on this vehicle, often because it was not sold in the United States.

**Solution:** Look in `results` for the values that NHTSA has. For other vehicles, use another VIN service with an **HTTP Request** node.

#### The model is wrong or empty for a recent car

**Cause:** The maker has not sent the data of this model to NHTSA yet.

**Solution:** Try again later, or check the year in `decoded.modelYear`.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Incomplete VIN`, `Check Digit` | The VIN is too short or has a wrong character. All the messages of the node start with `NHTSA VIN decode failed:` | Check the 17 characters of the VIN. It never has the letters `I`, `O` and `Q` |
| `NHTSA API error:` and a number from `500` | The NHTSA service has a problem | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Keep only the values that you need
- [HTTP Request](/docs/http-request) - Call the other parts of the vPIC API
- [Google Sheets Values](/docs/google-sheets-values) - Save the vehicles in a spreadsheet
- [Log](/docs/log) - Show the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
