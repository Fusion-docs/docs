---
node_id: "symptomator"
title: "Symptomator"
description: "Search medical conditions from symptoms, age and sex with the Symptomator API. The default service is currently unavailable."
category: "Healthcare & Life Sciences"
subcategory: "Diagnosis"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - symptomator
  - symptoms
  - health
  - medical
  - conditions
related_nodes:
  - split-out
  - if-else
---

<!-- SECTION: header -->
# Symptomator

> **Category:** Healthcare & Life Sciences | **Subcategory:** Diagnosis | **Type:** Action Node

Search the medical conditions that match a list of symptoms, an age and a sex.

> ⚠️ **This node does not work with its default address.** The default server in `baseUrl` no longer exists. The node can only work if you have the address of another Symptomator server. The results were not tested.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Symptomator** node sends symptoms to a Symptomator server, which looks for matching medical conditions.

> ⚠️ The results are not a medical diagnosis. Do not send a patient's personal data to a server you do not trust.

### Use Cases

- Suggest conditions to a health professional
- Sort requests by symptoms before a human review

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | ❌ No | `https://655cvbyw3qip.visiostation.com/v2/vsservices/symptomator/` | Address of the Symptomator server. The default one no longer exists |
| `apiKey` | `string` | ❌ No | — | API key of your Symptomator account |
| `age` | `number` | ✅ Yes | — | Age in years, from 0 to 150 |
| `sex` | `string` | ❌ No | — | `male` or `female` |
| `symptoms` | `object` | See below | `{}` | Symptoms, each one set to `true` |

> ⚠️ `symptoms` is not marked as required, but the node fails without at least one symptom set to `true`. The list of accepted symptom names could not be checked.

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
| `error` | `Error` | A setting is not valid, or the service cannot be reached |

The content of the `success` output could not be checked, because the service does not answer.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search by Symptom

```json
{
  "age": 30,
  "sex": "female",
  "symptoms": {
    "headache": true
  }
}
```

**Current result** with the default `baseUrl`, on the `error` output:

```json
{
  "name": "Error",
  "message": "Symptomator search failed: fetch failed"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search conditions with Symptomator
```

This workflow shows the settings. It ends in `error` with the default server.

1. Open the **Symptomator** node and put the address of your server in `baseUrl`.
2. Start the workflow and fire the **Manual Trigger**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Symptomator search failed: fetch failed`

**Cause:** The node cannot reach the server in `baseUrl`. The default one no longer exists.

**Solution:** Use the address of a Symptomator server that is online.

#### `At least one symptom must be selected (set to true).`

**Cause:** `symptoms` is empty, or every symptom is `false`.

**Solution:** Add a symptom, e.g. `{"headache": true}`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Split Out](/docs/split-out) - Handle the results one by one
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
