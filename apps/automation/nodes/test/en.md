---
node_id: "test"
title: "Test Node"
description: "See what a step receives, and try how the fields of a form show and hide."
category: "Utilities & Misc"
subcategory: "General Utilities"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - test
  - debug
  - form
  - development
related_nodes:
  - function
  - generate-uuid
---

<!-- SECTION: header -->
# Test Node

> **Category:** Utilities & Misc | **Subcategory:** General Utilities | **Type:** Action Node

A node for tests. It returns its settings and the data it receives, and does nothing else. It works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node is useful in two cases:

- **You build a workflow.** Put the node after a step to see exactly what this step sends.
- **You develop nodes for Fusion.** The form has every kind of show-and-hide rule, so you can check that a form follows them.

The node does not change anything and does not call any service.

### Key Features

- **Shows the input:** The data received is in the result
- **Shows the settings:** The values of the form are in the result, with their defaults
- **All the rules in one form:** One switch, several switches, lists and groups

### Use Cases

- Check the data between two steps
- Try a new form in Fusion
- Check that a workflow starts and runs

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Test Node** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Test Node**, leave the fields as they are and save.
3. Start the workflow, then click the **Manual Trigger**.
4. The **Log** node shows `TestNode executed successfully`, the settings and the data received.

To see the data of a step, connect this step to the **Test Node**. No setting is needed.

### Switches

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Enable Primary Input | `enablePrimaryInput` | `string` | ✅ Yes | `false` | The first switch: `true` or `false` |
| Enable Secondary Input | `enableSecondaryInput` | `string` | ✅ Yes | `false` | The second switch |
| Enable Tertiary Input | `enableTertiaryInput` | `string` | ✅ Yes | `false` | The third switch |

### Fields That Depend on the Switches

These fields hold a text. They are hidden at first. When a field is visible, it is required: type any text in it.

| Field in the form | Name | Visible when |
|-------------------|------|--------------|
| Show When Primary Enabled | `showWhenPrimaryEnabled` | The first switch is `true` |
| Show When Primary And Secondary Enabled | `showWhenPrimaryAndSecondaryEnabled` | The first and the second are `true` |
| Show When Any Toggle Enabled | `showWhenAnyToggleEnabled` | At least one is `true` |
| Show When Two Of Three Enabled | `showWhenTwoOfThreeEnabled` | At least two are `true` |
| Show Only When All Toggles Enabled | `showOnlyWhenAllTogglesEnabled` | The three are `true` |
| Complex Nested Logic Example | `complexNestedLogicExample` | The second is `true`, or the first and the third are `true` |
| Deep Logic Stress Test | `deepLogicStressTest` | At least two are `true` |

### Fields Inside Lists and Groups

**Array Items** (`arrayItems`). Click **Add Item** to add an item.

| Field in the form | Name | Rule |
|-------------------|------|------|
| Enable Item Value | `enableItemValue` | The switch of this item |
| Show Value When Item Enabled | `showValueWhenItemEnabled` | Visible when the switch of this item is `true` |
| Nested Group → Show Nested Value When Item Enabled | `nestedGroup.showNestedValueWhenItemEnabled` | Visible when the switch of this item and **Enable Primary Input** are `true` |

**Parent Scope Example** (`parentScopeExample`).

| Field in the form | Name | Rule |
|-------------------|------|------|
| Enable Parent Feature | `enableParentFeature` | The switch of this group |
| Nested Level → Show When Parent Enabled | `nestedLevel.showWhenParentEnabled` | Visible when the switch of this group is `true` |
| Nested Level → Deep Nested Level → Show When Ancestor Enabled | `nestedLevel.deepNestedLevel.showWhenAncestorEnabled` | Visible when the switch of this group is `true` |

**Array Depends On First Item** (`arrayDependsOnFirstItem`). Click **Add Item** to add an item.

| Field in the form | Name | Rule |
|-------------------|------|------|
| Enable First Item | `enableFirstItem` | The switch. Only the one of the first item counts |
| Show When First Item Enabled | `showWhenFirstItemEnabled` | Visible in every item when the switch of the first item is `true` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | The data to show in the result |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The settings and the data received |
| `error` | `Error` | A visible field is empty |

### Output Structure

```json
{
  "message": "TestNode executed successfully",
  "config": {
    "enablePrimaryInput": "false",
    "enableSecondaryInput": "false",
    "enableTertiaryInput": "false",
    "arrayItems": [],
    "parentScopeExample": {
      "enableParentFeature": "false",
      "nestedLevel": { "deepNestedLevel": {} }
    },
    "arrayDependsOnFirstItem": []
  },
  "inputData": { "a": 1 },
  "sessionData": { "id": "session-1798044871062-1a947081" }
}
```

| Field | Description |
|-------|-------------|
| `message` | Always the same text |
| `config` | The values of the form. A hidden field is not there |
| `inputData` | The data of the previous step |
| `sessionData` | The ID of this run |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: See What a Step Sends

The previous step returns `{"a": 1}`.

1. Connect it to the **Test Node**, and the **Test Node** to **Log**.
2. Start the workflow and run it.

In the **Log** node, `inputData` is `{"a": 1}`.

---

### Example: Try a Rule with One Switch

1. Choose `true` in **Enable Primary Input**. Two fields appear.
2. Type `hello` in **Show When Primary Enabled** and `any` in **Show When Any Toggle Enabled**, then save.

In the result, `config` has:

```json
{
  "enablePrimaryInput": "true",
  "showWhenPrimaryEnabled": "hello",
  "showWhenAnyToggleEnabled": "any"
}
```

---

### Example: Try a Rule Inside a List

1. In **Array Items**, click **Add Item** twice.
2. In the first item, choose `true` in **Enable Item Value**. The field **Show Value When Item Enabled** appears in this item only.
3. Type `x` in it and save.

In the result, `arrayItems` is:

```json
[
  { "enableItemValue": "true", "showValueWhenItemEnabled": "x", "nestedGroup": {} },
  { "enableItemValue": "false", "nestedGroup": {} }
]
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: See the data a step receives
```

Start the workflow, then click the **Manual Trigger**. The settings and the data received appear in the **Log** node.

### Common Patterns

- **Check a step:** any step → Test Node → Log
- **Check a trigger:** Webhook Trigger → Test Node → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The node fails after a switch is set to `true`

**Cause:** New fields appeared, and they are empty.

**Solution:** Type a text in each visible field, or set the switch back to `false`.

#### Private data appears in the result

**Cause:** The node returns everything it receives.

**Solution:** Remove the node from the workflow when the test is finished.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `showWhenPrimaryEnabled: This field is required` | A visible field is empty. The message starts with the name of the field | Type a text in this field |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Change the data with your own code
- [Generate UUID](/docs/generate-uuid) - Create a unique ID

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
