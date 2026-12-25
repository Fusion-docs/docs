---
node_id: "csmai"
title: "CSM.ai: Image to 3D"
description: "Turn an image into a 3D model with CSM.ai. This service no longer answers."
category: "Generative AI & LLMs"
subcategory: "Agents & Chat"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - csm
  - 3d
  - image
  - model
related_nodes:
  - meshy
  - replicate
  - http-request
  - function
---

<!-- SECTION: header -->
# CSM.ai: Image to 3D

> **Category:** Generative AI & LLMs | **Subcategory:** Agents & Chat | **Type:** Action Node

Turn an image into a 3D model with CSM.ai (Common Sense Machines).

> **This service no longer answers.** The site and the API of CSM.ai cannot be reached (checked in December 2026), so this node cannot create a model any more. For a new workflow, use [Meshy](/docs/meshy). This page helps you understand and replace an old workflow.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends the link of an image to CSM.ai and asks for a 3D model in the format that you choose. A 3D model is a file that you open in software such as Blender, or in a game.

### Key Features

- **One image is enough:** The service guesses the other sides of the object
- **Three formats:** GLB, OBJ and FBX

### Use Cases

- Read an old workflow that contains this node
- Replace it with a service that is still open

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Replace This Node

1. Create an account and a key on [Meshy](/docs/meshy), which also turns an image into a 3D model.
2. Add the **Meshy** node next to **CSM.ai**, and give it the same image.
3. In the next steps, change the fields that read the result of **CSM.ai**.
4. Connect the new node and delete **CSM.ai**.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | The key of your CSM.ai account |
| Image URL | `imageUrl` | `string` | ✅ Yes | — | The public link of the image |
| Model Type | `modelType` | `string` | ❌ No | `1.2` | The version of the CSM.ai model |
| Format | `format` | `string` | ❌ No | `glb` | The format of the 3D file: see below |

### Formats

| Value | When to use it |
|-------|----------------|
| `glb` | A web page or a phone. The shape and the colors are in one file |
| `obj` | Almost all 3D software. The colors are in separate files |
| `fbx` | Game engines, such as Unity and Unreal |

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
| `success` | `object` | The answer of CSM.ai, without change |
| `error` | `Error` | The service cannot be reached. This is always the case now |

### Output Structure

The node returned exactly the answer of CSM.ai. Creating a 3D model takes a few minutes, so check how your old workflow waited for the file before you replace the node.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: An Old Configuration

| Field | Value |
|-------|-------|
| API Key | The key of the account |
| Image URL | `https://picsum.photos/id/237/600/400.jpg` |
| Model Type | `1.2` |
| Format | `glb` |

---

### Example: The Same Work with Meshy

1. Add a **Manual Trigger**, a **Meshy** node and a **Log** node, and connect them in this order.
2. In **Meshy**, choose `image_to_3d` in the task type and type the same link in the image URL.
3. Start the workflow and click the **Manual Trigger**. The answer appears in the **Log** node.

The page of the [Meshy](/docs/meshy) node explains each field and how to get the file.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Structure of an old CSM.ai workflow
```

This example shows how the node was used. It cannot give a result, because the service no longer answers.

### Common Patterns

- **Before:** Manual Trigger → CSM.ai → Log
- **Now:** Manual Trigger → Meshy → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `fetch failed` | The address of CSM.ai no longer exists. Your key and your image are not the cause | Replace the node, as explained in **Configuration** |
| `apiKey: String is required` | **API Key** is empty. The same message exists for **Image URL** | Fill in the field |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Meshy](/docs/meshy) - Create 3D models on a service that is open
- [Replicate](/docs/replicate) - Run other AI models
- [HTTP Request](/docs/http-request) - Call any other service
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
