---
node_id: "facebook-lead-ads"
title: "Facebook Lead Ads"
description: "List Facebook lead forms, retrieve submissions or look up a single lead."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: [meta, facebook, lead, ads]
related_nodes: [facebook-custom-audiences, facebook-conversions, facebook-graph]
---

<!-- SECTION: header -->
# Facebook Lead Ads

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Run this action to read leads on demand. To find a form ID, start with `listForms` and copy the ID of the form you want. Each run retrieves one page or one lead.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Field | What to enter |
| --- | --- |
| `accessToken` | Page access token with permission to retrieve leads. |
| `operation` | Choose `listLeads` (default), `listForms` or `getLead`. |
| `pageId` | Numeric Facebook Page ID for `listForms`. |
| `formId` | Numeric form ID for `listLeads`. |
| `leadId` | Numeric submission ID for `getLead`. |
| `limit` | Number of records per list request, from 1 to 100. Defaults to 25. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

List operations return a `data` array. Each form includes its ID, name and status. Each lead includes `id`, `form_id`, `created_time` and the submitted answers in `field_data`. With `getLead`, read these fields directly from the result.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Select `listForms`, enter the Page ID and supply the token. Run the workflow and inspect the form names in the log. Use the matching ID with `listLeads` to retrieve submissions.

```fusion-workflow
src: example.workflow.json
title: Find a Facebook lead form
```
<!-- /SECTION: examples -->

<!-- SECTION: related -->
## Related

- [Facebook Custom Audiences](/docs/facebook-custom-audiences)
- [Facebook Conversions](/docs/facebook-conversions)
- [Facebook Graph API](/docs/facebook-graph)
<!-- /SECTION: related -->
