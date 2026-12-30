---
node_id: "facebook-conversions"
title: "Facebook Conversions"
description: "Send website events such as leads and purchases to the Meta Conversions API."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: [meta, facebook, conversions]
related_nodes: [facebook-lead-ads, facebook-custom-audiences]
---

<!-- SECTION: header -->
# Facebook Conversions

> **Category:** Business & Commerce → CRM & Marketing | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Run this action when a visitor completes a website action. The node timestamps the event at execution time and sets the source to `website`. It trims, lowercases and hashes the email with SHA-256.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Field | What to enter |
| --- | --- |
| `accessToken` | Conversions API token for the destination dataset. |
| `datasetId` | Numeric dataset or pixel ID. |
| `eventName` | Event to report, such as `Lead` or `Purchase`. |
| `email` | Customer email in plain text. Supply the original address only once. |
| `sourceUrl` | URL of the page where the event occurred. |
| `userAgent` | User agent from the visitor’s browser request. |
| `eventId` | Optional identifier. Reuse the browser event ID when reporting the same event twice for deduplication. |
| `value` | Nonnegative amount. Required for `Purchase` and whenever you supply a currency. |
| `currency` | Three-letter currency code such as `MAD`. Required with an amount. |
| `testEventCode` | Optional code from the Test Events tab in Events Manager. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each run sends one event. Check `events_received` in the response to confirm receipt and inspect `messages` for feedback.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Enter your dataset credentials and test event code. Set `eventName` to `Purchase`, `value` to 150 and `currency` to `MAD`. Supply a test email, page URL and browser user agent. Run once and confirm receipt in Test Events.

```fusion-workflow
src: example.workflow.json
title: Verify a test purchase
```
<!-- /SECTION: examples -->

<!-- SECTION: related -->
## Related

- [Facebook Lead Ads](/docs/facebook-lead-ads)
- [Facebook Custom Audiences](/docs/facebook-custom-audiences)
<!-- /SECTION: related -->
