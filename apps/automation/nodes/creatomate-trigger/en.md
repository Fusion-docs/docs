---
node_id: "creatomate-trigger"
title: "Creatomate Trigger"
description: "Start a workflow when a Creatomate render succeeds or fails, through a webhook you add to your Creatomate project."
category: "triggers"
subcategory: "Creatomate"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - creatomate
  - video
  - render
  - trigger
  - webhook
related_nodes:
  - creatomate
  - log
  - webhook
---

<!-- SECTION: overview -->
# Creatomate Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Creatomate render is done**, whether it succeeded or failed. This is **Watch Render** in Make.

The trigger has its own address, shown as **Draft URL** and **Production URL** in its settings. Give it to Creatomate in one of two ways: in the **Webhook URL** field of the [Creatomate](/docs/creatomate) node, for renders started in Fusion, or in your Creatomate project, for every render.

The node needs the API key of the Creatomate project: it uses it to read each render from Creatomate before the workflow goes on.

### Use Cases

- **Long videos:** Start a render with the [Creatomate](/docs/creatomate) node without waiting, and go on with the finished video here.
- **Publishing:** Post or send each new video as soon as it is ready.
- **Alerts:** Warn the team when a render fails.

### How it works

1. **Workflow starts:** The trigger opens its webhook address.
2. **The Creatomate node starts a render:** its **Webhook URL** field holds the address of the trigger.
3. **The render is done:** Creatomate calls the address, and the node answers `200`.
4. **The node reads the render from Creatomate** with your API key. Only renders of your project, and only finished ones, go on. The data sent to the address is not used as it is, so a request from someone else cannot start the workflow with false data.
5. **The steps after the trigger run** with the render. A render sent twice runs them only once.
6. **Workflow stops:** The node closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | API key of the Creatomate project, from **Project Settings → API**. Store it as a Fusion secret |
| Event | `event` | `string` | ✅ Yes | `any` | `any`: every finished render. `succeeded`: only renders with a working link. `failed`: only failed renders |

### Setup

**Copy the address:** open the settings of the trigger and copy the **Draft URL** (to test) or the **Production URL** (for the published workflow).

**Renders started in Fusion:** in the [Creatomate](/docs/creatomate) node, paste the address in **Webhook URL** and turn **Wait for Result** off.

**Every render of the project, also those started outside Fusion:** paste the address in Creatomate, under **Project Settings → API → Webhook URL**.

### Requirements

- The workflow must be **running** to receive renders. Renders done while it is stopped are not received; read them with **Get a Render** of the [Creatomate](/docs/creatomate) node.
- Creatomate must reach Fusion over the internet. For local tests, use a tunnel such as ngrok and put its address in place of `http://localhost:3000`.
- The API key must be from the same project as the renders. Renders of other projects are ignored.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The finished render, as Creatomate returns it (see below) |
| `error` | `object` | A render that could not be read, for example because the API key is wrong |

### Answers to Creatomate

| Code | When |
|------|------|
| `200` | The call was received |
| `400` | The body has no render `id`, or is not JSON |
| `503` | The workflow is paused |

### Output Example

```json
{
  "id": "7bd56ab1-114e-4ab2-af18-5bb08879fec4",
  "status": "succeeded",
  "url": "https://f002.backblazeb2.com/file/creatomate-.../7bd56ab1-114e-4ab2-af18-5bb08879fec4.mp4",
  "snapshot_url": "https://f002.backblazeb2.com/file/creatomate-.../7bd56ab1-114e-4ab2-af18-5bb08879fec4-snapshot.jpg",
  "template_id": "02ce0638-9f73-439f-8c5e-ebafdce7681a",
  "template_name": "Starter template",
  "template_tags": [],
  "output_format": "mp4",
  "render_scale": 0.2962962962962963,
  "width": 320,
  "height": 320,
  "frame_rate": 25,
  "duration": 11.52,
  "file_size": 966154,
  "modifications": { "Text-1": "Hello from Fusion" },
  "metadata": "order-42"
}
```

A failed render has `"status": "failed"` and an `error_message`, such as `Source error: An element has no valid 'type' defined in the source`. See the [Creatomate](/docs/creatomate#output-structure) node for each field.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Render a video and go on when it is ready
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Creatomate** | **API Key**: your key, **Operation** `renderTemplate`, **Template ID**: your template, **Webhook URL**: the **Draft URL** of the trigger, **Wait for Result** off |
| **Creatomate Trigger** | **API Key**: your key, **Event** `any` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The Creatomate node returns at once with `"status": "planned"`. When the render is done, the **Log** node shows it with its `url`.

### Common Patterns

- **Link a render to your data:** set **Metadata** in the [Creatomate](/docs/creatomate) node, such as an order ID, and read `metadata` here to know which order the video is for.
- **Only failures:** **Event** `failed` → Gmail or Slack with `error_message`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not put it in exported workflows.

- Creatomate does not sign its webhook calls. The node never trusts the data sent to its address: it takes only the render `id` and reads the render from Creatomate with your key.
- Use an `https://` webhook address.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The workflow does not run when a render is done
- **Cause:** The workflow is not running, the **Webhook URL** of the Creatomate node is empty or wrong, the address in Creatomate is the other version (draft or published), Fusion is not reachable from the internet, or the API key is from another project.
- **Solution:** Start the workflow, copy the address again from the settings of the trigger, and check that the key and the renders are from the same project.

#### The workflow runs only for some renders
- **Cause:** **Event** is `succeeded` or `failed`.
- **Solution:** Set **Event** to `any`.

#### `Creatomate Trigger: Could not read render … 401 The provided API key is invalid.`
- **Cause:** The API key is wrong.
- **Solution:** Copy it again from **Project Settings → API**.

#### `Creatomate Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Creatomate](/docs/creatomate) – Render videos and images, and read renders
- [Webhook](/docs/webhook) – Receive requests from any other service
- [Log](/docs/log) – Look at the render

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
