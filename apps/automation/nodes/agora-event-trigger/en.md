---
node_id: "agora-event-trigger"
title: "Agora Event Listener"
description: "Start a workflow when something happens in an Agora channel."
category: "Triggers & Ingress"
subcategory: "Webhooks & API Ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - agora
  - webhook
  - trigger
  - video
  - events
related_nodes:
  - agora-token
  - webhook
  - zoom
---

<!-- SECTION: header -->
# Agora Event Listener

> **Category:** Triggers & Ingress | **Subcategory:** Webhooks & API Ingress | **Type:** Trigger Node

Start a workflow when something happens in an Agora channel, e.g. when a person joins or leaves.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Agora is a service for voice and video calls. It can send a message, called a webhook, each time a channel starts or ends, or a person joins or leaves. The **Agora Event Listener** node opens a port, receives these messages and starts the workflow.

> ⚠️ **This node was not tested with a real Agora event.** Agora only sends events to a public HTTPS address. On Fusion Cloud the node starts, but its port cannot be reached from the internet.

### Use Cases

- Write in a spreadsheet when a call starts and ends
- Send a message to your team when a host joins
- Count the calls of the day

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `port` | `number` | ✅ Yes | `4000` | Port that the node listens on |
| `secret` | `string` | ❌ No | — | Signing secret of the Agora webhook. When it is empty, the node does not check who sent the event |
| `filterEvents` | `array` | ❌ No | — | Events that start the workflow. When it is empty, all events start it |

> ⚠️ Fill in `secret`. Without it, anyone who knows the address can start your workflow. Remove it before you export or share the workflow.

### Events

| Value | Event |
|---|---|
| `101` | The channel is created |
| `102` | The channel ends |
| `103` | A host joins the channel |
| `104` | A host leaves the channel |

Agora has other events too. For example, in the communication profile Agora uses `107` and `108` when a person joins or leaves. They are not in the list of `filterEvents`. To receive them, leave `filterEvents` empty. The [Agora documentation](https://docs.agora.io/en/video-calling/advanced-features/receive-notifications) shows all the events.

### What You Need

- An Agora account and a project
- A public **HTTPS** address that sends its traffic to the `port` of the node. Agora refuses HTTP addresses

The port opens on the machine that runs Fusion. On your own server, put a reverse proxy or a tunnel with HTTPS in front of the port. On Fusion Cloud, port `4000` could not be reached from the internet in our test.

### How to Connect Agora

1. In the [Agora Console](https://console.agora.io/), open **Webhooks** and select **New Webhook**.
2. Choose **RTC** as the product, and the events that you want.
3. In **Receiving URL**, write your public HTTPS address.
4. Copy the **Signing Secret** and paste it in `secret`.
5. Start the workflow in Fusion.
6. In Agora, select **Run health check**, then **Save**. Agora only lets you save when the check succeeds.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input. It starts the workflow.

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The event sent by Agora |
| `error` | `Error` | The port could not open, or the event was refused |

The content of these outputs could not be checked, because no real event was received. Use the **Log** node to see the data you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the settings only. The secret is left out.

### Example: Receive All Events

```json
{
  "port": 4000,
  "filterEvents": []
}
```

### Example: Only When a Host Joins or Leaves

```json
{
  "port": 4000,
  "filterEvents": [
    "103",
    "104"
  ]
}
```

### Example: Only When a Channel Starts or Ends

```json
{
  "port": 4000,
  "filterEvents": [
    "101",
    "102"
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Receive Agora channel events
```

1. Open the **Agora Event Listener** node. Paste the signing secret in `secret`.
2. Save and start the workflow. It then waits for events.
3. In Agora, run the health check of your webhook.

The **Log** node shows each event that arrives.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The health check of Agora fails

**Cause:** Agora cannot reach the node, or the workflow is not running.

**Solution:** Start the workflow first. Then open your public address from another network to check that it reaches the port.

#### Agora refuses the address

**Cause:** The address starts with `http://`.

**Solution:** Use an address that starts with `https://`.

#### No event arrives on Fusion Cloud

**Cause:** The port of the node is not open to the internet.

**Solution:** Run Fusion on your own server, with a public HTTPS address for the port.

#### Some people join and the workflow does not start

**Cause:** `filterEvents` leaves out their event, e.g. `107`.

**Solution:** Leave `filterEvents` empty.

#### The port does not open

**Cause:** Another workflow or program already uses it.

**Solution:** Choose another `port`, and change it in your proxy or tunnel too.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Agora Token Gen](/docs/agora-token) - Create the token to join an Agora channel
- [Webhook](/docs/webhook) - Start a workflow from any web request
- [Zoom](/docs/zoom) - Manage Zoom meetings

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
