---
node_id: "lofty-notes"
title: "Lofty Notes"
description: "List lead notes, get a note or add a note in Lofty."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [lofty, crm, notes]
related_nodes: [lofty-leads]
---

<!-- SECTION: header -->
# Lofty Notes

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List lead notes, get a note or add a note in Lofty. Use a lead ID from [Lofty Leads](/docs/lofty-leads) to list or create notes. Use the returned note ID to retrieve a note. Notes are unpinned and limited to 2,000 characters.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set `apiKey` to your Lofty API key for your internal account. See [API key setup](https://developer.lofty.com/authentication/api-keys). Keep numeric IDs as text to preserve every digit.

| Operation | Additional fields |
| --- | --- |
| `listNotes` | `leadId` |
| `getNote` | `noteId` |
| `createNote` | `leadId`, `content` |

[Official API reference](https://developer.lofty.com/api-reference/communication/create-note)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

One input makes one request. Success returns the service response or one page of results. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and the lead ID and run the manual trigger to inspect notes.

```fusion-workflow
src: example.workflow.json
title: List Lofty notes
```
<!-- /SECTION: examples -->
