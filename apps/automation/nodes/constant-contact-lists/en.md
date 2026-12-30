---
node_id: "constant-contact-lists"
title: "Constant Contact Lists"
description: "List the contact lists in your account."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [constant-contact, email, marketing]
related_nodes: [constant-contact-contacts]
---

<!-- SECTION: header -->
# Constant Contact Lists

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List the contact lists in your account. Copy a list ID from the response to assign a new contact to that list.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an OAuth access token with contact_data access. Bind it through a credential expression. No operation selector is needed.

| Operation | Inputs |
| --- | --- |
| `listContactLists` | No additional fields |

[Official API documentation](https://v3.developer.constantcontact.com/)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect lists.

```fusion-workflow
src: example.workflow.json
title: List Constant Contact lists
```
<!-- /SECTION: examples -->
