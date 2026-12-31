---
node_id: "follow-up-boss-notes"
title: "Follow Up Boss Notes"
description: "List, retrieve or add notes for a person."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [follow-up-boss, crm, notes]
related_nodes: [follow-up-boss-people]
---

<!-- SECTION: header -->
# Follow Up Boss Notes

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, retrieve or add notes for a person. Use a person ID from [Follow Up Boss People](/docs/follow-up-boss-people) to list or create notes. Use the returned note ID to retrieve a note. New notes use plain text.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set `apiKey` to your Follow Up Boss API key. For customer integrations, register your system and supply both `system` and `systemKey` using the [identification guide](https://docs.followupboss.com/reference/identification). Keep numeric IDs as text to preserve every digit.

| Operation | Additional fields |
| --- | --- |
| `listNotes` | `personId` |
| `getNote` | `noteId` |
| `createNote` | `personId`, `content` |

[Official API reference](https://docs.followupboss.com/reference/notes-post)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

One input makes one request. Success returns the service response or one page of results. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and the person ID and run the manual trigger to inspect notes.

```fusion-workflow
src: example.workflow.json
title: List Follow Up Boss notes
```
<!-- /SECTION: examples -->
