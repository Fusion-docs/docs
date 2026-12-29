---
node_id: mqtt-trigger
title: MQTT Trigger
description: Start a workflow when any configured MQTT topic receives a message.
category: triggers-ingress
subcategory: messaging-event-ingress
version: 1.0.0
language: en
last_updated: '2026-12-28'
author: Fusion Team
tags:
- mqtt
related_nodes:
- mqtt-publish
- mqtt-subscriber
---

<!-- SECTION: header -->
# MQTT Trigger

> **Category:** Triggers & Ingress | **Type:** Trigger Node
<!-- /SECTION: header -->
<!-- SECTION: overview -->
## Overview

Start a workflow when any configured MQTT topic receives a message.
<!-- /SECTION: overview -->
<!-- SECTION: configuration -->
## Configuration

| Setting | How to use it |
|---|---|
| Host and Port | Host name and listener port of the broker. The example uses port 8883. |
| Protocol | Use mqtts for the example, or the secure WebSocket option when the broker supports it. |
| Topics | Add each topic or filter separately. + matches one level; # matches zero or more final levels. |
| QoS | Set the subscription QoS to 0, 1 or 2. Actual incoming QoS also depends on how the message was published and the broker. |
| Client ID, Clean Session, Keepalive, Connect Timeout | Use a unique ID and keep Clean Session on for a disposable example. |

The public TLS example uses no account, API key, secret or data-reader access. For a private broker that requires authentication, use a broker-issued username and password with permission to subscribe to the intended topic. Enter credentials only in the corresponding Fusion connection fields and keep them out of exports.
<!-- /SECTION: configuration -->
<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Success includes the topic and message, plus delivery metadata such as QoS, retention and timestamp. A message outside all configured filters does not start the workflow.
<!-- /SECTION: inputs-outputs -->
<!-- SECTION: workflow-example -->
## Example Workflow

MQTT Trigger listens on the example’s exact topic and Log displays its received reading. The preview shows the wiring only. In a disposable draft, configure the EMQX TLS test broker at `broker.emqx.io:8883` (use `mqtts://broker.emqx.io:8883` where the field takes a URL). Use your own random exact topic, for example `interop-test/<random-id>/reading`. Use that same topic across the workflows and give each running client a distinct ID. Start the listener draft before the publish draft. Send only synthetic, non-retained data on the public broker, and stop the drafts when finished.

```fusion-workflow
src: example.workflow.json
title: MQTT Trigger
```
<!-- /SECTION: workflow-example -->
<!-- SECTION: troubleshooting -->
## Troubleshooting

If no message arrives, check that the workflows use the same broker and topic and that the listener was running before the publisher. For authenticated connections, verify the account’s topic permissions and use the broker’s documented TLS endpoint. Do not disable certificate verification to bypass a trust failure.
<!-- /SECTION: troubleshooting -->
<!-- SECTION: related -->
## Related Nodes

- [MQTT Publish](/docs/mqtt-publish)
- [MQTT Subscriber](/docs/mqtt-subscriber)
<!-- /SECTION: related -->
