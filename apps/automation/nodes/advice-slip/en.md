---
node_id: "advice-slip"
title: "Advice Slip"
description: "Get a random piece of advice, in English."
category: "Utilities & Misc"
subcategory: "Quotes"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - advice
  - quote
  - random
  - fun
  - message
related_nodes:
  - dad-jokes
  - function
  - http-request
---

<!-- SECTION: header -->
# Advice Slip

> **Category:** Utilities & Misc | **Subcategory:** Quotes | **Type:** Action Node

Get a short piece of advice from [Advice Slip](https://api.adviceslip.com). The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

On every run, the node returns one short sentence, chosen at random by the service. There is nothing to configure.

### Key Features

- **Nothing to fill in:** Add the node and run it
- **A different answer each time:** The service chooses the advice
- **An ID with each advice:** Use it to avoid sending the same one twice

### Use Cases

- Add a sentence to a daily message for the team
- Fill a page or a screen with a changing text
- Try a first workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **Advice Slip** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Start the workflow, then click the **Manual Trigger**.
3. The advice appears in the **Log** node, in `advice`.

### Parameters

This node has no fields to fill in. The texts are always in English.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The content is not used |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The advice |
| `error` | `Error` | The service did not answer |

### Output Structure

```json
{
  "success": true,
  "advice": "Never cut your own fringe.",
  "id": 6
}
```

| Field | Description |
|-------|-------------|
| `advice` | The text |
| `id` | The number of this advice in the service |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Prepare a Message

Add a **Function** node after **Advice Slip**:

```javascript
return { text: `Advice of the day: ${input.advice}` };
```

Result, for the advice above:

```json
{ "text": "Advice of the day: Never cut your own fringe." }
```

---

### Example: Use Only the Text in Another Node

1. In the next node, click **Expression** next to the field that needs the text.
2. Under `outputs`, open **Advice Slip**, then `success`, and choose `advice`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a random piece of advice
```

Start the workflow, then click the **Manual Trigger**. The advice appears in the **Log** node.

### Common Patterns

- **Message of the day:** a trigger every morning → Advice Slip → send it by email or in a chat

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### I need the text in another language

**Cause:** The service has only English texts.

**Solution:** Add a translation node after **Advice Slip**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Advice Slip request failed: Advice Slip API error: 503` | The service is not available. The number can be different | Try again later |
| `Advice Slip request failed: fetch failed` | Fusion cannot reach the service | Check the internet connection of the server |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Dad Jokes](/docs/dad-jokes) - Get a random joke
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
