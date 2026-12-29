---
node_id: mqtt-subscriber
title: MQTT Subscriber
description: Start a workflow when a message arrives on an MQTT subscription.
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
- mqtt-trigger
---

<!-- SECTION: header -->
# MQTT Subscriber

> **Category:** Triggers & Ingress | **Type:** Trigger Node
<!-- /SECTION: header -->
<!-- SECTION: overview -->
## Overview

Start a workflow when a message arrives on an MQTT subscription.
<!-- /SECTION: overview -->
<!-- SECTION: configuration -->
## Configuration

| Setting | How to use it |
|---|---|
| Broker URL | Use the broker’s complete encrypted MQTT URL, such as mqtts://broker.emqx.io:8883. |
| Topic | Enter the topic to subscribe to. Use an exact topic for this example. |
| Client ID | Optional in the form. Set a distinct ID for each simultaneously running listener. |

The public TLS example uses no account, API key, secret or data-reader access. For a private broker that requires authentication, use a broker-issued username and password with permission to subscribe to the intended topic. Enter credentials only in the corresponding Fusion connection fields and keep them out of exports.
<!-- /SECTION: configuration -->
<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Success includes the topic, the decoded message, and rawMessage. Plain text remains a string; valid JSON can be decoded into an object. The form does not expose a subscription QoS setting.
<!-- /SECTION: inputs-outputs -->
<!-- SECTION: workflow-example -->
## Example Workflow

MQTT Subscriber listens for the example reading and Log displays the received message. The preview shows the wiring only. In a disposable draft, configure the EMQX TLS test broker at `broker.emqx.io:8883` (use `mqtts://broker.emqx.io:8883` where the field takes a URL). Use your own random exact topic, for example `interop-test/<random-id>/reading`. Use that same topic across the workflows and give each running client a distinct ID. Start the listener draft before the publish draft. Send only synthetic, non-retained data on the public broker, and stop the drafts when finished.

```fusion-workflow
src: example.workflow.json
title: MQTT Subscriber
```
<!-- /SECTION: workflow-example -->
<!-- SECTION: troubleshooting -->
## Troubleshooting

If no message arrives, check that the workflows use the same broker and topic and that the listener was running before the publisher. For authenticated connections, verify the account’s topic permissions and use the broker’s documented TLS endpoint. Do not disable certificate verification to bypass a trust failure.
<!-- /SECTION: troubleshooting -->
<!-- SECTION: related -->
## Related Nodes

- [MQTT Publish](/docs/mqtt-publish)
- [MQTT Trigger](/docs/mqtt-trigger)
<!-- /SECTION: related -->
