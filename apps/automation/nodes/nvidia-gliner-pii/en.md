---
node_id: "nvidia-gliner-pii"
title: "NVIDIA GLiNER: PII Detection"
description: "Find personal data such as names, emails and phone numbers in a text."
category: "Security & Networking"
subcategory: "Security Intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - pii
  - privacy
  - gdpr
  - detection
related_nodes:
  - nvidia-content-safety
  - nvidia-jailbreak-detect
  - nvidia-nemotron-parse
---

<!-- SECTION: header -->
# NVIDIA GLiNER: PII Detection

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

Find personal data such as names, emails and phone numbers in a text.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

GLiNER is zero-shot: you write the kinds of information to look for in plain words, and the model finds them. `labels` is not a fixed list, so `patient name` or `licence plate` work as well as `person`.

The node reports what it found and where. It does not remove anything: do the masking yourself in a **Function** node.

### Use Cases

- Find personal data before storing or sharing a text
- Mask an email or a phone number in a message
- Check a document before sending it to an external model

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/gliner-pii` | GLiNER PII model id |
| `input` | `string` | Yes | — | The text to scan |
| `labels` | `array` | Yes | `["person", "email", "phone number", "address", "credit card number"]` | Kinds of information to look for |
| `threshold` | `number` | No | `0.3` | Lowest confidence to report, from 0 to 1 |

A low `threshold` finds more, including wrong matches. Raise it when there is too much noise, lower it when something is missed.

### API Key

Create a key at [build.nvidia.com](https://build.nvidia.com): sign in, open any model page and click **Get API Key**. The key starts with `nvapi-`. The developer tier is free and rate limited, and is meant for development and testing.

> Store the key as a workflow secret. Never write it directly in a workflow file and never commit it to a repository.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | What was found in the text |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `entities` | `array` | One entry per match, with its text, its label and its score |
| `model` | `string` | Model that answered |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Look for Names and Emails

```json
{
  "input": "My name is Sara Bennani and my email is sara@example.com.",
  "labels": ["person", "email"],
  "threshold": 0.3
}
```

### Your Own Labels

```json
{
  "input": "{{input.text}}",
  "labels": ["patient name", "hospital", "date of birth"]
}
```

### Mask What Was Found

Add a **Function** node after this one:

```javascript
let text = input.source || "";
for (const entity of input.entities || []) {
  text = text.split(entity.text).join("[" + entity.label + "]");
}
return text;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find personal data in a text with GLiNER
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Nothing is found

The labels may not match what is in the text. Try other words, and lower `threshold`.

#### `401 Unauthorized`

The key is missing, misspelled or no longer valid. Create a new one at [build.nvidia.com](https://build.nvidia.com).

#### `429 Too Many Requests`

The free tier limits how many requests you can send per minute. Wait, then send fewer requests.

#### `404 Not Found`

The model id does not exist or is not available on this endpoint. Copy the id from the model page at [build.nvidia.com](https://build.nvidia.com).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NVIDIA: Content Safety](/docs/nvidia-content-safety) - Check for unsafe content
- [NVIDIA: Jailbreak Detection](/docs/nvidia-jailbreak-detect) - Detect prompt attacks
- [NVIDIA Nemotron: Parse](/docs/nvidia-nemotron-parse) - Read the text of a document first

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
