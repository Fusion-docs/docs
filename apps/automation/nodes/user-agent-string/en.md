---
node_id: "user-agent-string"
title: "User Agent String"
description: "Find the browser and system behind a user agent text. The node currently fails with a 404 error."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - user-agent
  - browser
  - device
  - apilayer
  - parser
related_nodes:
  - http-request
  - if-else
---

<!-- SECTION: header -->
# User Agent String

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Find the browser and system behind a user agent text.

> ⚠️ **This node does not work at the moment.** It fails with a `404` error, because it seems to call an address that does not exist at APILayer. The settings below are listed for reference, and no successful result could be tested.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A **user agent** is a short text that a browser sends to each website. It names the browser, its version and the system.

The **User Agent String** node sends this text to [APILayer](https://marketplace.apilayer.com/user_agent-api), which should return the details.

### Use Cases

- Count which browsers your visitors use
- Tell phones from computers
- Read the user agents in a log file

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

The node asks for an [APILayer](https://marketplace.apilayer.com/user_agent-api) key. A key will probably not fix the `404` error, so you do not need to create one for now.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `user_agent` | `string` | ✅ Yes | — | User agent text to read |
| `apikey` | `string` | ✅ Yes | — | APILayer key |

> ⚠️ Remove the key before you export or share the workflow.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from the service |
| `error` | `Error` | The service refused the request |

The content of the `success` output could not be checked, because the node always fails.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read a Chrome User Agent

```json
{
  "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
  "apikey": "YOUR_APILAYER_KEY"
}
```

**Current result**, on the `error` output. It was tested with a key that is not valid:

```json
{
  "name": "Error",
  "message": "UserAgentString detection failed: UserAgentString API error: 404"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a browser's user agent
```

This workflow shows the settings. The node needs a value in `apikey` to start, and then ends in `error`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `UserAgentString API error: 404`

**Cause:** The node seems to call an address that does not exist at APILayer. With a wrong key, the real address answers `401`, not `404`.

**Solution:** There is no setting to change the address. You can call the [APILayer User Agent API](https://marketplace.apilayer.com/user_agent-api) yourself with the [HTTP Request](/docs/http-request) node and your own key.

#### `apikey: Invalid string`

**Cause:** `apikey` is empty. The workflow does not start.

**Solution:** Fill in `apikey`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Call any API
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
