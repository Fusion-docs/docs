---
node_id: "al-quran"
title: "AlQuran API: Universal Wrapper"
description: "Read, search and listen to the Quran, with translations and recitations, using the AlQuran.cloud API."
category: "Web Search & Information"
subcategory: "Quran"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - quran
  - islam
  - translation
  - audio
  - search
related_nodes:
  - http-request
  - loop
  - function
---

<!-- SECTION: header -->
# AlQuran API: Universal Wrapper

> **Category:** Web Search & Information | **Subcategory:** Quran | **Type:** Action Node

Read, search and listen to the Quran in many languages, using [AlQuran.cloud](https://alquran.cloud/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node returns the text of the Quran by surah, ayah, juz or page. It can also search for a word, list the available editions, and give links to recitations. No API key is required.

### Use Cases

- Send a daily ayah
- Search for a word in a translation
- Get the audio of a recitation

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | Yes | `content` | Action to run. See *Operations* |
| `scope` | `enum` | Yes | `surah` | Part of the Quran to read, with `content` |
| `identifier` | `string` | Conditional | — | Number of the part to read. Needed with `content` |
| `keyword` | `string` | Conditional | — | Word or phrase to find. Needed with `search` |
| `searchScope` | `string` | Yes | `all` | Surah number to search in, or `all` |
| `edition` | `string` | Yes | `en.asad` | Text, translation or recitation to use |
| `limit` | `number` | No | — | Maximum number of ayahs, for a surah, juz or page |
| `offset` | `number` | No | — | Number of ayahs to skip |

### Operations

| Operation | What it does |
|-----------|--------------|
| `content` | Read a part of the Quran |
| `search` | Find a word in an edition |
| `editions` | List the available editions |
| `meta` | Get the list of surahs, juzs, pages and sajdas |

### Identifier

| `scope` | Example of `identifier` |
|---------|-------------------------|
| `surah` | `1` (1 to 114) |
| `ayah` | `2:255` (surah 2, ayah 255) |
| `juz` | `30` (1 to 30) |
| `page` | `1` (1 to 604) |
| `manzil` | `1` (1 to 7) |
| `ruku` | `1` (1 to 556) |
| `hizbQuarter` | `1` (1 to 240) |

### Edition

| Edition | Content |
|---------|---------|
| `quran-uthmani` | Arabic text |
| `en.asad` | English translation |
| `ar.alafasy` | Arabic text with audio links |

Run the `editions` operation to see all of them.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Values are read from the parameters |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` or `array` | Result of the operation |
| `error` | `Error` | A value is missing or wrong, or the request failed |

### Result by Operation

| Operation | Result |
|-----------|--------|
| `content` with `ayah` | One ayah, with its `text`, `surah` and `edition` |
| `content` with another scope | An object with an `ayahs` list |
| `search` | `count` and `matches`, a list of ayahs |
| `editions` | List of editions, with `identifier`, `language`, `englishName`, `format` and `type` |
| `meta` | Counts and references for `ayahs`, `surahs`, `sajdas`, `juzs`, `pages` and more |

### Ayah Fields

| Field | Type | Description |
|-------|------|-------------|
| `number` | `number` | Position in the whole Quran |
| `numberInSurah` | `number` | Position in the surah |
| `text` | `string` | Text in the chosen edition |
| `audio` | `string` | Link to the recitation, with an audio edition |
| `juz`, `page`, `manzil`, `ruku`, `hizbQuarter` | `number` | Location of the ayah |
| `sajda` | `boolean` or `object` | `false` when there is no prostration |

```json
{
  "number": 1,
  "englishName": "Al-Faatiha",
  "englishNameTranslation": "The Opening",
  "revelationType": "Meccan",
  "numberOfAyahs": 7,
  "ayahs": [
    {
      "number": 1,
      "text": "...",
      "numberInSurah": 1,
      "juz": 1,
      "page": 1,
      "sajda": false
    }
  ],
  "edition": { "identifier": "en.asad", "language": "en", "type": "translation" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read a Surah

```json
{
  "operation": "content",
  "scope": "surah",
  "identifier": "1",
  "edition": "quran-uthmani"
}
```

### Read One Ayah with Audio

```json
{
  "operation": "content",
  "scope": "ayah",
  "identifier": "2:255",
  "edition": "ar.alafasy"
}
```

### Search for a Word

```json
{
  "operation": "search",
  "keyword": "Lord",
  "searchScope": "2",
  "edition": "en.asad"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a surah with AlQuran API
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Validation Error: 'identifier' is required for content retrieval.`

Fill in `identifier`, for example `1` for the first surah.

#### `Validation Error: 'keyword' is required for search.`

Fill in `keyword`, or choose another operation.

#### `AlQuran API Error (404): Surat number should be between 1 and 114.`

The surah number does not exist. Check `identifier`.

#### `AlQuran API Error (404): Nothing matching your search was found..`

The word is not in this edition. The search uses the exact words of the chosen translation, so try a synonym or another edition.

#### The text is in Arabic instead of the translation

The edition does not exist, so the default Arabic text is returned without an error. Check the spelling of `edition`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Loop](/docs/loop) - Process the ayahs one by one
- [HTTP Request](/docs/http-request) - Download an audio file
- [Function](/docs/function) - Format the text

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
