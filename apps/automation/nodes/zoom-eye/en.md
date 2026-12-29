---
node_id: "zoom-eye"
title: ZoomEye Search
description: The ZoomEye Search action retrieves indexed internet asset information through the ZoomEye service.
category: Communication & Messaging
subcategory: Chat & Collaboration
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- zoom-eye
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# ZoomEye Search

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The ZoomEye Search action retrieves indexed internet asset information through the ZoomEye service. It can support authorized asset inventory and security monitoring workflows by retrieving host or web search results.

| Property | Value |
| --- | --- |
| Node ID | zoom-eye |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| query | String | Optional in UI | Search expression for authorized assets. |
| searchType | Enum | host | host or web; selects the search category. |
| apiKey | String | Yes | ZoomEye API credential. Use a stored secret reference. |
| page | Number | 1 | Requested results page. |
| facets | String | Optional | Requested result facets or aggregation settings, where supported. |

Expression mode is available for the action parameters. Use searches limited to assets that you own or are authorized to assess.

### Authentication and API access

The API Key field is required. ZoomEye lists API access as unavailable on its Free plan. An API-enabled entitlement and sufficient quota are necessary for execution; confirm the applicable plan with the service provider. Search quotas and access depend on the subscription.

Reference: [ZoomEye Help Center — Membership and API Usage](https://www.zoomeye.ai/help/api-usage)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Receives the trigger event or upstream workflow data. |
| Success | Intended to return search results. Actual output structure has not been observed. |
| Error | Returns failure information if the action cannot complete. |

Store credentials in the Fusion secret manager. Do not commit API keys or sensitive asset records to the documentation repository.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: ZoomEye Search example
```

Connect Manual Trigger to ZoomEye Search. Supply an authorized API key and a query restricted to your own or authorized assets, select the documented search type and page, and inspect the result. The query is intentionally blank until the reader identifies an authorized asset. This example was not executed because API access was unavailable. No search response is asserted.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
