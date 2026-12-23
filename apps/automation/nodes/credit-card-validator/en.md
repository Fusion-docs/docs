---
node_id: "credit-card-validator"
title: "Credit Card Validator"
description: "Check card numbers with the Luhn algorithm, detect the card brand, check expiry dates and CVV format, and mask card numbers."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - credit-card
  - validation
  - luhn
  - payments
  - business-utils
related_nodes:
  - banking-validator
  - checksum-calculator
---

<!-- SECTION: overview -->
# Credit Card Validator

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Check the **format** of payment card data before sending it further: **Luhn** checksum of the number, card **brand**, **expiry date** and **CVV length**. The node can also **mask** a number to keep only the last four digits. Everything runs locally: no external service is called.

> This node checks the format only. It does **not** tell whether a card exists, is active or has funds; only a payment provider can do that.

### Use Cases

- **Form checks:** Catch typing errors in a card number before calling a payment provider.
- **Masking:** Store or display only `************1111` in logs, tickets or CRM records.
- **Routing:** Pick a flow depending on the card brand.
- **Tests:** Validate test card numbers in QA workflows.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `validateCard` (default), `detectCardType`, `validateExpiry`, `validateCVV` or `maskCardNumber`. |
| `cardNumber` | `string` | `validateCard`, `detectCardType`, `maskCardNumber` | Yes | Card number; spaces and dashes are allowed. |
| `month` | `number` | `validateExpiry` | Yes | Expiry month, 1 to 12. |
| `year` | `number` | `validateExpiry` | Yes | Expiry year, `2027` or `27`. |
| `cvv` | `string` | `validateCVV` | Yes | Security code. |
| `cardType` | `string` | `validateCVV` | No | Card brand; `amex` expects 4 digits, any other value 3. Default `visa`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.cardNumber }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result. `success` is `true` when the check ran; read `valid` for the answer. When a required value is missing, the node still answers here with `success: false` and an `error` message. |

Missing value example:

```json
{
  "success": false,
  "error": "Card number is required"
}
```

### Operations and Output Examples

The examples use public **test card numbers**.

#### `validateCard`: Validate a card number

Checks the number with the **Luhn** checksum and detects the brand. Spaces and dashes are removed.

**Configuration:**

```json
{
  "operation": "validateCard",
  "cardNumber": "4111 1111 1111 1111"
}
```

**Output:**

```json
{
  "success": true,
  "valid": true,
  "cardType": "visa",
  "number": "4111111111111111",
  "masked": "************1111",
  "lastFour": "1111"
}
```

#### `detectCardType`: Detect the brand

Returns `visa`, `mastercard`, `amex`, `discover`, `diners`, `jcb` or `unknown`, from the first digits and the length.

**Configuration:**

```json
{
  "operation": "detectCardType",
  "cardNumber": "3782-822463-10005"
}
```

**Output:**

```json
{
  "success": true,
  "cardType": "amex",
  "cardNumber": "378282246310005"
}
```

#### `validateExpiry`: Check the expiry date

A card is valid until the end of its expiry month. A 2-digit year (`27`) is read as `2027`.

**Configuration:**

```json
{
  "operation": "validateExpiry",
  "month": 8,
  "year": 27
}
```

**Output:**

```json
{
  "success": true,
  "valid": true,
  "expired": false,
  "month": 8,
  "year": 2027
}
```

#### `validateCVV`: Check the CVV format

Checks only the format: **4 digits** when `cardType` is `amex`, **3 digits** otherwise.

**Configuration:**

```json
{
  "operation": "validateCVV",
  "cvv": "1234",
  "cardType": "amex"
}
```

**Output:**

```json
{
  "success": true,
  "valid": true,
  "expectedLength": 4,
  "provided": "1234"
}
```

#### `maskCardNumber`: Mask a card number

Replaces every digit except the last four with `*`.

**Configuration:**

```json
{
  "operation": "maskCardNumber",
  "cardNumber": "5555 5555 5555 4444"
}
```

**Output:**

```json
{
  "success": true,
  "original": "5555 5555 5555 4444",
  "masked": "************4444"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Validate a card number
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Credit Card Validator Node:** Checks the number.
3. **Log Node:** Displays the result.

To act on the answer, add a condition on `valid` after the node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Card numbers and CVV codes are highly sensitive payment data (PCI DSS). Use **test numbers** during development, and avoid processing real card data in workflows unless your platform is approved for it.

- `validateCard` and `detectCardType` return the **full number** (`number`, `cardNumber`), `maskCardNumber` returns it in `original`, and `validateCVV` returns the code in `provided`. Do not send these outputs to **Log** nodes, emails, databases or AI nodes: keep only `masked`, `lastFour`, `cardType` and `valid`.
- Never store a CVV.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `success: false` with `Card number is required` / `Month and year are required` / `CVV is required`
- **Cause:** The value for the chosen operation is empty.
- **Solution:** Set the parameter, or check the expression that fills it.

#### `valid: false` with `Card number must contain only digits`
- **Cause:** The number contains letters or other characters than spaces and dashes.
- **Solution:** Clean the value before the node.

#### `cardType` is `unknown` for a real card
- **Cause:** The brand is not supported, or it is a Mastercard starting with `2` (range 2221–2720), which the node does not recognize.
- **Solution:** Use `valid` (Luhn) to check the number; do not rely on the brand for these cards.

#### A short number like `0` is `valid: true`
- **Cause:** The Luhn check does not look at the length.
- **Solution:** Also check that `cardType` is not `unknown`, or check the length (13 to 19 digits) before the node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: Luhn check, brand detection, expiry, CVV and masking |

<!-- /SECTION: changelog -->
