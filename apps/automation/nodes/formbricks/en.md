---
node_id: "formbricks"
title: "Formbricks"
description: "Read and manage Formbricks survey responses, surveys, contacts, actions and attributes with the Management API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - formbricks
  - surveys
  - forms
  - feedback
  - open-source
related_nodes:
  - jotform
  - formstack
  - formio
  - surveymonkey
---

<!-- SECTION: overview -->
# Formbricks

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Formbricks**, the open-source survey and experience-management platform, through its Management API: read and manage survey responses, create and manage surveys, read contacts and attributes, and manage actions. Pick a **Resource**, then one of its operations; only the fields of that operation are shown.

### Use Cases

- **Feedback routing:** Read the latest responses of a survey and send them to a helpdesk, a CRM, Slack or an AI node for analysis.
- **Response import:** Create responses from another channel (call notes, interviews, an external form) so all feedback lives in Formbricks.
- **Survey automation:** Create a link survey from a template, open it (status `inProgress`) at the start of a campaign and pause or complete it at the end.
- **Cleanup:** Delete test or spam responses.
- **App surveys:** Create code actions used to trigger in-app surveys.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `response` | `getAll`, `get`, `create`, `update`, `delete` |
| `survey` | `getAll`, `get`, `create`, `update`, `delete` |
| `contact` | `getAll`, `get`, `delete` |
| `actionClass` | `getAll`, `get`, `create`, `delete` |
| `attributeKey` | `getAll` |
| `me` | `get` (workspace of the API key) |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | No | `https://app.formbricks.com` (default) for Formbricks Cloud, or the address of your self-hosted Formbricks. |
| `apiKey` | `string` | Yes | API key, sent as `x-api-key`. |

Create the key in Formbricks: **Organization settings → API Keys → Create API key**. Under **Workspace Access**, add **exactly one workspace** with **Write** (or **Manage**) permission, and leave Organization Access off. The Management API v1 used by this node only accepts keys scoped to a single workspace.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | `response` (default), `survey`, `contact`, `actionClass`, `attributeKey` or `me`. |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `surveyOperation`. |
| `id` | `string` | get, update, delete | ID of the response, survey, contact or action. |

### Lists (getAll)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `surveyId` | `string` | | Responses: only the responses of this survey. |
| `returnAll` | `boolean` | `false` | Read every page instead of stopping at `limit`. |
| `limit` | `number` | `50` | Maximum number of results. |

### Responses (create / update)

| Parameter | Type | Description |
|-----------|------|-------------|
| `surveyId` | `string` | Create: survey of the response (required). |
| `workspaceId` | `string` | Create: workspace of the response. Optional: read from the survey when empty. |
| `answersJson` | `string` | Answers keyed by question ID, e.g. `{"q1": "Great product", "q2": 9}`. Use **survey → get** to see the question IDs. |
| `finished` | `boolean` | Mark the response as finished. |
| `language` | `string` | Create: language code, e.g. `en` (the survey must have it). |

Creating a response runs the Formbricks pipeline (integrations, follow-ups, webhooks) like a real one.

### Surveys (create / update)

| Parameter | Type | Description |
|-----------|------|-------------|
| `workspaceId` | `string` | Create: workspace of the survey (the `workspace.id` shown by **me → get**). |
| `name` | `string` | Name. Required to create. |
| `surveyType` | `enum` | Create: `link` (default, shared by URL) or `app` (shown in your app). |
| `status` | `enum` | `draft`, `inProgress`, `paused`, `completed`. `unchanged` keeps it (create: `draft`). |
| `question` | `string` | Create: adds one required open text question with this text. |
| `surveyJson` | `string` | Other survey fields as JSON, merged last, e.g. `{"questions": [...], "endings": [...]}`. |

### Actions (create)

| Parameter | Type | Description |
|-----------|------|-------------|
| `workspaceId` | `string` | Workspace/environment of the action. |
| `name` | `string` | Name of the action. |
| `actionType` | `enum` | `code` (default, triggered from your code) or `noCode`. |
| `actionKey` | `string` | Key of a code action, e.g. `upgrade-clicked`. |
| `description` | `string` | Description. |
| `actionJson` | `string` | Other fields, e.g. `{"noCodeConfig": {"type": "pageView", "urlFilters": []}}`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` for lists. |
| `error` | `Error` | Missing field, bad JSON, or the Formbricks error (e.g. `Formbricks API error (401): Not authenticated`). |

`data` is the Formbricks object or list. Deletes return `{ deleted: true, id }`.

#### Response → create (shortened)

```json
{
  "success": true,
  "resource": "response",
  "operation": "create",
  "data": {
    "id": "cmya2zs11afkr01t3h1dzr607",
    "createdAt": "2026-12-30T11:58:19.813Z",
    "surveyId": "cmya2zrmea4sk01u8sj5hcb6r",
    "finished": false,
    "data": {
      "q1": "Faster nodes"
    }
  }
}
```

#### Survey → getAll (shortened)

```json
{
  "success": true,
  "resource": "survey",
  "operation": "getAll",
  "count": 1,
  "data": [
    {
      "id": "cmya2zrmea4sk01u8sj5hcb6r",
      "name": "Product feedback",
      "type": "link",
      "status": "inProgress",
      "workspaceId": "cmya2ad1yae6p01tmqk2b5z3j"
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read Formbricks responses
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Formbricks Node:** Reads the latest responses of a Formbricks survey.
3. **Log Node:** Displays the result.

### Example Configurations

#### Latest responses of a survey

```json
{
  "baseUrl": "https://app.formbricks.com",
  "apiKey": "<your Formbricks API key>",
  "resource": "response",
  "responseOperation": "getAll",
  "surveyId": "cmya2zrmea4sk01u8sj5hcb6r",
  "limit": 20
}
```

#### Import an answer

```json
{
  "baseUrl": "https://app.formbricks.com",
  "apiKey": "<your Formbricks API key>",
  "resource": "response",
  "responseOperation": "create",
  "surveyId": "cmya2zrmea4sk01u8sj5hcb6r",
  "answersJson": "{\"q1\": \"Faster nodes\"}",
  "finished": true
}
```

#### Create a link survey

```json
{
  "baseUrl": "https://app.formbricks.com",
  "apiKey": "<your Formbricks API key>",
  "resource": "survey",
  "surveyOperation": "create",
  "workspaceId": "cmya2ad1yae6p01tmqk2b5z3j",
  "name": "Product feedback",
  "question": "What could we improve?"
}
```

#### Open a survey

```json
{
  "baseUrl": "https://app.formbricks.com",
  "apiKey": "<your Formbricks API key>",
  "resource": "survey",
  "surveyOperation": "update",
  "id": "cmya2zrmea4sk01u8sj5hcb6r",
  "status": "inProgress"
}
```

#### Workspace of the key

```json
{
  "baseUrl": "https://app.formbricks.com",
  "apiKey": "<your Formbricks API key>",
  "resource": "me",
  "meOperation": "get"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Give the key only the workspace it needs, with the lowest permission that works (Read for reports, Write to create).
- Deleting a survey also deletes its responses. It cannot be undone.
- Responses can hold personal data: only send them to tools that need them.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `This endpoint only supports API keys that are scoped to a single workspace`
- **Cause:** The key has organization access or several workspaces.
- **Solution:** Create a key with exactly one workspace under Workspace Access (Write or Manage).

#### `Formbricks API error (401): Not authenticated`
- **Cause:** Wrong or deleted key, or a key without workspace access.
- **Solution:** Create a new key with one workspace and check `baseUrl` for self-hosted instances.

#### `A contact directory needs to be set up for this workspace`
- **Cause:** Contacts are not enabled for the workspace.
- **Solution:** Ask an organization owner or manager to assign a contact directory to the workspace in Formbricks.

#### `workspaceId must be provided`
- **Cause:** The survey or action needs its workspace.
- **Solution:** Use the `workspace.id` returned by **me → get**.

#### Answers are not shown in the survey
- **Cause:** The keys of `answersJson` do not match the question IDs.
- **Solution:** Read the survey with **survey → get** and use the `id` of each question.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
