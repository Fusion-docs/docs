---
node_id: "kvcore-notes"
title: "kvCORE Notes"
description: "List, retrieve or add notes for a kvCORE contact."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [kvcore, crm, notes]
related_nodes: [kvcore-contacts]
---

<!-- SECTION: header -->
# kvCORE Notes

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, retrieve or add notes for a kvCORE contact. Use a contact ID from [kvCORE Contacts](/docs/kvcore-contacts) to list or create notes. Use the returned note ID to retrieve a note. Hashtags in the text can also tag the contact.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set `accessToken` to your kvCORE access token. Enter the token without the Bearer prefix. Keep numeric IDs as text to preserve every digit.

| Operation | Additional fields |
| --- | --- |
| `listNotes` | `contactId` |
| `getNote` | `contactId`, `noteId` |
| `createNote` | `contactId`, `content` |

[Official API reference](https://apidocs.kvcore.com/)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

One input makes one request. Success returns the service response or one page of results. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and the contact ID and run the manual trigger to inspect notes.

```fusion-workflow
src: example.workflow.json
title: List kvCORE notes
```
<!-- /SECTION: examples -->
