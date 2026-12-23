---
node_id: "dad-jokes"
title: "Dad Jokes"
description: "Get a random joke, in English."
category: "Utilities & Misc"
subcategory: "Jokes"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - joke
  - fun
  - random
  - message
related_nodes:
  - advice-slip
  - function
  - http-request
---

<!-- SECTION: header -->
# Dad Jokes

> **Category:** Utilities & Misc | **Subcategory:** Jokes | **Type:** Action Node

Get a short joke from [icanhazdadjoke](https://icanhazdadjoke.com). The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

On every run, the node returns one short joke, chosen at random by the service. There is nothing to configure.

### Key Features

- **Nothing to fill in:** Add the node and run it
- **A different answer each time:** The service chooses the joke
- **An ID with each joke:** Find the same joke again on the website

### Use Cases

- Start a daily message for the team with a smile
- Answer a command in a chat
- Try a first workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Dad Jokes** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Start the workflow, then click the **Manual Trigger**.
3. The joke appears in the **Log** node, in `joke`.

### Parameters

This node has no fields to fill in. The jokes are always in English.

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
| `success` | `object` | The joke |
| `error` | `Error` | The service did not answer |

### Output Structure

```json
{
  "success": true,
  "joke": "What's the difference between a rooster and a crow? A rooster can crow but a crow cannot rooster.",
  "id": "4Elysrzs4wc",
  "status": 200
}
```

| Field | Description |
|-------|-------------|
| `joke` | The text |
| `id` | The ID of the joke. Its page is `https://icanhazdadjoke.com/j/` followed by the ID |
| `status` | The answer code of the service. `200` means that everything is fine |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Prepare a Message

Add a **Function** node after **Dad Jokes**:

```javascript
return { text: `Joke of the day: ${input.joke}` };
```

The next node can send `text`.

---

### Example: Use Only the Text in Another Node

1. In the next node, click **Expression** next to the field that needs the text.
2. Under `outputs`, open **Dad Jokes**, then `success`, and choose `joke`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a random joke
```

Start the workflow, then click the **Manual Trigger**. The joke appears in the **Log** node.

### Common Patterns

- **Joke of the day:** a trigger every morning → Dad Jokes → send it by email or in a chat

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The joke is not suitable for my message

**Cause:** The jokes are chosen at random and are not checked by Fusion.

**Solution:** Read the joke before you send it to customers.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Dad Jokes request failed: Dad Jokes API error: 503` | The service is not available. The number can be different | Try again later |
| `Dad Jokes request failed: fetch failed` | Fusion cannot reach the service | Check the internet connection of the server |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Advice Slip](/docs/advice-slip) - Get a random piece of advice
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
