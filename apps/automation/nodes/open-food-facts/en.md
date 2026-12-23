---
node_id: "open-food-facts"
title: "OpenFoodFacts"
description: "Look up a food product by barcode using the public Open Food Facts database."
category: "Healthcare & Life Sciences"
subcategory: "OpenFoodFacts"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - food
  - nutrition
  - barcode
  - open-data
  - open-food-facts
related_nodes:
  - usda-search-foods
  - http-request
  - function
---

<!-- SECTION: header -->
# OpenFoodFacts

> **Category:** Healthcare & Life Sciences | **Subcategory:** OpenFoodFacts | **Type:** Action Node

Get the name, ingredients, nutrition values and scores of a food product from its barcode, using [Open Food Facts](https://world.openfoodfacts.org/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends a barcode to Open Food Facts and returns the matching product. No API key is required.

### Use Cases

- Show nutrition facts after scanning a barcode
- Check a product for allergens
- Add product details to a list of barcodes

> Open Food Facts is filled in by contributors. Fields can be missing or inaccurate, so do not rely on it alone for allergy or medical decisions.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `barcode` | `string` | Yes | — | Product barcode, e.g. `3017620422003` |

The barcode is always read from this field. To use a value from a previous node, bind it with an expression such as `{{input.barcode}}`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The product that was found |
| `error` | `Error` | Product not found, or the request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the product was found |
| `barcode` | `string` | The barcode you sent |
| `code` | `string` | The barcode returned by Open Food Facts |
| `status` | `number` | `1` when found |
| `status_verbose` | `string` | e.g. `product found` |
| `product` | `object` | Product details |

### Main `product` Fields

| Field | Description |
|-------|-------------|
| `product_name`, `brands`, `quantity` | Product identity |
| `categories`, `labels`, `packaging` | Classification |
| `ingredients_text`, `ingredients` | Ingredients as text and as a list |
| `allergens`, `traces` | Allergen information |
| `nutriments` | Nutrition values, e.g. `energy-kcal_100g`, `sugars_100g` |
| `nutriscore_grade`, `nova_group`, `ecoscore_grade` | Scores |
| `image_url` | Product image |

```json
{
  "success": true,
  "barcode": "3017620422003",
  "code": "3017620422003",
  "status": 1,
  "status_verbose": "product found",
  "product": {
    "product_name": "Nutella",
    "quantity": "400 g e",
    "nutriscore_grade": "e",
    "nova_group": 4,
    "nutriments": {
      "energy-kcal_100g": 539,
      "sugars_100g": 56.3
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Look Up a Product

```json
{
  "barcode": "3017620422003"
}
```

### Use a Barcode from a Previous Node

```json
{
  "barcode": "{{input.barcode}}"
}
```

### Keep Only the Useful Fields

The response is large. Add a **Function** node after this one:

```javascript
return {
  name: input.product.product_name,
  kcal: input.product.nutriments["energy-kcal_100g"],
  nutriscore: input.product.nutriscore_grade
};
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Look up a product with OpenFoodFacts
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `OpenFoodFacts request failed: Product not found: no code or invalid code`

The barcode is not valid. Check the digits, and make sure the value contains no letters.

#### A field is missing

Not every product has complete data. Handle missing values before using them.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [USDA: Search Foods](/docs/usda-search-foods) - Search foods by name
- [HTTP Request](/docs/http-request) - Call other Open Food Facts endpoints
- [Function](/docs/function) - Keep only the fields you need

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
