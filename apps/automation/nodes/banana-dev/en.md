---
node_id: "banana-dev"
title: "Banana.dev: GPU / Custom Model"
description: "Run your own AI model hosted on Banana.dev. This service is closed."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - banana
  - gpu
  - model
  - inference
related_nodes:
  - replicate
  - http-request
  - function
  - if-else
---

<!-- SECTION: header -->
# Banana.dev: GPU / Custom Model

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Run your own AI model on the graphics cards (GPU) of Banana.dev.

> **This service is closed.** Banana.dev [stopped its platform](https://www.banana.dev/blog/sunset) on March 31, 2024, so this node cannot run a model any more. For a new workflow, use [Replicate](/docs/replicate). This page helps you understand and replace an old workflow.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You put your model on Banana.dev, and the node sent it your data. The platform started a GPU, ran the model and returned its result.

### Key Features

- **Your own model:** The inputs and the result are those of your model
- **Two ways to run:** Wait for the result, or only start the job

### Use Cases

- Read an old workflow that contains this node
- Replace it with a service that is still open

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Replace This Node

1. Put your model on another service, or find a similar one. [Replicate](/docs/replicate) has many ready models.
2. Add the **Replicate** node next to **Banana.dev**.
3. Copy the values of **Model Inputs** to the inputs of the new node. The names depend on the new model.
4. In the next steps, change the fields that read `modelOutputs`.
5. Connect the new node and delete **Banana.dev**.

If your model has its own address on the internet, use the [HTTP Request](/docs/http-request) node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | The key of your Banana.dev account |
| Model Key | `modelKey` | `string` | ✅ Yes | — | The key of the model to run |
| Model Inputs | `modelInputs` | `object` | ✅ Yes | — | The data for the model, as names and values, such as `prompt` = `a red car` |
| Start Only | `startOnly` | `boolean` | ❌ No | `false` | Off: wait for the result. On: start the job and return its ID |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Banana.dev |
| `error` | `Error` | The service refused the call. This is always the case since it closed |

### Output Structure

**Start Only is off:** the result of the model is in `modelOutputs`.

```json
{
  "id": "…",
  "message": "success",
  "created": 1700000000,
  "apiVersion": "…",
  "callID": "call_abc",
  "finished": true,
  "modelOutputs": [{ "text": "The result of your model" }]
}
```

**Start Only is on:** `callID` is the ID of the job, and there is no result yet.

| Field | Description |
|-------|-------------|
| `message` | `success`, or the error of the model |
| `finished` | `true` when the result is ready |
| `modelOutputs` | The result. Its content depends on the model |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: An Old Configuration

| Field | Value |
|-------|-------|
| API Key | The key of the account |
| Model Key | The key of the model |
| Model Inputs | `prompt` = `a red car` |
| Start Only | Off |

The next step read the result like this, in a **Function** node:

```javascript
return input.modelOutputs[0];
```

---

### Example: The Same Work with Replicate

1. Add a **Manual Trigger**, a **Replicate** node and a **Log** node, and connect them in this order.
2. In **Replicate**, choose a model and type the same `prompt`.
3. Start the workflow and click the **Manual Trigger**. The result appears in the **Log** node.

The page of the [Replicate](/docs/replicate) node explains each field.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Structure of an old Banana.dev workflow
```

This example shows how the node was used. It cannot give a result, because the service is closed.

### Common Patterns

- **Before:** Manual Trigger → Banana.dev → Function → Log
- **Now:** Manual Trigger → Replicate → Function → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Banana.dev API error (Status: 404): Application not found` | The service is closed. Your key and your model are not the cause | Replace the node, as explained in **Configuration** |
| `apiKey: String is required` | **API Key** is empty. The same message exists for **Model Key** | Fill in the field |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Replicate](/docs/replicate) - Run AI models on a service that is open
- [HTTP Request](/docs/http-request) - Call a model that has its own address
- [Function](/docs/function) - Change the data with your own code
- [If-Else](/docs/if-else) - Continue only when a condition is true

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
