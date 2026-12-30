---
node_id: "constant-contact-contacts"
title: "Constant Contact Contacts"
description: "Find contacts or create a contact with optional list membership."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [constant-contact, email, marketing]
related_nodes: [constant-contact-lists]
---

<!-- SECTION: header -->
# Constant Contact Contacts

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Find contacts or create a contact with optional list membership. Select Account for contacts added by your team. Select Contact only for self-signups. You can supply a list ID during creation.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an OAuth access token with contact_data access. Bind it through a credential expression. The default operation is `listContacts`.

| Operation | Inputs |
| --- | --- |
| `listContacts` | No additional fields |
| `getContact` | contactId |
| `createContact` | email, createSource (defaults to Account), optional firstName, lastName and listId |

[Official API documentation](https://v3.developer.constantcontact.com/api_guide/contacts/contacts-post-one)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect contacts.

```fusion-workflow
src: example.workflow.json
title: List Constant Contact contacts
```
<!-- /SECTION: examples -->
