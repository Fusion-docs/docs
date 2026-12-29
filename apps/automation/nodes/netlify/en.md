---
node_id: "netlify"
title: Netlify
description: The Netlify action provides operations for managing Netlify sites, deployments and builds.
category: DevOps & Cloud Management
subcategory: Cloud & Hosting
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- netlify
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# Netlify

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The Netlify action provides operations for managing Netlify sites, deployments and builds. Its Resource selector exposes Site and Deploy. The basic example uses the Site resource to retrieve a list of sites without modifying them.

| Property | Value |
| --- | --- |
| Node ID | netlify |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied Site resource form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| accessToken | String | Yes | Netlify personal access token. Use a secret reference. |
| resource | Enum | Site | Site or Deploy. |
| siteOperation | Enum | Get all sites | Selects the site operation. |
| data.site.page | Number | 1 | Page number for listing sites. |
| data.site.perPage | Number | 20 | Maximum number of sites requested per page. |

### Site operations

| Operation | Purpose |
| --- | --- |
| Get all sites | List sites accessible to the authorized account. |
| Get a site | Retrieve details for a specific site. |
| Delete a site | Remove a site. Requires appropriate authorization. |

The operation-specific fields for Deploy and other Site operations were not supplied. Expression mode is available for the shown action parameters.
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Use Success for the selected operation result and Error for failures. See the example for the observed or expected result.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: Netlify example
```

Manual Trigger → Netlify (Get all sites)

Connect the trigger’s Success output to the Netlify action’s Input port. Create a Netlify personal access token from the account’s Applications settings, store it in the Fusion secret manager and reference it in Access Token. Select Site and Get all sites, set Page and Per Page to 1, start the workflow and inspect Success.

### Example configuration

The credential is intentionally excluded from the configuration excerpt.

```json
{
  "resource": "Site",
  "siteOperation": "Get all sites",
  "data": {
    "site": {"page": 1, "perPage": 1}
  }
}
```

### Observed success output

```json
[]
```

The node returned an empty array through its Success output. The request completed without an error, but no site records were returned for the current account and request. This does not establish that no sites exist or that other accounts have no sites. If accessible sites are returned in a subsequent run, their records will populate the array; their individual field structure was not observed here.

| Port | Description |
| --- | --- |
| Input | Receives the manual trigger event or upstream workflow data. |
| Success | Returns the result of the selected operation. Get all sites returned a JSON array in this example. |
| Error | Returns failure information if the operation cannot complete. |

The example only lists sites; no site was created, modified, deployed or deleted.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
