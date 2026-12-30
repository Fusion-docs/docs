---
node_id: "facebook-custom-audiences"
title: "Facebook Custom Audiences"
description: "Add or remove one customer by email in an existing Facebook Custom Audience."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: [meta, facebook, custom, audiences]
related_nodes: [facebook-lead-ads, facebook-conversions]
---

<!-- SECTION: header -->
# Facebook Custom Audiences

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Use this action to update a customer list audience when a customer joins or leaves a marketing list. The node normalizes and hashes the email with SHA-256 before sending it.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Field | What to enter |
| --- | --- |
| `accessToken` | Marketing API token with ads management access to the audience. |
| `operation` | Choose `addMember` (default) or `removeMember`. |
| `audienceId` | Numeric ID of the existing customer list audience. |
| `email` | Original customer email address. The node trims whitespace and converts it to lowercase before hashing. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each run submits one email. Check `num_received` and `num_invalid_entries` in the response when present. Receipt confirms submission only. Meta matches the email separately.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Choose a test audience, enter the token and audience ID, then select `addMember` and supply a test email. Run once and inspect the result. To reverse the change, select `removeMember` with the same email and audience ID.

```fusion-workflow
src: example.workflow.json
title: Add a test customer to an audience
```
<!-- /SECTION: examples -->

<!-- SECTION: related -->
## Related

- [Facebook Lead Ads](/docs/facebook-lead-ads)
- [Facebook Conversions](/docs/facebook-conversions)
<!-- /SECTION: related -->
