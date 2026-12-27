---
node_id: "url-scan-get-result"
title: "URLScan Get Result"
description: "Retrieves the result of an existing urlscan scan."
category: "Security & Networking"
subcategory: "Security Intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
---

<!-- SECTION: header -->
# URLScan Get Result

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

Retrieves the result of an existing urlscan scan. It does not submit a new scan.
<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | Description |
| --- | --- |
| Scan UUID | The ID shown in the urlscan result URL. The example uses an existing public scan whose final page is “example.com”. |
| API Key | The API Key field uses your urlscan.io API key. In Fusion Secrets, it is named `URLSCAN_TEST`, and the example imports that secret. The key only needs access to the public result. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the lookup with the scan ID in the node settings. |
| Success | Returns the scan result, including the page’s domain. |
| Error | Receives an error if the scan ID is invalid or the result cannot be accessed. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

The example uses your urlscan.io API key, saved in Fusion Secrets as `URLSCAN_TEST`. The workflow imports that secret for the API Key field. It only needs access to the public scan result.

```fusion-workflow
src: example.workflow.json
title: Read an existing urlscan result
```

Once starts the lookup for the public scan identified by `01a06de6-7c04-70c8-8c6f-3e14c0265573`. Log shows “example.com” as the final page domain after a redirect. The `scanned_url` field shows the original URL. The workflow reads the existing report; it does not submit a scan.
<!-- /SECTION: workflow-example -->
