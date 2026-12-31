---
node_id: "lofty-leads"
title: "Lofty Leads"
description: "List, get or create leads in Lofty."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [lofty, crm, leads]
related_nodes: [lofty-notes]
---

<!-- SECTION: header -->
# Lofty Leads

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, get or create leads in Lofty. New leads follow account routing. Names are limited to 30 characters. New records can take a moment to become available.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set `apiKey` to your Lofty API key for your internal account. See [API key setup](https://developer.lofty.com/authentication/api-keys). Keep numeric IDs as text to preserve every digit.

| Operation | Additional fields |
| --- | --- |
| `listLeads` | None |
| `getLead` | `leadId` |
| `createLead` | `firstName`, `email`, `lastName` (optional) |

[Official API reference](https://developer.lofty.com/api-reference/leads/create-lead)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

One input makes one request. Success returns the service response or one page of results. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect leads.

```fusion-workflow
src: example.workflow.json
title: List Lofty leads
```
<!-- /SECTION: examples -->
