---
node_id: "open-trivia"
title: "Open Trivia"
description: "Get quiz questions with their answers from the Open Trivia Database."
category: "Utilities & Misc"
subcategory: "Games"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - trivia
  - quiz
  - games
  - questions
  - open-data
related_nodes:
  - loop
  - random-user
  - function
---

<!-- SECTION: header -->
# Open Trivia

> **Category:** Utilities & Misc | **Subcategory:** Games | **Type:** Action Node

Get quiz questions with their correct and incorrect answers from the [Open Trivia Database](https://opentdb.com/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node returns random questions that match your settings. No API key is required.

### Use Cases

- Send a daily question to a chat
- Build a small quiz
- Get sample data to test a workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `amount` | `number` | No | `10` | Number of questions, up to `50` |
| `category` | `number` | No | `0` | Category ID. `0` means any category |
| `difficulty` | `string` | No | — | `easy`, `medium` or `hard`. Leave empty for any |
| `type` | `string` | No | — | `multiple` for multiple choice, `boolean` for true/false. Leave empty for any |

An amount above `50` returns 50 questions. An unknown `difficulty` is ignored, so check the spelling.

Category IDs are listed at [opentdb.com/api_category.php](https://opentdb.com/api_category.php). For example, `18` is *Science: Computers*.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The questions |
| `error` | `Error` | No matching questions, or the request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the request succeeded |
| `response_code` | `number` | `0` when questions were found |
| `results` | `array` | The questions |
| `total_results` | `number` | Number of questions returned |

### Question Fields

| Field | Type | Description |
|-------|------|-------------|
| `category` | `string` | Category name |
| `type` | `string` | `multiple` or `boolean` |
| `difficulty` | `string` | `easy`, `medium` or `hard` |
| `question` | `string` | The question |
| `correct_answer` | `string` | The right answer |
| `incorrect_answers` | `array` | The wrong answers |

```json
{
  "success": true,
  "response_code": 0,
  "results": [
    {
      "category": "Science: Computers",
      "type": "boolean",
      "difficulty": "easy",
      "question": "The NVidia GTX 1080 gets its name because it can only render at a 1920x1080 screen resolution.",
      "correct_answer": "False",
      "incorrect_answers": ["True"]
    }
  ],
  "total_results": 1
}
```

> Texts can contain HTML codes such as `&quot;` and `&#039;`. Decode them before showing a question.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Five Questions on Any Topic

```json
{
  "amount": 5
}
```

### Easy True/False Questions About Computers

```json
{
  "amount": 5,
  "category": 18,
  "difficulty": "easy",
  "type": "boolean"
}
```

### Decode the Text

Add a **Function** node after this one:

```javascript
const decode = text => text
  .replace(/&quot;/g, '"')
  .replace(/&#039;/g, "'")
  .replace(/&amp;/g, "&");

return input.results.map(item => ({
  question: decode(item.question),
  answer: decode(item.correct_answer)
}));
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get quiz questions with Open Trivia
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Open Trivia API error: Response code 1`

There are not enough questions for these settings, or the category does not exist. Lower `amount`, remove a filter or check the category ID.

#### Requests fail when they are sent quickly

Open Trivia limits how often it can be called. Ask for several questions at once, or add a delay between calls.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Loop](/docs/loop) - Send the questions one by one
- [RandomUser](/docs/random-user) - Get other sample data
- [Function](/docs/function) - Decode or shuffle the answers

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
