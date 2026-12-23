---
node_id: "inventory-logistics"
title: "Inventory & Logistics Logic"
description: "Inventory and shipping calculations: EOQ, reorder point, ABC analysis, inventory aging, volume check, vendor score, landed cost and dimensional weight."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - inventory
  - logistics
  - supply-chain
  - eoq
  - calculator
related_nodes:
  - http-request
---

<!-- SECTION: overview -->
# Inventory & Logistics Logic

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Run common **inventory and logistics calculations** inside a workflow. The node does the math locally: no account, key or external service is needed.

| Operation | What it gives |
|-----------|---------------|
| `eoq` | Best order quantity |
| `rop` | Reorder point and safety stock |
| `abcAnalysis` | A / B / C class of each item by value |
| `inventoryAging` | Days since an item arrived |
| `binPacking` | Whether items fit in a container, by volume |
| `vendorScorecard` | Supplier score from delivery and quality |
| `landedCost` | Total cost with freight, insurance and customs |
| `dimWeight` | Dimensional (volume) weight of a parcel |

### Use Cases

- **Purchasing:** Compute how much to order and when, from ERP or spreadsheet data.
- **Stock review:** Classify products by value and flag old stock.
- **Shipping:** Estimate the billable weight of parcels and the real cost of imported goods.
- **Suppliers:** Score vendors every month from delivery and quality rates.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

Choose the `operation`; only the parameters of that operation are shown.

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | One of the operations above. Default `eoq`. |
| `annualDemand` | `number` | `eoq` | Yes | Units needed per year. |
| `orderCost` | `number` | `eoq` | Yes | Cost of placing one order. |
| `holdingCost` | `number` | `eoq` | Yes | Cost of keeping one unit for a year. Must not be `0`. |
| `avgDailyUsage` | `number` | `rop` | Yes | Average units used per day. |
| `leadTimeDays` | `number` | `rop` | Yes | Average delivery time in days. |
| `maxDailyUsage` | `number` | `rop` | No | Highest daily usage, for safety stock. |
| `maxLeadTime` | `number` | `rop` | No | Longest delivery time in days, for safety stock. |
| `inventoryList` | `array` | `abcAnalysis` | Yes | Items `{ id, cost, usage }` (at least one). |
| `arrivalDate` | `string` | `inventoryAging` | Yes | ISO date, e.g. `2026-10-01` or `2026-10-01T08:00:00Z`. |
| `containerVol` | `number` | `binPacking` | Yes | Container volume (same unit as the items, cubed). Must be above `0`. |
| `items` | `array` | `binPacking` | Yes | Items `{ l, w, h }` (at least one). |
| `onTimePct` | `number` | `vendorScorecard` | Yes | On-time deliveries, 0 to 100. |
| `defectFreePct` | `number` | `vendorScorecard` | Yes | Deliveries without defects, 0 to 100. |
| `w1` / `w2` | `number` | `vendorScorecard` | No | Weights, 0 to 1. Defaults `0.6` / `0.4`. |
| `unitPrice`, `freight`, `insurance`, `customs` | `number` | `landedCost` | Yes | Cost parts. |
| `l`, `w`, `h` | `number` | `dimWeight` | Yes | Parcel size in inches. |
| `dimFactor` | `number` | `dimWeight` | No | Divisor, default `139`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.annualDemand }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result of the chosen operation (see below). |
| `error` | `Error` | Invalid parameters, e.g. `Holding cost cannot be zero`. |

### Operations and Output Examples

#### `eoq`: Economic Order Quantity (EOQ)

Best quantity to order each time, to keep ordering and holding costs as low as possible. Formula: √(2 × annualDemand × orderCost ÷ holdingCost).

**Configuration:**

```json
{
  "operation": "eoq",
  "annualDemand": 12000,
  "orderCost": 50,
  "holdingCost": 2
}
```

**Output:**

```json
{
  "eoq": 774.5966692414834,
  "unit": "units"
}
```

#### `rop`: Reorder Point (ROP)

Stock level at which to place a new order. reorderPoint = avgDailyUsage × leadTimeDays + safetyStock. When maxDailyUsage and maxLeadTime are both set, safetyStock = maxDailyUsage × maxLeadTime − avgDailyUsage × leadTimeDays (never below 0); otherwise it is 0.

**Configuration:**

```json
{
  "operation": "rop",
  "avgDailyUsage": 20,
  "leadTimeDays": 7,
  "maxDailyUsage": 30,
  "maxLeadTime": 10
}
```

**Output:**

```json
{
  "reorderPoint": 300,
  "safetyStock": 160,
  "unit": "units"
}
```

#### `abcAnalysis`: ABC Analysis

Ranks items by value (cost × usage). Items making the first 80% of total value are **A**, up to 95% **B**, the rest **C**.

**Configuration:**

```json
{
  "operation": "abcAnalysis",
  "inventoryList": [
    {
      "id": "SKU-001",
      "cost": 120,
      "usage": 500
    },
    {
      "id": "SKU-002",
      "cost": 15,
      "usage": 800
    },
    {
      "id": "SKU-003",
      "cost": 45,
      "usage": 60
    },
    {
      "id": "SKU-004",
      "cost": 2,
      "usage": 1000
    }
  ]
}
```

**Output:**

```json
{
  "categorized": [
    {
      "id": "SKU-001",
      "cost": 120,
      "usage": 500,
      "value": 60000,
      "category": "A",
      "cumulativePercentage": 78.22685788787483
    },
    {
      "id": "SKU-002",
      "cost": 15,
      "usage": 800,
      "value": 12000,
      "category": "B",
      "cumulativePercentage": 93.8722294654498
    },
    {
      "id": "SKU-003",
      "cost": 45,
      "usage": 60,
      "value": 2700,
      "category": "C",
      "cumulativePercentage": 97.39243807040417
    },
    {
      "id": "SKU-004",
      "cost": 2,
      "usage": 1000,
      "value": 2000,
      "category": "C",
      "cumulativePercentage": 100.0
    }
  ],
  "summary": {
    "categoryA": 1,
    "categoryB": 1,
    "categoryC": 2
  }
}
```

#### `inventoryAging`: Inventory Aging

Number of full days since the arrival date, up to now.

**Configuration:**

```json
{
  "operation": "inventoryAging",
  "arrivalDate": "2026-10-01"
}
```

**Output:**

```json
{
  "ageInDays": 83,
  "arrivalDate": "2026-10-01T00:00:00.000Z",
  "currentDate": "2026-12-23T17:10:00.000Z"
}
```

#### `binPacking`: Bin Packing (volume check)

Adds the volumes of the items (l × w × h) and compares the total with the container volume. It checks the volume only, not whether the shapes really fit together.

**Configuration:**

```json
{
  "operation": "binPacking",
  "containerVol": 5000,
  "items": [
    {
      "l": 10,
      "w": 10,
      "h": 10
    },
    {
      "l": 20,
      "w": 10,
      "h": 5
    }
  ]
}
```

**Output:**

```json
{
  "fits": true,
  "utilization": 40.0,
  "totalItemVolume": 2000,
  "containerVolume": 5000,
  "unit": "percentage"
}
```

#### `vendorScorecard`: Vendor Scorecard

Weighted score from 0 to 100: onTimePct × w1 + defectFreePct × w2. Defaults: w1 = 0.6, w2 = 0.4. Use weights that add up to 1.

**Configuration:**

```json
{
  "operation": "vendorScorecard",
  "onTimePct": 95,
  "defectFreePct": 98
}
```

**Output:**

```json
{
  "score": 96.2,
  "onTimeWeight": 0.6,
  "defectFreeWeight": 0.4,
  "unit": "score (0-100)"
}
```

#### `landedCost`: Landed Cost

Total cost of a unit once delivered: unitPrice + freight + insurance + customs. Use values for the same quantity (e.g. all per unit).

**Configuration:**

```json
{
  "operation": "landedCost",
  "unitPrice": 25,
  "freight": 3.5,
  "insurance": 0.4,
  "customs": 2.1
}
```

**Output:**

```json
{
  "landedCost": 31,
  "breakdown": {
    "unitPrice": 25,
    "freight": 3.5,
    "insurance": 0.4,
    "customs": 2.1
  }
}
```

#### `dimWeight`: Dimensional Weight

Billable volume weight of a parcel: (l × w × h in inches) ÷ dimFactor, in pounds. Default dimFactor 139 (UPS/FedEx daily rates); 166 for retail rates.

**Configuration:**

```json
{
  "operation": "dimWeight",
  "l": 20,
  "w": 16,
  "h": 12
}
```

**Output:**

```json
{
  "dimensionalWeight": 27.62589928057554,
  "dimFactor": 139,
  "dimensions": {
    "length": 20,
    "width": 16,
    "height": 12
  },
  "unit": "pounds (lbs)"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compute the economic order quantity
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Inventory & Logistics Node:** Computes the EOQ.
3. **Log Node:** Displays the result.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- All calculations run inside Fusion; no data leaves the server.
- Results are estimates based on standard formulas: check them before making purchasing or shipping commitments.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Holding cost cannot be zero`
- **Cause:** `holdingCost` is `0` in `eoq`.
- **Solution:** Set a holding cost above `0`.

#### `utilization` is `Infinity` or `null`
- **Cause:** `containerVol` is `0` in `binPacking`.
- **Solution:** Set a container volume above `0`.

#### `value`-based percentages are `NaN` in `abcAnalysis`
- **Cause:** All items have a cost or usage of `0`.
- **Solution:** Give at least one item a value above `0`.

#### `Invalid time value` in `inventoryAging`
- **Cause:** `arrivalDate` is not a valid date.
- **Solution:** Use the ISO format `YYYY-MM-DD`.

#### The dimensional weight does not match the carrier invoice
- **Cause:** The node does not round; carriers round the size and the weight up to the next whole number, and their factor may differ.
- **Solution:** Round up the result and use your carrier's `dimFactor`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: eight inventory and logistics operations with formulas and examples |

<!-- /SECTION: changelog -->
