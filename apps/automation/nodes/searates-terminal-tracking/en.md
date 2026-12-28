---
node_id: "searates-terminal-tracking"
title: "SeaRates Terminal Tracking"
description: "Track a container inside a port terminal with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - terminal
  - container
  - port
  - tracking
related_nodes:
  - searates-tracking
  - searates-world-sea-ports
  - schedule-trigger
---

<!-- SECTION: header -->
# SeaRates Terminal Tracking

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

See where a container is in a port terminal.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Terminal Tracking** node sends a container number and a terminal code to SeaRates and returns the information of the terminal about this container.

### Use Cases

- Know when a container can be picked up
- Follow a container after it leaves the ship

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

The node needs a SeaRates API key.

1. Contact SeaRates from [searates.com](https://www.searates.com) and ask for API access to this tool.
2. Put the key in the `apiKey` field of the node.

> ⚠️ Keep your key private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your SeaRates account |
| `terminalCode` | `string` | ✅ Yes | — | Code of the terminal |
| `containerNumber` | `string` | ✅ Yes | — | Container number, e.g. `MSCU1234567` |
| `baseUrl` | `string` | ❌ No | `https://tracking.searates.com` | Address of the SeaRates API. Keep the default value |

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
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Find a Container in a Terminal

```json
{
  "terminalCode": "YOUR_TERMINAL_CODE",
  "containerNumber": "MSCU1234567"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a container in a terminal
```

1. Open the **SeaRates Terminal Tracking** node and put your key in `apiKey`.
2. Fill in `terminalCode` and `containerNumber`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The container is not found

**Cause:** The value in `containerNumber` is wrong, or SeaRates has no data for it.

**Solution:** Check both `containerNumber` and `terminalCode`. The container must be in this terminal.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Container Tracking](/docs/searates-tracking) - Track a sea container, bill of lading or booking with SeaRates
- [SeaRates World Sea Ports](/docs/searates-world-sea-ports) - Get information about a sea port with SeaRates
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
