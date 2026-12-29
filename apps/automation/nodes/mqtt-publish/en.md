---
node_id: mqtt-publish
title: MQTT Publish
description: Send a message to one MQTT topic.
category: communication
subcategory: queues-event-streams
version: 1.0.0
language: en
last_updated: '2026-12-28'
author: Fusion Team
tags:
- mqtt
related_nodes:
- mqtt-subscriber
- mqtt-trigger
---

<!-- SECTION: header -->
# MQTT Publish

> **Category:** Communication & Messaging | **Type:** Action Node
<!-- /SECTION: header -->
<!-- SECTION: overview -->
## Overview

Send a message to one MQTT topic.
<!-- /SECTION: overview -->
<!-- SECTION: configuration -->
## Configuration

| Setting | How to use it |
|---|---|
| Host and Port | Host name and listener port for the broker. The example uses port 8883. |
| Protocol | Use mqtts for encrypted MQTT over TCP, or wss when the broker exposes secure WebSocket access. |
| Topic | Enter one concrete topic. Do not use the + or # subscription wildcards. |
| Message | Pass plain text, or serialize a JSON object to text when receivers expect JSON. |
| QoS | Select 0, 1, or 2. Publish success does not by itself prove a subscriber received the message. |
| Retain | Leave off for temporary tests. Enable only when the topic is yours and retention is intended. |
| Client ID, Clean Session, Keepalive, Connect Timeout | Use a distinct client ID and a clean session for temporary tests. Set keepalive and timeout to suit the broker. |

The public TLS example uses no account, API key, secret or data-reader access. For a private broker that requires authentication, use a broker-issued username and password with permission to publish to the intended topic. Enter credentials only in the corresponding Fusion connection fields and keep them out of exports.
<!-- /SECTION: configuration -->
<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Success returns the topic, message, QoS and retain setting. Configure an Error connection if the workflow must handle a failed publish. A blank topic is rejected before the workflow starts.
<!-- /SECTION: inputs-outputs -->
<!-- SECTION: workflow-example -->
## Example Workflow

Once starts MQTT Publish, which sends one sample reading, then Log displays its result. The preview shows the wiring only. In a disposable draft, configure the EMQX TLS test broker at `broker.emqx.io:8883` (use `mqtts://broker.emqx.io:8883` where the field takes a URL). Use your own random exact topic, for example `interop-test/<random-id>/reading`. Set Message to `{"reading":24,"unit":"C"}`, QoS to `1`, and Retain to off. Use that same topic across the workflows and give each running client a distinct ID. Start the listener draft before the publish draft. Send only synthetic, non-retained data on the public broker, and stop the drafts when finished.

```fusion-workflow
src: example.workflow.json
title: MQTT Publish
```
<!-- /SECTION: workflow-example -->
<!-- SECTION: troubleshooting -->
## Troubleshooting

If no message arrives, check that the workflows use the same broker and topic and that the listener was running before the publisher. For authenticated connections, verify the account’s topic permissions and use the broker’s documented TLS endpoint. Do not disable certificate verification to bypass a trust failure.
<!-- /SECTION: troubleshooting -->
<!-- SECTION: related -->
## Related Nodes

- [MQTT Subscriber](/docs/mqtt-subscriber)
- [MQTT Trigger](/docs/mqtt-trigger)
<!-- /SECTION: related -->
