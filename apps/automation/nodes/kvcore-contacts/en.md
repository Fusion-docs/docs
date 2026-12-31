---
node_id: "kvcore-contacts"
title: "kvCORE Contacts"
description: "List, retrieve or create contacts in kvCORE."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [kvcore, crm, contacts]
related_nodes: [kvcore-notes]
---

<!-- SECTION: header -->
# kvCORE Contacts

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, retrieve or create contacts in kvCORE. New contacts use account routing. The node disables automated email, calls and texts for the new contact.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set `accessToken` to your kvCORE access token. Enter the token without the Bearer prefix. Keep numeric IDs as text to preserve every digit.

| Operation | Additional fields |
| --- | --- |
| `listContacts` | None |
| `getContact` | `contactId` |
| `createContact` | `firstName`, `email`, `lastName` (optional) |

[Official API reference](https://apidocs.kvcore.com/)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

One input makes one request. Success returns the service response or one page of results. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect contacts.

```fusion-workflow
src: example.workflow.json
title: List kvCORE contacts
```
<!-- /SECTION: examples -->
