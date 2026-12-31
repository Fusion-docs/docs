---
node_id: "skool-members"
title: "Skool Members"
description: "Request a group invitation or course unlock through Zapier. Success confirms webhook receipt only."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags: [skool, community, members]
related_nodes: [manual-trigger]
---

<!-- SECTION: header -->
# Skool Members

> **Category:** Communication & Messaging → Chat & Collaboration | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Request a group invitation or course unlock through Zapier. Success confirms webhook receipt only. Running this node can send a real invitation or grant access to a course.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Enable the Zapier plugin in Skool group settings. Connect the group key in Zapier. For each operation, create a Zap with a [Catch Hook](https://help.zapier.com/hc/en-us/articles/8496288690317-Trigger-Classic-Zaps-from-webhooks) trigger. Map the incoming `email` to the Skool action.

- For `inviteMember`, select Invite Member and copy its Catch Hook URL into `inviteHook`.
- For `unlockCourse`, select Unlock Course for Member, choose the course in Zapier and use its separate URL in `unlockHook`.

Publish the Zaps. Keep hook URLs private. The selected Zap controls the action and receives the email address and operation name.

| Operation | Additional fields |
| --- | --- |
| `inviteMember` | `email`, `inviteHook` |
| `unlockCourse` | `email`, `inviteHook` |

[Official setup guide](https://help.skool.com/article/56-zapier-integration)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Success returns `accepted: true` and the operation when Zapier accepts the webhook. Check Zap history for the final Skool result. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the invitation hook and a test email you control before running.

```fusion-workflow
src: example.workflow.json
title: Request a Skool invitation
```
<!-- /SECTION: examples -->
