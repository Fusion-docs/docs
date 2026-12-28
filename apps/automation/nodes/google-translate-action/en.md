---
node_id: "google-translate-action"
title: "Google Translate"
description: "Translate text into another language with Google Cloud Translation."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - translate
  - language
  - text
  - multilingual
related_nodes:
  - google-speech
  - if-else
---

<!-- SECTION: header -->
# Google Translate

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Translate text into another language with Google Cloud Translation.

> ⚠️ **This node was not tested.** The Cloud Translation API needs a Google Cloud project with billing enabled, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Translate** node translates a text into the language you choose. It has no field for the source language.

### Use Cases

- Translate customer messages
- Send notifications in several languages
- Translate the text of an earlier step

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | OAuth 2.0 client ID |
| `clientSecret` | `string` | ✅ Yes | — | OAuth 2.0 client secret |
| `refreshToken` | `string` | ✅ Yes | — | OAuth refresh token |

Follow [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server) to get these values.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `resource` | `enum` | ❌ No | `Language` | Only `Language` |
| `operation` | `enum` | ❌ No | `Translate` | Only `Translate` |
| `text` | `string` | ❌ No | — | Text to translate |
| `translateTo` | `string` | ✅ Yes | — | Code of the target language, e.g. `fr`, `ar`, `en` or `de` |

See the [supported languages](https://cloud.google.com/translate/docs/languages) and the [prices](https://cloud.google.com/products/translate/pricing).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The translated text |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: English to French

```json
{
  "resource": "Language",
  "operation": "Translate",
  "text": "The workflow is ready.",
  "translateTo": "fr"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Translate a sentence into French
```

1. Open the node and fill in `clientId`, `clientSecret` and `refreshToken`.
2. Save, start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Authentication fails

**Cause:** The refresh token is wrong or revoked.

**Solution:** Create a new refresh token.

#### The language is refused

**Cause:** `translateTo` is not a supported code.

**Solution:** Use a code from the list of languages.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Speech-to-Text](/docs/google-speech) - Turn speech into text before you translate it
- [If-Else](/docs/if-else) - Check the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
