---
node_id: "gptmaker"
title: "GPT Maker"
description: "Talk to GPT Maker AI agents and manage agents, chats, trainings, intentions, channels and workspaces."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - gptmaker
  - ai-agent
  - chatbot
  - customer-support
  - whatsapp
related_nodes:
  - ai-chat-openai
  - 360dialog
---

<!-- SECTION: overview -->
# GPT Maker

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Talk to **GPT Maker** AI agents and manage them: create and configure agents, give them knowledge (trainings) and actions (intentions), follow conversations, let a human take over, and manage channels. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Customer support:** Send the customer's message to an agent and return its answer.
- **Human takeover:** Pause the AI on a chat, reply as a human, then give the chat back to the agent.
- **Knowledge updates:** Add or update trainings when your prices or opening hours change.
- **Monitoring:** Check the remaining credits and the credits spent by each agent.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `agent` | `conversation` (default), `getAll`, `get`, `create`, `update`, `delete`, `activate`, `deactivate`, `addMessage`, `getSettings`, `updateSettings`, `creditsSpent` |
| `workspace` | `getAll`, `getCredits` |
| `chat` | `getAll`, `getMessages`, `sendMessage`, `editMessage`, `clearMessages`, `delete`, `startHuman`, `stopHuman` |
| `training` | `getAll`, `create`, `update`, `delete` |
| `intention` | `getAll`, `create`, `update`, `delete` |
| `channel` | `getAll`, `create`, `update`, `delete`, `getConfig` |
| `interaction` | `getAll`, `delete` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiToken` | `string` | Yes | GPT Maker API token, sent as `Authorization: Bearer <token>`. |

Create an account on **gptmaker.ai**, then copy the token from the **API Reference** section of your account.

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `agent`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `agentOperation`, `chatOperation`. |

### IDs

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `workspaceId` | workspace getCredits; agent getAll, create; chat, channel, interaction getAll | From workspace → `getAll`. |
| `agentId` | agent operations; training getAll, create; intention getAll, create, update; channel create | From agent → `getAll`. Optional for chat `getAll` (filter) and channel `update` (empty: keep the current agent). |
| `chatId`, `messageId` | chat | From chat → `getAll` and `getMessages`. |
| `trainingId`, `intentionId`, `channelId`, `interactionId` | their resource | From the `getAll` of the resource. |

### Agent

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `contextId` | conversation, addMessage | Yes | Your own ID for the conversation, e.g. a customer ID. The same ID continues the same conversation. |
| `prompt` | conversation, addMessage | Yes | Message for the agent. |
| `role` | addMessage | No | `assistant` (default) or `user`. The message is added to the context; the agent does not answer it. |
| `chatName`, `phone`, `callbackUrl` | conversation | No | Name of the conversation, phone of the person, URL called with the result. |
| `name`, `behavior`, `jobName`, `jobDescription` | create, update | create | Agent name, main instructions, company or product name and description. |
| `communicationType` | create, update | No | `unchanged` (`NORMAL` when creating), `NORMAL`, `FORMAL` or `RELAXED`. |
| `agentType` | create, update | No | `unchanged` (`SUPPORT` when creating), `SUPPORT`, `SALE` or `PERSONAL`. |
| `jobSite`, `avatar` | create, update | No | Company website, image URL. |
| `settingsJson` | updateSettings | Yes | JSON of the settings to change, e.g. `{"enabledEmoji": false}`. |
| `date` | creditsSpent | No | Day to report, `YYYY-MM-DD`. |

### Chat, Training, Intention, Channel

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `message` | chat sendMessage, editMessage | Yes | Text of the message. |
| `replyMessageId` | chat sendMessage | No | Message it answers. |
| `trainingText` | training create, update | Yes | What the agent must know. |
| `image` | training create, update | No | Image URL. When updating, give it again to keep it. |
| `trainingType` | training getAll | No | `TEXT` (default), `WEBSITE`, `VIDEO` or `DOCUMENT`. |
| `description` | intention create, update | create | When the agent must use the intention. |
| `intentionType` | intention create | No | `WEBHOOK` (default): the agent calls a URL. `INSTRUCTIONS`: it follows instructions. |
| `url`, `httpMethod` | intention create, update | `url` for WEBHOOK | URL to call, with `GET` (default) or `POST`. |
| `instructions`, `details` | intention create, update | `instructions` for INSTRUCTIONS | What the agent must do, extra details. |
| `name` | channel create, update | Yes | Channel name. |
| `channelType` | channel create | No | `WIDGET` (default), `WHATSAPP`, `CLOUD_API`, `INSTAGRAM`, `MESSENGER`, `TELEGRAM` or `MERCADO_LIVRE`. |
| `search`, `page`, `pageSize` | chat, training, intention getAll | No | Filter and paging. |
| `extraJson` | conversation, agent / intention create and update, training create | No | Other GPT Maker API fields, merged into the request. |

> **Updates keep the other values.** GPT Maker replaces the whole agent, settings, intention or channel link on update, so the node first reads the current values and sends them back with your changes.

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
| `success` | `object` | `{ success, resource, operation, count?, total?, data }`. `count` is the number of items returned by a list, `total` the number announced by GPT Maker when it gives one. |
| `error` | `Error` | Missing field, or the GPT Maker error, e.g. `GPT Maker error (400): jobName is required.` |

#### agent → conversation

```json
{
  "success": true,
  "resource": "agent",
  "operation": "conversation",
  "data": {
    "success": true,
    "message": "We open at 9 am.",
    "images": [],
    "audios": [],
    "documents": []
  }
}
```

#### workspace → getCredits

```json
{
  "success": true,
  "resource": "workspace",
  "operation": "getCredits",
  "data": {
    "credits": 997,
    "status": "TRIAL"
  }
}
```

#### channel → getAll (shortened)

```json
{
  "success": true,
  "resource": "channel",
  "operation": "getAll",
  "count": 1,
  "data": [
    {
      "id": "3F00000000000000000000000000C001",
      "name": "Website chat",
      "type": "WIDGET",
      "agentId": "3F00000000000000000000000000A001",
      "connected": false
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
title: Ask a GPT Maker agent
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **GPT Maker Node:** Sends the prompt to the agent and returns its answer.
3. **Log Node:** Displays the result.

### Example Configurations

#### Ask an agent

```json
{
  "apiToken": "{{ secrets.GPTMAKER_TOKEN }}",
  "resource": "agent",
  "agentOperation": "conversation",
  "agentId": "3F00000000000000000000000000A001",
  "contextId": "{{ input.customerId }}",
  "prompt": "{{ input.message }}"
}
```

#### Create an agent

```json
{
  "apiToken": "{{ secrets.GPTMAKER_TOKEN }}",
  "resource": "agent",
  "agentOperation": "create",
  "workspaceId": "3F00000000000000000000000000B001",
  "name": "Support Bot",
  "behavior": "Answer politely, in one or two sentences.",
  "jobName": "Acme",
  "jobDescription": "Online shoe shop"
}
```

#### Add knowledge

```json
{
  "apiToken": "{{ secrets.GPTMAKER_TOKEN }}",
  "resource": "training",
  "trainingOperation": "create",
  "agentId": "3F00000000000000000000000000A001",
  "trainingText": "The shop opens at 9 am, Monday to Saturday."
}
```

#### Take over a chat as a human

```json
{
  "apiToken": "{{ secrets.GPTMAKER_TOKEN }}",
  "resource": "chat",
  "chatOperation": "startHuman",
  "chatId": "{{ input.chatId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token gives access to every agent and conversation of the account.
- Conversations contain personal data: do not log or forward more than needed.
- `delete` and `clearMessages` cannot be undone from the node.
- Each conversation spends credits of the workspace: avoid calling the agent in uncontrolled loops.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `GPT Maker error (401)` or `(403)`
- **Cause:** Wrong token, or a plan without API access.
- **Solution:** Copy the token again and check your plan.

#### `jobName is required` / `jobDescription is required`
- **Cause:** GPT Maker does not create an agent without a company name and description.
- **Solution:** Fill in **Company / Product Name** and **Company Description**.

#### The agent forgets the conversation
- **Cause:** `contextId` changes between messages.
- **Solution:** Use the same `contextId` for the same person.

#### `Intention ... not found for this agent`
- **Cause:** The intention belongs to another agent.
- **Solution:** Use the `agentId` of the agent that owns the intention.

#### `Channel not found, so its current agent is unknown`
- **Cause:** The channel ID is not in the workspaces of this token.
- **Solution:** Check `channelId` with channel → `getAll`, or fill in `agentId`.

#### `getConfig` returns `{}`
- **Cause:** GPT Maker has no configuration to return for this channel. Seen on a new widget.
- **Solution:** Nothing to do.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
