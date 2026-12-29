---
node_id: "http-fingerprint"
title: HTTP Header Fingerprint
description: The HTTP Header Fingerprint action inspects HTTP response headers to identify technology hints, such as a web server, proxy, framework, language or content management system.
category: Security & Networking
subcategory: APIs & Protocols
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- http-fingerprint
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# HTTP Header Fingerprint

> **Category:** Security & Networking | **Subcategory:** APIs & Protocols
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The HTTP Header Fingerprint action inspects HTTP response headers to identify technology hints, such as a web server, proxy, framework, language or content management system. It provides a lightweight way to collect header metadata from a web endpoint. The basic example requires no API credential.

| Property | Value |
| --- | --- |
| Node ID | http-fingerprint |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| url | String | Optional in UI | HTTP or HTTPS endpoint to inspect; supply a URL for the example. |
| userAgent | String | Mozilla/5.0 … | User-Agent header sent with the request; retain the displayed default. |
| timeout | Number | 10000 | Request timeout in milliseconds. |
| followRedirects | Boolean | On | Allow the request to follow redirects. |

Expression mode is available for the four action parameters. Use endpoints you are authorized to access.
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Receives the manual trigger event or upstream workflow data. |
| Success | Returns HTTP status, response headers and detected technology hints. |
| Error | Returns failure information if the action cannot complete. |
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: HTTP Header Fingerprint example
```

Manual Trigger → HTTP Header Fingerprint

Connect the trigger’s Success output to the action’s Input port. Enter https://example.com as the URL, retain the default User Agent and 10-second timeout, enable Follow Redirects, start the workflow and inspect Success.

### Example configuration

```json
{
  "url": "https://example.com",
  "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
  "timeout": 10000, "followRedirects": true
}
```

### Observed success output

Selected fields from the actual response are shown below. Additional response headers are omitted for readability.

```json
{
  "url": "https://example.com", "statusCode": 200,
  "server": "cloudflare", "xPoweredBy": null,
  "xAspnetVersion": null, "xFramework": null, "setCookie": [],
  "contentType": "text/html; charset=utf-8",
  "technologies": ["Cloudflare"],
  "detectedPlatform": null, "detectedWebServer": "Cloudflare",
  "detectedLanguage": null, "detectedCms": null,
  "allHeaders": {
    "server": "cloudflare", "cf-cache-status": "HIT",
    "content-type": "text/html; charset=utf-8"
  }
}
```

### Output fields

| Field | Description |
| --- | --- |
| url / statusCode | Requested URL and HTTP response status. |
| server / xPoweredBy / xAspnetVersion / xFramework | Server and framework-related header values, if present. |
| setCookie / contentType | Cookie response headers and content type. |
| technologies | Technology hints identified from the response. |
| detectedPlatform / detectedWebServer / detectedLanguage / detectedCms | Detected categories; null indicates no detection. |
| allHeaders | Response header names and values. |

The result identifies Cloudflare from the exposed headers. It does not establish the origin server or the complete technology stack. A null value does not prove that a technology is absent. Header values can change between requests.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
