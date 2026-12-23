---
node_id: "libre-translate"
title: "LibreTranslate"
description: "Translate text between languages with the open-source LibreTranslate API, with automatic source-language detection."
category: "Web Search & Information"
subcategory: "Language"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - libretranslate
  - translation
  - language
  - language-detection
  - open-source
related_nodes:
  - function
  - set-variable
  - log
---

<!-- SECTION: header -->
# LibreTranslate

> **Category:** Web Search & Information | **Subcategory:** Language | **Type:** Action Node

Translate text with [LibreTranslate](https://libretranslate.com/), an open-source machine translation service. The source language can be detected automatically.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends one request to the hosted LibreTranslate API:

```text
POST https://libretranslate.com/translate
```

The body is JSON with the text (`q`), the `source` and `target` languages, and your `api_key`. The response is reshaped into a flat object with the original and translated text.

### Key Features

- **Auto-detection:** Leave `source` as `auto` and LibreTranslate identifies the language
- **Detection confidence:** The detected language comes back with a confidence score
- **Text from input:** If `q` is empty, the text is read from the incoming data
- **Open source:** The same API can be self-hosted (this node calls `libretranslate.com`)

### Use Cases

- Translate customer messages or tickets into your team's language
- Localise notifications or emails before sending
- Detect the language of incoming text and route it
- Translate scraped content before summarising it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `q` | `string` | ❌ No | `""` | Text to translate. If empty, read from the input (see below) |
| `source` | `string` | ❌ No | `auto` | Language code of the text, e.g. `fr`. `auto` detects it |
| `target` | `string` | ✅ Yes | — | Language code to translate to, e.g. `en` |
| `api_key` | `string` | ✅ Yes | — | API key from your LibreTranslate account |

### Where the Text Comes From

The node uses the first value it finds:

1. The `q` parameter
2. If the input is a **string**, the input itself
3. If the input is an **object**, its `q` field, then its `text` field
4. Otherwise, the input converted to a string

When your text is in a field with another name, set `q` to it, e.g. `{{input.message}}`.

### Language Codes

Use two-letter ISO codes such as `en`, `fr`, `ar`, `es`, `de`, `zh`. The full list is at `https://libretranslate.com/languages`.

### API Key

Get a key from [libretranslate.com](https://portal.libretranslate.com/). Store it in Fusion's secret system:

```json
{
  "api_key": "{{secrets.libreTranslateApiKey}}"
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node, and supplies the text when `q` is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The translation |
| `error` | `Error` | A validation or API failure |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Always `true` on this output |
| `original_text` | `string` | The text that was sent |
| `translated_text` | `string` | The translation, or `""` if none came back |
| `source_language` | `string` | The detected language when `source` is `auto`, otherwise `source` |
| `target_language` | `string` | The target language |
| `detected_language` | `object \| null` | `{ language, confidence }` when the API detected the language, else `null` |
| `note` | `string` | A fixed reminder about `auto` detection |

```json
{
  "success": true,
  "original_text": "Bonjour tout le monde",
  "translated_text": "Hello everyone",
  "source_language": "fr",
  "target_language": "en",
  "detected_language": {
    "language": "fr",
    "confidence": 92
  },
  "note": "Source language 'auto' will automatically detect the language"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Auto-detect and Translate to English

```json
{
  "q": "Bonjour tout le monde",
  "target": "en",
  "api_key": "{{secrets.libreTranslateApiKey}}"
}
```

---

### Example: Fixed Source Language

```json
{
  "q": "Where is the train station?",
  "source": "en",
  "target": "ar",
  "api_key": "{{secrets.libreTranslateApiKey}}"
}
```

---

### Example: Translate a Field from the Previous Node

```json
{
  "q": "{{input.ticket.body}}",
  "target": "fr",
  "api_key": "{{secrets.libreTranslateApiKey}}"
}
```

---

### Example: Use the Input Directly

Leave `q` empty. If the previous node outputs `{ "text": "Hola" }`, that text is translated:

```json
{
  "target": "en",
  "api_key": "{{secrets.libreTranslateApiKey}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Translate text with LibreTranslate
```

### Common Patterns

- **Support inbox:** Email trigger → LibreTranslate (to `en`) → Ticketing
- **Language routing:** Webhook → LibreTranslate (`auto`) → If (`source_language`) → Team queues
- **Localised alerts:** Event → LibreTranslate (user's language) → SMS / Email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Text to translate is required`

**Cause:** `q` is empty and the input gave no text.

**Solution:** Set `q`, or make sure the previous node sends a string or an object with `q` or `text`.

#### `Target language is required` / `LibreTranslate API key is required`

**Cause:** `target` or `api_key` is empty.

**Solution:** Fill in both. Check the secret resolves.

#### The translated text is not the one I expected

**Cause:** The input is an object whose text is not in a `q` or `text` field.

**Solution:** Set `q` to the field that holds your text, e.g. `{{input.message}}`.

#### `LibreTranslate failed: LibreTranslate API error: 400 - ...`

**Cause:** The API rejected the request, often an unsupported language code.

**Solution:** Check both codes against `/languages`.

#### `LibreTranslate failed: LibreTranslate API error: 403 - ...`

**Cause:** Invalid or missing API key.

**Solution:** Check the key on the LibreTranslate portal.

#### `LibreTranslate failed: LibreTranslate API error: 429 - ...`

**Cause:** Too many requests for your plan.

**Solution:** Slow down, or upgrade the plan.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Text to translate is required` | No text | Set `q` or send text in the input |
| `Target language is required` | `target` empty | Set it |
| `LibreTranslate API key is required` | `api_key` empty | Set it |
| `... API error: 400` | Bad language code | Check codes |
| `... API error: 403` | Bad key | Check the key |
| `... API error: 429` | Rate limit | Slow down |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Prepare the text or use the translation
- [Set Variable](/docs/set-variable) - Keep the translated text for later nodes
- [Log](/docs/log) - Inspect the result
- [LibreTranslate API documentation](https://libretranslate.com/docs/) - Full API reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
