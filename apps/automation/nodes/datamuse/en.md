---
node_id: "datamuse"
title: "Datamuse"
description: "Find synonyms, opposites, rhymes and other related words in English."
category: "Web Search & Information"
subcategory: "Language"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - words
  - synonyms
  - rhymes
  - dictionary
  - english
related_nodes:
  - split
  - join-text
  - function
  - http-request
---

<!-- SECTION: header -->
# Datamuse

> **Category:** Web Search & Information | **Subcategory:** Language | **Type:** Action Node

Find English words related to another word with [Datamuse](https://www.datamuse.com/api/). The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Give a word and choose the kind of link you want. For `happy`:

| Relation | Words |
|----------|-------|
| `syn`, synonyms | blessed, blissful, bright |
| `ant`, opposites | sad, distressed, unhappy |
| `rhy`, rhymes | sappy, unhappy, snappy |

### Key Features

- **15 kinds of links:** Synonyms, opposites, rhymes, associated words and more
- **Sorted results:** The best words come first
- **Up to 1000 words:** Choose how many you want

### Use Cases

- Avoid repeating a word in a text
- Find ideas for a name or a slogan
- Add synonyms to the keywords of a search

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Datamuse** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Datamuse** node and type `happy` in **Word**.
3. Keep `syn` in **Relation**, type `3` in **Max** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `results` has three synonyms.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Word | `word` | `string` | ✅ Yes | — | One English word |
| Relation | `relation` | `string` | ❌ No | `syn` | The code of the link, from the table below |
| Max | `max` | `number` | ❌ No | `10` | The maximum number of words, from 1 to 1000 |

### Relations

Type the code exactly as it is written here.

| Relation | You get | Example |
|----------|---------|---------|
| `syn` | Words with the same meaning | `happy` → blessed |
| `ant` | Words with the opposite meaning | `happy` → sad |
| `rhy` | Perfect rhymes | `happy` → sappy |
| `nry` | Approximate rhymes | `forest` → modest |
| `hom` | Words that sound the same | `course` → coarse |
| `cns` | Words with the same consonants | `sample` → simple |
| `trg` | Words often found in the same texts | `coffee` → espresso |
| `jja` | Nouns often used after this word | `ocean` → water |
| `jjb` | Adjectives often used with this noun | `ocean` → vast |
| `spc` | More general words | `boat` → vessel |
| `gen` | More precise words | `boat` → barge |
| `com` | Parts of this thing | `car` → throttle |
| `par` | Things that this one is a part of | `car` → elevator |
| `bga` | Words that often follow | `wreak` → havoc |
| `bgb` | Words that often come before | `havoc` → wreak |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The words found |
| `error` | `Error` | The word is missing, or the service did not answer |

### Output Structure

```json
{
  "success": true,
  "word": "happy",
  "relation": "syn",
  "results": [
    { "word": "blessed", "score": 1001 },
    { "word": "blissful", "score": 1000 },
    { "word": "bright", "score": 999 }
  ],
  "total_results": 3
}
```

| Field | Description |
|-------|-------------|
| `results` | The words, the best first. An empty list when nothing is found |
| `results[].word` | The word |
| `results[].score` | A number used to sort the words. Compare it only inside the same answer |
| `results[].numSyllables` | The number of syllables. Only for some relations, such as `rhy` |
| `results[].tags` | Extra information from the service, when it exists |
| `total_results` | The number of words in `results` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Two Rhymes

```json
{
  "word": "happy",
  "relation": "rhy",
  "max": 2
}
```

`results` is:

```json
[
  { "word": "sappy", "score": 19033, "numSyllables": 2 },
  { "word": "unhappy", "score": 12036, "numSyllables": 3 }
]
```

---

### Example: Get the Words as One Text

Add a **Function** node after **Datamuse**:

```javascript
return input.results.map((item) => item.word).join(", ");
```

For the three synonyms of `happy`, the result is `blessed, blissful, bright`.

---

### Example: Use a Word from the Previous Step

The previous step returns this object:

```json
{ "term": "happy" }
```

1. In **Datamuse**, click **Expression** next to **Word**.
2. Under `outputs`, open the previous step, then `success`, and choose `term`.
3. Choose the link in **Relation**, such as `rhy`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find synonyms of a word
```

Start the workflow, then click the **Manual Trigger**. The words appear in the **Log** node, in `results`.

### Common Patterns

- **Keywords for a search:** Datamuse (`syn`) → Function (one text) → search node
- **Ideas for a slogan:** Datamuse (`rhy`) → send the list

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `results` is empty

**Cause:** The word is not known, it is not in English, or the code in **Relation** is not in the table.

**Solution:** Check the spelling of the two fields. Type `syn`, not `synonym`.

#### I give two words and find nothing

**Cause:** The relations work with one word.

**Solution:** Give one word at a time.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `word: String is required` | **Word** is empty | Type a word |
| `word: Invalid string` | The value chosen with **Expression** is not a text | Choose a field that contains a text |
| `Datamuse search failed: Datamuse API error: 429` | Too many requests were sent | Wait, then try again |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Split](/docs/split) - Cut a text into words
- [Join Text](/docs/join-text) - Put the words in one text
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
