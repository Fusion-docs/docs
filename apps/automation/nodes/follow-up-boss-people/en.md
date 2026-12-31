---
node_id: "follow-up-boss-people"
title: "Follow Up Boss People"
description: "List people, get a person or create a deduplicated contact."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [follow-up-boss, crm, people]
related_nodes: [follow-up-boss-notes]
---

<!-- SECTION: header -->
# Follow Up Boss People

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List people, get a person or create a deduplicated contact. Creates a person with duplicate checking enabled. An existing match is returned unchanged. This operation does not start lead automations.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set `apiKey` to your Follow Up Boss API key. For customer integrations, register your system and supply both `system` and `systemKey` using the [identification guide](https://docs.followupboss.com/reference/identification). Keep numeric IDs as text to preserve every digit.

| Operation | Additional fields |
| --- | --- |
| `listPeople` | None |
| `getPerson` | `personId` |
| `createPerson` | `firstName`, `email`, `lastName` (optional) |

[Official API reference](https://docs.followupboss.com/reference/people-post)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

One input makes one request. Success returns the service response or one page of results. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect people.

```fusion-workflow
src: example.workflow.json
title: List Follow Up Boss people
```
<!-- /SECTION: examples -->
